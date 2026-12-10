# Day 20 — Full Mock Interview

> **Thời lượng:** 10h | **Mục tiêu:** 2 mock solo + 1 Pramp với human, record + self-score.
> 🌙 **Nightly English block 21:00-21:30:** review record Pramp session, note 5 lỗi English — xem [Day 15](day-15-dsa-array.md#-nightly-english-block-2100-2130--v2-fix-h12).

## 📋 Structure

| Block | Time | What |
|-------|------|------|
| 1. Behavioral warm-up | 15p | 2 random STAR |
| 2. Coding round | 45p | 1 LeetCode Medium think-aloud |
| 3. Break | 15p | |
| 4. Android deep dive | 45p | 6 random questions |
| 5. Break | 15p | |
| 6. System design | 60p | 1 random case |
| 7. Your questions | 15p | For interviewer |
| **Total** | **~3.5h** | per mock |

Mỗi mock khoảng 3.5h → ⚠️ **V2 FIX M7:** chỉ 2 full mocks + 1 **Pramp với HUMAN** (không phải solo mock 3). Mock solo liên tục fatigue → diminishing returns.

### 🎨 Shared "canvas skeleton" cho system design (V2 FIX M8)

Mọi mobile system design nên vẽ skeleton này trong 5 phút đầu — rồi fill details:

```
┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐
│   Clients   │←→ │  Edge/CDN   │←→ │  Gateway (TLS, Auth)│
│ (Android/iOS)│    │  (static)   │    │  (API, WS, gRPC)    │
└─────────────┘    └─────────────┘    └──────────┬──────────┘
                                                  │
                     ┌────────────────────────────┴────────┐
                     │                                      │
              ┌──────▼──────┐                       ┌──────▼──────┐
              │  Services   │                       │  Push gateway│
              │  (chat, ...)│                       │  (FCM/APNs) │
              └──────┬──────┘                       └─────────────┘
                     │
      ┌──────────────┼──────────────┐
      │              │              │
┌─────▼─────┐  ┌────▼────┐  ┌─────▼─────┐
│ Hot storage│  │  Cache  │  │ Cold stor.│
│ (DynamoDB) │  │ (Redis) │  │  (S3/BQ)  │
└───────────┘  └─────────┘  └───────────┘
                     │
              ┌──────▼──────┐
              │  Analytics  │
              │  (Kafka, DW)│
              └─────────────┘
```

Khi trình bày, đi theo order: **Clients → Edge → Gateway → Services → Storage (hot/cache/cold) → Push → Analytics**. Mỗi box 1-2 câu, không skip.

## 🎯 Mock 1 (sáng, 9h-12h30)

### Behavioral (random)
- "Tell me about biggest impact"
- "Conflict with teammate"

### Coding
Pick 1 random medium:
- Longest Palindromic Substring
- Course Schedule
- Top K Frequent
- Word Break

### Android deep (6 Q, 7p/câu)
1. StateFlow vs SharedFlow vs LiveData
2. Compose recomposition rules
3. Clean Arch benefits
4. WebSocket reconnect strategy
5. Baseline Profile
6. R8 common keep rules

### System design
Random pick:
- Grab Chat (nếu chưa luyện kỹ)
- Design Instagram feed with infinite scroll + offline
- Design Uber (passenger side)

### Self-score rubric (/10 each)
- Clarity: 
- Communication: 
- Technical depth: 
- Edge cases: 
- Trade-offs: 

## 🎯 Mock 2 (chiều, 14h-17h30)

### Behavioral (random)
- "Learn new tech fast"
- "Push-back manager"

### Coding
1 bài khác mock 1

### Android deep (6 Q khác)
7. OkHttp Interceptor vs Authenticator
8. Room migration patterns
9. Modularization benefit
10. BiometricPrompt
11. ANR triage
12. KMP vs Flutter

### System design
Case khác mock 1

## 🎯 Mock 3 — PRAMP với HUMAN (tối, 19h30-21h) ⚠️ V2 FIX M7

**Lý do swap:** 3 mock solo trong 1 ngày → fatigue. 2 solo + 1 **real human** feedback → signal cao hơn.

### Setup
- Đăng ký [Pramp](https://www.pramp.com) hoặc [interviewing.io](https://interviewing.io) (free)
- Pick "Data Structures / Algorithms" hoặc "System Design"
- Match với partner random (full stack / backend / mobile dev khác)

### Recording review (sau session)
- Pramp cho phép record → tải về
- Nghe lại:
  - Có pause rõ ở clarify step không?
  - "Think aloud" đủ không?
  - Interviewer confused chỗ nào → đó là tín hiệu bạn skip step
  - Grammar tiếng Anh — note 3 lỗi sửa cho pv thật

## 📝 Review (21h-22h)

Note:
- 3 câu không trả lời được tốt → thêm vào flashcard cho Day 21
- Behavioral vụng chỗ nào
- Communication tiếng Anh vấp đâu

## ✅ Checkpoint

- [ ] 3 mocks completed
- [ ] 15+ self-scores recorded
- [ ] 10+ flashcards tạo cho Day 21 ôn lại

## 🔗 Resources

- [Pramp](https://www.pramp.com) — free peer mocks
- [interviewing.io](https://interviewing.io)
- [Hello Interview](https://www.hellointerview.com)
