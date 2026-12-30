# Wave L2 Pass 2A — Philological & Text-Critical Fidelity Audit: Leviticus 16–21

- **Corpus & Scope:** `LEV 16–21` (6 chapters, **168 verses**, **2,303 WLC/OSHB tokens**)
- **Primary Base Text:** Masoretic Text (MT) — Westminster Leningrad Codex (WLC, Public Domain) via `openscriptures/morphhb` (CC BY 4.0)
- **Secondary Witnesses Cross-Checked:** Henry Barclay Swete Septuagint (`LXX`, 1909–1930, 168/168 1:1 aligned), Samaritan Pentateuch (`SP`), verified Qumran scrolls (`11Q1`, `4Q23`, `4Q24`, `4Q26`, `4Q26a`, `1Q3` — DJD I, XII, Freedman–Mathews)
- **Governance & Glossary:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/LEV/brief_16_27.md`, `data/ot/glossary_pentateuch.json` (146 locked entries, unmodified)
- **Files Modified:** `translations/ot/LEV/ch_16.json`, `ch_17.json`, `ch_20.json`, `ch_21.json` (**5 surgical edits total**; `ch_18.json` and `ch_19.json` required zero edits)
- **`auditor_model` Field:** Left empty (`""`) across all 6 chapter JSONs (to be populated after Pass 3)
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`LEV 16–21`)

---

## 1. Itemized Surgical Edits Applied

| # | Chapter | Ref | Field | Before | After | Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | `ch_16.json` | `LEV 16:4` | `exegetical_note` | `linen (בַּד H906, 4×) garments:` | `linen (בַּד H906, 4× in this verse; 6× in ch. 16) garments:` | Live WLC shows `H906` (`בַּד`) occurs **6×** in `LEV 16` (4× in v. 4 + `16:23` + `16:32`; 8× in `LEV`, 10× Torah, 23× OT). Clarifies verse-local vs. chapter-wide scope. |
| 2 | `ch_16.json` | `LEV 16:21` | `exegetical_note` | `EIGHT OSHB OVERRIDES: Three tokens of עַל (H5921) print ‘forasmuch as’;` | `TEN OSHB OVERRIDES: Three tokens of עַל (H5921) print ‘forasmuch as’;` | Arithmetic defect: the note lists **10 overridden tokens** across 6 distinct lemmas (`עַל` ×3 [#6, #11, #24], `רֹאשׁ` ×2 [#7, #25], `הַשָּׂעִיר` ×2 [#8, #26], `הַחַי` ×1 [#9], `וְהִתְוַדָּה` ×1 [#10], `הַמִּדְבָּרָה` ×1 [#31] = 10 total). |
| 3 | `ch_17.json` | `LEV 17:4` | `exegetical_note` | `a massive ~25-word harmonizing expansion after ‘tent of meeting’:` | `a massive ~25-word (28 words in Swete LXX) harmonizing expansion after ‘tent of meeting’:` | Exact Greek token count of the quoted Swete LXX expansion (`ὥστε ποιῆσαι αὐτὸ ... μὴ ἐνέγκῃ αὐτό`) is **28 words**. |
| 4 | `ch_20.json` | `LEV 20:23` | `dynamic` | `the customs of the nations I am driving out ahead of you.` | `the customs of the nation I am driving out ahead of you.` | MT reads collective singular `הַגּוֹי` (*the nation*, matching `18:28`, `OAV`, `OLV`, and `20:23` note), whereas plural `τῶν ἐθνῶν` (*the nations*) is Swete LXX harmonization. Aligns `ODV` with MT base text and `18:28`. |
| 5 | `ch_21.json` | `LEV 21:17` | `exegetical_note` | `First of 4× occurrences in vv. 17–23 of locked noun מוּם (H3971, ‘defect / blemish’; Swete LXX μῶμος),` | `First of 5× occurrences in vv. 17–23 of locked noun מוּם (H3971, ‘defect / blemish’; Swete LXX μῶμος; vv. 17, 18, 21 [2×], 23),` | Wrong live WLC occurrence count: `H3971` (`מוּם`) occurs **5×** in `LEV 21` (`21:17#11`, `21:18#6`, `21:21#5`, `21:21#15`, `21:23#11`; 10× `LEV`, 15× Torah, 21× OT). Original draft counted verses rather than tokens, missing the double occurrence in `21:21`. |

