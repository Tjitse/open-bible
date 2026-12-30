# OT ODV Polish Audit — Batch P09: Exodus 31–40

- **Scope:** `json/ot/EXO/ch_31.json` through `ch_40.json` (10 chapters, 325 verses)
- **Field Modified:** Top-level `dynamic` (`ODV`) only
- **Verses Updated:** 181 of 325
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Source Hebrew:** `data\ot\EXO\ch_31.json`–`ch_40.json`
- **Special-Care Anchors:** `EXO 33:19` (quoted in `ROM 9:15`), `EXO 34:6–7` (Thirteen Attributes of Yahweh), `EXO 34:23` (locked title `the Sovereign Yahweh, the God of Israel`), `EXO 35–40` (Tabernacle construction & consecration)

---

## 1. Before / After Non-`dynamic` SHA-256

Hash computed over all top-level metadata and every verse field except `dynamic` (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, etc.) across `ch_31.json`–`ch_40.json` using UTF-8 canonical JSON (`sort_keys=True, ensure_ascii=False`).

| Check | SHA-256 |
|---|---|
| **Before** | `f9e51fbf7929f2ace30356714ff2a6afa18196e70b70a7607db5ec5fb72148e0` |
| **After** | `f9e51fbf7929f2ace30356714ff2a6afa18196e70b70a7607db5ec5fb72148e0` |
| **Status** | **100% IDENTICAL** (`MATCH = True`) |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ (vs Before) | Δ (vs OLV) | `;` (B→A) | `—` (B→A) | `>=32w` (B→A) | Ratio Min–Max | Errs | Warns |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 31 | 18 | 406 | 402 | 374 | -28 | -32 | 2→0 | 4→0 | 1→0 | 1.00–2.22 | 0 | 0 |
| 32 | 35 | 1,014 | 999 | 931 | -68 | -83 | 2→0 | 3→0 | 3→0 | 1.08–2.33 | 0 | 0 |
| 33 | 23 | 670 | 628 | 580 | -48 | -90 | 1→0 | 0→0 | 2→0 | 1.23–2.80 | 0 | 0 |
| 34 | 35 | 975 | 958 | 863 | -95 | -112 | 3→0 | 7→0 | 4→0 | 1.11–2.43 | 0 | 0 |
| 35 | 35 | 725 | 710 | 643 | -67 | -82 | 11→0 | 7→0 | 3→0 | 0.88–2.33 | 0 | 0 |
| 36 | 38 | 886 | 877 | 794 | -83 | -92 | 4→0 | 5→0 | 4→0 | 0.96–2.50 | 0 | 0 |
| 37 | 29 | 640 | 636 | 582 | -54 | -58 | 0→0 | 8→0 | 2→0 | 1.00–3.33 | 0 | 0 |
| 38 | 31 | 798 | 763 | 682 | -81 | -116 | 1→0 | 5→0 | 4→0 | 1.16–2.67 | 0 | 0 |
| 39 | 43 | 969 | 946 | 897 | -49 | -72 | 13→0 | 4→0 | 4→0 | 1.06–2.14 | 0 | 0 |
| 40 | 38 | 759 | 753 | 734 | -19 | -25 | 1→0 | 0→0 | 1→0 | 1.00–2.44 | 0 | 0 |
| **Total** | **325** | **7,842** | **7,672** | **7,080** | **-592 (-7.7%)** | **-762 (-9.7%)** | **38→0** | **43→0** | **28→0** | **0.88–3.33** | **0** | **0** |

*Lowest-ratio verses:* `EXO 35:11` (`0.88`, 14w / 16t), `EXO 35:26` (`0.90`, 9w / 10t), `EXO 36:2` (`0.96`, 24w / 25t) — all strictly above the `0.85` floor.

---

## 3. Notable Before / After Samples

- **`EXO 31:4` (Glossary Lock for `בָּרָא`):**
  - Before: `to create intricate designs and work in gold, silver, and bronze,`
  - After: `to devise intricate designs and work in gold, silver, and bronze,`
  - *Same lock fix applied in `EXO 35:32`, reserving `create` uniquely for `בָּרָא` (`EXO 34:10`).*
- **`EXO 31:13` (Split 39w sentence):**
  - Before: `“Tell the Israelites, ‘Above all, you must keep my Sabbaths, because the Sabbath is a sign between me and you for all your generations, so that you will know that I am Yahweh, who sets you apart as holy.`
  - After: `“Tell the Israelites, ‘Above all, keep my Sabbaths. The Sabbath is a sign between me and you for all your generations, so you will know that I am Yahweh, who sets you apart as holy.`
