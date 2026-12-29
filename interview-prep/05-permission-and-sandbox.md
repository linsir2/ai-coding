# 05 · 权限与沙箱：让"能改代码"变成"在边界内改代码"

> 面试用法：安全题。面试官会问"模型执行 rm -rf 怎么办""怎么防止它读 ~/.ssh""审批能不能被绕过""沙箱不可用怎么办"。
> 关键句：**"四层防线：权限门判意图、审批给人看、路径沙箱管文件、bwrap 管进程；任何一层不可用都失败关闭。"**

---

## 1. 四层防线总览

```text
模型发起 tool_call
   │
   ├─ ① PermissionGate（静态策略）
   │     硬拒绝：bash 红线 / 配置 deny / 技能策略
   │     代理否决：agent 层的 deny 绝对优先
   │     规则层：base → config → agent → operator → session → global，最后匹配胜出
   │     已保存 grant：可以回答问题，但不能重开拒绝
   │     未知工具：失败关闭
   │
   ├─ ② Approval（人）
   │     WARN → 弹审批：y / N / a(always) / s(stop)
   │     无回调 = 拒绝；回调异常 = 拒绝；DENY 不因审批放行
   │
   ├─ ③ Path Sandbox（文件工具）
   │     只允许工作区 + 显式 extra roots；realpath 解析后判断，防 symlink/.. 逃逸
   │     read/write 分治；plan 模式只允许 .ai-coding/plan/
   │
   └─ ④ Process Sandbox（bash / 后台作业 / MCP stdio）
         bwrap：写边界、读 denylist、AF_UNIX 掩码、网络 deny/proxy
         enforce 模式下没有可用沙箱 → 拒绝执行，而不是偷偷裸跑
```

---

## 2. PermissionGate：三态与判定顺序

