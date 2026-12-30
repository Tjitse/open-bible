# Pass 2A Fidelity & Lexical Audit — 2 Samuel 23–24 (`2SA`)

- **Scope:** `2SA 23:1–39` (`39` vv) and `2SA 24:1–25` (`25` vv) — `64` verses total (final 2 chapters of 2 Samuel).
- **Files edited:** `json/ot/2SA/ch_23.json`, `json/ot/2SA/ch_24.json` (`auditor_model` left `""` for Pass 3).
- **Sources cross-checked:** WLC Hebrew + morphology (`data/ot/2SA/ch_23..24.json`), *Ketiv/Qere*, Swete LXX (`B`), `brief_2SA.md`, `glossary_historical.json`, and `CHARTER.md` v2.0.

## Summary Counts

| Check | `2SA 23` | `2SA 24` | Status |
|---|---:|---:|---|
| Verses audited | 39 | 25 | PASS (64/64) |
| `H3068` (`YHWH` / `Yahweh`) | 5 (`vv. 2, 10, 12, 16, 17`) | 18 (`vv. 1, 3, 10×2, 11, 12, 14, 15, 16×2, 17, 18, 19, 21, 23, 24, 25×2`) | PASS (exact per-verse match; `0` all-caps `LORD`) |
| `H3069` | 0 | 0 | PASS |
| *Ketiv/Qere* (vv / pairs) | 8 vv / 12 pairs (`8×2, 9×3, 13, 18, 20×2, 21, 35, 37`) | 4 vv / 4 pairs (`14, 16, 18, 22`) | PASS (all Qere followed; all Ketiv+Qere documented) |
| Locked poetry (`23:1–7`) | `[5, 2, 4, 3, 4, 2, 3]` = `23` lines across ALL 3 tiers | `0` poetic vv | PASS (`23:8–39`, `24:1–25` strictly `is_poetry: false`, `0` `\n`) |
| `24:1` `אַף` (`H639`) | — | `anger` in all 3 tiers; `1 Chr 21:1` noted | PASS |
| `4Q51` / `1Q7` DSS bounds | `4Q51` (`23:1–6, 14–16, 21–22, 38–39`), `1Q7` (`23:9–12`) | `4Q51` (`24:16–22`; `24:1–15` lacunose) | PASS (`0` `4Q52` / `4QSamᵇ`) |
| Raw tags / hygiene | `0` raw tags, `0` ASCII quotes, `0` stray `*`/`_`, `0` single `[...]` in OLV/ODV | `0` raw tags, `0` ASCII quotes, `0` stray `*`/`_`, `0` single `[...]` in OLV/ODV | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | PASS |

## Itemized Surgical Edits (7 Total)

### `2SA 23` (3 edits)
1. **`23:5` (`ODV`):** Tightened `וּשְׁמֻרָה` (`H8104` `שָׁמַר`) from *“and firmly secured.”* → *“and securely guarded.”* (matches glossary lock `guard`, preserves 4-line count).
2. **`23:17` (`OAV`):** Removed unattested negative polarity from `[Is this not the]` → `[Is this the]` (MT `הֲדַם` uses interrogative `הֲ` without `לֹא`).
3. **`23:20` (`ODV`):** Restored dropped patronymic noun `בֶּן־אִישׁ־חַיִל` (*“son of a valiant man”*, K/Q `חי`/`חַיִל`): *“Benaiah son of Jehoiada, a valiant warrior from Kabzeel who accomplished great feats,”* → *“Benaiah son of Jehoiada—son of a valiant man from Kabzeel, and a warrior of great feats—”*.

### `2SA 24` (4 edits)
1. **`24:1` (`exegetical_note`):** Removed raw morphological tag **`HTa`** and internal parser wording (`OSHB mis-tags ... HTa`) in favor of clean public grammatical prose explaining that automated parsers sometimes mis-tag construct noun `אַף` (`H639`, *“anger”*) as an affirmation particle.
2. **`24:12` (`exegetical_note`):** Removed raw morphological tag **`Sp2fs`** (`2×`), internal index **`token 17`**, and internal audit tally (*“twelfth and final verified pausal Sp2fs mis-tag in 2 Samuel”*) in favor of clean public grammatical prose explaining pausal `לָּךְ` (`2ms`).
3. **`24:14` (`OLV`):** Aligned `רַבִּים רַחֲמָיו` (Qere plural) to *“his mercies are great”* (from *“his mercy is great”*), matching `OAV` and Hebrew plural predicate agreement.
4. **`24:24` (`ODV`):** Replaced commercial-translation echo *“present burnt offerings to Yahweh my God that have cost me nothing”* with original idiomatic phrasing *“present burnt offerings to Yahweh my God at no cost to myself”* (also *“at full price”* for `בִּמְחִיר`).

## Verification Output
- `export_bible.audit_ot_chapter('2SA', 23, ...)` → `([], [])`
- `export_bible.audit_ot_chapter('2SA', 24, ...)` → `([], [])`
- `23:1–7` exact line counts across `OAV`/`OLV`/`ODV`: `[5, 2, 4, 3, 4, 2, 3]` (PASS)
- `23:8–39`, `24:1–25` strictly `is_poetry: false`, `0` `\n` (PASS)
- Curly quotes balanced across all verses & multi-verse quotes (`23:1–7`, `23:3–4`, `24:22–23`); `0` ASCII quotes; `0` doubled words (PASS)
- `auditor_model` remains `""` in both files (PASS)
