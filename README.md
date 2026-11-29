# Yoast SEO Writer

Write articles optimized for **Yoast SEO** — one at a time or in bulk, with speed and accuracy —
using [WriterGPT](https://writer-gpt.com/?ref=claude-plugin)'s Yoast SEO mode.

> **Who writes the articles:** this plugin sends your keywords and settings to WriterGPT, and the
> articles are written by **WriterGPT's own AI model, run by WriterGPT (writer-gpt.com)** — not by
> Claude. Claude collects your brief, confirms credit use, and shows you the results.

## What it does
- Uses WriterGPT's Yoast SEO mode, built around Yoast SEO's on-page checks
- Generates one article or a whole keyword list at once
- Reuses your saved WriterGPT SEO templates
- Gives you the focus keyword, SEO title, slug and meta description to paste into Yoast SEO
- Always confirms before using your WriterGPT credits

## Requirements
A paid WriterGPT plan — see [pricing](https://writer-gpt.com/pricing?ref=claude-plugin). The plugin
connects to WriterGPT at `https://mcp.writer-gpt.com/mcp`; sign in when Claude asks.

## Example prompts
- "Write a Yoast optimized article for 'best CRM for small business'"
- "Generate Yoast SEO articles for these 20 keywords: …"

## Install
In Claude Code:

```
/plugin marketplace add MrTalhaMTS/yoast-seo-writer
/plugin install yoast-seo-writer@yoast-seo-writer-marketplace
```

## Privacy
WriterGPT's privacy policy: https://writer-gpt.com/privacy-policy

## License
MIT. Yoast SEO is a trademark of its owner; this plugin is not affiliated with or endorsed by it.
