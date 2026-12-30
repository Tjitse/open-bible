# Pass 2 Adversarial Fidelity & Clean-Room Audit — Acts 10–19 (`ACT` 10–19)

- **Auditor Model:** Gemini Helium (High)
- **Scope:** Acts of the Apostles chapters 10–19 (**10 chapters, 367 verses**)
- **Sources Audited Against:** `data/nt/ACT/ch_10.json`–`ch_19.json` (SR-GNT CC BY 4.0 + Robinson–Pierpont Byzantine Majority Text), `CHARTER.md`, `data/nt/glossary_synoptics_acts.json` (65 locked Synoptics & Acts lemmas)
- **Finalized Output:** `translations/nt/ACT/ch_10.json`–`ch_19.json`
- **Automated Verification (`export_nt.audit_chapter`):** **0 errors, 0 warnings** across all 10 chapters (367 verses)
- **Total Verified Edits Applied:** **66** itemized field replacements across 49 verses

---

## 1. Automated Hard-Gate Certificate

| Gate | Status | Result |
|---|---|---|
| Verse count vs. `data/nt/ACT/ch_10..19.json` | PASS | **367 / 367** verses (48+30+25+52+28+41+40+34+28+41) |
| `export_nt.audit_chapter` errors / warnings | PASS | **0 errors, 0 warnings** across all 10 chapters |
| `"auditor_model"` stamped on all chapters | PASS | `"Gemini Helium (High)"` in `ch_10.json`–`ch_19.json` |
| Word-count ratio (`0.65x–2.85x`, skipping `15:34`) | PASS | 0 violations |
| Straight ASCII quotes (`'`, `"`) | PASS | **0** anywhere (tiers + `exegetical_note`) |
| Curly quote balance (`“ ”`, `‘ ’`) | PASS | **100%** balanced across all 10 chapters × 3 tiers |
| Single square brackets `[...]` in `OLV`/`ODV` | PASS | **0** violations |
| Papyrus sigla superscript normalization | PASS | **0** un-superscripted sigla (`𝔓³⁸`, `𝔓⁴⁵`, `𝔓⁷⁴`, `𝔓¹²⁷`) |
| Poetry lineation (`is_poetry: true`) | PASS | **8 verses:** `13:33–35, 41, 47`; `15:16–18` |
| `ACT 15:34` (`byzantine_only: false`, omitted in both) | PASS | Exact `[[Verse omitted in the earliest Greek manuscripts and the Byzantine Majority Text; see note.]]` in OAV/OLV/ODV |
| `ACT 19:41` (`byzantine_only: true`) | PASS | `[[ ... ]]` wrapping exact RP Byzantine text in OAV/OLV/ODV + versification split note |

---

## 2. Key Exegetical, Text-Critical & Glossary Verifications

1. **Manuscript Witness Lacunae Audited & Corrected:**
   - **`ACT 10:3` (`exegetical_note`):** Removed erroneous citation of Codex Bezae `D` (whose Greek text is lacunose in Acts `8:29–10:14`); now cites `𝔐` with lacuna note.
   - **`ACT 13:45` (`exegetical_note`):** Removed erroneous citation of `𝔓⁴⁵` (lacunose in `13:37–45`).
   - **`ACT 14:9` (`exegetical_note`):** Removed erroneous citation of `𝔓⁴⁵` (lacunose in `14:4–14`).
   - **`ACT 14:14` (`exegetical_note`):** Removed erroneous citation of `𝔓⁴⁵` (lacunose in `14:4–14`).
   - **`ACT 15:8` (`exegetical_note`):** Removed erroneous citation of `𝔓⁴⁵` (lacunose in `15:8–18`).
   - **`ACT 15:34` (`exegetical_note`):** Verified accurate note that `𝔓⁴⁵` is lacunose `15:26–38` and added scholarly note on 5th-century Oxyrhynchus papyrus **`𝔓¹²⁷`** (P. Oxy. 4968, extant `15:29–31, 34–36, 38–41`), whose line-length reconstruction indicates inclusion of a form of the longer reading.
   - **`ACT 15:20` (`exegetical_note`):** Confirmed `𝔓⁴⁵` genuinely omits `καὶ τῆς πορνείας` at `15:20` (and extant `15:19–26`).
   - **`ACT 16:37–19:41`:** Confirmed zero erroneous citations of Codex `C` (lacunose `16:37–20:10`). All `𝔓³⁸` citations verified within extant ranges (`18:27–19:6, 12–16`), and `𝔓⁴⁵` verified absent after `17:17`.

