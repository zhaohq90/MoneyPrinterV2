# Twitter 机器人

该机器人旨在自动执行增加 Twitter 帐户关注者的过程。创建新帐户后，提供 Firefox 配置文件的路径，机器人将根据您在创建帐户期间提供的主题开始发布推文。

## 相关配置

在您的 `config.json` 中，您需要填写以下属性，以便机器人能够正常运行。

```json
{
  "twitter_language": "任何语言，格式无关紧要",
  "headless": true,
  "llm": "您要使用的大型语言模型，请查看 Configuration-zh.md 了解更多信息"
}
```
