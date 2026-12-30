# Pass 2B — Literary, Clean-Room & Register Audit Report: Numbers 25–30

**Corpus:** Open Bible Clean-Room Old Testament — Numbers 25–30 (`ch_25.json`–`ch_30.json`, 6 chapters, 194 verses, 2,256 WLC/OSHB tokens)  
**Governance:** [CHARTER.md](CHARTER.md) v2.0 (§5 Old Testament Governance), [glossary_pentateuch.json](data/ot/glossary_pentateuch.json) (146 locked entries — untouched), [brief_25_36.md](data/ot/NUM/brief_25_36.md), [OT_NUM_25_30_fidelity_audit.md](audit/OT_NUM_25_30_fidelity_audit.md) (all 5 Pass 2A fixes preserved), `LEV 23`, and `NUM 1, 13–20`.  
**Audit Date:** 2026-12-29  
**`auditor_model` Status:** Left strictly empty (`""`) across all 6 chapters (stamped only at Pass 3).  
**Final Pipeline Status:** `export_bible.audit_ot_chapter('NUM', ch, src, tr)` = **`0 errors, 0 warnings`** on ALL 6 chapters (`25–30`).  
**Total Surgical Edits Applied:** **66 replacements** across **6 files** (**`OAV`: 0**, **`OLV`: 64**, **`ODV`: 2**).

---

## 1. Per-Chapter Summary & Governance Gate Verification

