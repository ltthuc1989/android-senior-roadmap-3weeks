# Behavioral STAR Stories — Solo Dev → Leadership Reframe

> ⚠️ Vì bạn mostly solo, phần này đặc biệt quan trọng. Reframe = tech lead cho chính project solo của mình.

## 🎯 Core Principle

**Solo dev KHÔNG phải weakness.** Nó là:
- "Tôi own end-to-end" (vs chỉ làm 1 phần)
- "Tôi decide tech stack" (vs follow senior)
- "Tôi document for future" (vs dựa code review)
- "Tôi mentor via docs + blog" (vs 1-1 formal)
- "Tôi cross-team collab" (vs chỉ in-team)

Khi framed đúng, solo dev = **tech lead for 1-person team**.

---

## 📐 STAR Template

```
⏱️ TARGET TOTAL: 90 seconds (NOT 2-3 min). Verify report L7 fix.
   Pv muốn ngắn-chặt-có-metrics. Dài hơn 90s → interviewer thiếu time hỏi follow-up.

S — Situation (15s)
  [Company, year, product scale — 1 câu]
  [Problem với impact concrete]

T — Task (10s)
  [MY specific role — không "we"]

A — Action (45s — longest, phần quan trọng nhất)
  [2-3 decisions I made, với reasoning ngắn]
  [Specifics: tech stack, process]
  [1 challenge + how overcame]

R — Result (20s)
  [Hard metrics: %, time, users, revenue]
  [1 câu learning (shows humility)]
```

**Lưu ý:** 90s là pitch time. Interviewer sẽ follow-up thêm 1-2 min → tổng câu story ~3-4 min có tương tác.

**Grab values mapping:**
- **Heart** — care for users/team
- **Hunger** — growth, drive, impact
- **Honour** — integrity, hard decisions
- **Humility** — learn from mistake, open to feedback

---

## 📚 8 Fully-Written Stories

### Story 1: Tech Decision Ownership
**Values:** Hunger + Honour
**Trigger:** "Tell me about a technical decision", "biggest architecture decision"

**S:** Năm 2023 tại [cty X], legacy app 5 năm tuổi đang bottleneck — crash rate 4%, build time 8 phút, dev experience tệ. Team đã đề cập refactor 1 năm nhưng không ai dám commit.

**T:** Tôi được giao làm tech lead cho project rebuild mobile layer (solo dev, 6 tháng runway, kept production app live during migration).

**A:**
- Spent 2 tuần đầu research: so sánh 3 architectures — MVP legacy, MVVM+LiveData, MVVM+Flow+Clean Arch
- Prototype 2 approach khả thi trong 1 tuần mỗi — build same feature với mỗi stack
- Write **ADR (Architecture Decision Record)** justify Clean Arch + Kotlin Flow + Hilt, với số liệu: build time estimate, migration risk, team skill transfer
- Present ADR với engineering manager + stakeholders, gather pushback → updated ADR
- Buy-in secured → start implementing
- Setup pattern: 1 feature at a time, strangler-fig migration — old + new code chạy parallel
- **Blocker encountered:** Hilt + legacy Dagger coexist khó → write bridge module, document pattern
- Mid-way: discover 1 anti-pattern (overused UseCase for CRUD) → write guideline để team tương lai tránh

**R:**
- Shipped v2 in **5 months** (ahead of 6-month target)
- Crash rate **4% → 0.9%**
- Code coverage **20% → 75%**
- Build time **8m → 3m**
- ADR trở thành template cho 3 projects follow-up
- 2 engineers junior sau này onboard chỉ cần đọc ADR + architecture doc, không cần 1-1 training

**Reframe:** Tôi solo code, nhưng act như tech lead — research, decide, document, mentor via docs.

---

### Story 2: Failed Project + Lesson
**Values:** Humility + Honour
**Trigger:** "Tell me about a time you failed", "biggest mistake"

**S:** 2022, Project migrate 1 feature module sang Kotlin Multiplatform để share với iOS team (different team). Committed 1 sprint (2 tuần).

