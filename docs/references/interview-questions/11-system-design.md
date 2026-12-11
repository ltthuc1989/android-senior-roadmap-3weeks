# System Design (Generic Mobile) — Interview Questions

*Offline-first, caching, pagination, feed, image upload, push notif.*

**Questions:** 6

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q076. Thiết kế Image Loading Library như Glide/Coil — layer gì cần có?
**EN:** Design an Image Loading Library (Glide-like).

**Source:** [Glassdoor (via search summary — direct 403)](https://www.glassdoor.co.nz/Interview/Grab-Senior-Developer-Interview-Questions-EI_IE958580.0,4_KO5,21.htm) — 2024, ⚠️ medium-confidence
**Quote:** *"Design an image caching library (reported system design question)"*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-18-sysdesign-chat.md](../../week-3/day-18-sysdesign-chat.md)

#### 🇻🇳 Trả lời

Layers: Request builder → Engine (dedupe) → MemoryCache (LRU) → DiskCache → Network → Decoder → Transform → Target. Lifecycle-aware; thread pool decode. Prefetch + pause-on-scroll.

**Điểm interviewer hay đào sâu:**
- bitmap pool to reduce GC
- WebP/AVIF decode
- Glide 5 vs Coil 3 coroutines

#### 🇬🇧 Answer

Request→Engine (dedupe)→MemoryCache (LRU)→DiskCache→Network→Decoder→Transform→Target. Lifecycle-aware; decode pool; prefetch; pause-on-scroll.

**What interviewers probe deeper:**
- bitmap pool to reduce GC
- WebP/AVIF decode
- Glide 5 vs Coil 3 coroutines

#### 🪤 Trap / common wrong answer

> Missing lifecycle cancellation — loads continue after Fragment destroyed.

#### 🔗 Follow-up questions

- *bitmap pool to reduce GC?*
- *WebP/AVIF decode?*
- *Glide 5 vs Coil 3 coroutines?*

---

### Q077. Thiết kế offline-first app — conflict resolution, sync strategy?
**EN:** Design an offline-first app — conflict resolution and sync?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-system-design) — 2024, ✅ high-confidence
**Quote:** *"How to build an offline-first app? Explain the architecture"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-18-sysdesign-chat.md](../../week-3/day-18-sysdesign-chat.md)

#### 🇻🇳 Trả lời

Room = SoT. WorkManager queue write. Sync job: push local pending → server, pull delta via timestamp/cursor. Conflict: LWW hoặc version vector hoặc CRDT. Idempotency key cho write.

**Điểm interviewer hay đào sâu:**
- optimistic UI with rollback
- schema migration offline clients
- soft delete tombstones

#### 🇬🇧 Answer

Room SoT; WorkManager write queue; pull delta; conflict via LWW / version vector / CRDT; idempotency key.

**What interviewers probe deeper:**
- optimistic UI with rollback
- schema migration offline clients
- soft delete tombstones

#### 🪤 Trap / common wrong answer

> Deleting local row before server confirms — can't retry.

#### 🔗 Follow-up questions

- *optimistic UI with rollback?*
- *schema migration offline clients?*
- *soft delete tombstones?*

---

### Q078. Thiết kế Networking Library — layer retry, deduplicate, logging?
**EN:** Design a Networking Library.

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-system-design) — 2024, ✅ high-confidence
**Quote:** *"Design Networking Library"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-18-sysdesign-chat.md](../../week-3/day-18-sysdesign-chat.md)

#### 🇻🇳 Trả lời

Transport (OkHttp) → Interceptor chain (auth/log/retry) → Serialization (Moshi/Proto) → Repository. Dedupe inflight requests key. Retry với exponential backoff + jitter. Circuit breaker.

**Điểm interviewer hay đào sâu:**
- Flipper/Chucker interceptor
- mTLS for sensitive endpoints
- gRPC streaming

#### 🇬🇧 Answer

Transport→Interceptor chain→Serialization→Repository. Inflight dedupe; exponential backoff+jitter; circuit breaker.

**What interviewers probe deeper:**
- Flipper/Chucker interceptor
- mTLS for sensitive endpoints
- gRPC streaming

