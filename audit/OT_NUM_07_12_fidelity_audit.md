# Wave N1 Pass 2A — Philological & Text-Critical Fidelity Audit (`NUM 7–12`)

- **Scope:** Numbers 7–12 (`6` chapters, `225` verses, `2,914` WLC/OSHB tokens)
- **Files Audited:** `json/ot/NUM/ch_07.json` – `ch_12.json`
- **Source & Governance Cross-Checks:**
  - `data\ot\NUM\brief_01_12.md`
  - `data\ot\NUM\ch_07.json` – `ch_12.json` (WLC/OSHB + Swete LXX + Ketiv/Qere)
  - `data\ot\glossary_pentateuch.json` (146 locked entries)
  - `CHARTER.md` (§5 Old Testament Governance)
  - Live WLC/OSHB full-corpus counts across `data\ot\*\ch_*.json`
- **Gate Status (`export_bible.audit_ot_chapter`):** **PASS — `0 errors, 0 warnings`** across all 6 chapters (`auditor_model` intentionally left `""` pending Pass 3).
- **Total Surgical Edits Applied:** **`5` edits** (all in `exegetical_note` apparatus fields; **`0` main-tier translation defects found**; `ch_07.json` and `ch_08.json` required zero changes).

---

## 1. Per-Chapter Quantitative Verification Matrix (`NUM 7–12`)

| Chapter | Verses | WLC Tokens | `H3068` (`OAV`/`OLV`/`ODV`) | `H113` | `H430` | `H410` | `H6879` | K/Q | Poetry Verses | Swete LXX Aligned | WLC Para. Starts | Gate (`E/W`) | Edits |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 07`** | 89 | 1,072 | **3** (3/3/3) | 0 | 0 | 0 | 0 | 0 | `[]` (0) | 89 / 89 | 14 (`1,12,18,24,30,36,42,48,54,60,66,72,78,84`) | `0 / 0` | 0 |
| **`NUM 08`** | 26 | 361 | **13** (13/13/13) | 0 | 0 | 0 | 0 | 0 | `[]` (0) | 26 / 26 | 3 (`1,5,23`) | `0 / 0` | 0 |
| **`NUM 09`** | 23 | 354 | **17** (17/17/17) | 0 | 0 | 0 | 0 | 0 | `[]` (0) | 23 / 23 | 3 (`1,9,15`) | `0 / 0` | **1** |
| **`NUM 10`** | 36 | 382 | **12** (12/12/12) | 0 | 3 | 0 | 0 | 0 | `[35, 36]` (2) | 36 / 36\* | 7 (`1,11,18,22,25,29,35`) | `0 / 0` | **1** |
| **`NUM 11`** | 35 | 549 | **20** (20/20/20) | 1 | 0 | 0 | 0 | 0 | `[]` (0) | 35 / 35 | 3 (`1,16,23`) | `0 / 0` | **1** |
| **`NUM 12`** | 16 | 196 | **9** (9/9/9) | 1 | 0 | 1 | 2 | 1 (`12:3`) | `[6, 7, 8]` (3) | 15 / 16\*\* | 3 (`1,4,14`) | `0 / 0` | **2** |
| **TOTAL** | **225** | **2,914** | **74** (74/74/74) | **2** | **3** | **1** | **2** | **1** | **5 poetic / 220 prose** | **224 / 225** | **33** | **`0 / 0`** | **5** |

*\*`NUM 10`: Swete LXX (Codex Vaticanus B) physically orders `10:33 → 35 (= LXX 34) → 36 (= LXX 35) → 34 (= LXX 36)`; `data/ot/NUM/ch_10.json` aligns the Greek text to MT verse numbering.*
*\*\*`NUM 12:16`: `lxx_text` is empty in `ch_12.json` because Swete LXX shifts MT `12:16` to **`NUM 13:1`** (`καὶ μετὰ ταῦτα ἐξῆρεν ὁ λαὸς ἐξ Ἁσηρώθ, καὶ παρενέβαλον ἐν τῇ ἐρήμῳ Φαράν`), verified directly in `data/ot/NUM/ch_13.json`.*

---

## 2. Checklist Verification Summary

### 2.1 Divine Names & Honorifics — **PASS (100% Exact Parity)**
- **`H3068` (`יהוה`):** Exact per-verse and per-chapter match (`7`: 3, `8`: 13, `9`: 17, `10`: 12, `11`: 20, `12`: 9 = **`74` total**) — strictly `YHWH` in `OAV` and `Yahweh` in `OLV`/`ODV`, including `7:89` (`0×` in MT; LXX `Κυρίου` noted), `9:23` (`4×`), `11:1` (`3×`), and `12:6` (`1×`).
- **Forbidden names:** `0` occurrences of all-caps `LORD` or `Jehovah` across all 3 tiers in all 225 verses.
- **Zero `H3069`, `H3050`, `H136`** in `NUM 7–12`.
- **`H113` (`אָדוֹן`, human deferential address — `2×`):**
  - `11:28#9` (`אֲדֹנִי מֹשֶׁה`): strictly lowercase `my lord Moses` across all 3 tiers.
  - `12:11#6` (`בִּי אֲדֹנִי`): strictly lowercase `my lord` across all 3 tiers.
