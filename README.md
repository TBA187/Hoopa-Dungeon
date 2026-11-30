# Hoopa Dungeon: Scattered Realm Dungeon Guide

An interactive scouting guide for the **Scattered Realm Dungeon** (Hoopa Dungeon) in *Pokémon Revolution Online*.

The guide is a **single HTML file** (`scattered_realm_dungeon.html`). It needs no install, no internet connection and no other files. Download it and open it in any modern browser, or send the file to a friend.

## Features

- **All four realms:**
  - 🔥 Fire Realm / Scorched Abyss (Groudon)
  - 🌊 Water Realm / Tidal Hollow (Kyogre)
  - 🔮 Psychic Realm / Spatial Chasm (Palkia)
  - ⚙️ Steel Realm / Eternity Trench (Dialga)
- **Room-by-room minions:** each room lists its minion Pokémon with levels, abilities and position (Left, Center, Right, South Mid and so on).
- **Boss Rooms:** each realm's boss room shows the minions you must defeat first, then the boss's full team.
- **Level scaling:** pick your party position and boss round, and the levels update automatically.
- **Search:** find any Pokémon across all realms and rooms.
- **Final Boss Room:** the minions and bosses for each realm plus Hoopa-Unbound, with levels for all three rounds.
- **Works on any screen size:** phone, tablet and desktop.

## Usage

1. Download `scattered_realm_dungeon.html`.
2. Double-click it to open it in your browser (Chrome, Edge, Firefox or Safari).

That's it. Everything (styles, data, sprites list and background image) is built into the file.

## Development

There is no build step. Edit `scattered_realm_dungeon.html` directly.

To preview it with a local server (optional):

```sh
python -m http.server 8765
```

Then open <http://localhost:8765/scattered_realm_dungeon.html>.

See [`CLAUDE.md`](CLAUDE.md) for a map of the file's structure and code.
