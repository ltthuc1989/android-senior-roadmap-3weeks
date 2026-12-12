# AI Workflow — Interview Questions

*Cursor, Claude Code, prompt engineering, MCP — the new 2026 interview band.*

**Questions:** 5

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q082. Bạn dùng Cursor/Claude Code trong daily workflow thế nào? Guard rail nào tránh AI slop vào production?
**EN:** How do you use Cursor/Claude Code daily — guardrails to avoid AI slop in production?

**Source:** [Standard Android interview canon](https://docs.cursor.com/) — 2026, ⚠️ medium-confidence
**Quote:** *"Cursor documentation — AI coding assistant (canon question for 2026 industry)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-14-ai.md](../../week-2/day-14-ai.md)

#### 🇻🇳 Trả lời

Specify intent, cho context (file liên quan), review diff từng dòng, không copy blindly. Guard: PR template + reviewer gate; unit test cho AI code; dùng cursor rules / CLAUDE.md để constraint.

**Điểm interviewer hay đào sâu:**
- AI pair programming anti-patterns
- when NOT to use AI
- secret leakage in prompts

#### 🇬🇧 Answer

Give clear intent + context; review diff line-by-line; PR gate; unit tests; .cursorrules / CLAUDE.md constraints.

**What interviewers probe deeper:**
- AI pair programming anti-patterns
- when NOT to use AI
- secret leakage in prompts

#### 🪤 Trap / common wrong answer

> Accepting large auto-generated refactors without reading — subtle regressions.

#### 🔗 Follow-up questions

- *AI pair programming anti-patterns?*
- *when NOT to use AI?*
- *secret leakage in prompts?*

---

### Q083. Prompt engineering — cách bạn phrase prompt cho task Android (migration, refactor, bug)?
**EN:** Prompt engineering for Android tasks (migration, refactor, bug)?

**Source:** [Standard Android interview canon](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) — 2026, ⚠️ medium-confidence
**Quote:** *"Anthropic prompt engineering guide (canon for 2026 industry)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-14-ai.md](../../week-2/day-14-ai.md)

#### 🇻🇳 Trả lời

Role + task + context + constraints + output format + examples. Cho file hiện tại + yêu cầu diff. Chain-of-thought cho logic phức tạp. Verify bằng test, không trust 1 prompt.

**Điểm interviewer hay đào sâu:**
- few-shot vs zero-shot
- temperature trade-off
- model choice (Opus vs Sonnet) per task

#### 🇬🇧 Answer

Role + task + context + constraints + output format + examples; provide current file + ask for diff; CoT for complex; verify with tests.

**What interviewers probe deeper:**
- few-shot vs zero-shot
- temperature trade-off
- model choice (Opus vs Sonnet) per task

#### 🪤 Trap / common wrong answer

> Too long context → model loses focus / hallucinates.

#### 🔗 Follow-up questions

- *few-shot vs zero-shot?*
- *temperature trade-off?*
- *model choice (Opus vs Sonnet) per task?*

---

### Q084. MCP (Model Context Protocol) là gì? Dùng MCP cho Android dev thế nào?
**EN:** What is MCP (Model Context Protocol) and how to use for Android dev?

**Source:** [Standard Android interview canon](https://modelcontextprotocol.io/) — 2026, ⚠️ medium-confidence
**Quote:** *"Model Context Protocol specification"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-14-ai.md](../../week-2/day-14-ai.md)

#### 🇻🇳 Trả lời

MCP = chuẩn mở để AI client (Claude Code, Cursor) connect tới external tools/data (git, JIRA, Figma, DB) qua server. VD: MCP server đọc Android Studio diagnostics, query Room schema, lấy design token từ Figma.

**Điểm interviewer hay đào sâu:**
- security model for MCP servers
- custom MCP for internal tooling
- MCP vs OpenAPI function calling

#### 🇬🇧 Answer

Open protocol for AI clients to connect to tools/data (git, JIRA, Figma, DB) via servers. E.g. MCP server for Android Studio diagnostics, Room schema, Figma tokens.

**What interviewers probe deeper:**
- security model for MCP servers
- custom MCP for internal tooling
- MCP vs OpenAPI function calling

#### 🪤 Trap / common wrong answer

> Confusing MCP with LangChain plugins — MCP is protocol not framework.

#### 🔗 Follow-up questions

- *security model for MCP servers?*
- *custom MCP for internal tooling?*
- *MCP vs OpenAPI function calling?*

---

### Q085. Làm sao bạn author 1 skill tốt từ zero? Không chỉ "AI, write me a skill".
**EN:** Walk me through authoring a good skill from zero — not just prompting AI to write one.

**Source:** [Anthropic Agent Skills best-practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) — 2025, ✅ high-confidence
**Quote:** *"Create evaluations BEFORE writing extensive documentation. This ensures your Skill solves real problems rather than documenting hypothetical ones."*
**Asked at:** Generic (2026 industry-standard question — Grab, Shopify, Stripe will probe)
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [module-9-skill-authoring-craft.md](../../ai-mastery/workflow-building/module-9-skill-authoring-craft.md)

#### 🇻🇳 Trả lời

7-step process từ Module 9 (Anthropic Agent Skills + Agent Skills open spec):

1. **Capture** 1-paragraph intent từ stakeholder
2. **EARS acceptance criteria** 3-5 "When X, shall Y" (AWS Kiro pattern)
3. **Pick primitive** — Skill / Command / Hook / Subagent (decision table Module 1.2)
4. **Fill template chuẩn** — frontmatter (name 1-64 lowercase-hyphen, description third-person ≤ 1024 chars) + 10 required sections (Role & scope / When to invoke / Inputs / Outputs / Preconditions / Steps với pre-post-error / Safety rules / Observability / Rollback / Negative examples)
5. **Write prose** theo 7 rules: role priming + step structure + explicit boundaries + escape hatches + idempotency + progress visibility + error by class
6. **Attach safety hooks + negative examples** — ≥ 1 incident thật (date + what happened + rule extracted)
7. **Verify compliance** 14-point checklist (method 1) + LLM-as-judge (method 3) + live-eval với ≥ 3 scenarios (Anthropic ship-checklist)

Example concrete: `jira-to-pr` skill — anchor trên Stripe Minions max-2-CI-rounds pattern (1000+ PRs/tuần). `skill-review-pr` skill — anchor trên Shopify Aquifer parallel-subagent composition.

**Điểm interviewer hay đào sâu:**
- Claude-A / Claude-B authoring pattern (Anthropic)
- Progressive Disclosure (metadata ~100 tokens startup)
- Why template + verify > "AI generate alone"

#### 🇬🇧 Answer

I follow Module 9's 7-step process, anchored on Anthropic's Agent Skills best-practices and the Agent Skills open spec:

1. **Capture** a 1-paragraph intent from the stakeholder
2. **EARS acceptance criteria** — 3-5 "When X, shall Y" statements (AWS Kiro's pattern)
3. **Pick the primitive** — Skill vs Command vs Hook vs Subagent
4. **Fill the canonical template** — frontmatter plus 10 required sections: Role & scope, When to invoke, Inputs, Outputs, Preconditions, Steps (each with action / precondition / postcondition / on-error class), Safety rules, Observability, Rollback, Negative examples
5. **Write prose** using 7 rules: role priming, step structure, explicit boundaries, escape hatches, idempotency, progress visibility, error handling by class
6. **Encode negative examples** — at least one real incident with date, what happened, and the rule extracted from it
7. **Verify compliance** — 14-point human checklist, LLM-as-judge grader, and live eval against ≥ 3 scenarios per Anthropic's ship-checklist

Anthropic's rule anchors this: *"Create evaluations BEFORE writing extensive documentation."* I'd point at our repo's `jira-to-pr` skill — rewritten template-compliant, citing Stripe Minions' max-2-CI-rounds pattern — as the concrete artifact.

**What interviewers probe deeper:**
- Claude-A / Claude-B authoring pattern
- Progressive Disclosure (metadata ~100 tokens at startup)
- Why template + verify discipline beats "AI generate alone"

#### 🪤 Trap / common wrong answer

> "Tôi prompt AI: 'write me a skill for X', rồi copy vào `.claude/skills/`." → Thiếu template chuẩn, không có negative examples, không có verify step, không có observability log. Stripe/Grab/Shopify sẽ fail candidate ở câu follow-up đầu tiên về tribal knowledge encoding.

#### 🔗 Follow-up questions

- *Claude-A / Claude-B pattern khác peer-review truyền thống thế nào?*
- *Template-first vs prompt-first — vì sao Anthropic recommend template?*
- *Rule "SKILL.md ≤ 500 lines" đến từ đâu và tại sao?*

---

### Q086. AI-generate vs tự viết skill — khác biệt gì? Senior khác junior ở đâu?
**EN:** AI-generated vs hand-authored skill — what distinguishes them? How does senior differ from junior?

**Source:** [Module 9 Section 9.8 senior/junior rubric](../../ai-mastery/workflow-building/module-9-skill-authoring-craft.md#98) + [Simon Willison "Claude Skills"](https://simonwillison.net/2025/Oct/16/claude-skills/) + [Mitchell Hashimoto "Non-trivial vibing"](https://mitchellh.com/writing/non-trivial-vibing) — 2025, ✅ high-confidence
**Quote:** *"I'm not shipping code I don't understand."* (Mitchell Hashimoto)
**Asked at:** Generic (hiring senior signal — Grab, Shopify, Stripe)
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [module-9-skill-authoring-craft.md](../../ai-mastery/workflow-building/module-9-skill-authoring-craft.md#98)

#### 🇻🇳 Trả lời

10-row senior/junior checklist từ Module 9 Section 9.8:

| # | Junior | Senior |
|---|--------|--------|
| 1 | 1 prompt → copy AI output | Fill template 9.1 trước; AI drafts; human rewrites 30-60% safety + negative examples |
| 2 | 1 happy-path test → ship | 14-point checklist + ≥ 3 live scenarios (Anthropic ship rule) |
| 3 | "handle errors appropriately" | Error class A/B/C enumerated với response cụ thể |
| 4 | Không cost tracking | Budget hook: abort nếu tokens > N; log tokens per phase |
| 5 | Ad-hoc self-test | Claude-A / Claude-B pattern — fresh Claude load skill, chạy real tasks |
| 6 | SKILL.md unbounded | ≤ 500 lines (Progressive Disclosure); nested files for detail |
| 7 | Accept AI blindly | Line-by-line diff review; Grab văn hóa "critical review" |
| 8 | Không có negative examples | ≥ 2 incidents encoded (date + what + rule) |
| 9 | 1 model single-shot | Oracle plan trên model mạnh → execute cheap; git worktree parallel attempts (Hashimoto pattern) |
| 10 | Ship + quên | Weekly re-eval; semver SKILL.md; track judge alignment drift |

Portfolio evidence: 2 skill trong repo this — `jira-to-pr` rewrite (template-compliant, 14/14 verify) + `skill-review-pr` (4-dimension parallel subagent, 2 negative examples encoded).

**Điểm interviewer hay đào sâu:**
- Progressive Disclosure (vì sao ≤ 500 lines)
- Claude-A / Claude-B — ai viết, ai test
- Simon Willison quote: tại sao Skills matter hơn MCP cho một số case

#### 🇬🇧 Answer

Senior distinguishes on 10 behaviors (Module 9 Section 9.8):

1. Junior: 1 prompt → copy. Senior: fills template 9.1 first, AI drafts prose, human rewrites safety + negative examples 30-60%.
2. Junior: happy-path test → ship. Senior: 14-point checklist + ≥ 3 live scenarios per Anthropic ship-checklist.
3. Junior: *"handle errors appropriately."* Senior: error class A/B/C enumerated with specific response per class.
4. Junior: no cost tracking. Senior: budget hook, abort on token overrun.
5. Junior: ad-hoc self-test. Senior: Claude-A / Claude-B — fresh Claude loads skill, runs real tasks.
6. Junior: SKILL.md unbounded. Senior: ≤ 500 lines, Progressive Disclosure.
7. Junior: accepts AI blindly. Senior: line-by-line review (Grab culture).
8. Junior: no negative examples. Senior: ≥ 2 incidents encoded with date + rule.
9. Junior: one-shot one model. Senior: oracle-plan on strong model, execute cheap; git worktree for parallel attempts (Hashimoto's pattern).
10. Junior: ship + forget. Senior: weekly re-eval, semver, track judge drift.

Mitchell Hashimoto's anchor quote: *"I'm not shipping code I don't understand."* I'd point at our `jira-to-pr` rewrite and `skill-review-pr` skill as portfolio proof — both pass 14/14 verify checklist with 2 negative examples each.

**What interviewers probe deeper:**
- Progressive Disclosure — why ≤ 500 lines
- Claude-A / Claude-B — who writes, who tests
- Simon Willison's argument: why Skills may matter more than MCP for some cases

#### 🪤 Trap / common wrong answer

> "Senior = viết nhiều prompt hơn." → Sai hoàn toàn. Senior = ít prompt hơn + đúng template + có verify + có negative examples. Prompt nhiều = junior signal (chưa có methodology).

#### 🔗 Follow-up questions

- *Claude-A / Claude-B pattern khác peer-review thế nào?*
- *Progressive Disclosure — token budget mỗi level?*
- *Negative examples từ incident thật — ví dụ cụ thể?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 5/5 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
