# 安全模型与最佳实践

## 认证体系

### Gateway 认证模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| `token` | 共享密钥 token 认证（默认） | 本地使用、受控网络 |
| `password` | 共享密码认证 | 简单部署 |
| `trusted-proxy` | 信任反向代理头 | 有前置代理的环境 |
| `none` | 无认证 | ⚠️ 仅限完全私有网络 |

### 设备身份认证

所有 WebSocket 客户端必须提供设备身份：
1. Gateway 发送 `connect.challenge`（含 nonce）
2. 客户端用设备私钥签名包含 nonce 的 payload
3. 首次连接的设备需要配对审批
4. 审批后 Gateway 颁发设备 token

### 设备配对

```bash
# 查看待配对设备
openclaw devices list

# 批准/拒绝配对
openclaw devices approve <requestId>
openclaw devices reject <requestId>

# 移除已配对设备
openclaw devices remove <deviceId>
```

### 自动批准

本地回环连接（127.0.0.1）支持自动批准配对。LAN/远程连接始终需要手动批准。

### Token 管理

```bash
# 轮换设备 token
openclaw devices token rotate <deviceId>

# 撤销设备 token
openclaw devices token revoke <deviceId>
```

轮换和撤销受限于该设备配对记录中批准的角色集，无法越权。

## Scope 权限系统

### Operator Scopes

| Scope | 权限 |
|-------|------|
| `operator.read` | 读取状态、会话列表、聊天历史 |
| `operator.write` | 写入配置、发送消息、创建会话 |
| `operator.admin` | 管理操作（config.*, update.*, wizard.*） |
| `operator.approvals` | 批准/拒绝执行请求 |
| `operator.pairing` | 管理设备配对 |
| `operator.talk.secrets` | 读取 TTS 配置（含 API key 字段） |

### Scope 检查流程

```
RPC 请求 → 方法 scope 检查 → 命令级 scope 检查（如 /config set 需要 operator.admin）
```

### 广播事件 Scope 过滤

- Chat/Agent/Tool 事件 → 至少需要 `operator.read`
- Plugin 广播 → 需要 `operator.write` 或 `operator.admin`
- Status/Transport 事件 → 所有认证会话可见

## 凭证管理 (SecretRef)

### 支持的凭证路径

通过 `openclaw secrets` 命令管理的凭证包括：

- `models.providers.*.apiKey` — 模型提供者 API Key
- `skills.entries.*.apiKey` — 技能 API Key
- `gateway.auth.token/password` — Gateway 认证
- `channels.*.token` — 渠道 Token（Discord/Telegram/Slack 等）
- `talk.providers.*.apiKey` — TTS 提供者
- `tools.web.search.apiKey` — 搜索 API Key
- `cron.webhookToken` — Cron Webhook Token

### 凭证管理命令

```bash
# 配置凭证（交互式）
openclaw secrets configure

# 应用凭证
openclaw secrets apply

# 审计凭证状态
openclaw secrets audit

# 查看诊断
openclaw secrets audit --verbose
```

### SecretRef 格式

```json
// 环境变量引用
{
  "source": "env",
  "provider": "default",
  "id": "MY_API_KEY"
}

// 不支持：旧式标记字符串（如 "secretref-env:VAR"）会被拒绝
```

### 不支持的凭证类型

- OAuth 刷新令牌和会话类凭证
- 运行时铸造/轮换的凭证
- 渠道内部状态文件（如 WhatsApp creds.json）

## 执行安全

### 安全层级

```
Tool Policy (最严格)
    ↓ 如果允许
Sandbox (文件系统/网络隔离)
    ↓ 如果允许
Exec Approvals (主机端审批)
    ↓ 如果通过
执行命令
```

### 安全配置组合

