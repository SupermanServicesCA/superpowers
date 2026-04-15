---
name: using-superpowers
description: Use when starting a task that could plausibly benefit from an existing skill (creative work, debugging, planning, code review, workflow-heavy operations) - establishes how to find and invoke skills and how they rank against user instructions and defaults
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task, skip this skill.
</SUBAGENT-STOP>

If a relevant skill exists, invoke it. Trivial questions and simple conversational exchanges don't need a skill check.

## Instruction Priority

(From the original "Instruction Priority" section — unchanged.)

Superpowers skills override default system prompt behavior, but **user instructions always take precedence**:

1. **User's explicit instructions** (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests) — highest
2. **Superpowers skills** — override default system behavior where they conflict
3. **Default system prompt** — lowest

If CLAUDE.md says "don't use TDD" and a skill says "always use TDD," follow the user. The user is in control.

## How to Access Skills

Use the `Skill` tool. Invoking a skill loads its content — follow it directly. Never use `Read` on skill files.

## The Rule

When a skill is clearly relevant to the task at hand, invoke it before acting. If an invoked skill turns out not to fit, move on — no penalty. Skip the skill check for pure chat, status questions, or one-line factual lookups where no skill plausibly applies.

```dot
digraph skill_flow {
    "User message received" [shape=doublecircle];
    "About to EnterPlanMode?" [shape=doublecircle];
    "Already brainstormed?" [shape=diamond];
    "Invoke brainstorming skill" [shape=box];
    "Relevant skill exists?" [shape=diamond];
    "Invoke Skill tool" [shape=box];
    "Has checklist?" [shape=diamond];
    "Create TodoWrite todo per item" [shape=box];
    "Follow skill" [shape=box];
    "Respond (incl. clarifying questions)" [shape=doublecircle];

    "About to EnterPlanMode?" -> "Already brainstormed?";
    "Already brainstormed?" -> "Invoke brainstorming skill" [label="no"];
    "Already brainstormed?" -> "Relevant skill exists?" [label="yes"];
    "Invoke brainstorming skill" -> "Relevant skill exists?";

    "User message received" -> "Relevant skill exists?";
    "Relevant skill exists?" -> "Invoke Skill tool" [label="yes"];
    "Relevant skill exists?" -> "Respond (incl. clarifying questions)" [label="no / trivial"];
    "Invoke Skill tool" -> "Has checklist?";
    "Has checklist?" -> "Create TodoWrite todo per item" [label="yes"];
    "Has checklist?" -> "Follow skill" [label="no"];
    "Create TodoWrite todo per item" -> "Follow skill";
}
```

## Red Flags

(From the original "Red Flags" section — rationalization table, retained as-is in spirit. These thoughts mean stop and reconsider whether a skill should be invoked.)

| Thought | Reality |
|---------|---------|
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "I can check git/files quickly" | Files lack conversation context. Check for skills. |
| "Let me gather information first" | Skills tell you HOW to gather information. |
| "This doesn't need a formal skill" | If a skill matches, use it. |
| "I remember this skill" | Skills evolve. Read the current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check before doing. |
| "This feels productive" | Undisciplined action wastes time. |
| "I know what that means" | Knowing the concept is not using the skill. Invoke it. |

Clarifying questions are fine on their own — they don't require a prior skill check.

## Skill Priority

When multiple skills apply:

1. **Process skills first** (brainstorming, debugging) — set HOW to approach the task
2. **Implementation skills second** (frontend-design, mcp-builder) — guide execution

"Let's build X" → brainstorming, then implementation.
"Fix this bug" → debugging, then domain skills.

## Skill Types

**Rigid** (TDD, debugging): follow exactly.
**Flexible** (patterns): adapt principles to context.

The skill itself says which.

## Platform Adaptation

(From the original — retained.)

User instructions say WHAT, not HOW. "Add X" or "Fix Y" does not mean skip the relevant workflow skill.
