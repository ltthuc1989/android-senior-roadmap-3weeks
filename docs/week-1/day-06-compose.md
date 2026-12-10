# Day 06 — Jetpack Compose DEEP ⚠️ CRITICAL

> **Thời lượng:** 10h (có thể kéo 2 ngày nếu cần) | **Mục tiêu:** Từ ZERO Compose → đủ pv senior.
> ⚠️ Đây là ngày quan trọng NHẤT trong roadmap vì bạn chưa có Compose production experience.

## 🎯 Mục tiêu học được

- Viết được 1 production-quality chat screen bằng Compose
- Hiểu recomposition: skippable, restartable, stable
- Side effects: `LaunchedEffect`, `DisposableEffect`, `rememberUpdatedState`, `produceState`
- State hoisting + unidirectional data flow
- Navigation-Compose + Hilt-Compose integration
- Material 3 theming
- Compose test rule

## 🆕 What's new 2024-2026 (tất cả new với bạn)

| Khái niệm | Bạn cần biết |
|-----------|--------------|
| `@Composable` function | Core unit UI |
| `remember` + `rememberSaveable` | Local state |
| `MutableState` + `mutableStateOf` | Observable state |
| `State<T>` auto-subscribe recomposition | |
| `collectAsStateWithLifecycle` | **Replacement cho `collectAsState()`** — respect lifecycle |
| `@Stable` / `@Immutable` | Skippable recomposition |
| Compose Compiler metrics | Debug recomposition |
| Material 3 `MaterialTheme` | Dynamic color Android 12+ |
| Navigation-Compose type-safe routes | Kotlin 2.0+ |
| Compose Multiplatform | Share UI iOS/Desktop/Web |
| Modifier order matters | `.padding().background()` ≠ `.background().padding()` |

## 📚 Lý thuyết (07:00–10:00)

### 1. Basics (60p)
Đọc + code theo [Compose Basics Codelab](https://developer.android.com/codelabs/jetpack-compose-basics):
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

### 2. State management (60p)

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }  // local, lost on config
    // var count by rememberSaveable { mutableStateOf(0) }  // survive rotation

    Button(onClick = { count++ }) { Text("Count: $count") }
}
```

**State hoisting pattern:**
```kotlin
// ❌ Low: state trapped inside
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

### 3. Side effects (45p)

| Side effect | Khi nào |
|-------------|---------|
| `LaunchedEffect(key)` | Suspend work gắn với composable lifetime, re-run khi key đổi |
| `DisposableEffect(key)` | Setup/cleanup non-suspend resource |
| `rememberUpdatedState` | Capture latest value trong long-lived effect |
| `SideEffect` | Publish Compose state → non-Compose code mỗi recomposition |
| `produceState` | Convert non-state → State |
| `derivedStateOf` | Expensive computed state |
| `snapshotFlow` | Compose State → Flow |

```kotlin
// LaunchedEffect: run suspend when composable enters composition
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

// rememberUpdatedState: solve stale closure in long-lived effect
@Composable
fun Timer(onFinish: () -> Unit) {
    val currentOnFinish by rememberUpdatedState(onFinish)
    LaunchedEffect(Unit) {
        delay(10_000)
        currentOnFinish()  // always latest
    }
}

// derivedStateOf: expensive compute only when deps change meaningfully
@Composable
fun TaskList(tasks: List<Task>) {
    val completedCount by remember {
        derivedStateOf { tasks.count { it.isDone } }
    }
    Text("Done: $completedCount")
}
```

### 4. Recomposition (60p) ⚠️ Ask trong pv

**Rules:**
- Composable chạy lại khi state nó đọc thay đổi
- **Skippable:** nếu tất cả params `@Stable`, Compose skip nếu params không đổi
- **Restartable:** có thể restart độc lập
- **Unstable types:** `List<T>`, `Map<T>` (unless `ImmutableList`), lambda capture var
- Dùng `kotlinx.collections.immutable` cho stable collections

```kotlin
// ❌ List<Message> là unstable → parent recompose luôn recompose child
@Composable
fun MessageList(messages: List<Message>) { ... }

// ✅ Use ImmutableList
@Composable
fun MessageList(messages: ImmutableList<Message>) { ... }

// ✅ Or wrap in @Immutable data class
@Immutable
data class MessagesUiState(val messages: List<Message>)

// Key in LazyColumn
LazyColumn {
    items(messages, key = { it.id }) { msg ->
        MessageItem(msg)
    }
}
```

