# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 21–24

- **Scope:** `json/ot/JER/ch_21.json` – `ch_24.json` (`94` verses: `38` poetry / `56` prose)
- **Charter:** `CHARTER.md` (v2.0) — `auditor_model: ""` preserved on all 4 chapters
- **Sources Verified Against:**
  - MT/WLC XML corpus: `sources\morphhb\wlc\*.xml` (`Jer.xml` + all 39 OT books for Strong’s counts)
  - BDB Lexicon XML: `sources\HebrewLexicon\BrownDriverBriggs.xml` (`mod=` homonym tags)
  - Swete LXX CSV (tab-delimited): `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Jer.21:1`–`24:10`)
  - SR-GNT NT source: `sources\SR\SR.tsv`
  - Project locks: `brief_JER.md` & `glossary_major_prophets.json`

---

## 1. Quantitative & Mechanical Verification Summary

| Check | Expected | Verified | Status |
|---|---|---|---|
| Verses (`ch 21 / 22 / 23 / 24`) | `14 / 30 / 40 / 10` (`94`) | `14 / 30 / 40 / 10` (`94`) | PASS |
| Poetry / Prose split | `38` poetry / `56` prose | `3 / 19 / 16 / 0 = 38` poetry; `11 / 11 / 24 / 10 = 56` prose | PASS |
| Divine Name (`H3068`) | `72 / 72 / 72` (`H3069=0`, `H3050=0`, `H136=0`) | `OAV YHWH=72`, `OLV Yahweh=72`, `ODV Yahweh=72`; `0` `LORD` | PASS |
| `H430` (`אֱלֹהִים`) | `10` | `10` | PASS |
| `H6635` (`צְבָאוֹת`) parity | `of hosts` (`OAV`/`OLV`), `of armies` (`ODV`) | `3/3` (`23:15, 23:16, 23:36`) match `JER 1–20` | PASS |
| Ketiv/Qere pairs | `7` vv / `8` pairs (`21:9, 21:12, 22:4, 22:6, 22:23 [2×], 23:18, 24:9`) | `7/7` vv / `8/8` pairs follow Qere in tiers & note K/Q | PASS |
| Typography & Charter Gates | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` stray markdown italics, exact `\n` parity | `0` violations across all 4 chapters | PASS |
| Word ratio (`0.85 <= ratio <= 4.20`) | All `94` vv × 3 tiers | `0` alerts | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch 21–24` | PASS |

---

## 2. Core Exegetical, Text-Critical & Lexical Checks

- **Hebrew / OSHB Morphology (`94` vv):** All main-text tiers (`OAV`/`OLV`/`ODV`) checked line-by-line against `Jer.xml` tokens and decoded OSHB morphology. All stem claims in `exegetical_note` verified exact. Noted OSHB quirk at **`23:36`** (`תִזְכְּרוּ` tagged `HVqi2ms` for 2mp; tiers rightly translate 2mp).
- **Cruces Verified:**
  - **`22:28–30`:** `עֶצֶב II` (`H6089b`, `1×` OT), `נָפַץ I` (`H5310a`), `עֲרִירִי` (`H6185`, `4×` OT), `צָלַח II` (`H6743b`, `55×` OT vs `I` `10×` OT).
  - **`23:5–6`:** `צֶמַח צַדִּיק` (`a righteous Branch [sprout]` / `a righteous Branch`, matching `H6780` lock); `יְהוָה צִדְקֵנוּ` (`YHWH Is Our Righteousness` / `Yahweh Is Our Righteousness`).
  - **`23:9`:** `רָחַף I` (`H7363a`, `1×` OT, Qal `grow soft, relax, shake`) vs `רָחַף II` (`H7363b`, `2×` OT, Piel `hover`).
  - **`23:23`:** Interrogative `הַאֱלֹהֵי` preserved in all 3 tiers vs declarative Swete `Jer.23:23` (`θεὸς ἐγγίζων ἐγώ εἰμι, καὶ οὐχὶ θεὸς πόρρωθεν`).
  - **`23:33–40`:** `מַשָּׂא` (`H4853a` `38×` / `H4853b` `27×`, `65×` combined) and `נָשָׁה II` (`H5382`, `6×` OT) / `נָשֹׁא` (`H5377` WLC tag) / `נָשָׂא` (`H5375`) pun verified.
