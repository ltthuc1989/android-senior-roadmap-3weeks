# Day 12 — Performance + Baseline Profile

> **Thời lượng:** 10h | **Mục tiêu:** Profile, optimize startup, giảm jank, hiểu Baseline Profile.

## 🎯 Mục tiêu

- Android Studio Profiler: CPU, Memory, Network, Power
- Macrobenchmark + Baseline Profile
- Startup time: cold / warm / hot
- Jank, frame drops, Compose recomposition overhead
- R8/ProGuard
- ANR triage

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| App Startup library | Stable, dùng cho dependency initialization |
| **Baseline Profile** | New, auto-generated, ship with app, cải thiện startup 20-40% |
| **Macrobenchmark** | New, measure real device, Compose Compiler metrics |
| Startup Insights (Studio) | New tool |
| Power Profiler | New, measure pin |
| Compose compiler metrics | Show skippable/restartable composables |

## 📚 Lý thuyết (07:00–10:00)

### 1. Startup types (30p)
- **Cold start:** app process chưa tồn tại → tạo mới. ~500ms–2s target.
- **Warm start:** process exists, Activity recreate.
- **Hot start:** Activity exists, resume only.

Measure cold start:
```bash
adb shell am start -S -W com.example.app/.MainActivity
# TotalTime = cold start time
```

### 2. Baseline Profile (45p)

**Khái niệm:** compile-ahead-of-time hot code paths, ship profile với APK → ART uses it.

Impact: startup 20-40% faster, scroll smoother.

Setup:
```kotlin
// build.gradle (:baseline)
plugins {
    id("androidx.baselineprofile")
}

// :app
baselineProfile {
    saveInSrc = true
}

dependencies {
    implementation(libs.androidx.profileinstaller)
    baselineProfile(project(":baseline-profile"))
}
```

```kotlin
// Baseline profile generator
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {
    @get:Rule val rule = BaselineProfileRule()

    @Test
    fun generate() = rule.collect(packageName = "com.example.app") {
        pressHome()
        startActivityAndWait()
        // Simulate user actions
        device.findObject(By.text("Chat")).click()
        device.wait(Until.hasObject(By.text("Message")), 5_000)
    }
}
```

### 3. Macrobenchmark (30p)
```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun coldStartup() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        iterations = 5,
        startupMode = StartupMode.COLD,
    ) {
        startActivityAndWait()
    }
}
```

### 4. Jank (30p)
- 60fps = 16.67ms/frame. 120fps = 8.33ms.
- Jank = frame > deadline.
- Causes: heavy work on Main, layout thrashing, allocation garbage.
- Tool: Android Studio Profiler → System Trace, or `adb shell dumpsys gfxinfo`.

### 5. Compose recomposition overhead — modern setup (45p) ⚠️ V2 FIX

⚠️ **Verify report H6:** `kotlinOptions.freeCompilerArgs` snippet đã **DEPRECATED** từ Kotlin 2.0+. Compose Compiler tách thành Gradle plugin riêng.

**Setup chuẩn 2024-2026:**

```kotlin
// settings.gradle.kts
// (không cần gì thêm nếu dùng version catalog)

// libs.versions.toml
[versions]
kotlin = "2.1.0"
compose-bom = "2026.01.00"

[plugins]
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
compose-compiler = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
```

```kotlin
// module build.gradle.kts
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.compose.compiler)  // ← plugin tách riêng
}

composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    // metricsDestination tương tự
    stabilityConfigurationFile =
        rootProject.layout.projectDirectory.file("stability_config.conf")
}
```

```
# stability_config.conf (3rd-party unstable type bạn biết thực ra stable)
java.time.LocalDateTime
com.squareup.moshi.JsonAdapter
```

**Output sau build release:**
- `build/compose_compiler/*-composables.txt` — function skippable/restartable
- `build/compose_compiler/*-classes.txt` — class stable/unstable
- `*-composables.csv`, `*-classes.csv` — bulk analyze với sheet

