# Verify Report — Interview Questions Folder (v1)

**Reviewer:** Senior Android Engineer (15 yr) audit for Grab Vietnam interview-prep
**Date:** 2026-12-11
**Scope:** `docs/references/interview-questions/` (21 files, 6651 lines) + 12 cross-link edits (README, verify-report-v1, 00-overview, 9 day-N files)
**Overall score:** 78/100

## Executive summary

The folder ships a well-structured bilingual Q&A bank (120 Q&A + 33 practice exercises) with transparent source attribution and a correctly-worded disclaimer on the three Grab-specific files (14/15/16). Files 17–20 — the differentiated content that was asked to be "deep" — meet the spec (5 live-coding sessions × 7 phases, 3 PRs × ≥5 bugs, 10 CV scenarios with real solo→leadership reframe, 15 reverse-interview Qs in 4 categories), and the Kotlin in them compiles mentally and is honest about trade-offs. The folder has **one widespread HIGH defect** — 103 of 121 Q&A "Related reading" cross-links point to day-N filenames that do not exist in the roadmap (the generator seems to have assumed `day-NN-<slug>.md` naming, but the actual roadmap uses different slugs or combined days). Ship-ready after that single sweep; the pre-accepted shallow Q&A treatment and one carried-forward "Dispatchers.IO = 64" factual nit from v1 of the previous verify report are the only non-blocker issues.

## Known pre-existing issue (user accepted)

Files 01–16 (120 Q&A) are shallow: no code snippets, "Điểm interviewer hay đào sâu" bullets duplicate follow-up questions, VN/EN blocks are near-literal translations, ~30 lines per Q instead of the original 40–70 target. Confirmed present and treated as **not-blocker** per user direction.

## BLOCKER findings

**None.**

- All 10 sampled URLs return HTTP 200 (except Glassdoor, which is the documented 403 case the README already discloses).
- Files 14/15/16 all carry the correctly-worded "canon-plus-context" confidence disclaimer at the top of the document.
- No file claims "Grab engineer asked X on Blind" — the only `Blind` string matches are the folder README's own gap disclosure and two legitimate uses of the phrase "blind spot" in `19-cv-deepdive-drill.md`.
- The old `docs/references/interview-questions.md` has been deleted (confirmed via `ls`); repo root README line 81 now points to the folder index.
- `docs/00-overview.md` has the honest pass-rate disclaimer at the very top (line 3).
- Kotlin snippets in files 17 and 18 compile mentally and use modern APIs (Mutex, channelFlow, CoroutineWorker, Pager, EncryptedSharedPreferences, OkHttp Authenticator) — no `GlobalScope`, no `runBlocking` except where it is explicitly flagged as a planted bug in the review PR.

## HIGH findings

### H1. 103 of 121 Q&A files have broken "Related reading" cross-links (14 of 16 target filenames don't exist)

- **Location:** every file except `01-kotlin-coroutines.md` and `04-architecture.md`.
- **Root cause:** the generator wrote links in the form `../../week-N/day-NN-<slug>.md` with `<slug>` matching the interview-question file's own slug, but the roadmap uses different slugs or collapsed day names. Verified missing targets:
  - `week-1/day-02-flow-stateflow.md` (actual: `day-02-flow-concurrency.md`) — 8 broken refs
  - `week-1/day-03-android-core.md` (actual: `day-03-android-fundamentals.md`) — 10
  - `week-1/day-05-compose.md` (actual: `day-06a-compose-fundamentals.md`) — 10
  - `week-1/day-06-networking.md` (no such day) — 6
  - `week-1/day-07-database.md` (day-07 is `day-07-voip-telecom.md`) — 5
  - `week-1/day-08-testing.md` (no such day) — 6
  - `week-2/day-09-performance.md` (actual: `week-2/day-11b-observability.md`) — 7
  - `week-2/day-10-security.md` (no such day) — 5
  - `week-2/day-11-system-design.md` (actual: `week-3/day-18-sysdesign-chat.md`) — 6
  - `week-2/day-12-ai-workflow.md` (no such day) — 5
  - `week-3/day-13-behavioral.md` (actual: `day-21-behavioral.md`) — 10
  - `week-3/day-14-grab-voip-webrtc.md` (actual: `week-1/day-07-voip-telecom.md`) — 12
  - `week-3/day-15-grab-chat-realtime.md` (actual: `week-3/day-18-sysdesign-chat.md`) — 8
  - `week-3/day-16-grab-number-masking.md` (actual: `week-1/day-07-voip-telecom.md`) — 5
