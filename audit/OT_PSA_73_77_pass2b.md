# Pass 2B Literary & Clean-Room Audit — Psalms (`PSA`) Batch B13: Chapters 73–77

> **Governance:** Strictly audited against `CHARTER.md` (v2.0) and `data\ot\PSA\brief_PSA.md`.
> **Status:** Complete. **`41` surgical literary & clean-room edits applied in place** (`ch_73.json`: 14; `ch_74.json`: 9; `ch_75.json`: 5; `ch_76.json`: 5; `ch_77.json`: 8). **ALL `5` Pass 2A apparatus edits preserved verbatim.** **`"auditor_model": ""` preserved** on all 5 chapter files per Pass 2B protocol.

---

## 1. Executive Summary & Verification Matrix

| Metric / Gate | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters audited | `5` (`73–77`) | `5` (`73–77`) | PASS |
| Total verses (MT) | `96` | `96` (`28+23+11+13+21`) | PASS |
| Prose / Poetry split | `3` prose / `93` poetry | `3` prose (`75:1, 76:1, 77:1`, `0` `\n`) / `93` poetry (incl. Cat B `73:1, 74:1`) | PASS |
| Line-count parity (`l_oav == l_olv == l_odv >= 2`) | `93 / 93` | `93 / 93` | PASS |
| Dedicated `\nSelah` lines | `6 / 6` | `6 / 6` (`75:4; 76:4, 10; 77:4, 10, 16`) | PASS |
| `H3068` (`יְהֹוָה`) / `H3069` (`יְהוִה`) | `3` / `1` | `3` / `1` (`73:28` compound lock intact) | PASS |
| `YHWH` / `Yahweh` tier totals | `4 / 4 / 4` | `4 / 4 / 4` (`0` all-caps `LORD`) | PASS |
| `H3050` (`77:12` *Yah*) | `1` (all 3 tiers) | `1` (`Yah` in `OAV`/`OLV`/`ODV`) | PASS |
| *Ketiv/Qere* | `8` vv / `9` pairs | `8 / 9` exact (*Qere* followed in main tiers) | PASS |
| `73:22–23` false `Sp2fs` (`2ms`) | masculine `you` | Verified intact | PASS |
| `74:13` `H8577b` (`תַנִּינִים`) | `sea monsters / dragons` | `sea-monsters` / `sea monsters` / `sea dragons` (`0` jackals) | PASS |
| Elohistic `H430` | `God` | Preserved across all 5 chapters | PASS |
| Vocative `O` in `OLV` / `ODV` | `0 / 0` | `0 / 0` (all `8` `OLV` vocative `O`s cleared; `OAV` retains literal `O` markers) | PASS |
| `shall` / contractions / archaisms in `OLV`/`ODV` | `0` | `0` (`74:3` `wrought` cleared; `75:9, 11; 76:11` `OLV` `shall` → `will`) | PASS |
| Tier collisions (`OAV`/`OLV`/`ODV`) | `0` | `0` | PASS |
| ASCII quotes / single `[...]` in `OLV`/`ODV` / markdown `*`/`_` / doubled words | `0` | `0` | PASS |
| Balanced curly quotes (chapter-level) | `100%` | `100%` (multi-verse quotes balanced in `75:5–6`, `77:8–10`) | PASS |
| Pass 2A apparatus edits intact | `5 / 5` | `5 / 5` (`73:3, 73:20, 74:10, 75:5, 77:1`) | PASS |
| `auditor_model` | `""` | `""` on all 5 files | PASS |

---

## 2. Edit Breakdown by Category (`41` Total Edits)

