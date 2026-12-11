# Case B — XML → Compose Migration (Iterative Checkpoints)

> **Thời lượng:** 4-6h | **Pattern:** E (iterative with commit checkpoints) | **Prereq:** Module 1-3

**Critical for YOU:** Bạn có 8 YoE Kotlin+XML, zero Compose production. Case này **đồng thời** fix knowledge gap + xây workflow + tạo portfolio metric ("I migrated X screens with Y hours").

---

## 1. Objective

> *"Migrate N existing XML-based Fragments to Compose, one screen at a time, with a clean commit per screen, zero regression."*

Scale: 1 project có 10-50 screens. Can't do in 1 session (context overflow). Need Pattern E iterative.

---

## 2. EARS acceptance criteria

### Ubiquitous
- The workflow shall commit after each screen migrated (atomic unit)
- The workflow shall never delete the old XML file in the same commit as Compose implementation (safety: revert-able)
- The workflow shall run existing tests after each migration

### Event-driven
- When invoked with a Fragment class name, the workflow shall analyze Fragment + XML + ViewModel, extract UI state model
- When migration passes tests, the workflow shall commit + move to next in queue
- When regression detected (test previously passing now fails), the workflow shall revert + ask user

### State-driven
- While in dry-run mode, the workflow shall output proposed Compose file but not write to disk

### Optional
- Where `--delete-xml` flag is set in a SEPARATE follow-up commit, the workflow shall remove the obsolete XML file

