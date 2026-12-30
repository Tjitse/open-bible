# Pass 2A Fidelity & Lexical Audit Report — Joshua 16–20 (`JOS 16–20`)

> **Scope:** `json/ot/JOS/ch_16.json` through `ch_20.json` (**5 chapters, 116 verses, 1,522 WLC/OSHB tokens**)
> **Stage:** Pass 2A Fidelity & Lexical Audit (`auditor_model` left `""` for Pass 3 stamp)
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/JOS/brief_JOS.md`, and `data/ot/glossary_historical.json` (183 locked entries)
> **Final Gate:** `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` for `c in (16, 17, 18, 19, 20)` → **`0 errors, 0 warnings`** on all 5 chapters.

---

## 1. Executive Summary & Quantitative Scorecard

Every verse and token across `JOS 16–20` was audited directly against WLC/OSHB source JSON (`data/ot/JOS/ch_16..20.json`), Swete Septuagint (`lxx_text`), verified Qumran scroll bounds (`DJD XIV`), and the 183-entry `glossary_historical.json`. Primary translation tiers (`OAV`, `OLV`, `ODV`) required **zero** substantive corrections—all **17 itemized surgical edits** (`16` `edit_file` replacements) were applied exclusively to `exegetical_note` fields (Hebrew vocalization/dagesh precision, referent correction, Swete LXX completeness, internal filename removal, and scholarly tone tightening).

| Ch | Verses | WLC Tokens | WLC Para. Starts | Pericope Match | `H3068` (`src/OAV/OLV/ODV`) | `H430` (`God`) | `H5945` (*Upper*) | K/Q (`vv` / `pairs`) | Missing LXX | Ratios (`OAV / OLV / ODV`) | Audit (`err/warn`) | `auditor_model` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`16`** | 10 | 123 | 1 (`1`) | ✅ | `0/0/0/0` | 0 | **1** (`16:5#15`) | 1 / 1 | 0 | `1.96 / 2.07 / 2.07` | `0 / 0` | `""` |
| **`17`** | 18 | 337 | 2 (`1, 14`) | ✅ | `3/3/3/3` | 0 | 0 | 0 / 0 | 0 | `1.96 / 1.83 / 1.77` | `0 / 0` | `""` |
| **`18`** | 28 | 405 | 2 (`1, 11`) | ✅ | `6/6/6/6` | **2** (`18:3, 6`) | 0 | 4 / **5** (`18:19`) | 0 | `1.83 / 1.71 / 1.71` | `0 / 0` | `""` |
| **`19`** | 51 | 485 | 7 (`1,10,17,24,32,40,49`) | ✅ | `2/2/2/2` | 0 | 0 | 2 / 2 | 0 | `1.85 / 1.73 / 1.66` | `0 / 0` | `""` |
| **`20`** | 9 | 172 | 1 (`1`) | ✅ | `1/1/1/1` | 0 | 0 | 1 / 1 | **3** (`20:4–6`) | `1.88 / 1.74 / 1.71` | `0 / 0` | `""` |
| **TOTAL** | **116** | **1,522** | **13** | **5/5** | **`12/12/12/12`** | **2** | **1** | **8 vv / 9 pairs** | **3** | **All vv ∈ `[0.86, 3.25]`** | **`0 / 0`** | **`""`** |

---

## 2. Itemized Surgical Edits Applied (`17` Edits / `16` Replacements Across `5` Files)

All edits are limited to `exegetical_note` fields; primary tiers (`analytical`, `literary`, `dynamic`), `pericopes`, `is_poetry`, and `auditor_model` were preserved untouched.

