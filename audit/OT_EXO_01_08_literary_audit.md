# Wave E1 Pass 2B — Literary, Clean-Room & Register Audit (`EXO 1–8`)

> **Scope:** Exodus 1–8 (**8 chapters**, **210 verses**; `ch_01.json`–`ch_08.json`)
> **Governance & Reference:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/EXO/brief_01_15.md`, `data/ot/glossary_pentateuch.json` (146 locked entries), and `exports/audit/OT_EXO_01_08_fidelity_audit.md` (**all 8 Pass 2A note fixes preserved intact**)
> **Pass 2B Result:** **52 surgical edits applied** (**51 `OLV`**, **1 `ODV`**, **0 `OAV`**, **0 `exegetical_note`**) across all 8 chapters (`ch_01`: 7; `ch_02`: 5; `ch_03`: 7; `ch_04`: 7; `ch_05`: 6; `ch_06`: 5; `ch_07`: 6; `ch_08`: 9).
> **Final Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 8 chapters (`auditor_model` intentionally left `""` for Pass 3).

---

## 1. Per-Chapter Quantitative & Edit Summary

| Ch | Verses | `H3068` (`OAV`/`OLV`/`ODV`) | `H136` (`אֲדֹנָי`) | `OLV` Edits | `ODV` Edits | `OAV`/Note Edits | Total Edits | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 1`** | 22 | **0** / 0 / 0 | 0 | 7 | 0 | 0 | **7** | `0 err, 0 warn` |
| **`EXO 2`** | 25 | **0** / 0 / 0 | 0 | 5 | 0 | 0 | **5** | `0 err, 0 warn` |
| **`EXO 3`** | 22 | **7** / 7 / 7 | 0 | 7 | 0 | 0 | **7** | `0 err, 0 warn` |
| **`EXO 4`** | 31 | **17** / 17 / 17 | 2 (`10, 13`) | 7 | 0 | 0 | **7** | `0 err, 0 warn` |
| **`EXO 5`** | 23 | **7** / 7 / 7 | 1 (`22`) | 6 | 0 | 0 | **6** | `0 err, 0 warn` |
| **`EXO 6`** | 30 | **14** / 14 / 14 | 0 | 5 | 0 | 0 | **5** | `0 err, 0 warn` |
| **`EXO 7`** | 29 | **16** / 16 / 16 | 0 | 6 | 0 | 0 | **6** | `0 err, 0 warn` |
| **`EXO 8`** | 28 | **20** / 20 / 20 | 0 | 8 | 1 | 0 | **9** | `0 err, 0 warn` |
| **TOTAL** | **210** | **81** / 81 / 81 | **3** | **51** | **1** | **0** | **52** | **`0 err, 0 warn`** |

### Category Breakdown of 52 Surgical Edits

| Category | Count | Refs |
| :--- | :---: | :--- |
| Clean-room commercial-echo refresh (ESV/KJV/NRSV/NASB) | **11** | `1:7, 8, 12, 16, 20, 22; 2:4, 14; 3:2, 5, 7, 15` *(12 clauses incl. `1:7`)* |
| Redundant `saying,` (`לֵאמֹר`) marker removal | **9** | `2:10; 3:16; 4:25; 5:6, 13; 6:10, 12, 29; 7:9, 16` *(10 verses)* |
| Register & archaism cleanup (`Now therefore`, `moreover`, `come to pass`, `play false`, etc.) | **7** | `4:12; 5:2; 6:5; 8:19, 24, 25 (OLV+ODV)` |
| Wooden Hebraisms (`answered and said`, `in the sight of`, `by the hand of`, `rose up`, `eat bread`) | **8** | `2:17, 20; 3:21; 4:1, 10, 13, 30; 5:21; 7:20` *(9 verses)* |
| Tautologies, pleonasms & polysyndeton (`all ... in all`, `my people, the people`, `throughout all`, `land ... the land`, `so they did`) | **12** | `1:5; 3:10; 4:29; 5:10, 12; 6:6; 7:6, 19, 21; 8:10, 12, 13, 20` |
| Cross-tier cadence differentiation (`OLV` vs. `ODV`) | **1** | `8:22` |

*(Several single edits addressed two overlapping issues simultaneously, e.g., `5:13` removed both `saying,` and `daily quota each day`; `7:20` removed both doubled `in the sight of` and wordy `that was` / `was turned`; `8:20` removed both `throughout all` and `land ... the land`.)*

---

