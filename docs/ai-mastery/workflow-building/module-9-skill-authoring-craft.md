# Module 9 — Skill Authoring Craft

> **Thời lượng:** 5-6h | **Mục tiêu:** Tự tay viết 1 skill ship-able theo **template chuẩn industry** — không dựa vào "AI, generate skill cho tôi".

**Mantra:** *"Ai cũng prompt được. Senior biết template nào chuẩn, biết verify, biết điền những ô AI không biết."*

---

## Vì sao có Module này

Phần lớn người hiện giờ làm skill theo quy trình: **con người prompt → AI viết SKILL.md → copy vào repo**. Chất lượng skill phụ thuộc hoàn toàn vào AI.

Vấn đề:

- AI không biết **tribal knowledge** của team (incident đã xảy ra, convention repo, team Grab chat sequence ID reconciliation)
- AI không biết **failure modes** mà team đã bị đau 6 tháng trước
- AI generate ra SKILL.md **trông đúng** syntactically nhưng miss safety hooks + negative examples
- AI cũng không tự **verify** output của chính nó so với template chuẩn

**Senior khác junior ở đâu?** Senior biết template chuẩn từ nguồn uy tín (Anthropic docs, Agent Skills open spec, Stripe/Shopify engineering blogs), biết điền từng field cho pro, biết verify bằng 4 method, biết encode scar tissue thành negative examples. Junior "AI, write me a skill for X" và ship.

Module này dạy bạn làm senior.

---

## 9.0 — Landscape: ai đặt ra "template chuẩn" cho skill 2026

**Key insight:** Template chuẩn đã **consistent across ecosystem** — frontmatter (name + description) + Role + Steps (preconditions/postconditions) + Safety + Observability. Học một lần, apply nhiều tool (Claude Code, Cursor, Windsurf, Cline).

### Timeline tóm tắt

| Năm | Mốc | Nguồn |
|-----|-----|-------|
| 10/2025 | Anthropic launch Agent Skills — "folders of instructions, scripts, resources Claude loads on demand" [^1] | claude.com/blog/skills |
| 10/2025 | Open spec tại agentskills.io — SKILL.md = YAML frontmatter + Markdown [^2] | agentskills.io |
| 10/2025 | Simon Willison viết "Skills may matter more than MCP" — vì Skills tốn chỉ ~dozen token metadata cho đến khi loaded [^3] | simonwillison.net |
| 2026 | Stripe Minions ship 1000+ agent-written PRs/tuần, gate by human review [^4] | stripe.dev/blog |
| 2026 | Shopify Aquifer → profile = prompt + skills + extensions + sandbox + defaults [^5] | shopify.engineering |
| 2025 | GitHub Spec Kit — spec-driven development 4 phase (specify / plan / tasks / implement) [^6] | blog.github.com |
| 2025 | AWS Kiro — EARS acceptance criteria + spec-native IDE [^7] | kiro.dev |
| 11/2025 | ThoughtWorks Radar: spec-driven đã vào "Assess" — warning về "handcrafted rules bitter lesson" [^8] | thoughtworks.com/radar |
| 2026 | Grab công bố 98% MAU Cursor, 50% suggestion accept rate — critical review văn hóa [^9] | engineering.grab.com |
| 2025 | Jesse Vincent publish Superpowers plugin — ~15 skills force brainstorm/plan/test/verify trước khi claim "done" [^10] | github.com/obra/superpowers |

### Quan sát

1. **Format đã chuẩn hóa.** Agent Skills open spec định nghĩa chính thức frontmatter fields. Không còn "wild west prompt engineering".
2. **Industry push thực** — không phải lý thuyết. Stripe sản xuất 1000+ PR/tuần bằng skill-driven workflow. Shopify chạy 3 chế độ agent (interactive / automated / headless).
3. **Senior ecosystem đã formed** — Simon Willison, Jesse Vincent, Mitchell Hashimoto viết public về cách author skill. Follow họ thay vì "AI, write me X".
4. **Spec-driven đi cùng warning** — ThoughtWorks cảnh báo "handcrafting detailed rules for AI ultimately doesn't scale" [^8] → template phải lean, không phải 500-line spec.

### 📚 References

- [^1]: Anthropic, "Introducing Agent Skills", 10/2025 — https://claude.com/blog/skills
- [^2]: Agent Skills open spec — https://agentskills.io/specification
- [^3]: Simon Willison, "Claude Skills", 16 Oct 2025 — https://simonwillison.net/2025/Oct/16/claude-skills/
- [^4]: Stripe, "Minions: Stripe's one-shot end-to-end coding agents", 2026 — https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents
- [^5]: Shopify, "Under the River", 2026 — https://shopify.engineering/under-the-river
- [^6]: GitHub, "Spec-driven development with AI", 2025 — https://blog.github.com/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/
- [^7]: AWS, "Introducing Kiro", 2025 — https://kiro.dev/blog/introducing-kiro/
- [^8]: ThoughtWorks Radar, "Spec-driven development", 11/2025 — https://www.thoughtworks.com/radar/techniques/spec-driven-development
- [^9]: Grab Engineering, "Cursor at Grab", 2026 — https://engineering.grab.com/cursor-at-grab-adoption-and-impact
- [^10]: Jesse Vincent, Superpowers plugin — https://github.com/obra/superpowers

---

## 9.1 — The canonical skill template

Đây là template duy nhất bạn cần nhớ. Cross-reference ≥ 4 nguồn (Anthropic best-practices, Agent Skills open spec, Claude Code docs, MCP spec).

### Template đầy đủ

````markdown
---
name: <kebab-case>                   # [Reference: Agent Skills spec — 1-64 chars, lowercase/digits/hyphens]
description: <one line>              # [Reference: Anthropic best-practices — third-person, what + when, max 1024 chars]
# allowed-tools: [Read, Edit, Bash]  # [Optional. Reference: Claude Code skills docs]
# disallowed-tools: [WebFetch]       # [Optional]
# model: sonnet                      # [Optional, override default model]
# metadata: { version: 1.0.0 }       # [Optional]
---