#### 🪤 Trap / common wrong answer

> Retrying 400s — just burns battery.

#### 🔗 Follow-up questions

- *Flipper/Chucker interceptor?*
- *mTLS for sensitive endpoints?*
- *gRPC streaming?*

---

### Q079. Thiết kế WhatsApp/Messenger client — flow gửi tin nhắn + delivery receipt?
**EN:** Design a WhatsApp-like chat — send flow and receipts?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-system-design) — 2024, ✅ high-confidence
**Quote:** *"Design WhatsApp"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-18-sysdesign-chat.md](../../week-3/day-18-sysdesign-chat.md)

#### 🇻🇳 Trả lời

Local save (Room) ngay status=SENDING → publish qua socket/MQTT → server ACK → status=SENT → recipient ACK → DELIVERED → read ACK → READ. Retry push, pagination tail-first.

**Điểm interviewer hay đào sâu:**
- E2EE Signal Protocol
- group fan-out
- message ordering per thread

#### 🇬🇧 Answer

Write to Room with SENDING → send via socket → server ACK SENT → recipient ACK DELIVERED → read ACK READ. Retry with idempotency; paginate tail-first.

**What interviewers probe deeper:**
- E2EE Signal Protocol
- group fan-out
- message ordering per thread

#### 🪤 Trap / common wrong answer

> Showing SENDING forever when socket dies — need retry + backup push.

#### 🔗 Follow-up questions

- *E2EE Signal Protocol?*
- *group fan-out?*
- *message ordering per thread?*

---

### Q080. Thiết kế feed real-time Twitter/Instagram timeline — pagination, cache?
**EN:** Design a real-time feed timeline — pagination and cache?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#system-design) — 2024, ✅ high-confidence
**Quote:** *"Design a real-time Twitter feed timeline"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-18-sysdesign-chat.md](../../week-3/day-18-sysdesign-chat.md)

#### 🇻🇳 Trả lời

Paging3 với RemoteMediator (Room = SoT). Cursor-based pagination. Realtime update qua WebSocket/push → insert vào DB → Flow re-emit. Prefetch distance + memory cache.

**Điểm interviewer hay đào sâu:**
- LoadResult.Page.prevKey/nextKey
- placeholders trade-off
- image prefetch for scroll

#### 🇬🇧 Answer

Paging3 + RemoteMediator; cursor pagination; realtime inserts via WS/push → DB → Flow; prefetch distance + memory cache.

**What interviewers probe deeper:**
- LoadResult.Page.prevKey/nextKey
- placeholders trade-off
- image prefetch for scroll

#### 🪤 Trap / common wrong answer

> Offset-based pagination with concurrent inserts — duplicates/skips.

#### 🔗 Follow-up questions

- *LoadResult.Page.prevKey/nextKey?*
- *placeholders trade-off?*
- *image prefetch for scroll?*

---

### Q081. Thiết kế Analytics Library — batching, offline, GDPR?
**EN:** Design an Analytics Library — batching, offline, GDPR?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-system-design) — 2024, ✅ high-confidence
**Quote:** *"Design Analytics Library"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-18-sysdesign-chat.md](../../week-3/day-18-sysdesign-chat.md)

#### 🇻🇳 Trả lời

Event → local queue (Room) → batcher (size/time) → WorkManager flush. Schema versioning. Opt-out per GDPR; drop pending events on opt-out; no PII keys.

**Điểm interviewer hay đào sâu:**
- Grab auto-tracking SDK (engineering blog)
- dead letter queue
- deterministic dedupe key

#### 🇬🇧 Answer

Queue events to Room → batch (size/time) → WorkManager flush. Schema version; GDPR opt-out drops queue; no PII in keys.

**What interviewers probe deeper:**
- Grab auto-tracking SDK (engineering blog)
- dead letter queue
- deterministic dedupe key

#### 🪤 Trap / common wrong answer

> Flushing on every event — battery drain.

#### 🔗 Follow-up questions

- *Grab auto-tracking SDK (engineering blog)?*
- *dead letter queue?*
- *deterministic dedupe key?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 6/6 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
