# Pass 3 — Two-Stage Blind Back-Translation Audit: Numbers 13–18 (`NUM 13–18`)

- **Scope:** `translations/ot/NUM/ch_13.json`–`ch_18.json` (6 chapters, **214 verses**, 2,949 WLC/OSHB tokens)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_13_24.md`, Pass 2A (`OT_NUM_13_18_fidelity_audit.md`), Pass 2B (`OT_NUM_13_18_literary_audit.md`)
- **Final `auditor_model` Stamp (all 6 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Pass Status:** **PASS** — `export_bible.audit_ot_chapter('NUM', ch, src, tr)` returns **`0 errors, 0 warnings`** on all 6 chapters.
- **Total Surgical Edits Applied:** **9** (`OAV = 0`, `OLV = 4`, `ODV = 5`).

---

## 1. Two-Stage Blind Protocol Execution

### Stage 1 (Strictly Blind)
- Extracted **ONLY** `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 214 verses (`NUM 13:1–18:32`) via script before reading any file in `data/ot/NUM/`, `OAV` (`analytical`), `exegetical_note`, `glossary_pentateuch.json`, `brief_13_24.md`, or prior audits.
- Drafted and locked verse-by-verse blind back-translation notes reconstructing implied Hebrew stems, voice, singular/plural, speaker/addressee, legal/offering terms, pronouns, and numerals in `scratch/num_13_18_stage1_backtrans.md`.

### Stage 2 (Adversarial Comparison)
- Compared the locked Stage 1 blind reconstructions against WLC/OSHB Hebrew tokens, `OAV`, `exegetical_note`, Swete LXX (with +1 `ch_13` & −15 `ch_17` offsets compensated), Samaritan Pentateuch (SP), verified DJD Qumran bounds (`4Q27`, `4Q23`, `2Q9`, plus non-biblical `4Q365`), and the 146-entry Pentateuch Master Glossary.
- Verified every single Pass 2A & Pass 2B fix remained intact and targeted **only genuine, source-verified meaning drift, genealogical ambiguity, number/tense drift, definiteness drift, or pronoun-antecedent mismatch** caught blindly.

---

## 2. Complete Itemized Edit Log (`9` Surgical Edits)

| # | Ref | Tier | Category | Before | After | Source / Philological Basis |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | **`14:21`** | `ODV` | Tense drift (future → present) | `and as surely as the glory of Yahweh fills the entire earth,` | `and as surely as the glory of Yahweh will fill the entire earth,` | MT Niphal *yiqtol* `וְיִמָּלֵא` is future/prophetic (`OAV`: *shall fill*; `OLV`: *shall be filled*; Swete LXX: future `ἐμπλήσει`). Restores future tense without using `shall`. |
| 2 | **`14:25`** | `OLV` | Number drift (`sg` → `pl`) | `Now the Amalekites and the Canaanites live in the valleys.` | `Now the Amalekites and the Canaanites live in the valley.` | MT `בָּעֵמֶק` is singular with definite article (`OAV`: *in the valley*). |
| 3 | **`14:25`** | `ODV` | Number drift (`sg` → `pl`) | `Since the Amalekites and the Canaanites are living in the valleys,` | `Since the Amalekites and the Canaanites are living in the valley,` | Aligns with singular MT `בָּעֵמֶק` and `OAV`/`OLV`. |
| 4 | **`14:34`** | `OLV` | Number drift (`pl` → `sg`) | `you shall bear your iniquity forty years,` | `you shall bear your iniquities forty years,` | MT `עֲוֺנֹתֵיכֶם` is plural (`OAV`: *your iniquities*; `ODV`: *your sins*), contrasting with singular `עָוֺן` in `14:18–19`. |
| 5 | **`16:1`** | `ODV` | **Major genealogical/factual ambiguity** | `Now Korah—son of Izhar, son of Kohath, son of Levi—joined with Dathan and Abiram, sons of Eliab, and On son of Peleth, all descendants of Reuben, in a rebellion.` | `Now Korah—son of Izhar, son of Kohath, son of Levi—joined with Dathan and Abiram, sons of Eliab, and On son of Peleth, who were descendants of Reuben, in a rebellion.` | Blind reading flagged `all descendants of Reuben` as falsely pulling Korah (explicitly a **Levite**!) into the Reubenite appositive `בְּנֵי רְאוּבֵן`. Dropping `all` and adding `who were` removes all genealogical ambiguity cleanly. |
| 6 | **`16:27`** | `ODV` | Noun precision & redundancy | `with their wives, their children, and their little ones.` | `with their wives, their sons, and their little ones.` | MT reads `וּנְשֵׁיהֶם וּבְנֵיהֶם וְטַפָּם` (*their wives, their sons, and their little ones*). Eliminates awkward overlap between `children` and `little ones`. |
| 7 | **`17:11`** | `OLV` | Definiteness drift | `“Take your censer, put fire on it from the altar,` | `“Take the censer, put fire on it from the altar,` | MT reads definite article `אֶת־הַמַּחְתָּה` (*the censer*, no possessive suffix; contrast `מַחְתָּתוֹ` in `16:17–18` and matches `OAV` *the censer*). |
| 8 | **`18:29`** | `ODV` | Pronoun-antecedent mismatch | `—giving the very best, the sacred portion of it.’` | `—giving the very best of them, the sacred portion.’` | Blind check caught the same `gifts` → `of it` plural-to-singular mismatch in `ODV` that Pass 2A had fixed in `OLV` `18:29`. Resolves antecedent cleanly while keeping smooth cadence. |
| 9 | **`18:30`** | `OLV` | Spurious causal connector | `Therefore you shall say to them, ‘When you have lifted off the finest part from it,` | `Then you shall say to them, ‘When you have lifted off the finest part from it,` | MT opens a second directive with simple *waw*-consecutive `וְאָמַרְתָּ אֲלֵהֶם` (not `לָכֵן` *therefore*). Matches `ODV` *Then tell them,*. |

