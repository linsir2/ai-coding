# AI-Coding 面试总纲（先看这一份）

> 项目：`/workspace`（AI-Coding，自研 ReAct 编程 Agent）
> 面试时间紧的话，只看这一份 + `docs/interview/07-面试拷打45问.md` + `docs/interview/08-简历事实核对.md`。

---

## 0. 30 秒 / 2 分钟话术

### 30 秒

> 我做了一个终端里的 AI 编程 Agent，叫 AI-Coding。它不依赖 LangGraph / LangChain 这类 Agent 框架，ReAct 循环、工具分发、权限审批、上下文压缩、记忆和多智能体调度都是自己写的。核心不是让模型能改代码，而是让改代码这件事可控：每一步可见、危险操作先审批、上下文有预算、崩了能恢复。后端约 7 万行 Python，前端是 OpenTUI + SolidJS，5 千多条测试。

### 2 分钟

> 这个项目解决的是 coding agent 在真实仓库里跑长任务的三个问题。
>
> 第一，循环不可控。直接让模型改文件，它可能死循环、重复调用、上下文爆掉。所以循环握在自己手里：每轮先由纯函数 `TurnPolicy` 决定要不要继续，再压缩历史副本、拼请求、只调一次模型、把工具调用交给分发器，最后原子落盘。停止条件、预算、审批、失败分类都在循环里。
>
> 第二，写操作不安全。文件工具走路径沙箱，bash 走 bwrap 进程沙箱，权限门分 ALLOW / WARN / DENY 三态，写操作默认逐次审批，红线命令直接拒绝；子代理在独立 git worktree 里写，合并只能走单写者队列 fast-forward。
>
> 第三，长任务会失忆、会崩。上下文做了四层压缩，历史只追加、压缩只构造"每请求视图"，所以前缀缓存保得住；跨会话有 BM25 + 三道门禁的记忆；崩溃恢复有 write-ahead log、任务 journal、lease/fence 和 git 快照 undo/redo。
>
> 最能体现工程判断的是几个反直觉决定：记忆不放系统提示、放请求尾部，前缀命中从 7% 提到 94%；RRF 融合实测比凸组合差，所以弃用；同回合的写前日志默认不复用，只有崩溃恢复才回放——因为复用会让模型误判"我刚改的文件没生效"。

### 10 分钟白板顺序

1. 分层（domain / core / tools+security / ai / composition root）
2. 一次回合时序（开回合 → 三拍循环 → 关回合）
3. 三条不变量（历史只追加、只有尾部变化、每个 tool_call 必有结果）
4. 挑一个点深挖：四层压缩 / 审批屏障 / worktree 合并 / WAL

---

## 1. 项目硬数字

| 项 | 值 | 出处 |
|---|---|---|
| 后端 | 186 个 Python 文件，约 70,826 行 | `find ai_coding -name '*.py'` |
| 核心循环 | `core/agent_loop.py`，3,918 行 | 代码 |
| 子代理 | `core/subagent.py`，2,643 行 | 代码 |
| 上下文压缩 | `core/context_compression.py`，2,465 行 | 代码 |
| 工具 | 35 个 `BaseTool` 子类；装配后约 36 个；17 个延迟加载 | `tools/builder.py` |
| 测试 | 339 个测试文件，5,121 个 `def test_` | `tests/` |
| 前端 | 124 个 TS/TSX，OpenTUI + SolidJS | `ai_coding/frontend` |
| 真机评测 | TaskFlow 全栈：后端 11 个 pytest 通过、前端 build 成功 | `docs/eval-05-fullstack-task.md` |

---

## 2. 分层与依赖方向

```text
cli.py / server/world.py     组合根：唯一接触所有层
  ├─ ConfigLoader → AppConfig
  ├─ build_engine_from_config → ChatEngine
  ├─ build_tool_registry → tools + gate + scheduler
  └─ AgentLoop(engine, sessions, registry, gate, ...)

core/       循环、分发、压缩、编排、子代理、调度
tools/      工具契约 + 36 个工具 + 注册表
security/   权限门、审批、路径沙箱、bwrap、凭据
ai/         引擎端口 + OpenAI 实现（只跑一步）
memory/     BM25 + 召回 + 对账 + 收割
domain/     纯 dataclass，零业务依赖（最底层）
```

依赖规则：`domain` 不被反向 import；`ai` 不依赖 `tools`（ schema 由调用方以 `list[dict]` 传入，否则成环）；`core` 是唯一编排层；策略在组合根决定，机制层中立。

**为什么重要**：`TurnPolicy` 不 import IO，所以能表驱动测试；`Compactor` 不 import 事件循环，所以压缩阶段能离线单测。

---

## 3. 一次回合的数据流

