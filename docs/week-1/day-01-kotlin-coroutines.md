# Day 01 — Kotlin + Coroutines

> **Thời lượng:** 10h | **Mục tiêu:** Master Kotlin advanced + Coroutines structured concurrency, đủ nền cho Day 02 Flow.

## 🎯 Mục tiêu học được

- Giải thích rõ `launch` / `async` / `withContext` / `coroutineScope` / `supervisorScope`
- Hiểu cancellation + exception propagation
- Dùng CoroutineExceptionHandler đúng chỗ
- Viết test coroutine với `runTest` + `TestDispatcher`
- Nhận ra 5 anti-pattern thường gặp

## 🆕 What's new 2024-2026 (outdated 2 năm)

| Thay đổi | Trước (cũ) | Hiện tại |
|----------|------------|----------|
| `Dispatchers.IO.limitedParallelism(n)` | Mới có từ 1.6 | Standard cho DB/network pool |
| `CoroutineStart.ATOMIC` → `UNDISPATCHED` | Ít dùng | Dùng để optimize suspend path |
| `kotlinx.coroutines 1.8+` | 1.6 | Context receivers deprecated |
| `runTest` thay `runBlockingTest` | `runBlockingTest` deprecated | Dùng `runTest` + `TestDispatcher` |
| `StandardTestDispatcher` vs `UnconfinedTestDispatcher` | Trước chỉ 1 loại | 2 loại, pick kỹ |
| Suspend inline → lambda crossinline rules | Thay đổi nhỏ | Flag khi inline suspend |
| Flow.combine với >5 sources | Phải tự fold | Native support |
| `channelFlow` + `callbackFlow` | OK | Vẫn best practice cho bridge callback |

## 📚 Lý thuyết (07:00–10:00)

