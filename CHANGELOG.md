# KANTMICROGAMES — Changelog

A short record of every build, newest first. Each entry gives the build ID, the prompt, the model and tool, and what changed. Time and usage for every build are in the Usage ledger in MODELS.md. The long-form build records are kept in the author's private archive.

- **Build IDs are `NNN-YYYYMMDD`:** a zero-padded build number, then the date. A game's version number is the build where its content last changed.
- **The project name is `KANTMICROGAMES`.** Entries up to build 009 used older singular spellings; they are historical records and are not rewritten.
- **Corrections are dated, not silent.** A wrong past record is corrected by a dated line that names the build that corrected it.
- **Corrected in build 028:** 13 lines in entries 000 to 018 were cut off mid-sentence when this record was made in build 027; they were restored in full from the private record. (The build 028 prompt expected 15: entries 001 and 000 were named too, but their lines were already whole, so nothing there needed changing.)
- **Corrected 2026-11-26:** the build-049 post-review snapshot was briefly committed and tagged as build-050; its build identity is 049-20261125. Build 050 is the checker-hardening build. No game or shell behaviour changed.
- **Corrected 2026-12-01:** the 053 entry's card measurement for HUGPARADE and CATNAPCATCH said 4 lines / 22 characters; the measured longest instruction lines are 15 and 20 characters. The 053 entry is left as written; build 054 carries the corrected numbers in the design sheets and the queue.
- **Corrected 2026-12-01:** the 054 entry and the 054 plan ledger said the profile "classes every game as micro, long, local or online". Format is one field (`micro` or `long`); save, online and players are separate fields. The entries are left as written; build 055 states the two-field reading in `plans/micro-games-v2.md` and `rules/10-GAME-CLASSES.md`.
- **Corrected 2026-12-09:** the 074 manifest's long-record table carried an interim 115-line hash for `plans/buildlog/074-20261208.md`; build 075 records the final 120-line hash. The 074 buildlog itself is unchanged.
- **Corrected 2026-12-02:** the 054 and 055 entries first said the session exposed no token meter. The OpenCode session does keep per-message token counts; build 055 now records the measured build window. The 054 row is left as written and its reading is not reconstructed.