| # | File | Ref | Category | Before | After | Rationale |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | `ch_16.json` | **`16:1`** | Hebrew Pointing | `joins לֻוְזָה from v. 2` | `joins לוּזָה from v. 2` | Fixes erroneous vocalization; matches WLC `16:2#4` (`לוּזָה`). |
| 2 | `ch_16.json` | **`16:5`** | Referent Precision | `Both verses reflect a compressed archival boundary list:` | `This verse reflects a compressed archival boundary list:` | `16:5` note refers solely to `16:5` (leftover plural phrasing). |
| 3 | `ch_17.json` | **`17:17`** | Apparatus Hygiene | `(matching brief_JOS.md §5.1)` | *(removed)* | Removes internal pipeline filename reference from public-facing apparatus. |
| 4 | `ch_17.json` | **`17:17`** | Scholarly Tone | `the hilarious homograph automated gloss ‘chameleon’` | `the erroneous homograph automated gloss ‘chameleon’` | Tightens informal diction to neutral scholarly register. |
| 5 | `ch_17.json` | **`17:18`** | Apparatus Hygiene | `(strictly translated 2ms per brief_JOS.md §5.1)` | `(strictly translated as masculine 2ms)` | Removes internal pipeline filename reference from public-facing apparatus. |
| 6 | `ch_18.json` | **`18:5`** | Hebrew Dagesh | `(3) בֵית (H1004, ‘house’)` | `(3) בֵּית (H1004, ‘house’)` | Adds standard standalone begadkefat dagesh (`בֵּית` vs. prefixed `וּבֵית`). |
| 7 | `ch_18.json` | **`18:10`** | Hebrew Pointing | `מַחְלֹקֶת H4256` | `מַחֲלֹקֶת H4256` | Matches standard Masoretic absolute singular `maḥălōqet` (hateph-patach). |
| 8 | `ch_18.json` | **`18:27`** | Hebrew Dagesh | `and תַרְאֲלָה H8634` | `and תַּרְאֲלָה H8634` | Adds standard standalone begadkefat dagesh (matches `brief_JOS`/WLC lexicon). |
| 9 | `ch_19.json` | **`19:3`** | Hebrew Dagesh | `Balah (בָלָה, H1088` | `Balah (בָּלָה, H1088` | Adds standard standalone begadkefat dagesh (vs. prefixed `וּבָלָה`). |
| 10 | `ch_19.json` | **`19:4`** | Hebrew Dagesh | `Bethul (בְתוּל, H1329` | `Bethul (בְּתוּל, H1329` | Adds standard standalone begadkefat dagesh (vs. prefixed `וּבְתוּל`). |
| 11 | `ch_19.json` | **`19:11`** | Hebrew Dagesh | `Dabbesheth (דַבָּשֶׁת, H1708` | `Dabbesheth (דַּבָּשֶׁת, H1708` | Adds standard standalone begadkefat dagesh (vs. prefixed `בְּדַבָּשֶׁת`). |
| 12 | `ch_19.json` | **`19:25`** | Hebrew Dagesh | `Beten (בֶטֶן, H991` | `Beten (בֶּטֶן, H991` | Adds standard standalone begadkefat dagesh (vs. prefixed `וָבֶטֶן`). |
| 13 | `ch_19.json` | **`19:44`** | Hebrew Dagesh | `Baalath (בַעֲלָת, H1191` | `Baalath (בַּעֲלָת, H1191` | Adds standard standalone begadkefat dagesh (vs. prefixed `וּבַעֲלָת`). |
| 14 | `ch_19.json` | **`19:45`** | Hebrew Dagesh | `Gath-rimmon (גַת־רִמּוֹן, H1667` | `Gath-rimmon (גַּת־רִמּוֹן, H1667` | Adds standard standalone begadkefat dagesh (vs. prefixed `וְגַת`). |
| 15 | `ch_19.json` | **`19:47`** | Scholarly Tone | `the grotesque homograph automated gloss ‘use as food; eat’` | `the erroneous homograph automated gloss ‘use as food; eat’` | Tightens colloquial diction to neutral scholarly register. |
| 16 | `ch_19.json` | **`19:51`** | Hebrew Dagesh | `גוֹרָל (‘lot,’ H1486)` | `גּוֹרָל (‘lot,’ H1486)` | Adds standard standalone begadkefat dagesh (vs. prefixed `בְּגוֹרָל`). |
| 17 | `ch_20.json` | **`20:8`** | LXX Apparatus | *(appended after `3×).`)* | `Swete LXX omits יְרִיחוֹ מִזְרָחָה (‘at Jericho eastward’) and reads singular ἔδωκεν (‘he [Joshua] gave’) vs. MT plural נָתְנוּ (‘they gave’).` | Completes direct Swete LXX comparison verified against `data/ot/JOS/ch_20.json`. |