- **`EXO 32:1` (Natural contraction in human dialogue):**
  - Before: `...we have no idea what has happened to him.”`
  - After: `...we don’t know what’s happened to him.”`
  - *Matched in `EXO 32:23`; `Don’t` applied in Aaron’s plea at `EXO 32:22`. Zero contractions in divine speech, prayer, covenant formulas, legal codes, poetry, narrative, or Tabernacle sections.*
- **`EXO 32:18` (Poetry 4-line parity + remove `;`):**
  - Before: `Moses replied,\n“That is not the sound of shouts of victory,\nand it is not the sound of cries of defeat;\nwhat I hear is the sound of singing.”`
  - After: `Moses replied,\n“That is not the sound of shouts of victory,\nnor the sound of cries of defeat.\nWhat I hear is the sound of singing.”`
- **`EXO 32:32` (Aposiopesis without em-dash):**
  - Before: `Now, please, if you will forgive their sin—but if not, then blot my name out of the book you have written.”`
  - After: `Now, if you will forgive their sin… but if not, please blot me out of the book you have written.”`
- **`EXO 33:19` (NT-quoted anchor — `ROM 9:15`):**
  - Before: `He answered, “I will cause all my goodness to pass right before you, and I will proclaim my name, Yahweh, in your presence. I will show grace to anyone I choose, and I will show compassion to anyone I choose.”`
  - After: `He answered, “I will make all my goodness pass before you, and I will proclaim my name, Yahweh, before you. I will be gracious to whom I will be gracious, and I will have mercy on whom I will have mercy.”`
- **`EXO 34:6–7` (Thirteen Attributes + gender/cross-ref alignment with `EXO 20:5`):**
  - Before (`v6`): `Yahweh passed in front of Moses and proclaimed, “Yahweh, Yahweh, a God compassionate and gracious, slow to anger, and rich in unfailing love and faithfulness,`
  - After (`v6`): `Yahweh passed before Moses and proclaimed, “Yahweh, Yahweh, a God compassionate and gracious, slow to anger, and rich in unfailing love and faithfulness,`
  - Before (`v7`): `...bringing the consequences of the parents’ iniquity upon their children and grandchildren, to the third and fourth generation.”`
  - After (`v7`): `...bringing the consequences of the fathers’ iniquity upon their children and grandchildren, to the third and fourth generation.”`
- **`EXO 36:8` (Crisp Tabernacle spec + split 38w sentence):**
  - Before: `All the skilled artisans among the workers then made the tabernacle out of ten curtain panels of finely twisted linen woven with blue, purple, and scarlet yarn, with cherubim artfully worked into the fabric by a skilled designer.`
  - After: `All the skilled artisans made the tabernacle with ten curtain panels of finely twisted linen and blue, purple, and scarlet yarn. A skilled designer wove cherubim into the fabric.`
- **`EXO 39:21` (Split 43w sentence):**
  - Before: `Then they tied the breastpiece by its rings to the rings of the ephod with a blue cord, keeping it positioned above the skillfully woven waistband so that the breastpiece would not come loose from the ephod, just as Yahweh had commanded Moses.`
  - After: `They tied the breastpiece by its rings to the rings of the ephod with a blue cord, keeping it above the skillfully woven waistband. That way it would not come loose from the ephod, just as Yahweh had commanded Moses.`
- **`EXO 40:38` (Smooth final verse, remove stiff `For ` opener & filler `clearly`):**
  - Before: `For Yahweh’s cloud hovered over the tabernacle by day, and fire shone inside the cloud by night, clearly visible to the entire house of Israel at every stage of their journey.`
  - After: `Yahweh’s cloud hovered over the tabernacle by day, and fire shone inside it by night, visible to the entire house of Israel at every stage of their journey.`

---

## 4. Verifier & Gate Results

