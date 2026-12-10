# Interview Questions Bank — 100+ cho Senior Android

> Group theo chủ đề. Mỗi câu có answer hint 1-2 dòng. Deep dive vào day files tương ứng.

---

## 🧵 Kotlin

1. **`launch` vs `async` — khác gì?** → launch fire-forget, async returns Deferred, await() cho result
2. **`suspend` function cơ chế gì?** → Continuation-passing style, compile thành state machine
3. **Vì sao cancellation phải rethrow CancellationException?** → Structured concurrency, parent cần biết
4. **`coroutineScope` vs `supervisorScope`?** → scope: 1 child fail → all cancel. supervisor: isolated
5. **`Dispatchers.IO` default pool size?** → 64, dùng `limitedParallelism` giới hạn
6. **`inline` vs `crossinline` vs `noinline`?** → inline: copy body; crossinline: không allow non-local return; noinline: lambda không inline
7. **`sealed interface` vs `sealed class`?** → Interface cho phép multi-inheritance, class không
8. **`by lazy` vs `lateinit`?** → lazy: val, thread-safe default; lateinit: var, no safe check, manual init
9. **Extension function compile thành gì?** → Static method với receiver as first param
10. **`data class` auto-generate gì?** → equals, hashCode, toString, copy, componentN

## 🌊 Flow / StateFlow

11. **Cold vs Hot Flow?** → Cold: lazy, Hot: always running
12. **StateFlow vs SharedFlow vs LiveData?** → StateFlow 1 value conflated; SharedFlow replay config; LiveData main-thread lifecycle
13. **`stateIn(SharingStarted.WhileSubscribed(5_000))` — vì sao 5000?** → Survive config change (5s buffer)
14. **`flatMapLatest` vs `flatMapConcat` vs `flatMapMerge`?** → Latest cancel prev, Concat sequential, Merge parallel
15. **`collectAsState` vs `collectAsStateWithLifecycle`?** → Latter respects lifecycle, pause when STOPPED
16. **`callbackFlow` vs `channelFlow`?** → callbackFlow: wrap listener; channelFlow: generic concurrent emit
17. **Backpressure in Flow?** → `buffer`, `conflate`, `sample`, `debounce`
18. **`combine` vs `zip`?** → Combine: fire when any changes; Zip: wait all + pair

## 📱 Android Core

19. **Activity lifecycle sequence?** → onCreate → onStart → onResume → onPause → onStop → onDestroy
20. **ViewModel sống qua config change vì sao?** → NonConfigurationInstance mechanism
21. **Process death khác config change?** → Process death: entire process kill, ViewModel lost; Bundle giữ qua `onSaveInstanceState`
22. **`SavedStateHandle` giải quyết vấn đề gì?** → Giữ data qua process death ở ViewModel
23. **Service background Android 8+ restriction?** → Cannot start when app bg → ForegroundService hoặc WorkManager
24. **WorkManager vs AlarmManager?** → WorkManager: guaranteed, constraint-aware; Alarm: precise timing
25. **Fragment vs Compose screen?** → Compose: lightweight state-driven; Fragment: container, back stack, lifecycle
26. **`applicationContext` vs `this` (Activity)?** → App context: app lifetime; Activity: UI lifetime, leak nếu static
27. **ANR trigger khi nào?** → Main thread blocked 5s, BR 10s
28. **Memory leak common patterns?** → Static ref to Activity, inner class, Handler message, unreleased listener

## 🏗️ Architecture

29. **MVVM vs MVI?** → MVVM: observe state; MVI: single intent → state (unidirectional)
30. **Clean Arch dependency rule?** → Outer depends on inner, inner no knowledge of outer
31. **UseCase — khi nào overkill?** → Simple CRUD, 1-1 Repository call
32. **Repository pattern benefit?** → Single source of truth, abstract data source (local/remote)
33. **Hilt vs Dagger vs Koin?** → Hilt: Android-opinionated Dagger; Koin: service locator, runtime; Dagger: compile-time, verbose
34. **`@HiltViewModel` cơ chế?** → Factory generated, inject SavedStateHandle + deps
35. **Sealed interface UiState benefit?** → Exhaustive when, type-safe branches
36. **Multi-module benefit?** → Build time, ownership, testability, encapsulation (`internal`)

