# Module 3 — Implement

> **Thời lượng:** 8-10h | **Mục tiêu:** Bạn rời Module này với 1 Skill chạy được, 1 MCP wired, 1 custom MCP server (adb/gradle/logcat), 1 hook config.

**Không skip bài tập Module này.** Đọc 0% đủ. Phải gõ phím.

---

## 3.1 — Write your first skill

### Anatomy SKILL.md

File path: `.claude/skills/<skill-name>/SKILL.md`

```markdown
---
name: hello-android
description: Print Android API level compatibility table (features added, deprecated, min target)
  when the user asks about a specific API level like "what's new in API 26" or invokes /hello-android.
allowed-tools:
  - Bash
---

# Hello Android

When invoked:

1. Parse the API level from user input or $ARGUMENTS (default: 26)
2. Output a markdown table showing:
   - Android version name (e.g., API 26 = Android 8.0 Oreo)
   - Key features added
   - Key deprecations
   - Min Play Store target (as of 2026)
3. Highlight any security-critical changes.

Format: markdown table, no fluff.
```

### Required frontmatter fields

| Field | Required? | Role |
|-------|-----------|------|
| `name` | ✅ | Kebab-case, unique per scope |
| `description` | ✅ | **CRITICAL** — Claude decides when to invoke based on this. Write it như là "elevator pitch" của skill. |
| `allowed-tools` | Optional | Restrict tool access cho safer skills |

### Description writing — the #1 thing matters

The description **determines invocation success**. Rules:

1. Start with imperative verb: "Review", "Ship", "Fix", "Generate"
2. Include trigger phrases Claude will match: *"when the user says X"*, *"for tasks like Y"*
3. Be specific about scope: *"Android Kotlin projects"*, not *"code"*

**BAD:**
```yaml
description: Helps with Jira tickets
```
**GOOD:**
```yaml
description: Fetch a Jira ticket by ID, analyze the codebase, create a branch, implement
  the change with tests, and open a PR. Use when the user says "do jira ticket X",
  "/jira-to-pr PROJ-123", "ship ticket PROJ-123", or similar.
```

### Args handling

Skill body có thể reference:
- `$ARGUMENTS` — toàn bộ args string
- `$1`, `$2`, ... — positional

Hoặc không dùng args và parse từ natural language user prompt.

### Invocation

User:
```
> /hello-android 26
```

Hoặc natural:
```
> what's new in API 26?
```

Claude Code matcher description → invoke skill → body prompt loaded vào context → Claude execute.

### Exercise 3.1 — Hands-on

1. Tạo folder: `mkdir -p .claude/skills/hello-android`
2. Viết `SKILL.md` theo mẫu trên
3. Mở Claude Code mới
4. Gõ: `/hello-android 26`
5. Verify output có table API 26 features
6. Thử natural: "what's new in API 33?"
7. Debug nếu không trigger — chỉnh description

**Pass criteria:** Skill trigger được từ cả `/command` và natural prompt. Output có markdown table hợp lệ.

> **Deeper authoring methodology:** For the canonical industry template, 7-step authoring process, 4 verify methods, and the senior/junior rubric — see [Module 9: Skill Authoring Craft](module-9-skill-authoring-craft.md). Module 3.1 covers the SKILL.md anatomy; Module 9 covers the discipline around authoring and verifying one end-to-end.

---

## 3.2 — Wire existing MCP servers

### Install via `claude mcp add`

CLI syntax (stdio server):
```bash
claude mcp add <name> [-e KEY=VALUE]... -- <cmd> [args...]
```

The `--` separates Claude Code flags from the MCP server command. `-e` sets env vars.

Other useful commands:
```bash
claude mcp list              # list configured servers
claude mcp remove <name>     # remove
claude mcp get <name>        # show config
```

### Must-have MCP cho Android senior

#### 1. Atlassian (Jira + Confluence)

```bash
# Remote Atlassian MCP (OAuth 2.0)
claude mcp add atlassian -- npx -y mcp-remote https://mcp.atlassian.com/v1/sse
```

Khi chạy lần đầu, browser mở OAuth flow → cho phép.

Test:
```
> List my open Jira tickets assigned to me
```

#### 2. GitHub (official)

