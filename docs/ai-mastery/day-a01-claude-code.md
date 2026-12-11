# Day A01 — Claude Code CLI + VS Code (Skills-first 2026)

> **Thời lượng:** 1.5h | **Mục tiêu:** Dùng Claude Code như daily driver: skills, hooks, memory, subagents, MCP | **Link:** Day 1 Session 1

## 🎯 Mục tiêu học được

- Hiểu Claude Code architecture: CLI, VS Code extension, Agent SDK
- Build custom **skill** (not legacy command) đầu tiên
- Setup **hooks** trong `settings.json` để tự động hoá workflow
- Hiểu **memory system** và cách dùng cho long-running work
- Phân biệt **fork vs fresh subagent**, khi nào dùng cái nào
- Add MCP server đầu tiên (`claude mcp add`)

## 🆕 What's new 2026 (quan trọng)

| Thay đổi | Trước | Giờ (2026) |
|----------|-------|------------|
| **Custom commands** | `.claude/commands/foo.md` primary | **Skills primary** (`.claude/skills/foo/SKILL.md`); commands legacy |
| **Hooks** | Chỉ có PreToolUse | Thêm **UserPromptSubmit, Stop, Notification, PostToolUse** |
| **Memory** | 1 CLAUDE.md | **`.claude/memory/*.md`** với types (user/feedback/project/reference) + MEMORY.md index |
| **Subagents** | Chỉ fresh | **Fork** (inherits context) + fresh; fork cheaper (shared cache) |
| **MCP** | SSE transport | **Stateless + OAuth 2.0** (spec 2026-07-28), SSE deprecated |
| **VS Code ext** | Panel riêng | Tích hợp sâu diff viewer, Cmd+Esc, @-file references |

## 📚 Lý thuyết (30-45p)

### Architecture

```
┌──────────────────────────────┐
│ You (terminal / VS Code)    │
└──────────┬───────────────────┘
           │
    ┌──────▼────────┐
    │  Claude Code  │ (CLI binary)
    └──────┬────────┘
           │
    ┌──────▼──────────────────────────────┐
    │ Model (Opus/Sonnet/Haiku/Fable)     │
    │ + Tools (Bash/Edit/Read/Agent/etc)  │
    │ + MCP servers (external capabilities)│
    │ + Skills (custom workflows)          │
    │ + Hooks (automate behaviors)         │
    │ + Memory (cross-session facts)       │
    └─────────────────────────────────────┘
```

### Skills — primary workflow extension (2026)

**File:** `.claude/skills/<name>/SKILL.md`

```markdown
---
name: review-pr
description: Review current PR diff and post inline comments. Use when user says "review PR" or "/review-pr". Only trigger when there is an open PR context.
---

# Review PR Skill

Steps:
1. Run `gh pr view --json title,body,url`
2. Run `gh pr diff`
3. Analyze diff for correctness bugs, security issues, test coverage
4. Call ReportFindings tool with findings
...
```

→ User type `/review-pr` HOẶC Claude thấy context match description sẽ load skill vào turn.

**Skills vs Commands:**
- Skills are **discoverable** (description matches intent)
- Commands only trigger on exact `/name`
- Skills can run in **background subagent**, commands inline
- 2026: Anthropic recommends skills; commands legacy

### Hooks — automate behaviors

**File:** `.claude/settings.json`

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "./gradlew ktlintFormat"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude done\"'"
          }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo '[prompt] '$(date) >> ~/.claude/prompt-log.txt"
          }
        ]
      }
    ]
  }
}
```

**Hook types 2026:**
- `PreToolUse` — chặn tool call trước khi chạy
- `PostToolUse` — sau khi tool chạy xong (dùng cho auto-format, test)
- `UserPromptSubmit` — khi user gửi prompt
- `Stop` — khi turn kết thúc
- `Notification` — khi Claude cần user attention

### Memory system

**Folder:** `.claude/memory/` (per-project) hoặc `~/.claude/memory/` (global)

**Index file:** `MEMORY.md` (luôn loaded vào context)
```markdown
- [User role](user_role.md) — Senior Android Engineer, 8yr Kotlin+XML
- [Testing preference](feedback_testing.md) — integration tests, no mocks
- [Grab target](project_grab.md) — Interactive Communications team
```

**Memory types** (per frontmatter `type:`):
- `user` — về user (role, preferences)
- `feedback` — guidance đã nhận (what to do/avoid)
- `project` — current work context (goals, timelines)
- `reference` — pointers to external systems (Linear, Grafana URL)

→ Mỗi type có "when to save" rules. Đọc docs chính thức.

### Subagents — fork vs fresh

| Loại | Context | Chi phí | Dùng khi |
|------|---------|---------|----------|
| **Fork** | Inherits parent full context | Rẻ (shares cache) | Research/writing sub-task, parent context đã đủ |
| **Fresh** (general-purpose, Explore, etc.) | Zero context, cần briefing | Đắt hơn (no shared cache) | Search/explore mới, không cần parent context |

**Rule of thumb:** Fork cho "work I'd do myself if context allowed". Fresh cho "research I need an independent view on".

### MCP — add external capabilities

```bash
# Add Puppeteer MCP server
claude mcp add puppeteer npx -y @modelcontextprotocol/server-puppeteer

