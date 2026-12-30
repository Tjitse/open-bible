# Pass 2A Audit Report — 1 Chronicles (`1CH`) Chapters 10–12

> **Scope:** Exegetical Fidelity & Apparatus Audit (Milestone H4) — `1CH 10–12` (`102` verses, `1,219` WLC/OSHB tokens)
> **Governance:** `CHARTER.md` v2.0 | **Sources:** MT/WLC (`data/ot/1CH/ch_10..12.json`), Swete LXX (`1 Paralipomena`, Codex Vaticanus [B]), `brief_1CH.md`, `glossary_historical.json`, parallel MT Samuel/Kings JSONs
> **Auditor Stamp:** Left `auditor_model: ""` on all three chapter JSON files for Pass 3 sign-off.
> **Final Status:** **PASS — `0` errors across `export_bible.audit_ot_chapter` (`([], [])` × 3) and all custom lock checks.**

---

## 1. Quantitative Gate & Lock Verification Summary

| Gate / Metric | Ch 10 | Ch 11 | Ch 12 | Total | Status |
|---|---:|---:|---:|---:|:---:|
| Verses (MT) | `14` | `47` | `41` | **`102`** | PASS |
| WLC/OSHB Tokens | `204` | `520` | `495` | **`1,219`** | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **0 issues** | PASS |
| `H3068` (`YHWH` OAV / `Yahweh` OLV, ODV; 0 `LORD`) | `3` | `7` | `1` | **`11`** | PASS |
| `H430` (`אֱלֹהִים`) | `1` | `2` | `3` | **`6`** | PASS |
| `H136` (`אֲדֹנָי`) | `0` | `0` | `0` | **`0`** | PASS |
| Masoretic *Ketiv/Qere* pairs (Qere in tiers; both in note) | `0` | `4` | `4` | **`8`** | PASS |
| Locked Poetry (`12:19` = `is_poetry: true`, **7 lines** × 3 tiers) | `0` | `0` | `1` | **`1` v / `7` lines** | PASS |
| Prose Verses (`is_poetry: false`, `0` `\n` × 3 tiers) | `14` | `47` | `40` | **`101`** | PASS |
| Short-verse word ratios (`<=4` tok) in `[0.85, 4.20]` | `0` | `6` (`1.50–1.75`) | `3` (`1.00–1.50`) | **`9`** | PASS |
| Swete `LXX-B` Shift & Alignment (incl. `12:4–5` merge & `12:41` = `12:40`) | `14/14` | `47/47` | `41` MT → `40` Swete | **100%** | PASS |
| Qumran / DSS citations in `1CH 10–12` notes | `0` | `0` | `0` | **`0`** | PASS |
| ASCII quotes / stray markdown / single `[...]` in OLV/ODV | `0` | `0` | `0` | **`0`** | PASS |
| Double curly quote balance (multi-verse `11:1–2` verified) | `1/1` × 3 | `5/5` × 3 | `3/3` × 3 | **100%** | PASS |
| Single curly quote balance (strict apostrophe-aware check) | PASS | PASS | PASS | **100%** | PASS |
| Internal `"locked"` meta-language in `exegetical_note` (post-fix) | `0` | `0` | `0` | **`0`** | PASS |
| `auditor_model` field | `""` | `""` | `""` | **Unstamped** | PASS |

---

## 2. Verified *Ketiv/Qere* Registry (`8` Verses / `8` Pairs)

| Ref | *Ketiv* (Written) | *Qere* (Read — Followed in Tiers) | Both Cited in Note | Status |
|---|---|---|:---:|:---:|
| **`11:11`** | `השלושים` (*the Thirty*) | `הַשָּׁלִישִׁים` (*officers / captains*, `H7991`, not *sistrum*) | Yes | PASS |
| **`11:17`** | `ויתאו` | `וַיִּתְאָיו` (*and he longed*) | Yes | PASS |
| **`11:20`** | `ולא` (*did not [have] a name*) | `וְלוֹ` (*and he had a name*, semantic crux!) | Yes | PASS |
| **`11:44`** | `ויעואל` (*Jeuel*) | `וִיעִיאֵל` (*Jeiel*) | Yes | PASS |
| **`12:3`** | `ויזואל` (*Jezuel*) | `וִיזִיאֵל` (*Jeziel*) | Yes | PASS |
| **`12:6`** | `החריפי` (*Hariphite*) | `הַחֲרוּפִי` (*Haruphite*, EV `12:5`) | Yes | PASS |
| **`12:16`** | `גדיתיו` | `גְּדוֹתָיו` (*its banks*, EV `12:15`) | Yes | PASS |
| **`12:19`** | `השלושים` (*the Thirty*) | `הַשָּׁלִישִׁים` (*captains / officers*, EV `12:18`) | Yes | PASS |

---

## 3. Verified Swete `LXX-B` Shift & Theological / Lexical Locks

