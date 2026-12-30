# Pass 2A Fidelity & Lexical Audit Report — 2 Samuel (`2SA`) Chapters 4–7

- **Scope:** `translations/ot/2SA/ch_04.json` – `ch_07.json` (89 verses, 1,426 WLC/OSHB tokens)
- **Source Witness:** `data/ot/2SA/ch_04.json` – `ch_07.json` (MT/WLC + Swete LXX [B]), `data/ot/2SA/brief_2SA.md`, `data/ot/glossary_historical.json`, `CHARTER.md` v2.0
- **Auditor Stamp:** `auditor_model` intentionally left `""` across all 4 chapters (Pass 3 stamps).
- **Automated Verification (`export_bible.audit_ot_chapter`):** `(0, 0)` on all 4 chapters (`4 ([], [])`, `5 ([], [])`, `6 ([], [])`, `7 ([], [])`).

---

## 1. Quantitative Ground-Truth Verification

| Ch | Vv | Tokens | `H3068` | `H3069` | `H136` | `H430` | `H1004` | K/Q (vv/pairs) | LXX | `auditor_model` | Audit |
|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|
| 4 | 12 | 237 | 2 (vv. 8, 9) | 0 | 0 | 0 | 4 | 0 / 0 | 12/12 | `""` | `([], [])` |
| 5 | 25 | 351 | 10 (vv. 2, 3, 10, 12, 19 [2×], 20, 23, 24, 25) | 0 | 0 | 1 (v. 10) | 3 | 3 / 5 (`5:2` [3×], `5:8`, `5:24`) | 25/25 | `""` | `([], [])` |
| 6 | 23 | 377 | 21 (vv. 2, 5, 7, 8, 9 [2×], 10, 11 [2×], 12, 13, 14, 15, 16 [2×], 17 [2×], 18, 21 [3×]) | 0 | 0 | 8 | 12 | 0 / 0 | 23/23 | `""` | `([], [])` |
| 7 | 29 | 461 | 12 (vv. 1, 3, 4, 5, 8, 11 [2×], 18, 24, 25, 26, 27) | **7** (vv. 18, 19 [2×], 20, 22, 28, 29) | **7** | 9 | **15** | 0 / 0 | 29/29 | `""` | `([], [])` |
| **Total** | **89** | **1,426** | **45** | **7** | **7** | **18** | **34** | **3 / 5** | **89/89** | **`""`** | **0 err / 0 warn** |

### Divine Name & `H3069` Lock Check
- Zero all-caps `LORD` across all 3 tiers and all `exegetical_note` fields in chapters 4–7.
- All **45** `H3068` occurrences render `YHWH` (`OAV`) and `Yahweh` (`OLV`/`ODV`).
- All **7** `H3069` compound `אֲדֹנָי יְהוִה` (`H136 + H3069`) occurrences in `2SA 7` (`7:18, 19 [2×], 20, 22, 28, 29`) render:
  - `OAV`: `Lord YHWH` (`7×`)
  - `OLV`: `Lord Yahweh` (`7×`)
  - `ODV`: `Sovereign Yahweh` (`7×`)
  - *Governance note:* `brief_2SA.md` (§1, §5B) and `glossary_historical.json` (`H136`) explicitly lock `Sovereign Yahweh` for `ODV` (aligned with `CHARTER.md` §5.1). Retained `Sovereign Yahweh` in `ODV` accordingly.

---

## 2. Masoretic *Ketiv/Qere* Check (`3` vv / `5` pairs)

