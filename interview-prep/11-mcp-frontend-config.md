# 11 · MCP / 前端 / 配置：生态接入与交付形态

> 面试用法：生态题、工程化题。面试官会问"MCP 怎么接""工具太多怎么办""前端和后端怎么通信""配置怎么分层"。
> 关键句：**"MCP 不是把所有远端工具塞进请求，而是给模型一个受预算约束的目录 + 一个统一的调用容器。"**

---

## 1. MCP：把外部能力接进来，但不让它撑爆请求

代码：[core/mcp.py](file:///workspace/ai_coding/core/mcp.py)（2,077 行）、[tools/mcp_call.py](file:///workspace/ai_coding/tools/mcp_call.py)

### 1.1 传输

| 传输 | 场景 | 说明 |
|---|---|---|
| stdio | 本地 server（`npx` / 可执行文件） | 子进程；可选走 bwrap 沙箱（`mcp.sandbox`，默认 off） |
| HTTP | 远端 server | 流式；支持 OAuth |

### 1.2 会话管理

- 每个 server 一个 `session`，从 connect 到 close；
- 一个 MCP session 在**单个 task** 内被拥有，避免多 task 并发同一个 transport；
- supervisor 负责重连/退避；只有 transport 死了才重建 session（参数错误不重建）；
- `MCP-08`：session 要活够一定时间，重连才重置退避，防止"连上就断"的抖动。

### 1.3 目录预算

> `_CATALOG_BUDGET_CHARS = 8_000`：整个 MCP 目录文本的上限；超了会丢弃配置的 server，并明确告知"catalog budget"。

代码：[mcp.py](file:///workspace/ai_coding/core/mcp.py#L116-L145)

- 每个工具描述有长度上限（对齐 OpenCode 的 catalog 约束）；
- 目录每步从 live state 重新生成；
- 被省略的 server 会有一条 `(N more server(s) omitted: catalog budget)`，不静默截断。

### 1.4 调用容器 `mcp_call`

模型看到的不是 `server__tool` 的几十个 schema，而是**一个** `mcp_call` 工具：

```json
{"server": "...", "tool": "...", "arguments": {...}}
```

- 权限判定用 `BaseTool.permission_name(params)` 重新推导出 `server__tool`，按真实远端工具判权限；
- 如果远端工具不可调用（未连接/未知/白名单外），返回一个"列出真实工具"的结果，而不是弹审批；
- 这样既不把 schema 撑爆，也不绕过权限。

代码：[dispatch.py `_authorized_name`](file:///workspace/ai_coding/core/dispatch.py#L144-L151)

### 1.5 OAuth

- 支持 `MCPOAuthConfig`；
- token 存储、刷新、过期处理；
- 连接失败降级为"该 server 不可用"，不阻塞其他 server；
- `mcp.sandbox` 开启时，stdio server 走与 bash 同一套 process sandbox。

> 面试可讲：MCP 的工程难点不是协议，是**工具面预算**和**权限身份**。几十个远端工具的 schema 会把每一步请求撑爆；而 `mcp_call` 是一个容器，权限必须按"它实际要调的那个远端工具"判，不能按容器名判。

---

## 2. 前端：OpenTUI + SolidJS，Unix socket JSON-RPC

### 2.1 进程结构

```text
bun ai_coding/frontend/src/index.tsx
        │  AI_CODING_SOCKET=/tmp/ai-coding-<pid>.sock
        ▼
IpcService（Python，daemon serve thread）
        │  Content-Length framed JSON-RPC 2.0
        ▼
handlers（session.prompt / session.command / approval 应答 / event 通知）
        │  run_coroutine_threadsafe
        ▼
asyncio world（AgentLoop / Scheduler / Memory ...）
```

代码：[server/service.py](file:///workspace/ai_coding/server/service.py#L1-L19)、[server/launcher.py](file:///workspace/ai_coding/server/launcher.py)、[server/handlers.py](file:///workspace/ai_coding/server/handlers.py)

### 2.2 线程模型

- 一个 daemon serve 线程阻塞在 `accept()` + `JsonRpcStreamReader.listen`；
- 请求分发到 `Endpoint` 线程池；
- 需要 asyncio 的 handler 用 `run()`（`run_coroutine_threadsafe` 阻塞桥）或 `spawn()`（fire-and-forget）；
- 事件用 `notify()` 推给前端（writer 自带锁）；
- 审批是 **server-initiated request**：前端弹面板，答案作为 response 回来，Python 侧用 `asyncio.wrap_future` 等。

### 2.3 前端结构

```text
src/
├─ types/        事件/状态类型
├─ ipc.ts        JSON-RPC 客户端
├─ state/        session / agents / replay（事件 → 视图）
├─ component/    message / toolcard / prompt / permission / sidebar ...
├─ routes/       主界面
└─ dialog/       sessions / memory / mcp / models / permissions ...
```

- `/` 或 `ctrl+x p` 命令面板；
- `shift+tab` 切换 build/plan；
- 审批卡、工具卡、todo 侧栏、trace 导出都在 TUI 里；
- 前端测试 505 条（R20b）。

> 面试可讲：为什么不用 Web？因为终端是编程任务的原生环境，且 IPC 比 HTTP 少一层鉴权/跨域/部署。代价是前端要用 OpenTUI 这种相对新的库，首次启动要 bun + 网络装依赖。

---

## 3. 配置：三层 + 信任边界

### 3.1 层次

```text
默认值（Pydantic）
  ← 用户层 ~/.config/ai-coding/config.yaml
  ← 项目层 <workspace>/.ai-coding/config.yaml（受信过滤）
  ← 环境变量（API key 等）
```

代码：[config/loader.py](file:///workspace/ai_coding/config/loader.py#L520-L590)

### 3.2 项目层过滤

- `EXECUTION_KEYS = {hooks, mcp, process_sandbox}`：只有用户层能设，项目层要设必须 `AI_CODING_TRUST_PROJECT=1`；
- `PROJECT_FORBIDDEN_MEMBERS`：`ai.websearch_api_key`、`tracing.dir`、`security.auto_approve_tools`；
- `MODEL_DESTINATION_MEMBERS`：`base_url` / `api_key` / `provider`（防止把请求发到别处/盗 key）；
- **先 normalize 再过滤**：防 `Hooks` / `MCP` 大小写绕过。

### 3.3 配置示例的关键默认值

| 配置 | 默认/示例 | 说明 |
|---|---|---|
| `ai.max_tool_iterations` | 100（AIConfig 默认；≤0 = 不设上限） | 迭代上限 |
| `ai.turn_timeout_seconds` | 600（示例）/ 1800（代码） | 回合墙钟 |
| `ai.max_concurrent_tools` | 4 | 工具并发 |
| `ai.max_concurrent_subagents` | 3 | 子代理并发 |
| `ai.subagent_timeout_seconds` | 600 | 子代理超时 |
| `ai.max_context_tokens` | 0 | 0 = 跟随模型窗口 |
| `ai.max_messages` | 50 | L1 阈值 |
| `ai.per_result_persist_bytes` | 30000 | L3 阈值 |
| `memory.recall_*` | 0.25 / 0.25 / 0.55 | 三道门禁 |
| `process_sandbox.mode` | enforce | 无沙箱即拒绝 |
| `mcp.catalog` 预算 | 8000 字符 | 目录上限 |

代码：[config.example.yaml](file:///workspace/config.example.yaml)

---

## 4. 部署形态

- `uv tool install --from .` 或 `pipx install .`；
- 首次启动：bun ≥1.2 + 网络安装前端依赖；之后离线复用；
- 可执行 `ai-coding` 起 TUI；`--version` / `config init` / `config path`；
- Docker/Caddy 是可选的容器化运行方式，不是核心依赖；
- 支持矩阵：Python ≥3.10；bash 工具仅 Linux；bwrap 不可用时 enforce 拒绝。

> 面试可讲：这是一个**本地优先**的工具，不是 SaaS。所有状态（session、trace、memory、tasks、undo refs）都在工作区或用户目录里，用户可以直接看、直接删、直接备份。

---

## 5. 面试追问与答法

**Q：MCP server 返回 100 个工具怎么办？**
A：目录有 8k 字符预算，超了会丢弃并明确告知；单个工具描述有长度上限；调用统一走 `mcp_call`，所以 schema 不会随工具数线性膨胀。模型看到的是"目录 + 一个容器"，不是 100 个 schema。

**Q：MCP 工具怎么过权限？**
A：`mcp_call` 的 `permission_name(params)` 会推导出 `server__tool`，权限门按真实远端工具判；容器本身不是授权单位。这样既不会给容器一个"万能通行证"，也不会为每个远端工具建一个 BaseTool。

**Q：前端崩了，后端会怎样？**
A：IPC 断开，后端继续跑完当前回合并落盘；审批请求会超时/失败关闭。重连后可以从 session 恢复。后端不依赖前端存活。

**Q：为什么用 Unix socket 而不是 HTTP？**
A：单机、单用户、无跨域、无鉴权需求；Unix socket 的权限就是文件权限。HTTP 会引入端口、CORS、认证、TLS 一堆与核心无关的问题。

**Q：项目配置为什么不能设 hooks？**
A：因为 hooks 会执行任意命令。你在仓库里运行工具，信任的是这个目录作为工作区，不是目录里某个作者写的配置文件。要信任必须显式设 `AI_CODING_TRUST_PROJECT=1`。

---

## 6. 一页纸总结

> MCP：stdio/HTTP + OAuth；一个 server 一个 session，单 task 拥有；目录 8k 预算；调用统一走 `mcp_call`，权限按 `server__tool` 判。
> 前端：OpenTUI + SolidJS，Unix socket JSON-RPC 2.0，审批是 server-initiated request；后端不依赖前端存活。
> 配置：默认 ← 用户层 ← 项目层（受信过滤）← 环境变量；执行类字段只信用户层，先 normalize 再过滤。
> 部署：本地优先，状态跟着工作区走；Linux + bwrap 是明确的支持边界。
