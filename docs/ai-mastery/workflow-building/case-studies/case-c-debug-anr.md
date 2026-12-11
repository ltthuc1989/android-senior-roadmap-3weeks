# Case C — Debug ANR (Agentless-leaning)

> **Thời lượng:** 2-3h | **Pattern:** D-ish (localize + narrow fix) | **Prereq:** Module 1-3

**Objective:** Given a Crashlytics ANR report + stack trace, workflow identifies root cause and proposes fix as PR.

---

## 1. Objective

> *"When given an ANR report (Crashlytics URL or raw traces.txt), the workflow shall localize the blocking code, identify root cause (main-thread I/O, deadlock, slow resource, etc.), propose a fix, and open a draft PR."*

Grab-relevant: Interactive Communications team deals with chat/VoIP where real-time matters → ANR = user-visible failure.

---

## 2. EARS acceptance criteria

### Ubiquitous
- The workflow shall never attempt fix for < 5s ANR (likely noise)
- The workflow shall never run `./gradlew` tasks that modify device state (install, uninstall)

### Event-driven
- When given traces.txt path, the workflow shall parse the main thread stack
- When root cause matches a known pattern (I/O on main, deadlock, large sync task), the workflow shall apply the corresponding fix pattern
- When root cause unclear, the workflow shall ask user for more context (Crashlytics details, repro steps)

### State-driven
- While reading trace, the workflow shall extract: offending function, line, call depth, lock holders (if deadlock)

### Unwanted
- If stack trace suggests NDK / native code, the workflow shall surface to user (JNI debug beyond skill scope)
- If fix requires architectural change (change threading model globally), the workflow shall write ADR, not just fix

---

## 3. Decomposition DAG

```
[Input: Crashlytics URL or traces.txt]
          │
          ▼
┌──── Phase 1: Localization ────┐
│                                │
│ [Parse traces.txt]             │
│         │                      │
│         ▼                      │
│ [Extract main-thread top-N]    │
│         │                      │
│         ▼                      │
│ [Identify offending function]  │
│         │                      │
│         ▼                      │
│ [Grep code for function]       │
│         │                      │
│         ▼                      │
│ [Read file, narrow to lines]   │
└────────────┬───────────────────┘
             ▼
┌──── Phase 2: Diagnose + Fix ──┐
│                                │
│ [Classify root cause pattern]  │
│   ├ Main-thread I/O?           │
│   ├ Deadlock?                  │
│   ├ Blocking GC?               │
│   ├ Sync IPC?                  │
│   └ Resource contention?       │
│         │                      │
│         ▼                      │
│ [Apply fix pattern]            │
│         │                      │
│         ▼                      │
│ [Write Perfetto trace repro]   │
│ (if ProfilingManager available)│
│         │                      │
│         ▼                      │
│ [Open draft PR with analysis]  │
└────────────────────────────────┘
```

---

## 4. Architecture

**Agentless-leaning** (Pattern D):
- Localization phase is **deterministic** (parse stack → narrow by regex, no exploration)
- Diagnose phase has a **small pattern catalog** (5-7 known ANR causes) — classify, don't invent
- Repair generates **1-3 candidate patches** (not 10), minimal exploration

**Not Pattern C (multi-agent):**
- Overkill — root-cause classification is single-expert task
- Latency matters (on-call), less wall-clock the better

---

## 5. Tool Table

| Subtask | Tool |
|---------|------|
| Fetch Crashlytics ANR report | Firebase MCP (if exists) or REST via Bash+jq |
| Parse traces.txt | Claude native read + grep |
| Grep code for function | **Grep tool** |
| Read offending file | **Read tool** |
| Capture Perfetto trace | **Custom Android MCP** `perfetto_capture` (needs Android 15+ ProfilingManager) |
| Fix code | **Edit** |
| Run tests | Bash `./gradlew` |
| Draft PR | Bash `gh pr create --draft` |

### ProfilingManager pattern (Android 15+)

Google's official AI-ANR workflow uses `ProfilingManager` to request system trace → dump as perfetto → analyze.

```kotlin
// Example (invoked from a debug build before reproducing ANR)
val profilingManager = context.getSystemService(ProfilingManager::class.java)
profilingManager.requestProfiling(
    ProfilingRequest.Builder(ProfilingType.SYSTEM_TRACE)
        .setDuration(10_000) // 10s
        .build(),
    Executors.newSingleThreadExecutor(),
    { result ->
        // Trace written to app-private dir; AI workflow reads this
        Log.d("ANR", "Trace saved: ${result.resultFilePath}")
    }
)
```

→ Custom MCP tool reads the trace file, passes to Claude for analysis.

---

## 6. Known ANR patterns (fix catalog)

