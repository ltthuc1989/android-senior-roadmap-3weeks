# 🎓 Workflow-Building Curriculum

> **Khác biệt với rest of AI Mastery:** Phần còn lại dạy bạn **dùng** AI tools. Curriculum này dạy bạn **tự xây workflow** cho bất kỳ mục tiêu dev nào — như kỹ sư viết design doc, chọn architecture, implement, đo đạc, iterate.

## 🎯 Outcome

Sau 8 module, bạn có thể:

1. Nhận 1 objective mới (vd: "auto-review PR Android theo checklist công ty") → tự decompose + chọn architecture + implement + measure
2. Giải thích pv được **vì sao** chọn multi-agent chứ không single-shot, **vì sao** Agentless cho bug-fix
3. Trích dẫn industry pattern (Stripe max-2-CI-round, Shopify permission-aware MCP, Agentless 2-phase)
4. Ship 1 workflow của chính bạn (capstone) — portfolio piece

---

## 📍 Learning path

```
                 ┌─────────────────┐
                 │ Module 1        │  Foundations: mental model + primitives
                 │ (4-5h)          │  Đọc + làm bài tập "hello skill"
                 └────────┬────────┘
                          ▼
                 ┌─────────────────┐
                 │ Module 2        │  Design method: objective → spec
                 │ (6-7h)          │  Làm 1 design doc cho 1 objective của mình
                 └────────┬────────┘
                          ▼
                 ┌─────────────────┐
                 │ Module 3        │  Implement: write skill + MCP + hook
                 │ (8-10h)         │  Làm 1 skill + wire 1 MCP server
                 └────────┬────────┘
                          ▼
                 ┌─────────────────┐
                 │ Module 4        │  Verify + Iterate: test + log + measure
                 │ (3-4h)          │  Chạy dry-run 5 lần + review
                 └────────┬────────┘
                          ▼
   ┌──────────────────────┼──────────────────────┐
   ▼                      ▼                      ▼
┌──────────┐      ┌──────────┐           ┌──────────┐
│ Case A-F │      │ Module 6 │           │ Module 7 │
│ (12-18h) │      │ Industry │           │ Advanced │
│ Practice │      │  (2h ref)│           │ (4-6h)   │
└────┬─────┘      └────┬─────┘           └────┬─────┘
     └──────────────────┴──────────────────────┘
                          ▼
                 ┌─────────────────┐
                 │ Module 8        │  Capstone: tự chọn objective, ship
                 │ (6-10h)         │  1 workflow mới + blog post
                 └─────────────────┘
```

**Tổng thời gian:** 45-60h — có thể rải trong 2-3 tuần (3h/tối), hoặc intensive 1 tuần.

---

## ⏱️ Thời lượng từng module

| # | Module | Giờ | Required? |
|---|--------|-----|-----------|
| 1 | [Foundations](module-1-foundations.md) | 4-5h | ⭐ Must |
| 2 | [Design method](module-2-design.md) | 6-7h | ⭐ Must |
| 3 | [Implement](module-3-implement.md) | 8-10h | ⭐ Must |
| 4 | [Verify + Iterate](module-4-verify.md) | 3-4h | ⭐ Must |
| 5 | [Case studies A-H](case-studies/) | 14-20h | 🔸 Chọn 3-4 case; G/H are Grab-specific |
| 6 | [Industry patterns](module-6-industry.md) | 2h (reference) | 🔸 Tra khi design |
| 7 | [Advanced](module-7-advanced.md) | 4-6h | 🔹 Sau 2 case studies |
| 8 | [Capstone](module-8-capstone.md) | 6-10h | ⭐ Must (portfolio) |
| 9 | [Skill Authoring Craft](module-9-skill-authoring-craft.md) | 5-6h | ⭐ Must (template chuẩn + verify methodology) |

---

## ✅ Prerequisites check

Trước khi bắt đầu Module 1, bạn **nên có**:

- [ ] Claude Code CLI đã cài + login (nếu chưa: `npm install -g @anthropic-ai/claude-code`)
- [ ] `gh` CLI đã auth (nếu chưa: `brew install gh && gh auth login`)
- [ ] Node 20+ cho Module 3.3 (build MCP server)
- [ ] 1 Android project có thể experiment (project cá nhân, không phải production critical)
- [ ] Đã đọc [Day A01 Claude Code deep](../day-a01-claude-code.md) và [Day A07 MCP](../day-a07-mcp.md) — nếu chưa, đọc trước
- [ ] Hiểu Git branching + PR workflow cơ bản

Nếu check thiếu > 2 → quay lại đọc Week A của AI Mastery Track trước.

---

