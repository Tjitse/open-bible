# Pass 2A Exegetical Fidelity & Apparatus Audit — Esther (`EST`) 4–7

- **Scope:** Esther chapters 4, 5, 6, and 7 (`55` prose verses, `1,000` WLC tokens — Milestone H5)
- **Target files audited & surgically fixed:**
  - `translations/ot/EST/ch_04.json` (`17` vv, `285` tok)
  - `translations/ot/EST/ch_05.json` (`14` vv, `265` tok)
  - `translations/ot/EST/ch_06.json` (`14` vv, `263` tok)
  - `translations/ot/EST/ch_07.json` (`10` vv, `187` tok)
- **Primary sources verified:** `data/ot/EST/ch_04..07.json`, `data/ot/EST/brief_EST.md`, `data/ot/glossary_historical.json`, `sources/morphhb/wlc/Esth.xml` (+ full 39-book WLC corpus for lexical frequency checks), `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`
- **Governance status:** `auditor_model` intentionally left `""` across all 4 chapters for Pass 3.

---

## 1. Gate Verification Summary (Post-Edit)

| Gate | Requirement | Result |
|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` on `EST 4, 5, 6, 7` | **PASS** — `EST 04: ([], [])`, `EST 05: ([], [])`, `EST 06: ([], [])`, `EST 07: ([], [])` |
| Divine names in main tiers (`H3068=0, H430=0, H136=0`) | `0` hits of `\b(YHWH\|Yahweh\|LORD\|Lord\|God\|lord\|god)\b` across `analytical`, `literary`, `dynamic` | **PASS** — **`0` hits** across all `55` verses (`165` tier strings) |
| Prose lock | `55/55` strictly `is_poetry: false`, `0` `\n` | **PASS** — `0` poetic verses, `0` newlines |
| Canonical Qumran / DSS citations | `0` hits (never cite `4Q550`!) | **PASS** — **`0` hits** across all tiers and notes |
| Single brackets `[...]` in `OLV`/`ODV` | `0` hits | **PASS** — `0` hits |
| Straight ASCII quotes (`'`, `"`, `` ` ``) | `0` hits | **PASS** — `0` hits |
| Balanced curly quotes (`“ ”`, `‘ ’`) | `100%` balanced (chapter-level `“ ”`, state-machine `‘ ’` in notes) | **PASS** — `0` imbalances |
| Markdown italics / stray `_` / raw XML | `0` hits | **PASS** — `0` hits |
| Public note meta-language (`locked`, `primary tiers`, `Overrides`, `WLC tokens`, `OAV`/`OLV`/`ODV`, filenames) | `0` hits | **PASS** — `0` hits post-edit (`14` surgical fixes applied) |
| `auditor_model` stamp | Leave `""` for Pass 3 | **PASS** — `""` on all `4` chapters |

---

## 2. Mandatory Philological & Text-Critical Audit

### A. Masoretic *Ketiv/Qere* & Leningrad Codex Anomalies
- **`4:7` (sole K/Q pair in `EST 4–7`):** `ביהודיים` (Ketiv) / `בַּיְּהוּדִים` (Qere, WLC `n="y"` Yathir reading). All three main tiers follow Qere (`for the Jews` / `of the Jews`), and the `exegetical_note` documents both Ketiv and Qere plus (added surgically) its Yathir reading status in the Leningrad Codex.
- **`4:4` (`וַתָּבוֹאינָה`), `4:11` (`נִקְרֵאתי`), `5:14` (`אֶל`):** Verified directly in `sources/morphhb/wlc/Esth.xml` as `n="n"` Leningrad anomalies (`4:4` also `n="q"` agreeing with L against BHS; `4:11` unpointed `ת` leaving final `י` bare; `5:14` `אֶל` without maqqef). Correctly distinguished from JSON K/Q pairs (`kq=[]`).

### B. Swete `LXX-B` (`Est`) Blank & Additions C–D (Notes ONLY)
- **`4:6` (`LXX-B` blank):** Verified directly in Swete CSV: `00-Swete_versification.csv` maps slot **`385791`** to `Est.4:6`, and `01-Swete_word_with_punctuations.csv` slot **`385791`** is **`''`** (genuinely empty). Clean public note, properly distinguished from pipeline errors.
- **`4:17` (Addition C):** Verified **`[1]–[30]`** (`30` segments, `589` pure Greek words inside `⸂...⸃`; total `597` words in slots `386066..386692` minus the `8` canonical words of MT `4:17`). Mordecai’s prayer occupies `[1]–[11]` and Esther’s prayer `[12]–[30]`. Excluded from main tiers; cleanly summarized in `exegetical_note`.
- **`5:1–2` (Addition D):** Verified **`[1]–[16]`** (`16` segments, `254` pure Greek words in slots `386693..386962`; `5:1` = `[1]–[11]`, `5:2` = `[12]–[16]`). Excluded from main tiers; cleanly summarized in `exegetical_note`.
- **Verbatim Greek Quote Check (all `28` verses containing Greek citations):** All Greek citations across `4:1–7:9` match `data/ot/EST/ch_04..07.json` / Swete `Est` (using standard acute citation accents for final/isolated words: `αὐλήν`, `εἰπόν`, `Ἁμάν`, `Βουγαθάν`). *Source-file observation:* in `4:8`, Swete CSV carries a digitizer accent typo (`λὰλησον`, grave accent) where our note rightly prints standard Greek `λάλησον`.