**T:** Solo dev Android side, deliver shared KMP module, align với iOS.

**A:**
- Underestimate complexity: KMP build setup, CI/CD cross-platform, iOS framework publishing
- Over-commit timeline mà không check iOS team có bandwidth integration-test không
- Day 5: iOS team block vì Xcode version incompatible với K/N
- Day 10: Framework publish broken → sprint burndown flat
- **Decision:** escalate to manager day 10 (không chờ sprint end), be transparent: "sprint sẽ miss, đây là root cause, đây là plan Recovery"
- Finish core functionality in week 3 (1 tuần OT), ship late

**R:**
- Feature ship delayed 1 sprint
- **Real lesson documented in post-mortem:**
  1. Cross-team work cần pre-alignment meeting trước, không giả định
  2. Spike unknowns 1 tuần trước commit
  3. Escalate sớm, không sau sprint end
- Post-mortem shared với engineering team, adopted "cross-team dependency template"
- Subsequent 3 projects I led: 0 timeline slip, nhờ apply template
- **Growth:** tôi học được "humility trong commit" quý hơn "ego của ship on time"

---

### Story 3: Biggest Impact
**Values:** Hunger
**Trigger:** "Biggest achievement", "most proud of"

**S:** 2023, [App X] peak users 500K/day, cold start đo được 5s p50 → 30% users bounce trong 10s đầu. Business tracking: $X/month revenue loss.

**T:** Solo on this optimization effort, 1 tháng runway, target cold start < 1.5s.

**A:**
- Profile cold start với Perfetto System Trace → identify:
  - 1.2s synchronous Firebase init
  - 800ms JSON parse (Gson, large config)
  - 600ms Activity layout inflate (deep view hierarchy)
  - 500ms SharedPreferences read
- Fixes:
  - App Startup library — lazy init Firebase (defer non-critical)
  - Migrate Gson → kotlinx-serialization (-40% parse time)
  - Convert XML → Compose (lazy render), remove 3 ViewGroups layers
  - EncryptedSharedPreferences → DataStore Proto (async)
  - Generate **Baseline Profile** for main user flow
- Validate với Macrobenchmark CI integration — catch regression
- Soak test 1 tuần on beta users

**R:**
- **Cold start 5s → 1.2s (-76%)**
- Bounce rate **30% → 12%**
- **Retention D1 +15%**
- Revenue impact: $Y/month recovered (per analytics team)
- Wrote team guideline "Startup Time Budget" — every PR with >100ms startup increase requires review
- Shared learnings as internal tech talk — 40 engineers attended

---

### Story 4: Mentor / Onboard via Docs
**Values:** Heart
**Trigger:** "How do you share knowledge?", "mentor junior"

**S:** 2024, mặc dù team Android chỉ có tôi, có 1 intern + 1 fresher backend muốn contribute mobile.

**T:** Tôi dù không có formal "manager" role, tình nguyện onboard 2 bạn trong 3 tháng.

**A:**
- **Week 1:** Write comprehensive onboarding doc:
  - Architecture decision doc link
  - "Your first PR" guide — setup, build, common pitfalls
  - "How we do code review" doc (even for solo — self review framework)
- **Week 2-4:** Pair program 3 session đầu mỗi intern
- Weekly 1-1 30 phút per person — not just code, career goals
- Assign **feature end-to-end nhỏ** (DB → API → UI → test) — scope narrow nhưng full stack ownership
- Code review pattern: explain "why" (link to doc) không chỉ "what fix"
- Quarterly review với growth goals per person

**R:**
- Intern shipped **2 features production**, full-time offer accepted
- Fresher ported 3 screens Android, published to Play Store
- Onboarding doc template adopted by 2 other teams
- **Insight:** dù solo, tôi scale knowledge qua tài liệu + review
- Both persons later cited me as "most impactful mentor"

---

### Story 5: Push-Back Stakeholder
**Values:** Honour
**Trigger:** "Tell me about disagreement", "push back"

**S:** 2024, PM request "ship Chat feature in 2 weeks before Q3 OKR deadline" — scope implied: real-time, offline, encryption, group chat.

