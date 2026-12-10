# Day 00 — Grab Engineering Blog Pre-Read ⚠️ BẮT BUỘC TRƯỚC DAY 01

> **Thời lượng:** 2-3h | **Mục tiêu:** Nạp "proper nouns" Grab-specific để thả vào pv chat/VoIP system design.

## 🎯 Vì sao Day 00?

Grab interview rất ấn tượng khi candidate biết **gọi tên hạ tầng của họ**: "Hermes TCP gateway", "Message Center ack-replay", "Project Bonsai". Đọc trước các bài blog signature → biết vocab → câu trả lời system design nghe nội bộ chứ không chung chung.

---

## 📚 7 bài must-read

### 1. Running Message Center service on cloud
> **URL:** https://engineering.grab.com/running-message-center-service-on-cloud (search "Grab Message Center")

**TL;DR (3 câu):**
- Message Center là chat backbone của Grab, phục vụ hàng trăm triệu message/ngày.
- Dùng **Hermes** (TCP persistent gateway) để duy trì socket → giảm battery + bandwidth so với HTTP polling.
- Lưu `user-events` ở DynamoDB với **idempotent eventID** + **SQS delay queue** để retry/ack-replay bền.

**5 talking points pv:**
1. "Persistent TCP gateway (giống Hermes của Grab) giảm handshake overhead so với reconnect HTTP."
2. "Delivery guarantee: `eventID` idempotent cho phép client ack-replay mà không duplicate."
3. "SQS delay queue để schedule retry khi ack không về sau timeout."
4. "Fan-out group chat qua pub/sub; store-then-forward khi receiver offline."
5. "Message ordering đảm bảo qua server-assigned `seq` number; gap detection trên client để resync."

---

### 2. App Stability at scale with a layered defense
> **URL:** https://engineering.grab.com/app-stability-at-scale

**TL;DR:**
- Super app Grab = 100+ module → 1 crash có thể chết toàn app nếu không isolation.
- **Layered defense**: module-level try/catch → feature flag kill-switch → remote config disable → staged rollout → monitoring alert.
- Mỗi module có owner + health metric riêng; crash vượt threshold → auto rollback via Remote Config.

**5 talking points:**
1. "Multi-layer error boundary: try/catch quanh module entry → fallback UI → kill-switch via Remote Config."
2. "Crashlytics custom keys để group crash theo module + feature flag state."
3. "ANR rate + crash-free session rate là 2 health signal chính."
4. "Staged rollout: 1% → 5% → 20% → 50% → 100% với auto-halt nếu vitals xấu."
5. "Post-mortem template: timeline, root cause, blast radius, mitigation, prevention."

---

### 3. Modularisation at scale
> **URL:** https://engineering.grab.com/modularisation-at-scale

**TL;DR:**
- Grab app có 100+ Gradle module; monorepo.
- Dùng **convention plugins** (buildSrc / composite build) để chuẩn hoá cấu hình module.
- Dependency graph check: feature module KHÔNG import feature module khác (chỉ qua `:api` module).

**5 talking points:**
1. "Dependency rule: `:feature` → `:feature-api` ← `:feature` khác (inversion qua interface module)."
2. "Convention plugin trong `build-logic/` applies `android-library`, `compose`, `hilt` chuẩn."
3. "`:core` modules (network, database, ui) ở đáy; `:feature` ở giữa; `:app` ở đỉnh."
4. "Build time tối ưu qua config cache, build cache, parallel execution."
5. "Module ownership: 1 team own 1 feature module end-to-end (code + CI + metric)."

---

### 4. Project Bonsai — App size reduction
> **URL:** search "Grab Project Bonsai app size" trên engineering.grab.com

**TL;DR:**
- App size Grab vượt 100MB → giảm user install rate ở emerging markets (data mobile đắt).
- **Project Bonsai** cắt ~30% size qua: image optimization (WebP), R8 full mode, dynamic feature delivery, resource shrinking, native lib stripping.

**5 talking points:**
1. "WebP thay PNG/JPG giảm 25-35% size image."
2. "R8 full mode (bỏ `android.enableR8.fullMode=false`) obfuscate + shrink mạnh hơn."
3. "Dynamic feature module: download on-demand thay vì bundle vào base APK."
4. "Resource shrinking + `shrinkResources true` loại unused string/drawable."
5. "Native lib: ship chỉ `arm64-v8a` (không ship x86, armeabi-v7a), APK split per ABI."

---

### 5. R8 at scale
> **URL:** search "Grab R8 at scale shrinking" trên engineering.grab.com

