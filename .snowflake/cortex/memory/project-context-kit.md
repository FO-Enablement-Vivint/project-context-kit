# project-context-kit — project memory

> If it can be derived from a `canonicalDocs` entry or the codebase, it does
> NOT belong here. Memory stores ephemeral state only.

## Session State
- **Session:** 2026-12-14 · `main` · Modernization committed locally, unreleased (changeset `modernize-lifecycle` → 1.3.0): lock in `.git/` with TTL, local cache removed, ff-only pull at session start, wrap/bootstrap split into references, stricter registry checker.

## Gotchas
- The *installed* plugin (`~/.snowflake/cortex/plugins/project-context-kit`) is a separate copy from this dev repo — fixes here need a release + reinstall (`cortex plugin update project-context-kit`) before other projects see them. Until 1.3.0 ships, the installed wrap-up still uses the old `~/.snowflake/.../cache` lock/cache paths.

## Next Session
- Release 1.3.0 (`npm run version` + release), then `cortex plugin update project-context-kit`.
- Gemini-specific prompting guidance was not verified — research before applying.
