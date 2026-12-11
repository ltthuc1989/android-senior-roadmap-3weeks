# Module 2 — Design method

> **Thời lượng:** 6-7h | **Mục tiêu:** Từ 1 objective mơ hồ → 1 design doc có cấu trúc đủ để Module 3 implement không fumble.

**Core idea:** Senior viết **design doc trước code**. AI workflow cũng vậy — nếu bạn skip design, Claude sẽ ship rác.

---

## 2.1 — EARS acceptance criteria

### What
**EARS** = *Easy Approach to Requirements Syntax*. Chuẩn công nghiệp (aerospace, AWS Kiro adopted) viết acceptance criteria dạng câu máy đọc được.

### Why
- Ép bạn nói rõ *khi nào* system active, *làm gì*, *với condition nào*
- Loại bỏ "requirement mơ hồ" — nguyên nhân #1 AI implement sai
- Dễ convert thành test case

### 5 formats

| # | Format | Template | Example |
|---|--------|----------|---------|
| 1 | **Ubiquitous** (always true) | *"The system shall X."* | *"The skill shall log every tool call to .claude/log/."* |
| 2 | **State-driven** (while condition) | *"While Y, the system shall X."* | *"While dry-run mode is active, the skill shall not modify files."* |
| 3 | **Event-driven** (when trigger) | *"When Y, the system shall X."* | *"When the user types `/jira-to-pr X`, the skill shall fetch ticket X via Atlassian MCP."* |
| 4 | **Optional feature** (where flag) | *"Where Y, the system shall X."* | *"Where `--auto` flag is set, the skill shall skip user approval."* |
| 5 | **Unwanted behavior** (if error) | *"If Y, the system shall X."* | *"If tests fail twice, the skill shall stop and ask user; shall not attempt a third fix."* |

### Template to fill

```markdown
## Acceptance Criteria — <workflow name>

### Ubiquitous (always)
- The workflow shall <ALWAYS do what>.
- The workflow shall <ALWAYS do what>.

### Event-driven (when triggered)
- When <trigger>, the workflow shall <action>.
- When <trigger>, the workflow shall <action>.

### State-driven (while mode)
- While <state>, the workflow shall <behavior>.

### Optional (where flag)
- Where <flag>, the workflow shall <conditional behavior>.

### Unwanted (if error)
- If <error condition>, the workflow shall <recovery>.
```

### Worked example — `jira-to-pr` skill

```markdown
## Acceptance Criteria — jira-to-pr

### Ubiquitous
- The skill shall never force-push to any branch.
- The skill shall never modify files in .env, secrets/, or local.properties.
- The skill shall log every Bash command to .claude/log/jira-to-pr.jsonl.

### Event-driven
- When invoked with a ticket ID, the skill shall fetch the ticket via Atlassian MCP within 10s.
- When the ticket description is < 50 words AND has no acceptance criteria, the skill shall ask the user for clarification.
- When all tests pass locally, the skill shall push the branch and open a PR via `gh pr create`.

### State-driven
- While in dry-run mode (default), the skill shall print the plan but shall not execute git/gradle commands.

### Optional
- Where the `--auto` flag is set, the skill shall skip the design-doc approval step.
- Where the `--draft` flag is set, the skill shall open PR as draft.

### Unwanted
- If tests fail on round 1, the skill shall analyze and attempt fix (round 2).
- If tests fail on round 2, the skill shall STOP, revert, and surface error to user. Shall not attempt round 3.
- If > 20 files are modified, the skill shall pause and ask user confirmation.
- If the Jira ticket has no parent Epic AND no label, the skill shall ask for extra context.
```

→ Note: mọi criteria đều **testable**. "Shall work correctly" không phải EARS criterion.

### Common mistakes
- ❌ Dùng "should" thay "shall" — "should" mơ hồ, EARS dùng "shall" cứng
- ❌ Negative only (no positive criteria) → thiếu happy path
- ❌ Quá nhiều ubiquitous → nên có event-driven cho mỗi trigger

### Exercise
Viết EARS cho **1 workflow riêng của bạn** (vd: "weekly-code-health" report). Ít nhất 3 event-driven + 2 unwanted + 1 state-driven.

---

## 2.2 — Task decomposition

### What
Chia objective thành các bước → biểu diễn DAG (Directed Acyclic Graph): node = task, edge = dependency.

### Why
- Phát hiện **fan-out points** (bước nào parallel được → tiết kiệm wall-clock)
- Phát hiện **join points** (bước nào cần kết quả nhiều branch)
- Base cho tool selection (Module 2.4)

