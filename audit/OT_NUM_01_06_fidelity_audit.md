# Wave N1 Pass 2A — Philological & Text-Critical Fidelity Audit: Numbers 1–6

- **Corpus / Scope:** Numbers 1–6 (`NUM 01–06`, **6 chapters, 246 verses, 3,018 WLC tokens**)
- **Base Text & Secondary Witnesses:** Westminster Leningrad Codex (WLC / OSHB, Public Domain / CC BY 4.0); Swete Septuagint (1909–1930, Codex Vaticanus B base); Samaritan Pentateuch (SP); DJD-verified Qumran scrolls (`4Q23`, `1Q3`, `2Q6`, `4Q121`); Ketef Hinnom silver amulets (`KH1`, `KH2`)
- **Governance:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/NUM/brief_01_12.md`, `data/ot/glossary_pentateuch.json` (146 locked entries)
- **Translator Model (preserved):** `Gemini Neon (XHigh)`
- **`auditor_model` Status:** Left empty (`""`) pending Pass 3 completion
- **Gate Result (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`ch_01`–`ch_06`)
- **Surgical Edits Applied:** **7 edits total** (all in `exegetical_note`; **0 main-tier text edits required** — `OAV`, `OLV`, and `ODV` passed every fidelity, lexical, poetic, and formatting lock cleanly!)

---

## 1. Edit Summary by Chapter & Field

| Chapter | Verses | WLC Tokens | Edits | Fields Modified | Notes |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`NUM 01`** | 54 | 588 | **1** | `exegetical_note` (`1:52`) | Corrected `H1714` `דֶּגֶל` count in ch. 2 (`9×` → `8×`) |
| **`NUM 02`** | 34 | 341 | **0** | — | Clean (note non-blocking observation on `OAV` `[were]` below) |
| **`NUM 03`** | 51 | 599 | **5** | `exegetical_note` (`3:1, 39, 40, 43, 49`) | Marked DJD IX `4Q121` `3:39?` tentative; clarified `H6306` orthography & `Ps 49:9 [Eng. 49:8]` |
| **`NUM 04`** | 49 | 668 | **1** | `exegetical_note` (`4:14`) | Clarified Swete LXX utensil order (`τὰς φιάλας` 3rd, `τὸν καλυπτῆρα` 4th) |
| **`NUM 05`** | 31 | 462 | **0** | — | Clean; all 10 `Sp2fs`, 6 *Qere Perpetuum* `הִוא`, Skin-Disease Lock, `H4229` verified |
| **`NUM 06`** | 27 | 360 | **0** | — | Clean; `6:24–26` `2/2/2` poetry, `15/20/25` consonants, `KH1`/`KH2`, `H2603` verified |
| **TOTAL** | **246** | **3,018** | **7** | **`exegetical_note` only** | **0 errors, 0 warnings** |

---

## 2. Itemized Surgical Edits Applied

1. **`NUM 1:52` — `exegetical_note` (`translations/ot/NUM/ch_01.json`)**
   - **Defect:** Cited `All 13 Pentateuchal occurrences of דֶּגֶל stand in Numbers 1–12 (1:52; 2:2–34 [9×]; 10:14, 18, 22, 25; elsewhere only Song 2:4)`, where `1 + 9 + 4 = 14` contradicted both `13` and `NUM 2:2`’s correct note (`8× in ch. 2`). Live WLC confirms `H1714` occurs **14× OT / 13× Torah (`NUM`)**: `1:52 [1×]`, **`2:2, 3, 10, 17, 18, 25, 31, 34 [8×]`**, `10:14, 18, 22, 25 [4×]`, `SNG 2:4 [1×]`. (Echoed from a typo in `brief_01_12.md`.)
   - **Change:** `2:2–34 [9×]` → `2:2–34 [8×]`.

2. **`NUM 3:1` — `exegetical_note` (`translations/ot/NUM/ch_03.json`)**
   - **Defect:** Listed `4QLXXNum (4Q121 / Rahlfs 803, DJD IX)` as securely extant across `3:39–43, 50–51`. In DJD IX (Skehan, Ulrich & Sanderson, pp. 187–194, frg. 23), `3:39` is queried (`3:39?`).
   - **Change:** `3:39–43, 50–51` → `3:39?, 40–43, 50–51`.

3. **`NUM 3:39` — `exegetical_note` (`translations/ot/NUM/ch_03.json`)**
   - **Defect:** Stated `(both 2QNumᵃ [2Q6, extant 3:38–41] and 4QLXXNum [4Q121, extant 3:39–43, 50–51] also overlap this verse)` without flagging DJD IX’s tentative `3:39?` identification or noting that neither fragment preserves an explicit variant deciding the dotted word `וְׄאַׄהֲׄרֹׄןׄ`.
   - **Change:** `(2QNumᵃ [2Q6, extant 3:38–41] overlaps this verse, and 4QLXXNum [4Q121, DJD IX, extant 3:39?, 40–43, 50–51] is tentatively reconstructed for 3:39; neither fragment preserves an explicit variant deciding the dotted word).`

4. **`NUM 3:40` — `exegetical_note` (`translations/ot/NUM/ch_03.json`)**
   - **Change:** `4QLXXNum (4Q121, 3:39–43)` → `4QLXXNum (4Q121, 3:39?, 40–43)` (cross-chapter DJD IX consistency).

5. **`NUM 3:43` — `exegetical_note` (`translations/ot/NUM/ch_03.json`)**
   - **Change:** `(3:39–43, resuming at 3:50–51)` → `(3:39?, 40–43, resuming at 3:50–51)` (cross-chapter DJD IX consistency).

6. **`NUM 3:49` — `exegetical_note` (`translations/ot/NUM/ch_03.json`)**
   - **Defect:** Cited `הַפִּדְיוֹם (H6306, ‘the ransom / redemption money,’ only here and Exod 21:30; Ps 49:9 in the OT)` without clarifying the unique `-ם` ending vs. `-ן` or the MT/English verse offset on Ps 49. Live WLC verifies all 3× OT occurrences of `H6306`: `EXO 21:30#6` (`פִּדְיֹן`), `NUM 3:49#5` (`הַפִּדְיוֹם`), and `PSA 49:9#2` (`פִּדְיוֹן`, Eng. `49:8`).
   - **Change:** `הַפִּדְיוֹם (H6306, ‘the ransom / redemption money,’ only here with final mem; elsewhere Exod 21:30 פִּדְיֹן and Ps 49:9 [Eng. 49:8] פִּדְיוֹן, 3× total in the OT)`.