- **Clean-room de-echoing & poetic cadence** (clearing verbatim/near-verbatim echoes of KJV, ESV, NIV, NASB, BSB, CSB): `29` edits across `ch_73–77` (with extra scrutiny on `73:1, 23–28`, `74:12–17`, `75:7–9`, and `77:12–21`).
- **Vocative `O` removal (`OLV`):** `8` edits (`73:20`, `74:1`, `74:10`, `74:22`, `75:2`, `76:7`, `77:14`, `77:17`). *(Four verses—`74:1, 74:10, 75:2, 77:14`—combined vocative `O` removal with clean-room de-echoing in the same edit.)*
- **Archaism removal (`OLV`):** `1` edit (`74:3` `wrought` → `dealt`).
- **Modal modernization (`OLV` `shall` → `will`):** `3` edits (`75:9`, `75:11`, `76:11`).
- **Dynamic tier tightening (`ODV`):** `1` edit (`73:13` eliminating repeated `kept`).
- **Note:** Total edits counted per replacement tuple = `41` (`14 + 9 + 5 + 5 + 8`).

---

## 3. Complete Itemized Edit Log (`41` Surgical Edits)

### `ch_73.json` (`14` Edits)

| # | Ref | Tier | Rationale | Before | After |
|---:|---|---|---|---|---|
| 1 | `73:1` | `OLV` | De-echo ESV/NIV/CSB/BSB (`Truly God is good to Israel, to those who are pure in heart`) | `A psalm of Asaph.\nTruly God is good to Israel,\nto those who are pure in heart.` | `A psalm of Asaph.\nIndeed, God is good to Israel,\nto all whose hearts are pure.` |
| 2 | `73:3` | `OLV` | De-echo ESV/NIV/BSB/CSB (`envious of the arrogant when I saw the prosperity of the wicked`); reflects `הוֹלְלִים` | `For I grew envious of the arrogant\nwhen I saw the prosperity of the wicked.` | `For I grew envious of the boastful\nwhen I watched the wicked prosper.` |
| 3 | `73:10` | `OLV` | De-echo NASB (`waters of abundance are drained by them`); preserves Niphal passive `יִמָּצוּ` | `Therefore his people turn back to this place,\nand waters of abundance are drained by them;` | `Therefore his people turn back here,\nand brimming waters are drained dry by them;` |
| 4 | `73:13` | `OLV` | De-echo NIV/CSB/BSB/NASB (`Surely in vain have I kept my heart pure and washed my hands in innocence`) | `Surely in vain have I kept my heart pure\nand washed my hands in innocence;` | `Truly for nothing have I kept my heart unstained\nand bathed my palms in innocence;` |
| 5 | `73:13` | `ODV` | Remove repeated verb `kept` for crisp contemporary flow | `and kept my hands washed in innocence;` | `and washed my hands free of guilt;` |
| 6 | `73:14` | `OLV` | De-echo ESV/NASB (`stricken all day long`) | `for I have been stricken all day long,\nand my chastening returns every morning.` | `for I remain afflicted the whole day through,\nand my rebuke meets me every morning.` |
| 7 | `73:15` | `OLV` | De-echo ESV/NIV (`betrayed the generation of your children`) | `Had I said, “I will speak out like this,”\nI would have betrayed the generation of your children.` | `Had I said, “I will voice this aloud,”\nI would have broken faith with your children’s generation.` |
| 8 | `73:18` | `OLV` | De-echo ESV/NIV/BSB (`cast them down to ruin`) | `Truly you station them on slippery ground;\nyou cast them down to utter ruin.` | `Indeed, you place them on slick ground;\nyou bring them tumbling into ruin.` |
| 9 | `73:20` | `OLV` | Clear vocative `O` | `O Lord, when you arise` | `Lord, when you arise` |
| 10 | `73:22` | `OLV` | De-echo ESV/NIV/BSB (`brute beast before you`); preserves masculine `you` | `I was senseless and devoid of insight;\nI behaved like a brute beast before you.` | `I was unthinking, void of knowledge;\nlike a dull beast I stood beside you.` |
| 11 | `73:24` | `OLV` | De-echo ESV/CSB (`and afterward you will receive me into glory`) | `With your counsel you guide my way,\nand afterward you will receive me into glory.` | `By your counsel you direct my path,\nand afterward you will gather me into glory.` |
| 12 | `73:25` | `OLV` | Tighten poetic cadence & match plural `שָׁמָיִם` | `Who belongs to me in heaven above?\nHaving you, I crave nothing else upon the earth.` | `Who is mine in the heavens above?\nWith you, I long for nothing else on earth.` |
| 13 | `73:26` | `OLV` | De-echo ESV/NIV/CSB/BSB (`God is the rock/strength of my heart and my portion forever`) | `Though my body and my heart wear away,\nGod is the rock of my heart and my portion forever.` | `Though my body and my heart wear away,\nGod is forever my heart’s rock and my portion.` |
| 14 | `73:28` | `OLV` | De-echo ESV (`good to be near God ... tell of all your works`); preserves `in the Lord Yahweh` lock | `As for me, drawing near to God is my true good;\nI have placed my refuge in the Lord Yahweh,\nthat I may recount all your works.` | `As for me, closeness to God is what is good for me;\nI have placed my refuge in the Lord Yahweh,\nso that I may declare all your deeds.` |

