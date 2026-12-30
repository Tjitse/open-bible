# Pass 2B Literary / Clean-Room Audit — Proverbs (`PRO`) Chapters 5–9 (`B2` of 9, Completing Prologue `1–9`)

- **Scope:** `PRO 5:1–9:18` (`5` chapters, `139` verses, `1,009` WLC/OSHB tokens)
- **Governance:** `CHARTER.md` v2.0, `data\ot\PRO\brief_PRO.md`, `data\ot\glossary_wisdom.json`, `exports\audit\OT_PRO_5_9_pass2a.md`
- **Edit Summary:** **`151` surgical clean-room & poetic edits** across `translations/ot/PRO/ch_05.json`–`ch_09.json` (`139` `OLV` + `12` `ODV` edits; `0` `OAV` edits; `0` `exegetical_note` edits so all `8` Pass 2A apparatus fixes remain **100% verbatim**!).
  - `ch_05.json`: `28` edits (`23` `OLV`, `5` `ODV`)
  - `ch_06.json`: `37` edits (`35` `OLV`, `2` `ODV`)
  - `ch_07.json`: `30` edits (`27` `OLV`, `3` `ODV`)
  - `ch_08.json`: `38` edits (`36` `OLV`, `2` `ODV`)
  - `ch_09.json`: `18` edits (`18` `OLV`, `0` `ODV`)
- **`auditor_model` Policy:** Strictly left **`""`** across all `5` chapters (reserved exclusively for Pass 3 sign-off).

---

## 1. Quantitative Hard-Lock & Hygiene Verification

| Gate | Expected (`brief_PRO.md`) | Verified Result | Status |
|---|---:|---:|---|
| Chapters / Verses | `5` ch / `139` vv | `5` ch / `139` vv | PASS |
| Poetic Verses (`>= 2` lines, exact `\n` parity across 3 tiers) | `139 / 139` | `139 / 139` | PASS |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `6 / 6 / 6` (`5:21; 6:16; 8:13, 22, 35; 9:10`) | `6 / 6 / 6`, `0` `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (`שְׁאוֹל` → `Sheol` across all 3 tiers) | `3 / 3` (`5:5, 7:27, 9:18`) | `3 / 3`, `0` `hell`/`grave` | PASS |
| `9:10` *fear of Yahweh* inclusio with `1:7` | Locked chiastic motto (`A-B / B-A`) | Verified (`OAV` *fear of YHWH*; `OLV`/`ODV` *fear of Yahweh*) | PASS |
| Masoretic *Ketiv/Qere* (`Qere` in primary, both noted) | `4 / 4` (`6:14, 6:16, 8:17, 8:35`) | `4 / 4` (`4` pairs) | PASS |
| Pass 2A apparatus fixes preserved verbatim | `8 / 8` (`6:10, 6:14, 7:21, 7:22, 8:6, 8:22, 8:23, 8:30`) | `8 / 8` verified byte-for-byte intact | PASS |
| Word ratio bounds (`[0.85, 4.20]`) across `417` tier strings | All within `[0.85, 4.20]` | **`[1.17, 3.67]`** (`6:7` `OAV` min `7/6`; `6:2` `OAV` max `22/6`) | PASS |
| Edge ratios (`< 1.15` or `> 2.80`) | Tightened | Dropped from `63` → **`57`** | PASS |
| Forbidden chars (`'`, `"`, `*`, `_`, `->`), brackets in `OLV`/`ODV`, contractions, archaisms, `LORD`/`behold`/`shall`, doubled words, internal meta-language | `0` violations | `0` violations | PASS |
| Curly quote balance (`“`/`”`, `‘`/`’`) | `100%` balanced across chapters & notes | `100%` balanced (all `8` single-quote stack flags confirmed typographic possessives: `17’s`, `5’s`, `14’s`, `Proverbs’`, `1:22–32’s`, `15’s`, `1:7’s`) | PASS |
| `auditor_model` left blank for Pass 3 | `""` × `5` | `""` × `5` | PASS |
| `export_bible.audit_ot_chapter("PRO", ch, src, tr)` (`ch 5–9`) | `([], [])` × `5` | `([], [])` on all `5` chapters | PASS |
| `verify_wisdom.verify_range("PRO", range(5, 10))` | `0` warnings, `5` expected `missing auditor_model` notices | `0` warnings, `5` expected `missing auditor_model` notices | PASS |

---

## 2. Pass 2A Preservation Matrix (`8 / 8` Verified Byte-for-Byte Intact)

All `8` Pass 2A surgical edits resided in `exegetical_note`, which Pass 2B left **100% untouched** across all `139` verses. Programmatic substring verification confirmed every single one intact:

1. `PRO 6:10` — `H2264` `חִבֻּק` (`occurring 2× in the OT, here and in the parallel refrain at 24:33`). **INTACT**
2. `PRO 6:14` — `מדנים`/`מִדְיָנִים` (`writing plene מדונים in Ketiv; 18:19 with prefixed waw`). **INTACT**
3. `PRO 7:21` — `חֵלֶק` (`BDB חֵלֶק II ‘smoothness’—a hapax homonym of חֵלֶק I ‘portion’`). **INTACT**
4. `PRO 7:22` — Swete LXX verse boundary (`Pro.7:22` ends at `ἐπὶ δεσμούς,`, continuing in `v. 23: ἢ ὡς ἔλαφος`). **INTACT**
5. `PRO 8:6` — `מִפְתַּח` (`BDB hapax construct... distinct from מַפְתֵּחַ ‘key,’ BDB H4668, though OSHB tags 1 Chr 9:27 under H4669`). **INTACT**
6. `PRO 8:22` — `קָנָנִי` (`קָנָה H7069; BDB ‘get, acquire’`). **INTACT**
7. `PRO 8:23` — `נָסַךְ III` (`H5258, BDB ‘set, install’... distinct from נָסַךְ I... or נָסַךְ II (H5259, ‘weave’)... cognate סָכַךְ`). **INTACT**
8. `PRO 8:30` — `Wis 7:22` (`and Wis 7:22 τεχνῖτις ‘artisan,’ cf. 8:6`). **INTACT**

---

## 3. Targeted Pass 2A Optional Polish & Fidelity Catch

| Ref | Tier | Change | Rationale |
|---|---|---|---|
| `PRO 5:19` | `ODV` | `a graceful mountain gazelle` → `a graceful mountain goat` | Applies Pass 2A's optional polish distinguishing `יַעֲלַת` (`ibex / wild goat`, paired with `OLV` `a wild goat of grace`) from `6:5` `צְבִי` (`gazelle`). |
| `PRO 7:19` | `OLV` | `For my husband is not at home;\nhe has gone off on a distant journey;` → `For the man is not at home;\nhe has left on a journey far away;` | Restores the cold emotional detachment of Hebrew bare articular `הָאִישׁ` (*the man*, contrasting with Swete LXX `ὁ ἀνήρ μου`), bringing both `OLV` and `ODV` into exact alignment with the chapter's own exegetical note! |
| `PRO 7:19` | `ODV` | `For my husband is not at home;\nhe has left on a long journey far away;` → `For the man is not at home;\nhe has set off on a long trip far away;` | Same `הָאִישׁ` fidelity alignment. |

---

## 4. Clean-Room De-Echoing & Literary Cadence Highlights (By Chapter)

> Every `OLV` verse (139/139) was reviewed line-by-line against KJV/ESV/NIV/NASB/BSB/CSB cadences, eliminating verbatim/near-verbatim overlaps while preserving concrete Hebrew imagery, structural echoes, and dignified wisdom rhythm. Twelve targeted `ODV` edits further sharpened originality and Hebrew precision.

### Chapter 5 (`28` edits: `23` `OLV`, `5` `ODV`)
- **High-priority de-echoings:**
  - `5:2` `OLV`: broke verbatim ESV `"keep discretion, and your lips may guard knowledge"` → `so that you may preserve discretion, / and your lips may watch over knowledge.`
  - `5:3` `OLV`/`ODV`: broke verbatim ESV `"lips of a forbidden woman drip honey, and her speech is smoother than oil"` → `OLV`: `For a forbidden woman’s lips drip honeycomb, / and her palate is smoother than oil;` · `ODV`: `For the lips of an unfaithful stranger drip with honey, / and her words glide smoother than oil;`
  - `5:4` `OLV`/`ODV`: broke ESV `"in the end she is bitter as wormwood, sharp as a two-edged sword"` → `OLV`: `yet her aftermath is as bitter as wormwood, / as keen as a double-edged sword.` · `ODV`: `yet her aftermath turns as bitter as wormwood, / sharp as a double-edged blade.`
  - `5:5` `OLV`: broke KJV/ESV hybrid `"Her feet go down to death; her steps lay hold of Sheol"` → `Her feet descend to death; / her strides grip fast to Sheol.`
  - `5:11, 13–14, 16–18, 22–23` `OLV`: recast famous verses (`"at the end of your life you groan"`, `"brink of utter ruin"`, `"springs overflow into the streets"`, `"yours alone"`, `"May your fountain be blessed"`, `"cords of his own sin"`, `"dies for lack of discipline"`) into crisp, unmistakably original poetry.
