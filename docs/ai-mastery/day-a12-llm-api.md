# Day A12 — LLM API Integration vào Android app (Firebase AI Logic)

> **Thời lượng:** 1.5h | **Mục tiêu:** Integrate cloud LLM vào Android app an toàn, production-ready | **Link:** Day 6 Session 2

## 🎯 Mục tiêu học được

- Dùng **Firebase AI Logic** làm primary path (không gọi trực tiếp Gemini API từ client)
- Setup **App Check** mandatory (auto-enforced July 2026)
- Function calling với **Kotlin DSL hiện tại** (không protobuf style)
- **Live API** (WebSocket) streaming cho chat/VoIP use cases
- **Prompt caching** với `cache_control` — 90% write cost discount
- Cost control patterns: caching, batching, model routing
- Fallback OpenAI/Claude via OkHttp với **API key proxy**

## 🆕 What's new 2026 (quan trọng vì outdated 2y)

| Thay đổi | Trước | Giờ (2026) |
|----------|-------|------------|
| Primary Android LLM path | `com.google.ai.client.generativeai` (direct Gemini) | **`com.google.firebase:firebase-ai`** (Firebase AI Logic) |
| Function calling style | Protobuf `.newBuilder()` | Kotlin DSL |
| Security | API key trong app (xấu) | **App Check mandatory** (auto-enforced 7/2026) |
| Streaming chat | Server-Sent Events | **Live API WebSocket** |
| Cost control | None | `cache_control` (90% write discount) |

## 📚 Lý thuyết (30-45p)

### Firebase AI Logic — vì sao là primary path

Google đã **deprecate direct Gemini client SDK** cho production Android. Lý do:
- API key trong app leak → ai cũng có thể dùng key của bạn
- Không có rate limit per-user
- Không auditable

**Firebase AI Logic fixes:**
- Gọi Gemini/Imagen qua Firebase proxy
- **App Check** (Play Integrity API) verify request từ app thật
- Per-user quota
- Audit log

**Docs:** https://firebase.google.com/docs/ai-logic

### Dependencies (build.gradle.kts)

```kotlin
plugins {
    id("com.google.gms.google-services")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.7.0")) // 2026 BOM
    implementation("com.google.firebase:firebase-ai")      // AI Logic
    implementation("com.google.firebase:firebase-appcheck-playintegrity") // App Check
}
```

### Setup App Check (bắt buộc)

```kotlin
// Application.onCreate()
Firebase.appCheck.installAppCheckProviderFactory(
    PlayIntegrityAppCheckProviderFactory.getInstance()
)
```

→ Không có App Check = request bị reject từ 7/2026.

### Basic text generation

```kotlin
val model = Firebase.ai(backend = GenerativeBackend.googleAI())
    .generativeModel("gemini-2.5-flash")

val response = model.generateContent("Summarize this chat: $chatText")
println(response.text)
```

### Streaming (cho Compose UI)

```kotlin
val flow: Flow<GenerateContentResponse> = model.generateContentStream(prompt)
flow.collect { chunk ->
    _uiState.update { it.copy(text = it.text + chunk.text.orEmpty()) }
}
```

### Function calling (Kotlin DSL hiện tại)

```kotlin
val getDriverLocation = Tool.functionDeclarations(
    listOf(
        FunctionDeclaration(
            name = "get_driver_location",
            description = "Get current driver location",
            parameters = mapOf(
                "driverId" to Schema.string("ID of driver"),
            ),
        ),
    ),
)

val model = Firebase.ai().generativeModel(
    modelName = "gemini-2.5-pro",
    tools = listOf(getDriverLocation),
)

val response = model.generateContent("Where is driver D123?")
response.functionCalls.firstOrNull()?.let { call ->
    val driverId = call.args["driverId"] as String
    val location = yourRepo.getLocation(driverId)
    val result = model.generateContent(
        content { functionResponse(call.name, mapOf("location" to location)) }
    )
}
```

### Live API (WebSocket real-time — critical cho Grab chat/VoIP)

