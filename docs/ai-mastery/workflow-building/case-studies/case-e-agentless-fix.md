# Case E — Agentless Bug-Fix Pipeline

> **Thời lượng:** 3-4h | **Pattern:** D (Agentless) pure form | **Prereq:** Module 1-3 + Case A

**Deep dive:** Implement UIUC's Agentless pipeline for Android bug-fix. **No agent loop.** Fixed 2-phase: localize → repair with multi-candidate + test filter.

---

## 1. Objective

> *"Given a bug description + reproducible failing test, the workflow shall localize the fault (file → class → function), generate 5 patch candidates in parallel, filter to only those that make the test pass, and pick the minimum-diff candidate."*

**Why pure Agentless:**
- Lower cost than agent loop (27% SWE-bench Lite at cheapest cost per UIUC paper)
- Deterministic (same input → same candidate class)
- Fast (parallel generation vs sequential exploration)

---

## 2. EARS acceptance criteria

### Ubiquitous
- The pipeline shall require a failing test as ground-truth gate
- The pipeline shall cap candidate count at 5 (cost control)
- The pipeline shall never modify the failing test itself (ground truth integrity)

### Event-driven
- When invoked with bug description + test path, the pipeline shall start Phase 1 localization
- When Phase 1 produces target function, the pipeline shall start Phase 2 repair (parallel 5 candidates)
- When all 5 candidates evaluated, the pipeline shall rank by (pass_count desc, diff_lines asc)

### State-driven
- While test coverage for target < 50%, the pipeline shall warn: "ground truth weak, review carefully"

### Unwanted
- If zero candidates pass the test, the pipeline shall surface to user with Phase 1 context + 5 failed diffs
- If > 5 candidates would be generated, the pipeline shall cap at 5 (do not scale cost)
- If Phase 1 can't localize to ≤ 3 files, the pipeline shall ask user to narrow scope

---

## 3. Decomposition DAG (pipeline, no exploration)

```
[Input: {bug_desc, failing_test_path}]
     │
     ▼
┌────────── Phase 1: Localization (deterministic) ──────────┐
│                                                            │
│  [Read failing test]                                       │
│         │                                                  │
│         ▼                                                  │
│  [Extract: what function is being tested? Hot keywords]    │
│         │                                                  │
│         ▼                                                  │
│  [Grep codebase for keywords + function references]        │
│         │                                                  │
│         ▼                                                  │
│  [Rank files by hit density, top 3]                        │
│         │                                                  │
│         ▼                                                  │
│  [Read top 3 files, narrow to 1 function]                  │
│         │                                                  │
│         ▼                                                  │
│  [Output: {file, function, surrounding_context}]           │
└────────────┬───────────────────────────────────────────────┘
             │
             ▼
┌────────── Phase 2: Repair (parallel multi-candidate) ────────┐
│                                                               │
│  Spawn 5 fresh subagents in parallel:                         │
│                                                               │
│    Agent 1: prompt = "Fix X. Approach: null check"            │
│    Agent 2: prompt = "Fix X. Approach: boundary check"        │
│    Agent 3: prompt = "Fix X. Approach: exception handling"    │
│    Agent 4: prompt = "Fix X. Approach: input validation"      │
│    Agent 5: prompt = "Fix X. Approach: refactor logic"        │
│                                                               │
│  Each returns: {diff, rationale}                              │
│                                                               │
│         │                                                     │
│         ▼                                                     │
│  For each diff:                                               │
│    Apply to scratch copy                                      │
│    Run failing_test                                           │
│    Run full test suite (regression check)                     │
│    Record: {pass_target: bool, regression: bool, diff_lines}  │
│                                                               │
│         │                                                     │
│         ▼                                                     │
│  Filter: pass_target=true AND regression=false                │
│         │                                                     │
│         ▼                                                     │
│  Rank: by diff_lines ascending (prefer minimal diff)          │
│         │                                                     │
│         ▼                                                     │
│  Output: best candidate OR "no patch passes"                  │
└────────────┬──────────────────────────────────────────────────┘
             │
             ▼
     [Apply best to working tree]
             │
             ▼
     [Show diff, ask user approve → commit]
```

---

## 4. Architecture — Pattern D pure

