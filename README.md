<p align="right">🇬🇧 English · <a href="README.de.md">🇩🇪 Deutsch</a></p>

# Frost Grind

A browser roguelike about AoE grinding: a mage clears huge packs of mobs, builds a run from cards, runes and relics, and keeps going until the screen is full. TypeScript, three.js, no model or texture assets: figures and effects are built procedurally. (AoE = area of effect. Inspired by playing a mage in WoW Classic.)

**Play it:** https://saosgonegametry02.vercel.app/

<!-- SCREENSHOT: a run in progress, frost nova hitting a pack on a generated map, HUD and hotbar visible -->
<!-- SCREENSHOT: character window with a gear set shown on the figure -->

> **Work in progress.** It is a playable prototype. Most numbers are placeholders (`// PH`), and it is desktop only.

## The four lines

- **Why:** I wanted to find out what makes AoE grinding fun in a roguelike: which spells, which pacing, which balance. A prototype is the quickest way to test that.
- **What I built:** A complete game loop in about 36,000 lines of TypeScript: a stick mage with several figures and a stick warrior, a seeded map generator with 5 themes, mobs built from category + modifier + theme skin, bosses, waves and a siege mode with no mob cap, gear in 5 slots with sets shown on the character, a world map, portals, save codes and a local leaderboard. UI in German and English.
- **The hard part:** The code grew fast through many agent-assisted sessions. I then had it audited read-only (five audits: duplication, architecture, naming, complexity, dead code). 88 of 206 modules sat in one import cycle, which caused init crashes; state was untyped (`noImplicitAny` would report 4,212 errors); and a load error could silently replace a save with an empty one. I refactored in small steps ("behavior unchanged"), split the player, gear and UI modules, used hooks instead of circular imports, added a save schema version and a backup of broken saves, and put guards in place: `check:cycles`, `check:strict`, `check:i18n` and seed snapshot tests. See [`docs/audit/gesamt.md`](docs/audit/gesamt.md).
- **Next:** Balance the placeholder numbers, keep moving towards strict TypeScript, and add mobile support (currently locked).

Built with Claude Code as a helper. I decide, review and test.

## Features

- Stick mage with several figures and spell schools, stick warrior ("Real Men" mode)
- Mob modes: packs on the map, or siege (mobs from the edge, no cap, ever more)
- Run structure: level cards, runes, relics, modifiers, local leaderboard
- Generated maps from a seed (same seed, same map, covered by a snapshot test), 5 themes, portals and a world map
- Gear in 5 slots with sets, shown on the figure; map objects such as shrines, chests with mimics and explosive barrels
- Bosses, champion packs with affixes, wave mode
- Save codes and a versioned save format
- German and English UI; gamepad support
- Dev tools: VFX lab (`/vfx.html`) and figure test (`/strich.html`)

## Tech stack

TypeScript · three.js · Vite (single-file build) · Vitest · own scripts for import-cycle, strict-typing and i18n checks

## Quick start

```bash
npm install
npm run dev          # game, plus /vfx.html and /strich.html
npm run build        # one dist/index.html
```

Checks:

```bash
npm run check        # tsc
npm run check:i18n   # all texts in DE and EN
npm run check:cycles # import cycles must not grow
npm run check:strict # files that must stay free of implicit any
npm test             # vitest, including map seed snapshots
```

## Project structure

```
src/            game code (loop, state, run, player, mapgen, mobs, bosses, spells, gear, ui, vfx)
tests/          vitest tests and seed snapshots
scripts/        cycle, strict and i18n checks
docs/           overview, architecture, audits, specs (German)
```

Start with [docs/overview.md](docs/overview.md) and [docs/architecture.md](docs/architecture.md). The docs are in German.

## Credits

Zone names are inspired by WoW Classic. World of Warcraft is a trademark of Blizzard Entertainment; this is a fan project and is not affiliated with or endorsed by Blizzard. No Blizzard logos, models or art are used. Fonts (Cinzel, Oswald, UnifrakturCook, Barlow, Barlow Condensed, Anton) are self-hosted in `src/assets/fonts/` under the SIL Open Font License; the license text is next to each family (`OFL.txt`).

## License

[MIT](LICENSE)
