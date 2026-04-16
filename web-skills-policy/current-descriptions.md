# Current Skill Descriptions

Collected from the current `description` field in each skill's `SKILL.md` frontmatter.

## Brave

| Skill | Source | Current description |
|---|---|---|
| `web-search` | `web-search/SKILL.md` | USE FOR web search. Returns ranked results with snippets, URLs, thumbnails. Supports freshness filters, SafeSearch, Goggles for custom ranking, pagination. Primary search endpoint. |
| `answers` | `answers/SKILL.md` | USE FOR AI-grounded answers via OpenAI-compatible /chat/completions. Two modes: single-search (fast) or deep research (enable_research=true, thorough multi-search). Streaming/blocking. Citations. |
| `bx` | `bx/SKILL.md` | USE FOR web search, research, RAG, grounding, browse, find, lookups, fact-checking, documentation, agentic AI. All-in-one, optimized for AI agents. Pre-extracted, token-budgeted web content, deep research, news, images, videos, places, custom ranking |
| `news-search` | `news-search/SKILL.md` | USE FOR news search. Returns news articles with title, URL, description, age, thumbnail. Supports freshness and date range filtering, SafeSearch filter and Goggles for custom ranking. |
| `images-search` | `images-search/SKILL.md` | USE FOR image search. Returns images with title, source URL, thumbnail. Supports SafeSearch filter. Up to 200 results. |
| `videos-search` | `videos-search/SKILL.md` | USE FOR video search. Returns videos with title, URL, thumbnail, duration, view count, creator. Supports freshness filters, SafeSearch, pagination. |
| `local-pois` | `local-pois/SKILL.md` | USE FOR getting local business/POI details. Requires POI IDs obtained from web-search (with result_filter=locations). Returns full business information including ratings, hours, contact info. Max 20 IDs. |
| `local-descriptions` | `local-descriptions/SKILL.md` | USE FOR getting AI-generated POI text descriptions. Requires POI IDs obtained from web-search (with result_filter=locations). Returns markdown descriptions grounded in web search context. Max 20 IDs per request. |
| `llm-context` | `llm-context/SKILL.md` | USE FOR RAG/LLM grounding. Returns pre-extracted web content (text, tables, code) optimized for LLMs. GET + POST. Adjust max_tokens/count based on complexity. Supports Goggles, local/POI. For AI answers use answers. Recommended for anyone building AI/agentic applications. |
| `suggest` | `suggest/SKILL.md` | USE FOR query autocomplete/suggestions. Fast (<100ms). Returns suggested queries as user types. Supports rich suggestions with entity info. Typo-resilient. |
| `spellcheck` | `spellcheck/SKILL.md` | USE FOR spell correction. Returns corrected query if misspelled. Most search endpoints have spellcheck built-in; use this only for pre-search query cleanup or "Did you mean?" UI. |

## Perplexity

| Skill | Source | Current description |
|---|---|---|
| `perplexity-web-research` | `perplexity-web-research/SKILL.md` | Leverage Perplexity CLI for web research, deep reasoning, and independent validation. Use when you need current/external knowledge, want a second opinion before decisions, or want to delegate complex analytical thinking to specialized reasoning models. Complements (not replaces) standard web tools. Can be invoked directly or spawned as a subagent. |

## OpenCLI

| Skill | Source | Current description |
|---|---|---|
| `opencli-usage` | `opencli-usage/SKILL.md` | Use when running OpenCLI commands to interact with websites (Bilibili, Twitter, Reddit, Xiaohongshu, etc.), desktop apps (Cursor, Notion), or public APIs (HackerNews, arXiv). Covers installation, command reference, and output formats for 87+ adapters. |
| `opencli-browser` | `opencli-browser/SKILL.md` | Make websites accessible for AI agents. Navigate, click, type, extract, wait — using Chrome with existing login sessions. No LLM API key needed. |
| `opencli-oneshot` | `opencli-oneshot/SKILL.md` | Use when quickly generating a single OpenCLI command from a specific URL and goal description. 4-step process — open page, capture API, write TS adapter, test. For full site exploration, use opencli-explorer instead. |
| `opencli-explorer` | `opencli-explorer/SKILL.md` | Use when creating a new OpenCLI adapter from scratch, adding support for a new website or platform, exploring a site's API endpoints via browser DevTools, or when a user asks to automatically generate a CLI for a website (e.g. "帮我生成 xxx.com 的 cli"). Covers automated generation, API discovery workflow, authentication strategy selection, TS adapter writing, and testing. |
| `opencli-autofix` | `opencli-autofix/SKILL.md` | Automatically fix broken OpenCLI adapters when commands fail. Load this skill when an opencli command fails — it guides you through diagnosing the failure via OPENCLI_DIAGNOSTIC, patching the adapter, retrying, and filing an upstream GitHub issue after a verified fix. Works with any AI agent. |

## Notes

- This file is intentionally a raw collection of current descriptions.
- It does not attempt to de-duplicate overlap or improve routing clarity.
- The next draft should optimize for mutually clear routing boundaries across Brave, Perplexity, and OpenCLI.
