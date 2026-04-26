# CLI 命令完整参考

## 网关管理

```bash
# 状态和控制
openclaw gateway status              # Gateway 状态
openclaw gateway start               # 启动
openclaw gateway stop                # 停止
openclaw gateway restart             # 重启

# 日志
openclaw gateway logs                # 查看日志
openclaw gateway logs --tail 100     # 最近 100 行
openclaw gateway logs --follow       # 实时跟踪

# 诊断
openclaw doctor                      # 配置检查
openclaw --version                   # 版本信息
```

## 配置管理

```bash
# 读取配置
openclaw config get <dot.path>             # 获取配置项
openclaw config get agents.defaults.model  # 示例

# 修改配置
openclaw config set <dot.path>=<value>     # 设置
openclaw config set tools.exec.security allowlist

# 删除配置
openclaw config unset <dot.path>

# 查看完整配置
openclaw config show                        # 当前有效配置
openclaw config schema                      # 配置结构定义
openclaw config schema <path>               # 路径级 schema
```

## 会话管理

```bash
# 列出会话
openclaw sessions list
openclaw sessions list --limit 20

# 查看会话历史
openclaw sessions history <sessionKey>
openclaw sessions history main --limit 50

# 导出会话
openclaw sessions export <sessionKey> --format html --output session.html
```

## 节点管理

```bash
# 节点状态
openclaw nodes status
openclaw nodes describe --node <id|name|ip>

# 设备配对
openclaw devices list
openclaw devices approve <requestId>
openclaw devices reject <requestId>
openclaw devices remove <deviceId>

# 节点重命名
openclaw nodes rename --node <id|name> --name "My Node"

# 节点操作
openclaw nodes camera snap --node <id>           # 拍照
openclaw nodes camera clip --node <id> --duration 10s  # 录像
openclaw nodes screen record --node <id> --duration 10s # 屏幕录制
openclaw nodes canvas snapshot --node <id>       # Canvas 截图
openclaw nodes location get --node <id>          # 定位

# 节点通知
openclaw nodes notify --node <id> --title "Title" --body "Body"

# 节点宿主
openclaw node run --host <gateway-host> --port 18789
openclaw node install --host <gateway-host> --port 18789
openclaw node start
openclaw node restart
```

## 技能管理

```bash
# 列出技能
openclaw skills list

# 搜索 ClawHub
openclaw skills search <query>

# 查看技能详情
openclaw skills detail <slug>

# 安装技能
openclaw skills install <slug>           # 从 ClawHub
openclaw skills install /path/to/skill   # 从本地路径

# 更新技能
openclaw skills update <slug>
openclaw skills update --all             # 全部更新
```

## Cron 定时任务

```bash
# Cron 状态和管理
openclaw cron status
openclaw cron list
openclaw cron list --includeDisabled

# 添加 Cron
openclaw cron add '{
  "name": "daily-report",
  "schedule": {"kind": "cron", "expr": "0 9 * * *", "tz": "Asia/Shanghai"},
  "payload": {"kind": "agentTurn", "message": "Generate daily report"},
  "delivery": {"mode": "announce"}
}'

# 修改 Cron
openclaw cron update <jobId> '{"enabled": false}'

# 删除 Cron
openclaw cron remove <jobId>

# 立即运行
openclaw cron run <jobId>

# 查看运行历史
openclaw cron runs <jobId>
```

## 执行审批管理

```bash
# 查看审批策略
openclaw approvals get
openclaw approvals get --node <id>

# 设置审批策略
openclaw exec-policy set --security allowlist --ask on-miss
openclaw exec-policy preset

# 查看本地策略
openclaw exec-policy show

# 白名单管理
openclaw approvals allowlist add "/usr/bin/git"
openclaw approvals allowlist add --node <id> "/usr/bin/python3"
openclaw approvals allowlist remove "/usr/bin/git"
openclaw approvals allowlist list

# 待审批列表
openclaw approvals list
# 审批执行
openclaw approvals approve <id>
openclaw approvals deny <id>
```

