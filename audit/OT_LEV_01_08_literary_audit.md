# Wave L1 Pass 2B — Literary, Clean-Room & Register Audit: Leviticus 1–8 (`LEV 1–8`)

- **Scope:** Leviticus chapters 1–8 (`208` verses, `3,126` WLC/OSHB tokens)
- **Target Files Audited:** `translations/ot/LEV/ch_01.json`–`ch_08.json`
- **Source & Governance Cross-Checks:**
  - `data/ot/LEV/brief_01_15.md`
  - `data/ot/glossary_pentateuch.json` (`146` locked entries; `98` tagged `LEV`)
  - `exports/audit/OT_LEV_01_08_fidelity_audit.md` (all `9/9` Pass 2A fixes preserved verbatim, incl. `5:7` `penalty for guilt`)
  - `CHARTER.md` v2.0 (§5 Old Testament Governance)
  - `translations/ot/EXO/ch_28.json`, `ch_29.json` (priestly vesting & ordination harmonization + house-style `saying` benchmark: `EXO` has only `2×` `OLV`, `1×` `ODV` across 40 chapters)
- **`auditor_model` Status:** Left empty (`""`) across all 8 chapters (pending Pass 3 sign-off).
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 8 chapters (`ch_01`–`ch_08`).
- **Total Surgical Edits Applied:** **35 edits across 7 chapters** (`ch_01`: 5, `ch_02`: 1, `ch_03`: 0, `ch_04`: 3, `ch_05`: 9, `ch_06`: 6, `ch_07`: 8, `ch_08`: 3) — **31 `literary`**, **3 `dynamic`**, **1 `exegetical_note`**.

---

## 1. Hard-Lock, Clean-Room & Register Verification Matrix

| Audit Criterion | Expected (`CHARTER.md` / `brief_01_15.md` / Pass 2B) | Observed (`ch_01`–`ch_08` post-edit) | Status |
| :--- | :--- | :--- | :---: |
| **Verse Count** | `17 + 16 + 17 + 35 + 26 + 23 + 38 + 36 = 208` | `208` | PASS |
| **`H3068` (`יהוה`) Parity** | `102×` (`9+11+10+17+12+10+17+16`) | `OAV`: `102× YHWH`; `OLV`: `102× Yahweh`; `ODV`: `102× Yahweh` | PASS |
| **Forbidden `LORD` / `Jehovah`** | `0` across all tiers | `0` | PASS |
| **`H430` (`אֱלֹהִים`)** | `2×` (`2:13`, `4:22`) | `2×` (`God`) | PASS |
| **Poetry Lock (`is_poetry: false`)** | `0` poetic verses; `0` `\n` line breaks | `0` poetic verses; `0` `\n` | PASS |
| **Single Brackets `[...]` in `OLV`/`ODV`** | `0` | `0` | PASS |
| **Straight ASCII Quotes (`'`/`"`)** | `0` across all tiers & notes | `0` | PASS |
| **Curly Double & Single Quote Balance** | `100%` balanced per chapter & tier | `100%` balanced across all 8 chapters × 3 tiers (see §2) | PASS |
| **Stray Markdown `*` / `_`** | `0` stray markdown spans (`_` allowed only in literal JSON filenames/field names in notes: `ch_06.json`, `ch_07.json`, `has_lxx_text:`) | `0` in tiers; `0` markdown italics in notes | PASS |
| **Doubled Words** | `0` across all tiers | `0` | PASS |
| **`ODV` `shall` & Contractions** | `0` `shall`, `0` contractions | `0` `shall`, `0` contractions | PASS |
| **Archaism / Discourse Gate (`OLV`/`ODV`)** | `0` `lest`, `slew`, `behold`, `befall`, `hewed`, `thereof`, `herein`, `thereby`, `now therefore`, `moreover`, `saying` | `0` hits across all 208 verses (`16` `OLV` + `1` `ODV` `saying` removed; `2×` `thereby`, `1×` `Moreover` removed) | PASS |
| **5-Token Speech-Intro Ratios** | `>= 1.00` (words ÷ 5 WLC tokens) | Lowest ratio **`1.00`** (`5/5` on `4:1, 5:14, 5:20, 6:1, 6:12, 6:17, 7:22, 7:28, 8:1` `OLV`; `4:1, 7:22, 7:28, 8:1` `ODV`) | PASS |
| **Locked Sacrificial & Priestly Terms** | `burnt offering`, `grain offering`, `peace/fellowship offering`, `sin/purification offering`, `guilt/reparation offering`, `food offering`, `pleasing/soothing aroma`, `anointed priest`, `wave/special offering`, `contribution/sacred offering` | 100% consistent across all 208 verses; `H6999` (`קָטַר`) **`26/26`** *in smoke* in `OLV` (`2:11` harmonized) | PASS |
| **Pass 2A Fixes Preserved** | All `9/9` (`1:17`, `3:11`, `4:12`, `5:7`, `6:8`, `6:19`, `7:34`, `8:2`, `8:7`) | `9/9` verified intact verbatim (incl. `5:7` `penalty for guilt`) | PASS |
| **`auditor_model` Field** | Empty (`""`) pending Pass 3 | `""` across all 8 chapters | PASS |
| **`export_bible.audit_ot_chapter`** | `0 errors, 0 warnings` | **`0 errors, 0 warnings`** (`ch_01`–`ch_08`) | PASS |

