# Pass 2 Adversarial Fidelity & Clean-Room Audit Log — Gospel of Matthew 1–10 (`MAT` 1–10)

- **Scope:** Gospel of Matthew, Chapters 1–10 (`315` verses, `10` chapters)
- **Source Base:** SR-GNT (`data/nt/MAT/ch_01.json`–`ch_10.json`) cross-checked against Robinson–Pierpont Byzantine Majority Text (`BYZ`)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Model:** `Gemini Helium (High)`
- **Finalized Canonical Files:** `translations/nt/MAT/ch_01.json` through `ch_10.json`
- **Locked Glossary:** `data/nt/glossary_synoptics_acts.json` (65 lemmas checked across OAV, OLV, ODV)
- **Automated Gate Result:** `export_nt.audit_chapter` = **0 errors, 0 warnings** across all 10 chapters

## Executive Summary of Audit Verification

| Check | Status | Details |
|---|---|---|
| Verse count & pericope coverage | PASS | `315 / 315` verses matched (`25, 23, 17, 25, 48, 34, 29, 34, 38, 42`); all pericopes contiguous |
| Text-critical cruxes | PASS | `1:18` (`Ἰησοῦ Χριστοῦ`), `1:25` (no `πρωτότοκον`), `3:11` (`καὶ πυρί`), `5:22` (no `εἰκῇ`), `5:44` (shorter command), `6:1` (`δικαιοσύνην` vs. BYZ `ἐλεημοσύνην`), `6:12` (aorist `ἀφήκαμεν`), `6:13` (omits Byzantine doxology w/ *Didache* 8:2 note), `8:28` (`Γαδαρηνῶν`), `9:13` (omits `εἰς μετάνοιαν`), `10:3` (`Θαδδαῖος`), `10:8` (`νεκροὺς ἐγείρετε`) |
| Witness lacunae & notation | PASS | Verified `A` lacunose (`1:1–25:6`), `D` lacunose (`1:1–19`, `6:20–9:2`), `C` lacunose (`1:1–2`, `5:15–7:5`); fixed `4:10` (`Z` moved to longer reading; unverified `P` removed); clarified `8:28` (`A` lacuna & `ℵ²`). All papyri in Unicode superscripts (`𝔓¹`, `𝔓¹⁹`, `𝔓⁶⁷`, `𝔓⁷⁰`, `𝔓⁸⁶`, `𝔓¹⁰¹`, `𝔓¹⁰²`, `𝔓¹¹⁰`); zero carets or stray markdown italics |
| `γέεννα` = `Gehenna` | PASS | All 4 occurrences (`5:22, 29, 30; 10:28`) locked as `Gehenna` across OAV/OLV/ODV; **0** hits of `hell` in any translation tier |
| Rule 1 (Historical Presents) | PASS | All narrative historical presents (`2:13, 19; 3:1, 13, 15; 4:5, 6, 8, 10, 11, 19; 8:4, 7, 20, 22, 26; 9:6, 9, 14, 28, 37`, etc.) preserved in OAV and rendered past tense in OLV outside quoted speech |
| Locked Synoptic Glossary | PASS | `βασιλεία τῶν οὐρανῶν` kept strictly distinct from `βασιλεία τοῦ Θεοῦ`; `πληρόω`, `δικαιοσύνη`, `ἔλεος`, `ἱερόν` (`4:5`), `ὑποκριτής`, `τελώνης`, `ἁμαρτωλός`, `ἀμήν`, `μακάριος`, `σπλαγχνίζομαι`, `ἀδελφοί`, `ἀφίημι` (`6:12` tightened to `forgive`) verified across all 3 tiers |
| Poetry lineation (`is_poetry: true`) | PASS | `26` poetic verses verified: `1:23; 2:6, 15, 18; 3:3; 4:6, 15–16; 5:3–12` (Beatitudes); `6:9–13` (Lord’s Prayer); `8:17; 10:35–36` |
| Hard typography & length gates | PASS | `0` straight ASCII quotes; `0` single `[...]` in OLV/ODV; `100%` balanced curly quotes (`‘ ’` / `“ ”`) across all 10 chapters × 3 tiers; ratio range **`0.76x–2.60x`** (within `0.65x–2.85x`) |

