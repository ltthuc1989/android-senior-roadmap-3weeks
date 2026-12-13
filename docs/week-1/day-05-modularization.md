# Day 05 — Modularization

> **Thời lượng:** 10h | **Mục tiêu:** Hiểu multi-module scale + benefit build time + ownership.

## 🎯 Mục tiêu học được

- Thiết kế module graph: `:app`, `:feature:*`, `:core:*`
- Benefit cụ thể: build time, ownership, testability
- Dynamic feature module (Play Feature Delivery)
- Version catalog (`libs.versions.toml`)
- Convention plugins (build-logic)

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| Groovy `build.gradle` | **Kotlin DSL `build.gradle.kts`** |
| Version in each `build.gradle` | **Version catalog** `libs.versions.toml` |
| `buildSrc` | **`build-logic` module với convention plugins** |
| `implementation` vs `api` nhầm lẫn | Strict: `implementation` default |
| Monolith single module | 20-50 modules trong production app |
| `com.android.dynamic-feature` | Vẫn dùng, nhưng `on-demand delivery` ít hơn `install-time` |

## 📚 Lý thuyết (07:00–10:00)

### 1. Module graph cho super-app (60p)

```
:app (host, Application class, DI root)
├── :feature:chat
├── :feature:ride
├── :feature:payment
├── :feature:food
├── :core:ui (Compose theme, common components)
├── :core:network (OkHttp, Retrofit base)
├── :core:database (Room setup)
├── :core:common (coroutines dispatchers, utilities)
├── :core:testing (test fixtures)
└── :build-logic (convention plugins)
```

**Rule:**
- `:feature:*` chỉ depend on `:core:*`, không feature-to-feature
- Feature-to-feature communication qua `:core:navigation` hoặc event bus

### 2. Benefits (45p)

| Benefit | Cách đo |
|---------|---------|
| Build time | Chỉ rebuild module thay đổi (incremental) |
| Parallel build | Modules độc lập build song song |
| Ownership | Team X own `:feature:chat` |
| Testability | Mock dependency qua interface, inject test double |
| Code boundary | `internal` visibility, API surface rõ |
| Dynamic delivery | Install on demand qua Play Feature Delivery |

### 3. Version catalog (30p)

`gradle/libs.versions.toml` (⚠️ V2 FIX H7 — modernized 2026):
```toml
[versions]
kotlin = "2.1.0"              # latest stable
agp = "8.7.0"                 # Android Gradle Plugin
compose-bom = "2026.01.00"
hilt = "2.56"
coroutines = "1.9.0"
lifecycle = "2.9.0"
navigation = "2.9.0"

# SDK levels
compile-sdk = "36"            # Android 16
target-sdk = "36"
min-sdk = "26"                # minSdk 26 bắt buộc nếu support VoIP (Day 07)

[libraries]
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "compose-bom" }
androidx-compose-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-compose-material3 = { group = "androidx.compose.material3", name = "material3" }
androidx-core-telecom = { group = "androidx.core", name = "core-telecom", version = "1.0.0" }  # Day 07 VoIP
hilt-android = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
kotlinx-coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }
kotlinx-serialization-json = { group = "org.jetbrains.kotlinx", name = "kotlinx-serialization-json", version = "1.7.3" }

[bundles]
compose = ["androidx-compose-ui", "androidx-compose-material3"]

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
android-library = { id = "com.android.library", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
compose-compiler = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }  # tách riêng từ K2.0+
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
```

**Lưu ý về `minSdk = 26`:**
- `androidx.core.telecom` (Day 07 VoIP) yêu cầu API 26+
- Dưới API 26: fallback sang legacy `ConnectionService` boilerplate
- Nếu target Grab Interactive Communications → nên pick minSdk 26.

Usage:
```kotlin
// feature/chat/build.gradle.kts
dependencies {
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.bundles.compose)
    implementation(libs.hilt.android)
}
```

### 4. Convention plugin (45p)
`build-logic/convention/src/main/kotlin/AndroidLibraryConvention.kt`:
```kotlin
class AndroidLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.android.library")
                apply("org.jetbrains.kotlin.android")
            }
            extensions.configure<LibraryExtension> {
                compileSdk = 34
                defaultConfig {
                    minSdk = 24
                }
                compileOptions {
                    sourceCompatibility = JavaVersion.VERSION_17
                    targetCompatibility = JavaVersion.VERSION_17
                }
            }
        }
    }
}
```

Usage trong feature:
```kotlin
plugins {
    id("myapp.android.library")  // convention
    id("myapp.android.hilt")
}
```

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (3h): Convert monolith → multi-module
1. Clone [Now in Android](https://github.com/android/nowinandroid)
2. Đọc `settings.gradle.kts` — xem cách include modules
3. Đọc `build-logic/` — convention plugins
4. Trong project chat Day 04, tách thành:
   - `:app`
   - `:feature:chat`
   - `:core:ui`
   - `:core:network`
   - `:core:database`

### Task 2 (2h): Dynamic feature module
```kotlin
// feature/food/build.gradle.kts
plugins {
    id("com.android.dynamic-feature")
}

android {
    namespace = "com.myapp.food"
}

dependencies {
    implementation(project(":app"))
}
```

```xml
<!-- AndroidManifest.xml -->
<dist:module
    dist:instant="false"
    dist:title="@string/food_title">
    <dist:delivery>
        <dist:on-demand />
    </dist:delivery>
    <dist:fusing dist:include="true" />
</dist:module>
```

Install at runtime:
```kotlin
val splitInstallManager = SplitInstallManagerFactory.create(context)
val request = SplitInstallRequest.newBuilder()
    .addModule("food")
    .build()
splitInstallManager.startInstall(request)
    .addOnSuccessListener { ... }
```

### Task 3 (1h): Measure build time
```bash
# Baseline
./gradlew clean
./gradlew :app:assembleDebug --profile

# Incremental
touch feature/chat/src/main/.../ChatViewModel.kt
./gradlew :app:assembleDebug --profile

# Compare build/reports/profile/
```

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. `implementation` vs `api` — khi nào mỗi cái?
2. Feature A cần call feature B — làm sao không depend trực tiếp?
3. Convention plugin vs `buildSrc` — khác gì? Prefer cái nào?
4. Module graph cycle là gì? Phát hiện bằng gì?
5. Dynamic feature pros/cons — khi nào worth?
6. `:core:ui` vs `:core:designsystem` — phân biệt?
7. Version catalog benefit so với `ext { kotlin_version = ... }` cũ?
8. Nếu team có 50 engineers, modularize thế nào để không conflict?

## ✅ Checkpoint cuối ngày

- [ ] Project modularized chạy
- [ ] Build time cải thiện khi touch 1 file
- [ ] Giải thích được dependency rule

## 🔗 Resources

- [Now in Android — multi-module](https://github.com/android/nowinandroid)
- [Guide to modularization](https://developer.android.com/topic/modularization)
- [Migrate your build configuration from Groovy to KTS](https://developer.android.com/build/migrate-to-kotlin-dsl)
- [Play Feature Delivery](https://developer.android.com/guide/playcore/feature-delivery)
- [Version catalog docs](https://docs.gradle.org/current/userguide/platforms.html)
