# Audit Log: 1 Corinthians Chapters 1–8 (`1CO 1–8`)

- **Pass 1 Translator:** `Gemini Neon (XHigh)` (Chs. 1–4) / `Gemini Neon (High)` (Chs. 5–8)
- **Pass 2 Auditor:** `Gemini Helium (High)`
- **Scope:** 8 chapters, 177 verses, 31 pericopes (`ch_01.json`–`ch_08.json`)
- **Base Text & Authorities:** SR-GNT (`data/nt/1CO/ch_01..08.json`, 102 Byzantine diff flags), `CHARTER.md`, `data/nt/glossary_pauline.json` (55 locked Pauline lemmas)
- **Total Revisions Applied:** **61** targeted edits (Ch 1: 7, Ch 2: 7, Ch 3: 14, Ch 4: 7, Ch 5: 5, Ch 6: 5, Ch 7: 14, Ch 8: 2)

---

## 1. Automated & Hard-Gate Verification (Post-Audit)

| Gate / Check | Result |
|---|---|
| JSON validity & canonical key order | PASS (`book_code`, `chapter`, `translator_model`, `auditor_model`, `pericopes`, `verses`) |
| Verse count & pericope coverage | PASS — 177 / 177 verses, 0 gaps/overlaps |
| `byzantine_only` flag parity | PASS — 177 / 177 exact match |
| Single inline brackets `[...]` in `OLV`/`ODV` | PASS — 0 violations |
| Straight ASCII quotes (`'`, `"`) anywhere | PASS — 0 violations |
| Balanced curly quotes (`“…”`, `‘…’`) | PASS — 0 violations |
| `OAV` word ratio (`0.65x–2.85x`) | PASS — min `0.86x` (6:14), max `2.00x` (7:18), avg `1.28x` |
| `OLV` word ratio (`0.65x–2.85x`) | PASS — min `0.94x` (1:25), max `2.17x` (7:23), avg `1.44x` |
| `ODV` word ratio (`0.65x–2.85x`) | PASS — min `0.85x` (2:3), max `2.25x` (6:8), avg `1.63x` |
| Dropped Greek particles (`γάρ`, `οὖν`, `ἀλλά`, `μέν`, `δή`, `ἄρα`, `ὥστε`) | PASS — 0 drops across 104 checked tokens |
| Pauline glossary token consistency in `OAV` | PASS — 0 real drifts across 173 checked tokens |
| Byzantine textual variants documented in notes | PASS — 97 substantive diffs noted explicitly; remaining 5 (`6:7`, `6:12`, `7:6`, `7:21`, `8:3`) are apostrophe/punctuation styling only |

---

## 2. Targeted Exegetical & Text-Critical Verification Checklist

| Reference | Focus | Verified Status |
|---|---|---|
| `1CO 1:9` | `κοινωνία` | PASS — `fellowship [partnership]` (OAV), `fellowship` (OLV), `shared life and partnership` (ODV) |
| `1CO 1:30` | `ἀπολύτρωσις` | PASS — `redemption [ransoming-release]` (OAV), `redemption` (OLV), `complete liberation` (ODV); OLV updated to mirror SR word order `σοφία ἡμῖν` |
| `1CO 2:1` | SR `μυστήριον` vs. Byz `μαρτύριον` | PASS — all tiers translate `mystery` (SR-GNT); note cites `𝔓46vid, ℵ*, A, C` vs. Byz + `B, D, G`; OLV de-echoed |
| `1CO 3:1–3` | SR `σαρκίνοις` vs. `σαρκικοί` | PASS — sharpened in OLV as well as OAV (`fleshy people` in 3:1 vs. `governed by the flesh / fleshly` in 3:3); Byz assimilation noted |
| `1CO 4:1–2` | `οἰκονόμος` | PASS — `stewards [household-managers]` (OAV), `stewards` (OLV/ODV); `4:2` OLV reflects SR `Ὧδε λοιπόν` |
| `1CO 4:6` | SR `Μὴ ὑπὲρ ἃ γέγραπται` | PASS — omits Byz `φρονεῖν`, retains plural `ἃ`; OAV corrected to preserve 2nd-person plural `φυσιοῦσθε` (`you may not be puffed-up`) |
| `1CO 4:15` | `παιδαγωγός` | PASS — `custodians [child-guardians]` (OAV), `guardians` (OLV/ODV) |
| `1CO 6:11` | `δικαιόω / ἁγιάζω` | PASS — `were-sanctified ... were-declared-righteous` (OAV), `were sanctified ... were justified` (OLV), `set apart as God’s holy people ... put right with God` (ODV); OLV de-echoed |
| `1CO 6:20` | Shorter SR ending | PASS — ends at `ἐν τῷ σώματι ὑμῶν` (omits Byz liturgical expansion, documented in note); OAV `δή` tightened to `indeed` |
| `1CO 8:6` | `is_poetry: true` Shema | PASS — balanced 4-line poetic couplet in `OLV` matching `PHP 2:6` / `COL 1:15` hanging-indent house style |
| `ἀδελφοί` | Inclusive plural / literal singular | PASS — all 10 plural address occurrences: `brothers` (OAV) / `brothers and sisters` (OLV/ODV); singular `brother` for named Sosthenes (`1:1`) and singular references (`5:11`, `6:6`, `7:12`, `7:14`, `7:15`, `8:11`, `8:13`); `6:5` OAV keeps literal `brother` |

