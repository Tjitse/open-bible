# Pass 2B Literary, Register & Clean-Room Audit Report — Joshua 9–11 (`JOS 9–11`)

- **Audit Scope:** `json/ot/JOS/ch_09.json`–`ch_11.json` (**93 verses**, **1,589 WLC/OSHB tokens**)
- **Base Authorities:** `CHARTER.md` v2.0, `brief_JOS.md`, `glossary_historical.json` (**183 locked entries**), `OT_JOS_09_11_fidelity_audit.md` (Pass 2A), and internal canonical cross-check against `JOS 1:6–9`
- **Auditor Role:** Pass 2B Literary, Register & Clean-Room Auditor (`auditor_model` intentionally left `""` for Pass 3 sign-off)
- **Automated Gate Result:** `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` → **`0 errors, 0 warnings`** on **`ch_09`**, **`ch_10`**, and **`ch_11`**
- **Surgical Field Edits Applied:** **129** clean-room / literary / register edits (`ch_09.json`: **48** [`27 OLV`, `21 ODV`]; `ch_10.json`: **52** [`43 OLV`, `9 ODV`]; `ch_11.json`: **29** [`23 OLV`, `6 ODV`]; **`0`** unintended changes to `OAV` or `exegetical_note`)

---

## 1. Quantitative & Structural Verification Matrix

| Ch | Verses | Tokens | `H3068` (`OAV`/`OLV`/`ODV`) | `H430` (`God`/`gods`) | All-Caps `LORD` | K/Q (`9:7`) | Poetry Lock (`OAV/OLV/ODV`) | Non-Poetry `\n` | Ratio Min–Max | Curly Balance | ASCII Quotes / Stray `*`/`_` / `OLV/ODV` `[...]` | `ODV` `shall` / Contr. | `auditor_model` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`9`** | 27 | 414 | **6** (`6/6/6`) | **5** (`5/5/5` `G`, `0g`) | **0** | 1 vv / **2 pairs** | 0 vv | **0** | `1.24–2.56` | `[]` (all 4 fields) | **0 / 0 / 0** | **0 / 0** | `""` |
| **`10`** | 43 | 766 | **13** (`13/13/13`) | **3** (`3/3/3` `G`, `0g`) | **0** | 0 | **2 vv** (`10:12`: `3/3/3`; `10:13`: `4/4/4`) | **0** | `1.00–2.30` | `[]` (all 4 fields) | **0 / 0 / 0** | **0 / 0** | `""` |
| **`11`** | 23 | 409 | **9** (`9/9/9`) | **0** (`0/0/0`) | **0** | 0 | 0 vv | **0** | `1.00–2.92` | `[]` (all 4 fields) | **0 / 0 / 0** | **0 / 0** | `""` |
| **TOTAL** | **93** | **1,589** | **28 (`28/28/28`)** | **8 (`8G/0g`)** | **0** | **1 vv / 2 pairs** | **2 vv (`91` prose)** | **0** | **`1.00–2.92`** | **`100%` balanced** | **0 / 0 / 0** | **0 / 0** | **`""`** |

---

## 2. Highlighted Clean-Room & Literary Resolutions (Iconic Passages)

The pre-audit Pass 1/2A draft contained substantial verbatim or near-verbatim phrase runs from ESV, NIV, and KJV/NKJV inside `OLV` (and targeted clusters inside `ODV`). Every flagship passage flagged for clean-room review was rebuilt freshly from the Hebrew while preserving 100% lexical accuracy, locked glossary terms, and internal Joshua motifs:

| Passage | Echoes Removed (ESV / NIV / NKJV / KJV) | Finalized Clean-Room `OLV` | Finalized Clean-Room `ODV` |
| :--- | :--- | :--- | :--- |
| **`JOS 9:14`** | ESV *So the men took some of their provisions, but did not ask counsel*; NIV *sampled their provisions ... did not inquire* | `The men accepted part of their provisions, yet of Yahweh’s mouth they did not inquire.` | `The men took some of the food the envoys brought, yet they never turned to Yahweh to ask his will.` |
| **`JOS 9:21, 23, 27`** | KJV/NKJV *hewers of wood and drawers of water*; ESV *cutters of wood and drawers of water*; NIV *woodcutters and water carriers for the entire community* | Consistent locked literary motif: **`splitters of wood and bearers of water`** (plus restored `כָּרַת` *cut off* wordplay in `9:23`: *never shall a servant be cut off from your line*) | Consistent locked dynamic motif: **`chop firewood and haul water`** / **`chopping firewood and hauling water`** (keeping `he` rather than duplicating `Yahweh` in `9:27` so `H3068` stays `6/6/6`) |
| **`JOS 10:12`** (`3/3/3`) | ESV/NIV *Sun, stand still at/over Gibeon, / and moon, in the Valley of Aijalon* | L1 (**Pass 2A preserved**): `Then Joshua spoke to Yahweh on the day Yahweh delivered the Amorites before the sons of Israel, and he declared in the sight of Israel:`<br>L2: `“Be still, O Sun, above Gibeon,`<br>L3: `and Moon, above Aijalon’s valley!”` | L1: `On the day Yahweh handed the Amorites over to the Israelites, Joshua spoke to Yahweh and cried out in the sight of Israel:`<br>L2: `“Sun, halt your course above Gibeon;`<br>L3: `and Moon, pause above the Valley of Aijalon!”` |
| **`JOS 10:13`** (`4/4/4`) | ESV *Is this not written in the Book of Jashar? The sun stopped in the midst of heaven and did not hurry to set for about a whole day.* | L1: `Then the sun stayed still, and the moon held its course,`<br>L2: `until the nation avenged itself upon its foes.`<br>L3: `Is it not inscribed in the Book of Jashar?`<br>L4: `So the sun remained at the center of the heavens, making no haste to go down for about a complete day.` | L1: `So the sun stood motionless, and the moon stopped moving,`<br>L2: `until the nation claimed vengeance over its enemies.`<br>L3: `Is this not recorded in the Book of Jashar?`<br>L4 (**Pass 2A preserved**): `The sun remained halted in the middle of the sky and delayed going down for about a full day.` |
| **`JOS 10:14`** | ESV *There has been no day like it before or since, when the LORD heeded the voice of a man, for the LORD fought for Israel.*; NIV *There has never been a day like it before or since ... listened to a human being ...* | `No day like that ever occurred, before or after, when Yahweh listened to the voice of a man; for Yahweh fought on Israel’s behalf.` | `No other day—before or after—ever matched that one, when Yahweh actually answered a human voice. Beyond doubt, Yahweh was doing battle for Israel.` |
| **`JOS 10:25`** | ESV/NASB *Do not be afraid or dismayed; be strong and courageous. For thus the LORD will do to all your enemies against whom you fight.* | Harmonized with **`JOS 1:6, 7, 9`**: `Joshua declared to them, “Neither fear nor lose heart; stand strong and take courage, for this very thing Yahweh will do to every enemy you battle.”` | Harmonized with **`JOS 1:6, 7, 9`**: `Joshua told his officers, “Do not panic or lose heart—be strong and bold! Yahweh is going to deal this exact same way with every enemy you face in battle.”` |
| **`JOS 11:23`** | ESV *So Joshua took the whole land, according to all that the LORD had spoken to Moses. And Joshua gave it for an inheritance to Israel according to their tribal allotments. And the land had rest from war.* | `Thus Joshua took possession of the entire land, in accord with all that Yahweh had spoken to Moses, and he granted it to Israel as an inheritance distributed by their tribes. Then the land grew quiet from war.` | `Thus Joshua captured the entire land, just as Yahweh had promised Moses, and he gave it to Israel as their inheritance, divided among their tribes. And at last the land rested from war.` *(already clean-room)* |

