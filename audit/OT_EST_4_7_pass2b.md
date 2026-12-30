# Pass 2B Audit Report — Esther (`EST`) Chapters 4–7

- **Scope:** `EST` chapters 4, 5, 6, and 7 (`55` prose verses, `1,000` WLC tokens)
- **Files Polished:**
  - `translations/ot/EST/ch_04.json` (`17` vv)
  - `translations/ot/EST/ch_05.json` (`14` vv)
  - `translations/ot/EST/ch_06.json` (`14` vv)
  - `translations/ot/EST/ch_07.json` (`10` vv)
- **`auditor_model`:** Left `""` across all 4 chapters for Pass 3.

## Summary of Automated Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter` (`ch 4, 5, 6, 7`) | **`([], [])` on all 4 chapters** |
| `verify_historical.py EST` | **PASS** (only expected `missing auditor_model` on ch. 4–10) |
| Divine-name regex `\b(YHWH|Yahweh|LORD|Lord|God|lord|god)\b` across `OAV`/`OLV`/`ODV` + pericope titles | **`0` hits** |
| Canonical Qumran/DSS citations in `exegetical_note` | **`0` hits** |
| `shall` in `OLV`/`ODV` | **`0` hits** (`7` occurrences eliminated in `OLV`: `5:3`, `5:6 [2×]`, `6:9`, `6:11`, `7:2 [2×]`) |
| `behold` in `OLV` | **`0` hits** |
| Contractions in `OLV`/`ODV` | **`0` hits** |
| Single `[...]` brackets in `OLV`/`ODV` | **`0` hits** |
| Straight ASCII quotes / stray `*` or `_` / doubled words | **`0` hits** |
| Curly quotes (`“ ” ‘ ’`) balanced (chapter & note level) | **100% balanced** |
| Public note hygiene (no internal filenames, `WLC`, `OAV`/`OLV`/`ODV`, `OSHB`, `locked`, `Overrides`, `primary tiers`, `LXX-B`, `K/Q`) | **`0` hits** |
| Prose / newline lock (`is_poetry: false`, `\n` count) | **`55/55` prose, `0` `\n`** |

## Pass 2A Locks Verified Intact

- **`4:6`:** Missing-LXX-B (`Codex Vaticanus` absent) apparatus note intact.
- **`4:7`:** *Ketiv/Qere* (`ביהודיים` / `בַּיְּהוּדִים`, Yathir) follows *Qere* with both cited in note.
- **`4:14`:** **`מִמָּקוֹם אַחֵר` = `from another place`** preserved verbatim across all three tiers (no divine name substituted).
- **`4:16`:** *“and if I perish, I perish.”* preserved across all three tiers (`OAV`: *and if [as] I perish, I perish.*).
- **`11` genuine `2fs` suffixes:** `4:13, 4:14, 5:3 [3×], 5:6 [3×], 7:2 [3×]` intact.
- **`5:12`:** Emphatic `אַף` preserved.
- **`5:14; 6:4; 7:9–10`:** `עֵץ`/`תָּלָה` rendered with `wooden pole` / `impale` historical precision across tiers (with impalement notes intact; `OAV` retains `hang [impale]`).
- **Deuterocanonical Additions:** Swete Add C (`4:17`) and Add D (`5:1–2`) remain strictly in `exegetical_note`.

## Itemized Surgical Polish Edits (`51` Total Field Updates Across `55` Verses)

Major clean-room refreshes eliminated ESV/NIV/NRSV echoes—particularly in `OLV`—and tightened 3-tier register separation while preserving full Masoretic fidelity:

- **Chapter 4 (`13` edits; `16` field replacements):**
  - `4:1–8, 11, 17` (`OLV`): Refreshed phrasing (*loud and bitter cry* → *great and bitter cry*; *deeply distressed* → *gripped with great anguish*; *made sackcloth and ashes their bed* honoring Hophal `יֻצַּע`; *implore his grace and intercede*; tightened v. 11 court-access speech).
  - `4:8` (`ODV`): Tightened phrasing for smooth contemporary cadence.
  - **`4:13` (`OLV` & `ODV`):** Replaced ESV-verbatim *Do not think to yourself...* with *Do not convince yourself that inside the king’s palace you will escape any more than all the other Jews* (`OLV`) and *Do not tell yourself...* (`ODV`).
  - **`4:14` (`OLV` & `ODV`):** Refreshed frame around locked *relief and deliverance will arise for the Jews from another place*, mirroring Hebrew `עֵת` repetition in `OLV` (*at this hour ... for just such an hour as this*) and natural contemporary phrasing in `ODV` (*at this moment ... whether you reached the throne for this very moment*).
  - `4:16` (`OLV`): Crisp, rhythmic lead-in keeping *and if I perish, I perish.*
- **Chapter 5 (`14` edits; `17` field replacements):**
  - `5:1–2, 4–5, 7–14` (`OLV`): Eliminated archaic *If it please*, smoothed palace repetitions, fixed `5:7` compound subject agreement (*This is my petition and my request*), aligned `5:14` to *impaled* on a *wooden pole*.
  - **`5:3, 5:6` (`OLV` & `ODV`):** Replaced `shall` (`3×` total in `OLV`: `5:3`, `5:6 [2×]`) with `will`; tightened royal banquet dialogue freshness across both tiers.
  - `5:9` (`OLV` & `ODV`): Refreshed *joyful and glad of heart* / *neither rising nor stirring in fear* and contemporary *ODV* cadence.
- **Chapter 6 (`14` edits; `18` field replacements):**
  - `6:1–5, 8, 10, 12–14` (`OLV`): Dropped ESV *memorable deeds* / *offspring of the Jews* echoes; aligned `6:4` to *impaled*; sharpened comedic/ironic timing (*sleep escaped the king*, *Jewish lineage*, *rushed Haman away*).
  - **`6:6–7, 9, 11` (`OLV` & `ODV`):** Refreshed recurring formula *the man whom the king delights to honor* to *the man the king takes pleasure in honoring* (`OLV`) and *the man the king truly wants to honor* (`ODV`), eliminating `shall` in `6:9` and `6:11` (`OLV`: *Thus it will be done...*).
- **Chapter 7 (`10` edits; `10` field replacements):**
  - `7:1, 3–10` (`OLV`): Exact *drink together* (`7:1`), replaced `shall` (`2×` in `7:2`) with `will`, refreshed Esther’s banquet plea and accusation (*we have been sold—my people and I—to be wiped out, slaughtered, and destroyed*; *could never make good the king’s loss*), *whose heart has emboldened him*, *they veiled Haman’s face*, *Impale him on it!*, and *the king’s fury subsided*.

## Verdict

**PASS 2B COMPLETE — READY FOR PASS 3.**
