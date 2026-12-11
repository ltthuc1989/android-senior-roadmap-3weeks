# Day A04 — Prompt Engineering cho Android Dev

> **Thời lượng:** 1.5h | **Mục tiêu:** Viết prompt sinh code chất lượng ngay lần đầu, giảm vòng lặp | **Link ngày:** Day 2 Session 2

## 🎯 Mục tiêu học được

- 5 pattern core: **role priming, chain-of-thought, few-shot, grounding, constraint**
- Viết prompt Android cụ thể (ViewModel, Compose, test, refactor)
- Biết khi nào prompt dài vs ngắn
- Tránh prompt bloat
- Dùng temperature / model size đúng task

## 🆕 What's new 2026

- **Model routing**: nhỏ (Haiku) cho boilerplate, lớn (Opus) cho refactor
- **Prompt caching**: Anthropic & Gemini cache đoạn prompt lặp → giảm 90% cost
- **Structured output** (JSON schema) với tool use → ít hallucination
- **Reasoning models** (Opus, o1, Gemini Thinking) — không cần chain-of-thought explicit nữa
- Context window 1M+ (Gemini) — paste full module vẫn ok

## 📚 Lý thuyết (30-45p)

### 5 pattern core

#### 1. Role priming
```
You are a senior Android engineer with 10 years experience, specializing in 
Jetpack Compose, Kotlin Multiplatform, and performance optimization at scale.
```
→ Model "vào vai" → code chất lượng cao hơn.

#### 2. Chain-of-thought (CoT)
```
Before writing code, think step by step:
1. What are the inputs and outputs?
2. What edge cases exist?
3. What's the time/space complexity?
Then write the implementation.
```
→ Giảm bug logic. Với reasoning models (Opus 4.7, o1, Gemini Thinking) có thể bỏ.

#### 3. Few-shot
Cho 1-2 ví dụ input/output trước khi hỏi:
```
Example:
Input: ViewState with loading flag + data list
Output: sealed interface UiState { object Loading; data class Success(items: List<Item>); data class Error(msg: String) }

Now do the same for: a user profile screen with avatar, name, email, edit button.
```

#### 4. Grounding (quan trọng nhất)
Dán code hiện có, Claude/Cursor tham chiếu được:
```
Given this ViewModel:
<paste existing code>

Refactor it to use StateFlow<UserUiState> (sealed interface) 
instead of multiple LiveData fields.
```

#### 5. Constraint (ép output)
```
Constraints:
- Must use Hilt for DI
- Must use Turbine for Flow tests  
- Must NOT use Mockito (project uses MockK)
- Must NOT suggest GlobalScope
- Response format: full Kotlin file, no prose
```

### Temperature / model choice

| Task | Model | Temp |
|------|-------|------|
| Sinh boilerplate (DTO, mapper) | Haiku | 0 |
| Refactor logic | Sonnet | 0.2 |
| Architecture decision | Opus | 0.3-0.5 |
| Brainstorm UX | Opus | 0.7 |
| Debug stack trace | Sonnet | 0 |

## 💻 Thực chiến (45-60p)

### 10 Prompt mẫu Android — before/after

#### 1. Generate ViewModel (SAI vs ĐÚNG)

**SAI (vague):**
> make a viewmodel for login

**ĐÚNG (grounded + constrained):**
```
Generate `LoginViewModel` following project conventions in CLAUDE.md:
- `StateFlow<LoginUiState>` where LoginUiState is sealed interface 
  (Idle, Submitting, Success(userId), Error(messageRes: Int))
- `fun submit(email: String, password: String)` validates then calls
  `authRepository.login(email, password): Result<String>`
- Validation: email format, password length >= 8
- Dispatch IO via injected `@IoDispatcher` CoroutineDispatcher
- Include `LoginViewModelTest` with Turbine, MockK, TestDispatcher
- Cover: valid input → Success, invalid email → Error, repo fail → Error
```

#### 2. Compose screen with Material 3

**ĐÚNG:**
```
Create ConversationListScreen (Compose):
- Scaffold with TopAppBar titled "Chats", Material 3 color scheme
- LazyColumn, pull-to-refresh with Modifier.pullRefresh
- Each row: Avatar (24dp) + name + last message preview + timestamp (relative)
- Empty state: centered icon + "No conversations"
- Loading: CircularProgressIndicator
- Error: SnackbarHostState
- Preview with @PreviewParameter for 3 states
- Collects StateFlow with collectAsStateWithLifecycle()
- NO xml, NO androidx.compose.material (M2) imports
```

#### 3. Turbine test

**ĐÚNG:**
```
Add unit test `LoginViewModelTest.submit_withValidInput_emitsSuccess`:
- Use runTest with StandardTestDispatcher
- Mock authRepository.login returns Result.success("user-123")
- viewModel.state.test { } (Turbine)
- Assert emissions: Idle → Submitting → Success("user-123")
- awaitComplete() check
```

#### 4. RxJava → Flow migration

**ĐÚNG:**
```
Migrate `UserRepository.observeUser(id: String): Observable<User>` to 
`fun observeUser(id: String): Flow<User>`.
- Preserve: hot stream semantics (shareIn WhileSubscribed 5000)
- Error handling: catch, emit via sealed Resource<User>
- Dispatch IO
- Keep all 3 call sites updated (search with codebase)
```

#### 5. XML → Compose

**ĐÚNG:**
```
Migrate `fragment_profile.xml` + `ProfileFragment.kt` to `ProfileScreen.kt` 
(Composable) + `ProfileViewModel.kt`. Preserve exact behavior:
- Avatar click → gallery picker
- Edit name → inline TextField
- Save → calls repo.updateProfile
State via StateFlow<ProfileUiState>. Remove old fragment + xml after.
```

#### 6. Crash analysis

**ĐÚNG:**
```
This Fabric crash from prod (3000 users affected):
<paste stack trace>

1. Root cause hypothesis (ranked by likelihood)
2. Minimal repro steps
3. Fix with code diff
4. Regression test covering this
```

#### 7-10 (xem [prompts-library.md](prompts-library.md) cho 30+ prompt chi tiết)

## 🧪 Bài tập đóng cửa (15-20p)

1. Prompt bloat là gì? Dấu hiệu nhận ra?
2. Khi nào CoT thừa với Opus 4.7?
3. Prompt caching Anthropic yêu cầu structure thế nào?
4. Grounding hiệu quả khác few-shot chỗ nào?
5. Viết 1 prompt sinh Room DAO cho `MessageEntity` có FTS5, index theo conversationId.

## ✅ Checkpoint

- [ ] 10 prompt mẫu đã thử, chọn 3 prompt vào thư viện cá nhân
- [ ] Phân biệt rõ 5 pattern core
- [ ] Biết chọn Haiku/Sonnet/Opus theo task
- [ ] Setup prompt caching (nếu dùng API trực tiếp)

## 🔗 Resources

- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [OpenAI Prompting Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Prompt Caching Anthropic](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Learn Prompting (free)](https://learnprompting.org/)