### Additional Structural & Canonical Refinements
- **Doublet Lock (`10:15 == 10:43`):** Both verses updated identically across `OLV` (`Then Joshua, together with all Israel, withdrew to the Gilgal camp.`) and `ODV` (`Joshua and the whole Israelite force then went back to camp at Gilgal.`). `OAV` remains verbatim identical.
- **MT Precision (`11:9` `OLV`):** Changed `commanded him` (LXX-leaning) to `according to Yahweh’s word` (faithful to MT `אֲשֶׁר־אָמַר־לוֹ`).
- **Glossary Lock Tightening (`10:2` `ODV`):** Aligned `seasoned warriors` → `mighty warriors` (`H1368`, `glossary_historical.json`).
- **Recurring Southern Campaign Refrain (`10:28–39` `OLV`):** Established a unified, original rhythmic battle refrain (*pressed onward ... pitching camp before it and fighting against it ... put ... to the sword ... every living person within it ... sparing not a single survivor ... precisely as he had treated ...*) that mirrors Hebrew formulaic repetition without ESV verbatim dependency.
- **Secondary `ODV` Echo Sweep:** Automated post-edit echo scan flagged two remaining echoes in `ch_11.json` (`11:6` *burn their chariots with fire* and `11:17` *from Mount Halak, which rises toward Seir*); both were immediately replaced (`set their chariots on fire`; `climbing toward Seir in the south`). Re-scan returned **0 echoes**.

---

## 3. Pass 2A Preservation & Poetry Line-Count Verification

| Check | Requirement | Result |
| :--- | :--- | :---: |
| **`JOS 9:4` `exegetical_note`** | Contains `with expected sibilant metathesis and emphatic assimilation, tsade + tav → tsade + teth` | **PASS** (untouched) |
| **`JOS 9:10` `exegetical_note`** | Contains `reads βασιλεῖ τῶν Ἀμορραίων ‘king of the Amorites’ for MT ‘king of Heshbon’ and adds καὶ ἐν Ἐδράειν` | **PASS** (untouched) |
| **`JOS 10:12` `OLV` L1** | Preserves `Then Joshua spoke to Yahweh on the day Yahweh delivered the Amorites before the sons of Israel, and he declared in the sight of Israel:` verbatim | **PASS** |
| **`JOS 10:13` `ODV` L4** | Preserves `The sun remained halted in the middle of the sky and delayed going down for about a full day.` verbatim | **PASS** |
| **`JOS 10:12` poetry lock** | `is_poetry: true`, exact **`3/3/3`** lines (`OAV = OLV = ODV`) | **PASS** (`3/3/3`) |
| **`JOS 10:13` poetry lock** | `is_poetry: true`, exact **`4/4/4`** lines (`OAV = OLV = ODV`) | **PASS** (`4/4/4`) |
| **Other `91` verses** | `is_poetry: false`, `0` `\n` line breaks | **PASS** (`91/91`) |
| **`JOS 10:15 == 10:43`** | Exact equality across `OAV`, `OLV`, and `ODV` | **PASS** (`3/3` tiers) |
| **`auditor_model`** | Remains `""` in `ch_09.json`, `ch_10.json`, `ch_11.json` | **PASS** |

---

## 4. Complete Itemized Edit Log (129 Field Edits)

### 4.1 Joshua 9 (`ch_09.json` — 48 Field Edits: 27 `OLV`, 21 `ODV`)

