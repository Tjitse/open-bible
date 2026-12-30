# Wave 2 Pass 2A — Lexical, Grammatical & Text-Critical Fidelity Audit: Genesis 19–25 (`GEN 19–25`)

- **Corpus Audited:** `json/ot/GEN/ch_19.json` – `ch_25.json` (7 chapters, **19 pericopes**, **235 verses**: `38 + 18 + 34 + 24 + 20 + 67 + 34`)
- **Primary Source Base:** Westminster Leningrad Codex (WLC) / Open Scriptures Hebrew Bible (`data/ot/GEN/ch_19.json` – `ch_25.json`)
- **Secondary Witnesses Verified:** Henry Barclay Swete Septuagint (`LXX`, Codex Alexandrinus base in `data/ot/GEN/ch_19.json` – `ch_25.json`), Samaritan Pentateuch (`SP`), and verified Qumran Dead Sea Scrolls (`2QGen` / `2Q1`, `1QGen` / `1Q1`, and `4QGen-Exodᵃ` / `4Q1`, plus clearly distinguished non-biblical texts `4Q225`, `4Q252`, and `4Q364`)
- **Governance:** `CHARTER.md` v2.0 (Section 5: Old Testament Governance), `data/ot/glossary_pentateuch.json` (83 locked entries), and `data/ot/GEN/brief_12_25.md`
- **Final Automated Audit Status:** **`PASS` — 7/7 chapters, `0 errors, 0 warnings`** via `pipeline/export_bible.py:audit_ot_chapter`
- **Surgical Edits Applied:** **3 targeted replacements** across 2 files (`ch_23.json`: 2 `exegetical_note` Swete LXX precision fixes; `ch_24.json`: 1 `exegetical_note` Swete LXX exact-article fix)

---

## 1. Executive Summary

Genesis 19–25 demonstrates extraordinary lexical, morphological, text-critical, and cross-testament fidelity across all 235 verses and 3 tiers (`OAV`, `OLV`, `ODV`). Every hard Charter gate passed on first check:
- **Divine Name (`H3068`):** **39/39** exact (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, **0** all-caps `LORD`; `H3069`: `0×`).
- **Divine & Human Titles (`H136` / `H113`):** **2/2** `H136` (`19:18; 20:4`) locked as *Lord*; **28/28** `H113` (`19:2` *my lords*, `23:6, 11, 15; 24:9–65`) rendered *lord / lords / master*.
- **OSHB Homograph & Stem Overrides:** **100%** cleanly overridden across all tiers (including `21:20` `רֹבֶה`, `23:6` `נְשִׂיא`, `24:11` sole Hiphil `וַיַּבְרֵךְ`, `25:16` `נְשִׂיאִם`, and all 19 `H5869` *eye/spring* tokens).
- **OSHB Morphological Mis-Tags:** All **6/6** pausal 2ms `Sp2fs` mis-tags (`20:7, 9; 23:11` bis; `24:40, 41`), plus **`24:17`** (`מִכַּדֵּךְ` `Sp3fs` → 2fs), **`24:23`** (`אָבִיךְ` `Sp3fs` → 2fs), **`24:55`** (`תֵּלֵךְ` `Vqi2ms` → 3fs), and **`23:1; 25:7; 25:17`** (`שְׁנֵי` `HAcmdc` → plural construct of `שָׁנָה`) accurately corrected and flagged.
- **K/Q, *Punctum*, *Toledot* & Poetic Lineation:** `24:33` & `25:23` follow *Qere* with *Ketiv* documented; `19:33` *punctum extraordinarium* documented; `25:12, 19` *toledot* harmonized with `GEN 2:4`; `is_poetry: true` with `\n` cola breaks strictly on **`24:60` and `25:23`** (2 verses; 233 remaining verses `is_poetry: false`).
- **Verified Qumran DSS Bounds:** Zero fabricated or lacunose scroll citations; `20, 21, 25` explicitly confirm zero extant biblical Qumran scrolls.
- **Formatting & Clean-Room Gates:** `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `100%` balanced curly quotes (verse-level notes and chapter-level multi-verse discourse nesting), `0` stray markdown asterisks in `exegetical_note`, `0` `shall` in `ODV`.

Only **three minor Swete LXX citation-precision fixes** inside `exegetical_note` required surgical editing (`23:15`, `23:16`, `24:27`; see §7).

---

## 2. Divine Name & Title Audit (`H3068` = `39×` Exact)

| Chapter | Verses | WLC `H3068` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | `H136` | `H113` | `H430` | `H410` | All-Caps `LORD` | Exact `H3068` Verses |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`GEN 19`** | 38 | **7** | 7 | 7 | 7 | 1 | 1 | 2 | 0 | 0 | `19:13` (2×), `14, 16, 24` (2×), `27` |
| **`GEN 20`** | 18 | **1** | 1 | 1 | 1 | 1 | 0 | 6 | 0 | 0 | `20:18` |
| **`GEN 21`** | 34 | **3** | 3 | 3 | 3 | 0 | 0 | 11 | 1 | 0 | `21:1` (2×), `33` |
| **`GEN 22`** | 24 | **5** | 5 | 5 | 5 | 0 | 0 | 5 | 0 | 0 | `22:11, 14` (2×), `15, 16` |
| **`GEN 23`** | 20 | **0** | 0 | 0 | 0 | 0 | 3 | 1 | 0 | 0 | *(none)* |
| **`GEN 24`** | 67 | **19** | 19 | 19 | 19 | 0 | 24 | 7 | 0 | 0 | `24:1, 3, 7, 12, 21, 26, 27` (2×), `31, 35, 40, 42, 44, 48` (2×), `50, 51, 52, 56` |
| **`GEN 25`** | 34 | **4** | 4 | 4 | 4 | 0 | 0 | 1 | 0 | 0 | `25:21` (2×), `22, 23` |
| **TOTAL** | **235** | **39** | **39** | **39** | **39** | **2** | **28** | **33** | **1** | **0** | **`H3069`: `0×` in `GEN 19–25`** |

- **`H136` (`אֲדֹנָי`) Locked:** `19:18` (*Lord* / *my Lord* / *Lord*) and `20:4` (*Lord* across all 3 tiers). **PASS.**
- **`H113` (`אָדוֹן`) Secular Uses:** `19:2` (`אֲדֹנַי`, patach → *my lords* across all 3 tiers); `23:6, 11, 15` (*my lord*); `24:9–65` (24× *my master*). **PASS.**
- **Compound `H410` Title:** `21:33` `יְהוָה אֵל עוֹלָם` (*YHWH, God of eternity [El Olam]* / *Yahweh, the Everlasting God*). **PASS.**
- **In-Note Ordinal Audit:** Every `#X of Y` claim inside `exegetical_note` (`H3068` in chs. 21, 22, 24; `H430` in chs. 20, 21; `H5930` in ch. 22) matches WLC token counts verbatim. **PASS.**

