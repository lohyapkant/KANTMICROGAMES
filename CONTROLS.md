<!-- Applies to: build 094-20261230 · fourteen games · changes to controls are recorded in CHANGELOG.md -->
# KANTMICROGAMES — Controls

Which controls exist, how they behave on each kind of device, and why.
This guide applies to all fourteen games, on every kind of device.

## One table for all fourteen games

| Game | Move | Action (`SPACE`, action button, stage tap) | Goal |
|---|---|---|---|
| PANDASNACK | scurry with `W A S D` / arrows / the direction pad | **DASH** — 0.7 s at 1.75×, 2.2 s cooldown | munch bamboo, dodge wasps, keep three hearts |
| BOOPEEK | tiptoe with `W A S D` / arrows / the direction pad | **POKE** — 20 px reach, 0.1 s cooldown | poke Boo while he peeks; 10 in 20 s, then beat your score |
| DUCKLINE | swim with `W A S D` / arrows / the direction pad | **GO** — quack boost, 0.55 s at 1.7×, 2 s cooldown | gather three ducklings, reach the far bank in 22 s |
| SPROUTUP | weave with `W A S D` / arrows / the direction pad | **REACH** — leap burst, 0.5 s at 1.85×, 2 s cooldown | gather 15 drops in 24 s to bloom |
| SLIMEHOP | hop one pad per press with `W A S D` / arrows / the direction pad | **STOMP** — bloom the pad underfoot, 1.2 s cooldown, stuns a nearby snail | bloom all nine pads in 30 s before the snail eats them |
| SNAILRACE | steer with `W A S D` / arrows / the direction pad | **ZOOM** — 1.55× burst for 0.7 s, 2.6 s cooldown | reach the strawberry first in 20 s; lettuce boosts, salt locks |
| HUGPARADE | step cell to cell along the hedge rails with `W A S D` / arrows / the direction pad | **PEEK** — see the next hedges for 2 s, 6 s cooldown | gather up to three hearts, then hug Bibi: a hug scores 1 plus 1 per heart held; the maze redraws every 10 s |
| CATNAPCATCH | slide the pillow left and right with `A` / `D`, ← → or the direction pad | **POUF** — widen the paper pillow for 1.4 s, 4.5 s cooldown | catch falling noisemakers for 45 s; three clangs wake Mochi |
| PENGUINSLIDE | slide on ice with `W A S D` / arrows / the direction pad | **STOP** — halt sliding to think | push ice blocks to build a path to the fish within 60 s; score equals remaining seconds |
| CHASEKILLKANT | strafe with `A` / `D`, ← → or the direction pad | **THROW** — toss the next piece of cutlery, 0.28 s apart | hit Kant five times in 60 s while dodging falling cacti; delivery boxes restock one piece |
| HESHETHEYIT | choose HE/SHE/THEY/IT with `A` / `D`, ← → or the direction pad; choose the sky with `W` / `S`, ↑ ↓ or the direction pad on PICK | **START / PICK / PULL / AGAIN** — one petal per press | pull every petal; the last one answers who loves you |
| SIMONENUTS | glide the mallet with `W A S D` / arrows / the direction pad | **SMASH** — swing the wooden mallet | smash acorns and crack walnuts on the oak table in 45 s; avoid poison nuts |
| CUTWORMFUN | aim the reticle with `W A S D` / arrows / the direction pad | **STRIKE** — swing the current garden tool | catch shivering Wormy with clean strikes before he flees to the beach; misses and flees cost points |
| PADDLEPALS | slide along the bank with `A` / `D`, ← → or the direction pad; on the select screen left/right chooses difficulty and up/down chooses the map | **EXPAND** — widen the frog to 64 px for 2 s, 8 s recharge | block the berry, first to 4 points |

