# Pass 2B — Literary, Clean-Room & Register Audit Report: Numbers 31–36 (`NUM 31–36`)

> **Batch:** **FINAL Pass 2B of the Book of Numbers** — `ch_31.json`–`ch_36.json` (`6` chapters, **`228` verses**, **`2,693` WLC tokens**)
> **Governance:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_25_36.md`, `exports/audit/OT_NUM_31_36_fidelity_audit.md` (all 12 Pass 2A fixes preserved 100%)
> **Pass Status:** **PASS — `0` errors, `0` warnings** (`export_bible.audit_ot_chapter('NUM', ch, src_ch, tr_ch)` for `ch = 31..36`)
> **Edits Applied:** **`49` surgical edits** (**`45` `OLV`**, **`4` `ODV`**, `0` `OAV`) across all 6 chapters (`ch_31`: 12, `ch_32`: 18, `ch_33`: 7, `ch_34`: 2, `ch_35`: 8, `ch_36`: 2)
> **`auditor_model` Stamp:** Preserved as **`""`** across all 6 chapters (reserved for Pass 3)
> **Scope Safety:** Only `translations/ot/NUM/ch_31.json`–`ch_36.json` and this report were modified/created. `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`, and `glossary_pentateuch.json` were untouched.

---

## 1. Per-Chapter Edit Count & Automated Gate Summary

| Chapter | Verses | WLC Tokens | `OLV` Edits | `ODV` Edits | Total Edits | `H3068` (`OAV`/`OLV`/`ODV`) | `H113` (`my lord`) | `H430` (`gods`) | Double Curly `“/”` | Word Ratio (min–max) | `audit_ot_chapter` | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 31`** | 54 | 677 | 11 | 1 | **12** | `23` (`23/23/23`) | 0 | 0 | `18 / 18` | `1.00–3.29` | `0 err, 0 warn` | `""` |
| **`NUM 32`** | 42 | 555 | 16 | 2 | **18** | `18` (`18/18/18`) | **2** (`vv. 25, 27`) | 0 | `24 / 24` | `0.89–2.89` | `0 err, 0 warn` | `""` |
| **`NUM 33`** | 56 | 464 | 7 | 0 | **7** | `5` (`5/5/5`) | 0 | **1** (`33:4`) | `3 / 3` | `1.07–2.83` | `0 err, 0 warn` | `""` |
| **`NUM 34`** | 29 | 303 | 2 | 0 | **2** | `4` (`4/4/4`) | 0 | 0 | `9 / 9` | `1.00–2.75` | `0 err, 0 warn` | `""` |
| **`NUM 35`** | 34 | 482 | 7 | 1 | **8** | `3` (`3/3/3`) | 0 | 0 | `6 / 6` | `1.00–3.10` | `0 err, 0 warn` | `""` |
| **`NUM 36`** | 13 | 212 | 2 | 0 | **2** | `6` (`6/6/6`) | **2** (`v. 2` bis) | 0 | `6 / 6` | `1.11–2.81` | `0 err, 0 warn` | `""` |
| **TOTAL** | **228** | **2,693** | **45** | **4** | **49** | **`59` (`59/59/59`)** | **4** | **1** | **`66 / 66`** | **`0.89–3.29`** | **`0 err, 0 warn`** | **`""`** |

