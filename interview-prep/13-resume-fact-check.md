# 13 · 简历事实核对：哪些能讲、哪些要改口、哪些别讲

> 用法：面试前 10 分钟对照。每条都标了代码证据。
> **最重要的提醒：你简历上有两个项目。当前仓库只有 AI-Coding。PM Studio 的 LangGraph / PostgreSQL / pgvector / SSE / 11 个 Agent / EvidenceLedger 不要往 AI-Coding 上安。**

---

## 0. 两个项目别串台

| 简历项目 | 技术关键词 | 当前仓库能核对吗 |
|---|---|---|
| **PM Studio · 多 Agent 受控文档工作台** | LangGraph、11 个 TOML Agent、EvidenceLedger、pg_search BM25 + pgvector HNSW、FastAPI + SSE、LiteLLM、MCP | ❌ 不在 `/workspace` |
| **AI-Coding · 自持 ReAct 编程 Agent** | 自研 AgentLoop、36 工具、bwrap、worktree、JSONL journal、BM25 记忆、OpenTUI | ✅ 就是本仓库 |

**面试时最危险的一句话**："我的 Agent 项目用了 LangGraph 和 pgvector。"
→ 那是 PM Studio。AI-Coding 明确"不依赖任何 agent 框架"，存储是 JSON/JSONL，不是 Postgres。

---

## 1. AI-Coding 逐条核对

### 1.1 自持 ReAct 循环

