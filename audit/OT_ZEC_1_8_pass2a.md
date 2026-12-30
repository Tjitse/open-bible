# Pass 2A Fidelity Audit Report — Zechariah (`ZEC 1–8`)

**Audit Stage:** Pass 2A (Word-by-word MT/OSHB morphology, BDB/Strong’s, *Ketiv/Qere*, Swete LXX CSV, OT frequency/hapax/homonym, SR-GNT cross-reference, and Charter v2.0 hard-lock fidelity)  
**Scope:** `8` chapters · `121` verses (`113` prose, `8` poetic `2:10–17` [EV `2:6–13`]) · `1,745` WLC/OSHB tokens  
**Base Text:** Westminster Leningrad Codex / `openscriptures/morphhb` (`Zech.xml`)  
**Secondary Witness:** Swete Septuagint CSV (`sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`)  
**Lexicon & NT Witness:** `sources/HebrewLexicon/HebrewStrong.xml`, `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/SR/SR.tsv`  
**`auditor_model` status:** Intentionally left blank (`""`) across all 8 chapter JSONs for Pass 3 sign-off.

---

## 1. Executive Summary & Quantitative Parity

| Metric | WLC / Brief (`ZEC 1–8`) | Translations (`ZEC 1–8`) | Status |
|---|---:|---:|---|
| Chapters / Verses | 8 / 121 | 8 / 121 | **PASS** |
| Prose / Poetic verses | 113 / 8 (`2:10–17`) | 113 (`0` `\n`) / 8 (exact `\n` parity) | **PASS** |
| `H3068` (`יהוה`) | 85 | `OAV=85`, `OLV=85`, `ODV=85` | **PASS** |
| `H3069` (`יְהוִה`) / `H3050` | 0 / 0 | 0 / 0 | **PASS** |
| `LORD` (all-caps, main tiers) | — | 0 | **PASS** |
| `H136` (`אֲדֹנָי`) | 0 | 0 | **PASS** |
| `H113` (`אֲדוֹן`, `4:14; 6:5`) | 2 (`אֲדוֹן כָּל־הָאָרֶץ`) | `Lord of all the earth` 2/2/2 | **PASS** |
| `H430` (`אֱלֹהִים`) | 3 (`6:15; 8:8, 23`) | 3 / 3 / 3 | **PASS** |
| `יְהוָה צְבָאוֹת` | 44 (`53` full book) | 44 / 44 / 44 | **PASS** |
| `נְאֻם־יְהוָה` | 13 (`20` full book) | 13 / 13 / 13 | **PASS** |
| `H7585` (*Sheol*) | 0 | 0 | **PASS** |
| *Ketiv/Qere* pairs | 3 (`1:4, 1:16, 4:2`) | 3 / 3 (*Qere* primary; *Ketiv* noted) | **PASS** |
| Anomalous mappiq `יְהוָהּ` (`6:12`) | `U+05BC` on final `ה` | Documented accurately in `6:12` note | **PASS** |

- **Per-chapter `H3068` & `יְהוָה צְבָאוֹת` parity:**
  - `Ch 1`: `H3068=19 (19/19/19)` · `Hosts=9 (9/9/9)` · `Neum=3` · para starts `[1, 7]`
  - `Ch 2`: `H3068=11 (11/11/11)` · `Hosts=3 (3/3/3)` · `Neum=4` · para starts `[1, 3, 5, 10, 12, 14]`
  - `Ch 3`: `H3068=9 (9/9/9)` · `Hosts=3 (3/3/3)` · `Neum=2` · para starts `[1]`
  - `Ch 4`: `H3068=5 (5/5/5)` · `Hosts=2 (2/2/2)` · `Neum=0` · para starts `[1, 8]`
  - `Ch 5`: `H3068=1 (1/1/1)` · `Hosts=1 (1/1/1)` · `Neum=1` · para starts `[1, 9]`
  - `Ch 6`: `H3068=8 (8/8/8)` · `Hosts=2 (2/2/2)` · `Neum=0` · para starts `[1, 9]`
  - `Ch 7`: `H3068=10 (10/10/10)` · `Hosts=6 (6/6/6)` · `Neum=0` · para starts `[1, 4, 8]`
  - `Ch 8`: `H3068=22 (22/22/22)` · `Hosts=18 (18/18/18)` · `Neum=3` · para starts `[1, 4, 6, 7, 9, 14, 18, 20, 23]`
