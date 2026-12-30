# Pass 2A Exegetical Fidelity & Apparatus Audit — Nehemiah (`NEH`) 5–7

- **Scope:** `NEH` chapters `5, 6, 7` (`110` prose verses, `1,259` WLC/OSHB tokens; Milestone H5)
- **Target files edited:** `translations/ot/NEH/ch_05.json`, `ch_06.json`, `ch_07.json` (`auditor_model` intentionally left `""` for Pass 3)
- **Result:** **PASS** — `export_bible.audit_ot_chapter` returns `([], [])` on all `3` chapters; `13` surgical edits applied (`1` lexical-lock refinement, `1` factual Ezra 2 spelling correction, `11` public-note hygiene fixes).

---

## 1. Quantitative & Structural Lock Verification

| Chapter | Verses | WLC Tokens | `is_poetry` | `\n` | `H3068` | `H430` | `H136` | `LORD` | K/Q (v/p) | DSS/Qumran | `auditor_model` | `audit_ot_chapter` |
|---:|---:|---:|---|---:|---:|---:|---:|---:|---|---:|---|---|
| `NEH 5` | 19 | 328 | `0/19` | 0 | **1** (`5:13`) | **4** (`5:9, 13, 15, 19`) | 0 | 0 | **2/2** (`5:7, 9`) | 0 | `""` | `([], [])` |
| `NEH 6` | 19 | 305 | `0/19` | 0 | **0** | **4** (`6:10, 12, 14, 16`) | 0 | 0 | **0/0** | 0 | `""` | `([], [])` |
| `NEH 7` | 72 | 626 | `0/72` | 0 | **0** | **2** (`7:2, 5`) | 0 | 0 | **2/2** (`7:3, 52`) | 0 | `""` | `([], [])` |
| **Total** | **110** | **1,259** | **`0/110`** | **0** | **1** | **10** | **0** | **0** | **4/4** | **0** | **`""`** | **ALL PASS** |

*(Note: `5:4–5`, `5:9–11`, and `6:6–7` contain intentional multi-verse double-curly quotations opened in the first verse and closed in the final verse of the speech. Zero straight ASCII quotes, zero single `[...]` in `OLV`/`ODV`, zero stray markdown italics, zero internal filenames/meta-language after edits.)*

---

## 2. Token-by-Token & Apparatus Spot Checks

### Masoretic *Ketiv/Qere* (`4/4` Verified — Primary Tiers Follow *Qere*, Notes Cite Both)
| Ref | *Ketiv* | *Qere* (Primary Tiers) | Verified |
|---|---|---|---|
| `5:7` | `נשאים` | **`נֹשִׁים`** (`H5383` *exacting interest / acting as creditors*) | PASS |
| `5:9` | `ויאמר` | **`וָאוֹמַר`** (`1cs` *and I said*) | PASS |
| `7:3` | `ויאמר` | **`וָאֹמַר`** (`1cs` *and I said*) | PASS |
| `7:52` | `נפושסים` | **`נְפִישְׁסִים`** (*Nephishesim*) | PASS |

### Swete `LXX-B` (`2 Esdras 15–17`) Alignment & Zone 2 Shift (`7:26–27, 68–72`)
Directly verified against `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`:
- **`7:26–27`**: **Genuinely blank** in `LXX-B` (slots `287992–287993`); clean public notes explain both omissions without error.
- **`7:68`**: EV horses/mules (`EZR 2:66`) absent from WLC and blank in `LXX-B` (slot `288331`); `MT 7:68b` (*donkeys only*, `ὄνοι δισχίλιοι ἑπτακόσιοι` = `2,700`) sits in JSON `ch_07[69]` (`Swete 7:69`) and is accurately cited in the `7:68` note.
- **`7:69–72` (1-verse JSON shift)**: Zero notes mispair shifted JSON `lxx_text`!
  - `7:69` (`Swete 7:70`, `1,000` darics, `50` basins, `30` `μεχωνὼθ τῶν ἱερέων`) — PASS
  - `7:70` (`Swete 7:71`, `τοῦ ἔτους`, `20,000` gold, `2,200` silver minas) — PASS
  - `7:71` (`Swete 7:72`, `καὶ μεχωνὼθ τῶν ἱερέων ἑξήκοντα ἑπτά`) — PASS
  - `7:72` (`Swete 7:73` `καὶ ἐκάθισαν οἱ ἱερεῖς... ἐν πόλεσιν αὐτῶν`, plus closing transition in `Swete 8:1` `Καὶ ἔφθασεν ὁ μὴν ὁ ἕβδομος καὶ οἱ υἱοὶ Ἰσραὴλ ἐν πόλεσιν αὐτῶν`) — PASS

