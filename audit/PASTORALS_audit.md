# Pass 2 Adversarial Fidelity & Clean-Room Audit Log — The Pastoral Epistles (`1TI`, `2TI`, `TIT`)

- **Scope:** `1TI` Ch. 1–6 (113 verses) + `2TI` Ch. 1–4 (83 verses) + `TIT` Ch. 1–3 (46 verses) = **13 chapters, 242 verses**
- **Auditor Model:** Gemini Helium (High)
- **Translator Model (Pass 1):** Gemini Neon (High)
- **Base Text:** Statistical Restoration Greek New Testament (SR-GNT, CC BY 4.0) cross-checked against Byzantine Majority Text (`byzantine_text`)
- **Glossary / Charter:** `data/nt/glossary_pauline.json` (55 locked Pauline lemmas), `CHARTER.md`
- **Finalized Outputs:** `translations/nt/1TI/ch_01.json`–`ch_06.json`, `translations/nt/2TI/ch_01.json`–`ch_04.json`, `translations/nt/TIT/ch_01.json`–`ch_03.json`
- **Summary of Changes:** **161 verses edited, 165 fields modified** (chiefly clean-room de-echoing of verbatim/near-verbatim ESV matches in `OLV`, plus SR-GNT alignment, dropped Greek particles `δέ`/`καί`, verbal aspect fidelity, neutrality restoration, and note typo fix).

---

## 1. Critical SR-GNT Textual Crux & Doctrinal Verification

| Reference | SR-GNT Reading / Requirement | Byzantine / Alt Contrast | Final Status |
|---|---|---|---|
| **1TI 3:16** | Masculine relative **`Ὃς`** (‘He who’); `is_poetry: true` with 6-line rhythmic lineation; `ἐδικαιώθη ἐν Πνεύματι` (‘vindicated by/in Spirit’) | Byz `θεός` (`ΘΣ`, ‘God’); D*/Latin `ὅ` (‘which’) | **PASS** across all 3 tiers + full note |
| **2TI 2:11–13** | `is_poetry: true` (4-couplet hymn); SR-GNT future **`ἀρνησόμεθα`** (v. 12) and explanatory **`γάρ`** (v. 13) | Byz present `ἀρνούμεθα`; Byz omits `γάρ` | **PASS** across all 3 tiers + notes |
| **2TI 3:16** | **`θεόπνευστος`** rendered ‘God-breathed’ across all 3 tiers; note covers predicative/attributive syntax | Byz `ἔλεγχον` vs. SR `ἐλεγμόν` | **PASS** across all 3 tiers + note |
| **TIT 2:13** | Granville Sharp TSKS: ‘our great God and Savior Jesus Christ’; stray SR-GNT raised dot in `Ἰησοῦ· Χριστοῦ` ignored and noted | Identical wording in Byz without stray dot | **PASS** across all 3 tiers + note |
| **1TI 2:7** | **`ἐν γνώσει καὶ ἀληθείᾳ`** (‘in knowledge and truth’) + `ἐν Χριστῷ` | Byz `ἐν πίστει καὶ ἀληθείᾳ` | **PASS** across all 3 tiers + note |
| **1TI 2:11–15** | Neutral lexical precision; `δέ` restored in `OLV` 2:12; perfect `γέγονεν` in 2:14; article `τῆς τεκνογονίας` restored in `OLV` 2:15 | Byz fronts `Γυναικὶ δὲ διδάσκειν` (v. 12); `ἀπατηθεῖσα` (v. 14) | **PASS** (edited 2:12, 2:14, 2:15) |
| **1TI 3:1–13** | Neutral precision: `ἐπίσκοπος` = ‘overseer’ (zero ‘bishop’); anarthrous `Γυναῖκας` (3:11) kept open as ‘Women’ | Byz inserts `μὴ αἰσχροκερδῆ` (v. 3), `αὐτόν` (v. 7) | **PASS** (de-echoed 3:1–2, 5–8, 10, 12–13) |
| **1TI 2:6 / 2:9** | Restored SR-GNT `καὶ μαρτύριον` + plural `καιροῖς ἰδίοις` (2:6); dropped unsourced `also` where SR-GNT omits `καί` (2:9) | Byz `τὸ μαρτύριον` (2:6); `καὶ τὰς γυναῖκας` (2:9) | **PASS** (edited 2:6, 2:9) |
| **2TI 1:16** | Singular **`τὴν ἅλυσίν μου`** (‘my chain’) restored in `OLV` and `ODV` | Pluralized in draft `OLV`/`ODV` | **PASS** (edited `OLV` + `ODV`) |
| **2TI 3:10 / 3:14** | SR-GNT aorist **`παρηκολούθησάς`** (3:10) and plural **`παρὰ τίνων`** (3:14) | Byz perfect `παρηκολούθηκάς`; singular `παρὰ τίνος` | **PASS** (edited 3:10, 3:14) |
| **TIT 2:5** | Neutral lexical rendering of **`ὑποτασσομένας`** (‘submissive’, replacing softened ‘supportive’) and SR-GNT **`οἰκουργούς`** | Byz `οἰκουρούς` | **PASS** (edited 2:5) |
| **1TI 6:21 / 2TI 4:22 / TIT 3:15** | Plural congregational closing benedictions (`μεθʼ ὑμῶν` / `μετὰ πάντων ὑμῶν`); no `Ἀμήν` | Byz adds `Ἀμήν` in all 3; singular `μετὰ σοῦ` in 1TI 6:21 | **PASS** |

---

## 2. Pauline Glossary Lock & Hard-Gate Verification

