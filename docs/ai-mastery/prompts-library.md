# Prompts Library — Android Dev với AI

> **Dùng thế nào:** Copy prompt, thay `{placeholder}`, dán vào Claude Code/Cursor/Copilot. Mỗi prompt đã test real-world, có `## Expected output`.

Phân loại:
- [Code generation](#code-generation) (8 prompts)
- [Testing](#testing) (5 prompts)
- [Refactoring](#refactoring) (6 prompts)
- [Debug](#debug) (5 prompts)
- [Architecture](#architecture) (4 prompts)
- [Performance](#performance) (4 prompts)
- [Review](#review) (4 prompts)
- [Documentation](#documentation) (4 prompts)

---

## Code generation

### 1. Generate ViewModel + UiState + Test
```
Generate `{Feature}ViewModel` for feature `{feature}`:
- Expose `StateFlow<{Feature}UiState>` where UiState is sealed interface 
  (Loading, Success(data: {DataType}), Error(messageRes: Int))
- Inject `{Feature}Repository` via Hilt
- Expose `fun refresh()`, `fun on{Action}({params})` that launch on viewModelScope
- Include `{Feature}ViewModelTest` using Turbine + MockK + StandardTestDispatcher
- Test happy path + 1 error path
Follow project conventions in CLAUDE.md.
```
**Expected output:** 2 files (ViewModel + Test), ~80 lines each, compile-ready.

### 2. Compose screen with Material 3
```
Create `{Screen}Screen` Composable in `{module}/ui/{feature}/`:
- Scaffold with TopAppBar titled "{Title}" (Material 3 color scheme)
- Content varies by UiState (Loading = CircularProgressIndicator centered, 
  Success = LazyColumn of {Item}Card, Error = Text + Retry Button)
- Pull-to-refresh with `PullToRefreshContainer`
- Preview @PreviewParameter for 3 states (Loading, Success with sample, Error)
- Use `collectAsStateWithLifecycle` for StateFlow
- Separate `{Screen}ScreenHost(vm: {Screen}ViewModel = hiltViewModel())` wrapper
- NO Material 2 imports (androidx.compose.material.*)
```

### 3. Repository + DataSource
```
Create `{Feature}Repository` in `data/{feature}/`:
- Constructor inject `{Feature}RemoteDataSource` and `{Feature}LocalDataSource`
- `suspend fun get{Entity}(id: String): Result<{Entity}>` — cache-first, fallback remote, update cache
- `fun observe{Entities}(): Flow<List<{Entity}>>` — hot stream from Room, emit on change
- `suspend fun sync(): Result<Unit>` — fetch remote, update local
- `@Singleton` scope
- Dispatch IO via injected `@IoDispatcher CoroutineDispatcher`
Follow Clean Architecture dependency rule (domain has no data imports).
```

### 4. Use case
```
Create `{Verb}{Noun}UseCase`:
- Inject {dependencies}
- `suspend operator fun invoke({params}): Result<{Return}>`
- Validation: {rules}
- Business logic: {describe}
- Side effects: {list, or "none"}
- Include unit test with MockK
```

### 5. Room entity + DAO + migration
```
Create Room entity `{Entity}Entity`:
- Fields: {list fields with types}
- Primary key: {field}
- Indices on: {fields for query performance}
- Foreign key to: {parent} with CASCADE delete
Create `{Entity}Dao`:
- `@Query("SELECT ...") fun observeAll(): Flow<List<{Entity}Entity>>`
- `@Insert(OnConflictStrategy.REPLACE) suspend fun insert(e: {Entity}Entity)`
- `@Query("DELETE FROM ...") suspend fun deleteOlderThan(cutoff: Long)`
Create migration from version {N} to {N+1} if schema changed.
Include DAO integration test.
```

### 6. Retrofit service
```
Create Retrofit interface `{Feature}Service`:
- `@GET("{endpoint}") suspend fun get{Resource}(@Query("...") ...): Response<{Dto}>`
- Use suspend, not Call<>
- DTOs with kotlinx.serialization (`@Serializable`)
- Separate DTOs from domain models (DTO has `toDomain()` extension)
```

### 7. Compose custom component
```
Create reusable Composable `{Component}`:
- Params: {list}
- Theming: respect MaterialTheme (do NOT hardcode colors/typography)
- Accessibility: contentDescription, 48dp touch target
- Preview with @PreviewParameter for 3 variants
- KDoc with @sample code
```

### 8. Hilt module
```
Create Hilt module `{Feature}Module` in `di/`:
- `@InstallIn(SingletonComponent::class)` for app-wide, or `ViewModelComponent::class` for VM scope
- Provide {dependencies} with proper scoping (@Singleton / @ViewModelScoped)
- Qualifiers if multiple of same type (e.g. @IoDispatcher)
```

---

## Testing

### 9. Turbine Flow test
```
Add test `{methodName}_{scenario}_emits{expected}`:
- Use `runTest` with `UnconfinedTestDispatcher()` (or Standard if timing matters)
- `viewModel.state.test { ... }` (Turbine)
- Assert emission sequence: {list states}
- Use `awaitItem()`, `cancelAndIgnoreRemainingEvents()`
```

### 10. Compose UI test
```
Add Compose test `{Screen}Test`:
- `@get:Rule val composeRule = createComposeRule()`
- `composeRule.setContent { AppTheme { {Screen}(state = Success(sample)) {} } }`
- Assert nodes: `onNodeWithText(...).assertIsDisplayed()`
- Perform action: `onNodeWithTag("submit").performClick()`
- Verify callback called
```

### 11. Integration test with Hilt
```
Add `@HiltAndroidTest` class `{Feature}IntegrationTest`:
- `@get:Rule val hiltRule = HiltAndroidRule(this)`
- Replace remote data source with fake using `@TestInstallIn`
- Run full flow: ViewModel → Repo → DataSource
```

### 12. Macrobenchmark startup
```
Create `StartupBenchmark` in :macrobenchmark module:
- Measure cold startup time
- Baseline Profile generation
- Target: < 500ms cold start on Pixel 6 API 34
- Report delta vs baseline
```

### 13. MockK verify
```
In test, after calling viewModel action:
- Verify `mockRepo.save(...)` called exactly 1 time with expected args
- Verify NO call to `mockRepo.delete(...)`
- Use `coVerify` for suspend functions
```

---

## Refactoring

### 14. RxJava → Flow migration
```
Migrate `{method}(): Observable<{T}>` to `fun {method}(): Flow<{T}>`:
- Preserve hot stream semantics (shareIn + WhileSubscribed 5000)
- Replace onError with `.catch { ... }` emitting sealed Resource
- Update all call sites (search codebase)
- Remove RxJava disposable composite
- Migrate test to Turbine
```

### 15. XML → Compose
```
Migrate `fragment_{name}.xml` + `{Name}Fragment.kt` to Compose:
Phase 1: extract UiState sealed interface, Intent sealed class
Phase 2: generate `{Name}Screen` Composable with Preview
Phase 3: replace Fragment content with ComposeView hosting {Name}ScreenHost
Phase 4: delete XML, migrate test
Preserve exact behavior.
```

### 16. LiveData → StateFlow
```
Refactor `MutableLiveData<{T}>` to `MutableStateFlow<{T}>`:
- Initial value becomes required (StateFlow has no "null until first value")
- Collectors: `observe(owner, Observer)` → `collectAsStateWithLifecycle()` in Compose
- Transformations: `Transformations.map` → `.map { }.stateIn(...)` 
- Update all places that call `.value` and `.postValue`
```

### 17. Dagger → Hilt
```
Migrate module `{Module}` from Dagger to Hilt:
- Add `@InstallIn(SingletonComponent::class)`
- `@Component.Builder` → remove, Hilt generates
- `@Provides` keeps same
- ActivityComponent inject becomes `@AndroidEntryPoint`
```

### 18. Callback → Coroutine
```
Wrap callback-based API `{OldApi}` in a suspend function:
- Use `suspendCancellableCoroutine { cont -> ... }`
- On success: cont.resume(result)
- On error: cont.resumeWithException(error)
- Register cancellation: `cont.invokeOnCancellation { oldApi.cancel() }`
```

### 19. Long function decomposition
```
Function {name} is too long (120 lines). Decompose:
- Identify logical sections (parse comments or AST)
- Extract each section to private function with descriptive name
- No behavior change — add test to lock current behavior first
- Each new function ≤ 20 lines
```

---

## Debug

### 20. Crash analysis
```
Android app crash from Crashlytics (N users affected):

<paste stack trace>

Code context:
<paste relevant files/lines>

1. Root cause hypotheses ranked by likelihood with reasoning
2. For top hypothesis: minimal repro scenario + code fix
3. Regression test to lock the behavior
4. If uncertain which hypothesis, what additional evidence do I need?
```

### 21. ANR triage
```
ANR trace from traces.txt:

<paste trace, main thread section>

App stack above. Which call is blocking? Why? Fix pattern 
(cannot move {X} off main because {Y})?
```

### 22. Memory leak
```
LeakCanary trace:

<paste leak trace>

Code:
<paste leaking class>

1. Why does {leaking class} leak via {GC root}?
2. Three fix options (quick, correct, lifecycle-aware) with pros/cons.
3. Which fix is best for this Android project (API 26+)?
```

### 23. Flaky test
```
This test fails ~10% of runs with {error}:

<paste test>

Likely cause (timing, shared state, order dependency)? Fix without 
adding delays.
```

### 24. WebSocket silent drop
```
WebSocket connects (onOpen fires), but no messages after 30s. 
No onFailure, no onClosed.

<paste client code>

Hypotheses ranked. How to instrument to confirm?
```

---

## Architecture

### 25. Extract use case from bloated ViewModel
```
`{Vm}ViewModel` has 400 lines with 5 distinct responsibilities 
(auth, profile fetch, settings sync, analytics, navigation). 
Extract to separate use cases:
- List proposed use cases with responsibility
- Keep ViewModel orchestrator role only
- Preserve test coverage
```

### 26. Modularize feature
```
Current app is 1 module. Extract feature `{feature}` to multi-module:
- `:feature:{feature}:ui`
- `:feature:{feature}:data`  
- `:feature:{feature}:domain`
- Use convention plugin from `build-logic/`
- Hilt graph must still compose
- No circular dep
```

### 27. State machine for complex UI
```
Screen has 8 states (loading, empty, errorA, errorB, successEmpty, 
successPaginating, successFull, offline). Design state machine:
- Sealed interface UiState with these variants
- Transitions table (current state × intent → next state)
- Side effects per transition
- Compose rendering per state
```

### 28. Offline-first repo
```
Design repository for `{entity}` with offline-first semantics:
- Writes: optimistic local, enqueue sync via WorkManager
- Reads: always Flow from Room (single source of truth)
- Conflict: server-wins on timestamp mismatch, user-notify
- Error: local still works, sync retries exponential
```

---

## Performance

### 29. Recomposition analysis
```
Enable Compose Compiler metrics (Gradle plugin) and analyze report 
for module `{module}`. Highlight:
- Unstable classes
- Non-restartable Composables
- Recommendations: @Immutable/ImmutableList/remember lambda
Then propose minimal diff to make skippable.
```

### 30. APK size reduction
```
app-release.apk is {N}MB, target < {M}MB. Analyze:
- Largest contributors (resource, assets, lib)
- R8 shrinking opportunities
- Dynamic feature candidates
- Asset packs vs install-time
- WebP/AVIF conversion
Propose 5 concrete actions ranked by size impact/effort.
```

### 31. Startup time
```
Cold startup is 2.1s (target 1s). Profile shows:
- Hilt graph init: 400ms
- Firebase init: 200ms
- Startup workers: 300ms  
- Initial Compose draw: 1100ms

Propose:
1. Which to defer vs keep eager
2. Baseline Profile strategy
3. App Startup lib reorganization
```

### 32. Database query slow
```
Room query `{query}` takes 150ms, called on screen load. Optimize:
- Add index on {columns}?
- Pagination (PagingSource)?
- Denormalize + computed column?
- FTS for text search?
```

---

## Review

### 33. Adversarial PR review
```
Review this diff as a strict senior reviewer at Grab. Find reasons 
to REJECT:
- What breaks at 100M MAU scale?
- Security issues?
- Edge cases missed?
- Simpler alternative author missed?

<paste diff>

Output: 10 concrete concerns ranked by severity. Do not say "LGTM".
```

### 34. Compose stability review
```
Review these Composables for strong-skipping compatibility (Kotlin 2.0.20+):
- Unstable parameter types
- Missing remember for expensive derivations
- Side effects outside LaunchedEffect

<paste files>

Output: file:line findings with fix diff.
```

### 35. Security review
```
Review this authentication flow for vulnerabilities:

<paste code>

Check: token storage, cert pinning, deep link validation, 
replay attack, jailbreak detection, logging of secrets.
```

### 36. Pre-merge checklist
```
Before I merge this PR, verify:
- [ ] No TODO/FIXME left
- [ ] Logs do not contain PII or tokens
- [ ] Database migration tested both directions
- [ ] Feature flag default off
- [ ] Rollback plan noted in PR description

Diff:
<paste>
```

---

## Documentation

### 37. ADR (Architecture Decision Record)
```
Generate ADR for the decision: "{decision}".
Format:
- Status: Proposed | Accepted | Deprecated
- Context: why decision needed
- Decision: what we chose
- Consequences: what becomes easier/harder
- Alternatives considered (and rejected, with reason)
File: `docs/adr/00XX-{slug}.md`.
```

### 38. Module README
```
Generate README.md for module `{module}`:
- Purpose (1 paragraph)
- Public API (list of exported classes/functions)
- Dependency graph (what it depends on, what depends on it)
- How to add a new feature in this module
- Tests: how to run
```

### 39. KDoc for public API
```
Add KDoc to all public functions/classes in {file}:
- @param for each parameter
- @return for return value
- @throws if can throw
- @sample with usage example
- Describe side effects if any
```

### 40. Migration guide
```
Write migration guide for devs upgrading `{library}` from v{old} to v{new}:
- Breaking changes
- Deprecated APIs with replacements
- Code snippet before/after
- Common pitfalls
File: `docs/migrations/{lib}-v{new}.md`
```

---

## 🍜 Grab-flavored prompts (để signal domain knowledge trong pv)

### P-GRAB-01: Compose chat message bubble (Grab style)
```
Generate a Compose chat message bubble following Grab Chat conventions:
- Sent messages: right-aligned, primary color bubble, white text
- Received: left-aligned, surface color, with sender avatar and name
- Tail indicator on last message in a sender cluster
- Long-press menu: copy, forward, reply, delete
- Delivery state: sending (clock), sent (✓), delivered (✓✓), read (blue ✓✓)
- Rich content: text, image preview, voice note (duration + waveform)
- Reply-to preview strip above the content
- Support dark mode

Use Material 3, strong-skipping compatible. Separate concerns: bubble shape fn,
content composable, delivery indicator composable.
```

### P-GRAB-02: Observability hooks for chat feature
```
I'm adding telemetry to a chat screen for Grab-scale (100M MAU).

Instrument the following events using Firebase Analytics + custom Crashlytics breadcrumbs:
- Screen enter / exit with session duration
- Message send attempt → success / failure (with error class)
- Message receive latency (server-sent to client-received)
- WebSocket reconnect count per session
- Lazy column scroll depth and scroll perf (frame drops)

For each event:
- Event name (snake_case)
- Params (bounded cardinality)
- Breadcrumb for crash context
- Which thread/dispatcher to log on

Avoid: PII in params, unbounded cardinality, logging on main thread.
Add Compose SideEffect or LaunchedEffect where appropriate.
```

### P-GRAB-03: VoIP call flow with number-masking
```
Design the call flow for a GrabCar driver-to-passenger VoIP call with phone number masking:

Requirements:
- Driver and passenger NEVER see each other's real phone numbers
- Call goes through a masking proxy service
- Fallback to PSTN if VoIP fails
- On Android 14+: use Core-Telecom CallsManager
- On Android 12+: use CallStyle notification
- Incoming call wakes app via high-priority FCM data message
- Mask mapping has TTL (expires N hours after trip)

Produce:
1. Sequence diagram (ASCII) for incoming call flow
2. Key Kotlin interfaces (CallManager, MaskProxyClient, MaskingSession)
3. Data model for the mask mapping (TTL, CDR)
4. FCM payload format for incoming call
5. Edge cases: airplane mode, battery saver, Doze
6. Security considerations: PII in logs, proxy auth
```

### P-GRAB-04: Hermes-like TCP gateway integration
```
Grab uses an internal TCP gateway called Hermes for chat message delivery (seq IDs, ack-replay, idempotent eventID).

Design the Android client integration:
- WebSocket connection to Hermes with reconnect + jitter
- Per-conversation sequence tracking
- Gap detection (missing seq) → resync via REST `GET /messages?after=lastSeq`
- Idempotent send using client-generated eventID
- Offline queue (Room) replay on reconnect
- At-least-once delivery semantics on client

Produce:
1. State machine for the connection
2. Kotlin data classes for message envelope
3. Repository exposing `Flow<Message>` with gap-handling logic
4. Test strategy for: duplicate ack, out-of-order delivery, reconnect during send
```

### P-GRAB-05: ML Kit Smart Reply integration (chat)
```
Add Smart Reply to a chat screen using ML Kit GenAI Summarization/Rewriting on Android.

Requirements:
- Check device supports AICore (Pixel 8+/9+, S24+). Fallback to Firebase AI Logic if not.
- Only suggest replies for incoming messages in last 10 conversation turns
- Debounce: don't recompute on every message, only when user focuses input
- Limit to 3 suggestions, max 40 chars each
- Vietnamese language: fallback to cloud (Smart Reply English-only on-device)
- Privacy: no suggestions if user has disabled AI features

Produce:
1. SmartReplyEngine interface with on-device + cloud implementations
2. ViewModel exposing `suggestions: StateFlow<List<String>>`
3. Compose UI: horizontal chip row above input
4. Analytics: suggestion shown, tapped, ignored
5. Battery consideration: skip when low battery
```

---

## Phụ lục: template "role priming"

Paste đầu mọi prompt phức tạp:

```
You are a senior Android engineer with 10 years of experience, specializing in:
- Jetpack Compose and modern Android (API 26+)
- Clean Architecture, multi-module, Hilt DI
- Kotlin Coroutines + Flow (no RxJava/LiveData for new code)
- Performance optimization (Baseline Profile, Macrobenchmark)
- Testing (Turbine, MockK, Compose test)

You work at a 100M-MAU scale company (think Grab/Uber). You value:
- Correctness > cleverness
- Readable code > minimal code
- Trade-offs with evidence (numbers, benchmarks)

Before writing code, clarify ambiguity. After writing, review for 
edge cases and recommend 1 follow-up improvement.
```

Dùng prompt caching với đoạn này để tiết kiệm 70% token.
