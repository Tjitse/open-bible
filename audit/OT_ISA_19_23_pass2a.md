# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) Chapters 19–23

- **Scope:** `ISA 19–23` (`91` vv, `1,150` WLC/OSHB tokens)
- **Files Audited:** `translations/ot/ISA/ch_19.json`–`ch_23.json` against `data/ot/ISA/ch_19.json`–`ch_23.json`, `data/ot/brief_ISA.md`, `data/ot/glossary_major_prophets.json`, Swete `LXX-B`, and full OT WLC (`data/ot/`).
- **Auditor Status:** `auditor_model` intentionally left `""` across all 5 chapters for Pass 3.

---

## 1. Quantitative & Hard-Lock Verification

| Chapter | Verses | Tokens | Genre / `\n` Parity | `H3068` | `H3069` | K/Q (v/p) | `export_bible.audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---|---:|---:|---:|---|---|
| **19** | 25 | 327 | Poetry (`25` vv, exact `\n` parity) | 17 | 0 | 0/0 | `([], [])` | `""` |
| **20** | 6 | 96 | Prose (`6` vv, `0` `\n`) | 2 | 0 | 0/0 | `([], [])` | `""` |
| **21** | 17 | 202 | Poetry (`17` vv, exact `\n` parity) | 2 | 0 | 0/0 | `([], [])` | `""` |
| **22** | 25 | 308 | Poetry (`25` vv, exact `\n` parity) | 4 | **4** | 0/0 | `([], [])` | `""` |
| **23** | 18 | 217 | Poetry (`18` vv, exact `\n` parity) | 5 | 0 | **2/2** | `([], [])` | `""` |
| **Total** | **91** | **1,150** | **`6` prose / `85` poetic** | **30** | **4** | **2/2** | **ALL `([], [])`** | **ALL `""`** |

- **Divine Names (`34` exact parity, `0` `LORD`):**
  - `H3068` = `30` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`).
  - `H3069` = `4` (`22:5, 22:12, 22:14, 22:15`) — all `4/4` compound `אֲדֹנָי יְהוִה` rendered strictly as `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`).
  - `H3050` (*Yah*) = `0`; `H7585` (*Sheol*) = `0`.
- **Masoretic *Ketiv/Qere* (`2/2`):**
  - `23:12`: *Ketiv* `כתיים` / *Qere* `כִּתִּים` — primary tiers follow *Qere* (`Kittim`); note cites both.
  - `23:13`: *Ketiv* `בחיניו` / *Qere* `בַחוּנָיו` — primary tiers follow *Qere* (`siege-towers`); note cites both.
- **Key Text-Critical Cruces:**
  - `19:18`: MT `עִיר הַהֶרֶס` (*City of Destruction*) vs. `1QIsaᵃ` `עיר החרס` (*City of the Sun*, verified) vs. Swete `πόλις ἀσεδὲκ` (verified).
  - `21:8`: MT `אַרְיֵה` (*lion*) vs. `1QIsaᵃ` `הרואה` (*the seer / lookout*, verified) vs. Swete `καὶ κάλεσον Οὐρείαν` (verified).
  - `22:22`: MT `מַפְתֵּחַ בֵּית־דָּוִד` (*key of the house of David*) vs. Swete `τὴν δόξαν Δαυεὶδ` and `ἄρξει` (verified).
