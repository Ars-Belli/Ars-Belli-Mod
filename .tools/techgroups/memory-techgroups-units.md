# Tech groups & regional units - working memory

> Planning notes for the Ars Belli **tech-group + regional-unit** system.
> Status: **design only** - no repo files changed for this system yet.
> Companion to the repo `memory.md` (project-wide notes); the working plan lives in the Copilot session workspace (`plan.md`).
> Last updated: 2026-12-19

---

## 1. What we are building

Two linked systems:

1. **Tech groups for EU5** - 10 regional groups instead of EU4's 14 `unit_type` buckets:
   Western, Eastern, Anatolian/Turkic, Muslim (Persian-Arab), Indian, East Asian,
   SE Asian (synthetic), Steppe, African, New World.
   Effects: research speed + asymmetric traits, advance gating, unit rosters, dynamic upgrade.
   Assignment: scripted trigger (culture group / religion / region / original capital) -> country variable
   `abm_tg_<group>` plus a monotonic rank variable; init on game start + monthly fallback for spawned tags.
   Gating may only *add* visibility, never hide researched content (`potential` is not retroactive).
2. **Regional units** - the vanilla generic tech line (`a_men_at_arms`, `a_halberdiers`, `a_pikemen`, ...)
   is replaced per tech group, so Europe, Persia, China and Mesoamerica field different units.
   This baseline is what the existing special units are re-based onto.

## 2. Decisions log

| # | Decision | Note |
|---|---|---|
| 1 | Tech-group taxonomy = 10 regional groups | Oceania/Australia unassigned (11th group or fold into SE Asian) |
| 2 | Regional-unit concept = generated unit types per age | 10 groups x 4 arms x 5 ages (A2-A6) = 200 units (+ the A2 second light-infantry block = 210); A1 (Traditions) stays generic; artillery + auxiliary shared and untouched |
| 3 | Methodics iteration 1: EU4 pip averages per age / per component, role-classified 4-arm table | **Rejected** - made Western units look far weaker than Muslim/Anatolian for too long |
| 4 | Methodics iteration 2: hand-written archetype matrix | **Rejected** - "cherry-picked" |
| 5 | Methodics iteration 3: normalised archetype matrix, **zero-sum** (row sum 0 + column sum 0 per age) | Verified in SQL. Superseded by 6 |
| 6 | Methodics iteration 4 (CURRENT): **anchor model** | "Maybe it shouldn't be zero-sum?" -> 0 = the vanilla age template, no row/column sum constraints, columns may drift, a group may be + in all four arms |
| 7 | Scale | 1 step = 2.5 % damage; positive step -> `strength_damage_done` / `morale_damage_done`, negative -> `strength_damage_taken` / `morale_damage_taken`; integer steps -2..+2 |
| 8 | Generic vanilla line | **Replaced** - hidden for every country with a tech group (`NOT = { abm_has_tech_group = yes }`); remains as fallback for unassigned countries (Oceania) |
| 9 | Existing special units | **Re-based** - `copy_from = a_age_N_<category>` -> the regional baseline unit of their group/age/arm; inherit the archetype step, keep only their own bonuses |
| 10 | Naming | Distinct historical name per age, so each group's roster reads as an upgrade chain |
| 11 | Mercenaries | Stay generic (34 `a_abm_merc_*`); only their `upgrades_to` targets need checking |

## 3. Files in this folder

| File | Rows | Content |
|---|---|---|
| `eu4_land_units.csv` | 293 | every EU4 land unit model: `unit_type, arm, unlock_tech, age, unit_name, off_fire, def_fire, off_shock, def_shock, off_morale, def_morale, total_pips` |
| `unit_type_age_avg.csv` | 128 | per `unit_type` x arm x age: `n_units, avg_total_pips` + averages of the six pip components |
| `table1_total_pips.csv` | 190 | per `tech_group, tech, age, unit_type`: `total_pips, avg_pips` (ceil to 0.5), `avg_pips_raw`, `worst_pips`, `budget` = total_pips / worst_pips |
| `archetype_matrix_anchor.csv` | 50 | CURRENT archetype matrix: `age, tech_group, light_infantry, heavy_infantry, light_cavalry, heavy_cavalry` (steps -2..+2 vs the vanilla age template) |
| `archetype_matrix_zero_sum_superseded.csv` | 50 | SUPERSEDED zero-sum matrix, same columns |
| `memory-techgroups-units.md` | - | this file |

