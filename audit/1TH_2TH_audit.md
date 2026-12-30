# Pass 2 Adversarial Fidelity & Clean-Room Audit Log — 1 & 2 Thessalonians (`1TH`–`2TH`)

- **Scope:** `1TH` Ch. 1–5 (89 verses) + `2TH` Ch. 1–3 (47 verses) = **8 chapters, 136 verses**
- **Auditor Model:** Gemini Helium (High)
- **Translator Model (Pass 1):** Gemini Neon (High)
- **Base Text:** Statistical Restoration Greek New Testament (SR-GNT, CC BY 4.0) cross-checked against Byzantine Majority Text (`byzantine_text`)
- **Glossary / Charter:** `data/nt/glossary_pauline.json` (55 locked Pauline lemmas), `CHARTER.md`
- **Finalized Outputs:** `translations/nt/1TH/ch_01.json`–`ch_05.json`, `translations/nt/2TH/ch_01.json`–`ch_03.json`
- **Summary of Changes:** **52 verses edited, 54 fields modified** (chiefly clean-room de-echoing of ESV/NIV phrasing in `OLV`, plus verbal aspect, SR-GNT syntax/word-order, punctuation/idiom, and apparatus precision fixes).

---

## 1. Critical SR-GNT Textual Crux Verification

| Reference | SR-GNT Reading Verified | Byzantine / Alt Contrast | Final Status |
|---|---|---|---|
| **1TH 2:6–7** | Verse boundary places `δυνάμενοι ἐν βάρει εἶναι, ὡς Χριστοῦ ἀπόστολοι.` in v. 7; reads **`νήπιοι`** (‘infants / little children’) | Byz attaches `δυνάμενοι … ἀπόστολοι` to v. 6 and reads `ἤπιοι` (‘gentle’) | **PASS** across all 3 tiers + note |
| **1TH 5:4** | **`κλέπτας`** (acc. pl., ‘like thieves’) | Byz/ℵ/D/F/G read `κλέπτης` (‘like a thief’) | **PASS** across all 3 tiers + note |
| **2TH 2:2** | **`τοῦ Κυρίου`** (‘of the Lord’) | Byz reads `τοῦ χριστοῦ` | **PASS** across all 3 tiers + note |
| **2TH 2:3** | **`τῆς ἀνομίας`** (‘of lawlessness’) | Byz reads `τῆς ἁμαρτίας` | **PASS** across all 3 tiers + note |
| **2TH 2:4** | Omits **`ὡς θεόν`** before `καθίσαι` | Byz inserts `ὡς θεόν` (‘as God’) | **PASS** across all 3 tiers + note |
| **2TH 2:6–7** | Neuter **`τὸ κατέχον`** (v. 6) → masc. **`ὁ κατέχων`** (v. 7) | Byz `ἑαυτοῦ` vs. SR `αὐτοῦ` in v. 6 | **PASS** across all 3 tiers + note |
| **2TH 2:8** | **`ὁ Κύριος Ἰησοῦς ἀνελεῖ`** (‘will slay’) + `ἐπιφανείᾳ τῆς παρουσίας` | Byz omits `Ἰησοῦς`, reads `ἀναλώσει` | **PASS** across all 3 tiers + note |
| **2TH 2:11** | Present indicative **`πέμπει`** (‘sends’) | Byz future `πέμψει` | **PASS** across all 3 tiers + note |
| **2TH 2:13** | **`εἵλατο`** + **`ἀπʼ ἀρχῆς`** (‘from the beginning’) | Byz `εἵλετο`; B/F/G/P/33 `ἀπαρχήν` (‘firstfruits’) | **PASS** across all 3 tiers + note |
| **2TH 3:6** | 3rd pl. aorist **`παρελάβοσαν`** (‘they received’) | Byz `παρέλαβον`; B/F/G `παρελάβετε` (‘you received’) | **PASS** across all 3 tiers + note |
| **1TH 5:28 / 2TH 3:18** | `1TH 5:28` includes `Ἀμήν!`; `2TH 3:18` omits `Ἀμήν` | Byz includes `Ἀμήν` in both | **PASS** |

