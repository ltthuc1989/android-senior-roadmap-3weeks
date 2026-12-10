# Day 09 — Realtime: WebSocket + gRPC + SSE

> **Thời lượng:** 10h | **Mục tiêu:** Master WebSocket cho Grab Chat — critical cho role Interactive Communications.

## 🎯 Mục tiêu

- WebSocket với OkHttp + Scarlet
- Reconnect strategy (exponential backoff)
- Message delivery guarantee (at-least-once)
- gRPC streaming (bidi, server, client)
- Server-Sent Events (SSE) use case

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| OkHttp WebSocket raw | Vẫn OK, dùng với `callbackFlow` |
| Scarlet (Tinder) | Vẫn maintained, nice DSL |
| RSocket | Enterprise, Grab/Google dùng |
| gRPC-Kotlin | Native suspend support stable |

## 📚 Lý thuyết (07:00–10:00)

### 1. WebSocket basics (45p)
- TCP full-duplex over HTTP upgrade
- Frame types: TEXT, BINARY, PING/PONG, CLOSE
- Keep-alive: PING/PONG mỗi 30s
- Max message size (default 1MB OkHttp)

### 2. OkHttp WebSocket (45p)
```kotlin
class ChatWebSocket @Inject constructor(
    private val client: OkHttpClient,
    private val tokenStore: TokenStore,
) {
    private var webSocket: WebSocket? = null
    private val _messages = MutableSharedFlow<Message>(extraBufferCapacity = 100)
    val messages: SharedFlow<Message> = _messages.asSharedFlow()

    private val _connectionState = MutableStateFlow<ConnectionState>(ConnectionState.Disconnected)
    val connectionState: StateFlow<ConnectionState> = _connectionState

    fun connect() {
        val request = Request.Builder()
            .url("wss://api.grab.com/chat")
            .header("Authorization", "Bearer ${tokenStore.accessToken}")
            .build()
        webSocket = client.newWebSocket(request, listener)
    }

    private val listener = object : WebSocketListener() {
        override fun onOpen(ws: WebSocket, response: Response) {
            _connectionState.value = ConnectionState.Connected
        }

        override fun onMessage(ws: WebSocket, text: String) {
            val msg = json.decodeFromString<Message>(text)
            _messages.tryEmit(msg)
        }

        override fun onClosed(ws: WebSocket, code: Int, reason: String) {
            _connectionState.value = ConnectionState.Disconnected
        }

        override fun onFailure(ws: WebSocket, t: Throwable, r: Response?) {
            _connectionState.value = ConnectionState.Error(t)
        }
    }

    fun send(message: Message): Boolean {
        return webSocket?.send(json.encodeToString(message)) ?: false
    }

    fun disconnect() {
        webSocket?.close(1000, "Normal")
        webSocket = null
    }
}
```

### 3. Reconnect strategy — state machine với jitter (45p) ⚠️ V2 FIX

⚠️ Verify report H4: version cũ dùng nested `collectLatest` + first retry no delay + no jitter + dangling sockets. Dưới đây là version đã fix.

```kotlin
sealed interface ConnState {
    data object Idle : ConnState
    data class Connecting(val attempt: Int) : ConnState
    data object Connected : ConnState
    data class Backoff(val attempt: Int, val resumeAt: Long) : ConnState
}

class ReconnectingWebSocket(
    private val socket: ChatWebSocket,
    private val net: NetworkMonitor,
    private val scope: CoroutineScope,
    private val baseDelayMs: Long = 1_000L,
    private val maxDelayMs: Long = 30_000L,
) {
    private val _state = MutableStateFlow<ConnState>(ConnState.Idle)
    val state: StateFlow<ConnState> = _state.asStateFlow()

    private var worker: Job? = null

    fun start() {
        worker?.cancel()
        worker = scope.launch {
            net.isConnected.collectLatest { connected ->
                // collectLatest: khi `connected` đổi, inner block CANCEL cũ,
                // ensure không có socket dangling từ lần trước.
                if (connected) runConnectLoop() else {
                    socket.disconnect()
                    _state.value = ConnState.Idle
                }
            }
        }
    }

    private suspend fun runConnectLoop() {
        var attempt = 0
        while (currentCoroutineContext().isActive) {
            // 1) Pre-delay ở attempt > 0 (first attempt KHÔNG delay)
            //    Tránh "first retry no backoff" bug cũ.
            if (attempt > 0) {
                val expo = minOf(baseDelayMs shl (attempt - 1), maxDelayMs)
                val jitter = Random.nextLong(0, expo / 2 + 1)  // ±50% jitter
                _state.value = ConnState.Backoff(attempt, System.currentTimeMillis() + expo + jitter)
                delay(expo + jitter)
            }

            // 2) Cancel socket cũ (safety) rồi connect
            socket.disconnect()
            _state.value = ConnState.Connecting(attempt)
            socket.connect()

            // 3) Wait state change — single collect, không nested collectLatest
            val outcome = socket.connectionState
                .first { it is ConnectionState.Connected || it is ConnectionState.Error || it is ConnectionState.Disconnected }

            when (outcome) {
                is ConnectionState.Connected -> {
                    attempt = 0  // reset
                    _state.value = ConnState.Connected
                    // Wait cho đến khi disconnect/error, rồi loop retry
                    socket.connectionState.first { it !is ConnectionState.Connected }
                }
                else -> {
                    attempt += 1  // chỉ tăng SAU khi attempt fail
                }
            }
        }
    }

    fun stop() {
        worker?.cancel()
        socket.disconnect()
        _state.value = ConnState.Idle
    }
}
```

