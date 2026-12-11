# Testing — Interview Questions

*MockK, Turbine, coroutine-test, Robolectric, deterministic time.*

**Questions:** 6

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q058. Test coroutine với runTest — virtual time hoạt động thế nào?
**EN:** How does virtual time testing work in runTest?

**Source:** [Github Bank](https://tauqir295.github.io/android-interview-prep/generated/concurrency/) — 2025, ✅ high-confidence
**Quote:** *"How does virtual time testing work?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-11-testing.md](../../week-2/day-11-testing.md)

#### 🇻🇳 Trả lời

TestCoroutineScheduler kiểm soát thời gian; delay() skip instantly; advanceTimeBy/advanceUntilIdle. runTest tự dùng StandardTestDispatcher.

**Điểm interviewer hay đào sâu:**
- UnconfinedTestDispatcher for eager run
- injecting TestScope via Hilt test module
- Turbine for Flow

#### 🇬🇧 Answer

TestCoroutineScheduler controls time; delay skipped instantly; advanceTimeBy/advanceUntilIdle; runTest sets StandardTestDispatcher.

**What interviewers probe deeper:**
- UnconfinedTestDispatcher for eager run
- injecting TestScope via Hilt test module
- Turbine for Flow

#### 🪤 Trap / common wrong answer

> Using Dispatchers.Main without MainDispatcherRule / setMain — test runs real dispatcher.

#### 🔗 Follow-up questions

- *UnconfinedTestDispatcher for eager run?*
- *injecting TestScope via Hilt test module?*
- *Turbine for Flow?*

---

### Q059. Unit test ViewModel có Flow/StateFlow — approach nào tránh flaky?
**EN:** Unit test ViewModel with Kotlin Flow and StateFlow — avoid flakiness?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-unit-testing) — 2024, ✅ high-confidence
**Quote:** *"Unit Testing ViewModel with Kotlin Flow and StateFlow"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-11-testing.md](../../week-2/day-11-testing.md)

#### 🇻🇳 Trả lời

Turbine awaitItem()/awaitComplete(); MainDispatcherRule; collect StateFlow trong backgroundScope của runTest; không Thread.sleep.

**Điểm interviewer hay đào sâu:**
- test with WhileSubscribed override
- fake repository impl
- cancelAndConsumeRemainingEvents

#### 🇬🇧 Answer

Turbine awaitItem; MainDispatcherRule; collect in backgroundScope of runTest; no Thread.sleep.

**What interviewers probe deeper:**
- test with WhileSubscribed override
- fake repository impl
- cancelAndConsumeRemainingEvents

#### 🪤 Trap / common wrong answer

> Using value directly on StateFlow without triggering collection — SharingStarted.WhileSubscribed means no upstream subscription → no value.

#### 🔗 Follow-up questions

- *test with WhileSubscribed override?*
- *fake repository impl?*
- *cancelAndConsumeRemainingEvents?*

---

### Q060. Robolectric là gì? Nhược điểm so với instrumented test?
**EN:** What is Robolectric? Disadvantages?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-unit-testing) — 2024, ✅ high-confidence
**Quote:** *"What are the disadvantages of using Robolectric?"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-11-testing.md](../../week-2/day-11-testing.md)

#### 🇻🇳 Trả lời

Robolectric: JVM shadow Android classes, chạy nhanh trên CI. Hạn chế: không chạy real OS, shadow có thể diverge với real; graphics/some vendor code miss.

**Điểm interviewer hay đào sâu:**
- Shadow* customization
- Compose test with createComposeRule vs Robolectric
- SDK level config

#### 🇬🇧 Answer

Shadows Android on JVM — fast on CI; shadows may diverge from real OS; limited for GPU/hardware.

**What interviewers probe deeper:**
- Shadow* customization
- Compose test with createComposeRule vs Robolectric
- SDK level config

#### 🪤 Trap / common wrong answer

> Testing WebView/GL — needs instrumented emulator.

#### 🔗 Follow-up questions

