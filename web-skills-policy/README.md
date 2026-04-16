# web-skills-policy

This directory stores the **routing design work and description rewrite process for web-related skills**.

It is not an executable skill. It is a working area for discussion, alignment, and documentation of routing rules.

---

## What this directory is for

This directory mainly serves three purposes:

1. **Define responsibility boundaries for web-related skills**
   - what Brave is responsible for
   - what Perplexity is responsible for
   - what OpenCLI is responsible for

2. **Document routing rules**
   - which skills should be default entry points
   - which skills belong to vertical retrieval
   - which skills are better suited for research or validation
   - which skills are for site interaction rather than information retrieval

3. **Rewrite skill descriptions**
   - first collect the current descriptions
   - then draft rewritten descriptions based on the routing rules
   - finally write the approved versions back into each skill's `SKILL.md`

---

## Files in this directory

### `current-descriptions.md`
A snapshot of the original `description` fields from the relevant skills, used as the starting point and comparison baseline.

### `routed-descriptions-draft.md`
A draft of rewritten descriptions based on the routing model, used for discussion and iteration.

### `web-skills-routing-policy.md`
The finalized routing policy document for web-related skills.

---

## Relationship to `skills-manage`

`skills-manage` is responsible for:
- installing skills
- managing baseline exposure
- enabling skills at the project level
- deleting, renaming, and reviewing skills

`web-skills-policy/` is responsible for:
- **responsibility design and routing rules for web-related skills**
- **description-level normalization and refinement**

In short:
- `skills-manage` focuses on **skill management**
- `web-skills-policy/` focuses on **skill classification and routing design**

---

## One-line summary

This directory is the workspace for maintaining **web skill routing policy, description drafts, and the history of how those rules evolved**.
