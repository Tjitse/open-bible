# Pass 2A Fidelity & Apparatus Audit — Ezekiel (`EZK`) Chapters 37–40

- **Scope:** `EZK 37–40` (`4` chapters, `129` verses — `37`: 28 vv, `38`: 23 vv, `39`: 29 vv, `40`: 49 vv)
- **Status:** Complete (all `6` genuine, source-verified surgical edits applied directly in place; **`"auditor_model": ""` kept unstamped** on all 4 chapters per Pass 2A instruction)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\EZK\brief_EZK.md`
- **Primary Sources Checked:**
  - `data/ot/EZK/ch_37..40.json` & `sources/morphhb/wlc/Ezek.xml` (plus all `39` WLC book XML files, `40` XML files total incl. `VerseMap.xml`, counting direct `<w>` elements only so zero K/Q double counts)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` (`entry/@mod`, `w/@mod`, and cross-ref `w/@src` targets)
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (Swete `Eze 37–40`)
  - `sources/SR/SR.tsv` (Statistical Restoration Greek NT)

---

## 1. Lock & Hygiene Verification Summary

| Ch | Vv | `H3068` | `H3069` | Sum | `OAV`/`OLV`/`ODV` Divine Name | Compound (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | Standalone `H136` | `H430` | `בֶּן־אָדָם` | K/Q (v/p) | Poetry | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **37** | 28 | 9 | 6 | 15 | `15 / 15 / 15` | `6 / 6 / 6` | 0 | 2 | 4 | `3v / 4p` | 0 | `errs=[], warns=[]` | `""` |
| **38** | 23 | 2 | 6 | 8 | `8 / 8 / 8` | `6 / 6 / 6` | 0 | 0 | 2 | `0v / 0p` | 0 | `errs=[], warns=[]` | `""` |
| **39** | 29 | 4 | 9 | 13 | `13 / 13 / 13` | `9 / 9 / 9` | 0 | 2 | 2 | `1v / 1p` | 0 | `errs=[], warns=[]` | `""` |
| **40** | 49 | 2 | 0 | 2 | `2 / 2 / 2` | `0 / 0 / 0` | 0 | 1 | 1 | `14v / 35p` | 0 | `errs=[], warns=[]` | `""` |
| **Total** | **129** | **17** | **21** | **38** | **`38 / 38 / 38`** | **`21 / 21 / 21`** | **0** | **5** | **9** | **`18v / 40p`** | **0** | **All clean** | **`""`** |

### Charter Hygiene Gates (`EZK 37–40`)
- **All-caps `LORD` / `Lord GOD`:** `0` across all 3 tiers (`OAV`, `OLV`, `ODV`).
- **Compound `אֲדֹנָי יְהוִה` (`H136 + H3069`, `21×`):** Locked `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`) on all `21/21/21` occurrences.
- **`בֶּן־אָדָם` (`9×`):** Lowercase `son of man` in `OAV`/`OLV`, `mortal` in `ODV` on all `9/9/9` occurrences (`40:4` angelic intermediary vocative properly preserved).
- **Quotes & Typography:** `0` straight ASCII quotes (`'`/`"`), 100% balanced curly double and single quotes across all tiers and notes (the 5 apostrophe-flagged notes at `38:15`, `39:27`, `40:1`, `40:2`, `40:3` are valid English possessives: `v. 6’s`, `38:16’s`, `ch. 40’s`, `builders’`).
- **Register Gates (`OLV`/`ODV`):** `0` single `[...]`, `0` `behold`, `0` `shall`, `0` contractions.
- **Formatting & Unicode:** `0` stray markdown `*`/`_` in `exegetical_note`, `0` doubled words, `0` non-NFC strings, `0` bare Greek OXIA (`U+1F71..1F7D`, `U+1FBB..1FFB`), exact line-break parity across `OAV`/`OLV`/`ODV`.
- **Prose Lock:** All `129` verses `is_poetry: false`, matching `brief_EZK.md` §3 (`33–39` and `40–48` = prose).
- **DSS / Qumran Extant Bounds:** `0` unverified Qumran/DSS fragment citations across all 4 chapters.
- **Clean-Room Originality:** No commercial translation echoes detected across `OAV`, `OLV`, or `ODV`.
- **Translation Note (`ODV` `40:21–36`):** `OAV` and `OLV` consistently render Qere plural `אֵלַמָּיו` as plural `vestibules`, while `ODV` intentionally smooths to collective singular `vestibule` (`40:21, 22, 24, 25, 26, 29, 31, 33, 34, 36`).

---

## 2. Itemized Surgical Edits Applied (`6` Apparatus-Precision Fixes)