### Independent Charter, Clean-Room & Lock Verification (All `0` Violations)
- **Speech-intro harmonization:** All 4 residual `, saying:` / `, saying,` markers in `OLV` (`31:3`, `32:10`, `34:13`, `36:5`) removed (**`0` remaining in `OLV`/`ODV` across `NUM 13–36`**). All five 5-token intros (`31:1, 25; 34:1, 16; 35:9`) confirmed locked at `5` words (`Then Yahweh spoke/said to Moses:`), harmonized with `NUM 13–30` & `LEV 22–27`.
- **Register clutter in `OLV`/`ODV`:** **`0`** remaining occurrences of `thereby`, `in the midst of`, `so as to`, `exceedingly`, `Moreover`, `Now therefore`, `Look,`, `indeed`, `Nevertheless`, `wholly followed`, or `saying[:,]` (note `OAV` retains hyper-literal `exceedingly` in `32:1` and `in [the] midst of` in `33:8; 35:34` strictly as analytical glosses).
- **Formatting & quote gates:** `0` all-caps `LORD`; `0` single square brackets `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes (`'`/`"`) across all tiers & `exegetical_note`; `100%` balanced double curly quotes (`66/66`, valid nesting depth `0..1`) and nested single curly quotes (`32:11–12`, `35:10–34`, `36:6–9`); `0` stray markdown (`*`/`_`) across all tiers & notes; `0` `\bshall\b` and `0` English contractions in `ODV`; `0` doubled adjacent words; `0` poetic verses / `\n` breaks; non-empty `exegetical_note` on all `228/228` verses.
- **Pass 2A hard locks preserved 100%:** `H3068` (`59/59/59`), `32:25, 27; 36:2` lowercase `my lord`, `33:4` lowercase `gods`, `32:7` & `34:4` Ketiv/Qere documented, `31:19, 20, 23` `purify`/`purified`, `31:32, 36, 37` `OLV` `flocks`, `31:49` `of us`, `32:22, 29` `subdued`, `32:23` `sinned`, `32:32` `on this side of the Jordan`, `33:48–50` lowercase **`on the plains of Moab`** (harmonized with `NUM 22:1; 26:3, 63; 31:12; 35:1; 36:13`!), all 42 stations locked, `35:4–5` `1,000`/`2,000` cubits, `גֹּאֵל הַדָּם` `avenger of blood` (`7/7`), `35:31–32` `ransom`, `35:33` `pollute`, `36:4` `the Jubilee`, `36:11` exact MT daughter order (`Mahlah, Tirzah, Hoglah, Milcah, and Noah`).

---

## 2. Itemized Surgical Edits (`49` Replacements)

### `NUM 31` (`ch_31.json` — `12` edits: `11 OLV`, `1 ODV`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 1 | `31:2` | `OLV` | Clean-Room (ESV/NRSV echo) | `“Avenge the people of Israel on the Midianites; afterward you shall be gathered to your people.”` | `“Take vengeance for the people of Israel against the Midianites; afterward you shall be gathered to your people.”` |
| 2 | `31:3` | `OLV` | Speech-Intro + Clean-Room | `So Moses spoke to the people, saying, “Arm men from among you for the war, to go against Midian and execute the vengeance of Yahweh on Midian.` | `So Moses spoke to the people: “Equip men from your ranks for battle, to march against Midian and deliver Yahweh’s vengeance on Midian.` |
| 3 | `31:3` | `ODV` | Clean-Room (NIV `carry out` echo) | `So Moses told the people, “Equip men from among you for battle to march against Midian and carry out Yahweh’s vengeance on them.` | `So Moses told the people, “Equip men from your ranks for battle to march against Midian and inflict Yahweh’s vengeance on them.` |
| 4 | `31:5` | `OLV` | Cadence / Active Order (ESV echo) | `So out of the thousands of Israel were provided a thousand from each tribe, twelve thousand armed for war.` | `So a thousand from each tribe were selected out of the thousands of Israel—twelve thousand armed for war.` |
| 5 | `31:16` | `OLV` | Register (`Look,`) + Clean-Room | `Look, these very women, on the counsel of Balaam, caused the people of Israel to act treacherously against Yahweh in the matter of Peor, so that the plague came upon the congregation of Yahweh.` | `These very women, following Balaam’s counsel, led the people of Israel to commit treachery against Yahweh in the affair of Peor, and so the plague broke out in Yahweh’s congregation.` |
| 6 | `31:17` | `OLV` | Register (`Now therefore`) + Clean-Room | `Now therefore, kill every male among the little ones, and kill every woman who has known a man by lying with him.` | `So now kill every male among the little ones, and kill every woman who has known a man in bed.` |
| 7 | `31:18` | `OLV` | Clean-Room (ESV/NRSV echo) | `But all the young girls who have not known a man by lying with him, keep alive for yourselves.` | `But spare for yourselves all the young girls who have not known a man in bed.` |
| 8 | `31:23` | `OLV` | Register (`Nevertheless`) + Cadence | `everything that can stand the fire, you shall pass through the fire, and it shall be clean. Nevertheless, it shall also be purified with the water of cleansing. And whatever cannot stand the fire, you shall pass through the water.` | `everything that can endure fire you shall pass through the fire, and it shall be clean; still, it must also be purified with the water of cleansing. Everything that cannot endure fire you shall pass through the water.` |
| 9 | `31:35` | `OLV` | Clean-Room (ESV/NRSV echo) | `and of human beings, of the women who had not known a man by lying with him, thirty-two thousand persons in all.` | `and of human beings—women who had not known a man in bed—thirty-two thousand persons in total.` |
| 10 | `31:48` | `OLV` | Register (`came near`) + Cadence | `Then the officers who were over the thousands of the army, the commanders of thousands and the commanders of hundreds, came near to Moses` | `Then the officers over the army’s divisions, the commanders of thousands and the commanders of hundreds, approached Moses` |
| 11 | `31:50` | `OLV` | Cadence / Punctuation | `So we have brought Yahweh’s offering, what each man found, articles of gold, armlets and bracelets, signet rings, earrings, and beads, to make atonement for ourselves before Yahweh.”` | `So we have brought Yahweh’s offering—the gold articles each man found: armlets, bracelets, signet rings, earrings, and beads—to make atonement for ourselves before Yahweh.”` |
| 12 | `31:53` | `OLV` | WLC Fidelity (drop added `For`) | `For the men of the army had taken plunder, each man for himself.` | `Each of the men of the army had taken plunder for himself.` |