Wired tự động nếu dùng `gh` CLI + Claude Code. Nếu cần explicit:

```bash
claude mcp add github -e GITHUB_TOKEN=$(gh auth token) -- npx -y @modelcontextprotocol/server-github
```

Test:
```
> List PRs waiting for my review
```

#### 3. Context7 (latest docs lookup)

Khi Compose, Kotlin, Hilt, Room ra version mới, training cutoff của Claude không có. Context7 fetch docs live.

```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp
```

Test:
```
> Use context7 to show the latest Jetpack Compose Navigation API
```

#### 4. filesystem (bundled, usually auto-registered)

Operations cross-directory. Default scoped to project root — safer.

### `.mcp.json` (project-level, team-shared)

Thay vì user-level config, project có file:

```json
// .mcp.json
{
  "mcpServers": {
    "atlassian": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/sse"]
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "android-dev": {
      "command": "node",
      "args": ["./tools/android-mcp/dist/index.js"]
    }
  }
}
```

Commit vào repo → team members share.

### Verify wiring

```bash
claude mcp list
```

Hoặc trong session: `/mcp` slash command.

### Exercise 3.2

1. Wire Atlassian MCP vào project (hoặc dùng Linear MCP nếu bạn dùng Linear)
2. Wire Context7
3. Tạo `.mcp.json` ở project root
4. Test 2 query:
   - "Find my Jira tickets in current sprint"
   - "Show me latest Compose BOM version via context7"

**Pass criteria:** Cả 2 trả về data đúng.

---

## 3.3 — Build custom MCP server (adb + gradle + logcat)

### Why custom MCP?

Bash chạy được `adb` + `./gradlew`, nhưng:
- Claude phải nhớ exact command syntax
- Khó compose (chain adb → gradle → logcat)
- Không có validation input

MCP tool có schema → Claude biết chính xác param → ít error.

### Scaffold

```bash
mkdir -p tools/android-mcp && cd tools/android-mcp
npm init -y
npm install @modelcontextprotocol/sdk zod
npm install -D typescript @types/node
npx tsc --init
```

Edit `package.json`:
```json
{
  "name": "android-mcp",
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  }
}
```

### Server code — `src/index.ts`

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { CallToolRequestSchema, ListToolsRequestSchema } from "@modelcontextprotocol/sdk/types.js";
import { execSync } from "node:child_process";
import { z } from "zod";

const ADB = process.env.ADB_PATH || "adb";
const GRADLE = process.env.GRADLE_WRAPPER || "./gradlew";

// --- Schemas ---
const AdbShellSchema = z.object({
  command: z.string().describe("Shell command, e.g. 'pm list packages | grep grab'"),
  device_serial: z.string().optional().describe("Device serial (adb devices)")
});

const GradleTaskSchema = z.object({
  task: z.string().describe("Gradle task, e.g. 'assembleDebug' or ':app:testDebugUnitTest'"),
  module: z.string().optional().describe("Module name, defaults to :app")
});

const ReadLogcatSchema = z.object({
  filter: z.string().optional().describe("logcat filter expression, e.g. 'MyTag:V *:S'"),
  lines: z.number().int().min(1).max(5000).default(100)
});

// --- Server setup ---
const server = new Server({ name: "android-mcp", version: "0.1.0" }, { capabilities: { tools: {} } });

server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "adb_shell",
      description: "Execute a shell command on a connected Android device via adb.",
      inputSchema: AdbShellSchema
    },
    {
      name: "gradle_task",
      description: "Run a Gradle task in the current Android project.",
      inputSchema: GradleTaskSchema
    },
    {
      name: "read_logcat",
      description: "Tail last N lines of logcat with optional filter.",
      inputSchema: ReadLogcatSchema
    }
  ]
}));

