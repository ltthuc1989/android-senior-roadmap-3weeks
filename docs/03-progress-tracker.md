# 03 — Progress Tracker

> Tick box mỗi phần hoàn thành. Commit note hằng ngày để tự mình thấy tiến bộ.

---

## 🧭 Timeline updated (V2 — sau verify review)

| Original | Updated v2 |
|----------|-----------|
| 21 days | **1 pre-day + 23 days** |
| Day 06 Compose (1 day) | **Day 06a + 06b (2 days)** |
| Day 07 KMP (1 day) | **Day 07 VoIP/Telecom + KMP compressed** |
| Day 11 Testing | + **Day 11b Observability** |

⚠️ **Timeline tightens:** 23 days nội dung vào 21 days schedule → cần nén 2 ngày:
- Option A: Skip Day 15 Hard problems, dồn DSA → 1 ngày (Day 17 giữ Design DS, merge với Day 15 bài medium core)
- Option B: Kéo lịch ra 24 ngày (1 pre + 23) — recommended
- Option C: Skip Day 11b nếu không ưu tiên Firebase (không recommend)

---

## 📅 Day 00 (Pre-work, 2-3h — BẮT BUỘC trước Day 1) ⚠️ NEW

### Day 00 — Grab Engineering Blog Pre-Read
- [ ] Đọc 7 bài must-read Grab blog
- [ ] Note 5 talking points per bài
- [ ] Cheatsheet proper nouns in-print
- [ ] Vẽ sequence diagram chat basic
- [ ] Note commit

---

## 📅 Tuần 1 — Foundation (Days 1-7, giờ 8 slot gồm 06a+06b)

### Day 01 — Kotlin + Coroutines
- [ ] Lý thuyết (07:00–10:00)
- [ ] Code thực chiến (10:00–16:00)
- [ ] Bài tập đóng cửa (17:00–19:00)
- [ ] Checkpoint: Trả lời 5/5 câu không nhìn docs
- [ ] Note commit

### Day 02 — Flow + Concurrency
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: build 1 Flow pipeline có retry + combine
- [ ] Note commit

### Day 03 — Android Fundamentals
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: giải thích process death + SavedStateHandle
- [ ] Note commit

### Day 04 — Architecture
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: vẽ Clean Arch diagram cho chat screen
- [ ] Note commit

### Day 05 — Modularization
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: convert 1 feature sang module riêng
- [ ] Note commit

### Day 06a — Compose Fundamentals (CRITICAL) ⚠️ V2 SPLIT
- [ ] Lý thuyết: @Composable, state, side effects, Material 3
- [ ] Code: chat screen basic với scroll + state
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: 7/8 câu, chat screen chạy + preview
- [ ] Note commit

### Day 06b — Compose Advanced (CRITICAL) ⚠️ V2 SPLIT
- [ ] Lý thuyết: phases, strong-skipping, Compose Compiler plugin, Navigation type-safe
- [ ] Code: enable compiler metrics, migrate type-safe nav, shared element, accessibility
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: metrics report chạy, TalkBack đi qua được UI
- [ ] Note commit

### Day 07 — VoIP + Telecom + Number-masking (+KMP) ⚠️ V2 REPLACE
- [ ] Lý thuyết VoIP (CallsManager, WebRTC, FCM high-priority, number-masking)
- [ ] Lý thuyết KMP compressed (4h)
- [ ] Code: WebRTC sample analysis + CallStyle notification
- [ ] Bài tập: sequence diagram number-masking
- [ ] Checkpoint: 8/10 VoIP questions
- [ ] Note commit

### 📝 Tuần 1 retrospective
```
1. 3 điều học được tuần này:
   -
   -
   -

2. 3 điểm còn yếu cần bổ sung tuần 2:
   -
   -
   -

3. Thời gian thực tế vs plan (10h/ngày): __%
4. Mức độ sẵn sàng Compose /10: __
5. Có cần kéo thêm 1 ngày cho chủ đề nào? __
```

---

## 📅 Tuần 2 — Advanced (Days 8-14)

### Day 08 — Networking
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: Retrofit + auth refresh không race condition
- [ ] Note commit

