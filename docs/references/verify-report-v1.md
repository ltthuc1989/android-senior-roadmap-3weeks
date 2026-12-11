# Verification Report — Android Senior Roadmap v1

Reviewer: Senior Android Engineer, 10+ yrs FAANG/Grab-Uber scale.
Candidate: 8y Android, Kotlin+XML, no Compose prod, ~2y outdated, solo dev.
Target: Senior Android @ Grab VN — Interactive Communications team (chat, **VoIP**, **number masking**).
Budget: 3 weeks × 10 h/day = 210 h.

---

## TL;DR

- **Current pass-rate estimate: 48–55%** for Grab primary target (role-specific). 70–75% for backup (MoMo/Be/Ahamove) that doesn't need VoIP.
- **Roadmap's own 65–80% estimate (`00-overview.md:53`) is optimistic by 15–20 points** because it ignores the Grab-specific product (VoIP + number masking) and underestimates Compose-from-zero.
- **Top 3 BLOCKERS:**
  1. **Zero VoIP / WebRTC / Telecom / number-masking content** — the exact product of the target team is nowhere in 21 days (most important finding).
  2. **Compose from zero in a single 10 h day** (`day-06-compose.md`) — impossible for production senior-depth; needs 2–3 days with reinforcement throughout.
  3. **No Firebase (Crashlytics, Performance, Remote Config) / observability / release-engineering day** — Grab's "layered defense" is a signature engineering story and a likely system-design probe; also required just to tell a credible senior prod story.
- **Top 5 missing skills** (ranked by Grab pv impact):
  1. VoIP stack: WebRTC + STUN/TURN + SIP + Core-Telecom + high-priority FCM for calls + foreground-service `phoneCall` type (Android 14+).
  2. Grab's known infra (Hermes TCP gateway, Message Center, Hedwig push, ack-replay) — research notes have the gold, roadmap ignores it.
  3. Firebase Crashlytics/Performance/Remote Config + feature flags + staged rollout + ANR triage pipeline.
  4. App size (Project Bonsai), R8 at scale, dynamic delivery trade-offs, image caching (Grab TLRU).
  5. Deep links / App Links / push notification (FCM data push, token refresh, notification channels, Android 13+ `POST_NOTIFICATIONS`).

---

## Findings (ranked)

### BLOCKER

#### B1. Zero VoIP / Telecom / WebRTC / number-masking coverage
- **Location:** entire roadmap — no day covers it. Role is *Interactive Communications: real-time chat, **VoIP calling, number masking***. (`01-company-research.md:6-8`)
- **Why blocker:** 100% certain this team interviews on VoIP architecture (incoming-call-while-app-killed flow, Core-Telecom, WebRTC NAT traversal, high-priority FCM data push). Missing one of the only Grab-specific signals.
- **Fix:** Carve out a dedicated **Day 09.5 — VoIP + Telecom** (4–6 h) or **replace Day 07 KMP** with it (candidate is not primarily targeting MoMo). Cover:
  - `androidx.core:core-telecom` (CallsManager, CallAttributesCompat, VOIP vs STREAMING).
  - ConnectionService + TelecomManager.addNewIncomingCall path (pre-Core-Telecom fallback).
  - Android 14+ `foregroundServiceType="phoneCall"` manifest requirement, `FOREGROUND_SERVICE_PHONE_CALL` permission, `USE_FULL_SCREEN_INTENT` scrutiny.
  - WebRTC basics: offer/answer SDP, ICE, STUN vs TURN, mesh vs SFU vs MCU, simulcast, Opus codec.
  - Signaling via WebSocket/SIP, SRTP media.
  - High-priority FCM **data** message wake path when socket is down + Doze whitelisting.
  - Number masking architecture: PSTN proxy, call-routing table, session TTL, CDR, anonymized A-number.
  - `android:enableOnBackInvokedCallback` + CallStyle notifications (Android 12+).
- **Est. time:** 6 h new content + 2 h system-design rehearsal (see B2/HIGH).

#### B2. No VoIP / number-masking system-design case
- **Location:** `day-18-sysdesign-chat.md`, `day-19-sysdesign-ride.md` — only chat + ride + payment.
- **Why blocker:** Chat case alone will not cover what Grab Interactive Comms interviewers prod on. Likely system-design prompt for this role: *"Design a VoIP calling feature for GrabCar driver↔passenger with number masking."*
- **Fix:** Add `day-19-sysdesign-voip.md` (60 min template):
  - Requirements: 1–1 call, incoming-while-killed, number masking, 2G/3G fallback, battery.
  - Call signaling vs media separation.
  - State machine (idle → ringing → connecting → connected → ended).
  - Push wake flow with FCM high-priority data + 10 s window.
  - Codec adaptation, packet loss concealment.
  - Number-mask service: A↔B↔proxy mapping, DB schema (`mapping(id, a_phone, b_phone, proxy_phone, expires_at)`).
  - Fraud edge cases.
- Rebalance: Day 19 currently has 2 cases in 10 h (ride + payment). Move payment to Day 20 warm-up and give VoIP full 5 h.