- **`H410` (`אֵל` — `1×`):** `12:13#6` (`אֵל נָא רְפָא נָא לָהּ`) rendered `O God` across all 3 tiers; note confirms sole `H410` in `NUM 1–12`.
- **`H430` (`אֱלֹהִים` — `3×`):** `10:9#14`, `10:10#16`, `10:10#20` all rendered `your God` (overriding OSHB `rulers; judges; divine ones; angels`).

### 2.2 Poetry Lock & `\n` Cola Parity — **PASS**
- Strictly **`5` poetic verses** (`is_poetry: true`); all other **`220` verses** have `is_poetry: false` and zero `\n` characters:
  - **`10:35`:** `4` lines across `OAV` / `OLV` / `ODV` (1 prose intro + 3 poetic cola). OSHB `Leb Qamay` on `קוּמָה` (`H6965`) overridden to `Arise` / `Rise up`.
  - **`10:36`:** `3` lines across `OAV` / `OLV` / `ODV` (1 prose intro + 2 poetic cola).
  - **`12:6`:** `4` lines across `OAV` / `OLV` / `ODV` (`OAV` preserves casus pendens `—[I,] YHWH—`; `OLV`/`ODV` follow `a prophet of Yahweh among you`; OSHB `mirror` on `בַּמַּרְאָה` `H4759` overridden to `vision`).
  - **`12:7`:** `2` lines across `OAV` / `OLV` / `ODV` (OSHB `between` on `בֵּיתִי` and `forasmuch as` on `כֵן` overridden).
  - **`12:8`:** `4` lines across `OAV` / `OLV` / `ODV` (Swete LXX `τὴν δόξαν Κυρίου` softening `תְּמֻנַת יְהוָה` accurately documented).

### 2.3 Ketiv/Qere Hard Lock (`12:3`) — **PASS**
- Verified directly in `data/ot/NUM/ch_12.json`: `[{'ketiv': 'ענו', 'qere': 'עָנָיו'}]`.
- Primary tiers render *Qere* sense (`very humble` / `exceedingly humble` / `extraordinarily humble`).
- Apparatus accurately notes: WLC B19A exact polarity (`Ketiv ענו / Qere עָנָיו`), inverted Rabbinic printed tradition (`עניו`/`עָנָו`), sole singular `H6035` in the entire OT (verified live: `22×` total — 21 plural + 1 singular `HAamsa` at `12:3`), SP `ענו`, Swete LXX `πραὺς σφόδρα`, and `4QNumᵇ` (`4Q27`, Col. I, line 9, DJD XII) `ענו מואדה`.

### 2.4 Skin-Disease Lock (`12:10` 2×) — **PASS**
- Both `H6879` tokens (`12:10#7` `מְצֹרַעַת`, `12:10#14` `מְצֹרָעַת`) rendered `afflicted-with-a-skin-disease` / `afflicted with a skin disease` / `had a skin disease` / `covered with a skin disease`.
- `0` occurrences of `leper`, `leprosy`, or `leprous` in any main translation tier across `NUM 7–12`. Swete LXX `λεπρῶσα` properly noted in `exegetical_note`.

