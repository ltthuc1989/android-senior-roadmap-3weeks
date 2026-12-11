# Day A08 — Build Feature End-to-End với Claude Code

> **Thời lượng:** 1.5h | **Mục tiêu:** Ship 1 feature Android từ idea → code → test → commit chỉ dùng Claude Code | **Link ngày:** Day 4 Session 2

## 🎯 Mục tiêu học được

- Workflow Claude Code end-to-end 1 feature
- Dùng `/init`, spec, generate, test, verify, commit
- Đo thời gian + chất lượng vs code tay
- Build **AI Smart Reply chat screen** (tie thẳng Grab Interactive Communications target)

## 🆕 What's new 2026

- **Compose + ML Kit SmartReply** stack sẵn, dưới 50 dòng Kotlin
- Claude Code `/compact` giữa sprint để giữ context sạch
- **Macrobenchmark 1.3+** integrate CI nhẹ nhàng
- Baseline Profile sinh ra tự động theo module

## 📚 Lý thuyết (30-45p)

### Workflow chuẩn

```
1. /init         → CLAUDE.md
2. Spec          → docs/specs/<feature>.md
3. Plan          → plan mode (ExitPlanMode approve)
4. Generate      → Claude edit files
5. Test          → run tests, fix
6. Review        → self-review diff
7. Commit        → semantic commit message
```

### Feature target: AI Smart Reply chat screen

**Why this feature:**
- Tie trực tiếp sản phẩm Grab (chat)
- Dùng on-device AI (ML Kit) — nice for portfolio
- Scope vừa đủ 90p: 1 use case + 1 ViewModel + 1 Composable + tests

## 💻 Thực chiến (45-60p)

### Phase 0 — Setup project (10p)

```bash
# Tạo app mới nếu chưa có
# Android Studio → New Project → Empty Activity → Kotlin + Compose
cd ~/AndroidProjects/smart-chat-demo

# Init Claude Code
claude /init
# Edit CLAUDE.md: thêm mô tả stack (Compose, Hilt, Turbine, MLKit)

# Add dep in app/build.gradle.kts:
# implementation("com.google.mlkit:smart-reply:17.0.4")
# implementation("com.google.dagger:hilt-android:2.56")
```

### Phase 1 — Spec (10p)

Tạo `docs/specs/smart-reply.md` (xem [day-a05-spec-driven.md](day-a05-spec-driven.md) full spec).

### Phase 2 — Plan (5p)

```
claude --permission-mode plan
> Read docs/specs/smart-reply.md. Plan phases to implement. 
  Output phase list.
> ExitPlanMode
```

Expected 3 phases: use case → ViewModel → UI.

### Phase 3 — Phase 1: Use Case (15p)

```
> Implement Phase 1 (SmartReplyUseCase + test).
```

Expected files:
- `domain/SmartReplyUseCase.kt`:
```kotlin
class SmartReplyUseCase @Inject constructor(
  private val smartReply: SmartReplyGenerator,
) {
  suspend operator fun invoke(messages: List<Message>): List<String> =
    withContext(Dispatchers.Default) {
      if (messages.isEmpty()) return@withContext emptyList()
      val conversation = messages.takeLast(10).map { m ->
        if (m.fromMe) TextMessage.createForLocalUser(m.text, m.timestamp)
        else TextMessage.createForRemoteUser(m.text, m.timestamp, m.senderId)
      }
      try {
        smartReply.suggestReplies(conversation).await().suggestions.map { it.text }
      } catch (e: Exception) {
        emptyList()
      }
    }
}
```

- Test:
```kotlin
class SmartReplyUseCaseTest {
  @Test fun `empty history emits empty`() = runTest {
    val useCase = SmartReplyUseCase(FakeGenerator())
    assertThat(useCase(emptyList())).isEmpty()
  }

  @Test fun `error from ML Kit returns empty`() = runTest {
    val useCase = SmartReplyUseCase(FakeGenerator(error = true))
    assertThat(useCase(listOf(Message("hi", fromMe = false)))).isEmpty()
  }
}
```

### Phase 4 — Phase 2: ViewModel (15p)

```
> Phase 2: ChatViewModel that observes messages, calls SmartReplyUseCase 
  on new remote message, exposes suggestions StateFlow.
  Include test using Turbine + MockK.
```

### Phase 5 — Phase 3: UI (15p)

```
> Phase 3: ChatScreen Composable. LazyColumn messages, 
  Row of 3 FilterChips above TextField when suggestions non-empty.
  Material 3. Preview with sample state.
```

### Phase 6 — Verify + Commit (10p)

```bash
./gradlew testDebugUnitTest
./gradlew assembleDebug
./gradlew lint

# If pass:
git add -A
git commit -m "feat(chat): AI Smart Reply via ML Kit on-device

- SmartReplyUseCase wraps MLKit SmartReply with Flow
- ChatViewModel observes messages, emits suggestions StateFlow
- ChatScreen shows 3 FilterChips when suggestions available
- Offline-first: ML Kit runs on-device, no network
- Tested: Turbine + MockK, empty/error/happy path

Co-Authored-By: Claude Code"
```

### Đo productivity

Note lại:
- **Thời gian tay (estimate):** ~4 giờ (code + test + debug)
- **Thời gian với Claude Code:** ~90 phút
- **Coverage sinh ra:** 85%+
- **Lần revise:** 2-3 (ML Kit async pattern, Compose chip layout)

## 🧪 Bài tập đóng cửa (15-20p)

1. Nếu test fail sau Phase 2 — làm sao Claude Code không continue Phase 3?
2. `/compact` giữa phase có mất kiến trúc không? Cách giữ context?
3. Commit gộp cả 3 phase vs commit riêng — ưu/nhược?
4. Baseline Profile cho feature này sinh ra sao, bằng Claude Code lệnh nào?
5. ML Kit SmartReply chỉ support English — alternative on-device cho Vietnamese?

## ✅ Checkpoint

- [ ] Smart Reply chat screen chạy được trên emulator
- [ ] 3 test pass
- [ ] Đo và note thời gian vs estimate code tay
- [ ] Commit sạch, có Co-Authored
- [ ] Hiểu rõ 7 bước workflow Claude Code chuẩn

## 🔗 Resources

- [ML Kit SmartReply](https://developers.google.com/ml-kit/language/smart-reply/android)
- [Compose Chip docs](https://developer.android.com/jetpack/compose/components/chip)
- [Hilt + ViewModel](https://developer.android.com/training/dependency-injection/hilt-jetpack)
- [Claude Code workflow — Anthropic blog](https://www.anthropic.com/engineering)