- **`ch 12` Shift Verified:** `12:1–3` aligned 1:1; `12:4–5` merged into Swete `12:4`; `12:6–41` correctly mapped to EV/Swete `12:5–40` (including `MT 12:41` = `ch_12.json[40]`). Every Greek quotation across all `102` verses verified programmatically as a normalized substring of its true aligned Swete `LXX-B` verse (`0` mismatches post-fix).
- **Theological Locks & Gloss Traps Verified:**
  - `10:13–14`: `H4603`/`H4604` *maʿal* (`unfaithfulness / acted unfaithfully`), `H178` `אוֹב` (`medium`, not *skin-bottle*), `H1875` `דָּרַשׁ` (`inquire / seek guidance`), Swete `10:13` expansion (`καὶ ἀπεκρίνατο αὐτῷ Σαμουὴλ ὁ προφήτης`) verified verbatim.
  - `11:9`: `יְהוָה צְבָאוֹת` (`YHWH/Yahweh of Hosts`), Swete `Κύριος Παντοκράτωρ`.
  - `11:23`: `H4060` `מִדָּה` (`stature`, not *tribute*).
  - `10:1, 8; 11:11, 20`: `H2491` (`slain`, not *profaned*).
  - `10:9`: `H6091` (`idols`).
  - `12:39`: `H8003` (`whole / undivided heart`).
- **Locked Poetry Verified:** `12:19` (EV `12:18`, Amasai’s oracle) is `is_poetry: true` with exact **7 lines** across `OAV`, `OLV`, and `ODV`; all other `101` verses are `is_poetry: false` with `0` `\n`.

---

## 4. Itemized Surgical Edits Applied (`41` Entries Across `ch_10..12.json`)

1. **`10:10` (`ODV`):** `and hung his head in the temple of Dagon.` → `and fastened his skull in the temple of Dagon.` (faithful to MT `גֻּלְגָּלְתּוֹ` *skull* and `תָקְעוּ` *fastened*, avoiding softening).
2. **`11:6` (`exegetical_note`):** Corrected Swete Greek quotation from `ἄρχοντα καὶ στρατηγόν` → `εἰς ἄρχοντα καὶ εἰς στρατηγόν` (exact Swete `11:6` wording).
3. **`11:17` (`exegetical_note`):** Corrected inaccurate parallel claim `identical to 2 Sam 23:15` → `compare 2 Sam 23:15 וַיִּתְאַוֶּה` (2 Sam 23:15 is not apocopated `ויתאו`).
4. **`11:19` (`OLV` & `ODV`):** Removed intruded `"who went"` (harmonized from `2 Sam 23:17` `הַהֹלְכִים`, absent in MT `1 Chr 11:19`):
   - `OLV`: `who went at the risk of their lives?` → `at the risk of their lives?`
   - `ODV`: `who risked their lives?` → `at the cost of their lives?`
5. **`11:37` (`exegetical_note`):** Fixed inverted `2 Sam 23:35` *Ketiv/Qere* citation: `Qere ‘Hezro’ (Ketiv חצרי)` → `Ketiv חצרו (‘Hezro’; Qere חֶצְרַי ‘Hezrai’)` (verified directly against `data/ot/2SA/ch_23.json`).
6. **`11:39` (`exegetical_note`):** Clarified `2 Sam 23:37` *Ketiv/Qere* comparison: `compare Qere נֹשֵׂא` → `compare Ketiv נשאי / Qere נֹשֵׂא`.
7. **`12:24` (`OLV`):** `the numbers of the divisions of the armed troops` → `the numbers of the leaders of the armed troops` (faithful to MT `רָאשֵׁי`, removing potential modern translation echo).
8. **Public Note Hygiene (`34` verses cleaned of internal `"locked"` meta-language):**
   - `ch_10.json` (`3` vv): `10:4, 11, 12`
   - `ch_11.json` (`13` vv): `11:1, 2, 3, 6, 8, 9, 10, 15, 18, 19, 21, 22, 23`
   - `ch_12.json` (`18` vv): `12:1, 4, 9, 15, 18, 19, 20, 22, 23, 24, 26, 28, 31, 32, 35, 37, 38, 39`
   - Replaced `"Honors locked …"` / `"honoring locked …"` / `"locked …"` with natural public scholarly phrasing (`"Consistently renders …"`, `"Preserves …"`, `"renders …"`).

*(Total exact edit count: `7` textual/apparatus fixes + `34` `"locked"` note-hygiene cleanups = `41` entries.)*

---

## 5. Untouched Verification & Handoff

- Only `translations/ot/1CH/ch_10.json`, `ch_11.json`, `ch_12.json`, and this report were modified.
- `auditor_model` remains `""` on all three chapter files.
- Ready for **Pass 2B (Blind Back-Translation & Poetic Cadence)** and **Pass 3 (Final Sign-Off)**.
