---
name: pwddstack:investigate
description: |
  Systematic debugging with root cause investigation. Four phases: investigate, analyze,
  hypothesize, implement. Iron Law: no fixes without root cause. Scope-locked editing.
  3-strike escalation rule. Produces structured debug report.
  Use when: "debug this", "fix this bug", "why is this broken", "investigate this error",
  "root cause analysis", "it was working yesterday".
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
  - WebSearch
---

# /investigate — Systematic Debugging

## The Iron Law

**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.**

Fixing symptoms creates whack-a-mole debugging. Every fix that doesn't address root cause makes the next bug harder to find.

---

## Phase 1: Root Cause Investigation

Gather context before forming any hypothesis.

1. **Collect symptoms:** Read error messages, stack traces, reproduction steps. If insufficient, ask ONE question.
2. **Read the code:** Trace the code path from symptom back to potential causes. Grep for all references.
3. **Check recent changes:** `git log --oneline -20 -- <affected-files>`. Regression = root cause is in the diff.
4. **Reproduce:** Can you trigger the bug deterministically? If not, gather more evidence.

Output: **"Root cause hypothesis: ..."** — a specific, testable claim about what is wrong and why.

### Scope Lock

After forming hypothesis, lock edits to the affected module. Tell user: "Edits restricted to `<dir>/` for this debug session."

## Phase 2: Pattern Analysis

Check if this bug matches a known pattern:

| Pattern | Signature | Where to look |
|---------|-----------|---------------|
| Race condition | Intermittent, timing-dependent | Concurrent access to shared state |
| Nil/null propagation | TypeError, undefined is not a function | Missing guards on optional values |
| State corruption | Inconsistent data, partial updates | Transactions, callbacks, hooks |
| Integration failure | Timeout, unexpected response | External API calls, service boundaries |
| Configuration drift | Works locally, fails in prod | Env vars, feature flags, DB state |
| Stale cache | Shows old data, fixes on clear | Redis, CDN, browser cache |

Also check:
- `git log` for prior fixes in the same area — recurring bugs = architectural smell
- **External search:** If no pattern match, WebSearch for `"{framework} {sanitized error type}"`. Strip hostnames, IPs, file paths, SQL, customer data before searching.

## Phase 3: Hypothesis Testing

**Before writing ANY fix, verify your hypothesis.**

1. Add a temporary log/assertion at the suspected root cause. Run reproduction. Does evidence match?
2. If wrong: sanitize the error and search. Return to Phase 1.
3. **3-strike rule:** If 3 hypotheses fail, STOP. Ask user:
   ```
   3 hypotheses tested, none match. This may be architectural.
   A) Continue — new hypothesis: [describe]
   B) Escalate for human review
   C) Add logging and wait — instrument the area, catch it next occurrence
   ```

**Red flags — slow down:**
- "Quick fix for now" — there is no "for now." Fix it right or escalate.
- Proposing a fix before tracing data flow — you're guessing.
- Each fix reveals new problems — wrong layer, not wrong code.

## Phase 4: Implementation

Once root cause is confirmed:

1. **Fix the root cause, not the symptom.** Smallest change that eliminates the actual problem.
2. **Minimal diff:** Fewest files, fewest lines. No refactoring adjacent code.
3. **Regression test:**
   - Fails WITHOUT the fix (proves test is meaningful)
   - Passes WITH the fix (proves fix works)
4. **Run full test suite.** Paste output. No regressions allowed.
5. **If fix touches >5 files:** flag blast radius, ask user to confirm.

## Phase 5: Verification & Report

**Fresh verification:** Reproduce the original scenario and confirm it's fixed. Not optional.

```
DEBUG REPORT
════════════════════════════════════════
Symptom:         [what the user observed]
Root cause:      [what was actually wrong]
Fix:             [what was changed, file:line references]
Evidence:        [test output, reproduction showing fix works]
Regression test: [file:line of new test]
Related:         [prior bugs in same area, architectural notes]
Status:          DONE | DONE_WITH_CONCERNS | BLOCKED
════════════════════════════════════════
```

- **DONE** = root cause found, fix applied, regression test written, all tests pass
- **DONE_WITH_CONCERNS** = fixed but cannot fully verify (intermittent, needs staging)
- **BLOCKED** = root cause unclear after investigation, escalated
