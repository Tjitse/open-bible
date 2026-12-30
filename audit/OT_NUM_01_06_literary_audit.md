# Wave N1 Pass 2B — Literary, Clean-Room & Register Audit: Numbers 1–6

- **Corpus / Scope:** Numbers 1–6 (`NUM 01–06`, **6 chapters, 246 verses, 3,018 WLC tokens**)
- **Governance:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/NUM/brief_01_12.md`, `data/ot/glossary_pentateuch.json` (146 locked entries)
- **Prior Pass Preserved:** `exports/audit/OT_NUM_01_06_fidelity_audit.md` — **all 7 Pass 2A `exegetical_note` fixes verified intact** (`1:52`, `3:1, 39, 40, 43, 49`, `4:14`)
- **Translator Model (preserved):** `Gemini Neon (XHigh)`
- **`auditor_model` Status:** Left empty (`""`) pending Pass 3 completion
- **Automated Gate Result (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`ch_01`–`ch_06`)
- **Surgical Edits Applied:** **44 edits total** across `NUM 02–06` (`16 OAV`, `9 OLV`, `18 ODV`, `1 exegetical_note`; `0` edits to `NUM 01`, which was already clean)

---

## 1. Edit Summary by Chapter & Tier

| Chapter | Verses | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | Summary of Surgical Improvements |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`NUM 01`** | 54 | 0 | 0 | 0 | 0 | **0** | Clean; `1:52` Pass 2A fix preserved; `1:20` vs `1:22–42` syntax distinction preserved |
| **`NUM 02`** | 34 | 16 | 0 | 1 | 0 | **17** | `OAV` `[were]` → `[are]` in verbless nominal clauses inside future command speech (`2:4,6,8,9,11,13,15,16,19,21,23,24,26,28,30,31`); `2:1 ODV` `, saying:` → ` and said:` |
| **`NUM 03`** | 51 | 0 | 3 | 4 | 0 | **7** | `OLV` `involved` → `was the care of` (`3:25,31,36`); `ODV` `, saying:` → ` and said:` (`3:5,11,14,44`) |
| **`NUM 04`** | 49 | 0 | 1 | 3 | 0 | **4** | `OLV` `these` → `them` (`4:15`); `ODV` `, saying:` → ` and said:` (`4:1,17,21`) |
| **`NUM 05`** | 31 | 0 | 0 | 6 | 0 | **6** | `ODV` `thereby` → `in doing so` (`5:6`); `belly` → `abdomen` (`5:21`); `‘Amen! Amen!’` → `‘Amen, Amen.’` (`5:22`); `, saying:` → ` and said:` (`5:1,5,11`) |
| **`NUM 06`** | 27 | 0 | 5 | 4 | 1 | **10** | `OLV` `by reason of` → `on account of` (`6:11` + note sync), `fire that is under` → `fire under` (`6:18`), `out of the basket` → `from the basket` (`6:19`); `6:25–26` Aaronic Blessing clean-room & `שׂוּם` polish (`OLV` & `ODV`); `ODV` `, saying:` → ` and said:` (`6:1,22`) |
| **TOTAL** | **246** | **16** | **9** | **18** | **1** | **44** | **`0 errors, 0 warnings` across `ch_01..06`** |

---

## 2. Itemized Surgical Edits

### 2.1 `NUM 02` (`translations/ot/NUM/ch_02.json`) — 17 Edits
- **`2:1` (`ODV`):** `, saying:` → ` and said:` (eliminates Hebraistic participial speech marker; matches `1:1`, `1:48 ODV`; ratio `9/7 = 1.29`).
- **`2:4, 6, 8, 9, 11, 13, 15, 16, 19, 21, 23, 24, 26, 28, 30, 31` (`OAV`, 16×):** `[were]` → `[are]`. Resolves Pass 2A §4 observation on verbless nominal clauses (`וּצְבָאוֹ וּפְקֻדֵיהֶם ...`, `כָּל־הַפְּקֻדִים ...`) inside Yahweh’s present/future command speech (`2:2–31`: `[shall be]`, `shall set-out`), harmonizing all 16 tribal and wing totals with `ODV` (`numbers` / `is`). Narrator summary `2:32` retains `[were]`.

### 2.2 `NUM 03` (`translations/ot/NUM/ch_03.json`) — 7 Edits
- **`3:5, 11, 14, 44` (`ODV`, 4×):** `, saying:` → ` and said:` (eliminates Hebraistic speech marker in `ODV`; ratios: `3:5, 11, 44` = `7/5 = 1.40`, `3:14` = `12/7 = 1.71`).
- **`3:25, 31, 36` (`OLV`, 3×):** ` involved ` → ` was the care of `. Replaces slightly flat/corporate `involved` with dignified formal literary phrasing for the verbless nominal clauses `וּמִשְׁמֶרֶת ...` / `וּמִשְׁמַרְתָּם ...` / `וּפְקֻדַּת מִשְׁמֶרֶת ...`.

### 2.3 `NUM 04` (`translations/ot/NUM/ch_04.json`) — 4 Edits
- **`4:1, 17, 21` (`ODV`, 3×):** `, saying:` → ` and said:` (ratios: `4:1, 17` = `9/7 = 1.29`, `4:21` = `7/5 = 1.40`).
- **`4:15` (`OLV`):** `come to carry these,` → `come to carry them,` (cleaner pronoun antecedent matching `OAV`/`ODV`).

### 2.4 `NUM 05` (`translations/ot/NUM/ch_05.json`) — 6 Edits
- **`5:1, 5, 11` (`ODV`, 3×):** `, saying:` → ` and said:` (ratios: `7/5 = 1.40` each).
- **`5:6` (`ODV`):** `and thereby breaks faith` → `and in doing so breaks faith` (removes stiff legalese/archaism `thereby` from contemporary `ODV`).
- **`5:21` (`ODV`):** `and your belly swell.` → `and your abdomen swell.` (internal *sotah* triad consistency for Hebrew `בֶּטֶן` across `5:21, 22, 27` — previously `belly` at `5:21` vs `abdomen` at `5:22, 27`).
- **`5:22` (`ODV`):** `‘Amen! Amen!’` → `‘Amen, Amen.’` (solemn judicial self-oath cadence rather than cheery exclamation marks during the curse ordeal).

### 2.5 `NUM 06` (`translations/ot/NUM/ch_06.json`) — 10 Edits
- **`6:1, 22` (`ODV`, 2×):** `, saying:` → ` and said:` (ratios: `7/5 = 1.40` each).
- **`6:11` (`OLV`):** `by reason of the dead body.` → `on account of the dead body.` (eliminates archaic legalistic commercial echo `by reason of` while staying tightly formal-equivalent to `עַל־הַנָּפֶשׁ`).
- **`6:11` (`exegetical_note`):** `‘sinned by reason of the dead body’` → `‘sinned on account of the dead body’` (keeps note aligned with revised `OLV`).
- **`6:18` (`OLV`):** `the fire that is under the sacrifice` → `the fire under the sacrifice` (removes wordy filler).
- **`6:19` (`OLV`):** `one unleavened cake out of the basket` → `one unleavened cake from the basket` (crisper literary register; eliminates verbatim ESV-style `one unleavened cake out of the basket`).
- **`6:25` (`OLV`):** `make his face shine upon you` → `make his face shine toward you` (preserves exact Hebrew preposition `אֵלֶיךָ` parallelism with `6:26` `toward you` and matches `OAV`/`KH1`/`KH2`).
- **`6:25` (`ODV`):** `smile upon you with favor` → `smile on you` (eliminates duplicated `with favor` across `6:25a` and `6:26a` and trims stacked `upon` in contemporary `ODV`).
- **`6:26` (`OLV`):** `and give you peace.”’` → `and establish peace for you.”’` (**Clean-room + lexical catch:** Hebrew verb is `שׂוּם` [`H7760`, *set, place, establish*], not `נָתַן` [*give*], forming a deliberate verbal link with `וְשָׂמוּ` [*put*] in `6:27`. Eliminates verbatim KJV/ESV/NIV/NRSV echo `and give you peace` while matching `OAV` and the existing `6:26` `exegetical_note`.)
- **`6:26` (`ODV`):** `look upon you with favor` → `look on you with favor` (smooths contemporary register alongside `6:25` `smile on you`).

---

## 3. Aaronic Blessing (`NUM 6:24–26`) — Clean-Room, Rhythm & Parity Check

| Verse | Hebrew (Tokens / Consonants) | `OAV` (Lines / Words / Ratio) | `OLV` (Lines / Words / Ratio) | `ODV` (Lines / Words / Ratio) |
| :--- | :---: | :--- | :--- | :--- |
| **`6:24`** | 3 tok / 15 cons | `“May YHWH bless you` / `and keep you;` (**2** / 7w / `2.33`) | `“May Yahweh bless you` / `and keep you;` (**2** / 7w / `2.33`) | `“May Yahweh bless you` / `and protect you;` (**2** / 7w / `2.33`) |
| **`6:25`** | 5 tok / 20 cons | `may YHWH make his face shine toward you` / `and be-gracious to you;` (**2** / 12w / `2.40`) | `may Yahweh make his face shine toward you` / `and be gracious to you;` (**2** / 13w / `2.60`) | `may Yahweh smile on you` / `and show his grace to you;` (**2** / 11w / `2.20`) |
| **`6:26`** | 7 tok / 25 cons | `may YHWH lift-up his face toward you` / `and establish for you peace [wholeness].”’` (**2** / 13w / `1.86`) | `may Yahweh lift up his face toward you` / `and establish peace for you.”’` (**2** / 13w / `1.86`) | `may Yahweh look on you with favor` / `and grant you his peace.”’` (**2** / 12w / `1.71`) |

- **`is_poetry: true`:** Strictly `6:24–26` (3 verses); all other `243` verses are `is_poetry: false` with zero `\n` breaks.
- **Line parity:** Exact **`2 / 2 / 2`** `\n` cola parity across `OAV`/`OLV`/`ODV`.
- **Clean-room status:** Dignified, rhythmic, anaphoric (`toward you` / `toward you` in `OLV`), Hebrew-exact (`שׂוּם` → `establish` linked to `6:27` `put`), free of verbatim commercial echoes (`and give you peace`, `turn his face toward you`).

---

## 4. Register, Archaism & Clean-Room Scan Results

- **Archaism gate (`OLV`/`ODV`):** **`0`** hits for `lest`, `slew`, `behold`, `befall`, `hewed`, `thereof`, `herein`, `therein`, `thereby`, `by reason of`, `now therefore` (both `5:6` `thereby` and `6:11` `by reason of` resolved).
- **Redundant `saying` markers:** **`0`** remaining in `ODV` (all 13× converted to `and said:`). `OLV` retains `saying:` strictly on formal-equivalent speech-intro formulas so all short speech-intro ratios remain **`>= 1.00`** (`2:1`, `3:5, 11, 44`, `4:1, 17, 21`, `5:1, 5, 11`, `6:1, 22` = `1.00–1.43`; `1:48` = `1.40`).
- **Kept intentionally (MT fidelity & Pentateuchal consistency):**
  - `1:20` `The descendants of Reuben` vs `1:22–42` `Of the descendants of...` reflects actual MT syntax (`וַיִּהְיוּ בְנֵי` vs `לִבְנֵי`).
  - `3:1` `Now these are the generations of Aaron and Moses...` matches `GEN 10:1, 11:27, 25:12, 25:19, 36:1` `toledot` house style.
- **`ODV` hard style gates:** **`0`** occurrences of `shall`; **`0`** contractions.

---

## 5. Hard Locks & Automated Gate Verification

- **`export_bible.audit_ot_chapter` (`ch_01..06`):** **`0 errors, 0 warnings`** on every chapter.
- **Divine names:** `H3068` = **`58` exact** (`src=58, OAV=58 YHWH, OLV=58 Yahweh, ODV=58 Yahweh`); **`0`** `LORD`/`Jehovah`; **`1× H430`** (`6:7#11` `his God`).
- **Poetry lock:** `6:24–26` (`3` vv) `is_poetry: true`, exact `2/2/2` cola parity; `243` prose vv with zero `\n`.
- **Pass 2A preservation:** All **7/7** Pass 2A `exegetical_note` fixes verified intact (`1:52`, `3:1, 39, 40, 43, 49`, `4:14`).
- **Other hard locks:** `1:16` K/Q note preserved; `5:2#9` `skin disease` (`0` `leper`/`leprosy`/`leprous`); `1:14 Deuel` vs `2:14 Reuel`; `4:18` sole `שֵׁבֶט` (`tribe`); `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes; `100%` balanced curly double & nested single quotes per chapter; `0` stray markdown `*`/`_`; `0` doubled words.
- **Word ratios across all 738 tier-verse strings:** min `0.91` (`1:54 ODV`, `10/11`), max `3.17` (`4:24 OAV`, `19/6`) — all well inside `[0.85, 4.2]`.
- **`auditor_model`:** Left empty (`""`) across all 6 chapters pending Pass 3.