### `ch_74.json` (`9` Edits)

| # | Ref | Tier | Rationale | Before | After |
|---:|---|---|---|---|---|
| 15 | `74:1` | `OLV` | Clear vocative `O` + de-echo ESV/NASB (`cast us off forever`) | `Why, O God, have you cast us off forever?\nWhy does your wrath smoke against the flock of your pasture?` | `Why, God, have you spurned us forever?\nWhy does your wrath smoke against the flock of your pasture?` |
| 16 | `74:3` | `OLV` | Remove archaism `wrought` | `to all the devastation the enemy has wrought in the sanctuary.` | `to all the havoc the enemy has dealt in the sanctuary.` |
| 17 | `74:7` | `OLV` | Smooth awkward phrasing (`in profanation to the ground`) | `they brought the dwelling place of your name in profanation to the ground.` | `they defiled your name’s dwelling place, casting it to the ground.` |
| 18 | `74:10` | `OLV` | Clear vocative `O` + de-echo ESV/NASB/NIV (`revile your name forever`) | `How long, O God, will the adversary hurl taunts?\nWill the enemy revile your name forever?` | `How long, God, will the adversary keep taunting?\nWill the enemy scorn your name without end?` |
| 19 | `74:14` | `OLV` | De-echo ESV (`crushed the heads of Leviathan; you gave him as food for the creatures of the wilderness`) | `It was you who crushed the heads of Leviathan\nand gave him as food to the creatures of the wilderness.` | `It was you who crushed Leviathan’s heads\nand tossed him as food to the desert-dwelling creatures.` |
| 20 | `74:19` | `OLV` | De-echo ESV/NIV cadence; tighten meter | `Do not hand over the life of your turtledove to the wild beast;` | `Do not yield your turtledove’s life to the wild beast;` |
| 21 | `74:20` | `OLV` | De-echo ESV (`dark places of the land are full of the haunts of violence`) | `for the dark corners of the land are filled with haunts of violence.` | `for the dark recesses of the land are packed with lairs of violence.` |
| 22 | `74:22` | `OLV` | Clear vocative `O` | `Arise, O God, and plead your own legal case;` | `Arise, God, and plead your own legal case;` |
| 23 | `74:23` | `OLV` | De-echo ESV (`uproar of those who rise against you`) | `Do not forget the clamor of your adversaries,\nthe uproar of those who rise against you, ascending continually.` | `Do not forget the shouting of your adversaries,\nthe uproar of your challengers rising without cease.` |

### `ch_75.json` (`5` Edits)

