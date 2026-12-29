# 04 · 工具系统与分发：36 个工具、延迟加载、并发与审批屏障

> 面试用法：这是"Agent 工程能力"最集中的地方。面试官会问"工具怎么注册""怎么并发""怎么防重复""工具超时怎么办""模型调了不存在的工具怎么办"。
> 关键句：**"分发器是工具执行的唯一入口：它决定跑不跑、问不问人、并几个、超时多久、结果怎么配对。"**

---

## 1. 工具清单（36 个，按类别）

代码：[tools/builder.py](file:///workspace/ai_coding/tools/builder.py#L320-L590)、[tools/](file:///workspace/ai_coding/tools)

| 类别 | 工具 | 说明 |
|---|---|---|
| 文件读写 | `read` / `write` / `edit` | 按行读、精确编辑；带 stale-read 保护 |
| 搜索 | `glob` / `grep` | 文件名 / 内容；`grep` 支持 include、gitignore 语义 |
| 命令 | `bash` / `shell_read` | 前台/后台作业；`shell_read` 是 plan 模式的只读子集 |
| 任务 | `todo_write` / `update_plan` / `start_goal` / `update_goal` | 任务清单、计划、目标 |
| 委派 | `subAgent` / `spawn_agent` / `wait_agent` / `list_agents` / `close_agent` / `send_message` / `interrupt_agent` / `resume_agent` / `subagent_list` | 子代理生命周期 |
| 并行研究 | `parallel_research` / `finish_research` | 只读 fan-out + 收尾 |
| 合并 | `merge_agent` | 子代理分支合并回主树 |
| 记忆 | `memory_search` / `memory_write` | 跨会话记忆 |
| 外部能力 | `webfetch` / `websearch` / `skill` / `mcp_call` | 网络、技能、MCP |
| 后台作业 | `job_list` / `job_output` / `job_kill` | bash 后台作业 |
| 历史 | `history_search` | 压缩掉的历史按需取回 |
| 元工具 | `tool_search` | 延迟加载其他工具 |
| 交互 | `ask_user` | 需要人拍板时暂停 |
| 检查点 | `checkpoint` | 写工作记忆便签 |

> 数字口径：35 个继承 `BaseTool` 的类；`shell_read` 继承 `BashTool`，加上组合根追加的 `checkpoint` / `mcp_call` / `memory_*`，默认装配约 36 个。面试说"36 个内置工具"没问题，但别把它们说成"36 个都常驻请求"——其中 17 个是延迟加载的。

---

## 2. 工具面预算：为什么要延迟加载

每个工具的 JSON schema 都要在**每一步**请求里发给模型。代码里量过：

> "Twenty-six tools cost ~23.5k characters in the request, and the expensive half (memory, jobs, parallel research, skills) is used once in a while."
> —— [tool_search_tool.py](file:///workspace/ai_coding/tools/tool_search_tool.py#L1-L19)

所以把低频工具标记为 `defer`：

```python
DEFERRED_TOOL_NAMES = {
    "memory_search", "memory_write", "subAgent", "parallel_research",
    "subagent_list", "job_list", "job_output", "job_kill", "skill",
    "webfetch", "websearch", "send_message", "interrupt_agent",
    "close_agent", "resume_agent", "merge_agent", "history_search",
}
```

代码：[builder.py](file:///workspace/ai_coding/tools/builder.py#L604-L630)

### 2.1 延迟加载的语义

1. 初始请求只暴露这些工具的**名字和一行描述**（`tool_search` 的返回里）；
2. 模型调用 `tool_search(query)`；
3. `tool_search` 按名字/描述子串匹配，最多 `MAX_MATCHES=5`；
4. 命中后 `note_tool_loaded(names)` 记录到 session；
5. **下一个请求**才带上这些工具的完整 schema。

代码：[tool_search_tool.py](file:///workspace/ai_coding/tools/tool_search_tool.py#L72-L125)

### 2.2 三个容易讲错的点

- **加载不是授权**：加载只改变"请求里有没有 schema"，调用仍然要过权限门和 posture。只读请求不能加载会写世界的工具（`searchable_names` 来自当前请求的 surface，只是把成本过滤去掉）。
- **`ask_user` 故意不延迟**：它的 schema 很小，而且 plan 模式的尾部会点名它；延迟后模型会为一个看不见的 schema 瞎编参数（代码里记录了 5 次 `missing_question`）。
- **`tool_search` 自己不能被延迟**：它是入口。

---

## 3. 分发器：一次 batch 的完整流程

代码：[dispatch.py `dispatch_batch`](file:///workspace/ai_coding/core/dispatch.py#L269-L333)

```text
calls[]
  → _prepare：解析参数、查注册表、过权限门（每个 call 只判一次）
  → _concurrent_groups：连续 ALLOW + parallel_safe → 一个并发组；其他单独成组
  → 按组顺序执行：
       单 call 组 → _run_single（占一个 slot）
       多 call 组 → _run_group（一个组占一个 slot，组内 Semaphore(cap)）
  → 每个 call 产出 DispatchOutcome(call, result, denied, halted)
  → 结果按原始顺序返回
```

### 3.1 分组算法

```python
concurrent = tool is not None and tool.parallel_safe and verdict is ALLOW
if concurrent and last_concurrent and occupies == last_occupies:
    groups[-1].append(item)
else:
    groups.append([item])
```

代码：[dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L485-L511)

**为什么 WARN 不能进组**：审批是交互式的，如果和别的工具交错，用户会看到"弹窗还没答，另一个工具已经跑完"，而且 STOP 的语义会变得不可预测。所以 WARN 单独成组，天然形成屏障。

**为什么 `occupies_slot` 也要相同**：编排类工具（子代理）自己会去 scheduler 抢槽位，不能再占一个工具组槽位，否则会死锁（`slots=1` 时尤其明显）。

### 3.2 并发上限

```python
cap = min(self.max_parallel, self.slots.max_slots) if slots else self.max_parallel
gate = asyncio.Semaphore(cap)
```

- `max_parallel` 来自 `ai.max_concurrent_tools`，示例配置 4；
- `slots.max_slots` 来自 `ExecutionSlotPool`，默认 `max_concurrent_subagents`（3）；
- 工具组、子代理、fan-out 共享**同一个池**，所以"并发 4 个 read"和"3 个子代理"不会各自为政把机器打满。

代码：[dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L361-L396)

### 3.3 超时

```python
def _call_budget(tool, deadline):
    own = tool.max_duration_seconds
    remaining = deadline.remaining() if deadline else None
    return min(own, remaining) if both else own or remaining
```

代码：[dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L133-L141)

- 工具自身上限（比如 bash 60s）；
- 回合剩余预算；
- 取更紧的那个；
- 超时返回**结构化结果** `error="tool_timeout"`，不是抛异常。

### 3.4 进程回收：为什么必须 killpg

`subprocess_runner` 用 `start_new_session=True` 把子进程放进自己的进程组；超时 `os.killpg(os.getpgid(pid), SIGKILL)`。

代码：[subprocess_runner.py](file:///workspace/ai_coding/infra/subprocess_runner.py#L1-L20)、[L81-L83](file:///workspace/ai_coding/infra/subprocess_runner.py#L81-L83)

原因：`bash -c "sleep 30 & sleep 30"` 只杀父进程，后台的 `sleep` 还活着，会继续占着管道，导致 `communicate()` 永远不返回。`killpg` 才能把孙子进程一起收掉。

> 面试可讲：这是个真实的坑。只 kill 父进程，测试里表现为"超时了但回合永远不结束"；`killpg` 之后线程总能返回。

---

## 4. 结果配对：Agent 工程里最容易被忽略的 400

OpenAI 协议要求：assistant 消息里声明了几个 `tool_calls`，下一条 user 消息之前必须有**同样数量、同样 id** 的 `tool` 消息。

分发器对每个 call 都产出结果：

| 情况 | 结果 |
|---|---|
| 正常执行 | 工具输出 |
| 权限 DENY | `error="denied_by_permission_gate"` + 原因 |
| 用户 STOP | 当前及后续 call 都标记 `halted/skipped`，仍产出结果 |
| 参数非法 | `error="invalid_arguments"`（不执行） |
| 参数被截断（`finish_reason=length`） | `error="truncated_arguments"`（不执行，因为"能解析"不代表"说完了"） |
| 未知工具 | `error="unknown_tool"`，不弹审批（工具表是我们的，未知=幻觉） |
| 超时 | `error="tool_timeout"` |
| 守卫拒绝 | `error="guard_denied"` / `guard_error`（失败关闭） |

代码：[dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L513-L693)、[L8-L22](file:///workspace/ai_coding/core/dispatch.py#L8-L22)

> 面试可讲：这就是"结构化拒绝"和"返回一段错误文本"的区别。前者模型能根据 `error` 字段决定下一步；后者模型只能猜。

---

## 5. 权限门在分发器里的位置

顺序（[dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L623-L693)）：

```text
参数校验（截断/非法） → 未知工具 → 只读拒绝 → guard 链
  → PermissionGate.check
  → ALLOW：直接跑（可能进并发组）
  → WARN：单独成组，弹审批
  → DENY：结构化拒绝
  → 审批结果：YES / ALWAYS / NO / STOP
```

几个细节：

- **guard 改写后要重新过 gate**：guard 可以把 `params` 改掉（比如把路径规范化），改写后必须重新判权限，失败关闭。
- **DENY 永不因审批放行**：审批只能把 WARN 变成 ALLOW；DENY 是硬拒绝。
- **审批回调抛异常 = 拒绝**：失败关闭。
- **`merge_agent` 的 `verify_cmd` 先按 bash 判**：因为它携带任意 shell 命令，不能因为 merge 工具本身被允许就绕过 bash 红线（[permission_gate.py](file:///workspace/ai_coding/security/permission_gate.py#L452-L468)）。

详见 [05-权限与沙箱](file:///workspace/interview-prep/05-permission-and-sandbox.md)。

---

## 6. 写协调：并发写的第二道闸

权限门回答"这个调用危不危险"；`WriteCoordinator` 回答"现在有没有别人在写同一块地方"。

代码：[write_coordinator.py](file:///workspace/ai_coding/core/write_coordinator.py#L1-L30)

- key 是 `(root, relative_path)`；
- 不透明命令（bash、mcp_call）用 `*` 占住整个 root；
- 前台调用在 dispatcher 的 `finally` 里释放（取消也释放）；
- **后台作业不持生命周期锁**：一个卡住的 server 会阻塞工作区所有写入，连 `job_kill` 都跑不了。这是明确的取舍，文档里写得很清楚。

> 面试可讲：这是"正确性 vs 可用性"的取舍。严格串行化能保证不并发写，但会让后台作业变成地雷。当前选择是"启动时占锁，后续写入异步、不保证串行"。

---

## 7. 工具注册表：小但有用的细节

代码：[tools/registry.py](file:///workspace/ai_coding/tools/registry.py)

- `register` 禁止重名（防止两个工具抢同一个名字）；
- `get` 支持大小写 fallback（模型写 `Bash` 也能找到 `bash`）；
- **但找到后要把 call 的名字规范化为注册名**，否则 guard / 账本按精确名匹配会漏掉（代码注释：`Bash` 会绕过 bash 红线）。
- 注册表不持有权限门；权限门由 loop 注入 dispatcher。这样"工具目录"和"策略"解耦。

---

## 8. 面试追问与答法

**Q：为什么不让所有工具并发？**
A：三类原因：① 审批是交互式的，交错会让 STOP 语义不可预测；② 写操作会互相踩（两个 `edit` 同一文件）；③ 子代理自己抢槽位，套一层会死锁。所以只有"连续 ALLOW + `parallel_safe` + 同样的槽位占用行为"才合并。

**Q：工具超时后，模型看到什么？**
A：`ToolResult(success=False, error="tool_timeout", output="...")`，模型可以决定重试、换工具或放弃。回合不会因为一个工具超时直接失败。

**Q：模型调了一个不存在的工具，会弹审批吗？**
A：不会。工具表是我们给的，未知名字意味着模型幻觉；直接返回 `unknown_tool` 和可用工具列表，比让用户审批一个不存在的调用更有用。

**Q：`tool_search` 会不会让模型加载一堆没用的工具？**
A：最多 5 个/次，且只在当前请求的 surface 里选；加载是"下一个请求带 schema"，不是"立刻执行"。即使加载了，权限门仍然会拦。

**Q：并发写同一个文件怎么保证不坏？**
A：两层：`WriteCoordinator` 按 `(root, path)` 占位；文件工具还有 stale-read 保护（读时记版本，写时版本变了就拒绝）。但后台 bash 的写入不保证串行——这是已知边界，文档里明确说了。

**Q：为什么工具结果要带 `data` 而不只是文本？**
A：结构化字段让 harness 能做事：`read` 返回行号范围（读账本）、`write/edit` 返回 artifact（写回执）、`subAgent` 返回 `changed_paths`（父级记账）、`bash` 返回 effect 回执。纯文本就只能靠正则猜。

---

## 9. 一页纸总结

> 36 个工具，17 个延迟加载（每次最多加载 5 个，加载≠授权）。
> 分发器是唯一入口：参数校验 → 未知工具 → 只读拒绝 → guard → 权限门 → 审批 → 执行。
> 并发只在"连续 ALLOW + parallel_safe"里发生，WARN 是屏障；并发上限 = min(工具并发, 槽位池)。
> 每个 call 必有结果（拒绝/超时/STOP/截断都有结构化 error），否则下一次请求 400。
> 单工具超时取 min(自身上限, 回合剩余)，子进程 killpg 回收。
