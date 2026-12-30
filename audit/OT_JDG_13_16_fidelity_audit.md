# Pass 2A Fidelity & Lexical Audit — Judges 13–16 (`JDG 13–16`, The Samson Cycle)

> **Charter Compliance:** `CHARTER.md` (v2.0)  
> **Scope:** `JDG 13–16` (`4` chapters, `96` verses, `1,604` WLC/OSHB tokens)  
> **Files Audited & Edited:** `translations/ot/JDG/ch_13.json` – `ch_16.json` (`auditor_model` intentionally left `""` for Pass 3 stamping)  
> **Primary Witnesses Checked:** MT/WLC (`sources/morphhb/wlc/Judg.xml`, `data/ot/JDG/ch_13..16.json`), Swete LXX (Codex Vaticanus `B`), `data/ot/glossary_historical.json` (`183` locked terms), `data/ot/JDG/brief_JDG.md`

---

## 1. Executive Summary & Verification Gate

- **Final `export_bible.audit_ot_chapter` Gate:**
  - `JDG 13`: **`0` errors, `0` warnings** | `auditor_model=''` | ratios `[1.27, 2.50]`
  - `JDG 14`: **`0` errors, `0` warnings** | `auditor_model=''` | ratios `[1.50, 2.83]`
  - `JDG 15`: **`0` errors, `0` warnings** | `auditor_model=''` | ratios `[1.36, 3.00]`
  - `JDG 16`: **`0` errors, `0` warnings** | `auditor_model=''` | ratios `[1.44, 2.67]`
- **Surgical Edits Applied:** **`6` edits across `4` chapters** (`ch_13`: 1, `ch_14`: 2, `ch_15`: 1, `ch_16`: 2) — fixing **2 factual errors in apparatus notes**, **1 fidelity drift in `ODV`**, **1 unmotivated rhyme-padding word in `ODV`**, and **2 lexical/cross-reference precision clarifications**.
- **Scope Boundary Integrity:** Zero edits to `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS`, `JDG/ch_01..12.json`, `JDG/ch_17..21.json`, `1SA`, `2SA`, `data/nt/`, or `translations/nt/`.

---

## 2. Quantitative Lock Verification