### Notation

```
┌──────┐      ┌──────┐
│ A    │ ───► │ B    │        Sequential
└──────┘      └──────┘

      ┌──► B ──┐
┌──┐  │        ▼
│ A├──┤       ┌──────┐         Fan-out → Join
└──┘  │        │ D    │
      └──► C ──┘     
```

### Example — DAG cho Case A (jira-to-pr)

```
[1 Fetch ticket] ─► [2 Parse scope] ─► [3 Ask clarify?]
                                             │
                                  ┌──────────┴──────────┐
                                  │                     │
                              (clear)               (ambiguous)
                                  │                     │
                                  ▼                     ▼
                           [4 Design doc]         [STOP, ask user]
                                  │
                                  ▼
                           [5 Create branch]
                                  │
                                  ▼
                           [6 Implement]
                                  │
                                  ▼
            ┌──────────────[7 Run tests]─────────────────┐
            │                      │                     │
        (pass)             (fail round 1)         (fail round 2)
            │                      │                     │
            ▼                      ▼                     ▼
      [8 Commit]              [6 Retry]            [STOP, surface]
            │
            ▼
      [9 Push + PR]
```

### Fan-out opportunities

Workflow phức tạp hơn → có nhánh parallel. Ví dụ "review PR Android":

```
[Fetch PR diff]
     │
     ├────► [Review correctness]  ─┐
     ├────► [Review performance]  ─┤
     ├────► [Review security]     ─┼──► [Merge findings] ─► [Post PR comments]
     ├────► [Review accessibility]─┤
     └────► [Review tests]        ─┘
```

→ 5 reviewers parallel = wall-clock 1 phút thay vì sequential 5 phút. (Fan-out ở Module 3.5.)

### Common mistakes
- ❌ Decomposition quá thô (3 bước lớn) → tool selection không rõ, hard to debug
- ❌ Decomposition quá fine (50 bước) → Claude lost in detail, overhead dispatching
- ❌ Bỏ qua error paths — DAG chỉ có happy path

→ Sweet spot: **5-12 bước** cho workflow medium, có explicit error edges.

### Exercise
Vẽ DAG cho workflow "Figma → Compose stub":
1. Design input: Figma URL
2. Expected output: Compose file với layout + placeholder text

(Gợi ý: fetch Figma JSON → parse frame tree → fan-out generate component → compose into screen → write to file)

---

## 2.3 — Architecture choice matrix ⭐ CRITICAL

### What
Pick 1 trong 5 architecture pattern dựa trên characteristics của objective. Đây là **design decision quan trọng nhất**.

### Matrix

| Pattern | Example use | When | Cost | Latency | Failure mode |
|---------|-------------|------|------|---------|--------------|
| **A. Stateless one-shot** | Convert XML attribute names in 1 file | Small, test rõ, scope narrow | Low | Low | AI misreads scope → wrong file touched |
| **B. Plan-then-execute** | Jira → PR | Multi-step, có user checkpoint giữa chừng | Mid | Mid | Diverges mid-run do context drift |
| **C. Multi-agent orchestrator** | Research + Generate + Verify (build repo này) | Cần độc lập review, nhiều perspective | High | High | Đắt nếu không share cache + coordination overhead |
| **D. Agentless pipeline** | Bug-fix in codebase có test suite | Scope narrow, test gate rõ | Low | Low | Fails nếu test coverage weak |
| **E. Iterative checkpoints** | Migrate 50 screens XML → Compose | Dài, commit từng step | Mid | High | Context overflow nếu không compact |

### Pattern A — Stateless one-shot

```
Input ──► [Single Claude call with tools] ──► Output + diff
```

**Pseudo:**
```
claude_code(skill="refactor-attribute-names", args={"old": "textSize", "new": "fontSize"})
# Claude đọc files, sửa, output diff. Không có retry loop.
```

**When:** scope có thể fit vào 1 prompt, test rõ (hoặc không cần test).

### Pattern B — Plan-then-execute

```
Input ──► [Plan] ──► [User approves?] ──► [Execute step 1] ──► [Execute step 2] ──► ...
```

**Pseudo:**
```
plan = claude.plan(objective)
user_approved = ask_user(plan)
if user_approved:
    for step in plan.steps:
        claude.execute(step)
        verify(step.acceptance)
```

**When:** multi-step có risk, cần human checkpoint.