| Pattern | Symptom in trace | Fix template |
|---------|------------------|--------------|
| **Main-thread I/O** | Top frame = `java.io.FileReader` / `SharedPreferences.get*` / `SQLite.query` on main | Move to `Dispatchers.IO` with coroutine |
| **Deadlock** | 2 threads waiting on each other's locks | Simplify lock hierarchy; remove nested synchronized |
| **Blocking Binder call** | `android.os.BinderProxy.transactNative` deep in stack | Use `oneway` AIDL or `suspend` wrapper |
| **GC pressure** | Many GC lines, "paused 2s" before frame | Reduce allocations; object pooling; profile with heap dump |
| **Content provider main-thread** | `ContentResolver.query` on main | Move to IO + Flow |
| **Resource loading** | `AssetManager.open` large asset on main | Preload or async |

---

## 7. Failure modes

| Failure | Guard-rail |
|---------|-----------|
| Misidentify root cause | Candidate rank: present top 2 to user, let user confirm |
| Fix introduces new bug | Require passing tests before PR open |
| Native code ANR | Skill detects native frames, surfaces to user |
| ProfilingManager unavailable | Fallback to traces.txt analysis only |
| Trace ambiguous | Ask user for repro steps |

---

## 8. Observability

```jsonl
{"ts":"...","skill":"debug-anr","phase":"start","input":"traces-20261211.txt","run_id":"r-01"}
{"ts":"...","skill":"debug-anr","phase":"localize","function":"LoginRepository.loadUser","file":"LoginRepository.kt:67"}
{"ts":"...","skill":"debug-anr","phase":"classify","pattern":"main-thread-io","confidence":"high"}
{"ts":"...","skill":"debug-anr","phase":"fix_proposed","diff_lines":12}
{"ts":"...","skill":"debug-anr","phase":"test_pass","ci_round":1}
{"ts":"...","skill":"debug-anr","phase":"pr_opened","url":"https://.../pull/789","run_id":"r-01"}
```

Metrics:
- Root-cause accuracy (user confirms Y/N)
- Fix acceptance rate (PR merged Y/N)
- Mean time from input → PR

---

## 9. Implementation

### SKILL body sketch
```markdown
---
name: debug-anr
description: Analyze an Android ANR report (traces.txt or Crashlytics URL) using the Agentless 2-phase localize+repair pattern. Classify the root cause from a catalog of 6 known ANR patterns, propose a fix, and open a draft PR. Use when the user says "debug this ANR", "/debug-anr", or provides an ANR stack trace.
---

When invoked:

## Phase 1 — Localization
1. Read input: traces.txt file path OR Crashlytics URL (fetch via REST if URL)
2. Grep main-thread stack, extract top 5 frames
3. Identify first app-code frame (skip framework frames)
4. Grep codebase for that function/file
5. Read file section around the line
6. Output: {file, function, line, context}

## Phase 2 — Classify
Match against the 6-pattern catalog (see Module 6 ... or inline):
- Main-thread I/O
- Deadlock
- Binder blocking
- GC pressure
- ContentProvider main-thread
- Resource loading

If no clear match → confidence "low", ask user.

## Phase 3 — Repair
Apply the fix template for the classified pattern.
Edit the file.
Run tests: `./gradlew testDebugUnitTest`.
If pass → open draft PR with body:
  - Link to ANR
  - Phase 1 localization output
  - Phase 2 classification + confidence
  - Phase 3 fix summary + diff
  - "Please verify in staging before merging"

## Safety
- Max 1 fix attempt (not 2 — ANR fix is sensitive)
- Never delete tests
- Dry-run default
```

---

## 10. Retrospective (fill template)

Example:
```markdown
Over 2 weeks, debugged 8 ANRs:
- 6 correctly classified main-thread I/O
- 1 misclassified as GC (was actually resource loading)
- 1 refused to classify (native frames) → routed to human

Fix merge rate: 5/8 (62%) — 2 needed architectural rework, 1 wrong classification

v2:
- Added "Binder blocking" pattern (missed in v1 — had 1 case)
- Added native-frame detection
```

---

## 🎤 Pv talking point

*"I built an ANR debug workflow using the Agentless 2-phase pattern — deterministic localization (parse stack, grep code), then classify against a 6-pattern catalog, then apply fix template. I use Android 15+ ProfilingManager via a custom MCP for Perfetto traces. Over 8 real ANRs it hit 62% merge rate. The misclassified case taught me to always surface confidence to the user instead of auto-applying."*

---

## 🔗 Cross-reference

- [Module 6 Pattern 7 Agentless](../module-6-industry.md#pattern-7--agentless-2-phase-pipeline)
- Android ProfilingManager docs: https://developer.android.com/reference/android/os/ProfilingManager
- Perfetto: https://perfetto.dev/
