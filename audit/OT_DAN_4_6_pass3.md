# Pass 3 Two-Stage Blind Back-Translation & Final Certification Report — Daniel (`DAN`) Chapters 4–6

- **Scope:** `DAN 4–6` (`3` chapters, `93` MT verses, `1,674` Biblical Aramaic tokens)
- **Files Audited & Certified:**
  - `json/ot/DAN/ch_04.json` (`34` vv, `599` tokens, `2` poetic / `32` prose)
  - `json/ot/DAN/ch_05.json` (`30` vv, `524` tokens, `0` poetic / `30` prose)
  - `json/ot/DAN/ch_06.json` (`29` vv, `551` tokens, `2` poetic / `27` prose)
- **Certification Stamp Applied (`3/3` chapters, exact match):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Audit Status:** **CERTIFIED CLEAN — `4` surgical `ODV` edits applied (`ch_04`: `0`, `ch_05`: `2`, `ch_06`: `2`); `OAV`, `OLV`, and all `exegetical_note` fields passed cleanly untouched.**

---

## 1. Stage 1 — Blind English-Only Back-Translation & Flags

*(Executed strictly on English `analytical`, `literary`, and `dynamic` outputs prior to reading `data/ot/DAN/ch_04..06.json`, `Dan.xml`, `brief_DAN.md`, `glossary_major_prophets.json`, Swete CSV, or Pass 2A/2B reports.)*

### Blind Back-Translation Summary
- **`DAN 4` (`34` vv, EV `4:4–37`):** Royal proclamation by Nebuchadnezzar (1st-person vv. 1–15, narrative 3rd-person vv. 16, 25–30, returning to 1st-person vv. 31–34). After a frightening dream of an immense world-tree felled by a watcher/holy one while its iron-and-bronze-banded stump remains and a human mind is replaced with a beast’s for seven periods, Babylon’s wise men fail. Daniel/Belteshazzar interprets the dream as Nebuchadnezzar’s humbling and urges righteousness toward the oppressed. Twelve months later on the palace roof, Nebuchadnezzar boasts; a heavenly voice enforces the sentence immediately. At the end of those days his sanity returns, he delivers a poetic doxology to the Living One (4:31–32), is restored to his throne, and extols the King of heaven (4:34).
- **`DAN 5` (`30` vv):** Belshazzar hosts a thousand nobles and drinks from Jerusalem’s temple vessels while praising gods of gold, silver, bronze, iron, wood, and stone. Fingers of a human hand write on the plaster wall. Royal wise men fail; the queen recalls Daniel, whom Nebuchadnezzar had elevated. Refusing rewards, Daniel indicts Belshazzar using Nebuchadnezzar’s humbling and deciphers *Mene, Mene, Tekel, and Parsin* / *Peres*. Daniel is robed in purple as third ruler; Belshazzar is slain that night.
- **`DAN 6` (`29` vv, EV `5:31–6:28`):** Darius the Mede (62) appoints 120 satraps and 3 chief officials, including Daniel. Unable to find administrative fault in Daniel, jealous rivals secure an unalterable Medo-Persian 30-day ban on petitioning any god or human besides Darius. Daniel continues praying three times daily toward Jerusalem; denounced, he is reluctantly thrown into the lions’ den sealed with a stone and signet rings. After a sleepless fast, Darius rushes at dawn and hears Daniel proclaim that God’s angel shut the lions’ mouths. Daniel emerges unharmed; his accusers and their families are cast in and crushed. Darius issues a universal decree containing a poetic doxology (6:27–28). Daniel prospers under Darius and Cyrus the Persian.

