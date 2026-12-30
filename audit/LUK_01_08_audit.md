# Pass 2 Adversarial Fidelity & Clean-Room Audit — Gospel of Luke Chapters 1–8

- **Scope:** `LUK` chapters 1–8 (8 chapters, 408 verses, 100% verse-by-verse audited)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Model:** `Gemini Helium (High)`
- **Base Text:** Statistical Restoration Greek New Testament (SR-GNT, CC BY 4.0) vs. Robinson-Pierpont Byzantine Majority Text (Public Domain)
- **Glossary Verified:** `data/nt/glossary_synoptics_acts.json` (65 locked Synoptics & Acts lemmas)
- **Output Files:** `translations/nt/LUK/ch_01.json` through `ch_08.json`

## Executive Summary & Hard-Gate Verification

| Check | Result |
| :--- | :--- |
| Total chapters / verses audited | **8 chapters / 408 verses** |
| `export_nt.audit_chapter` errors / warnings | **0 errors, 0 warnings** across all 8 chapters |
| Explicit itemized verse/note edits | **134** |
| Redundant `𝔐 (..., 𝔐)` witness cleanups | **39** (38 regex-cleaned + 1 in `LUK 6:4` edit) |
| Codex Ephraemi (`C`/04) lacuna fixes | **3 critical fixes** (`2:5`, `2:42`, `6:4`) |
| Papyrus Unicode normalization (`𝔓⁴`, `𝔓⁴⁵`, `𝔓⁷⁵`) | **PASS** (0 ASCII/non-superscript papyri) |
| Stray markdown italics / ASCII carets | **0** (all `*` are legitimate original-hand sigla `ℵ*`, `B*`, `C*`, `l*`) |
| Straight ASCII quotes (`'`, `"`) | **0** |
| Single `[...]` brackets inside `OLV` / `ODV` | **0** |
| Curly quote balance (`‘ ’` / `“ ”`) | **100% balanced** across all 8 chapters & all 3 tiers |
| `is_poetry: true` verification | **41 verses** (`1:46–55, 1:68–79, 2:14, 2:29–32, 3:4–6, 4:10–11, 4:18–19, 6:20–26`) |
| Rule 1 (Narrative historical presents) | **PASS** (`7:40` `φησίν`, `8:49` `ἔρχεται` kept in `OAV`, past tense in `OLV`) |
| OAV particle fidelity (`γάρ`, `οὖν`, `ἀλλά`, `ἰδού`, `πλήν`, `διό`, `ἄρα`) | **PASS** (0 dropped particles) |
| Temple terminology (`ναός` vs. `ἱερόν`) | **PASS** (`ναός` = `sanctuary` at `1:9, 21–22`; `ἱερόν` = `temple courts`/`temple` at `2:27, 37, 46; 4:9`) |
| Key SR-GNT cruxes (`1:78, 2:14, 2:33, 2:43, 3:32–33, 4:18, 4:44, 5:17, 6:1, 6:48, 7:35, 8:26, 8:43`) | **PASS** (all 13 verified verbatim against SR-GNT) |

## Category Breakdown

- **Clean-Room:** 96 edit(s)
- **Clean-Room (Benedictus):** 9 edit(s)
- **Clean-Room (Sermon on the Plain):** 9 edit(s)
- **Greek Fidelity + Clean-Room:** 5 edit(s)
- **Clean-Room (Magnificat):** 3 edit(s)
- **Manuscript Lacuna Fix:** 3 edit(s)
- **Clean-Room (Gloria):** 1 edit(s)
- **Clean-Room (Nazareth Manifesto):** 1 edit(s)
- **Clean-Room + Glossary Lock:** 1 edit(s)
- **Glossary Consistency:** 1 edit(s)
- **Glossary Consistency + Clean-Room (Nunc Dimittis):** 1 edit(s)
- **Glossary Fidelity (Nunc Dimittis):** 1 edit(s)
- **Greek Fidelity + Clean-Room (Benedictus):** 1 edit(s)
- **Greek Fidelity + Clean-Room (Sermon on the Plain):** 1 edit(s)
- **Greek Fidelity / Aspect:** 1 edit(s)

## Major Text-Critical & Manuscript Witness Corrections

Extant witness ranges verified for Luke 1–8:
- **𝔓⁴:** `1:58–59; 1:62–2:1; 2:6–7; 3:8–4:2; 4:29–32, 34–35; 5:3–8; 5:30–6:16`
- **𝔓⁴⁵:** `6:31–41; 6:45–7:7` (lacunose across 1:1–6:30, 6:42–44, 7:8–8:56)
- **𝔓⁷⁵:** `3:18–22; 3:33–4:2; 4:34–5:10; 5:37–6:4; 6:10–7:32, 35–39, 41–43, 46–8:56`
- **Codex Ephraemi (`C`/04):** Extant `1:3–2:4; 2:43–3:20; 4:26–6:3; 6:37–7:16; 8:29–56`; **lacunose** `1:1–2; 2:5–42; 3:21–4:25; 6:4–36; 7:17–8:28`
- **Codex Bezae (`D`/05):** Completely extant throughout Luke 1–8

**False lacuna citations corrected:**
- `LUK 2:5`: Removed erroneous `C*` and `C²` sigla (`2:5` opens the `2:5–42` lacuna of Codex Ephraemi).
- `LUK 2:42`: Removed erroneous `C` siglum (`2:42` closes the `2:5–42` lacuna of Codex Ephraemi).
- `LUK 6:4`: Removed erroneous `C` siglum (`6:4` opens the `6:4–36` lacuna of Codex Ephraemi).

**Apparatus hygiene:** Cleaned 39 redundant inner `𝔐` tokens inside `𝔐 (..., 𝔐)` witness parentheses across chapters 5–8 (`5:1, 2, 5, 6, 9, 11, 13, 15, 17, 20, 28, 30, 33, 34, 36, 38, 39; 6:2, 4, 5, 7, 9, 10, 12, 19, 33, 36, 43, 45, 48, 49; 7:7, 10, 16, 28, 35; 8:27, 37, 54`).

## Verified SR-GNT Crux & Glossary Spot-Check Matrix

- `LUK 1:78`: Future `ἐπισκέψεται` (`will visit`), distinct from BYZ aorist `ἐπεσκέψατο` — **PASS**
- `LUK 2:14` (Gloria): Genitive `εὐδοκίας` (`among people of his favor`), distinct from BYZ nominative `εὐδοκία` — **PASS**
- `LUK 2:33, 43`: `his father` (`2:33`) and `the boy Jesus` / `his parents` (`2:43`) — **PASS**
- `LUK 3:32–33`: `Sala` (`3:32`), `Admin` and `Arni` (`3:33`) — **PASS**
- `LUK 4:18` (Nazareth Manifesto): Omits BYZ `ἰάσασθαι τοὺς συντετριμμένους τὴν καρδίαν` across all 3 tiers — **PASS**
- `LUK 4:44`: `Judea` (`Ἰουδαίας`), distinct from BYZ `Γαλιλαίας` — **PASS**
- `LUK 5:17`: Singular subject `αὐτόν` (`for him to heal` / `with him to heal`), distinct from BYZ `αὐτούς` — **PASS**
- `LUK 6:1`: Omits BYZ `δευτεροπρώτῳ` across all 3 tiers — **PASS**
- `LUK 6:48`: `διὰ τὸ καλῶς οἰκοδομῆσθαι αὐτήν` (`well built`), distinct from BYZ `τεθεμελίωτο γὰρ ἐπὶ τὴν πέτραν` — **PASS**
- `LUK 7:35`: `πάντων τῶν τέκνων αὐτῆς` (`all her children`) — **PASS**
- `LUK 8:26, 37`: `Γερασηνῶν` (`Gerasenes`), distinct from BYZ `Γαδαρηνῶν` — **PASS**
- `LUK 8:43`: Omits BYZ `ἰατροῖς προσαναλώσασα ὅλον τὸν βίον` across all 3 tiers — **PASS**
- `ἐπιστάτης` (`Master`: `5:5; 8:24 bis, 45`) vs. `διδάσκαλος` (`Teacher`: `3:12; 6:40; 7:40; 8:49`) — **PASS**
- `παῖς`: `Servant` (`1:54, 69`) vs. `boy` / `child` / `servant` (`2:43; 7:7; 8:51, 54`) — **PASS**
- `ἀδελφοί`: biological `brothers` (`3:1, 19; 6:14; 8:19–20`) vs. fictive `brothers and sisters` in `OLV`/`ODV` (`8:21`) — **PASS**
- `Rule 1` historical presents: `7:40` (`φησίν`) and `8:49` (`ἔρχεται`) kept present in `OAV`, past in `OLV` — **PASS**

## Itemized Before / After Audit Log

### LUK 1:6 (`literary`) — *Clean-Room*
- **Before:** Both of them were righteous before God, walking blamelessly in all the commandments and statutes of the Lord.
- **After:** Both lived uprightly before God, walking without reproach in every commandment and ordinance of the Lord.
- **Rationale:** Removed verbatim ESV phrasing ('righteous before God, walking blamelessly in all the commandments and statutes of the Lord'); preserves locked ἐντολή ('commandment') and Κύριος ('Lord').

