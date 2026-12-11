# Reverse Interview — 15 Questions for the Interviewer

Phần "do you have any questions for us?" là signal seniority mạnh. Senior hỏi câu đáng hỏi, không hỏi "What's the team culture like?".

← [Back to index](README.md)

---

> **Cách dùng:** Chọn **3-5 câu phù hợp với từng round** (HM/tech lead/peer). Đừng hỏi hết 15 câu trong 1 round — dấu hiệu rehearsed.
>
> Format mỗi câu dưới đây:
> - **Signal it sends** — seniority hoặc concern mà câu hỏi báo
> - **Best to ask** — người nên hỏi
> - **🚩 Red flag** — câu trả lời đáng lo
> - **🟢 Good answer** — câu trả lời đáng mừng

---

## 🔧 Technical (5)

### Q1. "What does your Android stack migration look like for 2026 — Compose adoption, KMP, Baseline Profile coverage?"

**Signal:** Awareness of current Android ecosystem shifts; interest in **what the codebase actually looks like** vs marketing.
**Best to ask:** Tech lead, peer round
**🚩 Red flag:**
- "We're mostly still on Views, no plan to migrate" → the team is stuck
- "We adopted everything, no issues" → PM/HR bluff, no real engineer would say this
- Vague answer → interviewer is not technical enough to answer; downgrade confidence in team

**🟢 Good answer:**
- Specific percentages ("new features in Compose, legacy ~40% still XML, migrating one screen per sprint")
- Honest trade-offs ("KMP for data layer only, not UI yet")
- Mentions **measured** adoption (Baseline Profile on top 5 screens, Macrobenchmark CI gates)

---

### Q2. "I saw Grab's post on AI productivity measurement using fixed-effects regression. How does your team specifically measure AI tool impact on senior developer output?"

**Signal:** You read their engineering blog, you care about rigorous measurement (not "AI makes us 3x faster"), you align with Grab's measurement culture.
**Best to ask:** Tech lead, hiring manager
**🚩 Red flag:**
- "We use Cursor and it's faster" → anecdotal, no rigor
- "We don't measure yet" → Grab actually does; if your interviewer doesn't know, they're disconnected
- Dismissive ("that's a leadership metric, not an engineer one") → signals detachment from company measurement culture

**🟢 Good answer:**
- References the actual Grab method (fixed-effects, cohort comparison, DX Core 4)
- Honest about **what the measurement doesn't catch** (UX quality, code review time savings elsewhere)
- Mentions internal LLM-Kit or GrabGPT platform usage patterns

---

### Q3. "For Interactive Communications specifically — how many VoIP call incidents per quarter hit the on-call engineer, and what's the most common root cause?"

**Signal:** You understand production operations of real-time systems, not just happy-path architecture.
**Best to ask:** Tech lead for IC team, peer who's been on-call
**🚩 Red flag:**
- "We don't have incidents" → almost certainly false for real-time, signals inexperience
- "I can't discuss operational details" → fair but reach for *a* category of incident
- Blanket "network issues" → no depth

**🟢 Good answer:**
- Specific numbers ("5-10 significant per quarter, maybe 20 small")
- Root causes named concretely (ICE candidate exhaustion, TURN server rotation, Opus codec edge case, specific OEM audio stack quirks)
- Mentions **feedback into eng practice** (postmortems, engineering invariants added, Baseline Profile coverage for call UI)

---

### Q4. "How are modularization boundaries drawn for the IC product? One feature module, or split by capability (chat, voice, number masking, call history)?"

**Signal:** Senior Android thinking — you care about build time, ownership, and change blast radius.
**Best to ask:** Tech lead
**🚩 Red flag:**
- "I don't know, we leave it to the architect" → the team doesn't own its architecture
- "We're all in one big module" at Grab scale → likely painful; probe gently