*(Total changes: **`17` itemized edits** delivered in `16` `edit_file` replacements across `5` files — `ch_16`: 2, `ch_17`: 2 [`17:17` held 2 changes in one replacement, `17:18` held 1], `ch_18`: 3, `ch_19`: 8, `ch_20`: 1.)*

---

## 3. Pass 2A Checklist Verification

### 3.1 Morphology, Geography, Toponyms & Clause Fidelity
- **`16:5` `H5945` (`עֶלְיוֹן`):** Rendered strictly as **`Upper Beth-horon`** across all three tiers (`OAV`, `OLV`, `ODV`), paired with `Lower Beth-horon` (`16:3`, `18:13`), NEVER *Most High*. Apparatus explicitly documents Swete LXX `Βαιθωρὼν τὴν ἄνω`.
- **`17:17–18` `Sp2fs` Pausal `2ms` Mis-Tags:** Confirmed exact OSHB mis-tags `17:17#14` `לָךְ` and `17:18#4` `לָּךְ` — all primary tiers faithfully render masculine `2ms` addressing collective `בֵּית יוֹסֵף` (`OAV` explicitly marks `you [ms.]` / `yours [ms.]`), matching surrounding `אַתָּה` (`17:17#11`), `לְךָ` (`17:17#17`, `17:18#10`), and `וּבֵרֵאתוֹ`/`תוֹרִישׁ` (`17:18#8, 13`).
- **`18:1` Shiloh Tent of Meeting:** `אֹהֶל מוֹעֵד` locked to `tent of meeting`, `עֲדַת` to `congregation`, `נִכְבְּשָׁה` (`H3533`) to `was subdued` / `lay subdued` / `brought under their control`.
- **`19:47–48` Dan / Leshem + Swete LXX:** `וַיִּלָּחֲמוּ` (`H3898`) overridden from auto-gloss `eat` to `fought`/`attacked`. Major Swete LXX divergences (`οἱ υἱοὶ Ἰούδα`, `Λαχείς`, `Λασεννδάκ`, and `[1]` additions echoing `Judg 1:34–35`) verified verbatim against `data/ot/JOS/ch_19.json` and accurately documented.
- **`19:49–51` Timnath-serah & Colophon:** `תִּמְנַת־סֶרַח` consistent across all tiers, with `Judg 2:9` `Timnath-heres` / LXX `Θαμαρχάρης` metathesis explained. `19:51` overrides `H7218` (`Rôsh`) → `heads` and `H2505` (`be smooth`) → `dividing`.
- **`20:1–9` Cities of Refuge:** Aligned with `NUM 35` / `DEU 19`: `עָרֵי הַמִּקְלָט` (`cities of refuge`), `גֹּאֵל הַדָּם` (`avenger of blood`, 3×: `20:3, 5, 9`), `בִּשְׁגָגָה` (`unintentionally`), `רוֹצֵחַ` (`manslayer`), `הָעֵדָה` (`congregation`/`assembly`), `H1481` `הַגָּר` overridden from `dread` → `sojourning`/`living`.
- **Cross-Chapter Place-Name Consistency:** Verified consistent hyphenation and spelling across `JOS 15–20` (`Beth-horon`, `Kiriath-jearim`, `Kiriath-baal`, `Kiriath-arba`, `Timnath-serah`, `Ataroth-addar`, `Beth-hoglah`, `Beth-arabah`, `Beth-shean`, `Beth-shemesh`, `En-tappuah`, `En-rogel`, `En-shemesh`, `En-gannim`, `En-dor`, `Aijalon`, `Shechem`, `Shiloh`, `Golan`, `Bezer`, `Ramoth in Gilead`, `Kedesh`, `Jebusites`, `Ben-hinnom`, `Hazor`).
- **Town Tallies Verified:**
  - Benjamin (`18:21–24`): **12** named = **12** summary; (`18:25–28`): **14** named = **14** summary.
  - Simeon (`19:2–6`): **14** names vs. **13** summary (doublet `Beersheba, Sheba` transparently noted at `19:2`); (`19:7`): **4** named = **4** summary.
  - Issachar (`19:18–22`): **16** named (`13 + 3`) = **16** summary.
  - Naphtali (`19:35–38`): **16** names vs. **19** summary (transparently noted at `19:38`).
  - Dan (`19:41–46`): **17** towns (no MT summary).
