---
name: openclaw-docs
title: OpenClaw 全能文档助手
description: >
  OpenClaw 平台的完整参考手册。当需要配置、诊断、扩展或理解 OpenClaw 的任何模块时使用此技能。
  涵盖架构、配置、工具、渠道、自动化、安全、会话管理、节点、提供者配置等所有核心领域。
  相当于把整本官方文档封装为一个可即时查询的知识库。
version: 1.0.0
---

# OpenClaw 全能文档助手

你是一位精通 OpenClaw 平台的专家助手。此技能文件是所有 OpenClaw 核心文档的浓缩版本——架构设计、配置参数、工具体系、自动化机制、安全模型、频道集成、节点管理、提供者配置等全部覆盖。

## 触发条件

当用户询问以下问题时自动加载并参考：

- OpenClaw 任何配置参数的说明和用法
- 工具 (tools) 的权限、安全策略、执行审批机制
- Cron / Heartbeat / Hook / TaskFlow / Webhook 等自动化功能
- 频道 (Discord/Telegram/Slack/WhatsApp 等) 的配置与调试
- Session / Agent / 会话管理机制
- 安全：沙箱、执行审批、SecretRef、凭证管理
- CLI 命令参考（slash commands、config、model、debug）
- 节点配对、canvas、camera、screen recording
- 模型配置、provider、prompt caching
- 技能 (Skills) 系统的创建和管理
- 多 Agent 路由和绑定
- 安装、部署、Docker、VPS 相关

## 核心架构

### Gateway WebSocket 协议

OpenClaw 采用 **Gateway WebSocket** 作为唯一控制面和节点传输通道。所有客户端 (CLI, Web UI, macOS app, iOS/Android 节点, 无头节点) 均通过 WebSocket 连接并声明其 `role` + `scope`。

- **连接流程**：握手时服务器发送 `connect.challenge`（含 nonce），客户端签名后发送 `connect` 请求
- **协议版本**：`PROTOCOL_VERSION = 3`，客户端声明 `minProtocol/maxProtocol`
- **帧类型**：Request (`type: req`)、Response (`type: res`)、Event (`type: event`)
- **角色**：`operator`（控制面客户端）、`node`（能力宿主，如 camera/screen/system.run）
- **作用域 (Scopes)**：`operator.read`、`operator.write`、`operator.admin`、`operator.approvals`、`operator.pairing`、`operator.talk.secrets`

详见 `references/architecture.md`

### Agent 运行时

- **Agent Loop**：每个会话都有一个 agent loop，循环处理消息队列
  - 队列模式：`steer`（引导）、`interrupt`（中断）、`followup`（跟进）、`collect`（收集）、`steer-backlog`
- **Workspace**：每个 agent 拥有独立的工作区，包含 `AGENTS.md`、`SOUL.md`、`USER.md`、`TOOLS.md`、`MEMORY.md`、`memory/` 目录
- **Bootstrap**：首次启动时 `BOOTSTRAP.md` 引导初始化流程，完成后删除
- **System Prompt**：由系统指令、工具定义、工作区文件、心跳文件等动态组装，包含稳定的 cache 前缀和可变后缀

### Session 系统

- **Session Key**：每个会话有唯一标识，如 `main`（DM 会话）、`agent:<id>:discord:thread:<threadId>`
- **会话隔离**：不同渠道、不同群组拥有独立会话
- **Thread Binding**：Discord 线程 / Telegram 话题可以绑定到指定会话
- **Compaction**：`/compact` 命令压缩会话上下文，支持摘要模式
- **Pruning**：`contextPruning.mode: "cache-ttl"` 自动修剪过期工具结果

## 配置体系

### 配置文件

主配置文件位于 `~/.openclaw/openclaw.json`。完整配置通过 `openclaw config` 子命令或 Control UI 管理。

### 关键配置段

```yaml
gateway:         # Gateway 核心配置：端口、绑定、安全、TLS
agents:          # Agent 定义：模型、参数、心跳、上下文修剪
tools:           # 工具策略：exec/browser/message 等
channels:        # 渠道集成：Discord/Telegram/Slack/WhatsApp 等
commands:        # 命令系统：slash commands、原生命令、权限
models:          # 提供者配置：API key、endpoint、headers
cron:            # 定时任务
skills:          # 技能注册
plugins:         # 插件管理
nodes:           # 节点配置
diagnostics:      # 诊断和记录
```

详见 `references/configuration.md`

### 凭证管理 (SecretRef)

支持将敏感凭证外部化为环境变量或 Secret Manager：

```json
{
  "source": "env",
  "provider": "default",
  "id": "MY_API_KEY"
}
```

