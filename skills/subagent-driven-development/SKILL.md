---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session. Dispatches a fresh subagent per task and scales review ceremony to task risk.
effort: max
---

# Subagent-Driven Development

Execute a plan by dispatching one fresh subagent per task. Scale review ceremony to the task's risk level — don't run four review passes on a one-line rename.

**Core principle:** Fresh subagent per task + right-sized review = quality without ceremony tax. You (the controller) curate context, classify risk, and decide which review gates run.

## When to Use

```dot
digraph when_to_use {
    "Have plan?" [shape=diamond];
    "Tasks independent?" [shape=diamond];
    "Same session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual / brainstorm first" [shape=box];

    "Have plan?" -> "Tasks independent?" [label="yes"];
    "Have plan?" -> "Manual / brainstorm first" [label="no"];
    "Tasks independent?" -> "Same session?" [label="yes"];
    "Tasks independent?" -> "Manual / brainstorm first" [label="no"];
    "Same session?" -> "subagent-driven-development" [label="yes"];
    "Same session?" -> "executing-plans" [label="no"];
}
```

## Risk Levels

Before dispatching each task, classify it. Default to **Medium** when ambiguous.

- **Low** — 1-file mechanical change, straightforward implementation, test already exists or task is trivially verifiable. Examples: rename a variable, bump a version, move a constant, adjust a string literal.
- **Medium** — new file, non-trivial logic, or crosses a module boundary. Most feature work lands here.
- **High** — security, auth, data migration, API contract changes, RLS policy, user-facing UX, anything with blast radius beyond the file changed.

## The Process

```dot
digraph process {
    rankdir=TB;

    "Extract tasks, TodoWrite" [shape=box];
    "Classify risk: Low / Medium / High" [shape=diamond];
    "Dispatch implementer (implementer-prompt.md)" [shape=box];
    "Handle status (DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED)" [shape=box];

    "Low: execute -> verify -> commit" [shape=box fillcolor=lightyellow style=filled];
    "Medium: spec review (spec-reviewer-prompt.md)" [shape=box fillcolor=lightblue style=filled];
    "High: spec review + code quality review (code-quality-reviewer-prompt.md)" [shape=box fillcolor=lightpink style=filled];

    "Reviewer flagged issues?" [shape=diamond];
    "Implementer fixes, reviewer re-checks" [shape=box];
    "Mark task complete" [shape=box];
    "More tasks?" [shape=diamond];
    "finishing-a-development-branch" [shape=box fillcolor=lightgreen style=filled];

    "Extract tasks, TodoWrite" -> "Classify risk: Low / Medium / High";
    "Classify risk: Low / Medium / High" -> "Dispatch implementer (implementer-prompt.md)";
    "Dispatch implementer (implementer-prompt.md)" -> "Handle status (DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED)";
    "Handle status (DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED)" -> "Low: execute -> verify -> commit" [label="Low"];
    "Handle status (DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED)" -> "Medium: spec review (spec-reviewer-prompt.md)" [label="Medium"];
    "Handle status (DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED)" -> "High: spec review + code quality review (code-quality-reviewer-prompt.md)" [label="High"];
    "Low: execute -> verify -> commit" -> "Mark task complete";
    "Medium: spec review (spec-reviewer-prompt.md)" -> "Reviewer flagged issues?";
    "High: spec review + code quality review (code-quality-reviewer-prompt.md)" -> "Reviewer flagged issues?";
    "Reviewer flagged issues?" -> "Implementer fixes, reviewer re-checks" [label="yes"];
    "Implementer fixes, reviewer re-checks" -> "Reviewer flagged issues?";
    "Reviewer flagged issues?" -> "Mark task complete" [label="no"];
    "Mark task complete" -> "More tasks?";
    "More tasks?" -> "Classify risk: Low / Medium / High" [label="yes"];
    "More tasks?" -> "finishing-a-development-branch" [label="no"];
}
```

There is no "final reviewer across entire implementation" pass. The controller's per-task judgment plus the user's merge review is the final gate.

## Which Prompts Load When

- **Every task:** `./implementer-prompt.md` — dispatches the implementer.
- **Medium and High tasks:** `./spec-reviewer-prompt.md` — verifies the code matches the spec (nothing missing, nothing extra).
- **High tasks only:** `./code-quality-reviewer-prompt.md` — verifies the code is well-built (clean, tested, maintainable). Only dispatch after spec review passes.
- **Low tasks:** no reviewer prompts. Verify the change compiles / tests pass / does what was asked, commit, move on.

## Model Selection

Use the least capable model that can handle the role.

- 1-2 files, complete spec → fast, cheap model.
- Multiple files, integration concerns → standard model.
- Architecture, design, broad codebase reasoning, High-risk review → most capable model.

## Handling Implementer Status

- **DONE** — proceed per risk level (commit for Low, spec review for Medium/High).
- **DONE_WITH_CONCERNS** — read the concerns. If they affect correctness or scope, address before proceeding. If they're observations, note and proceed.
- **NEEDS_CONTEXT** — provide the missing context and re-dispatch. Never let a subagent sit blocked on an unanswered question.
- **BLOCKED** — assess: missing context (re-dispatch with more), reasoning gap (re-dispatch with stronger model), too large (decompose), plan wrong (escalate to user). Never force the same model to retry with no change.

## Scope of "Never Accept Close Enough"

When a review pass ran and flagged an issue, the implementer fixes it and the reviewer re-checks. Do not paper over flagged issues, do not move to the next task with open findings from a gate that ran.

This is not a blanket mandate to find problems where reviews didn't run. Low-risk tasks ship when they work. Don't invent ceremony.

## Red Flags

Never:
- Start implementation on main/master without explicit user consent.
- Run multiple implementer subagents in parallel on overlapping files.
- Make a subagent read the plan file — paste the full task text into the prompt.
- Skip scene-setting context (where the task fits, dependencies, architectural shape).
- Ignore subagent questions. Answer before they proceed.
- Advance past an open finding from a review gate that ran.
- Run code quality review before spec review on a High task (wrong order).
- Let implementer self-review replace an actual review gate on Medium/High tasks.

When uncertain whether to escalate a task's risk level, see `./rationalizations.md` for common traps.

## Integration

- **superpowers:using-git-worktrees** — set up isolated workspace before starting.
- **superpowers:brainstorming** — creates the plan this skill executes.
- **superpowers:requesting-code-review** — template the quality reviewer uses.
- **superpowers:finishing-a-development-branch** — after all tasks complete.
- **superpowers:test-driven-development** — subagents follow TDD per task.
- **superpowers:executing-plans** — alternative for parallel-session execution.
