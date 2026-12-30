# Pass 2A Fidelity Audit Report — Job (`JOB`) Chapters 38–39

- **Scope:** `JOB 38–39` (`2` chapters, `71` verses, `512` WLC/OSHB tokens — Yahweh’s first speech from the whirlwind)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`
- **Primary Sources Verified:** `sources/morphhb/wlc/Job.xml` + full 39-book `sources/morphhb/wlc/*.xml` corpus, `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`
- **Files Edited:** `translations/ot/JOB/ch_38.json` (`9` surgical edits), `translations/ot/JOB/ch_39.json` (`7` surgical edits) — **total `16` surgical edits**
- **Auditor Stamp Policy:** `auditor_model` intentionally left `""` on both `ch_38.json` and `ch_39.json` (reserved for Pass 3)

---

## 1. Executive Summary & Verifier Gates

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 38, src, tr)` | `([], [])` |
| `export_bible.audit_ot_chapter("JOB", 39, src, tr)` | `([], [])` |
| `verify_wisdom.verify_range("JOB", range(38, 40))` | `chapters: 2, verses: 71, warnings: [], info: [], issues: ['JOB 38: missing auditor_model', 'JOB 39: missing auditor_model']` |
| Divine names (`Job.xml` vs. translations) | `H3068=1` (`38:1`: `YHWH`/`Yahweh`/`Yahweh`, `0` all-caps `LORD`), `H3069=0`, `H3050=0`, `H430=1` (`38:7`), `H410=1` (`38:41`), `H433=1` (`39:17`) |
| Masoretic *Ketiv/Qere* (`6/6`) | All `6` verified verbatim against `Job.xml` (incl. multi-word Ketivs `38:1` `מנ הסערה` & `38:12` `ידעתה שחר`); primary tiers follow *Qere*; notes document both |
| *Literae suspensae* (`x-suspended`) | Both suspended `ע` (`38:13`, `38:15`) verified against `Job.xml` (2 of exactly 4 `x-suspended` tokens in entire WLC alongside `Judg 18:30` & `Ps 80:14`) |
| Swete LXX CSV (`01-Swete_word_with_punctuations.csv`) | `0` `data`-vs-Swete mismatches across `71/71` vv; `0` Greek quotation/punctuation mismatches after edits; `39:13–18` OG omission/Theodotion supplement & `39:31–35` (= MT `40:1–5`) verified verbatim |
| OT frequency / hapax / BDB homonyms | All `22` hapax/rare claims, `1` Piel rarity claim (`38:12`), and all BDB Roman-numeral homonyms checked programmatically across all `39` WLC books and `BrownDriverBriggs.xml` (`4` factual fixes applied!) |
| Prose / poetry & hygiene locks | `38:1` prose (`0` `\n`); `70` poetic vv with exact 3-tier `\n` parity (incl. tricola `38:41` & `39:25`); `word_ratio` strictly inside `[0.85, 4.20]`; `0` ASCII quotes, `0` unbalanced quotes, `0` `LORD`, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` stray `*`/`_`/`->`, `0` meta-language, `0` doubled words |
| Qumran / DSS bounds | Verified `0` fabricated Hebrew Qumran MSS for `38–39`; `11Q10` (`11QtgJob`, `17:14–42:11`) cited accurately as fragmentary Aramaic Targum |

---

## 2. Itemized Surgical Edits (`16` Total)

### A. `translations/ot/JOB/ch_38.json` (`9` edits)

| # | Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `38:2` | `exegetical_note` | `revia mugrash at בְמִלִּין` | `revia at בְמִלִּין` | `Job.xml`: `בְ/מִלִּ֗ין` carries plain `HEBREW ACCENT REVIA` (U+0597), not `revia mugrash` (no `GERESH MUQDAM`). |
| 2 | `38:3` | `exegetical_note` | `(repeated verbatim in 40:7)` | `(repeated nearly verbatim in 40:7, omitting the initial waw before אֶשְׁאָלְךָ)` | `Job.xml`: `38:3` reads `וְאֶשְׁאָלְךָ`, whereas `40:7` reads `אֶשְׁאָלְךָ`. |
| 3 | `38:12` | `exegetical_note` | `ἑωσφόρος δὲ ἴδεν τὴν ἑαυτοῦ τάξιν.` | `ἑωσφόρος δὲ ἴδεν τὴν ἑαυτοῦ τάξιν (continuing into v. 13).` | Swete CSV `Job.38:12` ends with a comma (`τάξιν,`) leading into `Job.38:13`, not a period. |
| 4 | `38:14` | `exegetical_note` | `καὶ λαλητὸν αὐτὸν ἔθου ἐπὶ γῆς;.` | `καὶ λαλητὸν αὐτὸν ἔθου ἐπὶ γῆς;` | Removed stray `.` following Greek question mark `;` (matches Swete CSV verbatim). |
| 5 | `38:20` | `exegetical_note` | `εἰ δὲ καὶ ἐπίστασαι τρίβους αὐτῶν;.` | `εἰ δὲ καὶ ἐπίστασαι τρίβους αὐτῶν;` | Removed stray `.` after `;`. |
| 6 | `38:24` | `exegetical_note` | `ἢ διασκεδάννυται νότος εἰς τὴν ὑπ᾽ οὐρανόν;.` | `ἢ διασκεδάννυται νότος εἰς τὴν ὑπ᾽ οὐρανόν;` | Removed stray `.` after `;`. |
| 7 | `38:29` | `analytical` | `and [the] frost of [the] heavens—who bore it?` | `and [the] frost of [the] heavens—who bore it,` | Aligns `OAV` sentence continuity with `38:30` (`when like stone ...?`) and matches `OLV`/`ODV`. |
| 8 | `38:30` | `exegetical_note` | `πρόσωπον δὲ ἀσεβοῦς τίς ἔπτηξεν;.` | `πρόσωπον δὲ ἀσεβοῦς τίς ἔπτηξεν;` | Removed stray `.` after `;`. |
| 9 | `38:39` | `exegetical_note` | `ψυχὰς δὲ δρακόντων ἐμπλήσεις;.` | `ψυχὰς δὲ δρακόντων ἐμπλήσεις;` | Removed stray `.` after `;`. |

### B. `translations/ot/JOB/ch_39.json` (`7` edits)

| # | Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 10 | `39:3` | `exegetical_note` | `ὠδῖνας αὐτῶν ἐξαποστελεῖς;.` | `ὠδῖνας αὐτῶν ἐξαποστελεῖς;` | Removed stray `.` after `;`. |
| 11 | `39:15` | `exegetical_note` | `Qal תְּזוּרֶהָ (זוּר II H2115, ‘press down, squeeze, crush,’ cf. Isa 1:6; 59:5; Swete LXX-B σκορπιεῖ ‘will scatter’)` | `Qal תְּזוּרֶהָ (זוּר III H2115, ‘press down, squeeze, crush,’ cf. Judg 6:38; Isa 1:6; and related H2116 in Isa 59:5; Swete LXX-B σκορπιεῖ ‘will scatter’)` | `BrownDriverBriggs.xml`: `g.ay.aa` = `זוּר I` (*be a stranger*), `g.az.aa` = `זוּר II` (*be loathsome*, Job 19:17), `g.ba.aa` = **`זוּר III`** (*press down and out*). WLC: `H2115` = `Judg 6:38`, `Isa 1:6`, `Job 39:15` (`3×`); `Isa 59:5` is tagged `H2116` (`וְהַזּוּרֶה`). |
| 12 | `39:18` | `exegetical_note` | `hapax Hiphil מָרָא H4754` | `sole Hiphil verb מָרָא (H4754, treated as a hapax in BDB; note Strong’s H4754 also groups Zeph 3:1 מֹרְאָה under the same number)` | `BrownDriverBriggs.xml` (`m.dh.aa`) lists `מָרָא` only as Hiphil in `Job 39:18`, while WLC tags `Zeph 3:1` (`מֹרְאָה`) under `H4754` (`2×` raw tag count). |
| 13 | `39:20` | `exegetical_note` | `hapax נַחַר (‘snorting,’ H5170)` | `hapax masculine noun נַחַר (‘snorting,’ H5170; feminine cognate נַחֲרָה occurs once in Jer 8:16)` | `BrownDriverBriggs.xml`: `n.ct.ab` (`נַחַר` masc. = `Job 39:20` only) vs. `n.ct.ac` (`נַחֲרָה` fem. = `Jer 8:16` only); WLC assigns both to `H5170` (`2×` combined). |
| 14 | `39:21` | `exegetical_note` | `ἐκπορεύεται δὲ εἰς πεδίον ἐν ἰσχύι·.` | `ἐκπορεύεται δὲ εἰς πεδίον ἐν ἰσχύι·` | Removed stray `.` after Greek raised dot `·`. |
| 15 | `39:25` | `literary` | `At every blast of the trumpet it cries, “Aha!”` | `At every blast of the ram’s horn it cries, “Aha!”` | Preserves lexical consistency & anadiplosis for `שׁוֹפָר` (`H7782`) from `39:24` (`OLV`: `ram’s horn`) to `39:25` (matching `OAV`/`ODV`). |
| 16 | `39:29` | `exegetical_note` | `Qal חָפַר here belongs to חָפַר II (‘search out, spy out, reconnoiter,’ H2658, as in Josh 2:2–3—distinct from חָפַר I ‘dig/paw’ in v. 21; Swete LXX-B ζητεῖ τὰ σῖτα)` | `Qal חָפַר (חָפַר I H2658, here in its sense ‘search out, spy out, reconnoiter,’ as in Josh 2:2–3—contrasting with ‘dig/paw’ in v. 21, and distinct from homograph חָפֵר II ‘be ashamed,’ H2659; Swete LXX-B ζητεῖ τὰ σῖτα)` | `BrownDriverBriggs.xml`: `h.es.aa` (`mod="I"`, `H2658`) unites *dig* and *search for* (`Job 39:21, 29; Josh 2:2–3`); `h.et.aa` (`mod="II"`, `H2659`) is `חָפֵר` (*be abashed, ashamed*). |

---

## 3. Verified `Ketiv/Qere` Audit (`6/6` Pairs)

| # | Ref | WLC *Ketiv* (`Job.xml`) | WLC *Qere* (`Job.xml`) | WLC Note | Primary Tiers | Apparatus Status |
|---:|---|---|---|---|---|---|
| 1 | `38:1` | `מנ הסערה` *(2 words, medial `נ`)* | `מִן הַסְּעָרָה` *(with `paseq`)* | `n="M"` | Follows *Qere* | Full two-word *Ketiv* (`מנ הסערה`) & *Qere* documented verbatim |
| 2 | `38:12` | `ידעתה שחר` *(2 words, anarthrous)* | `יִדַּעְתָּה הַשַּׁחַר` | `n="1"`, `n="k"` | Follows *Qere* | Full two-word *Ketiv* (`ידעתה שחר`) & *Qere* documented verbatim |
| 3 | `38:41` | `ילדו` *(sg.)* | `יְלָדָיו` *(pl.)* | — | Follows *Qere* (`young-ones` / `young` / `fledglings`) | Both documented verbatim |
| 4 | `39:12` | `ישוב` *(Qal)* | `יָשִׁיב` *(Hiphil)* | `n="c"` (`בּוֹ`) | Follows *Qere* (`bring-back` / `bring home` / `haul in`) | Both documented verbatim |
| 5 | `39:26` | `כנפו` *(sg.)* | `כְּנָפָיו` *(pl./dual)* | — | Follows *Qere* (`wings`) | Both documented verbatim |
| 6 | `39:30` | `ואפרחו` *(sg.)* | `וְאֶפְרֹחָיו` *(pl.)* | *(note: `Job.xml` tags Qere `Ncmsc`, minor tag slip for plural `-āyw`)* | Follows *Qere* (`young-ones` / `young ones` / `chicks`) | Both documented verbatim |

---

## 4. Verified Divine Names, Suspended Letters & Special Markings (`Job.xml`)

- **Divine names in `ch 38`:** `H3068` = `1` (`38:1`), `H430` = `1` (`38:7`), `H410` = `1` (`38:41`); `H3069=0`, `H3050=0`, `H433=0`, `H7706=0`, `H136=0`, `H7585=0`.
- **Divine names in `ch 39`:** `H433` = `1` (`39:17`); `H3068=0`, `H3069=0`, `H3050=0`, `H430=0`, `H410=0`, `H7706=0`, `H136=0`, `H7585=0`.
- **Suspended letters (`x-suspended`, `n="7"`):** `Job 38:13` (`רְשָׁעִים`) and `Job 38:15` (`מֵרְשָׁעִים`) — confirmed `2` of exactly `4` across all `39` WLC XML books (`Judg 18:30`, `Ps 80:14`, `Job 38:13`, `Job 38:15`).
- **Other `Job.xml` notes verified:** `38:1` `n="M"`, `38:12` `n="1"` + `n="k"`, `38:27` `n="c"` (`שֹׁאָה`), `39:9` `n="1"` (`רֵּים` dagesh in resh), `39:11` `n="c"` (`בּוֹ`), `39:12` `n="c"` (`בּוֹ`), open `pe` breaks after `37:24` and `39:30`.
- **Structural / cantillation checks:** `38:1` prose (`is_poetry: false`, `0` `\n`); `38:2` `revia` (edited); `38:41` tricolon (`ole-weyored` at `צֵידוֹ` + `athnach` at `יְשַׁוֵּעוּ`); `39:25` tricolon (`revia` at `הֶאָח` + `athnach` at `מִלְחָמָה`).

---

## 5. Programmatic OT Frequency, Hapax & BDB Homonym Verification

### A. Exact WLC Whole-OT Counts (`sources/morphhb/wlc/*.xml`, excluding `x-ketiv`)
- **Confirmed exact hapax legomena (`1×` each, `17` terms):** `H4461` (`38:5`), `H2854` (`38:9`), `H5033` (`38:16`), `H96` (`38:28`), `H4575` (`38:31`), `H4189` (`38:31`), `H4216` (`38:32`), `H4896` (`38:33`), `H7907` (`38:36`), `H6171` (`39:5`), `H3491` (`39:8`), `H3387` (`39:8`), `H7443` (`39:13`), `H7483` (`39:19`), `H7439` (`39:23`), `H82` (`39:26`), `H5966` (`39:30`).
- **Confirmed `2×` terms:** `H2910` `טֻחָה` (`38:36`, `Ps 51:8`), `H7188` `קָשַׁח` (`39:16`, `Isa 63:17`), `H1572` `גָּמָא` (`39:24`, `Gen 24:17`), `H7263` `רֶגֶב` (`21:33`, `38:38`).
- **Confirmed `3×` terms:** `H2115` `זוּר` (`Judg 6:38`, `Isa 1:6`, `Job 39:15`), `H2385` `חֲזִיז` (`Job 28:26`, `38:25`, `Zech 10:1`), `H4875` `מְשֹׁאָה` (`Job 30:3`, `38:27`, `Zeph 1:15`), `H4165` `מוּצָק` (`1 Kgs 7:23, 37`, `Job 38:38`).
- **Confirmed rare stem:** `H3045` (`יָדַע`) Piel = `1×` in entire WLC (`Job 38:12` `יִדַּעְתָּה`).
- **Adjusted tag-conflation notes (`2` edits):** `H4754` (`39:18`: `Job 39:18` + `Zeph 3:1` in Strong’s) and `H5170` (`39:20`: masc. `נַחַר` in `Job 39:20` + fem. `נַחֲרָה` in `Jer 8:16`).

### B. BDB Roman-Numeral Homonyms (`sources/HebrewLexicon/BrownDriverBriggs.xml`)
- **Verified exact (`9`):** `עָנָה I` (`38:1`), `חָלַק I` (`38:24`, `39:17`), `תְּעָלָה I` (`38:25`), `כְּפוֹר II` (`38:29`), `חָלַם I` (`39:4`), `לוּן I` (`39:9`, `39:28`), `נֵץ II` (`39:26`), `מְצוּדָה II` (`39:28`).
- **Corrected (`2` edits):** `זוּר II` → **`זוּר III`** (`39:15`, `g.ba.aa` `mod="III"`) and `חָפַר II` → **`חָפַר I`** (`39:29`, `h.es.aa` `mod="I"`, contrasting with `חָפֵר II` `H2659`).

---

## 6. Swete LXX CSV Verification (`Job 38–39`, `39:31–35`)

- All `41` verses of `Job 38` and `30` verses of `Job 39` match `01-Swete_word_with_punctuations.csv` verbatim (`0` mismatches).
- All Greek quotations inside `exegetical_note` now match Swete verbatim including punctuation (`7` stray trailing `;.` / `·.` and `1` period-vs-comma at `38:12` resolved).
- **Ostrich (`39:13–18`):** Confirmed note accurately distinguishes pre-Hexaplaric OG omission from Theodotionic supplement present in Swete `LXX-B` (incl. verbatim `ἁσιδὰ καὶ νεσσά` at `39:13`).
- **Boundary shift (`39:30` / `39:31–35`):** Confirmed verbatim in Swete CSV:
  - `Job.39:31`: `Καὶ ἀπεκρίθη Κύριος ὁ θεὸς τῷ Ἰὼβ καὶ εἶπεν` (= MT `40:1`)
  - `Job.39:32`: `Μὴ κρίσιν μετὰ Ἱκανοῦ ἐκκλινεῖ; ἐλέγχων δὲ θεὸν ἀποκριθήσεται αὐτήν;` (= MT `40:2`)
  - `Job.39:33`: `Ὑπολαβὼν δὲ Ἰὼβ λέγει τῷ κυρίῳ` (= MT `40:3`)
  - `Job.39:34`: `Τί ἔτι ἐγὼ κρίνομαι, ... χεῖρα θήσω ἐπὶ στόματί μου.` (= MT `40:4`)
  - `Job.39:35`: `ἅπαξ λελάληκα, ἐπὶ δὲ τῷ δευτέρῳ οὐ προσθήσω.` (= MT `40:5`)
  - `Job.40:1`: `Ἔτι δὲ ὑπολαβὼν ὁ κύριος εἶπεν τῷ Ἰὼβ ἐκ τοῦ νέφους` (= MT `40:6`)

---

## 7. Sign-Off Note for Pass 2B / Pass 3

- Translation fidelity across all `71` verses (`OAV`/`OLV`/`ODV`) is clean, accurate, and ready for Pass 2B literary/poetic polish and Pass 3 final blind audit + `auditor_model` stamping.
- Note for Pass 3: `39:30` `data/ot/JOB/ch_39.json` carries the upstream OSHB morph tag `HC/Ncmsc/Sp3ms` on Qere `וְאֶפְרֹחָיו` (actually plural construct `-āyw`); translation tiers rightly follow the plural pointing and verb agreement (`יְעַלְעוּ`). `data/ot/JOB/ch_38.json` still holds the two upstream truncated `ketiv` strings (`הסערה`, `שחר`) flagged in `brief_JOB.md`; translation notes already print the full two-word Ketivs (`מנ הסערה`, `ידעתה שחר`).