| Chapter | Verses | WLC Tokens | Edits (`OAV` / `OLV` / `ODV`) | `H3068` (`יהוה`) | `audit_ot_chapter` | Bad Ratios (`<0.85` / `>4.2`) | Quote Balance (`“/”` + `‘/’`) | ASCII / MD / `[...]` / `LORD` / `ODV shall` | `is_poetry` / `\n` | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 25`** | 19 | 232 | **12** (`0` / `11` / `1`) | **6** | **0 err, 0 warn** | `0` | `4/4` (`1/1`) | `0` | `0` / `0` | `""` |
| **`NUM 26`** | 65 | 674 | **21** (`0` / `20` / `1`) | **6** | **0 err, 0 warn** | `0` | `4/4` (`0/0` + 1 `fathers’`) | `0` | `0` / `0` | `""` |
| **`NUM 27`** | 23 | 319 | **7** (`0` / `7` / `0`) | **12** | **0 err, 0 warn** | `0` | `5/5` (`1/1`) | `0` | `0` / `0` | `""` |
| **`NUM 28`** | 31 | 348 | **7** (`0` / `7` / `0`) | **13** | **0 err, 0 warn** | `0` | `1/1` (`2/2`) | `0` | `0` / `0` | `""` |
| **`NUM 29`** | 39 | 420 | **4** (`0` / `4` / `0`) | **7** | **0 err, 0 warn** | `0` | `0/0` (`0/0`) | `0` | `0` / `0` | `""` |
| **`NUM 30`** | 17 | 263 | **15** (`0` / `15` / `0`) | **8** | **0 err, 0 warn** | `0` | `1/1` (`0/0`) | `0` | `0` / `0` | `""` |
| **TOTAL** | **194** | **2,256** | **66** (`0` / `64` / `2`) | **52×** | **0 err, 0 warn** | **`0`** | **100% balanced** | **`0`** | **`0` / `0`** | **`""`** |

---

## 2. Speech-Intro Harmonization & Ultra-Short Word-Ratio Check

All residual `, saying:` / `, saying,` markers in `OLV`/`ODV` were eliminated (**0 remaining** across all 194 verses), and every 5-token speech intro matches `NUM 13–20` & `LEV 22–27` at exactly `5` words (`ratio = 1.00`):

- **`25:10, 16; 26:52; 28:1`** (`5t`): `OLV` = `Then Yahweh spoke to Moses:` (`5w`, `1.00`); `ODV` = `Then Yahweh spoke to Moses:` (`5w`, `1.00`).
- **`27:6`** (`5t`): `OLV` = `Then Yahweh said to Moses:` (`5w`, `1.00`); `ODV` = `Then Yahweh said to Moses:` (`5w`, `1.00`).
- **`27:15`** (`5t`): `OLV` = `Then Moses spoke to Yahweh:` (`5w`, `1.00`); `ODV` = `Then Moses spoke to Yahweh:` (`5w`, `1.00`).
- **`26:1`** (`OLV`): dropped residual `, saying:` → `Yahweh said to Moses and to Eleazar son of Aaron the priest:`
- **`26:3`** (`OLV`/`ODV`): dropped residual `, saying,` → `:` (`by the Jordan at Jericho:` / `by the Jordan across from Jericho:`).
- **`27:8`** (`OLV`): dropped residual `, saying,` and harmonized with `LEV 23:24, 34` → `And speak to the people of Israel: ‘If a man dies leaving no son,`
- **3-token verses (`3–12w` gate):**
  - **`25:19`** (`3t`): `OAV` = `6w` (`2.00`), `OLV` = `6w` (`2.00`: *And it happened after the plague:*), `ODV` = `4w` (`1.33`).
  - **`26:8`** (`3t`): `OAV` = `6w` (`2.00`), `OLV` = `5w` (`1.67`), `ODV` = `4w` (`1.33`).
- **4-token verses (`4–16w` gate):** `26:11` (`8w/8w/8w`), `26:46` (`10w/8w/7w`).
- **Zero** ratio violations across all `194 × 3 = 582` verse-tier strings.

---

## 3. Pass 2A & `LEV 23` Lock Preservation Checklist

- **`H3068` (`יהוה`):** `52/52` exact (`OAV` = `YHWH`, `OLV` = `Yahweh`, `ODV` = `Yahweh`); `0` `LORD` anywhere.
- **`H430` (`אֱלֹהִים`):** `25:2` (`2×` *gods* in all tiers); `25:13` (*his God* + note *covenant God*); `27:16` (*the God of the spirits of all flesh*).
- **`25:12`:** `my covenant of peace` preserved across all tiers; `25:13` `perpetual priesthood` (`OLV`) / `lasting covenant of priesthood` (`ODV`).
- **`26:9` K/Q:** `chosen from the congregation` (`OLV`, matching `NUM 1:16`) / `chosen leaders of the community` (`ODV`).
- **`26:46`:** `Serah` preserved (`0` occurrences of `Sarah` anywhere in `NUM 26`).
- **`26:51`:** `six hundred and one thousand, seven hundred and thirty` (`601,730`).
- **`27:17`:** `sheep that have no shepherd` (`OLV`) / `sheep without a shepherd` (`ODV`).
- **`28–29` `LEV 23` locks:** `10/10` `food offering` (`7` in ch. 28 + `3` in ch. 29); `29:1, 7, 12` `OAV` = `sacred-convocation`, `OLV` = `holy convocation`, `ODV` = `sacred assembly`; `29:35` `solemn assembly`; all 6 Tier-2 `no laborious work` / `no ordinary work` bans and Tier-1 `29:7` `no work at all` + `afflict yourselves` / `deny yourselves` untouched; `29:15` *punctum extraordinarium* note intact.
- **`29:6, 18, 21, 24, 27, 30, 33, 37`:** `כְּמִשְׁפָּטָם` (*their rule*, `29:6, 33`) vs. `כַּמִּשְׁפָּט` (*the rule*, `29:18, 21, 24, 27, 30, 37`) verified against WLC and preserved verbatim.
- **`30:1–17`:** All **`11/11`** `אֱסָר` (`H632`) preserved (`10×` `binding pledge` + `1×` `binding oath` at `30:14`); `30:3` `break his word` (`חָלַל` III); `30:7, 9` `rash utterance`; `30:14` `afflict` / `deny`; `30:16` `her guilt`.
- **Anti-clutter regex post-check:** `0` occurrences in `OLV`/`ODV` of `, saying`, `thereby`, `in the midst of`, `from the midst of`, `so as to`, `exceedingly`, `wiles`, `according to all that`, `was stayed`, `statute of judgment`, `In this manner`, `completely void`, `remains completely silent`, or `proceeds out of`.

---

## 4. Complete Itemized Edit Log (66 Replacements)

### 4.1 Numbers 25 (`ch_25.json` — 12 edits: 11 `OLV`, 1 `ODV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `25:4` | `OLV` | `in the light of the sun, so that the fierce anger of Yahweh may turn away from Israel.”` | `facing the sun, so that Yahweh’s fierce anger may turn back from Israel.”` | Clean-room anti-echo polish + closer to `נֶגֶד הַשָּׁמֶשׁ` & `וְיָשֹׁב`. |
| `25:4` | `ODV` | `so that the fierce anger of Yahweh may turn away from Israel.”` | `so that Yahweh’s fierce anger will turn back from Israel.”` | Clean-room anti-echo polish + crisp contemporary `will turn back`. |
| `25:7` | `OLV` | `he rose from the midst of the congregation` | `he rose from the congregation` | Removes stiff `OAV`-ism `from the midst of`. |
| `25:8` | `OLV` | `Thus the plague was stayed from the people of Israel.` | `So the plague against the people of Israel was halted.` | Replaces archaic `was stayed` while preserving Niphal `וַתֵּעָצַר`. |
| `25:9` | `OLV` | `Nevertheless, those who died by the plague were twenty-four thousand.` | `Still, those who died in the plague numbered twenty-four thousand.` | Removes commercial translation echo (`Nevertheless, those who died by the plague were...`). |
| `25:10` | `OLV` | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w`, matches `NUM 13–20` & `LEV 22–27`). |
| `25:11` | `OLV` | `has turned back my wrath from the people of Israel, in that he was zealous with my zeal among them, so that I did not consume the people of Israel in my zeal.` | `has turned aside my wrath from the people of Israel by acting with my own zeal among them, so that I did not bring the people of Israel to an end in my zeal.` | Removes multi-clause echo & stiff `in that he was`; preserves triple `קנא`. |
| `25:12` | `OLV` | `Therefore say, ‘See, I give to him my covenant of peace,` | `Therefore tell him, ‘Look, I am granting him my covenant of peace,` | Removes stiff `See, I give to him`; preserves `covenant of peace`. |
| `25:14` | `OLV` | `who was slain, who was slain with the Midianite woman, was Zimri son of Salu, a leader of an ancestral house of the Simeonites.` | `who was struck down—the one killed beside the Midianite woman—was Zimri son of Salu, a leader of a Simeonite ancestral house.` | Smooths clunky doubled `who was slain, who was slain` cleanly. |
| `25:16` | `OLV` | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w`, matches `NUM 13–20` & `LEV 22–27`). |
| `25:18` | `OLV` | `for they have harassed you with their wiles, with which they deceived you in the matter of Peor, and in the matter of Cozbi, the daughter of a leader of Midian, their sister, who was slain on the day of the plague on account of Peor.”` | `for they have treated you as enemies with the schemes by which they deceived you concerning Peor and concerning Cozbi, the daughter of a Midianite leader, their sister, who was killed on the day of the plague over Peor.”` | Removes archaic `wiles`, `in the matter of`, `on account of`, and commercial cadence; honors `נֵכֶל`/`נָכַל` wordplay. |
| `25:19` | `OLV` | `And it came about after the plague:` | `And it happened after the plague:` | Removes stiff `came about`; stays `6w` (`2.00` on `3t`). |

