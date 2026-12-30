# Pass 2A Audit Report — Ezekiel (`EZK`) Chapters 17–20

**Scope:** `translations/ot/EZK/ch_17.json` through `ch_20.json` (`114` verses: `14` poetic [`19:1–14`] / `100` prose)  
**Charter:** `CHARTER.md` v2.0 | **Brief:** `data/ot/EZK/brief_EZK.md` | **Glossary:** `data/ot/glossary_major_prophets.json`  
**Primary Witnesses Verified Directly:** WLC/OSHB `sources/morphhb/wlc/Ezek.xml` + full 39-book WLC XML corpus, `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` via `LexicalIndex.xml`), Swete LXX CSVs (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, book code `Eze`), and `sources/SR/SR.tsv`.  
**`auditor_model`:** Untouched (`""` on all 4 chapters — reserved for Pass 3).

---

## 1. Summary Counts (Verified Exact Against WLC & Brief)

| Metric | Ch 17 | Ch 18 | Ch 19 | Ch 20 | Total (`17–20`) | Status |
|---|---:|---:|---:|---:|---:|---|
| Verses | 24 | 32 | 14 | 44 | **114** | Exact |
| Poetry / Prose | 0 / 24 | 0 / 32 | 14 / 0 | 0 / 44 | **14 / 100** | Exact |
| `H3068` (`יְהֹוָה` / `YHWH`) | 5 | 1 | 0 | 11 | **17** | Exact |
| `H3069` (`יְהוִה` / `אֲדֹנָי יְהוִה`) | 5 | 5 | 0 | 11 | **21** | Exact (`17:9`, `20:39` Leningrad `יְהֹוִה` verified!) |
| Total `OAV YHWH` / `OLV Yahweh` / `ODV Yahweh` | 10 / 10 / 10 | 6 / 6 / 6 | 0 / 0 / 0 | 22 / 22 / 22 | **38 / 38 / 38** | Exact |
| `H136` (`אֲדֹנָי`) total / standalone | 5 / 0 | 7 / **2** (`18:25, 29`) | 0 / 0 | 11 / 0 | **23 / 2** | Exact |
| `H430` (`אֱלֹהִים`) | 0 | 0 | 0 | 4 | **4** | Exact |
| `בֶּן־אָדָם` (`son of man` / `mortal`) | 1 (`17:2`) | 0 | 0 | 3 (`20:3, 4, 27`) | **4** | Exact (`OAV`/`OLV` lowercase `son of man`, `ODV` `mortal`) |
| Masoretic *Ketiv/Qere* (v / p) | 1 / 1 (`17:21`) | 4 / 4 (`18:20, 21, 24, 28`) | 0 / 0 | 0 / 0 | **5 / 5** | All 5 follow Qere & note K/Q |
| `petuchah` / `setumah` tags | 2 `פ` / 3 `ס` | 1 `פ` / 4 `ס` | 2 `פ` / 0 `ס` | 1 `פ` / 2 `ס` | **6 `פ` / 9 `ס`** | **15 / 15** verified exact |

### Formatting, Charter & Glossary Gates
- **All-caps `LORD`:** `0`
- **ASCII straight quotes (`'` / `"`):** `0`
- **Single brackets `[...]` in `OLV`/`ODV`:** `0`
- **Balanced curly quotes (`“ ”` and non-apostrophe `‘ ’` per chapter):** `100%` balanced across all 3 tiers (`ch 17`: `“3/3` `‘4/4`; `ch 18`: `“1/1` `‘4/4`; `ch 19`: `“1/1` `‘1/1`; `ch 20`: `“6/6` `‘4/4` with standard alternating 3-level nested quotes in `20:5, 7, 18–20, 29, 32`)
- **Line parity (`\n`) & word-ratio (`[0.85, 4.20]`):** `114 / 114` exact
- **Archaism/contraction bans (`behold`, `shall`, contractions in `OLV`/`ODV`):** `0`
- **Stray markdown italics in `exegetical_note`:** `0`
- **Glossary locks (`H136+H3069`, `H1544`, `H8251`, `H6588`, `H5771`, `H7015`, `H2534`, `H3617`, `H7725`, `H5002`, `H3541+H559`):** `0` violations

---

## 2. Verified Apparatus Checks

### 2.1 BDB Roman-Numeral Homonyms (`BrownDriverBriggs.xml` `mod=` via `LexicalIndex.xml`)
All cited Roman-numeral entries verified exact: `בַּד II` (`H905`), `גּוּר II` (`H1482`), `גָּזַל I` (`H1497`), `הֵן II` (`H2005`), `חָבַל I/II` (`H2254`), `חוּד II` (`H2330`), `חָלַל I/II/III` (`H2490`), `חָרֵב I/II` (`H2717`), `אַיִל I–IV` (`H352`), `כְּנַעַן I/II` (`H3667`), `מָאַס I/II` (`H3988`), `מִדְבָּר I/II` (`H4057`), `מַעַל I` (`H4604`), `מְצוֹדָה I/II` (`H4685`), `מְצוּדָה I/II` (`H4686`), `מָשַׁל I/II/III` (`H4910/4911`), `נָסַךְ I/III` (`H5258`), `נָשִׂיא I/II` (`H5387`), `עָזַב I/II` (`H5800`), `פּוּץ I/II` (`H6327`), `פָּרַח I` (`H6524`), `פָּרַר I/II` (`H6565`), `צְבִי I/II` (`H6643`), `צָלַח I/II` (`H6743`), `תִּקְוָה I/II` (`H8615`).

