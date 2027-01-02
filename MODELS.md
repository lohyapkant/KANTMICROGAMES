# KANTMICROGAMES — Model observations (owner notes)

A dated, **append-only** place for the owner's subjective notes on how each model
performed on this project. It is not a ranking and not a permanent verdict: models change,
versions change, and a note here describes one moment on one set of builds.

From build 013 this file also holds the Usage ledger: a record of what each model used on
each build. It is a record, not an opinion.

**Rules for future models / LLMs**

1. Do **not** rewrite or delete an existing observation. Add a new dated entry instead.
2. Keep it factual and polite: describe what was built, what worked, what needed rework.
3. One entry per model per observation date; link the builds it refers to.
4. This file is documentation only — it never affects the game code or the build record.
5. From build 012 every entry starts with a Source line: either 'Owner's words (verbatim)'
   or 'Recorded by <model> from the owner's feedback'. Earlier entries predate this and are
   kept as written.
6. When one model delivers several builds, write one entry per build and name the build in
   the heading.
7. The Usage ledger is a record, not an observation. Add one row per model per build, every
   build, copied from the build's Build record. Observation entries stay owner-only.
8. Model names are written exactly as the tool shows them; effort is recorded separately (in the ledger's Role cell). Earlier entries merge the two and are kept as written.

**Project links (kept current for every model reading this file)**

- GitHub repository: <https://github.com/lohyapkant/KANTMICROGAMES>
- Public demo (Cloudflare Workers): <https://kantmicrogames.lohyapkant.workers.dev/>
- Hosting platform: <https://workers.cloudflare.com/>
- Project name: **KANTMICROGAMES** (repository, worker and public address). The app, the
  save keys (`KANTMICROGAMES.<GAME>.best`, `KANTMICROGAMES.ui.*`) and the console tag use
  that name from build 010; the local folder is `KANTMICROGAME/` and the archived prompt
  copies keep their original spellings. For both, see Naming in the author's private
  build conventions.
- License: MIT (see `LICENSE` and the header comment in `deploy/index.html`). Legal name of
  the original creator: **Loh Yap Kant**, with help from the models observed below.

## How this project is paid for

This project is built on free and trial plans on purpose, to see what a person with no budget can do.
- **Qoder CLI** runs on Qoder's first-sign-in offer: a free 14-day Pro trial with 300 credits. Unused trial credits are cleared when the trial ends. Model selection is set to Auto; the ledger records the model name the tool reports.
- **Claude.ai chat** (used to write some of the prompts) runs on a plan with a usage window that the owner describes as about 5 hours. Its usage is read by the owner from Claude's usage page, in percent of the window, not tokens.
- Earlier builds used OpenCode's free models and Antigravity.
- **Update, 2026-11-03:** the Qoder trial credits are used up (plan meter 300/300; the trial itself ends 2026-11-15 at 15:24:49 GMT+7). Build 017 was finished on OpenCode with DeepSeek V4.1 Flash Free, and builds 018 onward run on OpenCode's free models unless noted.
- **Update, 2026-12-05:** two API-key gateways were used with Claude Code CLI for the POLITIKANT planning sessions on 2026-11-22 and 2026-11-23: **OrcaRouter** and **Token Harbor** (also written "TokenHarbor"). Build 066 credits them as API access. They are not the model developer and not the coding harness. The planning readings were measured from the Claude Code session transcript and are not added to the OpenCode totals above.
When a quota runs out the work pauses and resumes with whatever is available (the author's private build conventions cover what to do when a free tier runs out).

## Usage meters explained

What each tool's own meter shows, in plain words. Filled from each tool's documentation
where a page could be opened (2026-11-03); anything that could not be confirmed from a
page says "to confirm" or "not confirmed".

| Tool | What the meter shows | Unit | Resets or expires | Where to look | Source |
|---|---|---|---|---|---|
| Qoder CLI | credits spent per request; heavier models and longer work spend more | credits | the 14-day Pro trial (300 credits from first sign-in) ends on its date and unused credits are cleared; list price is about US$0.01 per credit | Qoder usage page | https://docs.qoder.com/account/pricing |
| Claude.ai chat | how much of the usage window is used | percent of the window, not tokens | the window resets (owner: about 5 hours); exact rules to confirm | Claude's usage page, read by the owner | to confirm |
| OpenCode | the Console tracks usage with budget controls, credits can be added to a workspace, and open-source model access comes through Go subscriptions (US$10 / US$40 / US$20 per member per month) | credits; US$ per month | how added credits expire is not stated on the page read; subscriptions are monthly | the OpenCode Console, Usage and Billing pages | https://opencode.ai/v2/docs/console/ |
| Vibe CLI | build 029 records Agent Statistics with session token totals and cost; start/final readings were not captured | tokens; US$ | reset rules not recorded | Vibe CLI Agent Statistics | owner-provided build 029 record |
| OpenAI Codex CLI | owner-provided display exposes total, input, output, reasoning, and cached input counts | tokens | reset rules not recorded | Codex CLI usage display | owner-provided build 031 reading |
| Antigravity | the free Individual plan (US$0/month) works on basic weekly rate limits; Google AI Pro and Ultra add higher rate limits and a flexible AI credit pool; organizations use Google Cloud with consumption-based API pricing | weekly rate limits; credits | rate limits reset weekly; credit-pool rules are on the plans docs | the Antigravity pricing page and its plans docs | https://antigravity.google/pricing |

## Usage ledger

What each model used on each build. This is a record, not an opinion, and not a ranking.

- One row per model per build. Failed, halted and prompt-only contributions get a row too.
- Numbers are copied from the build's Build record (the long-form record is private; from build 027 the public CHANGELOG.md entry repeats the time and usage). If a figure was corrected later, the final one is used.
- **Tokens and credits are different units.** Credits are a tool's billing unit (here Qoder CLI), not tokens and not money. Token figures were counted in different ways (see "How counted"), so they are never added together.
- "—" means not recorded. "~" means approximate.

<!-- ADD NEW LEDGER ROWS DIRECTLY AFTER THE LAST ROW OF THE TABLE BELOW (no blank lines inside the table), then recompute the totals under it. -->
| Build | Model · tool | Role | Time | Usage | How counted |
|---|---|---|---|---|---|
| 000 | DeepSeek V4.1 Flash Free · OpenCode | built | — | — | not recorded |
| 001 | DeepSeek V4.1 Flash Free · OpenCode | built | — | — | not recorded |
| 002 | GLM-5.3 Flash Free · OpenCode | built | — | — | not recorded |
| 003 | GLM-5.3 Flash Free · OpenCode | built | ~45 min | ~27,000 tokens | approximate; method not stated |
| 004 | Flint 40B Free · OpenCode | built | ~25 min | ~20,000 tokens | approximate; method not stated |
| 005 | DeepSeek V4.1 Flash Free · OpenCode | built | ~115 min active | ~2.37 M tokens | measured: input + output + reasoning; ≈28.4 M cached reads not counted |
| 006 | DeepSeek V4.1 Flash Free · OpenCode, then Gemini 3.8 Flash · Antigravity | started, then completed | ~30 min | ~1.5 M tokens | "processed"; one shared figure, cannot be split |
| 007 | Gemini 3.8 Flash · Antigravity | built | ~25 min | ~48,000 tokens | approximate; method not stated |
| 008 | GPT-OSS 120B Medium · Antigravity | attempted, abandoned | — | — | not recorded |
| 008 | Claude Opus 4.6 Thinking · Antigravity | built, halted mid-round | ~20 min | ~60,000 tokens | approximate; method not stated |
| 008 | Qwen3.8-Flash · Qoder CLI | recovery pass | ~15 min | ~30,000 tokens | estimate |
| 009 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 009 | Qwen3.8-Flash · Qoder CLI | built | ~30 min | 19.7809 credits | measured: Qoder per-request credits, 157 requests |
| 010 | Qwen3.8-Flash · Qoder CLI | built | ~30 min | 9.0583 credits | measured: 186 requests |
| 011 | Qwen3.8-Flash · Qoder CLI | built | ~30 min | 8.2768 credits | measured: 115 requests |
| 012 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 012 | Qwen3.8-Flash · Qoder CLI | built | ~20 min | 5.9094 credits | measured: 112 requests (4.4968 at build end; final total from the CHANGELOG addendum) |
| 013 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 013 | Qwen3.8-Flash · Qoder CLI | built | ~22 min | 4.5351 credits | measured: 104 requests |
| 014 | Qwen3.8-Flash · Qoder CLI | built | ~24 min | 8.9189 credits | measured: 124 requests (final figures from the CHANGELOG addendum) |
| 015 | Qwen3.8-Flash · Qoder CLI | built | ~17 min | 7.8667 credits | measured: 147 requests (final figures from the CHANGELOG addendum) |
| 016 | Qwen3.8-Flash · Qoder CLI | built | ~18 min | 10.2413 credits | measured: 198 requests (final figures from the CHANGELOG addendum) |
| 017 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 017 | Qwen3.8-Flash · Qoder CLI | built | ~99 min (1 h 38 min 49 s wall; 1 h 13 min 18 s active) | 52.7558 credits at 17:49; 300.8933 session credits at exit | measured: 104 billable requests at 17:49; Qoder exit report: plan 300/300, session 300.8933, 398 tool calls; the two meters are not added together |
| 017 | DeepSeek V4.1 Flash Free · OpenCode | finished build 017 after the Qoder trial ended | ~25 min | 165,312 tokens processed | measured: 116,561 input + 23,506 output + 25,245 reasoning; 11.82 M cached reads not counted; 107 assistant turns |
| 018 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 018 | DeepSeek V4.1 Flash Free · OpenCode | built | ~35 min | — | not visible to the model; owner notes blank, no meter reading supplied |
| 019 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 019 | DeepSeek V4.1 Flash Free · OpenCode | built | ~30 min | — | not visible to the model; owner notes blank, no meter reading supplied |
| 020 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 020 | DeepSeek V4.1 Flash Free · OpenCode | built | ~15 min | — | not visible to the model; owner notes blank, no meter reading supplied |
| 021 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 021 | DeepSeek V4.1 Flash Free · OpenCode | built | ~10 min | 162,156 tokens processed | measured: 105,696 input + 28,262 output + 28,198 reasoning; 8.61 M cached reads not counted; OpenCode stats delta (see CHANGELOG build record) |
| 022 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 022 | Gemini 3.8 Flash · Google Antigravity | started build 022 (steps 0-4) and halted when it ran out of tokens | ~35 min | — | not recorded — time only |
| 022 | DeepSeek V4.1 Flash Free · OpenCode | finished build 022 (steps 5-6) after the Gemini halt, in two runs (the first stopped during the docs check) | ~38 min | 361,981 tokens processed | measured: 309,861 input + 32,999 output + 19,121 reasoning; 7,112,192 cache reads not counted; 69 steps; 68 tool calls; OpenCode stats delta, final reading after the swap and the docs check (see CHANGELOG build record) |
| 023 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt | — | — | not recorded |
| 023 | DeepSeek V4.1 Flash Free · OpenCode | built | ~17 min | 187,025 tokens processed | measured: 109,671 input + 36,437 output + 40,917 reasoning; 7,591,808 cache reads not counted; 67 steps; 68 tool calls; OpenCode stats delta, final reading after the swap and the live regression (see CHANGELOG build record) |
| 024 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt (effort Extra) | — | — | not recorded |
| 024 | DeepSeek V4.1 Flash Free · OpenCode | built (effort High) | ~33 min | 301,245 tokens processed | measured: 177,793 input + 52,299 output + 71,153 reasoning; 16,589,568 cache reads not counted; 164 steps; 170 tool calls; OpenCode stats delta, final reading after the swap and the live regression (see CHANGELOG build record) |
| 025 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt (effort Extra) | — | — | not recorded |
| 025 | DeepSeek V4.1 Flash Free · OpenCode | built (effort High) | ~13 min | 241,367 tokens processed | measured: 183,163 input + 35,981 output + 22,223 reasoning; 8,790,144 cache reads not counted; 81 steps; 103 tool calls; OpenCode stats delta, final reading after the swap and the live regression (see CHANGELOG build record) |
| 026 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt (effort Extra) | — | — | not recorded |
| 026 | DeepSeek V4.1 Flash Free · OpenCode | built (effort High) | ~15 min | 272,819 tokens processed | measured: 185,995 input + 50,082 output + 36,742 reasoning; 10,087,168 cache reads not counted; 93 steps; 115 tool calls; OpenCode stats delta, final reading after the swap and the live check (see CHANGELOG build record) |
| 027 | Claude.ai Sonnet 5.5 Extra · Claude.ai chat | wrote the prompt (effort Extra) | — | — | not recorded |
| 028 | Claude.ai Sonnet 5.5 · Claude.ai chat | wrote the prompt (effort High; prompts up to build 027 were written at Extra) | — | — | not recorded |
| 028 | DeepSeek V4.1 Flash Free · OpenCode | built (effort High) | ~26 min | 303,053 tokens processed | measured: 212,643 input + 50,583 output + 39,827 reasoning; 12,895,360 cache reads not counted; 109 steps; 109 tool calls; OpenCode stats delta, final reading after the swap and the live check (see the build record in plans/buildlog/028-20261114.md) |
| 029 | Claude.ai Sonnet 5.5 · Claude.ai chat | wrote the prompt (effort High) | — | — | not recorded |
| 029 | Mistral Medium 3.5 High · Vibe CLI | built (effort High) | ~60+ min | ~96.3k tokens (96,334 total, 95,104 cached) | session-wide stats from Vibe CLI Agent Statistics; Last Turn reading (build prompt may have overwritten previous turn); Cost: ~$6.62; Model: Mistral Medium 3.5 via mistral provider |
| 030 | GPT-6-Luna · OpenAI Codex CLI | built (effort High) | — | — | meter and duration not recorded; corrected in build 031 |
| 031 | GPT-6-Luna · OpenAI Codex CLI | built (effort High) | — | — | start reading: 133,712 total (118,604 input + 15,108 output, including 6,657 reasoning; 1,707,264 cached input shown separately); final reading not supplied, so build usage not recorded |
| 032 | 2026-11-14 | P-32 | Gemini 3.8 Flash | Medium | Antigravity | build | ~25 min | not recorded — time only | not recorded | not recorded | not recorded | not recorded | not recorded | not recorded | PENGUINSLIDE v4 overhaul |
| 033 | 2026-11-15 | P-33 | Gemini 3.8 Flash | Medium | Antigravity | build | ~20 min | not recorded — time only | not recorded | not recorded | not recorded | not recorded | not recorded | not recorded | PENGUINSLIDE v5 dual rivers & large sprites |
| 034 | 2026-11-15 | P-34 | Gemini 3.8 Flash | Medium | Antigravity | build | ~25 min | not recorded — time only | not recorded | not recorded | not recorded | not recorded | not recorded | not recorded | PENGUINSLIDE v6 fish island & layered art |
| 035 | 2026-11-15 | P-35 | Gemini 3.8 Flash | Medium | Antigravity | build | ~25 min | not recorded — time only | not recorded | not recorded | not recorded | not recorded | not recorded | not recorded | PENGUINSLIDE v7 pseudo-isometric view & Tuna |
| 027 | DeepSeek V4.1 Flash Free · OpenCode | built (effort High) | ~6 min | 117,458 tokens processed | measured: 73,339 input + 25,499 output + 18,620 reasoning; 5,544,064 cache reads not counted; 44 steps; 46 tool calls; OpenCode stats delta, final reading after the swap and the live check (see the build record in plans/buildlog/027-20261114.md) |
| 036 | DeepSeek V4.1 Flash Free · OpenCode | built (effort not shown) | ~68 min | 485,529 tokens processed | measured: 227,958 input + 90,200 output + 167,371 reasoning; 16,898,944 cache reads not counted; 171 steps; 201 tool calls; OpenCode stats delta, final reading after the swap and the live check (see the build record in plans/buildlog/036-20261115.md) |
| 037 | DeepSeek V4.1 Flash Free · OpenCode | built (effort not shown) | ~52 min | 863,602 tokens processed | measured: 691,603 input + 63,799 output + 108,200 reasoning; 15,546,112 cache reads not counted; 137 steps; 147 tool calls; OpenCode stats delta, final reading after the swap and the live check (see the build record in plans/buildlog/037-20261115.md) |
| 038 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and built | ~70 min (two sittings) | 1,052,704 tokens processed | measured: 816,177 input + 105,024 output + 131,503 reasoning; 32,730,624 cache reads not counted; 286 steps; 301 tool calls; OpenCode stats delta over the same three-day window, final reading after the swap and the live check (see the build record in plans/buildlog/038-20261115.md) |
| 039 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and built | ~31 min | 452,098 tokens processed | measured: 355,944 input + 39,638 output + 56,516 reasoning; 15,916,288 cache reads not counted; 147 steps; 160 tool calls; OpenCode stats delta over the same two-day window, final reading after the swap and the live check (see the build record in plans/buildlog/039-20261116.md) |
| 040 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and built | ~52 min | 333,427 tokens processed | measured: 235,806 input + 43,164 output + 54,457 reasoning; 16,279,040 cache reads not counted; 146 steps; 169 tool calls; OpenCode stats delta over the same two-day window, final reading after the swap and the live check (see the build record in plans/buildlog/040-20261117.md) |
| 041 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and built | ~40 min | 1,274,945 tokens processed | measured: 883,950 input + 154,177 output + 236,818 reasoning; 39,316,864 cache reads not counted; 397 steps; 456 tool calls; OpenCode stats delta over the same two-day window, final reading after the swap and the live check (see the build record in plans/buildlog/041-20261118.md) |
| 042 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and built | ~3 h across two sittings, with a long pause | not measurable as one delta — readings below | measured: the two-day stats window slid past midnight during the build, so final minus start is not meaningful; start reading on 2026-11-19 was 1,086,517 input + 121,612 output + 179,880 reasoning, 29,415,936 cache reads not counted, 327 steps, 371 tool calls; final reading on 2026-11-20 was 865,866 input + 119,898 output + 159,249 reasoning, 33,745,024 cache reads not counted, 353 steps, 438 tool calls; the 2026-11-20 day alone added 124 steps (see the build record in plans/buildlog/042-20261119.md) |
| 043 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and began the build (effort High) | not measured | not recorded | the saved usage-start.json reports 673,721 input + 112,481 output + 189,295 reasoning and 28,866,048 cache reads; PROGRESS.md separately records 672,508 input + 112,256 output + 188,622 reasoning and 28,763,904 cache reads. The readings conflict; final reading and duration were lost at halt, so no delta is stated |
| 043 | GPT-6-Luna · OpenAI Codex CLI | completed the build (effort High) | 2 h 39 min 28 s (Codex UI display) | final meter: 1,008,937 total tokens (not a build delta) | owner-provided end reading: 832,968 input + 175,969 output (86,596 reasoning included in output); 39,387,264 cached input shown separately and not counted. Start meter not checked, so build delta is unavailable; no credit reading supplied |
| 044 | Claude Opus 4.6 (Thinking) · Google Antigravity | planned (About prompt part 1) | ~30 min | session quota | rate limit reached; token count not exposed in CLI stdout |
| 044 | Gemini 3.8 Flash (High) · Google Antigravity | planned & built (About overlay) | ~40 min | session quota | Antigravity quota; token count not exposed in CLI stdout |
| 045 | Claude.Ai Sonnet 5.5 · Claude.ai | edited the reflection (effort High) | — | — | prompt text edit; usage and duration not reported |
| 045 | GPT-6-Luna · OpenAI Codex CLI | built (effort High) | not recorded | end snapshot: 1,556,975 total tokens (not a build delta) | owner-supplied final reading: 1,295,647 input + 261,328 output (135,075 reasoning included); 51,818,112 cached input shown separately and not counted. Start token total was not captured, so usage delta is unavailable; elapsed time was not supplied |
| 046 | Gemini 3.8 Flash · Google Antigravity | planned & built (SIMONENUTS; effort High) | ~45 min | session quota | Antigravity quota / weekly rate limit; token telemetry not exposed in CLI stdout |
| 047 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and built (effort High) | about 24 h 15 min wall-clock, including an overnight pause and two token-limit interruptions; active time not measured | not measurable as one delta — readings below | measured: the two-day stats window slid forward during the build, so the start and final readings do not overlap; start reading on 2026-11-23 before edits was 576,253 input + 87,332 output + 124,938 reasoning, 17,129,600 cache reads not counted, 160 steps, 165 tool calls, 6 prompts; final reading on 2026-11-24 after the swap was 461,853 input + 39,203 output + 50,445 reasoning, 15,826,176 cache reads not counted, 140 steps, 153 tool calls, 4 prompts; no delta is stated |
| 048 | DeepSeek V4.1 Flash Free · OpenCode | built (effort High) | about 3 min | 9,242 input + 7,321 output + 5,658 reasoning (22,221 tokens total); 2,412,928 cache reads not counted; 25 steps; 25 tool calls | `opencode stats --days 2 --json`, final minus start; cache reads separate and not counted; the two readings were 2 min 45 s apart |
| 049 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and built (effort High) | about 4 min wall-clock to the final reading; records written after | not recorded | no start reading was taken; the final reading is recorded as context, not as a build delta |
| 050 | DeepSeek V4.1 Flash Free · OpenCode | wrote the prompt with the owner (effort High) and built (effort High) | about 29 h 30 min wall-clock, including an overnight token-limit pause; active time not measured | not measurable as one delta — readings below | measured: the two-day stats window slid during the pause, so the start and final readings do not overlap; start reading on 2026-11-25 before edits was 1,102,402 input + 93,680 output + 184,508 reasoning, 22,784,768 cache reads not counted, 230 steps, 279 tool calls, 11 prompts; a resume reading on 2026-11-26 was 541,723 input + 64,886 output + 157,849 reasoning, 11,926,912 cache reads not counted, 133 steps, 179 tool calls, 7 prompts; final reading on 2026-11-26 before the records was 705,174 input + 88,070 output + 180,773 reasoning, 19,845,120 cache reads not counted, 192 steps, 238 tool calls, 7 prompts; no delta is stated |
| 051 | DeepSeek V4.1 Flash Free · OpenCode | built the checker, records and workflow; the prompt was written with the owner (effort High) | about 28 h 35 min wall-clock, including a token-limit pause; active time not measured | not measurable as one delta — readings below | measured: the two-day stats window slid during the pause, so the start, resume and final readings do not overlap; start reading on 2026-11-27 before edits was 568,782 input + 52,246 output + 113,769 reasoning, 15,069,056 cache reads not counted, 145 steps, 151 tool calls, 6 prompts; resume reading on 2026-11-28 was 415,010 input + 29,317 output + 101,808 reasoning, 8,939,520 cache reads not counted, 99 steps, 111 tool calls, 6 prompts; final reading on 2026-11-28 before the records was 436,921 input + 39,482 output + 113,926 reasoning, 12,767,616 cache reads not counted, 128 steps, 142 tool calls, 6 prompts; no delta is stated |
| 052 | DeepSeek V4.1 Flash Free · OpenCode | built the rules front door, contracts, checker additions, backup script and records; effort High | not measured — the build spanned 2026-11-29 and 2026-11-30; active time not measured | 580,624 tokens (409,055 input + 66,010 output + 105,559 reasoning; 15,422,080 cache reads not counted; 147 steps; 177 tool calls; 9 prompts; cost $0) at the final reading | measured: `opencode stats --days 2 --json` on 2026-11-30 before the records; the two-day window began at 2026-11-29 00:00 and contains this one session, so the reading covers the build; no start reading was taken |
| 053 | DeepSeek V4.1 Flash Free · OpenCode | built the twelve design sheets, the card baseline, the playtest form, the two-track rule correction and the `game-designs` check; effort High | not measured — the build spanned 2026-11-30 and 2026-12-01, with token-limit pauses; active time not measured | not measurable as one delta — readings below | measured: the two-day stats window slid across two token-limit pauses, so the start, resume and final readings do not overlap; start reading on 2026-11-30 before edits was 478,336 input + 88,997 output + 120,845 reasoning, 20,350,208 cache reads not counted, 204 steps, 237 tool calls, 14 prompts; resume reading on 2026-12-01 was 344,299 input + 49,076 output + 34,720 reasoning, 16,905,600 cache reads not counted, 149 steps, 164 tool calls, 7 prompts; final reading on 2026-12-01 before the records was 618,331 input + 51,476 output + 40,026 reasoning, 17,447,936 cache reads not counted, 161 steps, 185 tool calls, 7 prompts; no delta is stated |
| 054 | DeepSeek V4.1 Flash Free · OpenCode | built the capability contract: the game-profile table, the long/save, guide and multiplayer rules, the design-sheet fields and the `game-profiles` check; effort High | not measured — the session exposes no token meter | not visible to the model; no delta stated | measured: no start or final token reading was visible in the session, so no usage is claimed |
| 055 | DeepSeek V4.1 Flash Free · OpenCode | built the contract validation: stale rule facts corrected, the capability fields added to the concept, review, playtest and prompt forms, the canonical class limit and the network tokens required by the checker, and the `capability-templates` check; effort High | ~34 min (22:18:05–22:51:33 on 2026-12-01) | 190,107 tokens processed | measured: 140,601 input + 32,636 output + 16,870 reasoning; 9,022,336 cache reads not counted; 91 assistant messages; summed from the OpenCode session's per-message token counts inside the build window (see the build record in plans/buildlog/055-20261201.md) |
| 056 | DeepSeek V4.1 Flash Free · OpenCode | built the validation gate: the existing-tag rule, the `rules/01` build row inside `build-id`, the `fault-coverage` check and eleven missing meta-check faults, and the usage-meter wording; effort High | ~23 min (07:59:41–08:22:22 on 2026-12-02) | 205,165 tokens processed | measured: 129,040 input + 27,994 output + 48,131 reasoning; 9,057,152 cache reads not counted; 86 steps; the difference between the two `opencode stats --days 1 --json` readings (see plans/buildlog/056-20261202.md) |
| 057 | DeepSeek V4.1 Flash Free · OpenCode | built the first legacy cleanup: PANDASNACK's offscreen canvas removed, the four-line how-to card and the ALL-CAPS name added, v2 with a new module hash, the isolation baseline row removed; effort High | ~17 min (20:06:05–20:23:06 on 2026-12-02) | 120,391 tokens processed | measured: 61,792 input + 25,876 output + 32,723 reasoning; 6,383,360 cache reads not counted; 54 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/057-20261202.md) |
| 058 | DeepSeek V4.1 Flash Free · OpenCode | built the second legacy cleanup: HUGPARADE's score epoch moved to shell helpers with the same key, the two isolation baseline rows removed, v3 with a new module hash; effort High | ~11 min (20:41:08–20:52:34 on 2026-12-02) | 119,482 tokens processed | measured: 81,007 input + 20,638 output + 17,837 reasoning; 4,746,624 cache reads not counted; 44 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/058-20261202.md) |
| 059 | DeepSeek V4.1 Flash Free · OpenCode | built the third legacy cleanup: PENGUINSLIDE's private ?test=1 hook and four test helpers removed, the isolation baseline row removed, v10 with a new module hash; effort High | ~9 min (19:09:23–19:18:09 on 2026-12-03) | 79,688 tokens processed | measured: 49,133 input + 19,978 output + 10,577 reasoning; 5,959,680 cache reads not counted; 49 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/059-20261203.md) |
| 060 | DeepSeek V4.1 Flash Free · OpenCode | built the fourth legacy cleanup: CHASEKILLKANT's private ?test=1 hook and its fixture removed, the isolation baseline row removed, v5 with a new module hash; effort High | ~5 min (19:24:53–19:29:28 on 2026-12-03) | 305,411 tokens processed | measured: 288,175 input + 14,504 output + 2,732 reasoning; 2,365,056 cache reads not counted; 22 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/060-20261203.md) |
| 061 | DeepSeek V4.1 Flash Free · OpenCode | built the fifth legacy cleanup: HESHETHEYIT's private ?test=1 hook and its fixture removed, the isolation baseline row removed, v3 with a new module hash; effort High | ~4 min (19:43:08–19:47:12 on 2026-12-03) | 37,094 tokens processed | measured: 21,306 input + 13,992 output + 1,796 reasoning; 1,700,736 cache reads not counted; 19 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/061-20261203.md) |
| 062 | DeepSeek V4.1 Flash Free · OpenCode | built the sixth and last legacy isolation cleanup: SIMONENUTS's clock moved to the shell helper nowMilliseconds(), the last isolation baseline row removed, v2 with a new module hash; effort High | ~10 min (19:56:15–20:05:49 on 2026-12-03) | 78,309 tokens processed | measured: 47,675 input + 18,207 output + 12,427 reasoning; 5,255,168 cache reads not counted; 37 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/062-20261203.md) |
| 063 | DeepSeek V4.1 Flash Free · OpenCode | built the seventh legacy cleanup and the first card build: BOOPEEK's 25-character how-to line split into two lines of 13 and 11, the design-baseline row removed, v3 with a new module hash; effort High | ~5 min (20:16:07–20:21:31 on 2026-12-03) | 60,184 tokens processed | measured: 36,385 input + 16,683 output + 7,116 reasoning; 1,882,752 cache reads not counted; 20 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/063-20261203.md) |
| 064 | DeepSeek V4.1 Flash Free · OpenCode | built the eighth legacy cleanup and the second card build: SPROUTUP's 31-character how-to line split into two lines of 22 and 8, the last design-baseline row removed, v2 with a new module hash; effort High | ~27 min (07:45:39–08:12:43 on 2026-12-04) | 65,407 tokens processed | measured: 38,953 input + 19,250 output + 7,204 reasoning; 3,708,032 cache reads not counted; 26 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/064-20261204.md) |
| 065 | DeepSeek V4.1 Flash Free · OpenCode | built the credits sync: one private roster, two generated public views, the About drift corrected, a `credits` check with six planted faults, the `about-credits` shell pin and `rules/13-CREDITS.md`; effort High | ~21 min (20:06:52–20:28:03 on 2026-12-04) | 352,506 tokens processed | measured: 280,778 input + 38,017 output + 33,711 reasoning; 12,944,768 cache reads not counted; 124 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/065-20261204.md) |
| 066 | DeepSeek V4.1 Flash Free · OpenCode | built the API-access credits and the comic caption fix: a fourth `access` kind, OrcaRouter and Token Harbor with dated evidence, a third README table and an About API Access group, four credits faults, and the caption no longer clipped; effort High | ~34 min (08:04:18–08:38:22 on 2026-12-05) | 303,164 tokens processed | measured: 218,982 input + 40,286 output + 43,896 reasoning; 17,250,432 cache reads not counted; 178 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/066-20261205.md) |
| 067 | DeepSeek V4.1 Flash Free · OpenCode | built audio as a first-class element: one named `SOUND_CUES` registry, a play-by-name `playSoundCue`, a registry-only shell pin, an `audio-cues` check with five faults and one additive control, the SIMONENUTS grandfather row, and the D9/D17 boundary wording; effort High | ~13 min (10:41:06–10:53:43 on 2026-12-05) | 237,885 tokens processed | measured: 171,446 input + 28,137 output + 38,302 reasoning; 9,041,792 cache reads not counted; 85 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/067-20261205.md) |
| 068 | DeepSeek V4.1 Flash Free · OpenCode | built the shelf guides: one collapsed `GUIDES` panel, twelve short spoiler-free guides generated from `plans/guides/`, a `SHELF_GUIDES` block, a registry-only `guides` shell pin, a `shelf-guides` check with six faults and one regenerate control, and the rules-page update; effort High | ~17 min (11:42:51–12:00:09 on 2026-12-05) | 176,808 tokens processed | measured: 125,342 input + 32,106 output + 19,360 reasoning; 9,766,272 cache reads not counted; 83 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/068-20261205.md) |