- **`ἐπίσκοπος`** (2×: 1TI 3:2; TIT 1:7): Locked to `overseer` (**0 occurrences of `bishop`** across all 726 verse-tiers).
- **`διάκονος`** (3×: 1TI 3:8, 12; 4:6): Locked (`deacon` in local office 3:8, 12; `servant` in gospel ministry 4:6).
- **`πρεσβύτερος`** (5×: 1TI 5:1, 2, 17, 19; TIT 1:5): Locked (`older man`/`older woman` in 1TI 5:1–2; `elder` in 1TI 5:17, 19; TIT 1:5).
- **`εὐσέβεια`** (10×: 1TI 2:2; 3:16; 4:7, 8; 6:3, 5, 6, 11; 2TI 3:5; TIT 1:1): Locked (`godliness [piety]` OAV / `godliness` OLV / `godly devotion`–`true reverence` ODV).
- **`διδασκαλία`** (15×): Locked (`teaching`); fixed `1TI 4:6` (`OLV`/`ODV`) from `sound teaching` to `noble teaching` to distinguish `καλή` from `ὑγιαίνουσα`.
- **`ἐπιφάνεια`** (5×: 1TI 6:14; 2TI 1:10; 4:1, 8; TIT 2:13): Locked (`appearing [manifestation]` OAV / `appearing` OLV / `coming`–`glorious appearing` ODV).
- **`μετάνοια`** (1×: 2TI 2:25): Locked (`repentance [change-of-mind]` OAV / `repentance` OLV–ODV).
- **`ἀδελφός` / `ἀδελφοί`** (4×: 1TI 4:6; 5:1; 6:2; 2TI 4:21): Literal `brothers` in `OAV`, inclusive `brothers and sisters` in `OLV`/`ODV` for plural congregational address (1TI 4:6; 6:2; 2TI 4:21), and `younger men as brothers` paired with `younger women as sisters` in 1TI 5:1–2.
- **Hard Gates (Python Verified Across All 13 Final JSONs, 242 Verses):**
  - JSON schema & key order (`book_code`, `chapter`, `translator_model`, `auditor_model: "Gemini Helium (High)"`, `pericopes`, `verses`): **PASS (13/13)**
  - Zero single inline brackets `[...]` in `OLV`/`ODV`: **PASS (0 hits)**
  - Zero straight ASCII quotes (`"` / `'`) anywhere: **PASS (0 hits)**
  - Balanced curly quotes (including multi-verse quote `2TI 2:11–13`): **PASS (0 errors)**
  - Word ratios vs. SR-GNT tokens (`0.65x–2.85x`): **PASS (`0.83x`–`2.40x`)**
  - Pericope coverage & IDs: **PASS (0 gaps/overlaps)**

---

## 3. Itemized Audit Edits (161 Verses, 165 Fields)

### 1 Timothy (`1TI`)

**Chapter 1**
- `1:4` (`OLV`, *SR-GNT/Gloss*): Preserve genitive ‘of God’ and τὴν ἐν πίστει → *nor to devote themselves to myths and endless genealogies, which breed speculations rather than the stewardship of God that operates in faith.*
- `1:5` (`OLV`, *Clean-Room/Particle*): Restored δέ; broke ESV match (‘The aim of our charge is love that issues from...’) → *Yet the goal of this charge is love rising from a pure heart, a good conscience, and an unfeigned faith.*
- `1:9` (`OLV`, *Clean-Room*): Broke ESV echo (‘understanding this, that the law is not laid down for the just...’) → *knowing that law is not set down for the righteous, but for the lawless and unruly, the ungodly and sinful, the unholy and profane, for killers of father or mother, for manslayers,*
- `1:10` (`OLV`, *Clean-Room*): Broke ESV echo (‘whatever else is contrary to sound doctrine’) → *for the sexually immoral, for men who practice same-sex intercourse, for slave-traders, for liars, for perjurers, and whatever else stands against sound teaching,*
- `1:11` (`OLV`, *Clean-Room/Aspect*): Broke 17-word ESV match; restored aorist passive ἐπιστεύθην (‘was entrusted’) → *according to the gospel announcing the glory of the blessed God, which was entrusted to me.*
- `1:12` (`OLV`, *Clean-Room/Aspect*): Broke ESV echo; aligned aorist participles ἐνδυναμώσαντί and θέμενος → *I am thankful to Christ Jesus our Lord, who empowered me, because he accounted me faithful and placed me in his service,*
- `1:13` (`OLV`, *Clean-Room*): Broke 9-word ESV match (‘received mercy because I had acted ignorantly in unbelief’) → *though I was formerly a blasphemer, a persecutor, and a violent aggressor. Yet mercy was shown to me, because I acted ignorantly in unbelief,*
- `1:15` (`OLV`, *Clean-Room*): Broke ESV framing echo (‘This saying is trustworthy and deserving of full acceptance’) → *Trustworthy is this saying, worthy of every welcome: ‘Christ Jesus came into the world to save sinners’—and among them I am foremost.*
- `1:16` (`OLV`, *Clean-Room/Fidelity*): Dropped unsourced ‘living’; broke ESV echo → *Yet for this very reason mercy was shown to me: so that in me, the foremost, Jesus Christ might display his utmost patience as a pattern for those about to believe in him for eternal life.*

