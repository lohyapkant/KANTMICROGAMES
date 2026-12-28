# KANTMICROGAMES

Fourteen tiny pixel-art games in one HTML file. Open it, pick a game, play a minute.

Play online: <https://kantmicrogames.lohyapkant.workers.dev/>

**Current build:** `093-20261228` — fourteen games, one file, a private numbered rulebook, a written set of design rules, a design sheet for every game, a capability table for short and long play, device-local saves, an offline shelf-guides panel with one short guide per game and a future multiplayer section, capability-checked concept, review, playtest and prompt forms, a signed design review for CUTWORMFUN, the 200 x 200 stage with HESHETHEYIT v5 (native 200 x 200 one-pixel art and text, a fresh symmetric 26 x 16 night saucer with a centred dome, five chase lamps and a centred beacon, livelier skies with four clouds, five bees, five birds, eight fireflies and 52 stars, a closed bud hiding the petal count until PICK, a happy/sad bordered ending vignette with a light uplift, named sound cues, the five-second ending hold and restart-to-how-to) and CUTWORMFUN v10 (native 200 x 200 one-pixel art and text at scale 1: a slimmer 36 x 72 Wormy who keeps his eyes, brows, pupils, blush and tongue; the three tools redrawn at 38 x 38 and cycling scissors, grab hand and punch fist on every hit or miss, with a windup that opens them and a swing that cuts, squeezes and presses; a closed-base drink; a sun disc with a highlight, a shade and eight separate rays; the scenery maps and the shelf preview all at one pixel per stage pixel, with the shell one-pixel body and title fonts throughout; R returns a run to the how-to card like HESHETHEYIT, and a run started from the card plays a TICK cue; three fields, Garden to Flowerbed to Glowcap Grove; five hits catch, five slips escape; a fresh gold ring on every surfacing; brisker rings and holds with an exact duck; the 2-2-1 bandage split; a two-row HUD with bandage pips, coral slip crosses and the centred field name; Glowcap Grove's coral mushrooms, mint fireflies and sleepy snail; punchier shelf copy and guide; and the shared ending banner and cream stats card with `FREE IN THE SUN` and `ALIVE AND ON DISPLAY`; the other legacy games keep their 100 x 100 art at 2x) and PADDLEPALS v6 (native 200 x 200 one-pixel art and text at scale 1: a cozy straight-on pond rally where the mint frog YOU and the peach newt OPP bat a red berry between two banks; a visible-pond select screen with small choice chips and a newt expression preview chooses the CPU difficulty (EASY, MEDIUM or HARD, default MEDIUM) with left and right and the map (POND, NIGHT or AUTUMN, default POND) with up and down; both pals share EXPAND, widening from 36 px to 64 px for two seconds with an eight-second refill that every serve resets, and the newt triggers it conservatively when its base coverage plus reachable slide cannot meet the berry but widened coverage can; richer default motion brings breathing, blinking, leaning and squash-and-stretch pals, moving shimmer, ripples, lilies, fish shadows and bubbles, plus real animated decor on every map (POND's dragonfly and blossoms, NIGHT's moon, star reflections and fireflies, AUTUMN's tumbling leaves and warm glints); either expanded pal gains a gold glow that fades and gently quickens before ending with the shrink, while reduced motion holds steady outlines, meters and prompts; four cherry-like score markers per side and two framed side-tinted EXPAND meters show the count and the action clearly; three countdown beats announce each serve; the first pal to four points wins with a 200-point match bonus (600 maximum); one persistent ending scene keeps the framed popup, both pals, outcome, SCORE, points and breakdown throughout the five-second hold and then shows a blinking replay prompt in the same frame; the six registered sound cues; fresh starts and returns to the card restore MEDIUM and POND while a rematch keeps the chosen pair; R returns a match to the how-to card), a checker that guards the shell, the module boundaries, the named sound cues, the shelf guides, the rulebook, the design cards, the one-pixel art ratchet and the network ban, and one roster that names the models, API-access gateways and tools. Build 082 redrew the HESHETHEYIT night saucer and lifted the sky, ending-vignette and shelf-preview scenes; build 083 was a rulebook truth pass; build 084 brought CUTWORMFUN to native 200 x 200 one-pixel art and text with the card-return restart and a TICK cue when a run starts from the card, and build 085 slimmed Wormy, redrew the cycling tools with action poses, closed the drink base and gave the escape card a rayed sun, with gameplay, scores and both endings unchanged. Build 086 added PADDLEPALS as the fourteenth game, the first game to ship straight onto the native 200 x 200 grid through the new-game pipeline. Build 087 fixed the PADDLEPALS shelf hint to say `SPACE or tap to REACH`, corrected its design run length to about 35-80 seconds, and made seven dated build-086 truth corrections. Build 088 renamed the PADDLEPALS action REACH to EXPAND and shipped the v3 art package: chibi pals with highlight eyes and blush, the EXPAND comedy with X eyes and a tongue out, a body that blinks faster and faster while it refills, tinted textured name bars, a decorative HUD, a livelier pond and a two-frame berry leaf, and the framed ending popup; gameplay, scoring and sound are unchanged. Build 089 added difficulty modes and three selectable maps, shortened the match to first to four points (600 maximum), added the ending score breakdown and redrew the pals, berry and pond with hand-drawn pixel maps. Build 090 made the select screen keep the pond visible behind small choice chips and a newt difficulty-expression preview. Build 091 brings PADDLEPALS to v6: livelier default animation, real animated map decor, larger framed EXPAND meters and four cherry-like score markers per side, a shared EXPAND glow for either pal, active CPU EXPAND, a determined open-eyed HARD preview, reset defaults on a fresh start and one persistent ending scene with the replay prompt in the same frame. Build 092 renames the default class from micro to short, sets the short ceiling to 5 minutes (300 seconds) of active play and the long ceiling to 15 minutes, makes a save mandatory above 5 minutes, and counts active play only: the how-to or resume card, pauses and the ending hold do not count toward a class limit, and a declared target must fit its class. The build-081 one-pixel art ratchet stays in force, so a 200-art game may draw only at scale 1 with the 6 x 8 body and 8 x 12 title fonts; HESHETHEYIT v5, CUTWORMFUN v10 and PADDLEPALS v6 are all clean and have no grandfathered rows. Build 093 replaces the old shelf badge with a shell-owned achievements registry in the same one file: eight fresh core achievements (FIRST STEPS, EXPLORER, SCORER, COLLECTOR, ALL STARS, REGULAR, FAN, DAILY PICK), a device-local versioned store with a backup, a quarantined damaged copy and an emergency pending list, a BADGES dialog grouped under CORE first and then by game with active counts and locked rules in plain words, queued new-achievement notes, plain recovery or not-saved notices, and a checked RESET MY DATA path. No game content changed in build 093.

