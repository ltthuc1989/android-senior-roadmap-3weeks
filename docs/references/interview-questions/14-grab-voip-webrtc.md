# Grab Interactive Comms — VoIP & WebRTC

*VoIP signaling, WebRTC flow, Telecom API, ANR patterns.*

**Questions:** 12

← [Back to index](README.md) | [Repo root](../../../README.md)

---

> ⚠️ **Confidence disclaimer:** Grab Interactive Communications does NOT publicly document its interview question bank. The questions below are **canon-plus-context**: anchored on Android Telecom API docs, WebRTC specification, RFC 8839, and Grab Engineering blog posts (Hermes, Message Center, Hedwig). They are technically grounded and aligned with the product the team ships — **not direct quotes** from Blind/Glassdoor threads. Treat as "the right questions to practice" not "the exact questions Grab asked candidate X."

---

### Q097. WebRTC gồm những protocol gì? Luồng từ offer→answer→media establish ra sao?
**EN:** What are WebRTC's main protocols and the offer/answer/ICE flow?

**Source:** [Standard Android interview canon](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity) — 2024, ✅ high-confidence
**Quote:** *"WebRTC connectivity — SDP negotiates session; ICE handles NAT traversal (MDN)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

SDP: session params (codec, media). ICE: NAT traversal (STUN get public addr, TURN relay nếu symmetric NAT). DTLS: encrypt media. SRTP: media transport. Flow: createOffer → setLocalDescription → signal qua backend → setRemoteDescription → createAnswer ↩ → ICE candidate trickle.

**Điểm interviewer hay đào sâu:**
- Trickle ICE vs vanilla
- TURN credentials auth
- signaling via WebSocket vs gRPC

#### 🇬🇧 Answer

SDP negotiates codecs/media; ICE does NAT (STUN/TURN); DTLS encrypts; SRTP transports. Flow: createOffer→setLocal→signal→remote setRemote→createAnswer→trickle ICE.

**What interviewers probe deeper:**
- Trickle ICE vs vanilla
- TURN credentials auth
- signaling via WebSocket vs gRPC

#### 🪤 Trap / common wrong answer

> Adding ICE candidates before setRemoteDescription — crashes.

#### 🔗 Follow-up questions

- *Trickle ICE vs vanilla?*
- *TURN credentials auth?*
- *signaling via WebSocket vs gRPC?*

---

### Q098. PeerConnection trên Android — observer callback nào cần handle? Lifecycle PeerConnectionFactory thế nào?
**EN:** Android PeerConnection observer callbacks and PeerConnectionFactory lifecycle?