### LUK 1:7 (`literary`) — *Clean-Room*
- **Before:** Yet they had no child, because Elizabeth was barren, and both of them were well advanced in years.
- **After:** Yet they remained childless, for Elizabeth was barren, and the two of them had grown far along in years.
- **Rationale:** Removed verbatim ESV phrasing ('they had no child, because Elizabeth was barren, and both of them were well advanced in years').

### LUK 1:11 (`literary`) — *Clean-Room*
- **Before:** Then an angel of the Lord appeared to him, standing at the right side of the altar of incense.
- **After:** Then an angel of the Lord stood revealed before him at the right side of the altar of incense.
- **Rationale:** Recast phrasing to break close ESV echo ('there appeared to him an angel of the Lord standing on the right side of the altar of incense').

### LUK 1:13 (`literary`) — *Clean-Room*
- **Before:** But the angel said to him, ‘Do not be afraid, Zechariah, for your prayer has been heard. Your wife Elizabeth will bear you a son, and you shall name him John.
- **After:** But the angel said to him, ‘Have no fear, Zechariah, for God has heard your petition. Your wife Elizabeth shall give birth to a son for you, and you will call him John.
- **Rationale:** Recast to avoid close ESV/NRSV echo ('Do not be afraid, Zechariah, for your prayer has been heard. Your wife Elizabeth will bear you a son').

### LUK 1:14 (`literary`) — *Clean-Room*
- **Before:** He will be a joy and delight to you, and many will rejoice at his birth.
- **After:** Gladness and exultation will be yours, and great numbers will rejoice over his birth.
- **Rationale:** Removed verbatim NIV echo ('He will be a joy and delight to you, and many will rejoice at his birth').

### LUK 1:15 (`literary`) — *Clean-Room*
- **Before:** For he will be great in the sight of the Lord. He must never drink wine or strong drink, and he will be filled with the Holy Spirit even from his mother’s womb.
- **After:** For he shall hold greatness before the Lord. Wine and strong drink he shall never touch, and from his mother’s womb he will be filled with the Holy Spirit.
- **Rationale:** Removed verbatim ESV/NRSV phrasing ('he will be great in the sight of the Lord ... drink wine or strong drink'); preserves locked Πνεῦμα Ἅγιον ('Holy Spirit') and Κύριος ('Lord').

### LUK 1:17 (`literary`) — *Clean-Room*
- **Before:** And he himself will go ahead before him in the spirit and power of Elijah, to turn the hearts of fathers back to their children and the disobedient to the wisdom of the righteous, to make ready for the Lord a prepared people.’
- **After:** He himself will advance before him with Elijah’s spirit and power, turning fathers’ hearts toward their children and guiding the disobedient to the wisdom of the upright, forming a people prepared for the Lord.’
- **Rationale:** Removed verbatim ESV/NRSV echo ('in the spirit and power of Elijah, to turn the hearts of fathers to the children, and the disobedient to the wisdom of the just, to make ready for the Lord a people prepared'); preserves locked δύναμις, καρδία, Κύριος, λαός.

### LUK 1:28 (`literary`) — *Clean-Room*
- **Before:** Entering where she was, the angel said, ‘Greetings, O favored one! The Lord is with you.’
- **After:** Entering where she was, the angel said, ‘Rejoice, you who have received grace! The Lord is with you.’
- **Rationale:** Removed verbatim ESV echo ('Greetings, O favored one! The Lord is with you'); reflects Χαῖρε κεχαριτωμένη and ties directly to locked χάρις.

### LUK 1:30 (`literary`) — *Clean-Room*
- **Before:** Then the angel said to her, ‘Do not be afraid, Mary, for you have found favor with God.
- **After:** Then the angel said to her, ‘Have no fear, Mary; you have obtained favor before God.
- **Rationale:** Removed verbatim ESV/NIV/NRSV echo ('Do not be afraid, Mary, for you have found favor with God'); keeps locked χάρις sense ('favor').

### LUK 1:32 (`literary`) — *Clean-Room*
- **Before:** He will be great and will be called Son of the Most High, and the Lord God will give him the throne of his ancestor David.
- **After:** He shall be great, bearing the name Son of the Most High, and the Lord God will bestow upon him the throne of his father David.
- **Rationale:** Recast to avoid close NRSV/ESV echo ('He will be great and will be called Son of the Most High, and the Lord God will give him the throne of his ancestor David').

### LUK 1:33 (`literary`) — *Clean-Room*
- **Before:** He will reign over the house of Jacob forever, and of his kingdom there will be no end.’
- **After:** He shall rule over the house of Jacob through all ages, and his kingdom will never come to an end.’
- **Rationale:** Removed verbatim ESV/NRSV/KJV echo ('reign over the house of Jacob forever, and of his kingdom there will be no end'); preserves locked βασιλεία ('kingdom').

### LUK 1:34 (`literary`) — *Greek Fidelity / Aspect*
- **Before:** Mary asked the angel, ‘How can this be, since I have not known a man?’
- **After:** Mary asked the angel, ‘How will this come about, since I do not know a man?’
- **Rationale:** Aligned tense with Greek present οὐ γινώσκω ('I do not know a man') rather than past perfect 'have not known', and broke close ESV/NRSV cadence.

### LUK 1:35 (`literary`) — *Clean-Room*
- **Before:** The angel answered her, ‘The Holy Spirit will come upon you, and the power of the Most High will overshadow you; therefore the holy child to be born will be called Son of God.
- **After:** The angel answered her, ‘The Holy Spirit will descend upon you, and the power of the Most High will spread its shadow over you; for that reason the holy child born to you shall be called Son of God.
- **Rationale:** Recast to break close ESV/NRSV echo while preserving locked Πνεῦμα Ἅγιον, δύναμις, and Υἱὸς Θεοῦ.

### LUK 1:37 (`literary`) — *Clean-Room*
- **Before:** For no word from God shall ever fail of power.’
- **After:** For no word spoken by God shall lack power.’
- **Rationale:** Removed close ASV echo ('no word from God shall be void of power') while keeping the Hebraic ῥῆμα sense.

### LUK 1:38 (`literary`) — *Clean-Room*
- **Before:** Then Mary said, ‘Behold, I am the servant of the Lord; let it be to me according to your word.’ And the angel departed from her.
- **After:** Then Mary said, ‘Behold, the Lord’s servant stands before you; may it come to pass for me as you have spoken.’ And the angel departed from her.
- **Rationale:** Removed verbatim ESV echo ('Behold, I am the servant of the Lord; let it be to me according to your word'); preserves locked ἰδού, δούλη ('servant'), and Κύριος.

### LUK 1:43 (`literary`) — *Clean-Room*
- **Before:** And why has this been granted to me, that the mother of my Lord should come to me?
- **After:** And how has it come to me that the mother of my Lord should visit me?
- **Rationale:** Removed verbatim ESV echo ('why has this been granted to me, that the mother of my Lord should come to me?').

### LUK 1:45 (`literary`) — *Clean-Room*
- **Before:** And blessed is she who believed that there would be a fulfillment of what was spoken to her from the Lord.’
- **After:** Blessed is the woman who trusted that what the Lord spoke to her will reach completion.’
- **Rationale:** Removed verbatim ESV echo ('blessed is she who believed that there would be a fulfillment of what was spoken to her from the Lord'); preserves locked μακάριος ('blessed').

### LUK 1:48 (`literary`) — *Clean-Room (Magnificat)*
- **Before:** for he has looked with regard on the humble estate of his servant. / Behold, from this hour every generation will call me blessed,
- **After:** for he has turned his gaze upon the lowliness of his servant; / Behold, from this hour every generation will call me blessed,
- **Rationale:** Removed verbatim ESV echo ('looked on the humble estate of his servant'); keeps locked δούλη ('servant') and ἰδού.

### LUK 1:49 (`literary`) — *Clean-Room (Magnificat)*
- **Before:** for the Mighty One has done great wonders for me, / and holy is his name.
- **After:** for the Mighty One has accomplished great deeds for me; / sacred and holy is his name.
- **Rationale:** Recast to clear close ESV/NRSV echo ('has done great things for me, and holy is his name').

### LUK 1:55 (`literary`) — *Clean-Room (Magnificat)*
- **Before:** just as he pledged to our ancestors, / to Abraham and to his descendants forever.’
- **After:** as he promised to our forebears, / to Abraham and to his descendants through every age.’
- **Rationale:** Recast to clear close NIV/NRSV echo ('to Abraham and to his descendants forever').

### LUK 1:68 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** ‘Blessed be the Lord, the God of Israel, / for he has come to his people and wrought their redemption;
- **After:** ‘Blessed be the Lord, the God of Israel, / for he has visited his people and secured their redemption;
- **Rationale:** Recast second line to break close ESV/NRSV echo ('for he has visited and redeemed his people').

### LUK 1:69 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** he has raised up a mighty horn of salvation for us / in the house of his Servant David—
- **After:** he has lifted up a horn of salvation for us / within the house of David his Servant—
- **Rationale:** Recast to avoid close ESV/NRSV echo while preserving locked ἐγείρω, σωτηρία, and παῖς ('Servant').

### LUK 1:70 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** just as he spoke by the mouth of his holy prophets from ages past—
- **After:** as he declared through his holy prophets of old—
- **Rationale:** Removed verbatim ESV echo ('as he spoke by the mouth of his holy prophets from of old'); preserves locked προφήτης ('prophet').

