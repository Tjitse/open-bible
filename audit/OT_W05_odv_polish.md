# OT Batch W05 — `ODV` (`dynamic`) Polish Audit: Psalms 21–40

- **Scope:** `json/ot/PSA/ch_21.json` through `ch_40.json` (`20` chapters, `360` verses; `351` poetic verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PSA\ch_21.json`–`ch_40.json`
- **Note on Versification:** MT versification is used throughout (e.g., `PSA 22:2` = EV `22:1`; `PSA 22:17` = EV `22:16`; `PSA 22:19` = EV `22:18`; `PSA 34:21` = EV `34:20`; `PSA 40:7–9` = EV `40:6–8`).

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_21.json`–`ch_40.json`:

| State | SHA-256 |
|---|---|
| **Before** | `19ec492a9e76ddf02d0840253db613b50e6a72a742f8e2bb9da8c664dd2846b3` |
| **After** | `19ec492a9e76ddf02d0840253db613b50e6a72a742f8e2bb9da8c664dd2846b3` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 21 | 14 | 233 | 249 | 203 | -12.9% | -18.5% | 6 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.62–2.67 | 0 / 0 |
| 22 | 32 | 592 | 659 | 515 | -13.0% | -21.9% | 17 → 0 | 5 → 0 | 1 → 0 | 0 | 0 | 1.67–2.67 | 0 / 0 |
| 23 | 6 | 122 | 137 | 107 | -12.3% | -21.9% | 6 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.80–2.00 | 0 / 0 |
| 24 | 10 | 172 | 180 | 155 | -9.9% | -13.9% | 0 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.40–2.50 | 0 / 0 |
| 25 | 22 | 344 | 385 | 293 | -14.8% | -23.9% | 7 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.17–2.60 | 0 / 0 |
| 26 | 12 | 176 | 220 | 154 | -12.5% | -30.0% | 4 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.33–2.40 | 0 / 0 |
| 27 | 14 | 303 | 368 | 268 | -11.6% | -27.2% | 6 → 0 | 6 → 1\* | 3 → 0 | 0 | 0 | 1.33–2.40 | 0 / 0 |
| 28 | 9 | 199 | 237 | 164 | -17.6% | -30.8% | 5 → 0 | 1 → 0 | 2 → 0 | 0 | 0 | 1.30–2.27 | 0 / 0 |
| 29 | 11 | 167 | 191 | 136 | -18.6% | -28.8% | 8 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.22–1.80 | 0 / 0 |
| 30 | 13 | 224 | 255 | 200 | -10.7% | -21.6% | 6 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.43–2.60 | 0 / 0 |
| 31 | 25 | 457 | 561 | 403 | -11.8% | -28.2% | 14 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.23–2.67 | 0 / 0 |
| 32 | 11 | 230 | 264 | 206 | -10.4% | -22.0% | 5 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.33–2.50 | 0 / 0 |
| 33 | 22 | 345 | 393 | 285 | -17.4% | -27.5% | 10 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.12–2.43 | 0 / 0 |
| 34 | 23 | 358 | 412 | 298 | -16.8% | -27.7% | 9 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.38–2.33 | 0 / 0 |
| 35 | 28 | 515 | 591 | 438 | -15.0% | -25.9% | 13 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.45–2.67 | 0 / 0 |
| 36 | 13 | 224 | 266 | 194 | -13.4% | -27.1% | 3 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.25–3.17 | 0 / 0 |
| 37 | 40 | 662 | 757 | 560 | -15.4% | -26.0% | 12 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.38–2.80 | 0 / 0 |
| 38 | 23 | 351 | 390 | 304 | -13.4% | -22.1% | 8 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.50–2.67 | 0 / 0 |
| 39 | 14 | 294 | 334 | 250 | -15.0% | -25.1% | 11 → 0 | 1 → 0 | 2 → 0 | 0 | 0 | 1.64–2.67 | 0 / 0 |
| 40 | 18 | 419 | 448 | 357 | -14.8% | -20.3% | 14 → 0 | 4 → 0 | 2 → 0 | 0 | 0 | 1.47–2.67 | 0 / 0 |
| **TOT** | **360** | **6,387** | **7,297** | **5,490** | **-14.0%** | **-24.8%** | **164 → 0** | **42 → 1\*** | **15 → 0** | **0** | **0** | **1.12–3.17** | **0 / 0** |

*\*Single intentional em-dash retained at `PSA 27:13` to mark the genuine Hebrew aposiopesis/anacoluthon (`לוּלֵא הֶאֱמַנְתִּי...`, explicitly documented in the verse’s `exegetical_note`).*

---

## 3. Notable Before / After Samples

- **PSA 22:2** (EV `22:1`; Messianic anchor matching `MAT 27:46` — tightened without softening):
  - **Before:** “My God, my God, why have you abandoned me?\nWhy do you remain so far from rescuing me, so distant from my anguished cries?”
  - **After:** “My God, my God, why have you abandoned me?\nWhy so far from saving me, from my anguished cries?”

- **PSA 22:7** (EV `22:6`; Charter §4.2 explicit male term `אִישׁ` H376 restored):
  - **Before:** “But I am treated like a worm, not even a human being—\nscorned by everyone and despised by the crowd.”
  - **After:** “Yet I am a worm, no man.\nScorned by everyone and despised by the people.”

- **PSA 22:17** (EV `22:16`; critical Messianic crux — crisp tricolon, `pierced my hands and my feet` preserved verbatim):
  - **Before:** “A pack of dogs closes in around me;\na gang of evildoers hems me in—\nthey have pierced my hands and my feet.”
  - **After:** “Dogs surround me.\nA pack of evildoers closes in.\nThey have pierced my hands and my feet.”

- **PSA 22:19** (EV `22:18`; aligned with `JHN 19:24`):
  - **Before:** “They split up my garments among themselves\nand throw lots to claim my clothing.”
  - **After:** “They divide my garments among themselves\nand cast lots for my clothing.”

- **PSA 22:23** (EV `22:22`; Charter §4.2 `לְאֶחָי` H251 restored to `my brothers`):
  - **Before:** “I will proclaim your name to my brothers and sisters;\nin the heart of the gathered assembly I will sing your praise.”
  - **After:** “I will declare your name to my brothers.\nAmid the assembly I will praise you.”

- **PSA 23:4** (liturgical anchor — bloat trimmed, classic cadence restored, 4 lines / 3 `\n` preserved):
  - **Before:** “Even when I must walk through the darkest, deadliest gorge,\nI will fear no danger, for you are right beside me;\nyour shepherd’s club and walking staff—\nthey steady and reassure me.”
  - **After:** “Even when I walk through the valley of deep shadow,\nI fear no evil, for you are with me.\nYour rod and your staff,\nthey comfort me.”

- **PSA 23:6** (liturgical close — trimmed from 31w to 21w while keeping `unfailing love` locked):
  - **Before:** “Surely goodness and unfailing love will chase after me every day of my life,\nand I will make my home in the house of Yahweh for all my days to come.”
  - **After:** “Surely goodness and unfailing love will pursue me all the days of my life,\nand I will dwell in Yahweh’s house forever.”

- **PSA 27:13** (only intentional em-dash in batch — genuine Hebrew aposiopesis preserved):
  - **Before:** “I would have despaired completely, if I had not believed\nI would witness Yahweh’s goodness while I still live in this world!”
  - **After:** “Had I not believed I would see\nYahweh’s goodness in the land of the living—!”

- **PSA 31:6** (EV `31:5`; aligned with `LUK 23:46`, filler `utter` cut):
  - **Before:** “Into your care I place my spirit for safekeeping;\nyou have rescued me, Yahweh, the God of utter faithfulness.”
  - **After:** “Into your hands I entrust my spirit.\nYou have redeemed me, Yahweh, God of truth.”

- **PSA 32:1–2** (quoted in `ROM 4:7–8`; `אַשְׁרֵי` restored to `Blessed`, filler `completely` cut):
  - **Before (v. 1):** “Of David. A Maskil.\nWhat deep joy belongs to the one whose rebellion is carried away,\nwhose sin is completely covered over!”
  - **After (v. 1):** “Of David. A Maskil.\nBlessed is the one whose rebellion is forgiven,\nwhose sin is covered.”
  - **Before (v. 2):** “What deep joy belongs to anyone whose guilt Yahweh does not hold against them,\nand whose inner spirit harbors no deceit!”
  - **After (v. 2):** “Blessed is the one whose guilt Yahweh does not count against him,\nand in whose spirit there is no deceit.”

- **PSA 34:21** (EV `34:20`; quoted in `JHN 19:36`):
  - **Before:** “He protects every bone in his body;\nnot even one of them will be broken.”
  - **After:** “He protects all his bones.\nNot one of them will be broken.”

- **PSA 40:7** (EV `40:6`; MT `כָּרִיתָ` preserved faithfully; LXX/`HEB 10:5` logged in alternatives below):
  - **Before:** “You did not delight in animal sacrifice or grain offering;\ninstead, you have opened ears for me to listen;\nyou did not ask for burnt offering or sin offering.”
  - **After:** “Sacrifice and grain offering you did not desire,\nbut ears you have dug open for me.\nBurnt offering and sin offering you did not ask.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (chs 21–40):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_wisdom.py PSA` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`150` chapters, `2,527` verses, `auditor_model: 150/150`, `H3068=687, H3069=8, H3050=43 | OAV YHWH=695, OLV Yahweh=695, ODV Yahweh=695`, `Poetry: 2459 | Sheol: 15/15 | K/Q noted: 65/65 (68 pairs)`).
- **Divine Name Lock (`Yahweh >= H3068+H3069` per verse):** **PASS** (`H3068=162, H3069=0`, `ODV Yahweh=162`, **`0` deficits**; `PSA 27:4` 3rd occurrence verified intact).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese conjunctional openers:** `0` (only 8 literal prepositional occurrences of `For the choir director` / `For your name’s sake`).
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `thoroughly`, `truly`):** `0`.
- **Contractions:** `0` (strictly dignified across all psalms, prayers, liturgies, and superscriptions).
- **Poetry `\n` Parity (`351` `is_poetry: true` verses):** **`351/351` exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.12–3.17`** (strictly inside bounds on all 360 verses).
- **Wisdom Glossary Consistency:** `H2617 חֶסֶד` **18/18** `unfailing love`; `Selah` (`H5542`) and `Sheol` (`H7585`) 100% preserved; gendered terms restored (`22:7` `no man`, `22:23` `my brothers`, `25:12` `the man`, `26:9` `men of bloodshed`, `34:9` `the man`, `37:7` `the man`, `37:23` `a man’s steps`, `37:37` `the man of peace`, `39:7` `every man`, `39:12` `a man`, `39:13` `all my fathers`, `40:5` `the man`).
- **Singular/plural consistency tightened:** `PSA 34:20` (`The righteous faces… him`), `PSA 37:25–26, 30–33` (`the righteous … he/his/him`), `PSA 39:7` (`Every man … All their bustle [pl. יֶהֱמָיוּן] … He piles up`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PSA 22:17 | They have pierced my hands and my feet. | כָּאֲרִי יָדַי וְרַגְלָי | like a lion [are] my hands and my feet | MT consonantal text reads `כָּאֲרִי` (`like a lion`); `5/6ḤevPs` (`כארו`), Swete LXX (`ὤρυξαν`), Peshitta, and Vulgate read `they pierced/dug`. |
| PSA 22:23 | to my brothers | לְאֶחָי | to my brothers and sisters | Hebrew `אָח` (H251) and Heb 2:12 LXX `τοῖς ἀδελφοῖς μου` are masculine plural; ODV restores `brothers` per Charter §4.2 (note NT `HEB 2:12` currently reads `brothers and sisters`). |
| PSA 23:4 | valley of deep shadow | בְּגֵיא צַלְמָוֶת | valley of the shadow of death | Traditional Masoretic compound pointing (`ṣēl-māwet`, LXX `σκιᾶς θανάτου`) vs. abstract Semitic root `ṣalmût` (`deep gloom / darkness`). |
| PSA 27:13 | Had I not believed I would see Yahweh’s goodness in the land of the living—! | לׅׄוּלֵׅׄאׅׄ הֶאֱמַנְתִּי לִרְאוֹת בְּטוּב יְהוָה בְּאֶרֶץ חַיִּים | I am confident I will see Yahweh’s goodness in the land of the living. | MT `לוּלֵא` carries Codex L *puncta extraordinaria* and dramatic aposiopesis; Swete LXX omits `לוּלֵא` to yield a direct confession. |
| PSA 32:2 | Blessed is the one whose guilt Yahweh does not count against him | אַשְׁרֵי אָדָם לֹא יַחְשֹׁב יְהוָה לוֹ עָוֺן | Blessed is the man whose sin Yahweh does not count against him | Hebrew has `אָדָם` (H120, `person/mortal`), while LXX (`ἀνήρ`) and Rom 4:8 echo gendered `man` / `person` (`ROM 4:8` ODV uses `Blessed is the person`). |
| PSA 36:2 | Deep in my heart an oracle speaks of the wicked’s rebellion | נְאֻם פֶּשַׁע לָרָשָׁע בְּקֶרֶב לִבִּי | Transgression speaks to the wicked deep in his heart | MT reads `לִבִּי` (`my heart`), whereas LXX/Peshitta/several MSS suggest `לִבּוֹ` (`his heart`). |
| PSA 38:1 | for the memorial offering | לְהַזְכִּיר | to bring to remembrance / for petition | Hiphil infinitive of `זָכַר` (H2142) evokes either the Levitical memorial portion (`Lev 2:2`) or liturgical invocation. |
| PSA 40:7 | ears you have dug open for me | אָזְנַיִם כָּרִיתָ לִּי | a body you have prepared for me | MT literally speaks of `ears dug open` (receptive obedience / servant’s pierced ear, `Exod 21:6`); Swete LXX `σῶμα δὲ κατηρτίσω μοι` is quoted in `HEB 10:5`. |

---

## Note-vs.-ODV Flags

None. The single `exegetical_note` across Psalms 21–40 explicitly referring to the dynamic/contemporary tier (`PSA 22:17`, noting that “the literary and contemporary renderings adopt” `they pierced my hands and my feet`) remains 100% consistent with the polished `ODV` text. All other notes on key anchors (`22:19`, `22:23`, `23:4`, `27:4`, `27:13`, `31:6`, `32:1–2`, `34:20–21`, `38:1`, `40:7`) align seamlessly with the polished `ODV` text.

*(Cross-testament alignment observation only — outside W05 scope: `HEB 2:12` ODV reads `brothers and sisters`, whereas `PSA 22:23` ODV now reads `my brothers` per Hebrew `לְאֶחָי` and Charter §4.2.)*
