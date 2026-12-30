# Wave E3 Pass 2B — Literary, Clean-Room & Register Audit (`EXO 28–34`)

- **Corpus:** Open Bible Clean-Room Old Testament — Wave E3, Part A (`EXO 28–34`, 7 chapters, **238 verses**)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/EXO/brief_28_40.md`, `data/ot/glossary_pentateuch.json`, and preservation of all 3 Pass 2A `exegetical_note` fixes (`28:22`, `28:29`, `34:6`)
- **Files Audited & Edited:** `translations/ot/EXO/ch_28.json`–`ch_34.json` (no other chapters or NT files touched)
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 7 chapters (`auditor_model` intentionally left `""` pending Pass 3)
- **Surgical Edits Applied:** **60 edits total** (`OAV`: `0`, `OLV`: `56`, `ODV`: `4`, `exegetical_note`: `0`)

---

## 1. Per-Chapter Summary & Gate Matrix

| Ch. | Verses | `OAV` | `OLV` | `ODV` | `note` | Total Edits | `H3068` (`OAV`/`OLV`/`ODV`) | `OLV` `shall` | `ODV` `shall` | `ODV` Contr. | `is_poetry` | `auditor_model` | Gate |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 28`** | 43 | 0 | 9 | 1 | 0 | **10** | `7 / 7 / 7` | 55 | `0` | `0` | `0` | `""` | `0 err / 0 warn` |
| **`EXO 29`** | 46 | 0 | 8 | 0 | 0 | **8** | `13 / 13 / 13` | 57 | `0` | `0` | `0` | `""` | `0 err / 0 warn` |
| **`EXO 30`** | 38 | 0 | 8 | 0 | 0 | **8** | `13 / 13 / 13` | 51 | `0` | `0` | `0` | `""` | `0 err / 0 warn` |
| **`EXO 31`** | 18 | 0 | 3 | 1 | 0 | **4** | `5 / 5 / 5` | 7 | `0` | `0` | `0` | `""` | `0 err / 0 warn` |
| **`EXO 32`** | 35 | 0 | 16 | 1 | 0 | **17** | `13 / 13 / 13` | 3 | `0` | `0` | **`1`** (`32:18`, `4/4/4`) | `""` | `0 err / 0 warn` |
| **`EXO 33`** | 23 | 0 | 9 | 1 | 0 | **10** | `8 / 8 / 8` | 4 | `0` | `0` | `0` | `""` | `0 err / 0 warn` |
| **`EXO 34`** | 35 | 0 | 3 | 0 | 0 | **3** | `16 / 16 / 17` | 22 | `0` | `0` | `0` | `""` | `0 err / 0 warn` |
| **TOTAL** | **238** | **0** | **56** | **4** | **0** | **60** | **`75 / 75 / 76`** | **199** | **`0`** | **`0`** | **`1`** | **`""`** | **`0 err / 0 warn`** |

*(Note: `EXO 28` `OLV` `shall` moved from `57` to `55` by eliminating the triple `shall be` repetition in `28:37` and updating `28:38` `It shall be ... shall continually be` → `It shall rest ... shall remain continually`.)*

---

## 2. Hard-Lock & Formatting Gate Verification

