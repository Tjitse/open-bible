# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 13–16

> **Scope:** `json/ot/JER/ch_13.json`–`ch_16.json` (`4` chapters, `91` verses, `1,415` WLC tokens)  
> **Pass:** 2A — Exegetical, Morphological, Lexical & Apparatus Fidelity Audit  
> **Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`  
> **Primary Sources Verified Directly:** `sources/morphhb/wlc/Jer.xml` (+ all `39` WLC XML books for corpus frequencies), `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`) & `AugIndex.xml` & `LexicalIndex.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Jer.13:1–16:21`), and `sources/SR/SR.tsv`.  
> **Status:** `16` source-verified surgical edits applied; `auditor_model: ""` preserved on all `4` chapters (for Pass 3 stamp).

---

## 1. Quantitative Ground-Truth Verification (`ch 13–16`)

| Metric | Verified Ground Truth | Status |
|---|---:|---|
| Chapters / Verses | `4` / `91` (`27 + 22 + 21 + 21`) | Exact match (`Jer.xml` & JSON) |
| Poetry / Prose Split | **`47` poetry / `44` prose** | Exact match to `brief_JER.md` (`13:15–27`, `14:2–10, 17–22`, `15:5–21`, `16:19–20`) |
| Divine Name Tokens | **`49× H3068` + `1× H3069` (`14:13` `אֲדֹנָי יְהוִה`)** | `OAV YHWH=50`, `OLV Yahweh=50`, `ODV Yahweh=50`; `0` all-caps `LORD` |
| Compound `H136+H3069` (`14:13`) | `1` occurrence | `OAV` `Lord YHWH` / `OLV` `Lord Yahweh` / `ODV` `Sovereign Yahweh` |
| `H430` (`אֱלֹהִים`) | `11` tokens (`3+1+1+6`) | Exact match |
| Masoretic *Ketiv/Qere* | **`9` vv / `11` pairs** | `13:16 (1)`, `13:20 (2)`, `14:3 (1)`, `14:14 (2)`, `15:4 (1)`, `15:9 (1)`, `15:11 (1: שרותך/שֵׁרִיתִיךָ)`, `15:16 (1)`, `16:16 (1)` — all follow Qere & note K/Q |
| `x-paseq` Markers | **`7`** (`13:10`, `14:13`, `14:16`, `15:11`, `15:12`, `16:3`, `16:5`) | `7/7` documented in `exegetical_note` |
| Cross-verse Quote Balance | `ch 13: 8/8`, `ch 14: 5/5`, `ch 15: 4/4`, `ch 16: 7/7` | 100% balanced across all 3 tiers; `0` straight ASCII quotes; `0` markdown italics |
| Formatting / Register Gates | `0` `[...]`/`behold`/`shall`/contractions in `OLV`/`ODV` | Pass; exact `\n` line parity across all `91` vv; `0.85 <= word_ratio <= 4.20` |
| `auditor_model` | `""` on `ch 13–16` | Untouched (reserved for Pass 3) |

---

## 2. Glossary Lock & Book-Wide Consistency Note

- **Verified Locks:** `H3068` (`YHWH`/`Yahweh`), `H136+H3069` (`Lord YHWH`/`Lord Yahweh`/`Sovereign Yahweh`), `H430` (`God`/`gods`), `H5002` (`declaration of YHWH`/`declares Yahweh`), `H8451` (`instruction`/`Torah`/`law`), `H2617` (`steadfast love`), `H7965` (`peace`), `H7725` (`return`/`turn back`/`restore`), `H1285` (`covenant`), `H5771` (`iniquity`), `H2403` (`sin`), `H7451` (`evil`), `H127` (`ground`), `H776` (`earth`/`land`), `H5315` (`soul`/`life`).
- **Flagged (NOT altered to preserve book-wide parity with Pass 3-stamped `JER 1–12`):** `H6635` (`צְבָאוֹת`) appears at `15:16` and `16:9` as `of hosts` (`OAV`/`OLV`) and `of armies` (`ODV`), matching all `14` earlier occurrences in `JER 1–12` (`2:19` through `11:22`). `glossary_major_prophets.json` lists `Yahweh of Hosts` (`OLV`/`ODV`); any future capitalization/wording harmonization should be applied book-wide rather than introducing a seam at ch. 13.

---

## 3. Secondary Witness & Corpus Verification Summary

- **Swete LXX (`Jer.13:1–16:21` CSV):** Verified directly against `00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv` (all `91` slots align 1-to-1 with MT; only NFC/NFD Greek accent normalization differs from `data/ot/JER/ch_13..16.json`). Every quoted Greek reading in `exegetical_note` checked verbatim (`13:1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27`, `14:1–22`, `15:1–21`, `16:1–21`), catching `3` precision/grammatical slips (`13:1`, `14:17`, `16:19`).
- **BDB `BrownDriverBriggs.xml` (`mod=`) via `AugIndex.xml`:** Checked every Roman-numeral homonym cited or present in `ch 13–16` (`H1356 II`, `H5800 I`, `H7602 I`, `H8577a`, **`H6030b`**, `H3885 I`, `H3988 I`, **`H5034b`**, `H6565 I`, `H6105 I`, `H5892 I`, `H7489 II`, **`H2151b`**, `H3898 I`, **`H2617a`**, `H3563 I`, `H6679 I`, `H441 I/II`, **`H7122`**, `H4723 I/II`). Caught **3 flipped/wrong Strong's subtags** (`14:7`, `15:19`, `16:5`), **1 wrong root spelling** (`13:22`), and **1 conflated OSHB tag nuance** (`14:21`).
- **WLC 39-Book Corpus Frequency Checks:**
  - Confirmed true single-token hapax legomena: `H2272` (`חֲבַרְבֻּרֹתָיו`, `13:23`), `H1724` (`נִדְהָם`, `14:9`), `H2594` (`חֲנִינָה`, `16:13`), `H1770` (`דִּיג`, `16:16`).
  - Confirmed `2×` OT counts: `H1226` (`בַּצֹּרֶת`, `Jer 14:1; 17:8`), `H391` (`אַכְזָב`, `Jer 15:18; Mic 1:14`), `H4684` (`מַצְהָלָה`, `Jer 8:16; 13:27`).
  - Caught **`3` factual/omission errors** (`13:17` `H1830` is 2 tokens in 1 verse; `14:1` opening clause occurs `5×` incl. `1:2`; `14:8` `מִקְוֵה` also recurs at `50:7`; `14:12` `H1698` occurs **`17×`** in `JER`, not `15×`) + `16:5` `Amos 6:7` distinction (`H4797` `מִרְזַח` vs. `H4798` `מַרְזֵחַ`).
- **NT Citations (`SR.tsv`):** `6/6` confirmed accurate (`15:2` `Rev 13:10`; `15:7` `Matt 3:12`; `15:16` `Rev 10:9–10`; `16:2` `1 Cor 7:26`; `16:17` `Heb 4:13`; `16:20` `Acts 19:26`).

---

## 4. Itemized Surgical Edits Applied (`16` Edits)

| # | Ref | Field | Before | After | Basis |
|---:|---|---|---|---|---|
| 1 | `13:1` | `exegetical_note` | `Swete LXX passive ἐν ὕδατι οὐ διελεύσεται ‘it shall not pass through water’` | `Swete LXX intransitive ἐν ὕδατι οὐ διελεύσεται ‘it will not pass through water’` | `διελεύσεται` is deponent middle/intransitive, not passive voice |
| 2 | `13:13` | `exegetical_note` | `Preceded by a Masoretic setumah (with a minor WLC accent note), springs` | `Carries a minor WLC accent note (n=c; L vs. BHS) and springs` | `Jer.xml` has NO `x-samekh` before `13:13` (it sits internally inside `13:12`) |
| 3 | `13:17` | `exegetical_note` | `דָּמַע H1830—hapax verb!` | `דָּמַע H1830—root occurring only in this verse, 2 tokens!` | WLC has `2` tokens (`וְדָמֹעַ תִּדְמַע`) in this single verse |
| 4 | `13:22` | `exegetical_note` | `קָרָה II H7122` | `קָרָא II H7122` | BDB `s.cz.aa` lists `H7122` under `קָרָא II` (not `קָרָה II`, `H7136`) |
| 5 | `14:1` | `exegetical_note` | `recurring only in 46:1; 47:1; 49:34` | `recurring elsewhere in the OT only in 1:2; 46:1; 47:1; 49:34` | WLC 39-book scan: `5×` total, including `Jer 1:2` |
| 6 | `14:7` | `exegetical_note` | `עָנָה I H6030a` | `עָנָה I H6030b` | `Jer.xml` & `AugIndex`: `עָנָה I` (BDB `p.dt.aa`) = `H6030b`; `H6030a` = `עוּן` (‘dwell’) |
| 7 | `14:8` | `exegetical_note` | `H4723, recurring at 17:13; Swete LXX` | `H4723, exact title recurring at 17:13; cf. ‘hope of their fathers’ in 50:7; Swete LXX` | WLC `Jer.xml`: `מִקְוֵה` (`H4723b`) also recurs as a divine title at `50:7` |
| 8 | `14:12` | `exegetical_note` | `recurring 15× across Jeremiah` | `recurring 17× across Jeremiah` | WLC `Jer.xml`: `17` occurrences (`14:12; 21:6,7,9; 24:10; 27:8,13; 28:8; 29:17,18; 32:24,36; 34:17; 38:2; 42:17,22; 44:13`) |
| 9 | `14:17` | `exegetical_note` | `and omits בְּתוּלַת (‘virgin’).` | `and omits גָּדוֹל (‘great’) and בְּתוּלַת (‘virgin’).` | Swete `Jer.14:17` omits `גָּדוֹל` alongside `בְּתוּלַת` |
| 10 | `14:21` | `exegetical_note` | `נָבֵל H5034, distinct from Qal ‘wither’` | `נָבַל II H5034b, distinct from נָבֵל ‘wither’; OSHB conflates both under H5034a` | BDB separates `נָבַל II` (`n.an.aa`, `mod='II'`, Pi. *treat with contumely*) from `נָבֵל` (`n.ao.aa`, *wither*) |
| 11 | `15:10` | `literary` | `I have not lent, nor have I borrowed,` | `I have not lent, nor have they lent to me,` | Formal-equivalence fidelity to 3cp `וְלֹא־נָשׁוּ בִי` |
| 12 | `15:14` | `literary` | `that will burn forever against you.”` | `that will burn against you.”` | **Substantive fix:** MT `15:14` lacks `עַד־עוֹלָם` (‘forever’, imported from parallel `17:4`); Swete also lacks `εἰς τὸν αἰῶνα` |
| 13 | `15:19` | `exegetical_note` | `זָלַל I H2151a, distinct from homograph ‘shake’` | `זָלַל II H2151b, distinct from homograph ‘shake’` | **BDB flip fix:** `g.bl.aa` `mod='II'` (`H2151b`) = *worthless*; `g.bk.aa` `mod='I'` (`H2151a`) = *shake* |
| 14 | `16:5` | `exegetical_note` | `only here and Amos 6:7` | `only here and Amos 6:7 (as מִרְזַח H4797)` | WLC distinguishes `H4798` (`Jer 16:5`) from `H4797` (`Amos 6:7`) |
| 15 | `16:5` | `exegetical_note` | `חֶסֶד II H2617b, distinct from homograph ‘reproach’` | `חֶסֶד I H2617a, distinct from homograph ‘reproach’` | **BDB flip fix:** `h.ed.ab` `mod='I'` (`H2617a`) = *steadfast love*; `h.ee.ab` `mod='II'` (`H2617b`) = *reproach* |
| 16 | `16:19` | `exegetical_note` | `Swete LXX adds εἴδωλα ‘idols’` | `Swete LXX renders הֶבֶל as εἴδωλα ‘idols’` | Swete `Jer.16:19` translates `הֶבֶל` with `εἴδωλα`, rather than adding it alongside |

---

## 5. Post-Edit Verification

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (`ch 13–16`):**
  - `ch 13: ([], [])` — `0` errors, `0` warnings
  - `ch 14: ([], [])` — `0` errors, `0` warnings
  - `ch 15: ([], [])` — `0` errors, `0` warnings
  - `ch 16: ([], [])` — `0` errors, `0` warnings
- **`verify_major_prophets.py JER` (filtered to `ch 13–16`):** `0` translation/apparatus errors and `0` warnings; only the `4` expected `[ERR] JER 13..16: missing auditor_model` notices remain for Pass 3 stamping. *(Note: concurrent work wrote `ch_25.json`, whose `JER 25:21` warning is outside scope.)*
- **Note on `13:20`, `14:14`, `15:11`:** Preceded/closed by `x-samekh` in `Jer.xml` (`14:14` already describes itself as a single-verse Masoretic paragraph). No inaccurate marker claims remain anywhere in `ch 13–16`.
