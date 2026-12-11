# Day A11 — Debug + root-cause phân tích với AI

> **Thời lượng:** 1.5h | **Mục tiêu:** Dùng AI để triage crash/ANR/memory leak nhanh hơn 3-5x | **Link:** Day 6 Session 1

## 🎯 Mục tiêu học được

- **ProfilingManager API (Android 15+)** — official AI-ANR workflow của Google
- **Perfetto AI workflow** cho trace analysis
- Prompt pattern: paste stack trace → AI → root cause + fix proposal
- ANR triage với traces.txt + AI
- Memory leak hunt với LeakCanary + AI
- Crashlytics crash cluster → AI prioritization

## 🆕 What's new 2026

| Thay đổi | Trước | Giờ (2026) |
|----------|-------|------------|
| ANR profiling | Logcat + guess | **ProfilingManager API** (Android 15+) → auto-collect trace |
| Trace analysis | Open Perfetto, scroll | **Perfetto AI workflow** — paste summary vào Claude, hỏi root cause |
| Crash bucketing | Crashlytics raw | **Crashlytics AI insights** (preview) hoặc paste vào Claude |

## 📚 Lý thuyết (30-45p)

### 1. ProfilingManager API (Android 15+) — official AI-ANR pattern

Google giới thiệu ProfilingManager để request system trace **programmatically**, dùng cho:
- Debug ANR trong production
- Jank detection
- Startup profiling

**Workflow Google khuyến nghị:**
```
App detects slow path
   → ProfilingManager.requestProfiling(...)
   → System thu thập trace
   → Upload trace lên Firebase/backend
   → Developer paste trace summary vào Claude
   → AI phân tích → root cause
```

### Code sample

```kotlin
val profilingManager = context.getSystemService(ProfilingManager::class.java)

val params = ProfilingRequest.Builder(ProfilingRequest.PROFILING_TYPE_SYSTEM_TRACE)
    .setDurationMs(5000)   // 5 second trace
    .setBufferSizeKb(1024)
    .build()

profilingManager.requestProfiling(
    params,
    executor,
    { result ->
        if (result.errorCode == ProfilingResult.ERROR_NONE) {
            val traceFile = result.resultFilePath
            uploadToBackend(traceFile) // send to Firebase for AI analysis
        }
    }
)
```

**Check:** `Build.VERSION.SDK_INT >= 35` (Android 15+).

### 2. Perfetto AI workflow

Perfetto là trace viewer của Android. Luồng với AI:

1. Open trace: `https://ui.perfetto.dev`
2. Chọn slice chậm (frame >16ms, ANR path)
3. Copy "Query Summary" hoặc JSON
4. Paste vào Claude với prompt:

```
<trace-summary>
...paste ở đây...
</trace-summary>

Analyze this Perfetto trace. Focus on:
- Main thread blocks >100ms
- Synchronous I/O on main
- Long GC pauses
- Lock contention

Give me 3 root cause hypotheses ranked by likelihood, with evidence from trace.
```

### 3. Crash analysis prompt pattern

**Bad prompt:**
> "Fix this crash: [stack trace]"

**Good prompt:**
```
Android crash in production. Stack trace:

<stack-trace>
...paste full stack...
</stack-trace>

Context:
- App version: 2.4.0
- Device: Pixel 7, Android 14
- Frequency: 100 crashes/day, 0.3% users
- Started after: migrating RecyclerView → LazyColumn

Please:
1. Identify root cause (1 paragraph)
2. Suggest 3 fixes ranked by effort/risk
3. Point to likely file/line if guessable
4. Suggest 1 test to prevent regression
```

### 4. ANR triage với traces.txt

ANR dump nằm ở `/data/anr/traces.txt`. Lấy qua:
```bash
adb pull /data/anr/traces.txt
```

Copy block của app process, paste vào Claude với prompt:
```
ANR trace for my Android app:
<trace>
...paste process block (~200 lines)...
</trace>

What's blocking the main thread? Give me:
1. Which thread holds the resource
2. Why main is waiting
3. Fix approach (move off main / optimize / async)
```

### 5. Memory leak hunt với LeakCanary

LeakCanary output ví dụ:
```
┬───
│ GC Root: System class
│
├─ android.content.res.Resources class
│    Leaking: NO
│    ↓ static Resources.mContext
│                    ~~~~~~~~
├─ com.example.MainActivity instance
│    Leaking: YES (Activity.mDestroyed is true)
│    ↓ MainActivity.listener
│                   ~~~~~~~~
```

**Prompt:**
```
LeakCanary report:
<report>
...paste full chain...
</report>

My class: MainActivity holds a listener reference. Analyze:
- Why is this a leak (lifecycle mismatch)?
- Fix with WeakReference, or scoped coroutine?
- Compose equivalent (DisposableEffect)?
```

### 6. Crashlytics cluster → AI prioritization

Khi có nhiều crashes, paste top 10 clusters vào Claude:
```
10 top crash clusters from Crashlytics last 7 days:
1. IllegalStateException in MapView (2.1k users)
2. NullPointerException in ChatAdapter (800 users)
...

Prioritize these by:
- User impact (volume + severity)
- Fix difficulty
- Risk of regression
Give me a triage plan for this week.
```

### 7. Ghost bugs / flaky tests

AI không chẩn đoán được ghost bugs từ stack trace một mình. Cần:
- Reproducible test case
- Multiple occurrences
- Timing info

**Pattern:** dùng AI để **generate test cases** khi bạn nghi ngờ nguyên nhân, không phải để **đoán nguyên nhân**.

## 💻 Thực chiến (45-60p)

### Exercise 1 — Debug 1 real crash (25p)

Lấy 1 crash thật từ app cũ của bạn (hoặc dùng [Android crash samples repo](https://github.com/android/user-interface-samples)). Paste stack trace vào Claude với prompt pattern ở section 3. Verify AI tìm đúng root cause.

### Exercise 2 — ANR triage mock (15p)

Download 1 traces.txt sample. Paste vào Claude, ask root cause. Compare với official analysis.

### Exercise 3 — ProfilingManager demo (20p)

- Tạo 1 button "Collect trace" trong demo app
- Request 5-second system trace qua ProfilingManager
- Pull trace file ra desktop
- Open trong Perfetto UI, note path chậm
- Paste summary vào Claude, hỏi fix

## 🧪 Bài tập đóng cửa (15-20p)

1. ProfilingManager API available từ Android version nào? Permission gì?
2. Khi paste stack trace cho AI, 4 context pieces nào bắt buộc kèm theo?
3. LeakCanary chain đọc thế nào (bottom-up vs top-down)?
4. Vì sao AI dở với ghost bug? Giải pháp?
5. Perfetto trace summary nào đáng paste vào Claude (giới hạn token)?

## ✅ Checkpoint

- [ ] Fix được 1 crash thật dùng AI trong <15 phút
- [ ] Code ProfilingManager request chạy được
- [ ] Giải thích được workflow Perfetto → AI → root cause
- [ ] Có 3 prompt template reusable cho crash/ANR/leak

## 🔗 Resources

- [ProfilingManager docs](https://developer.android.com/reference/android/os/ProfilingManager) ⭐
- [Perfetto UI](https://ui.perfetto.dev)
- [LeakCanary docs](https://square.github.io/leakcanary/)
- [ANR analysis guide](https://developer.android.com/topic/performance/vitals/anr)
- [Crashlytics advanced](https://firebase.google.com/docs/crashlytics)