| # | Ref | Tier | Rationale | Before | After |
|---:|---|---|---|---|---|
| 24 | `75:2` | `OLV` | Clear vocative `O` + de-echo ESV/NIV (`for your name is near; people tell of your wondrous deeds`) | `We give thanks to you, O God, we give thanks,\nfor your name is near; people tell of your wondrous deeds.` | `We give thanks to you, God—yes, we offer thanks,\nfor your name is close; people recount your marvelous works.` |
| 25 | `75:7` | `OLV` | De-echo ESV (`not from the east or from the west and not from the wilderness comes...`) | `For not from the east and not from the west,\nand not from the wilderness comes exaltation;` | `Not from the east, nor from the west,\nnor out of the wilderness, does elevation come;` |
| 26 | `75:9` | `OLV` | Replace `shall` with `will` (avoids ESV `shall drain it down`) | `all the wicked of the earth shall drain and drink it.` | `all the wicked of the earth will drain and drink it.` |
| 27 | `75:10` | `OLV` | De-echo ESV/NIV (`sing praises to the God of Jacob`) | `I will sing praise to the God of Jacob.` | `I will sing hymns to the God of Jacob.` |
| 28 | `75:11` | `OLV` | Replace `shall` with `will` + de-echo `lifted up/high` | `but the horns of the righteous shall be lifted high.` | `but the horns of the righteous will be raised high.` |

### `ch_76.json` (`5` Edits)

| # | Ref | Tier | Rationale | Before | After |
|---:|---|---|---|---|---|
| 29 | `76:2` | `OLV` | De-echo ESV (`his name is great in Israel`) + restore Hebrew chiastic word order | `his name is great in Israel.` | `great is his name in Israel.` |
| 30 | `76:4` | `OLV` | De-echo ESV/NIV (`the shield, the sword, and the weapons of war`); faithfully restores `וּמִלְחָמָה` (`battle`) | `There he shattered the flashing arrows of the bow,\nthe shield, the sword, and the weapons of war.` | `There he shattered the bow’s blazing bolts—\nshield and sword and battle itself.` |
| 31 | `76:7` | `OLV` | Clear vocative `O` | `At your rebuke, O God of Jacob,` | `At your rebuke, God of Jacob,` |
| 32 | `76:10` | `OLV` | De-echo ESV (`when God arose to establish judgment, to save all the humble of the earth`) | `when God arose to execute judgment,\nto rescue all the humble of the earth.` | `when God rose up to pronounce justice,\nto deliver all the lowly of the earth.` |
| 33 | `76:11` | `OLV` | Replace `shall` with `will` | `Surely even human wrath shall turn to your praise,` | `Surely even human wrath will turn to your praise,` |

### `ch_77.json` (`8` Edits)

| # | Ref | Tier | Rationale | Before | After |
|---:|---|---|---|---|---|
| 34 | `77:3` | `OLV` | De-echo ESV (`my soul refuses to be comforted`) | `yet my soul refused to be comforted.` | `yet my soul declined all comfort.` |
| 35 | `77:10` | `OLV` | De-echo ESV (`Has God forgotten to be gracious? Has he in anger shut up his compassion?`) | `Has God forgotten how to be gracious?\nHas he in anger shut up his compassion?”` | `Has God forgotten to extend grace?\nHas anger locked away his tender mercy?”` |
| 36 | `77:12` | `OLV` | De-echo ESV (`remember the deeds... your wonders of old`); singular `פִּלְאֶךָ`; preserves **`Yah`** lock | `I will remember the mighty deeds of Yah;\nyes, I will call to mind your wonders of old.` | `I will recall the deeds of Yah;\nindeed, I will bring to mind your wonder of old.` |
| 37 | `77:14` | `OLV` | Clear vocative `O` | `O God, your way is marked by holiness!` | `God, your way is marked by holiness!` |
| 38 | `77:15` | `OLV` | De-echo ESV (`You are the God who works wonders; you have made known your might among the peoples`) | `You are the God who works wonders;\nyou have made your might known among the peoples.` | `You are the God who accomplishes wonders;\nyou have revealed your strength among the peoples.` |
| 39 | `77:17` | `OLV` | Clear vocative `O` | `The waters saw you, O God;` | `The waters saw you, God;` |
| 40 | `77:19` | `OLV` | De-echo ESV (`The crash of your thunder was in the whirlwind... the earth trembled and shook`) | `The crash of your thunder rolled in the whirlwind;\nlightning flashes lit up the world;\nthe earth trembled and shook.` | `Your thunder’s roar boomed in the whirlwind;\nlightnings blazed across the world;\nthe earth quaked and reeled.` |
| 41 | `77:21` | `OLV` | De-echo ESV/NIV/NASB/CSB/BSB (`You led your people like a flock by the hand of Moses and Aaron`); mirrors Hebrew word order | `You led your people like a flock,\nby the hand of Moses and Aaron.` | `Like a flock you guided your people,\nthrough the hand of Moses and Aaron.` |