## About this project

KANTMICROGAMES is made with AI. I brainstorm game ideas with AI models, write the requests, play-test the games and decide what works and what doesn't. AI coding models write the code and the documentation, and some of the prompts were written with an AI chat assistant.

It is also a small experiment. I try different models on different builds to see which ones handle a real project well and which don't. It isn't a controlled test: the tasks and the tools differ. Every build records which model and tool did the work and, for most builds, how long it took and what it used. Dated notes on each model, recorded from my feedback, are in MODELS.md. Same house rules, different models.

A short record of every build is in CHANGELOG.md; the long-form build records are kept in the author's private archive.

## The games

| Game | Pitch |
|---|---|
| PANDASNACK | Munch bamboo, dodge wasps, keep three hearts. |
| BOOPEEK | Pip the lantern mouse chases Boo, a peek-a-boo nightcap ghost. |
| DUCKLINE | Mama mallard gathers three ducklings and leads them home. |
| SPROUTUP | Sproutlet the baby seedling gathers raindrops to bloom in the sun. |
| SLIMEHOP | Slimey hops a 3×3 lily-pad pond, blooming every pad before a sleepy snail undoes the work. |
| SNAILRACE | Nibbles races two garden snails to a picnic strawberry; lettuce zooms, salt stings. |
| HUGPARADE | Momo steps along hedge rails, gathers hearts, and hugs Bibi before the maze reshapes; each heart makes the hug worth more. |
| CATNAPCATCH | Slide a paper pillow under a sleeping kitten and catch the falling noisemakers; three clangs wake the nap. |
| PENGUINSLIDE | Waddle Pip across the ice, belly-slide with SPACE, and eat six golden fish while dodging two grumpy seals. |
| CHASEKILLKANT | Chase Kant down a warm office corridor and hit him five times with thrown cutlery in sixty seconds, while dodging falling cacti and grabbing delivery boxes. |
| HESHETHEYIT | Pick HE, SHE, THEY or IT, choose a sky with up/down, then pull a petal per tap; the last petal answers. |
| SIMONENUTS | Sweep a mallet across an oak table and smash incoming acorns, cracking walnuts and grabbing Simone's secret love nuts while avoiding poison ones. |
| CUTWORMFUN | Chase Wormy through Garden, Flowerbed and Glowcap Grove; strike before the fresh gold ring shuts; five hits catch him, five slips and he escapes. |
| PADDLEPALS | Rally a red berry across a cozy pond; choose your difficulty and map, slide the mint frog along your bank, EXPAND to widen your body, and the first pal to four points keeps the pond. |

