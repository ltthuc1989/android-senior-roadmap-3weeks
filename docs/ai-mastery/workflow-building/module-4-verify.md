# Module 4 — Verify + Iterate

> **Thời lượng:** 3-4h | **Mục tiêu:** Workflow của bạn có test cases, có log, có cơ chế iterate dựa trên dữ liệu — không "tôi thấy nó chạy OK".

**Mantra:** *"Ship it when you can show it works — not when you feel it works."*

---

## 4.1 — Test cases design

### What
Với mỗi workflow, viết **≥ 3 loại test case** trước khi ship.

### 3 loại

| Loại | Mục đích | Số lượng tối thiểu |
|------|----------|---------------------|
| **Positive** | Happy path, expected input → expected output | 1-2 |
| **Negative** | Expected input → expected failure (graceful) | 2-3 |
| **Edge** | Unusual input, boundary conditions | 2-4 |

### Example — Test cases cho `jira-to-pr` skill

| # | Loại | Input | Expected |
|---|------|-------|----------|
| 1 | Positive | `PROJ-100` (clear ticket, small scope) | Branch created, PR opened within 20 min |
| 2 | Negative | `PROJ-999` (nonexistent ticket) | "Ticket not found" message, no branch created |
| 3 | Negative | `PROJ-101` (ticket description < 50 words, no AC) | Skill pauses, asks for clarification |
| 4 | Edge | Ticket requires modifying 50+ files | Skill asks user confirmation (per guard-rail) |
| 5 | Edge | Working tree not clean | Skill aborts, asks user to commit/stash first |
| 6 | Edge | Already on branch `feat/PROJ-100` | Skill reuses, doesn't error |
| 7 | Edge | Tests fail twice (Round 1 + Round 2) | Skill stops, reverts, surfaces to user |
| 8 | Edge | `gh` CLI not authenticated | Skill detects, asks user to `gh auth login` first |

### Dry-run first — mandatory

**Before any workflow goes live with real side-effects**, run ≥ 5 dry-runs covering positive + negative + edge.

Dry-run = workflow executes logic BUT:
- No git commit
- No `git push`
- No PR open
- No file write (or write to `.scratch/` instead of real paths)
- Print "would do X" instead

Implement in SKILL body:
```markdown
When invoked:
- If args do NOT include `--apply`, operate in dry-run:
  - Fetch ticket (real)
  - Analyze (real)
  - Print the plan
  - Print "DRY-RUN: would create branch 'feat/X', would modify files [A, B, C], would run tests, would push, would open PR"
  - Exit
- If `--apply`, execute all steps for real.
```

### Common mistakes
- ❌ Chỉ test positive — không bao giờ phát hiện edge case
- ❌ Dry-run optional, mặc định `--apply` → "fat finger" ship
- ❌ Test cases không reproducible (vd: "test on my local Jira") → không ai verify được

### Exercise 4.1
Viết test case table (format trên) cho **1 workflow của bạn**. Ít nhất 1 positive + 3 negative + 3 edge.

---

## 4.2 — Log & run

### Baseline logging (từ Module 2.6, 3.4)

`.claude/settings.json` có PostToolUse hook ghi `.claude/log/tool-calls.jsonl`.

### Workflow-specific logging

Thêm log lines trong SKILL body:
```markdown
When starting:
- Append to .claude/log/<skill-name>.jsonl:
  {"ts": "...", "skill": "jira-to-pr", "phase": "start", "ticket": "<id>"}

When finishing (success or fail):
- Append:
  {"ts": "...", "skill": "jira-to-pr", "phase": "end", "success": true/false,
   "duration_s": <N>, "files_touched": <count>, "pr_url": "<url_or_null>"}
```

### Metrics schema

