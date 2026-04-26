# 配置参考 (openclaw.json)

## 配置文件位置

- 主配置：`~/.openclaw/openclaw.json`
- 执行审批：`~/.openclaw/exec-approvals.json`
- 节点信息：`~/.openclaw/node.json`
- 日志目录：`~/.openclaw/logs/`

## 配置管理命令

```bash
# 查看/修改配置
openclaw config get <dot.path>
openclaw config set <dot.path>=<value>
openclaw config unset <dot.path>

# 部分更新（合并写入，推荐）
gateway config.patch  # 通过 RPC

# 全文替换
gateway config.apply  # 验证后替换整个配置

# 查看 schema
openclaw config schema          # 完整 schema
openclaw config schema <path>   # 路径级别的 schema 和 hints
```

## Gateway 核心配置

```yaml
gateway:
  port: 18789                    # WebSocket 端口
  bind: "loopback"               # loopback | lan | custom
  # loopback: 仅 127.0.0.1
  # lan: 绑定局域网地址
  # custom: 指定 bindHost

  auth:
    mode: "token"                # token | password | trusted-proxy | none
    token: "${GATEWAY_TOKEN}"    # shared-secret token (支持 SecretRef)
    password: null               # shared-secret password
    # trusted-proxy: 信任反向代理头 (X-Forwarded-*)
    # none: 无认证（仅限私有网络，切勿暴露到公网）

  tls:
    enabled: false               # 启用 TLS
    cert: null                   # 证书路径
    key: null                    # 私钥路径
    # 客户端可 pin 证书指纹: gateway.remote.tlsFingerprint

  remote:                        # 远程序列号客户端连接
    host: null                   # 远程 Gateway 地址
    port: 18789
    token: null
    tlsFingerprint: null        # TLS 证书指纹 pinning

  sandbox:
    mode: "off"                  # off | nonet | strict
    # nonet: 无网络访问
    # strict: 严格沙箱

  controlUi:
    allowInsecureAuth: false     # 允许无设备认证的本地 HTTP（仅开发用）
    dangerouslyDisableDeviceAuth: false  # 极危险：完全禁用设备认证
```

## Agent 配置

```yaml
agents:
  defaults:
    model:
      primary: "deepseek/deepseek-chat"
      fallbacks: []              # 降级模型列表

    params:
      cacheRetention: "long"     # none | short | long

    heartbeat:
      every: "30m"              # 心跳间隔
      prompt: "Check for updates"

    contextPruning:
      mode: "cache-ttl"         # 上下文修剪模式
      ttl: "1h"                 # 缓存 TTL

    tools:
      exec:
        security: "allowlist"    # deny | allowlist | full
        ask: "on-miss"          # off | on-miss | always
        host: "sandbox"          # sandbox | gateway | node | auto
        node: null              # 绑定节点 ID

      browser:
        enabled: true
        profile: null           # null = 隔离浏览器, "user" = 用户浏览器

    tts:
      provider: "elevenlabs"
      voice: "nova"

    memorySearch:
      enabled: false            # 向量记忆搜索
      remote:
        apiKey: "${MEMORY_API_KEY}"

  list:
    - id: "main"
      default: true
      model:
        primary: "deepseek/deepseek-chat"
      heartbeat:
        every: "55m"            # per-agent 心跳

    - id: "alerts"
      model:
        primary: "deepseek/deepseek-chat"
      params:
        cacheRetention: "none"  # 通知 agent 不需要缓存
      heartbeat:
        every: "5m"
```

## 工具配置

```yaml
tools:
  exec:
    security: "allowlist"        # 全局默认
    host: "sandbox"
    ask: "on-miss"
    node: null                  # 默认节点

  browser:
    enabled: true
    profile: null

  web:
    fetch:
      firecrawl:
        apiKey: "${FIRECRAWL_API_KEY}"   # 可选

    search:
      apiKey: "${SEARCH_API_KEY}"        # 可选
      provider: null                     # auto | google | brave

  message:
    enabled: true

  subagents:
    enabled: true
    allowlist: []               # 允许的子 agent

  image:
    generation:
      provider: "openai"        # 图像生成提供者
```

## 命令配置

```yaml
commands:
  text: true                    # 文本斜杠命令
  native: "auto"                # 原生命令 (auto: Discord/Telegram=on, Slack=off)
  nativeSkills: "auto"          # 技能原生命令

  bash: false                   # ! 命令（Bash 执行）
  bashForegroundMs: 2000       # Bash 前台等待时间

  config: false                 # /config 命令（owner-only）
  mcp: false                    # /mcp 命令
  plugins: false               # /plugins 命令
  debug: false                  # /debug 命令
  restart: true                 # /restart 命令

  ownerAllowFrom: []           # 所有者身份白名单
  ownerDisplay: "raw"          # raw | hash
  ownerDisplaySecret: null     # HMAC 密钥（hash 模式）

  allowFrom:                   # 命令权限白名单（设置后 useAccessGroups 被忽略）
    "*": ["user1", "user2"]
    discord: ["user:123456789"]
    telegram: ["@username"]

  useAccessGroups: true        # 使用渠道访问组
```

## 渠道配置

### Discord

