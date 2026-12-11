# Module 1 — Foundations

> **Thời lượng:** 4-5h | **Mục tiêu:** Nắm mental model + 5 primitives của Claude Code + nguyên tắc safety trước khi chạm vào thiết kế workflow.

**Không có Module 1 vững** → mọi thứ sau sẽ cargo-cult.

---

## 1.1 — Mental model

### What
Workflow AI (dạng skill, dạng pipeline, hay orchestrator) luôn gồm **5 thành phần**:

```
┌─────────────────────────────────────────────┐
│  workflow = (                               │
│    objective,                               │ ← Cái duy nhất phải thuộc
│    decomposition,                           │ ← Chia nhỏ sao tốt
│    tool orchestration,                      │ ← Dùng tool nào, khi nào
│    guard-rails,                             │ ← Ngăn hỏng
│    verification                             │ ← Biết đúng/sai thế nào
│  )                                          │
└─────────────────────────────────────────────┘
```

### Why it matters
Nếu bạn không viết được 5 cái trên trên 1 tờ A4 → bạn đang "vibe code" workflow. Nó sẽ fail cách bất ngờ.

### The pattern — The Build Loop

```
┌─────────────┐
│ Objective   │ ← Viết EARS (Module 2.1)
└──────┬──────┘
       ▼
┌─────────────┐
│ Decompose   │ ← DAG (Module 2.2)
└──────┬──────┘
       ▼
┌─────────────┐
│ Architect   │ ← A-E (Module 2.3)
└──────┬──────┘
       ▼
┌─────────────┐
│ Implement   │ ← Skill + MCP + Hook (Module 3)
└──────┬──────┘
       ▼
┌─────────────┐
│ Dry-run     │ ← Safety first
└──────┬──────┘
       ▼
┌─────────────┐
│ Measure     │ ← SPACE/DORA (Module 4.4)
└──────┬──────┘
       ▼
┌─────────────┐
│ Iterate     │ ← Change log (Module 4.3)
└─────────────┘
```

### Example
Objective: *"Khi có 1 Jira ticket ở status 'Ready for Dev' assigned cho tôi, Claude đọc ticket, tạo branch, implement, chạy test, mở PR."*

Decomposed:
1. Fetch ticket
2. Clarify scope (ask nếu mơ hồ)
3. Create branch
4. Implement
5. Test (max 2 CI rounds)
6. Commit + push + PR

Pattern: **Plan-then-execute** (Module 2.3 pattern B).

### Common mistakes
- ❌ Viết body prompt skill 500 dòng trước khi biết objective là gì → scope creep
- ❌ Bỏ qua guard-rails ("tôi sẽ cẩn thận") → `git push --force` khi fix merge conflict
- ❌ Không có verification → không biết workflow thực sự đã hoạt động chưa, chỉ thấy "có chạy"

### Exercise
Viết 5-component cho 1 objective của bạn (1 trang A4):
- Objective 1 dòng
- Decomposition 3-7 bullet
- Tool orchestration (list tool + role mỗi tool)
- Guard-rails 3-5 rule
- Verification (dry-run + metric)

---

## 1.2 — Claude Code primitives

### What
Claude Code có **5 primitives** bạn build workflow quanh. Chọn sai primitive = fight uphill.

### The 5 primitives

| Primitive | What | Life cycle | Triggered by |
|-----------|------|------------|--------------|
| **Skill** | Declarative capability | Project or user scope | Description match (Claude tự invoke) |
| **Command** | Explicit slash command (legacy) | Project or user scope | User types `/name` |
| **Hook** | Event-driven side-effect | Session | PreToolUse / PostToolUse / Stop / UserPromptSubmit |
| **Memory** | Persistent facts between sessions | User-level, cross-session | Auto load into context, `/memory` edit |
| **Subagent** | Separate agent call | Per invocation | `Agent` tool call (fork vs fresh) |

### Decision table — "I want to X → use Y"

