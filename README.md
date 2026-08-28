# 自动回复机器人 (Auto Reply Bot)

一个功能强大的自动回复程序，支持邮件、聊天、消息等多种场景的智能回复。

## 功能特性

✨ **多渠道支持**
- 📧 邮件自动回复（IMAP/SMTP）
- 💬 聊天应用（Discord、Slack、钉钉）
- 📱 社交媒体消息
- 🔗 HTTP Webhook

🤖 **智能回复**
- 关键词匹配回复
- 正则表达式规则
- 机器学习意图识别
- 随机回复选择

⚙️ **高级功能**
- 延迟回复设置
- 消息过滤和黑名单
- 自定义回复模板
- 详细的日志记录
- 数据库存储
- API 接口

## 快速开始

### 环境要求
- Python 3.8+ 或 Node.js 14+
- SQLite3（可选）
- 互联网连接

### Python 版本安装

\`\`\`bash
# 克隆项目
git clone https://github.com/jack11419/auto-reply-bot.git
cd auto-reply-bot

# 安装依赖
pip install -r requirements.txt

# 配置 config.json
cp config.example.json config.json
# 编辑 config.json，设置您的规则和参数

# 运行自动回复机器人
python auto_reply.py
\`\`\`

### Node.js 版本安装

\`\`\`bash
# 安装依赖
npm install

# 配置
cp config.example.json config.json

# 运行
node auto-reply.js
\`\`\`

## 配置文件示例

\`\`\`json
{
  "bot_name": "自动回复助手",
  "enabled": true,
  "log_level": "info",
  "database": "auto_reply.db",
  
  "channels": {
    "email": {
      "enabled": true,
      "imap_server": "imap.gmail.com",
      "smtp_server": "smtp.gmail.com",
      "email": "your-email@gmail.com",
      "password": "your-password",
      "check_interval": 60
    },
    "discord": {
      "enabled": false,
      "token": "your-discord-token"
    }
  },

  "rules": [
    {
      "name": "问候规则",
      "type": "keyword",
      "pattern": ["你好", "hello", "hi"],
      "reply": "你好！感谢您的消息。我会尽快回复您。",
      "enabled": true
    },
    {
      "name": "营业时间提示",
      "type": "keyword",
      "pattern": ["营业时间", "什么时候开门"],
      "reply": "我们的营业时间是周一至周五 9:00-18:00，周末休息。",
      "enabled": true
    },
    {
      "name": "多选回复",
      "type": "keyword",
      "pattern": ["谢谢", "谢谢你"],
      "replies": [
        "不客气！",
        "很高兴为您服务",
        "随时准备帮助您"
      ],
      "enabled": true
    }
  ],

  "filters": {
    "blacklist": ["spam", "广告"],
    "min_message_length": 1,
    "max_message_length": 10000,
    "ignore_duplicates": true,
    "duplicate_time_window": 300
  },

  "settings": {
    "auto_reply_delay": 2,
    "max_replies_per_hour": 100,
    "store_conversations": true,
    "enable_analytics": true
  }
}
\`\`\`

## 使用示例

### Python 基本使用

\`\`\`python
from auto_reply import AutoReplyBot, Rule

# 创建机器人实例
bot = AutoReplyBot("config.json")

# 添加规则
rule = Rule(
    name="客服问题",
    pattern=["账户", "登录", "支付"],
    reply="请联系我们的客服团队：support@example.com"
)
bot.add_rule(rule)

# 启动机器人
bot.start()
\`\`\`

### 处理传入消息

\`\`\`python
# 处理邮件
message = bot.receive_email()
response = bot.process_message(message)
bot.send_email_reply(response)

# 处理聊天消息
message = bot.receive_chat_message()
response = bot.process_message(message)
bot.send_chat_reply(response)
\`\`\`

## API 接口

### 启动 API 服务器

\`\`\`bash
python auto_reply_api.py
\`\`\`

### 端点

#### POST /message
处理传入消息并返回回复

\`\`\`bash
curl -X POST http://localhost:5000/message \\
  -H "Content-Type: application/json" \\
  -d '{"text": "你好", "source": "email"}'
\`\`\`

#### GET /stats
获取统计数据

\`\`\`bash
curl http://localhost:5000/stats
\`\`\`

#### POST /rules
添加新规则

\`\`\`bash
curl -X POST http://localhost:5000/rules \\
  -H "Content-Type: application/json" \\
  -d '{
    "name": "新规则",
    "pattern": ["关键词"],
    "reply": "回复内容"
  }'
\`\`\`

## 高级功能

### 延迟回复

\`\`\`python
rule = Rule(
    name="营业时间回复",
    pattern=["加班"],
    reply="我现在不在办公室，明天回复您",
    delay=3600  # 延迟 1 小时回复
)
\`\`\`

### 正则表达式匹配

\`\`\`python
rule = Rule(
    name="电话号码提取",
    pattern=r"\d{3}-\d{3}-\d{4}",
    reply="感谢您提供电话号码，我们会尽快联系您",
    type="regex"
)
\`\`\`

### 条件回复

\`\`\`python
rule = Rule(
    name="工作时间回复",
    pattern=["帮助"],
    reply="工作时间内立即回复",
    reply_off_hours="感谢您的消息，我们将在工作时间回复您",
    condition="hour >= 9 and hour <= 18"
)
\`\`\`

## 日志和监控

所有回复事件都被记录下来：

\`\`\`bash
# 查看日志
tail -f auto_reply.log

# 查看统计数据
python -c "from auto_reply import AutoReplyBot; bot = AutoReplyBot('config.json'); print(bot.get_stats())"
\`\`\`

## 数据库架构

### conversations 表
- id: 消息 ID
- sender: 发送者
- message: 消息内容
- reply: 回复内容
- timestamp: 时间戳
- source: 来源渠道
- rule_matched: 匹配的规则

### stats 表
- date: 日期
- total_messages: 总消息数
- total_replies: 回复数
- unique_senders: 独立发送者数

## 故障排除

### 邮件无法连接
- 检查邮箱凭证
- 启用 IMAP/SMTP 访问权限
- 检查防火墙设置

### 消息未被回复
- 查看日志文件
- 检查规则配置
- 确认机器人已启动

### 回复延迟过高
- 检查网络连接
- 调整 check_interval
- 考虑使用异步处理

## 安全建议

⚠️ **重要提示**

1. **不要在代码中存储密码** - 使用环境变量或密钥管理服务
2. **使用 HTTPS** - 确保 API 通信加密
3. **速率限制** - 防止滥用和 DDoS 攻击
4. **消息过滤** - 配置黑名单过滤恶意消息
5. **定期备份** - 备份数据库和配置文件
6. **监控日志** - 定期查看异常活动

## 许可证

MIT License

## 贡献

欢迎提交 Issues 和 Pull Requests！

## 联系方式

- 📧 Email: support@example.com
- 🐛 Bug Report: [GitHub Issues](https://github.com/jack11419/auto-reply-bot/issues)
- 💡 Feature Request: [GitHub Discussions](https://github.com/jack11419/auto-reply-bot/discussions)

## 更新日志

### v1.0.0 (2024-01-01)
- ✅ 初始版本发布
- ✅ 支持邮件、聊天、Webhook
- ✅ 关键词和正则表达式匹配
- ✅ Web API 接口
- ✅ 数据库存储
- ✅ 详细日志记录