### LUK 1:71 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** salvation from our enemies, / and from the hand of all who hate us,
- **After:** salvation from our enemies / and from the grip of all who despise us,
- **Rationale:** Removed verbatim ESV/NRSV/KJV echo ('salvation from our enemies, and from the hand of all who hate us'); preserves locked σωτηρία ('salvation').

### LUK 1:71 (`dynamic`) — *Glossary Consistency*
- **Before:** deliverance from all our enemies / and rescue from the grip of everyone who hates us.
- **After:** salvation from all our enemies / and rescue from the grip of everyone who hates us.
- **Rationale:** Replaced 'deliverance' with locked σωτηρία rendering 'salvation' across all three tiers.

### LUK 1:74 (`literary`) — *Greek Fidelity + Clean-Room (Benedictus)*
- **Before:** that, rescued from the hand of our foes, / we might serve him without fear
- **After:** that, snatched from the grip of foes, / we might render him fearless service
- **Rationale:** Removed ungrounded 'our' before 'foes' (absent in SR-GNT ἐχθρῶν; added only in BYZ τῶν ἐχθρῶν ἡμῶν) and cleared ESV/NRSV echo ('delivered from the hand of our enemies, might serve him without fear').

### LUK 1:75 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** in holiness and righteousness before him / all our days.
- **After:** in upright holiness and righteousness in his sight, / throughout all our days.
- **Rationale:** Removed verbatim ESV/NRSV echo ('in holiness and righteousness before him all our days'); preserves locked δικαιοσύνη ('righteousness') without importing BYZ 'of our life'.

### LUK 1:76 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** And you, little child, will be called prophet of the Most High; / for you will go ahead before the Lord to prepare his ways,
- **After:** And as for you, little child, you will be named prophet of the Most High; / for you will march ahead before the Lord to ready his ways,
- **Rationale:** Recast to reflect Καὶ σὺ δέ and clear close ESV/NRSV echo; preserves locked προφήτης, Κύριος, ὁδός.

### LUK 1:77 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** to bring his people the knowledge of salvation / through the forgiveness of their sins,
- **After:** granting his people to know salvation / through the forgiving of their sins,
- **Rationale:** Recast to avoid close ESV/NRSV/NIV phrasing ('knowledge of salvation ... in the forgiveness of their sins'); preserves locked λαός and σωτηρία.

### LUK 1:78 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** because of the tender mercy of our God, / by which the rising dawn from on high will visit us,
- **After:** through the deep, compassionate mercy of our God, / by which the rising dawn from on high will visit us,
- **Rationale:** Removed verbatim ESV opening ('because of the tender mercy of our God'); preserves locked ἔλεος and SR-GNT future ἐπισκέψεται ('will visit').

### LUK 1:79 (`literary`) — *Clean-Room (Benedictus)*
- **Before:** to shine upon those who sit in darkness and in the shadow of death, / to guide our feet straight into the way of peace.’
- **After:** to dawn on those seated in darkness and death’s shadow, / to steer our feet straight onto the way of peace.’
- **Rationale:** Removed verbatim ESV/NRSV/NIV echo ('to shine upon those who sit in darkness and in the shadow of death, to guide our feet into the way of peace'); preserves locked ὁδός ('way').

### LUK 1:80 (`literary`) — *Clean-Room*
- **Before:** And the child grew and became strong in spirit, and he lived in the wilderness until the day of his public appearance to Israel.
- **After:** So the child grew steadily and gained strength in spirit, remaining in the desert regions until the day of his unveiling to Israel.
- **Rationale:** Removed verbatim ESV echo ('And the child grew and became strong in spirit, and he was in the wilderness until the day of his public appearance to Israel').

### LUK 2:1 (`literary`) — *Clean-Room*
- **Before:** In those days a decree went out from Caesar Augustus that all the inhabited world should be registered.
- **After:** During those days an edict issued forth from Caesar Augustus requiring a census of the entire inhabited world.
- **Rationale:** Removed verbatim ESV echo ('In those days a decree went out from Caesar Augustus that all the world should be registered').

### LUK 2:5 (`exegetical_note`) — *Manuscript Lacuna Fix*
- **Before:** Middle infinitive ἀπογράψασθαι (‘enroll himself’). Text-critical note: SR-GNT reads τῇ ἐμνηστευμένῃ αὐτῷ (‘his betrothed’, ℵ*, B, C*, D, L, W), whereas Byzantine 𝔐 (A, C², Θ) uses classical reduplication μεμνηστευμένῃ and adds γυναικί (‘betrothed wife’) to clarify why Joseph traveled openly with an expectant woman.
- **After:** Middle infinitive ἀπογράψασθαι (‘enroll himself’). Text-critical note: SR-GNT reads τῇ ἐμνηστευμένῃ αὐτῷ (‘his betrothed’, ℵ*, B, D, L, W; note C is lacunose across 2:5–42), whereas Byzantine 𝔐 (A, Θ) uses classical reduplication μεμνηστευμένῃ and adds γυναικί (‘betrothed wife’) to clarify why Joseph traveled openly with an expectant woman.
- **Rationale:** Removed erroneous C* and C² citations — Codex Ephraemi (C/04) is lacunose across Luke 2:5–42.

### LUK 2:6 (`literary`) — *Clean-Room*
- **Before:** While they were there, the time came for her to give birth.
- **After:** While they stayed there, the days arrived for her to deliver.
- **Rationale:** Removed verbatim ESV/NIV echo ('While they were there, the time came for her to give birth').

### LUK 2:10 (`literary`) — *Clean-Room*
- **Before:** But the angel said to them, ‘Do not be afraid; for behold, I proclaim to you good news of great joy that will belong to all the people:
- **After:** But the angel said to them, ‘Have no fear; behold, I proclaim to you good news of great joy destined for all the people:
- **Rationale:** Recast to avoid close ESV echo; preserves locked ἰδού, εὐαγγελίζω ('proclaim ... good news'), and λαός ('people').

### LUK 2:11 (`literary`) — *Clean-Room*
- **Before:** for today in the city of David a Savior has been born to you—he is Christ the Lord.
- **After:** for in the city of David today there was born to you a Savior, who is Christ the Lord.
- **Rationale:** Recast to mirror Greek aorist ἐτέχθη and break ESV/NRSV word order; preserves locked σήμερον, Σωτήρ, Χριστός, Κύριος.

### LUK 2:12 (`literary`) — *Clean-Room*
- **Before:** And this will be the sign for you: you will find a newborn baby wrapped in strips of cloth and lying in a feeding trough.’
- **After:** Here is the sign given to you: you shall find an infant bundled in cloth bands and resting in a feeding trough.’
- **Rationale:** Recast to clear close NIV/ESV echo ('This will be a sign to you: you will find a baby wrapped in cloths and lying in a manger'); preserves locked σημεῖον.

### LUK 2:13 (`literary`) — *Clean-Room*
- **Before:** Suddenly there appeared with the angel a vast company of the heavenly host, praising God and saying:
- **After:** All at once a multitude of heaven’s armies joined the angel, offering praise to God and declaring:
- **Rationale:** Removed verbatim ESV/NIV blend ('Suddenly there appeared with the angel a ... company of the heavenly host, praising God and saying').

### LUK 2:14 (`literary`) — *Clean-Room (Gloria)*
- **Before:** ‘Glory to God in the highest heavens, / and peace on earth among people of his favor!’
- **After:** ‘Glory in the highest to God, / and upon the earth peace among people of his favor!’
- **Rationale:** Recast to preserve exact Greek sequence and SR-GNT genitive εὐδοκίας while breaking NRSV/ESV/NIV cadence.

### LUK 2:15 (`literary`) — *Clean-Room*
- **Before:** When the angels had departed from them back into heaven, the shepherds said to one another, ‘Come, let us go over to Bethlehem and see this event that has taken place, which the Lord has made known to us.’
- **After:** As the angels withdrew from them into heaven, the shepherds urged one another, ‘Come, let us cross over to Bethlehem and witness this event that has occurred, which the Lord has disclosed to us.’
- **Rationale:** Recast to clear close ESV echo ('When the angels went away from them into heaven, the shepherds said to one another...').

### LUK 2:18 (`literary`) — *Clean-Room*
- **Before:** And all who heard it were amazed at what the shepherds told them.
- **After:** Everyone who heard the report stood astonished at what the shepherds recounted to them.
- **Rationale:** Removed verbatim ESV/NRSV echo ('all who heard it were amazed at what the shepherds told them').

### LUK 2:22 (`literary`) — *Clean-Room*
- **Before:** When the days for their purification according to the Law of Moses were completed, they brought him up to Jerusalem to present him to the Lord,
- **After:** Once the appointed days of their purification under the Law of Moses had ended, they carried him up to Jerusalem to consecrate him before the Lord,
- **Rationale:** Removed verbatim ESV/NRSV echo ('When the time came for their purification according to the Law of Moses, they brought him up to Jerusalem to present him to the Lord'); preserves locked νόμος and Κύριος.

