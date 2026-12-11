# Performance — Interview Questions

*Baseline Profile, Macrobenchmark, startup, memory, ANR, excessive wake locks.*

**Questions:** 7

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q064. Baseline Profile là gì? Macrobenchmark đo trước/sau ra sao?
**EN:** What is a Baseline Profile and how to measure with Macrobenchmark?

**Source:** [Standard Android interview canon](https://developer.android.com/topic/performance/baselineprofiles/measure-baselineprofile) — 2025, ✅ high-confidence
**Quote:** *"Run Macrobenchmark with and without Baseline Profiles and compare results"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-12-performance.md](../../week-2/day-12-performance.md)

#### 🇻🇳 Trả lời

BP: list method pre-compiled AOT lúc install. Macrobenchmark StartupTimingMetric so sánh enabled/disabled. Example: 229ms (BP) vs 324.8ms (no compilation).

**Điểm interviewer hay đào sâu:**
- Startup Profile for DEX layout
- ArtMetric in 1.5.0 for JIT detection
- CompilationMode.Partial

#### 🇬🇧 Answer

Baseline Profile = AOT-compiled method list at install time. Macrobenchmark StartupTimingMetric compares enabled vs disabled; sample 229ms vs 324.8ms.

**What interviewers probe deeper:**
- Startup Profile for DEX layout
- ArtMetric in 1.5.0 for JIT detection
- CompilationMode.Partial

#### 🪤 Trap / common wrong answer

> Generating BP from debug build — invalid method list.

#### 🔗 Follow-up questions

- *Startup Profile for DEX layout?*
- *ArtMetric in 1.5.0 for JIT detection?*
- *CompilationMode.Partial?*

---

### Q065. Jank là gì? Dùng tools nào chẩn đoán frame drop?
**EN:** How do you inspect and solve Jank?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#android) — 2024, ✅ high-confidence
**Quote:** *"How do you inspect and solve the Jank issue?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-12-performance.md](../../week-2/day-12-performance.md)

#### 🇻🇳 Trả lời

Jank = frame > 16.67ms (60Hz). Tools: GPU Profiler, Perfetto, JankStats library, FrameTimingMetric Macrobenchmark. Fix: giảm layout pass, GPU overdraw, main-thread work, bitmap scale.

**Điểm interviewer hay đào sâu:**
- slow frames vs frozen frames
- RenderThread vs UI thread
- setDrawingCacheEnabled deprecated

#### 🇬🇧 Answer

Frame>16.67ms. Perfetto, JankStats, Macrobenchmark FrameTimingMetric. Reduce layout passes, overdraw, main-thread work.

**What interviewers probe deeper:**
- slow frames vs frozen frames
- RenderThread vs UI thread
- setDrawingCacheEnabled deprecated

#### 🪤 Trap / common wrong answer

> Blaming RecyclerView scroll on GPU — usually onBindViewHolder work.

#### 🔗 Follow-up questions

- *slow frames vs frozen frames?*
- *RenderThread vs UI thread?*
- *setDrawingCacheEnabled deprecated?*

---

### Q066. Cold vs Warm vs Hot start — disc explain measure improve?
**EN:** Cold vs Warm vs Hot app start — measure and improve?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android) — 2024, ✅ high-confidence
**Quote:** *"Android App Starts: Hot, Warm & Cold"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-12-performance.md](../../week-2/day-12-performance.md)

#### 🇻🇳 Trả lời

Cold: process mới + Application.onCreate + Activity. Warm: Activity recreated, process alive. Hot: resume. Đo TTID/TTFD, App Startup lib, lazy init, BP, no ContentProvider heavy init.

**Điểm interviewer hay đào sâu:**
- reportFullyDrawn
- StrictMode ThreadPolicy
- WorkManager.initialize custom config

#### 🇬🇧 Answer

Cold: new process. Warm: new Activity. Hot: resume. Measure TTID/TTFD; use App Startup lib; defer ContentProviders; BP.

**What interviewers probe deeper:**
- reportFullyDrawn
- StrictMode ThreadPolicy
- WorkManager.initialize custom config

#### 🪤 Trap / common wrong answer

> Running Firebase init on main in Application.onCreate.

#### 🔗 Follow-up questions

- *reportFullyDrawn?*
- *StrictMode ThreadPolicy?*
- *WorkManager.initialize custom config?*

---

### Q067. Memory leak trong Android — tools nào tìm và cách fix thường gặp?
**EN:** How to find and fix memory leaks?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#android) — 2024, ✅ high-confidence
**Quote:** *"How do you find memory leaks in Android applications?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-12-performance.md](../../week-2/day-12-performance.md)

#### 🇻🇳 Trả lời

LeakCanary tự detect. Hprof dump + Android Studio Memory Profiler. Common: Activity ref trong singleton, inner class non-static, lambda capture 'this', listener không unregister.

**Điểm interviewer hay đào sâu:**
- WeakReference use cases
- Fragment ViewBinding onDestroyView null
- coroutine scope not tied to lifecycle