- **Corrected 2026-12-23:** the 086 entry's Time and usage line said the owner's final reading was pending; the reading is recorded in `MODELS.md` and `plans/buildlog/086-20261222.md`: "Total tokens used this session: input=18,073,490 output=171,032 (total=18,244,522)". The 086 entry is left as written.
- **Corrected 2026-12-23:** the 088 entry's Time and usage line said the usage was not recorded; the owner's final reading at 20:11 +0800 is recorded in `MODELS.md` and `plans/buildlog/088-20261223.md`: "Total tokens used this session: input=20,424,597 output=168,873 (total=20,593,470)" (Agent Statistics: 74 steps, session total 146,630,598 LLM tokens, cost $0.0000, Free plan 34% used). The 088 entry is left as written; the figure is a session-cumulative end snapshot and is not added to any total.
<!-- NEW ENTRIES: paste the newest short entry on the line below this comment, above the previous newest. Never edit older entries except to add a dated correction line in the header. -->
## 096-20270102 — 2027-01-02 (planning-safe manifest and drift tooling)
Built from prompt: P-096 (`prompts/P-096_planning-safe-manifest.txt`), owner-approved 2027-01-02: "Okay - I approve - please proceed, and please be careful, and flag any gaps as needed : Fingers crossed no problems will occur."
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort not displayed
What changed: shell/tooling only: added the committed standard-library helper `tests/manifest-sections.py` as the single source of truth for the explicit classifier (unknown paths default pinned), tracked-file coverage, section 1/11 row generation, validation, report-only drift and classifier self-test. `manifest` now requires section 11 after section 10 and exact tracked-file coverage across sections 1 and 11 for newest manifests from build 096, with planning rows recorded-not-enforced. `verify.py --drift` reports planning drift as informational and pinned drift for review and always exits 0; normal and `--full` runs print a non-failing NOTE for each unfinished build. The fault suite copies every tracked file, repins only pinned rows through the shared helper, and adds planning/manifest faults and controls. Updated the manifest template, prompt-template parallel-planning clause, conventions, build workflow and checker rule. No game module, pinned shell region, guide, planning file or AGENTS.md change; history manifests 025-095 are untouched.
Games changed: none. All fourteen modules are byte-identical to build 095.
Checked: 48 rule checks, both inline scripts and 228 fault cases (0 unexpected) PASS on the work mirror (`SUMMARY: all runnable checks PASS`); helper self-test PASS; readable counts zero on the new helper, `verify.py` and the new/changed helper functions, with pre-existing legacy exceptions noted in the report; all fourteen module hashes match `plans/game-versions.txt`; `plans/shell-versions.txt` and every pinned region hash byte-identical; deploy differs only in the header Current block and APP.fileVersion; manifest 096 covers every tracked file exactly once in sections 1 and 11; AGENTS.md unchanged at 130 lines; live full verification is run after the one-step swap and recorded in the report.
Not checked: a physical phone or a computer; the live Cloudflare page; the owner manual playtest is not applicable because no game or shell behaviour changed.
Time and usage: 2027-01-02; about 42 min (16:17–16:59 +0800; STEP 0 reading at 16:17, close reading at 16:59); 117 steps, 610,631 input + 68,771 output + 85,060 reasoning tokens (764,462 processed); 11,662,336 cache reads not counted as input; 215 tool calls; cost $0. Measured build window from `opencode stats --days 2 --json`, both readings in the same two-day window (from 2027-01-01 00:00 +0800); the one-step swap, live checks and record writing came after the close reading and are not counted.
## 095-20270101 — 2027-01-01 (PADDLEPALS v8: light-pink axolotl with neon-pink frills, contact shadows and wall-plant sway)
Built from prompt: P-095 (`prompts/P-095_paddlepals-v8-axolotl-shadows-sway.txt`), owner-approved 2026-12-31 with `UNFREEZE PADDLEPALS` and `UNFREEZE SHELL guides`
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort not displayed
What changed: PADDLEPALS v8 only under the owner unfreeze, plus the regenerated shelf guides for the one guide word: the CPU opponent is now a light-pink axolotl (body `#FFC2D8`, highlight `#FFE6F0`/`#FFE1EF`, shade `#E893B4`) with three feathery neon-pink frills per side (`#FF3D9E`, `#FFB3E3`, `#B8146E`) inside the same 36 x 12 and 64 x 12 maps and a wide friendly smile, with all opponent words, palette keys, card, select, ending, shelf preview, guide and current docs updated; a restrained 1-2 row faux contact shadow under each pal (per-map colour, alpha 0.42/0.24, inset 4/8 px) and a 1-row berry shadow (alpha 0.30), mirrored in the card, select, ending and shelf previews; gentle wall-plant sway (reed, cattail, grass, clover, flower on the left/right walls; base pinned; upper rows lean at most 1 px on a 4.2 s period with per-plant phase; NIGHT glow heads follow; stones, shells, mushrooms, pumpkins, acorns, leaf piles and hills still; reduced motion zero offset; shelf preview static). Gameplay, physics, AI, scoring, timers, the six sound cues, maps' geometry, anchors, achievements and the frog are unchanged; the thirteen other modules are byte-identical and only the `guides` shell pin was repinned.
Games changed: PADDLEPALS v8 (095-20270101, `05a67df0fbf1f3d5`).
Checked: 48 rule checks, both inline scripts and 218 fault cases (0 unexpected) PASS on the work mirror (`SUMMARY: all runnable checks PASS`); readable counts zero on the PADDLEPALS and guides-block ranges; all fourteen module hashes match `plans/game-versions.txt` with the thirteen other modules byte-identical; only the `guides` shell pin changed and the other 14 files in `plans/guides` are byte-identical; `AGENTS.md` 130 lines; targeted headless Chrome checks passed on the mirror (card, SELECT, PLAY on all three maps, ending, shelf preview; axolotl, shadows and sway; reduced motion zero offset; no runtime exceptions, only the local test server's missing favicon 404); PASS again on the live tree after the one-step swap (`python3 tests/verify.py --full`: `SUMMARY: all runnable checks PASS`; 48 checks, both inline scripts, 218 fault cases, 0 unexpected).
Not checked: the owner manual playtest after the swap; a physical phone or a computer; the live Cloudflare page (headless Chrome only; targeted checks, not the full contract browser matrix).
Time and usage: not recorded as a build delta - session-spanning (started 2026-12-31 17:20 +0800, halted on the free-tier token limit overnight, resumed 2027-01-01); the two-day `opencode stats --days 2 --json` windows differ, so both readings are in `MODELS.md` and neither is added to any total.
## 094-20261230 — 2026-12-30 (PADDLEPALS v7: vibrant art refresh, ending replay to SELECT with fresh defaults, and the first game achievement plug-in)
Built from prompt: P-094 (`prompts/P-094_paddlepals-v7-art-achievements.txt`), owner-approved 2026-12-29 with `UNFREEZE PADDLEPALS` and `UNFREEZE SHELL achievements-engine`
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort not displayed
What changed: PADDLEPALS v7 only, plus one approved criterion inside the pinned `achievements-engine`: a vibrant cute one-pixel art refresh (dressed banks and walls, POND/NIGHT/AUTUMN scenes, polished pals and berry, HUD trim, persistent ending frame, illustrated SELECT chips, decorated how-to card, richer 200 x 96 POND preview); after the hold and release guard the ending shows `TAP TO CHOOSE AGAIN`, and action/tap/any key/direction clears to SELECT with fresh defaults MEDIUM + POND and "choose difficulty and map" (no direct rematch; R card, ESC shelf, fresh launch card unchanged); first game plug-in: four active solo event achievements EASY_WIN, MEDIUM_WIN, HARD_WIN and POND_MASTER (`event_count_3`; 12 active, `BADGES 0/12`), three literal win-only reports in `finishMatch` before score/state/`holdEnding` with a per-match serial; new `paddlepals` check (48 checks), fault suite, shell/game pins, rules, design sheet/review addendum, contract note, docs and records. Gameplay, physics, AI, scoring, timers and the six cues are unchanged; the thirteen other modules and all guides are byte-identical.
Games changed: PADDLEPALS v7 (094-20261230, `2795a454065fec7c`).
Checked: 48 rule checks, both inline scripts and 199 fault cases (0 unexpected) PASS on the work mirror and again on the live tree after the one-step swap (`python3 tests/verify.py --full`); readable counts zero on the PADDLEPALS and achievements-engine ranges; all fourteen module hashes match `plans/game-versions.txt` and the thirteen other modules are byte-identical; only the `achievements-engine` shell pin changed; AGENTS.md 129 lines; guides byte-identical; headless Chrome checks of the card, SELECT, play on all three maps, win/loss ending hold and replay-to-SELECT flow, reduced-motion stills and preview passed on the work copy (0 console errors).
Not checked: the owner manual playtest after the swap; a physical phone or a computer; the live Cloudflare page (headless Chrome only, and the runtime achievement browser matrix was not run beyond the targeted store/criteria node controls).
Time and usage: not recorded as a build delta - session-spanning (started 2026-12-29 22:47 +0800, halted on the free-tier token limit overnight, resumed 2026-12-30); the two-day `opencode stats --days 2 --json` windows differ, so both readings are in `MODELS.md` and neither is added to any total.
## 093-20261228 — 2026-12-28 (achievements registry engine: shell-owned store, core catalog, grouped dialog, recovery and checks)
Built from prompt: P-093 (owner-approved 2026-12-27; shell unfreezes `shelf` and `screens`, plus approval for the new `achievements-engine` pin)
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort not displayed
What changed: shell only: the earlier shelf achievement prototype is replaced cleanly by a pinned registry engine with a device-local versioned store, checksum, backup copy, quarantined damaged copy, session outbox, recovery and a verified status; eight fresh core achievements plus one empty slot for each of the fourteen games; fresh pixel icons; the BADGES dialog grouped CORE first then by game, with active counts and locked rules in plain words; queued new-achievement notes; plain recovered, not-saved and damaged notices; verified RESET MY DATA over every achievement key. No migration, alias or old-key access; no game plug-in, game content, guide or profile changed.
Games changed: none. All fourteen modules are byte-identical to build 092.
Checked: 47 rule checks, both inline scripts and 180 fault cases (0 unexpected) PASS on the work mirror ("SUMMARY: all runnable checks PASS"); the same full run is repeated on the live tree after the one-step swap; all fourteen module hashes match their recorded versions; the new engine and catalog/UI readable ranges have zero findings; no BOM or CRLF.
Not checked: the runtime browser matrix (not run: no headless browser available); the owner manual playtest after the swap; a physical phone or a computer; the live Cloudflare page.
Time and usage: not recorded as a build delta - time only; the build spanned 2026-12-27 and 2026-12-28 and the two-day stats windows differ, so both visible readings are in `MODELS.md` and neither is added to any total.
## 092-20261226 — 2026-12-26 (short/long length rules: short replaces micro, active-play limits, mandatory save above 5 minutes)
Built from prompt: P-092 (`prompts/P-092_short-long-length-rules.txt`); prompt author DeepSeek V4.1 Flash 1214 Free (OpenCode), effort not displayed; approved by the owner 2026-12-26
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort not displayed
What changed: rulebook and records only: the default class is renamed from `micro` to `short`; both class ceilings now count active play only (the how-to or resume card, pauses and the five-second ending hold are excluded); short is up to 300 s (5 min) of active play and saves nothing, long has a declared target of at most 15 min, an explicit ending and one device-local save; a save is mandatory above 5 minutes of active play; a declared target must fit its class. Updated `rules/10-GAME-CLASSES.md`, the rule mirrors and glossary, the four pipeline templates, profiles and design sheets, the public guide, the planning drafts, the checker and the fault suite; replaced wording is kept only behind dated `[retired build 092: ...]` markers. No game, shell, guide or UI change.
Games changed: none. All fourteen modules are byte-identical to build 091.
Checked: 45 rule checks, both inline scripts and 155 fault cases (0 unexpected) PASS on the work mirror and again on the live tree after the one-step swap (`python3 tests/verify.py --full`: "SUMMARY: all runnable checks PASS"); all fourteen module hashes match `plans/game-versions.txt`; AGENTS.md exactly 130 lines; every shell pin and `plans/guides/` file byte-identical to STEP 0.
Not checked: the owner playtest of the wording; a physical phone or a computer; the live Cloudflare page.
Time and usage: about 24 min (23:12–23:36 +0800; STEP 0 start reading at 23:12, close reading at 23:36); measured build window from `opencode stats --days 2 --json`, both readings in the same two-day window: 105 steps, 411,825 input + 42,938 output + 40,445 reasoning tokens (495,208 processed); 9,217,280 cache reads not counted as input; 190 tool calls; cost $0
## 091-20261225 — 2026-12-25 (PADDLEPALS v6: animation, HUD, both-side EXPAND and persistent ending)

Built from prompt: P-091 (`prompts/P-091_paddlepals-v6-art.txt`); prompt author DeepSeek V4.1 Flash 1214 Free (OpenCode), effort not displayed; approved by the owner 2026-12-24 with "I hearby give approval = UNFREEZE PADDLEPALS."
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort not displayed
What changed: PADDLEPALS v6 only, under the owner's unfreeze: livelier default animation (breathing, blinking, leaning, squash-and-stretch, moving shimmer, ripples, fish shadows, bubbles and richer decor); real animated non-colliding decor on all three maps (POND dragonfly, lilies and blossoms; NIGHT moon and star reflections, fireflies and quiet reeds; AUTUMN tumbling leaves, warm glints and cattails); both pals share independent EXPAND state, and the CPU newt now uses EXPAND conservatively when base coverage plus reachable slide cannot meet the berry but widened coverage can; either expanded pal gains a gold glow that fades and gently quickens before ending at the shrink; both HUDs show four cherry-like score tokens per side and larger framed side-tinted EXPAND meters; reduced motion stops decorative loops and keeps steady outlines, meters and prompts; the select screen gains a determined open-eyed HARD preview; fresh starts and returns to the card restore MEDIUM and POND; and one persistent ending scene keeps the framed art, outcome, SCORE, points and breakdown through the hold, then shows a blinking replay prompt in the same frame, retiring the separate results card. Gameplay, physics, timing, scoring, the six sound cues, the 17-member contract and the thirteen other frozen modules are unchanged; multiplayer remains out of scope. The approved D7a, D10 and D16 rulebook clarifications and the D10 review-template row are recorded; no guide or shell pin changed.
Games changed: PADDLEPALS v6 (091-20261225, `89ddc50dd551e2ff`).
Checked: 45 rule checks, both inline scripts and 139 fault cases (0 unexpected) PASS on the work mirror and again on the live tree after the one-step swap (`python3 tests/verify.py --full`: "SUMMARY: all runnable checks PASS"); readable counts zero over the whole PADDLEPALS module; `node --check` clean on both inline scripts; all fourteen module hashes match `plans/game-versions.txt` and the thirteen other modules are byte-identical; AGENTS.md exactly 130 lines; all shell pins and `plans/guides/PADDLEPALS.md` byte-identical; headless Chrome on the work mirror at seven viewports (14 games, 15 cards, stable 200 x 200 stage, 0 overflow, 0 console errors, 0 external requests), plus a 390 x 844 PADDLEPALS flow check (default CARD/SELECT/PLAY/EXPAND animate; reduced-motion SELECT static; 0 errors) and an ending check (hold about 6 s, replay keeps HARD/NIGHT, R returns to the card with MEDIUM/POND; 0 errors).
Not checked: the owner playtest; a physical phone or a computer; the live Cloudflare page (headless Chrome only).
Time and usage: not recorded - time only (no usage meter reading was visible to this tool; no duration or token delta is claimed).
## 090-20261223 — 2026-12-23 (PADDLEPALS v5: visible selection revision)

Built from prompt: P-090 (`prompts/P-090_paddlepals-v5.txt`); prompt author Loh Yap Kant (owner authorization 2026-12-23 with UNFREEZE PADDLEPALS and UNFREEZE SHELL guides)
Tool and model: **Mistral 5 Nano (Preview)** (Vibe CLI); effort max
What changed: PADDLEPALS v5 only, under the owner's unfreeze: the select screen now keeps the full pond visible instead of dimming it behind a large card, uses small highlighted difficulty and map chips, and reuses the newt's pixel-art expressions to preview EASY, MEDIUM and HARD. Map changes still recolor the pond immediately; left/right difficulty, up/down map, defaults, gameplay, scoring and the six sound cues are unchanged. The guide is updated and the generated guides block is regenerated under the UNFREEZE SHELL guides waiver; the thirteen other modules stay byte-identical. Multiplayer remains out of scope.
Games changed: PADDLEPALS v5 (090-20261223, `d02cb9cb4bac03a5`).
Checked: 45 rule checks, both inline scripts and 139 fault cases (0 unexpected) PASS on the refreshed work mirror and again on the live tree after the one-step swap (`verify.py --full`: "SUMMARY: all runnable checks PASS"); readable counts zero over the whole PADDLEPALS module; `node --check` clean on both inline scripts; all fourteen module hashes match `plans/game-versions.txt` and the thirteen other modules are byte-identical; AGENTS.md exactly 130 lines; the guides check passes with only the guides pin repinned.
Not checked: the owner playtest; a physical phone or a computer; the live Cloudflare page; headless-browser checks are `not run` (no Chrome/Chromium executable was found).
Time and usage: about 39 min (22:46–23:25 +0800, owner-supplied finish; back-to-back after build 089). Owner-supplied final Vibe CLI reading: 88 steps; session prompt 196,147,261 (188,418,560 cached); session completion 1,182,189; session total LLM 197,329,450; last turn 301,662 (298,496 cached); cost $0.0000; Free plan 43% used. Exit display: "Total tokens used this session: input=50,493,752 output=205,100 (total=50,698,852)". Both are session-cumulative snapshots, not a build delta; no start usage reading, so no token delta is claimed; cache reads are separate and not counted.
## 089-20261223 — 2026-12-23 (PADDLEPALS v4: difficulty modes, three maps, first to four, ending score details and a hand-drawn art pass)

Built from prompt: P-089 (`prompts/P-089_paddlepals-v4.txt`); prompt author Loh Yap Kant (owner decisions 2026-12-23, drafted by Mistral 5 Nano (Preview) Vibe CLI at max effort and approved by the owner 2026-12-23 with UNFREEZE PADDLEPALS and UNFREEZE SHELL guides)
Tool and model: **Mistral 5 Nano (Preview)** (Vibe CLI); effort max
What changed: PADDLEPALS v4 only, under the owner's unfreeze: a new select screen before each match chooses the CPU difficulty (EASY, MEDIUM or HARD, default MEDIUM; left and right) and the map (POND, NIGHT or AUTUMN, default POND; up and down; palette variants with identical physics); the match is now first to four points with a 600 maximum score; the ending popup keeps the art and gains a score-breakdown line during the five-second hold; and the pals, berry and pond get a hand-drawn pixel-art pass (frog normal and EXPAND-wide maps, a newt map with back spots, a characterful berry and richer decor). Movement in play stays left and right only; up and down selects the map. Geometry, EXPAND tuning, scoring weights and the six sound cues are otherwise unchanged; multiplayer stays out of scope. The generated guides block is regenerated under the UNFREEZE SHELL guides waiver; the thirteen other modules stay byte-identical.
Games changed: PADDLEPALS v4 (089-20261223, `2d661e3b0438fcfe`).
Checked: 45 rule checks, both inline scripts and 139 fault cases (0 unexpected) PASS on the refreshed work mirror (`verify.py --full`: "SUMMARY: all runnable checks PASS"); readable counts zero over the whole PADDLEPALS module; `node --check` clean on both inline scripts; all fourteen module hashes match `plans/game-versions.txt` and the thirteen other modules are byte-identical; AGENTS.md exactly 130 lines; the guides check passes with only the guides pin repinned. The same full verify passes on the live tree after the one-step swap (`SUMMARY: all runnable checks PASS`, 139 fault cases, 0 unexpected).
Not checked: the owner playtest; a physical phone or a computer; the live Cloudflare page; headless-browser checks are `not run` (the build-088 headless attempts failed in this environment).
Time and usage: not recorded - time only (the Vibe CLI usage display is not visible to this tool; no duration or token delta is claimed).
## 088-20261223 — 2026-12-23 (PADDLEPALS v3: the EXPAND label and the art package)

Built from prompt: P-088 (`prompts/P-088_paddlepals-v3-expand-art.txt`); prompt author Loh Yap Kant (owner instruction 2026-12-23, drafted by Mistral 5 Nano (Preview) Vibe CLI at max effort and approved by the owner 2026-12-23)
Tool and model: **Mistral 5 Nano (Preview)** (Vibe CLI); effort max
What changed: PADDLEPALS v3 only, under the owner's unfreeze: the action label REACH becomes EXPAND everywhere (the contract actionLabel, how-to card line 3 `SPACE OR TAP TO EXPAND`, the shelf hint, CONTROLS.md, the design sheet and the shelf guide; SPROUTUP keeps REACH), and the art package arrives: chibi pals with big highlight eyes, blush and a stronger squash-and-stretch; the EXPAND comedy (X eyes and tongue out while stretched, a comic return bounce, and a body that blinks faster and faster while it refills); tinted textured YOU / OPP name bars with shimmering decorated borders; a decorative HUD with pip sparkles and a diamond expand-meter icon; a livelier pond with twinkling sparkles, swaying bank sprouts and a lily-pad flower; a two-frame berry leaf; and a framed ending popup during the five-second hold with the block-letter YOU WIN! / YOU LOST! title, the winner hopping with joy and the loser crying, and the final score — the interactive results card still appears only after the hold. Gameplay, geometry, scoring, the PAL CPU and the six registered sound cues are unchanged; multiplayer stays out of scope. The generated guides block is regenerated under the UNFREEZE SHELL guides waiver; the thirteen other modules stay byte-identical.
Games changed: PADDLEPALS v3 (088-20261223, `1151ff7092534065`).
Checked: 45 rule checks, both inline scripts and 139 fault cases (0 unexpected) PASS on the refreshed work mirror (`verify.py --full`: "SUMMARY: all runnable checks PASS"); readable counts zero over the whole PADDLEPALS module; `node --check` clean on both inline scripts; all fourteen module hashes match `plans/game-versions.txt` and the thirteen other modules are byte-identical; AGENTS.md exactly 130 lines; the guides check passes with only the guides pin repinned. The same full verify passes on the live tree after the one-step swap (`SUMMARY: all runnable checks PASS`, 139 fault cases, 0 unexpected).
Not checked: the owner playtest; a physical phone or a computer; the live Cloudflare page; headless-browser checks are `not run` (no headless browser available).
Time and usage: not recorded - time only (the Vibe CLI usage display is not visible to this tool; no duration or token delta is claimed).
## 087-20261222 — 2026-12-23 (PADDLEPALS v2 hint fix and build-086 truth pass)

Built from prompt: P-087 (`prompts/P-087_paddlepals-hint-and-truth-pass.txt`); prompt author DeepSeek V4.1 Flash 1214 Free (OpenCode), effort High
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort High
What changed: PADDLEPALS v2 only: the shelf hint now reads `SPACE or tap to REACH`, the design run length is about 35-80 seconds, and the regenerated guides block follows. Seven dated build-086 truth corrections update the newest-module and 200-art sentences, close the PONG queue item and legacy tracker status, and record the 086 usage reading in the CHANGELOG header and 086 buildlog. No gameplay, controls, art or sound change.
Games changed: PADDLEPALS v2 (087-20261222, `7defe2af2851162c`).
Checked: 45 rule checks, check-project.py, both inline scripts and 139 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; the thirteen other module hashes unchanged.
Not checked: the owner playtest; a physical phone or a computer; the live Cloudflare page; headless-browser checks are `not run` (no headless browser available); the build-086 browser checks and owner playtest remain pending.
Time and usage: about 22 min; measured build window from `opencode stats --days 2 --json`, both readings in the same two-day window: 78 steps, 302,203 input + 33,109 output + 20,713 reasoning tokens (356,025 processed); 7,643,035 cache reads not counted as input; cost $0.
## 086-20261222 — 2026-12-22 (PADDLEPALS v1: the fourteenth game, a native 200 x 200 one-pixel pond rally)

Built from prompt: P-086 (`prompts/P-086_paddlepals-new-game.txt`); prompt author DeepSeek V4.1 Flash 1214 Free (OpenCode), effort High
Tool and model: **GLM 5.3 Flash (Mistral Hosted)** (Vibe CLI); effort max
What changed: PADDLEPALS v1 only, the fourteenth game and the first built through the new-game pipeline straight onto the native 200 x 200 grid. A mint frog (YOU) on the bottom bank and a peach newt (OPP, the pond's computer at its PAL level) rally a red berry between two banks; one verb, BLOCK: slide with A / D, arrows or the direction pad, and BIG REACH (SPACE, the action pad or a quick tap) widens the frog from 36 px to 64 px for two seconds with an eight-second refill that every serve resets. Every serve is announced by three 0.6 s countdown beats with TICK on each; the berry leaves at 70 px/s toward whoever conceded, gains six percent speed per paddle hit up to 150 px/s, and the landing spot aims the return up to 60 degrees. The first pal to five points wins: 100 per point plus a 200 match bonus, so a clean five-nil match scores 700, saved through the shell as BEST. At five points the module calls the shell's five-second ending hold and paints the final pips and the winner's celebrating face; only when the hold ends does the results card appear, so nobody can tap through the ending. The pond is drawn one stage pixel at a time: dithered shimmer bands, sand banks, reed walls with cattails, two drifting lily pads, a looping dragonfly, bounce ripples and a two-dot berry trail, with the pals' faces glancing at the berry, blinking, grinning, tearing up, hopping and drooping. Sound uses the six registered cues by name (TICK, POP, BOOP, BLIP, CHIRP, FANFARE); no audio unfreeze. The generated shelf-guides block is regenerated for fourteen registry guides under the UNFREEZE SHELL guides waiver; the rules, plans, checker literals, README, CONTROLS, design sheet and guide are updated, and the thirteen other modules stay byte-identical.
Games changed: none. A new game joins this build (PADDLEPALS v1, 086-20261222); the thirteen older games are byte-identical.
Checked: the rule checks, both inline scripts and the fault cases PASS on the refreshed mirror and again on the live tree after the one-step swap (final counts in `tests/build-086-report.md`); node --check clean; the thirteen other module hashes are unchanged.
Not checked: the owner playtest; a physical phone or a computer; the live Cloudflare page; headless-browser screenshots were not available to this tool, so browser checks are `not run` (recorded in the build report).
Time and usage: not recorded as a build delta (Vibe CLI's Agent Statistics are cumulative session totals; the owner's final reading is pending and will be recorded in `plans/buildlog/086-20261222.md` and `MODELS.md`).
## 085-20261221 — 2026-12-21 (CUTWORMFUN v10: slimmer Wormy, redrawn cycling tools with action poses, a closed-base drink and a rayed sun)

Built from prompt: P-085 (`prompts/P-085_cutwormfun-v10-art.txt`); prompt author Owner, effort High
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort High
What changed: CUTWORMFUN v10 only, from the owner's `GO -UNFREEZE UNWORMFUN - v10` (read as CUTWORMFUN; see the assumption note in `plans/buildlog/085-20261221.md`). Wormy is a slimmer 36 x 72 body with a rounded head, a gentle taper and a real tail, keeping his eyes, brows, pupils, blush and tongue; the escaped Wormy and towel are slimmed to match. The three tools are redrawn at 38 x 38 with aligned scissor blades and gold ring handles, a natural grab hand and a fist, and they now cycle scissors, grab hand and punch fist on every swing, hit or miss, while a timeout keeps the tool; the windup opens each tool and the swing cuts, squeezes and presses the fist down. The escape-card drink is closed at the base with a solid five-row foot, one-pixel walls and a visible juice surface, and the sun is a disc with a highlight and a shade plus eight separate long and short rays that stand still under reduced motion. Gameplay timing, scores, the 5-3-5 ladder, the three fields, five fixed holes per field, the HUD structure, the shelf guide, the hint and `CONTROLS.md` are unchanged; the design sheet, rules, plans, checker and fault anchors are updated, and the other twelve modules stay byte-identical.
Games changed: CUTWORMFUN v10 (085-20261221, `cad692c951f9e5ee`).
Checked: 45 rule checks, check-project.py, both inline scripts and 136 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; headless Chrome screenshots of the how-to card, each tool idle and mid-swing, the caught and escaped cards and the field transition; the twelve other module hashes are unchanged.
Not checked: the owner playtest; a physical iPhone 16 Pro Max or a computer; the live Cloudflare page; the real look of the new art at phone size (headless Chrome screenshots only).
Time and usage: not recorded as a build delta (session-spanning across 2026-12-19 to 2026-12-21; the build started 11:11:18 +0800 and the two-day stats window's start moved at midnight, so no delta is claimed).

## 084-20261220 — 2026-12-20 (CUTWORMFUN v9: native 200 x 200 one-pixel art, card-return restart and a TICK cue)

Built from prompt: P-084 (`prompts/P-084_cutwormfun-v9-one-pixel.txt`); prompt author Owner, effort High
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort High
What changed: CUTWORMFUN v9 only, from the owner's `GO -UNFREEZE CUTWORMFUN — v9`. Every scaled-sprite call (18) and legacy-text call (18) is gone: Wormy, the resting and escaped worms, the three tools, the drink, the native scenery maps and the shelf preview are painted on the 200 x 200 grid at scale 1, and all text uses the shell one-pixel body and title fonts. R returns a playing or ended run to the how-to card (on the card it starts play) like HESHETHEYIT; a run started from the card asks for the registered TICK cue. Gameplay timing, scores, the 5-3-5 ladder, the three fields, five fixed holes per field, the HUD structure and both ending scenes are unchanged. CUTWORMFUN's rows are removed from `plans/one-pixel-baseline.txt`; the design sheet, rules, plans, checker and fault anchors are updated; the other twelve modules stay byte-identical.
Games changed: CUTWORMFUN v9 (084-20261220, `f09d1fe5d0adc3e9`).
Checked: 45 rule checks, check-project.py, both inline scripts and 136 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; headless Chrome screenshots of the how-to card, play, caught, escaped and field-transition screens; the twelve other module hashes are unchanged.
Not checked: the owner playtest; a physical iPhone 16 Pro Max or a computer; the live Cloudflare page; the real look of the new art at phone size (headless Chrome screenshots only).
Time and usage: not recorded as a build delta (session-spanning across 2026-12-19 and 2026-12-20; the build started 23:20:44 +0800 and the two-day stats window's start moved at midnight, so no delta is claimed).

## 083-20261219 — 2026-12-19 (rulebook truth pass: current counts, stage, statuses and the checker list)

Built from prompt: P-083 (`prompts/P-083_rulebook-truth-pass.txt`); prompt author Owner, effort High
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort High
What changed: no game change. The private rulebook and companion plans now state the current thirteen-game count, the shared 200 x 200 stage with eleven 100-grid legacy games at 100 art and HESHETHEYIT and CUTWORMFUN at 200 art, the ending-hold and restart history (CUTWORMFUN v3 and HESHETHEYIT v5; restart adopted in 081), the shipped CUTWORMFUN pilot, closed debt rows, guide timing, the real one-pixel helper names, all eleven pinned shell regions and the full checker list. A new truth-docs check and eleven planted faults guard those current facts; all thirteen games, the shell and the public screen are unchanged.
Games changed: none.
Checked: 45 rule checks, check-project.py, both inline scripts and 136 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; all thirteen module hashes unchanged.
Not checked: no owner playtest, browser run, phone view or live Cloudflare visit (no game, shell or public-screen change); AGENTS.md unchanged at its 130-line cap.
Time and usage: about 11 min; measured build window from `opencode stats --days 2 --json`, both readings in the same two-day window: 101 steps, 717,703 input + 48,668 output + 62,620 reasoning tokens (828,991 processed); 8,898,432 cache reads not counted as input; cost $0.
## 082-20261218 — 2026-12-18 (HESHETHEYIT v5: a fresh symmetric night saucer and livelier skies)

Built from prompt: P-082 (`prompts/P-082_heshetheyit-v5.txt`); prompt author Owner, effort High
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort High
What changed: HESHETHEYIT v5 only, from the owner's `GO -UNFREEZE HESHETHEYIT`. The night saucer is redrawn as a fresh 26 x 16 one-pixel map, symmetric about its centre: a 10 px glass dome, a wide elliptical hull, five evenly spaced neon chase lamps and one centred two-pixel red beacon with a glow. The skies are livelier: four clouds with their own shapes and drift speeds, five bees, five birds, eight fireflies and 52 stars, about a quarter of them cross-shaped twinklers, all with varied motion phases. The happy and sad ending vignettes are lifted to match (three clouds each, five hearts and two twinkling sparkles in the happy scene, ten looping rain streaks in the sad scene) and the shelf preview keeps a lighter three-cloud, three-bee sky. Every sprite and map stays at scale 1; the shelf guide, hint copy and `CONTROLS.md` are unchanged; the other twelve game modules stay byte-identical.
Games changed: HESHETHEYIT v5 (082-20261218, `eca6f476e9a49da9`).
Checked: 44 rule checks, check-project.py, both inline scripts and 124 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; a headless Node harness passes every contract, flow, saucer, sky-count, ending-vignette and shelf-preview probe; the twelve legacy module hashes are unchanged.
Not checked: the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page; the real look of the new saucer and livelier skies at phone size (headless probes only).
Time and usage: not recorded as a build delta (session-spanning across 2026-12-18 and 2026-12-19 with provider pauses; the two-day stats window does not match the start reading).
## 081-20261217 — 2026-12-17 (HESHETHEYIT v4: native 200 x 200 one-pixel art, a hidden bud, bordered endings and the one-pixel art ratchet)

Built from prompt: P-081 (`prompts/P-081_heshetheyit-v4.txt`); prompt author Owner, effort High
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort High
What changed: HESHETHEYIT v4 only, from the owner's unfreeze, plus the one-pixel art ratchet promised in build 080. The game is redrawn on the native 200 x 200 grid at scale 1 with one-pixel 6 x 8 body and 8 x 12 title text, and `GAME_ART_SIZES` now gives HESHETHEYIT 200 art. The how-to and PICK cards show a closed bud that hides the petal count; PICK blooms it with a POP. A happy answer ends in a bordered gold-and-rose heart vignette and a sad answer in a bordered lilac rain vignette, with the full answer (`SHE LOVES ME!` or `SHE LOVES ME NOT!`) in title type; each saves the last answer, plays FANFARE or BOOP, holds input with `holdEnding()` and waits for AGAIN. Choices and pulls play TICK by name, and R or RESTART returns to the how-to card while a press on the card starts play. The checker gains `one-pixel-art`, a one-way `plans/one-pixel-baseline.txt` ratchet over the 200-art modules (CUTWORMFUN's 18 scaled sprites and 18 legacy text calls are grandfathered until its v9 pass; HESHETHEYIT has no row), with four planted fault cases. The shelf guide is unchanged as the owner asked; the other twelve modules stay byte-identical.
Games changed: HESHETHEYIT v4 (081-20261217, `8d311f4ebbb91f98`).
Checked: 44 rule checks, check-project.py, both inline scripts and 124 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; a headless Node harness passes every contract, card, bud/open extent, sky, cue, hold, ending, restart and shelf-preview probe; the one-pixel-art check reports zero HESHETHEYIT violations and the twelve legacy module hashes are unchanged.
Not checked: the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page; the real look of the one-pixel art, bud bloom and bordered endings at phone size (headless probes only).
Time and usage: not recorded as a build delta (session-spanning across 2026-12-17 and 2026-12-18 and the token-limit pause; the two two-day stats windows do not match, so no delta is claimed).
## 080-20261216 — 2026-12-16 (the rules and shell foundation: restart, hold, one-pixel art, offline-first)

Built from prompt: P-080 (`prompts/P-080_rules-restart-1px-multiplayer.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort High  
What changed: the rulebook and the shell, no game. The restart rule: RESTART and `R` return a playing or ended game to its first-open how-to card, and start play on the card, so a restart is the same view as a fresh open; every game adopts it at its next revision and the twelve legacy games stay grandfathered. The ending hold now also swallows RESTART and SHELF, queues none, and leaves ESC as the only early exit after the one-second grace. A game that declares 200 x 200 art must draw every sprite, terrain cell and glyph at scale 1, so one additive pinned `pixel-font-1x` region holds a 6 x 8 body font and an 8 x 12 title font at scale 1 with a centred painter and width helpers; the 3 x 5 font at 2x stays for the legacy 100-grid games and CUTWORMFUN until each is revised. Multiplayer is offline-first: every game starts as the offline single-player game against the computer, there is no same-device two-player mode, and online two-player is the only two-player mode and is optional. The retired "local first" and "local two-player" text is kept with dated build 080 markers. `game-profiles` now fails a player count above one unless `online: yes`; one new failing fault case and one passing online-two-player control prove it. Every game module, game hash and revision is unchanged.  
Games changed: none.  
Checked: 43 rule checks, check-project.py, both inline scripts and 120 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; a headless Node probe paints both fonts at exactly 1 px and counts 45 body and 45 title glyphs; the `pixel-font-1x` region hashes to its new pin; the thirteen module hashes and registry revisions are unchanged.  
Not checked: a browser or device view of the new font (no game uses it until 081); the owner playtest (not applicable to a rules and records build); the live Cloudflare page.  
Time and usage: measured build window from `opencode stats --days 2 --json`, both readings in the same two-day window: 62 steps, 98,454 input + 23,384 output + 22,991 reasoning tokens; 5,912,192 cache reads, not counted as input; cost $0.  
## 079-20261216 — 2026-12-16 (CUTWORMFUN v8: brisker timing, a coral slip mark, punchier shelf text)

Built from prompt: P-079 (`prompts/P-079_cutwormfun-v8-polish.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash 1214 Free** (OpenCode); effort High — the display name changed this build from DeepSeek V4.1 Flash Free (the provider ID is still `deepseek-v4.1-flash-free`); recorded as a dated MODELS observation.  
What changed: CUTWORMFUN v8 only, from the owner's 078 playtest. The 5-3-5 ladder, the three fields, the 2 + 2 + 1 split, the per-surfacing ring, the 700 ceiling, the two-row HUD, Glowcap Grove and both endings stay; this is a feel and clarity polish pass, not a redesign. The rings and holds are shorter in every field: Garden 2.40 s / 0.95 s with a 0.28 s crouch, Flowerbed 2.10 s / 0.85 s with 0.25 s and Glowcap Grove 1.75 s / 0.70 s with 0.22 s; the derived dive gaps stay exact at 0.46 s, 0.29 s and 0.12 s so the ring still shuts on the duck. The first hit in a field now tightens the next surfacing by 0.15 s of ring and 0.08 s of hold instead of 0.10 s and 0.05 s, with new floors of 0.90 s and 0.50 s, and the second hit still resolves the field. The ambiguous sea-blue shell in the right-hand HUD track is gone: a filled socket now shows a coral cross, so a slip reads as a slip at a glance; the five sockets, the 2 / 2 / 1 bandage pips, the 30 px band and the centred field name are unchanged. The shelf card copy is punchier (`Wormy is on the run! Strike while the gold ring is open: five bonks put him on the trophy wall, five slips and he is sipping a drink on the beach.`), the tagline is `whack the worm before he bolts!`, and the shelf guide is rewritten in 116 words and regenerated into `SHELF_GUIDES` under the usual one-row guides waiver. The how-to card, the `5 SLIPS AND HE ESCAPES` last line and the cutscene lines are unchanged. The design sheet, the game-version pin and all 079 records move to v8; the twelve legacy modules stay byte-identical.  
Games changed: CUTWORMFUN v8 (079-20261216, `2e06397f580f93c0`).  
Checked: 43 rule checks, check-project.py, both inline scripts and 118 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; the 079 mechanics harness reaches CAUGHT at 700 on the 2 / 2 / 1 split and passes the new timing, gap, tightening, slip-escape and HUD-art probes (31 checks); the legacy module hashes unchanged and CUTWORMFUN recorded at v8.  
Not checked: the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page; the real feel of the brisker pace and the real readability of the coral slip cross at phone size (headless probes only).  
Time and usage: measured build window from `opencode stats --days 2 --json` (both readings share the same two-day window, so the delta is claimed): 50 steps, 78,152 input + 16,189 output + 14,051 reasoning tokens; 6,459,648 cache reads, not counted as input; cost $0.  
## 078-20261215 — 2026-12-15 (CUTWORMFUN v7: the 5-3-5 chase, three fields and Glowcap Grove)

Built from prompt: P-078 (`prompts/P-078_cutwormfun-v7-glowcap-loop.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CUTWORMFUN v7 only, from the owner's 077 playtest. The chase is now a 5-3-5 ladder: five clean hits catch Wormy, five misses or expired rings let him escape, and one run crosses three fields, Garden to Flowerbed to Glowcap Grove. The hit split is 2 + 2 + 1: hits one and three keep the field and send him dodging, the second and fourth bandages bolt him onward with `GOT HIM! / HE BOLTS TO THE / FLOWERBED!` and `GOT HIM! / HE BOLTS TO THE / GLOWCAP GROVE!`, and the fifth catches him. A miss or an expired ring is one slip: a small `MISS! / HE DODGED!` or `TOO SLOW! / HE DODGED!` flash, a dodge to another fixed hole, a fresh gold ring for the next surfacing and no map change. The ring is per surfacing again, closes exactly at the duck, and the first hit in a field tightens the next appearance by 0.10 s of ring and 0.05 s of hold. Glowcap Grove replaces the stone gate with a dusk clearing of coral-and-cream mushrooms, pink gills, pale moss hole rims, mint fireflies, drifting spores and a sleepy snail; every hole is soft soil and gold is reserved for the ring and HUD. The 30 px HUD is two rows: five bandage pips grouped 2 / 2 / 1 at the left, five shell tracks at the right and the field name centred on row two, with no hearts and no slip-count words. The score is 100 per hit plus a 200 catch bonus, minus 20 per miss and 30 per expired ring, floored at 0 and capped at 700; the perfect catch is 700. The four-line card ends `5 SLIPS AND HE ESCAPES`; both endings, the shared banner, the cream stats card, the front-facing caught head, the IV/EKG, the beach and the five-second ending hold stay. The design sheet, shelf guide, shelf blurb and records move to v7; the twelve legacy modules stay byte-identical.  
Games changed: CUTWORMFUN v7 (078-20261215, `8c08efde61b1ce3a`).  
Checked: 43 rule checks, check-project.py, both inline scripts and 118 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; the legacy module hashes unchanged and CUTWORMFUN recorded at v7.  
Not checked: the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page; the real feel of the 5-3-5 ladder, the per-surfacing ring, the two-row HUD and Glowcap Grove's readability (headless probes only).  
Time and usage: not recorded as a build delta (session-spanning; no meter reading was supplied by the owner).  
## 077-20261213 — 2026-12-13 (CUTWORMFUN v6: the runaway chase, a shared ending banner and a front-facing caught Wormy)

Built from prompt: P-077 (`prompts/P-077_cutwormfun-v6-runaway.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CUTWORMFUN v6 only, from the owner's 076 playtest. One field is now one round: Wormy peeks, holds for one swing, crouches for a 0.28 s tell and dives to a far hole in the same field while the round's gold ring closes. A hit ends the round and bolts him to the next field with `GOT HIM! / HE BOLTS TO THE / NEXT FIELD!`; a timeout also ends the round with `HE GOT AWAY!` and costs a slip; a whiff costs a slip but keeps the round alive with a small `MISS! / HE DODGED!` flash. Fields cycle 1 to 7 and back, so a winning run visits every terrain and the wrap reads `HE DOUBLES BACK / TO THE GARDEN!`. Seven hits catch him; seven slips (whiffs plus timeouts) free him. The HUD shows seven hearts, the field name and `7 SLIPS TO THE BEACH` down to `1 SLIP TO THE BEACH`. Both endings share a 176 x 34 dark banner with a 2 px gold frame and a 1 px cream inner line, a private wider 4 x 6 title font at scale 2, a 3 x 5 subtitle at scale 2 and no faux shadows, followed by one cream stats card with SCORE, BEST, HITS/SLIPS and a blinking `PRESS R TO PLAY AGAIN`. Escape reads `WORMY ESCAPED! / FREE IN THE SUN`; catch reads `WORMY CAUGHT! / ALIVE AND ON DISPLAY` with a front-facing Wormy head at the left of the horizontal body, idle glances left, centre, right and up on a 1.35 s loop, a slow blink, a flat closed mouth, blush, a forehead bandage, an IV tube and two gold-buckled mount straps. The card, HTML message line, design sheet, shelf guide, shelf blurb and records all move to v6; the twelve legacy modules stay byte-identical.  
Games changed: CUTWORMFUN v6 (077-20261213, `a4c295a8f46aa182`).  
Checked: 43 rule checks, check-project.py, both inline scripts and 118 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; the legacy module hashes unchanged and CUTWORMFUN recorded at v6.  
Not checked: the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page; the real feel of the chase, ring, banner and front-facing caught head (headless probes only).  
Time and usage: not recorded as a build delta (session-spanning; no meter reading was supplied by the owner).  
## 076-20261210 — 2026-12-10 (CUTWORMFUN v5: the chase loop, fixed wide holes and revised art)

Built from prompt: P-076 (`prompts/P-076_cutwormfun-v5-chase-loop.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CUTWORMFUN v5 only, from the owner's 075 playtest. The chase now runs seven fields, seven hits and seven mistakes: a hit clears the field and plays `GOT HIM! / HE BOLTS TO THE / NEXT FIELD!` before the wipe, while a whiff or a timed-out ring costs one heart and dives him to a far hole in the same field. Each appearance allows one swing. The shiver tell is gone and a shrinking gold dive ring is the timing cue; Wormy's face still follows the cursor cosmetically. Every field now has five fixed, hand-placed, widely spread holes with no jitter, and a dive must land at least 75 pixels from the old hole and as far from the cursor as possible, with the route, bump and destination ring pointing at the exact hole he rises from. The HUD shows seven hearts as the mistakes left, the field name and the journey from `7 FIELDS TO THE BEACH` to `1 FIELD TO THE BEACH`. The scissors are redrawn as mirrored straight blades with a slight opening, steel bevel, gold loops and a rivet; both hands are bare pale peach with no cuff. WORMY ESCAPED! flashes gold and cream over a slimmer bubbling drink with a liquid surface, ice, citrus and a straw; WORMY CAUGHT! reads ALIVE AND PATCHED over a left-facing side-profile Wormy resting on the trophy mount, with the IV bag, bubbles, tube, stand and animated EKG kept. The card, HTML message line, design sheet, shelf guide and records all move to v5; the twelve legacy modules stay byte-identical.  
Games changed: CUTWORMFUN v5 (076-20261210, `9376f5eefda52274`).  
Checked: 43 rule checks, check-project.py, both inline scripts and 118 fault cases (0 unexpected) PASS on the refreshed mirror and again on the live tree after the one-step swap; node --check clean; the legacy module hashes unchanged and CUTWORMFUN recorded at v5.  
Not checked: the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page; the real feel of the chase, ring and finales (headless browser probes only).  
Time and usage: not recorded as a build delta (session-spanning; no meter reading was supplied by the owner).  
## 075-20261209 — 2026-12-09 (CUTWORMFUN v4: hearts, field words, a friendlier Wormy and two animated finales)

Built from prompt: P-075 (`prompts/P-075_cutwormfun-v4-art-pass.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CUTWORMFUN v4 only. The HUD band keeps its dark contrast but now shows five hearts, the current field name in gold and the journey in plain words (`5 FIELDS TO THE BEACH`), replacing the bandage icon and path pips. Wormy gets a longer, taller segmented body, pupils clamped inside the whites on every hole, a lazy tongue when the reticle is far and a worried O with raised brows when it closes in; his shiver bubble stays. Each of the seven fields now has its own five-hole layout with a small per-run jitter, so the ground changes after a flee; a dodge draws a dotted gold route, a pulsing destination ring and a raised soil dome with a wavy pink back so the travel matches where he goes. The tools are redrawn: diagonally open scissors with steel blades and gold finger loops, an open grab hand with spread fingers and a clearer four-knuckle punch fist. A flee now opens with `OH NO! HE IS ESCAPING TO THE NEXT FIELD!` on the dark plate before the wipe. CAUGHT! is a recovery scene: a long horizontal Wormy on a wooden trophy mount, a transparent IV bag with a red cross, bubbling fluid and a line on a metal stand, and an animated EKG screen with a pulsing trace and lead. ESCAPED! is a moving beach postcard with drifting clouds, rotating sun rays, a bigger drink with citrus and straw, proper sunglasses and no palm tree. The HTML hints and the card now use field, hearts and strike wording. Revision v4 frozen at 075; the twelve legacy modules stay byte-identical.  
Games changed: CUTWORMFUN v4 (075-20261209, `aff44c3d59776a7d`).  
Checked: 43 rule checks, check-project.py, both inline scripts and 118 fault cases (0 unexpected) PASS on the work copy and again on the live tree after the one-step swap; node --check clean; the legacy module hashes unchanged and CUTWORMFUN recorded at v4.  
Not checked: the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page; the real feel of the dodge, warning and finales (headless browser probes only).  
Time and usage: not recorded as a build delta (session-spanning; the free tier paused at the token limit and resumed the next day; no meter reading was supplied by the owner).  
## 074-20261208 — 2026-12-08 (CUTWORMFUN v3: native 200 art, one strike, a smooth flee transition and the first real ending hold)

Built from prompt: P-074 (`prompts/P-074_cutwormfun-v3-art-pass.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CUTWORMFUN v3 on the native 200 x 200 grid, the first game to declare `CUTWORMFUN: 200` in `GAME_ART_SIZES` and draw one canvas pixel per art pixel. The worm, face, holes and seven terrains are redrawn at 200 with one shared horizon and deterministic speckles; the HUD keeps one terrain indicator (bandage health left, seven-patch trail and beach flag right) and drops the terrain text and tool badge. The three tools now share one strike rule (reach 36, windup 0.14 s, cooldown 0.34 s) and one prominent animated cursor; only the scissors, grab-hand and punch-fist glyphs and their action animations differ. A flee plays a 1.6 s input-hidden pulsing warning and gold-edged wipe into the new terrain instead of a map card. Both storybook finales call the shell `holdEnding()` for the first real five-second hold, with gameplay input locked and ESC allowed after one second. The twelve legacy games stay byte-identical at their build 072 revisions.  
Games changed: CUTWORMFUN v3 (074-20261208, `2438762e76bf05cd`).  
Checked: 43 rule checks, check-project.py, both inline scripts and 118 fault cases (0 unexpected) PASS on the work copy and again on the live tree after the one-step swap; node --check clean; the legacy module hashes unchanged and CUTWORMFUN recorded at v3.  
Not checked: the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page; the real feel of the transition and hold (a headless browser probe only).  
Time and usage: not recorded as a build delta (session-spanning; no meter reading was supplied by the owner).  
## 073-20261207 — 2026-12-07 (the 200 x 200 stage foundation and the ending hold)

Built from prompt: P-073 (`prompts/P-073_stage-foundation.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: shell only; no game module changed. The shared stage canvas is now 200 x 200. `GAME_ART_SIZES` and `artSizeFor` declare each game's art grid: the twelve legacy games keep their 100 x 100 art, painted at 2x through one save/scale/restore path and pixel-identical to 072, while a new or revised game can draw 200 x 200 one to one. `STAGE_MIN_CSS` is 240 and the 600 CSS px cap stays. The shell owns a 5-second ending hold: `holdEnding()` locks gameplay input, shows a visible countdown badge, swallows direction, action, tap, any-key and `R`, and lets ESC leave after a 1-second grace; it resets on open, close and restart. No shipped game calls it in 073; CUTWORMFUN v3 makes the first real call in 074. The checker gains `stage-sizes` and `ending-hold`, the design pins and shell pins move, and the rules, guide, conventions, plan and records state the new stage and hold.  
Games changed: none. All thirteen modules are byte-identical and stay frozen at their build 072 revisions.  
Checked: 43 rule checks, check-project.py, both inline scripts and 118 fault cases (0 unexpected) PASS on the mirror and again on the live tree after the one-step swap; readable and node --check clean on the edited shell ranges; all thirteen module hashes unchanged.  
Not checked: the ending hold's gameplay behaviour (code inspection only in 073; the first real use is 074); the owner playtest; a physical iPhone 16 Pro Max and a computer as the final gates; the live Cloudflare page.  
Time and usage: not recorded as a build delta (session-spanning; no meter reading was supplied by the owner).  
## 072-20261206 — 2026-12-06 (CUTWORMFUN v2, the art and feel pass)

Built from prompt: P-072 (the owner's art-pass handoff, recorded in `prompts/P-072_cutwormfun-art-pass.txt`); prompt author Owner, effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CUTWORMFUN only, revision v2 frozen at 072. The worm doubles to 24 x 28 stage pixels with eye tracking, blush and a five-stage bandage wrap that shows every hit. The seven terrains become visibly distinct — each gets its own sky, ground palette, horizon silhouette, texture rows, speckles and two gently moving props — and a dodge now sinks into one hole, travels underground and rises from another. A flee plays a 2.8 s input-hidden terrain card with the big terrain name, the patch number and the patches left; the seventh flee goes straight to ESCAPED. The play HUD gains an in-stage bandage health band, patch-progress pips, a beach flag, a tool badge and a next-tool line, while the shell score/best chips stay. The grab hand and punch fist are 22 x 22 flesh-toned bare hands with ink shadows. Both finales are rebuilt in a storybook tone: the trophy spotlight for CAUGHT and the titled beach postcard for ESCAPED. Reach, exposure, comfort, shiver, patience and mound positions are retuned for the bigger art. The shell adds one `motionIsReduced()` helper after the audio-cues block; decorative sway, confetti and card fades switch off when it is true. The other twelve game modules are byte-identical.  
Games changed: CUTWORMFUN v2.  
Checked: 41 rule checks, check-project.py, both inline scripts and 116 fault cases (0 unexpected) PASS on the mirror and again on the live tree after the one-step swap; the whole new module passes the readable check with three zero counts; node --check clean on both inline scripts; the twelve older module hashes unchanged; the v2 design sheet, game-versions row, manifest and records written.  
Not checked: the owner playtest (still the gate before the tag); a physical phone, Safari and the live Cloudflare page; the flee card and finales were not viewed on a real device by the model.  
Time and usage: not recorded as a build delta (session-spanning; the work began 2026-12-06 and resumed 2026-12-07 after the free-tier token limit; no meter reading was supplied by the owner).
## 071-20261206 — 2026-12-06 (CUTWORMFUN, the thirteenth game)

Built from prompt: P-071 (the audited copy `prompts/P-071_cutwormfun-new-game.txt`, re-cut by the build 070 audit); prompt author Owner, effort High  
Tool and model: **GLM 5.3 Flash (Mistral Hosted)** (Vibe CLI); effort max  
What changed: CUTWORMFUN joins the shelf as the thirteenth game — one new module IIFE (aim reticle, a cycling scissors / grab-fist / stomp-fist trio, the telegraphed shiver tell with the strike-interrupt, seven terrains, patience-bounded flees, bandage and dirt-puff pips, a mummy-and-trophy CAUGHT finale and a flat-banded beach ESCAPED finale), its registry entry and revision v1 frozen, the in-app count words, the generated shelf guide under the guides waiver, AGENTS.md count words with its change-log line, CONTROLS and README rows, the rules/01 Current-build row, and the records.  
Games changed: none. A new game joins this build (v1); the twelve older games are byte-identical.  
Checked: 41 rule checks, check-project.py, both inline scripts and 116 fault cases (0 unexpected) PASS before and after the swap; the whole new module passes the readable check with three zero counts; node --check clean on both inline scripts; the twelve older module hashes unchanged; the shell guides block regenerated for 13 games and repinned.  
Not checked: the owner playtest (V9) is still open, by design, before the tag. A headless V5 pass ran (13 shelf cards, stage rects identical to the previous build at the seven viewports, stage stable at idle, 0 console errors); on-device interaction, audio and shelf overflow were left to that playtest — see tests/build-071-report.md.  
Time and usage: not recorded as a build delta (session-spanning; the meter is cumulative across models); start reading, owner-supplied Agent Statistics at STEP 0: Steps 4, session total 65,521,800 tokens, cost $0.0000; final reading at BUILD COMPLETE, owner-supplied Agent Statistics: Steps 132, session total 82,530,759 tokens, cost $0.0000.
## 070-20261206 — 2026-12-06 (CUTWORMFUN readiness audit; signed design review)

Built from prompt: P-070 (the owner's readiness-audit handoff; private copy `prompts/P-070_readiness-audit.txt`); prompt author Owner, effort High (review only)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: records, the build stamp and the audited P-071 only; no game or shell code changed. P-071 and the CUTWORMFUN concept were checked against D1-D20 and corrected: the stage gate names the signed review and the amended concept copy, the AGENTS.md edits cover all five `twelve` occurrences and keep 130/130, the README tagline and `plans/conventions.md` count edits are named, `rules/01-PRODUCT.md` is added for the Current-build row, the owner `git add` drops the private `AGENTS.md`, and the prompt's baseline was re-cut against the post-070 tree. The design review is signed by a model and tool that are neither the intended 071 builder (GLM 5.3 Flash/Vibe CLI) nor Vibe CLI.  
Games changed: none.  
Checked: python3 tests/verify.py --full on the mirror and live (41 rule checks, check-project, 2 inline scripts) PASS; fault-injection.py 116 cases, 0 unexpected; all twelve module hashes unchanged; deploy/index.html differs from the STEP 0 snapshot only in the two build-stamp lines.  
Not checked: browser checks (not run — no game or shell code changed); the owner playtest and the owner's concept-sheet tick (both remain build 071 gates).  
Time and usage: about 18 min (09:23–09:41 on 2026-12-06); 217,606 tokens processed (157,284 input + 31,218 output + 29,104 reasoning); 7,276,032 cache reads not counted; 71 steps; the difference between the two `opencode stats --days 2 --json` readings.

## 069-20261205 — 2026-12-05 (CUTWORMFUN designed; P-071 written)

Built from prompt: P-069 (the owner's design discussion, recorded verbatim in `prompts/P-069_cutwormfun-design.txt`; authored by GLM 5.3 Flash (Mistral Hosted) at max effort); the build prompt it produced is `prompts/P-071_cutwormfun-new-game.txt`  
Tool and model: **GLM 5.3 Flash (Mistral Hosted)** (Vibe CLI); effort max  
What changed: records and the build stamp only; no game or shell code changed. CUTWORMFUN was designed with the owner as "Wormy's great escape" — five tool hits before seven terrain flees, a telegraphed shiver-dodge tell, a tuned trio of strike tools, seven terrains and a beach finale — and the Nemotron draft's twenty defects were fixed. P-071 was written from the prompt template for a future execution build; the signed design review is deferred to the build 070 readiness audit because this same pairing intends to build 071. Design records live in `plans/archive/pre-069/`.  
Games changed: none.  
Checked: python3 tests/verify.py (41 rule checks, check-project, 2 inline scripts) PASS at STEP 0 and after the swap; python3 tests/fault-injection.py 116 cases, 0 unexpected; deploy/index.html differs from the STEP 0 snapshot only in the build stamp (fileVersion and the header Current line).  
Not checked: browser checks (not run — no game or shell code changed); the signed design review (deferred to the build 070 audit by reviewer independence).  
Time and usage: not recorded as a build delta (session-spanning discussion); start reading, owner-supplied Agent Statistics: Steps 11, session total 51,857,441 tokens, cost $0.0000; final reading at BUILD COMPLETE, owner-supplied Agent Statistics: Steps 55, session total 63,803,093 tokens — 63,562,333 prompt with 61,774,976 cached + 240,760 completion — last turn 179,929 tokens, cost $0.0000.

## 068-20261205 — 2026-12-05 (The shelf guides)

Built from prompt: P-68 (the owner's "UNFREEZE SHELL guides" message; private archive file `prompts/P-68_shelf-guides.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: shell only; no game changed. The shelf gains one collapsed `GUIDES` panel after the card grid, with one short, spoiler-free guide for each of the twelve games. The text is generated from `plans/guides/<GAME>.md` into a `SHELF_GUIDES` block by `tests/build-guides.py`; a new `shelf-guides` check proves the panel placement, one guide per registry game, the 120-word cap, no private path, no emoji, the offline rule, the quoted facts and the generator's check mode. A new registry-only `guides` shell pin covers the generated block. The rules page now records that the feature landed.  
Games changed: none.  
Checked: check-project.py 41/41 PASS on the mirror and again live after the one-step swap. Fault-injection.py 116 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The new `guides` pin passes; the other nine pins are unchanged.  
Not checked: the owner playtest (no game changed), Safari, a physical phone and the live Cloudflare page; the panel was not opened in a real browser by the model.  
Time and usage: about 17 min (11:42:51–12:00:09 on 2026-12-05); 176,808 tokens processed (125,342 input + 32,106 output + 19,360 reasoning); 9,766,272 cache reads not counted; 83 steps.  

## 067-20261205 — 2026-12-05 (Audio as a first-class element)

Built from prompt: P-67 (the owner's "UNFREEZE SHELL audio-cues" answer; private archive file `prompts/P-67_audio-cues.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: shell only; no game changed. One shell-owned `SOUND_CUES` registry names the six existing sounds, and `playSoundCue("NAME")` lets a game ask for one by name. A new `audio-cues` check proves the six baseline names are present, unique and backed by real functions, every requested name is registered, and a new game never calls a `cue*` helper directly; only the registry is pinned, so tuning a sound needs no unfreeze. SIMONENUTS, frozen at build 062, is the one grandfathered direct caller in `plans/audio-baseline.txt`. D9/D17, the new-game guide and the in-file boundary comment now say the same thing.  
Games changed: none.  
Checked: check-project.py 40/40 PASS on the mirror and again live after the one-step swap. Fault-injection.py 109 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The new `audio-cues` pin passes; the other eight pins are unchanged.  
Not checked: the owner playtest (no game changed), Safari, a physical phone and the live Cloudflare page; the six sounds were not listened to again.  
Time and usage: about 13 min (10:41:06–10:53:43 on 2026-12-05); 237,885 tokens processed (171,446 input + 28,137 output + 38,302 reasoning); 9,041,792 cache reads not counted; 85 steps.  

## 066-20261205 — 2026-12-05 (API-access credits and the comic caption fix)
Built from prompt: P-66 (recorded in the session; no separate pasted file, so the owner's two scope answers are quoted in the long record)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: documentation, the About panel and one CSS rule; no game changed. `plans/credits.txt` gains a fourth kind, `access`, for a gateway that sells an API key reaching other companies' models. OrcaRouter and Token Harbor are credited for the POLITIKANT planning sessions on 2026-11-22 and 2026-11-23, with Claude Code CLI as the tool that used the keys; Runcrate waits for a dated record. A third generated README table and a new About **API Access** group show them, and `MODELS.md` carries the dated note that proves the use. The About comic caption no longer has its second line clipped by the panel's rounded corner.  
Games changed: none.  
Checked: check-project.py 39/39 PASS on the mirror and again live after the one-step swap. Fault-injection.py 103 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The updated `about-credits` pin passes; the other seven pins are unchanged.  
Not checked: the owner playtest (no game changed), Safari, a physical phone and the live Cloudflare page. The comic caption fix was not viewed in a browser by the model; the owner should confirm the first letter is visible at a narrow width.  
Time and usage: about 34 min (08:04:18–08:38:22 on 2026-12-05); 303,164 tokens processed (218,982 input + 40,286 output + 43,896 reasoning); 17,250,432 cache reads not counted; 178 steps.  

## 065-20261204 — 2026-12-04 (Credits sync: one roster, two generated views)
Built from prompt: P-65 (the credits sync; private archive file `prompts/P-65_credits-sync.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: documentation and the About panel only; no game changed. A new private roster, `plans/credits.txt`, is now the one list of every model, tool and platform. The two experiment tables in `README.md` and the **MODELS AND TOOLS** block in About are generated from it, so they can no longer drift. About now names the real models (DeepSeek V4.1 Flash Free, Qwen3.8-Flash, Gemini 3.8 Flash, GPT-6-Luna, Claude Opus 4.6 Thinking, Claude Sonnet 5.5, GLM-5.3 Flash Free, Flint 40B from Recursive, Mistral Medium 3.5) instead of the old wrong names; GPT-OSS 120B stays as the smaller "Also Tried" entry. A `credits` check, six planted faults, an `about-credits` shell pin and `rules/13-CREDITS.md` guard the result.  
Games changed: none.  
Checked: check-project.py 39/39 PASS on the mirror and again live after the one-step swap. Fault-injection.py 99 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The new `about-credits` pin passes; the other seven pins are unchanged.  
Not checked: the owner playtest (no game changed), Safari, a physical phone and the live Cloudflare page. The About panel is raw HTML; its generated block was compared with the roster, not viewed in a browser.  
Time and usage: about 21 min (20:06:52–20:28:03 on 2026-12-04); 352,506 tokens processed (280,778 input + 38,017 output + 33,711 reasoning); 12,944,768 cache reads not counted; 124 steps.  

## 064-20261204 — 2026-12-04 (SPROUTUP v2: the eighth legacy cleanup — the last card fits)
Built from prompt: P-64 (the eighth legacy cleanup: SPROUTUP's card; private archive file `prompts/P-64_sproutup-card.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: SPROUTUP only. Its single how-to line, `WEAVE THROUGH THE RAIN TO BLOOM` (31 characters), became two lines, `WEAVE THROUGH THE RAIN` (22) and `TO BLOOM` (8), inside the four-line / 22-character rule. The last design-baseline row is gone, the revision is v2 and the module hash is new. The card wording, art, sound, controls, scoring, gameplay and the shelf are unchanged; the other eleven modules are untouched.  
Games changed: SPROUTUP v1 → v2 (`adff7441c41aef44` → `59de320dde7ee7b7`); eleven others unchanged.  
Checked: check-project.py 38/38 PASS on the mirror and again live after the one-step swap. Fault-injection.py 93 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The shell pin is unchanged.  
Not checked: the owner playtest (keyboard, touch, seven viewports, offline, reduced motion, sound), Safari and a physical phone. The card holds the same words in the same order; only the line break changed.  
Time and usage: about 27 min (07:45:39–08:12:43 on 2026-12-04); 65,407 tokens processed (38,953 input + 19,250 output + 7,204 reasoning); 3,708,032 cache reads not counted; 26 steps.  
## 063-20261203 — 2026-12-03 (BOOPEEK v3: the seventh legacy cleanup — the how-to card fits)
Built from prompt: P-63 (the seventh legacy cleanup: BOOPEEK's card; private archive file `prompts/P-63_boopeek-card.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: BOOPEEK only. Its single how-to line, `POKE HIM WHEN HE POPS OUT` (25 characters), became two lines, `POKE HIM WHEN` and `HE POPS OUT` (13 and 11), inside the four-line / 22-character rule. The design-baseline row is gone, the revision is v3 and the module hash is new. The card wording, art, sound, controls, scoring, gameplay and the shelf are unchanged; the other eleven modules are untouched.  
Games changed: BOOPEEK v2 → v3 (`f321297984175b84` → `e38f6a9f207b23ff`); eleven others unchanged.  
Checked: check-project.py 38/38 PASS on the mirror and again live after the one-step swap. Fault-injection.py 93 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The shell pin is unchanged.  
Not checked: the owner playtest (keyboard, touch, seven viewports, offline, reduced motion, sound), Safari and a physical phone. The card holds the same words in the same order; only the line break changed.  
Time and usage: about 5 min (20:16:07–20:21:31 on 2026-12-03); 60,184 tokens processed (36,385 input + 16,683 output + 7,116 reasoning); 1,882,752 cache reads not counted; 20 steps.  
## 062-20261203 — 2026-12-03 (SIMONENUTS v2: the sixth and last legacy cleanup — the clock moves to a shell helper)
Built from prompt: P-62 (the sixth legacy cleanup: SIMONENUTS's clock; private archive file `prompts/P-62_simonanuts-cleanup.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: SIMONENUTS only. Its three direct `performance.now()` calls (two for the how-to and game-over prompt blink, one for the screen shake) now call a new shell helper, `nowMilliseconds()`, which returns the same `performance.now()` value. The module no longer reads the clock itself, so its isolation row is gone. The revision is v2 and the module hash is new. The card, art, sound, controls, gameplay and the shelf are unchanged; the other eleven modules are untouched.  
Games changed: SIMONENUTS v1 → v2 (`2be9783af27bac24` → `b17e686fe0838937`); eleven others unchanged.  
Checked: check-project.py 38/38 PASS on the mirror and again live after the one-step swap. Fault-injection.py 93 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The shell pin still passes: the new helper sits outside every pinned region.  
Not checked: the owner playtest (keyboard, touch, seven viewports, offline, reduced motion, sound), Safari and a physical phone. The changed code returns the same clock value as before, so the blink and shake should look identical.  
Time and usage: about 10 min (19:56:15–20:05:49 on 2026-12-03); 78,309 tokens processed (47,675 input + 18,207 output + 12,427 reasoning); 5,255,168 cache reads not counted; 37 steps.  
## 061-20261203 — 2026-12-03 (HESHETHEYIT v3: the fifth legacy cleanup — the private ?test=1 hook is removed)
Built from prompt: P-61 (the fifth legacy cleanup: HESHETHEYIT's test hook; private archive file `prompts/P-61_heshetheyit-cleanup.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: HESHETHEYIT only. The private `?test=1` hook and its fixture (`snapshot`, `forceFlower`, `showPick`, `pullStart`, `pullInstant`, `showResult`) are removed because no current check used them. The module no longer reads `window.location` or writes `window.__HESHETHEYIT_TEST__`, so its isolation row is gone. The revision is v3 and the module hash is new. The card, art, sound, controls, gameplay and the shelf are unchanged; the other eleven modules are untouched.  
Games changed: HESHETHEYIT v2 → v3 (`056e61bec1c933f2` → `9a4c0e95d2eaad48`); eleven others unchanged.  
Checked: check-project.py 38/38 PASS on the mirror (with `--unfrozen HESHETHEYIT` while the module was open, and normally after the refreeze); the live check passed after the one-step swap. Fault-injection.py 93 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The shell pin is unchanged.  
Not checked: the owner playtest (keyboard, touch, seven viewports, offline, reduced motion, sound), Safari and a physical phone; the removed hook was test-only and no current check used it.  
Time and usage: about 4 min (19:43:08–19:47:12 on 2026-12-03); 37,094 tokens processed (21,306 input + 13,992 output + 1,796 reasoning); 1,700,736 cache reads not counted; 19 steps.  
## 060-20261203 — 2026-12-03 (CHASEKILLKANT v5: the fourth legacy cleanup — the private ?test=1 hook is removed)
Built from prompt: P-60 (the fourth legacy cleanup: CHASEKILLKANT's test hook; private archive file `prompts/P-60_chasekillkant-cleanup.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CHASEKILLKANT only. The private `?test=1` hook and its fixture are removed because no current check used them. The module no longer reads `window.location` or writes `window.__CHASE_TEST__`, so its isolation row is gone. The revision is v5 and the module hash is new. The card, art, sound, controls, gameplay and the shelf are unchanged; the other eleven modules are untouched.  
Games changed: CHASEKILLKANT v4 → v5 (`9424f9eec77b56dc` → `bfa576af7c57c038`); eleven others unchanged.  
Checked: check-project.py 38/38 PASS on the mirror (with `--unfrozen CHASEKILLKANT` while the module was open, and normally after the refreeze); the live check passed after the one-step swap. Fault-injection.py 93 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The shell pin is unchanged.  
Not checked: the owner playtest (keyboard, touch, seven viewports, offline, reduced motion, sound), Safari and a physical phone; the removed hook was test-only and no current check used it.  
Time and usage: about 5 min (19:24:53–19:29:28 on 2026-12-03); 305,411 tokens processed (288,175 input + 14,504 output + 2,732 reasoning); 2,365,056 cache reads not counted; 22 steps.  
## 059-20261203 — 2026-12-03 (PENGUINSLIDE v10: the third legacy cleanup — the private ?test=1 hook is removed)
Built from prompt: P-59 (the third legacy cleanup: PENGUINSLIDE's test hook; private archive file `prompts/P-59_penguinslide-cleanup.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: PENGUINSLIDE only. The private `?test=1` hook and its four test helpers (`testState`, `testWin`, `testLose`, `testPatrol`) are removed because no current check used them. The module no longer reads `window.location` or writes `window.__PENGUIN_TEST__`, so its isolation row is gone. The revision is v10 and the module hash is new. The card, art, sound, controls, gameplay and the shelf are unchanged; the other eleven modules are untouched.  
Games changed: PENGUINSLIDE v9 → v10 (`6f7a9fafdfc17dca` → `6ed64377042ca875`); eleven others unchanged.  
Checked: check-project.py 38/38 PASS on the mirror (with `--unfrozen PENGUINSLIDE` while the module was open, and normally after the refreeze); the live check passed after the one-step swap. Fault-injection.py 93 cases, 0 unexpected. Both inline scripts parse. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The shell pin is unchanged.  
Not checked: the owner playtest (keyboard, touch, seven viewports, offline, reduced motion, sound), Safari and a physical phone; the removed hook was test-only and no current check used it.  
Time and usage: about 9 min (19:09:23–19:18:09 on 2026-12-03); 79,688 tokens processed (49,133 input + 19,978 output + 10,577 reasoning); 5,959,680 cache reads not counted; 49 steps.  
## 058-20261202 — 2026-12-02 (HUGPARADE v3: the second legacy cleanup — the score epoch moves to shell helpers)
Built from prompt: P-58 (the second legacy cleanup: HUGPARADE's score epoch; private archive file `prompts/P-58_hugparade-cleanup.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: HUGPARADE only. The module no longer reads or writes `window.localStorage`; the score-epoch check now calls the new shell helpers `readScoreEpoch` / `saveScoreEpoch`, which use the same `KANTMICROGAMES.HUGPARADE.best.epoch` key. An already-migrated player keeps the 015 epoch and is not reset again; a 014 best is still retired once. The two isolation baseline rows are gone. The revision is v3 and the module hash is new. The card, art, sound, controls, gameplay and the shelf are unchanged; the other eleven modules are untouched.  
Games changed: HUGPARADE v2 → v3 (`151deb6e718b23a6` → `43d036a83231f2bc`); eleven others unchanged.  
Checked: check-project.py 38/38 PASS on the mirror (with `--unfrozen HUGPARADE` while the module was open, and normally after the refreeze); the live check passed after the one-step swap. Fault-injection.py 93 cases, 0 unexpected. Both inline scripts parse with `node --check`. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130. The shell pin is unchanged: the two helpers sit outside every pinned region.  
Not checked: the owner playtest (keyboard, touch, seven viewports, offline, reduced motion, sound), Safari and a physical phone; no behaviour change is claimed beyond the epoch's storage path.  
Time and usage: about 11 min (20:41:08–20:52:34 on 2026-12-02); 119,482 tokens processed (81,007 input + 20,638 output + 17,837 reasoning); 4,746,624 cache reads not counted; 44 steps.  
## 057-20261202 — 2026-12-02 (PANDASNACK v2: the first legacy cleanup — no offscreen canvas, a four-line how-to card)
Built from prompt: P-57 (the first legacy cleanup: PANDASNACK's isolation, card and name; private archive file `prompts/P-57_pandasnack-cleanup.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: PANDASNACK only. The module no longer creates a private offscreen canvas; the meadow is painted fresh each frame with the same checker squares, tufts and flowers, so its isolation baseline row is gone. The title card now shows `PANDASNACK` and four instruction lines (move, dash, goal, three hearts) at the 22-character limit, replacing the split `PANDA SNACK!` name and the empty card. The revision is v2 and the module hash is new. Gameplay, art, sound, controls and the shelf are unchanged; the other eleven modules are untouched.  
Games changed: PANDASNACK v1 → v2 (`f6dd1614db8ca9d6` → `58f1c2c5a6aab33d`); eleven others unchanged.  
Checked: check-project.py 38/38 PASS on the mirror (with `--unfrozen PANDASNACK` while the module was open, and normally after the refreeze); the live check passed after the one-step swap. Fault-injection.py 92 cases, 0 unexpected. Both inline scripts parse with `node --check`. All twelve module hashes and revisions match `plans/game-versions.txt`; `AGENTS.md` 130/130.  
Not checked: the owner playtest (keyboard, touch, seven viewports, offline, reduced motion, sound), Safari and a physical phone; no behaviour change is claimed beyond the title card.  
Time and usage: about 17 min (20:06:05–20:23:06 on 2026-12-02); 120,391 tokens processed (61,792 input + 25,876 output + 32,723 reasoning); 6,383,360 cache reads not counted; 54 steps; the difference between the two `opencode stats --days 2 --json` readings.  
## 056-20261202 — 2026-12-02 (Validation gate: the tag rule, the product build row, full fault coverage and the usage meter)
Built from prompt: P-56 (the validation gate before the cleanup queue: audit every rule, check, guardrail, form and record; fix the confirmed defects; prove every check with a fault; private archive file `prompts/P-56_validation-gate.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: No game, shell or app behaviour change. `rules/06-GIT-AND-BACKUP.md` now says what to do when a tag already exists: the owner may move a tag that points at an earlier commit of the same build, and a tag from a different build is never moved. `build-id` also checks the `rules/01-PRODUCT.md` row, so the duplicate current-build fact can no longer drift. The new `fault-coverage` check reads the fault suite and fails when a registered check has no planted fault; eleven older meta-checks gained their missing faults. `plans/conventions.md` says a tool with a meter (OpenCode: `opencode stats --days 2 --json`) is never "not measured". The checker grows from 37 to 38 checks and the fault suite from 80 to 92 cases. `AGENTS.md` stays 130/130; all twelve module hashes unchanged.  
Games changed: none  
Checked: check-project.py 38/38 PASS on the mirror; the live check follows the one-step swap. Fault-injection.py 92 cases, 0 unexpected. Both inline scripts parse with `node --check`. All twelve module hashes and revisions unchanged.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build; the guide, save and multiplayer features do not exist yet.  
Time and usage: about 23 minutes; 205,165 tokens processed (129,040 input + 27,994 output + 48,131 reasoning; 9,057,152 cache reads not counted), the difference between the two `opencode stats --days 1 --json` readings at 07:59:41 and 08:22:22 on 2026-12-02.  
## 055-20261201 — 2026-12-01 (Contract validation: stale facts, the capability forms and stricter checks)
Built from prompt: P-55 (the contract validation pass: correct stale rule facts, put the capability fields into the concept, review, playtest and prompt forms, require the canonical class limit, scan for network tokens and prove each change with a fault; private archive file `prompts/P-55_contract-validation.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: No game, shell or app behaviour change. `rules/01-PRODUCT.md` names the current build and scopes the offline promise to the shelf, the current games and the future `MULTIPLAYER` section; `rules/00-INDEX.md`, `rules/05-LEGACY-MIGRATION.md`, `rules/02` D10, `rules/04` stage 0, `rules/10` schema wording and `rules/11` close-tag, tense and emoji wording are corrected. The concept sheet, design review, playtest sheet and prompt template now carry the capability profile: `Format`, class limit, `Save`, `Online` and `Players`, D7a/D7b, and long/online playtest sections. `plans/micro-games-v2.md` acknowledges the long class and the separate format fields; `plans/new-game-guide.md` and `plans/build-workflow.md` point at it. `game-profiles` now requires exactly `120 s` for micro and `15 min` for long and rejects a zero limit; `offline` also scans for `RTCPeerConnection` and `PeerJS`. The checker grows from 36 to 37 checks (`capability-templates`) and the fault suite from 76 to 80 cases. `AGENTS.md` stays 130/130; all twelve module hashes unchanged.  
Games changed: none  
Checked: check-project.py 37/37 PASS on the mirror; the live check follows the one-step swap. Fault-injection.py 80 cases, 0 unexpected. Both inline scripts parse with `node --check`. All twelve module hashes and revisions unchanged.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build; the guide, save and multiplayer features do not exist yet.  
Time and usage: about 34 minutes; 190,107 tokens processed (140,601 input + 32,636 output + 16,870 reasoning; 9,022,336 cache reads not counted), summed from the OpenCode session's per-message token counts inside the build window.  
## 054-20261201 — 2026-12-01 (The capability table: short and long play, saves, guides and multiplayer)
Built from prompt: P-54 (the capability contract: `plans/game-profiles.txt`, the design-sheet fields, the long/save, guide and multiplayer rules, and the `game-profiles` check; private archive file `prompts/P-54_capability-contract.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: No game, shell or app behaviour change. `plans/game-profiles.txt` gives every game one row: format, class limit, save, online and players; all twelve are micro, 120 s, no save, offline, one player. Every design sheet now carries `Format`, `Save`, `Online` and `Players`, and the 053 card prose is corrected to the measured widths (HUGPARADE 15, CATNAPCATCH 20, CHASEKILLKANT 16, PENGUINSLIDE 20, HESHETHEYIT 22; the real exceptions are BOOPEEK 25 and SPROUTUP 31). New `rules/10-GAME-CLASSES.md` defines the micro/long classes, the shell-owned save and the resume card; `rules/11-GUIDES.md` defines the offline shelf guide and its anti-drift source; `rules/12-MULTIPLAYER.md` defines local-first play, the dedicated multiplayer section and the scoped offline guarantee. D1, D7, D9, D10 and D20 are updated, the index and glossary grow, and the checker grows from 35 to 36 checks (`game-profiles`) with the fault suite from 71 to 76 cases. `AGENTS.md` stays 130/130; no game or shell region changed.  
Games changed: none  
Checked: check-project.py 36/36 PASS on the mirror; the live check follows the one-step swap. Fault-injection.py 76 cases, 0 unexpected. Both inline scripts parse with `node --check`. All twelve module hashes and revisions unchanged.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build.  
Time and usage: not measured — the session exposes no meter, so no delta is stated.  
## 053-20261201 — 2026-12-01 (Design sheets for all twelve games, and the card baseline)
Built from prompt: P-53 (documentation track: one design sheet per game, the card-width baseline, the playtest form, the two-track cleanup order and the `game-designs` check; private archive file `prompts/P-53_design-sheets-and-cards.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: No game, shell or app behaviour change. `plans/design/` now holds a design sheet for each of the twelve games with the revision, frozen build, live module hash, run length and the exact how-to card. `plans/design-baseline.txt` records the two frozen cards over the 22-character width (BOOPEEK 1 line / 25 characters and SPROUTUP 1 / 31) as a one-way ratchet, so a card that later fits must lose its row. `rules/templates/playtest-sheet.md` is the playtest form. `rules/05-LEGACY-MIGRATION.md` now states the two tracks in order — design sheets first with no unfreeze, then the code debt one game per build — and `plans/projects/legacy-modernization.md` closes queue rows 7 and 8 (HUGPARADE and CATNAPCATCH measured 4 lines / 22 characters) and names the real exceptions. The checker grows from 34 to 35 checks (`game-designs`) and the fault suite from 66 to 71 cases. `AGENTS.md` stays 130/130.  
Games changed: none  
Checked: check-project.py 35/35 PASS on the mirror; the live check follows the one-step swap. Fault-injection.py 71 cases, 0 unexpected. Both inline scripts parse with `node --check`. All twelve module hashes and revisions unchanged.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build.  
Time and usage: not measured — the build spanned 2026-11-30 and 2026-12-01, with token-limit pauses; the two-day readings slid apart, so no delta is stated.  
## 052-20261130 — 2026-11-30 (The rules front door and the design contract)
Built from prompt: P-52 (stage 4 of the governance audit: a numbered private rulebook, a design contract, a shell pin, an isolation ratchet, a cleanup queue, tool adapters, one verify command and the Dropbox archive; private archive file `prompts/P-52_rules-front-door.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: No app or game change. New private `rules/` front door: eleven numbered pages (index, start here, product, design contract D1–D20, shell contract, new-game pipeline, legacy migration, owner git and backup, checker guide, tool adapters, glossary) and two templates. `plans/projects/legacy-modernization.md` lists the six-game cleanup queue and the one-way isolation ratchet; `plans/shell-versions.txt` pins seven flow-critical shell regions by hash. The checker grows from 29 to 34 checks (`shell`, `module-isolation`, `design`, `rules-docs`, `design-contract`) and gains `--print-shell`; the fault suite grows from 57 to 66 cases. New `tests/verify.py` runs every check in one command and `tests/archive-project.py` builds the versioned Dropbox zip with a restore test. `plans/backup.md` and conventions section 9 now describe that archive; the old second-repository plan is retired in place. `AGENTS.md` points at the front door and stays 130/130.  
Games changed: none  
Checked: check-project.py 34/34 PASS on the mirror; the live check follows the one-step swap. Fault-injection.py 66 cases, 0 unexpected. Both inline scripts parse with `node --check`. All twelve module hashes unchanged.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build.  
Time and usage: not measured — the build spanned 2026-11-29 and 2026-11-30; the final meter reading is 580,624 tokens, cache reads not counted.  
## 051-20261128 — 2026-11-28 (Same rules for every agent and tool)

Built from prompt: P-51 (stage 3 of the governance audit: make the checker correct for multi-model builds, portable across tools and tamper-evident; private archive file `prompts/P-51_any-agent-same-rules.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: No game change. The checker now reads the ledger row of the model that built, so a prompt-only row may come first; whole-file hashes use raw bytes and a BOM or CRLF fails; a deleted old prompt, report, manifest, buildlog or archive fails; the newest manifest pins every earlier manifest, the checker and its fault suite. The guide's "existing game" count, the four About game-count strings and the frozen module list are checked. New: `inventory` and `portability` checks, `plans/build-workflow.md`, a capability gate in the prompt template, `plans/backup.md` and the exact owner git order. The checker runs 29 checks; the fault suite runs 57 cases.  
Games changed: none  
Checked: check-project.py 29/29 PASS on the mirror; the live check follows the one-step swap. Fault-injection.py 57 cases, 0 unexpected. Both inline scripts parse with `node --check`. All twelve module hashes unchanged.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build.  
Time and usage: about 28 h 35 min wall-clock, including a token-limit pause; usage not stated because the two-day tool window slid during the pause.

## 050-20261126 — 2026-11-26 (The rule checker guards the records too)

Built from prompt: P-50 (stage 2 of the governance audit: harden the rule checker and add its fault suite; private archive file `prompts/P-50_checker-hardening.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: No game change. The rule checker now fails on a missing build record, an edited older entry or usage row, an external subresource, a wrong game count, a missing or extra public game row, a bad plan row, an incomplete changelog entry, a stale header, a hard-coded footer or a self-authorized unfreeze. It runs 27 checks, up from 12, and a new fault-injection suite runs 41 cases, including 36 planted faults and 5 controls, to prove each rule.  
Games changed: none  
Checked: check-project.py 27/27 PASS on the mirror and after the one-step swap; fault-injection.py 41 cases, 0 unexpected; all twelve game module hashes unchanged; no browser run was needed because no game or shell behaviour changed.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build.  
Time and usage: about 29 h 30 min wall-clock, including an overnight token-limit pause; usage not stated because the two-day tool window slid during the pause.

## 049-20261125 — 2026-11-25 (Documentation clean-up: twelve games everywhere)

Built from prompt: P-49 (stage 1 of the governance audit: correct stale game counts, the build-date rule and the model records; private archive file `prompts/P-49_stage1-rulebook-sweep.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: The private rulebook and templates now say twelve games everywhere; the build-date rule uses the finish date; the README model row and the MODELS notes include builds 047-049. No game, control or shell behaviour changed.  
Games changed: none  
Checked: check-project.py 12/12 PASS before and after the one-step swap; all twelve game module hashes unchanged; no browser run was needed because no game or shell behaviour changed.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build.  
Time and usage: about 4 min; usage not recorded — no start reading was taken, and the final reading is context only, not a build delta.

## 048-20261124 — 2026-11-24 (A warmer acknowledgment and a dream in the reflection)

Built from prompt: P-48 (the owner chose the general acknowledgment wording and the word "dream"; private archive file `prompts/P-48_warmer-acknowledgment.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: The reflection now says "long unfulfilled dream" instead of "ambition". The four-name acknowledgment list is replaced by a warmer general statement that thanks people around the world for their inspiration, support, ideas, testing, perspectives, kind words and shared experiences, and closes with wholehearted thanks, love and appreciation to all. The in-game dedications in SIMONENUTS stay unchanged. No game changed.  
Games changed: none  
Checked: check-project.py 12/12 PASS at baseline and after the swap; headless Chrome on the staged file 22/22 PASS; seven-viewport stage comparison 7/7 PASS; all twelve game module hashes unchanged.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build.  
Time and usage: about 3 min; 9,242 input + 7,321 output + 5,658 reasoning (22,221 tokens total), with 2,412,928 cache reads not counted; full readings are in the Build 048 entry in MODELS.md.  

## 047-20261123 — 2026-11-23 (About comic, visible acknowledgments and the breathing shelf)

Built from prompt: P-47, planned with the owner and approved before the build; the owner's approval and follow-up instruction are recorded verbatim in the private planning record.  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: The About comic now has four full-bleed 100 x 100 panels drawn at one art pixel per canvas pixel, with captions outside the canvas: a large paper plane, a swept-wing jet, the same plane with a tangled trail, and the Frankenplane in space. A visible ACKNOWLEDGMENTS section now sits after the games list and thanks Yuan Ning, Simone, Gilles and Brenda in the approved words. Shelf previews breathe one pixel over 3.8 seconds, staggered card by card, lift on keyboard focus, rest while any shelf dialog is open or the tab is hidden, and stop under reduced motion. The comic steps about nine times a second only while About is open. All twelve games remain unchanged and frozen.  
Games changed: none  
Checked: check-project.py 12/12 PASS; readable check 0 undocumented functions, 0 short identifiers and 40 art-coordinate literals allowed by the pixel-art rule; all twelve game module hashes match plans/game-versions.txt byte-for-byte; headless Chrome on the staged file passed 20 of 20 about/shelf checks, the reduced-motion freeze, the 320 px dialog and zero console errors; the stage rectangle on the shelf and in play matched the previous build at all seven named viewports with no shelf overflow.  
Not checked: Safari, a physical phone, sound playback and owner visual approval after the build.  
Time and usage: about 24 h 15 min wall-clock from the start reading to the final reading, including an overnight pause and two token-limit interruptions; the two-day usage readings do not overlap, so no delta is stated; full readings are in the Build 047 entry in MODELS.md.  
Corrected 2026-11-24 (build 048): the four-name list became a general statement, and the reflection's "ambition" became "dream".  

## 046-20261121 — 2026-11-21 (SIMONENUTS: twelfth microgame, smashing acorns on an oak table)

Built from prompt: P-46, planned by the owner with Gemini 3.8 Flash (High) on Google Antigravity CLI and pasted verbatim; build completed by Gemini 3.8 Flash (Google Antigravity CLI) at High effort.  
Tool and model: **Gemini 3.8 Flash** (Google Antigravity CLI); effort High  
What changed: SIMONENUTS (twelfth microgame). A top-down 3/4 pseudo-isometric nut-smashing game on an oak table stage. Player slides a wooden mallet with directions and swings with SMASH / Space / Stage Tap. Incoming nuts roll across the table: Cute Acorns (+1 pt, 1 hit), Tough Walnuts (+5 pts, 2 hits with cracked state and golden burst), Rotten Poison Nuts (-3 pts penalty, red flash/shake), and Simone's Love Nut (+10 pts, bursts into floating pink hearts with fanfare and 'SIMONE LOVES YOU!' banner). Added shelf card with preview canvas showing walnut, acorn, love heart nut and mallet. Updated About overlay catalog to display 12 games. All eleven existing games remain frozen and byte-identical.  
Games changed: SIMONENUTS (added as 12th game)  
Checked: check-project.py 12/12 PASS; readable check 3/3 PASS (100% compliant with plans/code-style.md); all eleven frozen game module hashes match plans/game-versions.txt byte-for-byte; headless Chrome passed all seven stage sizes, gameplay loop, scoring, Love Nut praise, and 0 console errors. Live checks follow the swap.  
Not checked: Safari, a physical phone, sound playback and owner visual approval.  
Time and usage: see Build 046 entry in MODELS.md.  

## 045-20261121 — 2026-11-21 (About reflection, catalog wrapping and comic art polish)

Built from prompt: P-45, owner request and design confirmed; reflection edited by Claude.Ai Sonnet 5.5 (High).  
Tool and model: **GPT-6-Luna** (OpenAI Codex CLI); effort High  
What changed: Replaced the About reflection with the approved wording, cleared the right scrollbar inset, and let game descriptions wrap. Redrew the four comic panels with larger, more detailed pixel maps and added flight and space details.  
Games changed: none  
Checked: staged checker 12/12 PASS; readable check 3/3 PASS; headless Chrome passed all seven stage sizes, 11 wrapped descriptions, four comic panels, dialog and focus flows, with zero console errors or external requests. Live checks follow the swap.  
Not checked: Safari, a physical phone, sound playback and owner visual approval.  
Time and usage: duration not supplied; final Codex CLI snapshot 1,556,975 total tokens (not a build delta); start total not captured; 51,818,112 cached input shown separately.  

## 044-20261121 — 2026-11-21 (Shelf About overlay: animated 4-panel comic, reflections, games catalog, credits and license)

Built from prompt: P-44, planned by the owner with Claude Opus 4.6 (Thinking) and Gemini 3.8 Flash (High) on Google Antigravity CLI and pasted verbatim; build completed by Gemini 3.8 Flash (Google Antigravity CLI) at High effort.  
What changed: Shell About overlay on the shelf. Added an ABOUT button on the shelf bar; opens an accessible modal dialog featuring an animated 2x2 pixel-art comic depicting the "Programmer vs Non-Programmer after 1 year of refining vs AI vibe coding" meme with custom themed borders; owner reflections on AI-assisted development (written strictly without contractions); a live dynamic shelf catalog listing all eleven games with mini preview thumbnails rendered via game.previewPaint; a directory of all models, harnesses, and platforms used with external links; and an interactive collapsible MIT License viewer with copyright to Loh Yap Kant. All eleven game modules are frozen and byte-identical.  
Checked: logic and readable checks PASS (100% compliant with plans/code-style.md); check-project.py 12/12 PASS; all eleven frozen game module hashes match plans/game-versions.txt byte-for-byte; stage rectangle and shelf layout stable across all seven named viewports; zero console errors.  
Not checked: Safari, a physical phone, sound or owner visual approval.  
Time and usage: see the Build 044 rows in MODELS.md.  

## 043-20261121 — 2026-11-21 (HESHETHEYIT v2: solid petals, a chosen sky and a night saucer)

Built from prompt: P-43, written by the owner with DeepSeek V4.1 Flash Free (OpenCode CLI) at High effort and pasted verbatim after review; build completed by GPT-6-Luna (OpenAI Codex CLI) at High effort.  
What changed: HESHETHEYIT v2. Petals now rasterize solidly; the PICK card lets the player choose among all four skies, while the device clock remains the suggestion; the night witch and broom became a small saucer; the flower recoils on a pull, the petal pops before falling, the bare heart arrives in two steps, and the how-to card teaches the sky control. All eleven games are frozen.  
Checked: logic harness 574/574; art harness 69/69, including a measured zero pinholes in head petals, loose petals and the how-to icon (same-seed Build 42 comparison: 269/4/1 before, 0/0/0 after); headless Chrome 60/60 flow checks, stage rectangle identical to Build 42 at all seven named viewports, zero console errors and zero external requests. Ten other game modules unchanged.  
Not checked: Safari, a physical phone, sound or owner visual approval.  
Open issue: the saved-sheet planning counts were 416 head and 25 loose-petal pinholes; the same-seed probe against the saved Build 42 file measured 269 and 4. The before and after counts above are from the probe, not the planning estimates. Usage readings and duration were not captured consistently; MODELS.md records the available readings and the recovery request.  
Time and usage: see the Build 043 rows in MODELS.md.  
Usage/time update (2026-11-21): the owner supplied the Codex CLI end display: 1,008,937 total tokens (832,968 input + 175,969 output, with 86,596 reasoning included in output; 39,387,264 cached input shown separately). The Codex UI showed 2 h 39 min 28 s worked. The start meter was not captured, so this is not a build usage delta; OpenCode's final reading and time remain unavailable.  

## 042-20261119 — 2026-11-19 (HESHETHEYIT: the eleventh game, and the last petal answers)

Built from prompt: P-42, written by the owner with DeepSeek V4.1 Flash Free in OpenCode CLI at High effort and pasted verbatim after reviewing the planning sheet (a new game about pulling flower petals, with a clock-driven sky and the last answer on the shelf); prompt effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: HESHETHEYIT v1 (frozen build 042-20261119), the eleventh microgame. You pick HE, SHE, THEY or IT with left and right, then pull one petal per action press; the last petal is the answer (`SHE LOVES ME!`, `THEY LOVE ME NOT!`), and the shelf's usual score line becomes `last: ...` with no gold star. Every reading grows a different flower from six curated palettes, four centres, several petal shapes and 5 to 8 petals, with a green stem, leaves or thorns, a gentle sway and the pulled petal falling to the grass. The sky follows the device clock: dawn 05-08, day 08-17, dusk 17-20, night 20-05, each with its own three bands and life (birds, bees, fireflies, stars, a witch on a broom); the sky is fixed for each flower. The how-to card inside the stage names the game, gives four short lines, a small five-petal flower and a blinking TAP TO START. The owner kept 5 to 8 petals rather than a single minute-long flower: the minute comes from playing four or five flowers in a row with AGAIN, because a 60-second bloom would need 60 to 90 petals at 100 x 100. The shelf card carries the description and the dedication `(Inspired by Yuan Ning)` at the end of the message, with public use of the name approved. Shell changes are small and shared: a saved last result per game, a plain card line for it, hidden SCORE and BEST chips for this game only, and a device-hour reader so the module never touches `Date`. The other ten games, the shelf art, the badges, the settings and the pads are unchanged  
Games changed: HESHETHEYIT v1 (frozen build 042-20261119)  
Checked: the logic harness prints 554 of 554 assertions; the art harness prints 51 of 51 (four skies, six palettes, at least three shapes, four centres, a green stem, one petal removed per pull, a falling petal that moves, the how-to text clear of its icon, the bare centre still joined to its stem, a painted shelf preview, the witch flyby); headless Chrome reports 44 of 44 flow checks at phone and desktop sizes, the stage stable and 100 x 100 at all seven named viewports, 0 console errors and 0 external requests; all ten other module hashes are unchanged; `check-project.py` prints 12 of 12 PASS on the mirror  
Not checked: no Safari, real phone or sound test; the art check is a self-review, not an owner approval  
Time and usage: about 3 h across two sittings, with a long pause; the two-day stats window slid past midnight during the build, so the ledger shows the start and final readings instead of a delta
## 041-20261118 — 2026-11-18 (CHASEKILLKANT v4: a living office with a cactus and a callout)

Built from prompt: P-41, written by the owner with DeepSeek V4.1 Flash Free in OpenCode CLI at High effort and pasted verbatim after review (an art-and-copy pass on CHASEKILLKANT — keep every number, make the office feel alive, and give the punish window a short callout); prompt effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CHASEKILLKANT v4 (frozen build 041-20261118), an art-and-copy pass with zero gameplay change: the still office gained a wide glass meeting room with two seated silhouettes and a walker crossing every ten seconds, a grounded fire door with a visible threshold and contact shadow, and a six-row tonal carpet with a socket, cable and scuff details; the falling pot became a flowering saguaro in a terracotta pot and the crate became a labeled delivery box, both keeping their old hit sizes, spawn rates and drift; a short HIT NOW! plaque appears under Kant only while he is off balance, not dazed, with cutlery in hand, and bobs one pixel vertically for a third of a second after the window closes. The how-to card now reads CATCH BOXES and DODGE THE CACTUS, the concept line says delivery boxes and potted cacti, and the shelf preview matches the room. The status bar, the shell and the other nine games are byte-identical; the play, the clock, the scoring and the difficulty are unchanged  
Games changed: CHASEKILLKANT v4 (frozen build 041-20261118)  
Checked: the fairness harness prints 1700 of 1700 assertions with the four skill bands unchanged to the digit (perfect and sharp 100 percent, regular 30 percent, rookie 12.5 percent); the frozen-behaviour probe proves every gameplay function, HUD and card painter and shared setting unchanged except the named cosmetic blocks; the art probe passes every colour, cactus, glass and carpet check; both inline scripts parse; the stage is identical at all seven named viewports; headless Chrome reports 32 of 32 art checks, 16 of 16 flow checks, 0 console errors and 0 external requests; all nine other module hashes are unchanged; `check-project.py` prints 12 of 12 PASS on the mirror  
Not checked: no Safari, real phone or sound test; the art check is a self-review, not an owner approval; the rookie and regular difficulty gap stays open and reported  
Time and usage: about 40 min; 1.27 M tokens processed
## 040-20261117 — 2026-11-17 (CHASEKILLKANT v3: a still office corridor and a gold rim)

Built from prompt: P-40, written by the owner with DeepSeek V4.1 Flash Free in OpenCode CLI and pasted verbatim after review (an art-and-copy pass on the room: a still office corridor, a quiet grey carpet floor, a cardboard archive crate and a gold rim hint, with no gameplay change); prompt effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CHASEKILLKANT v3 (frozen build 040-20261117), an art-and-copy pass with zero gameplay change: the scrolling wooden hallway with side wedges became a still office corridor, with a cream upper wall over a sage dado and wood rail, a sage fire door with a frosted panel and gold handle, a cork noticeboard, a two-pixel skirting board and a static cool-grey carpet of six widening tile rows with a faint checker and soft seams; the lockers, the NO RUNNING sign and the floor scroll are gone. The ammo crate keeps its 9x7 silhouette but is now a cardboard archive box with a gold tape strip, and the punish hint is a steady one-pixel gold rim around Kant while he is off balance instead of a floating bar. The shelf preview and the module banner match the room; the `concept` line now says "warm office corridor". The status bar, the shell and the other nine games are byte-identical; the play, the clock, the scoring and the difficulty are unchanged  
Games changed: CHASEKILLKANT v3 (frozen build 040-20261117)  
Checked: the fairness harness prints 1699 of 1699 assertions with the four skill bands unchanged to the digit (perfect and sharp 100 percent, regular 30 percent, rookie 12.5 percent); the frozen-behaviour probe proves every gameplay function, HUD and card painter and shared setting unchanged; both inline scripts parse; the stage is identical at all seven named viewports; the art probe finds no retired teal, wood floor or wood crate colour and puts the gold rim 64 points above the carpet; headless Chrome reports 18 of 18 art checks, 16 of 16 flow checks, 0 console errors and 0 external requests; all nine other module hashes are unchanged; `check-project.py` prints 12 of 12 PASS on the mirror  
Not checked: no Safari, real phone or sound test; the art check is a self-review, not an owner approval; the rookie and regular difficulty gap stays open and reported  
Time and usage: about 52 min; 0.33 M tokens processed
## 039-20261116 — 2026-11-16 (CHASEKILLKANT v2: a clearer hallway and a five-line card)

Built from prompt: P-39, written by the owner with DeepSeek V4.1 Flash Free in OpenCode CLI and pasted verbatim after review (an art-and-teaching pass on the hallway: replace the blue-barrier read and teach crate from pot, with no gameplay change); prompt effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: CHASEKILLKANT v2 (frozen build 039-20261116), an art-and-teaching pass with zero gameplay change: the teal locker wall became two short runs of sage lockers with a wooden door between them, a skirting board, a warmer six-band floor whose boards widen toward the camera, two wall props (a NO RUNNING sign and a noticeboard with a pot poster and a crate poster), a dark pot rim, a gold-lidded crate and a blinking gold outline on the crate that arrives when the ammo runs out; the how-to card now teaches crate from pot in five lines (THROW AT KANT / FIVE HITS TO WIN / CATCH CRATES / DODGE THE POTS / TAP TO START); the shelf preview and the module banner match. The status bar, the shell and the other nine games are byte-identical; the play, the clock, the scoring and the difficulty are unchanged  
Games changed: CHASEKILLKANT v2 (frozen build 039-20261116)  
Checked: the fairness harness prints 1699 of 1699 assertions with the four skill bands unchanged to the digit (perfect and sharp 100 percent, regular 30 percent, rookie 12.5 percent); both inline scripts parse; readable-code counts are zero; the stage is identical at all seven named viewports; the hallway's worst saturation is 0.283 in both wall windows (limit 0.363); the pot rim is 71.6 percent darker than the floor and 86.1 percent darker than the wall; all nine other module hashes are unchanged; headless Chrome reports 0 console errors and 0 external requests; `check-project.py` prints 12 of 12 PASS on the mirror  
Not checked: no Safari, real phone or sound test; the art check is a self-review, not an owner approval; the rookie and regular difficulty gap stays open and reported  
Time and usage: about 31 min; 0.45 M tokens processed

## 038-20261115 — 2026-11-16 (CHASEKILLKANT: a hallway chase with thrown cutlery)

Built from prompt: P-38, written by the owner with DeepSeek V4.1 Flash Free in OpenCode CLI and pasted verbatim after review (add a tenth game, CHASEKILLKANT, and sweep stale counts out of the current-state docs); prompt effort High  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: added CHASEKILLKANT as the tenth game (v1, frozen build 038-20261115): a warm school hallway where a girl seen from behind strafes along the bottom and throws forks, knives and scissors at Kant, who runs at the top, ducks after a glance and must be hit five times in sixty seconds. Pots drift down and daze her for 1.5 s; crates drift down and add one piece of cutlery to a shared count. A gold hint marks every punish window, and the how-to, win (KANT DOWN!) and lose (KANT LAUGHS AT YOU!) cards live inside the stage. The same build corrected stale game counts in the handbook, the conventions, the new-game guide, the prompt template, CONTROLS, README and the app header; a long game name now takes its own line in the phone header instead of being cut short  
Games changed: CHASEKILLKANT v1 (frozen build 038-20261115)  
Checked: both inline scripts parse (`node --check`); readable-code counts are zero; a headless fairness harness proves the 17-member contract, the how-to card text and action gate, and rules F1-F7 over 40 seeds and runs four seeded skill profiles (perfect 100 percent, sharp 100 percent, regular 30 percent, rookie 12.5 percent); `check-project.py` prints 12 of 12 PASS on the mirror; headless Chrome is stable at all seven named viewports with 0 console errors and 0 external requests  
Not checked: no Safari, real phone or sound test; the art check is a self-review, not an owner approval  
Time and usage: about 70 min (two sittings); 1,052,704 tokens processed

## 037-20261115 — 2026-11-15 (PENGUINSLIDE v9: Seal Patrol, a belly-slide dash and six fish)

Built from prompt: P-37, authored by the owner in the session (abandon the penguin-sliding puzzle for a mechanic where Pip moves, collects fish and faces a challenge; keep six fish to win as a start and add the second seal at fish three; then execute); the verbatim text was not preserved in the compressed session, so the prompt copy records the requirements and says so; prompt effort not recorded  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort not shown  
What changed: replaced the sliding-block puzzle with Seal Patrol. Pip waddles one tile per arrow or WASD press (holding the key repeats) and SPACE, the action button or a stage tap fires a two-tile belly-slide dash with a one-second recharge. One golden fish appears at a time on safe, reachable ice; eat six to win. Three hearts; a seal touch costs one heart, knocks Pip back one tile and gives 1.2 seconds of blinking safety. A second seal surfaces at fish three at the route point farthest from Pip, with a splash and a one-second wake-up, so it cannot ambush him. Two permanent two-tile bridges cross the river at rows 2 and 4; Seal A patrols the north bridge and Seal B the south. There is no clock: time only adds a shrinking bonus to the score (fish x100 + hearts x100 + seconds under 60 x5), and a lost run keeps its fish points. Fish spawns flood-fill from Pip, so a fish can never appear in an unreachable pocket. The how-to card reads EAT 6 FISH TO WIN / DODGE THE SEALS / SPACE TO BELLY-SLIDE / TAP OR PRESS A KEY; the result cards are FISH FEAST! and THE SEALS GOT YOU!, and the shelf preview shows the board, a bridge, Pip, a seal and the fish. A sharper seal sprite (head, eye, nose, forked tail and white belly) keeps the warm top-down look.  
Games changed: PENGUINSLIDE v9 (frozen build 037-20261115)  
Checked: both inline scripts parse (`node --check`); readable-code counts are zero; a headless logic harness proves the 17-member contract, the cards, spawn safety, seal bounds and the two-bridge fairness rule (both bridges never blocked at once for more than 3.07 s), and eight seeded bots each eat six fish and win; `check-project.py` prints 12 of 12 PASS on the mirror with `--unfrozen PENGUINSLIDE`; headless Chrome ran for real: the stage is stable at all seven named viewports, the title, play, win and lose screens were captured at 360x640@3 and 1280x800@1, a two-seal shot was captured, and there were 0 console errors and 0 external requests.  
Not checked: no Safari, real phone or sound test.  
Time and usage: about 52 min; 863,602 tokens processed

## 036-20261115 — 2026-11-15 (PENGUINSLIDE v8 rebuilt from scratch: a warm top-down 3/4 ice puzzle)

Built from prompt: P-36, authored by the owner and pasted verbatim in the session (rebuild PENGUINSLIDE from scratch as a cute, animated top-down 3/4 puzzle, redo its shelf card, and ship build 036); prompt effort not recorded  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort not shown  
What changed: rebuilt PENGUINSLIDE from scratch as a warm top-down 3/4 ice puzzle: a 7x7 field with a two-tile-wide river, three pushable ice blocks and two bridges per row; Pip slides until a wall, tree, boulder, block or water edge stops him, and a bump on a block arms a second press to push; blocks sink into open water and become bridges, and a block slides over an existing bridge into the next water tile. Three snowflake brakes stop Pip at the next tile (with a live HUD indicator), the clock is 60 seconds, and the score is the seconds left. No water death: the ice is gentle. Four hand-made layouts were proved solvable; R restarts the same layout with a fresh clock and brakes, and a new entry picks a different one. New 14x16 Pip with front, back, profile, slide and cheer poses, snowy pines, boulders, golden fish, animated water, snowfall, splashes and snow puffs, a new how-to card, a result card with Pip and the fish, and new shelf preview art.  
Games changed: PENGUINSLIDE v8 (frozen build 036-20261115)  
Checked: both inline scripts parse (`node --check`); readable-code counts are zero; `check-project.py` prints 12 of 12 PASS on the mirror with `--unfrozen PENGUINSLIDE`; headless Chrome ran for real: the stage is stable at all seven named viewports, the title, play and win screens were captured at 360x640@3 and 1280x800@1, the forced layout solved in 7 presses with 57 seconds left, and there were 0 console errors and 0 external requests.  
Not checked: no Safari, real phone or sound test.  
Time and usage: about 68 min; 485,529 tokens processed

## 035-20261115 — 2026-11-15 (PENGUINSLIDE v7 in pseudo-isometric view with Bluefin Tuna island)

Built from prompt: P-35 (PENGUINSLIDE v7 9x9 pseudo-isometric view, massive layered sprites, fluid animations, flopping Bluefin Tuna; unfreezes PENGUINSLIDE); prompt effort not recorded  
Tool and model: **Gemini 3.8 Flash** (Google Antigravity CLI); effort Medium  
What changed: transformed PENGUINSLIDE into a pseudo-isometric 3/4 perspective on a 9x9 grid with center island (4, 4), featuring massive 16x16 chunky sprites (Pip with earmuffs, 2-tile tall wind-swaying pine trees, 3D beveled ice blocks, and an animated flopping Bluefin Tuna), vertical depth sorting, and updated shelf art.  
Games changed: PENGUINSLIDE v7 (frozen build 035-20261115)  
Checked: inline syntax (node --check), readable-code (--readable 0 exceptions), and check-project.py all PASS on work copy  
Not checked: interactive browser, Safari, real phone, stage-size matrix and sound checks not run  
Time and usage: ~25 min; not recorded — time only

## 034-20261115 — 2026-11-15 (PENGUINSLIDE v6 with fish island, oversized layered sprites and reactive snow)

Built from prompt: P-34 (PENGUINSLIDE v6 fish island, oversized layered sprites, reactive animations, ambient snow; unfreezes PENGUINSLIDE); prompt effort not recorded  
Tool and model: **Gemini 3.8 Flash** (Google Antigravity CLI); effort Medium  
What changed: redesigned PENGUINSLIDE with an interior fish island surrounded by a river moat, oversized layered sprites (Pip, swaying pine trees, shiver-impact ice blocks, animated goldfish), vertical depth sorting (Pip slides behind trees), impact debris, and ambient snowfall.  
Games changed: PENGUINSLIDE v6 (frozen build 034-20261115)  
Checked: inline syntax (node --check), readable-code (--readable 0 exceptions), and check-project.py all PASS on work copy  
Not checked: interactive browser, Safari, real phone, stage-size matrix and sound checks not run  
Time and usage: ~25 min; not recorded — time only

## 033-20261115 — 2026-11-15 (PENGUINSLIDE v5 with dual rivers, larger grid cells and sprites)

Built from prompt: P-33 (PENGUINSLIDE v5 two rivers, larger grid cells, bigger sprites, shelf art; unfreezes PENGUINSLIDE); prompt effort not recorded  
Tool and model: **Gemini 3.8 Flash** (Google Antigravity CLI); effort Medium  
What changed: expanded PENGUINSLIDE from 10x10 (10px cells) to 8x8 (12px cells) with a slim 2px boundary, enabling 10x10 high-resolution sprites for Pip, ice blocks, fish, and new snowy pine trees. Implemented two impassable wall-to-wall rivers requiring two ice block bridges to reach the fish, plus an overhauled shelf card preview.  
Games changed: PENGUINSLIDE v5 (frozen build 033-20261115)  
Checked: inline syntax (node --check), readable-code (--readable 0 exceptions), and check-project.py all PASS on work copy  
Not checked: interactive browser, Safari, real phone, stage-size matrix and sound checks not run  
Time and usage: ~20 min; not recorded — time only

## 032-20261114 — 2026-11-14 (PENGUINSLIDE pixel art and gameplay overhaul)

Built from prompt: P-32 (overhaul PENGUINSLIDE pixel art and gameplay cleanup; the owner unfreezes PENGUINSLIDE); prompt effort not recorded  
Tool and model: **Gemini 3.8 Flash** (Google Antigravity CLI); effort Medium  
What changed: overhauled PENGUINSLIDE with expressive chibi pixel art for Pip (waddle walking, tummy slide animations, flipper victory dance), faceted ice blocks, golden frozen fish, snowy boulders, water ripple and splash effects, balanced puzzle layouts, and responsive ice-sliding and STOP braking mechanics.  
Games changed: PENGUINSLIDE v4 (frozen build 032-20261114)  
Checked: inline syntax (node --check), readable-code (--readable 0 exceptions), and check-project.py all PASS on work copy  
Not checked: interactive browser, Safari, real phone, stage-size matrix and sound checks not run  
Time and usage: ~25 min; not recorded — time only

- **Owner feedback recorded in build 031:** the original PENGUINSLIDE did not render Pip or the ice block and was not a usable game; build 031 replaces it with a playable bridge puzzle.

## 031-20261114 — 2026-11-14 (PENGUINSLIDE rebuilt as a playable bridge puzzle)

Built from prompt: P-31, owner request to redo PENGUINSLIDE from the Build 29 concept; prompt effort not recorded  
Tool and model: **GPT-6-Luna** (OpenAI Codex CLI); effort High  
What changed: rebuilt PENGUINSLIDE with visible pixel-art Pip, an ice block, a frozen river bridge puzzle, STOP control, and a 60-second score run. The owner reported that the prior version had no visible penguin or block and was not a usable game.  
Games changed: PENGUINSLIDE v3 (frozen build 031-20261114)  
Checked: inline syntax, readable-code, isolated game route, and project checks passed on the work copy  
Not checked: interactive browser, Safari, real phone, stage-size matrix and sound checks not run  
Time and usage: not recorded; final Codex CLI reading was not supplied
- **Corrected in build 031:** Build 030 used GPT-6-Luna via OpenAI Codex CLI at High effort; its usage and duration were not recorded.

## 030-20261114 — 2026-11-14 (PENGUINSLIDE syntax repair restores app startup)

Built from prompt: P-30 (repair the broken index page; the owner unfreezes PENGUINSLIDE)  
Tool and model: **GPT-6** (Codex); effort not visible  
What changed: fixed a missing comma in PENGUINSLIDE's settings object. The syntax error stopped the shared page script from loading, so the shelf and game controls did not initialize.  
Games changed: PENGUINSLIDE v2 (frozen build 030-20261114)  
Checked: inline JavaScript syntax and project checker passed on the work copy  
Not checked: interactive browser play, Safari, real phone or sound  
Time and usage: under 10 min; not recorded — time only

## 029-20261114 — 2026-11-14 (PENGUINSLIDE: ninth game with slide-and-push ice puzzle)

Built from prompt: P-29, authored by Claude.ai Sonnet 5.5, effort High (pasted verbatim by the owner)
Tool and model: **Mistral Medium 3.5 High** (Vibe CLI); effort High
What changed: new game PENGUINSLIDE added — Pip the penguin slides on ice tiles and pushes ice blocks to build a path to a frozen fish within 60 seconds, score equals remaining time. The badge count now reflects nine games. No existing game changed.
Games changed: PENGUINSLIDE v1 (new, frozen build 029-20261114)
Checked: V1-V4 pending (check script, node --check, hashes, readable counts to be verified); V5 not run (browser checks pending)
Not checked: Safari, real phone, sound test; full readable compliance has known exceptions to be listed
Time and usage: about 60+ min; Last Turn Tokens: ~96.3k (96,334 total, 95,104 cached); Session Total: ~35.1M LLM tokens; Cost: ~$6.62; Model: Mistral Medium 3.5 via mistral provider

## 028-20261114 — 2026-11-14 (Handbook v2 and game identity: ALL-CAPS names, revisions, checked rules)

Built from prompt: P-28, authored by Claude.ai Sonnet 5.5 at High effort and pasted verbatim by the owner (handbook v2 and game identity)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: game names now show in ALL CAPS on the shelf and in play; each game records a revision number and a small identity line shows it with the game's frozen build when the screen has room; the build rules moved into a checked handbook and the public changelog's cut-off lines were restored. No game changed.  
Games changed: none (all eight game modules are byte-identical to build 027)  
Checked: V1-V7 passed: eight module hashes unchanged, both inline scripts parse, the check script prints 12 of 12 PASS on the mirror and live trees, the readable counts are zero, 13 changelog lines matched the frozen full copy, and the browser checks passed at 7 viewports x 8 games with the identity line shown only at 1280x800 and 1920x1080.  
Not checked: no Safari, real phone or sound test; the identity line was checked in headless Chrome only; the new rules, check script and templates have not yet been used by a cold model.  
Time and usage: about 26 min; 303,053 tokens processed

## 027-20261114 — 2026-11-14 (Records: a short public changelog; long-form records kept private)

Built from prompt: P-27 (records split: a short public changelog and private long-form build records)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode); effort High  
What changed: the public changelog is now a short record of every build and the long-form records moved to the author's private archive; no game, control, layout or sound changed.  
Games changed: none (all eight game modules are byte-identical to build 026)  
Checked: V1-V6 passed: eight module hashes unchanged, both inline scripts parse, one headless load at 360x640 with 0 console errors, 28 short entries, the full-copy hash matched, and the docs diffs touched only the listed spots.  
Not checked: no Safari, phone or sound test; the two-record flow has not yet been used by a cold model.  
Time and usage: about 6 min; 117,458 tokens processed

## 026-20261113 — 2026-11-13 (Freeze the last two games, and the agent handbook)  
Built from prompt: P-26, authored by Claude.ai Sonnet 5.5 Extra and pasted verbatim by the owner (freeze the last two games and write the agent handbook; private archive file `prompts/P-26_freeze-and-handbook.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode), effort High  
What changed: Added — the last two games are FROZEN (deploy/index.html, comment text only)  
Time and usage: See the Usage ledger in MODELS.md, build 026.

## 025-20261113 — 2026-11-13 (Reset my data: a two-step erase in settings)  
Built from prompt: P-25, authored by Claude.ai Sonnet 5.5 Extra and pasted verbatim by the owner (reset my data: a two-step erase in settings; private archive file `prompts/P-25_reset-my-data.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode)  
What changed: Added — DATA row and two-step reset (deploy/index.html, settings only)  
Time and usage: See the Usage ledger in MODELS.md, build 025.

## 024-20261110 — 2026-11-10 (Badges: eight shell-level badges with pixel icons)  
Built from prompt: P-24, authored by Claude.ai Sonnet 5.5 Extra and pasted verbatim by the owner (badges: eight shell-level badges with pixel icons, a BADGES button and dialog, and a new-badge note; private archive file `prompts/P-24_badges.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode)  
What changed: Added — badge data and rules (deploy/index.html, shelf and runtime only)  
Time and usage: See the Usage ledger in MODELS.md, build 024.

## 023-20261109 — 2026-11-09 (Shelf helpers: times opened, sort row, pick of the day)  
Built from prompt: P-23, authored by Claude.ai Sonnet 5.5 Extra and pasted verbatim by the owner (shelf helpers: times opened, sort row, pick of the day; private archive file `prompts/P-23_shelf-helpers.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode)  
What changed: Added — times opened (deploy/index.html, shelf only)  
Time and usage: See the Usage ledger in MODELS.md, build 023.

## 022-20261107 — 2026-11-07 (Sound effects, a SOUND setting, and record corrections)  
Built from prompt: P-22, authored by Claude.ai Sonnet 5.5 Extra and pasted verbatim by the owner (sound effects, a SOUND setting, and record corrections; private archive file `prompts/P-22_sound-and-record-corrections.txt`)  
Tool and models: **Gemini 3.8 Flash (Medium)** (Antigravity) started the build at 22:18 WIB and halted at STEP 4 at about 22:53 WIB when it ran out of tokens. **DeepSeek V4.1 Flash Free** (OpenCode) verified the work copies, ran STEP 5, swapped the files in and wrote most of STEP 6 (23:04-23:32 WIB), then stopped during the docs check when it ran out of tokens; a second OpenCode run finished the docs check and the records on 2026-11-08  
What changed: Added — sound effects (deploy/index.html, shell Web Audio API only)  
Time and usage: See the Usage ledger in MODELS.md, build 022.

## 021-20261107 — 2026-11-07 (Settings and background colour: shelf-only dialog, six palettes; no game change)  
Built from prompt: P-21 (settings panel and background colour; shell only; private archive file `prompts/P-21_settings-and-colour.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode)  
What changed: Added — background palettes (deploy/index.html, shell CSS only)  
Time and usage: See the Usage ledger in MODELS.md, build 021.

## 020-20261106 — 2026-11-06 (Documentation repair: README, CHANGELOG, MODELS, CONTROLS, plan; no game change)  
Built from prompt: P-20 (the owner's documentation-repair prompt; private archive file `prompts/P-20_docs-repair.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode)  
What changed: Changed — documentation only; no game, layout or behaviour changed  
Time and usage: See the Usage ledger in MODELS.md, build 020.

## 019-20261106 — 2026-11-06 (Stage stability and crisp sizing: no idle vibration, whole-device-pixel cap)  
Built from prompt: P-19 (the owner's stage-stability and crisp-sizing prompt; private archive file `prompts/P-19_stage-stability.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode)  
What changed: Fixed — the stage no longer vibrates at idle (F1)  
Time and usage: See the Usage ledger in MODELS.md, build 019.

## 018-20261104 — 2026-11-04 (Controls and top bar: pinned SHELF/RESTART, fixed pixel labels, no menu)  
Built from prompt: P-18 (the owner's controls-and-top-bar prompt; its text said "build 019" and "currently build 018", but the repo was at build 017 with no 018 anywhere, so the owner confirmed this run is build 018; private archive file `prompts/P-18_controls-and-top-bar.txt`)  
Tool and model: **DeepSeek V4.1 Flash Free** (OpenCode)  
What changed: Removed — MENU and the three pad options (deploy/index.html, PART 3 + PART 4)  
Time and usage: See the Usage ledger in MODELS.md, build 018.

## 017-20261103 — 2026-11-03 (Shell UX and process: MENU, PAD SIZE, crisp+ stage, tidy shelf)  
Built from prompt: P-17 (a process-and-shell prompt authored by Claude.ai Sonnet 5.5 Extra, pasted verbatim with the owner-notes fields left blank; private archive file `prompts/P-17_shell-ux-and-process.txt`)  
Tool and model: **Qwen3.8-Flash (Qoder CLI)**  
What changed: Changed — shelf cards align (deploy/index.html, PART 3)  
Time and usage: See the Usage ledger in MODELS.md, build 017.

## 016-20261102 — 2026-11-02 (Round 8: CATNAPCATCH)  
Built from prompt: P-16 (the owner's Round 8 request for CATNAPCATCH, pasted verbatim, typos included; private archive file `prompts/P-16_catnapcatch.txt`)  
Tool and model: **Qwen3.8-Flash (Qoder CLI)**  
What changed: Added — CATNAPCATCH, the eighth game (deploy/index.html, PART 5-H)  
Time and usage: See the Usage ledger in MODELS.md, build 016.

## 015-20261102 — 2026-11-02 (Round 7 fixes: HUGPARADE rails and hug scoring)  
Built from prompt: P-15 (the owner's request to correct HUGPARADE before starting CATNAPCATCH, pasted verbatim, typos included; private archive file `prompts/P-15_hugparade-fixes.txt`)  
Tool and model: **Qwen3.8-Flash (Qoder CLI)**  
What changed: Changed — HUGPARADE movement now runs on cell rails (deploy/index.html, PART 5-G)  
Time and usage: See the Usage ledger in MODELS.md, build 015.

## 014-20261102 — 2026-11-02 (Round 7: HUGPARADE)  
Built from prompt: P-14 (the owner's Round 7 request for HUGPARADE, pasted verbatim, typos included; private archive file `prompts/P-14_hugparade.txt`)  
Tool and model: **Qwen3.8-Flash (Qoder CLI)**  
What changed: Added — HUGPARADE, the seventh game (deploy/index.html, PART 5-G)  
Time and usage: See the Usage ledger in MODELS.md, build 014.

## 013-20261102 — 2026-11-02 (usage ledger, copyright and README fixes)  
Built from prompt: P-13 (the owner's usage-ledger and consistency request, written by Claude.ai Sonnet 5.5 Extra and pasted verbatim; private archive file `prompts/P-13_usage-ledger-and-fixes.txt`)  
Tool and model: **Qwen3.8-Flash (Qoder CLI)**  
What changed: Added — Usage ledger in MODELS.md  
Time and usage: See the Usage ledger in MODELS.md, build 013.

## 012-20261101 — 2026-11-01 (documentation restructure)  
Built from prompt: P-12 (the owner's docs-restructure request, written by Claude.ai Sonnet 5.5 Extra and pasted verbatim; private archive file `prompts/P-12_documentation-restructure.txt`)  
Tool and model: **Qwen3.8-Flash (Qoder CLI)**  
What changed: Changed — documentation restructure (no game changes)  
Time and usage: See the Usage ledger in MODELS.md, build 012.

## 011-20261101 — 2026-11-01 (Round 6 — SNAILRACE, SPROUTUP + SLIMEHOP frozen)  
Built from prompt: P-11 (the owner's Round 6 request, saved verbatim in `prompts/P-11_snailrace.txt`)  
Tool and model: **Qwen3.8-Flash (Qoder CLI)** — recorded per the owner's standing request in changelog, README, plan, MODELS.md and the prompt copy  
What changed: Added — SNAILRACE module (PART 5-F)  
Time and usage: See the Usage ledger in MODELS.md, build 011.

## 010-20261101 — 2026-11-01 (SLIMEHOP + KANTMICROGAMES rename)  
Built from prompt: P-10 (the owner's Round 5 request, saved verbatim in `prompts/P-10_slimehop.txt`)  
Tool and model: **Qwen3.8-Flash (Qoder CLI)** — recorded per the owner's standing request in changelog, README, plan, MODELS.md and the prompt copy  
What changed: Added — SLIMEHOP module (PART 5-E)  
Time and usage: See the Usage ledger in MODELS.md, build 010.

## 009-20261101 — 2026-11-01 (responsive shell)  
Built from prompt: P-09 (responsive shell — phones, tablets, foldables, desktops); the prompt was **authored by Claude.ai Sonnet 5.5 Extra** and is saved unaltered in `prompts/P-09_responsive-shell.txt`  
Tool and model: **Qwen3.8-Flash (Qoder CLI)** — recorded per the owner's standing request in changelog, README, plan, MODELS.md and the prompt copy  
What changed: Changed — shelf (F1, F2, F3)  
Time and usage: See the Usage ledger in MODELS.md, build 009.

## 008-20261101 — 2026-11-01 (documentation cleanup)  
Built from prompt: P-08 (documentation cleanup — links, `deploy/` move, MIT license, model links, GPT-OSS attempt recorded)  
Tool and model: **Claude Opus 4.6 Thinking (Antigravity)**, completed by **Qwen3.8-Flash (Qoder CLI)** — recorded per the owner's standing request in changelog, README, plan and prompt copies  
What changed: Added — project links  
Time and usage: See the Usage ledger in MODELS.md, build 008.

## 007-20261101 — 2026-11-01 (Round 4 — SPROUTUP)  
Built from prompt: P-07 (Round 4 — SPROUTUP module, BOOPEEK freeze, PANDASNACK in-stage live HUD score tracking & refreeze)  
Tool and model: **Gemini 3.8 Flash (Antigravity)** — recorded per the owner's standing request in changelog, README, plan and prompt copies  
What changed: Added — SPROUTUP module (Round 4, content 007-20261101)  
Time and usage: See the Usage ledger in MODELS.md, build 007.

## 006-20261101 — 2026-11-01 (final special review)  
Built from prompt: P-06 (final special review before Round 4 — numbering, record correction, DuckLine freeze, BooPeek variability)  
Tool and model: **DeepSeek V4.1 Flash Free (OpenCode) / Gemini 3.8 Flash (Antigravity)** — recorded per the owner's standing request in changelog, README, plan and prompt copies (DeepSeek drafted the refactor and hit token limits; Gemini 3.8 Flash reviewed, verified and completed documentation)  
What changed: Changed — build numbering (retroactive)  
Time and usage: See the Usage ledger in MODELS.md, build 006.

## 005-20261101 — 2026-11-01 (pre-Round-4 cleanup)  
Built from prompt: P-05 (special in-between cleanup before Round 4 — docs, art, module independence)  
Tool and model: **DeepSeek V4.1 Flash Free (OpenCode)** — recorded per the owner's standing request in changelog, README, plan and prompt copies  
What changed: Changed — BOOPEEK re-skin (content 005-20261101)  
Time and usage: See the Usage ledger in MODELS.md, build 005.

## 004-20261101 — 2026-11-01 (superseded by -005 for the file build and for BOOPEEK/DUCKLINE art)  
Built from prompt: P-04 (Round 3 — DUCKLINE module add, the duck-family micro game)  
Tool and model: Flint 40B Free (OpenCode) — recorded per the owner's standing request in changelog, README, plan and prompt copies  
What changed: Added — Added the DUCKLINE module as the third game inside the one-file app (module content 004-20261101): a mother duck crosses the pastel pond with three ducklings in a waddling line behind her (WASD…  
Time and usage: See the Usage ledger in MODELS.md, build 004.

## 003-20261031 — 2026-10-31  
Built from prompt: P-03 (Round 2 — BOOPEEK, the poke-the-ghost micro game)  
Tool and model: GLM-5.3-Flash Free (OpenCode) — recorded per the owner's standing request in changelog, README, plan and prompt copies  
What changed: Added — Added BOOPEEK as the second game module inside the one-file app: a shy ghost peeks from a cozy door on a small floor-and-wall pastel stage, the visitor (the panda mover) walks up with WASD and pokes…  
Time and usage: See the Usage ledger in MODELS.md, build 003.

## 002-20261031 — 2026-10-31  
Built from prompt: P-02 (the one-file pivot)  
Tool and model: GLM-5.3-Flash Free (OpenCode) — recorded per the owner's standing request in changelog, README, plan and prompt copies  
What changed: Added — Added the one-file architecture: the arcade shelf and the game view are two screens that swap inside a single `index.html` — no navigation, no iframes, no game folders; the file build number steps to…  
Time and usage: See the Usage ledger in MODELS.md, build 002.

## 001-20261031 — 2026-10-31  
Built from prompt: P-01  
Tool and model: **DeepSeek V4.1 Flash Free (OpenCode)** — corrected in build 006; this build was originally recorded as GLM-5.3 Flash Free, but the owner confirmed it was made with DeepSeek V4.1 Flash Free  
What changed: Added — Added the first micro game, PANDASNACK: a chubby panda scurries on a tiny 100 x 100 design-pixel pastel meadow, munches two always-available bamboo shoots (each worth +1), and dodges drifting wasps…  
Time and usage: See the Usage ledger in MODELS.md, build 001.

## 000-20261031 — 2026-10-31  
Built from prompt: P-00 (Round 0 — project scaffold)  
Tool and model: **DeepSeek V4.1 Flash Free (OpenCode)** — corrected in build 006; originally recorded as GLM-5.3 Flash Free  
What changed: Added — Created the KANTMICROGAME project as the home for tiny, cute, pixel-art HTML5 micro games and the seven micro-game rules (single file, offline, tiny stage, pixel art, WASD touch controls, one…  
Time and usage: See the Usage ledger in MODELS.md, build 000.
