# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 41–44

> **Scope:** Exegetical, Morphological, Lexical & Apparatus Fidelity Audit (`ch_41.json` – `ch_44.json`, **`83` vv**, **`1,629` WLC/OSHB tokens**).  
> **Governance:** Strictly bound by `CHARTER.md` (v2.0), `data/ot/JER/brief_JER.md`, and `data/ot/glossary_major_prophets.json`.  
> **Primary Witnesses Verified:** WLC/OSHB XML (`sources/morphhb/wlc/Jer.xml` + all `39` OT book XML files, excluding `VerseMap.xml`), **Brown–Driver–Briggs** (`sources/HebrewLexicon/BrownDriverBriggs.xml` + `LexicalIndex.xml`), **Swete LXX (1909–1930) CSVs** (`sources/LXX-Swete-1930/`, **`MT 41–44` = `Swete Jer.48:1–51:30`**, plus `Jer.7:18` and `51:31–35`), and **SR-GNT** (`sources/SR/SR.tsv`, `Rev 13:10`).  
> **`auditor_model`:** Preserved as `""` on all four chapters (reserved for Pass 3).

---

## 1. Quantitative & Structural Parity Summary

| Chapter | Vv | WLC Tok | Prose/Poetry | `H3068` (WLC/OAV/OLV/ODV) | `H3069` | `H136` | `H430` | `H6635` (OAV/OLV/ODV) | K/Q Pairs | `auditor_model` |
|---:|---:|---:|---:|---|---:|---:|---:|---|---:|---|
| **41** | 18 | 361 | 18 / 0 | `1 / 1 / 1 / 1` | 0 | 0 | 0 | `0 / 0 / 0` | 1 (`41:17`) | `""` |
| **42** | 22 | 408 | 22 / 0 | `20 / 20 / 20 / 20` | 0 | 0 | 14 | `2 / 2 / 2` (`42:15, 18`) | 2 (`42:6, 20`) | `""` |
| **43** | 13 | 237 | 13 / 0 | `7 / 7 / 7 / 7` | 0 | 0 | 6 | `1 / 1 / 1` (`43:10`) | 2 (`43:10, 11`) | `""` |
| **44** | 30 | 623 | 30 / 0 | `14 / 14 / 14 / 14` | **1** (`44:26`) | **1** (`44:26`) | 9 | `4 / 4 / 4` (`44:2, 7, 11, 25`) | 0 | `""` |
| **Total** | **83** | **1,629** | **83 / 0** | **`42 + 1 H3069 = 43/43/43`** | **1** | **1** | **29** | **`7 / 7 / 7`** | **5 / 5** | `""` |

