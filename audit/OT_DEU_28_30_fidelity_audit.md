# Pass 2A Fidelity & Lexical Audit Report — Deuteronomy 28–30 (`DEU 28–30`)

**Auditor Role:** Pass 2A Fidelity & Lexical Auditor  
**Scope:** `DEU 28–30` — **117 verses**, **1,759 WLC/OSHB tokens** (`ch_28`: 69 vv / 994 tok; `ch_29`: 28 vv / 439 tok; `ch_30`: 20 vv / 326 tok)  
**Files Audited & Edited:**
- [ch_28.json](json/ot/DEU/ch_28.json) (4 surgical edits)
- [ch_29.json](json/ot/DEU/ch_29.json) (1 surgical edit)
- [ch_30.json](json/ot/DEU/ch_30.json) (4 surgical edits)  
**Governance:** `CHARTER.md` v2.0, `data/ot/DEU/brief_27_34.md`, `data/ot/glossary_pentateuch.json` (146 locked entries, unmodified).  
**`auditor_model` Status:** Left as `""` on all 3 chapters per Pass 2A instructions (reserved for Pass 3 stamping).

---

## 1. Executive Summary & Automated Gate Results

| Chapter | Verses | Tokens | `H3068` (`src` / `OAV` / `OLV` / `ODV`) | `H430` (`God` / `god(s)`) | `H410` | `H5945` | `LORD` | Poetry / `\n` | ASCII Quotes | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 28`** | 69 | 994 | **41 / 41 / 41 / 41** | 16 (13 / 3) | 1 (`power`) | 1 (`high above`) | 0 | 0 / 0 | 0 | **0 errors, 0 warnings** |
| **`DEU 29`** | 28 | 439 | **19 / 19 / 19 / 19** | 12 (9 / 3) | 0 | 0 | 0 | 0 / 0 | 0 | **0 errors, 0 warnings** |
| **`DEU 30`** | 20 | 326 | **18 / 18 / 18 / 18** | 16 (15 / 1) | 0 | 0 | 0 | 0 / 0 | 0 | **0 errors, 0 warnings** |
| **TOTAL** | **117** | **1,759** | **78 / 78 / 78 / 78** | **44 (37 / 7)** | **1** | **1** | **0** | **0 / 0** | **0** | **0 errors, 0 warnings** |

> **Source-Verified `H3068` Count Note:** Direct inspection of `data/ot/DEU/ch_28..30.json` confirms exact counts of **41** (`ch_28`), **19** (`ch_29`), and **18** (`ch_30`) = **78 total `H3068` tokens**, matching `brief_27_34.md` §1 and §2.1 verbatim (correcting the informal figures *17* / *13* mentioned in the task prompt).

---

## 2. Itemized Surgical Edits Applied (9 Total)

| # | Ref | Field | Before | After | Source-Verified Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `28:1` | `exegetical_note` | `Κύριου τοῦ θεοῦ σου` | `Κυρίου τοῦ θεοῦ σου` | Standard Koine Greek genitive accentuation (correcting the OCR accent quirk `Κύριου` preserved in digitized Swete `data/ot/DEU/ch_28.json`). |
| 2 | `28:37` | `analytical` | `a horror [appalment]` | `a horror [appallment]` | Standard US English orthography consistent with the rest of the corpus (`לְשַׁמָּה` H8047). |
| 3 | `28:46` | `analytical` | `offspring [seed]` | `seed [offspring]` | Strict `glossary_pentateuch.json` `H2233` (`זֶרַע`) `OAV` lock ordering, harmonizing with `30:6` and `30:19`. |
| 4 | `28:59` | `analytical` | `offspring [seed]` | `seed [offspring]` | Strict `glossary_pentateuch.json` `H2233` (`זֶרַע`) `OAV` lock ordering, harmonizing with `30:6` and `30:19`. |
| 5 | `29:28` | `literary` | `but the things revealed belong to us and to our children forever, that we may do all the words of this law.` | `but the revealed things belong to us and to our children forever, so that we may carry out all the words of this law.` | Clean-room originality refinement removing a 12-word ESV/NRSV verbatim echo (`belong to us and to our children forever, that we may do all the words of this law`) while aligning with `OLV` `carry out` in `28:1, 13, 15; 29:8`. |
| 6 | `30:1` | `dynamic` | `where Yahweh your God has scattered you,` | `where Yahweh your God has driven you,` | Preserves the exact lexical distinction between `נָדַח` (H5080, *drive out / banish*, `30:1, 4`) and `פּוּץ` (H6327, *scatter*, `30:3`); aligns with `OLV` `30:1` and `ODV` `30:4`. |
| 7 | `30:12` | `literary` | `that you should say,` | `so that you would say,` | Clean-room freshness refinement removing extended ESV/RSV verbatim overlap on `לֵאמֹר` while maintaining natural formal equivalence. |
| 8 | `30:13` | `literary` | `that you should say,` | `so that you would say,` | Mirrors `30:12` refinement for clean-room originality and internal cadence consistency. |
| 9 | `30:17` | `dynamic` | `and you let yourselves be led astray` | `and you let yourself be led astray` | Fixes a 2ms→2mp pronoun slip; MT `30:17` (`לְבָבְךָ ... תִשְׁמָע ... וְנִדַּחְתָּ ... וְהִשְׁתַּחֲוִיתָ ... וַעֲבַדְתָּם`) is strictly 2ms throughout. |

---

## 3. Hard-Lock & Critical Alert Verification Matrix

### 3.1 All Three Masoretic *Ketiv/Qere* Hard Locks
- **`DEU 28:27` (`ובעפלים` / `וּבַטְּחֹרִים`):** Primary tiers follow *Qere* (`OAV`: `tumors [hemorrhoids]`; `OLV`/`ODV`: `tumors`). `exegetical_note` explicitly documents *Ketiv* `ובעפלים`, *Qere* `וּבַטְּחֹרִים`, `b. Megillah 25b`, SP `ובעפלים`, Swete LXX `28:27` `ἕλκει Αἰγυπτίῳ εἰς τὴν ἕδραν`, and `4Q34` (`4QDeutᵍ`). **PASS.**
- **`DEU 28:30` (`ישגלנה` / `יִשְׁכָּבֶנָּה`):** Primary tiers follow *Qere* (`OAV`/`OLV`: `shall lie with her`; `ODV`: `will sleep with her`). `exegetical_note` explicitly documents *Ketiv* `ישגלנה`, *Qere* `יִשְׁכָּבֶנָּה`, `b. Megillah 25b`, SP `ישכבנה`, Swete LXX `28:30` `ἕξει αὐτήν`, and `4Q30` (`4QDeutᶜ`). **PASS.**
- **`DEU 29:22` (`וצביים` / `וּצְבוֹיִם`):** Primary tiers follow *Qere* (`Zeboiim`). `exegetical_note` explicitly documents *Ketiv* `וצביים`, *Qere* `וּצְבוֹיִם`, SP `וצבאים`, and Swete LXX `29:23` (`Σεβωείμ`, stored in `ch_29.json` slot 23 under the `+1` offset). **PASS.**

### 3.2 Critical Data, Morphology, LXX Offset & Theological Checks
- **3-Token Verses (`28:5`, `28:17`):**
  - `28:5`: `OAV` 10w (`3.33`), `OLV` 9w (`3.00`), `ODV` 9w (`3.00`) — exact fidelity, well inside `[0.85, 4.20]`. **PASS.**
  - `28:17`: `OAV` 10w (`3.33`), `OLV` 9w (`3.00`), `ODV` 9w (`3.00`) — exact fidelity, well inside `[0.85, 4.20]`. **PASS.**
- **`28:31#6` `מִמֶּנּוּ` (`Sp1cp` mis-tag):** Translated accurately as 3ms (`OAV`: `from it`; `OLV`: `of it`; `ODV`: `any of it`) and documented in `exegetical_note`. **PASS.**
- **`28:32#13` `לְאֵל יָדֶךָ` (`H410` idiom):** Translated accurately as `power` (`OAV`/`OLV`: `no power in your hand`; `ODV`: `completely powerless to do anything`) with zero false deity rendering. **PASS.**
- **All 16 Pausal `Sp2fs` Tokens (`ch_28`: 15× across 12 vv; `ch_29`: 1× at `29:12#13`):** All rendered accurately as 2ms (*you [sg.]* / *you*) and documented in notes. **PASS.**
- **`28:69` (`Eng/LXX 29:1`) Empty Swete LXX:** Verified `has_lxx_text: false` in `data/ot/DEU/ch_28.json`. `exegetical_note` accurately explains the chapter-boundary shift, quotes actual Swete LXX `ch_29.json` slot 1 (`Οὗτοι οἱ λόγοι τῆς διαθήκης οὓς ἐνετείλατο Κύριος Μωσῇ στῆσαι τοῖς υἱοῖς Ἰσραὴλ ἐν γῇ Μωάβ, πλὴν τῆς διαθήκης ἧς διέθετο αὐτοῖς ἐν Χωρήβ`), and flags the whole-chapter `+1` offset in `ch_29`. **PASS.**
- **`ch_29` Whole-Chapter `+1` Swete LXX Offset:** Automated accent-exact cross-check verified every single Swete LXX citation in `ch_29.json` against `data/ot/DEU/ch_29.json` slot `v+1` (zero misaligned verse citations; `29:28` accurately notes LXX `29:29` is absent from `ch_29.json`). **PASS.**
- **`29:19#9` & `29:26#2` `אַף` (`HTa` mis-tag → `H639` `anger`):** Both translated as **`anger`** across all 3 tiers (`OAV`, `OLV`, `ODV`) and documented in `exegetical_note`. **PASS.**
- **`29:28` (`Eng 29:29`) *Secret Things* & 11 *Puncta Extraordinaria*:** Verified directly in `data/ot/DEU/ch_29.json` Unicode codepoints: token #5 `לָׄנׄוּׄ` carries 3 `U+05C4` upper dots, token #6 `וּׄלְׄבָׄנֵׄיׄנׄוּׄ` carries 7 `U+05C4` upper dots (**10 digitally encoded**), and token #7 `עַד` lacks the 11th dot in WLC/OSHB digital encoding (classical Masoretic count = 11). Note states both counts with exact precision. **PASS.**
- **6 *Qere Perpetuum* `הִוא`/`הַהִוא` Tokens (`29:21#17`, `29:26#5`, `30:11#10`, `30:11#14`, `30:12#3`, `30:13#4`):** All accurately translated (`that`/`it`) and documented. **PASS.**
- **Pentateuch Glossary & `LEV 26` Harmonization:** Checked `28:12` (timely rain), `28:7, 25` (`defeated`/`struck-down`), `28:22` (`wasting disease and fever`), `28:23` (bronze heavens / iron earth inversion preserved!), `28:53` (`flesh of your sons and [your] daughters`), `28:65` (`trembling heart, failing eyes, and a languishing soul`), `30:6` (`circumcise your heart`), `30:11–14` (`not too hard ... very near you ... in your mouth and in your heart`, Rom 10:6–8, LXX `+ hands`), `30:15–20` (`life and good, death and evil` / `choose life`). **PASS.**
- **Corpus-Verified Hapax / Rare-Word Claims:** All 24 Strong’s occurrence claims checked directly across all 39 OT books in `data/ot/` (`H618` 2×, `H4045` 1×, `H7829` 2×, `H6920` 2×, `H1816` 1×, `H2746` 1×, `H2628` 1×, `H103` 3×, `H6767` 6× [sole zoological], `H1675` 4×, `H7391` 1×, `H7988` 1×, `H4064` 2×, `H7268` 1×, `H1671` 1×, `H2775` 4× [sole medical], `H6251` 4×, `H5428` 1× Torah, `H5545` 1× DEU / 20× Torah, `H8251` 1× Torah, `H1544` 2× Torah, `H3939` 1× Torah, `H8307` 1× Torah, `H423` 14× Torah). **100% verified.**
- **Qumran DSS & Egyptian Papyrus Bounds (`brief_27_34.md` §8.1):** Every citation of `4QDeutᵇ (4Q29)`, `4QDeutᶜ (4Q30)`, `4QDeutᵍ (4Q34)`, `4QDeutᵏ³ (4Q38b)`, `4QDeutˡ (4Q39)`, `4QpaleoDeutʳ (4Q45)`, `1QDeutᵇ (1Q5)`, `P.Ryl. 458`, and `P.Fouad 266b` verified strictly within DJD extant bounds. **0 lacuna citations.**

