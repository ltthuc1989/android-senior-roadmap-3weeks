# CV Deep-Dive Drill — 10 Scenarios (8 năm KN solo → leadership reframe)

Interviewer senior Grab thường pick 1 dòng CV và **drill 30-45 phút** vào đó. Candidate 8 năm KN **1 mình 1 project** là weak spot lớn nhất — mục này dạy cách reframe sang leadership/collaboration signal.

← [Back to index](README.md)

---

> **Cách luyện:** Đọc Scenario, che phần "Strong answer". Tự nói ra answer của mình (ghi âm). So với Weak answer để xem có mắc không. Đọc Strong answer để copy structure (STAR + metrics + "I" thay "we" + follow-up chain).

---

## Scenario 1: "Why did you work solo for so long?" (the elephant question)

**Trigger:** Interviewer thấy CV toàn solo project, hỏi thẳng.

**Interviewer:** "I see most of your experience is working alone on apps. Walk me through why — and how it shaped your skills."

### 🪤 Weak answer

> "Em ở công ty nhỏ, project em làm 1 mình. Em cũng muốn làm team nhưng không có cơ hội. Em tự học hết mọi thứ."

→ **Why it fails:** passive framing ("không có cơ hội"), blames environment, no story of what you DECIDED to own. Signals you drift wherever current pushes.

### ✅ Strong answer (solo → leadership reframe)

> "Three of my eight years were at companies where I owned Android end-to-end — I was the only Android developer. At first that was by chance, but by year 2 I actively chose it: I wanted to own the **full product lifecycle** — architecture decisions, release train, incident response, user feedback loop. Being 'the whole team' forced me to make calls I'd never have made as an IC on a bigger team: picking the module boundaries for a 50-screen app when nobody would push back, deciding when to pay down tech debt vs ship features — essentially doing a Tech Lead's job without the title.
>
> Gap I'm honest about: I haven't led **people**. I've led **products and decisions**. Joining Grab is specifically because I want to grow the people side — mentoring, PR review culture, cross-team influence — on top of the technical ownership I already have."

→ **Why it works:**
- Reframes solo as **deliberate ownership** (not bad luck)
- Names **specific Tech Lead responsibilities** you've done (architecture, release, incident) — those are the senior criteria
- **Admits the gap honestly** (people leadership) — signals Humility (Grab value) and intellectual honesty
- Ends with **clear growth narrative** — why Grab specifically

### 🔗 Follow-up chain

- **F1:** *"Can you give an example of an architecture decision you'd have escalated if there was a team?"*
  → "The module boundaries question in 2023 for [product]. I went modular with 8 feature modules. A team would have debated 'why not monolith', 'why 8 not 3'. I wrote an ADR, slept on it, consulted an ex-colleague, revisited after a month. I would have shipped a crisper decision faster with a peer to challenge me — that's exactly the kind of friction I'm looking for here."

- **F2 (harder):** *"How did you ensure the quality of your decisions without peer review?"*
  → "Three mechanisms: (1) **ADR documents** — writing it down forces structure; if I can't explain it, it's wrong. (2) **Time delay** — revisit after a week, check if I still agree. (3) **External review** — paid 2 ex-colleagues per quarter to review 3 PRs and critique architecture. Not perfect, but caught 2 serious design flaws in 18 months."

- **F3 (hardest):** *"What's one blind spot you know you've developed from solo work?"*
  → Honest. "I under-communicate async. Working alone, I wrote detailed PR descriptions for future-me. In a team, I need to over-communicate current state so unblocking me doesn't require reading 400 lines. I started practicing on an open-source project 6 months ago to build the muscle."

### 💡 Grab values this hits

- **Hunger** — actively chose ownership path
- **Humility** — admitted gap honestly, has growth plan
- **Honour** — commitment to quality via ADRs even without pressure

---

## Scenario 2: Cross-team decision

**Trigger:** You mentioned "integrated with [X] team's service" on CV.

**Interviewer:** "Tell me about a cross-team decision you had to make — one where your call affected a team outside yours."

### 🪤 Weak answer

> "Em làm app Android, team Backend provide API. Em propose đổi API response structure, họ đồng ý. Thế là xong."

→ **Why it fails:** no tension, no "I convinced them", no decision ownership. Just handoff.

### ✅ Strong answer