| 069 | GLM 5.3 Flash (Mistral Hosted) · Vibe CLI | prompt only — designed CUTWORMFUN with the owner and wrote the P-071 build prompt; no game or shell module was built (the build stamp moved; records only); effort max | not recorded (session-spanning discussion) | not recorded as a build delta (session-spanning; start reading, owner-supplied Agent Statistics: Steps 11, session total 51,857,441 tokens, cost $0.0000; final reading at BUILD COMPLETE, owner-supplied Agent Statistics: Steps 55, session total 63,803,093 tokens — 63,562,333 prompt with 61,774,976 cached + 240,760 completion — last turn 179,929 tokens, cost $0.0000) | Vibe CLI Agent Statistics panel, read by the owner; the meter is cumulative across models, so no delta is computed |
| 070 | DeepSeek V4.1 Flash Free · OpenCode | built the CUTWORMFUN readiness audit: signed the design review as an independent model and tool, corrected P-071 (stage-gate paths, all five AGENTS.md count words, README tagline, conventions, rules/01, the owner `git add`, a fresh baseline), and wrote the 070 records; no game or shell code changed (the build stamp moved); effort High | ~18 min (09:23–09:41 on 2026-12-06) | 217,606 tokens processed | measured: 157,284 input + 31,218 output + 29,104 reasoning; 7,276,032 cache reads not counted; 71 steps; the difference between the two `opencode stats --days 2 --json` readings (see plans/buildlog/070-20261206.md) |
| 071 | GLM 5.3 Flash (Mistral Hosted) · Vibe CLI | built — added CUTWORMFUN, the thirteenth game, from the audited prompt P-071: the new module IIFE with its cycling tool trio and shiver tell, the registry entry, revision v1 frozen, the shell count words, the generated shelf guide under the guides waiver, and the records; effort max | not recorded precisely (session-spanning); about 2 h 18 min of build work (12:42–15:00 WIB on 2026-12-06; wall clock at the start and at the live verification; two Vibe CLI context compactions sit inside the span) | not recorded as a build delta (session-spanning; the meter is cumulative across models, so no delta is computed; start reading, owner-supplied Agent Statistics at STEP 0: Steps 4, session total 65,521,800 tokens — 65,269,058 prompt with 63,285,248 cached + 252,742 completion — last turn 202,188 tokens, cost $0.0000; one turn was lost to a Vibe CLI API error, reasoning_effort rejected, no file touched; final reading at BUILD COMPLETE, owner-supplied Agent Statistics: Steps 132, session total 82,530,759 tokens — 82,101,727 prompt with 79,795,712 cached + 429,032 completion — last turn 137,313 tokens, cost $0.0000) | Vibe CLI Agent Statistics panel, read by the owner |
| 072 | DeepSeek V4.1 Flash Free · OpenCode | built — CUTWORMFUN v2 art and feel pass in one run under the owner's art direction: the bigger 24 x 28 bandaged worm, seven distinct animated terrains, sink/gap/rise hole travel, the 2.8 s input-hidden flee card, the in-stage health/progress/tool HUD, 22 x 22 flesh-toned grab and punch hands, retuned timings and storybook finales; revision v2 frozen at 072; the other twelve modules byte-identical; effort High | not recorded precisely (session-spanning; the build began 2026-12-06 and resumed 2026-12-07 after the free-tier token limit) | not recorded as a build delta (no meter reading was supplied by the owner; the free-tier session was paused at the token limit and resumed) | session record; no meter supplied |
| 073 | DeepSeek V4.1 Flash Free · OpenCode | built — the 200 x 200 stage foundation: one shared canvas, `GAME_ART_SIZES` and `artSizeFor`, the twelve legacy games at 100 art drawn 2x and pixel-identical, the shell-owned 5-second ending hold with a countdown badge and the 1-second ESC grace, the repinned shell regions, the new `stage-sizes` and `ending-hold` checks and the rules/docs/records; no game module changed; effort High | not recorded (session-spanning) | not recorded as a build delta (no meter reading was supplied by the owner; the session spanned the 073 work and its pauses) | session record; no meter supplied |
| 074 | DeepSeek V4.1 Flash Free · OpenCode | built — CUTWORMFUN v3 native 200-art pass: the worm, face, holes and seven terrains on the 200 grid, one uniform strike rule and one prominent weapon cursor for the scissors, grab hand and punch fist, a 1.6 s pulsing warning and wipe instead of the flee card, one terrain indicator, and the first real five-second ending hold on both finales; the legacy module hashes unchanged; effort High | not recorded (session-spanning) | not recorded as a build delta (no meter reading was supplied by the owner; the session spans the 074 work and its pauses) | session record; no meter supplied |
| 075 | DeepSeek V4.1 Flash Free · OpenCode | built — CUTWORMFUN v4: five hearts, the field name and journey words in a dark HUD band; clamped pupils, a cursor-read tongue/O mouth and a longer segmented body; per-field jittered holes; a raised soil dome, dotted route and destination ring for a dodge; an open spread-finger grab hand, diagonally open scissors and a clearer punch fist; a concise escape warning; a CAUGHT! recovery scene (horizontal Wormy on a trophy mount, transparent IV bag, metal stand and an animated EKG) and an ESCAPED! beach (moving clouds, rotating rays, a big drink, proper sunglasses, no palm); revision v4 frozen at 075; the legacy module hashes unchanged | not recorded (session-spanning; the free tier paused at the token limit and resumed the next day) | not recorded as a build delta (no meter reading was supplied by the owner) | session record; no meter supplied |
| 076 | DeepSeek V4.1 Flash Free · OpenCode | built — CUTWORMFUN v5: seven fields, seven hits and seven mistakes; one swing per appearance; the shiver tell replaced by a shrinking gold dive ring; fixed, widely spread holes in every field; a far-hole dive of at least 75 px chosen for cursor distance, with an honest route, bump and destination ring; a transition only after a hit with the GOT HIM! plate; seven hearts as the mistakes left and the journey from 7 to 1 field; mirrored straight-blade scissors with gold loops and a rivet; bare pale peach hands; flashing WORMY ESCAPED! over a slimmer bubbling drink with ice and citrus; WORMY CAUGHT! with ALIVE AND PATCHED over a left-facing side-profile Wormy on the trophy mount, keeping the IV bag, bubbles, tube, stand and EKG; revision v5 frozen at 076; the legacy module hashes unchanged | not recorded (session-spanning) | not recorded as a build delta (no meter reading was supplied by the owner) | session record; no meter supplied |
| 077 | DeepSeek V4.1 Flash Free · OpenCode | built — CUTWORMFUN v6, the runaway chase and shared-endings pass: one field per round; Wormy peeks, holds, crouches and dives to a far hole while the round ring closes; a hit or a timeout ends the round and moves him on, a whiff costs a slip but keeps the round; the 1-to-7 field cycle and the wrap plate; seven hits catch, seven slips free; seven hearts, the field name and the slip words from 7 to 1; one shared 176 x 34 ending banner with a gold frame, cream inner line, private 4 x 6 title font at scale 2 and no shadows; one cream stats card; `WORMY ESCAPED! / FREE IN THE SUN` and `WORMY CAUGHT! / ALIVE AND ON DISPLAY`; a front-facing caught head with idle glances, a slow blink, a flat mouth, a bandage, IV tube and two gold-buckled straps; the legacy module hashes unchanged; revision v6 frozen at 077 | not recorded (session-spanning) | not recorded as a build delta (no meter reading was supplied by the owner) | session record; no meter supplied |
| 078 | DeepSeek V4.1 Flash Free · OpenCode | built — CUTWORMFUN v7, the 5-3-5 chase and Glowcap Grove: five hits catch, five slips escape, three fields; the 2 + 2 + 1 hit split with map changes only on bandages 2 and 4; miss and timeout stay in the field with a small flash, a far-hole dodge and a fresh per-surfacing ring; the first-hit tightening of 0.10 s ring and 0.05 s hold; the 700 score ceiling with a 200 catch bonus; the two-row HUD with bandage pips grouped 2 / 2 / 1, five shell tracks and the centred field name; Garden, Flowerbed and Glowcap Grove, with coral-and-cream mushrooms, mint fireflies, drifting spores and a sleepy snail as backdrop only and every hole soft soil; the shared endings, front-facing caught head, IV/EKG, beach and five-second hold kept; the legacy module hashes unchanged; revision v7 frozen at 078 | not recorded (session-spanning) | not recorded as a build delta (no meter reading was supplied by the owner) | session record; no meter supplied |
| 079 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — CUTWORMFUN v8, the feel polish pass: shorter rings and holds in all three fields (Garden 2.40 s / 0.95 s, Flowerbed 2.10 s / 0.85 s, Glowcap Grove 1.75 s / 0.70 s), a 0.15 s / 0.08 s first-hit tightening with 0.90 s / 0.50 s floors and exact derived dive gaps (0.46 / 0.29 / 0.12 s); the right-hand HUD track now fills with a coral slip cross instead of the sea-blue shell; punchier shelf concept and tagline; a rewritten 116-word guide; the model display-name change recorded; revision v8 frozen at 079; the twelve legacy modules unchanged | measured ~6 min (11:54:04–12:00:20 on 2026-12-16) | 108,392 tokens processed | measured: 78,152 input + 16,189 output + 14,051 reasoning; 6,459,648 cache reads not counted; $0 |
| 080 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — the rules and shell foundation, no game change: the restart-to-intro rule, the ending hold that also swallows RESTART and SHELF, the one-pixel art rule for 200-art games with a new pinned 6 x 8 body / 8 x 12 title font, the offline-first multiplayer wording with no same-device two-player mode, and the `game-profiles` check that allows two players only online; the thirteen modules stay byte-identical | measured ~8 min (13:14:59–13:22:53 on 2026-12-16) | 144,829 tokens processed | measured: 98,454 input + 23,384 output + 22,991 reasoning; 5,912,192 cache reads not counted; $0 |
| 081 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — HESHETHEYIT v4, the first native 200 x 200 one-pixel game, plus the one-pixel art ratchet: `GAME_ART_SIZES` gives HESHETHEYIT 200 art; every sprite, map, icon and glyph uses 1 px cells and the shell 6 x 8 body / 8 x 12 title one-pixel text; a closed bud on the how-to and PICK cards hides the petal count until PICK blooms it; bordered happy heart and sad rain ending vignettes showing the full answer in title type; named TICK, POP, FANFARE and BOOP cues; `holdEnding()` after saving the last answer; R and RESTART return to the how-to card and start play on the card; the shelf preview, hint copy, design sheet, game version and records move to v4; the checker gains `one-pixel-art` with a one-way `plans/one-pixel-baseline.txt` ratchet (CUTWORMFUN's 18 scaled sprites and 18 legacy text calls grandfathered until v9; HESHETHEYIT has no row) and four fault cases; the twelve other modules stay byte-identical | not recorded (session-spanning; 2026-12-17 to 2026-12-18, paused at the free-tier token limit) | not recorded as a build delta (session-spanning; the two two-day stats windows do not match) | session record; no meter delta stated |
| 082 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — HESHETHEYIT v5, from the owner's `GO -UNFREEZE HESHETHEYIT`: a fresh symmetric 26 x 16 one-pixel night saucer with a centred 10 px dome, a wide elliptical hull, five chase lamps and one centred two-pixel beacon; livelier skies with four clouds, five bees, five birds, eight fireflies and 52 stars, with varied motion phases; a light uplift of the happy and sad ending vignettes (three clouds each, five hearts and two sparkles, ten rain loops) and the shelf preview (three clouds, three bees); every sprite and map at scale 1, the shelf guide, hint copy and CONTROLS.md unchanged, and the twelve other modules byte-identical | not recorded (session-spanning across 2026-12-18 and 2026-12-19, with provider pauses and a free-tier stop) | not recorded as a build delta (session-spanning; the two-day stats window does not match the start reading) | session record; no meter delta stated |
| 083 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — rulebook truth pass (no game, shell or public-screen change): corrected the thirteen-game counts, the shared 200 x 200 stage with per-game art sizes, ending-hold and restart history, CUTWORMFUN ship date and one-pixel helper names, statuses, debt statements, guide timing, all eleven shell pin rows and the full 45-check inventory; added the `truth-docs` check with eleven planted faults and one history control; the thirteen module hashes unchanged; effort High | ~11 min (22:49:43–23:00:41 on 2026-12-19) | 828,991 tokens processed | measured: 717,703 input + 48,668 output + 62,620 reasoning; 8,898,432 cache reads not counted; 101 steps; 230 tool calls; cost $0; the difference between the two `opencode stats --days 2 --json` readings (same two-day window, from 2026-12-18 00:00 +0800) |
| 084 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — CUTWORMFUN v9, from the owner's `GO -UNFREEZE CUTWORMFUN — v9`: every scaled-sprite call (18) and legacy-text call (18) replaced by native 200 x 200 scale-1 art and the shell one-pixel body and title fonts; Wormy, the resting and escaped worms, the three tools, the drink, the native scenery maps and the shelf preview redrawn; card-return restart and a registered TICK cue when a run starts from the card; gameplay timing, scores, the 5-3-5 ladder, the three fields, five fixed holes per field, the HUD structure and both endings unchanged; CUTWORMFUN rows removed from `plans/one-pixel-baseline.txt`; design sheet, rules, plans, checker and fault anchors updated; the other twelve modules byte-identical; effort High | not recorded (session-spanning across 2026-12-19 and 2026-12-20) | not recorded as a build delta (session-spanning; the two-day stats window does not match the start reading) | session record; no meter delta stated |
| 085 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — CUTWORMFUN v10, from the owner's `GO -UNFREEZE UNWORMFUN - v10` (read as CUTWORMFUN): a slimmer 36 x 72 Wormy that keeps his face; the three tools redrawn at 38 x 38 with aligned scissor blades and ring handles, a natural grab hand and a fist; a continuous scissors, grab hand and punch fist cycle on every hit or miss with a timeout keeping the tool; windup and swing poses that cut, squeeze and press the fist down; a closed-base drink with a solid foot and one-pixel walls; a sun disc with a highlight and shade plus eight separate long and short rays, static under reduced motion; the escaped Wormy and towel slimmed to match; gameplay, scores, the 5-3-5 ladder, the three fields, five fixed holes per field, the HUD and both endings unchanged; the other twelve modules byte-identical; effort High | not recorded (session-spanning across 2026-12-19 and 2026-12-20) | not recorded as a build delta (session-spanning; the two-day stats window does not match the start reading) | session record; no meter delta stated |
| 086 | GLM 5.3 Flash (Mistral Hosted) · Vibe CLI | built — PADDLEPALS v1, the fourteenth game, from the audited prompt P-086: the new native 200 x 200 one-pixel pond-rally module (mint frog YOU, peach newt OPP at PAL, the red berry, BIG REACH 36 to 64 px for 2 s with an 8 s refill, three-beat countdown serves, first to five points, the five-second ending hold before the results card, the six named cues, the shelf preview and the four-line how-to card); the registry, revision and art-size entries; the regenerated fourteen-guide block under the UNFREEZE SHELL guides waiver; the count words in AGENTS.md, README, CONTROLS, the rules and the plans; the checker literals and the fault anchors; the records; the thirteen other modules byte-identical; effort max | session-spanning; the build window ran inside 2026-12-22 (wall clock at STEP 0 and at BUILD COMPLETE, recorded in the build report) | no build delta is added: the owner supplied the Vibe CLI exit reading of the GLM 5.3 Flash (Mistral Hosted) session on 2026-12-22, "Total tokens used this session: input=18,073,490 output=171,032 (total=18,244,522)", at effort max; the start reading was never captured and the figure is session-cumulative, so it is recorded as an end snapshot and not added to any total (the build 045 precedent) | Vibe CLI exit display, supplied by the owner |
| 087 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — PADDLEPALS v2 hint fix and build-086 truth pass, from the owner's "Okay, please ‘GO’, and please INCLUDE the hint fix": the PADDLEPALS shelf hint now reads `SPACE or tap to REACH`; the design run length is about 35-80 seconds; the regenerated guides block and its guides shell pin; the seven dated build-086 truth corrections; the checker history allowance for trailing dated corrections and three new history faults; the thirteen other modules byte-identical; effort High | about 22 min (13:18–13:40 on 2026-12-23) | 356,025 tokens processed | measured: 302,203 input + 33,109 output + 20,713 reasoning; 7,643,035 cache reads not counted; 78 steps; cost $0; the difference between the two `opencode stats --days 2 --json` readings (same two-day window, from 2026-12-22 00:00 +0800) |
| 088 | Mistral 5 Nano (Preview) · Vibe CLI | built — PADDLEPALS v3, the EXPAND label and the art package, from the owner-approved prompt P-088: the REACH to EXPAND relabel across the contract actionLabel, how-to card, hint, CONTROLS, design sheet and guide (SPROUTUP keeps REACH); the chibi pal art with highlight eyes, blush and stronger squash; the EXPAND comedy (X eyes, tongue out, return bounce and the accelerating body blink); the tinted textured name bars, decorative HUD, livelier pond and two-frame berry; the framed ending popup with YOU WIN! / YOU LOST!, winner and loser portraits and the score during the hold; the revision, stamps, guides regeneration under the UNFREEZE SHELL guides waiver, checker and fault literals, docs and records; the thirteen other modules byte-identical; multiplayer out of scope; effort max | 2026-12-23; owner-supplied anchors 14:16 +0800 (start) and 20:11 +0800 (final reading), session-spanning with pauses, so no build duration is claimed | no build delta is added: the owner supplied the final Vibe CLI reading at 20:11 +0800 on 2026-12-23 — Agent Statistics: 74 steps, session prompt 145,653,509 tokens (139,248,384 cached), session completion 977,089, session total 146,630,598 LLM tokens, cost $0.0000, Free plan 34% used; exit display "Total tokens used this session: input=20,424,597 output=168,873 (total=20,593,470)". The start reading was never captured and the figures are session-cumulative, so they are recorded as an end snapshot and not added to any total (the build 086 precedent); cache reads are separate and not counted | Vibe CLI status and exit display, supplied by the owner at 20:11 +0800 on 2026-12-23 |
| 089 | Mistral 5 Nano (Preview) · Vibe CLI | built — PADDLEPALS v4, difficulty modes, three maps, first to four, ending score details and a hand-drawn pixel-art pass, from the owner-approved prompt P-089: the select screen (left/right difficulty, up/down map, defaults MEDIUM and POND), the EASY/MEDIUM/HARD CPU profiles with the CPU never EXPANDing, the POND/NIGHT/AUTUMN palette variants with identical physics, first to 4 points with a 600 ceiling, the ending score breakdown during the hold, and the hand-drawn frog/newt/berry/pond art; the revision, stamps, guides regeneration under the UNFREEZE SHELL guides waiver, checker and fault literals, docs and records; the thirteen other modules byte-identical; multiplayer out of scope; effort max | 2026-12-23; start clock 21:46 +0800 from the system date and no finish clock captured by the tool, so no duration is claimed | no build delta: the Vibe CLI Agent Statistics display is not visible to this tool, so usage is not recorded - time only; the owner may supply the final reading for the ledger | not recorded - time only |
| 090 | Mistral 5 Nano (Preview) · Vibe CLI | built — PADDLEPALS v5 visible selection revision, from the owner-authorized prompt P-090: the full pond remains visible behind small difficulty and map chips, with a newt expression preview for the CPU difficulty; the revision, stamps, regenerated guides, checker and fault literals, docs and records; the thirteen other modules byte-identical; multiplayer out of scope; effort max | 2026-12-23; about 39 min (22:46–23:25 +0800; STEP 0 clock 14:46 UTC = 22:46 +0800; owner-supplied finish; back-to-back after build 089) | owner-supplied final Vibe CLI reading at 23:25 +0800: Agent Statistics 88 steps; session prompt 196,147,261 (188,418,560 cached); session completion 1,182,189; session total LLM 197,329,450; last turn 301,662 (298,496 cached); cost $0.0000; Free plan 43% used, resets 1 Jan 2027, pay-as-you-go off. Exit display: "Total tokens used this session: input=50,493,752 output=205,100 (total=50,698,852)". Session-cumulative end snapshots, not a build delta; no start usage reading, so no token delta is added; cache reads are separate and not counted | Vibe CLI Agent Statistics and exit display supplied by the owner at 23:25 +0800 on 2026-12-23; provider mistral; API base https://api.mistral.ai/v1; credential CLI OIDC session. The two meters are different units and are not added or converted |
| 091 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — PADDLEPALS v6 art, HUD, animation, both-side EXPAND and persistent ending, from the owner-approved prompt P-091 (approved 2026-12-24, UNFREEZE PADDLEPALS): richer default animation and real animated decor on POND/NIGHT/AUTUMN; larger framed side-tinted EXPAND meters and four cherry-like score tokens per side; independent EXPAND state for both pals with a conservative CPU reach trigger and a shared gold glow that fades and quickens before the shrink; reduced-motion calm loops and steady cues; a determined HARD preview; fresh-start defaults; one persistent ending scene with the replay prompt in the same frame and the separate results card retired; approved D7a/D10/D16 rulebook wording and D10 template row; revision, stamps, design sheet, docs, checker and fault literals, records; the thirteen other modules byte-identical; multiplayer out of scope; effort not displayed | 2026-12-24 to 2026-12-25; no duration recorded - time only | not recorded - time only | effort not displayed in OpenCode; no usage meter reading was visible to this tool, so no token delta is claimed |
| 092 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — short/long length rules only, from the owner-approved prompt P-092: renamed the default class from micro to short; short ceiling 300 s and long ceiling 15 min of active play (how-to or resume card, pauses and ending hold excluded); save mandatory above 5 min; rules, templates, profiles, design sheets, planning drafts, checker and fault suite updated; all fourteen modules byte-identical; no shell or guide pin changed; effort not displayed | 2026-12-26; about 24 min (23:12–23:36 +0800; STEP 0 reading at 23:12, close reading at 23:36) | 105 steps, 411,825 input + 42,938 output + 40,445 reasoning tokens (495,208 processed); 9,217,280 cache reads not counted as input; 190 tool calls; cost $0. Measured build window from `opencode stats --days 2 --json`, both readings in the same two-day window; the one-step swap, live checks and record writing came after the close reading and are not counted | effort not displayed in OpenCode; start reading recorded in plans/archive/pre-092/PROGRESS.md and close reading in plans/archive/pre-092/usage-close.json |
| 093 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — achievements registry engine (shell only), from the owner-approved prompt P-093: clean replacement of the earlier shelf achievement prototype with the pinned achievements-engine (exact v1 keys, checksum, validation, merge/recovery/quarantine, write protocol, session outbox, passive criteria, reportAchievementEvent and syncAchievements), the catalog with eight fresh core achievements and fourteen empty game slots, fresh icons, the grouped dialog with active counts and locked rules, queued notes, plain recovered/not-saved notices, verified reset, and rules/templates/docs/checker/fault suite; all fourteen modules byte-identical; no game plug-in; effort not displayed | 2026-12-27 to 2026-12-28; session-spanning (STEP 0 start 2026-12-27 19:51 +0800, close reading 2026-12-28 18:30 +0800); no active duration claimed | not recorded as a build delta — the two-day `opencode stats --days 2 --json` windows differ (STEP 0 reading: 288 steps, 1,662,676 input, 134,324 output, 172,158 reasoning, 25,020,928 cache reads, 521 tool calls, cost $0; close reading: 440 steps, 1,827,148 input, 174,118 output, 373,852 reasoning, 39,739,136 cache reads, 643 tool calls, cost $0); both readings are recorded in plans/archive/pre-093/, no delta is claimed | effort not displayed in OpenCode; start reading in plans/archive/pre-093/usage-start.json and close reading in plans/archive/pre-093/usage-close.json |
| 094 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — PADDLEPALS v7 art refresh, ending replay to SELECT with fresh defaults MEDIUM + POND, and the first game achievement plug-in, from the owner-approved prompt P-094 (UNFREEZE PADDLEPALS, UNFREEZE SHELL achievements-engine): vibrant cute one-pixel art refresh (dressed banks and walls, POND/NIGHT/AUTUMN scenes, 36 x 12 / 64 x 12 pals, 8 x 8 berry, HUD trim, ending frame, illustrated SELECT chips, decorated how-to card, richer 200 x 96 POND preview); ending replay prompt `TAP TO CHOOSE AGAIN` opens SELECT with fresh defaults; catalog events and four active solo event achievements EASY_WIN, MEDIUM_WIN, HARD_WIN and POND_MASTER (`event_count_3`, 12 active); `event_count_3` inside the repinned `achievements-engine`; match serial and win-only literal reports in `finishMatch`; new `paddlepals` check (48 checks), fault suite and node controls (199 cases), pins, rules, design sheet, review addendum, contract note, docs and records; all thirteen other modules and guides byte-identical; effort not displayed | 2026-12-29 22:47 +0800 start, halted on the free-tier token limit overnight, resumed 2026-12-30; session-spanning; no active duration claimed | not recorded as a build delta — the two-day `opencode stats --days 2 --json` windows differ (STEP 0 reading: 349 steps, 1,111,928 input, 114,489 output, 133,518 reasoning, 36,899,328 cache reads, 485 tool calls, cost $0; close reading: 428 steps, 1,534,547 input, 160,540 output, 234,033 reasoning, 45,184,512 cache reads, 537 tool calls, cost $0); both readings are recorded in plans/archive/pre-094/, no delta is claimed | effort not displayed in OpenCode; start reading in plans/archive/pre-094/usage-start.json and close reading in plans/archive/pre-094/usage-close.json |
| 095 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — PADDLEPALS v8 under owner unfreeze (UNFREEZE PADDLEPALS, UNFREEZE SHELL guides), from the owner-approved prompt P-095: light-pink axolotl with three feathery neon-pink frills per side in the same 36 x 12 / 64 x 12 maps and a wide friendly smile, with all opponent text, palette keys, previews, card, select, ending, shelf preview, guide and current docs updated; restrained per-map faux contact shadows under both pals and the berry, mirrored in the previews; gentle wall-plant sway on the POND / NIGHT / AUTUMN live maps with a pinned base, at most 1 px upper-row lean, per-plant phase, NIGHT glow heads following and zero offset under reduced motion; regenerated shelf guides block and only the `guides` shell pin repinned; extended `paddlepals` check, new planted faults and controls, rules, docs and records; thirteen other modules byte-identical; effort not displayed | 2026-12-31 17:20 +0800 start, halted on the free-tier token limit overnight, resumed and finished 2027-01-01; session-spanning; no active duration claimed | not recorded as a build delta — the two-day `opencode stats --days 2 --json` windows differ (STEP 0 reading: 247 steps, 1,041,283 input, 83,642 output, 96,002 reasoning, 25,622,784 cache reads, 298 tool calls, cost $0; close reading: 293 steps, 771,090 input, 86,072 output, 107,938 reasoning, 27,610,624 cache reads, 289 tool calls, cost $0); both readings are recorded in plans/archive/pre-095/, no delta is claimed | effort not displayed in OpenCode; start reading in plans/archive/pre-095/usage-start.json and close reading in plans/archive/pre-095/usage-close.json |
| 096 | DeepSeek V4.1 Flash 1214 Free · OpenCode | built — planning-safe manifest and drift tooling, from the owner-approved prompt P-096: committed `tests/manifest-sections.py` (explicit classifier defaulting unknown paths to pinned, tracked-file coverage, section 1/11 rows, validation, report-only drift, self-test); `manifest` validates section 11 after section 10 and exact coverage from build 096, planning rows recorded-not-enforced; `verify.py --drift` report-only and non-failing unfinished-build NOTE; fault suite copies all tracked files, repins pinned rows only and adds planning/manifest faults and controls; manifest/prompt templates, conventions, build workflow, checker rule, current-build surfaces and records; no game module, pinned shell region, guide, planning file or AGENTS.md change; history manifests 025-095 untouched; effort not displayed | 2027-01-02; about 42 min (16:17–16:59 +0800; STEP 0 reading at 16:17, close reading at 16:59) | 117 steps, 610,631 input + 68,771 output + 85,060 reasoning tokens (764,462 processed); 11,662,336 cache reads not counted as input; 215 tool calls; cost $0. Measured build window from `opencode stats --days 2 --json`, both readings in the same two-day window (from 2027-01-01 00:00 +0800); the one-step swap, live checks and record writing came after the close reading and are not counted | effort not displayed in OpenCode; start reading in plans/archive/pre-096/usage-096-start.json and close reading in plans/archive/pre-096/usage-096-close.json |

### Totals that can honestly be added
- **Build 093:** no build usage total is added. The STEP 0 reading (`plans/archive/pre-093/usage-start.json`, 2026-12-27 19:51 +0800) and the close reading (`plans/archive/pre-093/usage-close.json`, 2026-12-28 18:30 +0800) come from `opencode stats --days 2 --json`, but the two-day windows differ (start window from 2026-12-26 00:00, close window from 2026-12-27 00:00), so no delta is claimed and neither reading is added to any total.
- **Build 094:** no build usage total is added. The STEP 0 reading (`plans/archive/pre-094/usage-start.json`, 2026-12-29 22:47 +0800) and the close reading (`plans/archive/pre-094/usage-close.json`, 2026-12-30 12:04 +0800) come from `opencode stats --days 2 --json`, but the two-day windows differ (start window from 2026-12-28 00:00, close window from 2026-12-29 00:00), so no delta is claimed and neither reading is added to any total.
- **Build 095:** no build usage total is added. The STEP 0 reading (`plans/archive/pre-095/usage-start.json`, 2026-12-31 17:20 +0800) and the close reading (`plans/archive/pre-095/usage-close.json`, 2027-01-01 14:35 +0800) come from `opencode stats --days 2 --json`, but the two-day windows differ (start window from 2026-12-30 00:00, close window from 2026-12-31 00:00 +0800), so no delta is claimed and neither reading is added to any total.
- **Build 096:** measured about 42 min and 764,462 processed tokens (610,631 input + 68,771 output + 85,060 reasoning; 11,662,336 cache reads not counted; 117 steps; 215 tool calls; cost $0) in the same two-day `opencode stats --days 2 --json` window (2027-01-01 00:00 +0800 to 2027-01-02 16:59 +0800; STEP 0 reading 2027-01-02 16:17 +0800, close reading 16:59 +0800; `plans/archive/pre-096/usage-096-start.json` and `usage-096-close.json`); added once to the totals above. The one-step swap, live checks and record writing came after the close reading and are not counted.
- **Build 090:** no build usage total is added. The owner supplied a session-cumulative Agent Statistics reading (197,329,450 session total LLM tokens; 88 steps; cost $0.0000) and a separate exit display (input=50,493,752 output=205,100 total=50,698,852). No start usage reading was captured, so no delta is calculated; the two meters are not added or converted.
- **Credits, Qoder CLI, per-request transcript, builds 009-016:** 74.5874 credits over 1,143 billable requests.
- **Build 017, two readings, never added:** the transcript snapshot taken at 17:49 shows 52.7558 credits over 104 requests (incomplete: the session ran on afterwards). Qoder's own exit report shows session 300.8933 credits, 398 tool calls and the plan at 300/300 credits.
- **Unreconciled:** the transcript total for builds 009-016 plus the exit-report figure for build 017 is more than the 300-credit plan, and why is not known. Do not total these readings. The authoritative figure is Qoder's usage history, read by the owner.
- **Approximate list-price value:** the plan meter reads 300 of 300 trial credits used, which is about US$3.00 at about US$0.01 per credit. An estimate, not a bill: the trial is free. Check https://docs.qoder.com/account/pricing before relying on it. Never converted for tokens and never added across tools.
- **Iterations recorded (from build 017):** 4 over 1 build.
- **Iterations recorded (build 018):** 1 repair cycle pair (a 280 px control clash, fixed by stacking the corner pair under 360 px and using 4 px page padding).
- **Tokens, OpenCode readings (input + output + reasoning; cache reads not counted), builds 005, 017, 021, 023, 024, 025, 026, 027, 028, 036, 037, 038, 039, 040, 041, 048, 052, 055, 056, 057, 058, 059, 060, 061, 062, 063, 064, 065, 066, 067, 068, 070, 079, 080, 083, 087 092 and 096:** about 14.47 M tokens in total (005 is approximate at about 2.37 M; 017 is 165,312; 021 is 203,831 at the final reading; 023 is 187,025; 024 is 301,245 at the final reading after the swap and the live regression; 025 is 241,367 at the final reading after the swap and the live regression; 026 is 272,819 at the final reading after the swap and the live check; 027 is 117,458 at the final reading after the swap and the live check; 028 is 303,053 at the final reading after the swap and the live check; 036 is 485,529 at the final reading after the swap and the live check; 037 is 863,602 at the final reading after the swap and the live check; 038 is 1,052,704 at the final reading after the swap and the live check; 039 is 452,098 at the final reading after the swap and the live check; 040 is 333,427 at the final reading after the swap and the live check; 041 is 1,274,945 at the final reading after the swap and the live check; 048 is 22,221 at the final reading after the swap; 052 is 580,624 at the final reading before the records; 055 is 190,107 at the final reading after the swap and the live check; 056 is 205,165 at the final reading after the swap and the live check; 057 is 120,391 at the final reading after the swap and the live check; 058 is 119,482 at the final reading after the swap and the live check; 059 is 79,688 at the final reading after the swap and the live check; 060 is 305,411 at the final reading after the swap and the live check; 061 is 37,094 at the final reading after the swap and the live check; 062 is 78,309 at the final reading after the swap and the live check; 063 is 60,184 at the final reading after the swap and the live check; 064 is 65,407 at the final reading after the swap and the live check; 065 is 352,506 at the final reading after the swap and the live check; 066 is 303,164 at the final reading after the swap and the live check; 067 is 237,885 at the final reading after the swap and the live check; 068 is 176,808 at the final reading after the swap and the live check; 070 is 217,606 at the final reading after the swap and the live check; 079 is 108,392 at the close reading before the swap and the records; 080 is 144,829 at the close reading before the swap and the records; 083 is 828,991 at the close reading before the swap and the records; 087 is 356,025 at the final reading after the swap and the live check; 092 is 495,208 at the close reading before the swap and the records; 096 is 764,462 at the close reading). Builds 018, 019 and 020 have no token reading. Other token figures count different things and are never added to these. (The build 026 total should have read 3.74 M; corrected in build 027. The build 028 total was recomputed from the listed figures. The build 036 total was recomputed from the listed figures. The build 037 total was recomputed from the listed figures. The build 041 total was recomputed from the listed figures.) (Build 042 is not listed: its two-day stats window slid past midnight, so no build total can be stated; its ledger row carries the start and final readings. Build 047 has no build delta because its two-day readings do not overlap; build 049 was not recorded. Build 050 is not listed as a build delta: its two-day readings slid apart during the overnight pause. Build 051 is not listed as a build delta: its two-day readings slid apart during the token-limit pause. Build 053 is not listed as a build delta: its two-day readings slid apart across two token-limit pauses. Build 054 is not listed: no start or final reading was taken.)
- **Build 045:** no build usage total is added. The owner supplied the Codex CLI end snapshot: 1,556,975 total tokens (1,295,647 input + 261,328 output, including 135,075 reasoning); 51,818,112 cached input shown separately and not counted. The start total was not captured, and elapsed time was not supplied.
- **Build 043:** no build usage total is added. OpenCode's saved start record and the handover notes disagree, and its post-halt final reading was lost. The owner supplied the Codex CLI end meter (1,008,937 total; 832,968 input + 175,969 output, including 86,596 reasoning; 39,387,264 cached input not counted), but its start meter was not checked, so this is an end snapshot rather than a build delta. The Codex UI displayed 2 h 39 min 28 s; OpenCode time and combined duration remain unknown. No credit reading was supplied.
- **Build 021 usage note:** the ledger row for build 021 shows the reading taken when the records were written (162,156 tokens); the build's usage after the final swap is 203,831 tokens. The row is a record and is not edited.
- **Build 022 token reading:** 361,981 tokens (input 309,861 + output 32,999 + reasoning 19,121; 7,112,192 cache reads not counted; 69 steps; 68 tool calls; cost $0.00), from the OpenCode final reading after the swap and the docs check. An earlier post-swap reading of 249,131 was taken before the OpenCode run stopped and resumed; the ledger uses 361,981. Gemini 3.8 Flash's share of build 022 has no reading. The bullet above listed builds 005, 017 and 021 when this note was written; build 023 extended it.
- **Time by model, approximate.** Builds 000-002 and the GPT-OSS attempt have no time recorded, so DeepSeek and GLM are undercounted. One block = 10 minutes, rounded half up.

| Model | Minutes | At a glance |
|---|---|---|
| Qwen3.8-Flash | ~305 | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| DeepSeek V4.1 Flash Free | ~835 | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| Gemini 3.8 Flash | ~105 | ▇▇▇▇▇▇▇▇▇▇ |
| GLM-5.3 Flash Free | ~45 | ▇▇▇▇▇ |
| Flint 40B Free | ~25 | ▇▇▇ |
| Claude Opus 4.6 Thinking | ~20 | ▇▇ |
| Shared session (build 006: DeepSeek + Gemini) | ~30 | ▇▇▇ |
| GPT-6-Luna | ~160 | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |

Total recorded: about 1525 minutes (about 25 h 25 min) across builds with duration readings, including the Codex UI's 2 h 39 min 28 s display for build 043; the OpenCode portion of build 043 has no time reading. Build 045 duration was not supplied and is excluded. Build 047's 24 h 15 min is wall-clock and is not added as active time; build 048 adds about 3 min; build 049 adds about 4 min. Build 050's about 29 h 30 min is wall-clock, includes an overnight token-limit pause, and is not added as active time.
(Totals were recomputed after the build-038 row was added and the earlier corrections applied; the build records remain the source of truth (the long-form ones are private; the public CHANGELOG.md entry repeats the time and usage).)

## 2026-12-22 — Mistral 5 Nano (Preview) (Vibe CLI) — session model change after build 086

Owner-supplied, from the Vibe CLI model picker: the GLM 5.3 Flash (Mistral Hosted)
session that built 086 exited with the reading "Total tokens used this session:
input=18,073,490 output=171,032 (total=18,244,522)" at effort max. On re-login the
GLM 5.3 Flash Free (Mistral Hosted) option was gone and the session continued as
Mistral Nano (Preview) at effort max. No build ran under the new model in this
session; this entry only records the change. The session's close reading,
supplied by the owner on 2026-12-22: "Total tokens used this session:
input=2,149,243 output=14,167 (total=2,163,410)", at effort max. No build ran
under this model, so no build delta exists; the figure is session-cumulative
for the post-086 record-keeping session and is not added to any total.

Correction and later reading (owner-supplied `status` paste, 2026-12-22): the
status panel displays the model exactly as "Mistral 5 Nano (Preview)" — the
earlier shorthand in this entry's heading is corrected to that exact display
name. Current planning-session reading: Steps 38; session prompt 115,322,022
including 110,826,368 cached; session completion 769,871; session total LLM
tokens 116,091,893; last turn 278,176 including 275,712 cached; cost $0.0000;
provider mistral; API base https://api.mistral.ai/v1; credential shown as
"CLI OIDC session". This is a planning session (multiplayer draft work), not a
build: no build delta exists, the figure is session-cumulative and dominated
by cached prompt tokens, no remaining-quota figure is visible, and nothing is
added to any total. Recorded verbatim, never estimated. The full reading is
also kept in `plans/multiplayer-draft6.md` section 8.

Session exit reading (owner-supplied Vibe CLI exit display, 2026-12-22, same
session): "Total tokens used this session: input=8,298,896 output=75,446
(total=8,374,342)". This exit meter counts different things from the Agent
Statistics panel figures above; the two are never added or converted. It is a
planning session, not a build: no build delta exists and nothing is added to
any total. Recorded verbatim, never estimated.

Latest owner-supplied readings (2026-12-22, session end):

- **Vibe plan: Free.** Usage bar shows **30% used**; **resets on 1 Jan 2027**;
  **pay-as-you-go OFF — Vibe Code pauses at 100%**. This is the visible cap and
  reset for planning future builds.
- `status` paste: Steps 21; session prompt 123,556,447 (118,422,656 cached);
  session completion 801,678; **session total LLM tokens 124,358,125**; last
  turn 328,588 (327,936 cached); cost $0.0000; model **Mistral 5 Nano
  (Preview)**; provider mistral; API base https://api.mistral.ai/v1;
  credential shown as "CLI OIDC session".
- An earlier `status` paste the same day showed Steps 38 and session total
  116,091,893 (completion 769,871). Both pastes are recorded verbatim; they
  differ and are **not reconciled** — no estimation.
- Exit display: "Total tokens used this session: input=6,816,543 output=24,895
  (total=6,841,438)" — a different meter from the Agent Statistics panel;
  never added or converted.
 The 086 ledger row keeps the model
that built it, GLM 5.3 Flash (Mistral Hosted), exactly as the tool showed it.

## 2026-11-07 — DeepSeek V4.1 Flash Free (OpenCode) — build 021

Source: Owner's words (verbatim)

Builds observed: `021-20261107`.

The owner's notes: after trying build 021, the owner said, verbatim:

> "I am quite happy with the settings button at the first initial page and the color matches the tone of the kantmicrogames"

This is a dated owner note about one build on one day, not a model-written summary.

## 2026-11-07 — Claude.ai Sonnet 5.5 Extra (Anthropic, chat) — prompt author, builds 017 to 021

Source: Owner's words (verbatim)

Builds observed: `017-20261103`, `018-20261104`, `019-20261106`, `020-20261106`, `021-20261107`.

The owner's notes: the owner said, verbatim:

> "I am happy with the way Claude Ai Sonnet 5.5 Extra has been providing the prompt to assist in the continued development."

The prompts for these five builds were written by Claude.ai Sonnet 5.5 Extra and pasted into the executing tools by the owner. This is a dated owner note, not a ranking.

---

## 2026-11-01 — DeepSeek V4.1 Flash Free (OpenCode)

Builds observed: `000-20261031`, `001-20261031`, `005-20261101`, `006-20261101`.

The owner's notes: the strongest results on this project so far. Pixel art was a
particular highlight — characters read clearly at 100×100, with distinct silhouettes,
expressive faces and a consistent cute style (the panda, Pip the lantern mouse, Boo the
nightcap ghost, the mallard family). Coding was also strong: the one-file structure stayed
readable, the module boundaries held, and the builds passed syntax, sprite-map and
headless smoke checks. The owner described the output as "amazing" for both art and code.

## 2026-11-01 — GLM-5.3 Flash Free (OpenCode)

Builds observed: `002-20261031`, `003-20261031`.

The owner's notes: at the time of this observation, a noticeably weaker fit for this
project. The one-file pivot and the first BOOPEEK module worked mechanically, but BOOPEEK
reused the PANDASNACK stage interface and mover instead of getting its own look, so it
needed a full art and gameplay rework in `005-20261101`. This is a snapshot of that date,
not a claim about later GLM versions.

## 2026-11-01 — Flint 40B Free (OpenCode)

Builds observed: `004-20261101`.

The owner's notes: at the time of this observation, also a weaker fit. DUCKLINE was added
as a working module but without its own 100×100 pixel art — it leaned on the shared
interface, so the pond and duck family had to be rebuilt in `005-20261101`. As above, this
records one dated experience and may not reflect future versions.

## 2026-11-01 — Gemini 3.8 Flash (Antigravity)

Builds observed: `006-20261101`, `007-20261101`.

The owner's notes: picked up cleanly from DeepSeek after token limits were reached.
Successfully cleaned up code, fixed the BooPeek lower floor traversal bug allowing Pip
to walk down through the translucent score panel to poke Boo, and refactored and reviewed
the README and CHANGELOG records cleanly. In Round 4 (`007-20261101`), delivered SPROUTUP
with cute pixel art, frozen BOOPEEK, and added live in-stage HUD score tracking to
PANDASNACK before refreezing it, strictly adhering to all architectural and documentation rules.

## 2026-11-01 — GPT-OSS 120B Medium (OpenAI, via Antigravity)

Builds observed: `008-20261101` (attempted, not completed).

The owner's notes: attempted for build 008 (documentation cleanup — adding links, MIT
license, and recording the `deploy/` folder move). The model deleted sections of the
README, CHANGELOG, and other files instead of following the existing templates and
guidance inside those files. The owner described the output as "really bad" for this task —
the model removed content rather than appending to or editing it as instructed. The attempt
was abandoned and the work was completed by a different model. This is a snapshot of one
session on 2026-11-01 and may not reflect later versions or different task types.

