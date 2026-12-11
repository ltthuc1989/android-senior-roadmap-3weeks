# Day A05 — Spec-Driven Development với AI

> **Thời lượng:** 1.5h | **Mục tiêu:** Viết spec trước, AI implement — giảm bug, tăng maintainability | **Link ngày:** Day 3 Session 1

## 🎯 Mục tiêu học được

- Hiểu spec-driven vs vibe-coding
- Viết spec markdown cho 1 Android feature
- TDD-with-AI: viết test trước, AI implement
- Khi nào dùng spec-driven, khi nào bỏ qua

## 🆕 What's new 2026

- **AWS Kiro IDE** — IDE spec-first, auto-sinh spec từ requirement
- **GitHub Spec Kit** (open source, 2025) — standardize spec format
- **Anthropic Skills** — một dạng spec thu nhỏ reusable
- **Jetpack Compose "Design to Code"** AI tooling
- Kiro vòng đời: requirements → design → tasks → code

## 📚 Lý thuyết (30-45p)

### Vibe-coding vs Spec-driven

| Vibe-coding | Spec-driven |
|-------------|-------------|
| "Gõ gõ xem AI ra gì" | "Viết spec, AI thực thi" |
| Nhanh với task nhỏ | Nhanh HƠN với task lớn |
| Refactor pain | Dễ refactor, spec là nguồn truth |
| Test sau | Test từ spec, có coverage ngay |
| Hard to onboard người mới | Spec = onboarding doc |

### Khi nào dùng?

**Dùng spec-driven:**
- Feature > 3 file
- Nhiều người đụng vào
- Spec = contract giữa PM/designer/dev
- Có security/compliance cần audit

**Bỏ qua (dùng vibe-coding):**
- Util function đơn giản
- One-liner refactor
- Prototype throwaway
- Bug fix nhỏ

### Spec format chuẩn

```markdown
# Spec: Conversation List Screen

## Context
What screen is this? Why needed?

## User stories
- As a user, I can see all my conversations sorted by latest message.
- As a user, I can filter by unread.
- As a user, I can tap to open a conversation.

## Acceptance criteria (testable)
- [ ] Shows at most 50 conversations, paginates on scroll
- [ ] Empty state shown when zero conversations
- [ ] Pull-to-refresh triggers reload
- [ ] Tap row navigates with conversationId param

## API / Data
- GET /conversations?limit=50&after=lastId
- Response: Conversation { id, title, lastMessage, unreadCount, timestamp }
- Local cache: Room DB table `conversations`

## UI / UX
- LazyColumn, Material 3
- Avatar (40dp) + title + preview + timestamp
- Unread: bold title + badge
- Pull-to-refresh with PullToRefreshContainer

## Non-functional
- Load time < 500ms (local), < 2s (network)
- Offline-first: show cache even without network
- Accessibility: TalkBack reads "<title>, last message <time> ago, <n> unread"

## Dependencies
- ConversationsRepository (exists)
- Hilt graph
- NavController wiring

## Out of scope
- Message detail screen (separate spec)
- Push notifications
```

## 💻 Thực chiến (45-60p)

### Bài 1 — Viết spec cho AI Smart Reply chat (30p)

Tạo file `docs/specs/smart-reply.md`:

```markdown
# Spec: AI Smart Reply in Chat

## Context
Grab Chat: suggest 3 quick replies based on last 5 messages. On-device via ML Kit.

## User stories
- As a chat user, I see 3 reply suggestions above keyboard.
- Tap a suggestion → sends immediately.
- Can dismiss suggestions, continue typing.

## Acceptance criteria
- [ ] 3 suggestions generated within 300ms (on-device ML Kit)
- [ ] Hidden when input is empty & no suggestions available
- [ ] Shown on message receive, hidden on manual typing
- [ ] Privacy: ML Kit runs on-device, no network call
- [ ] Fallback: if ML Kit fails, hide gracefully

## API
- ML Kit SmartReply.getClient().suggestReplies(conversationHistory: List<TextMessage>)

## UI  
- Row of 3 Chips above TextField
- Chip style: Material 3 FilterChip
- Enter animation: slideInVertically
- Exit animation: slideOutVertically

## Non-functional
- No crash if ML Kit model missing — graceful hide
- Memory: model lazy-loaded on first open, released on screen leave

## Dependencies
- ChatViewModel.messages (StateFlow<List<Message>>)
- Add dep: com.google.mlkit:smart-reply

## Tests
- Given 5 messages → emits 3 suggestions within 500ms (TestDispatcher)
- Given empty history → emits empty list
- Given ML Kit error → emits empty list, logs to Crashlytics
```

→ Giao spec này cho Claude Code: *"Implement this spec in the existing chat feature module."*

### Bài 2 — TDD-with-AI (20p)

Viết test trước:

```kotlin
class SmartReplyUseCaseTest {
  @Test fun `given 5 messages, emits 3 suggestions`() = runTest {
    val messages = listOf(
      Message("hi", from = "other"),
      Message("hello", from = "me"),
      Message("how are you?", from = "other"),
      Message("good", from = "me"),
      Message("want to grab coffee?", from = "other"),
    )
    val useCase = SmartReplyUseCase(FakeMLKitClient)
    val result = useCase(messages)
    assertThat(result).hasSize(3)
  }

  @Test fun `given empty history, emits empty`() = runTest {
    val useCase = SmartReplyUseCase(FakeMLKitClient)
    assertThat(useCase(emptyList())).isEmpty()
  }
}
```

→ Claude Code: *"Implement SmartReplyUseCase to pass these tests."*

### Bài 3 — Spec → feature complete (10p)

Dùng Claude Code chạy end-to-end:
1. `/clear` 
2. Attach spec `smart-reply.md`
3. Prompt: *"Read the spec. Plan phases. Implement phase 1 (use case). Run tests. Phase 2 (ViewModel). Phase 3 (UI). Commit each phase separately."*

## 🧪 Bài tập đóng cửa (15-20p)

1. Spec bao nhiêu dòng là đủ? Dấu hiệu quá chi tiết?
2. TDD-with-AI khác TDD cổ điển chỗ nào (practically)?
3. Khi spec sai, AI vẫn implement sai — làm sao catch?
4. Spec cho util đơn giản là over-engineering, ví dụ?
5. Viết spec cho feature "offline message queue" (~30 dòng).

## ✅ Checkpoint

- [ ] 1 spec `smart-reply.md` đã viết
- [ ] AI implement feature end-to-end từ spec, ít revision
- [ ] TDD-with-AI: test trước, implement sau, pass ngay
- [ ] Phân biệt rõ khi nào spec vs vibe

## 🔗 Resources

- [AWS Kiro IDE](https://kiro.dev/)
- [GitHub Spec Kit](https://github.com/github/spec-kit)
- [Anthropic Skills guide](https://docs.claude.com/en/docs/claude-code/skills)
- [TDD with AI — Martin Fowler](https://martinfowler.com/articles/exploring-gen-ai.html)