```jsonl
{"ts":"2026-12-11T10:00:00Z","skill":"jira-to-pr","phase":"start","ticket":"PROJ-123","run_id":"r-001"}
{"ts":"2026-12-11T10:00:12Z","skill":"jira-to-pr","phase":"fetch","duration_ms":1200,"run_id":"r-001"}
{"ts":"2026-12-11T10:00:45Z","skill":"jira-to-pr","phase":"design","duration_ms":12000,"run_id":"r-001"}
{"ts":"2026-12-11T10:18:03Z","skill":"jira-to-pr","phase":"end","success":true,"duration_s":1083,"files_touched":5,"pr_url":"https://...","run_id":"r-001"}
```

### Analysis one-liners

```bash
# Avg duration
jq -s 'map(select(.phase=="end")) | map(.duration_s) | add/length' .claude/log/jira-to-pr.jsonl

# Success rate
jq -s 'map(select(.phase=="end")) | {total: length, success: map(select(.success)) | length}' .claude/log/jira-to-pr.jsonl

# P95 duration
jq -s 'map(select(.phase=="end") | .duration_s) | sort | .[length*0.95|floor]' .claude/log/jira-to-pr.jsonl

# Which phase slowest
jq -s 'group_by(.phase) | map({phase: .[0].phase, avg_ms: (map(.duration_ms // 0) | add/length)})' .claude/log/jira-to-pr.jsonl
```

### Replay from log

Lưu đủ info để reproduce:
- `run_id` để correlate
- Input args
- MCP server versions used
- Model name (nếu switch model)

Khi workflow fail, grab run_id → re-run với cùng input + verbose logging để debug.

### Common mistakes
- ❌ Log quá verbose → parse không nổi, fill disk
- ❌ Log thiếu `run_id` → không correlate lines
- ❌ Log vào `stdout` thay vì file → mất khi session đóng

### Exercise 4.2
Chạy workflow (hoặc skill Module 3) 5 lần. `jq` ra:
- Avg duration
- Success rate
- Slowest phase

---

## 4.3 — Iterate

### Workflow v1 → v2 cycle

```
Chạy v1 → Log → Fail analysis → Classify → Fix (prompt / tool / guard-rail) → Document → v2
```

### Failure classification

Mỗi failed run, classify:

| Loại | Dấu hiệu | Fix |
|------|----------|-----|
| **Prompt issue** | Claude understand sai, nhưng tool stack OK | Edit SKILL body — làm rõ hơn, thêm example |
| **Tool issue** | Tool fail (MCP timeout, `gh` error) | Upgrade tool, add retry, swap tool |
| **Guard-rail missing** | Claude did something harmful | Add hook / rule |
| **Scope wrong** | Workflow không phù hợp cho objective | Re-design (quay lại Module 2) |

### Change log pattern

Bottom of mỗi `SKILL.md`:

```markdown
## CHANGELOG

### v0.3 — 2026-12-15
- Fix: added `--dry-run` as default (was buggy — ran real on first invoke)
- Fix: max CI rounds now 2 (was unlimited → infinite loop case)

### v0.2 — 2026-12-13
- Added: clarify question when ticket < 50 words
- Added: hook block force-push
- Measure: 15 real runs, 12 success (80%)

### v0.1 — 2026-12-11
- Initial. 3 dry-runs passed on PROJ-100, 101, 102.
```

### Pattern: A/B per change

Khi fix prompt, run 5 lần với v1 prompt và 5 lần với v2 prompt (cùng test case). So sánh success rate + duration. Chỉ ship v2 nếu đo lường được improvement.

### Common mistakes
- ❌ Change prompt based on 1 failed run → noise, not signal
- ❌ Không record change log → quên đã fix gì, repeat bug
- ❌ Fix bằng cách ẩn error (try/catch swallow) → silent fail

### Exercise 4.3
Chạy skill Module 3 với 1 ambiguous input. Classify failure. Apply fix. Re-run. Document changelog.

---

## 4.4 — Measure productivity (the real one)

> **CẢNH BÁO:** Đừng dùng "3x faster" hoặc "saved 50% time" nếu không có baseline + controls. Pv Grab sẽ hỏi methodology — nếu bạn trả lời không có → signal junior.

### 4 framework valid

#### 1. SPACE framework

Microsoft Research + GitHub (2021, still gold standard).