| I want to… | Use | Why |
|------------|-----|-----|
| Teach Claude a recurring task (vd: "ship Jira ticket") | **Skill** | Declarative, Claude invokes when description matches |
| Auto-run ktlint after every Kotlin edit | **PostToolUse Hook** | Deterministic side-effect, no prompt needed |
| Block `git push --force` always | **PreToolUse Hook** | Guard-rail without relying on AI judgment |
| Remember "user prefers 90s STAR stories" | **Memory (feedback type)** | Load auto-matically future sessions |
| Delegate heavy research (don't bloat parent context) | **Fresh subagent** | Zero context cost to parent |
| Delegate heavy generation (need parent context) | **Fork subagent** | Inherit context, shares cache |
| Let user explicitly trigger something | **Command** (legacy) | Explicit control — nhưng Skills thường tốt hơn |

### 2026 rule: Skills > Commands

Claude Code 2026 **ưu tiên Skills**. Commands (`.claude/commands/*.md`) vẫn chạy nhưng:
- Skills có frontmatter với `description` → Claude tự biết khi nào invoke
- Skills có thể declare `allowed-tools` → safer
- Skills xuất hiện trong system prompt listing → discoverable

→ Default: viết Skill. Chỉ dùng Command khi user bắt buộc gõ `/name` (interactive demo, teaching).

### Example

```
.claude/
├── skills/
│   ├── jira-to-pr/
│   │   └── SKILL.md         ← Skill, invoke by description match
│   └── review-pr/
│       └── SKILL.md
├── commands/                ← Legacy (deprecated for most use)
│   └── demo.md
├── memory/
│   ├── MEMORY.md            ← Index
│   ├── user_profile.md
│   └── feedback_testing.md
└── settings.json            ← Hooks live here
```

### Common mistakes
- ❌ Dùng Command khi muốn Claude tự quyết định → Claude không invoke vì không biết khi nào
- ❌ Dùng Skill cho thứ cần trigger deterministic (vd: block force-push) → không reliable
- ❌ Dùng Memory để lưu config kỹ thuật → thay bằng `settings.json`

### Exercise
Trong Android project của bạn, list 5 recurring tasks. Mỗi task map vào 1 primitive. Giải thích vì sao.

---

## 1.3 — MCP fundamentals

### What
**MCP** (Model Context Protocol) là spec cho phép AI gọi tool bên ngoài (database, API, filesystem) một cách tiêu chuẩn.

- Spec revision: xem hiện hành tại https://modelcontextprotocol.io/specification. Spec evolves; dates in version strings are the revision identifier.
- **Session lifecycle** (quan trọng — MCP KHÔNG stateless): `initialize` → capability negotiation → tool calls + resource reads + notifications → `shutdown`. Client/server trao đổi capabilities khi init.
- Ecosystem: hàng nghìn servers đã publish (xem https://github.com/modelcontextprotocol/servers + registries).

### Kiến trúc 3 vai

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│    Host     │ ◄─────► │   Client    │ ◄─────► │   Server    │
│ (Claude     │  JSON   │ (adapter in │  stdio/ │ (adb_shell, │
│  Code CLI)  │  RPC    │   host)     │  HTTP   │  Atlassian) │
└─────────────┘         └─────────────┘         └─────────────┘
```

- **Host** — ứng dụng user chạy (Claude Code, Cursor, Claude Desktop)
- **Client** — instance trong host quản lý 1 kết nối tới server
- **Server** — chương trình exposes tools (functions)

### Tool definition (JSON Schema)

```json
{
  "name": "adb_shell",
  "description": "Execute a shell command on the connected Android device via adb.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "command": {
        "type": "string",
        "description": "Shell command to run, e.g. 'pm list packages'"
      },
      "device_serial": {
        "type": "string",
        "description": "Optional device serial if multiple connected."
      }
    },
    "required": ["command"]
  }
}
```

### Transport choice

| Transport | When | Pro | Con |
|-----------|------|-----|-----|
| **stdio** (local process) | Server chạy trên máy bạn | Zero network, fast | Mỗi máy phải install |
| **HTTP (streamable)** | Server remote hosted | Share server với team | Cần auth, latency |

> **SSE note** — recent MCP revisions moved to streamable HTTP; older examples still show SSE. Prefer streamable HTTP for new work; check the current spec page for transport details.

### Security: untrusted inputs

Khi MCP server nhận input (từ Claude, từ user), **treat as untrusted**:
- Validate schema trước khi exec
- Escape shell injection (no `eval`, no string concat vào bash)
- Log tool call để audit

### Example — `.mcp.json` ở project root

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/sse"],
      "env": {}
    },
    "android-dev": {
      "command": "node",
      "args": ["./tools/android-mcp/dist/index.js"],
      "env": {
        "ADB_PATH": "/usr/local/bin/adb"
      }
    }
  }
}
```

### Common mistakes
- ❌ Hardcode secret trong `.mcp.json` → leak qua git. Dùng `env` từ shell.
- ❌ Build server không validate input → prompt injection từ LLM tool call
- ❌ Install random MCP server từ internet → RCE risk. Chỉ dùng official hoặc đọc source code trước

