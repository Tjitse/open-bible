# Wave 2 Pass 2B — Literary Cadence, Poetic Lineation & Clean-Room Originality Audit: Genesis 19–25 (`GEN 19–25`)

- **Corpus Audited:** `GEN 19–25` (7 chapters, 19 pericopes, **235 verses**: `38 + 18 + 34 + 24 + 20 + 67 + 34`)
- **Files Audited & Updated:** `json/ot/GEN/ch_19.json` – `ch_25.json`
- **Cross-Checks:** `CHARTER.md` v2.0 (Section 5), `data/ot/glossary_pentateuch.json` (83 locked entries), `data/ot/GEN/ch_19.json` – `ch_25.json` (WLC/OSHB source tokens), and `exports/audit/OT_GEN_19_25_fidelity_audit.md` (Pass 2A baseline preserved 100%)
- **Total Surgical Replacements Applied:** **94** across **92 distinct verse-tier slots** (`ch_19`: 27 replacements / 26 slots; `ch_20`: 8; `ch_21`: 14; `ch_22`: 8; `ch_23`: 5; `ch_24`: 26 replacements / 25 slots; `ch_25`: 6)
- **Post-Edit Automated Validation (`pipeline/export_bible.py:audit_ot_chapter`):** **`PASS` — 7/7 chapters, `0 errors, 0 warnings`**

---

## 1. Executive Summary & Hard Gates

Pass 2B audited all 235 verses across all three tiers (`OAV`, `OLV`, `ODV`) for **poetic lineation & balanced cola** (`24:60`, `25:23`), **narrative pacing & formal symmetry** (Sodom/Lot, Abimelech, Isaac/Hagar/Beersheba, the stark Akedah, Machpelah negotiation, Rebekah & the servant’s retelling, *toledot* & birthright scenes), **Hebrew wordplay & concrete imagery**, **clean-room originality** (breaking accidental verbatim runs of ESV, NIV, NRSV, NASB, NLT, CSB, NJPS, and KJV archaisms), **register consistency** (`0` `ODV` contractions, `0` `ODV` `shall`), and **inter-tier distinction** (cutting `OLV`/`ODV` ≥10-word overlaps from **37 down to 4** unavoidable genealogical/direct-command phrases, and ≥8-word overlaps from **79 down to ~21**).

| Hard Gate | Requirement | Final Result |
| :--- | :--- | :---: |
| **Divine Name (`H3068`)** | `39/39` WLC → `YHWH` (`OAV`), `Yahweh` (`OLV`/`ODV`) | **PASS (`39/39/39`)** |
| **All-Caps `LORD`** | `0` in main tiers | **PASS (`0`)** |
| **Single `[...]` in `OLV`/`ODV`** | `0` | **PASS (`0`)** |
| **Straight ASCII Quotes (`'`/`"`)** | `0` across all 4 fields | **PASS (`0`)** |
| **Balanced Curly Quotes (`“ ”`)** | 100% balanced per chapter & tier | **PASS (`100%`)** |
| **Stray Markdown `*italic*` in notes** | `0` | **PASS (`0`)** |
| **Stray `\n` Outside Poetry** | `0` | **PASS (`0`)** |
| **`is_poetry: true` Flags** | Strictly `24:60` and `25:23` with `\n` | **PASS (`2/2 exact`)** |
| **`shall` in `ODV`** | `0` | **PASS (`0`)** |
| **Contractions in `ODV`** | Harmonized with `GEN 1–11` Pass 2B (`0`) | **PASS (`0`, down from 12)** |
| **Archaic KJV-isms (`lest`, `exceedingly`, `ODV slay`, `ODV maidservant`)** | `0` | **PASS (`0`)** |
| **Duplicate Consecutive Words** | `0` | **PASS (`0`)** |
| **Pass 2A Note Fixes Preserved** | `23:15`, `23:16`, `24:27` Swete LXX precision fixes | **PASS (`3/3 intact`)** |
| **NT Echoes Preserved** | `19:26`, `21:10`, `21:12`, `22:2`, `22:16–18`, `25:23`, `25:31–34` | **PASS (`100%`)** |

### Chapter Summary

| Chapter | Verses | Edits (Slots) | `H3068` (`WLC`/`OAV`/`OLV`/`ODV`) | `OAV` `“/”` | `OLV` `“/”` | `ODV` `“/”` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`GEN 19`** | 38 | 26 | `7/7/7/7` | 14/14 | 14/14 | 19/19 |
| **`GEN 20`** | 18 | 8 | `1/1/1/1` | 10/10 | 10/10 | 9/9 |
| **`GEN 21`** | 34 | 14 | `3/3/3/3` | 11/11 | 11/11 | 12/12 |
| **`GEN 22`** | 24 | 8 | `5/5/5/5` | 15/15 | 16/16 | 19/19 |
| **`GEN 23`** | 20 | 5 | `0/0/0/0` | 6/6 | 6/6 | 6/6 |
| **`GEN 24`** | 67 | 25 | `19/19/19/19` | 28/28 | 28/28 | 33/33 |
| **`GEN 25`** | 34 | 6 | `4/4/4/4` | 6/6 | 6/6 | 8/8 |
| **TOTAL** | **235** | **92 slots (94 edits)** | **`39/39/39/39`** | **100%** | **100%** | **100%** |