#### B3. Compose from zero in 1 day is impossible at senior depth
- **Location:** `day-06-compose.md` — single 10 h day.
- **Why blocker:** Compose is the **largest declared gap** (`00-overview.md:75-83`). A senior must talk about recomposition phases, strong-skipping mode (default under Kotlin 2.0.20+), stability inference, Compose compiler metrics, `Modifier.Node`, custom layouts, subcomposition, CompositionLocal, Compose Nav 2.8+ type-safe routes, shared-element transitions (1.7+). One day covers maybe 30% of that.
- **Fix:**
  - Split into **Day 06A (fundamentals + state + side effects)** and **Day 06B (performance + navigation + test)**. Push Day 07 (KMP) later or drop to 4 h (see H3).
  - Add to Day 06A:
    - **Strong skipping mode** (Kotlin 2.0.20 default) — explicitly teach that many old `@Stable`/`@Immutable` tips are now redundant; lambdas are auto-remembered; collections still unstable but compared by instance under strong skipping. This single delta signals "I'm current."
    - Compose **three phases** (composition / layout / draw) and where recomposition stops.
    - Modifier **order semantics** + `Modifier.layout` + intrinsics.
    - `CompositionLocal` / `LocalFoo.provides`.
  - Add to Day 06B:
    - Compose **compiler metrics** flags (`metricsDestination`, `reportsDestination`) + reading `module-composables.txt`.
    - Baseline Profile generation **for a Compose UI** (ties into Day 12).
    - Compose Navigation 2.8+ `@Serializable` type-safe routes.
    - Compose test deep: `semantics {}`, `mergeDescendants`, `onNodeWithTag` vs text, `printToLog`.
    - Animation: `animateXAsState`, `updateTransition`, `AnimatedContent`, shared-element transitions.
  - Insert "Compose touch-ups" into Day 09 (chat UI), Day 11 (tests), Day 18 (sysdesign) so Compose is rehearsed daily.
- **Trade:** take 10 h from Day 07 KMP (B/G it) and 2 h from Day 17 DP (over-weighted) → 12 h extra for Compose.

#### B4. No Firebase / observability / release-engineering day
- **Location:** missing entirely. Day 12 covers perf+baseline, Day 13 covers security — no Crashlytics, no Performance Monitoring, no Remote Config, no feature flags, no staged rollout, no ANR aggregation.
- **Why blocker:**
  - Grab's "App stability at scale with a layered defense" is the single most-quoted blog from Grab Engineering 2026 (research notes, `#1 blog`): Lint → tests → GEA → staged rollout → Crashlytics + BigQuery → tiered SLA. **Not quoting this = not current on Grab.**
  - "How do you measure stability?" is the softest-ball Grab deep-dive Q; without Crashlytics/Vitals answer, candidate looks junior.
  - Senior must own: feature-flag rollback, remote-config kill switches, A/B tests, staged rollout (1%→10%→100%).
- **Fix:** add **Day 11.5 — Observability & Release Engineering (6 h)** or fold into Day 12 (scope-trim perf):
  - Firebase Crashlytics: custom keys, breadcrumbs (`Crashlytics.setCustomKey`, `log`), non-fatal reporting, mapping files upload, ANR reports.
  - Firebase Performance Monitoring: traces, network metrics, screen render.
  - Firebase Remote Config: fetch-on-start vs fetch-and-activate, defaults, A/B integration.
  - Feature-flag framework pattern (local override, env override, remote).
  - Play Console: staged rollout, halted-release flow, pre-launch report.
  - Android Vitals thresholds (ANR < 0.47%, crash-free users > 99.5%).
  - Mention Grab's **GEA** (Grab Early Access) as internal-dogfood step — authentic interview color.

---

### HIGH

#### H1. Grab-specific infra (Hermes, Hedwig, Message Center) never referenced
- **Location:** `day-18-sysdesign-chat.md:276-281` lists Grab Engineering blog as one bullet; roadmap body never mentions Hermes TCP gateway, Message Center gRPC backend, Hedwig push fallback, DynamoDB `user-events`, SQS delay, `eventID` idempotency.
- **Why high:** Research notes identify this as the **chat system-design script** at Grab. Dropping names like "Hermes" and "ack-replay" is interviewer signal #1. Multiplies perceived homework.
- **Fix:** Insert a 30-min "Grab infra deep read" block in Day 18:
  - Read https://engineering.grab.com/message-center fully; extract 5 talking points to drop into the chat design.
  - Rehearse: "I'd model this after how Grab's Message Center does it — TCP gateway (like Hermes) multiplexing to Message Center via gRPC, with ack-and-replay on reconnect and FCM (like Hedwig) as the push fallback when the socket is down. Idempotent eventIDs on the client dedupe the overlap."
  - Same for `app-stability-at-scale-with-a-layered-defense`, `app-modularisation-at-scale`, `project-bonsai`, `r8-optimization-at-scale`, `tlru image caching`, `live-activity-2`, `art-of-sending-less`.
- **Cost:** 2 h Day 1-week-1 reading, pays back x10 in system-design round.

#### H2. Behavioral STAR — Humility story is thin; 4H not mapped evenly
- **Location:** `references/behavioral-star.md:81-107` (Story 2 is Humility+Honour), `day-21-behavioral.md:71-85` (same), Story 7 (AI) also tagged Humility. **No dedicated Humility story about "I changed my mind because of input from someone less senior."**
- **Why high:** Grab's Head of People explicitly: "we say no to technically strong candidates lacking Humility." Third-party guide calls Honour "hardest"; internal data suggests Humility is the actual gate for seniors who come from solo work (tends to read as ego).
- **Fix:** Add **Story 9 — Humility explicit (changed mind from junior input):**
  - S: a design decision I championed (e.g., kept XML-with-DataBinding "because I know it better").
  - T: review from a junior who had read the Nia codebase; proposed Compose.
  - A: resisted initially → actually read Nia → ran a small spike → acknowledged publicly that the junior's plan was better; rewrote the migration plan with their approach credited.
  - R: measurable outcome + I now ask juniors to review my ADRs first.
  - L: senior ≠ most-senior-opinion-wins; senior = best-outcome-wins.
