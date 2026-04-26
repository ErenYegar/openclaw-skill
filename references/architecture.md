# OpenClaw 架构详解

## 总体架构

OpenClaw 采用 **Gateway 中心化架构**：Gateway 是所有消息和事件的中枢，所有客户端（CLI、Web UI、移动节点、无头节点）通过 WebSocket 连接到 Gateway。

```
┌─────────────┐  ┌──────────┐  ┌───────────┐
│  CLI / API  │  │  Web UI  │  │  节点设备  │
│  (operator) │  │(operator)│  │  (node)   │
└──────┬──────┘  └────┬─────┘  └─────┬─────┘
       │              │              │
       └──────────────┼──────────────┘
                      │ WebSocket (端口 18789)
                 ┌────┴─────┐
                 │  Gateway  │
                 │  (核心)   │
                 └────┬─────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
   ┌────┴────┐  ┌────┴────┐  ┌────┴────┐
   │ Agent   │  │ Channel │  │  Cron   │
   │ Runtime │  │ Plugins │  │ Jobs    │
   └────┬────┘  └────┬────┘  └─────────┘
        │             │
   ┌────┴────┐  ┌────┴────┐
   │  LLM    │  │ Discord │
   │Provider │  │Telegram │
   │  API    │  │ 等渠道  │
   └─────────┘  └─────────┘
```

## Gateway WebSocket 协议

### 连接握手

1. 服务器发送 `connect.challenge` 事件，包含 `nonce` 和 `ts`
2. 客户端用设备私钥签名包含 nonce 的 payload（建议 v3 格式，绑定 platform + deviceFamily）
3. 客户端发送 `connect` 请求，包含：
   - `minProtocol` / `maxProtocol`（当前为 v3）
   - `client` 信息（id, version, platform, mode）
   - `role`：operator 或 node
   - `scopes`：operator 作用域列表
   - `auth`：token 或 password
   - `device`：设备身份（id, publicKey, signature, signedAt, nonce）
4. 服务器返回 `hello-ok`，包含 `server`, `features`, `snapshot`, `policy`, 以及设备 token（配对后）

### 帧类型

```typescript
// Request
{ type: "req", id: "uuid", method: "method.name", params: {...} }

// Response
{ type: "res", id: "uuid", ok: true, payload: {...} }
{ type: "res", id: "uuid", ok: false, error: { code, message, details } }

// Event (broadcast)
{ type: "event", event: "event.name", payload: {...}, seq: 42, stateVersion: 3 }
```

### 超时常量

| 参数 | 默认值 |
|------|--------|
| RPC 请求超时 | 30,000 ms |
| 连接挑战超时 | 10,000 ms |
| 初始重连退避 | 1,000 ms |
| 最大重连退避 | 30,000 ms |
| Tick 间隔（hello-ok 前） | 30,000 ms |
| 最大帧载荷 | 25 MB |

### Roles 和 Scopes

#### Operator 角色
- `operator.read` — 读取状态、会话、聊天历史
- `operator.write` — 写入配置、发送消息、创建会话
- `operator.admin` — 管理操作（config.*, update.*, wizard.*）
- `operator.approvals` — 批准执行请求
- `operator.pairing` — 管理设备配对
- `operator.talk.secrets` — 读取 TTS 配置（含 API key）

#### Node 角色
节点声明 `caps`（能力类别）、`commands`（命令白名单）和 `permissions`（细粒度开关）：
- Camera：`camera.snap`, `camera.clip`
- Canvas：`canvas.navigate`, `canvas.snapshot`, `canvas.eval`
- Screen：`screen.record`
- Location：`location.get`
- System：`system.run`, `system.which`

## Agent Loop 生命周期

### 处理流程

```
接收消息 → 队列管理 → 上下文组装 → LLM 调用 → 工具调用 → 回复交付
    │                      │            │           │
    └── 队列模式选择 ──────┘            │           │
         steer/interrupt/               │           │
         followup/collect               │           │
                               ┌────────┘           │
                               │ 系统提示组装        │
                               │ + AGENTS.md        │
                               │ + SOUL.md          │
                               │ + TOOLS.md         │
                               │ + 工具定义          │
                               │ + 记忆文件          │
                               └────────────────────┘
```

### 队列模式