**Fixes applied:**
- ✅ First attempt no delay (`if attempt > 0`)
- ✅ Jitter `Random.nextLong(0, delay/2)` tránh thundering herd
- ✅ `socket.disconnect()` TRƯỚC `socket.connect()` → không dangling
- ✅ Single state machine, không nested `collectLatest` (chỉ 1 chỗ ở outer net.isConnected collect)
- ✅ `attempt++` chỉ khi fail, không increment nhầm lúc đang backoff
- ✅ `currentCoroutineContext().isActive` để exit loop khi scope cancel

### 3b. Message ordering on reconnect — gap detection (30p) ⚠️ V2 FIX

Trong real-time chat, reconnect có thể miss messages lúc socket down. Cần giải quyết:

**Protocol:**

1. Server gán **monotonic `seq`** cho mỗi message trong 1 conversation:
   ```json
   { "convId": "c1", "seq": 142, "eventId": "evt_abc", "text": "hi" }
   ```
2. Client lưu `lastSeq` per conversation (Room/DataStore).
3. Khi message mới đến qua WS:
   - Nếu `incoming.seq == lastSeq + 1` → apply thẳng, update `lastSeq`.
   - Nếu `incoming.seq > lastSeq + 1` → **GAP** detected → gọi REST:
     ```
     GET /conversations/c1/messages?after=142&limit=200
     ```
     → merge missing messages → update `lastSeq`.
   - Nếu `incoming.seq <= lastSeq` → duplicate → ignore (dùng `eventId` để dedupe chắc hơn).

**Idempotent `eventId`:**
- Mỗi message (cả inbound/outbound) có `eventId` UUID stable.
- Server + client dedup bằng `eventId` → nếu WS retry hoặc REST resync overlap → không duplicate.

**Code:**
```kotlin
suspend fun handleIncoming(msg: Message) {
    val localLastSeq = msgDao.lastSeq(msg.convId) ?: 0
    when {
        msg.seq <= localLastSeq -> {
            // duplicate — ignore
        }
        msg.seq == localLastSeq + 1 -> {
            msgDao.upsert(msg)
            msgDao.setLastSeq(msg.convId, msg.seq)
        }
        msg.seq > localLastSeq + 1 -> {
            // GAP — pause live stream, resync
            val missing = restApi.getMessages(msg.convId, afterSeq = localLastSeq, limit = 200)
            msgDao.upsertAll(missing)
            msgDao.upsert(msg)
            msgDao.setLastSeq(msg.convId, msg.seq)
        }
    }
}
```

> **Pv tip:** Đây là pattern Grab Message Center dùng. Tham chiếu [Day 00 Grab blog read](../week-0/day-00-grab-blog-reading.md) — proper nouns: `eventID`, `seq`, `ack-replay`, `SQS delay queue`.

### 4. Delivery guarantee (45p)

