# Wave L2 Pass 2A — Philological & Text-Critical Fidelity Audit: Leviticus 22–27

- **Corpus & Scope:** `LEV 22–27` (6 chapters, **235 verses**, **3,059 WLC/OSHB tokens** — **FINAL Leviticus audit batch**, completing all 859 verses / 11,950 tokens of Leviticus!)
- **Primary Base Text:** Masoretic Text (MT) — Westminster Leningrad Codex (WLC, Public Domain) via `openscriptures/morphhb` (CC BY 4.0)
- **Secondary Witnesses Cross-Checked:** Henry Barclay Swete Septuagint (`LXX`, 1909–1930, 235/235 1:1 aligned), Samaritan Pentateuch (`SP`), verified Qumran scrolls (`11Q1`, `4Q23`, `4Q24`, `4Q26a`, `1Q3`, `11Q2`, `4Q119` — DJD I, IX, XII, XXIII, Freedman–Mathews 1985)
- **Governance & Glossary:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/LEV/brief_16_27.md`, `data/ot/glossary_pentateuch.json` (146 locked entries, unmodified)
- **Files Modified:** `translations/ot/LEV/ch_22.json`, `ch_25.json` (**2 surgical edits total**; `ch_23.json`, `ch_24.json`, `ch_26.json`, and `ch_27.json` required zero edits)
- **`auditor_model` Field:** Left empty (`""`) across all 6 chapter JSONs (to be populated after Pass 3)
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`LEV 22–27`)

---

## 1. Itemized Surgical Edits Applied

| # | Chapter | Ref | Field | Before | After | Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | `ch_22.json` | `LEV 22:25` | `exegetical_note` | `Features OT hapax noun מָשְׁחָת (H4893, from שָׁחַת ‘mar / ruin / corrupt,’ meaning ‘mutilation / disfigurement / corruption’; Swete LXX φθαρτά)` | `Features rare noun מָשְׁחָת (H4893, Torah hapax; 2× in OT: here and Isa 52:14 [construct מִשְׁחַת], from שָׁחַת ‘mar / ruin / corrupt,’ meaning ‘mutilation / disfigurement / corruption’; Swete LXX φθαρτά)` | Live WLC proves `H4893` occurs **2× in the OT** (`LEV 22:25#12` *qames hatuf* `מָשְׁחָת` and **`ISA 52:14#6`** construct `מִשְׁחַת`, *disfigurement*) — it is a **Torah hapax**, not an OT hapax legomenon. |
| 2 | `ch_25.json` | `LEV 25:10` | `exegetical_note` | `(2) יוֹבֵל (H3104, 20× in Lev 25 and 27: 13× in ch. 25, 7× in ch. 27)` | `(2) יוֹבֵל (H3104, 20× in Lev 25 and 27: 14× in ch. 25 [vv. 10, 11, 12, 13, 15, 28 (2×), 30, 31, 33, 40, 50, 52, 54], 6× in ch. 27 [vv. 17, 18 (2×), 21, 23, 24]; 22× Torah, 27× OT)` | Live WLC proves `H3104` (`יוֹבֵל`) occurs **14× in `LEV 25`** and **6× in `LEV 27`** (`14 + 6 = 20×`; `22×` Torah, `27×` OT). Note: `ch_27.json` already reported `6×` accurately; `25:10` had inherited a `13/7` typo from `brief_16_27.md` §3.1 (left unmodified per scope rules). |

### Edit Count Summary by Chapter & Field
- **`ch_22.json`:** 1 edit (`exegetical_note`: 1)
- **`ch_23.json`:** 0 edits
- **`ch_24.json`:** 0 edits
- **`ch_25.json`:** 1 edit (`exegetical_note`: 1)
- **`ch_26.json`:** 0 edits
- **`ch_27.json`:** 0 edits
- **Total:** **2 edits** (`2` `exegetical_note`; `0` changes needed to `OAV`, `OLV`, or `ODV` translation tiers)

*(Note: During audit verification, `LEV 25:20` was momentarily flagged by a naive depth-only script because it contains double curly quotes `“What ...”` inside Yahweh’s speech. Full alternating-stack verification confirmed `25:2` opens both Level 1 `“` and Level 2 `‘`, closed at `25:55` with `’”`, so `25:20` is correctly Level 3 alternating `“...”`. No net change was retained in `25:20`.)*

---

## 2. Per-Chapter Quantitative & Gate Verification Matrix

