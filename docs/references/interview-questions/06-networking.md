# Networking — Interview Questions

*OkHttp, Retrofit, interceptors, gRPC, caching.*

**Questions:** 6

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q047. OkHttp Interceptor — chain, application vs network interceptor khác nhau?
**EN:** Explain OkHttp Interceptor — application vs network chain

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-libraries) — 2024, ✅ high-confidence
**Quote:** *"Explain OkHttp Interceptor"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-08-networking.md](../../week-2/day-08-networking.md)

#### 🇻🇳 Trả lời

Application interceptor: 1 lần per API call, không thấy redirect/retry. Network interceptor: mỗi HTTP request thật, thấy redirect, body sau cache. Dùng app cho auth header, net cho logging raw.

**Điểm interviewer hay đào sâu:**
- Authenticator for 401 refresh
- cache-control via interceptor
- interceptor ordering

#### 🇬🇧 Answer

App interceptor: once per call, no redirects. Network interceptor: every physical HTTP, sees redirects/retries. Auth=app; raw logging=network.

**What interviewers probe deeper:**
- Authenticator for 401 refresh
- cache-control via interceptor
- interceptor ordering

#### 🪤 Trap / common wrong answer

> Adding Authorization in network interceptor — doesn't get added for cached responses.

#### 🔗 Follow-up questions

- *Authenticator for 401 refresh?*
- *cache-control via interceptor?*
- *interceptor ordering?*

---

### Q048. Access token expire xử lý thế nào để tránh race condition và infinite refresh loop?
**EN:** How would you optimize access-token expiration refresh?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#networking) — 2024, ✅ high-confidence
**Quote:** *"How would optimize the handling of access token expiration?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-08-networking.md](../../week-2/day-08-networking.md)

#### 🇻🇳 Trả lời

Dùng Authenticator (chạy 1 lần cho 401), synchronize/mutex để chỉ 1 refresh chạy. Nhiều request đồng thời đợi. Nếu refresh fail → logout, không retry.

**Điểm interviewer hay đào sâu:**
- request.header("Authorization") null-check
- exponential backoff for 5xx
- token storage EncryptedSharedPreferences

#### 🇬🇧 Answer

Use OkHttp Authenticator (triggers on 401) + Mutex so only one refresh runs; queue retries; on refresh fail logout — no infinite loop.

**What interviewers probe deeper:**
- request.header("Authorization") null-check
- exponential backoff for 5xx
- token storage EncryptedSharedPreferences

#### 🪤 Trap / common wrong answer

> Refresh in interceptor + Authenticator both — double refresh race.

#### 🔗 Follow-up questions

- *request.header("Authorization") null-check?*
- *exponential backoff for 5xx?*
- *token storage EncryptedSharedPreferences?*

---

### Q049. Retrofit design pattern gì? Suspend function support thế nào?
**EN:** What design pattern does Retrofit use? How is suspend supported?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#networking) — 2024, ✅ high-confidence
**Quote:** *"What design pattern does Retrofit use?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-08-networking.md](../../week-2/day-08-networking.md)

#### 🇻🇳 Trả lời

Proxy + Factory + Builder. Suspend: Retrofit tự nhận Continuation param, dùng CallAdapter.Factory wrap qua suspend-friendly adapter (built-in since 2.6).

**Điểm interviewer hay đào sâu:**
- converter factory (Moshi/kotlinx)
- @Streaming for downloads
- typed error body via converter

#### 🇬🇧 Answer

Proxy (dynamic) + Factory + Builder. Suspend uses the suspend-aware CallAdapter since Retrofit 2.6.

**What interviewers probe deeper:**
- converter factory (Moshi/kotlinx)
- @Streaming for downloads
- typed error body via converter

#### 🪤 Trap / common wrong answer

> Declaring Deferred<T> return — needs explicit CoroutineCallAdapterFactory.

#### 🔗 Follow-up questions

- *converter factory (Moshi/kotlinx)?*
- *@Streaming for downloads?*
- *typed error body via converter?*

---

