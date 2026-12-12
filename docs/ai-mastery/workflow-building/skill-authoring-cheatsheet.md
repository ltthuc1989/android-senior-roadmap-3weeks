# Skill Authoring Cheatsheet (1-page)

> Print this. Pin it. Reference every time you author or review a skill.
> Full detail in [Module 9](module-9-skill-authoring-craft.md).

---

## 📋 The template (10 required sections)

| # | Section | 1-line purpose |
|---|---------|---------------|
| F | Frontmatter | `name` (1-64 lowercase-hyphen) + `description` (third-person, WHAT+WHEN, ≤1024) |
| 1 | Role & scope | 1-2 sentences: identity + explicit boundary |
| 2 | When to invoke | Trigger phrases + NEVER-invoke exclusions |
| 3 | Inputs | Required + Optional + types/defaults |
| 4 | Outputs | Success state + Failure state |
| 5 | Preconditions | Must-be-true-before list (abort if violated) |
| 6 | Steps | Numbered; each has action / precondition / postcondition / on-error |
| 7 | Safety rules | Hard stops: NEVER / ALWAYS / Max N |
| 8 | Observability | Log path + JSON field schema |
| 9 | Rollback | **Exact** command sequence (not generic) |
| 10 | Negative examples | ≥ 1 incident: date + what happened + rule extracted |

---

## 🔁 7-step authoring loop

1. **Capture** 1-paragraph intent from stakeholder
2. **EARS** 3-5 "When X, shall Y" criteria
3. **Pick primitive** — Skill / Command / Hook / Subagent (Module 1.2)
4. **Fill template** every field (don't skip empty ones)
5. **Write prose** per the 7 prompt rules below
6. **Safety hooks** + ≥ 1 negative example from real incident
7. **Verify** 9.2 Method 1 (14-point) → fix → ship

---

## ✅ 4 verify methods

| Method | Tool | When |
|--------|------|------|
| 1. Human checklist | pen + the 14 items | Every new / changed skill |
| 2. Linter grep | `skill-lint.sh` or `skills-ref validate` | Pre-commit hook |
| 3. LLM-as-judge | `grader.yaml` + Claude | Regression on semantic changes |
| 4. Live eval | `promptfoo eval` or Claude-A/B pattern, 3+ scenarios | Pre-ship |

Anthropic rule: *"Create evaluations BEFORE writing extensive documentation."*

---

## ✍️ 7 prompt rules (for SKILL body prose)

1. **Role priming** — specific identity + boundary, not "helpful assistant"
2. **Step structure** — action + precondition + postcondition + on-error class
3. **Explicit boundaries** — number/regex, not "appropriate"
4. **Escape hatches** — every destructive step has "if uncertain, abort"
5. **Idempotency** — re-run safe or graceful
6. **Progress visibility** — print `✓ Phase N/M: …` each phase
7. **Error by class** — A: retry / B: abort / C: ask user — not "handle errors"

---

## 🧭 Junior → Senior (10-row quick-ref)

| Junior | Senior |
|--------|--------|
| 1 prompt to AI, copy result | Fill template, AI drafts, human rewrites safety 30-60% |
| 1 happy-path test | 14/14 checklist + ≥ 3 live scenarios |
| "handle errors appropriately" | Error class A/B/C enumerated |
| No cost tracking | Budget hook; abort over N tokens |
| Ad-hoc self-test | Claude-A writes, fresh Claude-B tests on real tasks |
| SKILL.md unbounded | ≤ 500 lines; nested files for detail |
| Accepts AI suggestions blindly | Line-by-line diff review, questions "why" |
| No negative examples | ≥ 2 incidents encoded |
| Single-shot one model | Oracle plan on strong model → execute cheap; git worktree parallel attempts |
| Ship + forget | Weekly re-eval; semver SKILL.md; track drift |

---

## 🚩 3 red-flag patterns (AI-generated skill that looks right but isn't)

1. **"handle errors appropriately"** — no error class enumeration → AI will hallucinate recovery
2. **Generic rollback "revert changes"** — no exact command → impossible to execute reliably
3. **Zero negative examples section** — no scar-tissue encoding → skill will repeat past incident

---

## 📚 Top 5 references

- **Anthropic Agent Skills best-practices** — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- **Agent Skills open spec** — https://agentskills.io/specification
- **Stripe Minions** (1000+ PRs/week, 2-CI-rounds) — https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents
- **Shopify Aquifer / Under the River** (profile composition) — https://shopify.engineering/under-the-river
- **Hamel Husain, Your AI Product Needs Evals** — https://hamel.dev/blog/posts/evals/

---

**When in doubt:** read [Module 9 Section 9.1](module-9-skill-authoring-craft.md#91--the-canonical-skill-template) for the full template with citations.
