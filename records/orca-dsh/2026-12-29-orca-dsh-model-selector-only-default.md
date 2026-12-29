# Orca 使用 DSH 时模型选择器只能选默认模型 —— 排查与解决

## 元信息
- 日期：2026-12-29
- 影响组件：Orca（1.4.320）+ DeepSeek Harness（dsh）
- 平台：Linux（主机 industai-T101-ST26）
- 状态：✅ 已解决（升级 dsh 后恢复，未改动 Orca）

## 问题现象
在 Orca 中用 DSH（DeepSeek Harness）聊天时，模型选择器**只显示默认模型 `deepseek-v4-flash`**。用户在 DSH 里自行配置的其他 provider / 模型（`qwen`、`workbuddy` 及其下多个模型）**无法读取、无法选择**。

## 排查过程
1. **先排除 dsh 配置问题**：`dsh --profile acp --dump-config` 显示 `qwen`、`workbuddy` 两个 provider 均正确加载 → dsh 侧配置无误，问题不在配置。
2. **查 Orca 模型目录数据库** `~/.orca/agent-model-catalog.db`（SQLite，值为 `z1:` + base64( zstd( JSON ) )，需解压）：
   - `live`（真实会话）列表：**10 个模型**，含全部自定义模型。
   - `discovered`（后台 probe 探测）列表：**仅 1 个模型** `deepseek-v4-flash`。
3. **确认 Orca 实际用了哪份**：`orca agent models --agent dsh --json` 返回 `origin: probe`、只有 1 个模型 → 坐实 Orca 用了残缺的 probe 列表覆盖了完整列表。

## 根因
dsh 旧版（0.2.2-rc.1）ACP 启动过慢：Orca 的后台模型探测（probe）在 provider 尚未加载完成时就发起 `session/new`，`listModels` 只返回静态默认的 1 个模型，并把这份短列表当作最新结果，导致选择器塌缩成“只有默认模型”。

对应上游 issue：
- #75657 / #72817 / #63753：probe 竞态，选择器只显示 deepseek-v4-flash。
- 官方根治修复 #73423（在 Orca 侧，需 Orca ≥ 1.4.323）。
- 相关 #61906：Orca 读取 DSH 第三方 provider 需 dsh ≥ 0.2.3-alpha.4。

## 解决方案
升级 dsh 到 0.4.0-rc.1（npm 全局安装）：

```bash
npm install -g --allow-scripts=@deepseek-ai/dsh-subprocess-local,koffi,node-pty,protobufjs @deepseek-ai/dsh@0.4.0-rc.1
```

> ⚠️ 关键点：npm 安全策略默认**拦截安装脚本**。若只跑 `npm install -g @deepseek-ai/dsh@...`，`node-pty` 等原生模块不会构建，终端/子进程功能会异常。必须用 `--allow-scripts=...` 放行（或 `npm config set allow-scripts=... --location=user`）。

新版 dsh 启动与模型列表更可靠，probe 能拿到完整模型列表，问题随之消失。

## 验证
- `dsh --version` → `0.4.0-rc.1`
- `node-pty` 的 linux-x64 `pty.node` + `spawn-helper` 已构建；`dsh-subprocess-local` runner 已生成。
- `orca agent models --agent dsh --json` → `origin: live-session`，列出 **9 个模型**（含 qwen、workbuddy 全部）。
- 目录数据库 `discovered` 列表恢复为 **10 个模型**，过期的 1 模型记录已被替换。

## 可复用经验
- Orca 的模型目录在 `~/.orca/agent-model-catalog.db`，值是 `z1:` + base64(zstd(JSON))。直接解压对比 `discovered`（probe）与 `live` 两份列表，是定位“模型列表塌缩/只剩默认模型”类问题的关键手段。
- “只显示默认模型”通常**不是** dsh 配置错误，而是 probe 竞态或凭据未转发。排查顺序：先 `dsh --profile acp --dump-config` 排除配置 → 再看 catalog 的 probe/live 差异。
- 升级含原生模块的 npm 全局包时，留意 `--allow-scripts`，否则 node-pty 等静默不构建。
- 本次靠升级 dsh 即恢复；若 probe 竞态日后复发，根治需把 Orca 升到 ≥ 1.4.323（含 #73423 官方修复）。

## 环境快照
- Orca：1.4.320（headless 运行时 `orcad`，未升级）
- dsh：0.2.2-rc.1 → **0.4.0-rc.1**
- 自定义 provider：`qwen`（qwen_local）、`workbuddy`（deepseek-v4.1-flash / deepseek-v4-pro / kimi-k3.1-pro / glm-5.4 / kimi-k3.2-flash / qwen4-max）
