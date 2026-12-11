# Kotlin & Coroutines — Interview Questions

*Core Kotlin language features + Coroutines mechanics.*

**Questions:** 10

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q001. Khác biệt giữa launch và async là gì? Khi nào dùng cái nào?
**EN:** What is the difference between launch and async in Kotlin Coroutines?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#kotlin) — 2024, ✅ high-confidence
**Quote:** *"Launch vs Async in Kotlin Coroutines"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

launch trả Job (fire-and-forget), async trả Deferred<T> và cần await; exception trong async bị hold tới khi await.

**Điểm interviewer hay đào sâu:**
- lazy async semantics
- parent cancellation propagation
- exception vs CoroutineExceptionHandler

#### 🇬🇧 Answer

launch returns Job (fire-and-forget); async returns Deferred<T>, exceptions held until await.

**What interviewers probe deeper:**
- lazy async semantics
- parent cancellation propagation
- exception vs CoroutineExceptionHandler

#### 🪤 Trap / common wrong answer

> Candidate forgets async exceptions are only thrown at await() time — causing silent swallow.

#### 🔗 Follow-up questions

- *lazy async semantics?*
- *parent cancellation propagation?*
- *exception vs CoroutineExceptionHandler?*

---

### Q002. Giải thích structured concurrency. Tại sao nó quan trọng với Android?
**EN:** What is structured concurrency and why does it matter on Android?

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"What is structured concurrency?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

Scope quản lý lifecycle coroutine; child kế thừa parent; cancel parent → cancel all children; tránh rò rỉ khi Activity/ViewModel die.

**Điểm interviewer hay đào sâu:**
- viewModelScope vs lifecycleScope
- SupervisorJob vs Job
- coroutineScope vs supervisorScope builder

#### 🇬🇧 Answer

Scope owns lifecycle; children inherit parent; parent cancel cascades; prevents leaks when Activity/ViewModel dies.

**What interviewers probe deeper:**
- viewModelScope vs lifecycleScope
- SupervisorJob vs Job
- coroutineScope vs supervisorScope builder

#### 🪤 Trap / common wrong answer

> Using GlobalScope — breaks structured concurrency, leaks across configuration change.

#### 🔗 Follow-up questions

- *viewModelScope vs lifecycleScope?*
- *SupervisorJob vs Job?*
- *coroutineScope vs supervisorScope builder?*

---

### Q003. Dispatchers.Default khác Dispatchers.IO ở điểm gì? Thread pool size mặc định?
**EN:** Dispatchers.Default vs Dispatchers.IO — threading model and default pool sizes?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#kotlin) — 2024, ✅ high-confidence
**Quote:** *"Dispatchers .Default vs Dispatcher .IO"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

Default: CPU-bound, pool = max(2, CPU cores). IO: blocking I/O, pool mặc định 64 threads, share chung Default pool via limitedParallelism.

**Điểm interviewer hay đào sâu:**
- Main.immediate vs Main
- when to use Unconfined
- custom executor to dispatcher

#### 🇬🇧 Answer

Default: CPU work, pool size = max(2, cores). IO: blocking I/O, up to 64 threads, shares backing pool with Default via limitedParallelism.

**What interviewers probe deeper:**
- Main.immediate vs Main
- when to use Unconfined
- custom executor to dispatcher

#### 🪤 Trap / common wrong answer

> Thinking IO has unlimited threads — can starve, must use limitedParallelism for external limits.

#### 🔗 Follow-up questions

- *Main.immediate vs Main?*
- *when to use Unconfined?*
- *custom executor to dispatcher?*

---

### Q004. Cancellation hoạt động thế nào? Cooperative cancellation nghĩa là gì?
**EN:** How does coroutine cancellation work — what is cooperative cancellation?

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"How does coroutine cancellation work?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

Cancel set CancellationException flag; code phải check isActive hoặc gọi suspend point để phản ứng; non-cooperative CPU loop sẽ chạy tới hết.

