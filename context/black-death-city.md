# Black Death City

Playtest rulebook 1.21 (`rules/BlackDeathCity-Playtest-1.21.pdf`, replaced 1.20; same 203 pages, page numbers unchanged, 97 MB; read pages in ranges of 20 max). Guild Mercenaries pages 59-78: fighters list 63, armoury 64-68, Spell Lores 69, skills 70, fighter scrolls 73-78. Page numbers in the book are printed on the page, the PDF page numbers match.

## Page `lists/mine/black-death-city.html`
- Kill Team style: no phases, one card per distinct loadout (`FIGHTERS` in the page, weapons in `WEAP`). "Show fighter" chips filter to one card, tap again to show all (`localStorage` key `bdc-sel`).
- Roster (989 silver): High Wizard (Arcane Staff, Grimoire), Guild Wizard (Arcane Staff, Grimoire; replaced the Guild Cleric), Guild Champion (Full-Plate, Sword, Flail), Guild Champion (Full-Plate, Warhammer), Hunting Dog x3, Guild Mercenary x3 (Shield, Sword). Cost = recruit cost + gear.
- Wizard and Guild Wizard cards show all six spells of the Lore of Sanctioned Magic (the Saints lore stays in the JS, unused), rendered by `fill()` from `window.BDC_RULES.l`. Gear text (`g`), held-item rule are in `js/black-death-city-rules.js` and appear under "Rules reminders"; weapon trait texts (`t`) open from the trait chips.
- Spells are collapsed (`details`); signature spells are outlined red with a "Signature" tag: Wizard Eldritch Barrier + Flaming Weapon, Guild Wizard Eldritch Barrier (`sig` in `FIGHTERS`).
- Armour shown is the effective value (Full-Plate 4+, Shield makes 6+ into 5+).