### LUK 2:23 (`literary`) — *Greek Fidelity + Clean-Room*
- **Before:** just as it stands written in the Law of the Lord: ‘Every firstborn male who opens the womb shall be called holy to the Lord,’
- **After:** just as it stands written in the Law of the Lord: ‘Every male who opens a womb shall be designated holy to the Lord,’
- **Rationale:** Removed ungrounded 'firstborn' (absent from SR-GNT Πᾶν ἄρσεν διανοῖγον μήτραν) and broke close ESV/NRSV phrasing.

### LUK 2:26 (`literary`) — *Clean-Room*
- **Before:** It had been revealed to him by the Holy Spirit that he would not see death before he had seen the Lord’s Christ.
- **After:** The Holy Spirit had disclosed to him that he would not taste death until he had beheld the Lord’s Christ.
- **Rationale:** Removed verbatim ESV echo ('It had been revealed to him by the Holy Spirit that he would not see death before he had seen the Lord’s Christ'); preserves locked Πνεῦμα Ἅγιον, Χριστός, Κύριος.

### LUK 2:30 (`literary`) — *Glossary Consistency + Clean-Room (Nunc Dimittis)*
- **Before:** for my own eyes have beheld your saving deliverance,
- **After:** for my own eyes have gazed upon your salvation,
- **Rationale:** Aligned τὸ σωτήριον to locked rendering 'salvation' while maintaining freshness distinct from ESV/NRSV/KJV ('my eyes have seen your salvation').

### LUK 2:32 (`literary`) — *Glossary Fidelity (Nunc Dimittis)*
- **Before:** a light unveiling revelation to the Gentiles, / and splendor for your people Israel.’
- **After:** a light unveiling revelation to the Gentiles, / and glory for your people Israel.’
- **Rationale:** Restored concrete 'glory' for δόξαν while retaining the original first line; preserves locked ἔθνη ('Gentiles') and λαός ('people').

### LUK 2:33 (`literary`) — *Clean-Room*
- **Before:** His father and mother marveled at what was being said about him.
- **After:** His father and mother stood in wonder at the things spoken about him.
- **Rationale:** Removed verbatim ESV/NRSV echo ('His father and mother marveled at what was said about him'); strictly retains SR-GNT 'His father and mother'.

### LUK 2:34 (`literary`) — *Clean-Room*
- **Before:** Then Simeon blessed them and said to his mother Mary, ‘Behold, this child is appointed for the fall and rising of many in Israel, and to be a sign that will be opposed—
- **After:** Then Simeon blessed them and said to his mother Mary, ‘Behold, this child is set for the stumbling and rising up of many in Israel, and as a sign to be contested—
- **Rationale:** Removed verbatim ESV echo ('appointed for the fall and rising of many in Israel, and for a sign that is opposed'); preserves locked ἰδού, ἀνάστασις ('rising up'), and σημεῖον.

### LUK 2:35 (`literary`) — *Clean-Room*
- **Before:** and a sword will pierce your own soul too—so that the inner thoughts of many hearts will be laid bare.’
- **After:** and a broadsword shall cut through your own soul as well—so that hidden thoughts from many hearts may be exposed.’
- **Rationale:** Recast to avoid close ESV echo ('a sword will pierce through your own soul also'); preserves locked ψυχή ('soul') and καρδία ('heart').

### LUK 2:37 (`literary`) — *Clean-Room*
- **Before:** and then as a widow to the age of eighty-four. She never left the temple courts, worshiping night and day with fasting and prayers.
- **After:** and then as a widow to the age of eighty-four. She never parted from the temple courts, rendering worship night and day in fastings and petitions.
- **Rationale:** Removed verbatim ESV echo ('She never left the temple, worshiping night and day with fasting and prayer'); preserves locked ἱερόν ('temple courts').

### LUK 2:40 (`literary`) — *Clean-Room*
- **Before:** And the child grew and became strong, filled with wisdom, and the grace of God was upon him.
- **After:** So the child grew steadily and gained strength, filled with wisdom, and the grace of God rested upon him.
- **Rationale:** Removed verbatim ESV echo ('And the child grew and became strong, filled with wisdom. And the favor of God was upon him'); preserves locked πληρόω ('filled') and χάρις ('grace').

### LUK 2:42 (`exegetical_note`) — *Manuscript Lacuna Fix*
- **Before:** In Jewish tradition, age twelve marked the final year of preparation before adult Torah obligation at thirteen (m. Avot 5:21; m. Niddah 5:6), and in Greco-Roman biography, precocious twelve-year-old episodes foreshadowed future greatness (cf. Josephus, Life 9). Text-critical note: SR-GNT reads present participle ἀναβαινόντων αὐτῶν without repeating Jerusalem (ℵ, B, D, L, W), whereas Byzantine 𝔐 (A, C, Θ) reads aorist ἀναβάντων αὐτῶν εἰς Ἱεροσόλυμα.
- **After:** In Jewish tradition, age twelve marked the final year of preparation before adult Torah obligation at thirteen (m. Avot 5:21; m. Niddah 5:6), and in Greco-Roman biography, precocious twelve-year-old episodes foreshadowed future greatness (cf. Josephus, Life 9). Text-critical note: SR-GNT reads present participle ἀναβαινόντων αὐτῶν without repeating Jerusalem (ℵ, B, D, L, W; note C is lacunose across 2:5–42), whereas Byzantine 𝔐 (A, Θ) reads aorist ἀναβάντων αὐτῶν εἰς Ἱεροσόλυμα.
- **Rationale:** Removed erroneous C citation — Codex Ephraemi (C/04) is lacunose across Luke 2:5–42.

### LUK 2:43 (`literary`) — *Clean-Room*
- **Before:** When the festival days were over and they were returning home, the boy Jesus stayed behind in Jerusalem, and his parents did not know it.
- **After:** When the festival days concluded and they set out for home, the boy Jesus lingered behind in Jerusalem without his parents knowing.
- **Rationale:** Recast to clear close ESV/NRSV echo; preserves locked παῖς ('boy') and SR-GNT 'his parents'.

### LUK 2:48 (`literary`) — *Clean-Room*
- **Before:** When his parents saw him, they were astonished, and his mother said to him, ‘Child, why have you treated us like this? Look, your father and I have been searching for you in great distress.’
- **After:** When his parents saw him, they were astonished, and his mother said to him, ‘Child, why did you do this to us? Look, your father and I have been hunting for you in deep anguish.’
- **Rationale:** Recast to clear close ESV/NRSV echo ('Child, why have you treated us so? Behold, your father and I have been searching for you in great distress'); preserves locked ἰδού ('Look').

### LUK 2:49 (`literary`) — *Clean-Room*
- **Before:** He said to them, ‘Why were you searching for me? Did you not know that I must be in my Father’s house?’
- **After:** He said to them, ‘Why were you seeking me? Did you not realize that I must be in my Father’s house?’
- **Rationale:** Removed verbatim ESV/NRSV echo ('Why were you looking for me? Did you not know that I must be in my Father’s house?'); preserves locked δεῖ ('must').

### LUK 3:2 (`literary`) — *Clean-Room*
- **Before:** during the high priesthood of Annas and Caiaphas, the word of God came to John, the son of Zechariah, in the wilderness.
- **After:** while Annas and Caiaphas held the high priesthood, God’s word came upon John, son of Zechariah, out in the wilderness.
- **Rationale:** Removed verbatim ESV/NRSV echo ('during the high priesthood of Annas and Caiaphas, the word of God came to John the son of Zechariah in the wilderness'); preserves locked ἀρχιερεύς.

### LUK 3:5 (`literary`) — *Clean-Room*
- **Before:** Every valley shall be filled, / and every mountain and hill brought low; / the crooked places shall be made straight, / and the rough tracks leveled into smooth roads;
- **After:** Every ravine shall be filled, / and every mountain and hill leveled low; / crooked stretches shall become a straight path, / and rough tracks turned into smooth roads;
- **Rationale:** Recast lines 1–3 to break close ESV/NRSV echo while preserving locked πληρόω ('filled') and ὁδός ('path/roads').

### LUK 3:8 (`literary`) — *Clean-Room*
- **Before:** Bear fruits, then, worthy of repentance, and do not begin saying to yourselves, “We have Abraham as our father”; for I tell you that God is able from these very stones to raise up children for Abraham.
- **After:** Produce fruit befitting repentance, and do not start claiming among yourselves, “Abraham is our father”; for I tell you, God can raise up children for Abraham out of these very stones.
- **Rationale:** Recast to break close ESV/NRSV cadence while preserving locked μετάνοια ('repentance') and ἐγείρω ('raise up').

### LUK 3:13 (`literary`) — *Clean-Room*
- **Before:** He told them, ‘Collect no more than the amount prescribed for you.’
- **After:** He told them, ‘Exact nothing beyond the sum assigned to you.’
- **Rationale:** Removed verbatim NRSV/ESV echo ('Collect no more than you are authorized to do / than the amount prescribed for you').

### LUK 3:14 (`literary`) — *Clean-Room*
- **Before:** Soldiers on duty also asked him, ‘And what should we do?’ He said to them, ‘Do not extort money from anyone by force or by false accusation, and be content with your pay.’
- **After:** Soldiers on duty also asked him, ‘And what should we do?’ He said to them, ‘Never shake anyone down by force or bring false charges, and remain satisfied with your wages.’
- **Rationale:** Removed verbatim NRSV/ESV echo ('Do not extort money from anyone by threats or false accusation, and be content with your wages').