### `NUM 32` (`ch_32.json` — `18` edits: `16 OLV`, `2 ODV`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 13 | `32:1` | `OLV` | Register (`indeed`) + Clean-Room | `Now the people of Reuben and the people of Gad had a very large number of livestock. And they saw the land of Jazer and the land of Gilead, and indeed, the place was a place for livestock.` | `Now the people of Reuben and the people of Gad held an immense number of livestock. When they saw the land of Jazer and the land of Gilead, it was well suited for livestock.` |
| 14 | `32:4` | `OLV` | Clean-Room / Harmonization | `the land that Yahweh struck down before the congregation of Israel is a land for livestock, and your servants have livestock.”` | `the land that Yahweh struck down before the congregation of Israel is suited for livestock, and your servants have livestock.”` |
| 15 | `32:10` | `OLV` | Speech-Intro + Register (`kindled`) | `And the anger of Yahweh was kindled on that day, and he swore, saying:` | `So Yahweh’s anger burned that day, and he swore this oath:` |
| 16 | `32:11` | `OLV` | Harmonize `NUM 14:24` + Clean-Room | `‘Surely none of the men who came up out of Egypt, from twenty years old and upward, shall see the land that I swore to give to Abraham, to Isaac, and to Jacob, because they have not wholly followed me—` | `‘Surely none of the men who came up from Egypt, from twenty years old and upward, shall see the land that I swore to Abraham, Isaac, and Jacob, because they have not followed me fully—` |
| 17 | `32:12` | `OLV` | Harmonize `NUM 14:24` + Clean-Room | `none except Caleb son of Jephunneh the Kenizzite and Joshua son of Nun, for they have wholly followed Yahweh.’` | `none except Caleb son of Jephunneh the Kenizzite and Joshua son of Nun, for they have followed Yahweh fully.’` |
| 18 | `32:13` | `OLV` | Register (`kindled`) + Clean-Room | `And the anger of Yahweh was kindled against Israel, and he made them wander in the wilderness forty years, until all the generation that had done evil in the sight of Yahweh was gone.` | `Yahweh’s anger burned against Israel, and he kept them wandering in the wilderness for forty years, until that entire generation who had done evil in Yahweh’s sight had passed away.` |
| 19 | `32:14` | `OLV` | Register (`look,`) + Cadence | `And look, you have risen in your fathers’ place, a brood of sinful men, to increase still more the fierce anger of Yahweh against Israel!` | `And now you have risen in your fathers’ place, a brood of sinful men, to heap still more upon Yahweh’s fierce anger against Israel!` |
| 20 | `32:14` | `ODV` | Clean-Room (`תַּרְבּוּת` hapax) | `And now here you are, stepping into your fathers’ shoes as a brood of sinful men, only adding even more to Yahweh’s fierce anger against Israel!` | `And now here you are, stepping into your fathers’ shoes as a fresh breed of sinners, only adding even more to Yahweh’s fierce anger against Israel!` |
| 21 | `32:16` | `OLV` | Register (`came near`) | `Then they came near to him and said, “We will build sheepfolds here for our livestock, and cities for our little ones,` | `Then they approached him and said, “We will build sheepfolds here for our livestock and towns for our little ones,` |
| 22 | `32:19` | `OLV` | Clean-Room (ESV/NRSV echo) | `For we will not inherit with them on the other side of the Jordan and beyond, because our inheritance has come to us on this side of the Jordan to the east.”` | `For we will not inherit with them across the Jordan and farther on, because our inheritance has fallen to us on this side of the Jordan to the east.”` |
| 23 | `32:21` | `OLV` | Register (`from before`) + Readability | `and every armed man of you passes over the Jordan before Yahweh, until he has driven out his enemies from before him` | `and every armed man among you crosses the Jordan before Yahweh until he drives his enemies out ahead of him,` |
| 24 | `32:23` | `OLV` | Register (`look,`) + Cadence | `But if you will not do so, look, you have sinned against Yahweh, and be sure your sin will find you out.` | `But if you fail to do so, you have sinned against Yahweh, and know that your sin will find you out.` |
| 25 | `32:23` | `ODV` | Clean-Room / Idiomatic Freshness | `However, if you fail to do this, you will have sinned against Yahweh, and you can be certain that your sin will find you out.` | `However, if you fail to do this, you will have sinned against Yahweh, and you can be certain your sin will catch up with you.` |
| 26 | `32:27` | `OLV` | Register (`pass over` → `cross over`) | `but your servants will pass over, every man who is armed for war, before Yahweh to battle, as my lord orders.”` | `but your servants will cross over, every man armed for war, before Yahweh to battle, as my lord orders.”` |
| 27 | `32:29` | `OLV` | Register (`pass ... over` → `cross`) | `And Moses said to them, “If the people of Gad and the people of Reuben, every man who is armed to battle before Yahweh, will pass with you over the Jordan and the land shall be subdued before you, then you shall give them the land of Gilead for a possession.` | `And Moses said to them, “If the people of Gad and the people of Reuben, every man armed for battle before Yahweh, cross the Jordan with you and the land is subdued before you, then you shall give them the land of Gilead as a possession.` |
| 28 | `32:30` | `OLV` | Register (`pass over` → `cross over`) | `However, if they will not pass over with you armed, they shall have possessions among you in the land of Canaan.”` | `However, if they refuse to cross over armed with you, they shall receive possessions among you in the land of Canaan.”` |
| 29 | `32:32` | `OLV` | Register (`pass over` → `cross over`) | `We will pass over armed before Yahweh into the land of Canaan, and the possession of our inheritance shall remain with us on this side of the Jordan.”` | `We will cross over armed before Yahweh into the land of Canaan, and the possession of our inheritance shall remain with us on this side of the Jordan.”` |
| 30 | `32:33` | `OLV` | Cadence / Clean-Room | `So Moses gave to them—to the people of Gad and to the people of Reuben and to the half-tribe of Manasseh son of Joseph—the kingdom of Sihon king of the Amorites and the kingdom of Og king of Bashan, the land and its cities with their territories, the cities of the land all around.` | `So Moses gave them—the people of Gad, the people of Reuben, and the half-tribe of Manasseh son of Joseph—the kingdom of Sihon king of the Amorites and the kingdom of Og king of Bashan: the land with its cities and their borders, the cities of the region all around.` |

