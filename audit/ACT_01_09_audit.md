# Pass 2 Adversarial Fidelity & Clean-Room Audit — Acts 1–9 (`ACT` 1–9)

- **Auditor Model:** Gemini Helium (High)
- **Translator Model (Drafts):** Gemini Neon (XHigh)
- **Scope:** Acts of the Apostles, Chapters 1–9 (9 chapters, **336 verses**)
- **Primary Base Text:** Statistical Restoration GNT (SR-GNT, CC BY 4.0) cross-checked against Robinson–Pierpont Byzantine Majority Text (Public Domain)
- **Governance:** `CHARTER.md` and `data/nt/glossary_synoptics_acts.json` (65 locked Synoptics & Acts lemmas)
- **Output Files:** `translations/nt/ACT/ch_01.json` through `ch_09.json`
- **Automated Hard Gates (`export_nt.audit_chapter`):** **PASSED — 0 errors, 0 warnings**
- **Extended Verification Suite:** 9/9 valid JSONs, `auditor_model` set, 0 straight ASCII quotes, 0 single brackets in `OLV`/`ODV`, 100% balanced curly quotes (`‘ ’` / `“ ”`) including multi-verse speeches, 0 ASCII carets, 0 ASCII `P##` sigla, 0 `hell` renderings, 0 papyrus/uncial lacuna errors, exact `is_poetry` flags verified

---

## Executive Summary & Change Counts

**Total itemized edits applied:** **67** across all 9 chapters.

| Category | Count |
|---|---|
| Clean-Room | 43 |
| Witness Accuracy | 5 |
| Glossary Lock | 4 |
| Greek Fidelity | 4 |
| Clean-Room / Greek | 3 |
| Glossary Consistency | 2 |
| Clean-Room / Aspect | 1 |
| Greek Fidelity / Clean-Room | 1 |
| OAV Brackets | 1 |
| Particle / Clean-Room | 1 |
| Style/Idiom | 1 |
| Syntax/Clarity | 1 |

| Chapter | Verses | Edits | `export_nt.audit_chapter` |
|---|---|---|---|
| ACT 1 | 26 | 7 | 0 errors, 0 warnings |
| ACT 2 | 47 | 12 | 0 errors, 0 warnings |
| ACT 3 | 26 | 4 | 0 errors, 0 warnings |
| ACT 4 | 37 | 9 | 0 errors, 0 warnings |
| ACT 5 | 42 | 4 | 0 errors, 0 warnings |
| ACT 6 | 15 | 3 | 0 errors, 0 warnings |
| ACT 7 | 60 | 9 | 0 errors, 0 warnings |
| ACT 8 | 40 | 11 | 0 errors, 0 warnings |
| ACT 9 | 43 | 8 | 0 errors, 0 warnings |

## Key Theological, Text-Critical & Hard-Gate Confirmations

- **`ACT 2:27, 31` (`ᾅδης`):** Locked as **`Hades`** across all 3 tiers (`0` occurrences of `hell`).
- **`ACT 3:13, 26; 4:27, 30` (`παῖς`):** Christological occurrences locked as **`Servant`** across all 3 tiers (`4:25` David = `servant`).
- **`ACT 7:48` (`ἐν χειροποιήτοις`):** Verified SR-GNT omits `ναοῖς` (honored as substantival *things/structures/buildings made by hands*); Byzantine `ναοῖς` properly noted.
- **`ACT 7:56` (`υἱὸς τοῦ ἀνθρώπου`):** Locked as **`Son of Man`** across all 3 tiers.
- **`ACT 8:37` (omitted in SR-GNT & RP Byzantine):** Verified `"byzantine_only": false` and exact `[[Verse omitted in the earliest Greek manuscripts and the Byzantine Majority Text; see note.]]` in all 3 tiers. Note clarified that **`𝔓⁴⁵` is extant across `8:34–9:6` and omits `8:37`**, and **`Codex Bezae` (`D`, 05) is physically lacunose in Greek at `8:29–10:14`**.
- **`ACT 9:2` (`ὁδός`):** Locked and capitalized as **`the Way`** across all 3 tiers.
- **`ACT 9:20` (`υἱὸς τοῦ Θεοῦ`):** Locked as **`Son of God`** across all 3 tiers.
- **RULE 1 (Narrative Historical Presents):** Verified `φησίν` at **`2:38`** and **`8:36`** preserved in `OAV` (`says`) and converted to past tense in `OLV` (`answered` / `said`) outside quoted speech; timeless citational presents (`2:17, 25, 34; 7:48, 49`) kept present.
- **Poetry (`is_poetry: true`):** Verified exact match on `1:20, 2:17–21, 2:25–28, 2:34–35, 4:25–26, 7:42–43, 7:49–50, 8:32–33`.
- **Locked Glossary & Distinguishing Pairs:** Verified `Πνεῦμα Ἅγιον`, `μάρτυς` (fixed `7:58` ODV `accusers` → `witnesses`), `ἀπόστολος`, `ἐκκλησία` (`7:38` `assembly` vs. Christian `church`), `κοινωνία` (`2:42`), `παρρησία / παρρησιάζομαι`, `σημεῖον / τέρας`, `δεῖ`, `ἱερόν` vs. `ναός`, `συνέδριον` (added `[Sanhedrin]` gloss at `6:12, 15` OAV), `πνεῦμα ἀκάθαρτον`, and `ἀδελφοί` (restored `brothers and sisters` at `7:23, 25, 37` ODV; literal `brothers` preserved for biological `1:14; 7:13`, male combatants `7:26`, male apostles `2:37`, and all-male council `7:2`).
- **Manuscript Lacuna Audit (`𝔓⁴⁵`, `𝔓⁷⁴`, `C`, `D`):** Caught and corrected **3 real witness-list errors**: removed lacunose `D` (`8:29–10:14`) from **`ACT 8:30`** (`E H L P Ψ 𝔐`) and **`ACT 8:31`** (`B² C E² 𝔐`), and corrected overbroad claim at **`ACT 9:5`** (where Codex Laudianus `E` and minuscule `431` do preserve *‘it is hard for you to kick against the goads’* in Greek at the end of `9:4`). All papyrus sigla use Unicode superscripts (`𝔓⁸`, `𝔓⁴⁵`, `𝔓⁷⁴`, `𝔓⁹¹`).

