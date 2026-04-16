# Web Skills Routing Policy

This document defines the routing policy for the current web-related skill set.

It is intentionally separate from individual skill descriptions.
- **Skill descriptions** define what each skill is for.
- **This policy** defines how to choose between them.

## Goals

1. Keep routing simple, stable, and explainable.
2. Separate retrieval, research, and site interaction into distinct families.
3. Prefer narrow, specialized skills over broad overlapping ones.
4. Avoid duplicate answer-generation paths.
5. Preserve a clear boundary between web information access and website interaction.

---

## Top-Level Routing Families

### 1. Brave
Use Brave when the task is to **retrieve information from the open web**.

Typical tasks:
- find webpages, links, and sources
- search the web by topic
- search news, images, or videos
- discover locations or POIs
- gather raw web context for later processing
- support search-box behaviors such as autocomplete or spell correction

Core idea:
> Brave is the default family for web retrieval.

### 2. Perplexity
Use Perplexity when the task is to **research, synthesize, compare, validate, or form a conclusion**.

Typical tasks:
- deep research
- comparing options
- second opinion
- independent validation
- multi-source synthesis
- open-ended investigation

Core idea:
> Perplexity is the default family for research and answer-oriented analysis.

### 3. OpenCLI
Use OpenCLI when the task is to **interact with a specific website, browser session, desktop app, or supported adapter**.

Typical tasks:
- click, type, submit, navigate, or wait on a page
- work with a logged-in website session
- interact with a site through an existing adapter
- create or repair a site adapter

Core idea:
> OpenCLI is the default family for website or app interaction.

---

## Top-Level Family Boundary Rules

### Brave vs Perplexity
Use **Brave** when the user wants:
- search results
- sources
- links
- discovered content
- raw context

Use **Perplexity** when the user wants:
- a researched conclusion
- synthesis across sources
- comparison of approaches
- validation of a claim or plan
- a second opinion

Short rule:
> Brave finds information. Perplexity thinks through information.

### Brave vs OpenCLI
Use **Brave** when the user wants information from the web.

Use **OpenCLI** when the user wants interaction with a specific website or app.

Important clarifications:
> Mentioning a website name does **not** automatically imply OpenCLI.
>
> If no live site interaction is required, do **not** route to OpenCLI.

Examples:
- "Find Reddit discussions about X" -> Brave
- "Log into Reddit and inspect saved posts" -> OpenCLI

Short rule:
> Brave retrieves from the web; OpenCLI interacts with the site.

### Perplexity vs OpenCLI
Use **Perplexity** for research and reasoning.

Use **OpenCLI** only when a task requires live interaction with a specific site or app.

Short rule:
> Perplexity researches; OpenCLI operates.

---

## Brave Family Routing Rules

The following Brave skills are retained:
- `web-search`
- `llm-context`
- `news-search`
- `images-search`
- `videos-search`
- `local-pois`
- `local-descriptions`
- `suggest`
- `spellcheck`

The following Brave skills are excluded from this routing policy:
- `answers`
- `bx`

### `web-search`
Use `web-search` as the **default Brave skill** for general web retrieval.

Choose it when the user wants:
- ranked results
- links
- snippets
- source discovery
- ordinary topic search
- location discovery as the first step of a local pipeline

Short rule:
> Use `web-search` to find candidate sources.

### `llm-context`
Use `llm-context` when the task needs **pre-extracted web content** rather than a result list.

Choose it when the user wants:
- raw extracted text, tables, or code from webpages
- grounding for summarization or comparison
- RAG-style context
- content consumption rather than source discovery
- analysis bounded to specific web content rather than an open-ended research question

Boundary with Perplexity:
- If the task is bounded to consuming specific web content, prefer `llm-context`.
- If the task is open-ended and asks for investigation, comparison, or validation, prefer Perplexity.

Short rule:
> Use `web-search` to find what to read; use `llm-context` to read web content in model-ready form.

### `news-search`
Use for explicitly news-oriented queries.

