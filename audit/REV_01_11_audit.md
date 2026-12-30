# Pass 2 Adversarial Fidelity & Clean-Room Audit Log — Revelation 1–11 (`REV` 1–11)

- **Scope:** `REV` chapters 1–11 (11 chapters, 194 verses)
- **Auditor Model:** `Gemini Helium (High)`
- **Base Text:** Statistical Restoration Greek New Testament (SR-GNT, CC BY 4.0) cross-checked against Robinson-Pierpont Byzantine Majority Text (`data/nt/REV/ch_01.json`–`ch_11.json`)
- **Charter & Glossary:** `CHARTER.md`, `data/nt/glossary_revelation.json` (43 locked entries)
- **Canonical Output:** `translations/nt/REV/ch_01.json`–`ch_11.json`
- **Total Itemized Edits Applied:** **108** (**62** manuscript/apparatus/siglum corrections + **46** clean-room originality & Greek fidelity revisions)

---

## 1. Executive Summary of Hard-Gate Validation

| Validation Gate | Requirement | Result |
| :--- | :--- | :--- |
| JSON Validity & Schema | Exact top-level & verse keys, `auditor_model: "Gemini Helium (High)"` | **PASS** (11/11 files) |
| Verse Count Parity | Exact match to `data/nt/REV/ch_01..11.json` | **PASS** (194/194 verses) |
| `byzantine_only` Flag Parity | Exact match to source flags | **PASS** (0 mismatches) |
| `is_poetry: true` Flags | `4:8, 4:11, 5:9–10, 5:12–13, 7:10, 7:12, 11:15, 11:17–18` | **PASS** (exact 11-verse set) |
| Single Brackets in `OLV`/`ODV` | 0 single inline `[...]` brackets (`[[ ... ]]` only for `byzantine_only`) | **PASS** (0 violations) |
| Straight ASCII Quotes | 0 straight `'` or `"` anywhere incl. pericopes & `exegetical_note` | **PASS** (0 violations) |
| Balanced Curly Quotes | `‘ ’` primary, `“ ”` nested across chapter speech streams & notes | **PASS** (0 errors) |
| Word Ratios vs. SR-GNT | Strictly `0.65x–2.85x` across all 3 tiers (582 checks) | **PASS** (min `0.68x` at `7:12.dynamic`, max `2.27x` at `3:11.dynamic`) |
| Papyrus Sigla Normalization | Unicode superscripts (`𝔓¹⁸`, `𝔓⁴⁷`), zero plain `P47`/`𝔓18` | **PASS** (0 unnormalized) |
| Manuscript Extant Ranges | Zero phantom/lacunose `𝔓⁴⁷`, `C`, `Q`, or `𝔓¹⁸` citations | **PASS** (0 anomalies after 53+ fixes) |
| Locked Glossary Integrity | `ζῷον` vs. `θηρίον`, `φιάλη`, `λυχνία`, `ἀρνίον`, `βιβλίον`, `σφάζω`, `θρόνος`, `ἄβυσσος`, `σάλπιγξ`, `σφραγίς`, `ὑπομονή`, `ἀδελφοί`, etc. | **PASS** (0 drift / 0 `beast` bleed / 0 `vial` / 0 `candlestick`) |

---

## 2. Key SR-GNT Textual Crux Verification