### 2.5 Key Cruces, Templates, Offsets, Morph Mis-Tags & Live WLC Counts — **PASS (after 5 apparatus edits)**
- **`NUM 7` 12-day template micro-diffs:**
  - Slot +0 (`7:12, 18, 24..78`): Day 1 (`11t`, `וַיְהִי הַמַּקְרִיב`, no `נָשִׂיא`), Day 2 (`8t`, finite `הִקְרִיב` + `נְשִׂיא יִשָּׂשכָר`), Days 3–10 (verbless `נָשִׂיא לִבְנֵי`; Day 8 `9t` from `פְּדָה־צוּר`), Days 11–12 (`10t`, cardinal `בְּיוֹם עַשְׁתֵּי עָשָׂר יוֹם` / `שְׁנֵים עָשָׂר יוֹם`). All 12 leader names match locked spellings (`0` drift).
  - Slot +1 (`7:13, 19, 25..79`): Day 1 `וְקָרְבָּנוֹ` (`20t`), Day 2 `הִקְרִב אֶת־קָרְבָּנוֹ` (`22t`), Days 3–12 bare `קָרְבָּנוֹ` (`20t`). Verified exact grouping (`3/3/2` unique strings matching MT micro-diffs).
  - Slots +2 (`6t`), +3 (`11t`), +4 (`4t`): `100%` verbatim (`1` unique string per tier across all 12 days).
  - Slot +5 (`17t`; `7:59` `18t` spaced `פְּדָה צוּר`): `1` unique prefix per tier across all 12 days. Plene `עַתּוּדִים` (`7:17, 23`) vs. defective `עַתֻּדִים` (`7:29–88`) verified in WLC.
  - **`7:3`:** `עֶגְלֹת צָב` (`H6632a`) overridden from `lizard` to `covered wagons`.
  - **`7:10`:** Token indices verified (`#2` `הַנְּשִׂאִים`, `#10` `הַנְּשִׂיאִם`).
  - **`7:29, 41`:** Swete LXX B omissions of `τράγους πέντε` verified and documented.
  - **`7:85–88` arithmetic:** Silver `12×(130+70) = 2,400` shekels; gold `12×10 = 120` shekels; burnt/sin `48` animals (`7:87`) + peace `204` animals (`7:88`) = **`252` animals** (`36` bulls, `72` rams, `72` male goats, `72` yearling lambs). Exact.
  - **`7:89`:** `כַּפֹּרֶת` (`H3727`, sole occurrence in Numbers) locked to `atonement cover` / `atonement-cover` (`0` `mercy seat`). Rare Hithpael participle `מִדַּבֵּר` (`H1696`, `HVtrmsa`) confirmed live as occurring exclusively in `NUM 7:89`, `EZK 2:2`, `EZK 43:6` (`2SA 14:13` `וּמִדַּבֵּר` is `HC/R/Vpc` — preposition + Piel inf. const., not Hithpael participle).
- **`8:16`:** `פִּטְרַת` (`H6363`) confirmed live as the sole feminine instance in the OT (`12×` total: `11` masculine `פֶּטֶר` + `1` feminine `פִּטְרַת` at `8:16`).
- **`8:24`:** Age `25–50` vs. `NUM 4` `30–50` and Swete LXX systematic harmonization accurately documented.
- **`9:10`:** *Punctum extraordinarium* `רְחֹקָהׄ` (`9:10#14`, `U+05C4`) verified in WLC and edited for passage/token precision (see §3).
- **`9:12#3`:** `מִמֶּנּוּ` (`H4480` OSHB `HR/Sp1cp` mis-tag) correctly rendered 3ms (`any of it` / `none of it`) and documented.
- **`10:29#22`, `10:32#13`, `11:16#25`:** All 3 pausal 2ms `Sp2fs` mis-tags (`לָךְ`, `לָךְ`, `עִמָּךְ`) correctly rendered 2ms (`you`) and documented.
- **`10:34–36`:** Inverted *nun*im (Leningrad Codex B19A; note clarified in `10:1` — U+05C6 is not encoded in digitized OSHB JSON) and Swete LXX physical order `10:33→35→36→34` documented.
- **`11:15#3` (`אַתְּ`), `11:15#14` (`אֶרְאֶה`, OSHB `HVqc` mis-tag), `11:21#16` (`וְאָכְלוּ`, OSHB `HC/Vqq1cp` mis-tag):** All verified directly in `data/ot/NUM/ch_11.json`, accurately translated, and accurately noted.
- **`11:25` (`וְלֹא יָסָפוּ`):** Follows MT + Swete LXX (`יָסַף`); unverified `"Samaritan Pentateuch tradition"` attribution removed from the `סוּף` alternative (see §3).
- **`12:16`:** Swete LXX chapter-boundary offset to `13:1` verified in `data/ot/NUM/ch_13.json`.
- **Qumran DSS DJD Bounds:** Verified ZERO out-of-bounds positive citations across all 225 verses (`2Q8` strictly `7:88`; `4Q27` strictly `11:31–35; 12:1–6, 8–11`, explicitly flagged lacunose at `12:7` and `12:12–16`; `4Q23` strictly `8:7–12, 21–22; 9:3–10, 19–20; 10:13–23; 11:4–5, 16–22; 12:3–12`).
- **Live WLC OT / Torah / NUM Counts Verified:** `H3727` (27/26/1), `H6632` (3/2/1), `H2598` (8/4/4), `H6035` (22/1/1), `H2420` (17/1/1), `H8544` (10/8/1), `H3571` (2/2/2), `H410` (245/50/10), `H113` (328/91/6), `H2689` (29/5/5), `H7782` (72/0/0 in NUM), `H628` (1/1/1), `H7180` (1/1/1), `H20` (1/1/1), `H2682` (21/1/1), `H1211` (1/1/1), `H7762` (1/1/1), `H3955` (2/1/1), `H2214` (1/1/1), `H596` (2/1/1), `H916` (2/1/1), `H3417` (3/3/2), `H2973` (4/1/1), `H4294` (`35×` in NUM 1–12), `H5387` (`41×` in NUM 1–12), `H3709` (`17×` in NUM 4 & 7), `H8163` (`13×` in NUM 7), `H7307` (`5×` Spirit in `11:17–29` + `1×` wind in `11:31`).