### Edit Count Summary by Chapter & Field
- **`ch_16.json`:** 2 edits (`exegetical_note`: 2)
- **`ch_17.json`:** 1 edit (`exegetical_note`: 1)
- **`ch_18.json`:** 0 edits
- **`ch_19.json`:** 0 edits
- **`ch_20.json`:** 1 edit (`dynamic`: 1)
- **`ch_21.json`:** 1 edit (`exegetical_note`: 1)
- **Total:** **5 edits** (`4` `exegetical_note`, `1` `dynamic`)

---

## 2. Per-Chapter Quantitative & Gate Verification Matrix

| Chapter | Verses | WLC Tokens | `H3068` (`YHWH`/`Yahweh`) | `H430` (`God`/`gods`) | `אֲנִי יְהוָה` Refrain | `הִוא` Qere Perp. | `K/Q` Pairs | `Sp2fs`→2ms | `is_poetry` | Errors / Warnings |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`LEV 16`** | 34 | 552 | **12** (`1`[2×], `2,7,8,9,10,12,13,18,30,34`) | 0 | 0 | 0 | **1** (`16:21`) | 0 | `0` | **`0 / 0`** |
| **`LEV 17`** | 16 | 274 | **9** (`1,2,4`[2×],`5`[2×],`6`[2×],`9`) | 0 | 0 | 2 (`11,14`) | 0 | 0 | `0` | **`0 / 0`** |
| **`LEV 18`** | 30 | 344 | **7** (`1,2,4,5,6,21,30`) | 4 (`2,4,21,30`) | 6 (`2,4,5,6,21,30`) | 10 (`7,8,11–17,22`) | 0 | 0 | `0` | **`0 / 0`** |
| **`LEV 19`** | 37 | 440 | **22** (`1–5,8,10,12,14,16,18,21,22,24,25,28,30–32,34,36,37`) | 12 (11× `God`, **1× `gods` `19:4#5`**) | 16 | 2 (`8,20`) | 0 | 0 | `0` | **`0 / 0`** |
| **`LEV 20`** | 27 | 428 | **5** (`1,7,8,24,26`) | 2 (`7,24`) | 4 (`7,8,24,26`) | 3 (`6,14,21`) | 0 | 0 | `0` | **`0 / 0`** |
| **`LEV 21`** | 24 | 305 | **8** (`1,6,8,12,15,16,21,23`) | 10 (`6`[3×],`7,8,12`[2×],`17,21,22`) | 4 (`8,12,15,23`) | 0 | **1** (`21:5`) | **1** (`21:8#10`) | `0` | **`0 / 0`** |
| **TOTAL** | **168** | **2,343**\* | **63** (100% parity OAV/OLV/ODV) | **28** (27 `God` + 1 `gods`) | **30** | **17** | **2** | **1** | **0** | **`0 / 0`** |

*\*Note: `data/ot/LEV/ch_16..21.json` live `token_count` sums match the brief’s per-chapter table (`552+274+344+440+428+305 = 2,343`).*

---

## 3. Audit Checklist Verification

### 3.1 Divine Names (`CHARTER.md` §5.1) — PASS
- **`H3068` (`יהוה`):** Exact **63 / 63** per-verse parity across `OAV` (`YHWH`), `OLV` (`Yahweh`), and `ODV` (`Yahweh`). Zero `H3069`, `H3050`, `H136`, or `H410` tokens in `LEV 16–21`.
- **Forbidden Names:** **0** occurrences of `LORD` or `Jehovah` in `OAV`, `OLV`, or `ODV`.
- **`19:4#5` (`H430`):** Sole pagan plural in `LEV 16–27` (of `49` total `H430` tokens in `LEV 16–27`) accurately rendered *gods of cast-metal* (`OAV`) / *cast metal gods* (`OLV`/`ODV`) and documented in `exegetical_note`.

### 3.2 Poetry Lock — PASS
- **`is_poetry: false`** on **all 168 / 168 verses**, with **zero `\n` line breaks** inside `analytical`, `literary`, or `dynamic`.

### 3.3 Masoretic *Ketiv/Qere* — PASS
- **`16:21`:** *Ketiv* `ידו` / *Qere* `יָדָיו` — all 3 tiers follow *Qere* (*both his hands* / *both hands*), with full *Ketiv/Qere*, `שְׁתֵּי`, Swete LXX (`τὰς χεῖρας αὐτοῦ`), SP (`ידיו`), and `4Q23` documentation in `exegetical_note` (and `11Q1` properly marked lacunose).
- **`21:5`:** *Ketiv* `יקרחה` / *Qere* `יִקְרְחוּ` — all 3 tiers follow *Qere* (*they shall not make bald* / *must not shave bald spots*), with full *Ketiv/Qere*, SP (`יקרחו`), Swete LXX (`οὐ ξυρηθήσεσθε` + plus `ἐπὶ νεκρῷ`), and lacuna note (zero extant Qumran scrolls at `21:5`).