## Itemized Changes Applied (41 targeted edits)

### 1. `MAT 1:23` — `literary`
- **Reason:** Clean-room freshness: break ESV cadence ('shall conceive and bear a son, and they shall call his name').
- **Before:** ‘Behold, the virgin shall conceive and bear a son, / and they shall name him Emmanuel’— / which translated means, ‘God with us.’
- **After:** ‘Behold, the virgin will conceive and give birth to a son, / and they will name him Emmanuel’— / which translated means, ‘God with us.’

### 2. `MAT 2:6` — `literary`
- **Reason:** Clean-room freshness: eliminate near-verbatim ESV/NRSV/NASB/NIV echo in Mic 5:2 / 2 Sam 5:2 citation while preserving locked λαός ('people').
- **Before:** “And you, Bethlehem, in the land of Judah, / are by no means least among the rulers of Judah; / for from you shall come forth a ruler / who will shepherd my people Israel.”’
- **After:** “And you, Bethlehem, territory of Judah, / stand in no way least among Judah’s princes; / for out of you a leader will arise / to shepherd my people Israel.”’

### 3. `MAT 2:15` — `literary`
- **Reason:** Aspect fidelity & clean-room fix: restore aorist 'I called' for Greek ἐκάλεσα (fixing ESV/NIV perfect 'I have called').
- **Before:** and he remained there until the death of Herod. This fulfilled what had been spoken by the Lord through the prophet: / ‘Out of Egypt I have called my Son.’
- **After:** and he remained there until the death of Herod. This fulfilled what had been spoken by the Lord through the prophet: / ‘Out of Egypt I called my Son.’

### 4. `MAT 3:3` — `literary`
- **Reason:** Clean-room freshness: remove NIV verbatim phrase ('A voice of one calling in the wilderness') and sharpen τρίβους ('footpaths').
- **Before:** For this is the one spoken of through the prophet Isaiah: / ‘A voice of one calling in the wilderness: / “Make ready the way of the Lord; / lay his paths straight.”’
- **After:** For this is the one spoken of through the prophet Isaiah: / ‘The voice of one crying out in the wilderness: / “Make ready the way of the Lord; / set his footpaths straight.”’

### 5. `MAT 3:11` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV/NASB phrasing ('mightier than I, whose sandals I am not worthy to carry') while faithfully rendering ἰσχυρότερος and ἱκανός.
- **Before:** I indeed baptize you with water for repentance, yet the one coming after me is mightier than I—whose sandals I am not worthy to carry. He himself will baptize you with the Holy Spirit and fire.
- **After:** I indeed baptize you with water unto repentance, yet the one who follows after me is stronger than I—whose sandals I am not fit to carry. He himself will baptize you with the Holy Spirit and fire.

### 6. `MAT 3:17` — `literary`
- **Reason:** Greek fidelity & clean-room: reflect articular appositive ὁ Υἱός μου, ὁ ἀγαπητός and stative aorist εὐδόκησα cleanly.
- **Before:** And behold, a voice out of the heavens declared, ‘This is my beloved Son, in whom I take great delight.’
- **After:** And behold, a voice out of the heavens declared, ‘This is my Son, the Beloved, in whom I find delight.’

### 7. `MAT 4:4` — `literary`
- **Reason:** Clean-room freshness: break ESV/NASB echo ('live by bread alone, but by every word that proceeds from the mouth of God').
- **Before:** Yet he answered, ‘It stands written, “A person shall not live by bread alone, but by every word that proceeds from the mouth of God.”’
- **After:** Yet he answered, ‘It stands written, “Humanity does not live by bread alone, but by every word issuing from the mouth of God.”’

