# Day 06b — Jetpack Compose Advanced ⚠️ CRITICAL

> **Thời lượng:** 10h | **Mục tiêu:** Deep Compose: recomposition phases, strong-skipping, Compose Compiler metrics, Navigation type-safe, perf, test, accessibility. Reinforce chat screen từ Day 06a.
> **Prerequisite:** Đã hoàn thành Day 06a.

## 🎯 Mục tiêu học được (06b)

- Compose phases: composition → layout → draw
- Strong-skipping mode + Compose Compiler metrics (Gradle plugin, không phải freeCompilerArgs)
- Navigation-Compose 2.8+ **type-safe routes**
- Shared element transitions
- `Modifier.Node` (modern custom modifier API)
- Compose test API (deep)
- WindowSizeClass + foldable + tablet
- Accessibility: `Modifier.semantics`, 48dp touch target, TalkBack
- Baseline Profile cho Compose

## 🆕 What's new 2024-2026

| Khái niệm | Trạng thái |
|-----------|-----------|
| Strong-skipping | Default Kotlin 2.0.20+ |
| Compose Compiler Gradle plugin | **Tách khỏi Kotlin plugin** (plugin `org.jetbrains.kotlin.plugin.compose`) |
| Metrics qua `composeCompiler { reportsDestination = ... }` | KHÔNG dùng freeCompilerArgs nữa |
| Navigation-Compose 2.8+ | Type-safe routes qua `@Serializable` |
| Shared element transition | Compose 1.7+, stable |
| `Modifier.Node` | Modern API thay `composed { ... }` |
| Predictive back gesture | Android 14+ |
| Edge-to-Edge default | Android 15+ (SDK 35) bỏ auto-handling insets |
| WindowSizeClass | Material 3 adaptive |

## 📚 Lý thuyết (07:00–10:00)

### 1. Compose 3 phases (45p)

Mỗi frame Compose chạy 3 phase:

| Phase | Việc |
|-------|------|
| **Composition** | Chạy `@Composable` functions → tạo UI tree |
| **Layout** | Measure + place từng node |
| **Drawing** | Vẽ pixel lên canvas |

**Tối ưu:** càng ít phase chạy lại càng tốt.

- State đọc trong composition → thay đổi → **composition** lại
- State đọc trong layout (`Modifier.layout`, `Modifier.offset { }`) → thay đổi → chỉ **layout** lại (skip composition)
- State đọc trong draw (`Modifier.drawBehind`) → thay đổi → chỉ **draw** lại

**Trick nổi tiếng:**
```kotlin
// ❌ Reads state in composition → full re-composition on offset change
Box(modifier = Modifier.offset(x = scrollOffset.dp))

// ✅ Reads state in layout phase → skip composition
Box(modifier = Modifier.offset { IntOffset(scrollOffset.toInt(), 0) })
```

### 2. Strong-skipping + Compose Compiler metrics (60p) ⚠️

**Strong-skipping (default 2.0.20+):**
- Compose skip recomposition cho function có **tất cả params stable OR equal to previous**.
- `List<T>` giờ **auto-stable** nếu `equals` trả true (content equal).
- Lambdas capture `val` → stable; capture `var` → unstable.

**Compose Compiler metrics — modern setup:**

```kotlin
// build.gradle.kts (project level)
plugins {
    alias(libs.plugins.compose.compiler) apply false
    alias(libs.plugins.kotlin.android) apply false
}

// module build.gradle.kts
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.compose.compiler)  // ← tách riêng từ Kotlin 2.0+
}

composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    stabilityConfigurationFile = rootProject.layout.projectDirectory.file("stability_config.conf")
    // metricsDestination = layout.buildDirectory.dir("compose_metrics")  // tương tự
}
```

```
# stability_config.conf
java.time.LocalDateTime
com.example.data.ThirdPartyType
```

Output files (sau khi build):
- `*-composables.txt` — functions skippable/restartable
- `*-classes.txt` — stable/unstable classes
- `*-composables.csv` / `*-classes.csv` — bulk analyze

> **Pv tip:** "Em check qua Compose Compiler metrics report chứ không đoán — biết chính xác class nào unstable."

### 3. Navigation-Compose 2.8+ type-safe (45p)

**Cũ** (string routes):
```kotlin
NavHost(nav, startDestination = "chat/{id}") {
    composable("chat/{id}") { entry ->
        val id = entry.arguments?.getString("id")
        ChatScreen(id)
    }
}
nav.navigate("chat/${convId}")  // không type-safe, lỗi runtime
```

**Mới** (type-safe với `@Serializable`):
```kotlin
import kotlinx.serialization.Serializable

@Serializable object Conversations
@Serializable data class Chat(val conversationId: String)

NavHost(nav, startDestination = Conversations) {
    composable<Conversations> {
        ConversationsScreen(onOpen = { id -> nav.navigate(Chat(id)) })
    }
    composable<Chat> { entry ->
        val args = entry.toRoute<Chat>()  // type-safe
        ChatScreen(args.conversationId)
    }
}
```

Lợi: compile-time check route + args; refactor rename an toàn.

### 4. Shared element transition (30p)

```kotlin
SharedTransitionLayout {
    AnimatedContent(targetState = showDetail) { showDetail ->
        if (showDetail) {
            Image(
                modifier = Modifier.sharedElement(
                    rememberSharedContentState(key = "avatar"),
                    animatedVisibilityScope = this
                )
            )
        } else {
            // thumbnail view
        }
    }
}
```