## 🧪 Self-assessment: "Can I build a workflow?"

Trả lời tự thân — nếu **dưới 6/10 đúng** cuối curriculum = cần đọc lại Module 2-3.

1. Khi nào dùng Skill vs Hook vs Memory vs Subagent?
2. EARS notation có 5 format — kể tên + ví dụ mỗi cái?
3. Architecture A (stateless) vs D (Agentless) khác gì về failure mode?
4. Khi nào fork subagent thay vì fresh?
5. Giải thích MCP session lifecycle (initialize → capabilities → tool calls → shutdown)?
6. Guard-rail "max 2 CI rounds" đến từ pattern nào, công ty nào?
7. SKILL.md frontmatter cần những field gì?
8. PostToolUse hook triggered khi nào, có thể làm gì?
9. Prompt caching giảm cost ~bao nhiêu % write?
10. Shopify permission-aware MCP là gì, giải quyết vấn đề gì?

---

## 📚 Table of Contents

### Modules (học tuần tự)
- [Module 1 — Foundations](module-1-foundations.md) *(mental model + primitives + safety)*
- [Module 2 — Design method](module-2-design.md) *(EARS + decomposition + architecture choice)*
- [Module 3 — Implement](module-3-implement.md) *(skill + MCP + hook + orchestration)*
- [Module 4 — Verify + Iterate](module-4-verify.md) *(test + log + measure)*
- [Module 9 — Skill Authoring Craft](module-9-skill-authoring-craft.md) *(template chuẩn industry + 4 verify methods — senior differentiator)*

### Case studies (chọn 3-4 làm thực chiến)
- [Case A — Jira → PR](case-studies/case-a-jira-to-pr.md) *(basic, plan-then-execute)*
- [Case B — XML → Compose migration](case-studies/case-b-xml-to-compose.md) *(iterative checkpoints)*
- [Case C — Debug ANR](case-studies/case-c-debug-anr.md) *(Agentless-leaning)*
- [Case D — Custom MCP server](case-studies/case-d-custom-mcp.md) *(portfolio piece)*
- [Case E — Agentless bug-fix pipeline](case-studies/case-e-agentless-fix.md) *(advanced)*
- [Case F — Stripe-style unattended PR factory](case-studies/case-f-unattended-factory.md) *(advanced)*
- [Case G — VoIP ANR root-cause workflow](case-studies/case-g-voip-anr.md) *(⭐ Grab Interactive Communications)*
- [Case H — Chat reconnect with resume-from-seq](case-studies/case-h-chat-reconnect.md) *(⭐ Grab Message Center pattern)*

### Reference
- [Module 6 — Industry patterns](module-6-industry.md) *(10 patterns từ Stripe/Shopify/Anthropic/Princeton/UIUC/GitHub/AWS)*
- [Module 7 — Advanced](module-7-advanced.md) *(context engineering, cost control, permission-aware MCP)*

### Capstone
- [Module 8 — Capstone](module-8-capstone.md) *(tự chọn objective, ship 1 workflow)*

### Skill Authoring Craft (must — distinguishes senior from junior)
- [Module 9 — Skill Authoring Craft](module-9-skill-authoring-craft.md) *(template chuẩn, 7-step process, 4 verify methods — research-backed với 32 citations)*
- [Cheatsheet 1 page](skill-authoring-cheatsheet.md) *(in / screenshot ref)*

### Installable skills (portfolio)
- [skills/jira-to-pr/SKILL.md](skills/jira-to-pr/SKILL.md) *(v0.2 — rewritten theo Module 9 template)*
- [skills/skill-review-pr/SKILL.md](skills/skill-review-pr/SKILL.md) *(⭐ new — 4-dimension parallel subagent reviewer)*
- [skills/android-agentless-fix/SKILL.md](skills/android-agentless-fix/SKILL.md)

---

## 🚀 Bắt đầu

Mở [Module 1 — Foundations](module-1-foundations.md).

---

## 💡 Tips học

- **Đọc ↔ Làm đan xen** — đừng đọc hết 8 module mới làm. Đọc Module 1 → làm bài tập. Đọc Module 2 → làm design doc. Rồi quay lại nếu cần.
- **1 case study trước khi Module 7** — Module 7 advanced chỉ sticky khi bạn đã trải qua ≥ 2 case.
- **Capstone là xương sống portfolio** — chọn objective thực tế bạn sẽ dùng mỗi tuần, không demo toy.
- **Commit sớm, commit nhỏ** — mỗi skill + mỗi design doc = 1 commit. Dễ rollback.
- **Dry-run first, always** — guard-rail đầu tiên bạn implement là `--dry-run` flag.
