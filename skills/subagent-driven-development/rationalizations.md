# Rationalizations to Watch For

Common traps when classifying risk or deciding whether to skip a review gate. Reach for this when you're tempted to downgrade a task.

## Risk Classification Traps

**"It's just a one-line change."**
One-line changes to auth checks, RLS policies, env var reads, or API response shapes are High, not Low. Blast radius is what matters, not diff size.

**"It's mechanical, the plan spells it out."**
Mechanical is a Low signal only when the task is also isolated. A mechanical rename across 12 files that touches a public export is Medium — the risk is in the call sites, not the rename.

**"The tests will catch it."**
Tests catch what they test. New files with new logic rarely have tests that cover the unhappy paths. Default to Medium when a test file is created alongside implementation.

**"The user will review before merging."**
True, and that's the final gate. But the user reviews the diff, not the subagent's reasoning. If the subagent over-built or misread scope, the diff may look fine while the intent is wrong. That's what spec review catches — use it on Medium.

**"This is High but it's small, so Medium is fine."**
Size doesn't downgrade risk. A 5-line migration that drops a column is High. A 500-line refactor inside a single pure function with full test coverage is Medium.

## Review-Skipping Traps

**"Spec review would just rubber-stamp this."**
If you genuinely believe that, the task was Low, not Medium. Re-classify honestly. Don't run a gate and ignore it.

**"The reviewer's concern is minor, we can fix it later."**
Later is a lie. Either the concern is real (fix now) or it isn't (push back in the report, get explicit dismissal). "Close enough" on an open finding from a gate that ran is the failure mode this skill exists to prevent.

**"I'll do the review myself instead of dispatching."**
The controller has polluted context from coordinating the whole plan. A fresh reviewer subagent sees only the diff and the spec — that's the point. Self-review by the controller is not a substitute on Medium/High tasks.

## Escalation Traps

**"The subagent is almost there, I'll just nudge it."**
If a subagent reports BLOCKED or NEEDS_CONTEXT, something structural is off. Nudging with the same model and the same context produces the same failure. Change the model, change the context, or decompose the task.

**"I'll fix it manually to save a round trip."**
Controller edits pollute context and bypass the review gate. If the fix is trivial, dispatch a short implementer turn. If it's not trivial, the original task was misclassified.

## Real-World Impact

The ceremony tax compounds. A plan with 10 tasks run at High ceremony (implementer + spec review + quality review + re-review loops) can easily dispatch 40+ subagent turns. The same plan classified honestly — say 2 High, 4 Medium, 4 Low — dispatches closer to 18 turns and finishes in a fraction of the wall time without losing meaningful safety.

Conversely: one High task shipped as Low because "it's only a few lines" can break production auth, leak data, or ship an API contract nobody can roll back. Classify honestly in both directions.
