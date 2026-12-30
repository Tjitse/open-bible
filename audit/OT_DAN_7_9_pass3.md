# Pass 3 Two-Stage Blind Back-Translation & Final Certification Report — Daniel (`DAN`) Chapters 7–9

- **Scope:** `DAN 7–9` (`3` chapters, `82` MT verses, `1,337` WLC/OSHB tokens — Aramaic `ch 7` [`28` vv / `492` tok] + Hebrew `ch 8–9` [`54` vv / `845` tok])
- **Files Certified & Stamped:**
  - [ch_07.json](json/ot/DAN/ch_07.json) (`28` vv, `492` tok, `9` poetic / `19` prose — **`3` `OLV` edits** + `auditor_model` stamped)
  - [ch_08.json](json/ot/DAN/ch_08.json) (`27` vv, `383` tok, `0` poetic / `27` prose — **`1` `OLV` + `2` `ODV` edits** + `auditor_model` stamped)
  - [ch_09.json](json/ot/DAN/ch_09.json) (`27` vv, `462` tok, `0` poetic / `27` prose — **`5` `OLV` + `2` `ODV` edits** + `auditor_model` stamped)
- **Total Stage 2 Surgical Edits Applied:** **`13` tier-line edits** (`9` `OLV`, `4` `ODV`, `0` `OAV`, `0` `exegetical_note`).
- **Governance:** Strictly bound by [CHARTER.md](CHARTER.md) v2.0, [brief_DAN.md](data/ot/DAN/brief_DAN.md), [glossary_major_prophets.json](data/ot/glossary_major_prophets.json), [OT_DAN_7_9_pass2a.md](audit/OT_DAN_7_9_pass2a.md), and [OT_DAN_7_9_pass2b.md](audit/OT_DAN_7_9_pass2b.md).
- **Certification Stamp (`auditor_model` on `ch_07.json`–`ch_09.json`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Status:** **CERTIFIED — PASS (`0` errors, `0` warnings, `auditor_ok=3/3`).**

---

## 1. Stage 1 — Blind English-Only Back-Translation & Flags

Stage 1 was executed strictly blind on ONLY the English `analytical`, `literary`, and `dynamic` strings dumped from `ch_07.json`–`ch_09.json` (zero access to `data/ot/DAN`, `Dan.xml`, `brief_DAN.md`, Swete CSVs, or prior audit reports during Stage 1).

### Blind Narrative & Structural Summary
- **Chapter 7 (`28` vv):** Year 1 of Belshazzar; Daniel dreams four beasts emerging from the sea (winged lion lifted upright with human heart; tilted bear gripping three ribs; four-winged, four-headed leopard; terrifying iron-toothed fourth beast with ten horns and a boasting little horn uprooting three). Poetic throne-room theophany (`7:9–10`): Ancient of Days seated in white robe/hair, fiery throne and wheels, river of fire, myriads, court convened, books opened. Fourth beast slain; remaining beasts lose dominion yet live on. Poetic cloud-coming oracle (`7:13–14`): *one like a son of man* comes with the clouds, reaches the Ancient of Days, and receives everlasting dominion over all peoples. Attendant interprets four kings and the little horn warring against the holy ones until judgment favors them, followed by the poetic fourth-kingdom oracle (`7:23–27`: ten kings, different king toppling three, *time, times, and half a time*, court verdict, everlasting kingdom given to the people of the holy ones).
- **Chapter 8 (`27` vv):** Year 3 of Belshazzar; vision in Susa beside the Ulai canal. Two-horned ram charging west, north, and south is shattered by a swift shaggy male goat from the west with a prominent horn. When the great horn snaps, four replace it, and a small horn grows toward south, east, and the Beautiful Land, magnifying itself against the host of heaven and Prince of the host, stripping the continual offering, and casting down the sanctuary foundation. Two holy beings ask how long: 2,300 evenings and mornings until the sanctuary is vindicated. Gabriel explains ram = Media/Persia, goat = Greece (first king), four kingdoms, fierce king destroying mighty ones and people of the holy ones, standing against the Prince of princes, shattered without human hand. Daniel falls ill, then resumes the king’s business.
- **Chapter 9 (`27` vv):** Year 1 of Darius son of Ahasuerus. Daniel perceives Jeremiah’s seventy years in the scrolls and prays an extended penitential confession (`9:3–19`), contrasting God’s righteousness and mercy with Israel’s rebellion and shame, invoking the Mosaic covenant curse, and pleading for Jerusalem and the sanctuary for God’s own sake. While praying, Gabriel sweeps in swiftly around the evening offering (`9:21`) and delivers the seventy-sevens decree (`9:23–27`): six purposes (`9:24`), exact two-stage division (`seven sevens` / `sixty-two sevens`, `9:25`), anointed one cut off, people of incoming ruler destroying city and sanctuary, flood, war, decreed desolations (`9:26`), one-seven covenant terminated halfway, and wing of abominations until decreed destruction pours out on the desolator (`9:27`).

### Stage 1 Flags Raised Blind (20 Checked in Stage 2)
- **`DAN 7`:** `7:2` `OLV` `churned` vs. `bursting-forth`; `7:5` `OLV` `tilted` vs. `raised-up`; `7:11` `OLV` `drawn by the noise`; `7:20` `OLV` `causing three to fall`; `7:21` `ODV` `was overcoming`; `7:27` `his/him` antecedent ambiguity; `7:28` `OLV` pleonastic `Thus far extends the end`.
- **`DAN 8`:** `8:3` `ODV` concessive `even though`; `8:6–8, 21–22` `OLV` goat pronoun shift (`he/his` → `its` → `his`); `8:12` `ODV` added `faithful` and flattened `alongside`; `8:17` `ODV` `mortal man` vs. `son of man`; `8:27` `OLV` `remained beyond understanding`.
- **`DAN 9`:** `9:8` `OLV` added `Yes,`; `9:13` `ODV` `failed to win back` nuance; `9:16` `OLV` instrumental `by` vs. `according to`; `9:17` `ODV` 2nd-person vs. 3rd-person `sake of the Lord`; `9:18` `OLV` awkward `not ... yet solely`; `9:24` `OLV` corporate `closure`; `9:25` `OLV` stiff calque `Take knowledge`; `9:27` `ODV` vivid paraphrase `Riding ... intruder`.

---

## 2. Stage 2 — Source-Verified Adjudication & Itemized Surgical Edits (`13` Edits)

Every Stage 1 flag was checked against `data/ot/DAN/ch_07..09.json`, `sources/morphhb/wlc/Dan.xml`, `brief_DAN.md`, `glossary_major_prophets.json`, and Swete CSV (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` — **both** Old Greek `Dan` and Theodotion `Dat`).

| # | File & Ref | Tier | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `ch_07.json` (`DAN 7:11`) | `OLV` | `Then, drawn by the noise of the insolent words` | `Then, at the sound of the insolent words` | Aram. `מִן־קָל` (conf. Th `Dat.7:11` `ἀπὸ φωνῆς`); removes ungrounded psychological gloss `drawn by`. |
| 2 | `ch_07.json` (`DAN 7:20`) | `OLV` | `that sprouted up, causing three to fall before it—` | `that sprouted up while three fell before it—` | Qere `וּנְפַלָה מִן־קֳדָמַהּ תְּלָת` (conf. OG `Dan.7:20` `ἐξέπεσαν … τρία`); restores intransitive verb agency. |
| 3 | `ch_07.json` (`DAN 7:28`) | `OLV` | `Thus far extends the end of the account.` | `Here stands the end of the account.` | Aram. `עַד־כָּה סוֹפָא דִי־מִלְּתָא`; removes pleonasm `extends the end` without echoing ESV. |
| 4 | `ch_08.json` (`DAN 8:3`) | `ODV` | `the second horn rose taller than the first, even though it grew in afterward.` | `one rose taller than the other, and the taller one grew in afterward.` | Heb. `וְהָאַחַת גְּבֹהָה מִן־הַשֵּׁנִית וְהַגְּבֹהָה עֹלָה בָּאַחֲרֹנָה`; removes unsupported concessive `even though` and preserves MT order. |
| 5 | `ch_08.json` (`DAN 8:12`) | `ODV` | `the faithful host and the daily sacrifice were placed under its power.` | `a host was handed over alongside the daily sacrifice.` | Heb. `וְצָבָא תִּנָּתֵן עַל־הַתָּמִיד`; drops unsupported gloss `faithful` and restores `alongside`. |
| 6 | `ch_08.json` (`DAN 8:21`) | `OLV` | `between its eyes is its first king.` | `between his eyes is the first king.` | Heb. `בֵּין־עֵינָיו הוּא הַמֶּלֶךְ הָרִאשׁוֹן`; harmonizes goat/king pronoun `he/him/his` with `8:6–8, 22`. |
| 7 | `ch_09.json` (`DAN 9:8`) | `OLV` | `Yes, Yahweh, disgrace rests upon our faces—` | `Yahweh, disgrace rests upon our faces—` | Heb. `יְהוָה לָנוּ בֹּשֶׁת הַפָּנִים`; removes ungrounded affirmative `Yes,`. |
| 8 | `ch_09.json` (`DAN 9:13`) | `ODV` | `yet we still have failed to win back the favor of Yahweh our God—` | `yet we still have not sought the favor of Yahweh our God—` | Heb. `וְלֹא־חִלִּינוּ אֶת־פְּנֵי יְהוָה` (conf. OG `οὐκ ἐξεζητήσαμεν`, Th `οὐκ ἐδεήθημεν`); removes implication of failed effort. |
| 9 | `ch_09.json` (`DAN 9:16`) | `OLV` | `Lord, by all your righteous deeds,` | `Lord, according to all your righteous deeds,` | Heb. `כְּכָל־צִדְקֹתֶךָ`; restores normative `כְּ` force instead of instrumental `by`. |
| 10 | `ch_09.json` (`DAN 9:18`) | `OLV` | `yet solely by your vast compassion.` | `but solely by your vast compassion.` | Idiomatic English correlation for Heb. `לֹא עַל־… כִּי עַל־…` (`not … but`). |
| 11 | `ch_09.json` (`DAN 9:24`) | `OLV` | `to bring sin to closure,` | `to bring sin to its end,` | Qere `וּלְהָתֵם חַטָּאת`; replaces modern/corporate `closure` with crisp prophetic register (zero ESV echo). |
| 12 | `ch_09.json` (`DAN 9:25`) | `OLV` | `Take knowledge, then, and understand:` | `Learn this, then, and understand:` | Heb. `וְתֵדַע וְתַשְׂכֵּל`; eliminates stiff calque `Take knowledge`. |
| 13 | `ch_09.json` (`DAN 9:27`) | `ODV` | `Riding the wing of abominations will appear a desolating intruder,` | `On the wing of abominations will arrive a desolator,` | Heb. `וְעַל כְּנַף שִׁקּוּצִים מְשֹׁמֵם`; drops unsupported `Riding`/`intruder` and echoes `שֹׁמֵם` cognate. |

### Stage 1 Flags Verified Faithful & Retained (No Change Warranted)
- **`7:2` `OLV`** `churned` (vivid literary rendering distinguishing `OLV` from `ODV` `burst across`).
- **`7:5` `OLV`** `tilted on one side` (natural rendering of `לִשְׂטַר־חַד הֳקִמַת`).
- **`7:21` `ODV`** `was overcoming them` (aptly reflects durative Aramaic participle `יָכְלָה`).
- **`7:27`** `his kingdom / obey him` (faithfully preserves ambiguous MT 3ms suffixes `-ēh` / `lēh`).
- **`8:17` `ODV`** `mortal man` (matches glossary `H1121 + H120` dynamic lock).
- **`8:27` `OLV`** `remained beyond understanding` (idiomatic rendering of `וְאֵין מֵבִין`).
- **`9:17` `ODV`** `For your own sake, O Lord` (natural dynamic prayer address while `OAV`/`OLV` keep literal 3rd-person `for the sake of the Lord`).

---

## 3. Complete Hard-Lock, Apparatus & Final Gate Verification

| Check | Verified Result |
|---|---|
| `H3068` (`יְהוָה`, all `8×` in `ch 9`: `9:2, 4, 8, 10, 13, 14 [2×], 20`) | **`8/8/8`** (`YHWH` / `Yahweh` / `Yahweh`), **`0` `LORD`** |
| `H136` (`אֲדֹנָי`, all `10×` in `ch 9`) | **`10/10/10`** (`Lord`) |
| `H430` / `H410` / `H5943` / `H5946` / `H6922` / `H6918` / `H7620` / `H4899` | Exact match to `Dan.xml` (`13` / `1` / `1` / `4` / `6` / `3` / `6` / `2`) |
| Masoretic *Ketiv/Qere* (`14` vv / `21` pairs) | **`21/21`** verbatim vowel-pointed matches in `exegetical_note` (`meteg`/cantillation normalized); `21/21` primary tiers follow *Qere* |
| `7:13` lowercase `one like a son of man` | **`3/3` tiers locked** |
| `9:24–26` lowercase `anointed one` / `anointed ruler` | **`0`** capitalized `Messiah` / `Anointed One` / `Son of Man` |
| `9:25` Masoretic *athnach* separation (`seven sevens` / `sixty-two sevens`) | **`3/3` tiers locked** (`OAV`: `sixty and two sevens`) |
| Poetic / Prose structure & `\n` parity | **`9` poetic (`7:9–10, 13–14, 23–27`, exact `\n` parity) + `73` prose (`0` `\n`)** |
| Word ratios across all `246` tier strings | **`min=1.09` (`7:17 analytical`), `max=2.90` (`8:11 dynamic`)** — all inside `[0.85, 4.20]` |
| All `7/7` Pass 2A fixes (`7:21, 7:24, 8:6, 8:9, 8:11, 8:24, 9:21`) | **`7/7` intact verbatim** |
| Quotes & Typography | **`0` ASCII quotes, balanced curly double quotes (`final_depth=0`), balanced single-quote spans (`7:17–18`, `7:23–27`), `0` stray `*`/`_`, `0` ASCII `->`, `0` doubled words** |
| `OLV`/`ODV` Bans & Note Hygiene | **`0` `LORD`, `0` `behold`, `0` `shall`, `0` contractions, `0` `[...]`, `0` archaicisms, `0` internal meta-language** |
| `auditor_model` stamp (`ch_07.json`–`ch_09.json`) | **`3/3` exact:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` |
| `export_bible.audit_ot_chapter("DAN", ch, src, tr)` | **`DAN 7`: `([], [])`, `DAN 8`: `([], [])`, `DAN 9`: `([], [])`** |
| `verify_major_prophets.py DAN` (filtered to `DAN 7–9`) | **`0` errors, `0` warnings, `auditor_ok=3/3`** *(book-wide: `auditor_model: 9/12`, `H3068=8`, `OAV YHWH=8, OLV Yahweh=8, ODV Yahweh=8`, `K/Q noted: 80/80 [116 pairs]`; sole remaining notices are `DAN 10–12` missing `auditor_model`)* |