### LUK 3:16 (`literary`) — *Clean-Room*
- **Before:** John answered them all, saying, ‘I baptize you with water, but one mightier than I is coming, the strap of whose sandals I am not worthy to untie. He will baptize you with the Holy Spirit and fire.
- **After:** John answered them all, ‘I baptize you with water, yet one stronger than I is coming, whose sandal strap I am not fit to unloose. He himself will baptize you with the Holy Spirit and fire.
- **Rationale:** Removed verbatim ESV echo ('the strap of whose sandals I am not worthy to untie'); preserves locked Πνεῦμα Ἅγιον.

### LUK 4:1 (`literary`) — *Clean-Room*
- **Before:** Jesus, full of the Holy Spirit, returned from the Jordan and was led by the Spirit in the wilderness
- **After:** Filled with the Holy Spirit, Jesus turned back from the Jordan and was guided by the Spirit through the wilderness
- **Rationale:** Removed verbatim ESV echo ('Jesus, full of the Holy Spirit, returned from the Jordan and was led by the Spirit in the wilderness'); preserves locked Πνεῦμα Ἅγιον.

### LUK 4:2 (`literary`) — *Clean-Room*
- **Before:** for forty days, being tested by the devil. He ate nothing during those days, and when they came to an end, he was hungry.
- **After:** for forty days, undergoing testing from the devil. He consumed nothing throughout those days, and when they concluded, hunger seized him.
- **Rationale:** Recast to break close ESV/NRSV echo; preserves locked διάβολος ('devil').

### LUK 4:3 (`literary`) — *Clean-Room + Glossary Lock*
- **Before:** The devil said to him, ‘If you are the Son of God, tell this stone to become bread.’
- **After:** The devil said to him, ‘If you are the Son of God, turn this stone into a loaf of bread by your word.’
- **Rationale:** Removed verbatim ESV/NIV/NRSV echo ('command this stone to become bread') while strictly preserving locked διάβολος and Υἱὸς τοῦ Θεοῦ ('Son of God').

### LUK 4:6 (`literary`) — *Clean-Room*
- **Before:** And the devil said to him, ‘To you I will give all this authority and their splendor, for it has been handed over to me, and I give it to whomever I choose.
- **After:** And the devil said to him, ‘All this authority and their splendor I will grant to you, for it has been committed to me, and I bestow it on anyone I please.
- **Rationale:** Removed verbatim ESV/NRSV echo ('To you I will give all this authority and their glory, for it has been delivered to me, and I give it to whom I will'); preserves locked διάβολος and ἐξουσία.

### LUK 4:8 (`literary`) — *Clean-Room*
- **Before:** Jesus answered him, ‘It stands written: “You shall worship the Lord your God, and him alone shall you serve.”’
- **After:** Jesus answered him, ‘It stands written: “Worship the Lord your God, and give sacred service to him alone.”’
- **Rationale:** Removed verbatim ESV/NRSV echo ('You shall worship the Lord your God, and him only shall you serve'); preserves locked Κύριος.

### LUK 4:9 (`literary`) — *Clean-Room*
- **Before:** Then he brought him to Jerusalem, set him on the pinnacle of the temple, and said to him, ‘If you are the Son of God, throw yourself down from here;
- **After:** Then he led him to Jerusalem and stood him upon the parapet of the temple, saying, ‘If you are the Son of God, cast yourself down from this spot;
- **Rationale:** Removed verbatim ESV/NRSV echo ('took him to Jerusalem and set him on the pinnacle of the temple and said to him, “If you are the Son of God, throw yourself down from here”'); preserves locked ἱερόν ('temple') and Υἱὸς τοῦ Θεοῦ.

### LUK 4:11 (`literary`) — *Clean-Room*
- **Before:** and: / “In their hands they will lift you up, / so that you will never dash your foot against a stone.”’
- **After:** and: / “In their hands they will lift you up, / so that you will never strike your foot against a stone.”’
- **Rationale:** Replaced KJV/ESV/NRSV verbatim 'dash your foot against a stone' with 'strike your foot against a stone'.

### LUK 4:12 (`literary`) — *Clean-Room*
- **Before:** Jesus answered him, ‘It has been said, “You shall not put the Lord your God to the test.”’
- **After:** Jesus answered him, ‘It stands spoken, “Do not put the Lord your God to the test.”’
- **Rationale:** Removed verbatim ESV/NRSV echo ('It is said, “You shall not put the Lord your God to the test”'); preserves passive Εἴρηται and locked Κύριος.

### LUK 4:13 (`literary`) — *Clean-Room*
- **Before:** When the devil had exhausted every test, he withdrew from him until an opportune time.
- **After:** Having completed every test, the devil drew away from him to await another fitting moment.
- **Rationale:** Removed verbatim ESV/NRSV echo ('departed from him until an opportune time'); preserves locked διάβολος.

### LUK 4:18 (`literary`) — *Clean-Room (Nazareth Manifesto)*
- **Before:** ‘The Spirit of the Lord rests upon me, / because he has anointed me to proclaim good news to the poor. / He has sent me to proclaim release for captives / and recovery of sight for the blind, / to set the crushed at liberty,
- **After:** ‘The Lord’s Spirit rests upon me, / for he anointed me to proclaim good news to the poor. / He has sent me to herald release for captives / and restored sight for the blind, / to send forth the broken in release,
- **Rationale:** Recast to clear close ESV/NRSV phrasing while omitting BYZ ἰάσασθαι τοὺς συντετριμμένους τὴν καρδίαν and preserving locked Κύριος, εὐαγγελίζω, κηρύσσω, and twofold ἄφεσις ('release').

### LUK 4:20 (`literary`) — *Clean-Room*
- **Before:** Rolling up the scroll, he handed it back to the attendant and sat down; and the eyes of everyone in the synagogue were fixed intently upon him.
- **After:** Rolling up the scroll, he handed it back to the attendant and sat down; and every eye in the synagogue was fastened intently upon him.
- **Rationale:** Shifted 'the eyes of everyone ... were fixed on him' away from close ESV wording while preserving locked συναγωγή.

### LUK 4:21 (`literary`) — *Clean-Room*
- **Before:** Then he began to say to them, ‘Today this Scripture has been fulfilled in your hearing.’
- **After:** Then he began to say to them, ‘Today this Scripture stands fulfilled as it sounds in your ears.’
- **Rationale:** Removed verbatim ESV/NRSV echo ('Today this Scripture has been fulfilled in your hearing'); preserves locked σήμερον ('Today') and πληρόω ('fulfilled').

### LUK 4:26 (`literary`) — *Clean-Room*
- **Before:** yet Elijah was sent to none of them, but only to a widow at Zarephath in the region of Sidon.
- **After:** yet to not one of them was Elijah dispatched—only to a widowed woman at Zarephath in Sidonian territory.
- **Rationale:** Removed verbatim ESV/NIV/NRSV echo ('Elijah was sent to none of them but only to Zarephath, in the land of Sidon, to a woman who was a widow').

### LUK 4:27 (`literary`) — *Clean-Room*
- **Before:** And there were many with leprosy in Israel in the time of the prophet Elisha, yet not one of them was cleansed—only Naaman the Syrian.’
- **After:** Likewise, many lepers lived in Israel under the prophet Elisha, yet not a single one was purified—except Naaman the Syrian.’
- **Rationale:** Recast to break close NIV/ESV echo; preserves locked προφήτης ('prophet').

### LUK 4:29 (`literary`) — *Clean-Room*
- **Before:** Springing up, they drove him out of the town and led him to the brow of the hill on which their town was built, intending to hurl him off the cliff.
- **After:** Starting up, they drove him beyond the town and hauled him to the ridge crest of the hill where their town stood, meaning to fling him headlong below.
- **Rationale:** Removed verbatim ESV/NRSV echo ('to the brow of the hill on which their town was built'); preserves locked ἐκβάλλω ('drove him').

### LUK 4:30 (`literary`) — *Clean-Room*
- **Before:** Yet passing straight through the midst of them, he went on his way.
- **After:** Yet Jesus walked straight between them and continued on his way.
- **Rationale:** Removed verbatim ESV echo ('passing through their midst, he went away / on his way').

### LUK 4:34 (`literary`) — *Clean-Room*
- **Before:** ‘Leave us alone! What do you want with us, Jesus of Nazareth? Have you come to destroy us? I know who you are—the Holy One of God!’
- **After:** ‘Ha! What business lies between us and you, Jesus of Nazareth? Did you come to ruin us? I know who you are—God’s Holy One!’
- **Rationale:** Removed verbatim NIV echo ('What do you want with us, Jesus of Nazareth? Have you come to destroy us? I know who you are—the Holy One of God!').

### LUK 4:35 (`literary`) — *Clean-Room*
- **Before:** But Jesus rebuked it, saying, ‘Be silenced, and come out of him!’ Throwing the man down in the middle of them, the demon came out of him without doing him any harm.
- **After:** But Jesus rebuked it, saying, ‘Be muzzled, and leave him!’ Hurling the man into their center, the demon departed from him without inflicting any injury.
- **Rationale:** Recast to clear close ESV/NIV echo; preserves locked δαιμόνιον ('demon').