Why pure Agentless here (vs Case C hybrid):
- Case C classifies ANR patterns (6 options) — some decisions
- Case E has NO decisions beyond "which candidate wins" — purely mechanical

Comparison:
| Dimension | Agent loop | Agentless (this) |
|-----------|-----------|------------------|
| Exploration | Yes, model decides | No, pipeline fixed |
| Cost | $0.60-2.00/run (varied) | $0.08-0.15/run (fixed) |
| Latency | Variable (5-30 min) | Predictable (5-10 min) |
| Determinism | Low (different runs → different approaches) | High (same inputs → similar candidate class) |
| When to use | Novel feature, exploration needed | Narrow bug, test exists |

---

## 5. Tool Table

| Subtask | Tool |
|---------|------|
| Parse failing test | **Read tool** |
| Grep codebase | **Grep tool** |
| Narrow files | Claude native |
| Read target file | **Read tool** |
| Spawn 5 parallel candidates | **5 `Agent` calls (fresh, parallel in 1 message)**, each in its own `git worktree` so edits don't collide |
| Apply patch to scratch copy | Each worktree **is** the scratch copy — no stash needed |
| Run tests on each | **Custom android-mcp `gradle_task`** (from Case D), executed inside each worktree |
| Rank | Claude native |
| Apply winner | **Edit / Write** |
| Commit | Bash |

---

## 6. Failure modes

| Failure | Guard-rail |
|---------|-----------|
| Zero candidates pass | Surface Phase 1 context + 5 diffs to user, suggest different approach (e.g., broader refactor) |
| All candidates same approach (clone) | Spawn with explicit different "approach:" hints |
| Fix candidate modifies test | Reject candidates that touch `*/test/**` files |
| Regression (other test fails) | Filter step rejects; prefer non-regressing candidate |
| Phase 1 localizes wrong function | User override: `--target <file:function>` |
| Test suite slow (10+ min per candidate) | Parallel test exec (if gradle allows) or reduce candidates to 3 |

---

## 7. Observability

```jsonl
{"phase":"start","bug":"NullPointerException in LoginViewModel on empty email","test":"LoginViewModelTest.kt#emptyEmail","run_id":"ag-01"}
{"phase":"phase1_localize","files":["LoginViewModel.kt","LoginUseCase.kt","EmailValidator.kt"],"narrowed":"LoginViewModel.kt","function":"validateInput"}
{"phase":"phase2_spawn","candidates":5,"approaches":["null-check","boundary","exception","validation","refactor"]}
{"phase":"candidate_eval","candidate":1,"pass_target":false,"diff_lines":8}
{"phase":"candidate_eval","candidate":2,"pass_target":true,"regression":false,"diff_lines":5}
{"phase":"candidate_eval","candidate":3,"pass_target":true,"regression":false,"diff_lines":12}
{"phase":"candidate_eval","candidate":4,"pass_target":false,"diff_lines":15}
{"phase":"candidate_eval","candidate":5,"pass_target":true,"regression":true,"diff_lines":45}
{"phase":"rank","winner":2,"rationale":"min diff among passing non-regression"}
{"phase":"end","success":true,"duration_s":320,"cost_usd":0.11}
```

Metrics:
- Phase 1 accuracy (user confirms localization correct?)
- Phase 2 success rate (any candidate passes?)
- Avg cost per run
- Avg wall-clock (should be < 10 min)

---

## 8. Implementation

See [skills/android-agentless-fix/SKILL.md](../skills/android-agentless-fix/SKILL.md) for full SKILL.

### Setup
```bash
# Prereq: android-mcp from Case D
# Prereq: failing test is reproducible

# Install skill
mkdir -p .claude/skills/android-agentless-fix
cp <repo>/docs/ai-mastery/workflow-building/skills/android-agentless-fix/SKILL.md .claude/skills/android-agentless-fix/

# Invoke
> /android-agentless-fix bug="NullPointerException in LoginViewModel on empty email" test="app/src/test/java/.../LoginViewModelTest.kt#emptyEmail"
```

### Isolation via git worktrees (critical)

Without isolation, 5 parallel agents editing `LoginViewModel.kt` stomp on each other. The skill (or a wrapper) MUST set up a worktree per candidate:

