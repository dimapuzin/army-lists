# Black Death City

Playtest rulebook 1.20 (`rules/BlackDeathCity-Playtest-1.20.pdf`, 97 MB; read pages in ranges of 20 max). Guild Mercenaries pages 59-78: fighters list 63, armoury 64-68, Spell Lores 69, skills 70, fighter scrolls 73-78. Page numbers in the book are printed on the page, the PDF page numbers match.

## Page `lists/mine/black-death-city.html`
- Kill Team style: no phases, one card per distinct loadout (`FIGHTERS` in the page, weapons in `WEAP`). "Show fighter" chips filter to one card, tap again to show all (`localStorage` key `bdc-sel`).
- Roster (989 silver): High Wizard (Arcane Staff, Grimoire), Guild Wizard (Arcane Staff, Grimoire; replaced the Guild Cleric), Guild Champion (Full-Plate, Sword, Flail), Guild Champion (Full-Plate, Warhammer), Hunting Dog x3, Guild Mercenary x3 (Shield, Sword). Cost = recruit cost + gear.
- Wizard and Guild Wizard cards show all six spells of the Lore of Sanctioned Magic (the Saints lore stays in the JS, unused), rendered by `fill()` from `window.BDC_RULES.l`. Gear text (`g`), held-item rule are in `js/black-death-city-rules.js` and appear under "Rules reminders"; weapon trait texts (`t`) open from the trait chips.
- Spells are collapsed (`details`); signature spells are outlined red with a "Signature" tag: Wizard Eldritch Barrier + Flaming Weapon, Guild Wizard Eldritch Barrier (`sig` in `FIGHTERS`).
- Armour shown is the effective value (Full-Plate 4+, Shield makes 6+ into 5+).

## Status
Page is final (user decision). Page weight: HTML 4.9 KB gzipped, rules JS 2.5 KB.

## Decisions
- Skills: Champion (Sword, Flail) has Right On Time, Champion (Warhammer) has Feint (Old Dogs, p.63). The Seasoned Warrior line was removed from the Champion cards on purpose; do not re-add.
- Trait chips: tapping shows the full text under the weapons table; one open per card.

## Open points
- The High Wizard has no skills chosen (Veteran of the City / Master of Spellcraft picks beyond the signature spells).
- Weapon trait texts (Weapon Traits section, rulebook pp. 26-28) are used in full; tapping a trait chip shows them. Other "pg xx" references in the book are still placeholders.

## Rules reference page `lists/mine/black-death-rules.html`
Rulebook 1.20. Page-size limit not enforced (currently HTML 4.6 KB, JS 64.6 KB gzipped). Rule text lives in `js/black-death-rules.js` (`window.BDR_RULES`, 90 keys, one per `data-k` slot, filled by `fill()` after load); sections are collapsed `<details class="rl">` inside chapter `<details class="ch">`, sub-sections `.sub`. Linked from the roster page header and as a second card in the Black Death City group on `index.html`.

### Layout
- Two columns (`<div class="col">` in `main`, from 760px; stacked below), each a single grid track `minmax(0,1fr)`. Left "Core rules": Core Concepts, Battles, Scenarios, Warbands (rulebook Chapter 4), Campaigns. Right "Factions": Guild Mercenaries, Verminkin, Death Covens, The Blighted Cloister, Nachtwraiths. Chapter titles have no "Chapter X" prefix.
- Nothing scrolls sideways: tables are `width:100%` with wrapping cells, no `overflow-x`. Checked at 320, 375, 760, 834 and 1112px with every section open, in all three column-width states (script comparing each element's right edge with its column).
- Column width switch (top right, from 760px, hidden below): "25 | 75", "50 | 50" (default), "75 | 25" (left | right), set through `--l` / `--r` on `main`, saved in `localStorage` key `bdr-split` (try/catch). In a narrow column (container query `max-width:330px` on `.col`) the weapon tables (`.wt`) turn into flex rows: name on its own line, label/value cells below, traits under it.
- Search (one box): matches section and sub-section titles, plus weapon, armour and item names (first cell of the `.w` tables and bold names in the armoury items, selector `[data-k$=arm] p>b`); matching sections open, the matching cell is outlined (`.hit`). Core-rules text is matched by titles only. Each result stays in its own column: a column with no match is emptied (heading hidden, class `nores`) but keeps its grid track, so the other column keeps its width.

### Core rules content
- Chapter 1 (pp. 7-16), Chapter 2 (pp. 17-34), general part of Chapter 3 (pp. 35-36; the nine scenarios from p. 37 are left out), Chapter 4 general (printed pp. 55-57: Recruiting a Warband, Steps 1-6, Skills with the Veteran Skills; keys `c4*`), Chapter 5 Campaigns (pp. 161-194, 15 sections; entries of Holdings, Step 4 and Curiosities and Relics sit under one more collapsed sub-section each).
- Left out on purpose: the Wargear section (pp. 13-15), Weapon Traits (pp. 28-30), worked examples (also Example Step One / Exploration Roll, underdog example, battle-schedule table), example boxes, diagram captions, "Eg." labels, flavour text, the Relic Weapons (Chapter 5, 51-66). Short "(eg. ...)" clauses inside a rule sentence are kept. Chapter 2 is split by topic (Moves / Moving, Melee / Resolving Attacks); the spell example is dropped.

### Faction chapters
- Printed pages: Guild Mercenaries 59-78 (keys `gm*`), Verminkin 82-100 (`vk*`), Death Covens 102-121 (`dc*`), The Blighted Cloister 123-141 (`bc*`), Nachtwraiths 143-160 (`nw*`). The PDF page number is the printed number + 1. The book has five factions although its contents list names four.
- Each chapter has eight sections: Origins, Strongholds, Stronghold Upgrades, Fighters List, Armoury (one collapsed table per wargear list, then Melee Weapons, Ranged Weapons, Armour, Items, Held Items where the book has them), Spell Lores, Skills, Fighter Scrolls (nested collapsed sub-sections per group and fighter).
- Conventions: rule text copied from the book, "pg xx" placeholders kept. Left out: flavour text (chapter intros, origin, stronghold and upgrade descriptions, scroll quotes), the Names (and Cloister Epithets) tables, the weapon-trait reminders repeated on scroll pages (already in the armoury), the worked example in Vessel of Black Rot. Weapon tables use short headers (Att, Dmg, Crit, Traits) with a legend line, traits on a second row under each weapon (classes `w wt wn` / `w wt wp`); fighter stats are a wrapping row of label/value pairs (`.st`).
- Specifics: Death Covens has 17 scroll entries (the Lycanfell Beast, the Noble's transformed form, has no cost and no starting experience); Nachtwraiths has no Beasts and no armour list; Death Covens has no Held Items rule.
- Book inconsistencies kept as printed: "Banshee Matriach" and "Cursed Candelebra" in the Nachtwraiths lists, Banshee Witch 145s in the fighters list but 135 silver on its scroll, Flail 18s in the Wretch List (14s elsewhere), "Mighty Apperations", "a Executioner's Axe", the "Cloister Armoury - Items" page title on a Nachtwraiths page, "must makes", "biting fangs bite" (Dire Bat).
- How the text was checked (repeat for any new chapter): word-by-word comparison of the page text with `pdftotext` of the book pages (nothing on the page missing from the book; differences only the short table headers and names the book wraps over two lines), weapon rows, wargear prices and every scroll's cost and stats against the layout text, wrapped rows by eye. The generator scripts were throwaway (Python writing the `BDR_RULES` lines); entries can also be edited by hand.