The action button carries the game's own label (DASH / POKE / GO / REACH / STOMP / ZOOM / PEEK / POUF / STOP / THROW / START / PICK / PULL / AGAIN / SMASH / STRIKE / EXPAND),
so one button serves every game. SLIMEHOP is the one game where a direction press is a single
**discrete hop** rather than a continuous walk: holding a direction does not repeat, and
each new press hops one pad (or bonks harmlessly at the pond edge). SNAILRACE steers
continuously on both axes; holding right and up moves diagonally with each axis at full
speed, so a lane change does not cost forward ground. HUGPARADE moves on cell rails
instead: every press carries Momo a whole cell, a release mid-step still finishes that
step at the next centre, a perpendicular press waits for the next junction, and only a
hedge blocks a step. It never moves diagonally, so Momo cannot wedge between two hedges.
CATNAPCATCH uses the horizontal axis only: left and right slide the paper pillow, and up
and down do nothing. CHASEKILLKANT also uses the horizontal axis only: left and right
strafe along the hallway, up and down do nothing, and the action button throws.
HESHETHEYIT uses left and right to choose HE, SHE, THEY or IT. On the PICK card,
up and down cycle dawn, day, dusk and night; the device clock marks its suggested sky.
The choice stays through the reading and AGAIN, and resets to the device sky when the
game is reopened. The action button picks and pulls one petal per press. It has no
score; the shelf line shows the last answer.

SIMONENUTS glides the wooden mallet smoothly on both axes across the table, clamped within table margins; pressing the action button or tapping swings the mallet to smash incoming rolling nuts.

CUTWORMFUN glides the aim reticle smoothly on both axes over the soil, clamped within the play area; pressing the action button or tapping raises the current garden tool through its windup and then strikes where the reticle sits. R skips the how-to card or restarts.

PADDLEPALS opens with a how-to card and then a select screen with the pond visible behind illustrated choice chips and an axolotl expression preview: left and right choose the CPU difficulty (EASY, MEDIUM or HARD, default MEDIUM) and up and down choose the map (POND, NIGHT or AUTUMN, default POND); the action button starts the countdown. During play the frog slides along its bank on the horizontal axis only, clamped so its edge never enters the reed walls, and up and down do nothing; pressing the action button or tapping fires EXPAND during play, widens the frog for two seconds and then starts the eight-second refill. R returns to the how-to card, and every serve resets EXPAND. The match is first to four points. After the ending hold and release guard the frame shows `TAP TO CHOOSE AGAIN`; action, tap, any key or a direction clears the ending and returns to the select screen with fresh defaults MEDIUM and POND and the message "choose difficulty and map", never a direct rematch. Winning a match reports that difficulty's event once for the four PADDLEPALS achievements (EASY WIN, MEDIUM WIN, HARD WIN and POND MASTER for three lifetime HARD wins).

## Settings

SETTINGS is on the shelf only; no game screen has it. It opens a dialog with three rows: **COLOUR**, the page background tone, **SOUND**, and **DATA**.

- Six values: **RANDOM** (the default) and five fixed palettes: **PEACH**, **MINT**,
  **SKY**, **LILAC**, **BUTTER**.
- RANDOM picks one of the five at random on every page load. Choosing a fixed palette
  saves it and uses it on every visit until RANDOM is chosen again.
- The choice is saved under the storage key `KANTMICROGAMES.ui.colour`.
- Choosing a value applies it at once. **CLOSE**, a tap outside the dialog or `ESC`
  closes it and returns focus to SETTINGS; `ESC` does nothing else on the shelf. Focus
  stays inside the dialog while it is open.
- Text colours, the stage and every game's colours do not change; only the background
  tone does.
- **SOUND** is the second row: **ON** (the default) or **OFF**, saved under `KANTMICROGAMES.ui.sound`. The sounds are short effects made inside the page; no audio files are loaded. A browser only allows sound after your first tap or key press, and on some phones the ringer switch can mute it.
- What you hear: a blip on the action button or a tap on the stage, a chirp when the score goes up, a short fanfare when you beat your best (not on your very first run), a boop on RESTART, a pop when a game opens or you go back to the shelf, and a soft tick in settings. Direction buttons are silent.
- **DATA** has one button, **RESET MY DATA**. It asks you to confirm, then erases this device's best scores, opened counts, achievements, days played and today's pick, and reloads the page. It also removes the achievement backup and damaged copy and this tab's pending outbox, checks that every removal succeeded, and shows a plain error without reloading if anything could not be removed. COLOUR, SOUND and SORT are kept. Nothing is sent anywhere, so nothing is erased anywhere else.

