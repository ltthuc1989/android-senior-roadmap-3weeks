# Day 11 — Testing

> **Thời lượng:** 10h | **Mục tiêu:** Unit + UI + Integration test với modern stack.

## 🎯 Mục tiêu

- Unit test ViewModel với coroutines-test + Turbine
- Compose test + semantics
- Hilt test setup
- Mock với MockK
- Macrobenchmark intro (sâu ở Day 12)

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| Mockito-Kotlin | ✅ Vẫn OK, nhưng **MockK** native Kotlin, mock suspend/final tốt hơn |
| `runBlockingTest` | ❌ Deprecated → **`runTest`** |
| Compose test | Semantic tree, `onNodeWithTag` |
| Espresso | Legacy View testing, Compose prefer |
| JUnit 4 | Vẫn dominant, JUnit 5 slow adoption Android |
| Robolectric | `@Config(sdk=[34])` for latest API |

## 📚 Lý thuyết (07:00–10:00)

### 1. Testing pyramid (30p)
```
      /\
     /UI\         <- e2e, few, slow
    /----\
   /Integ \      <- medium
  /--------\
 /   Unit   \    <- many, fast
/____________\
```

- Unit: ViewModel, UseCase, Repository
- Integration: DB + Repository, API + Interceptor
- UI: Compose screens, navigation

### 2. Test ViewModel với coroutines (45p)
```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class ChatViewModelTest {
    @get:Rule val mainDispatcherRule = MainDispatcherRule()

    private val repo: ChatRepository = mockk()
    private lateinit var vm: ChatViewModel

    @Before
    fun setup() {
        every { repo.observeMessages("c1") } returns flowOf(listOf(message("1"), message("2")))
        vm = ChatViewModel(repo, SavedStateHandle(mapOf("convId" to "c1")))
    }

    @Test
    fun `emit loading then success`() = runTest {
        vm.uiState.test {
            assertEquals(ChatUiState.Loading, awaitItem())
            val success = awaitItem() as ChatUiState.Success
            assertEquals(2, success.messages.size)
        }
    }
}

// MainDispatcherRule sets Dispatchers.Main for test
class MainDispatcherRule(
    private val dispatcher: TestDispatcher = UnconfinedTestDispatcher()
) : TestWatcher() {
    override fun starting(description: Description) { Dispatchers.setMain(dispatcher) }
    override fun finished(description: Description) { Dispatchers.resetMain() }
}
```

### 3. MockK (30p)
```kotlin
// Setup
val api = mockk<ChatApi>()
coEvery { api.getMessages("c1") } returns listOf(dto("1"))
coEvery { api.send(any()) } throws IOException()

// Verify
coVerify(exactly = 1) { api.getMessages("c1") }
coVerify { api.send(match { it.text == "hi" }) }

// Relaxed mock — không care return
val dao = mockk<MessageDao>(relaxed = true)

// Spy
val realRepo = spyk(ChatRepositoryImpl(api, dao))
```

### 4. Compose test (45p)
```kotlin
@get:Rule val composeRule = createComposeRule()

@Test
fun `displays messages list`() {
    composeRule.setContent {
        MyAppTheme {
            MessageList(messages = persistentListOf(message("hello")))
        }
    }

    composeRule.onNodeWithText("hello").assertIsDisplayed()
}

@Test
fun `clicks send button`() {
    var sentText = ""
    composeRule.setContent {
        MessageInput(value = "hi", onValueChange = {}, onSend = { sentText = "hi" })
    }

    composeRule.onNodeWithContentDescription("Send").performClick()
    assertEquals("hi", sentText)
}

// Modifier.testTag("send")
composeRule.onNodeWithTag("send").performClick()

// Semantic assertions
composeRule.onNode(hasText("Loading") and hasRole(Role.ProgressBar)).assertExists()
```

### 5. Hilt test (30p)
```kotlin
@HiltAndroidTest
@UninstallModules(NetworkModule::class)
class ChatRepositoryTest {
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)

    @BindValue @JvmField
    val fakeApi: ChatApi = FakeChatApi()

    @Inject lateinit var repo: ChatRepository

    @Before fun setup() { hiltRule.inject() }

    @Test
    fun test() { ... }
}

// Custom test application
@CustomTestApplication(HiltTestApplication::class)
interface MyTestApp
```

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): Unit test ChatViewModel
- 3 state transitions: Loading → Success → Error
- Test retry logic
- Verify coroutine cancellation

### Task 2 (2h): Compose screen test
- Chat screen 3 states
- Interaction: type + send
- Scroll to bottom when new message

### Task 3 (2h): Hilt integration test
- Fake API + real Repository
- Insert → fetch → verify
- Test on Robolectric for speed

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. `runTest` vs `runBlocking` — khác gì?
2. `UnconfinedTestDispatcher` vs `StandardTestDispatcher` — khi nào mỗi cái?
3. MockK `coEvery` vs `every` — khác gì?
4. Compose `onRoot().printToLog("TAG")` — dùng khi nào?
5. `@BindValue` trong Hilt test — mục đích?
6. Flaky test async — cách debug?
7. Test coverage mục tiêu — 80%? 100%? Trade-off?
8. Snapshot testing (Paparazzi) — khi nào worth?

## ✅ Checkpoint

- [ ] 3 ViewModel tests pass
- [ ] 2 Compose tests pass
- [ ] 1 Hilt integration test pass

## 🔗 Resources

- [Testing codelab](https://developer.android.com/codelabs/advanced-android-kotlin-training-testing-basics)
- [MockK](https://mockk.io/)
- [Turbine](https://github.com/cashapp/turbine)
- [Compose testing](https://developer.android.com/develop/ui/compose/testing)
- [Paparazzi (screenshot test)](https://github.com/cashapp/paparazzi)
