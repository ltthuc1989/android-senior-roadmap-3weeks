# Day A03 — GitHub Copilot + So Sánh 3 Tools

> **Thời lượng:** 1.5h | **Mục tiêu:** Dùng được Copilot ở mức pro + chọn stack 3 tools phù hợp | **Link ngày:** Day 2 Session 1

## 🎯 Mục tiêu học được

- Dùng Copilot chat commands (`/explain`, `/fix`, `/tests`, `/doc`)
- Dùng `@workspace` để ground codebase
- Copilot **Agent mode** trong VS Code
- So sánh 3 tools (Claude Code / Cursor / Copilot) cho Android workflow
- Chọn **stack cuối cùng** cho bạn

## 🆕 What's new 2026

- **Copilot Agent mode** (GA 2025): multi-step, planner+executor giống Cursor
- **Copilot Workspace**: task-oriented IDE browser-based
- **Custom instructions** `.github/copilot-instructions.md` (giống `.cursorrules`)
- **Model picker**: GPT-4o, Claude Sonnet, Gemini trong cùng UI
- **Copilot Extensions**: 3rd-party integrate (MongoDB, Stripe, etc)
- Pricing xuống $10/tháng individual, free tier có limit

## 📚 Lý thuyết (30-45p)

### Đọc
- [Copilot docs](https://docs.github.com/en/copilot)
- [Copilot chat cheatsheet](https://docs.github.com/en/copilot/using-github-copilot/copilot-chat/github-copilot-chat-cheat-sheet)
- [Agent mode](https://docs.github.com/en/copilot/how-tos/agents)

### Chat slash commands core

| Command | Dùng |
|---------|------|
| `/explain` | Giải thích selection |
| `/fix` | Sửa bug hiện tại |
| `/tests` | Sinh unit test |
| `/doc` | Viết docstring/KDoc |
| `/optimize` | Tối ưu |
| `/simplify` | Giảm complexity |
| `@workspace` | Ground toàn project |
| `@terminal` | Context từ terminal |
| `@github` | PR, issues, code search |

## 💻 Thực chiến (45-60p)

### Bài 1 — Setup custom instructions (15p)

Tạo `.github/copilot-instructions.md`:

```markdown
# Copilot Instructions — Android Senior Project

## Stack
- Kotlin 2.1, Jetpack Compose, Material 3
- Hilt (DI), Retrofit + OkHttp, Room
- Coroutines + Flow. No RxJava, no LiveData for new code.
- Testing: JUnit4 + Turbine + MockK

## Conventions
- Prefer `StateFlow<UiState>` where UiState is sealed interface.
- Use Compose Compiler plugin (Kotlin 2.0.20+ strong-skipping).
- Modules: `:feature:*`, `:core:*`, `:data:*`.
- Error handling: expose `Result<T>` or sealed `Resource<T>`.

## Ignore
- Do not suggest XML Views for new UI.
- Do not use `GlobalScope.launch`.
- Do not use Mockito; project uses MockK.
```

### Bài 2 — Copilot Agent mode (20p)

Trong VS Code:
- `Cmd+Shift+I` → chọn **Agent** mode
- Gõ: *"Add a new screen for conversation search: filter conversations by participant name. Include ViewModel, Compose UI, and test. Follow project conventions."*
- Review plan → approve → verify từng edit

### Bài 3 — So sánh matrix (10p)

| Tiêu chí | Claude Code | Cursor | Copilot |
|----------|-------------|--------|---------|
| **Pricing (2026)** | $20/tháng | $20/tháng | $10/tháng + free tier |
| **Context window** | 200K+ | 200K | 128K (varies) |
| **Model** | Claude Opus/Sonnet | Multi (Claude/GPT/Gemini) | Multi (GPT/Claude/Gemini) |
| **Multi-file edit** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ (Agent mode) |
| **Terminal integration** | ⭐⭐⭐⭐⭐ (CLI native) | ⭐⭐⭐ | ⭐⭐⭐ |
| **IDE integration** | VS Code ext + Jetbrains | Standalone fork | VS Code + Jetbrains + Xcode |
| **Agent autonomy** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Cost control** | Rate limit theo plan | Rate limit | Limited free tier |
| **MCP support** | ⭐⭐⭐⭐⭐ native | ⭐⭐⭐ | ⭐⭐ |
| **Custom skills/commands** | ⭐⭐⭐⭐⭐ (skills primary) | ⭐⭐⭐⭐ (rules) | ⭐⭐⭐ (instructions) |
| **Hooks/automation** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐ |
| **Android Studio** | ✅ via ACP (Mar 2026+) | ✅ via ACP (Mar 2026+) | ✅ native (JetBrains plugin) |

> **⚠️ Fact-check 2026:** Cursor và Claude Code đều tích hợp Android Studio từ Mar 2026 qua **ACP (Agent Communication Protocol)**. Trước đó không có; giờ có rồi.

### Alternatives (biết để không mù mờ)

| Tool | Niche | Notes |
|------|-------|-------|
| **Windsurf** | Cascade agent, AI-first IDE | Fork VS Code, free tier generous |
| **Cline** | VS Code extension, open-source agent | BYO API key, no subscription |
| **Aider** | CLI, git-first | Rất nhanh cho refactor task nhỏ |
| **Continue.dev** | VS Code + Jetbrains, open-source | Self-host được, local LLM support (Ollama) |

### Enterprise concern cho VN cty (bank/fintech)

- **SOC 2 Type II compliance** — Copilot Enterprise có, Cursor có, Claude Code via Anthropic cloud có
- **Data residency** — code có bay qua US không? Cursor "Privacy Mode", Copilot Enterprise có option
- **Zero-retention** — Anthropic API default zero-retention với Enterprise; OpenAI cũng có
- **VN fintech typical requirement:** Zero retention + EU/SG data residency + auditable per-prompt log
- Rule: **không dùng free/personal plan cho enterprise code**; phải Enterprise/Business plan

### Stack khuyến nghị cho Android Senior

```
Primary: Claude Code (CLI + VS Code extension)
  → Complex refactor, multi-agent, custom skills, hooks
  
Secondary: Cursor (standalone IDE)
  → Multi-file composer, visual diff, agent mode for migrations
  
Tertiary: Copilot (Android Studio + VS Code)
  → Inline tab completion, quick /fix in flow
  → Only place Android Studio has strong AI
```

→ **3 tools cover khác nhau, không thay thế lẫn nhau**.

## 🧪 Bài tập đóng cửa (15-20p)

1. Copilot Agent vs Copilot Chat khác gì?
2. Khi nào ưu tiên Copilot hơn Claude Code? (hint: Android Studio)
3. `.github/copilot-instructions.md` khác `.cursor/rules/*.mdc` chỗ nào về format?
4. Copilot Extensions có use case gì cho Android dev?
5. Nếu budget chỉ $20/tháng, chọn tool nào?

## ✅ Checkpoint

- [ ] Có `.github/copilot-instructions.md` tối thiểu
- [ ] Dùng Copilot Agent mode sinh 1 feature
- [ ] So sánh output 3 tools cùng prompt — note khác biệt
- [ ] Quyết định stack 1-2-3 cho workflow của bạn

## 🔗 Resources

- [Copilot Cheat Sheet](https://docs.github.com/en/copilot/using-github-copilot/copilot-chat/github-copilot-chat-cheat-sheet)
- [Copilot in Android Studio (JetBrains plugin)](https://plugins.jetbrains.com/plugin/17718-github-copilot)
- [Comparison: Claude Code vs Cursor vs Copilot — Anthropic blog](https://www.anthropic.com/news)
- [State of AI Code Tools 2026](https://survey.stackoverflow.co/) — annual
