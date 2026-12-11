# Module 8 — Capstone

> **Thời lượng:** 6-10h | **Mục tiêu:** Build 1 workflow của chính bạn cho 1 objective thực tế. Document + share. Đây là **portfolio piece pv quan trọng nhất**.

---

## 🎯 Capstone outcome

Sau Module 8, bạn có:
1. 1 skill/pipeline bạn tự design + implement (không copy từ case studies)
2. Design doc theo Module 2 template
3. ≥ 5 dry-run logs + 3 real runs
4. Metrics report (SPACE framework, Module 4.4)
5. Public artifact: GitHub repo + blog post or LinkedIn post

→ Mang vào pv Grab: "Đây là 1 workflow tôi xây, đây là design decision, đây là metrics."

---

## 📝 5 objective suggestions (chọn 1 hoặc tự đề)

### 1. Auto-triage Jira backlog every morning

**What:** Mỗi 8h sáng, script fetch Jira tickets trong backlog, prioritize dựa trên (severity, sprint goal alignment, dependencies), post vào Slack/email top 3 for the day.

**Why it's a good capstone:**
- Multi-source: Jira + Slack + git log
- Clear objective, clear metrics (did I actually work on top-3 recommended?)
- Pattern C (multi-agent) or Pattern B (plan-then-execute)
- Daily reuse → quickly accumulates metrics

**Primitives used:** Skill + Atlassian MCP + custom Slack webhook + cron (via `ScheduleWakeup` or external `crontab`)

**Rough design:**
```
EARS:
- Every weekday 8:00 AM, workflow shall fetch tickets from Jira project.
- When tickets fetched, workflow shall rank by (severity * sprint_alignment * urgency).
- Workflow shall emit top-3 to Slack channel #daily-triage.
- If < 3 tickets available, workflow shall note insufficient data.

Architecture: Pattern B (plan-then-execute with Haiku for classify)
```

### 2. Convert Figma design → Compose stub code

**What:** Given a Figma URL (specific frame), skill downloads frame tree, generates Kotlin Compose stub (layout structure + placeholder text + TODOs for logic).

**Why it's good:**
- Novel, portfolio piece
- Compose practice for candidate (fills Compose gap)
- Multi-step + requires Figma API

**Primitives:** Skill + Figma MCP (or REST API via Bash+jq) + custom `figma_frame_to_compose` tool

**Rough design:**
```
Architecture: Pattern A (stateless one-shot) per frame
Pattern E (iterative) if multiple frames in one call
```

### 3. Weekly code health report

**What:** Every Friday, workflow generates markdown report with:
- Test coverage trend (last 4 weeks)
- Deprecated API usage count
- APK size (if release build)
- Open critical bugs in Jira
- "Hotfiles" (most-churned files — refactor candidates)

**Why it's good:**
- Observability-heavy (practices Module 4 well)
- Immediately useful for team or manager
- Can share as GitHub Action

**Primitives:** Skill + Jira MCP + custom Android MCP (gradle report) + git log parsing + Bash

### 4. Auto-generate release notes from commits

**What:** When invoked with `--version 1.2.3`, skill reads commits since last tag, categorizes (feature/fix/chore/breaking), writes `CHANGELOG.md` entry + GitHub release body.

**Why it's good:**
- Quick win (2-day capstone possible)
- Immediately useful for any solo/small team project
- Classical LLM strength (summarization, classification)

**Primitives:** Skill + `gh` CLI + Bash (`git log`)

### 5. On-call runbook: Crashlytics ANR → suggested fix PR

**What:** Given a Crashlytics ANR ID, workflow fetches stack trace, analyzes root cause (likely blocking IO on main thread, deadlock), generates suggested fix PR.

**Why it's good:**
- Grab-aligned (ANR workflow)
- Uses Agentless pattern (narrow scope + test gate)
- Shows AI debug skills

**Primitives:** Skill + Firebase MCP (if exists) or Crashlytics REST + Android MCP + Agentless pipeline

---

## 📋 Submission template (your own repo)

Create new GitHub repo: `my-ai-workflow-<name>`. Structure:

```
my-ai-workflow-triage/
├── README.md                     ← Pitch + how to install + demo video link
├── spec.md                       ← EARS acceptance criteria
├── design.md                     ← Module 2 design doc
├── .claude/
│   ├── skills/<skill-name>/
│   │   └── SKILL.md
│   ├── settings.json             ← Hooks
│   └── guard-rails.md
├── tools/                        ← Custom MCP server if any
│   └── ...
├── logs/
│   └── runs-<date>.jsonl         ← ≥ 3 real run logs
├── metrics/
│   └── baseline-vs-treatment.md  ← SPACE comparison
├── demo.mp4                      ← 2-5 minute screen recording
└── LICENSE
```