```text
用户输入
 → _begin_turn：
      绑 observer/trace、turn+1、重置 per-turn 状态
      写 open_turn 并立刻保存（崩溃可发现）
      git 快照（stash create + refs 固定）
      deadline = turn_timeout（plan_implementing 则无墙钟）
 → while True：
      TurnPolicy.decide_next_iteration(snapshot)
        ITERATE / NUDGE / FINISH
      NUDGE → 注入 synthetic 用户消息（落盘），continue
      FINISH → 生成终态，break
      RequestAssembler.assemble：
        compress(历史副本) + instructions + 尾部四块(memory/task/hook/digest)
      ChatEngine.step：只调一次模型（受剩余 deadline）
      无 tool_calls → decide_after_step → 继续或 FINISH
      有 tool_calls → Dispatcher：
        参数校验 → 未知工具 → 只读拒绝 → guard → 权限门 → 审批
        → 连续 ALLOW+parallel_safe 并发组，WARN 单独成组
        → 每个 call 产出 ToolResult（拒绝/超时/STOP/截断都要有）
        → 回写 tool 消息 + 读/写账本 + checkpoint
 → _finish_turn：
      digest + handoff + 持久化 + 异步记忆收割 + turn.end hook
```

代码：`ai_coding/core/agent_loop.py`、`core/turn_policy.py`、`core/request_assembly.py`、`core/dispatch.py`。

### 三条不变量

1. **历史只追加，压缩只改副本**：`compress()` 接收列表、返回新列表，绝不 mutate 调用方。
2. **唯一允许变化的是尾部**：系统提示静态、历史只追加，memory/task/hook/digest 四块在历史之后。
3. **每个 tool_call 必有结果**：拒绝、超时、STOP、参数截断都产出 `ToolResult`，否则下一次请求 400。

---

## 4. 循环：三拍与四道预算

### 三拍

| 拍 | 做什么 | 代码 |
|---|---|---|
| 决策 | 迭代/墙钟/token/todo/失败连胜/只读连胜 → ITERATE/NUDGE/FINISH | `core/turn_policy.py`（纯函数） |
| 调用 | `engine.step()` 一次；处理 only-thinking、空 step、400、流断、限流 | `agent_loop.py::_model_step` |
| 执行 | 分发、回写、账本、checkpoint | `agent_loop.py::_run_tools` |

### 四道预算

| 预算 | 默认 | 作用 |
|---|---|---|
| 迭代数 | `ai.max_tool_iterations=100`（≤0 不设上限） | 防死循环 |
| 回合墙钟 | `turn_timeout_seconds=1800`（示例 600） | 防永不返回 |
| token 预算 | `turn_token_budget=0`（关） | 限制累计重发花费 |
| 单工具 | `min(tool.max_duration_seconds, 剩余回合预算)` | 防单个工具挂死 |

### 七种终态

`COMPLETED` / `MAX_ITERATIONS` / `TIMEOUT` / `BUDGET` / `STOPPED` / `ABORTED` / `ERROR`。
`TurnOutcome.text` 永不改写；handoff 是 harness 写的另一个字段，只在模型没话说时出现。

### 失败分类

- 限流 / 5xx / 网络 / 认证 → 按 `fallback_models` 换模型；
- 上下文超长 → 不换模型，救援压缩最多 2 次；
- 流已吐字后断 → 不重试整个请求，注入"请继续"一次；
- 空 step → 一次静默重试；只思考不回答 → 一次补救；
- 请求非法 / 换谁都失败 → ERROR，保留轨迹。

---

## 5. 工具与分发

- 36 个工具，17 个延迟加载（`DEFERRED_TOOL_NAMES`），`tool_search` 每次最多加载 5 个；加载只是 surface 变化，不是授权。
- 工具 schema 成本实测：26 个工具约 23.5k 字符/请求。
- 并发规则：连续 ALLOW + `parallel_safe` 才合并成组；WARN 单独成组，形成审批屏障；组内 `Semaphore(min(max_parallel, slots.max_slots))`。
- 超时：`min(自身上限, 回合剩余)`；子进程 `start_new_session=True` + `killpg`，否则孙子进程占着管道线程不返回。
- 结果配对：DENY / STOP / 超时 / `invalid_arguments` / `truncated_arguments` / `unknown_tool` 都有结构化结果。
- 写协调：`WriteCoordinator` 按 `(root, path)` 占位；后台作业不持生命周期锁（已知取舍）。

---

## 6. 权限与沙箱

四层防线：

1. **PermissionGate**：硬拒绝（红线/配置 deny/技能策略）→ agent veto → 分层规则（last match wins）→ 已保存 grant → allow/ask/unknown fallback。DENY 永不因审批放行；回调异常=拒绝。
2. **审批**：WARN → `y/N/a/s`；`a` 记住资源（grant TTL 24h）。
3. **路径沙箱**：工作区 + extra roots；realpath 解析；plan 模式只允许 `.ai-coding/plan/`。
4. **进程沙箱 bwrap**：写边界、读 denylist、AF_UNIX 掩码、网络默认 deny；enforce 无沙箱即拒绝。