**Chapter 2**
- `2:3` (`OLV`, *Clean-Room*): Broke ESV echo (‘pleasing in the sight of God our Savior’); matches ἀπόδεκτον ἐνώπιον → *This is good and welcome before God our Savior,*
- `2:4` (`OLV`, *Clean-Room*): Broke ESV echo (‘who desires all people to be saved...’) → *who wills that all people be saved and come to a full knowledge of the truth.*
- `2:5` (`OLV`, *Particle/Clean-Room*): Restored καί in εἷς καὶ μεσίτης; broke ESV echo → *For God is one, and one too is the mediator between God and humanity—the human Christ Jesus,*
- `2:6` (`OLV`, *SR-GNT*): Restored SR-GNT καί, anarthrous μαρτύριον, and plural καιροῖς ἰδίοις → *who gave himself as a ransom for all—and a testimony at its appointed times.*
- `2:6` (`ODV`, *SR-GNT*): Aligned plural καιροῖς ἰδίοις → *who gave his own life as the ransom price to set all people free, delivering God’s testimony at the appointed times.*
- `2:8` (`OLV`, *Clean-Room*): Broke ESV echo; aligned διαλογισμοῦ (‘disputing’) → *Therefore I want the men in every place to pray, lifting consecrated hands free from anger and disputing.*
- `2:9` (`OLV`, *SR-GNT*): Dropped unsourced ‘also’ (SR-GNT omits καί before γυναῖκας) → *Likewise that women should adorn themselves in respectable attire, with modesty and self-control—not with elaborate braids and gold or pearls or extravagant clothing,*
- `2:12` (`OLV`, *Particle/Clean-Room*): Restored δέ; broke ESV match; preserved neutral lexical rendering → *Yet I do not allow a woman to teach or to hold authority over a man; instead, let her be in quietness.*
- `2:14` (`OLV`, *Aspect*): Reflected perfect aspect γέγονεν → *and Adam was not deceived, but the woman was thoroughly deceived and has fallen into transgression.*
- `2:15` (`OLV`, *Clean-Room/Fidelity*): Restored article τῆς τεκνογονίας; broke ESV echo; aligned ἁγιασμός → *Yet she will be saved through the childbearing, if they persevere in faith, love, and sanctification, with self-control.*

**Chapter 3**
- `3:1` (`OLV`, *Clean-Room*): Broke ESV ‘office of overseer’ echo; matched ἐπισκοπῆς → *Trustworthy is the saying: ‘If anyone aspires to oversight, he desires a noble work.’*
- `3:2` (`OLV`, *Clean-Room*): Broke 20-word ESV match (keeping ‘overseer’ locked) → *Therefore an overseer must be blameless, a husband of one wife, sober-minded, self-disciplined, orderly, welcoming to strangers, and skilled in teaching,*
- `3:5` (`OLV`, *Particle/Clean-Room*): Restored δέ (‘now’, not γάρ ‘for’); broke 20-word ESV match → *(now if someone does not know how to guide his own household, how will he look after the church of God?)*
- `3:6` (`OLV`, *Clean-Room*): Broke ESV echo (‘recent convert... puffed up with conceit... condemnation’) → *He must not be newly converted, lest blinded by conceit he fall under the judgment passed on the devil.*
- `3:7` (`OLV`, *Clean-Room*): Broke ESV echo (‘Moreover, he must... outsiders, so that he may not fall into disgrace’) → *He must also carry a good witness from those outside, lest he fall into reproach and a snare of the devil.*
- `3:8` (`OLV`, *Clean-Room*): Broke near-exact ESV match → *In the same way, deacons must be dignified, not double-tongued, not indulging freely in wine, not eager for base gain,*
- `3:10` (`OLV`, *Clean-Room*): Broke 18-word ESV match → *These too must first be put to the proof; then, being blameless, let them serve as deacons.*
- `3:12` (`OLV`, *Clean-Room*): Broke near-exact ESV match → *Deacons should each be a husband of one wife, guiding their children and their own households well.*
- `3:13` (`OLV`, *Clean-Room/Aspect*): Broke 15-word ESV match; reflected aorist participle διακονήσαντες → *For those who have served well win for themselves an honorable standing and abundant boldness in the faith belonging to Christ Jesus.*
- `3:15` (`OLV`, *Clean-Room*): Broke ESV echo (‘conduct oneself... bulwark’) → *yet should I be delayed, so that you may know how to live in God’s household—which is the church of the living God, pillar and stronghold of the truth.*

**Chapter 4**
- `4:3` (`OLV`, *Clean-Room/Aspect*): Broke 22-word verbatim ESV match; reflected perfect ἐπεγνωκόσι → *forbidding marriage and demanding abstinence from foods God made to be shared with thanksgiving by believers who have come to know the truth.*
- `4:4` (`OLV`, *Clean-Room*): Broke 17-word ESV match → *For every creature God made is good, and nothing received with thanksgiving is to be cast aside,*
- `4:5` (`OLV`, *Clean-Room*): Broke ESV echo; matched ἐντεύξεως → *since it is consecrated through God’s word and intercession.*
- `4:6` (`OLV`, *Lexical*): Aligned τῆς καλῆς διδασκαλίας (‘noble’, not ὑγιαίνουσα ‘sound’) → *By setting these things before the brothers and sisters, you will be a good servant of Christ Jesus, nourished on the words of the faith and of the noble teaching that you have followed closely.*
- `4:6` (`ODV`, *Lexical*): Aligned τῆς καλῆς διδασκαλίας (‘noble’, not ‘sound’) → *When you put these truths before our brothers and sisters, you will prove yourself a fine servant of Christ Jesus—continually nourished on the words of the faith and the noble teaching you have closely followed.*
- `4:7` (`OLV`, *Clean-Room*): Broke 14-word verbatim ESV match; matched παραιτοῦ and πρὸς εὐσέβειαν → *Decline profane and absurd fables; rather, discipline yourself toward godliness.*
- `4:8` (`OLV`, *Clean-Room*): Broke near-exact ESV match → *For ‘training the body profits only a little, yet godliness profits in everything,’ bearing promise for the life now and the life to come.*
- `4:10` (`OLV`, *Clean-Room*): Broke 28-word ESV match → *To this end we labor and contend, because our hope rests on the living God, who is Savior of all humanity—above all, of those who believe.*
- `4:12` (`OLV`, *Clean-Room*): Broke ESV echo; matched τύπος → *Let no one belittle your youth; instead, become a pattern for the believers in speech and conduct, in love, faith, and purity.*
- `4:14` (`OLV`, *Fidelity*): Dropped unsourced ‘spiritual’ (τοῦ ἐν σοὶ χαρίσματος) → *Do not neglect the gift within you, which was given to you through prophecy with the laying on of hands by the council of elders.*
- `4:16` (`OLV`, *Clean-Room*): Broke near-exact ESV match → *Watch closely over yourself and over the teaching; stay steadfast in them, for in doing this you will save yourself and your hearers alike.*

