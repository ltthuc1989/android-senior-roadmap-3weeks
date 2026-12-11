# Day A10 — AI Code Review Workflow

> **Thời lượng:** 1.5h | **Mục tiêu:** Dùng AI làm reviewer trước khi mở PR, bắt bug sớm | **Link ngày:** Day 5 Session 2

## 🎯 Mục tiêu học được

- 4 dimension review (correctness, security, performance, Compose stability)
- Self-review workflow với Claude Code `/review`
- AI làm adversarial reviewer (cố tình tìm sai)
- Structured review prompts, không "looks good to me"
- Phân biệt AI review vs human review

## 🆕 What's new 2026

- **Claude Code `/code-review`** built-in slash command (nhiều level: low/medium/high/xhigh/max/ultra)
- **CodeRabbit, Greptile** — PR bot tự review mỗi PR open
- **GitHub Copilot `/review`** experimental
- **Cursor Bugbot** inline suggestions trên PR
- Review tools chấm severity (BLOCKER/HIGH/MEDIUM/LOW) chuẩn

## 📚 Lý thuyết (30-45p)

### 4 dimension chính

#### 1. Correctness
- Logic bug (off-by-one, null, race condition)
- Edge case (empty list, max int, concurrent modification)
- Error handling (silent catch, wrong exception)

#### 2. Security
- Input validation missing
- SQL injection (Room `@RawQuery` + string concat)
- Hardcoded secret
- `SharedPreferences` for sensitive data (phải EncryptedSharedPreferences)
- WebView JavaScript bridge exposure
- Deep link attack (verify URI host)

#### 3. Performance
- N+1 query (Room nested suspend trong loop)
- UI thread block (file IO không `.flowOn(Dispatchers.IO)`)
- Memory leak (Context giữ in object sống lâu)
- Recomposition hot path (unstable param, missing `remember`)

#### 4. Compose stability
- Strong-skipping compatibility (unstable types)
- Side effect ngoài `LaunchedEffect`
- Modifier chain order sai
- `@Composable` nested quá sâu (perf)

### Phân biệt AI vs human review

| | AI review | Human review |
|-|-----------|--------------|
| Correctness bug | ⭐⭐⭐⭐ (nhanh, mass) | ⭐⭐⭐ (tired, miss) |
| Business logic | ⭐⭐ (không hiểu context) | ⭐⭐⭐⭐⭐ |
| Code style convention | ⭐⭐⭐⭐⭐ (consistent) | ⭐⭐⭐ (subjective) |
| Architecture choice | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Security advanced | ⭐⭐⭐ | ⭐⭐⭐⭐ (specialist) |
| Speed | 30s - 2 phút | 15-60 phút |

→ **AI pre-review bắt 60-70% issues → PR cleaner → human review focus business**.

## 💻 Thực chiến (45-60p)

### Bài 1 — Claude Code `/code-review` (15p)

```bash
cd ~/AndroidProjects/your-feature-branch
git diff main | head -200
claude /code-review medium
```

Output format:
```
## Findings

### CORRECTNESS
- [HIGH] file.kt:42 — missing null check for result.data
  Failure: crash when API returns 204 No Content
  Fix: result.data ?: return

### PERFORMANCE
- [MEDIUM] Repository.kt:88 — n+1 suspend call in map { }
  Failure: 100 items = 100 roundtrips
  Fix: use getAllByIds(List<String>)
```

### Bài 2 — Custom review skill cho Compose (20p)

Tạo `.claude/skills/compose-review.md`:

```markdown
---
name: compose-review
description: Review Compose UI code for recomposition, strong-skipping, Material 3, accessibility
---

When invoked, review all changed Composable files for:

## Recomposition
- Unstable parameters (List not Immutable, lambdas not remembered)
- Missing `remember` for expensive derivations
- `derivedStateOf` opportunity when input is state
- Reads of `State` outside Composable scope

## Strong-skipping (Kotlin 2.0.20+)
- Reflex-annotating `@Immutable` / `@Stable` when compiler handles it
- `kotlinx.collections.immutable.ImmutableList` when PersistentList needed

## Side effects
- `LaunchedEffect` with key `Unit` when key should be state
- Missing `DisposableEffect` for lifecycle-bound resources
- `remember { ... }` with side effect instead of `SideEffect { }`

## Material 3
- Imports from `androidx.compose.material` (M2) instead of `.material3`
- Hardcoded colors instead of `MaterialTheme.colorScheme`
- Hardcoded typography instead of `MaterialTheme.typography`

## Accessibility
- Clickable without `Modifier.semantics { contentDescription = ... }`
- Touch target < 48dp
- `IconButton` without accessible name

Output: markdown bullets, severity (BLOCKER/HIGH/MEDIUM), with file:line + fix.
```

Use: `claude /compose-review` on changed branch.

### Bài 3 — Adversarial reviewer (15p)

```
Prompt Claude as adversarial reviewer:

"You are a strict senior reviewer at Grab. Your job is to find reasons 
to REJECT this PR. Be thorough, be cynical. Focus on:
- What could break in production at 100M MAU scale?
- What edge cases are missed?
- What security issues?
- Is there a simpler solution the author missed?

Review this diff:
<paste diff>

Output: 10 concrete concerns, ranked by severity. Do not say 'looks good'."
```

→ Dùng trước mọi PR quan trọng.

### Bài 4 — Integrate với PR flow (10p)

GitHub Action `.github/workflows/ai-review.yml`:

```yaml
name: AI Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: Claude review
        run: |
          # Install claude CLI or use Anthropic API
          # Post review as PR comment
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

Hoặc dùng CodeRabbit / Greptile managed.

## 🧪 Bài tập đóng cửa (15-20p)

1. AI review "lo lắng quá" (false positive) — cách calibrate?
2. Khi nào AI review KHÔNG nên block merge?
3. Review prompt cho "payment flow security" cần những dimension nào?
4. Recomposition finding: hard to verify — AI có đo được không? Tool nào đo thật?
5. Review pattern cho Kotlin Multiplatform shared code — khác Android thuần không?

## ✅ Checkpoint

- [ ] Chạy `/code-review` ≥ 3 branches, hiểu output severity
- [ ] 1 custom skill cho Compose review hoạt động
- [ ] Adversarial reviewer prompt sẵn dùng trước mọi PR
- [ ] Integrate AI review ở CI (optional advanced)

## 🔗 Resources

- [Claude Code `/code-review` docs](https://docs.claude.com/en/docs/claude-code/slash-commands)
- [CodeRabbit](https://coderabbit.ai/)
- [Greptile](https://www.greptile.com/)
- [PR Review patterns — Google](https://google.github.io/eng-practices/review/)
