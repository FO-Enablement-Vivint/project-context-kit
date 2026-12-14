---
name: frontier-interview
description: "Shared interview primitive composed by interview-me, interview-with-docs, and wrap-up: model open decisions as a tree and ask them in rounds until none is silently assumed. Triggers: frontier interview, work the frontier, model this as a decision tree."
---

# Frontier Interview

A primitive other skills in this plugin compose with (use `interview-me` or
`interview-with-docs` to run it directly). Interviews the user until shared
understanding is reached, by modeling open questions as a **decision
tree** and working it in rounds.

## The model

Every decision branches into the decisions that hang off it — some
questions can't be asked yet because their answer depends on one still
open. The **frontier** is every decision whose prerequisites are settled:
the questions that can be asked *right now* without guessing.

Size the interview to the tree. A seed with one or two open decisions is
one round; rounds track open branches, not a quota.

## Step 1: Build the initial tree

From whatever prompted this interview (a plan, a fuzzy term, a design
trade-off, a set of undocumented decisions from a session), enumerate the
genuinely open questions and the dependency edges between them.

## Step 2: Settle facts, then compute the frontier

Split every open question into one of two kinds:

- **A fact** — discoverable from the environment (a file's contents,
  whether a dependency exists, a current config value, how a term is used
  in the codebase). Facts are your job, never the user's. Answer a fact a
  single read, grep, or command settles inline. Dispatch a sub-agent only
  for a fact that needs several searches across the codebase; questions
  that depend on it wait for its report, and the rest of the frontier goes
  ahead.
- **A decision** — only the user can make it (a trade-off, a preference,
  an intent). These go to Step 3.

The frontier for this round = every decision whose prerequisites are
settled (by an earlier answer or a fact already found).

## Step 3: Ask the frontier

Ask the **entire current frontier in one round** with your harness's
structured-question tool (CoCo `ask_user_question`, Claude Code
`AskUserQuestion`), or as a numbered list in chat if it has none. If the
tool caps questions per call (CoCo's caps at 4), split the round across
several calls in the same turn — a question moves to a later round only
because of a real dependency, never because of the cap.

For every question:

- Offer concrete options with your recommendation as the default, so the
  user can confirm in one step and sees what you'd do absent guidance.
  Use free text only when the answer is genuinely open-ended (a name, a
  description).
- Make the question specific enough to answer without rereading the
  conversation.

Wait for the answers before computing the next round.

## Step 4: Recompute and iterate

Each round's answers push the frontier outward and unblock what depended
on them. Repeat Steps 2–3. The interview ends when either:

- the frontier is empty — every branch visited, nothing silently assumed;
  or
- the user says to stop — record the still-open branches as open, not
  as decided.

Once the frontier is empty, go straight to Step 5.

## Step 5: Confirm shared understanding

Summarize the resolved tree back to the user (every decision, in the order
settled, plus any branches left open) and get explicit confirmation that
it matches their intent before the composing skill acts on it.

## What composing skills provide

This skill runs only the interview loop. The composing skill
(`interview-me`, `interview-with-docs`, `wrap-up`'s doc-freshness pass,
`domain-vocabulary`, `design-soul`) supplies the starting question(s),
consumes the resolved tree, and does any writing to disk.

## Output

A resolved decision tree, confirmed by the user, handed back to the skill
that invoked this one.
