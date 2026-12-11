# Case H — Chat Reconnect Workflow (Grab Message Center style)

> **Mục tiêu:** AI workflow nhận yêu cầu "add resilient reconnect to this chat screen" và ship: WebSocket client với exponential backoff + jitter + resume-from-seq, deterministic tests, PR. **Map vào Grab Hermes / Message Center architecture.**

Apply Module 1-4.

---

## 1. Why this case matters

Grab's **Message Center** (public Engineering blog) runs on a TCP gateway named **Hermes**, with ack-replay + idempotent `eventID`s. For the client:

- Connection drops (5G→LTE handoff, VPN flap) → need automatic reconnect
- Backend assigns sequence numbers; client must detect gaps on reconnect → re-sync from `after=lastSeq`
- Ack-replay means duplicate messages possible; client must dedupe by `eventID`

A senior Android candidate who ships this workflow end-to-end has a direct story for the pv: *"I built the exact pattern Grab's Message Center client needs."*

---

## 2. Objective

Given:
- An existing chat screen using OkHttp WebSocket (or plain polling)
- A gateway URL + auth token
- Protocol: server sends `{"seq": N, "eventID": "uuid", ...}` per message; client sends `{"type":"resume","after": lastSeq}` on reconnect

Produce:
- A `ReconnectingWebSocket` state machine with backoff + jitter + resume
- `MessageQueue` with dedupe-by-eventID
- Deterministic tests (`TestDispatcher` + virtual time)
- PR merged into a feature branch

---

## 3. Design (Module 2)

### EARS acceptance criteria

- **Ubiquitous:** The client shall maintain exactly one active WebSocket connection to the gateway at a time.
- **Event-driven:** When the socket closes unexpectedly, the client shall attempt reconnect with backoff `base * 2^attempt + jitter(0, base/2)`, up to `MAX_ATTEMPTS = 8`.
- **State-driven:** While reconnecting, outbound messages shall queue (bounded buffer 100); once reconnected, flush in FIFO.
- **State-driven:** While receiving a resume response, the client shall deliver messages with `seq > lastDeliveredSeq` in order and dedupe by `eventID`.
- **Unwanted behavior:** If `MAX_ATTEMPTS` exhausted, the client shall surface to UI as `Disconnected(reason)` and stop retrying until user retry.
- **Optional feature:** Where `foregroundServiceType="shortService"` is available, reconnect may continue briefly after app background.

### Architecture pattern (Module 2.3)

**Pattern B — Plan-then-execute**: multi-step (state machine + queue + tests), user wants to review the plan before the code lands.