| Chapter | Verses | WLC Tokens | `H3068` (`YHWH`/`Yahweh`) | `H430` (`God`) | `הִוא` *Qere Perp.* | `K/Q` Pairs | `Sp1cp`→3ms | `Sp2fs`→2ms | `is_poetry` | Errors / Warnings |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`LEV 22`** | 33 | 439 | **21** (`1,2,3`[2×],`8,9,15,16,17,18,21,22`[2×],`24,26,27,29–33`) | 2 (`25,33`) | 2 (`3,12`) | 0 | **2** (`4#23, 30#6`) | 0 | `0` | **`0 / 0`** |
| **`LEV 23`** | 44 | 593 | **36** (`1–6,8,9,11–13,16,17,18`[2×],`20`[2×],`22,23,25–28,33,34,36–38`[2× ea],`39–41,43,44`) | 5 (`14,22,28,40,43`) | 3 (`3,30,36`) | 0 | 0 | 0 | `0` | **`0 / 0`** |
| **`LEV 24`** | 23 | 277 | **12** (`1,3,4,6–9,12,13,16,22,23`) | 2 (`15,22`) | 0 | 0 | 0 | 0 | `0` | **`0 / 0`** |
| **`LEV 25`** | 55 | 710 | **6** (`1,2,4,17,38,55`) | 7 (`17`[2×],`36,38`[2×],`43,55`) | 4 (`10–12,33`) | **1** (`25:30`) | 0 | **14** (`6,15,16,35`[2×],`36,39`[2×],`40`[2×],`41,44,47`[2×]) | `0` | **`0 / 0`** |
| **`LEV 26`** | 46 | 582 | **6** (`1,2,13,44–46`) | 5 (`1,12,13,44,45`) | 0 | 0 | 0 | 0 | `0` | **`0 / 0`** |
| **`LEV 27`** | 34 | 458 | **18** (`1,2,9`[2×],`11,14,16,21–23,26`[2×],`28`[2×],`30`[2×],`32,34`) | 0 | 1 (`4`) | 0 | **1** (`9#11`) | 0 | `0` | **`0 / 0`** |
| **TOTAL** | **235** | **3,059** | **99** (100% parity OAV/OLV/ODV) | **21** (all `God`) | **10** | **1** | **3** | **14** | **0** | **`0 / 0`** |

*(Completes canonical Leviticus totals: `859` verses, `11,950` tokens, `311× H3068`, `0× H3069/H3050/H136/H410`, `5` Masoretic Ketiv/Qere pairs, `0` poetic verses.)*

---

## 3. Audit Checklist Verification

### 3.1 Divine Names (`CHARTER.md` §5.1) — PASS
- **`H3068` (`יהוה`):** Exact **99 / 99** per-verse parity across `OAV` (`YHWH`), `OLV` (`Yahweh`), and `ODV` (`Yahweh`) (`22`: 21, `23`: 36, `24`: 12, `25`: 6, `26`: 6, `27`: 18 = `99`).
- **Zero** `H3069`, `H3050`, `H136`, or `H410` tokens in `LEV 22–27`.
- **Forbidden Names:** **0** occurrences of `LORD` or `Jehovah` in `OAV`, `OLV`, or `ODV`.
- **`H430` (`אֱלֹהִים`, `21×`):** All 21 denote the one **`God`** of Israel (`0` pagan plurals in `LEV 22–27`; sole `gods` in `LEV 16–27` was `19:4#5`).

### 3.2 Poetry Lock — PASS
- **`is_poetry: false`** on **all 235 / 235 verses**, with **zero `\n` line breaks** inside `analytical`, `literary`, or `dynamic`.

### 3.3 Masoretic *Ketiv/Qere* — PASS
- **`LEV 25:30` (`לא` / `לוֹ`):** All 3 tiers follow Masoretic ***Qere* `לוֹ`** (*that has a wall* / *walled city*). `exegetical_note` accurately documents *Ketiv* `לא`, *Qere* `לוֹ`, the 15 OT homophonic pairs, unanimous support of **`11QpaleoLevᵃ` (`11Q1`, strictly extant `25:28–36`, writing `לו`)**, **SP (`לו`)**, and **Swete LXX (`ἐν πόλει τῇ ἐχούσῃ τεῖχος`)**, plus the rabbinic harmonization.