| Reference | SR-GNT Reading Verified | Byzantine / TR Alternative | Audit Result |
| :--- | :--- | :--- | :--- |
| `REV 1:5` | `λύσαντι ἡμᾶς ἐκ` (‘having freed/released us out of’) | `λούσαντι ... ἀπό` (‘washed’) | **PASS + FIXED** — Normalized `𝔓18`→`𝔓¹⁸`, removed lacunose `C` (`1:3–3:19`), refined phonology note (`Υ` vs. `ΟΥ`, not strict itacism), refreshed `OLV`. |
| `REV 1:11` | Shorter SR-GNT text (omits TR `Ἐγώ εἰμι τὸ Ἄλφα...`) | TR assimilation from 1:8, 17 | **PASS + FIXED** — Removed lacunose `C` (`1:3–3:19`). |
| `REV 2:27–28` | `συντρίβεται` (present passive); v. 28 opens with `ὡς κἀγὼ εἴληφα` | `συντριβήσεται` (future); clause in v. 27 | **PASS** — Exact versification & aspect verified. |
| `REV 3:2` | `ἔμελλον ἀποθανεῖν` (‘were about to die’) & anarthrous `σου ἔργα` | `ἔμελλες ἀποβάλλειν` & `σου τὰ ἔργα` | **PASS + POLISHED** — Refreshed `OLV` to reflect anarthrous `σου ἔργα` and break ESV echo. |
| `REV 3:7` | `τὴν κλεῖν Δαυίδ ... καὶ κλείων καὶ οὐδεὶς ἀνοίγει` | `τοῦ Δαυίδ ... κλείσει αὐτήν ... ἀνοίξει` | **PASS** — Exact SR-GNT syntax preserved. |
| `REV 3:15` | `Ὄφελος` (wish-particle variant) | `ὄφελον` | **PASS** — Accurately rendered & annotated. |
| `REV 5:4` | `εὑρεθήσεται` (future passive, omits `ἐγώ`) | `ἐγώ ... εὑρέθη` (aorist passive) | **PASS** — Preserved across all 3 tiers & note. |
| `REV 5:9–10` | v. 9 `ἡμᾶς`; v. 10 `αὐτούς`, `βασιλείαν καὶ ἱερεῖς`, `βασιλεύσουσιν` | BYZ `βασιλεῖς`; TR `ἡμᾶς ... βασιλεῖς ... βασιλεύσομεν` | **PASS + CRITICAL FIX** — Corrected bogus `ℵ A` attribution for present `βασιλεύουσιν`: `ℵ` reads **future** `βασιλεύσουσιν` (`A, 046, 1006, 1611` read present `βασιλεύουσιν`); refreshed `OLV` poetry. |
| `REV 6:1, 3, 5, 7` | Single imperative `Ἔρχου` (no `καὶ βλέπε`) | BYZ `Ἔρχου καὶ ἴδε` (vv. 1, 5, 7); TR `καὶ βλέπε` | **PASS + FIXED** — Removed lacunose `C` (`6:1–7:13`) from notes. |
| `REV 6:17` | Plural `αὐτῶν` (‘their wrath’) | BYZ singular `αὐτοῦ` (‘his wrath’) | **PASS + FIXED** — Removed lacunose `C` (`6:1–7:13`). |
| `REV 8:13` | `ἀετοῦ` (‘eagle’) + accusative `τοὺς κατοικοῦντας` | TR `ἀγγέλου` (‘angel’); BYZ dative `τοῖς κατοικοῦσιν` | **PASS + FIXED** — Removed non-extant `P47` (`𝔓⁴⁷` starts at `9:10`) and spurious `Q` siglum. |
| `REV 9:21` | `φαρμάκων` (‘magic-potions / sorceries’) & `πονηρίας` (‘wickedness’) | BYZ `φαρμακειῶν` & `πορνείας` | **PASS + FIXED** — Removed lacunose `C` (`9:17–10:9`), moved `A` to `φαρμακειῶν`, normalized `P47`→`𝔓⁴⁷`. |
| `REV 11:12` | 3rd pl. `ἤκουσαν` (‘they heard’) & `Ἀνάβατε` | BYZ 1st sg. `ἤκουσα` & `Ἀνάβητε` | **PASS + FIXED** — Removed lacunose `C` (`11:4–16:12`), normalized `P47`→`𝔓⁴⁷`. |
| `REV 11:15` | Singular `ἡ βασιλεία τοῦ κόσμου` | TR plural `αἱ βασιλεῖαι` | **PASS + POLISHED** — Refreshed `OLV` hymn away from verbatim ESV. |
| `REV 11:17` | Omits `καὶ ὁ ἐρχόμενος`; includes `καί` before `ὅτι` | TR imports `καὶ ὁ ἐρχόμενος` | **PASS + FIXED** — Removed lacunose `C` (`11:4–16:12`), normalized `P47`→`𝔓⁴⁷`, polished `OLV`. |
| `REV 11:19` | Includes `καὶ σεισμός` & possessive `αὐτοῦ` | BYZ omits `καὶ σεισμός`, reads `τοῦ κυρίου` | **PASS + FIXED** — Removed lacunose `C` (`11:4–16:12`), normalized `P47`→`𝔓⁴⁷`, polished `OLV`. |

---

## 3. Systematic Manuscript Extant-Range Corrections

Two major lacuna-range errors affected draft `exegetical_note` witness lists and were audited and corrected across all 194 verses:

- **Codex Ephraemi Rescriptus (`C`, 04)** — extant in `REV 1–11` **only** at `1:1–2`, `3:20–5:14`, `7:14–17`, `8:5–9:16`, and `10:10–11:3`. Removed phantom `C` citations from lacunae `1:3–3:19` (`1:5, 1:11`), `6:1–7:13` (`6:1–17`, `7:1–11`), `8:1–8:4` (`8:1, 8:3`), `9:17–10:9` (`9:21`, `10:1–9`), and `11:4–16:12` (`11:4–19`).
- **Papyrus 47 (`𝔓⁴⁷`, P. Chester Beatty III)** — extant in `REV 1–11` at `9:10–11:3` and `11:5–11:19` (**lacuna at `11:4`!**). Removed phantom `P47` citations from `8:11`, `8:13`, `9:2`, `9:4`, `9:5`, `9:6`, `9:7`, `9:8`, and `11:4`, and normalized all valid citations (`9:10, 11, 15, 19, 20, 21`, `10:1, 2, 6, 7, 8, 10`, `11:1, 2, 5, 9–14, 16–19`) to Unicode superscript `𝔓⁴⁷`.
- **Papyrus 18 (`𝔓¹⁸`)** — normalized `𝔓18` → `𝔓¹⁸` at `1:5` (extant `1:4–7`).
- **Spurious `Q` siglum** — removed `Q` at `8:13` (Gospels Codex Guelferbytanus B, not Revelation; retained `046`).
- **`REV 5:10` Codex Sinaiticus (`ℵ`)** — corrected misattribution: `ℵ` supports **future** `βασιλεύσουσιν`, whereas `A, 046, 1006, 1611` support present `βασιλεύουσιν`.

---

## 4. Complete Itemized Edit Log (108 Edits)

### A. Clean-Room Originality & Greek Fidelity Revisions (46 edits)

- **`REV 1:4` (`literary`)** — Clean-room OLV: break ESV echo (‘Grace to you and peace from him who is and who was and who is to come’); align ὁ ἐρχόμενος literally as ‘who is coming’.
  - *Before:* John, to the seven churches in the province of Asia: Grace to you and peace from the One who is and who was and who is to come, and from the seven spirits before his throne,
  - *After:* John, to the seven churches in the province of Asia: Grace and peace to you from the One who is, who was, and who is coming, and from the seven spirits standing before his throne,