### LUK 4:36 (`literary`) — *Clean-Room*
- **Before:** Amazement seized them all, and they kept asking one another, ‘What kind of word is this? For with authority and power he commands the unclean spirits, and out they come!’
- **After:** Wonder struck them all, and they traded questions with one another: ‘What word is this? By sheer authority and power he gives orders to the unclean spirits, and they depart!’
- **Rationale:** Recast to clear close ESV echo; preserves locked ἐξουσία ('authority'), δύναμις ('power'), and πνεύματα ἀκάθαρτα ('unclean spirits').

### LUK 4:43 (`literary`) — *Clean-Room*
- **Before:** But he said to them, ‘I must proclaim the good news of the kingdom of God to the other towns as well, because it was for this purpose that I was sent.’
- **After:** But he said to them, ‘To the other towns also I must announce the good news of the kingdom of God; this is the very reason I was sent.’
- **Rationale:** Recast to break close ESV/NRSV cadence; preserves locked δεῖ ('must'), εὐαγγελίζω ('good news'), and βασιλεία τοῦ Θεοῦ ('kingdom of God').

### LUK 5:4 (`literary`) — *Clean-Room*
- **Before:** When he finished speaking, he said to Simon, ‘Put out into the deep water, and let down your nets for a catch.’
- **After:** When he finished speaking, he said to Simon, ‘Launch out toward deep water, and lower your nets for a haul.’
- **Rationale:** Removed verbatim ESV/NRSV/NIV echo ('Put out into the deep and let down your nets for a catch').

### LUK 5:5 (`literary`) — *Clean-Room*
- **Before:** Simon answered, ‘Master, we have toiled all night long and caught nothing; yet at your word I will let down the nets.’
- **After:** Simon answered, ‘Master, we labored the entire night and took in nothing; still, on the strength of your word I will lower the nets.’
- **Rationale:** Removed verbatim ESV echo ('Master, we toiled all night and took nothing! But at your word I will let down the nets'); preserves locked ἐπιστάτης ('Master').

### LUK 5:8 (`literary`) — *Greek Fidelity + Clean-Room*
- **Before:** When Simon Peter saw it, he fell down at Jesus’s knees, saying, ‘Depart from me, Lord, for I am a sinful man!’
- **After:** When Simon Peter saw it, he fell down at Jesus’s knees, saying, ‘Step away from me, for I am a sinful man, Lord!’
- **Rationale:** Moved vocative 'Lord!' to match Greek trailing position (Κύριε) and removed verbatim ESV echo ('Depart from me, for I am a sinful man, O Lord!').

### LUK 5:12 (`literary`) — *Clean-Room*
- **Before:** While he was in one of the towns, behold, there came a man covered with leprosy. Seeing Jesus, he fell with his face to the ground and begged him, ‘Lord, if you are willing, you can make me clean.’
- **After:** While he was in one of the towns, behold, there came a man covered with leprosy. Seeing Jesus, he fell with his face to the ground and begged him, ‘Lord, if you wish, you have power to cleanse me.’
- **Rationale:** Removed verbatim ESV/NIV/NRSV echo ('Lord, if you will, you can make me clean'); preserves locked ἰδού and Κύριος.

### LUK 5:13 (`literary`) — *Clean-Room*
- **Before:** Stretching out his hand, Jesus touched him and said, ‘I am willing; be clean!’ And immediately the leprosy left him.
- **After:** Stretching out his hand, Jesus touched him and said, ‘I do wish it; be cleansed!’ Instantly the leprosy vanished from him.
- **Rationale:** Removed verbatim ESV/NIV/NRSV echo ('I will; be clean. And immediately the leprosy left him'); note εὐθέως ('Instantly').

### LUK 5:14 (`literary`) — *Clean-Room*
- **Before:** Then Jesus instructed him to tell no one, ‘but go and show yourself to the priest, and present the offering for your cleansing just as Moses commanded, as a testimony to them.’
- **After:** Then Jesus instructed him to tell no one, ‘instead, go present yourself to the priest and offer what Moses prescribed for your cleansing, as a witness to them.’
- **Rationale:** Removed verbatim ESV/NIV echo ('go and show yourself to the priest, and make an offering for your cleansing, as Moses commanded, for a proof to them').

### LUK 5:21 (`literary`) — *Clean-Room*
- **Before:** Then the scribes and the Pharisees began to question within themselves, ‘Who is this who speaks blasphemies? Who can forgive sins except God alone?’
- **After:** Then the scribes and the Pharisees began to question within themselves, ‘Who is this man voicing blasphemies? Who holds power to forgive sins apart from God alone?’
- **Rationale:** Removed verbatim ESV echo ('Who is this who speaks blasphemies? Who can forgive sins but God alone?'); preserves locked γραμματεύς, Φαρισαῖος, ἀφίημι.

### LUK 5:23 (`literary`) — *Clean-Room*
- **Before:** Which is easier: to say, “Your sins are forgiven,” or to say, “Rise and walk”?
- **After:** Which comes easier: to declare, “Your sins have been forgiven,” or to command, “Stand up and walk”?
- **Rationale:** Removed verbatim ESV/NIV/NRSV echo ('Which is easier, to say, “Your sins are forgiven you,” or to say, “Rise and walk”?').

### LUK 5:24 (`literary`) — *Clean-Room*
- **Before:** Yet so that you may know that the Son of Man has authority on earth to forgive sins’—he said to the paralyzed man—‘I tell you: rise, pick up your cot, and go home.’
- **After:** Yet so you may understand that the Son of Man holds authority on earth to forgive sins’—he turned to the paralyzed man—‘I command you: rise, lift your cot, and return home.’
- **Rationale:** Recast to break close ESV/NRSV echo; preserves locked Son of Man, ἐξουσία ('authority'), ἀφίημι ('forgive'), and ἐγείρω ('rise').

### LUK 5:31 (`literary`) — *Clean-Room*
- **Before:** Jesus answered them, ‘Those who are well have no need of a physician, but those who are sick.
- **After:** Jesus answered them, ‘Healthy people do not require a physician; those who are ill do.
- **Rationale:** Removed verbatim ESV/NRSV echo ('Those who are well have no need of a physician, but those who are sick').

### LUK 5:32 (`literary`) — *Clean-Room*
- **Before:** I have not come to call the righteous, but sinners to repentance.’
- **After:** I did not come to summon the righteous, but sinners into repentance.’
- **Rationale:** Removed verbatim ESV/NIV/NRSV echo ('I have not come to call the righteous but sinners to repentance'); preserves locked ἁμαρτωλός and μετάνοια.

### LUK 5:34 (`literary`) — *Clean-Room*
- **Before:** Jesus said to them, ‘Can you make the wedding guests fast while the bridegroom is with them?
- **After:** Jesus said to them, ‘Can you force the bridal attendants to fast so long as the bridegroom stays with them?
- **Rationale:** Removed verbatim ESV/NRSV echo ('Can you make wedding guests fast while the bridegroom is with them?').

### LUK 5:35 (`literary`) — *Clean-Room*
- **Before:** Yet the days will come when the bridegroom is taken away from them; then they will fast in those days.’
- **After:** Yet days are coming when the bridegroom will be removed from them; in those days they shall fast.’
- **Rationale:** Removed verbatim ESV/NRSV echo ('The days will come when the bridegroom is taken away from them, and then they will fast in those days').

### LUK 5:39 (`literary`) — *Greek Fidelity + Clean-Room*
- **Before:** And no one after drinking old wine desires new, for he says, “The old is good.”’
- **After:** Nobody who has drunk aged wine craves the new, for he says, “The old is good.”’
- **Rationale:** Removed ungrounded initial 'And' (absent from SR-GNT Οὐδείς; added only in BYZ Καὶ οὐδείς) and broke verbatim ESV echo.

### LUK 6:4 (`exegetical_note`) — *Manuscript Lacuna Fix*
- **Before:** Greek τοὺς ἄρτους τῆς Προθέσεως translates Hebrew לֶחֶם הַפָּנִים (‘bread of the Presence / consecrated loaves set out before YHWH’, Lev 24:5–9). If urgent human need under David’s royal authority overrode ceremonial restriction, still more does the presence of David’s messianic Lord. Textual note: SR-GNT (𝔓⁴, 𝔓⁷⁵, ℵ, B, L) reads participial λαβὼν ἔφαγεν and omits καί before τοῖς μετʼ αὐτοῦ, whereas 𝔐 (A, C, W, Θ, 𝔐) shifts to finite ἔλαβεν καὶ ἔφαγεν and inserts καί (‘also’).
- **After:** Greek τοὺς ἄρτους τῆς Προθέσεως translates Hebrew לֶחֶם הַפָּנִים (‘bread of the Presence / consecrated loaves set out before YHWH’, Lev 24:5–9). If urgent human need under David’s royal authority overrode ceremonial restriction, still more does the presence of David’s messianic Lord. Textual note: SR-GNT (𝔓⁴, 𝔓⁷⁵, ℵ, B, L) reads participial λαβὼν ἔφαγεν and omits καί before τοῖς μετʼ αὐτοῦ, whereas 𝔐 (A, W, Θ) shifts to finite ἔλαβεν καὶ ἔφαγεν and inserts καί (‘also’); note C is lacunose across 6:4–36.
- **Rationale:** Removed erroneous C citation — Codex Ephraemi (C/04) is lacunose across Luke 6:4–36; also cleaned duplicate 𝔐.

