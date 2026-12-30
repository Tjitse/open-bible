# Pass 2A Fidelity Audit Report — Jonah (`JON` 1–4) & Nahum (`NAM` 1–3)

**Scope:** `7` chapters · `95` verses (`JON 1–4`: `48` vv · `NAM 1–3`: `47` vv)  
**Base Text:** Masoretic Text (Westminster Leningrad Codex / `openscriptures/morphhb`, CC BY 4.0)  
**Secondary Witness:** Swete Septuagint (`1909–1930`; `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` verified directly for `Nah.1:15` + `Nah.2:1` split)  
**Glossary Lock:** `data/ot/glossary_minor_prophets.json`  
**`auditor_model`:** `""` (left blank across all `7` chapters for Pass 3)

---

## 1. Automated Gate Verification (Post-Edit)

| Check | `JON` (`1–4`) | `NAM` (`1–3`) | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter` | `JON 1–4`: `([], [])` | `NAM 1–3`: `([], [])` | PASS (`7/7`) |
| `verify_minor_prophets.verify_book` | `0` non-auditor issues, `0` warnings (`4` expected `missing auditor_model`) | `0` non-auditor issues, `0` warnings (`3` expected `missing auditor_model`) | PASS |
| `H3068` (`יהוה`) lock | `26/26` (`YHWH` OAV · `Yahweh` OLV/ODV · `0` `LORD`) | `13/13` (`YHWH` OAV · `Yahweh` OLV/ODV · `0` `LORD`) | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (`Sheol`) | `1/1` (`JON 2:3 [EV 2:2]` across all 3 tiers) | `0` | PASS |
| Prose vs. Poetry | `40` prose (`0` `\n`) · `8` poetry (`2:3–10`, exact `\n` parity) | `1` prose (`1:1`, `0` `\n`) · `46` poetry (`1:2–3:19`, exact `\n` parity) | PASS |
| *Ketiv/Qere* | `0/0` | `4/4` (`1:3`, `2:1`, `2:6`, `3:3`; primary follows *Qere*, notes cite both) | PASS |
| `[EV ...]` Versification Tags | `JON 2:1–11` tagged `[EV 1:17]` & `[EV 2:1..10]` | `NAM 2:1–14` tagged `[EV 1:15]` & `[EV 2:1..13]` | PASS |
| Forbidden Lexical / Style Checks | `0` *whale*/*gourd* in main tiers | `1:2–8` acrostic documented; `2:14` & `3:5` `of Hosts` locked | PASS |
| Hygiene (ASCII quotes, curly quotes, `behold`/`shall`/contractions/`[...]` in OLV/ODV, doubled words, stray `*`/`_`, meta-language, word ratios) | `0` findings | `0` findings | PASS |
| Swete CSV vs. JSON `lxx_text` (NFC) | `48/48` identical (`0` NFC diffs) | `47/47` identical (`0` NFC diffs; `NAM 2:1` verified against CSV `Nah.1:15` + `Nah.2:1`) | PASS |

*(Note: `export_bible.check_curly_balance` flagged `8` exegetical notes—`JON 1:8, 4:2`; `NAM 1:9, 1:11, 1:14, 2:11, 3:11, 3:15`—solely due to digit possessives such as `v. 7’s`, `34:6’s`, `v. 8’s`, `Nah 1:15’s`, `2:3’s`, `v. 10’s`, `vv. 16–17’s`. Zero actual unbalanced quotes exist in any tier or note.)*

---

## 2. Swete LXX CSV Verification (`NAM 2:1 [EV 1:15]` Split)

Verified verbatim against `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`:
- **`Nah.1:14` (word ID `424201`):** ends `... ταφήν σου. ὅτι ταχεῖς` (matches `NAM 1:14` note).
- **`Nah.1:15` (word ID `424227`):** `ἰδοὺ ἐπὶ τὰ ὄρη οἱ πόδες εὐαγγελιζομένου καὶ ἀπαγγέλλοντος εἰρήνην· ἑόρταζε, Ἰούδα, τὰς ἑορτάς σου, ἀπόδος τὰς εὐχάς σου, διότι οὐ μὴ προσθήσωσιν ἔτι τοῦ διελθεῖν διὰ σοῦ εἰς παλαίωσιν.` (matches `NAM 2:1` note verbatim, NFC-normalized).
- **`Nah.2:1` (word ID `424257`):** `Συντετέλεσται, ἐξῆρται·` (matches `data/ot/NAM/ch_02.json` and `NAM 2:1` note verbatim).
- Cross-check of all quoted Greek words in `exegetical_note` across all `95` vv confirmed **0** unverified/invented Greek readings (`JON 3:3` `ἀστεῖος τῷ θεῷ` confirmed verbatim in `data/nt/ACT/ch_07.json` `7:20`; `NAM 2:6` `πορίᾳ` matches Swete CSV spelling; minor acute/grave pause differences reflect standard lexical citation vs. contextual enclitic/proclitic accents).

---

## 3. Programmatic WLC Frequency / Hapax Verification

All claimed OT counts, hapax legomena, and exclusivity claims across `JON 1–4` and `NAM 1–3` were checked programmatically against `data/ot/`:
- **Confirmed exact:** `JON` `H1419` (`14×`), `H7725` (`5×`), `H430` in ch. `3` (`6×`), `H2617` (`2×`), `H4487` (`4×`), `H8055` (`1×`), `H8057` (`1×`), `H7021` (`5×` OT, all `JON 4:6–10`), `H8367` (`4×` OT), `H5600` (`1×` OT hapax), `H6245` (`2×` OT; Hithpael `1×` hapax stem at `JON 1:6`), `H2864` (`8×` OT), `H7150` (`1×` OT hapax), `H2759` (`1×` OT hapax), plene `נָקִיא` (`2×` OT: `JON 1:14`, `JOL 4:19`); `NAM` `H430` (`1×` at `1:14`), `H804` (`1×` at `3:18`), `H5210` (`3×`), `H1100` (`2×`), `H7072` (`2×` OT), `H8529` (`1×` OT hapax), `H6393` (`1×` OT hapax), `H7477` (`1×` OT hapax), `H8264` (`6×` OT; Hithpalpel `1×` hapax stem at `NAM 2:5`), `H950` (`1×` OT hapax), `H4003` (`1×` OT hapax), `H6375` (`1×` OT hapax), `H6289` (`2×` OT), `H2614` (`2×` OT), `H6563` (`2×` OT), `H2951` (`2×` OT), `H4502` (`1×` OT hapax), `H3545` (`1×` OT hapax).
- **Confirmed unique structural claims:** `JON 1:1` (`וַיְהִי דְּבַר־יְהוָה אֶל־` opening unique among the Twelve); `NAM 1:1` (`H5612` `סֵפֶר` unique among all `15` prophetic book headings `ISA–MAL`); `JON 4:11` & `NAM 3:19` (only two prophetic books ending on an unanswered rhetorical question).
- **Glossary locks verified:** `H2617` (`חֶסֶד`) in `JON 2:9, 4:2` (`steadfast-love` / `steadfast love` / `unfailing love`); `H4853` (`מַשָּׂא`) in `NAM 1:1` (`oracle`); `H5002` + `H6635` in `NAM 2:14, 3:5` (`YHWH/Yahweh of Hosts`).

---

## 4. Itemized Surgical Edits Applied (`5` edits across `4` files)

| Ref | Field | Issue Found | Edit Applied |
|---|---|---|---|
| `JON 2:10` | `exegetical_note` | Missing `[EV 80:2]` versification tag on `Ps 80:3` (`לִישֻׁעָתָה`). | `as in Ps 3:3 [EV 3:2]; 80:3` → `as in Ps 3:3 [EV 3:2]; 80:3 [EV 80:2]` |
| `NAM 1:6` | `exegetical_note` | Slight imprecision equating unpluralized consonants `כָאֵשׁ` directly with plural `רָאשִׁים` for Swete `ἀρχάς`. | `confusing כָאֵשׁ with רָאשִׁים ‘heads/rulers’` → `confusing כָאֵשׁ with רֹאשׁ/רָאשִׁים ‘head(s)/rulers’` |
| `NAM 1:7` | `exegetical_note` | **Philological error:** wording stated Swete LXX “misreads `לְמָעוֹז` from `קָוָה` (‘wait’),” conflating the root of `מָעוֹז` (`עוז`, ‘stronghold’) with `קָוָה` (‘wait’). | Rewritten accurately: `Swete Septuagint renders לְמָעוֹז (‘as a stronghold’) as τοῖς ὑπομένουσιν αὐτόν (‘to those who wait patiently for him’), either paraphrasing freely or reflecting a Hebrew Vorlage linked to קָוָה (‘wait’).` |
| `NAM 2:10` | `exegetical_note` | **Strong’s precision error:** cited `Job 23:3` as another occurrence of `H8498` (`תְּכוּנָה`), whereas WLC/OSHB counts `H8498` `2×` (`Ezek 43:11`, `Nam 2:10`) and tags `Job 23:3` as related form `H8499`. | `elsewhere in Job 23:3; Ezek 43:11` → `also in Ezek 43:11; compare the related form H8499 in Job 23:3` |
| `NAM 3:2` | `exegetical_note` | **Lexical/Strong’s precision error:** claimed verb `דָּהַר` (`H1725`) occurs “elsewhere only in Judg 5:22”; WLC/OSHB shows verb `H1725` is a biblical hapax (`1×` at `NAM 3:2`), while `Judg 5:22` contains the cognate noun `דַּהֲרוֹת` (`H1726`, `2×`). | `rare verb דָּהַר H1725, attested elsewhere only in Judg 5:22` → `hapax verb דָּהַר H1725; cognate noun דַּהֲרוֹת H1726 appears twice in Judg 5:22` |

*(No edits were required in main-tier translations `analytical`, `literary`, or `dynamic` across all `95` verses; word-by-word fidelity against WLC Hebrew, OSHB morphology, and BDB checked cleanly.)*

---

## 5. Pass 3 Handoff Notes

- Leave `auditor_model: ""` populated only during Pass 3 sign-off.
- Two minor OSHB source-data quirks noted (not edited in `data/ot/`): `JON 1:10` tags noun `יִרְאָה` as `H3373` (BDB `H3374`, note cites `H3374` accurately); `NAM 1:5` tags `מִמֶּנּוּ` (`3ms`) as `Sp1cp` (`note` correctly clarifies `3ms`).
- All `7` chapters pass `export_bible.audit_ot_chapter` with `([], [])` and `verify_minor_prophets.verify_book` with `0` non-auditor issues and `0` warnings.