### Key Stage 1 Blind Flags (All Adjudicated in Stage 2)
1. **`4:6` (`OAV`/`OLV` vs. `ODV`):** `OAV`/`OLV` ask Daniel to *tell* the visions themselves (which the king proceeds to recount in v. 7), whereas `ODV` reads `Listen to the vision`.
2. **`4:12`:** Intentional pronoun shift (`its roots` → `let him be drenched`) and `beast` (sg., `OAV`) vs. `beasts` (pl., `OLV`/`ODV`).
3. **`4:13`:** `heart` (`OAV`) vs. `mind` (`OLV`/`ODV`), and `seven periods-of-time` vs. `cycles of time` / `full periods`.
4. **`4:16, 19, 20, 21, 24, 26, 30, 32, 33`:** Check `כְּשָׁעָה` (`moment`), `OAV` `you [are] it` (`4:19`), `And as-for-that` (`4:20`), `confronts` vs. `come upon` (`4:21`), Aramaic gapping (`4:24`), `roof` explicitation (`4:26`), `feathers`/`claws` (`4:30`), `strike against his hand` (`4:32`), and `OAV` inverted word order (`4:33`).
5. **`5:2, 3, 23` (`ODV` lexical inconsistency):** `ODV` cycled through `cups` (`5:2`), `vessels` (`5:3`), and `goblets` (`5:23`) for the same sacred temple items.
6. **`5:2, 11, 13, 18, 22` (`ODV`):** `predecessor`/`successor` vs. `father`/`son` in `OAV`/`OLV`.
7. **`5:5, 6, 11, 16, 18, 20, 25–28`:** Check `palm of the hand` (`5:5`), `knots of his loins` (`5:6`), dangling `your father, O king—` (`5:11`), `interpret signs` (`5:16` `ODV`), casus pendens (`5:18`), impersonal `they removed` (`5:20`), and `Parsin`/`Peres` (`5:25–28`).
8. **`6:1` (`OLV` vs. `ODV`):** `OLV` rendered `at roughly sixty-two years of age` while `ODV` omitted the approximation (`at the age of sixty-two`).
9. **`6:14, 17, 18, 19, 20, 23, 25, 27, 28, 29`:** Check `to his God` (`6:14` `ODV`), optative `may he deliver` (`6:17`), `one stone` (`6:18`), `diversions`/`entertainment` (`6:19`), `harm` echo (`6:23` `OLV`), `mouth` sg. vs. `mouths` pl. (`6:23`), `wives and children` order (`6:25` `ODV`), formal `hereby` (`6:27` `ODV`), and `rescues and delivers` verb order swap (`6:28` `OLV`).

---

## 2. Stage 2 — Source-Verified Adjudication & Surgical Edits Applied

### Itemized Surgical Edits Applied (`4` total)

| # | File & Ref | Tier | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `ch_05.json` (`DAN 5:2`) | `ODV` | `the gold and silver cups` | `the gold and silver vessels` | `מָאנֵי` (`H3984`): unifies `ODV` with `5:3` (`gold vessels`) and reflects sacred temple vessels, not merely drinking cups. |
| 2 | `ch_05.json` (`DAN 5:23`) | `ODV` | `the goblets from his temple` | `the vessels from his temple` | `וּלְמָאנַיָּא` (`H3984`): unifies `ODV` across `5:2, 5:3, 5:23` with `OAV`/`OLV` (`vessels`). |
| 3 | `ch_06.json` (`DAN 6:1`) | `ODV` | `at the age of sixty-two.` | `at about the age of sixty-two.` | `כְּבַר שְׁנִין שִׁתִּין וְתַרְתֵּין`: preserves the Aramaic approximative preposition `כְּ` (aligning with `OLV` `roughly`). |
| 4 | `ch_06.json` (`DAN 6:27`) | `ODV` | `I hereby order that throughout every part of my empire,` | `I now decree that throughout every part of my empire,` | `שִׂים טְעֵם` (`H2942`): aligns `ODV` with the glossary lock `decree` (`OAV`/`OLV`) and clears formal/archaism scanner hit `hereby`. |

### Key Stage 1 Flags Retained Intentionally (Source-Verified)
- **`4:6` (`OAV`/`OLV`):** Literal `אֱמַר` (*tell*) preserved in `OAV`/`OLV`; `ODV` (`Listen to the vision`) harmonizes cleanly with `Dat 4:6` (`ἄκουσον`) and narrative flow into v. 7.
- **`4:12, 13, 16, 19, 20, 24, 26, 30, 32, 33`:** Verified faithful to Aramaic syntax, idioms (`בִּרְכוֹהִי`, `כְּשָׁעָה`, `מְהַלֵּךְ` on flat palace roof, `יְמַחֵא בִידֵהּ`), and deliberate gapping; `OLV`/`ODV` maintain crisp clean-room English without `[...]`.
- **`5:2, 11, 13, 18, 22` (`ODV` `predecessor`/`successor`):** Documented dynamic clarification of dynastic `אֲבוּהִי`/`בְּרֵהּ` (`Nebuchadnezzar` → `Belshazzar`).
- **`5:6, 12, 16` (`OLV` `knots`):** Preserves the intentional Aramaic `קִטְרֵי`/`קִטְרִין` (`H7001`) pun.
- **`6:23` (`OLV` `harm` / `OAV` `mouth` sg.):** `OLV` preserves `חַבְּלוּנִי`/`חֲבוּלָה` wordplay; `OAV` preserves distributive singular `פֻּם אַרְיָוָתָא`.
- **`6:25` (`ODV` `wives and children`):** Idiomatic English ordering; `OAV`/`OLV` retain exact MT order (`children, and their wives`).
- **`6:28` (`OLV` `rescues and delivers ... rescued`):** Deliberately mirrors `שְׁזַב` (`H7804`) bis as verified in Pass 2B. `OAV` preserves exact Aramaic order (`delivers and rescues ... delivered`).
- **`Swete Dan` (OG) vs. `Dat` (Th) Spot-Check (`01-Swete_word_with_punctuations.csv`):** Verified directly for `Dan/Dat 4:6` (OG empty / Th `33w`), `4:33` (OG `15w` / Th `45w`), `5:3` (OG `6w` / Th `37w`), `5:31` (OG `8w` *Artaxerxes* / Th `11w` *Darius, 62*), `6:26–28` (OG `30/27/24w` / Th `43/22/14w`).

