# Pass 2B Literary & Clean-Room Audit — Psalms (`PSA`) Batch B19: Chapters 105–106 (Closing Batch of Book IV!)

- **Scope:** `PSA 105–106` (`2` chapters, `93` MT verses: `0` prose / `93` poetic, Cat C untitled twin historical psalms + Book IV closing doxology at `106:48`)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`
- **Prior Pass 2A Report Preserved:** All `10` Pass 2A `exegetical_note` edits in [OT_PSA_105_106_pass2a.md](audit/OT_PSA_105_106_pass2a.md) verified **100% intact verbatim** (`0` note modifications)
- **Auditor Stamp Status:** `"auditor_model": ""` **kept empty on both chapters** (`ch_105.json`, `ch_106.json`; Pass 2B complete — awaiting Pass 3 sign-off)
- **Total Pass 2B Surgical Edits:** **`92`** (`PSA 105`: `46`, `PSA 106`: `46` | `OAV`: `4`, `OLV`: `75`, `ODV`: `13`)

---

## 1. Summary Verdict & Pass 2B Gate Matrix

| Gate / Hard Lock | Before Pass 2B | After Pass 2B | Status |
|---|---|---|---|
| Chapters / Verses / Line Parity | `2` / `93` poetic (`0` prose), exact `l_oav == l_olv == l_odv >= 2` | `2` / `93` poetic (`0` prose), exact `l_oav == l_olv == l_odv >= 2` | **PASS** |
| Clean-Room De-Echoing (`KJV`/`ESV`/`NIV`/`NASB`/`BSB`/`CSB`) | Heavy verbatim/near-verbatim echoes in `105:4–6, 8–10, 12–13, 15, 17–44` and `106:2–13, 15, 17, 19–24, 26–31, 33–45` | **`0` commercial verbatim echoes**; intentional lexical continuity with locked `1CH 16:8–22` & `1CH 16:34–36` preserved | **PASS** |
| Vocative `O` Elimination | `5` (`105:6` OAV+OLV, `106:4` OAV, `106:47` OAV+OLV) | **`0` across ALL 3 tiers** (`0` `OAV` / `0` `OLV` / `0` `ODV`) | **PASS** |
| `shall` / `lest` / Archaisms | `1` (`106:31` OAV `unto`) | **`0` across ALL 3 tiers** (`0` `shall`, `0` `lest`, `0` `unto`/`thy`/`thee`/`thou`) | **PASS** |
| Unintended Line-Level Tier Collisions | `16` unintended collisions across `12` vv | **`0` unintended** (only `1` locked Book IV doxology rubric remains: `106:48` L3 `OAV==OLV` `And let all the people say, “Amen!”`, mirroring `Amen and Amen!` in `41:14, 72:19, 89:53`) | **PASS** |
| **`H3068` (`יְהֹוָה`)** | **`14`** (`OAV: 14 YHWH`, `OLV/ODV: 14 Yahweh`, `0 LORD`) | **`14`** (`14 / 14 / 14`, `0` all-caps `LORD`) | **PASS** |
| **`H3050` (*Yah*) & Inclusio** | `3` (`105:45; 106:1; 106:48` `Praise Yah!` / `Hallelujah!`) | **`3/3` exact** (`OAV`/`OLV`: `Praise Yah!`, `ODV`: `Hallelujah!`) | **PASS** |
| **Ketiv / Qere (`3/3`) & `106:40` `אַף`** | `105:18` `his foot`, `105:28` `his word`/`command`, `106:45` `acts of steadfast love`, `106:40` `anger` ×3 | **All preserved intact** | **PASS** |
| **Book IV Closing Doxology (`106:48`)** | `ODV` L1 collided with `OLV` (`Blessed be Yahweh...`) | Harmonized `ODV` L1 with Book I (`41:14`) & Book III (`89:53`) closing doxologies: **`May Yahweh, the God of Israel, be blessed`**; `ODV` L3: **`Then let all the people respond, “Amen!”`** | **PASS** |
| **Pass 2A `exegetical_note` Edits** | `10/10` | **`10/10` verified intact verbatim** | **PASS** |
| **Hygiene (Quotes, Brackets, Markdown, Doubled Words, Contractions)** | Clean (4 Hebrew-script regex false positives in notes only) | **`0` real violations** (`0` ASCII quotes, `100%` balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` contractions) | **PASS** |
| **`auditor_model`** | `""` on both chapters | `""` on `ch_105.json` & `ch_106.json` | **PASS** |

