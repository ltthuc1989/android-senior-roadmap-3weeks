# Day 06a — Jetpack Compose Fundamentals ⚠️ CRITICAL

> **Thời lượng:** 10h | **Mục tiêu:** Từ ZERO → viết được 1 chat screen hoàn chỉnh bằng Compose.
> ⚠️ Bạn chưa có Compose production experience → Day 06 phải SPLIT 2 ngày (06a + 06b). KHÔNG skip.

## 🎯 Mục tiêu học được (06a)

- `@Composable`, `remember`, `rememberSaveable`
- Side effects: `LaunchedEffect`, `DisposableEffect`, `rememberUpdatedState`
- State hoisting + unidirectional data flow
- `collectAsStateWithLifecycle` (REPLACE `collectAsState`)
- Material 3 theming với dynamic color
- Modifier system + order matters
- LazyColumn + LazyRow + sticky header
- Basic layouts (Row/Column/Box/Scaffold)

## 🆕 What's new 2024-2026 (quan trọng vì outdated 2 năm)

| Khái niệm | Trạng thái |
|-----------|-----------|
| `collectAsStateWithLifecycle` | **Bắt buộc** thay `collectAsState()` — tránh waste resource background |
| **Strong-skipping mode** | **Default từ Kotlin 2.0.20+** → đa số `@Stable`/`@Immutable` thành NOISE (xem 06b) |
| Compose BOM 2026.x | Latest stable; dùng BOM thay version lẻ |
| Material 3 | Default theming; Material 2 deprecated |
| `kotlinx.collections.immutable` | Vẫn hữu ích cho PersistentList/Map ở scope hẹp |
| Compose Compiler Gradle plugin | **Tách khỏi Kotlin plugin** từ 2.0+ |
| `BackHandler` + Predictive Back | Mới Android 14+ |
| Edge-to-Edge default (SDK 35+) | Phải tự handle insets |

## 📚 Lý thuyết (07:00–10:00)

### 1. Basics (60p)

Code theo [Compose Basics Codelab](https://developer.android.com/codelabs/jetpack-compose-basics).

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "Hello $name", modifier = Modifier.padding(16.dp))
}

@Preview
@Composable
fun GreetingPreview() {
    MyAppTheme {
        Greeting("Compose")
    }
}
```

### 2. State (60p)

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }           // local, mất khi rotation
    // var count by rememberSaveable { mutableStateOf(0) } // survive rotation

    Button(onClick = { count++ }) { Text("Count: $count") }
}
```

**State hoisting pattern:**

```kotlin
// ❌ Low: state kẹt trong leaf
@Composable
fun BadNameInput() {
    var text by remember { mutableStateOf("") }
    TextField(value = text, onValueChange = { text = it })
}

// ✅ Hoisted: parent control
@Composable
fun NameInput(value: String, onValueChange: (String) -> Unit) {
    TextField(value = value, onValueChange = onValueChange)
}

@Composable
fun Parent() {
    var text by rememberSaveable { mutableStateOf("") }
    NameInput(value = text, onValueChange = { text = it })
}
```

**Khi nào hoist:**
- Multiple composable chia sẻ state
- State cần survive hơn lifecycle của leaf
- Test cần inject state

**Khi nào KHÔNG hoist:**
- State thuần UI (expanded/collapsed animation local)
- Hoist tạo prop-drilling quá sâu (dùng ViewModel thay)

### 3. Side effects (60p)

| Side effect | Khi dùng |
|-------------|----------|
| `LaunchedEffect(key)` | Suspend work gắn với composable lifetime, re-run khi key đổi |
| `DisposableEffect(key)` | Setup/cleanup non-suspend resource (listener, observer) |
| `rememberUpdatedState` | Capture latest value trong long-lived effect (tránh stale closure) |
| `SideEffect` | Publish Compose state → non-Compose code mỗi successful composition |
| `produceState` | Convert non-state producer → `State` |
| `derivedStateOf` | Expensive computed state, chỉ emit khi value thực sự đổi |
| `snapshotFlow` | Compose State → `Flow` |