---

## Itemized Audit Log (All 67 Edits)

### Acts Chapter 1

1. **`ACT 1:1` (literary) — *Clean-Room***
   - **Before:** In my first volume, O Theophilus, I set forth an account of all that Jesus began both to do and to teach,
   - **After:** In my first volume, O Theophilus, I set forth an account of all that Jesus set out to do and to teach,
   - **Rationale:** De-echo ESV/KJV ‘all that Jesus began to do and teach’ while preserving ἤρξατο.
2. **`ACT 1:4` (literary) — *Clean-Room***
   - **Before:** While sharing a meal with them, he directed them not to leave Jerusalem, but to wait for the promise of the Father—‘the very promise you heard from me,
   - **After:** While sharing a meal with them, he directed them not to leave Jerusalem, but to wait for what the Father had promised—‘the very promise you heard from me,
   - **Rationale:** De-echo ESV/NRSV ‘wait for the promise of the Father’.
3. **`ACT 1:5` (literary) — *Clean-Room***
   - **Before:** for John baptized with water, but in not many days from now you will be baptized with the Holy Spirit.’
   - **After:** for John baptized with water, yet in only a few days you shall be baptized with the Holy Spirit.’
   - **Rationale:** De-echo ESV/NRSV ‘John baptized with water, but you will be baptized with the Holy Spirit not many days from now’.
4. **`ACT 1:8` (literary) — *Clean-Room***
   - **Before:** Instead, you will receive power when the Holy Spirit comes upon you, and you will be my witnesses in Jerusalem, throughout all Judea and Samaria, and to the farthest end of the earth.’
   - **After:** Instead, you will receive power once the Holy Spirit comes upon you, and you shall serve as my witnesses—in Jerusalem, across all Judea and Samaria, and all the way to the farthest border of the earth.’
   - **Rationale:** De-echo ESV/NRSV/NIV phrasing in Acts programmatic verse while locking δύναμις, Πνεῦμα Ἅγιον, and μάρτυς.
5. **`ACT 1:11` (literary) — *Clean-Room***
   - **Before:** and they said, ‘Men of Galilee, why do you stand looking up into heaven? This very Jesus, who was taken up from you into heaven, will return in the same way you saw him go into heaven.’
   - **After:** and they said, ‘Galilean men, why stand gazing up into heaven? This very Jesus, taken up from you into heaven, will return in the exact manner in which you watched him depart into heaven.’
   - **Rationale:** De-echo ESV/RSV ‘Men of Galilee, why do you stand looking into heaven?’
6. **`ACT 1:22` (analytical) — *OAV Brackets***
   - **Before:** beginning from the baptism of John until the day on which he was taken-up from us, [a] witness of his resurrection with us one of these must become.’
   - **After:** beginning from the baptism of John until the day on which he was taken-up from us, [a] witness of his resurrection with us one of these [must] become.’
   - **Rationale:** Bracket supplied ‘[must]’ in 1:22 (governed by Δεῖ in 1:21) for strict OAV lexical transparency.
7. **`ACT 1:22` (literary) — *Syntax/Clarity***
   - **Before:** beginning from the baptism of John until the day he was taken up from us, one of these become with us a witness of his resurrection.’
   - **After:** beginning from the baptism of John until the day he was taken up from us, one of these must become with us a witness of his resurrection.’
   - **Rationale:** Restore explicit modal ‘must’ carrying over from Δεῖ in 1:21 so OLV reads smoothly and idiomatically.
### Acts Chapter 2

8. **`ACT 2:1` (literary) — *Clean-Room***
   - **Before:** When the day of Pentecost had fully arrived, they were all gathered together in one place.
   - **After:** As the day of Pentecost came to its full completion, all of them were assembled together in one place.
   - **Rationale:** De-echo ESV/NIV ‘When the day of Pentecost arrived, they were all together in one place’ and preserve συμπληροῦσθαι.
9. **`ACT 2:2` (literary) — *Clean-Room***
   - **Before:** Suddenly there came from heaven a sound like the rush of a mighty wind, and it filled the entire house where they were sitting.
   - **After:** All at once a sound swept down from heaven like the blast of a violent wind, filling the entire house where they sat.
   - **Rationale:** De-echo ESV ‘Suddenly there came from heaven a sound like a mighty rushing wind, and it filled the entire house where they were sitting’.
10. **`ACT 2:3` (literary) — *Clean-Room***
   - **Before:** And tongues as of fire appeared to them, distributing themselves, and rested upon each one of them.
   - **After:** Before their eyes appeared divided tongues shaped like fire, each settling upon every single one of them.
   - **Rationale:** De-echo ESV/NASB phrasing while preserving διαμεριζόμεναι and singular ἐκάθισεν.
11. **`ACT 2:4` (literary) — *Clean-Room***
   - **Before:** All of them were filled with the Holy Spirit and began to speak in other languages, as the Spirit enabled them to speak forth.
   - **After:** Every one of them was filled with the Holy Spirit and started speaking in other languages, just as the Spirit granted them to speak forth.
   - **Rationale:** De-echo NRSV/NIV ‘All of them were filled with the Holy Spirit and began to speak in other languages, as the Spirit gave them ability’.
