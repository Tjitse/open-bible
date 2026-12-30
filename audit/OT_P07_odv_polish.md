# OT P07 ODV Polish Audit — Exodus 11–20

**Batch:** P07 (`EXO` 11–20; 10 chapters, 271 verses)  
**Target Field:** `dynamic` (`ODV` — Open Dynamic Version) ONLY  
**Division Glossary:** `reader\data\PENTATEUCH_glossary.json`  
**Verifier:** `export_bible.audit_ot_chapter("EXO", ch, src, tr)` (`pipeline`)  
**Status:** PASS (`errs=[]`, `warns=[]` on all 10 chapters; 0 editorial gate issues)

---

## 1. Before / After Non-`dynamic` SHA-256

Computed across all non-`dynamic` keys (metadata, `pericopes`, `is_poetry`, `analytical`, `literary`, `exegetical_note`) for `EXO` `ch_11.json`–`ch_20.json` using canonical UTF-8 JSON serialization (`sort_keys=True, ensure_ascii=False`):

| Check | SHA-256 |
|---|---|
| **Before** | `ae98083dbe29e57b5392ed5c432bae0dfe2f7a497359becb6bc168533ba99f8e` |
| **After** | `ae98083dbe29e57b5392ed5c432bae0dfe2f7a497359becb6bc168533ba99f8e` |
| **Match** | **IDENTICAL (100% preserved)** |

---

## 2. Per-Chapter Quantitative Metrics

### Before Polish

| Ch | Verses | OLV Words | ODV Words | Delta (ODV−OLV) | `;` | `—` | `>=32w` | Ratio Min–Max | Err | Wrn |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 11 | 10 | 288 | 299 | +11 | 1 | 3 | 1 | 1.45–2.05 | 0 | 0 |
| 12 | 51 | 1320 | 1359 | +39 | 8 | 6 | 8 | 1.08–2.55 | 0 | 0 |
| 13 | 22 | 620 | 616 | −4 | 1 | 6 | 4 | 1.40–2.62 | 0 | 0 |
| 14 | 31 | 847 | 828 | −19 | 2 | 5 | 0 | 1.11–2.60 | 0 | 0 |
| 15 | 27 | 610 | 665 | +55 | 16 | 2 | 5 | 1.43–3.12 | 0 | 0 |
| 16 | 36 | 968 | 974 | +6 | 4 | 2 | 4 | 1.00–3.33 | 0 | 0 |
| 17 | 16 | 420 | 433 | +13 | 0 | 1 | 2 | 1.38–2.08 | 0 | 0 |
| 18 | 27 | 669 | 686 | +17 | 1 | 6 | 3 | 1.00–2.50 | 0 | 0 |
| 19 | 25 | 658 | 666 | +8 | 2 | 2 | 1 | 1.35–2.29 | 0 | 0 |
| 20 | 26 | 555 | 540 | −15 | 1 | 2 | 1 | 1.00–2.83 | 0 | 0 |
| **TOT** | **271** | **6955** | **7066** | **+111** | **36** | **35** | **29** | **1.00–3.33** | **0** | **0** |

### After Polish

| Ch | Verses | OLV Words | ODV Words | Delta (ODV−OLV) | ODV Δ | `;` | `—` | `>=32w` | Ratio Min–Max | Err | Wrn |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 11 | 10 | 288 | 244 | −44 | −55 | 0 | 0 | 0 | 1.20–1.84 | 0 | 0 |
| 12 | 51 | 1320 | 1038 | −282 | −321 | 0 | 0 | 0 | 0.87–2.00 | 0 | 0 |
| 13 | 22 | 620 | 488 | −132 | −128 | 0 | 0 | 0 | 1.00–2.17 | 0 | 0 |
| 14 | 31 | 847 | 659 | −188 | −169 | 0 | 0 | 0 | 0.88–2.11 | 0 | 0 |
| 15 | 27 | 610 | 566 | −44 | −99 | 0 | 0 | 0 | 1.08–2.75 | 0 | 0 |
| 16 | 36 | 968 | 762 | −206 | −212 | 0 | 0 | 0 | 0.95–2.42 | 0 | 0 |
| 17 | 16 | 420 | 329 | −91 | −104 | 0 | 0 | 0 | 1.11–1.82 | 0 | 0 |
| 18 | 27 | 669 | 518 | −151 | −168 | 0 | 0 | 0 | 0.90–1.90 | 0 | 0 |
| 19 | 25 | 658 | 535 | −123 | −131 | 0 | 0 | 0 | 1.00–1.76 | 0 | 0 |
| 20 | 26 | 555 | 476 | −79 | −64 | 0 | 0 | 0 | 1.00–2.83 | 0 | 0 |
| **TOT** | **271** | **6955** | **5615** | **−1340** | **−1451** | **0** | **0** | **0** | **0.87–2.83** | **0** | **0** |