- **Note on `23:33–38` `H4853`:** Glossary lists `oracle [burden]` / `oracle / burden`, while `23:33–38` intentionally foregrounds `burden` (`OAV: burden [oracle]`) to sustain the mockery wordplay culminating in v. 36 (`every person’s own word will become his burden`). Retained deliberately.
- **Note on `22:11` `מָלַךְ`:** `BrownDriverBriggs.xml` places `m.cd.ae` (`מָלַךְ` *vb. denom. be/become king*) under root `I. מלך` (`m.cd.aa mod="I"`, though `m.cd.ae` itself carries `mod="II"` as a sub-entry) opposite root `II. מָלַךְ` *counsel* (`m.ce.aa mod="II"`). Existing `מָלַךְ I` (`H4427a`) vs `מָלַךְ II` (`H4427b`) matches standard BDB root numbering and OSHB tags; retained.
- **Swete LXX CSV Verification:** All Greek quotes in `JER 21–24` `exegetical_note` verified directly against `01-Swete_word_with_punctuations.csv`. Confirmed:
  - **`Jer.23:7–8`** appear immediately after `23:6` in the digitized Swete CSV (matching the note’s exact distinction against Codex Vaticanus `LXX-B` / printed Old Greek order after `23:40`).
  - **`Jer.23:30–31`** are genuinely empty slots in Swete CSV, with `23:32` fusing v. 30’s opening (`διὰ τοῦτο ἰδοὺ ἐγὼ πρὸς τοὺς προφήτας`).
- **NT Citations Verified (`SR.tsv`):**
  - `Matt 1:11–12`: `Ἰεχονίας ἐγέννησεν τὸν Σαλαθιήλ` — exact (`22:30`).
  - `Luke 1:78`: `ἀνατολὴ ἐξ ὕψους` — exact (`23:5`).
  - `1 Cor 1:30`: `δικαιοσύνη` — exact (`23:6`).
  - `Acts 17:27`: `οὐ μακρὰν ἀπὸ ἑνὸς ἑκάστου ἡμῶν` — exact (`23:23`).
  - `Heb 4:12`: `Ζῶν γὰρ ὁ λόγος τοῦ Θεοῦ, καὶ ἐνεργὴς, καὶ τομώτερος` — exact (`23:29`).
- **WLC Structural Tags (`petuchah`/`setumah`/`paseq`):** Verified exact against `Jer.xml` (`ch. 20` ends with `x-pe`; `21:2, 10, 14`, `22:2, 5, 9, 10, 12, 17, 19, 27, 29`, `23:4, 6, 8, 13, 14, 18, 22, 29, 40`, `24:2, 7` = `x-samekh`; `23:15`, `24:3, 10` = `x-pe`; `x-paseq` at `21:7 [2×]`, `22:3, 6, 30`, `23:6, 19`, `24:8 [2×]`). Also verified `22:18` `n="q"` and `23:9` `n="c"` notes in `Jer.xml`.
- **Deuteronomistic / Cross-Reference Checks:** Verified `21:2` (`H5019` first occurrence in `JER`), `21:5` (`Deut 4:34; 5:15; 26:8` exact inversion), `21:1` (`38:1; 29:25; 37:3; 52:24`), `24:1` (`H1736` `7×` OT, `H4525` `7×` OT / `2×` Jer, `H3204` `7×` OT / `4×` Jer), `24:2` (`H1073` `1×` OT, `H1731` `7×` OT / `2×` Jer).

---

## 3. Itemized Surgical Edits Applied (`10` Edits — `exegetical_note` Only)

No main-text (`OAV`/`OLV`/`ODV`) errors were found across all `94` verses. All `10` surgical edits correct verified factual/count/BDB/morphological imprecisions inside `exegetical_note` (chiefly eliminating Ketiv+Qere double-counting artifacts from raw WLC scripts):

