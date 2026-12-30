# OT Batch W10 — `ODV` (`dynamic`) Polish Audit: Psalms 119–134

- **Scope:** `json/ot/PSA/ch_119.json` through `ch_134.json` (`16` chapters, `277` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PSA\ch_119.json`–`ch_134.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False, separators=(',', ':')`) of all non-`dynamic` fields across `ch_119.json`–`ch_134.json`:

| State | SHA-256 |
|---|---|
| **Before** | `59309405e8ee2166c66ef350ba1aa3555bd5853929933167be60af416be13184` |
| **After** | `59309405e8ee2166c66ef350ba1aa3555bd5853929933167be60af416be13184` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 119 | 176 | 2,462 | 2,652 | 2,097 | -14.8% | -20.9% | 35 → 0 | 8 → 0 | 0 → 0 | 0 | 0 | 1.29–3.00 | 0 / 0 |
| 120 | 7 | 99 | 106 | 81 | -18.2% | -23.6% | 0 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.22–1.88 | 0 / 0 |
| 121 | 8 | 108 | 128 | 101 | -6.5% | -21.1% | 3 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.57–2.17 | 0 / 0 |
| 122 | 9 | 136 | 143 | 115 | -15.4% | -19.6% | 1 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.40–2.20 | 0 / 0 |
| 123 | 4 | 90 | 90 | 72 | -20.0% | -20.0% | 0 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.50–2.25 | 0 / 0 |
| 124 | 8 | 120 | 129 | 102 | -15.0% | -20.9% | 3 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.67–2.00 | 0 / 0 |
| 125 | 5 | 97 | 111 | 78 | -19.6% | -29.7% | 0 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.30–2.80 | 0 / 0 |
| 126 | 6 | 112 | 110 | 89 | -20.5% | -19.1% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.56–2.50 | 0 / 0 |
| 127 | 5 | 119 | 135 | 102 | -14.3% | -24.4% | 2 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.40–2.17 | 0 / 0 |
| 128 | 6 | 107 | 117 | 92 | -14.0% | -21.4% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.57–2.20 | 0 / 0 |
| 129 | 8 | 122 | 145 | 103 | -15.6% | -29.0% | 3 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.50–2.20 | 0 / 0 |
| 130 | 8 | 117 | 136 | 104 | -11.1% | -23.5% | 2 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.33–2.83 | 0 / 0 |
| 131 | 3 | 69 | 76 | 57 | -17.4% | -25.0% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.14–2.09 | 0 / 0 |
| 132 | 18 | 305 | 336 | 257 | -15.7% | -23.5% | 6 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.22–2.80 | 0 / 0 |
| 133 | 3 | 66 | 81 | 57 | -13.6% | -29.6% | 2 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.07–1.69 | 0 / 0 |
| 134 | 3 | 48 | 56 | 41 | -14.6% | -26.8% | 0 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.50–2.00 | 0 / 0 |
| **TOT** | **277** | **4,177** | **4,551** | **3,548** | **-15.1%** | **-22.0%** | **63 → 0** | **22 → 0** | **2 → 0** | **0** | **0** | **1.07–3.00** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **PSA 119:1** (tightened opening beatitude; locked `instruction` for `תּוֹרָה` per `119:92` note):
  - **Before:** “How blessed are those who live with blameless integrity,\nwalking in the instruction of Yahweh.”
  - **After:** “How blessed are the blameless,\nwho walk in Yahweh’s instruction.”

- **PSA 119:56** (note-locked causal `because` preserved, bloat trimmed):
  - **Before:** “This has been my steady blessing,\nbecause I have carefully kept your precepts.”
  - **After:** “This blessing has been mine,\nbecause I have kept your precepts.”

- **PSA 119:86** (semicolon, em-dash, and filler `completely` removed; staccato urgency preserved):
  - **Before:** “Every one of your commands is completely trustworthy;\nthey hunt me down with falsehood—come to my rescue!”
  - **After:** “All your commands are trustworthy.\nThey hunt me with lies. Help me!”

- **PSA 119:92** (note-locked `instruction` preserved, parallel elegance tightened):
  - **Before:** “If your instruction had not been my source of delight,\nI would have perished in my suffering.”
  - **After:** “Had your instruction not been my delight,\nI would have perished in affliction.”

- **PSA 119:138** (double filler `completely ... utterly` removed; matches Hebrew verb-object syntax):
  - **Before:** “The testimonies you have commanded are completely righteous\nand utterly trustworthy.”
  - **After:** “You issued your testimonies in righteousness\nand unshakable faithfulness.”

- **PSA 119:160** (`רֹאשׁ` → `sum`, `utterly` trimmed, `rulings` harmonized to `ordinances`):
  - **Before:** “The entirety of your word is utterly true,\nand every one of your righteous rulings lasts forever.”
  - **After:** “The sum of your word is truth.\nEvery righteous ordinance endures forever.”

- **PSA 121:4** (clean colon, tightened cadence without comma splice):
  - **Before:** “Take heart: he never dozes and never falls asleep,\nthe vigilant guardian of Israel.”
  - **After:** “Take heart: he neither dozes nor sleeps,\nthe guardian of Israel.”

- **PSA 123:2** (40w sentence split into two crisp couplets, exact 4-line parity preserved):
  - **Before:** “Just as servants keep their eyes fixed on their masters’ hand,\nand just as a servant girl watches the hand of her mistress,\nso our eyes remain fixed on Yahweh our God,\nwaiting until he extends his mercy to us.”
  - **After:** “Servants watch their masters’ hand,\nand a servant girl watches her mistress’s hand.\nSo our eyes stay fixed on Yahweh our God\nuntil he shows us mercy.”

- **PSA 124:6** (Wisdom Glossary lock restored: `בָּרַךְ` `H1288` → `Blessed`, not `Praise`):
  - **Before:** “Praise be to Yahweh,\nwho did not hand us over to be torn apart by their teeth!”
  - **After:** “Blessed be Yahweh,\nwho did not leave us to their teeth!”

- **PSA 127:2** (34w sentence split, tight poetic rhythm):
  - **Before:** “It gains you nothing to get up before sunrise and stay awake late at night,\nworking anxiously just to put food on the table,\nfor he freely gives peaceful sleep to those he loves.”
  - **After:** “It gains you nothing to rise before dawn and stay up late,\nworking anxiously for daily bread.\nHe freely grants sleep to those he loves.”

- **PSA 127:4** (Charter §4.2 gendered idiom restored: `בְּנֵי הַנְּעוּרִים` → `sons of one’s youth`):
  - **Before:** “Like sharp arrows held in a skilled warrior’s hand,\nso are the children born while a parent is still young.”
  - **After:** “Like arrows in a warrior’s hand,\nso are the sons of one’s youth.”

- **PSA 128:4** (Charter §4.2 gendered term restored: `הַגָּבֶר` `H1397` → `the man`):
  - **Before:** “Yes, this is the very blessing waiting for every person\nwho reveres Yahweh.”
  - **After:** “Yes, this is how the man is blessed\nwho reveres Yahweh.”

- **PSA 130:5** (semicolon removed, repeated `wait` cadence preserved, `promise` harmonized to `word` for `דָּבָר`):
  - **Before:** “I wait with eager longing for Yahweh; my whole being waits,\nand I anchor my hope in his promise.”
  - **After:** “I wait for Yahweh. My soul waits.\nI place my hope in his word.”

- **PSA 133:1** (Charter §4.2 gendered term restored: `אַחִים` `H251` → `brothers`; filler `truly`/`deeply` cut):
  - **Before:** “A pilgrim song of ascent, of David.\nLook how truly good and how deeply delightful it is\nwhen kindred people live side by side in harmony!”
  - **After:** “A pilgrim song of ascent, of David.\nHow good and delightful it is\nwhen brothers live together as one!”

- **PSA 134:1** (Wisdom Glossary lock restored: `בָּרַךְ` `H1288` → `bless Yahweh` echoing v. 3, all 3 `Yahweh` tokens preserved):
  - **Before:** “A pilgrim song of ascent.\nCome now, offer praise to Yahweh,\nall of you who serve Yahweh,\nwho stand on duty in the house of Yahweh throughout the night!”
  - **After:** “A pilgrim song of ascent.\nCome, bless Yahweh,\nall you servants of Yahweh,\nstanding watch in Yahweh’s house by night!”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (chs 119–134):** **PASS — `0` errors, `0` warnings** on every chapter (`16/16`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`H3068 = 75`, `H3069 = 0`, `ODV Yahweh = 75`; `0` deficits).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,`, `Now it came to pass`, `And it happened that`):** `9 → 0`.
