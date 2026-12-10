# Day 13 — Security

> **Thời lượng:** 10h | **Mục tiêu:** Security awareness production-grade cho fintech/chat.

## 🎯 Mục tiêu

- Certificate pinning + rotation
- EncryptedSharedPreferences / EncryptedFile
- Biometric authentication
- Play Integrity API (device attestation)
- R8/ProGuard + anti-tamper
- Root detection, SafetyNet legacy

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| SafetyNet | ❌ Deprecated → **Play Integrity API** |
| Fingerprint API | ❌ → **BiometricPrompt** |
| SharedPrefs | ❌ → **EncryptedSharedPreferences** hoặc **DataStore + manual encrypt** |
| HTTPS trust all | ❌ cấm — Network Security Config bắt buộc |
| APK signing V1 | ❌ cấm — V2/V3/V4 required |

## 📚 Lý thuyết (07:00–10:00)

### 1. Certificate pinning (45p)
```kotlin
val pinner = CertificatePinner.Builder()
    .add("api.grab.com", "sha256/AAAA...", "sha256/BBBB...")  // primary + backup
    .build()

val client = OkHttpClient.Builder()
    .certificatePinner(pinner)
    .build()
```

**Rotation strategy:**
- Pin 2-3 keys (primary + backups)
- Update app before cert renewal
- Monitor pinning failures (track `onFailure`)

### 2. Network Security Config (30p)
`res/xml/network_security_config.xml`:
```xml
<network-security-config>
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">grab.com</domain>
        <pin-set expiration="2027-01-01">
            <pin digest="SHA-256">AAAA...</pin>
            <pin digest="SHA-256">BBBB...</pin>
        </pin-set>
    </domain-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />  <!-- only debug -->
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

### 3. EncryptedSharedPreferences (30p)
```kotlin
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val prefs = EncryptedSharedPreferences.create(
    context,
    "secure_prefs",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)

prefs.edit().putString("access_token", token).apply()
```

Keys stored in Android Keystore (hardware-backed if available).

### 4. BiometricPrompt (45p)
```kotlin
val biometricPrompt = BiometricPrompt(
    this,
    ContextCompat.getMainExecutor(this),
    object : BiometricPrompt.AuthenticationCallback() {
        override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
            // Access CryptoObject for tied operation
            result.cryptoObject?.cipher?.let { cipher ->
                val plaintext = cipher.doFinal(encryptedToken)
            }
        }
        override fun onAuthenticationError(code: Int, msg: CharSequence) { }
    }
)

val promptInfo = BiometricPrompt.PromptInfo.Builder()
    .setTitle("Authenticate")
    .setSubtitle("Unlock Grab wallet")
    .setAllowedAuthenticators(BIOMETRIC_STRONG or DEVICE_CREDENTIAL)
    .build()

// Tie to keystore key
val key = getOrCreateKey()
val cipher = Cipher.getInstance("AES/GCM/NoPadding")
cipher.init(Cipher.DECRYPT_MODE, key, GCMParameterSpec(128, iv))

biometricPrompt.authenticate(promptInfo, BiometricPrompt.CryptoObject(cipher))
```

### 5. Play Integrity (30p)
```kotlin
val integrityManager = IntegrityManagerFactory.create(context)
val nonce = generateNonce()  // server-generated

val tokenResponse = integrityManager
    .requestIntegrityToken(
        IntegrityTokenRequest.builder()
            .setNonce(nonce)
            .build()
    )
    .await()

val token = tokenResponse.token()
// Send token to server, server verifies with Google API
```

Checks:
- APK integrity (not tampered)
- App installed from Play Store
- Device integrity (not rooted)

### 6. R8 code obfuscation (30p)
- Rename classes/methods → harder reverse engineering
- Keep rules cho reflection/serialization
- String encryption (3rd party) nếu sensitive constants

### 7. Common vulnerabilities (30p)
- **Hardcoded secrets** — API key in code → use BuildConfig + Keystore + env
- **Deep link injection** — validate URI, don't `eval` params
- **Intent spoofing** — explicit intents + signature-level permission
- **WebView XSS** — `setJavaScriptEnabled(false)` unless needed
- **SQL injection** — never concat user input, use `?` params
- **Log sensitive data** — tag filter, strip in release

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): Cert pinning + test
- Pin api.github.com
- Test với wrong pin → fail

### Task 2 (2h): Biometric wallet unlock
- Generate AES key tied to biometric
- Encrypt token, store
- Prompt biometric → decrypt → use

### Task 3 (2h): Play Integrity integration
- Request token on login
- Simulate send to backend (mock)

### Task 4 (1h): Audit app for leaks
- Search `Log.d.*token`, hardcoded keys
- Check `sharedPreferences.edit().putString("password", ...)` → migrate to encrypted

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. Cert pinning: pros vs risk khi cert expire? Mitigation?
2. BiometricPrompt `BIOMETRIC_STRONG` vs `BIOMETRIC_WEAK` — khác gì?
3. Play Integrity vs SafetyNet — migration khác chỗ nào?
4. Keystore: hardware-backed vs software — detect how?
5. Deep link: `grab://pay?amount=100&to=attacker` — verify ra sao?
6. WebView security checklist?
7. R8 obfuscate gãy Firebase Analytics — fix?
8. Debug cert pinning bằng Charles Proxy — khả thi? Vì sao?

## ✅ Checkpoint

- [ ] Cert pinning setup + test fail case
- [ ] Biometric encrypt/decrypt chạy
- [ ] Play Integrity token obtained

## 🔗 Resources

- [Android security best practices](https://developer.android.com/privacy-and-security/security-best-practices)
- [BiometricPrompt](https://developer.android.com/training/sign-in/biometric-auth)
- [Play Integrity API](https://developer.android.com/google/play/integrity)
- [EncryptedSharedPreferences](https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences)
- [Network Security Config](https://developer.android.com/privacy-and-security/security-config)
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
