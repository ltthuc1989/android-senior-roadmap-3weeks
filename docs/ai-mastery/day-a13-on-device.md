# Day A13 — On-device AI (ML Kit GenAI primary)

> **Thời lượng:** 1.5h | **Mục tiêu:** Tích hợp on-device AI cho Android bằng ML Kit GenAI, hiểu AICore/AI Edge | **Link:** Day 7 Session 1

## 🎯 Mục tiêu học được

- **ML Kit GenAI APIs** (Summarize, Rewrite, Proofread, Image Description) là path primary 2026
- **AICore + AI Edge SDK** là alternative experimental cho custom model
- **MediaPipe LLM Inference** cho custom model (Gemma 3 Nano, Phi-3)
- Chọn on-device vs cloud dựa trên 4 tiêu chí: privacy, latency, battery, model quality
- **VN language caveat** — Smart Reply chỉ English, VN cần cloud fallback hoặc Gemma fine-tuned

## 🆕 What's new 2026

| Thay đổi | Trước | Giờ |
|----------|-------|-----|
| Primary on-device API | TensorFlow Lite thủ công | **ML Kit GenAI** (Summarize/Rewrite/Proofread) |
| AICore access | Direct (invented deps) | Qua **AI Edge SDK** |
| LLM runner | TFLite + custom | **MediaPipe LLM Inference** |
| Model | PaLM 2 Nano | **Gemini Nano** (via AICore) / **Gemma 3 Nano 1B-4B** |
| Device requirement | — | Pixel 8+/9+, Galaxy S24+ (AICore devices) |

## 📚 Lý thuyết (30-45p)

### 1. ML Kit GenAI APIs (PRIMARY — production-ready 2026)

Google giới thiệu **ML Kit GenAI** như high-level API cho on-device Gemini Nano. Không cần biết model internals.

**4 APIs sẵn sàng:**

| API | Use case | Dep |
|-----|----------|-----|
| **Summarization** | Tóm tắt chat message, email, article | `com.google.mlkit:genai-summarization` |
| **Rewriting** | Chỉnh style text (formal, casual, friendly) | `com.google.mlkit:genai-rewriting` |
| **Proofreading** | Sửa typo, grammar | `com.google.mlkit:genai-proofreading` |
| **Image Description** | Alt text cho ảnh | `com.google.mlkit:genai-image-description` |

**Thiết bị support:** Pixel 8+/9+, Galaxy S24+ (device có AICore). Trên device khác → `FeatureStatus.UNAVAILABLE`.

### Code sample — Summarize chat message (use case Grab)

```kotlin
import com.google.mlkit.genai.summarization.*

val summarizer: Summarizer = Summarization.getClient(
    SummarizerOptions.builder(context)
        .setInputType(InputType.CONVERSATION)
        .setOutputType(OutputType.THREE_BULLETS)
        .setLanguage(Language.ENGLISH)
        .build()
)

// Check feature availability (device có AICore không)
summarizer.checkFeatureStatus().addOnSuccessListener { status ->
    when (status) {
        FeatureStatus.AVAILABLE -> runSummarize()
        FeatureStatus.DOWNLOADABLE -> summarizer.downloadFeature(...)
        FeatureStatus.UNAVAILABLE -> fallbackToCloud() // ⚠️ critical
    }
}

fun runSummarize() {
    val request = SummarizationRequest.builder(longChatText).build()
    summarizer.runInference(request).addOnSuccessListener { result ->
        println(result.summary) // 3-bullet summary
    }
}
```

### 2. AICore + AI Edge SDK (alternative — experimental)

**AICore** là Android system service chạy Gemini Nano (Android 14+). Access nó qua **AI Edge SDK** (client lib).

**Khi dùng:** cần custom prompt, fine-tune, hoặc tool mà ML Kit GenAI chưa cover.

```kotlin
// AI Edge SDK — lower-level than ML Kit GenAI
// Caveat: experimental, API có thể đổi
val generativeModel = GenerativeModel(
    generationConfig {
        context = applicationContext
        temperature = 0.2f
        topK = 16
        maxOutputTokens = 256
    }
)
val response = generativeModel.generateContent("Translate: Xin chao")
```

→ Clarify: **AICore = system service**, **AI Edge SDK = client library**. Đừng gọi AICore trực tiếp.

### 3. MediaPipe LLM Inference (custom model)

Dành cho: model không có trên AICore (Gemma 3 Nano 1B/4B, Phi-3), hoặc cần run trên device cũ.

**Dep:**
```kotlin
implementation("com.google.mediapipe:tasks-genai:0.10.x")
```

**Workflow:**
1. Download model `.task` file (Gemma 3 Nano 1B ~ 1.5GB)
2. Load vào `LlmInference`
3. Call `generateResponse(prompt)`

