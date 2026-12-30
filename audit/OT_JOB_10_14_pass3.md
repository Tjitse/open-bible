# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Job (`JOB`) 10–14

- **Scope:** `JOB` chapters `10–14` (`117` vv, `880` WLC/OSHB tokens; `2` prose vv [`11:1`, `12:1`], `115` poetic vv)
- **Governance:** `CHARTER.md` v2.0 & `data/ot/glossary_wisdom.json`
- **Translator Model:** `Gemini Neon (XHigh)`
- **Certified `auditor_model` Stamp (all `5` files):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Status:** **CERTIFIED — PASS** (`0` issues, `0` warnings, `auditor_ok: 5`)

---

## 1. Stage 1 — Blind Back-Translation Reading (English Only)

All `117` verses (`analytical`, `literary`, `dynamic`) and all pericope titles were read blind prior to opening Hebrew/LXX sources, `brief_JOB.md`, or `glossary_wisdom.json`. Key blind flags raised for Stage 2 source verification:

- **Modal / idiom / collocation slips:** `10:18` (`OLV` *should have died* vs. counterfactual optative), `11:6` (`ODV` *guilt you actually deserve* — ill-formed collocation), `12:3b` & `13:2b` (`OLV` *fall no shorter than you* — idiom conflation), `12:18b` (`OLV` *waistcloth around their waists* — accidental jingle), `14:17b` (`OLV`/`ODV` *plaster it shut over my guilt* — tangled preposition), `14:19b` (`OLV` *erase* — mild tablet metaphor vs. destruction).
- **Over-specification checks:** `13:28` (`ODV` *worm-eaten wood*), `14:22` (`ODV` *decaying body*).
- **Intentional ambiguities / features verified valid in Stage 2 (kept untouched):** `10:15` (`וּרְאֵה עָנְיִי` dual parse noted), `10:16` (*marvels* preserves biting irony vs. `5:9; 9:10`), `11:4` (`בְעֵינֶיךָ` 2ms *your eyes* in `OAV`/`OLV`, clarified *in God’s eyes* in `ODV`), `11:8` (verbless `גָּבְהֵי שָׁמַיִם`), `12:4` (3rd-person proverbial shift), `12:5` (compressed `לַפִּיד בּוּז`), `12:6c` (note covers both parses), `12:12–13` (em-dash contrast pivot), `13:16a` (*this very courage* unpacked in note), `14:12b` (Hebrew sg. `אִישׁ` → pl. `יָקִיצוּ`).

---

## 2. Stage 2 — Source-Verified Surgical Edits Applied (`10` edits across `9` verses)

| Ref | Tier | Before | After | Source / Rationale |
|---|---|---|---|---|
| **`10:18`** | `OLV` | `I should have died before any eye saw me!` | `I would have died before any eye saw me!` | Counterfactual modal yiqtol `אֶגְוַע` (matches `10:19` *I would be*; removes deontic *should*) |
| **`11:6`** | `ODV` | `Realize this: God is overlooking much of the guilt you actually deserve.` | `Realize this: God is punishing you far less than your guilt deserves.` | Fixes blind collocation slip (*deserve guilt*); aligns cleanly with partitive `מֵעֲוֺנֶךָ` + `נָשָׁה I` (`H5382`) |
| **`12:3`** | `OLV` | `I fall no shorter than you—` | `I do not fall short of you—` | Idiomatic rendering of `לֹא־נֹפֵל אָנֹכִי מִכֶּם` (preserves `נָפַל`) |
| **`12:18`** | `OLV` | `and knots a waistcloth around their waists.` | `and knots a waistcloth around their loins.` | Removes jingle for two distinct Hebrew nouns (`אֵזוֹר` / `מָתְנַיִם`) |
| **`13:2`** | `OLV` | `I fall no shorter than you.` | `I do not fall short of you.` | Matches `12:3b` verbatim, mirroring Hebrew verbatim repeat |
| **`13:28`** | `ODV` | `Meanwhile, a mortal decays like worm-eaten wood,` | `Meanwhile, a mortal decays like rotting wood,` | Removes unsupported *worm-* addition for bare `רָקָב` (`H7538`) |
| **`14:17`** | `OLV` | `and you plaster it shut over my guilt.` | `and you plaster over my guilt.` | Untangles preposition; mirrors `וַתִּטְפֹּל עַל־עֲוֺנִי` cleanly |
| **`14:17`** | `ODV` | `and plaster it shut over my guilt.` | `and plaster it shut to hold my guilt inside.` | Clarifies forensic sealed-pouch imagery |
| **`14:19`** | `OLV` | `so you erase the hope of mortals.` | `so you destroy the hope of mortals.` | Restores full force of Hiphil `הֶאֱבַדְתָּ` (`H6` `אָבַד`) |
| **`14:22`** | `ODV` | `He feels nothing except the ache of his own decaying body,` | `He feels nothing except the ache of his own body,` | Removes over-specifying *decaying* for `בְּשָׂרוֹ עָלָיו יִכְאָב` |