- **Intrachapter Hebrew wordplay & echoes strengthened:**
  - `5:1` ↔ `5:13` (`הַט־אָזְנֶךָ` / `לֹא־הִטִּיתִי אָזְנִי`): `bend your ear` ↔ `nor did I bend my ear`.
  - `5:6` ↔ `5:21` (`פָּלַס`): `She never weighs the path of life` ↔ `and he weighs every track he walks`.
  - `5:19` ↔ `5:20` ↔ `5:23` (threefold `שָׁגָה` arc): `reel continually, intoxicated with her love` → `go reeling with a forbidden woman` → `by the greatness of his folly he reels astray`.

### Chapter 6 (`37` edits: `35` `OLV`, `2` `ODV`)
- **High-priority de-echoings:**
  - `6:1–5` `OLV`: broke ESV/NIV surety phrasing (`"put up security"`, `"snared by the words of your mouth"`, `"Give no sleep to your eyes"`, `"from the hand of the fowler"`) → `stood surety... clapped your palms`, `trapped by the utterances... captured tight by the utterances`, `Allow your eyes no sleep, / your eyelids not a moment’s slumber;`, `from the trapper’s grip` (retaining `gazelle` for `צְבִי`!).
  - `6:6–11` `OLV` (+ `6:6` `ODV`): recast the Ant & Sluggard pericope (`Go watch the ant, you sluggard; / study her ways and grow wise.`; `neither captain, taskmaster, nor ruler`; `How long will you lie sprawled, you sluggard? / When will you stir yourself from sleep?`; `A brief spell of sleep, a brief nap of slumber, / a brief clasping of the hands to lie down—`; `roving bandit... warrior with a shield`).
  - `6:16–19` `OLV` (+ `6:17` `ODV`): recast the Seven Abominations (`Six things Yahweh hates— / seven are an abomination to his soul:`; `eyes lifted in pride, / a tongue that speaks falsehood, / hands that spill innocent blood;`; `a heart that plows out wicked plans, / feet hurrying swiftly to evil;`; `a false witness who exhales lies, / and one who unleashes strife among brothers.`).
  - `6:22–23, 25, 27–35` `OLV`: broke verbatim ESV echoes (`"When you walk, it will guide you..."`, `"commandment is a lamp..."`, `"hot coals... scorched"`, `"People do not despise a thief..."`, `"accept no ransom..."`) with vigorous, concrete diction (`live fire into the fold of his robe`, `glowing embers`, `turns his face` capturing `יִשָּׂא פְנֵי`).

### Chapter 7 (`30` edits: `27` `OLV`, `3` `ODV`)
- **High-priority de-echoings:**
  - `7:1–5` `OLV` (+ `7:2` `ODV`): broke ESV/KJV echoes (`"apple of your eye"` → `pupil of your eye` in `OLV` / `your own eyesight` in `ODV`; `"tablet of your heart"` kept for `לוּחַ לִבֶּךָ` with `Loop them... inscribe them`; `"intimate friend"` → `dearest kin`).
  - `7:6–20` `OLV`: refreshed the twilight vignette (`peered down through the latticework`, `Boisterous is she and rebellious`, `lying in ambush`, `hardening her face`, `sacrifices of peace`, `woven spreads, / tapestries dyed in Egyptian linen`, `scented my bed with sprinkles`, `steep ourselves in love till daybreak`, `For the man is not at home`, `silver pouch`).
  - `7:22–23, 26–27` `OLV` (+ `7:23` `ODV`): broke ESV `"All at once he follows her, as an ox goes to the slaughter"`, `"arrow pierces through his liver... cost him his life"`, `"Her house is the road to Sheol"` → `Suddenly he walks right after her, / like a bull led to slaughter, / like a fettered captive marching to a fool’s rebuke,`, `until a shaft splits open his liver; / like a bird racing into a trap, / blind to the truth that his own life is the price.`, `Her house holds the roads of Sheol, / plunging down to death’s inner chambers.` (preserving plural `דַּרְכֵי` `roads`!).

### Chapter 8 (`38` edits: `36` `OLV`, `2` `ODV`) — Lady Wisdom’s Creation Hymn
- **Public Summons & Royal Authority (`8:1–21`):**
  - Broke verbatim ESV/NIV lines across `8:1` (`Does wisdom not call aloud?`), `8:4` (`children of humankind`), `8:6` (`opening of my lips yields equity`), `8:8` (`In righteousness stand all the sayings of my mouth`), `8:10` (`Receive my discipline above silver`), `8:13` (`The fear of Yahweh is hatred of evil; / pride, insolence, the path of evil, / and a perverted mouth I hate.`), `8:14` (preserving bold MT `I am understanding itself`), `8:15` (`lawgivers inscribe what is righteous`), `8:17` (`OLV`/`ODV`: `I cherish...`), `8:20–21` (`tracks of justice`, `bequeathing real substance`).
