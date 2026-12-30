# VerseStead Open Bible — Complete 66-Book Canon (`v2.1.0`)

**Clean-room, open-source, 3-tier English Bible translation (Old & New Testaments)** published by **Scroll and Hearth LLC** and dedicated to the public domain under **CC0 1.0 Universal**.

> **Read Online (Interactive Hebrew/Aramaic & Greek Interlinear):** **https://open.versestead.com**
>
> The full interactive study reader—with side-by-side `OAV`/`OLV`/`ODV` tiers, word-by-word WLC Hebrew/Aramaic and Koine Greek morphology, BDB/Abbott-Smith lexicon lookup, Septuagint/Byzantine apparatus notes, continuous chapter reading, and persistent dark mode—is hosted live at **https://open.versestead.com**.

---

## Highlights

- **Complete 66-Book Protestant Canon:** **39 Old Testament + 27 New Testament · 1,189 chapters · 31,175 verses**
  - **Old Testament:** **39 books · 929 chapters · 23,213 verses** (translated from WLC/OSHB Hebrew & Aramaic with Swete LXX & Ketiv/Qere apparatus)
  - **New Testament:** **27 books · 260 chapters · 7,962 verses** (translated from SR-GNT Koine Greek with Byzantine `𝔐` apparatus)
- **Three Synchronized Tiers** generated from the same open-license source token streams, morphology, and locked glossaries:
  - **`OAV` — Open Analytical Version:** Hyper-literal structural transparency (verbal aspect, source syntax, `[supplied]` words).
  - **`OLV` — Open Literary Version:** Dignified, speakable formal equivalence suited for reading, study, and liturgy.
  - **`ODV` — Open Dynamic Version:** Natural, clear contemporary English preserving full theological precision.
- **5-Pass Committee Audit & Full Transparency:** Every chapter passes automated structural/lexical gates (**0 errors, 0 warnings**) plus multi-pass fidelity, clean-room literary polish, and **Two-Stage Blind Back-Translation Audits** across **all 1,189/1,189 chapters** ([`audit/`](./audit/), 807 audit reports + `bible_audit_report.json`).
- **100% Clean-Room Provenance:** Zero text ingested from copyrighted modern English translations or proprietary lexicons. See [`CHARTER.md`](./CHARTER.md) and [`NOTICE.md`](./NOTICE.md).

---

## Three-Tier Samples

### Genesis 1:1–2
| Verse | `OAV` (Analytical) | `OLV` (Literary) | `ODV` (Dynamic) |
|---|---|---|---|
| **1:1** | In [the] beginning God created the heavens and the earth. | In the beginning God created the heavens and the earth. | In the beginning God created the heavens and the earth. |
| **1:2** | Now the earth was formlessness and emptiness, and darkness [was] over [the] face of [the] deep [abyss], and [the] Spirit [wind] of God [was] hovering [brooding] over [the] face of the waters. | Now the earth was formless and void; darkness lay upon the face of the deep, while above the face of the waters the Spirit of God was hovering. | The earth was formless and empty. Darkness blanketed the watery abyss, and above the waters the Spirit of God was hovering. |

### Psalm 23:1–3
| Verse | `OAV` (Analytical) | `OLV` (Literary) | `ODV` (Dynamic) |
|---|---|---|---|
| **23:1** | A psalm of David. / YHWH [is] my shepherd; / I will not lack. | A psalm of David. / Yahweh is shepherd to me; / nothing do I lack. | A psalm of David. / Yahweh is my shepherd. / I lack nothing. |
| **23:2** | In meadows of fresh-grass he causes-me-to-lie-down; / beside waters of resting-places he leads me. | In meadows of young grass he sets me at rest; / beside tranquil waters he gently brings me. | He lets me rest in green meadows. / He leads me beside quiet waters. |
| **23:3** | My soul [life] he brings-back [restores]; / he guides me in [the] tracks of righteousness / for [the] sake of his name. | My soul he revives; / he directs me down tracks of righteousness, / for the sake of his name. | He restores my soul. / He guides me along right paths / for his name’s sake. |

