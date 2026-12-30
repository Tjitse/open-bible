# Audit Log: 2 Corinthians Chapters 8–13 (`2CO 8–13`)

- **Pass 1 Translator:** `Gemini Neon (High)`
- **Pass 2 Auditor:** `Gemini Helium (High)`
- **Scope:** 6 chapters, 125 verses, 16 pericopes (`ch_08.json`–`ch_13.json`)
- **Base Text & Authorities:** SR-GNT (`data/nt/2CO/ch_08..13.json`, 82 Byzantine diff flags, 1 `byzantine_only` versification-alignment verse at `13:14`), `CHARTER.md`, `data/nt/glossary_pauline.json` (55 locked Pauline lemmas)
- **Total Revisions Applied:** **73** targeted edits (Ch 8: 7, Ch 9: 8, Ch 10: 9, Ch 11: 20, Ch 12: 20, Ch 13: 9)

---

## 1. Automated & Hard-Gate Verification (Post-Audit)

| Gate / Check | Result |
|---|---|
| JSON validity & canonical key order | PASS (`book_code`, `chapter`, `translator_model`, `auditor_model`, `pericopes`, `verses`) |
| Verse count & pericope coverage | PASS — 125 / 125 verses, 0 gaps/overlaps |
| `byzantine_only` flag parity & `[[ ... ]]` wrapping | PASS — `13:14` marked `byzantine_only: true` and wrapped in `[[ ... ]]` across all three tiers |
| Single inline brackets `[...]` in `OLV`/`ODV` | PASS — 0 violations (`[[ ... ]]` used exclusively on `13:14`) |
| Straight ASCII quotes (`'`, `"`) anywhere | PASS — 0 violations (tiers and exegetical notes) |
| Balanced curly quotes (`“…”`, `‘…’`) | PASS — 0 violations |
| `OAV` word ratio (`0.65x–2.85x`) | PASS — min `0.96x` (`8:14`), max `1.80x` (`8:13`), avg `1.27x` |
| `OLV` word ratio (`0.65x–2.85x`) | PASS — min `0.91x` (`8:2`), max `2.45x` (`11:25`), avg `1.46x` |
| `ODV` word ratio (`0.65x–2.85x`) | PASS — min `1.00x` (`8:2`), max `2.25x` (`11:30`), avg `1.68x` |
| `13:14` word ratio vs. `byzantine_text.split()` (21 tokens) | PASS — `OAV` `1.29x` (27), `OLV` `1.19x` (25), `ODV` `1.24x` (26) |
| Dropped Greek particles (`γάρ`, `οὖν`, `ἀλλά`, `μέν`, `δή`, `ἄρα`, `ὥστε`) | PASS — 0 drops (`8:17` `μέν` rendered `on-the-one-hand`) |
| Pauline glossary token consistency in `OAV` | PASS — 0 drifts across 129 checked token occurrences |
| Imperfect / Perfect verbal aspect in `OAV` | PASS — 0 flattened forms across all 32 checked imperfect/perfect tokens |
| Byzantine textual variants documented in notes | PASS — all 69 substantive diffs explicitly documented; remaining 13 (`8:5, 8, 9, 18, 20`; `9:6, 11, 14`; `11:16`; `12:8, 17`; `13:8, 11`) are apostrophe/punctuation/spacing styling only |

---

## 2. Targeted Exegetical & Text-Critical Verification Checklist