**Điểm interviewer hay đào sâu:**
- ensureActive vs yield
- NonCancellable context for cleanup
- withTimeout implementation

#### 🇬🇧 Answer

Cancel sets flag + throws CancellationException at next suspension/yield; tight CPU loops must check isActive manually.

**What interviewers probe deeper:**
- ensureActive vs yield
- NonCancellable context for cleanup
- withTimeout implementation

#### 🪤 Trap / common wrong answer

> Catching generic Exception without rethrowing CancellationException breaks cancellation.

#### 🔗 Follow-up questions

- *ensureActive vs yield?*
- *NonCancellable context for cleanup?*
- *withTimeout implementation?*

---

### Q005. SupervisorJob và SupervisorScope khác gì? Khi nào dùng?
**EN:** What is the difference between SupervisorJob and supervisorScope — when to use which?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#kotlin) — 2024, ✅ high-confidence
**Quote:** *"What is SupervisorScope?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

SupervisorJob: child fail không cancel sibling. supervisorScope là builder tạo scope dùng SupervisorJob + đợi tất cả xong. Dùng khi mỗi request độc lập (parallel API calls).

**Điểm interviewer hay đào sâu:**
- CoroutineExceptionHandler placement
- launch inside async inside supervisor
- ViewModel launch isolation pattern

#### 🇬🇧 Answer

SupervisorJob isolates child failures from siblings; supervisorScope is a builder that waits for all children. Use for independent parallel API calls.

**What interviewers probe deeper:**
- CoroutineExceptionHandler placement
- launch inside async inside supervisor
- ViewModel launch isolation pattern

#### 🪤 Trap / common wrong answer

> Using regular coroutineScope and expecting one child failure not to cancel siblings.

#### 🔗 Follow-up questions

- *CoroutineExceptionHandler placement?*
- *launch inside async inside supervisor?*
- *ViewModel launch isolation pattern?*

---

### Q006. withContext làm gì? Tại sao nó an toàn hơn async { }.await() khi chỉ cần đổi thread?
**EN:** What does withContext do and why is it important?

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"What does withContext do and why is it important?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

withContext đổi context + suspend đến khi block xong, không tạo coroutine mới. Nhẹ hơn async + await khi chỉ cần main-safety.

**Điểm interviewer hay đào sâu:**
- main-safety pattern in repository
- nested withContext overhead
- withContext(NonCancellable)

#### 🇬🇧 Answer

withContext switches context in-place and suspends until block completes; no new coroutine allocation unlike async.

**What interviewers probe deeper:**
- main-safety pattern in repository
- nested withContext overhead
- withContext(NonCancellable)

#### 🪤 Trap / common wrong answer

> Using async().await() when withContext is cleaner and faster.

#### 🔗 Follow-up questions

- *main-safety pattern in repository?*
- *nested withContext overhead?*
- *withContext(NonCancellable)?*

---

### Q007. Giải thích nội tại suspend function. Continuation là gì?
**EN:** What is a Continuation and how does coroutine suspension work internally?

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"What is a Continuation in Kotlin coroutines?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

Compiler biến suspend function thành state machine; mỗi suspension point = state. Continuation object = resume handle giữ state + callback.

**Điểm interviewer hay đào sâu:**
- COROUTINE_SUSPENDED sentinel
- callback-to-suspend via suspendCancellableCoroutine
- intrinsic size overhead

#### 🇬🇧 Answer

Compiler lowers suspend fn to state machine; each suspension point is a state; Continuation is the resume handle.

**What interviewers probe deeper:**
- COROUTINE_SUSPENDED sentinel
- callback-to-suspend via suspendCancellableCoroutine
- intrinsic size overhead

#### 🪤 Trap / common wrong answer

> Thinking suspend blocks a thread — it does not; it releases the thread back to pool.

#### 🔗 Follow-up questions

- *COROUTINE_SUSPENDED sentinel?*
- *callback-to-suspend via suspendCancellableCoroutine?*
- *intrinsic size overhead?*

