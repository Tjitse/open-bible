# Wave E2 Pass 2A: Philological & Text-Critical Fidelity Audit — Exodus 16–21 (`EXO 16–21`)

> **Scope:** 6 chapters, **167 verses** (`EXO 16`: 36 · `17`: 16 · `18`: 27 · `19`: 25 · `20`: 26 · `21`: 37)
> **Base Text & Authorities:** WLC/OSHB (`openscriptures/morphhb`, full 39-book OT dataset in `data/ot/` cross-checked), Swete Septuagint (`LXX`, 1909–1930), `data/ot/EXO/brief_16_27.md`, `data/ot/glossary_pentateuch.json` (146 locked entries), and `CHARTER.md` v2.0 (§5 OT Governance).
> **Files Audited:** `translations/ot/EXO/ch_16.json` – `ch_21.json` (all `auditor_model` fields intentionally left `""` pending Pass 3).
> **Surgical Edits Applied:** **10 edits** across **10 verses** (`ch_16`: 1 · `ch_17`: 2 · `ch_18`: 2 · `ch_19`: 1 · `ch_20`: 2 · `ch_21`: 2; **2 `dynamic`**, **8 `exegetical_note`**).
> **Post-Edit Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`EXO 16–21`).

---

## 1. Per-Chapter Summary & Gate Status

| Chapter | Verses | `H3068` (MT / OAV / OLV / ODV) | Special Divine Names | `H430` | `is_poetry` | K/Q Pairs | `Sp2fs` Mis-Tags | Edits | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 16`** | 36 | `22 / 22 / 22 / 22` | — | 1 (`16:12`) | 0 | 2 (`16:2, 7`) | 0 | **1** (`note`) | `0 err, 0 warn` |
| **`EXO 17`** | 16 | `8 / 8 / 8 / 8` | `17:15` `H3071` (`1/1/1`), `17:16` `H3050` `Yah` (`1/1/1`) | 1 (`17:9`) | **1** (`17:16`, `3/3/3`) | 0 | 0 | **2** (`note`) | `0 err, 0 warn` |
| **`EXO 18`** | 27 | `6 / 6 / 6 / 6` | — | 13 | 0 | 0 | 3 (`18:18, 19, 22`) | **2** (`note`) | `0 err, 0 warn` |
| **`EXO 19`** | 25 | `18 / 18 / 18 / 18` | — | 3 | 0 | 0 | 2 (`19:9, 24`) | **1** (`ODV`) | `0 err, 0 warn` |
| **`EXO 20`** | 26 | `9 / 9 / 9 / 9` | `20:5` `H410` (`אֵל`) | 12 | 0 | 0 | 1 (`20:12`) | **2** (`ODV` + `note`) | `0 err, 0 warn` |
| **`EXO 21`** | 37 | `0 / 0 / 0 / 0` | — | 2 (`21:6, 13`) | 0 | 1 (`21:8` `לא`/`לוֹ`) | 0 | **2** (`note`) | `0 err, 0 warn` |
| **TOTAL** | **167** | **`63 / 63 / 63 / 63`** | **`1× H3071`, `1× H3050`, `1× H410`** | **32** | **1** | **3** | **6** | **10** | **`0 err, 0 warn`** |

### Charter §5 & Mechanical Gate Checks (Post-Edit)
- **Banned Divine Names (`LORD` / `Jehovah`):** `0` across all tiers and notes.
- **Quotes & Brackets:** `0` straight ASCII quotes (`'`/`"`); `100%` chapter-balanced curly double quotes (`“ ”`); `0` single square brackets `[...]` inside `OLV`/`ODV`.
- **Markdown / Pipeline Leaks:** `0` stray `*`/`_` or internal JSON/field references across all tiers and notes (removed leaks at `17:16` and `21:37`).
- **`ODV` Style Rules:** `0` occurrences of `shall`; `0` contractions.
- **Word Ratios (`0.85–4.20`):** `0` violations across all 167 verses × 3 tiers (including 2-token `20:13–15` and 4-token `16:30, 36`).
- **Doubled Words:** `0` accidental repeats (sole regex hit is binomial *Coturnix coturnix* in `16:13` note).
- **`auditor_model`:** `""` across `ch_16.json`–`ch_21.json` (preserved for Pass 3).
- **Schema Parity:** Confirmed `is_paragraph_start` is a source-file-only key in `data/ot/EXO/ch_*.json` (absent from `translations/ot/EXO/ch_16–23.json`).

