# Army Lists

A small static website of table references for tabletop army lists (Warhammer 40,000, Age of Sigmar, Kill Team, Black Death City, Legions Imperialis). The main page lists every army; each army opens its own reference page.

Hosted on GitHub Pages — plain HTML/CSS/JS, no build step.

## Structure

```
index.html              Main page: cards linking to each army list ("Lists" and "Friendly Lists")
jsons/
  mechs-list.json       BattleScribe-style roster export (source for unit stats and tags)
lists/
  mine/                 My own lists, one HTML page each
    machine-spirit.html   Adeptus Mechanicus – The Inevitable Force of Machine Spirit
    cities-of-sigmar.html Age of Sigmar – Cities of Sigmar
    sanctifiers.html      Kill Team – Sanctifiers
    black-death-hunters.html  Black Death City – Captain's Warband
    black-death-rules.html  Black Death City – rules reference (core rules and five factions)
    legions-imperialis.html  Legions Imperialis – Ranger Brigade (Solar Auxilia)
  friendly/             Other players' lists
    ironwall.html         Legions Imperialis – BG-XIV «Ironwall» (Death Guard)
rules/                  Source rulebook PDFs (Black Death City playtest 1.21)
js/                     One <list>-rules.js per list: rule texts loaded after the first render
context/                Per-game notes (sources, data layout, conventions, pitfalls)
```

Each list page has inline CSS and JS, loads its rule texts from `js/<name>-rules.js` (`../../js/` from the page), and links back to `../../index.html`.

## Machine Spirit list

Warhammer 40,000 (11th edition) Adeptus Mechanicus reference, built for an iPad Air 3 at the table. Every ability and stratagem is grouped by game phase, with an Imperative / canticle / Icon of War tracker (saved in browser storage), a per-unit filter (Show unit, grouped into Characters / Infantry / Vehicle) and a unit profile panel with keyword tags. A "↑ Top" button in the phase bar jumps back to the top, and the "Start of battle round" section is collapsed by default. Unit stats come from `jsons/mechs-list.json`. Rule data is embedded in the page as JavaScript (`E`, `PHASES`, `REMIND`, `PROFILES`). Design notes and open rules questions are in `CLAUDE.md`.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

then visit <http://localhost:8000>.

## Add a new list

1. Read `context/README.md` and the file for the game.
2. Create `lists/mine/<name>.html` (or `lists/friendly/<name>.html`) and `js/<name>-rules.js` (copy a list of the same game as a starting point, keep the "← All army lists" back link, and give it its own `localStorage` key).
3. Add a `.card` link to it in `index.html` ("Lists" for my own, "Friendly Lists" for other players') and a row in `context/README.md`.
4. Commit and push to `main`.

## Deployment

GitHub Pages serves the `main` branch from the repository root (Settings → Pages → Deploy from a branch → `main` / `/ (root)`). Use relative links only, since the site lives under `/<repo-name>/`.