### `NUM 33` (`ch_33.json` — `7` edits: `7 OLV`, `0 ODV`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 31 | `33:8` | `OLV` | Register (`in the midst of`) + Harmonize `EXO 14:22, 29` | `They set out from before Hahiroth and passed through the midst of the sea into the wilderness; they went a three days’ journey in the Wilderness of Etham and camped at Marah.` | `They set out from before Hahiroth and passed through the heart of the sea into the wilderness; they traveled three days through the Wilderness of Etham and camped at Marah.` |
| 32 | `33:48` | `OLV` | Cross-Chapter Preposition Lock | `They set out from the Mountains of Abarim and camped in the plains of Moab by the Jordan at Jericho.` | `They set out from the Mountains of Abarim and camped on the plains of Moab by the Jordan at Jericho.` |
| 33 | `33:49` | `OLV` | Cross-Chapter Preposition Lock | `They camped by the Jordan from Beth-jeshimoth as far as Abel-shittim in the plains of Moab.` | `They camped by the Jordan from Beth-jeshimoth as far as Abel-shittim on the plains of Moab.` |
| 34 | `33:50` | `OLV` | Cross-Chapter Preposition + Intro | `And Yahweh spoke to Moses in the plains of Moab by the Jordan at Jericho:` | `Then Yahweh spoke to Moses on the plains of Moab by the Jordan at Jericho:` |
| 35 | `33:52` | `OLV` | Register (`from before you`) | `you shall drive out all the inhabitants of the land from before you, destroy all their figured stones, destroy all their cast metal images, and demolish all their high places.` | `you shall drive out all the inhabitants of the land ahead of you, destroy all their figured stones, destroy all their cast metal images, and demolish all their high places.` |
| 36 | `33:55` | `OLV` | Register (`from before`) + `NUM 25:17` `harass` | `But if you do not drive out the inhabitants of the land from before you, then those of them whom you let remain shall become barbs in your eyes and thorns in your sides, and they shall trouble you in the land where you live.` | `But if you do not drive out the inhabitants of the land ahead of you, those whom you allow to remain will become barbs in your eyes and thorns in your sides, and they will harass you in the land where you live.` |
| 37 | `33:56` | `OLV` | Cadence / Clean-Room | `And just as I planned to do to them, so I will do to you.”` | `And what I planned to do to them, I will do to you.”` |