---

## 2. Per-Chapter Edit & Quote-Balance Summary

| Chapter | Verses | `OLV` Edits | `ODV` Edits | Note Edits | Total Edits | `OAV` `“/”` `‘/’` | `OLV` `“/”` `‘/’` | `ODV` `“/”` `‘/’` | Gate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_01`** | 17 | 4 | 1 | 0 | **5** | `1/1` `1/1` | `1/1` `1/1` | `1/1` `1/1` | `0/0` |
| **`ch_02`** | 16 | 1 | 0 | 0 | **1** | `0/0` `0/0` | `0/0` `0/0` | `0/0` `0/0` | `0/0` |
| **`ch_03`** | 17 | 0 | 0 | 0 | **0** | `0/0` `0/0` | `0/0` `0/0` | `0/0` `0/0` | `0/0` |
| **`ch_04`** | 35 | 3 | 0 | 0 | **3** | `1/1` `1/1` | `1/1` `1/1` | `1/1` `1/1` | `0/0` |
| **`ch_05`** | 26 | 7 | 2 | 0 | **9** | `2/2` `0/0` | `2/2` `0/0` | `2/2` `0/0` | `0/0` |
| **`ch_06`** | 23 | 6 | 0 | 0 | **6** | `3/3` `2/2` | `3/3` `2/2` | `3/3` `2/2` | `0/0` |
| **`ch_07`** | 38 | 7 | 0 | 1 | **8** | `2/2` `2/2` | `2/2` `2/2` | `2/2` `2/2` | `0/0` |
| **`ch_08`** | 36 | 3 | 0 | 0 | **3** | `3/3` `1/1` | `3/3` `1/1` | `3/3` `1/1` | `0/0` |
| **TOTAL** | **208** | **31** | **3** | **1** | **35** | **`12/12` `7/7`** | **`12/12` `7/7`** | **`12/12` `7/7`** | **`0/0`** |

---

## 3. Itemized Surgical Edits Applied (`35` Total)

### Leviticus 1 (`5` edits: `4 OLV`, `1 ODV`)
1. **`LEV 1:1` (`literary`) — Redundant `saying` marker**
   - **Before:** `Yahweh called to Moses and spoke to him from the tent of meeting, saying:`
   - **After:** `Yahweh called to Moses and spoke to him from the tent of meeting:`
   - **Rationale:** Harmonizes with `EXO` house style (removes redundant `לֵאמֹר` participial marker; `OAV` retains `, saying:`).
2. **`LEV 1:2` (`literary`) — Clean-room crispness (`any one of you`)**
   - **Before:** `‘When any one of you brings an offering to Yahweh,`
   - **After:** `‘When anyone among you brings an offering to Yahweh,`
   - **Rationale:** Breaks commercial ESV echo (*When any one of you brings an offering*) and matches natural diction across `LEV 1–8`.
3. **`LEV 1:6` (`literary`) — Tautology / intra-book harmonization**
   - **Before:** `Then he shall skin the burnt offering and cut it into its pieces.`
   - **After:** `Then he shall skin the burnt offering and cut it into pieces.`
   - **Rationale:** Removes redundant possessive `its` (ESV/NRSV echo) and harmonizes with `OLV 8:20` (*cut the ram into pieces*).
4. **`LEV 1:12` (`literary`) — Tautology / intra-book harmonization**
   - **Before:** `Then he shall cut it into its pieces, along with its head and its fat,`
   - **After:** `Then he shall cut it into pieces, along with its head and its fat,`
   - **Rationale:** Same cleanup and harmonization as `1:6` and `8:20`.
5. **`LEV 1:17` (`dynamic`) — Pleonasm**
   - **Before:** `without dividing it completely apart, and the priest will burn it on the altar,`
   - **After:** `without dividing it completely, and the priest will burn it on the altar,`
   - **Rationale:** Eliminates redundant `completely apart`.

### Leviticus 2 (`1` edit: `1 OLV`)
6. **`LEV 2:11` (`literary`) — Cultic verb lock (`קָטַר` Hiphil `H6999`)**
   - **Before:** `for you shall burn no leaven and no honey as a food offering to Yahweh.`
   - **After:** `for you shall offer no leaven and no honey up in smoke as a food offering to Yahweh.`
   - **Rationale:** Sole `H6999` occurrence in `LEV 1–8 OLV` missing *in smoke*; brings `OLV` to **`26/26`** consistency distinguishing altar-smoke `קָטַר` from waste-incineration `שָׂרַף`.

### Leviticus 3 (`0` edits)
- Clean across all 17 verses; locked peace-offering/fat-tail/food-offering terminology and `3:11` Pass 2A apparatus fix verified intact.

### Leviticus 4 (`3` edits: `3 OLV`)
7. **`LEV 4:1` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
   - **Before:** `Then Yahweh spoke to Moses, saying,`
   - **After:** `Then Yahweh spoke to Moses:`
8. **`LEV 4:2` (`literary`) — Redundant `saying` marker**
   - **Before:** `“Speak to the people of Israel, saying, ‘When anyone sins unintentionally`
   - **After:** `“Speak to the people of Israel: ‘When anyone sins unintentionally`
9. **`LEV 4:35` (`literary`) — Intra-chapter phrasing consistency**
   - **Before:** `for the sin which he has committed, and he shall be forgiven.’”`
   - **After:** `for the sin he has committed, and he shall be forgiven.’”`
   - **Rationale:** Aligns with all 8 other `the sin he has committed` occurrences across `LEV 4–5` (`4:3, 23, 28; 5:5, 6, 7, 10, 11`).

### Leviticus 5 (`9` edits: `7 OLV`, `2 ODV`)
> **Note:** Pass 2A fix at **`LEV 5:7` (`literary`)** (*as his penalty for guilt, for the sin he has committed, two turtledoves*) is preserved verbatim.
10. **`LEV 5:14` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
    - **Before:** `Then Yahweh spoke to Moses, saying:`
    - **After:** `Then Yahweh spoke to Moses:`
11. **`LEV 5:17` (`literary`) — Clean-room ESV echo & intra-book harmonization**
    - **Before:** `If anyone sins by doing any one of the things that by the commandments of Yahweh ought not to be done, though he does not know it,`
    - **After:** `If anyone sins by committing any deed prohibited by the commandments of Yahweh, though he does not know it,`
    - **Rationale:** Eliminates verbatim ESV echo (*things that by the commandments of Yahweh ought not to be done*) and harmonizes with `OLV 4:2, 13, 22, 27` (*prohibited by the commandments of Yahweh*).
12. **`LEV 5:20` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
    - **Before:** `Then Yahweh spoke to Moses, saying:`
    - **After:** `Then Yahweh spoke to Moses:`
13. **`LEV 5:20` (`dynamic`) — Sole redundant `saying` marker in `ODV LEV 1–8` (5-tok ratio `6/5 = 1.20`)**
    - **Before:** `Again Yahweh spoke to Moses, saying:`
    - **After:** `Then Yahweh spoke again to Moses:`
14. **`LEV 5:21` (`literary`) — Clean-room ESV echo**
    - **Before:** `by deceiving his neighbor in a matter of a deposit or security, or through robbery, or if he has extorted his neighbor,`
    - **After:** `by deceiving his neighbor over a deposit or a pledge of security, or by robbery, or by extorting his neighbor,`
    - **Rationale:** Breaks commercial ESV cadence (*in a matter of a deposit or security, or through robbery, or if he has…*) with clean parallel *by… or by…* structure and faithful `תְּשׂוּמֶת יָד` nuance (*pledge of security*).
15. **`LEV 5:22` (`literary`) — Archaism `thereby` + ESV cadence**
    - **Before:** `—in any of all the things that people do and sin thereby—`
    - **After:** `—in any of the deeds through which people commit sin—`
16. **`LEV 5:25` (`literary`) — Double `guilt offering` tautology**
    - **Before:** `And he shall bring to the priest as his guilt offering to Yahweh an unblemished ram from the flock, according to your valuation, as a guilt offering.`
    - **After:** `And he shall bring to the priest as his penalty to Yahweh an unblemished ram from the flock, according to your valuation, as a guilt offering.`
    - **Rationale:** Harmonizes `אֶת־אֲשָׁמוֹ ... לְאָשָׁם` with `OLV 5:15` (*as his penalty ... as a guilt offering*), eliminating the jarring doubled *guilt offering*.
17. **`LEV 5:25` (`dynamic`) — Double `reparation offering` tautology**
    - **Before:** `Then he must bring to the priest his reparation offering for Yahweh: a ram without defect from the flock, appraised at the proper value, as a reparation offering.`
    - **After:** `Then he must bring to the priest his penalty for Yahweh: a ram without defect from the flock, appraised at the proper value, as a reparation offering.`
    - **Rationale:** Harmonizes with `ODV 5:15` (*as his penalty ... as a reparation offering*).
18. **`LEV 5:26` (`literary`) — Archaism `thereby` + ESV cadence**
    - **Before:** `for any one of all the things that one may do and thereby become guilty.”`
    - **After:** `for any of the deeds through which a person becomes guilty.”`

### Leviticus 6 (`6` edits: `6 OLV`)
19. **`LEV 6:1` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
    - **Before:** `Then Yahweh spoke to Moses, saying:`
    - **After:** `Then Yahweh spoke to Moses:`
20. **`LEV 6:2` (`literary`) — Redundant `saying` marker**
    - **Before:** `“Command Aaron and his sons, saying, ‘This is the law of the burnt offering:`
    - **After:** `“Command Aaron and his sons: ‘This is the law of the burnt offering:`
21. **`LEV 6:3` (`literary`) — Clean-room ESV echo**
    - **Before:** `and he shall take up the ashes to which the fire has reduced the burnt offering on the altar and place them beside the altar.`
    - **After:** `and he shall take up the ashes left where the fire has consumed the burnt offering on the altar and place them beside the altar.`
    - **Rationale:** Replaces ESV *to which the fire has reduced the burnt offering* and reflects Hebrew `תֹּאכַל` (*consume*) directly.
22. **`LEV 6:12` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
    - **Before:** `Then Yahweh spoke to Moses, saying:`
    - **After:** `Then Yahweh spoke to Moses:`
23. **`LEV 6:17` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
    - **Before:** `Then Yahweh spoke to Moses, saying:`
    - **After:** `Then Yahweh spoke to Moses:`
24. **`LEV 6:18` (`literary`) — Redundant `saying` + archaic inverted `shall` + ESV echo**
    - **Before:** `“Speak to Aaron and to his sons, saying, ‘This is the law of the sin offering: in the place where the burnt offering is slaughtered shall the sin offering be slaughtered before Yahweh; it is most holy.`
    - **After:** `“Speak to Aaron and to his sons: ‘This is the law of the sin offering: the sin offering shall be slaughtered before Yahweh in the place where the burnt offering is slaughtered; it is most holy.`

### Leviticus 7 (`8` edits: `7 OLV`, `1 exegetical_note`)
25. **`LEV 7:10` (`literary`) — Clean-room ESV/NRSV echo**
    - **Before:** `shall belong equally to all the sons of Aaron, one as much as another.`
    - **After:** `shall belong equally to all the sons of Aaron, each sharing alike.`
26. **`LEV 7:22` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
    - **Before:** `Then Yahweh spoke to Moses, saying,`
    - **After:** `Then Yahweh spoke to Moses:`
27. **`LEV 7:23` (`literary`) — Redundant `saying` marker**
    - **Before:** `“Speak to the people of Israel, saying, ‘You shall eat no fat of ox or sheep or goat.`
    - **After:** `“Speak to the people of Israel: ‘You shall eat no fat of ox or sheep or goat.`
28. **`LEV 7:24` (`literary`) — Clean-room ESV/NRSV echo**
    - **Before:** `The fat of an animal that dies of itself and the fat of one torn by beasts may be put to any other use, but you shall by no means eat it.`
    - **After:** `The fat of an animal that dies naturally or is torn by wild beasts may be used for any other work, yet you shall certainly never eat it.`
    - **Rationale:** Replaces ESV/NRSV *dies of itself … may be put to any other use, but you shall by no means eat it* while preserving emphatic inf. abs. force (`אָכֹל לֹא תֹאכְלֻהוּ`).
29. **`LEV 7:24` (`exegetical_note`) — Apparatus synchronization with edit #28**
    - **Before:** `= ‘you shall by no means eat it’;`
    - **After:** `= ‘you shall certainly never eat it’;`
30. **`LEV 7:26` (`literary`) — Stiff `Moreover` + verbatim ESV echo**
    - **Before:** `Moreover, you shall eat no blood whatever, whether of bird or of animal, in any of your dwelling places.`
    - **After:** `And you shall eat no blood at all, whether of bird or of beast, in any of your dwelling places.`
    - **Rationale:** Removes `Moreover` and commercial echo (*eat no blood whatever, whether of bird or of animal*) while preserving *dwelling places* (`3:17`, `EXO 12:20`).
31. **`LEV 7:28` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
    - **Before:** `Then Yahweh spoke to Moses, saying,`
    - **After:** `Then Yahweh spoke to Moses:`
32. **`LEV 7:29` (`literary`) — Redundant `saying` marker**
    - **Before:** `“Speak to the people of Israel, saying, ‘Whoever offers the sacrifice of his peace offerings to Yahweh`
    - **After:** `“Speak to the people of Israel: ‘Whoever offers the sacrifice of his peace offerings to Yahweh`

### Leviticus 8 (`3` edits: `3 OLV`)
33. **`LEV 8:1` (`literary`) — Redundant `saying` marker (5-tok ratio `5/5 = 1.00`)**
    - **Before:** `Then Yahweh spoke to Moses, saying,`
    - **After:** `Then Yahweh spoke to Moses:`
34. **`LEV 8:31` (`literary`) — Redundant `saying` marker**
    - **Before:** `as I commanded, saying, ‘Aaron and his sons shall eat it.’`
    - **After:** `just as I commanded: ‘Aaron and his sons shall eat it.’`
35. **`LEV 8:33` (`literary`) — Verbatim ESV echo**
    - **Before:** `for it will take seven days to ordain you.`
    - **After:** `for seven days are required to complete your ordination.`
    - **Rationale:** Eliminates ESV echo (*for it will take seven days to ordain you*) and reflects the Hebrew triple `מָלֵא` wordplay (`מְלֹאת / מִלֻּאֵיכֶם / יְמַלֵּא`) more faithfully.

---

## 4. Clean-Room & Pentateuch House-Style Retention Notes

The following phrases were deliberately **retained** after cross-checking `translations/ot/EXO` and `data/ot/LEV/brief_01_15.md` because they represent locked Open Bible Pentateuch terminology or exact `EXO 28–29` harmonizations rather than commercial echoes:
- `girded ... with the sash / sashes` (`OLV 8:7, 13`) — matches `EXO 29:9` (`gird them with sashes`)
- `golden plate, the holy crown` (`OLV 8:9`) / `gold medallion, the sacred crown` (`ODV 8:9`) — matches `EXO 28:36; 29:6`
- `long lobe of the liver`, `entrails`, `skillfully woven waistband`, `lobe of Aaron’s right ear` — matches `EXO 28:8, 27–28; 29:5, 13, 17, 20, 22`
- `dash ... against the sides of the altar all around` (`OLV`) / `splash ... against all sides of the altar` (`ODV`) — matches `EXO 24:6, 8; 29:16, 20`
- `perpetual statute`, `throughout your generations`, `dwelling places` — matches `EXO 12:20; 27:21; 28:43; 29:9, 42; 30:8, 10, 21, 31`
- `offer ... up in smoke` (`OLV`, now `26/26` on `H6999` `קָטַר`) — preserves the locked cultic contrast with waste-incineration `שָׂרַף`
- `sin offering` (`ODV ch. 5` where moral sin is explicit) vs. `purification offering` (`ODV chs. 4, 6, 7, 8`) — follows `brief_01_15.md` §3.1 explicitly

---

## 5. Scope & Non-Modification Check

Only `translations/ot/LEV/ch_01.json`, `ch_02.json`, `ch_04.json`, `ch_05.json`, `ch_06.json`, `ch_07.json`, and `ch_08.json` were modified (`ch_03.json` required `0` edits), plus this audit report (`exports/audit/OT_LEV_01_08_literary_audit.md`). No `LEV 9–27`, `GEN`, `EXO`, `NUM`, `DEU`, or NT files were modified.