| Gate / Lock | Result |
| :--- | :--- |
| `H3068` (`יהוה`) exact counts (`7/13/13/5/13/8/16 = 75`, `34:10` `ODV` explicit `Yahweh` → `76`) | **PASS** |
| Zero all-caps `LORD` / `Jehovah` in main tiers | **PASS** |
| `34:6` double Tetragrammaton comma lock (`YHWH, YHWH,` / `Yahweh, Yahweh,`) | **PASS** |
| `34:9` bis `H136` `אֲדֹנָי` → `Lord` (2× in all three tiers) | **PASS** |
| `32:22` human `H113` `אֲדֹנִי` → lowercase `my lord` (all three tiers) | **PASS** |
| `34:23` articular `הָאָדֹן יְהוָה` → `the Lord YHWH` / `the Lord Yahweh` / `the Sovereign Yahweh` | **PASS** |
| `32:18` `is_poetry: true` with strict `4/4/4` `\n` parity + triple `עֲנוֹת`/`עַנּוֹת` pun (`shouting`/`crying`/`singing`); all other `237` verses `is_poetry: false` | **PASS** |
| `28:28` (`מטבעתו`/`מִטַּבְּעֹתָיו`) & `32:19` (`מידו`/`מִיָּדָיו`) K/Q notes intact | **PASS** |
| `32:32` aposiopesis em-dash (`—`) intact across all three tiers | **PASS** |
| `34:29–35` `shone` (`OAV`/`OLV`) / `was radiant` (`ODV`) and `veil` (`34:33–35`) intact | **PASS** |
| All 3 Pass 2A `exegetical_note` fixes preserved verbatim (`28:22` `2× in the OT: here and 39:15`; `28:29` `[sic in Swete digital text for μνημόσυνον]`; `34:6` `in the same order as MT 34:6, reversing the 33:19 verb sequence`) | **PASS** |
| Locked sanctuary/priesthood terms (`breastpiece`, `ephod`, `Urim and Thummim`, 12 gemstones `28:17–20`, `atonement cover`, `tent of meeting`, `food offering`, `finely twisted linen`, `blue, purple, and scarlet yarn`); zero `breastplate`, `candlestick`, `mercy seat`, `tabernacle of the congregation`, `heave offering`, `offering made by fire`, `laver`, `badger`, `alabaster` | **PASS** |
| Archaism/register scan in `OLV`/`ODV`: `0` `lest`, `0` `slew`, `0` `behold`, `0` `befall`, `0` `hewed`, `0` `thereof`, `0` `herein`, `0` `Now therefore`, `0` `Moreover`, `0` `saying`, `0` `mingled`, `0` `burn(ed) ... in smoke`, `0` `burn(ed) hot` | **PASS** |
| `0` `shall` and `0` contractions in `ODV` | **PASS** |
| `0` single `[...]` in `OLV`/`ODV` | **PASS** |
| `0` straight ASCII quotes (`'`/`"`), `100%` balanced curly double & single quotes per chapter/field, `0` stray markdown (`*`/`_`), `0` doubled adjacent words | **PASS** |
| English-to-Hebrew word-ratio gate `[0.85, 4.20]` across all 238 verses (including `28:13` 3t and all 5t/6t formulas) | **PASS** |
| `auditor_model` intentionally left `""` (pending Pass 3) | **PASS** |

---

## 3. Itemized Surgical Edits Applied (`60` Total)

### `EXO 28` (`10` edits: `9 OLV`, `1 ODV`)

| # | Ref | Tier | Category | Original | Revised | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | `28:4` | `ODV` | consistency | `a finely woven tunic,` | `a checkered tunic,` | Aligns with `28:39` `ODV` (`checkered pattern`) and avoids colliding with locked `finely woven garments` (`בִּגְדֵי הַשְּׂרָד`, `31:10`). |
| 2 | `28:12` | `OLV` | clean-room / register | `for a remembrance.` | `as a remembrance.` | Smooths archaic/ESV-like `for a remembrance` while preserving MT double `זִכָּרֹן`. |
| 3 | `28:15` | `OLV` | register / syntax | `and finely twisted linen shall you make it.` | `and finely twisted linen you shall make it.` | Eliminates archaic inverted `shall you make it` while preserving MT repeated `תַּעֲשֶׂנּוּ`. |
| 4 | `28:25` | `OLV` | clean-room | `and the other two ends of the two cords you shall attach to the two filigree settings, and so fasten them to the shoulder pieces of the ephod in front.` | `and the other two ends of the two cords you shall fasten to the two filigree settings, securing them to the front of the ephod’s shoulder pieces.` | Breaks close ESV phrasing; crisper literary flow. |
| 5 | `28:32` | `OLV` | clean-room / cadence | `in the middle of it, with a woven binding around the opening, like the opening of a coat of mail,` | `in its center, with a woven binding around the opening, like the collar of a corselet,` | Breaks verbatim ESV `like the opening of a coat of mail` and smooths `in the middle of it`; avoids double `woven`. |
| 6 | `28:33` | `OLV` | tautology | `Around its hem you shall make pomegranates` | `On its hem you shall make pomegranates` | Removes triple `Around ... all around ... all around` while retaining MT double `שׁוּלָיו`. |
| 7 | `28:34` | `OLV` | consistency / clean-room | `a golden bell and a pomegranate, a golden bell and a pomegranate, all around the hem of the robe.` | `a gold bell and a pomegranate, a gold bell and a pomegranate, all around the robe’s hem.` | Harmonizes `gold bell` with `28:33` `bells of gold` and breaks close ESV/NRSV cadence. |
| 8 | `28:37` | `OLV` | clean-room / cadence | `You shall fasten it on a cord of blue, and it shall be on the turban; it shall be on the front of the turban.` | `You shall set it on a cord of blue, and it shall rest on the turban—at the front of the turban it shall remain.` | Eliminates triple `shall be` and ESV-close phrasing while honoring MT’s fronted clause. |
| 9 | `28:38` | `OLV` | clean-room / syntax | `It shall be on Aaron’s forehead, and Aaron shall bear any guilt connected with the holy offerings that the people of Israel consecrate as all their sacred gifts; it shall continually be on his forehead, that they may be accepted before Yahweh.` | `It shall rest on Aaron’s forehead, and Aaron shall bear any guilt tied to the holy things that the people of Israel consecrate in all their sacred gifts; it shall remain continually on his forehead, so that they may find acceptance before Yahweh.` | Breaks close ESV match, corrects awkward `as all their sacred gifts`, and updates bare `that they may`. |
| 10 | `28:41` | `OLV` | clean-room / register | `and shall anoint them and ordain them and consecrate them, that they may serve me as priests.` | `and anoint them, ordain them, and consecrate them, so that they may serve me as priests.` | Smooths polysyndeton `and ... and ... and` and updates archaic bare `that they may`. |

