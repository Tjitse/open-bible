# Pass 2A Fidelity & Lexical Audit Report — Joshua 5–8 (`JOS 5–8`)

- **Corpus:** Open Bible Clean-Room Old Testament — Book 6: Joshua (`JOS`), Batch 2 (`ch_05`–`ch_08`)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/JOS/brief_JOS.md`, `data/ot/glossary_historical.json` (183 locked entries)
- **Scope Audited:** `103` verses | `1,872` WLC/OSHB Hebrew tokens (`ch_05`: 15 vv / 288 tok; `ch_06`: 27 vv / 474 tok; `ch_07`: 26 vv / 494 tok; `ch_08`: 35 vv / 616 tok)
- **Pass Stage:** Pass 2A (Fidelity & Lexical Audit) — `auditor_model` intentionally preserved as `""` (reserved for Pass 3 sign-off)
- **Translator Model Draft:** `Gemini Neon (XHigh)`
- **Files Modified (Surgical Edits Only):**
  - `json/ot/JOS/ch_05.json` (`1` edit)
  - `json/ot/JOS/ch_06.json` (`2` edits)
  - `json/ot/JOS/ch_07.json` (`2` edits)
  - `json/ot/JOS/ch_08.json` (`2` edits)
- **Boundary Integrity:** Zero edits to `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS/ch_01..04.json`, `JOS/ch_09..24.json`, `JDG`, `data/nt/`, or `translations/nt/`.

---

## 1. Executive Verdict & Automated Verification Gate

**PASS — 0 errors, 0 warnings across all 4 chapters (`export_bible.audit_ot_chapter`).**

The `Gemini Neon (XHigh)` Pass 1 draft exhibited exceptionally high fidelity to WLC morphology, locked glossary vocabulary, Swete LXX apparatus accuracy, *Ketiv/Qere* compliance, and strict Qumran extant bounds. Word-by-word adversarial auditing of all 103 verses surfaced **7 targeted surgical improvements** (6 primary-tier fidelity/clean-room fixes and 1 synchronized `exegetical_note` update), all applied directly to `ch_05.json`–`ch_08.json` and re-verified cleanly.

| Chapter | Verses | WLC Tokens | `H3068` | `H3069` | `OAV` (`YHWH`) | `OLV` (`Yahweh`) | `ODV` (`Yahweh`) | All-Caps `LORD` | `is_poetry` / `\n` | `auditor_model` | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_05`** | 15 | 288 | 8 | 0 | 8 | 8 | 8 | 0 | 0 / 0 | `""` | **0 err / 0 warn** |
| **`ch_06`** | 27 | 474 | 16 | 0 | 16 | 16 | 16 | 0 | 0 / 0 | `""` | **0 err / 0 warn** |
| **`ch_07`** | 26 | 494 | 13 | **1** (`7:7`) | 14 | 14 | 14 | 0 | 0 / 0 | `""` | **0 err / 0 warn** |
| **`ch_08`** | 35 | 616 | 10 | 0 | 10 | 10 | 10 | 0 | 0 / 0 | `""` | **0 err / 0 warn** |
| **TOTAL** | **103** | **1,872** | **47** | **1** | **48** | **48** | **48** | **0** | **0 / 0** | **`""`** | **0 err / 0 warn** |

- **Length Ratio Range (all 309 tier strings):** `min = 1.00` (`5:2 dynamic`) | `max = 2.73` (`7:14 analytical`) — cleanly inside `[0.85, 4.20]`.
- **Prose & Formatting Hygiene:** `0` straight ASCII quotes; `100%` balanced curly quotes and **verified stack-balanced nested quotes** across all 12 chapter-tier streams (`ch_05`: 12/12/14; `ch_06`: 16/16/16; `ch_07`: 18/18/18; `ch_08`: 8/8/8); `0` stray markdown `*`/`_` in notes; `0` single `[...]` in `OLV`/`ODV`; `0` `shall` or contractions in `ODV`; `0` double spaces, control chars, or UK spellings; `0` commercial translation/lexicon names cited in notes.

---

## 2. Itemized Surgical Edits Applied (`7` Edits Across `6` Verses)

