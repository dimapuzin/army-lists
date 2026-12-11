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
- Rulebook 1.20, Chapter 1 Core Concepts (pp. 7-16), Chapter 2 Battles (pp. 17-34) and the general part of Chapter 3 (pp. 35-36: Determining the Scenario, Battle Groups, Reserve, Treasure; the nine scenarios from p. 37 are left out): 27 collapsed `<details class="rl">` sections, one per rulebook section, rule text in `js/black-death-rules.js` (`window.BDR_RULES`, keyed by the `data-k` slots, filled by `fill()` after load). Page-size limit not enforced (HTML 2.3 KB, JS 12.7 KB gzipped).
- Left out on purpose: the whole Wargear section (pp. 13-15), Weapon Traits (pp. 28-30), Chapter 3 onwards, all worked examples, example boxes, diagram captions and "Eg." labels. Short "(eg. ...)" clauses inside a rule sentence are kept.
- The Chapter 2 sections are split by topic (e.g. Moves / Moving, Melee / Resolving Attacks); the templates section keeps the Blast and Flame rules; the spell example (Twilight Translocation) is dropped.
- Linked from the roster page header and as a second card in the Black Death City group on `index.html` (the roster card is a single `<a>`, so no nested link).
- Chapter 5 Campaigns (pp. 161-194) added as a fourth collapsed chapter (15 sections: overview, playing, underdog bonuses, strongholds, holdings (the 25 holding entries are sub-sections of Holdings), the seven aftermath steps, curiosities and relics; the exploration results, curiosity entries and relic entries are sub-sections of Step 4, Curiosities and Relics). Left out: the Relic Weapons (51-66: ranged/melee relics, Legendary Blade and its property tables), flavour text, the worked examples (Example Step One, Example Exploration Roll, underdog example, battle-schedule table). Chapter 4 (Warbands) is not on the page. JS is now about 29 KB gzipped.
- In Holdings, Step 4, Curiosities and Relics the individual entries sit under one more collapsed sub-section each ("Holding entries", "Exploration results", "Curiosity entries", "Relic entries"); the search handles the extra nesting.
