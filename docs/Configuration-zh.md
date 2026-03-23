# 配置

MoneyPrinterV2 使用 `config.json` 文件进行配置。您可以复制 `config.example.json` 并将其重命名为 `config.json`。

## 选项

- `verbose`: `boolean` - 启用详细日志记录。
- `firefox_profile`: `string` - Firefox 配置文件的路径。
- `headless`: `boolean` - 在无头模式下运行浏览器。
- `ollama_base_url`: `string` - Ollama API 的基本 URL。
- `ollama_model`: `string` - 要使用的 Ollama 模型。
- `twitter_language`: `string` - Twitter 帖子的语言。
- `nanobanana2_api_base_url`: `string` - Nanobanana2 API 的基本 URL。
- `nanobanana2_api_key`: `string` - Nanobanana2 API 密钥。
- `nanobanana2_model`: `string` - 要使用的 Nanobanana2 模型。
- `nanobanana2_aspect_ratio`: `string` - Nanobanana2 图像的纵横比。
- `threads`: `number` - 要使用的线程数。
- `zip_url`: `string` - 要下载的 ZIP 文件的 URL。
- `is_for_kids`: `boolean` - 内容是否适合儿童。
- `google_maps_scraper`: `string` - Google Maps Scraper 的 URL。
- `email`: `object` - 电子邮件配置。
  - `smtp_server`: `string` - SMTP 服务器。
  - `smtp_port`: `number` - SMTP 端口。
  - `username`: `string` - 用户名。
  - `password`: `string` - 密码。
- `google_maps_scraper_niche`: `string` - Google Maps Scraper 的利基市场。
- `scraper_timeout`: `number` - 抓取器的超时时间。
- `outreach_message_subject`: `string` - 外展消息的主题。
- `outreach_message_body_file`: `string` - 外展消息正文的文件路径。
- `stt_provider`: `string` - 语音转文本提供商。
- `whisper_model`: `string` - Whisper 模型。
- `whisper_device`: `string` - Whisper 设备。
- `whisper_compute_type`: `string` - Whisper 计算类型。
- `assembly_ai_api_key`: `string` - Assembly AI API 密钥。
- `tts_voice`: `string` - 文本转语音的声音。
- `font`: `string` - 用于生成图像的字体。
- `imagemagick_path`: `string` - ImageMagick 二进制文件的路径。
- `script_sentence_length`: `number` - 脚本句子长度。

## 环境变量

您还可以使用环境变量来配置 MoneyPrinterV2。例如，您可以使用 `GEMINI_API_KEY` 代替 `nanobanana2_api_key`。
