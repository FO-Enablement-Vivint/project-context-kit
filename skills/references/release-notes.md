# Release Notes (Living Doc)

Loaded by `../wrap-up/SKILL.md` Step 5 when `config.json`'s
`releaseNotesFile` is set. Maintains one stakeholder-facing changelog —
written for users, not developers. Each run inserts one new dated entry,
then a light living-doc pass collapses old entries into a summary and
removes verifiably superseded content, so the page stays a useful
reference rather than an ever-growing log.

Adapted from [tilomitra/release-kit-claude-skills](https://github.com/tilomitra/release-kit-claude-skills)'
`release-notes` skill (MIT License) — same signal-gathering hierarchy,
retargeted to an append-and-prune file, with a git-only fallback for
projects that have no GitHub remote or PR workflow.

## Output format

Chosen by `releaseNotesFile`'s extension:

- **`.md` (default)** — plain markdown, the format below.
- **`.html`** — a single-file HTML page. Requires an `html-authoring`
  skill in this session for its sandbox rules (no CDN or external scripts,
  no runtime network calls, light/dark CSS). If none is available, tell
  the user and offer to switch `releaseNotesFile` to a `.md` path rather
  than improvising HTML rules. Map the markdown structure below onto
  `<section class="release-entry" data-date="...">` elements, and use
  `<meta name="release-notes-since-commit" content="<sha>">` in `<head>`
  as the anchor.

## The since-commit anchor

The diff range for each run comes from one hidden anchor, never from a
visible entry — so entries can be collapsed or pruned without breaking it.
In markdown it's the file's first line:

```markdown
<!-- release-notes-since-commit: <full HEAD sha at the last run> -->
```

Update it in place every run; there is only ever one.

**Older HTML files** that predate the meta tag: read the topmost entry's
`data-since-commit` attribute once, then add the meta tag in this run's
write.

## Step 1: Determine what's new

- Anchor present → `git log <sha>..HEAD`.
- File missing or without entries → the first commit for a small repo, or
  the last N commits for a large old one.
- If the project tags releases (`git describe --tags --abbrev=0`), use the
  tag as a cross-check.

## Step 2: Gather signals (most useful first)

**With a PR/issue workflow** (look for a project issue-tracker doc, or
ask):

```bash
gh pr list --state merged --search "merged:>=$SINCE_DATE" --json number,title,body,labels --limit 100
gh issue list --state closed --search "closed:>=$SINCE_DATE" --json number,title,body,labels --limit 100
```

**Otherwise, git**:

```bash
git log --oneline <since>..HEAD
git diff --stat <since>..HEAD
git diff <since>..HEAD -- '*.ts' '*.tsx' '*.py' '*.go' '*.rs' '*.sql' ':!*.lock'
git diff <since>..HEAD -- '**/*.test.*' '**/*.spec.*' '**/test_*'
git diff <since>..HEAD -- 'package.json' '*.toml' '*.yaml' '*.yml' '*.env.example'
```

Diffs and test-description changes reveal intent better than commit
subjects, which are the weakest signal.

## Step 3: Categorize

**Audience** — every change goes in one tier:
- **All users** — features and fixes everyone will notice
- **Admins / power users** — config options, admin tools, access changes
- **Developers** — API/SDK changes (only if the project has a developer
  audience)

**Newsworthiness:**
- **Headline** — the one thing worth leading with
- **Worth mentioning** — a real improvement or fix
- **Skip** — refactors, internal tooling, test-only changes, CI, and
  memory/plan chores (`chore(memory): ...`, plan archival); git log already
  covers them for anyone who needs it

Describe user-facing benefit, not implementation ("You can now export
reports as CSV"). When a change's user-facing impact is unclear, leave it
out.

## Step 4: Confirm the draft

Show the drafted entry (headline + categorized bullets) and get explicit
confirmation before inserting it.

## Step 5: Insert the entry

**New file**: create it with the anchor line, a `# Release Notes` heading,
and a one-line intro.

**Entry template** — one per run, inserted immediately above the newest
existing entry (or below the intro for the first), so the page reads
newest-first:

```markdown
## What's New — <YYYY-MM-DD>

**Headline:** <the one-line lead>

### New Features
- **Feature name** — user-facing benefit

### Improvements
- ...

### Bug Fixes
- ...
```

Include only the `###` groups that have bullets. Then set the anchor to the
full HEAD sha.

## Step 6: Living-doc pass (every run)

The two moves below are the only edits ever made to earlier entries.

**1. Retention collapse.** The 8 most recent entries (including the new
one) keep full detail. For each older entry, add one line —
`- **<date>** — <headline>` — to an `## Earlier Updates` section at the
bottom (created on first need), newest-first, and remove the full entry.
8 is fixed; changing it is an explicit conversation with the user.

**2. Superseded and duplicate removal**, for full entries only:
- **Superseded** — a later change reverted or removed what the bullet
  describes. Confirm against the current codebase (grep for the flag,
  command, or page) before concluding it's gone.
- **Duplicate** — the same change appears in two entries (common for
  incremental shipping); keep the most recent, most complete phrasing.
- Remove a `###` group the removal empties, and an entry it empties
  entirely (an emptied entry doesn't go to Earlier Updates either).
- Age alone is never a reason to remove a bullet — retention collapse
  handles age.

**Confirmation gate:** this pass can delete stakeholder-visible content.
Before writing, show (a) which entries collapse into Earlier Updates and
(b) which bullets or entries are removed and why (superseded vs.
duplicate), and get explicit confirmation.

## Attribution

Signal-gathering hierarchy, categorization tiers, and writing approach
adapted from [tilomitra/release-kit-claude-skills](https://github.com/tilomitra/release-kit-claude-skills)
(MIT License).
