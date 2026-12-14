---
"project-context-kit": patch
---

`qualityGate` entries can use a `{pluginRoot}` token (e.g. `node {pluginRoot}/scripts/check-semantic-registry.mjs .`), which `wrap-up` replaces with the single-quoted plugin root before running the command. The config can now be committed and shared across machines and install locations. `bootstrap` and `semantic-registry` write the token by default, and `doctor` offers to convert existing absolute or `~` plugin paths. Plain absolute paths still work.
