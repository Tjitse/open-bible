# Wave E1 Pass 2A — Philological & Text-Critical Fidelity Audit (`EXO 9–15`)

> **Corpus:** Open Bible Clean-Room Old Testament Wave E1 — **Exodus 9–15** (`7` chapters, `205` verses)  
> **Governance:** `CHARTER.md` v2.0 (§5 OT Governance) | `data/ot/glossary_pentateuch.json` (146 locked entries) | `data/ot/EXO/brief_01_15.md` *(with §6.6 Swete LXX hardness-verb slip overridden to live-verified `σκληρύνω 14×, βαρύνω 5×, κατισχύω 1×`)*  
> **Base Text & Witnesses Cross-Checked:** Live WLC/OSHB (`data/ot/` — all 39 OT books, 299,551 tagged tokens), Swete LXX (`B`, `data/ot/EXO/ch_09.json`–`ch_15.json`), Samaritan Pentateuch (`SP`), verified Qumran DSS bounds (`4Q1`, `4Q11`, `4Q13`, `4Q14`, `4Q15`, `4Q16`, `4Q22`, `4Q365`).  
> **Gate Status:** **`0 errors, 0 warnings`** (`export_bible.audit_ot_chapter`, post-edit). **`auditor_model`** left empty (`""`) pending Pass 3.

---

## 1. Executive Summary & Edit Totals

Across all **205 verses** (`615` tier strings + `205` `exegetical_note` entries), the Pass 1 draft of **Exodus 9–15** demonstrated exceptionally strong philological accuracy, divine-name parity, poetic stichometry, glossary discipline, Swete LXX transcription, and token-index precision (`0` token-index mismatches across all `Token N` / `idx=N` citations).

Live WLC verification across all 39 OT books uncovered **7 genuine surgical defects** — **all strictly inside `exegetical_note` apparatus fields** (`0` defects requiring edits in `analytical`, `literary`, or `dynamic` main text):

| Chapter | Verses | `analytical` Edits | `literary` Edits | `dynamic` Edits | `exegetical_note` Edits | Total Edits | Gate (`audit_ot_chapter`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 9`** | 35 | 0 | 0 | 0 | 0 | **0** | `0 errors, 0 warnings` |
| **`EXO 10`** | 29 | 0 | 0 | 0 | 0 | **0** | `0 errors, 0 warnings` |
| **`EXO 11`** | 10 | 0 | 0 | 0 | 0 | **0** | `0 errors, 0 warnings` |
| **`EXO 12`** | 51 | 0 | 0 | 0 | **1** (`12:8`) | **1** | `0 errors, 0 warnings` |
| **`EXO 13`** | 22 | 0 | 0 | 0 | **1** (`13:3`) | **1** | `0 errors, 0 warnings` |
| **`EXO 14`** | 31 | 0 | 0 | 0 | **1** (`14:30`) | **1** | `0 errors, 0 warnings` |
| **`EXO 15`** | 27 | 0 | 0 | 0 | **4** (`15:11, 17, 20, 22`) | **4** | `0 errors, 0 warnings` |
| **TOTAL** | **205** | **0** | **0** | **0** | **7** | **7** | **`0 errors, 0 warnings`** |

---

## 2. Divine-Name Parity & Poetry Lock Verification

### 2.1 Divine Names (`H3068`, `H3050`, `H136`)

| Chapter | Verses | `H3068` (WLC) | `OAV` (`YHWH`) | `OLV` (`Yahweh`) | `ODV` (`Yahweh`) | `H3050` (`Yah`) | `H136` (`Lord`) | `LORD`/`Jehovah` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 9`** | 35 | **24** | 24 | 24 | 24 | 0 | 0 | 0 |
| **`EXO 10`** | 29 | **21** | 21 | 21 | 21 | 0 | 0 | 0 |
| **`EXO 11`** | 10 | **6** | 6 | 6 | 6 | 0 | 0 | 0 |
| **`EXO 12`** | 51 | **19** | 19 | 19 | 19 | 0 | 0 | 0 |
| **`EXO 13`** | 22 | **15** | 15 | 15 | 15 | 0 | 0 | 0 |
| **`EXO 14`** | 31 | **17** | 17 | 17 | 17 | 0 | 0 | 0 |
| **`EXO 15`** | 27 | **16** | 16 | 16 | 16 | **1** (`15:2`) | **1** (`15:17`) | 0 |
| **TOTAL** | **205** | **118** | **118** | **118** | **118** | **1** | **1** | **0** |

- **`15:2` `H3050` (`יָהּ`):** Locked strictly as **`Yah`** in `OAV`, `OLV`, and `ODV` (`0× H3068` in this verse). Verified live WLC counts: `50×` OT, `2×` Torah (`Exod 15:2; 17:16`).
- **`15:17` `H136` (`אֲדֹנָי`):** Locked strictly as **`Lord`** in `OAV`, `OLV`, and `ODV`, paired cleanly with `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`) in colon 2.
- **Per-verse parity:** `100%` exact (`H3068 == OAV == OLV == ODV`) on every single one of the 205 verses.