## 2. Itemized Surgical Edits Applied (`52` Total)

### Chapter 1 (`ch_01.json` — 7 `OLV` edits)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 1 | `1:5` | `OLV` | Tautology (`All ... in all`) | `All the descendants of Jacob numbered seventy persons in all; Joseph was already in Egypt.` | `All the descendants of Jacob numbered seventy persons; Joseph was already in Egypt.` |
| 2 | `1:7` | `OLV` | Clean-room ESV echo / `exceedingly` | `they multiplied and grew exceedingly strong` | `they multiplied and grew vastly strong` |
| 3 | `1:8` | `OLV` | Clean-room KJV/ESV/NRSV echo | `Now a new king arose over Egypt, who did not know Joseph.` | `Then a new king rose to rule over Egypt, who did not know Joseph.` |
| 4 | `1:12` | `OLV` | Clean-room ESV/KJV echo | `and the more they spread abroad` | `and the more widely they spread` |
| 5 | `1:16` | `OLV` | Clean-room ESV echo + `אָבְנָיִם` concrete image | `“When you serve as midwives to the Hebrew women and look upon the birthstool, if it is a son, you shall put him to death; but if it is a daughter, she shall live.”` | `“When you attend the Hebrew women in childbirth and look to the birthing stones, if the child is a son, put him to death; if a daughter, let her live.”` |
| 6 | `1:20` | `OLV` | Clean-room ESV/NASB/NRSV echo | `So God dealt well with the midwives` | `So God showed favor to the midwives` |
| 7 | `1:22` | `OLV` | Clean-room ESV echo + `cast`→`throw` | `“Every son who is born you shall cast into the Nile, but every daughter you shall let live.”` | `“Every newborn son you shall throw into the Nile, but every daughter you shall let live.”` |

### Chapter 2 (`ch_02.json` — 5 `OLV` edits)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 8 | `2:4` | `OLV` | Clean-room ESV/NRSV echo + `וַתֵּתַצַּב` | `And his sister stood at a distance to see what would be done to him.` | `His sister kept watch from a distance to learn what would be done to him.` |
| 9 | `2:10` | `OLV` | Redundant `saying,` (`וַתֹּאמֶר כִּי`) | `She named him Moses, saying, “Because I drew him out of the water.”` | `She named him Moses, for she said, “I drew him out of the water.”` |
| 10 | `2:14` | `OLV` | Clean-room ESV/NRSV echo | `“Who made you a ruler and a judge over us? Do you mean to kill me as you killed the Egyptian?”` | `“Who appointed you ruler and judge over us? Do you intend to kill me just as you killed the Egyptian?”` |
| 11 | `2:17` | `OLV` | Wooden Hebraism (`rose up`) | `but Moses rose up, rescued them, and watered their flock.` | `but Moses stepped forward, rescued them, and watered their flock.` |
| 12 | `2:20` | `OLV` | Wooden `eat bread` (retaining concrete `לֶחֶם`) | `Invite him in, that he may eat bread.”` | `Invite him in to share bread with us.”` |

### Chapter 3 (`ch_03.json` — 7 `OLV` edits)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 13 | `3:2` | `OLV` | Clean-room KJV/ESV/NRSV echo | `yet the bush was not consumed.` | `yet the bush was not burned away.` |
| 14 | `3:5` | `OLV` | Clean-room ESV/NRSV echo | `“Do not come near; take off your sandals from your feet, for the place on which you are standing is holy ground.”` | `“Come no closer; remove the sandals from your feet, for the place where you stand is holy ground.”` |
| 15 | `3:7` | `OLV` | Clean-room ESV echo | `“I have surely seen the affliction of my people who are in Egypt, and I have heard their outcry because of their taskmasters; indeed, I know their sufferings.` | `“I have indeed seen the misery of my people in Egypt; I have heard their outcry under their taskmasters, and I know their pain.` |
| 16 | `3:10` | `OLV` | Tautology (`my people, the people`) | `bring my people, the people of Israel, out of Egypt.”` | `bring my people, the Israelites, out of Egypt.”` |
| 17 | `3:15` | `OLV` | Clean-room ESV/NRSV echo + `זֶה ... וְזֶה` | `This is my name forever, and thus I am to be remembered from generation to generation.` | `This is my name forever, and this is how I am to be remembered, generation after generation.` |
| 18 | `3:16` | `OLV` | Redundant `saying,` + `פָּקֹד פָּקַדְתִּי` | `has appeared to me, saying, “I have surely attended to you and to what has been done to you in Egypt;` | `has appeared to me with these words: “I have truly kept watch over you and seen what has been done to you in Egypt;` |
| 19 | `3:21` | `OLV` | Wooden `in the sight of` | `And I will grant this people favor in the sight of the Egyptians` | `And I will win this people favor with the Egyptians` |