## 2026-11-01 — Claude Opus 4.6 Thinking (Anthropic, via Antigravity)

Builds observed: `008-20261101`.

The owner's notes: picked up from the failed GPT-OSS 120B attempt. Successfully completed
the documentation cleanup build: added GitHub and public-site links to all documentation
homes, documented the `deploy/` folder move for Cloudflare Workers, added the MIT license
header to `index.html`, added educational model links, and recorded the GPT-OSS attempt
factually. Followed all existing file templates, conventions and guidance without deleting
or restructuring existing content.

## 2026-11-01 — Qwen3.8-Flash (Qoder CLI)

Builds observed: `008-20261101` (completion pass).

The owner's notes: picked up after Claude Opus 4.6 Thinking halted mid-round with most of
the documentation cleanup done but uncommitted. This model audited every P-08 requirement
against the actual files, found the gaps (the project links claimed for `MODELS.md` were
never added; the model home-page links were missing from the CHANGELOG and the prompt copy;
`plans/micro-games-v2.md` had no project links) and completed them. Added the model's own
build record per the owner's standing request. Existing content was preserved throughout —
append and edit-in-place only, following each file's template.

## 2026-11-01 — Claude.ai Sonnet 5.5 Extra (Anthropic, chat) — prompt author

Builds observed: `009-20261101` (authored the P-09 prompt; did not edit the repository).