---

## 2. Poetic Lineation Audit (`GEN 24:60` and `GEN 25:23`)

Only **`24:60`** and **`25:23`** carry `is_poetry: true`, both with explicit `\n` cola breaks across all three tiers (`OAV`, `OLV`, `ODV`); all remaining **233 verses** are `is_poetry: false` with `0` embedded newlines.

### `GEN 24:60` (Wedding Benediction Echoing `22:17`)
- **`OAV`:**
  > And they blessed Rebekah and said to her,
  > “Our sister, you—become thousands of ten-thousand,
  > and may your seed possess [the] gate of those who hate him!”
- **`OLV` *(edited)*:**
  > And they blessed Rebekah and said to her:
  > “Our sister, may you increase to thousands of ten thousands,
  > and may your offspring possess the gate of those who hate them!”
- **`ODV`:**
  > They blessed Rebekah with these words:
  > “Our sister, may you become the mother of countless thousands,
  > and may your descendants take possession of the gates of those who hate them!”
- **Assessment:** Balanced 2-colon benediction mirroring `22:17` (`possess the gate` / `take possession of the gates`). Swapping `OLV` `become` → **`increase to`** broke the near-verbatim ESV echo (`may you become thousands of ten thousands`) while preserving collective `offspring` (`זֶרַע`) and exact gate imagery.

### `GEN 25:23` (Prenatal Oracle to Rebekah)
- **`OAV`:**
  > And YHWH said to her:
  > “Two nations [are] in your womb,
  > and two peoples from your inward-parts shall be divided;
  > and [one] people from [the other] people shall be stronger,
  > and [the] older [greater] shall serve [the] younger.”
- **`OLV`:**
  > And Yahweh said to her:
  > “Two nations are in your womb,
  > and two peoples from your body shall be parted;
  > one people shall be stronger than the other,
  > and the older shall serve the younger.”
- **`ODV`:**
  > Yahweh answered her:
  > “Two nations are inside your womb,
  > and two peoples emerging from you will separate;
  > one people will grow stronger than the other,
  > and the older will serve the younger.”
