# OT Batch N03 — `ODV` (`dynamic`) Polish Audit: Nahum 1–3, Habakkuk 1–3, Zephaniah 1–3, & Haggai 1–2

- **Scope:** `json/ot/{NAM,HAB,ZEP,HAG}\ch_*.json` (`11` chapters, `194` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MINOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\{NAM,HAB,ZEP,HAG}\ch_*.json`

> **Glossary Note on `יְהוָה צְבָאוֹת`:** The batch brief referenced `Yahweh of armies`, whereas `MINOR_PROPHETS_glossary.json`, all eight Minor Prophets books carrying the title (`AMO`, `MIC`, `NAM`, `HAB`, `ZEP`, `HAG`, `ZEC`, `MAL`), and the `NAM 2:14` `exegetical_note` lock **`Yahweh of Hosts`** across all three tiers (`98×` division-wide; `19×` in Batch N03). This polish preserves the locked **`Yahweh of Hosts`** (`19/19`).

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `NAM 1–3`, `HAB 1–3`, `ZEP 1–3`, and `HAG 1–2`:

| State | SHA-256 |
|---|---|
| **Before** | `9d453e058b3c8708c88377a164fce46add8c35cfe7781c50cdaa90906cff4511` |
| **After** | `9d453e058b3c8708c88377a164fce46add8c35cfe7781c50cdaa90906cff4511` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | Poetry | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| NAM 01 | 14 | 13 | 328 | 366 | 287 | -12.5% | -21.6% | 6 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.40–2.50 | 0 / 0 |
| NAM 02 | 14 | 14 | 371 | 411 | 309 | -16.7% | -24.8% | 1 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.21–2.88 | 0 / 0 |
| NAM 03 | 19 | 19 | 474 | 550 | 409 | -13.7% | -25.6% | 7 → 0 | 2 → 0 | 4 → 0 | 0 | 0 | 1.28–3.00 | 0 / 0 |
| HAB 01 | 17 | 16 | 391 | 499 | 343 | -12.3% | -31.3% | 6 → 0 | 3 → 0 | 2 → 0 | 0 | 0 | 1.11–2.18 | 0 / 0 |
| HAB 02 | 20 | 20 | 554 | 657 | 468 | -15.5% | -28.8% | 7 → 0 | 4 → 0 | 3 → 0 | 0 | 0 | 1.36–2.29 | 0 / 0 |
| HAB 03 | 19 | 18 | 469 | 542 | 388 | -17.3% | -28.4% | 7 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.11–2.50 | 0 / 0 |
| ZEP 01 | 18 | 17 | 506 | 600 | 457 | -9.7% | -23.8% | 3 → 0 | 4 → 0 | 6 → 0 | 0 | 0 | 1.38–2.42 | 0 / 0 |
| ZEP 02 | 15 | 15 | 442 | 511 | 374 | -15.4% | -26.8% | 2 → 0 | 4 → 0 | 3 → 0 | 0 | 0 | 1.25–2.06 | 0 / 0 |
| ZEP 03 | 20 | 20 | 564 | 662 | 492 | -12.8% | -25.7% | 10 → 0 | 3 → 0 | 3 → 0 | 0 | 0 | 1.45–2.54 | 0 / 0 |
| HAG 01 | 15 | 0 | 422 | 461 | 345 | -18.2% | -25.2% | 2 → 0 | 2 → 0 | 4 → 0 | 0 | 0 | 1.12–1.91 | 0 / 0 |
| HAG 02 | 23 | 0 | 626 | 674 | 526 | -16.0% | -22.0% | 2 → 0 | 6 → 0 | 3 → 0 | 0 | 0 | 1.07–1.87 | 0 / 0 |
| **TOT** | **194** | **152** | **5,147** | **5,933** | **4,398** | **-14.6%** | **-25.9%** | **53 → 0** | **35 → 0** | **30 → 0** | **0** | **0** | **1.07–3.00** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **NAM 1:7** (theophany anchor — em-dash, semicolon, and filler `secure`/`intimately` trimmed; 2 lines / 1 `\n` preserved):
  - **Before:** “Yet Yahweh is good—a secure fortress in times of trouble;\nand he cares intimately for those who take refuge in him.”
  - **After:** “Yahweh is good, a stronghold in times of trouble.\nHe knows and cares for those who take refuge in him.”

- **NAM 2:14** (challenge-to-combat anchor — aligns verbatim with `exegetical_note`, `Yahweh of Hosts` locked):
  - **Before:** ““Look, I myself stand against you,” declares Yahweh of Hosts.\n“I will send your chariots up in smoke,\nand the sword will devour your young lions.\nI will wipe out your plunder from the earth,\nand the threatening voice of your envoys will never be heard again.””
  - **After:** ““Look, I am against you,” declares Yahweh of Hosts.\n“I will burn your chariots in smoke.\nThe sword will devour your young lions.\nI will wipe your prey from the earth,\nand your envoys’ voices will be heard no more.””

- **HAB 2:4** (theological anchor — faithful to MT `עֻפְּלָה` and `אֱמוּנָתוֹ`; crisp, dignified, zero bloat):
  - **Before:** “See how arrogant and crooked the proud one is within;\nbut the righteous person will live by his faithfulness.”
  - **After:** “See, the proud one’s soul is swollen and not upright within him.\nBut the righteous will live by his faithfulness.”

- **HAB 2:14 & 2:20** (eschatological & doxological anchors — tight, majestic, `For ` and `;` removed):
  - **2:14 Before:** “For every corner of the earth will brim with knowing Yahweh’s glory,\nas fully as the waters blanket the sea.”
  - **2:14 After:** “The earth will be filled with knowing Yahweh’s glory,\nas the waters cover the sea.”
  - **2:20 Before:** “In stark contrast, Yahweh sits enthroned in his holy temple;\nlet every creature on earth fall silent in awe before him!”
  - **2:20 After:** “Yahweh is in his holy temple.\nFall silent before him, all the earth!”

- **HAB 3:17–18** (ultimate faith test — 34w run-on tightened under 32w, filler `completely`/`disappointment` cut, 6-line parity intact):
  - **3:17 Before:** “Even if the fig tree never puts out blossoms\nand the grapevines bear not a single cluster,\neven if the olive harvest ends in disappointment\nand the terraced fields yield no grain for food,\neven if the sheep vanish from the pen\nand the cattle stalls stand completely empty,”
  - **3:17 After:** “Though fig trees do not bud\nand vines bear no grapes,\nthe olive crop fails\nand fields yield no food,\nflocks vanish from the pen\nand stalls hold no cattle,”
  - **3:18 Before:** “still I will celebrate in Yahweh;\nI will overflow with joy in the God who saves me!”
  - **3:18 After:** “still I will rejoice in Yahweh.\nI will exult in the God who saves me!”

- **ZEP 3:17** (lyrical summit — echoes MT `יָגִיל עָלַיִךְ בְּרִנָּה` and `יַחֲרִישׁ בְּאַהֲבָתוֹ`; crisp 5-line cadence):
  - **Before:** “Yahweh your God dwells right in your midst,\na champion who rescues you.\nHe will take great delight in you with joy;\nhe will rest quietly in his love;\nhe will burst into joyful song over you.””
  - **After:** “Yahweh your God is in your midst,\na mighty warrior who saves.\nHe will rejoice over you with gladness.\nHe will be quiet in his love.\nHe will exult over you with singing.””

- **HAG 2:9 & 2:23** (temple glory & Davidic signet anchors — `Yahweh of Hosts` locked, crisp prose):
  - **2:9 Before:** “‘The future glory of this temple will surpass all the glory it knew before,’ says Yahweh of Hosts. ‘And in this very place I will establish lasting peace,’ declares Yahweh of Hosts.””
  - **2:9 After:** “‘This house’s coming glory will outshine its former glory,’ says Yahweh of Hosts. ‘And in this place I will give peace,’ declares Yahweh of Hosts.””
  - **2:23 Before:** “On that day,’ declares Yahweh of Hosts, ‘I will take you, Zerubbabel son of Shealtiel, my servant,’ declares Yahweh, ‘and I will wear you like my own signet ring, for I have chosen you,’ declares Yahweh of Hosts.””
  - **2:23 After:** “On that day,’ declares Yahweh of Hosts, ‘I will take you, Zerubbabel son of Shealtiel, my servant,’ declares Yahweh. ‘I will wear you like a signet ring, for I have chosen you,’ declares Yahweh of Hosts.””

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter` (all 11 chapters):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_minor_prophets.py NAM`:** **PERFECT (0 errors, 0 warnings)** (`3` ch, `47` vv, `auditor_model: 3/3`, `H3068=13, H3069=0 | ODV Yahweh=13`, `Poetry: 46`, `K/Q noted: 4/4`).
- **`verify_minor_prophets.py HAB`:** **PERFECT (0 errors, 0 warnings)** (`3` ch, `56` vv, `auditor_model: 3/3`, `H3068=12, H3069=1 | ODV Yahweh=13`, `Poetry: 54`, `Sheol: 1/1`, `K/Q noted: 1/1`).
- **`verify_minor_prophets.py ZEP`:** **PERFECT (0 errors, 0 warnings)** (`3` ch, `53` vv, `auditor_model: 3/3`, `H3068=33, H3069=1 | ODV Yahweh=34`, `Poetry: 52`, `K/Q noted: 2/2`).
- **`verify_minor_prophets.py HAG`:** **PERFECT (0 errors, 0 warnings)** (`2` ch, `38` vv, `auditor_model: 2/2`, `H3068=35, H3069=0 | ODV Yahweh=35`, `Poetry: 0`, `K/Q noted: 1/1`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`95/95` across all 194 verses; `0` deficits).
- **Locked `Yahweh of Hosts` (`H3068+H6635`):** **19/19** (`NAM` 2, `HAB` 1, `ZEP` 2, `HAG` 14).
- **Compound `Sovereign Yahweh` (`H136+H3069`):** **2/2** (`ZEP 1:7`, `HAB 3:19`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers:** `0`.
- **Bloat intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`):** `0`.
- **Contractions:** `0` (strictly dignified across all 152 poetry verses, prophetic oracles, divine speeches, prayers, and temple superscriptions).
- **Poetry `\n` Parity:** **152/152 exact match** (`0` mismatches; `0` newlines in prose verses).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Doubled words:** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.07–3.00`** across all 194 verses.
- **Gender & Key Anchors Preserved:** `NAM 1:7`, `NAM 2:14` / `3:5`, `NAM 3:13` (`women`), `HAB 2:4` (`his faithfulness`), `HAB 2:5` (`Sheol`), `HAB 2:14, 20`, `HAB 3:3, 9, 13` (`Selah`), `HAB 3:17–19`, `ZEP 1:7, 14` (`Day of Yahweh`), `ZEP 1:8` (`king’s sons`), `ZEP 2:7, 9; 3:13` (`remnant`), `ZEP 3:4` (`men`), `ZEP 3:17`, `HAG 1:12, 14; 2:2` (`remnant`), `HAG 2:6–9, 23`, `HAG 2:12, 16, 22` (`man`, `his brother’s sword`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| NAM 1:7 | He knows and cares for those who take refuge in him | וְיֹדֵעַ חֹסֵי בוֹ | he knows those who shelter in him | Covenant `יָדַע` implies personal, watchful care (cf. Ps 1:6); LXX paraphrases `לְמָעוֹז` as `to those who wait patiently for him`. |
| NAM 2:14 | I will burn your chariots in smoke | וְהִבְעַרְתִּי בֶעָשָׁן רִכְבָּהּ | I will burn her multitude in smoke | MT has 3fs suffix on `רִכְבָּהּ` (`her chariotry`) amid 2fs verbs; LXX reads `πλῆθός σου` (`your multitude`). |
| HAB 2:4 | the righteous will live by his faithfulness | וְצַדִּיק בֶּאֱמוּנָתוֹ יִחְיֶה | the righteous will live by faith | MT `אֱמוּנָתוֹ` carries the 3ms suffix (`his faithfulness`, H530); LXX reads 1cs (`my faithfulness`), while Rom 1:17 / Gal 3:11 quote without pronoun (`by faith`). |
| HAB 2:14 | knowing Yahweh’s glory | לָדַעַת כְּבוֹד יְהוָה | the knowledge of Yahweh’s glory | Infinitive construct adapts Isa 11:9 while shifting the object from `Yahweh` to `Yahweh’s glory`. |
| ZEP 3:17 | He will be quiet in his love | יַחֲרִישׁ בְּאַהֲבָתוֹ | He will renew you in his love | MT `יַחֲרִישׁ` (`be silent`) evokes tranquil affection or refraining from reproof; LXX/Syriac read `יְחַדֵּשׁ` (`renew`, resh/daleth interchange). |
| HAG 2:7 | Their prized treasures will pour in | וּבָאוּ חֶמְדַּת כָּל־הַגּוֹיִם | the Desired One of all nations will come | Singular construct `חֶמְדַּת` governs plural verb `וּבָאוּ` (`they will come`), supporting collective `treasures` (matching v. 8 & LXX); Vulgate reads singular personal `Desideratus`. |
| HAG 2:9 | This house’s coming glory will outshine its former glory | כְּבוֹד הַבַּיִת הַזֶּה הָאַחֲרוֹן מִן־הָרִאשׁוֹן | the glory of this latter house will surpass the former | `הָאַחֲרוֹן` can modify either `כְּבוֹד` (`latter glory`, echoed by v. 3 & LXX) or `הַבַּיִת` (`latter house`). |

---

## Note-vs.-ODV Flags

- **No factual contradictions.** The sole `exegetical_note` explicitly quoting `ODV`/`dynamic` wording (`NAM 2:14`) quotes `‘Look, I am against you, declares Yahweh of Hosts,’`, which now matches our polished `ODV` verbatim (`“Look, I am against you,” declares Yahweh of Hosts.`).
- **Brief-vs.-Glossary clarification (FYI only):** The batch prompt wrote `Yahweh of armies`, but `MINOR_PROPHETS_glossary.json`, all 8 Minor Prophets books, and `NAM 2:14` `exegetical_note` lock **`Yahweh of Hosts`**. Preserved `Yahweh of Hosts` (`19/19`) for glossary and note consistency.