The owner's notes: this build's prompt was written by Claude.ai Sonnet 5.5 Extra and
pasted unaltered. It is unusually specific for this project: it states the editing
boundaries (frozen IIFEs, no contract changes, stage stays 100×100), fixes the three owner
decisions (zoom allowed, pads auto with overrides, whole-number scaling with a documented
fallback), lists thirteen measured baseline findings and seven ordered steps, and defines
the verification matrix, assertions, screenshots, deliverables and definition of done. In
practice this kept the work inside the shell and made the build auditable. Its only
mismatch was the build number — it says 008, but 008 had already been used — which was
handled as a documented deviation rather than by editing the prompt. This is a snapshot of
one prompt on one date.

## 2026-11-01 — Qwen3.8-Flash (Qoder CLI) — responsive shell build

Builds observed: `009-20261101` (full build; see also the completion pass entry above).

The owner's notes: implemented all seven steps of P-09 in the shared shell only. The four
game IIFEs were left byte-identical (proved by SHA-256 of the PART 5 region). Built a
Playwright matrix over 24 viewports × 4 games, inspected 120 screenshots, and fixed two
layout issues that the DOM metrics alone did not catch (the stage stayed small because its
measurement box was content-sized; the pads sat at the screen edges in landscape). The
resulting suite runs 1,409 assertions with zero failures, and the build added `CONTROLS.md`,
a test report, a real-device checklist and the build's records. Honest limits recorded in
the report: headless Chrome only, no physical device or other browser, and the token count
is unknown because the tool surfaced no telemetry.