2. **SR-GNT Cruxes Checked & Verified:**
   - **`10:14, 28` & `11:8` (`ἀκάθαρτος`):** Distinguished strictly as Levitical ritual impurity (distinct from demonic `πνεῦμα ἀκάθαρτον`). Harmonized `11:8` across all 3 tiers (`ritually-unclean` / `ritually unclean` / `ritually impure`) and fixed `10:14` OLV/ODV to retain SR-GNT conjunctive `καί` (`and`) instead of Byzantine `ἤ` (`or`).
   - **`11:20` (`Ἑλληνιστάς`), `11:26` (`Χριστιανούς`), `12:25` (`εἰς Ἰερουσαλήμ`), `13:18` (`ἐτροποφόρησεν`), `13:23` (`Σωτῆρα, Ἰησοῦν`), `13:48` (`τεταγμένοι`):** Verified across all 3 tiers and notes.
   - **`15:18` (`γνωστὰ ἀπʼ αἰῶνος`):** Verified terse 3-token SR-GNT reading preserved in all 3 tiers (`is_poetry: true`).
   - **`15:20, 29` (Apostolic Decree):** Verified all four SR-GNT abstentions + Western Golden Rule variant notes.
   - **`17:18` (`δαιμόνιον`):** Verified classical Greek `foreign deities` (OAV) / `foreign divinities` (OLV) / `foreign gods` (ODV) — never `demons`.
   - **`17:22–31` (Areopagus speech):** Verified Epimenides & Aratus attributions in `17:28` and forensic `πίστιν παρασχών` (`assurance / proof`) in `17:31`.
   - **`17:24`, `19:24` (`ναός`) vs. `19:27` (`ἱερόν`):** Verified strict lexical distinction (`sanctuaries / shrines` vs. `temple-complex / temple / temple grounds`).
   - **`19:9, 23` (`ὁδός`):** Verified capitalized `the Way` in all 3 tiers.
   - **`19:35` (`γραμματεύς`):** Verified civic Ephesian `city-clerk` (OAV) / `town clerk` (OLV/ODV).
   - **`19:32, 39, 40, 41` (`ἐκκλησία`):** Verified civic `assembly` across ch. 19; tightened `19:32` ODV from `whole crowd` to `whole assembly`.

3. **Charter Rule 1 (Narrative Historical Presents):**
   - Verified all narrative historical presents kept present in `OAV` and converted to past tense in `OLV`/`ODV`: `10:11` (`θεωρεῖ`), `10:27` (`εὑρίσκει`), `10:31` (`φησίν`), `12:8` (`λέγει`), `19:35` (`φησίν`). Timeless citational presents (`13:35`, `15:17`) rightly preserved present across tiers.

4. **Locked Glossary Compliance (`glossary_synoptics_acts.json`):**
   - Verified all occurring locked lemmas (`ἐκκλησία`, `γραμματεύς`, `ναός`, `ἱερόν`, `δεῖ`, `ἰδού`, `ἀδελφός`/`ἀδελφοί`, `δαιμόνιον`, `ἀκάθαρτος`, `ὁδός`, `εὐαγγελίζω`/`εὐαγγέλιον`, `κηρύσσω`, `παρρησία`/`παρρησιάζομαι`, `παρακαλέω`/`παράκλησις`, `διάβολος`/`Σατανᾶς`, `εὐθύς`/`εὐθέως`, `Πνεῦμα Ἅγιον`, `δύναμις`, `ἐξουσία`, `σημεῖον`/`τέρατα`, `πίστις`/`πιστεύω`, `λαός`/`ἔθνος`, `Χριστός`, `Κύριος`, `Σωτήρ`/`σωτηρία`/`σῴζω`, `ἄφεσις`, `χάρις`, `δικαιοσύνη`, `θεραπεύω`/`ἰάομαι`).
   - Verified `ἀδελφοί` plural: `brothers` in `OAV`, inclusive `brothers and sisters` in `OLV`/`ODV` for mixed congregational plurals; literal `brothers` preserved for male-only groups (`11:12`, `13:15`, `15:23` senders).