- **OSHB Auto-Gloss Traps Verified Overridden:** `H4057` (`wilderness`, not *mouth*: `16:1, 18:12, 20:8`), `H1254` (`clear`, not *be fat*: `17:15, 18`), `H3293` (`forest`, not *honeycomb*: `17:15, 18`), `H3581` (`strength`, not *chameleon*: `17:17`), `H2256` (`measured tract/region`, not *pain*: `17:5, 14; 19:9, 29`), `H2505`/`H2506` (`divide/portion`, not *smooth*: `18:2, 5, 6, 7, 9, 10; 19:9, 51`), `H6965` (`arise`, not *Leb Qamay*: `18:4, 8`), `H4608`+`H131` (`Ascent of Adummim`, not *Scorpion-pass*: `18:17`), `H5883` (`En-rogel`, not *dragon-spring*: `18:16`), `H5387` (`chieftains`, not *rising mist*: `17:4`), `H1288` (`blessed`, not *kneel*: `17:14`), `H3898` (`fought`, not *eat*: `19:47`), `H1481` (`sojourning`, not *dread*: `20:9`), `H7218` (`heads`, not *Rôsh*: `19:51`), `H4294` (`tribe`, not *staff*), `H7626` (`tribe`, not *rod*).

### 3.2 Divine Name Hard Lock (`12 / 12 / 12`)
- **Total `H3068` (`יהוה`):** **`12`** exact occurrences verified token-by-token (`ch_16`: 0; `ch_17`: 3 [`17:4` 2×, `17:14`]; `ch_18`: 6 [`18:3, 6, 7` 2×, `18:8, 10`]; `ch_19`: 2 [`19:50, 51`]; `ch_20`: 1 [`20:1`]).
- **Exact Tier Parity:** `OAV` = **`12` `YHWH`**, `OLV` = **`12` `Yahweh`**, `ODV` = **`12` `Yahweh`**, **`0` all-caps `LORD`**.
- **Other Divine Epithets:** `0` `H3069`, `0` `H136`, `0` `H410`, **`2` `H430`** (both capitalized `God`: `18:3#18`, `18:6#16`).

### 3.3 Masoretic *Ketiv/Qere* Hard Lock (`8` Verses / `9` Pairs)

| # | Ref | *Ketiv* | *Qere* (Followed) | Primary Tiers Follow *Qere*? | Both `Ketiv` & `Qere` in `exegetical_note`? |
| :---: | :---: | :--- | :--- | :---: | :---: |
| 1 | **`16:3`** | `תצאתו` | `תֹצְאֹתָיו` | ✅ (`its outgoings [limits] were`) | ✅ |
| 2 | **`18:12`** | `והיה` | `וְהָיוּ` | ✅ (`and its outgoings [limits] were`) | ✅ |
| 3 | **`18:14`** | `והיה` | `וְהָיוּ` | ✅ (`and its outgoings [limits] were`) | ✅ |
| 4 | **`18:19`** (1/2) | `והיה` | `וְהָיוּ` | ✅ (`were`) | ✅ |
| 5 | **`18:19`** (2/2) | `תצאותיו` | `תֹּצְאוֹת` | ✅ (`[the] outgoings [limits] of the border`, no redundant *its*) | ✅ |
| 6 | **`18:24`** | `העמני` | `הָעַמֹּנָה` | ✅ (`Chephar-ammonah`) | ✅ |
| 7 | **`19:22`** | `ושחצומה` | `וְשַׁחֲצִימָה` | ✅ (`Shahazimah`) | ✅ |
| 8 | **`19:29`** | `ויהיו` | `וְהָיוּ` | ✅ (`and its outgoings [limits] were`) | ✅ |
| 9 | **`20:8`** | `גלון` | `גּוֹלָן` | ✅ (`Golan`) | ✅ |