### 2.2 Poetry Lock (`is_poetry`) & Cross-Tier Cola Parity

- **`is_poetry: true`:** Strictly **`15:1–18`** (18 verses) and **`15:21`** (1 verse) = **19 verses**.
- **Line counts:** Exact cross-tier parity **`53 / 53 / 53`** (`OAV` / `OLV` / `ODV`), every poetic verse `>= 2` lines, matching the locked blueprint in `brief_01_15.md` §6.9C.
- **`is_poetry: false`:** Strictly all other **186 verses** (`ch. 9–14` + `15:19–20, 22–27`), zero stray newlines.

---

## 3. Core Cruces, Glossary Locks & Hardness Matrix Verification

| Check Item | Status | Verification Summary |
| :--- | :---: | :--- |
| **`9:16` `H3581` `כֹּחִי` + Rom 9:17** | PASS | Rendered **`my power`** across all 3 tiers (overriding OSHB homograph `chameleon`); note accurately documents `עָמַד`, Swete LXX `διετηρήθης` / `ἰσχύν μου`, and Paul’s citation in **Rom 9:17** (`ἐξήγειρά σε`, `δύναμίν μου`). |
| **3-Root Hardness Matrix (`EXO 4–14`)** | PASS | Verified all 20 clauses against live Swete LXX: **`σκληρύνω 14×, βαρύνω 5×, κατισχύω 1×`** (overriding `brief_01_15.md` §6.6’s `15×/4×` slip!). Both `13:15` and `14:17` `exegetical_note` fields already cite the verified `14× / 5× / 1×` counts. `חָזַק` (`9:12, 35; 10:20, 27; 11:10; 14:4, 8, 17`), `כָּבֵד`/`כָּבַד` (`9:7, 34; 10:1`), and `קָשָׁה` (`13:15`) are cleanly distinguished across all tiers, and `14:4, 17–18` (`וְאִכָּבְדָה` / `בְּהִכָּבְדִי`) explicitly link back to Pharaoh’s heavy heart. |
| **`10:19; 13:18; 15:4, 22` `יַם־סוּף`** | PASS | Synchronized across all 4 occurrences: `OAV` **`Sea of Reeds [Red Sea]`**, `OLV` **`Sea of Reeds`**, `ODV` **`Red Sea`**. |
| **`12–13` Passover / Unleavened Bread Locks** | PASS | `H6453`/`H6452` (`Passover` / `pass over`), `H4682` (`unleavened bread`), `H7603` `שְׂאֹר` (`leaven / yeast starter`) vs. `H2557` `חָמֵץ` (`leavened bread / anything leavened`), `H2282`/`H2287` (`pilgrim-festival` / `festival` / `celebrate`), `H4150` (`appointed time`), `H5712` (`congregation`), `H6951` (`assembly`), `H8549` (`unblemished`), `H1616` (`sojourner`), `H8451` (`instruction / law`), `H5592a` (`basin` at `12:22`, noting LXX `παρὰ τὴν θύραν`), `H4995` (`raw` at `12:9`). |
| **`12:40–41` 430y / 435y Crux** | PASS | Main tiers faithfully render MT **`430 years` in Egypt**. Note accurately presents all four witness traditions: (1) MT, (2) **`4QExodᶜ` (`4Q14`)** confirming Egypt alone (`בארץ מצרים`), (3) SP & LXX `A` (`430y` in Canaan + Egypt; Gal 3:17), and (4) **Swete LXX (`B`) `435 years`** in both `12:40` and `12:41` (`νυκτός` added in `12:41`). |
| **`13:5, 11` `Sp2fs` Pausal Mis-Tags** | PASS | Both `13:5` (`idx=16 לָךְ`) and `13:11` (`idx=13 לָךְ`) translated as masculine singular *you* and accurately explained in `exegetical_note`. |
| **`14:7` `H7991` & `14:14, 25` `H3898`** | PASS | `14:7` (`15:4`) rendered **`chariot-officers` / `officers`** (overriding `sistrum`). `14:14, 25` rendered **`fight`** (overriding `use as food; eat`). `14:25` accurately cites Swete LXX `συνέδησεν τοὺς ἄξονας` and SP `ויאסר`. |
| **`15:1, 21` `H7411` & Mood Contrast** | PASS | Both rendered **`hurled`** (overriding `beguile`). `15:1` preserves 1cs cohortative (`I will sing`) vs. `15:21` 2mp imperative (`Sing!`), noting Swete LXX harmonization (`ᾌσωμεν`) and `4Q365`’s expanded Song of Miriam. |
| **`15:13` `H1350` & `H2617`** | PASS | Rendered **`redeemed`** (overriding `redemption`) and **`steadfast love` / `unfailing love`** (overriding `shame`). |
| **Qumran DSS Bounds** | PASS | Zero erroneous citations of lacunose scrolls (`4Q22` explicitly flagged lacunose at `12:39–13:2` [including `12:40`] and `15:1–22`; `4Q14` explicitly flagged lacunose at `15:1–8, 10, 22–27`; `4Q11` flagged lacunose at `12:40` and all of `ch. 15`; `4Q13` flagged lacunose after `5:14`). |
| **Swete LXX Quote Accuracy** | PASS | All quoted Greek readings in `EXO 9–15` checked verbatim against live `data/ot/EXO/ch_09..15.json` (`0` misquotes; `13:15` and `14:23` flags were accurate references to omitted `Κύριος` and v. 9 `ἱππεῖς`). |
| **OSHB Homograph Leakage & Clean-Room Hygiene** | PASS | `0` leaked OSHB homograph glosses (`11:6` and `12:30` `ODV` `"loud wail of grief"` are natural English for `צְעָקָה גְדֹלָה`, unrelated to `H1826b`). `0` straight ASCII quotes, `0` markdown italics/asterisks/underscores, `0` single `[...]` in `OLV`/`ODV`, `0` `shall` or contractions in `ODV`, `100%` chapter-level balanced curly quotes (`“ ”`). |

