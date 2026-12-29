# Wave D: Two-Stage Blind Back-Translation Audit — Acts 1–9 (`ACT 01–09`)

- **Scope:** `translations/nt/ACT/ch_01.json` through `ch_09.json` (356 verses across 9 chapters)
- **Method:** Strict Two-Stage Blind Protocol
  1. **Stage 1 (Blind):** Extracted and read ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across `ACT 1–9` (zero access to `data/nt/ACT/`, `analytical`, or `exegetical_note`), flagging style, punctuation, spelling, theological/interpretive additions, internal lexical drift, bracket/quote hygiene, and historical-present verbs.
  2. **Stage 2 (Greek Verification):** Checked every flagged item against raw SR-GNT Greek (`data/nt/ACT/ch_01..09.json`), `analytical` (`OAV`), `exegetical_note`, `CHARTER.md`, and `data/nt/glossary_synoptics_acts.json`. Applied only genuine, Greek-verified surgical edits.
- **Total exact edits applied:** **19** (across 19 fields in 19 verses across 7 chapters: `ch_02`, `ch_03`, `ch_04`, `ch_05`, `ch_07`, `ch_08`, `ch_09`). `ch_01` and `ch_06` required **0** edits.
- **Tier breakdown:** `literary` (`OLV`) = 9 edits, `dynamic` (`ODV`) = 9 edits, `exegetical_note` = 1 edit (`analytical` = 0 edits).

---

## Itemized Surgical Fixes (Before → After + Greek Rationale)

