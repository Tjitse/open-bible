# Pass 2B Audit Report — Esther (`EST`) Chapters 1–3

> **Scope:** `EST` `ch_01.json` (`22` vv), `ch_02.json` (`23` vv), `ch_03.json` (`15` vv) — `60` prose verses, `1,112` WLC tokens.  
> **Status:** **PASS** — `32` surgical polish edits applied (`11` in ch. 1, `11` in ch. 2, `10` in ch. 3). **`auditor_model` left `""` on all 3 chapters** (reserved for Pass 3).

---

## 1. Automated Gate Verification

| Gate | Target | Result |
|---|---|---|
| `export_bible.audit_ot_chapter('EST', 1..3)` | `([], [])` on all 3 | **PASS** — `ch_01: ([], [])`, `ch_02: ([], [])`, `ch_03: ([], [])` |
| **HARD LOCK — Zero divine names** (`\b(YHWH|Yahweh|LORD|Lord|God|lord|god)\b`) | `0` hits across `OAV`/`OLV`/`ODV` & pericope titles | **PASS** — **`0` hits** across all `60` verses |
| Canonical DSS/Qumran witness citations | `0` witness citations | **PASS** — **`0`** canonical DSS/Qumran citations (`1:1` note states *“zero surviving biblical manuscripts at Qumran”* accurately as a negative absence note; zero `4Q550` citation) |
| Poetry / newlines | `60/60` `is_poetry: false`, `0` `\n` | **PASS** — `0` poetry flags, `0` `\n` |
| `OLV`/`ODV` hygiene (`[...]`, `behold`, `shall`, `wroth`, contractions) | `0` hits | **PASS** — **`0` hits** (`2` KJV `wroth` occurrences removed from `OAV` at `1:12`, `2:21`) |
| Typography (straight ASCII quotes, unbalanced curly quotes, `*`/`_`, doubled words) | `0` issues | **PASS** — **`0` hits**; multi-verse speeches balanced (`1:16–20`, `2:2–4`, `3:8–9`) |
| Public `exegetical_note` hygiene (meta-language, capitalization typos) | `0` issues | **PASS** — **`0` hits** (`2:6` `; The` typo & `renderings` wording cleaned; `1:16`, `3:4`, `3:13` phrasing smoothed) |
| `auditor_model` unstamped | `""` on all 3 files | **PASS** — `""` on `ch_01`, `ch_02`, `ch_03` |

---

## 2. Preserved Pass 2A & Brief Locks

- **K/Q (`2/2`):** `1:16` (`מומכן` / `מְמוּכָן`) and `3:4` (`באמרם` / `כְּאָמְרָם` — *“As they spoke”*) follow *Qere* with both cited.
- **Morphology & Lexical Locks:**
  - `1:3` `OLV` `officials` (`H8269`); `3:12` `ODV` harmonized to `officials` alongside `satraps` (`H323`) and `governors` (`H6346`); `3:2–3` `ODV` shifted from `officials` to `attendants` for `עַבְדֵי` (`H5650`).
  - `3:7` `ODV` singular `a lot called Pur`.
  - `3:11` masculine `2ms` (`לָךְ` / `בְּעֵינֶיךָ`) preserved and explained in note.
  - `H1002` (*Susa the citadel* / *citadel of Susa*), `H1881` (*decree/law*), `H6599` (*edict/decree* at `1:20`), `H5631` (*eunuch*).
- **Swete Additions A & B:** Documented **exclusively in `exegetical_note`** at `1:1` (Add A: `17` segments, `299` words) and `3:13` (Add B: `7` segments, `245` words); zero contamination of canonical MT main tiers.

---

## 3. Itemized Surgical Edits (`32` Total)

### Chapter 1 (`ch_01.json` — `11` edits)
| Ref | Field | Change & Rationale |
|---|---|---|
| `1:1` | `ODV` | `took place ... ruled ... stretching from India to Cush` → `unfolded ... governed ... from India all the way to Cush` (breaks NIV echo). |
| `1:5` | `OLV`, `ODV` | `OLV`: `in the court of the garden of the king’s palace` → `in the courtyard of the king’s garden pavilion` (tightens triple `of the` chain; matches `בִּיתָן`). `ODV`: dropped ungrounded `enclosed`. |
| `1:6` | `OLV`, `ODV` | `OLV`: `hangings ... marble pillars ... on` → `draperies ... marble columns; and ... rested on` (elevates royal splendor; moves away from NIV/ESV `hangings`). `ODV`: `purple wool` → `purple` (removes ungrounded `wool`; `white linen` → `fine linen` for `בוּץ`). |
| `1:9` | `OLV` | `also gave a banquet for the women in` → `likewise held a banquet for the women within` (breaks NIV verbatim phrasing). |
| `1:10` | `ODV` | `was in high spirits from wine, he summoned` → `when wine had lifted King Ahasuerus’s spirits, he called in` (breaks NIV echo *“in high spirits from wine”*). |
| `1:11` | `ODV` | `so that he might show off ... to the people ... remarkably beautiful` → `to show off ... to the peoples ... strikingly beautiful` (restores plural `peoples`, crisp ODV cadence). |
| `1:12` | `OAV`, `OLV`, `note` | `OAV` & `note`: archaic KJV `wroth` → `angry`. `OLV`: `exceedingly angry, and his fury burned` → `fiercely angry, and his wrath blazed` (breaks ESV echo). |
| `1:15` | `ODV` | `refusing to obey` → `failing to obey` (closer to `לֹא־עָשְׂתָה`). |
| `1:16` | `ODV`, `note` | `ODV`: fixed comma splice (`wronged not only the king, but also all the officials`). `note`: `This translation follows the Qere.` → `The text here follows the Qere.` |
| `1:17` | `ODV` | `refused to go` → `would not go` (closer to `וְלֹא־בָאָה`). |
| `1:18` | `OLV`, `ODV` | `OLV`: `there will be contempt and wrath without end` → `contempt and wrath will abound`. `ODV`: `endless disrespect and anger` → `an abundance of disrespect and anger` (matches `כְּדַי` *sufficiency*; breaks NIV echo). |

