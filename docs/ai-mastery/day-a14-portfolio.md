# Day A14 — Portfolio + SPACE/DORA/DX Core 4 measurement

> **Thời lượng:** 1.5h (buffer +2h sau đó) | **Mục tiêu:** Có 5 portfolio deliverables + framework đo rigorous | **Link:** Day 7 Session 2

## 🎯 Mục tiêu học được

- **5 portfolio deliverables** signal AI proficiency cho recruiter + pv panel
- Đo productivity bằng **SPACE** + **DORA** + **DX Core 4** (không "3x faster" naive)
- Hiểu **fixed-effects regression** — methodology Grab dùng
- Write LinkedIn + dev.to blog post có hook
- Record 5-min video demo workflow

## 🆕 What's new 2026

- **DX Core 4** framework được McKinsey + DX publish — 4 metric gọn
- Grab chính thức dùng **fixed-effects regression** (Jan 2026 blog) để đo Cursor impact
- GitHub, Meta, Spotify đều publish DX dashboards
- "3x faster" claims bị challenge ở pv senior — cần rigor

## 📚 Lý thuyết (30-45p)

### 1. Productivity measurement — bỏ "3x faster"

**Vì sao "3x faster" là dead headline:**
- Không control cho task difficulty
- Không control cho user skill
- Grab và các cty lớn dùng **fixed-effects regression** để control confounders
- Say "3x" trong pv senior = thiếu rigor → điểm trừ

### 2. SPACE framework

**S**atisfaction / **P**erformance / **A**ctivity / **C**ommunication / **E**fficiency

| Dimension | Metric cụ thể |
|-----------|---------------|
| **Satisfaction** | Dev survey score, retention, NPS |
| **Performance** | PR cycle time, review quality, defect rate |
| **Activity** | PRs merged, commits, code review turnaround |
| **Communication** | Review feedback quality, knowledge sharing |
| **Efficiency** | Flow interruptions, context switches |

→ **Pick 2-3 metrics across dimensions**, không bắt buộc đo hết.

### 3. DORA metrics (4 core)

| Metric | Định nghĩa | Baseline tốt |
|--------|------------|--------------|
| **Deployment Frequency** | Deploy production/week | > 1/day |
| **Lead Time for Changes** | Commit → production | < 1 day |
| **Change Failure Rate** | % deploys gây incident | < 15% |
| **MTTR** | Mean Time To Restore | < 1 hour |

→ Đo trước AI vs sau AI để thấy impact (nếu dự án đủ dài).

### 4. DX Core 4 (2026 standard)

| Metric | Đo |
|--------|-----|
| **Diffs per engineer** | Volume (controlled for size) |
| **Perceived rate of delivery** | Survey — "I ship work regularly without blockers" |
| **Developer experience index (DXI)** | Composite of friction points |
| **Platform / tool satisfaction** | Tool quality rating |

→ Suitable cho individual contributor measurement.

### 5. Fixed-effects regression — Grab approach

**Simplified:**
```
outcome = β * AI_usage + user_fixed_effect + time_fixed_effect + ε
```

- `user_fixed_effect`: control cho mỗi dev có baseline khác nhau
- `time_fixed_effect`: control cho trend theo thời gian (team evolving)
- `β`: real effect của AI

**Insight pv:** "Naive before/after over-estimates AI impact because devs also improve independently. Grab uses fixed-effects regression — I want that rigor."

### 6. Portfolio deliverables — 5 items

#### Deliverable 1 — Demo app end-to-end AI build
- **What:** 1 Android app (chat demo) build 90%+ với Claude Code
- **Signal:** Có thể ship real feature với AI, không chỉ demo play
- **Where:** Public GitHub repo
- **README phải có:** architecture, AI workflow used, metrics collected

#### Deliverable 2 — Custom Claude Code skill hoặc MCP server
- **What:** 1 skill `.claude/skills/android-X/` hoặc 1 MCP server cho Android (gradle commands, logcat)
- **Signal:** Beyond user — là **contributor** của AI ecosystem
- **Where:** Public GitHub, mention Anthropic community
- **README:** installation, use case, 1 demo gif

