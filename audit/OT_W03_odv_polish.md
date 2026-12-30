# OT Batch W03 — `ODV` (`dynamic`) Polish Audit: Job 29–42

- **Scope:** `json/ot/JOB/ch_29.json` through `ch_42.json` (`14` chapters, `407` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\JOB\ch_29.json`–`ch_42.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_29.json`–`ch_42.json`:

| State | SHA-256 |
|---|---|
| **Before** | `b2624c29417a0fdec50049ca78ef2984bd35a8094fdd804116257d6ef6a52ec5` |
| **After** | `b2624c29417a0fdec50049ca78ef2984bd35a8094fdd804116257d6ef6a52ec5` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 29 | 25 | 398 | 421 | 329 | -17.3% | -21.9% | 7 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.40–2.60 | 0 / 0 |
| 30 | 31 | 517 | 605 | 412 | -20.3% | -31.9% | 11 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.00–2.60 | 0 / 0 |
| 31 | 40 | 716 | 796 | 554 | -22.6% | -30.4% | 5 → 0 | 7 → 0 | 0 → 0 | 0 | 0 | 1.38–2.71 | 0 / 0 |
| 32 | 22 | 392 | 414 | 319 | -18.6% | -22.9% | 10 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.11–2.33 | 0 / 0 |
| 33 | 33 | 533 | 595 | 445 | -16.5% | -25.2% | 9 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.33–2.67 | 0 / 0 |
| 34 | 37 | 599 | 636 | 473 | -21.0% | -25.6% | 12 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.00–2.43 | 0 / 0 |
| 35 | 16 | 254 | 266 | 207 | -18.5% | -22.2% | 3 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.00–2.33 | 0 / 0 |
| 36 | 33 | 503 | 539 | 403 | -19.9% | -25.2% | 9 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.00–2.20 | 0 / 0 |
| 37 | 24 | 394 | 421 | 312 | -20.8% | -25.9% | 7 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.30–2.33 | 0 / 0 |
| 38 | 41 | 627 | 675 | 522 | -16.7% | -22.7% | 2 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.11–2.57 | 0 / 0 |
| 39 | 30 | 481 | 526 | 391 | -18.7% | -25.7% | 4 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.25–2.60 | 0 / 0 |
| 40 | 32 | 473 | 486 | 401 | -15.2% | -17.5% | 7 → 0 | 5 → 0 | 0 → 0 | 0 | 0 | 1.00–3.00 | 0 / 0 |
| 41 | 26 | 371 | 418 | 313 | -15.6% | -25.1% | 7 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.20–2.40 | 0 / 0 |
| 42 | 17 | 390 | 399 | 340 | -12.8% | -14.8% | 1 → 0 | 4 → 0 | 3 → 0 | 0 | 0 | 1.07–2.67 | 0 / 0 |
| **TOT** | **407** | **6,648** | **7,197** | **5,421** | **-18.5%** | **-24.7%** | **94 → 0** | **31 → 0** | **4 → 0** | **0** | **0** | **1.00–3.00** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **JOB 30:19** (echoing Gen 18:27 and anticipating Job 42:6; filler `straight` and `reduced to` trimmed):
  - **Before:** “God has hurled me straight into the mud,\nand I am reduced to nothing but dust and ashes.”
  - **After:** “God hurled me into the mud.\nI am nothing but dust and ashes.”

- **JOB 31:35** (Job’s legal challenge — em-dash cleared, `the Almighty` preserved, crisp oath cadence):
  - **Before:** “Oh, if only someone would truly hear my case!\nHere is my signature—now let the Almighty answer me!\nLet my accuser hand over his written indictment!”
  - **After:** “If only someone would hear me!\nHere is my mark. Let the Almighty answer!\nLet my accuser hand over his scroll!”

- **JOB 32:6** (Elihu’s entrance — `>=32w` poetic sentence split cleanly, semicolon cleared, `\n` parity kept):
  - **Before:** “So Elihu son of Barachel the Buzite spoke up:\nI am young in years, and you are seasoned elders;\nthat is why I held back, afraid to share what I know with you.”
  - **After:** “So Elihu son of Barachel the Buzite spoke:\nI am young, and you are elders.\nSo I held back, afraid to share what I know.”

- **JOB 33:23** (mediating angel hinge — tightened to match `מַלְאָךְ מֵלִיץ` and `יָשְׁרוֹ` while keeping 3-line structure):
  - **Before:** “Yet if an angel stands beside him as a mediator,\none chosen from a thousand,\nto show that person the right path,”
  - **After:** “Yet if a mediating angel stands for him,\none chosen from a thousand,\nto tell that person what is right,”

- **JOB 38:1** (opening of Yahweh’s first speech — aligned to `whirlwind` matching `40:6` and Masoretic Qere):
  - **Before:** “Then Yahweh answered Job out of the tempest and said:”
  - **After:** “Then Yahweh answered Job out of the whirlwind:”

- **JOB 38:7** (creation liturgy — trimmed padding while preserving `all the heavenly beings` consistency with `JOB 1:6` and `2:1` ODV):
  - **Before:** “as the stars of morning sang out in chorus\nand all the heavenly beings cried out in triumph?”
  - **After:** “while the morning stars sang together\nand all the heavenly beings shouted for joy?”

- **JOB 38:11** (royal decree to the sea — taut, majestic modern cadence; semicolon cleared):
  - **Before:** “and spoke the limit, “Reach only this line, nothing more;\nhere your towering breakers are forced to stop”?”
  - **After:** “saying, “Come this far, and no further.\nHere your proud waves must stop”?”

- **JOB 40:15** (Behemoth introduction — locked transliteration preserved, tightened):
  - **Before:** “Look closely at Behemoth, whom I shaped alongside you:\nhe grazes on grass like an ox.”
  - **After:** “Look at Behemoth, whom I made alongside you.\nHe eats grass like an ox.”

- **JOB 40:25** (Leviathan introduction — locked transliteration preserved, crisp action verbs):
  - **Before:** “Can you land Leviathan on a fishhook,\nor weigh down his tongue with a rope?”
  - **After:** “Can you haul Leviathan on a hook,\nor press his tongue down with a rope?”

- **JOB 41:25** (Leviathan climax — em-dash and `completely` filler cut):
  - **Before:** “Nothing on earth can compare to him—\na creature fashioned completely without fear.”
  - **After:** “On earth he has no equal,\na creature made without fear.”

- **JOB 42:6** (Job’s repentance — stark, dignified, faithful to `נָחַם` `relent`):
  - **Before:** “So I withdraw my words and relent\nhere in the dust and ashes.”
  - **After:** “So I withdraw my words and relent\nin dust and ashes.”

- **JOB 42:8** (Yahweh’s verdict — long em-dash sentence split cleanly with zero contractions in divine speech):
  - **Before:** “So now bring seven bulls and seven rams, go to my servant Job, and present a burnt offering for yourselves. My servant Job will pray for you, and I will accept his appeal instead of punishing your foolishness—because you failed to speak the truth about me the way my servant Job did.”
  - **After:** “So take seven bulls and seven rams, go to my servant Job, and offer a burnt sacrifice for yourselves. My servant Job will pray for you. I will accept his plea and not punish your folly. You failed to speak truthfully about me, as my servant Job did.”

- **JOB 42:12** (glossary restoration — restored locked `H1288` `blessed` omitted in the prior ODV draft):
  - **Before:** “Yahweh made the final chapter of Job’s life richer than the first: his flocks grew to fourteen thousand sheep, six thousand camels, a thousand pairs of oxen, and a thousand female donkeys.”
  - **After:** “Yahweh blessed Job’s later days more than his first. He came to own fourteen thousand sheep, six thousand camels, a thousand pairs of oxen, and a thousand female donkeys.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JOB", ch, src, tr)` (chs 29–42):** **PASS — `0` errors, `0` warnings** on all `14` chapters.
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`13/13` exact: `38:1`, `40:1`, `40:3`, `40:6`, `42:1`, `42:7 ×2`, `42:9 ×2`, `42:10 ×2`, `42:11`, `42:12`; `0` deficits).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`):** `0`.
- **Sentences `>= 32w`:** `0` (`0` sentences `>= 28w` across the entire batch).
- **Contractions:** `0` (`0` in all `382` `is_poetry: true` verses, `0` in divine speeches `38:1–42:8`, `0` in narrative prose `29:1; 32:1–5; 34:1; 35:1; 36:1; 42:9–17`; no conversational human prose dialogue occurs in Job 29–42).
- **Poetry `\n` Parity:** **`382/382` exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances across all chapters (including multi-verse speeches in `29:18–20`, `33:9–11`, `33:27–28`, `34:5–6`, `34:31–32`, `35:10–11`, `42:7–8`).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **Trailing Newlines:** All `14` JSON files end with a single LF newline (`json.dump(..., ensure_ascii=False, indent=2) + "\n"`).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.00–3.00`** across all `407` verses (short prose intros `40:1` and `42:1` kept at `1.20` ratio).
- **Wisdom Glossary Locks Verified:** `H1288` (`bless` in `31:20` and restored in `42:12`), `H7706` (`the Almighty`, all `11` occurrences), `H8538` (`integrity`, `31:6`), `H11` (`Abaddon`, `31:12`), `H7845` (`Pit`, `33:18, 22, 24, 28, 30`), `H2617` (`unfailing love`, `37:13`), `H8415` (`watery abyss` `38:16`, `deep` `38:30`, `41:24`), `H930` (`Behemoth`, `40:15`), `H3882` (`Leviathan`, `40:25`), `H5162` (`relent`, `42:6`), gendered idioms (`men`, `sons and his sons’ sons` in `42:16`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| JOB 31:1 | stare at a young woman | אֶתְבּוֹנֵן עַל־בְּתוּלָה | look intently at a virgin | `בְּתוּלָה` (H1330) denotes an unmarried young woman of marriageable age / virgin; `OLV` keeps `virgin`. |
| JOB 31:33 | hid my sin like Adam | כִּסִּיתִי כְאָדָם פְּשָׁעָי | hid my sin as mortals do | Anarthrous `כְאָדָם` permits either the proper name `Adam` (evoking Gen 3:8–12) or generic `humanity / mortals`. |
| JOB 33:23 | to tell that person what is right | לְהַגִּיד לְאָדָם יָשְׁרוֹ | to declare that person’s uprightness | `יָשְׁרוֹ` (`יֹשֶׁר` + 3ms suffix) can refer either to what is morally right for him or to his vindicated uprightness. |
| JOB 38:7 | all the heavenly beings | כָּל־בְּנֵי אֱלֹהִים | all the sons of God | Keeps internal `ODV` consistency with `JOB 1:6` and `2:1`; `OLV` renders `sons of God`. |
| JOB 38:32 | lead out Mazzaroth in season | הֲתֹצִיא מַזָּרוֹת בְּעִתּוֹ | bring out the constellations in their season | Hapax `מַזָּרוֹת` (H4216) is transliterated here to preserve lexical honesty alongside `OLV` and LXX `Μαζουρώθ`. |
| JOB 39:13 | her feathers are not the stork’s | אִם־אֶבְרָה חֲסִידָה וְנֹצָה | do her pinions carry a stork’s devotion? | Compressed irony linking `חֲסִידָה` (`stork`) with `חֶסֶד` (`loyal devotion`). |
| JOB 40:15 | Behemoth, whom I made alongside you | בְהֵמוֹת אֲשֶׁר־עָשִׂיתִי עִמָּךְ | the great beast I made with you | Locked transliteration per `WISDOM_glossary.json`; intensive plural of `בְּהֵמָה` evokes both hippopotamus and mythic colossus. |
| JOB 42:6 | withdraw my words and relent / in dust and ashes | אֶמְאַס וְנִחַמְתִּי עַל־עָפָר וָאֵפֶר | despise myself and repent in / be comforted concerning dust and ashes | Objectless `אֶמְאַס` (despise/retract vs. melt away) and Niphal `נִחַמְתִּי` (repent/relent vs. be comforted) admit multiple classic readings. |

---

## Note-vs.-ODV Flags

None. No `exegetical_note` in Job 29–42 explicitly cites or quotes `ODV`/`dynamic` wording that contradicts the polished text. All doctrinal/lexical notes referencing tier decisions (`40:6` Qere `from a whirlwind`, `40:15` `Behemoth`, `40:25` `Leviathan`, `41:4` Qere rhetorical question `Will I keep silent about his limbs?`) remain consistent with `ODV`.