| # | Ref | Field | Edit Made & Source Basis |
|---:|---|---|---|
| 1 | `JER 22:23` | `exegetical_note` | `קָנַן H7077, 6× OT, 3× in Jeremiah` → **`קָנַן H7077, 5× OT, 2× in Jeremiah [22:23; 48:28]`** (WLC double-counted K `מקננתי` + Q `מְקֻנַּנְתְּ` in `22:23`). |
| 2 | `JER 22:30` | `exegetical_note` | Clarified `seven sons in Babylonian exile (1 Chr 3:17–18;` → **`seven sons in Babylonian exile (1 Chr 3:17–18, or eight if אַסִּיר is read as a proper name ‘Assir’ rather than ‘the captive’;`**. |
| 3 | `JER 23:10` | `exegetical_note` | `מְרוּצָה I H4794, 5× OT, 3× in Jeremiah` → **`מְרוּצָה I H4794, 4× OT, 2× in Jeremiah [8:6; 23:10]`** (WLC double-counted K/Q in `Jer 8:6`). |
| 4 | `JER 23:12` | `exegetical_note` | `דָּחָה H1760b, 11× OT, sole occurrence in Jeremiah` → **`דָּחַח H1760b, 1× OT hapax legomenon in BDB, by-form of דָּחָה H1760a [10× OT; 11× combined]`** (verified BDB `d.bc.aa` vs `d.bb.aa`). |
| 5 | `JER 23:14` | `exegetical_note` | `H8186, 5× OT, 3× in Jeremiah: 5:30; 18:13; here` → **`H8186, 4× OT: Hos 6:10 and 3× in Jeremiah [5:30; 18:13; here]`** (WLC double-counted K/Q in `Hos 6:10`). |
| 6 | `JER 23:26` | `exegetical_note` | `תַּרְמִית H8649b, 7× OT, 4× in Jeremiah` → **`תַּרְמִית H8649b, 5× OT, 3× in Jeremiah [8:5; 14:14; here], distinct from place-name תָּרְמָה H8649a in Judg 9:31`** (eliminates K/Q double-count in `14:14` and `H8649a` conflation). |
| 7 | `JER 23:29` | `exegetical_note` | `פָּצַץ / פּוּץ H6327d, 2× OT in this stem` → **`פָּצַץ / פּוּץ H6327d, 2× OT: here in Poel and Job 16:12 in Pilpel`** (verified `Job.xml` `HC/Vlw3ms/Sp1cs`). |
| 8 | `JER 23:36` | `exegetical_note` | Appended OSHB tagging quirk note: **`Note also an OSHB morphological tagging quirk: תִזְכְּרוּ (‘you [pl.] will mention’) is unequivocally 2mp despite being tagged HVqi2ms in WLC/OSHB.`** |
| 9 | `JER 23:39` | `exegetical_note` | Clarified BDB homonym numeral: `(tagged under homograph נָשָׁא II H5377 [‘deceive’] in WLC, while BDB lists נָשָׁא III [‘forget’] cross-referencing נָשָׁה II; here it functions morphologically as the infinitive absolute of נָשָׁה II…)` (verified BDB `n.fq.aa` vs `n.fr.aa`). |
| 10 | `JER 24:9` | `exegetical_note` | `metathesized form of זְוָעָה H2113 …, 7× OT, 5× in Jeremiah, followed here; identical K/Q recurs at 15:4; 29:18; 34:17;` → **`metathesized form זַעֲוָה H2189 [though WLC tags this Qere under H2113] of זְוָעָה H2113 …, 6× OT in Ketiv, 4× in Jeremiah [15:4; 24:9; 29:18; 34:17], followed here; identical K/Q recurs at 15:4; 29:18; 34:17, where the Qere is tagged H2189 as in Deut 28:25;`** (verified `Jer.xml` & `Deut.xml`). |

*(No edits required in `ch_21.json`.)*

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)`:**
  - `Ch 21: errors=0, warnings=0 | vv=14 poet=3 prose=11 auditor_model=''`
  - `Ch 22: errors=0, warnings=0 | vv=30 poet=19 prose=11 auditor_model=''`
  - `Ch 23: errors=0, warnings=0 | vv=40 poet=16 prose=24 auditor_model=''`
  - `Ch 24: errors=0, warnings=0 | vv=10 poet=0 prose=10 auditor_model=''`
  - `TOTALS: vv=94 (poet=38, prose=56) | H3068=72 H3069=0 | OAV=72 OLV=72 ODV=72`
- **`verify_major_prophets.py JER` (filtered to `ch 21..24`):** Only the 4 expected `[ERR] JER 21–24: missing auditor_model` notices; zero other errors or warnings.