## 凭证管理 (Secrets)

```bash
# 配置凭证
openclaw secrets configure

# 应用凭证
openclaw secrets apply

# 审计凭证
openclaw secrets audit
openclaw secrets audit --verbose
```

## 插件管理

```bash
# 列出插件
openclaw plugins list

# 安装插件
openclaw plugins install <pkg>
openclaw plugins install /path/to/plugin
openclaw plugins install clawhub:<pkg>
```

## Agent 管理

```bash
# 列出 Agent
openclaw agents list

# 创建 Agent
openclaw agents create <id> --model "deepseek/deepseek-chat"

# 更新 Agent
openclaw agents update <id> --model "anthropic/claude-sonnet-4-6"

# 删除 Agent
openclaw agents delete <id>
```

## 子 Agent / ACP 管理

```bash
# 子 Agent
openclaw subagents list
openclaw subagents kill <id|#>

# ACP session
openclaw acp sessions
openclaw acp status <sessionId>
```

## 渠道管理

```bash
# 查看渠道状态
openclaw channels status

# 登出渠道（清除状态）
openclaw channels logout <channel>

# 测试推送
openclaw push test <nodeId>
```

## TTS 管理

```bash
# TTS 状态
openclaw tts status
openclaw tts providers

# 切换 TTS 提供者
openclaw tts setProvider elevenlabs

# 测试 TTS
openclaw tts convert "Hello world"
```

## 模型管理

```bash
# 列出模型
openclaw models list
openclaw models list --provider deepseek

# 查看用量
openclaw usage status
openclaw usage cost --from 2026-01-01 --to 2026-01-31
```

## 诊断和调试

```bash
# 综合诊断
openclaw doctor

# 所有诊断命令
openclaw doctor --all

# 修复已知问题
openclaw doctor --fix

# 诊断记忆
openclaw doctor memory

# 状态诊断
openclaw diagnostics
```

## 聊天中可用命令速查

### 指令 (Directives)
```
/model [name|#|status]     # 模型切换
/think <level>             # 思考级别 (off/minimal/low/medium/high)
/verbose on|off|full       # 详细输出
/fast on|off               # 快速模式
/reasoning on|off|stream   # 推理可见性
/elevated on|off|ask|full  # 权限提升
/queue <mode>              # 队列模式 (steer/interrupt/followup/collect)
/exec host=<host> ...      # 执行参数
```

### 会话控制
```
/new [model]               # 新建会话
/compact [instructions]    # 压缩上下文
/reset soft [message]      # 软重置
/stop                      # 中止运行
/session idle <dur>        # 线程闲置超时
```

### 信息查询
```
/status                    # 运行状态
/tools [compact|verbose]   # 工具清单
/context [list|detail]     # 上下文诊断
/whoami | /id              # 发送者 ID
/usage off|tokens|full     # 用量控制
/commands                  # 命令列表
/help                      # 帮助
```

### Owner-Only (需要 commands.config/mcp/plugins/debug 启用)
```
/config show|get|set|unset
/mcp show|set|unset
/plugins list|show|enable|disable
/debug show|set|unset|reset
/restart
/allowlist list|add|remove
```

### 子 Agent & ACP
```
/subagents list|kill|log|steer|spawn
/acp spawn|cancel|close|status|set|model
/focus <target>
/unfocus
/btw <question>
```

### 其他
```
/skill <name> [input]     # 运行技能
/tts on|off|status         # TTS 控制
/vc join|leave|status      # Discord 语音 (仅 Discord)
/approve <id> <decision>   # 审批执行
/dreaming on|off           # 梦境开关
```

## 批量操作示例

```bash
# 导出所有会话
for s in $(openclaw sessions list --json | jq -r '.[].key'); do
  openclaw sessions export "$s" --format html --output "exports/$s.html"
done

# 批量添加 allowlist
for cmd in git python3 node npm; do
  openclaw approvals allowlist add "/usr/bin/$cmd"
done

# 查看最近 24h 的 cron 运行历史
openclaw cron runs <jobId> --since 24h
```
