# 节点管理详解

## 节点概念

节点 (Node) 是连接到 Gateway 的配套设备，作为**能力宿主**暴露各种设备能力。节点不是 Gateway，不运行网关服务。

## 节点类型

| 类型 | 平台 | 能力 | 连接方式 |
|------|------|------|----------|
| **移动节点** | iOS/Android | Camera, Screen, Location, Notifications, Canvas | 移动 App WebSocket |
| **macOS 节点** | macOS | Canvas, Camera, System Run, Notifications | Menubar App WebSocket |
| **无头节点** | Linux/Windows/macOS | System Run, System Which | CLI WebSocket |

## 配对流程

1. 节点启动并连接到 Gateway
2. 节点发送 `connect` 请求，声明设备身份
3. Gateway 创建配对请求
4. 操作员批准配对
5. Gateway 颁发设备 token

### CLI 命令

```bash
# 查看待配对设备
openclaw devices list

# 批准/拒绝配对
openclaw devices approve <requestId>
openclaw devices reject <requestId>

# 查看已配对节点
openclaw nodes status
openclaw nodes describe --node <id|name|ip>
```

### 审批 Scope 分类

- 无命令请求：`operator.pairing`
- 非 exec 节点命令：`operator.pairing` + `operator.write`
- 含 `system.run` / `system.which`：`operator.pairing` + `operator.admin`

## 无头节点配置

### 启动节点（前台）

```bash
openclaw node run \
  --host <gateway-host> \
  --port 18789 \
  --display-name "Build Node"
```

### 启动节点（服务）

```bash
openclaw node install \
  --host <gateway-host> \
  --port 18789 \
  --display-name "Build Node"

openclaw node start
openclaw node restart
```

### 远程 Gateway 连接（SSH 隧道）

当 Gateway 绑定到 loopback 时：

```bash
# 终端 A：SSH 隧道
ssh -N -L 18790:127.0.0.1:18789 user@gateway-host

# 终端 B：通过隧道连接
export OPENCLAW_GATEWAY_TOKEN="<token>"
openclaw node run --host 127.0.0.1 --port 18790 --display-name "Remote Node"
```

### 环境变量认证

优先级：
1. `OPENCLAW_GATEWAY_TOKEN` / `OPENCLAW_GATEWAY_PASSWORD` 环境变量
2. 配置文件中的 `gateway.auth.token` / `gateway.auth.password`

### Node 配置文件

节点信息存储在 `~/.openclaw/node.json`：
- node id
- token
- display name
- gateway connection info

## 节点命令

### 拍照 (Camera)

```bash
# 列出摄像头
openclaw nodes camera list --node <id|name>

# 拍照 (jpg)
openclaw nodes camera snap --node <id|name>                  # 双面
openclaw nodes camera snap --node <id|name> --facing front   # 前置
openclaw nodes camera snap --node <id|name> --facing back    # 后置

# 录像 (mp4, ≤60s)
openclaw nodes camera clip --node <id|name> --duration 10s
openclaw nodes camera clip --node <id|name> --duration 3000  # 毫秒
openclaw nodes camera clip --node <id|name> --no-audio       # 静音
```

### 屏幕录制 (Screen Record)

```bash
openclaw nodes screen record --node <id|name> --duration 10s --fps 10
openclaw nodes screen record --node <id|name> --duration 10s --fps 10 --no-audio
openclaw nodes screen record --node <id|name> --screen 1     # 多显示器选择
```

限制：`≤ 60s`

### Canvas 画布

```bash
# 展示 URL 或本地文件
openclaw nodes canvas present --node <id|name> --target https://example.com
openclaw nodes canvas present --node <id|name> --target /path/to/file.html

# 隐藏
openclaw nodes canvas hide --node <id|name>

# 导航
openclaw nodes canvas navigate https://example.com --node <id|name>

# 执行 JS
openclaw nodes canvas eval --node <id|name> --js "document.title"

# 截图
openclaw nodes canvas snapshot --node <id|name> --format png
openclaw nodes canvas snapshot --node <id|name> --format jpg --max-width 1200 --quality 0.9
```