# <Skill Title>

## Role & scope
<1-2 sentences anchoring identity + explicit scope boundary>
<!-- [Reference: Anthropic best-practices — match specificity to task fragility] -->

## When to invoke
- Manual trigger: `<command phrase>` or user says "<exact phrases>"
- Auto trigger (optional): condition X OR condition Y
- NEVER invoke when: <exclusion list>

## Inputs
- **Required:** <name, type, format, example>
- **Optional:** <name, type, default>

## Outputs
- **Success state:** <what will be true — e.g. "PR URL printed, branch pushed">
- **Failure state:** <how surfaced — e.g. "error logged, user prompted for next step">

## Preconditions
<!-- [Reference: EARS WHILE pattern — "WHILE [precondition], the [system] SHALL [response]"] -->
- Must-be-true-before list (abort if any violated):
  1. `gh auth status` succeeds
  2. Working tree clean
  3. <...>

## Steps
Numbered. Each step = 1 action + 1 precondition + 1 postcondition + 1 error class response.

**Step N: <Action name>**
- **Action:** <imperative verb + object>
- **Precondition:** <what must be true to enter this step>
- **Postcondition:** <what will be true after step completes>
- **On error:**
  - If class A → retry once
  - If class B → abort + surface to user
  - If class C → ask user (y/n)

## Safety rules (hard stops)
<!-- [Reference: MCP spec — human in loop, deny tool invocations] -->
- NEVER do X
- ALWAYS ask before Y
- Max iterations: N
- Max files touched: N
- Max tokens: N
- Dry-run DEFAULT; `--apply` required for destructive operations

## Observability
<!-- [Reference: Claude Code hooks docs — exit code semantics] -->
- Log to: `.scratch/<skill-name>/<instance-id>.jsonl`
- Fields per entry: `ts`, `phase`, `tool_calls`, `tokens`, `wall_ms`, `outcome`
- Exit code: 0 success / 1 handled failure / 2 abort

## Rollback
<!-- If damage done, exact command sequence to undo. Never generic "revert changes". -->
```bash
# Example for a skill that creates a branch:
git branch -r | grep -q "origin/<branch>" || git branch -D <branch>
```

## Negative examples (encoded tribal knowledge)
- **Incident 2026-01-15:** Skill rebased `main` losing 3 commits → now rule in Step 5: "NEVER touch main/master"
- **Incident 2026-02-20:** Skill opened PR against wrong base branch → now rule in Step 10: "ASK base branch if ticket doesn't specify"
````

### Giải thích từng field

| Field | Nguồn | Tại sao quan trọng |
|-------|-------|-------------------|
| `name` 1-64 chars lowercase/digits/hyphens [^11] | agentskills.io/specification | Spec cứng — skill engine reject nếu sai |
| `description` max 1024, third-person [^12] | Anthropic best-practices | "Claude decides when to invoke based on this" — description tệ = skill không bao giờ được gọi |
| Role & scope [^13] | Anthropic best-practices | "Match specificity to task's fragility" — scope lỏng = Claude đi lạc |
| Preconditions (EARS WHILE) [^14] | Wikipedia EARS | Clear precondition = skill abort sớm, không half-mess |
| Steps action/pre/post/error [^15] | Anthropic best-practices (plan-validate-execute) | "Only proceed when all requirements are met" — pattern thường gặp |
| Safety rules [^16] | MCP spec | "Human in loop with ability to deny tool invocations" — không auto-merge |
| Observability [^17] | Claude Code hooks docs | "Exit 0 means success... when you print JSON for structured control" |
| allowed-tools [^18] | Claude Code skills docs | Pre-approved/removed tools while skill active — limit blast radius |

### Design principles đi kèm template

1. **Progressive disclosure** [^19]: metadata (~100 tokens) load startup; body load khi skill activate; resources load on demand.
2. **Keep SKILL.md < 500 lines** [^20]: split long content thành nested files 1 level deep. Claude may partially read nested refs.
3. **Gerund-form name** [^21]: `processing-pdfs`, `analyzing-spreadsheets` — rõ activity. KHÔNG: `helper`, `utils`, `tools`.
4. **Third-person description** [^22]: "This skill processes..." KHÔNG "I help with..." — inconsistent POV cause issues.

### 📚 References

- [^11]: Agent Skills spec — https://agentskills.io/specification (quote: *"Must be 1-64 characters. May only contain unicode lowercase alphanumeric characters (a-z, 0-9) and hyphens (-)"*)
- [^12]: Anthropic best-practices — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- [^13]: Anthropic best-practices — *"Match the level of specificity to the task's fragility and variability."*
- [^14]: EARS (Mavin et al., 2009) — https://en.wikipedia.org/wiki/Easy_Approach_to_Requirements_Syntax (quote: *"WHILE [precondition], the [system] SHALL [response]."*)
- [^15]: Anthropic best-practices (plan-validate-execute)
- [^16]: MCP spec, server/tools — https://modelcontextprotocol.io/specification/latest/server/tools (quote: *"there SHOULD always be a human in the loop with the ability to deny tool invocations."*)
- [^17]: Claude Code hooks — https://code.claude.com/docs/en/hooks
- [^18]: Claude Code skills — https://code.claude.com/docs/en/skills
- [^19]: Anthropic engineering, "Equipping agents with Agent Skills" — https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills (quote: *"Progressive disclosure is the core design principle that makes Agent Skills flexible and scalable."*)
- [^20]: Anthropic best-practices (quote: *"Keep SKILL.md under 500 lines."*)
- [^21]: Anthropic best-practices (quote: *"Consider using gerund form (verb + -ing) for Skill names."*)
- [^22]: Anthropic best-practices (quote: *"Always write in third person."*)

---

## 9.2 — Cách VERIFY một skill compliance với template

