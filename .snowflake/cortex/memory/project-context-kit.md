# project-context-kit — project memory

> If it can be derived from a `canonicalDocs` entry or the codebase, it does
> NOT belong here. Memory stores ephemeral state only.

## Session State
- 2026-12-14 (`main`): v1.3.0 (lifecycle modernization) and v1.3.1 (portable `{pluginRoot}` qualityGate token) released per git log; installed plugin is 1.3.1 and consuming projects are migrated to configVersion 1.3.1.

## Gotchas
- The *installed* plugin (`~/.snowflake/cortex/plugins/project-context-kit`) is a separate copy from this dev repo — fixes here need a release + reinstall (`cortex plugin update project-context-kit`) before other projects see them.

## Next Session
- Gemini-specific prompting guidance was not verified — research before applying.