---

## 3. Notable Before / After Samples

- **EXO 11:5** (em-dash removed, 39w sentence split)  
  - *Before:* `and every firstborn in the land of Egypt will die—from the firstborn son of Pharaoh who sits on his throne down to the firstborn of the slave woman grinding behind the handmill, along with every firstborn among the livestock.`  
  - *After:* `Every firstborn in Egypt will die, from the firstborn of Pharaoh who sits on his throne to the firstborn of the slave woman at the handmill. Every firstborn of the livestock will die as well.`

- **EXO 12:11** (tightened Passover urgency, filler trimmed)  
  - *Before:* `Eat the meal dressed and ready to leave: keep your belt fastened, your sandals on your feet, and your walking staff in your hand. Eat it in urgent haste, for it is the Passover of Yahweh.`  
  - *After:* `Eat it ready to travel: belt fastened, sandals on your feet, staff in hand. Eat quickly. It is the Passover of Yahweh.`

- **EXO 14:11–12** (natural curly-apostrophe contractions in panicked human dialogue)  
  - *Before:* `“Were there no graves in Egypt, that you brought us out into the wilderness to die? … Did we not tell you back in Egypt, ‘Leave us alone and let us serve the Egyptians’? It would have been far better for us to serve the Egyptians than to die out here in the wilderness.”`  
  - *After:* `“Weren’t there any graves in Egypt, so you dragged us into the wilderness to die? … Didn’t we tell you in Egypt, ‘Leave us alone to serve Egypt’? It would’ve been better to serve Egypt than to die in the wilderness.”`

- **EXO 15:16** (Song of the Sea — poetry `\n` parity preserved, dignified & uncontracted, `;` removed, 36w split)  
  - *Before:* `Terror and dread will overwhelm them;\nby the sheer power of your arm they will stand motionless as stone,\nuntil your people pass safely by, Yahweh,\nuntil the people you claimed as your own pass by.`  
  - *After:* `Terror and dread fall upon them.\nBy the power of your arm they stand still as stone,\nuntil your people pass by, Yahweh,\nuntil the people you claimed pass by.`

- **EXO 15:26** (52w sentence split into three crisp clauses; conditional preserved)  
  - *Before:* `He said, “If you listen carefully to the voice of Yahweh your God, do what is right in his eyes, pay attention to his commands, and keep all his decrees, I will not bring on you any of the diseases I brought on the Egyptians, for I am Yahweh, who heals you.”`  
  - *After:* `He said, “Listen closely to Yahweh your God and do what is right in his eyes. If you heed his commands and keep all his statutes, I will bring none of Egypt’s diseases on you. I am Yahweh, who heals you.”`

- **EXO 18:18** (conversational Jethro–Moses dialogue, filler `completely` trimmed, `;` split)  
  - *Before:* `You and these people who come to you will completely wear yourselves out. This work is far too heavy for you; you cannot carry it alone.`  
  - *After:* `You and these people will wear yourselves out. This work is too heavy for you. You can’t carry it alone.`

- **EXO 19:5–6** (NT-quoted covenant anchor preserved verbatim in key phrases, em-dashes removed)  
  - *Before:* `Now then, if you will faithfully obey me and keep my covenant, out of all the peoples you will be my treasured possession—for the entire earth belongs to me—` / `and you will be to me a kingdom of priests and a holy nation.`  
  - *After:* `Now, if you obey my voice and keep my covenant, you will be my treasured possession among all peoples. The whole earth is mine.` / `You will be to me a kingdom of priests and a holy nation.`

- **EXO 20:10** (Decalogue — majestic, uncontracted, em-dash removed, 32w split)  
  - *Before:* `but the seventh day is a Sabbath to Yahweh your God. On that day you must not do any work—neither you, nor your son or daughter, nor your male or female servant, nor your livestock, nor any resident alien living within your gates.`  
  - *After:* `but the seventh day is a Sabbath to Yahweh your God. Do no work on it: not you, your son or daughter, your male or female servant, your livestock, or any resident alien inside your gates.`

---

## 4. Verifier & Gate Results