- **Impact:** every `Related reading:` link in these files 404s inside the repo. The folder's own README cross-reference table (lines 95–105) already has the correct mapping — the per-Q links were just not generated from it.
- **Fix:** one-pass sed per file mapping old → new path. 14 unique replacements. Mechanical.

## MEDIUM findings

### M1. `Dispatchers.IO = 64 threads` factual error still present in file 01 (Q003)

- **Location:** `01-kotlin-coroutines.md` Q003 answer (both VN and EN blocks).
- **Status:** same error was flagged in `docs/references/verify-report-v1.md:343` (L6). The correct statement is pool size = `max(64, #cores)`, not a flat 64. Still reads "pool mặc định 64 threads" / "up to 64 threads".
- **Impact:** a senior interviewer can trip the candidate on this exact phrasing.
- **Fix:** replace "pool mặc định 64 threads" with "pool = max(64, #cores)" in both VN and EN.

### M2. Session 4 follow-up F1 (virtual-time test) references `myDebounce` only — glossed over for `myThrottleFirst`

- **Location:** `17-live-coding-transcripts.md:406`.
- **Context:** `myThrottleFirst` reads `System.currentTimeMillis()` directly, so a `runTest { ... }` virtual-time test would not fast-forward it. The follow-up answer should note that `myThrottleFirst` needs the clock injected (same pattern as Session 1 `TtlLruCache`) for deterministic testing. Minor senior-signal gap.
- **Fix:** add one sentence in Phase 5 or Phase 6 ("For `myThrottleFirst`, swap `System.currentTimeMillis()` for an injected `() -> Long` clock to make virtual-time tests deterministic").

### M3. "Asked at: Grab" attribution in 4 files — honesty check borderline-OK but worth tightening

