# Hoopa Dungeon guide (Scattered Realm Dungeon, Pokémon Revolution Online)

Static HTML guide. No build step, no dependencies. Open `scattered_realm_dungeon.html` in a browser.

## Working rules (read first)

- **Act on this map. Do not explore.** Grep for the exact function or class, read only that line range, then edit.
- **Never read in full:** `assets/data.js` (~250 KB), `assets/style.css` (~100 KB), `assets/background.png` (binary, never read). Use Grep or `Read` with `offset`/`limit`.
- Do not re-read a file you just edited.
- Leave `FINAL_BOSS_TEAMS` and the Final Boss Room / Hoopa placeholders alone unless asked.
- Placeholder CSS (`.placeholder-box`, `.placeholder-stack`) is still used by the Final Boss Room. Keep it.
- Do not commit unless asked.

## File map

| File | Role |
|---|---|
| `scattered_realm_dungeon.html` | Shell only (~790 lines): markup, `<link>` to CSS, `<script>` tags (data.js, then scripts.js) |
| `assets/style.css` | All styling. Dark theme. Tokens: borders `#33415f`, backgrounds `#0b111e`, text `var(--text)`. Media queries at 900/700/520px |
| `assets/data.js` | Defines `DATA` (see below). Multi-line, very large |
| `assets/scripts.js` | All logic and rendering (~1,360 lines) |
| `assets/background.png` | Page background image |

## `DATA` schema (`assets/data.js`)

`DATA.realms[]` = `{realm, area, element, icon, boss, source_header, source_area, rooms:[...]}`.
Realms: Fire Realm / Scorched Abyss / Groudon, Water Realm / Tidal Hollow / Kyogre, Psychic Realm / Spatial Chasm / Palkia, Steel Realm / Eternity Trench / Dialga.
Each room has `encounters[]` (minion groups).

## Key code in `assets/scripts.js` (find with Grep by name)

- `POKEMON_DEX`, `spriteImg(name, cls='mon-sprite')` (sprite with "?" fallback)
- `offset()` = `(state.position-1)*10`; `finalBossLevel(baseLevel, baseRound=1)`
- `updateFutureBossLevels()` updates any `#main [data-boss-base-level]` element to the current-round level. Optional `data-boss-base-round`
- `FINAL_BOSS_TEAMS` (test-only data for the Final Boss Room)
- `encHtml(e, r, room, ...)` renders a minion card
- `renderRealmBossRoom(r)` renders a realm's boss room (reached via `state.room==='boss'`)
- `finalBossTeamHtml`, `finalBossSection`, `renderFinalBossRoom` render the Final Boss Room
- `state` (`position`, `bossRound`, `room`, `query`), `$()`, `esc()` helpers

## Checks

- Syntax: `node --check assets/scripts.js` (and `assets/data.js`)
- Visual: open `scattered_realm_dungeon.html` in the browser pane; check each realm's Boss Room and a ~375px width.
