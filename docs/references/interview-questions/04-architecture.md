# Architecture — Interview Questions

*Clean Architecture, MVI, MVVM, modularization, DI.*

**Questions:** 8

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q029. MVVM vs MVI khác nhau thế nào? Khi nào MVI tốt hơn?
**EN:** MVVM vs MVI — differences and when to prefer MVI

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#architecture) — 2024, ✅ high-confidence
**Quote:** *"MVVM vs MVI"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-04-architecture.md](../../week-1/day-04-architecture.md)

#### 🇻🇳 Trả lời

MVVM: nhiều LiveData/StateFlow riêng → inconsistent state. MVI: single immutable state + intent, dễ test, time-travel. Chọn MVI khi state phức tạp (form, wizard).

**Điểm interviewer hay đào sâu:**
- reducer composition
- Molecule library
- side effects channel vs flow

#### 🇬🇧 Answer

MVVM scatters state across multiple streams; MVI unifies into single immutable state + intent reducer. MVI shines for complex forms/wizards.

**What interviewers probe deeper:**
- reducer composition
- Molecule library
- side effects channel vs flow

#### 🪤 Trap / common wrong answer

> MVI boilerplate for simple screens — overkill for 2-field detail view.

#### 🔗 Follow-up questions

- *reducer composition?*
- *Molecule library?*
- *side effects channel vs flow?*

---

### Q030. Clean Architecture trong Android: dependency rule, use case, boundary — vẽ layer.
**EN:** Explain Clean Architecture in Android — layers and the dependency rule.

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#architecture) — 2024, ✅ high-confidence
**Quote:** *"Clean Architecture"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-04-architecture.md](../../week-1/day-04-architecture.md)

#### 🇻🇳 Trả lời

Domain (entities + usecases) không biết framework. Data (repository impl + datasources). Presentation (ViewModel + UI). Dependency pointing inward; data layer có interface từ domain.

**Điểm interviewer hay đào sâu:**
- UseCase: operator invoke pattern
- mapping Entity<->DTO<->UiModel
- modularization along layers

#### 🇬🇧 Answer

Domain pure Kotlin; Data implements repo interfaces; Presentation depends on domain; dependency rule inward only.

**What interviewers probe deeper:**
- UseCase: operator invoke pattern
- mapping Entity<->DTO<->UiModel
- modularization along layers

#### 🪤 Trap / common wrong answer

> Domain depending on Retrofit annotations — violates rule.

#### 🔗 Follow-up questions

- *UseCase: operator invoke pattern?*
- *mapping Entity<->DTO<->UiModel?*
- *modularization along layers?*

---

### Q031. Multi-module project: tại sao chia module? Trade-off gì?
**EN:** Multi-Module Project — why and when? Trade-offs?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-architecture) — 2024, ✅ high-confidence
**Quote:** *"Multi-Module Project: Why and When?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-04-architecture.md](../../week-1/day-04-architecture.md)

#### 🇻🇳 Trả lời

Lợi: build nhanh (cached), enforce boundary, dynamic feature. Hại: Gradle complexity, IDE slow, circular dep khó debug. Grab ở monorepo + Bazel cho 170+ libs.

**Điểm interviewer hay đào sâu:**
- api vs implementation Gradle
- convention plugins
- feature vs core module

#### 🇬🇧 Answer

Faster incremental builds, enforced boundaries, dynamic features. Costs: Gradle complexity, IDE indexing, circular deps. Grab uses Bazel monorepo for 170+ libs.

**What interviewers probe deeper:**
- api vs implementation Gradle
- convention plugins
- feature vs core module

#### 🪤 Trap / common wrong answer

> Over-modularization early — refactoring cost outweighs gain.

#### 🔗 Follow-up questions

- *api vs implementation Gradle?*
- *convention plugins?*
- *feature vs core module?*

---

### Q032. Dagger subcomponent vs component dependency — khác nhau dưới hood?
**EN:** Subcomponent vs component dependency — what is the difference under the hood?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#dependency-injection) — 2024, ✅ high-confidence
**Quote:** *"Subcomponent vs. component dependency, what is the difference under the hood"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-04-architecture.md](../../week-1/day-04-architecture.md)

#### 🇻🇳 Trả lời

Subcomponent biết parent entirely, extends graph. Component dependency chỉ thấy public API của parent. Subcomponent gọn hơn, dep rõ hơn.

**Điểm interviewer hay đào sâu:**
- @Subcomponent.Builder
- Hilt entry points vs subcomponent
- scoping hierarchy

#### 🇬🇧 Answer

Subcomponent extends parent's graph implicitly; component dependency only sees exposed types. Subcomponent is tighter integration.

**What interviewers probe deeper:**
- @Subcomponent.Builder
- Hilt entry points vs subcomponent
- scoping hierarchy

#### 🪤 Trap / common wrong answer

> Exposing too many types in parent component → leaks scope.

#### 🔗 Follow-up questions

- *@Subcomponent.Builder?*
- *Hilt entry points vs subcomponent?*
- *scoping hierarchy?*

---