| # | Ref | Tier / Field | Before | After | Greek & Audit Rationale |
|---:|---|---|---|---|---|
| 1 | `ACT 2:3` | `literary` (`OLV`) | `each settling upon every single one of them.` | `and one settled upon each of them.` | Removes tautological double quantifier (`each … every single one`) and accurately reflects singular Greek aorist `ἐκάθισεν` (`καὶ ἐκάθισεν ἐφʼ ἕνα ἕκαστον αὐτῶν`). |
| 2 | `ACT 2:38` | `exegetical_note` | `‘replied’ in OLV` | `‘answered’ in OLV` | Aligns note citation with the actual `OLV` verb (`Peter answered them`). |
| 3 | `ACT 3:2` | `dynamic` (`ODV`) | `worshippers` | `worshipers` | Standardizes the lone British double-`p` spelling in `ACT 1–9` to American corpus orthography. |
| 4 | `ACT 3:6` | `literary` (`OLV`) | `Yet Peter said,` | `Then Peter said,` | Removes clumsy doubled `yet` in the same sentence (`Yet Peter said, … yet what I possess`). Initial `δὲ` (`Εἶπεν δὲ Πέτρος`) is narrative continuation; `yet` is kept for the real contrast `ὃ δὲ ἔχω`. |
| 5 | `ACT 4:1` | `literary` (`OLV`) | `the captain of the temple courts,` | `the captain of the temple,` | Fixes awkward collocation for `ὁ στρατηγὸς τοῦ ἱεροῦ` while keeping `ἱερόν` distinct from `ναός` (`sanctuary`). |
| 6 | `ACT 4:2` | `dynamic` (`ODV`) | `proclaiming that in Jesus the resurrection from the dead had already begun.` | `proclaiming in Jesus the resurrection from the dead.` | Removes ungrounded interpretive/Pauline addition (`had already begun`) not present in `καὶ καταγγέλλειν ἐν τῷ Ἰησοῦ τὴν ἀνάστασιν, τὴν ἐκ νεκρῶν`. |
| 7 | `ACT 4:24` | `literary` (`OLV`) | `‘Sovereign Lord,` | `‘Sovereign Master,` | Distinguishes `Δέσποτα` from `Κύριος` (`Lord`), aligns with `LUK 2:29 OLV` and `ACT 4:24 ODV`, and avoids unintended echo of ESV/NIV/NRSV (`Sovereign Lord`). |
| 8 | `ACT 5:3` | `dynamic` (`ODV`) | `why have you let Satan fill your heart` | `why has Satan filled your heart` | Restores exact Greek agency of `Διὰ τί ἐπλήρωσεν ὁ Σατανᾶς τὴν καρδίαν σου` without theological softening/agency shift. |
| 9 | `ACT 5:5` | `dynamic` (`ODV`) | `a deep, gripping awe` | `a deep, gripping fear` | Accurately renders `φόβος μέγας` (`great fear`) in the sudden judgment narrative, distinct from reverent `awe` in `2:43`. |
| 10 | `ACT 5:11` | `dynamic` (`ODV`) | `A profound sense of awe` | `A profound fear` | Matches `φόβος μέγας` (`great fear`) and aligns internally with `ACT 5:5`. |
| 11 | `ACT 5:24` | `literary` (`OLV`) | `the captain of the temple courts` | `the captain of the temple` | Matches `ACT 4:1` fix for `ὁ στρατηγὸς τοῦ ἱεροῦ`. |
| 12 | `ACT 7:44` | `dynamic` (`ODV`) | `tabernacle of the covenant in the desert, built exactly as God instructed Moses according to the heavenly pattern he had shown him.` | `tabernacle of testimony in the desert, built exactly as God instructed Moses according to the pattern he had shown him.` | Fixes Greek lexical error (`ἡ σκηνὴ τοῦ μαρτυρίου` = *testimony/witness*, not `διαθήκη` *covenant*; eliminates echo of NIV/NLT `tabernacle of the covenant law`) and removes imported `heavenly` from Heb 8:5 (`κατὰ τὸν τύπον ὃν ἑωράκει`). |
| 13 | `ACT 7:55` | `literary` (`OLV`) | `brimming with the Holy Spirit,` | `full of the Holy Spirit,` | Fixes internal lexical drift for `πλήρης`, restoring the deliberate Lukan Stephen motif from `6:3`, `6:5`, and `6:8` (`full of`). |
| 14 | `ACT 8:23` | `dynamic` (`ODV`) | `poisoned by bitter jealousy` | `poisoned by bitterness` | Removes ungrounded narrowing (`jealousy`) absent from `Εἰς γὰρ χολὴν πικρίας` (Deut 29:18 LXX). |
| 15 | `ACT 8:31` | `literary` (`OLV`) | `‘How could I manage,` | `‘How could I,` | Removes stiff/inapt collocation `manage` in response to v. 30’s question about understanding Isaiah (`Πῶς γὰρ ἂν δυναίμην`). |
| 16 | `ACT 8:39` | `literary` (`OLV`) | `the official saw him no more,` | `the eunuch saw him no more,` | Fixes internal `OLV` drift for `ὁ εὐνοῦχος`, matching `ACT 8:27, 34, 36, 38` (`eunuch`). |
| 17 | `ACT 9:22` | `dynamic` (`ODV`) | `the Jewish leaders living in Damascus` | `the Jews living in Damascus` | Removes ungrounded narrowing (`leaders`) absent from `Ἰουδαίους τοὺς κατοικοῦντας ἐν Δαμασκῷ`. |
| 18 | `ACT 9:27` | `literary` (`OLV`) | `Yet Barnabas took him by the hand, brought him to the apostles,` | `Yet Barnabas took hold of him, brought him to the apostles,` | Removes ungrounded anatomical addition (`by the hand`) absent from `ἐπιλαβόμενος αὐτόν` (and avoids false echo of `9:8` `χειραγωγοῦντες`). |
| 19 | `ACT 9:40` | `dynamic` (`ODV`) | `Peter asked everyone to leave the room,` | `Peter sent everyone out of the room,` | Restores the authoritative force of locked glossary verb `ἐκβάλλω` (`Ἐκβαλὼν δὲ ἔξω πάντας`), matching glossary policy and the Mark 5:40 / Luke 8:54 parallel. |

---

## Notable Verified Non-Edits (Audited & Intentionally Retained)

