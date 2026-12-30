# Pass 2B Literary & Clean-Room Audit — Book of Joel (`JOL 1–4`)

**Auditor Role:** Pass 2B Literary / Clean-Room Auditor  
**Scope:** Entire book of Joel (`4` chapters · `73` verses · `957` WLC/OSHB tokens)  
**Pass 3 Handoff:** `auditor_model` intentionally left `""` across `ch_01.json`–`ch_04.json`  
**Files Edited:** `translations/ot/JOL/ch_01.json` (`13` vv), `ch_02.json` (`18` vv), `ch_03.json` (`4` vv), `ch_04.json` (`14` vv) — `49` verses / `50` tier replacements (`49` `OLV`, `1` `ODV` at `4:10`). `data/ot/`, `glossary_minor_prophets.json`, and `brief_JOL.md` untouched.

---

## 1. Automated Gate Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOL", 1..4, src, tr)` | `([], [])` on all `4` chapters |
| `verify_minor_prophets.verify_book("JOL")` | **`0` non-auditor issues, `0` warnings, `0` info** (`issues`: only the `4` intentional `missing auditor_model` flags) |
| `H3068` (`יהוה`) exact parity | **`33/33/33/33`** (`OAV`=`YHWH`, `OLV`=`Yahweh`, `ODV`=`Yahweh`; `0` `LORD`) |
| `H3069` / `H3050` / `H136` / `H7585` | `0 / 0 / 0 / 0` (`H430` = `11`) |
| Masoretic *Ketiv/Qere* | `1/1` (`4:1`: *Qere* followed in main text, *Ketiv* preserved in note) |
| Prose vs. Poetry & `\n` parity | `1:1` prose (`is_poetry: false`, `0` `\n`); `72` poetic vv (`is_poetry: true`, exact `\n` parity across `OAV`/`OLV`/`ODV`) |
| Word-ratio bounds (`[0.85, 4.20]`) | **`100%` pass** — actual range **`[1.25, 3.25]`** (min `4:1 OLV` `15/12`; max `1:3 ODV` `26/8`) |
| `[EV ...]` versification tags | **`26/26` preserved** (`3:1–5` → `[EV 2:28–32]`; `4:1–21` → `[EV 3:1–21]`) |
| Typography & hygiene | `0` ASCII quotes, `100%` balanced curly quotes (multi-verse quote opens `2:19`, closes `2:20` across all 3 tiers), `0` `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, `0` doubled English words, `0` stray `*`/`_`, `0` internal meta-language (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`) |

*(Note: automated regex scans flagged only non-defect Hebrew/Greek tokens in `exegetical_note`—vowel-split `י`/`ה` inside `יְהוָה` and Swete’s tripled Greek interjection `Οἴμοι` at `1:15`.)*

---

## 2. Pass 2A Fixes & Hard Locks Preserved

- **`3:5` `OAV`:** `[will be those] whom` — **preserved**
- **`4:21` `OAV`:** `[lit. acquit / cleanse]` and `not [yet] avenged` — **preserved**
- **`4:11`, `4:16`, `4:19`, `4:21` `exegetical_note`:** BDB `H5789` gloss, `virtually verbatim` Amos `1:2`, `exact syntactic parallel` Obad `1:10`, and `ἐκζητήσω` → `דָּרַשׁ` — **all preserved**
- **`Day of Yahweh` (`5×`):** exact in `OLV` and `ODV` (`1:15`, `2:1`, `2:11`, `3:4`, `4:14`); `day of YHWH` in `OAV`
- **Locust catalogue (`1:4`, `2:25`):** `shearing locust`, `swarming locust`, `leaping locust`, `consuming locust` locked in exact rotated MT order across all three tiers
- **Internal structural echoes preserved:** `1:14` ↔ `2:15` (`Consecrate a fast; summon a solemn gathering`), `2:1` ↔ `2:15` (`Sound the ram’s horn across Zion`), `2:10b` ↔ `4:15` (`the sun and moon darken, / and the stars call back their radiance`), `2:26` ↔ `2:27` (`and my people will never again suffer shame`), `3:1` ↔ `3:2` (`pour my Spirit out`), `4:4` ↔ `4:7` (`turn your repayment back upon your heads`)
- **Glossary locks preserved:** `H2617` `steadfast love` (`2:13`), `H6666` `righteousness` (`2:23`), `H5002` `declares Yahweh` (`2:12`), `H127` `ground` (`1:10`, `2:21`), `H2822` `darkness` (`2:2`, `3:4`), `H4503`+`H5262` `grain offering and drink offering` (`1:9`, `1:13`, `2:14`), `H7782` `ram’s horn` (`2:1`, `2:15`), `H6942` `consecrate` (`1:14`, `2:15`, `4:9`)

---

## 3. Clean-Room De-Echo Audit — Key Iconic Passages (`OLV`)

Echo-pattern hits dropped sharply from **~87 hits across 43 verses** down to **21 minimal literal idioms / proper names / glossary terms** (e.g., *Valley of Jehoshaphat*, *garden of Eden*, *grain offering and drink offering*, *consecrate a fast*, *for Yahweh has spoken*, *dwells in Zion*, *there is no other*).

