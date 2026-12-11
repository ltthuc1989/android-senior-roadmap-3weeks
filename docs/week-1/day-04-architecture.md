# Day 04 — Architecture (MVVM / MVI / Clean)

> **Thời lượng:** 10h | **Mục tiêu:** Nắm vững Clean Architecture ở scale lớn, đủ để design + reason về Grab's architecture.

## 🎯 Mục tiêu học được

- Phân biệt MVVM, MVI, MVP
- Clean Architecture 3 layer: domain / data / presentation
- Use Case pattern khi nào cần
- Dependency Inversion Principle (DIP) qua Hilt
- Data flow: UI → ViewModel → UseCase → Repository → DataSource

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| MVP với View + Presenter | ❌ Legacy, MVVM dominant |
| ViewModel + LiveData | ViewModel + **StateFlow/UiState sealed** |
| Repository return `LiveData` | Repository return `Flow` / `suspend` |
| Dagger-Android | ❌ Deprecated → **Hilt** |
| `koinApplication` | Vẫn phổ biến nếu không dùng Hilt |
| `UiState` single class | Sealed interface với Loading/Success/Error |
| MVI với Redux-style | Không boilerplate nữa — plain Flow + reducer |

## 📚 Lý thuyết (07:00–10:00)

### 1. MVVM vs MVI vs Clean (60p)

**MVVM:**
```
View ←→ ViewModel ←→ Model (Repo)
```
- View observe ViewModel state
- ViewModel expose StateFlow
- Tốt cho most Android apps

**MVI (Model-View-Intent):**
```
Intent → Reducer → State → View → Intent
```
- Unidirectional data flow
- Single state object
- Tốt cho complex screens với nhiều user actions

**Clean Architecture:**
```
┌────────────────┐
│ Presentation   │ ← ViewModel, UI
├────────────────┤
│ Domain         │ ← Use Case, Entity (pure Kotlin, no Android)
├────────────────┤
│ Data           │ ← Repository impl, DataSource
└────────────────┘
```

**Dependency rule:** inner layer không biết outer layer. Data depend on Domain (via interface).

### 2. Use Case (30p)

Khi nào dùng:
- Logic share giữa nhiều ViewModel
- Combine nhiều Repository
- Test unit level dễ hơn

Khi không cần:
- Simple CRUD → ViewModel gọi Repository thẳng
- Tránh over-engineering

```kotlin
// Use case khi combine
class GetChatOverviewUseCase @Inject constructor(
    private val chatRepo: ChatRepository,
    private val userRepo: UserRepository,
    private val presenceRepo: PresenceRepository
) {
    operator fun invoke(userId: String): Flow<ChatOverview> = combine(
        chatRepo.observeConversations(userId),
        presenceRepo.observePresence(userId),
    ) { convos, presence ->
        ChatOverview(convos, presence)
    }
}
```

### 3. Sealed UiState (30p)
```kotlin
sealed interface ChatUiState {
    data object Loading : ChatUiState
    data class Success(val messages: List<Message>) : ChatUiState
    data class Error(val throwable: Throwable) : ChatUiState
    data object Empty : ChatUiState
}
```