- **`REV 1:5` (`literary`)** — Clean-room OLV: break verbatim ESV echo (‘To him who loves us and has freed us from our sins by his blood’); reflect genitive τῶν νεκρῶν and λύσαντι (‘released’).
  - *Before:* and from Jesus Christ, the faithful witness, the firstborn from the dead, and the ruler of the kings of the earth. To him who loves us and has freed us from our sins by his blood,
  - *After:* and from Jesus Christ—the faithful witness, the firstborn of the dead, and the sovereign over the kings of the earth. To the One who loves us and has released us from our sins by his blood,
- **`REV 1:6` (`literary`)** — Clean-room OLV: break ESV echo (‘made us a kingdom, priests to his God and Father, to him be glory and dominion’); preserve Greek definite articles ἡ δόξα καὶ τὸ κράτος.
  - *Before:* and has made us a kingdom, priests to his God and Father—to him be glory and dominion forever. Amen!
  - *After:* and formed us into a kingdom, priests for his God and Father—to him belong the glory and the dominion forever! Amen.
- **`REV 1:7` (`literary`)** — Clean-room OLV: break ESV/KJV echo (‘Behold, he is coming... Even so! Amen!’); render Ναί literally as ‘Yes!’ and κόψονται concretely.
  - *Before:* Behold, he is coming with the clouds, and every eye shall see him, even those who pierced him; and all the tribes of the earth shall wail in mourning over him. Even so! Amen!
  - *After:* Look, he comes with the clouds! Every eye shall see him, even those who pierced him; and all the tribes of the earth shall beat their breasts in lament over him. Yes! Amen!
- **`REV 1:8` (`literary`)** — Clean-room OLV & consistency: align divine title with 1:4 (‘who is, who was, and who is coming’) and break ESV echo.
  - *Before:* ‘I am the Alpha and the Omega,’ says the Lord God, ‘who is and who was and who is to come, the Almighty.’
  - *After:* ‘I am the Alpha and the Omega,’ says the Lord God, ‘the One who is, who was, and who is coming, the Almighty.’
- **`REV 1:8` (`dynamic`)** — SR-GNT fidelity ODV: remove interpolated gloss ‘—the first and the last’ from direct divine speech (avoid importing 1:17/TR addition into 1:8).
  - *Before:* ‘I am the Alpha and the Omega—the first and the last,’ declares the Lord God, ‘the One who is, who always was, and who is coming, the Almighty Ruler over all.’
  - *After:* ‘I am the Alpha and the Omega,’ declares the Lord God, ‘the One who is, who always was, and who is coming, the Almighty Ruler over all.’
- **`REV 1:9` (`literary`)** — Clean-room OLV: break ESV echo; preserve συγκοινωνός (‘fellow sharer’) and ἐγενόμην (‘found myself’).
  - *Before:* I, John, your brother and companion in the tribulation, the kingdom, and the patient endurance that are ours in Jesus, was on the island called Patmos on account of the word of God and the testimony of Jesus.
  - *After:* I, John, your brother and fellow sharer in the affliction, the kingdom, and the patient endurance in Jesus, found myself on the island called Patmos because of the word of God and the testimony of Jesus.
- **`REV 1:12` (`literary`)** — Clean-room OLV: break verbatim ESV echo (‘Then I turned to see the voice that was speaking to me, and on turning I saw seven golden lampstands’).
  - *Before:* Then I turned to see the voice that was speaking with me, and on turning I saw seven golden lampstands,
  - *After:* I turned around to look at the voice that was speaking with me, and as I turned, I saw seven golden lampstands,
- **`REV 1:13` (`dynamic`)** — Greek fidelity ODV: replace interpretive ‘priestly’ (not in Greek ποδήρη) with concrete ‘flowing’ (priestly allusion remains in exegetical_note).
  - *Before:* and standing among the lampstands was someone like a son of man, wearing a long priestly robe that reached his feet, with a band of gold wrapped high across his chest.
  - *After:* and standing among the lampstands was someone like a son of man, wearing a long flowing robe that reached his feet, with a band of gold wrapped high across his chest.
- **`REV 1:14` (`literary`)** — Clean-room OLV: refresh cadence away from ESV (‘white, like white wool, like snow’).
  - *Before:* His head and his hair were white as white wool, white as snow; his eyes were like a flame of fire;
  - *After:* His head and hair were as white as wool—as white as snow; and his eyes were like a flame of fire;
- **`REV 1:15` (`literary`)** — Clean-room & fidelity OLV: replace NIV echo ‘roar of rushing waters’ with literal ‘sound of many waters’ (φωνὴ ὑδάτων πολλῶν).
  - *Before:* his feet were like burnished bronze glowing as in a furnace, and his voice was like the roar of rushing waters.
  - *After:* his feet were like burnished bronze glowing as in a furnace, and his voice was like the sound of many waters;
- **`REV 1:16` (`literary`)** — Clean-room & fidelity OLV: remove ungrounded ‘full’ (ἐν τῇ δυνάμει αὐτοῦ) and break ESV echo (‘like the sun shining in full strength’).
  - *Before:* In his right hand he held seven stars, and from his mouth came forth a sharp two-edged sword, and his countenance was like the sun shining in its full power.
  - *After:* In his right hand he held seven stars, and out of his mouth issued a sharp two-edged sword; his countenance shone like the sun in its power.
- **`REV 1:17` (`literary`)** — Clean-room OLV: break verbatim ESV echo (‘When I saw him, I fell at his feet as though dead. But he laid his right hand on me, saying’).
  - *Before:* When I saw him, I fell at his feet as though dead. But he laid his right hand upon me, saying, ‘Do not be afraid! I am the First and the Last,
  - *After:* When I saw him, I dropped at his feet like one dead. Yet he placed his right hand upon me and said, ‘Do not be afraid—I am the First and the Last,