| Ref | Prior `OLV` (echo-heavy) | Revised `OLV` (fresh prophetic cadence) |
|---|---|---|
| **`1:4`** | What the shearing locust left, the swarming locust has eaten… | What remained after the shearing locust, the swarming locust devoured… |
| **`2:1`** | Blow the ram’s horn in Zion; / sound the alarm on my holy mountain!… | Sound the ram’s horn across Zion; / raise the warning cry on my holy mountain! / Let every dweller in the land shudder, / for the Day of Yahweh is arriving—indeed, it draws near! |
| **`2:2`** | …a day of clouds and thick darkness! / Like dawn spreading across the mountains… | …a day of rolling cloud and dense darkness— / like daybreak stretching over the ridges / comes a people vast and mighty; / its like has never stood in ages past, / nor will return through the years of generation upon generation. |
| **`2:12`** | “Yet even now,” declares Yahweh, / “return to me with all your heart, / with fasting, with weeping, and with mourning.” | “Even now,” declares Yahweh, / “return to me with your whole heart— / in fasting, in weeping, and in loud lament.” |
| **`2:13`** | Rend your hearts and not your garments, / and return to Yahweh your God; / for he is gracious and compassionate, / slow to anger and abounding in steadfast love, / and he relents from sending disaster. | Tear your heart, not your garments; / turn back to Yahweh your God, / for gracious and compassionate is he— / patient in anger, rich in steadfast love, / and ready to relent from calamity. |
| **`2:25`** | I will repay you for the years / that the swarming locust has eaten… | I will make full restitution to you for the years / devoured by the swarming locust, the leaping locust, the consuming locust, and the shearing locust— / my great army that I sent among you. |
| **`3:1`** `[EV 2:28]` | Then afterward this will come to pass: / I will pour out my Spirit over all flesh… | Afterward, it will happen / that I pour my Spirit out across all flesh: / your sons and daughters will speak prophecy, / your aged ones will dream dreams, / and your young men will witness visions. |
| **`3:4`** `[EV 2:31]` | The sun will be turned into darkness, / and the moon into blood, / before the coming of the great and awesome Day of Yahweh. | The sun will transform into darkness, / and the moon into blood, / before the coming of the Day of Yahweh, great and awesome. |
| **`3:5`** `[EV 2:32]` | Then everyone who calls on the name of Yahweh will be delivered; / for on Mount Zion and in Jerusalem there will be deliverance… | Then whoever calls upon Yahweh’s name will escape safely; / for on Mount Zion and in Jerusalem deliverance awaits, / just as Yahweh promised— / among the survivors whom Yahweh calls. |
| **`4:10`** `[EV 3:10]` | Beat your plowshares into swords, / and your pruning hooks into spears; / let the weakling say, “I am a mighty warrior!” | Hammer your plowshares into swords, / and your pruning knives into spears! / Let the weakling boast, “I am a mighty warrior!” *(also refreshed `ODV`: “Reforge your plowshares into swords, / and turn your pruning hooks into spears!”)* |
| **`4:14`** `[EV 3:14]` | Multitudes, multitudes in the Valley of Decision! / For the Day of Yahweh is near in the Valley of Decision. | Throngs upon throngs in the Valley of Verdict! / For the Day of Yahweh draws near in the Valley of Verdict. |
| **`4:16`** `[EV 3:16]` | Yahweh roars from Zion, / and thunders his voice from Jerusalem, / and the heavens and the earth quake; / yet Yahweh is a refuge for his people, / and a stronghold for the people of Israel. | From Zion Yahweh roars, / from Jerusalem his voice thunders out; / the heavens and earth shudder— / yet Yahweh is a shelter for his people, / a fortress for the children of Israel. |

---

## 4. Complete Itemized Edit Summary (`49` vv / `50` fields)

- **`ch_01.json` (`13` `OLV` edits):** `1:2, 1:3, 1:4, 1:5, 1:6, 1:7, 1:9, 1:10, 1:11, 1:12, 1:13, 1:14, 1:15`
- **`ch_02.json` (`18` `OLV` edits):** `2:1, 2:2, 2:3, 2:10, 2:11, 2:12, 2:13, 2:14, 2:15, 2:16, 2:17, 2:18, 2:19, 2:21, 2:24, 2:25, 2:26, 2:27`
- **`ch_03.json` (`4` `OLV` edits):** `3:1, 3:2, 3:4, 3:5`
- **`ch_04.json` (`14` vv — `14` `OLV` + `1` `ODV` edits):** `4:1, 4:2, 4:3, 4:4, 4:7, 4:9, 4:10` (`OLV` & `ODV`), `4:13, 4:14, 4:15, 4:16, 4:18, 4:19, 4:20`

---

## 5. Sign-Off

Joel `1–4` (`73` vv, `957` tokens) passes Pass 2B literary / clean-room auditing, poetic cadence polish, hard-lock preservation, and Charter v2.0 hygiene with **zero** remaining defects and `auditor_model == ""` ready for Pass 3 blind back-translation and final stamp.
