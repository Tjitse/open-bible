# OT Batch W15 — `ODV` (`dynamic`) Polish Audit: Ecclesiastes 1–12 & Song of Songs 1–8

- **Scope:** `json/ot/ECC/ch_01.json`–`ch_12.json` and `json/ot/SNG/ch_01.json`–`ch_08.json` (`20` chapters, `339` verses; `150` poetic, `189` prose)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY (`220/222` `ECC` verses and `117/117` `SNG` verses updated; `ECC 1:12` and `ECC 1:15` already optimal)
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\ECC\ch_01.json`–`ch_12.json` and `data\ot\SNG\ch_01.json`–`ch_08.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across all 20 chapters (`ECC 1–12`, `SNG 1–8`):

| State | SHA-256 |
|---|---|
| **Before** | `6fe2fb562ec13d6bb26f25fa834c82ff58fa7a88fdcd23d4636dc39918813137` |
| **After** | `6fe2fb562ec13d6bb26f25fa834c82ff58fa7a88fdcd23d4636dc39918813137` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

### Ecclesiastes (`ECC 1–12`)

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 18 | 351 | 374 | 307 | -12.5% | -17.9% | 3 → 0 | 5 → 0 | 1 → 0 | 0 | 0 | 1.14–1.83 | 0 / 0 |
| 2 | 26 | 677 | 723 | 561 | -17.1% | -22.4% | 4 → 0 | 8 → 0 | 3 → 0 | 0 | 0 | 1.00–2.00 | 0 / 0 |
| 3 | 22 | 481 | 532 | 427 | -11.2% | -19.7% | 17 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.08–2.50 | 0 / 0 |
| 4 | 17 | 391 | 462 | 334 | -14.6% | -27.7% | 4 → 0 | 5 → 0 | 0 → 0 | 0 | 0 | 1.06–1.83 | 0 / 0 |
| 5 | 19 | 471 | 516 | 381 | -19.1% | -26.2% | 4 → 0 | 2 → 0 | 3 → 0 | 0 | 0 | 1.12–1.91 | 0 / 0 |
| 6 | 12 | 281 | 349 | 241 | -14.2% | -30.9% | 2 → 0 | 4 → 0 | 3 → 0 | 0 | 0 | 1.10–1.83 | 0 / 0 |
| 7 | 29 | 566 | 647 | 470 | -17.0% | -27.4% | 5 → 0 | 4 → 0 | 3 → 0 | 0 | 0 | 0.91–2.50 | 0 / 0 |
| 8 | 17 | 446 | 495 | 372 | -16.6% | -24.8% | 3 → 0 | 6 → 0 | 3 → 0 | 0 | 0 | 0.94–1.77 | 0 / 0 |
| 9 | 18 | 486 | 571 | 414 | -14.8% | -27.5% | 2 → 0 | 7 → 0 | 5 → 0 | 0 | 0 | 1.06–2.05 | 0 / 0 |
| 10 | 20 | 368 | 423 | 308 | -16.3% | -27.2% | 3 → 0 | 4 → 0 | 1 → 0 | 0 | 0 | 1.00–2.25 | 0 / 0 |
| 11 | 10 | 257 | 286 | 201 | -21.8% | -29.7% | 1 → 0 | 3 → 0 | 3 → 0 | 0 | 0 | 1.14–1.88 | 0 / 0 |
| 12 | 14 | 306 | 381 | 277 | -9.5% | -27.3% | 5 → 0 | 3 → 0 | 4 → 0 | 0 | 0 | 1.00–1.86 | 0 / 0 |
| **TOT** | **222** | **5,081** | **5,759** | **4,293** | **-15.5%** | **-25.5%** | **53 → 0** | **52 → 0** | **29 → 0** | **0** | **0** | **0.91–2.50** | **0 / 0** |

### Song of Songs (`SNG 1–8`)

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 17 | 329 | 363 | 292 | -11.2% | -19.6% | 2 → 0 | 5 → 0 | 0 → 0 | 0 | 0 | 1.44–2.50 | 0 / 0 |
| 2 | 17 | 334 | 387 | 298 | -10.8% | -23.0% | 5 → 0 | 5 → 0 | 1 → 0 | 0 | 0 | 1.25–2.50 | 0 / 0 |
| 3 | 11 | 268 | 299 | 227 | -15.3% | -24.1% | 3 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.25–2.10 | 0 / 0 |
| 4 | 16 | 351 | 427 | 305 | -13.1% | -28.6% | 7 → 0 | 2 → 0 | 1 → 0 | 0 | 0 | 1.29–2.33 | 0 / 0 |
| 5 | 16 | 380 | 481 | 326 | -14.2% | -32.2% | 11 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.40–2.20 | 0 / 0 |
| 6 | 12 | 238 | 302 | 218 | -8.4% | -27.8% | 3 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.50–2.50 | 0 / 0 |
| 7 | 14 | 304 | 371 | 257 | -15.5% | -30.7% | 5 → 0 | 1 → 0 | 3 → 0 | 0 | 0 | 1.56–2.75 | 0 / 0 |
| 8 | 14 | 341 | 411 | 305 | -10.6% | -25.8% | 5 → 0 | 2 → 0 | 1 → 0 | 0 | 0 | 1.17–2.50 | 0 / 0 |
| **TOT** | **117** | **2,545** | **3,041** | **2,228** | **-12.5%** | **-26.7%** | **41 → 0** | **20 → 0** | **9 → 0** | **0** | **0** | **1.17–2.75** | **0 / 0** |

