# Pass 2A Fidelity & Apparatus Audit — Jeremiah (`JER`) Chapters 49–52

> **Batch Scope:** **Final Jeremiah Pass 2A Audit Batch** — `JER 49–52` (`4` chapters, `183` verses: `141` poetic / `42` prose)
> **Governance:** `CHARTER.md` (v2.0) & `data\ot\JER\brief_JER.md`
> **Auditor Stamp Policy:** `"auditor_model": ""` **preserved untouched** on all 4 chapters (`ch_49.json`–`ch_52.json`) per Pass 2A instructions.
> **Outcome:** **8 surgical, source-verified edits applied** (all in `exegetical_note` fields: 2 BDB homonym corrections, 1 WLC frequency correction, 2 frequency/token clarifications, 3 `2 Kgs` “verbatim” precision tightenings). **0** translation-tier errors, **0** divine-name or `H6635` discrepancies, **0** K/Q omissions, **0** bare OXIA codepoints, **0** hygiene defects.

---

## 1. Quantitative & Lock Verification Summary

| Metric / Gate | Brief / Target | Verified Ground Truth (`JER 49–52`) | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `183` vv | `ch_49` (`39`), `ch_50` (`46`), `ch_51` (`64`), `ch_52` (`34`) = **`183` vv** | PASS |
| Poetic / Prose Lock | `141` poetic / `42` prose | `ch_49` (`38/1`), `ch_50` (`45/1`), `ch_51` (`58/6`), `ch_52` (`0/34`) = **`141 / 42`** | PASS |
| Exact Line Parity | `oav == olv == odv` (`>=2` poetry, `1` prose) | `183/183` exact parity | PASS |
| `H3068` + `H3069` (`YHWH`/`Yahweh`) | `82/82/82` (`79` `H3068` + `3` `H3069`) | `ch_49`: `22` (`21+1`), `ch_50`: `25` (`23+2`), `ch_51`: `29` (`29+0`), `ch_52`: `6` (`6+0`) → **`82/82/82`** | PASS |
| Book-wide `JER` Divine Name | `H3068=712`, `H3069=14`, `H3050=0` | Verified via `verify_major_prophets.py JER`: **`726/726/726`** | PASS |
| `H3069` Compounds (`49:5; 50:25, 31`) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `3/3` exact across all 3 tiers (`0` all-caps `LORD` / `Lord GOD`) | PASS |
| `H6635` Parity Lock | **`17/17/17`** | **`15`× `H6635b` (`צְבָאוֹת`)**: `of hosts` (`OAV`/`OLV`) / `of armies` (`ODV`) (`ch_49`: `4`, `ch_50`: `5`, `ch_51`: `6`, `ch_52`: `0`) + **`2`× `H6635a` (army)**: `51:3`, `52:25` (`army` across tiers) = **`17/17/17`** | PASS |
| `H430` (`אֱלֹהִים`) | `7` in `49–52` | `ch_49`: `0`, `ch_50`: `4` (`vv. 4, 18, 28, 40`), `ch_51`: `3` (`vv. 5, 10, 33`), `ch_52`: `0` | PASS |
| Masoretic *Ketiv/Qere* | `20` vv / `29` pairs | **`20/20` vv, `29/29` pairs** verified verbatim against `Jer.xml`; main tiers follow *Qere*, notes cite both K & Q (incl. `50:29` *qere wela ketiv*, `51:3` *ketiv wela qere*, `51:34` quintuple K/Q, `52:32` final K/Q `#141`) | PASS |
| Special WLC Markers | `x-paseq`, `n="1"`, `n="a"` | `19` `x-paseq` segments, `1` `n="1"` (`50:11`), `1` `n="a"` (`50:29`) verified | PASS |
| Typography & Hygiene | `0` defects | `0` ASCII quotes, `0` unbalanced curly quotes (chapter-level depth `0`), `0` single `[...]` in `OLV`/`ODV`, `0` `behold`/`shall`/contractions in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `100%` NFC | PASS |
| Greek OXIA Hygiene | `0` bare OXIA | **`0` bare OXIA** (`U+1F71–1F7D`, etc.); all `64` flagged codepoints in `U+1F00–1FFF` across `51` notes are standard Unicode NFC combined breathing+oxia polytonic characters (`ὅ`, `ὤ`, `ἔ`, `ἵ`, `ὄ`, `ἄ`, etc.) | PASS |
| `"auditor_model"` Stamp | `""` (unstamped) | `""` on all 4 chapters (`ch_49`–`ch_52`) | PASS |

---

## 2. Source-Verified Apparatus Checks