---

## 3. Complete Itemized Edit Log (66 Verified Edits)

### Acts 10 (7 verses, 8 edits)
- **10:3 (`exegetical_note`):** Removed lacunose `D` from `(D 𝔐)` → `(𝔐; note Codex Bezae D Greek is lacunose in Acts 8:29–10:14)`.
- **10:14 (`literary`, `dynamic`):** Preserved SR-GNT conjunctive `καί` (`and`) vs. Byzantine `ἤ` (`or`): `profane or ritually unclean` → `profane and ritually unclean` (OLV); `defiled or ritually impure` → `defiled and ritually impure` (ODV).
- **10:34 (`literary`):** Eliminated ESV/NRSV echo (`shows no partiality`) → `‘Truly I now recognize that God treats no one with favoritism,`.
- **10:38 (`literary`):** Reworked ESV/NRSV/KJV cadence → `how God anointed Jesus from Nazareth with the Holy Spirit and power, and how he traveled about doing good and healing all whom the devil held oppressed, because God was with him.`.
- **10:39 (`literary`):** Eliminated ESV/NRSV echo (`put him to death by hanging him on a tree`) → `They killed him, hanging him upon a tree;`.
- **10:43 (`literary`):** Eliminated ESV/NIV echo → `All the prophets testify concerning him that every person who believes in him gains forgiveness of sins through his name.’`.
- **10:47 (`literary`):** Eliminated ESV echo → `‘Surely no one can withhold water to keep these people from being baptized—they who have received the Holy Spirit just as we did?’`.

### Acts 11 (2 verses, 5 edits)
- **11:8 (`analytical`, `literary`, `dynamic`, `exegetical_note`):** Harmonized Levitical purity rendering of `ἀκάθαρτον` with `10:14, 28` (`ritually-unclean` OAV, `ritually unclean` OLV, `defiled or ritually impure` ODV) and expanded note.
- **11:18 (`literary`):** Eliminated ESV echo (`granted repentance that leads to life`) → `‘Then God has granted even to the Gentiles the repentance that brings life!’`.

### Acts 12 (5 verses, 5 edits)
- **12:2 (`literary`):** Eliminated ESV/NIV echo → `He executed James, the brother of John, by the sword.`.
- **12:8 (`literary`):** Eliminated ESV echo (`He did so. Then the angel said...`) while keeping past-tense OLV for historical present `λέγει` → `Peter obeyed. Then the angel told him, ‘Wrap your cloak around yourself and follow me.’`.
- **12:10 (`literary`):** Eliminated ESV/NRSV/KJV idiom (`of its own accord`) → `which swung open for them by itself.`.
- **12:11 (`literary`):** Eliminated ESV echo → `‘Now I know beyond doubt that the Lord sent out his angel and delivered me from Herod’s grasp and from all that the Jewish people expected.’`.
- **12:24 (`literary`):** Tightened imperfects `ηὔξανεν καὶ ἐπληθύνετο` & distanced ESV → `Yet the word of God kept growing and multiplying.`.

