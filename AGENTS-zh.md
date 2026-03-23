# 代理

MoneyPrinterV2 使用代理来执行各种任务。代理是独立的脚本，可以执行特定的操作。

## 可用代理

- `youtube_shorts_agent`: 自动创建和上传 YouTube Shorts。
- `tiktok_agent`: 自动创建和上传 TikTok 视频。
- `twitter_agent`: 自动发布 Twitter 帖子。
- `affiliate_marketing_agent`: 自动进行联盟营销。
- `cold_email_agent`: 自动发送冷邮件。

## 配置代理

每个代理都有自己的配置选项。请参阅 [Configuration-zh.md](docs/Configuration-zh.md) 了解更多信息。

## 运行代理

您可以通过运行以下命令来启动特定的代理：

```bash
python src/agents/<agent_name>.py
```

例如，要启动 `youtube_shorts_agent`，请运行：

```bash
python src/agents/youtube_shorts_agent.py
```