### Chapter 2 (`ch_02.json` — `11` edits)
| Ref | Field | Change & Rationale |
|---|---|---|
| `2:2` | `ODV` | `“Let a search be made for beautiful young virgins for the king.` → `“Have someone search for beautiful young virgins to bring to the king.` (breaks exact 10-word NIV match). |
| `2:3` | `ODV` | Smoothed cadence and broke NIV echo (*“under the care of Hegai, the king’s eunuch in charge of the women”*) while retaining `commissioners`, `virgins`, and `Susa the citadel`. |
| `2:6` | `note` | Fixed capitalization typo and meta phrasing: `; The more literal renderings preserve... while the dynamic rendering clarifies...` → `; the more literal prose preserves... while the freer prose clarifies...`. |
| `2:7` | `OLV` | `had a lovely figure and was beautiful in appearance` → `was graceful in form and lovely to look upon` (echoes `1:11` `טוֹבַת מַרְאֶה`, elevates literary grace). |
| `2:8` | `ODV` | Eliminated `oversight`/`oversaw` echo (`who oversaw the women` → `who was in charge of the women`). |
| `2:10` | `ODV` | Dropped ungrounded intensifier `strictly`. |
| `2:13` | `ODV` | Removed invented specifics `clothing or jewelry` (Hebrew: `כֹּל אֲשֶׁר תֹּאמַר`, *whatever she asked*). |
| `2:15` | `ODV` | `charmed everyone who saw her` → `captured the favor of everyone who saw her` (vivid while preserving the `חֵן` *favor* Leitwort across `2:9, 15, 17`). |
| `2:17` | `OLV` | `placed the royal crown on her head and made her queen in place of Vashti` → `set the royal crown upon her head and made her queen in Vashti’s stead` (clean `OLV`/`ODV` separation; regal coronation cadence). |
| `2:18` | `ODV` | Fixed awkward `a tax relief` → `tax relief`, and tightened `distributed royal gifts with extravagant generosity` → `distributed gifts with royal extravagance`. |
| `2:21` | `OAV` | Replaced archaic KJV `grew-wroth` with `grew-angry`. |

### Chapter 3 (`ch_03.json` — `10` edits)
| Ref | Field | Change & Rationale |
|---|---|---|
| `3:2` | `ODV` | `All the royal officials at the king’s gate` → `All the king’s attendants at the royal gate` (distinguishes `עֲבָדִים` `H5650` from `שָׂרִים` `H8269`). |
| `3:3` | `ODV` | `The royal officials` → `The attendants`; dropped ungrounded `direct` before `order`. |
| `3:4` | `note` | `This translation follows the Qere.` → `The text here follows the Qere.` |
| `3:6` | `ODV` | Refreshed phrasing to avoid NIV echo (*“scorned the idea of killing”*) and removed repeated `entire` (`across the entire empire` → `throughout the kingdom`). |
| `3:8` | `OLV`, `ODV` | `OLV`: `it is not in the king’s interest to tolerate them` → `it brings the king no benefit to tolerate them` (breaks NIV/ESV echo). `ODV`: `It does the king no good to leave them alone.` (crisp, exact match for `לְהַנִּיחָם`). |
| `3:9` | `OLV` | `to be brought into` → `to be deposited in` (cleaner formal register). |
| `3:12` | `ODV` | `the leaders of every people` → `the officials of every people` (consistent `H8269` terminology). |
| `3:13` | `note` | `this translation follows MT strictly.` → `the text here follows MT strictly.` |
| `3:14` | `ODV` | Separated `ODV` from `OLV` with punchier contemporary prose (`Copies of the decree were ordered to be enacted as law... stand ready when that day arrived.`). |
| `3:15` | `OLV`, `ODV` | `OLV`: `was thrown into confusion` → `was plunged into dismay` (breaks ESV exact echo). `ODV`: `rode out ... left in stunned confusion` → `sped out ... reeled in bewilderment` (strictly faithful to `יָצְאוּ` and vividly contrasts the drunken citadel with the stunned city). |