#### 🇬🇧 Answer

LeakCanary + Memory Profiler hprof. Common: Activity in singleton, non-static inner class, lambda this capture, unregistered listener.

**What interviewers probe deeper:**
- WeakReference use cases
- Fragment ViewBinding onDestroyView null
- coroutine scope not tied to lifecycle

#### 🪤 Trap / common wrong answer

> Holding View in ViewModel.

#### 🔗 Follow-up questions

- *WeakReference use cases?*
- *Fragment ViewBinding onDestroyView null?*
- *coroutine scope not tied to lifecycle?*

---

### Q068. Grab đã tối ưu image caching thế nào với TLRU? Trade-off?
**EN:** How does TLRU image caching work and what are the trade-offs?

**Source:** [Grab Engineering blog](https://engineering.grab.com/reclaiming-tetabytes-optimizing-android-image-caching-with-tlru) — 2024, ⚠️ medium-confidence
**Quote:** *"Reclaiming Terabytes: Optimizing Android image caching with TLRU (Grab Engineering)"*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-12-performance.md](../../week-2/day-12-performance.md)

#### 🇻🇳 Trả lời

TLRU = Time-aware LRU: entry có TTL, bị evict ưu tiên expired trước LRU. Trade-off: miss hit cao hơn pure LRU nhưng cache nhỏ hơn, phù hợp ảnh UI dynamic.

**Điểm interviewer hay đào sâu:**
- memory vs disk cache tiers
- Coil 3.x reader
- AndroidX DiskLruCache status

#### 🇬🇧 Answer

TLRU = Time-aware LRU; entries have TTL, evict expired first then LRU. Smaller cache but more miss; good for dynamic UI imagery.

**What interviewers probe deeper:**
- memory vs disk cache tiers
- Coil 3.x reader
- AndroidX DiskLruCache status

#### 🪤 Trap / common wrong answer

> Picking LRU for ride-sharing driver thumbnails — stale beyond TTL.

#### 🔗 Follow-up questions

- *memory vs disk cache tiers?*
- *Coil 3.x reader?*
- *AndroidX DiskLruCache status?*

---

### Q069. Android vitals: user-perceived ANR và excessive partial wake lock là gì? 2026 enforcement?
**EN:** User-perceived ANR and excessive partial wake lock — 2026 enforcement?

**Source:** [Standard Android interview canon](https://android-developers.googleblog.com/2025/11/leveling-guide-for-your-performance.html) — 2025, ✅ high-confidence
**Quote:** *"The core vitals include user-perceived crash rate, ANR rate, excessive battery usage and the newly introduced metric on excessive partial wake locks. Apps that exceed the excessive partial wake locks threshold may see additional treatment starting on March 1st 2026."*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-12-performance.md](../../week-2/day-12-performance.md)

#### 🇻🇳 Trả lời

User-perceived ANR = ANR trong khi user tương tác. Excessive partial wake lock metric mới, threshold enforced March 2026 — app vượt có thể bị Play Store treatment.

**Điểm interviewer hay đào sâu:**
- Vitals ANR dashboard stacks
- foreground service vs wake lock
- BatteryStats dumpsys

#### 🇬🇧 Answer

User-perceived ANR = ANR during user interaction. Excessive wake lock metric enforced March 2026 — risk Play Store treatment.

**What interviewers probe deeper:**
- Vitals ANR dashboard stacks
- foreground service vs wake lock
- BatteryStats dumpsys

#### 🪤 Trap / common wrong answer

> Using PARTIAL_WAKE_LOCK for long polling instead of WorkManager.

#### 🔗 Follow-up questions

- *Vitals ANR dashboard stacks?*
- *foreground service vs wake lock?*
- *BatteryStats dumpsys?*

---

### Q070. StrictMode trong production — nên bật không? Chẩn đoán gì?
**EN:** StrictMode in production — turn on? What does it catch?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-tools-and-technologies) — 2024, ✅ high-confidence
**Quote:** *"What is the StrictMode?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-12-performance.md](../../week-2/day-12-performance.md)

#### 🇻🇳 Trả lời

ThreadPolicy: disk/net on main. VmPolicy: leaked Closeable, SQLiteCursor. Prod: logOnly penalty với sampling. Dev: penaltyDeath.

**Điểm interviewer hay đào sâu:**
- setPenaltyListener custom reporter
- sampling rate strategy
- disabling for 3rd party SDK bugs

#### 🇬🇧 Answer

ThreadPolicy (disk/network on main); VmPolicy (leaked Closeable/Cursor). Production: logOnly + sampling. Dev: penaltyDeath.

**What interviewers probe deeper:**
- setPenaltyListener custom reporter
- sampling rate strategy
- disabling for 3rd party SDK bugs

#### 🪤 Trap / common wrong answer

> Enabling penaltyDeath in release — user crashes.

#### 🔗 Follow-up questions

- *setPenaltyListener custom reporter?*
- *sampling rate strategy?*
- *disabling for 3rd party SDK bugs?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 7/7 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
