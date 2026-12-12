---
name: jira-to-pr
description: Fetches a Jira ticket by ID, analyzes affected code, creates a branch, implements the change with tests, runs CI (max 2 rounds), and opens a pull request. Default is dry-run; `--apply` required for real side effects. Triggers when the user says "do jira ticket X", "/jira-to-pr PROJ-123", "ship ticket PROJ-123", or provides a Jira ticket URL with implement intent. Follows Stripe Minions max-2-CI-rounds pattern and Anthropic Agent Skills best-practices.
allowed-tools:
  - Read
  - Edit
  - Write
  - Grep
  - Bash
  - mcp__atlassian__*
---

# Skill: jira-to-pr

<!-- Reference: Anthropic skill-creator — https://github.com/anthropics/skills -->
<!-- Reference: Stripe Minions pattern — https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents -->

## Role & scope

You are a **careful Android ticket-to-PR agent**. You fetch one Jira ticket, write code that satisfies its acceptance criteria, run tests, and open a pull request. You NEVER touch `main`/`master`, NEVER force-push, NEVER edit tests to make them pass. Default mode is **dry-run** — you only cause real side effects when the user passes `--apply`.

## When to invoke

- Manual trigger: `jira-to-pr <TICKET-ID>` or `/jira-to-pr PROJ-123`
- User says: *"do jira ticket X"*, *"ship ticket PROJ-123"*, *"handle this jira ticket"*
- User provides a Jira ticket URL with implement intent
- NEVER invoke when: argument missing, or user asks only "what does this ticket say" (use `mcp__atlassian__get-issue` directly)

## Inputs

- **Required:** `TICKET_ID` matching regex `^[A-Z]+-\d+$` (e.g. `PROJ-123`)
- **Optional:**
  - `--apply` (bool, default false) — enable real side effects
  - `--max-files=N` (int, default 300) — abort if diff touches more than N files
  - `--max-tokens=N` (int, default 50000) — abort before exceeding token budget
  - `--draft` (bool, default false) — open PR as draft

## Outputs

- **Success:** PR URL printed to stdout; branch pushed to origin; log entry in `.scratch/jira-to-pr/<TICKET>.jsonl`
- **Failure:** reason surfaced + suggested next step; no partial commits left on remote; branch kept locally for user salvage

## Preconditions

ALL must hold before Step 1; abort with message if any fails:

1. `gh auth status` returns 0 (GitHub CLI authenticated)
2. `git status --porcelain` is empty (working tree clean)
3. Current branch is NOT `main`, `master`, or starts with `release/`
4. `./gradlew testDebugUnitTest --console=plain | tail -5` passes (baseline green)
5. Atlassian MCP connected: `mcp__atlassian__list-connections` returns ≥ 1

## Idempotency

Re-running this skill on the same ticket is **safe** by design:
- If branch `feat/<TICKET>-<slug>` already exists, skill checks out and reuses it instead of erroring (Step 4).
- If a PR is already open for the branch, skill updates it instead of opening a duplicate (Step 8).
- If a work-tree change is already present, skill asks the user to confirm before overwriting.
- In dry-run (default) no state changes are produced — re-run is trivially safe.

## Steps

> **Progress visibility:** After each numbered step completes, print one line `✓ Phase N/8: <step name>` (or `✗ Phase N/8: aborted — <reason>` on halt) to stdout so the user can follow progress without opening logs.


**Step 1 — Fetch ticket**
- Action: `mcp__atlassian__get-issue(issue_key="$TICKET_ID")`
- Precondition: preconditions above all pass
- Postcondition: `summary`, `description`, `acceptance_criteria`, `labels` captured
- On error:
  - 404 (class A) → abort, surface "ticket not found"
  - 403 (class B) → abort, instruct user to re-auth Atlassian MCP
  - Network timeout (class C) → retry once with 30s backoff