## 2026-11-01 — Qwen3.8-Flash (Qoder CLI) — credit record for build 009

Builds observed: `009-20261101` (record addendum; no code change).

The owner's notes: this tool does not report token counts. Its session transcript carries a
`credits` value for every API request instead, so the record for build 009 was updated to
**19.7809 credits used** across 157 billable requests (2026-11-01, 16:14–16:40 WIB), summed
from that per-request telemetry. The unit is credits, not tokens, and is labelled as such
everywhere it appears (README, CHANGELOG, plan tool log and `P-09` prompt copy). By
coincidence, this is also the first build whose documentation pass audited the project name
and standardised it on **KANTMICROGAMES**. Credits are a snapshot of one billing meter on
one date, not a ranking of the model.

## 2026-11-01 — Qwen3.8-Flash (Qoder CLI) — Round 5, SLIMEHOP

Builds observed: `010-20261101` (full build).

The owner's notes: delivered Round 5 in one sitting. SLIMEHOP shipped as a fifth sealed
IIFE — a 3×3 lily-pad pond with one-hop movement, the WET → MOSS → BLOOM pad states, a
stomp with cooldown and snail stun, a snail that eats flowers, an in-stage pixel HUD and a
custom shelf preview. The art went through several screenshot-driven revisions: the slime
initially touched the pad above it, the moss and flower floated a pixel or two off the pad,
the title plate ghosted the pads behind it, and bloom sparkles landed on the slime's face —
all fixed after inspecting 6× crops rather than trusting the code. The model also renamed
the on-screen brand, save prefix and console tag to **KANTMICROGAMES** on the owner's
instruction (the page is fresh, so no migration was needed), kept the four frozen modules
byte-identical apart from their unused `saveKey` labels, proved that by diff, and recorded a
documented deviation from the backlog's floating-pad concept. Verification covered all five
games, four viewports and touch emulation in headless Chrome. Honest limits are recorded in
the changelog: no physical devices, no other browsers, and Qoder exposes credits but not
tokens. This is a snapshot of one build on one date.