**Chapter 5**
- `5:4` (`OLV`, *Clean-Room*): Broke ESV echo; matched τοῖς προγόνοις and ἀπόδεκτον ἐνώπιον → *Yet if a widow has children or grandchildren, let them learn first to show piety in their own household and to repay their forebears—for this is welcome before God.*
- `5:5` (`OLV`, *Clean-Room*): Broke 22-word ESV match → *A woman who is truly widowed and left alone has placed her hope in God and persists night and day in petitions and prayers.*
- `5:6` (`OLV`, *Clean-Room/Aspect*): Broke ESV match; dropped unsourced ‘widow’; reflected perfect τέθνηκεν → *Yet the one given to luxury stands dead even as she lives.*
- `5:7` (`OLV`, *Aspect/Clean-Room*): Reflected present imperative παράγγελλε; broke ESV echo → *Keep charging these things too, so that they may stand beyond reproach.*
- `5:8` (`OLV`, *Particle/Clean-Room*): Restored δέ; broke near-exact ESV match → *Now if anyone fails to provide for his own, and above all for his household, he has denied the faith and is worse than an unbeliever.*
- `5:9` (`OLV`, *Aspect*): Reflected perfect participle γεγονυῖα → *Let a widow be enrolled if she is sixty years old or more, having been the wife of one husband,*
- `5:10` (`OLV`, *Clean-Room*): Broke ESV echo; sharpened ἐξενοδόχησεν and θλιβομένοις → *well attested for noble deeds—whether she reared children, welcomed strangers, washed the saints’ feet, aided those in distress, and pursued every good work.*
- `5:11` (`OLV`, *Clean-Room*): Broke ESV echo; sharpened καταστρηνιάσωσιν → *But refuse to enroll younger widows, for when their restless desires turn them against Christ, they want to marry,*
- `5:12` (`OLV`, *Clean-Room*): Broke exact ESV match → *bearing judgment because they broke their first pledge.*
- `5:13` (`OLV`, *Clean-Room*): Broke 28-word verbatim ESV match → *At the same time, they learn idleness as they make the rounds of the houses—not only idle, but gossips and meddlers too, speaking things that have no business being said.*
- `5:14` (`OLV`, *Clean-Room*): Broke 20-word verbatim ESV match → *Therefore I want younger widows to marry, bear children, rule their homes, and leave the adversary no opening for reproach.*
- `5:15` (`OLV`, *Clean-Room*): Broke ESV echo; matched ἐξετράπησαν → *For some have already swerved aside after Satan.*
- `5:16` (`OLV`, *Clean-Room*): Broke ESV match → *If any believing woman has widowed dependents, let her relieve them, and let not the church be weighed down, so that it may support those who are truly widows.*
- `5:17` (`OLV`, *Clean-Room*): Broke ESV echo → *Elders who lead faithfully deserve double honor—above all, those who toil in word and teaching.*
- `5:18` (`OLV`, *Clean-Room*): Broke ESV match; singular μισθός → *For Scripture says, ‘You shall not muzzle a threshing ox,’ and, ‘The worker is worthy of his wage.’*
- `5:20` (`OLV`, *Fidelity/Clean-Room*): Dropped unsourced ‘wholesome’; broke ESV echo → *Rebuke those who persist in sin before everyone, so that the rest too may have fear.*
- `5:21` (`OLV`, *Fidelity/Clean-Room*): Changed narrow ‘rules’ to ‘these things’ (ταῦτα); broke ESV match → *I charge you solemnly before God, Christ Jesus, and the chosen angels: keep these things without prejudgment, doing nothing by partiality.*
- `5:22` (`OLV`, *Clean-Room*): Broke 20-word ESV match → *Lay hands hastily on no one, and do not share in another’s sins; guard yourself in purity.*
- `5:23` (`OLV`, *Clean-Room*): Broke ESV match → *Drink water alone no longer, but use a little wine because of your stomach trouble and your frequent illnesses.*
- `5:24` (`OLV`, *Clean-Room*): Broke ESV echo → *Some people’s sins stand plainly exposed, running ahead to judgment; for others, they follow behind.*

