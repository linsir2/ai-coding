# 09 · Plan / Goal / 崩溃恢复：从"能跑"到"敢让它跑长任务"

> 面试用法：深挖题。面试官会问"计划模式怎么实现""长任务怎么自驱""进程崩了怎么办""文件改了怎么撤销"。
> 关键句：**"恢复不是把整个 Agent 状态存下来，而是记录'哪些副作用已经确认发生'，然后只回放确认过的部分。"**

---

## 1. Plan 模式：当前是 Codex 式，不是逐 step 状态机

### 1.1 当前实现

代码：[plan_codex.py](file:///workspace/ai_coding/core/plan_codex.py)、[commands.py `_handle_plan`](file:///workspace/ai_coding/app/commands.py#L524-L760)

```text
/plan <topic>
  → 切到 plan posture（只读，只允许写 .ai-coding/plan/）
  → 模型在最终消息里给 <proposed_plan>...</proposed_plan>
  → 解析出计划正文，弹"Implement this plan?"审批卡
  → 用户确认 → CodexPlanRunner.run()
        session.plan_implementing = True
        loop.process_input(session, "Implement the plan.")
        （没有墙钟、没有迭代上限；靠上下文窗口/压缩/PRE ladder/模型自停约束）
  → 完成后更新 todo，出 PlanReport
```

### 1.2 为什么从"逐 step 执行器"收敛到单回合

历史实现（已删除的 `plan_executor.py` / `plan_runner.py`）：

- 每个 step 开一个全新 `ephemeral` session，只带 seed（goal + 当前计划状态 + 本步验收）；
- 目的是控制上下文：每回合重发全部历史时，prompt 是 41k / 82k / 130k / 254k；逐 step 短会话把它压到只带 seed。

但逐 step 引入了大量状态：步骤会话、收据、seed、验收门、重试、`plan_max_step_turns`、失败步标记……而 Codex 的实践证明了另一种可能：**计划是文本，执行是一个普通回合**。于是当前代码删掉了旧执行器，只保留：

- `<proposed_plan>` 解析（容忍未闭合标签、代码围栏）；
- `plan_implementing` 标记（无墙钟）；
- todo + verify 作为进度/完成证据；
- `PlanReport`。

> 面试怎么讲：**"我做过逐 step 的版本，实测能把 41k→254k 的历史重发降下来；但后来发现它引入的状态比收益多，于是收敛成 Codex 式单回合 + todo/verify。这是一个'删代码'的决策，不是'加功能'的决策。"**
> 这句话比硬讲"我实现了逐 step"更能体现判断力，也更符合当前代码。

### 1.3 plan posture 的边界

- 只读：edit/shell/subagent/merge/spawn/close 被 deny；
- 唯一可写目录：`.ai-coding/plan/`；
- `parallel_research` 允许（只读 fan-out，研究是计划需要的）；
- 可以用 `<proposed_plan>` 提交计划，也可以用 update_plan 维护计划表。

代码：[agents/registry.py](file:///workspace/ai_coding/agents/registry.py#L44-L80)

---

## 2. Goal 模式：模型自己立案，按轮自驱

代码：[goal_runner.py](file:///workspace/ai_coding/core/goal_runner.py#L1-L120)

### 2.1 与 Plan 的区别

| | Plan | Goal |
|---|---|---|
| 谁立案 | 人（`/plan`） | 模型（`start_goal`）或人（`/goal`） |
| 有没有计划门 | 有（proposed_plan + 审批） | 无 |
| 每轮做什么 | 一个普通回合 | 一个普通回合（主会话，保留连续性） |
| 停止 | 计划完成 / 用户停止 | 模型申报 complete/blocked、轮数、无进展、disarmed、token 预算 |
| 验收 | 可选 verify | 无强制 verify |

### 2.2 每轮的 prompt（浓缩两家参考实现）

```text
[goal] 第 N/M 轮 · 目标：...
以工作区现状、工具结果与会话状态为准（不要拿早先的叙述当现状）。
本轮继续推进真实目标；允许调整做法，不得把目标缩小或换成更省事的版本。
需要时用 todo_write 维护你的步骤清单。
[token 预算：已用 X/Y；接近上限时用本轮收尾...]
结束前自检：完成了吗？只有当前证据逐条满足目标才可 update_goal(complete)；
同一阻塞连续出现 ≥3 轮才可 update_goal(blocked, note)；
否则直接结束本轮，并在回复里说明进展与下一步。
```

代码：[goal_runner.py `goal_round_prompt`](file:///workspace/ai_coding/core/goal_runner.py#L49-L80)

### 2.3 停止条件

| 条件 | 说明 |
|---|---|
| `model-complete` | 模型 `update_goal(complete)`，驱动只在回合结束后读 |
| `model-blocked` | 同一阻塞 ≥3 轮才允许申报 |
| `budget` | `goal_max_rounds`（默认 20），按 episode 计数，崩溃恢复继续同一预算 |
| `no-progress` | 整轮没有任何工具调用（防 spin） |
| `disarmed` | Esc / `/goal off`，每轮重新检查 |
| `token-budget` | episode 级 token 上限 |

> 面试可讲：goal 的关键不是"让模型一直跑"，而是**定义什么叫停**。`no-progress` 是最重要的一个：模型可以说话，但一轮没有任何工具调用，说明它在空转。

---

## 3. Write-Ahead Log：只回放"已确认"的结果

代码：[write_ahead.py](file:///workspace/ai_coding/core/write_ahead.py#L1-L150)、[domain/write_ahead.py](file:///workspace/ai_coding/domain/write_ahead.py)

### 3.1 机制

- 每个回合一个 `WriteAheadLog`，按 `(tool, call_fingerprint)` 记录；
- 调用前 `claim`：写一条 `running` intent 到 session sidecar（落盘）；
- 调用后 `settle`：back-fill `output/data/artifacts`，状态 `ok` / `failed`；
- 回合关闭 `clear`；
- 崩溃后恢复：session 里有 sidecar，`replay_scope` 只包含 `status == "ok"` 的记录；
- **只有 `resumed` 回合才允许 replay**（`allow_replay=resumed`）。

### 3.2 为什么 live turn 不复用

代码里记录了一个真实 bug（eval-08 stage F）：

> 同一回合第二次 `cat` 一个刚被编辑过的文件，分发器从 WAL 返回了第一次的输出（字节和耗时完全一样），模型因此判断"编辑没生效"。

所以：

- **live turn 的重复调用必须真的执行**；
- 只有"崩溃后恢复的回合"才允许从记录回放——因为那时副作用确实已经发生，进程死了，重跑可能重复副作用。

### 3.3 `running` 不算命中

`running` 表示"意图已记录，但结果未知"。恢复时不能把它当成功；必须重跑并重新 settle。
`failed` 也不复用（失败可能是瞬时的）。

> 面试可讲：WAL 的语义是"至少一次 + 幂等确认"，不是"缓存"。把 WAL 当缓存用，就会得到上面那个"编辑没生效"的 bug。

---

## 4. EffectLedger：完成要有回执

代码：[domain/effects.py](file:///workspace/ai_coding/domain/effects.py#L18-L118)、[core/completion.py](file:///workspace/ai_coding/core/completion.py)

### 4.1 回执的三种置信度

| 置信度 | 来源 | 能否满足完成门禁 |
|---|---|---|
| `exact` | write/edit/subagent artifact 明确报告了路径 | ✅ |
| `observed` | bash 启动/结束时 stat 看到文件变化 | ✅ |
| `unknown` | 子代理/worktree 报告了 changed_paths，但主树还没合并 | ❌（只能做诊断） |

回执字段：`path`、`version`、`tool`、`call_id`、`seq`、`kind`（write/delete）、`confidence`。

### 4.2 完成门禁（CompletionGate）

`todo_write` 把某项标 `completed` 时：

1. 如果项声明了 `files`：每个文件必须有 `receipt_for(key, min_seq=item.started_seq)`，且 `receipt.version == 当前文件版本`；否则 `missing` / `stale`；
2. 如果项声明了 `verify`：跑验收命令，必须通过；
3. 如果既没有 files 也没有 verify：`completion_unverified`，拒绝；
4. verify 失败不能被文件回执掩盖（回执只证明"文件是新的"，不证明"测试过了"）。

代码：[completion.py](file:///workspace/ai_coding/core/completion.py#L72-L150)

### 4.3 为什么需要这个

模型很容易说"我完成了"，但：

- 文件可能根本没写；
- 写了但被后续操作覆盖（版本变了）；
- 测试可能没跑；
- 子代理的改动可能还在 worktree 里没合并。

完成门禁把"完成"从**模型声明**变成**可验证事实**。

> 面试可讲：这是"Agent 不能自己给自己发毕业证"的机制。它不是不信任模型，而是让"完成"有可审计的证据。

---

## 5. 撤销/重做：git 快照，不是文件备份

代码：[snapshots.py](file:///workspace/ai_coding/core/snapshots.py#L1-L80)、[agent_loop.py `undo_last_turn`](file:///workspace/ai_coding/core/agent_loop.py#L3367-L3570)

### 5.1 捕获

- 回合开始前：`git stash create`（创建一个 commit，**不**改 `refs/stash`、不动工作树）；
- 用 `git update-ref refs/ai-coding/undo/<session>/<turn>` 固定，防 gc；
- 保留 20 个（`keep=20`）。

### 5.2 恢复

- 逐文件 checkout 快照里的版本；
- **untracked 文件**：`git stash create` 不包含 untracked，所以恢复时要知道"这一回合创建了哪些文件"——来源是工具报告 `ToolArtifact`，不是"现在 untracked 的都删"；
- 删除前先把内容读进 `saved`，redo 才能把它们放回去；
- 返回 `RestoreReport(restored, failed, saved)`：失败要如实报告，不能假装全恢复。

### 5.3 redo

- undo 前先捕获当前状态作为 redo baseline；
- redo 恢复 baseline + 把 undo 时删掉的 created 文件写回；
- 一个 session 只有一个 redo 槽。

> 面试可讲：这里最危险的做法是"untracked 就删"。如果用户在回合运行期间自己创建了一个文件，会被误删。所以只用"工具报告创建过的路径"这个白名单。

---

## 6. 崩溃恢复：三个层次

| 层次 | 记录 | 恢复行为 |
|---|---|---|
| 会话 | session JSON + `open_turn` 标记 | 启动时提示"有一个回合未关闭"，可 resume |
| 回合 | WriteAheadLog sidecar | 恢复的回合只回放 `ok` 记录；`running` 重跑 |
| 任务 | TaskJournal JSONL + fence | 标记 `needs_reconciliation`，不自动重跑；可 resume/close/merge |

### 6.1 `open_turn` 的作用

- 开回合时写 `open_turn = turn_count` 并立刻保存；
- 关回合时清掉；
- 进程崩溃 → 磁盘上留着 `open_turn` → 下次启动知道"这一回合没走完"；
- resume 时不重复追加用户消息（`append_user=False`），turn_count 不递增。

代码：[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L1753-L1763)

### 6.2 恢复的原则

1. **只回放已确认的副作用**（WAL `ok`）；
2. **不自动重跑未确认的任务**（journal `running` → needs_reconciliation）；
3. **恢复也是一个正常回合**：走同样的循环、同样的压缩、同样的终态；
4. **恢复不掩盖失败**：如果恢复的回合再次失败，正常报错。

> 面试可讲：这三条是"至少一次 + 幂等"在 Agent 里的落地。不是"保证 exactly once"（做不到），而是"保证不静默重复、不静默丢失"。

---

## 7. 面试追问与答法

**Q：为什么不把整个 Agent 状态（messages、task、guards、budget）序列化，像 LangGraph checkpointer 那样？**
A：因为状态会腐烂。序列化整个对象图，版本一升级就反序列化失败；而且很多状态是"进程内的缓存"（guards、read marks），恢复后本来就应该重置。这个项目只持久化**事实**：消息、任务、回执、journal；其余在回合开始时重建。

**Q：WAL 和数据库的 WAL 有什么区别？**
A：数据库 WAL 是为了 redo/undo 页；这里是"副作用意图 + 结果"的记录，解决的是"进程死了，这个工具到底跑没跑"。相同点是 append-only + 只回放已确认；不同点是这里没有事务隔离级别。

**Q：undo 能撤销 bash 的副作用吗？**
A：只能撤销 git 能看到的文件变化。`bash` 改了数据库、发了网络请求、删了 gitignore 的文件，undo 都做不到。`RestoreReport.failed` 会如实报告哪些没恢复。这是边界，不是 bug。

**Q：完成门禁会不会让模型很难受？**
A：会，所以有 `verify_item` 回调和 `completion_override_approved`（用户显式覆盖）。但默认必须证据——否则 todo 列表会变成"模型的自述"，失去意义。

**Q：plan 模式为什么没有墙钟？**
A：一个计划项可能是一次长构建/长测试；墙钟会把它拦腰截断。它仍然受上下文窗口、压缩、PRE ladder、模型自停和 goal 轮数约束。没有墙钟不等于没有边界。

---

## 8. 一页纸总结

> Plan：当前是 Codex 式 `<proposed_plan>` + `"Implement the plan."` 单回合；早期逐 step ephemeral 会话已收敛删除（面试讲"演进"）。
> Goal：模型/人立案，按轮自驱，停止条件六种（complete/blocked/budget/no-progress/disarmed/token）。
> 恢复：WAL 只回放 `ok`，live turn 不复用；journal 只标记 needs_reconciliation；open_turn 让崩溃可发现。
> 完成：文件回执（版本匹配）或 verify 通过，unknown 不算；verify 失败不能被回执掩盖。
> 撤销：git stash create + refs 固定，逐文件恢复；created 文件来自工具 artifact 白名单，删前保存供 redo。