代码：[permission_gate.py `check`](file:///workspace/ai_coding/security/permission_gate.py#L423-L605)

### 2.1 顺序（顺序本身是安全语义）

1. **硬拒绝层**：bash 红线、配置 deny、技能策略。任何规则都不能重开。
2. **agent 否决**：agent 层单独评估；它的 `deny` 是绝对的，session 的 `allow` 不能重开（M1b）。
3. **规则层**：base → config standing → agent → operator 文件 → session → global，**last match wins**；多个 subject（路径/命令）任一被拒就拒绝。
4. **已保存 grant**：只回答"这个问题我批过"，不能重开拒绝；且在规则 allow 之前判断，避免"批过一次就绕过 workspace 边界"。
5. **规则结论**：allow（还要过 workspace 边界）/ ask（转 WARN）/ 未知工具 fallback（失败关闭）。

### 2.2 三个 verdict

| verdict | 含义 | 分发器行为 |
|---|---|---|
| `ALLOW` | 规则明确允许 | 可直接执行；`parallel_safe` 时可进并发组 |
| `WARN` | 需要人确认 | 单独成组，弹审批；`y` 本次、`a` 记住资源、`N` 拒绝、`s` 停止整个回合 |
| `DENY` | 硬拒绝 | 结构化拒绝，不弹审批 |

代码：[approval.py](file:///workspace/ai_coding/security/approval.py#L17-L105)

### 2.3 几个"防绕过"细节

- **名字规范化**：模型写 `Bash`，注册表 fallback 找到 `bash`，但必须把 call 名字改回 `bash`，否则红线 guard 按精确名匹配会漏（[dispatch.py](file:///workspace/ai_coding/core/dispatch.py#L427-L434)）。
- **guard 改写后重新过门**：guard 可以改参数（比如规范化路径），改写后必须重新判权限，失败关闭。
- **`merge_agent.verify_cmd` 先按 bash 判**：它携带任意 shell 命令；如果只看 merge 工具本身，就能用 `verify_cmd="rm -rf /"` 绕过红线（[permission_gate.py](file:///workspace/ai_coding/security/permission_gate.py#L452-L468)）。
- **`shell_read` 请求网络 = DENY**：只读 shell + 主机网络是自相矛盾，直接拒绝而不是让用户审批一个注定失败的工具。
- **未知工具不弹审批**：工具表是我们给的，未知名字是幻觉；弹审批只会浪费人的注意力。

---

## 3. bash 红线：为什么用 tree-sitter 而不是正则

代码：[bash_redlines.py](file:///workspace/ai_coding/security/bash_redlines.py)（703 行）、[redline_corpus.py](file:///workspace/ai_coding/security/redline_corpus.py)、[bash_tool.py](file:///workspace/ai_coding/tools/bash_tool.py)

红线包括：`rm -rf /`、`sudo`、`mkfs`、强推、写 `/dev/sd*`、fork bomb、`chmod 777 /`、管道到 shell 等。

**为什么正则不够**：

- `echo "a; rm -rf /"` 里的 `;` 不是命令分隔符；
- `cat $(rm -rf /)` 里的 `rm` 是命令替换；
- `bash -c "rm -rf /"` 是嵌套 shell；
- 变量拼接 `X=rm; $X -rf /` 需要数据流。

tree-sitter-bash 给出语法树，能区分"命令位置"和"字符串位置"，也能递归检查命令替换。解析失败时**失败关闭**（当作危险）。

> 面试可讲：红线不是"黑名单字符串"，是"语法结构 + 语料回归"。`redline_corpus.py` 里有正反例，`redline_benchmark.py` 跑准确率。

---

## 4. 凭据检测与过期读保护

### 4.1 凭据检测

[credentials.py](file:///workspace/ai_coding/security/credentials.py)：工具输出/参数里出现 `sk-...`、`ghp_...`、`AKIA...`、私钥块、`Bearer <token>` 等，会被识别。用途：

- trace 落盘前脱敏（见 10）；
- 防止模型把密钥写进文件/提交；
- 审批卡上提示"这个参数里有凭据"。

### 4.2 过期读保护（stale read）

[read_tool.py](file:///workspace/ai_coding/tools/read_tool.py)、[stale_read.py](file:///workspace/ai_coding/tools/stale_read.py)、[file_state_tracker.py](file:///workspace/ai_coding/security/file_state_tracker.py)

规则：

- `read` 记录 `(path, version, range)`，version 是内容哈希/mtime+size；
- `write` / `edit` 前检查：如果文件版本在"读之后"变了，拒绝并提示重新读；
- 写成功后使该文件的读账本失效（`invalidate_reads`），因为旧内容不能作为引用证据；
- 同一回合内重复读同一范围，第一次返回指针"已读过"，第二次返回正文（模型问两次说明它真的丢了）。

代码：[agent_loop.py](file:///workspace/ai_coding/core/agent_loop.py#L2490-L2586)、[domain/effects.py](file:///workspace/ai_coding/domain/effects.py#L91-L111)

> 面试可讲：这是"读-改-写"竞态的最小解法。不是加锁，而是**版本校验 + 失败重读**；因为工作区可能被用户/其他进程同时改。

---

## 5. 运行时守卫（Guard）：需要记忆的策略

代码：[guard.py](file:///workspace/ai_coding/core/guard.py#L1-L140)

权限门是静态表，只看"这个调用本身"；guard 看"这个回合已经发生了什么"：

| guard | 作用 | 默认 |
|---|---|---|
| `FailedRepeatGuard` | 同一失败调用重复 | 常驻，建议式 |
| `DuplicateCallGuard` | 同一 `(tool, params)` 指纹重复 | `duplicate_threshold=2`，建议式 |
| `BashPolicyGuard` | 用户自定义 deny/confirm 命令 | 配置开启 |
| `PathEscapeGuard` | 命令/参数逃出工作区 | `strict_paths` 开启 |
| `SecretGuard` | 历史中出现密钥 | `redact_history` 开启 |

三条原则（代码注释）：

1. **失败关闭**：guard 抛异常 = 拒绝；
2. **纯函数、无 IO**：只看 `ToolContext` + 只读 `TurnView`，可单测；
3. **建议式 vs 硬拒**：重复调用默认只加一句建议，不硬拒；只有 strategy/fatigue ladder 的 L2 窗口打开时才硬拒。因为"重复读同一文件"有时是合理的（文件被改了）。

---

## 6. 进程沙箱：bwrap 的策略/机制分离

代码：[process_sandbox.py](file:///workspace/ai_coding/security/process_sandbox.py#L1-L78)

### 6.1 两个对象

- `ProcessSandboxPolicy`：**该不该隔离、隔到什么程度**（不关心机制）；
- `SandboxBackend`（`BwrapBackend`）：**怎么隔离**（不关心策略）。

`spawn_argv()` 是唯一的包装入口：bash 和后台作业都走它，谁忘了包一层，测试会发现。

### 6.2 三层边界

| 层 | 做法 | 诚实说明 |
|---|---|---|
| 写 | 只 bind 工作区 + 配置的 writable paths，其他只读或不可见 | enforce 下越界写直接失败 |
| 读 | `--ro-bind / /` + 默认 denylist（`~/.ssh`、`~/.aws`、仓库凭据等） | 是 denylist，不是 allowlist；因为根是只读全绑 |
| AF_UNIX | pathname socket 掩码；可选 seccomp 拒绝 `socket(AF_UNIX)` | `--ro-bind / /` 已经绑了全部根，路径级控制有限；seccomp 才能兜住 abstract namespace |
| 网络 | `inherit` / `off` / `deny` / `proxy`，默认 deny | 没有网络墙的读写墙会漏（读到的内容可以发出去） |

### 6.3 构造分级（tiers）

bwrap 的参数不是每种内核都支持，所以按"最强 → 最弱"尝试，第一个真正能跑的胜出：

- `full`：用户命名空间 + pid 命名空间 + `/proc` + 全部 mask + seccomp；
- `no-proc` / 其他：必须用 `--tmpfs /proc` 关掉 host pid 逃逸；
- 每一档都带 `--unshare-user-try`，因为容器里常常没有 `CAP_SYS_ADMIN`。

**探测跑的是完整构造**（`wrap(["/bin/true"])`），不是只 `which bwrap`——否则会出现"探测通过、真调用失败"。

### 6.4 enforce 的语义

`process_sandbox.mode: enforce` 时，如果沙箱不可用，**bash 直接拒绝**，而不是裸跑。
`warn` 模式会降级并显式告知；`off` 才不隔离。

> 面试可讲：这是"诚实地不可用"。很多项目在沙箱不可用时静默裸跑，用户以为有保护；这里宁可让 Agent 失去 bash 能力，也不给假的安全感。

---

## 7. 配置信任：项目配置不能给自己授权

代码：[config/loader.py](file:///workspace/ai_coding/config/loader.py#L22-L94)、[L540-L590](file:///workspace/ai_coding/config/loader.py#L540-L590)

问题：你在一个仓库里运行 `ai-coding`，仓库里的 `.ai-coding/config.yaml` 是仓库作者写的，不是你写的。它不能：

- 开 `hooks`（执行任意命令）；
- 加 `mcp` server（连外部）；
- 关 `process_sandbox`（关掉写边界）；
- 改 `models.*.base_url` / `api_key` / `provider`（把请求发到别处 / 盗密钥）；
- 设 `security.auto_approve_tools`（给自己免审批）；
- 设 `ai.websearch_api_key`、`tracing.dir`、`memory.embeddings.cache_path`。

实现：

- `EXECUTION_KEYS = {hooks, mcp, process_sandbox}`，只有用户层能设；项目层要设必须 `AI_CODING_TRUST_PROJECT=1` 显式信任；
- `PROJECT_FORBIDDEN_MEMBERS` / `PROJECT_FORBIDDEN_NESTED` / `MODEL_DESTINATION_MEMBERS` 做细粒度过滤；
- **先 normalize 再过滤**：`_to_snake` 会把 `Hooks` / `MCP` / `Mcp` 变成 `hooks` / `mcp`；如果先过滤原始文档，大小写变体就能绕过（代码注释明确写了这一点）。

> 面试可讲：这是"配置也是不可信输入"的典型案例。供应链攻击不一定在依赖里，也可能在仓库的配置文件里。

---

## 8. 威胁模型与已知边界（主动说，显得可信）

| 威胁 | 覆盖 | 边界 |
|---|---|---|
| 模型执行 `rm -rf /` | 红线 + 审批 + 沙箱 | 语法变体靠 corpus 回归，不可能 100% |
| 模型读 `~/.ssh` | bwrap 读 denylist | denylist 之外的敏感路径仍可读；要更强需 allowlist 根 |
| 模型把密钥发到网络 | 网络默认 deny / proxy | `network_permissions=inherit` 需逐次审批 |
| 仓库配置自我授权 | 执行类字段只信用户层 | `AI_CODING_TRUST_PROJECT=1` 是操作者显式放弃 |
| 子代理写坏主树 | worktree 隔离 + 单写者合并 | 只读子代理不隔离（读活树），但它不能写 |
| 后台作业并发写 | 启动时占锁，后续不保证 | 文档明确：需要串行就用前台 |
| 恶意 MCP server | 工具名/描述做边界检查；默认不沙箱 | `mcp.sandbox` 默认 off，开启后 stdio server 走同一沙箱 |

---

## 9. 面试追问与答法

**Q：审批会不会很烦？**
A：默认 write/edit/bash 逐次审批；但 `a` 可以记住资源（grant TTL 24h），plan 模式只能写 `.ai-coding/plan/`，子代理内部是 `AutoApproveCallback`（无人可问，必须自动）。烦不烦是产品问题，安全默认值是工程问题。

**Q：DENY 和 WARN 的边界怎么定？**
A：DENY 是"无论谁批都不该跑"：红线、配置 deny、只读模式下的写、未知工具。WARN 是"需要人判断"：写文件、跑命令、网络升级。ALLOW 是"结构性安全"：read/glob/grep/todo_write/tool_search。

**Q：沙箱能防住 `curl | bash` 吗？**
A：网络默认 deny，`curl` 拿不到内容；即使拿到，`bash` 的写边界还在。但如果是 `proxy` 模式放行了下载，后续执行仍受写边界限制。没有绝对，只有分层。

**Q：如果 bwrap 不可用，enforce 下 bash 被拒绝，Agent 不就废了？**
A：是"部分能力不可用"，不是"整个 Agent 不可用"：read/glob/grep/edit 仍然可用，只是不能跑命令/测试。用户可以显式降级到 `warn`，并在 UI 上看到"沙箱不可用"的提示。这是诚实的失败，不是静默裸跑。

**Q：配置文件过滤为什么放在 normalize 之后？**
A：因为 YAML 的 key 大小写变体（`Hooks`、`MCP`、`Mcp`）在 normalize 后才会变成 `hooks`/`mcp`；先过滤原始文档会留下一个单词级绕过。这个顺序有测试锁住。

---

## 10. 一页纸总结

> 四层：权限门（三态 + 分层规则）→ 审批（y/N/a/s，失败关闭）→ 路径沙箱（realpath + extra roots）→ bwrap（写/读/AF_UNIX/网络）。
> 红线用 tree-sitter 解析 bash 语法，不用正则；凭据检测贯穿工具输出和 trace；stale read 用版本校验而不是加锁。
> 项目配置是 untrusted input：执行类字段只信用户层，先 normalize 再过滤，防大小写绕过。
> 已知边界主动说：denylist 不是 allowlist；后台作业不保证写串行；enforce 不可用就拒绝。