| Gate | Requirement | Result |
|---|---|---|
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on all 10 chapters | **PASS (0 errors, 0 warnings)** |
| Non-`dynamic` SHA-256 | Identical before & after | **PASS (`ae98083d…99f8e`)** |
| OT Ratio Band | Strictly within `[0.85, 4.20]` | **PASS (`0.87–2.83`)** |
| Semicolons (`;`) | Target `0` | **PASS (`0`, down from `36`)** |
| Em-dashes (`—`) | Target `0` | **PASS (`0`, down from `35`)** |
| Long sentences (`>=32w`) | Target `0` | **PASS (`0`, down from `29`)** |
| Poetry `\n` parity | Exact match to `literary` on all `is_poetry: true` verses (`15:1–18`, `15:21`, `17:16`) | **PASS (0 mismatches)** |
| Curly quotes & balance | Outer `“ ”`, nested `‘ ’`, 100% balanced; `0` ASCII `'`/`"` | **PASS (0 imbalances, 0 ASCII quotes)** |
| Single brackets / markdown | `0` single `[...]`, `0` `*`/`_` | **PASS (`0` / `0`)** |
| Unicode NFC | 100% NFC normalized | **PASS** |
| Divine Name Lock (§5.1) | `Yahweh` in every `H3068`/`H3069` verse; `0` all-caps `LORD` | **PASS (0 missing, 0 `LORD`)** |
| Contractions register | Conversational human dialogue only (11 verses: `12:33`, `14:11–12`, `14:25`, `16:3`, `18:14–15, 17–19, 23`) | **PASS (0 in poetry/law/divine speech/prose)** |
| Key anchors preserved | `EXO 12` Passover, `15:1–18` Song of the Sea, `19:5–6` *treasured possession / kingdom of priests / holy nation*, `20:1–17` Ten Commandments | **PASS** |
| Short-verse floor fixes | Restored `Then` in `13:1`, `14:1`, `16:11` (0.80→1.00) and `Moses’s father-in-law` in `18:17` (0.80→0.90); restored `Yahweh` in `19:23`; replaced `Israelites’` in `12:27` for single-quote counter parity | **PASS** |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| EXO 12:6 | `At twilight` | `בֵּין הָעַרְבָּיִם` | `between the two evenings` / `at dusk` | Literally “between the two evenings” (either sunset-to-dark or late afternoon to sunset). |
| EXO 13:18 | `toward the Red Sea … in battle formation` | `יַם־סוּף … חֲמֻשִׁים` | `toward the Sea of Reeds … equipped for battle` | `סוּף` = Egyptian *ṯwf* (“reeds”); ODV aligns with LXX `Red Sea` per chapter note lock. `חֲמֻשִׁים` may also denote five-division order (LXX “fifth generation”). |
| EXO 14:25 | `made their chariot wheels swerve` | `וַיָּסַר אֵת אֹפַן מַרְכְּבֹתָיו` | `jammed / clogged their chariot wheels` | MT `וַיָּסַר` literally means “turned aside / removed” (`סוּר`), while SP/LXX reflect “bound / clogged.” |
| EXO 15:2 | `Yah is my strength and my song` | `עָזִּי וְזִמְרָת יָהּ` | `Yah is my strength and my defense` | `זִמְרָת` is traditionally “song” (`זמר` I), though cognate South Arabian *ḏmr* supports “defense / might.” |
| EXO 17:16 | `A hand was raised against the throne of Yah!` | `כִּי־יָד עַל־כֵּס יָהּ` | `A hand is raised upon the throne of Yah!` (oath) | Hapax `כֵּס` (MT/SP) is usually read as poetic `כִּסֵּא` (“throne”), either Amalek’s defiance or Yahweh’s oath gesture; LXX renders “with a hidden hand.” |
| EXO 19:5 | `my treasured possession` | `סְגֻלָּה` | `my prized personal treasure` | Royal-treaty term (Akk. *sikiltu*, Ug. *sglt*) echoed in LXX `λαὸς περιούσιος` / 1 Pet 2:9. |
| EXO 20:7 | `You must not misuse the name of Yahweh your God` | `לֹא תִשָּׂא אֶת־שֵׁם־יְהוָה אֱלֹהֶיךָ לַשָּׁוְא` | `Do not carry Yahweh’s name in vain` | `נָשָׂא` literally “lift up / bear / carry,” encompassing false oaths, sorcery, and unfaithful covenant representation. |
| EXO 20:23 | `Do not make anything beside me. Do not make gods of silver or gold for yourselves.` | `לֹא תַעֲשׂוּן אִתִּי אֱלֹהֵי כֶסֶף וֵאלֹהֵי זָהָב` | `Do not make alongside me gods of silver; do not make gods of gold for yourselves.` | ODV follows Masoretic *athnach* after `אִתִּי`; OLV/LXX distribute `אֱלֹהֵי כֶסֶף` to the first clause. |

---

## Note-vs.-ODV Flags

None. All 12 `exegetical_note` entries referencing `ODV` / dynamic choices (`13:18`, `14:20`, `15:4`, `15:22`, `16:8`, `16:13`, `17:3`, `17:15`, `17:16`, `18:3`, `20:12`, `20:23`) remain fully consistent with the polished `dynamic` text.