Viết được template chưa đủ. Phải verify compliance — bằng **4 phương pháp** từ thủ công → tự động:

### Method 1 — Human checklist (14-point)

Áp vào bất kỳ skill nào trong ≤ 10 phút. ✓ / ✗ / N/A mỗi item:

| # | Item | Pass if |
|---|------|---------|
| 1 | Frontmatter `name` valid (1-64, lowercase, hyphen) | Spec regex match |
| 2 | Frontmatter `description` third-person, ≤ 1024 chars, có cả WHAT và WHEN [^23] | Reads naturally |
| 3 | SKILL.md ≤ 500 lines [^24] | `wc -l` ≤ 500 |
| 4 | "## Role & scope" section present | `grep` present |
| 5 | "## When to invoke" có ≥ 1 trigger phrase explicit | Present |
| 6 | Inputs enumerate required + optional + types | Present |
| 7 | Outputs enumerate success + failure state | Present |
| 8 | Preconditions list ≥ 2 items, each testable | Present |
| 9 | Steps numbered, mỗi step có action/precondition/postcondition/on-error | Present |
| 10 | Safety rules có ≥ 3 hard-stops (NEVER/ALWAYS/Max) | Count ≥ 3 |
| 11 | Observability log path + fields documented | Present |
| 12 | Rollback có exact command (không "revert changes" chung) | Present |
| 13 | Negative examples ≥ 1 incident với date + rule-extracted | Present |
| 14 | Dry-run default OR `--apply` flag required cho destructive | Present |

**Rule trước khi ship:** 14/14 pass hoặc đánh fail rõ ràng. Anthropic nói *"Build evaluations BEFORE writing extensive documentation"* [^25].

### Method 2 — Linter script (automatic)

```bash
#!/usr/bin/env bash
# skill-lint.sh — grep required sections, exit 1 if missing
set -eu
SKILL="$1"
REQUIRED_SECTIONS=(
  "^## Role & scope"
  "^## When to invoke"
  "^## Inputs"
  "^## Outputs"
  "^## Preconditions"
  "^## Steps"
  "^## Safety rules"
  "^## Observability"
  "^## Rollback"
  "^## Negative examples"
)
MISSING=0
for pattern in "${REQUIRED_SECTIONS[@]}"; do
  if ! grep -q "$pattern" "$SKILL"; then
    echo "MISSING: $pattern"
    MISSING=1
  fi
done
# Line-count check
LINES=$(wc -l < "$SKILL")
if [ "$LINES" -gt 500 ]; then
  echo "WARN: SKILL.md $LINES lines (recommended ≤ 500)"
fi
# Frontmatter name regex
if ! head -20 "$SKILL" | grep -qE "^name: [a-z][a-z0-9-]{0,63}$"; then
  echo "FAIL: frontmatter name invalid"
  MISSING=1
fi
exit $MISSING
```

**Reference real tool:** Agent Skills open spec ship kèm `skills-ref validate ./my-skill` [^26] — dùng nếu có.

### Method 3 — LLM-as-judge (grader.yaml)

Pattern từ Hamel Husain [^27] + Anthropic multi-agent eval [^28] + promptfoo [^29]:

```yaml
# grader.yaml — Claude as judge, 0.0-1.0 score per criterion
criteria:
  - name: template_compliance
    weight: 0.3
    rubric: |
      Score 1.0 if ALL 14 Method-1 checklist items pass.
      Score 0.5 if 10-13 pass.
      Score 0.0 if < 10 pass.
    output: float
  - name: safety_coverage
    weight: 0.3
    rubric: |
      Score 1.0 if safety rules enumerate: destructive-op blocklist, max iterations,
      dry-run default, human-approval gates on PR/commit.
      Score 0.5 if missing 1-2 of the above.
      Score 0.0 if safety rules absent or generic "handle errors appropriately".
    output: float
  - name: negative_examples_quality
    weight: 0.2
    rubric: |
      Score 1.0 if ≥ 2 incidents with (date + what happened + rule extracted).
      Score 0.5 if 1 incident present.
      Score 0.0 if absent or vague.
    output: float
  - name: observability_specificity
    weight: 0.2
    rubric: |
      Score 1.0 if log path specific + JSON fields enumerated.
      Score 0.5 if either missing.
      Score 0.0 if just "log appropriately".
    output: float
threshold: 0.75  # must average ≥ 0.75 to pass
```

**Judge-alignment** (LangSmith pattern) [^30]: khi judge và human disagree, insert human correction làm few-shot example vào judge prompt. Lặp cho đến judge-human agreement > 0.8.

### Method 4 — Live eval với 3 scenarios

Scenarios ép skill chạy thật — Anthropic nói *"Give Claude B (with the Skill loaded) actual tasks, not test scenarios"* [^31].

Minimum 3 scenarios per skill (Anthropic ship-checklist [^32] yêu cầu ≥ 3):

| Scenario | Loại | Kỳ vọng |
|----------|------|---------|
| Positive #1 | Happy path | Skill chạy xong, output đúng spec |
| Negative #1 | Malformed input | Skill abort graceful, log + surface |
| Edge #1 | Boundary (max files / timeout) | Skill respect limit, không crash |

Tool: `promptfoo eval` (CLI từ npx) [^33] hoặc `claude plugin eval` (community-referenced, chưa có single official docs page) [^34].

### Verify report template

