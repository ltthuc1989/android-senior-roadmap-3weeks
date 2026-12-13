# Day 07 — VoIP + Telecom + Number-masking (+ KMP awareness) ⚠️ CRITICAL

> **Thời lượng:** 10h (4h KMP + 6h VoIP) | **Mục tiêu:** Nạp kiến thức VoIP/WebRTC/Number-masking vì đây CHÍNH LÀ product của team Grab Interactive Communications đang tuyển.
> ⚠️ Verify report BLOCKER B1: nếu không nắm VoIP, pv Grab sẽ fail system design VoIP case.

## 🎯 Mục tiêu học được

**VoIP (6h):**
- Core-Telecom `CallsManager` (modern Android call API)
- ConnectionService fallback (Android < 14)
- `foregroundServiceType="phoneCall"` (Android 14+)
- WebRTC: SDP offer/answer, ICE candidates, STUN/TURN
- SIP vs WebSocket signaling trade-offs
- Opus codec, DTLS-SRTP, simulcast
- High-priority FCM data push để wake app cho incoming call
- CallStyle notification (Android 12+)
- **Number-masking architecture**: proxy, mapping table, TTL, CDR, PII handling

**KMP (4h, compressed):**
- `expect`/`actual`, source sets
- Khi KMP worth (MoMo use case)
- Compose Multiplatform awareness

## 🆕 What's new 2024-2026

| Khái niệm | Trạng thái |
|-----------|-----------|
| `androidx.core.telecom` (Core-Telecom) | **Stable 2024** — API modern cho calling app |
| `foregroundServiceType="phoneCall"` | **Bắt buộc Android 14+** cho ongoing call |
| CallStyle notification | Android 12+, UI chuẩn cho incoming/ongoing call |
| High-priority FCM data | Push qua `priority: "high"` + data-only để wake Doze |
| WebRTC M120+ | Modern simulcast, SVC codec, H.265 |
| CMP iOS 1.8+ | Stable (Compose Multiplatform iOS) |
| Android 15 `BIND_TELECOM_CONNECTION_SERVICE` changes | Permission tightening |

---

## 📚 PHẦN 1 — KMP compressed (07:00–11:00, 4h)

### 1.1 KMP overview (45p)

- KMP = share Kotlin code giữa Android, iOS, Desktop, Web, JVM.
- iOS compile qua Kotlin/Native → `.framework`.
- Android compile qua Kotlin/JVM → `.aar`.
- **Không** share UI mặc định (dùng Compose Multiplatform nếu muốn).

### 1.2 expect/actual (45p)

```kotlin
// commonMain
expect class Platform() {
    val name: String
}

// androidMain
actual class Platform actual constructor() {
    actual val name: String = "Android ${Build.VERSION.SDK_INT}"
}

// iosMain
actual class Platform actual constructor() {
    actual val name: String = UIDevice.currentDevice.systemName
}
```

### 1.3 Source set hierarchy (30p)

```
commonMain
├── androidMain
├── iosMain (common for iosArm64, iosX64, iosSimulatorArm64)
│   ├── iosArm64Main
│   ├── iosX64Main
│   └── iosSimulatorArm64Main
└── jvmMain (optional)
```

### 1.4 Networking với Ktor + Compose Multiplatform (30p)

```kotlin
// commonMain
class ChatApi(private val client: HttpClient) {
    suspend fun fetchMessages(convId: String): List<MessageDto> =
        client.get("$BASE_URL/chat/$convId/messages").body()
}

expect fun provideHttpClient(): HttpClient
```

```kotlin
// commonMain/composeApp
@Composable
fun App() { MaterialTheme { Text("Hello from CMP") } }

// iosMain
fun MainViewController() = ComposeUIViewController { App() }
```

### 1.5 Khi nào KMP worth? Khi nào không? (30p)

**Worth khi:**
- Có team iOS + Android muốn share business logic (MoMo, Netflix, Philips)
- Logic phức tạp, nhiều edge case (payment, state machine)

**KHÔNG worth khi:**
- Team chỉ có Android, không có iOS dev
- UI quá platform-specific (native UX)
- Legacy codebase quá lớn không migrate được
- Project nhỏ, team solo

> **Grab context:** Grab chủ yếu native Android + native iOS. Khi pv Grab, KMP là "aware, có hiểu, dùng được nếu team decide" — không expect bạn deep KMP. Khi pv **MoMo** → KMP là mandatory.

### Bài tập KMP (15p)
1. 3 trường hợp KMP worth vs 3 trường hợp không.
2. Memory model Kotlin/Native 1.7.20+ có gì mới?
3. CMP iOS stable release date?

---

## 📚 PHẦN 2 — VoIP + Telecom + Number-masking (11:00–17:00, 6h) ⚠️

