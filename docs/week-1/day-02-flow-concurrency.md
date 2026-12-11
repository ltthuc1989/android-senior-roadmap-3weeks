# Day 02 — Flow + Concurrency patterns

> **Thời lượng:** 10h | **Mục tiêu:** Master Flow / StateFlow / SharedFlow — foundation cho modern Android.

## 🎯 Mục tiêu học được

- Phân biệt cold Flow vs hot StateFlow/SharedFlow
- Dùng đúng `stateIn`, `shareIn`, `flatMapLatest`, `combine`
- Hiểu backpressure, buffering, conflation
- Bridge callback API → Flow bằng `callbackFlow` / `channelFlow`
- Test Flow với Turbine

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| `LiveData` | **StateFlow + `collectAsStateWithLifecycle`** |
| `MutableLiveData.postValue` | `MutableStateFlow.value = x` (thread-safe) |
| `BroadcastChannel` | ❌ Deprecated → `SharedFlow` |
| `Flow.buffer()` mặc định | Vẫn same, nhưng rõ `Channel.BUFFERED` vs `Channel.UNLIMITED` |
| `distinctUntilChanged()` on StateFlow | Không cần — StateFlow tự conflate |
| Turbine 0.x | Turbine 1.0+ API ổn định |
| `repeatOnLifecycle` | Standard pattern cho UI collect |

## 📚 Lý thuyết (07:00–10:00)

### 1. Cold Flow vs Hot (60p)
- **Cold:** lazy, mỗi collector trigger lại. Ví dụ: `flow { emit(x) }`
- **Hot:** đang chạy bất kể có collector. Ví dụ: `StateFlow`, `SharedFlow`

### 2. StateFlow vs SharedFlow vs LiveData (60p)

| | StateFlow | SharedFlow | LiveData |
|---|-----------|------------|----------|
| Initial value | ✅ bắt buộc | ❌ | ❌ (null default) |
| Replay | 1 (current) | Config `replay = n` | 1 |
| Conflation | Có | Config | Không |
| Thread-safe | ✅ | ✅ | Chỉ main thread (`setValue`), `postValue` cho background |
| Lifecycle aware | Qua `collectAsStateWithLifecycle` | Same | Native |
| Dùng cho | UI state | Events (navigate, toast) | Legacy |

### 3. Flow operators chính (60p)
```kotlin
// Transform
map, filter, flatMapLatest, flatMapConcat, flatMapMerge
// Combine
combine, zip, merge
// Terminal
collect, first, toList, stateIn, shareIn
// Error
catch, retry, retryWhen, onEmpty, onCompletion
// Buffer
buffer, conflate, sample, debounce
```

### 4. stateIn / shareIn (30p)
```kotlin
// Convert cold Flow → hot StateFlow in ViewModel
val uiState: StateFlow<UiState> = repository.observeData()
    .map { UiState.Success(it) }
    .catch { emit(UiState.Error(it)) }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),  // 5s after last collector leaves
        initialValue = UiState.Loading
    )
```

Vì sao `WhileSubscribed(5_000)` quan trọng:
- Không phải `Eagerly` (chạy luôn khi ViewModel create → wasted trước UI subscribe)
- Không phải `Lazily` (không cancel khi UI gone → leak)
- `WhileSubscribed(5_000)` = cancel 5s sau khi UI ngắt → survive config change

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): Transform pipeline
```kotlin
class MessageViewModel(
    private val repo: MessageRepository
) : ViewModel() {

    private val searchQuery = MutableStateFlow("")

    val filteredMessages: StateFlow<List<Message>> = searchQuery
        .debounce(300)
        .distinctUntilChanged()
        .flatMapLatest { query ->
            if (query.isEmpty()) repo.observeAll()
            else repo.search(query)
        }
        .catch { emit(emptyList()) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    fun onQueryChange(q: String) { searchQuery.value = q }
}
```

### Task 2 (2h): callbackFlow — bridge WebSocket
```kotlin
fun WebSocket.asFlow(): Flow<String> = callbackFlow {
    val listener = object : WebSocketListener() {
        override fun onMessage(ws: WebSocket, text: String) {
            trySend(text).isSuccess  // non-blocking
        }
        override fun onClosed(ws: WebSocket, code: Int, reason: String) {
            close()
        }
        override fun onFailure(ws: WebSocket, t: Throwable, r: Response?) {
            close(t)
        }
    }
    val newSocket = client.newWebSocket(request, listener)
    awaitClose { newSocket.cancel() }
}
```

### Task 3 (2h): combine 3 sources
```kotlin
// User profile + settings + notifications → UI state
val profileUiState: StateFlow<ProfileUiState> = combine(
    userRepo.observeUser(),
    settingsRepo.observeSettings(),
    notificationRepo.unreadCount()
) { user, settings, unread ->
    ProfileUiState(user, settings, unread)
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ProfileUiState.Empty)
```

### Task 4 (2h): Testing Flow với Turbine
```kotlin
@Test
fun `debounce search query`() = runTest {
    val vm = MessageViewModel(fakeRepo)

    vm.filteredMessages.test {
        assertEquals(emptyList(), awaitItem())  // initial

        vm.onQueryChange("a")
        vm.onQueryChange("ab")
        vm.onQueryChange("abc")
        advanceTimeBy(301)

        val result = awaitItem()
        assertEquals(1, result.size)  // only "abc" triggered
        cancelAndIgnoreRemainingEvents()
    }
}
```

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. Viết Flow pipeline: observe search query → debounce 300ms → filter length >= 2 → API call → emit list → cache last result nếu API fail
2. StateFlow vs SharedFlow: khi nào dùng cái nào? Ví dụ cụ thể cho mỗi.
3. `flatMapLatest` vs `flatMapMerge` vs `flatMapConcat` — 3 use case khác nhau
4. Vì sao `SharingStarted.WhileSubscribed(5_000)` tốt hơn `Eagerly` trong ViewModel?
5. Code sau có bug gì?
   ```kotlin
   val events = MutableSharedFlow<Event>()
   fun onClick() {
       viewModelScope.launch {
           events.emit(Event.Click)
       }
   }
   ```
   Hint: `replay = 0, extraBufferCapacity = 0, onBufferOverflow = SUSPEND`
6. Convert code dưới từ LiveData sang StateFlow:
   ```kotlin
   private val _state = MutableLiveData<State>()
   val state: LiveData<State> = _state
   fun load() { _state.postValue(State.Loading) }
   ```
7. `repeatOnLifecycle(Lifecycle.State.STARTED)` giải quyết vấn đề gì so với `lifecycleScope.launch`?

## ✅ Checkpoint cuối ngày

- [ ] Giải thích cold vs hot Flow trong 2p
- [ ] Code Task 1-4 chạy + test pass
- [ ] Trả lời 6/7 câu bài tập

## 🔗 Resources

- [Flow official docs](https://kotlinlang.org/docs/flow.html)
- [StateFlow vs SharedFlow — Android dev blog](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)
- [Turbine testing library](https://github.com/cashapp/turbine)
- [Migrate LiveData → Flow codelab](https://developer.android.com/codelabs/advanced-kotlin-coroutines)

---

## 📝 Interview questions về chủ đề này

- [Flow & StateFlow — 02-flow-stateflow.md](../references/interview-questions/02-flow-stateflow.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