## 2026-11-01 — Owner observation — SLIMEHOP (build 010) and the Round 6 brief

Builds observed: `010-20261101`, `011-20261101`.

The owner's notes: after playing SLIMEHOP, the owner asked for this assessment to be kept
for historical reference, verbatim:

> "This looks very very very good - thank you. Please note that i am impressed with the
> gameplay, pixel art, design of the SlimeHop game in one pass thanks to your model in a
> single session. Have this recorded for historical reference in the model file for
> documentation. Please proceed to freeze Sproutup and Slimehop. And please proceed with
> SNAILRACE for Round 6, and still following the same required concept for pixel art,
> simple and fun and quirky and colourful pixel art for the game design and shelf art
> work, and intended for the 100x100 play area with scoring and time as needed - dependent
> on your game design for this project. Please continue to document in detail for
> reference in readme file, prompt file, changelog file, and continue to test as needed
> within the rules of the intended design. Please also track the time taken, and the token
> or credit used as usual for records and record keeping."

The owner froze **SPROUTUP** and **SLIMEHOP** in the same message; both keep their content
numbers (`007-20261101`, `010-20261101`) and their IIFEs are byte-identical to build 010.
This is a dated owner note, not a model-written summary.

## 2026-11-01 — Qwen3.8-Flash (Qoder CLI) — Round 6, SNAILRACE

Builds observed: `011-20261101` (full build).

The owner's notes: delivered Round 6 in one sitting after the SLIMEHOP praise above.
SNAILRACE shipped as a sixth sealed IIFE: three garden snails race across a peach gingham
picnic blanket to a strawberry, with lettuce giving points and a boost, salt locking the
controls, a ZOOM action on a cooldown, two auto-running rivals and a 20 s clock. The art
went through several screenshot-driven revisions: the first 14×10 snail read as a shell
with a detached foot and floating eyes (redrawn as 16×10 with a head, neck and eyestalks),
the gingham and HUD plate were too heavy (softened cloth, plate alpha 0.9), a salt pile
crowded the finish ribbon (moved), and normalising diagonal speed made a straight race
unwinnable (per-axis full speed fixed it; "hold right + zoom" then won twice). The model
froze SPROUTUP and SLIMEHOP on request, kept all five frozen IIFEs byte-identical to build
010, and recorded the proof. Verification covered six games, four viewports, touch
emulation, a no-auto-movement test and balance runs in headless Chrome. Honest limits are
in the changelog: no physical devices, no other browsers, and Qoder exposes credits but not
tokens. This is a snapshot of one build on one date.

---

## 2026-11-02 — Owner observation — HUGPARADE (builds 014 and 015), Qwen3.8-Flash (Qoder CLI)

Source: Owner's words (verbatim, from prompt P-15)

Builds observed: `014-20261102`, `015-20261102`.

The owner's notes: the first HUGPARADE build is impressive work for Qwen and Qoder, but
it shipped with logic problems and needed correction before the next game. The owner's
words:

> "Finally, please record my observation that the first round HUGPARADE creation is
> amazing for the Qoder Qwen model, but has logic problems for the initial build, and
> needs correction."

The owner also described the problems in the same message (abridged, wording kept):

> "The path for the controlled character of the player is hard to maneuver in the game.
> Sometimes, it get stuck moving between the maze."

> "It is not made clear on what is the scoring about or what is the objective of the
> game."

> "I am not sure what is the one being kept track of - is it the hugs? Or the collection
> of the hearts? Or is the score?"

Build `014-20261102` created the game (maze, art, PEEK, shelf preview) and build
`015-20261102` corrected it: movement now runs on cell rails and cannot wedge, and the
score is hug points (1 plus one per heart held, maximum 4) stated on the title plate.
This is a dated owner note, not a model-written summary, and not a permanent verdict.

## 2026-11-03 — Qwen3.8-Flash (Qoder CLI) — build 017: shell UX, then credit exhaustion

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's feedback, the CHANGELOG
addendum and the Qoder exit report.

Builds observed: `017-20261103` (steps 0–6; the swap into the live files was not reached).

The owner's notes: this session did the shell work and then ran the Qoder trial out of
credits while repeating the verification matrix. What it delivered: shelf cards aligned by
a flex column with the best line pinned to the bottom; a corner MENU button and the M key
with a paused dialog (RESUME / RESTART · R / ⌂ SHELF, focus trap, ghost-click safety);
crisp+ stage scaling; PAD SIZE S/M/L; the CHANGELOG conventions, continuity block and
checklist additions; the MODELS “How this project is paid for” and “Usage meters
explained” sections; a 20-viewport matrix with screenshots; and the `017-20261103` entry.
What it did not reach: the swap into the live files, `tests/build-017-report.md`, the P-17
prompt copy and the final-session addendum. The live files were still build 016 when the
trial ended. The work itself was substantially complete and verified; the failure was
operational (the credits ran out), not a missing design.

The owner describes the session as stuck in continuous testing, with the matrix repeated
until the 300-credit trial was completely used up. The owner's wording is “tokens”; Qoder's
meter reports **credits**, not tokens, and the record keeps that distinction. The Qoder
exit report for the session: plan **300/300 credits used**, session **300.8933 credits**,
**398 tool calls**, wall **1 h 38 min 49 s** (agent active 1 h 13 min 18 s), code changes
**+1,041 / −104** lines. This is a dated snapshot of one session, not a permanent verdict
on the model, and later Qwen versions may behave differently.

## 2026-11-03 — Claude.ai Sonnet 5.5 Extra (Anthropic, chat) — P-17 prompt author

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's feedback and the saved
prompt.

Builds observed: `017-20261103` (authored the P-17 prompt; did not edit the repository).

The owner's notes: the structured prompt again did the heavy lifting for the build. It set
the boundaries (shell and docs only; all eight game IIFEs must stay hash-identical), listed
the owner decisions, measured baseline findings F1–F6, and gave seven ordered steps with
acceptance criteria. It supplied the exact text for the CHANGELOG conventions, the
continuity block, the MODELS payment and meter sections, the README sentence and the
roadmap, plus a 20-viewport verification matrix, a screenshot list, deliverables and a
definition of done. It told the model to work in `plans/archive/pre-017/work/`, keep
`PROGRESS.md` with DONE/NEXT lines, and swap into the live files in one step at the end —
which is exactly what made the hand-over possible when the credits ran out. The prompt is
saved verbatim in `prompts/P-17_shell-ux-and-process.txt` (private archive). This is a
snapshot of one prompt on one date.

## 2026-11-03 — DeepSeek V4.1 Flash Free (OpenCode) — build 017 hand-over

Source: Owner's words (verbatim) and a record of the completion pass.

Builds observed: `017-20261103` (completion pass after the Qoder trial ended).

The owner's words, verbatim: “my observation that you have saved me from a horrible
unfinished situation and that you have picked up and assisted me properly”.