```yaml
channels:
  discord:
    token: "${DISCORD_BOT_TOKEN}"
    commands:
      native: true               # 原生命令
      nativeSkills: "auto"       # 技能原生命令
      enforceOwnerForCommands: false

    allowFrom:                   # 用户/频道白名单
      - "user:123456789"
      - "channel:987654321"

    threadBindings:
      enabled: true              # 线程绑定
      autoCreate: false

    voice:
      enabled: true              # 语音频道
      tts:
        provider: "elevenlabs"

    accounts:                    # 多账户支持
      - id: "bot1"
        token: "${DISCORD_BOT1_TOKEN}"
```

### Telegram

```yaml
channels:
  telegram:
    botToken: "${TELEGRAM_BOT_TOKEN}"
    webhookSecret: "${TELEGRAM_WEBHOOK_SECRET}"

    commands:
      native: true

    allowFrom:
      - "@username"
      - "-1001234567890"       # 群组 ID

    accounts:
      - id: "bot1"
        botToken: "${TELEGRAM_BOT2_TOKEN}"
```

### Slack

```yaml
channels:
  slack:
    botToken: "${SLACK_BOT_TOKEN}"
    appToken: "${SLACK_APP_TOKEN}"
    signingSecret: "${SLACK_SIGNING_SECRET}"

    commands:
      native: false              # Slack 需手动创建 Slash Command

    slashCommand:
      sessionPrefix: "slack:slash"
```

### WhatsApp (Baileys)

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

### Signal

```yaml
channels:
  signal:
    mode: "link"                # Signal 仅支持 link 模式
```

### 飞书

```yaml
channels:
  feishu:
    appId: "cli_xxx"
    appSecret: "${FEISHU_APP_SECRET}"
    encryptKey: "${FEISHU_ENCRYPT_KEY}"
    verificationToken: "${FEISHU_VERIFICATION_TOKEN}"
```

### 其他渠道

```yaml
# Matrix
channels:
  matrix:
    homeserver: "https://matrix.org"
    accessToken: "${MATRIX_TOKEN}"
    # 或
    # userId: "@bot:matrix.org"
    # password: "${MATRIX_PASSWORD}"

# Microsoft Teams
channels:
  msteams:
    appId: "xxx"
    appPassword: "${MSTEAMS_APP_PASSWORD}"

# Mattermost
channels:
  mattermost:
    url: "https://mattermost.example.com"
    botToken: "${MATTERMOST_TOKEN}"

# Google Chat
channels:
  googlechat:
    serviceAccountRef: "${GOOGLE_SERVICE_ACCOUNT}"

# IRC
channels:
  irc:
    server: "irc.example.com"
    port: 6697
    tls: true
    nick: "openclaw"
    password: "${IRC_PASSWORD}"
```

## 模型提供者配置

```yaml
models:
  providers:
    "deepseek":
      baseUrl: "https://api.deepseek.com"
      apiKey: "${DEEPSEEK_API_KEY}"
      models:
        - "deepseek-chat"
        - "deepseek-reasoner"

    "openai":
      baseUrl: "https://api.openai.com"
      apiKey: "${OPENAI_API_KEY}"
      models:
        - "gpt-5.4"
        - "gpt-5.4-mini"

    "anthropic":
      baseUrl: "https://api.anthropic.com"
      apiKey: "${ANTHROPIC_API_KEY}"
      models:
        - "claude-opus-4-6"
        - "claude-sonnet-4-6"

  # 别名系统
  aliases:
    "opus": "anthropic/claude-opus-4-6"
    "sonnet": "anthropic/claude-sonnet-4-6"
```

## Cron 配置

```yaml
cron:
  enabled: true
  webhookToken: "${CRON_WEBHOOK_TOKEN}"  # webhook 验证 token
  jobs:
    - name: "daily-summary"
      schedule:
        kind: "cron"
        expr: "0 9 * * *"
        tz: "Asia/Shanghai"
      payload:
        kind: "agentTurn"
        message: "今日日程总结"
        timeoutSeconds: 120
      delivery:
        mode: "announce"

    - name: "hourly-check"
      schedule:
        kind: "every"
        everyMs: 3600000
      payload:
        kind: "systemEvent"
        text: "每小时健康检查"
      sessionTarget: "main"
```

## 技能配置

```yaml
skills:
  entries:
    weather:
      enabled: true
      apiKey: "${WEATHER_API_KEY}"

    translate:
      enabled: true
      apiKey: "${TRANSLATE_API_KEY}"

    github:
      enabled: true
      env:
        GITHUB_TOKEN: "${GITHUB_TOKEN}"
```

## 诊断配置

```yaml
diagnostics:
  cacheTrace:
    enabled: false             # 缓存追踪
    filePath: "~/.openclaw/logs/cache-trace.jsonl"
    includeMessages: true
    includePrompt: true
    includeSystem: true

  logging:
    level: "info"              # debug | info | warn | error
    filePath: "~/.openclaw/logs/gateway.log"
```

## 配置热重载

大多数配置项支持热重载（无需重启），通过 `gateway config.patch` RPC 或 Control UI 修改后即时生效。以下情况需要重启：

- 修改 `gateway.port` 或 `gateway.bind`
- 修改 `gateway.tls` 配置
- 启用/禁用插件后
- 修改 `commands.native` 后（Discord/Telegram 原生命令需要重新注册）