- **`REV 1:18` (`literary`)** — Clean-room & aspect OLV: break ESV echo (‘I died, and behold I am alive forevermore’) and mirror aorist ἐγενόμην νεκρός.
  - *Before:* and the Living One. I died, and behold, I am alive forever and ever, and I hold the keys of Death and of Hades.
  - *After:* and the Living One! I became dead, and look, I am alive forever and ever, and I hold the keys of Death and of Hades.
- **`REV 2:2` (`literary`)** — Clean-room OLV: break ESV echo while preserving κόπος, ὑπομονή, ἐπείρασας, ψευδεῖς.
  - *Before:* I know your works, your hard toil, and your patient endurance, and that you cannot tolerate evil people; you have tested those who claim to be apostles and are not, and have found them to be false.
  - *After:* I know your works, your labor, and your patient endurance, and that you cannot endure evil people. You put to the test those claiming to be apostles who are not, and uncovered them as false.
- **`REV 2:4` (`literary`)** — Clean-room OLV: break verbatim ESV echo (‘abandoned the love you had at first’) and reflect Greek τὴν ἀγάπην σου τὴν πρώτην.
  - *Before:* Yet I hold this against you: you have abandoned the love you had at first.
  - *After:* Yet I have this charge against you: you have left behind your first love.
- **`REV 2:5` (`literary`)** — Clean-room OLV: break verbatim ESV echo; vivid rendering of κινήσω (‘dislodge’).
  - *Before:* Remember, therefore, from what height you have fallen; repent and do the works you did at first. If you do not, I am coming to you and will remove your lampstand from its place, unless you repent.
  - *After:* Remember, then, from where you have fallen; repent, and practice the works you did at first. Otherwise, I am coming to you and will dislodge your lampstand from its place—unless you repent.
- **`REV 2:6` (`literary`)** — Clean-room OLV: break ESV echo (‘Yet this you have: you hate the works of the Nicolaitans’).
  - *Before:* Yet you have this to your credit: you hate the deeds of the Nicolaitans, which I also hate.
  - *After:* Still, you have this: you hate the works of the Nicolaitans, as I also hate them.
- **`REV 2:7` (`literary`)** — Clean-room OLV: break ESV echo (‘I will grant to eat of the tree of life’); reflect casus pendens δώσω αὐτῷ φαγεῖν.
  - *Before:* Let anyone who has an ear hear what the Spirit says to the churches. To the one who conquers, I will grant the right to eat from the tree of life, which stands in the Paradise of God.’
  - *After:* Whoever has an ear, let him listen to what the Spirit says to the churches. To the one who conquers, I will give him to eat from the tree of life, which is in the Paradise of God.’
- **`REV 2:10` (`literary`)** — Clean-room OLV: break ESV echo (‘Be faithful unto death’); clarify imperative Γίνου.
  - *Before:* Do not fear what you are about to suffer. Behold, the devil is about to cast some of you into prison so that you may be tested, and you will suffer affliction for ten days. Prove faithful unto death, and I will give you the crown of life.
  - *After:* Do not fear what you are about to suffer. Behold, the devil is about to cast some of you into prison so that you may be tested, and you will suffer affliction for ten days. Remain faithful until death, and I will give you the crown of life.
- **`REV 3:1` (`literary`)** — Clean-room OLV: break ESV echo (‘reputation of being alive’) and restore literal ὄνομα wordplay with v. 4.
  - *Before:* And to the angel of the church in Sardis write: ‘Thus says the One who holds the seven spirits of God and the seven stars: I know your works; you have a reputation for being alive, yet you are dead.
  - *After:* And to the angel of the church in Sardis write: ‘Thus says the One who holds the seven spirits of God and the seven stars: I know your works; you bear the name of being alive, yet you are dead.
- **`REV 3:2` (`literary`)** — Clean-room & fidelity OLV: break ESV echo; reflect anarthrous σου ἔργα and SR-GNT ἃ ἔμελλον ἀποθανεῖν.
  - *Before:* Wake up and strengthen what remains and was about to die, for I have not found your works brought to completion in the sight of my God.
  - *After:* Be watchful, and strengthen what remains—things on the brink of dying—for I have found no works of yours completed before my God.
- **`REV 3:3` (`literary`)** — Clean-room & fidelity OLV: break ESV echo; preserve πῶς, continuous μνημόνευε/τήρει, and emphatic οὐ μὴ γνῷς.
  - *Before:* Remember, therefore, how you received and heard the message; hold fast to it and repent. If you will not wake up, I will come like a thief, and you will never know at what hour I will come upon you.
  - *After:* Keep in mind, therefore, how you received and heard; guard it and repent! If you fail to stay watchful, I will arrive like a thief, and you shall by no means know at what hour I will come upon you.
- **`REV 3:4` (`literary`)** — Clean-room & aspect OLV: break ESV echo; preserve aorist ἐμόλυναν (‘did not stain’).
  - *Before:* Yet you have a few names in Sardis who have not stained their garments, and they shall walk with me in white, for they are worthy.
  - *After:* Still, you have a few names in Sardis who did not stain their garments; they shall walk alongside me in white, because they are worthy.
- **`REV 3:8` (`literary`)** — Clean-room & syntax OLV: break ESV echo and restore causal ὅτι (‘because you have little power’).
  - *Before:* I know your works. Behold, I have set before you an open door, which no one is able to shut. I know that you have little power, yet you have kept my word and have not denied my name.
  - *After:* I know your works. Look, I have placed before you a door standing open that nobody can shut—because you have little power, yet you have kept my word and have not denied my name.
