# Wave D: Two-Stage Blind Back-Translation Audit — Acts 20–28 (`ACT 20–28`)

## Summary
- **Scope:** `translations/nt/ACT/ch_20.json` – `ch_28.json` (9 chapters, **304 verses**)
- **Methodology:** Strict two-stage blind back-translation audit:
  1. **Stage 1 (Blind English Pass):** Extracted and read only `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 304 verses—without inspecting `data/nt/ACT/`, `analytical` (`OAV`), or `exegetical_note`—flagging mechanical defects, multi-verse quote balance, awkward repetition, potential glosses, lexical drift, and any present-tense narrative verbs.
  2. **Stage 2 (Greek Verification & Surgical Fixes):** Verified every flagged passage directly against raw SR-GNT Greek tokens (`data/nt/ACT/ch_20.json`–`ch_28.json`), `OAV`, `exegetical_note`, `CHARTER.md`, and `data/nt/glossary_synoptics_acts.json`. Applied minimal, Greek-verified surgical fixes only; sound prose and clean-room diction were preserved untouched.
- **Total Edits Applied:** **16 edit replacements across 16 verses** (**17 discrete fixes**, counting the two independent Greek-syntax and lexical fixes in `ACT 26:18 OLV`).
  - `ch_20.json`: 5 | `ch_21.json`: 0 | `ch_22.json`: 1 | `ch_23.json`: 3 | `ch_24.json`: 1 | `ch_25.json`: 1 | `ch_26.json`: 3 (4 discrete fixes) | `ch_27.json`: 1 | `ch_28.json`: 1
- **Verification (`export_nt.audit_chapter`):** **0 errors, 0 warnings** across all 9 chapters (304 verses).

---

## Itemized Surgical Fixes

| # | Ref | Tier | Before | After | Greek / Glossary Rationale |
|---|-----|------|--------|-------|----------------------------|
| 1 | `ACT 20:13` | `OLV` | `..., intending himself to travel overland on foot.` | `..., preparing himself to travel overland on foot.` | Removes awkward doubled `intending ... intending` (8 words apart) rendering `μέλλοντες ... ἦν μέλλων` while preserving prospective nuance. |
| 2 | `ACT 20:27` | `ODV` | `...proclaiming to you the entire saving purpose of God.` | `...proclaiming to you the entire purpose of God.` | Removes ungrounded added modifier `saving`; Greek reads `πᾶσαν τὴν βουλὴν τοῦ Θεοῦ` (*all the counsel/purpose of God*). |
| 3 | `ACT 20:30` | `OLV` | `...uttering crooked teachings, so as to lure the disciples away behind them.` | `...uttering twisted words, so as to lure the disciples away behind them.` | `λαλοῦντες διεστραμμένα` is neuter plural substantive (*speaking distorted/twisted things*), not specifically *teachings*; closer to `OAV` (*speaking twisted [things]*). |
| 4 | `ACT 20:32` | `OLV` | `...among all who stand sanctified.` | `...among all who have been sanctified.` | Smooths strained `stand sanctified` and faithfully reflects perfect passive participle `τοῖς ἡγιασμένοις`. |
| 5 | `ACT 20:35` | `OLV` | `...by laboring thus we must come alongside the weak, calling to mind...` | `...by laboring thus we must support the weak, calling to mind...` | Replaces modern pastoral idiom `come alongside` with formal-equivalent `support` for `ἀντιλαμβάνεσθαι` (*help/support/uphold*), aligning with `OAV` and `ODV`. |
| 6 | `ACT 22:14` | `OLV` | `...and to hear a voice spoken from his lips,` | `...and to hear a voice from his mouth,` | Restores literal `mouth` for `ἐκ τοῦ στόματος αὐτοῦ` (dropping added `spoken` and euphemistic `lips`), aligning with `OAV` and `ODV`. |
| 7 | `ACT 23:12` | `ODV` | `...bound themselves under a deadly oath, swearing not to eat or drink a thing...` | `...bound themselves under a solemn curse, swearing not to eat or drink a thing...` | Eliminates internal lexical drift on `ἀναθεματίζω` (`ἀνεθεμάτισαν ἑαυτούς`, *bound under a curse*) across `23:12, 14, 21`; aligns with `23:14 ODV` (*solemn curse*). |
| 8 | `ACT 23:14` | `OLV` | `...strictly bound ourselves under a solemn oath to taste nothing...` | `...strictly bound ourselves under a solemn curse to taste nothing...` | Eliminates internal lexical drift on Hebrew-style cognate dative `Ἀναθέματι ἀνεθεματίσαμεν` (*with a curse we cursed ourselves*); aligns with `23:12 OLV` (*solemn curse*). |
| 9 | `ACT 23:24` | `ODV` | `...to provide pack animals for Paul to ride so they could deliver him safely...` | `...to provide mounts for Paul to ride so they could deliver him safely...` | Fixes contradictory English collocation `pack animals ... to ride` for `κτήνη` (*mounts / riding beasts*), aligning cleanly with `OAV` and `OLV`. |
| 10 | `ACT 24:14` | `ODV` | `...believing everything that agrees with the Law and is written in the Prophets.` | `...believing everything laid down in the Law and written in the Prophets.` | `πᾶσι τοῖς κατὰ τὸν νόμον καὶ τοῖς ἐν τοῖς προφήταις γεγραμμένοις` refers to everything written *in accordance with / laid down in* the Law, not merely statements consistent with it. |
| 11 | `ACT 25:8` | `OLV` | `...nor against the temple, nor against Caesar have I committed any offense.’` | `...nor against the temple courts, nor against Caesar have I committed any offense.’` | Restores **11/11 (100%)** internal consistency for `ἱερόν` across `ACT 20–28 OLV` (`21:26–30; 22:17; 24:6, 12, 18; 25:8; 26:21`), preserving the locked `ἱερόν` vs. `ναός` distinction. |
| 12 | `ACT 26:11` | `ODV` | `...trying to force them to renounce Christ and blaspheme.` | `...trying to force them to blaspheme.` | Removes expanded doublet `renounce Christ and`; Greek has single infinitive `ἠνάγκαζον βλασφημεῖν`. |
| 13 | `ACT 26:16` | `OLV` | `...a witness both of how you have seen me and of what I shall yet reveal to you,` | `...a witness both of what you have seen of me and of what I shall yet reveal to you,` | SR-GNT double-accusative `ὧν τε εἶδές με` denotes *the things in which / what* Paul saw of the risen Christ (`ὧν`, not `πῶς` *how*); aligns with `OAV` and `ODV`. |
| 14 | `ACT 26:18` | `OLV` | `...turning them from darkness into light and from Satan’s authority unto God, so that they may obtain forgiveness of sins and a shared inheritance among those consecrated by faith in me.”` | `...so that they may turn from darkness into light and from Satan’s authority unto God, to obtain forgiveness of sins and a shared inheritance among those sanctified by faith in me.”` | **Two distinct fixes:** (a) restores intransitive purpose syntax for `τοῦ ἐπιστρέψαι` (*so that they may turn*, Gentiles as subject, not Paul `turning them`), adjusting parallel `τοῦ λαβεῖν` to `to obtain` to avoid doubled `so that they may`; (b) aligns `ἐν τοῖς ἡγιασμένοις` (`consecrated` → `sanctified`) with `ACT 20:32`. |
| 15 | `ACT 27:24` | `OLV` | `And behold, God has graciously entrusted to you everyone sailing with you.` | `And behold, God has graciously granted to you everyone sailing with you.` | `κεχάρισταί σοι` (`χαρίζομαι`) means *graciously bestowed/granted as a favor*, not *entrusted* (stewardship); preserves thematic reversal of Festus’s `χαρίζομαι` in `25:11, 16`. |
| 16 | `ACT 28:27` | `OLV` | `and their ears hear only heavily,` | `and their ears have heard only heavily,` | Restores aorist indicative aspect of `ἤκουσαν` alongside `has grown thick` (`ἐπαχύνθη`) and `have shut` (`ἐκάμμυσαν`), matching `OAV` (*heavily they heard*). |

---

## Notable Blind Flags Verified & Deliberately Preserved
- **`ACT 21:11; 23:20; 24:27; 25:9; 26:2, 7; 28:19, 29` (`ODV`):** Confirmed intentional project-wide `ODV` contextualization of `οἱ Ἰουδαῖοι` (e.g., *Jewish leaders / authorities / accusers*, matching `ACT 17–19`), while `OLV` consistently preserves *the Jews / Jews*.
- **`ACT 20:25` (`OLV`/`ODV`):** SR-GNT reads absolute `τὴν βασιλείαν` (omitting `τοῦ Θεοῦ`); `OLV` keeps `the kingdom` while `ODV` idiomatically renders `God’s reign` (permitted by `glossary_synoptics_acts.json`).
- **`ACT 23:8` (`OLV`/`ODV`):** Three items (`resurrection`, `angel`, `spirit`) summarized as `both` faithfully reflect Luke’s Greek idiom `τὰ ἀμφότερα` (explained in `exegetical_note`).
- **`ACT 27:41` (`OLV`):** Concise `under the violent pounding` accurately follows SR-GNT `ὑπὸ τῆς βίας` without importing Byzantine `τῶν κυμάτων` (*of the waves*).
- **`ACT 28:14` (`ODV`):** `in Christ` cleanly disambiguates Christian `ἀδελφούς` from Jewish `ἀδελφῶν` in `28:21`.
- **`ACT 28:27` (`OLV`):** `and I should heal them` is idiomatic English syntax under `lest...`; `OAV` preserves future indicative `and I will heal them`.
- **Multi-verse curly quotation marks:** Mechanical check flagged single-verse imbalance in `22:14–16`, `22:19–20`, `26:15–18`, and `28:26–27`; all verified properly paired across multi-verse speeches.

---

## Mechanical, Exegetical-Note & Manuscript-Sigla Audit
- **Brackets, quotes, markdown, duplicates in `OLV`/`ODV`:** 0 single `[...]` brackets, 0 straight ASCII quotes (`"`/`'`), 0 doubled words, 0 double spaces, 0 stray markdown `*`/`_` characters.
- **`exegetical_note` audit across all 304 verses:**
  - **Stray markdown `*italic*`:** 0 found. All 22 asterisks are authentic manuscript sigla (`ℵ*`, `B*`, `C*`, `D*`, `syrʰ*`, `syrʰ**`).
  - **ASCII papyrus sigla (`P##` / `𝔓##`):** 0 found (all use Unicode superscript `𝔓ⁿⁿ`, e.g., `𝔓⁴⁸`, `𝔓⁷⁴`).
  - **Codex `D` (ends at `ACT 22:29`):** Zero erroneous citations after `22:29`; `25:2`, `27:1`, `28:1`, and `28:29` accurately record `D` as lacunose.
  - **Codex `C` (lacunose `26:19–27:16` and `28:5–31`):** `26:16` properly cites `C*` (extant through `26:18`); `26:19`, `26:22`, `26:29`, `27:1`, `28:1`, and `28:29` accurately record `C`’s exact lacuna boundaries.
  - **Codex `E` (lacunose `26:29–28:26`):** `26:29`, `27:1`, `28:1`, and `28:27` accurately mark the gap and resumption.