### `EXO 29` (`8` edits: `8 OLV`)

| # | Ref | Tier | Category | Original | Revised | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 11 | `29:13` | `OLV` | wooden Hebraism | `and burn them in smoke on the altar.` | `and offer them up in smoke on the altar.` | Removes clunky `burn ... in smoke` while preserving Hiphil `קָטַר` vs. `שָׂרַף` (v. 14). |
| 12 | `29:18` | `OLV` | wooden Hebraism | `and burn the whole ram in smoke on the altar.` | `and offer the whole ram up in smoke on the altar.` | Same Hiphil `קָטַר` refinement for rhythmic consistency. |
| 13 | `29:25` | `OLV` | wooden Hebraism | `and burn them in smoke on the altar` | `and offer them up in smoke on the altar` | Same Hiphil `קָטַר` refinement. |
| 14 | `29:27` | `OLV` | cadence / fidelity | `that is waved and that is contributed from the ram of ordination,` | `that has been waved and lifted up from the ram of ordination,` | Smooths wooden `that is contributed` and honors `הוּרַם` (*lifted up*). |
| 15 | `29:33` | `OLV` | clean-room / register | `but an outsider shall not eat of them,` | `but no outsider shall eat them,` | Breaks ESV `an outsider shall not eat of them` and archaic `eat of them`. |
| 16 | `29:35` | `OLV` | clean-room | `Thus you shall do to Aaron and to his sons, according to all that I have commanded you; for seven days you shall ordain them.` | `So you shall do for Aaron and his sons, fulfilling all that I have commanded you; for seven days you shall carry out their ordination.` | Breaks verbatim ESV opening clause while keeping solemn liturgical cadence. |
| 17 | `29:38` | `OLV` | clean-room | `Now this is what you shall offer on the altar: two lambs a year old, day by day continually.` | `Here is what you shall offer on the altar: two year-old lambs, every day continually.` | Breaks near-verbatim ESV cadence cleanly. |
| 18 | `29:40` | `OLV` | archaism / consistency | `fine flour mingled with a quarter of a hin` | `fine flour mixed with a quarter of a hin` | Removes KJV/ESV `mingled`; harmonizes with `29:2` `OLV` (`mixed with oil`). |

### `EXO 30` (`8` edits: `8 OLV`)