### Unwanted
- If test previously red, the workflow shall abort (can't tell regression from pre-existing fail)
- If Fragment relies on legacy framework (DataBinding, RxJava heavy), the workflow shall surface complexity, ask user strategy
- If Compose dependency missing in build.gradle, the workflow shall ask user to add before proceeding

---

## 3. Decomposition DAG

```
[Baseline: all tests pass?] ── No ──► [STOP, fix baseline first]
          │ Yes
          ▼
[For each screen in queue:]
     │
     ▼
[Read Fragment.kt + layout.xml + ViewModel.kt]
     │
     ▼
[Extract UI state model (data class)]
     │
     ▼
[Draft Compose screen (@Composable)]
     │
     ▼
[Draft stateful wrapper]
     │
     ▼
[Replace Fragment usage with ComposeView OR new Fragment-less navigation]
     │
     ▼
[Run tests]
     │
     ├── Pass → [Commit: feat(compose): migrate <ScreenName>]
     │              │
     │              ▼
     │         [Continue loop]
     │
     └── Fail → [Analyze, 1 retry]
                   │
                   ├── Pass round 2 → [Commit]
                   └── Fail → [Revert, surface to user]
```

---

## 4. Architecture — Pattern E (Iterative Checkpoints)

**Rationale:**
- 10-50 screens is way too many for 1 session (context overflow)
- Each screen is independent unit of work
- Need ability to revert per-screen (commit granularity)
- AI improves between screens (learns project conventions)

**Checkpoint pattern:**
- Each screen = 1 commit
- After every 5 screens, consider closing session, opening new one
- Session log file tracks progress → resumable

---

## 5. Tool Table

| Subtask | Tool | Why |
|---------|------|-----|
| Scan Fragment source | **Read** | Native |
| Scan associated XML layout | **Read** | Native |
| Grep callers of Fragment | **Grep tool** | Find usages |
| Lookup latest Compose Nav API | **Context7 MCP** | Training cutoff old |
| Generate Compose | Claude native | — |
| Replace in NavGraph / Activity | **Edit** | — |
| Run tests | **Bash** `./gradlew testDebugUnitTest :app:connectedDebugAndroidTest` | — |
| Git ops | **Bash** | — |

---

## 6. Failure Modes

| Failure | Guard-rail |
|---------|-----------|
| Hallucinate deprecated Compose API (e.g., old `@Composable` lifecycle) | Context7 MCP lookup current API before coding |
| Break navigation (forget NavGraph update) | Checklist step: "update NavGraph XML OR migrate to type-safe nav" |
| Accidentally delete XML before verifying Compose works | Rule: NEVER delete XML in same commit (separate follow-up) |
| Regression in navigation logic | Run navigation-flow test after each screen |
| Hilt injection broken (old Fragment inject → Compose different) | Checklist step: "verify @HiltViewModel usage in Compose" |

---

## 7. Observability

```jsonl
{"ts":"...","workflow":"xml2compose","phase":"start","queue":["LoginFragment","ProfileFragment",...]}
{"ts":"...","workflow":"xml2compose","phase":"screen_start","screen":"LoginFragment","run_id":"r-01"}
{"ts":"...","workflow":"xml2compose","phase":"compose_drafted","loc":280,"run_id":"r-01"}
{"ts":"...","workflow":"xml2compose","phase":"test_pass","ci_round":1,"run_id":"r-01"}
{"ts":"...","workflow":"xml2compose","phase":"commit","sha":"abc1234","run_id":"r-01"}
{"ts":"...","workflow":"xml2compose","phase":"screen_done","screen":"LoginFragment","duration_s":1850,"run_id":"r-01"}
```

Metrics to track:
- Avg minutes per screen
- Success rate (no revert)
- Test-regression rate
- Context % at session end

Target: ≤ 45 min per screen median, ≥ 90% success rate.

---

## 8. Implementation

### Pre-flight
```bash
# 1. Check Compose dependency
grep "androidx.compose" app/build.gradle.kts

# 2. Check baseline tests pass
./gradlew testDebugUnitTest

# 3. Check working tree clean
git status
```

### Skill invocation
```
> /migrate-to-compose LoginFragment
```

Or batch:
```
> Migrate these fragments to Compose, one at a time, commit each: LoginFragment, ProfileFragment, SettingsFragment
```

### Session resumption (progress log)
```json
// .claude/log/xml2compose-progress.json
{
  "started": "2026-12-11T09:00:00Z",
  "completed": ["LoginFragment", "ProfileFragment"],
  "in_progress": null,
  "remaining": ["SettingsFragment", "ChatListFragment", ...],
  "last_commit": "abc1234"
}
```

Next session: read this file, resume from `remaining[0]`.

---

## 9. Verify + Iterate

### Checklist per screen
- [ ] Compose file compiles
- [ ] Hilt injection works
- [ ] Navigation unchanged (deep links still resolve)
- [ ] Test previously passing → still pass
- [ ] Visual parity (screenshot test if available)
- [ ] Accessibility: TalkBack reads same content

### After 5 screens, review session

```bash
# Avg minutes per screen
jq -s 'map(select(.phase=="screen_done") | .duration_s) | add/length/60' .claude/log/xml2compose-progress.json

# Regression rate
jq -s 'map(select(.phase=="test_pass" and .ci_round==2)) | length' ...
```

---

## 10. Retrospective (template to fill)

```markdown
## Migration retrospective

Scope: 20 fragments migrated 2026-12-11 → 2026-12-25

Metrics:
- 20 screens, 18 success, 2 rolled back (both relied on DataBinding → manual rewrite needed)
- Avg 38 min/screen
- Context overflow at screen 7 → split to 4 sessions

Lessons:
1. Context7 MCP saved 3 hours (fixed deprecated API suggestions)
2. "DataBinding heavy" screens need manual refactor first (set as unwanted condition in v2)
3. Separating XML-delete to follow-up PR saved 1 revert (migrator realized screen still needed data)

v0.2 fixes:
- Added: pre-scan for DataBinding usage, mark as "needs human touch"
- Changed: commit template to "feat(compose): migrate <Screen> (XML retained for revert-safety)"
```

---

## 🎤 Pv talking point

*"I migrated 20 Fragment-based screens from XML Views to Compose using an iterative checkpoint workflow — commit per screen, revert-able, zero same-commit XML delete. I used the UIUC Agentless approach loosely (narrow scope per screen, test as gate). Over 25 hours of work it hit 90% success rate, 38 min median per screen. The remaining 10% were DataBinding-heavy and needed manual approach — v2 of the workflow detects this upfront."*

---

## 🔗 Cross-reference

- Compose basics: [Day 06a Compose Fundamentals](../../../week-1/day-06a-compose-fundamentals.md)
- Context7 wiring: [Module 3.2](../module-3-implement.md#32--wire-existing-mcp-servers)
- Measurement: [Module 4.4](../module-4-verify.md#44--measure-productivity-the-real-one)