### 3.4 Key Locks, Morphological Mis-Tags & Exegetical Cruces — PASS
- **All `3` `H4480` `Sp1cp`→3ms `מִמֶּנּוּ` mis-tags:**
  - `22:4#23`: correctly rendered **3ms** (*from whom*), with full `exegetical_note` citing Swete LXX `ἐξ αὐτοῦ` and `LEV 15:16`.
  - `22:30#6`: correctly rendered **3ms** (*of it*), with full `exegetical_note` citing Swete LXX `ἀπὸ τῶν κρεῶν`.
  - `27:9#11`: correctly rendered **3ms** (*of it / any such animal*), with full `exegetical_note` citing Swete LXX `ἀπὸ τούτων`.
- **All `14` `Sp2fs`→2ms pausal forms in `LEV 25`:** Verified every single token (`6#12, 15#12, 16#16, 35#6, 35#12, 36#10, 39#4, 39#6, 40#4, 40#9, 41#2, 44#5, 47#6, 47#13`) translated masculine singular (`you`/`your`) and explicitly documented in `exegetical_note`.
- **`LEV 23` Two-Tier Sabbath Work Prohibition Lock (for `NUM 28–29`):**
  - Tier 1 (`כָּל־מְלָאכָה לֹא תַעֲשׂוּ`): `23:3, 28, 30, 31` — locked **`no work at all`** across `OAV`, `OLV`, and `ODV`.
  - Tier 2 (`כָּל־מְלֶאכֶת עֲבֹדָה לֹא תַעֲשׂוּ`): `23:7, 8, 21, 25, 35, 36` — locked **`any work of laborious-service`** (`OAV`) / **`no laborious work`** (`OLV`) / **`no ordinary work`** (`ODV`).
- **`LEV 23:11` vs. `23:15` Swete LXX Split:** Primary tiers faithfully retain literal **`the day after the Sabbath`**; apparatus quotes both Swete LXX renderings verbatim (`23:11` `τῇ ἐπαύριον τῆς πρώτης` vs. `23:15` `ἀπὸ τῆς ἐπαύριον τῶν σαββάτων`) and documents both Pharisaic/Rabbinic and Sadducean/Qumran traditions.
- **`LEV 23:18` vs. `NUM 28:27` Quota Difference:** MT (`7` lambs, `1` bull, `2` rams) faithfully translated; apparatus cleanly compares `NUM 28:27` (`2` bulls, `1` ram, `7` lambs) without harmonizing away MT.
- **`LEV 23:41a` Homoioteleuton Minus:** MT complete text preserved; apparatus precisely explains Swete LXX skipping from `שִׁבְעַת יָמִים` (`23:40b`) to `שִׁבְעַת יָמִים` (`23:41a`) and attaching `τοῦ ἐνιαυτοῦ` onto `23:40`.
- **`LEV 24:7` Swete LXX Plus & `24:11, 16` `נָקַב` (`H5344`):** `24:7` notes `καὶ ἅλα`; `24:11, 16` render **`blasphemed`/`blasphemes`** (`OAV`: *blasphemed [pierced]* / *blaspheming [piercing]*) preserving **`the Name`** (`הַשֵּׁם`), while documenting both senses of `נָקַב`, verbatim Swete LXX `ὀνομάζων δὲ τὸ ὄνομα Κυρίου...`, and the Second Temple tetragrammaton-avoidance history.
- **`LEV 25:9–10` `שׁוֹפָר` / `דְּרוֹר` / `יוֹבֵל` & `25:23`:** `25:9` locks `ram’s horn` (`שׁוֹפָר` `H7782`, `5×` Torah); `25:10` locks `release [liberty]` / `liberty` / `freedom` (`דְּרוֹר` `H1865`, Akkadian *andurāru*, Swete LXX `ἄφεσις`, Isa 61:1 / Luke 4:18–19, 1751 Liberty Bell) and **`Jubilee`** (`יוֹבֵל` `H3104` — corrected count **`14×` ch. 25, `6×` ch. 27**!); `25:23` preserves `in perpetuity` and `resident aliens and tenants`.
- **`LEV 26:11` (`מִשְׁכָּנִי` vs. LXX `διαθήκην`):** All 3 tiers render MT **`dwelling place`** (`H4908`); apparatus documents Swete LXX `τὴν διαθήκην μου` and extant fragmentary **`4QLXXLevᵃ` (`4Q119`, `26:2–16`)**.
- **`LEV 26:19` Iron/Bronze Cosmos:** Preserves exact MT polarity (*sky like iron, earth like bronze*) and explicitly contrasts `DEU 28:23` (*sky bronze, earth iron*).
- **`LEV 26:34, 41, 43` `רָצָה` II (`H7521`):** Accurately renders both *enjoy / make up for* (land’s Sabbaths, citing `2 Chr 36:21`) and *make amends for / pay for* (Israel’s iniquity), clearly separated from `רָצָה` I (`22:23, 25, 27`).
- **`LEV 27:17–24` Jubilee & `27:28–29` `חֵרֶם`:** Locked **`Jubilee`** across all `6×` in `LEV 27` (`17, 18 [2×], 21, 23, 24`); sharp fourfold grammatical and theological contrast between voluntary sanctuary `חֵרֶם` (`27:28`, active Hiphil `יַחֲרִם אִישׁ`) and judicial capital ban (`27:29`, passive Hophal `יָחֳרַם מִן־הָאָדָם` + `פָּדָה`, explicitly ruling out human sacrifice).
- **`LEV 27:34` Closing Colophon:** Cleanly closes Leviticus at Mount Sinai, mirroring `26:46`.

