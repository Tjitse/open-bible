# Pass 2B Audit Report — 2 Chronicles (`2CH`) 25–28

> **Scope:** `translations/ot/2CH/ch_25.json` (`28` vv), `ch_26.json` (`23` vv), `ch_27.json` (`9` vv), `ch_28.json` (`27` vv) — `87` prose verses, `1,441` WLC tokens.
> **Governance:** `CHARTER.md` v2.0, `data/ot/2CH/brief_2CH.md`, `data/ot/glossary_historical.json`.
> **Status:** **PASS — `0` remaining issues (`18` surgical edits / `19` tier fields updated).** `auditor_model` intentionally left `""` across all 4 chapters for Pass 3.

---

## 1. Automated Gate Verification Summary

| Chapter | Vv | `export_bible.audit_ot_chapter` | `H3068` (`OAV`/`OLV`/`ODV`) | `H430` | `H136` | K/Q Cited | `is_poetry` | `\n` | `LORD` | `lepro*` | DSS Hits | `auditor_model` |
|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **`2CH 25`** | 28 | `([], [])` | `6 / 6 / 6` | 12 | 0 | `1/1` (`v17`) | `0/28` | 0 | 0 | 0 | 0 | `""` |
| **`2CH 26`** | 23 | `([], [])` | `10 / 10 / 10` | 6 | 0 | `4/4` (`vv 3, 7, 11, 21`) | `0/23` | 0 | 0 | 0 | 0 | `""` |
| **`2CH 27`** | 9 | `([], [])` | `4 / 4 / 4` | 1 | 0 | `0/0` | `0/9` | 0 | 0 | 0 | 0 | `""` |
| **`2CH 28`** | 27 | `([], [])` | `15 / 15 / 15` | 10 | 0 | `0/0` | `0/27` | 0 | 0 | 0 | `1` (`v27` only) | `""` |
| **Total** | **87** | **4/4 Clean** | **`35 / 35 / 35`** | **29** | **0** | **5/5** | **`0/87`** | **0** | **0** | **0** | **`1` (`28:27` only)** | **All `""`** |

- **Register Hygiene (`OLV` / `ODV`):** `0` `behold` in `OLV`; `0` `shall` in `OLV`/`ODV`; `0` contractions in `OLV`/`ODV`; `0` single `[...]` in `OLV`/`ODV`; `0` identical tier pairs (`OAV ≠ OLV ≠ ODV` on all `87/87` verses).
- **Typography & Note Hygiene:** `0` straight ASCII quotes (`'`/`"`); `100%` balanced curly double and single quotes across all chapters, tiers, and notes (multi-verse speeches verified balanced across `25:7–8`, `25:18–19`, and `28:9–11`); `0` stray `*`/`_`; `0` XML tags; `0` mixed-script tokens; `0` internal filenames or pipeline meta-language in public notes (`DJD XVI` retained as a standard scholarly publication citation at `28:27`, and `Westminster Leningrad Codex` spelled in full at `26:22`).

---

## 2. Pass 2A Locks Confirmed Intact

