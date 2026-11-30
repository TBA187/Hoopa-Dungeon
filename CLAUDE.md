# Hoopa Dungeon guide (Scattered Realm Dungeon, Pokémon Revolution Online)

A static guide in **one self-contained HTML file**: `scattered_realm_dungeon.html` (~5.8 MB, ~3,500 lines). It has no build step, no dependencies and no external assets. CSS, data, JS and the background image are all inline so the file can be shared on its own. **Keep it single-file:** do not split it into `assets/` or add external files.

## Working rules (read first)

- **Act on this map. Do not explore.** Grep for the exact function, class or `const`, read only that line range, then edit.
- **Never read the file in full.** Avoid these lines:
  - **~line 90:** a ~5.5 MB base64 PNG (the hero background) inside the CSS. Never read or print it. Use `Read` with `offset`/`limit` that skips it, and keep Grep output short (`-o`, or a narrow pattern).
  - **~line 2097:** `const DATA={...}` is one ~114 KB JSON line. Do not read it whole.
- Do not re-read a file you just edited.
- Placeholder CSS (`.placeholder-box`, `.placeholder-stack`) is currently unused. Keep it unless asked.
- Do not change behaviour when refactoring. Removing CSS is only safe if a later rule with the **same selector and context** overrides it. Some classes are built dynamically (`final-${name}`, `cols-${n}`), so grep the JS before calling a class unused.
- Do not commit unless asked.

## File layout (`scattered_realm_dungeon.html`)

Line numbers are approximate. Grep by name.

| Lines | Part |
|---|---|
| 1–1759 | `<head>` + `<style>`. Dark theme. Tokens: borders `#33415f`, backgrounds `#0b111e`, text `var(--text)`. Many appended "refinement" layers, so later rules override earlier ones. Media queries at 900/700/520px etc. |
| ~1720–1758 | Boss-room CSS (`.boss-room-title`, `.boss-room-label`, `.boss-room-sep`, `.boss-room-grid.cols-3/.cols-2`, `.boss-room-enc`, `.pos-note`). `@container` rules at 560px/440px on `section.boss-room-card`. |
| 1761–2095 | `<body>` markup: sidebar, toolbar, `#main` (render target) |
| 2096–3498 | `<script>`: data, then all logic and rendering |

## `DATA` schema

`DATA.realms[]` = `{realm, area, element, icon, boss, source_header, source_area, rooms:[...]}`.
The realms are:
- Fire Realm / Scorched Abyss / Groudon
- Water Realm / Tidal Hollow / Kyogre
- Psychic Realm / Spatial Chasm / Palkia
- Steel Realm / Eternity Trench / Dialga

Each room has `encounters[]` (minion groups). Some keys (`anomalies`, `stats`, `icon`, `source_*`, `odd_prefixes`) are unread by the code. They are kept as source-tracking info.

## Key code (in the `<script>`, find with Grep)

- `$()` and `esc()` helpers. `state` = `{view, realm, room, position, bossRound, query, detailsExpanded}`. `render()` redraws `#main`.
- `POKEMON_DEX` (name → dex number, used for sprites). Add new Pokémon here or their sprite shows "?". `spriteImg(name, cls='mon-sprite')`.
- `offset()` = `(state.position-1)*10` (realms-completed offset).
- `FINAL_ROUND_BONUS=[0,3,6]` and `bossRoundOffset()` only feed the round buttons and status text. Final Boss Room levels come from the per-round arrays in `FINAL_BOSS_ROOM`.
- Directions:
  - Realm Boss Rooms and the Final Boss Room use compass words. `REALM_BOSS_ROOMS` `pos` and `FINAL_BOSS_LOCATIONS` are written that way.
  - Regular rooms keep the scouting wording (left/right/up/down…) as written in `DATA`. `locationNoteLabel()` only capitalizes it.
- `updateStickySidebarSpacing()` measures the toolbar and sets `--guide-sticky-top`.
- Regular rooms:
  - `encHtml(e, r, room, ...)` renders a minion card.
  - `minionLabelParts`, `minionTitle` and `minionLoc` build titles like "Arcanine Minion <span class="pos-note">(Center)</span>".
- Realm boss rooms (`state.room==='boss'`):
  - `REALM_BOSS_ROOMS` is keyed `fire/water/psychic/steel`. Each entry is `{minions:[{pos, mons:[[name, level, ability?]]}], boss:[[name, level],...]}`.
  - Rendering goes through `bossMonHtml`, `bossRoomCardHtml(title, mons, leadName, cls)` and `renderRealmBossRoom(r)`.
  - Layout: minions 3 per row (Water: 2), a separator, then a "X Boss" title and a full-width boss card.
- Final Boss Room:
  - `FINAL_BOSS_ROOM` is keyed by boss (Groudon/Kyogre/Palkia/Dialga/Hoopa). Each entry is `{minions:[[[name, [r1,r2,r3], ability?],...],...], boss:[[name, [r1,r2,r3]]]}`, with the scouted levels at offset +0.
  - Rendering goes through `finalRoundPickerHtml`, `finalBossLineupHtml` (reuses `bossRoomCardHtml`), `finalBossSection` and `renderFinalBossRoom`.
  - Header: the title "Groudon Boss <span class="pos-note">(South West)</span>" (Hoopa: "Hoopa Unbound Boss (Center)"). Under it are clickable Round 1/2/3 pill buttons (`finalRoundPickerHtml`) instead of a subtitle.
  - Body:
    - Realm sections: a "Minions" label, 3 minion cards per row, a separator, then a boss line with its sprite, e.g. "Groudon Lv. 36". Hoopa has only the boss line.
    - The minion grid drops to 2 columns when the card is 561–740px wide, so the long "Mega …" names fit. It drops to 1 column at 560px and below.
  - Round buttons (`[data-final-round]`) set `state.bossRound`. The click handler on `#main` keeps the clicked button in place on screen.
- Levels always display as "Lv. N".

## Checks

- Syntax: extract the script and run `node --check` on it. For example, copy the text between `<script>` and `</script>` to a temp `.js` file.
- Visual: the browser pane refuses `file://`. Start the `hoopa-guide` config in `.claude/launch.json` (`python -m http.server 8765`) and open `http://localhost:8765/scattered_realm_dungeon.html`. Check each realm's Boss Room at desktop width and at ~375px.