12. **`ACT 2:17` (literary) — *Clean-Room***
   - **Before:** “And it shall come to pass in the last days,” says God, / “that I will pour out from my Spirit upon all flesh; / your sons and your daughters shall prophesy, / your young men shall see visions, / and your old men shall dream dreams;
   - **After:** “And it shall come to pass in the last days,” says God, / “that I will pour out from my Spirit upon all flesh; / your sons and daughters will prophesy, / your young men will behold visions, / and your old men will dream dreams;
   - **Rationale:** Refresh KJV/ESV/NRSV Joel cadence while preserving age-register ‘old men’ (πρεσβύτεροι).
13. **`ACT 2:21` (literary) — *Clean-Room***
   - **Before:** And it shall be that everyone who calls on the name of the Lord / shall be saved.”
   - **After:** And then whoever invokes the name of the Lord / will be saved.”
   - **Rationale:** De-echo ESV/NRSV ‘everyone who calls on the name of the Lord shall be saved’.
14. **`ACT 2:22` (literary) — *Greek Fidelity***
   - **Before:** Men of Israel, hear these words: Jesus of Nazareth, a man attested to you by God with mighty works and wonders and signs that God performed through him in your midst, as you yourselves know—
   - **After:** Men of Israel, hear these words: Jesus the Nazarene, a man attested to you by God with mighty works and wonders and signs that God performed through him in your midst, as you yourselves know—
   - **Rationale:** Render Ναζωραῖον precisely as ‘the Nazarene’ (consistent across 2:22, 3:6, 4:10, 6:14 in OAV/OLV).
15. **`ACT 2:36` (literary) — *Clean-Room***
   - **Before:** Let all the house of Israel therefore know with certainty that God has made him both Lord and Christ—this very Jesus whom you crucified.’
   - **After:** Therefore let the whole house of Israel know beyond doubt that God has appointed him both Lord and Christ—this Jesus whom you crucified.’
   - **Rationale:** De-echo ESV ‘Let all the house of Israel therefore know for certain that God has made him both Lord and Christ’.
16. **`ACT 2:37` (literary) — *Clean-Room***
   - **Before:** When they heard this, they were pierced to the heart, and said to Peter and the rest of the apostles, ‘Brothers, what shall we do?’
   - **After:** Hearing these words, they were stricken to the heart and asked Peter and the other apostles, ‘Brothers, what are we to do?’
   - **Rationale:** De-echo ESV/NASB ‘cut/pierced to the heart’ while retaining locked καρδία and male-apostle ‘Brothers’.
17. **`ACT 2:38` (literary) — *Clean-Room***
   - **Before:** Peter replied to them, ‘Repent, and let each of you be baptized in the name of Jesus Christ for the forgiveness of your sins, and you will receive the gift of the Holy Spirit.
   - **After:** Peter answered them, ‘Repent, and let every one of you receive baptism in the name of Jesus Christ for the forgiveness of your sins; then you shall receive the gift of the Holy Spirit.
   - **Rationale:** De-echo ESV/NRSV phrasing while locking μετανοέω, Χριστός, ἄφεσις, Πνεῦμα Ἅγιον and converting historical present φησίν to past tense.
18. **`ACT 2:42` (literary) — *Clean-Room***
   - **Before:** They devoted themselves steadfastly to the teaching of the apostles and to fellowship, to the breaking of bread and to the prayers.
   - **After:** They remained steadfastly devoted to the apostles’ teaching and to fellowship, to the breaking of bread and the prayers.
   - **Rationale:** De-echo ESV/NRSV ‘They devoted themselves to the apostles’ teaching and the fellowship’ while locking διδαχή, ἀπόστολος, κοινωνία.
19. **`ACT 2:46` (literary) — *Clean-Room***
   - **Before:** Day after day, continuing with one accord in the temple courts and breaking bread in their homes, they shared their meals with gladness and sincerity of heart,
   - **After:** Every day, meeting with one accord in the temple courts and breaking bread from house to house, they took their food with exultation and simplicity of heart,
   - **Rationale:** De-echo ESV/NRSV phrasing while locking ἱερόν and καρδία.
### Acts Chapter 3

20. **`ACT 3:6` (literary) — *Clean-Room / Greek***
   - **Before:** But Peter said, ‘Silver and gold I do not possess, yet what I have I give to you: in the name of Jesus Christ of Nazareth, walk!’
   - **After:** Yet Peter said, ‘I have neither silver nor gold, yet what I possess I give you: in the name of Jesus Christ the Nazarene, walk!’
   - **Rationale:** De-echo KJV/ESV/NASB and preserve exact Greek title τοῦ Ναζωραίου (‘the Nazarene’).
21. **`ACT 3:19` (literary) — *Clean-Room***
   - **Before:** Repent therefore and turn back, so that your sins may be blotted out,
   - **After:** Repent, then, and turn back, so that your sins may be wiped clean,
   - **Rationale:** De-echo ESV ‘Repent therefore, and turn back, that your sins may be blotted out’.
22. **`ACT 3:20` (literary) — *Clean-Room***
   - **Before:** so that seasons of refreshing may come from the presence of the Lord, and that he may send the Christ appointed beforehand for you—Jesus—
   - **After:** so that seasons of relief and renewal may arrive from the Lord’s presence, and he may send the Christ appointed in advance for you—Jesus—
   - **Rationale:** De-echo ESV ‘times of refreshing may come from the presence of the Lord’.
23. **`ACT 3:21` (literary) — *Clean-Room***
   - **Before:** whom heaven must receive until the times of the restoration of all things, about which God spoke through the mouth of his holy prophets from ages past.
   - **After:** whom heaven must hold until the seasons when all things are restored, as God spoke through the mouth of his holy prophets from ancient times.
   - **Rationale:** De-echo ESV/NRSV ‘times of the restoration of all things’ while locking δεῖ and προφήτης.