---

## 2. Intentional Continuity Check: `PSA 105:1–15` & `106:1, 47–48` vs. Locked `1CH 16`

- **`PSA 105:1–15` ↔ `1CH 16:8–22`:** Shared core liturgical and covenant vocabulary retained (*Give thanks to Yahweh*, *call upon his name*, *make melody*, *exult in his holy name*, *seek Yahweh and his strength*, *wondrous deeds / portents / judgments*, *offspring / servant / sons of Jacob / chosen ones*, *covenant / everlasting*, *Abraham / Isaac / Jacob / Israel*, *land of Canaan / measured portion*, *few in number / sojourners*, *my anointed ones / my prophets*) while respecting MT Psalter variants (`105:6` *Abraham* vs. Chr *Israel*; `105:8` *He remembers* vs. Chr *Remember*; `105:12` *they* vs. Chr *you*; `105:13` asyndetic; `105:14` *anyone*; `105:15` preposition `לְ`), clearing vocative `O`s (`105:6`), clearing unintended line collisions (`105:4, 7, 8, 12, 15`), and de-echoing commercial phrasing (`105:4–6, 8–10, 12–13, 15`).
- **`PSA 106:1, 47–48` ↔ `1CH 16:34–36` + Book I–III Doxologies:**
  - `106:1`: Locked thanksgiving refrain preserved identically with `1CH 16:34`, plus Psalter opening `Praise Yah!` (`OAV`/`OLV`) / `Hallelujah!` (`ODV`).
  - `106:47`: Vocative `O` cleared (`OAV`/`OLV`) and `OLV==ODV` L1 collision cleared (`ODV`: *Rescue us, Yahweh our God,*), keeping `OLV` L3–L4 continuity with `1CH 16:35` (*give thanks to your holy name / and triumph in your praise*) and all MT Psalter variants (no *And say*, *Yahweh our God*, single *gather us*).
  - `106:48`: Harmonized `ODV` L1 (*May Yahweh, the God of Israel, be blessed*) with locked `PSA 41:14` & `89:53` closing doxologies; `ODV` L3 (*Then let all the people respond, “Amen!”*) echoes `1CH 16:36` `ODV` while preserving the Psalter jussive rubric; `Praise Yah!` / `Hallelujah!` completes the Book IV inclusio with `106:1`.

---

## 3. Complete Itemized Edit Log (`92` Surgical Replacements)

### A. Psalm 105 (`ch_105.json` — `46` Edits)

