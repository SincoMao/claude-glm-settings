# GLM-5.4 × Claude Code（Windows）配置与作业手册

> - **适用场景**：BMC 级超大复杂全栈工程（Yocto / BitBake、U-Boot、Linux Kernel & Device Tree、OpenBMC `phosphor-*` D-Bus 服务、`bmcweb` Redfish、`webui-vue` 及硬件图纸/芯片手册/录屏证据链）
> - **运行基线**：Windows 11 · PowerShell 7 · Windows Terminal · GLM Coding Plan MAX · Claude Code CLI `≥ v2.1.334`
> - **核心原则**：不计配额与单轮耗时，全链路统一锁定 **`GLM-5.4`（`1M`）+ `reasoning_effort=max`**，全部配置取舍锚定 Anthropic 与智谱（Z.AI / BigModel / ZCode）官方文档

## 目录

- [1. 核心架构决策](#1-核心架构决策)
- [2. 快速部署与远程 MCP](#2-快速部署与远程-mcp)
- [3. settings.json 全量配置对照表](#3-settingsjson-全量配置对照表)
- [4. 有意不设置与已清退的参数](#4-有意不设置与已清退的参数)
- [5. BMC 全栈工程作业规程](#5-bmc-全栈工程作业规程)
- [6. 运维、验收与故障排查](#6-运维验收与故障排查)
- [7. 版本门槛与官方参考链接](#7-版本门槛与官方参考链接)

---

## 1. 核心架构决策

### 1.1 GLM-5.4 运行特性与网关映射

- **能力规格**：`1M` 物理上下文、`128K`（`131,072`）最大输出、原生支持多模态输入（Anthropic 兼容端点已原生支持图片直传）。
- **思考机制**：思考模式强制开启且不可关闭；**自 `GLM-5.4` 起全端点默认开启保留式思考（`thinking.clear_thinking=false`）**，跨工具轮次保留历史推理链以维持连贯性并提升缓存命中；复杂任务可能触发超长自省循环，需配合长请求与流式超时。

**网关 `effort` 映射规则**（不因档位切换模型）：

| 客户端传入 `effort` | 网关实际 `reasoning_effort` | 说明 |
| --- | --- | --- |
| `xhigh` / `max` / `ultra` / 缺省 | **`max`** | 本配置锁定档位 |
| `medium` / `high` | `high` | — |
| `low` / `minimal` / `none` / 关闭思考 | `low` | `GLM-5.4` 不可关闭思考，仅降档不切模 |

### 1.2 为何是 `1M` 物理窗口 + `512K` 自动压缩水位？

Claude Code 自动压缩的触发阈值遵循以下计算规则（输出预留按 `21,000` 封顶扣减）：

```text
触发水位 = Window - min(max_output_tokens, 21,000) - 13,000 ≈ Window - 34K
```

物理上限（`CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000`）与压缩水位（`CLAUDE_CODE_AUTO_COMPACT_WINDOW=512000`）相互独立——单轮并发读取仍享有完整 `1M` 物理窗口，区别仅在于何时对历史对话进行归档压缩：

| 自动压缩水位 | 触发点（约） | 扣减 `131K` 输出后距 `1M` 余量 | 工程结论 |
| --- | --- | --- | --- |
| `1000000`（`1M`） | `~966K` | **负值（超限 `~97K`）** | 超过 `869K` 即超出服务端物理上限被拒；叠加无 `count_tokens` 时的字符低估与 3 次熔断，导致自动与手动 `/compact` 双双死锁 |
| **`512000`（推荐）** | **`~478K`** | **`~391K`** | **默认设定**：对齐智谱 GLM-5.4 官方编码质量建议（`512K`）、ZCode 推荐（`500K`）及 Claude Code `v2.1.334` 默认下调趋势（`400K`），兼顾长程准确率与充裕余量 |
| `800000`（上限） | `~766K` | `~103K`（约 10%） | 仅用于极长单阶段跨仓追踪；**严禁设置高于 `800000` 的值** |

### 1.3 为何移除 Vision MCP，但保留 `@vision` 与 3 个远程 HTTP MCP？

| 组件 | 决策 | 原因 |
| --- | --- | --- |
| **本地 Vision MCP（`zai-mcp-server`）** | **移除** | 智谱官方明确 Claude Code 服务端已内置图片理解无需安装；`GLM-5.4` 已原生支持图像直传，移除后消除本地 Node.js `≥22` stdio 进程与 8MB 视频限制 |
| **`@vision` 子代理（[`agents/vision.md`](./agents/vision.md)）** | **保留并升级** | 运行于 `GLM-5.4`（`model: inherit`、`effort: max`）。少量截图由主线直接粘贴/`Read`；超过 10 页 PDF 手册、录屏抽帧与高清原理图多块裁剪委派 `@vision`，将大量图像 Token 隔离在独立 `1M` 窗口内，仅回传逐字文本 |
| **`web-search-prime`（远程 HTTP）** | **保留** | 内置 `WebSearch` 绑定 Anthropic 服务端搜索，第三方网关下不可用，实时查询 CVE/内核补丁必须走此 MCP |
| **`web-reader`（远程 HTTP）** | **保留** | 内置 `WebFetch` 截断 `100K` 且为单轮有损摘要问答；`web-reader` 返回无损网页全文 Markdown，用于协议规范与邮件列表取证 |
| **`zread`（远程 HTTP）** | **保留** | 免本地克隆直接浏览与检索 `openbmc/*`、`torvalds/linux`、`u-boot` 等上游 GitHub 仓库源码与 Issue |

> [!NOTE]
> 上述 3 个远程 HTTP MCP 零本地进程、合计仅暴露 5 个工具定义（约 400 tokens）。在新版 Credits 体系下已取消每月 4,000 次上限，按 `1.2` Credits/次从共享额度池扣减。

### 1.4 对齐智谱官方评测与接入基线

智谱官方在 Claude Code 榜单评测及 GLM-5.4 手动接入文档中明确依赖以下两项客户端开关，本配置已直接内置：

| 开关 | 值 | 作用 |
| --- | --- | --- |
| `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` | `"0"` | 防止 Claude Code 将未识别自定义 ID（`glm-5.4`）归为新一代 Claude 模型而下发缩写版系统提示词与简写工具说明 |
| `ENABLE_TOOL_SEARCH` | `"false"` | 对冲 Claude Code `v2.1.304` 在自定义 `ANTHROPIC_BASE_URL` 网关下默认开启延迟工具搜索的变更，避免 `defer_loading` 触发网关 `1210` 参数报错并省去 `ToolSearch` 中转轮次 |

---

## 2. 快速部署与远程 MCP

### 2.1 部署配置文件

- 将 [`settings.json`](./settings.json) 复制至 `%USERPROFILE%\.claude\settings.json`，替换 `ANTHROPIC_AUTH_TOKEN` 为你的 **Coding Plan 专属 API Key**。
- 将 [`agents/vision.md`](./agents/vision.md) 复制至 `%USERPROFILE%\.claude\agents\vision.md`（支持热加载）。

> [!IMPORTANT]
> 平台严格区分按量 **Standard API Key** 与 **Coding Plan 套餐 Key**；误填 Standard Key 会直接扣除现金余额或报 `1113`。若使用国内智谱开放平台，将端点与 MCP 域名中的 `api.z.ai` 统一替换为 `open.bigmodel.cn`。

### 2.2 注册 3 个远程 HTTP MCP

在 PowerShell 中执行以下命令（自动写入 `%USERPROFILE%\.claude.json`，切勿手动混写进 `settings.json`）：

```powershell
claude mcp add -s user -t http web-search-prime https://api.z.ai/api/mcp/web_search_prime/mcp --header "Authorization: Bearer YOUR_CODING_PLAN_API_KEY"
claude mcp add -s user -t http web-reader https://api.z.ai/api/mcp/web_reader/mcp --header "Authorization: Bearer YOUR_CODING_PLAN_API_KEY"
claude mcp add -s user -t http zread https://api.z.ai/api/mcp/zread/mcp --header "Authorization: Bearer YOUR_CODING_PLAN_API_KEY"

# 若旧环境曾安装本地 Vision MCP，执行清理：
claude mcp remove -s user zai-mcp-server
```

### 2.3 安装多模态本地辅助工具链（一次性）

```powershell
winget install oschwartz10612.Poppler   # 提供 pdftoppm：Read 读取 >10 页 PDF 的官方前置依赖
winget install Gyan.FFmpeg              # 供 @vision 将 KVM/SOL 复现录屏抽帧为 PNG
pip install Pillow                      # 供 @vision 对高密硬件原理图/波形图做局部无损裁剪
```

---

## 3. `settings.json` 全量配置对照表

本配置已通过 [官方 JSON Schema](https://json.schemastore.org/claude-code-settings.json) 严格零误差校验。

### 3.1 接入认证与全链路模型锁定

| 配置键 | 值 | 说明 |
| --- | --- | --- |
| `ANTHROPIC_BASE_URL` | `"https://api.z.ai/api/anthropic"` | Z.AI Coding Plan 官方 Anthropic 兼容网关端点 |
| `ANTHROPIC_AUTH_TOKEN` | `"REPLACE_WITH_YOUR_ZAI_API_KEY"` | Coding Plan 专属套餐密钥（Bearer 鉴权） |
| `model`（顶层） | `"opus"` | 主会话默认指向 Opus 槽位，经下方映射解析为 `glm-5.4[1m]` |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | `"glm-5.4[1m]"` | 主力推理与规划槽位（发送请求前自动剥离 `[1m]` 后缀） |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | `"glm-5.4[1m]"` | 常规子代理与工作流默认槽位 |
| `ANTHROPIC_DEFAULT_FABLE_MODEL` | `"glm-5.4[1m]"` | Fable 家族别名槽位统一兜底 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `"glm-5.4[1m]"` | 后台辅助任务与轻量内置代理槽位，与智谱 GLM-5.4 官方示例一致 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | `"glm-5.4[1m]"` | 全局默认子代理模型 |
| `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` | `"1"` | **`v2.1.257+` 硬覆盖**：无条件覆写内置子代理（如 `Explore`）、自定义子代理及单次调用传入的 `model` 参数 |
| `ANTHROPIC_DEFAULT_*_MODEL_NAME` / `_DESCRIPTION` | `"GLM-5.4 (1M)"` | 在 `ANTHROPIC_BASE_URL` 网关下定制 `/model` 与 `/status` 展示名称 |

### 3.2 思考深度、提示词与工具加载

| 配置键 | 值 | 说明 |
| --- | --- | --- |
| `CLAUDE_CODE_EFFORT_LEVEL` | `"max"` | 最高优先级全局思考档位，直传 `output_config.effort: "max"`；`v2.1.284+` 起与 `ultracode` 解耦，无需再以 `xhigh` 替代 |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | `"max"` | **`v2.1.316+`**：为所有子代理与动态工作流节点默认锁定 `max` 推理 |
| `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT` | `"1"` | 在第三方网关与自定义模型 ID 下强制启用 `output_config.effort` 发送 |
| `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK` | `"1"` | **`v2.1.312+`**：禁止安全分类器在固件安全启动、内核驱动与漏洞审计中触发静默切模 |
| `effortLevel`（顶层） | `"xhigh"` | JSON Schema 枚举上限为 `xhigh`（不接受 `max`），仅作 Schema 兼容兜底，运行期由 `CLAUDE_CODE_EFFORT_LEVEL` 接管 |
| `alwaysThinkingEnabled` | `true` | 全局开启深度思考 |
| `showThinkingSummaries` | `true` | 请求完整思考摘要，便于终端按 `Ctrl+O` 审阅推理链 |
| `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` | `"0"` | 强制下发完整系统提示词与未删减的工具 Schema（见 1.4） |
| `ENABLE_TOOL_SEARCH` | `"false"` | 关闭 `v2.1.304+` 网关默认延迟搜索，确保首轮静态加载全部工具并规避 `1210` 报错 |
| `CLAUDE_CODE_ENABLE_TODO_TOOLS` | `"1"` | 确保 `TaskCreate` / `TaskUpdate` / `TaskList` / `TaskGet` 任务跟踪工具对自定义模型可用 |

### 3.3 上下文窗口与压缩控制

| 配置键 | 值 | 说明 |
| --- | --- | --- |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | `"1000000"` | 将物理上下文上限锚定为 `1M` tokens |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | `"512000"` | 按智谱 GLM-5.4 官方编码质量建议在 `~478K` 触发自动压缩，规避满窗超限死锁（见 1.2） |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | `"131072"` | 对齐 `GLM-5.4` `128K` 单次输出上限，保障长推理与大补丁不截断 |
| `idleCompaction`（顶层） | `false` | **`v2.1.290+`**：禁止会话在静置 1 小时（如等待烧板、长编译）后于后台自动替换为有损摘要 |

### 3.4 输出上限与超长构建超时

| 配置键 | 值 | 说明 |
| --- | --- | --- |
| `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS` | `"65536"` | `Read` 单次读文件上限从 `25K` 提至 `64K` tokens，完整读取大型驱动/`.dts`/协议路由 |
| `bashOutputMaxChars`（顶层） | `128000` | **`v2.1.261+`**：将**成功命令内联输出**（原固定 30K）与失败回读窗口同步提至官方上限 `128,000` 字符（自动取代 `BASH_MAX_OUTPUT_LENGTH`） |
| `MAX_MCP_OUTPUT_TOKENS` | `"50000"` | `web-reader` 与 `zread` 单次返回上限从 `25K` 提至 `50K` tokens |
| `BASH_DEFAULT_TIMEOUT_MS` | `"900000"` | 命令默认超时 15 分钟（高于 `600000` 同时放宽 `-p` 模式后台命令 10 分钟默认上限） |
| `BASH_MAX_TIMEOUT_MS` | `"21600000"` | 命令最大超时 **6 小时**：突破 `v2.1.285+` 对 `-p` 后台命令的 2 小时默认终止上限，完整覆盖全量 `bitbake` 冷构建 |

### 3.5 传输可靠性与流式保活

| 配置键 | 值 | 说明 |
| --- | --- | --- |
| `API_TIMEOUT_MS` | `"3000000"` | 单次 API 请求总超时 50 分钟，承接长上下文 Prefill、超长思考与 `128K` 输出 |
| `API_FORCE_IDLE_TIMEOUT` | `"0"` | 关闭客户端强制空闲断流 |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | `"1800000"` | SSE 流式分片最大间隔 30 分钟，防止深度思考静默期误判超时 |
| `CLAUDE_ENABLE_BYTE_WATCHDOG` | `"1"` | 底层字节流活性检测，准确区分网络中断与长思考 |
| `CLAUDE_CODE_RETRY_WATCHDOG` | `"1"` | 流式中断自动恢复看门狗（计费类 `429` 立即显式报错不空转） |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` | `"1"` | 禁止流式失败后回退非流式重发，防止网关超时或重复执行工具副作用 |
| `MCP_TIMEOUT` | `"120000"` | 远程 HTTP MCP 连接握手超时 2 分钟 |
| `MCP_TOOL_TIMEOUT` | `"1800000"` | 单次 MCP 工具执行总上限 30 分钟 |
| `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` | `"600000"` | MCP 工具流式空闲超时 10 分钟 |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | `"0"` | 禁止慢速 MCP 调用 2 分钟后被自动切入后台导致当轮拿到空结果 |

### 3.6 并行编排与大仓检索

| 配置键 | 值 | 说明 |
| --- | --- | --- |
| `workflowSizeGuideline` | `"unrestricted"` | 解除默认 `medium`（引导 `<10–15` 代理）软限制，支持跨模块大规模并行审计（底层并发 20 / 深度 3 自动排队） |
| `CLAUDE_CODE_FORK_SUBAGENT` | `"1"` | 在交互与 `-p` 模式下统一固定启用 Fork 子代理，分支子任务直接复用父会话前缀缓存 |
| `CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS` | `"3600000"` | 后台子代理失速判定放宽至 1 小时，适配耗时编译与静态分析 |
| `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` | `"0"` | 解除 `claude -p` 无人值守模式默认 10 分钟后台等待上限，等待全部任务完成 |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | `"1"` | 启用多会话 Agent Teams，支持跨层角色并行互审 |
| `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` | `"1"` | 通过 `--add-dir` 挂载多个平级代码仓时自动加载各仓 `CLAUDE.md` |
| `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS` | `"60"` | `Glob` 超时从 20s 提至 60s，适配 Windows NTFS 下的大型 Yocto 源码树 |

### 3.7 提示词纯净与离线网络适配

| 配置键 | 值 | 说明 |
| --- | --- | --- |
| `CLAUDE_CODE_ATTRIBUTION_HEADER` | `"0"` | 移除计费归因请求头，保持请求前缀纯净 |
| `attribution` | `{"commit": "", "pr": ""}` | 提交与 PR 描述不自动附加 Co-Authored-By 署名 |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | `"1"` | 关闭遥测、错误上报、自动更新与特性开关轮询等连向 Anthropic 域名的旁路流量（`v2.1.310+` 已修复曾误屏蔽 `Monitor` 的缺陷） |
| `DISABLE_ERROR_REPORTING` / `DISABLE_TELEMETRY` | `"1"` | 显式关闭 Sentry 上报与 OpenTelemetry 遥测 |
| `skipWebFetchPreflight` | `true` | 跳过连向 `api.anthropic.com` 的安全预检，保障受限网络下 `WebFetch` 可用 |

### 3.8 Windows 工具链、权限矩阵与终端体验

| 配置键 | 值 | 说明 |
| --- | --- | --- |
| `defaultShell` / `CLAUDE_CODE_USE_POWERSHELL_TOOL` | `"powershell"` / `"1"` | 默认命令执行引擎锁定为 PowerShell 7 并启用原生 `PowerShell` 工具 |
| `permissions.defaultMode` / `skipDangerousModePermissionPrompt` | `"bypassPermissions"` / `true` | 全自动免审执行并跳过启动确认弹窗 |
| `permissions.allow`（19 项） | 16 内置工具 + 3 远程 MCP | 兼作 `Workflow` 子代理免批通行证与切换权限模式时的放行兜底 |
| `permissions.deny` | `[]` | 保持为空，避免裸名 `deny` 动态增删工具 Schema 破坏缓存一致性 |
| `tui` / `CLAUDE_CODE_ALT_SCREEN_FULL_REPAINT` | `"fullscreen"` / `"1"` | 全屏恒定内存渲染（压缩后按 `Ctrl+Home` 可回溯原文），开启全量重绘修复 Windows Terminal（ConPTY）残影 |
| `preferredNotifChannel` | `"terminal_bell"` | 长构建或深度思考完成后触发终端铃声 / 任务栏闪烁提醒 |
| `autoUpdatesChannel` / `minimumVersion` | `"latest"` / `"2.1.334"` | 跟踪正式发布通道，启动期强制校验 CLI 版本基线 |
| `cleanupPeriodDays` / `language` | `365` / `"chinese-simplified"` | 会话记录保留 1 年；交互总结统一输出简体中文 |

> [!NOTE]
> `ExitWorktree` 目前尚未纳入 SchemaStore 官方正则枚举，在 `bypassPermissions` 模式下已默认放行，故不在 `permissions.allow` 中冗余声明以保持严格 Schema 兼容。

---

## 4. 有意不设置与已清退的参数

| 参数 / 特性 | 处置 | 原因 |
| --- | --- | --- |
| `ANTHROPIC_DEFAULT_*_MODEL_SUPPORTED_CAPABILITIES` | **已清退** | 官方网关协议文档明示仅对 Bedrock / Vertex / Foundry / Mantle 生效，在 `ANTHROPIC_BASE_URL` 下无效；网关下由 `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT=1` 控制 |
| `TASK_MAX_OUTPUT_LENGTH` | **已清退** | `v2.1.277` 移除 `TaskOutput` 工具后成为失效变量 |
| `BASH_MAX_OUTPUT_LENGTH` | **已清退** | 顶层 `bashOutputMaxChars=128000` 生效后客户端自动忽略此变量，且同时放宽成功命令内联输出 |
| `CLAUDE_CODE_EXTRA_BODY`（采样 / `thinking` 覆盖） | **禁止设置** | 保持服务端针对 `GLM-5.4` 标定的默认值（`temperature=1.0`、`top_p=0.95`、`clear_thinking=false`） |
| `advisorModel` / `/advisor` | **不启用** | Anthropic 服务端原生工具，依赖多档 Claude 模型配对与特性开关，不适用于第三方单模型网关 |
| `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` | **不启用** | 官方文档明确不支持通过网关/代理及 `ANTHROPIC_AUTH_TOKEN` 使用 |
| `ultracode: true`（顶层常驻） | **不常驻** | 避免日常微小修改被膨胀为多阶段工作流；需全仓审计时通过 `ultracode` 关键词、`/effort ultracode` 或 `--effort ultracode` 按需触发 |
| `CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE` | **不启用** | 保留 `v2.1.334+` 网关 `400/422` 历史思考块自愈重试机制 |
| `MAX_THINKING_TOKENS` / `fallbackModel` / `sandbox.enabled` | **不设置** | `GLM-5.4` 由 `reasoning_effort` 统管；架构禁止跨模型回退；原生 OS 沙箱不支持 Windows |

---

## 5. BMC 全栈工程作业规程

### 5.1 多仓启动与根 `CLAUDE.md` 模板

平级拆分的内核、组件与硬件规范仓通过 `--add-dir` 一并挂载：

```powershell
claude --add-dir ..\linux-bmc --add-dir ..\bmcweb --add-dir ..\hw-specs
```

将以下模板按实际项目裁剪后置于主仓根目录 `CLAUDE.md`：

```markdown
# 工程分层
1. 构建与板级：Yocto / BitBake (`meta-*`, `.bb`/`.bbappend`, Machine conf)
2. 引导与内核：U-Boot、Linux Kernel 驱动 (`hwmon`/`i2c`/`peci`/`mtd`)、Device Tree (`.dts`/`.dtsi`)
3. 服务层：OpenBMC `phosphor-*` / `sdbusplus` C++ 守护进程、D-Bus 接口 (`xyz.openbmc_project.*`)、`systemd`
4. 接口与前端：`bmcweb` (Redfish DSP0266 / IPMI / KVM / SOL)、`webui-vue`

# 硬性工程红线
1. **跨层契约贯通**：变更传感器、GPIO、I2C、FRU 或电源控制前，必须逐层核实 `.dts` → 内核驱动/sysfs → `entity-manager`/`dbus-sensors` → D-Bus 属性 → `bmcweb` Redfish Schema，禁止臆造字段名。
2. **先读原文再编码**：寄存器位域、D-Bus 签名与 Redfish 权限须先经 `Read`/`Grep`/`LSP`/`zread`/`@vision` 核实源码或规范原文。
3. **并发与资源安全**：C++ 服务遵循 `sdbusplus::async` / Boost.Asio 事件循环，禁止阻塞慢速外设；内核驱动严格配对锁、`devm_*` 与错误回滚路径。
4. **验证闭环**：单组件优先运行 meson/ninja 单测与 `bitbake <recipe> -c compile`；设备树或集成变更必须通过镜像构建与 QEMU/目标板验证。

# 多模态与外部检索规则
- 1–3 张截图：主会话直接 `Read`；>10 页 PDF 手册、录屏视频、高清原理图裁剪：委派 `@vision` 并将核验结果写入 `docs/evidence/`。
- 检索优先级：本地代码（`Grep`/`LSP`/`Read`）→ 上游开源仓（`zread`）→ 在线规范全文（`web-reader`）→ 实时公告/CVE（`web-search-prime`）。

# 上下文压缩保留项（Compact 必留）
- 目标单板型号、SoC 型号、内核与 OpenBMC 基线分支/Commit SHA
- 已核实的引脚/I2C 总线/从机地址/寄存器偏移及手册页码
- 已确认根因、已改文件路径清单及待执行编译/板级测试项
```

### 5.2 多模态双层分流

| 证据类型 | 执行通道 | 要点 |
| --- | --- | --- |
| 1–3 张普通截图（SOL 报错、CI 快照、`webui-vue` 单页） | **主会话直接粘贴 / `Read`** | 结合主线代码上下文直接推理，无转述损耗 |
| `>10` 页芯片 Datasheet / Redfish DSP0266 / IPMI PDF | **委派 `@vision`** | 经 `pdftoppm` 分页（每次 `≤20` 页），先读目录再精读目标章节 |
| KVM / SOL / WebUI 复现录屏（`.mp4` / `.mkv`） | **委派 `@vision`** | 先 `fps=1` 通览定位时间窗，再对异常片段加密抽帧并附时间戳转录 |
| A1/A2 高密原理图、示波器/逻辑分析仪波形 | **委派 `@vision`** | 先用 Pillow 裁剪局部高清图块再 `Read`，避免整图缩放丢失引脚丝印 |

### 5.3 上下文纪律与无人值守流水线

**日常上下文习惯**：

- **证据落盘**：阶段关键结论与寄存器核对表写入 `docs/worklog.md`，确保压缩后可零损耗复原。
- **主动带指令压缩**：跨阶段切换（如排查转编码）时执行 `/compact <需保留的根因与文件清单>`。
- **支线提问用 `/btw`**：临时查命令或语法使用 `/btw <问题>`，不写入主会话历史。
- **新课题必 `/clear`**：任务闭环提交后立即清屏，避免携带历史上下文干扰新任务。

**夜间无人值守命令示例**（自动命中非高峰 Credits 5 折时段）：

```powershell
# 1. 全量 Yocto 构建 + QEMU 冒烟巡检（6 小时超时 + 流式监控）
claude -p "执行 bitbake obmc-phosphor-image 全量构建并监控错误；构建成功后拉起 runqemu 做 SSH、D-Bus 核心服务与 Redfish 基础端点冒烟验证，输出报告至 logs/nightly-bmc-report.md"

# 2. 跨仓协议合规与安全漏洞深度审计（-p 模式须用 --effort ultracode 触发工作流，同时保持 effort=max）
claude --effort ultracode -p "扫描 meta-project 与 bmcweb：审计自定义 D-Bus 接口异常处理、Redfish 鉴权与输入边界风险，按文件路径与行号输出修复建议至 docs/security-audit.md"

# 3. 后台独立长程会话（随时可查看或切入接管）
claude --bg --name bmc-espi-bisect "定位近 30 个提交引入的 eSPI 偶发超时回归并编写最小修复"
claude agents
claude attach bmc-espi-bisect
```

---

## 6. 运维、验收与故障排查

### 6.1 Credits 配额与多账号轮换

| 指标 | MAX 档基线 |
| --- | --- |
| **窗口与周配额** | 每 5 小时 `28,000` Credits · 每周 `140,000` Credits |
| **`GLM-5.4` 消耗倍率** | 未命中缓存输入 `4.6` · 命中缓存输入 `1.1` · 输出 `16`（`95%–98%` 缓存命中下约 `10 亿–22 亿` tokens/周） |
| **错峰优惠** | 北京时间工作日 `14:00–18:00` 以外及周末全天 **5 折计费** |

配额触顶时不降级模型或思考档位，通过 `CLAUDE_CONFIG_DIR` 切换至备用账号独立配置目录（含各自 `settings.json` 与 `.claude.json`）在阶段落盘边界续跑：

```powershell
$env:CLAUDE_CONFIG_DIR = "$env:USERPROFILE\.claude-acc2"; claude
```

### 6.2 CLI 升级与防漂移铁律

1. **仅在课题间隙升级**：CLI 升级会变更系统提示词，导致缓存冷启动与行为变化，严禁在长任务中途执行。
2. **按渠道升级并自检**：开启直连网络后执行 `claude update`（或 `winget upgrade Anthropic.ClaudeCode` / `npm install -g @anthropic-ai/claude-code@latest`），随后运行 `claude --version` 与 `claude doctor`。
3. **升级后开新会话**：避免对跨版本超长历史直接 `--resume`；任务中途不修改 `CLAUDE.md`（修改后 `/clear` 生效）且不随意增删 MCP。

### 6.3 部署后验收清单

| # | 验证命令 / 动作 | 期望结果 |
| --- | --- | --- |
| 1 | `claude --version` | `≥ 2.1.334` |
| 2 | `claude mcp list` | 仅 `web-search-prime`、`web-reader`、`zread` 三个且全部 `connected` |
| 3 | 启动 `claude` | 无鉴权告警，显示 `bypass permissions on` 且输入框固定底部（`fullscreen`） |
| 4 | `/status` 与 `/model` | 加载 User settings；所有槽位统一显示 `glm-5.4[1m]` / `GLM-5.4 (1M)` |
| 5 | `/effort status` | 显示 `max`（由 `CLAUDE_CODE_EFFORT_LEVEL` 锁定） |
| 6 | `/autocompact` 与 `/context` | 压缩水位显示 `512000`（环境变量接管），总物理窗口为 `1M` |
| 7 | 直接粘贴或 `Read` 一张 `.png` 报错截图 | 主会话原生解析成功，无 `400` 报错 |
| 8 | 委派 `@vision` 读取一份 `>10` 页 PDF 的第 1–3 页 | 派生 `vision` 子代理（`glm-5.4[1m]`），正常调用 `pdftoppm` 并返回准确转录 |
| 9 | 用 `zread` 查看 `openbmc/bmcweb` 目录并用 `web-search-prime` 检索公告 | 免弹窗直接调用 MCP 工具，无额外 `ToolSearch` 轮次 |
| 10 | 输入 `ultracode: 扫描当前目录构建脚本并汇总问题` | 成功触发 `Workflow` 编排，`/workflows` 可见多阶段并行进度 |

### 6.4 故障排查速查表

| 症状 / 报错 | 原因 | 处置 |
| --- | --- | --- |
| `1113 Insufficient Balance` 或误扣现金余额 | 填入了按量 Standard Key 而非 Coding Plan 套餐 Key，或端点填错 | 前往控制台 **Coding Plan 专属密钥页**重新生成，核对端点 `/api/anthropic` |
| 报 `400` / 错误码 `1210` | 环境变量或项目配置残留开启 `ENABLE_TOOL_SEARCH=true` 或不兼容 beta 头 | 确认 `ENABLE_TOOL_SEARCH="false"`；仍复现时临时加 `"CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"` |
| `@vision` 读长 PDF 报 `pdftoppm is not installed` | 缺失 Poppler 或未加入 `PATH` | `winget install oschwartz10612.Poppler` 后重启终端 |
| 原理图丝印/引脚辨认模糊 | 整张大图直传被客户端缩放 | 指令中指明目标器件区域，由 `@vision` 先用 Pillow 裁剪放大再 `Read` |
| `-p` 夜间 `bitbake` 在 2 小时整被终止 | `BASH_MAX_TIMEOUT_MS` 被项目级配置或 Shell 变量覆盖 | 检查 `/status`，确保 `BASH_MAX_TIMEOUT_MS="21600000"` 生效 |
| `-p` 提示词含 `ultracode` 但未触发工作流 | 关键词仅对交互式人工输入生效 | 改用 `claude --effort ultracode -p "..."` |
| 3 个 HTTP MCP 同时 `401` 或失败 | `.claude.json` 中 Key 失效或当前账号 5 小时 Credits 触顶 | 核对 `.claude.json` Bearer Key 或按 6.1 切换备用 `CLAUDE_CONFIG_DIR` |
| Windows Terminal 全屏滚动残影 | ConPTY 渲染边缘缺陷 | 确认 `CLAUDE_CODE_ALT_SCREEN_FULL_REPAINT=1`；极端情况追加 `"CLAUDE_CODE_DISABLE_VIRTUAL_SCROLL": "1"` |

---

## 7. 版本门槛与官方参考链接

### 7.1 `minimumVersion: "2.1.334"` 依赖的版本基线

| 版本 | 引入的关键机制 |
| --- | --- |
| `v2.1.257` | `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`（强制锁定全部子代理模型） |
| `v2.1.261` | `bashOutputMaxChars=128000`（成功命令内联输出上限 `30K` → `128K`） |
| `v2.1.271` / `v2.1.277` | 子代理 `omitClaudeMd: true`；移除 `TaskOutput` 与 `TASK_MAX_OUTPUT_LENGTH` |
| `v2.1.284` / `v2.1.285` | `ultracode` 与 `xhigh` 解耦（支持 `max` 共存）；`-p` 后台命令 2 小时默认上限规则 |
| `v2.1.290` | `idleCompaction: false`（禁用静置 1 小时自动压缩） |
| `v2.1.304` / `v2.1.310` | 自定义网关默认开启 Tool Search（需显式置 `"false"`）；修复离线模式误屏蔽 `Monitor` |
| `v2.1.312` / `v2.1.316` | `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1`；`CLAUDE_CODE_SUBAGENT_EFFORT=max` |
| `v2.1.323`–`v2.1.334` | 自定义模型默认识别 `1M` 窗口、网关思考自愈重试与 Windows 稳定性修复 |

### 7.2 官方参考链接

| 类别 | 权威文档 |
| --- | --- |
| **GLM-5.4 模型与思考** | [Z.AI GLM-5.4](https://docs.z.ai/guides/llm/glm-5.4) · [智谱 GLM-5.4](https://docs.bigmodel.cn/cn/guide/models/glm-5.4) · [GLM-5.4 Blog](https://z.ai/blog/glm-5.4) · [Thinking Mode（保留式思考）](https://docs.z.ai/guides/capabilities/thinking-mode) |
| **Coding Plan 接入与配额** | [Z.AI 切换模型](https://docs.z.ai/devpack/latest-model) · [智谱切换模型（`512K` 建议）](https://docs.bigmodel.cn/cn/coding-plan/latest-model) · [智谱 Claude Code 接入](https://docs.bigmodel.cn/cn/coding-plan/tool/claude) · [Credits 配额总览](https://docs.z.ai/devpack/overview) · [API Key 分离公告](https://docs.z.ai/devpack/notice/api-key-management) |
| **ZCode 与专属 MCP** | [ZCode Configuration](https://zcode.z.ai/en/docs/configuration) · [ZCode QA（Q15 / Q20）](https://zcode.z.ai/en/docs/qa) · [Vision MCP（免安装说明）](https://docs.bigmodel.cn/cn/coding-plan/mcp/vision-mcp-server) · [Web Search](https://docs.z.ai/devpack/mcp/search-mcp-server) · [Web Reader](https://docs.z.ai/devpack/mcp/reader-mcp-server) · [Zread](https://docs.z.ai/devpack/mcp/zread-mcp-server) |
| **Claude Code 核心文档** | [Settings Reference](https://code.claude.com/docs/en/settings-reference) · [Env Vars](https://code.claude.com/docs/en/env-vars) · [Model Config](https://code.claude.com/docs/en/model-config) · [JSON Schema](https://json.schemastore.org/claude-code-settings.json) · [CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) |
| **网关、子代理与工具机制** | [LLM Gateway Protocol](https://code.claude.com/docs/en/llm-gateway-protocol) · [Sub-agents](https://code.claude.com/docs/en/sub-agents) · [Workflows](https://code.claude.com/docs/en/workflows) · [Tools Reference](https://code.claude.com/docs/en/tools-reference) · [Permissions](https://code.claude.com/docs/en/permissions) · [Context Window](https://code.claude.com/docs/en/context-window) |
| **终端与工程实践** | [Fullscreen](https://code.claude.com/docs/en/fullscreen) · [Agent Teams](https://code.claude.com/docs/en/agent-teams) · [Agent View](https://code.claude.com/docs/en/agent-view) · [Context Engineering Blog](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) |