## Shelf

The shelf has three helpers. None of them change a game.

- **PICK OF THE DAY** is one game chosen for today by the date on your device. It prefers a game you have never opened and stays the same all day, even after you open it. Tap it to play.
- **SORT** reorders the cards: **DEFAULT** (the usual order), **A-Z** (by name), **BEST** (highest saved best score first), **UNPLAYED** (never-opened games first) or **MOST OPENED**. The choice is saved under `KANTMICROGAMES.ui.sort`. COMING SOON always stays last.
- Each card shows its best score and how many times you opened it. The count is saved on your device under `KANTMICROGAMES.<GAME>.opens`; it counts opens, not runs, and restarting does not add one.

## Achievements

Achievements reward what you try. They are stored on your device only and recorded by the shell from your best scores, your opened counts, the days you played, the pick of the day and game win reports; nothing is sent anywhere. **BADGES** on the shelf shows your active count such as `0/12` (earned out of active achievements) and opens the achievements dialog. It groups `CORE` first, then a section for each game in shelf order that has active achievements; games with none add no empty section. Earned achievements show their icon in colour with `EARNED <date>`; locked ones show a grey icon with a `LOCKED` mark and the rule in plain words, so the state never depends on colour alone. The list scrolls when it is long. No achievement changes a game. The eight core achievements and the four PADDLEPALS achievements ship now (12 active), and any future game achievements appear in that game's section. PADDLEPALS adds EASY WIN ("Win a match on EASY."), MEDIUM WIN ("Win a match on MEDIUM."), HARD WIN ("Win a match on HARD.") and POND MASTER ("Win 3 matches on HARD.", counting lifetime HARD wins across matches, maps, restarts and visits, not consecutive wins); difficulty only, map ignored.

| Core achievement | How to earn it |
|---|---|
| FIRST STEPS | Open any game. |
| EXPLORER | Open every game at least once. |
| SCORER | Score at least 1 point in any game. |
| COLLECTOR | Score in 4 different games. |
| ALL STARS | Score in every game. |
| REGULAR | Open games on 3 different days. |
| FAN | Open the same game 10 times. |
| DAILY PICK | Open the pick of the day on the day it is picked. |

When you earn one or more achievements at a checkpoint, a queued note names each fresh one in turn, with a short chirp only when SOUND is on; no note appears during the five-second ending hold. If saved data cannot be written or read, a plain notice stays on the shelf entry and in the dialog: achievements were restored from the backup copy (with OK to acknowledge), achievements are not fully saved on this device yet (keep the tab open; saving is retried), or saved data could not be read and was left untouched so new unlocks last for this visit only and show `NOT SAVED — THIS VISIT ONLY`. RESET MY DATA is the explicit way to clear protected damaged data.

The days you opened games (the last 60) are saved under `KANTMICROGAMES.ui.days` and a note that you opened the pick of the day under `KANTMICROGAMES.ui.pickhit`. Achievements use their own store: the canonical document is `KANTMICROGAMES.achievements.v1`, a last-known-good mirror is `KANTMICROGAMES.achievements.v1.bak`, a damaged main copy is quarantined in `KANTMICROGAMES.achievements.v1.bad` (never loaded as truth), and a failing session keeps an emergency pending outbox in session storage under `KANTMICROGAMES.achievements.v1.pending`. The store checks a checksum on every copy and restores from the backup copy when the main copy is damaged.

## Controls on the game screen

Two chrome buttons are pinned to the viewport's upper-left corner, inside the safe area,
on every game and every device: **SHELF** and **RESTART**. They never move with the
centred content column and never move between games. The title, SCORE and BEST sit to
their right in one slim row. The tagline and hint are not shown on the game screen.

- **SHELF** returns to the shelf. **RESTART** starts the current run again.
- There is no menu and no `M` key. `R` restarts, `ESC` leaves, and both work from play
  and from a pause.
- The corner pair is at least 12 px apart and each button is at least 48 px tall.
- On screens under 360 px wide the pair stacks vertically, so the title, SCORE and BEST
  keep their own row instead of being squeezed to nothing.

