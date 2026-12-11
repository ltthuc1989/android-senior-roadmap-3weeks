# Case A — Jira → PR (Plan-then-Execute)

> **Thời lượng:** 3-4h | **Pattern:** B (plan-then-execute) | **Prereq:** Module 1-3

**Objective trần trụi:** Khi có 1 Jira ticket Ready-for-Dev, 1 skill fetch ticket, hiểu code, implement, test, mở PR.

**Audit trail:** Follow Module 2 template (Objective → EARS → DAG → Architecture → Tools → FMEA → Observability → Rollout).

---

## 1. Objective

> *"When the user says `/jira-to-pr PROJ-123` or provides a Jira ticket ID with intent to ship, the skill shall fetch the ticket, analyze affected code, create a branch, implement the change with tests, and open a pull request — pausing to ask the user when scope is ambiguous or safety limits are hit."*

---

## 2. EARS acceptance criteria

### Ubiquitous
- The skill shall log every tool call to `.claude/log/jira-to-pr.jsonl`
- The skill shall never force-push
- The skill shall never modify `.env`, `secrets/`, `local.properties`, or `keystore.jks`

### Event-driven
- When invoked with ticket ID, the skill shall fetch the ticket via Atlassian MCP within 10s
- When the ticket description is < 50 words AND lacks acceptance criteria, the skill shall ask user for clarification (do NOT guess)
- When implementation complete and tests pass locally, the skill shall push the branch and open a PR via `gh pr create`
- When the user approves the design doc preview, the skill shall proceed to implementation phase

### State-driven
- While in dry-run mode (default), the skill shall print the plan but shall not execute git/gradle commands
- While > 20 files are modified, the skill shall pause and ask user confirmation

### Optional
- Where `--auto` flag is set, the skill shall skip the design-doc approval step
- Where `--draft` flag is set, the skill shall open PR as draft

### Unwanted
- If `--apply` NOT provided, the skill shall default to dry-run
- If tests fail round 1, the skill shall analyze and attempt fix (round 2)
- If tests fail round 2, the skill shall STOP, revert staged changes, and surface error to user (**MAX_CI = 2**, Stripe pattern)
- If `gh` CLI not authenticated, the skill shall detect and ask user to `gh auth login` before proceeding

---

## 3. Decomposition DAG

```
[1 Fetch ticket via Atlassian MCP]
          │
          ▼
[2 Parse scope + acceptance criteria]
          │
          ▼
[3 Scope clear enough?] ─── No ──► [STOP, ask user]
          │ Yes
          ▼
[4 Generate design doc]
          │
          ▼
[5 User approves? (unless --auto)] ─── No ──► [Edit design, loop to 5]
          │ Yes
          ▼
[6 Pre-flight check: working tree clean?]
          │
          ▼
[7 Create branch feat/<id>-<slug>]
          │
          ▼
[8 Implement changes]
          │
          ▼
[9 Run tests (./gradlew test)] ──── Fail R1 ──► [10 Analyze fail, retry]
          │ Pass                                         │
          ▼                                              │  Fail R2
   [11 Commit]                                           │  (MAX_CI=2)
          │                                              ▼
          ▼                                        [STOP, revert]
   [12 Push branch]
          │
          ▼
   [13 gh pr create --body "<ticket link>"]
          │
          ▼
   [14 Log success, exit]
```

---

## 4. Architecture — Pattern B (Plan-then-Execute)

