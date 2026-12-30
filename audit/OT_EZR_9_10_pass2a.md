# Pass 2A Exegetical Fidelity & Apparatus Audit — Ezra (`EZR`) Chapters 9–10

**Scope:** `EZR 9:1–15` (`15` vv, `286` tok) and `EZR 10:1–44` (`44` vv, `465` tok) — **`59` prose verses, `751` WLC tokens** (final batch of `Ezra`).  
**Files Audited & Surgically Updated:**
- `json/ot/EZR/ch_09.json` (`auditor_model` left `""`)
- `json/ot/EZR/ch_10.json` (`auditor_model` left `""`)

**Verdict:** **PASS (Pass 2A Clean)** — `export_bible.audit_ot_chapter` returned `([], [])` on both chapters; all philological, textual-critical, Divine Name, K/Q, short-verse, Swete LXX, and public-note hygiene gates verified `0` defects after surgical edits.

---

## 1. Quantitative & Lock Verification Summary

| Gate | Expected | Verified Result | Status |
|---|---|---|---|
| Verses / WLC Tokens | `59` vv / `751` tok (`9: 15/286`, `10: 44/465`) | `59` vv / `751` tok (`9: 15/286`, `10: 44/465`) | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `9=3, 10=1` (`4` total; `0` `LORD`) | `9=3` (`vv. 5, 8, 15`), `10=1` (`v. 11`); `0` `LORD` | PASS |
| `H430` (`אֱלֹהִים`) | `9=11, 10=8` (`19` total) | `9=11`, `10=8` (`19` total) | PASS |
| `H426` / `H136` / `H3069` / `H3050` | `0` each | `0` each | PASS |
| Prose & Lineation | `59/59` `is_poetry: false`, `0` `\n` | `59/59` `is_poetry: false`, `0` `\n` (incl. `9:6–15`) | PASS |
| Swete `LXX-B` (`Ezr` = `2 Esdras 9–10`) | `59/59` aligned, verbatim Greek | `59/59` aligned; `2` `1 Esdras` citation errors fixed (`10:6, 40`) | PASS |
| Masoretic *Ketiv/Qere* | `7` vv / `7` pairs (`10:2, 12, 29, 35, 37, 43, 44`) | `7/7` primary tiers follow *Qere*; notes cite both | PASS |
| Short Verses (`<= 4` tok) | `10` vv (`10:20, 32, 35–42`) in `[0.85, 4.20]` | `10/10` vv (`30/30` tier values) strictly in `[1.00, 2.25]` | PASS |
| Qumran / DSS Citations | `0` (`4Q117` excludes ch. 9–10) | `0` mentions | PASS |
| Public Note Hygiene | `0` meta-language, ASCII quotes, stray markdown | `0` hits after surgical cleanup | PASS |
| `OLV`/`ODV` Single Brackets & Curly Quotes | `0` `[...]` in `OLV`/`ODV`; balanced curly quotes | `0` brackets; chapter-wide `“ ”` balanced across all tiers | PASS |
| `auditor_model` | `""` (leave for Pass 3) | `""` on both `ch_09.json` and `ch_10.json` | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` on ch. 9 & 10 | `EZR 9: ([], [])`, `EZR 10: ([], [])` | PASS |

---

## 2. Token-by-Token Hebrew Fidelity, Traps & Register Audit

- **Ezra’s Penitential Prayer (`9:6–15`):** Verified clause-by-clause in `OAV`, `OLV`, and `ODV`. Preserves `9:8` concrete metaphors **`יָתֵד`** (*tent-peg* / *secure tent peg* / *firm foothold*) and **`לְהָאִיר עֵינֵינוּ`** (*brighten our eyes*), `9:9` `חֶסֶד` (*steadfast love* / *unfailing love*, matching `glossary_historical.json`), `9:11` `נִדָּה` (*impurity*), `9:13` `רַע` (*evil*), and `9:15` `צַדִּיק` (*righteous*). Remains strictly prose (`is_poetry: false`, `0` `\n`).
- **Morphological & Lexical Traps (`10:1–17`):**
  - **`10:4` (`עִמָּךְ`, false `Sp2fs`):** Correctly rendered masculine direct address (*with you*, Shecaniah → Ezra) across all three tiers and explained cleanly in `exegetical_note`.
  - **`10:8` (`יָחֳרַם`):** Correctly rendered *put-under-the-ban [forfeited]* / *forfeited* / *confiscated* (NOT *destroyed*).
  - **`10:14` (`אַף` `H639`, noun *anger*):** Correctly rendered *the fierce anger of our God* (NOT particle *also*) across all three tiers.
  - **`10:15` (`אַךְ` `H389`, genuine `HTa`):** Correctly rendered *Only* with scholarly debate (*opposed* vs. *stood over*) and Swete LXX `μετ᾽ ἐμοῦ` Vorlage noted.
- **Complete *Ketiv/Qere* Registry (`7/7` in `ch_10.json`):**
  1. `10:2`: `עולם` (*forever*) / **`עֵילָם`** (*Elam*) — all tiers read *Elam*.
  2. `10:12`: `כדבריך` (*your words*) / **`כִּדְבָרְךָ`** (sg. *your word*) — all tiers follow singular.
  3. `10:29`: `ירמות` / **`וְרָמוֹת`** (*and Ramoth*) — all tiers follow *Qere*.
  4. `10:35`: `כלהי` / **`כְּלוּהוּ`** (*Cheluhu*) — all tiers follow *Qere*.
  5. `10:37`: `ויעשו` / **`וְיַעֲשָׂי`** (*and Jaasai*) — all tiers follow *Qere*; Swete LXX `καὶ ἐποίησαν` documented.
  6. `10:43`: `ידו` / **`יַדַּי`** (*Jaddai*) — all tiers follow *Qere*.
  7. `10:44`: `נשאי` / **`נָשְׂאוּ`** (*had taken / married*, WLC `n="K"`/`n="k"`) — all tiers follow *Qere*.
- **Register of Offenders (`10:18–43`):** Verified every single personal name and subtotal against MT/Qere: Priests `17` (`4 + 2 + 5 + 6`), Levites/singers/gatekeepers `10` (`6 + 1 + 3`), Laymen `86` (`7 + 6 + 6 + 4 + 6 + 8 + 8 + 7 + 27 + 7`) = **`113` men total**.

---

## 3. Itemized Surgical Edits Applied

### `translations/ot/EZR/ch_09.json` (`8` note edits; `0` main-text changes needed)
1. **`9:1`:** `286 WLC tokens` → `286 Hebrew words`.
2. **`9:2`:** Clarified Swete LXX omissions to `omits וְהַסְּגָנִים, הָיְתָה, and רִאשׁוֹנָה` (matching `LXX-B` verbatim).
3. **`9:5`:** Removed internal tier-tag meta-language (`rendered strictly as ‘YHWH’ in OAV and ‘Yahweh’ in OLV and ODV` → `rendered directly with the covenant name (YHWH / Yahweh) rather than substituted with ‘LORD’`).
4. **`9:8`:** Removed internal tier-tag meta-language (same replacement as `9:5`).
5. **`9:9`:** Removed meta-language `locked חֶסֶד` → `חֶסֶד`.
6. **`9:11`:** Removed meta-language `locked נִדָּה` → `נִדָּה`.
7. **`9:13`:** Removed meta-language `Honors locked רַע (H7451, ‘evil’)` → `Renders רַע (H7451) as ‘evil’`.
8. **`9:15`:** Removed internal tier-tag meta-language (`YHWH`/`Yahweh` phrasing) and `locked צַדִּיק` → `צַדִּיק`.

### `translations/ot/EZR/ch_10.json` (`16` edit specs / `22` note replacements; `0` main-text changes needed)
1. **`10:1`:** `465 WLC tokens` → `465 Hebrew words`; `locked ‘assembly,’` → `‘assembly,’`.
2. **`10:2` (Factual Count Fix + Hygiene):** Corrected Hiphil `יָשַׁב` (`H3427`) count from `8× in ch. 10 and Neh 13:23, 27` to **`5× in ch. 10 [vv. 2, 10, 14, 17, 18] and twice in Neh 13:23, 27`** (verified directly against `data/ot/EZR/ch_10.json` and `data/ot/NEH/ch_13.json`); removed `all three primary tiers follow Qere` → `the translation follows the Qere`.
3. **`10:3`:** Removed `locked` (`כָּרַת`, `מִצְוָה`, `תּוֹרָה`).
4. **`10:4`:** `all three tiers` → `this translation`.
5. **`10:5`:** Removed `locked` (`שָׂרֵי`).
6. **`10:6` (Swete `1 Esdras` Verbatim Fix + Hygiene):** Corrected `Greek 1 Esdras 9:2 (ηὐλίσθη ἐκεῖ ‘he spent the night there’)` → **`Swete’s 1 Esdras 9:2 (αὐλισθεὶς ἐκεῖ ‘having spent the night there’)`** (verified directly in Swete `1Es.9:2`: `καὶ αὐλισθεὶς ἐκεῖ`); `primary tiers follow MT` → `the translation follows MT`.
7. **`10:8`:** Removed `locked` (`בָּדַל`).
8. **`10:11`:** Removed internal tier-tag meta-language (`YHWH`/`Yahweh` phrasing) and `locked` (`בָּדַל`).
9. **`10:12`:** Removed `all three primary tiers follow Qere` → `the translation follows the Qere`; removed `Honors locked` (`קָהָל`).
10. **`10:14`:** Removed `locked` (`שֹׁפֵט`).
11. **`10:16`:** Replaced `OAV`/`OLV`/`ODV` meta-tags with `the analytical rendering` / `the literary and dynamic renderings`.
12. **`10:29, 35, 37, 43, 44`:** Replaced `all three primary tiers follow Qere` → `the translation follows the Qere`.
13. **`10:38`:** Replaced `primary tiers follow MT` → `the translation follows MT`.
14. **`10:40` (Swete `1 Esdras` Verbatim Fix):** Corrected `‘of the sons of Zaccai’ in Greek 1 Esdras 9:34` → **`‘of the sons of Ezora’ (ἐκ τῶν υἱῶν Ἐζωρά) in Swete’s 1 Esdras 9:34`** (verified directly in Swete `1Es.9:34`).