server.setRequestHandler(CallToolRequestSchema, async (req) => {
  const name = req.params.name;
  const args = req.params.arguments || {};

  if (name === "adb_shell") {
    const { command, device_serial } = AdbShellSchema.parse(args);
    const cmd = device_serial
      ? `${ADB} -s ${device_serial} shell ${command}`
      : `${ADB} shell ${command}`;
    const out = execSync(cmd, { encoding: "utf-8", timeout: 30_000 });
    return { content: [{ type: "text", text: out }] };
  }

  if (name === "gradle_task") {
    const { task, module } = GradleTaskSchema.parse(args);
    const t = module ? `:${module}:${task}` : task;
    const out = execSync(`${GRADLE} ${t} --console=plain`, { encoding: "utf-8", timeout: 600_000 });
    return { content: [{ type: "text", text: out }] };
  }

  if (name === "read_logcat") {
    const { filter, lines } = ReadLogcatSchema.parse(args);
    const cmd = filter
      ? `${ADB} logcat -d ${filter} | tail -${lines}`
      : `${ADB} logcat -d | tail -${lines}`;
    const out = execSync(cmd, { encoding: "utf-8", shell: "/bin/bash", timeout: 15_000 });
    return { content: [{ type: "text", text: out }] };
  }

  throw new Error(`Unknown tool: ${name}`);
});

await server.connect(new StdioServerTransport());
```

> **Security note:** `execSync` với user input là shell injection risk. Production version nên dùng `spawn()` với argv array, hoặc escape qua `shell-quote`. Demo này đơn giản hóa.

### Build + register

```bash
npm run build
# Dist file sẽ ở tools/android-mcp/dist/index.js
```

Trong `.mcp.json`:
```json
{
  "mcpServers": {
    "android-dev": {
      "command": "node",
      "args": ["./tools/android-mcp/dist/index.js"]
    }
  }
}
```

### Test

```
> Use android-dev to run `./gradlew assembleDebug`
> Use android-dev to show last 50 logcat lines filtered by "Firebase"
> Use android-dev to run "pm list packages" on device
```

### Portfolio opportunity 💎

- Publish `tools/android-mcp/` as standalone open-source repo (`github.com/<you>/android-mcp`)
- Mention in LinkedIn: *"I built an MCP server for Android dev workflow — adb, gradle, logcat as MCP tools"*
- Add README with install instructions
- → **Senior pv signal:** "I don't just use MCP, I build them"

### Exercise 3.3

Build server above, publish to GitHub, use in 1 real Android project session.

---

## 3.4 — Write hooks

### What
Hooks = event-driven commands run deterministically khi event happens. Khác với Skill (Claude decide).

### Hook events

| Event | Trigger | Common use |
|-------|---------|------------|
| **PreToolUse** | Before Claude invokes tool X | Block risky commands |
| **PostToolUse** | After tool X returns | Auto-lint, logging |
| **Stop** | Session end | Final log, notification |
| **UserPromptSubmit** | User submits prompt | Inject context, log |
| **Notification** | Claude displays notification | Forward to Slack |

### Hook input/output protocol — **JSON on stdin, JSON on stdout**

> ⚠️ **Common mistake:** Many examples online show `$CLAUDE_TOOL_INPUT` env vars. Claude Code hooks actually **receive a JSON payload on stdin** and optionally write a JSON response on stdout. An env-var hook silently does nothing — looks fine, blocks nothing.

**Input (stdin) — PreToolUse example:**
```json
{
  "session_id": "...",
  "tool_name": "Bash",
  "tool_input": { "command": "git push --force", "description": "..." },
  "cwd": "/path/to/project"
}
```

**Output options:**
- Exit 0 with no stdout → allow
- Exit 0 with `{"continue": false, "stopReason": "..."}` on stdout → block + explain
- Exit 0 with `{"decision": "approve"|"block", "reason": "..."}` → explicit decision (ask-level)
- Exit non-zero → warn; the tool call still proceeds unless `continue:false` returned

### Config — `.claude/settings.json`

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{
          "type": "command",
          "command": ".claude/hooks/block-risky.sh"
        }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": ".claude/hooks/ktlint-on-kotlin.sh"
        }]
      },
      {
        "matcher": ".*",
        "hooks": [{
          "type": "command",
          "command": ".claude/hooks/log-tool-call.sh"
        }]
      }
    ],
    "Stop": [
      {
        "hooks": [{
          "type": "command",
          "command": ".claude/hooks/log-session-end.sh"
        }]
      }
    ]
  }
}
```

### Pattern: blocklist of patterns (correct stdin-JSON version)

