# claude-glm-settings

GLM Coding Plan MAX × Claude Code（Windows CLI）生产配置，面向 **BMC 级超大复杂全栈工程**（Yocto / BitBake、U-Boot、Linux Kernel & Device Tree、OpenBMC `phosphor-*` D-Bus 服务、`bmcweb` Redfish、`webui-vue` 及硬件原理图/芯片手册/录屏证据链）。

> **设计准则**：以**正确性、完备性、可靠性**为唯一目标（不计配额成本与单轮耗时）。主会话、后台辅助任务、全部子代理及动态工作流统一锁定 **`GLM-5.4`（`1M` 上下文）+ `reasoning_effort=max`**，不引入次级模型或降级回退。

## 文件清单

| 文件 | 部署路径 | 用途 |
| --- | --- | --- |
| [`settings.json`](./settings.json) | `%USERPROFILE%\.claude\settings.json` | 全局配置（仅需替换 `ANTHROPIC_AUTH_TOKEN` 为 **Coding Plan 专属 API Key**，已通过官方 JSON Schema 校验） |
| [`agents/vision.md`](./agents/vision.md) | `%USERPROFILE%\.claude\agents\vision.md` | 高体量多模态隔离子代理（独立 `1M` 上下文），处理多页 PDF 手册、录屏抽帧与高清原理图裁剪 |
| [`GUIDE.md`](./GUIDE.md) | — | 架构决策、全量参数对照表、远程 MCP 部署、BMC 根 `CLAUDE.md` 模板、无人值守流水线与故障排查 |

## 核心设定

| 维度 | 关键配置 | 说明 |
| --- | --- | --- |
| **单一旗舰锁定** | 四路模型槽位 = `glm-5.4[1m]`<br>`CLAUDE_CODE_SUBAGENT_MODEL=glm-5.4[1m]`<br>`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`<br>`CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` | 主会话、后台任务与全部内置/自定义子代理统一运行 `GLM-5.4`，禁止静默降级或安全分类器切模 |
| **最大思考与工作流** | `CLAUDE_CODE_EFFORT_LEVEL=max`<br>`CLAUDE_CODE_SUBAGENT_EFFORT=max`<br>`workflowSizeGuideline=unrestricted` | 全局锁定 `reasoning_effort=max`；依托 `v2.1.284+` 解耦保留 `ultracode` 编排并解除默认代理数量软限制 |
| **网关基线对齐** | `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0`<br>`ENABLE_TOOL_SEARCH=false` | 恢复完整系统提示词与工具参数规范；关闭 `v2.1.304+` 网关默认延迟搜索，消除兼容报错与额外中转轮次 |
| **上下文与压缩水位** | `CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000`<br>`CLAUDE_CODE_AUTO_COMPACT_WINDOW=512000`<br>`idleCompaction=false` | 保留 `1M` 物理上限，按智谱官方质量建议在 `~478K` 触发自动压缩（杜绝满窗超限死锁）；禁用静置 1 小时自动压缩 |
| **多模态与 MCP 精简** | 主线原生直读 + `@vision` 隔离<br>远程 HTTP：`web-search-prime` / `web-reader` / `zread` | 少量截图主线直读，多页 PDF/录屏/原理图块由 `@vision` 隔离转录；移除本地 Vision MCP，零本地进程依赖 |
| **无截断与长构建** | `bashOutputMaxChars=128000`<br>`BASH_MAX_TIMEOUT_MS=21600000`<br>`API_TIMEOUT_MS=3000000` | 命令内联输出上限提至 128K；`-p` 后台构建放宽至 6 小时覆盖 `bitbake`；长超时与流式看门狗适配深度思考 |
| **终端与版本门槛** | `tui=fullscreen`<br>`preferredNotifChannel=terminal_bell`<br>`minimumVersion=2.1.334` | 全屏恒定内存渲染（压缩后可回溯原文）、任务完成铃声提醒，启动期强制校验 CLI 最低版本 |
