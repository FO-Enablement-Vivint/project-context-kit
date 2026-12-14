# Modernization plan — 2026-12-14

Scope: fix verified bugs/contradictions, modernize prompting for current
models, resolve portability, then release. Authoring standard:
`skills/writing-for-agents/SKILL.md`. Declined scope: `.agents/out-of-scope.md`.

## Phase 1 — Bugs and contradictions

### 1.1 Advisory lock is always stale (confirmed)
- `skills/session-start/SKILL.md:30-44` and `skills/wrap-up/SKILL.md:171-173`
  write `$$` — the PID of the one-shot shell running the snippet, which has
  exited by the next check. `kill -0` at `session-start:34` and
  `doctor:218` therefore always fails; every lock reads as stale.
- Change: lock content becomes `session=<random id>`, `host=`, `started=`
  (UTC epoch + ISO). Stale = different host OR `now - started > TTL`
  (proposed 30 min). Each skill removes only a lock whose `session` matches
  its own id. Define format + staleness rule once in
  `skills/references/paths.md` ("Advisory concurrency lock", line 22) and
  have session-start / wrap-up / doctor (`doctor:201-226`) point at it.
- Accept: no `$$`/`kill -0` remains (`grep -rn 'kill -0\|\$\$' skills` empty);
  a lock written by session-start is reported as live by doctor within TTL.
- Risk: lock format change; old locks are simply treated as stale (harmless).

### 1.2 Local runtime cache has no reader (confirmed)
- Written at `session-start:86-105`, `wrap-up:56-59`,
  `references/session-start-hook.md:58`; diffed in `doctor:131-166`;
  explained in `bootstrap:363-368`, `help:31,43,126`, `paths.md:17`.
  No skill reads it for any decision; COLD START (`session-start:94,103,165`)
  only reports that the cache was empty.
- Change (default, pending decision D1): remove the cache, COLD START flag,
  doctor Step 5, wrap-up Step 1 item 6, hook cache-sync, help FAQ entry.
  Keep `paths.md`'s cache dir only as the lock location (or move the lock
  to `.git/` — see D2).
- Accept: `grep -rn 'LOCAL_MEM\|COLD START\|runtime cache' skills` returns
  only a doctor note offering to delete the leftover cache file.
- Risk: users of the opt-in hook keep a stale copy; doctor offers cleanup.

### 1.3 session-start auto-rebases without asking (confirmed)
- `session-start:57-66` runs `git pull --rebase --autostash` unprompted;
  wrap-up gates every remote write. The hook already does ff-only
  (`session-start-hook.md:13`).
- Change: `git pull --ff-only`; if it fails (diverged), show
  `git log --oneline HEAD..origin/<branch>` and local-ahead commits, then
  ask before `--rebase --autostash`. Update conflict guidance at
  `session-start:78,173`.
- Accept: no unconditional rebase path remains in session-start.

