# Code Review Rounds — 3 PR Mocks

Senior Android pv thường có 1 round "review this PR, find issues, prioritize". 3 PR giả lập dưới đây mỗi PR có **≥5 bug thật** + red herrings + grading rubric.

← [Back to index](README.md)

---

> **Cách luyện:** Mở timer 30 phút. Đọc diff. Viết comment như trong GitHub PR review (severity + file:line + why + suggested fix). Sau 30 phút so với "Issues candidate SHOULD find". Tự chấm theo rubric.

---

## PR 1 — Offline-first message queue (Room + WorkManager)

**Author claim:** "Adds offline-first chat message queue. Messages persist to Room, upload via WorkManager when network returns."
**Time budget:** 30 min
**Difficulty:** ⭐⭐⭐

### The diff

```kotlin
// File: data/MessageRepository.kt (NEW)
@Entity(tableName = "messages")
data class MessageEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val conversationId: String,
    val body: String,
    val status: String,  // "pending" | "sent" | "failed"
    val createdAt: Long
)

@Dao
interface MessageDao {
    @Query("SELECT * FROM messages WHERE status = 'pending'")
    suspend fun pendingMessages(): List<MessageEntity>

    @Insert
    suspend fun insert(m: MessageEntity): Long

    @Query("UPDATE messages SET status = :status WHERE id = :id")
    suspend fun updateStatus(id: Long, status: String)

    @RawQuery
    fun searchRaw(query: SupportSQLiteQuery): List<MessageEntity>
}

class MessageRepository(
    private val db: AppDatabase,
    private val api: ChatApi,
    context: Context
) {
    private val workManager = WorkManager.getInstance(context)

    init {
        // Load pending messages on startup
        val pending = runBlocking { db.messageDao().pendingMessages() }
        pending.forEach { enqueueUpload(it.id) }
    }

    suspend fun send(conversationId: String, body: String) {
        val entity = MessageEntity(
            conversationId = conversationId,
            body = body,
            status = "pending",
            createdAt = System.currentTimeMillis()
        )
        val id = db.messageDao().insert(entity)
        enqueueUpload(id)
    }

    private fun enqueueUpload(messageId: Long) {
        val constraints = Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .build()
        val work = OneTimeWorkRequestBuilder<UploadWorker>()
            .setInputData(workDataOf("messageId" to messageId))
            .setConstraints(constraints)
            .build()
        workManager.enqueue(work)
    }

    fun search(query: String): List<MessageEntity> {
        val raw = SimpleSQLiteQuery("SELECT * FROM messages WHERE body LIKE '%$query%'")
        return db.messageDao().searchRaw(raw)
    }
}

class UploadWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result {
        val id = inputData.getLong("messageId", -1L)
        val entity = db.messageDao().getById(id) ?: return Result.failure()
        return try {
            api.send(entity.conversationId, entity.body)
            db.messageDao().updateStatus(id, "sent")
            Result.success()
        } catch (e: Exception) {
            Result.retry()
        }
    }
}
```

### ✅ Issues candidate SHOULD find (≥5)

