# Interview Questions — Senior Android, Grab VN Prep

Bộ tài liệu luyện phỏng vấn Senior Android: **120 câu Q&A có citation** + **33 bài tập thực hành** (live coding, code review, CV drill, reverse interview).

← [Back to repo root](../../../README.md)

---

## 📚 Mục lục

### Phần 1 — Q&A bilingual theo chủ đề (120 câu)

| # | File | Qs | Chủ đề |
|---|------|----|--------|
| 01 | [`01-kotlin-coroutines.md`](01-kotlin-coroutines.md) | 10 | Kotlin & Coroutines (launch/async, structured concurrency, dispatchers) |
| 02 | [`02-flow-stateflow.md`](02-flow-stateflow.md) | 8 | Flow, StateFlow, SharedFlow — hot vs cold, backpressure |
| 03 | [`03-android-core.md`](03-android-core.md) | 10 | Lifecycle, Services, Intents, Context, process death |
| 04 | [`04-architecture.md`](04-architecture.md) | 8 | Clean Architecture, MVI/MVVM, modularization, DI |
| 05 | [`05-compose.md`](05-compose.md) | 10 | Compose recomposition, side effects, strong-skipping (Kotlin 2.x) |
| 06 | [`06-networking.md`](06-networking.md) | 6 | OkHttp, Retrofit, interceptors, gRPC, caching |
| 07 | [`07-database.md`](07-database.md) | 5 | Room, migrations, DataStore |
| 08 | [`08-testing.md`](08-testing.md) | 6 | MockK, Turbine, coroutine-test, deterministic time |
| 09 | [`09-performance.md`](09-performance.md) | 7 | Baseline Profile, Macrobenchmark, ANR, excessive wake locks |
| 10 | [`10-security.md`](10-security.md) | 5 | EncryptedSharedPrefs, Keystore, cert pinning, App Check |
| 11 | [`11-system-design.md`](11-system-design.md) | 6 | Offline-first, caching, pagination, feed, image upload |
| 12 | [`12-ai-workflow.md`](12-ai-workflow.md) | 5 | Cursor, Claude Code, MCP, prompt engineering (2026 new band) |
| 13 | [`13-behavioral.md`](13-behavioral.md) | 10 | STAR, Grab values — **VN only** (không dịch EN) |
| **14** | [`14-grab-voip-webrtc.md`](14-grab-voip-webrtc.md) ⭐ | 12 | **Grab IC:** VoIP, WebRTC, Telecom API, ANR patterns |
| **15** | [`15-grab-chat-realtime.md`](15-grab-chat-realtime.md) ⭐ | 8 | **Grab IC:** WebSocket/gRPC, Message Center, offline queue |
| **16** | [`16-grab-number-masking.md`](16-grab-number-masking.md) ⭐ | 5 | **Grab IC:** Proxy numbers, carrier integration, privacy |

### Phần 2 — Thực hành khía cạnh phỏng vấn (33 bài)

| # | File | Format | Nội dung |
|---|------|--------|----------|
| 17 | [`17-live-coding-transcripts.md`](17-live-coding-transcripts.md) | 5 mock sessions | Think-aloud + code + complexity + rubric (LRU TTL, rate limiter, debounce Flow, ride-matching...) |
| 18 | [`18-code-review-rounds.md`](18-code-review-rounds.md) | 3 PR mocks | Tìm 5 issue mỗi PR + grading rubric (offline queue, Compose pagination, OkHttp auth) |
| 19 | [`19-cv-deepdive-drill.md`](19-cv-deepdive-drill.md) | 10 scenarios | **Reframe solo-dev → leadership** cho 8 năm KN 1 mình (critical weakness) |
| 20 | [`20-reverse-interview.md`](20-reverse-interview.md) | 15 Qs → interviewer | Signal seniority: technical / team / growth / Grab values |

**Tổng cộng:** 153 exercises (120 Q&A + 5 live-coding + 3 code reviews + 10 CV drills + 15 reverse interview).

---

## 🎯 Cách dùng

### Chế độ ôn tập hàng ngày (gợi ý: 23 ngày để cycle hết)

- **Tuần 1 (day 1-7):** Technical Q&A cơ bản — files 01-10. Rule: 1 file/ngày, đọc câu hỏi trước (không xem hint), tự trả lời bằng tiếng Việt → đọc trả lời hệ thống → mock đọc EN answer thành tiếng (critical cho pv English).
- **Tuần 2 (day 8-14):** Technical sâu — files 11-16 (system design + AI + Grab-specific). Grab-specific files đọc **cả 3 lần**: VoIP/chat/number-masking là core JD.
- **Tuần 3 (day 15-21):** Behavioral + thực hành — file 13 (behavioral), rồi 17 live-coding (1 session/ngày × 5 ngày), 18 code review (1 PR/ngày × 3 ngày), 19 CV drill (2-3 scenario/ngày), 20 reverse interview (đọc hết + chọn 5 câu định hỏi khi pv).

### Khi gần ngày pv

- Luyện **CV deep-dive** (19) với bạn bè — đóng vai interviewer đào sâu.
- Luyện **reverse interview** (20): thuộc 5 câu sẽ hỏi lại — đây là signal seniority mạnh.
- Mock 1 live-coding session bất kỳ trong (17) với timer 45 phút, think-aloud bằng English.