### A2UI (Canvas 内嵌 UI)

```bash
openclaw nodes canvas a2ui push --node <id|name> --text "Hello"
openclaw nodes canvas a2ui push --node <id|name> --jsonl ./payload.jsonl
openclaw nodes canvas a2ui reset --node <id|name>
```

注意：仅支持 A2UI v0.8 JSONL（v0.9 被拒绝）。

### 定位 (Location)

```bash
openclaw nodes location get --node <id|name>
openclaw nodes location get --node <id|name> --accuracy precise --max-age 15000 --location-timeout 10000
```

返回：lat, lon, accuracy (meters), timestamp

### 通知 (Notification)

```bash
openclaw nodes notify --node <id|name> \
  --title "Ping" \
  --body "Gateway is ready" \
  --priority active \
  --delivery system
```

Priority: `passive` | `active` | `timeSensitive`
Delivery: `system` | `overlay` | `auto`

### 系统命令执行 (System Run)

通过 exec 工具使用 `host=node`：

```yaml
exec:
  command: "ls -la"
  host: "node"
  node: "build-node"  # 可选：指定节点
  security: "allowlist"
```

不通过 nodes invoke 直接调用 system.run（由 exec 路径处理）。

### 设备信息 (Android)

```bash
openclaw nodes invoke --node <id|name> --command device.status --params '{}'
openclaw nodes invoke --node <id|name> --command device.info --params '{}'
openclaw nodes invoke --node <id|name> --command device.permissions --params '{}'
openclaw nodes invoke --node <id|name> --command device.health --params '{}'
```

### 通知列表 (Android)

```bash
openclaw nodes invoke --node <id|name> --command notifications.list --params '{}'
```

### 照片 (Android)

```bash
openclaw nodes invoke --node <id|name> --command photos.latest --params '{"limit":1}'
```

### 短信 (Android)

```bash
openclaw nodes invoke --node <id|name> --command sms.send --params '{"to":"+15555550123","message":"Hello"}'
```

需要：SMS 权限 + 电话功能

## Exec 节点绑定

### 全局默认节点

```bash
openclaw config set tools.exec.node "node-id-or-name"
```

### Per-Agent 覆盖

```bash
openclaw config set agents.list[0].tools.exec.node "node-id-or-name"
```

### 解除绑定

```bash
openclaw config unset tools.exec.node
```

## 节点安全

### 执行审批

节点执行审批在节点本地执行，文件位于 `~/.openclaw/exec-approvals.json`。

```bash
# 查看节点审批策略
openclaw approvals get --node <id|name>
openclaw exec-policy show --node <id|name>

# 添加节点白名单
openclaw approvals allowlist add --node <id|name> "/usr/bin/git"
openclaw approvals allowlist add --node <id|name> "/usr/bin/uname"
```

### 前/后台状态

`canvas.*` 和 `camera.*` 命令需要节点处于**前台**状态。后台调用返回 `NODE_BACKGROUND_UNAVAILABLE`。

### 手机权限管理

Android 节点：
- `arm` / `disarm` 命令临时启用高风险节点命令
- 权限提示在设备端弹出
- 权限被拒绝时返回 `*_PERMISSION_REQUIRED`

```bash
/phone status
/phone arm camera 10m        # 临时启用摄像头 10 分钟
/phone arm screen            # 临时启用屏幕录制
/phone arm writes            # 临时启用写入操作
/phone arm all               # 全部启用
/phone disarm                # 解除
```

## 故障排查

### 节点不显示

```bash
# 检查 Gateway 状态
openclaw nodes status

# 检查待配对设备
openclaw devices list

# 在节点机器上检查
openclaw node run --host <gateway-host> --port 18789  # 前台运行看日志
```

### 命令被拒绝

- 检查是否在 allowlist 中
- 检查是否有 `system.run` 权限（需要 `operator.admin`）
- 检查节点权限图和 allowCommands 配置

### 节点连接失败

- 确认 Gateway 端口开放
- 确认认证 token/password 正确
- Loopback 绑定时需要 SSH 隧道（远程节点）
- TLS 指纹 pinning 配置一致
