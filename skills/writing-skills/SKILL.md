---
name: writing-skills
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment
effort: max
---

# Writing Skills

## Overview

A skill is a reference guide for proven techniques, patterns, or tools — something future Claude instances find and apply. Skills are NOT narratives about how you solved a problem once.

Treat skill authoring like TDD: write failing evals first, then write the skill to make them pass. See `superpowers:test-driven-development` for TDD mechanics. The rest of this document is TDD-specific to documentation.

**Core principle:** If you didn't watch an agent fail without the skill, you don't know if the skill teaches the right thing.

## When to Create a Skill

Create when:
- Technique wasn't intuitively obvious to you
- You'd reference this again across projects
- Pattern applies broadly (not project-specific)
- Others would benefit

Don't create for:
- One-off solutions
- Standard practices well-documented elsewhere
- Project-specific conventions (put in CLAUDE.md)
- Mechanical constraints enforceable by regex/lint (automate, don't document)

## Opus 4.6 Considerations

- SKILL.md body stays under 500 lines. Target 300-350 for discipline skills.
- Progressive disclosure via sibling files is the core design pattern. SKILL.md is the index; detail lives in `*.md` neighbors loaded on demand.
- Add `effort: max` to frontmatter for skills that drive deep reasoning work (authoring, RCA, architectural review). Leave it off for reference/lookup skills.
- Keep references one level deep from SKILL.md. Claude partial-reads nested references and misses content.

## Skill Types

- **Technique** — concrete method with steps (condition-based-waiting, root-cause-tracing)
- **Pattern** — way of thinking about problems (flatten-with-flags, test-invariants)
- **Reference** — API docs, syntax, tool documentation

## SKILL.md Structure

**Frontmatter (YAML):**
- `name` — letters, numbers, hyphens only, gerund form preferred (`creating-skills`, not `skill-creation`)
- `description` — third person, starts with "Use when...", lists triggering conditions and symptoms. NEVER summarize the skill's workflow.
- `effort: max` — optional, for deep-reasoning skills
- Max 1024 chars total

**Body outline:**

```markdown
# Skill Name

## Overview
Core principle in 1-2 sentences.

## When to Use
Symptoms + use cases. When NOT to use.

## Core Pattern (techniques/patterns)
Before/after code comparison.

## Quick Reference
Table or bullets for scanning.

## Implementation
Inline for simple patterns; link to sibling file for heavy reference.

## Common Mistakes
What goes wrong + fix.
```

## Description: Triggers, Not Summaries

Claude reads the description to decide whether to load the skill. If it summarizes the workflow, Claude follows the summary instead of reading the skill.

```yaml
# BAD: summarizes workflow
description: Use when executing plans - dispatches subagent per task with code review between tasks

# BAD: mentions tech but skill isn't tech-specific
description: Use when tests use setTimeout/sleep and are flaky

# GOOD: triggering conditions only
description: Use when executing implementation plans with independent tasks in the current session

# GOOD: problem-level, not symptom-level
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently
```

## Keyword Coverage

Include words Claude searches for:
- Error messages: "Hook timed out", "ENOTEMPTY", "race condition"
- Symptoms: "flaky", "hanging", "zombie", "pollution"
- Synonyms: "timeout/hang/freeze", "cleanup/teardown/afterEach"
- Tool names, commands, file types

## Cross-Referencing

Use skill name, never `@` force-loads:

- Good: `**REQUIRED BACKGROUND:** superpowers:test-driven-development`
- Bad: `@skills/testing/test-driven-development/SKILL.md` (burns context immediately)

## Progressive Disclosure

When content exceeds ~300 lines or contains heavy reference material, split into sibling files and link from SKILL.md. Keep the main body scannable.

Move to sibling files:
- Reference tables >30 rows
- Narrative examples >15 lines
- Heavy rationalization tables
- Full protocols (testing, evaluation)

Keep in SKILL.md:
- Core principle, iron law
- Quick reference tables
- Red-flags list
- Short code patterns

## Flowcharts

```dot
digraph when_flowchart {
    "Need to show information?" [shape=diamond];
    "Decision where I might go wrong?" [shape=diamond];
    "Use markdown" [shape=box];
    "Small inline flowchart" [shape=box];

    "Need to show information?" -> "Decision where I might go wrong?" [label="yes"];
    "Decision where I might go wrong?" -> "Small inline flowchart" [label="yes"];
    "Decision where I might go wrong?" -> "Use markdown" [label="no"];
}
```

Use flowcharts ONLY for non-obvious decision points, process loops, or "A vs B" choices. Never for reference material, code, or linear instructions — use tables and lists.

## Code Examples

One excellent example beats many mediocre ones. Complete, runnable, real scenario, WHY-commented. Don't write templates or ship the same example in five languages.

## The Iron Law

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

Applies to NEW skills AND EDITS. Write skill before testing? Delete it, start over. No exceptions for "simple additions" or "documentation updates".

## Evaluation-Driven Authoring

1. **RED** — run a realistic scenario with a subagent WITHOUT the skill. Document verbatim rationalizations and choices.
2. **GREEN** — write minimal skill addressing exactly those failures. Re-run. Agent should now comply.
3. **REFACTOR** — capture new rationalizations, add explicit counters, re-run until bulletproof.

This is the TDD cycle applied to documentation. Same iron law, different test format.

## Pressure-Scenario Testing

Required for: discipline-enforcing skills that others will depend on (TDD, verification gates, debugging protocols).

Recommended for: shared technique skills used across projects.

Optional for: personal utility skills, ad-hoc reference material, skills you'll be the only user of.

See `writing-skills-rationalizations.md` for the full pressure-scenario protocol (scenario templates, pressure types, meta-testing, bulletproofing signals).

## Bulletproofing Against Rationalization

Discipline skills need to resist "just this once" pressure. Four mechanisms:

### 1. Close Every Loophole Explicitly

State the rule AND forbid specific workarounds:

```markdown
Write code before test? Delete it. Start over.

No exceptions:
- Don't keep it as "reference"
- Don't "adapt" it while writing tests
- Don't look at it
- Delete means delete
```

### 2. Cut Off "Spirit vs Letter" Arguments

Add a foundational principle early in the skill:

```markdown
Violating the letter of the rules is violating the spirit of the rules.
```

### 3. Rationalization Table

Capture every excuse surfaced in baseline testing and counter each one. See `writing-skills-rationalizations.md` for the canonical list.

```markdown
| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
```

### 4. Red Flags List

Give agents a self-check list:

```markdown
## Red Flags - STOP and Start Over

- Code before test
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "It's about spirit not ritual"
- "This is different because..."

All of these mean: delete code, start over.
```

## File Organization

```
skill-name/
  SKILL.md              # Required
  rationalizations.md   # Optional — long tables, full protocols
  reference.md          # Optional — API docs, heavy reference
  scripts/              # Optional — executable tools
```

Flat namespace across all skills. Keep inline everything small and conceptual. Split out heavy reference, reusable scripts, long tables.

## Anti-Patterns

- Narrative example: "In session 2025-10-03, we found..." — too specific, not reusable
- Multi-language dilution: example.js + example.py + example.go — mediocre quality, maintenance burden
- Code inside flowchart nodes — can't copy-paste, hard to read
- Generic labels: `step1`, `helper2`, `pattern3` — labels should carry meaning

## Checklist

**RED:**
- [ ] Baseline scenario run WITHOUT skill (if discipline skill, with 3+ pressures)
- [ ] Failures and rationalizations captured verbatim

**GREEN:**
- [ ] Frontmatter: name (hyphenated), description (triggers only, third person)
- [ ] `effort: max` if deep-reasoning skill
- [ ] Keywords throughout for search
- [ ] Addresses specific baseline failures
- [ ] One excellent example, not five
- [ ] Sibling files for heavy reference
- [ ] Re-tested: agents now comply

**REFACTOR:**
- [ ] New rationalizations countered explicitly
- [ ] Rationalization table and red-flags list updated
- [ ] Re-tested until no new rationalizations appear

**Deploy:**
- [ ] SKILL.md under 500 lines (target 300-350)
- [ ] Commit and push

## The Bottom Line

Creating skills IS TDD for process documentation. RED (baseline), GREEN (write), REFACTOR (plug holes). If you follow TDD for code, follow it for skills.