- **`9:1` [`OLV`, `ODV`]:** Removed ESV/NIV openings (*all the kings who were beyond / west of the Jordan*); aligned `אֶל־מוּל` accurately as `facing Lebanon` / `opposite Lebanon`.
- **`9:2` [`OLV`, `ODV`]:** Removed ESV *gathered together as one to fight against Joshua and Israel* and NIV *to wage war against Joshua and Israel*; preserved concrete idiom `פֶּה אֶחָד` as `with one voice` in `OLV`.
- **`9:3` [`OLV`, `ODV`]:** Removed 16-word ESV echo (*But when the inhabitants of Gibeon heard what Joshua had done to Jericho and to Ai*) and 9-word NIV echo.
- **`9:4` [`OLV`, `ODV`]:** Removed ESV *they on their part acted with ... worn-out sacks for their donkeys*; differentiated `OLV` (*posing as envoys*) from `ODV` (*disguised as travelers on an embassy*). Pass 2A `exegetical_note` preserved untouched.
- **`9:5` [`OLV`, `ODV`]:** Removed ESV *with worn-out, patched sandals on their feet*; preserved `worn-out` motif naturally in both tiers.
- **`9:6` [`OLV`, `ODV`]:** Removed NKJV *now therefore, make a covenant with us* and ESV/NIV *went to Joshua in/at the camp in/at Gilgal and said to him*. Kept locked `covenant` (`H1285`).
- **`9:7` [`OLV`, `ODV`]:** Removed ESV *But the men of Israel said to the Hivites, “Perhaps you live among us; then how can we make a covenant with you?”*; preserved *Qere* singular grammar and corporate nuance.
- **`9:8` [`OLV`, `ODV`]:** Removed ESV *They said to Joshua, “We are your servants.” And Joshua said to them, “Who are you? And where do you come from?”*.
- **`9:9` [`OLV`, `ODV`]:** Removed ESV *because of the name of the LORD your God. For we have heard a report of him* and NIV *because of the fame of ...*.
- **`9:10` [`OLV`, `ODV`]:** Removed 29-word ESV echo and 12-word NIV echo (*Sihon king of Heshbon and Og king of Bashan, who reigned in Ashtaroth*). Pass 2A `exegetical_note` preserved untouched.
- **`9:11` [`OLV`]:** Removed ESV *our elders and all the inhabitants of our country* and NKJV *now therefore, make a covenant with us*; preserved exact 3-tier nested curly quotes across `9:9–13`.
- **`9:12` [`OLV`, `ODV`]:** Removed ESV *on the day we set out to come to you ... it is dry and crumbly*; preserved `homes/houses` (`H1004` override) and plural `you`.
- **`9:13` [`OLV`]:** Removed ESV *These wineskins were new when we filled them*.
- **`9:14` [`OLV`, `ODV`]:** Flagged clean-room rebuild — removed ESV *So the men took some of their provisions* / *ask counsel* and NIV *sampled their provisions* / *inquire of*.
- **`9:15` [`OLV`, `ODV`]:** Removed 22-word ESV echo; aligned `OLV` to locked `chieftains` (`H5387`) and `congregation` (`H5712`).
- **`9:16` [`OLV`, `ODV`]:** Removed 22-word ESV echo (*At the end of three days after they had made a covenant with them, they heard that they were their neighbors*).
- **`9:17` [`OLV`]:** Removed ESV *set out and reached their cities on the third day*.
- **`9:18` [`OLV`, `ODV`]:** Removed ESV echo and tightened `ODV` adverb (`grumbled bitterly` → `grumbled against their leaders`).
- **`9:19` [`OLV`]:** Removed ESV *all the leaders said to all the congregation ... now we may not touch them*; reflected emphatic pronoun `אֲנַחְנוּ` (`We ourselves swore`).
- **`9:20` [`OLV`]:** Removed ESV *This we will do to them: let them live, lest wrath be upon us*.
- **`9:21` [`OLV`, `ODV`]:** Flagged clean-room rebuild — replaced KJV/NKJV *hewers of wood and drawers of water* (`OLV` → `splitters of wood and bearers of water`) and NIV *woodcutters and water carriers for the entire community* (`ODV` → `chop firewood and haul water for the whole assembly`).
- **`9:22` [`OLV`]:** Removed ESV *Joshua summoned them ... Why did you deceive us ... We are very far from you*.
- **`9:23` [`OLV`, `ODV`]:** Restored explicit `כָּרַת` (*cut off*) pun in `OLV` (*never shall a servant be cut off from your line*) and locked both clean-room labor terms.
- **`9:24` [`OLV`, `ODV`]:** Removed 40+ word ESV echo and NIV *and that is why we did this*.
- **`9:25` [`OLV`, `ODV`]:** Removed 21-word ESV echo and 10-word NIV echo (*Do to us whatever seems good and right to you*).
- **`9:26` [`OLV`, `ODV`]:** Removed ESV *So he did this to them and delivered them out of the hand*.
- **`9:27` [`OLV`, `ODV`]:** Flagged clean-room rebuild — replaced ESV/KJV/NIV wood/water formulas while preserving exact `H3068` count (`6/6/6`).

### 4.2 Joshua 10 (`ch_10.json` — 52 Field Edits: 43 `OLV`, 9 `ODV`)

