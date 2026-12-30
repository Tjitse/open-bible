# Pass 2A Fidelity & Lexical Audit Report — Judges 6–8 (`JDG 6–8`, The Gideon Cycle)

- **Audit Phase:** Pass 2A (Morphology, Clause Fidelity, Lexical Locks, Divine Name & `H3069`, *Ketiv/Qere*, DSS Extant Bounds, Public Note Hygiene)
- **Scope:** `JDG 6–8` (`3` chapters, `100` prose verses, `1,710` WLC/OSHB tokens)
- **Files Audited & Edited:**
  - `json/ot/JDG/ch_06.json` (`6` surgical edits)
  - `json/ot/JDG/ch_07.json` (`1` surgical edit)
  - `json/ot/JDG/ch_08.json` (`0` edits required; verified clean)
- **Governing Standards:** `CHARTER.md` v2.0, `data/ot/JDG/brief_JDG.md`, `data/ot/glossary_historical.json` (`183` locked terms), `sources/morphhb/wlc/Judg.xml`, Swete LXX (Codex Vaticanus `B`)
- **`auditor_model` Status:** Left strictly as `""` on all 3 chapters (reserved for Pass 3).
- **Final Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** on ALL 3 chapters (`JDG 6`, `JDG 7`, `JDG 8`).

---

## 1. Quantitative Verification Matrix

| Metric | `JDG 6` | `JDG 7` | `JDG 8` | Total (`JDG 6–8`) | Status |
|---|---:|---:|---:|---:|---|
| Verses (all `is_poetry: false`, `0` `\n`) | 40 | 25 | 35 | **100** | PASS |
| WLC/OSHB Tokens | 679 | 504 | 527 | **1,710** | PASS |
| WLC `is_paragraph_start` Verses | 7 (`1,7,11,20,23,25,33`) | 7 (`1,4,6,7,9,15,19`) | 4 (`1,10,29,33`) | **18** | PASS |
| `H3068` (`יְהוָה`) | 26 | 9 | 4 | **39** | PASS |
| `H3069` (`יְהוִה`, `6:22`) | 1 | 0 | 0 | **1** | PASS |
| Total Tetragrammaton (`OAV` / `OLV` / `ODV`) | `27 / 27 / 27` | `9 / 9 / 9` | `4 / 4 / 4` | **`40 / 40 / 40`** | PASS |
| All-caps `LORD` occurrences | 0 | 0 | 0 | **0** | PASS |
| `H136` (`אֲדֹנָי`) | 2 (`6:15` standalone; `6:22` compound) | 0 | 0 | **2** | PASS |
| `H430` (`אֱלֹהִים`) | 9 (`7` God, `1` gods, `1` a god) | 1 (`7:14` God) | 3 (`2` God, `1` god) | **13** | PASS |
| *Ketiv/Qere* pairs | 1 (`6:5`) | 2 (`7:13, 21`) | 0 | **3 / 3** | PASS |
| `Sp2fs` pausal `2ms` OSHB mis-tags overridden | 1 (`6:16`) | 4 (`7:2; 7:4[3×]`) | 0 | **5 / 5** | PASS |
| Swete LXX (B) Alignment | `40 / 40` | `25 / 25` | `35 / 35` | **`100 / 100`** | PASS |
| Word-count ratios (across all 3 tiers) | `[1.00, 2.71]` | `[1.32, 2.53]` | `[1.09, 2.58]` | **`[1.00, 2.71]`** | PASS (`[0.85, 4.20]`) |
| ASCII quotes / stray `*` or `_` / single `[...]` in `OLV`/`ODV` | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | **0 / 0 / 0** | PASS |
| `shall` / contractions in `ODV` | 0 / 0 | 0 / 0 | 0 / 0 | **0 / 0** | PASS |
| Internal filenames / raw JSON keys in `exegetical_note` | 0 (2 fixed) | 0 | 0 | **0** | PASS |
| `export_bible.audit_ot_chapter` | `0 err, 0 warn` | `0 err, 0 warn` | `0 err, 0 warn` | **`0 err, 0 warn`** | PASS |
| `auditor_model` | `""` | `""` | `""` | **`""`** | PASS |

---

## 2. Divine Name, `H3069`, and Compound Title Lock Audit

