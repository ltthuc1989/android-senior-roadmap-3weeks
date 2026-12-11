# AI Mastery Plan — 7 ngày × 3h (14 topics) cho Senior Android Dev

> **Mục tiêu:** Trong 7 ngày (3h/ngày, 2 topics/ngày, chạy **song song** Grab roadmap), thành thạo AI dev tools + product AI integration đủ để **cạnh tranh tại VN 2026** — nơi mọi Senior Android đều đang dùng Copilot/Cursor/Claude Code.

---

## 🎓 Workflow-Building Curriculum

**Khác biệt với rest of AI Mastery:** Phần còn lại dạy bạn **dùng** AI tools. Curriculum này dạy bạn **tự xây workflow** cho bất kỳ mục tiêu dev nào — systematic, 8 module, step-by-step, có case studies + capstone portfolio.

→ Vào **[workflow-building/README.md](workflow-building/README.md)**

**Khi nào dùng:** Sau khi làm Day A01-A07 (biết Claude Code + MCP cơ bản), hoặc song song nếu đã quen tools.

---

> **📌 ĐỌC TRƯỚC DAY 1:** [grab-ai-context.md](grab-ai-context.md) — Grab AI stack (GrabGPT, LLM-Kit, Cursor 98% adoption, fixed-effects regression). 30 phút, must-know cho pv.

## 🎯 Tại sao phải mạnh mảng AI?

Thị trường VN 2026 đã thay đổi:

| Trend | Thực tế |
|-------|---------|
| **JD yêu cầu AI tools** | 60-70% JD senior Android VN có "GitHub Copilot / Cursor / Claude Code" |
| **Productivity gap** | Senior dùng AI tốt: 2-3x throughput vs senior không dùng |
| **Pv có hỏi** | "Bạn dùng AI tool thế nào?" trở thành câu chuẩn ở 80% pv senior |
| **On-device AI product** | Grab, MoMo, Zalo đều có feature AI (smart reply, recommendation) |
| **Lương** | Senior biết AI product: +20-40% so với senior pure Android |

> **Nếu bạn không nổi bật về AI, bạn bị mid-level có AI vượt mặt.**

---

## 📊 3 layer phải master

| Layer | Nội dung | Thời gian |
|-------|----------|-----------|
| **L1 — Tool Fluency** | Dùng Copilot/Cursor/Claude Code trôi chảy hằng ngày | Day 1-3 (3 ngày) |
| **L2 — Workflow Mastery** | Prompt engineering, agentic workflows, custom rules | Day 4-9 (6 ngày) |
| **L3 — Product Integration** | Tích hợp LLM API + on-device AI vào Android app | Day 10-14 (5 ngày) |

---

## ⏱️ 7-day pacing (3h/ngày)

| Ngày | Session 1 (1.5h, 20:00-21:30) | Session 2 (1.5h, 21:30-23:00) |
|------|------------------------------|-------------------------------|
| **Day 1** | [A01 Claude Code deep](day-a01-claude-code.md) | [A02 Cursor fluency](day-a02-cursor.md) |
| **Day 2** | [A03 Copilot + compare](day-a03-copilot-compare.md) | [A04 Prompt engineering](day-a04-prompts.md) |
| **Day 3** | [A05 Spec-driven](day-a05-spec-driven.md) | [A06 Multi-agent patterns](day-a06-multi-agent.md) |
| **Day 4** ⚠️ | [A07 MCP + skills + hooks](day-a07-mcp.md) | [A08 Build feature start](day-a08-build-feature.md) |