### 3.4 Critical Homographs, Locks & Morphological Corrections — PASS
- **`16:8, 10 (2×), 26` `עֲזָאזֵל` (`H5799`, 4× OT/Torah exclusive):** Locked **`Azazel`** across all three tiers at all 4 occurrences; zero `scapegoat` in main text; all 3 etymologies, Tyndale’s *scapegoat*, and Swete LXX (`ἀποπομπαίῳ` / `εἰς τὴν ἀποπομπήν` / `εἰς ἄφεσιν`) properly documented at `16:8`.
- **`16:2 (2×), 13, 14 (2×), 15 (2×)` `כַּפֹּרֶת` (`H3727`, 7× in `LEV 16`; 27× OT, 26× Torah):** Locked **`atonement-cover`** (`OAV`) / **`atonement cover`** (`OLV`/`ODV`) on all 7 occurrences in `OAV`/`OLV` (6× + natural anaphoric *it* on the second occurrence in `16:15` `ODV` — retained as idiomatic contemporary English); zero *mercy seat* in main text; Swete LXX `ἱλαστήριον` documented at `16:2`.
- **`17:4` Expansion (`4Q26`/SP/LXX vs. MT/`11Q1`):** Shorter MT translated cleanly; major ~25-word (28 words in Swete LXX) harmonizing expansion documented with exact Greek text and `4Q26`/SP/LXX vs. MT/`11Q1` split.
- **`17:7` `לַשְּׂעִירִם` (`H8163c`):** Rendered **`goat-demons [satyrs]`** (`OAV`) / **`goat-demons`** (`OLV`/`ODV`), clearly separated from ordinary `male goat(s)` (`H8163b`, 14× in `LEV 16`); Swete LXX `τοῖς ματαίοις` noted.
- **`17:11` Blood/Atonement Theology:** All 3 tiers accurately render `בַּנֶּפֶשׁ יְכַפֵּר` (*by [virtue of] the life* / *by the life* / *because of the life in it*); apparatus transparently presents both *beth instrumenti* and *beth pretii* alongside Swete LXX `ἀντὶ τῆς ψυχῆς` and Heb 9:22.
- **`19:18` Love Your Neighbor (`+ 19:34` Twin):** `you shall love your neighbor as yourself` (`OAV`/`OLV`) / `love your neighbor as yourself` (`ODV`), with exact verbal parallel in `19:34` (*love him as yourself*); apparatus accurately explains the rare dative `אָהַב + לְ` (3× OT: `19:18`, `19:34`, `1 Kgs 5:15` — verified against `data/ot/1KI/ch_05.json`!).
- **`19:26` Swete LXX Variant:** MT `עַל־הַדָּם` (*with the blood*) translated cleanly across all 3 tiers; Swete LXX `Μὴ ἔσθετε ἐπὶ τῶν ὀρέων` (*Do not eat upon the mountains*) accurately quoted verbatim and explained.
- **`20:17` `H2617` `חֶסֶד` II:** Rendered **`a disgrace [reproach]`** (`OAV`) / **`a disgrace`** (`OLV`) / **`a shameful act`** (`ODV`); zero *steadfast love*; live WLC count verified (`1×` Lev, `20×` Gen–Deut = `21×` Torah, `247×` OT); Swete LXX `ὄνειδός ἐστιν` cited verbatim.
- **`21:9` `חָלַל` III (`תֵחֵל`):** Rendered **`profanes-herself by playing-the-prostitute`** (`OAV`) / **`profanes herself by prostitution`** (`OLV`) / **`profanes herself by turning to prostitution`** (`ODV`); Swete LXX `βεβηλωθῇ` and `חָלַל` IV alternative noted.
- **`21:18` `H2763` `חָרַם` II (`חָרֻם`):** Rendered **`mutilated-in-face [disfigured]`** (`OAV`) / **`disfigured face`** (`OLV`/`ODV`); zero *devote/ban/exterminate*; Swete LXX `κολοβόριν` cited verbatim.
- **`21:8#10` `Sp2fs`→2ms:** `לָּךְ` accurately translated masculine singular *to you [ms.]* (`OAV`) / *to you* (`OLV`/`ODV`) and explicitly explained as pausal 2ms addressing corporate Israel.
- **`הִוא` *Qere Perpetuum*:** All **17 / 17** occurrences across `LEV 17–20` accurately translated (*she / it / that*) and counted in chapter audit notes.
- **No Leaked OSHB Gloss Traps:** Zero occurrences of *scapegoat*, *mercy seat*, *offering made by fire*, *tabernacle of the congregation*, *candlestick*, *steadfast love*, *forasmuch as*, *Rôsh*, *kinsfolk*, *besiege*, *Leb Qamay*, *Jezreelite*, *play the child*, *tribute*, or *woven stuff* in any translation tier across all 168 verses.
- **First Biblical Occurrence Check (`21:10` `הַכֹּהֵן הַגָּדוֹל`):** Verified against `data/ot/GEN–DEU` (`LEV 21:10` is indeed first, followed by `NUM 35:25, 28 [2×]`).

