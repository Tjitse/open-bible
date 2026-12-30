# Pass 2B Literary & Clean-Room Audit Report — Ezekiel (`EZK`) Chapters 41–44

- **Scope:** `EZK 41–44` (`4` chapters, `104` prose verses)
- **Files Audited & Edited in Place (`"auditor_model": ""` preserved):**
  - `json/ot/EZK/ch_41.json` (`6` verses / `7` field edits)
  - `json/ot/EZK/ch_42.json` (`7` verses / `8` field edits)
  - `json/ot/EZK/ch_43.json` (`15` verses / `21` field edits)
  - `json/ot/EZK/ch_44.json` (`14` verses / `16` field edits)
- **Total Surgical Edits Applied:** **`42` verses / `52` tier-field edits**
- **Prior Pass 2A Report:** `audit/OT_EZK_41_44_pass2a.md` — **ALL `9` Pass 2A edits preserved intact**
- **Governance:** `CHARTER.md` (v2.0) & `data\ot\EZK\brief_EZK.md`

---

## 1. Hard Locks, Hygiene & Register Verification Summary

| Gate / Lock | Required | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `104` vv | `4` ch / `104` vv (`41:26`, `42:20`, `43:27`, `44:31`) | PASS |
| Prose / Poetry Parity | `104` prose / `0` poetry / `0` `\n` | `104` prose / `0` poetry / `0` `\n` | PASS |
| `YHWH` / `Yahweh` Totals | `21 / 21 / 21` (`13` `H3068` + `8` `H3069`) | `OAV: 21`, `OLV: 21`, `ODV: 21` | PASS |
| `H3069` Compound Locks | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` (`8/8/8`) | `8 / 8 / 8` exact; `0` `LORD` / `0` `Lord GOD` | PASS |
| `בֶּן־אָדָם` (`4×`) | `son of man` (`OAV`/`OLV`) / `mortal` (`ODV`) | `4/4` (`43:7, 10, 18; 44:5`) | PASS |
| Masoretic *Ketiv/Qere* | `10v / 13p` intact | `10v / 13p` intact (zero `exegetical_note` edits) | PASS |
| Pass 2A Edits Preserved | `9/9` intact | `9/9` verified intact (`42:10 OLV` preserves `Along the width of the … wall toward the east`, harmonizing `courtyard` → `court`) | PASS |
| Register Separation | `OAV` analytical / `OLV` dignified literary / `ODV` clear contemporary | `0` identical `OLV`/`ODV` verses; `0` `shall`, `0` `behold`/`beheld`, `0` `lest`, `0` contractions in `OLV`/`ODV` | PASS |
| Architectural Lock Parity (`EZK 40`) | `gate`, `vestibule`, `court` (`OLV`) / `courtyard` (`ODV`), `cubit`, `palm tree`, `cherubim`, `gallery`, `chamber`, `altar hearth`, `restricted yard` | `0` `courtyard` in `OLV` across `41–44`; `0` `court` in `ODV` across `41–44`; `sacred chambers` harmonized (`42:13`/`44:19`) | PASS |
| Typography & Markup | `0` ASCII quotes, balanced curly quotes, `0` `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, NFC, `0` bare `OXIA` | All PASS (`ch_43.json` `U+1FBD` is Greek koronis in `κατ᾽ ἀνατολάς`; `U+1FFD` bare `OXIA` = `0`; all curly quote pairs balanced excluding possessives `priests’`/`Israel’s`/`Zadok’s`/`gate’s`) | PASS |
| `auditor_model` | Keep `""` on all 4 chapters | `""` on `ch_41..44.json` | PASS |

---

## 2. Itemized Pass 2B Surgical Edits (`42` Verses / `52` Tier-Field Edits)

### Ezekiel 41 (`6` verses / `7` field edits)

