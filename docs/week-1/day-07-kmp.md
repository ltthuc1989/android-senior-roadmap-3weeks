# Day 07 — KMP + Compose Multiplatform

> **Thời lượng:** 10h | **Mục tiêu:** Hiểu KMP đủ để nói chuyện trong pv MoMo + nhận biết khi Grab mention.

## 🎯 Mục tiêu học được

- `expect`/`actual` mechanism
- Source sets: `commonMain`, `androidMain`, `iosMain`
- Share: data layer, business logic, (và UI với CMP)
- Khi KMP không worth

## 🆕 What's new 2024-2026

| Khái niệm | Trạng thái |
|-----------|-----------|
| KMP | **Stable** từ 2023, production ready |
| Compose Multiplatform iOS | **Stable** 2024 |
| Ktor | Networking chính cho KMP |
| SQLDelight | DB cho KMP |
| Koin | DI phổ biến cho KMP (vs Hilt Android-only) |
| Kotlin/Native memory model | Mới (concurrent GC từ 1.7.20) |

## 📚 Lý thuyết (07:00–10:00)

### 1. KMP overview (60p)
- KMP = Kotlin **Multiplatform** — share Kotlin code giữa Android, iOS, Desktop, Web, JVM
- **Không** share UI mặc định (dùng Compose Multiplatform nếu muốn)
- iOS compile qua Kotlin/Native → `.framework`
- Android compile qua Kotlin/JVM → `.aar`

### 2. expect/actual (45p)
```kotlin
// commonMain
expect class Platform() {
    val name: String
}

// androidMain
actual class Platform actual constructor() {
    actual val name: String = "Android ${Build.VERSION.SDK_INT}"
}

// iosMain
actual class Platform actual constructor() {
    actual val name: String = UIDevice.currentDevice.systemName
}
```

### 3. Source set hierarchy (45p)
```
commonMain
├── androidMain
├── iosMain (common for iosArm64, iosX64, iosSimulatorArm64)
│   ├── iosArm64Main
│   ├── iosX64Main
│   └── iosSimulatorArm64Main
└── jvmMain (optional)
```

### 4. Networking với Ktor (30p)
```kotlin
// commonMain
class ChatApi(private val client: HttpClient) {
    suspend fun fetchMessages(convId: String): List<MessageDto> =
        client.get("$BASE_URL/chat/$convId/messages").body()
}

// androidMain + iosMain: provide HttpClient with platform engine
expect fun provideHttpClient(): HttpClient
```

### 5. Compose Multiplatform (30p)
```kotlin
// commonMain/composeApp
@Composable
fun App() {
    MaterialTheme {
        Text("Hello from CMP")
    }
}

// androidMain: wrap in Activity
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { App() }
    }
}

// iosMain: ComposeUIViewController
fun MainViewController() = ComposeUIViewController { App() }
```

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (3h): Create KMP project
1. Dùng [KMP Wizard](https://kmp.jetbrains.com/) → generate shared module
2. Add Android + iOS targets
3. Build cho cả 2 platforms

### Task 2 (3h): Share business logic
```kotlin
// commonMain
class ChatRepository(private val api: ChatApi) {
    suspend fun fetchMessages(convId: String): List<Message> {
        return api.fetchMessages(convId).map { it.toDomain() }
    }
}

// Android uses it directly
class ChatViewModel : ViewModel() {
    private val repo = ChatRepository(api)
    // ...
}

// iOS calls via Objective-C interop
// Kotlin.ChatRepository().fetchMessages(convId: id) { ... }
```

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. KMP vs Flutter vs React Native — khác gì về approach?
2. Khi nào KMP không worth?
   - Hint: team không có iOS dev, UI quá platform-specific, legacy codebase lớn
3. `expect`/`actual` khác default implementation trong interface?
4. Ktor vs Retrofit — Ktor có advantage nào trong KMP?
5. Compose Multiplatform iOS — stable chưa? Limit gì?
6. Memory leak trong Kotlin/Native khác JVM?

## ✅ Checkpoint cuối ngày

- [ ] KMP project build cho Android + iOS
- [ ] Shared `ChatRepository` gọi từ cả 2 side
- [ ] Trả lời được "khi nào KMP worth, khi nào không"

## 🔗 Resources

- [Kotlin Multiplatform docs](https://kotlinlang.org/docs/multiplatform.html)
- [KMP Wizard](https://kmp.jetbrains.com/)
- [Compose Multiplatform](https://www.jetbrains.com/compose-multiplatform/)
- [Ktor](https://ktor.io/)
- [SQLDelight](https://cashapp.github.io/sqldelight/)
- [KMP samples](https://github.com/Kotlin/kmp-production-sample)