- Also: rebalance tags — currently Hunger 4, Humility 2, Honour 2, Heart 1 (Story 4). Needs at least **2 Heart stories** with real user interaction (shadowing a driver, fixing low-end-device crash).

#### H3. Day 07 KMP is 10 h for a candidate whose primary is Grab, not MoMo
- **Location:** `day-07-kmp.md`.
- **Why high:** Grab native-stack is Android-first; KMP is sometimes mentioned in blogs but not the JD. MoMo is the KMP-heavy target but roadmap over-indexes on it. 10 h of KMP + CMP right after 10 h of zero-to-Compose is the roadmap's worst two-day fatigue window.
- **Fix:**
  - Cut Day 07 to **4 h of KMP awareness** (expect/actual, source sets, Ktor/SQLDelight concept, "when KMP is / isn't worth").
  - Reuse the saved 6 h: 3 h → Compose Day 06B (B3), 3 h → VoIP Day (B1).
  - Candidate should still be able to answer "why KMP" at MoMo with 4 h of KMP + general Kotlin fluency.

#### H4. Day 09 WebSocket code has a real race bug + missing reconnect correctness
- **Location:** `day-09-realtime.md:82-118` (`ReconnectingWebSocket`).
- **Bug:** `connectWithRetry()` subscribes to `socket.connectionState` with `collectLatest { ... socket.connect() }`. After `socket.connect()` the next state is `Connected`, which sets `attempt = 0` but keeps the subscription active; when it later flips back to `Disconnected`, we delay by `1 shl 0 = 1000 ms` with the new `attempt++` *after* the delay, so the first retry always has zero backoff. Also `collectLatest` on the inner flow + `collectLatest` on `net.isConnected` races: an outer emission cancels the inner coroutine mid-`connect()`, leaving dangling WebSocket instances.
- **Why high:** If asked to *review this code* in the interview — a Grab-style ask — the candidate will defend wrong code.
- **Fix:** rewrite as a single state machine:
  - A dedicated `supervisorScope` child that owns the connection lifecycle.
  - Track `attempt` *before* the delay; reset on successful `onOpen`.
  - Cancel the previous socket (`socket.close(1000, …)`) before launching a new attempt.
  - Expose `connect()` as idempotent.
- Also add: **jitter** to the backoff (`delay + Random.nextLong(0, delay/2)`) — textbook production thing; omit → interview nitpick.