### Pattern C — Multi-agent orchestrator

```
Input ──┬──► [Research agent] ──┐
        ├──► [Generate agent]   ├──► [Verify agent] ──► Report
        └──► [Context]          ┘
```

**Pseudo:**
```
research = Agent(type="fresh", prompt="Research X")
generate = Agent(type="fork", prompt="Generate Y using research notes")
await research, generate
verify = Agent(type="fresh", prompt="Review generated as adversarial senior")
```

**When:** cần independent verification (dùng fresh agent để tránh context contamination).

### Pattern D — Agentless pipeline (UIUC)

```
Input ──► [Localize file/class/func] ──► [Generate N patches] ──► [Test filter] ──► [Re-rank] ──► Best patch
```

**Pseudo:**
```
# Phase 1: Localization (no agent loop)
candidates = grep(bug_keywords)
top3_files = narrow_by_relevance(candidates)
target_function = identify_function(top3_files)

# Phase 2: Repair
patches = [Agent(fresh, prompt=f"Patch {target}") for _ in range(5)]  # Parallel
passing = [p for p in patches if run_tests(apply(p)) == PASS]
best = rank(passing, by="smallest_diff")
```

**Reference:** [Agentless paper](https://arxiv.org/html/2407.01489v1) — 27.33% SWE-bench Lite với cost thấp nhất mùa 2024.

**When:** bug-fix có test case cụ thể, không cần agent khám phá.

### Pattern E — Iterative checkpoints

```
for item in list:
    [Process item] ──► [Commit] ──► [Verify]
                                        │
                                   (fail → rollback)
```

**Pseudo:**
```
for screen in xml_screens:
    claude.migrate(screen)
    run_tests()
    git_commit(f"Migrate {screen} to Compose")
    if detect_regression():
        git_revert()
        ask_user()
```

**When:** long-running (nhiều item), mỗi item độc lập, cần rollback dễ.

### Decision flowchart

```
Is scope < 1 file?
├─ Yes → Pattern A (stateless)
└─ No
   │
   Is there a test suite that gates correctness?
   ├─ Yes, and bug is reproducible → Pattern D (Agentless)
   └─ No / mixed
      │
      Does it need independent verification?
      ├─ Yes → Pattern C (multi-agent)
      └─ No
         │
         Many similar items to process?
         ├─ Yes → Pattern E (iterative)
         └─ No → Pattern B (plan-then-execute)
```

### Common mistakes
- ❌ Default Pattern C cho mọi thứ → đắt kinh khủng, overkill cho task nhỏ
- ❌ Pattern A cho multi-file migration → scope creep, Claude thất bại
- ❌ Pattern D không có test → không biết patch đúng/sai

### Exercise
Pick 3 objective từ Case A-F. Chọn pattern cho mỗi cái. Giải thích vì sao (3 câu mỗi cái).

---

## 2.4 — Tool selection matrix

### What
Mỗi subtask trong DAG → gán 1 tool phù hợp nhất.

### Common subtask → tool mapping

| Subtask | Best tool | Alternative | Why |
|---------|-----------|-------------|-----|
| Fetch Jira ticket | **Atlassian MCP** | `curl` + REST | MCP handle OAuth, tested |
| Fetch Linear issue | **Linear MCP** | GraphQL curl | Same reason |
| Run gradle task | **Bash** `./gradlew` | Custom MCP | Bash đủ, add MCP khi cần abstract |
| Read Android device logs | **Custom MCP `read_logcat`** | Bash `adb logcat` | MCP better streaming |
| Read code file | **Claude native `Read`** | `cat` | Native đã tối ưu |
| Search code | **Grep tool** | Bash `rg` | Native highlight |
| Lookup latest API docs | **Context7 MCP** or **WebFetch** | Hard-coded knowledge | Current docs > training cutoff |
| Web research | **WebSearch** | — | Only option |
| Open PR | **Bash `gh pr create`** | GitHub MCP | gh CLI mature |
| Edit file | **Claude `Edit`/`Write`** | sed/awk | Native handle diff better |
| Multi-file parallel edit | **Fork subagent** | Loop | Context reuse |
| Independent verification | **Fresh subagent** | — | Avoid context bias |

### Tool stack cho Android senior

**Must-have MCP:**
1. **Atlassian / Linear** — task management
2. **GitHub** (official) — PR/Issue
3. **Context7** — current docs (Compose, Jetpack release notes mới)
4. **filesystem** (bundled) — cross-dir file ops

**Build your own MCP:**
5. **`android-mcp`** (Module 3.3) — adb_shell, gradle_task, read_logcat

**CLI (via Bash):**
- `gh` — GitHub
- `adb` — device
- `./gradlew` — build
- `jq` — parse JSON responses
- `rg` — fast grep (if not using native Grep)

### Common mistakes
- ❌ Dùng Bash cho mọi thứ "vì tôi quen shell" → mất Claude tool ecosystem
- ❌ Build MCP cho mỗi task nhỏ → maintenance burden
- ❌ Bỏ Context7 → Claude trả lời bằng kiến thức cutoff (Compose API cũ)

### Exercise
Lập tool table cho 1 workflow của bạn: list 5 subtask + tool cho mỗi, 1 câu giải thích.

---

## 2.5 — Failure mode analysis + guard-rails

### What
FMEA light cho AI workflow. List failure modes → detection → mitigation → guard-rail cứng.

### Template

```markdown
| Failure mode | Likelihood | Impact | Detection | Mitigation | Guard-rail |
|--------------|-----------|--------|-----------|------------|------------|
| ... | H/M/L | H/M/L | ... | ... | ... |
```

### Common failure modes cho AI workflow

| Failure | Likelihood | Impact | Detection | Mitigation | Guard-rail |
|---------|-----------|--------|-----------|------------|------------|
| **Hallucinated API** (deprecated/non-existent) | H | M | Compile fail | AI retry with error context | PostToolUse hook: run `ktlintCheck` + `compileKotlin` on touched files |
| **Scope creep** (edits beyond task) | M | H | Diff > 20 files | AI asks before scale | Hard limit: if diff > 20 files, pause + ask |
| **Destructive edit** (rm/truncate) | L | Critical | Diff shows -100 lines, 0 adds | Dry-run first | PreToolUse hook block `rm -rf` outside `/tmp` |
| **Infinite loop** (keeps retrying) | M | H | Loop counter | Max iterations cap | MAX_CI_ROUNDS=2 (Stripe) |
| **Context overflow** (hit limit mid-task) | M | M | Token count approaches max | Compaction / commit checkpoints | Hook: /compact at 70% context |
| **Prompt injection** (via tool result) | L | Critical | Suspicious instruction in result | Sanitize tool outputs | MCP: validate inputs, log all calls |
| **Credential leak** (print secret) | L | Critical | Secret regex match in output | Never pass secrets as prompt | PreToolUse hook: redact `.env` reads |
| **Wrong branch** (edits on main) | M | H | Branch name check | Create branch first | Hook: assert current branch != main before Write |
| **Merge conflict** (silent) | M | M | `git status` shows conflict | Detect + ask | PostToolUse Edit: detect conflict markers `<<<<<<<` |
| **Test suite broken** (not AI's fault) | L | H | Tests fail before any AI edit | Pre-flight check | First action: run tests baseline, abort if red |

### Pattern — Pre-flight check

Mọi skill nên bắt đầu bằng pre-flight:
```
1. Check git working tree clean (or ask user)
2. Check current branch (never work on main)
3. Check tests baseline pass (nếu test suite exists)
4. Check required tools available (`gh`, `adb`, `./gradlew`)
5. Check `.claude/guard-rails.md` loaded
```

Nếu pre-flight fail → stop, surface. Đừng đoán.

### Common mistakes
- ❌ Chỉ có mitigation, không có guard-rail → mitigation phụ thuộc vào AI nhớ (không reliable)
- ❌ Guard-rail quá chặt → skill unusable cho edge case hợp lý
- ❌ Không có detection → fail silently

### Exercise
Lập FMEA table cho workflow "weekly code health report" của bạn. Ít nhất 5 failure modes + guard-rail.

---

## 2.6 — Observability plan

### What
Nếu không log, bạn không biết workflow chạy tốt không, không có cơ sở iterate.

### Metrics cần track

Per workflow invocation:
- **Wall-clock** (bắt đầu → kết thúc)
- **Tokens** (in + out, cached vs fresh)
- **Tool calls** (count + list tool names)
- **Success Y/N** + reason nếu N
- **User interrupts** (count — nhiều = workflow annoying)
- **Files touched** (list + diff line count)

### Implementation via PostToolUse hook

Hooks receive **JSON on stdin**, not env vars. Reference the implementation in [module-3-implement.md § 3.4](module-3-implement.md).

```json
// .claude/settings.json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": ".*",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/log-tool-call.sh"
      }]
    }],
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/log-session-end.sh"
      }]
    }]
  }
}
```

Script reads stdin JSON and appends enriched record:
```bash
# .claude/hooks/log-tool-call.sh
#!/bin/bash
input=$(cat)
mkdir -p .claude/log
echo "$input" | jq -c --arg ts "$(date -u +%FT%TZ)" '. + {ts: $ts}' \
  >> .claude/log/tool-calls.jsonl
```

### Metrics file schema

```jsonl
{"ts":"2026-12-11T10:00:00Z","workflow":"jira-to-pr","ticket":"PROJ-123","phase":"start"}
{"ts":"2026-12-11T10:00:12Z","workflow":"jira-to-pr","tool":"mcp__atlassian__get-issue","duration_ms":1200}
{"ts":"2026-12-11T10:00:45Z","workflow":"jira-to-pr","tool":"Edit","file":"LoginViewModel.kt","lines_added":34,"lines_removed":12}
...
{"ts":"2026-12-11T10:18:03Z","workflow":"jira-to-pr","phase":"end","success":true,"pr_url":"https://github.com/.../pull/456","tokens_in":45000,"tokens_out":8200,"cache_hits":32000}
```

### Mantra
> *"If you can't measure it, you can't improve it."*

Trước khi ship workflow v2, phải có baseline của v1.

### Common mistakes
- ❌ Log vào `stdout` chat → user noise
- ❌ Log quá chi tiết → không parse được
- ❌ Không log user interrupt → không biết UX kém chỗ nào

### Exercise
Config `.claude/settings.json` cho project Android của bạn với PostToolUse log vào `.claude/log/tool-calls.jsonl`. Chạy 1 session thực tế. Count tool calls bằng `jq`.

---

## 📋 Design Doc Template

Copy template này cho mỗi workflow bạn design. Lưu thành `designs/workflow-<name>.md` trong repo.

```markdown
# Workflow Design: <name>

## Objective
<1-2 câu rõ ràng, không fluff.>

## EARS Acceptance Criteria
### Ubiquitous
- ...
### Event-driven
- When ..., the workflow shall ...
### State-driven
- While ..., the workflow shall ...
### Optional
- Where ..., the workflow shall ...
### Unwanted
- If ..., the workflow shall ...

## Decomposition DAG
<ASCII diagram hoặc link ra Mermaid.>

## Architecture (A-E + rationale)
Pattern: <A/B/C/D/E>
Rationale: <2-3 câu — vì sao pattern này, không pattern khác.>

## Tool Table
| Subtask | Tool | Fallback |
|---------|------|----------|

## Failure Modes + Guard-rails
| Failure | Likelihood | Mitigation | Guard-rail |
|---------|-----------|------------|------------|

## Observability
- Metrics logged: ...
- Success criteria: ...

## Rollout plan
1. Dry-run 5 lần trên test case có sẵn
2. 1 real run với `--apply` manual approval
3. Scale: enable `--auto` sau 10 success liên tiếp
```

---

## ✅ Checkpoint — Module 2

1. Viết 1 EARS event-driven + 1 unwanted cho workflow "auto-generate release notes".
2. Pattern nào phù hợp cho "migrate 100 Fragment XML → Compose, mỗi cái mất 30 phút"?
3. Fan-out point là gì — khi nào tốn công tạo nó?
4. Pattern D (Agentless) fails khi nào?
5. Tool nào cho "lookup latest Compose 1.8 docs"? Vì sao không dùng Claude native knowledge?
6. Guard-rail cứng cho "destructive edit" implement bằng primitive nào (từ Module 1)?
7. Nếu không có observability, bạn iterate workflow v1 → v2 bằng cách gì?
8. Design doc template có 8 section — section nào quan trọng nhất? (Tip: không phải "Objective")

**Pass:** Trả lời được 6/8 → sẵn sàng Module 3.

---

## 🔗 Resources

- EARS notation: https://alistairmavin.com/ears/
- Agentless paper (UIUC): https://arxiv.org/html/2407.01489v1
- SWE-agent ACI (Princeton): https://princeton-nlp.github.io/SWE-agent/background/aci
- Google SRE book, Postmortem culture: https://sre.google/sre-book/postmortem-culture/
- AWS Kiro + EARS: https://dev.to/rosgluk/github-spec-kit-vs-kiro-vs-claude-code-sdd-workflows-1fi1

→ Next: [Module 3 — Implement](module-3-implement.md)
