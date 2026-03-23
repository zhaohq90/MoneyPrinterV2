# YouTube Shorts 自动化器

MPV2 使用与 V1 类似的实现（参见 [MPV1](https://github.com/FujiwaraChoki/MoneyPrinter)），以生成视频文件并将其上传到 YouTube Shorts。

与 V1 相比，V2 使用 AI 生成的图像作为视频的视觉效果，而不是使用库存素材。这使得视频更加独特，并且不太可能被 YouTube 标记。V2 从一开始就支持音乐。

## 相关配置

在您的 `config.json` 中，您需要填写以下属性，以便机器人能够正常运行。

```json
{
  "firefox_profile": "您的 Firefox 配置文件的路径（用于登录 YouTube）",
  "headless": true,
  "llm": "您要用于生成视频脚本的大型语言模型。",
  "image_model": "您要用于生成图像的 AI 模型。",
  "threads": 4,
  "is_for_kids": true
}
```

## 路线图

以下是计划在未来实现的一些功能：

- [ ] 字幕（使用 AssemblyAI 或在本地组装）
