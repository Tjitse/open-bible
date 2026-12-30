# Wave L1 Pass 3 — Two-Stage Blind Back-Translation Audit: Leviticus 1–8 (`LEV 1–8`)

- **Scope:** Leviticus chapters 1–8 (`208` verses, `3,126` WLC/OSHB tokens)
- **Target Files Audited:** `translations/ot/LEV/ch_01.json`–`ch_08.json`
- **Protocol:** Strict Two-Stage Blind Back-Translation
  - **Stage 1 (BLIND):** Read ONLY `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all `208` verses before consulting Hebrew WLC/OSHB, `analytical` (`OAV`), `exegetical_note`, or any governance/audit file.
  - **Stage 2 (UNBLIND):** Cross-checked every Stage 1 observation against raw `data/ot/LEV/ch_01..08.json`, `OAV`, `exegetical_note`, `data/ot/LEV/brief_01_15.md`, `data/ot/glossary_pentateuch.json`, `CHARTER.md` v2.0, `OT_LEV_01_08_fidelity_audit.md`, and `OT_LEV_01_08_literary_audit.md`.
- **Total Surgical Edits Applied:** **10 edits across 4 chapters** (`ch_01`: 2, `ch_02`: 0, `ch_03`: 0, `ch_04`: 0, `ch_05`: 2, `ch_06`: 3, `ch_07`: 3, `ch_08`: 0) — **1 `literary` (`OLV`)**, **9 `dynamic` (`ODV`)**, **0 `exegetical_note`**.
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 8 chapters (`ch_01`–`ch_08`), verified both before and after updating `auditor_model`.
- **`auditor_model` Sign-Off:** Set on `ch_01.json`–`ch_08.json` to:
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Hard-Lock & Governance Verification Matrix

| Audit Criterion | Expected (`CHARTER.md` / `brief_01_15.md` / WLC) | Observed (`ch_01`–`ch_08` post-edit) | Status |
| :--- | :--- | :--- | :---: |
| **Verse Count** | `17 + 16 + 17 + 35 + 26 + 23 + 38 + 36 = 208` | `208` | PASS |
| **`H3068` (`יהוה`) Parity** | `102×` (`9+11+10+17+12+10+17+16`) | `OAV`: `102× YHWH`; `OLV`: `102× Yahweh`; `ODV`: `102× Yahweh` | PASS |
| **`H430` (`אֱלֹהִים`)** | `2×` (`2:13`, `4:22`) | `2×` (`God`) | PASS |
| **Poetry Lock (`is_poetry: false`)** | `0` poetic verses; `0` `\n` line breaks | `0` poetic verses; `0` `\n` | PASS |
| **`אִשֶּׁה` (`H801`) Lock** | `25×` in `LEV 1–8` (`food offering`) | `OLV`: `25/25`; `ODV`: `25/25` | PASS |
| **`רֵיחַ נִיחֹחַ` (`H5207`) Lock** | `13×` in `LEV 1–8` (`pleasing aroma`) | `OLV`: `13/13`; `ODV`: `13/13` | PASS |
| **`הַכֹּהֵן הַמָּשִׁיחַ` (`H4899`)** | `4×` (`4:3, 5, 16; 6:15`) | `4/4` locked | PASS |
| **`6:5` `H1197` (`וּבִעֵר`)** | `burn` (override OSHB *be brutish*) | Verified `burn wood` in `OAV`/`OLV` | PASS |
| **`H6999` (`קָטַר`) in `OLV`** | `26/26` *in smoke* | `26/26` | PASS |
| **All `9/9` Pass 2A Fixes** | `1:17, 3:11, 4:12, 5:7, 6:8, 6:19, 7:34, 8:2, 8:7` | `9/9` preserved verbatim (incl. `5:7` `penalty for guilt, for the sin he has committed,`) | PASS |
| **Forbidden `LORD` / `Jehovah`** | `0` across all tiers | `0` | PASS |
| **Single Brackets `[...]` in `OLV`/`ODV`** | `0` | `0` | PASS |
| **Straight ASCII Quotes (`'`/`"`)** | `0` across all tiers & notes | `0` | PASS |
| **Balanced Curly Quotes (Double & Single)** | `100%` per chapter & tier | `100%` across all 8 chapters × 3 tiers (see §2) | PASS |
| **Stray Markdown `*` / `_`** | `0` in tiers & notes | `0` in tiers; `0` `*` in notes | PASS |
| **`ODV` `shall` & Contractions** | `0` `shall`, `0` contractions | `0` `shall`, `0` contractions | PASS |
| **Doubled Words & Archaisms (`OLV`/`ODV`)** | `0` doubled; `0` `lest/slew/behold/befall/hewed/thereof/herein/thereby/now therefore/moreover/saying` | `0` hits | PASS |
| **`export_bible.audit_ot_chapter`** | `0 errors, 0 warnings` | **`0 errors, 0 warnings`** (all 8 chapters post-`auditor_model`) | PASS |