# Add SQLite
claude mcp add sqlite npx -y @modelcontextprotocol/server-sqlite /path/to.db

# List
claude mcp list
```

**Config:** `.mcp.json` ở project root (checked into git) hoặc `~/.claude.json` (user-level).

**2026 spec (2026-07-28):**
- **Stateless** (sessions không giữ state giữa calls)
- **OAuth 2.0** authentication
- **9,400+ servers** in ecosystem (official + community)
- Transports: **stdio** (local primary), **HTTP streaming** (remote). SSE deprecated.

### VS Code extension

- `Cmd+Esc` (Mac) / `Ctrl+Esc` (Win/Linux) — open Claude panel
- Diff editor hiển thị changes trước approve
- `@file` reference
- Terminal tích hợp vẫn dùng `claude` CLI song song

## 💻 Thực chiến (45-60p)

### Exercise 1 — Build 1 custom skill (20p)

Tạo skill `android-vm-gen`:

**File:** `.claude/skills/android-vm-gen/SKILL.md`
```markdown
---
name: android-vm-gen
description: Generate an Android ViewModel with StateFlow UI state, following MVVM + Clean Architecture. Use when user says "generate ViewModel for X" or "/android-vm-gen Y".
---

# Android ViewModel Generator

Given a feature name {name}:
1. Create `{name}UiState.kt` (sealed interface Loading/Success/Error)
2. Create `{name}ViewModel.kt` with:
   - Inject use case via Hilt
   - `_uiState = MutableStateFlow(Loading)`
   - `uiState = _uiState.asStateFlow()`
   - `fun onEvent(e: {name}Event)` reducer
3. Create unit test with Turbine + MockK
4. Follow project's existing conventions (check 1 ViewModel first)
```

Test: trong Claude Code, gõ `/android-vm-gen UserProfile` — verify skill chạy.

### Exercise 2 — Setup auto-format hook (15p)

Add vào `.claude/settings.json`:
```json
{
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write", "hooks": [
        { "type": "command", "command": "ktlint -F {{FILE_PATH}} 2>/dev/null || true" }
      ]}
    ]
  }
}
```

Edit 1 file Kotlin — verify ktlint tự chạy.

### Exercise 3 — Fork subagent demo (10p)

Trong 1 Claude Code session đang code 1 feature, delegate research sang fork:

```
> /agent Use a fork to research the latest Jetpack Compose state pattern for chat list auto-scroll. Report back 3 key findings.
```

→ Observe: fork chạy background, parent continue. Khi fork done → notification.

### Exercise 4 — Add MCP server (5p)

```bash
claude mcp add filesystem npx -y @modelcontextprotocol/server-filesystem /Users/you/work
# Verify in Claude:
> list files in work
```

## 🧪 Bài tập đóng cửa (15-20p)

1. Skill vs Command — 3 khác biệt?
2. PostToolUse hook dùng cho gì? 2 ví dụ.
3. Memory types — kể 4 và khi nào save mỗi loại?
4. Fork vs fresh subagent — rule of thumb?
5. MCP spec 2026-07-28 có gì mới so với trước?

## ✅ Checkpoint

- [ ] Build + test 1 custom skill
- [ ] Setup 1 hook auto-format
- [ ] Add 1 MCP server và call thành công
- [ ] Giải thích fork vs fresh với ví dụ cụ thể

## 🔗 Resources

- [Claude Code docs](https://docs.claude.com/claude-code) ⭐
- [Skills guide](https://docs.claude.com/claude-code/skills)
- [Hooks reference](https://docs.claude.com/claude-code/hooks)
- [MCP spec 2026-07-28](https://modelcontextprotocol.io)
- [Agent SDK](https://docs.claude.com/agent-sdk)
