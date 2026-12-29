# AI-Coding 面试作战包

> 目标：下午面试时，你能用"面试官听得懂的人话"把这个项目从**为什么做**讲到**每一层怎么实现、为什么这么选**，并且扛得住连环追问。
> 所有结论都以当前仓库代码为准，简历里与代码不一致的地方在 [13-简历事实核对](file:///workspace/interview-prep/13-resume-fact-check.md) 单独标了出来。

---

## 0. 三套话术，按时间长短选

### 30 秒版（自我介绍里带一句）

"我做了一个终端里的 AI 编程 Agent，叫 AI-Coding。它不依赖 LangChain / LangGraph 这类 Agent 框架，ReAct 循环、工具分发、权限审批、上下文压缩、记忆、多智能体调度和沙箱都是自己写的。核心目标不是'让模型能改代码'，而是**让模型改代码这件事可控**：每一步可见、危险操作先审批、失败有结构化终态、崩溃能恢复。后端 Python 约 7 万行，前端是 OpenTUI + SolidJS，5 千多条测试。"

### 2 分钟版（项目深挖的开场）

"这个项目解决的是' coding agent 在真实仓库里跑长任务'的三个问题：

第一，**循环不可控**。直接让模型改文件，它可能死循环、可能重复调用、可能上下文爆掉。所以我把循环握在自己手里：每轮先由纯函数 `TurnPolicy` 决定要不要继续，再压缩历史副本、拼请求、只调一次模型、把工具调用交给分发器，最后原子落盘。停止条件、预算、审批、失败分类都在循环里，而不是散在 prompt 里。

第二，**写操作不安全**。文件工具走路径沙箱，bash 走 bwrap 进程沙箱（读写边界、网络、AF_UNIX），权限门分 ALLOW / WARN / DENY 三态，写操作默认逐次审批，红线命令直接拒绝；子代理在独立 git worktree 里写，合并只能走单写者队列 fast-forward。

第三，**长任务会失忆、会崩**。上下文做了 L3→L1→L2→L4 四层压缩，历史只追加、压缩只构造"每请求视图"，所以 provider 的前缀缓存能保住；跨会话有 BM25 + 三道门禁的记忆；崩溃恢复有 write-ahead log、任务 journal、lease/fence 和 git 快照 undo/redo。

最能体现工程判断的是几个'反直觉'决定：记忆不放系统提示、放请求尾部，前缀命中从 7% 提到 94%；RRF 融合实测比凸组合差，所以弃用；同回合的写前日志默认**不**复用，只有崩溃恢复才回放——因为复用会让模型误判'我刚改的文件没生效'。"

### 10 分钟版（白板讲）

按 [02-架构与一次回合的数据流](file:///workspace/interview-prep/02-architecture-and-turn-dataflow.md) 的时序图讲：
用户输入 → 开回合（快照、计数、hook）→ 循环 {策略决策 → 压缩副本 → 组装请求（系统提示 + 历史 + 四个易失尾部块）→ 单步模型调用 → 有工具调用则分发/回写/落盘，无则决定收尾} → 关回合（digest + handoff + 持久化 + 异步记忆收割）。
中途穿插三个"为什么"：为什么 state 不挂 checkpointer、为什么审批要当屏障、为什么尾部是唯一允许变化的区域。

---

## 1. 项目一句话与硬数字

| 项 | 值 | 出处 |
|---|---|---|
| 定位 | 自持 ReAct 的终端编程 Agent | [README](file:///workspace/README.md) |
| 后端规模 | 186 个 Python 文件，约 70,826 行 | `find ai_coding -name '*.py'` |
| 前端 | 124 个 TS/TSX 文件，OpenTUI + SolidJS | `ai_coding/frontend` |
| 测试 | 339 个测试文件，5,121 个 `def test_` | `tests/` |
| 内置工具 | 35 个工具类；组合根装配后 36 个（含 checkpoint / mcp_call / memory_*），其中 17 个延迟加载 | [builder.py](file:///workspace/ai_coding/tools/builder.py#L604-L630) |
| 循环预算 | 迭代上限、回合墙钟、token 预算、单工具 `min(自身上限, 剩余预算)` | [turn_policy.py](file:///workspace/ai_coding/core/turn_policy.py#L56-L90) |
| 压缩 | L3 持久化 → L1 裁剪 → L2 可恢复信封 → L4 LLM 摘要 → 硬裁剪 → 配对修复 | [context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L1-L10) |
| 记忆 | BM25(k1=1.2,b=0.75) + 三道门禁 + 可选向量；FP@5 0.52→0.35 | [relevance.py](file:///workspace/ai_coding/memory/relevance.py#L93-L143) |
| 多智能体 | 统一 Scheduler + 槽位池 + worktree + 单写者合并队列 + JSONL journal | [scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L1-L61) |
| 沙箱 | bwrap 写边界 / 读 denylist / AF_UNIX / 网络 deny 默认，enforce 无沙箱即拒绝 | [process_sandbox.py](file:///workspace/ai_coding/security/process_sandbox.py#L1-L78) |
| 前端 IPC | Unix socket + JSON-RPC 2.0（Content-Length 分帧） | [service.py](file:///workspace/ai_coding/server/service.py#L1-L19) |

---

## 2. 文档索引（按面试重要性排序）

| # | 文档 | 一句话 | 面试价值 |
|---|---|---|---|
| 01 | [项目总览](file:///workspace/interview-prep/01-project-overview.md) | 为什么做、和 Claude Code / Codex / OpenCode 的差别、技术栈 | 开场、动机题 |
| 02 | [架构与回合数据流](file:///workspace/interview-prep/02-architecture-and-turn-dataflow.md) | 分层依赖、组合根、一次回合的完整时序、不变量 | 白板题、架构题 |
| 03 | [自研 ReAct 循环](file:///workspace/interview-prep/03-agent-loop.md) | 三拍循环、TurnPolicy、预算、失败分类、终态 | **最高频** |
| 04 | [工具系统与分发](file:///workspace/interview-prep/04-tools-and-dispatch.md) | 36 工具、延迟加载、并发分组、审批屏障、超时 killpg | **最高频** |
| 05 | [权限与沙箱](file:///workspace/interview-prep/05-permission-and-sandbox.md) | 三态门、红线、凭据、stale read、bwrap、配置信任 | 安全题 |
| 06 | [上下文工程](file:///workspace/interview-prep/06-context-engineering.md) | 四层压缩、checkpoint 视图、前缀缓存、三条不丢不变量 | **区分度最高** |
| 07 | [记忆与技能](file:///workspace/interview-prep/07-memory-and-skills.md) | BM25、三道门禁、对账收割、stake、注入位置、SOP Router | 算法 + 工程 |
| 08 | [多智能体编排](file:///workspace/interview-prep/08-multi-agent-orchestration.md) | subAgent、槽位、worktree、合并队列、journal/fence/cancel tree | **简历主打** |
| 09 | [Plan / Goal / 崩溃恢复](file:///workspace/interview-prep/09-plan-goal-recovery.md) | 两种驱动、WAL、EffectLedger、完成门禁、undo/redo | 深挖题 |
| 10 | [可观测与评测](file:///workspace/interview-prep/10-observability-and-eval.md) | Trace、脱敏、HTML/OTLP、测试与真机评测、竞品对比 | 收尾、可信度 |
| 11 | [MCP / 前端 / 配置](file:///workspace/interview-prep/11-mcp-frontend-config.md) | MCP 会话与 OAuth、8k 目录预算、IPC、配置分层 | 生态题 |
| 12 | [面试官拷打 40 问](file:///workspace/interview-prep/12-mock-interview.md) | 每一问：他想听什么、你怎么答、下一层追问 | **面试前 20 分钟看** |
| 13 | [简历事实核对](file:///workspace/interview-prep/13-resume-fact-check.md) | 逐条标 ✅ / ⚠️ / ❌，哪些别硬讲 | **必看，防翻车** |

---

## 3. 面试前 20 分钟只看这 10 句

1. **循环是我们的**：引擎只负责"跑一步"，循环负责"什么时候停、什么时候问人、什么时候压缩、什么时候落盘"。
2. **state 不进 checkpointer**：会话历史和任务清单是唯一真相源，回合只是它的一个视图；崩溃恢复靠 WAL + journal，不靠把整个 Agent 状态序列化。
3. **审批是屏障**：连续 ALLOW 且 `parallel_safe` 的调用才并发；任何 WARN/审批单独成组，所以审批弹窗永远不会和别的工具交错。
4. **结果严格配对**：无论拒绝、超时、STOP 还是参数截断，每个 `tool_call` 都必须有一条 `tool` 消息，否则下一次请求 400。
5. **压缩只改副本**：历史只追加；每次请求重新构造视图；唯一允许变化的是尾部四个块（memory/task/hook/digest）。
6. **记忆不进系统提示**：进尾部，前缀命中 7%→94%；详情走 `memory_search` 工具按需召回。
7. **三道门禁**：绝对分阈值、`min_relevance`（IDF 覆盖度）、`relative_band`（本次最高分的 55%）；把 FP@5 从 0.52 压到 0.35。
8. **子代理默认隔离**：写操作在独立 worktree，只读子代理不隔离（读的是活工作区）；回主树只能走单写者合并队列，且只 fast-forward。
9. **完成要有证据**：todo 标完成要么有文件回执（版本仍匹配），要么 verify 命令通过，不能只凭模型一句话。
10. **失败要分类**：模型调用失败分"换模型能救 / 压缩能救 / 谁都救不了"；记忆、压缩、追踪、hook 都是 best-effort，降级要发 `Degraded` 事件而不是静默。

---

## 4. 三条"别硬讲"的红线

| 简历写法 | 代码现状 | 怎么讲 |
|---|---|---|
| "Plan 每步独立短会话只带 seed，41k→254k 降为单步" | 当前 `/plan` 已收敛为 Codex 式：一次 `process_input("Implement the plan.")`；逐 step 的 ephemeral 执行器在编排重构中被删除 | 讲成"演进"：早期做过逐 step 短会话，实测历史重发 41k/82k/130k/254k；后来为了和 Codex 行为对齐、减少状态机，收敛成单回合执行器，用 goal runner 承担长任务 |
| "缓存命中 92–93%" | 代码/文档测的是 `prefix_shared_ratio`（请求稳定前缀占比），不是 provider 返回的 cached tokens；真实 loop 下会随工作区路径漂移到 87%/77% | 说"前缀稳定率实测 92%，后来改成路径无关的布尔不变量，因为百分比会随路径长度漂移" |
| "回合墙钟 600s" | 代码默认 `turn_timeout_seconds=1800`，`config.example.yaml` 示例是 600 | 说"可配置，示例配置 600s；代码默认 1800s 是为了长任务" |

---

## 5. 代码地图（面试时被问"这个逻辑在哪"）

```text
ai_coding/
├─ core/agent_loop.py        自持 ReAct 循环（3918 行，三拍）
├─ core/turn_policy.py       纯函数停止决策（无 IO，可表驱动测试）
├─ core/turn_books.py        回合账本（计数、失败连胜、nudge 次数）
├─ core/turn_close.py        关回合：digest / handoff / 持久化
├─ core/dispatch.py          工具分发：权限门 → 审批 → 有界并发 → 配对回写
├─ core/guard.py             运行时守卫：重复调用、路径逃逸、密钥
├─ core/context_compression.py  L1/L2/L3/L0 压缩阶段
├─ core/compaction.py        L4 摘要 + checkpoint 合并 + /compact
├─ core/request_assembly.py  一次请求的组装（压缩 → 指令 → 尾部）
├─ core/subagent.py          子代理执行器（同步/后台/worktree）
├─ core/scheduler.py         统一调度门面（槽位、journal、fence、cancel tree）
├─ core/merge_queue.py       单写者合并队列（临时 worktree 证明 → fast-forward）
├─ core/task_journal.py      任务 JSONL journal（append-only，崩溃折叠）
├─ core/write_ahead.py       回合级写前日志（只回放已确认结果）
├─ core/snapshots.py         git stash create + refs 固定，逐文件恢复
├─ memory/service.py         记忆写入/对账/收割/聚合
├─ memory/relevance.py       BM25 + 三道门禁 + 融合
├─ security/permission_gate.py  三态权限门
├─ security/process_sandbox.py  bwrap 策略与机制分离
├─ server/service.py         Unix socket JSON-RPC
└─ frontend/                 OpenTUI + SolidJS
```

---

## 6. 如果面试官只问一个问题

"你觉得这个项目最难的地方是什么？"

答：**难的不是让 Agent 能跑，而是让它在该停的时候停、该问的时候问、崩了能接着跑，而且这些约束不能把模型能力压死。**
具体说，三个矛盾：
- 上下文要省 vs 模型要知道：靠分层压缩 + 可恢复信封 + checkpoint 视图，而不是一刀切摘要；
- 安全要严 vs 任务要能做完：靠三态门 + 审批 + 计划模式白名单 + 子代理 worktree，而不是全拒绝；
- 可恢复 vs 不重复副作用：靠 WAL 只回放"已确认"结果、EffectLedger 回执、lease/fence，而不是无脑重试。
这三组矛盾的处理，才是这个项目真正的工作量。