- **Divine Name & `H430`:** `H3068` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`): `6 / 10 / 4 / 15`. `H430` plural *gods* confirmed in `25:14 (2×), 15, 20` and `28:23 (2× OAV/OLV; 3× ODV), 25`. `H136 = 0`.
- **Hard Lock `tzaraat` (`26:19, 20, 21 [2×], 23`):** `skin disease` / `afflicted with a skin disease` across ALL tiers (`5/5` tokens per tier); `0` `leprosy`/`leper`/`lepers`/`leprous` across all tiers and notes.
- **Ketiv/Qere (`5/5`):** `25:17`, `26:3`, `26:7`, `26:11`, `26:21` (*separate house* in `OLV`) follow *Qere* with both *Ketiv* and *Qere* cited in `exegetical_note`.
- **Key Philological Locks:** `25:15; 28:11` (`אַף` = *anger*); `25:18` (*thistle* / *wild beast* [`OAV`/`OLV`] / *wild animal* [`ODV`], prose); `25:19` (masculine `2ms` noted); `25:26` (`βασιλέων` cited); `26:2` (*Eloth*); `26:10` (*fertile-lands* / *fertile fields*); `27:8` (Codex Vaticanus omission noted); `28:15` (*anointed them with oil* now aligned across `OLV` and `ODV`).
- **Qumran Bounds:** `4Q118` cited exclusively at `28:27` (`0` DSS references in `25:1–28:26`).

---

## 3. Itemized Surgical Edits (`18` Edits / `19` Tier Fields)

| Ref | Tier | Issue | Before → After (Summary) |
|---|---|---|---|
| `25:2` | `OLV` | Subtle ESV echo (`whole heart`) | `a whole heart` → `an undivided heart` |
| `25:3` | `OLV` | Honor MT `עָלָיו` (vs. Kings `בְּיָדוֹ`) | `firmly established in his hands, he killed his servants` → `firmly secured to him, he killed the servants` |
| `25:4` | `OLV` | Forbidden `shall` (`3×`) | `shall not ... nor shall ... shall die` → `will not ... nor will ... will die` |
| `25:9` | `OLV` | Forbidden `shall` | `what shall we do` → `what are we to do` |
| `25:15` | `OLV` | Awkward `to him ... to him` | `sent a prophet to him, who said to him` → `sent him a prophet, who said` |
| `25:18` | `OLV` | Repeated `sent word` & ESV fable echo | `sent word ... sent word ... saying ... passed by and trampled down` → `replied ... sent a message ... ‘Give ...’ Just then ... came through and trampled` |
| `25:18` | `ODV` | Repeated `message` in fable intro | `replied ... with this message: “A thistle in Lebanon once sent a message ... came along and trampled` → `sent this reply ... “A thistle growing in Lebanon once sent a message ... came past and crushed` |
| `25:25` | `ODV` | Identical `OLV == ODV` | `lived fifteen years after the death of` → `outlived ... by fifteen years` |
| `26:1` | `ODV` | Identical `OLV == ODV` | `took Uzziah, who was sixteen years old, and made him king in place of` → `took sixteen-year-old Uzziah and made him king to succeed` |
| `26:19` | `OLV` | Register polish (`Now he had`, `right in front of`) | `Now he had a censer ... right in front of the priests` → `He held a censer ... right before the priests` |
| `26:20` | `OLV` | Forbidden `behold` | `looked at him, behold, he was afflicted` → `turned to look at him, there he was, afflicted` |
| `27:7` | `OLV` | Forbidden `behold` | `and his ways, behold, they are written` → `and his ways—indeed, they are written` |
| `28:9` | `OLV` | Forbidden `behold` in Oded’s speech | `“Behold, because Yahweh ... but you have slaughtered` → `“See, because Yahweh ... yet you have slaughtered` |
| `28:10` | `OLV` | Redundant `sins of guilt` / ESV echo | `sins of guilt of your own` → `guilt of your own` |
| `28:13` | `OLV` | Forbidden `shall` | `“You shall not bring` → `“You will not bring` |
| `28:15` | `OLV` | Align `סוּךְ` (`H5480`) lock with `ODV` & note | `and anointed them;` → `and anointed them with oil;` |
| `28:23` | `OLV` | ESV echo (`became the ruin of him`) & archaic `that they may` | `and said ... that they may help me.” But they became the ruin of him and of all Israel.` → `saying ... so that they might help me.” Yet they brought downfall upon him and upon all Israel.` |
| `28:24` | `OLV` | Hebraic V-O word order & redundant `shut up` | `cut in pieces the vessels of the house of God, and he shut up` → `cut the vessels of the house of God to pieces, and he shut` |
| `28:26` | `OLV` | Forbidden `behold` | `from first to last, behold, they are written` → `from first to last—indeed, they are written` |

*No files outside `translations/ot/2CH/ch_25..28.json` and this report were modified.*