| Dimension | Metric example |
|-----------|----------------|
| **S**atisfaction | Weekly self-report 1-5, "I'm happy with workflow" |
| **P**erformance | Feature delivery count / week |
| **A**ctivity | PRs opened / week, commits / week |
| **C**ommunication | Code review turnaround time |
| **E**fficiency | Flow state hours / week, interruption count |

**Caveat:** Activity alone misleading (more PRs ≠ more value). SPACE requires multiple dims.

#### 2. DORA metrics

DevOps Research Assessment (now Google).

| Metric | Elite | High | Medium | Low |
|--------|-------|------|--------|-----|
| Deployment frequency | Multiple/day | Weekly | Monthly | <Monthly |
| Lead time for change | <1 hour | 1 day-1 week | 1 week-1 month | >1 month |
| Change failure rate | 0-15% | 16-30% | 16-30% | 16-30% |
| MTTR | <1 hour | <1 day | 1 day-1 week | >1 week |

→ Track trước và sau khi adopt workflow.

#### 3. DX Core 4 (DX, Abi Noda)

Simplified for teams ≤ 50:
- **Developer satisfaction** (survey)
- **Flow time** (hours per week focused)
- **Change lead time** (DORA)
- **Deployment frequency** (DORA)

#### 4. Fixed-effects regression — Grab's method

> Grab engineering uses fixed-effects regression to measure Cursor impact — controlling for developer identity, time, project complexity.

Why rigorous: naive "before vs after" comparison confounded by individual developer skill differences. Fixed-effects regression:
```
performance_ijt = α_i + β_t + γ * AI_adoption_ijt + ε
```
Where `α_i` = per-developer intercept (removes dev-identity bias), `β_t` = per-month intercept (removes seasonal), `γ` = AI effect size.

**Interview talking point:** *"I know Grab adopted Cursor with ~98% MAU and measures impact via fixed-effects regression. I apply similar rigor to my own workflows — baseline before enabling, control for individual variability, measure over ≥ 4 weeks."*

### Measurement template

```markdown
## Productivity Measurement: <workflow name>

### Period
- Baseline: <N weeks before workflow>
- Treatment: <N weeks after>

### Metrics (SPACE)
| Dim | Baseline | Treatment | Delta | p-value* |
|-----|----------|-----------|-------|----------|
| Features delivered | 2/wk | 3.5/wk | +75% | — |
| Flow hours | 12/wk | 15/wk | +25% | — |
| Satisfaction | 3.4/5 | 4.1/5 | +21% | — |
| PRs opened | 4/wk | 6/wk | +50% | — |

*If n ≥ 20, can run t-test. Below that: directional only.*

### Controls
- Same project, same role
- No team structure change
- No major feature difference
```

### Measurement anti-patterns

| ❌ Bad | ✅ Good |
|-------|--------|
| "3x faster" | "Reduced median lead time 48h → 16h over 4 weeks (n=20)" |
| "Saved 10 hours/week" | "Flow hours increased 12 → 15/wk (self-report, n=4 weeks)" |
| "Everyone loves it" | "Satisfaction 3.4 → 4.1 on monthly survey (n=12)" |
| "PR count doubled" | "PR count up but size dropped — net story points same. Investigating." |

### Common mistakes
- ❌ Measure 1 week → noise > signal
- ❌ Compare across projects without controls
- ❌ Only track activity metrics → optimize for noise

### Exercise 4.4
Set baseline for your dev work *this week* (track 4 SPACE metrics). After 2 weeks using workflows you built, re-measure. Write 1 page analysis.

---

## 4.5 — Testing the skills themselves

A skill is code (prompt + behavior). Code without tests rots. Treat prompts like production code.

### Three test tiers

| Tier | What it tests | Tool |
|------|---------------|------|
| **Snapshot tests on prompt text** | Did we accidentally change the SKILL.md body? | `git diff` on committed snapshots; CI fails on uncommitted drift |
| **Eval set** | Does the skill produce acceptable output across N inputs? | Shell runner that invokes `claude -p "/<skill> <args>"` on fixtures, diffs against expected |
| **Regression** | Does the skill still work after model upgrade or SKILL.md edit? | Re-run eval set; threshold-based pass (e.g. "≥ 18/20 cases pass") |