7. **`NUM 4:14` — `exegetical_note` (`translations/ot/NUM/ch_04.json`)**
   - **Defect:** Stated `Also note Swete LXX replaces ‘shovels’ with τὸν καλυπτῆρα (‘the cover’).` In the verse text, MT orders `firepans, forks, shovels, sprinkling-basins` while Swete LXX orders `τὰ πύρια, τὰς κρεάγρας, τὰς φιάλας, καὶ τὸν καλυπτῆρα` (`firepans, meat forks, sprinkling basins, and the cover`).
   - **Change:** `Also note Swete LXX lists τὰς φιάλας (‘sprinkling basins’) third and puts τὸν καλυπτῆρα (‘the cover’) fourth where MT lists ‘shovels’ then ‘sprinkling basins.’`

---

## 3. Core Checklist Verification (`NUM 1–6`)

### 3.1 Divine Names (`CHARTER.md` §5.1) — PASS
- Exact `H3068` (`יהוה`) per-verse parity confirmed across all **58×** occurrences (`NUM 1`: 4× [`1, 19, 48, 54`]; `NUM 2`: 3× [`1, 33, 34`]; `NUM 3`: 16× [`1, 4(2×), 5, 11, 13, 14, 16, 39, 40, 41, 42, 44, 45, 51(2×)`]; `NUM 4`: 8× [`1, 17, 21, 37, 41, 45, 49(2×)`]; `NUM 5`: 12× [`1, 4, 5, 6, 8, 11, 16, 18, 21(2×), 25, 30`]; `NUM 6`: 15× [`1, 2, 5, 6, 8, 12, 14, 16, 17, 20, 21, 22, 24, 25, 26`]).
- `OAV` = `YHWH` (58/58); `OLV` = `Yahweh` (58/58); `ODV` = `Yahweh` (58/58). **`0`** occurrences of `LORD`/`Jehovah`.
- `0× H3069`, `0× H3050`, `0× H136`, `0× H113`, `0× H410`, and **`1× H430`** (`6:7#11 אֱלֹהָיו` = `his God`, overriding automated gloss).
- Confirmed **`0× H3068`** in `6:27` (Swete LXX `Κύριος` plus documented in `exegetical_note`).

