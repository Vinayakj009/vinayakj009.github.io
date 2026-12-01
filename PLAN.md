# ChaserRead: game plan

Dec 1, 2026 · Vinayak Shantaram Joshi · Live doc: https://claude.ai/artifact/8suoW97K3M9Y5Y73ZfPQt8

## Overview

ChaserRead is a timed eye-training game: follow a blue dot that moves like eyes do when reading, and press the letter that briefly appears on it. It is the first BrainGym game, lives in its own repo at `vinayakj009.github.io/chaser-read/`, and is listed on a new games hub at `vinayakj009.github.io`.

- **Goal:** train fast, accurate eye movement across a line and back, the way reading needs.
- **Audience:** children and adults; levels 1 to 5 must feel easy for anyone.
- **Platforms:** phone (portrait, touch) and laptop (keyboard), installable as an offline app like Spelling Bee.
- **Framing:** present it as practice for focus and smooth eye movement, not a guaranteed reading-speed boost; research on that is mixed.

## Core gameplay

The player survives as long as possible by catching letters on the dot; correct answers add time, and the score grows every second they stay in.

**The dot's path.** The dot glides along each line and jumps back to start the next one, like eyes reading.

1. Faint grey bars on screen stand in for lines of text.
2. The dot glides smoothly from left to right along a line, passing invisible stops where letters can appear.
3. At the end of a line it jumps straight to the start of the next line and rests there for a moment; after the last line it returns to the top.
4. Stops are spaced with small random variation so the rhythm can't be memorised.

**The letter cue.** The dot is always blue. At random stops a white letter appears on it, one of **C, V, B, N**, and stays visible for a set time (the dot keeps moving). The player must press that letter while it is showing (a press up to 0.3 s after it disappears still counts).

**Controls.**

- Laptop: keys C, V, B, N (just above the space bar), or click the on-screen buttons.
- Phone: four large buttons across the bottom labelled C V B N; the dot's area stays above them.

**Timer.**

- A run starts with 30 seconds on the clock.
- A correct letter adds time (the bonus depends on the level).
- A missed letter adds nothing.
- A wrong letter or a press with no letter showing costs time, but only from level 6 (see Levels and scoring).
- The run ends when the clock reaches zero, then a summary shows score, level reached, accuracy, and average reaction time.

**Score.** Points accrue every second survived, multiplied by the current level (level 10 earns 10 points per second).

## Levels and scoring

There are 50 levels; each unlocks after about 45 seconds of points at the level below, and every level stays beatable because each setting has a hard limit a focused player can manage.

**Difficulty settings.** Each level is a mix of six settings, all moving between a level 1 value and a level 50 limit:

| Setting | Level 1 | Level 50 (limit) |
| --- | --- | --- |
| Dot speed (glide time per stop) | 748 ms | 265 ms |
| Dot size | 44 px | 16 px |
| Letter size | 28 px (about 65% of the dot) | 10 px |
| Letter visible for | 1.6 s | 0.4 s |
| Time bonus for a correct letter | +4 s | +2.5 s |
| Penalty for a wrong or stray press | none (levels 1 to 5) | −3 s |

**The surprise mix.** Overall difficulty rises steadily from level 1 to 50. At each level a fixed, seeded pseudo-random choice decides which one or two settings take that level's step, so one level may shrink the dot and the next speed it up. Rules:

- The mix for a given level is the same on every play (fair and learnable).
- No single step changes a setting by more than a small amount, so there are no walls.
- Levels 1 to 5 change only speed and how long the letter shows, gently, with no penalty.
- The penalty starts at −0.5 s at level 6 and rises to −3 s by level 50.
- All levels are generated from one formula (like Spelling Bee's `levelSpec`), and the settings screen can show what each level changes.

**Keeping every level survivable.** Letters appear every few stops (about 3 to 9, worked out per level from its speed and bonus). Letter frequency and bonus are tuned so a player hitting about 80% of letters slowly gains time at every level. The clock is capped at 60 s to keep tension. Levels 40 to 50 must be play-tested before release to confirm they can be beaten.

**Unlocking.** At level N the next level unlocks after earning 45 × N points at level N in one run (about 45 seconds of survival). Because the threshold grows with the points rate, each level takes similar effort. Players can only pick levels they have unlocked; unlocks are saved.

**Level-up popup.** When a level unlocks mid-run:

- The game pauses (timer and dot freeze).
- It shows "Level 7 unlocked!" and what changes there (for example "faster dot, smaller letter").
- Buttons: **Go to level 7** (primary) and **Stay on level 6**. Enter picks go, Esc picks stay.
- Input is ignored for the first 0.5 s, and C V B N never trigger the buttons, to prevent accidental choices.
- Score and time carry over either way.
- If the player stays, the popup isn't shown again for that level in this run; a small "↑ Level 7" button in a corner lets them go up later.
- Levels 10, 20, 30, 40, and 50 get a bigger celebration, like Spelling Bee.

## Screens and features

ChaserRead copies Spelling Bee's app features that fit a dot game and leaves out everything word-specific.

| Screen or feature | What it does |
| --- | --- |
| Home | Play button (starts at the highest unlocked level), best score, highest level, today's practice time, ← All games link to the hub, ⚙ settings |
| First-run setup | Short how-to-play screen, then a 20-second practice round to learn the keys; "Run setup again" in settings |
| Play | Dot area with faint text lines, timer, score, level, C V B N buttons, 🏠 button |
| Level-up popup | As described in Levels and scoring |
| Run summary | Score, level reached, accuracy, average reaction time, new best markers, Play again |
| ⚙ Settings | Level picker (unlocked levels only, with what each level changes), sound on or off, reset stats, run setup again, About with version and offline status |
| Stats | Best score, highest level, recent runs, 30-day practice-time bar chart with daily streak (days older than 60 dropped) |
| Install app | Button for Chrome on Android and computers; on iPhone it explains Share, then Add to Home Screen |
| Offline | Service worker caches the app after the first visit; updates apply on the home screen |
| Pause and protect | Pauses when the app goes to the background (shows a Paused popup on return); 🏠 and the phone back button ask "Stop playing?" with Keep playing as the big button |

**Reset stats** clears scores, history, and unlocked levels after a confirm.

**Left out from Spelling Bee:** word list and Google Sheet, pictures, letter tiles, speech, Leitner boxes, spelling bee date, practice-length timer (a run's length is set by the game clock).

## Games hub and repos

Every game gets its own repo, hosting, offline cache, and saved data; the hub is a separate small repo that only links to them.

| Repo | Live address | Local folder | Contents |
| --- | --- | --- | --- |
| `Vinayakj009/vinayakj009.github.io` (new) | https://vinayakj009.github.io/ | `…/Programs/BrainGym` | Games hub: one card per game (name, icon, one-line description, link) |
| `Vinayakj009/chaser-read` (new) | https://vinayakj009.github.io/chaser-read/ | `…/Programs/chaser-read` | The ChaserRead game |
| `Vinayakj009/spelling-bee` (existing) | https://vinayakj009.github.io/spelling-bee/ | `…/Programs/spelling-bee` | Unchanged for now |

**Rules for every game repo:**

- Plain HTML, CSS, and JavaScript, no framework or npm dependencies; GitHub Pages from `main` `/docs`, like Spelling Bee.
- Own manifest and icons, so installing one game installs only that game.
- Own service worker scoped to its folder, with a cache named after the game (e.g. `chaser-read-<VERSION>`).
- Own localStorage key prefix (e.g. `chaserread.`); never touch another game's keys, because all games share the `vinayakj009.github.io` origin.
- No shared code between repos; copy what is needed from Spelling Bee.
- A "← All games" link to https://vinayakj009.github.io/.

**Hub rules:**

- No service worker and no offline cache, so it can never interfere with a game's cache.
- Adding a game is a one-line change to the hub's game list.
- Lists ChaserRead and Spelling Bee at launch.

## Build notes and constraints

Build the game and the hub first, test them locally on phone and laptop sizes, then publish; Spelling Bee is off limits until after 12 Dec 2026.

- **Spelling Bee freeze:** a child uses it daily for a spelling bee on 12 Dec 2026. Don't change its repo before then. Its "← All games" link is a later task.
- **Template:** use Spelling Bee's `docs/` setup as the pattern for the manifest, service worker, build script (regenerates the cache list and version), install button, update handling, and back-button handling.
- **Accessibility:** C V B N buttons at least 56 px tall on phone; letter colour white on blue at good contrast; respect reduced-motion only for decorative animations (the dot itself must move).
- **Timing:** drive the dot and timers from `requestAnimationFrame` with real elapsed time, so speed is the same on slow and fast devices and pausing is exact.
- **Publishing:** creating the two GitHub repos and turning on Pages needs Vinayak's GitHub account; pushing uses the SSH remote on his Mac.
- **Plan file:** a copy of this plan is saved as `PLAN.md` in the BrainGym folder.

**Done when:** ChaserRead and the hub are live at their addresses, the hub links to both games, ChaserRead installs and works offline on a phone, and levels 1 to 50 have been checked as beatable.