Source: local EU4 install (`common/units/*.txt`, `common/technologies/mil.txt`), cross-checked against the wiki 1.35
tables (all 293 rows verified: the six pips sum to the wiki Total pips).

Age bins (EU4 MIL tech -> EU5 age): A2 = tech 1-2, A3 = 3-10, A4 = 11-18, A5 = 19-25, A6 = 26-32; A1 (Traditions) is empty.

EU4 `unit_type` -> our 10 groups: western->Western, eastern->Eastern, ottoman->Anatolian, muslim->Muslim,
indian->Indian, chinese->East Asian, nomad_group->Steppe, sub_saharan->African,
mesoamerican/north_american/south_american->New World, SE Asian synthetic = avg(Indian, Chinese).
aboriginal_tech / polynesian_tech unassigned (Oceania); high_american excluded (fantasy, cost 0, very high pips).

Notes on the EU4 side: at equal tech index the non-European groups are *not* behind in pips - EU4 compensates via
tech-cost modifiers (`common/technology.txt` `start_cost_modifier`: western 0, eastern 0.20, ottoman 0.25, muslim 0.40,
indian 0.50, chinese 0.60, sub_saharan 0.60, nomad_group 0.75, mesoamerican 1.50, north/south_american 2.50,
polynesian 2.00, aboriginal 2.50), starting-institution penalties and lower start levels.

## 4. Archetype matrix - CURRENT: anchor model

`abm_arch_anchor` (50 rows: age x group x 4 arms), reproduced below as four tables.

**Semantics**

- `0` = the vanilla age template, unchanged (no damage modifier at all).
- A cell is that group's **absolute** deviation from the era's standard unit - not from the other nine groups.
- Integer steps in -2..+2; 1 step = 2.5 % damage.
  `step > 0` -> `strength_damage_done = step*0.025`, `morale_damage_done = step*0.025`;
  `step < 0` -> `strength_damage_taken = |step|*0.025`, `morale_damage_taken = |step|*0.025`;
  `step = 0` -> no modifier.
- **No row-sum rule and no column-sum rule.** Columns are allowed to drift (see "Drift" below).

#### Light infantry

| Group | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|
| Western | -1 | -1 | -1 | 0 | +1 |
| Eastern | 0 | -1 | 0 | -1 | 0 |
| Anatolian | +1 | -1 | -1 | +1 | 0 |
| Muslim | -1 | 0 | -1 | -1 | -1 |
| Indian | -1 | 0 | -1 | 0 | 0 |
| East Asian | -1 | 0 | 0 | -1 | 0 |
| SE Asian | +1 | +1 | +1 | +1 | 0 |
| Steppe | 0 | 0 | 0 | 0 | 0 |
| African | +1 | +2 | +2 | +1 | 0 |
| New World | +1 | +1 | +1 | +1 | +1 |

#### Heavy infantry

| Group | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|
| Western | +1 | +2 | +1 | +1 | +1 |
| Eastern | -1 | -1 | -1 | +1 | +1 |
| Anatolian | -1 | +1 | +1 | -1 | -1 |
| Muslim | +1 | -1 | +1 | +1 | -1 |
| Indian | +1 | +1 | -1 | -1 | -1 |
| East Asian | +1 | +2 | +2 | +1 | +1 |
| SE Asian | -1 | -1 | -1 | -1 | 0 |
| Steppe | -1 | -2 | -1 | -1 | -2 |
| African | -1 | -1 | -1 | -1 | -1 |
| New World | -1 | -1 | -1 | -1 | -1 |