| # | Ref | Tier | Before | After | Rationale |
|---:|---|---|---|---|---|
| 1 | `105:4` | `OLV` | `Seek Yahweh and his strength; / seek his face continually.` | `Seek Yahweh and his strength; / seek his face at all times.` | Clear OAV==OLV L2 collision & KJV 'seek his face continually' echo; preserve 1CH 16:11 L1 continuity |
| 2 | `105:4` | `ODV` | `Seek Yahweh and his strength; / continually seek his presence.` | `Turn to Yahweh and his strength; / always seek his presence.` | Clear OLV==ODV L1 collision; natural contemporary rendering of דָּרַשׁ |
| 3 | `105:5` | `OLV` | `Remember the wondrous works he has done, / his marvels and the judgments of his mouth,` | `Recall the wondrous deeds he has done, / his portents and the judgments of his mouth,` | Clear ESV 'wondrous works he has done' & KJV/NASB L2 echo; keep 1CH 16:12 lexical backbone |
| 4 | `105:5` | `ODV` | `Remember the wonderful deeds he has performed, / his miracles and the judgments he has spoken,` | `Keep in mind the amazing deeds he performed, / his miracles and the decrees he announced,` | Clear NIV 'judgments he pronounced' echo; crisp contemporary rhythm |
| 5 | `105:6` | `OAV` | `O seed [offspring] of Abraham his servant, / sons of Jacob, his chosen-ones!` | `Seed [offspring] of Abraham his servant, / sons of Jacob, his chosen-ones!` | Remove vocative O (absent in MT זֶרַע אַבְרָהָם) |
| 6 | `105:6` | `OLV` | `O offspring of Abraham, his servant, / sons of Jacob, his chosen ones!` | `You offspring of his servant Abraham, / sons of Jacob, his chosen ones!` | Remove vocative O & clear verbatim ESV 'O offspring of Abraham, his servant' word order |
| 7 | `105:7` | `ODV` | `He is Yahweh our God; / his judgments extend across the entire earth.` | `He himself is Yahweh our God; / his judgments extend across the entire earth.` | Clear OLV==ODV L1 collision; reflect emphatic independent pronoun הוּא |
| 8 | `105:8` | `OLV` | `He remembers his covenant forever, / the word he decreed to a thousand generations,` | `Forever he remembers his covenant, / the word he decreed to a thousand generations,` | Clear OLV==ODV L1 collision & verbatim ESV 'He remembers his covenant forever'; keep 1CH 16:15 continuity |
| 9 | `105:8` | `ODV` | `He remembers his covenant forever, / the promise he commanded for a thousand generations—` | `He remembers his covenant forever, / the promise he ordained for a thousand generations—` | Clear ESV 'commanded, for a thousand generations' echo; exact for צִוָּה |
| 10 | `105:9` | `ODV` | `the covenant he made with Abraham / and the oath he swore to Isaac.` | `the covenant he sealed with Abraham / and the oath he pledged to Isaac.` | Clear NIV/CSB/BSB 'covenant he made... oath he swore' echo |
| 11 | `105:10` | `OLV` | `which he confirmed to Jacob as a statute, / to Israel as an everlasting covenant,` | `which he ratified for Jacob as a statute, / for Israel as an everlasting covenant,` | Clear verbatim ESV 'which he confirmed to Jacob as a statute, to Israel as an everlasting covenant' |
| 12 | `105:12` | `OLV` | `when they were few in number, / very few, and sojourners in it;` | `when they were few in number— / scarcely any, and sojourners within it;` | Clear OAV==OLV L2 collision & ESV/KJV echo |
| 13 | `105:13` | `OLV` | `they wandered from nation to nation, / from one kingdom to another people.` | `they roamed from nation to nation, / from one realm to another people.` | Clear near-verbatim ESV/NIV/NASB/CSB echo; preserve MT Ps asyndeton (no 'and') |
| 14 | `105:15` | `OLV` | `“Do not touch my anointed ones, / and to my prophets do no harm!”` | `“Do not touch my anointed ones, / and do no wrong to my prophets!”` | Clear OAV==OLV L2 collision; preserve 1CH 16:22 continuity |
| 15 | `105:15` | `ODV` | `“Do not touch my anointed ones, / and do no harm to my prophets!”` | `“Leave my anointed ones untouched, / and do no harm to my prophets!”` | Clear OLV==ODV L1 collision & NIV 'Do not touch my anointed ones' echo |
| 16 | `105:17` | `OLV` | `He sent a man ahead of them: / Joseph, who was sold as a slave.` | `Before them he dispatched a man— / Joseph, sold to be a slave.` | Clear verbatim ESV 'He sent a man ahead of them: Joseph, who was sold as a slave' |
| 17 | `105:17` | `ODV` | `Yet he had sent a man ahead of them— / Joseph, who was sold into slavery.` | `Already he had sent a man before them— / Joseph, sold into slavery.` | Clear ESV/NIV 'sent a man ahead of them' echo |
| 18 | `105:18` | `OLV` | `They bruised his foot with fetters; / his neck was bound in iron,` | `They afflicted his foot with a fetter; / his neck was locked in iron,` | Honor singular MT Qere רַגְלוֹ & בַכֶּבֶל; sharpen עִנּוּ ('afflicted') |
| 19 | `105:19` | `OLV` | `until the time his word came to pass; / the word of Yahweh tested him.` | `until the hour his word was fulfilled; / the promise of Yahweh refined him.` | Clear verbatim ESV 'the word of the LORD tested him'; distinguish דָּבָר vs אִמְרָה & preserve צָרַף |
| 20 | `105:19` | `ODV` | `until the time came for his prediction to come true; / the word of Yahweh refined and proved him.` | `until the moment his word came true; / Yahweh’s own promise proved him.` | Crisp contemporary cadence; avoid 'came/come' repetition & NIV echo |
| 21 | `105:20` | `OLV` | `The king sent and released him; / the ruler of peoples set him free.` | `The king sent word and released him; / the sovereign of peoples unbound him.` | Clear near-verbatim ESV 'The king sent and released him; the ruler of the peoples set him free' |
| 22 | `105:20` | `ODV` | `Then the king sent word and released him; / the ruler of the peoples set him free.` | `Then the king sent word and released him; / the ruler over many peoples gave him his freedom.` | Clear ESV L2 echo; natural contemporary flow |
| 23 | `105:21` | `OLV` | `He made him lord of his house / and ruler over all his possessions,` | `He appointed him master of his household, / and governor over all he possessed,` | Clear OAV==OLV L2 collision & verbatim ESV echo |
| 24 | `105:22` | `OLV` | `to bind his princes at his pleasure / and to teach his elders wisdom.` | `to bind his princes by his own command / and impart wisdom to his elders.` | Clear verbatim ESV echo; preserve MT לֶאְסֹר ('bind', not LXX 'instruct') |
| 25 | `105:23` | `OLV` | `Then Israel came to Egypt; / Jacob sojourned in the land of Ham.` | `Then Israel journeyed into Egypt; / Jacob resided as an alien in the land of Ham.` | Clear verbatim ESV 'Then Israel came to Egypt; Jacob sojourned in the land of Ham' |
| 26 | `105:24` | `OLV` | `And he made his people exceedingly fruitful, / and made them mightier than their foes.` | `He made his people abound in fruitfulness, / and raised them mightier than their foes.` | Clear OAV==OLV L1 collision; preserve fruitfulness motif of Exod 1:7 |
| 27 | `105:25` | `OLV` | `He turned their hearts to hate his people, / to deal craftily with his servants.` | `He turned their hearts against his people in hatred, / to scheme cunningly against his servants.` | Clear verbatim ESV 'He turned their hearts to hate his people, to deal craftily with his servants' |
| 28 | `105:26` | `OLV` | `He sent Moses, his servant, / and Aaron, whom he had chosen.` | `He dispatched his servant Moses, / along with Aaron, his chosen one.` | Clear verbatim ESV 'He sent Moses, his servant, and Aaron, whom he had chosen' |
| 29 | `105:27` | `OLV` | `They performed his wondrous signs among them, / and marvels in the land of Ham.` | `They performed his signs among them, / and portents in the land of Ham.` | Remove unstated 'wondrous'; clear ESV echo with 'portents' |
| 30 | `105:28` | `OLV` | `He sent darkness, and made the land dark; / and they did not rebel against his word.` | `He sent darkness, casting the land into blackness; / yet they did not rebel against his command.` | Clear near-verbatim ESV echo; avoid 'darkness...dark' repetition & retain MT Qere sg. + negation |
| 31 | `105:29` | `OLV` | `He turned their waters into blood / and caused their fish to die.` | `He changed their waters into blood / and put their fish to death.` | Clear OLV==ODV L1 collision & verbatim ESV echo |
| 32 | `105:30` | `OLV` | `Their land swarmed with frogs, / even in the chambers of their kings.` | `Their land teemed with frogs, / rising into the chambers of their kings.` | Clear verbatim ESV 'Their land swarmed with frogs, even in the chambers of their kings' |
| 33 | `105:31` | `OLV` | `He spoke, and swarms of flies came, / and gnats throughout all their territory.` | `He gave the word, and biting flies swarmed in, / gnats across all their borders.` | Clear near-verbatim ESV echo; vivid poetic rhythm |
| 34 | `105:32` | `OLV` | `He gave them hail for rain, / and flaming fire throughout their land.` | `He turned their rainstorms into hail, / with flashing flames throughout their land.` | Clear ESV 'He gave them hail for rain' echo; keep distinct from ODV |
| 35 | `105:33` | `OLV` | `He struck down their vines and their fig trees, / and shattered the trees of their territory.` | `He battered down their vines and fig trees, / and splintered the trees of their territory.` | Clear near-verbatim ESV 'He struck down their vines and fig trees' |
| 36 | `105:34` | `OLV` | `He spoke, and the locusts came, / young locusts beyond number;` | `At his command the locusts arrived, / and hopping locusts beyond counting;` | Clear ESV 'He spoke, and the locusts came, young locusts without number' |
| 37 | `105:35` | `OLV` | `they devoured all the vegetation in their land, / and ate up the fruit of their ground.` | `they devoured all the herbage of their land, / and consumed the fruit of their ground.` | Clear near-verbatim ESV echo; keep distinct from ODV |
| 38 | `105:36` | `OLV` | `Then he struck down all the firstborn in their land, / the firstfruits of all their vigor.` | `Then he struck every firstborn within their land, / the firstborn yield of all their vigor.` | Clear near-verbatim ESV 'struck down all the firstborn in their land, the firstfruits of all their strength' |
| 39 | `105:37` | `OLV` | `Then he brought Israel out with silver and gold, / and among his tribes there was none who stumbled.` | `Then he led them out with silver and gold, / and among his tribes not one faltered.` | Fix unstated 'Israel' -> MT 'them' (וַיּוֹצִיאֵם) & clear near-verbatim ESV echo |
| 40 | `105:38` | `OLV` | `Egypt was glad when they departed, / for dread of them had fallen upon them.` | `Egypt rejoiced at their departure, / for dread of them had seized their hearts.` | Clear near-verbatim ESV 'Egypt was glad when they departed, for dread of them had fallen upon it' |
| 41 | `105:39` | `OLV` | `He spread a cloud for a covering, / and fire to give light by night.` | `He stretched a cloud out as a sheltering screen, / and fire to illumine the night.` | Clear verbatim ESV 'He spread a cloud for a covering, and fire to give light by night'; honor מָסָךְ |
| 42 | `105:40` | `OLV` | `They asked, and he brought quail, / and satisfied them with the bread of heaven.` | `At their request he brought the quail, / and nourished them with bread of heaven.` | Clear ESV L1 + NIV L2 echo; preserve 'bread of heaven' motif |
| 43 | `105:41` | `OLV` | `He split open the rock, and water gushed out; / it flowed through the parched places like a river.` | `He cleft the rock, and waters poured out; / they streamed across the dry wastes like a river.` | Clear ESV echo; honor plural MT מַיִם & הָלְכוּ |
| 44 | `105:42` | `OLV` | `For he remembered his holy word, / and Abraham, his servant.` | `For he kept his sacred word in mind, / and his servant Abraham.` | Clear ESV/NIV 'remembered his holy promise, and Abraham, his servant' |
| 45 | `105:43` | `OLV` | `So he brought his people out with joy, / his chosen ones with shouts of singing.` | `So he led his people forth with gladness, / his chosen ones with ringing shouts of joy.` | Clear near-verbatim ESV L1 echo; honor בְשָׂשׂוֹן & בְּרִנָּה |
| 46 | `105:44` | `OLV` | `He gave them the lands of the nations, / and they took possession of the fruit of the peoples’ toil,` | `He bestowed on them the nations’ lands, / and they inherited the labor of the peoples,` | Clear OLV==ODV L1 collision & verbatim ESV echo |