| # | Ref | Field | Category | Before | After | Rationale (Source / Charter) |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | **`JOS 5:14`** | `literary` (`OLV`) | Formal-equivalence tightness | `...and bowed down in reverence, and he said to him...` | `...and bowed down, and he said to him...` | Hebrew `וַיִּשְׁתָּחוּ` (`H7812`) has no explicit qualifier `in reverence`; keeps `OLV` formally tight while retaining idiomatic `in reverence` in `ODV`. |
| 2 | **`JOS 6:5`** | `dynamic` (`ODV`) | Lexical precision (`H7782`) | `...and you hear that trumpet call,` | `...and you hear that horn blast,` | `הַשּׁוֹפָר` (`H7782`) is the *ram’s horn*, distinct from silver trumpet (`חֲצֹצְרָה`, `H2689`); eliminates terminology conflation. |
| 3 | **`JOS 6:25`** | `dynamic` (`ODV`) | Verb person/number fidelity (`3fs`) | `...and her family has lived among the Israelites to this day—all because she hid...` | `...and she has lived among the Israelites to this day—all because she hid...` | `וַתֵּשֶׁב` is `3fs` (*and **she** dwelt/lived*); preserves Rahab’s personal subject concord alongside `OAV`/`OLV` (and cf. Matt 1:5). |
| 4 | **`JOS 7:25`** | `dynamic` (`ODV`) | MT clause order & clean-room originality | `Then all Israel stoned him to death, and after stoning the rest as well, they burned them all with fire.` | `All Israel stoned him, then burned them with fire and pelted them with stones.` | Fixes two defects: (a) draft reversed MT’s burning → second stoning order (`וַיִּרְגְּמוּ אֹתוֹ ... וַיִּשְׂרְפוּ אֹתָם בָּאֵשׁ וַיִּסְקְלוּ אֹתָם בָּאֲבָנִים`); (b) phrasing echoed a commercial translation (*"after they had stoned the rest, they burned them"*). Revised line restores exact MT sequence cleanly and originally. |
| 5 | **`JOS 7:25`** | `exegetical_note` | Apparatus sync | `OAV/OLV preserve MT’s exact clause order transparently while ODV clarifies the sequence naturally.` | `All three tiers preserve MT’s exact clause order transparently.` | Synchronizes note with edit #4 above. |
| 6 | **`JOS 8:16`** | `dynamic` (`ODV`) | Semantic fidelity (`כָּל־הָעָם`) | `Every able-bodied man in Ai was called out to chase them,` | `All the people in Ai were called out to chase them,` | Removes unattested narrowing `able-bodied man` where MT reads `כָּל־הָעָם אֲשֶׁר בָּעַי` (*all the people who were in Ai*, *Qere*). |
| 7 | **`JOS 8:24`** | `dynamic` (`ODV`) | Lexical fidelity (`יֹשְׁבֵי הָעַי`) | `Once Israel had finished slaughtering all the fighters of Ai in the open fields...` | `Once Israel had finished slaughtering all the inhabitants of Ai in the open fields...` | `יֹשְׁבֵי הָעַי` (`H3427`) means *inhabitants/residents*, NOT solely *fighters* (confirmed by `8:25` *both men and women* and `8:26` *all the inhabitants of Ai*). |

---

## 3. Pass 2A Verification Checklist Breakdown

### 3.1 Divine Name, Sole `H3069`, `H136`, and `H430` Locks
- **`H3068` (`47×` exact):** `ch_05`: `1, 2, 6 (3×), 9, 14, 15` (`8`); `ch_06`: `2, 6, 7, 8 (2×), 11, 12, 13 (2×), 16, 17, 19 (2×), 24, 26, 27` (`16`); `ch_07`: `1, 6, 10, 13, 14 (3×), 15, 19, 20, 23, 25, 26` (`13`); `ch_08`: `1, 7, 8, 18, 27, 30, 31 (2×), 33 (2×)` (`10`). Every occurrence rendered `YHWH` (`OAV`) and `Yahweh` (`OLV`/`ODV`). Zero all-caps `LORD`.
- **Sole `H3069` (`7:7#4–5`, `אֲדֹנָי יְהוִה`):**
  - `OAV`: `Lord YHWH` — verified exact.
  - `OLV`: `Lord Yahweh` — verified exact.
  - `ODV`: `Sovereign Yahweh` — verified exact.
  - `exegetical_note` documents Masoretic *Qere Perpetuum* (`ʾĕlōhîm` pointing to avoid `ʾădōnāy ʾădōnāy`).