### Lexical Locks, Short Verses & Cross-Checks
- **`5:13`**: `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`); `fold-of-my-garment` (`OAV`) / `fold of my garment` (`OLV`) for `חָצְנִי` (`H2684`) — PASS.
- **`6:16`**: `H5869` *eyes* preserved in `OAV` (`in their own eyes`) and **restored in `OLV`** (`in their own eyes`, replacing `in their own estimation`; `ODV` idiomatically `lost all their confidence`) — PASS.
- **`7:2`**: Hebrew reads `שַׂר הַבִּירָה` (without `אֲשֶׁר־לַבַּיִת`, unlike `2:8`); tiers keep `commander of the fortress` / `citadel` without inserting unattested Hebrew words, while the note explicitly links `H1002` to the stronghold guarding the temple precinct in `2:8` — PASS.
- **`7:65, 69`**: `H8660` (`הַתִּרְשָׁתָא`) rendered `governor [Tirshatha]` in `OAV` and `governor` in `OLV`/`ODV`, with Persian title explained in notes — PASS.
- **Short verses (`<= 4` tokens):**
  - `7:25` (`4` tok): `OAV` `7` (`1.75`), `OLV` `5` (`1.25`), `ODV` `5` (`1.25`) — PASS.
  - `7:56` (`4` tok): `OAV` `8` (`2.00`), `OLV` `9` (`2.25`), `ODV` `9` (`2.25`) — PASS.
- **Arithmetic & rare-word spot checks:** `7:8–38` (`31` clans = `25,406`), `7:39–42` (`4,289`), `7:43–45` (`360`), `7:8–62` (`31,089`, diff from `42,360` = `11,271`; `EZR 2` itemized = `29,818`), `7:66–67` (`49,942`), `7:69–71` (`41,000` gold, `4,200` silver, `50` basins, `597` tunics), `7:46–56` (`32` clans), `7:57–59` (`10` clans), `H1479` (`1×` OT hapax, `7:3`), `H6952` (`2×` OT, `DEU 33:4; NEH 5:7`), `H908` (`2×` OT, `1KI 12:33; NEH 6:8`) — ALL VERIFIED EXACT.

---

## 3. Itemized Surgical Edits Applied (`13` Edits)

| File | Verse | Field | Change Summary |
|---|---|---|---|
| `ch_05.json` | `5:1` | `exegetical_note` | Removed internal meta-language (`328 WLC tokens` → `328 Hebrew words`; dropped `H3069, H3050, or H136` tally jargon). |
| `ch_05.json` | `5:7` | `exegetical_note` | `all three primary tiers follow Qere.` → `the translation follows the Qere.` |
| `ch_05.json` | `5:9` | `exegetical_note` | `all three primary tiers follow Qere.` → `the translation follows the Qere.` |
| `ch_05.json` | `5:13` | `exegetical_note` | Removed `OAV`, `OLV`/`ODV` codes (`analytical version` / `literary and dynamic versions`). |
| `ch_05.json` | `5:13` | `exegetical_note` | `Honors locked קָהָל` → `Uses קָהָל`. |
| `ch_06.json` | `6:1` | `exegetical_note` | Removed internal meta-language (`305 WLC tokens` → `305 Hebrew words`; cleaned `H3069, H3050` jargon). |
| `ch_06.json` | `6:16` | `literary` | **`H5869` lexical lock:** `they fell greatly in their own estimation,` → `they fell greatly in their own eyes,`. |
| `ch_06.json` | `6:16` | `exegetical_note` | `All three primary tiers follow the Masoretic vocalization (‘saw’).` → `The translation follows the Masoretic vocalization (‘saw’).` |
| `ch_07.json` | `7:1` | `exegetical_note` | Removed internal meta-language (`626 WLC tokens` → `626 Hebrew words`; cleaned `H3069, H3050` jargon). |
| `ch_07.json` | `7:3` | `exegetical_note` | `all three primary tiers follow Qere.` → `the translation follows the Qere.` |
| `ch_07.json` | `7:48` | `exegetical_note` | **Factual correction (verified vs. `data/ot/EZR/ch_02.json`):** `EZR 2:45` already spells both `לְבָנָה` and `חֲגָבָה` with final `ה` (not final `א`!). Corrected note and added `EZR 2:46` K/Q reference (`שמלי` / `שַׁלְמַי`). |
| `ch_07.json` | `7:52` | `exegetical_note` | `all three primary tiers follow Qere.` → `the translation follows the Qere.` |
| `ch_07.json` | `7:66` | `exegetical_note` | `Honors locked קָהָל` → `Uses קָהָל`. |

---

## 4. Anti-Forgery & Scope Attestation
- **Qumran / DSS citations:** `0` across all `110` verses (zero references to any authentic or forged post-2002 fragments).
- **`auditor_model`:** Left `""` across `ch_05.json`, `ch_06.json`, and `ch_07.json` pending Pass 3.
- **Files modified:** Exclusively `translations/ot/NEH/ch_05.json`, `translations/ot/NEH/ch_06.json`, `translations/ot/NEH/ch_07.json`, and this report (`exports/audit/OT_NEH_5_7_pass2a.md`).