### 4.2 Numbers 26 (`ch_26.json` — 21 edits: 20 `OLV`, 1 `ODV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `26:1` | `OLV` | `Yahweh said to Moses and to Eleazar son of Aaron the priest, saying:` | `Yahweh said to Moses and to Eleazar son of Aaron the priest:` | Speech-intro harmonization (drops `, saying:`). |
| `26:3` | `OLV` | `by the Jordan at Jericho, saying,` | `by the Jordan at Jericho:` | Speech-intro harmonization (drops `, saying,`). |
| `26:3` | `ODV` | `by the Jordan across from Jericho, saying,` | `by the Jordan across from Jericho:` | Speech-intro harmonization (drops `, saying,`). |
| `26:7, 34, 41, 50` (4×) | `OLV` | `and those listed of them were` | `and those listed from them were` | Harmonizes with `NUM 1` (`those listed from`) and clears `listed of them` stiffness. |
| `26:9` | `OLV` | `who contended against Moses and Aaron in the company of Korah, when they contended against Yahweh,` | `who clashed with Moses and Aaron in Korah’s faction when they clashed with Yahweh,` | Clears commercial echo while preserving double `נָצָה` and K/Q lock (`chosen from the congregation`). |
| `26:10` | `OLV` | `and swallowed them up together with Korah, when that company died, when the fire devoured the two hundred and fifty men, and they became a warning sign.` | `and swallowed them along with Korah when that assembly died, as fire consumed the two hundred and fifty men; thus they became a warning sign.` | Clears `when ... when ...` echo; dignified narrative cadence. |
| `26:18, 22, 25, 27, 37, 47` (6×) | `OLV` | `, according to those listed of them:` | `; those listed from them numbered` | Clears verbatim echo (`according to those listed of them`); harmonized with `NUM 1`. |
| `26:43` | `OLV` | `All the clans of the Shuhamites, according to those listed of them, were` | `All the clans of the Shuhamites—those listed from them—numbered` | Same clean-room/readability harmonization as `26:18` etc. |
| `26:52` | `OLV` | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w`, matches `NUM 13–20` & `LEV 22–27`). |
| `26:53` | `OLV` | `“Among these the land shall be divided for an inheritance according to the number of names.` | `“To these the land shall be apportioned as an inheritance by the count of names.` | Removes commercial echo (`Among these the land shall be divided...`). |
| `26:54` | `OLV` | `To a larger tribe you shall give a larger inheritance, and to a smaller tribe you shall give a smaller inheritance; each shall be given its inheritance in proportion to those listed of it.` | `For a numerous tribe you shall increase its inheritance, and for a smaller tribe you shall lessen its inheritance; each tribe shall receive its share according to the number registered in it.` | Clears echo; faithfully renders Hiphil `תַּרְבֶּה`/`תַּמְעִיט`. |
| `26:55` | `OLV` | `Yet the land shall be divided by lot; according to the names of their ancestral tribes they shall inherit.` | `Only, the land shall be apportioned by lot; they shall inherit according to the names of their fathers’ tribes.` | Consistent `apportioned` + crisp clause rhythm. |
| `26:56` | `OLV` | `According to the lot its inheritance shall be divided between the larger and the smaller.”` | `Their inheritance shall be apportioned as the lot directs, between the numerous and the few.”` | Clears echo; reflects `עַל־פִּי הַגּוֹרָל` cleanly. |

### 4.3 Numbers 27 (`ch_27.json` — 7 edits: 7 `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `27:3` | `OLV` | `He was not among the company of those who banded together against Yahweh in the company of Korah, but he died for his own sin,` | `He was not part of the faction that rallied against Yahweh with Korah’s assembly; rather, he died for his own sin,` | Clears commercial echo while preserving `עֵדָה` distinction. |
| `27:4` | `OLV` | `Why should the name of our father be taken away from his clan because he had no son? Give to us a possession among our father’s brothers.”` | `Why should our father’s name be removed from his clan simply because he had no son? Grant us a possession among our father’s brothers.”` | Clears near-verbatim echo; preserves locked `possession` (`אֲחֻזָּה`). |
| `27:6` | `OLV` | `And Yahweh said to Moses:` | `Then Yahweh said to Moses:` | Speech-intro harmonization (`5w`, matches `ODV` & `NUM 15:37`). |
| `27:7` | `OLV` | `a possession of an inheritance` | `a possession as an inheritance` | Smooths wooden genitive while keeping both locked nouns (`אֲחֻזַּת נַחֲלָה`). |
| `27:8` | `OLV` | `And to the people of Israel you shall speak, saying, ‘If a man dies and has no son,` | `And speak to the people of Israel: ‘If a man dies leaving no son,` | Speech-intro harmonization (drops `, saying,`; matches `LEV 23:24, 34`). |
| `27:11` | `OLV` | `And this shall be to the people of Israel a statute of judgment,” as Yahweh commanded Moses.` | `And this shall stand for the people of Israel as a legal statute,” just as Yahweh commanded Moses.` | Replaces stiff `statute of judgment` with dignified `legal statute`. |
| `27:14` | `OLV` | `because you rebelled against my command in the wilderness of Zin during the strife of the congregation, failing to uphold me as holy at the waters before their eyes.”` | `because you rebelled against my word in the wilderness of Zin when the congregation quarreled, rather than honoring me as holy before their eyes at the waters.”` | Clears commercial echo (`during the strife of the congregation`); sharper English. |