### Acts 13 (10 verses, 10 edits)
- **13:2 (`literary`):** Eliminated verbatim ESV echo → `As they worshiped the Lord and fasted, the Holy Spirit spoke: ‘Set apart Barnabas and Saul for me, for the task to which I have summoned them.’`.
- **13:22 (`literary`):** Eliminated ESV echo & reflected plural `τὰ θελήματά μου` → `“I have found David son of Jesse, a man aligned with my own heart, who will fulfill all my desires.”`.
- **13:26 (`literary`):** Tightened `υἱοὶ γένους Ἀβραάμ` → `Brothers and sisters, descendants of Abraham’s line,`.
- **13:38 (`literary`):** Removed ungrounded addition `freed and` (single Greek verb `δικαιωθῆναι`) and eliminated ESV echo (`let it be known to you`) → `Know this, therefore, brothers and sisters: through this man forgiveness of sins is proclaimed to you, and from everything from which you could not be justified by the Law of Moses,`.
- **13:41 (`literary`):** Reworked poetic Hab 1:5 quotation away from verbatim ESV cadence → `“Look, you despisers, / marvel and vanish away! / For I am carrying out a deed in your days, / a deed you will by no means believe, / even if someone recounts it to you in detail.”’`.
- **13:45 (`exegetical_note`):** Removed lacunose `𝔓⁴⁵` (`13:37–45`).
- **13:46 (`literary`):** Eliminated verbatim ESV echo → `Since you push it away and consider yourselves unworthy of eternal life, behold—we turn now to the Gentiles!`.
- **13:47 (`literary`):** Preserved singular `ἕως ἐσχάτου τῆς γῆς` (`end of the earth`, echoing Acts 1:8) and distanced ESV → `“I have set you as a light for the Gentiles, / to bring salvation to the end of the earth.”’`.
- **13:48 (`literary`):** Eliminated ESV echo → `Hearing this, the Gentiles rejoiced and gave glory to the word of the Lord; and all who had been appointed to eternal life believed.`.
- **13:50 (`literary`):** Eliminated near-verbatim ESV echo while preserving locked `ἐκβάλλω` (`drove them out`) → `But the Jews stirred up the devout women of noble rank and the city’s leading men, roused persecution against Paul and Barnabas, and drove them out from their borders.`.

### Acts 14 (5 verses, 6 edits)
- **14:9 (`exegetical_note`):** Removed lacunose `𝔓⁴⁵` (`14:4–14`).
- **14:14 (`literary`, `exegetical_note`):** Freshened `tore their clothes` → `ripped their garments` and removed lacunose `𝔓⁴⁵` (`14:4–14`).
- **14:17 (`literary`):** Eliminated ESV echo → `yet he did not leave himself unattested, doing good by granting you rain from heaven and fruitful seasons, filling your hearts with food and gladness.’`.
- **14:22 (`literary`):** Eliminated classic ESV/NRSV echo while preserving locked `δεῖ` & `βασιλεία τοῦ Θεοῦ` → `declaring, ‘We must enter the kingdom of God through many afflictions.’`.
- **14:27 (`literary`):** Eliminated ESV echo → `they reported everything God had done with them, and how he had opened to the Gentiles a door of faith.`.

### Acts 15 (8 verses, 8 edits)
- **15:8 (`exegetical_note`):** Removed lacunose `𝔓⁴⁵` (`15:8–18`).
- **15:22 (`literary`):** Eliminated verbatim ESV echo → `Then the apostles and the elders, along with the whole church, agreed to select men from among themselves and dispatch them to Antioch with Paul and Barnabas.`.
- **15:25 (`literary`):** Distanced repetitive `seemed good` phrasing → `we resolved with one accord to select men and send them to you`.
- **15:28 (`literary`):** Eliminated ESV echo → `For both the Holy Spirit and we judged it right to impose no heavier burden on you beyond these essential requirements:`.
- **15:29 (`literary`):** Eliminated ESV echo → `You will do well to guard yourselves carefully from these things.`.
- **15:33 (`literary`):** Eliminated ESV echo → `they were released with a blessing of peace by the brothers and sisters to go back to those who had sent them.`.
- **15:34 (`exegetical_note`):** Added witness note documenting 5th-century Oxyrhynchus papyrus **`𝔓¹²⁷`** (P. Oxy. 4968) alongside Codex `C` and Western `D`, preserving exact `𝔓⁴⁵` lacuna notice (`15:26–38`).
- **15:36 (`literary`):** Eliminated ESV echo → `‘Come, let us go back to check on the brothers and sisters in every city where we announced the word of the Lord, to see how they fare.’`.

### Acts 16 (5 verses, 5 edits)
- **16:5 (`literary`):** Eliminated ESV/NIV echo and sharpened imperfects `ἐστερεοῦντο` / `ἐπερίσσευον` → `Thus the churches were made strong in the faith and kept increasing in number day by day.`.
- **16:14 (`literary`):** Eliminated verbatim ESV echo → `The Lord opened her heart wide to heed the things spoken by Paul.`.
- **16:28 (`literary`):** Eliminated verbatim ESV echo and captured `ἅπαντες` + `γάρ` → `Yet Paul called out in a loud voice, ‘Do yourself no harm, for every one of us is here.’`.
- **16:34 (`literary`):** Eliminated ESV echo and reflected strong `ἠγαλλιάσατο` → `and he exulted with his entire household, because he had come to believe in God.`.
- **16:37 (`literary`):** Tightened conative present `ἐκβάλλουσιν` (removed loose `want to`) → `And now are they driving us out secretly? Certainly not!`.

