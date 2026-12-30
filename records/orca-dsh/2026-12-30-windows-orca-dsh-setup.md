# Orca Windows 本机 dsh 模型调用配置与 dsh-tui 修复 —— 排查与解决

## 元信息
- 日期：2026-12-30
- 影响组件：Orca（1.4.327 桌面版）+ DeepSeek Harness（dsh）+ dsh-tui
- 平台：Windows（lichi@lcAIBb）
- 状态：✅ 已解决（镜像 172.20.42.143 的 acp profile 方案，另装 dsh-tui）

## 问题现象
1. 终端执行 `dsh` 报"无法识别为 cmdlet、函数、脚本文件或可运行程序的名称"。
2. Orca 的 dsh 聊天会话模型选择器只有 3 个默认模型（deepseek-v4-flash / DeepSeek-V4.1-Flash / DeepSeek-V4-Pro），qwen、workbuddy 等自定义 provider 的模型选不到。
3. 在工作树中回复消息时报错：`dsh-tui . '--backend=dsh' '--resume …'` → "术语 'dsh-tui' 不会被识别为 cmdlet…"。

## 排查过程
1. `dsh` 缺失：DSH 桌面版（0.2.1-rc.5，`D:\LcforWork\deepseekharnes`）已装，但 CLI（`resources\runtime\cli\bin\dsh.cmd`）不在用户 PATH。
2. 模型塌缩：Orca 聊天会话通过 `dsh --profile acp`（ACP）拉起 dsh（Orca 源码：`{dsh:{command:'dsh',args:['--profile','acp']}}`）。本机无 acp profile、无 workbuddy 插件、无 qwen provider，且 0.2.1-rc.5 低于 Orca 读第三方 provider 所需版本（≥ 0.2.3-alpha.4）。
3. `dsh-tui` 报错：Orca 的 dsh 是双形态——聊天会话走 ACP（`dsh`），TUI（终端）会话走 `launchCmd: 'dsh-tui .'`（detectCmd `dsh-tui`，别名 `dst`，另要求 `dsh` 在 PATH）。`dsh-tui` 是独立 npm 包 `@deepseek-harness-tui/dsh-tui`，不随 `@deepseek-ai/dsh` 安装（参考机 172.20.42.143 也未装，只用了聊天会话）。

## 解决方案
1. **npm 全局安装 dsh 0.4.0-rc.1**（必须放行安装脚本，否则 node-pty 等原生模块静默不构建）：
   ```powershell
   npm install -g --allow-scripts=@deepseek-ai/dsh-subprocess-local,koffi,node-pty,protobufjs @deepseek-ai/dsh@0.4.0-rc.1
   ```
   安装到 `D:\npm-global`（机器级 PATH，优先于桌面版 shim）。
2. **镜像 acp profile**（从 172.20.42.143 scp `~/.dsh/profiles/acp/`）：
   - `package.json`：bundles = `@deepseek-ai/dsh-base` + `@deepseek-ai/dsh-acp-app` + `dsh-connect-workbuddy`
   - `cordis.patch.yml`：`llm-pi-ai` 增加 qwen provider（openai-completions，`http://172.20.60.19:12344/v1`，`apiKeyEnv: QWEN_API_KEY`）+ workbuddy cn 目录缓存
   - 然后 `dsh plugin --profile acp install`（装 `dsh-connect-workbuddy@5.43.11`）
3. **凭据**：`~/.dsh/.credentials.yaml` 的 `refs` 补 `DEEPSEEK_API_KEY`（`QWEN_API_KEY`、`WORKBUDDY_API_KEY` 本机已有，与远程同 key）。DSH 的 apiKeyEnv 从 refs 解析，无需系统环境变量。
4. **安装 dsh-tui**：
   ```powershell
   npm install -g @deepseek-harness-tui/dsh-tui
   ```
   在 Orca 终端跑一次 `dsh-tui` 完成首启 profile 自举（`~/.dsh/profiles/dsh-tui`，launcher 只是引导器，主体在 profile 里）。

## 验证
- `dsh --version` → 0.4.0-rc.1；`dsh --profile acp --dump-config` → qwen / workbuddy provider 均加载。
- `orca agent models --agent dsh --json` → **50+ 模型**（deepseek-official / deepseek-account / qwen / workbuddy cn / workbuddy-global），Orca 未重启即自动刷新目录。
- `dsh-tui doctor` → 全绿（node v24.22.3、dsh 0.4.0-rc.1、pnpm 12.21.0、profile 0.22.2 已对齐、DEEPSEEK_API_KEY 已设置）。

## 可复用经验
- Orca 的 dsh 双形态缺一不可：聊天 = ACP（`dsh --profile acp`），TUI = 独立包 `dsh-tui`；缺一个就只有一半能用。
- DSH 的 acp profile 若不存在，Orca probe 会自动创建空模板；provider/插件需手动或从参考机镜像。
- npm 全局装含原生模块的包必须 `--allow-scripts`。
- workbuddy 推理鉴权本机未验证（列表来自 patch 内目录缓存）；若聊天报鉴权错误，需走一次 workbuddy OAuth 登录（远程存于 `~/.dsh/workbuddy-vault`，设备绑定，不可直接复制）。
- 排查"模型列表塌缩"可对比 Orca `agent-model-catalog.db`（`z1:` + base64(zstd(JSON))）中 probe/live 两份列表（见前篇 2026-12-29 记录）。

## 环境快照
- Orca：1.4.327（Windows 桌面版）
- dsh：桌面版 0.2.1-rc.5 → npm 全局 0.4.0-rc.1
- dsh-tui：0.22.2（npm 全局，profile `~/.dsh/profiles/dsh-tui`）
- acp profile：`~/.dsh/profiles/acp`（dsh-connect-workbuddy@5.43.11）
- providers：qwen（LM Studio 172.20.60.19:12344）、workbuddy cn/global、deepseek-official（API key）、deepseek-account（账号登录）