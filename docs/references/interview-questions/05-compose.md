# Jetpack Compose — Interview Questions

*Recomposition, side effects, performance, strong-skipping (Kotlin 2.x).*

**Questions:** 10

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q037. Recomposition là gì? Khi nào composable bị recompose?
**EN:** What is recomposition? When does a composable recompose?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"What is recomposition?"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

Recomposition = re-run composable khi state nó đọc thay đổi. Scope = nearest restartable composable. Nếu input stable + equal → skip.

**Điểm interviewer hay đào sâu:**
- Snapshot system
- readable vs written state
- recomposition count in Layout Inspector

#### 🇬🇧 Answer

Re-invoking composable when snapshot state it read changes; scope is nearest restartable function; stable+equal inputs allow skipping.

**What interviewers probe deeper:**
- Snapshot system
- readable vs written state
- recomposition count in Layout Inspector

#### 🪤 Trap / common wrong answer

> Reading state inside composable triggers subscription even conditional.

#### 🔗 Follow-up questions

- *Snapshot system?*
- *readable vs written state?*
- *recomposition count in Layout Inspector?*

---

### Q038. Strong Skipping Mode là gì? Khi default-on? Khác gì với stability cũ?
**EN:** What is Strong Skipping Mode and how does it change stability rules?

**Source:** [Standard Android interview canon](https://developer.android.com/develop/ui/compose/performance/stability) — 2025, ✅ high-confidence
**Quote:** *"Compose compares unstable parameters by instance identity (===) starting Kotlin 2.0.20"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

Kotlin 2.0.20+: strong skipping compare unstable params bằng identity (===). Trước đó mọi unstable → luôn recompose. Giờ: cùng instance → skip.

**Điểm interviewer hay đào sâu:**
- @Stable annotation still needed?
- Immutable collections (kotlinx.collections.immutable)
- compiler metrics report

#### 🇬🇧 Answer

Since Kotlin 2.0.20: unstable params compared via === (identity); previously always re-composed. Lambdas auto-memoized.

**What interviewers probe deeper:**
- @Stable annotation still needed?
- Immutable collections (kotlinx.collections.immutable)
- compiler metrics report

#### 🪤 Trap / common wrong answer

> Still mutating fields in place and expecting skip — need new instance for stable, same instance for unstable.

#### 🔗 Follow-up questions

- *@Stable annotation still needed??*
- *Immutable collections (kotlinx.collections.immutable)?*
- *compiler metrics report?*

---

### Q039. remember vs rememberSaveable khác nhau thế nào?
**EN:** Difference between remember and rememberSaveable?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"Difference between remember and rememberSaveable."*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

remember giữ qua recomposition (not config change). rememberSaveable thêm cứu qua config change + process death via SavedStateRegistry (Bundle/Saver).

**Điểm interviewer hay đào sâu:**
- custom Saver
- listSaver / mapSaver
- size limits same as Bundle

#### 🇬🇧 Answer

remember survives recomposition only; rememberSaveable also survives config change + process death via Saver.

**What interviewers probe deeper:**
- custom Saver
- listSaver / mapSaver
- size limits same as Bundle

#### 🪤 Trap / common wrong answer

> Using rememberSaveable with non-Parcelable — compile fails or runtime crash.

#### 🔗 Follow-up questions

- *custom Saver?*
- *listSaver / mapSaver?*
- *size limits same as Bundle?*

---

### Q040. LaunchedEffect vs DisposableEffect vs SideEffect — khi nào dùng cái nào?
**EN:** LaunchedEffect vs DisposableEffect vs SideEffect — when to use?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"Difference between LaunchedEffect and DisposableEffect."*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

LaunchedEffect: coroutine scoped to composition, chạy lại khi key đổi. DisposableEffect: cleanup required (listener). SideEffect: sync state → non-Compose mỗi successful recomposition.

**Điểm interviewer hay đào sâu:**
- rememberUpdatedState for stale lambdas
- produceState vs LaunchedEffect
- key=Unit vs key=param

#### 🇬🇧 Answer

LaunchedEffect: coroutine keyed; DisposableEffect: with onDispose cleanup; SideEffect: publish to non-Compose world every successful composition.

**What interviewers probe deeper:**
- rememberUpdatedState for stale lambdas
- produceState vs LaunchedEffect
- key=Unit vs key=param

#### 🪤 Trap / common wrong answer

> Running network call in SideEffect — fires every recomposition.

#### 🔗 Follow-up questions

- *rememberUpdatedState for stale lambdas?*
- *produceState vs LaunchedEffect?*
- *key=Unit vs key=param?*

---

### Q041. State hoisting là gì? Vì sao nên hoist?
**EN:** What is state hoisting and why?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"What is State Hoisting?"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

Di chuyển state lên caller để composable stateless → testable, reusable, single source of truth. Expose value + onValueChange.

**Điểm interviewer hay đào sâu:**
- CompositionLocalProvider vs hoisting
- ViewModel StateFlow collectAsStateWithLifecycle
- state holder pattern

#### 🇬🇧 Answer

Move state up to caller — stateless composable, testable, reusable, single source of truth.

**What interviewers probe deeper:**
- CompositionLocalProvider vs hoisting
- ViewModel StateFlow collectAsStateWithLifecycle
- state holder pattern

#### 🪤 Trap / common wrong answer

> Hoisting too far (to root ViewModel) and prop-drilling through many layers.

#### 🔗 Follow-up questions

- *CompositionLocalProvider vs hoisting?*
- *ViewModel StateFlow collectAsStateWithLifecycle?*
- *state holder pattern?*

---

### Q042. derivedStateOf vs remember(key)? Khi nào dùng derivedStateOf?
**EN:** derivedStateOf vs remember(key) — when to use derivedStateOf?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"Explain derivedStateOf."*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

derivedStateOf: compute dẫn xuất từ state, chỉ notify observer khi KẾT QUẢ đổi (filter noise). remember(key): recompute khi key đổi. Dùng derivedStateOf khi input đổi nhiều nhưng derived ít.

**Điểm interviewer hay đào sâu:**
- snapshotFlow
- stability of derived output
- lazy list isScrolled pattern

#### 🇬🇧 Answer

derivedStateOf memoizes computed state, only notifies when RESULT changes; remember(key) re-computes when key changes. Use for high-frequency inputs that produce low-frequency outputs (e.g., scroll offset→isScrolled).

**What interviewers probe deeper:**
- snapshotFlow
- stability of derived output
- lazy list isScrolled pattern

#### 🪤 Trap / common wrong answer

> Using derivedStateOf for simple transformations — adds overhead.

#### 🔗 Follow-up questions

- *snapshotFlow?*
- *stability of derived output?*
- *lazy list isScrolled pattern?*

---

### Q043. Compose phases (composition → layout → draw) — recomposition skip layout/draw không?
**EN:** Explain Compose phases — does recomposition skip layout/draw?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"Explain Jetpack Compose Phases."*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

3 phase: composition (build tree), layout (measure/place), drawing. Reads trong draw/Modifier.layout → skip composition. VD: Modifier.offset { } lambda chạy ở layout phase, không recompose.

**Điểm interviewer hay đào sâu:**
- graphicsLayer for draw phase
- SubcomposeLayout
- recompose scope isolation

#### 🇬🇧 Answer

Composition→Layout→Draw. Reading state in draw/layout lambda skips composition phase. e.g., Modifier.offset { } vs Modifier.offset().

**What interviewers probe deeper:**
- graphicsLayer for draw phase
- SubcomposeLayout
- recompose scope isolation

#### 🪤 Trap / common wrong answer

> Reading state in Composable root when only Modifier.offset needs it — triggers composition unnecessarily.

#### 🔗 Follow-up questions

- *graphicsLayer for draw phase?*
- *SubcomposeLayout?*
- *recompose scope isolation?*

---

### Q044. LazyColumn khác RecyclerView ở điểm gì? Key quan trọng thế nào?
**EN:** LazyColumn vs RecyclerView — role of key?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"Difference between `LazyColumn` and `RecyclerView`?"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

LazyColumn tự viewpool composable, không cần Adapter + ViewHolder. key = stable id → preserve state khi reorder, tối ưu insert/delete (như DiffUtil).

**Điểm interviewer hay đào sâu:**
- contentType for heterogeneous lists
- LazyListState.firstVisibleItemIndex
- animateItemPlacement

#### 🇬🇧 Answer

LazyColumn auto-manages reuse; key = stable id enables preserve state + efficient diff on reorder.

**What interviewers probe deeper:**
- contentType for heterogeneous lists
- LazyListState.firstVisibleItemIndex
- animateItemPlacement

#### 🪤 Trap / common wrong answer

> Using index as key with reorder — state bound to wrong row.

#### 🔗 Follow-up questions

- *contentType for heterogeneous lists?*
- *LazyListState.firstVisibleItemIndex?*
- *animateItemPlacement?*

---

### Q045. Thu thập Flow trong Compose — tại sao collectAsStateWithLifecycle thay vì collectAsState?
**EN:** Why collectAsStateWithLifecycle over collectAsState?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"How to observe Flows, and LiveData states in Compose UI?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

collectAsState collect ngay cả khi app background → tốn CPU, battery. WithLifecycle dừng collect khi Lifecycle < STARTED. Chuẩn Google từ 2022.

**Điểm interviewer hay đào sâu:**
- LocalLifecycleOwner
- minActiveState parameter
- LiveData.observeAsState equivalent

#### 🇬🇧 Answer

collectAsState collects even when app backgrounded — wastes CPU; WithLifecycle pauses when Lifecycle<STARTED. Recommended since 2022.

**What interviewers probe deeper:**
- LocalLifecycleOwner
- minActiveState parameter
- LiveData.observeAsState equivalent

#### 🪤 Trap / common wrong answer

> Missing androidx.lifecycle:lifecycle-runtime-compose dependency — IDE autocomplete may miss.

#### 🔗 Follow-up questions

- *LocalLifecycleOwner?*
- *minActiveState parameter?*
- *LiveData.observeAsState equivalent?*

---

### Q046. CompositionLocal dùng để làm gì? Khi nào abuse?
**EN:** What is CompositionLocal and when is it abused?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"Explain CompositionLocal"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-06a-compose-fundamentals.md](../../week-1/day-06a-compose-fundamentals.md)

#### 🇻🇳 Trả lời

Implicit context (theme, density, LocalContext). Abuse = passing business data → hidden coupling. Nên hoist explicitly.

**Điểm interviewer hay đào sâu:**
- staticCompositionLocalOf vs compositionLocalOf
- noLocalProvidedFor error
- theming across modules

#### 🇬🇧 Answer

Implicit context (theme, density); abuse when passing business data — hides coupling; prefer explicit hoisting.

**What interviewers probe deeper:**
- staticCompositionLocalOf vs compositionLocalOf
- noLocalProvidedFor error
- theming across modules

#### 🪤 Trap / common wrong answer

> Mutating CompositionLocal mid-tree without staticCompositionLocalOf — causes recomposition storm.

#### 🔗 Follow-up questions

- *staticCompositionLocalOf vs compositionLocalOf?*
- *noLocalProvidedFor error?*
- *theming across modules?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 10/10 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
