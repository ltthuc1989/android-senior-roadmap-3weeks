# 00 — Tổng quan & Đánh giá pass rate

> ⚠️ **Honest disclaimer về pass rate:** Các con số % pass trong tài liệu này (~70% target Grab, ~85% backup companies) là **ước lượng dựa trên BigTech senior Android interview pattern**, KHÔNG phải số liệu thực tế từ Grab VN. Grab không public pass rate, Blind/Glassdoor VN có rất ít data points. Dùng con số để **so sánh tương đối** giữa roadmap tuân thủ vs không, đừng tin tuyệt đối. Thực tế pass phụ thuộc candidate bar interviewer, team hiring urgency, fit cultural — những yếu tố roadmap không điều khiển được.

## 🎯 Mục tiêu

Chuẩn bị phỏng vấn **Senior Android Engineer** tại **Grab Vietnam** (và các cty tương đương: MoMo, Zalo, Be, Ahamove, Shopee, Techcombank) trong **3 tuần × 10h/ngày**.

---

## 👤 Candidate profile (bản thân)

- **8 năm KN Android** (đủ cho Senior, dư ngưỡng 5+ của Grab)
- **Stack hiện có:** Kotlin + XML Views
- **Gap chính:**
  - ❌ Chưa làm Compose production
  - ❌ Outdated ~2 năm (chưa update modern Android 2024-2026)
- **Lợi thế:**
  - ✅ 8 năm production → đã trải qua config change, memory leak, ANR, scaling pain thật
  - ✅ Có Kotlin basics, chỉ cần học stack mới, không học từ zero
  - ✅ Có war stories cho behavioral (impact, conflict, mentor)
- **Điểm yếu đã xác định:**
  - ⚠️ **Leadership / teamwork** — phần lớn làm solo 1-person-project, ít kinh nghiệm mentor/collab/code review team lớn

### 🎯 Chiến lược xử lý điểm yếu leadership

Solo dev KHÔNG phải điểm fail nếu biết **frame lại** câu chuyện:

| Cách frame SAI (tránh) | Cách frame ĐÚNG |
|------------------------|------------------|
| "Tôi chủ yếu làm 1 mình" | "Tôi own end-to-end 1 project, từ architecture → ship → maintain" |
| "Chưa manage ai" | "Tôi tự quyết định tech stack, API design, timeline — như 1 tech lead cho project đó" |
| "Ít code review" | "Tôi self-review nghiêm, viết doc để handover + onboard người mới" |
| "Không có conflict để kể" | "Tôi đã push-back stakeholder khi requirement không realistic về timeline/tech" |

### Solo dev → Leadership stories (8 năm có đủ):

1. **Tech decision ownership** — chọn Kotlin thay Java, chọn MVVM, chọn Retrofit — vì sao
2. **Stakeholder management** — làm việc với PM/designer, push-back scope
3. **Mentor gián tiếp** — write tech blog, open source, trả lời StackOverflow
4. **Onboard người mới** — viết README, doc architecture để người join sau đọc
5. **Cross-team collaboration** — làm với backend/QA/design dù team mình chỉ 1 người
6. **Technical writing** — write ADR (Architecture Decision Record), post-mortem
7. **Process improvement** — intro CI/CD, migrate RxJava → Coroutines solo
8. **Knowledge sharing** — present ở brown bag / internal tech talk

> **Roadmap sẽ chuẩn bị riêng:** [behavioral-star.md](references/behavioral-star.md) có template "solo dev → leadership" để bạn fill.

---

## 📊 Pass rate estimate (⚠️ updated V2 sau verify report)

### Honest numbers (after senior-dev verify review)

**Verify report concluded original 65-80% was optimistic by 15-20 pts** vì bỏ sót:
- VoIP/WebRTC/number-masking (CHÍNH LÀ product của team đang tuyển)
- Compose 1-day cho zero-exp dev là bất khả thi
- Thiếu Firebase/observability/release engineering (Grab signature topic)

### V1 (roadmap gốc) — tỉ lệ pass
| Scenario | Grab | Backup (MoMo/Be/Ahamove) |
|----------|------|---------------------------|
| Hoàn thành v1 | **48-55%** | 70-75% |
| Bỏ qua Compose | 25-35% | 50-60% |
| Không ôn | 15-20% | 20-30% |