> **⚠️ Day 4 pacing note:** A07 "build custom MCP server from zero in 1.5h" là unrealistic. **Thực tế:** fork repo [android-mcp](https://github.com/example/android-mcp) template, customize trong 1.5h. A08 chỉ "build feature start" — spec + scaffold, không ship full feature.
| **Day 5** | [A09 XML→Compose migration](day-a09-migrate.md) | [A10 AI code review](day-a10-review.md) |
| **Day 6** | [A11 Debug + root-cause](day-a11-debug.md) | [A12 LLM API integration](day-a12-llm-api.md) |
| **Day 7** ⚠️ | [A13 On-device Gemini Nano](day-a13-on-device.md) | [A14 Portfolio polish](day-a14-portfolio.md) |

> **⚠️ Day 7 pacing note:** A14 portfolio polish (blog + video + measurement writeup) **vượt 1.5h**. Plan **buffer day sau Day 7** (2-3h thêm) để publish LinkedIn post, record video, viết blog. Đừng ép xong trong session.

→ Tổng **21 giờ** (7 × 3h), parallel với Grab roadmap chính (tuần 1 hoặc tuần 2).

### Reference
- [AI prompt library cho Android](prompts-library.md)
- [Common AI anti-patterns](anti-patterns.md)

---

## ⏱️ Thời biểu gợi ý (3h/ngày)

Chèn buổi tối sau Grab roadmap:

| Thời gian | Hoạt động |
|-----------|-----------|
| **20:00-20:15** | Review Grab roadmap xong, ăn snack |
| **20:15-21:30** | Session 1: Topic đầu (1.5h) — lý thuyết + bài tập |
| **21:30-21:45** | Nghỉ ngắn |
| **21:45-23:00** | Session 2: Topic sau (1.5h) — thực chiến |
| **23:00** | Nghỉ, ngủ |

→ Tổng **3h/ngày × 7 ngày = 21 giờ**.

### Nếu muốn giãn ra
- Giãn thành **14 ngày × 1.5h** (mỗi ngày 1 topic) — nhẹ hơn nhưng kéo dài

---

## 🎓 Pre-requisite (bạn đã có)

- Claude Code CLI đã cài ✅
- VS Code + Claude Code extension ✅
- Account OpenAI / Anthropic / Google (chuẩn bị sẵn)

## 💰 Chi phí

| Tool | Giá | Cần không |
|------|-----|-----------|
| **Claude Code Pro** | $20/tháng | ⭐ Must |
| **Cursor Pro** | $20/tháng | ⭐ Must (so sánh với Claude Code) |
| **GitHub Copilot** | $10/tháng | 🟡 Nice (có free tier) |
| **Gemini API** | Free tier đủ demo | ⭐ Must cho Day A12 |
| **Claude API** | $5 credit đủ demo | 🟡 Nice |

Tổng: ~**$50-60 cho 1 tháng học + có xài tiếp**.

---

## 🎯 Deliverable cuối 7 ngày

Bạn phải có **portfolio** gồm:

1. **1 Android app demo** build 100% với Claude Code workflow (public GitHub)
2. **1 blog post** (LinkedIn/dev.to): "How I ship 3x faster as Android Senior with AI"
3. **1 video demo 5 phút**: show workflow AI từ idea → code → test → ship
4. **1 custom skill / slash command** đóng góp cho Claude Code
5. **Metrics đo được**: "Trước AI X giờ/feature, sau AI Y giờ/feature" (có số)

→ **Mang vào pv Grab:** "Đây là cách tôi work. Đây là 1 feature tôi build 4h thay vì 2 ngày."

---

## 💡 Mindset shift bắt buộc

### SAI (dev cũ)
- "AI chỉ là auto-complete thông minh hơn"
- "Tôi không trust AI, tự code nhanh hơn"
- "AI làm dev lười"

### ĐÚNG (senior 2026)
- "AI là junior dev mình mentor — mình review, mình quyết"
- "Prompt engineering = tech skill bắt buộc như Git"
- "Agentic workflow = biết orchestrate nhiều AI để solve problem lớn"
- "Measuring AI output = kỹ năng senior critical"

---

## 📊 Checkpoint sẵn sàng pv

Cuối 7 ngày, bạn **phải** nói được 3 phút cho mỗi câu:

1. "Bạn dùng Claude Code / Cursor / Copilot — chọn thế nào?"
2. "Prompt engineering — ví dụ cụ thể bạn tối ưu?"
3. "Khi AI sinh code sai, bạn phát hiện thế nào?"
4. "Agentic workflow — bạn đã làm gì?"
5. "AI thay đổi role senior Android thế nào?"
6. "On-device AI vs cloud API — chọn khi nào?"
7. "Bạn đo productivity AI bằng gì?"
8. "AI có security concern gì cho Android dev?"

→ Xem [anti-patterns.md](anti-patterns.md) để tránh trả lời sai.

---

## 🚀 Bắt đầu

Chạy ngày đầu tiên: [Day A1 — Claude Code deep](day-a01-claude-code.md).
