# OT ODV Polish Audit Report — Batch H05 (Ruth 1–4 + 1 Samuel 1–8)

**Scope:** `dynamic` (`ODV`) field ONLY across 12 chapters / 264 verses (`RUT 1–4`, `1SA 1–8`)  
**Division Glossary:** `reader\data\HISTORICAL_glossary.json`  
**Source Hebrew:** `data\ot\{RUT,1SA}\ch_*.json`  
**Translations Updated:** `json/ot/{RUT,1SA}\ch_*.json`  
**Formatting:** UTF-8, `json.dump(..., ensure_ascii=False, indent=2)` + trailing newline, 100% Unicode NFC

---

## 1. Before / After Non-`dynamic` SHA-256

Computed across all non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and all chapter/verse metadata) serialized with `sort_keys=True, ensure_ascii=False`:

- **Before Batch SHA-256:** `b218d531c79bbb3c5688fc1348ee2eb2388c8372f88bc549af9f13fd8974692f`
- **After  Batch SHA-256:** `b218d531c79bbb3c5688fc1348ee2eb2388c8372f88bc549af9f13fd8974692f`
- **Result:** **IDENTICAL (12 / 12 chapters verified unchanged)**

---

## 2. Per-Chapter Quantitative Metrics Table

| Chapter | Verses | OLV Words | ODV Before | ODV After | Δ vs. OLV | Δ vs. Before | Ratio Min–Max | `;` | `—` | `≥32w` | `shall` | Contr.* | `Yahweh` Low | Poetry `\n` Err | Audit Err / Warn |
|---|---:|---:|---:|---:|---:|---:|:---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| RUT 01 | 22 | 630 | 634 | 510 | -120 | -124 | 1.25–1.90 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| RUT 02 | 23 | 718 | 724 | 587 | -131 | -137 | 0.90–2.09 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| RUT 03 | 18 | 495 | 509 | 433 | -62 | -76 | 1.14–2.29 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| RUT 04 | 22 | 621 | 649 | 528 | -93 | -121 | 1.19–2.14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| 1SA 01 | 28 | 708 | 708 | 606 | -102 | -102 | 0.93–1.82 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| 1SA 02 | 36 | 985 | 1065 | 856 | -129 | -209 | 1.00–2.33 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| 1SA 03 | 21 | 495 | 516 | 435 | -60 | -81 | 1.08–2.00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| 1SA 04 | 22 | 616 | 652 | 511 | -105 | -141 | 1.07–1.75 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| 1SA 05 | 12 | 405 | 373 | 291 | -114 | -82 | 1.18–1.70 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| 1SA 06 | 21 | 707 | 709 | 528 | -179 | -181 | 1.05–1.92 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| 1SA 07 | 17 | 463 | 486 | 364 | -99 | -122 | 1.00–1.47 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| 1SA 08 | 22 | 487 | 506 | 417 | -70 | -89 | 1.18–2.83 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| **TOTAL** | **264** | **7330** | **7531** | **6066** | **-1264** | **-1465** | **0.90–2.83** | **0** | **0** | **0** | **0** | **0** | **0** | **0** | **0 / 0** |

**Baseline vs. After Delta (Batch Totals):**
- `;`: `23` → **`0`**
- `—`: `28` → **`0`**
- `≥32w` sentences: `22` → **`0`**
- `shall`: `0` → **`0`**
- Contractions (`*` outside `“ ... ”` dialogue / in `is_poetry: true`): `0` → **`0`** (0 contractions anywhere in H05, maintaining dignified tone)
- `ODV` word count: `7,531` → **`6,066`** (`-1,465` vs. before; **`-1,264` crisper than `OLV` 7,330**)

---

## 3. Notable Before / After Samples

- **RUT 1:16–17** (iconic pledge; removed semicolon and bloated phrasing while preserving cadence):
  - *Before:* `Ruth replied, “Please do not insist that I abandon you or turn back from staying at your side. Wherever your journey leads, I will travel beside you; wherever you spend the night, there I will stay. Your people are now my own people, and your God is my own God.` / `Wherever you meet death, there I will die as well, and in that same ground I will be buried. May Yahweh call me to severe account if anything other than death ever parts me from you.”`
  - *After:* `Ruth replied, “Do not urge me to leave you or turn back from following you. Where you go, I will go. Where you stay, I will stay. Your people will be my people, and your God my God.` / `Where you die, I will die, and there I will be buried. May Yahweh punish me if anything except death parts me from you.”`