### V2 (roadmap đã fix — current version)
| Scenario | Grab | Backup |
|----------|------|--------|
| **Hoàn thành v2 nghiêm túc 10h/ngày × 3 tuần** | **70%** | **85%** |
| + apply song song 3 cty backup | **~80%** (ít nhất 1 offer tier 1-2) | |

**Fixes v2 đã apply (từ verify report):**
1. ✅ Day 00 — Grab blog pre-read (proper nouns, Hermes/Message Center/Project Bonsai)
2. ✅ Day 06 split → 06a (fundamentals) + 06b (advanced strong-skipping, Compose Compiler plugin)
3. ✅ Day 07 — VoIP/Telecom/Number-masking (6h) + KMP compressed (4h)
4. ✅ Day 11b — Observability + Release Engineering (6h)
5. ✅ Day 09 WebSocket rewrite (state machine, jitter, no dangling)
6. ✅ Day 09 message ordering + idempotent eventID
7. ✅ Day 12 Compose Compiler Gradle plugin (không freeCompilerArgs)
8. ✅ Day 05 version catalog modernize (Kotlin 2.1, BOM 2026, SDK 36)
9. ✅ DSA swap: Meeting Rooms II, K Closest Points, LRCR, Trie, Course Schedule II
10. ✅ Day 17 convert DP → Design DS (Hit Counter, TimeMap, Logger)
11. ✅ Behavioral add Humility Story 9 + Privacy Story 10
12. ✅ Day 20: Pramp với human + canvas skeleton
13. ✅ Nightly English block Day 15-21

### Original scenario (kept for reference)

| Scenario | Pass rate |
|----------|-----------|
| **Hoàn thành roadmap 3 tuần ĐÚNG focus (Compose heavy)** | **~70% (v2)** |
| Hoàn thành 3 tuần nhưng bỏ qua Compose, chỉ ôn nền cũ | **35–45%** |
| Hoàn thành 3 tuần + apply song song MoMo/Zalo để có buffer | **80–90%** cho ít nhất 1 offer |
| Chỉ ôn 2 tuần (compressed) | **50–60%** |
| Không ôn, apply thẳng | **15–25%** (vì gap Compose) |

### Vì sao 65-80% (không cao hơn)?

1. **Compose chưa production** → câu hỏi deep Compose (recomposition, @Stable, side effects) khó trả lời sâu
2. **System design Grab-specific** (real-time chat, VoIP) — 3 tuần đủ framework, nhưng edge cases cần experience
3. **DSA ở senior level** — Grab hỏi medium-hard, 8 năm KN ít code LeetCode nên rusty

### Vì sao không dưới 65%?

1. **YoE đủ** — không bị filter ở recruiter screen
2. **War stories** behavioral phong phú (8 năm có đủ project kể)
3. **Kotlin đã có** — chỉ cần học Flow pattern mới, không học syntax

---

## 🔥 3 gap LỚN cần fill (ưu tiên cao nhất)

### Gap 1: Jetpack Compose (⚠️ critical)
- **Tất cả JD senior 2026** (Grab, MoMo, Zalo) yêu cầu Compose
- Cần build **ít nhất 1 app production-quality** với:
  - Navigation Compose
  - State management (StateFlow + collectAsStateWithLifecycle)
  - Recomposition optimization (@Stable, @Immutable, derivedStateOf)
  - Material 3 theming
  - Hilt-Compose integration
- **Timeline trong roadmap:** Day 04-07 (4 ngày)

### Gap 2: Modern async (StateFlow / SharedFlow / Flow operators)
- 2 năm trước có thể còn LiveData + RxJava
- Hiện tại: Flow + StateFlow là standard
- Cần master: `stateIn`, `shareIn`, `flatMapLatest`, `combine`, `distinctUntilChanged`
- **Timeline:** Day 01-02

### Gap 3: Modern tooling (2024-2026)
- Baseline Profile + Macrobenchmark
- Dispatchers.IO.limitedParallelism
- Compose Compiler metrics
- AICore + Gemini Nano (nice-to-have)
- Android Studio Profiler mới (Power Profiler)
- **Timeline:** Day 12 + rải rác