```kotlin
// LaunchedEffect: load khi vào composition
LaunchedEffect(userId) {
    val user = repo.fetchUser(userId)
    userState.value = user
}

// DisposableEffect: listener cleanup
DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event -> ... }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
}

// rememberUpdatedState: solve stale closure
@Composable
fun Timer(onFinish: () -> Unit) {
    val currentOnFinish by rememberUpdatedState(onFinish)
    LaunchedEffect(Unit) {
        delay(10_000)
        currentOnFinish()  // always latest callback
    }
}
```

### 4. Material 3 + Theming (30p)

```kotlin
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,  // Android 12+
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context)
            else dynamicLightColorScheme(context)
        }
        darkTheme -> darkColorScheme()
        else -> lightColorScheme()
    }
    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

### 5. ⚠️ Stability under strong-skipping (15p — CRITICAL CATCH-UP)

**Trước 2024** (Compose Compiler < 1.5.4): bạn phải reflex-annotate `@Immutable` / `@Stable` trên mọi data class, dùng `ImmutableList` khắp nơi.

**Từ Kotlin 2.0.20+ với Compose Compiler 1.5.4+:** **Strong-skipping mode là DEFAULT**.

Hệ quả:
- **Đa số `@Immutable` / `@Stable` annotations giờ là NOISE** — compiler tự skip khi tất cả param `equals` cũ.
- `List<T>`, `Map<T>` **vẫn** được skip nếu `equals` returns true (tức cùng reference hoặc content equal).
- Nhưng lambdas capture var vẫn unstable → dùng `remember { { ... } }` hoặc method reference.

**Quy tắc mới:**
- ❌ **Đừng reflex-annotate** — nếu bạn tự động slap `@Immutable` lên mọi data class, bạn LỘ là đang ôn docs cũ.
- ✅ Annotate chỉ khi: (a) class có mutable field nhưng bạn đảm bảo không đổi, hoặc (b) Compose Compiler metrics báo unstable.
- ✅ Dùng `kotlinx.collections.immutable` (PersistentList) chỉ khi: cần API immutable thuần + share cross-thread.
- ✅ Dùng Compose Compiler Metrics report (xem Day 06b) để debug stability thay vì đoán.

```kotlin
// 2024 way (outdated):
@Immutable
data class ChatUiState(val messages: ImmutableList<Message>)

// 2026 way (strong-skipping default):
data class ChatUiState(val messages: List<Message>)  // đủ, nếu List thực sự immutable instance
// hoặc nếu cần hard-guarantee:
data class ChatUiState(val messages: PersistentList<Message>)
```

> **Pv trap:** Nếu interviewer hỏi "làm sao tối ưu recomposition", đừng nói ngay "slap @Immutable" — nói "kiểm tra Compose Compiler metrics trước, strong-skipping đã handle đa số case".

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (3h): Chat screen Compose

```kotlin
@Composable
fun ChatScreen(
    viewModel: ChatViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    var input by rememberSaveable { mutableStateOf("") }

    Scaffold(
        topBar = { CenterAlignedTopAppBar(title = { Text("Grab Chat") }) },
        bottomBar = {
            MessageInput(
                value = input,
                onValueChange = { input = it },
                onSend = {
                    viewModel.send(input)
                    input = ""
                }
            )
        }
    ) { padding ->
        when (val state = uiState) {
            is ChatUiState.Loading -> LoadingIndicator(Modifier.padding(padding))
            is ChatUiState.Success -> MessageList(
                messages = state.messages,
                modifier = Modifier.padding(padding)
            )
            is ChatUiState.Error -> ErrorView(state.throwable, Modifier.padding(padding))
            is ChatUiState.Empty -> EmptyView(Modifier.padding(padding))
        }
    }
}

