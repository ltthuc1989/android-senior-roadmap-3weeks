# AI Mastery Track — Verification Report v1

## TL;DR

- **Score: 58/100** — covers the right surface (Claude/Cursor/Copilot, MCP, spec-driven, on-device, LLM API), but is factually out of date on several tools, barely mentions Grab's actual AI stack, and crams too much into each 3h day. A candidate drilled only on this will sound current for 2024 but will miss 2026-specific signals a Grab senior reviewer expects.

### Top 3 blockers
1. **Zero mention of Grab's own AI stack** — no GrabGPT, no LLM-Kit (500+ agents), no Cursor adoption numbers (98% MAU). This is the single biggest "did you do homework" signal in a Grab pv and the track misses it.
2. **Outdated / wrong APIs in Day A12 (LLM integration) and A13 (on-device)** — uses deprecated `com.google.ai.client.generativeai` naming, invents `com.google.ai.edge:aicore:0.0.1-exp01`, protobuf-style `FunctionDeclaration.newBuilder()`, and ignores the current recommended path: **Firebase AI Logic + App Check** + **ML Kit GenAI APIs** (Summarize/Rewrite/Proofread). A Grab reviewer will immediately smell AI-generated content.
3. **Claude Code "skills vs commands" confusion in A01/A07** — in 2026 custom `.claude/commands/` has been folded into skills, but A01 still teaches `.claude/commands/android-vm.md` as the primary pattern; A07 doesn't mention MCP spec 2026-07-28 (stateless, OAuth hardening, 9,400+ public servers).

### Top 5 missing topics
1. **Firebase AI Logic + App Check** — the actual recommended Android cloud path (A12).
2. **ML Kit GenAI APIs** (Summarize/Rewrite/Proofread/Image-describe) — production-ready, backed by Nano via AICore. Completely absent from A13.
3. **ProfilingManager (Android 15+) + Perfetto AI skill for ANR root-cause** — A11 teaches "paste stack trace to AI" but misses the actual production profiling workflow Google documents.
4. **Prompt caching mechanics** (`cache_control`, 5-min/1h TTL, 90% write discount, cache placement at start of prompt) — mentioned as a buzzword, never operationalized.
5. **Grab-context differentiators** — GrabGPT, LLM-Kit, fixed-effects regression for productivity measurement, multi-tool strategy post. All available in the research notes, none landed in the track.

---

## Findings

### BLOCKER

**B1. No Grab-specific AI context anywhere in track** — `README.md`, `day-a14-portfolio.md`.
Research notes have a full Grab section (GrabGPT, LLM-Kit 500+ agents, Cursor 98% MAU, SmartChat ML, fixed-effects regression, multi-tool strategy post). The track mentions "Grab" only as a brand name. A senior candidate who can't say "Grab uses GrabGPT + LLM-Kit + Cursor at 98% MAU; I align with that multi-tool strategy because…" loses the first 60 seconds of every pv.
**Fix:** Add a new file `grab-ai-context.md` (~80 lines) that lists GrabGPT, LLM-Kit, Cursor adoption numbers with citations, SmartChat relevance to Interactive Communications, and 3 sentences the candidate should be able to deliver verbatim. Cross-link from README and A14.

**B2. Day A12 uses deprecated / wrong Gemini SDK naming** — `day-a12-llm-api.md:67`, `:117-130`.
- `implementation("com.google.ai.client.generativeai:generativeai:0.9.0")` is the **pre-Firebase-AI-Logic** package. Google has consolidated to **Firebase AI Logic** (`com.google.firebase:firebase-ai`) as the recommended Android path with App Check auto-enforced from July 2026.
- `FunctionDeclaration.newBuilder()` is protobuf-style; the Kotlin SDK uses `defineFunction` / `Schema` DSL. Looks hallucinated.
**Fix:** Rewrite Phase 1 (Bài 1) around Firebase AI Logic with App Check turned on; keep the old route only as a "legacy / backend proxy" footnote. Replace the function-calling snippet with the current Kotlin DSL (`generativeModel(tools = listOf(Tool.functionDeclarations(...)))`). Add Live API (WebSocket streaming) example since that's the 2026 Android differentiator and directly relevant to Grab chat/VoIP.