---

## 📅 Tuần nào quan trọng nhất?

> **Tuần 1 (Foundation)** = **Quyết định 50% pass rate**.
> Nếu Compose không solid cuối tuần 1 → pass rate tụt về 40-50%.

| Tuần | Trọng số impact |
|------|-----------------|
| Tuần 1 — Foundation | ⭐⭐⭐⭐⭐ (50%) — fill Compose gap |
| Tuần 2 — Advanced | ⭐⭐⭐ (25%) — polish network/test/perf |
| Tuần 3 — Interview | ⭐⭐⭐⭐ (25%) — thực chiến pattern |

---

## 🚦 Checkpoint tiêu chí "sẵn sàng phỏng vấn"

Cuối tuần 3, bạn PHẢI làm được:

### Coding (45p/bài, 1 bài Medium)
- [ ] Giải 1 LeetCode Medium think-aloud không gợi ý
- [ ] Nêu complexity trước khi code
- [ ] Code sạch, biến đặt tên tốt
- [ ] Test ít nhất 2 edge case

### Android deep dive (câu hỏi random, 10p/câu)
- [ ] Giải thích config change vs process death, SavedStateHandle role
- [ ] StateFlow vs SharedFlow vs LiveData — khi nào dùng cái nào
- [ ] Recomposition khi nào skip được, @Stable có ý nghĩa gì
- [ ] WebSocket reconnect + offline queue design
- [ ] Multi-module benefit: build time, ownership, testability

### System design (60p)
- [ ] Design chat system end-to-end, có real-time + offline
- [ ] Trade-off analysis có số liệu (latency, battery, bandwidth)
- [ ] Scale từ 1K → 100M MAU

### Behavioral (3p/câu, 5-6 câu)
- [ ] 8 STAR stories mapped tới Grab values (Heart/Hunger/Honour/Humility)
- [ ] Dùng "I" không "we", có metrics
- [ ] Có 1 story về failure, 1 story về conflict

---

## 💰 Chi phí ước tính

| Item | Giá |
|------|-----|
| LeetCode Premium 1 tháng | ~$35 |
| Cursor Pro 1 tháng | $20 |
| Claude Code Pro | $20 |
| Pramp (free mocks) | $0 |
| Udemy course Compose (nếu cần) | ~$15 |
| **Tổng** | **~$90** |

---

## ⚠️ Rủi ro & cách giảm

| Rủi ro | Giảm thế nào |
|--------|--------------|
| Compose học chậm, kẹt ở Day 6 | Dùng Codelab chính thức, pair với Claude Code để sinh code & học pattern |
| Burn-out tuần 2 | Ngày 7, 14 bắt buộc nghỉ nửa ngày, đi bộ, không touch code buổi tối |
| System design rối, không có người feedback | Record voice trình bày → upload cho ChatGPT/Claude để chấm điểm |
| DSA rusty, không giải nổi medium | Dùng [NeetCode 150](https://neetcode.io/practice) pattern-based, không giải random |
| Behavioral không có metrics | Lục lại JIRA/Confluence các project cũ, note impact bằng số |

---

## 🎯 Chiến lược apply song song

**Đừng chỉ apply Grab** — rủi ro cao. Khuyến nghị:

| Ưu tiên | Công ty | Vì sao |
|---------|---------|--------|
| 1 | **Grab VN** | Target chính, Senior/Lead |
| 2 | **MoMo** | KMP+Compose, Senior/Lead, mảng Super App |
| 3 | **Zalo (VNG)** | Scale lớn, senior Android |
| 4 | **Be** | Ride-hailing, nhiều overlap với Grab |
| 5 | **Ahamove** | Logistics real-time |
| 6 | **Techcombank / VPBank / MB Bank** | Fintech, senior Android |

→ Apply Grab tuần 2 (recruiter screen ngay), apply các cty khác tuần 3.
→ Dùng các cty khác để **luyện mock pv thật**, feedback cho Grab.

---

## 📚 Tiếp theo

Đọc [01-company-research.md](01-company-research.md) để hiểu từng cty cần gì.
