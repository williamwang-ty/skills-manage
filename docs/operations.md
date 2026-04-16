# Skills Manage Operations

This document expands the operational workflows referenced by [../SKILL.md](../SKILL.md).

## 1. Install skill

### Cases
- shared implementation already exists in `~/.agent/skills/<skill>`
- local path should be copied or moved into `~/.agent/skills/<skill>`
- user only wants to link an existing shared skill into baseline and/or projects

### Managed targets
- Shared source of truth: `~/.agent/skills/<skill>`
- User baseline links:
  - `~/.claude/skills/<skill>`
  - `~/.config/opencode/skills/<skill>`
  - `~/.pi/agent/skills/<skill>`
- Project links:
  - `<project>/.agents/skills/<skill>`
  - preferred Claude compatibility: `<project>/.claude/skills -> ../.agents/skills`
  - fallback: `<project>/.claude/skills/<skill> -> ../../.agents/skills/<skill>`

### Install sequence
1. Resolve canonical skill name.
2. Inspect shared target path.
3. If creating shared implementation, ensure the target does not silently overwrite an existing real directory.
4. Ask whether to baseline the skill and for which agents.
5. Ask whether to install into projects and collect project root paths.
6. Show planned changes before mutation.
7. Create links.
8. Validate all paths and audit broken symlinks.

## 2. Delete skill

### Delete sequence
1. Inspect reverse dependencies in all managed user/project locations.
2. Group findings into:
   - user baseline links
   - project links
   - already-broken symlinks
   - unexpected non-symlink conflicts
3. Ask whether to remove all references or selected ones only.
4. Remove references first.
5. Remove shared implementation second.
6. Audit broken symlinks after deletion.

## 3. Move / rename skill

### Migration sequence
1. Resolve old and new canonical names/paths.
2. Inspect reverse dependencies.
3. Show migration plan.
4. Require confirmation.
5. Rename/move shared implementation under `~/.agent/skills`.
6. Update all managed links.
7. Audit broken symlinks.
8. Report stale internal name/path references if found.

## 4. Set / clear baseline

### Set baseline
- inspect the current baseline state
- add links only for selected agents
- leave existing valid links untouched
- validate all resulting links

### Clear baseline
- inspect which user-level links exist
- remove only selected baseline links
- do not touch project activation unless explicitly requested

## 5. Skill review

### Review dimensions
- overlap by name/description/domain
- baseline removal candidates
- baseline addition candidates
- structural issues in managed directories

### Typical structural issues
- broken symlinks in user/project skill dirs
- direct real directories where symlinks are expected
- `.claude/skills` used directly while `.agents/skills` is missing or ignored
- project links not pointing back to `~/.agent/skills`

## Notes
- Treat `skills-org.md` as the layout authority.
- Treat `skills-baseline.md` as the baseline recommendation source.
- Prefer project-level placement when uncertain.