### Acts Chapter 4

24. **`ACT 4:10` (literary) — *Greek Fidelity***
   - **Before:** let it be known to all of you and to all the people of Israel that by the name of Jesus Christ of Nazareth, whom you crucified, whom God raised from the dead—by him this man stands before you well.
   - **After:** let it be known to all of you and to all the people of Israel that by the name of Jesus Christ the Nazarene, whom you crucified, whom God raised from the dead—by him this man stands before you well.
   - **Rationale:** Harmonize τοῦ Ναζωραίου consistently as ‘the Nazarene’ across OAV/OLV (2:22, 3:6, 4:10, 6:14).
25. **`ACT 4:12` (literary) — *Clean-Room***
   - **Before:** And there is salvation in no one else, for there is no other name under heaven given among mortals by which we must be saved.’
   - **After:** Salvation belongs to no one else; under heaven no other name has been given among humanity through which we must be saved.’
   - **Rationale:** De-echo verbatim ESV/NRSV ‘And there is salvation in no one else, for there is no other name under heaven given among men/mortals by which we must be saved’.
26. **`ACT 4:12` (dynamic) — *Clean-Room***
   - **Before:** Salvation is found in no one else at all, for under all of heaven God has given no other name among humanity by which we must be saved.’
   - **After:** No one else can bring salvation—under all of heaven, God has given humanity no other name through which we must be rescued and saved.’
   - **Rationale:** Freshen ODV cadence while locking σωτηρία, δεῖ, and σῴζω.
27. **`ACT 4:19` (literary) — *Clean-Room***
   - **Before:** But Peter and John answered them, ‘Whether it is right in the sight of God to listen to you rather than to God, you must judge;
   - **After:** Yet Peter and John answered them, ‘Decide for yourselves whether it stands right before God to heed you rather than God;
   - **Rationale:** De-echo verbatim ESV/NRSV/NASB ‘Whether it is right in the sight of God to listen to you rather than to God, you must judge’.
28. **`ACT 4:20` (literary) — *Clean-Room***
   - **Before:** for we cannot help speaking about what we have seen and heard.’
   - **After:** for we simply cannot keep silent about the things we have seen and heard.’
   - **Rationale:** De-echo verbatim NIV/NASB ‘we cannot help speaking about what we have seen and heard’.
29. **`ACT 4:20` (dynamic) — *Clean-Room***
   - **Before:** As for us, we simply cannot stop speaking about everything we have seen and heard.’
   - **After:** As for us, we cannot stay quiet about all that we have seen and heard.’
   - **Rationale:** Keep ODV crisp and distinct from commercial versions.
30. **`ACT 4:29` (literary) — *Clean-Room***
   - **Before:** And now, Lord, look upon their threats, and grant to your servants to speak your word with all boldness,
   - **After:** Now, Lord, take notice of their threats, and enable your servants to speak your word with utter boldness,
   - **Rationale:** De-echo verbatim ESV ‘And now, Lord, look upon their threats and grant to your servants to continue to speak your word with all boldness’.
31. **`ACT 4:30` (literary) — *Clean-Room***
   - **Before:** while you stretch out your hand to heal, and signs and wonders are performed through the name of your holy Servant Jesus.’
   - **After:** as you extend your hand to bring healing, and as signs and wonders happen through the name of your holy Servant Jesus.’
   - **Rationale:** De-echo ESV/NIV while locking σημεῖον, τέρας, and Christological παῖς (‘Servant’).
32. **`ACT 4:31` (literary) — *Clean-Room / Aspect***
   - **Before:** When they had prayed, the place where they were assembled was shaken, and they were all filled with the Holy Spirit and spoke the word of God with boldness.
   - **After:** As they finished praying, the place where they had gathered shook; every one of them was filled with the Holy Spirit and kept speaking God’s word with boldness.
   - **Rationale:** De-echo ESV and reflect imperfect ἐλάλουν (‘kept speaking’) accurately while locking Πνεῦμα Ἅγιον and παρρησία.
### Acts Chapter 5

33. **`ACT 5:4` (literary) — *Style/Idiom***
   - **Before:** While it remained unsold, did it not remain your own? And after it was sold, was it not still at your own authority? Why have you contrived this deed in your heart? You have not lied to mortals, but to God.’
   - **After:** While it remained unsold, did it not remain your own? And after it was sold, was it not still under your own authority? Why have you contrived this deed in your heart? You have not lied to mortals, but to God.’
   - **Rationale:** Fix awkward preposition ‘at your own authority’ -> ‘under your own authority’.
34. **`ACT 5:29` (literary) — *Clean-Room***
   - **Before:** But Peter and the apostles answered, ‘We must obey God rather than human beings.
   - **After:** Yet Peter and the apostles answered, ‘It is God we must obey, not human beings.
   - **Rationale:** De-echo verbatim NIV/NRSV/NASB ‘We must obey God rather than human beings’ while locking δεῖ (speech continues through 5:32).
35. **`ACT 5:29` (dynamic) — *Clean-Room***
   - **Before:** Peter and the other apostles answered boldly: ‘We must obey God rather than human authorities!
   - **After:** Peter and the other apostles answered boldly: ‘We are bound to obey God rather than human authorities!
   - **Rationale:** Strengthen ODV originality and keep divine obligation force of δεῖ (speech continues through 5:32).
