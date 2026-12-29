# 07 · 记忆与技能：BM25、三道门禁、对账收割与 SOP Router

> 面试用法：算法 + 工程结合的题。面试官会问"记忆怎么存""怎么召回""怎么防误召回""为什么不用向量库""记忆放哪"。
> 关键句：**"记忆不是把聊天记录存下来，而是把'值得跨会话复用的事实'用可解释的分数召回，并且允许模型按需取详情。"**

---

## 1. 记忆的数据模型

代码：[memory/schema.py](file:///workspace/ai_coding/memory/schema.py)、[memory/store.py](file:///workspace/ai_coding/memory/store.py)

一条 note 的核心字段：

| 字段 | 含义 |
|---|---|
| `id` | 稳定 id（`m<idx>`） |
| `text` | 正文 |
| `kind` | `fact` / `decision` / `preference` / `constraint` / `open_thread` 等 |
| `importance` | 1–5，影响打分 |
| `scene` | 场景标签（可空），用于分组/过滤 |
| `scope` | `workspace` / `global` |
| `created` / `accessed` | 时间戳；recency 默认用 created |
| `hits` | 被召回次数，用于热度/场景头 |
| `stake` | 押注值（F1），成功加权、失败削减 |
| `supersedes` / `superseded_by` | 对账关系 |
| `source` | 来源（用户原话/工具证据/model） |
| `pinned` | 是否固定注入 |

存储：工作区 `.memory/` 下的 JSON（schema v2），旧 v1 只读迁移。

> 面试可讲：为什么不用向量库？这是单用户本地 CLI，记忆规模是几十到几百条；BM25 可以完全离线、可解释、零依赖，向量只是可选增强。引入向量库会让"换机器/看记忆"变复杂。

---

## 2. 写入路径：唯一入口 + 对账

### 2.1 两个入口

1. `memory_write` 工具：模型主动写；
2. 回合结束后的 `harvest`：从对话增量里抽取候选。

两者都走 `MemoryService._reconcile` 这**唯一**写路径（[service.py](file:///workspace/ai_coding/memory/service.py#L920-L1020)）。

### 2.2 对账（reconciliation）

每个候选先和现有记忆比对，决定四种动作：

| 动作 | 条件 | 结果 |
|---|---|---|
| `ADD` | 没有相似项 | 新增 |
| `UPDATE` | 相似且新内容更完整/更新 | 更新原 note |
| `SUPERSEDE` | 相似但语义冲突/替代 | 新 note 取代旧 note（旧标记 superseded） |
| `NOOP` | 重复/无信息量 | 跳过 |

判定依据：

- 文本相似度（`dedupe_similarity=0.80`）；
- kind / scene / scope；
- 抽取器给出的 `action` / `target_id`（LLM 参与抽取，但最终由 service 校验）。

代码：[memory/schema.py](file:///workspace/ai_coding/memory/schema.py#L78-L106)、[service.py](file:///workspace/ai_coding/memory/service.py#L920-L1020)

> 面试可讲：对账是记忆系统最容易腐烂的地方。没有 SUPERSEDE，记忆会同时保留"用 Postgres"和"改用 SQLite"两条互相矛盾的 note；有了对账，旧的那条会被标记取代。

### 2.3 收割（harvest）

- 回合结束后异步跑，不阻塞用户看到回复（实测抽取 0–22s，之前会拖住整个回合）；
- 只取"上次游标之后"的增量；
- 两个收割重叠会串行链式，游标只前进到"抽取器看过的地方"，失败重试自然包含未处理增量；
- 抽不出来就跳过，永不阻塞回合。

代码：[agent_loop.py `_schedule_harvest`](file:///workspace/ai_coding/core/agent_loop.py#L2041-L2092)

---

## 3. 召回：BM25 + 三道门禁

### 3.1 打分公式

```text
score = 0.55 * rank_term
      + 0.20 * recency
      + 0.15 * importance
      + kind_boost

rank_term = 0.5 * minmax(BM25) + 0.5 * minmax(cosine)   # 有向量时
          = minmax(BM25)                                 # 无向量时

recency = 0.5 ** (age_days / 14)
```

代码：[memory/relevance.py](file:///workspace/ai_coding/memory/relevance.py#L93-L143)、[L309+](file:///workspace/ai_coding/memory/relevance.py#L309)

BM25 参数：`k1=1.2`、`b=0.75`；分词用 jieba（中文）+ 简单切分。

### 3.2 三道门禁（不是一道）

| 门禁 | 默认 | 管什么 | 为什么需要 |
|---|---|---|---|
| `threshold` | 0.25 | 混合总分下限 | 防止"新近 + 重要"把无关内容顶上来 |
| `min_relevance` | 0.25 | IDF 加权词面覆盖度 | 这条笔记**是不是在讲这个查询** |
| `relative_band` | 0.55 | 分数 ≥ 本次最高分 × 0.55 | 这条笔记**是不是还在候选里** |
| `min_cosine` | 0.60 | 原始余弦（OR 分支） | 词面不重合但语义相近的改述 |

关键细节（代码注释写得很清楚）：

> `min_relevance=0.25` **不**等于"相关就保留"。混合分里 recency+importance 已经 0.35，超过 0.25 的阈值，所以一条完全无关但新鲜且重要的笔记照样能过分数阈值。`min_relevance` 是必要条件，不是充分条件。

来源：[relevance.py](file:///workspace/ai_coding/memory/relevance.py#L93-L108)

### 3.3 融合方式：为什么弃用 RRF

- `blend`（默认）：词面和语义各自 min-max 归一化后取平均；
- `rrf`：按排名融合（RRF，k=60）。

实测（自建语料）：

| 融合 | 改述 R@3 | 可达 R@3 |
|---|---|---|
| blend | **0.41** | **1.00** |
| rrf | 0.26 | 0.96 |

所以 RRF 保留为可选，默认关闭（[relevance.py](file:///workspace/ai_coding/memory/relevance.py#L129-L140)）。

> 面试可讲：这是"论文方法不一定适合小语料"的例子。RRF 适合多路召回、排名质量相近的场景；这里只有两路，且词面信号很强，融合排名反而把语义信号稀释了。

### 3.4 效果数据

| 指标 | 改前 | 改后 | 说明 |
|---|---|---|---|
| FP@5 | 0.52 | **0.35** | 加上 `relative_band` 之后 |
| 可达 R@3 | 0.85 | **0.99** | 扩大语料后 |
| 改述 R@3 | 0/46 | **6/46** | 向量 OR 分支 |
| scene 采纳率 | — | **93%**（13/14） | 候选带 scene 的比例 |

来源：[features.md](file:///workspace/docs/features.md#L447-L449)、[docs/README.md](file:///workspace/docs/README.md#L168-L173)

> 口径：FP@5 是"前 5 条里误召回的比例"，语料是自建的几十到一百多条，不是公开 benchmark。面试时主动说"这是自建语料上的配对评测"，比说"我们做到了 0.35"可信。

---

## 4. 注入：为什么放尾部，不放系统提示

### 4.1 两条通道

| 通道 | 内容 | 性质 |
|---|---|---|
| 尾部 `<memory-constraints>` | pinned + 最近决策，≤600 字符 | 每轮可变，只占很小一块 |
| `memory_search` 工具 | 按需召回的详情（id/kind/score/relevance/matched_terms） | 结果进历史，之后长期命中缓存 |

代码：[memory/service.py `render_index_block`](file:///workspace/ai_coding/memory/service.py#L745-L762)、[memory_turn.py](file:///workspace/ai_coding/core/memory_turn.py#L61-L84)

### 4.2 实测

| 位置 | 前缀命中 |
|---|---|
| 系统提示 | **7%** |
| 尾部 | **94%** |

来源：[r3-analysis.md](file:///workspace/docs/r3-analysis.md#L221-L229)

### 4.3 三条硬约束

1. 系统提示逐字节静态（测试锁死）；
2. 尾部块空则不注入（空块也是成本）；
3. 详情只走工具，不进尾部（否则尾部会膨胀）。

> 面试可讲：这是"上下文工程"和"记忆"的交叉点。记忆系统不只是"存/取"，还要决定"取出来的东西放在请求的哪个位置"；位置错了，召回再准也会拖垮缓存。

---

## 5. stake / scene / 聚合：三个"记忆会学习"的机制

### 5.1 stake 押注

- 每条 note 有一个 `stake`；
- 被召回后如果任务成功，`stake *= 1.2`（`STAKE_REWARD_RATE=0.2`）；
- 失败则 `stake *= 0.7`（`STAKE_SLASH_RATE=0.3`）；
- 打分时 stake 作为一个乘子/加成。

代码：[memory/service.py](file:///workspace/ai_coding/memory/service.py#L107-L110)

> 这是"用结果反馈调记忆权重"的简化版：不需要训练，只需要记录"这条记忆上次帮上忙了吗"。

### 5.2 scene 分组

- 抽取器给每条 note 打 scene 标签；
- `IndexSummary.by_scene` 统计每个 scene 的条数；
- `governed_scenes` 只保留"至少 3 条共享"的标签（`SCENE_SUPPORT=3`），因为实测 43 条 note 里 36 个标签是单例（Heaps 定律：开放词表的增长没有稳定尾部）；
- 召回时 `scene=` 过滤只对 governed scene 生效，太薄的标签会被忽略并告知。

代码：[memory/service.py](file:///workspace/ai_coding/memory/service.py#L173-L204)、[L383-L400](file:///workspace/ai_coding/memory/service.py#L383-L400)

> 面试可讲：这是"不要假装分类很整齐"的例子。开放词表的标签会无限增长，所以目标是"治理头部、放养尾部"，而不是维护一个固定分类。

### 5.3 聚合（consolidate）

- 每 5 轮或达到 `consolidate_threshold=10` 条候选时触发；
- 合并重复/近义 note，提升被反复命中的 note；
- 产出 `ConsolidateReport(merged, promoted)`。

代码：[service.py](file:///workspace/ai_coding/memory/service.py#L1021-L1077)

---

## 6. 技能：从"沉淀"到"路由"

### 6.1 skill_review：自动沉淀

- 每 `skill_review_interval` 轮，后台跑一次（fire-and-forget）；
- 输入是"上次 review 之后的对话增量" + 已有技能名；
- 模型判断"有没有值得复用的工作流"，输出 JSON；
- 校验 SKILL.md 结构（frontmatter name/description + 使用场景/步骤/验证）；
- 原子写入技能目录。

代码：[skill_review.py](file:///workspace/ai_coding/core/skill_review.py#L1-L70)

正面例子：沙箱越界 → 改用 bash heredoc 写文件；FastAPI 版本不兼容 → 降级方案；删房 500 → 外键约束排查。
负面例子：1–2 步的简单任务、已在记忆里的信息、通用编程知识、项目特定的一次性步骤。

> 面试可讲：沉淀技能的关键不是"让模型总结"，而是**告诉它什么不值得总结**。prompt 里正面/负面例子都有，且写盘前做结构校验。

### 6.2 SOP Router：贝叶斯定价 + dendritic index

代码：[sop_router.py](file:///workspace/ai_coding/core/sop_router.py#L1-L90)

**打分**（匹配当前上下文）：

| 信号 | 权重 |
|---|---|
| `failure_pattern`（刚失败的错误） | 4.0 |
| `keyword`（用户提到） | 3.0 |
| `tool`（正在用的工具） | 2.0 |
| `task_type`（任务领域） | 2.0 |
| freshness（最近推荐过） | 最多 +2.0，半衰期 5 轮 |

阈值 3.0：至少一个强信号，或两个中等信号。

**动态定价**（F1）：

- 每个技能有一个价格，初始 1.0；
- 成功 → 价格按 `α=0.1` 向 1.0 更新；失败 → 下调；
- 价格下限 0.05、上限 1.0；
- 价格影响推荐排序。

**共激活**（co-activation）：两个技能一起被加载 ≥2 次，预加载关联技能。

**dendritic index**（F3）：

- 记录"成功使用技能时的结构签名"：用了哪些工具、错误关键词、任务关键词；
- 最多 200 条签名；
- 当前上下文与签名相似度 ≥0.3 → 给该技能一个加成（×2.0）；
- 相似度 = 0.4 工具重叠 + 0.3 错误词重叠 + 0.3 任务词重叠。

> 面试可讲：这是"技能推荐的冷启动"解法。新技能没有历史成功率，但可以通过"结构相似的历史成功"获得初始权重；随着真实使用，贝叶斯价格接管。

---

## 7. 已知短板（主动说）

1. **MemoryStore 并发写不安全**：读路径有锁，但 `_mutate` 在 `_save` 之前释放锁，`_save` 无锁读 `self._notes`；两个线程可能写丢。代码注释明确写了"别按线程安全用"（[features.md](file:///workspace/docs/features.md#L589-L591)）。
2. **召回会写盘**：命中会更新 `hits`/`last_used`，是同步整文件写；R10b 之后"永不阻塞回合"不再成立。
3. **评测语料小**：FP@5 / R@3 是自建语料，不是公开 benchmark；换 embedding 模型需要重新校准 `min_cosine`（0.60 是模型特定值）。
4. **向量是可选增强**：默认关闭；开启需要 embedding endpoint，失败会降级为纯 BM25。
5. **scene 词表开放**：只治理头部，尾部会一直增长。

> 面试时主动说 1 和 3，会显著加分：说明你知道系统的真实边界，而不是只会背指标。

---

## 8. 面试追问与答法

**Q：为什么 BM25 而不是纯向量？**
A：三个原因：离线可用、可解释（`matched_terms` 能告诉模型为什么召回）、小语料上词面信号很强。向量是 OR 分支，只在"词面不重合"时帮忙；默认关闭，避免引入 endpoint 依赖。

**Q：三道门禁会不会太严，导致该召回的没召回？**
A：会，所以有 `rejected` 集合和 `near_misses`：召回失败时工具会告诉模型"最接近但不达标"的几条，以及未知词，让模型换 query。这是"失败也要可用"的设计。

**Q：记忆会不会污染？模型写了一条错的怎么办？**
A：三个机制：① 对账（SUPERSEDE/NOOP）防止重复和冲突；② `/memory` 面板可以看、pin、删；③ stake 会惩罚"帮倒忙"的记忆。但没有完美方案——错误记忆仍然是风险，所以默认只注入 ≤600 字符的约束块，详情按需取。

**Q：技能和记忆的区别？**
A：记忆是"事实/决策/偏好"，技能是"可复用的操作流程"（SKILL.md，有步骤和验证）。记忆回答"是什么"，技能回答"怎么做"。

**Q：SOP Router 的贝叶斯定价具体怎么更新？**
A：价格是成功率的光滑估计：成功向 1.0 靠近 α，失败向下调；下限 0.05 防止零除，上限 1.0。它不是严格的 Beta 后验，而是工程上够用的指数更新；真正的"证据"是共激活和 dendritic signature。

---

## 9. 一页纸总结

> 记忆 = 可解释的 BM25 打分（0.55 rank + 0.20 recency + 0.15 importance）+ 三道门禁（总分 0.25 / 词面覆盖 0.25 / 相对最高分 0.55）+ 可选向量 OR 分支（余弦 0.60）。
> 写入唯一入口 `_reconcile`：ADD/UPDATE/SUPERSEDE/NOOP；收割异步、按游标增量。
> 注入：尾部 ≤600 字符约束块 + `memory_search` 按需详情；系统提示保持静态，前缀命中 7%→94%。
> 技能：skill_review 自动沉淀（正反例 + 结构校验），SOP Router 用 failure/keyword/tool/task + freshness + 贝叶斯价格 + dendritic signature 选技能。
> 短板：MemoryStore 并发写不安全、语料小、min_cosine 模型特定、scene 尾部无限增长。