---

## 3. Quantitative Locks, Pass 2A Preservation & K/Q Verification

| Check | Verified Value | Status |
|---|---|---|
| Total Tokens (`DAN 4–6`) | `1,674` Biblical Aramaic tokens (`93` vv) | **PASS** |
| `H3068` / `H3069` / `H3050` | **`0` / `0` / `0`** (`0` `YHWH` / `Yahweh` / `LORD`) | **PASS** |
| `H426` (`אֱלָהּ`) / `H5943` (`עִלָּאָה`) | **`26`** / **`7`** | **PASS** |
| Other Aramaic Glossary Locks | `H7328=1`, `H6591=17`, `H4437=30`, `H7985=5`, `H5957=6`, `H1882=4`, `H2942=3`, `H6600=1`, `H5894=3`, `H6922=7`, `H2423=9`, `H2376=4`, `H606=15` | **PASS** |
| Masoretic *Ketiv/Qere* | **`33` vv / `52/52` pairs** matched pointed NFC inside `exegetical_note` (`0` missing; book-wide `80/80 (116 pairs)`) | **PASS** |
| Structure & Poetic Parity | **`89` prose (`0` `\n`) + `4` poetic (`4:31–32` [3/3/3, 3/3/3]; `6:27–28` [3/3/3, 2/2/2])**, exact `\n` parity across 3 tiers | **PASS** |
| All `6/6` Pass 2A Fixes Intact | `4:13` (`hence ‘mind’ (parallel to`), `4:33` (`two Hophal perfects—הָתְקְנַת` + `fifteen words`), `5:3` (`six words`), `5:11` (`H5094` distribution note), `5:27` (`Ps 62:10 [EV 62:9]`) | **6/6 VERBATIM** |

---

## 4. Typography, Hygiene & Post-Stamp Certification Gate Results

- **Quotes:** `0` straight ASCII quotes (`'`/`"`); `100%` balanced curly double quotes (`“`/`”`) across all `9` chapter×tier streams (`DAN 4`: `6/6` each; `DAN 5`: `4/4, 4/4, 6/6`; `DAN 6`: `10/10` each); `100%` balanced curly single quotes (`‘`/`’`) across all `9` streams accounting for apostrophes and plural possessives.
- **Bans & Clean-Room Hygiene:** `0` `LORD`, `0` `behold`, `0` `shall`, `0` contractions, `0` single `[...]` in `OLV`/`ODV`; `0` archaicisms (`hereby` eliminated in `6:27` `ODV`); `0` doubled words; `0` stray `*`/`_`; `0` ASCII `->`; `0` meta-language (`4:16` `prompt` verified ordinary English noun), `0` bare OXIA codepoints, `0` stray `.` after `;`/`·` in `exegetical_note`.
- **Word Ratios (`93 × 3 = 279` strings):** ALL inside `[0.85, 4.20]` (`min=1.00` at `5:13` `ODV`, `max=2.67` at `4:2` `ODV`; edited verses: `5:2` `ODV=1.77`, `5:23` `ODV=1.88`, `6:1` `ODV=1.62`, `6:27` `ODV=1.45`).
- **`export_bible.audit_ot_chapter("DAN", ch, src, tr)` (post-stamp):**
  - `DAN 4`: **`([], [])`** | `auditor_exact_match=True`
  - `DAN 5`: **`([], [])`** | `auditor_exact_match=True`
  - `DAN 6`: **`([], [])`** | `auditor_exact_match=True`
- **`verify_major_prophets.py DAN` (filtered to `DAN 4–6`, post-stamp):**
  - **`0` errors, `0` warnings, `auditor_ok=3/3`**
  - Book-wide progress: `Chapters: 12 | Verses: 357 | auditor_model: 6/12` (only `DAN 7–12` remain unstamped) | `Divine Name tokens: H3068=8, H3069=0, H3050=0 | OAV YHWH=8, OLV Yahweh=8, ODV Yahweh=8` | `Poetry: 18 | Sheol: 0/0 | K/Q noted: 80/80 (116 pairs)`.