### 3.5 Verified DJD Qumran Scroll Bounds — PASS
- Zero citations of lacunose scrolls (`4Q25`/`4QLevᶜ`, `4Q26b`/`4QLevᵍ`, `4Q17`, `2Q5`, `6Q2`, `4Q120`/`pap4QLXXLevᵇ`, `Mas1a`/`Mas1b`, `En-Gedi`).
- `4Q26` (`4QLevᵈ`, `17:2–11` only) is not cited anywhere in `LEV 22–27`.
- Every extant scroll citation (`4Q119` `26:2–16`, `11Q1`, `4Q24`, `4Q23`, `1Q3`, `11Q2`, `4Q26a`) strictly matches DJD bounds in `brief_16_27.md` §6.1.

### 3.6 Live WLC Occurrence Counts, Greek Quotes & Token Indices — PASS
- **0** token index (`#N` / `token N`) mismatches across all 235 verses.
- **0** inaccurate `H3068` ordinals across all 99 occurrences in `LEV 22–27`.
- All Greek quotations verified against Swete LXX `lxx_text` (the 23 non-substring hits returned by automated scan were all legitimate cross-verse references, NT quotes, ellipses, or base dictionary forms).
- Live WLC Strong’s checks caught and fixed **`22:25` (`H4893`)** and **`25:10` (`H3104`)**; all remaining cited WLC counts verified exact: `H3068` (6,521 OT / 1,815 Torah / 311 Lev), `H430` (2,599 OT / 812 Torah / 53 Lev), `H1350` (`10×` ch. 25 + `12×` ch. 27 = `22×`; 104 OT / 35 Torah), `H1353` (`9×` ch. 25; 14 OT / 9 Torah), `H6187` (`21×` ch. 27; 24 Lev / 27 Torah / 33 OT), `H3971` (`3×` ch. 22, `2×` ch. 24; 10 Lev / 15 Torah / 21 OT), `H7147` (`7/7` exclusive to ch. 26), `H1602` (`5×` ch. 26; 10 OT), `H6783` (`2/2` `25:23, 30`), `H4373` (`2/2` `EXO 12:4, LEV 27:23`), `H4134` (`5/5` all Lev), `H1865` (`8 OT`: `1` myrrh + `7` release), `H7782` (`72 OT / 5 Torah`), `H7677` (`11/11`), `H6968`/`H4816`/`H2990`/`H7038`/`H4466`/`H6133`/`H8617` (all verified `1×` OT hapax legomena).

### 3.7 Formatting, Quote Balance, Style & Automated Gate — PASS
- Zero straight ASCII quotes (`'`/`"`), 100% alternating-stack balanced curly quotes (`“ ”`/`‘ ’`) across all 6 chapters and all 3 tiers + `exegetical_note`.
- Zero single square brackets `[...]` in `OLV`/`ODV`, zero stray markdown `*`/`_`, zero `\bshall\b` or English contractions in `ODV`, zero doubled adjacent words, zero double spaces.
- Pericope ranges cover 100% of verses cleanly; word-ratio checks pass with **0 warnings** (`0.85–4.2`).
- **`export_bible.audit_ot_chapter` final gate:** `LEV 22: 0/0`, `LEV 23: 0/0`, `LEV 24: 0/0`, `LEV 25: 0/0`, `LEV 26: 0/0`, `LEV 27: 0/0` (**Total: `0 errors, 0 warnings`**).