| # | Ref | Tier | Category | Original | Revised | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 19 | `30:11` | `OLV` | discourse marker | `Yahweh spoke to Moses, saying:` | `Yahweh spoke to Moses and said:` | Removes redundant `saying:` marker; matches Wave E2 `EXO 25:1 OLV` (6w, ratio `1.20`). |
| 20 | `30:16` | `OLV` | clean-room | `and appoint it for the service of the tent of meeting,` | `and assign it to the service of the tent of meeting,` | Breaks verbatim ESV `appoint it for the service of the tent of meeting`. |
| 21 | `30:17` | `OLV` | discourse marker | `Yahweh spoke to Moses, saying:` | `Yahweh spoke to Moses and said:` | Removes redundant `saying:`; matches `EXO 25:1 OLV` (6w, ratio `1.20`). |
| 22 | `30:22` | `OLV` | discourse marker | `Yahweh spoke to Moses, saying:` | `Yahweh spoke to Moses and said:` | Removes redundant `saying:`; matches `EXO 25:1 OLV` (6w, ratio `1.20`). |
| 23 | `30:32` | `OLV` | clean-room / consistency | `and you shall make no other like it in composition;` | `and you shall not make another oil using its formula;` | Breaks ESV `in composition`; aligns with `ODV` (`formula`). |
| 24 | `30:34` | `OLV` | clean-room / consistency | `“Take sweet spices—stacte, onycha, and galbanum—sweet spices with pure frankincense,` | `“Take fragrant spices—stacte, onycha, and galbanum—fragrant spices with pure frankincense,` | Breaks ESV `sweet spices`; aligns all 3 tiers on `fragrant spices`. |
| 25 | `30:35` | `OLV` | clean-room / cadence | `an incense blended as by the perfumer,` | `incense, a blend of the perfumer’s craft,` | Breaks stiff ESV `blended as by the perfumer`. |
| 26 | `30:37` | `OLV` | clean-room / consistency | `And the incense that you shall make, you shall not make for yourselves according to its composition;` | `And as for the incense that you make, you shall not make any for yourselves using its formula;` | Breaks ESV `according to its composition`; harmonizes with `30:32`. |

### `EXO 31` (`4` edits: `3 OLV`, `1 ODV`)

| # | Ref | Tier | Category | Original | Revised | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 27 | `31:1` | `OLV` | discourse marker | `Yahweh spoke to Moses, saying:` | `Yahweh spoke to Moses and said:` | Removes redundant `saying:`; matches `EXO 25:1 OLV` (6w, ratio `1.20`). |
| 28 | `31:6` | `OLV` | cadence / consistency | `and to the hearts of all who are skillful I have given skill,` | `and in the hearts of all the skilled artisans I have given skill,` | Fixes clunky `to the hearts of`; harmonizes with `28:3` `OLV` (`skilled artisans`). |
| 29 | `31:6` | `ODV` | register | `Moreover, I have appointed Oholiab` | `And I have appointed Oholiab` | Eliminates stiff/archaic `Moreover,` in contemporary `ODV`. |
| 30 | `31:12` | `OLV` | tautology | `Yahweh said to Moses, saying:` | `Then Yahweh said to Moses:` | Eliminates `said ... saying:` tautology; preserves `אמר` vs. `דבר` (5w, ratio `1.00`). |

### `EXO 32` (`17` edits: `16 OLV`, `1 ODV`)