---

### Q008. Coroutine nhẹ hơn thread như thế nào? Bao nhiêu coroutine mới gây OOM?
**EN:** Why are Coroutines lightweight compared to Java threads?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#kotlin) — 2024, ✅ high-confidence
**Quote:** *"Why Coroutines are light weight?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

Coroutine = object trên heap (~100 bytes), dispatch trên thread pool. Thread = kernel resource (~1MB stack). Có thể chạy 100k+ coroutine trên vài thread.

**Điểm interviewer hay đào sâu:**
- stack-less semantics
- benchmark: 100k coroutines vs 100k threads
- Dispatcher pool exhaustion

#### 🇬🇧 Answer

Coroutine is a heap object (~100 bytes) multiplexed onto a thread pool; threads cost ~1MB stack each.

**What interviewers probe deeper:**
- stack-less semantics
- benchmark: 100k coroutines vs 100k threads
- Dispatcher pool exhaustion

#### 🪤 Trap / common wrong answer

> Confusing coroutine count with thread count — they are decoupled.

#### 🔗 Follow-up questions

- *stack-less semantics?*
- *benchmark: 100k coroutines vs 100k threads?*
- *Dispatcher pool exhaustion?*

---

### Q009. Exception trong launch vs async xử lý khác nhau thế nào? Khi nào exception bị nuốt?
**EN:** Exception handling in coroutines — how do launch and async differ?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#kotlin) — 2024, ✅ high-confidence
**Quote:** *"Exception Handling in Coroutine"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

launch: exception propagate lên parent ngay, CoroutineExceptionHandler bắt tại root. async: exception encapsulate trong Deferred, chỉ throw tại await(); nếu không bao giờ await → lost.

**Điểm interviewer hay đào sâu:**
- SupervisorJob affecting exception
- try/catch around suspend call vs CEH
- coroutineScope rethrow behavior

#### 🇬🇧 Answer

launch propagates immediately to parent + CEH; async stores in Deferred, rethrows at await(); unawaited async swallows errors.

**What interviewers probe deeper:**
- SupervisorJob affecting exception
- try/catch around suspend call vs CEH
- coroutineScope rethrow behavior

#### 🪤 Trap / common wrong answer

> Placing CoroutineExceptionHandler inside child context — it only works at root of scope.

#### 🔗 Follow-up questions

- *SupervisorJob affecting exception?*
- *try/catch around suspend call vs CEH?*
- *coroutineScope rethrow behavior?*

---

### Q010. Giải thích Dispatchers.Main.immediate vs Dispatchers.Main. Khi nào tạo re-entrancy hazard?
**EN:** Explain Dispatchers.Main.immediate and re-entrancy hazards

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"Explain Dispatchers.Main.immediate and re-entrancy hazards in coroutines"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-01-kotlin-coroutines.md](../../week-1/day-01-kotlin-coroutines.md)

#### 🇻🇳 Trả lời

Main.immediate: nếu đã ở main thread thì execute đồng bộ (không post Handler). Lợi: giảm 1 frame delay. Hazard: nested state update có thể chạy inline, vi phạm giả định order.

**Điểm interviewer hay đào sâu:**
- ViewModelScope default dispatcher
- LiveData.setValue vs postValue parallel
- frame-aligned work with Choreographer

#### 🇬🇧 Answer

Main.immediate runs inline if already on main (no Handler post); risk: nested dispatches may run synchronously, breaking ordering assumptions.

**What interviewers probe deeper:**
- ViewModelScope default dispatcher
- LiveData.setValue vs postValue parallel
- frame-aligned work with Choreographer

#### 🪤 Trap / common wrong answer

> Assuming Main.immediate is always safe for state emissions — can cause reentrancy in StateFlow collectors.

#### 🔗 Follow-up questions

- *ViewModelScope default dispatcher?*
- *LiveData.setValue vs postValue parallel?*
- *frame-aligned work with Choreographer?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 10/10 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