加分细节：

- bash 红线用 tree-sitter 解析语法，不用正则（引号里的 `;`、`$(rm -rf /)`、嵌套 shell）。
- `merge_agent.verify_cmd` 先按 bash 判权限，防绕过。
- 项目配置是 untrusted input：`hooks/mcp/process_sandbox` 只信用户层；先 normalize 再过滤，防 `Hooks`/`MCP` 大小写绕过。
- stale read：读时记版本，写时版本变了就拒绝；写成功后使该文件读账本失效。

---

## 7. 上下文工程（最能拉开差距）

### 四层 + L0

```text
L0 microcompact（保护最近 40k tokens，旧 tool 结果换可恢复信封）
 → L3 persist（单条 >30KB 落盘）
 → L1 snip（消息数 >50，保头 3 尾 20）
 → L2 placeholder（旧 tool 结果落盘 + 头尾 200 字符，窗口预算 4000）
 → L4 LLM 摘要（ceiling = window - max(10%, 16k)）
 → hard trim + sanitize pairs
```

### checkpoint 视图

```text
[checkpoint note] + messages[compaction_consumed:]
```

每请求构造，不调模型、不改历史。三条不丢不变量：

1. 每条消息要么原样在请求里，要么被 checkpoint 覆盖；
2. 摘要失败不推进 `compaction_consumed`、不装 note、不丢 delta；
3. `compaction_anchor` 是前缀指纹，历史被改写/回退就作废重摘。

### 前缀缓存

系统提示静态 + 历史只追加 + 只有尾部变化。实测记忆放系统提示命中 7%，放尾部 94%。
但真实 loop 的整请求比率会随工作区路径漂移到 87%/77%，所以测试用布尔不变量：剥离尾部后，请求 N 的稳定部分是 N+1 的精确前缀。

---

## 8. 记忆与技能

### 打分

```text
score = 0.55*rank + 0.20*recency + 0.15*importance + kind_boost
rank  = 0.5*minmax(BM25) + 0.5*minmax(cosine)   # 有向量
recency = 0.5 ** (age_days / 14)
BM25: k1=1.2, b=0.75
```

### 三道门禁

| 门禁 | 默认 | 管什么 |
|---|---|---|
| `threshold` | 0.25 | 混合总分下限 |
| `min_relevance` | 0.25 | IDF 加权词面覆盖度（是不是在讲这个查询） |
| `relative_band` | 0.55 | 分数 ≥ 本次最高分 × 0.55 |
| `min_cosine` | 0.60 | 向量 OR 分支 |

`min_relevance=0.25` 不是"相关就保留"：recency+importance 已经 0.35，能越过总分阈值；词面覆盖是必要条件。

### 写入

唯一入口 `_reconcile`：ADD / UPDATE / SUPERSEDE / NOOP；`dedupe_similarity=0.80`；收割异步、按游标增量。

### 注入

尾部 `<memory-constraints>` ≤600 字符 + `memory_search` 按需详情；系统提示保持静态。

### 技能

- `skill_review` 每 N 轮后台沉淀 SKILL.md（正反例 + 结构校验 + 原子写）；
- SOP Router：failure 4.0 / keyword 3.0 / tool 2.0 / task 2.0，阈值 3.0，freshness 半衰期 5 轮；贝叶斯价格 α=0.1；dendritic index 200 条签名，相似度 ≥0.3 加成 ×2。

---

## 9. 多智能体与恢复

### 契约

- 父→子 `SubagentTask`：brief、context_mode（full/task_only）、agent、readonly、isolate、output_schema；
- 子→父 `SubagentResult`：status、conclusion、facts、schema_valid、changed_paths、branch/commit、usage；
- schema 不合法不丢结论，只标 `schema_valid=False`。

### 调度

- `TaskRequest` / `Scheduler` / `TaskRegistry`：请求 / 生命周期 / 只读投影；
- 前台 `run()` 排队等槽；后台 `spawn()` try_reserve，池满 `SubAgentPoolFull`；
- `ExecutionSlotPool` 默认 3，工具组/子代理/fan-out 共享；
- worktree 隔离：`isolate and not readonly`；只读子代理读活树；
- 合并：单写者 FIFO（容量 32）→ 临时 worktree 预演 + verify → 只 fast-forward；冲突不自动重试。

### 持久化

- `TaskJournal`：`.ai-coding/tasks/<session>.jsonl`，append-only，崩溃折叠；
- `fence`：每次 claim 递增，旧结算丢弃；
- 幂等键 + payload digest：同 key 同 digest 只执行一次；
- `cancel_tree` 沿 `parent_id` 取消整棵；
- 恢复：未终态任务标 `needs_reconciliation`，不自动重跑。

