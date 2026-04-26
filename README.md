# OpenClaw 全能文档助手 (openclaw-docs)

> 把整本 OpenClaw 官方文档封装为一个可即时查询的 AI 技能文件。当 Agent 需要配置、诊断、扩展或理解 OpenClaw 的任何模块时，自动加载对应的专业知识。

[![Skill](https://img.shields.io/badge/OpenClaw-Skill-blue)](https://openclaw.ai)
[![Version](https://img.shields.io/badge/version-1.0.0-green)]()
[![Language](https://img.shields.io/badge/语言-中文-red)]()

---

## 📖 这是什么？

这是一个 **OpenClaw Skill**——一份结构化的知识库文件，专为 OpenClaw AI Agent 设计。它浓缩了 OpenClaw 官方文档（547 个文件）的全部核心内容，涵盖：

- 🏗️ **架构**：Gateway WebSocket 协议、Agent Loop、Session 路由、多 Agent 系统
- ⚙️ **配置**：openclaw.json 完整参数参考和配置模板
- 🔧 **工具**：全部内置工具的用法、安全策略、执行审批机制
- 🤖 **自动化**：Cron、Heartbeat、Hooks、TaskFlow、Webhook
- 💬 **渠道**：18 个消息渠道的配置模板（Discord/Telegram/Slack/WhatsApp 等）
- 🔒 **安全**：认证体系、设备配对、SecretRef 凭证管理、沙箱
- 📱 **节点**：iOS/Android/macOS/无头节点的配对和操作
- 💾 **会话**：记忆系统、上下文组装、Prompt Caching
- 📟 **CLI**：完整命令行和聊天命令参考

---

## 🚀 安装方法

### 方法一：克隆到工作区 skills 目录（推荐）

```bash
# 进入你的 OpenClaw agent 工作区
cd ~/.openclaw/workspace-main

# 创建 skills 目录（如果不存在）
mkdir -p skills

# 克隆本仓库
cd skills
git clone https://github.com/ErenYegar/openclaw-skill.git openclaw-docs
```

克隆完成后重启 Gateway 或等待 Agent 下次加载技能列表即可生效。

### 方法二：直接下载

```bash
cd ~/.openclaw/workspace-main/skills
wget https://github.com/ErenYegar/openclaw-skill/archive/refs/heads/main.zip
unzip main.zip
mv openclaw-skill-main openclaw-docs
rm main.zip
```

### 方法三：手动复制

1. 下载本仓库的所有文件
2. 放入 `~/.openclaw/workspace-main/skills/openclaw-docs/` 目录
3. 确保 `SKILL.md` 在 `openclaw-docs/` 根目录下

---

## 🎯 如何使用

技能安装后，**无需手动调用**。当你在与 OpenClaw 对话时提到相关话题，Agent 会自动加载此技能：

```
你: "怎么配置 Telegram 渠道？"
Agent: [自动加载 openclaw-docs 技能] → 给出完整配置说明

你: "exec 工具的安全策略怎么设置？"
Agent: [自动加载] → 解释三层防护和配置参数

你: "帮我写一个每早9点的定时任务"
Agent: [自动加载] → 提供 Cron job 配置模板
```

也可以主动指定使用该技能：

```
/skill openclaw-docs 如何配置 prompt caching
```

---

## 📂 文件结构

```
openclaw-docs/
├── SKILL.md                # 主技能文件 — AI Agent 首先读取这个
│                            #   包含所有主题的概览和快速参考
│
└── references/             # 深度参考文件 — 按需深入阅读
    ├── architecture.md     # 架构详解（Gateway 协议、Agent Loop）
    ├── configuration.md    # 配置参数完整参考
    ├── tools.md            # 工具系统详解
    ├── automation.md       # 自动化机制
    ├── channels.md         # 渠道配置
    ├── security.md         # 安全模型
    ├── sessions.md         # 会话与记忆系统
    ├── nodes.md            # 节点管理
    └── cli.md              # CLI 命令参考
```

> **设计原则**：渐进式披露 —— SKILL.md 提供概览，references/ 提供细节。Agent 先读主文件，需要时再深入子文件。

---

## 🔄 更新

```bash
cd ~/.openclaw/workspace-main/skills/openclaw-docs
git pull
```

更新后重启 Gateway 或等待技能列表自动刷新。

---

## 📝 贡献

欢迎提交 PR 改进文档内容或覆盖更多 OpenClaw 功能模块。

---

## ⚠️ 注意事项

- 此技能内容基于 OpenClaw 官方文档编写，随版本更新可能存在差异
- 技能文件为 AI Agent 设计，人类阅读建议直接查阅 [OpenClaw 官方文档](https://docs.openclaw.ai)
- 所有配置示例中的凭证请使用 SecretRef 环境变量替代，切勿硬编码

---

## 📄 许可

MIT License