### A. WLC Cross-Corpus Frequency & Hapax Audit (`39` WLC XML Files, `type="x-ketiv"` Excluded)
- **`205` structured frequency/hapax claims** checked programmatically across all `39` canonical WLC XML files (`sources/morphhb/wlc/*.xml`, excluding `VerseMap.xml` and strictly excluding `w[@type="x-ketiv"]` and `123+` multi-word name continuation tags from double-counting).
- Verified key OT hapax legomena (`1× OT`): `H8606` (`49:16`), `H7374` (`49:24`), `H4781` (`50:2`), `H803` (`50:15`), `H4850` (`50:21`), `H3965` (`50:26`), `H488` (`51:5`), `H4661` (`51:20`), `H4508` (`51:27`), `H5569` (`51:27`), `H3770` (`51:34`), `H5286` (`51:38`).
- Verified rare Jeremiah-paired K/Q words without double-counting: `H3628` (`כְּלוּא`, `2× OT`: `37:4; 52:31`), `H2537` (`חֲמוּטַל`, `3× OT`: `2 Kgs 23:31; 24:18; Jer 52:1`), `H1740` (`דּוּחַ`, `4× OT`), `H1624` (`גָּרָה`, `14× OT`), `H6670` (`צָהַל`, `9× OT, 3× JER`), `H5549` (`סָלַל`, `12× OT, 2× JER`), `H6194` (`עֲרֵמָה`, `11× OT, 1× JER`).
- Verified **`3` genuine frequency/phrasing errors** → corrected in place (see §3).

### B. BDB Roman-Numeral Homonym Verification (`BrownDriverBriggs.xml`)
- Audited all BDB Roman-numeral citations across `JER 49–52` directly against `entry[@mod]` and `<def>` nodes in `sources/HebrewLexicon/BrownDriverBriggs.xml`.
- **Caught `2` erroneous citations (`BDB הָלַל III`)** at **`JER 50:38`** and **`JER 51:7`**: in BDB, `הָלַל` has **only two** homonyms: `הָלַל I` (`e.bo.aa`, *shine*) and `הָלַל II` (`e.bp.aa`, *be boastful / praise / Hithpo. act madly, or like a madman*). There is **no `הָלַל III` in BDB**. Both corrected to `BDB הָלַל II`.
- All other BDB Roman-numeral citations (`גְּדֵרָה I`, `שׁוּט I/II`, `נָדַד I`, `תֵּימָן II`, `עָזַב I/II`, `כּוֹס I/II`, `בָּצְרָה II`, `חֹרֶב I/II`, `צִיר II/III/IV`, `סֶלַע I`, `גּוּר I/III`, `נָוֶה I`, `אֵיתָן I`, `רָגַע I/II/III`, `כַּר I/II`, `אַיִל I/II`, `בֶּלַע I`, `נָהַר I`, `מָשַׁל III`, `חָלָל I`, `זוּר I`, `שֶׁבֶר I`, `עָרַר II`, `יָעֵף I`, `עַיִן I/II`, `עֲרָבָה I`, `פּוּץ I`, `דַּלָּה I/II`, `אָמוֹן II`, `סִיר I/II`, `סַף I/II`, `אַמָּה II/III`, `שָׁנָה I/III`) matched `BrownDriverBriggs.xml` accurately.

### C. Swete LXX Direct Verification (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`)
- Loaded all `1,341` Swete `Jer` verses in NFC Greek. Verified exact MT↔Swete OAN chapter mapping:
  - `MT 49:1–5` ↔ `Jer.30:1–5` (`MT 49:6` absent in Swete)
  - `MT 49:7–22` ↔ `Jer.29:8–23`
  - `MT 49:23–27` ↔ `Jer.30:12–16`
  - `MT 49:28–33` ↔ `Jer.30:6–11`
  - `MT 49:34` ↔ `Jer.26:1`; `MT 49:35–39` ↔ `Jer.25:15–19`
  - `MT 50:1–46` ↔ `Jer.27:1–46`
  - `MT 51:1–64` ↔ `Jer.28:1–64` (empty slots confirmed at `Jer.28:45–48`)
  - `MT 52:1–34` ↔ `Jer.52:1–34` (empty slots confirmed at `Jer.52:2–3, 15, 28–30`)
- Verified `249` Greek phrases across `JER 49–52` notes: **all Swete LXX quotes match Swete verbatim** (including `Jer.29:11–12` `καὶ οὐκ ἔστιν / ὑπολιπέσθαι ὀρφανόν σου ἵνα ζήσεται`, `Jer.28:35` `ἐξῶσάν με`, `Jer.52:21–25, 31–34`).

### D. NT (`SR.tsv`), DSS & `2 Kgs 24:18–25:30` Verification
- **SR-GNT (`sources/SR/SR.tsv`):** Verified all Revelation echoes/quotes verbatim: `Rev 17:1, 4`, `18:2, 3, 4, 5, 6, 8, 21`.
- **DSS Bounds:** **0** unverified or lacunose Qumran fragment citations in `JER 49–52`.
- **`2 Kgs 24:18–25:30` Continuity (`ch_52`):** Verified `52:1` Hamutal K/Q matches `2 Kgs 24:18` (`2 Kgs 23:31` has no K/Q), `52:2 == 2 Kgs 24:19` letter-for-letter, `52:12` (10th vs. 7th), `52:22` (5 vs. 3 cubits), `52:25` (7 vs. 5 counselors), `52:28–30` (`3,023 + 832 + 745 = 4,600`), `52:31` (Adar 25 vs. 27 vs. LXX 24). Tightened `verbatim` → `nearly verbatim` on `52:3, 24, 27` where minor spelling/particle variants exist against `2Kgs.xml`.