| Ref | Tier | Rationale (Echo / Lock / Fidelity) | Before | After |
|---|---|---|---|---|
| `41:6` | `OLV` | De-echo ESV (`fastened into the wall of the temple`) | `…so that they were not fastened into the wall of the temple itself.` | `…so that they were not embedded in the wall of the temple itself.` |
| `41:7` | `OLV` | De-echo ESV/NASB (`from the lowest story to the highest by way of the middle`) | `…and one ascended from the lowest story to the highest by way of the middle.` | `…and one climbed from the lowest story through the middle up to the highest.` |
| `41:8` | `OLV` | De-echo ESV (`raised platform all around; the foundations of the side chambers measured a full reed of six long cubits`) | `I also saw that the temple stood on a raised platform all around; the foundations of the side chambers measured a full reed of six long cubits.` | `I also observed a raised podium beneath the temple all around; the foundations of the side chambers stood a full reed high, six long cubits.` |
| `41:11` | `OLV` | Eliminate prose echo (`opened onto the open terrace`) | `…opened onto the open terrace… and the width of the open terrace was five cubits all around.` | `…opened onto the terrace… and the width of the terrace was five cubits all around.` |
| `41:18` | `OLV` | De-echo ESV/NIV/CSB (`a palm tree between every two cherubim`) | `…a palm tree between every two cherubim.` | `…a palm tree between each pair of cherubim.` |
| `41:22` | `OLV` | De-echo ESV (`its corners, its base, and its sides were of wood`) | `…its corners, its base, and its sides were of wood.` | `…its corners, base, and walls were built of wood.` |
| `41:22` | `ODV` | Differentiate closing clause from `OLV` | `…“This is the table that stands before Yahweh.”` | `…“This is the table set before Yahweh.”` |

### Ezekiel 42 (`7` verses / `8` field edits)