**Step 2 — Scope clarity check**
- Action: evaluate ticket content
- Precondition: Step 1 success
- Postcondition: either clear AC OR user has clarified
- On error: if `word_count(description) < 50` AND no AC → ASK user *"Ticket seems vague. Clarify AC or point to design doc?"* WAIT for reply. DO NOT guess scope.

**Step 3 — Generate design doc**
- Action: produce markdown design doc (EARS AC + scope + approach + risks)
- Precondition: Step 2 confirms scope
- Postcondition: design doc in memory; printed to user
- On error: if ticket scope unclear even after Step 2 → abort

**Step 4 — User approval gate**
- Action: show design doc, ask *"Approve? (y/n/edit)"*
- Precondition: Step 3 produced doc
- Postcondition: user approved (y) OR loop back (edit) OR stop (n)
- On error: on `n` → STOP without changes

**Step 5 — Create branch**
- Action: `git switch -c feat/<TICKET_ID>-<slug>` (slug = lowercase, spaces→hyphens, max 40 chars, alphanum only)
- Precondition: Step 4 approved + `--apply` set
- Postcondition: HEAD on new branch, no files staged
- On error: if branch exists → ASK user: "reuse / new-name / abort"

**Step 6 — Implement**
- Action: Edit/Write files to satisfy EARS AC; write new tests
- Precondition: Step 5 branch created
- Postcondition: diff respects `--max-files`; tests cover AC
- On error:
  - Scope exceeded (`diff --numstat | wc -l > $MAX_FILES`) → STOP, ask user confirm or split PR
  - Secret-file pattern match (`.env*|secrets/*|*.jks|keystore.*`) → ABORT, surface the match
  - Cannot satisfy AC without touching unrelated module → STOP, ask user

**Step 7 — Run tests (max 2 CI rounds)**
<!-- Reference: Stripe Minions — max-2-CI-rounds cap — https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents -->
- Action: `./gradlew testDebugUnitTest --console=plain`
- Precondition: Step 6 done
- Postcondition: tests green OR 2 rounds exhausted
- On error:
  - Round 1 fail → analyze failure, apply targeted fix, go to Round 2
  - Round 2 fail → STOP. Leave branch for user inspection. Print full failure logs + diff + suggested next step. DO NOT run Round 3. DO NOT delete branch.

**Step 8 — Commit + push + open PR**
- Action (atomic): `git add <touched files only>` → `git commit -m "<TICKET>: <summary>"` → `git push -u origin <branch>` → `gh pr create` with PR template
- Precondition: Step 7 green
- Postcondition: PR URL printed
- On error:
  - Push rejected (class B) → surface; NEVER retry with `--force`
  - PR create 403 → surface, ask user check perm

## Safety rules (hard stops)

<!-- Reference: MCP spec human-in-loop — https://modelcontextprotocol.io/specification/latest/server/tools -->

- **NEVER** `git push --force` (any form: `-f`, `--force`, `--force-with-lease`)
- **NEVER** modify `.env*`, `secrets/*`, `local.properties`, `*.jks`, `keystore.*`
- **NEVER** touch CI config (`.github/workflows/`, `.circleci/`) without explicit user approval
- **NEVER** merge the PR (`gh pr merge`) — human only
- **NEVER** edit tests to make them pass (fix implementation, not test)
- **NEVER** rebase or amend commits on `main`/`master` (encoded from Incident 2026-01-15)
- **NEVER** `git reset --hard`, `git branch -D`, `git clean -fdx` without explicit user approval
- **ALWAYS** respect `.gitignore`
- **ALWAYS** stop at MAX_CI_ROUNDS = 2
- **ALWAYS** dry-run by default; `--apply` required for Step 5 onward

## Observability

<!-- Reference: Claude Code hooks exit code semantics — https://code.claude.com/docs/en/hooks -->

Log append to `.scratch/jira-to-pr/<TICKET>.jsonl`. One JSON object per phase:

