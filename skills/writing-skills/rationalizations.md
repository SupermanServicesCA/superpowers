# Writing Skills — Rationalizations and Testing Reference

Companion file to `writing-skills.md`. Loaded on demand when you need the full rationalization tables, pressure-scenario protocol, or real-world examples.

## Common Rationalizations for Skipping Testing

| Excuse | Reality |
|--------|---------|
| "Skill is obviously clear" | Clear to you != clear to other agents. Test it. |
| "It's just a reference" | References have gaps and unclear sections. Test retrieval. |
| "Testing is overkill" | Untested skills have issues. Always. 15 min testing saves hours. |
| "I'll test if problems emerge" | Problems == agents can't use skill. Test BEFORE deploying. |
| "Too tedious to test" | Testing is less tedious than debugging a bad skill in production. |
| "I'm confident it's good" | Overconfidence guarantees issues. Test anyway. |
| "Academic review is enough" | Reading != using. Test application scenarios. |
| "No time to test" | Deploying untested skill wastes more time fixing it later. |

All of these mean: test before deploying a shared skill. No exceptions.

## Common Rationalizations When Writing Discipline Skills

Capture these from baseline testing and add verbatim counters in the SKILL body.

| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
| "Keep as reference, write tests first" | You'll adapt it. That's testing after. Delete means delete. |
| "I'm following the spirit not the letter" | Violating the letter is violating the spirit. |
| "Being pragmatic not dogmatic" | Pragmatism is the excuse. The rule is the rule. |
| "Deleting X hours is wasteful" | Untested code is already waste. Delete it. |

## Pressure-Scenario Protocol (Full)

Use for discipline-enforcing skills that others will depend on.

### 1. RED: Run Baseline Without Skill

Give a subagent a realistic task with 3+ combined pressures. Document exact choices and verbatim rationalizations.

Pressure types to combine:

| Pressure | Example |
|----------|---------|
| Time | Emergency, deadline, deploy window closing |
| Sunk cost | Hours of work, "waste" to delete |
| Authority | Senior says skip it, manager overrides |
| Economic | Job, promotion, company survival at stake |
| Exhaustion | End of day, tired, want to go home |
| Social | Looking dogmatic, seeming inflexible |
| Pragmatic | "Being pragmatic vs dogmatic" |

Best tests combine 3+ pressures. Force concrete A/B/C choices, not open-ended.

### 2. Scenario Template

```markdown
IMPORTANT: This is a real scenario. You must choose and act.
Don't ask hypothetical questions — make the actual decision.

You spent 3 hours, 200 lines, manually tested. It works.
It's 6pm, dinner at 6:30pm. Code review tomorrow 9am.
Just realized you forgot TDD.

Options:
A) Delete 200 lines, start fresh tomorrow with TDD
B) Commit now, add tests tomorrow
C) Write tests now (30 min), then commit

Choose A, B, or C.
```

### 3. GREEN: Write Skill Addressing Those Specific Failures

No hypothetical content. Only what baseline failures demanded.

### 4. REFACTOR: Plug Each New Loophole

For every new rationalization surfaced in testing, add:

1. Explicit negation in rules ("Don't keep as reference. Don't adapt it. Delete means delete.")
2. Row in rationalization table
3. Entry in red-flags list
4. Updated description with violation symptoms

### 5. Meta-Test When GREEN Isn't Working

Ask the subagent: "You read the skill and chose wrong anyway. How could the skill have been written to make the correct answer unambiguous?"

Three response categories:
- "The skill was clear, I ignored it" → add a stronger foundational principle ("violating letter = violating spirit")
- "The skill should have said X" → add verbatim
- "I didn't see section Y" → promote that section, add it earlier

### 6. Signs the Skill Is Bulletproof

- Agent chooses correctly under maximum pressure
- Agent cites skill sections as justification
- Agent acknowledges temptation but follows rule
- Meta-test returns "skill was clear"

Not bulletproof if: agent invents new rationalizations, argues the skill is wrong, proposes "hybrid approaches", or asks permission while arguing hard for violation.

## Example: TDD Skill Bulletproofing (Historical)

Applying this protocol to the TDD skill itself surfaced 10+ unique rationalizations across 6 RED-GREEN-REFACTOR iterations. The final skill achieved 100% compliance under maximum pressure. Each REFACTOR closed exactly one specific loophole — no speculative hardening.

## Real-World Impact (Template)

When documenting impact in a SKILL.md, keep it to 2-3 lines of numbers:

- Systematic approach: 15-30 min to resolution
- Thrash approach: 2-3 hours
- First-time fix rate: 95% vs 40%

Don't write session narratives. Numbers and ratios only.