#### Light cavalry

| Group | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|
| Western | -1 | -1 | +1 | +1 | +1 |
| Eastern | -1 | +2 | -1 | -1 | 0 |
| Anatolian | +1 | +1 | +1 | +1 | +1 |
| Muslim | -1 | -1 | -1 | -1 | +2 |
| Indian | +1 | 0 | +1 | -1 | -1 |
| East Asian | 0 | -2 | -2 | +1 | -1 |
| SE Asian | -1 | -1 | -1 | -1 | -1 |
| Steppe | +2 | +2 | +2 | +2 | +2 |
| African | 0 | -1 | -1 | 0 | 0 |
| New World | -2 | -1 | -1 | -1 | -1 |

#### Heavy cavalry

| Group | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|
| Western | +1 | 0 | 0 | +1 | +1 |
| Eastern | +1 | 0 | +2 | +1 | +1 |
| Anatolian | -1 | -1 | -1 | -1 | -2 |
| Muslim | +1 | +2 | +1 | +1 | 0 |
| Indian | -1 | -1 | +1 | +2 | +2 |
| East Asian | -1 | 0 | 0 | -1 | 0 |
| SE Asian | +1 | +1 | +1 | +1 | +1 |
| Steppe | -1 | 0 | -1 | -1 | -1 |
| African | 0 | 0 | 0 | 0 | 0 |
| New World | -2 | -2 | -2 | -2 | -2 |

### Drift - column sums over the 10 groups (diagnostic only)

| Age | LI | HI | LC | HC |
|---|---|---|---|---|
| A2 | 0 | -2 | -2 | -2 |
| A3 | +1 | -1 | -2 | -1 |
| A4 | 0 | -1 | -2 | +1 |
| A5 | +1 | -2 | 0 | +1 |
| A6 | +1 | -4 | +2 | 0 |

Interpretation: the vanilla heavy-infantry template is a *European* standard (every age's HI column is negative;
only Western and East Asia sit at 0/+1/+2), while light arms drift upward late (the world's light horse in A6 is
past the vanilla light-dragoon template). If the anchor should ever sit at "world average", that is a re-anchor
decision, not a constraint.

### Group arcs (as designed under the anchor model)

