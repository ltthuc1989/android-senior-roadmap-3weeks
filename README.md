# Android Senior — 3 Weeks Interview Prep Roadmap

> Nhắm **Senior Android Engineer** tại Grab Vietnam, cũng áp dụng cho MoMo / Zalo / Be / Ahamove / Shopee và các cty senior mobile khác.
> **Volume:** 3 tuần × 10h/ngày = **210 giờ**. Roadmap đã qua **v2 refresh** sau senior-dev verify review.

**📌 Changelog v2 (sau verify report):**
- ➕ Day 00 Grab blog pre-read (proper nouns: Hermes, Message Center, Project Bonsai)
- ✂️ Day 06 Compose split → 06a + 06b (vì zero-exp Compose không thể cram 1 ngày)
- 🔄 Day 07 KMP → VoIP/Telecom/Number-masking (vì đây CHÍNH LÀ product Grab Interactive Communications)
- ➕ Day 11b Observability + Release Engineering (Grab signature topic)
- 🐛 Day 09 WebSocket rewrite + message ordering fix
- 🛠️ Day 12 Compose Compiler Gradle plugin (không freeCompilerArgs)
- ♻️ Day 05 version catalog modernize (Kotlin 2.1, BOM 2026, SDK 36)
- 🧩 DSA swap: Meeting Rooms II, K Closest, LRCR, Trie, Course Schedule II; Day 17 → Design DS
- 📝 Behavioral: +2 stories (Humility, Privacy), 90s target
- 🎤 Day 20: Pramp với human + canvas skeleton
- 🌙 Nightly English block Day 15-21

**📊 Pass rate (v2, honest):**
- Grab: **~70%** nếu hoàn thành đầy đủ (v1 chỉ 48-55%)
- Backup (MoMo/Be/Ahamove/Zalo): **~85%**
- Apply song song 3-4 cty: **~80% có ≥1 offer**

Chi tiết: [verify-report-v1.md](docs/references/verify-report-v1.md) + [00-overview.md](docs/00-overview.md).

---

---

## 📊 Tổng quan

| Tuần | Trọng tâm | Deliverable |
|------|-----------|-------------|
| **Tuần 1** | Foundation: Kotlin, Android, Architecture, Compose, KMP | 1 demo app mini-chat với Compose + Clean Arch |
| **Tuần 2** | Advanced: Network, Realtime, DB, Testing, Performance, Security, AI | 1 WebSocket client production-grade + báo cáo performance |
| **Tuần 3** | Interview: DSA + System Design + Behavioral + Mock | 7 system design docs + 30 LeetCode solved + 8 STAR stories |

---

## 🗂️ Mục lục

### Tài liệu nền
- [00 — Tổng quan & Đánh giá tỉ lệ pass](docs/00-overview.md)
- [01 — Nghiên cứu công ty VN](docs/01-company-research.md)
- [02 — AI requirements cho senior mobile](docs/02-ai-requirements.md)
- [03 — Progress tracker](docs/03-progress-tracker.md)

### Pre-work (2-3h, bắt buộc trước Day 01)
- [Day 00 — Grab Engineering Blog Pre-Read](docs/week-0/day-00-grab-blog-reading.md) ⚠️ **NEW**

### Tuần 1 — Foundation
- [Day 01 — Kotlin + Coroutines](docs/week-1/day-01-kotlin-coroutines.md)
- [Day 02 — Flow + Concurrency patterns](docs/week-1/day-02-flow-concurrency.md)
- [Day 03 — Android fundamentals + Process/Memory](docs/week-1/day-03-android-fundamentals.md)
- [Day 04 — Architecture: MVVM / MVI / Clean](docs/week-1/day-04-architecture.md)
- [Day 05 — Modularization](docs/week-1/day-05-modularization.md)
- [Day 06a — Compose Fundamentals](docs/week-1/day-06a-compose-fundamentals.md) ⚠️ **SPLIT**
- [Day 06b — Compose Advanced (strong-skipping, Navigation type-safe)](docs/week-1/day-06b-compose-advanced.md) ⚠️ **NEW**
- [Day 07 — VoIP + Telecom + Number-masking (+ KMP awareness)](docs/week-1/day-07-voip-telecom.md) ⚠️ **REPLACED**

### Tuần 2 — Advanced
- [Day 08 — Networking: Retrofit + OkHttp](docs/week-2/day-08-networking.md)
- [Day 09 — Realtime: WebSocket + gRPC](docs/week-2/day-09-realtime.md) ⚠️ **WebSocket rewrite v2**
- [Day 10 — Database: Room + Realm + migrations](docs/week-2/day-10-database.md)
- [Day 11 — Testing](docs/week-2/day-11-testing.md)
- [Day 11b — Observability + Release Engineering](docs/week-2/day-11b-observability.md) ⚠️ **NEW**
- [Day 12 — Performance + Baseline Profile](docs/week-2/day-12-performance.md) ⚠️ **Compose Compiler plugin v2**
- [Day 13 — Security](docs/week-2/day-13-security.md)
- [Day 14 — AI coding tools + On-device AI](docs/week-2/day-14-ai.md)