Grab Chat use case: conversation list avatar → chat screen header avatar (continuous).

### 5. Modifier.Node (30p)

**Cũ** (`composed`):
```kotlin
fun Modifier.highlight(color: Color) = composed {
    val alpha by animateFloatAsState(0.5f)
    this.background(color.copy(alpha = alpha))
}
// ❌ Composed tạo composable overhead, invalidation rộng
```

**Mới** (`Modifier.Node`):
```kotlin
class HighlightNode(var color: Color) : Modifier.Node(), DrawModifierNode {
    override fun ContentDrawScope.draw() {
        drawRect(color)
        drawContent()
    }
}

data class HighlightElement(val color: Color) : ModifierNodeElement<HighlightNode>() {
    override fun create() = HighlightNode(color)
    override fun update(node: HighlightNode) { node.color = color }
}

fun Modifier.highlight(color: Color) = this then HighlightElement(color)
```

Performance tốt hơn 2-5x cho custom modifier.

### 6. WindowSizeClass + foldable (30p)

```kotlin
val windowSizeClass = currentWindowAdaptiveInfo().windowSizeClass
when (windowSizeClass.windowWidthSizeClass) {
    WindowWidthSizeClass.COMPACT -> SinglePaneLayout()
    WindowWidthSizeClass.MEDIUM -> TwoPaneLayout()
    WindowWidthSizeClass.EXPANDED -> ThreePaneLayout()
}
```

Material 3 Adaptive library: `ListDetailPaneScaffold` cho chat list + detail.

### 7. Accessibility (30p)

```kotlin
@Composable
fun SendButton(onClick: () -> Unit) {
    IconButton(
        onClick = onClick,
        modifier = Modifier
            .size(48.dp)  // minimum touch target
            .semantics {
                contentDescription = "Send message"
                role = Role.Button
            }
    ) {
        Icon(Icons.Default.Send, contentDescription = null)  // description ở parent
    }
}
```

Test với TalkBack: Settings → Accessibility → TalkBack → enable.

Checklist:
- Touch target ≥ 48dp
- Content description cho icon/image có nghĩa
- Heading structure: `Modifier.semantics { heading() }`
- Grouping: `Modifier.semantics(mergeDescendants = true) { }`
- Focus order: `Modifier.focusRequester` + `FocusRequester.createRefs()`

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): Compose Compiler metrics setup

1. Clone [nowinandroid](https://github.com/android/nowinandroid)
2. Setup Compose Compiler Gradle plugin với reportsDestination
3. Build release → đọc `*-composables.txt` trong `build/compose_compiler/`
4. Tìm 1 composable unstable → fix (annotate stability config hoặc refactor)

### Task 2 (2h): Migrate chat screen Day 06a sang Navigation-Compose type-safe

- Define `@Serializable` routes: `Conversations`, `Chat(convId: String)`, `Settings`
- `NavHost` với `composable<Chat>`
- Test deep link `grab://chat/abc123`

### Task 3 (1h): Shared element avatar transition

- Conversations list → tap avatar → ChatScreen → avatar fly-in
- Dùng `SharedTransitionLayout` + `rememberSharedContentState`

### Task 4 (1h): Accessibility pass

- Add `contentDescription` cho mọi Icon
- Ensure touch target 48dp
- Test TalkBack: swipe right/left, double-tap

### Task 5 (1h): WindowSizeClass adaptive

- Compact (phone): 1 pane
- Medium/Expanded (tablet/foldable): 2 pane (list + detail)

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. 3 Compose phases là gì? Cho ví dụ Modifier chạy ở layout phase (skip composition).
2. Strong-skipping bật thế nào? Nhận biết lambda unstable ra sao?
3. Compose Compiler metrics setup — code Gradle đầy đủ.
4. Navigation-Compose type-safe — `@Serializable` route hoạt động thế nào?
5. `composed { }` vs `Modifier.Node` — khác biệt perf?
6. Shared element transition — cần component gì? `SharedTransitionLayout` scope rule?
7. Accessibility: 4 thứ tối thiểu phải có cho button custom?
8. WindowSizeClass breakpoints — COMPACT / MEDIUM / EXPANDED tương ứng width dp bao nhiêu?

## ✅ Checkpoint cuối ngày 06b

- [ ] Compose Compiler metrics chạy, đọc được report
- [ ] Chat screen migrate sang type-safe nav
- [ ] Shared element avatar animation hoạt động
- [ ] TalkBack đi qua được chat screen
- [ ] Trả lời 7/8 câu

**Nếu chưa đạt:** quay lại section Phases + Strong-skipping (quan trọng nhất cho pv).

## 🔗 Resources

- [Compose phases](https://developer.android.com/develop/ui/compose/phases)
- [Compose stability under strong-skipping](https://developer.android.com/develop/ui/compose/performance/stability)
- [Compose Compiler Gradle plugin](https://kotlinlang.org/docs/compose-compiler-migration-guide.html)
- [Navigation-Compose type-safe](https://developer.android.com/guide/navigation/design/type-safety)
- [Shared element transitions](https://developer.android.com/develop/ui/compose/animation/shared-elements)
- [Modifier.Node](https://developer.android.com/develop/ui/compose/custom-modifiers)
- [Accessibility in Compose](https://developer.android.com/develop/ui/compose/accessibility)
- [WindowSizeClass](https://developer.android.com/develop/ui/compose/layouts/adaptive)