- **Western** - A2 feudal heavy (men-at-arms + knights, light arms substandard); A3 pike-block peak (HI +2);
  A4-A5 pike & shot + good horse; A6 all four arms +1 (the era's best army - firepower, skirmishers, cavalry).
- **Eastern** - A2 heavy lancers; A3 hussar / light-horse shift (LC +2); A4 winged hussars (HC +2);
  A5-A6 heavy both (Russian/Swedish model).
- **Anatolian** - A2 light ghazi horse/azaps; A3-A4 janissary + akinci (HI +1, LC +1); A5 light horse again;
  A6 late decay (HI -1, HC -2).
- **Muslim** - A2-A5 heavy-cavalry core (A3 HC +2); A6 shifts to light horse (LC +2), infantry negative.
- **Indian** - A2 heavy inf + light horse; A4-A6 shock cavalry / elephants (HC +2), infantry negative late.
- **East Asian** - massed infantry core (HI +2 in A3-A4) with the weakest horse (LC -2).
- **SE Asian** - elephants + skirmishers (LI +1, HC +1) for four ages, then elephants only (A6).
- **Steppe** - LC +2 in every age (identity), heavy infantry -1..-2, shock cavalry -1.
- **African** - light infantry only (LI +2 in A3-A4), heavy arm neutral, fades to baseline by A6.
- **New World** - light infantry +1 throughout, no heavy arm (HI -1, HC -2), cavalry absent early (LC -2 in A2, then -1).

### What changed vs the zero-sum version (15 cells)

- Western A4 HC -1 -> 0; A5 LI -1 -> 0, HC -1 -> +1; A6 LC -1 -> +1, HC -1 -> +1 (now +1/+1/+1/+1).
- New World: all ages re-derived absolutely (LI +1, HI -1, HC -2; LC -2 in A2 then -1).
- Eastern A2 HC +2 -> +1; A6 LI and LC -1 -> 0.
- Anatolian A6 HI 0 -> -1, HC -1 -> -2.
- East Asian A2 LC +1 -> 0.
- Steppe A4 HC -2 -> -1 (HI 0 -> -1); A6 HI -1 -> -2.
- African A6 HI 0 -> -1.

## 5. Archetype matrix - SUPERSEDED: zero-sum model

`abm_arch_zero` - kept for diff / history. Rules were: per group x age the 4 arms sum to 0 (every strength paid by
a weakness), per age x arm the 10 groups sum to 0 (0 = average of the 10 groups), budget <= 2 up / <= 2 down.
It produced the awkward cells fixed above (Western A6 forced to negative cavalry, New World LC +1, ...).

#### Light infantry

| Group | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|
| Western | -1 | -1 | -1 | -1 | +1 |
| Eastern | 0 | -1 | 0 | -1 | -1 |
| Anatolian | +1 | -1 | -1 | +1 | 0 |
| Muslim | -1 | 0 | -1 | -1 | -1 |
| Indian | -1 | 0 | -1 | 0 | 0 |
| East Asian | -1 | 0 | 0 | -1 | 0 |
| SE Asian | +1 | +1 | +1 | +1 | 0 |
| Steppe | 0 | 0 | 0 | 0 | 0 |
| African | +1 | +2 | +2 | +1 | 0 |
| New World | +1 | 0 | +1 | +1 | +1 |

#### Heavy infantry

| Group | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|
| Western | +1 | +2 | +1 | +1 | +1 |
| Eastern | -1 | -1 | -1 | +1 | +1 |
| Anatolian | -1 | +1 | +1 | -1 | 0 |
| Muslim | +1 | -1 | +1 | +1 | -1 |
| Indian | +1 | +1 | -1 | -1 | -1 |
| East Asian | +1 | +2 | +2 | +1 | +1 |
| SE Asian | -1 | -1 | -1 | -1 | 0 |
| Steppe | -1 | -2 | 0 | -1 | -1 |
| African | -1 | -1 | -1 | -1 | 0 |
| New World | +1 | 0 | -1 | +1 | 0 |

#### Light cavalry

| Group | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|
| Western | -1 | -1 | +1 | +1 | -1 |
| Eastern | -1 | +2 | -1 | -1 | -1 |
| Anatolian | +1 | +1 | +1 | +1 | +1 |
| Muslim | -1 | -1 | -1 | -1 | +2 |
| Indian | +1 | 0 | +1 | -1 | -1 |
| East Asian | +1 | -2 | -2 | +1 | -1 |
| SE Asian | -1 | -1 | -1 | -1 | -1 |
| Steppe | +2 | +2 | +2 | +2 | +2 |
| African | 0 | -1 | -1 | 0 | 0 |
| New World | -1 | +1 | +1 | -1 | 0 |

#### Heavy cavalry

| Group | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|
| Western | +1 | 0 | -1 | -1 | -1 |
| Eastern | +2 | 0 | +2 | +1 | +1 |
| Anatolian | -1 | -1 | -1 | -1 | -1 |
| Muslim | +1 | +2 | +1 | +1 | 0 |
| Indian | -1 | -1 | +1 | +2 | +2 |
| East Asian | -1 | 0 | 0 | -1 | 0 |
| SE Asian | +1 | +1 | +1 | +1 | +1 |
| Steppe | -1 | 0 | -2 | -1 | -1 |
| African | 0 | 0 | 0 | 0 | 0 |
| New World | -1 | -1 | -1 | -1 | -1 |

## 6. Roster plan (the 210 regional units)

Skeleton = the vanilla tech line's combat blocks, mirrored per tech group:

| Age | LI | HI | LC | HC |
|---|---|---|---|---|
| A2 Renaissance | crossbowmen + handgonners (2 units) | men_at_arms | cavalrymen | heavy_cavalrymen |
| A3 Discovery | early_arquebusiers | halberdiers | light_lancers | lancers |
| A4 Reformation | arquebusiers | pikemen | pistoleers | heavy_lancers |
| A5 Absolutism | hunters | musketeers | hussars | gallop_cavalry |
| A6 Revolutions | sharpshooters | fusiliers | light_dragoons | cuirassiers |

- Unit id: `a_abm_tg_<grp>_<vanilla-suffix>` (e.g. `a_abm_tg_western_men_at_arms`,
  `a_abm_tg_anatolian_light_lancers`). Group keys: `western, eastern, anatolian, muslim, indian, eastasian,
  seasian, steppe, african, newworld`.
- Written out in full (same pattern as `abm_tech_line_no_mercenaries.txt`), **not** `copy_from` the hidden
  `a_age_N_<category>` template (that one carries `hide = yes` and `buildable = no`).
- Base = the generic block's keys (`category, max_strength, combat_power, age, maintenance_demand,
  construction_demand`, terrain `combat`/`impact`, `gfx_tags`, and its own modifier where it has one).
  The archetype step is **added** on top. Only blocks with own modifiers: `a_footmen` (-0.05 taken),
  `a_men_at_arms` (-0.1 taken, `combat_speed = 1`), `a_handgonners` (initiative -4, flanking -0.1,
  strength_damage_done 0.1, morale_damage_taken -0.1, combat_speed -1.5, morale_damage_done 0.10).
- `upgrades_to` chains to the next age's unit of the same group + arm; the A6 unit ends the chain.
- `country_potential = { abm_tg_is_<group> = yes  NOT = { has_advance = <next unit's advance> } }`.
- Advances: one per unit, `abm_tg_<grp>_<suffix>_advance`, `age` = the unit's age,
  `potential = { abm_tg_is_<group> = yes }`, `unlock_unit = a_abm_tg_<grp>_<suffix>`,
  `requires` = the parent of the vanilla advance unlocking the same slot (rule: *custom unit advances mirror their
  stock unit's prerequisites* - `STOCK_UNIT_REQUIRES` in `.tools/scripts/update_advance_names_icons_requires2.py`).
- Exception: New World gets no LC/HC in A2 (no horses) - the generator has a skip list.
- Generic line edited: 34 blocks in `in_game/common/unit_types/abm_tech_line_no_mercenaries.txt` get
  `NOT = { abm_has_tech_group = yes }` added to their `country_potential`.
- Specials re-based: ~86 units across 11 files (`abm_uniques_for_age_1..4*.txt`, `0_abm_knights.txt`,
  `a_bedouin_cavalry.txt`, `abm_units_bohemia/india/italy/steppes.txt`, `D008_abm_byzantine_unit_types.txt`) -
  swap `copy_from` to the regional unit, re-declare own `country_potential` / `upgrades_to` / `gfx_tags` /
  `location_potential`; their own modifiers now stack on the baseline step.
- Planned new files:
  - `.tools/scripts/techgroup_units/roster_data.js` (names, descs, steps, gfx, skip flags)
  - `.tools/scripts/techgroup_units/generate_techgroup_units.js` (Node, `--check`)
  - `in_game/common/unit_types/abm_techgroup_units.txt`
  - `in_game/common/advances/abm_techgroup_units.txt`
  - `in_game/common/scripted_triggers/abm_tech_groups.txt` (`abm_tg_is_<group>` x10 + `abm_has_tech_group`)
  - `main_menu/localization/english/abm_techgroup_units_l_english.yml`

## 7. Naming draft (per age, A2 -> A6)

**Western** - LI: Crossbowmen (+ Handgonners) / Handgunners / Arquebusiers / Jagers / Riflemen -
HI: Men-at-Arms / Landsknechts / Pikemen / Musketeers / Line Infantry -
LC: Hobilars / Light Lancers / Pistoleers / Hussars / Light Dragoons -
HC: Knights / Gendarmes / Heavy Lancers / Carabiniers / Cuirassiers

**Eastern** - LI: Crossbowmen / Handgunners / Haiduks / Pandurs / Grenzers -
HI: Spearmen / Halberdiers / Pikemen / Strelets / Grenadiers -
LC: Light Horsemen / Cossacks / Registered Cossacks / Uhlans / Polish Uhlans -
HC: Boyar Cavalry / Hussars / Winged Hussars / Pancerni / Cuirassiers

**Anatolian** - LI: Azaps / Sekban / Sekban Musketeers / Levends / Basibozuks -
HI: Ghazi Infantry / Janissary Infantry / Janissary Musketeers / Tufenkcis / Nizam-i Cedid Infantry -
LC: Ghazi Horse / Akincis / Delis / Tatar Horse / Bashi-Bazouk Horse -
HC: Sipahis / Sipahis of the Porte / Timariot Sipahis / Kapikulu Sipahis / Sipahi Lancers

**Muslim** - LI: Arab Archers / Tufangchis / Persian Tufangchis / Afghan Jezailchis / Skirmishers -
HI: Askari Infantry / Safavid Infantry / Qurchi Infantry / Musketeers / Nizam Infantry -
LC: Arab Light Horse / Turcoman Horse / Kurdish Horse / Afghan Horse / Camelry -
HC: Ghulams / Qizilbash / Safavid Qurchis / Shahsevan / Qajar Cavalry

**Indian** - LI: Archers / Matchlockmen / Banduqchis / Skirmishers / Sepoys -
HI: Rajput Spearmen / Rajput Infantry / Dakhili Infantry / Musketeers / Sepoy Infantry -
LC: Light Horse / Silhadars / Maratha Horse / Pindaris / Pindari Horse -
HC: Armoured Cavalry / Mansabdar Cavalry / Mansabdar Heavy Cavalry / Sowars / Jagirdar Cavalry

**East Asian** - LI: Crossbowmen / Shenjiying / Shenjiying Musketeers / Green Standard Infantry / Green Standard Riflemen -
HI: Ming Spearmen / Langxian Pikemen / Ming Pikemen / Banner Infantry / Green Standard Fusiliers -
LC: Mongol Light Horse / Border Light Cavalry / Banner Light Horse / Banner Cavalry / Manchu Light Dragoons -
HC: Cataphracts / Guard Lancers / Eight Banners Cavalry / Manchu Bannermen / Banner Cuirassiers

**SE Asian** - LI: Javelineers / Matchlockmen / Jungle Skirmishers / Irregular Skirmishers / Rifle Skirmishers -
HI: Spearmen / Guard Infantry / Pikemen / Musketeers / Royal Guard Fusiliers -
LC: Cham Horse / Light Horse / Skirmish Horse / Light Cavalry / Lancers -
HC: War Elephants / Armoured Elephants / Royal War Elephants / Corps Elephants / Guard Elephants

**Steppe** - LI: Tribal Footmen / Horde Footmen / Veteran Footmen / Steppe Infantry / Irregular Infantry -
HI: Dismounted Warriors / Dismounted Nobles / Horde Spearmen / Dismounted Lancers / Steppe Spearmen -
LC: Horse Archers / Light Horse Archers / Steppe Horse Archers / Horde Horse Archers / Reformed Horse Archers -
HC: Noble Lancers / Heavy Lancers / Steppe Lancers / Noyan Cavalry / Guard Lancers

**African** - LI: Tribal Archers / Archers / Bowmen / Skirmishers / Line Skirmishers -
HI: Tribal Spearmen / Spearmen / Shielded Spearmen / Guard Infantry / Line Infantry -
LC: Sahelian Horse / Light Horse / Mandekalu Horse / Light Cavalry / Cavalry -
HC: Heavy Cavalry / Armoured Horse / Sahelian Heavy Cavalry / Heavy Horse / Cuirassiers

**New World** - LI: Archers / Jungle Archers / Poison Archers / Skirmishers / Irregulars -
HI: Clubmen / Warrior Society / Veteran Warriors / Warriors / Militia -
LC: - (A2 skipped) / Native Cavalry / Light Horse / Light Horse / Scouts -
HC: - (A2 skipped) / Native Lancers / Native Heavy Horse / Guard Lancers / Lances

## 8. EU5 mechanics notes (verified in the mod / vanilla files)

- Unit categories: `army_light_infantry`, `army_heavy_infantry`, `army_light_cavalry`,
  `army_heavy_cavalry`, `army_artillery`, `army_auxiliary`.
- Age templates `a_age_<N>_<age>_<category>` in `in_game/common/unit_types/00_age_templates_land.txt`
  (mod copy; ABM cavalry combat_power 2.4 / 2.4 / 2.4 / 2.75 / 3.02 / 3.25): `hide = yes`, `buildable = no`,
  `max_strength` and `combat_power` scale per age.
- Vanilla tech-line units are overridden in `abm_tech_line_no_mercenaries.txt` (34 `REPLACE:` blocks, fully
  written out, hide-previous via `country_potential = { NOT = { has_advance = <next advance> } }`).
- Special units: `copy_from = a_age_N_<category>`, `is_special = yes`, `buildable = no`, `levy = yes`,
  `country_potential` / `location_potential` (culture group + region + dominant_culture lists), `gfx_tags`.
- Available unit modifiers: `strength_damage_done/taken`, `morale_damage_done/taken`, `initiative`,
  `flanking_ability`, `combat_speed`, `supply_weight`, terrain `combat` / `impact`.
- Advance fields: `age`, `potential`, `allow`, `requires`, `for`, `icon`, `depth`, `unlock_unit`, `content_priority`.
  Mod style: `potential = { has_variable = abm_focus_* }` (focus picks) - the same trick for `abm_tg_is_<group>`.
- Potential-gated advances are not retroactive; hidden advances keep their bonuses.
- Hooks: `on_game_start`, `on_game_started_after_lobby`, `monthly_country_pulse`,
  `in_game/common/on_action/abm_start_units_on_actions.txt`.
- Localisation: `main_menu/localization/english/`, one file per type (`abm_<type>_<region>_l_english.yml`),
  BOM + CRLF, one leading space per entry; unit name key = unit id, plus `<id>_desc`.
- Mercenary unit types: `abm_mercenary_unit_types.txt`, 34 `a_abm_merc_*` (A1: 5, A2-A5: 6 each, A6: 4),
  `limit = 0`, `hide = yes`, `location_potential = { current_age = age_N }`, `upgrades_to = <generic unit>`.

## 9. Open questions / next steps

- **Tech-group variable dependency** - the roster gating needs `abm_tg_<group>` from the `techgroup-classify`
  task (still pending). Stub triggers from culture group / region until then.
- **Re-base inheritance** - `copy_from` a regional unit may inherit `country_potential`, `upgrades_to`,
  `gfx_tags`, `age`; each special has to re-declare its own. Verify one special per family in game.
- **Mercenary `upgrades_to`** - the 34 generic mercenaries point at generic units that are now hidden for
  tech-group countries; check tooltip/behaviour; fallback = drop `upgrades_to` or retarget to the A6 generic.
- **`unlock_unit` multiplicity** - if the engine accepts repeated `unlock_unit` keys, the 210 advances could
  collapse to 20 shared ones (one per age x arm slot).
- **Oceania** still has no tech group (stays on the generic line).
- **Validation plan** - generator `--check` (unique ids, chains end at A6, steps match `abm_arch_anchor`,
  `requires` resolves), Paradox syntax check, fresh-start engine log scan, in-game spot checks, battle-sim smoke test.
- Matrix values are still a design draft: they were migrated from the zero-sum version and only the 15 forced
  cells were re-derived absolutely. A full pass over the anchor numbers is still to be done.