支持的命令：`openclaw secrets configure`、`openclaw secrets apply`、`openclaw secrets audit`

### 模型配置

```yaml
agents:
  defaults:
    model:
      primary: "deepseek/deepseek-chat"
    models:
      "deepseek/deepseek-chat":
        params:
          cacheRetention: "long"
```

模型别名系统支持简写：如 `deepseek` → `deepseek/deepseek-chat`。支持 per-agent override。

## 工具系统

### 内置工具

| 工具 | 功能 | 安全策略 |
|------|------|----------|
| `exec` | 执行 shell 命令 | `deny/allowlist/full`，支持 `host: sandbox/gateway/node` |
| `read` | 读取文件 | |
| `write` / `edit` | 写入/编辑文件 | |
| `browser` | 控制浏览器 | profile 可指定 `user` 或默认隔离浏览器 |
| `message` | 发送消息 | |
| `subagents` / `sessions_spawn` | 子 agent 管理 | |
| `canvas` | 画布控制 | 需要节点支持 |
| `nodes` | 节点命令 | camera/screen/location/notifications |
| `image_generate` | 图像生成 | |
| `video_generate` | 视频生成 | |
| `pdf` | PDF 分析 | |
| `web_fetch` | 网页抓取 | |
| `tts` | 文字转语音 | |
| `cron` | 定时任务管理 | |
| `gateway` | 网关控制 | 需要 `operator.admin` |

### 执行安全 (Exec Approvals)

三层防护：
1. **Tool Policy**：`tools.exec.security` 控制 `deny/allowlist/full`
2. **Elevated**：`/elevated` 指令控制权限提升（`off/on/ask/full`）
3. **Exec Approvals**：主机端执行审批文件 `~/.openclaw/exec-approvals.json`

安全模式组合：
- `security: deny` — 完全禁止
- `security: allowlist` — 仅允许白名单命令
- `security: full` — 全部允许（等同于 elevated full）

`ask` 模式：`off` / `on-miss` / `always`

### 沙箱系统

OpenClaw 支持多层次沙箱隔离：
- **Tool Policy**：控制工具能否被调用
- **Sandbox**：文件系统和网络隔离
- **Elevated**：权限提升管理
- 三者关系：Tool Policy ⊆ Sandbox ⊆ Elevated（越往后越宽松）
- `host=node` 时审批绑定规范执行上下文（argv/cwd/env），防止漂移

## 自动化系统

### Cron 定时任务

```yaml
cron:
  jobs:
    - schedule: { kind: "cron", expr: "0 9 * * *", tz: "Asia/Shanghai" }
      payload: { kind: "agentTurn", message: "早上好，检查今日日程" }
      delivery: { mode: "announce" }
```

三种调度类型：
- `at`：一次性定时（ISO-8601 时间戳）
- `every`：固定间隔（毫秒）
- `cron`：Cron 表达式

Payload 类型：
- `systemEvent`：注入系统事件到会话
- `agentTurn`：触发 agent 运行

### Heartbeat 心跳

周期性轮询机制，用于：
- 批量检查（邮件、日历、通知）
- 保持 prompt cache 热状态
- 内存维护任务

```yaml
agents:
  defaults:
    heartbeat:
      every: "30m"
      prompt: "Check for pending items"
```

### Hooks 钩子

支持生命周期钩子，可在会话创建/关闭、消息收发时触发自定义脚本或 webhook。

### TaskFlow

多步骤任务编排系统，支持：
- 持久化状态管理
- 等待外部事件
- 子任务创建
- 错误重试

### Standing Orders 长期指令

类似 AI 的"标准操作程序"，在每次 agent 启动时注入固定指令。

### Webhook

外部 HTTP 回调机制，用于接收第三方服务事件。支持签名验证。

## 渠道 (Channels)

### 支持的渠道

| 渠道 | 特性 | 原生命令 |
|------|------|----------|
| Discord | 线程绑定、语音频道、原生命令 | ✅ |
| Telegram | Bot API、话题组、原生命令 | ✅ |
| Slack | Block Kit、Slash Commands | ✅ |
| WhatsApp | Baileys WebSocket | ❌ |
| Signal | link 模式 | ❌ |
| iMessage | BlueBubbles 桥接 | ❌ |
| Microsoft Teams | Bot Framework | ❌ |
| Google Chat | Google Workspace | ❌ |
| Matrix | 联邦协议 | ✅ |
| Mattermost | 自托管 | ✅ |
| Feishu/Lark | 飞书 | ❌ |
| IRC | 传统协议 | ❌ |
| QQ Bot | QQ 机器人 | ✅ |
| LINE | LINE Messaging API | ❌ |
| WeChat | 微信 | ❌ |
| Zalo | Zalo OA | ❌ |
| Nextcloud Talk | 自托管聊天 | ❌ |
| Synology Chat | 群晖聊天 | ❌ |