### Day 09 — Realtime (WebSocket + gRPC)
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: WebSocket client production-grade
- [ ] Note commit

### Day 10 — Database
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: viết Room migration v1 → v2
- [ ] Note commit

### Day 11b — Observability + Release Engineering ⚠️ V2 NEW (6h, inserted)
- [ ] Lý thuyết: Crashlytics, Perf, Remote Config, FCM, Vitals, Project Bonsai
- [ ] Code: instrument demo app với Crashlytics custom keys
- [ ] Code: Remote Config feature flag toggle
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: 8/10 câu
- [ ] Note commit

### Day 11 — Testing
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: test ViewModel + Compose screen đạt >80% coverage
- [ ] Note commit

### Day 12 — Performance
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: Baseline Profile + đo startup time
- [ ] Note commit

### Day 13 — Security
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: cert pinning + biometric auth
- [ ] Note commit

### Day 14 — AI Tools + On-device AI
- [ ] Lý thuyết
- [ ] Code thực chiến
- [ ] Bài tập đóng cửa
- [ ] Checkpoint: ML Kit Smart Reply demo + dùng Cursor refactor
- [ ] Note commit

### 📝 Tuần 2 retrospective
```
1. Áp dụng được gì từ tuần 1? __
2. Weak spot cần fix trước tuần 3: __
3. Đã apply công ty nào? __
```

---

## 📅 Tuần 3 — Interview Practice (Days 15-21)

### Day 15 — DSA Array/String/Hash
- [ ] 10 bài LeetCode Medium
- [ ] Mỗi bài think-aloud, timer 30p
- [ ] Note pattern học được
- [ ] Checkpoint: pass 7/10 trong 30p

### Day 16 — DSA Tree/Graph
- [ ] 10 bài LeetCode Medium
- [ ] Note pattern BFS/DFS/Topo
- [ ] Checkpoint: pass 7/10 trong 30p

### Day 17 — DSA DP/Heap/Backtrack
- [ ] 8 bài LeetCode Medium
- [ ] Note DP state formulation
- [ ] Checkpoint: pass 5/8

### Day 18 — System Design: Grab Chat (CRITICAL)
- [ ] Tự design từ đầu, 60p
- [ ] So sánh với template
- [ ] Record voice + review
- [ ] Checkpoint: trình bày lại được 100% framework trong 60p

### Day 19 — System Design: Ride + Payment
- [ ] 2 cases, 60p mỗi case
- [ ] Record voice
- [ ] Checkpoint: identify đúng non-functional requirements

### Day 20 — Full Mock Interview
- [ ] 10p behavioral
- [ ] 45p coding
- [ ] 60p system design
- [ ] Self-score /10 từng phần
- [ ] Note weak point

### Day 21 — Behavioral + Final
- [ ] 8 STAR stories hoàn chỉnh
- [ ] Record voice từng câu
- [ ] Review toàn bộ roadmap
- [ ] Nghỉ ngơi buổi tối

### 📝 Tuần 3 retrospective
```
1. Pass rate self-estimate: __%
2. Top 3 strength: __
3. Top 3 weakness residual: __
4. Plan sau tuần 3: __
```

---

## 🎯 Final checklist trước pv Grab

### Technical
- [ ] Giải Medium LeetCode trong 30-40p
- [ ] Giải thích StateFlow vs SharedFlow vs LiveData
- [ ] Compose recomposition rules
- [ ] Clean Arch dependency flow
- [ ] WebSocket reconnect strategy
- [ ] Baseline Profile usage

### System Design
- [ ] Grab Chat end-to-end
- [ ] Ride-hailing matching
- [ ] Payment flow
- [ ] Framework: Requirements → API → Data → Client → Scale

### Behavioral (8 stories)
- [ ] Tech decision ownership
- [ ] Failed project + lesson
- [ ] Biggest impact (có metrics)
- [ ] Mentor/onboard
- [ ] Push-back stakeholder
- [ ] Learn new tech fast
- [ ] AI tool usage
- [ ] Cross-team collab (reframe solo dev)

### Logistics
- [ ] CV updated
- [ ] LinkedIn public, có keyword
- [ ] 3 companies applied as warm-up
- [ ] Grab applied
- [ ] English: smooth 30-min conversation
- [ ] Setup zoom/camera/mic cho onsite virtual