```bash
#!/bin/bash
# .claude/hooks/block-risky.sh
# Read hook payload from stdin
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name // empty')
command=$(echo "$input" | jq -r '.tool_input.command // empty')

[[ "$tool_name" != "Bash" ]] && exit 0

PATTERNS=(
  "git push.*--force"
  "git push.*-f[^a-z]"
  "rm -rf /"
  "rm -rf ~/"
  "rm -rf \\.env"
  "rm -rf secrets"
  "rm -rf \\.ssh"
  "> /etc/"
  "chmod 777"
  "curl.*\\| *sh"
  "wget.*\\| *sh"
)
for p in "${PATTERNS[@]}"; do
  if echo "$command" | grep -qE "$p"; then
    # Emit block response on stdout
    jq -n --arg reason "BLOCKED by hook: pattern '$p'" \
      '{continue: false, stopReason: $reason}'
    exit 0
  fi
done
exit 0
```

### Pattern: post-edit lint (stdin-JSON)

```bash
#!/bin/bash
# .claude/hooks/ktlint-on-kotlin.sh
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // empty')
case "$file_path" in
  *.kt|*.kts)
    ./gradlew ktlintCheck --daemon -PktlintCheckOnly="$file_path" 2>/dev/null | tail -20
    ;;
esac
exit 0
```

### Pattern: structured tool-call log

```bash
#!/bin/bash
# .claude/hooks/log-tool-call.sh
input=$(cat)
mkdir -p .claude/log
# Pass through the full payload plus a timestamp
echo "$input" | jq -c --arg ts "$(date -u +%FT%TZ)" '. + {ts: $ts}' \
  >> .claude/log/tool-calls.jsonl
exit 0
```

### Common mistakes
- ❌ Hook command slow (> 1s) → every tool call feels laggy
- ❌ Hook ghi vào file chung không mutex → race condition
- ❌ Dùng hook để guide AI behavior → nên dùng SKILL/guard-rail; hook là safety net cuối

### Exercise 3.4

Tạo `.claude/settings.json` với:
1. PreToolUse block `git push --force` + delete `.env`
2. PostToolUse auto-run ktlintCheck trên `*.kt` edit
3. PostToolUse log tool call vào `.claude/log/tool-calls.jsonl`
4. Stop log session end

Chạy test session, verify log file có entry.

---

## 3.5 — Orchestration patterns

### Fork vs Fresh — the decision

| Dimension | Fork | Fresh |
|-----------|------|-------|
| Context inherited | ✅ Full parent | ❌ Zero |
| Cache sharing | ✅ Shares parent cache (cheap) | ❌ Separate cache |
| Context independence | ❌ Can bias | ✅ True independent perspective |
| Use for | Generation, heavy writing | Research, verification, review |

### Decision table

| Scenario | Primitive | Why |
|----------|-----------|-----|
| 1 task, context fits | No subagent (direct) | Overhead not worth |
| Task + context I'll need again | **Fork** (background) | Shares cache, doesn't bloat parent |
| Independent research | **Fresh** | No context leak, true outside view |
| 3 parallel reviews (same code) | **3 Fresh** agents in parallel | Independent perspectives |
| Research → Generate → Verify | 3 **Fresh** sequential | Each needs clean lens |
| Build 20 files với inherited context | **Fork background** | Context reused, offloaded |
| User answers mid-task | Not subagent — pause + `AskUserQuestion` | Interactive |

### Parallel vs Sequential

```
Parallel (same message, multiple Agent calls):
  ├── Research A ─┐
  ├── Research B ─┼─► Join → Continue
  └── Research C ─┘

Sequential (one after another):
  Research → wait → Generate → wait → Verify
```

Rule: parallel khi **independent**. Nếu B cần output của A → sequential.

### Background vs Foreground

- **Background:** agent chạy async, parent có thể làm việc khác, notification khi xong
- **Foreground:** parent block cho đến khi xong (hiếm khi muốn, trừ synchronous dependency)

Prefer **background** cho task > 30s để không block UI.

### Git worktrees for parallel agents (critical for multi-candidate patterns)

Khi N agents viết code song song, nếu cùng working tree → `git status` conflict, agents overwrite nhau. Giải pháp: **mỗi agent 1 worktree**.

