# Prompt change — Brain integration (APPLIED 2026-07-10, per Brendan's explicit rollout authorization in the activation session)

Per safe-bot-edits, `health-robot-prompt.md` is only edited in a Brendan-reviewed session.
This is the exact proposed diff — two additive lines, no existing behavior changed. Apply it
(or ask a session to apply it via safe-bot-edits) when you've added `brendan_brain` to this
routine's repos.

Add after the existing Step 1 (memory read) block:

```
STEP 1.5 (optional — only if ../brendan_brain exists): Follow the READ section of
.claude/skills/brain-sync/SKILL.md. If absent, note "brain-sync: skipped" in CHANGELOG.
```

Add after the existing Step 6 (memory write) block:

```
STEP 6.5 (optional — only if ../brendan_brain exists): Follow the WRITE section of
.claude/skills/brain-sync/SKILL.md, including its health sanitization rules. Brain push
failure never blocks this run; log it in CHANGELOG.
```

Also bump the version-date comment at the top of the prompt and keep `## END` as the final
line. Rationale, risks, and rollback: delete the two lines to fully disable; the robot
never depended on them ("optional — only if" guards make absence a no-op).
