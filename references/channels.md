# 渠道配置详解

## 渠道路由机制

```
外部消息 → 渠道 Plugin → Gateway → Session Router → Agent Loop → 回复 → 渠道 Plugin → 外部
```

每个渠道都有独立的 plugin 处理接入。消息到达后：
1. 渠道 plugin 解析消息格式
2. Gateway 确定目标 Session
3. Agent 处理并生成回复
4. 回复通过原渠道返回

## 通用渠道配置

### allowFrom 访问控制

```yaml
channels:
  <channel>:
    allowFrom:
      - "user:123456"       # 用户 ID
      - "channel:987654"    # 频道 ID
      - "@username"         # Telegram 用户名
      - "+1234567890"       # WhatsApp 手机号
      - "group:name"        # 群组名
```

### configWrites 配置写入权限

```yaml
channels:
  discord:
    configWrites: false     # 禁止通过 Discord 修改配置（默认）
    # 设为 true 时允许该渠道执行 /config set 等操作
```

### 广播组 (Broadcast Groups)

将消息同时发送到多个渠道：

```yaml
channels:
  broadcastGroups:
    - name: "announcements"
      targets:
        - channel: "discord"
          to: "channel:987654"
        - channel: "telegram"
          to: "@channel_username"
```

## Discord

### 配置

```yaml
channels:
  discord:
    token: "${DISCORD_BOT_TOKEN}"
    
    commands:
      native: true              # 原生命令
      nativeSkills: "auto"      # 技能原生命令
      enforceOwnerForCommands: false  # 所有者命令需身份验证

    threadBindings:
      enabled: true
      autoCreate: false         # 私信中自动创建线程
      # 注意：Discord 线程绑定需要 sendMessages+createPublicThreads 权限

    voice:
      enabled: true
      tts:
        provider: "elevenlabs"
        voice: "nova"

    pluralkit:
      token: "${PLURALKIT_TOKEN}"  # 可选

    accounts:                   # 多账户
      - id: "bot2"
        token: "${DISCORD_BOT2_TOKEN}"
```

### 特殊功能

- **Voice Channel**：`/vc join|leave|status` 控制语音频道
- **Thread Binding**：`/focus <target>` 绑定线程到会话，`/unfocus` 解除
- **Reactions**：Bot 可使用 emoji 反应
- **原生命令**：支持 autocomplete、button menu
- **链接 display**：`<url>` 包裹链接可禁用埋入预览

### Discord 权限要求

Bot 需要以下权限：
- Send Messages
- Create Public Threads (线程绑定)
- Connect + Speak (语音频道)
- Read Message History
- Use Slash Commands

## Telegram

### 配置

```yaml
channels:
  telegram:
    botToken: "${TELEGRAM_BOT_TOKEN}"
    webhookSecret: "${TELEGRAM_WEBHOOK_SECRET}"  # webhook 模式
    
    commands:
      native: true

    allowFrom:
      - "@username"
      - "-1001234567890"       # 群组/频道 ID

    accounts:
      - id: "bot2"
        botToken: "${TELEGRAM_BOT2_TOKEN}"
```

### 特殊功能

- **Topic Groups**：支持话题组（类似 Discord 线程）
- **原生命令**：自动注册 Bot 命令
- **Button Menu**：命令参数选择
- **Voice Notes**：TTS 输出可选语音消息格式

## Slack

### 配置

```yaml
channels:
  slack:
    botToken: "${SLACK_BOT_TOKEN}"
    appToken: "${SLACK_APP_TOKEN}"       # Socket Mode
    signingSecret: "${SLACK_SIGNING_SECRET}"

    commands:
      native: false               # Slack 需在 App 配置中手动创建 Slash Command

    slashCommand:
      sessionPrefix: "slack:slash"
```

### 特殊限制

- **Slack 原生 `/status` 冲突**：自动使用 `/agentstatus` 替代
- **Slash Command 注册**：每个命令需在 Slack App 中手动创建
- **Block Kit**：命令参数通过 ephemeral Block Kit 按钮展示

## WhatsApp

### 配置