---

## 🤖 AI Mastery Track (parallel, 7 ngày × 3h)

Chạy song song Grab roadmap, buổi tối 20:00-23:00.

### Day A1 (3h) — Tool fluency 1
- [ ] [A01 Claude Code deep (1.5h)](ai-mastery/day-a01-claude-code.md)
  - [ ] Setup `.claude/commands/`, `.claude/skills/`, hook
  - [ ] Phân biệt fork vs fresh subagent
- [ ] [A02 Cursor fluency (1.5h)](ai-mastery/day-a02-cursor.md)
  - [ ] Install + `.cursor/rules/android.mdc`
  - [ ] Composer multi-file edit

### Day A2 (3h) — Tool fluency 2 + Prompts
- [ ] [A03 Copilot + compare (1.5h)](ai-mastery/day-a03-copilot-compare.md)
  - [ ] `.github/copilot-instructions.md`
  - [ ] Agent mode demo
  - [ ] Chọn stack 3 tools cho workflow cá nhân
- [ ] [A04 Prompt engineering (1.5h)](ai-mastery/day-a04-prompts.md)
  - [ ] Thử 10 prompt mẫu Android
  - [ ] Setup prompt caching (API)

### Day A3 (3h) — Workflow deep
- [ ] [A05 Spec-driven (1.5h)](ai-mastery/day-a05-spec-driven.md)
  - [ ] Viết spec `smart-reply.md`
  - [ ] TDD-with-AI thử 1 feature
- [ ] [A06 Multi-agent (1.5h)](ai-mastery/day-a06-multi-agent.md)
  - [ ] Chạy RGV pattern 1 lần trên project
  - [ ] Phân biệt parallel vs sequential

### Day A4 (3h) — MCP + Build feature
- [ ] [A07 MCP + skills + hooks (1.5h)](ai-mastery/day-a07-mcp.md)
  - [ ] Setup 3 MCP có sẵn
  - [ ] 1 custom MCP tool (gradle/adb)
  - [ ] 1 hook auto-test
- [ ] [A08 Build feature start (1.5h)](ai-mastery/day-a08-build-feature.md)
  - [ ] Setup Smart Reply chat demo project
  - [ ] Phase 1 (use case) complete

### Day A5 (3h) — Migration + Review
- [ ] [A09 XML→Compose migration (1.5h)](ai-mastery/day-a09-migrate.md)
  - [ ] Migrate 1 Fragment
  - [ ] Verify behavior parity
- [ ] [A10 AI code review (1.5h)](ai-mastery/day-a10-review.md)
  - [ ] `/code-review` thử 3 branches
  - [ ] 1 custom review skill
  - [ ] Adversarial reviewer prompt

### Day A6 (3h) — Debug + LLM API
- [ ] [A11 Debug + root-cause (1.5h)](ai-mastery/day-a11-debug.md)
  - [ ] Debug 1 crash real với AI
  - [ ] Memory leak trace analysis
- [ ] [A12 LLM API integration (1.5h)](ai-mastery/day-a12-llm-api.md)
  - [ ] Gemini streaming vào Compose chạy
  - [ ] Function calling demo
  - [ ] API key proxy backend setup

### Day A7 (3h) — On-device + Portfolio
- [ ] [A13 On-device Gemini Nano (1.5h)](ai-mastery/day-a13-on-device.md)
  - [ ] ML Kit Smart Reply working
  - [ ] Decision matrix thuộc lòng
- [ ] [A14 Portfolio (1.5h)](ai-mastery/day-a14-portfolio.md)
  - [ ] Demo app public GitHub + README
  - [ ] Blog post publish LinkedIn/dev.to
  - [ ] Video 5p
  - [ ] Metrics table ready

### Checkpoint pv (end of 7 ngày)

- [ ] Trả lời 3p cho 8 câu hỏi AI chuẩn pv senior 2026 (xem [AI README](ai-mastery/README.md))
- [ ] Portfolio package đủ 5 items
- [ ] Đã dùng Claude Code + Cursor + Copilot trong tuần vừa rồi
- [ ] Nói được 2 anti-pattern thật đã gặp
