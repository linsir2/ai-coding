# 10 · 可观测与评测：让"它好像能用"变成"我知道它哪里不行"

> 面试用法：收尾题。面试官会问"你怎么知道 Agent 做对了""怎么调 prompt""怎么定位线上问题"。
> 关键句：**"Agent 的调试不能靠看最终回答；要靠每一轮的请求、工具、耗时、token、失败分类，以及可复现的评测。"**

---

## 1. Trace：每回合一条 JSONL

代码：[core/trace.py](file:///workspace/ai_coding/core/trace.py#L1-L120)、[events.py](file:///workspace/ai_coding/core/events.py)

### 1.1 记录什么

| 事件 | 关键字段 | 回答什么问题 |
|---|---|---|
| `IterationStarted` | iteration、max | 这是第几轮 |
| `ContextAssembled` | system_chars、tools_chars、history_*、tail_blocks、estimated_tokens、prefix_shared_ratio、digest | 这次请求由什么拼成 |
| `AssistantMessage` | text、tool_calls、reasoning | 模型说了什么 |
| `ToolStarted/Finished` | name、params、duration、success、error、output preview | 工具跑了多久、成没成 |
| `ToolApprovalRequested` | tool、resource、decision | 人批了什么 |
| `NudgeInjected` | gate、level、reason、chars | 哪个 ladder 说话了 |
| `CompactionEnded` | before/after messages/chars、layer stats | 压缩省了多少 |
| `ModelStepFinished` | latency、usage、model | 这一步花了多少 |
| `Degraded` | component、reason、fallback | 哪个增强层降级了 |
| `TurnFinished` | status、reason、iterations、tokens | 回合为什么停 |

### 1.2 两个硬约束

1. **诚实**：真实 token、真实耗时、真实 fallback；不能用估算冒充实测；
2. **无害**：observer 不能改请求/消息/决策；trace 写失败不能中断回合。

代码注释原话（[trace.py](file:///workspace/ai_coding/core/trace.py#L1-L13)）：

> "it must be honest ... it must be harmless ... it must be safe."

### 1.3 脱敏

落盘前统一过 `Redactor`：

- `sk-[A-Za-z0-9_-]{16,}`；
- `gh[pousr]_...`；
- `AKIA...`；
- PEM 私钥块；
- `Bearer <token>`（≥20 字符）；
- `api_key: xxx` 这类 KV（保留 label，替换值）。

代码：[trace.py](file:///workspace/ai_coding/core/trace.py#L61-L113)

> 面试可讲：trace 会把工具参数原样记下来，而 `config.local.yaml` 里可能有真 key。脱敏不是可选项。

### 1.4 导出

- `/trace`：终端摘要；
- `/export html`：结构化报告（KPI、回合卡片、工具时间线、语法高亮、暗亮切换）；
- `/export otlp`：OTLP span 树，能进 Jaeger/Tempo；
- **确定性**：同输入两次导出字节一致（测试锁住），这样才能 diff / 作为回归基线。

代码：[export_html.py](file:///workspace/ai_coding/core/export_html.py)、[export_otlp.py](file:///workspace/ai_coding/core/export_otlp.py)

---

## 2. 测试：5,121 个 test 函数，分两层

代码：[pyproject.toml](file:///workspace/pyproject.toml#L74-L100)

- `tests/`：单元/集成，默认跑；
- `tests/integration/`：真实 IO（一个进程内）；
- `live` marker：需要外部机制（真实 MCP server），CI 用门控变量跑；
- `--strict-markers`：拼错的 marker 直接报错，避免"以为跑了一层其实没跑"。

### 2.1 测试分布（按关注点）

| 关注点 | 代表测试 |
|---|---|
| 循环 | `test_agent_loop_react.py`、`test_agent_edges.py`、`test_auto_continue.py` |
| 分发/权限 | `test_permissions_confirm.py`、`test_bash_red_lines.py`、`test_guard_*` |
| 压缩 | `test_compaction_*.py`（20+ 个）、`test_context_compression_*.py` |
| 记忆 | `test_memory_*.py`、`test_recall_*` |
| 编排 | `test_scheduler.py`、`test_task_journal.py`、`test_merge_queue.py`、`test_subagent_*` |
| 恢复 | `test_boot_resume.py`、`test_write_ahead.py`、`test_undo_*` |
| 前端 | `ai_coding/frontend/test/`（bun test，R20b 记录 505 通过） |

### 2.2 测试策略

- **纯函数优先**：`TurnPolicy`、压缩阶段、权限规则、BM25 打分都能离线单测；
- **黄金文件**：`tests/golden/` 锁住终态文案、导出字节；
- **变异测试**：`scripts/mutate_r20.py`、`mutate_r21.py` 验证测试真的能发现回归（R20b 记录 25/25 全杀）；
- **真机评测**：不是所有东西都能单测，所以有 eval 脚本。

---

## 3. 真机评测：不是"跑个 demo"，是"有命题、有硬门、有回喂"

### 3.1 全栈任务（eval-05）

命题：让 Agent 从零做一个 TaskFlow（FastAPI + SQLite 后端 + React 前端），要求：

- 后端 pytest ≥6 个全绿；
- 前端 `npm run build` 成功；
- README 写启动步骤。

驱动：无头多轮，每轮后跑两道硬门（pytest / build），失败输出回喂下一轮。

结果：

```text
backend: 11 passed
frontend: ✓ built in 181ms
```

代码：[eval-05-fullstack-task.md](file:///workspace/docs/eval-05-fullstack-task.md)

### 3.2 长任务机制（eval-04）

验证 L3/L1/L2/L4 在真实 10 轮对话里的触发位置和效果；关键发现：

> L3 是**回合中段**守卫，不是回合末守卫；回合结束时最后一条是 assistant，batch 为空，直接返回。

代码：[eval-04-longtask-mechanics.md](file:///workspace/docs/eval-04-longtask-mechanics.md)

### 3.3 竞品对比（eval-07）

对 Claude Code / Codex / OpenCode / dsh 的循环、压缩、权限、子代理做矩阵对比，提炼出"我们选了什么、为什么"。

代码：[eval-07-competitor-analysis.md](file:///workspace/docs/eval-07-competitor-analysis.md)

### 3.4 沙箱验收（eval-08）

- 53 passed, 2 skipped；
- 跳过的是"bwrap 可用时反而不跑"的反向守卫；
- 记录了一个真实事故的 postmortem（H3），包括"测试假绿"的修复。

代码：[eval-08-h3-postmortem.md](file:///workspace/docs/eval-08-h3-postmortem.md)

### 3.5 记忆检索评测

- `scripts/retrieval_cases.py`：可达 R@3 0.99、FP@5 0.46、paraphrase@3 0/46（早期）；
- `scripts/r10_cases.py`：22/22；
- `scripts/memory_cases.py`：11/11；
- 指标是配对增量 + 符号检验，不是单点数字。

代码：[docs/README.md](file:///workspace/docs/README.md#L160-L175)

---

## 4. 关键指标与口径

| 指标 | 数值 | 口径/出处 |
|---|---|---|
| 前缀稳定率（尾部注入） | 94% | 同内容同长度受控测量，[r3](file:///workspace/docs/r3-analysis.md#L221-L229) |
| 前缀稳定率（记忆放系统提示） | 7% | 同上 |
| 整请求前缀比率 | 87% / 87% / 86% / 77% | 随工作区路径长度漂移，[features](file:///workspace/docs/features.md#L575-L580) |
| 记忆 FP@5 | 0.52 → 0.35 | 加 `relative_band` 后，自建语料 |
| 可达 R@3 | 0.85 → 0.99 | 扩大语料后 |
| 改述 R@3 | 0 → 6/46 | 向量 OR 分支 |
| 工具 schema 成本 | ~23.5k 字符 / 26 工具 | [tool_search](file:///workspace/ai_coding/tools/tool_search_tool.py#L1-L7) |
| 全栈任务 | 11 pytest passed + build 成功 | [eval-05](file:///workspace/docs/eval-05-fullstack-task.md) |
| 沙箱验收 | 53 passed / 2 skipped | [eval-08](file:///workspace/docs/eval-08-h3-postmortem.md#L200-L205) |

> 面试提醒：这些数字要带口径。说"FP@5 0.35"不如说"在自建语料上，加相对门禁后 FP@5 从 0.52 降到 0.35"。前者像吹牛，后者像工程师。

---

## 5. 一次真实故障的复盘（面试可讲）

代码/文档：[eval-08-h3-postmortem.md](file:///workspace/docs/eval-08-h3-postmortem.md)、[code-review-2026-11-06.md](file:///workspace/docs/code-review-2026-11-06.md)

### 现象

- 同一回合第二次读刚编辑过的文件，返回旧内容，模型判断"编辑没生效"；
- 根因：WAL 的 replay 在 live turn 也开着。

### 修法

- `allow_replay=resumed`：只有崩溃恢复的回合才回放；
- 增加测试：同回合重复调用必须真的执行；
- 文档记录：WAL 是恢复机制，不是缓存。

### 另一个：压缩后的"重复调用拒绝"

- 压缩把历史摘要掉，模型看不到被拒绝的调用，但 guard 还在拒绝；
- 连续 3 次、24 秒卡死；
- 修法：压缩后 `guards.reset()`。

> 面试可讲：这两个 bug 都说明一件事——**Agent 的状态是耦合的**：WAL、压缩、guard 看起来独立，但它们在"模型看到什么"这件事上互相影响。修 bug 要修"不变量"，不是修"这一行"。

---

## 6. 已知限制（主动说，显得可信）

| 限制 | 影响 | 缓解 |
|---|---|---|
| 无分布式追踪后端 | 只能本地 JSONL / HTML / OTLP 导出 | 导出 OTLP 接 Jaeger |
| 评测语料小 | 指标不能外推 | 配对增量 + 符号检验；换语料重跑 |
| 前端首启需要 bun + 网络 | 离线首次不可用 | 之后复用缓存 |
| bash 仅 Linux | macOS/Windows 不可用 | 明确支持矩阵 |
| 沙箱依赖 bwrap/用户命名空间 | 容器里可能不可用 | enforce 拒绝，warn 显式降级 |
| 5,121 测试不等于全覆盖 | 有些路径只有真机 eval 覆盖 | eval + 变异测试补 |

---

## 7. 面试追问与答法

**Q：你怎么调试一个"模型不听话"的回合？**
A：先看 trace 的 `ContextAssembled`（模型看到了什么）、`ToolStarted/Finished`（它做了什么）、`NudgeInjected`（harness 说了什么）、`TurnFinished`（为什么停）。大多数"不听话"是上下文问题：该看到的没看到，或 tail 块在错误的位置。

**Q：怎么证明压缩没有丢信息？**
A：三层：① 三条不丢不变量 + `compaction_anchor` 指纹；② L2/L3 落盘可恢复；③ `history_search` 可以取回被摘要/裁剪的内容。测试锁住"每条消息要么在请求里、要么被 checkpoint 覆盖"。

**Q：eval 是你自己写的，会不会过拟合？**
A：会，所以评测分三层：单元测试（行为）、黄金文件（文案/字节）、真机 eval（端到端）。真机 eval 用外部可验证的硬门（pytest / build），不是"看起来对"。但我不否认语料小，这是个人项目的边界。

**Q：如果线上用户报"Agent 卡住了"，你怎么查？**
A：先看 `TurnFinished` 有没有；没有就是回合没关（可能是工具挂起/审批未答）；再看 `ToolStarted` 有没有对应的 `ToolFinished`（超时/killpg）；再看 `Degraded`（是不是记忆/压缩把回合拖住了）。所有阶段都有 deadline 和事件。

**Q：为什么导出要"字节一致"？**
A：因为要做回归基线。同输入两次导出不一样，就没法用 diff 判断"这次改动是不是改变了行为"。

---

## 8. 一页纸总结

> Trace 是每回合 JSONL：请求组成、工具、审批、nudge、压缩、降级、终态；observer write-only；落盘前脱敏；HTML/OTLP 导出确定性。
> 测试 5,121 个，纯函数优先 + 黄金文件 + 变异测试 + 真机 eval。
> 指标要带口径：前缀 94% 是受控测量，整请求会漂移；FP@5 0.35 是自建语料。
> 两个真实 bug（WAL 复用、压缩后 guard 未重置）说明 Agent 状态是耦合的，修 bug 要修不变量。