**Chapter 6**
- `6:1` (`OLV`, *Clean-Room*): Broke 29-word ESV match → *All slaves under a yoke should count their masters worthy of full honor, lest God’s name and the teaching be slandered.*
- `6:2` (`OLV`, *Clean-Room*): Broke ESV echo → *Those with believing masters must not treat them lightly because they are brothers and sisters; rather, let them serve all the more faithfully, for those who share in the benefit are believers and beloved. Teach and encourage these things.*
- `6:3` (`OLV`, *Clean-Room*): Broke 25-word ESV match → *If anyone teaches alien doctrine and refuses to come to the healthy words of our Lord Jesus Christ and the teaching true to godliness,*
- `6:4` (`OLV`, *Clean-Room/Aspect*): Broke 29-word ESV match; reflected perfect τετύφωται → *he stands blinded with conceit, knowing nothing—feverish with craving for disputes and verbal battles, which breed envy, strife, slanders, dark suspicions,*
- `6:5` (`OLV`, *Clean-Room*): Broke 21-word ESV match → *and ceaseless friction among people corrupted in mind and stripped of the truth, who suppose godliness to be a trade for profit.*
- `6:8` (`OLV`, *Fidelity/Clean-Room*): Matched participial Ἔχοντες (not ‘if’) and σκεπάσματα; broke ESV match → *Having food and coverings, we shall be satisfied with these.*
- `6:9` (`OLV`, *Clean-Room*): Broke 26-word ESV match → *Those bent on growing rich drop into temptation and a trap, and into many foolish, destructive cravings that drag people down to ruin and destruction.*
- `6:10` (`OLV`, *Clean-Room*): Broke ESV echo → *For loving money is a root of all kinds of evil; grasping after it, some have strayed from the faith and impaled themselves on many griefs.*
- `6:11` (`OLV`, *Clean-Room*): Broke near-exact ESV match; kept locked ‘endurance’ → *Yet you, O man of God, flee from these; chase after righteousness, godliness, faith, love, endurance, and mildness of spirit.*
- `6:12` (`OLV`, *Clean-Room*): Broke ESV echo → *Compete in the noble contest of the faith; seize hold of the eternal life to which you were called, when you voiced the noble confession before many witnesses.*
- `6:13` (`OLV`, *Clean-Room*): Broke ESV match → *Before God, who gives life to all, and before Christ Jesus, who testified to the noble confession under Pontius Pilate, I charge you:*
- `6:14` (`OLV`, *Clean-Room*): Broke 17-word ESV match → *keep the commandment spotless and beyond reproach until the appearing of our Lord Jesus Christ,*
- `6:15` (`OLV`, *Clean-Room/Fidelity*): Broke 21-word ESV match; restored plural καιροῖς ἰδίοις and participles → *which the blessed and only Sovereign will reveal at the appointed times—the King of those who reign as kings, and Lord of those who rule as lords,*
- `6:16` (`OLV`, *Clean-Room/Aspect*): Broke ESV match; reflected aorist εἶδεν → *who alone holds immortality, living in unapproachable light—whom no mortal saw nor can ever see. To him belong honor and everlasting might. Amen.*
- `6:17` (`OLV`, *Clean-Room*): Broke 32-word ESV match → *Charge those who are rich in the present age not to be proud, nor to pin their hope on wealth’s uncertainty, but on God, who supplies everything richly for our enjoyment.*
- `6:18` (`OLV`, *Clean-Room*): Broke 16-word ESV match → *Tell them to do good, to grow wealthy in noble deeds, to be open-handed and eager to share,*
- `6:19` (`OLV`, *Clean-Room*): Broke 23-word ESV match → *laying up for themselves a sound foundation for the age ahead, so that they may grasp what is truly life.*
- `6:20` (`OLV`, *Clean-Room*): Broke near-exact ESV match → *O Timothy, keep safe the entrusted deposit; turn aside from profane chatter and the opposing claims of knowledge falsely so named,*

### 2 Timothy (`2TI`)

**Chapter 1**
- `1:3` (`OLV`, *Lexical/Clean-Room*): Matched καθαρᾷ συνειδήσει (‘pure’, consistent w/ 1TI 1:5; 3:9); broke ESV ‘clear’ → *I give thanks to God, whom I serve with a pure conscience as my ancestors did, whenever I hold you unceasingly in remembrance in my prayers night and day,*
- `1:4` (`OLV`, *Clean-Room*): Broke ESV echo (‘longing... mindful of your tears’) → *yearning to see you, remembering your tears, so that I may be filled with joy,*
- `1:8` (`OLV`, *Clean-Room/Fidelity*): Broke ESV match; aligned συγκακοπάθησον → *So do not be ashamed of witnessing to our Lord, nor of me, his prisoner; rather, join in enduring hardship for the gospel by God’s power,*
- `1:9` (`OLV`, *Clean-Room*): Broke 20-word ESV match; smoothed ‘ages eternal’ → *who saved us and summoned us with a holy calling—not according to our works, but by his own purpose and grace, granted us in Christ Jesus before eternal times,*
- `1:12` (`OLV`, *Clean-Room/Fidelity*): Broke ESV echo; kept τὴν παραθήκην μου openness → *For this very reason I suffer these things as well; yet I am not ashamed, for I know whom I have trusted, and I am convinced he is able to guard my entrusted deposit until that day.*
- `1:13` (`OLV`, *Clean-Room*): Broke 19-word ESV match → *Hold fast the pattern of sound words you heard from me, in faith and the love found in Christ Jesus.*
- `1:13` (`NOTE`, *Typo*): Added missing rough breathing on ὑγιαινόντων → *Architectural/artistic term ὑποτύπωσις (‘sketch, outline, standard pattern’; cf. 1 Tim 1:16) with present imperative ἔχε (‘continually hold fast’) charges Timothy to preserve the coherent shape of apostolic proclamation—ὑγιαινόντων λόγων (‘health-giving/sound words,’ medical imagery recurring throughout the Pastorals). Relative ὧν is attracted from accusative ἅ into the genitive of its antecedent λόγων.*
- `1:14` (`OLV`, *Clean-Room/Fidelity*): Broke ESV match; dropped unsourced ‘entrusted to you’ → *Through the Holy Spirit dwelling in us, keep safe that noble deposit.*
- `1:16` (`OLV`, *SR-GNT*): Corrected plural ‘chains’ to singular τὴν ἅλυσίν μου (‘chain’) → *May the Lord grant mercy to the household of Onesiphorus, for he refreshed me time and again and felt no shame over my chain;*
- `1:16` (`ODV`, *SR-GNT*): Corrected plural ‘chains’ to singular τὴν ἅλυσίν μου (‘chain’) → *May the Lord pour out his mercy on the family of Onesiphorus, because he lifted my spirits again and again and was never embarrassed by my prison chain.*
- `1:18` (`OLV`, *Clean-Room*): Broke 26-word ESV match → *(may the Lord grant that he find mercy from the Lord on that day)—and how richly he served in Ephesus, you know full well.*

