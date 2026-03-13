# Setup Status

更新时间：2026-03-13 23:27 GMT+8

## 已完成

- Feishu channel 已配置并在线
- Feishu 私聊已完成一次配对验证
- self-improvement hook 已启用
- 已将 `plugins.allow` 固定为 `feishu`
- Gateway 已重启并正常运行

## 当前可用

### 渠道
- Feishu

### 已就绪 skills
共 40/57 ready。

代表性已就绪项：
- 1password
- apple-notes
- apple-reminders
- blogwatcher
- blucli
- camsnap
- clawhub
- eightctl
- gemini
- gh-issues
- github
- gog
- healthcheck
- himalaya
- imsg
- mcporter
- nano-pdf
- openai-whisper
- openhue
- obsidian
- ordercli
- peekaboo
- songsee
- sonoscli
- summarize
- things-mac
- video-frames
- wacli
- weather
- xurl
- feishu-doc / drive / perm / wiki
- self-improvement

## 缺失项（未就绪）

- bear-notes
- bluebubbles
- coding-agent
- discord
- goplaces
- nano-banana-pro
- notion
- openai-image-gen
- openai-whisper-api
- session-logs
- sherpa-onnx-tts
- slack
- spotify-player
- tmux
- trello
- voice-call

## 需要手动登录 / 授权

这些通常不是我能直接替你完成的：
- GitHub (`gh auth login`)
- Google Workspace (`gog` 登录)
- 1Password（桌面 app / `op signin`）
- X / Twitter (`xurl` 对应凭据)
- Email / Himalaya（IMAP/SMTP 账号）
- WhatsApp channel 登录
- 其他聊天渠道（Telegram / Slack / Discord / Signal 等）

## 观察到的问题

- tools.profile(coding) 里还有 `apply_patch` / `image` 等未知项告警
- `obsidian` skill 显示 ready，但本机 `obsidian` CLI 不在 PATH，可能是 skill 检测逻辑不依赖该命令名
- `wttr` 不在 PATH，但 `weather` skill 仍可能通过网络接口工作

## 下一步建议

1. 处理 coding profile 告警
2. 尝试自动补装少量本地缺失依赖（仅限可无登录安装的）
3. 最后单独处理必须人工登录的服务