---

## 3. Itemized Change Log (61 Edits)

### Chapter 1 (7 edits)
- **1:2 (`OLV`)** — Rephrased opening cadence to eliminate ESV/NRSV echo while preserving `sanctified` and `saints`.
- **1:6 (`ODV`)** — Replaced unanchored `our witness` with `the testimony` to match `τὸ μαρτύριον τοῦ Χριστοῦ`.
- **1:17 (`OLV`)** — Replaced verbatim ESV echo `lest the cross of Christ be emptied of its power` with `so that the cross of Christ may not be drained of its power`.
- **1:18 (`OLV`)** — De-echoed near-verbatim NIV/ESV phrasing (`For this word about the cross is folly to those who are perishing, yet to us who are being saved it is God’s power`).
- **1:25 (`OLV`)** — Replaced verbatim NIV echo with `Because God’s foolishness proves wiser than humanity’s wisdom, and God’s weakness proves stronger than humanity’s strength`.
- **1:30 (`OLV`)** — Reflected SR-GNT word order `σοφία ἡμῖν` and `τε…καί…καί` triad; broke ESV echo.
- **1:31 (`OLV`)** — De-echoed ESV/NRSV quote framing (`Whoever boasts, let him boast in the Lord`).

### Chapter 2 (7 edits)
- **2:1 (`OLV`)** — De-echoed ESV phrasing while preserving SR-GNT `μυστήριον` (`mystery`).
- **2:2 (`OLV`)** — Replaced near-verbatim NIV echo and sharpened emphatic `καὶ τοῦτον ἐσταυρωμένον` (`and him as the crucified one`).
- **2:3 (`OLV`)** — De-echoed ESV phrasing and reflected fronted emphasis of `ἐγενόμην`.
- **2:9 (`OLV`)** — Aligned citation verbs to Greek aorists (`saw`, `heard`, `conceived`) and broke ESV echo.
- **2:10 (`OLV`)** — Aligned `ἀπεκάλυψεν` to aorist `unveiled` and broke ESV echo.
- **2:12 (`OLV`)** — Preserved adversative `δέ`, aorist `ἐλάβομεν`, and broke ESV echo.
- **2:14 (`OLV`)** — Eliminated awkward pronoun shift (`such a one … he` → `him … he`).

### Chapter 3 (14 edits)
- **3:1 (`OLV`)** — Changed `people of the flesh` to `fleshy people` to preserve SR-GNT `σαρκίνοις` (`-ινος`) vs. `3:3` `σαρκικοί`.
- **3:2 (`OLV`)** — Broke ESV echo; restored Greek `ἐπότισα` (`Milk I gave you to drink`) and `ἐδύνασθε / δύνασθε` contrast.
- **3:3 (`OLV`)** — Sharpened `σαρκικοί` (`governed by the flesh` / `fleshly`), broke ESV echo, preserved locked `walking`.
- **3:5 (`OLV`)** — Broke close NIV echo and aligned closer to aorists `ἐπιστεύσατε` / `ἔδωκεν`.
- **3:7 (`OLV`)** — Broke near-verbatim ESV echo (`Therefore neither the planter nor the waterer amounts to anything…`).
- **3:8 (`OLV`)** — Removed interpretive `in purpose` gloss from `OLV` (`ἕν εἰσιν` → `stand as one`) and restored `κόπον` (`toil`).
- **3:9 (`OLV`)** — Broke NIV/NRSV echo and highlighted possessive genitives (`fellow workers belonging to God; … God’s tilled field, God’s building`).
- **3:10 (`OLV`)** — Broke close ESV echo (`as a skilled master builder I laid the foundation…`).
- **3:11 (`OLV`)** — Broke close NIV/ESV echo (`For nobody can lay another foundation beyond the one already set in place…`).
- **3:13 (`OLV`)** — Broke close ESV echo and reflected present `ὁποῖόν ἐστιν` (`of what sort each person’s work is`).
- **3:15 (`OLV`)** — Broke close ESV/NIV echo (`like someone passing through fire`).
- **3:17 (`OLV`)** — Broke close ESV/NRSV echo and aligned `ναός` to `sanctuary` matching `6:19`.
- **3:19 (`OLV`)** — Broke verbatim ESV/NIV echo of Job 5:13 and reflected hapax `ὁ δρασσόμενος` (`The one who seizes the wise in their own cunning`).
- **3:20 (`OLV`)** — Broke verbatim ESV echo and preserved `διαλογισμοί` (`reasonings`) and `μάταιοι` (`empty`).

