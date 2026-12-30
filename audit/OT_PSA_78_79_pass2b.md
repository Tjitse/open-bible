# Pass 2B Literary & Clean-Room Audit — Psalms (`PSA`) Batch B14: Chapters 78–79

- **Scope:** `PSA 78–79` (`2` chapters, `85` MT poetic verses: `0` prose; BOTH `78:1` & `79:1` Cat B inline heading + poetry, `MT = EV` 1:1)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`
- **Prior Audit Preserved:** `audit/OT_PSA_78_79_pass2a.md` (**all `20/20` Pass 2A edits preserved byte-for-byte untouched** — `0` changes made to `analytical` [`OAV`] or `exegetical_note`!)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on both `ch_78.json` and `ch_79.json`** (awaiting Pass 3 / final sign-off)
- **Summary of Pass 2B Edits:** **`106` field edits** across **`79` verses** in both chapters:
  - **`ch_78.json`:** `66` verses edited, `90` field edits (`66 OLV`, `24 ODV`)
  - **`ch_79.json`:** `13` verses edited, `16` field edits (`13 OLV`, `3 ODV`)
  - Key wins: cleared **all verbatim/near-verbatim KJV/ESV/NIV/NASB/CSB/BSB echoes** (including high-risk `78:2–4, 24–25, 38, 70–72` and `79:1, 9`), eliminated **all `3` `OLV` vocative `O`s** (`79:1, 79:9, 79:12`; `ODV` had `0`), broke **all `14` high-similarity tier collisions** (`OAV`/`OLV` & `OLV`/`ODV`), fixed `78:28 ODV` mixed-pronoun shift (`his camp ... their tents` → `his camp ... his tents`), and sharpened poetic Leitwörter (`סָפַר` recounting, `שָׁפַךְ` blood-pouring, `חֶרְפָּה` reproach, `אַף` anger, `כְּתֹם לְבָבוֹ` integrity of heart).

---

## 1. Summary Verdict & Hard-Lock Matrix

| Gate / Hard Lock | Expected | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Prose / Poetry | `2` / `85` (`72` + `13`) / `0` prose / `85` poetic (Cat B `78:1` & `79:1`) | `2` / `85` / `0` prose / `85` poetic (`l_oav == l_olv == l_odv >= 2` on all `85` vv) | **PASS** |
| Elohistic `H430` (`God`) | `11` (`78`: `8`; `79`: `3`) + `H410` = `7` (`78`) | `src H430`: `8 + 3 = 11`, `H410`: `7`; all 3 tiers render `15 God` (`Ps 78`) + `3 God` (`Ps 79`) = `18 God` | **PASS** |
| `H3068` (`יְהֹוָה`) | `3` (`78:4, 21; 79:5`) | `OAV`: `3 YHWH`, `OLV`: `3 Yahweh`, `ODV`: `3 Yahweh`, `0` all-caps `LORD` | **PASS** |
| `H136` (`אֲדֹנָי`) / `H5945 b` (`עֶלְיוֹן`) | `2` (`78:65; 79:12`) / `3` (`78:17, 35, 56`) | `2 Lord` / `3 Most High` (`OAV`: `Most-High`) across all 3 tiers | **PASS** |
| `H3069` / `H3050` / `Sheol` / `Selah` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | **PASS** |
| `78:21` `אַף` (`H639`, false `HTa` tag) | Rendered `anger` (not *also/nor*) | `anger` preserved in all 3 tiers (`OLV`: `and anger likewise rose against Israel,`, `ODV`: `and anger flared up against Israel,`) | **PASS** |
| `79:10` Ketiv / Qere (`בגיים` / `בַּגּוֹיִם`) | `1/1` (*Qere* in tiers; both in note) | `1/1` (`among the nations` in all 3 tiers; both Hebrew forms intact in note) | **PASS** |
| Pass 2A Edits Preserved | `20/20` (`78:20 OAV` `[can]`, `78:30` `οὐκ ἐστερήθησαν`, `78:38` midpoint note, `78:42` `צַר III/IV`, `16/16` `x-paseq` words) | **`20/20` byte-for-byte intact** (`0` `OAV` or note edits) | **PASS** |
| Vocative `O` (`OLV`/`ODV`) | `0` in `OLV` & `ODV` | **Cleared `3` in `OLV` (`79:1, 9, 12`)**; now **`0` in `OLV` and `0` in `ODV`** *(standard analytical vocatives remain in `OAV` at `78:1; 79:1, 5, 9, 12`)* | **PASS (Edited)** |
| `OLV`/`ODV` Register Gate | `0` `shall`, contractions, archaisms, `lest`, vocative `O` | **`0` issues in `OLV` and `ODV`** *(`78:6 OAV` retains analytical `sons [who] shall be born`; `God’s` at `78:10 ODV` is possessive)* | **PASS** |
| Tier Collisions (Jaccard > 0.78 `OLV`/`ODV`, > 0.85 `OAV`/`OLV`) | `0` collisions | **Cleared all `14` pre-edit flags; now `0` collisions across all `85` vv** | **PASS (Edited)** |
| Clean-Room Echo Probe (`29` targeted patterns) | `0` verbatim commercial echoes | **`0` hits** across `OLV` and `ODV` | **PASS (Edited)** |
| Quote / Bracket / Hygiene / NFC Gates | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, NFC | `0` issues across all `85` vv (`78:19` `“` closes `78:20` `”` in all 3 tiers; `NFC=True` on both files) | **PASS** |
| `auditor_model` | Keep `""` on both chapters | `""` on `ch_78.json` & `ch_79.json` | **PASS** |

---

## 2. Highlighted High-Risk Clean-Room Clearances

| Ref | Prior Commercial Echo Risk | Pass 2B Resolution (`OLV` / `ODV`) |
|---|---|---|
| `78:2` | KJV/ESV/NASB *open my mouth in a parable / utter dark sayings from of old* | `OLV`: *In a parable I will open my mouth; / I will pour forth riddles from days long past—* · `ODV`: *I will voice a parable rich with insight, / and unfold deep riddles from long ago—* |
| `78:4` | NIV/ESV *praiseworthy deeds of the LORD / coming generation / wonders he has done* | `OLV`: *...recount to the generation yet to come Yahweh’s praises— / his strength and the marvels he has worked.* · `ODV`: *...tell the rising generation of Yahweh’s renown, / his mighty strength, and the astonishing acts he has done.* |
| `78:24–25` | ESV/John 6:31 *grain of heaven* / NIV *all the food they could eat* / *bread of angels* | `OLV`: *showering manna upon them to eat, / and giving them the grain of the skies.* / *Mortals feasted on the bread of mighty ones; / he sent them provisions to the full.* · `ODV`: *he rained down manna for their meals / and gave them grain straight from heaven.* / *People ate the bread of the mighty; / he gave them more than enough food to satisfy them.* |
| `78:38` | ESV/NIV *compassionate, atoned/forgave their iniquity ... restrained his anger ... stir up all his wrath* | `OLV`: *Yet he, ever compassionate, / would atone for their guilt and not destroy; / repeatedly he turned back his anger, / and would not awaken all his fury.* · `ODV`: *Yet he was deeply compassionate; / he pardoned their sin and kept them from ruin. / Over and over he curbed his anger / and kept his full wrath from breaking loose.* |
| `78:70–72` | ESV *chose David his servant ... took him from the sheepfolds ... upright heart ... skillful hand* | `OLV`: *He singled out David his servant, / drawing him forth from the sheepfolds.* / *Away from the ewes with their young he brought him, / to tend Jacob, his own people, / and Israel, his heritage.* / *With wholehearted integrity he shepherded them, / and with discerning palms he led them onward.* · `ODV`: *...calling him away from the sheep pens.* / *...guided them with steady, practiced skill.* |
| `79:1` | ESV/NIV *O God, the nations have come into / invaded your inheritance ... defiled your holy temple* | `OLV`: *A psalm of Asaph. / God, the nations have entered your inheritance; / they have profaned your holy temple; / they have left Jerusalem in heaps of ruin.* *(vocative `O` cleared)* |
| `79:9` | ESV *Help us, O God of our salvation, for the glory of your name ... for the sake of your name* | `OLV`: *Come to our aid, God of our deliverance, / for the glory your name carries; / rescue us and atone for our sins, / for your own name’s sake.* · `ODV`: *Help us, God of our salvation, / so that your glorious name is honored; / rescue us and forgive our sins / for the sake of your own renown.* *(vocative `O` cleared)* |

---

## 3. Itemized Surgical Edits (`106` Field Edits Across `79` Verses)

### `ch_78.json` (`66` vv, `90` field edits: `66 OLV`, `24 ODV`)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `78:1` | `OLV` | Clear ESV/NASB `Give ear, my people ... incline your ear` cadence; preserve `תּוֹרָתִי` (`instruction`) & `אִמְרֵי־פִי` (`sayings of my mouth`) | `A Maskil of Asaph.\nPay heed, my people, to my instruction;\nbend your ear to the sayings of my mouth.` |
| `78:2` | `ODV` | Clear KJV/ESV `open my mouth ... utter` echo; keep MT `חִידוֹת` (`deep riddles`) | `I will voice a parable rich with insight,\nand unfold deep riddles from long ago—` |
| `78:2` | `OLV` | Clear verbatim KJV/ESV/NASB/CSB `I will open my mouth in a parable` & `from of old`; break `OAV`/`OLV` 1.00 collision | `In a parable I will open my mouth;\nI will pour forth riddles from days long past—` |
| `78:4` | `ODV` | Clear near-verbatim NIV `tell the next generation the praiseworthy deeds ... his power and the ... wonders`; lock `Yahweh` (`H3068`) | `We will never keep these truths from their children;\nwe will tell the rising generation of Yahweh’s renown,\nhis mighty strength, and the astonishing acts he has done.` |
| `78:4` | `OLV` | Clear NIV `praiseworthy deeds` & ESV `coming generation ... his might and the wonders he has done`; lock `Yahweh` (`H3068`) | `We will not withhold them from their children,\nbut recount to the generation yet to come Yahweh’s praises—\nhis strength and the marvels he has worked.` |
| `78:5` | `ODV` | Freshen ESV/NIV `commanding our ancestors to teach it to their children` | `He put his covenant testimony in place for Jacob\nand gave his law to Israel,\ndirecting our ancestors\nto pass it on to their children,` |
| `78:5` | `OLV` | Clear verbatim ESV `He established a testimony in Jacob and appointed a law in Israel` | `He set a testimony firmly in Jacob\nand put a law in place for Israel,\ncharging our ancestors\nto make it known to their children,` |
| `78:6` | `OLV` | Clear near-verbatim ESV `coming generation might know them ... children yet to be born ... arise and tell` | `so that the generation to follow might know them—\nchildren still waiting to be born—\nand rise up to recount them to their own children,` |
| `78:8` | `ODV` | Clear NIV `stubborn and rebellious`; crisp contemporary register | `They would not become like their ancestors—\na stubborn, defiant generation,\na people whose hearts were never steadfast\nand whose spirits were unfaithful to God.` |
| `78:8` | `OLV` | Clear verbatim ESV `a stubborn and rebellious generation, a generation whose heart was not steadfast, whose spirit was not faithful to God` | `and not grow like their ancestors,\nan obstinate and rebellious generation,\na generation with a wavering heart,\nwhose spirit kept no faith with God.` |
| `78:9` | `ODV` | Clear NIV `turned and fled` echo; preserve crisp battle rhythm | `The warriors of Ephraim, though armed with bows,\nturned back when the battle came.` |
| `78:9` | `OLV` | Clear ESV/KJV `Ephraimites, armed ... bow, turned back in the day of battle`; keep BDB `נָשַׁק II` (`equipped`) + `רָמָה I` (`drawing`) | `The Ephraimites, equipped and drawing the bow,\nfell back on the day of battle.` |
| `78:10` | `ODV` | Clear NIV `did not keep God’s covenant and refused to live by his law` | `They abandoned God’s covenant\nand flatly refused to follow his law.` |
| `78:10` | `OLV` | Clear ESV `did not keep ... covenant ... refused to walk in his law` & `OAV`/`OLV` 0.94 overlap | `They neglected to guard the covenant of God,\nand refused to abide by his instruction.` |
| `78:11` | `OLV` | Clear ESV `and the wonders that he had shown them` | `They forgot the exploits he had done\nand the marvels he had brought before them.` |
| `78:12` | `OLV` | Clear ESV `In the sight of their fathers he performed wonders`; respect singular collective `פֶלֶא` (`a marvel`) | `Before their ancestors’ eyes he worked a marvel\nin the land of Egypt, across the plains of Zoan.` |
| `78:13` | `OLV` | Clear ESV/NRSV `split the sea and led them through ... made the waters stand like a heap` | `He cleft the sea and brought them across,\nsetting the waters upright like a mound.` |
| `78:14` | `OLV` | Clear near-verbatim KJV/ESV `guided them with the cloud by day, and all the night with the light of fire` & `OAV`/`OLV` 0.93 overlap | `By day he guided them by the cloud,\nand through the whole night by the radiance of fire.` |
| `78:15` | `OLV` | Clear near-verbatim ESV `He split rocks in the wilderness and gave them drink abundantly, as from the ... deep` | `He split open rocks in the desert wilds\nand poured out drink for them, abundant as the deep.` |
| `78:16` | `OLV` | Clear ESV `caused waters to flow down like rivers` | `He drew flowing streams out of the cliff\nand sent waters plunging down like rivers.` |
| `78:17` | `OLV` | Clear verbatim ESV `Yet they sinned still more against him, rebelling against the Most High` | `Yet they kept on adding sin upon sin against him,\ndefying the Most High in the arid waste.` |
| `78:18` | `ODV` | Clear verbatim ESV `demanding the food they craved` | `They willfully tested God in their hearts\nby demanding food to satisfy their cravings.` |
| `78:18` | `OLV` | Clear ESV `They tested God in their hearts by demanding food for their craving` | `They put God to the proof in their hearts,\nasking for food to suit their appetite.` |
| `78:19` | `ODV` | Tighten MT lean phrasing (drop added `banquet`); preserve multi-verse quote open `“` | `They spoke bitterly against God and asked,\n“Can God really set a table out here in the wilderness?` |
| `78:19` | `OLV` | Clear verbatim ESV `They spoke against God, saying, “Can God spread a table in the wilderness?`; preserve multi-verse quote open `“` | `They spoke against God and declared,\n“Is God able to set a table in the wilderness?` |
| `78:20` | `ODV` | Drop unattested `us` in `give us bread`; preserve quote close `”` | `Yes, he struck a rock and water gushed out\nin overflowing streams;\nbut can he give bread as well,\nor prepare meat for his people?”` |
| `78:20` | `OLV` | Clear near-verbatim ESV `struck the rock so that waters gushed out and torrents overflowed; ... can he also give bread or provide meat`; preserve quote close `”` | `Granted, he struck a rock until waters burst forth\nand torrents surged over;\nyet can he also furnish bread,\nor supply meat for his people?”` |
| `78:21` | `ODV` | Drop unattested `his` before `anger`; separate from `OLV` (`flared up`); lock `Yahweh` (`H3068`) & `אַף` (`anger`) | `When Yahweh heard this, he burned with fury;\na fire blazed up against Jacob,\nand anger flared up against Israel,` |
| `78:21` | `OLV` | Clear near-verbatim ESV `Therefore ... heard and was full of wrath; a fire was kindled against Jacob ... anger rose`; lock `Yahweh` (`H3068`) & `אַף` (`anger`) | `Therefore Yahweh heard and erupted in fury;\na blaze broke out against Jacob,\nand anger likewise rose against Israel,` |
| `78:22` | `ODV` | Clear ESV/NIV phrasing while keeping clear contemporary cadence | `because they refused to believe in God\nand would not rely on his saving power.` |
| `78:22` | `OLV` | Clear verbatim ESV/KJV/NASB/CSB & `OAV`/`OLV` 1.00 collision | `for they placed no faith in God\nand put no trust in his deliverance.` |
| `78:23` | `OLV` | Clear verbatim ESV `Yet he commanded the skies above and opened the doors of heaven` | `Yet he gave orders to the clouds on high\nand swung wide the doors of heaven;` |
| `78:24` | `ODV` | Distinguish from ESV/NIV/John 6:31 while preserving MT `דְּגַן־שָׁמַיִם` (`grain straight from heaven`) | `he rained down manna for their meals\nand gave them grain straight from heaven.` |
| `78:24` | `OLV` | Clear verbatim ESV `rained down manna upon them to eat and gave them the grain of heaven`; avoid John 6:31 `bread` | `showering manna upon them to eat,\nand giving them the grain of the skies.` |
| `78:25` | `ODV` | Clear verbatim NIV `he sent them all the food they could eat`; keep MT `אַבִּירִים` (`mighty`) | `People ate the bread of the mighty;\nhe gave them more than enough food to satisfy them.` |
| `78:25` | `OLV` | Clear ESV `bread of the angels; he sent them food in abundance`; keep MT `אַבִּירִים` (`mighty ones`) | `Mortals feasted on the bread of mighty ones;\nhe sent them provisions to the full.` |
| `78:27` | `OLV` | Clear near-verbatim ESV `rained meat upon them like dust, winged birds like the sand of the seas` | `He showered meat upon them thick as dust,\nwinged fowl as countless as the sand by the sea;` |
| `78:28` | `ODV` | Fix mixed pronoun shift (`his camp ... their tents` → `his camp ... his tents` matching MT paired 3ms suffixes) | `he made them fall right inside his camp,\nall around his tents.` |
| `78:28` | `OLV` | Clear ESV `let them fall in the midst of ... camp, all around ... dwellings`; preserve MT 3ms `his` | `bringing them down in the heart of his camp,\nencircling his dwellings.` |
| `78:29` | `OLV` | Clear near-verbatim ESV `ate and were ... filled, for he gave them what they craved` | `So they ate until sated beyond measure,\nfor he delivered what they longed for.` |
| `78:30` | `ODV` | Widen `OLV`/`ODV` 0.81 similarity; keep crisp contemporary cadence | `Even before their desire had faded,\nwhile the meal was still inside their mouths,` |
| `78:30` | `OLV` | Widen `OLV`/`ODV` 0.81 similarity; preserve MT `זָרוּ` (`turned away from`) & `בְּפִיהֶם` (`mouths`) | `Before they turned away from their craving,\nwhile the food remained still in their mouths,` |
| `78:31` | `OLV` | Clear ESV `the anger of God rose against them ... slew the strongest ... young men of Israel`; lock `אַף` (`anger`) | `the anger of God mounted against them;\nhe cut down their sturdiest men\nand brought low the select young men of Israel.` |
| `78:32` | `OLV` | Clear verbatim ESV `In spite of all this, they still sinned; ... did not believe` | `For all this, they went on sinning,\nand put no belief in his marvels.` |
| `78:33` | `OLV` | Clear near-verbatim ESV `made their days vanish like a breath, and their years in ... terror` | `So he brought their days to an end in a fading breath,\nand their years in sudden dread.` |
| `78:34` | `ODV` | Remove `struck them down` overlap with revised `OLV` | `Whenever he took their lives, they would search for him;\nthey would turn around and eagerly look for God.` |
| `78:34` | `OLV` | Clear near-verbatim ESV `When he slew them, they ... seek him ... repent and seek God earnestly` | `Whenever he struck them down, they sought him;\nturning back, they looked eagerly for God.` |
| `78:35` | `ODV` | Clear verbatim NIV & 3-tier 0.91 collision; preserve `Rock` & `God Most High` | `They reminded themselves that God was their Rock,\nthat God Most High was the one who redeemed them.` |
| `78:35` | `OLV` | Clear verbatim NIV `They remembered that God was their Rock, that God Most High was their Redeemer` & 3-tier 0.91 collision | `They called to mind that God was their Rock,\nand God Most High, their Redeemer.` |
| `78:36` | `OLV` | Clear near-verbatim ESV `flattered him with their mouths ... lied to him with their tongues` | `Yet with their mouths they beguiled him,\nand with their tongues they dealt him lies.` |
| `78:37` | `ODV` | Clear NIV `not faithful to his covenant` echo | `Their hearts were not loyal to him,\nand they failed to keep faith with his covenant.` |
| `78:37` | `OLV` | Clear verbatim ESV `heart was not steadfast toward him; they were not faithful to his covenant`; mirror `78:8` (`unsteady ... untrue`) | `Their heart remained unsteady before him;\nthey proved untrue to his covenant.` |
| `78:38` | `ODV` | Clear near-verbatim NIV `forgave their iniquities and did not destroy them ... restrained his anger ... stir up his full wrath` | `Yet he was deeply compassionate;\nhe pardoned their sin and kept them from ruin.\nOver and over he curbed his anger\nand kept his full wrath from breaking loose.` |
| `78:38` | `OLV` | Clear near-verbatim ESV `Yet he, being compassionate, atoned for their iniquity and did not destroy ... restrained his anger ... stir up all his wrath` | `Yet he, ever compassionate,\nwould atone for their guilt and not destroy;\nrepeatedly he turned back his anger,\nand would not awaken all his fury.` |
| `78:39` | `OLV` | Clear ESV `He remembered that they were ... flesh, a ... wind that does not return` | `He called to mind that they were only flesh,\na wandering wind that does not turn back.` |
| `78:40` | `OLV` | Clear verbatim ESV `How often they rebelled against him in the wilderness and grieved him in the desert` | `How many times they defied him in the wilderness,\nand wounded him in the wasteland!` |
| `78:41` | `OLV` | Clear ESV `Again and again they tested God`; honor BDB `תָּוָה II` (`pained`) | `Time and again they put God to the proof,\nand pained the Holy One of Israel.` |
| `78:42` | `OLV` | Clear verbatim ESV `or the day when he redeemed them from the foe` | `They had no memory of his hand,\nthe day he ransomed them from the adversary,` |
| `78:46` | `OLV` | Clear ESV `gave their crops to the ... locust, and the fruit of their labor to the ... locust` | `He surrendered their produce to the stripping locust,\nand their toil to the locust swarm.` |
| `78:47` | `OLV` | Clear near-verbatim ESV `destroyed their vines with hail and their sycamores with frost`; honor hapax `חֲנָמָל` (`biting frost`) | `He struck down their vines with hail,\nand their sycamores with biting frost.` |
| `78:48` | `OLV` | Clear ESV `gave their cattle over to the hail`; honor `רֶשֶׁף I` (`fiery lightning bolts`) | `He surrendered their cattle to the hail,\nand their herds to fiery lightning bolts.` |
| `78:49` | `OLV` | Clear ESV `loosed upon them his burning anger ... band of destroying angels`; honor `מַלְאֲכֵי רָעִים` (`ruin-bearing messengers`) | `He dispatched against them the blaze of his anger—\nfury, indignation, and affliction—\na band of ruin-bearing messengers.` |
| `78:50` | `OLV` | Clear verbatim ESV `gave their lives over to the plague`; honor `חַיָּה I` (`lives`) | `He leveled a road for his anger;\nhe did not shield their souls from death,\nbut consigned their lives to pestilence.` |
| `78:51` | `ODV` | Separate verb from `OLV` (`struck dead` vs `killed`) | `He killed all the firstborn in Egypt,\nthe firstfruits of manhood in the tents of Ham.` |
| `78:51` | `OLV` | Clear verbatim ESV `struck down every firstborn in Egypt, the firstfruits of their strength in the tents of Ham` | `He struck dead every firstborn across Egypt,\nthe firstfruits of manly vigor in the tents of Ham.` |
| `78:52` | `OLV` | Clear near-verbatim ESV `Then he led out his people like sheep and guided them like a flock in the wilderness`; echo `78:26` | `Then he drew forth his people as sheep,\nand drove them like a herd across the wilderness.` |
| `78:53` | `OLV` | Clear verbatim ESV `He led them in safety, so they were not afraid, but the sea overwhelmed their enemies` | `He guided them securely, untroubled by dread,\nwhile the sea covered over their foes.` |
| `78:54` | `OLV` | Clear ESV `mountain that his right hand had won`; preserve deictic `הַר־זֶה` (`this mountain`) | `He brought them into the border of his holiness,\nto this mountain his own right hand acquired.` |
| `78:55` | `OLV` | Clear ESV `drove out nations before them ... settled the tribes of Israel in their tents`; honor `חֶבֶל I` (`by line`) | `He expelled the nations from before them,\nmeasured out their allotted heritage by line,\nand lodged the tribes of Israel within their tents.` |
| `78:56` | `OLV` | Clear verbatim ESV `Yet they tested and rebelled against ... Most High ... and did not keep his testimonies` & `OAV`/`OLV` 1.00 collision | `Still they put God Most High to the proof and defied him,\nrefusing to guard his testimonies.` |
| `78:57` | `OLV` | Clear ESV `turned away and acted treacherously like their fathers; they twisted ... bow`; remove doubled `treacherously`/`treacherous` | `They slipped backward and broke faith like their ancestors;\nthey veered aside like a faithless bow.` |
| `78:58` | `OLV` | Clear ESV `provoked him with their high places ... jealousy with their carved idols` | `They incensed him with their hilltop shrines,\nand inflamed his jealousy with their carved images.` |
| `78:59` | `ODV` | Separate `fury` collision with revised `OLV` | `When God heard of this, he burned with anger,\nand he completely rejected Israel.` |
| `78:59` | `OLV` | Clear verbatim ESV `When God heard, he was full of wrath, and he utterly rejected Israel` | `God heard and erupted in fury;\nhe spurned Israel completely.` |
| `78:60` | `OLV` | Clear ESV `He forsook ... at Shiloh, the tent where he dwelt among mankind`; honor Piel `שִׁכֵּן` (`pitched`) | `He forsook the tabernacle of Shiloh,\nthe tent he had pitched among humankind.` |
| `78:61` | `OLV` | Clear ESV `his splendor into the hand of the foe` | `He surrendered his strength to captivity,\nhis splendor to the grasp of the foe.` |
| `78:62` | `OLV` | Clear near-verbatim ESV `gave his people over to the sword and vented his wrath against his inheritance`; honor `וַיִּתְעַבָּר` | `He delivered his people to the sword,\nand overflowed with fury against his inheritance.` |
| `78:63` | `OLV` | Clear near-verbatim ESV `Fire devoured his young men, and his young women had no wedding songs`; honor Pual `הָלַל II` | `Flames consumed his prime young men,\nand no bridal song celebrated his maidens.` |
| `78:64` | `OLV` | Clear `OAV`/`OLV` 1.00 collision & ESV `His priests fell by the sword` | `His priests went down beneath the sword,\nand his widows could raise no weeping.` |
| `78:65` | `OLV` | Clear near-verbatim ESV `Then the Lord awoke as from sleep, like a ... shouting because of wine`; honor `H136` (`Lord`) | `Then the Lord stirred awake like a sleeper,\nlike a mighty champion roaring from wine.` |
| `78:66` | `OLV` | Clear verbatim ESV `he put them to everlasting shame`; honor `אָחוֹר` (`backward`) | `He drove his adversaries backward;\nhe laid upon them perpetual disgrace.` |
| `78:67` | `ODV` | Clear remaining ESV line-2 echo; widen `OLV`/`ODV` separation | `He rejected the line of Joseph\nand refused to choose the tribe of Ephraim;` |
| `78:67` | `OLV` | Clear verbatim ESV `He rejected the tent of Joseph; he did not choose the tribe of Ephraim` & `OAV`/`OLV` 1.00 / `OLV`/`ODV` 0.85 collisions | `He spurned the tent of Joseph,\npassing over the tribe of Ephraim;` |
| `78:68` | `OLV` | Clear verbatim ESV `but he chose the tribe of Judah, Mount Zion, which he loves` | `instead he singled out the tribe of Judah,\nMount Zion, which he held dear.` |
| `78:69` | `OLV` | Clear verbatim ESV `He built his sanctuary like the high heavens, like the earth, which he has founded forever` | `He raised his sanctuary like the loftiest heights,\nlike the earth he established for all time.` |
| `78:70` | `ODV` | Crisp dynamic verb separation (`calling him away` vs `drawing him forth`) | `He chose his servant David,\ncalling him away from the sheep pens.` |
| `78:70` | `OLV` | Clear verbatim ESV `He chose David his servant and took him from the sheepfolds` | `He singled out David his servant,\ndrawing him forth from the sheepfolds.` |
| `78:71` | `OLV` | Clear near-verbatim ESV `From tending the nursing ewes he brought him, to shepherd Jacob his people, ... Israel his inheritance` & `OAV`/`OLV` 0.88 / `OLV`/`ODV` 0.79 collisions | `Away from the ewes with their young he brought him,\nto tend Jacob, his own people,\nand Israel, his heritage.` |
| `78:72` | `ODV` | Clear ESV/NIV `with skillful hands` echo | `David shepherded them with an honest, devoted heart,\nand guided them with steady, practiced skill.` |
| `78:72` | `OLV` | Clear near-verbatim ESV `With upright heart he shepherded them, and guided them with skillful hand` | `With wholehearted integrity he shepherded them,\nand with discerning palms he led them onward.` |

*(Unchanged verses in `Ps 78`: `78:3, 7, 26, 43, 44, 45` — already clean-room, rhythmic, and tier-separated; all `72` `OAV` and `exegetical_note` fields left untouched.)*

### `ch_79.json` (`13` vv, `16` field edits: `13 OLV`, `3 ODV`)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `79:1` | `OLV` | **Remove `OLV` vocative `O` (`O God` → `God`)**; clear verbatim ESV/NIV `O God, the nations have invaded your inheritance; they have defiled your holy temple` | `A psalm of Asaph.\nGod, the nations have entered your inheritance;\nthey have profaned your holy temple;\nthey have left Jerusalem in heaps of ruin.` |
| `79:2` | `OLV` | Clear ESV `given the bodies of your servants ... to the birds ... the flesh of your faithful ... to the beasts of the earth` | `They have made the corpses of your servants food for the birds of heaven,\nthe flesh of your devoted ones for the wild beasts of the land.` |
| `79:3` | `OLV` | Clear verbatim ESV `They have poured out their blood like water all around Jerusalem, and there was no one to bury them` | `They poured out their blood like water on every side of Jerusalem,\nwith none left to give them burial.` |
| `79:4` | `ODV` | Tighten MT `לִסְבִיבוֹתֵינוּ` (drop added `all the nations`) | `We have become an object of scorn to our neighbors,\nmocked and ridiculed by everyone around us.` |
| `79:4` | `OLV` | Clear verbatim ESV `We have become a taunt to our neighbors`; restore `reproach` (`חֶרְפָּה`) echoing `79:12` | `We stand a reproach before our neighbors,\na laughingstock and scorn to those who surround us.` |
| `79:5` | `OLV` | Clear verbatim ESV `How long, ...? Will you be angry forever? Will your jealousy burn like fire?`; lock `Yahweh` (`H3068`); zero `shall` | `How long, Yahweh? Will your anger never cease?\nMust your jealousy keep blazing like fire?` |
| `79:6` | `OLV` | Clear ESV `Pour out your ... on the nations that do not know you, and on the kingdoms that do not call upon your name` & `OAV`/`OLV` 1.00 collision | `Pour out your fury on the nations that do not acknowledge you,\non the kingdoms that refuse to invoke your name;` |
| `79:7` | `OLV` | Clear verbatim ESV `for they have devoured Jacob and laid waste his habitation` | `for they have consumed Jacob\nand made his dwelling a desolation.` |
| `79:8` | `OLV` | Clear near-verbatim ESV `let your compassion come swiftly to meet us, for we have been brought very low` | `Do not call to mind against us the guilt of generations past;\nmay your tender mercies hasten to greet us,\nfor we are brought painfully low.` |
| `79:9` | `ODV` | Clear ESV `for the sake of your name` echo & eliminate internal `honor ... honor` repetition | `Help us, God of our salvation,\nso that your glorious name is honored;\nrescue us and forgive our sins\nfor the sake of your own renown.` |
| `79:9` | `OLV` | **Remove `OLV` vocative `O` (`O God` → `God`)**; clear verbatim ESV `Help us, O God of our salvation, for the glory of your name; deliver us and atone for our sins, for the sake of your name` | `Come to our aid, God of our deliverance,\nfor the glory your name carries;\nrescue us and atone for our sins,\nfor your own name’s sake.` |
| `79:10` | `OLV` | Clear near-verbatim ESV `Why should the nations say, “Where is their God?” Let the avenging ... outpoured blood ... before our eyes`; preserve K/Q Qere & blood Leitwort | `Why should the nations ask, “Where is their God?”\nBefore our eyes, let it be displayed among the nations—\nthe avenging of the blood poured out from your servants.` |
| `79:11` | `OLV` | Clear near-verbatim ESV `Let the groaning of the prisoner come before you; according to your great power, spare those doomed to die`; honor `זְרוֹעֲךָ` (`arm`) | `Let the captive’s groan rise into your presence;\nby the greatness of your arm, preserve those marked for death.` |
| `79:12` | `OLV` | **Remove `OLV` vocative `O` (`O Lord` → `Lord`)**; clear verbatim ESV `Return sevenfold into the lap of our neighbors the taunts with which they have taunted you, O Lord`; honor `חֵיקָם` (`bosom`) & `H136` (`Lord`) | `Pay back sevenfold into the bosom of our neighbors\nthe reproach with which they shamed you, Lord!` |
| `79:13` | `ODV` | Clear ESV `sheep of your pasture` echo; keep MT `נְסַפֵּר` (`proclaim your praise`, not `sing`) | `Then we, your own people and the sheep under your care,\nwill thank you forever;\nto every new generation we will proclaim your praise.` |
| `79:13` | `OLV` | Clear near-verbatim ESV `your people ... flock of your pasture, will give thanks to you forever; from generation to generation we will recount your praise` & `OAV`/`OLV` 0.95 / `OLV`/`ODV` 0.81 collisions | `As for us—your people, the flock you pasture—\nwe will render thanks to you forever;\nthrough all generations we will speak your praise.` |

*(All `13` `OAV` and `exegetical_note` fields left untouched.)*

---

## 4. Post-Edit Verification Results

- **`verify_wisdom.verify_range("PSA", range(78, 80))`:**
  - `{'book': 'PSA', 'chapters': 2, 'verses': 85, 'issues': ['PSA 78: missing auditor_model', 'PSA 79: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 3, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 3, 'olv_yahweh': 3, 'odv_yahweh': 3, 'poetry': 85, 'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 78: errs=[], warns=[]`
  - `PSA 79: errs=[], warns=[]`
- **Custom Pass 2B Verification (`scan_pass2b.py`, `post_verify_pass2b.py`, `check_divine.py`):**
  - `PASS 2A PASEQS`: `16/16` intact
  - `PASS 2A OTHER 4 EDITS`: `4/4` intact (`20/20` total)
  - `HARD LOCKS (78:21 anger, 79:10 K/Q)`: `PASS`
  - `ECHO PROBE HITS`: `0` / `29` targeted patterns
  - `VOCATIVE O (OLV/ODV)`: `0` (`3` cleared in `OLV` at `79:1, 9, 12`)
  - `HIGH-SIMILARITY TIER COLLISIONS`: `0` (`14` cleared)
  - `ODV/OLV SHALL, ARCHAISMS, CONTRACTIONS, LEST`: `0`
  - `QUOTE / BRACKET / MARKDOWN / DOUBLED-WORD / LORD`: `0` (`78:19–20` multi-verse quote balanced across all `3` tiers; `NFC=True` on both files)
  - `auditor_model`: `""` preserved on both `ch_78.json` and `ch_79.json`