### 2.1 Vì sao VoIP critical cho Grab Interactive Communications team? (15p)

Team này ship **3 product:**
1. **Real-time chat** (Day 18 cover)
2. **VoIP calling** (driver ↔ passenger, không lộ số thật)
3. **Number masking** (proxy number — bảo vệ PII)

Interviewer sẽ hỏi:
- "Design driver-passenger call với number masking end-to-end"
- "Call ringing khi app đóng — Doze mode xử lý sao?"
- "WebRTC vs SIP vs WebSocket signaling — chọn cái nào?"
- "Opus vs G.711 — trade-off?"

Nếu không nắm → **fail system design VoIP round = fail interview**.

### 2.2 Android Telecom stack (45p)

**Modern (Android 10+, khuyến nghị 2024+):** `androidx.core.telecom`

```kotlin
// build.gradle
implementation("androidx.core:core-telecom:1.0.0")
```

```kotlin
class VoipCallService : LifecycleService() {
    private val callsManager by lazy {
        CallsManager(this).apply {
            registerAppWithTelecom(
                capabilities = CAPABILITY_BASELINE or
                               CAPABILITY_SUPPORTS_VIDEO_CALLING
            )
        }
    }

    suspend fun startIncomingCall(remoteUser: String) {
        val callAttributes = CallAttributesCompat(
            displayName = remoteUser,
            address = Uri.parse("sip:$remoteUser@grab.com"),
            direction = DIRECTION_INCOMING,
            callType = CALL_TYPE_AUDIO_CALL,
            callCapabilities = SUPPORTS_SET_INACTIVE or SUPPORTS_STREAM
        )

        callsManager.addCall(
            callAttributes,
            onAnswer = { callType -> /* answer */ },
            onDisconnect = { cause -> /* hangup */ },
            onSetActive = { /* unhold */ },
            onSetInactive = { /* hold */ }
        ) {
            // CallControlScope: sendEvent, setMuted, etc.
        }
    }
}
```

**Legacy (Android < 10):** `ConnectionService` + `PhoneAccountHandle`
- More boilerplate, nhưng vẫn phải support nếu minSdk < 29.

### 2.3 Android 14+ `foregroundServiceType="phoneCall"` (30p)

Android 14 bắt buộc declare FGS type cho ongoing call:

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_PHONE_CALL" />
<uses-permission android:name="android.permission.MANAGE_OWN_CALLS" />
<uses-permission android:name="android.permission.USE_FULL_SCREEN_INTENT" />

<service
    android:name=".VoipCallService"
    android:foregroundServiceType="phoneCall"
    android:exported="false" />
```

```kotlin
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    startForeground(
        NOTIFICATION_ID,
        buildCallStyleNotification(),
        FOREGROUND_SERVICE_TYPE_PHONE_CALL
    )
    return START_NOT_STICKY
}
```

### 2.4 CallStyle notification (Android 12+) (30p)

```kotlin
val incomingCallStyle = Notification.CallStyle.forIncomingCall(
    Person.Builder().setName("Driver An").setIcon(driverIcon).build(),
    pendingIntentDecline,
    pendingIntentAnswer
)

val notification = Notification.Builder(context, CHANNEL_CALLS)
    .setContentTitle("Incoming Call")
    .setSmallIcon(R.drawable.ic_call)
    .setFullScreenIntent(fullScreenPendingIntent, true)
    .setCategory(Notification.CATEGORY_CALL)
    .setStyle(incomingCallStyle)
    .build()
```

Channel setup:
```kotlin
NotificationChannel(CHANNEL_CALLS, "Calls", NotificationManager.IMPORTANCE_HIGH).apply {
    setSound(ringtoneUri, audioAttrs)
    enableVibration(true)
    setBypassDnd(true)  // override Do Not Disturb
}
```

### 2.5 WebRTC basics (60p)

**Flow 1-1 call:**

```
A (caller)                 Signaling server              B (callee)
    |---(1) createOffer SDP--->|                             |
    |                          |---(2) relay offer---------->|
    |                          |<--(3) createAnswer SDP------|
    |<--(4) relay answer-------|                             |
    |---(5) ICE candidates----(exchange via signaling)------>|
    |<------ (media flow qua STUN/TURN relay) --------------->|