---

## 3. NT Echoes, K/Q Pairs, *Punctum Extraordinarium*, *Toledot* & Poetry

### 3.1 Cross-NT Harmonization Check (vs. Project NT JSON `OLV`)
| OT Ref | NT Parallel(s) | OT `OLV` Rendering | NT `OLV` Rendering | Status |
| :--- | :--- | :--- | :--- | :---: |
| **`19:26`** | `LUK 17:32` | *But Lot’s wife behind him looked back, and she became a pillar of salt.* | *Remember Lot’s wife.* | **PASS** |
| **`21:10`** | `GAL 4:30` | *“Drive out this slave woman and her son, for the son of this slave woman shall not share the inheritance with my son, with Isaac!”* | *‘Drive out the slave woman and her son, for the son of the slave woman shall never share the inheritance with the son of the free woman.’* | **PASS** |
| **`21:12`** | `ROM 9:7; HEB 11:18` | *for through Isaac shall your offspring be named.* | *‘Through Isaac shall your offspring be named.’* | **PASS** |
| **`22:2`** | `HEB 11:17` | *your one-and-only son whom you love—Isaac* | *his one-and-only son* | **PASS** |
| **`22:14`** | *(Akedah crux)* | *“Yahweh Will Provide”; … “On the mount of Yahweh it shall be provided.”* | *(Qal→Niphal pun + `4Q1` variant noted)* | **PASS** |
| **`22:16–18`** | `HEB 6:13–14; 11:12; ROM 8:32; ACT 3:25` | *“By myself I have sworn,” declares Yahweh … surely I will richly bless you and greatly multiply your offspring, like the stars of heaven and like the sand along the seashore …* | *‘Surely I will richly bless you and greatly multiply you.’* / *‘as many as the stars of heaven in multitude, and as countless as the grains of sand along the seashore.’* | **PASS** |
| **`25:23`** | `ROM 9:12` | *and the older shall serve the younger.* | *‘The older shall serve the younger.’* | **PASS** |
| **`25:31–34`** | `HEB 12:16` | *birthright* (4×); *In this way Esau despised his birthright.* | *bartered away his own birthright.* | **PASS** |