---

## 🏆 Self-eval rubric (10 points)

Tick each item honestly. Capstone passes if **≥ 8/10**.

- [ ] **Objective is clear** (1 sentence, not "various things")
- [ ] **EARS acceptance criteria** written (≥ 5 criteria: 1+ ubiquitous, 2+ event-driven, 1+ state-driven, 1+ unwanted)
- [ ] **Architecture chosen with rationale** (Pattern A-E + 2-3 sentences why not another)
- [ ] **≥ 2 safety guard-rails** implemented (`.claude/hooks/` + skill body)
- [ ] **Dry-run tested** on ≥ 5 scenarios (positive + negative + edge)
- [ ] **Metrics defined** before launch (what are you measuring, what's success)
- [ ] **≥ 1 successful real run logged**
- [ ] **Iteration log** (CHANGELOG at bottom of SKILL.md, ≥ 1 real "v2 fix" entry)
- [ ] **Failure cases documented** (what fails, how to recover)
- [ ] **Shareable artifact** (GitHub repo public + blog post / LinkedIn post)

---

## 📣 Share for pv — LinkedIn post template

```markdown
🤖 I built an AI workflow that [objective, 1 sentence] — and measured the impact rigorously.

Quick summary:
• Objective: <what>
• Pattern: <A/B/C/D/E> (<why>)
• Tools: Claude Code + <MCP servers> + <custom MCP>
• Measured: <SPACE metric baseline → treatment, Δ>

3 things I learned:

1. <Design lesson — e.g., "Agentless beats agent loops for narrow-scope bug-fix: 5x cheaper, deterministic">

2. <Implementation lesson — e.g., "Permission-aware MCP catches data exfiltration risk Shopify highlighted">

3. <Measurement lesson — e.g., "Fixed-effects regression beats naive before/after — Grab publishes this methodology">

Repo: github.com/<you>/my-ai-workflow-<name>
Demo (2 min): [video link]

Interested in Android roles where AI tool proficiency is part of the hiring signal? DM me.

#AndroidDev #AI #ClaudeCode #Grab #MCP
```

Target engagement from: Android eng managers, Grab/MoMo/Zalo recruiters following #AndroidDev tag.

---

## 📺 Demo video script (2-5 min)

Structure:
1. **[0:00-0:30] Context:** What problem, why workflow
2. **[0:30-1:30] Live demo:** Invoke skill, show it run end-to-end
3. **[1:30-2:30] Under the hood:** Open SKILL.md, show design doc, highlight pattern choice
4. **[2:30-3:30] Measurements:** Show metrics dashboard (log analysis)
5. **[3:30-4:30] Limitations:** What it doesn't do well, how to extend
6. **[4:30-5:00] CTA:** Link to repo, open to Android roles

Record with OBS / Loom. Captions essential (recruiters watch muted).

---

## 🗓️ 5-day capstone timeline (if intensive)

| Day | Hours | Outcome |
|-----|-------|---------|
| 1 | 2h | Pick objective, write spec.md (EARS), rough design.md |
| 2 | 2h | Architecture decision, tool table, failure modes |
| 3 | 3h | Implement SKILL.md + hooks + MCP wire |
| 4 | 2h | Dry-run 5 scenarios, log + fix issues |
| 5 | 2h | Real runs, measure, write README + record demo + post |

→ Total 11h — fits 1 weekend + 3 weeknight evenings.

---

## 🧠 Pv story you can now tell

*"In the past month, I built an AI workflow for [objective]. I used the 2-phase Agentless pattern from the UIUC paper — localization then repair with 5 candidate generation filtered by test suite. The tradeoff I chose over the agent-loop approach was lower cost (~$0.08/run vs $0.60) and determinism, accepting that it needed test coverage as the ground truth. Over 3 weeks of real runs (n=23), it had 18 successes, 3 ask-user pauses, 2 real failures I iterated on. The design doc is public on GitHub with the full retrospective."*

→ This is **the story that moves you from 'Senior who uses AI' to 'Senior who builds AI workflows'** — different bucket entirely.

---

## ✅ Final Checkpoint — Curriculum complete

- [ ] All Module 1-4 checkpoints passed
- [ ] Module 5: ≥ 3 case studies tried
- [ ] Module 6: 5 pv talking points memorized
- [ ] Module 7: ≥ 3 advanced patterns applied in capstone or cases
- [ ] **Module 8 capstone: rubric ≥ 8/10**
- [ ] Portfolio live (repo + blog/LinkedIn)

**You now build workflows. You don't just use them.**

→ Apply Grab: [docs/00-overview.md](../../00-overview.md)