- **RUT 2:17** (removed inline gloss `—about thirty pounds`, already explained in `exegetical_note`):
  - *Before:* `So Ruth gleaned in the field until evening. When she beat out the grain she had gathered, it came to nearly an ephah of barley—about thirty pounds.`
  - *After:* `Ruth gleaned in the field until evening. When she beat out what she had gathered, it came to nearly an ephah of barley.`

- **1SA 1:11** (split 51-word sentence; preserved threefold `your servant` and `Yahweh of Hosts`):
  - *Before:* `She made a solemn vow, saying, “Yahweh of Hosts, if you will truly look on the misery of your servant, remember me instead of forgetting me, and give your servant a son, then I will dedicate him to Yahweh for his entire life, and a razor will never touch his head.”`
  - *After:* `She made a vow: “Yahweh of Hosts, if you look on your servant’s misery, remember me and do not forget your servant, and give your servant a son. Then I will dedicate him to Yahweh for life, and no razor will ever touch his head.”`

- **1SA 2:1–10** (Hannah’s Song; exact poetry `\n` parity `[5, 3, 4, 2, 4, 2, 2, 6, 3, 5]`, zero `;`, dignified & uncontracted, `Sheol` locked in v. 6, `anointed one` in v. 10):
  - *Before (2:6):* `Yahweh brings death and gives life;\nhe brings down to Sheol and lifts back up.`
  - *After (2:6):* `Yahweh brings death and gives life.\nHe brings down to Sheol and raises up.`

- **1SA 3:9** (removed em-dash in iconic call response):
  - *Before:* `So Eli told Samuel, “Go back and lie down. If he calls you again, say, ‘Speak, Yahweh—your servant is listening.’” Samuel went back and lay down in his place.`
  - *After:* `So Eli told Samuel, “Go back and lie down. If he calls again, say, ‘Speak, Yahweh, your servant is listening.’” Samuel went back and lay down in his place.`

- **1SA 7:12** (removed inline gloss `—Stone of Help—`, already unpacked in `exegetical_note`):
  - *Before:* `Then Samuel took a stone and erected it as a memorial between Mizpah and Shen. He named it Ebenezer—Stone of Help—declaring, “All the way to this very point, Yahweh has come to our aid!”`
  - *After:* `Samuel set up a stone between Mizpah and Shen and named it Ebenezer. He said, “Up to this point Yahweh has helped us.”`

- **1SA 8:11** (split 37-word sentence and trimmed redundancy):
  - *Before:* `He said, “This is how the king who reigns over you will treat you: he will draft your sons and assign them to his chariots and his cavalry, and make them run ahead of his royal chariots.”`
  - *After:* `He said, “This is how your king will treat you. He will draft your sons for his chariots and cavalry, and they will run ahead of his chariots.”`

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter`:** **0 errors, 0 warnings** across all 12 chapters (`errs=[], warns=[]`).
- **Non-`dynamic` SHA-256:** **EXACT MATCH** (`b218d531c79bbb3c5688fc1348ee2eb2388c8372f88bc549af9f13fd8974692f`).
- **Divine Name Lock (per-verse `Yahweh >= H3068 + H3069`):** `H3068 = 130`, `H3069 = 0`, `ODV Yahweh = 130` (**PASS**, including `1SA 3:21` 3/3 and `1SA 6:19` 2/2).
- **All-caps `LORD`:** `0` (**PASS**).
- **Archaic `shall`:** `0` (**PASS**).
- **Contractions outside dialogue / in `is_poetry`:** `0` (**PASS**; 0 contractions batch-wide).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.90–2.83`** (**PASS**; `RUT 4:18–22` genealogy kept at `was the father of` to maintain safe margin above `0.85`).
- **Poetry `\n` Parity:** `1SA 2:1–10` exact match with `literary` (**PASS**); `0` unexpected newlines in prose.
- **Special Charter Locks:** `Sheol` in `1SA 2:6` (**PASS**); `reparation offering` in `1SA 6:3, 4, 8, 17` (**PASS**); `rulers` for `סֶרֶן` in `1SA 5–7` (**PASS**); `worthless woman` (`1SA 1:16`) / `worthless scoundrels` (`1SA 2:12`) (**PASS**); `food offerings` (`1SA 2:28`) (**PASS**); `Yahweh of Hosts` (`1SA 1:3, 11; 4:4`) (**PASS**).
- **Quote Balance (outer `“ ”`, nested `‘ ’`):** **100% balanced**, `0` errors (**PASS**).
- **Straight ASCII quotes (`'`/`"`):** `0` (**PASS**).
- **Single brackets (`[...]`):** `0` (**PASS**).
- **Markdown italics (`*`/`_`):** `0` (**PASS**).
- **Unicode NFC clean:** `100%` (**PASS**).
- **Doubled words:** `0` (**PASS**).