| # | Ref | Tier | Category | Original | Revised | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 31 | `32:1` | `OLV` | clean-room | `we do not know what has become of him.` | `we do not know what has happened to him.` | Breaks verbatim ESV/NRSV/KJV echo. |
| 32 | `32:5` | `OLV` | discourse marker | `and Aaron made a proclamation, saying, “Tomorrow shall be a festival to Yahweh!”` | `and Aaron proclaimed, “Tomorrow shall be a festival to Yahweh!”` | Removes redundant `saying,`; echoes `33:19; 34:5–6` (`proclaim`). |
| 33 | `32:7` | `OLV` | clean-room / fidelity | `“Go, get down, for your people, whom you brought up out of the land of Egypt, have corrupted themselves.` | `“Go, go down, for your people, whom you brought up out of the land of Egypt, have acted corruptly.` | Breaks verbatim ESV `Go, get down ... have corrupted themselves`; mirrors MT `לֶךְ־רֵד` and `OAV` (`acted corruptly`). |
| 34 | `32:10` | `OLV` | archaism / wooden Hebraism | `Now therefore leave me alone, that my wrath may burn hot against them and I may consume them; and of you I will make a great nation.”` | `Now leave me alone, so that my wrath may blaze against them and I may consume them; and from you I will make a great nation.”` | Removes flagged `Now therefore`, wooden `burn hot`, bare `that`, and KJV/ESV `of you`. |
| 35 | `32:11` | `OLV` | wooden Hebraism | `why does your wrath burn hot against your people,` | `why does your anger burn against your people,` | Removes wooden Hebraism / ESV `burn hot`. |
| 36 | `32:12` | `OLV` | clean-room | `Turn from your burning anger and relent from this disaster against your people.` | `Turn back from your blazing anger and relent concerning this disaster against your people.` | Breaks verbatim ESV clause cleanly. |
| 37 | `32:18` | `OLV` | clean-room / poetry | `But he said,\n“It is not the sound of shouting for victory,\nnor is it the sound of crying in defeat;\nit is the sound of singing that I hear.”` | `But he said,\n“Not the sound of shouting in victory,\nnor the sound of crying in defeat—\nthe sound of singing is what I hear.”` | Breaks 9-word ESV line-2 match; mirrors MT verbless `אֵין` and fronted `קוֹל עַנּוֹת`; preserves `is_poetry: true`, exact `4/4/4` parity, and triple `עֲנוֹת`/`עַנּוֹת` pun. |
| 38 | `32:18` | `ODV` | clean-room / poetry | `it is the sound of singing that I hear.”` | `what I hear is the sound of singing.”` | Breaks 8-word ESV line-3 overlap while keeping punchy `ODV` rhythm and `singing` lock. |
| 39 | `32:19` | `OLV` | wooden Hebraism | `Moses’s anger burned hot, and he threw the tablets out of his hands and broke them to pieces at the foot of the mountain.` | `Moses’s anger blazed, and he threw the tablets out of his hands and shattered them at the foot of the mountain.` | Removes `burned hot`; matches `OAV` (`shattered`); preserves K/Q `out of his hands`. |
| 40 | `32:22` | `OLV` | wooden Hebraism / clean-room | `“Let not the anger of my lord burn hot; you know the people, that they are set on evil.` | `“Do not let my lord’s anger burn; you yourself know this people, that they are bent on evil.` | Removes `burn hot` and breaks verbatim ESV echo; preserves `my lord` (`H113`) lock. |
| 41 | `32:23` | `OLV` | clean-room / consistency | `we do not know what has become of him.` | `we do not know what has happened to him.` | Harmonizes with `32:1 OLV`. |
| 42 | `32:25` | `OLV` | clean-room | `When Moses saw that the people had broken loose—for Aaron had let them break loose, to the derision of their enemies—` | `When Moses saw that the people had broken loose—for Aaron had let them run wild, becoming a derision among their foes—` | Breaks verbatim ESV span; retains `broken loose`, `derision`, and trailing `—` bridge to v. 26. |
| 43 | `32:27` | `OLV` | clean-room / cadence | `‘Put your sword on your side, each of you, and go back and forth from gate to gate throughout the camp, and each of you kill his brother, his companion, and his neighbor.’` | `‘Each of you, fasten your sword to your side; go back and forth through the camp from gate to gate, and kill—each one his brother, his companion, and his neighbor.’` | Breaks close ESV echo; crisper dramatic cadence. |
| 44 | `32:29` | `OLV` | clean-room | `“Today you have been ordained for the service of Yahweh, each one at the cost of his son and of his brother, so that he may bestow a blessing upon you this day.”` | `“Today you have been ordained to Yahweh’s service—each one even at the cost of his son and brother—so that he may grant you a blessing today.”` | Breaks verbatim ESV span; preserves `ordained` aligned with `exegetical_note`. |
| 45 | `32:31` | `OLV` | register / clean-room | `“Alas, this people has sinned a great sin; they have made for themselves gods of gold.` | `“Ah, this people has sinned a great sin; they have made gods of gold for themselves.` | Softens archaic `Alas` and breaks verbatim ESV span. |
| 46 | `32:34` | `OLV` | clean-room / wooden Hebraism | `Nevertheless, in the day when I visit, I will visit their sin upon them.` | `Yet on the day of my reckoning, I will hold them to account for their sin.` | Breaks verbatim ESV and opaque `when I visit, I will visit` (`פָּקְדִי וּפָקַדְתִּי`). |
| 47 | `32:35` | `OLV` | clean-room / cadence | `because they made the calf, the one that Aaron made.` | `because they had made the calf that Aaron made.` | Removes clunky ESV appositive `, the one that`. |

### `EXO 33` (`10` edits: `9 OLV`, `1 ODV`)