What this pass did: read the CHANGELOG conventions and checklist, the 017 entry and
`plans/archive/pre-017/PROGRESS.md`; verified the work copies (all eight game IIFEs
hash-identical to build 016, `node --check` clean, docs 26/26); found and fixed one real
defect — the game title still truncated at 390–430 px because the compact top row only
applied below 380 px, so the breakpoint is now 440 px; re-ran a focused 20-viewport check
(1,184 checks, 0 fails) and retook the 12 screenshots; swapped the six work files into the
live files in one step; ran the post-swap checks (hashes, syntax, docs 26/26, live render
175 checks / 0 fails); wrote `tests/build-017-report.md` and
`prompts/P-17_shell-ux-and-process.txt`; added the final-session addendum and this MODELS
update. Qwen's part is the entry above: the shelf, MENU, crisp+ stage, PAD SIZE, the
conventions and the 20-viewport matrix; the missing part was the swap, report and prompt
copy.

Time and usage: about **25 min** wall-clock (2026-11-03, 19:05–19:30 WIB); **165,312
tokens processed** (116,561 input + 23,506 output + 25,245 reasoning); 11.82 M cached reads
not counted; 107 assistant turns, measured from the session's per-message token telemetry.
No credits were used (OpenCode free model). No git command was run; the suggested commands
in the report are suggestions only, now and always.

## 2026-11-03 — Owner observation — the viewport test matrix (from build 009)

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's request and the
CHANGELOG/test reports.

Builds observed: `009-20261101` (where the matrix started), `017-20261103` (latest full
use).

The owner's notes: the owner asked when the test matrix began and wants it kept as a
highlight of self-testing and validation, because it measurably helped the quality of the
implementation. It started with **build 009** (`009-20261101`, the responsive-shell
rebuild), from **prompt P-09**, authored by **Claude.ai Sonnet 5.5 Extra** and executed by
**Qwen3.8-Flash (Qoder CLI)**. That build checked **24 viewports from 280×653 to
3440×1440**, portrait and landscape, with **1,409 automated assertions (0 failures, 0
console errors)** and **120 screenshots inspected on contact sheets**. The matrix caught
two real layout faults that DOM numbers alone had missed — a stage sized from a
content-sized measurement box, and pads pushed to the screen edges in landscape — and both
were fixed before the build shipped. Later builds reused the same approach at different
depths (builds 010 and 011 checked four viewports; builds 014-016 checked desktop and
mobile), and **build 017** brought the full matrix back: a **20-viewport focused run
(1,184 checks, 0 failures)** plus a live post-swap check (175 checks) and 12 screenshots.
That pass found the game title still truncating at 390-430 px, which led to the 440 px
breakpoint fix. The owner's point is that this self-testing and validation is a quality
highlight of the project, not just paperwork: measure every size, look at the screenshots,
and fix what the numbers miss. This is a dated owner note, not a model-written summary.

## 2026-11-06 — DeepSeek V4.1 Flash Free (OpenCode) — builds 018 and 019

Source: Owner's words (verbatim)

Builds observed: `018-20261104`, `019-20261106`.

The owner's notes: after build 019, on an iPhone 16 Pro Max in Safari (portrait), the owner played all eight games and reported, verbatim:

> "Wow - it fixed it. I played all the games and there is no vibration in the image."

Build 018 had put the controls and top bar to the owner's design; build 019 removed a layout loop that made the stage vibrate on phones. This is a dated owner note about one device on one day, not a model-written summary.

## 2026-11-09 — Gemini 3.8 Flash (Medium) (Antigravity) and DeepSeek V4.1 Flash Free (OpenCode) — build 022

Source: Owner's words (verbatim)

Builds observed: `022-20261107`.

The owner's notes: after trying build 022, which Gemini 3.8 Flash (Medium) started in Antigravity and DeepSeek V4.1 Flash Free finished in OpenCode after both ran out of free-tier quota, the owner said, verbatim:

> "Sound works, and we will keep it this way for now pending a future refinement."

This is a dated owner note about one build, not a model-written summary.

## 2026-11-10 — DeepSeek V4.1 Flash Free (OpenCode) — build 023

Source: Owner's words (verbatim)

Builds observed: `023-20261109`.

The owner's notes: after build 023, which ran in a single OpenCode run at High effort, the owner said, verbatim:

> "Single run successfully done. Thankfully."

> "So far, it looks great on the phone."

This is a dated owner note about one build, not a model-written summary.


## 2026-11-14 — Claude.ai Sonnet 5.5 (Anthropic, chat) — effort lowered from Extra to High

Source: Owner's words (verbatim), recorded by DeepSeek V4.1 Flash Free from the owner's message

Builds observed: `028-20261114`.

The owner's notes: in the message that carried the build 028 prompt, the owner said, verbatim:

> "I see the message that I have used 77% of my weekly limit in the free tier, and I have set your effort to "High" now, and hopefully nothing critical is loss from your capabilities compared to "Extra" effort."

> "Please also note that in ledger/records for the MODELS file on the change in effort."

Prompts for builds 009 to 027 were written at Extra effort; the prompt for build 028 was the first written at High.

This is a dated owner note about one setting on one day, not a model-written summary.

## 2026-11-14 — Owner observation — Mistral Medium 3.5 High (Vibe CLI), PENGUINSLIDE

Source: Owner's words (verbatim)

Builds observed: `029-20261114`, `031-20261114`.

The owner reported after trying the page: “And Now I see how bad the game was created by Mistral - there is no penguin or ice block. In fact, there is no game so to speak.” Build 031 replaces the PENGUINSLIDE module with a visible penguin, block, river bridge puzzle, and timed goal. This note records the owner's feedback on that build, not a general model ranking.

## 2026-11-14 — Owner observation — PENGUINSLIDE art and play cleanup

Source: Owner's words (verbatim)

Builds observed: `032-20261114`.

The owner observed: “I would like your help for a pixel art clean up for a build that was started by Vibe CLI Mistral Ministral Model which was very ugly and did not look cartoonish or cute as expected. Even the gameplay was very limited. It took OpenAI Codex CLI running GPT-6-Luna at 'High' effort to clean up and fix the errors done by Ministral, and also fix the game to loan properly. That then exposed the poor art quality and now GPT-6-Luna token is exhausted.” Build 032 overhauls PENGUINSLIDE with expressive chibi Pip pixel art, responsive ice-sliding and STOP braking mechanics, water ripple and splash effects, and balanced puzzle crossing stages.

## 2026-11-15 — Owner observation — PENGUINSLIDE v5 dual rivers and large sprites

Source: Owner's words (verbatim)

Builds observed: `033-20261115`.

The owner observed: “Nice - I love the game that now has more capabilties in it. Are you able to revise the graphics and size of the sprites as well as make the game a bit more challenging with say two rivers always blocking Pip at all times? Right now I finish the game with 60 seconds remaining, because the river does not reach the edges. Which bring back to the sprite redesign : My thoughts is that wihtin the 100x100 canvas, the border can be minimized (since we know that the blocks and pip cannot get past), this will allow the individual 'gird'/'squares' to be slightly bigger for more pixels for pip and the fish and the ice block and additional animation for the movement of pip.” Build 033 expands cells to 12px on an 8x8 grid with 10x10 sprites and two impassable wall-to-wall rivers requiring two ice block bridges to reach the fish.

## 2026-11-15 — Owner observation — PENGUINSLIDE v6 fish island and layered sprites

Source: Owner's words (verbatim)

Builds observed: `034-20261115`.

The owner observed: “Okay - much better. That said, I am faced with a situation in which the penguin pip is stuck as it has pushed the ice block into a dead end, and has no way to continue without restarting. I guess that is the game play challenge. However, I would still like to improve the graphics : If you are able to increase the size of a sprites a bit more to perhaps overlap the grid, that way Pip will look bigger and more animated. In fact, if you can increase the fluidity of the animation of pip in moving, it would be great. The same applies to the ice block. I am not sure if it makes sense to 'reduce' the size of the grid square to increase the number of squares to allow some varibility? Perhaps the fish is on a frozen island on it's own, with a river around it... the trees can be bigger and the sprite can leak out of the grid, while the tree is animated from waving gently in the cold wind, and should pip slide and hit the tree, perhaps the tree has the animation of snow falling from the tree. Obviously the tree sprite is supposed to be at a higher 'level' to the sprite of Pip, becuase if pip slides behind the tree, pip is 'behind' the tree if that makes sense.” Build 034 delivers oversized layered sprites with depth-sorting, swaying pine trees shedding snow, shiver-impact ice blocks, an animated prize fish on an interior moat island, and ambient snowfall.

## 2026-11-15 — Owner observation — PENGUINSLIDE v7 pseudo-isometric view and Bluefin Tuna

Source: Owner's words (verbatim)

Builds observed: `035-20261115`.

The owner observed: “How would it look like for a 9x9 with the sprite in a pseudo isometric view from top down? Are you able to redo the sprites for Pip, the tree (with the top of the tree perhaps extending to the other grid to give it some form of massive heft) and also redo the stone boulder (to be massive) as well as the fish (perhaps change it to a tuna with a flapping tail and fin) - and increase the animation fluidity for all sprites. Also, for the river island, try to increase the water details if possible.” Build 035 delivers a pseudo-isometric 3/4 perspective on a 9x9 grid with center island (4, 4), massive 16x16 sprites, two-tile tall wind-swaying trees, and an animated flopping Bluefin Tuna.

## 2026-11-15 — Owner observation — PENGUINSLIDE v9 Seal Patrol first play

Source: Owner's words (verbatim)

Builds observed: `037-20261115`.

The owner observed: “Thank you so much. This is amazing - I feel much better now. The game is workable, and playable. For now it appears simple and easy to play for the 1 minute period. Future revision can be considered.” This is a first-play note on the Seal Patrol loop: workable and playable, currently gentle for a short session, and open to a later revision rather than a change now.

## 2026-11-16 — Owner note — build effort recorded at High

Source: Owner's words, recorded by DeepSeek V4.1 Flash Free (OpenCode)

Builds observed: `038-20261115`.

The owner confirmed that the prompt was written with DeepSeek V4.1 Flash Free in OpenCode CLI at High effort and that the build itself also ran at High effort. Builds 036 and 037 keep "effort not shown", because no reading was supplied for them; they are not retrofitted.

## 2026-11-21 — Owner note — Build 043 tool and model

Source: Owner's words (verbatim)

Builds observed: `043-20261121`.

The owner specified: “You are Codex CLI running GPT-6-Luna "High" effort.” The build therefore records GPT-6-Luna via OpenAI Codex CLI at High effort; the P-43 prompt author remains DeepSeek V4.1 Flash Free via OpenCode CLI at High effort.

## 2026-11-21 — Gemini 3.8 Flash (High) (Google Antigravity CLI) — Build 044 shelf About overlay

Source: Recorded by Gemini 3.8 Flash from the owner's feedback and prompt instructions

Builds observed: `044-20261121`.

The owner observed: “The topic is about adding an 'About' screen to the 'Shelf' of the project. I am very mindful of the space for the buttons, and to allow additional buttons in the future perhaps, so tapping the about button will open an overlay or window similar to the Settings and Badge button in the Shelf presently.” Build 044 delivers the shelf About overlay with a four-panel animated pixel-art comic depicting the classic Programmer vs Non-Programmer after one year of refining vs AI vibe coding meme, owner reflections on AI-assisted creation (strictly without contractions), an interactive shelf games catalog with mini preview thumbnails, a directory of AI models and tools with external links, and a collapsible MIT license viewer.

## 2026-11-21 — Owner observation — Gemini 3.8 Flash (Google Antigravity) and comic pixel art

Source: Owner's words (verbatim)

Builds observed: `044-20261121` and `045-20261121`.

The owner observed: “Google Antigravity Gemini 3.8 Flash at "high" effort is good at the coding portions for HTML5 related matters, but the pixel art efforts are not as detailed or as beautiful as those created by OpenCode CLI DeepSeek V4.1.” This records the owner's experience with these builds, not a general ranking.

## 2026-11-21 — Gemini 3.8 Flash (High) (Google Antigravity CLI) — Build 046 SIMONENUTS 12th microgame

Source: Recorded by Gemini 3.8 Flash from the owner's feedback and prompt instructions

Builds observed: .

The owner observed: “I want to create a new microgame to add to the list. In this case, it is based on an older HTML5 game created alternately named KANTDEEZNUTS or SIMONENUTSMASHER. The change in name was because it was originally intended as a game for my spouse, that started as a 'Nut' smasher joke, and ended up for my spouse. As a note, it was designed as a touch based game, in which the user uses their finger, or a mouse, to hammer incoming nuts. Now, in the new microgame, my thoughts now is to simplify the original prompt into the current 100x100 canvas, and create pixel art for the necessary elements (We are not going to make it too complicated) and just keep track of scoring for valuable nuts.” Build 046 delivers SIMONENUTS as the twelfth microgame with pure pixel art, top-down 3/4 pseudo-isometric perspective, four distinct nut types (acorns, 2-hit cracked walnuts, poison hazard nuts, and strawberry-pink heart love nuts), dynamic mallet movement and swing animation, and a shelf preview card.

## 2026-11-23 — Owner observation — About comic, visible acknowledgments and the breathing shelf

Source: Owner's words (verbatim)

Builds observed: `047-20261123`.

The owner observed: “In reply, I support your art direction - and use your Acknowledgment as recommended and show it without the expand and your thinking is very sound. And I agree on ther shelf breathing. Let us proceed to the next step.” After the build began, the owner added: “Okay - please proceed. Ensure all ledger are documented and the readme and model taken note of my comments.” Build 047 records that approval here, in README.md, in the CHANGELOG entry and in the private ledgers, and it keeps the acknowledgment visible rather than hidden behind an expand.

## 2026-11-24 — Owner observation — A warmer acknowledgment and "dream"

Source: Owner's words (verbatim)

Builds observed: `048-20261124`.

The owner observed: “For the reflection - I saw a word "ambition" - it does sound a bit harsh. are you able to remove it and replace with "dream"? Also, after thinking about it, for the Simone line in the acknowledgement, can we remove that line please? Due to the large number of people that has affected me and inspired me, I think the acknowlegdment should be a statement. Something like "This KANTMICROGAMES project would not have been possible without the inspiraton, and support of so many people from accross the world, and the experiences and sharings given to allow me to learn and grow with advancements in AI/LLM technology. A wholehearted thanks and love and appreciation to all!" Does that sound impersonal? Please do advise. Do not take action to edit yet. I want to hear your thoughts, before we do this minor amendment.”

After the advice, the owner chose the warmer general statement: “Let us do B) and keep the in-game dedications for Simone (since it is game specific). For all I know, I might add a game for Gilles and more. That aside, please proceed with the warmer tone, and fixes.”

Build 048 replaces the four-name list with that general statement and changes "ambition" to "dream". The in-game SIMONENUTS dedication stays.

## 2026-11-25 — Owner decision — build 049 Stage 1

Source: Owner's words (verbatim)

Builds observed: `049-20261125`.

The owner reviewed the governance audit and said: "Do a stage 1 first. Again, do NOT execute git. Then we can review and audit again."

Build 049 implements Stage 1: the stale game-count sweep, the finish-date rule and the README/MODELS truth-up. The owner will review and audit again before Stage 2.

