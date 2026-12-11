# Case F — Stripe-Style Unattended PR Factory

> **Thời lượng:** 6-8h | **Pattern:** B+C hybrid, scaled | **Prereq:** Case A + Module 7 advanced

**Ambitious capstone:** Replicate Stripe's "Minions" pattern at solo scale. AI agents handle PRs **unattended** from Jira ticket → review-ready PR, hosted in isolated env, with max-2-CI-round safety cap.

**Scope:** Personal/side project where you own CI + repo. NOT recommended for production team until team aligned.

---

## 1. Objective

> *"When a Jira ticket is labeled 'ai-ready' and assigned to the bot account, an unattended Claude Code agent shall checkout code in an isolated environment, implement, run full CI locally (max 2 rounds), push branch, open PR as DRAFT. Human reviews and merges."*

**The guarantees:**
- **Human only merges** (safety gate — AI never merges)
- **Max 2 CI rounds** (Stripe's cap; prevents infinite retry burn)
- **Isolated env** (Docker Compose; AI can't touch your real filesystem)
- **PR as draft** (signals: "needs human eye")

---

## 2. EARS acceptance criteria

### Ubiquitous
- The factory shall never auto-merge
- The factory shall always open PR as DRAFT
- The factory shall cap at MAX_CI = 2 rounds
- The factory shall execute in an isolated Docker container

### Event-driven
- When a Jira issue transitions to label "ai-ready", a webhook shall trigger the factory
- When the factory completes successfully, it shall post a Slack message with PR link
- When the factory fails after MAX_CI, it shall post Slack with failure context + leave PR as draft with "needs human"

### State-driven
- While the factory is running, the Jira issue status shall be "In AI Progress" (via Atlassian transition)
- While > 1 factory instance for same ticket, the second shall abort (no concurrent)

### Unwanted
- If the ticket description is < 100 words, the factory shall comment on ticket "need more detail" and exit
- If the ticket modifies > 30 files, the factory shall split into subtasks, request human breakdown
- If the factory encounters .env or secrets/ in diff, the factory shall abort, alert user

---

## 3. Decomposition DAG

```
[Trigger: Jira webhook on label "ai-ready"]
          │
          ▼
[Factory runner: spin up Docker container]
          │
          ▼
[Inside container:]
   │
   ├─► [Git clone repo + checkout fresh branch]
   │       │
   │       ▼
   │   [Fetch ticket via Atlassian MCP]
   │       │
   │       ▼
   │   [Invoke /jira-to-pr skill (from Case A)]
   │       │
   │       ▼
   │   [Run full CI (./gradlew check) — Round 1]
   │       │
   │       ├─ Pass → [commit, push, PR draft, Slack]
   │       └─ Fail → [analyze, retry Round 2]
   │                      │
   │                      ├─ Pass → [commit, push, PR draft, Slack]
   │                      └─ Fail → [stop, Slack + "needs human", leave as draft]
   │
   └─ Container cleanup
```

---

## 4. Architecture — hybrid

- **Pattern B** (plan-then-execute) inside the agent (same as Case A)
- **Pattern C-ish** at system level: trigger infra + Docker + Slack = orchestration

New primitives this introduces (beyond Case A):
- **Isolated container** (Docker Compose)
- **Webhook trigger** (Jira → factory runner, either GitHub Actions or self-hosted)
- **Status broadcasting** (Slack webhook + Jira transition)
- **Concurrent guard** (file lock OR Jira state check)

---

## 5. Tool Table

| Subtask | Tool |
|---------|------|
| Trigger receive | GitHub Actions webhook OR self-hosted (cron + gh api) |
| Spin container | Docker Compose |
| Fetch ticket | Atlassian MCP (inside container) |
| Implement (reuses Case A) | Claude Code + skill |
| Run CI | `./gradlew check` via custom android-mcp |
| Push + PR | `gh pr create --draft` |
| Slack notify | `curl` to webhook URL |
| Jira transition | Atlassian MCP `transition-issue` |

---

## 6. Docker image + Compose

No official public Claude Code Docker image exists. Build your own:

```dockerfile
# Dockerfile (build once, tag `my-claude-runner:latest`)
FROM node:20-alpine
RUN apk add --no-cache git bash curl github-cli jq openjdk17
RUN npm install -g @anthropic-ai/claude-code
WORKDIR /workspace
ENTRYPOINT ["claude"]
```

Build:
```bash
docker build -t my-claude-runner:latest .
```

```yaml
# docker-compose.factory.yml
services:
  claude-factory:
    image: my-claude-runner:latest
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - GH_TOKEN=${GH_TOKEN}
      - ATLASSIAN_OAUTH=${ATLASSIAN_OAUTH}
      - SLACK_WEBHOOK=${SLACK_WEBHOOK}
      - TICKET_ID=${TICKET_ID}           # Passed by runner
      - REPO_URL=${REPO_URL}
    volumes:
      - ./workspace:/workspace            # Isolated fresh clone
      - factory-gradle-cache:/root/.gradle  # Cache across runs
    working_dir: /workspace
    # Headless invocation: `-p` is Claude Code's print/headless mode.
    entrypoint: ["bash", "-c"]
    command: >
      "git clone $$REPO_URL /workspace &&
       cd /workspace &&
       claude -p '/jira-to-pr $$TICKET_ID --apply --draft'"
    networks:
      - factory-net

volumes:
  factory-gradle-cache:

networks:
  factory-net:
    # No access to host — AI can't reach your real filesystem
```

---

## 7. GitHub Actions runner

```yaml
# .github/workflows/jira-factory.yml
name: Jira AI Factory

on:
  repository_dispatch:
    types: [jira-ai-ready]

jobs:
  run-factory:
    runs-on: ubuntu-latest
    timeout-minutes: 45                    # Hard timeout
    steps:
      - uses: actions/checkout@v4

      - name: Run factory container
        env:
          TICKET_ID: ${{ github.event.client_payload.ticket_id }}
          CLAUDE_API_KEY: ${{ secrets.CLAUDE_API_KEY }}
          GH_TOKEN: ${{ secrets.GH_FACTORY_TOKEN }}
          SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK }}
        run: docker compose -f docker-compose.factory.yml up --exit-code-from claude-factory

      - name: Notify on failure
        if: failure()
        run: |
          curl -X POST $SLACK_WEBHOOK -d "{\"text\":\"Factory failed for $TICKET_ID\"}"
```

Webhook from Jira → `repository_dispatch` → triggers.

---

## 8. Safety deep dive

| Layer | Guard | Implementation |
|-------|-------|----------------|
| **Container isolation** | AI can't touch host | Docker Compose network isolation + volume mounts scoped |
| **Credentials limited** | Factory token can push but cannot bypass review | Fine-grained PAT scoped to specific repo with `contents: write` + `pull_requests: write`. **Merge gating is NOT a token scope** — it's enforced by **branch protection** (required reviewers, required checks). Lock main branch so no token can push/merge directly. |
| **Draft-only** | PR requires human merge | `gh pr create --draft` + branch protection "require 1 review" |
| **Max CI** | No infinite retry | Skill enforces `MAX_CI = 2` |
| **File scope** | Can't touch secrets | PreToolUse hook block `.env`, `secrets/` |
| **Timeout** | Session can't run forever | GitHub Actions `timeout-minutes: 45` |
| **Jira state lock** | No concurrent factory for same ticket | Skill pre-flight: check Jira status != "In AI Progress" |
| **Audit log** | All runs logged | Slack + GitHub Actions log + Jira comments |

---

## 9. Observability

Track:
- Factory invocations/day
- Success rate (PR opened draft)
- Human merge rate (approved after AI PR)
- Human reject rate + reasons
- Avg CI rounds consumed
- Avg wall-clock per run
- Cost per PR

**Dashboard sketch** (weekly report):
```
Last 7 days:
- Factory triggered: 14
- Successful PRs: 10 (71%)
- Failed: 4 (3 timeout, 1 >30 files)
- Human merged: 8 (57% of triggered)
- Human rejected: 2 (bad approach)
- Avg cost/successful PR: $2.40
```

---

## 10. Retrospective

**Example after 1 month solo use:**
```markdown
Factory stats (solo side project, 2026-11-01 → 2026-12-01):
- 32 tickets labeled "ai-ready" (bot assigned)
- 24 PRs opened draft (75%)
- 18 PRs merged (56% of triggered)
- 6 PRs rejected (bad approach, closed without merge)
- 4 factory failures (timeout x3, scope-too-big x1)
- 2 "ask human" escapes (vague tickets)

Value:
- Estimated 24h saved vs coding manually (~3h × 8 solid PRs)
- Factory cost: ~$70 in API calls over month
- Net: $20/hr equivalent at cheap end, worth it for background work

Lessons:
- 30-file cap too aggressive for refactors → raised to 50 for "chore" label
- Gradle cache volume essential (first PR took 12 min, subsequent 4-5 min)
- Draft PR gate worked well — zero bad merges
- Need better scope-detection — 6 rejected PRs could've been caught upfront
```

---

## 🎤 Pv talking point

*"I built a Stripe-style unattended PR factory for my side project — Jira ticket labeled 'ai-ready' triggers GitHub Action, spins Docker container, Claude Code runs the jira-to-pr skill inside isolation, opens PR as draft with max-2-CI-round cap. Over a month: 18 PRs merged out of 32 triggered (56%), $70 total API cost. Zero bad merges because human gates all merges — exactly like Stripe's Minions pattern. The portfolio piece is published on GitHub."*

---

## 🔗 Cross-reference

- [Module 6 Pattern 1 Stripe Minions](../module-6-industry.md#pattern-1--stripe-minions-unattended-pr-factory)
- [Case A jira-to-pr](case-a-jira-to-pr.md) — the inner skill
- [Module 7.3 Permission-aware MCP](../module-7-advanced.md#73--permission-aware-mcp-shopify-pattern) — relevant if adding team use
- Stripe source: https://rickhigh.substack.com/p/inside-stripes-ai-software-factory