**T:** Tôi solo dev Android chat, assess feasibility.

**A:**
- Break down scope realistically:
  - 2 weeks cover: text-only 1-1 chat, online-only, no encryption — v1 MVP
  - Full scope: 6-8 weeks phased
- Write **tech risk doc** with 3 options:
  1. Full scope 2 weeks → unrealistic, outlined risks
  2. MVP 2 weeks + Full 6 weeks phased ✅
  3. Push deadline out → impact OKR
- Schedule meeting with PM + designer + manager
- Present data-driven, not emotional
- Propose: ship MVP Q3, Full Q4 with weekly check-ins
- Negotiated: agreed on option 2, with clear scope split

**R:**
- MVP shipped on time Q3, quality maintained (no tech debt from rush)
- Full scope delivered Q4 as committed
- **PM adopted this framework** for subsequent features
- Later, same PM proactively asked "what's realistic scope?" before setting deadlines
- **Key insight:** push-back with numbers + alternative = productive. Push-back by "I don't agree" = unproductive.

---

### Story 6: Learn New Tech Fast
**Values:** Hunger
**Trigger:** "How did you learn X quickly?"

**S:** 2024, project yêu cầu migrate 10 screens từ XML Views → Jetpack Compose trong 1 tháng. Tôi có 0 Compose production experience, 8 năm Android XML.

**T:** Solo migrate, maintain production quality.

