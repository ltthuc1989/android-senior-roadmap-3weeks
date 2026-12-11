# Flow & StateFlow — Interview Questions

*Reactive streams, hot vs cold, state holders.*

**Questions:** 8

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q011. StateFlow vs SharedFlow — khi nào dùng cái nào?
**EN:** StateFlow vs SharedFlow — when to use which?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#kotlin) — 2024, ✅ high-confidence
**Quote:** *"StateFlow vs SharedFlow"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-02-flow-concurrency.md](../../week-1/day-02-flow-concurrency.md)

#### 🇻🇳 Trả lời

StateFlow: 1 giá trị hiện tại, conflate, equals skip. UI state. SharedFlow: cấu hình replay/buffer, giữ events. One-shot nav events, toasts.

**Điểm interviewer hay đào sâu:**
- distinctUntilChanged built-in to StateFlow
- replay=0 vs replay=1
- extraBufferCapacity + onBufferOverflow

#### 🇬🇧 Answer

StateFlow holds single current value, conflates, skips equal emissions; use for UI state. SharedFlow configurable replay/buffer; use for one-shot events.

**What interviewers probe deeper:**
- distinctUntilChanged built-in to StateFlow
- replay=0 vs replay=1
- extraBufferCapacity + onBufferOverflow

#### 🪤 Trap / common wrong answer

> Using StateFlow for navigation events — duplicate events get conflated or missed.

#### 🔗 Follow-up questions

- *distinctUntilChanged built-in to StateFlow?*
- *replay=0 vs replay=1?*
- *extraBufferCapacity + onBufferOverflow?*

---

### Q012. Cold flow vs Hot flow khác gì?
**EN:** What is the difference between cold and hot flows?

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"What is the difference between cold and hot flows?"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-02-flow-concurrency.md](../../week-1/day-02-flow-concurrency.md)

#### 🇻🇳 Trả lời

Cold: block flow { } chạy lại mỗi collector. Hot: emit độc lập với collector (StateFlow/SharedFlow), share stream.

**Điểm interviewer hay đào sâu:**
- stateIn to convert cold→hot
- shareIn with SharingStarted.WhileSubscribed
- producer side effects on every collect

#### 🇬🇧 Answer

Cold flows re-execute producer per collector; hot flows emit independently of collectors (StateFlow/SharedFlow).

**What interviewers probe deeper:**
- stateIn to convert cold→hot
- shareIn with SharingStarted.WhileSubscribed
- producer side effects on every collect

#### 🪤 Trap / common wrong answer

> Expecting StateFlow.value to re-trigger upstream flow { }.

#### 🔗 Follow-up questions

- *stateIn to convert cold→hot?*
- *shareIn with SharingStarted.WhileSubscribed?*
- *producer side effects on every collect?*

---

### Q013. collect vs collectLatest trong Flow khác nhau ra sao? Kể 1 bug thực tế.
**EN:** collect vs collectLatest — differences and a real-world bug.

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#kotlin) — 2024, ✅ high-confidence
**Quote:** *"collect vs collectLatest in Kotlin Flow"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-02-flow-concurrency.md](../../week-1/day-02-flow-concurrency.md)

#### 🇻🇳 Trả lời

collect xử lý tuần tự; collectLatest cancel block cũ khi có emission mới. Dùng cho search debounce. Bug: side effect chưa cleanup trước khi cancel.

**Điểm interviewer hay đào sâu:**
- mapLatest vs flatMapLatest
- awaitClose inside collectLatest body
- backpressure effects

#### 🇬🇧 Answer

collect processes sequentially; collectLatest cancels previous body on new emission. Classic use: search type-ahead. Bug: cleanup not run before cancel.

**What interviewers probe deeper:**
- mapLatest vs flatMapLatest
- awaitClose inside collectLatest body
- backpressure effects

#### 🪤 Trap / common wrong answer

> Using collectLatest with DB writes — causes partial writes.

#### 🔗 Follow-up questions

- *mapLatest vs flatMapLatest?*
- *awaitClose inside collectLatest body?*
- *backpressure effects?*

---

### Q014. stateIn vs shareIn. Tại sao WhileSubscribed(5000) là best-practice cho UI?
**EN:** stateIn vs shareIn — why is WhileSubscribed(5000) best-practice?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#kotlin) — 2024, ✅ high-confidence
**Quote:** *"stateIn vs shareIn in Kotlin Flow"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-02-flow-concurrency.md](../../week-1/day-02-flow-concurrency.md)

#### 🇻🇳 Trả lời

stateIn trả StateFlow, shareIn trả SharedFlow. WhileSubscribed(5000): upstream chạy khi có subscriber; delay 5s sau unsubscribe để survive config change mà không chạy lại DB query.

**Điểm interviewer hay đào sâu:**
- Lazily vs WhileSubscribed
- replayExpiration semantics
- test with runTest and virtual time

#### 🇬🇧 Answer

stateIn returns StateFlow; shareIn returns SharedFlow. WhileSubscribed(5000) keeps upstream alive 5s after last collector — survives rotation without DB re-query.

**What interviewers probe deeper:**
- Lazily vs WhileSubscribed
- replayExpiration semantics
- test with runTest and virtual time

#### 🪤 Trap / common wrong answer

> Using SharingStarted.Eagerly in ViewModel — upstream runs forever, drains battery.

#### 🔗 Follow-up questions