#### Deliverable 3 — Blog post (LinkedIn + dev.to)
- **Title ideas:**
  - "How I Migrated a 50k-line XML Android Codebase to Compose in 3 Weeks using Claude Code"
  - "Measuring AI Productivity: Beyond 3x Faster (SPACE + DORA + DX Core 4)"
  - "Multi-Agent Workflows for Android Devs: Research/Generate/Verify"
- **Length:** 1500-2500 words
- **Hook:** metric số cụ thể trong 1st paragraph
- **Include:** code sample, lesson learned, link to repo

#### Deliverable 4 — 5-min video demo
- **Content:** Live demo workflow AI từ idea → shipped feature
- **Record:** QuickTime / OBS, voiceover tiếng Anh
- **Platform:** YouTube unlisted + LinkedIn embedded
- **Signal:** communication skill + execution speed

#### Deliverable 5 — Measurement writeup
- **What:** 1-page doc với SPACE + DORA metrics, 2-4 tuần data
- **Content:**
  - Baseline (trước AI)
  - Intervention (dùng AI 4 tuần)
  - Numbers: PR cycle time, diffs/week, satisfaction
  - Caveat: "Small N, confounders uncontrolled. For rigor at scale, see Grab's fixed-effects regression."
- **Where:** Blog post hoặc GitHub gist

### 7. Blog post template

```markdown
# [Catchy title with number]

Hook: In [timeframe], I [outcome] using [AI tools]. Here's what I measured and what I learned.

## The problem
[Context: project, candidate state, scale]

## The approach
[Tools: Claude Code / Cursor / Firebase AI Logic]
[Workflow: diagrams, bullet points]

## Metrics
[SPACE + DORA table]
[Caveats: small N, confounders]

## What worked
[3 concrete patterns]

## What didn't
[2-3 anti-patterns, honest]

## What I'd do differently
[Lessons]

## Links
- Repo: ...
- Video: ...
- Related reading: Grab's Cursor adoption report, SPACE paper
```

### 8. LinkedIn post format

```
I spent 21 hours in 7 days mastering AI tooling as an 8yr Android dev.

Here's what worked (and what didn't):

🚀 What worked:
• Multi-agent pattern: research + generate + verify (saved ~40% time)
• Claude Code skills >> commands for discoverability
• Firebase AI Logic + App Check for safe on-device fallback

⚠️ What didn't:
• "3x faster" headline — Grab measures via fixed-effects regression, that's the real rigor
• Over-reliance on single tool — multi-tool strategy wins

Portfolio:
• [App repo]
• [Blog post]
• [5-min demo video]

What's your AI workflow measurement approach?

#AndroidDev #AI #ClaudeCode #Grab #SeniorEngineer
```

## 💻 Thực chiến (45-60p + 2h buffer)

### Hour 1 — Draft blog post (60p)
- Pick title
- Write hook paragraph (3-4 sentences)
- Outline 5 sections
- Draft metrics table (fill từ data 4 tuần trước)

### Hour 2 (buffer) — Record video + publish
- QuickTime record 5-min demo
- Trim rough cuts
- Upload YouTube unlisted
- Draft LinkedIn post
- Schedule publish

## 🧪 Bài tập đóng cửa (15-20p)

1. SPACE 5 dimensions — kể 3 metric cho mỗi
2. DORA 4 metric — baseline tốt mỗi cái
3. Fixed-effects regression control cho confounders gì?
4. Vì sao "3x faster" là bad pv answer?
5. 5 portfolio deliverables — nêu + signal mỗi cái cho recruiter

## ✅ Checkpoint

- [ ] 5 portfolio items published (repo + skill + blog + video + measurement)
- [ ] LinkedIn post live
- [ ] Nói được 3 phút về methodology (SPACE/DORA/DX Core 4 + Grab's fixed-effects)
- [ ] Drop được "Grab uses fixed-effects regression; I want that rigor" tự nhiên trong pv

## 🔗 Resources

- [Grab: Cursor at Grab - Adoption and Impact](https://engineering.grab.com/cursor-at-grab-adoption-and-impact) ⭐
- [SPACE framework paper (ACM)](https://queue.acm.org/detail.cfm?id=3454124)
- [DORA metrics (Google)](https://www.dora.dev/research/)
- [DX Core 4 (DX)](https://getdx.com/research/)
- [Developer productivity measurement — McKinsey](https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/yes-you-can-measure-software-developer-productivity)