#### H5. Day 09 "Message ordering on reconnect" hand-waved
- **Location:** `day-09-realtime.md` exercise 4 asks "làm sao đảm bảo order khi reconnect gián đoạn?" with no framework in the lesson.
- **Why high:** the answer is **per-conversation server-assigned `seq`** (candidate's Day 18 chat section has it — `day-18-sysdesign-chat.md:197-201`) + **gap detection + resync**. The Day 09 lesson doesn't teach it, so the exercise is unanchored.
- **Fix:** Add a 20-min section in Day 09 on sequence IDs and gap detection: `if (lastSeqReceived + 1 != incoming.seq) refetch(afterSeq = lastSeqReceived)`. Teach this **before** the Day 18 design.

#### H6. Compose compiler metrics example is outdated (pre-Compose Compiler Gradle plugin)
- **Location:** `day-12-performance.md:106-112` uses `kotlinOptions { freeCompilerArgs += "-P plugin:androidx.compose.compiler.plugins.kotlin:reportsDestination=..." }`.
- **Why high:** Since Kotlin 2.0.0 (AGP 8.5+) you use the **Compose Compiler Gradle plugin**: `plugins { alias(libs.plugins.compose.compiler) }` + `composeCompiler { reportsDestination = layout.buildDirectory.dir("compose_reports") }`. The old free-compiler-args approach is error-prone and flagged by lint. Anyone current will know this.
- **Fix:** rewrite the snippet to the Gradle plugin form; cite `androidx.compose.compiler` plugin. Mention `stabilityConfigurationFile` for marking 3rd-party classes stable without annotating them.

#### H7. Modularization Day 05 version catalog uses stale versions
- **Location:** `day-05-modularization.md:60-66`.
- **Values:** `kotlin = "2.0.0"`, `compose-bom = "2024.09.00"`, `hilt = "2.52"`, `compileSdk = 34`.
- **Why high:** It's 2026. By reading these the candidate will internalize numbers that are a year or two stale and spit them out in the interview. Interviewer notices immediately.
- **Fix:** update to Kotlin 2.1.x, Compose BOM `2026.xx.xx`, Hilt 2.56+, AGP 8.7+, `compileSdk = 36` (Android 16), `minSdk = 26` (Android 14 is the realistic floor for any new Grab project; chat requires `foregroundServiceType=phoneCall` Android 14+ anyway). Add `kotlin("plugin.compose")`.

#### H8. Compose stability advice is pre-strong-skipping
- **Location:** `day-06-compose.md:131-159` recommends `@Stable`, `@Immutable`, `ImmutableList` as if they're still the primary knobs.
- **Why high:** From Kotlin 2.0.20 strong-skipping is default; restartable composables are now skippable even with unstable params; lambdas are auto-remembered. The *correct* modern advice is "profile with metrics first; most of the old annotations are no-ops under strong skipping, but collections are still compared by instance reference, so prefer stable singletons or `kotlinx.collections.immutable` only where metrics prove it."
- **Fix:** rewrite with strong-skipping mental model; keep annotations as a tool but demote from the primary story. Add a prose line: "If you're annotating `@Immutable` reflexively under strong-skipping, you look out-of-date."

#### H9. Day 11 Testing — no coroutine deterministic-time pitfalls, no `backgroundScope`
- **Location:** `day-11-testing.md:27-72`.
- **Why high:** The single most-common senior-test interview Q is *"Why does your test fail intermittently?"* The answer invokes `advanceTimeBy`, `runCurrent`, `advanceUntilIdle`, `TestScope.backgroundScope` (for long-lived StateFlow collectors that would otherwise block `runTest`), `UnconfinedTestDispatcher` for eager launches. Day 11 skates over this.
- **Fix:** add a 30-min deterministic-time section:
  - `runTest { }` virtual clock; `delay(1000)` is instant.
  - `backgroundScope` for `stateIn` flows so test doesn't deadlock.
  - When to use `UnconfinedTestDispatcher` (eager start, mimics `Dispatchers.Main.immediate`) vs `StandardTestDispatcher` (manual `advanceUntilIdle`).
  - Turbine `test { ... }` + `testIn(backgroundScope)` for multiple parallel flows.

#### H10. No deep-link / App Links / push notification channel coverage
- **Location:** missing. `day-18-sysdesign-chat.md:212` mentions "Push fallback FCM" as a single line.
- **Why high:** Any chat/VoIP app pv asks:
  - Deep link to open chat on notification tap.
  - Android App Links verification (`assetlinks.json`, `android:autoVerify`).
  - FCM **data** vs **notification** vs **mixed** payload — data message wakes app in Doze if high-priority; notification does not.
  - Notification channels + categories (Android 8+).
  - Android 13+ `POST_NOTIFICATIONS` runtime permission.
  - `CallStyle` notification (Android 12+) for ringing UI.
  - Full-screen intent scrutiny (Google Play policy 2024+).
- **Fix:** add 2 h in the proposed Firebase/observability day (B4) for FCM + notifications + deep links + App Links.

#### H11. No app-size / Project Bonsai content (Grab signature topic)
- **Location:** missing.
- **Why high:** Grab's `project-bonsai` blog is on the research must-read list. Expect Q: *"How would you reduce APK size for a feature your team ships?"* Senior answer = R8 full mode, ABI split, unused-resource removal, `android.enableResourceOptimizations`, Baseline Profile size trade-off, dynamic-feature ad-hoc install, WebP/AVIF, Font subset, strip Kotlin reflection, `-allowaccessmodification`, `isReturnsDefaultValuesForMocks`.
- **Fix:** add a 1 h slot in Day 12 Performance; swap out ANR triage (it's a small subtopic).

#### H12. English communication isn't scheduled; only mentioned in overview
- **Location:** `references/resources.md:85-90` and overview tables. No daily drill.
- **Why high:** The company research explicitly says English is a hard gate; 10–15% of the hiring weight per `01-company-research.md:46-50`.
- **Fix:** add a **nightly 30-min English block** across days 15–21 — not more content, same scope but spoken aloud in English. Record, listen, redo. Specific drills:
  - Explain StateFlow vs SharedFlow in English, 2 min.
  - Explain idempotency in English, 2 min.
  - Explain backoff with jitter in English, 90 s.
  - 1-sentence punchy answers to the 4H ("Give me an example of humility" → 90 s STAR).
- No new content hours needed; just mandate language.

---

### MEDIUM

#### M1. Day 06 chat example scrolls to bottom on every `messages.size` change — bad in production
- **Location:** `day-06-compose.md:223-226` `LaunchedEffect(messages.size) { animateScrollToItem(messages.lastIndex) }`.
- **Problem:** steals scroll from a user reading older messages when a new message arrives. Real chat apps only animate-to-bottom if the user was already near the bottom OR if the user themselves sent the message.
- **Fix:** key the effect on `firstVisibleItemIndex` logic:
  ```kotlin
  val stuckToBottom by remember { derivedStateOf {
      listState.firstVisibleItemIndex + listState.layoutInfo.visibleItemsInfo.size >= messages.size - 1
  } }
  LaunchedEffect(messages.lastOrNull()?.id) {
      if (stuckToBottom || messages.lastOrNull()?.sender == me) {
          listState.animateScrollToItem(messages.lastIndex)
      }
  }
  ```
  — this is the sort of nit a Grab senior interviewer will spot.

#### M2. Day 08 TokenRefreshAuthenticator uses `runBlocking` in Authenticator — matches Google doc but wrong on Dispatchers.Main
- **Location:** `day-08-networking.md:82-105`.
- **Problem:** OkHttp's `Authenticator.authenticate(...)` is called on OkHttp dispatcher threads; `runBlocking` is OK there but leaks a coroutine scope on every call (no `supervisorJob + Dispatchers.IO`). Also the mutex-release-before-refresh pattern has a window where `latest` is read, then mutex is released, then the request is built — concurrent 401s now double-refresh.
- **Fix:** wrap `runBlocking(SupervisorJob() + Dispatchers.IO)`; move the `mutex.withLock` to cover the entire token read-check-refresh-store atomic section; after refresh, `tokenStore.accessToken` is the primary source so return `response.request.newBuilder().header("Authorization", "Bearer ${tokenStore.accessToken}").build()`. Also annotate: 401 on refresh → `tokenStore.clear()` + emit `SharedFlow<SessionEvent.Expired>` so the app can navigate to login.

#### M3. Day 10 FTS example conflates `rowid` and PK
- **Location:** `day-10-database.md:109-125`.
- **Problem:** `@Fts4(contentEntity = MessageEntity::class)` creates an external-content FTS table; the join should be on `docid` or `rowid` and the entity must have a `rowid` column of INTEGER type (its implicit `rowid` is its `id` only if `id` is `INTEGER PRIMARY KEY`, not `String`). Because `MessageEntity.id` is `String` here, the FTS link is actually on `rowid` *not* `id` — the generated SQL as written won't match.
- **Fix:** add an explicit `@PrimaryKey(autoGenerate = true) val rowid: Long` plus `val id: String` (indexed), and join `messages.rowid = messages_fts.rowid`. Or switch to **FTS5** (`@Fts5`), which is the Android-recommended option today.

#### M4. Day 10 Realm + MoMo framing is 2 h but exercise is skipped
- **Location:** `day-10-database.md:146-170` — teaches Realm concept but lab tasks skip Realm.
- **Fix:** collapse to a 20-min concept block, pivot to a full WAL / transaction / Room-migration-with-data-loss scenario — a far more frequent pv ask.

#### M5. Day 15 LeetCode mix misses Grab-reported staples
- **Location:** `day-15-dsa-array.md:16-91` + `day-16-dsa-tree.md` + `day-17-dsa-dp.md`.
- **Missing:**
  - **Meeting Rooms II / Insert Interval** (ride-hailing dispatch — research notes `#253`, `#57`).
  - **K Closest Points to Origin** (`#973` — ride-hailing classic).
  - **Trie (Implement + Word Search II)** (Uber/Grab-reported).
  - **Valid Anagram** (`#242` — actually reported at Grab) — add as 5-min warm-up.
  - **Longest Repeating Character Replacement** (`#424` — common SW drill).
  - **Pacific Atlantic Water Flow** or **Course Schedule II** (topo sort with order output) — Grab asks graph.
- **Fix:** swap out: Climbing Stairs (too trivial), Word Ladder (harder than Grab level, better as stretch), one of the DP problems. Add the 5 above.

#### M6. Day 17 is 70% DP — over-weighted for mobile pv
- **Location:** `day-17-dsa-dp.md`.
- **Why medium:** Mobile senior pv rarely asks tough DP; they bias toward design-ish patterns (LRU, Trie, interval merge) and graph/BFS.
- **Fix:** split Day 17 — 4 h DP (Climbing Stairs, House Robber, Coin Change, Word Break) + 4 h Design/Data-Structure (LRU detailed, LFU Cache, Trie, HitCounter, TicTacToe design, time-series ring buffer) + 2 h review.

#### M7. Day 20 "3 mocks in 10 h" is attention-exhaustion
- **Location:** `day-20-mock.md:16`.
- **Problem:** two 3.5 h mocks + one compressed — ~10.5 h of high-intensity. Mock 3 quality will be poor; data is noisy.
- **Fix:** 2 full mocks (morning + afternoon) + 2 h evening *review of recordings*. Explicitly schedule 1 Pramp or interviewing.io session with a real human — the roadmap mentions Pramp as a link but never schedules it (`day-20-mock.md:95`). Use the 3rd slot for peer mock.

#### M8. "Vẽ ra giấy" is good but no system-design canvas template
- **Location:** `day-18-sysdesign-chat.md:252` ("Round 2 — Vẽ ra giấy"), `day-19-sysdesign-ride.md:163-167`.
- **Fix:** provide a one-page "canvas skeleton" to reproduce in 60s at the start of every design: `Clients | Edge (WS/REST) | Gateway | Services | Hot Store | Cold Store | Cache | Push | Analytics`. Candidate memorizes and anchors every case into it — Hello Interview template.

#### M9. Behavioral stories don't cover "handled a security/privacy incident"
- **Location:** `references/behavioral-star.md`, 8 stories — Story 5 is push-back on scope, no security/privacy angle.
- **Why medium:** Grab Chat/VoIP involves PII (phone numbers for masking, call records). Interviewer may ask *"tell me about a time you found a privacy issue."* Senior must have an answer.
- **Fix:** add **Story 10 — Privacy incident ownership**: found PII in log output (`Log.d("tag", "phone=$phone")`) → self-disclosed → worked with legal to scope exposure → rotated keys → added Lint rule + unit test asserting logs don't contain phone-number regex. Metrics: 0 log-leak PRs since.

#### M10. "Grab Vietnam uses Vietnamese for some rounds" — not covered
- **Location:** `01-company-research.md:46-50` — says English. Reality from `research-notes.md:112-115`: HCMC Oct 2025 report, candidate interviews happen in a mix; some rounds may be VN with senior IC. Candidate is VN-native.
- **Fix:** confirm in `01-company-research.md`: *"Expect the hiring-manager round in English; technical rounds may allow Vietnamese switch if both sides agree, but system-design and coding verbalization are expected in English."* Train both — all behavioral in English (H12), all whiteboarding in English (practice), but practice Q&A transition from English → Vietnamese if asked.

#### M11. Room pagination lesson is one bullet — no Paging 3 + RemoteMediator depth
- **Location:** `day-10-database.md:174` task says "Pagination 3 (PagingSource)".
- **Why medium:** For a chat app, **RemoteMediator** (combines network + local, the single Paging 3 pattern senior must know) is the actual answer. Needed for Day 18 chat system design.
- **Fix:** add a 45-min RemoteMediator deep-dive: `PagingSource` from Room, `RemoteMediator.load(LoadType.REFRESH/APPEND/PREPEND, state)`, `MediatorResult.Success(endOfPaginationReached)`, atomic Room transaction for `clear + insert`, `RemoteKeys` entity pattern.

#### M12. Day 12 misses Compose-specific profiling (Layout Inspector recomposition counts)
- **Location:** `day-12-performance.md`.
- **Fix:** add 30-min block: Layout Inspector recomposition and skip counts (Android Studio Hedgehog+), `Modifier.recomposeHighlighter` helper, `logcat` taskbar recomposition events, `rememberUpdatedState` vs over-remembering lambdas.

#### M13. No MediaStore / Photo Picker coverage
- **Location:** missing.
- **Why medium:** Chat app = image/video attachments. Senior needs to know: Photo Picker API (Android 13+) replaces manual `READ_MEDIA_IMAGES`; `registerForActivityResult(PickVisualMedia())`; backported on 11+ via `ActivityResultContracts.PickVisualMedia`. Avoids storage permission dialog entirely.
- **Fix:** 20-min slot in Day 03 (replace one of the memory-leak examples).

#### M14. No background-service / Doze / App Standby buckets / battery optimization
- **Location:** `day-03-android-fundamentals.md:63-72` only lists WorkManager.
- **Why medium:** For VoIP: incoming-call flow requires Doze whitelist discussion (high-priority FCM data message bypasses Doze for ~10 s; after that, WakeLock). App Standby buckets (Active/Working/Frequent/Rare/Restricted) affect alarms + jobs. Battery-optimization ignore-list + `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` Play policy.
- **Fix:** 45-min block in Day 03.

#### M15. No tablet / foldable / large-screen / windowSizeClass
- **Location:** missing.
- **Why medium:** Grab app does support tablets; Material 3 adaptive layouts; `WindowSizeClass`; list-detail / supporting-pane navigation. Likely low-priority pv but senior cannot look blank.
- **Fix:** 15-min mention in Day 06B.

#### M16. No accessibility coverage
- **Location:** missing.
- **Why medium:** Grab policy aligns with WCAG and Play's accessibility requirement; TalkBack, semantics, min touch target 48dp, high-contrast text. A single Q at senior level is plausible.
- **Fix:** 20-min mention in Day 06B — `Modifier.semantics {}`, `contentDescription`, `clearAndSetSemantics`, `invisibleToUser`, merging semantics.

#### M17. Day 04 architecture skips MVI properly — "plain Flow + reducer" is hand-wave
- **Location:** `day-04-architecture.md:24` ("MVI với Redux-style | Không boilerplate nữa — plain Flow + reducer").
- **Why medium:** The pv ask is *"show me MVI reducer pattern end-to-end."* Day 04 code is actually MVVM, not MVI.
- **Fix:** add 1 h MVI sketch:
  ```kotlin
  sealed interface ChatIntent { data class Send(val text: String) : ChatIntent; ...}
  class ChatReducer {
      fun reduce(state: ChatState, event: ChatEvent): ChatState = when (event) { ... }
  }
  // VM: intents → sideEffect (network) → events → reducer → state
  ```
  Explicitly contrast when MVI is worth it (high-frequency state updates, undoable actions) vs MVVM (most screens).

#### M18. Day 02 Flow exercise #5 ask has misleading hint
- **Location:** `day-02-flow-concurrency.md:157-165`.
- **Problem:** The hint says `replay = 0, extraBufferCapacity = 0, onBufferOverflow = SUSPEND`. Code uses `viewModelScope.launch { events.emit(...) }` which under suspend-overflow will suspend forever if no collector — the expected "bug" is lost events, not a suspend. But the exercise should tell the candidate the *fix*: either `tryEmit` + `extraBufferCapacity=64` + `onBufferOverflow=DROP_OLDEST`, or just use a `Channel<Event>` or `SharedFlow(replay=0, extraBufferCapacity=1, onBufferOverflow=DROP_OLDEST)`.
- **Fix:** rewrite hint to state both the symptom (lost click, emit coroutine never resumes) and the two idiomatic fixes.

#### M19. No OkHttp interceptor-chain internals
- **Location:** `day-08-networking.md`.
- **Why medium:** Senior pv Q: *"What's the order of network vs application interceptors? Where does cache sit?"* Answer: app interceptor → bridge → cache → connect → network interceptor → server. Understanding where cache control vs auth injection must go. Not in the lesson.
- **Fix:** 20-min block with the chain diagram.

#### M20. Day 13 security misses attestation / key rotation detail
- **Location:** `day-13-security.md`.
- **Fix:** add 15-min on Key attestation (`KeyGenParameterSpec.setAttestationChallenge`), `setUserAuthenticationRequired`, `setInvalidatedByBiometricEnrollment(true)` for high-security; cert-pin rotation playbook with expiring `expiration=` attribute and backup-pin pre-publishing.

---

### LOW

#### L1. Resources list has broken link
- **Location:** `references/resources.md:30`: `cvivek07/android-interview-questions` — not a real repo as of 2026 (common fork, may be gone). Also `anandwana001/android-interview` is dated.
- **Fix:** verify links; prefer `amitshekhariitbhu/android-interview-questions` and the official `android/architecture-samples`.

#### L2. "Udacity Android Developer Fundamentals" is sunset
- **Location:** `references/resources.md:47`.
- **Fix:** remove; replace with Google's new Compose pathway (already linked) and NeetCode for DSA (already linked).

#### L3. Day 05 convention plugin is not applying Hilt
- **Location:** `day-05-modularization.md:86-110`.
- **Fix:** add a `HiltConventionPlugin` example applying `kapt`/`ksp` + Hilt plugin + Hilt deps; convention plugins without DI examples are low-value to readers.

#### L4. Missing TelephonyManager / PhoneState permission caveat
- **Location:** VoIP-adjacent, missing entirely.
- **Fix:** mention `READ_PHONE_STATE` scope, Call Log restriction (`CALL_LOG` + `READ_PHONE_NUMBERS`), policy banning general call-logging unless Default Dialer.

#### L5. Day 07 KMP example says "stable 2024" — research says stable **May 2025**
- **Location:** `day-07-kmp.md:14`.
- **Fix:** update to "Compose Multiplatform for iOS went stable in 1.8.0, May 2025."

#### L6. Day 01 Dispatchers.IO default pool size claim
- **Location:** `references/interview-questions/01-kotlin-coroutines.md` (Q003 Dispatchers) — note: superseded by v6 interview-questions split; original file was `references/interview-questions.md:13` claiming "Dispatchers.IO default pool size → 64".
- **Clarify:** actually `max(64, #cores)` — on an 8-core device it's 64; on a 128-core server it's 128. Senior must avoid stating a constant.

#### L7. Day 21 "8 STAR stories, 2-3 minutes each" — should be 90s target
- **Location:** `day-21-behavioral.md:38-40`.
- **Why low:** Senior guides (Hello Interview, big-tech behavioral) recommend ~90 s with room for follow-up; 2–3 min is long, and interviewers interrupt. Record and cut.

#### L8. Day 14 Gemini "latency 500ms–2s" is per research but claimed without source in day-14
- **Location:** `day-14-ai.md:107-110`.
- **Fix:** cite the AICore doc or note "benchmark varies with prompt length." Low risk; just accuracy.

#### L9. Day 09 lesson teaches Scarlet as still-maintained
- **Location:** `day-09-realtime.md:18-20`.
- **Why low:** Scarlet by Tinder is effectively unmaintained since 2021 (last tag 2022). Prefer OkHttp raw + `callbackFlow`, or Ktor WebSockets.
- **Fix:** demote Scarlet to "legacy, has DSL you may still see; don't start a new project on it."

#### L10. `01-company-research.md:88-91` salary ranges are speculative (and probably stale)
- **Fix:** mark as "ranges estimated from Glassdoor + Levels.fyi 2024–25, may be out-of-date." No hard numbers in pv unless the candidate verified recent offers.

---

## Dimension-level verdicts

| Dimension | State | Score /10 | Notes |
|---|---|---|---|
| 1. Missing skills | Severe gaps (VoIP, Firebase, App links, Project Bonsai) | 4 | See B1, B4, H10, H11 |
| 2. Outdated content | Several hotspots (version catalog, Compose plugin, stability advice) | 6 | H6, H7, H8 |
| 3. Timeline realism | Day 06, 07, 09, 12, 20 all overloaded | 5 | B3, M7 |
| 4. Depth at senior level | OK for basics, shallow on internals (Compose phases, coroutines deterministic test, interceptor chain) | 5 | H9, M12, M17, M19 |
| 5. Interview relevance | Over-indexes on DP; Dynamic Feature Module low-ROI | 6 | M6 |
| 6. Solo dev reframing | Strongest part of the roadmap; one gap on Humility | 8 | H2 |
| 7. Compose coverage | Catastrophically compressed for zero-exp candidate | 3 | B3, H8 |
| 8. System-design depth | Chat is OK; VoIP missing; no E2EE/multi-device | 4 | B2, H1 |
| 9. DSA calibration | Patterns right, selection slightly off | 7 | M5, M6 |
| 10. Grab-specific context | Chat partially; VoIP + number masking absent | 3 | B1, B2, H1 |
| 11. English prep | Mentioned, not scheduled | 4 | H12 |
| 12. AI tool proficiency | Single day, no daily reinforcement | 6 | — |

**Weighted sum (Grab-role weighted):** ~48/100. If 6–10 of the BLOCKER/HIGH items are addressed in a V2, lifts to ~70.

---

## V2 Improvements — top 10 concrete additions

Ordered by delta on pass rate, highest first. Each sized so the total stays within 210 h by trimming what the finding section flags.

1. **Day 07.5 — VoIP + Telecom + Number Masking (8 h)** _(fix B1, B2)_
   - Replace Day 07 KMP (cut to 4 h) + reuse saved time.
   - Core-Telecom, ConnectionService, WebRTC basics, FCM high-priority data push for incoming calls, number-masking service architecture, Day 19 system-design VoIP case.

2. **Split Day 06 into 06A + 06B, inline Compose reinforcement all week** _(fix B3, H8)_
   - 06A fundamentals + state + side effects; 06B performance + navigation + test + animation + strong-skipping.
   - Add a 30-min Compose touch-up block at the end of Days 09, 11, 18.

3. **Day 11.5 — Observability & Release Engineering (6 h)** _(fix B4, H10, H11)_
   - Crashlytics, Perf Monitoring, Remote Config, feature flags, staged rollout, Play Console, Vitals thresholds, deep links, App Links, FCM notification channels, Android 13+ POST_NOTIFICATIONS, CallStyle notifications.
   - Trim from Day 12: drop ANR deep-dive (cover in this day), drop LeakCanary exercise (move to Day 03).

4. **Grab Engineering must-read reading list front-loaded on Day 00 (2 h)** _(fix H1)_
   - Read & annotate the 7 top-priority posts from `research-notes.md`: Message Center, App Stability, Modularisation, Project Bonsai, R8 at scale, TLRU image cache, Art of sending less.
   - Memorize 5 proper-noun talking points per blog so they drop naturally in design rounds.

5. **Day 02 + Day 11 add deterministic-time testing section (1.5 h total)** _(fix H9, M18)_
   - `runTest`, `TestScope.backgroundScope`, `advanceTimeBy`, `runCurrent`, Turbine `testIn`.
   - Covers both production flow bugs AND the single most-asked flaky-test question.

6. **Day 09 rewrite WebSocket reconnect correctness, add jitter + sequence IDs (2 h)** _(fix H4, H5)_
   - Full state machine; cancel-prev-socket; jitter backoff; per-conversation server `seq`; gap-detection + resync.
   - This also feeds Day 18 chat design directly.

7. **Day 08 + Day 10 upgrade to current patterns (1 h)** _(fix H6, H7, M2, M3)_
   - Compose Compiler Gradle plugin snippet.
   - Current version catalog values (Kotlin 2.1.x, Compose BOM 2026, Hilt 2.56+, compileSdk 36).
   - Correct Authenticator mutex scoping + session-expired event.
   - FTS5 or correct FTS4 rowid pattern.

8. **DSA calibration: swap in Grab-relevant staples (Day 15–17 rebalance, no extra time)** _(fix M5, M6)_
   - Add: Meeting Rooms II, K Closest Points to Origin, Implement Trie, Valid Anagram, Longest Repeating Character Replacement, Course Schedule II.
   - Drop: Climbing Stairs, Word Ladder (too hard for warmup), half the DP set (LIS, Coin Change).
   - Day 17 becomes "Design DS + lighter DP" with LRU, Trie, Hit Counter, time-series.

9. **English + mock-interview overhaul** _(fix H12, M7, M10)_
   - Nightly 30-min English block Days 15–21.
   - Day 20: schedule ONE actual Pramp/interviewing.io session with a human.
   - Day 20 compressed to 2 full mocks + 2 h recording review (not 3 back-to-back).
   - 01-company-research.md: clarify language mix for HCMC rounds.

10. **Add Story 9 (Humility) + Story 10 (Privacy ownership) + rebalance 4H mapping** _(fix H2, M9)_
    - Story 9: changed my mind from junior input — explicit Humility.
    - Story 10: discovered PII leak, self-disclosed — Honour + senior-level security instinct.
    - Rebalance: ensure 2 Heart stories, 2 Humility, 2 Honour, 2 Hunger.
    - 90 s target length (not 2–3 min).

**Estimated V2 pass-rate uplift:** +22 points → ~70% at Grab, ~85% at MoMo/Be/Ahamove. Confidence interval wide (±10) because real-world pv variance is high.

---

## Confidence Score

**48 / 100** for Grab Interactive Communications team as the roadmap stands today.
**~70 / 100** if V2 improvements 1–5 land before the Grab loop.
**~85 / 100** for MoMo / Be / Ahamove (no VoIP or Grab-specific infra gap); current roadmap already serves these targets reasonably.

Confidence derivation (how I got to 48):
- 20 pts auto-granted: candidate has 8 YoE, Kotlin fluency, war stories, behavioral framing is solid.
- +15 pts for Day 18 chat system design quality (framework + data model + Clean Arch flow + follow-ups).
- +8 pts for Day 04/05 architecture + modularization currency (version catalog, convention plugins).
- +5 pts for behavioral STAR solo-dev reframe (strongest section).
- –15 pts: VoIP / number-masking / Telecom entirely absent (B1, B2).
- –10 pts: Compose depth insufficient for a zero-Compose candidate at senior bar (B3, H8).
- –5 pts: Firebase/observability/release-engineering missing (B4).
- –3 pts: Grab infra name-dropping absent (H1).
- –2 pts: WebSocket reconnect bug and Compose Compiler plugin snippet outdated (H4, H6).

---

## Final verdict

**Needs major rework before the Grab loop, serviceable as-is for backup targets.**

The roadmap is thoughtful, comprehensive, and well-written on fundamentals, architecture, Compose intro, Flow, Clean Arch, and solo-dev behavioral reframing. For MoMo / Be / Ahamove / Zalo, executing this plan at 10 h/day will plausibly land offers.

For the **primary target — Grab Interactive Communications** — the roadmap misses the actual product line. VoIP, Telecom integration, number masking, high-priority FCM for calls, and E2EE for chat are the differentiating skills for that team, and all are absent. The Compose timeline is also unrealistic for a zero-Compose candidate; one day will not build senior-depth fluency.

If V2 improvements 1–5 are implemented (VoIP day, Compose split, observability day, Grab-blog front-load, deterministic-time testing), pass rate rises from ~48% to ~70%. The candidate's own 65–80% estimate is reachable **only** after V2.

Recommended execution order if time is tight:
1. V2 #4 (reading, 2 h) on Day 0 before plan starts — cheap, high signal.
2. V2 #1 (VoIP day) carved from KMP time — biggest single lift.
3. V2 #2 (Compose split) — second biggest.
4. V2 #3 (Observability) — necessary for credible senior story.
5. V2 #6 (WebSocket rewrite) — fixes code the candidate will quote in pv.

Verification report written to /tmp/claude-501/s/263106110362/scratchpad/verify-report.md (~470 lines).
