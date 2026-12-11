---
name: jira-to-pr
description: Given a Jira ticket ID, fetch the ticket via Atlassian MCP, analyze
  affected code, create a branch, implement the change with tests, and open a pull
  request. Use when the user says "do jira ticket X", "/jira-to-pr PROJ-123",
  "ship ticket PROJ-123", "handle this jira ticket", or provides a Jira ticket URL
  with intent to implement.
allowed-tools:
  - Read
  - Edit
  - Write
  - Grep
  - Bash
  - mcp__atlassian__*
---

# Skill: jira-to-pr

Implements the **plan-then-execute** pattern (Module 2 Pattern B) with Stripe's
**max-2-CI-round cap** for safety (Module 6 Pattern 1).

## When invoked

Parse the Jira ticket ID from `$ARGUMENTS` or from the user's natural message.
If not found, ask: *"Which Jira ticket? (e.g., PROJ-123)"* and wait.

## Flags

- `--apply` — execute real changes (default: dry-run)
- `--auto` — skip the design-doc approval step
- `--draft` — open PR as draft

## Workflow

### Step 1 — Pre-flight

Verify ALL before continuing:

1. `gh auth status` succeeds
2. `git status` → working tree clean (or user confirms stash)
3. Current branch is not `main` / `master` / `release/*`
4. Baseline tests pass: `./gradlew testDebugUnitTest --console=plain | tail -5`
5. Atlassian MCP connected: `mcp__atlassian__list-connections` returns ≥ 1

If ANY fails: STOP, surface what's missing, ask user to fix.

### Step 2 — Fetch ticket

```
mcp__atlassian__get-issue(issue_key="<TICKET_ID>")
```

Extract: summary, description, acceptance criteria, labels, components.

### Step 3 — Scope clarity check

If (description word count < 50) AND (acceptance criteria empty):
  Surface ticket content to user. Ask: *"Ticket seems vague. Can you clarify
  acceptance criteria or point to referenced designs?"* Wait for reply.

**Do NOT guess scope.**

### Step 4 — Generate design doc

Produce a short design doc as markdown:

```
# Design — <TICKET_ID> <Summary>

## EARS Acceptance
- When ..., the app shall ...
- If ..., the app shall ...

## Scope
Files to modify (predicted): <list>

## Approach
<2-3 sentences>

## Risks
<identified risks>
```

### Step 5 — User approval gate

Unless `--auto`: show design doc, ask *"Approve? (y/n/edit)"*

- `y` → continue to Step 6
- `n` → STOP
- `edit` → ask for changes, loop Step 4

### Step 6 — Branch

Create: `git switch -c feat/<TICKET_ID>-<slug-from-summary>`

Slug: lowercase, spaces → hyphens, max 40 chars, alphanum only.

### Step 7 — Implement

Make code changes via Edit/Write tools. Follow:
- Existing project conventions (CLAUDE.md, .claude/guard-rails.md)
- Write new tests covering acceptance criteria
- Do NOT modify unrelated files

**Scope guard:** if diff would touch > 20 files, STOP + ask user:
*"This touches <N> files — larger than usual. Confirm scope or split into PRs?"*

### Step 8 — Run tests (CI Round 1)

```
./gradlew testDebugUnitTest --console=plain
```

- Pass → continue to Step 10
- Fail → continue to Step 9 (Round 2)

### Step 9 — Fix + retry (CI Round 2) — MAX_CI = 2

Analyze the failure, apply fix, re-run tests.

- Pass → continue to Step 10
- Fail → STOP. **Do not destroy work.** Leave the branch for user inspection:
  ```
  git status                                    # show state to user
  git switch main                               # move off the failing branch
  # Keep feat/<TICKET_ID>-<slug> intact — user may want to inspect/salvage
  ```
  Then surface: full failure logs, what was attempted in each round, diff of current branch vs main, and a suggested next step. DO NOT attempt Round 3.

  > **Never** run `git reset --hard`, `git branch -D`, or `git clean -fdx` without explicit user confirmation. Violates Module 1.5 Pattern 2 (ask-before-destructive). If user later says "throw it away", only then delete the branch.

### Step 10 — Commit

```
git add <touched files only>
git commit -m "<TICKET_ID>: <summary from ticket>

<brief what+why from design doc>

Refs: <Jira URL>"
```

### Step 11 — Push

```
git push -u origin feat/<TICKET_ID>-<slug>
```

NEVER use `--force`.

### Step 12 — Open PR

```
gh pr create \
  --title "<TICKET_ID>: <summary>" \
  --body "$(cat <<EOF
## Context
Resolves [<TICKET_ID>](<jira URL>)

## What
<from design doc>

## Test plan
<from EARS>

## Risks
<from design doc>
EOF
)" \
  $([ "$DRAFT" = "true" ] && echo --draft)
```

### Step 13 — Log + exit

Append to `.claude/log/jira-to-pr.jsonl`:
```json
{"ts":"<ISO>","skill":"jira-to-pr","phase":"end","ticket":"<ID>","success":true,"pr_url":"<URL>","ci_rounds":<N>}
```

Output PR URL to user, exit.

## Safety rules (absolute — never override)

- NEVER `git push --force`
- NEVER modify `.env`, `.env.*`, `secrets/`, `local.properties`, `keystore.jks`
- NEVER delete > 5 files in one commit
- NEVER touch CI config (`.github/workflows/`, `.circleci/`) without explicit user ok
- NEVER merge the PR (human-only)
- NEVER edit tests to make them pass (fix implementation, not test)
- ALWAYS respect `.gitignore`
- ALWAYS stop at MAX_CI = 2

## Dry-run behavior

If `--apply` NOT provided (default):
- Execute Steps 1-5 (pre-flight, fetch, scope check, design doc, approval) for REAL
- Execute Steps 6-12 as DRY-RUN: print what WOULD happen, don't create branch, don't commit, don't push
- End with: *"Dry-run complete. Re-run with --apply to execute."*

## Failure UX

If workflow stops mid-run:
- Leave git state in known condition (revert staged, don't leave dirty)
- Surface the phase that failed + reason
- Offer: *"Would you like to (r)etry this phase, (s)kip to next, (a)bort?"*

## Dependencies

- Atlassian MCP (`claude mcp add atlassian -- npx -y mcp-remote https://mcp.atlassian.com/v1/sse`)
- `gh` CLI authenticated
- Project has `./gradlew` wrapper
- `.claude/guard-rails.md` (optional but recommended)

## CHANGELOG

### v0.1 — 2026-12-11
- Initial. Implements Case A (Module 5).
- Dry-run default, MAX_CI=2, scope cap 20 files.

<!-- Add entries as you iterate -->
