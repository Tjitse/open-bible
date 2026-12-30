# Pass 2A Audit Report — Ezra (`EZR`) Chapters 4–6

> **Scope:** `EZR 4:1–6:22` (`63` prose verses, `1,125` WLC/OSHB tokens: `11` Hebrew verses `4:1–7; 6:19–22` and `52` Imperial Aramaic verses `4:8–6:18`).  
> **Governance:** `CHARTER.md` v2.0, `data/ot/EZR/brief_EZR.md`, `data/ot/glossary_historical.json`.  
> **Files Edited:** `translations/ot/EZR/ch_04.json`, `ch_05.json`, `ch_06.json` (`auditor_model` intentionally left `""` for Pass 3).

---

## 1. Automated Gate & Quantitative Verification

| Gate | Expected | Verified | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter` (`EZR 4, 5, 6`) | `([], [])` × 3 | `([], [])` on ch. 4, 5, 6 | **PASS** |
| Verses / WLC tokens | `63` / `1,125` | `63` (`24, 17, 22`) / `1,125` (`403, 329, 393`) | **PASS** |
| Imperial Aramaic verses (`tokens[].is_aramaic`) | `52` (`4:8–6:18`) | `52` (`4=17, 5=17, 6=18`), `0` mixed vv | **PASS** |
| `H3068` (`YHWH` in `OAV`; `Yahweh` in `OLV`/`ODV`; `0` `LORD`) | `4` (`2, 0, 2`) | `4` (`4:1, 3; 6:21, 22`) | **PASS** |
| `H430` (`אֱלֹהִים` Hebrew) | `7` (`4, 0, 3`) | `7` (`4=4, 5=0, 6=3`) | **PASS** |
| `H426` (`אֱלָהּ` Aramaic → *God* / *God of heaven*) | `27` (`1, 12, 14`) | `27` (`4=1, 5=12, 6=14`) | **PASS** |
| `H136` / `H3069` / `H3050` | `0` | `0` | **PASS** |
| Poetry / `\n` line breaks | `0` / `0` | `63/63` `is_poetry: false`, `0` `\n` | **PASS** |
| Swete `LXX-B` (`2 Esdras 4–6`, code `Ezr`) | `63/63` | `63/63` aligned; Greek quotes verified | **PASS** |
| Masoretic *Ketiv/Qere* (primary = *Qere*; notes cite both) | `12` vv / `17` pairs | `12/12` vv / `17/17` pairs | **PASS** |
| `4Q117` (`4QEzra`, *DJD XVI*) bounds | `4:2–6, 4:9–11, 5:17–6:5` | `14/14` mentions inside bounds; `0` outside | **PASS** |
| Public-note hygiene & typography | `0` leaks / `0` ASCII | `0` meta-words, `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV` | **PASS** |
| `auditor_model` stamped? | `""` (unstamped) | `""` across ch. 4, 5, 6 | **PASS** |

---

## 2. Locked Lexicon, Transitions & Traps Verified

- **Language-switch notes:** `4:8` marks Hebrew → Imperial Aramaic (`52` vv through `6:18`); `6:19` marks Aramaic → Hebrew (resuming through `7:11`).
- **Aramaic gloss traps:** `5:1` `H5013` `נְבָא` rendered **`prophesied`** across all three tiers (not *see*); `5:15` `H412` K/Q `אלה`/`אֵל` rendered **`these vessels`** across all three tiers (not *God*).
- **Glossary terms verified:** `H2942` (`15×` in ch. 4–6: *decree/order*; `בְּעֵל־טְעֵם` *commander*), `H6347` (`6×`: *governor*), `H6600` (`4×`: *reply/report/edict*), `H4430` (`37×`: *king*), `H1001` (`6:2`: *citadel*), `H629` `אׇסְפַּרְנָא` (`4×`: *diligently / in full*), `H5675` `עֲבַר־נַהֲרָה` (`12×`: *Beyond the River*).
- **Chronology, idioms & manuscript notes:** `4:6–23` chronological prolepsis clearly flagged; `4:14` *eat the salt of the palace* preserved in `OAV`/`OLV` and explained; `4:11` Leningrad `n="q"` note accurately distinguished from a *Ketiv/Qere* pair; `4:12` Yathir Qere (`ובאישתא`/`וּבִישְׁתָּא`) noted without raw XML attributes.
- **Note on Swete LXX `4:19`:** Source CSV digitizes `εὓραμεν` (grave accent typo); the note prints standard polytonic `εὕραμεν`, matching the lexical form verbatim.
- **Multi-verse letter quotation marks:** Balanced at chapter level (`4:11–16`, `4:17–22`, `5:7–17`, `5:11–16`, `6:2–5`, `6:6–12`).

---

## 3. Itemized Surgical Edits Applied

### `translations/ot/EZR/ch_04.json` (9 edits)
1. **`4:1` (`exegetical_note`):** Removed internal meta-language (`403 WLC tokens` → `403 Hebrew and Aramaic words`).
2. **`4:2` (`exegetical_note`):** Replaced `All three tiers follow the Qere` → `This translation follows the Qere`.
3. **`4:4` (`exegetical_note`):** Refined Ketiv `ומבלהים` etymology per BDB (`from בלה ‘wear out, harass,’ a metathesis of בָּהַל`) and replaced `Primary tiers follow the Qere` → `This translation follows the Qere`.
4. **`4:7` (`exegetical_note`):** Replaced `Primary tiers follow both Qere readings.` → `This translation follows both Qere readings.`
5. **`4:9` (`exegetical_note`):** Clarified Ketiv `דהוא` per WLC/LXX (`consonants traditionally read ‘Dehavites,’ or divided as Aramaic דִּי הוּא ‘who are’`) and replaced `Primary tiers follow both Qere forms.` → `This translation follows both Qere forms.`
6. **`4:12` (`literary`, `dynamic`, `exegetical_note`):** Tightened Shaphel *Qatal* `שַׁכְלִילוּ` to `they have completed the walls` (`OLV`) / `they have completed its walls and are mending its foundations` (`ODV`), eliminating a verbatim commercial echo (`they are finishing the walls and repairing the foundations`) while keeping *Qatal* aspect; noted the Yathir reading on `ובאישתא` in public prose (no raw `n="y"`), noted possible accuser exaggeration, and removed `All three primary tiers`.
7. **`4:13` (`literary`):** Trimmed pleonastic `the royal revenue of the kings` → `the revenue of the kings` (matching `אֲפְתֹם מַלְכִים`).
8. **`4:14` (`exegetical_note`):** Standardized spelling `chancellery` → `chancery` (matching `4:8, 10`).
9. **`4:23` (`exegetical_note`):** Replaced `primary tiers follow the Qere.` → `this translation follows the Qere.`

### `translations/ot/EZR/ch_05.json` (10 edits / 11 replacements)
1. **`5:1` (`exegetical_note`):** Replaced `329 WLC tokens` → `329 Aramaic words` and `Primary tiers follow both Qere readings.` → `This translation follows both Qere readings.`
2. **`5:2` (`exegetical_note`):** Replaced `primary tiers follow the Qere.` → `this translation follows the Qere.`
3. **`5:3` (`exegetical_note`):** Removed meta-word `locked` before `Imperial Aramaic title`.
4. **`5:4` (`exegetical_note`):** Replaced `All three primary tiers faithfully translate the MT base text while recording...` → `This translation follows the Masoretic reading while recording...`.
5. **`5:6` (`exegetical_note`):** Removed meta-word `locked` and `in OAV` (`retained literally as ‘Apharsachites’`).
6. **`5:9`, `5:11`, `5:13` (`exegetical_note`):** Removed meta-word `locked`/`Locked`.
7. **`5:12` (`exegetical_note`):** Replaced `primary tiers follow the Qere.` → `this translation follows the Qere.`
8. **`5:15` (`exegetical_note`):** Replaced `All three tiers follow the Qere rendering ‘these vessels.’` → `This translation follows the Qere rendering ‘these vessels.’`

### `translations/ot/EZR/ch_06.json` (9 edits / 11 replacements)
1. **`6:1` (`exegetical_note`):** Replaced `393 WLC tokens` → `393 Aramaic and Hebrew words` and removed `locked`.
2. **`6:3` (`exegetical_note`):** Removed `locked`.
3. **`6:4` (`dynamic`, `exegetical_note`):** Aligned `H4430` `מַלְכָּא` (`royal treasury` → `king’s treasury`) in `ODV`; replaced `Primary tiers follow MT ‘new’` → `This translation follows the MT reading ‘new’`.
4. **`6:6`, `6:7`, `6:11`, `6:13` (`exegetical_note`):** Removed `locked` (5 occurrences across 4 notes).
5. **`6:8` (`dynamic`, `exegetical_note`):** Aligned `H4430` `מַלְכָּא` (`royal treasury` → `king’s treasury`) in `ODV`; removed `locked`.
6. **`6:14`, `6:17` (`exegetical_note`):** Replaced `primary tiers follow the Qere.` → `this translation follows the Qere.`
7. **`6:21` (`exegetical_note`):** Added Swete LXX variant note for `מִטֻּמְאַת` (`from the uncleanness`) rendered `εἰς ἀκαθαρσίας` (`to/for uncleanness`).

---

## 4. Readiness for Pass 3
All `63` verses across `EZR 4–6` pass every Charter v2.0, textual-criticism, glossary, `4Q117` bounds, and public-note-hygiene check with zero remaining errors. Ready for Pass 3 blind back-translation and `auditor_model` stamping.
