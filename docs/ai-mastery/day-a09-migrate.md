# Day A09 — Legacy XML → Compose Migration với AI

> **Thời lượng:** 1.5h | **Mục tiêu:** Migrate 1 Fragment XML → Compose dùng AI, workflow áp dụng lại được | **Link ngày:** Day 5 Session 1

## 🎯 Mục tiêu học được

- 4-phase migration pattern (extract → generate → replace → cleanup)
- Prompt cụ thể cho từng phase
- Tránh **big-bang rewrite** (risk cao)
- Dùng Composable + AndroidView để coexist tạm
- Verify behavior parity (test lại tính năng cũ)

> ⚠️ **Critical cho bạn**: candidate 8yr Kotlin+XML, 0 Compose prod exp — đây là ngày học "từ zero to migration pro" với AI hỗ trợ. Link chéo [Day 06a](../week-1/day-06a-compose-fundamentals.md) + [Day 06b](../week-1/day-06b-compose-advanced.md) của Grab roadmap.

## 🆕 What's new 2026

- **`AndroidView` + `ComposeView`** bidirectional interop stable
- Navigation Compose 2.8+ type-safe routes (smooth migration from Navigation Fragment)
- **Compose + Fragment coexist** — có thể host Composable trong Fragment
- Strong-skipping default (Kotlin 2.0.20+) → ít boilerplate stability

## 📚 Lý thuyết (30-45p)

### Vì sao không big-bang

- App production có 50-200 screens → rewrite đồng loạt = 6 tháng freeze feature
- Risk hồi quy UI/UX
- Dependency chéo (navigation graph, DI graph)
- Business không chịu

### 4-phase migration pattern

```
Phase 1 — Extract state
  XML + Fragment → identify UI state, intent, side effects
  Output: UiState sealed interface + Intent sealed class
  
Phase 2 — Generate Composable
  Given UiState, generate Composable + Preview
  Still inside same Fragment (host via ComposeView)
  
Phase 3 — Replace Fragment 
  Fragment → Composable Screen, navigate from NavHost
  Keep business logic (ViewModel unchanged)
  
Phase 4 — Cleanup
  Remove XML, old Fragment
  Migrate test to Compose test
  Verify golden path
```

### Interop safety nets

- **`ComposeView` in XML**: host 1 Composable trong screen XML (dần thay)
- **`AndroidView` in Compose**: wrap View cũ (e.g., legacy chart lib)
- **Fragment with ComposeView**: giữ Fragment lifecycle, nhét Compose vào

## 💻 Thực chiến (45-60p)

### Target: Migrate `ProfileFragment`

Giả định:
- `fragment_profile.xml`: ImageView avatar + TextView name + Button edit
- `ProfileFragment.kt`: findViewById + setOnClickListener + observe LiveData

### Phase 1 — Extract state (15p)

Prompt Claude Code:

```
Analyze fragment_profile.xml and ProfileFragment.kt.
Extract UI state as a sealed interface ProfileUiState with:
- Loading
- Success(profile: Profile)
- Error(messageRes: Int)
And intents as sealed interface ProfileIntent:
- Refresh
- EditName(newName: String)
- ChangeAvatar(uri: Uri)

Create files:
- ui/profile/ProfileUiState.kt
- ui/profile/ProfileIntent.kt

Do NOT modify Fragment or XML yet.
```

### Phase 2 — Generate Composable + Preview (20p)

```
Generate ProfileScreen Composable in ui/profile/ProfileScreen.kt:
- Accepts (state: ProfileUiState, onIntent: (ProfileIntent) -> Unit)
- Material 3, Scaffold with TopAppBar("Profile")
- Loading: centered CircularProgressIndicator
- Success: Column with AsyncImage avatar (coil), TextField name (editable), Button "Save"
- Error: Text with retry Button
- Preview @Preview for 3 states (use @PreviewParameter)
- Use collectAsStateWithLifecycle in ProfileScreenHost that wraps with viewModel

Do NOT touch existing Fragment yet.
```

Verify Preview trong Android Studio.

### Phase 3 — Replace (15p)

```
Replace ProfileFragment with ComposeView hosting ProfileScreenHost:
Option A (keep Fragment, migrate content):
  - ProfileFragment.onCreateView returns ComposeView{ setContent { ProfileScreenHost() } }
  - Remove findViewById, LiveData observer in Fragment
  - ViewModel unchanged

Option B (full replacement via NavHost):
  - Add composable("profile") { ProfileScreenHost() } in NavHost
  - Remove ProfileFragment from NavGraph XML
  - Update all navigate calls

Use Option A for this migration (safer).
```

### Phase 4 — Cleanup + test (10p)

```
Now:
- Delete fragment_profile.xml
- Keep ProfileFragment only as ComposeView host (minimal)
- Migrate ProfileFragmentTest → ProfileScreenTest using createComposeRule()
- Run full test suite to verify no regression
```

Verify in emulator:
- [ ] Avatar loads
- [ ] Name editable
- [ ] Save works
- [ ] Error state recoverable

## 🧪 Bài tập đóng cửa (15-20p)

1. Nếu Fragment có `onActivityResult` (legacy) — migrate phase nào?
2. Navigation argument passing: Fragment Bundle vs Compose argument — tương đương sao?
3. Data binding (XML `<layout>`) migration — cách handle?
4. LiveData observe inside Compose — dùng `.observeAsState()` hay convert sang Flow?
5. Khi nào CHỌN giữ Fragment làm host thay vì replace hoàn toàn?

## ✅ Checkpoint

- [ ] 1 Fragment đã migrate thành công
- [ ] Preview render OK cho 3 states
- [ ] Test migrate sang Compose test API (`createComposeRule`)
- [ ] Không regression khi dùng app
- [ ] Workflow 4-phase thành muscle memory

## 🔗 Resources

- [Compose migration guide — Android Developers](https://developer.android.com/jetpack/compose/migrate)
- [Compose interop with Views](https://developer.android.com/jetpack/compose/migrate/interoperability-apis)
- [Codelab: Migrate Views to Compose](https://developer.android.com/codelabs/jetpack-compose-migration)
- [Chris Banes talks on Compose migration](https://chrisbanes.me/)
- Grab roadmap [Day 06a Fundamentals](../week-1/day-06a-compose-fundamentals.md), [06b Advanced](../week-1/day-06b-compose-advanced.md)