### WAL

- 每回合一个 `WriteAheadLog`，按 `(tool, digest)`；
- `claim` 写 running intent，`settle` 回填 ok/failed；
- **只有 resumed 回合才回放 ok**；live turn 不复用（否则模型会以为"编辑没生效"）；
- `running` 不算命中，`failed` 也不复用。

### 完成门禁

todo 完成需要：文件回执（`receipt.version == 当前版本`，confidence exact/observed）或 verify 通过；`unknown` 不算；verify 失败不能被回执掩盖。

### undo/redo

git `stash create` + `refs/ai-coding/undo/<session>/<turn>` 固定；逐文件恢复；created 文件来自工具 artifact 白名单，删前保存供 redo。

---

## 10. 可观测与评测

- 每回合 JSONL：`IterationStarted`、`ContextAssembled`、`ToolStarted/Finished`、`ApprovalRequested`、`NudgeInjected`、`CompactionEnded`、`Degraded`、`TurnFinished`。
- observer write-only；落盘前脱敏（sk-/gh*/AKIA/私钥/Bearer/KV）。
- `/export html|otlp`，同输入两次导出字节一致。
- 测试 5,121 个：纯函数优先 + 黄金文件 + 变异测试（25/25）+ 真机 eval。
- 真机：TaskFlow 后端 11 pytest 通过、前端 build 成功；沙箱 53 passed/2 skipped。

---

## 11. 面试官最可能打的 10 个点（速查）

| 他会问 | 你答 |
|---|---|
| 这不就是 ReAct + while？ | 论文是 prompt 模式；我工程化成可停止/可审批/可压缩/可恢复的循环。 |
| 36 工具不炸上下文？ | 17 个延迟加载，每次最多 5 个；加载≠授权。 |
| 审批打断并发？ | WARN 单独成组，天然屏障。 |
| 上下文爆了？ | L0/L3/L1/L2/L4 + 两次救援压缩。 |
| 压缩丢证据？ | 三条不丢不变量 + L2/L3 落盘 + history_search。 |
| 记忆为什么不用向量库？ | 小语料 BM25 离线可解释；向量是 OR 分支，默认关。 |
| 子代理写冲突？ | worktree 隔离 + 单写者 FIFO + 只 ff。 |
| 父崩了子任务呢？ | journal + needs_reconciliation，不自动重跑。 |
| WAL 不就是缓存？ | 不是，live turn 复用会让模型以为编辑没生效。 |
| 5 千测试覆盖率多少？ | 5,121 是测试函数数，不是覆盖率；三层测试。 |

完整 45 问见 `docs/interview/07-面试拷打45问.md`。

---

## 12. 三条必须改口的地方

| 简历写法 | 代码现状 | 怎么讲 |
|---|---|---|
| Plan 每步独立短会话 | 当前 `/plan` 是 Codex 式 `<proposed_plan>` + `"Implement the plan."` 单回合；旧 executor 已删 | 讲演进：早期做过，41k→254k 降为 seed；后来状态比收益多，收敛删除 |
| 缓存命中 92–93% | 测的是 `prefix_shared_ratio`，不是 provider cached tokens；真实 loop 会漂移 | 说"前缀占比 92%，受控测量；后来改成布尔不变量" |
| 回合墙钟 600s | 代码默认 1800s，示例 600s | 说"可配置，示例 600s；plan-implementing 无墙钟" |

另外：**PM Studio 的 LangGraph / Postgres / pgvector / SSE / 11 Agent 不要安到 AI-Coding 上**。

---

## 13. 文档索引

| 文档 | 内容 |
|---|---|
| `docs/interview/01-项目总览与架构.md` | 为什么做、和竞品差别、技术栈、分层 |
| `docs/interview/02-循环与工具分发.md` | 三拍、预算、终态、并发、审批屏障、超时 |
| `docs/interview/03-权限与沙箱.md` | 三态门、红线、bwrap、配置信任 |
| `docs/interview/04-上下文与记忆.md` | 四层压缩、checkpoint、前缀缓存、BM25、门禁 |
| `docs/interview/05-多智能体与恢复.md` | 契约、槽位、worktree、合并、journal/fence、WAL |
| `docs/interview/06-评测与可观测.md` | trace、脱敏、导出、测试、真机 eval |
| `docs/interview/07-面试拷打45问.md` | 每题：他考什么、怎么答、下一层追问 |
| `docs/interview/08-简历事实核对.md` | 逐条 ✅/⚠️/❌，哪些别讲 |

---

## 14. 收尾金句

> **"Agent 的可靠性不来自模型多聪明，而来自你敢不敢给它划边界、留证据、设终态。"**