- *Shadow* customization?*
- *Compose test with createComposeRule vs Robolectric?*
- *SDK level config?*

---

### Q061. MockK vs Mockito — khác biệt mock Kotlin final class, suspend, extension?
**EN:** MockK vs Mockito — mocking Kotlin final/suspend/extension?

**Source:** [Standard Android interview canon](https://mockk.io/) — 2024, ✅ high-confidence
**Quote:** *"MockK supports Kotlin natively — final classes, suspend, extensions."*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-11-testing.md](../../week-2/day-11-testing.md)

#### 🇻🇳 Trả lời

MockK Kotlin-first: mock final (no open), coEvery/coVerify suspend, mockkStatic extension. Mockito cần mockito-inline, verbose cho suspend.

**Điểm interviewer hay đào sâu:**
- relaxed mocks vs strict
- slot() capture args
- mocking android.util.Log on unit test

#### 🇬🇧 Answer

MockK is Kotlin-first (final default, coEvery/coVerify, mockkStatic); Mockito needs mockito-inline and is verbose for suspend.

**What interviewers probe deeper:**
- relaxed mocks vs strict
- slot() capture args
- mocking android.util.Log on unit test

#### 🪤 Trap / common wrong answer

> Using @MockK without MockKAnnotations.init — NPE.

#### 🔗 Follow-up questions

- *relaxed mocks vs strict?*
- *slot() capture args?*
- *mocking android.util.Log on unit test?*

---

### Q062. Espresso idling resources vs Compose test — làm sao sync async operation?
**EN:** What is Espresso? How does sync async work vs Compose test?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-unit-testing) — 2024, ✅ high-confidence
**Quote:** *"What is Espresso?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-11-testing.md](../../week-2/day-11-testing.md)

#### 🇻🇳 Trả lời

Espresso dùng IdlingResource chờ UI idle. Compose test auto-sync với recomposer via ComposeTestRule.mainClock; waitForIdle(); advanceTimeBy() for animation.

**Điểm interviewer hay đào sâu:**
- CountingIdlingResource for OkHttp
- autoAdvance false for anim test
- semantics matchers

#### 🇬🇧 Answer

Espresso: IdlingResource registered to wait async. Compose: ComposeTestRule auto-syncs via mainClock; waitForIdle(); manual advanceTimeBy for animation.

**What interviewers probe deeper:**
- CountingIdlingResource for OkHttp
- autoAdvance false for anim test
- semantics matchers

#### 🪤 Trap / common wrong answer

> Using Thread.sleep — flaky.

#### 🔗 Follow-up questions

- *CountingIdlingResource for OkHttp?*
- *autoAdvance false for anim test?*
- *semantics matchers?*

---

### Q063. Khi nào viết integration test thay vì unit test? Test pyramid trong app lớn?
**EN:** Unit vs integration test — when each? Test pyramid at scale?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-unit-testing) — 2024, ✅ high-confidence
**Quote:** *"Explain the unit test. Explain instrumented test."*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-11-testing.md](../../week-2/day-11-testing.md)

#### 🇻🇳 Trả lời

Pyramid: nhiều unit (JVM nhanh), vừa đủ integration (Robolectric/instrumented), ít E2E. Grab chạy UI component test + E2E + manual QA + GEA 1-week pre-production.

**Điểm interviewer hay đào sâu:**
- Fakes vs mocks preference
- Hilt @TestInstallIn
- screenshot test for design regressions

#### 🇬🇧 Answer

Many unit (JVM), fewer integration, fewest E2E. Grab combines UI component + E2E + manual QA + GEA 1-week pre-prod.

**What interviewers probe deeper:**
- Fakes vs mocks preference
- Hilt @TestInstallIn
- screenshot test for design regressions

#### 🪤 Trap / common wrong answer

> Ice-cream-cone antipattern — all E2E, slow & flaky.

#### 🔗 Follow-up questions

- *Fakes vs mocks preference?*
- *Hilt @TestInstallIn?*
- *screenshot test for design regressions?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 6/6 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
