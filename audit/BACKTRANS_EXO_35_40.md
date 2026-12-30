# Wave E3 Pass 3 — Two-Stage Blind Back-Translation Audit Report: Exodus 35–40 (`EXO 35–40`)

- **Scope:** Exodus 35–40 (6 chapters, **214 verses**, **642 tier renderings** — **FINAL EXODUS AUDIT**, closing `EXO 1–40`: 1,213 verses, 397× `H3068`)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/EXO/brief_28_40.md`, `data/ot/glossary_pentateuch.json` (146 locked entries)
- **Companion Audits:** `exports/audit/OT_EXO_35_40_fidelity_audit.md` (Pass 2A: **7** `exegetical_note` edits preserved verbatim) & `exports/audit/OT_EXO_35_40_literary_audit.md` (Pass 2B: **48** literary/clean-room edits preserved)
- **Protocol:** Strict Two-Stage Blind Back-Translation — **Stage 1** inspected ONLY `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 214 verses with zero exposure to Hebrew WLC, OSHB, `analytical` (`OAV`), or `exegetical_note`. **Stage 2** unblinded against `data/ot/EXO/ch_35..40.json`, `OAV`, `exegetical_note`, parallel Exodus `25:29, 25:37, 28:7, 28:17–20, 28:34, 30:4, 31:2, 31:6`, `brief_28_40.md`, `glossary_pentateuch.json`, `CHARTER.md`, and Pass 2A/2B reports.
- **Auditor Model Field (Set Post-Gate):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_35.json`–`ch_40.json`
- **Final Gate Status:** **`0 errors, 0 warnings`** across all 6 chapters (`export_bible.audit_ot_chapter`)

---

## 1. Edit Count & Hard-Gate Summary

| Chapter | Verses | `OAV` Edits | `OLV` Edits | `ODV` Edits | Note Edits | Total Edits | `H3068` (Src / OAV / OLV / ODV) | `auditor_model` | Gate Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **`EXO 35`** | 35 | 0 | 0 | 1 | 0 | **1** | `12 / 12 / 12 / 12` | Set (5-Pass Committee) | **0 err / 0 warn** |
| **`EXO 36`** | 38 | 0 | 0 | 0 | 0 | **0** | `4 / 4 / 4 / 4` | Set (5-Pass Committee) | **0 err / 0 warn** |
| **`EXO 37`** | 29 | 1 | 1 | 0 | 0 | **2** | `0 / 0 / 0 / 0` | Set (5-Pass Committee) | **0 err / 0 warn** |
| **`EXO 38`** | 31 | 0 | 0 | 1 | 0 | **1** | `1 / 1 / 1 / 1` | Set (5-Pass Committee) | **0 err / 0 warn** |
| **`EXO 39`** | 43 | 0 | 0 | 0 | 0 | **0** | `11 / 11 / 11 / 11` | Set (5-Pass Committee) | **0 err / 0 warn** |
| **`EXO 40`** | 38 | 0 | 0 | 2 | 0 | **2** | `14 / 14 / 14 / 14` | Set (5-Pass Committee) | **0 err / 0 warn** |
| **TOTAL** | **214** | **1** | **1** | **4** | **0** | **6** | **`42 / 42 / 42 / 42`** | **6 / 6 populated** | **0 err / 0 warn** |

### Hard Locks Verified Post-Edit
- **Divine Names (`CHARTER.md` §5.1):** Exact 1:1 parity across all **`42× H3068`** (`12/4/0/1/11/14`; `OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`); **`0`** `LORD`, **`0`** `Jehovah`, **`0`** cross-tier leaks. `EXO 40:38` closes Exodus at the canonical **397th `H3068`**.
- **Ketiv / Qere Notes (`37:8, 39:4, 39:33`):** **3 / 3** verified intact (`Ketiv` and `Qere` explicitly present).
- **12 Gemstones (`39:10–13` vs. `28:17–20`):** **12 / 12** identical in exact sequence across all three tiers (`carnelian`, `chrysolite`, `emerald`, `turquoise`, `lapis lazuli`, `quartz`, `jacinth`, `agate`, `amethyst`, `beryl`, `onyx`, `jasper`).
- **Pass 2A Apparatus Fixes (`35:12, 35:18, 38:1, 38:21, 38:24, 39:1, 39:25`):** **7 / 7** verified preserved verbatim.
- **Hard Term Lock (`39:23`):** `corselet` verified intact in both `OAV` (`woven-corselet`) and `OLV` (`woven corselet`), locked to `28:32`.
- **Poetry & Formatting Gates:** **`0`** `is_poetry: true`; **`0`** single square brackets `[...]` in `OLV`/`ODV`; **`0`** ASCII quotes (`'`/`"`); **100% balanced** curly double (`“ ”`) quotes per chapter (and all single curly quotes verified as possessive apostrophes, e.g., `goats’ hair`, `Moses’s`, `Aaron’s`, `Yahweh’s`); **`0`** stray markdown `*`/`_`; **`0`** `\bshall\b` in `ODV`; **`0`** contractions in `ODV`; **`0`** doubled adjacent words; **`0`** archaisms or deprecated terms in `OLV`/`ODV`.