- **Assessment:** Exemplary 4-colon / 2-bicolon symmetry (`Two nations` // `two peoples`, `stronger` // `older shall serve younger`). `OLV` keeps the exact **ROM 9:12** echo (`and the older shall serve the younger`) and swaps ESV’s `divided` for `parted`; `ODV` uses crisp contemporary `will`. **No edit needed.**

---

## 3. Narrative Pacing, Wordplay & Concrete Imagery Audit

| Locus | Hebrew Feature / Narrative Craft | Final Rendering Verification | Status |
| :--- | :--- | :--- | :---: |
| **`19:8`** | `בְּעֵינֵיכֶם` / `בְּצֵל קֹרָתִי` | `OLV` restored concrete **`what is good in your eyes`** and **`beneath the shadow of my roof`** | **PASS** |
| **`19:14`** | `מְצַחֵק` (*laughing/joking*, root `צחק`) | `OAV` `joking [laughing]`; `OLV` restored **`in the eyes of his sons-in-law`** | **PASS** |
| **`19:16`** | `חֶמְלָה` (*compassion*) + urgent rescue | `OLV` foregrounded **`In Yahweh’s compassion for him, the men grasped his hand…`** | **PASS** |
| **`19:24, 28, 29`** | Judgment cadence, `כִּבְשָׁן` (*kiln*), `הֲפֵכָה`/`בַּהֲפֹךְ` | `OLV` rhythmic **`out of the heavens`**, **`like smoke from a kiln`**, **`sent Lot out from the overthrow as he overthrew`** | **PASS** |
| **`20:16`** | `כְּסוּת עֵינַיִם` (*covering of eyes*) | `OAV`/`OLV` retain concrete **`covering of eyes`** / **`covering of the eyes`**; `ODV` clarifies public vindication | **PASS** |
| **`21:6, 9`** | `צָחַק` laughter pun (`יִצְחָק` ↔ `מְצַחֵק`) | `21:6` preserves **`laughter` / `laugh`** across all 3 tiers; **`21:9` `OLV` restored `laughing in mockery`** (linking `19:14 → 21:3 → 21:6 → 21:9`!) | **PASS** |
| **`21:27, 31, 32`** | `כָּרַת בְּרִית` (*cut a covenant*) & Beersheba | `OLV` **`struck a covenant`** (21:27, 32) echoes forceful `כָּרַת` and breaks ESV; `21:31` `ODV` surfaces both *Oath* and *Seven* | **PASS** |
| **`22:6, 8, 10, 13, 14`** | Akedah minimalism, `יִרְאֶה` (*see/provide*), `לִשְׁחֹט` | `OLV` twin refrain **`So the two of them walked on together.`** (`22:6, 8`); `22:8` preserves *see*; `22:10` `ODV` **`slaughter`** (replaces archaic `slay`); `22:14` `OLV` **`Upon Yahweh’s mountain it shall be provided.`** | **PASS** |
| **`23:10, 15, 17, 20`** | Formal Hittite gate negotiation & legal deed | `23:10` `OLV` crisp **`all who entered his city gate`**; `23:15` `OLV` dignified **`Now bury your dead.`**; `23:17, 20` formal **`was deeded over`** | **PASS** |
| **`24:11, 27, 48, 57`** | Sole Hiphil `וַיַּבְרֵךְ`, twin blessings, `פִּיהָ` | `24:11` **`kneel`** across all 3 tiers; `24:27`/`48` mirror symmetry (`Yahweh, the God of my master Abraham, who has/had led me`); `24:27` `OLV` **`withheld`** (breaks ESV); `24:57` idiomatic **`ask her own mind` / `what she wants`** | **PASS** |
| **`25:12, 19`** | *Toledot* (`H8435`) harmonized with `GEN 2:4` | Both headings intact; `OLV` preserves `GEN 16`-locked `maidservant` (`25:12`, `21:12`), while `ODV` uses **`servant`** (`25:12`) | **PASS** |
| **`25:25–26, 29–34`** | Esau/Jacob/Edom puns & staccato climax | `25:25` **`ruddy`** / **`hairy cloak`**; `25:26` **`grasping Esau’s heel`**; `25:30` `OLV` **`red—that red stew—for I am spent!`** (raw `הָאָדֹם הָאָדֹם` stutter + echoes `25:29` `spent`); `25:34` crisp 5-verb climax | **PASS** |

---

## 4. Clean-Room Originality & Inter-Tier Distinction

### Major Commercial Echoes Eliminated
- **ESV/NRSV/NIV/NASB/KJV runs broken** in `OLV` (`19:5, 8, 10, 12, 14, 15, 16, 17, 19, 24, 28, 29, 30`; `20:8, 11`; `21:9, 11, 27, 32, 33`; `22:13, 14`; `23:10, 15`; `24:1, 7, 11, 27, 60`; `25:8, 30`) and `ODV` (`19:2, 13, 25, 37, 38`; `20:1, 2, 11, 12, 17`; `21:2, 5, 7, 14, 19, 21, 25, 29`; `22:2, 3, 6, 10, 16, 18`; `23:9, 10, 16`; `24:3, 10, 14, 16, 19, 30, 33, 35, 37, 40, 41, 45, 46, 47, 49, 51, 57, 61, 65, 67`; `25:6, 9, 12, 17`).
- **Highlighted 14–22w verbatim runs broken:**
  - `25:8` `OLV` (22w ESV run broken → *at a good gray-haired age, old and full of days, and was gathered to his people.*)
  - `25:9` `ODV` (22w ESV/`OLV` overlap broken)
  - `19:16` `OLV` (19w ESV run broken)
  - `24:51` `ODV` (19w overlap broken)
  - `24:35` `ODV` (18w ESV/`OLV` overlap broken)
  - `21:33` `OLV` (17w ESV run broken)
  - `22:13` `OLV` (16w ESV/`ODV` overlap broken)
  - `24:3` `ODV` (16w overlap broken)
  - `24:60` `OLV` (16w ESV poetic echo broken)
  - `19:24` `OLV` (14w ESV run broken), `19:29` `OLV` (14w ESV run broken)
- **Archaic KJV-isms eliminated:** `lest` (`19:15, 17, 19` `OLV`), `exceedingly` (`20:8`, `21:11` `OLV`), `slay` (`22:10` `ODV`), `maidservant` (`25:12` `ODV`). Intentional `Behold` (`הִנֵּה`) retained in `OLV` (matching `GEN 1–11` [12×] and `GEN 12–18` [14×]), and `maidservant` retained in `OLV` (`21:12`, `25:12`) to match `GEN 16`.
- **`ODV` contractions eliminated:** All **12** instances (`19:7, 8, 9, 17 [2×], 20 [2×], 31, 32, 34`; `20:5`; `21:26`), yielding **`0` contractions** and **`0` `shall`** across all 235 `ODV` verses.
- **Unexpressed additions trimmed:** Dropped unexpressed `shoulders` in `22:6` `ODV`; restored exact `bread` (`לֶחֶם`) in `21:14` `ODV` (replacing `some food`).
- **Residual `OLV`/`ODV` ≥10-word overlaps (4 total, all natural/unavoidable):**
  - `22:21` (11w): `uz his firstborn buz his brother kemuel the father of aram` (proper-name genealogy)
  - `24:47` (10w): `then i asked her whose daughter are you ’ she` (core dialogue question)
  - `19:8` (10w): `a man let me bring them out to you and` (direct Hebrew clause)
  - `19:15` (10w): `take your wife and your two daughters who are here` (direct angelic command)

---

## 5. Complete Itemized Edit Log (92 Verse-Tier Slots)

### `GEN 19` (26 slots, 27 replacements)
- **`19:2` (`ODV`):** `we will spend the night in the town square.”` → `we will sleep out in the open square.”` *(breaks 9w overlap/ESV echo)*
- **`19:5` (`OLV`):** `who came to you tonight? Bring them out to us, that we may know them.”` → `who came to you this night? Bring them out to us so that we may know them!”` *(breaks ESV/NRSV verbatim)*
- **`19:7` (`ODV`):** `don’t do such a wicked thing!` → `do not commit such a wicked act!` *(removes contraction & `do…do`)*
- **`19:8` (`OLV`):** `who have not known any man. Let me bring them out to you, and do with them as you see fit; only do nothing to these men, since they have come under the shelter of my roof.”` → `who have not known a man; let me bring them out to you, and do to them what is good in your eyes. Only do no harm to these men, because they have come beneath the shadow of my roof.”` *(restores `עַיִן` & `צֵל` concrete imagery; breaks ESV)*
- **`19:8` (`ODV`):** `Only don’t harm these men` → `Only do not harm these men` *(removes contraction)*
- **`19:9` (`ODV`):** `We’ll treat you even worse than them!”` → `We will treat you even worse than them!”` *(removes contraction)*
- **`19:10` (`OLV`):** `But the men reached out their hands, pulled Lot into the house with them, and shut the door.` → `But the men reached out, drew Lot back inside with them, and shut the door.` *(breaks ESV & 8w overlap)*
- **`19:12` (`OLV`):** `Have you anyone else here? Sons-in-law, sons, daughters, or anyone else you have in the city—bring them out of this place,` → `Whom else do you have here? A son-in-law, your sons, your daughters, and all who belong to you in the city—bring them out from this place,` *(closer to sg. `חָתָן`; breaks ESV & 11w overlap)*
- **`19:13` (`ODV`):** `The outcry against its people has grown overwhelming before Yahweh, and Yahweh has sent us to destroy it.”` → `The outcry against them has grown enormous before Yahweh, so Yahweh has dispatched us to destroy it.”` *(breaks 10w overlap; preserves 2× `Yahweh`)*
- **`19:14` (`OLV`):** `Up! Get out of this place, for Yahweh is about to destroy the city!” Yet to his sons-in-law he seemed to be joking.` → `Arise! Leave this place, for Yahweh is about to destroy the city!” Yet in the eyes of his sons-in-law he seemed to be joking.` *(breaks ESV; restores `קוּמוּ` & `בְּעֵינֵי`)*
- **`19:15` (`OLV`):** `Up! Take your wife and your two daughters who are here, lest you be swept away in the punishment of the city.”` → `Arise! Take your wife and your two daughters who are here, so that you are not swept away in the city’s punishment.”` *(2-step edit: removes `lest`; breaks ESV & 16w `OLV`/`ODV` overlap)*
- **`19:16` (`OLV`):** `So the men seized him and his wife and his two daughters by the hand—Yahweh being merciful to him—and brought him out and set him outside the city.` → `In Yahweh’s compassion for him, the men grasped his hand, his wife’s hand, and the hands of his two daughters; they brought him out and set him outside the city.` *(breaks 19w ESV run; honors `חֶמְלָה`)*
- **`19:17` (`OLV`):** `Do not look back or stop anywhere in the valley; flee to the hills, lest you be swept away.”` → `Do not look behind you, and do not linger anywhere in the valley; flee to the hills, or else you will be swept away.”` *(removes `lest`; honors `אַחֲרֶיךָ`; breaks ESV)*
- **`19:17` (`ODV`):** `Don’t look back, and don’t stop anywhere in the valley!` → `Do not look back, and do not stop anywhere in the valley!` *(removes 2 contractions)*
- **`19:19` (`OLV`):** `and you have shown me great steadfast love in saving my life. Yet I cannot escape to the hills, lest the disaster overtake me and I die.` → `and you have magnified your steadfast love toward me in preserving my life. Yet I cannot escape to the hills before disaster overtakes me and I die.` *(removes `lest`; honors `וַתַּגְדֵּל חַסְדְּךָ`; breaks ESV)*
- **`19:20` (`ODV`):** `and it’s just a little place. Please let me escape there—isn’t it only a tiny town?—and my life will be spared!”` → `and it is just a little place. Please let me escape there—is it not only a tiny town?—and my life will be spared!”` *(removes 2 contractions)*
- **`19:24` (`OLV`):** `Then Yahweh rained upon Sodom and Gomorrah sulfur and fire from Yahweh out of heaven.` → `Then Yahweh rained sulfur and fire down on Sodom and Gomorrah—from Yahweh, out of the heavens.` *(breaks 14w ESV & 8w overlap; matches pl. `הַשָּׁמַיִם`)*
- **`19:25` (`ODV`):** `He overthrew those cities and the entire valley, wiping out all the inhabitants of the cities and everything growing on the ground.` → `He devastated those cities and the whole valley, wiping out all who lived in them and every plant growing from the soil.` *(breaks 8w overlap)*
- **`19:28` (`OLV`):** `He looked down toward Sodom and Gomorrah and across all the land of the valley, and as he looked, behold, the smoke of the land rose like the smoke of a furnace.` → `Gazing down upon Sodom and Gomorrah and over the whole land of the valley, he looked—and behold, dense smoke rose from the land like smoke from a kiln.` *(breaks ESV & 9w overlap; matches `OAV` `kiln`)*
- **`19:29` (`OLV`):** `and brought Lot out of the midst of the overthrow, when he overthrew the cities in which Lot had lived.` → `and sent Lot out from the overthrow as he overthrew the cities where Lot had dwelled.` *(breaks 14w ESV; honors `וַיְשַׁלַּח` & `הֲפֵכָה`/`בַּהֲפֹךְ`)*
- **`19:30` (`OLV`):** `for he was afraid to stay in Zoar.` → `for he feared to dwell in Zoar.` *(breaks 8w overlap)*
- **`19:31` (`ODV`):** `there isn’t a single man left in the land` → `there is not a single man left in the land` *(removes contraction)*
- **`19:32` (`ODV`):** `Come, let’s get our father drunk` → `Come, let us get our father drunk` *(removes contraction)*
- **`19:34` (`ODV`):** `Let’s get him drunk` → `Let us get him drunk` *(removes contraction)*
- **`19:37` (`ODV`):** `gave birth to a son and named him Moab;` → `gave birth to a son and called him Moab;` *(breaks 9w overlap)*
- **`19:38` (`ODV`):** `gave birth to a son and named him Ben-ammi;` → `gave birth to a son and called him Ben-ammi;` *(breaks 10w overlap)*

### `GEN 20` (8 slots)
- **`20:1` (`ODV`):** `and settled between Kadesh and Shur,` → `and camped between Kadesh and Shur,` *(breaks 8w overlap)*
- **`20:2` (`ODV`):** `about his wife Sarah, “She is my sister.” So King Abimelech` → `of his wife Sarah, “She is my sister.” King Abimelech` *(breaks 8w overlap)*
- **`20:5` (`ODV`):** `Didn’t he himself tell me,` → `Did he not tell me himself,` *(removes contraction)*
- **`20:8` (`OLV`):** `and the men were exceedingly afraid.` → `and the men were greatly afraid.` *(removes `exceedingly`)*
- **`20:11` (`OLV`):** `and they will kill me on account of my wife.’` → `and they will put me to death because of my wife.’` *(breaks 12w ESV/`ODV` overlap)*
- **`20:11` (`ODV`):** `‘There is surely no fear of God in this place, and they will kill me to get my wife.’` → `‘Surely no one in this place fears God, and they will kill me to take my wife.’` *(breaks 12w overlap)*
- **`20:12` (`ODV`):** `Besides, she really is my sister—the daughter of my father, though not of my mother—` → `In fact, she really is my sister—born to my father, though not to my mother—` *(breaks 10w overlap)*
- **`20:17` (`ODV`):** `Then Abraham prayed to God, and God healed Abimelech, his wife, and his female servants,` → `So Abraham prayed to God, and God healed Abimelech, along with his wife and female servants,` *(breaks 13w ESV/`OLV` overlap)*

### `GEN 21` (14 slots)
- **`21:2` (`ODV`):** `and bore Abraham a son in his old age, at the exact appointed time God had promised him.` → `and gave birth to a son for Abraham in his old age, right at the appointed time God had promised him.` *(breaks 11w overlap)*
- **`21:5` (`ODV`):** `Abraham was one hundred years old when his son Isaac was born to him.` → `Abraham was one hundred years old at the birth of his son Isaac.` *(breaks 11w overlap)*
- **`21:7` (`ODV`):** `Yet here I have borne him a son in his old age!”` → `Yet I have given him a son even in his old age!”` *(breaks 10w overlap)*
- **`21:9` (`OLV`):** `whom she had borne to Abraham, mocking.` → `whom she had borne to Abraham, laughing in mockery.` *(restores `צחק` laughter wordplay)*
- **`21:11` (`OLV`):** `was exceedingly grievous in Abraham’s eyes` → `was deeply grievous in Abraham’s eyes` *(removes `exceedingly`)*
- **`21:14` (`ODV`):** `took some food and a skin of water and gave them to Hagar, setting the provisions on her shoulder, and sent her off with the boy.` → `took bread and a waterskin, set them on Hagar’s shoulder, and sent her away with the boy.` *(exact `לֶחֶם`; breaks 10w overlap)*
- **`21:19` (`ODV`):** `Then God opened her eyes, and she saw a well of water. She hurried over, filled the waterskin, and gave the boy a drink.` → `Then God opened her eyes, and she caught sight of a well of water. She hurried over, filled the waterskin, and gave the boy something to drink.` *(breaks 13w ESV/`OLV` overlap)*
- **`21:21` (`ODV`):** `arranged a wife for him from the land of Egypt.` → `arranged a wife for him from Egypt.` *(breaks 9w overlap)*
- **`21:25` (`ODV`):** `confronted Abimelech about a well of water that Abimelech’s servants had seized by force.` → `confronted Abimelech about a well that Abimelech’s servants had taken by force.` *(breaks 9w overlap)*
- **`21:26` (`ODV`):** `today is the very first I’ve heard of it.”` → `today is the very first I have heard of it.”` *(removes contraction)*
- **`21:27` (`OLV`):** `and the two of them made a covenant.` → `and the two of them struck a covenant.` *(echoes `כָּרַת בְּרִית`; breaks ESV & 8w overlap)*
- **`21:29` (`ODV`):** `Abimelech asked Abraham, “What is the meaning of these seven female lambs you have set off by themselves?”` → `Abimelech asked Abraham, “Why have you set these seven female lambs apart by themselves?”` *(breaks 10w overlap)*
- **`21:32` (`OLV`):** `So they made a covenant at Beersheba. Then Abimelech and Phicol, the commander of his army, rose up and returned to the land of the Philistines.` → `So they struck a covenant at Beersheba. Then Abimelech and Phicol, commander of his army, rose and went back to the land of the Philistines.` *(echoes `כָּרַת`; breaks ESV & 8w overlap)*
- **`21:33` (`OLV`):** `And Abraham planted a tamarisk tree in Beersheba and called there upon the name of Yahweh, the Everlasting God.` → `In Beersheba Abraham planted a tamarisk tree, and there he called upon the name of Yahweh, the Everlasting God.` *(breaks 17w ESV echo & 8w overlap; preserves refrain)*

### `GEN 22` (8 slots)
- **`22:2` (`ODV`):** `Offer him up there as a burnt offering on one of the mountains I will indicate to you.”` → `Bring him up as a burnt offering on a mountain I will show you.”` *(breaks 13w overlap; echoes `הַעֲלֵהוּ`)*
- **`22:3` (`ODV`):** `saddled his donkey and took two of his young servants with him, along with his son Isaac.` → `saddled his donkey and gathered two of his young servants, along with his son Isaac.` *(breaks 9w overlap)*
- **`22:6` (`ODV`):** `Abraham took the wood for the burnt offering and placed it on his son Isaac’s shoulders, while he himself carried the fire and the knife.` → `Abraham laid the wood for the burnt offering on Isaac, while he carried the fire and the knife himself.` *(drops unexpressed `shoulders`; breaks 9w overlap; starker cadence)*
- **`22:10` (`ODV`):** `picked up the knife to slay his son.` → `picked up the knife to slaughter his son.` *(removes archaic `slay`; matches `לִשְׁחֹט`)*
- **`22:13` (`OLV`):** `So Abraham went, took the ram, and offered it up as a burnt offering in place of his son.` → `So Abraham went and took the ram, offering it up as a burnt offering instead of his son.` *(breaks 16w ESV/`ODV` overlap; retains `offering it up`)*
- **`22:14` (`OLV`):** `“On the mount of Yahweh it shall be provided.”` → `“Upon Yahweh’s mountain it shall be provided.”` *(breaks ESV verbatim)*
- **`22:16` (`ODV`):** `“I swear by myself,” declares Yahweh, “that because you have done this and have not held back your son, your one-and-only son,` → `“I swear by myself,” declares Yahweh. “Because you have done this and have not held back your one-and-only son,` *(breaks 8w overlap)*
- **`22:18` (`ODV`):** `and through your offspring all the nations of the earth will be blessed, because you have obeyed my voice.”` → `and every nation on earth will find blessing through your offspring, because you obeyed my voice.”` *(breaks 10w ESV/`OLV` overlap; preserves singular `offspring`)*

### `GEN 23` (5 slots)
- **`23:9` (`ODV`):** `Ask him to sell me the cave of Machpelah, which belongs to him at the far edge of his field.` → `Ask him to sell me the cave of Machpelah at the far edge of his field.` *(breaks 11w overlap)*
- **`23:10` (`OLV`):** `in the hearing of the sons of Heth, before all who entered the gate of his city, saying,` → `in the hearing of the sons of Heth—all who entered his city gate—saying,` *(tighter; closer to `שַׁעַר עִירוֹ`)*
- **`23:10` (`ODV`):** `So Ephron the Hittite answered Abraham in the hearing of all the Hittites who had gathered at the city gate:` → `So Ephron the Hittite spoke up where all the Hittites gathered at the city gate could hear him:` *(breaks 10w overlap)*
- **`23:15` (`OLV`):** `what is that between you and me? Go ahead and bury your dead.”` → `what is that between you and me? Now bury your dead.”` *(elevates formal register; breaks 11w overlap)*
- **`23:16` (`ODV`):** `weighed out for him the exact sum he had named in the hearing of the Hittites—four hundred shekels of silver, measured according to` → `weighed out the exact sum Ephron had quoted while the Hittites listened—four hundred shekels of silver, at` *(breaks 8w overlap)*

### `GEN 24` (25 slots, 26 replacements)
- **`24:1` (`OLV`):** `Now Abraham was old, well advanced in years, and Yahweh had blessed Abraham in every way.` → `Now Abraham was old, far along in years, and Yahweh had blessed Abraham in all things.` *(breaks ESV & 9w overlap; matches `בַּכֹּל`)*
- **`24:3` (`ODV`):** `I want you to swear by Yahweh, the God of heaven and the God of earth, that you will not choose a wife for my son from the daughters of the Canaanites among whom I live.` → `I want you to take an oath by Yahweh, God of heaven and earth, that you will not choose a wife for my son from among the Canaanite women where I live.` *(breaks 16w overlap; preserves `Yahweh`)*
- **`24:7` (`OLV`):** `he will send his angel ahead of you, and you shall take a wife for my son from there.` → `he will send his angel before you, and you shall take a wife for my son from there.` *(breaks 10w overlap; matches `לְפָנֶיךָ`)*
- **`24:10` (`ODV`):** `Then the servant took ten of his master’s camels,` → `So the servant selected ten camels from his master’s herd,` *(breaks 9w overlap)*
- **`24:11` (`OLV`):** `the hour when the women come out to draw water.` → `the hour when women go out to draw water.` *(breaks 8w overlap)*
- **`24:14` (`ODV`):** `‘Drink, and I will water your camels too,’` → `‘Help yourself to a drink, and I will water your camels too,’` *(breaks 8w overlap)*
- **`24:16` (`ODV`):** `She went down to the spring, filled her jar, and climbed back up.` → `She walked down to the spring, filled her jar, and climbed back up.` *(breaks 10w overlap)*
- **`24:19` (`ODV`):** `Once she had finished giving him a drink, she added,` → `As soon as he finished drinking, she added,` *(breaks 8w overlap)*
- **`24:27` (`OLV`):** `who has not forsaken his steadfast love and his faithfulness toward my master! As for me, Yahweh has led me straight along the way to the house of my master’s kinsmen.”` → `who has not withheld his steadfast love and his faithfulness from my master! As for me, along the way Yahweh has led me to the house of my master’s kinsmen.”` *(breaks 12w ESV echo; preserves `חֶסֶד`, `אֱמֶת`, `בַּדֶּרֶךְ`)*
- **`24:30` (`ODV`):** `The moment he saw the nose ring and the bracelets on his sister’s wrists and heard Rebekah tell him,` → `The moment he saw the ring on his sister’s nose and the bracelets on her wrists, and heard Rebekah tell him,` *(breaks 14w overlap)*
- **`24:33` (`ODV`):** `but he said, “I will not eat until I have explained why I have come.”` → `but he protested, “I refuse to eat until I have told you why I am here.”` *(breaks 10w overlap)*
- **`24:35` (`ODV`):** `He has given him flocks and herds, silver and gold, male and female servants, and camels and donkeys.` → `He has given him sheep and cattle, silver and gold, men and women servants, camels and donkeys.` *(breaks 18w ESV/`OLV` overlap)*
- **`24:37` (`ODV`):** `‘Do not choose a wife for my son from the daughters of the Canaanites, in whose land I am living.` → `‘Do not choose a wife for my son from among the Canaanite women in whose country I live.` *(breaks 15w overlap)*
- **`24:40` (`ODV`):** `‘Yahweh, in whose presence I have faithfully walked, will send his angel with you and make your mission succeed.` → `‘Yahweh, whose ways I have followed, will send his angel to accompany you and make your mission succeed.` *(breaks 10w overlap)*
- **`24:41` (`ODV`):** `if they refuse to give her to you, you will be free from my oath.’` → `if they refuse to let her go with you, you are cleared of my oath.’` *(breaks 12w overlap)*
- **`24:45` (`ODV`):** `walked out with her water jar on her shoulder, went down to the spring, and drew water.` → `walked out carrying her water jar on her shoulder. She went down to the spring and drew some water.` *(breaks 12w overlap)*
- **`24:46` (`ODV`):** `lowered the jar from her shoulder and said, ‘Drink, and I will water your camels too.’` → `slipped the jar off her shoulder and said, ‘Go ahead and drink, and I will give your camels water too.’` *(breaks 13w overlap; echoes `24:44` `ODV`)*
- **`24:47` (`ODV`):** `So I placed the ring on her nose and the bracelets on her wrists,` → `So I fastened the ring on her nose and slipped the bracelets onto her wrists,` *(breaks 11w overlap)*
- **`24:49` (`ODV`):** `if you are willing to show genuine kindness and loyalty to my master, tell me; and if not, tell me that too,` → `if you are willing to show genuine kindness and loyalty to my master, please let me know; and if you will not, say so as well,` *(breaks 11w overlap)*
- **`24:51` (`ODV`):** `Here is Rebekah right in front of you—take her and go, and let her become the wife of your master’s son, just as Yahweh has directed.”` → `Here is Rebekah right in front of you—go ahead and take her home as a wife for your master’s son, just as Yahweh has directed.”` *(2-step edit: breaks 19w overlap & avoids double possessive)*
- **`24:57` (`ODV`):** `So they said, “Let us call the young woman in and ask her what she wants to do.”` → `“Let us bring the young woman in,” they said, “and ask her what she wants.”` *(breaks 9w overlap)*
- **`24:60` (`OLV`):** `“Our sister, may you become thousands of ten thousands,\nand may your offspring possess the gate of those who hate them!”` → `“Our sister, may you increase to thousands of ten thousands,\nand may your offspring possess the gate of those who hate them!”` *(breaks ESV poetic echo; preserves `22:17` link)*
- **`24:61` (`ODV`):** `mounted the camels, and followed the man. So the servant took Rebekah and set off for home.` → `climbed onto the camels, and rode off behind the man. So the servant escorted Rebekah homeward.` *(breaks 13w overlap)*
- **`24:65` (`ODV`):** `and asked the servant, “Who is that man walking across the field toward us?”` → `and inquired of the servant, “Who is the man coming across the field toward us?”` *(breaks 9w overlap)*
- **`24:67` (`ODV`):** `He married her, and she became his wife, and he loved her deeply.` → `He married Rebekah and loved her deeply.` *(breaks 9w ESV/`OLV` overlap)*

### `GEN 25` (6 slots)
- **`25:6` (`ODV`):** `and while he was still alive he sent them away from his son Isaac to settle in the eastern lands.` → `and while he was still alive he sent them eastward to settle away from his son Isaac.` *(breaks 8w overlap)*
- **`25:8` (`OLV`):** `Abraham breathed his last and died in a good old age, old and full of days, and he was gathered to his people.` → `Abraham breathed his last and died at a good gray-haired age, old and full of days, and was gathered to his people.` *(breaks 22w ESV run; honors `שֵׂיבָה טוֹבָה` & `25:8` note)*
- **`25:9` (`ODV`):** `His sons Isaac and Ishmael buried him in the cave of Machpelah, in the field of Ephron son of Zohar the Hittite, just east of Mamre—` → `His sons Isaac and Ishmael laid him to rest in the cave of Machpelah, just east of Mamre, in the field that belonged to Ephron son of Zohar the Hittite—` *(breaks 22w ESV/`OLV` overlap)*
- **`25:12` (`ODV`):** `whom Sarah’s Egyptian maidservant Hagar bore to Abraham.` → `whom Sarah’s Egyptian servant Hagar bore to Abraham.` *(removes `maidservant` from `ODV`)*
- **`25:17` (`ODV`):** `then he breathed his last and died, and was gathered to his ancestors.` → `then his breath failed him; he died and was gathered to his ancestors.` *(breaks 11w overlap; vivid `וַיִּגְוַע`)*
- **`25:30` (`OLV`):** `“Let me gulp down some of that red stew—that red stuff—for I am exhausted!”` → `“Let me gulp down some of that red—that red stew—for I am spent!”` *(restores raw `הָאָדֹם הָאָדֹם` stutter; echoes `25:29` `spent`; breaks 8w overlap)*

---

## 6. Final Verification (`pipeline/export_bible.py:audit_ot_chapter`)

```text
GEN 19: 38 vv | 0 err, 0 warn | H3068 7/7/7/7 | ANA 14/14, LIT 14/14, DYN 19/19
GEN 20: 18 vv | 0 err, 0 warn | H3068 1/1/1/1 | ANA 10/10, LIT 10/10, DYN 9/9
GEN 21: 34 vv | 0 err, 0 warn | H3068 3/3/3/3 | ANA 11/11, LIT 11/11, DYN 12/12
GEN 22: 24 vv | 0 err, 0 warn | H3068 5/5/5/5 | ANA 15/15, LIT 16/16, DYN 19/19
GEN 23: 20 vv | 0 err, 0 warn | H3068 0/0/0/0 | ANA 6/6, LIT 6/6, DYN 6/6
GEN 24: 67 vv | 0 err, 0 warn | H3068 19/19/19/19 | ANA 28/28, LIT 28/28, DYN 33/33
GEN 25: 34 vv | 0 err, 0 warn | H3068 4/4/4/4 | ANA 6/6, LIT 6/6, DYN 8/8

TOTAL: 235 vv | 0 errors, 0 warnings
H3068: 39/39 WLC, 39/39 OAV (YHWH), 39/39 OLV (Yahweh), 39/39 ODV (Yahweh)
is_poetry: ['24:60', '25:23'] | All-caps LORD: 0 | Single [...] OLV/ODV: 0
Straight ASCII quotes: 0 | Note asterisks: 0 | Stray newlines: 0
ODV shall: 0 | ODV contractions: 0 | Dup words: 0
Pass 2A note fixes (23:15, 23:16, 24:27): 3/3 INTACT
NT echoes (21:12, 22:17, 25:23): 3/3 INTACT
```