### 3.2 Masoretic *Ketiv/Qere*, *Punctum Extraordinarium* & *Toledot*
- **`24:33` *Ketiv/Qere* (`ויישם` / `וַיּוּשַׂם`):** All 3 tiers follow passive *Qere* (*[food] was set before him*); `exegetical_note` documents rare Qal internal passive *Ketiv* (`ויישם`, cf. `50:26`) and active Swete LXX `καὶ παρέθηκεν αὐτοῖς ἄρτους φαγεῖν` + plural `εἶπαν`. **PASS.**
- **`25:23` *Ketiv/Qere* (`גיים` / `גוֹיִם`):** All 3 tiers follow standard *Qere* (*Two nations*); `exegetical_note` documents archaic *Ketiv* `גיים` (cf. Ps 123:4). **PASS.**
- **`19:33` *Punctum Extraordinarium* (`וּבְקׄוּמָהּ`):** Explicitly documented in `exegetical_note` alongside rabbinic commentary (*Gen. Rab.* 51.8; *b. Nazir* 23a; *Sifre Num.* §69) and OSHB `Leb Qamay` override on `H6965`. **PASS.**
- **`25:12, 19` *Toledot* Headings (`H8435`) vs. `GEN 2:4`:**
  - `2:4` Anchor: `OAV` *These [are] the generations [account] of…* | `OLV` *These are the generations of…* | `ODV` *This is the account of…*
  - `25:12`: `OAV` *And these [are the] generations of Ishmael son of Abraham…* | `OLV` *Now these are the generations of Ishmael, Abraham’s son…* | `ODV` *This is the account of the family line of Abraham’s son Ishmael…* (**PASS**)
  - `25:19`: `OAV` *And these [are the] generations of Isaac son of Abraham…* | `OLV` *Now these are the generations of Isaac, Abraham’s son…* | `ODV` *This is the account of the family line of Abraham’s son Isaac…* (**PASS**)

### 3.3 Poetic Lineation Lock (`is_poetry: true` — Strictly 2 Verses)
- **`GEN 24:60`:** `is_poetry: true`, explicit `\n` cola breaks in `OAV`, `OLV`, and `ODV` (prose intro + 2 balanced cola echoing `22:17`). **PASS.**
- **`GEN 25:23`:** `is_poetry: true`, explicit `\n` cola breaks in `OAV`, `OLV`, and `ODV` (prose intro + 4 balanced parallel cola forming 2 bicola). **PASS.**
- All remaining **233 verses** of `GEN 19–25`: `is_poetry: false`, `0` embedded `\n`. **PASS.**

---

## 4. Homographs, Pausal Overrides, Feminine Checks & Glossary Locks