---

## 2. Stage 1 Blind Probes & Stage 2 Source-Verified Dispositions

Every pericope (Sabbath & contributions `35`, construction `36–38`, metal tally `38:21–31`, priestly garments & inspection `39`, erection & Cloud Climax `40:34–38`) was read blind in English (`OLV`/`ODV`) before unblinding.

### Key Blind Catches Fixed (6 Surgical Edits)

| # | File | Verse | Tier | Stage 1 Blind Finding | Stage 2 Source Verification | Before | After |
| :-: | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | `ch_35.json` | **`35:22`** | `ODV` | Cross-tier discrepancy: `OLV` renders `armlets`, `ODV` renders `necklaces` for the same ornament. | `כּוּמָז` (`H3558`; rare beaded gold ornament; Swete LXX `περιδέξια` *armbands*). `OAV` = `gold-ornament [armlet]`, `OLV` = `armlets`. Aligning `ODV` removes the arm-vs.-neck contradiction while preserving the full `necklace or armlet` discussion in `exegetical_note`. | `…signet rings, and necklaces.` | `…signet rings, and armlets.` |
| 2 | `ch_37.json` | **`37:27`** | `OAV` | Architectural/wording tension: `on two of its corners` for a square altar with only *two* rings (not four). | `עַל שְׁתֵּי צַלְעֹתָיו עַל שְׁנֵי צִדָּיו` is word-for-word identical to **`30:4`** (`צֵלָע` `H6763` = *side/flank*, NOT `פִּנָּה` `H6438` *corner*!). `30:4 OLV` reads `on its two flanks, on its two opposite sides`. Locks `37:27` verbatim to `30:4`. | `…upon its two corners [flanks], upon its two sides,…` | `…upon its two flanks [sides], upon its two sides,…` |
| 3 | `ch_37.json` | **`37:27`** | `OLV` | Same blind catch as above (`on two of its corners` vs. `30:4 OLV` `on its two flanks`). | Identical Hebrew `שְׁתֵּי צַלְעֹתָיו` to `30:4`; locking `OLV` to `on its two flanks` restores exact internal Exodus consistency and lexical precision. | `…on two of its corners, on its two opposite sides,…` | `…on its two flanks, on its two opposite sides,…` |
| 4 | `ch_38.json` | **`38:28`** | `ODV` | Pronoun-antecedent ambiguity: after `38:25–27` (census, Levites, Ithamar, Moses), `he made` leaves the reader unsure whether `he` is Ithamar, Moses, or Bezalel (`38:22`). | Hebrew `עָשָׂה` carries an unexpressed 3ms subject referring back to chief artisan **Bezalel** (`38:22`). Clarifying `Bezalel` in `ODV` removes the English ambiguity (and keeps `38:30 ODV` `he made` unambiguous) while `OLV` stays formally faithful to MT. | `…shekels, he made hooks for the posts,…` | `…shekels, Bezalel made hooks for the posts,…` |
| 5 | `ch_40.json` | **`40:8`** | `ODV` | Vague plural referent `all around them` following `the tent of meeting and the altar` and `the bronze basin` (`40:7`). | Hebrew reads simply `וְשַׂמְתָּ אֶת־הֶחָצֵר סָבִיב` (*all around*, no suffix/pronoun). Dropping `them` aligns `ODV` cleanly with MT and `OAV`/`OLV`. | `Set up the courtyard perimeter all around them, and hang…` | `Set up the courtyard perimeter all around, and hang…` |
| 6 | `ch_40.json` | **`40:38`** | `ODV` | **Cloud Climax** pronoun ambiguity: `fire shone inside it by night` follows `the tabernacle` more closely than `the cloud`, inviting readers to read fire inside the tent rather than within the cloud. | `40:38 exegetical_note` explicitly states: *"Prepositional suffix `בּוֹ` (‘in it,’ contrasting preceding `עַל` ‘upon’) refers primarily to fire glowing within the cloud by night (cf. Num 9:15–16)."* Restoring `inside the cloud` in `ODV` delivers crystal-clear theological precision at the climax of Exodus while `OLV` retains Hebrew-faithful `within it`. | `…and fire shone inside it by night,…` | `…and fire shone inside the cloud by night,…` |

