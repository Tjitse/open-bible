# VerseStead Open Bible — New Testament (`v1.0.0-nt`)

**Clean-room, open-source, 3-tier English Bible translation** published by **Scroll and Hearth LLC** and dedicated to the public domain under **CC0 1.0 Universal**.

> **Read Online (Interactive Greek Interlinear & Apparatus):** **https://open.versestead.com**
>
> Rather than duplicating 37 MB of pre-parsed Greek token files into GitHub Pages, the full interactive study reader—with side-by-side `OAV`/`OLV`/`ODV` tiers, word-by-word Koine Greek morphology, Abbott-Smith lexicon lookup, Byzantine `𝔐` apparatus toggles, continuous chapter reading, and persistent dark mode—is hosted live at **https://open.versestead.com**.

---

## Highlights

- **Complete New Testament:** **27 books · 260 chapters · 7,962 verses**
- **Three Synchronized Tiers** generated from the same open-license Greek token stream, morphology, and locked glossaries:
  - **`OAV` — Open Analytical Version:** Hyper-literal structural transparency (verbal aspect, Greek syntax, `[supplied]` words).
  - **`OLV` — Open Literary Version:** Dignified, speakable formal equivalence suited for reading, study, and liturgy.
  - **`ODV` — Open Dynamic Version:** Natural, clear contemporary English preserving full theological precision.
- **Full Transparency & Audit Trail:** Every chapter passes automated structural/lexical gates (**0 errors, 0 warnings**) plus **Two-Stage Blind Back-Translation Audits** across **all 260/260 NT chapters** ([`audit/`](./audit/), 28 reports).
- **100% Clean-Room Provenance:** Zero text ingested from copyrighted modern English translations or proprietary lexicons. See [`CHARTER.md`](./CHARTER.md) and [`NOTICE.md`](./NOTICE.md).

---

## Three-Tier Sample — John 1:1–3

| Verse | `OAV` (Analytical) | `OLV` (Literary) | `ODV` (Dynamic) |
|---|---|---|---|
| **1:1** | In [the] beginning was the Word, and the Word was toward [with] God, and God was the Word. | In the beginning was the Word, / and the Word was face-to-face with God, / and the Word was God. | From the very beginning the Word already existed. The Word was in intimate communion with God, and the Word was fully God. |
| **1:2** | This [one] was in [the] beginning toward [with] God. | This One was in the beginning / face-to-face with God. | He already existed at the very beginning in intimate communion with God. |
| **1:3** | All [things] through him came-to-be, and apart from him came-to-be not even one [thing]. What has come-to-be | Through him all things came into being, / and apart from him not even one thing came into being. / That which has come into being | Everything came into existence through him, and apart from him not a single thing came into existence. Whatever has come into existence |

---

## One-Click Downloads (`v1.0.0-nt` Release)

Download ready-to-use bundles from the **[`v1.0.0-nt` Release](https://github.com/Tjitse/open-bible/releases/tag/v1.0.0-nt)**:

- `open-bible-nt-OAV-usfm.zip` — All 27 NT books in USFM 3.0 (`OAV`)
- `open-bible-nt-OLV-usfm.zip` — All 27 NT books in USFM 3.0 (`OLV`)
- `open-bible-nt-ODV-usfm.zip` — All 27 NT books in USFM 3.0 (`ODV`)
- `open-bible-nt-study-editions-markdown.zip` — All 27 Markdown Study Editions with parallel tiers & exegetical notes
- `open-bible-nt-complete-json.zip` — All 260 audited NT chapter JSONs + 6 glossaries + `nt_manifest.json` + legal/charter docs

---

## Repository Layout

```text
open-bible/
├── usfm/
│   ├── OAV/           # 27 USFM 3.0 files (Open Analytical Version)
│   ├── OLV/           # 27 USFM 3.0 files (Open Literary Version)
│   └── ODV/           # 27 USFM 3.0 files (Open Dynamic Version)
├── markdown/          # 27 Markdown Study Editions (parallel tiers + notes)
├── json/nt/           # 260 audited chapter JSONs (MAT–REV)
├── glossaries/        # 6 locked NT theological glossaries
├── audit/             # 28 Blind Back-Translation reports + nt_manifest.json
├── CHARTER.md         # Translation methodology & clean-room governance
├── LICENSE            # CC0 1.0 Universal (translation text & apparatus)
├── LICENSE-CODE       # MIT License (Scroll and Hearth LLC)
└── NOTICE.md          # CC BY 4.0 upstream attributions & naming notice
```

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
- **Upstream Datasets & Reference Works:** Retain their original licenses (including **CC BY 4.0** for SR-GNT and STEPBible TBESG, and Public Domain for Byzantine Textform, Abbott-Smith, Westcott-Hort, and Tischendorf). See [`NOTICE.md`](./NOTICE.md).
- **Pipeline & Code:** **[MIT License](./LICENSE-CODE)** (`Copyright (c) 2026 Scroll and Hearth LLC`).
- **Naming Integrity:** If you modify the text, please use a different name rather than “VerseStead Open Bible,” “OAV,” “OLV,” or “ODV.”

---

## Roadmap

- **`v1.0.0-nt` *(current)*:** Complete 27-book New Testament (`OAV` / `OLV` / `ODV`) — 260/260 chapters blind back-translation audited.
- **`v2.0.0` *(in progress)*:** Old Testament Pentateuch (`GEN–DEU`) followed by the full 39-book Hebrew/Aramaic Old Testament, tracked live at **https://open.versestead.com**.
