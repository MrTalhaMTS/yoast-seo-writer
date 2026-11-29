---
name: yoast-seo-writer
description: >
  This skill should be used when the user asks to "write a Yoast optimized article",
  "write an article for Yoast SEO", "get a green Yoast score", "Yoast SEO article",
  "bulk Yoast articles", or gives one or more focus keywords and wants articles that pass
  Yoast SEO's SEO checks. Uses WriterGPT's Yoast SEO mode through the bundled WriterGPT connector.
metadata:
  version: "1.0.1"
---

# Yoast SEO Writer

Write articles that follow Yoast SEO's on-page SEO checks, one at a time or in bulk, using
WriterGPT's Yoast SEO mode. WriterGPT (https://writer-gpt.com/?ref=claude-plugin) is a paid
service; pricing: https://writer-gpt.com/pricing?ref=claude-plugin.

Tell the user once, before the first generation, that the articles are written by WriterGPT's
AI model, run by WriterGPT (writer-gpt.com), not by Claude.

## Step 1 — Check the connection and plan

1. If the WriterGPT tools are not available, say in one or two lines that this plugin runs on
   WriterGPT, that the user can connect it from Claude's connector settings, and link the home URL.
   Stop there.
2. Call `get_usage` and `get_mcp_credits`. If a tool says a paid plan is required, say so plainly,
   link the pricing URL, and stop. Never retry around a plan error.

## Step 2 — Find the Yoast SEO mode

Call `list_gpt_modes` and pick the mode whose label or description is Yoast SEO. Use only the
returned id as `seo_mode`; never invent one. If no Yoast SEO mode is listed, tell the user and
offer the closest returned mode instead. Use `get_mode_checklist` to show what the mode checks
when the user asks.

## Step 3 — Collect the brief

For each article: focus keyword (required), plus optional word count, tone, audience, language,
and a saved template (`list_seo_templates` / `get_seo_template`). For bulk jobs accept a pasted
list, a CSV/spreadsheet, or one keyword per line; deduplicate and show the final numbered list.

## Step 4 — Confirm before spending credits

Generation uses the user's WriterGPT word quota and mode packs use MCP article credits. Before
calling `get_mode_prompt` or `generate_articles`, state in one message: number of articles, the
Yoast SEO mode, approximate total words, and remaining usage from Step 1. Wait for a clear "yes".

## Step 5 — Run and deliver

- Call `generate_articles` with the confirmed keywords, mode and settings; track it with `get_job`
  and report status briefly.
- Fetch results with `get_article` (or `list_articles`) and present a table: keyword, title,
  word count, link to the article in WriterGPT.
- For each article, list the Yoast SEO fields to paste: focus keyword, SEO title, slug and
  meta description.
- Offer to save the articles as Markdown/HTML files.

## What Yoast SEO checks

The mode targets focus keyphrase in the SEO title, introduction, slug, meta description and subheadings; keyphrase density; outbound and internal links; image alt attributes; text length; readability (sentence and paragraph length, subheading distribution, transition words, passive voice). Do not claim a specific Yoast SEO score unless a tool
returns one — the final score is shown inside WordPress.

## Limits

This connector does not publish to WordPress; `list_wordpress_sites` only shows connected sites.
Publishing happens inside writer-gpt.com.