### B. Psalm 106 (`ch_106.json` — `46` Edits)

| # | Ref | Tier | Before | After | Rationale |
|---:|---|---|---|---|---|
| 47 | `106:2` | `OLV` | `Who can utter the mighty deeds of Yahweh, / or declare all his praise?` | `Who can speak forth Yahweh’s mighty acts, / or make heard all his praise?` | Clear verbatim ESV 'Who can utter the mighty deeds of the LORD, or declare all his praise?' |
| 48 | `106:3` | `OLV` | `Blessed are those who observe justice, / who practice righteousness at all times.` | `Blessed are those who keep justice, / who act with righteousness in every season.` | Clear near-verbatim ESV echo; faithful to שֹׁמְרֵי & בְכָל־עֵת |
| 49 | `106:4` | `OAV` | `Remember me, O YHWH, in [the] favor of your people; / visit [attend-to] me in your salvation,` | `Remember me, YHWH, in [the] favor of your people; / visit [attend-to] me in your salvation,` | Remove vocative O (absent in MT) |
| 50 | `106:4` | `OLV` | `Remember me, Yahweh, when you show favor to your people; / visit me with your salvation,` | `Remember me, Yahweh, with the favor of your people; / visit me with your salvation,` | Clear OLV==ODV L1 collision & verbatim ESV echo |
| 51 | `106:5` | `OLV` | `that I may look upon the prosperity of your chosen ones, / rejoice in the gladness of your nation, / and glory with your inheritance.` | `that I may behold the well-being of your chosen ones, / delight in the joy of your nation, / and exult together with your inheritance.` | Clear near-verbatim ESV echo |
| 52 | `106:6` | `OLV` | `Both we and our fathers have sinned; / we have committed iniquity; we have done wickedness.` | `We have sinned together with our fathers; / we have dealt perversely; we have acted wickedly.` | Clear verbatim ESV 'Both we and our fathers have sinned; we have committed iniquity; we have done wickedness' |
| 53 | `106:6` | `ODV` | `We have sinned just as our ancestors did; / we have done wrong and acted wickedly.` | `We have sinned along with our ancestors; / we have done wrong and lived wickedly.` | Sharpen MT עִם ('along with', solidarity in guilt vs. 'just as') |
| 54 | `106:7` | `OLV` | `Our fathers in Egypt did not perceive your wondrous works; / they did not remember the abundance of your steadfast love, / but rebelled by the sea, at the Sea of Reeds.` | `Our fathers in Egypt gave no heed to your wondrous works; / they did not recall the fullness of your steadfast love, / and rebelled beside the sea—at the Sea of Reeds.` | Clear near-verbatim ESV L2–L3 echo; preserve Sea of Reeds lock |
| 55 | `106:8` | `OLV` | `Yet he saved them for his name’s sake, / that he might make known his mighty power.` | `Yet he delivered them for the sake of his name, / to display his mighty strength.` | Clear verbatim ESV 'Yet he saved them for his name’s sake, that he might make known his mighty power' |
| 56 | `106:9` | `OLV` | `He rebuked the Sea of Reeds, and it became dry; / and he led them through the depths as through a desert.` | `He checked the Sea of Reeds, and it ran dry; / he guided them across the depths as through a wilderness.` | Clear near-verbatim ESV echo; preserve Sea of Reeds lock & plural 'depths' |
| 57 | `106:10` | `OLV` | `So he saved them from the hand of the foe, / and redeemed them from the power of the enemy.` | `Thus he saved them from the hater’s grasp, / and redeemed them from the enemy’s hand.` | Clear verbatim ESV echo; preserve שׂוֹנֵא ('hater') |
| 58 | `106:11` | `OLV` | `The waters covered their adversaries; / not one of them remained.` | `The waters closed over their adversaries; / not a single one remained.` | Clear ESV 'The waters covered their adversaries' echo |
| 59 | `106:12` | `OLV` | `Then they believed his words; / they sang his praise.` | `Then they put trust in his words, / and lifted up his praise in song.` | Clear OAV==OLV L2 collision & verbatim ESV echo |
| 60 | `106:13` | `OLV` | `Yet they soon forgot his works; / they did not wait for his counsel.` | `Yet swiftly they forgot his deeds; / they did not wait upon his counsel.` | Clear OAV==OLV L2 collision & near-verbatim ESV echo |
| 61 | `106:15` | `OLV` | `So he gave them what they asked, / but sent a wasting disease into their soul.` | `So he granted their petition, / yet sent a wasting sickness into their soul.` | Clear ESV L1 echo; preserve בְּנַפְשָׁם ('into their soul') |
| 62 | `106:17` | `OLV` | `The earth opened and swallowed Dathan, / and closed over the company of Abiram.` | `The earth gaped open and swallowed Dathan, / burying the band of Abiram.` | Clear ESV/NASB/CSB echo; vivid poetic diction |
| 63 | `106:19` | `OLV` | `They made a calf at Horeb / and worshiped a molten image.` | `They crafted a calf at Horeb / and bowed before a molten image.` | Clear ESV echo; concrete rendering of וַיִּשְׁתַּחֲווּ |
| 64 | `106:20` | `OLV` | `They exchanged their glory / for the image of an ox that eats grass.` | `They bartered their glory / for the form of an ox grazing on grass.` | Clear near-verbatim ESV L2 echo; preserve MT כְּבוֹדָם ('their glory') |
| 65 | `106:21` | `OLV` | `They forgot God, their savior, / who had done great things in Egypt,` | `They forgot God, their deliverer, / worker of great wonders in Egypt,` | Clear verbatim ESV echo; distinct from ODV |
| 66 | `106:22` | `OLV` | `wondrous works in the land of Ham, / and awesome deeds by the Sea of Reeds.` | `marvels within the land of Ham, / and fearsome deeds beside the Sea of Reeds.` | Clear near-verbatim ESV echo; preserve Sea of Reeds lock |
| 67 | `106:23` | `OLV` | `Therefore he declared he would destroy them— / had not Moses, his chosen one, stood in the breach before him / to turn back his fury from destroying them.` | `Therefore he spoke of destroying them— / had not Moses, his chosen one, taken his stand in the breach / to deflect his wrath from wiping them out.` | Clear near-verbatim ESV echo; retain siege-breach imagery |
| 68 | `106:24` | `OLV` | `Then they despised the pleasant land; / they had no faith in his promise.` | `Then they scorned the land of delight; / they refused to trust his word.` | Clear near-verbatim ESV echo; mirror אֶרֶץ חֶמְדָּה |
| 69 | `106:26` | `OLV` | `Therefore he raised his hand and swore to them / that he would make them fall in the wilderness,` | `So he lifted his hand in an oath against them, / to bring them down in the wilderness,` | Clear verbatim ESV echo; faithful to לָהֶם & לְהַפִּיל |
| 70 | `106:27` | `OLV` | `and would make their offspring fall among the nations, / and scatter them throughout the lands.` | `and to bring their offspring low among the nations, / scattering them across the lands.` | Clear near-verbatim ESV echo |
| 71 | `106:28` | `OLV` | `Then they yoked themselves to the Baal of Peor, / and ate sacrifices offered to the dead.` | `Then they bound themselves to Baal of Peor, / and partook of sacrifices to the dead.` | Clear verbatim ESV echo |
| 72 | `106:29` | `OLV` | `They provoked him to anger with their deeds, / and a plague broke out among them.` | `They stirred his anger by their deeds, / and a plague burst out among them.` | Clear ESV 'plague broke out among them' echo; honor וַתִּפְרָץ |
| 73 | `106:30` | `OLV` | `Then Phinehas stood up and intervened, / and the plague was stayed.` | `Then Phinehas stood up and executed judgment, / and the plague was checked.` | Clear verbatim ESV echo; honor וַיְפַלֵּל & וַתֵּעָצַר |
| 74 | `106:31` | `OAV` | `And it was reckoned to him for righteousness, / to generation and generation unto everlasting.` | `And it was reckoned to him for righteousness, / to generation and generation to everlasting.` | Clear OAV 'unto' archaism |
| 75 | `106:31` | `OLV` | `And that was counted to him as righteousness, / from generation to generation forever.` | `And it was reckoned to him as righteousness, / for every generation without end.` | Clear verbatim ESV echo; echo Gen 15:6 / Rom 4:3 'reckoned' |
| 76 | `106:33` | `OLV` | `for they embittered his spirit, / and he spoke rashly with his lips.` | `because they soured his spirit in rebellion, / and he uttered rash words with his lips.` | Clear OAV==OLV L1 collision & ESV L2 echo; reflect מָרָה & בָּטָא |
| 77 | `106:34` | `OLV` | `They did not destroy the peoples / as Yahweh had commanded them,` | `They failed to wipe out the peoples / concerning whom Yahweh had spoken to them,` | Clear OAV==OLV L1 collision & ESV echo; exact for MT אֲשֶׁר אָמַר יְהוָה לָהֶם |
| 78 | `106:35` | `ODV` | `instead, they mingled with those nations / and adopted their customs.` | `instead, they mixed with those nations / and took up their ways.` | Clear near-verbatim NIV 'mingled with the nations and adopted their customs' echo |
| 79 | `106:36` | `OLV` | `They served their idols, / which became a snare to them.` | `They served their carved images, / and these became their snare.` | Clear verbatim ESV 'They served their idols, which became a snare to them' |
| 80 | `106:37` | `OLV` | `They sacrificed their sons / and their daughters to demons;` | `They offered up their sons / and their daughters to demons;` | Clear verbatim ESV/NIV/NASB/CSB 'sacrificed their sons and their daughters to demons' |
| 81 | `106:38` | `OLV` | `they poured out innocent blood, / the blood of their sons and their daughters, / whom they sacrificed to the idols of Canaan, / and the land was polluted with blood.` | `they spilled innocent blood— / the blood of their sons and daughters, / sacrificed to Canaan’s idols— / and the land was defiled with bloodshed.` | Clear near-verbatim ESV echo & OLV==ODV L2 collision; remove unstated 'own' & preserve plural בַּדָּמִים |
| 82 | `106:39` | `OLV` | `Thus they became unclean by their acts, / and played the harlot in their deeds.` | `So they grew defiled through their works, / and turned unfaithful in their doings.` | Clear ESV L1 & KJV/NASB L2 ('played the harlot') echoes |
| 83 | `106:40` | `OLV` | `Then the anger of Yahweh burned against his people, / and he abhorred his inheritance.` | `Then Yahweh’s anger burned against his people, / and he loathed his own inheritance.` | Clear OAV==OLV L2 collision & ESV echo; preserve אַף = anger hard lock |
| 84 | `106:41` | `OLV` | `He gave them into the hand of the nations, / so that those who hated them ruled over them.` | `He handed them over to the nations, / and their haters held sway over them.` | Clear verbatim ESV echo |
| 85 | `106:42` | `OLV` | `Their enemies oppressed them, / and they were brought into subjection under their power.` | `Their foes pressed hard upon them, / and they were humbled beneath their hand.` | Clear verbatim ESV echo; honor לָחַץ, כָּנַע & יָדָם |
| 86 | `106:43` | `OLV` | `Many times he delivered them, / but they were rebellious in their purposes / and were brought low through their iniquity.` | `Repeatedly he delivered them, / yet they rebelled through their own plans / and were laid low by their iniquity.` | Clear verbatim ESV echo; distinct from ODV |
| 87 | `106:44` | `OLV` | `Nevertheless, he looked upon their distress, / when he heard their cry.` | `Still he took regard for their distress, / as he heard their piercing plea.` | Clear verbatim ESV echo; honor רִנָּתָם |
| 88 | `106:45` | `OLV` | `For their sake he remembered his covenant, / and relented according to the abundance of his acts of steadfast love.` | `For their sake he called his covenant to mind, / and relented in the abundance of his acts of steadfast love.` | Clear OLV==ODV L1 collision & ESV echo; preserve Qere 'acts of steadfast love' |
| 89 | `106:47` | `OAV` | `Save us, O YHWH our God, / and gather us from the nations, / to give-thanks to [the] name of your holiness, / to glory [boast] in your praise.` | `Save us, YHWH our God, / and gather us from the nations, / to give-thanks to [the] name of your holiness, / to glory [boast] in your praise.` | Remove vocative O (absent in MT) |
| 90 | `106:47` | `OLV` | `Save us, O Yahweh our God, / and gather us from among the nations, / that we may give thanks to your holy name / and triumph in your praise.` | `Save us, Yahweh our God, / and gather us from among the nations, / that we may give thanks to your holy name / and triumph in your praise.` | Remove vocative O; keep continuity with locked 1CH 16:35 & MT Ps variants |
| 91 | `106:47` | `ODV` | `Save us, Yahweh our God, / and gather us back from among the nations, / so that we may give thanks to your holy name / and rejoice in praising you.` | `Rescue us, Yahweh our God, / and gather us back from among the nations, / so that we may give thanks to your holy name / and rejoice in praising you.` | Clear OLV==ODV L1 collision after vocative O removal; vivid contemporary rendering of הוֹשִׁיעֵנוּ |
| 92 | `106:48` | `ODV` | `Blessed be Yahweh, the God of Israel, / from eternity past to eternity future! / And let all the people say, “Amen!” / Hallelujah!` | `May Yahweh, the God of Israel, be blessed / from eternity past to eternity future! / Then let all the people respond, “Amen!” / Hallelujah!` | Clear OLV==ODV L1 & L3 collisions; harmonize Book IV Closing Doxology with 41:14 & 89:53 ODV |