### Combined W15 Summary (`ECC 1–12` + `SNG 1–8`)

| Scope | Chs | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **W15 TOT** | **20** | **339** | **7,626** | **8,800** (+15.4%) | **6,521** | **-14.5%** | **-25.9%** | **94 → 0** | **72 → 0** | **38 → 0** |

---

## 3. Notable Before / After Samples

- **ECC 1:2** (`hevel` inclusio with `12:8` — em-dash and padding removed, `the Teacher` preserved):
  - **Before:** “Fleeting as breath, sheer vapor!” says the Teacher. “Fleeting as breath—everything is mere vapor!”
  - **After:** “Fleeting breath, pure vapor!” says the Teacher. “Fleeting breath! All is vapor!”

- **ECC 3:2** (`ECC 3:1–8` iconic litany — semicolons eliminated, exact 3 `\n` preserved, crisp modern cadence):
  - **Before:** a time to be born,\nand a time to die;\na time to plant,\nand a time to uproot what was planted;
  - **After:** A time to be born,\nand a time to die.\nA time to plant,\nand a time to uproot what is planted.

- **ECC 9:2** (64w run-on split into crisp rhythmic sentences, `ritually` gloss trimmed):
  - **Before:** Everyone shares the very same destiny: one fate overtakes the righteous and the wicked alike, the good person, the ritually clean and the unclean, the one who offers sacrifices and the one who does not. The good person fares no differently from the sinner, and the one who swears an oath meets the same end as the one who fears to take an oath.
  - **After:** One fate meets everyone: the righteous and the wicked, the good, clean, and unclean, those who sacrifice and those who do not. The good fare like the sinner. The one who swears an oath fares like the one who fears one.

- **ECC 9:10** (`Sheol` hard lock preserved, `For ` / padding trimmed, 34w split):
  - **Before:** Whatever your hand finds to do, put all your strength into doing it, for there is no work, no planning, no knowledge, and no wisdom in Sheol, the realm toward which you are heading.
  - **After:** Whatever your hand finds to do, do it with all your strength. No work, planning, knowledge, or wisdom exists in Sheol, where you are heading.

- **ECC 12:13** (dignified conclusion preserved, filler trimmed, crisp cadence):
  - **Before:** Here is the conclusion of the whole matter, now that everything has been heard: fear God and obey his commandments, for this is the entire calling of every human being.
  - **After:** Here is the conclusion, now that all is heard: fear God and keep his commands. This sums up all humanity.

- **SNG 2:1** (floral metaphor sharpened to Hebrew `חֲבַצֶּלֶת הַשָּׁרוֹן` without bloat):
  - **Before:** I am only a wildflower blooming on the plain of Sharon,\na simple lily growing in the valleys.
  - **After:** I am a crocus of Sharon,\na lily of the valleys.

- **SNG 4:1–2** (imagery stripped of modernizing padding adjectives, exact `\n` parity, crisp poetry):
  - **Before (`4:1`):** You are so lovely, my darling—truly, so lovely!\nYour eyes shine like gentle doves behind your veil.\nYour dark hair cascades like a flock of goats\nflowing down the green slopes of Mount Gilead.
  - **After (`4:1`):** How lovely you are, my darling! How lovely!\nYour eyes are doves behind your veil.\nYour hair falls like a flock of goats\nstreaming down Mount Gilead.

