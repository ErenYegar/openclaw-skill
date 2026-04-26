# 工具系统详解

## 工具架构

工具分为三类：
1. **Core 工具**：OpenClaw 内置工具（exec, read, write, edit, browser, message 等）
2. **Plugin 工具**：通过插件系统注册的工具
3. **Channel 工具**：渠道特定的工具（如 Discord VC 控制）

## 工具安全模型

### 三层防护

```
┌─────────────────────────────────┐
│         Tool Policy             │  配置级：tools.exec.security / tools.browser.enabled
│  控制工具是否可用                │
├─────────────────────────────────┤
│         Sandbox                 │  运行时：文件系统/网络隔离
│  限制已启用工具的作用范围         │
├─────────────────────────────────┤
│         Elevated                │  会话级：/elevated 指令控制
│  会话级别的权限提升               │
└─────────────────────────────────┘
```

三者关系：Tool Policy 是最严格层，Sandbox 在中间，Elevated 是额外放松层。

### 有效性判定

工具的最终可用性由以下因素共同决定：
- `tools.<name>.enabled` 配置
- 当前 session 的 sender 权限
- agent/tool 策略覆盖
- plugin 是否已加载（对 plugin 工具）
- channel 是否已连接（对 channel 工具）

## Exec 工具

### 执行主机

| Host | 说明 | 安全策略位置 |
|------|------|-------------|
| `sandbox` | 隔离沙箱环境 | Gateway 进程内 |
| `gateway` | Gateway 宿主机 | Gateway 进程 |
| `node` | 远程节点宿主机 | 节点本地 |
| `auto` | 自动选择 | 默认 sandbox |

### 安全配置

```yaml
tools:
  exec:
    security: "allowlist"   # deny | allowlist | full
    ask: "on-miss"          # off | on-miss | always
    host: "sandbox"         # sandbox | gateway | node | auto
    node: "build-node"      # 可选：绑定节点
```

### 执行审批 (Exec Approvals)

审批文件 `~/.openclaw/exec-approvals.json` 结构：

```json
{
  "version": 1,
  "defaults": {
    "security": "allowlist",
    "ask": "on-miss",
    "askFallback": "deny",
    "autoAllowSkills": false
  },
  "agents": {
    "main": {
      "security": "allowlist",
      "ask": "on-miss",
      "allowlist": [
        {
          "id": "uuid",
          "pattern": "~/Projects/**/bin/rg",
          "lastUsedAt": 1737150000000
        }
      ]
    }
  }
}
```

### CLI 命令

```bash
# 查看审批策略
openclaw approvals get
openclaw approvals get --node <id>
openclaw exec-policy show

# 设置审批策略
openclaw exec-policy set --security allowlist --ask on-miss
openclaw exec-policy preset

# 白名单管理
openclaw approvals allowlist add "/usr/bin/git"
openclaw approvals allowlist remove "/usr/bin/git"
openclaw approvals allowlist add --node <id> "/usr/bin/uname"

# 审批交互
openclaw approvals list
openclaw approvals approve <id>
openclaw approvals deny <id>
```

### 执行审批流程

```
1. Agent 调用 exec 工具
2. Gateway 检查 security 策略
   - deny → 拒绝
   - full → 允许
   - allowlist → 检查白名单
3. 若不在白名单 → 检查 ask 策略
   - off → 拒绝
   - on-miss → 首次不在白名单提示审批
   - always → 总是提示审批
4. 审批通过 → 执行命令
5. 若选择 "allow always" → 添加到白名单
```

### 节点执行的特殊约束

- 需要 `systemRunPlan`（规范 argv/cwd/rawCommand）
- 批准后的执行使用存储的规范计划，不接受调用方修改
- Shell 脚本执行时尝试绑定具体文件，文件变动则拒绝执行
- Shell 包装器（bash/sh/zsh -c）的 env 限制为安全白名单

## Browser 工具

### 功能

- 导航、截图、DOM 快照、表单填充
- 支持 Playwright 的 aria-refs（`refs: "aria"` 获取稳定引用）
- 隔离浏览器（默认）或用户浏览器（`profile: "user"`）
- 支持远程节点浏览器