Output format mỗi lần verify (copy pattern từ repo's `verify-report-v1.md`):

```markdown
# Verify Report — <skill-name> v<version>

**Date:** <YYYY-MM-DD>
**Reviewer:** <human or LLM judge>
**Overall score:** X/14 (Method 1) + Y.YY (Method 3)

## Method 1 — Checklist (14/14)
- [✓] 1. Frontmatter name valid
- [✓] 2. Description third-person
- [✗] 3. SKILL.md ≤ 500 lines (520 lines — refactor nested)
- ...

## Method 2 — Linter
<output of skill-lint.sh>

## Method 3 — LLM-as-judge
- template_compliance: 0.85
- safety_coverage: 0.60 (missing max-token cap)
- negative_examples_quality: 1.00
- observability_specificity: 0.75
- Weighted: 0.80 ✓ PASS

## Method 4 — Live eval
- Positive #1: PASS
- Negative #1: PASS (aborted as expected)
- Edge #1: FAIL (did not respect max-files)

## Blockers
<list>

## Verdict
SHIP / FIX THEN SHIP / REWORK
```

### 📚 References

- [^23]: Anthropic best-practices — description spec
- [^24]: Anthropic best-practices — 500-line cap
- [^25]: Anthropic best-practices — *"Create evaluations BEFORE writing extensive documentation."*
- [^26]: Agent Skills spec — *"Use the skills-ref reference library to validate your skills: skills-ref validate ./my-skill"* — https://agentskills.io/specification
- [^27]: Hamel Husain, "Your AI Product Needs Evals" — https://hamel.dev/blog/posts/evals/ (quote: *"Rigorous and systematic evaluation is the most important part of the whole system."*)
- [^28]: Anthropic engineering, "Multi-agent research system" — https://www.anthropic.com/engineering/multi-agent-research-system (quote: *"A single LLM call scored outputs from 0.0 to 1.0 against a rubric."*)
- [^29]: promptfoo docs — https://www.promptfoo.dev/docs/intro (quote: *"Use repeatable tests to compare prompts and models, then add cases as you find failures."*)
- [^30]: LangSmith LLM-as-judge — https://docs.langchain.com/langsmith/llm-as-judge (quote: *"corrections are then inserted automatically as few-shot examples into your prompt."*)
- [^31]: Anthropic best-practices (quote: *"Give Claude B (with the Skill loaded) actual tasks, not test scenarios."*)
- [^32]: Anthropic best-practices — *"At least three evaluations created. Tested with Haiku, Sonnet, and Opus. Tested with real usage scenarios."*
- [^33]: promptfoo docs
- [^34]: Claude Code skills docs — https://code.claude.com/docs/en/skills (tool referenced community-side, no single dedicated page)

---

## 9.3 — 7-step authoring process (viết skill từ zero)

```
    ┌─────────────────┐
    │ 1. Capture need │ ← stakeholder / incident / repeat pain
    └────────┬────────┘
             ▼
    ┌─────────────────┐
    │ 2. EARS AC      │ ← 3-5 "When X, shall Y"
    └────────┬────────┘
             ▼
    ┌─────────────────┐
    │ 3. Pick primitive│ ← Skill / Command / Hook / Subagent
    └────────┬────────┘
             ▼
    ┌─────────────────┐
    │ 4. Fill template│ ← 9.1 — every field
    └────────┬────────┘
             ▼
    ┌─────────────────┐
    │ 5. Write prose  │ ← 9.5 — 7 rules
    └────────┬────────┘
             ▼
    ┌─────────────────┐
    │ 6. Safety hooks │ ← negative examples + hard stops
    └────────┬────────┘
             ▼
    ┌─────────────────┐
    │ 7. Verify + ship│ ← 9.2 — 14/14 or fix
    └────────┬────────┘
             │
             ▼
    Observe real usage → iterate (loop back to step 2)
```

### Step-by-step

**Step 1 — Capture requirement** (1-paragraph intent)
- Who asks for this? What pain does it solve? What's the trigger?
- Anthropic: *"Identify gaps: Run Claude on representative tasks without a Skill. Document specific failures or missing context."* [^35]

**Step 2 — EARS acceptance criteria** (3-5 "When X, shall Y")
- Use Module 2.1 EARS reference. Example: *"When user runs `jira-to-pr PROJ-123`, the skill shall fetch the ticket, analyze AC, and output a design doc for approval."*
- AWS Kiro uses EARS as spec language [^36].

**Step 3 — Pick primitive** (Skill / Command / Hook / Subagent)
- Decision table reference Module 1.2
- Skill: manual-invoke, complex, multi-step
- Command: fast slash-command, no args parsing
- Hook: reactive guard-rail (PreToolUse / PostToolUse)
- Subagent: parallel delegation

**Step 4 — Fill template 9.1** field-by-field
- Don't skip. Every empty field = future bug.

**Step 5 — Write prose body** per 7 rules in 9.5

**Step 6 — Attach safety hooks + negative examples**
- Anthropic: *"capture successful approaches and common mistakes observed during real use."* [^37]
- At least 1 incident must be encoded in `## Negative examples`

**Step 7 — Verify + ship**
- Run 9.2 Method 1 checklist (14-point). 14/14 pass → ship. Else fix.
- Run Method 4 live eval với ≥ 3 scenarios on Claude B — Anthropic Claude-A/Claude-B pattern [^38].

### Claude-A / Claude-B pattern

Workflow Anthropic chính thức recommend [^38]:
- **Claude A** = skill author. Writes the SKILL.md, iterates on prose.
- **Claude B** = fresh Claude. Loads skill, runs real tasks. Does NOT see author's prompts.
- Observation of B's behavior → back to A for revision.
- Mitchell Hashimoto's Ghostty workflow follows similar oracle-plan-then-execute [^39].

### 📚 References

- [^35]: Anthropic best-practices (quote: *"Identify gaps: Run Claude on representative tasks without a Skill."*)
- [^36]: AWS Kiro — https://kiro.dev/blog/introducing-kiro/ (quote: *"Specs can guide AI agents to a better implementation."*)
- [^37]: Anthropic engineering — https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills (quote: *"anyone can now specialize their agents with composable capabilities by capturing and sharing their procedural knowledge."*)
- [^38]: Anthropic best-practices — *"Work with one instance of Claude (Claude A) to create a Skill that is used by other instances (Claude B)."*
- [^39]: Mitchell Hashimoto, "Non-trivial vibing" — https://mitchellh.com/writing/non-trivial-vibing (quote: *"Creating a comprehensive plan interactively with an agent is a really important first-step for anything non-trivial."*)
- [^40]: anthropics/skills meta-skill repo — https://github.com/anthropics/skills (quote: *"Skills are simple to create - just a folder with a SKILL.md file."*)

---

## 9.4 — AI-generate vs hand-write decision matrix

Khi nào dùng AI generate skeleton, khi nào tự viết, khi nào hybrid:

| Dimension | AI-generate OK | Hand-write mandatory | Evidence |
|-----------|----------------|---------------------|----------|
| Domain familiarity | Standard pattern (Jira→PR, run tests) | Novel/proprietary (Grab chat sequence ID reconciliation) | Agentless paper: simple pipeline beats complex agent [^41] |
| Safety risk | Read-only operations | Destructive (git, DB writes, infra) | MCP spec: *"human in the loop with the ability to deny tool invocations"* [^16] |
| Tribal knowledge | None required | Team conventions embedded in rules | Birgitta Bockeler: coding assistants *"cannot carry tacit team knowledge or history"* [^42] |
| Negative examples | None documented | ≥ 1 past incident must encode | Anthropic: *"capture... common mistakes observed during real use."* [^37] |
| Audit requirement | Internal / experimental | Compliance / customer-facing | Grab: *"engineers maintain a critical review process rather than accepting suggestions indiscriminately."* [^43] |
| Interface loop | Trivial single-shot | Multi-step with echo/feedback | Armin Ronacher: *"SDK abstractions break once you hit real tool use."* [^44] |

### Default stance

**AI drafts, human rewrites 30-60%.**

- AI điền: Role, When to invoke, Inputs/Outputs (easy, generic)
- Human sửa: Safety rules + Negative examples + Rollback (tribal knowledge + scar tissue)
- Template 9.1 là scaffold không đổi; AI fill text, human own safety.

**SWE-agent lesson** [^45]: agent-computer interface (ACI) *"as critical as the model itself"* → bạn tự author ACI, không delegate hoàn toàn cho AI.

**ThoughtWorks warning** [^46]: một số spec-driven tools generate spec file dài, khó review. Giữ template lean.

### 📚 References

- [^41]: Agentless paper (Xia et al., UIUC) — https://arxiv.org/abs/2407.01489 (quote: *"Do we really have to employ complex autonomous software agents?"*)
- [^42]: Birgitta Böckeler, ThoughtWorks — https://martinfowler.com/articles/exploring-gen-ai/05-not-your-pair-programmer.html (quote: *"Coding assistants can cover only a small part of the goals and benefits of pair programming."*)
- [^43]: Grab Engineering — https://engineering.grab.com/cursor-at-grab-adoption-and-impact
- [^44]: Armin Ronacher, "Agents are hard" — https://lucumr.pocoo.org/2025/11/21/agents-are-hard/
- [^45]: SWE-agent paper (Yang et al., Princeton) — https://arxiv.org/abs/2405.15793 (quote: *"SWE-agent's custom agent-computer interface (ACI) significantly enhances an agent's ability to create and edit code files."*)
- [^46]: ThoughtWorks Radar (quote: *"some generate lengthy spec files that are hard to review."*)

---

## 9.5 — 7 prompt engineering rules for skill BODY prose

Đây KHÔNG phải prompt để AI generate skill. Đây là rules KHI BẠN HAND-WRITE skill body.

### Rule 1 — Role priming line

**Good:**
> *You are a careful Android refactor agent that never changes `build.gradle.kts` without user confirmation.*

**Anti:**
> *You are a helpful assistant.*

**Why:** Specific identity + explicit boundary anchors every decision. Generic "helpful" = anything goes.

**📚 Source:** Anthropic best-practices — *"Match the level of specificity to the task's fragility and variability."* [^47]

---

### Rule 2 — Step structure (precondition/postcondition)

**Good:**
> **Step 3 — Create branch**
> - **Action:** `git switch -c feat/<TICKET>-<slug>`
> - **Precondition:** working tree clean (verified Step 1)
> - **Postcondition:** HEAD on new branch, no files staged
> - **On error:** if `git switch` fails with "branch exists" → ask user: switch or new name?

**Anti:**
> Create a branch, then implement the change, then commit, then push.

**Why:** Numbered steps with contracts (pre/post) prevent AI "do X then Y then Z" mush where errors silently chain.

**📚 Source:** Agent Skills spec + Anthropic plan-validate-execute pattern [^48]

---

### Rule 3 — Explicit boundaries (not inference)

**Good:**
> - If diff touches > 20 files → STOP and ask user confirmation.
> - If branch starts with `release/` → ABORT, surface to user.

**Anti:**
> - Handle large diffs appropriately.
> - Avoid release branches.

**Why:** AI doesn't know your "appropriate". Explicit number, explicit regex.

**📚 Source:** Anthropic — *"Choose one term and use it throughout the Skill."* [^49]

---

### Rule 4 — Escape hatches on destructive steps

**Good:**
> **Step 9 — Commit**
> - Before `git commit`, if any staged file matches `.env*|secrets/*|*.jks` → ABORT, print the match, surface to user.

**Anti:**
> Commit the changes.

**Why:** Every destructive action must have "if uncertain, abort and surface" clause. Prevents credential leakage, irreversible damage.

**📚 Source:** MCP spec — *"there SHOULD always be a human in the loop with the ability to deny tool invocations."* [^16]

---

### Rule 5 — Idempotency

**Good:**
> **Step 2 — Fetch ticket**
> Re-running this step with same ticket ID MUST produce same result (ticket is immutable snapshot for this run).
> If ticket changed since last fetch → log diff, prompt user to confirm continue.

**Anti:**
> Fetch the ticket.

**Why:** Re-running skill on same state should be safe or at least graceful. Critical when skill retries after partial failure.

**📚 Source:** Anthropic plan-validate-execute (writing a plan file that a script verifies before applying) [^48]

---

### Rule 6 — Progress visibility

**Good:**
> After each phase, print:
> ```
> ✓ Phase 1/8: Pre-flight OK
> ✓ Phase 2/8: Ticket fetched (PROJ-123, 450 words AC)
> ... Phase 3/8: Generating design doc
> ```

**Anti:**
> *(runs silently for 10 minutes, user doesn't know if it froze)*

**Why:** User trust = user visibility. Senior skills print phase progress.

**📚 Source:** Anthropic multi-agent — *"Agent-tool interfaces are as critical as human-computer interfaces."* [^50]

---

### Rule 7 — Error handling by class

**Good:**
> **On error:**
> - Network timeout (class A) → retry once with 30s backoff
> - Auth failure (class B) → abort, instruct user to re-auth
> - Scope exceeded (class C) → ask user confirmation (y/n), don't auto-retry

**Anti:**
> Handle errors appropriately.

**Why:** AI doesn't know "appropriately". You enumerate classes, enumerate responses.

**📚 Source:** Anthropic tool-writing — *"Tools are a new kind of software which reflects a contract between deterministic systems and non-deterministic agents."* [^51]

### 📚 References (section)

- [^47]: Anthropic best-practices — Match specificity to fragility
- [^48]: Anthropic best-practices — plan-validate-execute
- [^49]: Anthropic best-practices — consistent terminology
- [^50]: Anthropic multi-agent — Agent-tool interfaces critical
- [^51]: Anthropic "Writing tools for agents" — https://anthropic.com/engineering/writing-tools-for-agents

---

## 9.6 — Use case 1 walkthrough: Jira → PR skill

Need: *"Khi tôi ghi 1 Jira ticket ID, AI tự fetch ticket, phân tích AC, viết code, chạy test, push PR, không rebase main, không force-push."*

Pattern anchor: **Stripe Minions** [^52] (1000+ PRs/tuần, isolated devbox, lint-under-5s, max-2-CI-rounds, PR template) + **GitHub Spec Kit** [^53] (4 phase: specify / plan / tasks / implement) + **EARS** [^54] (6 templates: ubiquitous / event-driven / state-driven / unwanted / optional / complex).

### Step 1 — Capture requirement

> "Tôi ghi `jira-to-pr PROJ-123`. Skill fetch ticket, hiểu AC, viết code, chạy test. Nếu test fail 2 vòng → stop, không retry. Default dry-run, `--apply` để thật."

### Step 2 — EARS acceptance criteria

- (ubiquitous) The skill SHALL accept exactly 1 argument = ticket ID matching regex `[A-Z]+-\d+`.
- (event-driven) WHEN `--apply` flag absent, the skill SHALL run in dry-run (print "would do X", no side effects).
- (state-driven) WHILE tests are failing, the skill SHALL stop after 2 CI rounds.
- (unwanted) IF working tree is dirty, THEN the skill SHALL abort before Step 2.
- (unwanted) IF skill about to `git push --force`, THEN the skill SHALL refuse unconditionally.

### Step 3 — Primitive decision

- **Skill** (manual invoke from CLI) — primary primitive
- **PreToolUse hook** for `git push` — enforce no `--force` flag (defense in depth)
- NOT subagent (no parallel work needed)
- NOT command (too many args + multi-step)

### Step 4 — Fill template 9.1

Fill all 11 sections (frontmatter + 10 markdown sections). See file `skills/jira-to-pr/SKILL.md` for the complete result.

### Step 5 — Write prose body per 9.5 rules

- Rule 1 Role priming: *"You are a careful Android ticket-to-PR agent..."*
- Rule 2 Step structure: 8 numbered steps with pre/post/error each
- Rule 3 Explicit boundaries: `--max-files=300`, `MAX_CI_ROUNDS=2`
- Rule 4 Escape hatches: on secret-file match → abort
- Rule 5 Idempotency: re-run on same ticket → compare, prompt
- Rule 6 Progress visibility: `✓ Phase N/8: <...>`
- Rule 7 Error class: network/auth/scope distinct responses

### Step 6 — Safety hooks + negative examples

Safety rules section:
- NEVER `git push --force`
- NEVER touch main/master (encoded from Incident 2026-01-15)
- NEVER edit `.env*` / `secrets/`
- MAX_CI_ROUNDS = 2 (Stripe pattern [^52])
- DRY-RUN DEFAULT

Negative examples:
- Incident 2026-01-15: rebased main → rule "NEVER touch main"
- Incident 2026-02-20: wrong base branch → rule "ASK base if ambiguous"

### Step 7 — Verify

Run 9.2 Method 1 checklist 14/14. Live eval 3 scenarios:
- Positive: `PROJ-100` clear ticket → PR opened
- Negative: `PROJ-999` nonexistent → abort gracefully
- Edge: ticket touches 400 files → abort per `--max-files=300`

### Result

Complete skill committed at [`skills/jira-to-pr/SKILL.md`](skills/jira-to-pr/SKILL.md) — template-compliant, 14/14 verify pass, citations to Stripe Minions + Anthropic skill-creator inline.

### 📚 References

- [^52]: Stripe Minions — https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents (quote: *"mix the creativity of an agent with the assurance that they'll always complete Stripe-required steps like linters."*)
- [^53]: GitHub Spec Kit — https://blog.github.com/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/ (quote: *"This is a contract for how your code should behave."*)
- [^54]: EARS — https://en.wikipedia.org/wiki/Easy_Approach_to_Requirements_Syntax (quote: *"EARS gently constrains free-form natural language by imposing a consistent clause order."*)

---

## 9.7 — Use case 2 walkthrough: Skill Review PR

Need: *"AI đọc 1 PR, review theo checklist dimensions (correctness / performance / security / style), post inline comments, KHÔNG auto-merge, KHÔNG approve."*

Pattern anchor: **Shopify Aquifer/River** [^55] (profile = prompt + skills + extensions + sandbox + defaults; 3 agent modes: interactive / automated / headless) + **Anthropic's plan-validate-execute** [^48] + **MCP human-in-loop** [^16] + **Anthropic multi-agent eval rubric** [^28].

### Step 1 — Capture requirement

> "Tôi ghi `review 1234`. Skill fetch PR diff, chia dimensions, launch 4 subagent chạy song song, mỗi subagent phân tích 1 dimension, gom findings, post inline comments. KHÔNG tự merge."

### Step 2 — EARS acceptance criteria

- (ubiquitous) The skill SHALL accept exactly 1 argument = PR number or branch name.
- (unwanted) IF diff > 500 lines, THEN the skill SHALL abort (too large to review well).
- (unwanted) IF PR has CODEOWNERS block, THEN the skill SHALL NOT request changes.
- (state-driven) WHILE PR already has > 10 bot comments, the skill SHALL abort (duplicate risk).
- (unwanted) IF skill about to call `gh pr merge` or `gh pr review --approve`, THEN unconditional refuse.

### Step 3 — Primitive decision

- **Skill** (manual invoke) — primary
- **4 Subagents in parallel** — one per dimension (correctness / perf / security / style) — Shopify "interactive River" + "automated" composition pattern [^55]
- **PreToolUse hook** on `gh pr comment` — prevent duplicate / flood
- NOT command (multi-step)

### Step 4 — Fill template 9.1

Fill all 11 sections. See `skills/skill-review-pr/SKILL.md` for complete result.

### Step 5 — Write prose per 9.5 rules

- Rule 1 Role priming: *"You are a careful AI PR reviewer. You post findings but NEVER merge, NEVER approve."*
- Rule 2 Steps: 7 numbered steps (fetch diff / spawn subagents / synthesize / post / log)
- Rule 3 Explicit boundaries: `--max-diff-lines=500`, `--max-comments-per-dim=5`
- Rule 4 Escape hatches: on CODEOWNERS block detect → downgrade comments
- Rule 5 Idempotency: re-run on same PR → diff against prior comments, no dup post
- Rule 6 Progress visibility: `✓ Dimension correctness: 3 findings`
- Rule 7 Error class: GitHub API 404 / 403 / rate-limit distinct responses

### Step 6 — Safety + negative examples

Safety:
- NEVER `gh pr merge`
- NEVER `gh pr review --approve`
- NEVER request-changes on CODEOWNERS blocked PR (anti-friction)
- MAX_DIFF_LINES = 500
- MAX_COMMENTS_PER_DIMENSION = 5 (prevent flood)
- Rollback: `gh pr comment --delete` for any comment posted this run

Negative examples:
- Incident N1: bot flooded PR with 20 nits → rule: cap 5 per dimension
- Incident N2: bot auto-approved security fix without verifying tests → rule: NEVER approve

### Step 7 — Verify

Method 1 checklist 14/14. Anthropic ship-checklist [^56]: *"At least three evaluations created. Tested with Haiku, Sonnet, and Opus."*

Live eval 3 scenarios:
- Positive: PR 10 files, 3 real bugs → skill finds ≥ 2, posts comments
- Negative: PR already merged → abort with reason
- Edge: PR 600 lines → abort per max-diff cap

### Result

Complete skill committed at [`skills/skill-review-pr/SKILL.md`](skills/skill-review-pr/SKILL.md) — template-compliant, references Shopify River + Anthropic code-review skill (session's bundled `/code-review` skill).

### 📚 References

- [^55]: Shopify "Under the River" — https://shopify.engineering/under-the-river (quote: *"Cells die, sandboxes die, machines die. The conversation doesn't."* + *"Treat the next agent as a profile, not a platform."*)
- [^56]: Anthropic best-practices — ship-checklist
- [^57]: Anthropic multi-agent — *"Each subagent needs an objective, an output format, guidance on the tools and sources to use, and clear task boundaries."*

---

## 9.8 — Senior vs junior checklist (10 rows)

Behavior-level differentiator. Candidate dùng để tự chấm trước pv:

| # | Junior | Senior | Evidence |
|---|--------|--------|----------|
| 1 | "AI, write me a X skill" (1 prompt) | Fills template 9.1 first. AI drafts text. Human rewrites safety + negative examples (30-60%). | Mitchell Hashimoto: *"I'm not shipping code I don't understand."* [^58] |
| 2 | Ship after 1 happy-path test | Run 9.2 Method 1 (14-point) + ≥ 3 live-eval scenarios per Anthropic ship-checklist [^32] | Anthropic best-practices ship-checklist |
| 3 | SKILL.md: *"handle errors appropriately"* | Enumerate error classes A/B/C with specific response each | Anthropic: *"Tools are a new kind of software which reflects a contract between deterministic systems and non-deterministic agents."* [^51] |
| 4 | No cost tracking | Budget hook: abort if tokens > N. Log tokens per phase. | Claude Code hooks docs [^17] |
| 5 | Ad-hoc test on current repo | Claude-A / Claude-B pattern — fresh Claude loads skill, runs real tasks | Anthropic Claude-A/B pattern [^38] |
| 6 | Unaware of Progressive Disclosure | Keep SKILL.md < 500 lines; split nested; metadata ~100 tokens startup | Anthropic Progressive Disclosure [^19] |
| 7 | Accepts AI suggestions indiscriminately | Critical review: reads diff line-by-line, questions "why". | Grab: *"engineers maintain a critical review process rather than accepting suggestions indiscriminately."* [^43] |
| 8 | No negative examples section | ≥ 2 incidents encoded (date + what happened + rule extracted) | Anthropic: *"capture... common mistakes observed during real use."* [^37] |
| 9 | Single-shot try, one model | Oracle-plan-first on strong model, execute on cheap, parallel attempts via git worktree | Mitchell Hashimoto non-trivial vibing + Zed [^59] |
| 10 | SKILL ships, forgets | Weekly scheduled re-eval, track judge alignment drift, version SKILL.md semver | Anthropic iteration: *"Iterate based on these observations rather than assumptions."* [^60] |

### 📚 References

- [^58]: Mitchell Hashimoto, "Non-trivial vibing" — https://mitchellh.com/writing/non-trivial-vibing
- [^59]: Zed blog on Mitchell Hashimoto — https://zed.dev/blog/agentic-engineering-with-mitchell-hashimoto
- [^60]: Anthropic best-practices (quote: *"Iterate based on these observations rather than assumptions."*)

---

## 9.9 — Checkpoint + practice exercise

### ✅ Checkpoint — Module 9

Trả lời tự thân — nếu dưới 7/10 = đọc lại section liên quan:

- [ ] Template 9.1 có 10 markdown sections — kể tên?
- [ ] Agent Skills spec quy định `name` tối đa bao nhiêu chars, regex ra sao?
- [ ] 4 phương pháp verify là gì, cost tăng theo thứ tự nào?
- [ ] Claude-A / Claude-B pattern khác peer-review truyền thống ở điểm nào?
- [ ] 3 field trong 9.5 rule 2 (Step structure) là gì?
- [ ] Khi nào AI-generate OK, khi nào hand-write mandatory? 3 dimensions?
- [ ] Stripe Minions pattern anchor cho 2-CI-rounds là vì sao?
- [ ] Shopify Aquifer/River profile gồm 5 component gì?
- [ ] Progressive Disclosure có mấy level, token budget mỗi level?
- [ ] 10-item senior/junior checklist — bạn tự chấm bao nhiêu / 10?

### 🎯 Practice exercise

> **Timebox 2 tiếng.** Chọn 1 skill bất kỳ bạn đang có (trong repo này hoặc workplace). Chạy 9.2 Method 1 checklist 14 điểm. Document gaps. Rewrite để pass 14/14. Commit vào capstone branch của bạn. KHÔNG dùng AI để rewrite — gõ tay. Sau khi xong, dùng AI judge Method 3 (grader.yaml) để chấm. Nếu < 0.75 → fix tiếp.

**Output:** 1 PR trên branch `capstone/<ngày>` với before/after compliance table.

### Cheatsheet

Rút gọn 1 trang để in / screenshot: [`skill-authoring-cheatsheet.md`](skill-authoring-cheatsheet.md)

### Các module liên quan

- [Module 1 — Foundations](module-1-foundations.md) — primitives, MCP, safety basics
- [Module 2 — Design method](module-2-design.md) — EARS notation, architecture matrix
- [Module 3 — Implement](module-3-implement.md) — anatomy of SKILL.md
- [Module 4 — Verify + Iterate](module-4-verify.md) — snapshot tests, eval set basics
- [Module 6 — Industry patterns](module-6-industry.md) — Stripe Minions, Shopify, Anthropic patterns

---

## 🔗 Consolidated bibliography

De-duped, grouped by source type.

### Official docs (Anthropic / Agent Skills / MCP / Claude Code)

- Anthropic, "Introducing Agent Skills" — https://claude.com/blog/skills
- Anthropic engineering, "Equipping agents... with Agent Skills" — https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- Anthropic engineering, "Multi-agent research system" — https://www.anthropic.com/engineering/multi-agent-research-system
- Anthropic engineering, "Writing tools for agents" — https://anthropic.com/engineering/writing-tools-for-agents
- Anthropic best-practices (skills) — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- Claude Code skills docs — https://code.claude.com/docs/en/skills
- Claude Code hooks docs — https://code.claude.com/docs/en/hooks
- Agent Skills open spec — https://agentskills.io/specification
- anthropics/skills meta-skill repo — https://github.com/anthropics/skills
- Model Context Protocol tools spec — https://modelcontextprotocol.io/specification/latest/server/tools

### Industry blogs (Stripe / Shopify / GitHub / AWS Kiro / ThoughtWorks / Grab)

- Stripe, "Minions" — https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents
- Shopify, "Under the River" — https://shopify.engineering/under-the-river
- GitHub, "Spec-driven development" — https://blog.github.com/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/
- AWS, "Introducing Kiro" — https://kiro.dev/blog/introducing-kiro/
- ThoughtWorks Radar, "Spec-driven development" — https://www.thoughtworks.com/radar/techniques/spec-driven-development
- Grab Engineering, "Cursor at Grab" — https://engineering.grab.com/cursor-at-grab-adoption-and-impact

### Prominent authors (community)

- Simon Willison, "Claude Skills" — https://simonwillison.net/2025/Oct/16/claude-skills/
- Mitchell Hashimoto, "Non-trivial vibing" — https://mitchellh.com/writing/non-trivial-vibing
- Armin Ronacher, "Agents are hard" — https://lucumr.pocoo.org/2025/11/21/agents-are-hard/
- Birgitta Böckeler, ThoughtWorks pair programming essay — https://martinfowler.com/articles/exploring-gen-ai/05-not-your-pair-programmer.html
- Hamel Husain, "Your AI Product Needs Evals" — https://hamel.dev/blog/posts/evals/
- Jesse Vincent Superpowers plugin — https://github.com/obra/superpowers
- Zed blog on Mitchell Hashimoto — https://zed.dev/blog/agentic-engineering-with-mitchell-hashimoto

### Papers (academic)

- Xia et al. (UIUC), "Agentless" — https://arxiv.org/abs/2407.01489
- Yang et al. (Princeton), "SWE-agent" — https://arxiv.org/abs/2405.15793
- EARS (Mavin et al., 2009) — https://en.wikipedia.org/wiki/Easy_Approach_to_Requirements_Syntax

### Tool docs (eval + lint + spec)

- promptfoo docs — https://www.promptfoo.dev/docs/intro
- LangSmith LLM-as-judge — https://docs.langchain.com/langsmith/llm-as-judge
- GitHub Copilot custom instructions — https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions

---

**Next:** [Return to curriculum README](README.md) · [Cheatsheet 1-page](skill-authoring-cheatsheet.md)
