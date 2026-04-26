# 会话与记忆系统

## Session 系统

### Session Key 命名

```
main                                          # DM 主会话
agent:<agentId>:discord:user:<userId>         # Discord DM
agent:<agentId>:discord:thread:<threadId>     # Discord 线程
agent:<agentId>:telegram:user:<userId>        # Telegram 私聊
telegram:slash:<userId>                       # Telegram 斜杠命令
agent:<agentId>:slack:slash:<userId>          # Slack 斜杠命令
agent:<agentId>:webchat:<sessionId>           # WebChat
```

### 会话生命周期

1. **创建**：收到新消息时自动创建
2. **活跃**：消息处理中
3. **空闲**：无新消息
4. **过期**：超过 `max-age` 或 `idle` 配置后自动清理
5. **压缩**：通过 `/compact` 或自动 pruning 缩减上下文

### 会话命令

```bash
# 聊天命令
/new [model]                  # 新建会话
/reset soft [message]         # 软重置（保留当前 transcript）
/compact [instructions]       # 压缩上下文
/stop                         # 中止运行
/export-session [path]        # 导出会话为 HTML

# 会话查询
/session idle <duration|off>  # 线程绑定的闲置超时
/session max-age <duration|off> # 线程绑定最大生存期

# 状态
/status                       # 查看当前会话状态
/context [list|detail|json]   # 上下文诊断
/tools                        # 运行时工具清单
```

### 会话压缩 (Compaction)

`/compact [instructions]` 流程：
1. 压缩工具将历史消息转为摘要
2. 保留上一条完整助手回复
3. 可选的自定义压缩指令
4. 新上下文 = 摘要 + 保留消息 + 新消息

### 上下文修剪 (Pruning)

```yaml
agents:
  defaults:
    contextPruning:
      mode: "cache-ttl"     # 基于缓存 TTL 修剪
      ttl: "1h"             # 超过 1h 的工具结果会被修剪
```

目的：防止缓存过期后重新发送过大的历史上下文。

### 会话使用

```bash
# 查看会话
openclaw sessions list
openclaw sessions history <sessionKey>

# 通过 RPC 管理
sessions.create / sessions.delete / sessions.compact
sessions.patch  # 更新 session metadata/overrides
```

## 记忆系统

### 记忆层次

```
MEMORY.md          ← 长期记忆（手动整理）
    ↑
memory/YYYY-MM-DD.md  ← 每日记录（原始日志）
    ↑
DREAMS.md          ← 离线反思（需要 dreaming 启用）
```

### 工作区文件

| 文件 | 用途 | 加载时机 | 适合放什么 |
|------|------|----------|-----------|
| `BOOTSTRAP.md` | 首次初始化向导 | 首次运行后删除 | 初始化流程 |
| `AGENTS.md` | Agent 行为准则 | 每次会话 | 工作流规则、边界 |
| `SOUL.md` | Agent 个性定义 | 每次会话 | 语气、风格、态度 |
| `USER.md` | 用户信息 | 每次会话 | 用户名、偏好、时区 |
| `IDENTITY.md` | Agent 身份 | 每次会话 | 名称、头像、emoji |
| `TOOLS.md` | 环境配置 | 每次会话 | 摄像头名、SSH 别名、语音偏好 |
| `MEMORY.md` | 长期记忆 | **仅主会话** | 重要事件、决策、教训 |
| `HEARTBEAT.md` | 心跳任务 | 每次会话 | 定期检查项列表 |

### 记忆写入时机

- **每日记录**：重要对话后及时写入 `memory/YYYY-MM-DD.md`
- **长期记忆**：定期（每几天）回溯每日记录，提炼到 `MEMORY.md`
- **工具配置**：发现新的环境信息时更新 `TOOLS.md`

### 记忆规则

1. **Text > Brain**：想记住的必须写入文件，不要靠"心里记"
2. **MEMORY.md 隔离**：仅在主会话加载，不在群聊/分享会话中暴露
3. **守密**：不在记忆文件中存储密码/token/密钥
4. **Heartbeat 维护**：利用心跳时间整理和更新记忆文件

### Dreaming 梦境

```yaml
# 启用 dreaming
/dreaming on

# 配置
agents:
  defaults:
    dreaming:
      enabled: true
      prompt: "Reflect on today's conversations"
```

Dreaming 让 agent 在空闲时进行离线反思，生成 `DREAMS.md`。

## 上下文组装详解

### 系统提示构成

```
┌────────────────────────────────────┐
│  1. 核心系统指令                    │  ← 缓存边界上方（稳定前缀）
│     - AGENTS.md 行为准则            │
│     - SOUL.md 个性定义              │
│     - 安全规则                      │
├────────────────────────────────────┤
│  2. 身份上下文                      │
│     - IDENTITY.md                  │
│     - USER.md                      │
├────────────────────────────────────┤
│  3. 工具定义（确定性排序）           │
│     - Core 工具                    │
│     - Plugin 工具                  │
│     - Channel 工具                 │
├────────────────────────────────────┤
│  4. 技能元数据                      │
│     - 可用技能列表                  │
├────────────────────────────────────┤
│  5. 项目上下文                      │
│     - AGENTS.md (workspace)        │
│     - TOOLS.md                     │
│     - MEMORY.md (仅主会话)         │
│     - 其他工作区文件                │
├────────────────────────────────────┤
│  ──── 缓存边界 (cache boundary) ────│
├────────────────────────────────────┤
│  6. 动态上下文                      │  ← 缓存边界下方（可变后缀）
│     - HEARTBEAT.md                 │
│     - 运行时时间戳                  │
│     - 动态技能上下文                │
├────────────────────────────────────┤
│  7. 对话历史                        │
│     - 最近 N 轮对话                 │
│     - 工具调用和结果                │
└────────────────────────────────────┘
```

### 为什么这样设计

- **缓存效率**：稳定前缀在多次对话间保持字节级一致，最大化 prompt cache 命中
- **动态性**：心跳文件和运行时信息放在缓存边界下方，更新时不影响缓存
- **安全性**：MEMORY.md 仅在主会话加载，不泄露到群聊

### 上下文诊断

```bash
# 查看上下文组装详情
/context
/context list         # 列出上下文片段
/context detail       # 详细内容
/context json         # JSON 格式输出
```

## 多 Agent 会话管理

### Agent Binding

```yaml
agents:
  list:
    - id: "research"
      default: true
    - id: "code-review"
    - id: "alerts"
```

### 会话- Agent 映射

一个 session 绑定一个 agent。可以通过以下方式切换：
- `/model` 切换当前会话的模型
- `/new` 创建新会话（可指定模型）
- Thread binding 可以绑定到不同的 agent session

### 子 Agent 会话

通过 `sessions_spawn` 创建的子 agent 拥有独立的隔离会话：
- 自动继承父工作区
- 可覆盖模型和 thinking level
- 完成后自动清理或保持

## API 用量和成本追踪

### 查看用量

```bash
# 状态中的用量信息
/status

# 调整 per-response 用量 footer
/usage off         # 隐藏
/usage tokens      # 仅 tokens
/usage full        # tokens + cost
/usage cost        # 打印本地成本摘要

# CLI
openclaw usage status
```

### Provider 用量

`/status` 会显示当前模型提供者的用量窗口（如 "Claude 80% left"）。
不同提供者的用量窗口和限额由 provider 规范化。