### Acts 17 (8 verses, 9 edits)
- **17:6 (`literary`, `dynamic`):** Eliminated classic ESV/NRSV/KJV echo (`turned the world upside down`) → `thrown the inhabited world into upheaval` (OLV); `stirred up unrest across the whole empire` (ODV).
- **17:11 (`literary`):** Eliminated verbatim ESV echo → `studying the Scriptures day by day to see whether these things stood true.`.
- **17:23 (`literary`):** Eliminated ESV echo → `So that which you revere without knowing, I now proclaim to you.`.
- **17:24 (`literary`):** Eliminated near-verbatim ESV echo while preserving locked `ναοῖς` (`shrines`) → `The God who fashioned the world and all that fills it—being Lord of heaven and earth—does not inhabit handmade shrines,`.
- **17:25 (`literary`):** Eliminated verbatim ESV echo while preserving locked classical `θεραπεύεται` (`served`) → `nor does he rely on human hands to serve him, as if he lacked anything, since he himself grants to all people life and breath and all things.`.
- **17:27 (`literary`):** Eliminated ESV echo → `so that they would seek God, hoping perhaps to grope their way toward him and find him—though indeed he is not far from each of us.`.
- **17:30 (`literary`):** Aligned imperative tone with SR-GNT `ἀπαγγέλλει` (vs. Byzantine `παραγγέλλει`) → `that all people everywhere should repent,`.
- **17:31 (`literary`):** Eliminated verbatim ESV echo while preserving forensic `πίστιν παρασχών` (`assurance`) → `because he has set a day when he is going to judge the inhabited world in righteousness through a man he has appointed—furnishing assurance to all by raising him from the dead.’`.

### Acts 18 (2 verses, 2 edits)
- **18:10 (`literary`):** Eliminated verbatim ESV echo while preserving locked `λαός` → `for I am with you, and no one shall strike at you to cause you harm, because a numerous people belongs to me in this city.’`.
- **18:17 (`dynamic`):** Polished overly colloquial `couldn’t have cared less` to dignified contemporary diction → `and Gallio cared nothing about any of it.`.

### Acts 19 (8 verses, 8 edits)
- **19:2 (`literary`):** Eliminated verbatim ESV echo & sharpened `εἰ Πνεῦμα Ἅγιον ἔστιν` → `‘No, we have not even heard whether there is a Holy Spirit.’`.
- **19:6 (`literary`):** Captured imperfects `ἐλάλουν ... ἐπροφήτευον` & distanced ESV → `and they began speaking in tongues and prophesying.`.
- **19:15 (`literary`):** Eliminated verbatim ESV echo & distinguished `γινώσκω` vs. `ἐπίσταμαι` → `‘Jesus I know, and I am acquainted with Paul—yet who are you?’`.
- **19:20 (`literary`):** Eliminated ESV echo & reflected fronted `κατὰ κράτος` + imperfects → `Thus the word of the Lord kept growing and prevailing with mighty force.`.
- **19:21 (`literary`):** Eliminated verbatim ESV echo while preserving locked `δεῖ` (`must`) → `‘Once I have been there, I must see Rome as well.’`.
- **19:23 (`literary`):** Eliminated verbatim ESV echo while preserving locked capitalized `the Way` → `About that time there arose no small turmoil concerning the Way.`.
- **19:32 (`dynamic`):** Enforced locked civic `ἐκκλησία` in ODV (`whole crowd` → `whole assembly`).
- **19:38 (`literary`):** Eliminated verbatim ESV echo (`the courts are open and there are proconsuls`) → `court sessions are being held and proconsuls are available; let them file charges against one another.`.

---

**Audit Verdict:** **PASSED — Ready for Canonical Integration & Export (`export_nt.py`).**