### Chapter 4 (`ch_04.json` — 7 `OLV` edits)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 20 | `4:1` | `OLV` | Wooden `answered and said` | `Then Moses answered and said,` | `Then Moses replied,` |
| 21 | `4:10` | `OLV` | Concrete idiom `מִתְּמוֹל ... מִשִּׁלְשֹׁם` | `neither in the past nor since you have spoken to your servant;` | `neither yesterday nor the day before, nor since you have spoken to your servant;` |
| 22 | `4:12` | `OLV` | Register gate (`Now therefore`) + `what you shall speak` | `Now therefore go, and I will be with your mouth and teach you what you shall speak.”` | `Go now, and I will be with your mouth and teach you what to speak.”` |
| 23 | `4:13` | `OLV` | Wooden `by the hand of` | `“Please, Lord, send by the hand of whomever else you will send.”` | `“Please, Lord, send someone else—whomever you choose.”` |
| 24 | `4:25` | `OLV` | Redundant `saying,` | `and touched his feet with it, saying, “Surely you are a bridegroom of blood to me!”` | `touched his feet with it, and said, “Surely you are a bridegroom of blood to me!”` |
| 25 | `4:29` | `OLV` | Pleonasm (`gathered together`) | `gathered together all the elders of the people of Israel.` | `assembled all the elders of Israel.` |
| 26 | `4:30` | `OLV` | Wooden `in the sight of` | `performed the signs in the sight of the people.` | `performed the signs before the people.` |

### Chapter 5 (`ch_05.json` — 6 `OLV` edits)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 27 | `5:2` | `OLV` | Register gate (`moreover`) | `I do not know Yahweh, and moreover I will not let Israel go.”` | `I do not know Yahweh, nor will I let Israel go.”` |
| 28 | `5:6` | `OLV` | Redundant `saying,` | `commanded the taskmasters of the people and their foremen, saying,` | `commanded the taskmasters over the people and their foremen:` |
| 29 | `5:10` | `OLV` | Repetition (`people ... people`) | `So the taskmasters of the people and their foremen went out and said to the people,` | `So the taskmasters over the people and their foremen went out and told them,` |
| 30 | `5:12` | `OLV` | Redundant `throughout all` | `scattered throughout all the land of Egypt` | `scattered throughout the whole land of Egypt` |
| 31 | `5:13` | `OLV` | Redundant `saying,` + tautology (`daily quota each day`) | `The taskmasters were urgent, saying, “Complete your work, your daily quota each day, just as when there was straw.”` | `The taskmasters pressed them: “Complete your work—each day’s quota—just as when there was straw.”` |
| 32 | `5:21` | `OLV` | Wooden `in the sight of` (keeps `stink` + `בְּעֵינֵי`) | `you have made us stink in the sight of Pharaoh and his officials` | `you have made us stink in the eyes of Pharaoh and his officials` |

### Chapter 6 (`ch_06.json` — 5 `OLV` edits)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 33 | `6:5` | `OLV` | Register gate (`Moreover`) + emphatic `וְגַם אֲנִי` | `Moreover, I have heard the groaning of the Israelites,` | `And I myself have heard the groaning of the Israelites,` |
| 34 | `6:6` | `OLV` | Polysyndeton (`and ... and ... and`) | `‘I am Yahweh, and I will bring you out from under the burdens of Egypt, and I will deliver you from their bondage, and I will redeem you` | `‘I am Yahweh. I will bring you out from under the burdens of Egypt; I will deliver you from their bondage, and I will redeem you` |
| 35 | `6:10` | `OLV` | Redundant `saying,` | `Then Yahweh spoke to Moses, saying,` | `Then Yahweh spoke to Moses:` |
| 36 | `6:12` | `OLV` | Redundant `saying,` (keeps `uncircumcised lips`) | `But Moses spoke before Yahweh, saying, “Look,` | `But Moses spoke before Yahweh: “Look,` |
| 37 | `6:29` | `OLV` | Redundant `saying,` | `Yahweh spoke to Moses, saying, “I am Yahweh;` | `Yahweh spoke to Moses: “I am Yahweh;` |