- *Lazily vs WhileSubscribed?*
- *replayExpiration semantics?*
- *test with runTest and virtual time?*

---

### Q015. callbackFlow và awaitClose — bug phổ biến khi bridge callback cũ?
**EN:** callbackFlow correctness — awaitClose, cancellation, leak prevention?

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"Explain callbackFlow correctness - awaitClose, cancellation, and leak prevention"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-02-flow-concurrency.md](../../week-1/day-02-flow-concurrency.md)

#### 🇻🇳 Trả lời

Phải đăng ký listener trong block, unregister trong awaitClose. Thiếu awaitClose → IllegalStateException. Quên unregister → leak + emit tới collector đã cancel.

**Điểm interviewer hay đào sâu:**
- trySend vs send backpressure
- callbackFlow vs channelFlow
- SendChannel.close for errors

#### 🇬🇧 Answer

Register listener in block, unregister in awaitClose. Missing awaitClose throws IllegalStateException; missing unregister leaks and emits to cancelled collector.

**What interviewers probe deeper:**
- trySend vs send backpressure
- callbackFlow vs channelFlow
- SendChannel.close for errors

#### 🪤 Trap / common wrong answer

> Using channelFlow when awaitClose semantics aren't needed — subtle buffering differences.

#### 🔗 Follow-up questions

- *trySend vs send backpressure?*
- *callbackFlow vs channelFlow?*
- *SendChannel.close for errors?*

---

### Q016. Backpressure trong Flow là gì? buffer, conflate, collectLatest khác nhau thế nào?
**EN:** What is backpressure in Flow? buffer vs conflate vs collectLatest?

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"What is backpressure in Flow?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-02-flow-concurrency.md](../../week-1/day-02-flow-concurrency.md)

#### 🇻🇳 Trả lời

Backpressure: producer nhanh hơn consumer. buffer(): queue, producer không block. conflate(): drop old, keep latest. collectLatest: cancel consumer work on new emission.

**Điểm interviewer hay đào sâu:**
- BufferOverflow.DROP_OLDEST/LATEST
- sample() for rate limit
- flatMapMerge concurrency param

#### 🇬🇧 Answer

Upstream faster than downstream. buffer() queues; conflate() drops old keep latest; collectLatest cancels downstream work.

**What interviewers probe deeper:**
- BufferOverflow.DROP_OLDEST/LATEST
- sample() for rate limit
- flatMapMerge concurrency param

#### 🪤 Trap / common wrong answer

> Using buffer(UNLIMITED) and running out of heap on fast producer.

#### 🔗 Follow-up questions

- *BufferOverflow.DROP_OLDEST/LATEST?*
- *sample() for rate limit?*
- *flatMapMerge concurrency param?*

---

### Q017. Model one-off event (navigation, snackbar) đúng cách. Tại sao SingleLiveEvent không ổn?
**EN:** State vs event modeling — SingleLiveEvent replacement patterns

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"Explain state vs event modeling and the SingleLiveEvent replacement pattern"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-02-flow-concurrency.md](../../week-1/day-02-flow-concurrency.md)

#### 🇻🇳 Trả lời

SingleLiveEvent fail với multiple observer. Thay bằng Channel.receiveAsFlow hoặc SharedFlow(replay=0) hoặc event-as-state (Snapshot with consumed flag).

**Điểm interviewer hay đào sâu:**
- Channel vs SharedFlow for commands
- Compose SnackbarHostState pattern
- process death event replay

#### 🇬🇧 Answer

SingleLiveEvent breaks with multiple observers; use Channel.receiveAsFlow, SharedFlow(replay=0), or events-as-state with consumed flag.

**What interviewers probe deeper:**
- Channel vs SharedFlow for commands
- Compose SnackbarHostState pattern
- process death event replay

#### 🪤 Trap / common wrong answer

> Using StateFlow for events — conflation drops events during rapid emission.

#### 🔗 Follow-up questions

- *Channel vs SharedFlow for commands?*
- *Compose SnackbarHostState pattern?*
- *process death event replay?*

---

### Q018. flatMapConcat vs flatMapMerge vs flatMapLatest — kể 1 use case cho mỗi cái.
**EN:** flatMapConcat vs flatMapMerge vs flatMapLatest — use cases

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#kotlin) — 2024, ✅ high-confidence
**Quote:** *"flatMapConcat, flatMapMerge, and flatMapLatest in Kotlin Flow"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-02-flow-concurrency.md](../../week-1/day-02-flow-concurrency.md)

#### 🇻🇳 Trả lời

Concat: sequential, thứ tự quan trọng (chat messages). Merge: parallel (aggregate N APIs). Latest: cancel cũ, giữ latest (search type-ahead).

**Điểm interviewer hay đào sâu:**
- concurrency parameter on merge
- retry() placement
- distinctUntilChanged before flatMapLatest

#### 🇬🇧 Answer

Concat preserves order (chat msgs); Merge parallel aggregate; Latest cancels prior (search autocomplete).

**What interviewers probe deeper:**
- concurrency parameter on merge
- retry() placement
- distinctUntilChanged before flatMapLatest

#### 🪤 Trap / common wrong answer

> Using flatMapMerge with API that has rate limits — can fire concurrent reqs.

#### 🔗 Follow-up questions

- *concurrency parameter on merge?*
- *retry() placement?*
- *distinctUntilChanged before flatMapLatest?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 8/8 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