- **`10:1` [`OLV`, `ODV`]:** Removed 28-word ESV echo; replaced NIV-leaning *living as their allies* in `ODV` with literal `living safely among them`.
- **`10:2` [`OLV`, `ODV`]:** Removed 17-word ESV echo; locked `ODV` `mighty warriors` (`H1368`).
- **`10:3` [`OLV`]:** Refreshed messenger lead-in (`dispatched messengers ... declaring:`).
- **`10:4` [`OLV`, `ODV`]:** Removed 18-word ESV echo and smoothed NIV-adjacent `ODV` clause.
- **`10:5` [`OLV`]:** Removed ESV echo while retaining locked `kings` (`H4428`), `camps` (`H4264`), and `fighting` (`H3898`).
- **`10:6` [`OLV`]:** Removed ESV *Do not relax your hand from your servants ...*; retained plural Hebrew `hands` (`יָדֶיךָ`).
- **`10:7` [`OLV`]:** Removed ESV *went up from Gilgal, he and all the people of war with him, and all the mighty men of valor*.
- **`10:8` [`OLV`]:** Removed ESV *Do not fear them, for I have given them into your hands. Not a man of them shall stand before you*.
- **`10:9` [`OLV`, `ODV`]:** Removed 12-word verbatim ESV echo (`So Joshua came upon them suddenly, having marched up all night from Gilgal`) and NIV-adjacent `ODV`.
- **`10:10` [`OLV`]:** Removed ESV *threw them into a panic before Israel ... along the way of the ascent of Beth-horon*.
- **`10:11` [`OLV`]:** Removed ESV *as they fled before Israel ... hailstones ... killed with the sword*; elevated closing rhythm (*the hailstones claimed more lives than the swords of the sons of Israel*).
- **`10:12` [`OLV`]:** **Preserved Pass 2A L1 verbatim**; replaced ESV/NIV L2–L3 with crisp 3+3 poetic couplet (`“Be still, O Sun, above Gibeon, / and Moon, above Aijalon’s valley!”`); exact **`3/3/3`** lock verified.
- **`10:13` [`OLV`, `ODV`]:** Removed 14-word verbatim ESV echo in `OLV` L3–L4 and polished `ODV` L1–L2 while **preserving Pass 2A `ODV` L4 verbatim**; exact **`4/4/4`** lock verified.
- **`10:14` [`OLV`, `ODV`]:** Removed 19-word ESV echo (`OLV`) and 20+ word NIV echo (`ODV`).
- **`10:15` [`OLV`, `ODV`]:** Removed ESV/NIV echo; kept verbatim identical to **`10:43`**.
- **`10:16–17` [`OLV`]:** Removed ESV echoes (*fled and hid themselves in the cave at Makkedah*; *And it was told to Joshua, “The five kings have been found...”*).
- **`10:18–19` [`OLV`]:** Removed ESV/NIV echoes (*Roll large stones against the mouth of the cave*; *pursue your enemies ... reach their cities*). Balanced opening/closing curly quotes across `10:18–19`.
- **`10:20–24` [`OLV`]:** Removed ESV echoes across pursuit, Makkedah camp idiom (*sharpen his tongue*), cave opening, five-king roll call, and royal victory gesture (*plant your feet upon the necks*).
- **`10:25` [`OLV`, `ODV`]:** Flagged clean-room rebuild — removed ESV/NASB/NIV echoes and harmonized directly with **`JOS 1:6, 7, 9`** (`Neither fear nor lose heart; stand strong and take courage` / `Do not panic or lose heart—be strong and bold!`).
- **`10:26–27` [`OLV`]:** Removed 20-word ESV echo (`10:26`) and ESV sunset/cave-stones phrasing (`10:27`).
- **`10:28–39` [`OLV`]:** Rebuilt entire seven-city southern conquest sequence with a dignified, original, non-ESV recurring refrain while preserving every locked term (`king`, `living person`, `devote to destruction`, `fight`, `Yahweh`).
- **`10:40–42` [`OLV`]:** Removed 20+ word ESV echo (`10:40`) and 12-word ESV echo (`10:42`); preserved all four topographical belts and `H3068`/`H430` locks.
- **`10:43` [`OLV`, `ODV`]:** Matched verbatim to **`10:15`** (doublet lock).

### 4.3 Joshua 11 (`ch_11.json` — 29 Field Edits: 23 `OLV`, 6 `ODV`)

