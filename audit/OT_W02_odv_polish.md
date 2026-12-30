# OT Batch W02 — `ODV` (`dynamic`) Polish Audit: Job 15–28

- **Scope:** `json/ot/JOB/ch_15.json` through `ch_28.json` (`14` chapters, `329` verses: `11` prose speaker intros + `318` poetic verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\JOB\ch_15.json`–`ch_28.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_15.json`–`ch_28.json`:

| State | SHA-256 |
|---|---|
| **Before** | `875c9afc75f2252d48ebf1cc111e51d39de42855c1da7198a58cb6a44e341410` |
| **After** | `875c9afc75f2252d48ebf1cc111e51d39de42855c1da7198a58cb6a44e341410` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 15 | 35 | 547 | 624 | 455 | -16.8% | -27.1% | 8 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.25–2.50 | 0 / 0 |
| 16 | 22 | 370 | 440 | 312 | -15.7% | -29.1% | 11 → 0 | 0 → 0 | 2 → 0 | 0 | 0 | 1.00–2.50 | 0 / 0 |
| 17 | 16 | 252 | 314 | 222 | -11.9% | -29.3% | 1 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.50–2.67 | 0 / 0 |
| 18 | 21 | 325 | 371 | 259 | -20.3% | -30.2% | 4 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.25–2.40 | 0 / 0 |
| 19 | 29 | 468 | 533 | 381 | -18.6% | -28.5% | 7 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.00–2.50 | 0 / 0 |
| 20 | 29 | 485 | 540 | 383 | -21.0% | -29.1% | 6 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.25–2.50 | 0 / 0 |
| 21 | 34 | 552 | 607 | 437 | -20.8% | -28.0% | 3 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.00–2.60 | 0 / 0 |
| 22 | 30 | 446 | 488 | 365 | -18.2% | -25.2% | 3 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.25–2.60 | 0 / 0 |
| 23 | 17 | 254 | 293 | 217 | -14.6% | -25.9% | 7 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.00–2.33 | 0 / 0 |
| 24 | 25 | 442 | 536 | 362 | -18.1% | -32.5% | 11 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.29–2.22 | 0 / 0 |
| 25 | 6 | 73 | 93 | 71 | -2.7% | -23.7% | 1 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.25–2.00 | 0 / 0 |
| 26 | 14 | 198 | 228 | 171 | -13.6% | -25.0% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.00–2.20 | 0 / 0 |
| 27 | 23 | 340 | 391 | 285 | -16.2% | -27.1% | 7 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.00–2.60 | 0 / 0 |
| 28 | 28 | 399 | 487 | 354 | -11.3% | -27.3% | 6 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.29–2.33 | 0 / 0 |
| **TOT** | **329** | **5,151** | **5,945** | **4,274** | **-17.0%** | **-28.1%** | **77 → 0** | **16 → 0** | **3 → 0** | **0** | **0** | **1.00–2.67** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **JOB 15:16** (restored explicit `אִישׁ` `a man` per Charter §4.2, trimmed filler):
  - **Before:** `how much less a loathsome and corrupted human being,\nsomeone who gulps down wrongdoing like water!`
  - **After:** `How much less a loathsome, corrupt man,\nwho gulps down wrongdoing like water!`

- **JOB 16:4** (36w poetic quatrain split cleanly, 3 `\n` preserved verbatim, bloat cut):
  - **Before:** `I could talk just the way you do,\nif you were standing in my place instead of me;\nI could pile up long speeches against you\nand shake my head at you in smug pity.`
  - **After:** `I could talk just like you,\nif your life stood in place of mine.\nI could stack up words against you\nand wag my head in smug pity.`

- **JOB 19:25–27** (Redeemer summit — stiff `For` opener replaced with MT `Yet`, em-dash cleared, exact theological weight preserved):
  - **Before:**
    - `19:25`: `For I myself know that my Redeemer lives,\nand in the end he will take his stand over the dust.`
    - `19:26`: `Even after my skin has been wasted away like this,\nyet in my own flesh I will see God,`
    - `19:27`: `whom I myself will see standing on my side,\nwhom my own eyes will see, and not another—\nhow my inmost being aches with longing inside me!`
  - **After:**
    - `19:25`: `Yet I know my Redeemer lives,\nand at the last he will stand on the dust.`
    - `19:26`: `Even after my skin is stripped away,\nin my own flesh I will see God,`
    - `19:27`: `whom I myself will see on my side.\nMy own eyes will see him, not a stranger.\nMy inmost being aches inside me!`

- **JOB 21:19** (trimmed filler `actually`, restored explicit gendered `man` / dignified `children`):
  - **Before:** `You argue, “God stores up a father’s punishment for his children.”\nNo—let God pay back the sinner himself, so he actually knows it!`
  - **After:** `You say, “God stores guilt for his children.”\nLet God repay the man himself so he knows it!`

- **JOB 24:12** (tricolon tightened, `מְתִים` `men` preserved, exact 2 `\n` parity):
  - **Before:** `From inside the city people groan in anguish,\nand the wounded cry out for rescue,\nyet God charges no one with wrongdoing.`
  - **After:** `From the city men groan.\nThe wounded cry out for help,\nyet God charges no one with wrong.`

- **JOB 26:12–14** (cosmic hymn — Qere plural `mighty deeds` retained, `Rahab` locked, `;` cleared):
  - **Before:**
    - `26:12`: `By his sheer power he quelled the raging sea;\nby his keen insight he struck down Rahab.`
    - `26:14`: `All this is merely the outer edge of his ways,\nand the merest whisper is all we ever hear of him!\nWho could possibly fathom the full thunder of his mighty deeds?`
  - **After:**
    - `26:12`: `By his might he calmed the sea.\nBy his insight he crushed Rahab.`
    - `26:14`: `These are just the edges of his ways.\nWe hear only a faint whisper of him!\nWho can fathom the thunder of his mighty deeds?`

- **JOB 28:28** (Wisdom Hymn climax — em-dash removed, `the fear of the Lord` for sole `אֲדֹנָי` H136 in Job preserved):
  - **Before:** `And to humanity he declared,\n“Truly, the fear of the Lord—that is wisdom,\nand turning away from evil is understanding.”`
  - **After:** `Then he told humanity,\n“Look: the fear of the Lord is wisdom,\nand turning away from evil is understanding.”`

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JOB", ch, src, tr)` (chs 15–28):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_wisdom.py JOB` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`42` chapters, `1,070` verses, `auditor_model: 42/42`, `H3068=32, H3069=0, H3050=0 | OAV YHWH=32, OLV Yahweh=32, ODV Yahweh=32`, `Poetry: 991`, `Sheol: 8/8`, `K/Q noted: 49/49 (53 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`0` occurrences of `H3068`/`H3069` in Job 15–28; `0` deficits; `אֲדֹנָי` H136 in `28:28` preserved as `Lord`; `25:2` avoids injecting an extraneous divine name not in MT, keeping `to him` per `25:1` overview note).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `sheer`, `unimaginably`):** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,`, `Now it came to pass`, `And it happened that`):** `0`.
- **Contractions:** `0` (all poetry + dignified prose speech intros).
- **Poetry `\n` Parity (`318` poetic verses):** **318/318 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances (`0` nested single quotes present).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **UTF-8 Formatting (`indent=2`, trailing newline):** Verified on all `14` files.
- **OT Ratio Band `[0.85, 4.20]`:** **`1.00–2.67`** (strictly inside bounds on every verse).
- **Glossary & Charter §4.2 locks preserved:** `Sheol` (`17:13, 16; 21:13; 24:19; 26:6`), `the Pit` (`17:14`), `Abaddon` (`26:6; 28:22`), `Rahab` (`26:12`), `the Almighty` (`שַׁדַּי`), `Redeemer` (`19:25`), `the fear of the Lord` (`28:28`), explicit gendered terms (`15:2 wise man`, `15:10 father`, `15:16 man`, `16:11 wicked men`, `16:21 a man’s case`, `19:13 brothers`, `19:17 mother’s sons`, `21:19 the man himself`, `22:2 a man`, `22:6 brothers`, `22:8 powerful man`, `22:15 wicked men`, `24:12 men`, `27:13 wicked man’s`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| JOB 16:20 | My friends scoff at me | מְלִיצַי רֵעָי | My intercessor is my friend | Follows exact MT plural morphology (`scorners`); `מֵלִיץ` also means `mediator/spokesman` (cf. 33:23), yielding an advocate reading linked to 16:19. |
| JOB 19:26 | in my own flesh I will see God | וּמִבְּשָׂרִי אֶחֱזֶה אֱלוֹהַּ | apart from my flesh I will see God | Ambiguous preposition `מִן`: locative `from/in my flesh` (Vulgate *in carne mea*) vs. privative `without/apart from my flesh`. |
| JOB 19:27 | not a stranger | וְלֹא־זָר | and not another / not as an enemy | `זָר` can operate either as subject (`no stranger in my place`) or predicate (`not estranged/hostile`). |
| JOB 23:2 | Even today my complaint is bitter | גַּם־הַיּוֹם מְרִי שִׂחִי | Even today my complaint is defiant | `מְרִי` (H4805) primarily means `rebellion/defiance` while resonating phonetically with `מָרַר` (`bitter`). |
| JOB 24:12 | From the city men groan | מֵעִיר מְתִים יִנְאָקוּ | From the city the dying groan | MT points `מְתִים` (`men`, H4962); revocalizing as `מֵתִים` (`the dying`, supported by Syriac) sharpens the parallel with `the wounded`. |
| JOB 26:12 | By his might he calmed the sea | בְּכֹחוֹ רָגַע הַיָּם | By his might he stirred up the sea | Contranymic root `רָגַע`: `still/calm` (H7280, matching LXX `κατέπαυσεν`) vs. `disturb/split` (cf. Isa 51:15). |
| JOB 27:19 | He lies down rich, yet goes unburied | עָשִׁיר יִשְׁכַּב וְלֹא יֵאָסֵף | Rich he lies down, never to do so again | MT Niphal `יֵאָסֵף` (`be gathered [to burial]`) vs. LXX-reflected Hiphil `יֹסִיף` (`do again`). |

---

## Note-vs.-ODV Flags

None. Zero `exegetical_note` entries in Job 15–28 explicitly quote or describe `ODV` wording, and all `12` Masoretic Ketiv/Qere note decisions (`15:15, 22, 31`; `16:16`; `19:29`; `20:11`; `21:13, 20`; `24:6`; `26:12, 14` including plural `mighty deeds`; `27:15`) align with the polished `ODV` text.