### `NUM 34` (`ch_34.json` — `2` edits: `2 OLV`, `0 ODV`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 38 | `34:13` | `OLV` | Speech-Intro Harmonization | `So Moses commanded the people of Israel, saying: “This is the land that you shall inherit by lot, which Yahweh has commanded to give to the nine tribes and the half-tribe.` | `So Moses commanded the people of Israel: “This is the land that you shall inherit by lot, which Yahweh has commanded to give to the nine tribes and the half-tribe.` |
| 39 | `34:15` | `OLV` | Directional Clarity / Clean-Room | `The two tribes and the half-tribe have received their inheritance beyond the Jordan at Jericho, eastward, toward the sunrise.”` | `The two tribes and the half-tribe have received their inheritance across the Jordan at Jericho, eastward toward the sunrise.”` |

### `NUM 35` (`ch_35.json` — `8` edits: `7 OLV`, `1 ODV`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 40 | `35:14` | `OLV` | Directional Clarity | `You shall give three cities beyond the Jordan, and three cities you shall give in the land of Canaan; they shall be cities of refuge.` | `Designate three cities east of the Jordan and three cities in the land of Canaan; they shall be cities of refuge.` |
| 41 | `35:27` | `OLV` | Register / Legal Clarity (`אֵין לוֹ דָּם`) | `and the avenger of blood finds him outside the boundary of his city of refuge, and the avenger of blood kills the manslayer, he shall not be guilty of blood.` | `and the avenger of blood finds him outside the boundary of his city of refuge and kills the manslayer, the avenger incurs no bloodguilt.` |
| 42 | `35:29` | `OLV` | Clean-Room (ESV echo) + Cadence | `These things shall be for you a statute of judgment throughout your generations in all your dwellings.` | `These shall serve you as a binding legal statute throughout your generations, wherever you live.` |
| 43 | `35:30` | `OLV` | Register / Clean-Room | `If anyone kills a person, the murderer shall be put to death on the evidence of witnesses; but no single witness shall testify against any person to put him to death.` | `Whenever someone kills a person, the murderer shall be put to death on the testimony of witnesses; a single witness may not testify to condemn anyone to death.` |
| 44 | `35:31` | `OLV` | Register (`Moreover` / `guilty of death`) | `Moreover, you shall accept no ransom for the life of a murderer who is guilty of death, for he shall surely be put to death.` | `You shall accept no ransom for the life of a murderer who deserves to die; he shall surely be put to death.` |
| 45 | `35:32` | `OLV` | Cadence (`dwell` → `live`) | `And you shall accept no ransom for one who has fled to his city of refuge, allowing him to return to dwell in the land before the death of the priest.` | `Nor shall you accept a ransom for one who has fled to his city of refuge, so that he may return to live in the land before the death of the priest.` |
| 46 | `35:34` | `OLV` | Register (`in the midst of` ×2) + Harmonize `EXO 25:8; LEV 26:11` | `You shall not defile the land in which you dwell, in the midst of which I dwell; for I, Yahweh, dwell in the midst of the people of Israel.’”` | `You shall not defile the land where you live, where I myself dwell; for I, Yahweh, dwell among the people of Israel.’”` |
| 47 | `35:34` | `ODV` | Register (`in the midst of`) + Harmonize `EXO 25:8; 29:45; NUM 5:3` | `Do not defile the land where you live and where I dwell, for I, Yahweh, dwell in the midst of the Israelites.’”` | `Do not defile the land where you live and where I dwell, for I, Yahweh, dwell among the Israelites.’”` |

