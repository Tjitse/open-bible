# Wave A2 — Two-Stage Blind Back-Translation Audit Report
## Scope: `2TI 1–4`, `TIT 1–3`, and `HEB 3, 5, 6, 8, 11, 12, 13` (14 Chapters)

### Audit Summary
- **Protocol:** Strict Two-Stage Blind Back-Translation Audit
  - **Stage 1 (Blind):** Read `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 14 chapters with zero access to `data/nt/` or `analytical` (`OAV`). Flagged pronoun ambiguities, logical-connector drift, doctrinal nuances (`2TI 3:16`, `TIT 2:13`, `HEB 6:4–6`, `HEB 11:1`), glossary drift, clean-room echoes, capitalization/agreement typos, and awkward English phrasing.
  - **Stage 2 (SR-GNT Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek (`data/nt/{BOOK}/ch_*.json`), `CHARTER.md`, `glossary_pauline.json`, and `glossary_hebrews.json`. Applied **only genuine, high-value surgical fixes** directly to `translations/nt/{BOOK}/ch_*.json`.
- **Total Surgical Edits:** **45** (`2TI`: 8 • `TIT`: 14 • `HEB`: 23)
- **Mandatory Locks Preserved:**
  - `HEB 10:38` (Pass B lock — untouched): `OLV`: `But my righteous one shall live by faith; and if he shrinks back, my soul has no pleasure in him.’`
  - `HEB 11:17` (`μονογενῆ`): preserved `one-and-only` in `OLV` and harmonized `one-and-only` in `ODV`.
  - `HEB 6:6` (`παραπίπτω`): preserved glossary-locked `fall away completely` in `ODV` (per `glossary_hebrews.json`).
  - `HEB 11:1` (`ὑπόστασις`): preserved glossary-locked `substance` (`OLV`) and `reality and guarantee` (`ODV`).
- **Automated Verification & Hard Gates:**
  - `export_nt.audit_chapter` on all 14 chapters: **0 errors, 0 warnings**
  - Single `[...]` brackets in `OLV`/`ODV`: **0**
  - Straight ASCII quotes (`'` / `"`): **0**
  - Curly quote balance (`‘ ’` / `“ ”`): **100% balanced across all 14 chapters**
  - Stray markdown italics / double spaces / edge whitespace / ASCII papyrus sigla: **0**
  - Capitalization after sentence-ending punctuation: **0 remaining issues** (`HEB 12:5` `OLV` fixed)

---

## Key Doctrinal & Text-Critical Checkpoints

- **`2TI 3:16` (`Πᾶσα Γραφὴ θεόπνευστος καὶ ὠφέλιμος`):** `OLV` verified spotless (*“All Scripture is God-breathed and profitable for teaching, for reproof, for setting straight, and for training in righteousness”*). `ODV` tightened from *“Every part of Scripture”* → *“All Scripture”* to match the holistic sense of Sacred Writings (v. 15).
- **`TIT 2:13` (`τοῦ μεγάλου Θεοῦ καὶ Σωτῆρος ἡμῶν Ἰησοῦ Χριστοῦ`):** Granville Sharp Christology preserved verbatim across both tiers. Both `OLV` and `ODV` tightened from *“our blessed hope”* → *“the blessed hope”* to honor the Greek definite article `τὴν μακαρίαν ἐλπίδα` and break the ESV/NIV echo.
- **`HEB 6:4–6` (`ἀδύνατον γάρ … παραπεσόντας`):** `OLV` tightened *“partakers”* → *“sharers”* (matching `μέτοχος` in 3:1) and *“unto repentance”* → *“to repentance”*. `ODV` eliminated redundant doubling (*“it is impossible to restore … —it is impossible to renew”*) by recasting 6:4–5 as a conditional frame opening with *“After all, if people have once been enlightened…”* while keeping `γάρ` and glossary-locked *“fall away completely”*.
- **`HEB 11:1` (`ἐλπιζομένων ὑπόστασις, πραγμάτων ἔλεγχος οὐ βλεπομένων`):** Verified compliant with `glossary_hebrews.json` (`substance` in `OLV`, `reality and guarantee` in `ODV`) and clean of KJV phrasing (*“what is hoped for, the decisive proof of realities unseen”*).
- **`HEB 3:2` (`ἐν τῷ οἴκῳ αὐτοῦ`):** Confirmed SR-GNT omits `ὅλῳ` (following `𝔓⁴⁶` and B); `OLV`/`ODV` rightly omit *“all”* (unlike v. 5 where SR-GNT includes `ὅλῳ`). No edit made.
- **`HEB 12:3` (`εἰς αὑτούς`):** Confirmed SR-GNT reads plural reflexive *“against themselves”* (matching `𝔓¹³`, `𝔓⁴⁶`, `ℵ*`, `D*`); accurately reflected in all three tiers. No edit made.