> "Two years ago I needed to add real-time location updates for [product]. Backend team wanted to add a REST polling endpoint — they were 3 weeks out, polling was cheaper to build. I believed polling was wrong: battery cost for the user, 5-second staleness, didn't scale to the 200K DAU we were targeting.
>
> I drafted a 1-pager comparing polling vs WebSocket vs SSE — cost in server months, battery in mAh/day, latency P99, operational complexity (cert rotation, reconnect logic). Showed it to the Backend lead. He pushed back on operational cost. I conceded on timing — agreed to polling for MVP, migrate to WebSocket in v2 once DAU validated the investment.
>
> That compromise got us launched in 4 weeks and migrated 3 months later when data supported it. Looking back, I'd have fought for WebSocket harder — we lost ~8% DAU to battery complaints we could have avoided."

→ **Why it works:**
- **Named the tension** (Backend's priority vs mine)
- **Quantified the trade-off** (3 weeks, 5s staleness, battery mAh)
- **Owned the compromise** (did the 1-pager, conceded on timing)
- **Learned from it** (would do differently) — reflection signal

### 🔗 Follow-up chain

- **F1:** *"Why did you back down on the WebSocket push?"* → "Operational cost argument was legit at our size. 3 weeks vs 7 weeks mattered. In hindsight the battery data told a different story than I had estimated — I should have gathered that data before negotiating."
- **F2:** *"How do you ensure you don't become the 'always-arguing Android guy'?"* → "I pick battles. Default position is 'defer to the team that owns it' unless (a) the decision crosses our domain border, (b) I have data they don't, or (c) it's a 1-way-door decision. Polling vs WebSocket was a 2-way door — easy to migrate. If it had been data model design, I'd have fought harder up front."
- **F3:** *"At Grab you'd be one of 30 Android devs. How does your decision-making style change?"* → "Less wide latitude, more depth of focus. In a team of 30 the architecture is decided; my job is (a) catch the subtle correctness/perf issues in my area, (b) mentor newer engineers, (c) propose improvements through RFC when I have data. The research-and-advocate muscle transfers; the unilateral-decide muscle doesn't."

### 💡 Grab values

- **Honour** — advocated for user (battery) even when hard
- **Humility** — conceded on timing, learned from outcome

---

## Scenario 3: Quality without code review

**Interviewer:** "You worked solo — how did you catch bugs that a reviewer would have caught?"

### 🪤 Weak answer

> "Em viết test unit, chạy QA. Em test kỹ trước khi release."

→ **Why it fails:** generic, doesn't explain what SPECIFICALLY compensates for missing reviewer.

### ✅ Strong answer

> "Four mechanisms, in priority order:
>
> 1. **Pre-commit lint + detekt + static analysis** — caught 40% of style/correctness issues a reviewer would catch. Non-negotiable gate.
> 2. **PR-to-self workflow** — I open PRs on a personal branch even though I'd merge them myself. Forces me to re-read with fresh eyes 2+ hours after writing. Caught ~15% more issues.
> 3. **Rubber-duck ADRs** — for non-trivial decisions, 1-page design doc before code. Writing surfaces assumptions that code hides.
> 4. **External paid review** — 2 ex-colleagues reviewing 3 random PRs per quarter. Caught the architectural blind spots in-process couldn't.
>
> Honest limit: 1-line typo bugs I miss at ~2x rate of a team setting. Behavior bugs and architectural drift — caught at acceptable rate."

→ **Why it works:**
- Enumerates **concrete mechanisms** with hit rates
- Admits a **specific limitation** (typo-class bugs)
- Signals operational rigor (pre-commit, ADRs)

### 🔗 Follow-up chain

- **F1:** *"If you joined Grab tomorrow, what review habits would you keep vs drop?"* → "Keep: ADRs for anything > 100 lines. Drop: PR-to-self (team gives real review). Add: read every PR in my sub-area in first 3 months to learn the codebase + team's review language."
- **F2:** *"Show me the git log of a PR that had a bug you caught 2 days later."* → Have a real one ready — be specific.
- **F3:** *"How do you avoid your own ADRs becoming rubber-stamping?"* → "I make myself write the strongest counter-argument first. If I can't write a plausible 'why not', the ADR isn't done."

### 💡 Grab values

- **Honour** — committed to quality bar even alone
- **Humility** — honest about what the solo mode misses

---

## Scenario 4: Walk through architecture of last project

**Interviewer:** "The first line of your CV says '[X] app, 200K users'. Walk me through its architecture — from APK download to showing a feed."

### 🪤 Weak answer

> "App dùng MVVM, Kotlin, Retrofit, Room. Có repository layer, use case layer. Compose UI."

→ **Why it fails:** Reads the stack list. Any junior could. Interviewer wants to see **reasoning + trade-offs**.

### ✅ Strong answer (structure)

> "Walk you through at 3 levels — I'll stop whenever you want to dive.
>
> **Module layout:** 9 modules — `:app` (DI wiring, nav host), `:core:ui` (design system), `:core:network`, `:core:db`, 5 `:feature:*` (home, profile, chat, settings, auth). Chose 5 features because each has a product owner; chose `:core:*` split instead of monolith `:core` to enforce layer boundaries at the build system level.
>
> **Launch path:** APK start → `Application.onCreate` does minimal work (Hilt init, Timber, no DB touches). First Activity shows a Compose splash that subscribes to `authState: StateFlow<AuthState>`. State comes from EncryptedSharedPreferences → Flow. If authed, nav to Home; else Login. Cold start measured 420ms P50, 820ms P95 on mid-tier device.
>
> **Home feed path:** HomeScreen collects `feed: Flow<PagingData<Post>>` from `FeedViewModel`. VM delegates to `FeedRepository.feed()` which returns a `Pager<Int, Post>` over `PostDao` + `FeedPagingSource` that handles server pagination. Offline: Room is source of truth, Remote Mediator refills on scroll bottom. Why remote mediator vs network-only: for 200K users on patchy Indonesia/Vietnam connections, I needed 'open app → see yesterday's feed instantly'.
>
> **Why Compose despite me being new to it:** Decided to adopt in Jan 2024 for new features only. Kept XML for existing 4 fragments. Pay-as-you-go migration — migrated 1 fragment per quarter when touching it anyway.
>
> Stop me where you want to drill."

→ **Why it works:**
- **Multi-resolution** — gives interviewer control of depth
- **Quantified** (modules, screens, timings, users)
- **Decisions have reasons** (not just "it's MVVM")
- **Acknowledges Compose gap** (migration strategy) — Humility + planning signal

### 🔗 Follow-up chain

- **F1:** *"Why 5 features not 3? Isn't that overhead?"* → "It was 3 at month 1. Split chat out when it grew to 15 screens with its own domain (messages, calls). Settings split when auth went deep (biometrics, session mgmt). Over-modularizing early is a mistake; splitting late is cheap."
- **F2:** *"Your cold start is 820ms P95 — Grab's target is <600ms. What's your diagnosis?"* → "Likely Hilt graph size and first Room query. I measured with Baseline Profile generation + Macrobenchmark. Would strip Hilt init to lazy subcomponents, defer non-splash work to IdleHandler, add Startup Initializer ordering."
- **F3 (hardest):** *"If you had to redo the architecture today, what's the one thing you'd change?"* → "Multi-module from day 1, not month 6. Retrofitting modules was 3 weeks of pain. Wouldn't make that mistake twice."

### 💡 Grab values

- **Hunger** — adopted Compose despite gap
- **Humility** — named a mistake openly

---

## Scenario 5: Influence without authority

**Interviewer:** "Tell me about a time you had to influence a decision when you had no authority to make it yourself."

### 🪤 Weak answer

> "Em là 1 mình team Android, em luôn có authority. Em không có ví dụ cụ thể."

→ **Why it fails:** closes the door. Every solo dev has to influence PM/Design/Backend.

### ✅ Strong answer

> "The clearest one: in 2024 our PM wanted to ship a feature that required disabling TLS cert validation for a specific partner API. He had a deadline from the partner. I had no authority over product scope.
>
> I did three things:
>
> 1. **Translated the risk** to language PM understood — not 'MITM attack risk' but 'if this leaks, we're the lead story in the newspaper, our retention drops 20%, and we have to respond to the regulator'.
> 2. **Offered a path** — 7 extra days to set up certificate pinning for just that partner. Priced the delay.
> 3. **Named the decision owner** — made it clear this was his decision but I needed it in writing that he chose to proceed without pinning.
>
> He took the 7 days. I think the 'in writing' line was what tipped it — not the risk explanation."

→ **Why it works:**
- Specific tension (security vs deadline)
- **3 concrete tactics** named (translate, offer alternative, own the record)
- **Honest about what actually worked** — not the moralizing, the paper trail

### 🔗 Follow-up chain

- **F1:** *"What if he had chosen to ship without pinning?"* → "Documented the decision + risk + my dissent in our RFC tool. Shipped the feature because that was the business call, but kept the record. Six months later nothing happened; could have happened though."
- **F2:** *"Would you do the same at Grab where there's a security team?"* → "No. I'd loop in Security day 1 — they're the right authority. At a small shop I was the de facto security advocate; at Grab I'd be a collaborator with the real team."
- **F3:** *"What if the PM was your manager?"* → "Same tactics. Decision-making level up doesn't change the risk analysis. Does change the delivery — more written, less verbal, more loop-in of peers so it's not just me pushing."

### 💡 Grab values

- **Honour** — advocated even without authority
- **Humility** — accepted the business owner's call

---

## Scenario 6: Biggest technical mistake

**Interviewer:** "Tell me about your biggest technical mistake and what you learned."

### 🪤 Weak answer

> "Em từng deploy 1 lỗi nhỏ, phát hiện và fix ngay." (humble-brag)
> OR
> "Em không nhớ fail cụ thể."

→ **Why it fails:** signals lack of real-world scars. Senior-level interview expects a real fail story.

### ✅ Strong answer (template — fill with YOUR real story)

> "2023. Shipped a 'performance improvement' PR that rewrote our image cache from a 3rd-party library to a hand-rolled LRU. I measured on a Pixel 6 — looked great, 30% faster hits, 40% less memory. Promoted to prod.
>
> Week 2, crash rate on Xiaomi devices went from 0.2% to 3.1%. Took me 4 days to trace: the stock library handled a specific Xiaomi MIUI codepath where `Bitmap.recycle()` on an already-recycled bitmap didn't throw on older devices but did on MIUI 14. My code didn't have that defensive path.
>
> **What I did:** rolled back. Shipped a hotfix the next day. Wrote a postmortem.
>
> **What I learned:**
> 1. **Device fleet reality** — my benchmark on Pixel wasn't representative. Our Indonesia/Vietnam users were 60% MIUI/HarmonyOS. Added Firebase Test Lab multi-device matrix to CI.
> 2. **3rd-party libraries encode battle-tested edge cases** — I underpriced the implicit knowledge. Now I ask 'what are the ugly fixes the library has?' before replacing.
> 3. **Rollout gating** — I had no staged rollout. Added phased rollout + Crashlytics alerts to our pipeline.
>
> That taught me more than any successful PR."

→ **Why it works:**
- Specific story (year, platform, devices)
- **Quantified impact** (0.2% → 3.1% crash)
- **3 structural fixes** (not just "be careful next time")
- Natural tone — not rehearsed

### 🔗 Follow-up chain

- **F1:** *"Why didn't CI catch it?"* → "No MIUI in CI. That was the gap. Fixed after."
- **F2:** *"Would you still hand-roll if you could redo?"* → "Not that one. Good rule: hand-roll when the library's shape doesn't match, not for perf unless you have data. I didn't have data — I had a hypothesis."
- **F3:** *"How did you handle the team / stakeholders?"* → "Same-day update to Slack, postmortem next day, action items shared. No drama. Owning it directly is faster than defending."

### 💡 Grab values

- **Honour** — owned the fail without excuses
- **Humility** — learned structurally, not just tactically

---

## Scenario 7: A project that failed

**Interviewer:** "Tell me about a project that failed — your role in the failure."

### 🪤 Weak answer

> "Project X bị cancel vì công ty đổi chiến lược, không phải lỗi của em."

→ **Why it fails:** zero ownership. Even on strategic cancellation, ask "what did I do that contributed".

### ✅ Strong answer

> "2022. We were building an in-app video calling feature for a food-delivery app. Shipped V1, usage was 0.3% of orders. V2 planned. Six months in, canceled.
>
> **My role in the failure:**
> 1. **Jumped to implementation before validating need.** I had opinions on which SDK (Agora vs Twilio), argued those for 2 weeks. The actual question — *do users want video for food orders?* — wasn't answered. A user interview in week 1 would have shown 'no, they just want to call driver'.
> 2. **Didn't push back hard enough on scope.** PM said 'HD, screen share, recording' day 1. I knew we wouldn't use half of it but didn't fight to strip. Shipped feature-heavy, discovery-slow V1.
> 3. **Measured wrong.** I measured technical success (call connect rate 94%, acceptable P99 latency). Didn't track business signal (is this driving retention, support call volume down?). When PM asked for V2 ROI, we had technical metrics not business.
>
> **Learned:** my job isn't to build the SDK integration correctly. It's to ensure the technical investment matches a validated user need and that we measure the right thing. On the next product call I pushed hard on 'what are we measuring at month 3?' before any coding."

→ **Why it works:**
- **Doesn't blame** PM, company, or market
- **3 specific ownership failures** named
- **Behavior change** that resulted, concretely

### 🔗 Follow-up chain

- **F1:** *"Why didn't you push the 'is this needed' question harder?"* → "Mix of status (PM was senior, I was 2 years in), and I was excited about video SDK integration. Both are on me."
- **F2:** *"Could you have unblocked a different outcome?"* → "If I'd pushed for a 2-week spike with a crappy prototype and 10 user interviews, we'd have killed it by month 2. Saved 4 months of eng time."
- **F3:** *"How do you balance engineering curiosity vs product discipline now?"* → "Default: assume I'm wrong about user need; prove otherwise. Specifically — before > 2 weeks of eng on new feature, I want a signal: user interview, A/B pilot, similar feature retention in peer company."

### 💡 Grab values

- **Honour** — owned the failure specifically
- **Humility** — named status dynamic as a factor
- **Heart** — reframed job as "does user actually want this"

---

## Scenario 8: Ship vs polish

**Interviewer:** "Give me an example where you had to decide between shipping and polishing."

### 🪤 Weak answer

> "Em luôn ship on time, polish sau."

→ **Why it fails:** generic, doesn't show you can distinguish WHEN to polish.

### ✅ Strong answer

> "Three recent examples with different outcomes:
>
> **Ship-first, polish later:** Chat UI redesign. Shipped V1 with slightly janky transitions. Users' actual pain was message loss on network flap — fixed that first. Polished animations v2, nobody noticed the lag was gone.
>
> **Polish-first, don't ship:** Biometric login. First version had a 2% false-reject rate. Specced for 0.5%. Did NOT ship. Reason: retention impact of trust break is asymmetric — one bad experience, user disables and never re-enables. Spent 3 extra weeks tuning the threshold algorithm.
>
> **Ship with experimental flag:** New video codec. Shipped behind a feature flag to 5% users, monitored crash + CPU metrics for 2 weeks before full rollout.
>
> **Decision rule:** polish-first if (a) trust-breaking (crashes, data loss, security) or (b) 1-way door (hard to migrate off later). Ship-first for cosmetics and non-critical UX."

→ **Why it works:**
- **3 concrete examples** with different outcomes
- **Explicit decision rule** that applies broadly
- Signals you **think in trade-offs**

### 🔗 Follow-up chain

- **F1:** *"What's the longest you've held back a ship?"* → Pick real one. Be specific.
- **F2:** *"When did your 'polish-first' rule turn out wrong?"* → Have one. "Spent 3 weeks optimizing a feature nobody used — should have shipped it rough, measured usage, THEN decided to polish. Overfit the rule."
- **F3:** *"At Grab you ship to 200M users. Does your rule change?"* → "Yes — bar for 'ship-first' goes up because the blast radius of a bad ship is massive. Feature flags, staged rollout, metric-gated promotion become table stakes."

### 💡 Grab values

- **Hunger** — ships fast on cosmetics
- **Honour** — holds back on trust-critical

---

## Scenario 9: Teach me something you learned recently

**Interviewer:** "In 3 minutes, teach me something non-trivial you learned in the last 6 months."

### 🪤 Weak answer

> "Em học Compose, nó dùng declarative UI..." (surface-level)

→ **Why it fails:** anyone can give the textbook summary. Interviewer wants to see **how you absorb new things**.

### ✅ Strong answer (template — fill with YOUR topic)

> "**Strong-skipping mode in Compose Compiler 2.0** (Kotlin 2.x). Took me ~2 weeks to internalize.
>
> **The problem it solves:** before, a composable only skipped recomposition if ALL its params were `@Stable`. In practice, that meant `List<Post>` from Paging never counted stable, causing cascade recompose on scroll.
>
> **What changed:** in Compose Compiler 2.0, strong-skipping mode marks a composable as skippable if (a) all params are stable OR (b) params that aren't stable compare equal by `.equals()`. So a lambda that captures the same values across recompositions is now 'effectively stable'.
>
> **The gotcha:** lambdas allocated per recomposition still look different to Compose unless you `remember` them or they capture no vars. So the common pattern `onClick = { vm.open(id) }` in a list still breaks skipping — need `remember(id) { { vm.open(id) } }`.
>
> **How I learned it:** read the Compose Compiler release notes, didn't understand the implications, then profiled my own app with Compose Layout Inspector, saw cascade recompose, chased down WHY it happened, found the Jake Wharton talk on it, re-read the release notes, now it clicks.
>
> **Why I care:** my app has long lists; 20% CPU savings on Pixel 4a mid-tier when fixed."

→ **Why it works:**
- **Specific topic** (not "I learned Compose")
- **Explains WHY the feature exists**, not just WHAT it does
- Shows **the learning process** (release notes → profiling → talk → re-read)
- **Quantifies impact** in your own work

### 🔗 Follow-up chain

- **F1:** *"If a junior asked you to explain this, how?"* → Simplify further. "Compose tracks whether UI needs to redraw. Strong-skipping is a smarter version of that tracking. Here's a concrete example of when it matters: ..."
- **F2:** *"What's a tangential thing this led you to learn?"* → "Reading Kotlin IR output from kotlinc — I wanted to see what the compiler plugin actually generates."
- **F3:** *"What's the limit of your understanding?"* → "I can use it; I can't contribute to the compiler plugin yet. That's 3-6 months more study."

### 💡 Grab values

- **Hunger** — actively learning on own time
- **Humility** — honest about edge of knowledge

---

## Scenario 10: Disagreement with teammate (solo-dev reframe)

**Interviewer:** "Tell me about a disagreement with a teammate — how you resolved it."

### 🪤 Weak answer

> "Em làm 1 mình nên không có disagreement team." (closes door)

→ **Why it fails:** You've worked with PMs, Design, Backend, QA, external consultants. All disagreements count.

### ✅ Strong answer (reframe — non-Android teammate)

> "I didn't have other Android devs, but I had Backend, Design, PM as daily peers. One that stuck:
>
> **Context:** 2023, our Designer proposed a bottom-sheet pattern for checkout. I pushed back — on Samsung One UI 5 the bottom-sheet collides with the gesture nav bar and causes 15% of users to accidentally dismiss on drag-close.
>
> **Disagreement:** Designer had user research showing bottom-sheet was preferred on iOS; wanted parity. I had crash reports showing the gesture-nav collision specifically on Samsung mid-range (50% of our Vietnam fleet).
>
> **How we resolved:** We agreed Designer owned the pattern choice, I owned the platform fidelity. I built a prototype with a 'hybrid' — bottom-sheet that transitions to a full-screen modal on Samsung + Android 10+ gesture nav. She tested with 10 users, patterns kept iOS-like preference, no accidental dismisses. Shipped.
>
> **What I learned:** disagreement is better resolved by 'prototype what we both want' than 'argue which we want'. Costs 2 days; avoids weeks of back-and-forth."

→ **Why it works:**
- Reframes "no Android teammate" into "I had cross-functional teammates"
- **Specific disagreement** (data on both sides)
- **Clean resolution process** — ownership split + prototype
- **Generalizable lesson** — prototype > argue

### 🔗 Follow-up chain

- **F1:** *"What if the Designer had refused the hybrid?"* → "Escalate to the person who owns the user outcome — in that team, the PM. Present both options with data. PM calls it."
- **F2:** *"What if you had been working with 5 Android devs — how would the conversation change?"* → "I'd bring 1-2 of them into the gesture-nav data side. The dynamic shifts from 'me vs Design' to 'Android platform concern vs Design pattern preference' — healthier framing."
- **F3:** *"Describe a time when you were wrong in such a disagreement."* → Have one real. "Argued against adding Firebase A/B Testing dependency — too heavy, said I could hand-roll. Designer was right that native was fine — I over-engineered for a problem we didn't have."

### 💡 Grab values

- **Humility** — reframed solo-dev honestly
- **Honour** — advocated for user platform fidelity

---

## 🧰 Reframe toolkit — use for any scenario

When interviewer asks a "team/leadership/collaboration" question and you only have solo-dev stories:

1. **Never say** "I worked alone so no example" — always find the nearest-neighbor story
2. **Expand "team" to include** PMs, Designers, Backend, QA, external consultants, open-source maintainers
3. **Reframe "I did X alone" as "I owned the X that in a team would be split across N people"**
4. **Name the gap honestly** — don't claim leadership you don't have; name what you DO have (ownership, breadth of decision-making, discipline mechanisms)
5. **Always end with the learning arc** — what you'd want to grow in that gap at Grab specifically

**The pattern:** acknowledge gap → reframe signal present → articulate growth goal. In that order.

← [Back to index](README.md)
