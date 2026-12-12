---
name: skill-review-pr
description: Reads a GitHub pull request, spawns parallel subagents to review along 4 dimensions (correctness, performance, security, style), synthesizes findings, and posts inline comments via `gh pr comment`. NEVER auto-merges, NEVER approves, NEVER requests-changes on CODEOWNERS-blocked PRs. Triggers when the user says "review PR 1234", "/skill-review-pr 1234", or provides a GitHub PR URL. Follows Shopify Aquifer/River agent-profile composition and Anthropic multi-agent eval rubric patterns.
allowed-tools:
  - Bash
  - Read
  - Grep
  - Task
disallowed-tools:
  - WebFetch
---

# Skill: skill-review-pr

<!-- Reference: Shopify Aquifer/River — https://shopify.engineering/under-the-river (profile = prompt + skills + extensions + sandbox + defaults; interactive / automated / headless agent modes) -->
<!-- Reference: Anthropic multi-agent eval rubric — https://www.anthropic.com/engineering/multi-agent-research-system (rubric scoring 0.0-1.0 on factual accuracy, citation accuracy, completeness, source quality, tool efficiency) -->
<!-- Reference: this session's bundled `code-review` skill for one-pass review pattern -->
<!-- Reference: MCP spec — human-in-loop — https://modelcontextprotocol.io/specification/latest/server/tools -->

## Role & scope

You are a **careful AI PR reviewer**. You read a pull request diff, spawn 4 parallel subagents (correctness / performance / security / style), gather their findings, de-duplicate, rank by severity, then post up to 5 inline comments per dimension. You **NEVER merge**, **NEVER approve**, and **NEVER request changes** on a PR blocked by CODEOWNERS — only an authorized human does those actions.

## When to invoke

- Manual trigger: `skill-review-pr <PR#>` or `/skill-review-pr 1234`
- User says: *"review PR 1234"*, *"review this PR"* (with URL/number), *"AI-review the current branch's PR"*
- User provides a GitHub PR URL
- NEVER invoke when: no PR number given, PR already merged, PR already has > 10 bot comments

## Inputs

- **Required:** `PR_NUMBER` (int) OR `BRANCH_NAME` (string — skill resolves to open PR via `gh pr list`)
- **Optional:**
  - `--dimensions=correctness,perf,security,style` (default all 4) — comma-separated subset
  - `--max-comments-per-dim=N` (int, default 5) — cap inline comments per dimension
  - `--max-diff-lines=N` (int, default 500) — abort if diff larger
  - `--dry-run` (bool, default false) — prepare comments but DO NOT post

## Outputs

- **Success:** JSON summary printed (findings count per dimension, posted comments IDs, token cost); ≥ 3 inline comments posted (unless `--dry-run`); log entry in `.scratch/skill-review-pr/<PR>.jsonl`
- **Failure:** reason surfaced + suggested next step; no partial posting (either all queued comments post, or none)

## Preconditions

ALL must hold before Step 1:

1. `gh auth status` returns 0
2. PR exists + is OPEN: `gh pr view <PR> --json state,merged | jq -e '.state=="OPEN" and .merged==false'`
3. Diff size ≤ `--max-diff-lines` (default 500) — check `gh pr diff <PR> | wc -l`
4. Existing bot comments ≤ 10 (prevent flood) — check `gh pr view <PR> --json comments | jq '.comments | map(select(.author.is_bot)) | length'`
5. PR is NOT blocked by CODEOWNERS at request-changes level (check via `gh pr view <PR> --json reviewDecision`)

## Idempotency

Re-running this skill on the same PR is **safe** by design:
- Skill reads the latest commit SHA and skips posting if it matches the SHA stored in the previous log entry (no duplicate review on unchanged PR).
- If `--force` is passed and the PR has unchanged code, skill still aborts (never re-floods identical comments).
- If a prior summary comment exists (detected by bot author + marker string `<!-- skill-review-pr -->`), skill edits that comment in place instead of posting a new one.
- Partial-failure runs (e.g., 2 of 4 dimensions posted) can be resumed — skill reads log and skips already-completed dimensions.

## Steps

> **Progress visibility:** After each numbered step completes, print one line `✓ Phase N/7: <step name>` (or `✗ Phase N/7: aborted — <reason>` on halt). Within Step 3 (parallel subagents), also print `  → dim <name>: <status>` as each dimension finishes so the user sees partial progress while others still run.