---

## 2. Itemized Surgical Edits Applied (10 Edits)

| # | Ref | Field | Category | Defect (Before) | Verified Fix (After) | Source Verification |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **`EXO 16:7`** | `exegetical_note` | Concordance Error | `only 6× OT—here, v. 8, Gen 42:11, Num 32:32, 2 Sam 17:12, Lam 3:42` | `only 5× OT—Gen 42:11, here, v. 8, Num 32:32, and Lam 3:42; note that 2 Sam 17:12 וְנַחְנוּ is the verb נוּחַ H5117, ‘and we will settle’` | Full 39-book WLC scan: `H5168` (`נַחְנוּ`) occurs **5×** OT. `2 Sam 17:12` `וְנַחְנוּ` is parsed `Conj + Verb-Qal-Weqatal-1cp` of `נוּחַ` (`H5117`). |
| 2 | **`EXO 17:13`** | `exegetical_note` | Concordance Error | `only 2× OT: here and Job 14:10` | `only 3× OT: here, Isa 14:12, and Job 14:10` | Full 39-book WLC scan: `H2522` (`חָלַשׁ`) occurs **3×** OT, including **`Isa 14:12`** (`חוֹלֵשׁ עַל־גּוֹיִם`). |
| 3 | **`EXO 17:16`** | `exegetical_note` | Pipeline Leak | `(is_poetry: true, 3-line parity across OAV/OLV/ODV)` | `(formatted as poetry with 3-line parity across OAV/OLV/ODV)` | Removed raw JSON key/value & underscore from reader-facing apparatus. |
| 4 | **`EXO 18:4`** | `exegetical_note` | Token Count Error | `first of 4× in ch. 18 alongside vv. 8, 9, 10` | `first of 5× in ch. 18 alongside vv. 8, 9, and 10 bis` | WLC `ch_18.json` contains **5× `H5337`** (`נָצַל`): `vv. 4, 8, 9, 10 bis` (aligning with `18:10` note, which already recorded `2×`). |
| 5 | **`EXO 18:8`** | `exegetical_note` | Concordance Error | `occurring only 4× OT: here, Num 20:14, Neh 9:32, Mal 1:13` | `occurring only 4× OT: here, Num 20:14, Lam 3:5, and Neh 9:32; cf. contracted compound מַתְּלָאָה H4972 in Mal 1:13` | Full 39-book WLC scan: `H8513` (`תְּלָאָה`) occurs **4×** OT at `Exod 18:8`, `Num 20:14`, **`Lam 3:5` (`וּתְלָאָה`)**, `Neh 9:32`. `Mal 1:13` is `מַתְּלָאָה` (`H4972`). |
| 6 | **`EXO 19:18`** | `dynamic` | English Grammar | `All of Mount Sinai was billowed in smoke` | `All of Mount Sinai was billowing with smoke` | `billow` is intransitive; passive `"was billowed in smoke"` is unidiomatic English. |
| 7 | **`EXO 20:17`** | `exegetical_note` | Qumran Precision | `(4Q22 is lacunose at 20:1–17 and lacks the Gerizim addition)` | `(4Q22 is lacunose across 20:1–17 itself, though its extant transition at 20:18–19 moves directly into the Deut 5/18 expansion without SP’s sectarian Gerizim commandment)` | Resolves self-contradictory phrasing regarding `4Q22`’s lacuna at `20:1–17` vs. its extant transition into `20:18–19`. |
| 8 | **`EXO 20:25`** | `dynamic` | Lexical Fidelity | `because using an iron chisel on it will profane it.` | `because using a chisel on it will profane it.` | MT reads `חַרְבְּךָ` (*your sword / chisel / tool*) with no mention of `iron` (`בַּרְזֶל`), which is imported from `Deut 27:5` / `Josh 8:31`. |
| 9 | **`EXO 21:13`** | `exegetical_note` | Homograph Precision | `occurring only here and 1 Sam 24:12` | `occurring 2× OT in Qal as צָדָה I—here and 1 Sam 24:12; distinct from Niphal homograph צָדָה II ‘be laid waste’ in Zeph 3:6` | Full 39-book WLC scan: `H6658` appears **3×** total due to Niphal homograph `צָדָה II` (`נִצְדּוּ`) in **`Zeph 3:6`**. |
| 10 | **`EXO 21:37`** | `exegetical_note` | Pipeline Leak + Greek Subscript | `(explaining why ch_21.json records empty lxx_text here), whereas Swete LXX (22:1: Ἐὰν δέ τις κλέψη μόσχον` | `(so Septuagint editions carry no Exodus 21:37), whereas Swete LXX (22:1: Ἐὰν δέ τις κλέψῃ μόσχον` | Removes internal filename/field leak; corrects dropped iota subscript on subjunctive `κλέψῃ` (present in `data/ot/EXO/ch_22.json` v. 1 OCR; cf. `σφάξῃ` immediately following). |