- **SNG 8:6–7** (climactic hymn — `Sheol`, `flame of Yah`, and gendered `a man` restored & locked, filler `utterly` cut, exact `\n` parity):
  - **Before (`8:6`):** Place me like a seal over your heart,\nlike a signet seal upon your arm;\nfor love is as strong as death,\nits jealous devotion as unyielding as Sheol.\nIts sparks flash like bolts of fire,\na blazing flame of Yah.
  - **After (`8:6`):** Set me like a seal on your heart,\nlike a seal on your arm.\nLove is strong as death,\njealousy fierce as Sheol.\nIts sparks are bolts of fire,\na blazing flame of Yah.
  - **Before (`8:7`):** Raging waters can never extinguish love,\nnor can flooding rivers sweep it away.\nIf anyone tried to buy love with all the wealth of his estate,\npeople would treat him with utter contempt.
  - **After (`8:7`):** Mighty waters cannot quench love.\nRivers cannot sweep it away.\nIf a man gave all his house’s wealth for love,\nthey would only scorn him.

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter` (all 20 chapters):** **PASS — `0` errors, `0` warnings** on every chapter (`ECC 1–12`, `SNG 1–8`).
- **`verify_wisdom.py ECC`:** **PERFECT (0 errors, 0 warnings)** (`12` chapters, `222` verses, `auditor_model: 12/12`, `H3068=0, H3069=0, H3050=0`, `Poetry: 34`, `Sheol: 1/1`, `K/Q noted: 12/12 (12 pairs)`).
- **`verify_wisdom.py SNG`:** **PERFECT (0 errors, 0 warnings)** (`8` chapters, `117` verses, `auditor_model: 8/8`, `H3068=0, H3069=0, H3050=1`, `Poetry: 116`, `Sheol: 1/1`, `K/Q noted: 4/4 (4 pairs)`).
- **Divine Name Lock:** **PASS** (`0` `Yahweh`/`YHWH` in both zero-YHWH books; `1/1` poetic `Yah` preserved at `SNG 8:6`; **`0`** all-caps `LORD`).
- **Archaic `\bshall\b`:** **`0`**.
- **Contractions:** **`0`** (all poetry, philosophical prose, and lyrics dignified and uncontracted).
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`):** **`0`**.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`):** **`0`** (the regex match on `ECC 4:8` is the interrogative pronoun `“For whom am I working`).
- **Poetry `\n` Parity:** **`150/150` exact match** (`ECC` `34/34`, `SNG` `116/116`, `0` mismatches; `0` stray `\n` in prose verses).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **`0`** imbalances.
- **Straight ASCII quotes (`'`/`"`):** **`0`**.
- **Single brackets (`[...]`):** **`0`**.
- **Markdown italics (`*`/`_`):** **`0`**.
- **Unicode NFC Clean:** **`100%`** (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`ECC 0.91–2.50`**, **`SNG 1.17–2.75`** (strictly inside bounds on every verse; `ECC 9:4` raised from `0.82` to `1.06` during verification).
- **`WISDOM_glossary.json` Locks Verified:**
  - `ECC`: `H6953` (`the Teacher`) `7/7`, `H1892` (`vapor` / `vaporous` / `breath`) `30/30`, `H7469` (`chasing the wind`) `7/7`, `H7585` (`Sheol` at `9:10`) `1/1`, `H3504` (`gain` / `edge` / `excels` / `benefits`) `9/9`, `under the sun` preserved throughout.
  - `SNG`: `H7474` (`my darling`) `9/9`, `H3618` (`bride`) `6/6`, `H160` (`love`) `10/10`, `H8669` (`desire` at `7:11`) `1/1`, `H7585` (`Sheol` at `8:6`) `1/1`, `H3050` (`Yah` at `8:6`) `1/1`, gendered `a man` (`8:7`) and `My brothers` (`1:6`) preserved.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| ECC 1:2 | Fleeting breath, pure vapor! | הֲבֵל הֲבָלִים ... הַכֹּל הָבֶל | Vapor of vapors / Utter futility | `hebel` (`H1892`) literally means “vapor, warm breath”; `ODV` highlights transience and enigma while preserving the `1:2` / `12:8` inclusio. |
| ECC 2:25 | apart from me | חוּץ מִמֶּנִּי | apart from him | Preserves MT `מִמֶּנִּי` (“from me”); LXX/Syriac/some Hebrew MSS read `מִמֶּנּוּ` (“from him”, i.e., God). |
| ECC 3:11 | placed eternity in the human heart | גַּם אֶת־הָעֹלָם נָתַן בְּלִבָּם | placed obscurity / ignorance / the world in their heart | `ʿōlām` (`H5769`) normally means “eternity/age,” though context allows “obscurity” (cf. `עָלַם` “hide”) or “duration/world.” |
| ECC 7:27 | says the Teacher | אָמְרָה קֹהֶלֶת | says Qoheleth | MT preserves the rare feminine verb `אָמְרָה` with feminine-form participle `קֹהֶלֶת` (many editors emend to `אָמַר הַקֹּהֶלֶת`, as in `12:8`). |
| ECC 12:13 | This sums up all humanity | כִּי־זֶה כָּל־הָאָדָם | This is the whole duty of humanity | Literally “for this is all the human” — intentionally terse Hebrew encompassing both duty and wholeness. |
| SNG 2:1 | a crocus of Sharon | חֲבַצֶּלֶת הַשָּׁרוֹן | a rose / narcissus / wildflower of Sharon | Botanical identification of `ḥăbaṣṣelet` (`H2261`) is uncertain; `crocus` follows standard Semitic cognate evidence. |
| SNG 6:12 | chariots of my noble people | מַרְכְּבוֹת עַמִּי־נָדִיב | chariots of Ammi-nadib | Syntactically ambiguous between a common noun phrase (“noble people”) and a personal name (“Ammi-nadib”). |
| SNG 7:3 | Your waist is a rounded bowl | שָׁרְרֵךְ אַגַּן הַסַּהַר | Your navel is a rounded bowl | `šōr` (`H8270`) denotes “navel / umbilical cord” in Ezek 16:4 and Prov 3:8; cognate Arabic allows a euphemistic broader anatomical sense. |

---

## Note-vs.-ODV Flags

None. A full regex scan of all `exegetical_note` fields across `ECC 1–12` and `SNG 1–8` found `0` notes explicitly citing or quoting `ODV` / `Open Dynamic` wording (`SNG 7:8` uses the phrase “dynamic longing” descriptively for the speaker’s shift, not referencing the `ODV` tier).