### 2.2 WLC 39-Book Corpus Frequencies & Hapax Legomena
All `13` claimed biblical hapax legomena (`H3242`, `H6851`, `H3719`, `H7082`, `H4015`, `H8524`, `H2326`, `H2258b`, `H3833b`, `H5474`, `H6058`, `H1117`, `H4562`) verified `OT=1`. All rare-word counts, book-exclusive counts, `נָשָׂא יָד` (`7×` in `ch. 20`), `תָּכַן` (`9/18` in `EZK`), `Ezek.18.29` `note n="1"` (`יִתָּכְנּוּ`), and `17:9`/`20:39` `יְהֹוִה` pointing verified exact — **except `18:7` `H2258a`** (fixed below).

### 2.3 Swete LXX (`Eze.17:1–20:44`, noting `Eze.20:45–49 = MT 21:1–5`)
All Swete `Eze` citations verified directly against the CSV dump (`119` entries, `Eze.17:1–20:49`) — **except `20:28`**, where `τοῖς θεοῖς αὐτῶν` replaces `זִבְחֵיהֶם` rather than adding to it (fixed below).

### 2.4 NT Citations (`sources/SR/SR.tsv`)
All `18` NT verses cited across `EZK 17–20` (`Matt 13:32`, `Mark 4:32`, `Luke 13:19`, `Luke 1:52`, `Rom 2:6`, `Rom 2:24`, `Rom 10:5`, `Gal 3:12`, `1 Tim 2:4`, `2 Pet 3:9`, `Acts 7:39`, `Acts 7:42`, `2 Cor 2:15`, `2 Cor 6:17`, `Eph 5:2`, `Phil 4:18`, `Rev 10:5–6`) verified verbatim against `SR.tsv`.

---

## 3. Surgical Edits Applied (`4` Edits Across `3` Files; `ch_17.json` Clean)

| # | File / Verse | Field | Issue Confirmed | Before → After |
|---:|---|---|---|---|
| 1 | `ch_18.json` `18:7` | `exegetical_note` | **Numerical error:** Masculine `חֲבֹל` (`H2258a`) occurs **3×** OT (`18:12, 16; 33:15`), NOT `4×` (`4×` is combined with fem. hapax `חֲבֹלָה` `H2258b` at `18:7`). | `whose masculine form חֲבֹל H2258a occurs strictly 4× OT—all 4 in Ezekiel: 18:7, 12, 16; 33:15` → `whose masculine counterpart חֲבֹל (H2258a) occurs strictly 3× OT (18:12, 16; 33:15)—4× combined in EZK/OT` |
| 2 | `ch_18.json` `18:13` | `exegetical_note` | **Morphological label precision:** `וָחָי` (`HC/Vqq3ms`) carries prefixed *waw* (`Weqatal`), so `Asyndetic` and bare `Qatal` were imprecise. | `Asyndetic וָחָי (Qatal of חָיַי H2425, echoed in v. 24)` → `Unmarked interrogative וָחָי (Weqatal of חָיַי H2425, echoed in v. 24)` |
| 3 | `ch_19.json` `19:12` | `exegetical_note` | **Verb count omission:** `19:12` contains **six** finite verbs of ruin (missed Qal `וְיָבֵשׁוּ` `H3001` paired with `הִתְפָּרְקוּ`). | `Unleashes five stark verbs of ruin: ... Hithpael הִתְפָּרְקוּ (‘were torn/broken off’, פָּרַק H6561, 10× OT, plural predicate before collective מַטֵּה עֻזָּהּ ...)` → `Unleashes six stark verbs of ruin: ... Hithpael הִתְפָּרְקוּ (‘were torn/broken off’, פָּרַק H6561, 10× OT) and Qal וְיָבֵשׁוּ (‘and withered’, יָבֵשׁ H3001; plural predicates before collective מַטֵּה עֻזָּהּ ...)` |
| 4 | `ch_20.json` `20:28` | `exegetical_note` | **Swete LXX precision error:** `Eze.20:28` omits the entire clause `וַיִּתְּנוּ שָׁם כַּעַס קָרְבָּנָם`, **replaces** `זִבְחֵיהֶם` with `τοῖς θεοῖς αὐτῶν` (does not add it), and omits `αὐτῶν` after `ὀσμὴν εὐωδίας`. | `(כַּעַס H3708a, omitted in Swete LXX, which instead adds τοῖς θεοῖς αὐτῶν ‘to their gods’).` → `(כַּעַס H3708a): Swete LXX omits the entire clause וַיִּתְּנוּ שָׁם כַּעַס קָרְבָּנָם, replaces ‘their sacrifices’ with τοῖς θεοῖς αὐτῶν (‘to their gods’), and omits ‘their’ after ὀσμὴν εὐωδίας.` |

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `ch_17`: `auditor_model=''` | `vv=24 (poet=0, prose=24)` | `errs=[] warns=[]`
  - `ch_18`: `auditor_model=''` | `vv=32 (poet=0, prose=32)` | `errs=[] warns=[]`
  - `ch_19`: `auditor_model=''` | `vv=14 (poet=14, prose=0)` | `errs=[] warns=[]`
  - `ch_20`: `auditor_model=''` | `vv=44 (poet=0, prose=44)` | `errs=[] warns=[]`
- **`verify_major_prophets.py EZK` (filtered to `ch 17..20`):**
  - Only the 4 expected `[ERR] EZK 17–20: missing auditor_model` notices; `0` other errors, `0` warnings.
