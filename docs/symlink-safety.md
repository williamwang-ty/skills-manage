# Symlink Safety Rules

These rules govern all managed mutations performed by `skills-manage`.

## Approved roots

### Shared implementation root
- `~/.agent/skills/<skill>`

### User-level baseline roots
- `~/.claude/skills/<skill>`
- `~/.config/opencode/skills/<skill>`
- `~/.pi/agent/skills/<skill>`

### Project-level roots
- `<project>/.agents/skills/<skill>`
- preferred Claude compatibility: `<project>/.claude/skills -> ../.agents/skills`
- fallback Claude compatibility: `<project>/.claude/skills/<skill> -> ../../.agents/skills/<skill>`

## Path-state classification

Before modifying any path, classify it as one of:
- missing
- valid expected symlink
- broken symlink
- symlink to unexpected target
- real directory
- regular file

## Mutation rules

### Missing
- Safe to create.

### Valid expected symlink
- Leave in place; operation should be idempotent.

### Broken symlink
- Remove and recreate only if it is in a managed slot and the operation explicitly touches that slot.

### Symlink to unexpected target
- Stop and ask the user before replacing.

### Real directory
- Stop and ask the user before replacing or deleting.

### Regular file
- Stop and ask the user before replacing or deleting.

## Source-of-truth rules

- `~/.agent/skills` holds the real skill implementations.
- `<project>/.agents/skills` is the project activation source of truth.
- `<project>/.claude/skills` is compatibility-only when `.agents/skills` exists.

## Delete / rename rules

- Never delete the shared implementation before inspecting reverse dependencies.
- Remove or update links first, then mutate the shared implementation.
- Only remove/update symlinks that point to the expected managed target.
- After every delete/rename, audit for broken symlinks in managed locations.

## Fallback compatibility rule

Preferred Claude compatibility is a directory-level symlink:

```text
<project>/.claude/skills -> ../.agents/skills
```

Fallback to per-skill links only when the preferred compatibility path is unavailable, conflicting, or empirically unstable.

## Validation checklist

After every mutation, verify:
- the shared implementation exists at the expected path
- every intended symlink resolves
- no touched managed slot is left broken
- project activation still flows through `.agents/skills`
- Claude compatibility is either the preferred directory symlink or an explicit fallback path