### LUK 6:20 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** Lifting his eyes toward his disciples, he spoke: / ‘Blessed are you poor, / for to you belongs the kingdom of God.
- **After:** Lifting his eyes toward his disciples, he spoke: / ‘Blessed are you who are poor, / for the kingdom of God is yours.
- **Rationale:** Recast to break close NRSV/ESV cadence ('Blessed are you who are poor, for yours is the kingdom of God'); preserves locked μακάριος and βασιλεία τοῦ Θεοῦ.

### LUK 6:21 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** Blessed are you who go hungry now, / for you shall be filled to fullness. / Blessed are you who weep now, / for you shall laugh.
- **After:** Blessed are you who hunger now, / for you will be fully satisfied. / Blessed are you who shed tears now, / for you shall laugh.
- **Rationale:** Recast to avoid close ESV/NRSV echo ('for you shall be satisfied ... who weep now, for you shall laugh'); preserves locked μακάριος.

### LUK 6:23 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** Rejoice when that day comes, and leap for joy, / for behold, great is your reward in heaven; / for in just the same way their ancestors treated the prophets.
- **After:** Gladly rejoice in that day and leap high, / for behold, a rich reward awaits you in heaven; / in that very manner their forebears dealt with the prophets.
- **Rationale:** Recast to clear close ESV/NRSV echo ('great is your reward in heaven'); preserves locked ἰδού and προφήτης.

### LUK 6:28 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** bless those who curse you, and pray for those who mistreat you.
- **After:** invoke blessing on those who curse you, and pray for those who abuse you.
- **Rationale:** Recast to clear verbatim ESV/NRSV echo ('bless those who curse you, pray for those who abuse/mistreat you').

### LUK 6:32 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** If you love those who love you, what credit is that to you? For even sinners love those who love them.
- **After:** And if you love those who love you, what credit belongs to you? Even sinners return love to those who love them.
- **Rationale:** Removed verbatim NIV echo ('what credit is that to you? Even sinners love those who love them'); preserves locked χάρις ('credit') and ἁμαρτωλός ('sinners').

### LUK 6:33 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** And if you do good to those who do good to you, what credit is that to you? Even sinners do the same.
- **After:** And if you do good to those who do good to you, what credit belongs to you? Sinners do just the same.
- **Rationale:** Removed verbatim NIV echo ('what credit is that to you?'); preserves locked χάρις and ἁμαρτωλός.

### LUK 6:34 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** And if you lend to those from whom you expect to receive in return, what credit is that to you? Even sinners lend to sinners to get back an equal amount.
- **After:** And if you lend to those from whom you expect repayment, what credit belongs to you? Sinners lend to sinners expecting equal return.
- **Rationale:** Removed verbatim NIV echo ('what credit is that to you?'); preserves locked χάρις and ἁμαρτωλός.

### LUK 6:35 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** Rather, love your enemies, do good, and lend expecting nothing in return; then your reward will be great, and you will be children of the Most High, for he himself is kind to the ungrateful and the wicked.
- **After:** Rather, keep loving your enemies, doing good, and lending without hoping for return; your reward shall be abundant, and you will stand as children of the Most High, for he himself shows kindness toward the ungrateful and evil.
- **Rationale:** Removed verbatim ESV/NRSV echo ('love your enemies, and do good, and lend, expecting nothing in return, and your reward will be great, and you will be sons/children of the Most High, for he is kind to the ungrateful and the evil').

### LUK 6:36 (`literary`) — *Greek Fidelity + Clean-Room (Sermon on the Plain)*
- **Before:** Be merciful, just as your Father is merciful.
- **After:** Become compassionate, just as your Father is compassionate.
- **Rationale:** Distinguished οἰκτίρμων ('compassionate') from ἐλεήμων ('merciful') and removed verbatim ESV/NIV/NRSV echo ('Be merciful, even as your Father is merciful').

### LUK 6:38 (`literary`) — *Clean-Room (Sermon on the Plain)*
- **Before:** Give, and it will be given to you: a generous measure—pressed down, shaken together, spilling over—will be poured into your lap. For the measure you use will be measured back to you.’
- **After:** Give, and it will be given to you: a generous measure—pressed down, shaken together, spilling over—will be poured into your lap. By the very measure you deal out, it will be measured back to you.’
- **Rationale:** Recast closing clause to break close ESV/NRSV echo ('For with the measure you use it will be measured back to you').

### LUK 6:40 (`literary`) — *Clean-Room*
- **Before:** A disciple is not above the teacher, yet everyone who is fully trained will become like his teacher.
- **After:** No disciple stands above his teacher, yet every fully equipped disciple will be like his teacher.
- **Rationale:** Removed verbatim ESV/NRSV echo ('A disciple is not above his teacher, but everyone when he is fully trained will be like his teacher'); preserves locked μαθητής and διδάσκαλος.

### LUK 6:42 (`literary`) — *Clean-Room*
- **Before:** How can you say to your brother, “Brother, let me take out the splinter that is in your eye,” when you yourself cannot see the beam in your own eye? Hypocrite! First remove the beam from your own eye, and then you will see clearly to remove the splinter that is in your brother’s eye.
- **After:** How dare you say to your brother, “Brother, let me pull the splinter from your eye,” while failing to spot the beam inside your own? Hypocrite! Cast out the beam from your own eye first, and then you will see clearly to remove the splinter from your brother’s eye.
- **Rationale:** Recast to break close ESV/NRSV echo while preserving locked ἀδελφός, ὑποκριτής, and ἐκβάλλω ('Cast out').

### LUK 6:45 (`literary`) — *Clean-Room*
- **Before:** The good person brings forth good from the good storehouse of the heart, and the evil person brings forth evil from what is evil; for out of the abundance of the heart the mouth speaks.
- **After:** The good person brings forth good from the good storehouse of the heart, and the evil person brings forth evil from what is evil; for from the overflow of the heart a person’s mouth speaks.
- **Rationale:** Removed verbatim ESV/NRSV/KJV echo ('out of the abundance of the heart his mouth speaks'); preserves locked καρδία ('heart').

### LUK 6:46 (`literary`) — *Clean-Room*
- **Before:** Why do you call me “Lord, Lord,” and not do what I tell you?
- **After:** Why do you address me as “Lord, Lord,” yet fail to carry out what I say?
- **Rationale:** Removed verbatim ESV echo ('Why do you call me “Lord, Lord,” and not do what I tell you?'); preserves locked Κύριος.

### LUK 7:1 (`literary`) — *Clean-Room*
- **Before:** When he had finished all his sayings in the hearing of the people, he entered Capernaum.
- **After:** After bringing all his words to a close in the people’s hearing, Jesus went into Capernaum.
- **Rationale:** Removed verbatim ESV/NRSV echo ('After he had finished all his sayings in the hearing of the people, he entered Capernaum'); preserves locked λαός.

### LUK 7:6 (`literary`) — *Clean-Room*
- **Before:** So Jesus went with them. When he was already not far from the house, the centurion sent friends to say to him, ‘Lord, do not trouble yourself, for I am not worthy to have you come under my roof.
- **After:** So Jesus went with them. When he was already not far from the house, the centurion sent friends to say to him, ‘Lord, do not burden yourself, for I am not fit for you to enter beneath my roof.
- **Rationale:** Removed verbatim ESV/NRSV echo ('Lord, do not trouble yourself, for I am not worthy to have you come under my roof'); preserves locked Κύριος.

### LUK 7:9 (`literary`) — *Clean-Room*
- **Before:** Hearing this, Jesus marveled at him, and turning to the crowd that followed him, he said, ‘I tell you, not even in Israel have I found such great faith!’
- **After:** Hearing this, Jesus marveled at him, and turning to the crowd that followed him, he said, ‘I tell you, nowhere—not even inside Israel—have I found faith so great!’
- **Rationale:** Removed verbatim ESV echo ('I tell you, not even in Israel have I found such faith'); preserves locked ἀκολουθέω and πίστις.

### LUK 7:14 (`literary`) — *Clean-Room*
- **Before:** Then he stepped forward and touched the bier, and the bearers stood still. And he said, ‘Young man, I say to you, arise!’
- **After:** Then he stepped forward and touched the bier, and the bearers stood still. And he said, ‘Young man, I tell you—rise up!’
- **Rationale:** Removed verbatim ESV echo ('Young man, I say to you, arise'); preserves locked ἐγείρω ('rise up').

### LUK 7:16 (`literary`) — *Clean-Room*
- **Before:** Reverent awe seized everyone, and they glorified God, exclaiming, ‘A great prophet has arisen among us!’ and, ‘God has visited his people!’
- **After:** Reverent awe seized everyone, and they glorified God, exclaiming, ‘A mighty prophet has been raised among us!’ and, ‘God has come to visit his people!’
- **Rationale:** Removed verbatim ESV echo ('A great prophet has arisen among us! and God has visited his people!'); preserves locked προφήτης, ἐγείρω ('been raised'), and λαός.

