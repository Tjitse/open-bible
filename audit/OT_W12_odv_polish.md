# OT Batch W12 — `ODV` (`dynamic`) Polish Audit: Proverbs 1–10

- **Scope:** `json/ot/PRO/ch_01.json` through `ch_10.json` (`10` chapters, `288` verses; `287` `is_poetry: true`, `1` prose superscription `1:1`)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PRO\ch_01.json`–`ch_10.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_10.json`:

| State | SHA-256 |
|---|---|
| **Before** | `06188947d74bc7e81ea028e0ff6837b72313dac40217d490e15e996e1e3a8076` |
| **After** | `06188947d74bc7e81ea028e0ff6837b72313dac40217d490e15e996e1e3a8076` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 33 | 516 | 582 | 466 | -9.7% | -19.9% | 9 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.14–3.40 | 0 / 0 |
| 2 | 22 | 317 | 355 | 281 | -11.4% | -20.8% | 6 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.50–3.00 | 0 / 0 |
| 3 | 35 | 542 | 586 | 458 | -15.5% | -21.8% | 13 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.20–2.60 | 0 / 0 |
| 4 | 27 | 442 | 462 | 366 | -17.2% | -20.8% | 14 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.12–3.20 | 0 / 0 |
| 5 | 23 | 355 | 390 | 306 | -13.8% | -21.5% | 6 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.43–2.60 | 0 / 0 |
| 6 | 35 | 552 | 614 | 476 | -13.8% | -22.5% | 13 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.20–2.67 | 0 / 0 |
| 7 | 27 | 411 | 458 | 358 | -12.9% | -21.8% | 9 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.57–2.50 | 0 / 0 |
| 8 | 36 | 543 | 615 | 465 | -14.4% | -24.4% | 11 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.00–2.60 | 0 / 0 |
| 9 | 18 | 259 | 316 | 239 | -7.7% | -24.4% | 6 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.50–2.38 | 0 / 0 |
| 10 | 32 | 496 | 528 | 416 | -16.1% | -21.2% | 0 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.12–2.67 | 0 / 0 |
| **TOT** | **288** | **4,433** | **4,906** | **3,831** | **-13.6%** | **-21.9%** | **87 → 0** | **20 → 0** | **0 → 0** | **0** | **0** | **1.00–3.40** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **PRO 1:7** (programmatic motto anchor — locked `beginning` [`רֵאשִׁית`] and `fools despise`, filler `very` trimmed):
  - **Before:** `The fear of Yahweh is the very foundation of knowledge,\nbut fools look down on wisdom and discipline.`
  - **After:** `The fear of Yahweh is the beginning of knowledge,\nbut fools despise wisdom and discipline.`

- **PRO 3:5–6** (critical anchor — trimmed to crisp, iconic aphoristic cadence):
  - **3:5 Before:** `Trust Yahweh with your whole heart,\nand stop staking everything on your own insight.`
  - **3:5 After:** `Trust Yahweh with all your heart,\nand do not lean on your own understanding.`
  - **3:6 Before:** `Seek to know him in everything you do,\nand he will clear the way straight before you.`
  - **3:6 After:** `Know him in all your ways,\nand he will make your paths straight.`

- **PRO 4:23** (critical anchor — sharp, memorable, preserves 3ms `from it` referring to heart):
  - **Before:** `Protect your heart above every other thing you keep safe,\nbecause every stream of life begins right inside it.`
  - **After:** `Guard your heart above all else,\nfor the springs of life flow from it.`

- **PRO 5:21** (stiff `For ` opener cleared; restores explicit `a man’s ways` [`דַּרְכֵי־אִישׁ`] and `weighs` [`מְפַלֵּס`] wordplay with `5:6`):
  - **Before:** `For every path people take lies open before Yahweh’s eyes,\nand he watches over every track they walk.`
  - **After:** `A man’s ways lie open before Yahweh’s eyes.\nHe weighs every track he walks.`

- **PRO 6:3** (3-line tricolon preserved, filler `relentlessly` removed):
  - **Before:** `then act at once, my son, to get yourself out of it,\nsince you have put yourself at your neighbor’s mercy:\ngo, swallow your pride, and plead relentlessly with your neighbor.`
  - **After:** `then act at once, my son, and free yourself,\nsince you are in your neighbor’s grip.\nGo, humble yourself, and plead with your neighbor.`

- **PRO 6:6** (restores glossary-locked `sluggard` [`עָצֵל`, H6102] and tightens to razor-sharp maxim):
  - **Before:** `Go take a look at the ant, you lazy person;\nwatch how she works and learn wisdom.`
  - **After:** `Go to the ant, you sluggard.\nStudy her ways and be wise.`

- **PRO 8:22** (Creation Hymn anchor — preserves existing `ODV` verb `brought me forth` for `קָנָנִי` H7069, consistent with `OAV` `[possessed/brought-forth]` and the `8:22` exegetical note; trims redundant `very` and `the oldest of`):
  - **Before:** `Yahweh brought me forth at the very beginning of his way,\nbefore the oldest of his works.`
  - **After:** `Yahweh brought me forth at the beginning of his way,\nbefore his works of old.`

- **PRO 8:30** (Creation Hymn climax — 3-line tricolon preserved, aligned cleanly with `OLV` `master craftsman` for `אָמוֹן`):
  - **Before:** `then I was at his side as a skilled artisan;\nI was his joy each passing day,\nalways laughing and rejoicing before him,`
  - **After:** `then I stood at his side as a master craftsman.\nDay by day I was his delight,\nrejoicing always in his presence,`

- **PRO 9:10** (inclusio anchor with `1:7` — filler `very`/`true` trimmed):
  - **Before:** `The fear of Yahweh is the very beginning of wisdom,\nand knowing the Holy One brings true understanding.`
  - **After:** `The fear of Yahweh is the beginning of wisdom,\nand knowing the Holy One is understanding.`

- **PRO 10:12** (tight antithetic couplet echoing `1 Pet 4:8`, redundant doublets trimmed):
  - **Before:** `Hatred sparks fighting and resentment,\nbut love quietly covers over every offense.`
  - **After:** `Hatred stirs up strife,\nbut love covers every offense.`

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)` (chs 1–10):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_wisdom.py PRO` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`Chapters: 31 | Verses: 915 | auditor_model: 31/31`, `H3068=87, H3069=0, H3050=0 | OAV YHWH=87, OLV Yahweh=87, ODV Yahweh=87`, `Poetry: 911 | Sheol: 9/9 | K/Q noted: 63/63 (69 pairs)`).
- **Divine Name Lock (`PRO 1–10`):** `src(H3068+H3069)=23`, `ODV Yahweh=23` (**0 deficits**).
- **`Sheol` (`H7585`) Lock (`PRO 1–10`):** `src=4`, `ODV=4` (`1:12`, `5:5`, `7:27`, `9:18`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,`):** `0` (all `15` baseline openers smoothed).
- **Max sentence length:** `21` words (`1:27`). Sentences `>=32w`: `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `sheer`, `totally`, `entirely`):** `0`.
- **Contractions:** `0` across all `288` verses (both prose superscription and all `287` `is_poetry: true` verses).
- **Poetry `\n` Parity (`287/287` poetic verses):** **100% exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **100% balanced** across all `10` chapters (`ch_01: “2/”2`, `ch_03: “1/”1`, `ch_04: “1/”1`, `ch_05: “1/”1`, `ch_07: “2/”2`, `ch_08: “1/”1`, `ch_09: “4/”4`; `0` imbalances).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.00–3.40`** (strictly inside bounds on every verse).
- **Charter §4.2 Gender Fidelity & Glossary Terms Restored/Preserved:** `my son` / `my sons` (`4:1`, `5:7`, `7:24`, `8:32`), `violent man` (`3:31`), `a man’s ways` (`5:21`), `wicked man` (`6:12`), `sluggard` (`6:6`, `6:9`, `10:26`), `scoffer`/`scoffers`, `fool`/`fools`, `simple`, `fear of Yahweh`, `Sheol`, `red coral` (`3:15`, `8:11`), `wisdom`/`discipline`/`understanding`/`discretion`/`prudence`.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PRO 1:17 | It is pointless to spread a net in plain sight of any bird. | כִּי־חִנָּם מְזֹרָה הָרָשֶׁת בְּעֵינֵי כָּל־בַּעַל כָּנָף | In vain is a net spread for birds that still dive for bait | `חִנָּם` (H2600) creates a pun with v. 11 (`for no reason`); context supports either birds avoiding a visible net (making ambushers blinder than birds) or foolish birds rushing into visible traps. |
| PRO 3:12 | as a father corrects a cherished son. | וּכְאָב אֶת־בֵּן יִרְצֶה | and he scourges every son whom he receives (LXX/Heb 12:6) | MT points `וכאב` as `וּכְאָב` (`and like a father`), whereas Old Greek read Piel `יְכַאֵב` (`causes pain/scourges`), reflected in Heb 12:6. |
| PRO 6:26 | A prostitute reduces a man to a loaf of bread, | בְעַד־אִשָּׁה זוֹנָה עַד־כִּכַּר לָחֶם | For a prostitute’s price is just a loaf of bread | `עַד` may mark either destitution (`reduced down to a loaf`) or cheap price (matching Swete LXX). |
| PRO 7:22 | like a captive chained for a fool’s punishment, | וּכְעֶכֶס אֶל־מוּסַר אֱוִיל | like a stag bounding into a trap | Preserves MT (`עֶכֶס` `fetter/anklet` as metonymy for a fettered captive), while Syriac/Targum suggest a consonantal transposition (`stag`). |
| PRO 8:22 | Yahweh brought me forth at the beginning of his way, | יְהוָה קָנָנִי רֵאשִׁית דַּרְכּוֹ | Yahweh possessed/acquired me ... (OLV/Aquila/Symmachus) / created me (LXX) | Preserves existing `ODV` verb `brought me forth` (aligned with `OAV` `[possessed/brought-forth]` and vv. 24–25 birth imagery); avoids Arian `created me` (`ἔκτισέν με`). `OLV` retains `possessed me`. |
| PRO 8:30 | then I stood at his side as a master craftsman. | וָאֶהְיֶה אֶצְלוֹ אָמוֹן | then I was beside him as a nursling / little child | Famous crux on `אָמוֹן` (H525): Akkadian `ummānu` supports `master craftsman` (LXX `ἁρμόζουσα`), while repointed passive participle `אָמוּן` fits the birth/play imagery of vv. 24–25, 30b–31. |
| PRO 10:6, 11 | but wicked mouths mask violence. | וּפִי רְשָׁעִים יְכַסֶּה חָמָס | but violence covers/overwhelms the mouth of the wicked | Hebrew omits an object marker, allowing either `mouth` or `violence` as subject; active parsing aligns well with speech focus in vv. 11 and 18. |

---

## Note-vs.-ODV Flags

None. No `exegetical_note` in Proverbs 1–10 explicitly quotes or cites `ODV` or `dynamic` wording. The `PRO 8:22` note transparently documents both lexical senses of `קָנָה` (H7069) — `acquire, get, possess` (as in `OLV`) and poetic-origin `procreate, bring forth` (as preserved in `ODV`, harmonizing with `חוֹלָלְתִּי` in vv. 24–25). All anchors and notes remain fully consistent with the polished `ODV` text.
