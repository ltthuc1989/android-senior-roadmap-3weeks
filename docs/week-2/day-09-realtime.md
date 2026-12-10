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

### 3. Reconnect strategy (45p)
```kotlin
class ReconnectingWebSocket(
    private val socket: ChatWebSocket,
    private val net: NetworkMonitor,
    private val scope: CoroutineScope,
) {
    private var attempt = 0
    private var reconnectJob: Job? = null

    fun start() {
        scope.launch {
            net.isConnected.collectLatest { connected ->
                if (connected) connectWithRetry()
                else socket.disconnect()
            }
        }
    }

    private fun connectWithRetry() {
        reconnectJob?.cancel()
        reconnectJob = scope.launch {
            socket.connectionState.collectLatest { state ->
                when (state) {
                    is ConnectionState.Disconnected, is ConnectionState.Error -> {
                        val delayMs = minOf(1000L * (1 shl attempt), 30_000L)
                        delay(delayMs)
                        attempt++
                        socket.connect()
                    }
                    is ConnectionState.Connected -> {
                        attempt = 0
                    }
                }
            }
        }
    }
}
```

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