---

## 3. Audit Checklist Verification

### 3.1 Divine Names & Compound Titles
- **`H3068` (`יהוה`):** Verified exact token-by-token parity across all 167 verses (`ch_16`: 22, `ch_17`: 8, `ch_18`: 6, `ch_19`: 18, `ch_20`: 9, `ch_21`: 0; total **63**).
- **`17:15` `H3071` (`יְהוָה נִסִּי`):** Both WLC tokens (`idx=6` `יְהוָה`, `idx=7` `נִסִּי`) carry `H3071`; rendered **1×** per tier (`“YHWH [Is] My Banner.”` / `“Yahweh Is My Banner.”`), transliteration in `exegetical_note`.
- **`17:16` `H3050` (`יָהּ`):** Verified **`Yah`** in `OAV`, `OLV`, and `ODV` alongside `H3068` (`YHWH` / `Yahweh`).

### 3.2 Poetic Lineation
- **`17:16` ONLY** carries `is_poetry: true` with exact **`3 / 3 / 3`** `\n`-delimited lines across `OAV` / `OLV` / `ODV`.

### 3.3 Masoretic *Ketiv / Qere* Pairs
- **`16:2`** (`וילינו` / `וַיִּלּוֹנוּ`), **`16:7`** (`תלונו` / `תַלִּינוּ`), and **`21:8`** (`לא` / `לוֹ`): All 3 follow Masoretic *Qere* across primary tiers (`CHARTER.md` §5.2) and explicitly explain both *Ketiv* and *Qere* in `exegetical_note`. **`21:8`** accurately explains both *Qere* `לוֹ` (`designated her for himself`, supported by SP & Swete LXX) and *Ketiv* `לא` (`has NOT designated her`).