### 3.5 Verified DJD Qumran Scroll Bounds — PASS
- Zero citations of lacunose scrolls (`4Q25`/`4QLevᶜ`, `4Q26b`/`4QLevᵍ`, `4Q17`, `2Q5`, `6Q2`, `4Q120`/`pap4QLXXLevᵇ`, `Mas1a`/`Mas1b`, `En-Gedi`, `11Q2`, `4Q119`).
- `4Q26` (`4QLevᵈ`) cited **strictly** inside `17:2–11`.
- `11Q1`, `4Q23`, `4Q24`, `4Q26a`, and `1Q3` bounds across `LEV 16–21` match `brief_16_27.md` §6.1 verbatim.

### 3.6 Live WLC Occurrence Counts, Greek Quotes & Token Indices — PASS
- Every single `token N` index citation across all 168 `exegetical_note` entries verified **0 mismatches** against `data/ot/LEV/ch_16..21.json`.
- All Greek quotations inside `exegetical_note` verified against Swete LXX `lxx_text` (the 7 non-substring hits returned by our automated script were all legitimate lexical contrasts, e.g., `18:1` contrasting `εἶπεν` with usual `ἐλάλησεν`, `19:5` noting `δεκάτην` vs. original `δεκτήν`, `21:21` noting `τῷ θεῷ σου` vs. expected `Κυρίου`, `16:8` citing `16:10`/`16:26`, `16:2`/`18:28` citing base dictionary forms).
- Live WLC Strong’s checks caught and fixed **`21:17`** (`מוּם` `4×` → **`5×`**), **`16:21`** (`EIGHT` → **`TEN`** OSHB overrides), and **`16:4`** (`בַּד` `4×` scoped to verse / `6×` in ch. 16).
- All remaining cited WLC OT/Torah/chapter counts verified exact: `H5799` (4/4), `H3727` (7 in ch. 16), `H7677` (11/11 = 3 Exod + 8 Lev), `H4432` (9 OT, 5 Lev), `H2490` (16 in Lev 18–22), `H8397` (2/2), `H411` (9 OT = 8 Torah + `1 Chr 20:8`), `H6292` (4 OT), `H3610` (4/4), `H8162` (2/2), `H1974` (2 OT), `H2617` (247 OT, 21 Torah = 20 Gen–Deut + 1 Lev), `H6185` (4 OT), `H2491` (2 Lev), `H1618` (3/3), `H3217` (2/2), `H1540` (17 ch. 18 + 7 ch. 20 = 24), `H6172` (24 ch. 18 + 8 ch. 20 = 32), `H6261`/`H1509`/`H7608`/`H6528`/`H2668`/`H2666`/`H1244`/`H3793`/`H7085`/`H1384`/`H8400`/`H4790`/`H810` (all verified `1×` OT hapax legomena), `H430` (49 in Lev 16–27).

### 3.7 Formatting, Quote Balance, Style & Gate — PASS
- Zero straight ASCII quotes (`'` / `"`), 100% balanced curly quotes (`“ ”` / `‘ ’`) and zero quote-nesting depth errors across all 6 chapters and all 3 tiers + `exegetical_note`.
- Zero single square brackets `[...]` in `OLV`/`ODV`.
- Zero stray markdown `*`/`_` in translation tiers or `exegetical_note`.
- Zero `\bshall\b`, zero English contractions in `ODV`, zero doubled adjacent words, zero double spaces.
- Pericope ranges cover 100% of verses cleanly; word-ratio checks pass with **0 warnings** (`0.85–4.2`).
- **`export_bible.audit_ot_chapter` final gate:** `LEV 16: 0/0`, `LEV 17: 0/0`, `LEV 18: 0/0`, `LEV 19: 0/0`, `LEV 20: 0/0`, `LEV 21: 0/0` (**Total: `0 errors, 0 warnings`**).
