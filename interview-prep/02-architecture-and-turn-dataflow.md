# 02 · 架构与一次回合的完整数据流

> 面试用法：白板题。先画分层，再画一次回合的时序，最后点出三条不变量。
> 关键句：**"回合是会话历史的一个视图，不是另一份状态。"**

---

## 1. 分层与依赖方向

```text
┌──────────────────────────────────────────────────────────────┐
│ cli.py / server/world.py        组合根：唯一接触所有层          │
│   ├─ ConfigLoader → AppConfig                               │
│   ├─ build_engine_from_config → ChatEngine                   │
│   ├─ build_tool_registry → tools + gate + scheduler          │
│   └─ AgentLoop(engine, sessions, registry, gate, ...)        │
└──────────────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────┐   ┌───────────────────┐   ┌──────────────┐
│ core/             │   │ tools/            │   │ security/    │
│ AgentLoop         │──▶│ BaseTool/Registry │──▶│ Sandbox      │
│ Dispatcher        │   │ 36 个工具          │   │ PermissionGate│
│ Compactor         │   │                   │   │ Approval     │
│ Scheduler         │   └───────────────────┘   └──────────────┘
│ SubAgentRunner    │            │                     │
└───────────────────┘            │                     │
        │                        ▼                     ▼
        │              ┌───────────────────┐   ┌──────────────┐
        │              │ ai/ ChatEngine    │   │ memory/      │
        │              │ 只跑一步           │   │ BM25/召回     │
        │              └───────────────────┘   └──────────────┘
        ▼
┌──────────────────────────────────────────────────────────────┐
│ domain/  纯 dataclass：ChatMessage / TaskState / SessionData  │
│          被所有层依赖，自己不依赖任何层                          │
└──────────────────────────────────────────────────────────────┘
```

