# Aurelia Wilds

An original open world adventure that plays offline in a desktop browser from
its own files — one self-contained `game/index.html`, no assets, no network
requests. Every sprite is drawn in code on a canvas; every sound is synthesized
with WebAudio.

Entry for the make.fun bounty **“Make the best open world game”**
(https://make.fun/bounty/best-open-world-game-20261224-0000) —
$175 across 50 places, closes 2026-12-27 08:00 Asia/Shanghai.

## Play

Open `game/index.html` in Chrome (or any current desktop browser). That is all.

| Input | Action |
|---|---|
| `W A S D` / arrow keys | Move |
| `Shift` | Sprint (drains stamina) / gallop on horseback |
| `Space` or mouse click | Swing sword |
| `E` | Talk, interact, touch rune pillars, mount/dismount |
| `M` | World map |
| `P` / `Esc` | Pause |
| Touch | Virtual joystick + ATK / ACT / RUN buttons |

Progress autosaves to `localStorage` (and via the Save button); the title
screen offers Continue when a save exists.

## The world

A 3400×2600 world with seven named regions, each with its own palette,
landmarks and banner when you arrive:

- **Emberfall Village** — six houses with smoking chimneys, a well, lamps that
  light at night, and a stable where Chestnut the horse waits.
- **Whisperpine Forest** — pine woods, an animated windmill, Wren the herbalist.
- **Frostmere Peaks** — snow-capped mountains and a frost shrine.
- **The Sunscar Dunes** — desert, cacti, scorpions and a sun obelisk.
- **Lake Miralune** — animated water, a dock, a bobbing sailboat, Finn the fisher.
- **Ruins of Caer Aurelia** — a ruined keep, skeletons, and the Shrine of
  Three Moons south of it.
- **Golden Meadow** — flowers, bees' worth of blossom, open sky.

Roads connect the regions; a river runs north–south with a wooden bridge.

## Quests and systems

- **Main quest:** Elder Mira sends you to recover the **12 Sun Shards**
  scattered at landmarks, then wake the shrine by touching its rune pillars in
  the order **Moon ☾ → Sun ☀ → Star ★** (a small memory puzzle with a proper
  ending and fireworks).
- **Side quests:** Bram the smith trades a Sunsteel blade for 3 slimes splatted;
  Wren brews a healing tonic from 3 moonherbs; Finn shares coins and fishing
  wisdom; the Shrine Sage teaches the rune order.
- **Combat:** slimes, wolves, scorpions and skeletons with chase AI (bolder at
  night), knockback, damage numbers, heart drops, respawns — and waking up in
  Emberfall if you fall.
- **Progression:** XP, levels, max-HP growth, coins, stamina, sword upgrade.
- **Living world:** 4-minute day/night cycle with stars, fireflies, lantern
  glow and sunset tint; passing rain; NPC nameplates and `!` markers;
  objective diamond, minimap and a full world map (`M`).
- **Horse mount** for crossing the world quickly, gallop included.

## Repository layout

```
main.ts            Node 22 entry builder: copies game/ + screenshots/ to out/, writes dossier.json
game/index.html    The complete game (single file, embedded CSS/JS)
screenshots/       4 real screenshots (1280px-wide JPEG, headless Chromium renders of this code)
vendor/makefun-game.ts  Kit library, byte-for-byte copy of starter/vendor/makefun-game.ts
LICENSE            MIT (SPDX-License-Identifier: MIT)
README.md          This file
```

Build the submission bundle locally with:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Badges

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Q-zh-cloud/makefun-aurelia-wilds/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Q-zh-cloud/makefun-aurelia-wilds/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

## Submission checklist (make.fun requirements, verified on the bounty page)

Done locally:

- [x] Complete original open world game in `game/index.html`, offline, keyboard + mouse (+ touch)
- [x] `main.ts` at repository root (Node 22+)
- [x] OSI-approved license (`LICENSE`, MIT with SPDX line)
- [x] JS syntax-checked (`node --check`) and smoke-tested headlessly
      (movement, dialogue quest, shard pickup, combat, map, save/load, shrine ending)
- [x] **4 real screenshots** in `screenshots/` (Emberfall Village morning,
      Lake Miralune at dusk, the Shrine of Three Moons with a skeleton,
      the world map), rendered from this exact code in headless Chromium
      via the game's `?shot=` staging parameter, which does not affect
      normal play

Still needed before submitting — **not done yet**:

- [x] Bounty kit downloaded; `vendor/makefun-game.ts` is a byte-for-byte copy of
      `starter/vendor/makefun-game.ts` (sha256 dc671875…6129) and `main.ts` builds
      `dossier.json` through its `buildDossier()`; local run verified (exit 0).
- [ ] Create a **public GitHub repository** under your own account (created
      after the competition opened, 2026-12-24 00:00 UTC), push this folder,
      set the repo About website to the bounty page and add the `makefun`
      topic, and add make.fun's three live badges to this README with your
      owner/repo filled in (template is in the requirements'
      `how_to_submit.readme_template`).
- [ ] Bundle the AI coding-agent transcripts with the kit CLI
      (`node cli/makefun.mjs bundle`) — every session that built the entry,
      including subagents — and run `makefun check` before entering.
- [ ] Enter with a Solana wallet on your make.fun account (signing the entry
      message; that wallet receives any prize). Entry is free — no fee.
- [ ] Submit before **2026-12-27 08:00 Asia/Shanghai**
      (2026-12-27 00:00 UTC). At most 10 submissions a day, 20 in all; the
      last one before the deadline is the final entry.

Nothing has been logged into, registered, submitted or paid for in preparing
this folder — it is local files only.