- **`6:15` standalone `H136` (`אֲדֹנָי`, token #4):** Verified `Lord` in `OAV`, `OLV`, and `ODV` (contrasted properly with courteous human `H113` `אֲדֹנִי` in `6:13` rendered `my lord` / `sir`).
- **`6:22` compound `אֲדֹנָי יְהוִה` (`H136` token #10 + `H3069` token #11):**
  - `OAV`: **`Alas, Lord YHWH!`**
  - `OLV`: **`Alas, Lord Yahweh!`**
  - `ODV`: **`Oh no, Sovereign Yahweh!`**
  - Confirmed directly against `sources/morphhb/wlc/Judg.xml` (`lemma=136` `אֲדֹנָ֣/י` + `lemma=3069` `יְהוִ֔ה`). Note accurately records *sheva* under *yod* with vowels of `אֱלֹהִים` and Swete LXX (B) `κύριέ μου Κύριε`.
  - Total Tetragrammaton count in `6:22`: `2× H3068` + `1× H3069` = **`3/3/3`**.
- **`6:24` `יְהוָה שָׁלוֹם` (`H3068` + `H7965`, NOT `H3073`):** Preserves exact `2×` Tetragrammaton count in `6:24` across all tiers (`YHWH [Is] Peace` in `OAV`, `Yahweh Is Peace` in `OLV`/`ODV`). Note explicitly documents `H3068 + H7965` and Swete LXX (B) `Εἰρήνη Κυρίου`.

---

## 3. *Ketiv/Qere* Hard Lock Verification (`3 / 3`)

Verified directly against `sources/morphhb/wlc/Judg.xml` `<note type="variant">` elements:

| # | Ref | Token | *Ketiv* | *Qere* (Primary Tiers) | Tier Rendering & Note Status |
|---:|---|---:|---|---|---|
| 1 | `6:5` | #6 | `יבאו` | `וּבָאוּ` | `OAV`: `and they came` / `OLV`: `and they came` / `ODV`: `pouring` (weqatal iterative context). Note cites both `Ketiv יבאו` and `Qere וּבָאוּ` + Swete LXX (B) `παρεγίνοντο`. **PASS** |
| 2 | `7:13` | #13 | `צלול` | `צְלִיל` | `OAV`: `round-loaf [cake]` / `OLV`/`ODV`: `round loaf`. Note cites both `Ketiv צלול` and `Qere צְלִיל` (`H6742`) + Swete LXX (B) `μαγὶς ἄρτου κριθίνου`. **PASS** |
| 3 | `7:21` | #10 | `ויניסו` | `וַיָּנוּסוּ` | `OAV`/`OLV`/`ODV`: `fled` (Qal `נוּס` `H5127`). Note cites both `Ketiv ויניסו` and `Qere וַיָּנוּסוּ` + Swete LXX (B) `καὶ ἔφυγαν`. **PASS** |

---

## 4. OSHB Morphological Overrides & Key Exegetical Cruces

1. **`5 / 5` `Sp2fs` pausal `2ms` mis-tags overridden to masculine singular across all tiers:**
   - `6:16` token #6 `עִמָּךְ` (`HR/Sp2fs` → Yahweh addressing Gideon, corroborated by `וְהִכִּיתָ`).
   - `7:2` token #8 `אִתָּךְ` (`HR/Sp2fs` → Yahweh addressing Gideon).
   - `7:4` tokens #21 `אִתָּךְ`, #24 `אִתָּךְ`, #32 `עִמָּךְ` (all 3 `HR/Sp2fs` → Yahweh addressing Gideon, corroborated by `לְךָ` and `אֵלֶיךָ` 2×).
2. **Glossary & Lexical Fidelity Spot-Checks (`40` matching Strong’s codes from `glossary_historical.json`):**
   - `6:12` `גִּבּוֹר הֶחָיִל` (`H1368 + H2428`): `OAV` `mighty-man [warrior] of valor [strength]`, `OLV` updated to **`mighty warrior of valor`** (see Edit #2), `ODV` `mighty warrior`.
   - `6:25–32` Asherah (`H842`), Baal (`H1168`), Jerubbaal (`H3378`), `רִיב` (`H7378`), `בַּמַּעֲרָכָה` (`H4634`): all locked accurately across tiers.
   - `6:34` `וְרוּחַ יְהוָה לָבְשָׁה אֶת־גִּדְעוֹן` (`H7307 + H3068 + H3847`): preserves concrete clothing metaphor (`clothed-itself-with [put-on]` / `clothed itself with` / `clothed Gideon with power`).
   - `6:34–35` `וַיִזָּעֵק` (`H2199`, Niphal): confirmed literal WLC spelling lacks dagesh in *yod*; note accurately reproduces WLC.
   - `7:18, 20` battle cries: exact distinction preserved (`For YHWH/Yahweh and for Gideon!` in `7:18` vs `A sword for YHWH/Yahweh and for Gideon!` in `7:20`).
   - `8:1` automated gloss overrides: `לְהִלָּחֵם` (`H3898` II Niphal `"to fight"`, not `"eat"`) and `וַיְרִיבוּן` (`H7378` `"contended"`, not `"displaying contention"`).
   - `8:16` `וַיֹּדַע` (`H3045` Hiphil): faithfully renders MT `"taught [made-known-to]"` / `"taught ... a lesson"` while documenting Swete LXX (B) `ἠλόησεν` (`וַיָּדָשׁ`).
   - `8:22–23` `מָשַׁל` (`H4910`, `4×`): locked strictly as `"rule"` in all 3 tiers.
   - `8:27` `אֵפוֹד` (`H646`): locked strictly as `"ephod"` in all 3 tiers; `וַיִּזְנוּ` `"prostituted themselves"`; `מוֹקֵשׁ` `"snare"` (`OAV`/`OLV`) / `"trap"` (`ODV`).
   - `8:35` `חֶסֶד` (`H2617`): overrides OSHB `"shame; reproach"` trap; `OAV` `"steadfast-love [loyal-kindness]"`, `OLV`/`ODV` `"loyal kindness"`.
3. **Biblical Rarity / Hapax Claims in Notes — Programmatically Verified Against Full WLC Corpus (`sources/morphhb/wlc/*.xml`):**
   - `H4492` (`מִנְהָרָה`, `6:2`): `1×` (confirmed hapax).
   - `H4839` (`מָרָק`, `6:19`): `3×` (`Judg 6:19, 20; Isa 65:4` — corrected in Edit #4!).
   - `H5602` (`סֵפֶל`, `6:38`): `2×` (`Judg 5:25; 6:38`).
   - `H6852` (`צָפַר`, `7:3`): `1×` (confirmed hapax).
   - `H1303` (`בַּרְקֹנִים`, `8:7, 16`): `2×` (`Judg 8:7, 16`).
   - `H7720` (`שַׂהֲרֹנִים`, `8:21, 26`): `3×` (`Judg 8:21, 26; Isa 3:18`).

---

## 5. Dead Sea Scrolls (`Qumran`) Extant Bounds Audit

- **`4QJudgᵃ` (`4Q49`, *DJD XIV*):** Cited strictly within **`6:2–6`** and **`6:11–13`** (at `6:2, 3, 4, 5, 6, 11, 12, 13`), with the famous omission of **`6:7–10`** clearly stated as *absent from / not extant in* `4Q49` at `6:1, 6, 7, 11`.
- **`1QJudg` (`1Q6`, *DJD I*):** Cited strictly within **`6:20–22`** (at `6:20, 21, 22`). At **`8:1`**, explicitly flags the attribution as *"tiny, fragmentary and disputed attribution to 8:1 (cannot be cited as certain)"*.
- **`JDG 7` and `8:2–35`:** Explicitly states zero confirmed Qumran Judges fragments survive. **PASS.**

---

## 6. Itemized Surgical Edits Applied (`7` Total)

### `translations/ot/JDG/ch_06.json` (`6` Edits)

| # | Verse | Field | Category | Before | After | Rationale |
|---:|---:|---|---|---|---|---|
| 1 | `6:1` | `exegetical_note` | Cross-Ref Accuracy | `Unlike 3:12 and 4:1, MT omits וַיֹּסִפוּ (‘again’) and uses וַיִּתְּנֵם (‘gave them,’ cf. 2:14; 13:1) rather than מָכַר (‘sold’).` | `Unlike 3:12, 4:1, and 13:1, MT omits וַיֹּסִפוּ (‘again’) and uses וַיִּתְּנֵם (‘gave them,’ cf. 2:14; 13:1) rather than מָכַר (‘sold,’ cf. 3:8; 4:2; 10:7).` | Neither `3:12` nor `4:1` uses `מָכַר` (`3:12` uses `וַיְחַזֵּק`; `4:1` stops at `וְאֵהוּד מֵת`). Verified against WLC JSON: `3:8; 4:2; 10:7` use `וַיִּמְכְּרֵם`, and `13:1` also has `וַיֹּסִפוּ`. |
| 2 | `6:12` | `literary` | Glossary Lock & Anti-Echo | `“Yahweh is with you, mighty man of valor!”` | `“Yahweh is with you, mighty warrior of valor!”` | Aligns directly with `glossary_historical.json` (`H1368` `OLV`: `mighty warrior / man of standing`; `H2428` `OLV`: `valor / strength`) and breaks the verbatim KJV/ESV echo `mighty man of valor`. |
| 3 | `6:15` | `exegetical_note` | Public Note Hygiene | `locked as ‘Lord’ across all three tiers (CHARTER.md §5.1).` | `locked as ‘Lord’ across all three tiers.` | Removes internal filename leak `CHARTER.md` from public apparatus note. |
| 4 | `6:19` | `exegetical_note` | Fact-Check Accuracy | `מָרָק (‘broth,’ H4839, elsewhere only Isa 65:4)` | `מָרָק (‘broth,’ H4839, elsewhere only v. 20 and Isa 65:4)` | Full-WLC search confirmed `H4839` occurs `3×`: `Judg 6:19`, **`6:20`**, and `Isa 65:4`. |
| 5 | `6:22` | `exegetical_note` | Public Note Hygiene | `(1 of 2 H3069 in Judges, cf. 16:28; CHARTER.md §5.1):` | `(1 of 2 H3069 in Judges, cf. 16:28):` | Removes internal filename leak `CHARTER.md` from public apparatus note. |
| 6 | `6:32` | `literary` | Grammar / Syntax | `Therefore on that day Gideon was called Jerubbaal, saying, “Let Baal contend against him,” because he had torn down his altar.` | `Therefore on that day Gideon was called Jerubbaal—that is, “Let Baal contend against him”—because he had torn down his altar.` | Fixes dangling participle (`Gideon was called Jerubbaal, saying...` erroneously implied Gideon uttered the naming etymology rather than Joash/the naming formula `לֵאמֹר`). |

### `translations/ot/JDG/ch_07.json` (`1` Edit)

| # | Verse | Field | Category | Before | After | Rationale |
|---:|---:|---|---|---|---|---|
| 7 | `7:13` | `analytical` | Lexical Transparency | `and turned it upside-down, and the tent fell [flat].”` | `and turned it upside-down [upward], and the tent fell [flat].”` | Surfaces the literal directional sense of `לְמַעְלָה` (`H4605` + `-āh`, “upward”) in `OAV`, matching the verse’s own exegetical note. |

### `translations/ot/JDG/ch_08.json` (`0` Edits)
Verified clean across all 35 verses, 527 tokens, `4× H3068`, `3× H430`, `1Q6` disputed bound notice (`8:1`), glossary locks (`מָשַׁל`, `אֵפוֹד`, `חֶסֶד`, `שַׂר`, `מֶלֶךְ`), Swete LXX (B) comparisons (`8:3, 10, 13, 15, 16, 18, 22, 26, 32, 33, 34`), and zero formatting/hygiene violations.

---

## 7. Notes for Downstream Passes (Pass 2B / Pass 3)

- **Multi-verse curly quotation streams** verified 100% balanced across every chapter (`d_depth=0, s_depth=0` at end of `ch_06`, `ch_07`, `ch_08`). `JDG 6:8–10` properly alternates to **3rd-level double curly quotes (`“...”`)** inside 2nd-level single quotes (`‘...’`) inside 1st-level double quotes (`“...”`).
- **Pass 2B Literary Check Candidates (non-blocking):** `6:23` uses `"do not be afraid"` (`OLV`/`ODV`), a standard idiomatic rendering of `אַל־תִּירָא` (acceptable, or Pass 2B may vary `"have no fear"` if desired for distinctiveness). All three chapters read with strong, crisp narrative cadence.
- **`auditor_model`** remains strictly `""` on `ch_06..08.json` for Pass 3 sign-off.