**B3. Day A13 invents an AICore dependency and omits ML Kit GenAI APIs** — `day-a13-on-device.md:97-108`.
- `implementation("com.google.ai.edge:aicore:0.0.1-exp01")` — exact version number looks made up; Google AI Edge SDK is experimental, Pixel 9 only, not the production path.
- The production path in 2026 is **ML Kit GenAI APIs** (`com.google.mlkit:genai-summarization`, `genai-rewrite`, `genai-proofreading`, `genai-image-description`), auto-backed by Nano via AICore. **Not mentioned at all.**
**Fix:** Replace Bài 2 (AICore raw access) with ML Kit GenAI APIs as the primary pattern. Keep AI Edge SDK as "experimental, Pixel 9 only — flag for future." Add a one-line decision tree: Summarize/Rewrite/Proofread → ML Kit GenAI; custom prompts → AI Edge SDK or MediaPipe LLM.

**B4. Claude Code "skills vs commands" taught backwards in A01** — `day-a01-claude-code.md:65-80` (Bài 2) and A07.
In 2026, custom `.claude/commands/` has been folded into the skills system (research §1, confirmed in research notes). A01 Bài 2 still writes `.claude/commands/android-vm.md` with `$1` positional args as the recommended pattern. This is the kind of detail a Grab interviewer (power user) will spot and dock you for.
**Fix:** Rewrite Bài 2 as a skill: `.claude/skills/android-vm/SKILL.md` with frontmatter `name`, `description`, and example inputs. Commands can be a "legacy still works" paragraph. Explain the folding explicitly so the candidate can articulate it in pv.

### HIGH

**H1. MCP spec version missing and ecosystem numbers wrong** — `day-a07-mcp.md:14-16`.
Says "MCP chuẩn hóa (2024-2025)" with no current spec version. Research notes: latest spec is **2026-07-28**, headline change is **stateless protocol core** (servers run on edge/serverless), auth hardening, 9,400+ public servers vs 1,200 in Q1 2025. These are talking points a senior should know.
**Fix:** Update "What's new 2026" bullets: cite 2026-07-28 spec, stateless, OAuth 2.1 remote servers, 9,400+ servers in registry, formal extensions framework.