| Reference | Focus | Verified Status |
|---|---|---|
| `2CO 8–9; 12:9; 13:13` | `χάρις` (12×) | PASS — tracks grace/generosity/privilege/gratitude across chs. 8–9 (`8:1, 4, 6, 7, 9, 16, 19; 9:8, 14, 15`), Christ’s sustaining grace (`12:9`), and benediction (`13:13`); `OAV` locks `grace` (noting `[thanks]` at `8:16; 9:15`) |
| `2CO 8:4; 9:13; 13:13` | `κοινωνία` (3×) | PASS — `fellowship [partnership]` (`OAV`), `partnership` (`8:4; 9:13` `OLV`) / `fellowship` (`13:13` `OLV`), `partnering / sharing / shared fellowship` (`ODV`) |
| `2CO 10:4–5` | SR-GNT verse boundary | PASS — `λογισμοὺς καθαιροῦντες` (`tearing down arguments/reasonings`) stays at the close of `10:4` across all three tiers; notes document Byzantine shift into `10:5` |
| `2CO 12:7–10` | SR-GNT `12:9` (`δύναμις` without `μου`) | PASS — `12:7` preserves SR-GNT `διό` and continuous `κολαφίζῃ`; `12:9` omits possessive `μου` (`power reaches its fullness` / `[the] power is brought-to-completion`), preserves perfect `εἴρηκέν` and `ἐπισκηνώσῃ` (`pitch its tent`); Byzantine `δύναμίς μου ... τελειοῦται` noted |
| `2CO 13:12–14` | Versification & `byzantine_only` | PASS — `13:12` keeps both holy kiss + greetings of all saints per SR-GNT; `13:13` carries Trinitarian benediction without `Ἀμήν` per SR-GNT; `13:14` is `byzantine_only: true`, wrapped in `[[ ... ]]` across all three tiers with `Amen.`, and exegetical note explains the versification offset with `13:13` |
| `ἀδελφοί` (9×) | Inclusive plural vs. literal singular/envoys | PASS — congregational plural vocatives (`8:1; 13:11`) and Macedonian group (`11:9`): `brothers` (`OAV`) / `brothers and sisters` (`OLV`/`ODV`); singular delegates (`8:18, 22; 12:18`) and specific male envoys (`8:23; 9:3, 5`): `brother`/`brothers` across all tiers |
| `2CO 10:17` | Cross-letter alignment | PASS — `OLV` aligned to finalized `1CO 1:31` (`Whoever boasts, let him boast in the Lord.`) |

---

## 3. Itemized Change Log (73 Edits)

### Chapter 8 (7 edits)
- **8:1 (`OLV`)** — De-echoed ESV opening (`Now we make known to you, brothers and sisters, the grace of God given among the churches of Macedonia;`).
- **8:9 (`OLV`)** — De-echoed ESV cadence and reflected emphatic `ὑμεῖς` (`you yourselves might become rich`).
- **8:12 (`OLV`)** — De-echoed ESV/NRSV, dropped unanchored `already`, mirrored `πρόκειται` (`stands ready`).
- **8:14 (`OLV`)** — De-echoed ESV/NRSV (`At this present time your surplus goes toward their shortage...`).
- **8:15 (`OLV`)** — De-echoed NIV/ESV/NRSV Exod 16:18 quote and tightened to elliptical LXX wording (`Whoever had much did not have an excess, and whoever had little did not fall short.`).
- **8:16 (`OLV`)** — De-echoed ESV/NIV while preserving present participle `διδόντι` (`places`).
- **8:21 (`OLV`)** — De-echoed ESV and removed unanchored `all` before `people` (`ἀνθρώπων`).

### Chapter 9 (8 edits)
- **9:6 (`OLV`)** — De-echoed ESV and preserved `ἐπʼ εὐλογίαις` (`with blessing`) link to `9:5` `εὐλογία`.
- **9:7 (`OLV`)** — De-echoed ESV and sharpened SR-GNT perfect middle `προῄρηται` (`has resolved beforehand`).
- **9:8 (`OLV`)** — De-echoed ESV and rendered `περισσεύητε εἰς` (`overflow into`).
- **9:9 (`OLV`)** — De-echoed ESV/NIV Ps 112:9 quote and preserved aorist verbs `Ἐσκόρπισεν, ἔδωκεν` (`scattered abroad; he gave`).
- **9:10 (`OLV`)** — De-echoed ESV and dropped unanchored `for sowing` (`τὸν σπόρον ὑμῶν`).
- **9:11 (`OLV`)** — De-echoed ESV/NIV (`open-handed generosity on every side`).
- **9:12 (`OLV`)** — De-echoed ESV, sharpened `λειτουργία` (`sacred public service`) and `ὑστερήματα` (`what the saints lack`).
- **9:15 (`OLV`)** — De-echoed ESV/NIV/NASB/CSB (`indescribable gift`), rendering `ἀνεκδιηγήτῳ` as `beyond all telling`.

