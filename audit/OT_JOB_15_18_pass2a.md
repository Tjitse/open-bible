# Pass 2A Fidelity Audit Report — Job (`JOB`) Chapters 15–18

- **Scope:** `JOB 15–18` (`4` chapters, `94` verses, `688` WLC/OSHB tokens)
- **Status:** **PASS** (2 surgical `OAV` precision edits applied; `auditor_model: ""` preserved for Pass 3)
- **Sources Cross-Checked:** WLC/OSHB JSON (`data/ot/JOB/ch_15..18.json`) & `sources/morphhb/wlc/Job.xml`, BDB (`sources/HebrewLexicon/BrownDriverBriggs.xml`), Swete LXX CSV (`sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`), `data/ot/glossary_wisdom.json`, `data/ot/JOB/brief_JOB.md`, full WLC OT corpus (`data/ot/*/ch_*.json`)

---

## 1. Hard Locks & Automated Gate Verification

| Check | Requirement | Verified Result |
|---|---|---|
| Prose / Poetry Split | `3` prose (`15:1, 16:1, 18:1`, `0` `\n`) / `91` poetic (exact 3-tier `\n` parity) | **PASS** (`3` prose, `91` poetic, `0` mismatches) |
| Word-Count Ratio | `0.85 <= eng_words / heb_tokens <= 4.20` | **PASS** (range `[1.00, 3.71]`) |
| Divine Names | `H3068=0` (`0` `LORD`), `H3069=0`, `H3050=0`, `H410=6`, `H433=3`, `H7706=1` | **PASS** (`H410`: `15:4,11,13,25; 16:11; 18:21`; `H433`: `15:8; 16:20,21`; `H7706`: `15:25`) |
| `Sheol` Lock (`H7585`) | `17:13` & `17:16` rendered `Sheol` across all 3 tiers (`0` `hell`/`grave` for `H7585`) | **PASS** (`2/2`; `17:1` *grave/graves/burial ground* translates `קְבָרִים` `H6913`, noted explicitly) |
| *Ketiv/Qere* (`4/4`) | `15:15, 15:22, 15:31, 16:16` follow *Qere* in main tiers & explain both *Ketiv*/*Qere* | **PASS** (`4/4` verified against `Job.xml`) |
| `16:18` `2fs` Verb | `תְּכַסִּי` (`HVpj2fs`) addressing feminine `אֶרֶץ` | **PASS** (correctly rendered and explained) |
| False `Sp2fs` Mis-Tags | `15:6, 15:11, 17:3` treated as pausal `2ms` (not `2fs`) | **PASS** (all 3 flagged in notes as masc. sg.) |
| `15:10` `כַּבִּיר` (`H3524`) | Claim `7×` in `JOB` / `10×` in OT | **PASS** (verified exact: `JOB=7, ISA=3`, total `10`) |
| `15:7` `הֲרִאישׁוֹן` | Claim *“spelled uniquely with yod”* | **PASS** (sole `ראיש` spelling of `H7223` across entire WLC OT) |
| Hapax Claims (`14` total) | Verified against full WLC OT corpus | **PASS** (`H7335, H3593, H6371, H4512, H5205, H1539, H7717, H2193, H2049, H4914, H8611, H3338, H7078, H4434` all `OT=1, JOB=1`) |
| DSS Bounds | `4Q99` (`15:8–9`), `11Q10` (from `17:14`); `0` out-of-bounds citations | **PASS** (`4Q99` cited only in `15:1,8,9`; `11Q10` cited only in `17:1,14`; `16:1` & `18:1` note no Hebrew DSS) |
| Masoretic Accents | `16:4` & `18:4` (`ole-weyored` + `athnach`), `17:1` (no `athnach`), `15:1..18:1` sole `is_paragraph_start` | **PASS** (verified directly in `Job.xml`) |
| Swete `LXX-B` Shift & Quotes | `ch 16:4–22` `-1` shift mapped to Swete CSV `16:4–23`; all quoted Greek verified verbatim | **PASS** (`71/71` Greek spans across `ch 15–18` matched CSV verbatim; `0` mismatches) |
| Hygiene Gates | `0` ASCII quotes, balanced curly `‘ ’`/`“ ”`, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language | **PASS** (`0` hygiene violations) |
| Pipeline Scripts | `export_bible.audit_ot_chapter` & `verify_wisdom.verify_range` | **PASS** — `ch 15..18`: `([], [])` each; `verify_range`: `0` non-auditor issues, `0` warnings, `auditor_model == ""` |

*(Cross-references checked against WLC `data/ot/`: `Ps 7:15 [Eng. 7:14]`, `Ps 14:3 / 53:4`, `Ps 22:8, 14`, `Ps 34:17`, `Ps 35:15`, `Ps 38:18`, `Ps 44:15`, `Ps 75:5–6`, `Deut 29:22`, `Job 14:2, 9, 18` — all accurate. Glossary locks verified for `H410, H433, H7706, H7585, H7845, H6757, H5766, H2611, H7563, H6662, H3477, H5355, H2451, H2450, H995, H3374, H1847, H6098, H3887, H8605, H6697, H4043, H5999, H2506, H3198, H5162, H7307, H5315, H216, H2822`.)*

---

## 2. Itemized Surgical Edits Applied

| Ref | Tier | Before | After | Source Rationale |
|---|---|---|---|---|
| **`JOB 15:28`** | `analytical` | `in houses no-one inhabits [lit. they do not dwell in them],` | `[in] houses no one inhabits [lit. they do not dwell in them],` | Hebrew `בָּתִּים` (`H1004`) carries no prefixed `בְּ` (matching `[in]` already bracketed before `עָרִים נִכְחָדוֹת` in line 1); brackets supplied preposition per `OAV` discipline and normalizes `no-one` → `no one`. Post-edit ratio: `27/10 = 2.70`. |
| **`JOB 17:16`** | `analytical` | `when together upon [the] dust [there is] descent [rest]?` | `if [when] together upon [the] dust [there is] descent [rest]?` | Preserves analytical transparency for Hebrew particle `אִם` (`H518`, matching `If` in `17:13`) while flagging the temporal `"when"` nuance inside brackets. Post-edit ratio: `19/8 = 2.38`. |

---

## 3. Notable Verified Watchpoints (No Edit Needed)

- **`JOB 15:23` (`H344`) & `18:12` (`H6761`):** Both Strong’s numbers cited outside the verse’s own WLC tokens explicitly document an alternate vocalization behind Swete LXX (`אַיָּה`, *vulture/kite*) and a Hebrew wordplay (`צֶלַע`, *stumbling/fall* alongside `צֵלָע`, *side*).
- **`JOB 16:4–22` Swete Shift:** Every verse in `ch 16:5–22` accurately aligns with Swete `Job 16:6–23` (CSV verified directly, including `16:22` → Swete `16:23`).
- **`JOB 16:13` (`רַבָּיו`):** Source token is properly tagged `H7228` (*archers*), matching all 3 English tiers and note.
- **`JOB 16:20` (`מְלִיצַי רֵעָי`):** Follows MT plural morphology (*scorners / friends*) while clearly laying out the alternate *intercessor* reading in the note; singular `עֵינִי` preserved in `OAV`/`OLV` and smoothed naturally to `eyes` in `ODV`.
- **`JOB 17:10` (`כֻּלָּם`):** `OAV` transparently marks `all of them [you]` while note documents the 3mp-to-2mp shift.
- **`JOB 17:1` (`קְבָרִים`):** Correctly kept distinct from `Sheol` (`H7585`) in `17:13, 16`.
- **`JOB 18:10` (`חַבְלוֹ`, `וּמַלְכֻּדְתּוֹ`):** Objective 3ms suffixes rendered idiomatically as *for him* across all 3 tiers.

---

## 4. Final Sign-Off

- `auditor_model` remains **`""`** across `translations/ot/JOB/ch_15.json` – `ch_18.json` for Pass 3.
- `export_bible.audit_ot_chapter("JOB", ch, src, tr)` returns **`([], [])`** for all 4 chapters.
- `verify_wisdom.verify_range("JOB", range(15, 19))` reports **`0` non-auditor issues**, **`0` warnings**, `poetry=91`, `sheol_ok=2`, `kq_ok=4/4`.