Additional minor SR-GNT alignments verified intact: `1TH 1:1` (short greeting), `1TH 1:2` (`ἀδιαλείπτως` closing v. 2), `1TH 1:8` (no `καί` after `ἀλλʼ`), `1TH 1:10` (`ἐκ` vs. Byz `ἀπό`), `1TH 2:12` (`περιπατεῖν` / `καλέσαντος`), `1TH 2:15` (no `ἰδίους`), `1TH 3:2` (`διάκονον τοῦ Θεοῦ`), `1TH 3:7` (`ἀνάγκῃ καὶ θλίψει`), `1TH 3:11, 13` (omits `Χριστός/Χριστοῦ`; includes `Ἀμήν!` in v. 13), `1TH 4:1` (parenthetical `καθὼς καὶ περιπατεῖτε`), `1TH 4:8` (present `τὸν διδόντα`), `1TH 4:13` (present `τῶν κοιμωμένων`), `1TH 5:2` (anarthrous `ἡμέρα Κυρίου`), `1TH 5:10` (`περὶ ἡμῶν`), `1TH 5:21` (asyndetic `Πάντα`), `1TH 5:27` (`Ἐνορκίζω`, no `ἁγίοις`), `2TH 1:4` (`αὐτοὺς ἡμᾶς`, `ἐγκαυχᾶσθαι`), `2TH 1:8` (includes `Χριστοῦ`), `2TH 2:10` (omits `τῆς` and `ἐν`), `2TH 2:12` (`ἅπαντες`, bare dative `τῇ ἀδικίᾳ`), `2TH 2:16` (`ὁ Θεὸς ὁ Πατὴρ ἡμῶν`), `2TH 2:17` (omits `ὑμᾶς`, orders `ἔργῳ καὶ λόγῳ`), `2TH 3:4` (omits `ὑμῖν`), `2TH 3:8` (genitive `νυκτὸς καὶ ἡμέρας`), `2TH 3:12` (`ἐν Κυρίῳ`), `2TH 3:13` (`ἐγκακήσητε`), `2TH 3:14` (infinitive `μὴ συναναμίγνυσθαι`).

---

## 2. Pauline Glossary Lock Verification (`glossary_pauline.json`)

- **`παρουσία`** (7×: 1TH 2:19; 3:13; 4:15; 5:23; 2TH 2:1, 8, 9): Locked (`coming [presence]` OAV / `coming` OLV / `return`–`arrival` ODV).
- **`ἐπιφάνεια`** (2TH 2:8): Locked (`appearing [manifestation]` OAV / `appearing` OLV / `radiant splendor` ODV).
- **`ἐκκλησία`** (1TH 1:1; 2:14; 2TH 1:1, 4): Locked (`assembly` OAV / `church` OLV / `church`–`gathering` ODV).
- **`πίστις` / `πιστεύω`, `ἀγάπη` / `ἀγαπάω`, `ἐλπίς`, `ὑπομονή`, `ἁγιασμός` / `ἅγιος`, `περιπατέω`, `παράκλησις`, `μυστήριον`, `ἀποκάλυψις`, `δοξάζω` / `δόξα`, `σωτηρία` / `σῴζω`, `εὐαγγέλιον`, `πνεῦμα`, `χάρις`, `εἰρήνη`, `ἔργον`, `χαρά` / `χαίρω`, `ἀπόστολος`, `διάκονος`, `ἔθνος`, `ἁμαρτία`, `σῶμα`, `ἐν Χριστῷ`**: All verified consistent across all 136 verses.
- **`ἀδελφοί` (plural) vs. `ἀδελφός` (singular):** Literal `brothers` in `OAV`, inclusive `brothers and sisters` in `OLV`/`ODV` for plural congregational address; singular occurrences properly rendered (`brother` / `brother or sister` / `fellow believer`).

---

## 3. Itemized Audit Edits (52 Verses, 54 Fields)

### 1 Thessalonians (`1TH`)

**Chapter 1**
- `1:3` (`OLV`): Broke ESV 10-word sequence (*labor of love, and steadfastness of hope*) → *your toil of love, and your endurance of hope in our Lord Jesus Christ,*
- `1:5` (`OAV`): Aligned negation order to Greek `οὐκ ἐγενήθη εἰς ὑμᾶς` → *did not come-to-be unto you in word only,*
- `1:7` (`OAV`): Restored infinitive syntax `ὥστε γενέσθαι ὑμᾶς τύπους` → *so as for you to become patterns [models]*
- `1:7` (`OLV`): Removed unsourced *living* and preserved SR plural `τύπους` → *so that you became patterns*
- `1:10` (`OLV`): Broke ESV (*delivers us from the wrath that is to come*) → *who rescues us from the coming wrath.*