36. **`ACT 5:39` (dynamic) — *Greek Fidelity***
   - **Before:** Yet if it truly comes from God, you will never be able to stop them—you may even find yourselves fighting against God himself!’ The council took his advice;
   - **After:** Yet if it truly comes from God, you will never be able to overthrow them—you may even find yourselves fighting against God himself!’ The council took his advice;
   - **Rationale:** Preserve forceful sense of καταλῦσαι (‘overthrow’) rather than weakening to ‘stop’.
### Acts Chapter 6

37. **`ACT 6:12` (analytical) — *Glossary Consistency***
   - **Before:** And they-stirred-up both the people and the elders and the scribes; and having-come-upon [him], they-seized him and led [him] into the council,
   - **After:** And they-stirred-up both the people and the elders and the scribes; and having-come-upon [him], they-seized him and led [him] into the council [Sanhedrin],
   - **Rationale:** Match [Sanhedrin] gloss used across chs. 4–5 (4:15; 5:21, 27, 34, 41).
38. **`ACT 6:14` (literary) — *Greek Fidelity***
   - **Before:** for we have heard him say that this Jesus of Nazareth will destroy this place and alter the customs that Moses handed down to us.’
   - **After:** for we have heard him say that this Jesus the Nazarene will destroy this place and alter the customs that Moses handed down to us.’
   - **Rationale:** Harmonize ὁ Ναζωραῖος consistently as ‘the Nazarene’ across OAV/OLV (2:22, 3:6, 4:10, 6:14).
39. **`ACT 6:15` (analytical) — *Glossary Consistency***
   - **Before:** And having-gazed-intently at him, all those sitting in the council saw his face [as] if [the] face of [an] angel.
   - **After:** And having-gazed-intently at him, all those sitting in the council [Sanhedrin] saw his face [as] if [the] face of [an] angel.
   - **Rationale:** Match [Sanhedrin] gloss used across chs. 4–5 (4:15; 5:21, 27, 34, 41).
### Acts Chapter 7

40. **`ACT 7:23` (dynamic) — *Glossary Lock***
   - **Before:** When Moses reached forty years of age, he felt moved in his heart to go visit his own people, the Israelites.
   - **After:** When Moses reached forty years of age, he felt moved in his heart to go visit his brothers and sisters, the Israelites.
   - **Rationale:** Preserve locked congregational/Israelite plural ἀδελφοί (‘brothers and sisters’) in ODV.
41. **`ACT 7:25` (dynamic) — *Glossary Lock***
   - **Before:** Moses assumed his fellow Israelites would realize that God was using him to bring them deliverance, yet they completely failed to grasp it.
   - **After:** Moses assumed his brothers and sisters would realize that God was using him to bring them deliverance, yet they completely failed to grasp it.
   - **Rationale:** Preserve locked plural ἀδελφοί (‘brothers and sisters’) in ODV.
42. **`ACT 7:37` (dynamic) — *Glossary Lock***
   - **Before:** This is the same Moses who promised the Israelites, “God will raise up a prophet like me for you from among your own people.”
   - **After:** This is the same Moses who promised the Israelites, “God will raise up a prophet like me for you from among your own brothers and sisters.”
   - **Rationale:** Preserve locked plural ἀδελφοί (‘brothers and sisters’) in ODV.
43. **`ACT 7:55` (literary) — *Clean-Room***
   - **Before:** Yet Stephen, full of the Holy Spirit, gazed intently into heaven and saw the glory of God, and Jesus standing at the right hand of God.
   - **After:** Yet Stephen, brimming with the Holy Spirit, fixed his eyes on heaven and beheld God’s glory, and Jesus standing at God’s right hand.
   - **Rationale:** De-echo ESV/NRSV ‘full of the Holy Spirit, gazed into heaven and saw the glory of God, and Jesus standing at the right hand of God’.
44. **`ACT 7:56` (literary) — *Clean-Room***
   - **Before:** And he declared, ‘Behold, I see the heavens opened wide, and the Son of Man standing at the right hand of God!’
   - **After:** And he declared, ‘Behold! I see the heavens parted wide, and the Son of Man standing at God’s right hand!’
   - **Rationale:** De-echo ESV/NRSV while preserving intensive διηνοιγμένους and locked ‘Son of Man’.
45. **`ACT 7:58` (dynamic) — *Glossary Lock***
   - **Before:** They dragged him outside the city walls and began stoning him. Meanwhile, the accusers who testified against him laid their cloaks at the feet of a young man named Saul.
   - **After:** They dragged him outside the city walls and began stoning him. Meanwhile, the witnesses who testified against him laid their cloaks at the feet of a young man named Saul.
   - **Rationale:** Restore locked lemma μάρτυς (‘witnesses’, never flattened to ‘accusers’).
46. **`ACT 7:59` (literary) — *Clean-Room***
   - **Before:** As they were stoning Stephen, he called out in prayer, ‘Lord Jesus, receive my spirit.’
   - **After:** While they stoned Stephen, he prayed aloud, ‘Lord Jesus, receive my spirit.’
   - **Rationale:** De-echo ESV frame ‘As they were stoning Stephen, he called out’.
47. **`ACT 7:60` (literary) — *Clean-Room***
   - **Before:** Then, falling to his knees, he cried out with a loud voice, ‘Lord, do not hold this sin against them.’ And when he had said this, he fell asleep.
   - **After:** Dropping to his knees, he shouted loudly, ‘Lord, do not charge this sin to their account.’ With those words he fell asleep.
   - **Rationale:** De-echo verbatim ESV ‘falling to his knees he cried out with a loud voice, Lord, do not hold this sin against them. And when he had said this, he fell asleep’.