- **Full-book `ZEC 1–14` brief totals confirmed against `Zech.xml`:** `H3068=132`, `H3069=1` (`9:14`), `יְהוָה צְבָאוֹת=53`, `נְאֻם־יְהוָה=20`, `H4397=20`, `H7725=18`, `H7611=3`, `H6780=2`, `H2617=1`, `H4941=2`, `H6666=1`.
- **Hard locks & hygiene (all 121 vv × 3 tiers + notes, post-edit):** `0` ASCII quotes (`'`/`"`), `0` ASCII `->`, `0` stray markdown `*`/`_`, `0` `LORD`/`behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` meta-language, `0` OXIA Greek codepoints, `100%` balanced curly quotes (apostrophe-aware), and all word ratios within `[0.85, 4.20]`.

---

## 2. Swete LXX CSV Verification (`01-Swete_word_with_punctuations.csv`)

### Chapter 2 Versification Shift Confirmed Verbatim
- **MT `2:1–4` = Swete `Zec.1:18–21`** (four horns and four craftsmen) — verified verbatim.
- **MT `2:5–17` = Swete `Zec.2:1–13`** (measuring line & restoration, including `2:14–17` where `data/ot/ZEC/ch_02.json` left `lxx_text` blank!) — verified verbatim directly from `01-Swete_word_with_punctuations.csv`:
  - `2:14` = `Zec.2:10`: `τέρπου καὶ εὐφραίνου, θύγατερ Σειών, διότι ἰδοὺ ἐγὼ ἔρχομαι καὶ κατασκηνώσω ἐν μέσῳ σου, λέγει Κύριος.`
  - `2:15` = `Zec.2:11`: `καὶ καταφεύξονται ἔθνη πολλὰ ἐπὶ τὸν κύριον ἐν τῇ ἡμέρᾳ ἐκείνῃ, καὶ ἔσονται αὐτῷ εἰς λαόν, καὶ κατασκηνώσουσιν ἐν μέσῳ σου`
  - `2:16` = `Zec.2:12`: `καὶ κατακληρονομήσει Κύριος τὸν Ἰούδαν, τῇ μερίδι αὐτοῦ ἐπὶ τὴν γῆν τὴν ἁγίαν, καὶ αἱρετιεῖ ἔτι τὴν Ἰερουσαλήμ.`
  - `2:17` = `Zec.2:13`: `εὐλαβείσθω πᾶσα σὰρξ ἀπὸ προσώπου Κυρίου, ὅτι ἐξεγήγερται ἐκ νεφελῶν ἁγίων αὐτοῦ.`
- **Special Swete CSV critical symbols noted (not errors):** `⸂⸆⸃` / `⸆` (`U+2E02`, `U+2E06`, `U+2E03`) appear in `Zec.1:21`, `3:4`, `4:9`, and `8:16` (`τὸν ⸆ πλησίον αὐτοῦ`), safely omitted in clean quote display.
- **Multi-word sandhi accents normalized verbatim** in `2:10` (`ὢ ὢ`), `8:20` (`Ἔτι ἥξουσιν λαοὶ πολλοὶ`), and `8:22` (`λαοὶ πολλοὶ καὶ ἔθνη πολλὰ`). Single-word/nominal citation forms (`καί`, `ἐν ταῖς χερσίν`, `ἡ ἀρά`, `οἱ ψαροί`, `Ἀνατολή`, `εἰς ψαλμόν`, `ἡ ὀρεινὴ καὶ ἡ πεδινή`) retained cleanly.
- **NT parallel checks (`sources/SR/SR.tsv`):**
  - `3:8` (`Luke 1:78`): `ἀνατολὴ ἐξ ὕψους` — verbatim match.
  - `8:16` (`Eph 4:25`): SR-GNT reads `λαλεῖτε ἀλήθειαν ἕκαστος μετὰ τοῦ πλησίον αὐτοῦ` (`μετὰ τοῦ` vs Swete `πρὸς τὸν`); tightened in Edit #9.
  - Also verified `Jude 9`, `John 1:14`, `Rev 5:6`, `Rev 11:4`, `Rev 21:3`, and `1 Cor 14:25`.