---

## 🔍 Nguồn + Confidence disclaimer

Mọi câu hỏi đều có field `**Source:**` ghi rõ nguồn. Phân bố 121 câu Q&A:

| Nguồn | Số câu | Ghi chú |
|-------|--------|---------|
| GitHub curated banks | 68 | `anandwana001/android-interview`, `amitshekhariitbhu/android-interview-questions`, `tauqir295/android-interview-prep` — verified via URL |
| Canon (Android docs, RFC, WebRTC spec) | 51 | Standard interview questions anchored on official docs — không có source cá nhân cụ thể |
| Glassdoor Grab (via search summaries) | 2 | Glassdoor direct URL trả 403 Forbidden → chỉ lấy được quote fragments từ Google search preview |
| **Blind** | 0 | Threads tồn tại nhưng ẩn sau verified-employee login. Không usable as source. |
| **Viblo/Hashnode/dev.to Vietnamese** | 0 | Search nhiều query variants — không có "Grab Android interview VN" post. Thực tế, không phải fail search. |

### Confidence tags giải thích

- **✅ high-confidence** (88 câu): quote khớp exact với URL, nguồn kỹ thuật authoritative (Android docs, RFC, GitHub bank verified)
- **⚠️ medium-confidence** (31 câu): topic chuẩn nhưng URL chỉ cho CONTEXT, không phải interview quote
- **⚠️⚠️ low-confidence** (2 câu): canon không verify được, giữ lại vì khả năng Grab hỏi cao (AI workflow 2026)

### Files 14/15/16 Grab Interactive Communications — đọc kỹ

Grab **không public** câu hỏi interview của Interactive Communications team. 25 câu trong 3 file này là **canon-plus-context**: anchored trên:
- Android Telecom API + ConnectionService docs
- WebRTC specification + MDN + RFC 8839
- Grab Engineering blog: Message Center (Hermes gateway, gRPC, Kafka, DynamoDB ACK scheme), Live Activity
- Core-Telecom Android docs (Android 15+)

**Đừng phát biểu kiểu "Grab engineer từng hỏi câu này trên Blind"** — không có evidence. Treat as "đúng câu nên luyện cho team này" không phải "câu Grab hỏi candidate X".

---

## 📊 Cross-reference với roadmap

| Interview file | Day-N tương ứng |
|----------------|-----------------|
| 01-kotlin-coroutines | [day-01](../../week-1/day-01-kotlin-coroutines.md) |
| 02-flow-stateflow | [day-02](../../week-1/day-02-flow-concurrency.md) |
| 03-android-core | [day-03](../../week-1/day-03-android-fundamentals.md) |
| 04-architecture | [day-04](../../week-1/day-04-architecture.md) |
| 05-compose | [day-06a](../../week-1/day-06a-compose-fundamentals.md), [day-06b](../../week-1/day-06b-compose-advanced.md) |
| 09-performance | [day-11b-observability](../../week-2/day-11b-observability.md) |
| 11-system-design | [day-18-sysdesign-chat](../../week-3/day-18-sysdesign-chat.md), [day-19-sysdesign-ride-payment](../../week-3/day-19-sysdesign-ride-payment.md) |
| 13-behavioral | [day-21-behavioral](../../week-3/day-21-behavioral.md) + [`behavioral-star.md`](../behavioral-star.md) 10 stories |
| 14-grab-voip-webrtc | [day-07-voip-telecom](../../week-1/day-07-voip-telecom.md) |
| 15-grab-chat-realtime | [day-18-sysdesign-chat](../../week-3/day-18-sysdesign-chat.md) |
| 16-grab-number-masking | [day-07-voip-telecom](../../week-1/day-07-voip-telecom.md) |

---

## 🔗 Tài nguyên liên quan trong repo

- [`../behavioral-star.md`](../behavioral-star.md) — 10 stories STAR đầy đủ (chi tiết hơn file 13)
- [`../system-design-framework.md`](../system-design-framework.md) — khung giải system design
- [`../resources.md`](../resources.md) — list URL external
- [`../../00-overview.md`](../../00-overview.md) — pass rate honest disclaimer
- [`../../ai-mastery/workflow-building/`](../../ai-mastery/workflow-building/) — curriculum tự xây AI workflow (differentiator pv Grab)

---

## 📝 Pipeline sản xuất tài liệu này

1. **Research agent** (general-purpose, ~44 phút): systematic mining Glassdoor + Blind + 3 GitHub banks + Vietnamese dev community → output JSON 121 câu với source URL + confidence + hint
2. **Generator fork** (~60 phút): script expand JSON hints → 21 files bilingual Markdown
3. **Verify agent** (senior Android dev): check source URL không 404, VN/EN parallel, Grab Q đúng product, code snippet đúng syntax
4. **V2 fix fork**: apply BLOCKER + HIGH findings

JSON input: `/private/tmp/claude-501/s/263106110362/scratchpad/interview-questions-research.json`
Verify audit trail: [`../interview-questions-verify-report.md`](../interview-questions-verify-report.md) *(sau khi V2 chạy xong)*