### 2.6 Formatting, Glossary & Clean-Room Hygiene — **PASS**
- `0` single square brackets `[...]` in `OLV` / `ODV`.
- `0` straight ASCII quotes (`'`/`"`) in main tiers or `exegetical_note`.
- `100%` balanced curly quotes (`“ ”` / `‘ ’`) across all 6 chapters and notes.
- `0` stray markdown `*italic*` or `_` spans in main tiers or `exegetical_note`.
- `0` `shall` and `0` English contractions in `ODV`.
- `0` doubled adjacent words (excluding literal `Amen`) and `0` double spaces.
- `0` glossary drift (`lampstand`, `tent of meeting`, `atonement cover`, `covered wagons`, `skin disease`, locked chieftain names) and clean-room original English cadence throughout.

---

## 3. Complete Itemized Surgical Edits Applied (`5` Edits)

| # | File | Ref | Field | Before | After | Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `ch_09.json` | `9:10` | `exegetical_note` | `one of ten famed dotted words in the Torah` | `one of ten famed dotted passages (puncta extraordinaria) in the Torah` | Live WLC contains **11** `U+05C4` dotted tokens across **10** Torah passages (`DEU 29:28` spans `לָׄנׄוּׄ וּׄלְׄבָׄנֵׄיׄנׄוּׄ`). |
| 2 | `ch_10.json` | `10:1` | `exegetical_note` | `2 Masoretic inverted nunim (׆) framing vv. 35–36,` | `2 Masoretic inverted nunim (׆) framing vv. 35–36 in Leningrad Codex B19A,` | Clarifies manuscript provenance since `U+05C6` is absent from the digitized OSHB JSON string in `data/ot/NUM/ch_10.json`. |
| 3 | `ch_11.json` | `11:25` | `exegetical_note` | `reflected in Targum Onkelos, Samaritan Pentateuch tradition, and Vulgate nec ultra cessaverunt` | `reflected in Targum Onkelos and Vulgate nec ultra cessaverunt` | Removes unverified Samaritan Pentateuch attribution for the `סוּף` (*"did not cease"*) alternative; SP shares MT's consonants `ולא יספו`. |
| 4 | `ch_12.json` | `12:1` | `exegetical_note` | `(דָבַר H1696, Piel wayyiqtol 3fs)` | `(דָּבַר H1696, Piel wayyiqtol 3fs)` | Restores missing dagesh lene in dictionary lemma `דָּבַר` (matching `7:89` and standard vocalization). |
| 5 | `ch_12.json` | `12:13` | `exegetical_note` | `five Hebrew words (eleven syllables), אֵל נָא רְפָא נָא לָהּ` | `five Hebrew words (eleven consonants, six syllables), אֵל נָא רְפָא נָא לָהּ` | **Factual error fix:** `אֵל נָא רְפָא נָא לָהּ` (`אלנארפאנאלה`) has **11 consonants** and **6 syllables** (`ʾēl-nāʾ-rĕ-pāʾ-nāʾ-lāh`), not 11 syllables. |

### Edit Count by Chapter & Field
- `ch_07.json`: `0` edits
- `ch_08.json`: `0` edits
- `ch_09.json`: `1` edit (`exegetical_note`)
- `ch_10.json`: `1` edit (`exegetical_note`)
- `ch_11.json`: `1` edit (`exegetical_note`)
- `ch_12.json`: `2` edits (`exegetical_note`)

---

## 4. Post-Edit Gate Verification Output

```text
NUM 07: vv=89 H3068=3  (OAV=3,  OLV=3,  ODV=3)  poetry=[]       errs=0 warns=0 auditor_model=''
NUM 08: vv=26 H3068=13 (OAV=13, OLV=13, ODV=13) poetry=[]       errs=0 warns=0 auditor_model=''
NUM 09: vv=23 H3068=17 (OAV=17, OLV=17, ODV=17) poetry=[]       errs=0 warns=0 auditor_model=''
NUM 10: vv=36 H3068=12 (OAV=12, OLV=12, ODV=12) poetry=[35, 36] errs=0 warns=0 auditor_model=''
NUM 11: vv=35 H3068=20 (OAV=20, OLV=20, ODV=20) poetry=[]       errs=0 warns=0 auditor_model=''
NUM 12: vv=16 H3068=9  (OAV=9,  OLV=9,  ODV=9)  poetry=[6, 7, 8] errs=0 warns=0 auditor_model=''
OVERALL: H3068=74, ERRORS=0, WARNINGS=0
```

*No other chapters (`NUM 1–6, 13–36`), `GEN`, `EXO`, `LEV`, `DEU`, or NT files were modified.*