| 简历表述 | 判定 | 代码证据 | 面试怎么说 |
|---|---|---|---|
| 不依赖 Agent 框架，自研 AgentLoop | ✅ | [agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1-L38)、README | 原样说 |
| 每轮压缩副本 → 组装提示 → 单步模型调用 → 有界并发工具分发 → 严格配对回写 → 原子落盘 | ✅ | [agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1030-L1616)、[dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L269-L333) | 原样说，强调"副本"和"配对" |
| 36 个内置工具 | ⚠️ | 35 个 `BaseTool` 子类；装配后约 36 个（含 checkpoint/mcp_call/memory_*） | 说"36 个内置工具（按配置装配）" |
| `tool_search` 延迟加载 | ✅ | [tool_search_tool.py](file:///workspace/ai_coding/tools/tool_search_tool.py)、17 个 `DEFERRED_TOOL_NAMES` | 说"17 个低频工具延迟加载，每次最多 5 个" |
| 并行 ALLOW 组 + 审批屏障 | ✅ | [dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L485-L511) | 原样说，补一句"WARN 单独成组" |
| 回合墙钟 600s | ⚠️ | 代码默认 `turn_timeout_seconds=1800`；`config.example.yaml` 示例 600 | 说"可配置，示例 600s；代码默认 1800s 是为长任务" |
| 单工具超时 min(自身上限, 剩余预算) | ✅ | [dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L133-L141) | 原样说 |
| 统一 killpg 回收子进程 | ✅ | [subprocess_runner.py](file:///workspace/ai_coding/infra/subprocess_runner.py#L1-L20) | 原样说，补"start_new_session + killpg" |

### 1.2 多智能体编排与恢复

| 简历表述 | 判定 | 代码证据 | 面试怎么说 |
|---|---|---|---|
| TaskRequest / Scheduler / TaskRegistry 统一委派 | ✅ | [scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L104-L160) | 原样说三者职责 |
| subAgent 前后台 | ✅ | `run()` / `spawn()`，[scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L152-L314) | 说前台排队、后台 try_reserve |
| 结构化 JSON 结论 | ✅ | `output_schema` → `facts/schema_valid`；原文保留 | 强调"schema 失败不丢结论" |
| git worktree 隔离 | ✅ | [subagent.py](file:///workspace/ai_coding/core/subagent.py#L507-L609) | 补"只读子代理不隔离" |
| merge_agent 单写者合并队列 | ✅ | [merge_queue.py](file:///workspace/ai_coding/core/merge_queue.py#L1-L120) | 补"临时 worktree 预演 + 只 ff" |
| ExecutionSlotPool 槽位 | ✅ | [execution_slots.py](file:///workspace/ai_coding/core/execution_slots.py#L1-L20) | 补"工具组/子代理/fan-out 共享一个池" |
| TaskJournal + lease/fence + 幂等键 + cancel tree | ✅ | [task_journal.py](file:///workspace/ai_coding/core/task_journal.py)、[scheduler.py](file:///workspace/ai_coding/core/scheduler.py#L718-L940) | 补"没有跨进程 lease" |
| Plan 每步独立短会话只带 seed | ❌ **当前代码没有** | 当前 `/plan` 是 [plan_codex.py](file:///workspace/ai_coding/core/plan_codex.py)：`<proposed_plan>` + `"Implement the plan."` 单回合；旧 `plan_executor.py` 已删除 | 讲"演进"：早期做过，41k/82k/130k/254k → 每步只带 seed；后来收敛成 Codex 式，因为状态比收益多 |
| 与 Goal 双驱动 | ✅ | [goal_runner.py](file:///workspace/ai_coding/core/goal_runner.py#L1-L120) | 说六种停止条件 |
| WAL 只回放已确认结果 | ✅ | [write_ahead.py](file:///workspace/ai_coding/core/write_ahead.py#L77-L118) | 补"live turn 不复用，只有 resumed 才回放" |
| EffectLedger 完成门禁（回执或 verify） | ✅ | [effects.py](file:///workspace/ai_coding/domain/effects.py)、[completion.py](file:///workspace/ai_coding/core/completion.py) | 补"unknown 置信度不算" |
| git 快照 undo/redo | ✅ | [snapshots.py](file:///workspace/ai_coding/core/snapshots.py#L1-L80) | 补"untracked 用工具 artifact 白名单，不盲删" |

### 1.3 上下文工程与记忆

| 简历表述 | 判定 | 代码证据 | 面试怎么说 |
|---|---|---|---|
| L3→L1→L2→L4 四层压缩 | ✅ | [context_compression.py](file:///workspace/ai_coding/core/context_compression.py#L1-L10) | 按顺序讲触发条件 |
| 会话级 checkpoint 与 L0 视图 | ✅ | [compaction.py](file:///workspace/ai_coding/core/compaction.py)、L0 microcompact | L0 是按 token 预算清旧 tool result，不调模型 |
| 只摘要新增、三条不丢消息不变量 | ✅ | [features.md](file:///workspace/docs/features.md#L245-L259) | 原样说三条 |
| 历史只追加、压缩只构造每请求视图 | ✅ | [request_assembly.py](file:///workspace/ai_coding/core/request_assembly.py#L559-L615) | 原样说 |
| 前缀 startswith 不变量 | ✅ | [eval-01](file:///workspace/docs/eval-01-offline-baseline.md#L86) | 说"剥离尾部后，请求 N 的稳定部分是 N+1 的精确前缀" |
| 缓存命中 92–93% | ⚠️ **口径不对** | 实测是 `prefix_shared_ratio`：尾部注入 94%，整请求随路径 87%/86%/77% | 说"前缀占比实测 92% 左右；不是 provider cached tokens 命中率；后来改用布尔不变量" |
| BM25 排序 | ✅ | [relevance.py](file:///workspace/ai_coding/memory/relevance.py#L309+) | 补 k1=1.2/b=0.75 |
| 三道门禁（min_relevance / relative_band） | ✅ | [relevance.py](file:///workspace/ai_coding/memory/relevance.py#L93-L143) | 补总分阈值 0.25 + 相对 0.55 + 余弦 0.60 |
| FP@5 0.52→0.35 | ✅ | [features.md](file:///workspace/docs/features.md#L447-L449) | 必须加"自建语料" |
| 可选向量融合 | ✅ | `recall_fusion=blend`，向量 OR 分支 | 补"默认关，失败降级纯 BM25" |
| stake 押注/削减 | ✅ | `STAKE_REWARD_RATE=0.2`、`SLASH=0.3` | 原样说 |
| scene 分组 | ✅ | `SCENE_SUPPORT=3`、`governed_scenes` | 补"开放词表只治理头部" |
| ADD/UPDATE/SUPERSEDE/NOOP 对账收割 | ✅ | [service.py `_reconcile`](file:///workspace/ai_coding/memory/service.py#L920-L1020) | 原样说 |
| 注入从系统提示（7%）移到尾部（94%） | ✅ | [r3-analysis.md](file:///workspace/docs/r3-analysis.md#L221-L229) | 加"受控测量" |

### 1.4 安全、可观测、工程化

| 简历表述 | 判定 | 代码证据 | 面试怎么说 |
|---|---|---|---|
| PermissionGate ALLOW/WARN/DENY | ✅ | [permission_gate.py](file:///workspace/ai_coding/security/permission_gate.py#L423-L605) | 原样说判定顺序 |
| bash 红线 | ✅ | [bash_redlines.py](file:///workspace/ai_coding/security/bash_redlines.py)、tree-sitter | 补"语法树不是正则" |
| 凭据检测 | ✅ | [credentials.py](file:///workspace/ai_coding/security/credentials.py) | 补"trace 落盘前脱敏" |
| 逐次审批 | ✅ | [approval.py](file:///workspace/ai_coding/security/approval.py#L17-L105) | 补 y/N/a/s 与 grant TTL |
| 过期读保护 | ✅ | [read_tool.py](file:///workspace/ai_coding/tools/read_tool.py)、[effects.py](file:///workspace/ai_coding/domain/effects.py) | 补"版本校验，不是加锁" |
| 项目配置执行类字段只信用户层 | ✅ | [loader.py](file:///workspace/ai_coding/config/loader.py#L22-L94) | 补 EXECUTION_KEYS 三项 |
| 过滤在 normalize 后防大小写绕过 | ✅ | [loader.py](file:///workspace/ai_coding/config/loader.py#L540-L560) | 原样说，这是加分点 |
| bwrap 沙箱（读写/网络/AF_UNIX/seccomp，enforce 无沙箱即拒绝） | ✅ | [process_sandbox.py](file:///workspace/ai_coding/security/process_sandbox.py#L1-L78) | 补"读是 denylist，不是 allowlist" |
| Trace JSONL + 脱敏 + HTML/OTLP | ✅ | [trace.py](file:///workspace/ai_coding/core/trace.py)、export_* | 补"导出字节确定性" |
| MCP stdio/HTTP + OAuth | ✅ | [mcp.py](file:///workspace/ai_coding/core/mcp.py) | 补"单 task 会话 + 8k 目录预算" |
| skill_review 自动沉淀 | ✅ | [skill_review.py](file:///workspace/ai_coding/core/skill_review.py) | 补"正反例 + 结构校验" |
| SOP Router（贝叶斯定价 + dendritic index） | ✅ | [sop_router.py](file:///workspace/ai_coding/core/sop_router.py#L1-L90) | 补权重 4/3/2/2、阈值 3、α=0.1 |

---

## 2. 三个必须改口的表述

### 2.1 "Plan 每步独立短会话"

**现状**：当前代码没有逐 step executor。`/plan` 是：

```text
plan 模式（只读）→ <proposed_plan> → 审批 → "Implement the plan." 单回合
```

**怎么讲**：

> "我早期做过逐 step 的版本：每个 step 一个 ephemeral 会话，只带 goal + 计划状态 + 验收，把每回合重发的 41k/82k/130k/254k 历史降下来。但后来发现它引入的状态（步骤会话、收据、seed、验收、重试）比收益多，于是收敛成 Codex 式单回合 + todo/verify。这是一个主动删代码的决策。"

这样既保住简历里的数字，又和代码一致。

### 2.2 "缓存命中 92–93%"

**现状**：文档测的是"前缀占比"，不是 provider 返回的 cached tokens；真实 loop 下会漂移。

**怎么讲**：

> "前缀稳定率在受控测量里是 94%（记忆放尾部 vs 放系统提示 7%）；整请求的比率会随工作区路径漂移到 87%/77%，所以测试最终用的是布尔不变量：剥离尾部后，请求 N 的稳定部分是 N+1 的精确前缀。"

### 2.3 "回合墙钟 600s"

**现状**：代码默认 1800s，示例配置 600s。

**怎么讲**：

> "墙钟可配置，示例配置 600s；代码默认 1800s 是为了长任务。plan-implementing 回合明确没有墙钟，否则长计划会被切断。"

---

## 3. 简历没写、但代码里有的加分点

| 加分点 | 代码 | 怎么用 |
|---|---|---|
| 引用校验（答案引用的代码必须读过） | `_reject_unsupported_claims` | 讲"减少幻觉不是靠 prompt，是靠账本" |
| 写前日志 live turn 不复用 | `allow_replay=resumed` | 讲真实 bug 与修复 |
| 压缩后重置 guard | `dispatcher.guards.reset()` | 讲"状态耦合" |
| 空 step 一次静默重试 | `EmptyStepError` | 讲失败分类 |
| thinking-only 一次补救 | `ThinkingOnlyStepError` | 讲 provider 差异 |
| 流断后请继续 | `_STREAM_CONTINUE` | 讲"不重复已显示文本" |
| 配置先 normalize 再过滤 | loader | 讲供应链安全 |
| 导出字节确定性 | export tests | 讲回归基线 |
| 变异测试 25/25 | mutate_r20/r21 | 讲测试有效性 |

---

## 4. 如果面试官追问 PM Studio

当前仓库没有 PM Studio 代码，无法核对。建议：

- 只讲你记得的、能自圆其说的部分；
- 不要主动把它和 AI-Coding 的技术细节混在一起；
- 如果被问"哪个项目更难"，可以说："AI-Coding 难在运行时约束和恢复；PM Studio 难在受控写入和可追溯（EvidenceLedger / 版本 diff / 回滚）。两个项目的共同点是'AI 只出草案，人确认才写入'。"
- 如果你对 PM Studio 的细节也模糊了，诚实说"那部分我需要看代码才能确认"，比编造好。

---

## 5. 一页纸：面试前最后检查

- [ ] 我能用一句话说清 AI-Coding 是什么。
- [ ] 我能画出"开回合 → 三拍循环 → 关回合"。
- [ ] 我能说出四道预算、七种终态、三类模型失败。
- [ ] 我能解释"为什么 WARN 是屏障"。
- [ ] 我能解释"为什么压缩只改副本"。
- [ ] 我能说出三道记忆门禁的默认值。
- [ ] 我能解释"worktree 不是沙箱"。
- [ ] 我能说出 WAL 为什么 live turn 不复用。
- [ ] 我能主动说三个技术债。
- [ ] 我不会把 PM Studio 的 LangGraph/Postgres 说到 AI-Coding 上。
- [ ] 我不会硬吹"缓存命中 92%"而不带口径。
- [ ] 我不会说"Plan 每步独立会话"而不说"后来收敛了"。