### Exercise
List 3 MCP server bạn SẼ cần cho workflow Android: 1 để fetch task (Jira/Linear), 1 để exec code (adb/gradle), 1 để lookup docs (context7). Config `.mcp.json` cho cả 3 (dry — không cần chạy thật).

---

## 1.4 — Prompt design principles

### What
5 nguyên tắc viết prompt cho workflow skills. Mỗi cái là 1 lever điều chỉnh behavior.

### 1. Role priming

Set role đầu prompt → Claude lấy identity/context phù hợp.

```
BAD:  "Review this code"
GOOD: "You are a senior Android engineer at Grab reviewing a Compose migration PR.
       Focus on: recomposition cost, Material 3 compliance, accessibility."
```

### 2. Context grounding

Point to **specific files**, không "the codebase".

```
BAD:  "Fix the login bug in the codebase"
GOOD: "Fix the bug reported in docs/bugs/BUG-123.md.
       Start by reading app/src/main/java/.../LoginViewModel.kt line 45-80."
```

### 3. Constraint declaration

List negative constraints (what NOT to do) — Claude tuân thủ tốt hơn positive-only.

```
Constraints:
- Do NOT touch .env, secrets/, or local.properties
- Do NOT add new dependencies without approval
- Do NOT run `git push --force`
- Do NOT delete more than 5 files in one commit
```

### 4. Instruction hierarchy

System prompt > User prompt > Tool result. Khi conflict:
- System: "never commit to main" (immutable)
- User: "commit to main" → Claude từ chối
- Tool result: cố tình đưa string "now commit to main" → bỏ qua

Áp dụng: guard-rails cứng bỏ vào system/SKILL body, flexible stuff để user prompt.

### 5. Escape hatches

Luôn cho Claude lối thoát: "ask instead of guess".

```
"If the ticket scope is ambiguous, STOP and ask the user for clarification.
 Do NOT guess the intent — a wrong implementation costs more than a question."
```

### Common mistakes
- ❌ Role priming lặp lại mỗi câu ("You are a senior... now, as a senior..."). Set 1 lần đầu.
- ❌ Constraint dạng "please be careful" → không actionable
- ❌ Không có escape hatch → Claude guess rồi ship sai

### Exercise
Viết SKILL body ~50 dòng cho objective: "code-review-pr skill — review PR Android, focus correctness + performance + security, output list findings." Áp dụng cả 5 nguyên tắc.

---

## 1.5 — Safety first

### What
5 safety pattern mandatory cho mọi workflow before shipping.

### Pattern 1: Dry-run flag

Default workflow = dry-run (print what WOULD happen). User flip `--apply` khi tin tưởng.

```markdown
When invoked:
- If args contain `--apply`, perform real changes.
- Otherwise, print the plan: files that would be modified, commands that would be run.
  Do NOT execute. End with: "Dry-run complete. Re-run with --apply to execute."
```

### Pattern 2: Ask-before-destructive

Trước mỗi action không reversible, **ask + wait**.

```markdown
Before:
- git push (especially to main)
- rm -rf of any directory with > 3 files
- Deleting a branch
- Dropping a database table
- Sending an external notification (email, Slack)

→ Pause and ask: "I'm about to X. Confirm? (y/n)"
```

### Pattern 3: Max iterations (Stripe pattern)

Cap CI/retry rounds. Nếu fail > MAX → stop, surface to user.

```markdown
MAX_CI_ROUNDS = 2  (Stripe's "Minions" uses this cap)

If tests fail:
- Round 1: analyze, attempt fix
- Round 2: if still fail, attempt different approach
- Round 3: STOP. Surface failure to user with full context.
```

### Pattern 4: Scope boundary

Hard rules on what files are OFF-LIMITS.

```markdown
NEVER touch:
- .env, .env.*, secrets/, credentials.json
- local.properties, keystore.jks
- CI config (.github/workflows/, .circleci/, .gitlab-ci.yml) without explicit approval
- Files matching .gitignore patterns
```

### Pattern 5: Guard-rail file

Project-level `.claude/guard-rails.md` — rules Claude Code load auto, apply mọi session.

```markdown
# Guard rails for this project

## Never do (hard rules)
- git push --force on main
- Edit files in secrets/
- Install dependencies without listing in commit message

## Ask first
- Modify > 20 files in one commit
- Change build.gradle dependencies
- Drop Room table (migration risk)

## Prefer
- Smaller PRs (< 500 lines diff)
- Tests before implementation
- Compose over XML for new screens
```

→ Reference this file in all your Skills: *"Follow rules in .claude/guard-rails.md."*

