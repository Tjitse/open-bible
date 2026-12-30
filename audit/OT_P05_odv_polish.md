# OT Batch P05 (`ODV` Polish) — Genesis 41–50

## 1. Non-`dynamic` Preservation SHA-256

All fields other than each verse’s top-level `dynamic` string (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) were hashed across `ch_41.json`–`ch_50.json` before and after editing.

- **Before SHA-256:** `de0611259d050b83bab4f9809932bd1cfe70da63c2abf7eaa6202222d9834bce`
- **After  SHA-256:** `de0611259d050b83bab4f9809932bd1cfe70da63c2abf7eaa6202222d9834bce`
- **Match:** **IDENTICAL (`True`)**

## 2. Per-Chapter Quantitative Metrics

| Chapter | Verses | OLV Words | ODV Before | ODV After | Δ vs. OLV | Δ vs. Before | Ratio Min–Max | `;` | `—` | `>=32w` | Poetry `
` Err | `“ / ”` Bal | Audit (`errs/warns`) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| GEN 41 | 57 | 1335 | 1288 | 1166 | -12.7% | -9.5% | 1.11–2.00 | 1 → 0 | 5 → 0 | 1 → 0 | 0 | 13/13 | `0/0` |
| GEN 42 | 38 | 966 | 1045 | 811 | -16.0% | -22.4% | 1.00–2.09 | 2 → 0 | 0 → 0 | 1 → 0 | 0 | 20/20 | `0/0` |
| GEN 43 | 34 | 917 | 970 | 751 | -18.1% | -22.6% | 1.10–2.67 | 4 → 0 | 4 → 0 | 5 → 0 | 0 | 18/18 | `0/0` |
| GEN 44 | 34 | 859 | 885 | 705 | -17.9% | -20.3% | 1.06–2.00 | 1 → 0 | 5 → 0 | 4 → 0 | 0 | 11/11 | `0/0` |
| GEN 45 | 28 | 699 | 730 | 569 | -18.6% | -22.1% | 1.00–2.00 | 0 → 0 | 3 → 0 | 2 → 0 | 0 | 8/8 | `0/0` |
| GEN 46 | 34 | 712 | 675 | 594 | -16.6% | -12.0% | 1.12–2.00 | 4 → 0 | 6 → 0 | 1 → 0 | 0 | 5/5 | `0/0` |
| GEN 47 | 31 | 950 | 946 | 677 | -28.7% | -28.4% | 0.94–2.45 | 1 → 0 | 5 → 0 | 4 → 0 | 0 | 16/16 | `0/0` |
| GEN 48 | 22 | 644 | 668 | 531 | -17.5% | -20.5% | 1.00–2.00 | 4 → 0 | 7 → 0 | 7 → 0 | 0 | 12/12 | `0/0` |
| GEN 49 | 33 | 720 | 788 | 659 | -8.5% | -16.4% | 1.17–2.50 | 10 → 0 | 4 → 0 | 1 → 0 | 0 | 2/2 | `0/0` |
| GEN 50 | 26 | 668 | 713 | 545 | -18.4% | -23.6% | 1.14–1.91 | 3 → 0 | 0 → 0 | 5 → 0 | 0 | 11/11 | `0/0` |
| **Total** | **337** | **8470** | **8708** | **7008** | **-17.3%** | **-19.5%** | **0.94–2.67** | **30 → 0** | **39 → 0** | **31 → 0** | **0** | **balanced** | **`0/0`** |

## 3. Notable Before / After Samples

**GEN 41:15** (Conversational contraction + tighter phrasing)
- *Before:* Pharaoh said to Joseph, “I had a dream, and no one can interpret it. I have heard that as soon as you hear a dream, you can interpret it.”
- *After:* Pharaoh said to Joseph, “I’ve had a dream, and no one can interpret it. I hear that when you hear a dream, you can interpret it.”

**GEN 41:49** (Removed filler `vast`; split long sentence)
- *Before:* Joseph stockpiled vast quantities of grain, as plentiful as the sand along the seashore. Eventually he stopped keeping records, because there was too much to measure.
- *After:* Joseph stockpiled grain like sand along the seashore. He stopped keeping count, because there was too much to measure.

**GEN 42:35** (Removed filler `every single`; tightened cadence)
- *Before:* Then, as they emptied their sacks, there in every single sack was each man’s pouch of silver! When the brothers and their father saw all the pouches of silver, they were terrified.
- *After:* As they emptied their sacks, each man’s pouch of silver was inside! When they and their father saw the pouches, they were terrified.