### `NUM 36` (`ch_36.json` — `2` edits: `2 OLV`, `0 ODV`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 48 | `36:5` | `OLV` | Speech-Intro Harmonization | `Then Moses commanded the people of Israel at the word of Yahweh, saying, “The tribe of the sons of Joseph speaks rightly.` | `Then Moses commanded the people of Israel at Yahweh’s word: “The tribe of the sons of Joseph speaks rightly.` |
| 49 | `36:6` | `OLV` | Clean-Room (ESV/NIV/NRSV echo) | `This is what Yahweh has commanded concerning the daughters of Zelophehad: ‘Let them marry whomever they think best; only they shall marry within a clan of their father’s tribe.` | `This is what Yahweh has commanded concerning the daughters of Zelophehad: ‘Let them marry whoever seems good to them, provided they marry within a clan of their father’s tribe.` |

---

## 3. Notable Restraints & Cross-Book Harmonizations Preserved

- **`31:30, 47` `OLV` (`keep guard over`):** Retained to match `NUM 1:53; 3:28; 8:26; 18:4–5`.
- **`32:11` `OLV` (`from twenty years old and upward`):** Retained to match `NUM 1:3; 26:2`.
- **`32:23` `OLV` (`find you out`):** Retained as the iconic literary idiom while refreshing `ODV` to `catch up with you`.
- **`36:7, 9` `OLV`/`ODV` (`hold fast`):** Retained to harmonize with `DEU 4:4` (while `GEN 2:24` uses `cling to` and `36:7` `exegetical_note` documents both nuances).
- **`36:13` `OLV`/`ODV`:** Closing colophon cleanly mirrors `LEV 27:34` (`These are the commandments [and the ordinances] that Yahweh commanded [through] Moses for the people of Israel...`).

---

## 4. Final Sign-Off (Pass 2B — Numbers Complete!)

- **Numbers 31–36 Pass 2B Status:** **PASS — `0` errors, `0` warnings** across all 6 chapters (`228` verses, `2,693` WLC tokens).
- **Book of Numbers Pass 2B Milestone:** With this report, **Pass 2B of the entire Book of Numbers (`ch_01`–`ch_36`, 1,289 verses) is complete!**
- **`auditor_model`:** Confirmed **`""`** across `ch_31.json`–`ch_36.json` (ready for Pass 3 final stamp).
