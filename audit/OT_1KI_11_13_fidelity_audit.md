# Pass 2A Fidelity & Lexical Audit Report — 1 Kings (`1KI`) Chapters 11–13

**Status:** Complete (`auditor_model` intentionally left `""` for Pass 3 stamp)  
**Scope:** `110` verses (`ch 11`: 43, `ch 12`: 33, `ch 13`: 34) audited verse-by-verse against WLC Hebrew, `morph`, *Ketiv/Qere* pairs, Swete LXX (*3 Kingdoms*, Codex Vaticanus [B]), and `glossary_historical.json`.

## 1. Hard-Lock Verification Summary

| Chapter | Verses | `H3068` (`YHWH`/`Yahweh`) | `H3069` | `LORD` | *Ketiv/Qere* | Poetry / Lines | `6Q4` Bounds | `auditor_model` | `export_bible.audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---|---|---|---:|
| **11** | 43 | 10 (exact match) | 0 | 0 | 0 | 0 poetic / 43 prose (`0` `\n`) | None extant (no `4Q54`/`5Q2`) | `""` | `([], [])` |
| **12** | 33 | 6 (exact match) | 0 | 0 | 5 (`12:3, 7, 12, 21, 33`) | **`12:16` = `true` `(6, 6, 6)`**; 32 prose (`0` `\n`) | `6QpapKgs` (`6Q4`) **`12:28–31`** only | `""` | `([], [])` |
| **13** | 34 | 18 (exact match) | 0 | 0 | 0 | 0 poetic / 34 prose (`0` `\n`) | None extant (no `4Q54`/`5Q2`) | `""` | `([], [])` |
| **Total** | **110** | **34** | **0** | **0** | **5** | **`1` v / `6` lines** | **`12:28–31` only** | **`""`** | **PASS** |

- **Typography & Hygiene (all 3 chapters):** `0` ASCII quotes (`'`/`"`), `100%` balanced chapter-level curly quotes (`“`/`”`), `0` stray `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` doubled adjacent words, `0` internal filenames or raw tags (`OSHB`, `AUDIT`, `Sp2fs`, `Sp2ms`, `HR/`, `HVqj3ms`, `HVqj2ms`, `token #`, `4Q54`, `5Q2`, `automated`, `gloss trap`).
- **Key Theological & Witness Checks:**
  - `11:5, 7, 33`: *Ashtoreth*, *Milcom*, *Chemosh*, *Molech* verified across all 3 tiers (`H430` foreign deities strictly lowercase).
  - `12:24`: Swete `LXX-B` Second Account of Jeroboam (`3 Kgs 12:24a–z`) verified against `lxx_text` (incl. `12:24o` `[15]` Shemaiah the Enlamite, `12:24u` `[21]` Judah + Benjamin, `Sareisa`, `Ano`, Rehoboam aged 16 / 12 years).
  - `12:28–33`: Golden calves (`EXO 32:4` echo with plural `gods`), Bethel & Dan, and `6Q4` strictly bounded to `12:28–31`.
  - `13:2`: Josiah prophecy verified across all 3 tiers.
  - All 5 `Sp2fs` pausal `2ms` mis-tags (`11:11`, `11:38`, `13:8`, `13:16`×2) and `13:22` `וְאַל־תֵּשְׁתְּ` `2ms` jussive verified in all 3 tiers.

## 2. Itemized Surgical Edits Applied

### Chapter 11 (`21` verses edited)
- **`11:39` (`dynamic`):** `"Because of Solomon’s sin,"` → `"Because of this,"` (faithful to MT `לְמַעַן זֹאת`; v. 33 indicts plural `"they"`).
- **Public-note hygiene (`11:1, 6, 8, 11, 14, 15, 16, 18, 19, 20, 21, 23, 27, 28, 29, 30, 33, 34, 38, 39, 40`):** Removed all raw pipeline tags/jargon (`AUDIT`, `OSHB`, `HR/Sp2fs`, `token #`, `automated`, `gloss trap`) and removed out-of-chapter `5Q2`/`4Q54` mentions from `11:1` (now stating simply that no Qumran DSS fragments are extant for 1 Kings 11). Preserved all philological, homograph, pausal-2ms, and Swete LXX substance.

### Chapter 12 (`25` verses edited)
- **`12:30` (`dynamic`):** `"before the calf at Bethel and even as far away as Dan."` → `"before the one calf, even as far away as Dan."` (removes unattested harmonizing addition `"at Bethel and"` absent from MT and Swete LXX).
- **`12:32` (`analytical`):** `"and he went-up upon [offered-up upon] the altar."` → `"and he went-up upon the altar."` (removes awkward transitive gloss lacking a direct object; matches Qal reading noted in apparatus).
- **`12:24` (`exegetical_note`):** `"the extensive 26-section Second Account of Jeroboam (numbered [1]–[26])"` → `"the extensive Second Account of Jeroboam (traditional versification 3 Kgs 12:24a–z)"` (accurate to Swete versification; inline numbers in the transcription skip `[10]` and `[22]–[23]`).
- **Public-note hygiene (`12:1, 5, 6, 7, 8, 9, 12, 13, 15, 16, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33`):** Removed all raw pipeline tags/jargon (`AUDIT`, `OSHB`, `automated`, `gloss trap`, `6/6/6`), retaining all 5 *Ketiv/Qere* notes (both forms verbatim), `6QpapKgs` (`6Q4`, `12:28–31` only), and Swete LXX variants.

### Chapter 13 (`20` verses edited)
- **`13:33` (`literary`):** `"to serve as priests of the high places."` → `"to serve as a priest of the high places."` (resolves singular `whoever wished` → plural `priests` English discord while apparatus explains MT plural `כֹּהֲנֵי בָמוֹת`).
- **`13:34` (`dynamic`):** `"This sin brought guilt upon the dynasty of Jeroboam,"` → `"This matter became the sin of the house of Jeroboam,"` (closer to MT `בַּדָּבָר הַזֶּה לְחַטַּאת בֵּית יָרָבְעָם`).
- **Public-note hygiene (`13:1, 2, 6, 7, 8, 9, 13, 15, 16, 18, 19, 22, 23, 24, 25, 27, 28, 31, 33, 34`):** Removed all raw pipeline tags/jargon (`AUDIT`, `OSHB`, `HR/Sp2fs`, `HR/Sp2ms`, `HVqj3ms`, `HVqj2ms`, `token #`, `automated`, `gloss trap`) while preserving all grammatical notes (pausal `2ms` in `13:8, 16`×2; `2ms` jussive in `13:22`).

## 3. Mandatory Verification Output
```text
11 ([], [])
12 ([], [])
13 ([], [])
```
`12:16` poetry lines: `(6, 6, 6)` (`is_poetry: true`). All three `auditor_model` fields remain `""`.
