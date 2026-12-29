# 03 · 自研 ReAct 循环：一个回合到底怎么跑

> 面试用法：这是最高频的深挖点。面试官会问"你的 Agent 循环怎么写的""怎么防止死循环""上下文爆了怎么办""模型只思考不回答怎么办"。
> 关键句：**"循环只有三拍：决策、调用、执行；所有'聪明'都在循环外面，循环本身必须能一眼读完。"**

---

## 1. 循环长什么样（伪代码）

代码：[agent_loop.py `_run_turn`](file:///workspace/ai_coding/core/agent_loop.py#L1030-L1616)

```python
async def _run_turn(session, user_input, ...):
    frame = await self._begin_turn(...)          # 开回合：计数、快照、hook
    books = TurnBooks()                          # 回合账本：所有计数器
    previous_request = None

    while True:
        index += 1
        snapshot = books.snapshot(index, tokens_spent, open_items, ...)
        decision = self.policy.decide_next_iteration(snapshot, budget_expired)

        if decision.action is FINISH:
            outcome = terminal_outcome(decision, ...)
            break

        if decision.action is NUDGE:
            session.add_message(user_message(decision.inject, synthetic=True))
            books.nudge_pending = True
            self.closer.checkpoint(session, index)
            continue

        assembled = await self.assembler.assemble(...)   # 压缩 + 指令 + 尾部
        step = await self._model_step(...)               # 只调一次模型

        if not step.tool_calls:
            if self._reject_unsupported_claims(...):     # 引用没读过 → 纠正一次
                continue
            decision = self.policy.decide_after_step(books.snapshot(...))
            if decision.action is FINISH:
                outcome = TurnOutcome(COMPLETED, text=step.text, ...)
                break
            session.add_message(user_message(decision.inject, synthetic=True))
            continue

        outcomes = await self._run_tools(step, ...)      # 分发 + 回写 + checkpoint
        if any(o.halted for o in outcomes):              # 用户按了 STOP
            outcome = stopped_outcome(...)
            break

    return await self._finish_turn(...)                  # digest + handoff + 持久化
```

**面试时先讲这个骨架，再逐层加细节。** 不要在开头就讲 3,918 行里的边界情况。

---

## 2. 三拍分别负责什么

### 第一拍：决策（TurnPolicy）

不是"模型说继续就继续"，而是 harness 先判断：

| 条件 | 决策 | 为什么 |
|---|---|---|
| 迭代数到顶 | FINISH（`MAX_ITERATIONS`） | 防死循环的硬边界 |
| 墙钟到期 | FINISH（`TIMEOUT`） | 有些调用永远不返回，迭代数管不住 |
| token 预算到顶 | FINISH（`BUDGET`） | 上下文是花费，不只是窗口 |
| todo 还有未完成项 | NUDGE（`[task-gate]`） | 模型容易"讲完了但没做" |
| 连续失败 ≥ 2 | NUDGE（`[strategy-gate]`） | 换个做法，而不是重复同一招 |
| 连续只读检索 ≥ 4 | NUDGE（`[search-gate]`） | 防"只看不做"；L2 时直接跑静态检查 |
| 连续无进展 ≥ 3 | FINISH（`no progress`） | 提前收尾，别烧钱 |
| 预算用尽但还有未完成项 | NUDGE（`continue unfinished work`） | 自动续一轮，最多 3 次 |

代码：[turn_policy.py](file:///workspace/ai_coding/core/turn_policy.py#L56-L130)
默认值：`AIConfig.max_tool_iterations=100`（`TurnPolicyConfig` 里的 10 是"设置对象没这个字段"时的兜底）、`max_todo_nudges=2`、`failed_streak_threshold=2`、`stall_iterations=3`、`max_auto_continuations=3`、`search_streak_threshold=4`。

> 细节：NUDGE 注入的是 `user` 角色的 synthetic 消息，**会落盘**。原因写在代码注释里：它是一条真实改变模型行为的指令，回放对话时如果丢了它，语义就断了（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1169-L1173)）。
> 而 `<task-state>` / memory / hook 这些块**不落盘**，因为它们描述的是"当前计数器"，不是对话内容。

### 第二拍：调用（`_model_step`）

只做一件事：`engine.step(request, tools, instructions, on_delta)`。
但围绕它有一圈必须处理的失败：

| 失败 | 处理 | 为什么 |
|---|---|---|
| 模型只输出 thinking，没有 text/tool_calls | 一次补救：注入"请直接给最终答案" | 有些 provider 把答案放 reasoning 里；直接判失败会误杀 |
| 空 step（什么都没有） | 一次静默重试，同一请求 | 网络/网关偶发；第二次还空才失败 |
| 上下文超长（400） | 最多 2 次救援压缩，压缩后重跑本轮 | 已经付了整个回合的钱，不能整个丢掉 |
| 流已经吐字后断流 | 不重试整个请求，改为"请继续" | 重试会重复已显示文本；失败会丢掉用户已看到的一半 |
| 限流 / 5xx / 网络 / 认证 | 按 `fallback_models` 在本回合换模型 | 换模型能解决；上下文超长不换模型（换谁都超） |
| 请求本身非法 / 换谁都失败 | `ERROR` 终态，保留轨迹 | 不掩盖 |

代码：[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1287-L1383)

### 第三拍：执行（`_run_tools`）

分发器负责权限、审批、并发、超时、结果配对；循环负责回写、账本、checkpoint。
详见 [04-工具系统与分发](file:///workspace/interview-prep/04-tools-and-dispatch.md)。

---

## 3. 预算体系：四道闸门

| 闸门 | 配置 | 默认 | 作用 |
|---|---|---|---|
| 迭代数 | `ai.max_tool_iterations` | 100（AIConfig 默认；≤0 = 不设上限） | 防死循环 |
| 回合墙钟 | `ai.turn_timeout_seconds` | 1800s（代码）/ 600s（示例） | 防"永远不返回"的调用 |
| token 预算 | `ai.turn_token_budget` | 0（关） | 限制"重发上下文"的累计花费 |
| 单工具 | `tool.max_duration_seconds` | 各工具自定 | `min(自身上限, 剩余回合预算)` |

> 面试可讲：**迭代数不是时间**。一次 `pytest` 可能跑 10 分钟，迭代数只数了 1；一次网络请求可能永远不返回，迭代数也管不住。所以必须有墙钟，且墙钟包含审批等待时间（代码注释明确写了）。

`Deadline` 的实现（[infra/deadline.py](file:///workspace/ai_coding/infra/deadline.py)）：

- `Deadline.after(seconds)` 记录绝对时间；
- `run_with_deadline(coro, timeout)` 包一层 `asyncio.wait_for`；
- 超时抛 `DeadlineExpired(label, timeout)`，带"哪个阶段超的"；
- 子进程超时走 `killpg`，不是只杀父进程（见 04）。

---

## 4. 终态：七种，不是"成功/失败"

代码：[domain/loop.py](file:///workspace/ai_coding/domain/loop.py)、[turn_close.py](file:///workspace/ai_coding/core/turn_close.py#L65-L135)

| 终态 | 触发 | UI 该显示什么 |
|---|---|---|
| `COMPLETED` | 模型自己停 + 策略允许 | 正常回答 |
| `MAX_ITERATIONS` | 迭代到顶 / ladder 收尾 | "迭代预算用尽"，附 handoff |
| `TIMEOUT` | 墙钟到期 | "超时"，保留已产出文本 |
| `BUDGET` | token 预算到顶 | "预算用尽" |
| `STOPPED` | 用户在审批里选 stop | "你停止了回合" |
| `ABORTED` | Esc / 取消 | "已中断"，保留部分工作 |
| `ERROR` | 模型调用/空 step/只思考不回答 | 具体原因，不是 "EmptyStepError" |

**handoff 的设计**：如果回合没有可展示的文本（预算用尽、超时），harness 会写一段"我做到哪、还差什么"的交接，而不是返回空字符串。`TurnOutcome.text` 不被改写，handoff 是另一个字段——这样调用方能区分"模型说的"和"harness 说的"（[turn_close.py](file:///workspace/ai_coding/core/turn_close.py#L1-L17)）。

---

## 5. 降级哲学：best-effort vs fatal

代码注释把这条写成了四句话（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L14-L22)）：

- memory / compaction / tracing / hooks 是 **best-effort**：失败就降级，并发 `Degraded` 事件说明"哪一层、为什么、退到了什么"；
- 模型调用失败是 **fatal**（除了上下文超长可救援）：没有模型就没有回合；
- observation 是 **write-only**：永不改变请求/消息/决策；
- 尾部是**唯一**允许在迭代间变化的区域。

> 面试可讲：这四条不是口号，是测试锁住的。比如 `test_agent_loop_optional_components.py` 会注入一个抛异常的记忆服务，断言回合仍然完成、并且发出 `Degraded`。

---

## 6. 几个容易讲错的细节

### 6.1 "自动续轮"不是无限续

`max_auto_continuations=3`。当预算用尽但 todo 还有未完成项时，策略允许再开一轮，并把 `session.continuations += 1`、`index` 重置。代码里有一段注释解释为什么必须重置 index：不重置的话，新一轮第一轮就看到"预算耗尽"，模型一次都不会被调用（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1175-L1183)）。

### 6.2 "nudge 不能叠加"

同一时刻只允许一个 pending nudge。代码里有个真实 bug 记录：某个 gate 在 cleared/reset 状态下反复重新武装，导致 50.9k 字符的疲劳 gate 消息、然后 9.7k 字符的策略 gate 消息。修法是 `if decision.action is NUDGE and books.nudge_pending: decision = ITERATE`（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1131-L1139)）。

### 6.3 引用校验：答案里引用的代码必须真的读过

`_reject_unsupported_claims` 在模型给出最终答案时检查 `path:line`：

- 支持两种引用：行号引用（必须落在读账本的某个区间内）和路径引用（必须被 read/grep/glob 见过）；
- 只给一次纠正机会；
- 只在"还有下一轮"时触发，否则纠正了也看不到（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1385-L1399)）。

> 这是"减少幻觉"的工程手段：不是让模型"别幻觉"，而是让**没读过的引用无法通过**。

### 6.4 计划实现回合没有墙钟

`session.plan_implementing = True` 时 `deadline=None`。原因：一个长计划可能在某个 item 上跑很久，墙钟会把它拦腰截断，而 plan 执行器存在的意义就是消除这种打断。它仍然受上下文窗口、压缩、PRE ladder、模型自停和 goal 轮数上限约束（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1767-L1777)）。