1. **[Severity: BUG — Idempotency]** `MessageRepository.send` — missing `clientMessageId` (UUID generated client-side). If WorkManager retries after partial send, backend may create duplicate messages. **Fix:** add `clientMessageId: String = UUID.randomUUID().toString()` to entity; server dedups on it. This is textbook Grab Message Center semantics — see [engineering.grab.com/message-center](https://engineering.grab.com/message-center).

2. **[Severity: BUG — Main thread block]** `init { val pending = runBlocking { ... } }` — `runBlocking` on repository init blocks the thread. If repo is injected in `Application.onCreate`, that's the main thread → ANR risk. **Fix:** launch in `applicationScope.launch { ... }` or defer until first repo call.

3. **[Severity: SECURITY — SQL injection]** `search` concatenates user input into raw SQL: `"...LIKE '%$query%'"`. If `query = "' OR 1=1 --"`, SQL injection. **Fix:** use parameterized `SimpleSQLiteQuery("...LIKE ?", arrayOf("%$query%"))` or Room's typed `@Query`.

4. **[Severity: PERF — Missing index]** No `@ColumnInfo(index = true)` on `status` or `conversationId`. The `WHERE status = 'pending'` query does full table scan. On 10K+ messages (likely for active chat users), this is slow. **Fix:** `@Entity(tableName = "messages", indices = [Index("status"), Index("conversationId")])`.

5. **[Severity: BUG — Retry policy]** `Result.retry()` with no backoff policy on `OneTimeWorkRequestBuilder`. Default is 30s linear → can hammer server. **Fix:** `.setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 15, TimeUnit.SECONDS)`. Also no retry cap — infinite retries on permanent failure. Classify error: 4xx → `Result.failure()`, 5xx → `Result.retry()`.

6. **[Severity: BUG — Race condition]** Two concurrent `send()` for same conversation can insert out of order (Room generates auto-increment ID, but WorkManager queues independently). If Worker A finishes second despite starting first, server receives out-of-order messages. **Fix:** per-conversation `ExistingWorkPolicy.APPEND` with a conversation-scoped unique work name.

7. **[Severity: STYLE/BUG — Enum as String]** `status: String` with magic strings `"pending"`, `"sent"`, `"failed"`. Typos silently pass compile. **Fix:** sealed class or enum with Room TypeConverter.

8. **[Severity: BUG — Worker DI]** `UploadWorker` uses `db` and `api` fields that aren't shown being injected. If injected via WorkerFactory, OK; if via `Hilt @HiltWorker`, OK; if via field property access, likely broken. (Interviewer hint: ask candidate to point out invisible dependency wiring.)

### 🪤 Red herrings (look wrong but fine)

- `autoGenerate = true` on Long PK is standard Room.
- `runBlocking` inside a Worker's `doWork` would be bad, but `doWork` is already `suspend`.
- `Result.failure()` from worker on null entity is correct — no infinite loop.

### 📊 Grading rubric

| Found | Signal |
|-------|--------|
| 5-6 real issues + mentions Grab Message Center idempotency precedent | ⭐ Senior+ |
| 3-4 real issues + severity classification | ✅ Mid-senior |
| ≤2 or many red-herring complaints | ❌ Fail |

---

## PR 2 — Compose list screen with pagination

**Author claim:** "New Compose screen showing paginated conversation list. Uses Paging 3 + Flow."
**Time budget:** 30 min
**Difficulty:** ⭐⭐

### The diff

```kotlin
// File: ui/conversations/ConversationListScreen.kt (NEW)
@Composable
fun ConversationListScreen(viewModel: ConversationListViewModel) {
    val conversations = viewModel.conversations.collectAsLazyPagingItems()
    val query by viewModel.query.collectAsState()

    LaunchedEffect(Unit) {
        viewModel.loadInitial()
    }

    Column {
        OutlinedTextField(
            value = query,
            onValueChange = { viewModel.onQueryChange(it) },
            label = { Text("Search") }
        )

        LazyColumn {
            items(conversations.itemCount) { index ->
                val item = conversations[index]
                if (item != null) {
                    ConversationRow(
                        conversation = item,
                        onClick = { viewModel.openConversation(item.id) },
                        isUnread = item.unreadCount > 0
                    )
                }
            }
        }
    }
}

@Composable
fun ConversationRow(
    conversation: Conversation,
    onClick: () -> Unit,
    isUnread: Boolean
) {
    val formatter = DateTimeFormatter.ofPattern("HH:mm")
    val timeLabel = formatter.format(conversation.lastMessageAt)

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { onClick() }
            .padding(16.dp)
    ) {
        Text(conversation.name, modifier = Modifier.weight(1f))
        Text(timeLabel)
        if (isUnread) {
            Badge { Text("${conversation.unreadCount}") }
        }
    }
}

class ConversationListViewModel : ViewModel() {
    val query = MutableStateFlow("")
    val conversations: Flow<PagingData<Conversation>> = query
        .flatMapLatest { q ->
            Pager(PagingConfig(pageSize = 20)) { ConversationPagingSource(q) }.flow
        }

    fun onQueryChange(s: String) { query.value = s }
    fun loadInitial() { /* prefetch */ }
    fun openConversation(id: String) { /* nav */ }
}
```

### ✅ Issues candidate SHOULD find (≥5)

1. **[Severity: PERF — Recomposition]** `ConversationRow` creates `DateTimeFormatter` on every recomposition. Allocation hot in a list that scrolls fast. **Fix:** hoist formatter to top-level `val` or `remember { DateTimeFormatter.ofPattern("HH:mm") }`.

2. **[Severity: PERF — Unstable lambda]** `onClick = { viewModel.openConversation(item.id) }` creates a new lambda each recomposition → `ConversationRow` not skippable even if `conversation` is stable. **Fix:** extract to `remember(item.id) { { viewModel.openConversation(item.id) } }` OR lift to callback with keyed param.

3. **[Severity: BUG — LaunchedEffect key]** `LaunchedEffect(Unit) { viewModel.loadInitial() }` — fine for one-time init, BUT if `ConversationListScreen` is used in a nav backstack that recreates, this may fire again. More critical: `loadInitial()` is likely redundant since `Pager` auto-loads. Remove or key by `viewModel`.

4. **[Severity: PERF — Missing key]** `items(conversations.itemCount) { index -> ... }` uses index as key by default. On data reorder (new unread arrives), all items recompose. **Fix:** use the paging `items(items = conversations, key = { it.id })` overload.

5. **[Severity: PERF — Recomposition scope]** `isUnread` computed in parent, passed as param — fine. BUT `conversation.unreadCount` read happens outside `derivedStateOf`. For large lists with frequent updates, consider `derivedStateOf { conversation.unreadCount > 0 }` if `isUnread` is referenced in multiple leaves.

6. **[Severity: BUG — flatMapLatest without debounce]** Every keystroke in search triggers a new `Pager` → new PagingSource → new API call. On fast typing, this spams backend + cancels previous → flaky UX. **Fix:** `query.debounce(300).distinctUntilChanged().flatMapLatest { ... }`.

7. **[Severity: BUG — State hoisting]** `ConversationListScreen` takes full `viewModel` — hard to preview/test, and couples the Composable to ViewModel. **Fix:** hoist state: screen takes `conversations: LazyPagingItems`, `query: String`, `onQueryChange`, `onOpen` callbacks.

8. **[Severity: STYLE — Missing Modifier param]** `ConversationRow` and `ConversationListScreen` don't accept `Modifier` — breaks reuse convention.

### 🪤 Red herrings

- `collectAsLazyPagingItems()` is the correct Paging 3 Compose API.
- `MutableStateFlow` for search query is standard.
- `Pager { PagingSource }` is the right builder.

### 📊 Grading rubric

| Found | Signal |
|-------|--------|
| 6+ real + mentions Compose strong-skipping mode (Kotlin 2.x) | ⭐⭐ Senior+ (Compose depth) |
| 4-5 real, catches unstable lambda | ✅ Mid-senior |
| ≤3 or focuses only on style | ❌ Fail — missing core Compose perf knowledge |

---

## PR 3 — OkHttp auth interceptor + refresh token

**Author claim:** "Adds auth interceptor that attaches bearer token and refreshes on 401."
**Time budget:** 30 min
**Difficulty:** ⭐⭐⭐

### The diff

```kotlin
// File: net/AuthInterceptor.kt (NEW)
class AuthInterceptor(
    private val tokenStore: TokenStore,
    private val authApi: AuthApi
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val token = tokenStore.getToken()
        val req = chain.request().newBuilder()
            .addHeader("Authorization", "Bearer $token")
            .build()

        val response = chain.proceed(req)

        if (response.code == 401) {
            response.close()
            val newToken = runBlocking { authApi.refresh(tokenStore.getRefreshToken()) }
            tokenStore.setToken(newToken.accessToken)
            val retryReq = chain.request().newBuilder()
                .addHeader("Authorization", "Bearer ${newToken.accessToken}")
                .build()
            return chain.proceed(retryReq)
        }
        return response
    }
}

class TokenStore(private val prefs: SharedPreferences) {
    fun getToken(): String = prefs.getString("access_token", "") ?: ""
    fun setToken(t: String) { prefs.edit().putString("access_token", t).apply() }
    fun getRefreshToken(): String = prefs.getString("refresh_token", "") ?: ""
}

// OkHttp setup
val client = OkHttpClient.Builder()
    .addInterceptor(AuthInterceptor(tokenStore, authApi))
    .build()
```

### ✅ Issues candidate SHOULD find (≥5)

1. **[Severity: BUG — Race condition]** Two concurrent 401s → both call `authApi.refresh()` → one refresh wins, the other invalidates it immediately (refresh tokens often single-use). Subsequent requests use dead token. **Fix:** `Mutex` around refresh; inside lock, re-check token freshness (another thread may have refreshed).

2. **[Severity: SECURITY — Plaintext token]** `SharedPreferences` stores tokens in plaintext on disk. Any rooted device or ADB backup exposes them. **Fix:** `EncryptedSharedPreferences` or Android Keystore for the refresh token (highest sensitivity).

3. **[Severity: BUG — No retry cap]** If refresh returns new token that's also stale (edge case: clock skew, backend rotation), `chain.proceed(retryReq)` may return 401 again → but code returns that 401 without retry logic. Actually worse: no cap means other interceptors may loop. **Fix:** track attempt count on request tag; max 1 retry.

4. **[Severity: BUG — runBlocking on OkHttp dispatcher]** `runBlocking` blocks the OkHttp dispatcher thread. Under load, dispatcher pool saturates → requests queue up. **Fix:** use OkHttp's synchronous API or restructure as `Authenticator` which is OkHttp's designed hook for 401 refresh (doesn't need runBlocking + handles concurrency better).

5. **[Severity: BUG — Wrong primitive]** OkHttp has a dedicated [`Authenticator`](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-authenticator/) interface for exactly this. Using `Interceptor` for refresh is a known antipattern — Authenticator receives the response after 4xx + handles the retry contract. **Fix:** migrate to `authenticator(AuthAuthenticator(...))` on OkHttpClient builder.

6. **[Severity: BUG — Response leak]** `response.close()` is called, but if `chain.proceed(retryReq)` throws, the original response may still have unread body in some flows. Use `response.use { ... }` pattern.

7. **[Severity: PERF — Interceptor per request]** Every request creates a new auth header string. Fine for infrequent, but for 100 QPS reads per user, the allocation is noticeable. Not critical; style nit.

8. **[Severity: BUG — Null refresh token]** `getRefreshToken()` returns "" if missing. Passing "" to `authApi.refresh()` almost certainly gets a 4xx → attacker-controlled flow? More importantly, the user should be logged out and redirected to login, not silently fail. **Fix:** check `isNullOrEmpty`, broadcast logout event.

9. **[Severity: BUG — Logging risk]** Any request logger (added elsewhere in OkHttpClient) will capture the `Authorization` header including the refreshed token. Mitigate at logger level: redact `Authorization` header in production builds.

### 🪤 Red herrings

- Order of `addInterceptor` matters: putting auth AFTER a logging interceptor leaks tokens. Shown here is one builder call — context-dependent.
- `apply()` on SharedPreferences is async, correct for non-critical writes.
- `response.code == 401` — standard; prefer `HttpURLConnection.HTTP_UNAUTHORIZED` constant for style.

### 📊 Grading rubric

| Found | Signal |
|-------|--------|
| 6+ real + knows OkHttp `Authenticator` is the right primitive | ⭐⭐⭐ Senior+ (networking depth) |
| 4-5 real + catches race + plaintext token | ✅ Mid-senior |
| ≤3 or misses the Mutex race | ❌ Fail — classic prod bug waiting to happen |

---

## 📈 How to self-score across all 3 PRs

| Pattern | Signal |
|---------|--------|
| Finds 14+ issues total across 3 PRs, catches ≥1 "right primitive" miss (Authenticator, Pager key, Grab idempotency) | ⭐⭐ Strong senior |
| Finds 10-13 issues, correctly severity-tags | ✅ Acceptable senior |
| Finds <10 or focuses on style over correctness | ❌ Below bar |

**Key skill senior demonstrates:** not "finding every bug" but **ranking by severity** and **naming the right primitive/pattern the author should have used**. Interviewers care more about "you know the Authenticator exists" than "you spotted the missing TypeConverter".

← [Back to index](README.md)
