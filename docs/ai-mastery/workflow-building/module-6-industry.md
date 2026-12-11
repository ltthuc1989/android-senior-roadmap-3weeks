# Module 6 — Industry Patterns (Reference)

> **Thời lượng:** 2h đọc + tra khi design | **Mục tiêu:** Library 10 pattern từ công ty hàng đầu + academic research. Đọc 1 lần; tra lại khi design workflow mới.

---

## Pattern 1 — Stripe Minions (Unattended PR Factory)

### What
Stripe runs AI coding agents that **autonomously** produce PRs. Code review by humans; implementation by agents.

### Who + source
- **Stripe**, in production early 2026
- Scale: **~1,300 PRs/week** merged từ unattended Minions
- Sources (secondary — verify against Stripe's own engineering blog): [Inside Stripe's AI Software Factory on Substack](https://rickhigh.substack.com/p/inside-stripes-ai-software-factory) · [ZenML case study](https://www.zenml.io/llmops-database/ai-powered-developer-productivity-with-minions-and-machine-to-machine-payments)

### When to adopt
- Có hosted dev environment isolated (Docker, Codespaces, Dagger)
- Có CI/CD pipeline comprehensive — AI needs fast feedback
- Internal tooling exposed via MCP
- Codebase has strong test culture — human doesn't verify logic, test does

### Trade-offs
- ✅ Scale dev throughput non-linearly
- ✅ Humans upgrade to review-only (higher leverage)
- ❌ Requires maturity (CI + hosted envs + MCP infra)
- ❌ Bad test suite = Minion ship bugs fast

### How to copy (solo / small team version)
1. **Hosted env:** Docker Compose với full project + database seeds
2. **Trigger:** `gh webhook` on Jira/issue label → launch Claude Code agent in container
3. **Max-2-CI-round cap:** sau 2 lần fail tests, stop, PR comment "needs human"
4. **Human gate:** PR goes to review queue; merge is human-only
5. **Observability:** Log tokens + duration + success rate per PR

### Try it: Case F — [Stripe-style unattended PR factory](case-studies/case-f-unattended-factory.md)

---

## Pattern 2 — Shopify Aquifer + River

### What
Shopify's internal AI platform `Aquifer` hosts an agent `River`. **1 in 8 merged PRs** at Shopify is co-authored by River.

### Who + source
- **Shopify**, production since mid-2026
- Sources: [Shopify Engineering — Under the River](https://shopify.engineering/under-the-river) · [Context Engineers case study](https://contextengineers.co/case-study-shopify.html) · [ZenML](https://www.zenml.io/llmops-database/building-production-ai-at-scale-with-internal-tooling-and-agent-based-systems)

### Key innovations
1. **Internal LLM proxy gateway** — mọi AI request từ mọi tool đi qua 1 gateway (centralized policy, observability, cost)
2. **MCP for internal systems** — expose internal APIs / DBs qua MCP, standardized access
3. **Permission-aware MCP** — AI only sees what user has permission to see (chống data leak)

### When to adopt
- Team có nhiều AI tool (Cursor + Copilot + Claude Code) → need central observability
- Internal API/DB sensitive — không được expose hết cho AI
- Cần audit trail compliance

### Trade-offs
- ✅ Central policy + cost control
- ✅ Security win (permission enforcement)
- ❌ Gateway single-point-of-failure
- ❌ Build + maintain gateway đắt

### How to copy (solo)
- **LLM proxy local:** chạy `litellm` hoặc `openrouter` proxy, point tất cả tools → proxy
- **Log requests:** proxy log mọi call → analyze bằng `jq`
- **Permission-aware MCP:** trong custom MCP server, check user token trước khi serve data

---

## Pattern 3 — Shopify Permission-aware MCP

### What
MCP server only serves data/actions **the invoking user has permission for**.

### Who
Shopify (within Aquifer).

### When
- Multi-tenant apps
- Compliance (GDPR, SOC2, HIPAA)
- Enterprise where AI shouldn't bypass user ACL

### How to implement

Pseudo-code TS:
```typescript
server.setRequestHandler(CallToolRequestSchema, async (req, context) => {
  const userToken = context.auth?.token;
  if (!userToken) return { error: "Unauthenticated" };

  const user = await verifyToken(userToken);
  const hasAccess = await checkPermission(user.id, req.params.name, req.params.arguments);

  if (!hasAccess) {
    await auditLog({ user: user.id, denied: req.params.name });
    return { error: "Permission denied" };
  }

  // Fetch data with user's own credentials (not service account)
  const data = await fetchWithUserCreds(user, req.params);
  return { content: [{ type: "text", text: data }] };
});
```

### Trade-offs
- ✅ Prevents AI from exfiltrating data user doesn't have
- ❌ Adds latency (permission check per call)
- ❌ Service account convenience lost

---

## Pattern 4 — Anthropic Dynamic Workflows

### What
Claude Code feature (June 2026) that orchestrates **many agents in a single workflow**, dynamically allocated based on task complexity.

### Who + source
- **Anthropic** (Claude Code team)
- Sources: [InfoQ announcement](https://infoq.com/news/2026/06/dynamic-workflows-claude-code) · [Anthropic Skills blog](https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills) · [Building agents with Skills](https://claude.com/blog/building-agents-with-skills-equipping-agents-for-specialized-work)

### When
- Task too complex for single agent context
- Need parallel exploration of alternatives
- Build-time acceptable (not latency-sensitive)

### Trade-offs
- ✅ Handles tasks 10x bigger than single agent
- ❌ Token cost multiplier (10-15x)
- ❌ Debugging harder (which agent went off-course?)

### How to adopt
- Claude Code: `Workflow` tool (schedule many agents in script)
- Or DIY with parallel `Agent` tool calls (parent orchestrator pattern)

See Module 3.5 orchestration + Case F.

---

## Pattern 5 — Anthropic Skills 9-Cluster Taxonomy

### What
Anthropic catalog of internal skills clusters into **9 categories**.

### Who + source
- **Anthropic**, internal observation 2026
- Source: [Lessons from building Claude Code — how we use skills](https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills)

### The 9 clusters (adapted for Android dev)
1. **Code generation** — scaffold ViewModel, Compose, test
2. **Code review** — correctness, security, perf
3. **Migration** — framework upgrade, API deprecation
4. **Debug** — crash analysis, ANR, memory
5. **Documentation** — ADR, README, release notes
6. **Setup / config** — new project, CI, dependencies
7. **Data analysis** — log parsing, metric trend
8. **Communication** — PR description, Slack post, email
9. **Research** — survey library, compare approaches

### How to use
Khi design skill mới, check: *"Which cluster am I in?"* Existing skills trong cluster đó có pattern bạn copy được không?

→ Phân loại skills repo thành clusters để browse.

---

## Pattern 6 — SWE-agent ACI (Agent-Computer Interface)

### What
Princeton NLP: performance of coding agent determined **by tool interface design**, not just model quality. Custom interface = big SWE-bench jump.

### Who + source
- **Princeton NLP** (John Yang, Carlos Jimenez et al.)
- Sources: [SWE-agent paper](https://arxiv.org/abs/2405.15793) · [ACI background](https://princeton-nlp.github.io/SWE-agent/background/aci)

### Key ACI design choices
1. **Linter gate** — `edit` command runs syntax linter immediately; blocks syntactically-broken edits
2. **100-line file viewer** — not 1000 lines, not 20 lines; 100 proved optimal for comprehension
3. **Filename-only search results** — showing match context confused model more than helped
4. **Compact file representations** — no raw cat; structured header

### When to adopt
- Building custom MCP server
- Noticing AI makes same kind of mistake repeatedly (= bad interface, not bad model)

### How to copy
- MCP tool ALWAYS runs validation before returning result
- MCP tool returns structured response, not raw dump
- `Grep` tool shows filename + line, not 10 lines context (file reading separately)
- `Edit` tool enforces exact string match (prevents silent partial match)

→ These are already in Claude Code's design. Your custom MCP should follow same principles.

---

## Pattern 7 — Agentless 2-Phase Pipeline

### What
UIUC paper: **skip agent decision loop**. Fixed 2-phase pipeline: localize bug → repair with multiple candidates → test filter.

### Who + source
- **UIUC** (Chunqiu Steven Xia, Yinlin Deng, Soren Dunn, Lingming Zhang)
- Source: [Agentless paper (arXiv:2407.01489)](https://arxiv.org/abs/2407.01489)
- Result: 27.33% SWE-bench Lite at **lowest cost** of open-source agents (as of July 2024)

### Why it beats agent loops for bug-fix
- Agent loops burn tokens on exploration
- Bug-fix scope narrow → exploration unnecessary
- Test suite is ground truth → use it as filter

### The pipeline
```
Phase 1: Localization
  ├── Scan file list (summarized)
  ├── Narrow to top 3 suspect files
  ├── Read files, narrow to top 3 classes/functions
  └── Output: target (file, function)

Phase 2: Repair
  ├── Generate N (≤10) patch candidates in parallel (multi-sample LLM call)
  ├── Apply each to scratch copy
  ├── Run test suite on each
  ├── Filter: keep only test-passing
  └── Rank: prefer smaller diff
```

### When to adopt
- Reproducible bug + test case exists
- Narrow scope (≤ 3 files likely)
- Cost-sensitive

### Trade-offs
- ✅ Cheap (no agent exploration)
- ✅ Deterministic — same input → same output class
- ❌ Fails when test coverage low (can't filter)
- ❌ Fails when fix needs broad refactor

### Try it: Case E — [Agentless bug-fix pipeline](case-studies/case-e-agentless-fix.md)

---

## Pattern 8 — GitHub Spec Kit (4-phase SDD)

### What
Spec-driven development toolkit: **spec → plan → tasks → impl**. Agent-agnostic (works with Copilot / Cursor / Claude Code).

### Who + source
- **GitHub**, open-source toolkit
- Sources: [Spec Kit site](https://github.github.com/spec-kit/) · [Microsoft announcement](https://developer.microsoft.com/blog/spec-driven-development-spec-kit/)
- 96K+ GitHub stars (per late 2025 reports), 200+ contributors, 30+ agent integrations

### The 4 phases
1. **Specify** — write `spec.md` (freeform, mô tả WHAT)
2. **Plan** — convert spec → implementation plan (HOW)
3. **Tasks** — break plan → task list (ordered, assignable)
4. **Implement** — run tasks (human or AI picks up)

### When to adopt
- Multi-engineer / multi-AI-tool team
- Want portability: spec portable across tools
- Business stakeholder wants to review spec (not code)

### How to copy
```bash
# Install Spec Kit CLI (example — check current repo for actual install)
npx @github/spec-kit@latest init my-feature
# Edits spec.md
npx @github/spec-kit plan
# Review generated plan
npx @github/spec-kit tasks
# Execute with Claude Code: /implement <task-id>
```

### Trade-offs
- ✅ Portable, team-friendly
- ✅ Spec = permanent artifact
- ❌ Workflow overhead for small tasks
- ❌ Still evolving — API churn

---

## Pattern 9 — AWS Kiro (EARS + Spec-Native IDE)

### What
IDE built around spec-driven development. Uses **EARS notation** for acceptance criteria. Workflow locked to Kiro IDE (fork of VS Code).

### Who + source
- **AWS** (replacing Amazon Q Developer May 2026)
- Sources: [Spec Kit vs Kiro vs Claude Code SDD](https://dev.to/rosgluk/github-spec-kit-vs-kiro-vs-claude-code-sdd-workflows-1fi1) · [Comprehensive SDD guide](https://medium.com/@visrow/comprehensive-guide-to-spec-driven-development-kiro-github-spec-kit-and-bmad-method-5d28ff61b9b1)

### Key innovations
- **EARS-first** — acceptance criteria mandatory, structured
- **3-phase workflow:** requirements → design → tasks
- **Spec-native** — IDE renders spec + plan + tasks UI, not just markdown

### When to adopt
- Starting new product / new team
- Want IDE-level support for SDD (vs markdown-only)
- Team OK with VS Code-based IDE

### Trade-offs
- ✅ EARS enforcement built-in
- ✅ Visual spec/plan/tasks workflow
- ❌ IDE lock-in (spec doesn't travel to Claude Code / Cursor easily)
- ❌ Paid tiers

### What to copy (without the IDE)
- Adopt **EARS notation** in your `spec.md` (Module 2.1)
- Use `designs/` folder for spec + plan + tasks files
- Trigger Claude Code to implement from task files

---

## Pattern 10 — Planner-Executor Handoff via MCP

### What
2-agent pattern: one agent plans, the other executes. Plan passed via MCP.

### Who
Pattern observed in Anthropic's Code with Claude session; general agentic literature.

### When to adopt
- Long-running tasks (planning phase expensive)
- Plan needs human review
- Executor needs restricted permission (safety)

### How to implement
```
Planner Agent (Claude Opus, broader tool access)
  ├── Read context, propose plan
  └── Write plan.json → shared MCP data store

→ Human reviews plan.json

Executor Agent (Claude Haiku/Sonnet, narrower tools)
  ├── Read plan.json from MCP
  └── Execute step-by-step, no re-planning
```

### Trade-offs
- ✅ Cheaper executor (smaller model for mechanical steps)
- ✅ Review gate between plan and execute
- ❌ Overhead: 2 agents vs 1
- ❌ Plan rigidity — executor can't adapt if context changes

---

## 🎤 Pv Talking Points (5 ready-to-say sentences)

Dùng trong pv để signal bạn biết industry state-of-the-art:

1. *"I know Stripe runs ~1,300 unattended Minion-produced PRs per week with a max-2-CI-round cap for safety. I applied that cap in my own skills to prevent infinite retry loops."*

2. *"Shopify's permission-aware MCP pattern — where the AI only sees data the invoking user has permission for — is how I'd approach enterprise AI integration at Grab. Fail-closed, audit log, no service accounts."*

3. *"Anthropic's Dynamic Workflows feature (June 2026) orchestrates many agents per workflow. For my own prep repo I used a simpler research → generate → verify pattern with Claude Code subagents — same philosophy, lower token cost. Audit trail is in `docs/references/verify-report-v1.md`."*

4. *"Princeton's SWE-agent paper showed the agent-computer interface matters more than model choice. When I build custom MCP servers, I follow that — linter gate on every edit, structured responses, no raw dumps."*

5. *"For bug-fix workflows I prefer the Agentless pattern over agent loops — localize then generate 5 candidates with test filter. UIUC paper showed 27% SWE-bench Lite at lowest cost. Cheaper and more deterministic for narrow scope."*

---

## 🔗 Cross-reference to cases

| Pattern | Applied in |
|---------|------------|
| 1 Stripe Minions | [Case F unattended factory](case-studies/case-f-unattended-factory.md) |
| 2-3 Shopify Aquifer / permission MCP | [Module 7.3](module-7-advanced.md) |
| 4 Dynamic Workflows | Build-time of this repo |
| 5 9-cluster taxonomy | [Module 3.1](module-3-implement.md) skill design |
| 6 SWE-agent ACI | [Case D custom MCP](case-studies/case-d-custom-mcp.md) design principles |
| 7 Agentless | [Case E agentless fix](case-studies/case-e-agentless-fix.md) |
| 8 Spec Kit | [Module 2](module-2-design.md) EARS |
| 9 Kiro EARS | [Module 2.1](module-2-design.md) |
| 10 Planner-Executor | [Module 3.5](module-3-implement.md) orchestration |

---

## 🔗 Resources

Tất cả URL đã inline trong mỗi pattern. Bookmark toàn section này.
