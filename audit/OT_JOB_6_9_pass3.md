# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Job (`JOB`) 6–9

- **Range:** `JOB 6–9` (Batch B2: `4` chapters, `108` verses, `817` WLC/OSHB tokens)
- **Auditor Stamp Applied (`ch_06.json`–`ch_09.json`):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Final Certification:** **PASS — CERTIFIED**
  - `export_bible.audit_ot_chapter("JOB", ch, src, tr)` for `ch ∈ {6, 7, 8, 9}` → **`([], [])`**
  - `verify_wisdom.verify_range("JOB", range(6, 10))` → **`issues: []`, `warnings: []`, `info: []`, `auditor_ok: 4`, `poetry: 105`, `sheol_ok: 1`, `kq_ok: 7/7`**

---

## Stage 1 — Blind Back-Translation Review (English Tiers & Pericope Titles Only)

All `108` verses (`OAV`, `OLV`, `ODV`) and all `11` pericope titles were read blind prior to opening any Hebrew/LXX source, brief, or glossary. Overall intelligibility, poetic cadence, tier differentiation, and clean-room originality are high. Blind reading raised the following targeted flags for Stage 2 source checking:

1. **Lexical / semantic narrowing:** `6:6` (*slime* vs. *bland juice* of purslane), `8:7` (`ODV` *former wealth* for broader *beginning*), `9:25` (`ODV` *royal courier* for *runner*), `9:31` (`ODV` *filthy pit* for *pit*).
2. **Referent / pronoun shifts:** `6:14` (who *forsakes the fear of the Almighty*), `6:18` (*their way* = caravans vs. streams), `6:19–20` (`them` → `it`), `7:8` (sudden `3rd → 2nd` person shift + `ODV` *search for me*), `8:16–19` (`ODV` `he → its → it → his/him`), `9:19` (`me` vs. `him`), `9:20` (**`OLV` *it* vs. `ODV` *he*** on *prove/brand/declare me crooked*), `9:28` (sudden `3rd → 2nd` person shift).
3. **Lexical / gloss nuances & hard-lock checks:** `6:10` (*exult* vs. *recoil*), `6:25` (*forceful* vs. *grievous*), `6:27` (*bargain/haggle* vs. *dig a pit*), `6:29` (*my righteousness*), `7:9` (*Sheol*), `7:14, 7:18` (4-token ratio), `7:17–18` (`3ms` *him*), `8:2` (`כַּבִּיר` count), `9:11` (`OLV` *Watch—*), `9:13` (*Rahab*), `9:15` (*judge / accuser*), `9:35` (*not so am I with myself*).

---

## Stage 2 — Source Check (WLC/OSHB + Swete `LXX-B`) & Surgical Edits

### Surgical Edits Applied (`2` total)

| Ref | Field | Before | After | Source Basis |
|---|---|---|---|---|
| **`JOB 8:7`** | `dynamic` (`ODV`) | `Your former wealth will seem small by comparison, / for your future will flourish beyond measure.` | `Your earlier life will seem small by comparison, / for your future will flourish beyond measure.` | Removes unforced narrowing of `רֵאשִׁיתְךָ` (`H7225`, *your beginning / former state*) to material *wealth*, preserving broader correspondence to `OAV`/`OLV` and the `42:12` thematic echo. (`16/6 = 2.67` ratio, exact 2-line parity.) |
| **`JOB 9:20`** | `exegetical_note` | *(ended at `answering Bildad 8:20!).`)* | Appended: `Because the third-person masculine singular verb וַיַּעְקְשֵׁנִי leaves its subject unstated, it may refer either to ‘my mouth’ (strict parallelism with line 1) or to God (continuing vv. 17–19).` | Verified OSHB `וַיַּעְקְשֵׁנִי` (`HC/Vhw3ms/Sp1cs`, Hiphil wayyiqtol 3ms). Transparently accounts for `OAV` `he [it]`, `OLV` `it` (*my own mouth*), and `ODV` `he` (*God*). |

### Key Stage 1 Flags Verified & Retained