### 8. `MAT 4:10` — `literary`
- **Reason:** Clean-room freshness & lexical precision: eliminate verbatim ESV/NRSV/NASB echo ('You shall worship the Lord your God, and him alone shall you serve') and preserve fronted Greek word order + λατρεύω nuance.
- **Before:** Then Jesus said to him, ‘Begone, Satan! For it stands written, “You shall worship the Lord your God, and him alone shall you serve.”’
- **After:** Then Jesus said to him, ‘Begone, Satan! For it stands written, “The Lord your God you shall worship, and to him alone render sacred service.”’

### 9. `MAT 4:10` — `exegetical_note`
- **Reason:** Witness accuracy fix: Codex Dublinensis (Z, 035) actually supports the longer reading Ὕπαγε ὀπίσω μου, Σατανᾶ (with C², D, L, Δ, 𝔐), NOT the shorter reading; removed unverified 'P' citation.
- **Before:** Narrative historical present λέγει (‘says’) is preserved in OAV and shifted to past tense (‘said’) in OLV per narrative rule. Jesus unmasks the tempter by his personal Hebrew/Aramaic title Σατανᾶ (‘Satan / Adversary’, strictly distinct from narrator’s διάβολος ‘devil’ in vv. 1, 5, 8, 11) and cites Deut 6:13 LXX (combining προσκυνέω ‘worship’ and λατρεύω ‘render priestly/covenant service’, adding emphatic μόνῳ ‘alone’). Major text-critical crux: SR-GNT reads the terse command Ὕπαγε, Σατανᾶ (‘Begone, Satan!’, attested by ℵ, B, C*, K, P, W, Z), whereas Byzantine 𝔐 (C², D, L, Δ) expands to Ὕπαγε ὀπίσω μου, Σατανᾶ (‘Get behind me, Satan!’) by assimilation to Matt 16:23 / Mark 8:33. Locks Σατανᾶς and Κύριος.
- **After:** Narrative historical present λέγει (‘says’) is preserved in OAV and shifted to past tense (‘said’) in OLV per narrative rule. Jesus unmasks the tempter by his personal Hebrew/Aramaic title Σατανᾶ (‘Satan / Adversary’, strictly distinct from narrator’s διάβολος ‘devil’ in vv. 1, 5, 8, 11) and cites Deut 6:13 LXX (combining προσκυνέω ‘worship’ and λατρεύω ‘render priestly/covenant service’, adding emphatic μόνῳ ‘alone’). Major text-critical crux: SR-GNT reads the terse command Ὕπαγε, Σατανᾶ (‘Begone, Satan!’, attested by ℵ, B, C*, K, W), whereas Byzantine 𝔐 (C², D, L, Z, Δ) expands to Ὕπαγε ὀπίσω μου, Σατανᾶ (‘Get behind me, Satan!’) by assimilation to Matt 16:23 / Mark 8:33. Locks Σατανᾶς and Κύριος.

### 10. `MAT 4:16` — `literary`
- **Reason:** Clean-room freshness & Greek fidelity: break ESV/NRSV echo ('sitting in darkness have seen a great light'), reflect aorist εἶδεν ('beheld'), and retain χώρᾳ καὶ σκιᾷ θανάτου ('region and shadow of death').
- **Before:** the people sitting in darkness have seen a great light, / and for those dwelling in the shadowland of death, / a light has dawned.’
- **After:** the people seated in gloom beheld a great light, / and upon those dwelling in the region and shadow of death, / dawn’s light has broken.’

### 11. `MAT 5:6` — `literary`
- **Reason:** Clean-room freshness: break verbatim ESV/NIV/NRSV opening line ('Blessed are those who hunger and thirst for righteousness') while retaining locked μακάριος & δικαιοσύνη.
- **Before:** Blessed are those who hunger and thirst for righteousness, / for they themselves shall be filled to the full.
- **After:** Blessed are those with hunger and thirst for righteousness, / for they themselves shall be filled to satisfaction.