- **`H136` standalone (`5:14`, `7:8`):** `5:14#19` (`אֲדֹנִי`) = `my lord` across all 3 tiers; `7:8#2` (`בִּי אֲדֹנָי`) = `Lord` across all 3 tiers.
- **`H430` (`5×` exact, ALL capitalized `God`):** `7:13#12`, `7:19#10`, `7:20#10`, `8:7#9`, `8:30#6`. (`0× H410` in `JOS 5–8`.)
- **`5:14–15` Commander & `EXO 3:5` Echo:** Verified exact (`commander of [the] host [army] of YHWH` / `Yahweh’s army`, initial emphatic `No!` preserved, `שַׁל` `H5394` *slip off / take off* echoing `EXO 3:5`, singular `sandal`/`foot` preserved in `OAV`/`OLV`, smoothed to plural in `ODV` and noted).

### 3.2 Morphology, OSHB Mis-Tags & Auto-Gloss Traps
Every known OSHB trap in `JOS 5–8` was verified directly against `data/ot/JOS/ch_05..08.json` and the 3 translation tiers:
- **`7:1#19` `אַף` (`H639/HTa` mis-tag):** Correctly rendered `anger` across all 3 tiers and documented in `exegetical_note` (inclusio with `7:26` `מֵחֲרוֹן אַפּוֹ`).
- **`7:10#6` `לָךְ` (`HR/Sp2fs` mis-tag):** Correctly parsed and rendered as pausal `2ms` masculine addressed to Joshua (`Arise for yourself!` in `OAV`); confirmed as the sole `Sp2fs` tag in `JOS 5–8`.
- **Auto-gloss overrides verified:** `5:12#2,12` `מָן` (`H4478`, *manna*, not `What`); `5:13#6` `עֵינָיו` (`H5869`, *eyes*, not `spring`); `5:13#23` `לְצָרֵינוּ` (`H6862`, *adversaries*, not `pebble`); `6:11#11` `וַיָּלִינוּ` & `8:9#14` `וַיָּלֶן` (`H3885a`, *lodge / spend the night*, not `murmur`); `6:22#3, 6:23#3, 6:25#26, 7:2#17,22` (`H7270`, *spy out*, not `slander`); `7:3#12` `אוֹ` (`H176`, *or*, not `desire`); `7:20#1` `וַיַּעַן` (`H6030`, *answered*, not `dwell`); `8:17#12` `וַיַּעַזְבוּ` (`H5800a`, *left*, not `restore`); `8:23#5` `חָי` (`H2416a`, *alive*, not `kinsfolk`); plus `קוּם` (`H6965`, not `Leb Qamay`), `בַּיִת` (`H1004`, not `between`), `מִדְבָּר` (`H4057`, not `mouth`), and `עַל` (`H5921`, not `forasmuch as`).
- **Locked Glossary Claims Audit:** Every single `"locked ... (Hxxxx)"` citation inside all 103 `exegetical_note` fields was programmatically verified against `glossary_historical.json` (`186` indexed Strong’s IDs) — **0 invalid claims**. Every `H2764` (`חֵרֶם`, 12× in `6:17–18; 7:1, 11–13, 15`) and `H2763` (`חָרַם`, 3× in `6:18, 21; 8:26`) occurrence verified aligned to locked glossary renderings.

### 3.3 *Ketiv/Qere* Hard Lock (`8 / 8` Verified)
| # | Ref | *Ketiv* (data) | *Qere* (data) | Primary Tiers Follow *Qere*? | Note Mentions Both? |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **`5:1`** | `עברנו` | `עָבְרָם` | YES (`their crossing-over` / `they crossed over`) | YES |
| 2 | **`6:5`** | `בשמעכם` | `כְּשָׁמְעֲכֶם` | YES (`when you hear` / `as soon as you hear`) | YES |
| 3 | **`6:7`** | `ויאמרו` | `וַיֹּאמֶר` | YES (`And he said` / `Then he instructed`) | YES |
| 4 | **`6:9`** | `תקעו` | `תֹּקְעֵי` | YES (`blowers of` / `who blew` / `who were blowing`) | YES |
| 5 | **`6:13`** | `הולך` | `הָלוֹךְ` | YES (`going-continually` / `steadily onward` / `steadily`) | YES |
| 6 | **`7:21`** | `ואראה` | `וָאֵרֶא` | YES (`when I saw`) | YES |
| 7 | **`8:11`** | `בינו` | `בֵּינָיו` | YES (`between him and Ai` / `separating them from Ai`) | YES |
| 8 | **`8:16`** | `בעיר` | `בָּעַי` | YES (`in Ai`) | YES |