| # | Ref | Tier | Category | Original | Revised | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 48 | `33:1` | `OLV` | discourse marker | `to the land of which I swore to Abraham, Isaac, and Jacob, saying, ‘To your offspring I will give it.’` | `to the land I swore to Abraham, Isaac, and Jacob, promising, ‘To your offspring I will give it.’` | Removes redundant `saying,` marker. |
| 49 | `33:1` | `ODV` | discourse marker | `toward the land I promised on oath to Abraham, Isaac, and Jacob, saying, ‘I will give it to your offspring.’` | `toward the land I promised on oath to Abraham, Isaac, and Jacob: ‘I will give it to your offspring.’` | Removes redundant `saying,` after `promised`. |
| 50 | `33:4` | `OLV` | clean-room | `When the people heard this disastrous word, they mourned, and no one put on his ornaments.` | `When the people heard this grim word, they mourned, and no one put on his ornaments.` | Breaks verbatim ESV `this disastrous word`. |
| 51 | `33:5` | `OLV` | register | `that I may know what to do with you.` | `so that I may know what to do with you.` | Updates archaic bare `that I may`. |
| 52 | `33:8` | `OLV` | consistency | `each would stand at his tent door,` | `each would stand at the entrance of his tent,` | Harmonizes with `33:9–10` (`entrance of the tent`) and `ODV`. |
| 53 | `33:10` | `OLV` | consistency | `each at his tent door.` | `each at the entrance of his tent.` | Harmonizes with `33:8–9`. |
| 54 | `33:13` | `OLV` | archaism / clean-room | `Now therefore, if I have found favor in your sight, please show me your ways, that I may know you and continue to find favor in your sight. Consider too that this nation is your people.”` | `Now, if I have found favor in your sight, please show me your ways, so that I may know you and continue to find favor in your sight. See too that this nation is your people.”` | Removes flagged `Now therefore`, bare `that I may`, and verbatim ESV `Consider too`; matches MT `וְעַתָּה` / `וּרְאֵה`. |
| 55 | `33:16` | `OLV` | clean-room / cadence | `For how shall it be known that I have found favor in your sight, I and your people? Is it not in your going with us, so that we are distinct, I and your people, from every other people on the face of the earth?”` | `For how else shall it be known that I and your people have found favor in your sight? Is it not by your going with us, setting me and your people apart from every other people on the face of the earth?”` | Breaks near-verbatim ESV cadence while preserving MT `עַם` echo. |
| 56 | `33:17` | `OLV` | clean-room / fidelity | `“This very thing that you have spoken I will do, for you have found favor in my sight, and I know you by name.”` | `“I will also do this very thing you have asked, for you have found favor in my sight, and I know you by name.”` | Breaks verbatim ESV; restores MT `גַּם` (*also*). |
| 57 | `33:22` | `OLV` | clean-room / cadence | `And while my glory passes by, I will put you in a cleft of the rock, and I will cover you with my hand until I have passed by.` | `As my glory passes by, I will set you in a cleft of the rock and shield you with my hand until I have gone past.` | Breaks near-verbatim ESV; preserves locked `cleft of the rock`. |

### `EXO 34` (`3` edits: `3 OLV`)

| # | Ref | Tier | Category | Original | Revised | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 58 | `34:10` | `OLV` | clean-room / syntax | `for it is an awesome thing that I will do with you.` | `for awesome is what I am about to do with you.` | Breaks verbatim ESV; mirrors MT fronted `כִּי־נוֹרָא הוּא` (`ODV` explicit `Yahweh` untouched). |
| 59 | `34:15` | `OLV` | register | `and you will eat of his sacrifice,` | `and you will eat from his sacrifice,` | Updates slightly archaic `eat of`, aligning with `OAV`/`ODV`. |
| 60 | `34:30` | `OLV` | syntax / cadence | `When Aaron and all the people of Israel saw Moses, there was the skin of his face shining, and they were afraid to come near him.` | `When Aaron and all the people of Israel saw Moses, the skin of his face shone, and they were afraid to draw near to him.` | Fixes awkward `there was the skin of his face shining`; preserves `shone` lock. |

---

## 4. `EXO 32:18` Final Poetic Parity Verification

- **`OAV` (`4` lines):**
  > And he said,
  > “There is not a sound of shouting of victory,
  > and there is not a sound of shouting of defeat;
  > a sound of singing I [am] hearing!”
- **`OLV` (`4` lines):**
  > But he said,
  > “Not the sound of shouting in victory,
  > nor the sound of crying in defeat—
  > the sound of singing is what I hear.”
- **`ODV` (`4` lines):**
  > Moses replied,
  > “That is not the sound of shouts of victory,
  > and it is not the sound of cries of defeat;
  > what I hear is the sound of singing.”