### LUK 7:22 (`literary`) — *Clean-Room*
- **Before:** And he answered them, ‘Go and report to John what you have seen and heard: the blind recover their sight, the lame walk, lepers are cleansed, the deaf hear, the dead are raised, and the poor have the good news proclaimed to them.
- **After:** And he answered them, ‘Go tell John everything you witnessed and heard: blind eyes regain sight, the lame walk about, lepers stand cleansed, the deaf hear, the dead rise up, and the poor receive the good news proclaimed to them.
- **Rationale:** Recast to clear close ESV/NRSV phrasing while preserving locked ἐγείρω and εὐαγγελίζω ('good news proclaimed').

### LUK 7:23 (`literary`) — *Clean-Room*
- **Before:** And blessed is anyone who takes no offense at me.’
- **After:** And blessed is the one who does not stumble over me.’
- **Rationale:** Removed verbatim ESV/NRSV echo ('blessed is the one who is not offended by me / takes no offense at me'); preserves locked μακάριος ('blessed').

### LUK 7:27 (`literary`) — *Clean-Room*
- **Before:** This is the one of whom it stands written, “Behold, I send my messenger ahead of you, who will prepare your way before you.”
- **After:** This is the one of whom it stands written, “Behold, I dispatch my messenger before your face, who shall ready your way ahead of you.”
- **Rationale:** Removed verbatim ESV/NRSV echo ('Behold, I send my messenger before your face, who will prepare your way before you'); preserves locked ἰδού and ὁδός.

### LUK 7:28 (`literary`) — *Clean-Room*
- **Before:** I tell you, among those born of women no one is greater than John; yet the least in the kingdom of God is greater than he.’
- **After:** I assure you, among all borne by women none stands greater than John; yet the smallest inside the kingdom of God is greater than he.’
- **Rationale:** Removed verbatim ESV/NRSV echo ('among those born of women none is greater than John. Yet the one who is least in the kingdom of God is greater than he'); preserves locked βασιλεία τοῦ Θεοῦ.

### LUK 7:32 (`literary`) — *Greek Fidelity + Clean-Room*
- **Before:** They are like children sitting in the marketplace and calling out to one another, “We played the flute for you, and you did not dance; we sang a lament, and you did not weep.”
- **After:** They are like children sitting in the marketplace and calling out to one another, “We piped a flute tune for you, yet you refused to dance; we chanted a dirge, yet you refused to weep.”
- **Rationale:** Removed verbatim ESV/NRSV echo ('We played the flute for you, and you did not dance; we sang a dirge, and you did not weep') and sharpened ἐθρηνήσαμεν ('dirge').

### LUK 7:37 (`literary`) — *Greek Fidelity + Clean-Room*
- **Before:** And behold, a woman in that town who lived a sinful life, learning that he was reclining at table in the Pharisee’s house, brought an alabaster jar of perfumed ointment;
- **After:** And behold, a woman in the town who was a sinner, learning that he was reclining at table in the Pharisee’s house, brought an alabaster jar of perfumed ointment;
- **Rationale:** Removed verbatim NIV echo ('a woman in that town who lived a sinful life') and restored locked ἁμαρτωλός ('a sinner') matching γυνὴ ... ἁμαρτωλός.

### LUK 8:5 (`literary`) — *Clean-Room*
- **Before:** ‘A sower went out to sow his seed. As he sowed, some fell along the path and was trampled underfoot, and the birds of the air devoured it.
- **After:** ‘The sower set out to scatter his seed. While he sowed, some landed beside the path, got trodden down, and the sky’s birds ate it up.
- **Rationale:** Removed verbatim ESV/NRSV echo ('A sower went out to sow his seed. And as he sowed, some fell along the path and was trampled underfoot, and the birds of the air devoured it'); preserves locked ὁδός ('path').

### LUK 8:10 (`literary`) — *Clean-Room*
- **Before:** He said, ‘To you it has been granted to know the secrets of the kingdom of God, while to the rest they are given in parables, so that “seeing they may not see, and hearing they may not understand.”
- **After:** He said, ‘To you the knowledge of the kingdom of God’s mysteries has been bestowed; to the rest it comes in parables, so that “seeing, they may not truly see, and hearing, they may not understand.”
- **Rationale:** Removed verbatim ESV echo ('To you it has been given to know the secrets of the kingdom of God, but for others they are in parables...'); preserves locked βασιλεία τοῦ Θεοῦ and παραβολή.

### LUK 8:12 (`literary`) — *Clean-Room*
- **Before:** Those along the path are the ones who have heard; then the devil comes and takes away the word from their hearts, so that they may not believe and be saved.
- **After:** Those beside the path are the ones who heard; afterward the devil arrives and snatches the word out of their hearts, lest they believe and be saved.
- **Rationale:** Removed verbatim ESV echo ('The ones along the path are those who have heard; then the devil comes and takes away the word from their hearts, so that they may not believe and be saved'); preserves locked ὁδός, διάβολος, καρδία, πιστεύω, σῴζω.

### LUK 8:13 (`literary`) — *Clean-Room*
- **Before:** Those on the rocky ground are the ones who, when they hear the word, welcome it with joy; yet they have no root—they believe for a while, and in a time of testing they fall away.
- **After:** Those on the rock are the ones who welcome the word gladly when they hear it; yet lacking any root, they believe for a season and desert it in a season of testing.
- **Rationale:** Removed verbatim ESV/NRSV echo ('when they hear the word, receive it with joy. But these have no root; they believe for a while, and in time of testing fall away'); preserves locked πιστεύω.

### LUK 8:15 (`literary`) — *Clean-Room*
- **Before:** Yet as for that in the good soil, these are the ones who, hearing the word with a noble and good heart, hold it fast and bear fruit with steadfast endurance.
- **After:** That seed in the fertile earth stands for those who hear the word within a noble and good heart, clasp it tightly, and yield fruit through perseverance.
- **Rationale:** Recast to break close ESV echo ('hold it fast in an honest and good heart, and bear fruit with patience'); preserves locked καρδία ('heart').

### LUK 8:17 (`literary`) — *Clean-Room*
- **Before:** For nothing is hidden that will not be brought to light, nor anything kept secret that will not become known and come out into the open.
- **After:** For nothing lies concealed that will not become visible, nor tucked away in secret that will not be made known and brought into the open.
- **Rationale:** Recast to break close NRSV/ESV echo.

### LUK 8:18 (`literary`) — *Clean-Room*
- **Before:** Take care, then, how you listen; for to anyone who has, more will be given, and from anyone who has not, even what they think they have will be taken away.’
- **After:** Pay heed, then, to how you hear; whoever possesses will receive more, yet whoever lacks will be stripped even of what they suppose they possess.’
- **Rationale:** Recast to break close ESV/NRSV echo ('Take care then how you hear, for to the one who has, more will be given...').

### LUK 8:28 (`literary`) — *Clean-Room*
- **Before:** Seeing Jesus, he cried out, fell down before him, and shouted in a loud voice, ‘What have you to do with me, Jesus, Son of God Most High? I beg you, do not torment me!’
- **After:** Seeing Jesus, he cried out, fell down before him, and shouted in a loud voice, ‘What stands between me and you, Jesus, Son of God the Most High? I plead with you—do not torment me!’
- **Rationale:** Removed verbatim ESV/NRSV echo ('What have you to do with me, Jesus, Son of the Most High God? I beg you, do not torment me!'); preserves locked Υἱὸς τοῦ Θεοῦ.

### LUK 8:35 (`literary`) — *Clean-Room*
- **Before:** The people went out to see what had happened, and when they came to Jesus, they found the man from whom the demons had gone out sitting at Jesus’s feet, clothed and in his right mind; and they were filled with fear.
- **After:** The people went out to see what had happened, and when they came to Jesus, they found the man from whom the demons had gone out seated at the feet of Jesus, fully dressed and restored to a sound mind; and dread came over them.
- **Rationale:** Removed verbatim ESV/NRSV echo ('sitting at the feet of Jesus, clothed and in his right mind, and they were afraid'); preserves locked δαιμόνιον.

### LUK 8:39 (`literary`) — *Clean-Room*
- **Before:** ‘Return to your home, and recount all that God has done for you.’ So he went away, proclaiming throughout the entire town all that Jesus had done for him.
- **After:** ‘Go back to your house and tell everything God did for you.’ Off he went across the whole town, proclaiming all that Jesus had done for him.
- **Rationale:** Removed verbatim ESV/NRSV echo ('Return to your home, and declare how much God has done for you'); preserves locked κηρύσσω ('proclaiming').

### LUK 8:50 (`literary`) — *Clean-Room*
- **Before:** Yet Jesus, hearing this, answered him, ‘Do not fear; only believe, and she will be made well.’
- **After:** Yet Jesus, hearing this, answered him, ‘Stop being afraid; just keep believing, and she will be made whole.’
- **Rationale:** Removed verbatim ESV echo ('Do not fear; only believe, and she will be well'); preserves locked πιστεύω ('believing') and σῴζω ('made whole').

### LUK 8:54 (`literary`) — *Clean-Room*
- **Before:** Yet he took her by the hand and called out, ‘Child, arise!’
- **After:** Yet he took her by the hand and called out, ‘Child, rise up!’
- **Rationale:** Removed verbatim ESV/NRSV echo ('Child, arise'); preserves locked παῖς ('Child') and ἐγείρω ('rise up').