### Notable Blind Flags Evaluated & Intentionally Retained (No Churn)
- **`13:32` / `14:37` `ODV` (`false report`):** Defensible dynamic rendering of `דִּבָּה` (*slander/defamatory report*, contradicting the grape cluster evidence).
- **`14:3` / `14:31` `ODV` (`children`):** Consistent cross-verse echo preserving the ironic reversal of `טַף` in `ODV` (while `OAV`/`OLV` keep *little ones*).
- **`14:14` `ODV` (`face to face`):** Legitimate dynamic idiom for `עַיִן בְּעַיִן` (explicitly glossed in `exegetical_note`; `OAV`/`OLV` keep *eye to eye*).
- **`14:18` `ODV` (`the iniquity of parents`):** Intentional curly-quote safeguard documented in Pass 2A/2B (`parents’` inside open nested `‘…’` fails `check_curly_balance`).
- **`16:1` `OLV` (`took men`):** Cleanest bracket-free rendering of elliptical `וַיִּקַּח קֹרַח` (zero single `[...]` in `OLV`/`ODV`).
- **`16:24, 27` `ODV` (`dwellings`):** Acceptable dynamic plural for the three named rebels (`OAV`/`OLV` preserve singular `dwelling[-place]` echoing `מִשְׁכַּן יְהוָה`).
- **`18:28` `ODV` (`from those tithes`):** Dynamically matches plural `all the tithes` in the same sentence; zero *from us*!

---

## 3. Targeted Key-Crux Verification Checklist

| Item | Verification Result (`OAV` / `OLV` / `ODV`) | Status |
| :--- | :--- | :---: |
| **`13:31#14` `מִמֶּנּוּ` (`Sp1cp`)** | *than we* across all 3 tiers | **PASS** |
| **`14:17` `H136` `אֲדֹנָי`** | *Lord* across all 3 tiers (sole in Numbers) | **PASS** |
| **`14:18` ↔ `EXO 34:6–7`** | Retained clauses harmonized; omitted 5 MT-absent clauses not inserted; LXX restores noted | **PASS** |
| **`14:36` & `16:11` K/Q** | Both follow Masoretic *Qere* across all 3 tiers; `Ketiv`/`Qere` explicitly documented in `exegetical_note` | **PASS** |
| **`15:30` `בְּיָד רָמָה`** | Defiant/high hand across all 3 tiers (`H7411` mis-tag overridden) | **PASS** |
| **`15:37–41` `צִיצִת` tassels** | *tassel(s)* + *blue cord* + `תּוּר` bookend intact | **PASS** |
| **`16:1` `וַיִּקַּח` crux** | Rendered cleanly across all 3 tiers; Swete LXX `ἐλάλησεν` documented; `ODV` Reubenite ambiguity fixed | **PASS** |
| **`16:30, 33` `H7585` `Sheol`** | Strictly **`Sheol`** in all 3 tiers; **zero** `hell` or `grave` | **PASS** |
| **`17:3` `רִקֻּעֵי פַחִים`** | *plates/sheets* (`H6341b`, overriding `bird-trap`) | **PASS** |
| **`17:11–12` `הֵחֵל` (`H2490` IV)** | *begun* (NOT *profane*); `17:11` `OLV` definite `the censer` restored | **PASS** |
| **`18:2, 4` `לָוָה` I** | *be joined* (`OAV`/`OLV`) / *join* (`ODV`), preserving Levi wordplay | **PASS** |
| **`18:19` `בְּרִית מֶלַח`** | *covenant of salt* across all 3 tiers | **PASS** |
| **`18:26, 28, 30, 32` `מִמֶּנּוּ` (3ms)** | *from it* (`OAV`/`OLV` all 4×; `ODV` `26, 30, 32` *from it*, `28` *from those tithes*); **0× `from us`** | **PASS** |
| **`18:29` `מִקְדְּשׁוֹ` / `מִמֶּנּוּ`** | Pronoun-antecedent harmony restored in both `OLV` (Pass 2A) and `ODV` (Pass 3) | **PASS** |