- **`6:6`, `6:10`, `6:14`, `6:18`, `6:19–20`, `6:25`, `6:27`, `7:8`, `9:15`, `9:19`, `9:25`, `9:31`, `9:35`:** Accurately translated and transparently documented in their respective `exegetical_note` entries against MT/WLC and Swete `LXX-B`.
- **`8:16–19` (`ODV`):** Shift from tenor (`He` in `8:16`) → simile vehicle (`Its/it` in `8:17–18`) → tenor (`his life ... replace him` in `8:19`) reads cleanly in English.
- **`8:2` (`כַּבִּיר`, `H3524`):** Verified programmatically across the full WLC/OSHB OT corpus: exactly **`7×` in `JOB` out of `10×` in the OT** (`ISA: 3`; `JOB: 8:2, 15:10, 31:25, 34:17, 34:24, 36:5 [2×]`).
- **`9:17` (`שׁוּף`, `H7779`):** Note’s cross-reference (`4×` OT: `Gen 3:15 [2×]`, `Job 9:17`, `Ps 139:11`) verified accurate.
- **False `Sp2fs` tags (`3` in batch):** `7:20` (`2×` `לָךְ`) and `8:10` (`לָךְ`) properly translated as pausal `2ms` (*you*, addressing God in `7:20` and Job in `8:10`).
- **Qumran DSS bounds:** Strictly respected — `4Q99` (`4QJobᵃ`) cited only for `7:11–13` (and in `7:1` chapter overview), `4Q100` (`4QJobᵇ`) cited only for `8:15–17` (and in `8:1` chapter overview). Chapters `6` and `9` explicitly note no surviving Qumran fragments.

---

## Hard-Lock Verification Matrix (`JOB 6–9`)

| Gate | Requirement | Verified Result |
|---|---|---|
| Verse / token totals | `108` vv / `817` tokens | **PASS** (`ch 6: 30, ch 7: 21, ch 8: 22, ch 9: 35`) |
| Prose verses | `6:1, 8:1, 9:1` (`0` `\n`, ratio `>= 0.85`) | **PASS** (`3` vv, single line across all 3 tiers; `ntok = 3, 4, 3`) |
| Poetic verses & parity | `105` vv, exact 3-tier `\n` parity | **PASS** (`105` vv, `l_oav == l_olv == l_odv >= 2`) |
| 4-token poetic ratios | `7:14`, `7:18` `<= 4.20` | **PASS** (`7:14`: `3.00 / 2.75 / 3.00`; `7:18`: `2.25 / 2.50 / 3.00`) |
| Tetragrammaton / `H3068` | `0` (`0` `YHWH`/`Yahweh`/`LORD`) | **PASS** (`H3068=0, H3069=0, H3050=0`; `0` occurrences in text) |
| Divine names in range | `H433=4`, `H410=5`, `H7706=4`, `H430=0`, `H136=0` | **PASS** (`ch 6: H433=3, H7706=2; ch 8: H410=4, H7706=2; ch 9: H433=1, H410=1`) |
| **`7:9` `Sheol` (`H7585`)** | `Sheol` across all 3 tiers; `0` *hell/grave* | **PASS** (`3/3` tiers) |
| **`7/7` K/Q notes** | `6:2, 6:21, 6:29, 7:1, 7:5, 9:13, 9:30` | **PASS** (`7/7` follow Qere, all `7` explicitly document both *Ketiv* & *Qere*) |
| **`6:29` `my righteousness`** | Preserved | **PASS** (`OAV`/`OLV`: `my righteousness`; `ODV`: `my innocence in this matter`) |
| **`7:17–18` `3ms` *him*** | Preserved across all 3 tiers | **PASS** (`6/6` tier slots contain `him`) |
| **`8:2` `7× in Job`** | `כַּבִּיר` note verified | **PASS** (`7× in Job out of 10× in the Old Testament`) |
| **`9:13` `Rahab` (`H7293`)** | Preserved across all 3 tiers | **PASS** (`3/3` tiers) |
| Typography & hygiene | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language | **PASS** (`0` violations across all `108` vv and `11` pericope titles) |
| Pipeline audits | `export_bible.audit_ot_chapter` (`6..9`) & `verify_wisdom.verify_range` | **PASS** (`([], [])` ×4; `issues: [], warnings: [], auditor_ok: 4`) |