### 12. `MAT 5:7` — `literary`
- **Reason:** Clean-room freshness: avoid NIV/ESV 'will be shown mercy' cadence while preserving emphatic αὐτοί and locked ἔλεος family.
- **Before:** Blessed are the merciful, / for they themselves shall be shown mercy.
- **After:** Blessed are the merciful, / for they themselves shall receive mercy.

### 13. `MAT 5:13` — `literary`
- **Reason:** Clean-room freshness: replace KJV 'loses its savor' / ESV 'loses its taste' with direct rendering of μωρανθῇ ('grows tasteless').
- **Before:** You are the salt of the earth; yet if salt loses its savor, how can its saltiness be restored? It has no remaining use except to be thrown outside and trampled underfoot by passersby.
- **After:** You are the earth’s salt; yet if salt grows tasteless, with what can it be made salty again? It has no remaining use except to be thrown outside and trampled underfoot by passersby.

### 14. `MAT 5:14` — `literary`
- **Reason:** Clean-room freshness & lexical precision: render ὄρους as 'mountain' (matching 5:1) and avoid verbatim ESV/NIV/NRSV 'A city set on a hill cannot be hidden'.
- **Before:** You are the light of the world. A city set upon a hill cannot remain hidden.
- **After:** You are the world’s light. A city built high upon a mountain cannot lie concealed.

### 15. `MAT 5:16` — `literary`
- **Reason:** Clean-room freshness: break near-verbatim ESV/NIV echo ('let your light shine before others, so that they may see your good deeds and give glory to your Father in heaven').
- **Before:** In the same way, let your light shine before others, so that they may see your noble deeds and give glory to your Father in heaven.
- **After:** Likewise, let your light shine openly before humanity, so that people may witness your noble works and honor your Father in the heavens.

### 16. `MAT 5:44` — `literary`
- **Reason:** Clean-room freshness: break verbatim ESV/NIV/NRSV/NASB echo ('love your enemies and pray for those who persecute you') while staying fully accurate to SR-GNT shorter reading.
- **Before:** But I tell you, love your enemies and pray for those who persecute you,
- **After:** Yet I tell you, show love to your enemies and offer prayer on behalf of those who persecute you,

### 17. `MAT 5:45` — `literary`
- **Reason:** Clean-room freshness: break near-verbatim ESV/NASB/NRSV echo ('makes his sun rise on the evil and on the good, and sends rain on the just and on the unjust').
- **Before:** so that you may prove yourselves children of your Father in heaven; for he makes his sun rise upon the evil and the good, and sends rain upon the righteous and the unrighteous.
- **After:** so that you may prove yourselves children of your Father in heaven; for he raises his sun over wicked and good alike, and pours rain upon both the just and the unjust.

### 18. `MAT 6:1` — `analytical`
- **Reason:** OAV particle fidelity: reflect δέ inside εἰ δὲ μή γε transparently ('yet-if-not [otherwise]') instead of 'otherwise indeed'.
- **Before:** ‘Be-on-guard not to practice your righteousness before people in-order to be-gazed-upon by them; otherwise indeed, [a] reward you do not have alongside your Father, the [One] in the heavens.
- **After:** ‘Be-on-guard not to practice your righteousness before people in-order to be-gazed-upon by them; yet-if-not [otherwise], [a] reward you do not have alongside your Father, the [One] in the heavens.

### 19. `MAT 6:10` — `literary`
- **Reason:** Clean-room freshness & Greek fidelity: mirror aorist imperatives ἐλθέτω ('arrive') and γενηθήτω ('come to pass') cleanly.
- **Before:** may your kingdom come, / may your will be realized / on earth just as in heaven.
- **After:** let your kingdom arrive, / let your will come to pass / upon earth just as in heaven.

### 20. `MAT 6:12` — `literary`
- **Reason:** Locked glossary compliance: use 'forgive' (per glossary_synoptics_acts.json rule for ἀφίημι with debts/sins) while retaining aorist aspect ('have forgiven') and distinct clean-room phrasing.
- **Before:** and cancel our debts, / as we too have forgiven those indebted to us;
- **After:** and forgive us our debts, / just as we too have forgiven those indebted to us;