*(Note: Running `pipeline/verify_historical.py RUT` directly hits a pre-existing `NameError: name 'tv' is not defined` on line 308 of that script, outside our edit scope. All checks from `verify_historical.py` were reproduced cleanly in our verification script and passed 100%.)*

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| RUT 3:4 | uncover his feet | וְגִלִּית מַרְגְּלֹתָיו | uncover his lower body / legs | Concrete idiom `margĕlōtāyw` carries deliberate modesty-preserving ambiguity; literal “feet” lets readers weigh the scene without over-glossing. |
| RUT 4:1 | Come over here and sit down, my friend. | סוּרָה שְׁבָה־פֹּה פְּלֹנִי אַלְמֹנִי | Come over here and sit down, So-and-so. | `pĕlōnî ʾalmōnî` is an intentional placeholder for an unnamed man (perhaps echoing the narrator’s irony over a redeemer who declines to preserve Elimelech’s name). |
| 1SA 1:5 | a double portion | מָנָה אַחַת אַפָּיִם | a choice portion / one portion (because she had no child) | Dual `ʾappāyim` (“two faces”) allows “double,” Targumic “choice,” or LXX’s reading pointing to `ʾepes` (“because she had no child”). |
| 1SA 1:28 | give him back to Yahweh… dedicated to Yahweh | הִשְׁאִלְתִּהוּ לַיהוָה… שָׁאוּל לַיהוָה | lend him back to Yahweh… on loan to Yahweh | Wordplay on the root `š-ʾ-l` (“ask/lend”), echoing `šāʾûl` (Saul!) as well as Hannah’s claim in v. 20 that she asked for Samuel. |
| 1SA 2:32 | look in distress at my dwelling | וְהִבַּטְתָּ צַר מָעוֹן | look enviously upon a rival in my dwelling | `ṣar` (H6862) can mean either “distress/affliction” (retained here, matching the note) or “rival/adversary” (pointing to Zadok’s line). |
| 1SA 6:19 | seventy men, fifty thousand men | שִׁבְעִים אִישׁ חֲמִשִּׁים אֶלֶף אִישׁ | seventy men / seventy men out of fifty clans | Asyndetic reverse-order numeral crux; MT is preserved transparently rather than silently harmonizing to Josephus/some Hebrew MSS (“seventy men”). |
| 1SA 8:9 | how the king who reigns over them will treat them | מִשְׁפַּט הַמֶּלֶךְ אֲשֶׁר יִמְלֹךְ עֲלֵיהֶם | the custom / ways / legal claims of the king | `mišpaṭ` here shifts from ideal “justice” (cf. Deut 17:14–20) to the pragmatic royal “manner/demands” of ancient Near Eastern kingship. |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` cross-references to `ODV` wording across `RUT 1–4` and `1SA 1–8` remain aligned (`RUT 3:16`, `4:4`, `4:20`; `1SA 1:3, 11, 16`; `2:6, 12, 28, 30, 32`; `4:4`; `5:8, 10`; `6:3, 4, 19, 20`).  
*(Editorial observation, no contradiction: inline explanatory glosses `—about thirty pounds` in `RUT 2:17` and `—Stone of Help—` in `1SA 7:12` were removed from `ODV` to honor the Charter anti-gloss standard; both explanations remain intact inside their respective `exegetical_note` entries.)*