---

## 2. Per-Chapter Edit & Quote-Balance Summary

| Chapter | Verses | `OLV` Edits | `ODV` Edits | Note Edits | Total Edits | `OAV` `“/”` `‘/’` | `OLV` `“/”` `‘/’` | `ODV` `“/”` `‘/’` | Gate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_01`** | 17 | 0 | 2 | 0 | **2** | `1/1` `1/1` | `1/1` `1/1` | `1/1` `1/1` | `0/0` |
| **`ch_02`** | 16 | 0 | 0 | 0 | **0** | `0/0` `0/0` | `0/0` `0/0` | `0/0` `0/0` | `0/0` |
| **`ch_03`** | 17 | 0 | 0 | 0 | **0** | `0/0` `0/0` | `0/0` `0/0` | `0/0` `0/0` | `0/0` |
| **`ch_04`** | 35 | 0 | 0 | 0 | **0** | `1/1` `1/1` | `1/1` `1/1` | `1/1` `1/1` | `0/0` |
| **`ch_05`** | 26 | 1 | 1 | 0 | **2** | `2/2` `0/0` | `2/2` `0/0` | `2/2` `0/0` | `0/0` |
| **`ch_06`** | 23 | 0 | 3 | 0 | **3** | `3/3` `2/2` | `3/3` `2/2` | `3/3` `2/2` | `0/0` |
| **`ch_07`** | 38 | 0 | 3 | 0 | **3** | `2/2` `2/2` | `2/2` `2/2` | `2/2` `2/2` | `0/0` |
| **`ch_08`** | 36 | 0 | 0 | 0 | **0** | `3/3` `1/1` | `3/3` `1/1` | `3/3` `1/1` | `0/0` |
| **TOTAL** | **208** | **1** | **9** | **0** | **10** | **`12/12` `7/7`** | **`12/12` `7/7`** | **`12/12` `7/7`** | **`0/0`** |

---

## 3. Itemized Surgical Edits Applied (`10` Total)

### Leviticus 1 (`2` edits: `2 ODV`)
1. **`LEV 1:9` (`dynamic`) — Blind Pronoun-Referent Ambiguity (`יִרְחַץ` vs. `הַכֹּהֵן`)**
   - **Stage 1 Blind Flag:** `He` opening `1:9` immediately after `Aaron’s sons, the priests` (`1:8`) reads as if a priest washes the entrails rather than the lay offerer.
   - **Before:** `He must wash the internal organs and lower legs with water, and then the priest will burn the entire animal on the altar as a burnt offering, a food offering with a pleasing aroma to Yahweh.`
   - **After:** `The offerer must wash the internal organs and lower legs with water, and then the priest will burn the entire animal on the altar as a burnt offering, a food offering with a pleasing aroma to Yahweh.`
   - **Stage 2 Source Verification:** MT `וְקִרְבּוֹ וּכְרָעָיו יִרְחַץ בַּמָּיִם וְהִקְטִיר הַכֹּהֵן` contrasts the offerer (`יִרְחַץ`) with `the priest` (`וְהִקְטִיר הַכֹּהֵן`), explicitly noted in `exegetical_note`. `OLV` retains Hebrew 3ms pronoun cadence.

2. **`LEV 1:13` (`dynamic`) — Blind Pronoun-Referent Misdirection (`יִרְחַץ` after `the priest` in `1:12`)**
   - **Stage 1 Blind Flag:** `ODV 1:12` ends with `and the priest will arrange them on the burning wood on the altar`, causing `He` opening `1:13` to point directly to `the priest`.
   - **Before:** `He must wash the internal organs and lower legs with water, and then the priest will present all of it and burn it on the altar. It is a burnt offering, a food offering with a pleasing aroma to Yahweh.`
   - **After:** `The offerer must wash the internal organs and lower legs with water, and then the priest will present all of it and burn it on the altar. It is a burnt offering, a food offering with a pleasing aroma to Yahweh.`
   - **Stage 2 Source Verification:** Identical MT offerer-vs.-priest contrast (`וְהַקֶּרֶב וְהַכְּרָעַיִם יִרְחַץ בַּמָּיִם וְהִקְרִיב הַכֹּהֵן`).

### Leviticus 5 (`2` edits: `1 OLV`, `1 ODV`)
3. **`LEV 5:7` (`literary`) — Lexical Precision for `שֶׂה` (`H7716`)**
   - **Stage 1 Blind Flag:** `OLV 5:7` narrowed the standard tier from `5:6` (*a ewe lamb or a female goat*) to `a lamb`, conflicting with `ODV 5:7` (*a sheep or a goat*).
   - **Before:** `But if he cannot afford a lamb, then he shall bring to Yahweh as his penalty for guilt, for the sin he has committed, two turtledoves or two young pigeons, one for a sin offering and one for a burnt offering.`
   - **After:** `But if he cannot afford a sheep or a goat, then he shall bring to Yahweh as his penalty for guilt, for the sin he has committed, two turtledoves or two young pigeons, one for a sin offering and one for a burnt offering.`
   - **Stage 2 Source Verification:** MT `דֵּי שֶׂה` (`H7716`) denotes one head of small livestock (*a sheep or a goat*), matching `5:6`, `OAV` (`a lamb [or kid]`), and `ODV`. Pass 2A's edit (`as his penalty for guilt, for the sin he has committed,`) is preserved **verbatim**.

4. **`LEV 5:16` (`dynamic`) — Lexical Precision for `חָטָא מִן־הַקֹּדֶשׁ`**
   - **Stage 1 Blind Flag:** `whatever sacred property he took` sounded narrower than `OLV`'s `what he has fallen short in the holy thing`.
   - **Before:** `He must also make full restitution for whatever sacred property he took, add a fifth to its value, and give it to the priest. Then the priest will make atonement for him with the ram of the reparation offering, and he will be forgiven.`
   - **After:** `He must also make full restitution for whatever sacred property he withheld, add a fifth to its value, and give it to the priest. Then the priest will make atonement for him with the ram of the reparation offering, and he will be forgiven.`
   - **Stage 2 Source Verification:** MT `וְאֵת אֲשֶׁר חָטָא מִן־הַקֹּדֶשׁ` covers defrauding/withholding sacred dues (tithes, firstfruits, vows), matching `OAV` (`[withheld]`) and `OLV` (`fallen short`).

### Leviticus 6 (`3` edits: `3 ODV`)
5. **`LEV 6:2` (`dynamic`) — `תּוֹרָה` (`H8451`) Heading Harmonization Across `LEV 6–7`**
   - **Stage 1 Blind Flag:** `ODV` abruptly switched from `law` in all three `ch. 6` headings (`6:2, 7, 18`) to `instructions` in all three `ch. 7` headings (`7:1, 11, 37`).
   - **Before:** `“Give this command to Aaron and his sons: ‘This is the law for the burnt offering: the burnt offering must stay on the hearth of the altar all night until morning, and the fire on the altar must be kept burning.`
   - **After:** `“Give this command to Aaron and his sons: ‘These are the instructions for the burnt offering: the burnt offering must stay on the hearth of the altar all night until morning, and the fire on the altar must be kept burning.`
   - **Stage 2 Source Verification:** Aligns all six `זֹאת תּוֹרַת ...` headings across `LEV 6–7` (`6:2, 7, 18; 7:1, 11, 37`) and follows `glossary_pentateuch.json` (`H8451`: *distinguish specific ritual “instruction / regulation” (Lev–Num) from comprehensive covenant “law / instruction” (Deut)*).

6. **`LEV 6:7` (`dynamic`) — `תּוֹרָה` Heading Harmonization**
   - **Before:** `And this is the law for the grain offering: Aaron’s sons must present it before Yahweh in front of the altar.`
   - **After:** `And these are the instructions for the grain offering: Aaron’s sons must present it before Yahweh in front of the altar.`

7. **`LEV 6:18` (`dynamic`) — `תּוֹרָה` Heading Harmonization**
   - **Before:** `“Speak to Aaron and his sons and tell them, ‘This is the law for the purification offering: the purification offering must be slaughtered before Yahweh in the same place where the burnt offering is slaughtered; it is most holy.`
   - **After:** `“Speak to Aaron and his sons and tell them, ‘These are the instructions for the purification offering: the purification offering must be slaughtered before Yahweh in the same place where the burnt offering is slaughtered; it is most holy.`

### Leviticus 7 (`3` edits: `3 ODV`)
8. **`LEV 7:3` (`dynamic`) — Redundant Pronoun Calque (`all its fat from it`)**
   - **Stage 1 Blind Flag:** Double-pronoun stutter (`all its fat from it`) carried directly from formal Hebrew syntax into contemporary `ODV`.
   - **Before:** `He is to present all its fat from it: the fat tail, the fat covering the internal organs,`
   - **After:** `He is to present all the fat from it: the fat tail, the fat covering the internal organs,`
   - **Stage 2 Source Verification:** Preserves `מִמֶּנּוּ` (`3ms`, *from it*) clearly in natural English without repeating `its ... from it`.

9. **`LEV 7:13` (`dynamic`) — Tangled Double-`with` Phrasing**
   - **Stage 1 Blind Flag:** `Along with cakes of leavened bread, he is also to present his offering with the thanksgiving sacrifice of his fellowship offering` obscures which items accompany which.
   - **Before:** `Along with cakes of leavened bread, he is also to present his offering with the thanksgiving sacrifice of his fellowship offering.`
   - **After:** `Along with the thanksgiving sacrifice of his fellowship offering, he is also to present cakes of leavened bread as part of his offering.`
   - **Stage 2 Source Verification:** Preserves both `עַל` phrases and `קָרְבָּנוֹ` (*his offering*) faithfully while immediately clarifying the thanksgiving-meal bread accompaniment.

10. **`LEV 7:30` (`dynamic`) — Ritual-Agent Ambiguity (`לְהָנִיף אֹתוֹ תְּנוּפָה`)**
    - **Stage 1 Blind Flag:** `ODV` made the lay offerer wave the breast himself (`and wave the breast`), diverging from `OLV`'s passive (`so that the breast may be waved`) and the priestly wave rites in `8:27, 29`.
    - **Before:** `With his own hands he must carry the food offerings for Yahweh; he is to bring the fat together with the breast, and wave the breast as a special offering before Yahweh.`
    - **After:** `With his own hands he must carry the food offerings for Yahweh; he is to bring the fat together with the breast, so that the breast may be presented as a special offering before Yahweh.`
    - **Stage 2 Source Verification:** MT `לְהָנִיף אֹתוֹ תְּנוּפָה` leaves the waving agent unspecified; passive phrasing avoids falsely attributing sole priestly elevation to the lay worshiper and harmonizes `ODV` with `OLV` and locked `תְּנוּפָה` (`special offering`).

---

## 4. Notable Stage 1 Flags Verified & Intentionally Retained (No Edit)

The following items caught blindly in Stage 1 were verified in Stage 2 as intentional Charter/Brief/MT renderings and deliberately **kept untouched**:
- **`LEV 5:6–13` (`ODV` `sin offering` vs. `purification offering` in chs. `4, 6–8`):** Explicitly prescribed by `brief_01_15.md` §3.1 and `glossary_pentateuch.json` (`purification offering (or sin offering where moral transgression is explicit)`), harmonized with Pass 2B §4.
- **`LEV 1:3` (`OLV` `he` vs. `ODV` `it`):** Reflects `לִרְצֹנוֹ` (`OLV`) vs. `וְנִרְצָה לוֹ` (`1:4`, `ODV`); documented in `1:3` note.
- **`LEV 1:15` (`ODV` `burn the head`):** Aligned with `5:8` apparatus (*completely detached and burned on the altar*).
- **`LEV 3:11, 16` (`OLV` `as food, a food offering` vs. `ODV` `as a food offering`):** Matches `brief_01_15.md` §5.1 verbatim.
- **`LEV 5:8` (`OLV` `front of its neck` vs. `ODV` `base of the head`):** Both reflect `מִמּוּל עָרְפּוֹ` / Swete LXX `ἀπὸ τοῦ σφονδύλου` (*at the vertebra*), documented in `5:8` note.
- **`LEV 6:11` (`OLV` `Whatever touches them`):** Exact MT plural `בָּהֶם` referring immediately back to `food offerings of Yahweh`.
- **`LEV 6:20` (`OLV` `stained part` vs. `ODV` `stained garment`):** Mirrors MT's 3fs `עָלֶיהָ` vs. masculine `הַבֶּגֶד`.
- **`LEV 7:24` (`OLV` `may be used for any other work`):** Pass 2B clean-room replacement for commercial echo, faithful to `לְכָל־מְלָאכָה`.
- **`LEV 8:5` (`ODV` `commanded us to do`), `8:15` (`OLV` `for it` vs. `ODV` `on it`), `8:17` (`OLV` `the bull and its hide`), `8:20` (`OLV` no `on the altar`), `8:31` (`just as I commanded` vs. LXX/SP `I was commanded`):** All verified against MT base text and documented in `exegetical_note`.

---

## 5. Scope & Non-Modification Check

Only `translations/ot/LEV/ch_01.json`–`ch_08.json` (edits in `ch_01, 05, 06, 07`; `auditor_model` updated across all 8) and this report (`exports/audit/BACKTRANS_LEV_01_08.md`) were modified. Zero changes were made to `LEV 9–27`, `GEN`, `EXO`, `NUM`, `DEU`, or NT files.