- **`ACT 2:18`, `4:29` (`δοῦλος` / `δούλη`):** `OAV` locks `male-slaves / female-slaves` (`2:18`) and `slaves` (`4:29`); `OLV`/`ODV` use covenantal `servants` in self-designation before God, matching `glossary_synoptics_acts.json` and established Luke–Acts house usage (`LUK 2:29`, `ACT 16:17`).
- **`ACT 1:10`, `2:7`, `5:9`, `5:25`, `5:28`, `7:56`, `8:27`, `8:36`, `9:10`, `9:11` (`ἰδού`):** `OLV` cleanly follows the glossary distinction (`behold` in epiphanic/prophetic contexts `1:10, 7:56, 8:27, 9:11`; `look` in conversational speech `2:7, 5:9, 5:25, 5:28, 8:36`; idiomatic `Here I am` for `ἰδοὺ ἐγώ` in `9:10`).
- **`ACT 2:29`, `3:17`, `2:37`, `7:2` (`ἀδελφοί`):** Inclusive `brothers and sisters` applied consistently for mixed assemblies (`1:15, 16; 2:29; 3:17; 6:3; 9:30`); masculine `brothers` preserved for all-male groups/councils (`2:37` apostles, `7:2` Sanhedrin), per glossary.
- **`ACT 8:4` (`OLV`):** `proclaiming the good news of the word` retained to maintain established Acts house style (cf. `ACT 15:35 OLV`: `proclaiming the good news of the word of the Lord`).
- **`ACT 8:24`, `8:37`, `8:39` (`exegetical_note`):** Verified `syrʰ**` Harclean Syriac marginal/asterisk notation is authentic manuscript siglum formatting (not markdown italics). Verified Codex `D` lacuna notes (`8:29–10:14`) are accurately flagged in `8:31`, `8:37`, and `8:39` with zero false citations.
- **Papyrus sigla & markdown italics (`exegetical_note`):** Zero ASCII `P##` papyrus sigla, zero non-superscript `𝔓##`, and zero stray markdown `*italic*` spans found across all 356 notes in `ACT 1–9`.

---

## Doctrinal & Textual Constraints Verification

| Constraint | Result | Evidence |
|---|---|---|
| `ACT 2:27, 31` — *Hades* for `ᾅδης` (no *hell*) | **PASS** | `Hades` present and `hell` absent across `OAV`, `OLV`, and `ODV` in both `2:27` and `2:31`. |
| `ACT 8:37` — `omitted_both` inside `[[ ... ]]` | **PASS** | All three tiers bracketed in `[[ ... ]]` with full apparatus note. |
| `ACT 9:2` — `ὁδός` capitalized as *the Way* | **PASS** | `the Way` preserved in `OAV`, `OLV`, and `ODV`. |
| Charter Rule 1 — past tense for narrative historical presents in `OLV` | **PASS** | `2:38` (`φησίν` → `answered`) and `8:36` (`φησιν` → `said`) confirmed past tense; 0 narrative historical-present warnings. |
| Glossary consistency (`ἱερόν` vs `ναός`, `βασιλεία`, `εὐθύς`, `δεῖ`, `ἰδού`, `Πνεῦμα Ἅγιον`, `ὁδός`, `δοῦλος`) | **PASS** | Verified directly against SR-GNT tokens (`ναός` = 0× in `ACT 1–9`; all `ἱερόν`, `βασιλεία`, `εὐθέως`, `δεῖ`, `ἰδού`, `Πνεῦμα Ἅγιον`, `ὁδός`, `δοῦλος` compliant). |
| Typography (straight quotes, single brackets, curly-quote nesting) | **PASS** | 0 straight ASCII quotes, 0 single `[...]` brackets in `OLV`/`ODV`, perfect chapter-level curly-quote balance across all 9 chapters and all 3 tiers. |

---

## Post-Fix `export_nt.audit_chapter` Verification

| Chapter | Errors | Warnings |
|---|---:|---:|
| `ACT 01` | 0 | 0 |
| `ACT 02` | 0 | 0 |
| `ACT 03` | 0 | 0 |
| `ACT 04` | 0 | 0 |
| `ACT 05` | 0 | 0 |
| `ACT 06` | 0 | 0 |
| `ACT 07` | 0 | 0 |
| `ACT 08` | 0 | 0 |
| `ACT 09` | 0 | 0 |
| **TOTAL** | **0** | **0** |