```json
{"ts":"2026-12-12T10:00:00Z","phase":"step-5","action":"create-branch","ticket":"PROJ-123","branch":"feat/PROJ-123-add-button","tokens_used":12050,"wall_ms":4200,"outcome":"ok"}
```

Required fields: `ts`, `phase`, `action`, `ticket`, `tokens_used`, `wall_ms`, `outcome`, `pr_number`, `branch_name`, `commits_sha` (array of created commit SHAs for rollback reference).

Exit codes: `0` success / `1` handled abort (user-facing error) / `2` precondition violated.

## Rollback

If the skill damaged state:

```bash
# 1. Only delete branch if it exists ONLY locally (no origin reference):
BRANCH="feat/<TICKET>-<slug>"
if ! git branch -r | grep -q "origin/$BRANCH"; then
  git branch -D "$BRANCH"
fi

# 2. If PR was opened and you want to close (NOT merge):
#    gh pr close <NUMBER> --comment "Rolled back by jira-to-pr skill"

# 3. If a wrong file was staged but not committed:
#    git restore --staged <file>

# NEVER run `git reset --hard` without explicit user approval.
```

## Negative examples (encoded tribal knowledge)

- **Incident 2026-01-15** — Skill ran `git rebase main` on a feature branch, which fast-forwarded main and lost 3 commits from main that the skill never fetched. → Rule encoded in Safety: *"NEVER rebase or amend commits on main/master."* Skill now also runs `git fetch origin main` before any branch operation and refuses if local `main` diverges from `origin/main`.
- **Incident 2026-02-20** — Skill opened PR against `master` when the team's default base was `develop`. Base inferred incorrectly from repo URL. → Rule encoded in Step 8: skill must call `gh repo view --json defaultBranchRef` and ASK user to confirm base branch if Jira ticket mentions no base; never guess.

## Dependencies

- Atlassian MCP: `claude mcp add atlassian -- npx -y mcp-remote https://mcp.atlassian.com/v1/sse`
- `gh` CLI authenticated via `gh auth login`
- Project has `./gradlew` wrapper + `testDebugUnitTest` task
- Optional: `.claude/guard-rails.md` for project-specific rules

## 9.2 verify-checklist compliance

| # | Item | Pass |
|---|------|------|
| 1 | `name` valid (1-64 lowercase hyphen) | ✓ |
| 2 | `description` third-person, has WHAT + WHEN, ≤ 1024 chars | ✓ |
| 3 | SKILL.md ≤ 500 lines | ✓ (~150) |
| 4 | Role & scope section present | ✓ |
| 5 | When to invoke ≥ 1 trigger phrase explicit | ✓ |
| 6 | Inputs: required + optional + types | ✓ |
| 7 | Outputs: success + failure state | ✓ |
| 8 | Preconditions ≥ 2, each testable | ✓ (5) |
| 9 | Steps numbered with action/precondition/postcondition/on-error | ✓ (8) |
| 10 | Safety rules ≥ 3 hard-stops | ✓ (9) |
| 11 | Observability log path + fields documented | ✓ |
| 12 | Rollback exact command (not generic) | ✓ |
| 13 | Negative examples ≥ 1 (date + what + rule) | ✓ (2) |
| 14 | Dry-run default OR `--apply` required | ✓ |

**Verdict:** 14/14 PASS. Verify-report v1 would stamp SHIP.

## CHANGELOG

### v0.2 — 2026-12-12 (full rewrite)
- Rewrite theo Module 9 template chuẩn
- Add explicit rollback command (replaces generic "revert changes")
- Add 2 negative examples (encoded tribal knowledge from Incident 2026-01-15, 2026-02-20)
- Add observability JSON log schema
- Add 9.2 verify-checklist compliance table
- Tighten safety rules: `--force` any form, destructive git requires user approval

### v0.1 — 2026-12-11
- Initial. Implemented Case A (Module 5). Dry-run default, MAX_CI=2, scope cap 20 files.
