# Liber import review: what was in the repo, what was missing, what was changed

Reviewed: `LeonisAstra/30K-4-All` (HEAD `9c511ff`) against Liber Panoptica v5.3,
Liber Centura v1.6, Liber Imperatus v1.2, Liber Ingenium v1.3 and Liber Antiquia v1.6.

## 1. Headline finding

Most of the Liber data **is** in the repo, but a large part of it is not reachable.
Of the 277 units defined in the Liber-derived catalogues, **220 had no `entryLink` anywhere**,
so they could not be added to a roster at all. This, more than missing data, is why the
books looked absent in the app.

| Catalogue | Units defined | Reachable before | Reachable now |
|---|---:|---:|---:|
| Centura Library (generic units, pp.6-60) | 31 | 0 | 31 (in all 18 Legion catalogues) |
| PO - Mechanicum (Ingenium) | 44 | 4 | 44 |
| PO - Solar Auxilia (Imperatus) | 36 | 0 | 35 (Aethon skipped, see below) |
| PO - Imperialis Militia (Imperatus) | 44 | 0 | 44 |
| PO - Questoris Knights (Ingenium) | 3 | 0 | 3 |
| PO - Asuryani (Antiquia) | 57 | 0 | **0 (not done)** |
| PO - Saedath (Antiquia) | 8 | 0 | **0 (not done)** |
| PO - Legio Custodes / Sisters of Silence / Traders Militant | 54 | 53 | 53 (already wired) |

## 2. What I changed (22 catalogue files, all additive, 0 lines removed)

**A. Wired the orphaned units** (follows the existing `[Imperatus] Custodes` pattern):
catalogue link to the library + root `entryLink`s carrying the force-org category
(taken from each unit's own primary category). Possessed Legionnaires and Mutated Spawn
are hidden unless the force is Traitor (the book restricts them).
Hosts: all 18 `2022 - LA - *.cat`, `2022 - Mechanicum.cat`, `2022 - LI - Solar Auxilia.cat`,
`2022 - Imperialis Militia.cat`, `2022 - Questoris Household.cat`.
`Solar Auxilia Aethon Heavy Sentinel Squadron` was skipped because the official free-rules
version already exists in the repo.

**B. Added 28 Legion-specific characters from Centura pp.98-213** to their Legion catalogues,
each with stat line, wargear, weapon profiles, special rules (linked to existing rules where
one exists), once-per-force limits for Unique/0-1 units, and a root link in HQ:
Luther, Merir Astelan | Fabius Bile, Solomon Demeter, Marius Vairosean | Barabas Dantioch,
Volk-Sa'ra'ram, Barban Falk, Warsmith Berossus, Berossus Interred, Warsmith Toramino |
Targutai Yesugei, Shiban Khan | Nassir Amit, Azkaellon | Castrmen Orth, Iron-Father Kardozia,
Lord Crius, Gabriel Santar | Delvarus | Aeonid Thiel | Tarik Torgaddon | Hol Beloth,
Sor Talgron | Artellus Numeon | Nykona Sharrowkyn, Navar Hef | Omegon.

**C. (v3) Added 30 Legion squads and vehicles from Centura pp.101-209**, linked into their
Legion catalogues: Inner Circle Indomitus Squad, Terata Enhanced Warriors, Dominator Tartaros
Cohort, Rhino Castellan (defined only, see below), Ebon Keshig Cataphractii Cohort, Varagyr
Tartaros Terminators, Huscarl Indomitus Terminators, Contekar Cataphractii Terminators,
Sanguinary Guard, Helfather Covenant, Iron Revenants, Triarii Phalanx, Devourers Terminators,
Red-Marked Squad, Deathshroud Cataphractii, Grave Warden Tartaros, Khenetai Isirian Cabal,
Sekhmet Tartaros Cabal, Luperci Squad, Rukal Breacher Squad, Rhetorka Mher Squad, Anointed
Cohort, Infernus Strike-Clade, Ar'Kan Attack Speeder, Firestorm Bombard Squadron, Infernus
Predator Squadron, Raptors (Proto-Astartes and Mutated), Deliverers Tartaros, Darkwing Gunship.
Modelling follows the repo convention: unit cost is the base, the main body model carries the
per-model cost (min = starting size, max = start + "up to N additional"), option groups sit
inside the model entry with max 1 and costed links. Known limits of that convention: "for every
five models" caps and "per model" costs are not enforced by constraints/multipliers. Option
items with no shared entry (about 60) were created as costed name-only entries. Rhino Castellan
is a Dedicated Transport and has no root link; Gendor Skraivok (p.140) was skipped because its
options page has a multi-column layout that needs hand entry. Huscarl-Master Indomitus has no
stat row of its own in the book text, so it shares the Huscarl profile (please check p.136).
Stats and points were spot-checked against the PDF for five squads/vehicles.

**D. (v4) Added Consul upgrades and Rites of War from Centura.**
- 8 Legion Consul upgrades in the shared "Legiones Consularis" group of `2022 - Legiones Astartes.cat`,
  hidden until that Legion is selected: Lord Cypher (DA, +50), Kakophonix Prime (EC Hereticus, +40),
  Priest of Iron (SW, +45), Seraphim Majoris (BA, +45), Lanistus (WE, +35), Alchymus (DG, +35),
  Pyre Guard (Sal, +35), Animatus (AL, +50). Plus 2 generic ones: Terran-Born Crusader (Loyalist,
  +30) and Lodge Master (Traitor, +30). Each carries the page's rules text as an Ability profile and
  the weapon profiles from its table (Xenobane Cannons, Sonic weapons, Helfrost Pistol,
  Conflagration meltas, Hydra's Teeth). Rules and weapon swaps that affect OTHER units (for example
  "upgrade all Heavy Bolters to Xenobane Cannons") are described in the text but not wired as
  automatic option changes.
- 9 Rites of War in the shared "Rites of War" group of `2022 - Horus Heresy.gst`, modelled the same way as
  Panoptica's The Stone Gauntlet (text-only Effects/Limitations, hidden unless the Legion is
  selected): The Iron Without (Loyalist only), Bolt From Blue Skies, The Gates of Hel, The Red Marked,
  Rukal Breacher Battalion (Traitor only), and four unaligned rites: Breacher Spearhead, Destroyer
  Company, Tactica Obliqua, Storm-Lance Tumen (named "(Unaligned)"). Force-organisation effects are
  in the text, not enforced.
- Checked and not needed: 22 of 23 Centura armoury weapons (pp.84-89) already exist in the repo.

**E. (v5) Centura completion pass.**
- Gendor Skraivok (p.140) added to the Night Lords (the page has no options; the earlier skip was a
  text-extraction problem).
- Pater Consularis (pp.74-77): a shared "Pater Consularis" group of 7 costed upgrades (Librarian +50,
  Master of Signals +40, Forge Lord +50, Siege Breaker +55, Chaplain +50, Armistos +30, Herald +40)
  linked into the Contemptor and Castra Ferrum Centurions (one must be chosen).
- Special rules (pp.78-83): the 4 that were missing (Unstable Internment, Volatile Ordnance, Vox
  Override, Whispercutter) added and attached to their units; Battle-Hardened and Master of the Legion
  linked to the existing rules. The other Centura special rules already existed.
- Legiones Wargear (pp.90-93): Legion Saturnine Terminator Armour and the Aspectum-Pattern Occularis
  Array added with their appendix text; Ferromantic Deflector added name-only (the book gives no rules
  text for it anywhere). The rest of the appendix already existed.
