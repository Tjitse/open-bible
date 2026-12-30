# Wave N1 Pass 2B — Literary, Clean-Room & Register Audit: Numbers 7–12

- **Corpus / Scope:** Numbers 7–12 (`NUM 07–12`, **6 chapters, 225 verses, 2,914 WLC tokens**)
- **Files Audited:** `json/ot/NUM/ch_07.json` – `ch_12.json`
- **Governance:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/NUM/brief_01_12.md`, `data/ot/glossary_pentateuch.json` (146 locked entries)
- **Prior Pass Preserved:** `exports/audit/OT_NUM_07_12_fidelity_audit.md` — **all 5 Pass 2A `exegetical_note` fixes verified intact** (`9:10`, `10:1`, `11:25`, `12:1`, `12:13`)
- **Translator Model (preserved):** `Gemini Neon (XHigh)`
- **`auditor_model` Status:** Left empty (`""`) pending Pass 3 completion
- **Automated Gate Result (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`ch_07`–`ch_12`)
- **Surgical Edits Applied:** **35 edits total** across `NUM 07–11` (**`1 OAV`, `32 OLV`, `2 ODV`, `0 exegetical_note`**; `0` edits to `NUM 12`, which was already crisp, clean-room, and soaring)

---

## 1. Edit Summary by Chapter & Tier

| Chapter | Verses | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | Summary of Surgical Improvements |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`NUM 07`** | 89 | 0 | 8 | 0 | 0 | **8** | Clean-room ESV break (`7:1, 5, 84, 89`); double-relative cleanup (`7:2`); exact `אָמַר` + drop redundant `saying` (`7:4`); `cattle` → `livestock` semantic accuracy (`7:87–88`); 12-day template `7:12–83` preserved 100% harmonized |
| **`NUM 08`** | 26 | 0 | 7 | 0 | 0 | **7** | Major clean-room ESV breaks across Menorah & Levitical consecration (`8:2, 3, 4, 7, 19`); smooths `according to all that` (`8:20`); `in keeping guard duty` → `to keep guard duty` (`8:26`) |
| **`NUM 09`** | 23 | 0 | 8 | 0 | 0 | **8** | Comprehensive clean-room ESV breaks across Second Passover (`9:6–8, 10–14`); removes unstated `touching` (`9:6–7, 10`); applies exact `מֵעַמֶּיהָ` = `kin` (`9:13`) |
| **`NUM 10`** | 36 | 1 | 4 | 1 | 0 | **6** | Breaks `camps encamped` jingle (`10:5–6`); breaks ESV echo (`10:8`); **Ark Song `10:35` (`OAV`/`OLV`/`ODV`)** restores active Qal `יָפֻצוּ` (`scatter`) & breaks verbatim KJV/ESV echo while preserving `4/4/4` line parity |
| **`NUM 11`** | 35 | 0 | 5 | 1 | 0 | **6** | Removes redundant `saying,` (`11:13, 18, 20 OLV` & `11:20 ODV`); eliminates archaism `round about` (`11:24`); replaces `Would that` & breaks ESV echo (`11:29`) |
| **`NUM 12`** | 16 | 0 | 0 | 0 | 0 | **0** | Clean, soaring, original across narrative & Oracle `12:6–8`; K/Q `12:3`, `skin disease` 2× `12:10`, `my lord` `12:11`, `O God` `12:13`, and Pass 2A fixes all preserved |
| **TOTAL** | **225** | **1** | **32** | **2** | **0** | **35** | **`0 errors, 0 warnings` across `ch_07..12`** |

---

## 2. Itemized Surgical Edits (`35` Edits)

### 2.1 `NUM 07` (`translations/ot/NUM/ch_07.json`) — 8 Edits (`8 OLV`)
- **`7:1` (`OLV`):** `On the day when Moses finished` → `On the day Moses finished` *(tighter cadence; trims ESV opening echo `On the day when Moses`)*
- **`7:2` (`OLV`):** `those who were in charge of the ones who had been listed.` → `the men in charge of those who had been listed.` *(removes clunky double relative `those who ... the ones who`)*
- **`7:4` (`OLV`):** `Then Yahweh spoke to Moses, saying:` → `Then Yahweh said to Moses:` *(lexical precision: Hebrew `וַיֹּאמֶר` is `אָמַר` `H559`, not `דָּבַר`; drops redundant `, saying:`; ratio **`5/5 = 1.00`**)*
- **`7:5` (`OLV`):** `“Accept them from them, that they may be used in doing the service of the tent of meeting; and give them to the Levites, to each man according to his service.”` → `“Receive these from them for the service of the tent of meeting, and give them to the Levites, to each according to his service.”` *(eliminates 24-word verbatim ESV echo and awkward `them from them`, keeping locked `service` 2×)*
- **`7:84` (`OLV`):** `on the day when it was anointed,` → `on the day it was anointed,` *(harmonizes with `7:1` and `7:10`, breaks ESV echo)*
- **`7:87` (`OLV`):** `all the cattle for the burnt offering were` → `all the livestock for the burnt offering were` *(avoids labeling rams/lambs/goats `cattle` in `OLV`; `OAV` retains literal `cattle` for `בָּקָר` `H1241`)*
- **`7:88` (`OLV`):** `and all the cattle for the sacrifice of peace offerings were` → `and all the livestock for the sacrifice of peace offerings were` *(harmonizes with `7:87 OLV`)*
- **`7:89` (`OLV`):** `And when Moses went into the tent of meeting to speak with him, he heard the voice speaking to him from above the atonement cover that was on the ark of the testimony, from between the two cherubim; and he spoke to him.` → `When Moses entered the tent of meeting to speak with him, he heard the voice speaking to him from above the atonement cover on the ark of the testimony, from between the two cherubim; and he spoke to him.` *(breaks 9-word ESV opening echo, trims filler `that was`; preserves `atonement cover` lock and `0× Yahweh` in MT)*

### 2.2 `NUM 08` (`translations/ot/NUM/ch_08.json`) — 7 Edits (`7 OLV`)
- **`8:2` (`OLV`):** `“Speak to Aaron and say to him, ‘When you set up the lamps, the seven lamps shall give light in front of the lampstand.’”` → `“Speak to Aaron and tell him, ‘When you mount the lamps, the seven lamps shall cast their light toward the front of the lampstand.’”` *(breaks 21-word verbatim ESV echo; preserves `lampstand` and `אֶל־מוּל פְּנֵי`)*
- **`8:3` (`OLV`):** `he set up its lamps to give light in front of the lampstand,` → `he mounted its lamps to shine toward the front of the lampstand,` *(harmonizes with `8:2 OLV`)*
- **`8:4` (`OLV`):** `Now this was the workmanship of the lampstand: hammered work of gold; from its base to its blossoms it was hammered work. According to the pattern that Yahweh had shown Moses, so he made the lampstand.` → `This was how the lampstand was fashioned: hammered gold work; from its base to its blossoms it was hammered out. Following the pattern Yahweh had shown Moses, so he made the lampstand.` *(breaks major verbatim ESV echo across the whole verse while retaining concrete imagery and locked `lampstand`)*
- **`8:7` (`OLV`):** `Thus you shall do to them to cleanse them: sprinkle the water of purification upon them, and let them shave their whole body with a razor and wash their clothes, and so cleanse themselves.` → `This is what you shall do to cleanse them: sprinkle the water of purification over them, have them run a razor over their entire body and wash their clothes, and thus make themselves clean.` *(breaks 18-word ESV opening echo while preserving `cleanse`, `water of purification`, and `clean`)*
- **`8:19` (`OLV`):** `And I have given the Levites as a gift to Aaron and his sons from among the people of Israel, to perform the service for the people of Israel at the tent of meeting and to make atonement for the people of Israel, so that no plague may strike the people of Israel when the people of Israel come near the sanctuary.”` → `I have given the Levites as a gift to Aaron and his sons from among the people of Israel, to carry out the service for the people of Israel in the tent of meeting and to make atonement for the people of Israel, so that no plague breaks out among the people of Israel when the people of Israel draw near to the sanctuary.”` *(breaks multi-word ESV echoes while preserving all 5× emphatic MT `בְּנֵי יִשְׂרָאֵל` and `בְּאֹהֶל מוֹעֵד`)*
- **`8:20` (`OLV`):** `according to all that Yahweh had commanded Moses concerning the Levites, so the people of Israel did to them.` → `just as Yahweh had commanded Moses concerning the Levites, so the people of Israel did to them.` *(smooths wooden Hebraism `according to all that`; harmonizes with `8:22 OLV`)*
- **`8:26` (`OLV`):** `in keeping guard duty,` → `to keep guard duty,` *(cleaner infinitival phrasing matching `לִשְׁמֹר מִשְׁמֶרֶת`)*

### 2.3 `NUM 09` (`translations/ot/NUM/ch_09.json`) — 8 Edits (`8 OLV`)
- **`9:6` (`OLV`):** `Now there were certain men who were unclean through touching a dead body, so that they could not keep the Passover on that day; and they came before Moses and Aaron on that day.` → `Now some men had become unclean through a dead body, so they could not keep the Passover on that day; and they approached Moses and Aaron that same day.` *(breaks 29-word ESV echo; removes unstated `touching`, faithful to `טְמֵאִים לְנֶפֶשׁ אָדָם`)*
- **`9:7` (`OLV`):** `“We are unclean through touching a dead body. Why should we be kept from presenting the offering of Yahweh at its appointed time among the people of Israel?”` → `“We are unclean because of a dead body. Why should we be held back from presenting Yahweh’s offering at its appointed time among the people of Israel?”` *(breaks ESV echo; aligns with `9:6`; sharper `גָּרַע` = `held back`)*
- **`9:8` (`OLV`):** `Moses said to them, “Wait, that I may hear what Yahweh will command concerning you.”` → `Moses answered them, “Wait here, and let me hear what Yahweh commands concerning you.”` *(breaks verbatim 11-word ESV quote)*
- **`9:10` (`OLV`):** `“Speak to the people of Israel, saying, ‘If any one of you or of your descendants is unclean through touching a dead body, or is on a long journey, he shall still keep the Passover to Yahweh.` → `“Speak to the people of Israel and say: ‘If any of you or of your future generations is unclean because of a dead body or is away on a distant journey, he shall still keep a Passover to Yahweh.` *(breaks 35+ word verbatim ESV echo; drops redundant `saying,` and unstated `touching`; aligns with `רְחֹקָה` = `distant journey` and `OAV` `a Passover`)*
- **`9:11` (`OLV`):** `In the second month on the fourteenth day at twilight they shall keep it. They shall eat it with unleavened bread and bitter herbs.` → `On the fourteenth day of the second month, at twilight, they shall keep it; with unleavened bread and bitter herbs they shall eat it.` *(breaks verbatim 24-word ESV echo; mirrors Hebrew fronted word order in clause 2)*
- **`9:12` (`OLV`):** `They shall leave none of it until the morning, nor break any of its bones; according to all the statute for the Passover they shall keep it.` → `None of it shall be left until morning, nor shall they break any bone in it; they shall observe it according to every statute of the Passover.` *(breaks verbatim 26-word ESV echo; mirrors `לֹא־יִשְׁבְּרוּ־בוֹ` = `any bone in it`)*
- **`9:13` (`OLV`):** `But the man who is clean and is not on a journey, yet fails to keep the Passover, that person shall be cut off from his people, because he did not present the offering of Yahweh at its appointed time; that man shall bear his sin.` → `Yet the man who is clean and not on a journey, who neglects to keep the Passover, shall be cut off from his kin; because he did not present Yahweh’s offering at its appointed time, that man shall bear his sin.` *(breaks ESV echo; applies `brief_01_12.md` §4.2 #6 exact nuance `מֵעַמֶּיהָ` = `kin`)*
- **`9:14` (`OLV`):** `And if a sojourner resides among you and would keep the Passover to Yahweh, according to the statute of the Passover and according to its ordinance, so shall he do. You shall have one statute, both for the sojourner and for the native of the land.’”` → `If a sojourner resides among you and desires to keep the Passover to Yahweh, he shall do so according to the statute and ordinance of the Passover. One statute shall apply to you, both to the sojourner and to the native-born of the land.’”` *(breaks ESV echo; crisper parallel cadence)*

### 2.4 `NUM 10` (`translations/ot/NUM/ch_10.json`) — 6 Edits (`1 OAV`, `4 OLV`, `1 ODV`)
- **`10:5` (`OLV`):** `the camps encamped on the east shall set out.` → `the camps stationed on the east shall set out.` *(eliminates jingly `camps encamped` in `OLV`)*
- **`10:6` (`OLV`):** `the camps encamped on the south shall set out;` → `the camps stationed on the south shall set out;` *(harmonizes with `10:5 OLV`)*
- **`10:8` (`OLV`):** `The trumpets shall be to you for a perpetual statute throughout your generations.` → `This shall be a perpetual statute for you throughout all your generations.` *(breaks verbatim 12-word ESV echo)*
- **`10:35` (`OAV`):** `and let your enemies be-scattered,` → `and let your enemies scatter,` *(**Hebrew-exact fix:** WLC `וְיָפֻצוּ` is `H6327` **Qal** yiqtol 3mp intransitive `scatter / disperse`, NOT Niphal passive `be scattered`)*
- **`10:35` (`OLV`):** `and let your enemies be scattered,\nand let those who hate you flee before you!”` → `may your enemies scatter,\nand may those who hate you flee from before you!”` *(**clean-room + Hebrew-exact!** Active Qal `scatter`; breaks verbatim 15-word KJV/ESV echo; restores `מִפָּנֶיךָ` `from before you`; exact `4` lines preserved)*
- **`10:35` (`ODV`):** `Let your enemies be scattered,\nand let all who hate you flee before you!”` → `May your enemies scatter,\nand let all who hate you flee from your presence!”` *(aligns active Qal `scatter` with `OAV`/`OLV`; fresh contemporary cadence; exact `4` lines preserved)*

### 2.5 `NUM 11` (`translations/ot/NUM/ch_11.json`) — 6 Edits (`5 OLV`, `1 ODV`)
- **`11:13` (`OLV`):** `For they weep against me, saying, ‘Give us meat, that we may eat!’` → `For they weep against me and cry, ‘Give us meat, that we may eat!’` *(eliminates redundant `saying,`; livelier dramatic voice)*
- **`11:18` (`OLV`):** `for you have wept in the hearing of Yahweh, saying, “Who will give us meat to eat? For it went well with us in Egypt!”` → `for you have wept in the hearing of Yahweh, crying, “Who will give us meat to eat? It went well with us in Egypt!”` *(eliminates redundant `saying,` and breaks ESV echo)*
- **`11:20` (`OLV`):** `and have wept before him, saying, “Why did we ever leave Egypt?”’”` → `and have wept before him, asking, “Why did we ever leave Egypt?”’”` *(eliminates redundant `saying,`)*
- **`11:20` (`ODV`):** `and have wept before him saying, “Why did we ever leave Egypt?”’”` → `and have wept before him, asking, “Why did we ever leave Egypt?”’”` *(eliminates leftover Hebraic `saying,` and missing comma in contemporary `ODV`)*
- **`11:24` (`OLV`):** `and stationed them round about the tent.` → `and stationed them around the tent.` *(eliminates archaism `round about`; harmonizes with `11:31–32 OLV` `around`)*
- **`11:29` (`OLV`):** `“Are you jealous on my behalf? Would that all the people of Yahweh were prophets, and that Yahweh would put his Spirit upon them!”` → `“Are you jealous for my sake? If only all the people of Yahweh were prophets, and Yahweh would place his Spirit upon them!”` *(replaces slightly archaic `Would that` and breaks verbatim ESV echo)*

---

## 3. Poetry Audit — Song of the Ark (`10:35–36`) & Prophetic Oracle (`12:6–8`)

| Verse | `is_poetry` | Parity (`OAV`/`OLV`/`ODV`) | `OLV` Rendering | `ODV` Rendering | Status |
| :--- | :---: | :---: | :--- | :--- | :---: |
| **`10:35`** | `true` | **`4 / 4 / 4`** | Whenever the ark set out, Moses would say, / “Arise, O Yahweh, / may your enemies scatter, / and may those who hate you flee from before you!” | Whenever the ark set out on the march, Moses would say, / “Rise up, Yahweh! / May your enemies scatter, / and let all who hate you flee from your presence!” | **Refined & Exact** |
| **`10:36`** | `true` | **`3 / 3 / 3`** | And when it rested, he would say, / “Return, O Yahweh, / to the myriad thousands of Israel.” | And whenever the ark came to rest, he would say, / “Return, Yahweh, / to the countless thousands of Israel.” | **Soaring & Clean** |
| **`12:6`** | `true` | **`4 / 4 / 4`** | And he said, “Hear now my words: / If there is a prophet of Yahweh among you, / I make myself known to him in a vision; / in a dream I speak with him. | he said, “Listen closely to my words: / When there is a prophet of Yahweh among you, / I reveal myself to them in visions, / and I speak with them in dreams. | **Soaring & Clean** |
| **`12:7`** | `true` | **`2 / 2 / 2`** | Not so with my servant Moses; / throughout all my house he is faithful. | That is not how it is with my servant Moses; / he is completely faithful throughout my entire household. | **Soaring & Clean** |
| **`12:8`** | `true` | **`4 / 4 / 4`** | Mouth to mouth I speak with him, / in plain sight and not in riddles, / and he gazes upon the form of Yahweh. / Why then were you not afraid to speak against my servant Moses?” | With him I speak face to face— / openly and plainly, never in riddles— / and he gazes upon the very form of Yahweh. / Why then were you not afraid to speak against my servant Moses?” | **Soaring & Clean** |

- All **`220`** prose verses have `is_poetry: false` and zero `\n` characters.

---

## 4. Register, Archaism, House-Style & Clean-Room Results

- **Archaism gate (`OLV`/`ODV`):** **`0`** hits for `lest`, `slew`, `behold`, `befall`, `hewed`, `thereof`, `herein`, `therein`, `thereby`, `now therefore`, `round about`, `by reason of`, `would that` (optative — `11:22` `ODV` `would that be enough?` is standard modern interrogative).
- **House-style preservations (`NUM 1–6` & `GEN` parity):**
  - `8:1, 5, 23; 9:9; 10:1` (`OLV`): `Yahweh spoke to Moses, saying:` retained to match `NUM 1–6` formal-equivalent house style and preserve exact **`5/5 = 1.00`** ratios (`9:1` matches `NUM 1:1`).
  - `10:30` (`OLV`): `kindred` retained to match `GEN 24:4; 31:3` `OLV` Pentateuchal style for `מוֹלֶדֶת`.
  - `12:3` (`OLV`): `exceedingly humble` retained (matches elevated `OLV` register and `12:3` K/Q apparatus note).
  - `NUM 7` 12-day template (`7:12–83`): slots `+2, +3, +4` verified `100%` verbatim across all 12 days in all 3 tiers; slots `+0, +1, +5` exact MT micro-diffs preserved.
- **`ODV` hard gates:** **`0`** `saying`, **`0`** `shall`, **`0`** English contractions.
- **Word ratios across ALL `675` tier-verse strings:** min **`1.00`** (`7:4 OLV`, `5/5`), max **`3.33`** (`10:5 ODV`, `20/6`) — every single string and every short speech-intro verse is **`>= 1.00`**.

---

## 5. Hard Locks & Automated Post-Edit Gate Verification

```text
NUM 07: vv=89 H3068= 3 (OAV= 3, OLV= 3, ODV= 3) poetry=[]        errs=0 warns=0 auditor_model=''
NUM 08: vv=26 H3068=13 (OAV=13, OLV=13, ODV=13) poetry=[]        errs=0 warns=0 auditor_model=''
NUM 09: vv=23 H3068=17 (OAV=17, OLV=17, ODV=17) poetry=[]        errs=0 warns=0 auditor_model=''
NUM 10: vv=36 H3068=12 (OAV=12, OLV=12, ODV=12) poetry=[35, 36]  errs=0 warns=0 auditor_model=''
NUM 11: vv=35 H3068=20 (OAV=20, OLV=20, ODV=20) poetry=[]        errs=0 warns=0 auditor_model=''
NUM 12: vv=16 H3068= 9 (OAV= 9, OLV= 9, ODV= 9) poetry=[6, 7, 8] errs=0 warns=0 auditor_model=''
OVERALL: H3068=74, ERRORS=0, WARNINGS=0
```

- **Hard Locks Verified:** `H3068 = 74` exact (`0` `LORD`/`Jehovah`); `11:28` & `12:11` lowercase `my lord`; `12:13` `O God`; `12:3` `Ketiv`/`Qere` note intact; `12:10` (2×) `skin disease` (`0` `leper`/`leprosy`/`leprous`); `7:3` `covered wagons`; `7:89` `atonement cover`; `10:35–36` (`4/4/4`, `3/3/3`) & `12:6–8` (`4/4/4`, `2/2/2`, `4/4/4`) exact line parity.
- **Formatting Hygiene:** `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes; `100%` balanced curly double & nested single quotes across all 6 chapters; `0` stray markdown `*`/`_`; `0` doubled words (excluding `Coturnix coturnix` binomial in `11:31` note); `0` double spaces.
- **Pass 2A Preservation:** All **5/5** Pass 2A `exegetical_note` fixes verified intact (`9:10`, `10:1`, `11:25`, `12:1`, `12:13`).
- **`auditor_model`:** Intentionally left empty (`""`) pending Pass 3.

*No other chapters (`NUM 1–6, 13–36`), `GEN`, `EXO`, `LEV`, `DEU`, or NT files were modified.*