### Chapter 7 (`ch_07.json` — 6 `OLV` edits)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 38 | `7:6` | `OLV` | Tautology (`did ... so they did`) | `Moses and Aaron did just as Yahweh had commanded them; so they did.` | `Just as Yahweh had commanded them, so Moses and Aaron did.` |
| 39 | `7:9` | `OLV` | Redundant `saying,` + stiff `then you shall` | `“When Pharaoh speaks to you, saying, ‘Show a wonder to prove yourselves,’ then you shall say to Aaron,` | `“When Pharaoh tells you, ‘Show a wonder to prove yourselves,’ say to Aaron,` |
| 40 | `7:16` | `OLV` | Redundant `saying,` | `Yahweh, the God of the Hebrews, sent me to you, saying, “Let my people go` | `Yahweh, the God of the Hebrews, sent me to you with these words: “Let my people go` |
| 41 | `7:19` | `OLV` | Redundant `throughout all` | `blood throughout all the land of Egypt` | `blood throughout the whole land of Egypt` |
| 42 | `7:20` | `OLV` | Doubled `in the sight of` + `that was` / `was turned` | `In the sight of Pharaoh and in the sight of his officials, he lifted up the staff and struck the water that was in the Nile, and all the water in the Nile was turned into blood.` | `Before Pharaoh and his officials, he raised the staff and struck the water of the Nile, and all the water in the Nile turned into blood.` |
| 43 | `7:21` | `OLV` | Redundant `throughout all` | `blood throughout all the land of Egypt.` | `blood throughout the whole land of Egypt.` |

### Chapter 8 (`ch_08.json` — 8 `OLV` + 1 `ODV` = 9 edits)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 44 | `8:10` | `OLV` | Pleonasm (`gathered them together`) | `They gathered them together in heaps upon heaps, and the land stank.` | `They piled them in heaps upon heaps, and the land stank.` |
| 45 | `8:12` | `OLV` | Redundant `throughout all` | `gnats throughout all the land of Egypt.` | `gnats throughout the whole land of Egypt.` |
| 46 | `8:13` | `OLV` | Redundant `throughout all` | `gnats throughout all the land of Egypt.` | `gnats throughout the whole land of Egypt.` |
| 47 | `8:19` | `OLV` | Archaic/wooden `come to pass` | `Tomorrow this sign shall come to pass.”’”` | `Tomorrow this sign shall take place.”’”` |
| 48 | `8:20` | `OLV` | Tautology (`land ... the land`) + `throughout all` | `and throughout all the land of Egypt the land was ruined by the swarms of insects.` | `and the whole land of Egypt was ruined by the swarms of insects.` |
| 49 | `8:22` | `OLV` | Cross-tier cadence vs. `ODV` | `right before their eyes, will they not stone us?` | `before their very eyes, will they not stone us?` |
| 50 | `8:24` | `OLV` | Register (`you shall not` imperative) | `only you shall not go very far away.` | `only do not go very far away.` |
| 51 | `8:25` | `OLV` | Register (`let not Pharaoh deal deceitfully`) | `only let not Pharaoh deal deceitfully again by refusing to let the people go to sacrifice to Yahweh.` | `only Pharaoh must not act deceitfully again by refusing to let the people go to sacrifice to Yahweh.` |
| 52 | `8:25` | `ODV` | Register (semi-archaic `let Pharaoh not play false`) | `Only let Pharaoh not play false again by refusing to let the people go to sacrifice to Yahweh.` | `Just make sure Pharaoh does not resort to deceit again by refusing to let the people go to sacrifice to Yahweh.` |

---

## 3. Preserved Intentional Idioms, Hard Locks & Pass 2A Fixes

### 3.1 Intentional Literary Idioms Retained
- `1:1` `sons of Israel`: literal introduction to Jacob’s twelve biological sons (`1:2–4`).
- `4:10` `heavy of mouth and heavy of tongue`: locked thematic pre-echo of Pharaoh’s `כָּבֵד` heart (`7:14; 8:11, 28`).
- `5:5` `make them rest from their burdens`: deliberate Sabbath-rest wordplay (`וְהִשְׁבַּתֶּם`, `שָׁבַת` H7673).
- `5:17` `ODV` `keep saying`: genuine progressive verb (`אֹמְרִים`), not a redundant `לֵאמֹר` discourse marker.
- `6:12, 30` `OLV` `of uncircumcised lips`: explicitly locked concrete metaphor per `brief_01_15.md` §7.2.