### 3.2 Poetry Lock & Cola Parity — PASS
- Strictly **`3` verses** set to `is_poetry: true`: **`NUM 6:24–26`**. All other **`243` verses** are `is_poetry: false` with zero `\n` line breaks.
- Line counts and word-ratio gates (`0.85–4.2`):
  - `6:24` (3 tokens, 15 consonants): `OAV=2 / OLV=2 / ODV=2` lines; `7 / 7 / 7` words (ratio `2.33`).
  - `6:25` (5 tokens, 20 consonants): `OAV=2 / OLV=2 / ODV=2` lines; `12 / 13 / 13` words (ratios `2.40 / 2.60 / 2.60`).
  - `6:26` (7 tokens, 25 consonants): `OAV=2 / OLV=2 / ODV=2` lines; `13 / 12 / 12` words (ratios `1.86 / 1.71 / 1.71`).

### 3.3 Ketiv/Qere & Masoretic *Puncta Extraordinaria* — PASS
- **`NUM 1:16`:** WLC *Ketiv* `קריאי` / *Qere* `קְרוּאֵי`. All three tiers follow *Qere* (`called-ones [chosen]` / `those chosen` / `the chosen leaders`); `exegetical_note` documents both *Ketiv* and *Qere*, Swete LXX `ἐπίκλητοι`, SP `קריאי`, and Qumran lacuna.
- **`NUM 3:39#7` (`וְׄאַׄהֲׄרֹׄןׄ`):** *Puncta extraordinaria* (`U+05C4`) documented accurately with SP/Syriac omission vs. MT/Swete LXX retention (updated for DJD IX `4Q121` `3:39?`).

### 3.4 Skin-Disease Lock (`NUM 5:2#9`) — PASS
- `צָרוּעַ` (`H6879`) rendered strictly as `stricken-with-skin-disease` (`OAV`) / `with a skin disease` (`OLV`/`ODV`). **`0`** instances of `leper`, `leprosy`, or `leprous` in any main tier across `NUM 1–6`. Swete LXX `λεπρόν` documented in `exegetical_note`.

### 3.5 Key Cruces, Census Tallies, Offsets & Lexical Locks — PASS
- **`1:14` `Deuel` vs. `2:14` `Reuel`:** Exact MT dalet/resh split preserved (`1:14` `Deuel`, `2:14` `Reuel`); Swete LXX `Ῥαγουήλ` harmonization and SP `דעואל` documented at both verses.
- **Tribal chieftain transliterations:** Zero drift across `NUM 1–2` (`Nahshon`, `Nethanel`, `Zurishaddai`, `Pedahzur`, `Ochran`, `Gideoni`, `Helon`, etc.); zero OSHB archaic forms (`Naashon`, `Nethaneel`, `Raguel`, `Ocran`, `Gereshonite`, `Jitsharite`, `Machlite`).
- **`1:24–37` Swete LXX Gad reorder:** MT followed cleanly across all 14 verses; Greek shift (Gad moved to `1:36–37`) and Vaticanus B `1:33` slip (`32,300` vs. `32,200`) documented transparently.
- **All census tallies verified:**
  - `NUM 1–2` military census: `46,500 + 59,300 + 45,650 + 74,600 + 54,400 + 57,400 + 40,500 + 32,200 + 35,400 + 62,700 + 41,500 + 53,400 =` **`603,550`** (`1:46; 2:32`). Camp wings: East `186,400` (`2:9`), South `151,450` (`2:16`), West `108,100` (`2:24`), North `157,600` (`2:31`) = **`603,550`**. Vaticanus B slips documented (`2:3` direction, `2:21` `32,400`, `2:26` `62,500`).
  - `NUM 3` Levites & firstborn redemption: `7,500 + 8,600 + 6,200 = 22,300` vs. MT/LXX **`22,000`** (`3:39`); Vaticanus B Merari slip `6,050` (`3:34`); `22,273 - 22,000 = 273 × 5 =` **`1,365`** sanctuary shekels (`3:43–50`).
  - `NUM 4` active Levites: `2,750 + 2,630 + 3,200 =` **`8,580`** (`4:36, 40, 44, 48`); Vaticanus B Kohath slip `2,250` (`4:36`) documented.