---

## 3. Itemized Surgical Edits Applied (`8` Total)

| # | File | Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|---|
| 1 | `ch_49.json` | `49:19` | `exegetical_note` | `BDB נָוֶה I H5116 + אֵיתָן I H386, 13× OT, 3× in Jeremiah [5:15; here; 50:44];` | `BDB נָוֶה I H5116a [34× OT, 11× in Jeremiah; 35× total H5116 incl. H5116b in Ps 68:13] + אֵיתָן I H386 [13× OT, 3× in Jeremiah: 5:15; here; 50:44];` | WLC 39-file count: `H386=13` (`3` JER); `H5116a=34` (`11` JER), `H5116b=1` (`Ps 68:13`) |
| 2 | `ch_49.json` | `49:27` | `exegetical_note` | `H1130 ‘son of [the storm-god] Hadad’, 26× OT` | `H1130 ‘son of [the storm-god] Hadad’, 25× OT` | WLC 39-file count: `H1130=25` (excl. `x-ketiv`) |
| 3 | `ch_50.json` | `50:38` | `exegetical_note` | `BDB הָלַל III H1984` | `BDB הָלַל II H1984` | `BrownDriverBriggs.xml`: no `הָלַל III`; Hithpoel *act madly* is `e.bp.aa` (`mod='II'`) |
| 4 | `ch_51.json` | `51:7` | `exegetical_note` | `BDB הָלַל III (H1984` | `BDB הָלַל II (H1984` | `BrownDriverBriggs.xml`: no `הָלַל III`; Hithpoel *act madly* is `e.bp.aa` (`mod='II'`) |
| 5 | `ch_52.json` | `52:3` | `exegetical_note` | `Matches 2 Kgs 24:20 verbatim,` | `Matches 2 Kgs 24:20 nearly verbatim (reading וִיהוּדָה/אוֹתָם vs. 2 Kgs וּבִיהוּדָה/אֹתָם),` | Direct `Jer.xml` vs `2Kgs.xml` comparison |
| 6 | `ch_52.json` | `52:24` | `exegetical_note` | `Matches 2 Kgs 25:18 verbatim!` | `Matches 2 Kgs 25:18 nearly verbatim (צְפַנְיָה כֹּהֵן הַמִּשְׁנֶה vs. 2 Kgs צְפַנְיָהוּ כֹּהֵן מִשְׁנֶה)!` | Direct `Jer.xml` vs `2Kgs.xml` comparison |
| 7 | `ch_52.json` | `52:27` | `exegetical_note` | `Matches 2 Kgs 25:21 verbatim!` | `Matches 2 Kgs 25:21 nearly verbatim (וַיַּכֶּה אוֹתָם… וַיְמִתֵם vs. 2 Kgs וַיַּךְ אֹתָם… וַיְמִיתֵם)!` | Direct `Jer.xml` vs `2Kgs.xml` comparison |
| 8 | `ch_52.json` | `52:31` | `exegetical_note` | `H192, ONLY 4× OT: 2 Kgs 25:27 [2×]; here [2×])` | `H192, 2× OT as a two-word name [4 WLC tokens: 192+ / 192]: 2 Kgs 25:27; here)` | Direct `2Kgs.xml` & `Jer.xml` tagging (`192+` + `192` per occurrence) |

---

## 4. Post-Edit Verification Output

1. **`python pipeline\verify_major_prophets.py JER`**
   - `Chapters: 52 | Verses: 1364 | auditor_model: 48/52`
   - `Divine Name tokens: H3068=712, H3069=14, H3050=0 | OAV YHWH=726, OLV Yahweh=726, ODV Yahweh=726`
   - **Errors (`4` — ONLY the expected unstamped notices):**
     - `[ERR] JER 49: missing auditor_model`
     - `[ERR] JER 50: missing auditor_model`
     - `[ERR] JER 51: missing auditor_model`
     - `[ERR] JER 52: missing auditor_model`
   - **`0` other errors or warnings.**

2. **`export_bible.audit_ot_chapter("JER", ch, src, tr)`**
   - `ch_49`: `auditor_model=''` | `errs=[]` | `warns=[]`
   - `ch_50`: `auditor_model=''` | `errs=[]` | `warns=[]`
   - `ch_51`: `auditor_model=''` | `errs=[]` | `warns=[]`
   - `ch_52`: `auditor_model=''` | `errs=[]` | `warns=[]`

---

## 5. Final Sign-Off Status

**PASS 2A COMPLETE — READY FOR PASS 2B / FINAL STAMPING.** All `4` chapters (`183` verses) of the final Jeremiah batch (`JER 49–52`) meet `CHARTER.md` v2.0 and `brief_JER.md` locks with zero unresolved fidelity, lexical, textual-witness, or formatting defects. `"auditor_model"` remains `""` on all `4` chapters awaiting final stamp.