---

## 4. Post-Edit Automated Verification

- **`verify_wisdom.verify_range("PSA", range(105, 107))`:**
  ```text
  {'book': 'PSA', 'chapters': 2, 'verses': 93,
   'issues': ['PSA 105: missing auditor_model', 'PSA 106: missing auditor_model'],
   'warnings': [], 'info': [],
   'h3068': 14, 'h3069': 0, 'h3050': 3,
   'oav_yhwh': 14, 'olv_yahweh': 14, 'odv_yahweh': 14,
   'poetry': 93, 'sheol_ok': 0,
   'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `ch_105.json`: `auditor_model=''`, `errs=[]`, `warns=[]`
  - `ch_106.json`: `auditor_model=''`, `errs=[]`, `warns=[]`
- **Pass 2A Apparatus Integrity Check:** `10/10` exact substrings verified present in `exegetical_note` across `ch_105.json` (`105:3, 5, 15`) and `ch_106.json` (`106:1, 5, 6, 7, 43, 47 [2×]`).
- **Hard-Lock & Hygiene Diagnostics (`diag_b19.py` + `verify_all_b19.py`):**
  - `0` vocative `O`s across all 3 tiers; `0` `shall`s; `0` `lest`s; `0` archaisms; `0` contractions; `0` ASCII quotes; `100%` balanced curly quotes; `0` single `[...]` in `OLV`/`ODV`; `0` `*`/`_`; `0` real doubled words (the `4` regex hits in `exegetical_note` at `105:3, 44; 106:47, 48` are adjacent Hebrew consonants split by niqqud).
  - `3/3` Ketiv/Qere locks (`105:18, 105:28, 106:45`), `3/3` `H3050` locks (`105:45; 106:1; 106:48`), `106:40` `אַף` = *anger* across all 3 tiers, and `93/93` exact `l_oav == l_olv == l_odv >= 2` poetic line parity verified.
  - Short-verse word ratios checked across all edited verses; no trimming required (all concise, faithful poetic lines).
