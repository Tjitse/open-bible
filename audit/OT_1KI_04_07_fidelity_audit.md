# Pass 2A Fidelity & Lexical Audit — 1 Kings (`1KI`) Chapters 4–7

- **Scope:** `1KI 4:1–7:51` (**141** prose verses; note prompt listed 155, actual MT/WLC count is `20 + 32 + 38 + 51 = 141`, matching `brief_1KI.md` Batch B2)
- **Status:** Complete (`auditor_model` intentionally left `""` for Pass 3)
- **Files Modified:**
  - `translations/ot/1KI/ch_04.json` (1 edit)
  - `translations/ot/1KI/ch_05.json` (3 edits)
  - `translations/ot/1KI/ch_06.json` (8 edits)
  - `translations/ot/1KI/ch_07.json` (7 edits)

## Hard-Lock Verification Summary

| Chapter | Verses | `H3068` (`YHWH`/`Yahweh`) | `H3069` | All-caps `LORD` | *Ketiv/Qere* | `is_poetry` / `\n` | `4Q54` Bounds | `auditor_model` | `export_bible.audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 4 | 20 | 0 | 0 | 0 | 1/1 (`4:7`) | all `false` / 0 | none extant | `""` | `([], [])` |
| 5 | 32 | 7 | 0 | 0 | 1/1 (`5:17`) | all `false` / 0 | none extant | `""` | `([], [])` |
| 6 | 38 | 5 | 0 | 0 | 6/6 (`6:5, 6, 10, 16, 21, 38`) | all `false` / 0 | none extant | `""` | `([], [])` |
| 7 | 51 | 6 | 0 | 0 | 4/4 (`7:20, 23, 36, 45`) | all `false` / 0 | `7:20–21, 25–27, 29–42, 51` only | `""` | `([], [])` |
| **Total** | **141** | **18** | **0** | **0** | **12/12** | **0 poetic / 0 `\n`** | **Verified (0 `5Q2`/`6Q4`)** | **`""`** | **0 errors, 0 warnings** |

## Itemized Surgical Edits Applied

### Chapter 4 (`ch_04.json` — 1 edit)
1. **`4:1` (`exegetical_note`):** Scrubbed internal `AUDIT` header / raw boilerplate phrasing (`CHAPTER 4 AUDIT & VERIFIED WITNESS BOUNDS: ...`) into clean public chapter prose.

### Chapter 5 (`ch_05.json` — 3 edits)
1. **`5:1` (`exegetical_note`):** Scrubbed internal `AUDIT` header into clean public prose and refined Swete Miscellany #2 parallel citation from `2:46g, i, k` to `2:46b, g, i, k` (both `2:46b` and `2:46k` parallel MT `5:1`).
2. **`5:6` (`exegetical_note`) — Factual Swete LXX Correction:** Fixed erroneous claim that Swete `2:46i` reads *“four thousand.”* Verified directly against `data/ot/1KI/ch_02.json` (`2:46` `[9]`): Swete `2:46i` actually reads **`τεσσεράκοντα χιλιάδες`** (*“forty thousand”* mares, agreeing with MT `5:6`). It is **Swete `10:29` (`= MT 10:26`)** that reads **`τέσσαρες χιλιάδες`** (*“four thousand”* mares).
3. **`5:26` (`exegetical_note`):** Removed internal `glossary lock` label.

### Chapter 6 (`ch_06.json` — 8 edits)
1. **`6:1` (`literary`):** Tightened `the house of Yahweh` → `the house for Yahweh` to match Hebrew dative `לַיהוָה` and align with `6:2` across all three tiers.
2. **`6:1` (`exegetical_note`):** Scrubbed internal `AUDIT` header and raw morph tag `Sp2fs` into clean public prose.
3. **`6:12` (`exegetical_note`):** Scrubbed raw morph tag `Sp2fs` (`a pausal second-person masculine singular suffix sometimes mistakenly parsed as feminine singular`).
4. **`6:3, 5, 13, 17, 23, 33` (`exegetical_note`):** Removed internal `glossary lock` labels while keeping full lexical/architectural explanations.

### Chapter 7 (`ch_07.json` — 7 edits)
1. **`7:1` (`exegetical_note`):** Scrubbed internal `AUDIT` header into clean public prose.
2. **`7:24` (`literary`) — Duplicated Phrase Fix:** Removed redundant double rendering of `עֶשֶׂר בָּאַמָּה` (`for ten cubits ... ten to a cubit` → `Under its brim were gourds encircling it all around, ten to a cubit, encompassing the Sea all around; the gourds were in two rows, cast with it when it was cast.`).
3. **`7:29` (`literary`) — Dropped Noun Restored:** Restored omitted Hebrew `כֵּן` (*“a pedestal”*) in `OLV` (`Above the frames was a pedestal, and beneath the lions and the oxen were wreaths of beveled work.`), matching `OAV` and `ODV`.
4. **`7:29` (`exegetical_note`):** Scrubbed raw morph tag `HTm` (`which some morphological editions parse as the demonstrative adverb ‘thus’`).
5. **`7:31` (`literary`) — Dimension Precision Fix:** Changed `a cubit and a half deep` → `a cubit and a half wide` (diameter of the round opening, matching MT `מַעֲשֵׂה־כֵן אַמָּה וַחֲצִי הָאַמָּה`, `ODV` *“across,”* and the note *“1.5 cubits wide”*).
6. **`7:21, 49, 50` (`exegetical_note`):** Removed internal `glossary lock` labels.

## Additional Spot-Checks Passed
- **All 12 *Ketiv/Qere* pairs** (`4:7; 5:17; 6:5, 6, 10, 16, 21, 38; 7:20, 23, 36, 45`) verified exact against WLC source JSON; primary tiers follow *Qere*, and both `Ketiv` and `Qere` are explicitly named in `exegetical_note`.
- **Architectural lexicon:** `bronze` (`H5178`), `cubit` (`H520`), `cedar`, `cherubim` (`H3742`), `inner sanctuary`/`דְּבִיר` (`H1687`, zero *oracle*), `main hall`/`הֵיכָל` (`H1964`), `vestibule` (Temple `6:3; 7:12, 19, 21`) / `hall` (palace `7:6–8`), `side structure` (`H3326`), `bath` (`H1324`), `Jachin` & `Boaz` (`7:21`), bronze `Sea`, and `12` oxen all verified consistent; zero `brass`/`couch`/`rib`/`oracle` leaks.
- **Swete LXX alignments & shifts:** Verified `4:17–20`, `5:1–17`, `6:1–38`, and `7:1–51` swapped halves directly against `data/ot/1KI/ch_02, 04, 05, 06, 07, 10.json`.
- **Typography & note hygiene:** Zero ASCII quotes, zero stray `*`/`_`, zero single `[...]` in `OLV`/`ODV`, zero doubled adjacent words, zero internal filenames or raw morph tags (`AUDIT`, `Sp2fs`, `HTm`, `HTa`, `HV*`, `glossary lock`). Multi-verse opening/closing quotation marks (`5:17–20`, `5:22–23`, `6:12–13`) match `1KI` ch. 1–3 convention.