## 🎨 Compose

37. **`remember` vs `rememberSaveable`?** → remember survives recomposition; saveable also config change
38. **`@Stable` vs `@Immutable`?** → Immutable: fields never change; Stable: fields can change but reports via equals
39. **Recomposition skippable when?** → All params stable + equal to previous
40. **`LaunchedEffect(Unit)` vs `LaunchedEffect(key)`?** → Unit: run once per composition; key: re-run when changes
41. **`DisposableEffect` vs `LaunchedEffect`?** → Disposable: non-suspend setup+cleanup; Launched: suspend scope
42. **`rememberUpdatedState` solve what?** → Stale closure in long-lived LaunchedEffect
43. **`derivedStateOf` use case?** → Expensive compute only when deps meaningfully change
44. **`SideEffect` vs `LaunchedEffect`?** → SideEffect: every recomposition (sync); Launched: scope-based
45. **`snapshotFlow` dùng khi nào?** → Convert Compose State → Flow
46. **`Modifier.padding(16).background()` vs `Modifier.background().padding(16)`?** → Order affects paint boundary
47. **LazyColumn `key` tham số?** → Stable identity, avoid rebuild + help animation
48. **Navigation-Compose type-safe routes?** → Kotlin 2.0 `@Serializable` + `toRoute()`

## 🌐 Networking

49. **Retrofit `Interceptor` vs `Authenticator`?** → Interceptor: modify every request; Authenticator: respond to 401
50. **Auth refresh race condition — fix?** → Mutex + check if latest token changed
51. **Cert pinning: trade-off?** → Secure but need app update on cert rotation
52. **Moshi vs kotlinx-serialization?** → Moshi: more mature, Java interop; kotlinx: KMP, Kotlin-first
53. **OkHttp cache: `max-age` vs `max-stale`?** → max-age: fresh duration; max-stale: use stale within window
54. **Gzip support OkHttp?** → Enabled by default, `Accept-Encoding: gzip`
55. **WebSocket vs SSE vs long-polling cho chat?** → WS: bidi, best; SSE: unidi; polling: battery-heavy
56. **gRPC-Kotlin suspend stub generation?** → `.proto` → coroutine `CoroutineStub` + bidi stream

## 💾 Database

57. **Room `@Transaction` khi nào?** → Multiple queries atomic (relation or multi-write)
58. **Room migration auto-migration limit?** → Simple schema diff only, custom → write Migration class
59. **FTS4 benefit?** → Full-text search inverted index, LIKE không cần scan
60. **DataStore vs SharedPreferences?** → DataStore: Flow-based, type-safe (Proto), async
61. **Room pagination?** → `PagingSource<Int, Entity>` + `Pager`
62. **ForeignKey `onDelete = CASCADE`?** → Delete parent → children deleted
63. **Realm vs Room?** → Realm: object DB, auto-sync (Atlas); Room: SQL
64. **Database encryption SQLite?** → SQLCipher integration

## 🧪 Testing

65. **`runTest` vs `runBlocking` test?** → runTest: virtual time + TestScope; runBlocking: real wait
66. **`UnconfinedTestDispatcher` vs `StandardTestDispatcher`?** → Unconfined: eager; Standard: need `advanceUntilIdle`
67. **Turbine vs `collect().first()`?** → Turbine: assert emission sequence precisely
68. **Mockk `coEvery` vs `every`?** → coEvery: suspend; every: non-suspend
69. **`@HiltAndroidTest` setup?** → Hilt test rule + `HiltTestApplication` + `@UninstallModules` for override
70. **Compose test `onNodeWithTag` vs text?** → Tag: stable, decoupled from copy; text: fragile to i18n
71. **Flaky async test debug?** → `advanceUntilIdle`, `runCurrent`, deterministic clock
72. **Paparazzi vs Compose screenshot test?** → Paparazzi: JVM-only, fast; Compose: real device

