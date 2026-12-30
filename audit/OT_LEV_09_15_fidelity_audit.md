# Wave L1 Pass 2A — Philological & Text-Critical Fidelity Audit Report: Leviticus 9–15 (`LEV 9–15`, 248 Verses)

> **Scope:** `json/ot/LEV/ch_09.json`–`ch_15.json` (7 chapters, **248 verses**, cross-checked against WLC/OSHB + Swete LXX `data/ot/LEV/ch_09.json`–`ch_15.json`, `brief_01_15.md`, `glossary_pentateuch.json` [146 locked entries], and `CHARTER.md` v2.0 §5).
> **Mode:** Adversarial Philological, Lexical, Text-Critical & Apparatus Fidelity Audit (Pass 2A).
> **Gate Result (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 7 chapters (`ch_09`–`ch_15`). `auditor_model` intentionally left empty (`""`) pending Pass 3 completion.
> **Surgical Edits Applied:** **8 targeted edits** (all in `exegetical_note`; **0 main-text defects** in `analytical`, `literary`, or `dynamic` tiers across all 248 verses!).

---

## 1. Executive Summary & Per-Chapter Verification Matrix

| Chapter | Verses | `H3068` (`יהוה`) | `OAV` `YHWH` / `OLV` `Yahweh` / `ODV` `Yahweh` | `is_poetry: false` | Ketiv/Qere | DSS Bounds Verified | Surgical Edits | Gate Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: |
| **`LEV 9`** | 24 | 11 | 11 / 11 / 11 | 24 / 24 | 1 (`9:22` `ידו`/`יָדָיו`) | `Mas1b` (`9:1–10, 12–13, 22–24`), `11Q2` (`9:23–24`) | **1** (`exegetical_note`) | `0 err, 0 warn` |
| **`LEV 10`** | 20 | 15 | 15 / 15 / 15 | 20 / 20 | 0 | `11Q2` (`10:1–2`), `11Q1` (`10:4–7`), `Mas1b` (`10:1, 9–20`) | **0** | `0 err, 0 warn` |
| **`LEV 11`** | 47 | 3 | 3 / 3 / 3 | 47 / 47 | 1 (`11:21` `לא`/`לוֹ`) | `Mas1b` (`11:1–13, 15–21, 23–40`), `1Q3` (`11:10–11`), `2Q5` (`11:22, 24–29`), `11Q1` (`11:27–32`) | **3** (`exegetical_note`) | `0 err, 0 warn` |
| **`LEV 12`** | 8 | 2 | 2 / 2 / 2 | 8 / 8 | 0 | **TOTAL DSS LACUNA** (explicitly documented; 0 DSS cited) | **0** | `0 err, 0 warn` |
| **`LEV 13`** | 59 | 1 | 1 / 1 / 1 | 59 / 59 | 0 | `11Q1` (`13:3–9, 39–40, 42–43`), `4Q23` (`13:32–33`) | **3** (`exegetical_note`) | `0 err, 0 warn` |
| **`LEV 14`** | 57 | 11 | 11 / 11 / 11 | 57 / 57 | 0 | `11Q1` (`14:16–21, 52, 54–55, 57`), `4Q23` (`14:22–34, 40–54`), `4Q26` (`14:27–29, 33–36`) | **0** | `0 err, 0 warn` |
| **`LEV 15`** | 33 | 4 | 4 / 4 / 4 | 33 / 33 | 0 | `11Q1` (`15:2–5`), `4Q23` (`15:10–11, 19–24`), `4Q26` (`15:20–24`) | **1** (`exegetical_note`) | `0 err, 0 warn` |
| **TOTAL** | **248** | **47** | **47 / 47 / 47** | **248 / 248** | **2 / 2** | **100% DJD-compliant** | **8** | **`0 err, 0 warn`** |

### Edit Count by Chapter & Field
- **`ch_09.json`:** `1` edit (`9:11` `exegetical_note`)
- **`ch_10.json`:** `0` edits
- **`ch_11.json`:** `3` edits (`11:11, 11:21, 11:43` `exegetical_note`)
- **`ch_12.json`:** `0` edits
- **`ch_13.json`:** `3` edits (`13:3, 13:5, 13:30` `exegetical_note`)
- **`ch_14.json`:** `0` edits
- **`ch_15.json`:** `1` edit (`15:31` `exegetical_note`)
- **Total:** **`8` edits** (`8` `exegetical_note`, `0` `analytical`, `0` `literary`, `0` `dynamic`, `0` metadata).

---

## 2. Itemized Surgical Edits Applied

Every edit below was verified directly against live WLC/OSHB token data across all 39 OT books (`data/ot/*`), Swete LXX (`data/ot/LEV/ch_09..15.json`), and DJD/Masada VI manuscript bounds.

| # | Ref | Field | Defect Type | Before | After | Source Verification |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **`LEV 9:11`** | `exegetical_note` | Swete LXX quote precision | `Swete LXX κατέκαυσεν πυρί)` | `Swete LXX κατέκαυσεν αὐτὰ πυρί)` | `data/ot/LEV/ch_09.json` `lxx_text`: `καὶ τὰ κρέα καὶ τὴν βύρσαν κατέκαυσεν αὐτὰ πυρὶ ἔξω τῆς παρεμβολῆς.` |
| 2 | **`LEV 11:11`** | `exegetical_note` | Live WLC count error (`H8262` `שָׁקַץ`) | `occurring 3× in Leviticus at 11:11, 13, 43; Swete LXX βδελύξεσθε` | `occurring 3× in ch. 11 (11:11, 13, 43; 4× in Leviticus including 20:25; 6× Torah, 7× OT); Swete LXX βδελύξεσθε` | Live WLC `H8262` = **7× OT**, **6× Torah** (`DEU 7:26` [2×]), **4× LEV** (`11:11, 13, 43; 20:25`; `PSA 22:25`). |
| 3 | **`LEV 11:21`** | `exegetical_note` | Unpointed DSS orthography precision | `Mas1b (MasLevᵇ, extant at 11:15–21, reading לוֹ).` | `Mas1b (MasLevᵇ, extant at 11:15–21, reading consonantal לו).` | `Mas1b` is an unpointed Hebrew scroll; avoids implying Tiberian *holem* pointing on the Masada manuscript (aligning with `9:22` `ידיו`). |
| 4 | **`LEV 11:43`** | `exegetical_note` | Live WLC count error (`H8262` `שָׁקַץ`) | `שָׁקַץ H8262, third and final Leviticus use, here factitive` | `שָׁקַץ H8262, third and final use in ch. 11 (fourth and final Leviticus use is 20:25), here factitive` | Live WLC `LEV 20:25` contains `וְלֹא־תְשַׁקְּצוּ אֶת־נַפְשֹׁתֵיכֶם` (4th Leviticus use). |
| 5 | **`LEV 13:3`** | `exegetical_note` | Live WLC count error (`H2930` `טָמֵא` in ch. 13) | `Piel weqatal וְטִמֵּא אֹתוֹ (טָמֵא H2930, 11× in ch. 13)` | `Piel weqatal וְטִמֵּא אֹתוֹ (טָמֵא H2930, 14× total in ch. 13: 12× declarative Piel [vv. 3, 8, 11, 15, 20, 22, 25, 27, 30, 44 (2×), 59] and 2× stative Qal [vv. 14, 46])` | Live WLC `H2930` in `LEV 13` = **14× total** (**12× Piel** + **2× Qal**). |
| 6 | **`LEV 13:5`** | `exegetical_note` | Live WLC count error (`H6581` `פָּשָׂה` in ch. 13) | `פָּשָׂה (H6581 ‘spread,’ 21× in ch. 13; Swete LXX` | `פָּשָׂה (H6581 ‘spread,’ 19× in ch. 13 and 3× in ch. 14 [14:39, 44, 48] = 22× OT/Torah; Swete LXX` | Live WLC `H6581` = **22× OT/Torah/LEV** (**19× ch. 13** + **3× ch. 14** [`14:39, 44, 48`]). |
| 7 | **`LEV 13:30`** | `exegetical_note` | Cognate Strong’s conflation (`H6669` vs `H6668`) | `occurring only in vv. 30, 32, 36 and Ezra 8:27; Swete LXX` | `occurring strictly 3× OT here at vv. 30, 32, 36; cognate verb צָהַב H6668 ‘gleam’ occurs at Ezra 8:27; Swete LXX` | Live WLC `H6669` (`צָהֹב`, adj.) = **3× OT** (`LEV 13:30, 32, 36`). `EZR 8:27#8` `מֻצְהָב` is Hophal pass. ptc. verb **`H6668` (`צָהַב`)**. |
| 8 | **`LEV 15:31`** | `exegetical_note` | False “sole Hiphil in OT” claim (`H5144` `נָזַר`) | `the sole Hiphil occurrence of נָזַר H5144 ‘keep separate / set apart’ in the OT, cognate with נָזִיר ‘Nazirite’` | `the sole Hiphil occurrence in Leviticus—and sole transitive 2mp form in the OT—of נָזַר H5144 ‘keep separate / set apart’ [10× OT, 7× Torah: 6× Hiphil including Num 6:2–3, 5–6, 12, and 4× Niphal including Lev 22:2], cognate with נָזִיר ‘Nazirite’` | Live WLC `H5144` = **10× OT** (**7× Torah**, **2× LEV**): **6× Hiphil** (`LEV 15:31; NUM 6:2, 3, 5, 6, 12`) + **4× Niphal** (`LEV 22:2; EZK 14:7; HOS 9:10; ZEC 7:3`). |

---

## 3. Full Checklist Audit Results

### 3.1 Divine Names (`CHARTER.md` §5.1) — PASS (`47 / 47`)
- Exact `H3068` (`יהוה`) parity verified per verse across all 248 verses: `ch_09` **11**, `ch_10` **15**, `ch_11` **3**, `ch_12` **2**, `ch_13` **1**, `ch_14` **11**, `ch_15` **4** = **`47` total**.
- `OAV` renders `YHWH` (`47×`), `OLV` renders `Yahweh` (`47×`), `ODV` renders `Yahweh` (`47×`).
- **`0` occurrences** of `LORD`, `JEHOVAH`, or `Jehovah` anywhere in `OAV`/`OLV`/`ODV`.
- `H430` (`אֱלֹהִים`): `2×` (`11:44, 45`), correctly rendered **`God`** (overriding OSHB *rulers; judges; angels*).

### 3.2 Poetry Lock — PASS (`0 / 248`)
- **`is_poetry: false`** on **all 248 verses** (`ch_09`–`ch_15`), with **`0` `\n` line breaks** inside any translation tier.

### 3.3 Masoretic *Ketiv / Qere* Locks (`CHARTER.md` §5.2) — PASS (`2 / 2`)
- **`LEV 9:22` (`ידו` / `יָדָיו`):** All three tiers follow *Qere* **`his hands`**, confirmed by Swete LXX (`τὰς χεῖρας`), SP (`ידיו`), and `Mas1b`; *Ketiv* and *Qere* explicitly documented in `exegetical_note`.
- **`LEV 11:21` (`לא` / `לוֹ`):** All three tiers follow *Qere* **`which has [to it]` / `that have`**, confirmed by Swete LXX (`ἔχει σκέλη`), SP (`לו`), and `Mas1b` (polished to **`reading consonantal לו`**).

### 3.4 Skin-Disease / Mildew & Core Lexical / Text-Critical Locks — PASS
- **`LEV 13–14` `צָרַעַת` (`H6883`, `29×`) & `צָרַע` (`H6879`, `4×` in `13–14`):** Strictly rendered **`skin disease` / `infectious skin disease`** (human) and **`mildew`** (fabric/house); **`0` occurrences of `leprosy`, `leper`, or `leprous`** anywhere in `OAV`, `OLV`, or `ODV`.
- **`LEV 13:45`:** **`‘Unclean, unclean!’`** across all three tiers (comma-separated; passes `DOUBLED_RE`).
- **`LEV 13:48–59` `עֵרֶב` (`H6154b`):** **`9 / 9`** occurrences (`13:48, 49, 51, 52, 53, 56, 57, 58, 59`) rendered **`weft`** across all three tiers (overriding OSHB *mixed company*).
- **`LEV 9:24` (`וַיָּרֹנּוּ` `H7442`):** **`shouted for joy`** across all three tiers (overriding OSHB *overcome*).
- **`LEV 10:3` (`וַיִּדֹּם` `H1826a`):** **`was silent`** (`OAV`/`OLV`) / **`remained silent`** (`ODV`) (overriding OSHB *wail*).
- **`LEV 10:10` (`חֹל` `H2455`):** **`common`** across all three tiers (`1×` Torah).
- **`LEV 11:15` (`עֹרֵב` `H6158`):** Translated **`raven`** in all tiers; Swete Codex B omission and `11:15–16` split accurately documented.
- **`LEV 11:16` (`נֵץ` `H5322b`):** **`hawk`** across all three tiers (overriding OSHB *flower*).
- **`LEV 14:41` (`יַקְצִעַ` `H7106` & `הִקְצוּ` `H7096`):** **`scrape off`** across all three tiers (overriding OSHB *cornered* and *cut off peoples*).
- **`LEV 13–14` Diagnostic Consistency:** `נֶגַע`, `שְׂאֵת`, `סַפַּחַת`, `מִסְפַּחַת`, `בַּהֶרֶת`, `נֶתֶק` (`14/14` OT: `13:30–37; 14:54`), `בֹּהַק`, `שְׁחִין`, `מִכְוָה`, `קָרַחַת`, `גַּבַּחַת`, `שְׁתִי`, `עֵרֶב`, `צָרַעַת מַמְאֶרֶת`, and `שְׁקַעֲרוּרֹת` are 100% consistent across all 116 verses.
- **Additional Verified Homograph Overrides:** `H176` *or*, `H352a` *ram*, `H430` *God*, `H801` *food offering*, `H1004a` *house* (`31/31` in ch. 14), `H1101a` *mixed*, `H1354` *eyebrows* (`14:9`), `H2416` *living/raw/wild animal*, `H3384b` *teach* (`10:11; 14:57`), `H3462b` *chronic* (`13:11`), `H4723b` *gathering of water* (`11:36`), `H5137` *sprinkle*, `H5425b` *leap* (`11:21`), `H5844a` *cover* (`13:45`), `H6544b` *let hair hang loose* (`10:6; 13:45`), `H6999` *burn in smoke* vs `H8313` *burn up*, `H2236` *dash* vs `H5137` *sprinkle*, `H3526` *wash clothes* vs `H7364` *bathe* vs `H7857` *rinse*.
- **`LEV 12` Total DSS Lacuna:** Explicitly stated at `12:1`; **`0` DSS citations** across `ch_12.json`.
- **Morphological Mis-Tags Verified:**
  - `Sp2fs`→`2ms` pausal `אִתָּךְ`: **`10:9#7`** and **`10:14#13`** (both rendered masculine singular *you* to Aaron and flagged in `exegetical_note`).
  - `Sp1cp`→`3ms` `מִמֶּנּוּ`: **`15:16#4`** and **`15:32#6`** (both rendered `from him` / `from whom` and flagged in `exegetical_note`).
- ***Qere Perpetuum* `הִוא` Verified:** `ch_10` (`3×`: `12#24, 13#9, 17#11`), `ch_11` (`3×`: `6#6, 6#11, 26#4`, plus plene `הִיא` `39#6`), `ch_13` (`17` surface `הִוא`: `16` tagged `3fs` + `22#9` tagged `3ms` in OSHB, plus `3` plene `הִיא`: `6#17, 10#7, 21#13`), `ch_14` (`1×`: `44#10`), `ch_15` (`3×`: `3#14, 23#9, 25#24`). **100% exact match with live WLC.**
- **Clean-Room & Formatting Checks:** **`0`** straight ASCII quotes (`'`/`"`), **`0`** stray markdown `*`/`_`, **`0`** single brackets `[...]` in `OLV`/`ODV`, **100% balanced curly double quotes (`“...”`)** across all 7 chapters (running depth verified `>= 0` and ending at `0`), **`0`** `\bshall\b` in `ODV`, **`0`** contractions in `ODV`, **`0`** doubled adjacent words, **`0`** word-ratio violations (`0.85–4.2`), **`0`** archaic carryovers (`coney`, `beetle`, `ossifrage`, `ospray`, `lapwing`, `scall`, `tetter`, `lest`, `behold`, `sweet savor`, `offering made by fire`, `swine`, `satyr`, `fuller`) in `OLV`/`ODV`.

### 3.5 Verified Cross-Book Rarity & Live WLC Count Spot-Checks (All Exact)
- `H6883` (`צָרַעַת`): `35` OT, `30` Torah, `29` LEV (`16` human in `13:2–43`, `5` fabric in `13:47–59`, `3` human in `14:1–32`, `2` house in `14:33–53`, `3` colophon in `14:54–57`).
- `H6879` (`צָרַע`): `20` OT, `9` Torah, `5` LEV (`4` in `13–14` + `22:4`).
- `H5424` (`נֶתֶק`): `14` OT/Torah/LEV (`13` in `13:30–37` + `1` in `14:54`).
- `H3992` (`מָאַר`): `4` OT (`LEV 13:51, 52; 14:44; EZK 28:24`).
- `H6867` (`צָרֶבֶת`): `3` OT (`LEV 13:23, 28; PRO 16:27`).
- `H3849` (`לֹג`): `5` OT/Torah/LEV (`14:10, 12, 15, 21, 24`).
- `H4672` (`מָצָא` Hiphil): `3` Torah (`LEV 9:12, 13, 18`!).
- `H2455` (`חֹל`): `7` OT, `1` Torah/LEV (`10:10`).
- `H3519` (`כָּבוֹד`): `200` OT, `24` Torah, `2` LEV (`9:6, 23`).
- `H8263` (`שֶׁקֶץ`): `11` OT, `9` Torah/LEV (`7:21` + `8×` in ch. `11`).
- `H125` (`אֲדַמְדָּם`): `6` OT/Torah/LEV (`5×` in ch. `13` + `14:37`).
- `H2416` (`חַי`): `12×` in ch. `14` (and `5×` in ch. `13`).
- `H1004` (`בַּיִת`): `31×` in ch. `14` (`14:34–55`).
- `H3526` (`כָּבַס`) Hothpaal: `2×` OT (`13:55, 56`); `LEV 15` = `11×` `כָּבַס`, `12×` `רָחַץ`, `2×` `שָׁטַף` (`15:11–12`).
- `H4817` (`מֶרְכָּב`): `3` OT (`LEV 15:9; 1KI 5:6; SNG 3:10`).
- `H1512` (`גָּחוֹן`): `2` OT/Torah (`GEN 3:14; LEV 11:42`).
- `H2221` (`זֵרוּעַ`): `2` OT (`LEV 11:37; ISA 61:11`).
- `H8464` (`תַּחְמָס`) & `H7828` (`שַׁחַף`): `2` OT/Torah each (`LEV 11:16; DEU 14:15`).
- OT Hapaxes verified `OT=1`: `H933` (`בֹּהַק`), `H1371` (`גִּבֵּחַ`), `H6356` (`פְּחֶתֶת`), `H8258` (`שְׁקַעֲרוּרֹת`), `H3600` (`כִּיר`), `H5556` (`סָלְעָם`), `H2728` (`חַרְגֹּל`), `H2467` (`חֹלֶד`), `H604` (`אֲנָקָה`), `H3911` (`לְטָאָה`), `H2546` (`חֹמֶט`), `H7325` (`רוּר`), `H7556` (`רָקַק`).

### 3.6 Final Automated Gate (`export_bible.audit_ot_chapter`)
```text
LEV 09: errors=0, warnings=0, verses=24, auditor_model=''
LEV 10: errors=0, warnings=0, verses=20, auditor_model=''
LEV 11: errors=0, warnings=0, verses=47, auditor_model=''
LEV 12: errors=0, warnings=0, verses=8,  auditor_model=''
LEV 13: errors=0, warnings=0, verses=59, auditor_model=''
LEV 14: errors=0, warnings=0, verses=57, auditor_model=''
LEV 15: errors=0, warnings=0, verses=33, auditor_model=''
TOTAL:  errors=0, warnings=0
```

> **Note:** No chapters outside `LEV 9–15`, nor `GEN`, `EXO`, `NUM`, `DEU`, or NT files, nor `glossary_pentateuch.json`, were modified. **Ready for Pass 2B / Pass 3.**