```yaml
channels:
  whatsapp:
    authDir: "~/.openclaw/whatsapp-auth"
    allowFrom:
      - "+1234567890"

    accounts:
      - id: "personal"
        authDir: "~/.openclaw/whatsapp-auth-personal"
```

### 限制

- 无原生命令支持
- 通过 Baileys WebSocket 协议连接
- 不支持表格渲染（使用列表替代）
- 不支持 headers（使用粗体或 CAPS）

## Signal

### 配置

```yaml
channels:
  signal:
    mode: "link"               # 仅支持 link 模式
```

需要通过 Signal app 绑定。初始化后持久化链接。

## 飞书 (Feishu/Lark)

### 配置

```yaml
channels:
  feishu:
    appId: "cli_xxx"
    appSecret: "${FEISHU_APP_SECRET}"
    encryptKey: "${FEISHU_ENCRYPT_KEY}"
    verificationToken: "${FEISHU_VERIFICATION_TOKEN}"
```

## Matrix

### 配置

```yaml
channels:
  matrix:
    homeserver: "https://matrix.org"
    accessToken: "${MATRIX_TOKEN}"
    # 或使用密码认证
    # userId: "@bot:matrix.org"
    # password: "${MATRIX_PASSWORD}"

  accounts:
    - id: "alt"
      homeserver: "https://matrix.example.com"
      accessToken: "${MATRIX2_TOKEN}"
```

### 特殊功能

- **Reaction 审批**：Matrix 支持通过表情反应审批执行请求（✅/❌/♾️）
- 支持联邦协议，可跨 homeserver 通信

## iMessage (BlueBubbles)

### 配置

```yaml
channels:
  bluebubbles:
    url: "https://bluebubbles.example.com"
    password: "${BLUEBUBBLES_PASSWORD}"
```

需要通过 BlueBubbles 服务桥接 iMessage。

## 消息格式化

### 平台差异

| 平台 | 表格 | 粗体 | Headers | 代码块 | 链接 |
|------|------|------|---------|--------|------|
| Discord | ✅ | ✅ | ✅ | ✅ | ✅ |
| Telegram | ✅ | ✅ | ✅ | ✅ | ✅ |
| Slack | ✅ | ✅ | ✅ | ✅ | ✅ |
| WhatsApp | ❌ 用列表 | ✅ | ❌ 用粗体 | ✅ | ✅ |
| Signal | ❌ | ✅ | ❌ | ✅ | ✅ |
| iMessage | ❌ | ❌ | ❌ | ❌ | ✅ |
| Matrix | ✅ | ✅ | ✅ | ✅ | ✅ |
| Feishu | ❌ | ✅ | ✅ | ✅ | ✅ |

### Discord 特殊格式化

```markdown
# 抑制链接埋入：用 <> 包裹
<https://example.com>

# 不支持表格！使用列表替代
• 项目一
• 项目二
```

## 故障排查

### 渠道不响应消息

1. 检查 `channels.<channel>.allowFrom` 白名单
2. 检查 `commands.useAccessGroups` 设置
3. 查看 Gateway 日志：`openclaw gateway logs`
4. 检查渠道状态：`openclaw channels status`

### 通用排查命令

```bash
openclaw channels status         # 查看所有渠道状态
openclaw doctor                  # 检查配置完整性和问题
openclaw gateway logs --tail 100 # 查看最近日志
```

### 渠道特定问题

#### Discord
- 确认 Bot Token 有效
- 确认已邀请 Bot 到服务器（需要正确的 OAuth2 scope）
- 检查 Intents 设置（Message Content, Guild Messages）

#### Telegram
- 确认 Bot Token 来自 @BotFather
- Webhook 模式需要公网可达的 HTTPS URL
- 使用 `openclaw channels.logout telegram` 清除状态后重连

#### Slack
- Socket Mode 需要 App Token
- Slash Commands 需在 Slack App 手动创建
- 确认 Event Subscriptions 已配置

#### WhatsApp
- 首次连接需要扫描 QR 码
- auth 目录持久化后，后续连接自动恢复
- 手机端需保持在线