```bash
# Setup: create isolated trees from main
git worktree add ../candidate-1 main
git worktree add ../candidate-2 main
git worktree add ../candidate-3 main

# Each agent gets --cwd pointing to its own tree
claude -p "fix the bug in UserRepository.kt" --cwd ../candidate-1 &
claude -p "fix the bug in UserRepository.kt" --cwd ../candidate-2 &
claude -p "fix the bug in UserRepository.kt" --cwd ../candidate-3 &
wait

# After selecting best candidate, merge back
cd ../candidate-2 && git diff main > ../patch.diff
cd ../main && git apply ../patch.diff

# Cleanup
git worktree remove ../candidate-1
git worktree remove ../candidate-3
```

Essential cho **Case E — Agentless 5-candidate pattern**: without worktrees, 5 parallel agents stomp on each other's edits. See [case-e-agentless-fix.md](../case-studies/case-e-agentless-fix.md).

### Testing skills before shipping

- `claude plugin eval <skill-name>` — if available, runs skill against a test-case directory and reports pass/fail. Check `claude plugin --help` for current syntax (API evolving).
- Alternative: write a shell wrapper that invokes `claude -p "/<skill> <args>"` on 10-20 input fixtures, diff output against expected. See Module 4.5.

### Pseudo-code

```python
# Parallel + background (ideal for research + generate split)
research_fork = spawn(Agent, subagent_type="fresh", prompt="Research X", background=True)
generate_fork = spawn(Agent, subagent_type="fork", prompt="Generate Y", background=True)
# parent does other prep (git init, etc.)
await_notification(research_fork)
await_notification(generate_fork)
# Then sequential verify
verify = spawn(Agent, subagent_type="fresh", prompt="Review as adversarial senior", background=False)
```

### Pattern: Research → Generate → Verify (the pattern used to build THIS repo)

```
Phase 1: Research fork (fresh) — gather current info → notes file
Phase 2: Generate fork (fork, shares context) — write code based on notes
Phase 3: Verify fork (fresh) — adversarial review, output report
Phase 4: V2 fix fork (fork) — apply report findings
```

Audit trail: [docs/references/verify-report-v1.md](../../references/verify-report-v1.md) + ai-verify-report-v1.md.

### Common mistakes
- ❌ Dùng fork cho verify → verify bị bias context parent → missed issues
- ❌ Dùng fresh cho generation task → re-brief khổng lồ, waste tokens
- ❌ Parallel khi có dependency → kết quả sai hoặc race
- ❌ Foreground long task → user staring at terminal 10 phút

### Exercise 3.5

Design orchestration cho workflow "weekly code health report":
- Phase 1: gather metrics (tool: run `./gradlew`, parse)
- Phase 2: analyze trends (vs last week)
- Phase 3: generate report markdown
- Phase 4: post to Slack

Chọn: direct / fork / fresh cho mỗi phase. Justify trong 1 câu.

---

## ✅ Checkpoint — Module 3

**Hands-on criteria (không chỉ hỏi-đáp, phải DO):**

- [ ] `.claude/skills/hello-android/SKILL.md` chạy được (3.1)
- [ ] `.mcp.json` có ≥ 2 server wired (3.2)
- [ ] `tools/android-mcp/` build + run (3.3) — bonus: pushed lên GitHub
- [ ] `.claude/settings.json` có ≥ 3 hook (3.4)
- [ ] 1 workflow design có explicit orchestration plan (3.5)

**Pass:** 4/5 checkbox tick → đi Module 4.

---

## 🔗 Resources

- Claude Code Skills reference: https://docs.claude.com/en/docs/claude-code/skills
- Claude Code Hooks reference: https://docs.claude.com/en/docs/claude-code/hooks
- MCP SDK TypeScript: https://github.com/modelcontextprotocol/typescript-sdk
- MCP server examples: https://github.com/modelcontextprotocol/servers
- Context7: https://context7.com/
- Atlassian Remote MCP: https://community.atlassian.com/t5/Atlassian-Platform/Remote-Atlassian-MCP-Server/ba-p/2924223

→ Next: [Module 4 — Verify + Iterate](module-4-verify.md)