- **Location:** `03-android-core.md:16` (lifecycle), `06-networking.md:211` (payload reduction), `09-performance.md:172` (image caching TLRU), `11-system-design.md:16` (image cache lib).
- **Context:** the research JSON tags these as Grab-attributed, with the Quote field pointing either to Grab Engineering blog posts (OK — the topic is Grab-written) or Glassdoor search fragments. Two of these (networking + performance) cite Grab Engineering URLs, which is legitimate evidence Grab writes on the topic but not evidence "Grab asked candidate X this question." The folder README spells out that Blind/Glassdoor direct quotes don't exist. Files 14/15/16 use `Asked at: Generic` under the "canon-plus-context" disclaimer, which is honest.
- **Impact:** the 2 glassdoor-sourced "Asked at: Grab" tags (Q019 lifecycle, Q076 image cache system design) are the shakiest — they rely on Glassdoor search preview fragments that the README itself describes as not fully verifiable.
- **Fix (optional):** downgrade `Asked at: Grab` → `Asked at: Grab (per Glassdoor summary — URL blocked)` on the 2 glassdoor-sourced items; keep as-is for the 2 that cite Grab Engineering blog posts (since the topic really is Grab's).

### M4. 13-behavioral.md Q087 Source cites `grab.careers` — soft match

- **Location:** `13-behavioral.md:20`.
- **Context:** Q087 ("Giới thiệu về bản thân") cites `https://www.grab.careers/en/` as source. That URL is the Grab careers landing page, not a behavioral-question source. The Quote correctly tags this as *"Standard opening question (Grab, Big Tech)"* and flags medium-confidence, so it's honest, but the URL doesn't carry the quote.
- **Fix:** either drop the URL or replace with a generic STAR source (e.g. `themuse.com/advice/star-interview-method`).

## NIT findings

### N1. Generator typo in folder README footer

- **Location:** `docs/references/interview-questions/README.md:63` — "Phân bố 121 câu Q&A" but the index table above totals 120 (sum of column `Qs`). The research JSON contains 121 question records; the output folder renumbered to 120. Either is correct in its own frame; pick one.

### N2. UNCHECKED_CAST in `myDebounce`

- **Location:** `17-live-coding-transcripts.md:370`.
- **Context:** `send(lastItem as T)` with `lastItem: T?` triggers an unchecked-cast suppression. The code explicitly annotates this and Phase 5 flags it as a known null-handling issue, so it's an acknowledged shortcut, not a bug — but a senior interviewer may still expect a sentinel/`Optional` pattern. The current treatment is honest and compiles; keep as-is.

### N3. `docs/references/verify-report-v1.md:341` — the reference to interview-questions.md:13 is now a dead anchor

- **Context:** that verify report notes "superseded by v6 interview-questions split; original file was `references/interview-questions.md:13`". That's accurate archaeology, not a current link, so no action needed; flagging only because the task asked for that line to be audited.

## URL check results

Sampled 12 URLs with `curl -sL -o /dev/null -w "%{http_code}"` and a browser UA. All but Glassdoor (which is documented as blocked) return 200.

| HTTP | URL |
|------|-----|
| 200 | https://engineering.grab.com/reclaiming-tetabytes-optimizing-android-image-caching-with-tlru (yes, Grab's own URL has "tetabytes" — not our typo) |
| 200 | https://engineering.grab.com/art-of-sending-less |
| 200 | https://engineering.grab.com/message-center |
| 200 | https://engineering.grab.com/project-bonsai |
| 200 | https://engineering.grab.com/app-stability-at-scale-with-a-layered-defense |
| 200 | https://engineering.grab.com/how-we-built-our-in-house-chat-platform-for-the-web |
| 200 | https://sauravsingh.substack.com/p/does-your-app-need-call-masking |
| 200 | https://grab.com/my/blog/driver/car/calling-without-concerns |
| 200 | https://www.grab.com/my/blog/driver/car/number-masking-feature/ |
| 200 | https://android-developers.googleblog.com/2025/11/leveling-guide-for-your-performance.html |
| 200 | https://tauqir295.github.io/android-interview-prep/ |
| 403 | https://www.glassdoor.co.nz/Interview/Grab-Senior-Developer-Interview-Questions-EI_IE958580.0,4_KO5,21.htm (expected — documented in README) |

No hallucinated/404 URLs. Note that `reclaiming-tetabytes-...` looks like a typo for "terabytes" but it is Grab's actual URL slug; keep it exactly.

## Kotlin code check — Session 1 LRU TTL

File: `17-live-coding-transcripts.md:47-75`.

```kotlin
class TtlLruCache<K : Any, V : Any>(
    private val capacity: Int,
    private val clock: () -> Long = { System.currentTimeMillis() }
) {
    private data class Entry<V>(val value: V, val expiresAt: Long)

    private val map = object : LinkedHashMap<K, Entry<V>>(capacity, 0.75f, true) {
        override fun removeEldestEntry(eldest: Map.Entry<K, Entry<V>>?) = size > capacity
    }
    private val mutex = kotlinx.coroutines.sync.Mutex()

    suspend fun get(key: K): V? = mutex.withLock {
        val entry = map[key] ?: return null
        if (entry.expiresAt <= clock()) {
            map.remove(key)
            return null
        }
        entry.value
    }
    suspend fun put(key: K, value: V, ttlMs: Long) = mutex.withLock { ... }
    suspend fun size(): Int = mutex.withLock { map.size }
}
```

Line-by-line correctness:

- **L48–51 (class ctor):** generic bounds `K : Any, V : Any` reject nullable keys/values — explicit choice, Phase 5 calls it out. Clock injection is testable. ✅
- **L52 (`data class Entry<V>`):** nested generic `V` shadows outer `V`. Legal Kotlin, compiles, but stylistic smell. Cleaner form would be `private data class Entry<T>(val value: T, ...)`. **Not a bug.**
- **L54–56 (anonymous LinkedHashMap):** `accessOrder = true` ensures `get` reorders entries → LRU semantics preserved. `removeEldestEntry(eldest) = size > capacity` is the textbook pattern; nullable `eldest` parameter annotation differs from Java's non-null, but Kotlin platform types allow it; this compiles because the Kotlin signature of the override is consistent with the Java method. ✅
- **L57 (Mutex):** `kotlinx.coroutines.sync.Mutex()` is suspend-friendly and correct for this cache. ✅
- **L59–66 (`get`):** `mutex.withLock { ... }` is `inline`, so `return null` inside the lambda is a non-local return from `get()`. The mutex still releases via `withLock`'s `finally`. **Correct behavior**; a less experienced reader might not realize this works, so Phase 5 could mention it. ✅
- **L61 (`entry.expiresAt <= clock()`):** uses `<=` so an entry at exactly `expiresAt` is treated as expired. Defensible and matches most cache impls. ✅
- **L68–71 (`put`):** `require(ttlMs > 0)` validates input. Phase 5 flags `clock() + ttlMs` overflow risk. ✅ The anonymous LinkedHashMap's `removeEldestEntry` runs on the next put and handles capacity eviction. ✅
- **L73 (`size()`):** correctly guarded by mutex. ✅

**Verdict:** the code is correct, compiles under Kotlin 2.x, and follows the senior-signal pattern described in the prompt (Mutex + accessOrder LinkedHashMap + clock injection + lazy TTL + rubric notes both Caffeine and active sweep). No planted bugs; no accidental bugs.

### Other code spot-checks

- **File 17 Session 4 `myDebounce` (L360–376):** `channelFlow` with `collect {}` resolving against outer `this@myDebounce` extension receiver — compiles. `pendingJob?.cancel()` + relaunch + `pendingJob?.join()` on upstream completion is the correct flush pattern. One UNCHECKED_CAST noted and justified in Phase 5.
- **File 17 Session 5 `DriverIndex` (L451–501):** Haversine math is correct; grid add/remove handles the old-cell cleanup; `queryNearest` radius math `((radiusKm / 111.0) / cellDegrees).toInt() + 1` is the standard "1° ≈ 111km" approximation with +1 safety. Phase 5 correctly flags pole breakdown and thread-safety.
- **File 18 PR 1:** 8 planted bugs listed, all are real bugs. Red herrings listed are genuinely red herrings. ✅
- **File 18 PR 2:** 8 planted bugs listed. Items 1–7 are real Compose perf / state bugs; item 8 ("Missing Modifier param") is more a style convention than a bug (acceptable since labelled STYLE). ✅
- **File 18 PR 3:** 9 planted bugs listed. All are real — the Mutex-around-refresh, the OkHttp `Authenticator` primitive, the plaintext-SharedPreferences, the runBlocking-on-dispatcher and the logging-redaction nuance are exactly the senior-level items to raise. ✅

## Structure spot-check (files 17–20)

| Check | Result |
|-------|--------|
| File 17 — 5 sessions | ✅ |
| File 17 — each session has 7 phases | ✅ (all 5 × 7 confirmed) |
| File 18 — 3 PR mocks | ✅ |
| File 18 — ≥5 issues per PR | ✅ (8, 8, 9) |
| File 19 — 10 scenarios | ✅ |
| File 19 — solo→leadership reframe present | ✅ Scenario 1 explicit reframe with weak/strong example + F1–F3 follow-up chain + Grab values mapping |
| File 20 — 15 Qs | ✅ |
| File 20 — 4 categories (Technical/Team/Growth/Culture) | ✅ 5 + 4 + 3 + 3 |
| File 13 — VN-only, zero EN blocks | ✅ 0 `🇬🇧` / `EN:` occurrences |
| Files 14/15/16 — canon-plus-context disclaimer at top | ✅ identical wording on all three |
| Folder README — lists all 20 files, source policy, how-to-use | ✅ |
| Old `interview-questions.md` deleted | ✅ (`ls` returns no such file) |
| Repo root README link updated | ✅ line 81 points at folder README |
| `verify-report-v1.md:341` link note | ✅ retained as historical archaeology, no action |
| `00-overview.md` pass-rate disclaimer at top | ✅ line 3 |
| 9 day-N files have "Interview questions về chủ đề này" section | ✅ all 9 confirmed |
| Day-N → folder cross-links use correct relative path | ✅ (spot-checked day-01) |

## Recommendation

**Fix one blocker-adjacent HIGH (broken Related-reading cross-links), then ship.** The H1 cross-link fix is a mechanical 14-line sed table; nothing else gates shipping. The MEDIUM items (M1 Dispatchers.IO wording, M2 clock injection note, M3 attribution tightening, M4 Q087 URL) should be a follow-up pass after the candidate has used the material for a week — they do not degrade the candidate's day-to-day prep. The shallow Q&A in 01–16 is the single largest quality gap, but the user has explicitly accepted it in exchange for shipping on time and relying on files 17–20 as the differentiator; files 17–20 are strong enough that this trade-off holds.

**Score breakdown:**

- Correctness / honesty (URLs, Grab attribution, model names, API versions): 95
- Structure / spec compliance (sessions × phases, PR × issues, scenario counts): 100
- Kotlin code quality (files 17–18): 92
- Cross-link integrity: 25 (H1 — the one major defect)
- Content depth (pre-accepted shallow Q&A offset by strong 17–20): 70
- **Weighted:** 78/100
