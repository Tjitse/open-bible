# Pass 2A Fidelity & Apparatus Audit — Ezekiel (`EZK`) Chapters 33–36

- **Scope:** `EZK 33–36` (`4` chapters, `117` verses — `33`: 33 vv, `34`: 31 vv, `35`: 15 vv, `36`: 38 vv)
- **Status:** Complete (all 6 genuine, source-verified surgical edits applied directly in place; **`"auditor_model": ""` kept unstamped** on all 4 chapters per Pass 2A instruction)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\EZK\brief_EZK.md`
- **Primary Sources Checked:**
  - `data/ot/EZK/ch_33..36.json` & `sources/morphhb/wlc/Ezek.xml` (plus all `39` WLC book XML files, `40` XML files total incl. `VerseMap.xml`, excluding `x-ketiv` to prevent K/Q double counts)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` Roman-numeral homonym attributes)
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (Swete `Eze 33–36`, plus full `Eze 1–48` scan for `ἀδωναὶ`)
  - `sources/SR/SR.tsv` (Statistical Restoration Greek NT)

---

## 1. Lock & Hygiene Verification Summary

| Ch | Vv | `H3068` | `H3069` | Sum | `OAV`/`OLV`/`ODV` Divine Name | Compound (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | Standalone `H136` | `H430` | `בֶּן־אָדָם` | K/Q (v/p) | Poetry | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **33** | 33 | 5 | 3 | 8 | `8 / 8 / 8` | `3 / 3 / 3` | **2** (`33:17, 20`) | 0 | 6 | `2v / 2p` | 0 | `errs=[], warns=[]` | `""` |
| **34** | 31 | 7 | 9 | 16 | `16 / 16 / 16` | `9 / 9 / 9` | 0 | 3 | 1 | `0v / 0p` | 0 | `errs=[], warns=[]` | `""` |
| **35** | 15 | 6 | 4 | 10 | `10 / 10 / 10` | `4 / 4 / 4` | 0 | 0 | 1 | `2v / 2p` | 0 | `errs=[], warns=[]` | `""` |
| **36** | 38 | 8 | 15 | 23 | `23 / 23 / 23` | `15 / 15 / 15` | 0 | 1 | 2 | `3v / 5p` | 0 | `errs=[], warns=[]` | `""` |
| **Total** | **117** | **26** | **31** | **57** | **`57 / 57 / 57`** | **`31 / 31 / 31`** | **2** | **4** | **10** | **`7v / 9p`** | **0** | **All clean** | **`""`** |

### Charter Hygiene Gates (`EZK 33–36`)
- **All-caps `LORD` / `Lord GOD`:** `0` across all 3 tiers (`OAV`, `OLV`, `ODV`).
- **Standalone `H136` (`33:17, 33:20`):** Both rendered `Lord` (title case) without conflation with `H3069`.
- **`בֶּן־אָדָם` (`10×`):** Lowercase `son of man` in `OAV`/`OLV`, `mortal` in `ODV` on all `10` occurrences.
- **Quotes & Typography:** `0` straight ASCII quotes (`'`/`"`), 100% balanced curly double and single quotes (including multi-verse speeches `33:2–20`, `33:24–33`, `34:2–31`, `35:2–15`, `36:1–15` and nested quotes).
- **Register Gates (`OLV`/`ODV`):** `0` single `[...]`, `0` `behold`, `0` `shall`, `0` contractions.
- **Formatting & Unicode:** `0` stray markdown `*`/`_` in `exegetical_note`, `0` doubled words, `0` non-NFC strings, `0` bare Greek OXIA (`U+1F71..1F7D`, `U+1FBB..1FFB`), exact line-break parity across `OAV`/`OLV`/`ODV`.
- **Prose Lock:** All `117` verses `is_poetry: false`, matching `brief_EZK.md` §3 (`33–39` = prose).
- **DSS / Qumran Extant Bounds:** `0` unverified Qumran/DSS fragment citations across all 4 chapters.
- **Clean-Room Originality:** No commercial translation echoes detected across `OAV`, `OLV`, or `ODV`.

---

## 2. Itemized Surgical Edits Applied (`6` Apparatus-Precision Fixes)

> Primary translation tiers (`analytical`, `literary`, `dynamic`) across all `117` verses passed word-by-word fidelity checks against `data/ot/EZK/ch_33..36.json` and `Ezek.xml` with **zero** errors requiring edits. All `6` surgical fixes refine `exegetical_note` citations to match primary-source files exactly.

| # | Ref | Category | Before | After | Source Verification |
|---:|---|---|---|---|---|
| 1 | **`33:11`** | BDB Roman numeral (`mod=`) | `BDB חָפֵץ I H2654a, 74× OT / 4× EZK` | `BDB חָפֵץ H2654a, 74× OT / 4× EZK` | In `BrownDriverBriggs.xml`, entry `h.eq.aa` (`חָפֵץ` *delight in*) has `mod=""` (no Roman numeral `I`; homograph `h.er.aa` `חָפַץ` *bend down* also has `mod=""`). |
| 2 | **`33:21`** | WLC sub-Strong frequency | `H6412a, 24× OT / 7× EZK` | `H6412a, 19× OT / 7× EZK [24× OT across H6412a/b]` | Exact 39-book WLC count (excl. `x-ketiv`): `H6412a` = `19×` OT / `7×` EZK; `H6412b` = `5×` OT (Num 21:29; Isa 66:19; Jer 44:14; 50:28; 51:50); combined = `24×` OT. |
| 3 | **`34:14`** | WLC sub-Strong frequency | `H5116a, 35× OT / 3× EZK` | `H5116a, 34× OT / 3× EZK [35× OT across H5116a/b]` | Exact 39-book WLC count (excl. `x-ketiv`): `H5116a` = `34×` OT / `3×` EZK; `H5116b` = `1×` OT (Ps 68:13); combined = `35×` OT. |
| 4 | **`36:12`** | WLC sub-Strong frequency | `BDB שָׁכֹל H7921a, 23× OT / 4× EZK` | `BDB שָׁכֹל H7921a, 20× OT / 4× EZK [23× OT across H7921a–c]` | Exact 39-book WLC count (excl. `x-ketiv`): `H7921a` = `20×` OT / `4×` EZK; `H7921b` = `1×` (Isa 49:21); `H7921c` = `2×` (2 Kgs 2:19, 21); combined = `23×` OT. |
| 5 | **`36:23`** | Swete LXX `36:23b–38` precision | `(notably rendering אֲדֹנָי יְהוִה as κύριος Κύριος in v. 32 and ἀδωναὶ Κύριος in vv. 33, 37)` | `(notably retaining κύριος Κύριος in v. 32—the standard rendering across chs. 33–36—but shifting to the transliteration ἀδωναὶ Κύριος in vv. 33, 37, the only two occurrences of ἀδωναὶ in all of Swete Eze)` | Full Swete `Eze` CSV check: `κύριος Κύριος` occurs `16×` before `36:23` in chs. 33–36 (`33:27; 34:2, 8, 10, 15, 17, 20, 31; 35:3, 6; 36:2, 3, 5, 13, 14, 15`), so v. 32 is NOT a shift; **`36:33, 37` are the ONLY `2` occurrences of `ἀδωναὶ` in all `48` chapters of Swete `Eze`!** |
| 6 | **`36:33`** | Swete LXX `ἀδωναὶ` scope note | `as τάδε λέγει ἀδωναὶ Κύριος (also in v. 37)—one of the signature stylistic hallmarks` | `as τάδε λέγει ἀδωναὶ Κύριος (also in v. 37, the only two occurrences of ἀδωναὶ in all of Swete Eze)—one of the signature stylistic hallmarks` | Confirmed across all `1,273` Swete `Eze` entries. |

*(No edits needed in `ch_35.json` — all 15 verses verified clean against every primary source.)*

---

## 3. Primary-Source Verification Details

### 3.1 Masoretic *Ketiv/Qere* (`7v / 9p` — 100% Noted & Followed *Qere*)
- **`33:13`:** K `צדקתו` / Q `צִדְקֹתָיו` — primary tiers follow plural *righteous deeds*
- **`33:16`:** K `חטאתו` / Q `חַטֹּאתָיו` — primary tiers follow plural *sins*
- **`35:9`:** K `תישבנה` / Q `תָשֹׁבְנָה` — primary tiers follow *return / be restored*
- **`35:12`:** K `שממה` / Q `שָׁמֵמוּ` — primary tiers follow plural *they are laid desolate*
- **`36:13` (2 pairs):** K `אתי` / Q `אָתְּ`; K `גויך` / Q `גּוֹיַיִךְ` — primary tiers follow *you* + plural *your nations*
- **`36:14` (2 pairs):** K `וגויך` / Q `וְגוֹיַיִךְ`; K `תכשלי` / Q `תְשַׁכְּלִי` — primary tiers follow plural *your nations* + *bereave*
- **`36:15`:** K `וגויך` / Q `וְגוֹיַיִךְ` — primary tiers follow plural *your nations* (retaining Hiphil `לֹא־תַכְשִׁלִי`, *cause to stumble*)

### 3.2 `Ezek.xml` Special Markings Verified Exact
- **`x-paseq`:** Verified at `33:11` (2×), `33:25` (2×), `34:2` (1×), `34:8` (2×), `35:12` (2×), `36:5` (1×), `36:6` (1×), `36:36` (1×). Zero false paseq claims.
- **`x-pe` / `x-samekh`:** Every *petuchah* and *setumah* cited in `exegetical_note` verified exact in `Ezek.xml`.
- **WLC `<note>` markers:** `33:20` (`n="p"`, punctuation differs from BHS), `34:2` (`n="1"`, BHS faithful to L on `כֹּה`), `36:7` (`n="c"`, accent differs from BHS) — all verified exact.
- **Rare Tetragrammaton holem pointing:** `33:23` `יְהֹוָ֖ה` (`H3068`, one of only `3` in all of `Ezek.xml`: `33:23, 44:5, 46:13`); `33:25` `יְהֹוִ֗ה` (`H3069`, one of `24` in `Ezek.xml`).
- **Morphology spot-checks:** `33:26` `עֲשִׂיתֶ֣ן` (`HVqp2fp` amidst 2mp verbs); `34:17` `וְ/אַתֵּ֣נָה` (`Pp2fp`); `34:31` `וְ/אַתֵּ֥ן` (`Pp2fp`) → `אַתֶּ֑ם` (`Pp2mp`); `35:7` `מִמֶּ֖/נּוּ` (WLC tags `Sp1cp`, syntax clearly 3ms); `33:3–9` `H2094` = `8×`; `34:2` `H7462` = `6×`; `34:8` `צֹאנִי` = `4×`.

### 3.3 WLC 39-Book Frequency, Hapax & BDB Homonym Verification
- All **`5` hapax claims** verified `1×` OT across all 39 book XML files (excl. `x-ketiv`): `33:30` `חַד` (`H2297`), `34:12` `בַּקָּרָה` (`H1243`), `34:18` `מִשְׁקַע־מַיִם` (`H4950`), `34:19` `מַרְפֵּשׂ` (`H4833`), `34:20` `בִּרְיָה` (`H1274`), `36:11` `רִאשָׁה` (`H7221`), `36:35` `הַלֵּזוּ` (`H1977`) — **actually `7` hapax claims, all `7/7` verified exact `1×` OT!**
- All other `× OT` / `× EZK` counts verified exact (with the `3` sub-Strong clarifications fixed in Edits #2–4 above; all cross-ref lists for `H85`, `H2258`, `H4743`, `H4923`, `H8505`, `H342`, `H6280`, `H7515`, `H7330`, `H7589`, `H8570`, `H6962`, `H6531`, `H7562` verified exact).
- All BDB Roman-numeral homonyms (`צָפָה I`, `זָהַר I/II`, `רֹאשׁ I`, `בָּטַח I`, `עִיר II`, `פָּתַח I`, `רַב I`, `טָמֵא I`, `רֵעַ II`, `מְצוּדָה I/II`, `הֵן II`, `טוֹב I`, `רָעָה I`, `חֵלֶב I`, `חָלָה I`, `רָדָה I/II`, `פּוּץ I`, `פָּרַשׁ I`, `נָוֶה I`, `אַיִל I/II`, `נָשִׂיא I/II`, `מִדְבָּר II`, `יַעַר I/II`, `בְּרָכָה I`, `גֶּשֶׁם II`, `אֵת II`, `שׂוּם I`, `חָלָל I/II`, `אַף I`, `עָתַר I/II`, `שָׁאַף I/II`, `עָזַב I/II`, `קָרֵב I`, `זָרַע I`, `רָבָה I`, `חָלַל III`, `שָׁמַר I`, `קָרָא I`, `עַיִן I`, `חָרֵב I/II`, `שָׁאַר I`) verified exact against `BrownDriverBriggs.xml` (`mod=`), with the sole spurious `I` on `BDB חָפֵץ` (`33:11`) removed in Edit #1.

### 3.4 Swete LXX (`Eze 33–36`) & `36:23b–38` / Papyrus 967 Verification
- All `117` verses checked directly against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`.
- **Every single Greek quote in `exegetical_note` matches Swete LXX verbatim** (NFC normalized, `0` bare OXIA).
- **`33:25–26` confirmed:** Swete `Eze.33:25` ends at `διὰ τοῦτο εἰπὸν αὐτοῖς`; `Eze.33:26` is blank (`""`). Resumes `Eze.33:27` `Τάδε λέγει κύριος Κύριος Ζῶ ἐγώ...`.
- **`36:29–30` versification boundary confirmed:** Swete `Eze.36:29` breaks after `καὶ καλέσω τὸν σῖτον`, moving `καὶ πληθυνῶ αὐτόν, καὶ οὐ δώσω ἐφ᾽ ὑμᾶς λιμόν·` to the opening of Swete `Eze.36:30`.
- **`36:23b–38` (Codex Vaticanus vs. Papyrus 967) confirmed:** Swete `Eze.36:23–38` preserves the entire section (including `36:23b` `ἐν τῷ ἁγιασθῆναί με ἐν ὑμῖν κατ᾽ ὀφθαλμοὺς αὐτῶν`, omitting `נְאֻם אֲדֹנָי יְהוִה`), while Papyrus 967 omits `36:23b–38` entirely (jumping directly from `36:23a` to chs. `38–39` before ch. `37`). Edits #5–6 sharpened the `κύριος Κύριος` vs. unique `ἀδωναὶ Κύριος` (`36:33, 37`) distinction.

### 3.5 New Testament Quotes (`sources/SR/SR.tsv`)
All NT Greek citations verified verbatim against `SR.tsv`:
- `33:8` → `Acts 20:26` (`καθαρός εἰμι ἀπὸ τοῦ αἵματος πάντων`) — exact
- `33:11` → `1 Tim 2:4`, `2 Pet 3:9` — exact
- `34:5` → `Matt 9:36`, `Mark 6:34` — exact
- `34:16` → `Luke 19:10`, `Luke 15:4` — exact
- `34:17` → `Matt 25:32–33` — exact
- `34:23` → `John 10:11, 14, 16`, `Heb 13:20`, `1 Pet 5:4` — exact
- `36:20` → `Rom 2:24` — exact
- `36:25` → `John 3:5`, `Heb 10:22`, `Titus 3:5` — exact
- `36:26` → `2 Cor 3:3` — exact
- `36:27` → `1 Thess 4:8` — exact

---

## 4. Post-Edit Verification Results

- **`python pipeline\verify_major_prophets.py EZK` (filtered to `33–36`):**
  - `[ERR] EZK 33: missing auditor_model` *(expected — kept `""`)*
  - `[ERR] EZK 34: missing auditor_model` *(expected — kept `""`)*
  - `[ERR] EZK 35: missing auditor_model` *(expected — kept `""`)*
  - `[ERR] EZK 36: missing auditor_model` *(expected — kept `""`)*
  - **`0` other errors or warnings for `EZK 33–36`.** *(Remaining book-level notices reflect unfinished chapters `46–48` and unstamped `37–45` outside this batch.)*
- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `CH 33: auditor_model='' | errs=[] | warns=[] | non_nfc=0 | bare_oxia=0`
  - `CH 34: auditor_model='' | errs=[] | warns=[] | non_nfc=0 | bare_oxia=0`
  - `CH 35: auditor_model='' | errs=[] | warns=[] | non_nfc=0 | bare_oxia=0`
  - `CH 36: auditor_model='' | errs=[] | warns=[] | non_nfc=0 | bare_oxia=0`