---

## 4. Itemized Surgical Edits Applied

All 7 edits were applied surgically to `exegetical_note` fields only, verified against live WLC token data (`data/ot/`):

| # | Ref | Field | Defect Category | Before | After | Live WLC Verification |
| :-: | :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **`EXO 12:8`** | `exegetical_note` | Factual occurrence error | `מַצּוֹת (H4682, ‘unleavened bread,’ first occurrence in Scripture)` | `מַצּוֹת (H4682, ‘unleavened bread,’ first occurrence in Exodus; 2nd in the Torah/OT after Gen 19:3)` | `H4682` occurs **53× OT / 39× Torah / 16× EXO**, FIRST at **`GEN 19:3`** (`וּמַצּוֹת`). |
| 2 | **`EXO 13:3`** | `exegetical_note` | Ambiguous count scope | `Rare phrase בְּחֹזֶק יָד (‘by strength of hand,’ חֹזֶק H2392) occurs ONLY 3× in the OT (13:3, 14, 16; contrast יָד חֲזָקָה in v. 9).` | `Rare phrase בְּחֹזֶק יָד (‘by strength of hand’) occurs ONLY 3× in the OT (13:3, 14, 16; noun חֹזֶק H2392 occurs 5× OT total, with Amos 6:13 and Hag 2:22; contrast יָד חֲזָקָה in v. 9).` | Exact phrase `בְּחֹזֶק יָד` = `3×` OT (`Exod 13:3, 14, 16`); noun `H2392` `חֹזֶק` = **`5×` OT** (`+ Amos 6:13; Hag 2:22`). |
| 3 | **`EXO 14:30`** | `exegetical_note` | Factual occurrence error | `Hiphil וַיּוֹשַׁע (יָשַׁע H3467, ‘saved / delivered,’ Swete LXX ἐρρύσατο—its FIRST occurrence in Exodus and verbal cognate of locked יְשׁוּעָה in v. 13 and 15:2!)` | `Hiphil וַיּוֹשַׁע (יָשַׁע H3467, ‘saved / delivered,’ Swete LXX ἐρρύσατο—its second occurrence in Exodus after 2:17, first with Yahweh as subject, and verbal cognate of locked יְשׁוּעָה in v. 13 and 15:2!)` | `H3467` (`יָשַׁע`) FIRST occurs in Exodus at **`EXO 2:17`** (`וַיּוֹשִׁעָן`, `HC/Vhw3ms/Sp3fp`). |
| 4 | **`EXO 15:11`** | `exegetical_note` | Versification standardization | `echoed in Ps 77:14–15; 89:7–9; and Rev 15:3–4` | `echoed in Ps 77:14–15 [Eng. 77:13–14]; 89:7–9 [Eng. 89:6–8]; and Rev 15:3–4` | Matches MT Psalm versification (`PSA 77:14–15; 89:7–9`) & apparatus standard (`12:22`, `15:22`). |
| 5 | **`EXO 15:17`** | `exegetical_note` | Versification standardization | `Ps 80:9` | `Ps 80:9 [Eng. 80:8]` | Matches MT `PSA 80:9` (`גֶּפֶן מִמִּצְרַיִם ... וַתִּטָּעֶהָ`). |
| 6 | **`EXO 15:20`** | `exegetical_note` | Versification standardization | `Ps 68:26` | `Ps 68:26 [Eng. 68:25]` | Matches MT `PSA 68:26` (`עֲלָמוֹת תּוֹפֵפוֹת`). |
| 7 | **`EXO 15:22`** | `exegetical_note` | Cross-reference completeness | `matching Swete LXX θαλάσσης ἐρυθρᾶς and Exod 10:19; 15:4; 23:31` | `matching Swete LXX θαλάσσης ἐρυθρᾶς and Exod 10:19; 13:18; 15:4; 23:31` | Adds missing `13:18` to complete the `יַם־סוּף` cross-reference list. |