Phases:
1. Analyze existing chat screen (what's there now)
2. Produce design doc (this file is template)
3. User approves design
4. Implement state machine
5. Implement queue + dedupe
6. Implement deterministic tests
7. Commit per phase (atomic checkpoints — Module 2.6 observability)
8. Open PR with before/after behavior table

### Tool selection

| Subtask | Tool |
|---------|------|
| Scan chat screen files | Grep + Glob |
| Read current implementation | Read |
| Write state machine | Edit |
| Write tests | Edit (using `TestDispatcher`, `Turbine`) |
| Run tests | android-mcp `gradle_task` (Case D) or Bash |
| Commit | Bash |
| Open PR | `gh pr create` |

---

## 4. The state machine

```
                     ┌──────┐
         start ──────► IDLE │
                     └──┬───┘
                        │ connect()
                        ▼
                  ┌──────────┐
                  │CONNECTING│
                  └────┬─────┘
                       │ onOpen
                       ▼
        ┌───────► ┌─────────┐ ─── outbound msg ───┐
        │         │  OPEN   │                     │
        │         └────┬────┘                     │
        │              │ onClosed / onFailure     │
        │              ▼                          │
        │      ┌────────────┐                     │
        │      │ RECONNECTING│ ◄──── backoff ─────┘
        │      └──────┬─────┘
        │ onOpen      │ attempts > MAX
        └─────────────┤
                      ▼
                ┌──────────┐
                │ DEAD     │ ← user explicit reset to IDLE
                └──────────┘
```

### Backoff formula

```
delay_ms = min(MAX_DELAY, BASE * 2^attempt) + random(0, BASE/2)
```

With `BASE = 1000ms`, `MAX_DELAY = 30s`, `MAX_ATTEMPTS = 8`:
- attempt 1 → ~1s + jitter
- attempt 2 → ~2s + jitter
- attempt 3 → ~4s + jitter
- ...
- attempt 6 → ~32s, capped at 30s

Jitter is **critical** — without it, many clients reconnect in sync after network flap = thundering herd.

### Resume flow

On reconnect success:
1. Send `{"type":"resume","after": lastDeliveredSeq}`
2. Receive stream of missed messages (gateway replays)
3. Deliver each: `if (msg.seq > lastDeliveredSeq && !seen.contains(msg.eventID)) emit(msg)`
4. Update `lastDeliveredSeq = msg.seq`
5. Keep `seen` as LRU of last 1000 eventIDs (5-min TTL)

---

## 5. Code outline

```kotlin
sealed class SocketState {
  object Idle : SocketState()
  object Connecting : SocketState()
  data class Open(val socket: WebSocket) : SocketState()
  data class Reconnecting(val attempt: Int, val nextRetryAt: Long) : SocketState()
  data class Dead(val reason: String) : SocketState()
}

class ReconnectingWebSocket(
  private val url: String,
  private val client: OkHttpClient,
  private val scope: CoroutineScope,
  private val clock: Clock = Clock.System,
  private val random: Random = Random.Default,
) {
  private val _state = MutableStateFlow<SocketState>(SocketState.Idle)
  val state: StateFlow<SocketState> = _state

  private val _messages = MutableSharedFlow<Message>(replay = 0, extraBufferCapacity = 100)
  val messages: SharedFlow<Message> = _messages

  private val outbound = Channel<String>(capacity = 100)
  private val seen = LinkedHashMap<String, Long>()  // eventID → ts, trimmed to 1000
  private var lastDeliveredSeq: Long = 0
  private val maxAttempts = 8
  private val baseDelay = 1000L
  private val maxDelay = 30_000L

  fun connect() = scope.launch { connectLoop() }

  private suspend fun connectLoop() {
    var attempt = 0
    while (attempt <= maxAttempts) {
      _state.value = if (attempt == 0) SocketState.Connecting
                     else SocketState.Reconnecting(attempt, clock.now() + computeDelay(attempt))
      if (attempt > 0) delay(computeDelay(attempt))

      val socket = tryOpen() ?: run { attempt++; continue }
      _state.value = SocketState.Open(socket)
      sendResumeRequest(socket)
      drainOutbound(socket)

      val reason = awaitClose(socket)
      attempt = if (reason.isTerminal) maxAttempts + 1 else attempt + 1
    }
    _state.value = SocketState.Dead("Max reconnect attempts exceeded")
  }

  private fun computeDelay(attempt: Int): Long {
    val exp = (baseDelay * (1L shl (attempt - 1))).coerceAtMost(maxDelay)
    val jitter = random.nextLong(0, baseDelay / 2 + 1)
    return exp + jitter
  }

  // ... tryOpen, sendResumeRequest, drainOutbound, onMessage with dedupe, etc.
}
```

---

## 6. Deterministic tests

Critical: no real time, no real network. Use `TestScope` + `TestDispatcher` + `virtualTime`.

```kotlin
@Test
fun `reconnect backoff follows exponential with jitter`() = runTest {
  val clock = TestClock(now = 0L)
  val fakeRandom = FakeRandom(nextLongReturns = 0L)  // no jitter for determinism
  val fakeServer = FakeWebSocketServer()
  val sut = ReconnectingWebSocket(
    url = "ws://fake",
    client = fakeServer.client,
    scope = backgroundScope,
    clock = clock,
    random = fakeRandom,
  )

  sut.connect()
  sut.state.test {
    assertEquals(SocketState.Connecting, awaitItem())
    fakeServer.simulateOpen()
    assertIs<SocketState.Open>(awaitItem())

    // Server drops
    fakeServer.simulateDrop()
    val r1 = awaitItem() as SocketState.Reconnecting
    assertEquals(1, r1.attempt)

    // Virtual time advances 1s (base * 2^0 = 1000ms, no jitter)
    advanceTimeBy(1000)
    runCurrent()
    fakeServer.simulateOpen()
    assertIs<SocketState.Open>(awaitItem())
  }
}

@Test
fun `dedupe by eventID`() = runTest {
  val sut = buildSut()
  sut.messages.test {
    sut.onReceive("""{"seq":1,"eventID":"a","body":"hi"}""")
    sut.onReceive("""{"seq":1,"eventID":"a","body":"hi"}""")  // duplicate
    assertEquals("hi", awaitItem().body)
    expectNoEvents()
  }
}

@Test
fun `resume sends lastSeq`() = runTest {
  val sut = buildSut()
  sut.onReceive("""{"seq":5,"eventID":"a","body":"m5"}""")
  val outgoing = sut.reconnect()
  assertEquals(5L, outgoing.after)
}
```

---

## 7. Failure modes

| Failure | Guard-rail |
|---------|-----------|
| Agent writes `runBlocking` in production code | PreToolUse hook blocks `runBlocking(` in non-test files |
| Jitter `random.nextLong(0, 0)` crashes | Formula uses `baseDelay / 2 + 1` (always ≥ 1) |
| State leak across reconnect | `onClosed` closes previous socket's job scope before new attempt |
| `seen` map unbounded | LRU trim at 1000 + TTL 5 min |
| Tests rely on real Dispatchers.Default | All tests use `backgroundScope` + `TestDispatcher` |

---

## 8. Commit cadence (atomic checkpoints)

```
commit 1: Add SocketState sealed class + FakeWebSocketServer
commit 2: Implement connect/reconnect loop with backoff+jitter, with tests
commit 3: Add outbound queue (bounded 100), FIFO flush
commit 4: Add resume + dedupe, with tests
commit 5: Wire into ChatViewModel, remove old polling code
commit 6: Add ANR-safe disconnect on app background
```

Each commit passes its own tests. Easy to bisect.

---

## 9. Pv talking points

1. *"I built a resilient WebSocket client matching the pattern Grab's Message Center uses on the client side — exponential backoff with jitter, resume-from-seq, dedupe by eventID. Deterministic tests with TestDispatcher, no `Thread.sleep`."*
2. *"Jitter is the part people miss. Without it, every client on the same cell tower reconnects in lockstep after a handoff = thundering herd on the gateway. 5 lines of code, massive stability win."*
3. *"The architecture is Plan-then-execute: I produced a design doc the user approved before any code — because reconnect logic is the kind of thing that looks right and is subtly wrong, and I wanted a reviewable plan before a reviewable PR."*

---

## 10. Resources

- Grab Message Center (public Engineering blog, search engineering.grab.com for "Message Center" / "Hermes")
- OkHttp WebSocket: https://square.github.io/okhttp/5.x/okhttp/okhttp3/-web-socket/
- Turbine (Flow testing): https://github.com/cashapp/turbine
- kotlinx.coroutines test: https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/
- Exponential backoff + jitter (AWS Architecture Blog): https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