### 3.4 Missing-LXX Map & `ch_09` `9:3–8` Verification
- **`8:13` (`has_lxx_text: false`):** Explicitly documented as omitted in Swete LXX (`B`) and extant in `4QJoshᵃ` (`4Q47`).
- **`8:26` (`has_lxx_text: false`):** Explicitly documented as omitted in Swete LXX (`B`) with zero Qumran fragments surviving.
- **`8:30–35` (`has_lxx_text: false` in `ch_08`):** Every verse explicitly notes its relocation in Swete LXX (`B`) to `9:3–8` (`ch_09.json`), and **all 7 Greek phrase quotations across `8:30–35` were verified verbatim** against `data/ot/JOS/ch_09.json` `9:3–8`:
  - `8:30` ↔ `9:3`: `Τότε οἰκοδόμησεν Ἰησοῦς θυσιαστήριον Κυρίῳ τῷ θεῷ Ἰσραὴλ ἐν ὄρει Γαιβάλ` — exact match.
  - `8:31` ↔ `9:4`: `θυσιαστήριον λίθων ὁλοκλήρων ἐφ᾽ οὓς οὐκ ἐπεβλήθη σίδηρος· καὶ ἀνεβίβασεν ἐκεῖ ὁλοκαυτώματα Κυρίῳ, θυσίαν σωτηρίου` — exact match.
  - `8:32` ↔ `9:5`: `τὸ δευτερονόμιον, νόμον Μωυσῆ` — exact match.
  - `8:33` ↔ `9:6`: `ἥμισυ πλησίον ὄρους Γαριζείν, καὶ οἳ ἦσαν ἥμισυ πλησίον ὄρους Γαιβάλ` — exact match.
  - `8:34` ↔ `9:7`: `καὶ μετὰ ταῦτα οὕτως ἀνέγνω Ἰησοῦς πάντα τὰ ῥήματα τοῦ νόμου τούτου, τὰς εὐλογίας καὶ τὰς κατάρας` — exact match.
  - `8:35` ↔ `9:8`: `εἰς τὰ ὦτα πάσης ἐκκλησίας υἱῶν Ἰσραήλ, τοῖς ἀνδράσιν καὶ ταῖς γυναιξὶν καὶ τοῖς παιδίοις, καὶ τοῖς προσηλύτοις` — exact match.
- All Greek quotations in `ch_05`, `ch_06`, `ch_07`, and `ch_08:1–29` were likewise verified against `data/ot/JOS/ch_05..08.json` (only standard citation-form final acute/grave accent differences in `5:1, 7:1, 7:5, 8:17`; zero substantive misquotes).

### 3.5 Strict Qumran / DSS Bounds (`DJD XIV`)
- **`4QJoshᵃ` (`4Q47`, DJD XIV):** Cited ONLY within verified extant bounds: `8:34–35` (placed immediately before `5:2–7`), `5:2–7`, `6:5–10`, `7:12–17`, and `8:3–14, 18`. Every boundary note explicitly confirms zero Qumran fragments outside those ranges.
- **`4QJoshᵇ` (`4Q48`), `XJosh` / MS 2713, `DSS F.154`:** **0 citations** across all 103 verses.

### 3.6 Token Index Cross-Check
All `#N` token-index citations across all 103 `exegetical_note` fields (`45` distinct references checked, including all `Ketiv/Qere`, `H3068`, `H3069`, `H136`, `H639`, `Sp2fs`, and auto-gloss override tokens) matched `data/ot/JOS/ch_05..08.json` **100%**.

---

## 4. Handoff to Pass 2B / Pass 3
`JOS 5–8` (`ch_05.json`–`ch_08.json`) is **Pass 2A Cleared**: `103` verses, `1,872` tokens, `47 H3068 + 1 H3069 = 48/48/48`, `8/8` *Ketiv/Qere* hard-locked, `8/8` missing-LXX verses transparently documented with verified `ch_09` `9:3–8` parallels, strict `4QJoshᵃ` bounds enforced, `0 errors / 0 warnings` from `export_bible.audit_ot_chapter`, and `auditor_model` left as `""` for Pass 3 final stamp.