## Page `lists/mine/black-death-hunters.html` (Captain's Warband)
- Second Guild Mercenaries warband, copy of the first page plus a full-width "Ranged weapons" table (`RANGED`); `localStorage` key `bdc2-sel`. Rule texts are shared with the first page in `js/black-death-city-rules.js` (traits Brace, Heavy, Misfire, Polearm, Reload and gear Grappling Hook, Silver Bullets, Torchlight, Wooden Stakes were added for it).
- Roster (source: user's spreadsheet screenshots, then edited): Guild Captain (Long Rifle, Grappling Hook, Dagger; skills Blackpowder Specialist = re-roll misfire, Crackshot = crit on natural 5-6), Witch Hunter's Apprentice x2 as two cards (one with Wooden Stakes 201s, one without 196s; Blackpowder Pistol, Silver Bullets, Full-Plate, Halberd; Torchlight 4s is carried in the stash, shown under "Stash", not used for now, so the Halberd is not Unwieldy), Hunting Dog x2, Guild Mercenary x2 (Shield, Axe; Cuirass removed by the user), Guild Recruit x3 (Shield, Mace). `stash` items count toward the cost but not toward equipment/held-item rules.
- Page total 996 silver (the user's first sheet said 998 and priced the Torchlight at 5s; the book price 4s is used). Wooden Stakes (Rare 0-1) is on one Apprentice only, as the book requires.
- Apprentice and Captain skills are not in the Seasoned Warrior line; Captain picks 2 (Veteran of the City).

## Status
Page is final (user decision). Page weight: HTML 4.9 KB gzipped, rules JS 2.5 KB.

## Decisions
- Skills: Champion (Sword, Flail) has Right On Time, Champion (Warhammer) has Feint (Old Dogs, p.63). The Seasoned Warrior line was removed from the Champion cards on purpose; do not re-add.
- Trait chips: tapping shows the full text under the weapons table; one open per card.

## Open points
- The High Wizard has no skills chosen (Veteran of the City / Master of Spellcraft picks beyond the signature spells).
- Weapon trait texts (Weapon Traits section, rulebook pp. 26-28) are used in full; tapping a trait chip shows them. Other "pg xx" references in the book are still placeholders.

## Rules reference page `lists/mine/black-death-rules.html`
Rulebook 1.21. Page-size limit not enforced (currently HTML 4.6 KB, JS 64.6 KB gzipped). Rule text lives in `js/black-death-rules.js` (`window.BDR_RULES`, 91 keys, one per `data-k` slot, filled by `fill()` after load); sections are collapsed `<details class="rl">` inside chapter `<details class="ch">`, sub-sections `.sub`. Linked from the roster page header and as a second card in the Black Death City group on `index.html`.

### Layout
- Two columns (`<div class="col">` in `main`, from 760px; stacked below), each a single grid track `minmax(0,1fr)`. Left "Core rules": Core Concepts, Battles, Scenarios, Warbands (rulebook Chapter 4), Campaigns. Right "Factions": Guild Mercenaries, Verminkin, Death Covens, The Blighted Cloister, Nachtwraiths. Chapter titles have no "Chapter X" prefix.
- Nothing scrolls sideways: tables are `width:100%` with wrapping cells, no `overflow-x`. Checked at 320, 375, 760, 834 and 1112px with every section open, in all three column-width states (script comparing each element's right edge with its column).
- Column width switch (top right, from 760px, hidden below): "25 | 75", "50 | 50" (default), "75 | 25" (left | right), set through `--l` / `--r` on `main`, saved in `localStorage` key `bdr-split` (try/catch). In a narrow column (container query `max-width:330px` on `.col`) the weapon tables (`.wt`) turn into flex rows: name on its own line, label/value cells below, traits under it.
- Search (one box): matches section and sub-section titles, plus weapon, armour and item names (first cell of the `.w` tables and bold names in the armoury items, selector `[data-k$=arm] p>b`); matching sections open, the matching cell is outlined (`.hit`). Core-rules text is matched by titles only. Each result stays in its own column: a column with no match is emptied (heading hidden, class `nores`) but keeps its grid track, so the other column keeps its width.

### Core rules content
- Chapter 1 (pp. 7-16), Chapter 2 (pp. 17-34; the Weapon Traits section, key `traits`, sits after Ranged Attack Action: one collapsed sub-section per trait, 21 traits in alphabetical order, each with its short summary in italics, and the Misfire roll table; page numbers 28-29 in 1.21, the section moved in 1.21 from pp. 29-30 and the table class `nw` keeps its first column from wrapping), general part of Chapter 3 (pp. 35-36; the nine scenarios from p. 37 are left out), Chapter 4 general (printed pp. 55-57: Recruiting a Warband, Steps 1-6, Skills with the Veteran Skills; keys `c4*`), Chapter 5 Campaigns (pp. 161-194, 15 sections; entries of Holdings, Step 4 and Curiosities and Relics sit under one more collapsed sub-section each).
- Left out on purpose: the Wargear section (pp. 13-15), worked examples (also Example Step One / Exploration Roll, underdog example, battle-schedule table), example boxes, diagram captions, "Eg." labels, flavour text, the Relic Weapons (Chapter 5, 51-66). Short "(eg. ...)" clauses inside a rule sentence are kept. Chapter 2 is split by topic (Moves / Moving, Melee / Resolving Attacks); the spell example is dropped.

### Faction chapters
- Printed pages: Guild Mercenaries 59-78 (keys `gm*`), Verminkin 82-100 (`vk*`), Death Covens 102-121 (`dc*`), The Blighted Cloister 123-141 (`bc*`), Nachtwraiths 143-160 (`nw*`). The PDF page number is the printed number + 1. The book has five factions although its contents list names four.
- Each chapter has eight sections: Origins, Strongholds, Stronghold Upgrades, Fighters List, Armoury (one collapsed table per wargear list, then Melee Weapons, Ranged Weapons, Armour, Items, Held Items where the book has them), Spell Lores, Skills, Fighter Scrolls (nested collapsed sub-sections per group and fighter).
- Conventions: rule text copied from the book, "pg xx" placeholders kept. Left out: flavour text (chapter intros, origin, stronghold and upgrade descriptions, scroll quotes), the Names (and Cloister Epithets) tables, the weapon-trait reminders repeated on scroll pages (already in the armoury), the worked example in Vessel of Black Rot. Weapon tables use short headers (Att, Dmg, Crit, Traits) with a legend line, traits on a second row under each weapon (classes `w wt wn` / `w wt wp`); fighter stats are a wrapping row of label/value pairs (`.st`).
- Specifics: Death Covens has 17 scroll entries (the Lycanfell Beast, the Noble's transformed form, has no cost and no starting experience); Nachtwraiths has no Beasts and no armour list; Death Covens has no Held Items rule.
- Book inconsistencies kept as printed (still present in 1.21): "a Executioner's Axe" (Nachtwraiths Executioner), "biting fangs bite" (Death Covens Dire Bat), "Grave-wretch(es)" in the Nachtwraiths upgrades (p.147) next to "Grave Wretch" elsewhere, the intro sentence "four different factions" in Chapter 4 (the factions list itself says 5).
- How the text was checked (repeat for any new chapter): word-by-word comparison of the page text with `pdftotext` of the book pages (nothing on the page missing from the book; differences only the short table headers and names the book wraps over two lines), weapon rows, wargear prices and every scroll's cost and stats against the layout text, wrapped rows by eye. The generator scripts were throwaway (Python writing the `BDR_RULES` lines); entries can also be edited by hand.

### Version 1.21 update (replaced 1.20)
- Compared 1.20 and 1.21 page by page with 10 parallel reviewer agents (one per section, report only; edits applied by hand). Despite "typos only" there were real changes; those on the page were applied:
  - Arcane Action (`arcane`): the casting roll is now one die (2d6 if power was drawn) plus the caster's Willpower once; before, Willpower was added to every die. The "Casting Roll = d6 + Willpower" formula box is not reproduced (same fact as the sentence above it). The Outnumbered "(see diagram opposite)" is not added (diagrams are left out).
  - Chapter 4 factions list (`c4s1`): 5 factions, Nachtwraiths added.
  - Death Covens Manservant, Master's Bidding: "each time this fighter makes a melee attack".
  - Nachtwraiths: Old Village Hall recruits a Grave Wretch (not a Shade), "must make a flee test", "Grave Wretches"; fighters list "Banshee Matriarch", Banshee Witch 135s; Banshee Witch Blade 4+ (was 3+); keywords Executioner and Wraith Champion now "Wraith, Undead, Fly" (were Mercenary, Human), Banshee Matriarch and Banshee Witch gain "Banshee"; Wraith List gains Halberd 34s and a separate "Wraith Ranged Weapon List" (Cursed Crossbow 30s) which the Wraith henchman may also use; "Cursed Candelabra" spelling, Wretch List Flail 14s and Candelabra 15s (order Dagger, Flail, Sword); skills "Mighty Apparitions", "friendly Henchmen", Reaper only mentions the Scythe.
  - Not on the page (left-out content): Wargear table p.15 (Long Rifle 70s without Unwieldy, Sword 18s), Guard trait typo fix, scenario wording (Scenario IX Twist 4 "First to Arrive" changed to +1 to run rolls in the first round; "domination" marks are now "victory" marks), Nachtwraiths House of Mercy flavour text.
  - No change in: Chapters 1, 2 (other than Arcane), 5, Guild Mercenaries, Verminkin (armoury title now "Verminkin Armoury" in the book too), The Blighted Cloister, and the roster page data (checked against 1.21, 989 silver unchanged).
- Roster page notes (differences from the book that exist in both versions, left as is): Off-hand trait header and "action" wording, a missing comma in Guard "parry a hit, (but not a critical hit)", and some paraphrased spell wording (Flaming Weapon, Eldritch Barrier, Umbral Vortex).
