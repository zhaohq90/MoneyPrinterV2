# 联盟营销

MoneyPrinterV2 可以自动进行联盟营销。它通过在社交媒体平台上发布带有您的联盟链接的内容来实现这一目标。

## 配置

在 `config.json` 中，您需要配置以下选项：

```json
{
  "affiliate_marketing": {
    "enabled": true,
    "platforms": ["twitter", "youtube", "tiktok"],
    "links": [
      "https://example.com/affiliate-link-1",
      "https://example.com/affiliate-link-2"
    ]
  }
}
```

## 运行

配置好后，您可以通过运行以下命令来启动联盟营销代理：

```bash
python src/agents/affiliate_marketing_agent.py
```

## 提示词

您可以通过编辑 `src/prompts/affiliate_marketing_prompt.txt` 来修改用于生成联盟营销内容的提示词。