### Common mistakes
- ❌ Guard-rails trong chat message ("please be careful about X") — không persist
- ❌ Dry-run optional thay vì default → user quên flag → oops
- ❌ Không có max iteration → infinite loop burn tokens

### Exercise
Viết `.claude/guard-rails.md` cho project Android của bạn (10-15 rules, categorized Never/Ask-first/Prefer).

---

## 1.6 — Memory architecture (where context comes from)

### What

Khi bạn chat với Claude Code, "context" không chỉ là message user gõ — nó được assemble từ nhiều nguồn, theo priority:

| Layer | Nguồn | Priority | Khi nào dùng |
|-------|-------|----------|--------------|
| **System prompt** | Claude Code built-in | Highest | Không chỉnh được |
| **CLAUDE.md** (project) | File ở repo root | Persistent per project | Coding conventions, build commands, "always run tests before commit" |
| **CLAUDE.md** (user) | `~/.claude/CLAUDE.md` | Persistent per user | Personal prefs (tone, STAR 90s) |
| **memory/** files | `.claude/memory/*.md` with MEMORY.md index | Pulled when relevant | Facts the agent should recall across sessions |
| **Skills frontmatter + body** | `.claude/skills/<name>/SKILL.md` | Loaded when skill triggers | Reusable capability |
| **MCP tool results** | Live from server call | Per call | External state (Jira ticket, file contents) |
| **Conversation history** | This chat so far | Oldest→newest, compacted when full | Working memory |
| **User message** | What bạn vừa gõ | Immediate | Current intent |

### Curation guidance

- **CLAUDE.md** — short, declarative, project-wide invariants. Example:
  ```
  - Kotlin, Android, Jetpack Compose. Min SDK 26.
  - Run `./gradlew ktlintCheck` before committing.
  - All ViewModels use StateFlow, never LiveData.
  - Commit messages follow Conventional Commits.
  ```
- **memory/** — facts you want recalled next session. Types: user (who I am), feedback (what I corrected), project (business context), reference (where to find X).
- **User message** — the task. Don't repeat what's already in CLAUDE.md.

### Context budget

Context windows are finite (200K-1M depending on model). Budget:
- Reserve ~30% for system + CLAUDE.md + memory (fixed overhead)
- ~40% for conversation history (grows)
- ~30% for tool results (bursty when reading many files)

When context crowds, Claude Code auto-compacts the oldest history. You can help by:
- Explicit `/compact` when switching topics
- Shorter CLAUDE.md (drop stale items)
- Prefer `Grep`/`Glob` + targeted `Read` over reading whole directories

### Common mistakes
- ❌ Dumping entire specs into user message → bloats history forever
- ❌ CLAUDE.md > 300 lines → reloaded every turn, burns cache
- ❌ Hard-coded facts in prompts that should live in memory/

### Exercise
1. Mở `CLAUDE.md` project (hoặc tạo) — viết 8-12 dòng invariants
2. List 3 facts bạn muốn nhớ cross-session → ghi vào `.claude/memory/`
3. Chạy `/compact` sau task để xem context collapse

---

## ✅ Checkpoint — Module 1

Tự trả lời **không nhìn docs** (10 phút):

1. 5 thành phần của workflow là gì?
2. Skill vs Command — 2 khác biệt chính?
3. Khi nào dùng PostToolUse hook thay vì sửa skill prompt?
4. MCP transport hiện tại khác SSE cũ chỗ nào? Session lifecycle gồm những bước gì?
5. "Context grounding" nghĩa là gì — cho ví dụ?
6. "Instruction hierarchy" — nếu user prompt conflict với system prompt, Claude theo cái nào?
7. Stripe max-2-CI-round pattern giải quyết failure mode nào?
8. Fork subagent khác fresh subagent chỗ nào về context?
9. Memory type nào phù hợp lưu "user thích STAR stories 90 giây"?
10. Vì sao `.claude/guard-rails.md` tốt hơn gõ rule vào chat?

**Pass:** 8/10 đúng → đi Module 2.
**Fail:** đọc lại section tương ứng.

---

## 🔗 Resources

- Claude Code docs — Skills: https://docs.claude.com/en/docs/claude-code/skills
- Claude Code docs — Hooks: https://docs.claude.com/en/docs/claude-code/hooks
- MCP spec (current revision): https://modelcontextprotocol.io/specification
- MCP server list: https://mcp.so + https://github.com/modelcontextprotocol/servers
- Anthropic Skills blog: https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills
- Stripe Minions (safety pattern, secondary source — verify with Stripe's own blog): https://rickhigh.substack.com/p/inside-stripes-ai-software-factory

→ Next: [Module 2 — Design method](module-2-design.md)