### 3.4 Missing-LXX & DSS Extant Bounds
- **`20:4–6` (`has_lxx_text: false`):** All 3 missing-LXX verses transparently documented as the major Old Greek minus (Swete LXX Codex Vaticanus `B` jumps directly from expanded `20:3` to `20:7`); MT faithfully translated without editorial brackets.
- **`16:10` Swete LXX Plus:** Verified Pharaoh/Gezer dowry addition (from `1 Kgs 9:16`) accurately documented in `16:10` note.
- **`19:47–48` Swete LXX Divergences/Pluses:** Verified `οἱ υἱοὶ Ἰούδα` / `Λαχείς` / `Λασεννδάκ` and both `[1]` additions (`Judg 1:34–35` parallels) accurately documented.
- **`4QJoshᵇ` (`4Q48`, `DJD XIV`):** Cited **exclusively** within verified extant bounds **`17:1–5, 11–15`**. Every mention in `16:1, 17:6, 17:16, 18:1, 19:1, 20:1` is explicitly a **negative** non-attestation disclosure. **`0` citations of `XJosh` / Schøyen MS 2713**.

### 3.5 Prose, Quote, Clean-Room & Formatting Hygiene
- **Poetry / Line Breaks:** `116 / 116` verses strictly `is_poetry: false`; `0` `\n` line breaks.
- **Brackets:** `0` single `[...]` (and `0` `[[...]]`) in `OLV` or `ODV`.
- **Quotes:** `0` straight ASCII quotes (`'`/`"`) anywhere across primary tiers or notes; **100% balanced curly quotes** per chapter across `OAV`, `OLV`, `ODV`, and `exegetical_note` (multi-verse continuous speeches traced cleanly: `17:17–18`, `18:3–7`, and `20:2–6` including nested single quotes `‘...’`).
- **Markdown Italics in Notes:** `0` `*`, `0` markdown `_italic_` spans (only technical JSON key string `has_lxx_text` in `20:1, 4–6`, retained for precision).
- **`ODV` Register:** `0` `shall`, `0` contractions, `0` archaic diction (`unto`, `thee`, `thy`, `thou`, `ye`, `behold`, etc.).
- **Clean-Room Originality:** Crisp, independent English across all three tiers; `0` modern commercial translation citations or echoes.
- **Verse Word-Ratio Bounds `[0.85, 4.20]`:** **`0` violations** across all `348` tier-verse cells (`CH 16`: `[1.57, 2.80]`; `CH 17`: `[1.12, 3.25]`; `CH 18`: `[1.00, 2.38]`; `CH 19`: `[0.86, 2.57]`; `CH 20`: `[1.20, 2.24]`).
- **`export_bible.audit_ot_chapter` Gate:**
  - `CH 16`: `0 errors, 0 warnings`
  - `CH 17`: `0 errors, 0 warnings`
  - `CH 18`: `0 errors, 0 warnings`
  - `CH 19`: `0 errors, 0 warnings`
  - `CH 20`: `0 errors, 0 warnings`
- **`auditor_model`:** Confirmed `""` across all 5 files (`ch_16.json`–`ch_20.json`).

---

## 4. Handoff Status
**Joshua 16–20 (`JOS 16–20`) PASS 2A: COMPLETE — READY FOR PASS 2B (Poetic Cadence, Clean-Room & Two-Stage Blind Back-Translation Audit).**
No out-of-scope files were modified.
