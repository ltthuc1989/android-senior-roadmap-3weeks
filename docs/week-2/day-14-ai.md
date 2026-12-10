# Day 14 — AI Tools + On-device AI

> **Thời lượng:** 10h | **Mục tiêu:** Dùng Cursor/Claude Code daily + hiểu ML Kit/Gemini Nano concept.

## 🎯 Mục tiêu

- Workflow với Cursor / Claude Code / Copilot daily
- Prompt engineering cho coding
- ML Kit Smart Reply integration
- Gemini API cloud call
- Hiểu concept AICore + Gemini Nano
- Interview stories về AI usage

## 📚 Lý thuyết (07:00–10:00)

### 1. AI coding tool landscape (30p)
Đọc [02-ai-requirements.md](../02-ai-requirements.md) để refresh.

Hôm nay focus **hands-on**, không đọc nhiều.

### 2. Prompt patterns (30p)

**Generate:**
```
Generate a Kotlin ViewModel for message input.
Requirements:
- @HiltViewModel, SavedStateHandle for draft
- StateFlow<InputUiState> exposed
- debounce typing 300ms
- validate: non-empty, max 500 chars
- expose canSend: StateFlow<Boolean>
Include unit test for happy + edge cases.
```

**Refactor:**
```
Migrate this LiveData + XML to StateFlow + Compose.
Preserve logic. Add @Immutable. Use collectAsStateWithLifecycle.
Flag unstable params in comments.
```

**Debug:**
```
Test fails: [stack trace]
Code: [snippet]
What's wrong + 2 possible fixes + which is better?
```

**Design:**
```
Design offline message queue for chat app.
Constraints:
- Must survive app kill
- Retry with backoff 1s/2s/4s/8s max
- Preserve order per conversation
- At-least-once delivery
Draft: interfaces first, then implementation sketch.
```

### 3. ML Kit Smart Reply (30p)

```kotlin
val smartReply = SmartReply.getClient()

val conversation = listOf(
    TextMessage.createForRemoteUser("Where are you?", System.currentTimeMillis() - 60_000, "user2"),
    TextMessage.createForLocalUser("Just arrived", System.currentTimeMillis() - 30_000)
)

smartReply.suggestReplies(conversation)
    .addOnSuccessListener { result ->
        when (result.status) {
            SmartReplySuggestionResult.STATUS_SUCCESS -> {
                result.suggestions.forEach { s ->
                    println("Suggestion: ${s.text}")
                }
            }
            SmartReplySuggestionResult.STATUS_NOT_SUPPORTED_LANGUAGE -> {
                // Only English supported
            }
            SmartReplySuggestionResult.STATUS_NO_REPLY -> {
                // Model couldn't suggest
            }
        }
    }
```

### 4. Gemini API (cloud) (30p)
```kotlin
val generativeModel = GenerativeModel(
    modelName = "gemini-1.5-flash",
    apiKey = BuildConfig.GEMINI_API_KEY
)

// Streaming
suspend fun summarize(conversation: String): Flow<String> = flow {
    generativeModel.generateContentStream("Summarize: $conversation")
        .collect { response ->
            emit(response.text ?: "")
        }
}
```

### 5. Gemini Nano concept (30p)
- On-device LLM từ Android 14 + Pixel 8+
- Via AICore system app
- Use cases: smart reply, summarize, rewrite, offline Q&A
- Latency: ~500ms–2s cho prompt ngắn
- Model size: ~1.8GB (Gemini Nano)
- Battery impact: đáng kể, cân nhắc async

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): Setup Cursor + Claude Code
- Install Cursor, cấu hình Kotlin plugin
- Install Claude Code CLI
- Pair program: generate 1 ViewModel + test từ 1 prompt

### Task 2 (2h): AI-assisted refactor
Dùng Cursor/Claude Code để:
- Refactor 1 Activity + XML + LiveData → Compose + StateFlow
- Note: 3 lần AI generate sai, cách bạn phát hiện + fix

**Report:**
```
Lần 1 sai: AI dùng collectAsState() thay collectAsStateWithLifecycle()
  → Phát hiện vì: biết best practice 2024, không rely AI
  → Fix: replace

Lần 2 sai: AI generate test với runBlockingTest (deprecated)
  → Phát hiện vì: biết 2024 chuẩn mới
  → Fix: dùng runTest + TestDispatcher

Lần 3 sai: AI miss edge case null state
  → Phát hiện vì: review checklist (edge case)
  → Fix: add null handling + test
```

### Task 3 (2h): ML Kit Smart Reply demo
- Thêm ML Kit vào project chat (Day 06)
- Hiển thị 3 chip suggestions dưới MessageInput
- Tap chip → append to input

### Task 4 (1h): Measure smart reply latency
- Log thời gian từ message received → suggestion ready
- Target: <200ms

### Task 5 (1h): Gemini cloud API
- Setup API key (dev account)
- Call "summarize conversation"
- Handle: streaming, cancellation, rate limit

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. Khi AI generate code outdated API (e.g., `collectAsState`) → verify cách nào?
2. Prompt tốt vs bad: 2 ví dụ cụ thể bạn đã test today.
3. On-device vs cloud AI — trade-offs: latency, privacy, cost, accuracy
4. ML Kit Smart Reply chỉ support English — fallback cho VN users?
5. Gemini Nano battery — dùng khi nào acceptable?
6. Design: Grab chat smart reply — luồng e2e
7. Senior role & AI: điểm khác biệt với junior dùng AI?
8. AI hallucinate API không tồn tại — cách nhận ra ngay?

## ✅ Checkpoint

- [ ] Cursor/Claude Code workflow quen tay
- [ ] ML Kit Smart Reply demo chạy
- [ ] Gemini cloud API call thành công
- [ ] Có 3 story AI-related cho behavioral

## 🔗 Resources

- [ML Kit Smart Reply](https://developers.google.com/ml-kit/language/smart-reply)
- [Gemini API Android](https://ai.google.dev/tutorials/android_quickstart)
- [AICore + Gemini Nano](https://developer.android.com/ai/gemini-nano)
- [Cursor docs](https://docs.cursor.com)
- [Claude Code docs](https://docs.claude.com/en/docs/claude-code)