### John 1:1–3
| Verse | `OAV` (Analytical) | `OLV` (Literary) | `ODV` (Dynamic) |
|---|---|---|---|
| **1:1** | In [the] beginning was the Word, and the Word was toward [with] God, and God was the Word. | In the beginning was the Word, / and the Word was face-to-face with God, / and the Word was God. | From the very beginning the Word already existed, / and the Word lived in communion with God, / and the Word was God. |
| **1:2** | This [one] was in [the] beginning toward [with] God. | This One was in the beginning / face-to-face with God. | He already existed in the very beginning / in communion with God. |
| **1:3** | All [things] through him came-to-be, and apart from him came-to-be not even one [thing]. What has come-to-be | Through him all things came into being, / and apart from him not even one thing came into being. / That which has come into being | Through him everything came into existence, / and apart from him nothing came into existence. / What has come into existence |

---

## One-Click Downloads (`v2.1.0` Release)

Download ready-to-use bundles from the **[`v2.1.0` Release](https://github.com/Tjitse/open-bible/releases/tag/v2.1.0)**:

- `open-bible-OAV-usfm.zip` — All 66 books in USFM 3.0 (`OAV`)
- `open-bible-OLV-usfm.zip` — All 66 books in USFM 3.0 (`OLV`)
- `open-bible-ODV-usfm.zip` — All 66 books in USFM 3.0 (`ODV`)
- `open-bible-study-editions-markdown.zip` — All 66 Markdown Study Editions with parallel tiers & exegetical notes
- `open-bible-complete-json.zip` — All 1,189 audited chapter JSONs (`929` OT + `260` NT) + 11 glossaries + `bible_manifest.json` + legal/charter/editorial docs

*(Previous releases remain archived at [`v2.0.0`](https://github.com/Tjitse/open-bible/releases/tag/v2.0.0) and [`v1.0.0-nt`](https://github.com/Tjitse/open-bible/releases/tag/v1.0.0-nt).)*

---

## Repository Layout

```text
open-bible/
├── usfm/
│   ├── OAV/           # 66 USFM 3.0 files (Open Analytical Version)
│   ├── OLV/           # 66 USFM 3.0 files (Open Literary Version)
│   └── ODV/           # 66 USFM 3.0 files (Open Dynamic Version)
├── markdown/          # 66 Markdown Study Editions (parallel tiers + notes)
├── json/
│   ├── ot/            # 929 audited OT chapter JSONs (GEN–MAL)
│   └── nt/            # 260 audited NT chapter JSONs (MAT–REV)
├── glossaries/        # 11 locked theological glossaries (5 OT + 6 NT)
├── docs/              # ODV Editorial Playbook & OT/NT Notable Alternative Renderings
├── audit/             # 807 audit reports + bible_audit_report.json + bible_manifest.json
├── CHARTER.md         # Translation methodology & clean-room governance (v2.1)
├── LICENSE            # CC0 1.0 Universal (translation text & apparatus)
├── LICENSE-CODE       # MIT License (Scroll and Hearth LLC)
└── NOTICE.md          # CC BY 4.0 upstream attributions & naming notice
```

---

## Old Testament Book Index (929 chapters · 23,213 verses)

| Book | Code | Chapters | Verses | USFM | Study Edition |
|---|---|---:|---:|---|---|
| Genesis | `GEN` | 50 | 1533 | [OAV](usfm/OAV/GEN_OAV.usfm) · [OLV](usfm/OLV/GEN_OLV.usfm) · [ODV](usfm/ODV/GEN_ODV.usfm) | [MD](markdown/GEN_STUDY_EDITION.md) |
| Exodus | `EXO` | 40 | 1213 | [OAV](usfm/OAV/EXO_OAV.usfm) · [OLV](usfm/OLV/EXO_OLV.usfm) · [ODV](usfm/ODV/EXO_ODV.usfm) | [MD](markdown/EXO_STUDY_EDITION.md) |
| Leviticus | `LEV` | 27 | 859 | [OAV](usfm/OAV/LEV_OAV.usfm) · [OLV](usfm/OLV/LEV_OLV.usfm) · [ODV](usfm/ODV/LEV_ODV.usfm) | [MD](markdown/LEV_STUDY_EDITION.md) |
| Numbers | `NUM` | 36 | 1289 | [OAV](usfm/OAV/NUM_OAV.usfm) · [OLV](usfm/OLV/NUM_OLV.usfm) · [ODV](usfm/ODV/NUM_ODV.usfm) | [MD](markdown/NUM_STUDY_EDITION.md) |
| Deuteronomy | `DEU` | 34 | 959 | [OAV](usfm/OAV/DEU_OAV.usfm) · [OLV](usfm/OLV/DEU_OLV.usfm) · [ODV](usfm/ODV/DEU_ODV.usfm) | [MD](markdown/DEU_STUDY_EDITION.md) |
| Joshua | `JOS` | 24 | 658 | [OAV](usfm/OAV/JOS_OAV.usfm) · [OLV](usfm/OLV/JOS_OLV.usfm) · [ODV](usfm/ODV/JOS_ODV.usfm) | [MD](markdown/JOS_STUDY_EDITION.md) |
| Judges | `JDG` | 21 | 618 | [OAV](usfm/OAV/JDG_OAV.usfm) · [OLV](usfm/OLV/JDG_OLV.usfm) · [ODV](usfm/ODV/JDG_ODV.usfm) | [MD](markdown/JDG_STUDY_EDITION.md) |
| Ruth | `RUT` | 4 | 85 | [OAV](usfm/OAV/RUT_OAV.usfm) · [OLV](usfm/OLV/RUT_OLV.usfm) · [ODV](usfm/ODV/RUT_ODV.usfm) | [MD](markdown/RUT_STUDY_EDITION.md) |
| 1 Samuel | `1SA` | 31 | 811 | [OAV](usfm/OAV/1SA_OAV.usfm) · [OLV](usfm/OLV/1SA_OLV.usfm) · [ODV](usfm/ODV/1SA_ODV.usfm) | [MD](markdown/1SA_STUDY_EDITION.md) |
| 2 Samuel | `2SA` | 24 | 695 | [OAV](usfm/OAV/2SA_OAV.usfm) · [OLV](usfm/OLV/2SA_OLV.usfm) · [ODV](usfm/ODV/2SA_ODV.usfm) | [MD](markdown/2SA_STUDY_EDITION.md) |
| 1 Kings | `1KI` | 22 | 817 | [OAV](usfm/OAV/1KI_OAV.usfm) · [OLV](usfm/OLV/1KI_OLV.usfm) · [ODV](usfm/ODV/1KI_ODV.usfm) | [MD](markdown/1KI_STUDY_EDITION.md) |
| 2 Kings | `2KI` | 25 | 719 | [OAV](usfm/OAV/2KI_OAV.usfm) · [OLV](usfm/OLV/2KI_OLV.usfm) · [ODV](usfm/ODV/2KI_ODV.usfm) | [MD](markdown/2KI_STUDY_EDITION.md) |
| 1 Chronicles | `1CH` | 29 | 943 | [OAV](usfm/OAV/1CH_OAV.usfm) · [OLV](usfm/OLV/1CH_OLV.usfm) · [ODV](usfm/ODV/1CH_ODV.usfm) | [MD](markdown/1CH_STUDY_EDITION.md) |
| 2 Chronicles | `2CH` | 36 | 822 | [OAV](usfm/OAV/2CH_OAV.usfm) · [OLV](usfm/OLV/2CH_OLV.usfm) · [ODV](usfm/ODV/2CH_ODV.usfm) | [MD](markdown/2CH_STUDY_EDITION.md) |
| Ezra | `EZR` | 10 | 280 | [OAV](usfm/OAV/EZR_OAV.usfm) · [OLV](usfm/OLV/EZR_OLV.usfm) · [ODV](usfm/ODV/EZR_ODV.usfm) | [MD](markdown/EZR_STUDY_EDITION.md) |
| Nehemiah | `NEH` | 13 | 405 | [OAV](usfm/OAV/NEH_OAV.usfm) · [OLV](usfm/OLV/NEH_OLV.usfm) · [ODV](usfm/ODV/NEH_ODV.usfm) | [MD](markdown/NEH_STUDY_EDITION.md) |
| Esther | `EST` | 10 | 167 | [OAV](usfm/OAV/EST_OAV.usfm) · [OLV](usfm/OLV/EST_OLV.usfm) · [ODV](usfm/ODV/EST_ODV.usfm) | [MD](markdown/EST_STUDY_EDITION.md) |
| Job | `JOB` | 42 | 1070 | [OAV](usfm/OAV/JOB_OAV.usfm) · [OLV](usfm/OLV/JOB_OLV.usfm) · [ODV](usfm/ODV/JOB_ODV.usfm) | [MD](markdown/JOB_STUDY_EDITION.md) |
| Psalms | `PSA` | 150 | 2527 | [OAV](usfm/OAV/PSA_OAV.usfm) · [OLV](usfm/OLV/PSA_OLV.usfm) · [ODV](usfm/ODV/PSA_ODV.usfm) | [MD](markdown/PSA_STUDY_EDITION.md) |
| Proverbs | `PRO` | 31 | 915 | [OAV](usfm/OAV/PRO_OAV.usfm) · [OLV](usfm/OLV/PRO_OLV.usfm) · [ODV](usfm/ODV/PRO_ODV.usfm) | [MD](markdown/PRO_STUDY_EDITION.md) |
| Ecclesiastes | `ECC` | 12 | 222 | [OAV](usfm/OAV/ECC_OAV.usfm) · [OLV](usfm/OLV/ECC_OLV.usfm) · [ODV](usfm/ODV/ECC_ODV.usfm) | [MD](markdown/ECC_STUDY_EDITION.md) |
| Song of Songs | `SNG` | 8 | 117 | [OAV](usfm/OAV/SNG_OAV.usfm) · [OLV](usfm/OLV/SNG_OLV.usfm) · [ODV](usfm/ODV/SNG_ODV.usfm) | [MD](markdown/SNG_STUDY_EDITION.md) |
| Isaiah | `ISA` | 66 | 1291 | [OAV](usfm/OAV/ISA_OAV.usfm) · [OLV](usfm/OLV/ISA_OLV.usfm) · [ODV](usfm/ODV/ISA_ODV.usfm) | [MD](markdown/ISA_STUDY_EDITION.md) |
| Jeremiah | `JER` | 52 | 1364 | [OAV](usfm/OAV/JER_OAV.usfm) · [OLV](usfm/OLV/JER_OLV.usfm) · [ODV](usfm/ODV/JER_ODV.usfm) | [MD](markdown/JER_STUDY_EDITION.md) |
| Lamentations | `LAM` | 5 | 154 | [OAV](usfm/OAV/LAM_OAV.usfm) · [OLV](usfm/OLV/LAM_OLV.usfm) · [ODV](usfm/ODV/LAM_ODV.usfm) | [MD](markdown/LAM_STUDY_EDITION.md) |
| Ezekiel | `EZK` | 48 | 1273 | [OAV](usfm/OAV/EZK_OAV.usfm) · [OLV](usfm/OLV/EZK_OLV.usfm) · [ODV](usfm/ODV/EZK_ODV.usfm) | [MD](markdown/EZK_STUDY_EDITION.md) |
| Daniel | `DAN` | 12 | 357 | [OAV](usfm/OAV/DAN_OAV.usfm) · [OLV](usfm/OLV/DAN_OLV.usfm) · [ODV](usfm/ODV/DAN_ODV.usfm) | [MD](markdown/DAN_STUDY_EDITION.md) |
| Hosea | `HOS` | 14 | 197 | [OAV](usfm/OAV/HOS_OAV.usfm) · [OLV](usfm/OLV/HOS_OLV.usfm) · [ODV](usfm/ODV/HOS_ODV.usfm) | [MD](markdown/HOS_STUDY_EDITION.md) |
| Joel | `JOL` | 4 | 73 | [OAV](usfm/OAV/JOL_OAV.usfm) · [OLV](usfm/OLV/JOL_OLV.usfm) · [ODV](usfm/ODV/JOL_ODV.usfm) | [MD](markdown/JOL_STUDY_EDITION.md) |
| Amos | `AMO` | 9 | 146 | [OAV](usfm/OAV/AMO_OAV.usfm) · [OLV](usfm/OLV/AMO_OLV.usfm) · [ODV](usfm/ODV/AMO_ODV.usfm) | [MD](markdown/AMO_STUDY_EDITION.md) |
| Obadiah | `OBA` | 1 | 21 | [OAV](usfm/OAV/OBA_OAV.usfm) · [OLV](usfm/OLV/OBA_OLV.usfm) · [ODV](usfm/ODV/OBA_ODV.usfm) | [MD](markdown/OBA_STUDY_EDITION.md) |
| Jonah | `JON` | 4 | 48 | [OAV](usfm/OAV/JON_OAV.usfm) · [OLV](usfm/OLV/JON_OLV.usfm) · [ODV](usfm/ODV/JON_ODV.usfm) | [MD](markdown/JON_STUDY_EDITION.md) |
| Micah | `MIC` | 7 | 105 | [OAV](usfm/OAV/MIC_OAV.usfm) · [OLV](usfm/OLV/MIC_OLV.usfm) · [ODV](usfm/ODV/MIC_ODV.usfm) | [MD](markdown/MIC_STUDY_EDITION.md) |
| Nahum | `NAM` | 3 | 47 | [OAV](usfm/OAV/NAM_OAV.usfm) · [OLV](usfm/OLV/NAM_OLV.usfm) · [ODV](usfm/ODV/NAM_ODV.usfm) | [MD](markdown/NAM_STUDY_EDITION.md) |
| Habakkuk | `HAB` | 3 | 56 | [OAV](usfm/OAV/HAB_OAV.usfm) · [OLV](usfm/OLV/HAB_OLV.usfm) · [ODV](usfm/ODV/HAB_ODV.usfm) | [MD](markdown/HAB_STUDY_EDITION.md) |
| Zephaniah | `ZEP` | 3 | 53 | [OAV](usfm/OAV/ZEP_OAV.usfm) · [OLV](usfm/OLV/ZEP_OLV.usfm) · [ODV](usfm/ODV/ZEP_ODV.usfm) | [MD](markdown/ZEP_STUDY_EDITION.md) |
| Haggai | `HAG` | 2 | 38 | [OAV](usfm/OAV/HAG_OAV.usfm) · [OLV](usfm/OLV/HAG_OLV.usfm) · [ODV](usfm/ODV/HAG_ODV.usfm) | [MD](markdown/HAG_STUDY_EDITION.md) |
| Zechariah | `ZEC` | 14 | 211 | [OAV](usfm/OAV/ZEC_OAV.usfm) · [OLV](usfm/OLV/ZEC_OLV.usfm) · [ODV](usfm/ODV/ZEC_ODV.usfm) | [MD](markdown/ZEC_STUDY_EDITION.md) |
| Malachi | `MAL` | 3 | 55 | [OAV](usfm/OAV/MAL_OAV.usfm) · [OLV](usfm/OLV/MAL_OLV.usfm) · [ODV](usfm/ODV/MAL_ODV.usfm) | [MD](markdown/MAL_STUDY_EDITION.md) |

---

## New Testament Book Index (260 chapters · 7,962 verses)

| Book | Code | Chapters | Verses | USFM | Study Edition |
|---|---|---:|---:|---|---|
| Matthew | `MAT` | 28 | 1071 | [OAV](usfm/OAV/MAT_OAV.usfm) · [OLV](usfm/OLV/MAT_OLV.usfm) · [ODV](usfm/ODV/MAT_ODV.usfm) | [MD](markdown/MAT_STUDY_EDITION.md) |
| Mark | `MRK` | 16 | 678 | [OAV](usfm/OAV/MRK_OAV.usfm) · [OLV](usfm/OLV/MRK_OLV.usfm) · [ODV](usfm/ODV/MRK_ODV.usfm) | [MD](markdown/MRK_STUDY_EDITION.md) |
| Luke | `LUK` | 24 | 1151 | [OAV](usfm/OAV/LUK_OAV.usfm) · [OLV](usfm/OLV/LUK_OLV.usfm) · [ODV](usfm/ODV/LUK_ODV.usfm) | [MD](markdown/LUK_STUDY_EDITION.md) |
| John | `JHN` | 21 | 879 | [OAV](usfm/OAV/JHN_OAV.usfm) · [OLV](usfm/OLV/JHN_OLV.usfm) · [ODV](usfm/ODV/JHN_ODV.usfm) | [MD](markdown/JHN_STUDY_EDITION.md) |
| Acts | `ACT` | 28 | 1007 | [OAV](usfm/OAV/ACT_OAV.usfm) · [OLV](usfm/OLV/ACT_OLV.usfm) · [ODV](usfm/ODV/ACT_ODV.usfm) | [MD](markdown/ACT_STUDY_EDITION.md) |
| Romans | `ROM` | 16 | 436 | [OAV](usfm/OAV/ROM_OAV.usfm) · [OLV](usfm/OLV/ROM_OLV.usfm) · [ODV](usfm/ODV/ROM_ODV.usfm) | [MD](markdown/ROM_STUDY_EDITION.md) |
| 1 Corinthians | `1CO` | 16 | 437 | [OAV](usfm/OAV/1CO_OAV.usfm) · [OLV](usfm/OLV/1CO_OLV.usfm) · [ODV](usfm/ODV/1CO_ODV.usfm) | [MD](markdown/1CO_STUDY_EDITION.md) |
| 2 Corinthians | `2CO` | 13 | 257 | [OAV](usfm/OAV/2CO_OAV.usfm) · [OLV](usfm/OLV/2CO_OLV.usfm) · [ODV](usfm/ODV/2CO_ODV.usfm) | [MD](markdown/2CO_STUDY_EDITION.md) |
| Galatians | `GAL` | 6 | 149 | [OAV](usfm/OAV/GAL_OAV.usfm) · [OLV](usfm/OLV/GAL_OLV.usfm) · [ODV](usfm/ODV/GAL_ODV.usfm) | [MD](markdown/GAL_STUDY_EDITION.md) |
| Ephesians | `EPH` | 6 | 155 | [OAV](usfm/OAV/EPH_OAV.usfm) · [OLV](usfm/OLV/EPH_OLV.usfm) · [ODV](usfm/ODV/EPH_ODV.usfm) | [MD](markdown/EPH_STUDY_EDITION.md) |
| Philippians | `PHP` | 4 | 104 | [OAV](usfm/OAV/PHP_OAV.usfm) · [OLV](usfm/OLV/PHP_OLV.usfm) · [ODV](usfm/ODV/PHP_ODV.usfm) | [MD](markdown/PHP_STUDY_EDITION.md) |
| Colossians | `COL` | 4 | 95 | [OAV](usfm/OAV/COL_OAV.usfm) · [OLV](usfm/OLV/COL_OLV.usfm) · [ODV](usfm/ODV/COL_ODV.usfm) | [MD](markdown/COL_STUDY_EDITION.md) |
| 1 Thessalonians | `1TH` | 5 | 89 | [OAV](usfm/OAV/1TH_OAV.usfm) · [OLV](usfm/OLV/1TH_OLV.usfm) · [ODV](usfm/ODV/1TH_ODV.usfm) | [MD](markdown/1TH_STUDY_EDITION.md) |
| 2 Thessalonians | `2TH` | 3 | 47 | [OAV](usfm/OAV/2TH_OAV.usfm) · [OLV](usfm/OLV/2TH_OLV.usfm) · [ODV](usfm/ODV/2TH_ODV.usfm) | [MD](markdown/2TH_STUDY_EDITION.md) |
| 1 Timothy | `1TI` | 6 | 113 | [OAV](usfm/OAV/1TI_OAV.usfm) · [OLV](usfm/OLV/1TI_OLV.usfm) · [ODV](usfm/ODV/1TI_ODV.usfm) | [MD](markdown/1TI_STUDY_EDITION.md) |
| 2 Timothy | `2TI` | 4 | 83 | [OAV](usfm/OAV/2TI_OAV.usfm) · [OLV](usfm/OLV/2TI_OLV.usfm) · [ODV](usfm/ODV/2TI_ODV.usfm) | [MD](markdown/2TI_STUDY_EDITION.md) |
| Titus | `TIT` | 3 | 46 | [OAV](usfm/OAV/TIT_OAV.usfm) · [OLV](usfm/OLV/TIT_OLV.usfm) · [ODV](usfm/ODV/TIT_ODV.usfm) | [MD](markdown/TIT_STUDY_EDITION.md) |
| Philemon | `PHM` | 1 | 25 | [OAV](usfm/OAV/PHM_OAV.usfm) · [OLV](usfm/OLV/PHM_OLV.usfm) · [ODV](usfm/ODV/PHM_ODV.usfm) | [MD](markdown/PHM_STUDY_EDITION.md) |
| Hebrews | `HEB` | 13 | 303 | [OAV](usfm/OAV/HEB_OAV.usfm) · [OLV](usfm/OLV/HEB_OLV.usfm) · [ODV](usfm/ODV/HEB_ODV.usfm) | [MD](markdown/HEB_STUDY_EDITION.md) |
| James | `JAS` | 5 | 108 | [OAV](usfm/OAV/JAS_OAV.usfm) · [OLV](usfm/OLV/JAS_OLV.usfm) · [ODV](usfm/ODV/JAS_ODV.usfm) | [MD](markdown/JAS_STUDY_EDITION.md) |
| 1 Peter | `1PE` | 5 | 105 | [OAV](usfm/OAV/1PE_OAV.usfm) · [OLV](usfm/OLV/1PE_OLV.usfm) · [ODV](usfm/ODV/1PE_ODV.usfm) | [MD](markdown/1PE_STUDY_EDITION.md) |
| 2 Peter | `2PE` | 3 | 61 | [OAV](usfm/OAV/2PE_OAV.usfm) · [OLV](usfm/OLV/2PE_OLV.usfm) · [ODV](usfm/ODV/2PE_ODV.usfm) | [MD](markdown/2PE_STUDY_EDITION.md) |
| 1 John | `1JN` | 5 | 105 | [OAV](usfm/OAV/1JN_OAV.usfm) · [OLV](usfm/OLV/1JN_OLV.usfm) · [ODV](usfm/ODV/1JN_ODV.usfm) | [MD](markdown/1JN_STUDY_EDITION.md) |
| 2 John | `2JN` | 1 | 13 | [OAV](usfm/OAV/2JN_OAV.usfm) · [OLV](usfm/OLV/2JN_OLV.usfm) · [ODV](usfm/ODV/2JN_ODV.usfm) | [MD](markdown/2JN_STUDY_EDITION.md) |
| 3 John | `3JN` | 1 | 15 | [OAV](usfm/OAV/3JN_OAV.usfm) · [OLV](usfm/OLV/3JN_OLV.usfm) · [ODV](usfm/ODV/3JN_ODV.usfm) | [MD](markdown/3JN_STUDY_EDITION.md) |
| Jude | `JUD` | 1 | 25 | [OAV](usfm/OAV/JUD_OAV.usfm) · [OLV](usfm/OLV/JUD_OLV.usfm) · [ODV](usfm/ODV/JUD_ODV.usfm) | [MD](markdown/JUD_STUDY_EDITION.md) |
| Revelation | `REV` | 22 | 405 | [OAV](usfm/OAV/REV_OAV.usfm) · [OLV](usfm/OLV/REV_OLV.usfm) · [ODV](usfm/ODV/REV_ODV.usfm) | [MD](markdown/REV_STUDY_EDITION.md) |

---

## Licensing

- **Original Translation Text (`OAV`, `OLV`, `ODV`), Exegetical Notes, Study Editions, Glossaries & Audits:** **[CC0 1.0 Universal](./LICENSE)** (Public Domain Dedication) by **Scroll and Hearth LLC**. Free for church, ministry, academic, software, print, and commercial reuse with zero royalty or permission barriers.
- **Upstream Datasets & Reference Works:** Retain their original licenses (including **CC BY 4.0** for Open Scriptures Hebrew Bible `morphhb`, OSHB `HebrewLexicon`, SR-GNT, and STEPBible TBESG, and Public Domain for Westminster Leningrad Codex, Swete LXX, BDB, Strong’s, Byzantine Textform, Abbott-Smith, Westcott-Hort, and Tischendorf). See [`NOTICE.md`](./NOTICE.md).
- **Pipeline & Code:** **[MIT License](./LICENSE-CODE)** (`Copyright (c) 2026 Scroll and Hearth LLC`).
- **Naming Integrity:** If you modify the text, please use a different name rather than “VerseStead Open Bible,” “OAV,” “OLV,” or “ODV.”