### 3.4 Decalogue (`20:1–17`), Key Cruces & OSHB Traps
- **`20:13` `רָצַח`:** Strictly **`murder`** across all tiers (never `kill`). Ultra-short 2-token verses (`20:13–15`) safely inside `[0.85, 4.20]` ratio (`4w`/`5w`/`4w`).
- **`20:13–15` LXX Order:** Complete 3-way order table documented at `20:13` (MT/SP/Matt/Mark: Murder–Adultery–Theft; Swete LXX `EXO 20`: Adultery–Theft–Murder; Swete LXX `DEU 5`/Nash Papyrus/Philo/Luke/Rom/Jas: Adultery–Murder–Theft).
- **`16:15` `מָן הוּא` & `16:23` `שַׁבָּת`/`שַׁבָּתוֹן`:** Both paronomasia and first Torah Sabbath occurrences accurately rendered and annotated.
- **`16:8` `H8519` bug (`idx=18` `מַלִּינִם`):** Verified explicitly overridden and documented.
- **`Sp2fs` pausal 2ms mis-tags (`18:18` idx 9, `18:19` idx 7, `18:22` idx 20, `19:9` idx 15, `19:24` idx 9, `20:12` idx 15):** All 6 verified translated as masculine singular *you* and documented.
- **`18:17b` → `18:18a` LXX boundary shift & `21:16–17` LXX transposition:** Both accurately explained; neither falsely labeled an omission.
- **`19:5–6`:** Locked `treasured possession` (`סְגֻלָּה`), `kingdom of priests` (`מַמְלֶכֶת כֹּהֲנִים`), and first biblical adjective `קָדוֹשׁ` (`holy nation`) verified.
- **`21:6` `הָאֱלֹהִים`:** Rendered `to God [or: the judges]` (`OAV`) / `to God` (`OLV`) / `before God` (`ODV`), with full note on sanctuary tribunal, LXX `κριτήριον τοῦ θεοῦ`, Targum Onqelos, and `Deut 15:17`.
- **`21:22–25` *lex talionis*:** Balanced MT rendering (`gives birth prematurely, yet there is no serious harm`), full note covering both premature-birth and miscarriage interpretations alongside Swete LXX `μὴ ἐξεικονισμένον` / `ἐξεικονισμένον`.
- **`21:37` (= Eng/LXX `22:1`):** Versification offset accurately documented; Greek quote matches `data/ot/EXO/ch_22.json` v. 1 (with `κλέψῃ` iota subscript restored).
- **Qumran (`DSS`) Bounds:** Verified zero citations of lacunose manuscripts (`4Q14` not cited as extant in `ch. 16`, `18:13–27`, `19–21`; `4Q11` not cited as extant in `17:12–16`, `20:3–26`, `ch. 21`; `4Q22` not cited as extant in `20:1–17`, `21:8`).
- **Token-Index Citations:** All 18 explicit `token N` references checked directly against `data/ot/EXO/ch_16–21.json` — **18/18 exact matches**.
- **Strong's Occurrence Claims:** All 30+ explicit `"X× OT / Torah"` and `"first canonical occurrence"` claims checked directly against all 39 WLC books in `data/ot/` — every remaining claim verified exact after Edits #1, #2, #4, #5, and #9.

### 3.5 Minor Non-Defect Observations for Pass 2B (No Edit Applied)
- **`EXO 20:24` `ODV`:** `where I cause my name to be honored` smoothly renders Hiphil `אַזְכִּיר אֶת־שְׁמִי` (OAV/OLV preserve `remembered`); Pass 2B may keep or tighten to `proclaimed` / `invoked` if desired.
- **`EXO 21:9` `ODV`:** `all the rights of a freeborn daughter` makes the free-status contrast of `הַבָּנוֹת` explicit for contemporary readers; valid dynamic rendering.
- **`EXO 21:12` `ODV`:** Singular-antecedent `Anyone … kills them` mixes with `him` in `21:13–14`; harmless idiomatic English, left untouched to avoid churn.
- **`data/ot/EXO/ch_22.json` v. 1 (source OCR note):** Swete LXX OCR drops the iota subscript on `κλέψη` (should be `κλέψῃ`); noted for Pass 2A on `EXO 22–27`.

---

## 4. Verification Sign-Off
- **Automated `export_bible.audit_ot_chapter` (post-edit):**
  - `EXO 16: 0 errors, 0 warnings | auditor_model=''`
  - `EXO 17: 0 errors, 0 warnings | auditor_model=''`
  - `EXO 18: 0 errors, 0 warnings | auditor_model=''`
  - `EXO 19: 0 errors, 0 warnings | auditor_model=''`
  - `EXO 20: 0 errors, 0 warnings | auditor_model=''`
  - `EXO 21: 0 errors, 0 warnings | auditor_model=''`
- **Status:** **PASS 2A COMPLETE — Ready for Wave E2 Pass 2B / Pass 3.**