### Q050. HTTP Request vs Long-Polling vs WebSocket vs SSE — chọn cái nào khi?
**EN:** HTTP Request vs HTTP Long-Polling vs WebSocket vs SSE — trade-offs?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-system-design) — 2024, ✅ high-confidence
**Quote:** *"HTTP Request vs HTTP Long-Polling vs WebSocket vs Server-Sent Events"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-08-networking.md](../../week-2/day-08-networking.md)

#### 🇻🇳 Trả lời

Req/res: cache tốt, không realtime. Long-poll: block connection, scalability thấp. WebSocket: bi-directional, chat/VoIP signaling. SSE: server→client đơn chiều, không bi-dir, dễ debug.

**Điểm interviewer hay đào sâu:**
- heartbeat/ping-pong
- backoff reconnect
- graceful degradation to polling

#### 🇬🇧 Answer

Req/res cacheable; long-poll holds conn; WebSocket bi-dir (chat/signaling); SSE one-way server→client, simpler.

**What interviewers probe deeper:**
- heartbeat/ping-pong
- backoff reconnect
- graceful degradation to polling

#### 🪤 Trap / common wrong answer

> Using WebSocket when SSE suffices — complex reconnection logic.

#### 🔗 Follow-up questions

- *heartbeat/ping-pong?*
- *backoff reconnect?*
- *graceful degradation to polling?*

---

### Q051. OkHttp HTTP caching — Cache-Control, ETag hoạt động thế nào ở client?
**EN:** Explain OkHttp HTTP caching — Cache-Control, ETag?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-libraries) — 2024, ✅ high-confidence
**Quote:** *"OkHttp - HTTP Caching"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-08-networking.md](../../week-2/day-08-networking.md)

#### 🇻🇳 Trả lời

Setup OkHttpClient.cache(Cache(dir, size)). Server gửi Cache-Control: max-age → serve from cache. ETag → If-None-Match conditional. Override với CacheControl.FORCE_NETWORK/FORCE_CACHE.

**Điểm interviewer hay đào sâu:**
- Response.cacheResponse vs networkResponse
- Vary header gotchas
- OkHttp 5 cache thread

#### 🇬🇧 Answer

Cache(dir, size) in builder; Cache-Control/max-age for TTL; ETag for 304 conditional; FORCE_CACHE/FORCE_NETWORK override per req.

**What interviewers probe deeper:**
- Response.cacheResponse vs networkResponse
- Vary header gotchas
- OkHttp 5 cache thread

#### 🪤 Trap / common wrong answer

> Server sending no-store — OkHttp won't cache even with disk cache set.

#### 🔗 Follow-up questions

- *Response.cacheResponse vs networkResponse?*
- *Vary header gotchas?*
- *OkHttp 5 cache thread?*

---

### Q052. Grab giảm payload mobile API thế nào? Techniques nào áp dụng ở client Android?
**EN:** How to reduce mobile API payloads client-side?

**Source:** [Grab Engineering blog](https://engineering.grab.com/art-of-sending-less) — 2024, ⚠️ medium-confidence
**Quote:** *"The art of sending less: reducing mobile API payloads without breaking clients (Grab Engineering)"*
**Asked at:** Grab
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-08-networking.md](../../week-2/day-08-networking.md)

#### 🇻🇳 Trả lời

Protobuf/gRPC thay JSON, field mask, delta sync, Brotli/Gzip, binary enum thay string. Client: streaming parse (Moshi stream), preload minimal fields, lazy fetch detail.

**Điểm interviewer hay đào sâu:**
- gRPC Android perf
- schema evolution
- client version header

#### 🇬🇧 Answer

Protobuf/gRPC, field mask, delta sync, Brotli/Gzip, binary enums; client streaming parse, lazy detail fetch.

**What interviewers probe deeper:**
- gRPC Android perf
- schema evolution
- client version header

#### 🪤 Trap / common wrong answer

> Breaking older clients when dropping JSON fields — need field mask / optional.

#### 🔗 Follow-up questions

- *gRPC Android perf?*
- *schema evolution?*
- *client version header?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 6/6 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