### Q033. SOLID trong Android: cho ví dụ SRP và DIP cụ thể trong 1 ViewModel.
**EN:** SOLID principles — give a concrete Android example of SRP and DIP

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#architecture) — 2024, ✅ high-confidence
**Quote:** *"What are SOLID principles?"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-04-architecture.md](../../week-1/day-04-architecture.md)

#### 🇻🇳 Trả lời

SRP: ViewModel chỉ expose state, không parse JSON. DIP: ViewModel depend lên interface Repository (domain), không concrete Retrofit API.

**Điểm interviewer hay đào sâu:**
- ISP: split FatRepository
- LSP violation via Kotlin by delegation
- OCP: sealed class state

#### 🇬🇧 Answer

SRP: ViewModel owns state only, not JSON parsing. DIP: ViewModel depends on Repository interface, not Retrofit concrete.

**What interviewers probe deeper:**
- ISP: split FatRepository
- LSP violation via Kotlin by delegation
- OCP: sealed class state

#### 🪤 Trap / common wrong answer

> Confusing DI framework usage with Dependency Inversion Principle.

#### 🔗 Follow-up questions

- *ISP: split FatRepository?*
- *LSP violation via Kotlin by delegation?*
- *OCP: sealed class state?*

---

### Q034. Repository pattern — single source of truth implement thế nào với local+remote?
**EN:** How do you implement single-source-of-truth with local+remote in a Repository?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-system-design) — 2024, ✅ high-confidence
**Quote:** *"How to build an offline-first app? Explain the architecture"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-04-architecture.md](../../week-1/day-04-architecture.md)

#### 🇻🇳 Trả lời

Pattern: Flow từ Room = SoT, network call ghi vào DB rồi Flow tự re-emit. UI chỉ observe DB. Dùng NetworkBoundResource (Resource.Loading/Success/Error).

**Điểm interviewer hay đào sâu:**
- staleness windows / TTL
- Resource wrapper vs flow of state
- cache-then-network

#### 🇬🇧 Answer

Room Flow is SoT; network writes to DB, UI observes DB. Use NetworkBoundResource pattern with Loading/Success/Error.

**What interviewers probe deeper:**
- staleness windows / TTL
- Resource wrapper vs flow of state
- cache-then-network

#### 🪤 Trap / common wrong answer

> UI observing both DB and network — inconsistent state.

#### 🔗 Follow-up questions

- *staleness windows / TTL?*
- *Resource wrapper vs flow of state?*
- *cache-then-network?*

---

### Q035. Khi tích hợp Compose vào codebase XML cũ, interop thế nào? Theme share ra sao?
**EN:** Integrating Compose into legacy XML codebase — interop and theming?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#jetpack-compose) — 2024, ✅ high-confidence
**Quote:** *"What is AndroidView in compose?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-04-architecture.md](../../week-1/day-04-architecture.md)

#### 🇻🇳 Trả lời

ComposeView trong XML; AndroidView trong Compose. MdcTheme/AppCompatTheme bridge XML theme → Compose MaterialTheme. Dùng ViewCompositionStrategy để tránh leak.

**Điểm interviewer hay đào sâu:**
- Fragment Compose host
- Navigation 2-way interop
- styleable attrs mapping to Compose

#### 🇬🇧 Answer

ComposeView embeds Compose in XML; AndroidView embeds Views in Compose. MdcTheme bridges theme; ViewCompositionStrategy avoids leaks.

**What interviewers probe deeper:**
- Fragment Compose host
- Navigation 2-way interop
- styleable attrs mapping to Compose

#### 🪤 Trap / common wrong answer

> ComposeView inside RecyclerView without DisposeOnViewTreeLifecycleDestroyed — leaks.

#### 🔗 Follow-up questions

- *Fragment Compose host?*
- *Navigation 2-way interop?*
- *styleable attrs mapping to Compose?*

---

### Q036. Thiết kế Dependency Injection không dùng library. Giải thích Dependency Inversion concrete.
**EN:** Write a real-life example of DI without a library; explain DIP concretely.

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#design-pattern) — 2024, ✅ high-confidence
**Quote:** *"Write a real-life example of Dependency Injection without using any library"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-04-architecture.md](../../week-1/day-04-architecture.md)

#### 🇻🇳 Trả lời

Constructor injection trong class; AppContainer giữ instance. Interface ở domain, impl ở data → DIP. Service locator không phải DI.

**Điểm interviewer hay đào sâu:**
- manual DI vs Hilt KSP perf
- testing with fake impls
- singleton vs factory lifetime

#### 🇬🇧 Answer

Constructor inject; AppContainer holds instances; interface in domain, impl in data = DIP. Service locator is anti-pattern.

**What interviewers probe deeper:**
- manual DI vs Hilt KSP perf
- testing with fake impls
- singleton vs factory lifetime

#### 🪤 Trap / common wrong answer

> Confusing new MyClass() with DI if arguments are concrete types.

#### 🔗 Follow-up questions

- *manual DI vs Hilt KSP perf?*
- *testing with fake impls?*
- *singleton vs factory lifetime?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 8/8 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