**A:**
- **Week 1 — Fundamentals:**
  - Google Codelab Compose Basics + State
  - Build mini sample app cho mỗi concept: recomposition, side effects, state hoisting
  - Read [Thinking in Compose](https://developer.android.com/develop/ui/compose/mental-model)
- **Week 2 — First migration:**
  - Pick simplest screen (login), migrate 1-1 với XML version
  - Write Compose test, measure recomposition count
  - Setup Compose compiler metrics → identify unstable params
- **Week 3 — Scale up:**
  - Build 5 shared components (Button, TextField, Loading, Error, Empty)
  - Migrate 5 screens using components
  - Write [migration guide internal](XML → Compose) for team
- **Week 4 — Polish + regression:**
  - Remaining 5 screens
  - Full regression test suite
  - Macrobenchmark before/after

**R:**
- **10/10 screens migrated on time**
- APK size **-15%** (removed View layer)
- Recomposition optimized — all UI state `@Immutable`
- Internal blog post **"XML → Compose Migration Playbook"** became reference for 2 subsequent team migrations
- **Insight:** fast learning = structured (codelab → sample → production, không skip step)

---

### Story 7: AI Tool Productivity
**Values:** Hunger + Humility
**Trigger:** "How do you use AI?", "productivity tools"

**S:** 2024-2026, team-wide push to adopt AI coding tools. I evaluated Cursor, Claude Code, GitHub Copilot.

**T:** Integrate AI into daily workflow without sacrificing code quality.

**A:**
- **Experiment 1 month:** use each tool, compare on same tasks
- Settled on: Cursor for Android Studio parallel, Claude Code for long tasks
- **Use cases where AI helps:**
  - Boilerplate: ViewModel + test + Hilt module ~5 min → 1 min
  - Refactor: LiveData → Flow across 10 files
  - Debug: paste stack trace + code → suggested root cause
  - Documentation: KDoc generation
- **Critical insight — AI makes mistakes:**
  - Found 3 recurring patterns I had to review:
    1. Deprecated APIs: `collectAsState()` → fix to `collectAsStateWithLifecycle()`
    2. Deprecated tests: `runBlockingTest` → `runTest`
    3. Missing edge cases: null handling, empty list
- Developed **review gate** process: compile → test → read for edge cases
- Shared **prompt templates** in team Slack — 5 engineers adopted my patterns
- Wrote internal doc "AI Code Review Checklist"

**R:**
- **Productivity +30%** on boilerplate work (self-measured over 2 months)
- **Zero regression** from AI-generated code (thanks to review gate)
- Team-wide review checklist adopted
- **Senior insight:** AI amplifies senior judgment. Junior tempted to copy-paste; senior = good reviewer of AI output.

---

### Story 8: Cross-Team Collaboration (SOLO DEV REFRAME)
**Values:** Heart + Humility
**Trigger:** "Tell me about teamwork", "cross-team work"
⚠️ **This story is CRITICAL for reframing solo dev as "always collab cross-team"**

**S:** Build Chat feature in [App X]. Though I was solo Android dev, feature required coordinating with:
- Backend team (3 engineers) — chat API, WebSocket gateway
- iOS team (2 engineers) — platform parity
- Design team (1 designer) — UX
- QA team (2 engineers) — automation
- Product (1 PM)

**T:** I was mobile tech lead for this feature — Android code owner + Android-iOS parity steward.

**A:**
- **With Backend:**
  - Co-designed API contract (OpenAPI spec)
  - Pair-reviewed WebSocket message format
  - Set up mock server (WireMock) for parallel development
  - Weekly API review sync
- **With iOS:**
  - Weekly 30-min sync on behavior parity
  - Co-authored "Mobile Chat Spec" doc — single source of truth for both platforms
  - Agreed on message state machine (Pending → Sent → Delivered → Read)
  - Shared edge case handling (offline, duplicate, order)
- **With Design:**
  - Design review per screen
  - Proposed Compose constraints (avoid over-nested layouts)
  - Co-created Figma spec with handoff notes
- **With QA:**
  - Wrote test plan together
  - Provided testable debug builds every sprint
  - Handoff automation targets (what to automate vs manual)
- **With PM:**
  - Weekly scope check-in
  - Flag risks early (see Story 5 for example)
- **Communication pattern:**
  - Single-page living doc "Mobile Chat Spec" linked in every ticket
  - Public slack channel #chat-eng — decisions in channel, not DM

**R:**
- Feature shipped **Android + iOS same day**
- **Zero cross-platform discrepancy bugs** in first month
- API contract + spec doc **reused for 2 subsequent features**
- Weekly sync pattern **adopted as team standard**
- **Reframe insight:** Though I "solo code" Android, I was the **hub of 5 teams**. Tech lead work ≠ managing people; it's enabling multiple teams to deliver coherently.

---

---

### Story 9: Changed My Mind From Junior Input ⚠️ V2 FIX (Humility)
**Values:** Humility (strongest), Honour (secondary)
**Trigger:** "Tell me a time you were wrong", "when did a teammate change your mind", "how do you handle disagreement from a junior"

**S (15s):** Năm 2024, tôi đang design migration RxJava → Coroutines cho module network (8 năm legacy code, 50+ class). Approved architecture: wrapper adapter layer để migrate dần. Junior dev mới join 3 tháng (team X) propose approach ngược — migrate "edge-first", bắt đầu từ leaf class, không adapter.

**T (10s):** Lead migration, nhưng decision đã lock. Junior push back trong design review.

**A (45s):**
- Lúc đầu defend approach của tôi (adapter safer, incremental, rollback dễ).
- Junior argue: adapter tạo tech debt layer lâu dài, migration "edge-first" rủi ro ngắn hạn cao nhưng codebase sạch sớm hơn 3 tháng.
- Thay vì bác bỏ, tôi ask "show me a concrete example". Junior POC 2 class trong 1 ngày → clean hơn hẳn adapter version tôi đã sketch.
- Tôi convene team review lại — present cả 2 approach, công khai nói "I changed my mind, junior's approach is better because X Y Z". Team vote adopt edge-first.
- Mentor junior trong review: show git history của tôi qua 8 năm — 2 lần tôi chọn adapter trong tình huống tương tự và regret sau 1 năm.

**R (20s):**
- Migration hoàn thành trong 4 tháng (so với 7 tháng estimate ban đầu).
- Zero regression bugs trong network layer post-migration.
- Junior promote sau 6 tháng. Tôi học: "8 năm kinh nghiệm không auto-đúng. Fresh eyes often see pattern tôi miss vì familiarity."
- **Reframe insight:** Humility is practical: tôi save team 3 tháng chỉ bằng listening + ask "show me".

---

### Story 10: Privacy / Security Ownership ⚠️ V2 FIX M9
**Values:** Honour (strongest), Heart (secondary)
**Trigger:** "Tell me about a security/privacy incident", "hard decision with integrity", "when did you push back on PM/stakeholder"

**S (15s):** Năm 2023, PM request thêm analytics event track "user's phone number + current location" mỗi 30s khi app foreground — để improve ride matching ETA. Backend đã sẵn sàng; chỉ cần 2 ngày dev để ship.

**T (10s):** Solo dev cho mobile layer. Yêu cầu reach tôi trước compliance review.

**A (45s):**
- Đầu tiên tôi ship thử trong feature branch, nhưng khi review Firebase payload, realize: phone number PII + location granularity = GDPR/Vietnam Data Protection Law violation nếu không consent + retention policy rõ.
- Thay vì "ship rồi khi compliance phàn nàn thì fix" (easy path), tôi pause PR + viết 1-page risk memo: (1) legal exposure, (2) user trust nếu leak, (3) alternative — gửi lat/long coarse-grained + hash phone, không raw PII.
- Push back với PM qua 30p sync — show precedent từ EU case where similar tracking cost fine $20M.
- PM ban đầu frustrated (timeline impact), nhưng accept khi tôi propose Plan B ship trong 3 ngày (+1 ngày so với original) với coarse location + hashed ID.
- Coordinate với legal/compliance team để formally review design — tạo precedent cho team future.

**R (20s):**
- Ship Plan B trong 3 ngày. ETA accuracy giảm 8% nhưng acceptable.
- Compliance team sau đó dùng risk memo của tôi làm template cho các feature analytics khác.
- 6 tháng sau, local DPA audit — team passed clean, Grab-tier issue không xảy ra.
- **Reframe insight:** Solo dev doesn't mean "just code" — tôi acted as **privacy owner** vì không ai khác own vị trí đó. Honour = thừa nhận PM constraint nhưng không cave principle.

---

## 📊 Values Rebalance Check (V2 FIX H2)

| Grab Value | Stories |
|------------|---------|
| **Heart** | Story 5 (Mentor via docs), Story 10 (privacy — care for users) |
| **Hunger** | Story 1 (Tech decision), Story 3 (Learn fast), Story 6 (Impact), Story 8 (Cross-team) |
| **Honour** | Story 1, Story 2 (Failed project), Story 4 (Push back), Story 10 (Privacy) |
| **Humility** | Story 2 (Failed), Story 7 (Peer feedback), Story 9 (Changed mind from junior) |

✅ Mỗi value có ≥ 2 stories. Humility được rebalance mạnh (verify report flag Humility là gate quyết định).

**Pv tip:** Interviewer Grab (Head of People) hay dùng Humility làm **final filter**. Candidate tech strong + ego → thường bị reject. Story 9 + Story 2 là bộ đôi strong signal.

---

## 🎙️ Practice Technique

### Record voice
Each story 2-3 min. Record, listen back. Note:
- "We" used instead of "I"? → fix
- Missing metrics? → add
- Rambling? → tighten

### Peer practice
Trade with friend: 1 asks, 1 answers. 2x day.

### Interviewer follow-up
Expect "dig deeper" questions:
- "What specifically did you do when you discovered X?"
- "What would you do differently?"
- "How did others react?"
- "What was most difficult about this?"

Have 1-2 sentence answer ready for each.

## ❌ Mistakes to Avoid

1. "We did X" — always "I did X, team supported by Y"
2. No metrics — always quantify
3. Blame others — focus on your action
4. Vague timeline — "6 months" not "a while"
5. All 8 stories same company — spread across 2-3 companies
6. Story too long (>4 min) — trim
7. No learning — always extract lesson

## 🎯 Grab-specific tips

- Reference **Grab values** subtly ("learning from mistake" = humility)
- Know **Grab SEA context** — mention if story applies (low-end devices, 3G, multi-country)
- Have 1 story about **impact on users** (Heart)
- Have 1 story about **hard decision with integrity** (Honour)