- **Contractions:** `0` total (100% uncontracted across all 277 `is_poetry: true` verses, liturgies, prayers, and superscriptions).
- **Poetry `\n` Parity (chs 119–134):** **277/277 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances (only apostrophes in plural possessives `lips’` at `119:108` and `masters’` at `123:2`).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.07–3.00`** (strictly inside bounds on every verse).
- **Division Glossary & Charter §4.2 Locks:**
  - `H1288` (`בָּרַךְ`): **100% `bless`/`blessed`** (restored in `124:6`, `134:1–2`).
  - `H2617` (`חֶסֶד`): **100% `unfailing love`** (8/8 occurrences).
  - `H3050` (`יָהּ`): **100% `Yah`** (`122:4`, `130:3`).
  - `H8451` (`תּוֹרָה`) in `PSA 119`: **100% `instruction`** (25/25 occurrences, matching `119:92` note).
  - `H1397` (`גֶּבֶר`), `H1121` (`בָּנִים`), `H251` (`אַחִים`): restored in `127:4` (`sons`), `128:4` (`man`), `132:12` (`sons`), `133:1` (`brothers`).
  - `H2623` (`חָסִיד`): `faithful ones` (`132:9, 16`).
  - `H4496` (`מְנוּחָה`): `resting place` (`132:8, 14` echo preserved).
  - `PSA 119` Torah synonyms harmonized cleanly: `instruction` (`H8451`), `testimonies` (`H5713`/`H5715`), `precepts` (`H6490`), `statutes` (`H2706`/`H2708`), `commands` (`H4687`), `ordinances` (`H4941`), `word` (`H1697`), `promise` (`H565`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PSA 119:20 | aches with longing | גָּרְסָה נַפְשִׁי לְתַאֲבָה | is crushed with longing | Rare verb `גָּרַס` (`be crushed/ground down`, elsewhere only Lam 3:16) with hapax `תַּאֲבָה`. |
| PSA 119:56 | This blessing has been mine, because I have kept your precepts. | זֹאת הָיְתָה־לִּי כִּי פִקֻּדֶיךָ נָצָרְתִּי | This has been my practice: that I keep your precepts. | Causal `כִּי` preserved in `ODV` (matching `exegetical_note`), while `OLV` renders explicative. |
| PSA 119:70 | Their hearts are callous as fat | טָפַשׁ כַּחֵלֶב לִבָּם | Their hearts are curdled like milk | MT reads `חֵלֶב` (`fat/suet`); Swete LXX reads unvocalized `חלב` as `חָלָב` (`milk`). |
| PSA 119:83 | like a wineskin in smoke | כְּנֹאד בְּקִיטוֹר | like a wineskin in frost | Swete LXX reads `ἐν πάχνῃ` (`in frost/hoarfrost`) rather than hearth smoke. |
| PSA 119:160 | The sum of your word is truth. | רֹאשׁ־דְּבָרְךָ אֱמֶת | From the beginning your word is truth. | `רֹאשׁ` spans both `sum/essence` and `beginning/head`. |
| PSA 126:1 | we felt like dreamers | הָיִינוּ כְּחֹלְמִים | we were like those restored / comforted | Homograph `חָלַם II` (`dream`, H2492) vs. Swete LXX `ὡς παρακεκλημένοι` (`like those comforted`). |
| PSA 130:4 | Yet forgiveness belongs to you, so you are held in reverent awe. | כִּי־עִמְּךָ הַסְּלִיחָה לְמַעַן תִּוָּרֵא | Yet propitiation is with you, for your name’s sake | Swete LXX `ὁ ἱλασμός` and verse boundary join `ἕνεκεν τοῦ ὀνόματός σου`. |
| PSA 132:8 | Arise, Yahweh, to your resting place, you and the ark of your might! | קוּמָה יְהוָה לִמְנוּחָתֶךָ אַתָּה וַאֲרוֹן עֻזֶּךָ | ...the ark of your holiness / sanctuary | Swete LXX renders `עֻזֶּךָ` (`your might`) as `τοῦ ἁγιάσματός σου`; MT echoes `מְנוּחָתִי` in v. 14 and `2 Chr 6:41`. |

---

## Note-vs.-ODV Flags

None. Both `exegetical_note` entries that explicitly reference `ODV` across Psalms 119–134 remain 100% faithful after polish:
- `PSA 119:56` (notes causal `because I guarded your precepts` in `ODV` → polished `ODV` retains `because I have kept your precepts`).
- `PSA 119:92` (notes `תּוֹרָה` `H8451` locked consistently as `instruction` in `ODV` across Ps 119 → polished `ODV` retains `instruction` on all 25/25 `H8451` verses).
