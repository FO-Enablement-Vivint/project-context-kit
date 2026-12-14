# Config Schema — `.snowflake/cortex/memory/config.json`

This file is the single generalization seam. Every other skill in this
plugin (`session-start`, `wrap-up`, `doctor`, `help`, `domain-vocabulary`,
`design-soul`, `semantic-registry`) reads it instead of hardcoding paths,
commands, or project names.

Every write is shown to the user and confirmed first. The writers, and the
fields each one owns:

| Writer | Fields |
|---|---|
| `bootstrap` | all fields, on initial creation |
| `doctor` | `configVersion` (backfill/update), `planSources`, conversion of absolute/`~` plugin paths in `qualityGate` to `{pluginRoot}`, removal of dangling `canonicalDocs` / `ownershipDoc` / `semanticRegistry` entries |
| `domain-vocabulary` | adds its `canonicalDocs` entry (`kind: "vocabulary"`) on opt-in |
| `design-soul` | adds its `canonicalDocs` entry (`kind: "design"`) on opt-in |
| `semantic-registry` | `semanticRegistry`, plus its checker entry in `qualityGate`, on opt-in |

## Fields

```json
{
  "projectName": "my-app",
  "configVersion": "1.0.0",
  "memoryFile": ".snowflake/cortex/memory/my-app.md",
  "memoryReadme": ".snowflake/cortex/memory/README.md",
  "budgetLines": 80,
  "ownershipDoc": "docs/KNOWLEDGE_MAP.md",
  "canonicalDocs": [
    { "path": "AGENTS.md", "owns": "commands, structure, conventions, gotchas" },
    { "path": "CONTEXT.md", "owns": "domain vocabulary, glossary, ADR-lite decisions", "kind": "vocabulary" },
    { "path": "DESIGN.md", "owns": "design tokens, component conventions, interaction rules", "kind": "design" }
  ],
  "planSources": [".snowflake/cortex/plans/*.plan.md"],
  "qualityGate": [
    "npm run lint",
    "npm test",
    "node {pluginRoot}/scripts/check-semantic-registry.mjs ."
  ],
  "semanticRegistry": ".snowflake/cortex/memory/semantic-registry.json",
  "patternPromotionTarget": "AGENTS.md",
  "neverStage": [".env.local", "node_modules/", "*.tsbuildinfo"],
  "releaseNotesFile": "docs/RELEASE_NOTES.md",
  "commitFooter": ".... Generated with [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code)\n\nCo-Authored-By: Cortex Code <noreply@snowflake.com>"
}
```

| Field | Type | Meaning |
|---|---|---|
| `projectName` | string | Used in the memory file's H1 and in commit-message context. |
| `configVersion` | string (semver) | The installed plugin's version at the time `bootstrap` last ran. Visibility only — `doctor` compares it against the currently-installed plugin version and reports a mismatch, pointing at `CHANGELOG.md`. Not a migration mechanism: nothing in this kit rewrites `config.json` automatically off this field. Missing entirely means the project was bootstrapped before this field existed (pre-1.0) — `doctor` offers to backfill it, with confirmation, same as any other fix. |
| `memoryFile` | string (repo-relative path) | The single git-tracked memory file. One file, not a directory of topic files — that structure is what caused the original bloat this system fixes. |
| `memoryReadme` | string | Conventions doc for the memory file itself — the Key Principle, budget rule, cross-machine sync note. |
| `budgetLines` | number | Cap on line count — the memory budget. Over this triggers synthesis in `wrap-up`. |
| `ownershipDoc` | string or null | Path to the "one concept, one home" ownership-map doc, if the project has one (created by `bootstrap` on request). Null if the project intentionally skips this — `wrap-up`'s pattern-promotion check then just targets `patternPromotionTarget` directly. |
| `canonicalDocs` | array of `{path, owns, kind?}` | What each canonical doc is authoritative for. `wrap-up` uses this to decide whether something belongs in memory (if it's already covered here, prune it from memory) or should be promoted here instead. Optional `kind` tags a doc's discipline for skills that need to find it by role rather than by hardcoded path: `"vocabulary"` (domain-vocabulary's glossary/ADR doc), `"design"` (design-soul's visual/interaction rules doc), or omitted/`"other"` for anything else (e.g. `AGENTS.md`). At most one entry should carry a given `kind` — if a project has two, the domain-vocabulary/design-soul skills use whichever `bootstrap` registered as the active one and flag the ambiguity rather than guessing. |
| `planSources` | array of glob patterns | Where in-flight plans/specs live. `wrap-up`'s plan-hygiene step scans all of these. Empty array is valid — means the project does not track plans as files. |
| `qualityGate` | array of shell commands | Run in order during `wrap-up`'s quality gate step. Empty array means skip the gate (e.g. project has no build/test step yet). If `semantic-registry` is opted into, its checker command is one entry in this same array, written with the `{pluginRoot}` token so the committed config is portable (`paths.md` → "The `{pluginRoot}` token"). A plain absolute path still works, but only on machines where the plugin is installed there. |
| `semanticRegistry` | string (repo-relative path) or absent | Opt-in only — set by `bootstrap`/`semantic-registry` when the user enables the drift checker, never present by default. Points at the registry JSON `../semantic-registry/SKILL.md` maintains. Absent means the checker script exits 0 immediately if it's ever invoked, so an existing `qualityGate` entry referencing it is harmless even before opt-in. |
| `patternPromotionTarget` | string | Doc that new cross-cutting patterns get appended to when `wrap-up`'s "pattern check" says yes. Usually one of `canonicalDocs`. |
| `neverStage` | array of path/glob strings | Files `wrap-up` leaves unstaged, even implicitly — always-locally-modified files (`.env.local`), build artifacts, lockfiles the project doesn't want touched by this workflow. |
| `releaseNotesFile` | string (repo-relative `.md` or `.html` path) or null | If set, `wrap-up` full/sprint modes maintain it as a living doc via `release-notes.md` (signal gathering, audience/newsworthiness categorization). Each run inserts one dated entry, collapses old entries into a summary, and removes verifiably superseded content. `.md` is the default format; `.html` needs an `html-authoring` skill available. Null skips the step — it's optional, not core to the memory system. |
| `commitFooter` | string | Appended to every commit message `wrap-up` creates. |

## Validation rules (`bootstrap` applies these on write, `doctor` on audit; `help` only reports)

- `memoryFile` and `memoryReadme` must be inside a git-tracked directory (bootstrap creates `.gitkeep`-style tracking by writing real content, never an empty dir).
- `budgetLines` must be present.
- `qualityGate` commands are stored as literal strings, run via the shell exactly as given, with one exception: the `{pluginRoot}` token, substituted per `paths.md` → "The `{pluginRoot}` token". No other templating. If a command needs a working directory other than repo root, the string should `cd` itself.
- `canonicalDocs[].path` should point at files that exist (or that `bootstrap` just created) — a dangling pointer here means memory has nowhere to defer to, which is how the original system re-accumulated cruft.
- `releaseNotesFile`, if set, ends in `.md` or `.html` (see `release-notes.md` → "Output format").
- `semanticRegistry`, if set, should point at a file that exists (the registry JSON `semantic-registry/SKILL.md` seeds on opt-in) — and the matching `qualityGate` entry (the `check-semantic-registry.mjs` invocation) should already be present in the array; `bootstrap`/`semantic-registry` add both together, never one without the other.