- **`REV 3:17` (`literary`)** — Clean-room OLV: break ESV echo (‘I am rich, I have prospered, and I need nothing’); keep nested double quotes inside 3:14–22.
  - *Before:* For you say, “I am rich, I have prospered, and I need nothing,” without realizing that you are the wretched one—pitiable, poor, blind, and naked!
  - *After:* For you claim, “I am rich; I have gained wealth and have need of nothing”—not knowing that you yourself are the wretched one: miserable, poor, blind, and naked!
- **`REV 3:18` (`literary`)** — Clean-room OLV: break ESV echo (‘gold refined by fire... salve to anoint your eyes’).
  - *Before:* I counsel you to buy from me gold refined in fire so that you may grow truly rich, and white garments so that you may clothe yourself and the shame of your nakedness may not be exposed, and salve to anoint your eyes so that you may see.
  - *After:* I counsel you to purchase from me gold tested by fire so that you may become rich, white garments to clothe yourself so that the shame of your nakedness may not appear, and ointment to rub upon your eyes so that you may see.
- **`REV 3:20` (`literary`)** — Clean-room & aspect OLV: break verbatim ESV echo (‘Behold, I stand at the door and knock’); highlight ongoing present κρούω.
  - *Before:* Behold, I stand at the door and knock. If anyone hears my voice and opens the door, I will come in to him and dine with him, and he with me.
  - *After:* Look, I stand at the door and keep knocking! If anyone hears my voice and opens the door, I will come inside to him and share a meal with him, and he with me.
- **`REV 4:1` (`literary`)** — Clean-room OLV: break ESV echo (‘After this I looked, and behold, a door standing open in heaven’).
  - *Before:* After these things I looked, and behold, a door stood open in heaven! And the first voice I had heard speaking to me like a trumpet said, ‘Come up here, and I will show you what must take place after these things.’
  - *After:* After these things I looked, and see—an open door in heaven! And that first voice I had heard speaking with me like a trumpet called out, ‘Come up here, and I will show you what must happen after these things.’
- **`REV 4:8` (`literary`)** — Clean-room & consistency OLV: align ὁ ἐρχόμενος with 1:4, 8 (‘who is coming!’) and break ESV echo (‘who is to come’).
  - *Before:* Each of the four living creatures had six wings, full of eyes all around and within; and day and night they never cease to say: / ‘Holy, holy, holy, / Lord God Almighty, / who was, and who is, and who is to come!’
  - *After:* Each of the four living creatures had six wings, full of eyes all around and within; and day and night they never cease to say: / ‘Holy, holy, holy, / Lord God Almighty, / who was, and who is, and who is coming!’
- **`REV 4:11` (`literary`)** — Clean-room & fidelity OLV: break verbatim ESV echo; preserve Greek articles (τὴν δόξαν/τιμήν/δύναμιν), emphatic σύ, and glossary lock ‘created’.
  - *Before:* ‘Worthy are you, our Lord and our God, / to receive glory and honor and power, / for you created all things, / and by your will they existed and were created.’
  - *After:* ‘Worthy are you, our Lord and our God, / to receive the glory, the honor, and the power; / for you yourself created all things— / by your will they had their being and were created.’
- **`REV 5:5` (`literary`)** — Clean-room OLV: break verbatim ESV echo (‘Weep no more; behold, the Lion... has conquered, so that he can open’); keep glossary ‘conquered’.
  - *Before:* Then one of the elders said to me, ‘Weep no more! Behold, the Lion of the tribe of Judah, the Root of David, has conquered, so that he can open the scroll and its seven seals.’
  - *After:* Then one of the elders spoke to me: ‘Do not weep! Look—the Lion from the tribe of Judah, the Root of David, has conquered, so as to open the scroll and its seven seals.’
- **`REV 5:6` (`literary`)** — Clean-room & fidelity OLV: break verbatim ESV echo; match Greek ἐν μέσῳ literally and preserve glossary locks ‘Lamb’, ‘living creatures’, ‘slaughtered’.
  - *Before:* And between the throne and the four living creatures, and among the elders, I saw a Lamb standing as though it had been slaughtered, with seven horns and seven eyes, which are the seven spirits of God sent out into all the earth.
  - *After:* Then in the midst of the throne and the four living creatures, and in the midst of the elders, I beheld a Lamb standing as if slaughtered—bearing seven horns and seven eyes, which are the seven spirits of God sent forth into the whole earth.
- **`REV 5:9` (`literary`)** — Clean-room & fidelity OLV: break ESV echo (‘by your blood you ransomed’); reflect ἠγόρασας (‘purchased’) and ἐκ (‘out of’).
  - *Before:* And they sang a new song, saying: / ‘Worthy are you to take the scroll / and to open its seals, / for you were slaughtered, / and by your blood you ransomed us for God / from every tribe and tongue and people and nation;
  - *After:* And they sang a new song, saying: / ‘Worthy are you to receive the scroll / and to open its seals; / for you were slaughtered, / and with your blood you purchased us for God / out of every tribe and tongue, every people and nation,
- **`REV 5:10` (`literary`)** — Clean-room OLV: break verbatim ESV echo; match Greek word order αὐτοὺς τῷ Θεῷ ἡμῶν βασιλείαν καὶ ἱερεῖς.
  - *Before:* and you have made them a kingdom and priests to our God, / and they shall reign upon the earth.’
  - *After:* and made them for our God a kingdom and priests— / and they will reign upon the earth.’