---

## 3. *Ketiv/Qere*, Cruces, OT Frequency/Hapax, Homonyms & WLC Pointings

### *Ketiv/Qere* (`3/3` in `ZEC 1–8`, verbatim vs `Zech.xml`)
| Ref | *Ketiv* (XML) | *Qere* (XML) | Primary Tiers Follow | Status |
|---|---|---|---|---|
| `1:4` | `ו/מעלילי/כם` (`ומעליליכם`) | `וּ/מַֽעֲלְלֵי/כֶ֖ם` (`וּמַעֲלְלֵיכֶם`) | *Qere* (`your evil deeds`) | **VERIFIED** |
| `1:16` | `ו/קוה` (`וקוה`, `H6961`) | `וְ/קָ֥ו` (`וְקָו`, `H6957 b`) | *Qere* (`measuring line`) | **VERIFIED** |
| `4:2` | `ו/יאמר` (`ויאמר`, `Vqw3ms`) | `וָ/אֹמַ֡ר` (`וָאֹמַר`, `Vqw1cs`) | *Qere* (`and I said`) | **VERIFIED** |

### Key Cruces & Programmatic OT Frequency / Hapax Checks (All 39 WLC XMLs)
| Ref | Token / Strong’s | Claim in Note | WLC/OSHB Verified Count | Verdict |
|---|---|---|---|---|
| `1:7` | `שְׁבָט` (`H7627`) | only here | **1×** (`Zech 1:7`) | **VERIFIED** |
| `1:8` | `מְצֻלָה` (`H4699`) | hapax | **1×** (`Zech 1:8`) | **VERIFIED** |
| `1:8` | `שְׂרֻקִּים` (`H8320`) | hapax | **1×** (`Zech 1:8`) | **VERIFIED** |
| `1:16` | `קָוֶה` (`H6961`) | cf. `1 Kgs 7:23; Jer 31:39` | Exact **3 K/Q vv** (`1 Kgs 7:23`, `Jer 31:39`, `Zech 1:16`) | **VERIFIED** |
| `2:8` | `הַלָּז` (`H1975`) | rare demonstrative | **7×** across OT | **VERIFIED** |
| `2:12` | `בָּבַת עֵינוֹ` (`H892`) | unique OT hapax + *Tiqqune Soferim* | **1×** (`Zech 2:12`); BDB `b.ad.ae` | **VERIFIED** |
| `2:16` | `אַדְמַת הַקֹּדֶשׁ` | sole occurrence of exact phrase | **1×** (`Zech 2:16`; cf. `Exod 3:5` `אַדְמַת־קֹדֶשׁ`) | **VERIFIED** |
| `3:1–2` | `הַשָּׂטָן` (`H7854`) | articular (`the adversary`) | `c/d/7854` (`HC/Td/Ncmsa`) | **VERIFIED** |
| `3:4` | `מַחֲלָצוֹת` (`H4254`) | only here and `Isa 3:22` | **2×** (`Isa 3:22`, `Zech 3:4`) | **VERIFIED** |
| `3:7` | `מַהְלְכִים` (`H4108`) | hapax vocalization | **1×** (`Zech 3:7`) | **VERIFIED** |
| `3:8; 6:12` | `צֶמַח` (`H6780`) | `Branch` (`2×` in `ZEC`; `Ἀνατολή`) | **2×** in `ZEC`, **12×** in OT | **VERIFIED** |
| `4:7` | `הָרֹאשָׁה` (`H7222`) | hapax modifier | **1×** (`Zech 4:7`); OSHB adj / BDB n.f. | **REFINED** (Edit #7) |
| `4:12` | `צַנְתְּרוֹת` (`H6804`) | unique OT hapax | **1×** (`Zech 4:12`); BDB `r.cw.ac` | **VERIFIED** |
| `4:14` | `שְׁנֵי בְנֵי־הַיִּצְהָר` | unique idiom | **1×** (`Zech 4:14`) | **VERIFIED** |
| `5:1–2` | `מְגִלָּה עָפָה` vs `δρέπανον` | scroll vs sickle | Verified (`Swete Zec.5:1–2` `δρέπανον`) | **VERIFIED** |
| `5:6` | `עֵינָם` vs `ἀδικία` | MT *eye/appearance* vs LXX `עֲוֺנָם` | Verified (`Swete Zec.5:6` `ἡ ἀδικία αὐτῶν`) | **VERIFIED** |
| `5:11` | `מְכֻנָה` (`H4369`) | base/pedestal | **1×** (`Zech 5:11`) | **VERIFIED** |
| `6:11, 14` | `עֲטָרוֹת` (`H5850`) | plural *crowns* (`6:14` sg. verb `תִּהְיֶה`) | Verified in `Zech.xml` & all 3 tiers | **VERIFIED** |
| `7:1` | `כִּסְלֵו` (`H3691`) | elsewhere only `Neh 1:1` | **2 vv** (`Neh 1:1` K/Q, `Zech 7:1`) | **VERIFIED** |

### BDB Homonym & Roman-Numeral Verification
- **`2:4` `יָדָה` (`H3034`):** BDB (`j.at.aa`) lists **one** verbal root `יָדָה` (no `יָדָה II`) → removed spurious `I` (Edit #3).
- **`2:15` `לָוָה I` (`H3867 a`):** Verified (`l.as.aa` *join* vs `l.at.aa` *borrow*).
- **`5:4` `לוּן I` (`H3885 a`):** Verified (`l.az.aa` *lodge* vs `l.ba.aa` *murmur*).
- **`7:2` `חָלָה II` (`H2470 b`):** Verified (`h.co.aa` *mollify/entreat* vs `h.cn.aa` *be weak/sick*).

### WLC Pointing & Anomalies Verified Directly in `Zech.xml`
- **`1:10` `הַהַדַסִּים`:** **ERROR CAUGHT & FIXED (Edit #1)** — neither `1:8`, `1:10`, nor `1:11` has a dagesh in `dalet` (all three have dagesh forte in `samek` `סּ`); `1:10` anomalously writes a full *patah* (`ַ`) under the second `he` instead of *hataf-patah* (`ֲ`) as in `1:8, 11`.
- **`1:12` `זָעַמְתָּה`**, **`2:2` `אֶת־יְהוּדָה אֶת־יִשְׂרָאֵל וִירוּשָׁלָם`**, **`2:8` `אֵלָו`**, **`4:2` `וְגֻלָּהּ`**, **`4:11` `שְׂמֹאולָהּ`**, **`5:11` `לָהֿ` (rafe)**, **`6:7` `לְהִתְהַלֵּך` (no final shewa)**, **`6:12` `יְהוָהּ` (mappiq)**, **`7:14` `וְאֵסָעֲרֵם`**, **`8:14` `נִחָֽמְתִּי`**: All confirmed character-for-character in `Zech.xml`.
- **DSS / Qumran check:** `0` DSS citations appear in `ZEC 1–8` (consistent with `brief_ZEC.md`).

---

## 4. Itemized Surgical Edits Applied (`11` Edits across `5` Files)

| # | File | Ref | Field | Before | After | Reason |
|---|---|---|---|---|---|---|
| 1 | `ch_01.json` | `1:10` | `exegetical_note` | `WLC/BHQ where הַהַדַסִּים lacks the usual dagesh forte in the dalet compared to 1:8 and 1:11;` | `WLC where הַהַדַסִּים carries a full patah under the second he instead of the hataf-patah in 1:8 and 1:11 (הַהֲדַסִּים);` | Factual pointing fix verified against `Zech.xml` (`סּ` carries dagesh in all 3 vv; `ַ` vs `ֲ` under 2nd `ה`) |
| 2 | `ch_01.json` | `1:17` | `exegetical_note` | `(‘my cities’ -> πόλεις ‘cities’)` | `(‘my cities’ → πόλεις ‘cities’)` | Replace forbidden ASCII `->` with Unicode `→` |
| 3 | `ch_02.json` | `2:4` | `exegetical_note` | `(from יָדָה I, H3034,` | `(from יָדָה, H3034,` | BDB (`j.at.aa`) lists only one verbal root `יָדָה` (no `יָדָה II`) |
| 4 | `ch_02.json` | `2:10` | `exegetical_note` | `Swete ὢ ὤ` | `Swete ὢ ὢ` | Exact verbatim Swete CSV `Zec.2:6` orthography |
| 5 | `ch_02.json` | `2:14` | `exegetical_note` | `—note that the source JSON left 2:14–17 blank due to the chapter 2 versification shift, so Swete CSV Zec.2:10–13 is verified directly` | `—note that the chapter 2 versification shift aligns Masoretic 2:14–17 with Swete Zec.2:10–13` | Remove internal pipeline meta-language (`source JSON`, `CSV`) |
| 6 | `ch_04.json` | `4:2` | `literary` | `and seven lips each for the lamps on its top,` | `and seven spouts each for the lamps on its top,` | Better lexical match to `H4166` `מוּצָקוֹת` (*spouts / pouring-pipes*) & removes ESV `"seven lips"` echo |
| 7 | `ch_04.json` | `4:7` | `exegetical_note` | `The unique hapax adjective in הָאֶבֶן הָרֹאשָׁה (‘the topstone / headstone / capstone,’ H68 + H7222,` | `The unique hapax modifier in הָאֶבֶן הָרֹאשָׁה (‘the topstone / headstone / capstone,’ H68 + H7222, tagged as a feminine adjective in OSHB and feminine noun ‘top’ in BDB,` | Reconcile OSHB morph (`HTd/Aafsa`) with BDB (`t.ad.ac`, `n.f.`) |
| 8 | `ch_07.json` | `7:2` | `literary` | `Sharezer and Regem-melech and their men` | `Sharezer and Regem-melech and his men` | Preserve MT 3ms pronominal suffix on `וַאֲנָשָׁיו` (`Sp3ms`) faithfully in `OLV` |
| 9 | `ch_08.json` | `8:16` | `exegetical_note` | `is quoted directly in Ephesians 4:25.` | `is cited closely in Ephesians 4:25 (μετὰ τοῦ πλησίον αὐτοῦ for πρὸς τὸν πλησίον αὐτοῦ).` | Exact SR-GNT fidelity (`Eph 4:25`) |
| 10 | `ch_08.json` | `8:20` | `exegetical_note` | `Ἔτι ἥξουσιν λαοὶ πολλοί` | `Ἔτι ἥξουσιν λαοὶ πολλοὶ` | Exact Swete CSV `Zec.8:20` sandhi grave accent |
| 11 | `ch_08.json` | `8:22` | `exegetical_note` | `λαοὶ πολλοὶ καὶ ἔθνη πολλά` | `λαοὶ πολλοὶ καὶ ἔθνη πολλὰ` | Exact Swete CSV `Zec.8:22` sandhi grave accent |

*`ch_03.json`, `ch_05.json`, and `ch_06.json`: `0` edits required (clean pass).*

---

## 5. Automated Post-Edit Verification Results

- **`export_bible.audit_ot_chapter("ZEC", ch, src, tr)` (`ch = 1..8`):**
  - `ZEC ch_01`: `([], [])` (`auditor_model=''`)
  - `ZEC ch_02`: `([], [])` (`auditor_model=''`)
  - `ZEC ch_03`: `([], [])` (`auditor_model=''`)
  - `ZEC ch_04`: `([], [])` (`auditor_model=''`)
  - `ZEC ch_05`: `([], [])` (`auditor_model=''`)
  - `ZEC ch_06`: `([], [])` (`auditor_model=''`)
  - `ZEC ch_07`: `([], [])` (`auditor_model=''`)
  - `ZEC ch_08`: `([], [])` (`auditor_model=''`)
- **`verify_minor_prophets.verify_book("ZEC")` (covering `1–8`):**
  - **`0` warnings**
  - **`0` non-auditor issues** (only the expected `ZEC 1..8: missing auditor_model` notices; `auditor_model` intentionally left blank for Pass 3)
  - Full-book checks verified: `H3068=132`, `H3069=1`, `H3050=0`, `OAV=133`, `OLV=133`, `ODV=133`, `K/Q=6/6`.