**At-least-once** pattern:
```kotlin
// Client gửi message với clientMsgId (UUID)
// Server reply ack với clientMsgId
// Nếu timeout 5s → resend với cùng clientMsgId
// Server dedupe by clientMsgId

data class OutboundMessage(
    val clientMsgId: String = UUID.randomUUID().toString(),
    val serverMsgId: String? = null,
    val text: String,
    val state: SendState = SendState.Pending
)

enum class SendState { Pending, Sent, Acked, Failed }

class MessageQueue {
    private val pending = ConcurrentHashMap<String, OutboundMessage>()

    fun enqueue(msg: OutboundMessage) {
        pending[msg.clientMsgId] = msg
        socket.send(msg)
        scheduleRetry(msg)
    }

    fun onAck(clientMsgId: String, serverMsgId: String) {
        pending[clientMsgId]?.let {
            pending[clientMsgId] = it.copy(serverMsgId = serverMsgId, state = SendState.Acked)
        }
    }

    private fun scheduleRetry(msg: OutboundMessage) {
        // Retry after 5s if not acked
    }
}
```

### 5. gRPC streaming (30p)
```proto
service ChatService {
  rpc StreamMessages(stream ClientMessage) returns (stream ServerMessage);
}
```

```kotlin
// Kotlin stub
val channel = grpcChannel()
val stub = ChatServiceGrpcKt.ChatServiceCoroutineStub(channel)

// Bidi streaming
val outgoing = MutableSharedFlow<ClientMessage>()
stub.streamMessages(outgoing)
    .collect { serverMessage ->
        // handle incoming
    }

// Send
outgoing.emit(ClientMessage.newBuilder().setText("hi").build())
```

### 6. SSE (15p)
- Unidirectional (server → client)
- Over HTTP, text only
- Auto-reconnect built-in
- Use cases: news feed, notification, stock price
- **NOT good for chat** (bidirectional needed)

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (3h): Full WebSocket client
Code ChatWebSocket + ReconnectingWebSocket như trên, test với:
- `wss://ws.postman-echo.com/raw` (echo)
- Hoặc tự host [websocat](https://github.com/vi/websocat)

### Task 2 (2h): Offline queue with Room
```kotlin
@Entity
data class PendingMessageEntity(
    @PrimaryKey val clientMsgId: String,
    val text: String,
    val createdAt: Long,
    val retryCount: Int = 0
)

@Dao
interface PendingMessageDao {
    @Query("SELECT * FROM PendingMessageEntity ORDER BY createdAt")
    fun observeAll(): Flow<List<PendingMessageEntity>>

    @Insert fun insert(msg: PendingMessageEntity)
    @Delete fun delete(msg: PendingMessageEntity)
    @Update fun update(msg: PendingMessageEntity)
}

class MessageSender @Inject constructor(
    private val dao: PendingMessageDao,
    private val socket: ChatWebSocket,
    private val scope: CoroutineScope,
) {
    init {
        scope.launch {
            combine(dao.observeAll(), socket.connectionState) { pending, state -> pending to state }
                .collect { (pending, state) ->
                    if (state is ConnectionState.Connected) {
                        pending.forEach { socket.send(it.toMessage()) }
                    }
                }
        }
    }
}
```

### Task 3 (1h): Measure reconnect behavior
- Disable wifi → observe reconnect attempt
- Re-enable → verify connected + queue flushed

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. WebSocket vs HTTP long-polling vs SSE — chọn cái nào cho chat? Vì sao?
2. Design offline-first message queue — luồng end-to-end
3. Reconnect: fixed delay vs exponential — tại sao exponential?
4. Message ordering: làm sao đảm bảo order khi reconnect gián đoạn?
5. Battery impact WebSocket: tips giảm?
6. gRPC bidi vs WebSocket — khi nào gRPC hơn?
7. PING interval quá ngắn → battery, quá dài → connection drop. Trade-off?
8. Design: 1000 users online cùng lúc — backend scale ra sao?

## ✅ Checkpoint

- [ ] WebSocket reconnect tự động OK
- [ ] Offline queue sync on reconnect
- [ ] Trả lời được thiết kế end-to-end chat real-time

## 🔗 Resources

- [OkHttp WebSocket docs](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-web-socket/)
- [Scarlet (Tinder)](https://github.com/Tinder/Scarlet)
- [gRPC Kotlin](https://grpc.io/docs/languages/kotlin/)
- [WhatsApp architecture video](https://www.youtube.com/results?search_query=whatsapp+architecture)
- [Designing chat system](https://systemdesignprep.com/chat-system)