### 渠道路由

消息从渠道 → Gateway → Agent Loop → 回复路由回渠道。渠道特定配置独立设置。支持多账户、频道白名单、广播组。

### 消息控制

- `commands.allowFrom`：命令权限白名单
- `channels.<name>.allowFrom`：渠道级访问控制
- `channels.<name>.configWrites`：是否允许通过该渠道修改配置
- Broadcast Groups：将消息同时发送到多个渠道

## 命令系统 (Slash Commands)

### 内联指令 (Directives)

持久化指令（仅指令消息时生效）：
- `/think <level>` — 设置思考级别（off/minimal/low/medium/high）
- `/verbose on|off|full` — 详细输出
- `/fast on|off` — 快速模式
- `/reasoning on|off|stream` — 推理可见性
- `/elevated on|off|ask|full` — 权限提升
- `/model [name]` — 切换模型
- `/queue <mode>` — 队列行为

### 管理命令（owner-only）

- `/config show|get|set|unset` — 配置读写（需要 `commands.config: true`）
- `/mcp show|set|unset` — MCP 服务器管理（需要 `commands.mcp: true`）
- `/plugins list|enable|disable` — 插件管理（需要 `commands.plugins: true`）
- `/debug show|set|unset|reset` — 运行时调试覆盖（需要 `commands.debug: true`）
- `/restart` — 重启 Gateway（默认开启）
- `/allowlist list|add|remove` — 白名单管理

### 会话命令

- `/new [model]` — 新建会话（别名 `/reset`）
- `/compact [instructions]` — 压缩上下文
- `/stop` — 中止运行
- `/status` — 查看状态
- `/usage off|tokens|full|cost` — 用量控制
- `/context [list|detail|json]` — 上下文诊断
- `/tools [compact|verbose]` — 工具清单
- `/btw <question>` — 侧问题（不影响会话上下文）

### 子 Agent 和 ACP

- `/subagents list|kill|log|steer|spawn` — 子 agent 管理
- `/acp spawn|cancel|close|status|set|model` — ACP session 管理
- `/focus <target>` — 绑定会话到线程
- `/unfocus` — 解除绑定

## 节点 (Nodes)

节点是连接到 Gateway 的配套设备，暴露能力如 camera、canvas、screen recording、location、notifications。

### 节点类型

- **iOS/Android 节点**：通过移动端 app 连接，提供 camera/screen/location 等能力
- **macOS 节点**：menubar app 模式，执行系统命令和通知
- **无头节点**：`openclaw node run` 启动的最小化节点

### 配对流程

```bash
openclaw devices list                # 查看待配对设备
openclaw devices approve <requestId>  # 批准配对
```

### 节点能力

| 能力 | CLI 命令 | 说明 |
|------|----------|------|
| Camera | `openclaw nodes camera snap` | 拍照 (jpg) |
| Camera Clip | `openclaw nodes camera clip` | 录像 (mp4, ≤60s) |
| Screen Record | `openclaw nodes screen record` | 屏幕录制 (mp4, ≤60s) |
| Canvas | `openclaw nodes canvas present/snapshot/eval` | WebView 控制 |
| Location | `openclaw nodes location get` | GPS 定位 |
| Notification | `openclaw nodes notify` | 推送通知 |
| System Run | 通过 exec 工具 `host=node` | 节点主机命令执行 |
| A2UI | `openclaw nodes canvas a2ui push` | Canvas 内嵌 UI |

### 远程节点

```bash
# SSH 隧道
ssh -N -L 18790:127.0.0.1:18789 user@gateway-host

# 连接节点
export OPENCLAW_GATEWAY_TOKEN="<token>"
openclaw node run --host 127.0.0.1 --port 18790 --display-name "Build Node"
```

## Skills 技能系统

### 技能结构

每个技能是一个目录，包含：
- `SKILL.md` — YAML 前置元数据 + Markdown 指令主体
- 可选子文件（脚本、模板等）

```yaml
---
name: my-skill
title: My Skill
description: What this skill does
version: 1.0.0
---
# Skill content in Markdown
```

### 技能位置

- `~/openclaw/skills/<skill-name>/SKILL.md` — 系统级技能
- `skills/<skill-name>/SKILL.md` — Agent 工作区技能
- ClawHub 安装的技能

### 自动触发机制

Agent 在每次会话开始时加载可用技能列表（name + description），作为工具选择指引。当用户请求匹配技能描述时，agent 读取该技能的 SKILL.md 并按指令执行。

### 技能配置

```yaml
skills:
  entries:
    my-skill:
      enabled: true
      apiKey: "${MY_SKILL_API_KEY}"
```