### 21. `MAT 6:25` — `literary`
- **Reason:** Clean-room freshness: break near-verbatim ESV echo ('do not be anxious about your life, what you will eat or what you will drink...').
- **Before:** For this reason I say to you: do not be anxious about your life, what you will eat or what you will drink, nor about your body, what you will wear. Is not life far more than food, and the body more than clothing?
- **After:** For this reason I say to you: cease worrying over your life—what you shall eat or drink—or over your body and what you shall wear. Does not life outweigh food, and the body outweigh clothing?

### 22. `MAT 6:26` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV echo ('neither sow nor reap nor gather into barns... Are you not of more value than they?').
- **Before:** Look closely at the birds of the air: they neither sow nor reap nor gather grain into barns, and yet your heavenly Father feeds them. Are you not of far greater worth than they?
- **After:** Observe the birds of the sky: they neither plant nor harvest nor store grain in barns, yet your heavenly Father sustains them. Do you not surpass them vastly in worth?

### 23. `MAT 6:27` — `literary`
- **Reason:** Clean-room freshness: break ESV/NIV echo ('Which of you by being anxious/worrying can add a single hour to his span of life?').
- **Before:** And which of you, by worrying, can add a single cubit to the span of his life?
- **After:** Which of you, through anxious care, can lengthen his lifespan by a single cubit?

### 24. `MAT 6:29` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV/NIV echo ('not even Solomon in all his glory/splendor was clothed/arrayed like one of these').
- **Before:** Yet I tell you that not even Solomon in all his royal splendor was clothed like one of these.
- **After:** Yet I tell you, not even Solomon arrayed in all his majesty wore garments rivaling a single one of these.

### 25. `MAT 6:30` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV/KJV echo ('If God so clothes the grass of the field, which is alive today and tomorrow is thrown into the oven') while keeping 'little faith' for ὀλιγόπιστοι.
- **Before:** Now if God so clothes the grass of the field, which is alive today and tomorrow is cast into the oven, will he not much more clothe you, O you of little faith?
- **After:** If God dresses wild meadow grass in this way—flourishing today, yet tossed into the oven tomorrow—will he not clothe you all the more, you of little faith?

### 26. `MAT 6:33` — `literary`
- **Reason:** Clean-room freshness: break verbatim NIV/ESV opening ('seek first his kingdom and his righteousness') while preserving locked βασιλεία and δικαιοσύνη.
- **Before:** But seek first his kingdom and his righteousness, and all these things will be provided to you as well.
- **After:** Instead, pursue first his kingdom and his righteousness, and every one of these things shall be added to you.

### 27. `MAT 7:2` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV cadence ('with the judgment you pronounce you will be judged, and with the measure you use it will be measured to you').
- **Before:** for by the very judgment you pronounce you will be judged, and with the very measure you deal out it will be measured back to you.
- **After:** for the verdict you pass will return upon you, and the measure you apply will be measured to you in turn.

### 28. `MAT 7:7` — `literary`
- **Reason:** Clean-room freshness: break verbatim ESV/NIV/NASB phrasing ('Keep asking, and it will be given to you; keep seeking, and you will find; keep knocking...').
- **Before:** Keep asking, and it will be given to you; keep seeking, and you will find; keep knocking, and the door will be opened to you.
- **After:** Ask on, and it shall be given you; seek on, and you shall find; knock on, and the door shall open to you.

### 29. `MAT 7:8` — `literary`
- **Reason:** Clean-room freshness: break verbatim ESV/NRSV echo ('For everyone who asks receives, and the one who seeks finds, and to the one who knocks it will be opened').
- **Before:** For everyone who asks receives, and whoever seeks finds, and to the one who knocks it will be opened.
- **After:** For all who keep asking receive, every seeker finds, and to the persistent knocker the door will be opened.

