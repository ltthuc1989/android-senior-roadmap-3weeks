# Module 7 — Advanced

> **Thời lượng:** 4-6h | **Prerequisite:** Đã làm ≥ 2 case studies. Advanced đọc sau khi đã có pain thực tế.

---

## 7.1 — Context engineering

### Context as budget

Claude Opus 4.7 context window ~200K tokens. Trong 1 workflow phức tạp:
- System prompt + guard-rails: ~5K
- Memory + skills loaded: ~10K
- Code files read: 50-150K (lớn nhất)
- Tool results accumulated: ~30-60K
- Reasoning + output: ~10-30K

→ Easy to hit 180K → quality degrades, cost spikes.

### 4 compaction strategies

| Strategy | When | How |
|----------|------|-----|
| **Summarize old turns** | > 50% context used | `/compact` in Claude Code |
| **Drop irrelevant tool results** | Many search results, kept all | Manually select which to re-reference |
| **Checkpoint commit + fresh session** | Long migration | Commit progress, open new session reading commit |
| **Offload to subagent** | Heavy exploration | Fork subagent, parent keeps summary |

### Long-horizon tasks (10h+ runs)

Big tasks (Case F factory, Case B 50-screen migration) can't live in 1 session. Pattern:

```
Session 1: Plan + Phase 1 (5 screens) → commit → log progress JSON
Session 2: Read log, Phase 2 (5 screens) → commit
...
Session 10: Final verification
```

**Progress log schema:**
```jsonl
{"session":1,"ts":"2026-12-11T09:00:00Z","phase":"start","completed":[],"remaining":["ScreenA","ScreenB",...]}
{"session":1,"ts":"2026-12-11T13:00:00Z","phase":"end","completed":["ScreenA","ScreenB"],"remaining":["ScreenC",...]}
{"session":2,"ts":"2026-12-12T09:00:00Z","phase":"start","completed":["ScreenA","ScreenB"],"remaining":["ScreenC",...]}
```

→ Any session can resume by reading last JSON entry.

### When to split sessions

- Context > 70% → compact
- Context > 85% → finish current step, commit, start fresh session
- Context > 95% → EMERGENCY: commit, stop, don't try to complete

### Common mistakes
- ❌ Never compact → quality cliffs mid-task
- ❌ Compact too early → lose important context
- ❌ Single session for 20-file migration → context overflow near end

### Exercise 7.1
Reproduce a context-overflow scenario: open large Android project, ask Claude to read 10 files, add 5 more, keep going. Note when quality degrades. Try compaction.

---

## 7.2 — Cost control

### Prompt caching (90% write discount)

Anthropic prompt caching: cached tokens cost 10% of normal input tokens. Critical for long workflows.

| Tier | Write cost | Read cost | TTL default | TTL extended |
|------|-----------|-----------|-------------|--------------|
| Cached | 1.25x normal | **0.1x normal** | 5 min | 1 hour |

### Placement rules