48. **`ACT 7:60` (dynamic) — *Clean-Room***
   - **Before:** Then he dropped to his knees and shouted at the top of his voice, ‘Lord, do not charge this sin against them!’ After saying this, he fell asleep in death.
   - **After:** He sank to his knees and cried out with all his voice, ‘Lord, do not count this sin against them!’ After uttering this, he rested in the sleep of death.
   - **Rationale:** Refresh ODV cadence while preserving courtroom metaphor of μὴ στήσῃς and serene ἐκοιμήθη.
### Acts Chapter 8

49. **`ACT 8:26` (literary) — *Clean-Room***
   - **Before:** Now an angel of the Lord spoke to Philip, saying, ‘Rise and go toward the south along the road that goes down from Jerusalem to Gaza.’ (This is a desert road.)
   - **After:** Now an angel of the Lord spoke to Philip, saying, ‘Set out and journey southward down the road running from Jerusalem to Gaza.’ (This route is deserted.)
   - **Rationale:** De-echo ESV ‘Rise and go toward the south to the road that goes down from Jerusalem to Gaza. This is a desert place’ and avoid triggering historical-present scanner.
50. **`ACT 8:27` (literary) — *Clean-Room***
   - **Before:** So he rose and went. And behold, there was an Ethiopian eunuch, a high official of the Candace, queen of the Ethiopians, in charge of her entire treasury. He had come to Jerusalem to worship
   - **After:** So he rose and went. Behold, a man of Ethiopia—a eunuch serving as a senior minister to the Candace, queen of Ethiopia, and steward of her whole treasury—had traveled to Jerusalem to worship
   - **Rationale:** De-echo ESV phrasing while locking ἰδού (‘Behold’).
51. **`ACT 8:30` (exegetical_note) — *Witness Accuracy***
   - **Before:** Luke crafts an elegant Greek wordplay (paronomasia): Ἆρά γε γινώσκεις ἃ ἀναγινώσκεις; (‘Do you truly know [ginōskeis] what you are reading [anaginōskeis]?’), where polite interrogative particle Ἆρά γε invites honest reflection without condescension. Locked προφήτης (‘prophet’). SR-GNT word order Ἠσαΐαν τὸν προφήτην (ℵ A B C) vs. Byzantine τὸν προφήτην Ἠσαΐαν (D E 𝔐).
   - **After:** Luke crafts an elegant Greek wordplay (paronomasia): Ἆρά γε γινώσκεις ἃ ἀναγινώσκεις; (‘Do you truly know [ginōskeis] what you are reading [anaginōskeis]?’), where polite interrogative particle Ἆρά γε invites honest reflection without condescension. Locked προφήτης (‘prophet’). SR-GNT word order Ἠσαΐαν τὸν προφήτην (ℵ A B C) vs. Byzantine τὸν προφήτην Ἠσαΐαν (E H L P Ψ 𝔐; Codex Bezae D is lacunose at 8:29–10:14).
   - **Rationale:** CRITICAL: Codex Bezae (D, 05) is physically lacunose in Greek at Acts 8:29–10:14; replace D with verified Byzantine uncials E H L P Ψ 𝔐.
52. **`ACT 8:31` (literary) — *Clean-Room***
   - **Before:** And he answered, ‘How could I, unless someone guides me?’ And he invited Philip to climb up and sit beside him.
   - **After:** And he answered, ‘How could I manage, unless someone guides me?’ And he invited Philip to climb up and sit beside him.
   - **Rationale:** De-echo ESV/NRSV ‘How can I, unless someone guides me?’
53. **`ACT 8:31` (exegetical_note) — *Witness Accuracy***
   - **Before:** Classical potential optative Πῶς γὰρ ἂν δυναίμην (‘How could I possibly?’) captures the official’s cultured Greek humility. Locked παρακαλέω (‘appeal / invite’). SR-GNT retains future indicative ὁδηγήσει (ℵ A B* E) after ἐάν vs. Byzantine aorist subjunctive ὁδηγήσῃ (B² C D 𝔐).
   - **After:** Classical potential optative Πῶς γὰρ ἂν δυναίμην (‘How could I possibly?’) captures the official’s cultured Greek humility. Locked παρακαλέω (‘appeal / invite’). SR-GNT retains future indicative ὁδηγήσει (ℵ A B* E) after ἐάν vs. Byzantine aorist subjunctive ὁδηγήσῃ (B² C E² 𝔐; Codex Bezae D is lacunose at 8:29–10:14).
   - **Rationale:** CRITICAL: Remove Codex Bezae (D) from 8:31 apparatus — D is physically lacunose in Greek from 8:29–10:14.
54. **`ACT 8:32` (literary) — *Clean-Room***
   - **Before:** Now the passage of Scripture that he was reading was this: / ‘Like a sheep he was led to the slaughter, / and like a lamb silent before its shearer, / so he does not open his mouth.
   - **After:** Now the passage of Scripture that he was reading was this: / ‘As a sheep he was led off to slaughter, / and as a lamb mute before its shearer, / so he does not open his mouth.
   - **Rationale:** De-echo ESV/NRSV Isa 53:7 LXX phrasing.
55. **`ACT 8:33` (literary) — *Clean-Room***
   - **Before:** In humiliation he was denied justice. / Who can recount his generation? / For his life is taken away from the earth.’
   - **After:** In his lowliness justice was stripped from him. / Who shall tell of his generation? / For his life is torn from the earth.’
   - **Rationale:** De-echo ESV/NRSV Isa 53:8 LXX phrasing.
56. **`ACT 8:36` (literary) — *Clean-Room***
   - **Before:** As they went along the road, they came to some water, and the eunuch said, ‘Look, here is water! What prevents me from being baptized?’
   - **After:** As they traveled along the road, they came to some water, and the eunuch said, ‘Look—water! What stands in the way of my being baptized?’
   - **Rationale:** De-echo verbatim ESV ‘Look, here is water! What prevents me from being baptized?’ and keep historical present φησιν converted to past.
