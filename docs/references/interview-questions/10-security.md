# Security — Interview Questions

*EncryptedSharedPrefs, Keystore, cert pinning, root detection, App Check.*

**Questions:** 5

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q071. Certificate pinning — implement với OkHttp, trade-off key rotation?
**EN:** Certificate pinning with OkHttp — trade-off and key rotation?

**Source:** [Standard Android interview canon](https://square.github.io/okhttp/features/https/#certificate-pinning-kt-java) — 2024, ✅ high-confidence
**Quote:** *"OkHttp CertificatePinner"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-13-security.md](../../week-2/day-13-security.md)

#### 🇻🇳 Trả lời

CertificatePinner.Builder().add(host, pin). Pin SPKI (sha256 base64) không pin leaf. Giữ backup pin + remote config để rotate. Hard-code → brick app khi rotate.

**Điểm interviewer hay đào sâu:**
- Network Security Config XML alternative
- pinning in gRPC
- MitM detection in production

#### 🇬🇧 Answer

CertificatePinner pins SPKI SHA256; always include backup pin; roll via remote config to avoid bricking on rotation.

**What interviewers probe deeper:**
- Network Security Config XML alternative
- pinning in gRPC
- MitM detection in production

#### 🪤 Trap / common wrong answer

> Pinning the leaf certificate — expires annually, breaks app.

#### 🔗 Follow-up questions

- *Network Security Config XML alternative?*
- *pinning in gRPC?*
- *MitM detection in production?*

---

### Q072. Android Keystore vs EncryptedSharedPreferences — thread-safe và backup?
**EN:** Android Keystore vs EncryptedSharedPreferences — threading and backup?

**Source:** [Standard Android interview canon](https://developer.android.com/privacy-and-security/keystore) — 2024, ✅ high-confidence
**Quote:** *"Android Keystore system"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-13-security.md](../../week-2/day-13-security.md)

#### 🇻🇳 Trả lời

Keystore: hardware-backed keys, user-auth bound. EncryptedSharedPrefs (deprecated 2024 trong androidx-security-crypto): AES-GCM wrap bằng master key Keystore. Không auto-backup (android:allowBackup=false hoặc exclude).

**Điểm interviewer hay đào sâu:**
- StrongBox attestation
- BiometricPrompt + CryptoObject
- Tink library

#### 🇬🇧 Answer

Keystore: hardware-backed keys, auth-bound. EncryptedSharedPrefs (now deprecated) wraps AES-GCM with Keystore master key. Disable auto-backup for secrets.

**What interviewers probe deeper:**
- StrongBox attestation
- BiometricPrompt + CryptoObject
- Tink library

#### 🪤 Trap / common wrong answer

> Relying on deprecated androidx.security library — plan migration.

#### 🔗 Follow-up questions

- *StrongBox attestation?*
- *BiometricPrompt + CryptoObject?*
- *Tink library?*

---

### Q073. Root/emulator detection — nên dùng Play Integrity? SafetyNet đã deprecated?
**EN:** Root/emulator detection — Play Integrity vs deprecated SafetyNet?

**Source:** [Standard Android interview canon](https://developer.android.com/google/play/integrity) — 2024, ✅ high-confidence
**Quote:** *"Play Integrity API (SafetyNet Attestation API deprecated and will be decommissioned)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-13-security.md](../../week-2/day-13-security.md)

#### 🇻🇳 Trả lời

SafetyNet đã decommission 2024. Dùng Play Integrity API: device integrity, app integrity, account details. Server verify JWS, không trust client-side.

**Điểm interviewer hay đào sâu:**
- classic vs standard requests cost
- token-caching strategy
- offline response handling

#### 🇬🇧 Answer

SafetyNet decommissioned 2024. Use Play Integrity (device/app/account verdicts); server verifies JWS; never trust client.

**What interviewers probe deeper:**
- classic vs standard requests cost
- token-caching strategy
- offline response handling

#### 🪤 Trap / common wrong answer

> Checking /system/xbin/su from app code — trivially bypassed.

#### 🔗 Follow-up questions

- *classic vs standard requests cost?*
- *token-caching strategy?*
- *offline response handling?*

---

### Q074. WebView security — JS bridge expose gì nguy hiểm?
**EN:** WebView security problems with JavaScript bridge?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#webview) — 2024, ✅ high-confidence
**Quote:** *"What are the problems around security when dealing with `WebView`?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-13-security.md](../../week-2/day-13-security.md)

#### 🇻🇳 Trả lời

addJavascriptInterface expose Java method tới JS; nếu load untrusted URL → RCE. Giới hạn: chỉ expose với @JavascriptInterface, API 17+, disable file access, setMixedContentMode NEVER_ALLOW.

**Điểm interviewer hay đào sâu:**
- WebViewAssetLoader for local content
- shouldOverrideUrlLoading allow-list
- handleSslErrors proper

#### 🇬🇧 Answer

JS bridge grants JS access to Java; untrusted URL = RCE. Use @JavascriptInterface (API 17+), disable file access, mixed content NEVER_ALLOW.

**What interviewers probe deeper:**
- WebViewAssetLoader for local content
- shouldOverrideUrlLoading allow-list
- handleSslErrors proper

#### 🪤 Trap / common wrong answer

> Loading 3rd-party iframe with bridge enabled.

#### 🔗 Follow-up questions

- *WebViewAssetLoader for local content?*
- *shouldOverrideUrlLoading allow-list?*
- *handleSslErrors proper?*

---

### Q075. Secure API keys trên Android client — approach nào thực tế?
**EN:** How to secure API keys in an Android app?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#other-topics) — 2024, ✅ high-confidence
**Quote:** *"How to secure the API keys used in an Android App?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-13-security.md](../../week-2/day-13-security.md)

#### 🇻🇳 Trả lời

Không hardcode. BuildConfig/gradle.properties không check-in. NDK obfuscate (reverse-engineer-able). Server-side proxy là tốt nhất. Gửi device-bound token (Play Integrity) để backend chứng thực.

**Điểm interviewer hay đào sâu:**
- App Set ID for analytics
- Firebase App Check
- secret rotation playbook

#### 🇬🇧 Answer

Never hardcode; NDK obfuscation is weak; prefer server-side proxy + device-bound Play Integrity tokens.

**What interviewers probe deeper:**
- App Set ID for analytics
- Firebase App Check
- secret rotation playbook

#### 🪤 Trap / common wrong answer

> Thinking ProGuard protects strings — it doesn't.

#### 🔗 Follow-up questions

- *App Set ID for analytics?*
- *Firebase App Check?*
- *secret rotation playbook?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 5/5 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