### 安全配置

```yaml
tools:
  browser:
    enabled: true
    profile: null          # null = 隔离浏览器, "user" = 用户浏览器
    target: "sandbox"      # sandbox | host | node
```

### 关键参数

| 参数 | 说明 |
|------|------|
| `action` | open/snapshot/screenshot/navigate/act/close 等 |
| `profile` | null（隔离）或 "user"（用户 Chrome） |
| `refs` | "role"（默认）或 "aria"（Playwright aria-refs） |
| `targetId` | 跨调用保持同一标签页 |
| `compact` | 压缩快照输出 |
| `interactive` | 交互式浏览模式 |

## 子 Agent 工具 (Subagents / sessions_spawn)

### 功能

- 生成独立的隔离会话执行子任务
- 支持 subagent 或 ACP runtime
- 可选 thread-bound persistent session

### 参数

```yaml
# sessions_spawn
task: "执行子任务的描述"
runtime: "subagent" | "acp"
agentId: "agent-id"         # ACP 模式需要
mode: "run" | "session"     # run=一次性, session=持久
thread: false               # Discord 线程模式
model: "deepseek/deepseek-chat"  # 覆盖模型
thinking: "low"
cleanup: "delete" | "keep"  # 完成后清理策略
sandbox: "inherit" | "require"
```

### 子 Agent 管理命令

```bash
# 在聊天中
/subagents list          # 列出子 agent
/subagents kill <id|#>   # 终止子 agent
/subagents steer <id> <msg>  # 引导子 agent
/subagents spawn <task>  # 创建子 agent

# CLI
openclaw subagents list
```

## Message / Session 工具

### message (send)

```yaml
action: "send"
channel: "discord"         # 渠道名
target: "user:123"         # 目标
message: "text"            # 消息内容
# 附件
media: "/path/to/file"
buffer: "base64..."
# 回复
replyTo: "message-id-123"
```

### sessions_send

向另一个可见会话发送消息：

```yaml
sessionKey: "agent:main:discord:thread:123"
message: "跨会话消息"
```

## Canvas / Nodes 工具

### canvas (画布控制)

```yaml
action: "present"          # present | hide | navigate | eval | snapshot
target: "https://example.com"
url: "https://example.com"
javaScript: "document.title"
# 截图
outputFormat: "png"
maxWidth: 1200
quality: 0.9
# A2UI
jsonl: '{"surfaceId":"main",...}'
```

### nodes (节点管理)

```yaml
action: "status"           # status | describe | camera_snap | screen_record | location_get | notify
node: "node-id"
facing: "front"            # 摄像头: front | back | both
duration: "10s"            # 录制时长
```

## 搜索工具

### web_fetch

```yaml
url: "https://example.com"
extractMode: "markdown"    # markdown | text
maxChars: 10000
```

### 配置搜索提供者

```yaml
tools:
  web:
    search:
      provider: "google"    # auto | google | brave | duckduckgo
      apiKey: "${SEARCH_API_KEY}"
```

## 多媒体工具

### image_generate

```yaml
prompt: "a cat in space"
count: 2
size: "1024x1024"
model: "openai/dall-e-3"
```

### video_generate

```yaml
prompt: "a drone flying over mountains"
durationSeconds: 5
aspectRatio: "16:9"
```

### music_generate

```yaml
prompt: "calm piano music"
durationSeconds: 60
instrumental: true
```

### tts (文字转语音)

```yaml
text: "Hello world"
channel: "telegram"  # 可选，影响输出格式
```

### pdf

```yaml
pdf: "/path/to/file.pdf"
prompt: "Summarize this document"
pages: "1-5"
```

## 工具目录查询

```bash
# CLI
openclaw tools list --agent main
# 或在聊天中
/tools            # 紧凑视图
/tools verbose    # 详细描述
```

`/tools` 返回的是运行时实际可用工具（考虑 session、channel、agent、权限等因素），不是静态目录。