| 模式 | 行为 |
|------|------|
| `steer` | 发送引导消息，继续当前运行（默认） |
| `interrupt` | 中断当前运行，发送新消息 |
| `followup` | 追加到等待队列 |
| `collect` | 收集消息，合并后一起发送 |
| `steer-backlog` | 引导 + 积压消息处理 |

### 上下文组装

系统提示分为三层：
1. **稳定前缀**（可缓存）：工具定义、技能元数据、工作区文件（AGENTS.md/SOUL.md 等）
2. **缓存边界**：内部标记，分隔可变内容
3. **可变后缀**：HEARTBEAT.md、运行时时间戳、动态上下文

## Session 系统

### Session Key 结构

```
main                                    # DM 主会话
agent:<agentId>:discord:thread:<id>     # Discord 线程会话
agent:<agentId>:telegram:user:<id>      # Telegram 用户会话
telegram:slash:<userId>                 # Telegram Slash Command 会话
```

### 会话路由

- 消息通过渠道进入 → Gateway 路由到对应 Session
- Session 有自己的上下文、模型覆盖、队列配置
- 线程绑定：Discord 线程 / Telegram 话题可绑定特定会话
- 会话过期：`/session idle` 和 `/session max-age` 控制绑定时长

### 会话压缩 (Compaction)

`/compact [instructions]` 触发上下文压缩：
- 保留上一条助手消息的完整文本
- 其他历史转换为摘要
- 可提供额外压缩指令

## 多 Agent 架构

### Agent 绑定

```yaml
agents:
  list:
    - id: "research"
      default: true
      model:
        primary: "anthropic/claude-opus-4-6"
    - id: "alerts"
      model:
        primary: "deepseek/deepseek-chat"
      heartbeat:
        every: "30m"
```

### 路由策略

- 按 sender/channel/thread 路由到不同 agent
- Per-agent 配置：模型、工具策略、心跳、上下文设置
- 子 agent 通过 `sessions_spawn` 或 `/subagents spawn` 创建
- ACP (Agent Communication Protocol) 支持外部编码 agent

### Agent 工作区

每个 agent 有独立工作区目录，包含：
- 配置模板：AGENTS.md, SOUL.md, USER.md, TOOLS.md, IDENTITY.md
- 记忆系统：MEMORY.md, memory/
- 技能：skills/ 目录下的技能文件夹
- 文件：agent 可访问的任意文件

## 系统提示结构

### 组装顺序

```
1. System instructions (SOUL.md, AGENTS.md)
2. Identity context (IDENTITY.md, USER.md)
3. Tool definitions (按字母序，确定性排序)
4. Skill metadata (available skills list)
5. Project context (workspace files)
6. Dynamic context (HEARTBEAT.md, timestamps)
7. Conversation history (最近 N 轮)
```

### 稳定性设计

- 系统提示前戳设计为"稳定前缀"，每次相同内容保持字节级一致
- 工具定义确定性排序
- 心跳文件放在缓存边界下方
- 工作区文件在心跳文件之前，确保心跳刷新不破坏缓存

## RPC 方法分类

### 系统与身份
- `health` — 网关健康快照
- `status` — 网关状态（admin scope 含敏感字段）
- `gateway.identity.get` — 网关设备身份
- `system-presence` — 已连接设备状态
- `system-event` — 注入系统事件

### 模型与用量
- `models.list` — 可用模型列表
- `usage.status` — 提供者用量窗口
- `usage.cost` — 聚合成本摘要

### 频道与登录
- `channels.status` — 频道状态
- `channels.logout` — 频道登出
- `web.login.start` — QR/Web 登录
- `push.test` — 测试 APNs 推送

### 消息与会话
- `send` — 直接发送消息
- `chat.send` — 聊天执行
- `chat.history` — 聊天历史（已清洗）
- `sessions.list/subscribe/preview/create/send`

### 自动化
- `cron.list/add/update/remove/run/runs`
- `wake` — 调度心跳唤醒

### 节点
- `node.list/describe/invoke`
- `node.pair.request/approve/reject`
- `device.pair.list/approve/reject`
- `device.token.rotate/revoke`

### 审批
- `exec.approval.request/get/list/resolve`
- `exec.approvals.get/set` — 网关审批策略
- `exec.approvals.node.get/set` — 节点审批策略

### 技能
- `skills.status/search/detail/install/update`
- `commands.list` — 命令清单
- `tools.catalog/effective` — 工具清单
