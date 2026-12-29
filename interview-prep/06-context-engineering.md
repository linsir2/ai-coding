# 06 · 上下文工程：四层压缩、checkpoint 视图与前缀缓存

> 面试用法：这是最能拉开差距的一篇。大多数候选人只会说"超了就摘要"；你要能讲清楚**哪一层在什么时候触发、产物落在哪、为什么不会丢证据、为什么不会破坏缓存**。
> 关键句：**"压缩不是把历史改小，而是为这一次请求构造一个更小的视图；磁盘上的历史永远完整。"**

---

## 1. 先讲问题：长会话会同时撞三堵墙

| 墙 | 表现 | 朴素解法的问题 |
|---|---|---|
| 上下文窗口 | 工具输出越堆越多，最后 400 | 直接摘要会丢证据；直接截断会丢配对 |
| 成本 | 每轮重发全部历史，token 花费线性增长 | 摘要也要钱；摘要太频繁更贵 |
| 缓存 | 前缀一变，provider 的 prefix cache 全失效 | 把动态内容塞进系统提示，命中率暴跌 |

所以这个项目不是"一个压缩函数"，而是**一条流水线 + 一个视图机制 + 一组不变量**。

---

## 2. 四层压缩：各自的触发条件与产物

代码：[context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L1-L84)、[compaction.py](file:///workspace/ai_coding/core/compaction.py)

流水线顺序是硬不变量（代码实际顺序）：

```text
L0 microcompact → L3 persist → L1 snip → L2 placeholder → (L4 LLM summary) → hard trim → sanitize pairs
```

每一层都操作**浅拷贝**，绝不修改调用方列表。

### L0：按 token 预算清旧工具结果（无模型调用）

- **触发**：历史里旧 tool result 的总 token 超过保护窗口（默认保护最近 **40,000** tokens）。
- **做什么**：从最新往前保留能装进 40k 的 tool 结果，更旧的替换成和 L2 相同的可恢复信封（落盘 + 头尾窗口 + 路径）。
- **为什么在 L3 前面**：L3 只检查"末尾连续 tool 段"；真正堆积的是 assistant 回复之前的旧结果，L3 看不到。没有 L0 时，一次真实探索回合的上下文到过 **355,107 tokens** 才被处理。
- **不改消息数、不改配对字段**，所以 `sanitize_pairs` 不需要修复，请求仍然"只追加"。

代码：[context_compression.py `microcompact_old_results`](file:///workspace/ai_coding/core/context_compression.py#L372-L422)

### L3：大输出持久化（回合中段护栏）

- **触发**：末尾连续 `role=="tool"` 段总字节 > 窗口一半，且单条 > `per_result_persist_bytes`（默认 **30,000** 字节）。
- **做什么**：把完整输出写到 `transcripts/persisted/<sha1>`，消息替换成 `<persisted-output path=... bytes=... tool=...>` + 预览。
- **为什么**：模型不需要一次性看 100KB 的测试日志；需要时可以 `read` 那个路径或 `history_search`。
- **注意**：它只取"末尾连续 tool 段"，回合结束时最后一条是 assistant → 不触发（这是有意的：L3 是回合中段护栏，不是回合末压缩层）。

代码：[context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L428-L502)

### L1：中段裁剪（消息数护栏）

- **触发**：消息数 > `max_messages`（默认 50）。
- **做什么**：保留 head `snip_keep_head=3` + tail `snip_keep_tail=20`，中间替换成 `[snipped n messages]`。
- **为什么**：最早的消息通常是"任务开场"，最近的消息是"当前状态"；中间是可丢弃的探索过程。

代码：[context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L162-L184)

### L2：可恢复信封（旧工具结果）

- **触发**：旧 tool result 超出预算（保留最近 `keep_recent_tool_results=3`）。
- **做什么**：原文写到 `transcripts/elided/<sha1>`，消息替换成：

```text
[Previous: used read · 12,345 chars elided · transcripts/elided/abc123]
<头 200 字符>
...
<尾 200 字符>
```

窗口参数：每侧 `window_chars=200`，总窗口预算 `window_budget=4000` 字符（按"最新优先"花，越近的结果越可能还有用）。

- **为什么**：比"直接删掉"多两条信息：**原来是什么工具、原文在哪**。模型可以决定要不要取回。
- **和 L3 的区别**：L3 是"单条特别大"，L2 是"旧结果累积多"；L3 落盘后 L2 会跳过已持久化的输出。

代码：[context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L235-L369)

### L4：LLM 摘要（checkpoint）

- **触发**：`max(observed_tokens, estimated_tokens) >= compaction_ceiling(window)`。
- **ceiling 公式**：`window - max(10% * window, 16k if window >= 32k else 0)`（[context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L138-L152)）。
- **做什么**：把"尚未被 checkpoint 覆盖"的历史交给摘要模型，生成 `[以下为早期对话摘要]` + 结构化要点；推进 `compaction_consumed`；原文归档到 `transcripts/archive/`。
- **收缩阶梯**：摘要请求本身也可能超长，按 `0.85 → 0.7 → 0.5 → 0.35` 逐级收缩输入（[llm_helpers.py](file:///workspace/ai_coding/ai/llm_helpers.py)）。
- **熔断**：同一回合连续 3 次摘要失败 → 本回合不再尝试 L4（`_L4_BREAKER_THRESHOLD=3`）。

### 兜底：hard trim + sanitize pairs

- 硬裁剪保留最后 `HARD_TRIM_KEEP_TAIL=20` 条；
- `sanitize_pairs` 保证 assistant `tool_calls` 和 tool 结果严格配对；
- 被删的消息先归档，再在历史里插一条 `[上下文超限] 已省略 N 条…用 history_search 取回`——模型不会在"以为自己读过"的前提下继续推理。

代码：[context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L500-L700)

---

## 3. checkpoint 视图：为什么"压缩"不是"改历史"

### 3.1 机制

一旦会话有 checkpoint，**每个请求**都这样构造模型可见历史：

```text
[checkpoint note] + messages[compaction_consumed:]
```

- 这是纯装配：不调模型、不发压缩事件、不改 `session.messages`；
- 只有达到 ceiling 才**更新**摘要（推进 `compaction_consumed`）；
- 未达到 ceiling 时，checkpoint 视图仍然生效——否则会出现"压缩后下一请求又发回完整历史"的 20k↔200k 振荡（真实 trace t8：一个计划项 6 次）。

代码：[request_assembly.py](file:///workspace/ai_coding/core/request_assembly.py#L585-L611)、[features.md](file:///workspace/docs/features.md#L245-L259)

### 3.2 三条"不丢消息"不变量

这是设计文档里写死的契约（[features.md](file:///workspace/docs/features.md#L250-L259)）：

1. 每条消息要么**原样在请求里**，要么**被 checkpoint 覆盖**（下标 < `compaction_consumed`），不会两边都没有；
2. 摘要失败时：不推进 `compaction_consumed`、不装 note、不丢 delta（分支 D）；
3. `compaction_anchor` 是覆盖前缀的内容指纹（role + 正文 + 工具参数）；历史被改写/回退 → 指纹失效 → 重新摘要。

三个显式例外：

- `[后台任务]` 通知不进摘要输入，但计入 consumed（可再生，`job_list` 能取回）；
- checkpoint note 本身是一条消息，`hard_trim` 永远保留它；
- 分页兜底删掉的消息先归档、再声明。

> 面试可讲：这三条不变量是"压缩正确性"的核心。没有它们，压缩就是"看起来省了 token，实际上模型丢了证据"。

---

## 4. 前缀缓存：为什么尾部是唯一允许变化的区域

### 4.1 请求的物理布局

```text
[ system prompt ]        逐字节静态（会话内不变）
[ 历史消息 ]             只追加，不改写
[ 尾部四块 ]             memory / task / hook / digest，每轮重新渲染
```

代码：[request_builder.py](file:///workspace/ai_coding/core/request_builder.py#L1-L12)

### 4.2 实测数据与口径

| 方案 | 前缀命中 |
|---|---|
| 记忆放系统提示 | **7%**（147 字符命中 / 丢失 1940） |
| 记忆放尾部易失块 | **94%**（1957 字符命中 / 丢失 130） |

来源：[r3-analysis.md](file:///workspace/docs/r3-analysis.md#L221-L229)

**但是**：这是"同一内容、同长度"的受控测量。真实 loop 里历史会增长，尾部包含工作区路径、task-state、budget 提示，前缀在尾部处断裂。所以整请求的前缀比率会随路径长度漂移：

> 8 / 32 / 66 / 442 字符路径 → 87% / 87% / 86% / 77%
> —— [features.md](file:///workspace/docs/features.md#L575-L580)

因此测试从"百分比阈值"改成了**路径无关的布尔不变量**：剥离易失尾部后，请求 N 的稳定部分必须是请求 N+1 的精确前缀（[eval-01](file:///workspace/docs/eval-01-offline-baseline.md#L86)）。

> 面试时主动说这个口径，比硬吹"92% 缓存命中"可信得多。

### 4.3 哪些东西故意不放系统提示

- 记忆约束块（每轮可能变）；
- 任务状态 `<task-state>`（每轮变）；
- hook 注入（每轮变）；
- 回合 digest（每轮变）；
- 技能目录（会话内静态，所以可以放系统提示）；
- 项目说明 `AGENTS.md`（会话内静态）。

---

## 5. token 估算与预算

### 5.1 估算函数

```python
def estimate_tokens(text):
    cjk = count of CJK chars
    other = len(text) - cjk
    return ceil(cjk / 2) + ceil(other / 4)
```

代码：[context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L86-L95)

- CJK 约 2 字符/token，其他约 4 字符/token；
- 只用于驱动压缩阈值，不追求精确；
- 真实用量优先：provider 返回 `usage.prompt_tokens` / `context_tokens` 时，用实测值覆盖估算（`session.live_context_tokens`）。

### 5.2 闸门读哪个数

`max(observed, estimate)`：

- observed = provider 最近一次返回的 prompt tokens；
- estimate = 本地估算；
- 两者取大，避免"provider 没报 usage 时闸门永远不开"。

### 5.3 工具输出截断

- `max_result_data_bytes=8000`：结构化 `data` 的上限；
- `bash` / `webfetch` 输出按 `MAX_OUTPUT_CHARS=50_000` 截断，保留头尾；
- `read` 单文件有 `max_file_size`；大文件分页读；
- 截断都带显式标记，不静默。

---

## 6. 持久化：会话文件怎么保证不写坏

代码：[session_service.py](file:///workspace/ai_coding/service/session_service.py#L333-L367)、[file_utils.py](file:///workspace/ai_coding/infra/file_utils.py#L31-L65)

- 写临时文件（同目录，保证 `os.replace` 是原子 rename）；
- `flush` + `fsync`；
- 继承原文件权限；
- `os.replace` 原子替换；
- 崩溃最多留下一个 `.<name>.*.tmp`，不会留下半个 JSON。

节流：

- 每轮开始保存一次（`open_turn` + 用户消息）；
- 长会话每 `LONG_SESSION_STRIDE=3` 轮保存一次；
- 回合结束 `finalize` 再保存一次；
- `ephemeral` 会话（子代理/计划步骤）不落盘，避免污染 `/resume`。

---

## 7. 失败路径：压缩也会失败

| 失败 | 处理 |
|---|---|
| 摘要模型超时/报错 | 重试一次；仍失败则本回合熔断（3 次），走 L1/L2/硬裁剪 |
| 摘要后仍然超窗 | 分页压缩：每次只摘要一段，直到装下 |
| provider 直接 400 context overflow | 救援压缩最多 2 次；压缩没删掉任何东西就直接失败（再试也一样） |
| 压缩后模型重复调用旧工具 | `dispatcher.guards.reset()`，因为旧结果已经不在请求里，拒绝会让模型无路可走 |
| 压缩把用户指令裁掉 | `pinned` + `_current_instruction` 锚定；L1 的 head 保留开场 |

代码：[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1273-L1281)、[L1343-L1368](file:///workspace/ai_coding/core/agent_loop.py#L1343-L1368)

> 这里有个真实 bug 值得讲：压缩把历史摘要掉之后，"重复调用拒绝"还在生效，但模型看不到被拒绝的那个调用了，于是连续 3 次被拒、24 秒卡死。修法是压缩后重置 guard。

---

## 8. `/compact` 与自动压缩的区别

| | 自动压缩 | `/compact` |
|---|---|---|
| 触发 | 每轮装配时按 ceiling 判断 | 用户主动 |
| 是否改历史 | 不改，只更新 checkpoint / 构造视图 | 会重写 session history（但 L3 持久化仍是安全网） |
| 失败影响 | 降级，回合继续 | 失败不破坏回合 |
| 用途 | 长会话保温 | 用户想立刻省 token / 换话题 |

代码：[compaction.py](file:///workspace/ai_coding/core/compaction.py#L479-L520)

---

## 9. 面试追问与答法

**Q：为什么不直接用一个摘要？**
A：摘要会丢证据，而且每次摘要都要调模型。四层是"成本递增、信息损失递增"的阶梯：L3/L1/L2 都是确定性、零模型调用；只有装不下才 L4。大多数回合根本不会走到 L4。

**Q：压缩会不会让模型"忘记"自己读过某个文件？**
A：会，但有三道补救：① L2 信封保留"用过什么工具、原文在哪"；② L3 持久化路径可 `read`；③ `history_search` 可以按需取回被摘要/裁剪的内容。另外读账本会在压缩后失效，模型不会因为"账本说读过"而被拒绝重读。

**Q：checkpoint 视图和普通摘要的区别？**
A：普通摘要是"把历史替换成摘要"；checkpoint 视图是"摘要 + 未消费的原始消息"。后者保证每条消息要么在摘要覆盖范围内、要么原样在请求里，不会两边都没有。而且视图是每请求构造的，磁盘历史不变。

**Q：怎么保证压缩不会把 tool_calls 和 tool 结果拆开？**
A：最后一步 `sanitize_pairs` 会检查配对；如果裁剪边界落在中间，会把整组（assistant + 所有 tool 结果）一起保留或一起移除。硬裁剪也遵守这个规则。

**Q：为什么 L3 只取末尾连续 tool 段？**
A：因为 L3 是"回合中段"护栏：模型刚跑完一个大命令，输出太大，先落盘再继续。回合结束时最后一条是 assistant，没有"连续 tool 段"，所以不触发——这不是 bug，是设计。

**Q：如果模型窗口是 1M，还需要压缩吗？**
A：需要，但阈值不同。窗口大不代表成本低；而且 1M 窗口下"中间 lost in the middle"更严重。压缩的目的不只是装下，还有"把注意力集中在最近/最相关的内容"。

---

## 10. 一页纸总结

> 四层：L3 大输出落盘 → L1 中段裁剪 → L2 可恢复信封 → L4 LLM 摘要 → 硬裁剪 + 配对修复。
> 历史只追加；压缩只构造每请求视图；checkpoint 覆盖前缀 + 未消费消息，三条不丢不变量。
> 前缀缓存靠"系统提示静态 + 历史只追加 + 只有尾部变化"；实测尾部注入 94%，但整请求比率会随路径漂移，所以测试用布尔不变量。
> 失败路径：摘要失败熔断、400 救援压缩最多 2 次、压缩后重置 guard、被删消息先归档再声明。
