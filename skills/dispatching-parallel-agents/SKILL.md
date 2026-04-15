---
name: dispatching-parallel-agents
description: Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies
---

# Dispatching Parallel Agents

## Overview

You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

When you have multiple unrelated failures (different test files, different subsystems, different bugs), investigating them sequentially wastes time. Each investigation is independent and can happen in parallel.

**Core principle:** Dispatch one agent per independent problem domain. Let them work concurrently.

## When to Use

```dot
digraph when_to_use {
    "Multiple failures?" [shape=diamond];
    "Are they independent?" [shape=diamond];
    "Single agent investigates all" [shape=box];
    "Can they work in parallel?" [shape=diamond];
    "Sequential agents" [shape=box];
    "Parallel dispatch" [shape=box];

    "Multiple failures?" -> "Are they independent?" [label="yes"];
    "Are they independent?" -> "Single agent investigates all" [label="no - related"];
    "Are they independent?" -> "Can they work in parallel?" [label="yes"];
    "Can they work in parallel?" -> "Parallel dispatch" [label="yes"];
    "Can they work in parallel?" -> "Sequential agents" [label="no - shared state"];
}
```

**Trigger:** 2+ independent problems. Specifically:
- 2+ test files failing with different root causes
- Multiple subsystems broken independently
- Each problem understandable without context from others
- No shared state between investigations

**Don't use when:**
- Failures are related (fix one might fix others)
- You need to understand full system state first
- Agents would interfere (editing same files, same resources)
- You don't yet know what's broken (exploratory debugging)

## The Pattern

### 1. Identify Independent Domains

Group failures by what's broken. Each domain is independent if fixing one doesn't affect the others.

### 2. Construct Agent Context From Scratch

Don't inherit session context. For each agent, build exactly what they need: specific scope, clear goal, constraints, expected output format. Nothing more.

### 3. Dispatch in Parallel

```typescript
Task("Fix agent-tool-abort.test.ts failures")
Task("Fix batch-completion-behavior.test.ts failures")
Task("Fix tool-approval-race-conditions.test.ts failures")
// All three run concurrently
```

### 4. Review and Integrate

Read each agent's summary. Verify fixes don't conflict. Run full test suite. Integrate.

## Agent Prompt Structure

Every agent prompt needs exactly four things:

1. **Focused scope** — one clear problem domain ("Fix agent-tool-abort.test.ts", not "Fix all the tests")
2. **Self-contained context** — paste the error messages, test names, file paths. Don't assume they'll figure it out.
3. **Constraints** — "Do NOT change production code", "Fix tests only", "Don't refactor unrelated files"
4. **Output format** — "Return summary of root cause and changes made"

Example:

```markdown
Fix the 3 failing tests in src/agents/agent-tool-abort.test.ts:

1. "should abort tool with partial output capture" — expects 'interrupted at' in message
2. "should handle mixed completed and aborted tools" — fast tool aborted instead of completed
3. "should properly track pendingToolCount" — expects 3 results but gets 0

These are timing/race condition issues. Your task:

1. Read the test file and understand what each test verifies
2. Identify root cause — timing issues or actual bugs?
3. Fix by replacing arbitrary timeouts with event-based waiting, fixing bugs if found, or adjusting expectations if testing changed behavior

Do NOT just increase timeouts — find the real issue.

Return: summary of what you found and what you fixed.
```

## Verification After Dispatch

1. Read each agent summary — understand what changed
2. Check for conflicts — did agents edit the same code?
3. Run full test suite — verify all fixes work together
4. Spot check — agents can make systematic errors

## Impact

Real dispatch: 6 test failures across 3 files, 3 parallel agents, zero conflicts, full suite green. Roughly 3x speedup vs sequential investigation. Your context stays clean because you never loaded the details of problems you delegated.
