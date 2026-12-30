# Pass 2A Audit Report — 1 Chronicles (`1CH`) Chapters 13–15 (Milestone H4)

- **Scope:** `1CH 13:1–14`, `14:1–17`, `15:1–29` (`60` prose verses, `771` WLC/OSHB tokens)
- **Files Audited & Surgically Edited:**
  - [ch_13.json](json/ot/1CH/ch_13.json) (`14` vv, `212` tok, `auditor_model: ""`)
  - [ch_14.json](json/ot/1CH/ch_14.json) (`17` vv, `194` tok, `auditor_model: ""`)
  - [ch_15.json](json/ot/1CH/ch_15.json) (`29` vv, `365` tok, `auditor_model: ""`)
- **Governance:** `CHARTER.md` v2.0, `brief_1CH.md`, `glossary_historical.json`. `auditor_model` intentionally left `""` for Pass 3 sign-off.
- **Result:** **PASS — `15` surgical edits applied across `15` verses (`ch 13`: `4` vv / `4` edits; `ch 14`: `3` vv / `3` edits [4 phrase fixes]; `ch 15`: `8` vv / `8` edits [9 phrase fixes]). `0` failures across all verification gates.**

---

## 1. Quantitative & Lock Verification Summary

| Check | `ch 13` | `ch 14` | `ch 15` | Status |
|---|---:|---:|---:|:---:|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | PASS |
| Verses / WLC Tokens | `14` / `212` | `17` / `194` | `29` / `365` | PASS |
| `is_poetry: false` / `\n` count | `14/14` / `0` | `17/17` / `0` | `29/29` / `0` | PASS |
| `H3068` (`YHWH` OAV / `Yahweh` OLV & ODV) | `5` (`vv. 2, 6, 10, 11, 14`) | `3` (`vv. 2, 10, 17`) | `11` (`vv. 2[2×], 3, 12–15, 25, 26, 28, 29`) | PASS (`19` total) |
| `H430` (`God` / `gods`) | `10` | `7` (`14:12` pl. *gods*) | `8` | PASS |
| `H136` / `H3069` / `H3050` / All-caps `LORD` | `0` | `0` | `0` | PASS |
| Masoretic *Ketiv/Qere* (vv / pairs) | `0` / `0` | `2` / `2` (`14:1, 10`) | `1` / `1` (`15:24`) | PASS (`3/3`) |
| Short vv (`<= 4` tok) in `[0.85, 4.20]` | `0` | `3` (`14:5–7`: `1.00–2.00`) | `1` (`15:23`: `2.25–2.50`) | PASS |
| Swete `LXX-B` (`1Ch`) exact data & cite match | `14/14` | `17/17` | `29/29` | PASS (`60/60`) |
| Qumran / DSS citations | `0` | `0` | `0` | PASS |
| Single `[...]` in OLV/ODV | `0` | `0` | `0` | PASS |
| Straight ASCII quotes / Unbalanced curly quotes | `0` / `0` | `0` / `0` | `0` / `0` | PASS |
| Stray markdown `*`/`_` / `"locked"` / `"primary tiers"` / raw XML | `0` | `0` | `0` | PASS |
| `auditor_model` | `""` | `""` | `""` | PASS |

---

## 2. Itemized Surgical Edits Applied

### Chapter 13 (`4` verses, `4` edits)
1. **`13:2` (`exegetical_note` — EV Reference Clarity):** `(cf. 6:39–66)` → `(cf. 6:39–66 [EV 6:54–81])`.
2. **`13:7` (`literary` — Lexical Contrast with `נָשָׂא`):** `וַיַּרְכִּיבוּ` (`H7392`, *mounted/placed*, NOT `נָשָׂא` *carried* in `15:2, 15`): changed `And they carried the ark of God on a new cart` → `And they placed the ark of God on a new cart` (preserving the central theological contrast between ch. 13’s cart transport and ch. 15’s Levitical shoulder-carrying).
3. **`13:12` (`exegetical_note` — Public Note Hygiene):** `Honors locked יָרֵא` → `Renders יָרֵא`.
4. **`13:14` (`exegetical_note` — Public Note Hygiene):** `Honors locked בָּרַךְ` → `Renders בָּרַךְ`.

### Chapter 14 (`3` verses, `3` edit blocks / `4` phrase fixes)
1. **`14:1` (`exegetical_note` — Public Note Hygiene):** `Primary tiers strictly follow the Masoretic Qere (‘Huram’).` → `All three tiers follow the Masoretic Qere (‘Huram’).` and `honors locked מֶלֶךְ` → `renders מֶלֶךְ`.
2. **`14:10` (`exegetical_note` — Public Note Hygiene):** `Primary tiers strictly follow the Masoretic Qere (‘Philistines’).` → `All three tiers follow the Masoretic Qere (‘Philistines’).`
3. **`14:17` (`exegetical_note` — Public Note Hygiene):** `honors locked גּוֹי` → `renders גּוֹי`.