- **`REV 5:11` (`literary`)** — Clean-room OLV: break ESV echo (‘number was myriads of myriads and thousands of thousands’).
  - *Before:* Then I looked, and I heard the voice of many angels encircling the throne and the living creatures and the elders; and their number was myriads upon myriads and thousands upon thousands,
  - *After:* Then I looked, and I heard the sound of many angels gathered around the throne, the living creatures, and the elders; their number reached myriads of myriads and thousands of thousands,
- **`REV 5:13` (`literary`)** — Clean-room & fidelity OLV: break ESV echo; preserve all 4 Greek definite articles (ἡ εὐλογία, ἡ τιμή, ἡ δόξα, τὸ κράτος).
  - *Before:* And I heard every creature in heaven and on earth and under the earth and on the sea, and all that is in them, saying: / ‘To the One seated upon the throne and to the Lamb / be blessing and honor and glory and dominion / forever and ever!’
  - *After:* And I heard every creature in heaven and on earth and under the earth and on the sea, and all that is in them, saying: / ‘To the One seated upon the throne and to the Lamb / belong the blessing, the honor, the glory, and the dominion / forever and ever!’
- **`REV 7:9` (`literary`)** — Clean-room OLV: break verbatim ESV echo (‘vast multitude that no one could number... clothed in white robes, with palm branches in their hands’); align γλωσσῶν (‘tongues’) with 5:9.
  - *Before:* After these things I looked, and behold, a vast multitude that no one could number—from every nation, from all tribes and peoples and languages—standing before the throne and before the Lamb, dressed in white robes, with palm branches in their hands.
  - *After:* After these things I looked, and there stood a great crowd no one could count—drawn from every nation, from tribes, peoples, and tongues—standing before the throne and before the Lamb, clad in white robes and holding palm branches in their hands.
- **`REV 7:10` (`literary`)** — Clean-room & fidelity OLV: break verbatim ESV echo (‘Salvation belongs to our God who sits on the throne, and to the Lamb!’); mirror verbless Greek dative acclamation.
  - *Before:* And they cried out with a loud voice, /   ‘Salvation belongs to our God, /   who is seated upon the throne, /   and to the Lamb!’
  - *After:* And they cried out with a loud voice, /   ‘Salvation to our God, /   the One seated upon the throne, /   and to the Lamb!’
- **`REV 7:12` (`literary`)** — Clean-room & fidelity OLV: break ESV echo; preserve all 7 Greek definite articles (ἡ εὐλογία ... ἡ ἰσχύς).
  - *Before:* saying: /   ‘Amen! Blessing and glory and wisdom, /   thanksgiving and honor, /   power and might /   belong to our God forever and ever! /   Amen!’
  - *After:* saying: /   ‘Amen! The blessing, the glory, and the wisdom, /   the thanksgiving and the honor, /   the power and the might /   be to our God forever and ever! /   Amen!’
- **`REV 7:14` (`literary`)** — Clean-room & aspect OLV: break verbatim ESV echo; preserve present participle οἱ ἐρχόμενοι and aorists ἔπλυναν/ἐλεύκαναν.
  - *Before:* I replied to him, ‘My lord, you know.’ And he told me, ‘These are the ones emerging from the great tribulation; they have washed their robes and made them white in the blood of the Lamb.
  - *After:* I replied to him, ‘My lord, you know.’ And he told me, ‘These are the ones coming out of the great tribulation; they washed their robes and whitened them in the blood of the Lamb.
- **`REV 7:17` (`literary`)** — Clean-room & fidelity OLV: break verbatim ESV echo; mirror fronted genitive ζωῆς πηγὰς ὑδάτων (‘springs of life’s water’).
  - *Before:* For the Lamb at the center of the throne will be their shepherd and guide them to springs of living water, and God will wipe away every tear from their eyes.’
  - *After:* For the Lamb in the midst of the throne shall shepherd them, leading them to springs of life’s water; and God will wipe away every tear from their eyes.’
- **`REV 11:15` (`literary`)** — Clean-room OLV: break verbatim ESV echo (‘The kingdom of the world has become the kingdom of our Lord and of his Christ, and he shall reign forever and ever’).
  - *Before:* Then the seventh angel blew his trumpet, and loud voices resounded in heaven, proclaiming: /   ‘The kingdom of the world has become /   the kingdom of our Lord and of his Christ, /   and he shall reign forever and ever!’
  - *After:* Then the seventh angel blew his trumpet, and loud voices resounded in heaven, proclaiming: /   ‘The kingdom of the world has come to belong /   to our Lord and to his Christ, /   and he shall reign forever and ever!’
- **`REV 11:17` (`literary`)** — Clean-room OLV: break ESV echo; preserve omitted καὶ ὁ ἐρχόμενος and Greek articles ὁ Θεὸς ὁ Παντοκράτωρ.
  - *Before:* saying: /   ‘We give you thanks, Lord God Almighty, /   who is and who was, /   because you have taken up your great power /   and begun to reign.
  - *After:* saying: /   ‘We give thanks to you, Lord God, the Almighty, /   the One who is and who was— /   for you have taken hold of your great power /   and begun to reign!
- **`REV 11:18` (`literary`)** — Clean-room & fidelity OLV: break ESV echo; sharpen Greek wordplays ὠργίσθησαν/ὀργή and διαφθεῖραι/διαφθείροντας.
  - *Before:* The nations raged in anger, /   yet your wrath has come, /   and the time for the dead to be judged, /   and for rewarding your servants the prophets, /   and the saints, and those who revere your name, /   both small and great, /   and for destroying those who destroy the earth.’
  - *After:* The nations grew wrathful, /   and your own wrath arrived— /   the appointed time for the dead to be judged, /   to grant reward to your servants the prophets, /   to the saints, and to those who fear your name— /   small and great alike— /   and to destroy those who are destroying the earth.’