- **`11:1–5` [`OLV`]:** Removed 17-word ESV echo (`11:2`), 30-word ESV echo (`11:3`), NIV *as numerous as the sand on the seashore* (`11:4`), and ESV *joined their forces and came and encamped together* (`11:5`).
- **`11:6` [`OLV`, `ODV`]:** Removed ESV/NIV echoes; final echo sweep also updated `ODV` *burn their chariots with fire* → `set their chariots on fire`.
- **`11:7–8` [`OLV`]:** Removed ESV echoes (*came suddenly against them ... fell upon them*; *chased them as far as Great Sidon ...*).
- **`11:9` [`OLV`, `ODV`]:** Removed 17-word ESV echo and brought `OLV` back to MT `אָמַר` (`according to Yahweh’s word` rather than LXX-leaning `commanded him`); aligned `ODV` with `11:6` (`set their chariots on fire`).
- **`11:10–11` [`OLV`]:** Removed 20-word ESV echo (`11:10`) and ESV *devoting them to destruction; there was none left that breathed* (`11:11`).
- **`11:12` [`OLV`, `ODV`]:** Removed 30-word ESV echo (`OLV`) and 9-word ESV/NKJV echo (`ODV`: *just as Moses the servant of Yahweh had commanded* → *just as Yahweh’s servant Moses had ordered*).
- **`11:13–14` [`OLV`]:** Removed 17-word ESV echo (`11:13`) and ESV plunder/sword echo (`11:14`).
- **`11:15` [`OLV`]:** Removed 27-word ESV echo; restored Hebrew idiom `לֹא־הֵסִיר דָּבָר` (*not a single word did he omit*).
- **`11:16` [`OLV`]:** Removed 28-word verbatim ESV echo.
- **`11:17` [`OLV`, `ODV`]:** Removed 31-word ESV echo (`OLV`) and 8-word ESV echo caught in automated re-scan (`ODV`: *from Mount Halak, which rises toward Seir* → *stretching from Mount Halak, climbing toward Seir in the south*).
- **`11:18` [`OLV`, `ODV`]:** Removed ESV/NIV echoes (*waged war against all those kings for a long time*); restored literal `For many days` in `OLV`.
- **`11:19–22` [`OLV`, `ODV`]:** Removed ESV echoes (*40-word echo* in `11:20 OLV` + `11:20 ODV` closing clause; Anakim hill-country & remnant wording in `11:21–22`). Kept locked `cut off` (`H3772`) in `11:21`.
- **`11:23` [`OLV`]:** Flagged clean-room rebuild — removed 34-word near-verbatim ESV echo concluding Part I of Joshua (*Thus Joshua took possession of the entire land ... Then the land grew quiet from war.*).

---

## 5. Final Automated Verification Gate Output

```text
JOS ch_09: 0 errors, 0 warnings | auditor_model=''
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []
  H3068=6 | YHWH/Yahweh=6/6/6 | LORD=0 | cross_bad=0/0
  poetry=[] | non_poetry_nl=[]
  ratios: min=1.24, max=2.56

JOS ch_10: 0 errors, 0 warnings | auditor_model=''
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []
  H3068=13 | YHWH/Yahweh=13/13/13 | LORD=0 | cross_bad=0/0
  poetry=[(12, 3, 3, 3), (13, 4, 4, 4)] | non_poetry_nl=[]
  ratios: min=1.00, max=2.30

JOS ch_11: 0 errors, 0 warnings | auditor_model=''
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []
  H3068=9 | YHWH/Yahweh=9/9/9 | LORD=0 | cross_bad=0/0
  poetry=[] | non_poetry_nl=[]
  ratios: min=1.00, max=2.92

Pass 2A Preservation & Lock Checks:
  9:4 note: PASS
  9:10 note: PASS
  10:12 OLV L1: PASS
  10:13 ODV L4: PASS
  10:15==10:43 OAV: PASS
  10:15==10:43 OLV: PASS
  10:15==10:43 ODV: PASS
  10:12 lines 3/3/3: PASS
  10:13 lines 4/4/4: PASS

Commercial-Echo Scan (38 targeted ESV/NIV/NASB/NKJV/KJV phrases): 0 hits
```

**Status:** **Pass 2B COMPLETE — Ready for Pass 3 (Two-Stage Blind Back-Translation & Final Sign-Off).**
