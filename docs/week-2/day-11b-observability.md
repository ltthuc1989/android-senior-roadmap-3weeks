# Day 11b — Observability + Release Engineering ⚠️ CRITICAL

> **Thời lượng:** 6h | **Mục tiêu:** Nắm Firebase Crashlytics/Perf/RC, feature flag, staged rollout, FCM, Android Vitals — signature topic của Grab.
> ⚠️ Verify report BLOCKER B4: không có cái này → không trả lời được câu "layered defense" của Grab.

## 🎯 Mục tiêu học được

- Firebase Crashlytics: custom keys, breadcrumbs, non-fatal, log vs recordException
- Firebase Performance Monitoring: custom traces, HTTP monitoring, screen rendering
- Firebase Remote Config: feature flags, A/B testing, staged rollout
- FCM: data vs notification, high-priority, notification channels
- Android 13+ `POST_NOTIFICATIONS` runtime permission
- Deep links / App Links (asset-links.json)
- Play Console: Android Vitals thresholds (ANR, crash rate)
- Project Bonsai: APK/AAB size, R8 full mode, dynamic delivery, TLRU image cache

## 🆕 What's new 2024-2026

| Khái niệm | Trạng thái |
|-----------|-----------|
| `POST_NOTIFICATIONS` runtime perm | **Bắt buộc Android 13+ (API 33)** |
| Android Vitals Core | Baseline: crash-free users > 99.5%, ANR rate < 0.47% |
| Play Integrity API | Thay thế SafetyNet (deprecated 2025) |
| In-app update API | Flexible vs immediate flow |
| App Bundle only | Google Play rejects APK upload 2021+ (bạn phải biết AAB) |
| Staged rollout | Via Play Console, halt automatically on vital regression |

## 📚 Lý thuyết (07:00–10:00)

### 1. Firebase Crashlytics deep (45p)

**Custom keys** — group crash theo context:

```kotlin
FirebaseCrashlytics.getInstance().apply {
    setCustomKey("user_segment", "driver")
    setCustomKey("city", "HCMC")
    setCustomKey("feature_flag_newchat_enabled", true)
    setCustomKey("app_version_code", BuildConfig.VERSION_CODE)
    setUserId(hashedUserId)  // anonymized
}
```

Khi crash xảy ra → Crashlytics dashboard có thể filter "all crashes in HCMC with newchat enabled" → rõ root cause.

**Breadcrumbs** (log):
```kotlin
FirebaseCrashlytics.getInstance().log("Entered ChatScreen with convId=$id")
FirebaseCrashlytics.getInstance().log("WebSocket connecting")
FirebaseCrashlytics.getInstance().log("WebSocket connected in ${elapsed}ms")
```

Khi app crash, Crashlytics attach breadcrumb trail → recreate timeline.

**Non-fatal exceptions** (log recoverable errors):
```kotlin
try {
    repo.fetchMessages(convId)
} catch (e: IOException) {
    FirebaseCrashlytics.getInstance().recordException(e)  // không crash, nhưng track
    showOfflineBanner()
}
```

**`log` vs `recordException`:** `log` = breadcrumb attached to next crash; `recordException` = standalone non-fatal event.

### 2. Firebase Performance Monitoring (30p)

**Auto-tracked:**
- App startup time
- HTTP requests (via OkHttp interceptor auto-instrumented)
- Screen rendering (slow/frozen frames)

**Custom trace:**
```kotlin
val trace = Firebase.performance.newTrace("chat_history_load")
trace.start()
try {
    val messages = repo.fetchHistory(convId)
    trace.putMetric("message_count", messages.size.toLong())
    trace.putAttribute("conv_type", "group")
} finally {
    trace.stop()
}
```

**HTTP monitoring custom:**
```kotlin
val metric = Firebase.performance.newHttpMetric(url, FirebasePerformance.HttpMethod.GET)
metric.start()
// ... request ...
metric.setHttpResponseCode(response.code)
metric.setResponsePayloadSize(response.body?.contentLength() ?: 0)
metric.stop()
```

### 3. Firebase Remote Config + feature flags (45p)