### 1.4 Contradictions
| Finding | Verified | Change |
|---|---|---|
| `memory-budget.md:34` "over budget at the **start** of any wrap" vs `wrap-up:50-52` (check is Step 1 item 4, after edits) | Confirmed | Reword memory-budget to "when you write memory during a wrap, check the budget after the edit; if over, synthesize". |
| Lite trigger `wrap-up:279` ("work already committed") vs Lite Step 2 `wrap-up:258-262` (commit uncommitted changes) | Confirmed | Trigger: "small, single logical change (committed or not), no pattern/release-notes/gate work". |
| `config-schema.md:6-10` "only doctor and semantic-registry write config, always confirmed" vs `domain-vocabulary:67` registering a `canonicalDocs` entry and `semantic-registry:70-72` | Confirmed; design-soul also registers its doc (same pattern) | List every writer and the field it owns; keep "confirm before writing". |
| `semantic-registry:103` "never runs standalone" vs `:8` "A standalone, opt-in drift checker" and its description triggers / README row | Confirmed | Say: runs inside the vocabulary disciplines and the quality gate, and on direct request. |
| `memory-budget.md:14` says Key Principle is restated at top of session-start and wrap-up | Half-true: wrap-up has it (`wrap-up:18`); session-start only mentions it at `:111` | Either add a 2-line Key Principle to session-start or drop the claim (prefer drop — duplication; see writing-for-agents' cache rule). |
| writing-for-agents anti-negation (`:124-128`) vs `wrap-up:376-395` "Do NOT" list and `memory-budget.md:61-67` | Confirmed | Handled in Phase 2.1. |
| design-soul duplicates ADR-lite block (`design-soul:92-105`) | Confirmed | Replace with pointer to `../domain-vocabulary/SKILL.md`'s ADR-lite section. |

### 1.5 `scripts/check-semantic-registry.mjs:82-93` banned-synonym check
- Confirmed: regex has no `i` flag; `\b` fails when the synonym starts/ends
  with a non-word char; scans every file including `CHANGELOG.md`/`README.md`.
- Change: case-insensitive; boundary via `(?<![\w-])…(?![\w-])`; skip
  `CHANGELOG.md` and files matched by an optional `registry.ignore` glob list.
- Accept: synthetic registry with `Customer`, `c++`-style term, and a
  CHANGELOG mention yields exactly the expected findings.
- Risk: new findings appear in projects that relied on case-sensitivity;
  note in changeset.

### 1.6 Smaller fixes
- `wrap-up:203` `$(printf '%s ' <canonicalDocs paths>)` — undefined
  placeholder and word-splits on spaces. Replace with an instruction to list
  `memoryFile` and each `canonicalDocs[].path` as separately quoted args.
- `references/release-notes.md:20,129` and `config-schema.md:64` depend on an
  absent `html-authoring` skill (confirmed: not in `skills/`). Inline the
  minimal sandbox rules or make the output markdown — decision D5.
- Private project names (confirmed): `comp-in-a-box` at `wrap-up:100`,
  `bootstrap:198,238`, `semantic-registry:64`; `therm-incentive` at
  `release-notes.md:15`, `doctor:66`. Replace with generic phrasing.
- `AGENTS.md:42` "this README's skill table" → "`README.md`'s skill table".
  (Editing AGENTS.md is in scope of execution, not this plan step.)
- Duplication: lock snippet 3x (session-start, wrap-up, doctor);
  plan-dir list 4x, not 2x (`session-start:151`, `bootstrap:104`,
  `doctor:71`, `paths.md:42`). Keep the canonical copy in `paths.md`; others
  point at it.
- Changeset: patch-level items, but bundled with 1.1/1.2 config/lock
  changes → see Phase 4.

## Phase 2 — Modern-model prompting

Sources to re-read at execution time (not fetched while planning —
unverified here): Anthropic prompting best practices and model guides under
`platform.claude.com/docs/en/build-with-claude/prompt-engineering/`; Agent
Skills best practices `platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices`.

### 2.1 Calm, positive phrasing
- Targets: `wrap-up:376-395` (Do NOT list), `wrap-up:182-188,212` (NEVER/
  ONLY/ASK caps), `memory-budget.md:61-67`, bootstrap/help caps.
  Caps are fewer than expected (grep: wrap-up 3 lines, bootstrap 2, help 1,
  memory-budget 1) — most negation is "Do NOT"/"never".
- Rewrite as target behavior + one-clause reason. Keep the push gate as an
  explicit, reasoned rule: "Ask before every push; pushed memory is loaded
  into other machines' agents."
- Accept: `grep -rnE 'Do NOT|NEVER|ONLY|MUST|⚠️' skills` returns only
  justified safety lines; push/force-push/secrets semantics unchanged.

### 2.2 Scale frontier-interview
- `skills/frontier-interview/SKILL.md`: add proportionality — answer
  trivially checkable facts inline (no sub-agent), number of rounds tracks
  open branches, explicit finish condition (frontier empty or user says
  stop), and no extra "review the tree again" round after it's empty.
- Accept: skill states a stop condition and a no-sub-agent threshold.

### 2.3 Prune default no-ops
- Remove "keep it short"/"use the read tool"-style lines; the testability
  checklist in `codebase-design`; generic writing rules in
  `release-notes.md`; `help`'s static explainer that duplicates README
  (keep routing table + FAQ that isn't in README).

### 2.4 Trim descriptions
- Measured: 13 descriptions total ~6.9k chars (domain-vocabulary 783,
  doctor 676, design-soul 581, help 538, codebase-design 514). Collapse
  synonym trigger lists, remove implementation detail (domain-vocabulary's
  `kind: "vocabulary"`/CONTEXT-MAP text, doctor's check list).
- The ~1,536-char combined cap is from a secondary source and **unverified**
  against CoCo; target ≤ ~250 chars each as a defensible default.
- Accept: each description states what + when in ≤ 2 sentences.

### 2.5 Progressive disclosure
- Move wrap-up Lite (`:251-285`) and Sprint modes into
  `skills/wrap-up/references/` (or `skills/references/wrap-modes.md`);
  move bootstrap's doc-template and ownership-table detail
  (`bootstrap:240-330`) into a reference.
- Accept: wrap-up and bootstrap SKILL.md each under ~250 lines; every moved
  section reachable by one pointer.

### 2.6 Hook-delivered text
- Corrected finding: the only hook is a `SessionStart` hook
  (`session-start-hook.md`), which prints once at session start — not text
  after every tool result. Keep its output a short, factual status line;
  add a note that any future per-tool hook should stay silent on success.
  Low priority.

Changeset: minor (behavioral wording, no config change).

## Phase 3 — Portability (decisions required)

- 3.1 Harness-specific tools: `ask_user_question`/`defaultAnswer` appear in
  `bootstrap` and `frontier-interview`; plugin ships `.claude-plugin/plugin.json`.
  Option A: harness-neutral wording ("ask the user, offering a default").
  Option B: drop the Claude manifest. (D3)
- 3.2 Hardcoded install path `~/.snowflake/cortex/plugins/project-context-kit/`
  in `config-schema.md:31`, `semantic-registry:76`, `bootstrap:193`,
  `doctor:28`, README:40, and this repo's own committed `qualityGate`
  default. Change: resolve relative to the skill file
  (`../../scripts/...`) or have bootstrap copy/record the resolved path;
  version read from the skill's own plugin root.
- 3.3 Claude Code auto memory (MEMORY.md, 200-line/25KB figures — verify):
  document that this kit's memory file is separate, and avoid instructing
  agents to mirror into it.
- 3.4 Gemini: same SKILL.md standard + `activate_skill` consent (verify).
  No Gemini-4-specific prompting guide found — unverified. Write
  outcome-based completion criteria (checkable end states) that satisfy
  both Google's "explicit verification" advice and Anthropic's
  anti-over-verification guidance.
- 3.5 `doctor:85` "Claude Code reads CLAUDE.md and ignores AGENTS.md" —
  likely overstated: Claude Code doesn't auto-read AGENTS.md, but CLAUDE.md
  can import `@AGENTS.md` (doctor's own shim at `:89-98` relies on this).
  Reword to "does not read AGENTS.md unless CLAUDE.md imports it"; verify
  against current Claude Code docs.
- 3.6 Frontmatter: AGENTS.md says `name`+`description` only;
  out-of-scope.md declines `allowed-tools`/`disable-model-invocation` until
  CoCo documents support. **Conflict check:** if CoCo docs now document a
  `tools:` field, that meets out-of-scope's revisit condition — verify in
  docs before adopting; otherwise leave the rule. (D4)
- 3.7 CoCo SessionStart/SessionEnd/PreCompact hooks: consider a PreCompact
  hook that reminds to update Session State, and a SessionEnd nudge;
  mechanical only (hooks can't invoke skills, per `session-start-hook.md:9-10`).
  Verify hook names at https://docs.snowflake.com/en/user-guide/cortex-code/extensibility.md.

Changeset: minor (A) or major (B / path changes in committed config).

## Phase 4 — Release
1. `npm run changeset` — bump: **major** if lock format + cache removal +
   `qualityGate` path change are treated as breaking for existing installs;
   otherwise minor. Note `configVersion` bump and whether doctor backfills.
2. Update README skill table (cache/cold-start wording, semantic-registry
   row), `skills/references/config-schema.md` (writers list, any new
   `ignore` field, path change), `CHANGELOG.md` via `npm run version`.
3. Grep for removed names/paths across `skills/` (cross-refs are relative).
4. Run `npm run check-plugin-version` and `node scripts/check-semantic-registry.mjs .`;
   both must pass.

## Decisions needed from user
- D1: Remove the local runtime cache entirely, or give it a consumer?
- D2: Lock location/TTL — keep under `~/.snowflake/cortex/project-context-kit/`
  or move to `.git/project-context-kit.lock`; TTL value (proposed 30 min).
- D3: Portability — harness-neutral wording (A) or drop `.claude-plugin` (B)?
- D4: Adopt a `tools:` frontmatter field if CoCo documents it (reopens an
  out-of-scope item)?
- D5: release-notes output — inline minimal HTML rules, or switch to markdown?
- D6: Version bump — major vs minor.
- D7: Add PreCompact/SessionEnd hooks, or keep only the SessionStart hook?

## Verification (2026-12-14, before execution)

| Claim | Result | Source |
|---|---|---|
| CoCo skill frontmatter documents `tools:` | **Confirmed** — optional list of runtime tool IDs (case-sensitive; SQL tool differs per surface: `sql_execute` CLI vs `snowflake_sql_execute` Desktop). No `allowed-tools`/`disable-model-invocation` documented. | https://docs.snowflake.com/en/user-guide/cortex-code/extensibility |
| CoCo `SessionStart`, `SessionEnd`, `PreCompact` hook events | **Confirmed** (CLI and Desktop). `PreCompact` can't block; docs don't say whether its stdout reaches the agent before summarization. | https://docs.snowflake.com/en/user-guide/cortex-code/extensibility ; https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code-desktop/hooks |
| CoCo skill description length limit | **Not documented** — no limit found. Kept the ≤ ~250-char target as a default. | same extensibility page |
| CoCo plugin manifests: `.cortex-plugin` or `.claude-plugin` | **Confirmed** — both accepted, `.cortex-plugin` wins. | https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code-plugins |
| Claude Code ~1,536-char description cap | **Confirmed, but per skill**: combined `description` + `when_to_use` truncated at 1,536 chars in the listing — not a combined cap across skills. | https://code.claude.com/docs/en/skills |
| Claude Code ignores AGENTS.md | **Overstated** — reads `AGENTS.md` when no `CLAUDE.md`/`CLAUDE.local.md` is on the project path (v2.1.277+), or both with the `claude-md-and-agents-md` setting; otherwise import via `@AGENTS.md`. | https://code.claude.com/docs/en/memory |
| Claude Code auto memory: MEMORY.md, 200 lines / 25KB | **Confirmed** — first 200 lines or 25KB of `MEMORY.md` load at session start; per-repo, under `~/.claude/projects/<project>/memory/`. | https://code.claude.com/docs/en/memory |
| Emphatic language overtriggers current models | **Confirmed** — "soften any aggressive language... 'CRITICAL: You MUST use this tool when...' → 'Use this tool when...'"; "If in doubt, use [tool]" causes overtriggering. | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices |
| Nothing reads the local runtime cache | **Confirmed** by grep: only writes (session-start, wrap-up, hook), a diff (doctor), and explanations (bootstrap, help, paths, memory-budget, README). | repo grep |
| Gemini-specific guidance (3.4) | **Not verified** — not fetched; no Gemini-specific changes made. | — |

Decisions as applied: D1 remove cache; D2 lock at `git rev-parse --git-path project-context-kit.lock`, 30-min TTL, defined in `paths.md`; D3 harness-neutral wording, keep `.claude-plugin`, location-independent plugin root; D4 `tools:` documented but not adopted (no need) — out-of-scope.md updated; D5 markdown default, HTML only with an `html-authoring` skill; D6 **minor** (no config field changed meaning; old locks harmlessly stale); D7 PreCompact hook documented as optional, no SessionEnd hook.