---

## Doctrinal, Rule 1 & Glossary Constraint Checklist
- **`ACT 20:28`:** SR-GNT `τοῦ Θεοῦ` (*the church of God*) preserved in all three tiers and documented in `exegetical_note`. ✅
- **`ACT 24:7`:** `omitted_both` notice preserved inside `[[ ... ]]` in all three tiers. ✅
- **`ACT 28:29`:** `byzantine_only: true` and text preserved inside `[[ ... ]]` in all three tiers. ✅
- **`ACT 22:4, 24:14, 24:22`:** `ὁδός` capitalized as *this Way* / *the Way* across all three tiers. ✅
- **Rule 1 (Narrative Historical Presents in `OLV`):** 0 present-tense historical presents in `OLV` narrative (`22:2` `φησίν` rendered past tense `And he said:`; `23:8` gnomic ethnographic presents properly remain present). ✅
- **`glossary_synoptics_acts.json` alignment:**
  - `ἱερόν` = `temple courts` in `OLV` (**11/11** occurrences after fixing `25:8`); `ναός` = 0 occurrences in `ACT 20–28`. ✅
  - `βασιλεία` = `kingdom` (`20:25`, `28:23`, `28:31`). ✅
  - `εὐθύς` / `εὐθέως` = `at once` / `At once` (`21:30`, `22:29`). ✅
  - `δεῖ` = `must` / `ought to` (`20:35`, `23:11`, `24:19`, `25:10`, `27:24`, `27:26`). ✅
  - `ἰδού` = `behold` (`20:22`, `20:25`, `27:24`). ✅
  - `Πνεῦμα Ἅγιον` = `Holy Spirit` in all 3 tiers (**4/4**: `20:23`, `20:28`, `21:11`, `28:25`). ✅
  - `δοῦλος` = 0 occurrences in `ACT 20–28` (cognate `δουλεύων` at `20:19` = `serving-as-a-slave` in `OAV`, explained in note). ✅
  - `μάρτυς` = `witness` / `eyewitness` (**3/3**: `22:15`, `22:20`, `26:16`, never anachronistic *martyr*). ✅

---

## Automated Verification Results (`export_nt.audit_chapter`)
```text
ACT 20: 38 verses | 0 errors, 0 warnings
ACT 21: 40 verses | 0 errors, 0 warnings
ACT 22: 30 verses | 0 errors, 0 warnings
ACT 23: 35 verses | 0 errors, 0 warnings
ACT 24: 27 verses | 0 errors, 0 warnings
ACT 25: 27 verses | 0 errors, 0 warnings
ACT 26: 32 verses | 0 errors, 0 warnings
ACT 27: 44 verses | 0 errors, 0 warnings
ACT 28: 31 verses | 0 errors, 0 warnings
TOTAL: 0 errors, 0 warnings
```
All post-edit Python assertions (JSON validity, constraint checks, `ἱερόν` 11/11 consistency, bracket/quote hygiene) passed.
