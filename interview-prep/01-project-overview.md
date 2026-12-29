# 01 · 项目总览：为什么做、和谁不一样、用了什么

> 面试用法：这一篇是"动机题 + 定位题"的底稿。面试官问"介绍一下这个项目""为什么不用现成框架""和 Claude Code 有什么区别"，都从这里取材。

---

## 1. 一句话定位

**AI-Coding 是一个跑在终端里的、自持 ReAct 循环的编程 Agent。**
它能读代码、改文件、跑命令、跑测试、委派子任务；但它真正的卖点是**受控**：
每一步可见、危险操作先审批、上下文有预算、失败有结构化终态、进程崩了能恢复。

代码里的自我描述：

> "It doesn't depend on any agent framework: the ReAct loop, tool dispatch, permissions, context compression, memory and sessions all live in this repository. The model call is just a replaceable `ChatEngine` port."
> —— [README.md](file:///workspace/README.md#L1-L8)

---

## 2. 为什么做这个项目（动机链）

### 2.1 直接动机：模型直接改仓库，不可控

一个朴素的 `while True: response = llm(messages); run_tools(response)` 在 demo 里能跑，在真实仓库里会遇到六类问题：

| 问题 | 具体表现 | 项目里的对应设计 |
|---|---|---|
| 死循环 / 原地打转 | 同一个 `read` 调 18 次；失败后重复同样命令 | `TurnPolicy` 的失败连胜、stall、search ladder；`DuplicateCallGuard` / `FailedRepeatGuard` |
| 上下文爆掉 | 工具输出越堆越多，最后 400 | L3 持久化 / L1 裁剪 / L2 可恢复信封 / L4 摘要 / 硬裁剪 |
| 写坏了没法回 | 改错文件只能手动 git | 回合前 git 快照 + `/undo` `/redo` |
| 危险操作 | `rm -rf /`、`sudo`、`mkfs`、强推 | bash 红线 + 三态权限门 + 逐次审批 |
| 工具结果对不上 | 拒绝/超时后没有 `tool` 消息，下一次请求 400 | 分发器保证"每个 `tool_call` 必有一条结果" |
| 进程崩了任务丢 | 长任务跑到一半断电 | write-ahead log + task journal + lease/fence |

### 2.2 深层动机：想要"能指着每一行解释"的 Agent

这是我在面试里最想说的一点：

> **用框架搭 Agent，面试时你只能解释框架；自己写循环，你才能解释每一个决策。**

代码里的注释反复出现同一句话：*"A loop you cannot read is not 'ours' any more."*（[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L31-L37)）
所以这个项目的结构不是"一个巨大的 `run_agent()`"，而是把每个可判定的问题拆成独立单元：

- **什么时候继续/停止** → `core/turn_policy.py`（纯函数，无 IO、无 asyncio，可表驱动测试）
- **这一轮请求长什么样** → `core/request_assembly.py`（压缩 → 指令 → 尾部）
- **工具能不能跑、怎么跑** → `core/dispatch.py`（权限 → 审批 → 并发 → 回写）
- **回合留下什么** → `core/turn_close.py`（digest、handoff、持久化）
- **模型怎么调** → `ai/engine.py` 的 `ChatEngine` 端口（只跑一步）

### 2.3 谁会用、为什么用（用户价值）

| 用户 | 痛点 | 这个项目给什么 |
|---|---|---|
| 个人开发者 | 想让 AI 改一个不熟的仓库，但怕它乱改 | 每一步可见、写前审批、undo/redo、沙箱 |
| 需要长任务的人 | 跑到一半超时/断网/崩溃，前面白干 | 回合终态、WAL、journal、resume |
| 需要审计的人 | 不知道 AI 为什么这么改 | trace JSONL + HTML/OTLP，工具/审批/压缩全记录 |
| 想接自己工具的人 | 每家 Agent 的工具协议都不一样 | MCP + SKILL.md + 36 个内置工具的统一注册表 |

**一句话价值**：它不是"更聪明的编程助手"，是"**你敢把仓库交给它跑长任务的编程助手**"。

### 2.4 为什么是这种架构（而不是单体 / 微服务 / 框架）

| 方案 | 为什么不选 |
|---|---|
| 一个大的 `run_agent()` | 3,918 行后没人能改；停止条件、压缩、审批会互相缠绕（R6 真实发生过） |
| LangGraph 状态机 | 审批屏障、每请求视图、WAL/journal 恢复都要塞进节点；抽象成本 > 收益 |
| 微服务（网关 + 工具服务 + 记忆服务） | 单机 CLI，多进程会带来序列化、部署、调试成本；IPC 已经是 Unix socket |
| 纯 prompt 工程 | 约束（权限/预算/终态）无法用 prompt 保证；模型可以忽略 prompt，但不能忽略代码 |

**选的是"分层单体 + 端口适配"**：domain 纯数据、core 编排、tools/security/ai/memory 各自可替换，组合根装配。这样既能单测每个单元，又不需要分布式复杂度。

---

## 3. 和 Claude Code / Codex / OpenCode 的差别

项目里有专门的竞品分析文档（[eval-07-competitor-analysis.md](file:///workspace/docs/eval-07-competitor-analysis.md)），我提炼成面试能讲的四点：

| 维度 | 常见做法 | 这个项目 | 为什么 |
|---|---|---|---|
| 循环归属 | 用 LangGraph / 厂商 SDK 的 agent loop | 自研 `AgentLoop`，引擎只有 `step()` | 停止条件、审批屏障、上下文视图、崩溃恢复都要能改 |
| 计划执行 | 复杂状态机 / 每步一个子会话 | 当前收敛为 Codex 式：`<proposed_plan>` + `"Implement the plan."` 单回合 | 状态机越复杂，恢复和调试越难；Codex 的极简形态被验证有效 |
| 上下文 | 超限就摘要 / 直接截断 | 四层压缩 + checkpoint 视图 + 可恢复信封 + 归档 | 摘要会丢证据，截断会 400；要"省 token 但不丢可追溯性" |
| 多智能体 | 共享内存里互相调用 | 统一 Scheduler + 槽位池 + worktree 隔离 + 单写者合并 | 并发写同一棵树必然冲突；隔离 + 串行合并是可证明的 |

**不要说**"我比 Claude Code 强"。要说："我选了和它们不同的取舍，并且把取舍写进了不变量和测试。"

---

## 4. 技术栈（以及每个选择的理由）

### 4.1 后端

| 技术 | 用在哪 | 为什么是它 |
|---|---|---|
| Python 3.10+ / asyncio | 全部编排 | 生态、类型、异步 IO；`mypy --strict` |
| Pydantic v2 | 配置模型 | 配置是外部输入，需要边界校验 |
| OpenAI SDK | `OpenAIChatEngine` | 任何 OpenAI 兼容端点都能接；只是 `ChatEngine` 的一个实现 |
| `mcp` SDK | MCP stdio/HTTP | 官方协议实现，不自己造协议 |
| httpx | webfetch | 流式读、手动跟跳转，SSRF 守卫能逐跳重跑 |
| tree-sitter + tree-sitter-bash | bash 红线解析 | 正则分不清引号里的 `;`，也分不清 `cat $(rm -rf /)`；语法树才行 |
| python-lsp-jsonrpc | 前端 IPC | vscode-jsonrpc 的 Python 端口，和 TS 端同协议 |
| pathspec | 工作区遍历 | 和 git 的 ignore 语义一致，避免 fallback 与 ripgrep 打架 |

### 4.2 前端

| 技术 | 用在哪 | 为什么 |
|---|---|---|
| OpenTUI + SolidJS | 全屏 TUI | 终端里的响应式 UI；细粒度更新，适合流式 token |
| TypeScript | 全部前端 | 事件 → 视图的映射需要类型 |
| bun | 构建/测试 | 启动快；`bun test` 505 条前端测试 |

### 4.3 存储与运行时

| 技术 | 用在哪 | 为什么 |
|---|---|---|
| JSON / JSONL | 会话、trace、task journal | 可读、可 diff、崩溃后能逐行恢复；个人项目不引入数据库 |
| git | worktree 隔离、快照、合并 | 用户仓库本来就有 git；worktree 是天然的写隔离 |
| bwrap | 进程沙箱 | Linux 上无需 root 的用户命名空间方案；enforce 无沙箱即拒绝 |
| Docker / Caddy | 部署（可选） | 只在需要容器化运行时用；核心是本地 CLI |

> 面试提醒：如果面试官问"为什么不用 Postgres / Redis / 向量库"，答案是：**这是单用户本地 CLI，状态必须跟着仓库走**。引入数据库会让"换一台机器继续干"和"崩溃后人工检查"都变难；JSONL + git 是这里更合适的基础设施。

---

## 5. 规模与质量数据（可讲，但要知道口径）

| 指标 | 数值 | 口径 |
|---|---|---|
| 后端代码 | ~70.8k 行 / 186 文件 | `ai_coding/**/*.py` |
| 核心循环 | 3,918 行 | `core/agent_loop.py` |
| 子代理 | 2,643 行 | `core/subagent.py` |
| 上下文压缩 | 2,465 行 | `core/context_compression.py` |
| 工具类 | 35 个 | `tools/*.py` 中继承 `BaseTool` 的类 |
| 延迟加载工具 | 17 个 | `DEFERRED_TOOL_NAMES` |
| 测试 | 5,121 个 test 函数 / 339 文件 | `grep -c "def test_"` |
| 前端测试 | 505 通过（R20b 记录） | `bun test` |
| 真机评测 | 全栈任务 TaskFlow：后端 11 个 pytest 通过、前端 build 成功 | [eval-05](file:///workspace/docs/eval-05-fullstack-task.md) |
| 沙箱验收 | 53 passed, 2 skipped（跳过的是"bwrap 可用时反而不跑"的反向守卫） | [eval-08](file:///workspace/docs/eval-08-h3-postmortem.md#L200-L205) |

> 口径提醒：5,121 是测试函数数量，不是"全部通过"的证据；CI 记录在 `.github/workflows` 和 docs 的验收报告里。面试时说"5 千多条测试"即可，别把它说成"覆盖率 90%"。

---

## 6. 项目里最值得讲的 6 个设计决定

1. **引擎只跑一步**：`ChatEngine.step()` 不持有循环，不追加消息；"跑完一个回合"是循环的职责。换模型只需实现一个端口。
2. **state 不挂 checkpointer**：会话历史 + 任务清单是唯一真相源；回合是视图。恢复靠 WAL 和 journal，而不是序列化整个 Agent。
3. **审批是并发屏障**：不是"先全部并发再弹窗"，而是"能并发的只有连续 ALLOW + parallel_safe；WARN 单独成组"。
4. **压缩只改副本**：历史只追加，压缩构造每请求视图；唯一允许变化的是尾部块，这样前缀缓存才保得住。
5. **记忆是"按需召回"而不是"全量注入"**：尾部只放 ≤600 字符的约束索引，详情走 `memory_search`；注入位置从系统提示移到尾部，前缀命中 7%→94%。
6. **完成要有证据**：todo 完成需要文件回执（版本匹配）或 verify 通过；`unknown` 置信度的回执不算数。这是"Agent 不能自己给自己发毕业证"。

---

## 7. 面试官可能在这里追问

**Q：这个项目和"让 GPT 自己写代码"有什么本质区别？**
A：区别不在模型，在**约束系统**。模型能力是外生的；我能控制的是：给它看什么（上下文）、允许它做什么（权限）、它做完之后我们信什么（回执/verify）、失败之后怎么收场（终态/恢复）。这四件事构成了这个项目 70% 的代码。

**Q：为什么是终端，不是 IDE 插件 / Web？**
A：终端是编程任务的原生环境：仓库、命令、测试、git 都在这里。IDE 插件要处理宿主生命周期，Web 要处理多租户和鉴权；这两个问题会把项目从"Agent 运行时"变成"产品工程"。终端 + Unix socket + TUI 是最小可验证形态。

**Q：如果重做，你会砍掉什么？**
A：会砍掉早期"逐 step 的 plan executor"——它引入了大量状态（步骤会话、收据、seed、验收），但收益可以被 goal runner + todo verify 覆盖。当前代码已经收敛掉了，这是正确的方向。

**Q：这个项目最大的技术风险是什么？**
A：沙箱依赖 Linux 用户命名空间（bwrap），在没有权限的环境里 enforce 会直接拒绝 bash；这是"诚实地不可用"，不是"偷偷降级"。产品化时要么提供容器后端，要么明确支持矩阵。

---

## 8. 一页纸总结（背下来）

> AI-Coding 是一个不依赖 Agent 框架的终端编程 Agent。它把"模型能改代码"变成"模型在约束下改代码"：自研 ReAct 循环负责何时停、何时问、何时压缩；分发器负责权限、审批、并发和结果配对；四层压缩 + 尾部注入保住上下文和前缀缓存；BM25 + 三道门禁做跨会话记忆；子代理在 git worktree 里隔离写，合并走单写者队列；WAL、journal、lease/fence 和 git 快照负责崩溃恢复与 undo/redo。规模约 7 万行 Python + 124 个前端文件，5 千多条测试。