依赖规则（[docs/architecture.md](file:///workspace/docs/architecture.md#L34-L37)）：

- `domain` 不被任何层反向 import；
- `config` / `infra` 只依赖 `domain` 和标准库；
- `ai` 只依赖 `domain`，**不依赖 `tools`**（工具 schema 由调用方以 `list[dict]` 传入，否则 `ai ↔ tools → security` 成环）；
- `core` 是唯一同时编排各层的层；
- `cli` / `server/world.py` 是组合根，策略在这里决定，机制层保持中立。

> 面试可讲：这条依赖方向不是洁癖，是为了**可测试性**。`TurnPolicy` 不 import 任何 IO，所以能用一张表枚举 19 种决策；`Compactor` 不 import 事件循环，所以压缩阶段可以离线跑单测。

---

## 2. 组合根：谁决定策略

`build_world()` 做五件事（[docs/architecture.md](file:///workspace/docs/architecture.md#L77-L110)）：

1. 读配置（用户层 + 项目层，项目层的执行类字段默认被过滤）；
2. 建引擎（`ChatEngine` 的唯一实现是 `OpenAIChatEngine`，换模型只换配置）；
3. 建工具注册表（沙箱、文件状态跟踪、36 个工具、MCP、技能）；
4. 建 `AgentLoop`（注入 engine、sessions、registry、gate、approval、compactor、memory、skills、trace、guards、hooks）；
5. 起 IPC 服务 + 起前端（bun + OpenTUI）。

两条关键接线规则：

- **审批策略在组合根决定**：`build_world` 显式传 `CLIApprovalCallback`，provider 由 `handlers._wire_approval` 装到 IPC 服务端——前端的审批面板把答案作为 server-initiated request 的应答发回。
- **权限门属于分发器，不属于注册表**：注册表只装工具；门与回调由 `AgentLoop` 注入。

---

## 3. 一次回合的完整时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant L as AgentLoop
    participant P as TurnPolicy
    participant A as RequestAssembler
    participant E as ChatEngine
    participant D as ToolDispatcher
    participant S as SessionService

    U->>L: process_input(session, input)
    L->>L: _begin_turn：绑 observer/trace、turn+1、重置 per-turn 状态
    L->>L: 开回合标记 open_turn + 首存（含用户消息）
    L->>L: 回合快照（git stash create + refs 固定）
    L->>L: deadline = now + turn_timeout（plan-implementing 则无墙钟）
    loop 每一轮 iteration
        L->>P: decide_next_iteration(TurnSnapshot)
        P-->>L: ITERATE / NUDGE / FINISH
        alt NUDGE
            L->>L: 注入 [task-gate]/[strategy-gate]（持久化）+ checkpoint
        else ITERATE
            L->>A: assemble()
            A->>A: compress(历史副本) + 指令 + 尾部四块
            A-->>L: request / history / instructions
            L->>E: step(request, tools, instructions)
            E-->>L: StepResult(text, tool_calls, finish_reason, usage)
            alt 有 tool_calls
                L->>D: dispatch_batch(calls, ctx, deadline)
                D->>D: 权限门 → 审批 → 并发执行 → 结果配对
                D-->>L: DispatchOutcome[]
                L->>L: 回写 tool 消息 + 记录读/写账本 + checkpoint
            else 无 tool_calls
                L->>P: decide_after_step(snapshot)
                P-->>L: NUDGE 或 FINISH
            end
        end
    end
    L->>L: _finish_turn：digest + handoff + 持久化 + 异步记忆收割 + turn.end hook
    L-->>U: outcome.text / handoff
```

### 3.1 开回合（`_begin_turn`）

代码：[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1618-L1783)

它做九件事，全部"不是决策"，所以放在循环外面：

1. 绑定 observer / trace（UI 和轨迹）；
2. 追加用户消息（resume 时 `append_user=False`，不重复追加）；
3. 记住本轮指令（`_current_instruction`），压缩时要把这条锚住；
4. `turn_count += 1`（resume 是同一回合，不递增）；
5. 初始化/复用 `TaskState`（goal 只在空/过短时被新输入替换，避免把"后端测试没过"当成新目标）；
6. 重置 per-turn 状态：continuations、intervention_state、live_context_tokens、guards、compaction_failures、thinking_retries、claim_retries、read_repeats；
7. 写 `open_turn = turn_count` 并**立刻保存一次**——崩溃后恢复需要看到用户输入和"回合开着"这个事实；
8. 记录 git branch，跑 `turn.start` hook；
9. 计算 deadline：`plan_implementing` 时**没有墙钟**（否则长计划会被切断），否则 `turn_timeout_seconds`。

### 3.2 每轮决策（`TurnPolicy`）

代码：[turn_policy.py](file:///workspace/ai_coding/core/turn_policy.py#L56-L130)

`TurnPolicy` 是纯函数：不 IO、不 asyncio、不发事件。输入 `TurnSnapshot`，输出三选一：

- `ITERATE`：继续下一轮；
- `NUDGE`：注入一段合成用户消息（"你还有未完成项""换个策略""先做静态检查"），再继续；
- `FINISH`：结束回合，带 reason 和 note。

它看的计数器（都由 `TurnBooks` 喂进来，自己不数）：

| 计数器 | 作用 |
|---|---|
| `iteration` / `tokens_spent` | 迭代预算、token 预算 |
| `open_items` | todo 未完成项 → todo_aware 停止策略 |
| `failed_streak` | 连续失败 → strategy ladder |
| `stall_iterations` | 连续无进展 → 提前收尾 |
| `search_streak` | 连续只读检索、没有行动 → search ladder |
| `fatigue_index` | 错误累积的"疲劳值" → fatigue ladder |
| `continuations` | 预算用尽但还有未完成项 → 自动续一轮（最多 3 次） |

### 3.3 组装（`RequestAssembler.assemble`）

代码：[request_assembly.py](file:///workspace/ai_coding/core/request_assembly.py#L559-L615)

顺序是硬不变量：

```text
compress(session.messages)        # 只构造副本/视图，不改历史
  → 拼 instructions（系统提示 + 项目说明 + 方法段 + 技能目录）
  → 注入四个易失尾部块（memory / task / hook / digest）
  → 交给 engine.step()
```

尾部四块的细节在 [06-上下文工程](file:///workspace/interview-prep/06-context-engineering.md)。

### 3.4 模型调用（`_model_step`）

代码：[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L3071-L3179)

- 只调一次 `engine.step()`，受剩余 deadline 约束；
- 记录 latency、usage、`live_context_tokens`（下一轮压缩闸门用）；
- 只有 `text` 没有 `tool_calls` → `ThinkingOnlyStepError`（一次补救机会）；
- 什么都没有 → `EmptyStepError`（一次静默重试）；
- 正常 → 追加 assistant 消息到会话。

### 3.5 工具执行（`_run_tools` → `dispatch_batch`）

代码：[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L2378-L2736)、[dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L269-L333)

细节在 [04-工具系统与分发](file:///workspace/interview-prep/04-tools-and-dispatch.md)。这里只记三件事：

- 每个 `tool_call` 必有一条结果（拒绝、超时、STOP、截断都要有）；
- 结果按模型声明的顺序回写；
- 回写后更新读账本 / 写回执 / checkpoint，再进入下一轮。

### 3.6 关回合（`_finish_turn` → `TurnCloser.close`）

代码：[turn_close.py](file:///workspace/ai_coding/core/turn_close.py#L1-L17)、[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1978-L2037)

- `TurnOutcome.text` **永不改写**；handoff 是 harness 写的，只在模型没话说时出现；
- 每回合都追加 digest（下一轮 `<working-memory>` 的输入）；
- 持久化会话；
- 异步记忆收割（不阻塞用户看到回复）；
- 触发 `turn.end` hook；
- 视情况调度 skill_review。

---

## 4. 三条必须守住的不变量

### 不变量 1：历史只追加，压缩只改副本

- `session.messages` 只 append；
- `compress()` 接收列表、返回新列表，绝不 mutate 调用方（[context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L1-L10)）；
- 每轮请求都是"历史 + checkpoint 视图 + 尾部"的新组装。

**为什么**：这样"回放对话"和"压缩历史"不会互相打架；崩溃后磁盘上的历史仍然是完整的。

### 不变量 2：唯一允许变化的是尾部

- 系统提示在会话内逐字节静态；
- 历史只追加；
- memory / task / hook / digest 四个块每轮重新渲染，放在历史之后。

**为什么**：provider 的 prefix cache 按字节前缀命中。尾部之前的任何变化都会让整段缓存失效。实测：记忆放系统提示，前缀命中 7%；放尾部，94%（[features.md](file:///workspace/docs/features.md#L562-L580)）。

### 不变量 3：回合终态是结构化的，不是异常字符串

- `TurnStatus`：`COMPLETED` / `MAX_ITERATIONS` / `TIMEOUT` / `BUDGET` / `STOPPED` / `ABORTED` / `ERROR`；
- 每个终态都带 reason 和（可选的）note；
- 失败分类：模型调用失败分三类（换模型能救 / 压缩能救 / 谁都救不了），见 [03-Agent Loop](file:///workspace/interview-prep/03-agent-loop.md)。

**为什么**：UI 要显示"为什么停"，恢复逻辑要判断"能不能接着跑"，评测要统计"失败在哪一类"。字符串做不到这些。

---

## 5. 事件与观察：write-only 的旁路

`LoopObserver` 是唯一的观察口（[events.py](file:///workspace/ai_coding/core/events.py)）：

- 事件包括 `IterationStarted`、`AssistantMessage`、`ToolStarted/ToolFinished`、`ToolApprovalRequested`、`NudgeInjected`、`ContextAssembled`、`CompactionEnded`、`TurnFinished`、`Degraded` 等；
- observer 是 **write-only**：它不能改请求、改消息、改决策（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L14-L22) 的注释明确写了）；
- `Braid` 可以把多个 observer 编在一起（UI + trace + 测试）；
- observer 抛异常不能中断回合。

> 面试可讲：这是"可观测性不能反过来影响行为"的工程约束。很多项目在 observer 里做副作用，最后调试时发现"打开日志就复现不了"。

---

## 6. 目录与职责速查

| 目录 | 职责 | 关键入口 |
|---|---|---|
| `domain/` | 纯数据契约 | `ChatMessage`、`TaskState`、`SessionData`、`TurnDigest` |
| `config/` | Pydantic 配置 + YAML 分层 | `ConfigLoader`、`AppConfig` |
| `infra/` | 标准库封装 | `deadline`、`subprocess_runner`、`file_utils` |
| `security/` | 失败关闭的安全层 | `Sandbox`、`PermissionGate`、`ApprovalCallback` |
| `tools/` | 工具契约 + 实现 + 注册表 | `BaseTool`、`ToolRegistry`、`build_tool_registry` |
| `ai/` | 引擎端口 + OpenAI 实现 | `ChatEngine`、`OpenAIChatEngine`、`toolcalls` |
| `core/` | 编排与增强 | `AgentLoop`、`ToolDispatcher`、`Compactor`、`Scheduler` |
| `service/` | 会话读写（原子） | `SessionService.save/load` |
| `memory/` | 记忆检索/提取/聚合 | `MemoryService`、`relevance` |
| `app/` | 命令分发与行式输出 | `handle_input`、`DialogueConsole` |
| `server/` | IPC 服务端 | `IpcService`、`handlers`、`launcher` |

---

## 7. 面试追问预演

**Q：为什么把 TurnPolicy 抽成纯函数？**
A：因为它是最容易出错、也最需要被穷举的部分。纯函数可以用一张表枚举"迭代到顶 / 时间到 / token 到顶 / 有未完成项 / 连续失败 / 连续只读"的组合，测试不需要起事件循环，也不会因为 IO 抖动而 flaky。

**Q：为什么回合结束要"先关账再抛异常"？**
A：一个回合如果直接抛出去，`open_turn` 会留在磁盘上，下次启动会提示恢复一个已经不存在的回合，digest 也不会写。所以 `_run_turn` 的 `except` 里先把 outcome 设成 failed，`finally` 清 WAL，再 `_finish_turn`，最后才把异常抛给调用方（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1568-L1616)）。

**Q：observer 能不能用来做权限判断？**
A：不能。权限是 dispatcher 的职责，observer 是 write-only 的旁路。把两者混在一起，会出现"UI 没连上就不审批"的隐蔽耦合。

**Q：如果让你把这个架构搬到 Web 多租户，你改哪里？**
A：三处：① `SessionService` 从本地目录换成带租户隔离的存储；② `ExecutionSlotPool` 从进程内信号量换成跨进程配额；③ 沙箱从 bwrap 换成容器/微虚拟机，并把 workspace 挂载变成 per-tenant。循环、分发、压缩、记忆这些核心单元不需要改，因为它们只依赖 `SessionData` 和 `ToolContext`。