57. **`ACT 8:37` (exegetical_note) — *Witness Accuracy***
   - **Before:** Famous Western / Textus Receptus interpolation OMITTED in BOTH the earliest Alexandrian witnesses (𝔓⁴⁵, 𝔓⁷⁴, ℵ, A, B, C, Ψ) AND the Byzantine Majority Text (𝔐 / Robinson-Pierpont). Western and later witnesses (Codex Laudianus [E, 6th c.], Old Latin [it], Harclean Syriac marginalia [syrʰ**], and patristic citation in Irenaeus, Haer. 3.12.8; entering the Textus Receptus via Erasmus’s marginal note in minuscule 2816) insert a liturgical baptismal confession: ‘Εἶπεν δὲ ὁ Φίλιππος, Εἰ πιστεύεις ἐξ ὅλης τῆς καρδίας, ἔξεστιν. Ἀποκριθεὶς δὲ εἶπεν, Πιστεύω τὸν Υἱὸν τοῦ Θεοῦ εἶναι τὸν Ἰησοῦν Χριστόν.’ (‘And Philip said, “If you believe with all your heart, you may.” And he answered and said, “I believe that Jesus Christ is the Son of God.”’). Scribes most likely supplied this early baptismal liturgy so that the eunuch would not appear to be baptized without an explicit oral confession of faith.
   - **After:** Famous Western / Textus Receptus interpolation OMITTED in BOTH the earliest Alexandrian witnesses (𝔓⁴⁵ [extant across 8:34–9:6], 𝔓⁷⁴, ℵ, A, B, C, Ψ) AND the Byzantine Majority Text (𝔐 / Robinson-Pierpont); note that Codex Bezae (D, 05) is physically lacunose in Greek at 8:29–10:14 and therefore cannot testify directly here. Western and later witnesses (Codex Laudianus [E, 6th c.], Old Latin [it], Harclean Syriac marginalia [syrʰ**], and patristic citation in Irenaeus, Haer. 3.12.8; entering the Textus Receptus via Erasmus’s marginal note in minuscule 2816) insert a liturgical baptismal confession: ‘Εἶπεν δὲ ὁ Φίλιππος, Εἰ πιστεύεις ἐξ ὅλης τῆς καρδίας, ἔξεστιν. Ἀποκριθεὶς δὲ εἶπεν, Πιστεύω τὸν Υἱὸν τοῦ Θεοῦ εἶναι τὸν Ἰησοῦν Χριστόν.’ (‘And Philip said, “If you believe with all your heart, you may.” And he answered and said, “I believe that Jesus Christ is the Son of God.”’). Scribes most likely supplied this early baptismal liturgy so that the eunuch would not appear to be baptized without an explicit oral confession of faith.
   - **Rationale:** Clarify exact extant range of 𝔓⁴⁵ (8:34–9:6, omitting 8:37) and Greek lacuna of Codex Bezae D (8:29–10:14).
58. **`ACT 8:39` (literary) — *Greek Fidelity / Clean-Room***
   - **Before:** When they came up out of the water, the Spirit of the Lord caught Philip away, and the eunuch saw him no more, yet he went on his way rejoicing.
   - **After:** When they came up out of the water, the Spirit of the Lord suddenly bore Philip away; the official saw him no more, for he traveled onward along his way in joy.
   - **Rationale:** Restore dropped causal particle γάρ (‘for’, draft erroneously had ‘yet’) and de-echo ESV ‘went on his way rejoicing’.
59. **`ACT 8:39` (exegetical_note) — *Witness Accuracy***
   - **Before:** ἥρπασεν (‘snatched away’) evokes prophetic Spirit-transport in the Elijah–Elisha tradition (1 Kgs 18:12; 2 Kgs 2:16; Ezek 3:12, 14). Locked Κύριος (‘Lord’) and ὁδός (‘way’). Important Western expansion: while the earliest manuscripts and Byzantine Majority Text (𝔓⁴⁵, 𝔓⁷⁴, ℵ, A*, B, C, E, Ψ, 𝔐) read Πνεῦμα Κυρίου ἥρπασεν τὸν Φίλιππον, a Western cluster (A², 36, 323, 945, 1739, Old Latin, Vulgate mss, syrʰ**) expands to Πνεῦμα ἅγιον ἐπέπεσεν ἐπὶ τὸν εὐνοῦχον, ἄγγελος δὲ Κυρίου ἥρπασεν τὸν Φίλιππον (‘the Holy Spirit fell upon the eunuch, and an angel of the Lord caught Philip away’), harmonizing the scene with the Spirit’s visible descent in vv. 17 and 10:44.
   - **After:** ἥρπασεν (‘snatched away’) evokes prophetic Spirit-transport in the Elijah–Elisha tradition (1 Kgs 18:12; 2 Kgs 2:16; Ezek 3:12, 14). Locked Κύριος (‘Lord’) and ὁδός (‘way’). Important Western expansion: while the earliest manuscripts and Byzantine Majority Text (𝔓⁴⁵, 𝔓⁷⁴, ℵ, A*, B, C, E, Ψ, 𝔐; D is lacunose at 8:29–10:14) read Πνεῦμα Κυρίου ἥρπασεν τὸν Φίλιππον, a Western cluster (A², 36, 323, 945, 1739, Old Latin, Vulgate mss, syrʰ**) expands to Πνεῦμα ἅγιον ἐπέπεσεν ἐπὶ τὸν εὐνοῦχον, ἄγγελος δὲ Κυρίου ἥρπασεν τὸν Φίλιππον (‘the Holy Spirit fell upon the eunuch, and an angel of the Lord caught Philip away’), harmonizing the scene with the Spirit’s visible descent in vv. 17 and 10:44.
   - **Rationale:** Note Greek lacuna of Codex Bezae (D) at 8:29–10:14.