**GEN 43:18** (Split long thought into natural dialogue contractions)
- *Before:* The brothers grew terrified at being taken inside Joseph’s house. “We are being brought in here because of the silver that was put back in our sacks on the first trip,” they muttered. “He intends to find an excuse to attack us, seize us as slaves, and confiscate our donkeys!”
- *After:* The men were terrified at being brought inside. “It’s because of the silver put back in our sacks last time,” they said. “He’ll frame us, attack us, and seize us and our donkeys as slaves!”

**GEN 47:9** (Crisp patriarchal idiom without repetitive pleonasm)
- *Before:* Jacob replied to Pharaoh, “My years of wandering as a stranger have totaled one hundred and thirty. My years have been few and filled with hardship, and they have not matched the long lives of my ancestors during their own years of wandering.”
- *After:* Jacob replied, “My years of wandering total one hundred and thirty. They have been few and hard, shorter than my ancestors’ years of wandering.”

**GEN 47:29** (Split 35-word sentence while keeping solemn uncontracted oath)
- *Before:* When the time drew near for Israel to die, he sent for his son Joseph and said to him, “If I have found favor in your sight, please place your hand under my thigh and pledge to treat me with loyal kindness and faithfulness: do not bury me in Egypt.
- *After:* As Israel’s death drew near, he called Joseph and said, “If I have found favor with you, place your hand under my thigh. Pledge to show me loyal kindness and faithfulness: do not bury me in Egypt.

**GEN 48:4** (Aligned `assembly of peoples` to locked Pentateuch glossary `H6951 קָהָל`)
- *Before:* He declared to me, ‘Look, I will make you fruitful and increase your numbers greatly; I will turn you into a great community of peoples, and I will give this land to your offspring after you as a permanent possession.’
- *After:* He said to me, ‘I will make you fruitful and multiply you, turn you into an assembly of peoples, and give this land to your offspring as a lasting possession.’

**GEN 48:15** (Dignified uncontracted poetic blessing with exact `\n` parity)
- *Before:* Then Israel blessed Joseph with these words: / “The God before whom my ancestors walked faithfully, / Abraham and Isaac, / the God who has been my shepherd / throughout my entire life to this very day,
- *After:* Then Israel blessed Joseph: / “The God before whom my ancestors walked, / Abraham and Isaac, / the God who has shepherded me / all my life to this very day,

**GEN 49:4** (Removed filler `actually`; preserved `foremost … foremost` note lock & `\n` parity)
- *Before:* Yet you are as unruly as surging water, and you will stay foremost no longer, / because you climbed onto your father’s bed; / yes, you defiled it— / he actually climbed onto my own couch!
- *After:* Unruly as water, you will stay foremost no more, / because you climbed onto your father’s bed. / Yes, you defiled it. / Onto my own couch he climbed!

**GEN 49:10** (Dignified uncontracted Shiloh/scepter oracle with exact `\n` parity)
- *Before:* The royal scepter will never depart from Judah, / nor the ruler’s staff from between his feet, / until the one comes to whom it belongs, / and the nations will render him obedience.
- *After:* The scepter will not depart from Judah, / nor the ruler’s staff from between his feet, / until the one comes to whom it belongs, / and the peoples will obey him.

**GEN 49:18** (Sole `H3068` (`Yahweh`) in Gen 40–50; uncontracted liturgical cry)
- *Before:* O Yahweh, I long for your saving deliverance!
- *After:* O Yahweh, I wait for your deliverance!

**GEN 49:23** (Removed filler `relentlessly`; tightened poetic bicolon)
- *Before:* Fierce archers attacked him relentlessly, / shooting at him and pursuing him with bitter hatred.
- *After:* Skilled archers attacked him bitterly, / shooting at him with hostility.

**GEN 50:20** (Trimmed bloat (`certainly`, `vast number of`); preserved `planned` (`H2803` ×2))
- *Before:* You certainly planned evil against me, yet God planned that very deed for good, working out what stands before us today so that a vast number of people could remain alive.
- *After:* You planned evil against me, yet God planned it for good, to accomplish what is happening today and keep many people alive.

**GEN 50:26** (Aligned `coffin` to locked Pentateuch glossary `H727 אָרוֹן` (replaced `sarcophagus`))
- *Before:* So Joseph died at the age of one hundred and ten. They embalmed his body, and he was laid in a sarcophagus in Egypt.
- *After:* So Joseph died at one hundred and ten. They embalmed his body, and he was laid in a coffin in Egypt.

## 4. Verifier & Gate Results

All checks executed against `json/ot/GEN/ch_41.json`–`ch_50.json` and source Hebrew `data\ot\GEN\ch_41.json`–`ch_50.json`:

| Gate | Requirement | Result |
|---|---|---|
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on all 10 chapters | **PASS (`0/0` across all 10 chapters)** |
| Non-`dynamic` SHA-256 | 100% identical before vs. after | **PASS (`de0611259d050b83…`)** |
| OT Ratio Band | Strictly within `[0.85, 4.20]` | **PASS (`0.94–2.67`)** |
| Semicolons (`;`) | `0` | **PASS (`30 → 0`)** |
| Em-dashes (`—`) | `0` | **PASS (`39 → 0`)** |
| Sentences `>= 32` words | `0` | **PASS (`31 → 0`)** |
| Poetry `
` parity (`GEN 48:15–16`, `49:1–27`) | Exact match to `literary` | **PASS (`0` mismatches)** |
| Outer `“ ”` / nested `‘ ’` balance | 100% balanced | **PASS** |
| Straight ASCII quotes (`"` / `'`) | `0` | **PASS (`0`)** |
| Single brackets (`[...]`, excluding `[[...]]`) | `0` | **PASS (`0`)** |
| Markdown italics (`*` / `_`) | `0` | **PASS (`0`)** |
| Unicode NFC normalization | 100% clean | **PASS (`0` issues)** |
| Divine Name Lock (`H3068`/`H3069` → `Yahweh`) | Present in `GEN 49:18` | **PASS (`0` missing)** |
| All-caps `LORD` | `0` | **PASS (`0`)** |
| Contractions discipline | Conversational human dialogue only | **PASS (0 in poetry, narrative, prayers, blessings, divine speech, oaths)** |
| Division Glossary locks | `H6951` `assembly`, `H727` `coffin`, `H2803` `planned`, `H3444` `deliverance`, `H7626` `scepter` | **PASS** |

*Note on `GEN 50:17` single-quote parsing:* Replaced `your brothers’ offense and sin` with `the offense and sin of your brothers` so the trailing plural possessive apostrophe does not register as an unmatched closing single quote in `audit_ot_chapter`.

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| GEN 41:43 | “Bow the knee!” | אַבְרֵךְ | “Make way!” / “Attention!” | Likely an Egyptian loanword (*ỉb-rk* ‘heart to you’ / ‘mind yourself!’); Hebrew tradition links it to *brk* (‘kneel’). |
| GEN 41:45 | Zaphenath-paneah | צָפְנַת פַּעְנֵחַ | “The god speaks and he lives” | Egyptian throne name (*ḏd-pꜣ-nṯr-ỉw=f-ʿnḫ*), transliterated in English; ancient interpreters heard Semitic *ṣpn* (‘reveal secrets’). |
| GEN 45:24 | “Don’t quarrel along the way.” | אַל תִּרְגְּזוּ בַּדָּרֶךְ | “Do not be anxious on the journey.” | Verb *rāgaz* spans agitation, anger, trembling, and quarreling; Joseph warns against both mutual blame and panic. |
| GEN 48:22 | one extra mountain slope | שְׁכֶם אַחַד | “one ridge (Shechem)” | Deliberate wordplay on *šĕkem* (‘shoulder/ridge’) and the city name Shechem, where Joseph’s bones were later buried (Josh 24:32). |
| GEN 49:10 | until the one comes to whom it belongs | עַד כִּי יָבֹא שִׁילוֹ | “until Shiloh comes” / “until tribute comes to him” | Famous crux: MT *šîlōh* vs. SP/LXX-type *šellô* (‘to whom it belongs’) vs. *šay lô* (‘tribute to him’); ODV keeps dignified, messianically resonant phrasing. |
| GEN 49:14 | between the sheepfolds | הַמִּשְׁפְּתָיִם | “between the saddlebags” | Dual *mišpĕtayim* (elsewhere only Judg 5:16) may denote double-walled sheepfolds or twin panniers slung on a resting donkey. |
| GEN 49:24 | the Shepherd, the Stone of Israel | מִשָּׁם רֹעֶה אֶבֶן יִשְׂרָאֵל | “from the name of the Shepherd, the Rock of Israel” | Reading *miššām* (‘from there’) as *miššēm* (‘from the Name’) yields a parallel divine epithet; ODV smooths the syntax naturally. |
| GEN 50:26 | in a coffin | בָּאָרוֹן | “in a sarcophagus” | Pentateuch Glossary locks `H727 אָרוֹן` as `coffin` specifically at Gen 50:26 (elsewhere `ark`), evoking an Egyptian wooden mummy-case rather than a heavy stone sarcophagus. |

## Note-vs.-ODV Flags

None. All 4 exegetical notes referencing `ODV` wording were verified against the polished text:
- `GEN 49:4` — cites `‘foremost … foremost’ in ODV` → matches (`49:3–4` preserve `foremost … foremost`).
- `GEN 49:14` — cites `‘sheepfolds’ ... reflected in OLV/ODV` → matches.
- `GEN 49:18` — cites `Yahweh in OLV and ODV` → matches (`O Yahweh, I wait for your deliverance!`).
- `GEN 49:19` — cites `idiomatic ‘at their heels’ in OLV/ODV` → matches.