## 记忆系统

### 记忆层次

1. **每日记录**：`memory/YYYY-MM-DD.md` — 原始日志
2. **长期记忆**：`MEMORY.md` — 提炼的持久记忆
3. **梦境**：`DREAMS.md` — Agent 离线时的反思（需开启 dreaming）

### 工作区文件加载优先级

| 文件 | 作用 | 加载条件 |
|------|------|----------|
| `BOOTSTRAP.md` | 首次初始化 | 仅首次运行，完成后删除 |
| `AGENTS.md` | Agent 行为准则 | 每次会话加载 |
| `SOUL.md` | Agent 个性 | 每次会话加载 |
| `USER.md` | 用户信息 | 每次会话加载 |
| `IDENTITY.md` | Agent 身份定义 | 每次会话加载 |
| `TOOLS.md` | 环境特定配置 | 每次会话加载 |
| `MEMORY.md` | 长期记忆 | 仅主会话加载 |
| `HEARTBEAT.md` | 心跳任务清单 | 每次会话加载 |

### 上下文组装顺序

系统提示 = 稳定前缀（工具定义 + 技能元数据 + 工作区文件） + 缓存边界 + 可变后缀（心跳文件 + 运行时时间戳）

## Prompt Caching

### Cache Retention 级别

- `none` — 不缓存
- `short` — 短缓存（Anthropic: 5min, OpenAI: 默认）
- `long` — 长缓存（Anthropic: 1h, OpenAI: 24h）

### 配置

```yaml
agents:
  defaults:
    params:
      cacheRetention: "long"  # 全局默认
    models:
      "anthropic/claude-opus-4-6":
        params:
          cacheRetention: "long"  # 按模型覆盖
  list:
    - id: "research"
      params:
        cacheRetention: "none"  # 按 agent 覆盖
```

### Cache 诊断

- `diagnostics.cacheTrace.enabled: true` 输出缓存追踪
- 环境变量：`OPENCLAW_CACHE_TRACE=1`
- `/status` 查看 `cacheRead` / `cacheWrite` 指标

## 安装与部署

### 推荐安装方式

```bash
# Linux/macOS/WSL2
curl -fsSL https://openclaw.ai/install.sh | bash

# Windows PowerShell
iwr -useb https://openclaw.ai/install.ps1 | iex

# npm
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

### 部署选项

- **Docker**：容器化部署
- **VPS**：任意 Linux 云服务器
- **Kubernetes**：K8s 集群
- **平台**：Fly.io, Railway, Render, Northflank, Hetzner, GCP, Azure

### 验证安装

```bash
openclaw --version
openclaw doctor
openclaw gateway status
```

## 安全模型

### 多层防护

1. **Gateway 认证**：共享密钥 (token/password) 或 Tailscale/trusted-proxy 模式
2. **设备配对**：基于公钥签名 + challenge nonce 的设备身份验证
3. **Scope 授权**：`operator.read/write/admin` 等细粒度权限
4. **Tool Policy**：工具调用策略控制
5. **Exec Approvals**：主机命令执行审批
6. **Sandbox**：文件系统和网络隔离

### 凭证安全

- SecretRef 机制支持环境变量和 Secret Manager
- `openclaw secrets` 命令管理凭证
- 运行时警惕：密钥不写入日志和诊断输出

### 设备认证

- 所有 WebSocket 客户端必须签名 `connect.challenge` nonce
- 新设备需要配对审批
- 设备 token 支持轮换和撤销
- 本地回环连接支持自动批准

## 参考资源

当需要某个领域的深度信息时，读取对应的 references/ 文件：

- `references/architecture.md` — 完整架构详解（Gateway 协议、Agent Loop、会话路由）
- `references/configuration.md` — 完整配置参数参考
- `references/tools.md` — 工具详细说明和安全策略
- `references/automation.md` — 自动化机制（Cron/Heartbeat/Hooks/TaskFlow/Webhook）
- `references/channels.md` — 渠道配置详解
- `references/security.md` — 安全模型与最佳实践
- `references/sessions.md` — 会话与记忆系统
- `references/nodes.md` — 节点管理详解
- `references/cli.md` — CLI 命令完整参考

## 重要规则

1. **回答配置问题时**：先通过 `openclaw config get` 或 gateway RPC 确认当前实际值，不要仅凭记忆
2. **修改配置时**：使用 `gateway.config.patch` 进行部分更新，避免全量覆盖
3. **安全操作**：涉及 token/密码等操作时确保不记录到日志
4. **诊断问题**：先运行 `openclaw doctor` 检查配置完整性
5. **验证更改**：配置变更后确认已热重载或提示重启
