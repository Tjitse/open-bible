# OT Batch W01 — `ODV` (`dynamic`) Polish Audit: Job 1–14

- **Scope:** `json/ot/JOB/ch_01.json` through `ch_14.json` (`14` chapters, `334` verses; `291` `is_poetry: true`, `43` prose)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY (`327` verses updated)
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\JOB\ch_01.json`–`ch_14.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_14.json`:

| State | SHA-256 |
|---|---|
| **Before** | `e02e69b2e9bc210a081546232423408ece59669fb04bd4dc2ba774e2af5094ba` |
| **After** | `e02e69b2e9bc210a081546232423408ece59669fb04bd4dc2ba774e2af5094ba` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 22 | 575 | 609 | 504 | -12.3% | -17.2% | 1 → 0 | 4 → 0 | 2 → 0 | 0 | 0 | 1.11–1.86 | 0 / 0 |
| 2 | 13 | 356 | 363 | 308 | -13.5% | -15.2% | 0 → 0 | 4 → 0 | 1 → 0 | 0 | 0 | 1.23–1.78 | 0 / 0 |
| 3 | 26 | 397 | 463 | 350 | -11.8% | -24.4% | 4 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.00–3.00 | 0 / 0 |
| 4 | 21 | 312 | 371 | 262 | -16.0% | -29.4% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.25–2.17 | 0 / 0 |
| 5 | 27 | 412 | 501 | 332 | -19.4% | -33.7% | 4 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.12–2.50 | 0 / 0 |
| 6 | 30 | 474 | 551 | 371 | -21.7% | -32.7% | 9 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.00–2.67 | 0 / 0 |
| 7 | 21 | 365 | 435 | 297 | -18.6% | -31.7% | 6 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.12–2.50 | 0 / 0 |
| 8 | 22 | 325 | 369 | 258 | -20.6% | -30.1% | 4 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.12–2.33 | 0 / 0 |
| 9 | 35 | 538 | 639 | 430 | -20.1% | -32.7% | 11 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.00–2.40 | 0 / 0 |
| 10 | 22 | 365 | 443 | 296 | -18.9% | -33.2% | 6 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.42–2.40 | 0 / 0 |
| 11 | 20 | 296 | 359 | 236 | -20.3% | -34.3% | 5 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.22–2.17 | 0 / 0 |
| 12 | 25 | 368 | 461 | 302 | -17.9% | -34.5% | 10 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.00–2.33 | 0 / 0 |
| 13 | 28 | 417 | 510 | 347 | -16.8% | -32.0% | 9 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.33–2.20 | 0 / 0 |
| 14 | 22 | 371 | 466 | 301 | -18.9% | -35.4% | 7 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.30–2.50 | 0 / 0 |
| **TOT** | **334** | **5,571** | **6,540** | **4,594** | **-17.5%** | **-29.8%** | **81 → 0** | **26 → 0** | **3 → 0** | **0** | **0** | **1.00–3.00** | **0 / 0** |

*(Baseline `ODV` was `+17.4%` bloatier than `OLV`.)*

---

## 3. Notable Before / After Samples

- **JOB 1:8** (em-dash cleared, bloated phrasing tightened, `blameless` and `the Accuser` locked):
  - **Before:** Then Yahweh asked the Accuser, “Have you taken note of my servant Job? There is no one else like him on earth—a man of complete integrity and uprightness, who reveres God and stays far away from evil.”
  - **After:** Yahweh asked the Accuser, “Have you considered my servant Job? No one on earth is like him: a blameless and upright man who fears God and shuns evil.”

- **JOB 2:3** (em-dash cleared, `without cause` restored for `חִנָּם` echo with 1:9 and 9:17, `integrity` locked):
  - **Before:** Then Yahweh asked the Accuser, “Have you taken note of my servant Job? There is no one else like him on earth—a man of complete integrity and uprightness, who reveres God and stays far away from evil. Even now he clings to his integrity, though you provoked me against him to ruin him for no reason.”
  - **After:** Yahweh asked the Accuser, “Have you considered my servant Job? No one on earth is like him: a blameless and upright man who fears God and shuns evil. He still clings to his integrity, though you provoked me against him to ruin him without cause.”

- **JOB 2:10** (natural conversational human dialogue contraction inside `“ ”`, prose padding trimmed):
  - **Before:** He replied to her, “You are talking like a foolish woman! Should we accept good from God and refuse to accept calamity?” Through all of this, Job did not sin with his lips.
  - **After:** He replied, “You’re talking like a foolish woman! Should we accept good from God and not calamity?” Through all this, Job did not sin with his lips.

- **JOB 3:26** (poetry `\n` preserved, em-dash and filler `relentless` cut):
  - **Before:** I have no peace, I have no quiet,\nI have no rest—only relentless turmoil!
  - **After:** I have no ease, no quiet,\nno rest, only turmoil!

- **JOB 5:13** (Charter §4.3 **exact NT quotation match** with `1CO 3:19` `ODV`!):
  - **Before:** He traps the clever in their own schemes,\nand brings the plots of the devious to a sudden end.
  - **After:** He catches the wise in their own craftiness,\nand ends the schemes of the devious.

- **JOB 9:17** (`שׁוּף` H7779 aligned to glossary `crushes`, echoing Gen 3:15; `without cause` preserved):
  - **Before:** for he batters me with a violent storm\nand piles wound upon wound on me without cause.
  - **After:** for he crushes me in a storm\nand multiplies my wounds without cause.

- **JOB 11:6** (tricolon bloat trimmed sharply while retaining `twofold` and Zophar’s sting):
  - **Before:** and reveal to you the hidden depths of wisdom,\nfor true wisdom has far more sides than you can grasp!\nRealize this: God is punishing you far less than your guilt deserves.
  - **After:** to unveil wisdom’s secrets,\nfor sound wisdom is twofold!\nKnow that God overlooks part of your guilt.

- **JOB 13:15** (Qere reading preserved, semicolon removed, crisp courtroom force):
  - **Before:** Even if he kills me, I will still place my hope in him;\nyet I will defend my conduct right to his face.
  - **After:** Though he kill me, I will hope in him.\nYet I will argue my ways to his face.

- **JOB 14:14** (Charter §4.2 gendered `גֶּבֶר` restored as `a man`, filler trimmed):
  - **Before:** If a person dies, can he ever live again?\nIf so, I would gladly wait through every day of my hard service\nuntil my moment of release arrived.
  - **After:** If a man dies, can he live again?\nEvery day of hard service I would wait,\nuntil my relief arrived.

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JOB", ch, src, tr)` (chs 1–14):** **PASS — `0` errors, `0` warnings** on every chapter.
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`0` deficits across all 334 verses; includes double-occurrence `1:7`, `1:12`, `2:1`, `2:2` and triple-occurrence `1:21`, plus poetic `12:9`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Semicolons (`;`):** `81 → 0`.
- **Em-dashes (`—`):** `26 → 0`.
- **Long sentences (`>=32` words):** `3 → 0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`):** `0`.
- **Contractions:** `1` (`JOB 2:10` `You’re`, strictly inside conversational human prose dialogue `dq_depth == 1`); **`0`** in all `291` `is_poetry: true` verses, **`0`** in unquoted narrative prose, prayers, or divine speeches.
- **Poetry `\n` Parity:** **`291 / 291` exact match** (`0` mismatches).
- **OT Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **PASS — `0` imbalances**.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.00–3.00`** (min `1.00` at `JOB 3:2` [`3/3`], max `3.00` at `JOB 3:21` [`15/5`]).
- **Glossary & Cross-Testament Anchors Verified:** `the Accuser` (`1:6–2:7`), `for nothing` (`1:9`), `without cause` (`2:3`, `9:17`), `integrity` (`2:3`, `2:9`), `blameless` (`1:1, 8; 2:3; 8:20; 9:20–22; 12:4`), `Leviathan` (`3:8`), `He catches the wise in their own craftiness` (`5:13` ↔ `1CO 3:19`), `Sheol` (`7:9; 11:8; 14:13`), `Rahab` (`9:13`), `crushes` (`9:17`), `hope in him` (`13:15` Qere), `a man` (`14:10`, `14:14` `גֶּבֶר`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| JOB 1:5 | cursed God | בֵּרֲכוּ אֱלֹהִים | blessed God (euphemistic) | Antiphrastic Piel `בָּרַךְ` (H1288) avoids pairing “curse” directly with God; recurs in `1:11`, `2:5`, `2:9`. |
| JOB 1:6 | the Accuser | הַשָּׂטָן | the Adversary / the Satan | Definite article marks a heavenly-council office rather than anarthrous proper name `Satan` (1 Chr 21:1); LXX `ὁ διάβολος`. |
| JOB 6:14 | A friend owes loyal kindness to the despairing | לַמָּס מֵרֵעֵהוּ חָסֶד | One who withholds kindness from a friend | Ancient versions (Vulg./Syr./Tg.) divide consonants as `לְמָאֵס`, making the cold friend the subject of “forsakes.” |
| JOB 6:21 | just like them | לוֹ (Qere) / לא (Ketiv) | nothing [to me] / just like it | Ketiv `לא` reads “nothing”; Qere `לוֹ` refers singularly to the deceitful wadi of vv. 15–20 (`them` tracks pluralized English `streams`). |
| JOB 9:35 | for within myself, I am not like that | כִּי לֹא־כֵן אָנֹכִי עִמָּדִי | for I am not afraid of him / I do not stand guilty | Compressed Hebrew idiom literally “not so am I with myself”; `within myself, I am not like that` keeps the tension intact. |
| JOB 12:5 | The comfortable scorn calamity | לַפִּיד בּוּז לְעַשְׁתּוּת שַׁאֲנָן | A torch despised by the complacent | Ambiguous segmentation of `לַפִּיד` (`לְ` + `פִּיד` “for calamity” vs. `לַפִּיד` “torch”). |
| JOB 13:15 | Though he kill me, I will hope in him | לא (Ketiv) / לוֹ (Qere) | He will kill me; I have no hope | Celebrated Ketiv/Qere crux; ODV follows Qere (`לוֹ`, “in him”) per `OLV` and chapter apparatus. |
| JOB 14:14 | If a man dies, can he live again? | אִם־יָמוּת גֶּבֶר הֲיִחְיֶה | If a man dies, he will live! | Interrogative `הֲ` makes MT a wistful question; Swete LXX drops it into an explicit resurrection affirmation. |

---

## Note-vs.-ODV Flags

None. Spot checks across all `334` `exegetical_note` entries confirmed zero `ODV`/`dynamic`-labeled contradictions; locked lexical items and Ketiv/Qere choices (`1:6` `the Accuser`, `1:9`/`2:3`/`9:17` `for nothing`/`without cause`, `2:3`/`2:9` `integrity`, `3:8` `Leviathan`, `5:13` `wise`/`craftiness`, `9:13` `Rahab`, `9:17` `crushes`, `13:15` Qere `hope in him`, `14:10`/`14:14` `a man`) remain aligned. Minor stylistic note for future note-sync pass: `JOB 6:21` `ODV` uses plural `like them` (tracking English `seasonal streams`), while the `exegetical_note` translates Qere `לוֹ` singularly as `to it / like it`.