---

## 7. 面试追问与答法

**Q：为什么不用 LangGraph 的状态机？**
A：状态机能表达"节点和边"，但表达不了我需要的三件事：① 工具审批是并发屏障；② 上下文压缩是"每请求视图"而不是状态迁移；③ 崩溃恢复需要 WAL + journal，而不是把整个图序列化。用 LangGraph 我会多一层抽象，却仍然要在节点里写这些逻辑。

**Q：循环里最容易被忽略的 bug 是什么？**
A：**结果配对**。模型返回 3 个 tool_calls，其中 2 个被拒绝、1 个超时，如果只回写成功的那条，下一次请求会因为"tool_calls 没有对应 tool 消息"直接 400。分发器对每个 call 都产出 `ToolResult`，包括 `skipped` 和 `denied`。

**Q：模型一直说"我完成了"但 todo 没做完，怎么办？**
A：两层：① `TurnPolicy` 的 todo-aware 停止策略会注入 `[task-gate]`，最多 2 次；② 完成门禁要求 todo 项有文件回执或 verify 通过，模型不能只凭一句话把项标完成（见 09）。

**Q：如果模型每轮都调用同一个工具，你怎么发现？**
A：`DuplicateCallGuard` 按 `(tool, params)` 指纹计数；但它是**建议式**的，只在 strategy/fatigue ladder 的 L2 窗口打开时才硬拒。原因是"重复读同一个文件"有时是合理的（文件被改了）；一刀切拒绝会误伤。

**Q：你怎么知道循环没有偷偷多调模型？**
A：`TurnReporter.report_step` 每个模型步记一次，`TurnBooks` 记 iteration，trace 里有 `ModelStepFinished`。测试 `test_agent_loop_react.py` 断言"一次 process_input 的模型调用次数"。

**Q：为什么把 policy 和 loop 分开，而不是写在一个类里？**
A：因为 R6 曾经把 policy 长回一个 228 行的方法里，后来不得不拆出来（代码注释原话：*"A loop you cannot read is not 'ours' any more"*）。纯函数让 19 条决策表可以逐条测，不用起 loop。

---

## 8. 一页纸总结

> 循环 = 开回合 → `while`：策略决策 → 组装 → 单步模型 → 有工具就分发/回写/落盘，没工具就决定收尾 → 关回合。
> 四道预算（迭代/墙钟/token/单工具），七种终态，三类模型失败，四类 best-effort 降级。
> 防死循环靠 policy + guard；防上下文爆靠四层压缩；防结果不配对靠 dispatcher；防状态丢失靠 WAL + journal。