*(No edits needed in `exegetical_note` or `pericopes`.)*

---

## 3. Hard-Lock & Apparatus Verification Matrix

| Gate | Requirement | Verified Result |
|---|---|---|
| Prose vs. Poetry | `2` prose (`11:1`, `12:1`, `0` `\n`, ratio `>= 0.85`), `115` poetic (exact `\n` parity, ratio `<= 4.20`) | **PASS** (min `1.00` at `12:1` ODV; max `3.67` at `13:22` ODV) |
| Sole Poetic `H3068` | `12:9` (`H3068=1`, `YHWH` / `Yahweh` / `Yahweh`, `0` `LORD`) | **PASS** (`h3068: 1`, `oav_yhwh: 1`, `olv_yahweh: 1`, `odv_yahweh: 1`, `0` `LORD`) |
| Other Divine Names | `H430=0`, `H433=6`, `H410=4`, `H7706=2`, `H136=0`, `H3069=0`, `H3050=0` | **PASS** (exact match to WLC/OSHB) |
| `Sheol` (`H7585`) | `11:8` & `14:13` rendered `Sheol` across all 3 tiers (`0` *hell*) | **PASS** (`sheol_ok: 2`) |
| Masoretic K/Q | `3/3` vv / `4` pairs (`10:20` [2×], `13:15`, `14:5`) — Qere in main tiers, both K & Q in notes | **PASS** (`kq_ok: 3`, `kq_total: 3`, `kq_pairs: 4`) |
| `10:22` Swete LXX Merger | Blank `lxx_text` explained as merger into Swete `10:21` (not omission) | **PASS** |
| Phrase Locks | `13:20` `OLV` `do not inflict`; `11:20` `ODV` `from them` | **PASS** |
| `Sp2fs` False `2ms` Tags | `7` tokens (`10:4, 13; 11:5; 12:7; 13:24; 14:3, 5`) correctly rendered `2ms` | **PASS** |
| Qumran DSS Bounds | `4Q100` (`13:4; 14:4–6`) & `4Q101` (`13:18–20, 23–27; 14:13–18`) only | **PASS** (`0` out-of-bounds citations) |
| Hygiene & Originality | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language, `0` commercial echoes | **PASS** |

---

## 4. Validator Outputs (Post-Edit)

- **`export_bible.audit_ot_chapter("JOB", ch, src, tr)`:**
  - `ch_10`: `([], [])`
  - `ch_11`: `([], [])`
  - `ch_12`: `([], [])`
  - `ch_13`: `([], [])`
  - `ch_14`: `([], [])`
- **`verify_wisdom.verify_range("JOB", range(10, 15))`:**
  - `chapters: 5`, `verses: 117`, `poetry: 115`, `issues: []`, `warnings: []`, `info: []`, `h3068: 1`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 1`, `olv_yahweh: 1`, `odv_yahweh: 1`, `sheol_ok: 2`, `kq_ok: 3`, `kq_total: 3`, `kq_pairs: 4`, **`auditor_ok: 5`**.