```kotlin
val options = LlmInference.LlmInferenceOptions.builder()
    .setModelPath("/data/local/tmp/gemma-3-nano-1b.task")
    .setMaxTokens(512)
    .setTopK(40)
    .setTemperature(0.8f)
    .build()

val llm = LlmInference.createFromOptions(context, options)
val response = llm.generateResponse("Vietnamese translation: Hello")
```

**Cân nhắc:**
- Model size 1-4GB → battery, storage impact
- Latency đầu tiên ~1-2s (load), sau đó nhanh hơn
- Dùng khi privacy critical hoặc offline

### 4. On-device vs Cloud — matrix

| Tiêu chí | On-device (ML Kit GenAI) | Cloud (Firebase AI Logic) |
|----------|--------------------------|---------------------------|
| **Privacy** | ⭐⭐⭐⭐⭐ PII không rời device | ⭐⭐ (data sang Google) |
| **Latency** | ⭐⭐⭐⭐ (~200-500ms warm) | ⭐⭐⭐ (500ms-2s) |
| **Battery** | ⭐⭐ (NPU drain) | ⭐⭐⭐⭐ (chỉ network) |
| **Model quality** | ⭐⭐ (Nano) | ⭐⭐⭐⭐⭐ (Pro/Flash) |
| **Device coverage** | ⭐⭐ (Pixel 8+/S24+) | ⭐⭐⭐⭐⭐ (mọi device) |
| **Offline** | ⭐⭐⭐⭐⭐ | ❌ |
| **Cost** | Free | $ per token |

**Chiến lược hybrid (recommended cho Grab):**
1. Try on-device trước (ML Kit GenAI)
2. Fallback cloud nếu `FeatureStatus.UNAVAILABLE` hoặc chất lượng kém
3. Privacy-sensitive content → on-device only

### 5. ⚠️ VN language caveat

- **ML Kit Smart Reply:** English only — KHÔNG support tiếng Việt
- **ML Kit GenAI Summarization/Rewriting:** English + một số Asian languages — kiểm tra `Language.VIETNAMESE` availability trước
- **Gemini Nano via AICore:** English ưu tiên, VN hạn chế
- **Giải pháp VN:**
  1. Cloud fallback (Gemini Pro/Flash via Firebase AI Logic)
  2. Fine-tune Gemma 3 Nano cho tiếng Việt (MediaPipe)
  3. Hybrid: detect language → English on-device, VN cloud

### 6. Grab use case tie-in

Interactive Communications team có thể dùng:
- **Smart Reply** cho English chat (ML Kit)
- **Summarize** cho long chat history (ML Kit GenAI)
- **Translate** chat → English support agent (cloud)
- **Intent detection** cho number-masking call routing

## 💻 Thực chiến (45-60p)

### Exercise 1 — Chat summarizer on-device (30p)

Build demo:
- Text input với 20 messages
- Check device có AICore không
- Nếu có: ML Kit GenAI Summarization, output 3 bullets
- Nếu không: fallback Firebase AI Logic (từ Day A12)

**Checklist:**
- [ ] Dep `com.google.mlkit:genai-summarization`
- [ ] `checkFeatureStatus()` → branch available/unavailable
- [ ] ConversationInput built đúng
- [ ] Output 3 bullets hiển thị

### Exercise 2 — MediaPipe Gemma Nano (optional, nếu còn time)

- Download Gemma 3 Nano 1B `.task` file
- Push vào device: `adb push gemma.task /data/local/tmp/`
- Load + generate response cho prompt tiếng Việt
- Đo latency warm vs cold

## 🧪 Bài tập đóng cửa (15-20p)

1. ML Kit GenAI vs AI Edge SDK vs MediaPipe LLM Inference — khi nào chọn cái nào?
2. AICore là gì — chạy ở đâu, device nào support?
3. `FeatureStatus.UNAVAILABLE` xử lý thế nào trong production app?
4. Vì sao VN language là vấn đề với on-device? Giải pháp?
5. Hybrid on-device + cloud chiến lược — thiết kế ra sao?

## ✅ Checkpoint

- [ ] Code 1 Summarize demo chạy được trên device thật
- [ ] Giải thích 4 tiêu chí on-device vs cloud với con số
- [ ] Nêu được 3 use case Grab có thể tích hợp AI on-device
- [ ] Biết VN language caveat và fallback strategy

## 🔗 Resources

- [ML Kit GenAI overview](https://developers.google.com/ml-kit/genai) ⭐
- [GenAI Summarization sample](https://github.com/google-ai-edge/mediapipe-samples) 
- [AICore + AI Edge SDK docs](https://developer.android.com/ai/aicore)
- [MediaPipe LLM Inference](https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference/android)
- [Gemma 3 Nano model card](https://ai.google.dev/gemma)
- [Android AI docs hub](https://developer.android.com/ai)
