---
name: pwddstack:ship
description: |
  Ship workflow: merge base branch, run tests, audit coverage, multi-specialist code review,
  bump version, update CHANGELOG, create bisectable commits, push, create PR.
  Non-interactive — the user said ship, so DO IT. Only stop for merge conflicts,
  test failures, or review findings requiring judgment.
  Use when: "ship", "ship it", "create a PR", "push this up", "get it deployed".
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - Agent
  - AskUserQuestion
  - WebSearch
---

# /ship — Ship It

Non-interactive shipping pipeline. The user said `/ship` — run straight through and output the PR URL at the end.

**Only stop for:** merge conflicts, in-branch test failures, review findings requiring user judgment, MINOR/MAJOR version bumps.

**Never stop for:** uncommitted changes (include them), version choice for PATCH (auto-pick), CHANGELOG content (auto-generate), commit messages (auto-write).

## Step 0: Detect Base Branch

```bash
# Try GitHub first
gh pr view --json baseRefName 2>/dev/null || gh repo view --json defaultBranchRef 2>/dev/null
# Fallback
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null || echo "main"
```

## Step 1: Pre-flight

1. If on base branch: **abort** — "You're on main. Create a feature branch first."
2. `git status` — include all uncommitted changes
3. `git diff <base>...HEAD --stat` and `git log <base>..HEAD --oneline`
4. Display what's about to ship

## Step 2: Merge Base Branch

```bash
git fetch origin <base> && git merge origin/<base> --no-edit
```

Auto-resolve simple conflicts (VERSION, CHANGELOG ordering). Stop for complex conflicts.

## Step 3: Run Tests

Run test suites. Classify failures:

- **In-branch** (your code broke it): STOP. Fix before shipping.
- **Pre-existing**: offer to fix, add TODO, or skip.

## Step 4: Test Coverage Audit

Trace every codepath changed in the diff. Draw coverage diagram:

```
CODE PATH COVERAGE
===========================
[+] src/services/billing.ts
    ├── processPayment()
    │   ├── [TESTED] Happy path — billing.test.ts:42
    │   └── [GAP]    Network timeout — NO TEST

COVERAGE: 5/13 paths tested (38%)
```

- Generate tests for uncovered paths (match existing conventions)
- Minimum 60%, target 80%
- When coverage audit finds changed code with no test: write a regression test. No asking.

## Step 5: Pre-Landing Review

Two passes over `git diff origin/<base>`:

**Pass 1 (CRITICAL):** SQL & data safety, LLM output trust boundaries, auth/authz
**Pass 2 (INFORMATIONAL):** Code quality, naming, structure

Classify findings as **AUTO-FIX** or **ASK**:
- Auto-fix all AUTO-FIX items silently
- Present ASK items in one batch to user
- If any fixes applied: commit as `fix: pre-landing review fixes`

**Confidence gate:**
- 9-10: show normally
- 7-8: show normally
- 5-6: show with caveat
- 3-4: appendix only
- 1-2: suppress

## Step 6: Specialist Reviews (parallel)

Select specialists based on what changed:

- **Always (50+ lines):** Testing, Maintainability
- **If auth/backend:** Security
- **If frontend:** Performance, Design
- **If migrations:** Data Migration
- **If API changes:** API Contract

Dispatch ALL selected specialists in parallel via Agent tool. Each produces findings with severity, confidence, file:line, fix suggestion.

Dedup by fingerprint. Multi-specialist confirmation = boost confidence.

**PR Quality Score:** `max(0, 10 - (critical * 2 + info * 0.5))`

## Step 7: Adversarial Review (200+ line diffs)

Dispatch a fresh Agent subagent: "Think like an attacker and chaos engineer. Find edge cases, race conditions, security holes, resource leaks, failure modes, silent data corruption."

## Step 8: Version Bump

Auto-decide from diff:
- **PATCH:** < 500 lines, no feature signals
- **MINOR:** feature signals (new routes, migrations, new modules) OR 500+ lines — **ASK user**
- **MAJOR:** breaking changes — **ASK user**

Feature signals: new route files, new DB migrations, branch name `feat/`.

## Step 9: CHANGELOG

1. List every commit on the branch
2. Read the full diff
3. Group: `### Added`, `### Changed`, `### Fixed`, `### Removed`
4. Cross-check: every commit maps to at least one bullet
5. Voice: lead with what the user can now DO

## Step 10: Commit (bisectable chunks)

Create small, logical commits ordered: infrastructure -> models/services -> controllers/views -> VERSION+CHANGELOG.

Rules:
- Model + its tests = same commit
- Each commit must be independently valid
- Only final commit gets version tag and co-author trailer

## Step 11: Verification Gate

**Iron Law: No completion claims without fresh verification evidence.**

If ANY code changed since Step 3: re-run tests. Paste fresh output.

## Step 12: Push + PR

```bash
git push -u origin <branch>
```

Check if PR exists (`gh pr view`). Update if exists, create if not.

**PR body includes:**
- What changed (summary)
- Test coverage audit results
- Review findings summary
- PR Quality Score

Output the PR URL.