- **`REV 11:19` (`literary`)** — Clean-room & fidelity OLV: break ESV clause echo; restore literal ‘voices’ (φωναί) and ‘great hail’ (χάλαζα μεγάλη).
  - *Before:* Then God’s temple in heaven was opened, and the ark of his covenant became visible within his temple; and there came flashes of lightning, rumblings, peals of thunder, an earthquake, and heavy hail.
  - *After:* Then God’s temple in heaven was opened, and the ark of his covenant became visible within his temple; and there arose flashes of lightning, voices, peals of thunder, an earthquake, and great hail.

### B. Manuscript Witness, Lacuna & Siglum Normalization Fixes (62 edits)

| Verse | Field | Reason | Before | After |
| :--- | :--- | :--- | :--- | :--- |
| `REV 1:5` | `exegetical_note` | MS witness & phonology fix: normalize 𝔓18→𝔓¹⁸, remove lacunose C (1:3–3:19), refine ‘itacistic’ to accurate vowel-shift description. | `supported by earliest Alexandrian witnesses 𝔓18 ℵ A C 1611), expressing Exodus-redemption liberation; the Byzantine Majority Text reads λούσαντι ἡμᾶς ἀπό (‘having washed us from’), an easy itacistic shift (/ly-/ vs. /lu-/)` | `supported by earliest Alexandrian witnesses 𝔓¹⁸ ℵ A 1611; Codex Ephraemi [C] is lacunose at 1:3–3:19), expressing Exodus-redemption liberation; the Byzantine Majority Text reads λούσαντι ἡμᾶς ἀπό (‘having washed us from’), a close visual/aural vowel shift (Υ vs. ΟΥ, /y/ vs. /u/)` |
| `REV 1:11` | `exegetical_note` | MS witness fix: remove lacunose C (1:3–3:19). | `earliest Alexandrian witnesses ℵ A C)` | `earliest Alexandrian witnesses ℵ A; C is lacunose at 1:3–3:19)` |
| `REV 5:9` | `exegetical_note` | MS witness clarity: add standard siglum ℵ and 𝔐. | `aligned with the Byzantine Majority Text and Codex Sinaiticus` | `aligned with Codex Sinaiticus [ℵ] and the Byzantine Majority Text [𝔐]` |
| `REV 5:10` | `exegetical_note` | CRITICAL MS witness correction: ℵ reads FUTURE βασιλεύσουσιν, NOT present βασιλεύουσιν (only A, 046, 1006, 1611 read present). | `several early Alexandrian witnesses (ℵ A) read present βασιλεύουσιν (‘they reign’);` | `Codex Alexandrinus (A), 046, and minuscules 1006 and 1611 read present βασιλεύουσιν (‘they reign’), whereas Codex Sinaiticus (ℵ) and 2053 support future βασιλεύσουσιν (‘they will reign’);` |
| `REV 6:1` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:2` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:4` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, C, P` | `ℵ, P` |
| `REV 6:5` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:6` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:7` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:8` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:9` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:11` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:13` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 6:17` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, C, Syriac, Coptic` | `ℵ, Syriac, Coptic` |
| `REV 7:1` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 7:3` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C` | `ℵ, A` |
| `REV 7:4` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C` | `ℵ, A` |
| `REV 7:5` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C` | `ℵ, A` |
| `REV 7:8` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 7:9` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 7:11` | `exegetical_note` | MS witness fix: remove lacunose C (Codex Ephraemi is missing Rev 6:1–7:13). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 8:1` | `exegetical_note` | MS witness fix: remove lacunose C (missing Rev 8:1–8:4). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 8:3` | `exegetical_note` | MS witness fix: remove lacunose C (missing Rev 8:1–8:4). | `ℵ, A, C` | `ℵ, A` |
| `REV 8:11` | `exegetical_note` | MS witness fix: remove non-extant P47 (𝔓⁴⁷ begins at Rev 9:10). | `(P47, ℵ, A)` | `(ℵ, A)` |
| `REV 8:13` | `exegetical_note` | MS witness fix: remove spurious siglum Q (Q is Luke–John Codex Guelferbytanus B, not Revelation). | `ℵ, A, Q, 046, Syriac, Vulgate` | `ℵ, A, 046, Syriac, Vulgate` |
| `REV 8:13` | `exegetical_note` | MS witness fix: remove non-extant P47 (𝔓⁴⁷ begins at Rev 9:10). | `(P47, ℵ, A)` | `(ℵ, A)` |
| `REV 9:2` | `exegetical_note` | MS witness fix: remove non-extant P47 (𝔓⁴⁷ begins at Rev 9:10). | `P47, ` | `` |
| `REV 9:4` | `exegetical_note` | MS witness fix: remove non-extant P47 (𝔓⁴⁷ begins at Rev 9:10). | `P47, ` | `` |
| `REV 9:5` | `exegetical_note` | MS witness fix: remove non-extant P47 (𝔓⁴⁷ begins at Rev 9:10). | `P47, ` | `` |
| `REV 9:6` | `exegetical_note` | MS witness fix: remove non-extant P47 (𝔓⁴⁷ begins at Rev 9:10). | `P47, ` | `` |
| `REV 9:7` | `exegetical_note` | MS witness fix: remove non-extant P47 (𝔓⁴⁷ begins at Rev 9:10). | `P47, ` | `` |
| `REV 9:8` | `exegetical_note` | MS witness fix: remove non-extant P47 (𝔓⁴⁷ begins at Rev 9:10). | `P47, ` | `` |
| `REV 9:10` | `exegetical_note` | MS siglum normalization: P47 → 𝔓⁴⁷. | `P47` | `𝔓⁴⁷` |
| `REV 9:11` | `exegetical_note` | MS siglum normalization: P47 → 𝔓⁴⁷. | `P47` | `𝔓⁴⁷` |
| `REV 9:15` | `exegetical_note` | MS siglum normalization: P47 → 𝔓⁴⁷. | `P47` | `𝔓⁴⁷` |
| `REV 9:19` | `exegetical_note` | MS siglum normalization: P47 → 𝔓⁴⁷. | `P47` | `𝔓⁴⁷` |
| `REV 9:20` | `exegetical_note` | MS siglum normalization: P47 → 𝔓⁴⁷. | `P47` | `𝔓⁴⁷` |
| `REV 9:21` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (9:17–10:9), move A to φαρμακειῶν, normalize P47→𝔓⁴⁷. | `supported by P47, ℵ, A, C) and πονηρίας (‘wickedness / evil’); the Byzantine Majority Text reads abstract φαρμακειῶν (‘sorceries,’ cf. Gal 5:20; Rev 18:23) and πορνείας (‘sexual immorality,’ also attested by P47, ℵ, A, C, P).` | `supported by 𝔓⁴⁷, ℵ) and πονηρίας (‘wickedness / evil’); the Byzantine Majority Text reads abstract φαρμακειῶν (‘sorceries,’ with A; cf. Gal 5:20; Rev 18:23) and πορνείας (‘sexual immorality,’ attested by 𝔓⁴⁷, ℵ, A, P; Codex Ephraemi [C] is lacunose at 9:17–10:9).` |
| `REV 10:1` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (9:17–10:9), P47→𝔓⁴⁷. | `P47, ℵ, A, C, P` | `𝔓⁴⁷, ℵ, A, P` |
| `REV 10:2` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (9:17–10:9), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 10:4` | `exegetical_note` | MS witness fix: remove lacunose C (9:17–10:9). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 10:6` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (9:17–10:9), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 10:7` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (9:17–10:9), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 10:8` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (9:17–10:9), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 10:9` | `exegetical_note` | MS witness fix: remove lacunose C (9:17–10:9). | `ℵ, A, C` | `ℵ, A` |
| `REV 10:10` | `exegetical_note` | MS siglum normalization: P47→𝔓⁴⁷ (C IS extant at 10:10–11:3). | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A, C` |
| `REV 11:1` | `exegetical_note` | MS siglum normalization: P47→𝔓⁴⁷. | `P47, ℵ, A, P` | `𝔓⁴⁷, ℵ, A, P` |
| `REV 11:2` | `exegetical_note` | MS siglum normalization: P47→𝔓⁴⁷. | `P47, ℵ, A, P` | `𝔓⁴⁷, ℵ, A, P` |
| `REV 11:4` | `exegetical_note` | MS witness fix: remove BOTH P47 and C (both have physical lacunae at Rev 11:4). | `P47, ℵ, A, C` | `ℵ, A` |
| `REV 11:5` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 11:6` | `exegetical_note` | MS witness fix: remove lacunose C (11:4–16:12). | `ℵ, A, C, P` | `ℵ, A, P` |
| `REV 11:9` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 11:10` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 11:11` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 11:12` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C, P` | `𝔓⁴⁷, ℵ, A, P` |
| `REV 11:13` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C, P` | `𝔓⁴⁷, ℵ, A, P` |
| `REV 11:14` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C, P` | `𝔓⁴⁷, ℵ, A, P` |
| `REV 11:16` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 11:17` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C, P` | `𝔓⁴⁷, ℵ, A, P` |
| `REV 11:18` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C` | `𝔓⁴⁷, ℵ, A` |
| `REV 11:19` | `exegetical_note` | MS witness fix & normalization: remove lacunose C (11:4–16:12), P47→𝔓⁴⁷. | `P47, ℵ, A, C, P` | `𝔓⁴⁷, ℵ, A, P` |

---

## 5. Locked Glossary Spot-Check Summary

Automated token-to-tier verification across all 194 verses confirmed zero drift on every Revelation locked lemma in `data/nt/glossary_revelation.json`:

- `ζῷον` (`living-creature` / `living creature`): **0** occurrences of `beast` bleed across `ch. 4–7`.
- `θηρίον` (`wild-beast` / `beast` / `wild animal`): strictly separated at `6:8` and `11:7`.
- `ἀρνίον` (`Lamb [little-lamb]` / `Lamb`): locked across all occurrences in `ch. 5–7`.
- `φιάλη` (`bowl`): **0** occurrences of archaic `vial`.
- `λυχνία` (`lampstand`): **0** occurrences of archaic `candlestick`.
- `βιβλίον` (`scroll` / `book`), `σφάζω` (`slaughter`), `θρόνος` (`throne`), `ἄβυσσος` (`Abyss`), `σάλπιγξ`/`σαλπίζω` (`trumpet`), `σφραγίς`/`σφραγίζω` (`seal`), `ὑπομονή` (`endurance` / `patient endurance`), `ἀδελφοί` (`brothers` OAV / `brothers and sisters` OLV & ODV at `6:11`), `ναός` (`sanctuary` OAV / `temple` OLV & ODV), `ῥομφαία` (`broadsword` OAV / `sword` OLV & ODV), `στολή` (`long-robe` OAV / `robe` OLV & ODV), `σκηνόω` (`pitch-tent` / `spread his dwelling-tent` / `shelter` at `7:15`), `παντοκράτωρ` (`Almighty`), `βασιλεία` (`kingdom`), `ὀργή` (`wrath`).