```kotlin
val remoteConfig = Firebase.remoteConfig
remoteConfig.setConfigSettingsAsync(
    remoteConfigSettings {
        minimumFetchIntervalInSeconds = if (BuildConfig.DEBUG) 0 else 3600
    }
)
remoteConfig.setDefaultsAsync(R.xml.remote_config_defaults)
remoteConfig.fetchAndActivate()

// Usage
val newChatEnabled = remoteConfig.getBoolean("new_chat_ui_enabled")
val maxRetry = remoteConfig.getLong("ws_max_retry").toInt()
```

**Feature flag pattern:**
```kotlin
object FeatureFlags {
    val newChatUi: Boolean get() = Firebase.remoteConfig.getBoolean("new_chat_ui_enabled")
    val useWebRtcHevc: Boolean get() = Firebase.remoteConfig.getBoolean("webrtc_hevc_enabled")
}

@Composable
fun ChatScreen() {
    if (FeatureFlags.newChatUi) NewChatScreen() else LegacyChatScreen()
}
```

**A/B testing:** Firebase Console → Remote Config → "Create variant" → assign % users to variants → measure via Analytics event.

**Kill-switch pattern** (Grab's layered defense):
```kotlin
try {
    newExperimentalFeature()
} catch (t: Throwable) {
    FirebaseCrashlytics.getInstance().recordException(t)
    Firebase.remoteConfig.setCustomSignals(
        customSignals {
            put("newChat_crashCount", 1L)
        }
    )
    fallbackToLegacy()
}
```

Server-side: nếu `newChat_crashCount > threshold` trên nhiều user → auto turn off `new_chat_ui_enabled` qua Remote Config server API.

### 4. FCM — data vs notification message (30p)

| Loại | App foreground | App background | App killed |
|------|----------------|-----------------|------------|
| `notification` payload | `onMessageReceived` | Hệ thống hiển thị, app KHÔNG wake | Hệ thống hiển thị |
| `data` payload | `onMessageReceived` | `onMessageReceived` wake app | `onMessageReceived` wake app (nếu high priority) |

**Cho VoIP incoming call → DÙNG data high-priority** (xem Day 07).

**Notification channels** (Android 8+):
```kotlin
NotificationChannel(CHANNEL_CHAT, "Chat messages", NotificationManager.IMPORTANCE_DEFAULT)
NotificationChannel(CHANNEL_CALLS, "Calls", NotificationManager.IMPORTANCE_HIGH).apply {
    setSound(ringtoneUri, audioAttrs)
    enableVibration(true)
    setBypassDnd(true)
}
NotificationChannel(CHANNEL_PROMO, "Promotions", NotificationManager.IMPORTANCE_LOW)
```

User có thể tắt channel riêng → không spam.

### 5. Android 13+ `POST_NOTIFICATIONS` (15p)

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

```kotlin
// Request runtime permission (API 33+)
if (Build.VERSION.SDK_INT >= 33) {
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        if (!granted) showEducationalBanner()
    }

    LaunchedEffect(Unit) {
        if (ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS)
            != PackageManager.PERMISSION_GRANTED
        ) {
            launcher.launch(Manifest.permission.POST_NOTIFICATIONS)
        }
    }
}
```

### 6. Deep links + App Links (30p)

**Deep link** (any URL scheme, browser disambiguation):
```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="grab" android:host="chat" />  <!-- grab://chat/abc123 -->
</intent-filter>
```

**App Link** (verified HTTPS URL, no browser disambiguation):
```xml
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="https" android:host="grab.com" android:pathPrefix="/chat" />
</intent-filter>
```

Host file: `https://grab.com/.well-known/assetlinks.json`:
```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.grabtaxi.passenger",
    "sha256_cert_fingerprints": ["AA:BB:CC:..."]
  }
}]
```

Verify: `adb shell pm get-app-links com.grabtaxi.passenger`.

### 7. Play Console — Android Vitals + staged rollout (30p)

**Vitals thresholds (Google Play auto-flag):**
- Crash-free users: > 99.5% ideal, < 99% → "Bad behavior" flag
- ANR rate: < 0.47% ideal, > 1% → flag
- Excessive wakeups, stuck wake locks → battery warning

**Staged rollout:**
- 1% → 5% → 20% → 50% → 100%
- Mỗi stage: monitor vitals 24-48h
- Auto-halt nếu crash rate regress
- Combine với Remote Config kill-switch cho fast rollback

### 8. Project Bonsai — APK/AAB size (30p)

Signature topic Grab Engineering blog.

**Techniques:**

| Technique | Savings | Trade-off |
|-----------|---------|-----------|
| WebP thay PNG/JPG | 25-35% image | Encode time, older device compat |
| R8 full mode | 15-20% code | Build time 2-3x, cần test |
| Resource shrinking | 5-10% | Phải audit dynamic resource lookup |
| Dynamic feature delivery | Up to 40% base APK | UX complexity (download prompt) |
| ABI splits (chỉ arm64) | 50% native lib | Mất support x86 (emulator dev) |
| String resource dedup | 2-5% | Minor |
| Vector drawables thay bitmap | Vary | Complex drawable không work |

**AAB benefits:**
- Google Play tự generate per-device APK
- Language splits (only user's locale)
- Density splits (only user's density)
- Native lib splits (only user's ABI)

**TLRU image cache** (Grab signature): Day 00 đã cover → reinforce ở Day 12.

## 💻 Code thực chiến (10:00–13:00)

### Task 1 (1.5h): Instrument demo app với Crashlytics

- Setup Firebase project, add `google-services.json`
- Add custom keys cho screen, user segment, feature flag states
- Intentionally throw non-fatal trong 1 flow → verify dashboard
- Add breadcrumb logs cho chat flow

### Task 2 (1h): Feature flag với Remote Config

- Define `new_chat_ui_enabled` trong Remote Config
- Fetch + apply ở app start
- Test variant ở Firebase Console

### Task 3 (30p): CallStyle notification + POST_NOTIFICATIONS

- Request runtime permission Android 13+
- Create channel CALLS với bypass DnD
- Show CallStyle notification (reinforce Day 07)

## 🧪 Bài tập đóng cửa (14:00–15:00)

1. Crashlytics: `log` vs `recordException` khác gì? Khi nào dùng cái nào?
2. Firebase Performance: HTTP monitoring tự động hay cần setup?
3. Remote Config: `fetchAndActivate` vs `fetch` + `activate` — khác gì về timing?
4. FCM data vs notification payload — khi app killed, cái nào wake app?
5. Android 13+ runtime notification permission — có cần cho app <= API 32?
6. App Link vs Deep Link — verify thế nào?
7. Android Vitals threshold ANR rate = ?
8. Project Bonsai: 5 techniques giảm app size, mỗi cái trade-off gì?
9. Staged rollout: tại sao 1% → 5% → 20%? Không 10% → 50% → 100% được không?
10. Layered defense pattern của Grab: 3 layer là gì?

## ✅ Checkpoint cuối ngày

- [ ] Crashlytics custom keys working
- [ ] Remote Config feature flag toggle live
- [ ] POST_NOTIFICATIONS permission handled
- [ ] Hiểu Android Vitals + staged rollout
- [ ] Trả lời 8/10 câu

## 🔗 Resources

- [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics/get-started?platform=android)
- [Firebase Performance Monitoring](https://firebase.google.com/docs/perf-mon/get-started-android)
- [Firebase Remote Config](https://firebase.google.com/docs/remote-config/use-config-android)
- [FCM best practices](https://firebase.google.com/docs/cloud-messaging/concept-options)
- [Android App Links](https://developer.android.com/training/app-links)
- [Android Vitals](https://developer.android.com/topic/performance/vitals)
- [App Bundle + Play Feature Delivery](https://developer.android.com/guide/playcore/feature-delivery)
- [Shrink, obfuscate R8](https://developer.android.com/build/shrink-code)
- Grab blog: "App Stability at scale", "Project Bonsai" — xem Day 00

---

## 📝 Interview questions về chủ đề này

- [Performance — 09-performance.md](../references/interview-questions/09-performance.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
