# Grab Interactive Comms — Chat & Real-Time

*WebSocket/gRPC, Message Center, offline queue, delivery/read receipts.*

**Questions:** 8

← [Back to index](README.md) | [Repo root](../../../README.md)

---

> ⚠️ **Confidence disclaimer:** Grab Interactive Communications does NOT publicly document its interview question bank. The questions below are **canon-plus-context**: anchored on Android Telecom API docs, WebRTC specification, RFC 8839, and Grab Engineering blog posts (Hermes, Message Center, Hedwig). They are technically grounded and aligned with the product the team ships — **not direct quotes** from Blind/Glassdoor threads. Treat as "the right questions to practice" not "the exact questions Grab asked candidate X."

---

### Q109. Grab Message Center ACK scheme — mô tả round-trip ACK từ gửi đến đọc.
**EN:** Describe Grab's ACK scheme from send to read.

**Source:** [Grab Engineering blog](https://engineering.grab.com/message-center) — 2024, ⚠️ medium-confidence
**Quote:** *"Message status moves from sending to sent, delivered, and read. ACKs run in both directions so each event is confirmed."*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-09-realtime.md](../../week-2/day-09-realtime.md)

#### 🇻🇳 Trả lời

Status: sending→sent (server ACK)→delivered (recipient client ACK)→read (recipient read ACK). Sender retry tới khi server ACK; server retry receipt tới khi client ACK. Finite retry để tránh infinite loop.

**Điểm interviewer hay đào sâu:**
- idempotency key for dedupe
- clock skew for timestamps
- offline queue persistence

#### 🇬🇧 Answer

sending→sent(server ACK)→delivered(recipient client ACK)→read(read ACK). Sender retries until server ACK; server retries until client ACK; both bounded.

**What interviewers probe deeper:**
- idempotency key for dedupe
- clock skew for timestamps
- offline queue persistence

#### 🪤 Trap / common wrong answer

> Showing 'delivered' on server ACK — actually just 'sent'.

#### 🔗 Follow-up questions

- *idempotency key for dedupe?*
- *clock skew for timestamps?*
- *offline queue persistence?*

---

### Q110. Khi TCP connection drop, Grab Message Center xử lý thế nào để không miss message?
**EN:** On TCP connection drop, how does Grab Message Center avoid missing messages?

**Source:** [Grab Engineering blog](https://engineering.grab.com/message-center) — 2024, ⚠️ medium-confidence
**Quote:** *"When a TCP connection drops, Message Center uses Hedwig to send a push notification. On reconnect, the client sends a special TCP message, and the server resends all pending events."*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-09-realtime.md](../../week-2/day-09-realtime.md)

#### 🇻🇳 Trả lời

Server detect drop → Hedwig push notif. DynamoDB table 'user-events' lưu pending. Client reconnect → gửi special sync msg → server dump pending. Client ACK → mark delivered.

**Điểm interviewer hay đào sâu:**
- hours-offline delivery guarantee
- reinstall persistence
- queue growth bound

#### 🇬🇧 Answer

On drop: Hedwig push + DynamoDB pending queue. Client reconnect sends sync msg → server drains pending → client ACKs → delivered.

**What interviewers probe deeper:**
- hours-offline delivery guarantee
- reinstall persistence
- queue growth bound

#### 🪤 Trap / common wrong answer

> Using sequence number only — gaps after offline cannot recover without server replay.

#### 🔗 Follow-up questions

- *hours-offline delivery guarantee?*
- *reinstall persistence?*
- *queue growth bound?*

---

### Q111. Thiết kế offline queue cho chat client Android — ordering guarantee cross app kill?
**EN:** Design offline chat queue — ordering across app kill?

**Source:** [Grab Engineering blog](https://engineering.grab.com/message-center) — 2024, ⚠️ medium-confidence
**Quote:** *"Messages must persist across app reinstalls and remain deliverable after hours offline."*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-09-realtime.md](../../week-2/day-09-realtime.md)

#### 🇻🇳 Trả lời

Room table outbox: id, clientMsgId, threadId, body, status, createdAt, attempts. Worker (WorkManager) drain tuần tự theo createdAt mỗi thread. ClientMsgId server dedupe. Resume sau process death.

**Điểm interviewer hay đào sâu:**
- exponential backoff per message
- poison pill after N attempts
- FTS indexing for search

#### 🇬🇧 Answer

Room outbox {clientMsgId, threadId, body, status, createdAt, attempts}. WorkManager drains per-thread in createdAt order; clientMsgId dedupes on server; resumes after process death.

**What interviewers probe deeper:**
- exponential backoff per message
- poison pill after N attempts
- FTS indexing for search

#### 🪤 Trap / common wrong answer

> Using a single global queue — one slow thread blocks others.

#### 🔗 Follow-up questions

- *exponential backoff per message?*
- *poison pill after N attempts?*
- *FTS indexing for search?*

---

### Q112. Typing indicator và presence — làm sao scale với 10k driver cùng online?
**EN:** Typing indicator + presence at 10k concurrent driver scale?

**Source:** [Grab Engineering blog](https://engineering.grab.com/how-we-built-our-in-house-chat-platform-for-the-web) — 2024, ⚠️ medium-confidence
**Quote:** *"Grab in-house chat platform (web)"*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-09-realtime.md](../../week-2/day-09-realtime.md)

#### 🇻🇳 Trả lời

Ephemeral: không persist DB. Client throttle 1 event/3s. Server fan-out chỉ cho peers active trong thread. TTL auto expire 5s. Không retry (acceptable loss).

**Điểm interviewer hay đào sâu:**
- debouncing in client
- presence vs last-seen
- privacy toggle

#### 🇬🇧 Answer