---

## Itemized Before / After Log

### 2 Timothy (`2TI 1–4`) — 8 edits

| # | Ref | Tier | Before | After | Rationale |
|---:|---|---|---|---|---|
| 1 | **2TI 1:12** | `ODV` | to safeguard what has been entrusted until that final Day. | to safeguard my entrusted treasure until that final Day. | Restores omitted possessive `μου` (`τὴν παραθήκην μου`) while keeping both objective/subjective readings open and echoing v. 14. |
| 2 | **2TI 1:18** | `ODV` | how generously he served us in Ephesus. | how generously he served in Ephesus. | Removes unattested `us`; SR-GNT reads `ὅσα ἐν Ἐφέσῳ διηκόνησεν` with no indirect object. |
| 3 | **2TI 2:10** | `OLV` | the salvation found in Christ Jesus, crowned with eternal glory. | the salvation found in Christ Jesus, with eternal glory. | Removes unattested `crowned` metaphor (`μετὰ δόξης αἰωνίου`), reserving crown/wreath imagery for `στέφανος`/`στεφανοῦται` in 2:5 and 4:8. |
| 4 | **2TI 2:13** | `ODV` | even when we falter in faithlessness, he remains unshakably faithful | even if we prove faithless, he remains unshakably faithful | Restores conditional `εἰ ἀπιστοῦμεν` instead of softening a solemn conditional warning into temporal/inevitable `when we falter`. |
| 5 | **2TI 2:25** | `OLV` | instructing those who oppose him in gentleness— | instructing in gentleness those who stand in opposition— | Removes ambiguous, unattested `him`; SR-GNT reads `ἐν πραΰτητι παιδεύοντα τοὺς ἀντιδιατιθεμένους`. |
| 6 | **2TI 3:6** | `ODV` | weighed down by guilt and pulled along by every sort of impulse— | weighed down by sins and pulled along by every sort of impulse— | Restores concrete `ἁμαρτίαις` (`sins`) rather than psychologizing it as `guilt`. |
| 7 | **2TI 3:16** | `ODV` | Every part of Scripture is God-breathed and deeply useful | All Scripture is God-breathed and deeply useful | Aligns holistic `πᾶσα γραφή` with Sacred Writings (v. 15), avoiding an atomistic `every part` nuance. |
| 8 | **2TI 4:13** | `ODV` | especially the parchment notebooks. | especially the parchment sheets. | Replaces anachronistic `notebooks` with accurate `parchment sheets` for `τὰς μεμβράνας`. |

### Hebrews (`HEB 3, 5, 6, 8, 11, 12, 13`) — 23 edits