**Source:** [Standard Android interview canon](https://webrtc.googlesource.com/src/+/HEAD/sdk/android/api/org/webrtc/PeerConnection.java) — 2024, ✅ high-confidence
**Quote:** *"Android WebRTC PeerConnection reference"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Observer: onSignalingChange, onIceCandidate, onIceConnectionChange, onAddStream/onAddTrack, onDataChannel. Factory tạo 1 lần (nặng JNI), dispose() khi app exit.

**Điểm interviewer hay đào sâu:**
- SurfaceViewRenderer release()
- audio device module choice
- VideoCapturer release

#### 🇬🇧 Answer

Observer: onSignalingChange / onIceCandidate / onIceConnectionChange / onAddTrack / onDataChannel. Factory expensive; create once; dispose() on exit.

**What interviewers probe deeper:**
- SurfaceViewRenderer release()
- audio device module choice
- VideoCapturer release

#### 🪤 Trap / common wrong answer

> Tạo PeerConnectionFactory mỗi call — leak native memory.

#### 🔗 Follow-up questions

- *SurfaceViewRenderer release()?*
- *audio device module choice?*
- *VideoCapturer release?*

---

### Q099. STUN vs TURN — khi nào bắt buộc TURN? Trade-off cost + latency?
**EN:** STUN vs TURN — when is TURN required? Trade-offs?

**Source:** [Standard Android interview canon](https://rfc-editor.org/rfc/rfc8839) — 2023, ✅ high-confidence
**Quote:** *"RFC 8839 — SDP Offer/Answer for ICE"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

STUN: discover public addr (nhẹ). TURN: relay media qua server, cần khi symmetric NAT hoặc firewall block. Cost: TURN tốn băng thông server. Latency: thêm 1 hop.

**Điểm interviewer hay đào sâu:**
- ICE restart on network change
- TURN over TCP/TLS 443 for strict firewall
- credential rotation

#### 🇬🇧 Answer

STUN discovers public addr; TURN relays media when symmetric NAT/firewall; TURN costs server bandwidth + one extra hop latency.

**What interviewers probe deeper:**
- ICE restart on network change
- TURN over TCP/TLS 443 for strict firewall
- credential rotation

#### 🪤 Trap / common wrong answer

> Thinking TURN always used — most P2P calls just need STUN.

#### 🔗 Follow-up questions

- *ICE restart on network change?*
- *TURN over TCP/TLS 443 for strict firewall?*
- *credential rotation?*

---

### Q100. Android ConnectionService — role gì trong VoIP app? Khi nào implement?
**EN:** What is Android ConnectionService and when to implement it?

**Source:** [Standard Android interview canon](https://developer.android.com/reference/android/telecom/ConnectionService) — 2024, ✅ high-confidence
**Quote:** *"ConnectionService: abstract service implemented by apps that make phone calls (VoIP or otherwise) and want to integrate into the system calling experience."*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Integration với Telecom framework (native dialer UI, headset button, Do Not Disturb). Phải register PhoneAccount; implement onCreateIncomingConnection/onCreateOutgoingConnection. Ưu điểm: hệ thống xử lý audio routing, interrupt khi cellular call đến.

**Điểm interviewer hay đào sâu:**
- Core-Telecom Jetpack 2024+
- SelfManaged vs Managed
- foregroundService + telecom integration

#### 🇬🇧 Answer

Hook VoIP into system dialer UI, headset, DnD. Register PhoneAccount; implement onCreateIncoming/Outgoing Connection. OS manages audio focus + cellular interrupts.

**What interviewers probe deeper:**
- Core-Telecom Jetpack 2024+
- SelfManaged vs Managed
- foregroundService + telecom integration

#### 🪤 Trap / common wrong answer

> Rolling custom in-app dialer without ConnectionService — breaks bluetooth routing.

#### 🔗 Follow-up questions

- *Core-Telecom Jetpack 2024+?*
- *SelfManaged vs Managed?*
- *foregroundService + telecom integration?*

---

### Q101. Audio focus trong VoIP call — khi cellular call tới xử lý sao để không overlap?
**EN:** Audio focus in VoIP — handle incoming cellular interruption?

**Source:** [Standard Android interview canon](https://developer.android.com/develop/connectivity/telecom) — 2024, ✅ high-confidence
**Quote:** *"Telecom routes calls between ConnectionService and InCallService"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Request AUDIOFOCUS_GAIN với usage VOICE_COMMUNICATION. OnAudioFocusChange: LOSS_TRANSIENT → pause/mute + holdWebRTC. Khi cellular kết thúc, GAIN lại. Nếu dùng ConnectionService, Telecom handle auto.

**Điểm interviewer hay đào sâu:**
- AudioManager.setMode(MODE_IN_COMMUNICATION)
- Bluetooth SCO routing
- echo cancellation profile

#### 🇬🇧 Answer

Request AUDIOFOCUS_GAIN (VOICE_COMMUNICATION); on LOSS_TRANSIENT pause/hold; resume on GAIN. ConnectionService delegates this to Telecom.

**What interviewers probe deeper:**
- AudioManager.setMode(MODE_IN_COMMUNICATION)
- Bluetooth SCO routing
- echo cancellation profile

#### 🪤 Trap / common wrong answer

> Playing audio while on cellular call — poor UX + policy issue.

#### 🔗 Follow-up questions

- *AudioManager.setMode(MODE_IN_COMMUNICATION)?*
- *Bluetooth SCO routing?*
- *echo cancellation profile?*

---

### Q102. CallKit (iOS) tương đương trên Android là gì? Design incoming call UI chạy khi device locked.
**EN:** Android equivalent of iOS CallKit — incoming call UI on locked device?

**Source:** [Standard Android interview canon](https://developer.android.com/develop/connectivity/telecom) — 2024, ✅ high-confidence
**Quote:** *"Telecom framework overview"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Không có tương đương 1:1. Combo: Telecom ConnectionService (SelfManaged) + full-screen intent notification (USE_FULL_SCREEN_INTENT permission API 34+) + high-importance channel. FCM data msg wake app, native UI hoặc hệ thống.

**Điểm interviewer hay đào sâu:**
- high-priority FCM to wake
- Core-Telecom addIncomingCall
- CallStyle Notification

#### 🇬🇧 Answer

No 1:1 analog. Use Telecom SelfManaged ConnectionService + full-screen intent (USE_FULL_SCREEN_INTENT perm API 34+) + high-importance channel + FCM wake.

**What interviewers probe deeper:**
- high-priority FCM to wake
- Core-Telecom addIncomingCall
- CallStyle Notification

#### 🪤 Trap / common wrong answer

> Relying only on full-screen intent — OEM aggressive battery optimization kills.

#### 🔗 Follow-up questions

- *high-priority FCM to wake?*
- *Core-Telecom addIncomingCall?*
- *CallStyle Notification?*

---

### Q103. Network change (WiFi→4G) trong call — ICE restart thế nào?
**EN:** Network change during call — how to ICE restart?

**Source:** [Standard Android interview canon](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols) — 2024, ✅ high-confidence
**Quote:** *"WebRTC protocols (MDN)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

ConnectivityManager.NetworkCallback detect change → gọi peerConnection.restartIce() (M80+) hoặc createOffer({iceRestart:true}) → signal lại → re-negotiate candidates. Giữ media freeze thay vì disconnect.

**Điểm interviewer hay đào sâu:**
- linkProperties monitoring
- mobile data saver flag
- bitrate adaptation

#### 🇬🇧 Answer

NetworkCallback → peerConnection.restartIce() or createOffer({iceRestart:true}) → signal + re-gather candidates; freeze media not disconnect.

**What interviewers probe deeper:**
- linkProperties monitoring
- mobile data saver flag
- bitrate adaptation

#### 🪤 Trap / common wrong answer

> Tearing down + recreating PeerConnection on every change — user loses call.

#### 🔗 Follow-up questions

- *linkProperties monitoring?*
- *mobile data saver flag?*
- *bitrate adaptation?*

---

### Q104. Codec audio cho VoIP driver-passenger: Opus vs G.711 — chọn thế nào?
**EN:** Opus vs G.711 for driver-passenger VoIP — how to choose?

**Source:** [Standard Android interview canon](https://datatracker.ietf.org/doc/html/rfc6716) — 2024, ⚠️ medium-confidence
**Quote:** *"RFC 6716 — Opus audio codec"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Opus default WebRTC: adaptive 6-510kbps, FEC, PLC, chống packet loss, chất lượng cao ở low bandwidth. G.711 narrowband 64kbps, PSTN compat. Driver 3G/4G không ổn → Opus.

**Điểm interviewer hay đào sâu:**
- DTX for silence suppression
- AEC/NS on mobile
- fallback to PSTN leg

#### 🇬🇧 Answer

Opus (default WebRTC): adaptive 6-510kbps, FEC/PLC, robust to loss. G.711 fixed 64kbps for PSTN. Choose Opus for mobile unreliable networks.

**What interviewers probe deeper:**
- DTX for silence suppression
- AEC/NS on mobile
- fallback to PSTN leg

#### 🪤 Trap / common wrong answer

> Fixed bitrate on mobile — causes dropouts under congestion.

#### 🔗 Follow-up questions

- *DTX for silence suppression?*
- *AEC/NS on mobile?*
- *fallback to PSTN leg?*

---

### Q105. Debug call quality issues ở client — metric nào thu thập, tools nào?
**EN:** Debug call quality — client metrics and tools?

**Source:** [Standard Android interview canon](https://getstream.io/resources/projects/webrtc/platforms/android-kotlin/) — 2024, ⚠️ medium-confidence
**Quote:** *"WebRTC Android Kotlin guide (getStream)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

RTCStats: roundTripTime, packetLost, jitter, codec, bitrate, nackCount, audioLevel. Capture periodic → analytics. Dev: chrome://webrtc-internals equivalent, Perfetto audio trace.

**Điểm interviewer hay đào sâu:**
- correlate MOS score with stats
- server-side SFU stats
- outlier detection

#### 🇬🇧 Answer

RTCStats: RTT, packet loss, jitter, codec, bitrate, NACK, audio level. Export periodic to analytics; dev: WebRTC trace, Perfetto audio.

**What interviewers probe deeper:**
- correlate MOS score with stats
- server-side SFU stats
- outlier detection

#### 🪤 Trap / common wrong answer

> Only logging final state — missing 10s pre-drop stats.

#### 🔗 Follow-up questions

- *correlate MOS score with stats?*
- *server-side SFU stats?*
- *outlier detection?*

---

### Q106. Grab VoIP driver-passenger: tại sao không dùng PSTN mà dùng WebRTC? Trade-off nào?
**EN:** Why WebRTC over PSTN for driver-passenger call? Trade-offs?

**Source:** [Canon](https://grab.com/my/blog/driver/car/calling-without-concerns) — 2024, ⚠️ medium-confidence
**Quote:** *"In-app VoIP calling — no extra cost, works over data (Grab consumer page)"*
**Asked at:** Grab
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

WebRTC: free over data, encrypted, số ẩn (number masking tự nhiên), chất lượng tốt WiFi. PSTN fallback: khi data kém. Trade-off: WebRTC cần app foreground/wake, battery.

**Điểm interviewer hay đào sâu:**
- hybrid VoIP+PSTN design
- cost per call analysis (Twilio/Infobip)
- call establishment time target

#### 🇬🇧 Answer

WebRTC: free over data, encrypted, inherent masking, HD on WiFi. PSTN fallback for data loss. Cost: needs app alive + battery.

**What interviewers probe deeper:**
- hybrid VoIP+PSTN design
- cost per call analysis (Twilio/Infobip)
- call establishment time target

#### 🪤 Trap / common wrong answer

> No PSTN fallback — users with no data lose calling.

#### 🔗 Follow-up questions

- *hybrid VoIP+PSTN design?*
- *cost per call analysis (Twilio/Infobip)?*
- *call establishment time target?*

---

### Q107. Signaling cho VoIP qua gì? Tại sao Grab Message Center dùng TCP+gRPC thay vì raw WebSocket?
**EN:** Signaling transport for VoIP — why TCP+gRPC over raw WebSocket?

**Source:** [Grab Engineering blog](https://engineering.grab.com/message-center) — 2024, ⚠️ medium-confidence
**Quote:** *"Mobile and web clients connect to Hermes, Grab's TCP gateway service, which proxies payloads to Message Center over gRPC."*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Grab dùng TCP tới Hermes gateway → gRPC tới service. gRPC: schema evolution tốt, bi-stream, HTTP/2 mux. WebSocket: text-first, không schema. Reuse Hermes cho chat + call signaling.

**Điểm interviewer hay đào sâu:**
- signaling vs media transport separation
- connection sharing
- mobile radio state RRC

#### 🇬🇧 Answer

Grab: TCP→Hermes→gRPC. gRPC: schema evolution, bi-directional streams, HTTP/2 mux; reused for chat + signaling. WebSocket lacks schema.

**What interviewers probe deeper:**
- signaling vs media transport separation
- connection sharing
- mobile radio state RRC

#### 🪤 Trap / common wrong answer

> Running two separate socket stacks for chat + VoIP — duplicate reconnect logic.

#### 🔗 Follow-up questions

- *signaling vs media transport separation?*
- *connection sharing?*
- *mobile radio state RRC?*

---

### Q108. VoIP call trên Doze mode / background — làm sao đảm bảo incoming call không miss?
**EN:** Ensuring incoming VoIP call delivered in Doze / background?

**Source:** [Standard Android interview canon](https://developer.android.com/training/monitoring-device-state/doze-standby) — 2024, ✅ high-confidence
**Quote:** *"Doze and App Standby constraints"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

High-priority FCM data msg (whitelist khỏi Doze), wake app, start foreground service với type=phoneCall. Request REQUEST_IGNORE_BATTERY_OPTIMIZATIONS cho driver app. OEM (Xiaomi, Oppo) battery saver vẫn kill — guide user.

**Điểm interviewer hay đào sâu:**
- foregroundServiceType=phoneCall API 29+
- don't-kill-my-app OEM guides
- HMS Push for Huawei

#### 🇬🇧 Answer

High-priority FCM data msg bypasses Doze; start foreground service phoneCall; may request ignore-battery-optimizations; OEM savers still kill — educate user.

**What interviewers probe deeper:**
- foregroundServiceType=phoneCall API 29+
- don't-kill-my-app OEM guides
- HMS Push for Huawei

#### 🪤 Trap / common wrong answer

> Using normal FCM priority — deferred under Doze, call missed.

#### 🔗 Follow-up questions

- *foregroundServiceType=phoneCall API 29+?*
- *don't-kill-my-app OEM guides?*
- *HMS Push for Huawei?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 12/12 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