### 4.1 Pausal 2ms `Sp2fs` Mis-Tags (6/6 Overridden) & Feminine / Morph Checks
| Ref | WLC Token | OSHB Tag | True Parse & Addressee | Audit Result |
| :--- | :--- | :--- | :--- | :---: |
| **`20:7`** | `לָךְ` (#21) | `HR/Sp2fs` | Pausal 2ms (*Abimelech*) | **PASS** — masc. sg. + noted |
| **`20:9`** | `לָךְ` (#11) | `HR/Sp2fs` | Pausal 2ms (*Abraham*) | **PASS** — masc. sg. + noted |
| **`23:11`** | `לָךְ` (#6), `לָּךְ` (#16) | `HR/Sp2fs` | Pausal 2ms (*Abraham*, bis) | **PASS** — masc. sg. + noted |
| **`24:40`** | `אִתָּךְ` (#9) | `HR/Sp2fs` | Pausal 2ms (*senior male servant*) | **PASS** — masc. sg. + noted |
| **`24:41`** | `לָךְ` (#11) | `HR/Sp2fs` | Pausal 2ms (*senior male servant*) | **PASS** — masc. sg. + noted |
| **`24:17`** | `מִכַּדֵּךְ` (#9) | `HR/Ncfsc/Sp3fs` | Genuine 2fs (*Rebekah’s jar*) | **PASS** — *your jar* + noted |
| **`24:23`** | `אָבִיךְ` (#10) | `HNcmsc/Sp3fs` | Genuine 2fs (*Rebekah’s father*) | **PASS** — *your father* + noted |
| **`24:55`** | `תֵּלֵךְ` (#11) | `HVqi2ms` | 3fs (*Rebekah — she may go*) | **PASS** — *she may go* + noted |
| **`23:1; 25:7, 17`** | `שְׁנֵי` | `HAcmdc` | Masc. pl. cstr. of `שָׁנָה` (*years*) | **PASS** — *years* + noted |

*(All 11 remaining `Sp2fs` tokens in `GEN 19–25`—`20:13, 16` [3×]; `21:17, 18`; `24:14, 43, 60`; `25:23` [2×]—are genuine feminine singular suffixes addressing Sarah, Hagar, or Rebekah.)*

### 4.2 Homographs, Rare Stems & Automated Gloss-Leak Scan
- **`21:20` `רֹבֶה קַשָּׁת` (`H7235b`):** Overrode *become many* → *a shooter, a bowman [an expert archer]* (`OAV`), *a skilled bowman* (`OLV`), *a master archer* (`ODV`). **PASS.**
- **`23:6` `נְשִׂיא אֱלֹהִים` (`H5387a`):** Overrode *rising mist; vapour* → *a chieftain [prince] of God* (`OAV`), *a prince of God* (`OLV`), *a mighty prince* (`ODV`). **PASS.**
- **`24:11` `וַיַּבְרֵךְ` (sole Hiphil of `H1288`):** Rendered concrete *made the camels kneel* across all 3 tiers and noted as the sole Hiphil of `בָּרַךְ` in the OT (vs. 6 Piel/passive *bless* tokens in ch. 24). **PASS.**
- **`25:16` `נְשִׂיאִם` (`H5387a`):** Overrode *rising mist; vapour* → *twelve chieftains [princes]* (`OAV`), *twelve princes* (`OLV`), *twelve tribal chiefs* (`ODV`). **PASS.**
- **`H5869` (`עַיִן` *eye* vs. *spring*):** All **12** dual/construct tokens (`19:8, 14, 19; 20:15, 16; 21:11, 12, 19; 22:4, 13; 23:11, 18; 24:63, 64` — 14 verses) rendered *eye(s)*; all **7** singular tokens (`24:13, 16, 29, 30, 42, 43, 45`) rendered *spring*. **PASS.**
- **Programmatic Bad-Gloss Leak Scan (20 high-risk Strong’s traps across all 235 verses × 3 tiers):** **0 leaks detected.**
- **Glossary Locks (`H1285, H2617, H6662, H2580, H5930, H1616, H8453, H7621, H5387, H1062, H410, H5030, H1288`):** All locked cleanly (`ODV` uses natural dynamic *Praise be to / praised* for God-directed Piel `H1288` in `24:27, 48`, while `OAV`/`OLV` retain *Blessed be / blessed*). **PASS.**

---

## 5. Verified Dead Sea Scrolls Bounds & Swete LXX Verification

### 5.1 Qumran Scroll Citations (`GEN 19–25`)
| Scroll Siglum | Official ID | Extant Bounds Cited | Chapters | Audit Result |
| :--- | :--- | :--- | :---: | :---: |
| **`2QGen`** | `2Q1` | `19:27–28` (DJD III, pp. 48–49) | `GEN 19` | **PASS** — proto-MT alignment |
| **`1QGen`** | `1Q1` | `22:13–15; 23:17–19; 24:22–24` (DJD I) | `GEN 22, 23, 24` | **PASS** — lacuna cautions respected at `22:13–14` |
| **`4QGen-Exodᵃ`** | `4Q1` | `22:14` `אלהים יראה` (DJD XII, frg. 1) | `GEN 22` | **PASS** — variant cited accurately (`22:8` cross-ref, `22:14` primary) |
| **`4Q225`, `4Q252`, `4Q364`** | *(non-biblical)* | `22:1, 9` (`4Q225`), `22:10` (`4Q252`), `25:18` (`4Q364`) | `GEN 22, 25` | **PASS** — explicitly labeled non-biblical reception texts |
| **Lacunose Chapters** | — | Zero biblical Qumran scrolls survive | `GEN 20, 21, 25` | **PASS** — explicitly affirmed at `20:1; 21:1; 25:18` |

### 5.2 Swete LXX Greek Quote Verification
All Greek quotes across all 235 `exegetical_note` fields were programmatically extracted and compared against `data/ot/GEN/ch_{19..25}.json` `lxx_text`. Every non-exact substring fell into one of three categories:
- **Legitimate NT / Cross-Verse Citations (7):** `21:9` (`ἐδίωκεν`, Gal 4:29), `22:1` (`πειραζόμενος`, Heb 11:17), `22:2` (`τὸν μονογενῆ`, Heb 11:17), `22:5` (`παῖδας`, lexical lemma of `παισίν`), `22:12` (`τοῦ ἰδίου Υἱοῦ οὐκ ἐφείσατο`, Rom 8:32), `23:13` (`θάψω`, Greek retroversion note), `23:15` (`δίδραχμα`, lemma of `διδράχμων`), `23:17` (`ἐκυρώθη`, verified verbatim in `23:20`).
- **Source-Verified Minor Precision Fixes Applied (2):** `23:16` (`ἐμπόροις` → exact Codex A `ἐνπόροις [= ἐμπόροις]`) and `24:27` (`δικαιοσύνην καὶ ἀλήθειαν` → exact `τὴν δικαιοσύνην καὶ τὴν ἀλήθειαν`).
- **No fabricated or misattributed Greek quotes anywhere in `GEN 19–25`.**

---

## 6. Hard Formatting & Clean-Room Gates

- **Single `[...]` inside `OLV`/`ODV`:** `0` across all 235 verses. **PASS.**
- **Straight ASCII quotes (`'` / `"`):** `0` across all verse tiers, pericopes, and `exegetical_note` fields. **PASS.**
- **Curly quote balance (`‘ ’` / `“ ”`):** `100%` balanced across all chapters (multi-verse speech spans close properly with zero negative or unclosed depth at chapter end) and all `exegetical_note` fields. **PASS.**
- **Stray markdown asterisks (`*` / `**`) in `exegetical_note`:** `0`. **PASS.**
- **`shall` in `ODV`:** `0`. **PASS.**
- **Duplicate words / double spaces:** `0`. **PASS.**
- **Pericope alignment vs. `brief_12_25.md`:** **19/19** exact IDs, verse bounds, and titles (`GEN-19-P1` through `GEN-25-P3`). **PASS.**

---

## 7. Itemized Log of Surgical Edits Applied

1. **`json/ot/GEN/ch_23.json` — `GEN 23:15` (`exegetical_note`):**
   - *Before:* `Note Swete LXX replaces שְׁמָעֵנִי (‘hear me’) with Οὐχί, κύριε, ἀκήκοα γάρ (‘No, my lord, for I have heard’),`
   - *After:* `Note Swete LXX renders אֲדֹנִי שְׁמָעֵנִי (‘my lord, hear me’) as Οὐχί, κύριε, ἀκήκοα γάρ (‘No, my lord, for I have heard’),`
   - *Rationale:* `κύριε` translates `אֲדֹנִי`, so quoting the full Hebrew pair `אֲדֹנִי שְׁמָעֵנִי` avoids implying `κύριε` replaced `שְׁמָעֵנִי`.

2. **`json/ot/GEN/ch_23.json` — `GEN 23:16` (`exegetical_note`):**
   - *Before:* `Swete LXX δοκίμου ἐμπόροις, ‘approved among merchants’)`
   - *After:* `Swete LXX δοκίμου ἐνπόροις [= ἐμπόροις], ‘approved among merchants’)`
   - *Rationale:* Matches exact Codex Alexandrinus unassimilated spelling `ἐνπόροις` in `data/ot/GEN/ch_23.json`.

3. **`json/ot/GEN/ch_24.json` — `GEN 24:27` (`exegetical_note`):**
   - *Before:* `Swete LXX renders δικαιοσύνην καὶ ἀλήθειαν, ‘righteousness and truth’).`
   - *After:* `Swete LXX renders τὴν δικαιοσύνην καὶ τὴν ἀλήθειαν, ‘righteousness and truth’).`
   - *Rationale:* Restores the exact repeated definite articles present in Swete LXX (`data/ot/GEN/ch_24.json`).

---

## 8. Final Verification (`pipeline/export_bible.py:audit_ot_chapter`)

```text
GEN 19: 0 errors, 0 warnings (38 verses)
GEN 20: 0 errors, 0 warnings (18 verses)
GEN 21: 0 errors, 0 warnings (34 verses)
GEN 22: 0 errors, 0 warnings (24 verses)
GEN 23: 0 errors, 0 warnings (20 verses)
GEN 24: 0 errors, 0 warnings (67 verses)
GEN 25: 0 errors, 0 warnings (34 verses)
TOTAL: 0 errors, 0 warnings
```