The direction cluster is always on the left and the action button always on the right.
They are shown on every device, including a desktop with a mouse and keyboard; nothing
is hidden or moved because of the device type.

| Layout | Where the controls are |
|---|---|
| Portrait (phones held normally, tablets upright) | the stage on top, one controls row below it: directions left, action right |
| Landscape (phones sideways, tablets sideways, desktop browsers) | three columns: directions left, the stage in the middle, the action right |

The three-column group is centred with fixed gaps and capped at 1100 px, so the controls
do not drift to the far edges of a very wide screen.

## Fixed sizes by screen class

The class comes from the **shorter side** of the viewport. Sizes are CSS px. There is no
size option and no preference to remember.

| Class | Shorter side | Direction button | Action button | Direction label scale | Action label scale | SHELF / RESTART height | Corner label scale |
|---|---|---|---|---|---|---|---|
| XS | under 360 | 48 | 88 | 2 | 3 | 48 | 2 |
| SM | 360–479 | 60 | 112 | 2 | 3 | 48 | 2 |
| MD | 480–819 | 72 | 132 | 3 | 4 | 52 | 3 |
| LG | 820 and up | 84 | 156 | 3 | 5 | 56 | 3 |

The direction buttons keep an 8 px gap, the direction cluster keeps at least 24 px from
the action button, and SHELF and RESTART keep at least 12 px between them. Every
tappable is at least 48 × 48 CSS px. The XS direction and action sizes are two steps
below the table in the owner's request (52 and 96): 52 × 3 + 8 × 2 + 24 + 96 = 292 px
does not fit the 280 px test screen, while 48 × 3 + 8 × 2 + 24 + 88 = 272 px does.

## Labels are pixel text

Every game-control label is a small canvas drawn with the file's own 3 × 5 pixel font:
UP, DOWN, LEFT, RIGHT, the game's action word, SHELF and RESTART. There are no arrows,
SVG, emoji or system-font words on the controls. Each button also has an `aria-label`
with the full word (the action button says, for example, `DASH (action)`).

The label scale is a nominal CSS px per font pixel. The shell chooses a whole number of
**device** pixels per font pixel (`n = round(scale × devicePixelRatio)`) and sets the
canvas CSS size to `n / devicePixelRatio`, so glyph edges stay crisp at DPR 1, 2 and 3.

## Input devices

| Device | Move | Act | Start / restart | Leave |
|---|---|---|---|---|
| Keyboard | `W A S D` or arrow keys | `SPACE` | `SPACE` / `ENTER` / any unmodified key starts the title card; `R` restarts a run | `ESC` |
| Mouse | drag the direction pad | click the action button or the stage | click the card on the shelf; click `RESTART` | click `SHELF` |
| Touch / pen | thumb-drag the direction pad; slide from one direction to the next without lifting | tap the action button or the stage | tap the card; tap `RESTART` | tap `SHELF` |
| Assistive tech | the pads are direct-manipulation only (see below); keyboard mappings still work | `SPACE` | `ENTER` on a focused card; `SHELF` and `RESTART` are real buttons | `ESC` or `SHELF` |

Rules that apply everywhere:

- **One tap = one action.** A tap on the stage acts once (`onStageTap`). A drag on
  the stage does not act; a mouse drag that starts on a shelf card does not open it.
- **Drag does not leak.** After `SHELF`, a tap that ends where a card now sits does
  not open anything (a short ghost-click guard, and one tap must both start and end
  on the card). The same settle gate protects `SHELF` and `RESTART`.
- **Browser shortcuts pass through.** `Ctrl` / `Cmd` / `Alt` combinations are never
  consumed: copy, paste, reload, tab switching and OS gestures reach the browser.
  Tab, CapsLock, the modifier keys and F1–F12 are never treated as "any key".
- **Arrows and Space do not scroll the page** while a game is open.

## On-screen pads

The direction cluster and the action button are always shown. The circle in the middle
of the direction cluster is empty: sliding across it keeps the current direction instead
of releasing it. Pads and buttons are at least **48 × 48 CSS px** at every viewport.