### Notable Stage 1 Probes Verified & Intentionally Retained (No Edit Needed)

| Ref | Blind Probe | Stage 2 Verification & Rationale for Retaining |
| :---: | :--- | :--- |
| **`35:15`** | Doubled `for the entrance, at the entrance of the tabernacle` (`OLV`) | Faithful to MT `מָסַךְ הַפֶּתַח לְפֶתַח הַמִּשְׁכָּן`; `ODV` smoothly differentiates (`entrance screen for the doorway`). |
| **`35:22; 38:24, 29`** | `wave offering` (`OLV`) vs. `elevation offering` (`ODV`) | Intentional locked glossary distinction for `תְּנוּפָה` (`H8573`) per `brief_28_40.md` §3.1. |
| **`35:34`** | Singular `in his heart ... both him and Oholiab` (`OLV`) | Mirrors MT `בְּלִבּוֹ הוּא וְאָהֳלִיאָב`; `ODV` smoothly renders `both Bezalel and Oholiab`. |
| **`36:8–10; 39:1–2, 6–9, 21–24`** | Plural `they made` → singular `he made` shifts | Genuine MT verbal-number shifts preserved transparently across `OAV`/`OLV`. |
| **`37:16`** | `its ladles` (`OLV`) vs. `its incense dishes` (`ODV`) | Exact 1:1 lock with **`25:29`** (`OAV` `ladles [incense-dishes]`, `OLV` `ladles`, `ODV` `incense dishes`). |
| **`38:15`** | Parenthetical `on both sides of the gate of the courtyard` (`OLV`) | Mirrors MT `מִזֶּה וּמִזֶּה לְשַׁעַר הֶחָצֵר` symmetry phrasing faithfully. |
| **`38:18`** | `its height—measured across the width—was five cubits` (`OLV`) | Preserves Pass 2B smoothing of `וְקוֹמָה בְרֹחַב` (fabric bolt width forming vertical curtain height). |
| **`38:19`** | Plural `Their pillars were four` (`OLV`) | Mirrors MT plural 3mp suffix `וְעַמֻּדֵיהֶם`; `ODV` smoothly clarifies `It had four posts`. |
| **`39:4`** | `it was joined together` (`OLV`) vs. `joined them` (`ODV`) | Mirrors MT `חֻבָּר` (masc. sg. referring to the ephod) with `ODV` clarifying the functional strap attachment; K/Q note intact. |
| **`39:25`** | Trailing repeated `between the pomegranates:` (`OLV`) | Mirrors MT rhythmic repetition `בְּתוֹךְ הָרִמֹּנִים ... בְּתוֹךְ הָרִמֹּנִים`; `ODV` trims naturally. |
| **`39:26`** | `alternating with a bell and a pomegranate` (`ODV`) | Exact 1:1 lock with **`28:34`** `ODV` (`a gold bell and a pomegranate, alternating with a gold bell and a pomegranate`). |
| **`40:4, 25`** | `set up [its/the] lamps` (`OLV`) vs. `set up and light/lit` (`ODV`) | Accurately reflects Hiphil `עָלָה` idiom (`cause to go up` = mount and kindle oil lamps), aligned with `OAV` bracketed gloss. |
| **`40:34–37`** | Cloud & Glory Climax parallelism & cadence | Crisp, reverent, balanced parallelism (`enveloped`/`covered`, `settled`, `rose`/`lifted`, `stayed down`, `set out`/`move on`), completely clean-room. |

---

## 3. Post-Edit Official Pipeline Gate Confirmation

Re-ran `export_bible.audit_ot_chapter` across `EXO 35–40` after setting `auditor_model` on all 6 chapters:
- `EXO 35`: 35 vv, **0 errors, 0 warnings** (`auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`)
- `EXO 36`: 38 vv, **0 errors, 0 warnings** (`auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`)
- `EXO 37`: 29 vv, **0 errors, 0 warnings** (`auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`)
- `EXO 38`: 31 vv, **0 errors, 0 warnings** (`auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`)
- `EXO 39`: 43 vv, **0 errors, 0 warnings** (`auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`)
- `EXO 40`: 38 vv, **0 errors, 0 warnings** (`auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`)
- **FINAL STATUS: `214 / 214` verses PASS — `0 errors, 0 warnings`. Exodus 35–40 (and the entire Book of Exodus) is certified complete.**