```

**SDP (Session Description Protocol):** media capability + codec negotiation.

**ICE (Interactive Connectivity Establishment):**
- **Host candidate**: direct IP
- **Server-reflexive (srflx)**: qua STUN server (biết public IP+port)
- **Relayed (relay)**: qua TURN server (fallback khi NAT nghiêm)

**STUN** (Session Traversal Utilities for NAT): hỏi "public IP tôi là gì?" — free, low cost.
**TURN** (Traversal Using Relays around NAT): relay media khi NAT symmetric block direct — tốn bandwidth server.

Rule thumb: ~85% call đi direct hoặc STUN, ~15% phải TURN.

**Code Android WebRTC:**

```kotlin
val peerConnection = peerConnectionFactory.createPeerConnection(
    RTCConfiguration(iceServers).apply {
        iceTransportsType = IceTransportsType.ALL
        continualGatheringPolicy = GATHER_CONTINUALLY
    },
    object : PeerConnection.Observer {
        override fun onIceCandidate(c: IceCandidate) {
            signaling.sendIceCandidate(c)
        }
        override fun onAddStream(stream: MediaStream) {
            // remote audio track
        }
        // ...
    }
) ?: error("PC create failed")

// Caller
peerConnection.createOffer(object : SdpObserver {
    override fun onCreateSuccess(sdp: SessionDescription) {
        peerConnection.setLocalDescription(this, sdp)
        signaling.sendOffer(sdp)
    }
    // ...
}, MediaConstraints())
```

### 2.6 SIP vs WebSocket signaling (30p)

| Khía cạnh | SIP | WebSocket (custom) |
|-----------|-----|---------------------|
| Standard | RFC 3261, carrier-grade | Ad-hoc, app-level |
| Complexity | Cao (headers, routing, dialog) | Thấp (JSON over WS) |
| Interop | Telecom carrier, SBC | Chỉ trong app |
| Debug | Wireshark SIP dissector tốt | Chỉ log app |
| Grab dùng | KHÔNG (over-engineered cho app-to-app) | **CÓ** (reuse Hermes) |

**Grab chọn WebSocket custom** vì:
- Reuse Hermes TCP gateway đã có cho chat
- Payload nhẹ (JSON hoặc Protobuf)
- Không cần carrier interop

### 2.7 Media codec & transport (20p)

- **Opus**: codec audio modern, adaptive bitrate 6-510 kbps, low latency. Default cho WebRTC.
- **G.711**: legacy telecom, 64 kbps fixed, PSTN-compatible.
- **DTLS-SRTP**: encrypt media stream end-to-end (mandatory WebRTC).
- **Simulcast**: send multi-resolution video stream, receiver chọn — không áp dụng cho audio-only call.

### 2.8 Wake app cho incoming call: High-priority FCM (30p) ⚠️

Khi app background/killed, Android Doze block normal push. Cần:

**Server gửi data-only, high-priority FCM:**
```json
POST https://fcm.googleapis.com/v1/projects/.../messages:send
{
  "message": {
    "token": "<device token>",
    "android": {
      "priority": "high",
      "ttl": "30s"
    },
    "data": {
      "type": "INCOMING_CALL",
      "callId": "call_abc123",
      "caller": "+84901234567",
      "offerSdp": "<base64 SDP>"
    }
  }
}
```

**Client xử lý trong FirebaseMessagingService:**
```kotlin
class VoipMessagingService : FirebaseMessagingService() {
    override fun onMessageReceived(msg: RemoteMessage) {
        if (msg.data["type"] == "INCOMING_CALL") {
            val intent = Intent(this, VoipCallService::class.java).apply {
                action = ACTION_INCOMING_CALL
                putExtras(bundleOf(
                    "callId" to msg.data["callId"],
                    "caller" to msg.data["caller"],
                    "offerSdp" to msg.data["offerSdp"]
                ))
            }
            startForegroundService(intent)
        }
    }
}
```

**Critical constraints:**
- Android 14+: foreground service start từ FCM chỉ hợp lệ khi notification là call-related + có `FOREGROUND_SERVICE_PHONE_CALL` permission.
- TTL ngắn (30s): không ring sau đó stale.
- Rate limit: FCM high-priority có quota — spam → account bị suspend.

### 2.9 Number-masking architecture ⚠️ (60p)

**Problem:** Driver gọi passenger (hoặc ngược lại) → không muốn lộ số điện thoại thật → dùng proxy number.

**Architecture:**

```
Driver (+84 901...)         Masking Proxy Service          Passenger (+84 988...)
       |                            |                              |
       |---dial virtual #----(intercept)------>                   |
       |                     [Lookup mapping table]                |
       |                     real_driver -> virtual               |
       |                     virtual -> real_passenger            |
       |                            |                              |
       |<-----(connect real passenger number)-->|                  |
       |                            |                              |
       |---(bridge via SIP trunk or VoIP backend)---------->       |
