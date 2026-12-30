# Pass 2B Literary, Register & Clean-Room Audit Report — Judges 1–5 (`JDG 1–5`)

> **Auditor Role:** Pass 2B Literary, Register & Clean-Room Auditor
> **Scope:** `json/ot/JDG/ch_01.json` through `ch_05.json` (`5` chapters, `145` verses, `2,159` WLC tokens)
> **Governance:** `CHARTER.md` v2.0, `data\ot\JDG\brief_JDG.md`, `data\ot\glossary_historical.json`, and `audit/OT_JDG_01_05_fidelity_audit.md`
> **Stamp Rule:** `auditor_model` deliberately left `""` across all 5 chapter JSONs (reserved strictly for Pass 3).
> **Final Gate Status:** **PASS — `0` errors, `0` warnings** across all 5 chapters (`export_bible.audit_ot_chapter`) and **exact `101 / 101 / 101` poetic cola parity** on `JDG 5:2–31`.

---

## 1. Per-Chapter Quantitative & Structural Verification Summary

| Ch | Verses | `is_poetry` (prose / poetic) | Poetic Lines (`OAV`/`OLV`/`ODV`) | `H3068` (`OAV`/`OLV`/`ODV`) | K/Q (v/p) | Ratio Range `[0.85, 4.20]` | Curly Quotes (`“/”`) `OAV` / `OLV` / `ODV` | Edits Applied | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---|---:|---:|---:|---|---|---:|---|---|
| 1 | 36 | 36 / 0 | 0 | 5 / 5 / 5 | 1/1 (`1:27`) | `[0.89, 3.00]` | `8/8` / `8/8` / `8/8` | 9 | `0 err / 0 warn` | `""` |
| 2 | 23 | 23 / 0 | 0 | 23 / 23 / 23 | 0/0 | `[1.12, 2.85]` | `2/2` / `2/2` / `2/2` | 17 | `0 err / 0 warn` | `""` |
| 3 | 31 | 31 / 0 | 0 | 15 / 15 / 15 | 0/0 | `[1.06, 2.60]` | `5/5` / `5/5` / `5/5` | 15 | `0 err / 0 warn` | `""` |
| 4 | 24 | 24 / 0 | 0 | 8 / 8 / 8 | 1/1 (`4:11`) | `[1.09, 2.44]` | `8/8` / `11/11` / `10/10` | 17 | `0 err / 0 warn` | `""` |
| 5 | 31 | 1 / 30 | **101 / 101 / 101** | 14 / 14 / 14 | 0/0 | `[1.25, 2.71]` | `1/1` / `1/1` / `1/1` | 7 | `0 err / 0 warn` | `""` |
| **Total** | **145** | **115 / 30** | **101 / 101 / 101** | **65 / 65 / 65** | **2/2** | **`[0.89, 3.00]`** | **100% balanced** | **65** | **`0 err / 0 warn`** | **`""` (all 5)** |

### Hard Locks & Charter Hygiene Verification
- **`H3068` (`YHWH` / `Yahweh`):** **`65 / 65 / 65`** (`ch_01`: 5, `ch_02`: 23, `ch_03`: 15, `ch_04`: 8, `ch_05`: 14); **`0`** all-caps `LORD`.
- **`5:8` `H430` (`אֱלֹהִים`):** Strictly lowercase foreign **`gods`** across all three tiers.
- **Poetry & 101-Line Cola Lock:** `ch_01..04` (`114` vv) and `5:1` (`1` v) retain `is_poetry: false` with `0` `\n`. **`5:2–31`** (`30` vv) retain `is_poetry: true` with **zero `\n` added or removed** and exact `OAV = OLV = ODV` line-count parity matching `brief_JDG.md` §4.2 (`101` lines total; `5:31` = `3` lines).
- ***Ketiv/Qere* Hard Lock (`2/2`):** `1:27` (*Qere* `inhabitants of Dor`) and `4:11` (*Qere* `Zaanannim`) follow *Qere* in all main tiers and retain both `Ketiv` and `Qere` in `exegetical_note`.
- **Pass 2A Surgical Fixes Preserved 100%:**
  1. `3:16` `OLV`: retains `a short cubit long`.
  2. `5:1` `exegetical_note`: retains `8 [8:1 frag./disputed]`.
  3. `5:13` `OLV` / `ODV` line 1: retains `Then down marched the remnant to the nobles—the people;` / `Then the remnant of the people marched down with the nobles;`.
  4. `5:14` `OAV` line 4: retains `and from Zebulun those-wielding [the] rod [staff] of a scribe [muster-officer].`.
