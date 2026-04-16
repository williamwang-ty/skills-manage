# Routed Skill Descriptions Draft

This draft rewrites the skill descriptions to match the finalized [web-skills-routing-policy.md](web-skills-routing-policy.md).

## Drafting goals

1. Match the top-level routing split: Brave / Perplexity / OpenCLI.
2. Keep descriptions narrow and mutually legible.
3. Remove `answers` and `bx` from the routed skill set.
4. Preserve the boundary between retrieval, research, and interaction.
5. Reflect the local search pipeline and the `llm-context` vs Perplexity boundary.

---

## Brave

| Skill | Proposed routed description |
|---|---|
| `web-search` | USE FOR general web retrieval when the user wants ranked results, links, snippets, or source discovery. This is the default Brave skill for ordinary web lookups and the first step of local discovery when using `result_filter=locations`. |
| `llm-context` | USE FOR pre-extracted web content when the task needs raw webpage text, tables, or code in model-ready form. Prefer this for grounding, summarization, or comparison bounded to specific web content. For open-ended investigation, comparison, or validation across sources, use Perplexity instead. |
| `news-search` | USE FOR news retrieval when the user wants current reporting, media coverage, recent developments, or recency-filtered news results. Prefer this over general web search when the task is explicitly news-oriented. |
| `images-search` | USE FOR image retrieval when the user wants pictures, screenshots, visual references, thumbnails, or image source pages. |
| `videos-search` | USE FOR video retrieval when the user wants videos, tutorials, talks, interviews, or video metadata such as duration or creator. |
| `local-pois` | USE FOR structured local business or place details after location discovery has already produced POI IDs. Choose this for hours, ratings, contact info, address, and other structured place data — not for first-step local discovery. |
| `local-descriptions` | USE FOR AI-generated narrative place descriptions after location discovery has already produced POI IDs. Choose this when the user wants readable place summaries rather than structured business fields. |
| `suggest` | USE FOR autocomplete and query suggestion behavior before the actual search runs. Not for final retrieval. |
| `spellcheck` | USE FOR explicit pre-search query correction or "did you mean" behavior. Do not use this as the default search route because most Brave search endpoints already include spellcheck. |

### Brave notes

- `web-search` is the default Brave route.
- `llm-context` is for consuming specific web content, not for open-ended research.
- `local-pois` and `local-descriptions` are second-step local tools.
- `answers` and `bx` are no longer part of the routed Brave set.

---

## Perplexity

| Skill | Proposed routed description |
|---|---|
| `perplexity-web-research` | USE FOR deep research, independent validation, second opinions, and multi-source reasoning. Choose this when the user wants more than retrieval: a researched conclusion, comparison across approaches, validation of a claim or plan, or open-ended investigation. Do not use as the default for ordinary web lookup or site interaction. |

### Perplexity notes

- Perplexity is the research path, not the default search path.
- If the task is bounded to consuming known web content, prefer `llm-context`.
- If the task is open-ended and asks for investigation, comparison, or validation, prefer Perplexity.

---

## OpenCLI

| Skill | Proposed routed description |
|---|---|
| `opencli-usage` | USE FOR interacting with a specific supported website, desktop app, or API through an existing OpenCLI adapter. This is the first OpenCLI choice when an adapter already exists for the task. |
| `opencli-browser` | USE FOR live browser interaction with a specific website using an existing Chrome session: open pages, inspect state, click, type, wait, and extract content. Choose this when no suitable adapter exists but live site interaction is required. |
| `opencli-oneshot` | USE FOR quickly generating one OpenCLI command for one specific URL and one specific goal. Choose this only when the task is narrow enough to fit a single-command adapter. |
| `opencli-explorer` | USE FOR full OpenCLI adapter development: exploring a new site, discovering APIs, selecting auth strategy, or building multiple commands. Choose this when `opencli-oneshot` is too narrow or a broader adapter workflow is required. |
| `opencli-autofix` | USE FOR diagnosing and repairing a broken OpenCLI adapter after an OpenCLI command fails. Choose this only in adapter failure-recovery flows. |

### OpenCLI notes

- OpenCLI is for interaction, not general web retrieval.
- Mentioning a site name alone does not imply OpenCLI.
- If no live site interaction is required, do not route to OpenCLI.
- OpenCLI is adapter-first: prefer `opencli-usage` before `opencli-browser` when an adapter can do the job.

---

## Excluded from routed skill set

| Skill | Status |
|---|---|
| `answers` | Excluded from routing policy. Its answer-generation role is now covered by the Brave retrieval + Perplexity research split. |
| `bx` | Excluded from routing policy. Its scope is too broad for the desired narrow, explainable routing model. |

---

## Condensed routing summary

### Top-level family router
- **Brave**: retrieve information from the web
- **Perplexity**: research, synthesize, compare, validate
- **OpenCLI**: interact with a specific site or app

### Brave internal router
- `web-search`: default retrieval
- `llm-context`: model-ready extracted content
- `news-search`: news
- `images-search`: images
- `videos-search`: videos
- `local-pois`: structured local details after discovery
- `local-descriptions`: narrative local descriptions after discovery
- `suggest`: autocomplete
- `spellcheck`: explicit query correction

### OpenCLI decision rules
- existing adapter -> `opencli-usage`
- no suitable adapter, but live interaction required -> `opencli-browser`
- one URL + one goal + one command -> `opencli-oneshot`
- new site / multiple commands / deeper adapter work -> `opencli-explorer`
- broken adapter after OpenCLI failure -> `opencli-autofix`

---

## Remaining step after this draft

Once this draft is approved, the next step is to update each routed skill's `description` field in its own `SKILL.md` file.