> Primary translation tiers (`analytical`, `literary`, `dynamic`) across all `129` verses passed word-by-word fidelity checks against `data/ot/EZK/ch_37..40.json` and `Ezek.xml` with **zero** errors requiring edits. All `6` surgical fixes tighten `exegetical_note` WLC frequency citations to match direct 39-book WLC XML counts (eliminating K/Q double counts and separating direct WLC counts from Qere-only variants).

| # | Ref | Category | Before | After | Source Verification |
|---:|---|---|---|---|---|
| 1 | **`37:4`** | WLC Qere-only count | `נָבָא H5012, 115× OT / 37× EZK` | `נָבָא H5012, 114× OT / 37× EZK [115× OT incl. 1 Chr 25:1 Q]` | Direct 39-book WLC `<w>` count = `114×` OT / `37×` EZK; `1 Chr 25:1` adds 1 Qere-only tag (`הַנִּבְּאִים`). |
| 2 | **`38:9`** | WLC sub-Strong frequency | `H7722b, 12× OT / 1× EZK` | `H7722b, 11× OT / 1× EZK [12× OT across H7722a/b]` | Direct 39-book WLC `<w>` count: `H7722b` = `11×` OT / `1×` EZK; `H7722a` = `1×` (`Ps 35:17`); combined = `12×` OT (`Prov 1:27` also carries Qere `H7722b`). |
| 3 | **`38:12`** | WLC K/Q frequency | `בַּז H957, 25× OT / 12× EZK` | `בַּז H957, 24× OT / 11× EZK [25× OT / 12× EZK incl. 25:7 Q]` | Direct 39-book WLC `<w>` count = `24×` OT / `11×` EZK; `Ezek 25:7` carries Qere `לְבַז` over Ketiv `לבג`. |
| 4 | **`39:11`** | Compound-name token vs. phrase count | `H1996, 2× OT: 39:11, 15` | `H1996, 2× phrase [4 WLC tokens] OT: 39:11, 15` | `H1996` tags the two-word name `הֲמוֹן גּוֹג` (`2` occurrences = `4` WLC tokens total, both in `39:11, 15`). |
| 5 | **`40:5`** | WLC Ketiv count | `BDB אַמָּה II H520a ‘cubit’, 246× OT / 88× EZK` | `BDB אַמָּה II H520a ‘cubit’, 247× OT / 89× EZK [246× OT / 88× EZK excl. 42:16 K]` | Direct 39-book WLC `<w>` count = `247×` OT / `89×` EZK (includes `Ezek 42:16` Ketiv `אמות`, vs. Qere `מֵאוֹת`; `2 Kgs 25:17` also has Qere `אַמּוֹת`). |
| 6 | **`40:14`** | WLC Qere-only count | `BDB חָצֵר I (H2691a, ‘court/enclosure’, 145× OT / 48× EZK` | `BDB חָצֵר I (H2691a, ‘court/enclosure’, 144× OT / 48× EZK [145× OT incl. 2 Kgs 20:4 Q]` | Direct 39-book WLC `<w>` count = `144×` OT / `48×` EZK; `2 Kgs 20:4` carries Qere `חָצֵר`. |

---

## 3. Primary-Source Verification Details