### Chapter 15 (`8` verses, `8` edit blocks / `9` phrase fixes)
1. **`15:6` (`exegetical_note` — EV Reference Clarity):** `in 6:15.` → `in 6:15 [EV 6:30].`
2. **`15:7` (`exegetical_note` — EV Reference Clarity):** `cf. 6:1).` → `cf. 6:1 [EV 6:16]).`
3. **`15:9` (`exegetical_note` — EV Reference Clarity):** `(6:3; Exod 6:18)` → `(6:3 [EV 6:18]; Exod 6:18)`.
4. **`15:16` (`exegetical_note` — EV Reference Clarity):** `cf. 6:16–32;` → `cf. 6:16–32 [EV 6:31–47];`.
5. **`15:17` (`exegetical_note` — EV Reference Clarity):** `(cf. 6:18–32):` → `(cf. 6:18–32 [EV 6:33–47]):` and `spelled Kishi in 6:29` → `spelled Kishi in 6:29 [EV 6:44]`.
6. **`15:24` (`exegetical_note` — Public Note Hygiene):** `Primary tiers strictly follow the Masoretic Qere.` → `All three tiers follow the Masoretic Qere.`
7. **`15:27` (`exegetical_note` — Public Note Hygiene):** `(אֵפוֹד בָּד, locked H646 + H906;` → `(אֵפוֹד בָּד, H646 + H906;`.
8. **`15:28` (`exegetical_note` — Public Note Hygiene):** `Honors locked שׁוֹפָר` → `Renders שׁוֹפָר`.

---

## 3. Verified Special Apparatus, Lexical Traps & Textual Checks

- **Complete Masoretic *Ketiv/Qere* (`3` vv / `3` pairs — all 3 tiers follow *Qere*, notes cite both verbatim):**
  - `14:1`: `חירם` (*Ketiv*) / `חוּרָם` (*Qere*, `Huram`).
  - `14:10`: `פלשתיים` (*Ketiv*) / `פְּלִשְׁתִּים` (*Qere*, `Philistines`).
  - `15:24`: `מחצצרים` (*Ketiv*) / `מַחְצְרִים` (*Qere*, *sounding [trumpets]*).
- **Critical Lexical Traps & WLC Notes:**
  - `13:10`: `אַף` (`H639`, **noun *anger***, overriding false `HTa` *also* tag) rendered `anger` across all 3 tiers (`the anger of YHWH/Yahweh burned against Uzza`).
  - `13:8; 15:16, 20, 28`: `נֶבֶל` (`H5035`) rendered **`harps`** across all 3 tiers (zero *skin-bottle/jar/pitcher* leaks), alongside `כִּנּוֹר` (*lyres*) and `מְצִלְתַּיִם` (*cymbals*).
  - `13:3; 15:13`: `דָּרַשׁ` (`H1875`) rendered `seek / inquire of` (linking `10:14`, `13:3`, and `15:13`).
  - `15:13`: WLC word-division note documents `לְמַ בָּרִאשׁוֹנָה` (single contracted word `לְמַבָּרִאשׁוֹנָה` *because at the first* divided for exegesis; zero raw XML tags).
  - `14:12`: Plural *gods* (`אֱלֹהֵיהֶם`) across all 3 tiers; burned with fire per Deut 7:5, 25.
  - `15:29`: Michal watches King David `dancing and celebrating` (`מְרַקֵּד וּמְשַׂחֵק`) across all 3 tiers.
  - Zero OSHB gloss-trap leaks across `H727` (*ark*, `25×`), `H1004` (*house/household*, `8×`), `H5921` (*upon/over/against/to*, `15×`), `H7218` (*head/top*, `2×`), `H6807` (`14:15` *marching*), `H5800` (`14:12` *abandoned*), `H1507` (`14:16` *Gezer*), `H352` (`15:26` *rams*).
- **Roster, Arithmetic & Parallel Verification:**
  - `14:4–7`: `13` Jerusalem-born sons verified verbatim against WLC (incl. `14:7` `Beeliada`).
  - `15:5–10`: MT sum verified (`120 + 220 + 130 + 200 + 80 + 112 = 862` brothers + `6` chiefs = `868`); Swete discrepancies verified verbatim (`110`, `250`, `150`).
  - `15:18, 20, 21, 24`: All Levitical singers, gatekeepers, and `7` trumpeting priests verified name-for-name against WLC.
  - Cross-references in `exegetical_note` spot-checked directly against `2SA 5:11–25; 6:1–16`, `1CH 6:1, 3, 15, 29`, `DAN 3:21; 10:17`, and `ISA 3:20`.
- **Swete `LXX-B` (`1Ch`) Alignment:** `60/60` verses match `00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv` exactly under Unicode NFC normalization (`0` mismatches); all Greek citations in `exegetical_note` verified verbatim (with standard oxytone acute citation forms where isolated from following words, and `4×` `Κυρίου` explicitly cited as absent in Swete `15:12, 13, 14, 25`).
- **Quote Balance Check:** `0` straight ASCII quotes; `0` unbalanced curly single or double quotes (`13:2–3`, `14:14–15`, `15:12–13` follow standard multi-verse direct-speech quotation continuation, balanced chapter-wide in all 3 tiers).
- **Qumran / DSS:** `0` mentions (`1 Chronicles` has zero surviving Qumran fragments).

---

## 4. Final Verification Command Output

- `export_bible.audit_ot_chapter('1CH', 13, src, tr)` → `([], [])`
- `export_bible.audit_ot_chapter('1CH', 14, src, tr)` → `([], [])`
- `export_bible.audit_ot_chapter('1CH', 15, src, tr)` → `([], [])`
- Custom lock check (`final_verify_1ch_13_15.py`: divine names, `is_poetry`, `\n`, ASCII & balanced double/single curly quotes, brackets, word ratios, K/Q verbatim pairs, Swete CSV alignment, lexical traps, `15:13` WLC note, public note hygiene, zero DSS, `auditor_model == ""`) → **`TOTAL FAILURES: 0`**.
