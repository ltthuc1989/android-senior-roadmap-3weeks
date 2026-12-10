# 02 — AI Requirements cho Senior Mobile 2026

## 🎯 Tổng quan

Vị trí Senior Android 2026 cần AI ở **2 lớp khác nhau**, đừng nhầm lẫn:

| Lớp | Loại AI | Yêu cầu | Độ ưu tiên |
|-----|---------|---------|------------|
| **A** | AI làm công cụ sản xuất code | Dùng Copilot/Cursor/Claude Code daily | ⭐⭐⭐⭐⭐ Bắt buộc 2026 |
| **B** | On-device AI trong app product | Gemini Nano, ML Kit, MediaPipe | ⭐⭐⭐ Nice-to-have |

---

## A. AI Coding Tools (BẮT BUỘC 2026)

### JD yêu cầu cụ thể
- **Grab mobile JD 2026:** "AI-first role, use agentic tooling to produce code for review"
- **Philips Android:** "experience with GitHub Copilot, ChatGPT, Cursor, or Windsurf"
- **Samsung mobile:** "min 3 months hands-on Copilot + 3 years native Android"

### Các tool cần biết
| Tool | Mạnh ở | Giá |
|------|--------|-----|
| **GitHub Copilot** | IDE autocomplete, test generation | $10/tháng |
| **Cursor** | Multi-file refactor, codebase chat | $20/tháng |
| **Claude Code** | Terminal agent, long-task, review | $20/tháng (Pro) |
| **Windsurf** | Autonomous agent mode | $15/tháng |
| **Gemini Code Assist** | Google ecosystem, Android Studio | Free tier |

### Use cases chính trong daily work
1. **Boilerplate generation** — ViewModel, Hilt module, Room DAO, data class
2. **Test generation** — unit test từ implementation
3. **Refactor** — migrate LiveData → StateFlow, XML → Compose
4. **Debug** — paste stack trace, hỏi root cause
5. **Code review** — self-review trước khi push
6. **Documentation** — KDoc, README, ADR
7. **Learning** — "explain this coroutine code to me"

### Kỹ năng critical: REVIEW AI output

> **Senior = người biết AI sai ở đâu**. Junior tin AI mù quáng.

Checklist review output:
- [ ] Code compile được không?
- [ ] Logic đúng với requirement?
- [ ] Edge case: null, empty, concurrent
- [ ] Performance: N+1 query, memory leak
- [ ] Security: hardcoded secret, SQL injection, XSS
- [ ] Test có cover thật không hay chỉ happy path?
- [ ] Imports đúng version (AI hay lấy outdated API)?

### Prompt patterns hay dùng
```
# Pattern 1: Generate with constraints
"Generate a Kotlin ViewModel for user profile screen.
Use StateFlow, Hilt, suspend repository.
Expose UI state as sealed class with Loading/Success/Error.
Handle cancellation properly."

# Pattern 2: Refactor
"Refactor this XML+LiveData to Compose+StateFlow.
Preserve behavior. Add key() for list items.
Flag any potential recomposition issue."

# Pattern 3: Debug
"This test fails: [stack trace].
The ViewModel: [code].
What's wrong and why? Suggest 2 fixes."

# Pattern 4: Design
"Design a WebSocket message queue for chat app.
Must handle: offline, reconnect, duplicate, order.
Give me interfaces first, then implementation sketch."
```

---

## B. On-device AI (Nice-to-have, cạnh tranh ở mảng specific)

### Khi nào cần on-device AI?
- Grab chat → **Smart reply, translate** (có khả năng JD mảng Chat ask)
- Fintech → **OCR hóa đơn, KYC document**
- Social → **Face detection, sticker AI**
- General → **Offline-first, privacy-sensitive**

### Tech stack on-device

| Tech | Dùng cho | Độ khó |
|------|----------|--------|
| **ML Kit** | OCR, translate, smart reply, face | Low — Google SDK ready |
| **MediaPipe** | On-device vision (pose, hand, face mesh) | Medium |
| **TensorFlow Lite** | Custom model inference | High |
| **Gemini Nano + AICore** | On-device LLM (Android 14+, Pixel 8+) | High |
| **PyTorch Mobile / ExecuTorch** | Model deployment | High |