### 4.4 Numbers 28 (`ch_28.json` — 7 edits: 7 `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `28:2` | `OLV` | `and say to them, ‘My offering, my food for my food offerings, my pleasing aroma, you shall take care to present to me at its appointed time.’` | `and tell them, ‘Take care to present to me at its appointed time my offering, my food for my food offerings, my pleasing aroma.’` | Smooths Hebrew-fronted syntax & ESV cadence; keeps every possessive `my` & lock. |
| `28:6` | `OLV` | `It is a regular burnt offering, ordained at Mount Sinai for a pleasing aroma, a food offering to Yahweh.` | `This is the regular burnt offering, established at Mount Sinai as a pleasing aroma, a food offering to Yahweh.` | Clears `ordained ... for a pleasing aroma` echo; truer to `הָעֲשֻׂיָה`. |
| `28:14` | `OLV` | `This is the burnt offering of each month throughout the months of the year.` | `This is the burnt offering of each month for all the months of the year.` | Clears `throughout the months of the year` echo. |
| `28:19` | `OLV` | `see that they are unblemished.` | `they shall be unblemished.` | Closer to Hebrew `תְּמִימִם יִהְיוּ לָכֶם` and harmonized with `29:8, 13`. |
| `28:24` | `OLV` | `In this manner you shall offer` | `In this way you shall offer` | Removes stiff `In this manner`. |
| `28:27` | `OLV` | `for a pleasing aroma to Yahweh:` | `as a pleasing aroma to Yahweh:` | Harmonizes `לְרֵיחַ נִיחֹחַ` phrasing with `28:6` & `29:2, 6`. |
| `28:31` | `OLV` | `—see that they are unblemished—` | `—they shall be unblemished—` | Harmonizes with `28:19` & `29:8, 13`. |