- **Formatting & Register Gates:** `0` straight ASCII quotes (`'`/`"`); `100%` balanced curly quotes (`export_bible.check_curly_balance`); `0` stray `*`/`_`/`` ` `` in `exegetical_note`; `0` single `[...]` in `OLV`/`ODV`; `0` `shall` or contractions in `ODV`; `0` archaic verb/pronoun leaks (`behold`, `unto`, `thou`, `thee`, `thy`, etc.) in `ODV`; `0` double/edge/newline-adjacent spaces across all 145 verses × 4 fields; all word-to-token ratios inside `[0.89, 3.00]` (well within `[0.85, 4.20]`).

---

## 2. Clean-Room & Literary Highlights

1. **Refrain Tightening (`2:11; 3:7, 12; 4:1`):** Replaced the ubiquitous modern commercial cadence *“did what was evil in the sight of”* with the concrete Hebrew idiom **`in the eyes of Yahweh`** (`OLV`) / **`in Yahweh’s eyes`** (`ODV`), matching `בְּעֵינֵי יְהוָה` while keeping all four occurrences 100% locked.
2. **Literal Hebrew Accuracy Gains:**
   - `2:1` restored **`forever`** (`לְעוֹלָם`) in `OLV`/`ODV` while breaking the 8-word ESV/NIV echo (*“I will never break my covenant with you”*).
   - `2:4` restored singular **`their voice`** (`קוֹלָם`) while breaking ESV’s *“lifted up their voices and wept.”*
   - `2:15` replaced ESV’s *“warned”* with literal **`spoken`** (`דִּבֶּר`) in `OLV`/`ODV`.
   - `3:19–20` restored the deliberate Hebrew **`דָּבָר`** pun (*“secret word”* / *“word from God”*) in `OLV` (and *“secret word”* in `3:19` `ODV`), breaking ESV/NIV *“message”* clones.
   - `3:20, 23–25` harmonized **`upper chamber`** consistently across all four `OLV` occurrences (breaking ESV’s *“doors of the roof chamber behind him”*).
   - `4:7, 13` aligned **`wadi Kishon`** in `OLV` (matching `OAV` and the seasonal torrent in `5:21`).
   - `5:15` line 3 restored singular **`he sped`** (`שֻׁלַּח`), breaking the 8-word ESV echo (*“into the valley they rushed at his heels”*), and `5:15–16` harmonized **`divisions of Reuben`** across `OLV` and `ODV`.
3. **Song of Deborah (`JDG 5:2–31`):** High-priority poetic sections (`5:4–5` Sinai march, `5:12` *Awake, awake, Deborah!*, `5:20` storm-star warfare, `5:24–27` Jael, `5:31` closing wish) were audited line-by-line against ESV, NIV, NASB, NRSV, NLT, CSB, NKJV, and BSB. Seven surgical line-preserving edits eliminated the remaining 6–9 word commercial echoes (`5:3` line 4, `5:9` line 1, `5:10` line 2, `5:11` line 4, `5:12` line 2, `5:15` lines 3–4, `5:16` line 3) and elevated diction (e.g., *sovereigns*, *sing psalms to Yahweh*, *lift up a song*).

---

## 3. Itemized Log of All `65` Surgical Edits

### 3.1 Judges 1 (`ch_01.json` — `9` edits)

| Verse | Tier | Echo / Issue Addressed | Updated Rendering (excerpt or full line) |
|---:|---|---|---|
| `1:4` | `OLV` | 8w ESV *“gave the Canaanites and the Perizzites into their hand, and they defeated”* | `So Judah marched up; Yahweh delivered the Canaanites and the Perizzites into their grasp, and at Bezek they struck down ten thousand of their men.` |
| `1:5` | `OLV` | 9w ESV *“fought against him, and defeated the Canaanites and the Perizzites”* | `At Bezek they met Adoni-bezek, engaged him in battle, and routed the Canaanites and the Perizzites.` |
| `1:14` | `ODV` | 6w NIV/CSB *“What can I do for you?”* | `…Caleb asked her, “What is it you need?”` |
| `1:16` | `OLV` | 12w ESV *“into the wilderness of Judah, which lies in the Negeb near Arad”* | `…into the Judean wilderness stretching across the Negeb of Arad; and they went and settled among the people.` |
| `1:19` | `OLV` | 16w ESV *“took possession of the hill country … could not drive out the inhabitants of the plain, because they had chariots of iron”* | `And Yahweh was with Judah, so he took the hill country as his possession; yet he could not expel those who lived on the plain, for they possessed chariots of iron.` |
| `1:24` | `OLV` | 8w ESV *“saw a man coming out of the city”* | `The scouts caught sight of a man leaving the city…` |
| `1:29` | `OLV` | 8w ESV *“drive out the Canaanites who lived in Gezer”* | `Neither did Ephraim expel the Canaanites dwelling in Gezer; so the Canaanites remained among them in Gezer.` |
| `1:30` | `OLV` | 8w ESV *“Zebulun did not drive out the inhabitants of Kitron”* + 6w *“so the Canaanites lived among them”* | `Nor did Zebulun expel those who dwelt in Kitron or in Nahalol; so the Canaanites stayed among them, though subjected to forced labor.` |
| `1:36` | `OLV` | 16w ESV *“And the border of the Amorites ran from the ascent of Akrabbim, from Sela and upward.”* | `The boundary of the Amorites stretched from the Ascent of Akrabbim, upward from Sela.` |

### 3.2 Judges 2 (`ch_02.json` — `17` edits)

| Verse | Tier(s) | Echo / Issue Addressed | Updated Rendering |
|---:|---|---|---|
| `2:1` | `OLV`, `ODV` | 8w ESV/NIV *“I will never break my covenant with you”*; restore `לְעוֹלָם` | `OLV`: `…‘I will not annul my covenant with you forever;` / `ODV`: `…promised on oath to your ancestors, pledging, ‘I will not break my covenant with you, ever.` |
| `2:2` | `OLV` | 11w ESV *“you shall make no covenant with the inhabitants of this land”* + 6w *“you have not obeyed my voice”* | `and as for you, you shall enter into no covenant with those who live in this land; you shall pull down their altars.’ Yet you have refused to heed my voice. What deed is this you have done?` |
| `2:3` | `OLV` | 16w ESV *“they shall become thorns in your sides, and their gods shall be a snare to you”* | `Therefore I also declare, ‘I will not drive them out ahead of you; instead, they shall prove thorns at your sides, and their gods shall be a trap to you.’”` |
| `2:4` | `OLV` | 8w ESV *“the people lifted up their voices and wept”*; singular `קוֹלָם` | `…the people raised their voice aloud and wept.` |
| `2:7` | `OLV` | 10w ESV *“and all the days of the elders who outlived Joshua”* + 10w *“all the great work…”* | `The people served Yahweh throughout Joshua’s lifetime and throughout the days of the elders who survived him—those who had beheld every great work Yahweh had accomplished for Israel.` |
| `2:10` | `OLV` | 9w ESV *“And all that generation also were gathered to their fathers”* | `Every member of that generation too was gathered to their fathers; after them rose another generation that knew neither Yahweh nor the work he had accomplished for Israel.` |
| `2:11` | `OLV`, `ODV` | Refrain lock (`בְּעֵינֵי יְהוָה`) — breaks 8w commercial *“did what was evil in the sight of”* | `OLV`: `…in the eyes of Yahweh…` / `ODV`: `…in Yahweh’s eyes…` |
| `2:12` | `OLV`, `ODV` | 13w ESV/NIV *“the God of their fathers/ancestors, who had brought them out of the land of Egypt”* | `OLV`: `They forsook Yahweh, their fathers’ God who brought them out of Egypt, and pursued other gods drawn from the surrounding peoples; they bowed low before them and provoked Yahweh to anger.` / `ODV`: `They deserted Yahweh, their ancestors’ God who led them out of Egypt, and followed other gods—the deities of the neighboring peoples—bowing down before them and stirring Yahweh to anger.` |
| `2:14` | `OLV` | 16w ESV *“he sold them into the hand of their surrounding enemies, so that they could no longer”* | `Then Yahweh’s anger blazed against Israel. He gave them over to raiders who despoiled them, and sold them into the grasp of the enemies encircling them, so that they could no longer hold their ground against their foes.` |
| `2:15` | `OLV`, `ODV` | ESV *“warned”* → literal `דִּבֶּר` (*spoken*) | `…just as Yahweh had spoken and just as Yahweh had sworn to them…` |
| `2:16` | `OLV` | 9w ESV *“out of the hand of those who plundered them”* | `Then Yahweh raised up judges, who delivered them from the hand of their plunderers.` |
| `2:17` | `OLV` | 8w ESV *“after other gods and bowed down to them”* | `Yet even their judges they refused to heed; instead, they prostituted themselves to other gods and bowed low before them. Swiftly they strayed from the path their fathers had walked in obeying Yahweh’s commandments; they would not follow it.` |
| `2:18` | `OLV` | Triple ESV runs (7w, 10w, 7w) | `Every time Yahweh raised up judges for them, Yahweh stood with the judge and rescued them from their enemies’ grasp for all the judge’s days; for Yahweh took compassion on their groaning beneath those who oppressed and crushed them.` |
| `2:19` | `OLV` | 8w ESV *“drop any of their practices or their stubborn way”* | `Yet whenever the judge died, they turned back and acted more corruptly than their fathers, pursuing other gods to serve them and bow low before them; they would not let go of a single one of their deeds or their stubborn path.` |
| `2:20` | `OLV` | 7w ESV *“my covenant that I commanded their fathers”* | `So Yahweh’s anger blazed against Israel, and he declared, “Because this nation has violated the covenant I enjoined upon their fathers and refused to heed my voice,` |
| `2:21` | `OLV` | 14w ESV *“I will no longer drive out before them any of the nations that Joshua left”* | `I myself will no longer dispossess before them even one of the nations Joshua left when he died.”` |
| `2:23` | `OLV` | 6w ESV *“them into the hand of Joshua”* | `…and did not deliver them into Joshua’s hand.` |

### 3.3 Judges 3 (`ch_03.json` — `15` edits; Pass 2A `3:16` preserved!)

| Verse | Tier(s) | Echo / Issue Addressed | Updated Rendering |
|---:|---|---|---|
| `3:4` | `OLV` | 9w ESV *“which he commanded their fathers by the hand of Moses”* | `They remained to test Israel by them, to discern whether they would obey Yahweh’s commandments, which he issued to their fathers through Moses’s hand.` |
| `3:7` | `OLV`, `ODV` | Refrain lock (`בְּעֵינֵי יְהוָה`) | `OLV`: `…in the eyes of Yahweh…` / `ODV`: `…in Yahweh’s eyes…` |
| `3:10` | `OLV` | 6w ESV *“his hand prevailed over Cushan-rishathaim”* | `…so that his hand overpowered Cushan-rishathaim.` |
| `3:12` | `OLV`, `ODV` | Refrain lock (`בְּעֵינֵי יְהוָה`, both occurrences) | `OLV`: `…in the eyes of Yahweh…` (2×) / `ODV`: `…in Yahweh’s eyes…` (2×) |
| `3:13` | `OLV` | 8w ESV *“He gathered to himself the Ammonites and the Amalekites”* | `Eglon rallied to his side the Ammonites and the Amalekites, marched out and struck Israel down, and took possession of the City of Palms.` |
| `3:17` | `OLV` | **17w verbatim ESV clone** | `He brought the tribute near to Eglon king of Moab. Now Eglon was an exceedingly fat man.` |
| `3:18` | `OLV` | 8w ESV *“had finished presenting the tribute, he sent away the”* | `Once Ehud had finished delivering the tribute, he dismissed the bearers who had carried it.` |
| `3:19` | `OLV`, `ODV` | 9w + 8w ESV echoes; restore `דָּבָר` pun | `OLV`: `Yet he himself turned back at the carved stones beside Gilgal and declared, “I bear a secret word for you, O king.” “Silence!” the king ordered. So every attendant withdrew from his presence.` / `ODV`: `…“I have a secret word for you, Your Majesty.”…` |
| `3:20` | `OLV`, `ODV` | 14w ESV (`OLV`) + 8w NIV/ESV (`ODV`) | `OLV`: `Ehud entered to him where he sat alone in his cool upper chamber and said, “I bear a word from God for you.” At that, he rose from his throne.` / `ODV`: `…“God has a message for you.”…` |
| `3:22` | `OLV` | 7w + 6w ESV echoes | `The very hilt sank in after the blade, and the fat sealed around the blade, for Ehud did not withdraw the dagger from his belly; and the waste came out.` |
| `3:23` | `OLV` | 7w ESV *“doors of the roof chamber behind him”*; harmonize `upper chamber` | `Then Ehud went out into the colonnade, shut the doors of the upper chamber behind him, and bolted them.` |
| `3:24` | `OLV` | Harmonize `upper chamber` with `3:20, 23` | `…behold, the doors of the upper chamber stood locked…` |
| `3:25` | `OLV` | Harmonize `upper chamber` with `3:20, 23–24` | `…still he did not open the doors of the upper chamber…` |
| `3:28` | `OLV` | Two 6w ESV echoes | `…They marched down behind him, seized the Jordan fords facing Moab, and allowed no one to cross.` |
| `3:30` | `OLV` | **18w verbatim ESV clone** | `Thus Moab was subdued on that day beneath Israel’s hand, and the land had rest eighty years.` |

### 3.4 Judges 4 (`ch_04.json` — `17` edits; *Qere* `Zaanannim` in `4:11` preserved!)

| Verse | Tier(s) | Echo / Issue Addressed | Updated Rendering |
|---:|---|---|---|
| `4:1` | `OLV`, `ODV` | Refrain lock (`בְּעֵינֵי יְהוָה`) | `OLV`: `…in the eyes of Yahweh…` / `ODV`: `…in Yahweh’s eyes…` |
| `4:2` | `OLV` | 14w + 11w ESV echoes | `So Yahweh sold them into the power of Jabin king of Canaan, who ruled in Hazor; Sisera, who dwelt in Harosheth-hagoyim, was the commander of his army.` |
| `4:4` | `OLV` | **14w verbatim ESV clone** | `At that time Deborah, a prophetess and wife of Lappidoth, was judging Israel.` |
| `4:5` | `OLV` | 10w ESV *“between Ramah and Bethel in the hill country of Ephraim”* | `…in the Ephraimite hill country…` |
| `4:7` | `OLV` | 9w ESV + exact `נַחַל` (*wadi*) | `…at the wadi Kishon with his chariots and his multitude, and I will deliver him into your hand’?”` |
| `4:8` | `OLV` | **18w verbatim ESV clone** | `Barak answered her, “If you go with me, I shall go; yet if you will not go with me, I shall not go.”` |
| `4:9` | `OLV` | 10w + 8w ESV echoes | `“I shall certainly go with you,” she replied; “yet no glory shall be yours upon this road you are taking, for Yahweh will sell Sisera into a woman’s hand.” So Deborah rose and traveled with Barak to Kedesh.` |
| `4:11` | `OLV` | 17w ESV echo (keeps *Qere* `Zaanannim`) | `Now Heber the Kenite had parted company with the Kenites—the descendants of Hobab, Moses’s father-in-law—and stretched his tent as far as the oak at Zaanannim, beside Kedesh.` |
| `4:13` | `OLV` | 6w ESV; harmonize `wadi Kishon` with `4:7` | `…from Harosheth-hagoyim to the wadi Kishon.` |
| `4:16` | `OLV` | 7w ESV *“fell by the edge of the sword”* | `…and all Sisera’s host fell beneath the edge of the sword; not even one remained.` |
| `4:17` | `OLV` | 11w ESV *“to the tent of Jael, the wife of Heber the Kenite”* (retains pluperfect `had fled`) | `Meanwhile Sisera had fled on foot to the tent of Jael, wife of Heber the Kenite, for peace held between Jabin king of Hazor and Heber the Kenite’s house.` |
| `4:18` | `OLV` | 9w ESV *“So he turned aside to her into the tent”* | `Jael stepped out to greet Sisera and urged him, “Turn in, my lord, turn in to me; fear nothing.” So he turned in to her inside the tent, and she threw a heavy coverlet over him.` |
| `4:19` | `OLV`, `ODV` | 11w + 7w ESV echoes | `OLV`: `“Pray give me a sip of water,” he asked her, “for I am parched with thirst.” So she untied a milk-skin, let him drink, and covered him over once more.` / `ODV`: `“Please, let me have a little water to drink,” he told her.…` |
| `4:20` | `OLV` | Dramatic tightening & freshness | `“Stand watch at the tent opening,” he told her. “Should anyone come and question you, ‘Is any man here?’ answer, ‘No.’”` |
| `4:21` | `OLV` | 9w ESV *“But Jael, the wife of Heber, took a tent peg”* | `Then Jael, Heber’s wife, reached for a tent peg and took a mallet in her hand; stealing quietly over to him, she drove the peg straight through his temple until it sank deep into the earth—for he lay fast asleep and spent. So he died.` |
| `4:22` | `OLV`, `ODV` | 10w + 7w ESV (`OLV`); 11w NIV (`ODV`) | `OLV`: `And behold, Barak came up in pursuit of Sisera! Jael stepped out to greet him and called, “Come; let me show you the man you seek.” He followed her inside, and there lay Sisera—fallen dead, the tent peg driven through his temple!` / `ODV`: `…“Come inside—let me show you the man you are chasing.” When he went in with her, there lay Sisera…` |
| `4:24` | `OLV` | 6w ESV *“pressed harder and harder against Jabin”* | `And the hand of the sons of Israel grew steadily heavier against Jabin king of Canaan, until they completely cut off Jabin king of Canaan.` |

### 3.5 Judges 5 — Song of Deborah (`ch_05.json` — `7` line-preserving edits; `101/101/101` locked; all Pass 2A edits preserved!)

| Verse | Tier & Line | Echo / Issue Addressed | Before | After |
|---:|---|---|---|---|
| `5:3` | `OLV` lines 2, 4 | Refine `potentates`; break 9w ESV *“I will make melody to Yahweh, the God of Israel.”* | `give ear, O potentates!` / `I will make melody to Yahweh, the God of Israel.` | `give ear, O sovereigns!` / `I will sing psalms to Yahweh, the God of Israel.` |
| `5:9` | `OLV` line 1 | Break ESV *“My heart goes out to”* | `My heart goes out to Israel’s commanders,` | `My heart is with Israel’s commanders,` |
| `5:10` | `OLV` line 2 | Break 6w ESV *“you who sit on rich carpets”* | `you who sit upon rich carpets,` | `you who sit upon rich woven rugs,` |
| `5:11` | `OLV` line 4 | Break 9w ESV *“Then down to the gates marched the people of Yahweh.”* | `Then down to the gates marched the people of Yahweh.` | `Then Yahweh’s people marched down to the gates.` |
| `5:12` | `OLV` line 2 | Distance from ESV *“break out in a song”* | `Awake, awake, break forth in song!` | `Awake, awake, lift up a song!` |
| `5:15` | `OLV` lines 3–4 | Break 8w ESV *“into the valley they rushed at his heels”*; restore sg. `שֻׁלַּח`; harmonize `divisions` | `into the valley they rushed at his heels.` / `Among the clans of Reuben,` | `down into the valley he sped at his heels.` / `Among the divisions of Reuben,` |
| `5:16` | `OLV` line 3 | Harmonize `divisions` with `5:15` line 4 and `ODV` | `Among the clans of Reuben,` | `Among the divisions of Reuben,` |

---

## 4. Scope Compliance & Handoff to Pass 3
- **Modified files (strictly within scope):**
  - `json/ot/JDG/ch_01.json`
  - `json/ot/JDG/ch_02.json`
  - `json/ot/JDG/ch_03.json`
  - `json/ot/JDG/ch_04.json`
  - `json/ot/JDG/ch_05.json`
- **Report written:** `audit/OT_JDG_01_05_literary_audit.md`
- **Untouched:** `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS`, `JDG/ch_06..21.json`, `1SA`, `data/nt/`, `translations/nt/`, and `auditor_model` (`""` across all 5 chapter JSONs).
- **Ready for Pass 3** (Two-Stage Blind Back-Translation Audit & final `auditor_model` stamp).
