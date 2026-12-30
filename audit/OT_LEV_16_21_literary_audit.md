# Wave L2 Pass 2B — Literary, Clean-Room & Register Audit: Leviticus 16–21

- **Corpus & Scope:** `LEV 16–21` (6 chapters, **168 verses**, **2,343 WLC/OSHB tokens**)
- **Governance & Inputs Cross-Checked:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/LEV/brief_16_27.md`, `data/ot/glossary_pentateuch.json` (146 locked entries, unmodified), `exports/audit/OT_LEV_16_21_fidelity_audit.md` (Pass 2A — **all 5 fixes preserved untouched**), and `LEV 1–15` book-wide house-style parity checks
- **Files Modified:** `translations/ot/LEV/ch_16.json`–`ch_21.json` (**44 surgical edits total**: `40` `OLV`, `4` `ODV`; `0` `OAV`; `0` `exegetical_note`)
- **Zero Collateral Changes:** No edits to any other chapters, `GEN`, `EXO`, `NUM`, `DEU`, glossary files, or NT files
- **`auditor_model` Field:** Left empty (`""`) across all 6 chapter JSONs (to be set after Pass 3)
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`LEV 16–21`)

---

## 1. Edit Count Summary by Chapter & Tier

| Chapter | Verses | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | Gate (`err / warn`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`LEV 16`** | 34 | 0 | 8 | 2 | 0 | **10** | **`0 / 0`** |
| **`LEV 17`** | 16 | 0 | 5 | 1 | 0 | **6** | **`0 / 0`** |
| **`LEV 18`** | 30 | 0 | 5 | 0 | 0 | **5** | **`0 / 0`** |
| **`LEV 19`** | 37 | 0 | 9 | 0 | 0 | **9** | **`0 / 0`** |
| **`LEV 20`** | 27 | 0 | 8 | 0 | 0 | **8** | **`0 / 0`** |
| **`LEV 21`** | 24 | 0 | 5 | 1 | 0 | **6** | **`0 / 0`** |
| **TOTAL** | **168** | **0** | **40** | **4** | **0** | **44** | **`0 / 0`** |

*(Note: `16:16` `OLV` and `20:2` `OLV` each received 2 separate substring edits; `20:27` `OLV` combines 2 neighboring replacements — `necromancer` → `spiritist` and `stoned with stones` → `stoned to death` — in a single edit entry.)*

---

## 2. Key Literary, Clean-Room & Consistency Catches

1. **`LEV 1–15` Speech-Intro Parity & Redundant `saying:` Removal (6× `OLV`):** `17:1`, `18:1`, `19:1`, `20:1`, and `21:16` drifted to `Then Yahweh spoke to Moses, saying:` (whereas `LEV 1–15` uses `Then Yahweh spoke to Moses:` everywhere with `0×` `, saying:`), plus redundant `saying:` inside `21:17`. All 5 short speech intros now stand at exact **`5w / 5t = 1.00`** ratio parity across both `OLV` and `ODV`.
2. **`LEV 1–15` Altar-Smoke House-Style Parity (`16:25`, `17:6` `OLV`):** `LEV 1–15` renders Hiphil `קָטַר` (`H6999`) as `offer ... up in smoke` **31×** (`0×` `burn in smoke`). Both `16:25` and `17:6` `OLV` were aligned to `offer ... up in smoke`.
3. **Clean-Room Commercial-Echo Elimination (`16:2, 12 [OLV/ODV], 14, 16 [ODV]; 17:4, 5; 18:3, 20; 19:13, 15, 19, 27; 20:25, 26; 21:10, 23`):** Cleared multi-word ESV/NRSV/KJV cadences — notably `two handfuls of finely ground fragrant incense` (`16:12` `OLV`/`ODV` → `two cupped handfuls of finely powdered spice incense`, closer to `חָפְנָיו`/`דַּקָּה`/`סַמִּים`), `whatever their sins have been` (`16:16` `ODV`), `bloodguilt shall be imputed` (`17:4` `OLV` → `charged`), `to the end that` (`17:5` `OLV` → `so that`), `do as they do in the land of Egypt` (`18:3` `OLV`), the 14-word `19:15` `OLV` cadence, the 10-word `19:27` `OLV` cadence (preserving `round off` and `mar` synced with `exegetical_note`), `with which the ground teems` (`20:25`), `that you should be mine` (`20:26`), `let the hair of his head hang loose` (`21:10`), and sentence-initial `Only he shall not` (`21:23`).
4. **Archaism, Wooden-Hebraism & Tautology Cleanup (`OLV`/`ODV`):** Replaced clunky plural `uncleannesses` → `impurities` (`16:16` [2×], `16:19`), `by the hand of` → `in the care of` (`16:21`), tautological `unfaithfully prostituting` → `prostituted` (`17:7` `ODV`), bare adjective `a native-born` → `native-born` (`17:15`), `close relative of his flesh` → `close blood relative` (`18:6`), ambiguous `born outside` → `elsewhere` (`18:9`), `lie sexually` (`18:20`, `19:20` — harmonizing with bare `lie with` in `18:22–23` & `LEV 20`), `all night until the morning` → `overnight until morning` (`19:13`), `people of your own nation` → `your own people` (`19:18`), `come upon you` → `you wear` (`19:19`), cognate tautology `resident alien(s) sojourn(s)` → `lives/live` (`19:33, 34; 20:2`), `stone him with stones` / `stoned with stones` → `stone him to death` / `stoned to death` (`20:2, 27`), `children of their people` → `their own people` (`20:17`), and `for the dead` → `for a dead person` (`21:1`).
5. **Cross-Chapter Lexical Consistency (`יִדְּעֹנִי` & `אֲנִי יְהוָה מְקַדִּשׁ...`):**
   - Standardized `יִדְּעֹנִי` (`H3049`) in `OLV` across `19:31; 20:6, 27` to **`spiritists` / `spiritist`** (fixing `necromancers` drift in `20:6, 27` and matching `ODV` across all 3 verses).
   - Aligned `21:23` `ODV` (`who makes them holy`) to **`who sets them apart as holy`**, matching `20:8`, `21:8`, and `21:15` `ODV`.
6. **Preservation of Iconic Commands & Pass 2A Fixes:** `19:18` (`love your neighbor as yourself`) and `19:34` (`love him as yourself`) remain crisp, verbatim, and parallel across all three tiers; **all 5 Pass 2A fixes** (`16:4`, `16:21`, `17:4`, `20:23`, `21:17`) remain 100% intact.

---

## 3. Complete Itemized Surgical Edits (44 Total)

| # | Ch. | Ref | Tier | Category | Before | After |
| :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `ch_16` | `16:2` | `OLV` | Clean-room / crispness | `at just any time` | `at any time` |
| 2 | `ch_16` | `16:12` | `OLV` | Clean-room / lexical precision | `two handfuls of finely ground fragrant incense,` | `two cupped handfuls of finely powdered spice incense,` |
| 3 | `ch_16` | `16:12` | `ODV` | Clean-room / lexical precision | `two handfuls of finely ground fragrant incense,` | `two cupped handfuls of finely powdered spice incense,` |
| 4 | `ch_16` | `16:14` | `OLV` | Clean-room / MT `קֵדְמָה` | `on the front of the atonement cover on the east side,` | `on the front of the atonement cover, eastward,` |
| 5 | `ch_16` | `16:16` | `OLV` | Register (clunky plural) | `because of the uncleannesses of the people of Israel` | `because of the impurities of the people of Israel` |
| 6 | `ch_16` | `16:16` | `OLV` | Register (clunky plural) | `in the midst of their uncleannesses.` | `in the midst of their impurities.` |
| 7 | `ch_16` | `16:16` | `ODV` | Clean-room (ESV echo) | `of the Israelites, whatever their sins have been.` | `of the Israelites—all their sins.` |
| 8 | `ch_16` | `16:19` | `OLV` | Register (clunky plural) | `from the uncleannesses of the people of Israel.` | `from the impurities of the people of Israel.` |
| 9 | `ch_16` | `16:21` | `OLV` | Wooden Hebraism (`בְּיַד`) | `by the hand of a designated man.` | `in the care of a designated man.` |
| 10 | `ch_16` | `16:25` | `OLV` | `LEV 1–15` house style (`קָטַר`) | `he shall burn in smoke on the altar.` | `he shall offer up in smoke on the altar.` |
| 11 | `ch_17` | `17:1` | `OLV` | Redundant `saying:` / `LEV 1–15` parity | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 12 | `ch_17` | `17:4` | `OLV` | Archaism / ESV echo | `bloodguilt shall be imputed to that man.` | `bloodguilt shall be charged to that man.` |
| 13 | `ch_17` | `17:5` | `OLV` | Archaism / wordiness | `This is to the end that the people of Israel may bring` | `This is so that the people of Israel may bring` |
| 14 | `ch_17` | `17:6` | `OLV` | `LEV 1–15` house style (`קָטַר`) | `and burn the fat in smoke for a pleasing aroma to Yahweh.` | `and offer the fat up in smoke as a pleasing aroma to Yahweh.` |
| 15 | `ch_17` | `17:7` | `ODV` | Tautology | `to whom they have been unfaithfully prostituting themselves.` | `to whom they have prostituted themselves.` |
| 16 | `ch_17` | `17:15` | `OLV` | Grammar / natural idiom | `whether a native-born or a sojourner,` | `whether native-born or a sojourner,` |
| 17 | `ch_18` | `18:1` | `OLV` | Redundant `saying:` / `LEV 1–15` parity | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 18 | `ch_18` | `18:3` | `OLV` | Clean-room / MT noun `מַעֲשֵׂה` | `do as they do in the land of Egypt, where you lived, and you shall not do as they do in the land of Canaan,` | `follow the practices of the land of Egypt, where you lived, nor follow the practices of the land of Canaan,` |
| 19 | `ch_18` | `18:6` | `OLV` | Wooden Hebraism | `any close relative of his flesh` | `any close blood relative` |
| 20 | `ch_18` | `18:9` | `OLV` | Ambiguous literalism | `whether born at home or born outside—` | `whether born at home or elsewhere—` |
| 21 | `ch_18` | `18:20` | `OLV` | Clean-room / consistency (`18:22–23; 20`) | `And you shall not lie sexually with your neighbor’s wife,` | `And you shall not lie with your neighbor’s wife,` |
| 22 | `ch_19` | `19:1` | `OLV` | Redundant `saying:` / `LEV 1–15` parity | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 23 | `ch_19` | `19:13` | `OLV` | Tautology / clean-room | `shall not remain with you all night until the morning.` | `shall not stay with you overnight until morning.` |
| 24 | `ch_19` | `19:15` | `OLV` | Clean-room (14-word ESV echo) | `You shall do no injustice in judgment; you shall not be partial to the poor or defer to the great, but in righteousness you shall judge your neighbor.` | `You shall commit no injustice in judgment; you shall not favor the poor or defer to the powerful, but judge your neighbor with righteousness.` |
| 25 | `ch_19` | `19:18` | `OLV` | Crispness (`love` cmd untouched) | `against the people of your own nation,` | `against your own people,` |
| 26 | `ch_19` | `19:19` | `OLV` | Wooden Hebraism | `nor shall a garment woven of two kinds of material come upon you.` | `nor shall you wear a garment woven of two kinds of material.` |
| 27 | `ch_19` | `19:20` | `OLV` | Consistency / repetition | `If a man lies sexually with a woman who is a servant girl designated for another man,` | `If a man lies with a female servant designated for another man,` |
| 28 | `ch_19` | `19:27` | `OLV` | Clean-room (10-word ESV echo) | `round off the hair on the sides of your head, nor shall you mar the edges of your beard.` | `round off the edges of your hair, nor mar the corners of your beard.` |
| 29 | `ch_19` | `19:33` | `OLV` | Cognate tautology | `When a resident alien sojourns with you in your land,` | `When a resident alien lives with you in your land,` |
| 30 | `ch_19` | `19:34` | `OLV` | Cognate tautology (`love` cmd untouched) | `The resident alien who sojourns with you` | `The resident alien who lives with you` |
| 31 | `ch_20` | `20:1` | `OLV` | Redundant `saying:` / `LEV 1–15` parity | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 32 | `ch_20` | `20:2` | `OLV` | Cognate tautology | `of the resident aliens who sojourn in Israel,` | `of the resident aliens who live in Israel,` |
| 33 | `ch_20` | `20:2` | `OLV` | Wooden Hebraism / tautology | `the people of the land shall stone him with stones.` | `the people of the land shall stone him to death.` |
| 34 | `ch_20` | `20:6` | `OLV` | Consistency (`19:31`, `ODV`) | `mediums and necromancers,` | `mediums and spiritists,` |
| 35 | `ch_20` | `20:17` | `OLV` | Wooden Hebraism | `in the sight of the children of their people.` | `in the sight of their own people.` |
| 36 | `ch_20` | `20:25` | `OLV` | Clean-room / register | `by anything with which the ground teems, which I have set apart for you to hold unclean.` | `by anything that moves along the ground, which I have set apart for you to treat as unclean.` |
| 37 | `ch_20` | `20:26` | `OLV` | Archaic subjunctive / ESV echo | `that you should be mine.` | `so that you may be mine.` |
| 38 | `ch_20` | `20:27` | `OLV` | Consistency + Hebraism cleanup | `a medium or a necromancer shall surely be put to death. They shall be stoned with stones;` | `a medium or a spiritist shall surely be put to death. They shall be stoned to death;` |
| 39 | `ch_21` | `21:1` | `OLV` | Clarity / MT singular `לְנֶפֶשׁ` | `for the dead among his people,` | `for a dead person among his people,` |
| 40 | `ch_21` | `21:10` | `OLV` | Clean-room / crispness | `shall not let the hair of his head hang loose nor tear his garments.` | `shall not leave his hair disheveled or tear his garments.` |
| 41 | `ch_21` | `21:16` | `OLV` | Redundant `saying:` / `LEV 1–15` parity | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 42 | `ch_21` | `21:17` | `OLV` | Redundant `saying:` | `“Speak to Aaron, saying: ‘None of your offspring` | `“Speak to Aaron: ‘None of your offspring` |
| 43 | `ch_21` | `21:23` | `OLV` | Wooden Hebraism / ESV echo | `Only he shall not go near the curtain or approach the altar,` | `However, he shall not go near the curtain or approach the altar,` |
| 44 | `ch_21` | `21:23` | `ODV` | Consistency (`20:8; 21:8, 15`) | `for I am Yahweh who makes them holy.’”` | `for I am Yahweh who sets them apart as holy.’”` |

---

## 4. Register, Hard-Lock & Formatting Gate Verification

| Gate / Hard Lock | Result | Status |
| :--- | :--- | :---: |
| **`export_bible.audit_ot_chapter`** (`ch_16..21`) | `LEV 16: 0/0`, `17: 0/0`, `18: 0/0`, `19: 0/0`, `20: 0/0`, `21: 0/0` | **PASS** |
| **Pass 2A Fixes Preserved** (`16:4`, `16:21`, `17:4`, `20:23`, `21:17`) | All 5 verified exact verbatim (`6× in ch. 16`, `TEN OSHB OVERRIDES`, `28 words in Swete LXX`, `the nation`, `5×`) | **PASS** |
| **`H3068` Divine Name Parity** (`OAV`=`YHWH`, `OLV`/`ODV`=`Yahweh`) | `63 / 63 / 63` exact; `0` all-caps `LORD` | **PASS** |
| **Hard Vocabulary Locks** | `Azazel` `4/4/4` (`ch. 16`); `atonement cover` `7/7/6` (`ch. 16`; anaphoric `it` on 2nd ref in `16:15` `ODV`); `17:7` `goat-demons`; `19:4#5` `cast metal gods`; `20:17` `disgrace`/`shameful act` (`0` *steadfast love*); `21:18` `disfigured face`; `20:23` `the nation` | **PASS** |
| **Iconic Love Commands** (`19:18`, `19:34`) | `love your neighbor as yourself` / `love him as yourself` preserved crisp & verbatim | **PASS** |
| **K/Q Apparatus & Poetry Lock** | `16:21` & `21:5` K/Q notes intact; `is_poetry: false` on all `168 / 168` vv (`0` newlines) | **PASS** |
| **Archaism / Register / `saying:` Scan** (`OLV`/`ODV`) | `0` `lest`, `slew`, `behold`, `befall`, `hewed`, `thereof`, `herein`, `Now therefore`, `to the end that`, `imputed`, `saying:` | **PASS** |
| **Short-Verse Ratios** (`<= 5t` across `16:25; 17:1; 18:1; 19:1; 20:1; 21:4, 13, 16`) | All `>= 1.00` (all 5 speech intros `5w/5t = 1.00` in `OLV` & `ODV`; `21:13` `8–9w/4t`) | **PASS** |
| **`ODV` Style Gate** | `0` `shall`, `0` English contractions | **PASS** |
| **Punctuation & Formatting Gates** | `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `100%` balanced curly double & single quotes per chapter/tier, `0` stray markdown `*`/`_`, `0` doubled words, `0` double spaces | **PASS** |
| **`auditor_model` Field** | Empty (`""`) across all 6 chapters (reserved for post-Pass 3 sign-off) | **PASS** |