### 4. Grab's architecture (research) (60p)
- Đọc [Grab Engineering blog](https://engineering.grab.com) — tìm bài về mobile
- Grab dùng: Kotlin + Coroutines + Clean + Multi-module + gRPC
- Super-app architecture: 1 host app + N module features
- MVI pattern phổ biến cho screens phức tạp

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (3h): Chat screen with Clean Arch

```
feature/chat/
├── domain/
│   ├── Message.kt
│   ├── Conversation.kt
│   ├── ChatRepository.kt (interface)
│   └── usecase/
│       ├── GetConversationsUseCase.kt
│       ├── SendMessageUseCase.kt
│       └── MarkAsReadUseCase.kt
├── data/
│   ├── ChatRepositoryImpl.kt
│   ├── remote/
│   │   ├── ChatApi.kt
│   │   └── ChatApiDto.kt
│   ├── local/
│   │   ├── MessageDao.kt
│   │   └── MessageEntity.kt
│   └── mapper/
│       └── MessageMapper.kt
└── presentation/
    ├── ChatViewModel.kt
    ├── ChatUiState.kt
    └── ChatScreen.kt (Compose)
```

```kotlin
// domain
data class Message(val id: String, val text: String, val sender: String, val ts: Long)

interface ChatRepository {
    fun observeConversations(userId: String): Flow<List<Conversation>>
    suspend fun send(message: Message): Result<Unit>
    suspend fun markAsRead(conversationId: String)
}

// data
class ChatRepositoryImpl @Inject constructor(
    private val api: ChatApi,
    private val dao: MessageDao,
    private val mapper: MessageMapper,
) : ChatRepository {
    override fun observeConversations(userId: String): Flow<List<Conversation>> =
        dao.observe(userId).map { entities -> entities.map(mapper::toDomain) }

    override suspend fun send(message: Message): Result<Unit> = runCatching {
        val dto = mapper.toDto(message)
        api.send(dto)
        dao.insert(mapper.toEntity(message))
    }

    override suspend fun markAsRead(conversationId: String) {
        dao.markRead(conversationId)
        api.markRead(conversationId)
    }
}

// presentation
@HiltViewModel
class ChatViewModel @Inject constructor(
    private val getConvos: GetConversationsUseCase,
    private val sendMessage: SendMessageUseCase,
    savedState: SavedStateHandle,
) : ViewModel() {
    private val userId: String = savedState["userId"]!!

    val uiState: StateFlow<ChatUiState> = getConvos(userId)
        .map { ChatUiState.Success(it) as ChatUiState }
        .catch { emit(ChatUiState.Error(it)) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ChatUiState.Loading)

    fun send(text: String) {
        viewModelScope.launch {
            sendMessage(Message(UUID.randomUUID().toString(), text, userId, System.currentTimeMillis()))
        }
    }
}
```

### Task 2 (2h): Hilt setup
```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class ChatModule {
    @Binds
    abstract fun bindRepo(impl: ChatRepositoryImpl): ChatRepository
}

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides @Singleton
    fun provideRetrofit(okHttp: OkHttpClient): Retrofit = Retrofit.Builder()
        .baseUrl("https://api.grab.com/")
        .client(okHttp)
        .addConverterFactory(MoshiConverterFactory.create())
        .build()

    @Provides
    fun provideChatApi(retrofit: Retrofit): ChatApi = retrofit.create()
}
```

### Task 3 (1h): Diagram ra giấy
Vẽ architecture flow:
- UI event → ViewModel action
- ViewModel call UseCase
- UseCase call Repository
- Repository decide local vs remote
- Data flow back up as Flow

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. Vì sao domain layer không biết Android? Benefit?
2. Khi nào UseCase là overkill?
3. Sealed interface UiState vs single data class `UiState(loading, data, error)` — pros/cons?
4. Dependency Inversion: Repository interface ở domain, impl ở data — tại sao không đổi chỗ?
5. MVVM vs MVI — Grab dùng cái nào cho screen chat? Vì sao?
6. Mapper DTO → Entity → Domain — tại sao 3 model khác nhau không phải 1?
7. `@HiltViewModel` + `SavedStateHandle` tự inject — cơ chế hoạt động?
8. Vẽ Clean Arch cho màn "Grab home with live driver location" — 5 phút.

## ✅ Checkpoint cuối ngày

- [ ] Task 1 chạy end-to-end
- [ ] Vẽ được dependency diagram
- [ ] Giải thích 7/8 câu

## 🔗 Resources

- [Guide to app architecture — Google](https://developer.android.com/topic/architecture)
- [Now in Android repo](https://github.com/android/nowinandroid)
- [Hilt guide](https://developer.android.com/training/dependency-injection/hilt-android)
- [Clean Architecture — Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Grab Engineering blog](https://engineering.grab.com)

---

## 📝 Interview questions về chủ đề này

- [Architecture — 04-architecture.md](../references/interview-questions/04-architecture.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