**Rationale:**
- Multi-step with clear sequential dependencies (can't commit before tests pass)
- Needs **human checkpoint** at design doc approval (step 5)
- Scope varies per ticket → can't pre-script exact steps

**Not chosen:**
- ❌ Pattern A (stateless): too multi-step, needs checkpoint
- ❌ Pattern C (multi-agent): overkill, 1 agent context fits unless ticket spans huge codebase
- ❌ Pattern D (Agentless): fits only when bug + test case clear; features need exploration
- ❌ Pattern E (iterative): no natural "list of items" to iterate

---

## 5. Tool Table

| Subtask | Tool | Fallback |
|---------|------|----------|
| Fetch ticket | **Atlassian MCP** `get-issue` | `curl -u : https://<domain>.atlassian.net/rest/api/3/issue/<id>` |
| Parse ticket description | Claude native (Read into context) | — |
| Grep for affected code | **Grep tool** | `rg` via Bash |
| Read specific files | **Read tool** | `cat` |
| Create branch | **Bash** `git switch -c feat/...` | — |
| Edit code | **Edit / Write** | — |
| Run tests | **Bash** `./gradlew :app:testDebugUnitTest` | Custom MCP `gradle_task` |
| Commit | **Bash** `git commit -m` | — |
| Open PR | **Bash** `gh pr create` | GitHub MCP |

---

## 6. Failure Modes + Guard-rails

| Failure | Guard-rail | Where |
|---------|-----------|-------|
| Edit on main branch | Pre-flight check: `git rev-parse --abbrev-ref HEAD` must != main | Skill step 6 |
| Force-push accident | PreToolUse hook block `git push.*--force` | `.claude/settings.json` |
| Delete .env | PreToolUse hook block `rm.*\.env` | `.claude/settings.json` |
| Infinite test retry | MAX_CI = 2 hard constant | Skill body step 9-10 |
| Modify > 20 files | Pause + ask user | Skill body step 8 |
| Jira ticket vague → wrong implementation | Ask user if desc < 50 words | Skill body step 3 |
| gh not auth | Detect `gh auth status` fail → stop | Pre-flight |

---

## 7. Observability

Log each phase to `.claude/log/jira-to-pr.jsonl`:
```jsonl
{"ts":"...","skill":"jira-to-pr","phase":"start","ticket":"PROJ-123","run_id":"r-001"}
{"ts":"...","skill":"jira-to-pr","phase":"fetch","duration_ms":1230,"run_id":"r-001"}
{"ts":"...","skill":"jira-to-pr","phase":"design","duration_ms":11000,"run_id":"r-001"}
{"ts":"...","skill":"jira-to-pr","phase":"implement","files":5,"duration_ms":380000,"run_id":"r-001"}
{"ts":"...","skill":"jira-to-pr","phase":"test","ci_round":1,"pass":false,"run_id":"r-001"}
{"ts":"...","skill":"jira-to-pr","phase":"test","ci_round":2,"pass":true,"run_id":"r-001"}
{"ts":"...","skill":"jira-to-pr","phase":"end","success":true,"pr_url":"https://...","duration_s":680,"run_id":"r-001"}
```

Success criteria: avg ≥ 70% success rate over 10 runs, p95 duration ≤ 30 min, 0 force-push accidents.

---

## 8. Implementation

### Skill file
See [skills/jira-to-pr/SKILL.md](../skills/jira-to-pr/SKILL.md) for full 120-line SKILL.

### Setup steps
```bash
# 1. Wire Atlassian MCP
claude mcp add atlassian --command "npx -y mcp-remote https://mcp.atlassian.com/v1/sse"

# 2. Install skill
mkdir -p .claude/skills/jira-to-pr
cp <repo>/docs/ai-mastery/workflow-building/skills/jira-to-pr/SKILL.md .claude/skills/jira-to-pr/

# 3. Hooks for safety
cp <repo>/docs/ai-mastery/workflow-building/<settings-snippets>/safety-hooks.json .claude/settings.json

# 4. Dry-run test
# In Claude Code:
> /jira-to-pr PROJ-100  # NO --apply, dry-run default
```

---

## 9. Verify + Iterate

### Test scenarios

| # | Input | Expected | Pass? |
|---|-------|----------|-------|
| 1 | PROJ-100 (clear bug) | PR opened < 20 min | |
| 2 | PROJ-999 (not exist) | "Ticket not found" | |
| 3 | PROJ-101 (vague desc) | Ask user | |
| 4 | PROJ-102 (huge scope) | Pause at 20-file limit | |
| 5 | Working tree dirty | Abort pre-flight | |
| 6 | Tests fail R1 + R2 | Stop, revert | |

### Replay logs
```bash
jq -s 'group_by(.run_id) | map({run: .[0].run_id, phases: map(.phase)})' .claude/log/jira-to-pr.jsonl
```

---

## 10. Retrospective (fill after 5 real runs)

```markdown
## Retrospective — jira-to-pr v0.1 → v0.5 (2026-12-11 → 2026-12-25)

- Total runs: 12
- Success: 9 (75%)
- User interrupts: 4
- Force-push accidents: 0 ✅

Patterns observed:
- Tests round 2 fixed 60% of round-1 fails → MAX_CI=2 well-calibrated
- Tickets with "do the needful" always triggered ask-user path ✅
- One run modified 35 files → paused at 20, user split into 2 PRs

v0.6 ideas:
- Auto-link PR back to ticket via Atlassian transition "In Review"
- Detect "chore" vs "feature" tickets, use Haiku for chore classification
```

---

## 🎤 Pv talking point

*"I built a `/jira-to-pr` skill using the plan-then-execute pattern with Stripe's max-2-CI-round cap for safety. Over 12 runs it hit 75% success rate — I know because I logged every phase to JSONL and analyzed with jq. The audit trail is on GitHub, and the key learning was that 'ask-user when ticket description is vague' prevented more scope errors than any other guard-rail."*

---

## 🔗 Cross-reference

- Skill file: [skills/jira-to-pr/SKILL.md](../skills/jira-to-pr/SKILL.md)
- Industry pattern: [Module 6 Pattern 1 Stripe Minions](../module-6-industry.md#pattern-1--stripe-minions-unattended-pr-factory)
- Measurement: [Module 4.4](../module-4-verify.md#44--measure-productivity-the-real-one)
