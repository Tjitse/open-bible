# OT Batch W09 — `ODV` (`dynamic`) Polish Audit: Psalms 101–118

- **Scope:** `json/ot/PSA/ch_101.json` through `ch_118.json` (`18` chapters, `387` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PSA\ch_101.json`–`ch_118.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_101.json`–`ch_118.json`:

| State | SHA-256 |
|---|---|
| **Before** | `306ab60df3d9d02e808d9f43221f1e72a7db358cb8eb255160b0f2ab4e619b0c` |
| **After** | `306ab60df3d9d02e808d9f43221f1e72a7db358cb8eb255160b0f2ab4e619b0c` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 101 | 8 | 178 | 198 | 166 | -6.7% | -16.2% | 7 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.42–2.40 | 0 / 0 |
| 102 | 29 | 475 | 520 | 428 | -9.9% | -17.7% | 9 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.40–2.67 | 0 / 0 |
| 103 | 22 | 350 | 396 | 316 | -9.7% | -20.2% | 2 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.18–2.50 | 0 / 0 |
| 104 | 35 | 599 | 677 | 524 | -12.5% | -22.6% | 13 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.31–3.17 | 0 / 0 |
| 105 | 45 | 609 | 672 | 571 | -6.2% | -15.0% | 8 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.12–2.50 | 0 / 0 |
| 106 | 48 | 730 | 772 | 654 | -10.4% | -15.3% | 9 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.12–3.00 | 0 / 0 |
| 107 | 43 | 638 | 732 | 574 | -10.0% | -21.6% | 4 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.25–2.83 | 0 / 0 |
| 108 | 14 | 220 | 224 | 190 | -13.6% | -15.2% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.43–3.17 | 0 / 0 |
| 109 | 31 | 515 | 577 | 453 | -12.0% | -21.5% | 9 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.33–3.00 | 0 / 0 |
| 110 | 7 | 140 | 162 | 136 | -2.9% | -16.0% | 3 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.73–2.45 | 0 / 0 |
| 111 | 10 | 154 | 170 | 147 | -4.5% | -13.5% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.67–2.22 | 0 / 0 |
| 112 | 10 | 158 | 178 | 147 | -7.0% | -17.4% | 6 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.30–2.44 | 0 / 0 |
| 113 | 9 | 117 | 133 | 99 | -15.4% | -25.6% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.11–2.75 | 0 / 0 |
| 114 | 8 | 106 | 119 | 92 | -13.2% | -22.7% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.43–2.29 | 0 / 0 |
| 115 | 18 | 259 | 292 | 238 | -8.1% | -18.5% | 8 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.25–2.29 | 0 / 0 |
| 116 | 19 | 278 | 296 | 240 | -13.7% | -18.9% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.36–2.50 | 0 / 0 |
| 117 | 2 | 27 | 30 | 22 | -18.5% | -26.7% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.25–1.33 | 0 / 0 |
| 118 | 29 | 446 | 467 | 390 | -12.6% | -16.5% | 7 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.12–3.00 | 0 / 0 |
| **TOT** | **387** | **5,999** | **6,615** | **5,387** | **-10.2%** | **-18.6%** | **103 → 0** | **25 → 0** | **3 → 0** | **0** | **0** | **1.11–3.17** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **PSA 101:2** (em-dash parenthetical cleared, `integrity of heart` preserved per `WISDOM_glossary.json`, exact 3 lines):
  - **Before:** I will give careful thought to living a blameless life—\nwhen will you come to meet me?—\nI will conduct myself with wholehearted integrity inside my own household.
  - **After:** I will ponder the path of blamelessness.\nWhen will you come to me?\nI will live with integrity of heart inside my own house.

- **PSA 102:27** (32-word sentence split, semicolon removed, Heb 1:11–12 echo preserved crisp):
  - **Before:** All of them will perish, yet you remain standing;\nevery one of them will wear thin like an old garment;\nlike a cloak you will replace them, and they will vanish away.
  - **After:** They will perish, yet you remain.\nAll will wear out like a garment.\nLike a cloak you will change them, and they will pass away.

- **PSA 103:13** (padding trimmed, parallel fatherly cadence sharpened):
  - **Before:** Just as a loving father feels deep compassion for his children,\nYahweh pours out tender compassion on those who revere him.
  - **After:** As a father shows compassion to his children,\nYahweh shows compassion to those who revere him.

- **PSA 104:4** (double-accusative order matches `exegetical_note` and `OLV`):
  - **Before:** He turns the winds into his messengers,\nand blazing fire into his attendants.
  - **After:** He makes the winds his messengers\nand flaming fire his attendants.

- **PSA 104:24** (filler `and varied` / `every single one` trimmed, semicolon removed):
  - **Before:** How countless and varied are your works, Yahweh!\nYou designed every single one of them with wisdom;\nthe whole earth overflows with the life you have made.
  - **After:** How countless are your works, Yahweh!\nWith wisdom you made them all.\nThe earth is full of your creatures.

- **PSA 104:26** (hard lock `Leviathan` preserved verbatim, crisp diction):
  - **Before:** Ships glide across those waves,\nand Leviathan, whom you shaped to play in the deep.
  - **After:** There ships glide by,\nand Leviathan, whom you formed to play in it.

- **PSA 106:7** (32-word sentence split, `fathers` restored per Charter §4.2, locked `Red Sea` preserved):
  - **Before:** When our ancestors were in Egypt, they failed to grasp your wonderful deeds;\nthey did not remember your many acts of steadfast love,\nbut rebelled by the sea—right at the Red Sea.
  - **After:** Our fathers in Egypt gave no thought to your wonders.\nThey forgot your many acts of steadfast love.\nThey rebelled by the sea, at the Red Sea.

- **PSA 106:23** (32-word sentence split, em-dash removed, siege idiom `stood in the breach` preserved):
  - **Before:** So he declared that he would wipe them out—\nhad not Moses, his chosen servant, stepped into the breach before him\nto turn back his anger and keep him from destroying them.
  - **After:** So he spoke of destroying them.\nYet Moses, his chosen one, stood in the breach\nto turn back his wrath from wiping them out.

- **PSA 107:26** (bloat `completely` / semicolon trimmed, vivid storm rhythm kept):
  - **Before:** Their ships were hurled up toward the sky and plunged down into the depths;\nin their terror, their courage completely melted away.
  - **After:** They rose toward the sky and plunged to the depths.\nTheir courage melted in the peril.

- **PSA 109:21** (inverted `H3069` + `H136` sovereign compound preserved, semicolon removed):
  - **Before:** But you, Yahweh my Sovereign, intervene for me for the honor of your name;\nrescue me, because your unfailing love is good!
  - **After:** But you, Yahweh my Sovereign, act for me for your name’s sake.\nRescue me, because your unfailing love is good!

- **PSA 110:1** (critical Messianic anchor — lowercase `my lord`, `Yahweh`, `footstool`, NT echo of Matt 22:44 / Acts 2:34–35 / Heb 1:13):
  - **Before:** A psalm of David.\nYahweh declares to my lord:\n“Take your throne at my right hand\nuntil I put your enemies down as a footstool under your feet.”
  - **After:** A psalm of David.\nYahweh declares to my lord:\n“Take your seat at my right hand\nuntil I make your enemies a footstool for your feet.”

- **PSA 110:4** (critical Messianic anchor — `will not relent` tighter and truer to `לֹא יִנָּחֵם`, exact Heb 5:6 / 7:17, 21 cadence):
  - **Before:** Yahweh has sworn a solemn oath and will never go back on it:\n“You are a priest forever,\nin the priestly order of Melchizedek.”
  - **After:** Yahweh has sworn an oath and will not relent:\n“You are a priest forever\nin the order of Melchizedek.”

- **PSA 114:2** (`God’s` supplied once with 0× `Yahweh`, matching `exegetical_note` suspense note):
  - **Before:** Judah became God’s sacred dwelling,\nand Israel became his royal realm.
  - **After:** Judah became God’s sanctuary,\nand Israel his royal realm.

- **PSA 115:1** (liturgical anchor — crisp, reverent, em-dash cleared):
  - **Before:** Not to us, Yahweh, not to us—\nbring honor to your own name instead,\nbecause of your unfailing love and faithfulness.
  - **After:** Not to us, Yahweh, not to us.\nGive glory to your name instead,\nfor your unfailing love and faithfulness.

- **PSA 116:15** (filler `Deeply` removed, `faithful ones` aligned with `חֲסִידָיו` / `WISDOM_glossary.json`):
  - **Before:** Deeply costly in Yahweh’s eyes\nis the death of those devoted to him.
  - **After:** Costly in Yahweh’s sight\nis the death of his faithful ones.

- **PSA 118:22–23** (critical Messianic cornerstone anchor — crisp, reverent, Matt 21:42 / Acts 4:11 / 1 Pet 2:7 echo):
  - **Before (`22`):** The very stone the builders cast aside\nhas now become the chief cornerstone!
  - **After (`22`):** The stone the builders rejected\nhas become the cornerstone!
  - **Before (`23`):** This is Yahweh’s own doing,\nand it is astonishing in our eyes!
  - **After (`23`):** This is Yahweh’s doing,\nand it is marvelous in our eyes!

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (chs 101–118):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_wisdom.py PSA` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`150` chapters, `2,527` verses, `auditor_model: 150/150`, `H3068=687, H3069=8, H3050=43 | OAV YHWH=695, OLV Yahweh=695, ODV Yahweh=695`, `Poetry: 2459 | Sheol: 15/15 | K/Q noted: 65/65 (68 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`128` Hebrew `H3068+H3069` tokens = `128` `Yahweh` occurrences in `ODV`; `0` deficits).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers:** `0` true stiff openers (the only 2 regex matches are prepositional `For their sake` in `106:45` and locked superscription `For the choir director.` in `109:1`).
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `truly`, `merely`, `abundantly`, `totally`, `entirely`, `exceedingly`, `thoroughly`, `absolutely`):** `0`.
- **Contractions:** `0` across all 387 verses (poetry, prayers, liturgies, divine speeches, superscriptions).
- **Poetry `\n` Parity:** **`385/385` exact match** (`0` mismatches; `102:1` and `108:1` are prose superscriptions).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.11–3.17`** (strictly inside bounds on every verse).
- **Special locks preserved:** `H3050` standalone `Yah` (`102:19`, `115:17–18`, `118:5, 14, 17–19`), imperative `Hallelujah!` (`104:35`, `105:45`, `106:1, 48`, `111:1`, `112:1`, `113:1, 9`, `115:18`, `116:19`, `117:2`), `Leviathan` (`104:26`), `Sheol` (`116:3`), `Red Sea` (`106:7, 9, 22`), `God’s` with 0× `Yahweh` (`114:2`), `my lord` / `Melchizedek` (`110:1, 4`), `cornerstone` (`118:22–23`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PSA 104:4 | He makes the winds his messengers / and flaming fire his attendants | עֹשֶׂה מַלְאָכָיו רוּחוֹת מְשָׁרְתָיו אֵשׁ לֹהֵט | He makes his angels winds / and his servants a flaming fire | Hebrew double accusative permits both orders; ODV follows the storm-imagery context of vv. 2–3 (as documented in the note), while LXX/Heb 1:7 adopt the reverse order. |
| PSA 104:26 | Leviathan, whom you formed to play in it | לִוְיָתָן זֶה־יָצַרְתָּ לְשַׂחֶק־בּוֹ | Leviathan, whom you formed to play with him | Hard-locked `Leviathan`; suffix `בּוֹ` may refer either to the sea (`in it`) or to God sporting with the creature (`with him`, cf. Job 40:29). |
| PSA 109:6 | Appoint a wicked man over him. / Let an accuser stand at his right hand! | הַפְקֵד עָלָיו רָשָׁע וְשָׂטָן יַעֲמֹד עַל־יְמִינוֹ | Appoint a wicked judge over him / and a prosecutor at his right hand | Preserves masculine `רָשָׁע` and anarthrous `שָׂטָן` (`accuser`, not proper name Satan), contrasting with Yahweh at the needy’s right hand in v. 31. |
| PSA 110:1 | Yahweh declares to my lord | נְאֻם יְהוָה לַאדֹנִי | Oracle of Yahweh to my lord | Preserves the critical lexical distinction between `יְהוָה` (H3068), human/royal `אֲדֹנִי` (H113, lowercase), and divine `אֲדֹנָי` (H136) in v. 5. |
| PSA 110:3 | In holy splendor, / from the womb of dawn, the dew of your youth belongs to you | בְּהַדְרֵי־קֹדֶשׁ מֵרֶחֶם מִשְׁחָר לְךָ טַל יַלְדֻתֶיךָ | On the holy mountains, / from the womb of the morning, your youth are like dew | Famous consonantal/poetic crux; `בְּהַדְרֵי־קֹדֶשׁ` (`in holy splendor`) vs. `בְּהַרְרֵי` (`on holy mountains`, some MSS/Symmachus). |
| PSA 116:15 | Costly in Yahweh’s sight / is the death of his faithful ones | יָקָר בְּעֵינֵי יְהוָה הַמָּוְתָה לַחֲסִידָיו | Precious in Yahweh’s sight is the death of his faithful ones | In a thanksgiving psalm for deliverance from death, `יָקָר` conveys weighty cost/grievance (`not lightly surrendered`), making `costly` sharper than sentimental `precious`. |
| PSA 118:22 | The stone the builders rejected / has become the cornerstone | אֶבֶן מָאֲסוּ הַבּוֹנִים הָיְתָה לְרֹאשׁ פִּנָּה | The stone the builders rejected has become the capstone | `רֹאשׁ פִּנָּה` (`head of the corner`) may denote either the load-bearing foundation cornerstone or the crowning corner capstone; `cornerstone` matches NT tradition (Matt 21:42; Acts 4:11; 1 Pet 2:7). |
| PSA 118:27 | Bind the festal offering with cords / up to the horns of the altar | אִסְרוּ־חַג בַּעֲבֹתִים עַד־קַרְנוֹת הַמִּזְבֵּחַ | Join the festal procession with leafy boughs up to the horns of the altar | Classic liturgical crux; ODV preserves the direct sacrificial reading (`אִסְרוּ` + `חַג` + `עֲבֹתִים`), while LXX reflects Sukkot leafy boughs. |

---

## Note-vs.-ODV Flags

None. All 16 `exegetical_note` entries referencing `ODV` or `dynamic` across Psalms 101–118 (`102:17` future tense; `102:19` `Yah`; `104:4` winds→messengers/fire→attendants; `104:35`, `105:45`, `106:1`, `106:48`, `111:1`, `112:1`, `113:1`, `113:9`, `115:18`, `116:19`, `117:2` `Hallelujah!`; `106:7` `Red Sea`; `114:2` `God’s` with 0× `Yahweh`; `115:18` `we will bless Yah`) remain 100% consistent with the polished `ODV` text.