- Cache **prefix**, not suffix
- Cache **stable content** (system prompt, memory, code files that don't change)
- Variable content (user message, tool call results) goes AFTER cache point

Claude Code caches automatically — bạn không cần code gì. But you influence it by:

1. Putting stable `.claude/memory/` + `CLAUDE.md` at top
2. Using **fork** subagents (inherit parent cache)
3. Not editing cached files mid-workflow (invalidates cache)

### Batching

Multi-prompt task → batch API (Anthropic batch endpoint = 50% off).

- Not for interactive (24h processing time)
- Good for: bulk refactor 100 files, generate 500 test cases overnight

### Model routing

| Model | Cost tier | Best for |
|-------|-----------|----------|
| Claude Haiku 5.5 | $ | Classification, routing, cheap pass |
| Claude Sonnet 5.5 | $$ | General reasoning, tool use |
| Claude Opus 4.7/5.5 | $$$ | Hard reasoning, long-horizon, multi-file |
| Fable 5.2 | $$$ | (Specific use cases) |

Pattern: cheap model classifies / routes → expensive model does heavy lifting.

```markdown
# In skill body
Step 1 (use Haiku):
  Classify this Jira ticket into one of: [bug, feature, chore, refactor]

Step 2 (based on classification, dispatch):
  - bug → android-agentless-fix skill (uses Sonnet in pipeline)
  - feature → jira-to-pr skill (uses Opus for design, Sonnet for impl)
  - chore → direct action with Haiku
```

→ 70% requests classified cheap, only 30% hit expensive model.

### Token budget guard-rail in hook

```bash
# .claude/hooks/token-budget.sh
#!/bin/bash
LIMIT=500000  # tokens per session
USED=$(jq -s 'map(.tokens_in + .tokens_out) | add' .claude/log/tool-calls.jsonl 2>/dev/null || echo 0)
if (( USED > LIMIT )); then
  echo "Token budget exceeded ($USED > $LIMIT). Stop session." >&2
  exit 2
fi
```

Trigger via PreToolUse — block further tool calls if budget blown.

### Common mistakes
- ❌ Edit `CLAUDE.md` mid-workflow → kills cache
- ❌ Dùng Opus cho classify task → waste
- ❌ Không set budget cap → surprise bill

### Exercise 7.2
Enable prompt caching in your workflow (verify cache hit count trong metrics). Measure cost/run before vs after. Target: ≥ 50% reduction via cache hits.

---

## 7.3 — Permission-aware MCP (Shopify pattern)

### Problem

Default MCP server returns data based on **server's credentials** (service account). AI effectively has super-user access to anything the server can reach.

Risk: AI leak sensitive data → user viewing it didn't have permission to see.

### Shopify's answer

MCP tool checks **invoking user's permission** before serving data. Fail-closed. Audit log every call.

### Implementation sketch (TypeScript)

```typescript
import { Server, CallToolRequestSchema } from "@modelcontextprotocol/sdk/...";

interface UserContext {
  userId: string;
  token: string;
  permissions: string[];
}

async function withPermissionCheck<T>(
  user: UserContext,
  requiredPerm: string,
  action: () => Promise<T>
): Promise<T> {
  if (!user.permissions.includes(requiredPerm)) {
    await audit({ user: user.userId, denied: requiredPerm, ts: Date.now() });
    throw new Error("Permission denied");
  }
  const result = await action();
  await audit({ user: user.userId, allowed: requiredPerm, ts: Date.now() });
  return result;
}

server.setRequestHandler(CallToolRequestSchema, async (req, ctx) => {
  const user = await verifyUserToken(ctx.headers?.authorization);
  if (!user) throw new Error("Unauthenticated");

  if (req.params.name === "read_customer_pii") {
    return withPermissionCheck(user, "customer:read:pii", async () => {
      // Call downstream API with USER's token, not service account
      return await customerApi.get(req.params.arguments.id, { token: user.token });
    });
  }
  // ...
});
```

### Design principles

| Principle | Why |
|-----------|-----|
| **Fail-closed** | If permission check errors → deny, don't allow |
| **Use user credentials downstream** | Not service account (least privilege) |
| **Audit every call** | Compliance + debug |
| **Scope tokens tight** | Short TTL, minimum scopes |
| **Separate tool names by sensitivity** | `read_pii` vs `read_public` — reviewer can audit which tools skill invokes |

### When to adopt
- Multi-tenant SaaS
- Compliance regulated (GDPR, HIPAA, SOX)
- Internal tools where AI sees cross-team data

### Trade-offs
- ✅ Prevents data exfiltration via AI
- ❌ Latency (+50-200ms per permission check)
- ❌ Service account convenience lost

### Exercise 7.3
Design MCP server cho fictitious Grab scenario: `get_driver_location(driver_id)`. Permission-aware: operator can see any driver; driver can only see self; passenger none. Pseudo-code + audit log schema.

---

## 7.4 — Multi-tool stacks

### Why multi-tool?

Different AI tools have different sweet spots. Grab adoption data: Cursor 98% MAU, with Copilot + Claude Code also used. Stripe & Shopify similar.

### Tool comparison for Android senior

| Tool | Sweet spot | Weakness | Pricing (2026 est) |
|------|-----------|----------|---------------------|
| **Claude Code** (CLI + VS Code) | Terminal + multi-file + skills + MCP | Not full IDE | $20/mo Pro |
| **Cursor** (IDE fork) | Inline edit, @-mention, Composer | Context limit cao nhưng lock-in | $20/mo Pro |
| **GitHub Copilot** (VS Code / JB / AS) | Tab completion, widest IDE support | Shallow context | $10/mo |
| **Windsurf / Cline / Aider** | Alternatives, OSS lean | Smaller ecosystems | Various |

### When to use which (my personal stack recommendation)

```
┌──────────────────────────────────────────────────────┐
│ Primary: Claude Code (terminal + VS Code extension)  │ ← All agentic workflows
│                                                       │
│ Inline edit / composer: Cursor                        │ ← Fast local edits
│                                                       │
│ Tab completion: GitHub Copilot                        │ ← Low-stakes autocomplete
│                                                       │
│ Fallback / local: Ollama + Continue.dev               │ ← Offline, cheap experiments
└──────────────────────────────────────────────────────┘
```

Rule: **1 tool handles complex task end-to-end**. Don't mid-task switch.

### Shared context — stop re-briefing each tool

```
Project root/
├── CLAUDE.md                ← Claude Code memory (project level)
├── .cursor/rules/
│   └── project-conventions.md  ← Cursor rules
├── .github/
│   └── copilot-instructions.md ← Copilot custom instructions
└── .claude/
    ├── memory/
    └── skills/
```

**Trick:** write conventions ONCE in a shared markdown (e.g., `conventions.md`), symlink into each tool's config.

```bash
ln -s ../conventions.md CLAUDE.md
ln -s ../../conventions.md .cursor/rules/project.md
ln -s ../conventions.md .github/copilot-instructions.md
```

→ Update once, all tools see it.

### Handoff patterns

Khi pass work giữa tools:

**Claude Code → Cursor:**
- Claude commits changes with PR summary
- Developer opens Cursor on branch, continues with inline edits
- Cursor sees CLAUDE.md / conventions

**Cursor → Claude Code:**
- Cursor finishes inline edits
- Developer runs `claude` in terminal, Claude reads file state via Git diff
- Continue with multi-file / tool-heavy work

### Common mistakes
- ❌ Different conventions per tool → inconsistent output
- ❌ Running 2 agents simultaneously on same files → merge conflict chaos
- ❌ Lock into 1 tool when another fits better

### Exercise 7.4
Set up shared conventions file with symlinks across Claude Code + Cursor + Copilot (hoặc 2 trong 3). Verify mỗi tool load được rules. Document stack in your workflow README.

---

## ✅ Checkpoint — Module 7

- [ ] Có kế hoạch session-split cho 1 long-horizon task
- [ ] Prompt caching verified bằng cache hit metrics
- [ ] Model routing (Haiku classify → Opus impl) design cho 1 skill
- [ ] Permission-aware MCP pseudo-code (Exercise 7.3)
- [ ] Multi-tool stack set up: ≥ 2 tools, shared conventions

---

## 🔗 Resources

- Anthropic prompt caching: https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching
- Anthropic batch API: https://docs.anthropic.com/en/docs/build-with-claude/batch-processing
- Shopify Aquifer: https://shopify.engineering/under-the-river
- Grab fixed-effects Cursor: https://engineering.grab.com (search "Cursor")
- MCP permission patterns: https://modelcontextprotocol.io/docs/concepts/architecture

→ Next: [Module 8 — Capstone](module-8-capstone.md)