### 4.5 Numbers 29 (`ch_29.json` — 4 edits: 4 `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `29:2` | `OLV` | `for a pleasing aroma to Yahweh:` | `as a pleasing aroma to Yahweh:` | Harmonizes with `28:6, 27` & `29:6`. |
| `29:6` | `OLV` | `for a pleasing aroma, a food offering to Yahweh.` | `as a pleasing aroma, a food offering to Yahweh.` | Harmonizes with `28:6, 27` & `29:2`. |
| `29:8` | `OLV` | `they shall be unblemished for you;` | `they shall be unblemished;` | Removes wooden `for you`; matches `28:19, 31; 29:13`. |
| `29:39` | `OLV` | `for your burnt offerings and for your grain offerings and for your drink offerings and for your peace offerings.` | `as your burnt offerings, your grain offerings, your drink offerings, and your peace offerings.` | Removes repetitive `and for your ...` liturgical clutter. |

### 4.6 Numbers 30 (`ch_30.json` — 15 edits: 15 `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `30:3` | `OLV` | `When a man vows a vow to Yahweh, or swears an oath to bind himself by a binding pledge, he shall not break his word; he shall do according to all that proceeds out of his mouth.` | `When a man makes a vow to Yahweh, or swears an oath to assume a binding pledge, he shall not break his word; he shall perform all that comes from his mouth.` | Removes `according to all that proceeds out of his mouth` echo & `OAV` clutter. |
| `30:4` | `OLV` | `If a woman vows a vow to Yahweh and binds herself by a binding pledge while within her father’s house in her youth,` | `If a woman makes a vow to Yahweh and assumes a binding pledge in her father’s house during her youth,` | Clears `while within her father’s house in her youth` echo. |
| `30:5` | `OLV` | `and her father hears of her vow and of her binding pledge by which she has bound herself, and her father says nothing to her, then all her vows shall stand, and every binding pledge by which she has bound herself shall stand.` | `and her father hears her vow and the binding pledge she has placed on herself, yet says nothing to her, then all her vows shall stand, and every binding pledge she has placed on herself shall stand.` | Smooths repetitive `of ... by which she has bound herself` syntax. |
| `30:6` | `OLV` | `on the day that he hears of it, none of her vows or of her binding pledges by which she has bound herself shall stand;` | `on the day he hears of it, none of her vows or the binding pledges she has placed on herself shall stand;` | Same readability polish, preserving locked `binding pledges`. |
| `30:7` | `OLV` | `If she marries a husband while under her vows or any rash utterance of her lips by which she has bound herself,` | `If she marries a husband while bound by her vows or any rash utterance of her lips that she has placed on herself,` | Smooths `while under ... by which`; preserves `rash utterance` (`מִבְטָא`). |
| `30:8` | `OLV` | `on the day that he hears, then her vows shall stand, and her binding pledges by which she has bound herself shall stand.` | `on the day he hears, then her vows shall stand, and the binding pledges she has placed on herself shall stand.` | Consistent legal cadence across `30:5–12`. |
| `30:9` | `OLV` | `But if, on the day that her husband hears of it, he forbids her, then he nullifies the vow that is upon her and the rash utterance of her lips by which she has bound herself;` | `But if her husband forbids her on the day he hears of it, then he nullifies the vow upon her and the rash utterance of her lips that she has placed on herself;` | Natural word order, preserves `rash utterance`. |
| `30:10` | `OLV` | `But any vow of a widow or of a divorced woman, everything by which she has bound herself, shall stand against her.` | `As for any vow of a widow or divorced woman, everything she has placed on herself shall remain binding upon her.` | Clearer, dignified legal idiom (`remain binding upon her`). |
| `30:11` | `OLV` | `And if she vowed in her husband’s house, or bound herself by a binding pledge with an oath,` | `If she makes a vow in her husband’s house, or takes on a binding pledge under oath,` | Harmonizes casuistic verb tense with `30:4–10, 13–15`. |
| `30:12` | `OLV` | `and her husband heard of it and said nothing to her, and did not forbid her, then all her vows shall stand, and every binding pledge by which she has bound herself shall stand.` | `and her husband hears of it, says nothing to her, and does not forbid her, then all her vows shall stand, and every binding pledge she has placed on herself shall stand.` | Harmonizes casuistic tense & trims redundant `by which`. |
| `30:13` | `OLV` | `But if her husband makes them completely void on the day that he hears of them, then whatever proceeds out of her lips concerning her vows or concerning her binding pledge shall not stand;` | `But if her husband utterly annuls them on the day he hears of them, then nothing that leaves her lips—whether concerning her vows or her binding pledge—shall stand;` | Clears `makes them completely void` / `proceeds out of her lips` echoes; preserves inf. abs. force. |
| `30:14` | `OLV` | `Every vow and every binding oath to afflict oneself, her husband may confirm it or her husband may annul it.` | `Any vow and any binding oath to afflict oneself, her husband may confirm or annul.` | Tightens redundant pronoun/subject; preserves `binding oath` & `afflict`. |
| `30:15` | `OLV` | `But if her husband remains completely silent toward her from day to day, then he confirms all her vows or all her binding pledges that are upon her; he has confirmed them, because he said nothing to her on the day that he heard of them.` | `But if her husband says nothing at all to her from one day to the next, he confirms all her vows or all her binding pledges that rest upon her; he has confirmed them, because he said nothing to her on the day he heard of them.` | Clears `remains completely silent ... from day to day` echo; preserves `or` (`אוֹ`). |
| `30:16` | `OLV` | `But if he nullifies them at all after he has heard of them, then he shall bear her guilt.”` | `But if he indeed annuls them after he has heard of them, then he shall bear her guilt.”` | Captures emphatic inf. abs. `הָפֵר יָפֵר` (vs. weakening `at all`); preserves locked `her guilt`. |
| `30:17` | `OLV` | `between a father and his daughter while in her youth in her father’s house.` | `between a father and his daughter during her youth in her father’s house.` | Trims clunky `while in her youth`. |

---

## 5. Untouched Paths & Sign-Off
- **No modifications** were made to `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`, or `data/ot/glossary_pentateuch.json`.
- **`auditor_model`** remains strictly `""` across `ch_25.json`–`ch_30.json` pending Pass 3 sign-off.
- **Note for Pass 3 / `NUM 35`:** At `NUM 35:29` (`חֻקַּת מִשְׁפָּט`), consider harmonizing `OLV` with `NUM 27:11` (`legal statute`).