## How to play

- Use the play link above, or download `deploy/index.html` and double-click it.
- `W A S D` or the arrow keys move. `SPACE`, the action pad or a tap on the stage acts.
- `R` restarts at any time. `ESC` or the shelf button takes you back.
- The on-screen pads are always shown: directions on the left, the action on the right.
- Sound effects are on by default; switch them off under SETTINGS on the shelf.
- The shelf offers a pick of the day and can sort the games by name, best score, unplayed or most opened.
- Achievements reward what you try, from your first game to scoring in all fourteen. They are saved on your device only; see the eight core ones under BADGES on the shelf.
- The background colour changes each visit; pick your own under SETTINGS on the shelf.
- ABOUT on the shelf shows a four-panel comic, the project reflections, a general acknowledgment, the models and tools, and the license.
- SETTINGS can erase your scores, counts and achievements on this device.
- Switching tabs or apps pauses the run. Page zoom is allowed.
- Tip: add `#game=PANDASNACK` (or any game name) to the play link to jump straight into a game.

Keyboard, touch and device details are in CONTROLS.md.

## The experiment so far

<!-- BEGIN:tools-table (generated; do not edit by hand) -->
| Tool | What it is | Link |
|---|---|---|
| OpenCode | Open-source coding agent for terminal, desktop and IDE. | https://opencode.ai/ |
| Google Antigravity | Agent-first development platform. | https://antigravity.google/ |
| Qoder CLI | Terminal coding agent. | https://qoder.com/ |
| Claude.ai | Chat assistant used to write some of the prompts. | https://claude.ai/ |
| Vibe CLI | Mistral coding agent. | https://mistral.ai/ |
| OpenAI Codex CLI | OpenAI command-line coding agent. | https://openai.com/ |
<!-- END:tools-table -->