@Composable
fun MessageList(
    messages: List<Message>,
    modifier: Modifier = Modifier
) {
    val listState = rememberLazyListState()
    val coroutineScope = rememberCoroutineScope()

    // Stick to bottom ONLY if user was at bottom AND it was their own message
    // (avoid stealing scroll when reading history)
    val stuckToBottom by remember {
        derivedStateOf {
            val last = listState.layoutInfo.visibleItemsInfo.lastOrNull()
            last == null || last.index >= messages.lastIndex - 1
        }
    }
    val lastMsgIsMine = messages.lastOrNull()?.sender == "me"

    LaunchedEffect(messages.size) {
        if (messages.isNotEmpty() && (stuckToBottom || lastMsgIsMine)) {
            listState.animateScrollToItem(messages.lastIndex)
        }
    }

    LazyColumn(
        state = listState,
        modifier = modifier.fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp),
        contentPadding = PaddingValues(16.dp)
    ) {
        items(messages, key = { it.id }) { msg ->
            MessageBubble(msg)
        }
    }
}

@Composable
fun MessageBubble(msg: Message) {
    val isMine = msg.sender == "me"
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = if (isMine) Arrangement.End else Arrangement.Start
    ) {
        Surface(
            color = if (isMine) MaterialTheme.colorScheme.primary
                    else MaterialTheme.colorScheme.surfaceVariant,
            shape = RoundedCornerShape(16.dp)
        ) {
            Text(
                text = msg.text,
                modifier = Modifier.padding(12.dp),
                color = if (isMine) MaterialTheme.colorScheme.onPrimary
                        else MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}
```

### Task 2 (2h): Modifier order + layouts

Experiment: xây 1 card với avatar + title + subtitle + trailing icon. Dùng Row + Column + Box. Note:
- `.padding(16.dp).background(Color.Red)` → padding TRƯỚC, nên background KHÔNG cover padding
- `.background(Color.Red).padding(16.dp)` → background TRƯỚC, cover toàn phần + padding bên trong

### Task 3 (1h): Material 3 theming + Preview

Setup `MyAppTheme` với dynamic color + dark mode. Test trên API 31 (dynamic color có) và API 29 (không có).

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. `remember` vs `rememberSaveable` — khác gì? Khi nào dùng cái nào?
2. `LaunchedEffect(Unit)` vs `LaunchedEffect(key)` — key đổi khi nào?
3. Code sau có bug gì?
   ```kotlin
   @Composable
   fun MyScreen(viewModel: ChatViewModel) {
       val uiState by viewModel.uiState.collectAsState()  // ❌
       ...
   }
   ```
   Hint: dùng `collectAsStateWithLifecycle` để không waste resource khi app ở background.
4. Dưới **strong-skipping mode** (default Kotlin 2.0.20+), `@Immutable` / `@Stable` còn ý nghĩa gì? Khi nào vẫn cần?
5. Modifier order: `.padding(16.dp).background(Red)` vs `.background(Red).padding(16.dp)` — khác gì về render?
6. State hoisting — benefit vs khi nào tránh?
7. `rememberUpdatedState` giải quyết vấn đề gì? Code ví dụ.
8. `derivedStateOf` — khi nào dùng? Trường hợp nào thay bằng `remember { ... }` là đủ?

## ✅ Checkpoint cuối ngày 06a

- [ ] Chat screen chạy, scroll hợp lý (không steal scroll)
- [ ] Preview hiển thị dark/light
- [ ] Dynamic color hoạt động trên Android 12+
- [ ] Trả lời 7/8 câu không nhìn docs

**Nếu < 5/8:** quay lại section 1-3 trước khi sang 06b.

## 🔗 Resources

- [Compose Pathway (official)](https://developer.android.com/courses/pathways/compose)
- [Compose Basics Codelab](https://developer.android.com/codelabs/jetpack-compose-basics)
- [State and Jetpack Compose](https://developer.android.com/develop/ui/compose/state)
- [Side-effects guide](https://developer.android.com/develop/ui/compose/side-effects)
- [Compose stability explained](https://developer.android.com/develop/ui/compose/performance/stability)
- [Thinking in Compose](https://developer.android.com/develop/ui/compose/mental-model)
- [Jetpack Compose samples](https://github.com/android/compose-samples)

---

## 📝 Interview questions về chủ đề này

- [Jetpack Compose — 05-compose.md](../references/interview-questions/05-compose.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