---

## 5. Additional Live WLC Counts Spot-Checked & Confirmed

All remaining frequency, hapax, and first-occurrence claims cited inside `EXO 9–15` `exegetical_note` fields matched live WLC data (`data/ot/`):

- `9:3` `הוֹיָה` (`H1961` `HVqrfsa`): **`1×` OT** (sole Qal active fem. sg. ptc. of `הָיָה`).
- `9:30` `יְהוָה אֱלֹהִים`: **`1×` EXO** (all other 38 `YHWH + Elohim` pairs in EXO use construct/suffixed `אֱלֹהֵי/־נוּ/־כֶם/־ךָ/־יו/־הֶם`).
- `9:31` `H1392` `גִּבְעֹל`: **`1×` OT**; `9:32` `H648` `אָפִיל`: **`1×` OT**.
- `10:1` `H3513` `כָּבַד` with Yahweh subject in hardness motif: **`1×` EXO** (`10:1`).
- `10:23` `H216` `אוֹר`: **`1×` EXO** (`121×` OT, `7×` Torah).
- `12:4` `H3699` `כָּסַס`: **`1×` OT**; `12:9` `H4995` `נָא` (*raw*): **`1×` OT**.
- `12:11` `H6453` `פֶּסַח`: **`49×` OT / `22×` Torah / `6×` EXO**, first at `12:11`.
- `12:16` `H4744` `מִקְרָא`: **`23×` OT / `20×` Torah / `2×` EXO**, first at `12:16`.
- `12:19` `H249` `אֶזְרָח`: **`17×` OT / `14×` Torah / `3×` EXO**, first at `12:19`.
- `12:42` `H8107` `שִׁמֻּרִים`: **`2×` OT**, both in `12:42`.
- `12:49` `H8451` `תּוֹרָה`: **`219×` OT / `56×` Torah / `7×` EXO**, 2nd Torah after `Gen 26:5`.
- `13:2` `H6942` `קָדַשׁ`: **`173×` OT / `75×` Torah / `28×` EXO**, first in EXO (`Gen 2:3` first OT); `H6363` `פֶּטֶר`: **`12×` OT / `11×` Torah / `8×` EXO**, first at `13:2`.
- `13:12` `H7698` `שֶׁגֶר`: **`5×` OT** (`Exod 13:12; Deut 7:13; 28:4, 18, 51`).
- `13:16` `H2903` `טוֹטָפֹת`: **`3×` OT** (`Exod 13:16; Deut 6:8; 11:18`).
- `13:18` `H2571` `חֲמֻשִׁים`: **`4×` OT** (`Exod 13:18; Josh 1:14; 4:12; Judg 7:11`).
- `14:3` `H943` `בּוּךְ`: **`3×` OT** (`Exod 14:3; Esth 3:15; Joel 1:18`).
- `14:25` `H3517` `כְּבֵדֻת`: **`1×` OT**.
- `15:2` `H3050` `יָהּ`: **`50×` OT / `2×` Torah / `2×` EXO**; `H5115` `נָוָה`: **`2×` OT** (sole Hiphil at `15:2`, Qal at `Hab 2:5`).
- `15:5` archaic `-מוֹ/-מוּ` 3mp suffixes in `EXO 15`: **`9×`** (`vv. 5, 7, 9 bis, 10, 12, 15, 17 bis`).
- `15:8` `H6192` `עָרַם`: **`1×` OT**; `15:10` `H5398` `נָשַׁף`: **`2×` OT** (`Exod 15:10; Isa 40:24`); `H6749` `צָלַל III`: **`1×` OT**.
- `15:17` `H4720` `מִקְדָּשׁ`: **`74×` OT / `16×` Torah / `2×` EXO** (`15:17; 25:8`), first in OT at `15:17`.

---

## 6. Post-Edit Automated Gate Verification

`export_bible.audit_ot_chapter('EXO', ch, src, tr)` executed across all 7 chapters after applying the 7 surgical edits:

```text
EXO 09: errors=0 warnings=0 auditor_model=''
EXO 10: errors=0 warnings=0 auditor_model=''
EXO 11: errors=0 warnings=0 auditor_model=''
EXO 12: errors=0 warnings=0 auditor_model=''
EXO 13: errors=0 warnings=0 auditor_model=''
EXO 14: errors=0 warnings=0 auditor_model=''
EXO 15: errors=0 warnings=0 auditor_model=''
TOTAL: 0 errors, 0 warnings
```

No other chapters (`EXO 1–8`, `16–40`) or NT files were modified. Ready for Pass 2B / Pass 3.
