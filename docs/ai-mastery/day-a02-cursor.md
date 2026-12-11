# Day A02 — Cursor Fluency

> **Thời lượng:** 1.5h | **Mục tiêu:** Dùng Cursor thạo cho Android development | **Link ngày:** Day 1 Session 2

## 🎯 Mục tiêu học được

- Phân biệt **Chat** (`Cmd+L`) vs **Composer** (`Cmd+I`) vs **Agent mode**
- Dùng **@-references** để ground context chính xác
- Viết `.cursorrules` cho Android Kotlin project
- Dùng Tab completion đúng cách (không auto-accept mù)
- Hiểu Shadow Workspace để agent chạy an toàn

## 🆕 What's new 2026

- **Agent mode** autonomous multi-file edit (giống Claude Code)
- **Background Agents** chạy task offline, PR mở sẵn khi về
- **Bugbot** inline bug catcher trên PR
- **`.cursor/rules/*.mdc`** thay thế dần `.cursorrules` (có frontmatter + scoped)
- Context window tăng đến 200K+ với Sonnet/Opus
- **Memories** auto-persist preference cross-project

## 📚 Lý thuyết (30-45p)

### Đọc
- [Cursor docs](https://docs.cursor.com/) — tour chính thức
- [Cursor rules guide](https://docs.cursor.com/context/rules)
- [Agent mode overview](https://docs.cursor.com/agent)

### 3 chế độ chính

| Mode | Phím | Dùng khi |
|------|------|----------|
| **Tab** | Gõ code | Auto-complete thông minh (Supermaven engine) |
| **Chat** (`Cmd+L`) | Hỏi-đáp | Hỏi về code, explain, không edit |
| **Composer** (`Cmd+I`) | Multi-file edit | Thay đổi nhiều file cùng lúc |
| **Agent** (trong Composer) | Multi-step | AI tự plan + execute + verify |

### @-references core

- `@file:path/to/File.kt` — kéo file cụ thể
- `@folder:app/src/main/java/.../feature` — kéo folder
- `@web` — search Google real-time
- `@docs` — Android Developer docs đã index
- `@git` — commit history, diff
- `@codebase` — semantic search toàn project
- `@terminal` — kết quả lệnh gần nhất

## 💻 Thực chiến (45-60p)

### Bài 1 — Cài + config (10p)

```bash
# Download: cursor.com
# Mở Android project
# Cmd+Shift+P → "Configure Codebase Indexing" → Enable
```

### Bài 2 — Viết `.cursor/rules/android.mdc` (20p)

```markdown
---
description: Android Kotlin + Compose project conventions
globs: ["**/*.kt", "**/*.kts"]
alwaysApply: true
---

# Android Conventions

- Prefer **Kotlin idioms** (data class, sealed, when exhaustive) over Java patterns.
- Async: **Coroutines + Flow**. Never use RxJava in new code.
- UI: **Jetpack Compose** + Material 3. Do NOT suggest XML Views unless migrating.
- DI: **Hilt**. Not Koin, not Dagger-only.
- State: `StateFlow<UiState>` where UiState is sealed interface (Loading/Success/Error).
- Testing: Turbine for Flow, MockK (not Mockito), `runTest` + TestDispatcher.
- Compose Compiler: project uses **Kotlin 2.0.20+ strong-skipping** — do NOT reflex-annotate @Immutable/@Stable.
- Modules: multi-module (`:feature:*`, `:core:*`, `:data:*`). Follow dependency rule (feature → core).
- Naming: ViewModels end with `ViewModel`, states with `UiState`, use cases with `UseCase`.

## File templates

When asked to generate a new feature, scaffold:
- `feature/<name>/ui/<Name>Screen.kt` (Composable)
- `feature/<name>/ui/<Name>ViewModel.kt`
- `feature/<name>/ui/<Name>UiState.kt`
- `feature/<name>/domain/<Verb><Noun>UseCase.kt`
- Test: `feature/<name>/ui/<Name>ViewModelTest.kt`
```

### Bài 3 — Composer multi-file edit (15p)

Bật Composer (`Cmd+I`), gõ:

> Create a new feature `conversationList`: ConversationListScreen (Compose with LazyColumn), ConversationListViewModel (StateFlow), ConversationUiState (sealed), GetConversationsUseCase (suspend). Follow project conventions. Include ViewModel unit test with Turbine.

→ Xem Cursor plan + apply vào 5 file. Review từng diff trước khi accept.

### Bài 4 — Agent mode với background task (15p)

> Agent mode: Migrate `LegacyLoginFragment.kt` from XML Views + RxJava to Compose + Coroutines. Keep same behavior. Add tests. Verify build passes.

→ Để agent chạy, xem checkpoint, approve khi diff hợp lý.

## 🧪 Bài tập đóng cửa (15-20p)

1. Khi nào dùng Chat vs Composer vs Agent?
2. `@file:foo.kt` khác `@folder:feature/foo/` chỗ nào về cost token?
3. Tab completion hỗn với Composer — risk là gì? Mitigate thế nào?
4. `.cursor/rules/*.mdc` có 4 kiểu: `always`, `auto-attached`, `agent-requested`, `manual` — ví dụ cho mỗi kiểu?
5. Shadow Workspace an toàn hơn direct edit chỗ nào?

## ✅ Checkpoint

- [ ] Có `.cursor/rules/android.mdc` áp dụng cho project
- [ ] Composer sinh feature mới đúng conventions (5 file + test)
- [ ] Hiểu khi nào dùng `@codebase` vs `@folder` để tiết kiệm token
- [ ] Review diff cẩn thận trước mỗi Accept

## 🔗 Resources

- [Cursor Directory](https://cursor.directory/) — community rules
- [Awesome Cursor Rules](https://github.com/PatrickJS/awesome-cursorrules)
- [Cursor pricing](https://cursor.com/pricing) — Pro $20/tháng
- [Cursor blog — background agents](https://cursor.com/blog)