| # | Ref | Tier | Before | After | Rationale |
|---:|---|---|---|---|---|
| 9 | **HEB 3:3** | `OLV` | just as the architect who built a house | just as the one who built a house | Removes redundant `architect who built` (`ὁ κατασκευάσας αὐτόν`). |
| 10 | **HEB 5:3** | `OLV` | And because of that weakness | And because of that frailty | Restores exact anaphoric link `διʼ αὐτήν` → `ἀσθένειαν` (`frailty` in 5:2). |
| 11 | **HEB 5:3** | `ODV` | And precisely because of that weakness, | And precisely because of that frailty, | Restores exact anaphoric link `διʼ αὐτήν` → `ἀσθένειαν` (`frailty` in 5:2). |
| 12 | **HEB 5:5** | `ODV` | ‘You are my Son; today I have become your Father.’ | ‘You are my Son; today I have fathered you.’ | Eliminates NIV echo (`become your Father`) and renders active generative perfect `γεγέννηκά σε`. |
| 13 | **HEB 5:12** | `OLV` | you need someone all over again to teach you the basic rudiments of God’s oracles; | you need someone to teach you the basic rudiments of God’s oracles all over again; | Fixes awkward placement of `all over again`. |
| 14 | **HEB 6:4** | `OLV` | and become partakers of the Holy Spirit, | and become sharers in the Holy Spirit, | Harmonizes `μέτοχος` with 3:1 (`sharers`), OAV (`sharers`), and ODV (`shared in`), removing KJV/ESV `partakers`. |
| 15 | **HEB 6:4** | `ODV` | For it is impossible to restore people who have once been enlightened, who have tasted the heavenly gift, who have shared in the Holy Spirit, | After all, if people have once been enlightened, have tasted the heavenly gift, have shared in the Holy Spirit, | Eliminates redundant doubling of `it is impossible to restore … —it is impossible to renew` across 6:4–6 while retaining `γάρ` (`After all`) and keeping glossary-locked `fall away completely` in 6:6. |
| 16 | **HEB 6:5** | `ODV` | and who have experienced the goodness of God’s word | and have experienced the goodness of God’s word | Matches parallel conditional clause syntax introduced by revised 6:4 ODV. |
| 17 | **HEB 6:6** | `OLV` | to renew them once more unto repentance, | to renew them once more to repentance, | Replaces archaic `unto` with natural `to` in OLV. |
| 18 | **HEB 6:18** | `OLV` | we who have fled to refuge | we who have fled for refuge | Fixes unidiomatic preposition `to refuge` → `for refuge`. |
| 19 | **HEB 8:10** | `OLV` | Because this is the covenant I will seal with the house of Israel | Because this is the covenant I will make with the house of Israel | Removes unattested sealing metaphor for `διαθήσομαι`. |
| 20 | **HEB 11:8** | `OLV` | obeyed by setting out for a land he was destined to receive as an inheritance | obeyed by setting out for a place he was destined to receive as an inheritance | Restores SR-GNT anarthrous `εἰς τόπον` (`a place`), preserving the uncharted mystery rather than narrowing to `a land`. |
| 21 | **HEB 11:8** | `ODV` | to leave for a land he would later receive as his inheritance; | to leave for a place he would later receive as his inheritance; | Restores SR-GNT anarthrous `εἰς τόπον` (`a place`). |
| 22 | **HEB 11:13** | `OLV` | owning themselves strangers and sojourners on the earth. | acknowledging themselves strangers and sojourners on the earth. | Replaces archaic `owning themselves` for `ὁμολογήσαντες`. |
| 23 | **HEB 11:17** | `ODV` | his one and only son, | his one-and-only son, | Aligns attributive hyphenation with OLV lock (`one-and-only`) for `τὸν μονογενῆ`. |
| 24 | **HEB 11:19** | `ODV` | and in a vivid prophetic picture, he really did receive Isaac back from death. | and as a living parable, he really did receive Isaac back from death. | Tightens interpretive `vivid prophetic picture` closer to Greek `ἐν παραβολῇ`. |
| 25 | **HEB 11:26** | `OLV` | judging the disgrace of Christ richer treasure | judging the reproach of Christ richer treasure | Harmonizes `τὸν ὀνειδισμὸν` across OLV 11:26 and 13:13 (`bearing his reproach`), matching exegetical notes on 10:33, 11:26, and 13:13. |
| 26 | **HEB 11:27** | `OLV` | as one who sees the Invisible God. | as one who sees the Invisible One. | Removes supplied `God`; SR-GNT reads `τὸν ἀόρατον` (matching OAV and ODV). |
| 27 | **HEB 12:5** | `OLV` | and have you forgotten the exhortation | And have you forgotten the exhortation | Fixes lowercase sentence start following the period at the end of 12:4. |
| 28 | **HEB 12:11** | `OLV` | yet in time it ripens a peaceful harvest of righteousness | yet in time it yields a peaceful harvest of righteousness | Replaces awkward transitive `ripens a harvest` with natural `yields a harvest` (`ἀποδίδωσιν`). |
| 29 | **HEB 12:14** | `OLV` | apart from which no one shall behold the Lord. | apart from which no one will see the Lord. | Replaces archaic `shall behold` with crisp `will see` matching future `ὄψεται`. |
| 30 | **HEB 13:6** | `OLV` | So we may say with quiet courage, | So we may say with courage, | Removes unattested softening `quiet` (`θαρροῦντας`) before Ps 118:6’s bold declaration. |
| 31 | **HEB 13:21** | `ODV` | —to whom belong all glory forever and ever! Amen. | —to whom belongs all glory forever and ever! Amen. | Fixes subject-verb agreement error (singular `all glory` requires `belongs`). |

### Titus (`TIT 1–3`) — 14 edits