| Ref | Ketiv | Qere | Main Tiers Follow Qere? | Both Documented in `exegetical_note`? |
|---|---|---|---|---|
| `5:2` (#1) | `הייתה` | `הָיִיתָ` | Yes (`you were`) | Yes |
| `5:2` (#2) | `מוציא` | `הַמּוֹצִיא` | Yes (`the one leading-out`) | Yes |
| `5:2` (#3) | `והמבי` | `וְהַמֵּבִיא` | Yes (`bringing-in`) | Yes |
| `5:8` | `שנאו` | `שְׂנֻאֵי` | Yes (`hated by / despised by`) | Yes |
| `5:24` | `בשמעך` | `כְּשָׁמְעֲךָ` | Yes (`as soon as you hear`) | Yes |

---

## 3. DSS Extant Bounds & Public Note Hygiene Check
- **`4Q52` / `4QSamᵇ`:** **0 occurrences** across `ch_04..07.json`.
- **`4Q51` / `4QSamᵃ`:** Strictly bounded per `brief_2SA.md` §6 (`ch 4`: `4:1–4, 9–12`; `ch 5`: `5:1–3, 16–19`; `ch 6`: `6:2–18`; `ch 7`: fragmentary remnants only — no unverified verse-specific wordings cited).
- **Formatting & Hygiene:** Zero ASCII quotes, 100% balanced curly quotes across all 3 tiers per chapter, zero single `[...]` in `OLV`/`ODV`, zero stray markdown italics in `exegetical_note`, zero leaked filenames (`brief_*.md`, `CHARTER.md`, `*.xml`), zero raw JSON/XML keys (`has_lxx_text`, `x-suspended`, `JSON`, `offset`), and cleaned raw XML attribute strings (`note n=‘n’`/`‘p’`/`‘c’`), `BHS`, and `Swete source file` references.

---

## 4. Itemized Surgical Edits Applied (`16` replacements across `13` verse entries)

### Chapter 4 (`ch_04.json` — 4 edits, 5 field changes)
1. **`4:2` (`literary`):** `captains of raiding bands` → `commanders of raiding bands` (glossary `H8269` `שַׂר` lock).
2. **`4:2` (`dynamic`):** `two captains of raiding bands` → `two commanders of raiding bands` (glossary `H8269` `שַׂר` lock).
3. **`4:5` (`exegetical_note`):** `dysphemic substitution` → `dysphemistic substitution` (terminology typo fix).
4. **`4:8` (`dynamic`):** `against Saul and his descendants.”` → `against Saul and his offspring.”` (glossary `H2233` `זֶרַע` lock).
5. **`4:12` (`dynamic`):** `buried it honorably in Abner’s tomb` → `buried it in Abner’s tomb` (removes unattested modifier `honorably`; MT `וַיִּקְבְּרוּ בְקֶבֶר־אַבְנֵר`).

### Chapter 5 (`ch_05.json` — 2 edits, 2 field changes)
6. **`5:13` (`exegetical_note`):** Removed raw XML attribute tags `(note n=‘n’ and note n=‘p’)` and `differing from BHS`; replaced with clean public-facing prose citing Codex Leningradensis.
7. **`5:24` (`literary`):** `to strike down the army of the Philistines.”` → `to strike down the camp of the Philistines.”` (glossary `H4264` `מַחֲנֶה` lock across all 3 tiers).

### Chapter 6 (`ch_06.json` — 1 edit, 1 field change)
8. **`6:20` (`dynamic`):** `came out to meet him and said sarcastically,` → `came out to meet him and said,` (removes unattested interpretive adverb; MT `וַתֹּאמֶר`).

### Chapter 7 (`ch_07.json` — 6 edits, 8 field changes)
9. **`7:11` (`dynamic`):** `that Yahweh himself will build a house—a lasting dynasty—for you.` → `that Yahweh himself will make a house—a lasting dynasty—for you.` (preserves `H6213` `יַעֲשֶׂה` `make` vs. `H1129` `בָּנָה` `build` in vv. 5, 13, 27).
10. **`7:14` (`dynamic`):** `I will correct him through human discipline and the painful blows of mortal instruments,` → `I will correct him with a human rod and with blows inflicted by mortals,` (restores locked `H7626` `שֵׁבֶט` `rod` and concrete Hebrew imagery).
11. **`7:16` (`literary`):** `Your house and your royal dominion shall endure steadfastly before you forever; your throne shall stand firm for all time.’”` → `Your house and your kingdom shall endure steadfastly before you forever; your throne shall stand firm forever.’”` (unifies Davidic Covenant triad `house`, `kingdom` `H4467`, `throne` `H3678` and doubled `forever` `H5769` with `7:12–13`).
12. **`7:16` (`dynamic`):** `Your house and your royal reign will endure securely before you forever; your throne will stand unshaken for all eternity.’”` → `Your house and your kingdom will endure securely before you forever; your throne will stand unshaken forever.’”` (unifies Davidic Covenant triad and doubled `forever` with `7:12–13`).
13. **`7:23` (`literary`):** `and to perform great and awesome deeds for your land before your people, whom you redeemed for yourself from Egypt, from nations and their gods?` → `and to perform for you great and awesome deeds for your land, before your people whom you redeemed for yourself from Egypt, from nations and their gods?` (restores dropped MT modifier `לָכֶם` ‘for you’).
14. **`7:23` (`dynamic`):** `and performing great and awesome wonders for your land before your people, whom you rescued from Egypt, out from among foreign nations and their gods?` → `and performing great and awesome wonders for you and your land, before your people whom you redeemed for yourself from Egypt—from foreign nations and their gods?` (restores dropped `לָכֶם` ‘for you’, restores `לְּךָ` ‘for yourself’, and aligns `H6299` `פָּדִיתָ` ‘redeemed’).
15. **`7:24` (`exegetical_note`):** Removed raw XML attribute `note n=‘c’` and `BHS`; replaced with `with a minor accent note in Codex Leningradensis.`
16. **`7:25` (`exegetical_note`):** Replaced `in the Swete source file` with `in some digitized printings of Swete`.

---

## 5. Pass 2A Verification Summary
- All 4 chapters pass `export_bible.audit_ot_chapter` with `([], [])`.
- All 15/15 `H1004` (`בַּיִת`) occurrences in `2SA 7` render `house` literally across all 3 tiers (45/45).
- All Davidic Covenant locked terms (`house`, `seed`/`offspring`, `throne`, `kingdom`, `chesed` [`steadfast love`/`unfailing love`], `forever`) verified consistent across `ch_07`.
- `auditor_model` remains `""` on all 4 chapters, ready for Pass 2B / Pass 3.