Ephemeral, no DB persist; client throttle 1/3s; fan-out only to active peers in thread; TTL 5s auto-expire; no retries.

**What interviewers probe deeper:**
- debouncing in client
- presence vs last-seen
- privacy toggle

#### 🪤 Trap / common wrong answer

> Broadcasting typing to all friends — N^2 fan-out.

#### 🔗 Follow-up questions

- *debouncing in client?*
- *presence vs last-seen?*
- *privacy toggle?*

---

### Q113. Chat message encryption client-side — key management và key rotation?
**EN:** Chat encryption client-side — key management + rotation?

**Source:** [Standard Android interview canon](https://signal.org/docs/specifications/doubleratchet/) — 2024, ⚠️⚠️ low-confidence
**Quote:** *"Signal Double Ratchet spec (canon)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-09-realtime.md](../../week-2/day-09-realtime.md)

#### 🇻🇳 Trả lời

Nếu E2EE: X3DH pre-key bundle + Double Ratchet (per message key). Key trong Keystore. Nếu Grab transport-only: TLS end-to-server, server-side AES tại rest. 1-1 chat thường E2EE optional, driver-passenger không E2EE do cần CS access.

**Điểm interviewer hay đào sâu:**
- multi-device key sync
- forward secrecy
- group E2EE complexity

#### 🇬🇧 Answer

E2EE option: X3DH + Double Ratchet, keys in Keystore. Transport-only: TLS + server-side AES. Driver-passenger usually not E2EE (CS access needed).

**What interviewers probe deeper:**
- multi-device key sync
- forward secrecy
- group E2EE complexity

#### 🪤 Trap / common wrong answer

> Claiming 'E2EE' while uploading raw text to analytics.

#### 🔗 Follow-up questions

- *multi-device key sync?*
- *forward secrecy?*
- *group E2EE complexity?*

---

### Q114. Push notification cho chat khi app killed — balance delivery và battery?
**EN:** Push notif for chat when app killed — delivery vs battery?

**Source:** [Grab Engineering blog](https://engineering.grab.com/message-center) — 2024, ⚠️ medium-confidence
**Quote:** *"Hedwig handles push delivery when TCP drops"*
**Asked at:** Grab
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-09-realtime.md](../../week-2/day-09-realtime.md)

#### 🇻🇳 Trả lời

Normal priority FCM default; high-priority chỉ khi call hoặc urgent (break Doze). Notification channel per type (chat, order, promo) → user granular. Collapse-key để gộp.

**Điểm interviewer hay đào sâu:**
- badge count sync
- image/large notif size limit
- data-only + do-it-yourself display

#### 🇬🇧 Answer

Default normal-priority FCM; reserve high-priority for calls/urgent; per-type channels; collapse_key to coalesce.

**What interviewers probe deeper:**
- badge count sync
- image/large notif size limit
- data-only + do-it-yourself display

#### 🪤 Trap / common wrong answer

> Marking everything high-priority — Doze throttling + user notif fatigue.

#### 🔗 Follow-up questions

- *badge count sync?*
- *image/large notif size limit?*
- *data-only + do-it-yourself display?*

---

### Q115. Group chat pagination + reaction — client-side data model?
**EN:** Group chat pagination + reaction client data model?

**Source:** [Grab Engineering blog](https://engineering.grab.com/message-center) — 2024, ⚠️ medium-confidence
**Quote:** *"The system supports group chats"*
**Asked at:** Grab
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-09-realtime.md](../../week-2/day-09-realtime.md)

#### 🇻🇳 Trả lời

Message (id, threadId, senderId, body, createdAt, replyToId). Reaction (messageId, userId, emoji). Paging3 với key=createdAt cursor. Reaction prefetch along with batch; update qua SharedFlow.

**Điểm interviewer hay đào sâu:**
- read-receipt aggregate for group
- typing per-user in group
- unread count maintenance

#### 🇬🇧 Answer

Message{id,threadId,senderId,body,createdAt,replyToId}; Reaction{msgId,userId,emoji}; Paging3 cursor=createdAt; batch fetch reactions; SharedFlow push updates.

**What interviewers probe deeper:**
- read-receipt aggregate for group
- typing per-user in group
- unread count maintenance

#### 🪤 Trap / common wrong answer

> N+1 reaction query per message — paginate with join.

#### 🔗 Follow-up questions

- *read-receipt aggregate for group?*
- *typing per-user in group?*
- *unread count maintenance?*

---

### Q116. Media (ảnh, voice note) trong chat — upload resumable, download lazy? Pipeline?
**EN:** Chat media (image, voice note) — resumable upload + lazy download?

**Source:** [Grab Engineering blog](https://engineering.grab.com/message-center) — 2024, ⚠️ medium-confidence
**Quote:** *"Message Center supports media messaging (chat features)"*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-09-realtime.md](../../week-2/day-09-realtime.md)

#### 🇻🇳 Trả lời

Upload: chunked resumable (tus / S3 multipart) qua WorkManager, giữ uploadId để resume sau process death. Message send khi upload xong; status=UPLOADING trong outbox. Download: Coil/Glide on-demand với placeholder, Range request resume.

**Điểm interviewer hay đào sâu:**
- voice note transcoding
- thumbnail generation
- disk cache GC

#### 🇬🇧 Answer

Upload: chunked resumable (tus/S3 multipart) via WorkManager, persist uploadId; send message after upload done; UPLOADING in outbox. Download: lazy with placeholder, Range resume.

**What interviewers probe deeper:**
- voice note transcoding
- thumbnail generation
- disk cache GC

#### 🪤 Trap / common wrong answer

> Sending the full binary inline through signaling socket — saturates and blocks text.

#### 🔗 Follow-up questions

- *voice note transcoding?*
- *thumbnail generation?*
- *disk cache GC?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 8/8 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