### C. Theological Cruces, Morphology & Lexical Locks
- **`4:14` `מִמָּקוֹם אַחֵר`:** Rendered **`from another place`** across ALL 3 tiers (`analytical`, `literary`, `dynamic`). Zero substitution of *from God* or *from heaven*.
- **`4:16` `וְכַאֲשֶׁר אָבַדְתִּי אָבָדְתִּי`:** *“and if [as] I perish, I perish.”* (`OAV`) / *“and if I perish, I perish.”* (`OLV`, `ODV`).
- **`11` genuine `2fs` suffixes:** Verified in `data/ot/EST/ch_04..07.json`: `4:13` (`נֶפֶשׁ`), `4:14` (`אָב`), `5:3` (`3×`), `5:6` (`3×`), `7:2` (`3×`). All `11` accurately rendered addressing Queen Esther.
- **`5:12` emphatic `אַף` (`H637`, `HTa`):** Verified genuine emphatic adverbial (`Even [moreover]` / `Even` / `What is more`).
- **`5:14; 6:4; 7:9–10` `עֵץ`/`תָּלָה`:** Consistently rendered as wooden pole / hang [impale] with Achaemenid impalement historical notes (`5:14`, `6:4`, `7:9`, `7:10`; zero anachronistic medieval *gallows* in `OLV`/`ODV`).
- **Full 39-book WLC verification of note frequency/hapax claims:** All `14` lexical claims verified exact (`H7305` `רֶוַח` Gen 32:17; `H2020` `הַצָּלָה` hapax; `H3651` `וּבְכֵן` Eccl 8:10; `H1246` `בַּקָּשָׁה` `8×` total [7 Esth + Ezra 7:6]; `H2111` `זוּעַ` Qal Eccl 12:3; `H6579` `פַּרְתְּמִים` Esth 1:3, 6:9, Dan 1:3; `H432` `אִלּוּ` Eccl 6:6; `H5143` `נֵזֶק` hapax; `H1204` `בָּעַת` Niphal 1 Chr 21:30, Dan 8:17; `H7918` `שָׁכַךְ` Gen 8:1 & Esth 2:1; `H3447` `יָשַׁט` Esth-only `3×`; `H8275` `שַׁרְבִיט` Esth-only `4×`; `H6575` `פָּרָשָׁה` Esth 4:7, 10:2; `H2342` Hithpalpel hapax), plus Aramaic/Esther cross-refs (`Esth 1:10; 2:1, 21; Ezra 4:11, 13, 15, 22; 6:11`).

---

## 3. Itemized Surgical Edits Applied (`14` Replacements)

| File | Verse | Field | Change | Reason |
|---|---:|---|---|---|
| `ch_04.json` | `4:1` | `exegetical_note` | `285 WLC tokens` → `285 Hebrew words` | Remove internal meta-language |
| `ch_04.json` | `4:3` | `exegetical_note` | `with articular plural adjective הָרַבִּים` → `with preposition plus articular plural adjective לָרַבִּים` | Match exact verse form (`לָרַבִּים`) |
| `ch_04.json` | `4:7` | `exegetical_note` | `primary tiers follow Qere.` → `the English translation follows Qere (a Yathir reading in the Leningrad Codex).` | Remove meta-language + note `n="y"` Yathir Qere |
| `ch_04.json` | `4:8` | `exegetical_note` | `with locked דָּת` → `with the recurring term דָּת` | Remove internal meta-language |
| `ch_04.json` | `4:14` | `exegetical_note` | `Crucially, primary tiers preserve` → `Crucially, the English translation preserves` | Remove internal meta-language |
| `ch_04.json` | `4:17` | `exegetical_note` | `excluded from the primary tiers.` → `excluded from the main translation.` | Remove internal meta-language |
| `ch_05.json` | `5:1` | `exegetical_note` | `265 WLC tokens` → `265 Hebrew words` | Remove internal meta-language |
| `ch_05.json` | `5:1` | `exegetical_note` | `Primary tiers translate strictly` → `The main translation renders strictly` | Remove internal meta-language |
| `ch_05.json` | `5:2` | `exegetical_note` | `excluded from the canonical Masoretic tiers.` → `excluded from the canonical translation.` | Remove internal meta-language |
| `ch_05.json` | `5:7` | `exegetical_note` | `Terse five-token verse` → `Terse five-word verse` | Remove internal meta-language |
| `ch_05.json` | `5:14` | `exegetical_note` | `rendered literally in OAV/OLV and converted to contemporary feet in ODV` → `rendered literally as fifty cubits in formal English and converted to seventy-five feet in contemporary idiom` | Remove internal tier acronyms |
| `ch_06.json` | `6:1` | `exegetical_note` | `263 WLC tokens` → `263 Hebrew words` | Remove internal meta-language |
| `ch_07.json` | `7:1` | `exegetical_note` | `187 WLC tokens` → `187 Hebrew words` | Remove internal meta-language |
| `ch_07.json` | `7:4` | `exegetical_note` | `the primary tiers render הַצָּר as` → `the translation renders הַצָּר as` | Remove internal meta-language |

---

## 4. Non-Blocking Observations Flagged for Pass 2B / Pass 3
- **`4:13` (`OLV`):** `“Do not think to yourself that in the king’s palace you will escape any more than all the other Jews.` — semantically exact; consider light cadence/clean-room polish in Pass 2B to increase lexical distance from familiar modern phrasing.
- **`5:8` (`ODV`):** Anticipates `וּמָחָר` (*tomorrow*) into the banquet invitation clause (`come tomorrow to the banquet`), which is contextually accurate (cf. `7:2` *on the second day*) and natural for dynamic equivalence.
- **`4:8` Swete source CSV:** Digitized CSV contains a grave-accent typo (`λὰλησον`); public note correctly prints standard Greek `λάλησον`.