**Interpret:**
- `skippable fun ChatScreen` → tốt
- `unstable class ChatUiState` → check field nào unstable
- Dưới **strong-skipping** (Kotlin 2.0.20+, default) → đa số `List<T>` giờ **skippable** nếu `equals` true → đừng reflex `@Immutable`.

### 5b. Layout Inspector recomposition count (20p) ⚠️ V2 FIX

Android Studio → View → Tool Windows → **Layout Inspector** → kết nối app running.

- Panel bên phải có **"Recomposition counts"**: số lần composable recompose + skip count.
- "Reset" button để clear và observe specific interaction.
- Combine với Compose Compiler metrics → thấy `ChatScreen recomposed 47 times for 10 messages received` → ăn perf.

### 5c. Project Bonsai — APK size at scale (15p) ⚠️ V2 FIX

Grab signature topic (xem [Day 00](../week-0/day-00-grab-blog-reading.md) + [Day 11b](day-11b-observability.md)).

Quick wins trong Day 12:
- `isShrinkResources = true` + `isMinifyEnabled = true` (R8)
- Native lib: `abiFilters += "arm64-v8a"` (bỏ x86)
- WebP conversion batch: `cwebp -q 85 input.png -o output.webp`
- Audit `build/outputs/mapping/release/resources.txt` tìm unused resource

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
    packaging {
        resources.excludes += listOf("META-INF/*.kotlin_module", "META-INF/DEPENDENCIES")
    }
    splits {
        abi {
            isEnable = true
            reset()
            include("arm64-v8a")
            isUniversalApk = false
        }
    }
}
```

**TLRU cache reference (Grab blog):** memory cache với TTL per entry → không bị thrash khi stream lớn. Xem Day 00 cheatsheet.

### 6. R8 / ProGuard (30p)
```proguard
# Keep models (Moshi/kotlinx-serialization)
-keep class com.example.model.** { *; }

# Keep Retrofit interface
-keep interface com.example.api.** { *; }

# Serialization (kotlinx)
-keepattributes *Annotation*
```

R8 does:
- Shrinking (remove unused)
- Obfuscation (rename)
- Optimization (inline)
- Desugaring (Java 8 API)

### 7. ANR (30p)
- Main thread blocked > 5s → ANR dialog.
- Broadcast receiver > 10s → ANR.
- Causes: sync DB on Main, large JSON parse, slow API wait.
- Debug: `/data/anr/traces.txt`, Firebase Crashlytics ANR report.

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): Profile startup
- Chạy app, dùng Studio profiler "Startup Insights"
- Note cold start time
- Find heavy init → move to lazy

### Task 2 (2h): Generate Baseline Profile
- Setup `:baseline-profile` module
- Write generator cho main user flow
- Build release → verify profile shipped
- Measure startup before/after

### Task 3 (2h): Compose metrics
- Enable compiler reports
- Build → analyze `compose_metrics/`
- Fix 2 unstable composables với `@Immutable`

### Task 4 (2h): LeakCanary + fix 1 leak
- Install LeakCanary
- Intentionally leak → observe
- Fix + verify

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. Baseline Profile vs AOT (Android 5) — khác gì?
2. Startup Insights report nói gì? Cách đọc?
3. Compose unstable params → impact? Fix thế nào?
4. ANR vs frozen frame — cùng vấn đề?
5. Memory leak: Activity, Fragment, ViewModel — cái nào dễ leak nhất? Vì sao?
6. R8 shrink gãy app lúc release (works debug) — debug ra sao?
7. Startup < 500ms target — các technique?
8. Jank 1% target — cách đo và cải thiện?

## ✅ Checkpoint

- [ ] Baseline Profile generated + verified
- [ ] Startup improved đo được số
- [ ] Compose metrics check xong

## 🔗 Resources

- [App startup time](https://developer.android.com/topic/performance/vitals/launch-time)
- [Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview)
- [Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)
- [Compose performance](https://developer.android.com/develop/ui/compose/performance)
- [Android Vitals](https://developer.android.com/topic/performance/vitals)
