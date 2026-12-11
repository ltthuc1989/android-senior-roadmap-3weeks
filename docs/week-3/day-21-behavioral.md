# Day 21 — Behavioral + Final Review

> **Thời lượng:** 10h (nghỉ sớm) | **Mục tiêu:** 10 STAR stories hoàn chỉnh (8 + Humility 9 + Privacy 10), map to Grab values, reframe solo dev.
> 🌙 **Nightly English block 21:00-21:30:** kể lại 3 STAR bằng English + record → nghe ngay → fix cadence. Xem [Day 15](day-15-dsa-array.md#-nightly-english-block-2100-2130--v2-fix-h12).

## 🎯 Grab Values (phải thuộc)

| Value | Meaning |
|-------|---------|
| **Heart** | Care for users, teammates, community |
| **Hunger** | Growth mindset, drive, impact |
| **Honour** | Integrity, honesty, do the right thing |
| **Humility** | Learn from mistakes, open to feedback |

Mỗi STAR story map 1-2 values.

## 📝 STAR template

```
S — Situation (30s)
  - Company, team, timeline
  - Scope (users, revenue, scale)
  - What was the problem?

T — Task (15s)
  - MY specific responsibility
  - What was asked of me?
  - Why me?

A — Action (90s)
  - What I did (use "I")
  - Decisions I made
  - How I collaborated (even solo — cross-team)
  - Numbers/scope

R — Result (45s)
  - Metrics: %, time, users, revenue
  - What I learned
  - How team benefited
```

## 📋 8 Stories cho Solo Dev reframing

> Bạn 8 năm nhưng mostly solo. Reframe = tech lead cho mỗi project solo.

### 1. Tech Decision Ownership → **Hunger + Honour**
> *"Tell me about a tech decision you made."*

**S:** Project X 2023, cần rebuild app từ legacy Java + XML + RxJava
**T:** Team 1 người (tôi), 6 tháng, deliver v2 production
**A:**
- Research 3 architectures: MVP legacy, MVVM + LiveData, MVVM + Flow + Clean Arch
- Prototype 2 approach trong 1 tuần mỗi
- Write ADR (Architecture Decision Record) justify Clean Arch + Flow
- Pitch tech lead manager, got buy-in
- Implement pattern, document for future maintainers
**R:**
- Shipped v2 trong 5 tháng (ahead schedule)
- Code coverage từ 20% → 75%
- Crash rate giảm 60%
- ADR trở thành template cho 3 projects sau của team

**Reframe solo:** "Tôi act như tech lead — research, decide, document, mentor sau này qua docs"

### 2. Failed project + Lesson → **Humility + Honour**
> *"Tell me about a time you failed."*

**S:** Project Y 2022, migrate 1 feature module sang KMP trong 1 sprint
**T:** Solo dev, scope: share business logic với iOS team (separate)
**A:**
- Underestimated iOS build complexity + CI/CD setup
- Over-committed timeline mà không check iOS team capacity
- Sprint fail, blocker 2 tuần
**R:**
- **Lesson:** cross-team dependency cần pre-alignment, không giả định
- **Action after:** write post-mortem, share với eng team
- **Changed behavior:** mọi cross-team work → sync meeting trước, timeline với buffer
- Subsequent project ship on time với quy trình mới

### 3. Biggest Impact → **Hunger**
> *"What's your biggest achievement?"*

**S:** App X peak time, startup time 5s → bounce rate 30%
**T:** Tôi được phân fix (solo)
**A:**
- Profile cold start với Systrace
- Identify: synchronous Firebase init + heavy JSON parsing
- Fix: App Startup lib (lazy init), kotlinx-serialization thay Gson, Baseline Profile
- Benchmark before/after với Macrobenchmark
**R:**
- Cold start 5s → 1.2s (-76%)
- Bounce rate 30% → 12%
- +15% retention
- Wrote team guideline "startup time budget"

### 4. Mentor/Onboard via docs → **Heart**
> *"How do you share knowledge?"*

**S:** Dù solo, có intern join trong 3 tháng
**T:** Onboard intern đủ contribute module nhỏ
**A:**
- Wrote comprehensive README + architecture doc
- Pair program 3 session đầu
- Code review pattern-based (explain "why" not just "what")
- Weekly 1-1 30p
- Assign feature nhỏ nhưng end-to-end (DB + API + UI + test)
**R:**
- Intern shipped 2 features production
- Full-time offer accepted
- README template được adopt bởi 2 teams khác
- **Impact:** tôi dù solo vẫn "scale" được qua tài liệu

### 5. Push-back Stakeholder → **Honour**
> *"When did you disagree?"*

**S:** PM request "ship chat feature in 2 weeks" nhưng ý là full real-time + offline + encryption
**T:** Tôi solo, assess feasibility
**A:**
- Break down scope: realistic chỉ text-only + online-only trong 2 weeks
- Write doc: full scope vs MVP scope, tech risks
- Meeting PM + designer: present trade-offs với số liệu
- Negotiate: MVP 2 weeks + full in 6 weeks phased
- Document: public ticket với milestones
**R:**
- MVP shipped on time, no compromise quality
- Full scope delivered trong 6 weeks như commit
- PM dùng framework này cho estimate các tính năng sau
- **Lesson:** push-back có số liệu + alternative = productive conflict

### 6. Learn new tech fast → **Hunger**
> *"How did you learn X quickly?"*

**S:** Project yêu cầu migrate 10 screens XML → Compose trong 1 tháng, tôi chưa biết Compose
**T:** Solo delivery
**A:**
- Week 1: Codelab + xây mini sample mỗi concept (recomposition, state, side effects)
- Week 2: Migrate 1 screen đơn giản, write unit test, measure recomposition
- Week 3: Scale migrate 5 screens, build pattern + shared components
- Week 4: Last 5 screens + regression test
- Use Compose compiler metrics + Macrobenchmark để validate
**R:**
- 10/10 screens migrated on time
- -15% APK size (xóa View layer)
- Recomposition optimized (@Immutable cho all UI state)
- Wrote internal blog "XML → Compose migration guide"

### 7. AI Tool Productivity → **Hunger + Humility**
> *"How do you use AI in your workflow?"*

**S:** 2024-2026 adopt Cursor/Claude Code daily
**T:** Accelerate without sacrificing quality
**A:**
- Use AI for: boilerplate (ViewModel, test, Hilt module), refactor, debug stack trace
- **Critical:** always review. Found AI generate:
  - Deprecated `collectAsState()` → fix to `collectAsStateWithLifecycle()`
  - `runBlockingTest` → fix to `runTest`
  - Missing null edge case → add test coverage
- Prompt engineering pattern: constraints + context + output format
**R:**
- Productivity gain ~30% on boilerplate work
- Zero regression from AI code because of review gate
- Shared prompt patterns in team slack, adopted by colleagues
- **Insight:** Senior = good at REVIEWING AI, not just using it

### 8. Cross-team Collaboration → **Heart + Humility**
> *"Tell me about teamwork."*
> ⚠️ Critical reframe cho solo dev — "I always collab cross-team"

**S:** Chat feature requires: BE API, iOS parity, Design UI, QA automation
**T:** Tôi Android solo, nhưng tech decision owner cho mobile parity
**A:**
- **With BE:** Define API contract first (OpenAPI spec), pair-review, mock server for parallel dev
- **With iOS:** Weekly sync, agree data model + state transition, doc share
- **With Design:** Design review mỗi screen, propose Compose constraints
- **With QA:** Write test plan, provide testable builds mỗi sprint, automation handoff
- Doc: single-page "mobile chat spec" updated weekly, link in all tickets
**R:**
- Feature shipped Android + iOS same day
- Zero cross-platform discrepancy bug
- API contract + spec doc re-used cho 2 features sau
- **Reframe:** dù "solo" code Android, tôi là hub của 4 stakeholders

## 🎙️ Luyện practice

### Sáng (3h):
- Edit 8 stories hoàn chỉnh (với số liệu thật của bạn)
- Record voice từng câu, 2-3 minutes mỗi

### Chiều (3h):
- Mock behavioral full 30p random
- Self-review: có "I" không "we" không? có metrics không? STAR structure chuẩn không?

### Tối (2h):
- Review flashcards từ Day 20
- Tự quiz 10 câu Android deep dive
- Ngủ sớm

## ✅ Final checklist trước pv Grab

- [ ] 8 STAR stories, record OK
- [ ] 15 Android deep dive Qs đáp articulate
- [ ] 3 system design cases (chat, ride, payment) solid
- [ ] 1 LeetCode Medium → 30-40p
- [ ] CV + LinkedIn cập nhật
- [ ] Setup zoom/mic/camera test
- [ ] Nghỉ ngơi đêm trước

## 🔗 Resources

- [Grab culture & values](https://www.grab.careers/en/about)
- [STAR method guide](https://www.themuse.com/advice/star-interview-method)
- [Behavioral questions bank](https://github.com/viraptor/reverse-interview)

---

## 📝 Interview questions về chủ đề này

- [Behavioral Q&A — 13-behavioral.md](../references/interview-questions/13-behavioral.md)
- [CV deep-dive drill — 19-cv-deepdive-drill.md](../references/interview-questions/19-cv-deepdive-drill.md)
- [Reverse interview — 20-reverse-interview.md](../references/interview-questions/20-reverse-interview.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