## ⚡ Performance

73. **Cold vs warm vs hot start?** → Cold: no process; Warm: Activity recreate; Hot: Activity resume
74. **Baseline Profile mechanism?** → Pre-compile hot paths, ART uses on first run
75. **Macrobenchmark use case?** → Measure real device startup, frame timing
76. **Compose compiler metrics?** → Shows skippable/stable per composable → optimize
77. **R8 shrink gãy release — debug?** → Keep rules for reflection-used classes, `-dontobfuscate` temp
78. **Startup optimization checklist?** → App Startup lib, lazy init, Baseline Profile, remove heavy init
79. **Jank root cause?** → Main thread work, layout thrash, allocation
80. **Memory profiler — detect leak?** → Heap dump, check retained objects, find GC roots

## 🔒 Security

81. **BiometricPrompt STRONG vs WEAK?** → STRONG: class 3 (fingerprint/face secure); WEAK: convenience only
82. **Keystore hardware-backed check?** → `KeyInfo.isInsideSecureHardware`
83. **Play Integrity vs SafetyNet?** → Play Integrity: successor, better protection, deprecated SafetyNet 2024
84. **Deep link validation?** → Whitelist host, validate params, no `eval`
85. **WebView security?** → `setJavaScriptEnabled(false)` if not needed, `addJavascriptInterface` restrict
86. **EncryptedSharedPreferences key storage?** → Master key in Keystore, hardware-backed
87. **Network Security Config pin set?** → Primary + backup pin, expiration
88. **Obfuscation break Firebase?** → Keep rules for @Keep classes, Analytics models

## 🏛️ System Design

89. **Design offline message queue** → Local Room queue + WorkManager + clientMsgId dedup
90. **WebSocket reconnect strategy?** → Exponential backoff, cap 30s, reset on success
91. **At-least-once vs exactly-once delivery?** → Exactly-once expensive; at-least-once + idempotency key
92. **Shard chat conversations?** → By convId hash, hot convos to SSD, cold archive
93. **Geohash for ride-hailing?** → Precision 5 ~5km cell, driver subscribe nearby cells
94. **Idempotency in payment?** → Client UUID header, server dedupe, store result
95. **Push notification vs in-app?** → Push: bg/kill; In-app: foreground + rich interaction
96. **Media upload: direct vs proxied?** → Direct: CDN pre-signed URL (scalable); Proxied: validate server-side

## 🤖 AI

97. **Dùng Copilot/Cursor daily use case?** → Boilerplate, test, refactor, debug stack trace
98. **AI generate code sai — verify?** → Compile + test + senior review checklist + domain knowledge
99. **On-device vs cloud AI trade-off?** → On-device: privacy + offline; cloud: accuracy + model size
100. **ML Kit Smart Reply for chat?** → `SmartReply.getClient()` + conversation history → suggestions

## 🧘 Behavioral

101. **"Tell me about yourself"** → 2min: current role + 1 key achievement + why Grab
102. **"Biggest achievement"** → Metrics-heavy STAR, pick impactful
103. **"Weakness"** → Honest + in-progress fix (e.g., "team leadership → doing solo-to-lead transition work")
104. **"Why Grab?"** → Product fit (SEA, super-app), scale, culture match 4 values
105. **"Questions for us?"** → Team structure, tech debt priorities, Compose adoption %, mentorship

---

## Format luyện

Mỗi đêm trước khi ngủ, flashcard random 10 câu. Đáp miệng. Nếu > 5s nghĩ → cần ôn chủ đề đó.