---

## 4. Structural, Quote-Balance & Hygiene Verification

- **Poetry / Line Breaks:** All `117 / 117` verses are `is_poetry: false` with `0` `\n` characters.
- **Brackets, Contractions, `shall`:** `0` single `[...]` in `OLV`/`ODV`; `0` `shall` and `0` contractions in `ODV`.
- **Quotes & Typography:** `0` straight ASCII quotes (`'`/`"`); `0` digit-apostrophes; `0` stray markdown italics (`*...*` or `_word_`); chapter-level double curly quote balance verified (`ch_28`: `“=3 / ”=3`; `ch_29`: `“=3 / ”=3` [with multi-verse quote opening at `29:24` and closing at `29:27`]; `ch_30`: `“=2 / ”=2`).
- **Word-Count Ratios:** All `351` tier-verse strings fall strictly within `[0.85, 4.20]`.
- **Boundary Integrity:** Only `DEU/ch_28.json`, `DEU/ch_29.json`, and `DEU/ch_30.json` were modified; `auditor_model` remains `""` on all 3 chapters.
- **Final Pipeline Gate:**
  - `export_bible.audit_ot_chapter('DEU', 28, ...)` → `([], [])` (**0 errors, 0 warnings**)
  - `export_bible.audit_ot_chapter('DEU', 29, ...)` → `([], [])` (**0 errors, 0 warnings**)
  - `export_bible.audit_ot_chapter('DEU', 30, ...)` → `([], [])` (**0 errors, 0 warnings**)
