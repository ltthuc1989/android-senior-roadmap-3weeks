# System Design Framework (Mobile)

> Framework 60p + 5 case templates. Dùng làm checklist mỗi khi pv system design.

## 🧭 60-min Framework

```
┌──────────────────────────────────────────────────┐
│ 1. Clarify Requirements      5 min               │
│    - Functional (what features)                  │
│    - Non-functional (scale, latency, offline)    │
│    - Out of scope                                │
├──────────────────────────────────────────────────┤
│ 2. API Design                10 min              │
│    - REST endpoints                              │
│    - Real-time protocol (WS/SSE/gRPC)            │
│    - Request/response shape                      │
├──────────────────────────────────────────────────┤
│ 3. Data Model                10 min              │
│    - Server entities (conceptual)                │
│    - Client Room entities                        │
│    - Index + relations                           │
├──────────────────────────────────────────────────┤
│ 4. Client Architecture       15 min              │
│    - Layer: UI / Domain / Data                   │
│    - State flow                                  │
│    - Offline strategy                            │
│    - Caching + sync                              │
├──────────────────────────────────────────────────┤
│ 5. Scale & Edge Cases        15 min              │
│    - Mobile constraints: battery, bandwidth      │
│    - Server scale concept (don't deep dive)      │
│    - Failure modes                               │
├──────────────────────────────────────────────────┤
│ 6. Trade-offs                5 min               │
│    - Decision table                              │
│    - Alternative considered                      │
└──────────────────────────────────────────────────┘
```

## ✅ Universal Checklist

Luôn hỏi/mention:
- [ ] Scale: MAU, DAU, concurrent users
- [ ] Latency target
- [ ] Offline behavior
- [ ] Battery impact
- [ ] Error handling
- [ ] Observability (crash, analytics)
- [ ] Security (auth, PII, pinning)
- [ ] A/B testing hook
- [ ] Platform parity (iOS)

---

## 📋 Case 1: Chat (Grab Chat)
→ Full details ở [day-18-sysdesign-chat.md](../week-3/day-18-sysdesign-chat.md)

Key talking points:
- WebSocket vs alternatives
- Local-first + Room single source of truth
- Offline queue + clientMsgId dedupe
- At-least-once delivery
- Delivery receipts (sent/delivered/read)
- Push fallback FCM

---

## 📋 Case 2: Feed (Instagram / TikTok)

### Requirements
- Infinite scroll
- Pull-to-refresh
- Video autoplay
- Like/comment/share
- Offline view recent cache

### API
```
GET /feed?cursor={id}&limit=20
GET /posts/{id}
POST /posts/{id}/like
POST /posts/{id}/comments
```

### Client arch
- Paging 3 library: `PagingSource` → `Pager` → `PagingData` → `LazyColumn`
- `RemoteMediator` for network + DB combined pagination
- ExoPlayer pool for video (preload next 2, recycle)
- Image: Coil with disk + memory cache, hardware bitmap

### Scale
- Prefetch N+1 page
- Image: WebP/AVIF, multiple resolutions (CDN pick based on device)
- Video: HLS adaptive bitrate
- Battery: pause autoplay on wifi off or low-battery mode

---

## 📋 Case 3: Map / Ride-hailing
→ Full details ở [day-19-sysdesign-ride.md](../week-3/day-19-sysdesign-ride.md)

Key talking points:
- WebSocket for driver location
- Geohash sharding
- Interpolate location between updates (animate smooth)
- ForegroundService for driver location
- Battery: adaptive frequency

---

## 📋 Case 4: Upload (Media/Video)

### Requirements
- Upload image/video từ 1MB → 500MB
- Resume on network drop
- Background upload
- Progress tracking
- Multiple concurrent uploads

### Architecture
```
MediaUploader (WorkManager Worker)
  ↓
1. Chunk file (e.g., 5MB chunks)
2. POST /upload/init → uploadId
3. For each chunk: POST /upload/{uploadId}/chunk?index=i
4. POST /upload/{uploadId}/complete
```

### Why chunked?
- Resume: client know last successful chunk
- Parallelism: upload chunks simultaneously
- Memory: never load whole file

### Edge cases
- Pause/resume: persist uploadId + chunks state in Room
- Network change: WorkManager constraint `UNMETERED` optional
- Expired upload session: handle 410 → re-init
- Backend: validate chunk size + checksum

---

## 📋 Case 5: Payment / Wallet
→ Details ở [day-19-sysdesign-ride.md](../week-3/day-19-sysdesign-ride.md)

Key points:
- Idempotency key per transaction
- Biometric unlock keystore key
- Cert pinning + Play Integrity
- Local state always eventual consistent với server
- Receipt signature verification
- Retry via WorkManager with same idempotency key

---

## 🎙️ Communication pattern

```
"Let me clarify requirements first..." (lead)
"If I understand correctly, we have 100M users..."
"What's the target latency?"
"Should we support offline?"
"Let me think out loud..."
"I'd start with REST + WebSocket. Here's why..."
"For offline, I'd use Room as single source of truth..."
"Trade-off: we gain X but sacrifice Y. I'd pick X because..."
"Let me draw the architecture..." (vẽ)
"Any specific area you'd like me to deep dive?" (invite feedback)
```

## 🚫 Common mistakes

1. Jump to solution without clarifying
2. Over-engineer: discuss microservices scale when mobile client role
3. Ignore mobile constraints: battery, offline, bandwidth
4. No trade-off discussion — present ONE solution as if only option
5. Draw messy, redraw multiple times — plan first
6. Silent for 2+ minutes → interviewer anxiety
7. Not invite Q — "any concern?" every 15 min

## 🔗 Resources

- [Hello Interview — Mobile System Design](https://www.hellointerview.com)
- [Alex Xu — System Design Vol 2](https://www.amazon.com/System-Design-Interview-Insiders-Second/dp/1736049119)
- [Grab Engineering blog](https://engineering.grab.com)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
