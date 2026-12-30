# Pass 2A Audit Report — 2 Chronicles (`2CH`) Chapters 25–28

- **Scope:** `2CH 25–28` (`87` prose verses, `1,441` WLC tokens: `25=28 vv / 493 tok`, `26=23 vv / 369 tok`, `27=9 vv / 129 tok`, `28=27 vv / 450 tok`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/2CH/brief_2CH.md`, `data/ot/glossary_historical.json`
- **Translator Model:** `Gemini Neon (XHigh)` | **`auditor_model`:** `""` (intentionally left unstamped for Pass 3)
- **Files Audited & Surgically Updated:**
  - `translations/ot/2CH/ch_25.json` (`5` edits / `5` replacements)
  - `translations/ot/2CH/ch_26.json` (`5` edit ops / `8` replacements)
  - `translations/ot/2CH/ch_27.json` (`1` edit / `1` replacement)
  - `translations/ot/2CH/ch_28.json` (`3` edits / `3` replacements)

---

## 1. Automated Verification & Hard-Lock Results

| Check | `ch 25` | `ch 26` | `ch 27` | `ch 28` | Status |
|---|---|---|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | `([], [])` | **PASS** |
| Verses / WLC Tokens | `28 / 493` | `23 / 369` | `9 / 129` | `27 / 450` | **PASS** (`87 / 1,441`) |
| `H3068` (`YHWH` / `Yahweh`) | `6` (`0` mismatch) | `10` (`0` mismatch) | `4` (`0` mismatch) | `15` (`0` mismatch) | **PASS** (`35` total) |
| `H430` (*God* / *gods*) | `12` | `6` | `1` | `10` | **PASS** (`29` total) |
| `H136` / `LORD` in main text | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0` | **PASS** |
| `is_poetry: true` / `\n` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0` | **PASS** (`87/87` prose) |
| `tzaraat` (`lepr*` English hits) | `0` | `0` | `0` | `0` | **PASS (HARD LOCK)** |
| `Qumran/DSS/4Q*` hits | `0` | `0` | `0` | `1` (`28:27` only) | **PASS (`4Q118` bound)** |
| ASCII quotes / Single `[...]` (`OLV`/`ODV`) | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0` | **PASS** |
| Balanced curly quotes (multi-v. quotes verified) | `25:7–8, 18–19` | balanced | balanced | `28:9–11` | **PASS** |
| Stray markdown italics / underscores | `0` | `0` | `0` | `0` | **PASS** |
| Mixed Hebrew/Greek script glitches | `0` (fixed `25:26`) | `0` | `0` | `0` | **PASS** |
| Internal meta-language (`WLC tokens`, `primary tiers`, etc.) | `0` | `0` | `0` | `0` | **PASS** |
| `auditor_model` left blank for Pass 3 | `""` | `""` | `""` | `""` | **PASS** |

---

## 2. Mandatory Philological & Apparatus Lock Verification

1. **`tzaraat` Hard Lock (`H6883` / `H6879`, `4` vv / `5` occurrences):**
   - `26:19` (`H6883` `וְהַצָּרַעַת` + `זָרְחָה`): `skin-disease broke-out` (`OAV`) / `skin disease broke out` (`OLV`/`ODV`).
   - `26:20` (`H6879` `מְצֹרָע`): `afflicted-with-skin-disease` (`OAV`) / `afflicted with a skin disease` (`OLV`/`ODV`).
   - `26:21` (`2×`, `H6879` `מְצֹרָע`): both rendered `afflicted-with-skin-disease` / `afflicted with a skin disease`.
   - `26:23` (`H6879` `מְצוֹרָע`): `afflicted-with-skin-disease` / `afflicted with a skin disease`.
   - **Zero** instances of `leprosy`, `leper`, `lepers`, or `leprous` across all tiers, pericopes, and notes in `2CH 25–28`.
2. **Masoretic *Ketiv/Qere* (`5` vv / `5` pairs — translation follows *Qere*, notes cite BOTH):**
   - `25:17`: `לך` / `לְכָה` — verified.
   - `26:3`: `יכיליה` / `יְכָלְיָה` — verified.
   - `26:7`: `הערביים` / `הָעַרְבִים` — verified.
   - `26:11`: `יעואל` / `יְעִיאֵל` — verified.
   - `26:21`: `החפשות` / `הַחָפְשִׁית` (*separate house* / *house of separation*, Swete `ἐν οἴκῳ ἁφφουσιὼν`) — verified.
3. **Morph Traps, Lexical Locks & `LXX-B`:**
   - `25:15` & `28:11`: `אַף` (`H639`, false `HTa` tag) accurately rendered as noun *anger* across all three tiers.
   - `25:19`: `עִמָּךְ` (false `Sp2fs` tag) accurately treated as pausal `2ms` (Jehoash to Amaziah) and noted cleanly without raw morph tags.
   - `25:18`: Prose political fable (`is_poetry: false`, `0` `\n`); `H2336` *thistle*, `H2416` *wild beast*.
   - `26:2`: `H359` properly rendered *Eloth*.
   - `26:8`: WLC `exegesis` note on `לְב֣וֹא` cleaned into accurate public prose.
   - `26:22`: WLC `n="1"` note cleanly documents defective `וְהָאֲחֲרֹנִים`.
   - `27:8`: Genuinely blank in Codex Vaticanus (`LXX-B`); accurately documented as a skipped duplicate of `27:1` (not a pipeline error).
   - **Swete Greek Citations:** All quoted Greek readings verified against `sources/LXX-Swete-1930/` CSVs.
4. **Qumran / DSS Strict Bound (`4Q118` / `4QChr`, *DJD XVI*):**
   - Cited **exclusively at `28:27`** (`2 Chr 28:27–29:3`), the first extant verse in column ii of `4Q118`. Zero DSS citations in `25:1–28:26`.

---

## 3. Itemized Surgical Edits Applied

### Chapter 25 (`ch_25.json`)
| Verse | Field | Change | Rationale |
|---:|---|---|---|
| `25:1` | `exegetical_note` | `(493 WLC tokens)` → `(493 Hebrew words)` | Public-note hygiene (remove internal token terminology). |
| `25:17` | `exegetical_note` | `primary tiers follow Qere` → `the translation follows the Qere` | Public-note hygiene (remove internal tier terminology). |
| `25:19` | `exegetical_note` | `‘your heavy/arrogant heart’` → `‘the heavy/arrogant heart’` | Precision to Swete `ἡ καρδία ἡ βαρεῖα` (no `σου`). |
| `25:23` | `exegetical_note` | `(2) the western gate is written` → `(2) the northwest gate is written` | Internal consistency with *northern wall* (same note) and *northwest corner* (`26:9`). |
| `25:26` | `exegetical_note` | `(בασιλέων)` → `(βασιλέων)` | Fixed mixed-script typo (Hebrew `ב` U+05D1 replaced with Greek `β` U+03B2). |

### Chapter 26 (`ch_26.json`)
| Verse | Field | Change | Rationale |
|---:|---|---|---|
| `26:1` | `exegetical_note` | `(369 WLC tokens)` → `(369 Hebrew words)`; `5 skin-disease tokens` → `5 skin-disease occurrences` | Public-note hygiene. |
| `26:3` | `exegetical_note` | `primary tiers follow Qere` → `the translation follows the Qere` | Public-note hygiene. |
| `26:7` | `exegetical_note` | `primary tiers follow Qere` → `the translation follows the Qere` | Public-note hygiene. |
| `26:8` | `exegetical_note` | `where the Westminster Leningrad Codex preserves לְבוֹא divided as a single lexical unit` → `where the Leningrad Codex writes לְבוֹא as a distinct word following עַד־` | Clearer, faithful public prose for the WLC `exegesis` note on `לְב֣וֹא`. |
| `26:10` | `dynamic` | `and in the fertile valleys,` → `and in the fertile fields,` | Lexical fidelity to `בַּכַּרְמֶל` (`H3760`, *garden-land/orchards/fertile fields*, not specifically *valleys*). |
| `26:11` | `exegetical_note` | `primary tiers follow Qere` → `the translation follows the Qere` | Public-note hygiene. |
| `26:21` | `exegetical_note` | `primary tiers follow Qere` → `the translation follows the Qere` | Public-note hygiene. |

### Chapter 27 (`ch_27.json`)
| Verse | Field | Change | Rationale |
|---:|---|---|---|
| `27:1` | `exegetical_note` | `(129 WLC tokens)` → `(129 Hebrew words)` | Public-note hygiene. |

### Chapter 28 (`ch_28.json`)
| Verse | Field | Change | Rationale |
|---:|---|---|---|
| `28:1` | `exegetical_note` | `(450 WLC tokens)` → `(450 Hebrew words)` | Public-note hygiene. |
| `28:15` | `dynamic` | `and soothed their wounds with oil.` → `and anointed them with oil.` | Fidelity to `וַיְסֻכוּם` (`H5480`, *anoint/refresh with oil*; avoids unsupported *wounds*). |
| `28:15` | `exegetical_note` | `refers to the four named Ephraimite chiefs in v. 12.` → `is commonly identified with the four named Ephraimite chiefs in v. 12.` | Measured exegetical nuance. |

---

## 4. Pass 2A Verdict

**PASS — Ready for Pass 2B / Pass 3.** All `87` prose verses (`1,441` tokens) across `2CH 25–28` pass Hebrew fidelity, Divine Name, `tzaraat` hard lock, *Ketiv/Qere*, morphological trap, Swete `LXX-B`, `4Q118` DSS bound, and public-note hygiene checks with `([], [])` on `export_bible.audit_ot_chapter`.