## 2026-12-09 — DeepSeek V4.1 Flash Free (OpenCode) — Build 075 CUTWORMFUN v4

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's P-075 prompt and the session transcript.

Builds observed: `075-20261209` (build: CUTWORMFUN v4, the HUD, Wormy, hole, tool and finale pass).

The owner's notes: the HUD needed to explain itself, so use hearts for health and put the journey in plain words with the current field or map name. Wormy's pupils must stay inside the whites, including on the top-row holes, and his expression should follow the cursor: tongue out when the reticle is far, a worried O when it is close. The holes must differ between fields, perhaps randomised, not stay in fixed shared spots, and the hole-to-hole animation must show that he is really moving to a different hole. The grab tool should be an open hand with spread fingers, the scissors a proper diagonal pixel pair with slightly open blades and clear finger holes (bright yellow allowed), and the punch fist improved. The beach ending should animate moving clouds and rotating sun rays, use a bigger drink with citrus and straw, give Wormy proper sunglasses with no eyeball dot outside the face, and remove the unexplained green thing (the palm tree). The caught ending should show a long horizontal Wormy on a wooden trophy mount, a rectangular transparent IV bag with a red cross, bubbling fluid and a line, a metal stand partly off-frame, and an animated EKG screen with a pulsing line and a lead. Add a concise escaping warning with an exclamation mark, update the HTML hints under the canvas, and keep all text high-contrast and legible over varied terrain. Build 075 ships those notes as CUTWORMFUN v4; the twelve legacy games stay frozen and byte-identical.

## 2026-12-08 — DeepSeek V4.1 Flash Free (OpenCode) — Build 074 CUTWORMFUN v3

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's P-074 prompt and the session transcript.

Builds observed: `074-20261208` (build: CUTWORMFUN v3, the first native 200 x 200 art pass, one uniform strike, a smooth flee transition, a prominent weapon cursor and the first real five-second ending hold).

The owner's notes: the terrain change must be smooth, with a short pulsing warning that Wormy is about to bolt and then a blend or wipe into the new terrain, never a sudden new-map notice. Reduce the terrain wording to one elegant indicator and let the art and Wormy carry the transition. Reduce or remove the lower-left weapon explanation; the weapon art and a prominent cursor should carry the meaning. All three tools must have the same damage, the same cursor and the same area of effect, differing only in artwork and action animation: scissors cut, the grab hand grabs, the punch fist hammers down. The cursor must be prominent, readable on every terrain, show the current weapon and animate slightly. The ending holds for five seconds at both endings with gameplay input locked; ESC may leave after one second. The twelve legacy games stay frozen and byte-identical. Build 074 ships those notes on the 200 grid; CUTWORMFUN is revision v3 and the first game to declare 200 art.

## 2026-12-07 — DeepSeek V4.1 Flash Free (OpenCode) — Build 073 stage foundation

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's P-073 prompt and the session transcript.

Builds observed: `073-20261207` (build: the 200 x 200 stage foundation and the 5-second ending hold; shell only, no game module changed).

The owner's notes: The stage standard is now 200 x 200 logical pixels; the twelve legacy games keep their 100 x 100 art drawn at 2x so they look pixel-identical, and CUTWORMFUN v3 uses 200 x 200 art in build 074. The shell chooses the largest whole-device-pixel scale that yields a stage of at least about 240 CSS px and fills the room below that, with the 600 CSS px cap kept. The ending hold is 5 seconds for CUTWORMFUN v3 and every future revision; the twelve legacy games are grandfathered until revised. ESC may leave during the hold after a one-second grace, while gameplay input stays locked for the full five seconds. Build 073 is the foundation only: all thirteen module hashes stay identical and CUTWORMFUN stays v2 at 072. The owner's iPhone 16 Pro Max and a computer are the physical device gates; the 320 and 360 rows are static or browser-toolbar emulation only. The carry-forward notes for the CUTWORMFUN v3 art pass are recorded verbatim in the 073 buildlog and `plans/micro-games-v2.md`.

## 2026-12-07 — DeepSeek V4.1 Flash Free (OpenCode) — Build 072 CUTWORMFUN v2 art pass

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's art-direction handoff and the session transcript.

Builds observed: `072-20261206` (build: CUTWORMFUN v2, the art and feel pass, in one run with no separate design review).

The owner's notes: The owner asked for a bigger, cuter chibi worm with visible bandages; varied terrains with slight animation; a roughly three-second input-hidden terrain transition with a large terrain name and the patches left; richer storybook endings; in-stage health and progress with the shell chips kept; hole-to-hole travel; weapon icons sized like the target; and grab and punch hands that are obviously bare and flesh-toned. The owner chose the recommended proportions and the in-stage HUD, accepted storybook endings, and asked for one run to respect the free-tier limits. The build follows the standing rules: the model never runs git and hands back the owner commands, the playtest comes before the tag, and the Dropbox backup is the owner's. The session paused at the free-tier token limit on 2026-12-06 and resumed on 2026-12-07.

## 2026-12-06 — GLM 5.3 Flash (Mistral Hosted) (Vibe CLI) — Build 071 CUTWORMFUN

Source: Recorded by GLM 5.3 Flash from the owner's guardrail handoff and the session transcript.

Builds observed: `071-20261206` (build: CUTWORMFUN, the thirteenth game, executed from the audited prompt P-071).

The owner's notes: The build ran under the standing git-discipline rules — the model never executes git and hands back the exact owner commands, the playtest comes before the tag, and the Dropbox backup is the owner's. The stage gate consumed the signed 070 design review and the amended concept copy; the twelve frozen modules stayed byte-identical; the only waiver was `UNFREEZE SHELL guides`. Usage comes from the owner's Agent Statistics panel (the model cannot see the meter); the meter is cumulative across models, so no delta is computed.

## 2026-12-06 — DeepSeek V4.1 Flash Free (OpenCode) — Build 070 CUTWORMFUN readiness audit and signed design review

Source: Recorded by DeepSeek V4.1 Flash Free from the build 070 audit.

Builds observed: `070-20261206` (review only: audited P-071 and the CUTWORMFUN concept against D1-D20, signed the design review, and wrote the 070 records; no game or shell code changed).

The owner's notes: The audit exists so a different model and tool can sign the CUTWORMFUN design review before the 071 build. The reviewer is neither the intended 071 builder (GLM 5.3 Flash/Vibe CLI) nor Vibe CLI. The verdict is Approve with changes; every change is applied in the amended concept copy and in P-071, and the owner playtest stays a build 071 gate. Usage comes from the two `opencode stats --days 2 --json` readings.

## 2026-12-05 — GLM 5.3 Flash (Mistral Hosted) (Vibe CLI) — Build 069 CUTWORMFUN design and P-071

Source: Recorded by GLM 5.3 Flash from the owner's feedback and the session transcript.

Builds observed: `069-20261205` (prompt-only: design discussion, concept sheet, P-071).

The owner's notes: First ledger appearance of this model and tool pairing. The session reviewed the Nemotron-drafted CUTWORMFUN prompt (twenty defects), redesigned the game with the owner into "Wormy's great escape" (five hits, seven terrain flees, a shiver tell, a tuned tool trio, seven terrains, a beach finale), and wrote the P-071 build prompt from the template. Because this same pairing intends to build 071, the signed design review is deferred to the build 070 audit under the reviewer-independence rule in rules/templates/design-review.md. Usage readings come from the owner's Agent Statistics panel and are recorded in the ledger table above.

## 2026-12-10 — DeepSeek V4.1 Flash Free (OpenCode) — Build 076 CUTWORMFUN v5

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's 075 playtest notes and the session transcript.

Builds observed: `076-20261210` (build: CUTWORMFUN v5, the chase-loop and art revision after the owner played 075).

The owner's notes: The chase needed one clear rule set: seven fields, seven hits and seven mistakes, one swing per appearance, and a map change only after a hit; a miss or a timed-out dive ring should cost one heart and send Wormy to a far hole in the same field. The timing cue should be a visible shrinking gold ring, not the shiver, while his face may still react to the cursor cosmetically. Holes should be fixed, hand-placed and spread widely; after a mistake the next hole must be far from the old one and the cursor. The travel must be honest: route, bump and destination ring point to the exact hole he rises from, and he stays there for the next swing. The score stays hits times 100 minus misses times 20 minus flees times 30, floored at zero, maximum 700. The HUD should show seven hearts as the mistakes left, the field name and the journey words down to one field. A hit should show `GOT HIM! / HE BOLTS TO THE / NEXT FIELD!`. The scissors needed proper diagonal mirrored blades with gold loops and a rivet, and both hands pale peach skin without a glove or cuff. The escape ending should flash `WORMY ESCAPED!` with a slimmer bubbling drink, and the catch ending should read `WORMY CAUGHT! / ALIVE AND PATCHED` with a left-facing side-profile Wormy resting on the trophy mount while keeping the IV bag, bubbles, tube, stand and animated EKG. The HTML message line and the how-to card should match the new loop. Build 076 ships those notes as CUTWORMFUN v5; the twelve legacy games stay frozen and byte-identical.

## 2026-12-13 — DeepSeek V4.1 Flash Free (OpenCode) — Build 077 CUTWORMFUN v6

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's 076 playtest notes and the session transcript.

Builds observed: `077-20261213` (build: CUTWORMFUN v6, the runaway-chase redesign and shared-endings art pass).

The owner's notes: after playing 076, the chase felt arbitrary rather than urgent. Make one field one round: Wormy peeks and ducks, actively moves, and the round's ring is the clock. Every round should end with a bolt, whether by a hit or by a timeout. Seven hits catch him and seven slips free him, with slides counted as mistakes. The fields should cycle one to seven and back, so a winning run visits every terrain. The HUD keeps seven hearts, the field name and the slips-to-the-beach words from seven down to one. Both endings should share one announcement banner and one stats card, with the same title size on both endings, a wider title font, no faux text shadows and standardised stats. The escape copy is `WORMY ESCAPED! / FREE IN THE SUN` and the HTML line says wormy is free and enjoying the sun on the beach; the catch copy is `WORMY CAUGHT! / ALIVE AND ON DISPLAY` and the HTML line says wormy is alive and mounted on the trophy rack. The caught Wormy should face the player: a front-facing head at the left of the horizontal body with open idle-glancing eyes, a flat closed mouth and a slow blink. Keep the EKG, IV bag, bubbles, tube, stand and drink animations. Build 077 ships those notes as CUTWORMFUN v6; the twelve legacy games stay frozen and byte-identical.

## 2026-12-15 — DeepSeek V4.1 Flash Free (OpenCode) — Build 078 CUTWORMFUN v7

Source: Recorded by DeepSeek V4.1 Flash Free from the owner's 077 playtest notes and the session transcript.

Builds observed: `078-20261215` (build: CUTWORMFUN v7, the 5-3-5 chase, the three-field ladder and Glowcap Grove).

The owner's notes: after playing 077, the owner asked for this loop and sequence. Five clean hits should catch Wormy, five slips should let him escape, and the run should cross three fields rather than seven. The hit split is 2 + 2 + 1, so only the second and fourth bandages change the map, from Garden to Flowerbed and then to Glowcap Grove; the fifth catches him. A miss or an expired ring should be one slip that keeps the field: he dodges to another hole and the next surfacing gets a fresh gold ring, with a small `MISS! / HE DODGED!` or `TOO SLOW! / HE DODGED!` flash and no big bolt plate. The ring is per surfacing, not a field clock, and the first hit in a field should tighten the next appearance by 0.10 s of ring and 0.05 s of hold. The owner found the stone `THE GATE` field dull and said worms cannot come out of stone, so the third field became Glowcap Grove: something colourful, cute, quirky and beautiful, with giant coral-and-cream mushrooms, mossy dark soil, mint fireflies and a sleepy snail as backdrop, all five holes soft soil, and gold reserved for the ring and HUD. The HUD is two rows in the same 30 px band: five bandage pips grouped 2 / 2 / 1 at the left, five shell tracks at the right, and the field name centred on row two, with no hearts and no duplicate slip count. The score keeps a 700 ceiling: 100 per hit, 200 catch bonus, -20 per miss, -30 per timeout, a perfect catch at 700. Both endings, the shared banner, the cream stats card, the caught head, the IV/EKG, the beach and the five-second hold stay. The owner corrected the card wording to `5 SLIPS AND HE ESCAPES`, because he is escaping rather than being set free. Build 078 ships those notes as CUTWORMFUN v7; the twelve legacy games stay frozen and byte-identical.

## 2026-12-16 — DeepSeek V4.1 Flash 1214 Free (OpenCode) — Build 079 CUTWORMFUN v8

Source: Recorded by DeepSeek V4.1 Flash 1214 Free from the owner's 078 playtest notes and the session transcript.

Builds observed: `079-20261216` (build: CUTWORMFUN v8, the timing, HUD, shelf-copy and guide polish pass).

Model-name note: the owner's tool showed this model as **DeepSeek V4.1 Flash Free** through build 078. From this build the display name is **DeepSeek V4.1 Flash 1214 Free**; the provider ID is still `deepseek-v4.1-flash-free` and the effort is still High. Both names are recorded honestly: older rows and entries keep the older name as written, and this dated note is the change.

The owner's notes: after playing 078, the owner liked the new map and said the HUD made sense, but was confused about what the blue circle represented, and found it still easy to move the cursor and hit Wormy before he bolted. The polish request was small on purpose: make the timing brisker without redesigning the chase, make the HUD slip mark read as a mistake, and make the shelf text fun and punchy with the guide updated to match. Build 079 answers with shorter rings and holds in every field (Garden 2.40 s / 0.95 s, Flowerbed 2.10 s / 0.85 s, Glowcap Grove 1.75 s / 0.70 s), the same exact duck from derived gaps, a stronger first-hit tightening of 0.15 s of ring and 0.08 s of hold, and a coral cross in each HUD slip socket in place of the sea-blue shell. The card now reads `Wormy is on the run! Strike while the gold ring is open: five bonks put him on the trophy wall, five slips and he is sipping a drink on the beach.`, the tagline is `whack the worm before he bolts!`, and the guide is rewritten in 116 words. The owner named HESHETHEYIT as the next build's subject (a 200 x 200, 1 px art pass); 079 does not touch it, and the twelve legacy games stay byte-identical.

<!-- NEW ENTRIES ABOVE THIS LINE. Never edit existing entries. -->

*Template for a new entry:*

```
## YYYY-MM-DD — <full model name> (<tool>)

Builds observed: `<build-id>`, ...

The owner's notes: ...
```

*Template v2 (from build 012) — adds the Source line:*

```
## YYYY-MM-DD — <full model name> (<tool>) — <build ID and/or short title>

Source: <Owner's words (verbatim) | Recorded by <model> from the owner's feedback>

Builds observed: `<build-id>`, ...

The owner's notes: ...
```