### Tuần 3 — Interview Practice
- [Day 15 — DSA: Array / String / Hash](docs/week-3/day-15-dsa-array.md)
- [Day 16 — DSA: Tree / Graph](docs/week-3/day-16-dsa-tree.md)
- [Day 17 — DSA: DP / Sliding window / Heap](docs/week-3/day-17-dsa-dp.md)
- [Day 18 — System Design: Chat (Grab Chat)](docs/week-3/day-18-sysdesign-chat.md)
- [Day 19 — System Design: Ride-hailing + Payment](docs/week-3/day-19-sysdesign-ride.md)
- [Day 20 — Mock full interview](docs/week-3/day-20-mock.md)
- [Day 21 — Behavioral + Final review](docs/week-3/day-21-behavioral.md)

### Tham khảo
- [Interview Questions Bank](docs/references/interview-questions/README.md) — 120 Q&A bilingual + 5 live-coding + 3 code review + 10 CV drill + 15 reverse interview
- [System Design Framework](docs/references/system-design-framework.md)
- [Behavioral STAR Stories](docs/references/behavioral-star.md)
- [Resources (sách, repo, blog)](docs/references/resources.md)

---

## 🤖 AI Mastery Track (7 ngày × 3h, parallel)

> Cạnh tranh VN 2026: Senior Android **phải mạnh AI tools**. 7 ngày × 3h song song với Grab roadmap → +20-30% pv Grab, differentiator vs mid-level.

- [Overview](docs/ai-mastery/README.md) — 7-day pacing, deliverables, checkpoint pv
- **🎓 [Workflow-Building Curriculum](docs/ai-mastery/workflow-building/README.md)** — Dạy TỰ XÂY workflow (không chỉ dùng workflow có sẵn). 8 module systematic + 6 case studies + 2 installable skills + capstone portfolio.
- **📌 PRE-READ:** [Grab AI Context](docs/ai-mastery/grab-ai-context.md) — GrabGPT, LLM-Kit, Cursor 98%, fixed-effects regression. Must-know for pv.
- **Tuần tool + workflow:** [A01 Claude Code](docs/ai-mastery/day-a01-claude-code.md) · [A02 Cursor](docs/ai-mastery/day-a02-cursor.md) · [A03 Copilot + compare](docs/ai-mastery/day-a03-copilot-compare.md) · [A04 Prompt engineering](docs/ai-mastery/day-a04-prompts.md) · [A05 Spec-driven](docs/ai-mastery/day-a05-spec-driven.md) · [A06 Multi-agent](docs/ai-mastery/day-a06-multi-agent.md) · [A07 MCP + skills](docs/ai-mastery/day-a07-mcp.md)
- **Projects + product AI:** [A08 Build feature](docs/ai-mastery/day-a08-build-feature.md) · [A09 XML→Compose migration](docs/ai-mastery/day-a09-migrate.md) · [A10 AI code review](docs/ai-mastery/day-a10-review.md) · [A11 Debug](docs/ai-mastery/day-a11-debug.md) · [A12 LLM API integration](docs/ai-mastery/day-a12-llm-api.md) · [A13 On-device Gemini Nano](docs/ai-mastery/day-a13-on-device.md) · [A14 Portfolio](docs/ai-mastery/day-a14-portfolio.md)
- **References:** [Prompts library (40+ prompts)](docs/ai-mastery/prompts-library.md) · [AI Anti-patterns](docs/ai-mastery/anti-patterns.md)

**Pass rate impact:** Grab Senior **~70% → ~80%** khi có portfolio AI tốt (từ Day A08, A14).

---

## ⏱️ Thời biểu gợi ý hằng ngày (10h)

| Khung giờ | Nội dung |
|-----------|----------|
| 07:00 – 09:00 | Lý thuyết (đọc docs, xem video) |
| 09:00 – 09:15 | Nghỉ |
| 09:15 – 12:00 | Code thực chiến |
| 12:00 – 13:30 | Nghỉ trưa + đi bộ |
| 13:30 – 16:30 | Code tiếp / bài tập sâu |
| 16:30 – 17:00 | Nghỉ |
| 17:00 – 19:00 | Flashcard, note, review |
| 19:00 – 20:00 | Nghỉ ăn |
| 20:00 – 21:30 | Mock mini / DSA warm-up / viết blog note |

---

## 🎯 Pass rate estimate

| Baseline | Hoàn thành 3 tuần 10h/ngày → pass Grab Senior |
|---|---|
| Mid-level 3-4 năm | **40–55%** |
| Strong mid 4-5 năm có production | **60–75%** |
| Senior solid 5+ năm, rusty | **80–90%** |
| Senior tương đương cty lớn | **85–95%** |

> Xem chi tiết tại [00-overview.md](docs/00-overview.md).

---

## ✅ Cách dùng repo này

1. Fork repo này về account của bạn
2. Mở [progress-tracker.md](docs/03-progress-tracker.md) → tick box mỗi ngày hoàn thành
3. Mỗi day file có 3 phần:
   - **📚 Lý thuyết** (2-3h) — link đọc + video
   - **💻 Code thực chiến** (4-5h) — bài tập có repo tham khảo
   - **🧪 Bài tập đóng cửa** (1-2h) — tự trả lời không nhìn docs
4. Commit note hằng ngày vào `notes/day-XX.md` của riêng bạn
5. Cuối tuần: tự chấm điểm checklist tuần đó

---

## 📝 License

MIT — free for personal use. Pull request welcome.