### 3.1 Masoretic *Ketiv/Qere* (`18v / 40p` — 100% Verbatim in Notes & Followed *Qere*)
All `40` pairs across `18` verses verified against `Ezek.xml` `<note type="variant">` elements — **zero missing K or Q citations**:
- **`37:16` (2 pairs):** `חבר/ו` / `חֲבֵרָיו` (bis)
- **`37:19`:** `חבר/ו` / `חֲבֵרָיו`
- **`37:22`:** `יהיה` / `יִהְיוּ`
- **`39:25`:** `שבית` / `שְׁבוּת`
- **`40:6`:** `ב/מעלות/ו` / `בְּמַעֲלוֹתָיו`
- **`40:9`:** `ו/איל/ו` / `וְאֵילָיו`
- **`40:15`:** `ה/יאתון` / `הָאִיתוֹן`
- **`40:21` (3 pairs):** `ו/תא/ו` / `וְתָאָיו`, `ו/איל/ו` / `וְאֵילָיו`, `ו/אלמ/ו` / `וְאֵלַמָּיו`
- **`40:22` (4 pairs):** `ו/חלונ/ו` / `וְחַלּוֹנָיו`, `ו/אלמ/ו` / `וְאֵלַמָּיו`, `ו/תמר/ו` / `וְתִמֹרָיו`, `ו/אילמ/ו` / `וְאֵילַמָּיו`
- **`40:24` (2 pairs):** `איל/ו` / `אֵילָיו`, `ו/אילמ/ו` / `וְאֵילַמָּיו`
- **`40:25`:** `ו/ל/אילמ/ו` / `וּלְאֵילַמָּיו`
- **`40:26` (3 pairs):** `עלות/ו` / `עֹלוֹתָיו`, `ו/אלמ/ו` / `וְאֵלַמָּיו`, `איל/ו` / `אֵילָיו`
- **`40:29` (4 pairs):** `ו/תא/ו` / `וְתָאָיו`, `ו/איל/ו` / `וְאֵילָיו`, `ו/אלמ/ו` / `וְאֵלַמָּיו`, `ו/ל/אלמ/ו` / `וּלְאֵלַמָּיו`
- **`40:31` (2 pairs):** `איל/ו` / `אֵילָיו`, `מעל/ו` / `מַעֲלָיו` *(plus `n="q"` at `וְאֵלַמָּו`)*
- **`40:33` (4 pairs):** `ו/תא/ו` / `וְתָאָיו`, `ו/אל/ו` / `וְאֵלָיו`, `ו/אלמ/ו` / `וְאֵלַמָּיו`, `ו/ל/אלמ/ו` / `וּלְאֵלַמָּיו`
- **`40:34` (3 pairs):** `ו/אלמ/ו` / `וְאֵלַמָּיו`, `אל/ו` / `אֵלָיו`, `מעל/ו` / `מַעֲלָיו`
- **`40:36` (3 pairs):** `תא/ו` / `תָּאָיו`, `אל/ו` / `אֵלָיו`, `ו/אלמ/ו` / `וְאֵלַמָּיו`
- **`40:37` (3 pairs):** `ו/איל/ו` / `וְאֵילָיו`, `איל/ו` / `אֵילָיו`, `מעל/ו` / `מַעֲלָיו`