---

## 4. Hotspot Passages Confirmed Clean-Room

- **`73:1, 23–28`:** `73:1, 24, 25, 26, 28` de-echoed in `OLV`; `73:23` (`Yet continually I abide with you; / you have taken firm hold of my right hand.`) and `73:27` already distinct; `73:28` compound title lock (`in [the] Lord YHWH` / `in the Lord Yahweh` / `in Sovereign Yahweh`) verified intact.
- **`74:12–17`:** Anaphoric `It was you who...` cadence in `OLV` preserved across `vv. 13–15, 17`; `74:13` `sea-monsters / sea monsters / sea dragons` lock intact (`0` jackals); `74:14` de-echoed.
- **`75:7–9`:** `75:7` de-echoed cleanly (without adding ungrounded modifiers); `75:8` already crisp and distinct; `75:9` `shall` → `will` with `Yahweh` intact.
- **`77:12–21`:** `77:12` `Yah` locked across all 3 tiers and de-echoed with singular `wonder`; `77:14, 15, 17, 19, 21` vocative `O`s and ESV echoes cleared; `77:16` `Selah` on dedicated line; `77:20` Qere singular `your path` intact.

---

## 5. Pass 2A Apparatus Preservation Check

All `5` source-verified Pass 2A edits remain **100% verbatim intact** (zero edits made to `exegetical_note`):
1. `PSA 73:3`: `BDB הָלַל II` — **PASS**
2. `PSA 73:20`: `after בָּעִיר (following אֲדֹנָי` — **PASS**
3. `PSA 74:10`: `BDB צַר III, H6862—not homograph צַר IV` — **PASS**
4. `PSA 75:5`: `BDB הָלַל II` — **PASS**
5. `PSA 77:1`: `Ps 62:1 reads עַל־יְדוּתוּן without K/Q` — **PASS**

---

## 6. Post-Edit Automated Verifier Outputs

### `verify_wisdom.verify_range("PSA", range(73, 78))`
```python
{'book': 'PSA', 'chapters': 5, 'verses': 96,
 'issues': ['PSA 73: missing auditor_model', 'PSA 74: missing auditor_model',
            'PSA 75: missing auditor_model', 'PSA 76: missing auditor_model',
            'PSA 77: missing auditor_model'],
 'warnings': [], 'info': [],
 'h3068': 3, 'h3069': 1, 'h3050': 1,
 'oav_yhwh': 4, 'olv_yahweh': 4, 'odv_yahweh': 4,
 'poetry': 93, 'sheol_ok': 0, 'kq_ok': 8, 'kq_total': 8, 'kq_pairs': 9, 'auditor_ok': 0}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)`
- `ch_73 (auditor_model='')`: `errs=[], warns=[]`
- `ch_74 (auditor_model='')`: `errs=[], warns=[]`
- `ch_75 (auditor_model='')`: `errs=[], warns=[]`
- `ch_76 (auditor_model='')`: `errs=[], warns=[]`
- `ch_77 (auditor_model='')`: `errs=[], warns=[]`

### Pass 2B Hygiene Scanner
- `OLV`/`ODV` vocative `O`: `0` (`OAV` retains `8` literal vocative `O` info markers)
- `OLV`/`ODV` `shall` / contractions / archaisms / `lest`: `0`
- Tier collisions (`OAV`/`OLV`/`ODV`): `0`
- Line parity errors (`93` poetic vv) / prose newlines (`3` prose vv `75:1, 76:1, 77:1`): `0`
- `\nSelah` dedicated-line errors (`6` occurrences): `0`
- ASCII quotes / single `[...]` in `OLV`/`ODV` / markdown `*`/`_` / `LORD` / doubled words / unbalanced curly quotes: `0`