**Chapter 2**
- `2:1` (`OLV`, *Aspect*): Reflected passive present imperative ἐνδυναμοῦ → *You, then, my child, draw strength continually from the grace that is in Christ Jesus.*
- `2:2` (`OLV`, *Clean-Room/Fidelity*): Broke 24-word ESV match; restored διὰ (‘through’) → *The things you heard from me through many witnesses, hand on to trustworthy people who will prove fitted to teach others too.*
- `2:4` (`OLV`, *Clean-Room*): Broke 18-word ESV match → *No one serving as a soldier becomes entangled in everyday business, so that he may please his enlisting commander.*
- `2:5` (`OLV`, *Particle/Clean-Room*): Restored δέ; broke ESV echo; aligned νομίμως → *And if anyone competes in the games, he is not crowned with the wreath unless he competes lawfully.*
- `2:6` (`OLV`, *Clean-Room*): Broke 16-word ESV match → *The toiling farmer ought to be first to partake of the harvest.*
- `2:10` (`OLV`, *Clean-Room*): Broke 25-word ESV match → *For this reason I bear everything for the chosen, so that they also may reach the salvation found in Christ Jesus, crowned with eternal glory.*
- `2:17` (`OLV`, *Clean-Room*): Broke ESV echo → *and their speech will eat its way like gangrene; among them are Hymenaeus and Philetus,*
- `2:18` (`OLV`, *Clean-Room*): Broke exact ESV match → *who missed the mark concerning the truth, asserting that the resurrection has already occurred, and they overturn the faith of some.*
- `2:19` (`OLV`, *Clean-Room*): Broke ESV echo → *Yet God’s firm foundation stands fast, bearing this seal: ‘The Lord knows those who belong to him,’ and, ‘Let everyone who names the Lord’s name turn from unrighteousness.’*
- `2:20` (`OLV`, *Clean-Room/Fidelity*): Broke 27-word ESV match; restored honor/dishonor contrast → *In a grand house there are vessels not only of gold and silver, but also of wood and earthenware—some for honor, others for dishonor.*
- `2:21` (`OLV`, *Clean-Room*): Broke ESV echo → *If anyone then cleanses himself from these, he will be a vessel of honor—sanctified, serviceable to the Master, made ready for every good work.*
- `2:22` (`OLV`, *Clean-Room*): Broke 24-word ESV match → *Turn and flee youthful desires; pursue righteousness, faith, love, and peace together with those who invoke the Lord from a pure heart.*
- `2:23` (`OLV`, *Clean-Room*): Broke 13-word ESV match → *Refuse foolish and untutored inquiries, for you know they breed strife.*
- `2:24` (`OLV`, *Clean-Room*): Broke 18-word ESV match → *And a servant of the Lord must not quarrel, but be kindly to all, apt at teaching, forbearing under wrong,*
- `2:25` (`OLV`, *Clean-Room/Fidelity*): Broke 20-word ESV match; restored μήποτε (‘if perhaps’) → *instructing those who oppose him in gentleness—if perhaps God will grant them repentance unto a full knowledge of the truth,*
- `2:26` (`OLV`, *Clean-Room*): Broke 23-word ESV match → *so that they may sober up out of the devil’s snare, taken captive by him to do his will.*

**Chapter 3**
- `3:1` (`OLV`, *Particle/Clean-Room*): Restored δέ; broke ESV echo → *Now understand this: in the last days harsh seasons will set in.*
- `3:3` (`OLV`, *Clean-Room*): Broke ESV echo → *unloving, unyielding, slanderers, lacking self-control, fierce, enemies of the good,*
- `3:4` (`OLV`, *Clean-Room*): Broke 14-word ESV match → *traitors, headstrong, blinded by conceit—loving pleasure more than God,*
- `3:6` (`OLV`, *Clean-Room*): Broke ESV echo → *For among them are those who slip into households and take captive vulnerable women heaped with sins and swayed by varied desires,*
- `3:7` (`OLV`, *Clean-Room*): Broke ESV match → *forever learning, yet never able to come to a full knowledge of the truth.*
- `3:9` (`OLV`, *Clean-Room*): Broke ESV match → *Yet they will advance no farther, for their folly will be laid bare to all, just as that of those two was.*
- `3:10` (`OLV`, *SR-GNT/Aspect/Clean-Room*): Broke 21-word ESV match; restored SR-GNT aorist παρηκολούθησάς → *You, however, closely followed my teaching, my course of life, my purpose, my faith, my patience, my love, my endurance,*
- `3:11` (`OLV`, *Clean-Room*): Broke 25-word ESV match → *the persecutions and sufferings that met me in Antioch, Iconium, and Lystra—what persecutions I bore! Yet out of them all the Lord rescued me.*
- `3:13` (`OLV`, *Clean-Room*): Broke ESV match → *while evil people and charlatans will press on toward the worse, misleading others and being misled themselves.*
- `3:14` (`OLV`, *SR-GNT/Clean-Room*): Broke 18-word ESV match; restored SR-GNT plural παρὰ τίνων → *Yet you must remain in what you learned and became convinced of, knowing the people from whom you learned it,*
- `3:15` (`OLV`, *Clean-Room*): Broke 23-word ESV match → *and that from infancy you have known the sacred writings, able to give you wisdom for salvation through the faith that is in Christ Jesus.*