### Verified Formatting, Register & Glossary Gates
- **Divine Name & `LORD`:** `43/43/43` exact `YHWH`/`Yahweh`/`Yahweh` parity (including `44:26` compound `אֲדֹנָי יְהוִה` [`H136+H3069`], #9 of 14 in `JER`: `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`); `0` all-caps `LORD` / `Lord GOD` in main tiers.
- **`H6635` Parity Lock:** `7/7/7` exact (`of hosts` in `OAV`/`OLV`, `of armies` in `ODV` across `42:15, 18; 43:10; 44:2, 7, 11, 25`).
- **Prose/Poetry & Ratios:** `83` prose / `0` poetry, `0` unexpected `\n`, `0` word-ratio alerts (`0.85 <= word_ratio <= 3.20` on all 83 verses).
- **Typography & Register:** `0` ASCII straight quotes (`'`/`"`), `100%` chapter-balanced curly double quotes (`“ ”`: `ch 41`: `2/2/2/0`, `ch 42`: `4/4/4/0`, `ch 43`: `2/2/2/0`, `ch 44`: `5/5/5/0`), `0` single `[...]` in `OLV`/`ODV`, `0` `behold`/`shall`/contractions in `OLV`/`ODV`, `0` markdown `*`/`_` in `exegetical_note`, `0` doubled words, `100%` NFC Greek, `0` bare OXIA codepoints.

---

## 2. Primary-Source Apparatus & Crux Checks Verified

### A. Ketiv / Qere (`5 / 5` Verified vs. `Jer.xml`)
| Ref | *Ketiv* (`catchWord`) | *Qere* (`x-qere`) | Strong’s | Status |
|---|---|---|---|---|
| `41:17` | `כמו/הם` | `כִּמְהָ֔ם` | `H3643` | Primary tiers follow Qere (`Chimham`); both cited in note |
| `42:6` | `אנו` | `אֲנַ֜חְנוּ` | `H580` / `H587` | Primary tiers follow Qere (`we`); both cited in note |
| `42:20` | `התעתי/ם` | `הִתְעֵיתֶם֮` | `H8582` | Primary tiers follow Qere; WLC `n="k"` note verified; both cited |
| `43:10` | `שפרור/ו` | `שַׁפְרִיר֖/וֹ` | `H8237` | Primary tiers follow Qere (hapax `1× OT`); both cited in note |
| `43:11` | `ו/בא/ה` | `וּ/בָ֕א` | `c/H935` | Primary tiers follow Qere (`weqatal`); both cited in note |

### B. Masoretic Markers, Swete LXX (`Jer.48:1–51:30`), `SR.tsv`, DSS & BDB
- **Masoretic `x-pe`, `x-samekh`, `x-paseq`:** Verified 100% against `Jer.xml` across all 83 verses (`ch 41`: `0 x-pe, 4 x-samekh, 4 x-paseq`; `ch 42`: `0 x-pe, 3 x-samekh, 2 x-paseq, n="k" at 42:20`; `ch 43`: `0 x-pe, 3 x-samekh, 0 x-paseq`; `ch 44`: `2 x-pe [44:19, 25], 8 x-samekh, 7 x-paseq [incl. 2× at 44:26]`).
- **Swete LXX (`Jer.48:1–51:30`, plus `Jer.7:18` & `51:31–35`):** Verified directly against `00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv`. Every omission/plus, Greek quote, and proper-name transliteration verified (two minor precision edits applied at `43:2` and `43:12` below). `Jer.7:18` `τῇ στρατιᾷ τοῦ οὐρανοῦ` vs. `Jer.51:17–19, 25` `τῇ βασιλίσσῃ τοῦ οὐρανοῦ` confirmed exact. `Jer.51:31–35` = `MT 45:1–5` confirmed exact.
- **NT Citation (`SR.tsv`):** `43:11` note’s `Rev 13:10` citation verified exact against `sources/SR/SR.tsv` (`Εἴ τις εἰς αἰχμαλωσίαν, ὑπάγει· εἴ τις ἐν μαχαίρῃ ἀποκτείνει...`).
- **DSS Bounds:** Zero Qumran fragment citations present in `ch_41.json`–`ch_44.json` (no unverified claims).
- **WLC OT Frequencies & Hapax Checks (All `39` Book XMLs, No K/Q Double Counts):** All `49` Strong’s frequency/hapax claims checked programmatically against body tokens (`./o:w`) vs. `x-qere` tokens (`41:17` `H1628` `1×`, `43:9` `H4423` `1×`, `43:10` `H8237` `1×`, `44:21` `H7002` `1×`, `44:30` `H6548` `1×`, etc.). Two counts corrected (`42:12` `H7356b`, `44:3` `H6999` in ch. 44).
- **BDB Roman-Numeral Homonym Audit:** All `36` Strong’s/BDB entries verified directly against `BrownDriverBriggs.xml` (`mod=`) and `LexicalIndex.xml`. One Roman-numeral slip corrected (`42:1` `קָטֹן H6996b`); `42:6` (`טוֹב III H2896b`, `רַע II H7451b`) verified matching `i.ai.ac` (`mod="III"`) and `t.dq.ad` (`mod="II"`).
- **Cross-References:** `2 Kgs 25:25–26`, `2 Sam 12:31`, `2 Sam 19:38–41 [EV 19:37–40]`, `2 Sam 24:14`, `1 Kgs 15:22`, `Num 30:3, 7–16`, `Deut 4:27; 13:7; 28:62, 64`, `2 Kgs 18:32`, `Gen 34:30`, `Ps 22:26; 51:19; 105:12`, `Isa 57:15`, `Ezek 30:18`, `Jer 5:7; 7:18; 16:6; 40:16; 46:14, 19; 47:5` verified against WLC XML.
- **`44:17–19, 25` *Queen of Heaven* (`לִמְלֶכֶת הַשָּׁמַיִם`):** Main tiers accurate across all 4 occurrences (`Queen of the Heavens` `OAV` / `Queen of Heaven` `OLV`/`ODV`); phonological inaccuracy in `44:17` note regarding `bōšet` vowels corrected (Edit #8 below).

---

## 3. Itemized Surgical Edits Applied (`9` Replacements Across `4` Files)

| # | Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | **`41:5`** | `exegetical_note` | `[5:7; 16:6; 41:5; 47:5]—a folk grief practice` | `[5:7 in the sense ‘throng/troop together’; 16:6; 41:5; 47:5 as mourning laceration]—a folk grief practice` | WLC `Jer 5:7` (`יִתְגֹּדָדוּ` into harlot’s house) + BDB `c.ao.aa` |
| 2 | **`42:1`** | `exegetical_note` | `BDB קָטָן I H6996b` | `BDB קָטֹן H6996b` | BDB `s.be.ad` `קָטֹן` has `mod=""` (no Roman numeral `I`; `קָטָן I` is `s.be.ab` = `H6996a`) |
| 3 | **`42:12`** | `exegetical_note` | `plural of רֶחֶם ‘womb’, 40× OT, 2× in Jeremiah [16:5; here]` | `plural of רֶחֶם ‘womb’, 39× OT, 2× in Jeremiah [16:5; here]` | WLC OT body-token count of `H7356b` = `39` (`40` double-counted `2 Sam 24:14` K/Q) |
| 4 | **`43:2`** | `exegetical_note` | `Swete LXX Jer.50:2 renders Ἀζαρίας υἱὸς Μαασσαίου in both passages` | `Swete LXX Jer.50:2 renders Ἀζαρίας υἱὸς Μαασσαίου; cf. Jer.49:1 Μαασαίου` | Swete CSV spells single `σ` in `Jer.49:1` vs. double `σσ` in `Jer.50:2` |
| 5 | **`43:12`** | `exegetical_note` | `leveled to 3ms καύσει ‘he will burn’ in Swete LXX Jer.50:12` | `leveled to 3ms καύσει πῦρ ‘he will kindle a fire’ in Swete LXX Jer.50:12` | Swete CSV `Jer.50:12` distinguishes `καύσει πῦρ` from following `ἐνπυριεῖ` |
| 6 | **`44:3`** | `exegetical_note` | `dominating ch. 44 with 9 occurrences!` | `dominating ch. 44 with 10 occurrences [vv. 3, 5, 8, 15, 17, 18, 19, 21, 23, 25], plus the cognate hapax noun קִטֵּר H7002 in v. 21!` | WLC `Jer.xml` ch. 44 has `10` tokens of `H6999` + `1` token of `H7002` |
| 7 | **`44:10`** | `exegetical_note` | `cf. Ps 51:19; Isa 57:15` | `cf. Isa 57:15 נִדְכָּאִים; cognate דָּכָה H1794 in Ps 51:19` | WLC XML: `Ps 51:19` reads `וְנִדְכֶּה` (`H1794`), not `דָּכָא` (`H1792`); `Isa 57:15` reads `נִדְכָּאִים` (`H1792`) |
| 8 | **`44:17`** | `exegetical_note` | `The Masoretes deliberately pointed malkat (‘queen’) as mĕleket using the vowels of bōšet (‘shame’, or conflating with mĕleʾket ‘workmanship’);` | `The unusual vocalization mĕleket (contrast expected construct malkat ‘queen’) is commonly explained either as conflation with mĕleʾket (‘workmanship/service’, cf. Jer 7:18 LXX τῇ στρατιᾷ τοῦ οὐρανοῦ ‘the host of heaven’) or as a deliberate scribal alteration echoing the dysphemistic pattern of bōšet (‘shame’, though bōšet’s own ō–e vowels would yield mōleket);` | Phonological accuracy (`bōšet` vowels are *holem–segol*, not *sheva–segol–segol*) + Swete `Jer.7:18` |
| 9 | **`44:25`** | `analytical` | `You [m.pl.] and your wives—both you have spoken with your mouths` | `You [m.pl.] and your wives—and you have spoken with your mouths` | WLC `Jer.44.25` reads `וַתְּדַבֵּרְנָה` (no Hebrew `גַּם`/`both`) |

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)`:**
  - `CH 41`: `auditor_model=''` | `vv=18` | `([], [])` — **0 errors, 0 warnings**
  - `CH 42`: `auditor_model=''` | `vv=22` | `([], [])` — **0 errors, 0 warnings**
  - `CH 43`: `auditor_model=''` | `vv=13` | `([], [])` — **0 errors, 0 warnings**
  - `CH 44`: `auditor_model=''` | `vv=30` | `([], [])` — **0 errors, 0 warnings**
- **`pipeline/verify_major_prophets.py JER` (filtered to `JER 41–44`):**
  - **0 errors, 0 warnings**, except the **4 expected** `[ERR] JER 41..44: missing auditor_model` notices.
- **Post-edit hygiene assertions:** `auditor_model == ""`, `0` ASCII quotes, balanced curly quotes across all 4 fields, `100%` NFC, `0` bare OXIA.
- **Scope:** Only `translations/ot/JER/ch_41.json`–`ch_44.json` and `exports/audit/OT_JER_41_44_pass2a.md` were created or modified.