### 30. `MAT 7:12` — `literary`
- **Reason:** Literal precision: render Οὗτος γάρ ἐστιν ὁ νόμος καὶ οἱ προφῆται more closely without dynamic 'sums up'.
- **Before:** Therefore, in every respect, whatever you would wish others to do for you, do the very same for them; for this sums up the Law and the Prophets.
- **After:** Therefore, in every respect, whatever you would wish others to do for you, do the very same for them; for in this stand the Law and the Prophets.

### 31. `MAT 7:21` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV phrasing while preserving locked 'kingdom of heaven' and literal 'in the heavens'.
- **Before:** Not everyone who cries out to me, “Lord, Lord,” will enter the kingdom of heaven, but only the one who carries out the will of my Father in heaven.
- **After:** Not all who call to me, “Lord, Lord,” shall enter the kingdom of heaven—only the one who does the will of my Father in the heavens.

### 32. `MAT 7:22` — `literary`
- **Reason:** Clean-room freshness: break near-verbatim ESV/NRSV phrasing while preserving locked δαιμόνια, ἐκβάλλω ('drive out'), and δυνάμεις ('mighty deeds').
- **Before:** On that day many will plead with me, “Lord, Lord, did we not prophesy in your name, and in your name cast out demons, and in your name perform many mighty works?”
- **After:** In that day many will appeal to me, “Lord, Lord, did we not speak prophecy by your name, drive out demons by your name, and work many mighty deeds by your name?”

### 33. `MAT 8:28` — `exegetical_note`
- **Reason:** Witness clarity: explicitly record Codex Alexandrinus (A) lacuna (1:1–25:6) alongside Bezae (D, 6:20–9:2) and Sinaiticus corrector ℵ².
- **Before:** Major geographical textual variant: SR-GNT follows B, C, M, Δ, and Θ in reading Γαδαρηνῶν (‘of the Gadarenes’—Gadara was a major Hellenized Decapolis city about six miles southeast of the Sea of Galilee whose administrative territory [χώρα] reached down to the lakeshore; note ℵ* wrote Γαζαρηνῶν, while D is lacunose in 6:20–9:2), whereas L, W, ℵ², and the Byzantine Majority Text (𝔐) read Γεργεσηνῶν (‘of the Gergesenes’, promoted by Origen to point to lakeside cliffs at Kursi/Gergesa; parallel Mark 5:1/Luke 8:26 read Γερασηνῶν). Notice Matthew uniquely features two demon-possessed men (as with two blind men in 9:27; 20:30), doubling Mark’s single man. SR-GNT also reads genitive absolute ἐλθόντος αὐτοῦ vs. Byzantine dative ἐλθόντι αὐτῷ.
- **After:** Major geographical textual variant: SR-GNT follows B, C, M, Δ, and Θ in reading Γαδαρηνῶν (‘of the Gadarenes’—Gadara was a major Hellenized Decapolis city about six miles southeast of the Sea of Galilee whose administrative territory [χώρα] reached down to the lakeshore; note ℵ* wrote Γαζαρηνῶν and ℵ² corrected to Γεργεσηνῶν, while A is lacunose in 1:1–25:6 and D is lacunose in 6:20–9:2), whereas L, W, ℵ², and the Byzantine Majority Text (𝔐) read Γεργεσηνῶν (‘of the Gergesenes’, promoted by Origen to point to lakeside cliffs at Kursi/Gergesa; parallel Mark 5:1/Luke 8:26 read Γερασηνῶν). Notice Matthew uniquely features two demon-possessed men (as with two blind men in 9:27; 20:30), doubling Mark’s single man. SR-GNT also reads genitive absolute ἐλθόντος αὐτοῦ vs. Byzantine dative ἐλθόντι αὐτῷ.

### 34. `MAT 8:31` — `analytical`
- **Reason:** OAV particle fidelity: translate δέ accurately as 'Now' (continuative/adversative) rather than inferential 'So' (which corresponds to οὖν).
- **Before:** So the demons were appealing to him, saying, ‘If you cast us out, send us away into the herd of pigs.’
- **After:** Now the demons were appealing to him, saying, ‘If you cast us out, send us away into the herd of pigs.’