- **Creation Hymn (`8:22–31`):**
  - `8:22` `OLV`: preserved `brief_PRO.md` lock (`Yahweh possessed me at the beginning of his way,`) while breaking ESV's `"works of old"` → `before his earliest deeds of old.`
  - `8:23` `OLV`: `From everlasting I was installed, / from the very outset, before the earth’s dawn.`
  - `8:24–29` `OLV`: luminous, original hymn diction honoring exact Hebrew roots (`no deeps existed... springs flowed heavy with water`; `sunk into their bases`; `first clods of dust upon the world`; `traced the circle on the face of the deep` [echoing `Gen 1:2`]; `fastened the clouds high overhead`; `fixed the sea’s appointed bound, / lest its waters cross his spoken word, / when he carved out the foundations of the earth—`).
  - `8:30–31` `OLV` (+ `8:30` `ODV`): broke ESV `"like a master workman, and I was daily his delight, rejoicing before him always"` → `OLV`: `then I stood beside him as a master craftsman; / day by day I was his delight, / rejoicing in his presence at every hour,` · `ODV`: `then I was at his side as a skilled artisan; / I was his joy each passing day, / always laughing and rejoicing before him,` · `8:31` `OLV`: `playing happily across his inhabited world, / with all my delight among the children of humankind.`
- **Closing Appeal (`8:32–36`):**
  - Structural triple match across `5:7` / `7:24` / `8:32` (`Now therefore, my sons, listen to me`), beatitude `blessed` preserved in `8:32, 34`, `draws forth favor from Yahweh` (`8:35`), `strikes violence against his soul; / all who hate me are in love with death` (`8:36`).

### Chapter 9 (`18` edits: `18` `OLV`, `0` `ODV`)
- **All `18` `OLV` verses de-echoed; all `18` `ODV` verses verified already fresh and crisp.**
- Highlights:
  - `9:1` `OLV`: `Wisdom has raised her house; / she has quarried out her seven pillars.`
  - `9:2` `OLV`: `She has butchered her meat and blended her wine; / moreover she has arranged her table.`
  - `9:3` ↔ `9:14` `OLV`: deliberate symmetry on `מְרֹמֵי קָרֶת` (`crests of the city heights` / `atop the city heights`).
  - `9:4` ↔ `9:16` `OLV`: exact Hebrew mirror (`“Let anyone naive turn aside here!” / [And] to the one without sense she calls:`).
  - `9:10` `OLV`: **locked chiastic inclusio with `1:7`** (`The beginning of wisdom is the fear of Yahweh, / and knowledge of the Holy One is understanding.`).
  - `9:13` `OLV`: `Dame Folly is clamorous, / sheer naivety—she knows nothing at all.`
  - `9:17–18` `OLV`: `“Stolen waters taste sweet, / and secret bread brings delight.”` / `Yet he never knows the shades of the dead wait there, / that those she invited rest in the depths of Sheol.` (preserving plural `waters` and the biting pun on `קְרֻאֶיהָ` *those she invited*!).

---

## 5. Final Verification Output

```text
=== EXPORT_BIBLE AUDIT ===
PRO 5: ([], []) | auditor_model=''
PRO 6: ([], []) | auditor_model=''
PRO 7: ([], []) | auditor_model=''
PRO 8: ([], []) | auditor_model=''
PRO 9: ([], []) | auditor_model=''
Word ratio MIN: 1.17 (6, 7, 'analytical', 7, 6)
Word ratio MAX: 3.67 (6, 2, 'analytical', 22, 6)

=== VERIFY_WISDOM ===
{'book': 'PRO', 'chapters': 5, 'verses': 139, 'issues': ['PRO 5: missing auditor_model', 'PRO 6: missing auditor_model', 'PRO 7: missing auditor_model', 'PRO 8: missing auditor_model', 'PRO 9: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 6, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 6, 'olv_yahweh': 6, 'odv_yahweh': 6, 'poetry': 139, 'sheol_ok': 3, 'kq_ok': 4, 'kq_total': 4, 'kq_pairs': 4, 'auditor_ok': 0}
```

**Pass 2B Verdict:** **PASS** — Prologue (`PRO 1–9`) B2 (`ch 5–9`) is clean-room original, poetically luminous, faithful to MT/WLC, with all `8` Pass 2A apparatus fixes preserved verbatim and `auditor_model: ""` ready for Pass 3 sign-off.