Choose it when the user wants:
- current reporting
- media coverage
- recent developments
- recency-filtered news results

### `images-search`
Use for image retrieval.

Choose it when the user wants:
- images
- screenshots
- visual references
- thumbnails or image source pages

### `videos-search`
Use for video retrieval.

Choose it when the user wants:
- videos
- tutorials
- talks
- interviews
- video metadata

### `suggest`
Use for autocomplete and search-box suggestion behavior.

Do not use it as a final retrieval step.

### `spellcheck`
Use only for explicit pre-search correction or "did you mean" behavior.

Do not use it as the default search route because most search endpoints already include spellcheck.

### `local-pois` and `local-descriptions`
These are **not top-level local discovery tools**.

They belong to a local search pipeline.

#### Local pipeline
1. Use `web-search` with `result_filter=locations` to discover locations and obtain POI IDs.
2. Use `local-pois` for structured business/place details.
3. Use `local-descriptions` for narrative AI-generated place descriptions.

Short rule:
> `local-pois` and `local-descriptions` are second-step local tools, not first-step discovery tools.

---

## Perplexity Routing Rules

Retained skill:
- `perplexity-web-research`

Use Perplexity when the user wants:
- deep research
- a synthesized answer after investigation
- a comparison across approaches or tools
- independent validation
- second-opinion analysis
- reasoning over multiple sources

Do not use Perplexity as the default for:
- ordinary link search
- simple result-list retrieval
- news/image/video vertical search
- direct site interaction

Short rule:
> Perplexity is the research path, not the default search path.

---

## OpenCLI Routing Rules

Retained skills:
- `opencli-usage`
- `opencli-browser`
- `opencli-oneshot`
- `opencli-explorer`
- `opencli-autofix`

### OpenCLI decision rules
When a task belongs to OpenCLI, choose among OpenCLI skills using the following rules.

### `opencli-usage`
Use first when an existing adapter can perform the task.

Short rule:
> Adapter-first.

### `opencli-browser`
Use when there is no suitable adapter for the task, but live browser interaction is needed.

Choose it for:
- clicking
- typing
- waiting
- extracting from a live page
- logged-in or dynamic workflows

### `opencli-oneshot`
Use only when all three are true:
- there is one specific URL
- there is one specific goal
- only one command is needed

### `opencli-explorer`
Use when any of the following is true:
- new site
- multiple commands needed
- API exploration required
- `opencli-oneshot` is too narrow
- full adapter development is needed

### `opencli-autofix`
Use only after an existing OpenCLI command fails and the adapter needs diagnosis and repair.

---

## Current Keep / Remove Decisions

### Keep
- `web-search`
- `llm-context`
- `news-search`
- `images-search`
- `videos-search`
- `local-pois`
- `local-descriptions`
- `suggest`
- `spellcheck`
- `perplexity-web-research`
- `opencli-usage`
- `opencli-browser`
- `opencli-oneshot`
- `opencli-explorer`
- `opencli-autofix`

### Excluded from routing policy
- `answers`
- `bx`

---

## Policy Summary

### Top-level summary
- **Brave**: retrieve information from the web
- **Perplexity**: research, synthesize, compare, validate
- **OpenCLI**: interact with a specific website or app

### Brave summary
- `web-search`: default retrieval
- `llm-context`: model-ready extracted content
- `news-search`: news
- `images-search`: images
- `videos-search`: videos
- `local-pois`: structured local detail after discovery
- `local-descriptions`: narrative local summary after discovery
- `suggest`: autocomplete
- `spellcheck`: explicit query correction

### OpenCLI summary
- `opencli-usage`: existing adapter first
- `opencli-browser`: direct browser interaction
- `opencli-oneshot`: one URL, one goal, one command
- `opencli-explorer`: new site or broader adapter work
- `opencli-autofix`: repair broken adapter

---

## Out of Scope for This Document

This document does **not** define:
- fallback chains
- retry chains
- escalation chains
- implementation details inside the runtime

Those belong in a separate router implementation or execution policy once skill behavior is finalized.