- **`NUM 4` age range (`30–50` vs. Swete LXX `25–50`):** All **7×** verses (`4:3, 23, 30, 35, 39, 43, 47`) faithfully render MT **`thirty ... fifty`** and document Swete LXX’s systematic `25–50` harmonization with `NUM 8:24`.
- **`4:14` bronze-basin LXX (+ SP) expansion:** Documented with full Greek text and English translation; main tiers follow MT.
- **`4:18` sole `שֵׁבֶט` (`H7626`) in `NUM 1–12`:** Verified live (`1×` `H7626` vs. `35×` `H4294` `מַטֶּה` in `NUM 1–12`, `25×` in `NUM 1–6`).
- **`5:19–22` 10 true `Sp2fs` tokens:** All 10 verified live (`5:19#11, #17`; `5:20#5, #10, #14`; `5:21#12, #16, #20, #23`; `5:22#5`) and translated cleanly.
- **`5:6, 13, 14, 18, 28, 31` *Qere Perpetuum* `הִוא`:** All 6 verified live (plus plene `5:13#10`, `5:14#18`, and true masc. `5:15#26` `הוּא`).
- **`5:23#7` `H4229` (`וּמָחָה`):** Rendered `wash-[them]-off` / `wash them off` / `wash the ink off` (overriding `full of marrow`).
- **`6:24–26` Ketef Hinnom `KH1`/`KH2`:** Verified accurately against Barkay, Vaughn, Lundberg & Zuckerman (*BASOR* 334 [2004]: 41–71).
- **`6:25#5` `H2603` (`וִיחֻנֶּךָּ`):** Rendered `be-gracious to you` / `be gracious to you` / `show his grace to you` (overriding `be loathsome`).

### 3.6 Live WLC Count Claims Inside `exegetical_note` — VERIFIED
| Lemma / Form | Strong’s / Morph | Live WLC Count | Verified Note Location |
| :--- | :--- | :--- | :--- |
| `וַיִּתְיַלְדוּ` | `H3205` Hithpael | `1×` OT (`NUM 1:18`) | `1:18` — exact |
| `הָתְפָּקְדוּ` | `H6485` Hothpaal | `4×` OT (`NUM 1:47; 2:33; 26:62; 1KI 20:27`) | `1:47` — exact |
| `דֶּגֶל` | `H1714` | `14×` OT / `13×` Torah (`1:52; 2:2–34 [8×]; 10:14,18,22,25; SNG 2:4`) | `1:52` **FIXED** (`9×` → `8×`); `2:2` exact |
| `פִּדְיוֹם` / `פִּדְיֹן` | `H6306` | `3×` OT (`EXO 21:30; NUM 3:49; PSA 49:9 [Eng. 49:8]`) | `3:49` **CLARIFIED** |
| `שָׁרֵת` | `H8335` | `2×` OT (`NUM 4:12; 2CH 24:14`) | `4:12` — exact |
| `תַּחַשׁ` | `H8476` | `14×` OT / `13×` Torah / `7×` `NUM` (`4:6,8,10,11,12,14,25`) | `4:1, 6, 25` — exact |
| `שֵׁבֶט` | `H7626` | `190×` OT / `32×` Torah / `1×` `NUM 1–12` (`4:18`) | `4:1, 18` — exact |
| `שָׂטָה` | `H7847` | `6×` OT / `4×` `NUM` (`5:12, 19, 20, 29`) | `5:12` — exact |
| `צָבָה` (adj.) | `H6639` | `1×` OT (`NUM 5:21`) | `5:21` — exact |
| `אָמֵן` | `H543` | `30×` OT; earliest canonical occurrence `NUM 5:22` | `5:22` — exact |
| `מִשְׁרָה` | `H4952` | `1×` OT (`NUM 6:3`) | `6:3` — exact |
| `חַרְצָן` / `זָג` | `H2785` / `H2085` | `1×` OT each (`NUM 6:4`) | `6:4` — exact |
| `פֶּרַע` | `H6545` | `2×` OT (`NUM 6:5; EZK 44:20`) | `6:5` — exact |