### 3.2 Hard Locks & 3-Root Hardness-of-Heart Distinction (`EXO 1–8`)
- **`H3068` (`יהוה`):** Exact parity `0 / 0 / 7 / 17 / 7 / 14 / 16 / 20` = **`81`** (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, **`0`** `LORD`/`Jehovah`).
- **Standalone `H136` (`אֲדֹנָי`):** Exact `Lord` at `4:10`, `4:13`, `5:22` (`3×`).
- **`3:14`:** `I AM WHO I AM` / `I AM` preserved across all three tiers.
- **`4:2`:** `Ketiv` (`מזה`) / `Qere` (`מַה־זֶּה`) note preserved intact.
- **`4:6`:** `skin disease` locked across all three tiers (**`0`** `leprosy`/`leprous`/`leper` anywhere in `EXO 1–8`).
- **`6:6`:** `redeem` (`H1350` `גָּאַל` verb) preserved across all three tiers.
- **3-root hardness-of-heart matrix (`8` clauses in `EXO 1–8`):**
  - `חָזַק` (`H2388`): `4:21` `harden`/`harden` (Piel), `7:13` `grew hard`/`remained hard` (Qal), `7:22` `remained hard`/`stayed unyielding` (Qal), `8:15` `grew hard`/`stayed unyielding` (Qal).
  - `קָשָׁה` (`H7185`): `7:3` `make ... obstinate`/`make ... stubborn` (Hiphil).
  - `כָּבֵד` (`H3515`/`H3513`): `7:14` `heavy`/`stubbornly unresponsive`, `8:11` `made his heart heavy`/`made his heart unresponsive`, `8:28` `made his heart heavy`/`made his heart unresponsive`.

### 3.3 All 8 Pass 2A Note Fixes Verified Intact
- `4:21`: `σκληρύνω (14×; alongside βαρύνω 5× and κατισχύω 1×)` — **INTACT**
- `4:26`: `the empty Swete LXX text here;` (zero underscore) — **INTACT**
- `5:1`: `already commanded in 4:22` — **INTACT**
- `5:19`: `setting up Moses’s complaint` (no false Pharaoh threat) — **INTACT**
- `5:21`: `singular pronoun αὐτοῦ in plural τὰς χεῖρας αὐτοῦ` — **INTACT**
- `8:4`: `8× across Exod 8–10` — **INTACT**
- `8:11`: `Lam 3:56; cognate with masculine רֶוַח H7305 at Esth 4:14` — **INTACT**
- `8:25`: `unshifted source chapter file` (zero underscore) — **INTACT**

---

## 4. Automated Hygiene & Gate Verification

```text
EXO ch_01: errs=0, warns=0, v=22, H3068=0, auditor_model=''
EXO ch_02: errs=0, warns=0, v=25, H3068=0, auditor_model=''
EXO ch_03: errs=0, warns=0, v=22, H3068=7, auditor_model=''
EXO ch_04: errs=0, warns=0, v=31, H3068=17, auditor_model=''
EXO ch_05: errs=0, warns=0, v=23, H3068=7, auditor_model=''
EXO ch_06: errs=0, warns=0, v=30, H3068=14, auditor_model=''
EXO ch_07: errs=0, warns=0, v=29, H3068=16, auditor_model=''
EXO ch_08: errs=0, warns=0, v=28, H3068=20, auditor_model=''

SUMMARY: 210 verses | 0 errors, 0 warnings | H3068=81 | H136=3 | note_md=0
ISSUES: [('5:17', 'dynamic', 'SAYING:...you keep saying,...')]  # true progressive verb אֹמְרִים
ALL HARD LOCKS & ALL 8 PASS 2A FIXES: VERIFIED INTACT
```

- **Register Gate (`OLV`/`ODV`):** `0` `lest`, `slew`, `behold`, `befall`, `hewed`, `thereof`, `herein`, `moreover`, `Now therefore`, `come to pass`, `answered and said`, or redundant `saying,` markers.
- **`ODV` Gate:** `0` `shall`, `0` contractions.
- **Typography & Charter Hygiene:** `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `100%` balanced curly double and single quotes across every chapter and tier, `0` stray markdown `*`/`_` in text or `exegetical_note`, `0` doubled words, `auditor_model` left `""` across `ch_01.json`–`ch_08.json`.

**Status:** **Pass 2B COMPLETE — Ready for Pass 3 Two-Stage Blind Back-Translation Audit.**