**🟢 Good answer:**
- Multiple modules with clear ownership (chat team owns `:feature:chat`, etc.)
- Build-time metrics mentioned (feature module changes don't rebuild core)
- Boundaries driven by deployment pattern (what ships together) or team org (Conway's law applied deliberately)

---

### Q5. "What's one engineering decision from the last 6 months the team now regrets, and why?"

**Signal:** You want to understand the team's **intellectual honesty** and learning culture — not success stories.
**Best to ask:** Tech lead, peer round
**🚩 Red flag:**
- "We don't regret any decision" → deeply suspicious
- "That's confidential" (full stop) → fair but try to reframe ("ok, a type of mistake you've seen generally?")
- Blames outside teams for everything → team doesn't own learnings

**🟢 Good answer:**
- Specific decision named (not just "a library choice")
- Clear **what they'd do differently** and why
- Mentions the **mechanism change** adopted to avoid repeating (added gate X, added review Y)

---

## 👥 Team / Process (4)

### Q6. "What does on-call rotation look like for Android? Frequency, severity tier definitions, what triggers a page vs a ticket?"

**Signal:** You understand that senior engineers own production, not just ship code.
**Best to ask:** Tech lead, peer currently on-call
**🚩 Red flag:**
- "We don't have Android on-call, only Backend does" at a company Grab's size → surprising; probe why
- Weekly rotation (too frequent for Android) → signals too many fires
- "Primary + secondary escalates to the whole team" → signals no actual tier structure

**🟢 Good answer:**
- Clear rotation (bi-weekly, monthly)
- Defined severity tiers (SEV-1 = user-facing outage, SEV-2 = elevated crash rate, SEV-3 = regression)
- Playbooks + runbook maturity mentioned

---

### Q7. "What's your average PR cycle time — time from PR open to merge — and what's the breakdown between review wait, CI, and iteration?"

**Signal:** You care about dev loop speed; you've likely measured yours; you want to know what you're walking into.
**Best to ask:** Tech lead, peer round
**🚩 Red flag:**
- "I don't know" from a tech lead → doesn't measure or care
- "A few hours" without qualifying — unrealistic for senior review
- ">3 days" with no plan to improve → painful, probe why

**🟢 Good answer:**
- Specific number (e.g. "P50 ~8h, P95 ~36h")
- Breakdown (review wait is biggest, CI is X, iteration Y)
- Mentions **mechanism** for reducing it (code owners, review SLAs, async signal via Slack)

---

### Q8. "When two senior engineers disagree on an architectural decision and neither can convince the other with code arguments, what's the resolution path?"

**Signal:** You've been in that situation; you care about process maturity.
**Best to ask:** Tech lead, hiring manager
**🚩 Red flag:**
- "The most senior wins" → autocratic, limits growth
- "Vote in a meeting" → no written reasoning; drift
- "We always find common ground" → unrealistic; signals surface-level answer

**🟢 Good answer:**
- Written RFC/ADR path
- Named decision maker (tech lead or staff eng) when stalemate, but **with** required written reasoning
- Mechanism for revisiting if outcome fails (postmortem can revise prior ADR)

---

### Q9. "Who drives architectural decisions for the IC product — is it a staff eng owning IC, a tech lead, or distributed among seniors?"

**Signal:** You want to know the career ladder at Grab and how your scope grows.
**Best to ask:** Hiring manager, tech lead
**🚩 Red flag:**
- Entirely top-down from a staff/principal → seniors are implementers only
- Entirely distributed → likely chaos or false modesty
- Can't clearly name the owner → unclear architecture ownership

**🟢 Good answer:**
- Tech lead for day-to-day scope, staff/principal for cross-product decisions
- Clear path from senior → tech lead showing growth
- Seniors propose, lead decides with input

---

## 🌱 Growth (3)

### Q10. "What does the senior → staff promotion look like here? Specific examples of someone who recently promoted?"

**Signal:** You care about career growth path; you've researched your potential ceiling.
**Best to ask:** Hiring manager, senior IC in peer round
**🚩 Red flag:**
- "Very rare, mostly done in-grade" → ceiling too low
- "It's performance-based" — vague — ask for a concrete example
- "We just hire externally for staff" → internal promotion dead, bad for retention

**🟢 Good answer:**
- Named recent promotion (even anonymized) with the type of impact
- Defined expectations gap (scope of influence, cross-team impact)
- Mentorship/sponsorship model described

---

### Q11. "What's the learning / conference / book budget per senior, and how do people actually use it?"

**Signal:** You keep learning actively; you want a company that supports it.
**Best to ask:** Hiring manager
**🚩 Red flag:**
- "We don't have one" at a company Grab's scale → unusual
- Low amount (<$500/year) → signals undersupport
- "You can apply case-by-case" with bureaucracy → not real support

**🟢 Good answer:**
- Clear annual amount
- Used flexibly (conference, course, book, tool subscription)
- Visible examples (someone recently attended KotlinConf, Droidcon)

---

### Q12. "If I joined and performed at the current senior bar, what growth would you expect to see from me in the first 2 years?"

**Signal:** You care about outcome, not just input; you're evaluating if your trajectory matches team's expectations.
**Best to ask:** Hiring manager
**🚩 Red flag:**
- "Just keep performing at senior" → no growth path articulated
- Generic ("more impact, more leadership") → not specific
- Immediately jumps to "eligibility for staff" without describing the *skills*

**🟢 Good answer:**
- Specific skill expectations (owns Android stack for a feature area, mentors 1-2 juniors, runs design reviews)
- Cross-team influence growth path
- Named growth in both depth AND breadth

---

## 🧭 Culture / Grab values (3)

### Q13. "Grab's values include Humility — can you give me a recent example where the team practiced Humility in a postmortem?"

**Signal:** You've researched Grab values; you want to see if they're real or a poster.
**Best to ask:** Tech lead, hiring manager
**🚩 Red flag:**
- Generic answer about postmortems being "blameless" without a specific story
- Deflection ("I can't share specifics")
- "We don't have postmortems" → operational immaturity

**🟢 Good answer:**
- Specific incident (anonymized if needed) where the owning engineer or team openly admitted the design flaw
- Mentions **structural change** adopted as a result (not just "we'll be careful")
- Cultural norm named (postmortems shared company-wide, no finger-pointing)

---

### Q14. "Heart is one of Grab's values — meaning user-first. Can you describe a time this team held a feature back because of user trust concerns, even under business pressure?"

**Signal:** You care about user outcome, not just shipping. You test if "Heart" is a slogan or a decision rule.
**Best to ask:** Tech lead, hiring manager
**🚩 Red flag:**
- "We always ship on time" → Heart isn't actually used
- Vague answer → values are decorative
- "User concerns don't come up for us" → disconnected from users

**🟢 Good answer:**
- Specific feature held back
- Clear **trust or safety concern** that triggered the hold
- Decision was uncomfortable (business counterparty was unhappy); team held firm

---

### Q15. "Honour at Grab is about commitment to quality and truthfulness. What's a commitment this team made publicly that you're proud of keeping?"

**Signal:** You care about integrity; you want to see if commitments are tracked and honored.
**Best to ask:** Tech lead, hiring manager
**🚩 Red flag:**
- Can't think of one → culture isn't lived
- Mentions a promise that was broken without acknowledgment
- Reframes to "we always deliver" → surface-level

**🟢 Good answer:**
- Specific public commitment (SLA, crash rate target, migration deadline)
- Kept it despite friction
- Honest about the cost (what was de-scoped to make space)

---

## 📊 How to pick 3-5 for YOUR interview loop

| Round | Suggested picks |
|-------|-----------------|
| **Hiring Manager** | Q2 (AI measurement), Q10 (promotion), Q12 (2-year growth), Q13 (Humility) |
| **Tech Lead** | Q1 (stack), Q3 (incidents), Q5 (regret), Q8 (disagreement resolution) |
| **Peer / senior IC** | Q4 (modularization), Q6 (on-call), Q7 (PR cycle), Q11 (learning budget) |
| **Behavioral round** | Q13 (Humility example), Q14 (Heart example), Q15 (Honour example) |

**Don't ask all of these.** Pick 2-3 strongest per round. Save 1 "wild card" based on what you learn during the round.

---

## ⚠️ Anti-patterns — do NOT ask

- "What's the team culture like?" — too generic, signals no research
- "What's the salary range?" — leave for HR/recruiter stage
- "Do you offer remote?" — basic logistics, not interview content
- "Why is Grab better than Shopee?" — invites awkwardness
- Compound 3-in-1 questions ("Can you tell me about the team, process, and tooling?") — comes across as unrehearsed
- Anything you could have Googled ("How big is the Android team?")

---

## 🎯 One meta-question for the final round

> "Based on what you've seen today, what's one skill area I'd need to stretch most in the first 3 months?"

**Signal sent:** You're coachable, growth-oriented, and secure enough to ask directly.
**Watch for:** A specific answer (Compose, scale, leadership) tells you (a) how the interviewer saw you, (b) what the team actually needs. Vague answer = they may be unsure about hiring.

← [Back to index](README.md)