| # | Ref | Tier | Before | After | Rationale |
|---:|---|---|---|---|---|
| 32 | **TIT 1:3** | `OLV` | yet in his appointed seasons revealed his word | and in his appointed seasons revealed his word | Corrects jarring adversative `yet` for continuative `δέ` following v. 2’s promise. |
| 33 | **TIT 1:6** | `OLV` | anyone free from blame, | if anyone is free from blame, | Restores conditional syntax `εἴ τίς ἐστιν ἀνέγκλητος` and eliminates abrupt fragment after 1:5’s em-dash. |
| 34 | **TIT 1:9** | `OLV` | the trustworthy message conforming to instruction, | the trustworthy message in keeping with the teaching, | Replaces stiff bureaucratic `conforming to instruction` with natural literary phrasing for `τοῦ κατὰ τὴν διδαχὴν πιστοῦ λόγου`. |
| 35 | **TIT 1:12** | `ODV` | Even one of Crete’s own respected poets said, | Even one of Crete’s own prophet-poets said, | Restores `προφήτης` (dropped in favor of `respected poets`) while preserving the Greco-Roman poetic-seer nuance. |
| 36 | **TIT 2:3** | `OLV` | older women must carry a reverent bearing— | older women must be reverent in bearing— | Smooths awkward `carry a … bearing` idiom for `ἐν καταστήματι ἱεροπρεπεῖς`. |
| 37 | **TIT 2:7** | `OLV` | exhibit uncorruptedness and dignity, | exhibit integrity and dignity, | Replaces clunky coinage `uncorruptedness` with crisp literary English for `ἀφθορίαν`. |
| 38 | **TIT 2:10** | `OLV` | displaying total good faithfulness, | displaying complete and genuine faithfulness, | Replaces wooden `total good faithfulness` with idiomatic rendering of `πᾶσαν πίστιν … ἀγαθήν`. |
| 39 | **TIT 2:12** | `OLV` | instructing us to say no to ungodliness and worldly desires, living with self-control, | instructing us to renounce ungodliness and worldly desires, and to live with self-control, | Eliminates NIV echo (`say no to ungodliness`) and accurately reflects `ἀρνησάμενοι` + `ἵνα … ζήσωμεν`. |
| 40 | **TIT 2:12** | `ODV` | training us to say no to ungodly ways and worldly cravings, | training us to reject ungodly ways and worldly cravings, | Eliminates NIV echo (`say no to`). |
| 41 | **TIT 2:13** | `OLV` | as we await our blessed hope—the appearing of the glory of our great God and Savior Jesus Christ, | as we eagerly await the blessed hope—the appearing of the glory of our great God and Savior Jesus Christ, | Restores Greek article `τὴν μακαρίαν ἐλπίδα` (differentiating from ESV/NIV `our blessed hope`), captures `προσδεχόμενοι`, and preserves Granville Sharp Christology. |
| 42 | **TIT 2:13** | `ODV` | while we eagerly look forward to our blessed hope—the glorious appearing of our great God and Savior Jesus Christ— | while we eagerly look forward to the blessed hope—the glorious appearing of our great God and Savior Jesus Christ— | Aligns with Greek definite article `τὴν μακαρίαν ἐλπίδα` and differentiates from ESV/NIV `our blessed hope`. |
| 43 | **TIT 2:14** | `OLV` | to ransom us from every lawlessness | to ransom us from all lawlessness | Fixes unidiomatic mass-noun phrase `every lawlessness` (`πάσης ἀνομίας`). |
| 44 | **TIT 2:15** | `OLV` | exhort and reprove with every authority. | exhort and reprove with full authority. | Fixes unidiomatic `every authority` (`πάσης ἐπιταγῆς`). |
| 45 | **TIT 3:2** | `OLV` | showing every humility toward all humanity. | showing complete meekness toward all humanity. | Fixes unidiomatic `every humility` and restores accurate `πραΰτητα` (`meekness`). |

---

## Deliberately Retained Items (Verified Against SR-GNT / Glossary)
- **`2TI 2:2` (`OLV`):** *“through many witnesses”* faithfully preserves `διὰ πολλῶν μαρτύρων` (distinct from `ODV` *“before many witnesses”*).
- **`2TI 2:26` (`OLV`/`ODV`):** Pronoun ambiguity (`αὐτοῦ` / `ἐκείνου`) properly reflects standard reading and is thoroughly documented in the exegetical note.
- **`2TI 4:7` (`OLV`):** *“finished the race”* and *“kept the faith”* are minimal literal equivalents of `τὸν δρόμον τετέλεκα, τὴν πίστιν τετήρηκα`; *“noble contest”* already departs from KJV/ESV *“good fight”*.
- **`HEB 11:26` (`ODV`):** *“for the Messiah”* deliberately illuminates the Psalm 89:50–51 LXX *“anointed”* typology in Moses’ context.
- **`HEB 11:38` / `12:28` / `12:29` / `13:8` (`OLV`):** Minimal unavoidable literal clauses (`ὧν οὐκ ἦν ἄξιος ὁ κόσμος`, `μετὰ εὐλαβείας καὶ δέους`, `πῦρ καταναλίσκον`, `Ἰησοῦς Χριστὸς ἐχθὲς καὶ σήμερον ὁ αὐτός, καὶ εἰς τοὺς αἰῶνας`).