### Chapter 10 (9 edits)
- **10:3 (`OLV`)** — De-echoed ESV/NRSV while preserving locked `walk` and `flesh`.
- **10:4 (`OLV`)** — De-echoed ESV while maintaining SR-GNT verse boundary closing with `λογισμοὺς καθαιροῦντες`.
- **10:5 (`OLV`)** — De-echoed ESV/NRSV (`leading every thought captive into obedience to Christ`).
- **10:12 (`OLV`)** — De-echoed ESV (`Measuring themselves by themselves and weighing themselves against themselves`).
- **10:13 (`OLV`)** — De-echoed ESV/NRSV (`boast past unmeasured bounds`).
- **10:15 (`OLV`)** — De-echoed ESV and preserved `μεγαλυνθῆναι ... εἰς περισσείαν` (`magnified among you to overflowing`).
- **10:16 (`OLV`)** — De-echoed ESV (`lands lying beyond you`).
- **10:17 (`OLV`)** — De-echoed ESV and harmonized with finalized `1CO 1:31` (`Whoever boasts, let him boast in the Lord.`).
- **10:18 (`OLV`)** — De-echoed ESV (`the person proven genuine is not the one who recommends himself`).

### Chapter 11 (20 edits)
- **11:1 (`OLV`)** — De-echoed ESV (`If only you would put up with a small bit of foolishness from me`).
- **11:2 (`OLV`)** — De-echoed ESV and sharpened `Θεοῦ ζήλῳ` (`God’s own jealousy`).
- **11:3 (`OLV`)** — De-echoed ESV/NRSV and preserved SR-GNT double noun `ἁπλότητος καὶ τῆς ἁγνότητος`.
- **11:4 (`OLV`)** — De-echoed ESV and sharpened sarcasm of `καλῶς ἀνέχεσθε` (`you endure it splendidly!`).
- **11:5 (`OLV`)** — De-echoed ESV/NRSV and preserved perfect infinitive `ὑστερηκέναι` (`have fallen behind`).
- **11:6 (`OLV`)** — De-echoed ESV; replaced unanchored `polished` with `oratory`.
- **11:7 (`OAV`)** — Fixed awkward doublet `proclaimed-the-good-news of the good-news [gospel]` → `proclaimed the good-news [gospel]`.
- **11:9 (`OLV`)** — De-echoed ESV and sharpened `κατενάρκησα` (`dead weight`).
- **11:13 (`OLV`)** — De-echoed ESV (`counterfeit apostles, deceptive laborers, masquerading`).
- **11:14 (`OLV`)** — De-echoed ESV and removed redundant `himself ... himself`.
- **11:15 (`OLV`)** — De-echoed ESV, echoing `Οὐ μέγα` and `ἔργα` (`works`).
- **11:16 (`OLV`)** — De-echoed ESV (`let nobody judge me a fool`).
- **11:22 (`OLV`)** — De-echoed ESV and sharpened staccato `Κἀγώ` (`I too.`).
- **11:23 (`OLV`)** — De-echoed ESV while preserving SR-GNT order (`labors, prisons, blows, deaths`).
- **11:25 (`OLV`)** — De-echoed ESV/NRSV (`endured the rods ... open deep`).
- **11:26 (`OLV`)** — De-echoed ESV/NRSV while preserving 8-fold anaphora and inclusive `false brothers and sisters`.
- **11:27 (`OLV`)** — Replaced verbatim ESV phrasing (`through weary toil and draining labor, in frequent sleepless nights, in hunger and thirst, through repeated fastings, in cold and scant clothing.`).
- **11:28 (`OLV`)** — Replaced verbatim ESV phrasing (`there presses upon me day by day the care weighing on me for all the churches.`).
- **11:29 (`OLV`)** — De-echoed ESV/NRSV and preserved dual nuance of `πυροῦμαι` (`burning within`).
- **11:32 (`OLV`)** — Replaced verbatim ESV phrasing (`the ethnarch serving King Aretas kept watch over the city of the Damascenes, intending to seize me`).

