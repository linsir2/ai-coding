# 08 · 多智能体编排：subAgent、槽位、worktree、单写者合并与崩溃恢复

> 面试用法：简历第一主打。面试官会连环问"子代理怎么隔离""合并怎么保证不冲突""父代理崩了子任务怎么办""怎么取消一棵树"。
> 关键句：**"子代理不是'再开一个对话'，而是一个有契约、有配额、有隔离、有日志、有租约的任务。"**

---

## 1. 为什么要多智能体（而不是一个循环干到底）

| 场景 | 单循环的问题 | 子代理的收益 |
|---|---|---|
| 并行调研 3 个方向 | 串行，上下文互相污染 | 3 个只读子代理并行，父级只收结构化结论 |
| 大重构拆模块 | 一个上下文装不下 | 每个子任务独立 worktree，独立上下文 |
| 长任务后台跑 | 父回合被阻塞 | 后台 spawn，父级继续干别的，结果通过 notice 回来 |
| 失败隔离 | 一个工具炸了整个回合 | 子代理失败只返回错误包，父级决定重试/换路 |

代码：[core/subagent.py](file:///workspace/ai_coding/core/subagent.py)、[core/scheduler.py](file:///workspace/ai_coding/core/scheduler.py)

---

## 2. 契约：父 → 子 → 父

### 2.1 父 → 子：`SubagentTask`

代码：[domain/subagent.py](file:///workspace/ai_coding/domain/subagent.py#L189-L247)

```python
@dataclass(frozen=True)
class SubagentTask:
    brief: SubagentBrief          # objective / scope / context / constraints
    context_mode: str | None      # "full" | "task_only"
    agent: str | None             # 用哪个 agent（build/plan/explore/...）
    readonly: bool = False        # 硬只读
    isolate: bool = True          # 是否 worktree
    output_schema: dict | None    # 结论的 JSON schema
```

`SubagentBrief.render()` 的规则：只有 objective → 原样返回（不包 `[TASK]` 信封）；有 scope/context/constraints → 用冻结的信封渲染。

`context_mode`：

- `full`：子代理看到父级历史（默认）；
- `task_only`：只看到 brief，父级历史不复制。fan-out N 个研究子代理时用这个，避免把父历史复制 N 份。

### 2.2 子 → 父：`SubagentResult` / `AgentPacket`

代码：[domain/subagent.py](file:///workspace/ai_coding/domain/subagent.py#L267+)、[docs/subagent-handoff-contract.md](file:///workspace/docs/subagent-handoff-contract.md)

核心字段：

| 字段 | 含义 |
|---|---|
| `status` | completed / failed / cancelled / timeout / blocked |
| `conclusion` | 子代理的最终文本（截断到 `max_subagent_conclusion_chars=4000`） |
| `facts` | 按 `output_schema` 解析出的结构化结论 |
| `schema_valid` | 是否符合 schema |
| `changed_paths` | 子代理改了哪些文件（父级记账用） |
| `branch` / `commit` / `base_commit` | worktree 隔离时的产物 |
| `usage` | token 用量 |
| `truncated` | 结论是否被截断 |

**关键设计**：schema 不合法不会丢掉结论——原始 `conclusion` 永远保留，`facts` 解析失败只是 `schema_valid=False`。代码注释原话："a bad brace must not kill an hour of work."

### 2.3 结构化 JSON 结论怎么校验

- 子代理被要求输出 JSON；
- 父级用 `output_schema` 解析；
- 解析失败 → `facts` 为空 + `schema_valid=False`，但 `conclusion` 还在；
- 父级可以决定"重试一次 / 用原始文本"。

> 面试可讲：这是"结构化输出"的务实做法。严格要求 schema 会让子代理在格式上反复挣扎；保留原文 + 标记合法性，父级才有选择。

---

## 3. 调度：TaskRequest / Scheduler / TaskRegistry

### 3.1 三者职责

| 组件 | 职责 | 不做什么 |
|---|---|---|
| `TaskRequest` | 一次委派的不可变请求：id、task、kind（child/fanout）、origin_session、parent_span、idempotency_key、payload_digest | 不执行、不排队 |
| `Scheduler` | 身份与生命周期：幂等、槽位、执行 child、写 journal、注册 view、合并、取消树、恢复 | 不实现子代理内部循环 |
| `TaskRegistry` | 只读投影：`/tasks`、`list_agents`、`subagent_list` 看到的状态 | 不持有执行状态 |

代码：[domain/orchestration.py](file:///workspace/ai_coding/domain/orchestration.py#L43-L87)、[scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L104-L160)、[task_registry.py](file:///workspace/ai_coding/core/task_registry.py#L25-L97)

### 3.2 前台 vs 后台

| | 前台 `run()` | 后台 `spawn()` |
|---|---|---|
| 调用 | `await scheduler.run(request)` | `scheduler.spawn(request)` 返回 `(task_id, run_id)` |
| 槽位 | `acquire`（排队等待） | `try_reserve`（池满直接 `SubAgentPoolFull`） |
| 父回合 | 阻塞等待 | 不阻塞，结果通过 notice/inbox 回来 |
| 适用 | 需要立刻用结论 | 长任务、并行调研 |

代码：[scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L152-L314)

### 3.3 槽位池（ExecutionSlotPool）

代码：[execution_slots.py](file:///workspace/ai_coding/core/execution_slots.py#L1-L20)

- 一个池子，三类消费者：工具并发组、子代理、fan-out；
- `max_slots` 默认 `max_concurrent_subagents=3`；
- `acquire` 排队等待；`try_reserve` 池满即失败；
- `slot_held` ContextVar：已经持有槽位的嵌套调用不再申请第二个，避免 `slots=1` 时死锁；
- 模型步不占槽位。

> 面试可讲：为什么工具组也占槽位？因为它们和子代理抢的是同一台机器的 CPU/IO。分开计数会让"4 个并发 read + 3 个子代理"变成 7 个并发，实际资源是共享的。

---

## 4. worktree 隔离：写操作不落在主树

代码：[worktree.py](file:///workspace/ai_coding/core/worktree.py)、[subagent.py](file:///workspace/ai_coding/core/subagent.py#L507-L609)

### 4.1 规则

```python
should_isolate = isolate and not readonly
```

- 写子代理：默认 `isolate=True` → 创建临时 git worktree；
- 只读子代理：**不隔离**，读的是活工作区（worktree 是 HEAD 快照，只读子代理读快照没有意义）；
- 非 git 仓库：`worktree_unavailable` 降级（发 `Degraded`），在主工作区跑；
- 创建失败：`worktree_create_failed` 降级。

### 4.2 生命周期

```text
create(临时 worktree, 基于当前 HEAD)
  → 子代理在 worktree 里跑（cwd 绑定）
  → 成功：commit 改动，返回 branch / commit / base_commit
  → 失败：清理 worktree
  → 退出：强制清理（防止孤儿）
```

### 4.3 为什么用 worktree 而不是"复制目录"

- git 原生，零额外依赖；
- 子代理的改动是一个 commit，天然可 diff、可回滚、可合并；
- 不复制 node_modules / .venv 等大目录（worktree 共享对象库）。

> 面试可讲：worktree 不是"沙箱"，它只隔离**文件系统视图**；进程沙箱仍然由 bwrap 负责。两者是正交的。

---

## 5. 合并：单写者队列，只 fast-forward

代码：[merge_queue.py](file:///workspace/ai_coding/core/merge_queue.py#L1-L120)、[scheduler.py `merge`](file:///workspace/ai_coding/core/scheduler.py#L410-L600)

### 5.1 流程

```text
merge_agent(target)
  → Scheduler._merge_source：解析 branch / base_commit / commit，检查任务已 settle
  → MergeQueue.enqueue：一个 worker、一个 FIFO、容量 32
  → 在临时 worktree 里"证明"候选：
        checkout base + merge --no-commit 候选分支
        跑 verify_cmd（可选，超时 120s，输出截断 4k）
        检查冲突
  → WriteCoordinator 占住主工作区（单写者）
  → git merge --ff-only 到主树
  → 记录 merge_queued / merging / merged / merge_failed 到 journal
```

### 5.2 为什么只 fast-forward

- 不做自动三方合并：冲突语义复杂，自动合可能产生"看起来能编译但语义错了"的结果；
- 候选分支必须基于当前主树 tip（`base_commit` 匹配），否则拒绝，让父级重新决定；
- 这样合并是**可证明的**：主树要么完全包含子分支，要么没动。

### 5.3 冲突处理

- 临时 worktree 里预演合并，冲突路径记录在 `outcome.conflicting_paths`；
- 状态 `merge_conflict`；
- 不自动重试（文档明确：no automatic retries after a conflict）；
- 父级/用户决定：rebase、手动解决、丢弃。

> 面试可讲：这是"悲观但可证明"的合并策略。自动合并看起来很智能，但一旦出错，代价是主树处于半合并状态；fast-forward + 预演把风险挡在主树之外。

### 5.4 写协调

- `WriteCoordinator` 按 `(root, path)` 占位；
- merge 是"整棵树"级别的写，用 `*` 占住 root；
- 前台工具在 `finally` 释放；后台作业不持生命周期锁（已知边界）。

---

## 6. 持久化与恢复：journal + lease/fence + 幂等键 + cancel tree

### 6.1 TaskJournal

代码：[task_journal.py](file:///workspace/ai_coding/core/task_journal.py#L1-L181)

- 每个 spawning session 一个 JSONL：`<workspace>/.ai-coding/tasks/<session>.jsonl`；
- append-only；写前检查最后一行是否有换行，没有就先补一个（修复崩溃留下的半行）；
- 读时跳过不可解析的行；
- 折叠规则：每个 task 最后一条事件胜出；但 `pending` 在 `settled` 之后会重新打开（mailbox 后续还没跑）；
- 终态事件：`settled` / `cancelled` / `stopped` / `closed` / `merged` / `merge_skipped` / `merge_failed`。

事件类型：`queued`、`running`、`pending`、`settled`、`cancelled`、`stopped`、`closed`、`merge_queued`、`merging`、`merged`、`merge_failed`。

### 6.2 lease / fence

代码：[scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L760-L940)

- 每次 claim：`fence += 1`，`lease_until = now + ttl`；
- 所有结算都带 `fence`；`accepts(task_id, fence)` 检查"这个结算是否还拥有任务"；
- 过期结算（旧 fence）被丢弃，不会把新 run 的状态覆盖；
- 一个 reaper 周期性检查 lease（10–120s，按 ttl 比例）；
- 明确不做**跨进程** lease：这是单进程 CLI，跨进程租约需要分布式协调，收益不抵复杂度。

### 6.3 幂等键

- `TaskRequest.idempotency_key` + `payload_digest`；
- 同 key 同 digest：
  - 已完成 → 直接返回缓存结果；
  - 进行中 → `IdempotencyConflict`（"already in flight"）；
- 同 key 不同 digest → `IdempotencyConflict`（同 key 不同请求是 bug）；
- claim 在第一个 `await` 之前完成，避免"查完再起"窗口里起两个。

代码：[scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L152-L217)

> 面试可讲：幂等不是"重试不报错"，而是"同一次委派只执行一次，且结果可复用"。payload digest 是防止"同 key 但内容变了"的关键。

### 6.4 cancel tree

代码：[scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L718-L750)

- `current_task_id` ContextVar 让子任务记录 `parent_id`；
- `cancel_tree(root)`：从 root 沿 `parent_id` 找所有后代，逐个 stop；
- `close_tree(root)`：逐个 close（保留可 resume）；
- `/tasks stop <id>` 支持前缀解析（唯一前缀才接受，歧义列候选）。

### 6.5 崩溃恢复

```text
启动 → Scheduler.recover()
  → 读 journal，折叠出所有未终态记录
  → 标记 needs_reconciliation
  → 注册到 TaskRegistry（/tasks 可见）
  → 不自动重跑（副作用未知）
  → 父级/用户决定 resume / close / merge
```

> 面试可讲：恢复的原则是"**只回放已确认的结果**"。journal 里 `running` 不代表成功，所以恢复后标记"需要对账"，而不是假装它完成了。文件写入的确认在 write-ahead log 里（见 09）。

---

## 7. 父子通信：notice / inbox / steering

- 子代理完成后，结果作为 notice 进入父会话的 inbox；
- 父级在下一轮 `_take_notices` / `_take_agent_inbox` 吸收；
- `send_message` 可以给运行中的子代理发消息；
- `interrupt_agent` 打断当前 turn（可 resume）；`close_agent` 关闭；`stop` 是彻底停止（fence 递增，终态锁死）。

代码：[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1785-L1890)、[scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L644-L716)

> 区别很重要：**interrupt 是"打断这一轮"，resume 还能继续；stop 是"这个任务结束了"，fence 变了，旧结算会被丢弃。**

---

## 8. 已知边界（主动说）

1. **没有跨进程 lease**：两个 `ai-coding` 进程操作同一个 workspace，journal 会互相看不见对方的内存记录；文件锁只能保证 append 不撕裂。
2. **合并冲突不自动重试**：需要人/父级决策。
3. **worktree 依赖 git**：非 git 仓库降级为主树执行，并用 `Degraded` 明示。
4. **后台作业的写入不串行**：启动时占锁，后续写入异步；需要严格串行就用前台。
5. **结论截断**：`max_subagent_conclusion_chars=4000`，超长会被截断（带标记）。

---

## 9. 面试追问与答法

**Q：子代理和父代理共享上下文吗？**
A：默认 `full` 会带上父历史；fan-out 用 `task_only` 只给 brief，避免复制 N 份。子代理的结论通过结构化 packet 回来，而不是把它的整个对话塞回父上下文。

**Q：子代理改了文件，父代理怎么知道？**
A：隔离模式下子代理返回 `branch/commit/changed_paths`；父级把这些路径记为 `confidence="unknown"` 的回执（只有 verify/override 才能让父级 todo 完成）。合并后才有真实回执。

**Q：两个子代理同时改同一个文件怎么办？**
A：worktree 隔离下它们改的是各自的树，不会互相踩；合并时单写者队列串行处理，第二个会因为 base_commit 不匹配或冲突被拒。

**Q：父回合结束了，后台子代理还在跑，怎么办？**
A：后台任务有独立生命周期，结果进父会话 inbox；`/tasks` 可以看、stop；进程退出时会尝试有界关闭（20s/个，总 30s），超时留下 worktree 但不丢已提交的 commit。

**Q：为什么不用 asyncio.gather 直接跑 N 个子代理？**
A：那样没有配额、没有 journal、没有 fence、没有取消树、没有合并语义。`gather` 只能保证"都跑完"，保证不了"谁有权写主树"。

**Q：结构化结论 schema 校验失败怎么办？**
A：`schema_valid=False`，但原始结论保留；父级可以选择重试、自己解析、或接受文本。不会因为一个括号丢掉一小时的工作。

---

## 10. 一页纸总结

> 子代理 = 契约（SubagentTask/SubagentResult）+ 配额（ExecutionSlotPool，默认 3）+ 隔离（worktree，只读不隔离）+ 恢复（TaskJournal + fence + 幂等键 + cancel tree）+ 合并（单写者 FIFO，临时 worktree 预演，只 fast-forward）。
> 前台排队、后台 try_reserve；父级通过 notice/inbox 收结果；`/tasks` 是只读投影。
> 恢复只标记 needs_reconciliation，不自动重跑；合并冲突不自动重试；没有跨进程 lease——这些都是明确的取舍。