### 35. `MAT 9:37` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV echo ('The harvest is plentiful, but the laborers are few') while preserving μέν ... δέ contrast.
- **Before:** Then he said to his disciples, ‘The harvest indeed is plentiful, yet the laborers are few;
- **After:** Then he said to his disciples, ‘The harvest truly stands abundant, yet the workers are sparse;

### 36. `MAT 9:38` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV echo ('pray earnestly to the Lord of the harvest to send out laborers into his harvest').
- **Before:** therefore beseech the Lord of the harvest to send out laborers into his harvest.’
- **After:** therefore implore the Lord of the harvest to dispatch workers into his harvest field.’

### 37. `MAT 10:28` — `literary`
- **Reason:** Clean-room freshness: break ESV/NRSV echo ('Do not fear those who kill the body but cannot kill the soul') while preserving the φοβηθῆτε/φοβεῖσθε wordplay and locked 'soul' + 'Gehenna'.
- **Before:** Do not fear those who kill the body yet cannot kill the soul; fear rather the One who is able to destroy both soul and body in Gehenna.
- **After:** Stand in no fear of those who can slay the body yet lack power to kill the soul; fear instead the One able to destroy both soul and body in Gehenna.

### 38. `MAT 10:34` — `literary`
- **Reason:** Clean-room freshness & Greek fidelity: break verbatim ESV echo ('I have not come to bring peace, but a sword') and capture Greek βαλεῖν ('cast/throw') literally.
- **Before:** Do not imagine that I have come to bring peace upon the earth; I have not come to bring peace, but a sword.
- **After:** Do not suppose that I came to cast peace across the earth; I came not to scatter peace, but a sword.

### 39. `MAT 10:37` — `literary`
- **Reason:** Clean-room freshness & lexical precision: break verbatim ESV/NIV/NRSV echo ('Whoever loves father or mother more than me is not worthy of me') while capturing φιλῶν ('holding dear').
- **Before:** Whoever loves father or mother more than me is not worthy of me; and whoever loves son or daughter more than me is not worthy of me.
- **After:** The one who holds father or mother dearer than me is unworthy of me, and the one who holds son or daughter dearer than me is unworthy of me.

### 40. `MAT 10:38` — `literary`
- **Reason:** Clean-room freshness: break verbatim ESV/NRSV echo ('And whoever does not take his cross and follow me is not worthy of me') while preserving locked 'cross' and 'follow'.
- **Before:** And whoever does not take up his cross and follow after me is not worthy of me.
- **After:** And anyone who refuses to carry his cross and follow behind me is unworthy of me.

### 41. `MAT 10:39` — `literary`
- **Reason:** Clean-room freshness: break verbatim ESV/NIV/NRSV echo ('Whoever finds his life will lose it, and whoever loses his life for my sake will find it').
- **Before:** Whoever finds his life will lose it, and whoever loses his life for my sake will find it.
- **After:** The one who secures his life shall forfeit it, and the one who forfeits his life on my account shall find it.

## Key Clean-Room & Textual Notes
- **Sermon on the Mount (`5:3–16, 43–48; 6:9–13, 25–34; 7:1–12, 21–27`):** Eliminated residual verbatim/near-verbatim ESV/NIV/NRSV/NASB/KJV echoes while preserving literal Greek syntax, rhythm, and every locked glossary term.
- **Mission Discourse (`10:28–39`):** Refreshed `10:28, 34, 37–39` so `Gehenna`, `soul`, `cross`, `follow`, and the `βαλεῖν` (‘cast’) and `φοβηθῆτε/φοβεῖσθε` wordplays shine cleanly without modern-translation echoes.
- **Final Automated Verification:** Re-ran `export_nt.audit_chapter` and full hard-gate checker against all 10 finalized canonical JSONs (`ch_01.json`–`ch_10.json`) after applying the `4:16` closing quote fix: **0 errors, 0 warnings, 0 hard-gate issues**.