### Chapter 4 (7 edits)
- **4:2 (`OLV`)** — Reflected SR-GNT `Ὧδε λοιπόν` (`In this case, moreover`) and broke close ESV echo.
- **4:4 (`OLV`)** — Broke close ESV/NASB echo and modernized `thereby` while retaining locked `justify`.
- **4:5 (`OLV`)** — Broke close ESV echo while preserving `ἑκάστῳ` and `βουλὰς τῶν καρδιῶν`.
- **4:6 (`OAV`)** — Restored 2nd-person plural force of `φυσιοῦσθε` (`so-that you may not be puffed-up, one on-behalf-of the one, against the other`).
- **4:7 (`OLV`)** — Broke close ESV echo.
- **4:14 (`OLV`)** — Broke close ESV echo (`I am not writing these words to shame you…`).
- **4:20 (`OLV`)** — Broke verbatim ESV echo (`stands not in mere talk, but in power`).

### Chapter 5 (5 edits)
- **5:1 (`OLV`)** — Broke close ESV echo while preserving SR-GNT elliptical relative clause.
- **5:5 (`OLV`)** — Broke verbatim NIV/ESV echo while preserving locked `saved` and SR `τοῦ Κυρίου`.
- **5:7 (`OLV`)** — Broke verbatim ESV/NIV echo, mirrored SR word order and aorist passive `ἐτύθη`, removed unanchored `lamb` (`For our Passover, Christ, was sacrificed`).
- **5:8 (`OLV`)** — Broke verbatim ESV echo and reflected present hortatory subjunctive `ἑορτάζωμεν` (`let us continually celebrate the feast`).
- **5:13 (`OLV`)** — Broke verbatim NIV echo and harmonized with `OAV` (`Drive out the wicked person`).

### Chapter 6 (5 edits)
- **6:5 (`OAV`)** — Aligned `not-even-one wise-person` to `not one wise-person`, matching SR-GNT `οὐδεὶς σοφός` rather than Byz `σοφὸς οὐδὲ εἷς`.
- **6:7 (`OLV`)** — Broke close ESV echo.
- **6:11 (`OLV`)** — Broke verbatim KJV/ESV echo (`And such were some of you` → `That is what some of you once were`) while retaining locked `sanctified` and `justified`.
- **6:18 (`OLV`)** — Broke close ESV echo (`Run from sexual immorality!`).
- **6:20 (`OAV`)** — Corrected post-imperative particle `δή` from inferential `therefore` to emphatic `indeed`.

### Chapter 7 (14 edits)
- **7:1 (`OLV`)** — Broke verbatim ESV echo (`Now as for the things you wrote about:`).
- **7:3 (`OLV`)** — Broke verbatim NIV echo and reflected SR-GNT `ὀφειλήν` + imperative `ἀποδιδότω`.
- **7:4 (`OLV`)** — Broke close ESV echo.
- **7:5 (`OLV`)** — Broke close ESV echo and reflected SR-GNT `ἦτε` (`be together again`) + aorist `σχολάσητε`.
- **7:6 (`OLV`)** — Broke verbatim NRSV/ESV blend echo (`I speak this by concession, not by command`).
- **7:8 (`OLV`)** — Broke close NIV/ESV echo and reflected `κἀγώ`.
- **7:9 (`OLV`)** — Broke verbatim ESV/NIV echo (`for marrying is better than burning with desire`).
- **7:14 (`OLV`)** — Upgraded `is made holy` to `has been sanctified` to preserve perfect passive `Ἡγίασται` and lock glossary term `sanctified`.
- **7:20 (`OLV`)** — Broke close ESV/KJV echo.
- **7:26 (`OLV`)** — Broke close ESV echo and fixed singular/plural pronoun mismatch (`a person … they` → `a person … he`).
- **7:29 (`OLV`)** — Broke verbatim ESV echo and reflected perfect passive `συνεσταλμένος ἐστίν` (`the time has been shortened`).
- **7:35 (`OLV`)** — Broke verbatim NIV/ESV echo (`undivided devotion to the Lord`) and reflected SR-GNT `εὐπάρεδρον`.
- **7:35 (`exegetical_note`)** — Added minor SR vs. Byz spelling variant `σύμφορον` / `συμφέρον` alongside `εὐπάρεδρον` / `εὐπρόσεδρον`.
- **7:40 (`OLV`)** — Broke verbatim ESV echo and preserved `μακαριωτέρα` (`more blessed`).

### Chapter 8 (2 edits)
- **8:6 (`OLV`)** — Aligned Shema couplet indentation (`  out of whom…`, `  through whom…`) with `PHP 2:6` / `COL 1:15` house style and tightened parallelism (`are all things`).
- **8:13 (`OLV`)** — Broke close ESV echo (`I will never again eat meat, so that I do not cause my brother to stumble`).