- Missing default wargear and option entries restored on the generic Centura units (Contemptor and
  Castra Ferrum Centurions, Cortus Talon, Land Raiders, Sicaran Incinerator, Basilisk, and 47 option
  entries taken from the book's lists with their costs). The Assault Support Squad and both Heavy
  Destroyer Squads were imported with no sizing or options at all and have been rebuilt.
- Additional Wargear Options for existing units (pp.14, 23, 32, 38, 50, 151) added as unit-level
  option groups on 12 official units (Cataphractii/Tartaros Praetor, Castra Ferrum Talon, Terminator
  Indomitus, Spatha Attack Bike, Primaris-Lightning, Tarantula, Deredeo, Achilles, Minotaur, Macharius,
  Medusan Immortal). Not added: Whirlwind "up to two additional" and the Spatha Attack Bike Sergeant
  upgrade (they change unit sizing/model structure).
- Thousand Sons: Psychic Discipline Sinistrum and Geomancy (revealed only for the Thousand Sons),
  Achea Force Stave.
- Iron Hands: Ghola sub-type rule (linked to the three Ghola units), Medusan Zweihander.
- Rites: the 4 "Modifications to Existing Unaligned Rites" (Angel's Wrath, Sky-Hunter Phalanx, Pride of
  the Legion, Fury of the Ancients) added as an extra rule on each existing rite.
- 16 of the 20 placeholder rule texts on the new Legion units now carry the real text (copied from the
  page or from the identical official rule in the repo); two were plain links to existing rules
  (Counter-attack, Battle-Hardened). Four still say "See Liber Centura": Order Exemplars, Deathshroud
  Retinue, Huscarl Retinue and Ferromantic Deflector, because the PDF gives no text for them.
- Centura Library now has only 2 cost-multiplier notes and 25 "in two option lists" merge notices left.

**F. (v6) Liber Panoptica v5.3 pass.** The repo was tagged V5.2; the publication entry in the game system
is now V5.3 (December 2024) and the README reference is updated.
- Weapon profiles (pp.134-142): all 91 PDF profiles were compared with every profile of the same name in
  the repo. 51 were already identical; the 40 that differed (stat or wording changes between 5.2 and 5.3,
  e.g. Adrathic Destructor/Devastor, Demolisher, Macharius Rotary Bolt Cannon, Heavy Chainsword, Krak, Plasma
  Blastgun, Volkite Veuglaire, Charonite Claws, Stormhammer, Hellhammer) were updated in place, both the
  Panoptica Library copies and the official copies of the same weapon, as the document instructs. All
  PDF profiles now match, except Krak Grenades (p.139), which the PDF gives as a melee profile while the
  repo models krak grenades as a wargear rule; left for a maintainer decision.
- Extrinsica Melee Weapons (p.140): the 8 weapons were entirely absent and are now shared entries in the
  Panoptica Library with their class cost (Incipere +20, Calcare +25, Extremis +30). They are not yet
  offered in the Paragon Blade option lists (47 places) and the "one per army" limit is text only.
- Additional Special Rules (pp.126-131): 7 new rules added (Daemonic Hordes, Lords of the Ruinstorm, Rupture (X),
  Sensor Flare, Shattered Legionary, Tank Desant (X), The Black Shield); 3 rules with changed wording updated
  (Artillery Spotters, Inertia Suppression Clamps, Psychic Mastery (X)). Rupture (X) lives in the game system
  and is linked from the 10 weapon entries that use it (the base game cannot see Panoptica Library rules).
- Centurion game mode (pp.54-62): 8 Centurion Rites of War added to the shared Rites of War group; 4 Centurion
  Cohort Doctrines added to the Solar Auxilia Cohort Doctrines group; 4 Mechanicum War-Covenants and 5 Asuryani
  World-Runes added as new shared groups (Mechanicum and Asuryani have no container for them, so they are defined
  but not yet reachable from an army list). All are text-only, like the existing Rites.
- Errata (pp.74-123, 533 entries): only 37 are mechanical (base point costs, characteristic values) and 6 were out of
  date and are fixed: Legion Shadowsword 550, Legion Stormsword 525 and Front 14, Solar Auxilia Shadowsword 525,
  Macrocarid Explorator Move 12; plus the rewording of Born Survivor, Hexagrammatic Wards and Sentry Protocols.
  The rest are free-text clarifications and wording changes that cannot be applied or verified automatically;
  spot checks (Tarantula profile, Castra Ferrum Talon, the super-heavy tanks) showed the repo already carries them.
- Not modelled: Decurion and Praetorian game modes (new force organisation charts, per-model pricing, vehicle bans),
  the Allies Matrix, missions, and the Solar Auxilia Artillery Battery base-cost change (price split across base and
  per-model costs, needs a maintainer check).

Centura items intentionally not wired: the Rhino Castellan (Dedicated Transport, no root link), cross-unit
weapon swaps (Xenobane, Sonic, Shrapnel, Conflagration, Helfrost, Angelus Jump Pack, Magma Plating; the
weapon profiles exist but the "all Heavy Bolters may be upgraded" rules are text only), the Iron
Hands "Keys of Hel" Iron-Father upgrade, the Medusan Zweihander and Achea Force Stave as selectable
options on specific units (profiles exist as shared entries), and the base sizing chart.

Checks run: every file parses as XML; no new duplicate IDs (the repo already has 110
duplicates, unchanged); every new link target exists. **Not tested in BattleScribe /
NewRecruit** (not available here), so please load a roster and click through before merging.

## 3. Still missing from the PDFs

### Centura, Legion section (pp.98-213), units not yet entered
**Superseded in v3:** all of the pages below have since been entered (section 2C) except
Gendor Skraivok (p.140, hand entry needed). The original list is kept for reference. Pages: Inner Circle Indomitus Squad (101), Terata Enhanced
Warriors (108), Dominator Tartaros Cohort (119), Rhino Castellan (120), Ebon Keshig
Cataphractii Cohort (127), Varagyr Tartaros Terminators (133), Huscarl Indomitus
Terminators (136), Gendor Skraivok (140; page has a multi-column options layout),
Contekar Cataphractii Terminators (141), Sanguinary Guard (147), Helfather Covenant (156),
Iron Revenants (157), Triarii Phalanx (162), Devourers Terminators (163), Red-Marked Squad
(168), Deathshroud Cataphractii (173), Grave Warden Tartaros (174), Khenetai Isirian Cabal
(180), Sekhmet Tartaros Cabal (181), Luperci Squad (186), Rukal Breacher Squad (187),
Rhetorka Mher Squad (192), Anointed Cohort (193), Infernus Strike-Clade (198), Ar'Kan Attack
Speeder (199), Firestorm Bombard Squadron (200), Infernus Predator Squadron (201), Raptors
Proto-Astartes (206), Raptors Mutated (207), Deliverers Tartaros Squad (208), Darkwing
Gunship (209).

### Centura, non-unit content
- Legiones Consularis (Consul upgrades): Lord Cypher + Xenobane Cannons (98), Kakophonix
  Prime + Sonic weapons (104), Olympian Shrapnel Weapons (112), Priest of Iron + Helfrost
  Pistol (132), Seraphim Majoris + Angelus Jump Pack (144), Lanistus (160), Alchymus (172),
  Pyre Guard + Conflagration Melta + Magma Plating (196), Animatus (212), plus the generic
  Legiones Consularis / Pater Consularis chapters (pp.70-77).
- Rites of War: The Iron Without (112), Bolt From Blue Skies (124), Gates of Hel (150),
  The Red Marked (166), Rukal Breacher Battalion (184); unaligned Rites pp.64-69.
- Thousand Sons psychic disciplines + Achea Force Stave (178-179), Ghola Sub-type and Medusan
  Zweihander (151), Power Tulwars rules text.
- Appendices: Legiones Special Rules (78), Armoury (84), Wargear (90), and every
  "Additional Wargear Options for Existing ... Units" page (14, 23, 32, 38, 50).
- Six rules on the new characters carry a placeholder description ("See Liber Centura p.N")
  because their text is defined elsewhere: Choir of Screams (Marius), Ferromantic Deflector
  (Berossus Interred), Artisans of War (Azkaellon), The Keys of Hel (Lord Crius), Never Back
  Down (Delvarus), Distrusted By Our Own (Aeonid Thiel). 25 unique wargear items were created
  as name-only entries because no shared weapon profile exists (details in the PDF pages).

### Other books
- **Ingenium:** Septekar Siege-Automata Maniple (p.56) is absent. "Additional options" for
  Questoris Households and the Titan Legions (pp.70-78) not checked line by line.
- **Imperatus:** Aegis Militant Detachments + FOC chart (pp.8-9) and Warrants of Trade (p.10);
  Solar Auxilia Armoured Marshals, additional Cohort Doctrines/Warlord Traits, Provenances of
  War (pp.120-126, 194-199) not confirmed present.
- **Antiquia:** Asuryani (57) and Saedath (8) units exist but are **not wired**: they need a
  new faction (force entry + allegiance entry), which is a design decision. Traders Militant
  is the working template. Aspect Shrines, World-Runes, Runes of the Asuryani, Saedathii
  Detachments and Aeldari Unit Types are not present as rules.
- **Panoptica:** repo is tagged **V5.2**; the PDF is **V5.3** (24 Dec 2024), so v5.3 errata
  and balance changes are not applied. Game modes (Decurion, Centurion incl. Rites of War,
  War-Covenants, Cohort Doctrines, World-Runes; Praetorian) and the errata for Liber
  Mechanicum / Imperium / Militia / Daemons sections (pp.96-122) are not implemented.

## 4. Existing units that are present but partly broken

**Update (placeholder pass):** of the original 983 import warnings, 155 are now fixed and
removed from the comments (**828 remain**): 86 unit-type warnings (Cavalry, Automata, Third-Line,
Super-Heavy, Close-Order, Dreadnought, Transport now get the right category), 20 "Independent
Character" warnings (now the category link), and 49 base-wargear warnings that resolve
unambiguously to an existing entry (Searchlights, Breacher Charge, Haywire Grenade, Melta Bomb,
Servo-Arm, Terminator armours, Mirage Launcher, plus vehicle weapons with a mount prefix, which
keep their mount wording as the link name). Counts of 2+ are only applied where the target is
singular. Composite names ("X or Y", "X (with Y)") and options missing from a choice group were
deliberately left alone because they need cost/rule data from the books. Still open: 388 base
wargear, 272 options inside choice groups, 92 rules, 49 "in two option lists" merges, 7
"multiply by number of models", 7 profiles, 5 types (Battlements, Paragon, Armiger and two
mis-parsed). The list below is the original breakdown; the counts have dropped as above.

The Panoptica-derived files were bulk-converted and contained **983 unresolved import
warnings (`!BSC Errors` comments)** across 581 distinct items. Wiring the units in (section 2A)
makes these visible, so expect some options not to work yet. The most common:
`Could not find type or subtype 'Third-Line'` (25), `'Cavalry'` (22), `rule Independent Character`
(20; it is a category in this system, not a rule), wargear `Searchlight` (13), `Melta Bombs`
(12), `Laspistol or Autopistol` (12), `rule One Use` (10), `Haywire Grenades` (8),
`Breacher Charges` (7). These are mostly one-time shared definitions that, once added,
fix dozens of entries. Per-file counts: Centura Library 81, PO - Asuryani 109, PO - Mechanicum
97, PO - Imperialis Militia 96, PO - Solar Auxilia 87, Panoptica Library 21, Saedath 19.

## 5. Suggested next steps (in value order)
1. Load a roster for one Legion and one army (Mechanicum) and sanity-check the wiring.
2. Resolve the shared placeholders in section 4 (largest effect per edit).
3. Enter the 31 squad/vehicle pages and the Legiones Consularis/Rites of War content.
4. Decide the Aeldari faction structure, then wire Asuryani/Saedath.
5. Rebase Panoptica content from v5.2 to v5.3.

## G. Liber Ingenium v1.3 pass

**Mechanicum "Army Book could not be loaded" (New Recruit): fixed.** Cause: my earlier wiring
added a catalogue link `2022 - Mechanicum` -> `[Ingenium] Mechanicum` while that library already
linked back to `2022 - Mechanicum`. That was the only circular catalogue link in the repo. The
back-link from `PO - Mechanicum.cat` was removed (it used nothing from the army catalogue). There
are now no cycles in the catalogue link graph (`validate_closure.py` checks this).

**What was already right.** All 44 Ingenium units existed; unit statlines (288 values), points
(base + per-model) and squad size caps all match the PDF. 88 of 88 armoury weapon profiles
matched. Most special rules and wargear already existed in `Panoptica Library.cat`.

**What was added or changed.**
- Rules reworded to the PDF: Attack Wing, Datasphere Uplink (protocol list restored),
  Overseer Transport (stray Paired Weapons text removed).
- New group "The Orders of Lesser Techno-Arcana" (Lachrimallion, Macroteknia, Malaghrae, Myrmidae,
  Ruinor, with Machinatus Primus and Mech-Assassin) linked into Magos Prime and Magos Prime on
  Abeyant. New High Techno-Arcana "Skitariiax-Primus" added to the Archmagos group.
- Option lists: 60 missing options added to 40-odd groups, 2 missing groups created, 35 new
  shared wargear/weapon entries (Eradication Beam Cannon, Hydraulic Claw, Arcana Potentis, composite
  mounts such as "Twin-Linked Phosphor Cannon", Stealth Suite Module, Aggression Stim-Injectors,
  Preysight Cogitators, Master-Crafted, Void Shield (1) ...). Costs come from the PDF.
- Character pages (Arkhan Land, Remiare, Koriel Zeth, Kelbor-Hal): unique weapons (Solius Excinda,
  Sapien's Sting, Prenzlaur Null-Pistol, Excoriator, Electroscourge Whip, Ruptor Heraldis,
  Disintegration Beamer, Exiguo Maelifica) and their rules (Master Cybertheurgist, High
  Techno-arcana, Personal Void, Magno-Gravitic Thrusters, Null-Rounds, Warlord: Accursed Scrapcode).
- Default wargear that was missing on a dozen units is now linked.
- "Additional wargear options for existing units": Archmagos/Magos Dominus (+ Abeyant), Arcuitor,
  Vultarax, Tarantula, Thanatar, Krios, Macrocarid Explorator, Ordo Reductor Minotaur.
- `!BSC Errors` in `PO - Mechanicum.cat`: 159 -> about 32 entries still carrying warnings.

**Not done yet (Ingenium).**
- Questoris Crusader Host detachment (force-organisation chart) is not modelled; nor are the
  additional options for Questoris Knights (Armiger Warglaive/Helverin, Questoris, Acheron, Acastus)
  or the Titan Legions units (Warhound/Reaver/Warlord).
- Tech-Priest Auxilia dedicated transport additions; Arcuitor's alternative Hunter-Killer escorts.
- Conditions on "Mechadendrite Hive" for Abeyant variants ("who does not select a Servo-Arm ...")
  are not enforced.
- Ordinatus-Exemplar module-slot system is only cost/text (Hover Nacelles, Four Module Slots).
- Unit warlord traits that point at Liber Mechanicum are not reproduced.
- "Combi-Weapon (Any Type)" on the Oppressor is an empty option (no profile).
- No test in BattleScribe/New Recruit: structural checks only (well-formed XML, ids, link targets,
  no catalogue cycles).

## H. Panoptica errata, second pass (v9)

The first pass only applied 37 hand-picked items. This pass parsed all 533 FAQ/errata entries with a
rule-based reader and compared each unit-sheet instruction to the unit it names.

**Applied (this pass).**
- Point costs: Legion Glaive 575, Fellblade 600, Falchion 625 (were all 650); Macharius squadrons
  (Legion 350 / additional 335, up to 2 additional; Solar Auxilia same); Excindio 300; Ordinatus
  Aktaeus 700; Legion Tarantula 60; Scyllax 100; Solar Auxilia Artillery Battery 100; Invictarus
  Suzerain 200 (+35 each); Castellax-Achea 100; Custodian Venatari 190 (+60 each); Pursuer Cadre 35;
  Militia Reconnaissance 35, Sentinel 40 (+40); Ruinstorm Beasts 70 (+20), Harriers 100.
- Upgrade costs (19): Aethon weapons, Contemptor Kheres Assault Cannon, Lernaean Power Fist and
  Chainfist, Spatha Multi-Melta, Arlatax Arc Scourge, Pursuer Execution Blade, Carnodon sponsons.
- Characteristics (9): Optae A3, Arquitor Front 13, Deathstorm Drop Pod BS4, Tormentor Front 14,
  Ursarax S5, Venatari A3, Lifeward Protector WS5, Culexus WS5.
- Rules added to unit sheets (22): e.g. Outflank, Shattered Legionary, Emperor's Chosen, Field
  Officer, Chosen Warriors, Artillery Spotters, Transport Bay, Lords of the Ruinstorm; Swarm
  replaced by Daemonic Hordes. Rule wording: Blind, Souls of Iron, Ungainly, Implacable.
- Daemons of the Ruinstorm catalogue now links the Panoptica Library (needed for the new rules).

**Already correct in the repo (verified, no change):** 50 of 53 matched unit totals, Legion tank
costs (Stormblade 500 ... Stormsword 525), tank Front 14, Macharius Heavy Support slot,
Tarantula and Artillery Platform statlines, Dedicated-transport-free items.

**Still not applied.** About 200 free-text unit edits ("replace the Dedicated Transport text",
"replace the option to ...", wargear rewrites) and the rule rewrites whose PDF text contains
tracked-change artefacts (Rocket Barrage, Provenances, Grim Purpose). Also not found by name:
Solar Auxilia Stormhammer, Dracosan Armoured Transport, Locutarus per-model cost (+30), Leman Russ
Demolisher Rear 11 (repo has one Leman Russ profile). Duplicate "Ruinstorm Daemon X" stub entries in
the Legion/Militia/Word Bearers catalogues were not repriced.

## I. Errata third pass (v10): everything in the FAQ / errata

The errata PDF marks removed text in red and added text in green, so the final wording of every entry
was read exactly (all 533 entries, about 800 separate instructions). `ERRATA-STATUS.md` lists each
instruction and what happened to it.

Applied in this pass: rule, Rite of War, Provenance, Warlord Trait, Reaction, Psychic Power and wargear
text rewrites (about 110 texts, including FAQ clarifications appended to the rule they clarify);
Dedicated Transport lists rebuilt for 11 units (Proteus/Dreadclaw limited to 5 models, Spartan any
size, etc.); unit sub-types added/removed; default wargear added or swapped; option names and costs;
stat tables (Tarantula, Artillery Platform, Gun Carriage, Cassian Dracos...); rule parameters (Hammer of
Wrath (3), Void Shields (8)); Veletaris and Line Command Section size caps (up to 15 additional).
Core-rule corrections that have no unit sheet in the data are stored as 96 shared rules named
"Errata/FAQ: ...". Items that could not be matched with confidence are listed at the end of
`ERRATA-STATUS.md`.


## J. Panoptica and Centura completion pass (v12)

**Panoptica**
- Panoptica has no wargear section of its own and no unit sheets (its armoury is Special Rules plus
  Weapon Profiles, both already imported; Daemon wargear additions and Sovereign / Arch-Daemon costs verified).
- Game modes that change how a list is built (Decurion Warband chart, per-model Hero/Leader/Trooper
  pricing, Praetorian Toughness-6+ wound budget, Allies Matrix) cannot be expressed in BattleScribe
  force-organisation data. Their full rules are stored as shared rules named "Game Mode: Decurion - ...",
  "Game Mode: Praetorian - ..." and "Allies Matrix (Liber Panoptica)..." in the game system. The Allies
  Matrix chart itself and the Decurion deployment-map diagrams are graphics and are not reproduced.
- Missions (standard, Apocalypse, Zone Mortalis) are not modelled; they are table-top procedure.
- Extrinsica Melee Weapons: the 8 weapons now live in the game system (+20 / +25 / +30 by class) and are
  offered next to every Paragon Blade option (35 sites). Only one Extrinsica weapon may be taken per roster.
- Krak Grenades: the Panoptica melee profile (S6 AP3, Detonation, Unwieldy, Breaching (6+)) added to the wargear entry.
- Mechanicum Centurion War-Covenants are now selectable. Asuryani Centurion World-Runes sit in the
  Antiquia Asuryani catalogue and will be wired when Antiquia is processed.

**Centura**
- Order Exemplars, Deathshroud Retinue, Huscarl Retinue and Ferromantic Deflector appear in Centura v1.6
  only as names in wargear / special-rule lists; the PDF contains no rule text for them, so the
  "See Liber Centura p.X" pointers stay.
- Centura has no errata section of its own; it defers to the Panoptica FAQ / Errata (already applied).
- All 81 Centura unit headings were matched to a repo entry by name.

## K. Armoury of the Age of Darkness audit (v13)

Every row of the Panoptica weapon tables (pp. 134-142, 105 rows incl. ammunition sub-profiles) and all 42
Additional Special Rules (pp. 128-133) were compared against every copy in the repo. Earlier comparison
accepted a match on any one copy; this pass flags any copy that differs. Fixed: Earthshaker Battery/Cannon
(Breaching 5+), Medusa Mortar (Rending 5+), Thunderblast Cannon (+Rupture 5+), Mars-Colossus Bombard (AP3, Shell
Shock, Wrecker), Nemesis Quake Cannon (+Breaching 4+), Nemesis Volcano Cannon (Ignores Cover instead of Sunder),
Proteus Laser Destroyer (Ordnance 2, Exoshock 5+), Talonis HE Missile (AP6, Ignores Cover, Pinning, Shell Shock),
Graviton Crusher (Two-Handed), Rupture (X) rule text (example and Gets Hot note), Pyrithite Spear name typo.
Remaining differences are formatting only (spacing, range dash style). Rule text differences found were
flavour text printed with each rule in the PDF, which is not carried into the data.

## L. v14: errata re-verification, Panoptica library links, Centura check

- Panoptica Library: 11 weapons that carried "Could not find rule" import comments now link the existing
  rules (One Use/One Shot, Graviton Collapse, Concussive). Paired Weapons and The Venem live in the Legion catalogue and cannot be linked from a library. Apocalyptic Blast (10"),
  Apocalyptic Mega-Blast and Harrower have no rule entry anywhere in the data.
- Centura: all 101 unit stat lines in Centura v1.6 match the repo; the Legion Spatha Attack Bike Sergeant upgrade
  (page 40) was missing and has been added; all 12 Centura Rites of War are present.
- Centura Library import notes (duplicate option lists, "multiply by number of models") are BattleScribe
  importer warnings telling a human to merge option lists by hand; they do not affect loading.

## M. v15: the four Centura rule placeholders

- Gems (from the errata introduction): pink = FAQ, yellow = Errata, blue = Balance Change. Errata and Balance Change instructions are applied to the data; FAQ rulings are reference only.
- Apocalyptic Blast / Apocalyptic Mega-Blast are sub-headings of the Blast rule, so weapons now link the Blast rule renamed to "Apocalyptic Blast (10")" / "Apocalyptic Mega-Blast". Harrower still has no rule entry.
- Ferromantic Deflector is the existing core wargear profile; the Centura Library option and Berossus, Interred now link to it instead of carrying a placeholder rule.
- Order Exemplars (Dark Angels): rule text added and the Inner Circle Indomitus Squad now has a required choice of one of the six Orders of the Hekatonystika at no cost.
- Huscarl Retinue / Deathshroud Retinue: the Huscarl Indomitus Terminator Squad is now also offered in the Imperial Fists Retinue group and the Deathshroud Cataphractii Terminator Squad in the Death Guard Retinue group. The rule texts are written from this description of how a Retinue works, not from a book (Centura gives only the rule names). The "only one Huscarl Squad or Huscarl Indomitus Squad" limit is stated in the rule text, not enforced by a constraint.

## N. v16: Iliastus Assault Cannon and Tainted Weapon

- Iliastus Assault Cannon (Balance Change, p.87 of Panoptica): Dreadnought and Vehicle exchanges for a Heavy Flamer now cost +10 per weapon (was +20). Option costs in the data are absolute, so each Iliastus cost was recomputed as (Heavy Flamer cost in that option list) + half of the previous difference, e.g. a single pintle 25 -> 15, a sponson pair 40 -> 20, a hull weapon 20 -> 10. Infantry and Cavalry options already cost +10. Not changed: Blood Angels Contemptor-Incaendius (inbuilt weapon, 15) and the Twin-Linked Heavy Flamer exchange (no unit with a Twin-Linked Heavy Flamer option list was found to attach it to).
- Tainted Weapon: the errata strikes "+10" (red) and adds "+5" (green), so the final cost is +5, which the data already carries.

## O. v17: feedback round (Centura play-test)

- Removed: all Centurion Rites of War / War-Covenants / Cohort Doctrines / World-Runes, and the Incursio Force Organisation Chart (plus the three Traders Militant conditions that referred to it).
- Extrinsica weapons: the 8 weapons had been cloned onto default-equipped Paragon Blade links (Nassir Amit, Abaddon, Loken, Torgaddon, Optae, Ireton Masade, Draykavac, Custodes and others) where they became mandatory. Clones removed from every site where Paragon Blade is default equipment (88 links); they remain only where it is a purchase option.
- Default wargear: 61 Centura wargear entries that were optional tick-boxes (e.g. Kardozia's fists, Santar's Cataphractii armour, Helfather Missile Launchers, Melta Bombs, Chain Axes, Force weapons) are now required (min 1). 
- Iron Hands: added The Keys of Hel (+30, hidden if Ferrus Manus is in the force) under the Iron-Father upgrade, a "Ghola Sub-type (The Keys of Hel)" option (+5 per model) on 15 Legion infantry squads, and moved the Helfather Covenant into the Iron Hands Retinue group (needs Keys of Hel). The Warlord-only restriction on Keys of Hel is stated in the rule text but not enforced.
- Consul upgrades: Legion Indomitus Centurion now offers the full Legiones Consularis list; Legion Saturnine Centurion offers Forge Lord, Siege Breaker and Mortificator only (per Centura p.8).
- Iron Warriors: the Rhino Castellan is now offered as a Dedicated Transport wherever a Legion Rhino is (it was never linked).
- Dedicated Transports: 24 Centura units had no transport option; each now has one built from its datasheet text, with the model-count limits (no more than N / more than N). The Legion Whispercutter transport rule is not modelled.
- Rites of War: Tactica Obliqua now includes the Shifting Tides doctrines and The Iron Without the Olympian Shrapnel Weapons text. All other Centura rites and unaligned-rite modifications were compared with the PDF and match.
- Not reproduced: Centurions showing as 2 models. Every Centura Centurion/Praetor has exactly one model entry in the data; the cause may be in how the app counts, so please tell me which Centurion and where you see "2".

## P. v18: Emperor's Children consul and sonic weapons, Warpfire Cannon

- Kakophonix Prime was only visible for "III: Emperor's Children (Legion Hereticus)"; it is now visible for either Emperor's Children entry with the Traitor Allegiance (as on Centura p.104).
- Sonic Blaster / Sonic Pulveriser / Sonic Decimator are now real weapon entries, offered (hidden until a Kakophonix Prime is in the force) next to every Heavy Bolter (+5), Gravis Bolt Cannon (+10), Gravis Heavy Bolter Battery and Anvilus Autocannon Battery (+10) option. "All weapons in the unit must be exchanged" is not enforced.
- Warpfire Cannon was shown to every Traitor force; it is now Word Bearers only.

## Q. v19: Warlord selection for Centura characters

- The 24 Centura characters whose datasheet has a "Warlord: X" special rule (Nassir Amit, Azkaellon, Luther, Merir Astelan, Fabius Bile, Solomon Demeter, Marius Vairosean, Castrmen Orth, Kardozia, Lord Crius, Gabriel Santar, Barabas Dantioch, Volk-Sa'ra'ram, Barban Falk, Warsmith Toramino, Nykona Sharrowkyn, Navar Hef, Artellus Numeon, Tarik Torgaddon, Aeonid Thiel, Targutai Yesugei, Shiban Khan, Hol Beloth, Sor Talgron) now carry the shared "Warlord" option, with their own Warlord rule attached to it (same pattern as Sevatar, Loken etc.), so the trait applies when they are chosen as Warlord and no other trait group is offered.
- Warlord option added (no named trait) to the Indomitus Praetor, Indomitus / Saturnine / Contemptor / Castra Ferrum Centurions, Gendor Skraivok, Delvarus and both Berossus entries.
- Trailing PDF page numbers and a stray weapon table fragment were removed from the Warlord rule texts.

## R. v20: full Liber Centura audit

Method: every datasheet (87) had its Wargear and Special Rules compared with what is applied by default in the data; every option line in the PDF (659 option lines, generic and legion-specific) was compared by name and points cost; unit starting totals (90 units) were compared with the printed points.
Fixes: 32 "exchange X for ..." option lists inside model entries now default to X (Combi-Bolter, Power Weapon, Bolt Pistol, Chainsword, Bolter, ...) so the base weapon is applied unless exchanged; Power Armour added as default to Assault Veterans, Hussars and Sky-Seekers; Early Great Crusade Havoc Squad pricing corrected (base 40, Havoc Master 30, up to 2 Masters); Legion Mastodon pintle weapons (up to two) and Flare Shield (+50); Vindicator Thunderer extra shell types; Legion Vexilla for Javelin and Proteus Land Speeder squadrons; Targutai Yesugei Shamshir Jetbike (+30, entry name was corrupted); Sekhmet Inceptor psychic discipline (+25); Wind Rider Melta Bombs (+5); Land Raider Dionysus Warlord (Fist of the Legion).
Result: all totals match the PDF; remaining unmatched lines are PDF layout artefacts or entries that exist under a different name.

## S. v21: Lord Cypher

- Lord Cypher now carries two Bolt Pistols (each independently exchangeable for Volkite Serpenta +2, Hand Flamer +2, Plasma Pistol +5, Inferno Pistol +5, Archaeotech Pistol +10, Disintegrator Pistol +15) and a Calibanite Warblade by default; only one per army.
- The Xenobane Cannon weapons were showing on the Lord Cypher himself. They are now real weapon options on every Dark Angels unit that has a Heavy Bolter (+2), Twin-Linked Heavy Bolter (+2), Gravis Bolt Cannon (+5) or Gravis Heavy Bolter Battery (+5), shown whenever a Dark Angels force is selected (the page does not require a Lord Cypher). "Exchange all in the unit" is not enforced.

## T. v74: Liber Ingenium second pass

- Option groups: merged "may take a / any of / either or both / select any of" groups were split or re-capped (Augury Scanner, Nuncio-Vox, Omnispex and Enhanced Data-Tether are now separate one-of-each groups; Alpha melee and pistol choices are separate groups; Magos Prime has separate Laspistol and Power Weapon exchange groups). 8 extra Sisterhood weapons that are not in the PDF were removed. "Exchange X for" groups now default to X, "must select" groups are min 1 / max 1, and "any of" groups no longer cap at one.
- Oppressor: Baneblade Cannon is the default turret weapon (the Co-axial Autocannon is hidden when it is exchanged), the sponson options must be the same choice (the Laser Destroyer pair is its own entry), and Void Shields are a separate group from the pintle weapons.
- Ordinatus-Exemplar: motive, primary, secondary and auxiliary groups corrected (module slots shown in the option names). Ordinatus-Minoris: hull (rear) Volkite Culverin and the Ordinatus Dispersion Shield added.
- Skitarii Decimator: Corpus Skitarii on both models, Volkite Charger / Frag Grenades on the Alpha, Relentless and Support Squad, and the squad-wide weapon swap is priced per model (Alpha included) and replaces the Volkite Charger.
- Rules: Surveillance Protocols (Herax), Thanatar Maniple (Thanatar-Cynis), Marksman Teams (Liquidator, Vectorii Team), Void Shields (2) (Kaban), Broad-Spectrum Data-Tether (Onager), "Two Prenzlaur Null-Pistols" naming.
- Dedicated Transports: Kill-Clade (Dunerider up to 5, Triaros up to 10), Vanguard and Ranger (Dunerider up to 10, Triaros up to 20), Decimator and Electro-Priest (Dunerider up to 10, Triaros any), Sisterhood (Dunerider or Porphetian). Tech-Priest Auxilia gained the Dunerider (any size) and Porphetian (up to 8).
- Warlord: the 7 Ingenium characters and Kelbor-Hal can be your Warlord; the 3 Legiones Skitarii Warlord Traits are offered to the Skitarii Centurius and Sicarian Clademaster instead of the generic list.
- Questoris Knights: Moirax weapon slots are two separate exchange groups, Dominus arm weapons are exactly two, and its three Siegebreaker Cannons are real (reduced when exchanged).
- Questoris Crusader Host Detachment (PDF p.70) added as a force organisation chart in 2022 - Questoris Household.cat: 1+ Lords of War (up to 10), up to two Troops per Lord of War, no 25% Lords of War limit. The Allied Detachment uses the existing Allied Detachment chart; "primary only" is not enforced.
- Additional wargear for existing Questoris Household and Titan Legions units (PDF pp.74-78) added: Searchlights on every Armiger/Knight, Warglaive and Helverin weapon replacements, Questoris Laser Lance / Breacher Maul / Draconis Glaive / Dual Vulcanis Blades, Porphyrion Carronades / Arkadia Array, and the Warhound, Reaver and Warlord Titan weapon swaps. The Ingenium weapons these need were moved from Panoptica Library into Mech Library (same ids).
- Moirax Talon (Ingenium) reuses the official Greuso Protocol, Armiger and Moirax Talons, Armiger Unit-Type and Stubborn; the 0-3 limit is a force-scope max on the Household entryLink.
- Exemplar module slots: hidden gst cost type "Module Slots" on the nine slot-using option links (Hover 1, Strato-Cannon 1, Culverin 1, Mauler 1, Lascannon 2, Self-Repair 1, Reactor 2, Superstructure 2, Cascade 2) with a max 4 constraint on the unit.
- Crusader Host is primary-only: it hides when Crusade, Mortalis, Household, Aegis Militant or Titan Maniple is in the roster, and those charts hide once it is added. LoW and Allied detachments are unaffected. The "no other chart" restriction on its units is not enforced.

## Krios Irradiation Blaster (v85)
Added from a user-supplied screenshot (upstream repo no longer available). New shared entry in Mech Library, new Radiation Beam rule, offered in the Krios hull weapon group. Costs +40 points as a Krios hull weapon (confirmed by user). Still missing: Proscribed Techno-arcana orders (Aethertek, Malamina, Malefikite, Nekrotek) on the traitor Archmagos Prime.

## Proscribed Techno-arcana (v86)
Added Malefikite, Nekrotek, Malamina and Aethertek from The Martian Civil War (pp150-156) into the Orders group (renamed High/Proscribed). Hidden unless a Traitor allegiance force. Rites/weapons are profiles on each order; Ruinous Cybernetica and Bloodthirsty are new shared rules. Not enforced: the Decimator / Infernus Abomination detachment slots, +10pt Ruinous upgrade, +10pt abomination blades swap, Nekrotek +1 Wound. Durak Rask: Siege Breaker is now auto-selected (min/max 1).

## Load fixes (v87)
New Recruit refuses to load a catalogue whose links point outside the catalogues it imports. Fixed: Mech Library Searchlights link (pointed at Panoptica Library copy, now uses its own); LI - Assassins now links Panoptica Library (No Witnesses, Shattered Legionary rules); Achea Force Stave moved from Centura Library to Legiones Astartes (LA linked to it but cannot import Centura - cycle). validate_closure.py now reports 0. Keep it at 0.

## v89 - Imperatus Solar Auxilia, stage 1
- New `Imperatus Library.cat` (Psi-Jammer relic); linked from `PO - Solar Auxilia.cat`.
- SA Warlord Traits group (Void Master, Co-ordinated Devastation, Bitter Blood), linked beside the base traits on the Legate Marshal and Tactical Command Section Auxilia Captain; picking one hides/zeroes the other group.
- Eight new Cohort Doctrines (Apostle, Echoes of Lost Glory, Legion-Sworn, Linebreaker, Pioneer, Scourge, Steel Fury, Valkyria); Iron and Siege Pattern text extended. Doctrine effects are text only.
- Armoured Marshal upgrades defined (Ordnance Corps, Armoured Fist, Dictatii; Dictatii max 1 per roster). Not yet attached to vehicle units (Heavy Support stage).
- Rebuilt from the PDF: Lord Marshal Ireton MaSade (base / Extremis Warsuit +35) and Solar Auxilia Battle Psyker.
- Tactical Command / Companion Section: Hot-Shot Lasgun, Charnabal/Power Weapon + Hot-Shot Laspistol, Storm Axe, whole-unit Heavy Void Armour +30.

## v90 - Imperatus rebuild (Solar Auxilia complete, Traders Militant, Custodes, Sisters of Silence, Imperialis Militia)
Rebuilt from Liber Imperatus v1.2. Unit ids were kept so existing army wiring still resolves; contents were regenerated from the PDF.
- Solar Auxilia (PO - Solar Auxilia.cat): all Elites, Troops (Breacher and Infantry Support tercios with nested sections), Fast Attack (Verticalis Drop, Light Armoured and Carnodon tercios, Tempestor, new Aethon, Hellhound, aircraft, Hades), Heavy Support (Macharius Omega, Praetorian, Hydra, Sabre Battery via Artillery Tercio Additions, Manticore, Deathstrike) and Lords of War (Marauder Bomber/Destroyer). Armoured Marshals are wired into the eligible LI units with link costs. Additional wargear for existing LI units (Veletaris sections, Arvus, Leman Russ variants, Malcador, Valdor squadron size, Crassus) is added as "Liber Imperatus:" option groups.
- Traders Militant: Rogue Trader, Retainers Militant and all retainer characters, Voidsmen/Imperatrix/Savaris cadres, Arvus/Aurox/Land Raider, Grav-Speeders, Carnodon Severax. Warrants of Trade and the Sworn to Serve/faction gating wiring were kept.
- Legio Custodes: Host-Master, the five Shield Captains, Allarus, Moritiax, Dawneagles, Land Raider/Grav-Raider/Spartan/Grav-Spartan. Chambers and Shield-Hosts were kept from the existing file (costs checked). Additional wargear for Hetaeron, Custodian Guard (the "Paragon Blade & Vexilla" variant actually carried a Sentinel Warblade - fixed) and Sagittarum.
- Sisters of Silence: Sikari Dar and all Imperatus units; additional wargear on the LI Knight Abyssal/Centura, Questora, Raptora, Knight Vestal, Eradicator and Subjugator entries.
- Imperialis Militia: seven new Provenances of War plus the Imperatus modifications appended to the existing ones (gst group 7e02); all Imperatus units rebuilt; additional wargear on existing units in 2022 - Imperialis Militia.cat (including the War Beasts additions on Beastmasters).
- New/missing wargear and rules live in Imperatus Library.cat (profiles copied from the PDF or from the existing repo entry).
Known approximations: "all models must take the same option" and most "one per N models" limits are not enforced (per-five limits are, where shown as a unit-level group); additional-wargear groups are additive (the original weapon stays listed); Dedicated Transport options are shown as rule text where the transport is not reachable from the library; Countdown To Launch, Ex Oblivio and Household Retinue are named in Imperatus without text, so those rules point to their original source; Armies of Dark Compliance (a detachment rule) is not mapped.

## v91 - fixes from first Imperatus review
- Dedicated Transports are now real selectable links (hidden when the unit is over the size limit) instead of rule text: Traders Militant (Retainers, Voidsmen, Imperatrix, Savaris -> Land Raider Armoured Carrier / Aurox / Arvus), Solar Auxilia tercio sections (Aurox, Termite, Chimera, Dracosan, Hades, Arvus, Kelaino), Sisters of Silence (Indictor, Perditor, Shrike), Custodes Allarus. The SA Aurox/Dracosan/Arvus/Termite were copied into Imperatus Library so the SA library can reach them.
- "1 in 5" / "up to N" weapon swaps are now separate models (like the Legion Veteran Squad): the special model replaces the base weapon, counts toward unit size, and its max grows by 1 per 5 models in the unit. Applied to Voidsmen, Savaris, Pioneers, Possessed Auxilia (special weapon, special pistol, Greater Possessed), Perditors, Caedecius (Sinistrae), Allarus (Vexilla), Mounted Command Cadre, Wolf Rapid Response, Voidjumpers.

## v92 - per-model costs
- Voidsmen and Savaris: Void Armour was missing from the models; each model now has Void Armour with a Heavy Void Armour swap at +2 per model (previously 0).
- Perditor Venatari Jump Harnesses (+10/model) and Wolf Rapid Response Carapace Armour (+2/model) / Shredder Prow (+5/model) are now per-model options with costs instead of text. "Entire unit must match" is not enforced.

## v93 - model order
- In every rebuilt Imperatus unit the leader/Character model (Sergeant, Troop Master, Mistress, Bondmaster, Voidmaster, etc.) is now listed first, followed by the rest of the models.

## v94 - Solar Auxilia review fixes
- Siege Pattern Cohorts: every Dedicated Transport group that offers an Aurox now also offers a Termite Assault Drill, groups offering a Dracosan also offer the Hades Breaching Drill, and every group offers a Defence Line - all hidden unless Siege Pattern Cohorts is selected in the detachment.
- Auxilia Carnodon Tercio now includes 1-3 Solar Auxilia Carnodon Strike Squadrons (copied from the Liber Imperium unit) alongside the 0-1 Command Section.
- Dictatii Marshal now applies +2 Hull Points and +1 BS to the vehicle profile when selected (all Dictatii-eligible units). On a multi-model squadron every model's profile shows the bonus; it only applies to the model with the upgrade.
- Ordnance Corps Marshal now includes its Nuncio-Vox.
- Macharius Heavy Tank Squadron moved from Lords of War to Heavy Support (Panoptica balance change; cost already 350 / +335).

## v95 - Cohort Doctrine effects wired (doctrines.py)
Everything below only appears when the doctrine is selected in the detachment.
- Apostle: Possessed Auxilia as Troops; Mutated Spawn as Fast Attack (LI now links the [Imperatus] Militia library); Battle Psyker now picks a Psychic Discipline (core five, Anathemata under Apostle); every non-vehicle unit gets a "Corrupted Unit Sub-Type" +25 upgrade; Characters' Power Weapons get Tainted Blade/Axe/Maul +5 alternatives; max 1 Armoured Tercio and 1 Artillery Tercio.
- Echoes of Lost Glory: Advanced Weapons rule shown on every unit; Infantry units with Void/Reinforced Void Armour get a +30 Heavy Void Armour upgrade; Blast Pistol->Needle Pistol (free), Heavy Bolter->Needle Cannon (+5)/Volkite Culverin (+10), Volkite Charger->Assault Needler (+2), Rotor Cannon->Needle Cannon (+10).
- Legion-Sworn: Lasrifle->Bolter (free), Laspistol->Bolt Pistol (+2).
- Linebreaker: Furibundus Talons and Extremis Boarding Rig Sections as Troops; no Armoured Tercios, Praetorians, Macharius Omega or Macharius squadrons.
- Pioneer Companies: Pioneer Sections gain Infiltrate; Veletaris sections gain Scout; Aethon as Troops; Infantry Support Tercio as (Compulsory) Troops; max 1 Armoured Tercio.
- Scourge: Hellhounds as Troops; Flamer/Heavy Flamer->Toxiferran Flamer (free); Character Rad Grenades +10; Rapier Carrier Phospex Canister Shot +20; Malcador Infernus Chem Destroyer +25.
- Steel Fury: Macharius Heavy Tank Squadrons as Elites; Dictatii Marshal costs 0.
- Valkyria: Aello as Heavy Support; Arvus wherever an Aurox is offered; Kelaino/Aello wherever a Chimera is offered.
- Iron Pattern (modification): Enginseer Auxilia Section may take a Triaros Armoured Conveyor.
How swaps work: the replacement weapon appears next to the original; where the original was fixed, it becomes deselectable while the doctrine is taken (untick it, tick the replacement).
Not enforced (text only): Levels of Alliance, Fortification bans, Seize the Initiative, Primary/Allied-only, reserves rules, LoW in place of Primarch, "more vehicles than non-vehicles", Compulsory-Troops Line sub-type, "entire unit / all models must match", Ancillary/Pioneer-only composition of the Pioneer tercio, Super-Heavy Legate +1 BS.

## v96 - doctrine follow-ups
- Fortification ban: Linebreaker, Pioneer Companies and Scourge Pattern set the detachment's Fortification slot to 0 (added to the existing rite-of-war list on the Crusade FOC in the gst). Pioneer Companies' Defence Lines bought as Dedicated Transports for Pioneer Sections are nested in the unit, so they are still allowed.
- Super-Heavy Armoured Legate: with Steel Fury Pattern, the Lord of War carrying the Dictatii Marshal gets a further +1 BS (on top of the Dictatii's +1).

## v97 - Rites of War: force-organisation effects wired (rites audit)
Bug report: White Scars "Bolt From Blue Skies" did nothing when selected. Cause: the nine Centura Rites of War and the four Centura modifications to existing rites were rule text only. Audit covered every rite in the gst Rites of War group plus Mechanicum Orders.
Pattern used (same as the base-game rites): a duplicate root entryLink in the new slot, hidden unless the rite is selected, with Line / Compulsory Troops categories; "remove category Compulsory Troops" on the Troops that may not fill compulsory slots; conditions added to the existing gst Fortification / Fast Attack lists. Every added node carries a `<comment>v97 ...</comment>`.
- Bolt From Blue Skies (WS): Outrider and Sky-Hunter Squadrons as Troops (Line, Compulsory); all other Troops lose Compulsory Troops; Heavy Support and Lords of War with Move below 16 are hidden (kept: Sicaran variants incl. Incinerator, Kharybdis, Caestus, Fire Raptor, Fire Raptor Destroyer, Sokar, Thunderhawk). LoW conditions use roster scope because LoW sit in their own detachment.
- The Iron Without (IW): Heavy Support Squads as non-Compulsory Troops; max 1 Fast Attack.
- The Gates of Hel (IH): Iron Revenants as Troops (Line, Compulsory), Thallax as non-Compulsory Troops, other Troops lose Compulsory, Ferrus Manus hidden, no Fortifications.
- The Red Marked (UM): Red-Marked Squads as Troops (Line, Compulsory); Guilliman hidden.
- Rukal Breacher Battalion (SoH): Rukal Breacher Squads as Troops (Line, Compulsory).
- Destroyer Company: Destroyer Assault, Mortalis Destroyer and every non-HQ unit with Bitter Duty / Cult of Morkai / Shadow of Death as Troops (all Legions); no Fortifications.
- Breacher Spearhead: only Breacher Squads keep Compulsory Troops; no Fortifications.
- Tactica Obliqua: only Tactical Squads keep Compulsory Troops.
- Storm-Lance Tumen: Outriders (Line) and Spatha Attack Bike Squadrons as Troops; inherits every Sky-Hunter Phalanx restriction in the data (vehicle sub-types, Dreadnoughts, Fortifications) by cloning those conditions.
- Pride of the Legion (Centura): Assault Veteran Squads as Troops (Line, Compulsory), Saturnine Terminator Squads as Heavy Support. Fury of the Ancients (Centura): Castra Ferrum Talons as Troops (Line, Compulsory), Contemptor-Cortus Talons as Troops.
- Panoptica: Veteran / Cataphractii / Tartaros Troops under Pride of the Legion and The Unbroken Vow now carry Line and Compulsory Troops; Predator Troops carry Line under Armoured Spearhead and Line + Compulsory under Steel Fist; Scout Squads gain Line under Recon Company; Stone Gauntlet no longer strips Compulsory Troops from Breacher Squads.
- Ingenium: Skitarii Vanguard and Ranger Cohorts are Line and can fill Compulsory Troops (they could not before); Skitariiax-Primus leaves only those two as Compulsory Troops; Kastelan Maniples gain Line with Cybernetica.
- Power Tulwars: "Two Power Tulwars" (Glaive cost +10) and the single Tulwar added next to the Power Glaive on the Centura Praetor/Centurions and sergeants, Death's Champion, and the generic Power Weapon list.
Not enforced (text only): Independent Characters must take a bike/jetbike (BFBS), Warlord / Compulsory HQ requirements, "more Heavy than not", no Allied Detachment, Destroyer Company Rad Grenades / Rad Missiles / Bitter Duty purchases, Breacher Spearhead Boarding Shield upgrades, Brothers in Censure purchase, Sicarian Kill-Clade Line with a Clademaster Warlord. Rite restrictions that hide base-game units (e.g. Dreadnought bans) do not hide the Centura-added units of the same type. Power Tulwars are not offered where the Power Glaive is default wargear (Ebon Keshig) or on Command Squad models.
Terror Assault (v98): the third Limitation (no Lords of War or Super-heavy models) is removed per Panoptica; the Terror Assault conditions were taken off the 15 Night Lords Lords of War / super-heavy links and 6 shared super-heavy entries. Single Heavy Support and Primary Detachment only remain.
Seen but not touched (Imperatus, in progress): Auxilia Breacher Tercio, Infantry Support Tercio and Militia Voidjumpers are Troops without the Compulsory Troops category.

## v99 - Legion Command Squad checked against the official datasheet
Bug report: the Legion Command Squad had options that are not on the base-game sheet (85 pts, 2 Chosen + Standard Bearer, up to 6 more Chosen at +18).
- Removed Pair of Lightning Claws (+10) and Pair of Raven's Talons (+20) from the Legion Standard Bearer. The sheet allows "two lightning claws" for Legion Chosen only; the Chosen keep both options.
- Bayonet (+1) / Chain bayonet (+2) are now offered to any Chosen with a Bolter (or an Asphyx Bolter). Before, they only appeared with an Asphyx Bolter.
- Checked and already correct: base cost, Chosen +18 (max 8), every bolter swap, pistol/chainsword swap and cost, Pair of Lightning Claws hidden on bike/jetbike, Boarding Shield hidden with jump pack/bike/jetbike, Nuncio-vox +5, Combat shield +2, Warhawk +10 / Spatha +10 / Scimitar +30 per model, Damocles only at 5 models or fewer. Legion-specific wargear (Raven's Talons, Fenrisian Axe, Shrapnel, Inferno Pistol, Solarite Gauntlet, etc.) stays hidden unless that Legion is chosen.
- Left in place, pending a decision: Legion Rhino Advancer and Legion Land Raider Tartaros (both Liber Centura) in the Dedicated Transport list. They are not on the base-game sheet.


## v100 - audit against Core Rules, Liber Astartes and Liber Hereticus (name-matched sweep)
Script: tools/v100.py. Stat-line and weapon-profile typos (blank Toughness on Heavy Support / Tactical Support Legionaries, saves printed without "+", Furnace's Heart, Dragon's Breath Cannon Str 7, several spelling fixes), Warpfire Pistol / Blaster limited to Word Bearers (LH p.306), bayonets for Grey Stalkers with bolters.

## v101 - unit-by-unit audit against the five GW books and the Militia list; "one in N" and per-model repairs
Script: tools/v101.py (helpers in tools/fx.py; safe to re-run). Priority used: Liber Panoptica > Centura / Ingenium / Imperatus / Antiquia > GW books.
Method: every datasheet in Liber Astartes, Hereticus, Mechanicum, Imperium and the Militia PDF was parsed and compared with the matching entry for stat line, unit type, special rules and default wargear; every difference was looked up in Panoptica (and the other supplements) before changing anything.

### "For every N models, one model may ..." options
Pattern now used everywhere (same as the official units): a separate "(1 in N)" model entry whose max starts at 0 and gains 1 per N models, carrying the option group; the ordinary model's min/max shrink by the number taken.
- Grave Warden Tartaros w/ Heavy Alchem Flamer (1 in 5): option moved onto its own model entry, limited to one per 5 models (was a unit-level pick with no separate model)
- Terata w/ Power Fist or Thunder Hammer (1 in 5): option moved onto its own model entry, limited to one per 5 models (was a unit-level pick with no separate model)
- Immortal w/Power Weapon (1 in 5): option moved onto its own model entry, limited to one per 5 models (was a unit-level pick with no separate model)
- Dominator Tartaros w/ Heavy Weapon (1 in 5): option moved onto its own model entry, limited to one per 5 models (was a unit-level pick with no separate model)
- Strike-Clade w/ Special Weapon (1 in 5): option moved onto its own model entry, limited to one per 5 models (was a unit-level pick with no separate model)
- Twin Flame w/ Meltagun (1 in 5): option moved onto its own model entry, limited to one per 5 models (was a unit-level pick with no separate model)
- Khenetai Isiran w/ Special Pistol (1 in 5): option moved onto its own model entry, limited to one per 5 models (was a unit-level pick with no separate model)
- Anointed w/ Heavy Weapon (1 in 5): option moved onto its own model entry, limited to one per 5 models (was a unit-level pick with no separate model)
- Outrider w/ Special Weapon (1 in 5): Panoptica p.114: one Militia Outrider per five models may take a special weapon; was capped at one per unit and not shown on a model
- removed selectionEntryGroup 'For every ten Storm Guardians in the unit, you may add one of the following:' (empty "for every ten" group inside each Storm Guardian; the Defender Platform model now carries the limit)
- Storm Guardian w/ Power Weapon (1 in 5): Antiquia: one per five Storm Guardians; was available to every model
- Storm Guardian w/ Flamer or Fusion Gun (1 in 5): Antiquia: one per five Storm Guardians; was available to every model
- removed selectionEntryGroup 'For every ten Guardian Defenders in the unit, you may add one of the following:' (empty "for every ten" group inside each Guardian Defender; the Defender Platform model now carries the limit)
- Defender Platform: cost 0 -> 20 (Antiquia: Defender Platform +20 points)
- Defender Platform: Antiquia: one Defender Platform per ten models (was unlimited and free)
- Defender Platform: cost 0 -> 20 (Antiquia: Defender Platform +20 points)
- Defender Platform: Antiquia: one Defender Platform per ten models (was unlimited and free)
- removed selectionEntryGroup 'For every ten models in the unit beyond its original starting size, one Legion Novitiate may be upgraded to a:' (every Novitiate could be "upgraded" to a Veteran Sergeant; replaced by a limit on the Sergeant model)
- Legion Novicii Squad*: cost 36 -> 10 (Sergeant now costs 26 as a model; a 10-model squad is still 90)
- Legion Veteran Sergeant: cost 0 -> 26 (Novitiate 6 + upgrade 20)
- Legion Veteran Sergeant: Centura: one more Veteran Sergeant at 20 models and another at 30
- Legion Novitiate: Novitiates and Sergeants together are capped at 30
- removed selectionEntryGroup 'For every five models in the unit, instead of selecting a Heavy Flamer or Proteus Assault Cannon, one Legion Indomitus may exchange their Combi-Bolter with one of the following:' (Plasma Blaster / Plasma Cannon are now choices in the heavy weapon list of "Indomitus w/Heavy Weapon (1 in 5)")
- Indomitus w/Heavy Weapon (1 in 5): Havoc Launcher moved onto "Indomitus w/Heavy Weapon (1 in 5)" (was one per unit whatever its size)
- Liber Imperatus: Additional Militia Lieutenant (one per five models beyond the starting size): Imperatus: one additional Militia Lieutenant per five models beyond the first five (was up to 3 at any size)
- Mounted Militia Lieutenant: Imperatus: one additional Mounted Militia Lieutenant per five models beyond the first five (was up to 3 at any size)

### "Entire unit ... per model" options that were charged once
- D-Scythe: cost 10 -> 0 (now charged per model)
- D-Scythe: Antiquia: Wraithguard D-Scythes: +10 points per model (was a flat +10)
- Ghostwalker Matrix: cost 5 -> 0 (now charged per model)
- Ghostwalker Matrix: Antiquia: Shroud Runners Ghostwalker Matrix: +5 points per model (was a flat +5)
- Star Engines: cost 5 -> 0 (now charged per model)
- Star Engines: Antiquia: Shroud Runners Star Engines: +5 points per model (was a flat +5)
- Ghostwalker Matrix: cost 5 -> 0 (now charged per model)
- Ghostwalker Matrix: Antiquia: Vyper Ghostwalker Matrix: +5 points per model (was a flat +5)
- Star Engines: cost 10 -> 0 (now charged per model)
- Star Engines: Antiquia: Vyper Star Engines: +10 points per model (was a flat +10)
- Holo-Fields: cost 20 -> 0 (now charged per model)
- Holo-Fields: Antiquia: Vyper Holo-Fields: +20 points per model (was a flat +20)
- Holo-Fields: cost 20 -> 0 (now charged per model)
- Holo-Fields: Antiquia: Nightshade Holo-Fields: +20 points per model (was a flat +20)
- Holo-Fields: cost 20 -> 0 (now charged per model)
- Holo-Fields: Antiquia: Phoenix Bomber Holo-Fields: +20 points per model (was a flat +20)

### Base-game content missing from the data
- Inner Circle Knights Cenobium: added Order Exemplars (Liber Astartes p.161)
- Qin Xa: added Master of the Keshig (Liber Astartes p.189)
- Crimson Paladins: added Stubborn (Liber Astartes p.259)
- Phoenix Terminator Squad: added Bulky (2) (Liber Hereticus p.159)
- name 'Prenatural Resilience' -> 'Preternatural Resilience' (spelling, Liber Hereticus p.239)
- Deathshroud Terminator Squad: added Deathshroud Retinue (Liber Hereticus p.241)
- Sekhmet Terminator Cabal: added Relentless (Liber Hereticus p.263)
- Lorgar: added The Fortress of the Word (Liber Hereticus p.311)
- Hetaeron Guard Squad: added Legio Custodes (Liber Imperium p.23)
- Hetaeron Guard Squad: added Chosen Warriors (Liber Imperium p.23)
- Hetaeron Guard Squad: added Relentless (Liber Imperium p.23)
- Hetaeron Guard Squad: added Stubborn (Liber Imperium p.23)
- Hetaeron Guard Squad: added Loyalist (Liber Imperium p.23)
- Hetaeron Guard Squad: added Bulky (3) (Liber Imperium p.23)
- Pursuer Cadre: added Cerebral Pacifiers (Liber Imperium p.59)
- IM - Command Cadre: added Support Squad (Militia p.16)
- IM - Command Cadre: added Household Retinue (Militia p.16)
- IM - Levy Squad: added Strength in Numbers (Militia p.18)
- IM - Fire Support Squad: added Support Squad (Militia p.20)
- Knight Moirax Talon: added Night Vision (Liber Mechanicum p.51)
- Custodes Tribune: added the Independent Character category (Liber Imperium)
- Custodian Shield Captain: added the Independent Character category (Liber Imperium)
- Knight Vestal Covenant: added the Independent Character category (Liber Imperium)
- Gunner [Unit Type] 'Infantry' -> 'Infantry (Heavy)' (Liber Astartes p.43 Legion Gunner)
- Outrider [Unit Type] 'Cavalry (Light, Militia, Skirmish, Character)' -> 'Cavalry (Light, Militia, Skirmish)' (Militia p.27 + Panoptica: only the Sergeant is a Character)
- Arvus Transport [Unit Type] 'Vehicle (Flyer, Thiird-line, Hover, Transport)' -> 'Vehicle (Flyer, Third-line, Hover, Transport)' (typo)
- Night Raptor Squad: added Frag Grenades to the wargear list (Liber Hereticus p.204)
- Night Raptor Squad: added Krak Grenades to the wargear list (Liber Hereticus p.204)
- Night Raptor Squad: added Warhawk Jump Pack to the wargear list (Liber Hereticus p.204)
- Night Raptor Squad: added Power Armour to the wargear list (Liber Hereticus p.204)
- Konrad Curze: added Frag Grenades (Liber Hereticus p.201)
- Lorgar: added Frag Grenades (Liber Hereticus p.311)
- Triaros Armoured Conveyor: added Searchlights (Liber Mechanicum p.39)
- Auxilia Basilisks: added Searchlights (Liber Imperium p.106)
- Auxilia Basilisks: added Smoke Launchers (Liber Imperium p.106)
- Questoris Knight Styrix: added Ion Shield (Liber Mechanicum p.85); the Flare Shield is the Panoptica addition
- Questoris Knight Magaera: added Ion Shield (Liber Mechanicum p.86); the Flare Shield is the Panoptica addition
- Corvus Corax: renamed to The Panoply of the Raven Lord (Liber Astartes p.333)
- Caladius Grav-Tank: spelling: Iliastus Accelerator Cannon (Liber Imperium p.33)

### Checked and left alone
- Stat and unit-type differences that Panoptica explains (for example Arquitor Reinforced, Golden Keshig not Heavy, Alpharius / Exodus Skirmish, Militia Skirmish additions, Suzerain sub-types) stay as Panoptica has them.
- The seven items from v100 (Contekar / Dissident Move 6, Maloghurst Move 7, Zardu Layak W3, Crux Malifica Concussive (2), Breacher Sergeant hand flamer / volkite serpenta / heavy chainsword, Grey Slayer / Stalker augury scanner, Cataphractii / Tartaros Praetor master-crafted) are unchanged. Centura covers the Praetor option. The others are in no supplement, but Panoptica refers to "the GW FAQ" as still in force in several places, so they look like GW FAQ changes and were not reverted. Same reasoning for the Fast sub-type on Solar Auxilia / Militia Malcadors and Valdor, and Paragon of Metal at +50 on the Thanatar (book +35).
- IM Command Cadre "one in every 5 Bodyguards" special weapon group (base-game modelling) was not restructured.
- Not reviewed line by line: option costs in Liber Mechanicum, Liber Imperium and the Militia list (a sweep flagged about 75 cost differences; every one sampled was a Panoptica change), and Core Rules prose.

## v102 - leftover mismatches reverted to print (10 Dec 2026)
Built on v101 with tools/v102.py. These values differed from the printed GW books and are not covered by Liber Panoptica, Centura, Ingenium, Imperatus, Antiquia or the GW December 2023 FAQ, so they were set back to print.
- Contekar and Dissident (Night Lords): Move 6 -> 7 (Liber Hereticus p.204). Centura's Contekar Cataphractii stay at Move 6.
- Maloghurst the Twisted: Move 7" -> 6" (Liber Hereticus p.293)
- Zardu Layak: Wounds 3 -> 4 (Liber Hereticus p.317)
- Crux Malifica: Type 'Melee, Concussive (2), Unwieldy' -> 'Melee, Unwieldy'; Concussive rule link removed (Liber Hereticus, Erebus)
- Legion Breacher Sergeant: removed Hand Flamer and Volkite Serpenta from the bolt pistol swap and Heavy Chainsword from melee options (Liber Astartes, Legion Breacher Squad)
- Grey Slayer Pack and Grey Stalker Pack: removed the Augury Scanner option (Liber Astartes p.212-214)
- Solar Auxilia Malcador Heavy Tank, Valdor Tank Destroyer, Malcador Infernus: Unit Type 'Vehicle (Reinforced, Fast)' -> 'Vehicle (Reinforced)' (Liber Imperium)
- Imperialis Militia Malcador Heavy Tank: 'Vehicle (Third-line, Fast, Reinforced)' -> 'Vehicle (Third-line, Reinforced)' (Militia PDF). The Imperatus Malcador Defensor stays Fast.
- Thanatar Siege-automata Maniple: Paragon of Metal +50 -> +35 (Liber Mechanicum)
- Left as is: Cataphractii / Tartaros Praetor master-crafted weapons (Centura).

## v103 - option-cost review and Command Cadre special weapons (10 Dec 2026)
Built on v102 with tools/v103.py. Every option cost the sweep flagged in Liber Mechanicum, Liber Imperium and the Militia PDF was checked against the data, the Panoptica-family books and the GW December 2023 FAQ. Most differences were Panoptica changes and stay. Fixed:
- Secutarii Axiarch: Arc Lance and Mag-Inverter Shield 0 -> +15 (Liber Mechanicum)
- Oblivion Knight Mistress: Plasma Pistol +5 -> +10 (Liber Imperium)
- Solar Auxilia Malcador Infernus: Hunter-Killer Missile +5 -> +10 (Liber Imperium)
- Solar Auxilia and Militia Malcador Heavy Tank: Vanquisher battle cannon +20 -> +10 (Liber Imperium, Militia PDF). The option still links the shared "w/ Co-Axial Autocannon" entry; the books list only the cannon.
- Militia Leman Russ: Pintle Mounted Heavy Flamer +5 -> +10 (Militia PDF)
- Militia Cavalry Squad: Militia Lance +5 -> +2 per model (Liber Panoptica, Militia p.27 entry)
- Militia Command Cadre: the special weapon was limited to one per unit. It is now a separate "Militia Bodyguard w/ Special Weapon (1 in 5)" model, one per five models, with the special weapon compulsory on it (Panoptica p.16 wording). Its Nuncio-Vox / Standard one-per-unit limits are counted separately from the ordinary Bodyguards'.
### Checked and left alone
- Panoptica covers: Myrmidon Secutor weapon costs, Arlatax Arc Scourge, Tribune / Shield Captain / Hetaeron paragon weapons, Venatari 190 (+60, printed as "Venetari" in Panoptica), Pursuer Execution Blade, Dracosan and Malcador Demolisher, Malcador sponson lascannon, Field Gun Heavy Lascannon, Militia Leman Russ hull lascannon, Command Cadre plasma gun.
- GW FAQ items sampled in Liber Imperium (Knight Vestal 3+ save, Subjugator unit types, Animus Speculum) are already in the data.

## v104 - GW FAQ gaps and Core Rules check (10 Dec 2026)
Built on v103 with tools/v104.py. The GW December 2023 FAQ errata for the Rulebook, Liber Astartes, Liber Hereticus, Liber Imperium and Liber Mechanicum were checked entry by entry against the data. Nearly all were already present (the old BSData files had the FAQ applied). Three were missing and Panoptica does not override them:
- Legion Kharybdis Assault Claw: added Deep Strike (Liber Astartes FAQ, p.84)
- Medusan Immortal Squad: added Breacher Charge to wargear; removed the bayonet / chain bayonet option (Liber Astartes FAQ, p.283)
- Perturabo: removed Firing Protocols (2) (Liber Hereticus FAQ, p.182)
Also: Solar Auxilia and Militia Malcador Heavy Tank Vanquisher option now links the plain Vanquisher Battle Cannon instead of the Leman Russ "w/ Co-Axial Autocannon" entry.
### Checked, no change
- Core Rules FAQ errata sampled in the game system file (Haywire, Shrouded, Graviton Pulse, Fearless, Battlesmith, Shock Pulse) all match.
- Not checked word for word: reworded special rule text in the FAQ (Mortarion Preternatural Resilience, Achean Configuration, Alpharius Pythian Scales, Deathwing Companion), and the Exemplary Battles / Legacy units FAQs.

## v105 - Exemplary Battles units (10 Dec 2026)
Built on v104 with tools/v105.py. Sources: "HH2 - 1.0 Exemplary Battles Units" PDF (10 units) and Exemplary Battles Volume One (7 datasheets). Where a unit is in both, Volume One is the later print and the data follows it (e.g. Atramentar lightning claw Free, two lightning claws +10). Panoptica has a section for each PDF and wins over both. Checked for all 13 units: stats, unit types, special rules, wargear, composition, every option and cost.
- Red Hand Destroyer Assault Squad: Ravager models with Meteor Hammer / Excoriator Chainaxe 30 -> 25, with Twin Falax Blades / Barb-Hook Lash 30 -> 20, and the same weapons on the 1-in-5 Ravager +15 -> +10 / +5 (Panoptica costs; only the Blood Bonded had them).
- Fulgrim Transfigured: added Move Through Cover.
- Imperial Fists Huscarl Squad: added Huscarl Retinue and Cataphractii Terminator Armour.
- Mortus Poisoner Squad: Poison-master Attacks 1 -> 2; removed the Line sub-type from both profiles (not in the PDF or Panoptica).
- Order of the Broken Claws: Order Cenobite Unit Type contained pasted errata text; now "Infantry (Heavy)".
### Checked, no change
- Atramentar, Dominator Cohort, Nemesis Destroyers, Sanctifiers, Dark Sons of Death, Sun Killers, Deliverers: match print plus Panoptica.
- GW Exemplary Battles FAQ has one errata (Legiones Hereticus wording), no datasheet changes.
- Not in the data: Arcology Incursion Brutes (Volume One p.70s), a Daemon unit that can only be taken in the Scouring of the Auroran Arcology missions.

## v106 - LA/LH option costs, Core Rules wording, Rite of War text

Built on v105 with tools/v106.py.

### Liber Astartes / Liber Hereticus option lists and costs
Every "may take / may exchange" line in both books was resolved against the data (156 candidate differences). Nine were real and are fixed to print (no supplement or GW FAQ touches them):
- Legion Tactical Support Sergeant, Breacher Sergeant, Recon Sergeant: lightning claw +10 to +15.
- Legion Tactical Support Sergeant, Seeker Sergeant: hand flamer +2 to +5.
- Legion Praetor: pair of lightning claws +15 to +20.
- Sokar Stormbird: macro-bomb cluster +60 to +50.
- Thousand Sons Contemptor-Osiron: Kheres assault cannon +10 to +15, graviton gun +15 to +10.

Checked and left (print or Panoptica-family already matches): Contemptor Gravis melta/Kheres, Reaver power/charnabal weapons, Lernaean fists, Storm Eagle, Destroyer sergeant, Tactical/Despoiler/Assault sergeant claws, Scout hand flamer, Seeker lightning claw.
Limit: the sweep goes from book to data, so an extra option in the data that no book prints would not be found.

### Core Rules special rule wording
All 101 rulebook rules compared sentence by sentence with the book, the GW FAQ and Panoptica.
- Transcription typos fixed in: Building Damage Table, Jump Pack, Jet Pack, Artillery Sub-type, Furious Charge, Pinning, Preferred Enemy, Battlements, Multi-part Fortifications, Massive Fortification, Barricades, Destroyer.
- Wording restored to print: Murderous Strike (X), Rampage (X), Hammer of Wrath (X).
- Left as they are: Shrouded, Haywire, Graviton Pulse, Fearless, Battlesmith (GW FAQ wording), Sunder (Panoptica), Precision Strikes clarification note.

### Rite of War text
114 Rite of War rules compared with the books and supplements. Differences are data-entry annotations, supplement text, or sources not uploaded (Constanix provenances, Corrupted Engine). One fix: Chogorian Brotherhood limitation no longer lists Lord of War (LA prints Heavy Support and Fortification only).
Enforcement survey: 61 Rite upgrade entries; 55 are referenced by 3 or more conditions elsewhere. Few references: The Black Watch, The Dark Brethren, The Iron Without, The Red Marked, Rukal Breacher Battalion. None outside its own entry: The Bloodied Claw. Individual restrictions were not tested one by one.

## v107 - Arcology Incursion Brutes

Built on v106 with tools/v107.py. Adds the one printed Exemplary Battles unit that was missing.
- Word Bearers: new Troops unit "Arcology Incursion Brutes" (Exemplary Battles Volume One p.72), shown when Exemplary Units is On. 135 points for 3 models, up to 3 more at +40 each. M8 WS4 BS3 S5 T5 W3 I5 A3 Ld8 Sv4+, Daemon (Line). Daemonic close combat weapons (User, AP -, Melee, Two-handed). Æthereal Invulnerability (5+), Hammer of Wrath (1), Manifested Weapons (AP 3), Traitor.
- The unit carries a note that it is only for the Scouring of the Auroran Arcology missions; the data does not enforce that. Not in any Panoptica-family book.

## v108 - Warlord Traits and Panoptica re-audit

Built on v107 with tools/v108.py.

### Warlord Traits
All 266 Warlord Trait profiles compared sentence by sentence with the books and supplements; every trait printed in Core, LA, LH, LI, LM and Militia is present.
Restored to print (no supplement or GW FAQ changes them):
- Crown Breaker (Geigor Fell-Hand): Feel No Pain (5+), was (4+).
- Comes the Reaper (Typhon): 6" range, was 12".
- Master of the Atramentar (Sevatar): Preferred Enemy only, "Fearless and" removed; Reaction is in the opposing player's Movement phase.
- Slayer of Kings (Sigismund): bonus applies to units with an Imperial Fists model; Victory point is in addition to Mission Objectives.
- Sire of the World Eaters: Reaction bonus lasts only while Angron is alive, in the opposing player's Movement phase.
- Sire of the Emperor's Children: "composed entirely of models", "Game Turn".
- Shadow Behind the Throne (Erebus): phase chosen at the start of the battle, one of the opposing player's phases.
Typos fixed in 15 more traits. Left alone: Wolf of Luna (data says "includes any models", LH prints "composed entirely of models"; source of the data wording unknown).

### Panoptica v5.3 errata pages re-checked against the data
203 stat, cost and special-rule instructions and 448 reworded sentences checked (green/red text colours read from the PDF so struck-out words are not counted). Missing changes applied:
- Castellax-Achea: 100 for the first model, +95 each after (was +100).
- Solar Auxilia Leman Russ Assault Squadron: Rear Armour 11.
- Ruinstorm Daemon Hierarch: WS 6.
- Jorlund Hunter Pack: Skirmish Sub-type.
- Crysos Morturg: The Black Shield rule added to his entry.
- Kaedes Nex: Consul (Moritat).
- Feudal Hierarchy: new wording.
- Legion Caestus Assault Ram: Transport Capacity 12.
Found, not fixed: Questora Cadre weapon swap is still "entire unit" in the options (Panoptica: any model); only a note rule says so.
All 38 "change the upgrade cost" instructions are confirmed in the data. Not machine-checked: Dedicated Transport lists and "replace the option" wargear swaps.

### Other supplements and Legacies
- Stat lines in Centura, Antiquia, Imperatus and Ingenium: 364 of 369 match the data, the other 5 are naming differences.
- Legacies of the Age of Darkness: the uploaded file is the 2022 print; the data follows v1.2 (Dec 2023) and later campaign books (e.g. Marauder HP 8, Caestus). Profiles that differ from Legacies with no supplement explaining them, left alone: Tylos Rubio, Legion Nullificator Ld, Rylanor, Narik Dreygur, Honoured Telemechrus, Cassian Dracos Reborn, Tybalt Marr.

## v109 - the not-done list: supplement option sweep, Legacies Solar Auxilia, Rite bans (10 Dec 2026)

Script: tools/v109.py (standalone). Built on v108.

Checked
- Option costs: Liber Centura 682 option lines, Ingenium 311, Imperatus 1,158, Antiquia 245, each resolved against the unit in the data. Everything not listed below matches or was a naming difference.
- "!BSC Errors" comments left by an older importer: all of those in PO - Mechanicum, Panoptica Library, Centura Library, PO - Questoris Knights, Mech Library and Legiones Astartes are stale (the item is present now). Those in PO - Asuryani.cat (87 items) and PO - Saedath.cat (15 items) are real and NOT fixed: empty option groups, missing weapons and missing rules on 47 of 65 units (e.g. Farseer cannot become a Skyrunner or take a Singing Spear).
- Legacies of the Age of Darkness: Solar Auxilia v1.1 (GW PDF, warhammer-community .../2023/12/yzZyBCg3l3Bl5BcJ.pdf, read through WebFetch): all 18 datasheets compared for points, stat line, wargear and options. Differences are Panoptica changes except the two fixed below.
- Rites of War: for all 61 Rites, the printed "may not take Fortification / Allied Detachment / Lord of War" lines were checked against the roster logic.

Changes
- 2022 - LI - Sisters Of Silence.cat: Questora Cadre: Vratine bolter swap is per model (Panoptica LI p.48)
- 2022 - LA - Imperial Fists.cat: Huscarl Indomitus: Solarite Power Gauntlet (any model) +5 -> +10 (Centura)
- 2022 - LA - Imperial Fists.cat: Huscarl-Master Indomitus: Solarite Power Gauntlet +5 -> +10 (Centura)
- 2022 - LA - Night Lords.cat: Contekar Cataphractii: Escaton Power Claw +10 -> +15 (Centura)
- 2022 - LA - Word Bearers.cat: Retorka Mher Squad: Warpfire Blaster +5 -> +10 (Centura)
- 2022 - LA - Word Bearers.cat: Retorka Mher Squad: Tainted Claw (boltspitter + talon swap) +10 -> +30 (Centura)
- 2022 - LI - Solar Auxilia.cat: Macharius Heavy Tank Squadron: Imperatus hull and sponson weapon swaps, Dozer Blade +5, Flare Shield +25 added
- PO - Imperialis Militia.cat: Voidjumpers: Stubcarbines, Lascarbines and two pistols cost a flat +10 for the unit (was +1 per model, Lascarbines missing) (Imperatus)
- 2022 - Imperialis Militia.cat: IM Malcador Heavy Tank: now a squadron of 1 to 3 tanks (185 for the first, +160 each extra) (Imperatus)
- 2022 - Imperialis Militia.cat: IM Heavy Ordnance Battery: Earthshaker may be swapped for Anvilus battery + Helical array (free) or Manticore launcher with four Storm Eagle missiles (+35) (Imperatus)
- 2022 - Imperialis Militia.cat: IM Malcador Heavy Tank: leftover Fast category removed (unit type was set to not Fast in v102)
- 2022 - LI - Solar Auxilia.cat: SA Malcador Heavy Tank, Valdor, Malcador Infernus: leftover Fast category removed (unit type was set to not Fast in v102)
- 2022 - LI - Solar Auxilia.cat: Carnodon Strike Squadron: Pintle Mounted Multi-Laser free -> +10 (Legacies Solar Auxilia v1.1)
- 2022 - LI - Solar Auxilia.cat: Destroyer Tank Hunter: missing pintle weapon options added (multi-laser +10, heavy stubber +5, heavy flamer +5) (Legacies Solar Auxilia v1.1)
- 2022 - Horus Heresy.gst: Rites of War: Fortification ban now enforced for The Day of Revelation, The Eskaton Imperative, The Sagyar Mazan; Allied Detachment ban for Destroyer Company, The Gates of Hel, The Red Marked
- 2022 - Horus Heresy.gst: Hammerfall Strike Force: missing Limitations text restored (Liber Astartes p.226)

Left alone, for L
- Solar Auxilia Stormblade, Baneblade, Banehammer, Stormlord, Shadowsword, Stormsword: data has Side armour 13; the GW Solar Auxilia Legacies PDF reads 13/12/12 and Panoptica only raises Front to 14. The Legion versions print Side 13, and the PDF was read through a summariser, so this was not changed.
- Voidjumpers: "all models must take the same option" is still not enforced, only the cost.
- Rites: restrictions that only matter during play (must charge, reserves, etc.) have no roster logic and need none. Allegiance-only restrictions were not re-checked.
- Legacies for Mechanicum and Daemons, and the later GW campaign books, are still not available here.


## v110 - Asuryani and Harlequin repair from Liber Antiquia v1.6 (10 Dec 2026)

Script: tools/v110.py with tools/v110lib.py (standalone, idempotent; `python3 v110.py <repo>/`). Built on v109.

The old importer left "!BSC Errors" comments on 47 of the 65 units in PO - Asuryani.cat and PO - Saedath.cat (missing weapons, empty option groups, missing rules). Every one was rebuilt from the Antiquia datasheets; no "!BSC Errors" comments remain in either file. All armoury weapon profiles already existed in Panoptica Library.cat, so the units now link to them. Multi-mode weapons (Aeldari Missile Launcher, Prism Rifle, Prism Cannon, Doomweaver, Reaper Launcher, Lynx Pulsar and so on) are one roster entry carrying each firing mode.

Beyond the listed gaps:
- Aspect Shrine upgrades (Antiquia p14 to 17) did not exist at all, so the Autarch and Exarchs had no weapons or shrine rules. All nine are now a must-pick-one group on the Autarch and on each Exarch, with costs, granted wargear, weapon swaps and special rules. On Exarchs each shrine carries its per-Detachment limit (Dire Avenger 3, Fire Dragon and Howling Banshee 2, others 1).
- The eight Phoenix Lords and Eldrad can now be picked as Warlord and show their fixed Warlord Trait.
- Vaul's Wrath Support Battery: was locked to one Support Weapon with crew charged 50 each. Now 1 to 3 Support Weapons at 50 points with two free Guardian Crew per weapon, as printed.
- Weapon swaps on repaired units are pick-one groups with the printed weapon selected by default. Units that carry two of a swappable weapon (War Walker, Wraithblades, Wraithlord in-built catapults, Phantom Titan arms) have two slots.
- "May take any of the following" and "One model in the unit may take a:" groups were capped at one pick for the whole group although each item is separately available. The group cap was removed in PO - Asuryani.cat (16 groups), 2022 - Legiones Astartes.cat (Land Raider Tartaros, Rhino Advancer) and Centura Library.cat (10 units).

Per unit:
- Farseer: Witch Weapon choice (Witchblade, Witchstaff, Singing Spear +5), Skyrunner upgrade +25 selectable, jetbike removed from the foot Farseer, Adamantium Will (3+)
- Wraith Guide: Witch Weapon added
- Eldrad Ulthran: Armour of the Last Runes, Staff of Ulthamar, Adamantium Will (2+) and Warlord: Fate Reader added
- Guardian Officer Cadre: Skyrunner Officer selectable (20 + 15 per model), 1 to 9 officers in total
- Seer Council: Witch Weapon choice with Singing Spear +15, Warlock Skyrunners selectable (35 + 15 per model), jetbike removed from foot Warlocks
- War Walker Squadron: two weapon slots, each a Shuriken Cannon by default and swappable; Aeldari Missile Launcher +10 added
- Guardian Defenders: Defender Platform: Aeldari Missile Launcher +10 added, Shuriken Cannon selected by default
- Storm Guardians: Shuriken Pistol and Chainsword on every Storm Guardian; Defender Platform Aeldari Missile Launcher +10; special weapon models start with their weapon
- Wave Serpent: hull Twin-Linked Shuriken Catapult and turret Gravis Shuriken Cannon selected by default, turret Twin-Linked Aeldari Missile Launcher +10, any-of upgrades no longer limited to one
- Falcon Squadron: hull Twin-Linked Shuriken Catapult and turret Gravis Shuriken Cannon selected by default, turret Twin-Linked Aeldari Missile Launcher +10, any-of upgrades no longer limited to one
- Fire Prism Squadron: Turret Mounted Prism Cannon added, hull Twin-Linked Shuriken Catapult added as the default, any-of upgrades no longer limited to one
- Night Spinner Squadron: Turret Mounted Doomweaver added, hull Twin-Linked Shuriken Catapult added as the default, any-of upgrades no longer limited to one
- Firestorm Squadron: hull Twin-Linked Shuriken Catapult added as the default, any-of upgrades no longer limited to one
- Shadow Spectres: Prism Rifle added
- Shining Spears: Laser Lance added
- Warp Spiders: Death Spinner added
- Dark Reapers: Reaper Launcher added
- Shroud Runners: Mark of Kurnous added; Ghostwalker Matrix and Star Engines can be taken together
- Vyper Squadron: Aeldari Missile Launcher +10 added; unit upgrades can be combined
- Nightwing Interceptor Squadron: Holo-Fields added; two Aeldari Missile Launchers +10 option added; Scatter Lasers selected by default
- Phoenix Bomber Squadron: Strafing Run added; Pulse Laser selected by default
- Vaul’S Wrath Support Battery: 1 to 3 Support Weapons at 50 points each with two free Guardian Crew per weapon (was fixed at one weapon with paid crew); Relentless (Support Weapon only), Guardian Artillerists and Comm-Bead added
- Wraithlord Conclave: two Wraith Gauntlets with in-built Shuriken Catapults added; Wraithsword +15 and Aeldari Missile Launcher +10 options added; either in-built catapult can be replaced
- Wraithseer: Wraithshield added; Aeldari Missile Launcher +10 option added
- Wraithknight: second Heavy Wraithcannon is now its own slot; Arm Mounted Ghostglaive option added
- Skathach Wraithknight: two Arm Mounted Deathshroud Cannons added (one swappable); Arm Mounted Ghostglaive option added
- Vampire Hunter: Twin-Linked Phoenix Missile Launchers, Improved Holo-Fields and Strafing Run added
- Vampire Raider: Twin-Linked Pulse Lasers +25 swap and Twin-Linked Phoenix Missile Launchers +25 added; Improved Holo-Fields and Strafing Run added
- Phantom Titan: two Arm Mounted Phantom-Pulsars added as swappable slots; Wraith Glaive and Twin-Linked Gravis Starcannon option added; Wraithbone Core added
- Revenant Titan: Wraithbone Core added
- Scorpion: Turret Mounted Twin-Linked Revenant Pulsar added; pintle Aeldari Missile Launcher +10 and Searchlight +5 added
- Cobra: pintle Aeldari Missile Launcher +10 and Searchlight +5 added
- Lynx: Centreline Mounted Lynx Pulsar added as the default; Searchlight +5 added
- Webway Gate: Unit Type, composition (2 Wraithbone Arches), Power Field, Webway Strike and Mysterious Statuary added
- Holo-Field Defence Line: Unit Type, composition, Holo-Emitter, Multi-Part Fortification and the Sky Lance +25 / Vibro Disruptor +35 option added
- Avatar Of Khaine: Molten Body and The Wailing Doom added
- Asurmen: The Sword of Asur, The Bloody Twins and Warlord: Hand of Asuryan added
- Baharroth: The Shining Blade, Fury of the Tempest, Haywire Grenades, Sun’s Brilliance and Warlord: Cry of the Wind added
- Drastanta: The Crown of the Seventh Sky, The Celestial Lance, Khaine’s Destrier and Warlord: The Lancer’s Charge added
- Fuegan: Searsong, The Fire Axe and Warlord: Rhana Dandra added
- Irillyth: Spear of Starlight added as a weapon (its text was stuck inside Dawn of Twilight); Warlord: Reaper of Souls added
- Karandras: Arhra’s Bane, Isirmathil & Shadowsting, Scorpion’s Bite and Warlord: The Duellist’s Fury added
- Maugan Ra: The Maugetar and Warlord: The Reaper’s Gaze added
- Jain Zar: Terror’s Lament, Jainas Mor, Zhai Morenn and Warlord: Storm of Silence added
- Troupe Master: Mask of Many Faces added; Haywire Grenades +10 and One Vortex Grenade +25 added; pistol and sword selected by default
- Shadowseer: Haywire Grenades +10 added; Shuriken Pistol selected by default
- Death Jester: Shrieker Cannon added as the default weapon; Aeldari Missile Launcher, Fire Pike, Prism Rifle and Reaper Launcher swaps added; Haywire Grenades +10 added
- Troupe: Lead Player Haywire Grenades +10 added; Harlequin’s Edge moved into the Lead Player’s sword choice; pistol and sword selected by default
- Voidweaver: Prismatic Cannon +5 added as a swap for the Haywire Cannon
- Autarch: Aspect Shrine upgrade added (nine shrines with their costs, wargear, weapon swaps and special rules)
- Aspect Exarchs: Aspect Shrine upgrade added for each Exarch, with the per-Detachment limit on each shrine
- Wraithblades: two Ghostswords added, each its own slot that can be exchanged for a Forceshield +5 or Ghost Axe +10
- PO - Asuryani.cat: 16 "any of the following" / "one model may take" groups no longer limited to a single pick
- skip (already) PO - Saedath.cat: option group limits
- 2022 - Legiones Astartes.cat: 2 "any of the following" / "one model may take" groups no longer limited to a single pick
- Centura Library.cat: 10 "any of the following" / "one model may take" groups no longer limited to a single pick

Checks: all files parse; dangling links 4 and duplicate ids 81, unchanged from v109; rerun changes nothing; clean rebuild from v109 is identical; every Wargear and Special Rules bullet on all 65 Antiquia datasheets is now found on its unit.

Not done (not in the data at all before, and not built here):
- World-Runes (Antiquia p18 onward, the Asuryani equivalent of Rites of War).
- The three generic Asuryani Warlord Traits (p13), and a Warlord pick on generic characters (Autarch, Farseer, Troupe Master and so on). Only the named characters can be marked as Warlord.
- Unit Sub-type and characteristic changes from an Aspect Shrine (Dark Reaper gains Heavy, Shining Spear gains +1 Wound) are shown as a note on the shrine, not applied to the profile. An Exarch keeps the Aspect Armour line next to Heavy Aspect Armour.
- "All models must select the same upgrade" is not enforced. Swap groups on units that had no importer warning were left as they were.


## v111 - Asuryani and Saedath wired into army lists, World-Runes, Warlord Traits (10 Dec 2026)

Script: tools/v111.py (uses tools/v110lib.py; standalone, idempotent; `python3 v111.py <repo>/ [Liber-Antiquia_v1.6.txt]`). Built on v110. World-Rune and Warlord Trait text is read straight from the Antiquia text file.

Finding: PO - Asuryani.cat and PO - Saedath.cat held only shared unit definitions. Nothing linked them at the catalogue root and they had no faction entry, so no unit from either file could be added to a roster (section 1 of these notes already listed them as "not done"). Fixed here, following the pattern of the other wired catalogues:
- PO - Asuryani.cat: 56 units linked at the catalogue root so they can be added to a roster; "Asuryani" faction entry added; 9 Phoenix Lord / Avatar entries moved to the Primarch slot; World-Rune entry with 7 World-Runes (text); Warlord pick and Warlord Traits (3 Asuryani + generic) on Autarch, Farseer and Wraith Guide; Wave Serpent offered as a Dedicated Transport on 10 units
- PO - Saedath.cat: 7 units linked at the catalogue root; "Saedath" faction entry added; Starweaver offered as the Troupe Dedicated Transport
- 2022 - Horus Heresy.gst: The Serpent Host World-Rune added to the Rites that forbid Fortification choices

Details:
- Root links: every unit with a Force Organisation slot. HQ and Troops links also carry the Compulsory HQ / Compulsory Troops categories. Wave Serpent and Starweaver have no slot and are reached through a "Dedicated Transport" group on the units Antiquia allows (Seer Council, Fire Dragons, Striking Scorpions, Howling Banshees, Wraithblades, Wraithguard, Guardian Defenders, Storm Guardians, Dire Avengers, Dark Reapers; Troupe for the Starweaver). Size limits are in the group name, not enforced. With The Crucible of Blood selected, a Falcon appears as a second Dedicated Transport choice.
- Faction entries "Asuryani" and "Saedath" sit in the Allegiance category, which every force needs two selections in (Loyalist/Traitor plus the faction).
- World-Rune entry (Rite of War category, optional, one rune): The Serpent Host, The Sword-Wind, Echoes of the Fallen, The Hunter's Moon, The Tears of Lileath, The Shattered Chains, The Crucible of Blood. Effects and Limitations are text, like most Rites. Enforced: Serpent Host forbids Fortifications; Crucible of Blood shows the Falcon transport.
- Warlord Traits group (same shape as other factions: hidden until the unit is marked Warlord, then one trait required): Falcon's Swiftness, Ambush of Blades, Seer of the Shifting Vector, plus the generic Core traits.

Checks: all files parse; dangling links 4 and duplicate ids 81, unchanged; rerun changes nothing; clean rebuild from v110 is identical. Not load-tested in New Recruit, and this release is the first time these two catalogues can be opened as armies, so they are the ones to test first.

Still not in the data (Antiquia):
- "Xenos" Allegiance (only Loyalist and Traitor can be picked).
- World-Rune effects that move units between slots or change limits (Vypers as Troops, Wraithguard as Troops, 0-1 limits lifted, added Warlocks, Guardian Officer retinues and so on) are text only.
- Saedathii Detachment and the five Grand Performances: Harlequin units go into a normal Allied Detachment; the Detachment rule is shown as text on the Saedath entry.
- Psychic Disciplines: Runes of Battle, Runes of Fate, Runes of Twilight, Phantasmancy. The Aspects of War Advanced Reaction.
- 0-1 limits on Autarch, Aspect Exarchs, Wraithseer were not checked.

## v112 - Weapons of Desperation choice on the Command Squad (10 Dec 2026)

Script: tools/v112.py (standalone, idempotent, run after v111.py).

- "Weapons of Desperation" is the swap list for the Blackshields Oath "The Weapons of Desperation" (bolters and bolt pistols exchanged for autoguns, lasguns, shotguns and similar). Every unit shows it only when that Oath is in the force.
- Legion Command Squad (2022 - Legiones Astartes.cat): the outer "Weapons of Desperation" entry (id 6d7e-a422-7e7d-3138) had no hide rule, so it showed as an empty choice in every Legion army. It now carries the same condition as the list inside it (hidden unless Oath c7be-f327-8718-3dfb is selected).
- Scan of all catalogues: the other four wrapper entries and every link to the two shared groups already had the condition. Nothing else changed.

Checks: all files parse; dangling links 4 and duplicate ids 81, unchanged; rerun changes nothing; only this one catalogue differs from v111. Not load-tested in New Recruit.

## v113 - Rite of War enforcement (12 Dec 2026)

Script: tools/v113.py (needs tools/fx.py and tools/xt.py; idempotent; run after v112.py).

Method: all 61 Rites of War in the "Rites of War" group of the game system were listed with their Effects and Limitations text next to every modifier in any file that reacts to the Rite (slot moves, hidden units, limits, required units). Most Rites were already fully modelled, including Bolt From Blue Skies (Outrider and Sky-Hunter Squadrons as Troops, added in v97). Gaps found and built:

- Cannot be taken by an Allied Detachment (same pattern as Pride of the Legion): Sky-Hunter Phalanx, Last of the Serrated Sun, Breacher Spearhead, Destroyer Company, Tactica Obliqua, Storm-Lance Tumen.
- Required models (force shows an error until taken): Rukal Breacher Battalion needs a Dark Emissary; The Covenant of Fire needs a Legion Champion; The Red Marked needs Aeonid Thiel; Destroyer Company needs a Siege Breaker or Moritat; The Iron Without needs a Warsmith, Siege Breaker or Barabas Dantioch.
- Tactica Obliqua: Loyalist only; at least one Heavy Support Squad; at least one Assault Squad or Despoiler Squad (two Tactical Squads as Compulsory Troops was already enforced).
- The Iron Without: the single Fast Attack choice limit was only on the Crusade chart; now on the other chart that carries the limit as well.
- Breacher Spearhead: Veteran Squads and Tactical Support Squads can take "Boarding Shields (Breacher Spearhead)" at +5 points per model (whole squad), shown only with the Rite.
- Angel's Wrath (Liber Centura change): a Caestus Assault Ram can be taken as a Dedicated Transport wherever a unit can take a Land Raider Proteus Carrier (71 Dedicated Transport groups), shown only with the Rite.

Checked and already enforced by hiding the Rite: Loyalist/Traitor limits on The Iron Without, Rukal Breacher Battalion and The Black Watch; Allied-only on The Black Watch. Liber Ingenium and Liber Imperatus contain no Rites of War.

Still text only (the builder cannot check these, or they are in-game rules): Warlord requirements (for example "must be the Warlord", "Warlord must have a Spatha bike or boarding shield"); deployment and Reserves rules; "more units of X than Y" counts for Rukal Breacher Battalion and Breacher Spearhead; Bolt From Blue Skies bikes for every Independent Character and Movement 16 for Heavy Support and Lords of War beyond the units already hidden; maximum squad size for Tactica Obliqua and The Storm of War Compulsory Troops; shielded Heavy units counting as Compulsory Troops in Breacher Spearhead; the Heavy Sub-type from Breacher Spearhead shields is a note on the upgrade.

Checks: all files parse; dangling links 4 and duplicate ids 81, unchanged; rerun changes nothing. Not load-tested in New Recruit.

## v114 - Imperialis Militia Provenances of War (13 Dec 2026)

Script: tools/v114.py (needs tools/fx.py and tools/xt.py; idempotent; run after v113.py).

Method: all 26 Provenances were listed with their text next to every modifier that reacts to them (tools/opts2.py). Provenances 1 to 19 (GW list plus Panoptica changes) were already modelled. The seven Liber Imperatus Provenances (20 to 26) had their text only, and the "Liber Imperatus additions" to older Provenances were text only. Built:

- Mutual exclusions ("may not be chosen in conjunction with") for Acolytes of the Saviour Emperor, Knight World, Mark of the Aeldari, Ratling Enclave, Trailblazers, Voidborne Raiders, in both directions with Kinfolk Helots, Abhuman Muster, Debased Rabble, Tainted Flesh and Ogryn Conscripts.
- Acolytes of the Saviour Emperor: Discipline Master Cadres hidden. (Loyalist only was already enforced.)
- Ratling Enclave: Ratling Squads as Troops; BS +1, I +1, M -1, WS -1, S -1, T -1 on the 24 Militia Infantry/Cavalry profiles that Kinfolk Helots already modifies (Ratling Squads are not changed); Force Commander Longlas or Sniper Rifle +10.
- Ogryn Conscripts: Ogryn Beastmasters as Fast Attack.
- Knight World: one Armiger Helverin Talon and one Armiger Warglaive Talon available as Heavy Support (the book allows a single Talon of either kind; the "either" is not enforced).
- Trailblazers: Reconnaissance Squads gain Line, lose Support Squad, BS +1; Command Cadres and Grenadier Squads may take Longlas or Sniper Rifles at +10 per model.
- Cyber-augmetics: Enginseer Auxilia Detachments gain Line. Legacy of the Great Crusade: Mounted Command Cadre BS +1.
- New entries in the shared "Provenance Options" group (same convention as Relic Arms, Blessed Arms, Frenzon): Mark of the Aeldari Lasblasters (free), Shuriken Catapults (+20 per unit), Shuriken Pistols (+10 per unit), Force Commander Shuriken Pistol (free) or Fusion Pistol (+10), Plasma Grenades (free); Mining Colony tools (up to two of Heavy Rock Saw +5, Drill +10, Cutter +15), Seismic Cannon +10 / Mining Laser +15 for a Heavy Stubber, Heavy Seismic Cannon / Heavy Mining Laser for a Lascannon; Voidborne Raiders Boarding Shield (Force Commander free, other Characters +5, whole Command Cadre or Grenadier Squad +25) and Combat Shields for an Infantry Squad +20; Debased Rabble / Tainted Flesh Force Commander Tainted Blade, Axe or Maul +5; Kinfolk Helots Power Pack tools (up to two of Circular Stone Saw +5, Stone Burner +10, Gem Extractor +10, Kinfolk Arc Welder +15).

These options are unit-level purchases with the weapon profile attached. They do not remove the weapon they replace from the model's list, which is how the older Provenance options already work.

Still text only: Acolytes "every Compulsory Troops unit needs a Demagogue"; Knight World "army must include a Knight" and the Lord of War allowance; Mining Colony Hades Breaching Drill / Goliath as Dedicated Transports; Ogryn Conscripts Chimera as Dedicated Transport; Armoury of Old Night Carnodon and Hellhound weapon swaps and Relic Arms for Mounted Command Cadres; Survivors of the Dark Age pintle twin-linked bolter; Voidborne Raiders Heavy Sub-type; "one level lower" and other Allies Matrix changes; Mark of the Aeldari Xenos Allegiance.

Checks: all files parse; dangling links 4 and duplicate ids 81, unchanged; rerun changes nothing. Not load-tested in New Recruit.

## v115 - Solar Auxilia Cohort Doctrine limits (tools/v115.py)

Second half of the non-Legion army option pass. Solar Auxilia Cohort Doctrines, Blackshields Oaths and Daemon Ætheric Dominions were compared with their text and were already modelled, apart from five Solar Auxilia limits that were text only:

- Legion-Sworn Cohorts: can only be picked in an Allied Detachment.
- Scourge Pattern Cohorts: Primary Detachment only, and no Allied Detachment in the army.
- Siege Pattern Cohorts: Primary Detachment only.
- Armoured Fist Pattern Cohorts: no Fortification choice.

Still text only: Armoured Fist Warlord and Movement 0 limits, Siege Pattern "must take a Dedicated Transport or Defence Line" beyond the existing minimums, Feral Pattern weapon options. Custodes, Sisters of Silence, Mechanicum, Questoris, Titan Legions and Traders Militant have no army-level option group to enforce.

## v116 - Callidus Phase Sword (tools/v116.py)

Reported by L: the Clade Callidus Assassin's Phase Sword showed no weapon profile. The entry existed but its four characteristics were empty. Filled from Liber Imperium p117: Range -, Str 3, AP 1, Melee, Rending (5+), Phase Shift. Also fixed "Saves of Damage Mitigation" to "or" in Phase Shift and Synaptic Disruptor.

All other Assassin weapon profiles (seven Clades, 13 weapons) were compared with Liber Imperium and the Panoptica replacements (Exitus Rifle, Animus Blast, Hookfang) and match. Wargear lists, Panoptica Wounds 3 and added special rules are present.