```bash
# Setup (done by skill before spawning agents)
for i in 1 2 3 4 5; do
  git worktree add "../.agentless-candidate-$i" HEAD
done

# Each agent is invoked with --cwd pointing to its worktree
claude -p "$CANDIDATE_PROMPT_1" --cwd ../.agentless-candidate-1 &
claude -p "$CANDIDATE_PROMPT_2" --cwd ../.agentless-candidate-2 &
# ... 3, 4, 5
wait

# Evaluate each
for i in 1 2 3 4 5; do
  (cd "../.agentless-candidate-$i" && ./gradlew testDebugUnitTest --tests "$TARGET_TEST" --console=plain)
done

# Apply winner's diff to real tree, cleanup losers
cd "../.agentless-candidate-$WINNER" && git diff HEAD > /tmp/winner.patch
cd - && git apply /tmp/winner.patch

for i in 1 2 3 4 5; do
  git worktree remove --force "../.agentless-candidate-$i"
done
```

This is what makes "parallel candidates" actually parallel — see Module 3.5 for worktree rationale.

### Shell wrapper (alternative to Claude Code skill)

```bash
#!/bin/bash
# agentless-fix.sh — skeleton shell wrapper
# Usage: ./agentless-fix.sh "bug description" path/to/test

set -euo pipefail
BUG="$1"
TEST_PATH="$2"
CANDIDATES=5

# Phase 1: localize (via Claude Code non-interactive)
TARGET_JSON=$(claude -p "Localize: $BUG. Related test: $TEST_PATH. Output JSON: {file, function}." --output-format json)

# Phase 2: generate candidates in parallel
mkdir -p .scratch/candidates
for i in $(seq 1 $CANDIDATES); do
  (
    APPROACH=$(jq -r ".[$((i-1))]" approaches.json)
    DIFF=$(claude -p "Fix: $BUG in $TARGET_JSON. Approach: $APPROACH. Output diff only." --output-format text)
    echo "$DIFF" > .scratch/candidates/$i.diff
  ) &
done
wait

# Phase 3: evaluate each
for i in $(seq 1 $CANDIDATES); do
  git stash
  git apply .scratch/candidates/$i.diff
  ./gradlew test --tests "$TEST_PATH" && echo "$i:pass" >> .scratch/results.txt || echo "$i:fail" >> .scratch/results.txt
  git checkout .
  git stash pop || true
done

# Phase 4: pick winner (min diff among passing)
# ...
```

---

## 9. Verify

### Test scenarios

| # | Scenario | Expected |
|---|----------|----------|
| 1 | Simple NPE fix, 1 obvious approach | 3-5 candidates pass, min-diff wins |
| 2 | Bug needs broader refactor | 0-1 candidates pass → surface to user |
| 3 | Test unclear which function | Phase 1 asks user for `--target` |
| 4 | Candidate modifies test | Filter rejects, doesn't ship |
| 5 | Regression in another test | Filter rejects regressing candidate |

---

## 10. Retrospective

Example:
```markdown
Over 15 real bugs:
- 11 fixed successfully (73%)
- 3 "no candidate passes" → user manually fixed
- 1 wrong localization (fixed in v2 with `--target` override)

Avg cost: $0.13/run vs ~$0.80/run on comparable agent-loop skill. 6x cheaper.
Avg wall-clock: 6.5 min vs 15-25 min on agent loop. Faster.

v2 changes:
- Added "approach catalog" with 8 approaches (was 5) — more diversity
- Added `--target file:function` override for user-guided Phase 1
- Added regression filter (initially missed; 1 case broke unrelated test)
```

---

## 🎤 Pv talking point

*"I implemented the UIUC Agentless 2-phase pipeline for Android bug-fix — localize then repair with 5 parallel candidates filtered by test. 73% real-bug success rate, 6x cheaper than agent-loop approach (~$0.13/run), deterministic. Key design choice: test is the ground truth, pipeline is mechanical, no agent exploration. Published implementation on GitHub."*

---

## 🔗 Cross-reference

- [Module 6 Pattern 7 Agentless](../module-6-industry.md#pattern-7--agentless-2-phase-pipeline)
- Skill: [skills/android-agentless-fix/SKILL.md](../skills/android-agentless-fix/SKILL.md)
- UIUC Agentless paper: https://arxiv.org/html/2407.01489v1