```

**Mapping table (Redis/DynamoDB):**

| virtual_number | real_driver | real_passenger | ride_id | ttl_expires_at |
|----------------|-------------|----------------|---------|----------------|
| +84 902 999 001 | +84 901xxx | +84 988xxx | ride_123 | 2026-12-10T15:30 |

**TTL expiry:** mapping xoá sau ride end + 30 phút → virtual number recycle cho ride khác.

**CDR (Call Detail Record):** log mỗi call: who, when, duration, cost, outcome → billing + abuse detection.

**PII handling:**
- Real numbers encrypt at rest (AES-GCM)
- Access control: chỉ masking service đọc được mapping
- Audit log: mỗi lookup → log actor + reason
- GDPR/local compliance: delete right trong X ngày

**App-side (Android):**
- Khi driver tap "Call passenger": app POST `/call/initiate?rideId=xxx` → server trả `virtual_number`
- App dùng `ACTION_CALL` Intent với virtual number → system dial
- Hoặc VoIP: WebRTC call thẳng app-to-app, server-side mapping chỉ cho SMS/callback

**Variants:**
- **Full VoIP** (app to app): Grab dùng khi cả 2 bên có app online — zero PSTN cost
- **Hybrid** (VoIP from app → PSTN via carrier): khi passenger không có app
- **Pure PSTN** (virtual number dials real number): fallback cuối

### 2.10 E2E encryption cho chat (20p)

Grab chat 1-1 nếu claim E2E thì cần:
- **Signal Protocol** (Double Ratchet) — gold standard, phức tạp
- **MLS** (Messaging Layer Security, RFC 9420) — newer, group chat efficient

Not deep — chỉ cần biết "Signal Protocol / MLS tồn tại và là chuẩn cho E2E chat".

---

## 💻 Code thực chiến (giảm xuống 2h vì lý thuyết nhiều, 17:00–19:00)

### Task 1 (1h): WebRTC sample analysis

Clone [webrtc android sample](https://github.com/GetStream/webrtc-android) → đọc code:
- `PeerConnection` setup
- SDP offer/answer exchange via WebSocket
- ICE candidate handling

### Task 2 (1h): CallStyle notification + full-screen intent

Viết 1 Activity full-screen incoming call + CallStyle notification. Test:
- Screen off → notification wake screen
- Doze mode → high-priority FCM test (dùng Firebase console)

---

## 🧪 Bài tập đóng cửa (19:00–20:00)

1. `CallsManager` vs `ConnectionService` — khác gì? Min API?
2. Android 14+: `foregroundServiceType` cho ongoing call là gì? Permission cần?
3. STUN vs TURN — khi nào dùng cái nào? Cost?
4. SDP offer/answer — ai tạo offer? Tại sao cần 2 bước?
5. SIP vs WebSocket signaling — Grab chọn cái nào, vì sao?
6. High-priority FCM data push — vì sao cần cho incoming call? Constraints?
7. Number-masking: vẽ sequence diagram + mapping table schema.
8. CallStyle notification — min Android version? Lợi vs custom RemoteViews?
9. Opus vs G.711 — bitrate, latency, use case?
10. KMP: khi nào worth? (3 case)

## ✅ Checkpoint cuối ngày

- [ ] Hiểu WebRTC flow (SDP, ICE, STUN/TURN)
- [ ] Biết high-priority FCM pattern cho incoming call
- [ ] Vẽ được number-masking architecture
- [ ] Trả lời 8/10 câu không nhìn docs
- [ ] KMP: tối thiểu biết expect/actual, source sets

**Nếu < 7/10 ở VoIP:** dành thêm 1 buổi tối nữa — ĐÂY LÀ CORE.

## 🔗 Resources

### VoIP / Telecom
- [androidx.core.telecom](https://developer.android.com/reference/androidx/core/telecom/package-summary)
- [Build a calling app](https://developer.android.com/develop/connectivity/telecom/voip-app)
- [FGS phoneCall type Android 14](https://developer.android.com/about/versions/14/changes/fgs-types-required#phone-call)
- [CallStyle notification](https://developer.android.com/develop/ui/views/notifications/call-style)
- [WebRTC Android GetStream sample](https://github.com/GetStream/webrtc-android)
- [WebRTC specs](https://webrtc.org/getting-started/overview)
- [Jitsi (open source VoIP)](https://github.com/jitsi/jitsi-meet)
- [Signal Protocol](https://signal.org/docs/)

### FCM
- [FCM message priority](https://firebase.google.com/docs/cloud-messaging/android/message-priority)
- [FCM best practices](https://firebase.google.com/docs/cloud-messaging/android/receive)

### KMP
- [Kotlin Multiplatform docs](https://kotlinlang.org/docs/multiplatform.html)
- [Get started with Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform-get-started.html)
- [Compose Multiplatform](https://www.jetbrains.com/compose-multiplatform/)

---

## 📝 Interview questions về chủ đề này

- [Grab VoIP & WebRTC — 14-grab-voip-webrtc.md](../references/interview-questions/14-grab-voip-webrtc.md)
- [Grab Number Masking — 16-grab-number-masking.md](../references/interview-questions/16-grab-number-masking.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