### Chapter 12 (20 edits)
- **12:1 (`OLV`)** — De-echoed ESV; preserved `οὐ συμφέρον μέν` and `of the Lord` genitive ambiguity.
- **12:2 (`OLV`)** — De-echoed ESV (`snatched up to the third heaven`).
- **12:3 (`OLV`)** — De-echoed ESV; preserved SR-GNT `χωρίς` (`apart from`).
- **12:4 (`OLV`)** — De-echoed NIV/ESV (`unutterable words, things no human being may lawfully speak`).
- **12:5 (`OLV`)** — Aligned strictly to SR-GNT omitting possessive `μου` (`save in weaknesses` rather than `in my weaknesses`).
- **12:6 (`OLV`)** — De-echoed ESV (`lest anyone credit me above what they see in me or hear from me`).
- **12:7 (`OLV`)** — De-echoed ESV; preserved SR-GNT `διό` and continuous present subjunctive `κολαφίζῃ` (`strike me continually`).
- **12:8 (`OLV`)** — Replaced verbatim ESV phrasing (`About this I implored the Lord three times, asking that it depart from me.`).
- **12:9 (`OLV`)** — De-echoed ESV while preserving SR-GNT `δύναμις` (without `μου`), `τελεῖται`, perfect `εἴρηκέν`, and `ἐπισκηνώσῃ` (`pitch its tent`).
- **12:10 (`OLV`)** — De-echoed ESV (`take delight in ... crushing straits`).
- **12:11 (`OLV`)** — De-echoed ESV/NIV (`I have played the fool—and it was you who compelled me!`).
- **12:12 (`OLV`)** — De-echoed ESV and dropped unanchored `true` before `apostle` (`τοῦ ἀποστόλου`).
- **12:13 (`OLV`)** — De-echoed ESV/NRSV and sharpened irony of `ἀδικίαν` (`injustice`).
- **12:14 (`OLV`)** — De-echoed ESV (`this third time I stand ready`).
- **12:15 (`OLV`)** — Replaced verbatim ESV phrasing (`pour out what I have—and be utterly poured out`).
- **12:17 (`OLV`)** — Replaced verbatim ESV phrasing (`Did I exploit you through any of those I have sent to you?`).
- **12:18 (`OLV`)** — Replaced verbatim ESV phrasing (`I appealed to Titus and dispatched the brother alongside him`).
- **12:19 (`OLV`)** — De-echoed ESV and mirrored SR-GNT word order `Κατέναντι Θεοῦ ἐν Χριστῷ`.
- **12:20 (`OLV`)** — De-echoed ESV while preserving SR-GNT singulars `ἔρις, ζῆλος`.
- **12:21 (`OLV`)** — Replaced verbatim ESV/NRSV phrasing (`lest when I arrive again my God humble me in your presence`).

### Chapter 13 (9 edits)
- **13:1 (`OLV`)** — Replaced verbatim ESV phrasing and echoed literal Deut 19:15 LXX `ἐπὶ στόματος` (`By the mouth of two or three witnesses`).
- **13:2 (`OLV`)** — De-echoed ESV and restored conditional `ἐὰν ἔλθω` (`if I come again` rather than `when`).
- **13:4 (`OLV`)** — Replaced verbatim ESV phrasing and preserved SR-GNT opening `Καὶ γὰρ ἐσταυρώθη` (`Indeed, he was crucified out of weakness`).
- **13:5 (`OLV`)** — Replaced verbatim ESV phrasing and preserved `ἀδόκιμος` link (`unapproved`) across `13:5–7`.
- **13:7 (`OLV`)** — De-echoed ESV and tightened `δόκιμος / ἀδόκιμος` lexical link (`approved / unapproved`).
- **13:8 (`OLV`)** — Replaced verbatim ESV phrasing (`For we hold no power against the truth, only on behalf of the truth.`).
- **13:9 (`OLV`)** — Replaced verbatim ESV phrasing (`For we are glad whenever we prove weak while you stand strong; indeed, this is what we pray for—your full restoration.`).
- **13:10 (`OLV`)** — De-echoed ESV (`need to wield sharply the authority the Lord bestowed on me`).
- **13:11 (`OLV`)** — De-echoed ESV while preserving inclusive `brothers and sisters`.
