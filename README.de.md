<p align="right"><a href="README.md">🇬🇧 English</a> · 🇩🇪 Deutsch</p>

# Frost Grind

Ein Browser-Roguelike zum AoE-Grinden: Ein Magier räumt riesige Mob-Packs weg, baut sich einen Run aus Karten, Runen und Relikten und macht weiter, bis der Bildschirm voll ist. TypeScript, three.js, keine Modell- oder Textur-Assets: Figuren und Effekte entstehen prozedural. (AoE = Area of Effect, Flächenschaden. Inspiriert vom Magier in WoW Classic.)

**Spielen:** https://saosgonegametry02.vercel.app/

<!-- SCREENSHOT: laufender Run, Frost-Nova trifft ein Pack auf einer generierten Map, HUD und Hotbar sichtbar -->
<!-- SCREENSHOT: Charakterfenster mit einem Gear-Set an der Figur -->

> **In Arbeit.** Spielbarer Prototyp. Die meisten Zahlen sind Platzhalter (`// PH`), nur Desktop.

## Die vier Zeilen

- **Warum:** Ich wollte herausfinden, was AoE-Grinden in einem Roguelike spaßig macht: welche Spells, welches Tempo, welches Balancing. Ein Prototyp ist der schnellste Weg, das zu testen.
- **Was ich gebaut habe:** Eine komplette Spielschleife in rund 36.000 Zeilen TypeScript: Strichmagier mit mehreren Figuren und Strichkrieger, Map-Generator mit Seed und 5 Themes, Mobs aus Kategorie + Zusatz + Theme-Skin, Bosse, Wellen und ein Belagerungsmodus ohne Mob-Obergrenze, Gear in 5 Slots mit Sets an der Figur, Weltkarte, Portale, Spielstand-Codes und lokale Rangliste. Oberfläche auf Deutsch und Englisch.
- **Das Schwierige:** Der Code ist schnell gewachsen, durch viele agentengestützte Sessions. Dann habe ich ihn nur lesend durchleuchten lassen (fünf Audits: Duplikate, Architektur, Benennung, Komplexität, toter Code). 88 von 206 Modulen hingen in einem einzigen Import-Kreis, der Init-Abstürze verursachte; der Zustand war ungetypt (mit `noImplicitAny` 4.212 Fehler); und ein Ladefehler konnte einen Spielstand still durch einen leeren ersetzen. Ich habe in kleinen Schritten umgebaut („Verhalten gleich“), Player-, Gear- und UI-Module zerlegt, Hooks statt zirkulärer Imports eingeführt, eine Schema-Version im Spielstand und ein Backup kaputter Stände ergänzt und Leitplanken gesetzt: `check:cycles`, `check:strict`, `check:i18n` und Seed-Snapshot-Tests. Siehe [`docs/audit/gesamt.md`](docs/audit/gesamt.md).
- **Als Nächstes:** Die Platzhalterwerte ausbalancieren, weiter Richtung strict TypeScript, und Mobile-Unterstützung (derzeit gesperrt).

Gebaut mit Claude Code als Helfer. Ich entscheide, prüfe und teste.

## Features

- Strichmagier mit mehreren Figuren und Zauberschulen, Strichkrieger (Modus „Real Men“)
- Mob-Modi: Packs auf der Karte oder Belagerung (Mobs vom Rand, ohne Obergrenze, immer mehr)
- Run-Aufbau: Level-Karten, Runen, Relikte, Mods, lokale Rangliste
- Maps aus einem Seed (gleicher Seed, gleiche Map, per Snapshot-Test abgesichert), 5 Themes, Portale und Weltkarte
- Gear in 5 Slots mit Sets, an der Figur sichtbar; Map-Objekte wie Schreine, Truhen mit Mimic und Explosiv-Fässer
- Bosse, Champion-Packs mit Affixen, Wellen-Modus
- Spielstand-Codes und versioniertes Speicherformat
- Oberfläche auf Deutsch und Englisch; Gamepad-Unterstützung
- Dev-Werkzeuge: VFX-Labor (`/vfx.html`) und Figuren-Test (`/strich.html`)

## Tech-Stack

TypeScript · three.js · Vite (Single-File-Build) · Vitest · eigene Skripte für Import-Kreise, strikte Typen und i18n

## Schnellstart

```bash
npm install
npm run dev          # Spiel, dazu /vfx.html und /strich.html
npm run build        # eine dist/index.html
```

Prüfungen:

```bash
npm run check        # tsc
npm run check:i18n   # alle Texte in DE und EN
npm run check:cycles # Import-Kreise dürfen nicht steigen
npm run check:strict # Dateien, die frei von implizitem any bleiben müssen
npm test             # vitest, u. a. Seed-Snapshots der Maps
```

## Projektstruktur

```
src/            Spielcode (Loop, State, Run, Player, Mapgen, Mobs, Bosse, Spells, Gear, UI, VFX)
tests/          Vitest-Tests und Seed-Snapshots
scripts/        Prüfungen für Kreise, strikte Typen und i18n
docs/           Übersicht, Architektur, Audits, Specs (Deutsch)
```

Einstieg: [docs/overview.md](docs/overview.md) und [docs/architecture.md](docs/architecture.md).

## Credits

Die Zonennamen sind von WoW Classic inspiriert. World of Warcraft ist eine Marke von Blizzard Entertainment; dies ist ein Fan-Projekt ohne Verbindung zu Blizzard. Es werden keine Blizzard-Logos, -Modelle oder -Grafiken verwendet. Die Schriften (Cinzel, Oswald, UnifrakturCook, Barlow, Barlow Condensed, Anton) liegen selbst gehostet in `src/assets/fonts/` unter der SIL Open Font License; der Lizenztext liegt je Familie daneben (`OFL.txt`).

## Lizenz

[MIT](LICENSE)
