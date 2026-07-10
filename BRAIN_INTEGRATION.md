<!-- version: 1.0.0 (2026-07-10) — Brendan OS integration surface. Additive only: nothing
     in this repo's existing prompt, notebook, architecture, chapters, or queue changed. -->
# Brain Integration — Health Robot ↔ brendan_brain

**Domain: `health`. Everything exported is SENSITIVE by default — sanitization rules below
are hard requirements.**

## What this is
The shared Brendan Brain (`brendahhn/brendan_brain`) holds Brendan's cross-domain memory:
research queue, preferences, questions-for-Brendan, morning newspaper. This robot exchanges
with it via the `brain-sync` skill (`.claude/skills/brain-sync/SKILL.md` — synced copy;
canonical lives in brendan_brain, never edit here).

## Enabling (one-time, Brendan)
1. Add `brendan_brain` to this routine's repository selection so `../brendan_brain` exists
   during scheduled runs.
2. Apply the two-line prompt addition in `proposed-prompt-change.md` via a safe-bot-edits
   session (the robot's prompt is never edited silently — including by this build).
Until both happen, nothing changes about how this robot runs.

## Per-run behavior (once enabled) — see brain-sync SKILL.md for the full protocol
- **Run start (read-only, after the notebook read):** obey Brain CONFIRMED_RULES (prompt
  wins on conflict, conflicts get reported); pick up open Brain tasks with `domain: health`
  compatible with the current chapter plan; apply Brendan's answers from
  `newspaper/questions/`.
- **Run end (after the notebook write):** append a dated block to
  `../brendan_brain/queue/inbox/from-health-robot.md`, then commit/push the Brain repo
  separately (this repo's own push protocol is untouched; Brain push failure never blocks
  this robot — it's logged in CHANGELOG and retried next run, idempotent by date).

## SANITIZATION (hard rules, brendan_brain/system/PRIVACY_POLICY.md)
Exported blocks may contain: chapter title + one-line generic headline, generic research
conclusions (the kind that would be true for anyone), "Decisions Needed" items, questions.
Exported blocks may NEVER contain: labs, doses, medication names tied to Brendan, symptoms,
biometrics, personal/relationship context, anything from architecture/prompt_architecture_v3
Part 8. The newspaper links here for detail; it does not quote it.
When in doubt: export the question, not the data.

## Files this integration added to this repo
`BRAIN_INTEGRATION.md` (this), `proposed-prompt-change.md`,
`.claude/skills/brain-sync/SKILL.md`, `.claude/skills/brain-ops/SKILL.md` (synced copies).
Nothing else was modified.
