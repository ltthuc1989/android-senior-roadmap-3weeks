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

### Q085. Review AI-generated PR — checklist bạn apply trước approve?
**EN:** Reviewing AI-generated PR — your checklist?

**Source:** [Grab Engineering blog](https://engineering.grab.com/app-stability-at-scale-with-a-layered-defense) — 2024, ⚠️ medium-confidence
**Quote:** *"Grab writes custom lint rules after production crashes, so the same patterns get caught in hand-written and AI-generated code."*
**Asked at:** Grab
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-14-ai.md](../../week-2/day-14-ai.md)

#### 🇻🇳 Trả lời

Lint pass; edge case covered; không fabricate API (gọi method không tồn tại); test chạy; không log secret; thread/coroutine correctness; no silent try/catch; conform CLAUDE.md/style.

**Điểm interviewer hay đào sâu:**
- custom lint for AI patterns
- mutation testing to catch no-op tests
- SBOM for AI-pulled deps

#### 🇬🇧 Answer

Lint pass; edge cases; no hallucinated APIs; tests pass; no leaked secrets; threading correctness; no swallowed exceptions; style conformance.

**What interviewers probe deeper:**
- custom lint for AI patterns
- mutation testing to catch no-op tests
- SBOM for AI-pulled deps

#### 🪤 Trap / common wrong answer

> Trusting green CI — AI may add no-op tests.

#### 🔗 Follow-up questions

- *custom lint for AI patterns?*
- *mutation testing to catch no-op tests?*
- *SBOM for AI-pulled deps?*

---

### Q086. Khi nào bạn NOT dùng AI? Task nào bạn prefer tự viết hoàn toàn?
**EN:** When do you NOT use AI? Which tasks you prefer to code by hand?

**Source:** [Standard Android interview canon](https://arxiv.org/abs/2502.18505) — 2026, ⚠️⚠️ low-confidence
**Quote:** *"Studies suggest AI copilots reduce productivity on complex novel tasks (industry 2025-2026)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-14-ai.md](../../week-2/day-14-ai.md)

#### 🇻🇳 Trả lời

Cryptography, auth flow, critical business logic, debugging race condition, security review. Any task cần context AI thiếu, hoặc legal/compliance.

**Điểm interviewer hay đào sâu:**
- complexity threshold
- training-data recency gap
- prompt-injection risk in agentic workflow

#### 🇬🇧 Answer

Crypto, auth, critical business rules, race condition debugging, security/compliance reviews — anything needing deep context AI lacks.

**What interviewers probe deeper:**
- complexity threshold
- training-data recency gap
- prompt-injection risk in agentic workflow

#### 🪤 Trap / common wrong answer

> Letting AI design DB schema without domain understanding.

#### 🔗 Follow-up questions

- *complexity threshold?*
- *training-data recency gap?*
- *prompt-injection risk in agentic workflow?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 5/5 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