| Ref | Tier | Rationale (Echo / Lock / Fidelity) | Before | After |
|---|---|---|---|---|
| `42:3` | `OLV` | Smooth triple `facing` & break ESV/NASB cadence | `Facing the twenty cubits that belonged to the inner court, and facing the pavement that belonged to the outer court, stood gallery facing gallery in three stories.` | `Across from the twenty-cubit space of the inner court and the pavement of the outer court, gallery stood opposite gallery in three stories.` |
| `42:5` | `OLV` | De-echo ESV (`the galleries took more [space] away from them`) | `Now the upper chambers were narrower, because the galleries took more space away from them than from the lower and middle stories of the building.` | `The upper chambers were narrower than those below, since the galleries cut more space from them than from the lower and middle stories of the building.` |
| `42:10` | `OLV` | Harmonize `OLV` `court` lock (preserves Pass 2A edit #6 MT fix!) | `Along the width of the courtyard wall toward the east…` | `Along the width of the court wall toward the east…` |
| `42:13` | `OLV` | De-echo ESV (`where the priests who approach … will eat … There they will store`) | `“The north chambers and the south chambers facing the restricted yard are the holy chambers, where the priests who approach Yahweh will eat the most holy offerings. There they will store the most holy offerings—the grain offering, the sin offering, and the guilt offering—for the place is holy.` | `“The north and south chambers fronting the restricted yard are the holy chambers in which the priests who draw near to Yahweh will eat the most holy offerings. There they are to set aside the most holy offerings—the grain offering, the sin offering, and the guilt offering—because this place is holy.` |
| `42:13` | `ODV` | Harmonize `sacred chambers` with `44:19` ODV & tighten rhythm | `…are the sacred rooms where the priests who approach Yahweh will eat the most holy offerings. There they will store the most holy offerings—the grain offerings, the purification offerings, and the reparation offerings—because the place is holy.` | `…are the sacred chambers where the priests who approach Yahweh will eat the most holy offerings. They will keep the most holy offerings there—the grain, purification, and reparation offerings—because the place is holy.` |
| `42:14` | `OLV` | De-echo ESV (`without leaving there the garments in which they minister`) | `When the priests enter, they must not go out from the holy place into the outer court without leaving there the garments in which they minister, for those garments are holy. They must put on other garments before approaching the area belonging to the people.”` | `When the priests enter, they must not go out from the holy place to the outer court, but there they must lay aside the vestments in which they minister, because those vestments are holy. Only after dressing in other garments may they go near the area assigned to the people.”` |
| `42:19` | `ODV` | Separate identical `OLV`/`ODV` verse & match `42:16–18` ODV cadence | `Then he turned to the west side and measured five hundred reeds by the measuring reed.` | `Finally, he turned to the west side and measured it: five hundred reeds by the measuring reed.` |
| `42:20` | `OLV` | De-echo verbatim ESV/NASB/CSB (`to make a separation between the holy and the common`) | `…to make a separation between the holy and the common.` | `…to divide the holy from the common.` |

### Ezekiel 43 (`15` verses / `21` field edits)

| Ref | Tier | Rationale (Echo / Lock / Fidelity) | Before | After |
|---|---|---|---|---|
| `43:1` | `OLV` | De-echo verbatim ESV (`Then he led me to the gate, the gate facing east.`) | `Then he led me to the gate, the gate facing east.` | `Then he led me to the gate—the one that faces east.` |
| `43:1` | `ODV` | Fidelity fix: remove unsupported `back` (MT `וַיּוֹלִכֵנִי`, not `וַיָּשֶׁב`) | `Then the man led me back to the gate facing east.` | `Then the man guided me to the gate facing east.` |
| `43:2` | `OLV` | Hotspot de-echo (ESV/NIV/CSB) + fix `its`/`his` suffix mismatch (`וְקוֹלוֹ` / `מִכְּבֹדוֹ`) | `And there was the glory of the God of Israel coming from the east; its sound was like the roar of rushing waters, and the earth shone with his glory.` | `And there came the glory of the God of Israel out of the east; his voice sounded like the surge of many waters, and the earth grew radiant from his glory.` |
| `43:2` | `ODV` | Hotspot de-echo (NIV `roar of rushing waters`) & vivid cadence | `And suddenly the glory of the God of Israel was approaching from the east! His voice sounded like the roar of mighty rushing waters, and the earth lit up with the radiance of his glory.` | `Suddenly the glory of the God of Israel approached from the east. His voice boomed like a vast rush of waters, and the earth lit up from his glory.` |
| `43:3` | `OLV` | Hotspot de-echo (ESV/NASB/CSB) | `The appearance of the vision I saw was like the vision I had seen when I came to destroy the city, and like the visions I had seen by the Kebar River; and I fell on my face.` | `The sight looked like the vision I witnessed when I came to destroy the city, and like the visions I witnessed beside the Kebar River; and I fell flat on my face.` |
| `43:3` | `ODV` | Preserve MT `לְשַׁחֵת` force + plural `וּמַרְאוֹת` (`visions`) | `The vision I saw was just like the one I had seen when I came to announce the destruction of the city, and just like the vision I had seen by the Kebar River—and I fell facedown on the ground.` | `This vision looked just like the one I saw when I came to bring destruction on the city, and just like the visions I saw by the Kebar River—so I collapsed facedown on the ground.` |
| `43:4` | `OLV` | Hotspot de-echo (ESV) & differentiate from `ODV` | `And the glory of Yahweh entered the temple through the gate facing east.` | `And the glory of Yahweh came into the temple through the gate oriented toward the east.` |
| `43:4` | `ODV` | Register separation from `OLV` | `The glory of Yahweh entered the temple through the gate facing east.` | `So the glory of Yahweh entered the temple through the gate on the east side.` |
| `43:5` | `OLV` | Hotspot de-echo (ESV/NASB/CSB) | `Then the Spirit lifted me up and brought me into the inner court, and there the glory of Yahweh filled the temple.` | `Then the Spirit lifted me and brought me into the inner court—and right there the glory of Yahweh filled the temple.` |
| `43:6` | `OLV` | De-echo ESV (`While the man was standing beside me…`) | `While the man stood beside me, I heard someone speaking to me from inside the temple.` | `As the man stood beside me, I heard someone addressing me from within the temple.` |
| `43:7` | `OLV` | Hotspot de-echo (verbatim ESV `place of my throne … soles of my feet … dwell in the midst of the people of Israel forever … neither they nor their kings`) | `He said to me, “Son of man, this is the place of my throne and the place for the soles of my feet, where I will dwell in the midst of the people of Israel forever. Never again will the house of Israel defile my holy name—neither they nor their kings—by their prostitution and by the corpses of their kings in their high places,` | `He said to me, “Son of man, here stands the site of my throne and the resting place of the soles of my feet—where I will dwell among Israel’s people forever. No more will the house of Israel defile my holy name, neither they nor their kings, through their prostitution or the corpses of their kings at their high places,` |
| `43:7` | `ODV` | Hotspot de-echo (ESV/NIV) | `He said to me, “Mortal, this is the place of my throne and the resting place for the soles of my feet, where I will live among the people of Israel forever. The house of Israel and their kings will never again defile my holy name through their spiritual unfaithfulness or the corpses of their kings at their high places.` | `He said to me, “Mortal, this spot is my throne room and the place where I rest my feet—I will make my home among the Israelites forever. Never again will the house of Israel or their kings defile my holy name through their unfaithfulness or the corpses of their kings at their high places.` |
| `43:8` | `OLV` | De-echo ESV (`setting their threshold … only a wall between me and them`) | `setting their threshold right beside my threshold and their doorpost beside my doorpost, with only a wall between me and them. They defiled my holy name by the abominations they committed, so I consumed them in my anger.` | `by placing their threshold against mine and their doorpost next to mine, with nothing separating us but a wall. Because they defiled my holy name with the abominations they carried out, I consumed them in my anger.` |
| `43:9` | `OLV` | De-echo ESV (`dwell in their midst forever`) | `Now let them put their prostitution and the corpses of their kings far away from me, and I will dwell in their midst forever.` | `Now let them banish their prostitution and the corpses of their kings far from me, and I will dwell among them forever.` |
| `43:10` | `OLV` | De-echo ESV (`As for you, son of man, describe the temple…`) | `As for you, son of man, describe the temple to the house of Israel, that they may be ashamed of their iniquities; and let them measure the plan.` | `And you, son of man, tell the house of Israel about this temple, so that they feel ashamed of their iniquities; let them measure its pattern.` |
| `43:10` | `ODV` | Fidelity sharpen (`וּמָדְדוּ` = measure) | `…and let them carefully study its design.` | `…and let them take the measure of its design.` |
| `43:11` | `OLV` | De-echo verbatim ESV (`make known to them the design of the temple, its arrangement, its exits and its entrances`) | `And if they are ashamed of all they have done, make known to them the design of the temple, its arrangement, its exits and its entrances—all its designs and all its statutes, all its specifications and all its laws—and write it down before their eyes, so that they may observe its entire design and all its statutes and carry them out.` | `If they are ashamed of everything they have done, show them the design of the temple—its layout, its exits, its entrances, all its designs and statutes, and all its designs and laws—and record it before their eyes, so that they keep its full design and all its statutes and put them into practice.` |
| `43:19` | `OLV` | De-echo ESV (`who draw near to me to minister to me`) | `You will give a young bull for a sin offering to the Levitical priests who are of the offspring of Zadok, who draw near to me to minister to me, declares the Lord Yahweh.` | `You will present a young bull for a sin offering to the Levitical priests of Zadok’s line—those who approach me to minister to me—declares the Lord Yahweh.` |
| `43:20` | `OLV` | De-echo ESV & restore exact suffix (`אַרְבַּע קַרְנוֹתָיו` `its four horns`) | `You will take some of its blood and put it on the four horns of the altar, on the four corners of the ledge, and on the rim all around; thus you will cleanse it and make atonement for it.` | `Take some of its blood and apply it to its four horns, to the four corners of the ledge, and to the rim all around; in this way you will cleanse it and make atonement for it.` |
| `43:26` | `OLV` | Light cadence separation from ESV | `For seven days they will make atonement for the altar, cleanse it, and consecrate it.` | `For seven days they must make atonement for the altar, cleanse it, and fully consecrate it.` |
| `43:27` | `OLV` | De-echo ESV (`from the eighth day onward the priests…`) | `When those days are over, from the eighth day onward the priests will offer on the altar your burnt offerings and your peace offerings; and I will accept you, declares the Lord Yahweh.”` | `Once they complete those days, starting on the eighth day the priests will present your burnt offerings and your peace offerings on the altar, and I will accept you, declares the Lord Yahweh.”` |

### Ezekiel 44 (`14` verses / `16` field edits)

| Ref | Tier | Rationale (Echo / Lock / Fidelity) | Before | After |
|---|---|---|---|---|
| `44:1` | `OLV` | De-echo ESV | `Then he brought me back to the outer gate of the sanctuary facing east, and it was shut.` | `Then he brought me back toward the outer gate of the sanctuary—the one facing east—and it stood shut.` |
| `44:2` | `OLV` | Hotspot de-echo (verbatim ESV `This gate shall remain shut; it shall not be opened… therefore it shall remain shut`) | `And Yahweh said to me, “This gate must remain shut; it must not be opened, and no one may enter through it, because Yahweh, the God of Israel, has entered through it; therefore it must remain shut.` | `Yahweh said to me, “This gate is to stay shut; it will never stand open, and no one may pass through it, since Yahweh, the God of Israel, has passed in through it. Therefore it will stay shut.` |
| `44:2` | `ODV` | Hotspot de-echo & harmonize `closed` with `44:1` ODV | `Yahweh said to me, “This gate must stay shut; it is never to be opened, and no one is allowed to pass through it, because Yahweh, the God of Israel, has entered through it. Therefore it must remain shut.` | `Yahweh said to me, “This gate must stay closed; it is never to be opened, and no one is allowed to pass through it, because Yahweh, the God of Israel, has entered through it. That is why it must stay closed.` |
| `44:3` | `OLV` | De-echo ESV (`by way of the vestibule of the gate and go out by the same way`) | `…he will enter by way of the vestibule of the gate and go out by the same way.”` | `…he will enter through the vestibule of the gate and depart the same way.”` |
| `44:4` | `OLV` | De-echo ESV (`brought me by way of the north gate … and I fell on my face`) | `Then he brought me by way of the north gate to the front of the temple; I looked, and there the glory of Yahweh filled the house of Yahweh, and I fell on my face.` | `Then he led me through the north gate to the front of the temple. As I looked, the glory of Yahweh filled the house of Yahweh, and I fell flat on my face.` |
| `44:5` | `OLV` | Harmonize `שִׂים לִבְּךָ` with `EZK 40:4` (`fix your heart`) & de-echo ESV | `And Yahweh said to me, “Son of man, pay close attention, look with your eyes, and listen with your ears to everything I tell you concerning all the statutes of the house of Yahweh and all its laws. Pay careful attention to the entrance of the temple and to all the exits of the sanctuary.` | `Yahweh said to me, “Son of man, fix your heart on this: see with your eyes and listen with your ears to all that I speak to you regarding all the statutes and laws of the house of Yahweh. Fix your heart on the entrance of the temple and every exit of the sanctuary.` |
| `44:7` | `ODV` | Smooth 2mp→3mp MT enallage cleanly | `…the fat and the blood. By doing so, you broke my covenant on top of all your other detestable practices.` | `…the fat and the blood, and that broke my covenant on top of all your other detestable practices.` |
| `44:11` | `OLV` | De-echo ESV (`ministers of the temple … stand before them to serve them`) | `Yet they will serve in my sanctuary as guards at the gates of the temple and as ministers of the temple; they will slaughter the burnt offering and the sacrifice for the people, and they will stand before them to serve them.` | `Yet they will hold duties in my sanctuary, keeping guard at the temple gates and tending to the temple; they will slaughter the burnt offering and the sacrifice on behalf of the people, and stand ready before them to assist them.` |
| `44:15` | `OLV` | Hotspot de-echo (near-verbatim ESV `But the Levitical priests, the sons of Zadok, who kept the charge of my sanctuary when the people of Israel went astray from me…`) | `But the Levitical priests, the sons of Zadok, who kept the charge of my sanctuary when the people of Israel went astray from me, will draw near to me to minister to me; they will stand before me to offer me the fat and the blood, declares the Lord Yahweh.` | `By contrast, the Levitical priests—the sons of Zadok, who kept the charge of my sanctuary when the Israelites strayed from me—are the ones who will approach me to minister to me; they will stand in my presence to present me with fat and blood, declares the Lord Yahweh.` |
| `44:16` | `OLV` | Hotspot de-echo (near-verbatim ESV `enter my sanctuary, and they shall approach my table to minister to me`) | `They alone will enter my sanctuary, and they will approach my table to minister to me, and they will keep my charge.` | `It is they who will enter my sanctuary and come near my table to minister to me; they will keep my charge.` |
| `44:19` | `OLV` | De-echo ESV (`garments in which they have been ministering … transmit holiness to the people`) | `When they go out into the outer court to the people, they must take off the garments in which they have been ministering, leave them in the holy chambers, and put on other garments, so that they do not transmit holiness to the people with their vestments.` | `Before stepping out to the people in the outer court, they must remove the garments worn in their ministry, deposit them in the holy chambers, and dress in other clothing, so that their vestments do not pass holiness on to the people.` |
| `44:23` | `OLV` | Hotspot de-echo (verbatim ESV `teach my people the difference between the holy and the common, and show them how to distinguish between the unclean and the clean`) | `They will teach my people the difference between the holy and the common, and show them how to distinguish between the unclean and the clean.` | `They will instruct my people to divide the holy from the common, and lead them to discern between the unclean and the clean.` |
| `44:23` | `ODV` | Hotspot de-echo & eliminate repeated `the difference between` | `They must teach my people the difference between what is holy and what is common, and show them how to tell the difference between what is unclean and what is clean.` | `They must train my people to distinguish what is holy from what is common, and help them recognize what is unclean and what is clean.` |
| `44:24` | `OLV` | De-echo ESV (`In a dispute they will act as judges … keep my Sabbaths holy`) | `In a dispute they will act as judges, and they will decide it according to my ordinances; they will observe my laws and my statutes at all my appointed festivals, and they will keep my Sabbaths holy.` | `When a dispute arises, they will preside as judges and render judgment by my ordinances. They will uphold my laws and my statutes throughout all my appointed festivals, and maintain the holiness of my Sabbaths.` |
| `44:28` | `OLV` | De-echo ESV (`This will be their inheritance: I am their inheritance.`) | `This will be their inheritance: I am their inheritance. You must give them no landed possession in Israel, for I am their possession.` | `This stands as their inheritance: I myself am their inheritance. Give them no landed possession in Israel, because I myself am their possession.` |
| `44:30` | `OLV` | De-echo ESV (`first of your dough … that a blessing may rest on your house`) | `The best of all the firstfruits of every kind, and every contribution of every kind from all your offerings, will belong to the priests; you must also give the first of your dough to the priest, so that a blessing may rest on your house.` | `The choicest of every firstfruit and every dedicated contribution from all your gifts will belong to the priests; you must also hand over the first portion of your coarse dough to the priest, so that blessing will settle upon your house.` |

---

## 3. Post-Edit Validator Outputs

### `export_bible.audit_ot_chapter("EZK", ch, src, tr)`
```text
EZK 41: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0
EZK 42: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0
EZK 43: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0  (U+1FBD is Greek koronis κατ᾽ ἀνατολάς)
EZK 44: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0
```

### `python pipeline\verify_major_prophets.py EZK` (filtered to `41–44`)
```text
Divine Name tokens: H3068=217, H3069=217, H3050=0 | OAV YHWH=434, OLV Yahweh=434, ODV Yahweh=434
Poetry: 110 | Sheol: 5/5 | K/Q noted: 99/99 (134 pairs)
  [ERR] EZK 41: missing auditor_model
  [ERR] EZK 42: missing auditor_model
  [ERR] EZK 43: missing auditor_model
  [ERR] EZK 44: missing auditor_model
```
*(ONLY the `4` expected `missing auditor_model` notices; `0` other errors or warnings across `EZK 41–44`.)*

**Verdict:** `EZK 41–44` passes **Pass 2B Literary & Clean-Room Audit** cleanly with zero commercial translation echoes, full `EZK 40` architectural/priestly harmonization, all `9` Pass 2A edits intact, and `"auditor_model": ""` preserved for final Pass 3 blind back-translation sign-off.