### Khái niệm phải biết (dù không code)
- **Model quantization:** INT8, INT4 — giảm size, tăng speed, giảm accuracy ít
- **Latency vs size trade-off:** model lớn accurate nhưng slow
- **Hardware acceleration:** NNAPI, GPU delegate, DSP (Hexagon)
- **Battery impact:** inference kéo CPU/GPU → tốn pin
- **Fallback strategy:** on-device → cloud khi fail hoặc thiếu RAM
- **Privacy win:** on-device không gửi data → PII safe, offline OK

### Grab-specific context (chat smart reply)

**Nếu Grab hỏi "design smart reply cho chat":**

Architecture outline:
```
User nhận message
  ↓
On-device NLU model (ML Kit Smart Reply)
  ↓
Top 3 suggestions
  ↓
UI chip hiển thị
  ↓
User tap → auto-send
```

Trade-offs cần nêu:
- **Latency budget:** <100ms inference
- **Battery:** chỉ chạy khi app foreground
- **Memory:** model <10MB để không impact low-end device
- **Privacy:** on-device, không log message content
- **Fallback:** nếu model fail → hide chip, không block UX
- **Personalization:** fine-tune theo conversation history (nếu có)

---

## 🎤 Interview Questions mẫu về AI

### AI coding tools
1. "Bạn dùng Copilot/Cursor thế nào trong workflow hằng ngày?"
   - **Hint:** Kể 1 ví dụ cụ thể: generate ViewModel, refactor, test
2. "Khi AI generate code sai, bạn phát hiện cách nào?"
   - **Hint:** Compile, test, review checklist, pair với senior review
3. "Prompt engineering cho coding — ví dụ 1 prompt tốt?"
   - **Hint:** Constraints rõ (framework, pattern), input/output spec, edge cases
4. "AI có thay junior dev không? Vai trò senior thay đổi gì?"
   - **Hint:** Junior task bị impact nhiều, senior càng cần judgment + architecture
5. "Bạn verify AI code trước ship ra prod thế nào?"
   - **Hint:** Unit test, integration test, manual QA, staged rollout

### On-device AI
6. "Khi nào dùng on-device AI vs cloud API?"
   - **Hint:** Latency, privacy, offline, cost, model size
7. "Design smart reply cho Grab Chat — luồng end-to-end?"
   - **Hint:** Message in → ML Kit → suggestions → UI chip → tap-to-send
8. "Model quantization là gì? Trade-off?"
   - **Hint:** Precision ↓ → size ↓ latency ↓ accuracy ↓ (chấp nhận được trong mobile context)
9. "Battery & latency impact của Gemini Nano on Pixel 8?"
   - **Hint:** Inference ~500ms–2s cho prompt ngắn, drain pin đáng kể → cân nhắc async
10. "ML Kit vs TensorFlow Lite — khác gì?"
    - **Hint:** ML Kit: ready APIs; TFLite: custom model deployment

---

## 🏋️ Hands-on exercises (dành 1 ngày Day 14)

### Exercise 1: Setup + hands-on Claude Code
- Cài Cursor + Claude Code
- Dùng Claude Code refactor 1 Activity (XML + MVVM) → Compose + Clean Arch
- Note 3 lần AI sai & cách bạn fix

### Exercise 2: ML Kit Smart Reply demo
- Tạo 1 chat UI đơn giản (đã có từ Day 4-6)
- Tích hợp [ML Kit Smart Reply](https://developers.google.com/ml-kit/language/smart-reply)
- Hiển thị 3 chips suggestions
- Measure: thời gian inference, memory

### Exercise 3: Gemini API integration
- Call Gemini API (cloud, không on-device)
- Build 1 "summarize conversation" feature
- Handle: streaming response, cancellation, error, rate limit

---

## 🔗 Resources

| Mục đích | Link |
|----------|------|
| Google AI for Android | https://developer.android.com/ai |
| AICore docs | https://developer.android.com/ai/aicore |
| ML Kit | https://developers.google.com/ml-kit |
| MediaPipe | https://developers.google.com/mediapipe |
| Gemini Nano codelab | https://developer.android.com/ai/gemini-nano |
| Cursor docs | https://docs.cursor.com |
| Claude Code docs | https://docs.claude.com/en/docs/claude-code |

---

## 📌 Key takeaways

1. **AI coding tool dùng daily là BẮT BUỘC** — 2 tuần cuối phải dùng Cursor/Claude Code hằng ngày
2. **On-device AI là nice-to-have** — biết concept đủ, không cần code từ zero
3. **Senior = người review AI output tốt**, không phải người gõ code nhanh
4. **Grab chat có khả năng ask smart reply design** — đọc kỹ ML Kit + architecture