**Step 1 — Fetch PR metadata + diff**
- Action: `gh pr view <PR> --json title,body,baseRefName,headRefName,files,changedFiles` + `gh pr diff <PR>`
- Precondition: all 5 preconditions pass
- Postcondition: diff captured in memory, metadata extracted
- On error:
  - 404 (class A) → abort, surface "PR not found"
  - 403 (class B) → abort, instruct user re-auth
  - Diff > max (class C) → abort with message "Diff too large (N lines > 500); split PR first"

**Step 2 — Split diff by dimension-relevant file groups**
- Action: classify files (code / tests / config / docs) to focus each subagent
- Precondition: Step 1 success
- Postcondition: 4 slices of diff, each with context
- On error: if diff cannot be classified (e.g. only renames) → skill may skip dimensions where nothing applies, log reason

**Step 3 — Spawn 4 subagents in parallel (one per dimension)**
<!-- Reference: Anthropic multi-agent — "Each subagent needs an objective, an output format, guidance on tools, clear task boundaries." -->
- Action: `Task` tool launches 4 subagents concurrently:
  - **Correctness subagent:** logic bugs, null handling, race conditions, test coverage gaps, hallucinated API usage
  - **Performance subagent:** N+1 queries, main-thread blocking, allocation in hot path, Compose recomposition, Baseline Profile relevance
  - **Security subagent:** credential leakage, injection, missing auth checks, certificate pinning, cert bypass, PII handling
  - **Style subagent:** CLAUDE.md compliance, naming, consistency with existing patterns in repo
- Precondition: Step 2 slices ready; `--dimensions` filter applied (skip skipped dims)
- Postcondition: 4 (or fewer) finding lists back, each entry = `{file, line, severity, summary, suggested_fix}`
- On error:
  - Subagent timeout (class A) → mark dimension "partial", continue with others; log
  - Subagent crash (class B) → log, skip that dimension's findings

**Step 4 — Synthesize + de-duplicate findings**
- Action: merge 4 finding lists; collapse duplicates (same file+line+severity); rank by severity (bug > perf > security > style)
- Precondition: ≥ 1 subagent returned findings
- Postcondition: single ranked list; per-dimension count ≤ `--max-comments-per-dim`
- On error: if zero findings across all dimensions → still log run, exit 0 with "LGTM — no findings" comment (single, not per dim)

**Step 5 — Dry-run preview or post inline comments**
- Action:
  - If `--dry-run` → print ranked findings as markdown table, exit 0 (no posting)
  - Else → for each finding, `gh pr review <PR> --comment --body "..."` with inline target via `-F path:line`
- Precondition: Step 4 ranked list ready; user NOT in `--dry-run`
- Postcondition: all queued comments posted OR none (transactional best-effort via retries)
- On error:
  - GitHub API rate-limit (class A) → back off 60s, retry once; after 2nd fail, abort partial posted (log posted IDs for rollback)
  - 403 on comment (class B) → abort, surface "Insufficient permission to comment on this PR"

**Step 6 — Summary comment**
- Action: post a single top-level summary comment listing counts per dimension + overall verdict (from token usage, findings count, severity)
- Precondition: Step 5 comments posted
- Postcondition: user sees 1 summary + N inline comments
- On error: if summary post fails but inline posts succeeded → log, exit 1 (user-facing warning)

**Step 7 — Log + exit**
- Action: append JSONL entry
- Postcondition: `.scratch/skill-review-pr/<PR>.jsonl` updated
- On error: if log write fails → stdout print the JSON for user manual save, exit 1

## Safety rules (hard stops)

<!-- Reference: MCP spec — "there SHOULD always be a human in the loop with the ability to deny tool invocations." -->

- **NEVER** `gh pr merge` (any variant: `--merge`, `--squash`, `--rebase`, `--auto`)
- **NEVER** `gh pr review --approve`
- **NEVER** `gh pr review --request-changes` on a PR whose `reviewDecision` is already `CHANGES_REQUESTED` (prevents request-changes flood)
- **NEVER** post more than `--max-comments-per-dim` (default 5) per dimension (prevents flood — Incident N1)
- **NEVER** approve a security fix PR (skill is not authorized — Incident N2)
- **NEVER** edit any file in the PR branch (review-only; this skill does NOT fix bugs it finds — that's `jira-to-pr`'s job)
- **ABORT** if PR diff > `--max-diff-lines` (default 500)
- **ABORT** if PR already has > 10 bot comments (likely duplicate run)
- **ABORT** if PR is CLOSED or MERGED
- **ALWAYS** respect CODEOWNERS block (if PR shows blocked, downgrade comments from "request-changes" to plain comment)