Build 018 removed the PADS (AUTO / SHOW / HIDE), DIR PAD and PAD SIZE options and their
shelf buttons. Older saved values under `KANTMICROGAMES.ui.pads`, `KANTMICROGAMES.ui.hand`
and `KANTMICROGAMES.ui.padsize` are left in storage untouched and are never read. Best
scores still use `KANTMICROGAMES.<GAME>.best`.

### Why the pads are not Tab stops

The four direction buttons and the action button use `tabindex="-1"` on purpose.
They are held controls, not buttons you press once: tabbing to them would add five
stops in front of the pinned pair and would not let a keyboard user hold a direction.
Every pad action has a keyboard equivalent (`W A S D` / arrows, `SPACE`), so the
game is fully operable from the keyboard without them. The tab order is kept short
and predictable: shelf cards on the shelf, then `SHELF` and `RESTART` in a game.

## Pause

A game pauses when the tab is hidden, the window loses focus, or the page is being
put away (`visibilitychange`, `blur`, `pagehide`). Every held direction is released
first, so nothing runs into a wall while the phone rings. A `PAUSED` plate appears
over the stage.

The next tap or key press only resumes: it is swallowed, so you cannot dash or poke
straight out of a pause. `ESC` still leaves to the shelf while paused. `R` restarts
once the run is resumed.

## Layout and scaling

- The stage keeps its 100 × 100 design pixels and is scaled "crisp+": the shell
  computes whole device pixels per art pixel from the room available and the
  device pixel ratio (about 2×–10× on today's phones), and only falls back to a
  fractional scale when the whole-number result would be under 2× — very short
  landscape phones. Canvas edges land on whole device pixels; the canvas is never
  stretched with a CSS transform. The 600 px cap is applied in whole device pixels,
  so the stage stays crisp at 125%, 175% and 225% display scales.
- The shell measures the room left by the header and the controls in both layouts,
  picks the layout that yields the bigger stage, and only then sizes the canvas.
  Portrait screens put the stage on top and one controls row below; landscape
  screens put the direction cluster and action button beside the stage. The
  tagline and hint are not shown on the game screen.
- During play the page never scrolls: the shell is exactly one viewport tall
  (`100dvh` with a `100vh` fallback), uses `overscroll-behavior: none`, and gives
  the stage and pads `touch-action: none` so a swipe cannot drag or pull-to-refresh
  the page. The shelf still scrolls normally, and the page keeps
  `touch-action: manipulation` so double-tap zoom is not triggered on chrome.
- Safe areas (`env(safe-area-inset-*)`) are applied as padding on the page and the
  top bar, so notches, rounded corners and the home-indicator strip never cover a
  control.
- **Page zoom is allowed** (the viewport meta has no `maximum-scale` and no
  `user-scalable=no`), so a player who needs it can pinch-zoom the shelf and the
  chrome.

## Accessibility

- Visible focus ring (`:focus-visible`) on shelf cards, `SHELF`, `RESTART` and the
  action button.
- Cards are real buttons with an accessible name; `ENTER` and `SPACE` open them.
- `SHELF` and `RESTART` are real buttons with pixel-text labels and full-word
  `aria-label`s. The direction and action buttons carry full-word `aria-label`s too.
- Stage messages (`#msg`) are a polite live region, so screen readers hear
  "PAUSED", "GAME OVER" and similar shell-level text.
- Prefers-reduced-motion turns off the card lift, chip pulse and button press
  transforms.

## Known control quirks

- The game screen shows no hint line. The shelf cards and chips explain the controls, and the frozen modules' original desktop hint strings are not shown. No game code had to change.
- The title truncates with an ellipsis when the top row is tight, so SCORE and BEST
  stay clear of the pinned pair. A long name (eleven letters or more) instead takes
  its own line above them on a phone under 480 px wide. The full name is on the
  shelf card and in the browser tab.
- Below 360 px wide the pinned pair stacks vertically; the title, SCORE and BEST
  keep a readable row to its right.
- The mascot animation and the shelf's hover lift are decorative only; they are
  disabled under reduced motion and do not affect play.