**TL;DR:**
- R8 default mode đủ cho app nhỏ, nhưng full mode + custom rules cần careful setup ở scale Grab.
- Keep rules cho reflection, serialization, JNI phải precise — không dùng blanket `-keep class **`.
- Build time trade-off: R8 full mode chậm hơn 2-3x nhưng APK nhỏ hơn 15-20%.

**5 talking points:**
1. "R8 full mode cần test kỹ với reflection libs (Gson, Moshi, Retrofit)."
2. "`@Keep` annotation thay cho `-keep` ProGuard rules khi có thể."
3. "R8 trace-reference tool để debug missing rules."
4. "Build variants: `release` dùng R8 full, `debug` skip để iter nhanh."
5. "APK size diff mỗi PR qua size-tracking tool trong CI."

---

### 6. TLRU image cache
> **URL:** search "Grab TLRU cache image" trên engineering.grab.com

**TL;DR:**
- LRU cache thường có vấn đề: hot image bị evict khi stream lớn (ví dụ: scroll feed liên tục).
- **TLRU (Time-aware LRU)** thêm TTL per entry → refresh mới evict, protect "warm" entries lâu không truy cập.
- Dùng cho avatar + conversation thumbnail trong chat.

**5 talking points:**
1. "LRU fail khi stream data > cache size (cache thrashing)."
2. "TLRU = LRU + TTL per entry, protect lâu-không-dùng nhưng-vẫn-valid."
3. "Coil/Glide memory cache có thể customize với TLRU-style eviction."
4. "Avatar images cache lâu (TTL 1 ngày); banner cache ngắn (TTL 1h)."
5. "Monitor cache hit rate qua Firebase Performance custom trace."

---

### 7. Art of sending less — Bandwidth optimization
> **URL:** search "Grab art of sending less" trên engineering.grab.com

**TL;DR:**
- Mobile network VN/SEA không ổn định → mỗi byte matter.
- Techniques: Protobuf thay JSON (~60% nhỏ hơn), delta sync thay full refresh, gzip compression, batch request, request coalescing.

**5 talking points:**
1. "Protobuf (binary) giảm payload 60% so với JSON trên API high-frequency."
2. "Delta sync: client gửi `lastSyncTime`, server trả changes sau mốc đó."
3. "Request batching: gom 10 event thành 1 POST trong 2s window."
4. "gRPC HTTP/2 multiplexing: multiple RPC trên 1 connection."
5. "Response caching với ETag để skip download khi content không đổi."

---

## 🗂️ Cheatsheet — Proper nouns thả vào pv

| Thuật ngữ | Context dùng |
|-----------|--------------|
| **Hermes** | TCP persistent gateway cho chat/push |
| **Message Center** | Chat backbone service của Grab |
| **Hedwig** | Push notification service (name từ Grab blog nếu có) |
| **user-events** | DynamoDB table lưu event stream |
| **SQS delay queue** | Retry/schedule ack-replay |
| **eventID (idempotent)** | Dedup message ở client + server |
| **seq number** | Server-assigned, dùng gap detection |
| **Project Bonsai** | App size reduction initiative |
| **TLRU cache** | Time-aware LRU, image caching |
| **Layered defense** | Multi-layer error boundary architecture |
| **R8 full mode** | Aggressive obfuscation + shrinking |

> **Luyện tập:** Trong 1 câu system design trả lời, thả ít nhất **2 proper nouns**. Ví dụ: "Đây là pattern giống Hermes của Grab — persistent TCP gateway với idempotent eventID để retry an toàn."

---

## 💻 Bài tập (30p)

1. Viết 3-paragraph summary architecture Message Center bằng words của bạn.
2. Vẽ sequence diagram: user A gửi message → server → user B (offline) → user B online nhận.
3. List 5 câu hỏi follow-up interviewer có thể hỏi về Message Center → chuẩn bị answer.

## ✅ Checkpoint

- [ ] Đọc hết 7 bài, note takeaways
- [ ] Cheatsheet proper nouns in-print để ôn mỗi sáng
- [ ] Vẽ được sequence diagram chat cơ bản
- [ ] Có 5 talking points sẵn cho mỗi bài

## 🔗 Resources

- [Grab Engineering Blog home](https://engineering.grab.com)
- [Grab tech talks YouTube](https://www.youtube.com/@GrabTech)
- [Grab Open Source](https://github.com/grab)
- Fallback nếu bài gốc 404: search "site:engineering.grab.com <topic>"