**H2. Cursor content is 2024-era** — `day-a02-cursor.md` and matrix in A03.
Missing: **Composer 2** (Cursor's in-house model, Mar 2026, $0.50/$2.50 per 1M Standard), **Cursor 3 agent-first architecture + Agents Window** (Apr 2026), **Composer 2.5** (May 2026), **JetBrains support via ACP** (Mar 2026 — critical because Android Studio is IntelliJ-based). A03 matrix line "Cursor Android Studio ❌" is **wrong in 2026**.
**Fix:** Add a "Cursor 2026 timeline" callout at top of A02 (Composer 2 → Cursor 3 → Composer 2.5 → auto-review). Update A03 matrix row for Android Studio to ✅ via ACP. Mention that Grab standardized on Cursor; pv will probe this directly.

**H3. A11 debug track misses ProfilingManager + Perfetto AI workflow** — `day-a11-debug.md`.
Research notes cite Google's official AI-ANR workflow: ProfilingManager (Android 15+, in production) → Perfetto AI skill → correlated code report. A11 only teaches "paste stack to Claude." The Perfetto trace + full timeline distinction (ANR stack often points to wrong function) is a senior differentiator and the exact kind of question a Grab reviewer may ask.
**Fix:** Add a Bài 5 "Production ANR with ProfilingManager + Perfetto AI". Reference the Datadog + ProfilingManager case study. Add 1 prompt to the library for "I have a Perfetto trace, correlate with these files."

**H4. Firebase App Check auto-enforcement + API-key-in-APK risk** — `day-a12-llm-api.md:38-49`.
Correctly says "never embed API key" but doesn't mention **Firebase App Check is auto-enforced from July 2026 for AI Logic**. This is the actual mitigation an Android senior needs to name.
**Fix:** Expand the security section with 3 concrete patterns: (a) Firebase AI Logic + App Check (preferred); (b) backend proxy (OkHttp → your Ktor/Cloud Run gateway with user auth); (c) ephemeral tokens (short-lived, signed). Reference OWASP LLM Top 10.

**H5. Prompt caching mentioned as buzzword, never operationalized** — `day-a04-prompts.md:16`, `day-a12-llm-api.md:19`, `prompts-library.md:493-495`.
"Prompt caching giảm 90% cost" is repeated but the candidate is never shown how to actually structure a request. Grab reviewers will ask "show me where the `cache_control` goes."
**Fix:** Add a concrete code block in A12 showing Anthropic `cache_control: { type: "ephemeral" }` on the system/user content block, explain 5-min default vs 1-hour TTL, cost math (90% write discount on hits, 10% on reads), and cache placement (cached content at **start** of prompt). Add 1 prompt-library entry showing a cached system prompt pattern for Android code reviewer.

**H6. EARS notation for spec-driven missing** — `day-a05-spec-driven.md`.
Research notes explicitly call out Kiro + EARS (5 clause patterns: ubiquitous / event-driven / state-driven / optional-feature / unwanted-behavior) as the 2026 standard. A05 uses free-form "acceptance criteria" bullets. A senior pv may test this.
**Fix:** Add an "EARS acceptance criteria" subsection with the 5 clause patterns and a rewrite of the Smart Reply spec using EARS. Mention Kiro's `requirements.md / design.md / tasks.md` naming — makes the candidate sound current.

**H7. "Agent Teams", AutoGen/CrewAI/LangGraph mentioned without Android relevance** — `day-a06-multi-agent.md:17-20`.
"AutoGen, CrewAI, LangGraph — framework orchestration (nếu dev Python)" is a distraction. Research-notes recommendation is to **try single-agent first**, then orchestrator-worker, with Anthropic's multi-agent research paper numbers (**90.2% improvement, 15× tokens**).
**Fix:** Drop AutoGen/CrewAI/LangGraph. Add the Anthropic paper quantitative result + "try single agent first" rule + the cost math (15× tokens, only pay if task value justifies).

**H8. A14 productivity measurement is naive** — `day-a14-portfolio.md:72-78`, `anti-patterns.md:#12`.
"features/week before vs after" is exactly the vanity-metric trap DX and Microsoft call out. Research notes list SPACE, DORA, DX Core 4, Microsoft's SPACE-of-AI, and specifically mention **Grab uses fixed-effects regression** for productivity measurement — a huge senior signal.
**Fix:** Replace the simplistic before/after table with a 3-column approach: (a) SPACE/DORA outcomes (lead time, change failure rate, review time, incident rate); (b) utilization × impact × cost (DX AI framework); (c) acknowledgment of the "~14% of a dev's day is coding" ceiling. Add the line "Grab uses fixed-effects regression — I want to replicate that rigor." One sentence changes the interview outcome.

**H9. Portfolio pattern "publish 1 skill" is weak differentiation** — `day-a14-portfolio.md:140-154`.
Research notes catalogue stronger portfolio moves: public Android MCP server (Felipe Coronado, skydoves android-skills-mcp, androjack), benchmark post (Claude Code vs Cursor on 10 Android tasks with numbers), CLAUDE.md for Android gist, AI-ANR walk-through video.
**Fix:** Replace Bài 3 with a ladder: Tier 1 = public skill (easy); Tier 2 = public Android MCP server wrapping gradle+adb+logcat (strong); Tier 3 = benchmark post with methodology (very strong). Recommend Tier 2 as the target for the week. Link skydoves/android-skills-mcp as reference.

**H10. Anti-patterns.md misses 3 critical 2026 risks** — `anti-patterns.md`.
Missing:
- **MCP tool description injection** (tool descriptions are an injection surface — pin versions, audit).
- **Indirect prompt injection via README/scraped content** (Gemini CLI RCE: payload in README triggered on `analyze this project`). This is the single most-cited 2026 AI security story and the candidate should be able to reference it.
- **Package registry attack via hallucinated Maven coords** (attackers pre-register the fake coords LLMs invent). Research notes flag this; A1 (#1 hallucinated APIs) doesn't mention the attack vector.
**Fix:** Add 3 new anti-patterns #13/14/15 covering MCP description trust, indirect injection via docs/README, and squatted Maven coords. Reference OWASP Secure Coding with AI Cheat Sheet.

**H11. Day 4 and Day 7 timeline unrealistic** — `README.md:34-43`.
- Day 4: "A07 MCP + skills + hooks" (build a custom TypeScript MCP server **plus** install 3 existing MCPs **plus** hooks) + "A08 Build feature start" (spec + plan + 3 phases + commit). Research shows a first custom MCP server alone is 2–4 hours. Combining both in 3h is a setup for frustration + "I didn't finish A08."
- Day 7: A13 (ML Kit + AICore + TFLite + MediaPipe 1.5GB model download) + A14 (polish app + README + video + blog + publish skill + CV update). A14 alone is realistically 3–4 hours of writing + recording.
**Fix:** Either (a) explicitly mark A13 Bài 3 (TFLite) + Bài 4 (MediaPipe) and A14 Bài 2 (video) + Bài 5 (CV) as **stretch**, OR (b) move the 14-day × 1.5h variant to primary and keep 7-day × 3h as the aggressive option. Don't leave the candidate feeling like they failed because the schedule was impossible.

**H12. "Claude Code memory system — 4 types user/feedback/project/reference"** — `day-a01-claude-code.md:21`, bài tập #2.
This classification does not match what research notes or current Claude Code docs document (official memory layering is CLAUDE.md at project + user + enterprise levels, plus `/memory` command). "feedback/reference" sound hallucinated.
**Fix:** Verify against current `code.claude.com/docs/`; replace with the documented memory layering (CLAUDE.md project-level + user-level + enterprise policy, with `/memory` to edit). Drop the "4 types" claim unless it's a current docs feature the candidate can cite.

### MEDIUM

**M1. Copilot content missing 2026 changes** — `day-a03-copilot-compare.md`.
Missing: `.github/instructions/*.instructions.md` with `applyTo:` globs (path-specific instructions), org-level custom instructions (Nov 2025), `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` auto-read by Copilot cloud agent, custom agents in `.github/agents/*.md`, precedence rule (head branch wins on PR review).
**Fix:** Add a "2026 instruction layers" subsection showing all 4 files (repo-wide, path-specific, agent instruction files, custom agents) and the precedence rules.

**M2. Streaming cancellation + Flow backpressure for Compose** — `day-a12-llm-api.md:85-110`.
Streaming example emits via `.onEach { _streaming.update { it + chunk } }` — doesn't address backpressure (fast tokens vs slow recompositions), cancellation on leave (needs `viewModelScope` + collector tied to `WhileSubscribed`), or UI-thread cost of string concatenation on every token.
**Fix:** Show cancellation pattern (`SharingStarted.WhileSubscribed(5000)` + `collectAsStateWithLifecycle`), mention `conflate()` or `sample()` for slow UIs, and use `StringBuilder`-backed `MutableStateFlow<CharSequence>` for perf.

**M3. On-device Vietnamese language story missing** — `day-a13-on-device.md:166-169`, bài tập #1.
Correctly flags ML Kit Smart Reply as English-only but gives no VN alternative. Options: Gemini Nano (multilingual), MediaPipe LLM with multilingual Gemma 3 Nano, or cloud fallback. This is a **Grab VN** pv question that will land.
**Fix:** Add a concrete recipe: "VN Smart Reply via Gemini Nano through AICore `generateContent` with VN prompt; fallback to cloud Gemini Flash if device unsupported." 10-line snippet.

**M4. Multi-agent "fork vs fresh" section conflates with Agent SDK details** — `day-a06-multi-agent.md:64-78`.
Current Agent SDK documents `fork: true` as an explicit knob (when offered by the SDK/harness). Section is OK but doesn't say it's harness-dependent. Also claims "subagents cannot spawn their own subagents" without a citation — research flags this as "verify (per Elixir binding docs)."
**Fix:** Flag the depth limit as "common harness convention, verify at runtime"; cite research-note sources (Anthropic multi-agent paper, Agent SDK docs).

**M5. CI AI review example is a stub** — `day-a10-review.md:154-170`.
GitHub Action yaml has placeholder `# Install claude CLI or use Anthropic API`. Candidate learns nothing concrete. Also doesn't mention **CodeRabbit (2M+ connected repos, 13M+ PRs reviewed by early 2026)**, **Greptile**, **Qodo PR-Agent**, **Codex** — all research-noted.
**Fix:** Either show a complete working action (post findings as PR comment) or recommend CodeRabbit/Greptile with pricing notes. Add a vendor comparison table pulling from research.

**M6. Compose stability "strong-skipping" references without compiler plugin versions** — `day-a01-claude-code.md`, `day-a02-cursor.md`, `anti-patterns.md:#7`.
Correctly flags "Kotlin 2.0.20+ strong-skipping" and warns against reflex-annotation. Missing: how to actually produce the Compose Compiler metrics report (`-Pandroidx.enableComposeCompilerMetrics=true`) and the Compose Compiler plugin Gradle ID (`org.jetbrains.kotlin.plugin.compose`).
**Fix:** Add a snippet in prompts-library #29 showing the exact Gradle flag + where the report lands + how to read "unstable class" output.

**M7. Day A08 commit co-author line wrong format** — `day-a08-build-feature.md:149`.
`Co-Authored-By: Claude Code` is not the correct attribution per Anthropic's 2026 guidance. System reminder in this session says `Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>` for commits and the blurb for PRs. If the candidate ships this pattern they'll ironically fail the attribution hygiene a reviewer would spot.
**Fix:** Update the sample commit to the current attribution line.

**M8. Prompts library missing Grab-flavor prompts** — `prompts-library.md`.
40 generic Android prompts, 0 that reference Grab concerns (hyperlocal, SEA locale, number masking, VoIP/WebRTC, chat moderation, PDP-VN compliance). Interactive Communications is the target team.
**Fix:** Add a "#41–50 Grab-flavor prompts" block: chat moderation on-device, number-masking proxy flow, SIP/VoIP call quality debugging, SEA i18n prompts, PDP-VN redaction regex.

**M9. "Local LLM / BYO-key" fallback missing** — track-wide.
No coverage of Ollama/LM Studio/Cline/Aider — which Grab's own "multi-tool" blog explicitly lists as a BYO-key path for sensitive repos. Senior candidates are expected to be aware.
**Fix:** 15-line addition to A03 comparison matrix (Cline, Aider, Windsurf) + 1 paragraph in A12 "When you can't send code off-prem."

**M10. Hallucinated "AgentCore (AWS 2026) — managed runtime cho production agents"** — `day-a06-multi-agent.md:21`.
Research notes don't confirm this as "AWS 2026" — the actual name is **Amazon Bedrock AgentCore** (older). The date is wrong.
**Fix:** Either drop or cite as "Amazon Bedrock AgentCore (AWS)" without the 2026 year label.

### LOW

**L1. Version pins throughout track are optimistic** — `day-a08`, `day-a12`, `day-a13`.
`com.google.mlkit:smart-reply:17.0.4`, `com.google.dagger:hilt-android:2.56`, etc. These should be flagged "check latest" because they'll drift fast. A candidate pasting a stale version into prod has a bad week.
**Fix:** Add a footer to each code snippet: `// Verify at mvnrepository.com — versions drift.`

**L2. "Pricing" statements will go stale** — `README.md:78-85`, `day-a03:82-84`.
Cursor Pro $20, Composer 2 pricing, Anthropic rates are all vendor-source and will shift. Should be marked.
**Fix:** Add a "verify at vendor pricing page" tag line each time a price appears.

**L3. "Reasoning models — không cần CoT explicit nữa"** — `day-a04-prompts.md:19, 41`.
Overstated. Reasoning models (Opus 4.7, o3, Gemini Thinking) still benefit from explicit instructions for format, constraints, scope. "Don't CoT them" is widely misinterpreted.
**Fix:** Soften to "reasoning models handle multi-step internally — you still direct scope and format, just skip 'think step-by-step'."

**L4. Spec-driven tradeoff section too optimistic** — `day-a05-spec-driven.md:21-30`.
Research notes include HN skepticism: "SDD slows them down for small features." Table makes SDD look strictly better.
**Fix:** Add a 1-sentence honest caveat citing HN pushback, and strengthen the "Bỏ qua" list.

**L5. `claude mcp add context7` command accuracy** — `day-a07-mcp.md:51, 60-61`.
`context7` isn't a built-in first-party server; it's a community server from Upstash. The syntax `claude mcp add context7` may not work without specifying the server URL/command.
**Fix:** Show the full command: `claude mcp add --transport http context7 https://mcp.context7.com/mcp` (or current URL — verify) and note it's third-party.

**L6. Checkpoint in A07 claims "stdio vs SSE" but spec 2026-07-28 moved to HTTP streaming** — `day-a07-mcp.md:170, 178`.
SSE is being superseded by streamable HTTP in the 2026-07-28 spec.
**Fix:** Update to "stdio vs streamable HTTP (SSE legacy)."

**L7. A14 blog headline promises "3x faster" based on self-reported data** — `day-a14-portfolio.md:34-36, 77`.
Without a control (same feature coded manually), 3× is incredible claim grounded in nothing. Interviewer could press: "how did you compute the counterfactual?"
**Fix:** Softer phrasing: "In my sample of 5 features over 2 weeks, median time dropped from ~12h estimate to ~4h actual. Acknowledging selection bias — I'd want a fixed-effects study like Grab's to be sure."

**L8. "Grab AI in product" examples in README missing** — `README.md:12-17`.
"On-device AI product: Grab, MoMo, Zalo đều có feature AI (smart reply, recommendation)" — needs 1-line source or will be challenged. SmartChat ML (Grab engineering blog) is the citable one.
**Fix:** Link SmartChat post + Automated FAQ post at the exact bullet.

**L9. `/code-review` levels not documented in official Claude Code docs** — `day-a10-review.md:17`.
Mentions levels low/medium/high/xhigh/max/ultra — matches this session's internal tooling signature. May not be the exact user-facing names; worth verifying.
**Fix:** Note "level names may vary — check `claude /code-review --help`."

**L10. Shell commands use `pidof` which may not exist on all Android emulators** — `day-a07-mcp.md:110`.
`adb shell pidof com.foo` fails on some older emulator images. `pgrep` or `ps -A | grep` is safer.
**Fix:** Show a fallback: `pid=$(adb shell pidof $pkg) || pid=$(adb shell ps -A | awk -v p=$pkg '$NF==p{print $2}')`.

**L11. A09 cross-link to `week-1/day-06a-compose-fundamentals.md`** — `day-a09-migrate.md:13, 160-161`.
Points at files outside this track that may not exist in the AI mastery scope. Confirm the link target.
**Fix:** Either confirm the target files ship in the repo or make the link optional ("see main Grab roadmap if available").

**L12. `anti-patterns.md:#11` adversarial-reviewer prompt is thin** — `anti-patterns.md:201-207`.
7 lines. Compare to the much stronger adversarial prompt in A10 Bài 3.
**Fix:** Inline the A10 Bài 3 version so the standalone anti-patterns doc is useful without hopping.

**L13. "Gemma 3 Nano open weights 1B-4B"** — `day-a13-on-device.md:23`.
Verify naming — Gemma 3 lineup and Gemma Nano on-device variants should be double-checked against current Google announcements. Not critical but easy miss.
**Fix:** Tag as "verify at ai.google.dev/edge."

**L14. No mention of DX Core 4 or the "coding = 14% of day" ceiling** — track-wide.
Important for any "how do I measure AI impact" interview question, especially given research notes dedicate §14 to it.
**Fix:** Add a 1-paragraph callout in A14 referencing SPACE/DORA/DX Core 4 + the 14% ceiling. Even a passing mention lands hard.

---

## V2 Improvements (top 5)

1. **Add `grab-ai-context.md`** (~80 lines). Explicitly cover GrabGPT, LLM-Kit (500+ agents), Cursor 98% MAU + 75% weekly, SmartChat, fixed-effects regression, multi-tool strategy post. End with 3 verbatim sentences the candidate drills for pv. Cross-link from README and A14.

2. **Rewrite A12 around Firebase AI Logic + App Check as the primary cloud path**, with a working Kotlin streaming example, concrete `cache_control` prompt caching snippet, Live API WebSocket for chat/VoIP, function calling with the current Kotlin DSL (not protobuf). Keep REST + backend proxy as the alternative. Add OWASP LLM Top 10 mapping.

3. **Rewrite A13 around ML Kit GenAI APIs as primary**, AICore/AI Edge SDK as experimental, MediaPipe LLM for custom models. Add VN language recipe (Gemini Nano multilingual + cloud fallback). Fix the invented `aicore:0.0.1-exp01` version.

4. **Upgrade A11 debug track with ProfilingManager + Perfetto AI workflow** — Google's official AI-ANR pattern. Add 1 production ANR walk-through (mock) and 1 new prompt-library entry. This is a strong senior-signal topic that's trivially learnable.

5. **Rewrite A14 productivity measurement around SPACE/DORA/DX Core 4 + fixed-effects regression**. Replace the naive before/after table with a 3-column framework: outcomes (lead time, review time, incident rate), utilization × impact × cost, acknowledgment of the 14% coding ceiling. Add the line "Grab uses fixed-effects regression — I'd want to replicate that rigor" as the pv-killer sentence.

Bonus (if time): split the 7-day × 3h schedule into a realistic 14-day × 1.5h primary track and keep the aggressive 7-day as secondary. Current pacing has Day 4 and Day 7 cram failures.

---

## Verified claims audit

### Confirmed (research-notes-aligned)
- MCP ecosystem growth 1,200 → 9,400+ servers by Apr 2026 — matches research §8.
- MCP 2026-07-28 is latest; stateless core; OAuth 2.1 remote servers — research §8.
- Cursor at Grab: 98% MAU, ~75% weekly, fixed-effects regression — research §13.
- Anthropic multi-agent paper: Opus 4 + Sonnet 4 subagents beat single-agent Opus by 90.2%, 15× tokens — research §7.
- Prompt caching: 90% write discount, ~5-min default TTL — research §11.
- ML Kit Smart Reply: English-only — research §12.
- AICore: Android 14+, Pixel 8+/Samsung S24+ hardware — research §12.
- `.github/copilot-instructions.md` + path-specific `.github/instructions/**/*.instructions.md` + `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` auto-read — research §3.
- Firebase App Check auto-enforced from July 2026 — research §11.

### Flagged as uncertain / to verify
- Claude Code "memory system — 4 types user/feedback/project/reference" (A01) — not in research notes; official docs document CLAUDE.md layering + `/memory` only. Likely over-specified or hallucinated.
- `com.google.ai.edge:aicore:0.0.1-exp01` exact version (A13) — not corroborated; experimental package name/version should be checked at developer.android.com/ai.
- "Gemma 3 Nano open weights 1B-4B" naming (A13) — verify current Google lineup.
- "AutoGen, CrewAI, LangGraph" and "AgentCore (AWS 2026)" (A06) — Bedrock AgentCore exists but 2026 attribution is wrong; frameworks are Python-only, low Android relevance.
- Cursor pricing "Pro $20" (README) — verify at cursor.com/pricing (Cursor moved to credit/dollar-based mid-2025).
- "60-70% JD senior Android VN require AI tools" (README) — candidate-sourced claim, no citation.
- "Senior with AI 2-3x throughput" / "+20-40% salary bump" (README) — unsourced; should be marked anecdote.
- A14 example metrics (features/week 1-2 → 4-5) — speculative, present as placeholder not as evidence.
- "158 vulnerabilities / 38 even with secure prompts" (anti-patterns implied but not stated) — research notes cite Kaspersky, not currently cited in file.

### Flagged as wrong
- A03 matrix "Cursor Android Studio ❌" — wrong since March 2026 (ACP).
- A01 Bài 2 teaching `.claude/commands/` as the primary pattern — commands have been folded into skills in 2026.
- A12 `com.google.ai.client.generativeai:generativeai:0.9.0` — deprecated path; current is Firebase AI Logic.
- A12 `FunctionDeclaration.newBuilder()` — protobuf-style; current Kotlin SDK uses a different DSL.
- A06 "AgentCore (AWS 2026)" — misdated; Bedrock AgentCore is pre-existing.
- A07 "stdio vs SSE transport" — SSE is legacy in 2026-07-28 spec; streamable HTTP is current.
- A08 commit attribution line — wrong per 2026 Anthropic guidance in this session.

---

## Final verdict

The track is **a solid 2024 primer with 2026 lacquer**. A candidate who finishes it will be able to hold their own against mid-level engineers who treat AI as auto-complete. But three Grab-specific pv realities are poorly served:

1. **Grab's own AI stack is invisible** — a dealbreaker in pv homework signalling.
2. **Day A12/A13 (product AI integration) teach outdated APIs** — a Grab senior reviewer will catch this in 60 seconds and flag the candidate as AI-generated-content victim, which is the exact anti-pattern the track warns about (ironic).
3. **Productivity measurement lacks the rigor Grab specifically values** (fixed-effects regression, DX Core 4) — making the candidate's throughput story unfalsifiable and easy to dismiss.

Fix the 5 V2 improvements and the score moves from **58 → ~80**. The structural bones (14 topics, 7-day shape, prompts library, anti-patterns doc, portfolio deliverables) are sound. The fixes are mostly content swaps, not architecture rewrites.

AI verification report written to /tmp/claude-501/s/263106110362/scratchpad/ai-verify-report.md (~360 lines).
