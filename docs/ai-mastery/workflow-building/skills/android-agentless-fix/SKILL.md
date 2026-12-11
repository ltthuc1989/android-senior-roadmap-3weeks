---
name: android-agentless-fix
description: Fix a reproducible Android bug using the UIUC Agentless 2-phase
  pipeline — localize the fault (file → class → function), generate 5 parallel
  patch candidates, filter by test-pass, pick the minimum-diff winner. Use when
  the user says "fix bug: <description>", "/android-agentless-fix", or provides
  a reproducible failing test with intent to fix the production code.
allowed-tools:
  - Read
  - Edit
  - Write
  - Grep
  - Bash
  - Agent
  - mcp__android-mcp__*
---

# Skill: android-agentless-fix

Implements the Agentless pattern from the UIUC paper
(https://arxiv.org/html/2407.01489v1). **No agent exploration loop.** Fixed
2-phase pipeline. Pure Pattern D (Module 2).

Why pure Agentless:
- 27% SWE-bench Lite at lowest cost of open-source agents (per paper)
- Deterministic (same input → similar candidate class)
- Cheap (no exploration — ~$0.10-0.15/run)

## When invoked

Parse from args or user message:
- `bug` — description of the bug (e.g., "NPE in LoginViewModel on empty email")
- `test` — path or test name of the FAILING test that reproduces the bug
- `--target file:function` (optional) — user override for Phase 1

If `test` not provided: ask *"Need a failing test to use as ground truth. Can you
provide a test path or name?"* Wait. Do NOT proceed without ground-truth test.

## Pre-flight

1. Verify test fails: `./gradlew :app:testDebugUnitTest --tests "<TEST>" --console=plain`
   - If test passes: STOP. "Test must be RED to serve as ground truth for repair."
   - If test errors (compile fail etc.): STOP. "Test must run (even if assertion fails)."
2. Working tree clean (`git status`)
3. Note baseline passing tests (for regression check later)

## Phase 1 — Localization (deterministic, no agent exploration)

### Step 1.1 — Read the failing test
Identify what function/feature under test.

### Step 1.2 — Extract hot keywords
From test name, test body, bug description, pull keywords (identifiers, exception
types, method names).

### Step 1.3 — Grep codebase
Use `Grep` tool on each keyword. Collect file+line hits.

### Step 1.4 — Rank files by hit density
Count keyword hits per file. Top 3 wins.

### Step 1.5 — Narrow to 1 function
Read top 3 files. Find the function most likely source. Prefer:
- Function referenced by test's class-under-test
- Function containing exception source
- Smallest function that could cause the symptom

### Step 1.6 — Output (user review opportunity)
```
Phase 1 result:
- Target file: <file>
- Target function: <function>
- Lines: <start-end>
- Confidence: <high/medium/low>
```

If `--target` flag set, skip Steps 1.2-1.5 and use user's override.

## Phase 2 — Repair (parallel multi-candidate)

### Step 2.1 — Spawn 5 candidates in PARALLEL

In a single message, make 5 `Agent` tool calls (type: `fresh` for independence).

Approach catalog (pick 5 diverse ones based on bug type):

1. **Null/empty check** — add validation before dereference
2. **Boundary / bounds check** — index/range guard
3. **Exception handling** — wrap in try/catch with recovery
4. **Input validation** — validate function args at entry
5. **Default value / fallback** — provide safe default when input invalid
6. **State check** — verify object state before operation
7. **Thread / coroutine** — move blocking op off main
8. **Refactor logic** — restructure the function (biggest change, last resort)

Each agent prompt:
```
You are a senior Android engineer applying a minimal fix.

Bug: <desc>
Failing test: <test path + test body>
Target file + function: <from Phase 1>

Approach for this candidate: <approach name from catalog>
Approach description: <1-2 sentences>

Output ONLY the unified diff for the target function. No prose. No test changes.
```

### Step 2.2 — Apply + evaluate each candidate

For each candidate 1..5, in sequence (not parallel — git state):

```bash
# Stash any current state
git stash -u

# Try candidate
git apply <candidate-N.diff> 2>&1 | tee .scratch/apply-N.log

# Reject if:
#  - apply failed
#  - diff touches *test* files (ground truth integrity)

# If applied cleanly:
./gradlew :app:testDebugUnitTest --tests "<TEST>" --console=plain
# Record: pass_target (bool)

# Full suite (regression check)
./gradlew :app:testDebugUnitTest --console=plain
# Record: regression (bool — any previously passing test now fails?)

# Record diff size
git diff --shortstat

# Reset for next candidate
git checkout .
```

### Step 2.3 — Rank + filter

Filter: `pass_target == true AND regression == false AND !touched_tests`

Rank survivors by: `diff_lines ASC` (prefer minimum change).

### Step 2.4 — Handle no-winner case

If filtered list empty:
- Surface Phase 1 context
- Show all 5 candidates + their failure reason
- Ask user: *"No candidate passes. Approaches tried: [list]. Would you like a
  different approach, broader refactor, or manual investigation?"*
- STOP — do NOT apply random candidate.

## Phase 3 — Apply winner

### Step 3.1 — Show diff to user
Print the winning diff. Ask: *"Apply? (y/n)"*

### Step 3.2 — Apply + commit (on y)
```bash
git apply <winner.diff>
git add <touched files>
git commit -m "fix: <bug one-line summary>

Approach: <approach name>
Target: <file>::<function>
Ground truth: <test path>

Refs: Agentless pipeline (UIUC 2024)"
```

### Step 3.3 — Log
```jsonl
{"ts":"...","skill":"android-agentless-fix","phase":"end","success":true,"approach":"<name>","diff_lines":<N>,"candidates_evaluated":5,"candidates_passing":<M>}
```

## Safety rules (absolute)

- NEVER modify test files (ground truth integrity)
- NEVER add new library dependencies (scope control)
- NEVER cascade fix (if winner breaks OTHER tests, STOP — don't try to "fix the fix")
- NEVER exceed 5 candidates (cost cap)
- NEVER proceed without a failing test (no ground truth = no Agentless)

## Dependencies

- `android-mcp` custom server ([Case D](../../case-studies/case-d-custom-mcp.md)) for gradle_task
  (OR Bash with `./gradlew`)
- Failing test reproducible on first invocation
- `git` working tree clean before invoke

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| All 5 candidates fail target test | Phase 1 localized wrong function | Use `--target` to override |
| Some pass but all regress | Surrounding code brittle; approach too aggressive | Pick approach 1-4 (gentle) over 7-8 (refactor) |
| Phase 1 says "low confidence" | Bug description too vague | Provide more context, or `--target` manually |
| Zero candidates generate | Approach prompt unclear | Check approach catalog, prefer specific over generic |

## CHANGELOG

### v0.1 — 2026-12-11
- Initial implementation.
- 5 candidate cap, 8-approach catalog.
- Rejects test-modifying candidates.
- Pure UIUC Agentless pattern, no agent exploration.

<!-- Add entries as you iterate -->