### 3.2 `Ezek.xml` Special Markings Verified Exact
- **`x-paseq`:** Verified `0` false, `0` unmentioned across all `24` verses with paseqs: `37:2, 9`; `38:8 (2×), 10, 13, 14, 18, 19`; `39:9, 11, 17 (2×)`; `40:1, 5, 6, 14, 16 (2×), 17, 25, 29, 30, 33, 36, 43, 47`.
- **`x-pe` / `x-samekh`:** Verified `0` false *petuchah*/*setumah* citations (`x-pe`: `37:14`, `39:29`; `x-samekh`: `37:10, 12, 28`, `38:9, 13, 16, 17, 23`, `39:10, 16, 24`).
- **WLC `<note>` markers:** `37:9` (`n="c"`), `38:4` (`n="c"`), `39:11` (`n="q"`), `40:31` (`n="q"`) — all verified exact.
- **Rare Tetragrammaton holem pointing:** `39:17` `יְהֹוִ֗ה` (`H3069`, verified present in `Ezek.xml`).

### 3.3 BDB Roman-Numeral Homonyms & WLC Frequencies
- **BDB `mod=` cross-check:** All **`113` BDB citations (`85` unique)** verified against `BrownDriverBriggs.xml` (`entry/@mod`, `w/@mod`, cross-ref `w/@src`) with **`0` mismatches and `0` missing Roman numerals**.
- **Hapax claims verified `1×` OT direct WLC:** `39:2` `שָׁשָׁא` (`H8338`), `40:2` `מִבְנֶה` (`H4011`), `40:15` `אִיתוֹן` (`H2978`), `40:26` `עֹלָה II` (`H5930b`, `1×` exact / `288×` base), `40:43` `שְׁפַתַּיִם II` (`H8240b`, `1×` exact / `2×` base with `Ps 68:14` `H8240a`) — **all `5/5` verified exact!**
- **Remaining explicit `× OT` / `× EZK` frequency claims:** `101` checked (`H7159, H8615b, H1504, H2673, H5387a, H4031, H3568a, H102, H6519, H7997b, H6931, H4095, H417, H1197a, H5400, H2404, H3293a, H352a, H352b, H7070, H2948, H5592b, H8346, H331, H361, H1740, H7133a, H7891, H6725, H6926, H2629, H7075, H2872, H4060a, H4759a, H1546, H1146, H5982`, etc.) — **all exact** apart from the `6` precision edits applied in §2.

### 3.4 Swete LXX (`Eze 37–40`) Verification
- All `129` verses checked directly against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`.
- **`40:30` `LXX-B` blank verified exact:** Swete CSV row `520252` (`Eze.40:30`) is truly empty (`""`), jumping from `Eze.40:29` (`520221..520251`, ending `εἴκοσι πέντε`) directly to `Eze.40:31` (`520253..520266`, opening `τοῦ αἰλὰμ εἰς τὴν αὐλὴν τὴν ἐξωτέραν`). It is the sole blank entry in `Eze 37–40` (one of the `8` genuine `LXX-B` empty slots in Swete `Eze`).
- **Greek quote check:** **`0` mismatches** across all Swete LXX quotes in `exegetical_note` (`38:2` `ἄρχοντα Ῥώς, Μέσοχ, καὶ Θοβέλ`; `38:9` `ὡς ὑετός`; `38:12` `χεῖρά μου` / `ἐπὶ τὸν ὀμφαλὸν τῆς γῆς`; `38:22` `θανάτῳ`; `39:11–12` `τόπον ὀνομαστόν, μνημεῖον` / `τὸ πολυάνδριον τοῦ Γώγ`; `39:18` `γιγάντων`; `40:1` `ἐν τῷ πρώτῳ μηνὶ δεκάτῃ τοῦ μηνός`; `40:2` `ἀπέναντι`; `40:3` `χαλκοῦ στίλβοντος` / `σπαρτίον οἰκοδόμων`; `40:5` `τὸ προτείχισμα`; `40:6` `τὸ αἰλάμ`; `40:14` `πήχεις εἴκοσι`; `40:43` `γεῖσος λελαξευμένον` / `στέγας`; `40:44` `δύο ἐξέδραι` / `τῆς πύλης τῆς πρὸς νότον`; `40:49` `πηχῶν δώδεκα` / `καὶ ἐπὶ δέκα ἀναβαθμῶν`, all NFC, `0` bare OXIA).

### 3.5 New Testament Quotes (`sources/SR/SR.tsv`)
All `9` NT Greek quotes verified **character-for-character verbatim** against `SR.tsv`:
- `37:10` → `Rev 11:11` (`πνεῦμα ζωῆς ἐκ τοῦ Θεοῦ εἰσῆλθεν εἰς αὐτοῖς, καὶ ἔστησαν ἐπὶ τοὺς πόδας αὐτῶν`) — exact
- `37:24` → `John 10:16` (`μία ποίμνη, εἷς ποιμήν`) — exact
- `37:27` → `2 Cor 6:16` (`Ἐνοικήσω ἐν αὐτοῖς … καὶ ἔσομαι αὐτῶν Θεός, καὶ αὐτοὶ ἔσονταί μου λαός`) — exact
- `37:27` → `Rev 21:3` (`ἡ σκηνὴ τοῦ Θεοῦ μετὰ τῶν ἀνθρώπων, καὶ σκηνώσει μετʼ αὐτῶν, καὶ αὐτοὶ λαοὶ αὐτοῦ ἔσονται`) — exact
- `38:2` → `Rev 20:8` (`τὸν Γὼγ καὶ Μαγώγ`) — exact *(plus `39:1` cross-ref)*
- `39:17` → `Rev 19:17–18` (`λέγων πᾶσι τοῖς ὀρνέοις τοῖς πετομένοις ἐν μεσουρανήματι, “Δεῦτε, συνάχθητε εἰς τὸ δεῖπνον τὸ μέγα τοῦ Θεοῦ, ἵνα φάγητε σάρκας βασιλέων…”`) — exact *(plus `39:20` cross-ref)*
- `40:3` → `Rev 11:1` (`κάλαμος ὅμοιος ῥάβδῳ`) — exact
- `40:3` → `Rev 21:15` (`εἶχεν μέτρον κάλαμον χρυσοῦν, ἵνα μετρήσῃ τὴν πόλιν, καὶ τοὺς πυλῶνας αὐτῆς, καὶ τὸ τεῖχος αὐτῆς`) — exact

---

## 4. Post-Edit Verification Results

- **`python pipeline\verify_major_prophets.py EZK` (filtered to `37–40`):**
  - `[ERR] EZK 37: missing auditor_model` *(expected — kept `""`)*
  - `[ERR] EZK 38: missing auditor_model` *(expected — kept `""`)*
  - `[ERR] EZK 39: missing auditor_model` *(expected — kept `""`)*
  - `[ERR] EZK 40: missing auditor_model` *(expected — kept `""`)*
  - **`0` other errors or warnings for `EZK 37–40`.**
- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `CH 37: auditor_model='' | errs=[] | warns=[] | non_nfc=0 | bare_oxia=0`
  - `CH 38: auditor_model='' | errs=[] | warns=[] | non_nfc=0 | bare_oxia=0`
  - `CH 39: auditor_model='' | errs=[] | warns=[] | non_nfc=0 | bare_oxia=0`
  - `CH 40: auditor_model='' | errs=[] | warns=[] | non_nfc=0 | bare_oxia=0`
