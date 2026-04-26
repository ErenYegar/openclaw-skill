# 自动化系统

## Cron 定时任务

### 调度类型

| 类型 | 配置 | 说明 |
|------|------|------|
| `at` | `{ kind: "at", at: "2026-01-01T09:00:00+08:00" }` | 一次性定时 |
| `every` | `{ kind: "every", everyMs: 3600000 }` | 固定间隔 |
| `cron` | `{ kind: "cron", expr: "0 9 * * 1-5", tz: "Asia/Shanghai" }` | Cron 表达式 |

### Payload 类型

```yaml
# systemEvent - 注入系统事件到会话
payload:
  kind: "systemEvent"
  text: "检查每日报告"
  # 仅 main session: sessionTarget: "main"

# agentTurn - 触发 agent 运行（推荐用于独立任务）
payload:
  kind: "agentTurn"
  message: "生成今日摘要"
  model: "deepseek/deepseek-chat"  # 可选覆盖模型
  thinking: "low"                   # 可选思考级别
  timeoutSeconds: 120               # 可选超时
```

### Session Target

| 目标 | 说明 |
|------|------|
| `"main"` | 注入主会话（仅 systemEvent） |
| `"isolated"` | 隔离会话（仅 agentTurn） |
| `"current"` | 绑定到创建 cron 的当前会话 |
| `"session:<id>"` | 指定持久会话 |

### Delivery

```yaml
delivery:
  mode: "announce"       # none | announce | webhook
  channel: "telegram"    # 可选：投递渠道
  to: "@username"       # 可选：投递对象
  bestEffort: false      # 可选：尽力投递

# Webhook 模式
delivery:
  mode: "webhook"
  to: "https://example.com/webhook"
```

### Cron 命令

```bash
openclaw cron status
openclaw cron list
openclaw cron add '{"schedule":{"kind":"cron","expr":"0 9 * * *"},"payload":{"kind":"agentTurn","message":"morning"}}'
openclaw cron update <jobId> '{"enabled":false}'
openclaw cron remove <jobId>
openclaw cron run <jobId>          # 立即运行
openclaw cron runs <jobId>         # 查看运行历史
```

### 失败告警

```yaml
failureAlert:
  after: 3              # 连续失败次数后告警
  channel: "telegram"
  to: "@admin"
  cooldownMs: 3600000   # 告警冷却时间
```

## Heartbeat 心跳

### 机制

Gateway 按配置的间隔向 agent session 发送心跳 poll 消息。Agent 响应时执行 HEARTBEAT.md 中定义的任务。

### 配置

```yaml
agents:
  defaults:
    heartbeat:
      every: "30m"
      prompt: "Check for pending tasks"
  list:
    - id: "research"
      heartbeat:
        every: "55m"
```

### Heartbeat vs Cron 对比

| 场景 | 使用 Heartbeat | 使用 Cron |
|------|---------------|-----------|
| 批量检查多个事项 | ✅ 合并到一个心跳 | ❌ 需要多个 Cron |
| 需要上下文连续性 | ✅ 使用会话上下文 | ❌ 独立运行 |
| 精确时间要求 | ❌ 间隔可漂移 | ✅ 精确到秒 |
| 一次性提醒 | ❌ | ✅ `at` 类型 |
| 独立任务 | ❌ | ✅ 隔离运行 |
| 减少 API 调用 | ✅ 合并检查 | ❌ 多次调用 |

### HEARTBEAT.md 示例

```markdown
# 检查项
- [ ] 检查邮件 (最近 2h)
- [ ] 检查日历 (未来 24h)
- [ ] 检查天气 (如有外出)
```

## Hooks 钩子

### 生命周期钩子

Hooks 在特定生命周期事件触发时执行自定义脚本或操作：

- 会话创建/关闭
- 消息接收/发送
- Agent 运行开始/结束

### 配置

```yaml
hooks:
  enabled: true
  token: "${HOOKS_TOKEN}"         # webhook 验证 token
  mappings:
    - event: "session.created"
      action: "webhook"
      url: "https://example.com/hooks/session"
    - event: "message.received"
      action: "script"
      script: "/path/to/script.sh"
```

## TaskFlow 任务流

### 概念

TaskFlow 是持久化的多步骤任务编排系统，支持：

- **持久状态**：任务进度保存在磁盘
- **等待事件**：可等待外部事件再继续
- **子任务**：任务可拆分为多个子步骤
- **错误恢复**：失败重试和超时处理

### 使用场景

- 多步骤数据采集
- 需等待外部确认的工作流
- 长运行时间的批处理任务
- 涉及多轮交互的复杂流程

## Standing Orders 长期指令

### 概念

Standing Orders 是预定义的指令模板，在每次 agent 启动时自动注入，类似于 AI 的"标准操作程序"。启用后 agent 会将其作为行为准则。

### 配置

Standing Orders 通过 Control UI 或配置管理，作为 Agent 工作区的一部分。它们成为系统提示稳定前缀的一部分（位于缓存边界上方）。

## Webhook 外部回调

### 功能

接收来自外部服务的 HTTP POST 回调，转发为 agent 消息。

### 配置

```yaml
# 在渠道配置中启用
webhooks:
  enabled: true
  path: "/webhook"
  secret: "${WEBHOOK_SECRET}"    # 用于签名验证
```

支持自定义路由和载荷解析。

### 安全

- 签名验证（HMAC-SHA256）
- IP 白名单（可选）
- Rate limiting

## Tasks 系统

### 概念

Tasks 是后台任务管理系统，跟踪 agent 触发的异步工作（如 exec 后台命令、长时间运行的子任务）。

### 查看任务

```bash
openclaw tasks list
# 或聊天中
/tasks
```

### 任务状态

- `running` — 运行中
- `completed` — 已完成
- `failed` — 失败
- `canceled` — 已取消

### 轮询

```bash
# 查看 exec 后台任务
!poll [sessionId]
!stop [sessionId]
```

## 自动化最佳实践

### 推荐模式

1. **日常巡检**：使用 Heartbeat + HEARTBEAT.md，合并多项检查
2. **定时报告**：使用 Cron (agentTurn) + isolated session
3. **一次性提醒**：使用 Cron (at 类型) + systemEvent
4. **复杂工作流**：使用 TaskFlow 进行多步骤编排
5. **外部集成**：使用 Webhook 接收第三方服务回调
6. **系统事件响应**：使用 Hooks 监听生命周期事件

### 注意事项

- Cron 的 isolated 模式无法访问主会话上下文，需在 prompt 中提供足够信息
- Heartbeat 避免在深夜时段打扰用户（23:00-08:00）
- 频繁任务应合并为一个 Heartbeat 检查列表
- webhook 回调务必配置签名验证