| Gate | Target | Result |
|---|---|---|
| `export_bible.audit_ot_chapter("EXO", ch, src, tr)` | `errs=[], warns=[]` on all 10 chapters | **PASS** (`0` errs, `0` warns) |
| Non-`dynamic` SHA-256 parity | 100% identical | **PASS** |
| OT Ratio Band `[0.85, 4.20]` | All 325 verses | **PASS** (`0.88–3.33`) |
| Divine Name Lock (`H3068`/`H3069` → `Yahweh`) | 0 missed | **PASS** (`0` missed) |
| No all-caps `LORD` | 0 hits | **PASS** (`0`) |
| Semicolons `;` | 0 | **PASS** (`0`, down from 38) |
| Em-dashes `—` | 0 | **PASS** (`0`, down from 43) |
| Sentences `>= 32` words | 0 | **PASS** (`0`, down from 28) |
| Outer curly double quotes `“ ”` balance | 100% balanced per chapter | **PASS** |
| Nested curly single quotes `‘ ’` balance | 100% balanced per chapter | **PASS** (1 plural possessive `fathers’` in `34:7` accounted for) |
| Straight ASCII quotes (`'` / `"`) | 0 | **PASS** (`0`) |
| Single brackets (`[...]`) | 0 | **PASS** (`0`) |
| Markdown italics (`*` / `_`) | 0 | **PASS** (`0`) |
| Unicode NFC clean & UTF-8 trailing `\n` | All 10 files | **PASS** |
| Poetry `\n` parity (`EXO 32:18`) | Match `literary` (`3` newlines / 4 lines) | **PASS** (`0` mismatches) |
| Filler intensifiers (`completely`, `utterly`, `deeply`, `truly`, `very`, `entirely`, `every single`, etc.) | 0 remaining | **PASS** (`0`) |
| Stiff Bible-ese sentence openers (`For `, `Therefore,`, `Behold,`, `Moreover,`, etc.) | 0 remaining | **PASS** (`0`; prepositional `"For the..."` phrases in chs. 36 & 39 retained) |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| `EXO 31:10` | `finely woven garments` | בִּגְדֵי הַשְּׂרָד (`H8278`) | `service garments` / `braided cloths` | Rare noun (4× OT: 31:10; 35:19; 39:1, 41); Swete LXX renders *liturgical robes*. Locked across Exod 31–39 to match note. |
| `EXO 32:18` | `the sound of singing` | קוֹל עַנּוֹת (`H6030`) | `the sound of revelry` / `antiphonal singing` | Completes triple homographic pun on `ענות` (victory / defeat / Piel singing); LXX adds *of wine* to sharpen carousing nuance. |
| `EXO 32:29` | `Today you have been dedicated to Yahweh’s service` | מִלְאוּ יֶדְכֶם הַיּוֹם לַיהוָה | `Dedicate yourselves to Yahweh today` | MT reads Qal imperative (`fill your hand`); ODV aligns with LXX aorist indicative treating vv. 27–28 as the act of consecration. |
| `EXO 33:19` | `and I will have mercy on whom I will have mercy` | וְרִחַמְתִּי אֶת־אֲשֶׁר אֲרַחֵם | `and I will show compassion on whom I will show compassion` | `have mercy` preserves the canonical cadence of `ROM 9:15` (LXX `ἐλεήσω` / `οἰκτειρήσω`), while `show compassion` captures `רָחַם` echoing `רַחוּם` in `34:6`. |
| `EXO 34:7` | `bringing the consequences of the fathers’ iniquity` | פֹּקֵד עֲוֺן אָבוֹת | `visiting the fathers’ iniquity` | Expanded slightly for dynamic clarity while aligning `fathers’` with `EXO 20:5` and Hebrew `אָבוֹת`. |
| `EXO 34:28` | `the Ten Commandments` | עֲשֶׂרֶת הַדְּבָרִים | `the Ten Words` | Traditional ODV idiom matching reader familiarity; `OLV` retains literal `the Ten Words` (LXX `τοὺς δέκα λόγους`). |
| `EXO 35:7` | `fine leather` | עֹרֹת תְּחָשִׁים (`H8476`) | `beaded leather` / `dugong skins` / `hyacinth-dyed skins` | Uncertain loanword (`tḥs` / `tuḫas`); locked consistently across Exod 25–39 to match note and avoid anachronistic *badger skins*. |

---

## Note-vs.-ODV Flags

None. All 20 explicit `ODV` wording/lock checks across `exegetical_note` fields in `EXO 31–40` (including `31:10`, `32:6`, `32:15`, `32:29`, `33:16`, `34:23`, `35:7`, `35:19`, `36:19`, `37:6`, `39:1`, `39:5`, `39:26`, `39:41`, and `39:43`) remain 100% consistent with the polished `dynamic` text.