### 1. Coroutines core (60p)
- Đọc [Kotlin Coroutines guide](https://kotlinlang.org/docs/coroutines-guide.html) — toàn bộ phần Basics
- Hiểu: suspend function là gì, continuation passing style

### 2. Structured concurrency (45p)
- Đọc [Structured concurrency](https://kotlinlang.org/docs/coroutines-basics.html#structured-concurrency)
- Xem Roman Elizarov "Deep dive into Coroutines" ([YouTube](https://www.youtube.com/watch?v=YrrUCSi72E8))
- Key: parent cancels → children cancel

### 3. Scope + Dispatchers (45p)
| Scope | Dùng khi |
|-------|---------|
| `viewModelScope` | ViewModel lifecycle |
| `lifecycleScope` | UI lifecycle |
| `rememberCoroutineScope()` | Compose-triggered |
| `GlobalScope` | ❌ Tránh (leak) |
| `CoroutineScope(SupervisorJob())` | Custom lifecycle |

| Dispatcher | Dùng khi |
|-----------|---------|
| `Main` | UI update |
| `Main.immediate` | UI nếu đã ở main thread không post lại |
| `IO` | Network, disk, DB |
| `Default` | CPU-heavy |
| `Unconfined` | ❌ Rarely |
| `IO.limitedParallelism(4)` | Pool giới hạn |

### 4. Exception handling (30p)
```kotlin
// launch: exception throw lên parent → crash app nếu không catch
// async: exception thrown khi gọi await()
// SupervisorJob: 1 child fail không kill siblings
// CoroutineExceptionHandler: last resort cho launch, không hoạt động với async
```

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): UserRepository với coroutine patterns
Tạo 1 Android project mới, implement:

```kotlin
class UserRepository(
    private val api: UserApi,
    private val dao: UserDao,
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    // 1. Simple suspend
    suspend fun getUser(id: String): User = withContext(ioDispatcher) {
        dao.find(id) ?: api.fetch(id).also { dao.insert(it) }
    }

    // 2. Parallel fetch with async
    suspend fun getUsersParallel(ids: List<String>): List<User> = coroutineScope {
        ids.map { id -> async { getUser(id) } }.awaitAll()
    }

    // 3. Supervisor — 1 fail không kill others
    suspend fun getUsersSupervised(ids: List<String>): List<Result<User>> = supervisorScope {
        ids.map { id -> async { runCatching { getUser(id) } } }.awaitAll()
    }

    // 4. Retry with exponential backoff
    suspend fun refreshUser(id: String, maxAttempts: Int = 3): User {
        var delay = 500L
        repeat(maxAttempts - 1) { attempt ->
            try {
                return getUser(id)
            } catch (e: IOException) {
                delay(delay)
                delay *= 2
            }
        }
        return getUser(id) // last attempt — let exception propagate
    }

    // 5. Timeout
    suspend fun getUserWithTimeout(id: String): User? =
        withTimeoutOrNull(5_000) { getUser(id) }
}
```

### Task 2 (2h): Test với runTest
```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class UserRepositoryTest {
    private val testDispatcher = StandardTestDispatcher()
    private val api = mockk<UserApi>()
    private val dao = mockk<UserDao>(relaxed = true)
    private val repo = UserRepository(api, dao, testDispatcher)

    @Test
    fun `retry 3 times with backoff`() = runTest(testDispatcher) {
        coEvery { api.fetch("1") } throws IOException() andThen User("1", "Alice")

        val result = repo.refreshUser("1")

        assertEquals("Alice", result.name)
        coVerify(exactly = 2) { api.fetch("1") }
    }
}
```

### Task 3 (2h): Anti-patterns + fix
Viết 5 code sai, fix lại:
1. `GlobalScope.launch { ... }` trong ViewModel → dùng `viewModelScope`
2. `launch { try { ... } catch (e: CancellationException) { /* swallow */ } }` → rethrow
3. `runBlocking` trong main thread → dùng `withContext(Main)` hoặc chuyển flow
4. `async { ... }.await()` khi chỉ cần 1 coroutine → dùng `withContext`
5. Dispatch IO trong vòng lặp không `limitedParallelism` → thread explosion

## 🧪 Bài tập đóng cửa (17:00–19:00)

Trả lời **không nhìn docs** trong 90p:

1. `launch` vs `async` khác gì? Khi nào dùng cái nào?
2. Vì sao `CancellationException` phải rethrow trong catch?
3. `SupervisorJob` khác `Job` ở điểm gì? Ví dụ use case.
4. `Dispatchers.IO.limitedParallelism(10)` vs `newFixedThreadPoolContext(10, "name")` — chọn cái nào và vì sao?
5. Code sau có bug gì?
   ```kotlin
   viewModelScope.launch {
       val a = async { fetchA() }
       val b = async { fetchB() }
       updateUI(a.await(), b.await())
   }
   ```
6. Viết 1 operator `retryWhen` custom với exponential backoff cho suspend function.
7. Vì sao `GlobalScope` nguy hiểm? Trường hợp nào acceptable?
8. Difference: `coroutineScope { ... }` vs `supervisorScope { ... }` — khi nào mỗi cái?

## ✅ Checkpoint cuối ngày

Bạn sẵn sàng qua Day 2 nếu:
- [ ] Trả lời được 7/8 câu bài tập không gợi ý
- [ ] Code Task 1 chạy + test Task 2 pass
- [ ] Giải thích được cancellation propagation trong 2 phút

Nếu < 5/8 → bổ sung 1 ngày Kotlin trước khi qua Flow.

## 🔗 Resources

- [Kotlin Coroutines guide (official)](https://kotlinlang.org/docs/coroutines-guide.html)
- [Roman Elizarov — Deep dive](https://www.youtube.com/watch?v=YrrUCSi72E8)
- [Android dev — Coroutines on Android](https://developer.android.com/kotlin/coroutines)
- [KotlinConf — Structured Concurrency](https://www.youtube.com/watch?v=Mj5P47F6nJg)
- [android-interview-questions — Coroutines section](https://github.com/cvivek07/android-interview-questions)

---

## 📝 Interview questions về chủ đề này

- [Kotlin & Coroutines — 01-kotlin-coroutines.md](../references/interview-questions/01-kotlin-coroutines.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