**Chapter 2**
- `2:2` (`OLV`): Broke ESV (*already suffered and been shamefully treated at Philippi*) and matched `ἀγών` → *though we had suffered beforehand and been outrageously mistreated in Philippi … amid fierce struggle.*
- `2:5` (`OLV`): Broke ESV (*came with words of flattery … pretext for greed*) and dropped unsourced *our* on `Θεὸς μάρτυς` → *never used flattering words … nor wore a disguise for greed—God is witness—*
- `2:7` (`OAV`): Tightened indefinite `ὡς ἐὰν … θάλπῃ` → *as [when] a nursing-mother warms [cherishes] her own children.*
- `2:8` (`OAV`): Corrected **imperfect** `εὐδοκοῦμεν` from aorist-sounding *were-well-pleased* → *we were-gladly-wanting*
- `2:8` (`OLV`): Broke ESV/NIV echo (*had become so dear to us*) and restored **aorist** `ἐγενήθητε` → *we gladly wished to share not only God’s gospel with you, but our own lives as well, because you became beloved to us.*
- `2:9` (`OLV`): Broke ESV (*labor and toil … might not be a burden*) → *our toil and hardship: we labored night and day so we would impose no burden on any of you as we heralded God’s gospel to you.*
- `2:12` (`OLV`): Broke ESV (*walk in a manner worthy of God*) → *walk worthily of God,*
- `2:15` (`OAV`): Fixed English placement of *both* → *who killed both the Lord Jesus and the prophets,*

**Chapter 3**
- `3:3` (`OLV`): Broke ESV (*we are destined for this*) to echo `κείμεθα` → *we are appointed for this.*
- `3:4` (`OLV`): Restored **aorist** `ἐγένετο` (replacing perfect *has come to pass*) → *just as it happened, and as you know.*
- `3:6` (`OLV`): Restored `καί` → *just as we also long to see you—*
- `3:9` (`OLV`): Smoothed awkward *in return for all the joy we rejoice in* → *for all the joy with which we rejoice before our God because of you,*
- `3:10` (`OLV`): Broke ESV (*pray most earnestly night and day*) and reflected `ὑπερεκπερισσοῦ` → *pleading beyond measure night and day*

**Chapter 4**
- `4:1` (`OLV`): Smoothed syntax and broke ESV ending echo → *so that you may abound still more.*
- `4:3` (`OLV`): Broke verbatim ESV (15 words) while retaining locked *sanctification* → *God’s will is this—your sanctification: that you abstain from sexual immorality;*
- `4:5` (`OLV`): Broke verbatim ESV (*in the passion of lust*) → *not in passionate craving, like the Gentiles who do not know God;*
- `4:6` (`OLV`): Broke ESV (*is an avenger in all these things*) → *because the Lord executes justice in all these matters, just as we warned you beforehand and solemnly testified.*
- `4:9` (`OLV`): Broke verbatim ESV (16 words) and restored present stative `θεοδίδακτοί ἐστε` → *Now concerning love for the brothers and sisters, you do not need us to write to you, for you yourselves are taught by God to love one another.*
- `4:11` (`OLV`): Broke ESV echo → *and to aim earnestly at living quietly, attending to your own affairs, and working with your own hands, just as we charged you,*
- `4:13` (`OLV`): Broke ESV echo and reflected SR present `τῶν κοιμωμένων` → *We do not want you to be uninformed, brothers and sisters, about those who are falling asleep, so that you do not grieve like the rest who have no hope.*
- `4:14` (`OLV`): Varied clause cadence away from ESV → *so too God will bring with him, through Jesus, those who have fallen asleep.*
- `4:15` (`OLV`): Broke verbatim ESV opening → *This we tell you by a word from the Lord: we who are living, who remain until the coming of the Lord, will in no way precede those who have fallen asleep.*
- `4:16` (`OLV`): Broke ESV echo → *will come down from heaven with a commanding shout, an archangel’s voice, and the trumpet of God, and the dead in Christ will rise first.*
- `4:17` (`OLV`): Broke ESV echo, kept anarthrous `ἐν νεφέλαις`, and highlighted `ἀπάντησιν` → *we who are living, who remain, will be caught up alongside them in clouds to welcome the Lord in the air; and thus we shall always be with the Lord.*

**Chapter 5**
- `5:3` (`exegetical_note`): Clarified SR-GNT `ἐπίσταται` as an un-aspirated orthographic variant of `ἐφίσταται` (‘comes upon’).
- `5:4` (`OLV`): Eliminated doubled *that that* → *so that the day should overtake you like thieves;*
- `5:5` (`OLV`): Tightened to anarthrous `φωτός / ἡμέρας` and broke ESV rhythm → *children of light and children of day; we are neither of night nor of darkness.*
- `5:9` (`OLV`): Broke ESV and restored aorist `ἔθετο` → *For God did not appoint us to wrath, but to attain salvation through our Lord Jesus Christ,*
- `5:13` (`OLV`): Broke verbatim NIV (*hold them in the highest regard in love because of their work. Live in peace*) → *and to esteem them beyond measure in love for the sake of their work. Be at peace among yourselves.*
- `5:23` (`OLV`): Rendered `ὁλόκληρον` precisely → *kept whole and blameless at the coming of our Lord Jesus Christ.*
- `5:27` (`ODV`): Aligned plural `πᾶσιν τοῖς ἀδελφοῖς` → *to all the brothers and sisters in the church.*

### 2 Thessalonians (`2TH`)