| Metric | Expected (`brief_JDG.md`) | Verified | Status |
|---|---:|---:|---|
| Chapters | `4` | `4` | PASS |
| Verses | `96` (`25+20+20+31`) | `96` (`25+20+20+31`) | PASS |
| WLC/OSHB Tokens | `1,604` (`394+336+321+553`) | `1,604` (`394+336+321+553`) | PASS |
| `H3068` (`יְהוָה`) | `25` (`18+3+2+2`) | `25` (`18+3+2+2`) | PASS |
| `H3069` (`יֱהֹוִה`) | `1` (`16:28`) | `1` (`16:28`) | PASS |
| Total Tetragrammaton (`OAV`/`OLV`/`ODV`) | **`26 / 26 / 26`** | **`26 / 26 / 26`** | PASS |
| All-caps `LORD` in main tiers | `0` | `0` | PASS |
| `H136` (`אֲדֹנָי`) | `2` (`13:8` standalone, `16:28` compound) | `2` (`13:8` `Lord`, `16:28` `Lord`/`Lord`/`Sovereign`) | PASS |
| `H430` (`אֱלֹהִים`) | `15` (`ch_13`: 8, `ch_14`: 0, `ch_15`: 1, `ch_16`: 6) | `15` (`11` cap. `God`; `4` lowercase `god` at `16:23–24`) | PASS |
| `H5633` (`סֶרֶן`, Philistine lords/rulers) | `7` (`16:5, 8, 18 [2×], 23, 27, 30`) | `7` (locked across all tiers) | PASS |
| `H5139` (`נָזִיר`, Nazirite) | `3` (`13:5, 7; 16:17`) | `3` (locked across all tiers) | PASS |
| Locked Poetic Verses / Lines | `4` vv / `17` lines (`14:14 [4], 14:18 [6], 15:16 [3], 16:24 [4]`) | **`4/4/4`, `6/6/6`, `3/3/3`, `4/4/4`** | PASS |
| Prose Verses (`is_poetry: false`, `0` `\n`) | `92` (incl. `16:23`) | `92` (incl. `16:23`) | PASS |
| *Ketiv/Qere* (`Judg.xml` verified) | `5` vv / `6` pairs (`13:17, 16:18, 16:21, 16:25 [2×], 16:26`) | `5` vv / `6` pairs (all *Qere* in tiers, both named in notes) | PASS |
| ASCII quotes (`'`/`"`) | `0` | `0` | PASS |
| Curly-quote balance (chapter & note) | `0` errors | `0` errors (`export_bible.check_curly_balance`) | PASS |
| Stray markdown (`*`/`_`) in `exegetical_note` | `0` | `0` | PASS |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall`/`shalt`/contractions in `ODV` | `0` | `0` | PASS |
| Internal filenames / raw JSON keys in notes | `0` | `0` | PASS |
| Word-count ratio bounds | `[0.85, 4.20]` | `[1.27, 3.00]` | PASS |

---

## 3. Specific Checklist Spot-Checks (Verified Against Primary Sources)

### 3.1 Divine Names & `H3069` Lock
- **`13:8` standalone `H136` (`אֲדוֹנָי`):** `Lord` in `OAV`, `OLV`, and `ODV`.
- **`16:28` compound `אֲדֹנָי יֱהֹוִה` (`H136 + H3069`):** Strictly **`Lord YHWH`** (`OAV`), **`Lord Yahweh`** (`OLV`), **`Sovereign Yahweh`** (`ODV`). Note accurately distinguishes `יֱהֹוִה` (*chataf-segol* under *yod*) here from `יְהוִה` (*sheva*) in `6:22`.
- **`16:23–24` `H430` (Dagon):** Strictly lowercase `god` (`4×`) across all three tiers (`16:23` 2×, `16:24` 2×).

### 3.2 Morphology Traps, Overrides & Key Lexical Cruces
- **`13:5, 7; 16:17` `נְזִיר אֱלֹהִים` (`H5139`):** Consistent `Nazirite [consecrated-one] of God` (`OAV`), `Nazirite to God` (`OLV`), `Nazirite set apart to God` (`ODV`), harmonized with `NUM 6`.
- **`13:15` `אוֹתָךְ` (`Sp2fs` pausal `2ms` mis-tag):** Rendered masculine singular across all tiers (`you [ms.]` in `OAV`, confirmed by `לְפָנֶיךָ` and Swete LXX `[B]` `σε`); mis-tag explicitly documented in `exegetical_note`.
- **`13:18` `פֶּלִאי` (`H6383`):** Accurately rendered `wonderful [beyond-understanding]` (`OAV`), `wonderful` (`OLV`), `beyond understanding` (`ODV`), with wordplay linked to `וּמַפְלִא` (`13:19`).
- **`15:16` `חֲמוֹר חֲמֹרָתָיִם` (`H2543` / `H2565`):** Crisp paronomasia preserved in all tiers (*“a heap, two heaps [a donkey-load, two loads]”* / *“donkey-loads, mound upon double mound”* / *“by the donkey-load—piles upon piles”*); Swete LXX `[B]` `ἐξαλείφων ἐξήλειψα αὐτούς` verified verbatim.
- **`15:19` `מִמֶּנּוּ` (`Sp1cp` mis-tag for `3ms`):** Correctly rendered `from it` (`OAV`/`OLV`) / `out of it` (`ODV`), matching `הַמַּכְתֵּשׁ` and Swete LXX `[B]` `ἐξ αὐτοῦ`.
- **`16:5–30` `סַרְנֵי פְלִשְׁתִּים` (`H5633`, `7×`):** Consistently locked to `lords [rulers] of [the] Philistines` (`OAV`), `lords of the Philistines` (`OLV`), `rulers of the Philistines` (`ODV`).
- **`16:13–14` Swete LXX (`B`) loom-pin *homoioteleuton* plus:** Both Greek citations checked character-for-character against `data/ot/JDG/ch_16.json` `lxx_text` and verified verbatim; main tiers remain strictly faithful to MT without silent interpolation.
- **`16:25`–`16:28` Swete LXX (`B`) variants verified verbatim:** `καὶ ἐράπιζον αὐτόν` (`16:25`), `ὡς ἑπτακόσιοι ἄνδρες καὶ γυναῖκες` (`16:27`), `Σαψψὼν` orthographical slip (`16:28`).

### 3.3 *Ketiv/Qere* Hard Lock (`Judg.xml` Verified)
| Ref | *Ketiv* | *Qere* (followed in tiers) | Verified `Judg.xml` | Note Names Both `Ketiv` & `Qere` |
|---|---|---|---|---|
| `13:17` | `דבריך` | `דְבָרְךָ` (`your word`) | YES | YES |
| `16:18` | `לה` | `לִי` (`to me`) | YES | YES |
| `16:21` | `האסירים` | `הָאֲסוּרִים` (`house of the bound / prison`) | YES | YES |
| `16:25` (#1) | `טוב` | `כְּטוֹב` (`when their heart was...`) | YES | YES |
| `16:25` (#2) | `האסירים` | `הָאֲסוּרִים` (`house of the bound / prison`) | YES | YES |
| `16:26` | `והימשני` | `וַהֲמִשֵׁנִי` (`let me feel`) | YES | YES |

### 3.4 Qumran / DSS Bounds Check
- Verified **zero** Qumran Judges fragments cited as extant anywhere in `JDG 13–16` (`13:1, 14:1, 15:1, 16:1` chapter-audit notes all accurately state that zero confirmed Qumran Judges fragments survive for these chapters).

### 3.5 Accent-Stripped Swete LXX (`B`) Philistine Rendering Check
| Ch | MT `H6430` | Swete LXX (`B`) `Φυλιστιείμ` | Swete LXX (`B`) `ἀλλόφυλοι` | Note |
|---:|---:|---:|---:|---|
| `13` | `2` | `2` | `0` | Exact (`13:1, 5`) |
| `14` | `5` | `1` (`14:2`) | `4` (`14:1, 3, 4`) | Exact (`14:4` has `2×` MT, `1×` LXX) |
| `15` | `9` | `0` | **`10`** | **`15:10` adds explicit `οἱ ἀλλόφυλοι` — fixed in `15:1` note!** |
| `16` | `13` | `0` | `13` | Exact |

---

## 4. Itemized Surgical Edits Applied

| # | Ref | Field | Before | After | Rationale |
|---:|---|---|---|---|---|
| 1 | `13:5` | `exegetical_note` | `...(‘and bearing / about to bear,’ matching Gen 16:11).` | `...(‘and bearing / about to bear,’ matching Gen 16:11; here functioning prospectively after v. 3’s ‘you shall conceive,’ which OLV/ODV express directly in the future tense).` | Transparently bridges `OAV` (`[are] pregnant`) and `OLV`/`ODV` prospective future phrasing after `13:3` `וְהָרִית`. |
| 2 | `14:18` | `dynamic` (line 6/6) | `you would never have guessed my riddle now.` | `you would never have solved my riddle.` | Removes unmotivated trailing filler `now` (introduced only to force a rhyme with `cow` on line 5; has zero Hebrew counterpart and clashes with counterfactual past `would never have`). Preserves exact `6`-line lock. |
| 3 | `14:18` | `exegetical_note` | `Rare poetic noun חֶרֶס (H2775, ‘sun,’ compare Job 9:7; Judg 8:13)` | `Rare poetic noun חֶרֶס (H2775, ‘sun,’ Job 9:7; compare the place-name Heres in Judg 8:13)` | Verified `JDG 8:13` (`מַלְמַעֲלֵה הֶחָרֶס`) is the place-name *Ascent of Heres*, not an explicit occurrence of the noun *sun*. |
| 4 | `15:1` | `exegetical_note` | `Note Swete LXX (B) renders פְּלִשְׁתִּים exclusively as ἀλλόφυλοι throughout ch. 15 (9×; Φυλιστιείμ = 0×).` | `Note Swete LXX (B) renders all 9× MT פְּלִשְׁתִּים exclusively as ἀλλόφυλοι throughout ch. 15 (plus 1 explicit-subject addition οἱ ἀλλόφυλοι in v. 10 = 10× total; Φυλιστιείμ = 0×).` | **Factual count correction:** verified `data/ot/JDG/ch_15.json` contains `10` occurrences of `ἀλλόφυλοι` (`9×` corresponding to MT + `1×` added subject in `15:10`). |
| 5 | `16:5` | `exegetical_note` | `Each ruler pledges 1,100 silver shekels (5,500 total—a fortune matching Micah’s silver sum in 17:2).` | `Each ruler pledges 1,100 pieces of silver (matching the exact 1,100-piece sum in Micah’s story at 17:2; totaling 5,500 across the five pentapolis lords).` | **Factual cross-reference correction:** verified `data/ot/JDG/ch_17.json` `17:2` reads `אֶלֶף וּמֵאָה הַכֶּסֶף` (`1,100` pieces total, matching *each* ruler’s pledge, NOT `5,500`). |
| 6 | `16:26` | `dynamic` | `Samson said to the young attendant leading him by the hand, “Guide me so I can feel the pillars that support the temple, and let me lean against them.”` | `Samson said to the young attendant holding him by the hand, “Let me be, and let me feel the pillars that support the temple so I can lean against them.”` | Fidelity fix: Hebrew `הַנִּיחָה אוֹתִי` (`נוּחַ` Hiphil imperative) means *leave me / let me be / release me*, not *guide me*. Also aligns `הַמַּחֲזִיק בְּיָדוֹ` (*holding him by the hand*) more closely with MT. |

---

## 5. Non-Edited Observations Passed to Pass 2B / Pass 3
- **`14:17` `ODV`** renders `שִׁבְעַת הַיָּמִים` as *“the remaining days of the seven-day feast”* (minor chronological smoothing after `14:15` *“On the seventh day”*); `OAV`/`OLV` remain strictly literal. Pass 2B may keep or tighten.
- **`15:5` `ODV`** reflects Swete LXX (`B`) `ἀμπελῶνος καὶ ἐλαίας` (*“vineyards and olive groves”*) for MT `כֶּרֶם זָיִת` (*“olive orchards”*), transparently noted in `exegetical_note`.
- **`16:28` `H3069` & `16:23–24` Dagon** are rock-solid and ready for Pass 2B literary polish & Pass 3 blind back-translation.
- **`auditor_model`** remains `""` on all four files (`ch_13.json` – `ch_16.json`) pending Pass 3 completion.