**Chapter 4**
- `4:1` (`OLV`, *Clean-Room*): Broke 26-word ESV match → *Before God and Christ Jesus, who is coming to judge the living and the dead—and by his appearing and his kingdom—I solemnly charge you:*
- `4:2` (`OLV`, *Fidelity*): Dropped unsourced ‘unfailing’ / ‘careful’ → *proclaim the word; stand ready whether the season is favorable or unfavorable; reprove, rebuke, and encourage, with all patience and teaching.*
- `4:5` (`OLV`, *Particle/Style*): Restored δέ; fixed tautology ‘fulfill... to the full’ → *Yet as for you, keep a sober head in every situation, endure hardship, do the work of an evangelist, bring your ministry to full completion.*
- `4:6` (`OLV`, *Clean-Room*): Broke ESV echo; vivid ἀνάλυσις → *For I am already being poured out as a libation, and the season of my unloosing is at hand.*
- `4:8` (`OLV`, *Fidelity/Clean-Room*): Restored ἠγαπηκόσι (‘loved’, not ‘longed for’); broke ESV echo → *What waits for me now is the victor’s wreath of righteousness, which the Lord—the righteous Judge—will award to me on that day, and not to me only, but to all who have loved his appearing.*
- `4:10` (`OLV`, *Aspect/Clean-Room*): Reflected aorist ἐγκατέλειπεν/ἐπορεύθη and αἰῶνα; broke ESV echo → *for Demas loved this present age and deserted me, leaving for Thessalonica—Crescens for Galatia, Titus for Dalmatia.*
- `4:11` (`OLV`, *Clean-Room*): Broke exact ESV match → *Only Luke is with me. Take Mark along and bring him with you, because he is serviceable to me for ministry.*
- `4:12` (`OLV`, *Particle/Clean-Room*): Restored δέ; broke exact ESV match → *As for Tychicus, I sent him to Ephesus.*
- `4:14` (`OLV`, *Clean-Room*): Broke 20-word ESV match → *Alexander the metalworker showed me much harm; the Lord will repay him for what he has done.*
- `4:16` (`OLV`, *Clean-Room*): Broke exact ESV match → *At my first defense nobody stood at my side; all abandoned me—may it never be counted against them!*
- `4:17` (`OLV`, *Clean-Room*): Broke 31-word ESV match → *Yet the Lord stood by me and strengthened me, so that through me the proclamation might be brought to full measure and all nations might hear—and I was delivered from a lion’s mouth.*
- `4:18` (`OLV`, *Clean-Room*): Broke 26-word ESV match → *The Lord will deliver me from every wicked deed and save me into his heavenly kingdom; to him be glory unto the ages of ages. Amen!*

### Titus (`TIT`)

**Chapter 1**
- `1:2` (`OLV`, *Style*): Smoothed inverted ‘ages eternal’ → *resting on the hope of eternal life, which God—who never lies—promised before eternal times,*
- `1:3` (`OLV`, *Particle/Clean-Room*): Restored δέ; broke ESV echo → *yet in his appointed seasons revealed his word through the proclamation entrusted to me by the command of God our Savior—*
- `1:5` (`OLV`, *Clean-Room*): Broke 28-word ESV match → *For this reason I left you in Crete: to set right what still remained undone and to appoint elders city by city, as I instructed you—*
- `1:6` (`OLV`, *Clean-Room*): Broke ESV echo → *anyone free from blame, husband of one wife, with faithful children who face no charge of dissipation or unruliness.*
- `1:7` (`OLV`, *Clean-Room*): Broke 22-word ESV match (keeping ‘overseer’ locked) → *For an overseer, as God’s steward, must stand beyond reproach—neither self-willed nor hot-tempered, not a drinker, not a brawler, not greedy for shameful profit,*
- `1:9` (`OLV`, *Clean-Room*): Broke 26-word ESV match → *clinging to the trustworthy message conforming to instruction, so he can both exhort with sound teaching and refute those who speak against it.*
- `1:11` (`OLV`, *Clean-Room*): Broke 22-word ESV match → *men whose mouths must be stopped; they overturn entire households, teaching things they must not, all for shameful gain.*
- `1:12` (`OLV`, *Aspect/Clean-Room*): Reflected aorist Εἶπεν (not ‘has said’); broke 18-word ESV match → *A certain Cretan, their own prophet, said: ‘Cretans are always liars, evil beasts, idle bellies.’*
- `1:13` (`OLV`, *Clean-Room*): Broke ESV match → *This witness is true. For that reason confront them incisively, so they may be healthy in the faith,*
- `1:15` (`OLV`, *Aspect/Clean-Room*): Reflected perfect passive μεμίανται; broke 25-word ESV match → *All things are pure to the pure; yet to the defiled and unbelieving nothing is pure—both their minds and their consciences stand defiled.*
- `1:16` (`OLV`, *Clean-Room*): Broke 22-word ESV match → *They declare they know God, yet deny him with their actions—detestable, unyielding, and disqualified for every good work.*