---

## 4. Machine Verification, Ratios & Final Stamp Summary

| Chapter | Verses | `export_bible.audit_ot_chapter` | `H3068` (`OAV`/`OLV`/`ODV`) | Ratio `OAV` | Ratio `OLV` | Ratio `ODV` | `auditor_model` Stamped |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 13`** | 33 | `0 errors, 0 warnings` | `2` (`2/2/2`) | `1.20–2.53` | `1.00–2.35` | `1.00–2.20` | **YES** |
| **`NUM 14`** | 45 | `0 errors, 0 warnings` | `23` (`23/23/23`) | `1.29–2.62` | `1.00–2.50` | `1.00–2.89` | **YES** |
| **`NUM 15`** | 41 | `0 errors, 0 warnings` | `28` (`28/28/28`) | `1.20–3.29` | `1.00–2.91` | `1.00–3.00` | **YES** |
| **`NUM 16`** | 35 | `0 errors, 0 warnings` | `18` (`18/18/18`) | `1.20–2.64` | `1.00–2.50` | `1.00–2.57` | **YES** |
| **`NUM 17`** | 28 | `0 errors, 0 warnings` | `14` (`14/14/14`) | `1.20–2.67` | `1.00–2.55` | `1.00–2.35` | **YES** |
| **`NUM 18`** | 32 | `0 errors, 0 warnings` | `16` (`16/16/16`) | `1.20–3.33` | `1.00–3.25` | `1.00–2.67` | **YES** |
| **TOTAL** | **214** | **`0 errors, 0 warnings`** | **`101` (`101/101/101`)** | **`1.20–3.33`** | **`1.00–3.25`** | **`1.00–3.00`** | **`6 / 6`** |

### Additional Hard-Gate Confirmations
- **All-caps `LORD`:** `0×` across `OAV`, `OLV`, `ODV`
- **Single `[...]` in `OLV`/`ODV`:** `0×`
- **Straight ASCII quotes (`'`/`"`):** `0×` across all 3 tiers and all 214 `exegetical_note` fields
- **Curly-quote balance (`export_bible.check_curly_balance`):** `100%` balanced across all 6 chapters × 3 tiers AND all 214 `exegetical_note` fields
- **Stray markdown (`*`/`_`):** `0×` across all 3 tiers and all 214 `exegetical_note` fields
- **`ODV` style gates (`\bshall\b`, English contractions):** `0×`
- **Glossary (`data/ot/glossary_pentateuch.json`):** Untouched (`146` entries)
- **Protected directories (`data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`):** Untouched

---

## 5. Files Modified & Created
- **Modified (edits + final `auditor_model` stamp):**
  - `json/ot/NUM/ch_13.json` (0 edits, stamped)
  - `json/ot/NUM/ch_14.json` (4 edits, stamped)
  - `json/ot/NUM/ch_15.json` (0 edits, stamped)
  - `json/ot/NUM/ch_16.json` (2 edits, stamped)
  - `json/ot/NUM/ch_17.json` (1 edit, stamped)
  - `json/ot/NUM/ch_18.json` (2 edits, stamped)
- **Created:**
  - `audit/BACKTRANS_NUM_13_18.md`