### 3.7 Anti-Lacuna Qumran Bounds Audit — PASS
- **`4QNumᵇ` (`4Q27`):** NEVER cited as extant anywhere in `NUM 1–6` (explicitly marked lacunose, beginning at `11:31`).
- **`4QLev-Numᵃ` (`4Q23`, DJD XII):** Cited only within `1:1–5, 21–22, 36–40`, `2:18, 20, 31–32`, `3:3–16, 18–19, 51`, `4:1–12, 40–49`, `5:1–9` (lacunose in `5:10–31` and all of `NUM 6`).
- **`1QpaleoLev-Num` (`1Q3`, DJD I):** Cited only at `1:48–50`.
- **`2QNumᵃ` (`2Q6`, DJD III):** Cited only at `3:38–41, 51; 4:1–3`.
- **`4QLXXNum` (`4Q121`, DJD IX):** Updated to `3:39?, 40–43, 50–51; 4:1, 5–9, 11–16`.
- **`KH1` & `KH2`:** Cited only at `6:1` (intro summary) and `6:24–26`.

### 3.8 Formatting, Clean-Room & Gate Audit — PASS
- `0` straight ASCII quotes (`'`/`"`), `100%` balanced curly double quotes (`“...”`) in all 4 fields across all 6 chapters.
- `0` single square brackets `[...]` in `OLV`/`ODV`; `0` stray markdown italics; `0` `\bshall\b` in `ODV`; `0` contractions in `ODV`; `0` doubled words.
- `0` automated OSHB trap leaks (`rising mist`, `vapour`, `forasmuch`, `Leb Qamay`, `lizard`, `marrow`, `loathsome`, `provender`, `fortunatus`, `Rôsh`, `satyr`, `candlestick`, `mercy seat`, `tabernacle of the congregation`, `settled abode`, `badger`, `porpoise`, `leper/leprosy/leprous`, `between`).
- `0` commercial translation echoes detected.
- Word-ratio check: all 738 tier-verse strings well inside `[0.85, 4.2]` (extremes: min `0.91` at `1:54` `ODV`, max `3.17` at `4:24` `OAV`).
- Final `export_bible.audit_ot_chapter("NUM", ch, src, tr)` for `ch = 1..6`: **`0 errors, 0 warnings`**.

---

## 4. Non-Blocking Observation for Pass 2B / Pass 3
- **`NUM 2:4, 6, 8, 11, 13, 15, 19, 21, 23, 26, 28, 30` (`OAV`):** The verbless nominal clauses use supplied past-tense `[were]` inside a future-tense divine command speech (`shall encamp`, `shall be`, `shall set out`), referring back to the completed census in ch. 1 (parallel to `2:9, 16, 24, 31`). `OLV` uses timeless `being` and `ODV` uses present `numbers`. Stylistically acceptable; flagged for consistency review only if desired in Pass 3.
