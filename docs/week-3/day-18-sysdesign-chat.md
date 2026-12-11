# Day 18 — System Design: Grab Chat (CRITICAL)

> **Thời lượng:** 10h | **Mục tiêu:** Design end-to-end chat system Grab-level, luyện lặp đi lặp lại.
> ⚠️ Đây là case LIKELY hỏi vì Grab Senior Android role này về Interactive Communications.
> 🌙 **Nightly English block 21:00-21:30:** trình bày toàn bộ system design bằng English, record. Xem [Day 15](day-15-dsa-array.md#-nightly-english-block-2100-2130--v2-fix-h12).

## 🎯 Framework 60p

```
1. Clarify requirements (5 min)
2. API design (10 min)
3. Data model (10 min)
4. Client architecture (15 min)
5. Scale & edge cases (15 min)
6. Trade-offs (5 min)
```

---

## 1. Clarify Requirements

### Functional
- 1-1 chat
- Group chat (2-50 members)
- Message types: text, image, voice note, location
- Delivery receipts: sent → delivered → read
- Typing indicator
- Online presence
- Push notifications (when app background)
- Search history
- Media upload

### Non-functional
- **Scale:** Grab 100M MAU, peak 10M concurrent
- **Latency:** <200ms p99 for message delivery
- **Availability:** 99.9%
- **Battery:** minimize radio wake-ups
- **Bandwidth:** optimize for 3G/4G in SEA
- **Offline:** send when offline, sync on reconnect
- **Platforms:** Android + iOS (consistent)

### Out of scope (confirm với interviewer)
- End-to-end encryption (ask: needed?)
- Voice/video calling (separate system)
- Message reactions, threads (later)

---

## 2. API Design

### REST (initial load, history)
```
GET  /v1/conversations                      → List<Conversation> (recent)
GET  /v1/conversations/{id}/messages?before={ts}&limit=50 → List<Message>
POST /v1/conversations                      → Conversation (create new)
POST /v1/media                              → { uploadUrl, mediaId }
GET  /v1/users/{id}/presence                → PresenceState
```

### WebSocket (real-time)
Single persistent connection, multiplexed:

```json
// Client → Server
{ "type": "send", "convId": "c1", "clientMsgId": "uuid", "text": "hi", "mediaId": null }
{ "type": "typing", "convId": "c1", "isTyping": true }
{ "type": "read", "convId": "c1", "lastMsgId": "m100" }
{ "type": "ping" }

// Server → Client
{ "type": "ack", "clientMsgId": "uuid", "serverMsgId": "m101", "ts": 1234 }
{ "type": "message", "convId": "c1", "msg": {...} }
{ "type": "receipt", "msgId": "m101", "state": "delivered|read", "userId": "u2" }
{ "type": "typing", "convId": "c1", "userId": "u2", "isTyping": true }
{ "type": "presence", "userId": "u2", "state": "online|offline", "lastSeen": 1234 }
{ "type": "pong" }
```

### Why not pure REST?
- REST polling: battery drain, latency ~2s
- WebSocket: persistent, <100ms delivery, bidirectional

---

## 3. Data Model

### Server-side (conceptual)
```
Users(id, name, avatar, phone)
Conversations(id, type, createdAt, lastMsgId)
ConversationMembers(convId, userId, joinedAt, lastReadMsgId)
Messages(id, convId, senderId, text, mediaId, ts, state)
Media(id, type, url, size, thumbnail)
```

### Client-side (Room)
```kotlin
@Entity data class ConversationEntity(
    @PrimaryKey val id: String,
    val type: String,  // "1on1" | "group"
    val title: String,
    val lastMessageId: String?,
    val lastMessageTs: Long,
    val unreadCount: Int,
)

@Entity(
    foreignKeys = [ForeignKey(ConversationEntity::class, ["id"], ["convId"], CASCADE)],
    indices = [Index("convId"), Index("ts")]
)
data class MessageEntity(
    @PrimaryKey val id: String,           // server msg id or clientMsgId if pending
    val clientMsgId: String,              // dedup key
    val convId: String,
    val senderId: String,
    val text: String?,
    val mediaId: String?,
    val ts: Long,
    val state: MessageState,               // Pending, Sent, Delivered, Read, Failed
)

@Entity data class PendingMessageEntity(
    @PrimaryKey val clientMsgId: String,
    val payload: String,                   // JSON
    val retryCount: Int,
    val nextRetryAt: Long,
)
```

---

## 4. Client Architecture

```
┌────────────────────────────────────────────────────────┐
│ UI Layer (Compose)                                     │
│   ChatScreen ← StateFlow<ChatUiState> ← ChatViewModel  │
└──────────────────┬─────────────────────────────────────┘
                   │
┌──────────────────▼─────────────────────────────────────┐
│ Domain Layer                                           │
│   SendMessageUseCase, ObserveMessagesUseCase, etc.     │
└──────────────────┬─────────────────────────────────────┘
                   │
┌──────────────────▼─────────────────────────────────────┐
│ Data Layer                                             │
│                                                        │
│  ChatRepository ← single source of truth              │
│       │                                                │
│       ├─ MessageDao (Room, local-first)               │
│       ├─ ChatApi (Retrofit, REST)                     │
│       ├─ ChatSocket (WebSocket, real-time)            │
│       └─ MediaUploader (WorkManager)                  │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### Sending flow
```
User type + tap send
  ↓
ViewModel.send(text)
  ↓
UseCase.invoke → repo.send(Message)
  ↓
Repo.send:
  1. Insert to Room with state=Pending, clientMsgId=UUID
  2. If socket connected → socket.send(payload)
     Else → enqueue to PendingMessage, WorkManager schedule
  ↓
UI updates via Room Flow (shows Pending ⏱️)
  ↓
Server ack received → update state=Sent, update id=serverMsgId
  ↓
UI updates ✓
  ↓
Receipt "delivered" → update state=Delivered
  ↓
Receipt "read" → update state=Read ✓✓ blue
```

### Offline-first
- UI **chỉ đọc từ Room** (single source of truth)
- API/socket **chỉ write vào Room**
- Khi offline: insert Pending, UI vẫn hiện ngay
- Khi reconnect: flush queue, dedup by clientMsgId

### Reconnect strategy
```
Connected → onFailure → delay 1s → connect
If fail again → delay 2s → ... up to 30s cap
If network returns → reset backoff, reconnect immediately
On reconnect:
  1. Flush pending queue
  2. Fetch missing messages: GET /messages?after={lastKnownTs}
```

### Ordering
- Per-conversation sequence id from server (`seq`)
- Client sort by `seq` not `ts` (clocks drift)
- If gap detected → fetch missing

---

## 5. Scale Discussion

### Mobile side
| Concern | Mitigation |
|---------|-----------|
| Memory: 100K messages in 1 conv | Paginate, keep 100 in memory, Room lazy load |
| Battery WebSocket | PING 30s, align with `AlarmManager` doze-friendly |
| Cell data | Compress with gRPC/protobuf, binary not JSON |
| Push fallback | FCM when app bg/killed, retry WebSocket on notification tap |
| Cold start | Baseline Profile, preload last conv |

### Server side (biết concept đủ)
| Component | Scale strategy |
|-----------|---------------|
| WebSocket gateway | Sticky session, millions concurrent per node |
| Message store | Shard by convId, SSD-tier hot + cold archive |
| Fan-out | Group chat: async fan-out worker |
| Presence | In-memory Redis, TTL 30s |
| Media | CDN + pre-signed URL upload |
| Push | FCM/APNs priority queue |

### Delivery guarantee
- **At-least-once:** client retry with clientMsgId, server dedupe
- Not exactly-once (too expensive in distributed)
- Order per conv guaranteed by seq

---

## 6. Trade-offs

| Decision | Alternative | Why we picked |
|----------|------------|---------------|
| WebSocket | gRPC bidi stream | WS simpler, HTTP compatible, proxy-friendly |
| Local-first with Room | Direct API | Offline works, UI instant |
| At-least-once | At-most-once | Users prefer duplicate over lost |
| Protobuf over JSON | JSON | Binary = smaller + faster parse, but less debuggable |
| FCM push fallback | Silent WS keep-alive | Battery > extra latency |
| Clientside dedupe | Serverside only | Faster UX, server still dedupe as safety |

---

## 💻 Practice (10h)

### Round 1 (2h)
Đọc toàn bộ framework trên, note điểm còn mơ hồ

### Round 2 (3h) — Vẽ ra giấy
Không nhìn doc, vẽ lại từ 0:
- Requirements → API → Data → Client → Scale → Trade-off
- Timer 60p

### Round 3 (2h) — Record voice
Trình bày mạch lạc, không đọc notes. Nghe lại, note chỗ vấp.

### Round 4 (2h) — Variant
Design "Grab Chat trong driver app" (constraint: low-end device, 2G network):
- Trade-off khác: BE proxy compress, short message only, offline priority
- SMS fallback thay WebSocket khi 2G không WS được

### Round 5 (1h) — Edge cases
Câu hỏi follow-up interviewer hay hỏi:
1. "User A gửi 10 message trong 1s, user B offline — server & client xử lý?"
2. "Group 100 members, 1 message → fan-out thế nào không nghẽn?"
3. "User install app new device → sync lịch sử thế nào?"
4. "End-to-end encryption thêm vào ở layer nào?"
5. "Message > 1MB (image, video) — khác text thế nào?"

## ✅ Checkpoint

- [ ] Trình bày 60p không vấp
- [ ] Trả lời 5/5 follow-up
- [ ] Vẽ được architecture diagram từ memory

## 🔗 Resources

- [Grab Engineering — chat architecture](https://engineering.grab.com)
- [System design primer — chat](https://github.com/donnemartin/system-design-primer#designing-a-messaging-service)
- [WhatsApp architecture video](https://www.youtube.com/results?search_query=whatsapp+architecture)
- [Alex Xu — System Design Vol 2 — Chat chapter](https://www.amazon.com/System-Design-Interview-Insiders-Second/dp/1736049119)

---

## 📝 Interview questions về chủ đề này

- [System Design (generic) — 11-system-design.md](../references/interview-questions/11-system-design.md)
- [Grab Chat & Real-Time — 15-grab-chat-realtime.md](../references/interview-questions/15-grab-chat-realtime.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
