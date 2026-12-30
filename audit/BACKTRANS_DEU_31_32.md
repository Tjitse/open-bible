# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — Deuteronomy 31–32 (`DEU 31–32`)

- **Scope:** `DEU 31–32` (`82` verses: `30` prose in ch. 31; `43` poetic + `9` prose in ch. 32 — including the complete Song of Moses, `32:1–43`).
- **Stage 1 Blind Scratch File:** `<local-path>` (produced strictly from `verse`, `is_poetry`, `OLV`, and `ODV` alone — zero Hebrew, zero `OAV`, zero `exegetical_note`, zero briefs, zero prior audit files).
- **Files Surgically Edited & Stamped:**
  - `json/ot/DEU/ch_31.json` (`2` surgical edits)
  - `json/ot/DEU/ch_32.json` (`12` surgical edits across `9` verses)
- **Total Pass 3 Surgical Edits:** **`14` edits across `11` verses** (`9` `OLV`, `5` `ODV`; `0` edits to `OAV`, `exegetical_note`, or line breaks `\n`).
- **`auditor_model` Stamp (BOTH chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Verdict:** **PASS — `0 errors, 0 warnings` on BOTH chapters (`DEU 31` & `DEU 32`).** Ready for publication.

---

## 1. Final Hard-Lock & Verification Matrix

| Gate | `DEU 31` | `DEU 32` | Status |
| :--- | :---: | :---: | :---: |
| `export_bible.audit_ot_chapter('DEU', c, src_ch, tr_ch)` | **`([], [])`** (`0` err, `0` warn) | **`([], [])`** (`0` err, `0` warn) | PASS |
| `auditor_model` | Exact 5-Pass stamp | Exact 5-Pass stamp | PASS |
| `H3068` (`src / OAV / OLV / ODV`) | **`19 / 19 / 19 / 19`** (`31:23` = `0/0/0`) | **`9 / 9 / 9 / 9`** | PASS |
| All-caps `LORD` (`OAV / OLV / ODV`) | `0 / 0 / 0` | `0 / 0 / 0` | PASS |
| Prose / Poetic Bounds & `§3.1` Cola Parity | `0` poetic / `30` prose (`0` `\n`) | **`43/43` poetic (`0` mismatches vs. `§3.1`, incl. `32:39` = `5/5/5` & `32:43` = `4/4/4`) + `9` prose (`0` `\n`)** | PASS |
| `32:22` `Sheol` Hard Lock | N/A | **`Sheol` (`3/3` tiers; `0` `hell`/`grave`)** | PASS |
| `32:13` *Ketiv/Qere* Hard Lock | N/A | **Primary tiers follow *Qere*; note retains `Ketiv` & `Qere`** | PASS |
| `32:44` `Hoshea` Lock | N/A | **`Hoshea` (`3/3` tiers)** | PASS |
| `H6697` (`צוּר`) Split (`Rock / rock / flinty rock`) | N/A | **`5 / 2 / 1` across ALL 3 tiers** | PASS |
| `export_bible.check_curly_balance` (`OAV / OLV / ODV`) | `[] / [] / []` | `[] / [] / []` | PASS |
| Straight ASCII Quotes (`"` / `'`) | `0` | `0` | PASS |
| Single `[...]` in `OLV` / `ODV` | `0 / 0` | `0 / 0` | PASS |
| `shall` / Contractions in `ODV` | `0 / 0` | `0 / 0` | PASS |
| Markdown `*` / `_` in `exegetical_note` | `0` | `0` | PASS |

---

## 2. Itemized Pass 3 Surgical Edits (`14` Edits Across `11` Verses)

| # | Ref | Tier | Before | After | Blind-Read Finding & Hebrew Basis |
| :---: | :---: | :---: | :--- | :--- | :--- |
| **1** | `DEU 31:24` | `OLV` | `in a book to the very end,` | `in a scroll to the very end,` | Stage 1 flagged `book` (`31:24`) vs. `scroll` (`31:26`) inconsistency in `OLV` for the same physical noun `סֵפֶר` (`H5612`); aligns with `31:26` `OLV` and `ODV`. |
| **2** | `DEU 31:29` | `OLV` | `you will plunge into corruption` | `you will surely plunge into corruption` | Stage 1 flagged missing infinitive-absolute emphasis in `OLV` vs. `ODV`; restores Hebrew Hiphil infinitive absolute `הַשְׁחֵת תַּשְׁחִתוּן`. |
| **3** | `DEU 32:5` | `ODV` | `to their shame they are no longer his children,` | `marred by their own defect, they are no longer his children,` | Stage 1 flagged shift from concrete `מוּמָם` (`H3971`, *their blemish/defect*) to emotional `shame`; restores concrete defect nuance while keeping distinct `ODV` register. |
| **4** | `DEU 32:20` | `OLV` | `and watch what their end turns out to be;` | `and watch what their end proves to be;` | Stage 1 flagged colloquial `"turns out to be"` inside high poetic register (`מָה אַחֲרִיתָם`). |
| **5** | `DEU 32:24` | `OLV` | `wasting famine, devouring plague,` | `wasted by famine, devoured by fiery plague,` | Stage 1 caught active `"devouring"` flattening passive `מְזֵי` / `לְחֻמֵי` and dropping fiery `רֶשֶׁף` (`H7565`). |
| **6** | `DEU 32:24` | `ODV` | `along with the venom of vipers gliding through the dust.` | `along with the venom of things that crawl in the dust.` | Stage 1 flagged over-specification (`vipers`) and softening (`gliding`) of Hebrew `זֹחֲלֵי עָפָר` (*things crawling in the dust*). |
| **7** | `DEU 32:25` | `ODV` | `the nursing infant and the gray-haired elder.` | `the nursing infant and the gray-haired old man.` | Stage 1 flagged civic-office risk in `"elder"` (`זָקֵן`) for Hebrew `אִישׁ שֵׂיבָה` (*man of gray hair*). |
| **8** | `DEU 32:32` | `OLV` | `Their vine springs from the stock of Sodom,` | `For their vine springs from the stock of Sodom,` | Stage 1 flagged omitted causal conjunction `כִּי` (`For`), present in `OAV` and `ODV`. |
| **9** | `DEU 32:34` | `OLV` | `“Do I not hold this tucked away with me,` | `“Do I not keep this stored with me,` | Stage 1 flagged overly domestic/casual `"tucked away"` for solemn cosmic judgment archive (`כָּמֻס` `H3647`). |
| **10** | `DEU 32:38` | `OLV` | `and sipped the wine from their drink offerings?` | `and drank the wine from their drink offerings?` | Stage 1 flagged dainty `"sipped"` nuance absent from plain Qal `יִשְׁתּוּ` (*drink*). |
| **11** | `DEU 32:38` | `ODV` | `and swallowed the wine from their drink offerings?` | `and drained the wine from their drink offerings?` | Stage 1 flagged awkward `"swallowed"` for wine libations while preserving distinct `ODV` diction. |
| **12** | `DEU 32:40` | `OLV` | `I raise my hand high toward heaven` | `For I raise my hand high toward heaven` | Stage 1 flagged omitted causal conjunction `כִּי` (`For`), present in `OAV` and `ODV`. |
| **13** | `DEU 32:42` | `OLV` | `the blood of fallen foes and captives,` | `the blood of slain men and captives,` | Stage 1 flagged consecutive-line `"foes"`/`"foe"` echo masking distinct Hebrew nouns `חָלָל` (*slain*) and `אוֹיֵב` (*enemy/foe*). |
| **14** | `DEU 32:42` | `ODV` | `the blood of fallen soldiers and captives,` / `the unshorn heads of enemy warriors.’”` | `the blood of the slain and captives,` / `from the unshorn heads of enemy warriors.’”` | Stage 1 flagged narrowing `"soldiers"` for `חָלָל` and omitted parallel preposition `from` (`מֵרֹאשׁ`). |

---

## 3. Notable Stage 1 Flags Verified Faithful (No Edit Needed)

- **`31:1`, `31:2`, `31:3`, `31:7`, `31:10`, `31:12–13`, `31:16`, `31:17`, `31:20`, `31:21`:** Verified accurate MT representation with clean `OLV`/`ODV` register separation.
- **`31:19`:** Plural `כִּתְבוּ לָכֶם` (*write for yourselves*) accurately reflects joint command to Moses and Joshua.
- **`31:23`:** Unexpressed 3ms subject `וַיְצַו` (Yahweh, confirmed by 1cs oath and presence promise; `0` `H3068`) accurately preserved without interpolating an extra Tetragrammaton; fully explained in `exegetical_note`.
- **`32:2`, `32:6`, `32:10`, `32:26`:** Valid, crisp lexical realizations preserving Pass 2A/2B gains.
- **`32:8`:** Primary tiers follow MT `בְּנֵי יִשְׂרָאֵל`; `4Q37` (`4QDeutʲ`) & Swete LXX documented accurately in `exegetical_note`.
- **`32:11`:** English plural `"them"` smoothly renders `גּוֹזָלָיו` (*its young*), while `OAV` and `exegetical_note` preserve MT’s shift to singular `-ēhû`.
- **`32:13`:** `OLV` keeps literal MT Qal `וַיֹּאכַל` (*feasted*), while `ODV` reflects natural dynamic smoothing (*fed him*); *Ketiv/Qere* and sole literal `flinty rock` locked cleanly.
- **`32:14–15`, `32:17`, `32:38`:** All intentional Hebrew person shifts (`3ms→2ms→3ms`, `3mp→2mp`) faithfully tracked.
- **`32:43`:** MT 4-colon tetracolon (`4/4/4`) faithfully rendered in all three tiers; `4Q44` 6-colon and Swete LXX 8-colon (`Heb 1:6; Rom 15:10`) fully documented in `exegetical_note`.

---

## 4. Final Boundary & Sign-Off Statement
- **Scope Compliance:** Strictly limited to `DEU/ch_31.json`, `DEU/ch_32.json`, Stage 1 scratch file, and this report. Zero modifications to `glossary_pentateuch.json`, `GEN–NUM`, `DEU/ch_01..30.json`, `DEU/ch_33..34.json`, `data/nt/`, or `translations/nt/`.
- **Status:** **PASS 3 COMPLETE — SIGNED OFF (`0 errors, 0 warnings`).**