### Eval set example

```
tests/jira-to-pr/
├── fixtures/
│   ├── bug-small.jira.txt       # input: a small bug ticket
│   ├── bug-small.expected.diff  # expected code change (approximate)
│   ├── feature-ui.jira.txt
│   ├── feature-ui.expected.diff
│   └── ambiguous.jira.txt       # ambiguous → skill should ASK user, not act
└── run.sh
```

Runner:
```bash
#!/bin/bash
# tests/jira-to-pr/run.sh
PASS=0; FAIL=0
for input in fixtures/*.jira.txt; do
  name=$(basename "$input" .jira.txt)
  expected="fixtures/${name}.expected.diff"
  actual=$(TICKET_FILE="$input" claude -p "/jira-to-pr --dry-run FAKE-1" 2>/dev/null)
  # Semantic diff — cheap: substring match on expected key phrases
  if grep -qF "$(head -1 "$expected")" <<< "$actual"; then
    PASS=$((PASS+1)); echo "✅ $name"
  else
    FAIL=$((FAIL+1)); echo "❌ $name"
    diff <(echo "$actual") "$expected" | head -20
  fi
done
echo "Pass: $PASS / $((PASS+FAIL))"
[[ $FAIL -eq 0 ]]
```

### Snapshot tests (catch accidental edits)

```bash
#!/bin/bash
# tests/snapshots.sh
for skill in .claude/skills/*/SKILL.md; do
  hash=$(sha256sum "$skill" | cut -d' ' -f1)
  stored=$(cat "tests/snapshots/$(basename $(dirname $skill)).sha" 2>/dev/null)
  if [[ "$hash" != "$stored" ]]; then
    echo "⚠️  Skill $skill changed. Review, then: echo $hash > tests/snapshots/..."
    exit 1
  fi
done
```

### When to add eval test
- After every bug found in production use — the failing input becomes a regression test
- Before refactoring skill body — capture current behavior, verify refactor preserves it
- When upgrading model tier in skill — re-run eval, measure delta

### CI integration

```yaml
# .github/workflows/skill-tests.yml
name: Skill tests
on: [pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code
      - name: Snapshots
        run: ./tests/snapshots.sh
      - name: Eval set (dry-run only)
        run: ./tests/jira-to-pr/run.sh
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

### Cost note
Eval runs cost real tokens. Keep fixtures small, use cheap tier for evals, cache fixtures. A 20-case eval on cheap tier costs under $0.50.

### Common mistakes
- ❌ No fixture → every bug recurs
- ❌ Exact string diff → fails on legitimate formatting variance; use semantic/keyword match
- ❌ Eval only on happy path → missed regressions in error handling

### Exercise 4.5
For the skill you shipped in Module 3, write 5 eval fixtures + runner. Commit snapshot hash. Break the skill on purpose; verify test fails.

---

## ✅ Checkpoint — Module 4

- [ ] Workflow có ≥ 5 test cases (positive + negative + edge)
- [ ] Dry-run mode default
- [ ] Log file emit đúng schema, có `jq` oneliner tính success rate
- [ ] Change log pattern ở bottom SKILL.md
- [ ] Measurement plan có framework + control cụ thể, không "3x faster" nào
- [ ] Eval set + snapshot test cho skill, CI chạy green

---

## 🔗 Resources

- SPACE paper (ACM Queue 2021): https://queue.acm.org/detail.cfm?id=3454124
- DORA metrics: https://cloud.google.com/blog/products/devops-sre/using-the-four-keys-to-measure-your-devops-performance
- DX Core 4 (via DX Research hub): https://getdx.com/research/
- Grab Cursor fixed-effects: https://engineering.grab.com (search "Cursor" posts)
- Fixed-effects regression primer: https://en.wikipedia.org/wiki/Fixed_effects_model

→ Next: pick 3-4 [Case studies](case-studies/) → apply Modules 1-4 end-to-end.