**Chapter 1**
- `1:3` (`OLV`): Matched `ἄξιον` → *as is fitting,*
- `1:4` (`OLV`): Varied cadence away from ESV → *So we ourselves boast of you among the churches of God for your steadfastness and faith throughout all your persecutions and the afflictions you are enduring.*
- `1:6` (`OLV`): Broke ESV and tracked `δίκαιον παρὰ Θεῷ` → *if indeed it is right with God to repay affliction to those who afflict you,*
- `1:7` (`OLV`): Broke verbatim ESV (*with his mighty angels*) → *with the angels of his might*
- `1:8` (`OLV`): Broke verbatim ESV (*in flaming fire, inflicting vengeance*) → *in a flame of fire, rendering vengeance to those who do not know God and to those who do not obey the gospel of our Lord Jesus Christ.*
- `1:9` (`OLV`): Broke verbatim ESV (19 words) and echoed Isa 2:10 LXX `ἀπὸ προσώπου` → *These will pay the penalty of eternal ruin, away from the face of the Lord and from the splendor of his might,*
- `1:10` (`OLV`): Broke verbatim ESV (28 words), restored SR clause order (*on that day* final), and preserved aorist `πιστεύσασιν` → *whenever he comes to be glorified among his saints and wondered at among all who believed—for our testimony to you was believed—on that day.*
- `1:11` (`OLV`): Broke ESV and preserved `τῆς κλήσεως` (*the calling*, no added *his*) → *Toward this we also pray continually for you, that our God may count you worthy of the calling and bring to fullness every good purpose and work of faith in power,*

**Chapter 2**
- `2:4` (`OLV`): Broke ESV and preserved `ἀποδεικνύντα` (*displaying*) → *who sets himself against and lifts himself above every so-called god or object of devotion, taking his seat in the sanctuary of God and displaying himself as God.*
- `2:7` (`OLV`): Broke ESV and echoed `ἐκ μέσου γένηται` → *only the one restraining right now remains until he is removed from the midst.*
- `2:8` (`OLV`): Broke ESV (*bring to nothing*) → *and abolish by the appearing of his coming.*
- `2:11` (`OLV`): Broke verbatim ESV (*strong delusion … believe what is false*) and mirrored `ἐνέργειαν πλάνης` / `τῷ ψεύδει` → *For this reason God sends them a working of error, so that they may believe the lie,*
- `2:15` (`OLV`): Broke ESV and dropped unsourced *our* on `λόγου` → *whether through word or through our letter.*

**Chapter 3**
- `3:3` (`OLV`): Broke verbatim ESV → *Yet the Lord is faithful—he will strengthen you and shield you from the evil one.*
- `3:8` (`OLV`): Broke ESV and harmonized with `1TH 2:9` (*toil and hardship*) → *nor did we eat bread from anyone free of charge; instead, in toil and hardship we labored night and day so as not to burden any of you.*
- `3:11` (`OLV`): Broke verbatim ESV (*not busy at work, but busybodies*) while preserving the `ἐργαζομένους / περιεργαζομένους` pun → *not working at all, but busy meddling.*
- `3:13` (`OLV`): Broke verbatim NIV (*never tire of doing good*) and matched `ἐγκακέω` → *As for you, brothers and sisters, do not lose heart in doing good.*
- `3:14` (`OLV`): Harmonized masculine singular pronoun (`him … him`) with `2TH 3:15` (`him … brother`) → *take special note of him and have nothing to do with him,*

---

## 4. Automated Hard-Gate Validation Summary

Validated across all 8 finalized JSON files (`1TH` Ch. 1–5, `2TH` Ch. 1–3; 136 verses total):
- **Schema & Key Order:** PASS (`book_code`, `chapter`, `translator_model`, `auditor_model: "Gemini Helium (High)"`, `pericopes`, `verses`)
- **Single inline brackets `[...]` in `OLV`/`ODV`:** **0**
- **Straight ASCII quotes (`"` / `'`):** **0**
- **Unbalanced curly quotes / brackets / double brackets:** **0**
- **Doubled consecutive words:** **0**
- **Word Ratios (`0.65x–2.85x` gate):**
  - `OAV`: min `0.89x` (`1TH 1:4`), avg `1.23x`, max `1.80x` (`1TH 2:11`) — **PASS**
  - `OLV`: min `0.86x` (`1TH 4:3`), avg `1.32x`, max `2.17x` (`2TH 3:13`) — **PASS**
  - `ODV`: min `1.00x` (`1TH 2:20`), avg `1.52x`, max `2.30x` (`1TH 5:27`) — **PASS**
- **Pericope & Verse Coverage:** **136/136 verses**, zero gaps or overlaps — **PASS**
- **Targeted SR-GNT Crux Assertions:** **ALL PASSED**