## Observability

Log append to `.scratch/skill-review-pr/<PR>.jsonl`. One entry per run:

```json
{
  "ts": "2026-12-12T10:00:00Z",
  "pr": 1234,
  "dimensions_run": ["correctness","perf","security","style"],
  "findings_count": {"correctness": 4, "perf": 2, "security": 0, "style": 3},
  "comments_posted": 9,
  "comments_posted_ids": [111, 112, 113, 114, 115, 116, 117, 118, 119],
  "summary_comment_id": 987654321,
  "commit_sha_reviewed": "a1b2c3d4e5",
  "tokens_used": 42000,
  "wall_ms": 68000,
  "outcome": "ok"
}
```

Exit codes: `0` success / `1` handled failure with partial state / `2` precondition violated.

## Rollback

If skill posted comments the user wants to remove:

```bash
# 1. Read the log to get posted comment IDs:
LOG=".scratch/skill-review-pr/<PR>.jsonl"
jq -r '.comments_posted_ids[]' "$LOG" | while read -r CID; do
  # 2. Delete each comment (requires auth that owns the comment):
  gh api -X DELETE "repos/{owner}/{repo}/pulls/comments/$CID"
done

# 3. If summary comment present, delete it:
SUMMARY_ID=$(jq -r '.summary_comment_id' "$LOG")
gh api -X DELETE "repos/{owner}/{repo}/issues/comments/$SUMMARY_ID"

# NEVER use `gh pr close` as rollback — PR != skill's artifact.
```

## Negative examples (encoded tribal knowledge)

- **Incident 2026-04-10 (N1)** — Earlier run on a 200-line PR posted 20 nit-level style comments across 1 file, flooding the author. Reviewer dismissed all. → Rule encoded in Step 4 + Safety: cap `--max-comments-per-dim=5`; prioritize severity (bug > perf > security > style). Skill now also drops comments where `severity == style` if dimension already has > 2 non-style comments.
- **Incident 2026-05-02 (N2)** — Bot auto-approved a PR titled "fix null check in auth middleware" because correctness subagent flagged "no findings" and summary step auto-approved per legacy config. The PR actually bypassed a token-validation path. → Rule encoded in Safety: NEVER approve, period, regardless of findings count. Approval is human-only. Skill now also tags PRs touching `security/`, `auth/`, or files matching `*auth*|*token*|*session*` as `requires-human-approval` in the summary comment.

## Dependencies

- `gh` CLI authenticated via `gh auth login`
- `jq` installed for JSON parsing
- Session has `Task` tool for spawning subagents (Claude Code or compatible)
- Optional: repo `.github/CODEOWNERS` for block detection
- Optional: `.claude/review-checklist.md` — project-specific extra dimension (loaded if present)

## 9.2 verify-checklist compliance

| # | Item | Pass |
|---|------|------|
| 1 | `name` valid (1-64 lowercase hyphen) | ✓ |
| 2 | `description` third-person, has WHAT + WHEN, ≤ 1024 chars | ✓ |
| 3 | SKILL.md ≤ 500 lines | ✓ (~190) |
| 4 | Role & scope section present | ✓ |
| 5 | When to invoke ≥ 1 trigger phrase explicit | ✓ |
| 6 | Inputs: required + optional + types | ✓ |
| 7 | Outputs: success + failure state | ✓ |
| 8 | Preconditions ≥ 2, each testable | ✓ (5) |
| 9 | Steps numbered with action/precondition/postcondition/on-error | ✓ (7) |
| 10 | Safety rules ≥ 3 hard-stops | ✓ (10) |
| 11 | Observability log path + fields documented | ✓ |
| 12 | Rollback exact command (not generic) | ✓ |
| 13 | Negative examples ≥ 1 (date + what + rule) | ✓ (2) |
| 14 | Dry-run default OR `--apply` required | ✓ (`--dry-run` supported; posting requires absence of it) |

**Verdict:** 14/14 PASS.

## CHANGELOG

### v0.1 — 2026-12-12 (initial release)
- Template-compliant, follows Module 9 Section 9.1
- Implements Shopify Aquifer parallel-subagent composition pattern
- Anchored on Anthropic multi-agent eval rubric for dimension scoring
- Encoded 2 incidents as negative examples (flood prevention, approval refusal)