```kotlin
val liveModel = Firebase.ai().liveModel("gemini-2.0-flash-live")
val session = liveModel.connect()

// Bi-directional audio/text
session.sendAudio(audioChunk)
session.receiveFlow().collect { event ->
    when (event) {
        is LiveEvent.AudioResponse -> player.play(event.audio)
        is LiveEvent.TextResponse -> ui.append(event.text)
    }
}
```

→ Dùng cho: VoIP voice assistant, real-time translation trong chat.

### Prompt caching (cost 90% discount trên cache hit)

```kotlin
val cachedContent = Firebase.ai().cachedContentBuilder()
    .setModel("gemini-2.5-pro")
    .setContents(listOf(longSystemPromptOrDocument)) // ≥32K tokens
    .setTtl(Duration.ofMinutes(5)) // or Duration.ofHours(1) for extended
    .build()

val model = Firebase.ai().generativeModelWithCache(cachedContent)
// Subsequent calls reuse cache → 90% cost reduction on cached tokens
```

**Placement rules:**
- Cache content phải **đứng đầu context** (prefix)
- Cache hit khi prefix match exactly
- TTL 5 phút (default) hoặc 1 giờ (extended, giá cao hơn)

### Cost control patterns

| Pattern | Khi dùng |
|---------|----------|
| **Caching** | System prompt dài, document reuse across sessions |
| **Batching** | Classify nhiều message cùng lúc (Batch API 50% discount) |
| **Model routing** | Flash cho task đơn giản, Pro cho reasoning, Nano cho on-device |
| **Context pruning** | Giữ 10 turn gần nhất, không all history |
| **Streaming** | UX tốt hơn, same cost |

### Fallback OpenAI/Claude (API key proxy)

Không gọi OpenAI/Claude API trực tiếp từ Android (lộ key). Dùng proxy:

```
Android → Your backend proxy (Cloud Run / Cloud Function) → OpenAI/Claude
          ↑ App Check verify
          ↑ Rate limit per-user
          ↑ Key stays server-side
```

## 💻 Thực chiến (45-60p)

### Exercise 1 — Chat message summarizer (30p)

Build 1 Compose screen:
- Input: paste 1 đoạn chat (10-20 messages)
- Click "Summarize"
- Dùng Firebase AI Logic + Gemini 2.5 Flash
- Stream response vào `TextField` disabled

**Checklist:**
- [ ] Firebase project setup (free tier OK)
- [ ] App Check Play Integrity enabled
- [ ] ViewModel dùng `generateContentStream` → `StateFlow<String>`
- [ ] UI collect flow + hiển thị incremental

### Exercise 2 — Function calling demo (30p)

- Setup 2 tools: `get_user_profile(userId)`, `send_message(userId, text)`
- Prompt: "Send 'Where are you?' to user U42"
- Verify AI call đúng `send_message` với args đúng

## 🧪 Bài tập đóng cửa (15-20p)

1. Vì sao App Check là mandatory từ 7/2026? Hậu quả không có?
2. Live API khác regular `generateContentStream` chỗ nào?
3. Prompt caching có TTL 5m vs 1h — khi nào dùng cái nào?
4. Batch API giảm cost bao nhiêu? Đổi lại gì?
5. Vì sao không gọi OpenAI/Claude trực tiếp từ Android?

## ✅ Checkpoint

- [ ] Giải thích được Firebase AI Logic vs direct Gemini SDK, khi nào chọn cái nào
- [ ] Setup được App Check trong 10 phút
- [ ] Code streaming response vào Compose UI
- [ ] Nêu 5 pattern cost control với giá cụ thể

## 🔗 Resources

- [Firebase AI Logic docs](https://firebase.google.com/docs/ai-logic) ⭐
- [App Check setup](https://firebase.google.com/docs/app-check)
- [Gemini models list + pricing](https://ai.google.dev/gemini-api/docs/models)
- [Prompt caching mechanics](https://ai.google.dev/gemini-api/docs/caching)
- [Live API spec](https://ai.google.dev/gemini-api/docs/live)
- [Function calling guide](https://ai.google.dev/gemini-api/docs/function-calling)