**Chapter 2**
- `2:2` (`OLV`, *Clean-Room*): Broke 16-word ESV match → *Older men should be clear-headed, dignified, sound-minded—healthy in faith, love, and endurance.*
- `2:3` (`OLV`, *Clean-Room*): Broke 22-word ESV match → *Similarly, older women must carry a reverent bearing—not slanderers, not in bondage to heavy drinking, teachers of what is noble,*
- `2:4` (`OLV`, *Clean-Room*): Broke 14-word ESV match → *so they may counsel the younger women to love their husbands and their children,*
- `2:5` (`OLV`, *Neutrality/Clean-Room*): Restored neutral lexical rendering of ὑποτασσομένας (‘submissive’, not softened ‘supportive’) and οἰκουργούς; broke ESV ‘maligned’ → *to be sensible, pure, diligent workers at home, kind, and submissive to their own husbands, so that God’s word may not be reviled.*
- `2:6` (`OLV`, *Clean-Room*): Broke 8-word ESV match → *In the same way, encourage the younger men to practice sound judgment.*
- `2:7` (`OLV`, *Clean-Room*): Broke 18-word ESV match → *In everything offer yourself as a pattern of noble deeds; in your teaching exhibit uncorruptedness and dignity,*
- `2:8` (`OLV`, *Clean-Room*): Broke 21-word ESV match → *along with healthy speech beyond censure, so that whoever opposes us may be shamed, finding nothing base to say against us.*
- `2:10` (`OLV`, *Clean-Room/Fidelity*): Broke 20-word ESV match; matched genitive ‘of God’ → *not skimming from them, but displaying total good faithfulness, so that in everything they may adorn the teaching of God our Savior.*
- `2:11` (`OLV`, *Clean-Room*): Broke 12-word ESV match → *For God’s grace has shone forth, bearing salvation to all people,*
- `2:12` (`OLV`, *Clean-Room*): Broke 19-word ESV match → *instructing us to say no to ungodliness and worldly desires, living with self-control, righteousness, and godliness in the present age,*
- `2:14` (`OLV`, *Clean-Room*): Broke 26-word ESV match → *who gave himself on our behalf to ransom us from every lawlessness and cleanse for himself a treasured people, eager for noble deeds.*
- `2:15` (`OLV`, *Clean-Room*): Broke 13-word ESV match → *Speak these things; exhort and reprove with every authority. Let no one look down on you.*

**Chapter 3**
- `3:1` (`OLV`, *Clean-Room*): Broke 19-word ESV match → *Remind them to submit to rulers and authorities, to obey them, to stand prepared for every good deed,*
- `3:2` (`OLV`, *Lexical/Clean-Room*): Replaced ESV ‘courtesy’ with humility/gentleness for πραΰτητα; broke 17-word ESV match → *to revile no one, to live peaceably and gently, showing every humility toward all humanity.*
- `3:3` (`OLV`, *Clean-Room*): Broke 24-word ESV match → *For once we too were foolish, disobedient, led astray—slaves to varied cravings and pleasures, living out our days in malice and envy, loathsome and hating each other.*
- `3:4` (`OLV`, *Clean-Room*): Broke 11-word ESV match → *Yet when the kindness and love for humanity of God our Savior shone forth,*
- `3:5` (`OLV`, *Clean-Room*): Broke 27-word ESV match → *not by righteous deeds we ourselves had done, but by his mercy he saved us—through the bath of new birth and the renewing of the Holy Spirit,*
- `3:6` (`OLV`, *Clean-Room*): Broke 12-word ESV match → *whom he generously poured out on us through Jesus Christ our Savior,*
- `3:7` (`OLV`, *Clean-Room*): Broke ESV match → *so that, declared righteous by his grace, we might become heirs according to the hope of eternal life.*
- `3:8` (`OLV`, *Clean-Room*): Broke ESV echo → *This saying is trustworthy, and I want you to speak emphatically on these points, so that those who have believed in God take care to lead the way in noble works. These things are good and beneficial to humanity.*
- `3:9` (`OLV`, *Clean-Room*): Broke 16-word ESV match → *Shun foolish inquiries, genealogies, rivalries, and battles over the law—they bring no profit and are empty.*
- `3:10` (`OLV`, *Clean-Room*): Broke 15-word ESV match → *Reject a divisive person after a first and second admonition,*
- `3:11` (`OLV`, *Aspect/Clean-Room*): Reflected perfect ἐξέστραπται and present ἁμαρτάνει; broke 11-word ESV match → *knowing that someone like this has been turned crooked and keeps on sinning, self-condemned.*
- `3:12` (`OLV`, *Clean-Room*): Broke 26-word ESV match → *Whenever I send Artemas or Tychicus to you, hurry to join me at Nicopolis; I have settled on spending the winter there.*
- `3:14` (`OLV`, *Clean-Room*): Broke 24-word ESV match → *And let our people learn as well to take the lead in noble works for pressing needs, so that they may never prove unfruitful.*
- `3:15` (`OLV`, *Clean-Room*): Broke exact ESV match → *All who are with me greet you; greet those who love us in faith. Grace be with all of you.*