<!-- BEGIN:access-table (generated; do not edit by hand) -->
| API Access | What it is | Used via | Recorded in | Status |
|---|---|---|---|---|
| [OrcaRouter](https://www.orcarouter.ai/) | One-key gateway used for the POLITIKANT planning session on 2026-11-22. | Claude Code CLI | 066 | shipped |
| [TokenHarbor](https://tokenharbor.ai/) | API-key gateway used for the POLITIKANT planning and drafting sessions on 2026-11-22 and 2026-11-23. | Claude Code CLI | 066 | shipped |
<!-- END:access-table -->

<!-- BEGIN:models-table (generated; do not edit by hand) -->
| Model | Developer | Used via | Builds | How it went |
|---|---|---|---|---|
| DeepSeek V4.1 Flash Free | [DeepSeek](https://www.deepseek.com/) | OpenCode | 000-001, 005-006, 017-028, 036-042, 047-064 | Clear pixel art and clean code (owner: "amazing"). |
| Mistral Medium 3.5 | [Mistral AI](https://mistral.ai/about/) | Vibe CLI | 029 | The first PENGUINSLIDE version; rebuilt in build 031. The model is now deprecated. |
| GPT-6-Luna | [OpenAI](https://openai.com/) | OpenAI Codex CLI | 030-031, 043, 045 | Rebuilt PENGUINSLIDE in build 031, completed HESHETHEYIT v2 and polished the About page. |
| GLM-5.3 Flash Free | [Z.ai (Zhipu AI)](https://z.ai/) | OpenCode | 002-003 | Worked mechanically; one game needed a full rework. |
| Flint 40B | [Recursive](https://recursive.com/updates/introducing-recursive-flint) | OpenCode | 004 | A working module, but its art had to be rebuilt. |
| Gemini 3.8 Flash | [Google](https://gemini.google.com/) | Antigravity | 006-007, 022, 032-035, 044, 046 | Delivered SPROUTUP and SIMONENUTS, and overhauled PENGUINSLIDE; stronger at HTML5 code than at detailed pixel art. |
| GPT-OSS 120B | [OpenAI](https://openai.com/index/introducing-gpt-oss/) | Antigravity | 008 | Abandoned: it deleted sections of the docs instead of editing them. |
| Claude Opus 4.6 Thinking | [Anthropic](https://www.anthropic.com/) | Antigravity | 008, 044 | Did most of the docs work in build 008, then halted; planned part of the About prompt in build 044. |
| Qwen3.8-Flash | [Alibaba Qwen](https://qwen.ai/) | Qoder CLI | 008-017 | Built the responsive shell and four games; corrected HUGPARADE and delivered CATNAPCATCH. |
| Claude Sonnet 5.5 | [Anthropic](https://claude.ai/) | Claude.ai chat | 009, 012-013, 017-028, 045 | Wrote the responsive-shell prompt and later prompts; effort lowered from Extra to High in build 028. |
<!-- END:models-table -->

One person's dated snapshots from a handful of builds. Not a ranking. Time and usage for every build are tabulated in MODELS.md; a short record of every build is in CHANGELOG.md. Most builds run on free or trial plans; how that works is in MODELS.md.

## The rules every game follows

1. One file — the shelf and every game live inside one `index.html`.
2. Offline — it works with the internet off: no web fonts, CDNs or downloads.
3. Tiny stage — a shared 200 × 200 pixel canvas, scaled up in whole device pixels. Legacy games draw 100 × 100 art at 2x; new games draw 200 × 200 art.
4. Pixel art — everything in the stage is drawn as pixels; emoji stay outside it.
5. Simple controls — `W A S D`, arrows and one action button on every device.
6. One concept — one screen, one verb, one rule short enough to say in a sentence.
7. Short play — a run lasts up to 5 minutes of active play and restarts in one press.

## What's in this repo

- `deploy/index.html` — the whole game collection in one file.
- `README.md`, `CHANGELOG.md`, `MODELS.md`, `CONTROLS.md` — this page, the build history, notes on the models, and the controls.
- `LICENSE`, `wrangler.jsonc` — the MIT licence and the Cloudflare Workers settings.

Design notes, prompts and test evidence are kept in the author's private archive.

## Links

- GitHub: <https://github.com/lohyapkant/KANTMICROGAMES>
- Play online: <https://kantmicrogames.lohyapkant.workers.dev/>
- Hosting: [Cloudflare Workers](https://workers.cloudflare.com/)

## License

MIT — see [LICENSE](LICENSE). Copyright © 2026 Loh Yap Kant.