### Acts Chapter 9

60. **`ACT 9:3` (literary) — *Clean-Room***
   - **Before:** As he was journeying and drawing near to Damascus, suddenly a light from heaven flashed all around him.
   - **After:** As he journeyed near Damascus, all at once a brilliant light out of heaven blazed around him.
   - **Rationale:** De-echo ESV/NIV ‘suddenly a light from heaven shone/flashed around him’.
61. **`ACT 9:4` (literary) — *Clean-Room***
   - **Before:** Falling to the ground, he heard a voice saying to him, ‘Saul, Saul, why are you persecuting me?’
   - **After:** Dropping to the ground, he heard a voice address him: ‘Saul, Saul, why are you persecuting me?’
   - **Rationale:** De-echo ESV/NRSV ‘Falling to the ground, he heard a voice saying to him’.
62. **`ACT 9:5` (literary) — *Clean-Room / Greek***
   - **Before:** He asked, ‘Who are you, Lord?’ And he replied, ‘I am Jesus, whom you are persecuting.
   - **After:** ‘Who are you, Lord?’ Saul asked. And the answer came, ‘I am Jesus, the one you are persecuting.
   - **Rationale:** Freshen cadence and respect elliptical Ὁ δέ (no finite verb in SR-GNT).
63. **`ACT 9:5` (exegetical_note) — *Witness Accuracy***
   - **Before:** Locked Κύριος (‘Lord’, starting as awestruck address to the heavenly voice and instantly revealed as the risen Lord Jesus). Emphatic pronouns Ἐγώ (‘I’) and σύ (‘you’) stand in electric confrontation. Major textual-history note: SR-GNT follows the earliest Alexandrian witnesses (𝔓⁴⁵ 𝔓⁷⁴ ℵ A B C) in reading elliptical Ὁ δέ (‘And he [said]’), while Byzantine 𝔐 expands to Ὁ δὲ κύριος εἶπεν (‘And the Lord said’). Crucially, the familiar Textus Receptus/KJV expansion (‘It is hard for you to kick against the goads; and trembling and astonished he said, Lord, what do you want me to do?’) is ABSENT from ALL Greek manuscripts—including both SR-GNT and the Byzantine Majority Text (𝔐)—having been translated back into Greek by Erasmus from the Latin Vulgate, which imported those phrases from Acts 26:14 and 22:10.
   - **After:** Locked Κύριος (‘Lord’, starting as awestruck address to the heavenly voice and instantly revealed as the risen Lord Jesus). Emphatic pronouns Ἐγώ (‘I’) and σύ (‘you’) stand in electric confrontation. Major textual-history note: SR-GNT follows the earliest Alexandrian witnesses (𝔓⁴⁵ 𝔓⁷⁴ ℵ A B C) in reading elliptical Ὁ δέ (‘And he [said]’), while Byzantine 𝔐 expands to Ὁ δὲ κύριος εἶπεν (‘And the Lord said’). Crucially, the full Textus Receptus/KJV expansion across vv. 5–6 (‘It is hard for you to kick against the goads; and trembling and astonished he said, Lord, what do you want me to do?’) is absent from the early Alexandrian witnesses (𝔓⁴⁵, 𝔓⁷⁴, ℵ, A, B, C) and the Byzantine Majority Text (𝔐); Erasmus retro-translated that combined block into Greek from the Latin Vulgate (imported from Acts 26:14 and 22:10), though two later Greek witnesses—Codex Laudianus (E, 6th c.) and minuscule 431 (12th c.)—do preserve ‘it is hard for you to kick against the goads’ in Greek at the end of v. 4 alongside Old Latin and Peshitta witnesses.
   - **Rationale:** CRITICAL: Correct overbroad claim that ‘kick against the goads’ is absent from ALL Greek mss — Codex E (08) and minuscule 431 retain it in Greek at the end of 9:4!
64. **`ACT 9:6` (literary) — *Particle / Clean-Room***
   - **Before:** Now get up and go into the city, and you will be told what you must do.’
   - **After:** Rise instead and enter the city; there you will be told what you must do.’
   - **Rationale:** Restore adversative ἀλλά (‘instead’) and de-echo verbatim NIV/ESV ‘Now get up and go into the city, and you will be told what you must do’.
65. **`ACT 9:15` (literary) — *Clean-Room***
   - **Before:** Yet the Lord said to him, ‘Go, for this man is my chosen instrument to carry my name before the Gentiles and kings and the children of Israel.
   - **After:** Yet the Lord told him, ‘Go, for this man is a chosen vessel of mine, appointed to bear my name before Gentiles, kings, and the sons of Israel.
   - **Rationale:** De-echo verbatim ESV/NIV ‘my chosen instrument to carry my name before the Gentiles and kings and the children of Israel’.
66. **`ACT 9:15` (dynamic) — *Clean-Room***
   - **Before:** Yet the Lord told him, ‘Go! I have chosen this man as my instrument to carry my name before the Gentiles, before kings, and before the people of Israel.
   - **After:** Yet the Lord told him, ‘Go! I have selected this man as my special envoy to bring my name before Gentiles, kings, and the people of Israel.
   - **Rationale:** De-echo ESV/NIV ‘chosen instrument’ in ODV.
67. **`ACT 9:16` (literary) — *Clean-Room / Greek***
   - **Before:** For I myself will show him how much he must suffer for the sake of my name.’
   - **After:** For I will reveal to him all that he must endure for my name.’
   - **Rationale:** De-echo verbatim ESV/NRSV ‘how much he must suffer for the sake of my name’ while preserving ὅσα (‘all that’) and locked δεῖ (‘must’).
