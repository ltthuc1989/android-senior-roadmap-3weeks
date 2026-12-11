# Day A06 — Multi-Agent Patterns

> **Thời lượng:** 1.5h | **Mục tiêu:** Orchestrate nhiều AI agent solve problem lớn | **Link ngày:** Day 3 Session 2

## 🎯 Mục tiêu học được

- Pattern **orchestrator-worker** (Claude Code chuẩn)
- Pattern **research → generate → verify** (dùng để build repo này)
- **Fork** vs **fresh subagent** trong Claude Code
- Khi parallel, khi sequential
- Cost + context management

## 🆕 What's new 2026

- **`Agent` tool** của Claude Code với `subagent_type: "fork"` — inherit context
- **Multi-agent workflows** trong Anthropic Cookbook
- **AutoGen, CrewAI, LangGraph** — framework orchestration (nếu dev Python)
- **MCP + agents**: agents dùng MCP tools như human

### Anthropic multi-agent research paper — con số đúng ngữ cảnh

- **"90.2% improvement"** là cho **RESEARCH tasks cụ thể** (không phải cho coding/general)
- **"15x token cost"** chỉ khi parallel agents **không share cache** (fresh subagents)
- **Fork pattern** (inherits + shares prompt cache) **rẻ hơn nhiều** so với fresh agents
- → Dùng fork khi có thể, fresh chỉ khi cần context isolation

### Grab's LLM-Kit tie-in

- Grab có **500+ internal agents** chạy production trên LLM-Kit framework
- Scale tham khảo cho orchestrator-worker pattern ở enterprise
- Pv talking point: "My repo multi-agent pattern is a scaled-down version of what Grab's LLM-Kit abstracts for 500+ agents"

## 📚 Lý thuyết (30-45p)

### 3 pattern chính

#### 1. Orchestrator-Worker
```
      [Parent Claude]
            ↓ spawn
   ┌────────┼────────┐
   ↓        ↓        ↓
 [W1]    [W2]    [W3]   
  parallel workers
   ↓        ↓        ↓
   └────────┼────────┘
            ↓ merge
      [Parent synthesizes]
```
- Khi: task chia được thành N phần độc lập
- Ví dụ: review 20 file, mỗi worker 1-2 file

#### 2. Research → Generate → Verify (RGV)
```
[Research agent] → research-notes.md
       ↓
[Generator agent] → code/docs
       ↓
[Verifier agent] → findings.md
       ↓
[Parent] applies fixes
```
- Khi: cần output chất lượng cao, có audit trail
- Ví dụ: build repo này ⭐

#### 3. Hierarchical / Nested
```
[Parent]
  ↓
[Manager agent] → spawn [W1][W2][W3]
                  ↓
              [sub-worker]
```
- Khi: complex task cần sub-planning
- Caveat: dễ cost blow-up, hạn chế depth ≤ 2

### Fork vs Fresh

| Aspect | Fork (`subagent_type: "fork"`) | Fresh (general-purpose, Explore, ...) |
|--------|-------------------------------|---------------------------------------|
| **Context** | Inherit full parent context | Zero context, brief từ đầu |
| **Prompt** | Directive (what to do) | Full briefing (what+context) |
| **Cost** | Share prompt cache với parent | New cache |
| **Use case** | Continue parent work | Independent research |
| **Output in parent** | Only final report (no tool noise) | Only final report |

### Parallel vs Sequential

- **Parallel** (một message, nhiều tool calls): agents không phụ thuộc nhau
- **Sequential**: agent sau cần output của agent trước (research → generate)

### Self-reference: Repo này được build thế nào

**Chính xác pattern RGV, 3 vòng:**

1. **Vòng 1 — Research + Generate song song:**
   - Research fork: `research-notes.md` (476 dòng)
   - Generator fork: 29 files roadmap
2. **Verify fresh agent (senior-dev role):**
   - Output: `docs/references/verify-report-v1.md` (474 dòng)
   - Chấm: 48-55% pass rate v1 (thấp hơn kỳ vọng)
3. **Vòng 2 — V2 Fix fork:**
   - Fix 4 BLOCKER (VoIP, Compose split, Observability, Grab blog)
   - Fix 12 HIGH
   - Pass rate → ~70%

→ Audit trail: `docs/references/verify-report-v1.md`.

## 💻 Thực chiến (45-60p)

### Bài 1 — Spawn 3 agent cho task Android (30p)

Task: "Audit 1 Android project cho senior-level readiness"

```
Research agent (fresh, Explore):
  "Search project for: deprecated APIs, LiveData usage, RxJava remnants,
   XML Views, missing Compose adoption. Output: audit-findings.md"

Generator agent (fork):
  "Given audit-findings.md, write migration plan: priority list,
   estimated effort, code samples for top 5 issues."

Verify agent (fresh, senior-dev):
  "Review migration plan. Check: realistic timeline, impact ranking,
   missed items. Output: verify-report.md."
```

→ Chạy trên project bạn có.

### Bài 2 — Fork hay Fresh? (10p)

Phân loại 5 task:

1. Research about WebRTC architecture → **Fresh** (independent, no parent context needed)
2. Continue refactoring the file I'm looking at → **Fork** (needs context)
3. Review my PR as adversarial reviewer → **Fresh** (independent perspective)
4. Summarize the long conversation we just had → **Fork** (needs context)
5. Generate 20 unit tests for the class I pasted → **Fork** (needs class code)

### Bài 3 — Cost awareness (15p)

Tính cost ước lượng cho pattern RGV:

```
Research fork: ~100K subagent tokens
Generator fork: ~200K subagent tokens
Verify fresh: ~180K subagent tokens
-------
Total: ~480K tokens
Pricing Opus 2026: ~$15/M in + $75/M out
Rough: $5-8 cho 1 iteration RGV lớn
```

→ Worth it khi output = nhiều giờ dev work.

## 🧪 Bài tập đóng cửa (15-20p)

1. 3 lý do dùng fork hơn fresh?
2. Khi nào sequential > parallel?
3. "Permission laundering" là gì? Cách tránh?
4. Verify agent có nên có quyền commit/push không? Vì sao?
5. Draw sơ đồ RGV cho task "Migrate 1 module XML → Compose".

## ✅ Checkpoint

- [ ] Đã chạy ≥ 1 pattern RGV trên project thật
- [ ] Phân biệt fork vs fresh, parallel vs sequential
- [ ] Biết đọc verify report + apply critical fixes
- [ ] Hiểu cost structure, không blow budget

## 🔗 Resources

- [Anthropic multi-agent cookbook](https://github.com/anthropics/claude-cookbooks)
- [Agent patterns — Anthropic](https://www.anthropic.com/research/building-effective-agents)
- [AWS Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/)
- [verify-report-v1.md trong repo này](../references/verify-report-v1.md)