| security | ask | 行为 |
|----------|-----|------|
| `deny` | 任意 | 完全禁止执行 |
| `allowlist` | `off` | 仅白名单，不在则拒绝 |
| `allowlist` | `on-miss` | 不在白名单时提示审批 |
| `allowlist` | `always` | 每次都提示审批 |
| `full` | 任意 | 全部允许（忽略 ask） |

### 节点执行特殊安全约束

- 规范执行计划绑定：批准后的 argv/cwd/session 不可修改
- 脚本文件绑定：解释器执行时尝试绑定具体文件，文件变动后拒绝
- Shell Wrapper 的 env 限制：仅允许 TERM, LANG, LC_*, COLORTERM, NO_COLOR, FORCE_COLOR
- PATH 覆盖被拒绝，需通过节点服务环境配置

### Windows 节点安全

- allowlist 模式下 cmd.exe /c 包装需要额外审批
- Shell wrapper 不允许绕过 allowlist

## 沙箱

### 沙箱模式

```yaml
gateway:
  sandbox:
    mode: "off"        # 无沙箱
    # mode: "nonet"    # 无网络访问
    # mode: "strict"   # 严格文件系统+网络隔离
```

### 工具策略 vs 沙箱 vs Elevated

| 维度 | 控制粒度 | 生效范围 |
|------|---------|---------|
| Tool Policy | 工具级 | 全局/agent 配置 |
| Sandbox | 系统级 | 运行时环境 |
| Elevated | 会话级 | 当前会话 |

三者关系：Tool Policy ⊆ Sandbox ⊆ Elevated。设置 Elevated 为 `full` 会跳过比它更严格的层。

## 网络安全

### 推荐部署拓扑

```
Internet → Reverse Proxy (Nginx/Tailscale) → Gateway (127.0.0.1:18789)
                                                ↓
                                          Node (loopback)
```

### TLS

```yaml
gateway:
  tls:
    enabled: true
    cert: "/path/to/cert.pem"
    key: "/path/to/key.pem"
```

客户端可 pin 证书指纹：

```bash
openclaw node run --tls --tls-fingerprint "SHA256:..."
```

### Tailscale

`gateway.auth.allowTailscale: true` 启用 Tailscale Serve 集成，从请求头获取身份。

## 安全最佳实践

### 生产部署
1. ✅ 使用 `token` 认证模式，token 通过环境变量注入
2. ✅ Gateway 绑定 `loopback`，使用反向代理对外暴露
3. ✅ 启用 `trusted-proxy` 认证模式（如有反向代理）
4. ✅ 所有 API key 使用 SecretRef 管理
5. ✅ 定期审计设备配对：`openclaw devices list`
6. ✅ 设置 `commands.config: false` 禁止通过聊天修改配置
7. ✅ 启用 `allowFrom` 白名单限制命令使用者
8. ✅ `commands.ownerAllowFrom` 限制所有者命令

### 安全红线
- ❌ 不要在生产环境使用 `gateway.auth.mode: "none"`
- ❌ 不要在公网暴露 Gateway 直连端口
- ❌ 不要在 `allowFrom` 中使用通配符（除非明确需要）
- ❌ 不要禁用设备认证（`dangerouslyDisableDeviceAuth`）
- ❌ 不要在配置中硬编码凭证（使用 SecretRef）

### 审计命令

```bash
# 安全审计
openclaw doctor                    # 配置完整性
openclaw devices list              # 配对设备审计
openclaw secrets audit             # 凭证审计
openclaw approvals get             # 执行策略审计
openclaw gateway status            # 网关状态
```

## 消息安全

### Webhook Secret

Cron webhook 交付使用 HMAC 签名验证：

```yaml
cron:
  webhookToken: "${CRON_WEBHOOK_TOKEN}"
```

### 私人信息保护

- MEMORY.md 仅主会话加载，不泄露到群聊
- System prompt 中的敏感信息通过 SecretRef 隐藏
- 日志和诊断输出自动过滤 token 和密钥
- Chat history RPC 自动清洗工具调用 payload