### 5. Material 3 (30p)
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
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> darkColorScheme()
        else -> lightColorScheme()
    }
    MaterialTheme(colorScheme = colorScheme, typography = Typography, content = content)
}
```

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
                messages = state.messages.toImmutableList(),
                modifier = Modifier.padding(padding)
            )
            is ChatUiState.Error -> ErrorView(state.throwable, Modifier.padding(padding))
            is ChatUiState.Empty -> EmptyView(Modifier.padding(padding))
        }
    }
}

@Composable
fun MessageList(
    messages: ImmutableList<Message>,
    modifier: Modifier = Modifier
) {
    val listState = rememberLazyListState()

    LaunchedEffect(messages.size) {
        if (messages.isNotEmpty()) listState.animateScrollToItem(messages.lastIndex)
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
            color = if (isMine) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.surfaceVariant,
            shape = RoundedCornerShape(16.dp)
        ) {
            Text(
                text = msg.text,
                modifier = Modifier.padding(12.dp),
                color = if (isMine) MaterialTheme.colorScheme.onPrimary else MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}
```

### Task 2 (1.5h): Navigation-Compose
```kotlin
@Composable
fun AppNav() {
    val navController = rememberNavController()
    NavHost(navController, startDestination = "conversations") {
        composable("conversations") {
            ConversationsScreen(onOpenChat = { id ->
                navController.navigate("chat/$id")
            })
        }
        composable(
            route = "chat/{id}",
            arguments = listOf(navArgument("id") { type = NavType.StringType })
        ) {
            ChatScreen()
        }
    }
}
```

### Task 3 (1.5h): Compose test
```kotlin
@get:Rule
val composeRule = createComposeRule()

@Test
fun `displays empty state when no messages`() {
    composeRule.setContent {
        MyAppTheme {
            ChatScreen(viewModel = fakeVmWith(ChatUiState.Empty))
        }
    }
    composeRule.onNodeWithText("No messages yet").assertIsDisplayed()
}

@Test
fun `sends message when button clicked`() {
    val vm = fakeVmWith(ChatUiState.Success(emptyList()))
    composeRule.setContent { ChatScreen(viewModel = vm) }

    composeRule.onNodeWithTag("input").performTextInput("hello")
    composeRule.onNodeWithTag("send").performClick()

    assertEquals(1, vm.sentMessages.size)
}
```

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. `remember` vs `rememberSaveable` — khác gì? Khi nào mỗi cái?
2. `LaunchedEffect(Unit)` vs `LaunchedEffect(key)` — khi nào key đổi?
3. Code sau có bug gì?
   ```kotlin
   @Composable
   fun MyScreen(viewModel: ChatViewModel) {
       val uiState by viewModel.uiState.collectAsState()  // ❌
       ...
   }
   ```
   Hint: dùng `collectAsStateWithLifecycle`.
4. `@Stable` vs `@Immutable` khác gì? Benefit?
5. Vì sao `List<Message>` làm recomposition kém? Fix bằng gì?
6. `derivedStateOf` dùng khi nào? Ví dụ cụ thể.
7. Compose Modifier `.padding(16.dp).background(Color.Red)` vs `.background(Color.Red).padding(16.dp)` — khác gì về rendering?
8. State hoisting — benefit vs khi nào không nên hoist?

## ✅ Checkpoint cuối ngày

- [ ] Chat screen chạy, animation scroll bottom OK
- [ ] Test Compose pass
- [ ] Dùng Layout Inspector check recomposition
- [ ] Trả lời 7/8 câu

**Nếu < 5/8:** dành thêm 1 ngày cho Compose, bỏ qua Day 7 KMP tạm thời.

## 🔗 Resources

- [Compose Pathway (official)](https://developer.android.com/courses/pathways/compose)
- [Compose Basics Codelab](https://developer.android.com/codelabs/jetpack-compose-basics)
- [State and Jetpack Compose](https://developer.android.com/develop/ui/compose/state)
- [Side-effects guide](https://developer.android.com/develop/ui/compose/side-effects)
- [Compose performance](https://developer.android.com/develop/ui/compose/performance)
- [Thinking in Compose](https://developer.android.com/develop/ui/compose/mental-model)
- [Zach Klippenstein — Opinionated Compose guide](https://proandroiddev.com/@zach-klippenstein)
- [Jetpack Compose samples](https://github.com/android/compose-samples)