- **Hygiene & Glossary:** `0` ASCII quotes, `100%` chapter-level balanced curly double & single quotes (`20:3–6`, `21:6–7`, `21:8–9`, `21:16–17`, `22:15–24` multi-verse speeches verified), `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language, `0` word-ratio violations (`0.85 <= ratio <= 4.2`). All `glossary_major_prophets.json` locks (`H4853`, `H457`, `H5002`, `H3541`, `H6635`, `H7605`, `H5771`, `H6822`, `H226`, `H3467`, `H136+H3069`) verified compliant.
- **`verify_major_prophets.py`:** `0` non-auditor issues on `ISA 19–23` (only expected `missing auditor_model` on chs. 19–23).

---

## 2. Programmatic Verification of WLC Frequencies, Hapax Claims & Swete Greek

- **Hapax / Rare OT Frequency Claims (`data/ot/` full 39-book WLC scan):**
  - All `13` claimed hapax legomena verified **`1×` OT exact**: `H6169` (`19:7`), `H8305` (`19:9`), `H5773` (`19:14`), `H2283` (`19:17`), `H2041` (`19:18`), `H6844` (`21:5`), `H4098` (`21:10`), `H4724` (`22:11`), `H2925` (`22:17`), `H6802` (`22:18`), `H6849` (`22:24`), `H971` (`23:13`), `H2630` (`23:18`).
  - `H328` (`19:3` `הָאִטִּים`): `6×` OT total; plural `הָאִטִּים` is indeed a hapax plural.
  - `H578` (`19:8` `אָנָה I`): `2×` OT (`Isa 3:26; 19:8`) — exact.
  - `H4693` (`19:6` `מָצוֹר`): `4×` OT (`2 Kgs 19:24; Isa 19:6; 37:25; Mic 7:12`) — exact.
  - `H8356` (`19:10` `שָׁתוֹת`): `2×` OT (`Isa 19:10; Ps 11:3`) — exact.
  - `H5623` (`20:1` `סַרְגוֹן`): `1×` OT — exact.
  - `H8661` (`20:1` `תַרְתָּן`): `2×` OT (`2 Kgs 18:17; Isa 20:1`) — exact.
  - `H4007` (`20:5` `מַבָּט`): `3×` OT (`Isa 20:5, 6; Zech 9:5`) — exact.
  - `H73` (`22:21` `אַבְנֵט`): **`9×` OT** (`Exod 28:4, 39, 40; 29:9; 39:29; Lev 8:7, 13; 16:4; Isa 22:21`) — **factual error caught & fixed** (see §3).
- **Source Tag Anomaly Noted (not mutated in `data/`):** At `19:5`, OSHB tags in `data/ot/ISA/ch_19.json` swap `H3001` (`יָבֵשׁ`) and `H5405` (`נָשַׁת`). The translation and `exegetical_note` correctly identify `נָשַׁת` as `H5405` (`Isa 41:17; Jer 51:30`) and `יָבֵשׁ` as `H3001`.
- **Swete `LXX-B` Greek Verification:** `81` Greek spans checked against `data/ot/ISA/ch_19..23.json` `lxx_text` → **`72` exact verbatim matches + `9` standard acute-for-grave sandhi citation forms, `0` mismatches** (after fixing `22:21` `στέφανον` → `τὸν στέφανόν σου`).
- **Cross-References:** All cited MT/EV parallel verses verified (`19:1, 2, 5, 6, 7, 8, 9, 10, 11, 14, 15, 16, 18, 19, 20, 21, 22, 23, 24, 25; 20:1, 2, 3, 4, 5; 21:5, 6, 9, 11, 16, 17; 22:2, 3, 4, 6, 8, 9, 11, 14, 15, 20, 21, 22, 23; 23:2, 3, 7, 8, 9, 11, 12, 13, 15, 16, 17, 18`).

---

## 3. Itemized Surgical Edits Applied (`6` Edits Across `3` Files)

| File | Ref & Field | Before | After | Rationale |
|---|---|---|---|---|
| `ch_19.json` | `19:17` `analytical` | `everyone to whom one mentions it to him will dread,` | `everyone to whom one mentions it [lit. unto him] will dread,` | Removes redundant English double `"to whom... to him"` while transparently flagging resumptive Hebrew `אֵלָיו`. |
| `ch_21.json` | `21:2` `analytical` | `All [the] groaning she-caused I have made-to-cease.` | `All her groaning [i.e., she caused] I have made-to-cease.` | Preserves literal `3fs` suffix on `כָּל־אַנְחָתָה` while keeping objective-genitive meaning transparent in `OAV`. |
| `ch_21.json` | `21:6` `analytical` | `For thus said Lord to me:` | `For thus said [the] Lord to me:` | Aligns standalone `אֲדֹנָי` in `OAV` with established Isaiah convention (`6:1, 8; 7:14; 8:7; 9:7`). |
| `ch_21.json` | `21:8` `exegetical_note` | `differing by a slight graphic variation of he-resh-waw for aleph-resh-yod` | `differing by graphic and orthographic variation between he-resh-waw-aleph-he and aleph-resh-yod-he` | Accurately accounts for all letters of `1QIsaᵃ` `הרואה` (`5` letters) vs. MT `אריה` (`4` letters). |
| `ch_21.json` | `21:16` `analytical` | `For thus said Lord to me:` | `For thus said [the] Lord to me:` | Aligns standalone `אֲדֹנָי` in `OAV` with established Isaiah convention (`6:1, 8; 7:14; 8:7; 9:7`). |
| `ch_22.json` | `22:21` `exegetical_note` | `elsewhere reserved exclusively for the high-priestly vestments, Exod 28:4; Lev 8:7; note the Septuagint renders στέφανον ‘crown/wreath’` | `elsewhere reserved exclusively for priestly vestments, Exod 28:4, 39–40; Lev 8:7, 13; note the Septuagint renders τὸν στέφανόν σου ‘your crown/wreath’` | **Factual fix:** WLC scan proves `H73` (`אַבְנֵט`) is also worn by Aaron’s sons (`Exod 28:40; Lev 8:13`), not exclusively the high priest. Also aligns Swete quote verbatim (`τὸν στέφανόν σου`). |

---

## 4. Residual Notes for Pass 3

- None blocking. Prose (`20:1–6`), poetry (`85` vv), divine names (`30` `H3068` + `4` `H3069` = `34`), *Ketiv/Qere* (`23:12, 13`), `1QIsaᵃ` notes (`19:18`, `21:8`), `22:22` NT echo (`Rev 3:7`), and all hygiene/glossary gates pass cleanly. Ready for Pass 3 blind back-translation and final `auditor_model` stamp.
