# Pass 2A Fidelity & Lexical Audit Report — Judges 1–5 (`JDG 1–5`)

> **Auditor Role:** Pass 2A Fidelity & Lexical Auditor (adversarial Old Testament Hebrew/LXX/DSS audit)
> **Scope:** `json/ot/JDG/ch_01.json` through `ch_05.json` (`5` chapters, `145` verses, `2,159` WLC tokens)
> **Governance:** `CHARTER.md` v2.0, `data\ot\JDG\brief_JDG.md`, and `data\ot\glossary_historical.json` (`183` locked entries)
> **Stamp Rule:** `auditor_model` deliberately left `""` across all 5 chapter JSONs (reserved strictly for Pass 3).
> **Final Gate Status:** **PASS — `0` errors, `0` warnings** across all 5 chapters (`export_bible.audit_ot_chapter`).

---

## 1. Per-Chapter Quantitative Verification Summary

| Ch | Verses | WLC Tokens | `is_poetry` (prose / poetic) | Poetic Lines (`OAV`/`OLV`/`ODV`) | `H3068` (`src`/`OAV`/`OLV`/`ODV`) | `H430` (`God` / `gods`) | K/Q (v/p) | Ratio Range `[0.85, 4.20]` | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---|---:|---:|---|---:|---|---|---|
| 1 | 36 | 529 | 36 / 0 | 0 | 5 / 5 / 5 / 5 | 1 (1 / 0) | 1/1 (`1:27`) | `[0.89, 3.00]` | `0 err / 0 warn` | `""` |
| 2 | 23 | 363 | 23 / 0 | 0 | 23 / 23 / 23 / 23 | 6 (1 / 5) | 0/0 | `[1.19, 2.85]` | `0 err / 0 warn` | `""` |
| 3 | 31 | 481 | 31 / 0 | 0 | 15 / 15 / 15 / 15 | 3 (2 / 1) | 0/0 | `[1.06, 2.60]` | `0 err / 0 warn` | `""` |
| 4 | 24 | 422 | 24 / 0 | 0 | 8 / 8 / 8 / 8 | 2 (2 / 0) | 1/1 (`4:11`) | `[1.09, 2.44]` | `0 err / 0 warn` | `""` |
| 5 | 31 | 364 | 1 / 30 | **101 / 101 / 101** | 14 / 14 / 14 / 14 | 3 (2 / 1) | 0/0 | `[1.25, 2.71]` | `0 err / 0 warn` | `""` |
| **Total** | **145** | **2,159** | **115 / 30** | **101 / 101 / 101** | **65 / 65 / 65 / 65** | **15 (8 / 7)** | **2/2** | **`[0.89, 3.00]`** | **`0 err / 0 warn`** | **`""` (all 5)** |

### Charter Hygiene & Formatting Gate (`JDG 1–5`)
- **All-caps `LORD` in main tiers:** `0`
- **Single `[...]` brackets inside `OLV` / `ODV`:** `0`
- **Straight ASCII quotes (`'` / `"`):** `0` across all `OAV`, `OLV`, `ODV`, and `exegetical_note` fields
- **Chapter-wide curly quote balance & nesting:** 100% balanced across all 5 chapters × 3 tiers:
  - Ch 1: `“=8/”=8`, `‘=0/’=0`
  - Ch 2: `“=2/”=2`, `‘=2/’=2` (multi-verse speech spanning `2:1–3` and `2:20–21`)
  - Ch 3: `“=5/”=5`, `‘=0/’=0`
  - Ch 4: `“=8/”=8` (`ODV` `10/10`), `‘=3/’=3` (nested oracle `4:6–7`)
  - Ch 5: `“=1/”=1`, `‘=4/’=4` (outer song `5:2–31`, nested quotes `5:23`, `5:28`, `5:30`)
- **Stray markdown (`*`, `_`, `` ` ``) in `exegetical_note`:** `0`
- **`shall` or contractions in `ODV`:** `0`
- **Internal filenames / raw JSON keys (`brief_JDG`, `has_lxx_text`, `is_paragraph_start`, `is_poetry`, `ch_XX.json`, `Judg.xml`, `morphhb`, `export_bible`, glossary filenames) in public notes:** `0`
- **Swete LXX digitized OCR glitches echoed in notes:** `0` (verified absence of `ἄυδρας`, `ἂρχων`, `Ἰσρηὰλ`, `Γοθονιὴν`, `Ἰσρδάνου`, `Βρὰκ`, `θυγατἐρας`, `Εῖς`; `3:31` note prints corrected `χ᾽ ἄνδρας`).
- **Pericope coverage:** Complete, contiguous, zero gaps/overlaps (`1..36`, `1..23`, `1..31`, `1..24`, `1..31`).
- **Verified `Token #N` citations in `exegetical_note`:** All `27` explicit token-index references checked programmatically against `data/ot/JDG/ch_01..05.json` — **100% exact**.
- **Verified Greek citations in `exegetical_note`:** Cross-checked programmatically against `lxx_text` across all `145` verses — **0** hallucinated Greek strings.

---

## 2. Surgical Edits Applied (`4` edits across `2` files)

Chapters `ch_01.json`, `ch_02.json`, and `ch_04.json` passed full token-by-token philological, morphological, K/Q, Divine Name, LXX, and Charter inspection with **zero defects** and were left untouched. Four genuine, source-verified surgical edits were applied to `ch_03.json` and `ch_05.json`:

| # | File | Verse & Field | Before | After | Source-Verified Rationale |
|---:|---|---|---|---|---|
| 1 | `ch_03.json` | `3:16` `literary` (`OLV`) | `...a two-edged dagger a cubit long...` | `...a two-edged dagger a short cubit long...` | Preserves hapax **`גֹּמֶד`** (`H1574`, BDB *short cubit*, ~15–18 in., elbow to clenched knuckles; Swete LXX `B` `σπιθαμῆς`, *span*) distinctly from standard `אַמָּה` (*cubit*). Aligns `OLV` with `OAV` (`a short-cubit [gomed]`). |
| 2 | `ch_05.json` | `5:1` `exegetical_note` | `...survive strictly in chapters 6, 8–9, 19, and 21).` | `...survive strictly in chapters 6, 8 [8:1 frag./disputed], 9, 19, and 21).` | Aligns DSS extant-bounds statement verbatim with `brief_JDG.md` §6 (`1Q6` at `8:1` is fragmentary/disputed). |
| 3 | `ch_05.json` | `5:13` `literary` (`OLV`) & `dynamic` (`ODV`) | `OLV`: `Then down marched the remnant of the nobles—the people;`<br>`ODV`: `Then the surviving faithful marched down with the nobles;` | `OLV`: `Then down marched the remnant to the nobles—the people;`<br>`ODV`: `Then the remnant of the people marched down with the nobles;` | MT reads **`שָׂרִיד לְאַדִּירִים עָם`** (preposition **`לְ`**, *to/for/over*, NOT construct *of the nobles*). `ODV` previously inserted unmotivated theological word *faithful* and dropped *עָם* (*people*). |
| 4 | `ch_05.json` | `5:14` `analytical` (`OAV`) | `...of a muster-scribe.` | `...of a scribe [muster-officer].` | Strict `OAV` transparency: Hebrew **`סֹפֵר`** literally denotes *scribe*; brackets mark the contextual military role `[muster-officer]`. |

---

## 3. Pass 2A Verification Checklist Breakdown

### 3.1 OSHB Morphological Overrides & Lexical Traps
| Ref | Token / Form | OSHB Tag / Trap | Verified Rendering Across Tiers | Status |
|---|---|---|---|---|
| `1:13` | `#8` `מִמֶּנּוּ` | Mis-tagged `HR/Sp1cp` (*from us*) | Comparative `3ms` (*younger than he*, matching `3:9` `HR/Sp3ms`) | **PASS** |
| `1:14` | `#15` `לָּךְ` | Genuine `HR/Sp2fs` | Feminine singular (Caleb → Achsah); `2fs` documented in note | **PASS** |
| `2:14` | `#2` `אַף` | Mis-tagged `HTa` (particle) | `H639` noun **`anger`** (`וַיִּחַר־אַף יְהוָה`) | **PASS** |
| `2:20` | `#2` `אַף` | Mis-tagged `HTa` (particle) | `H639` noun **`anger`** | **PASS** |
| `3:8` | `#2` `אַף` | Mis-tagged `HTa` (particle) | `H639` noun **`anger`** | **PASS** |
| `4:9` | `#4` `עִמָּךְ` | Mis-tagged `HR/Sp2fs` | Pausal **`2ms`** (Deborah → Barak); masculine singular confirmed by `תִּפְאַרְתְּךָ` & `אַתָּה` | **PASS** |
| `4:20` | `#3` `עֲמֹד` | `HVqv2ms` addressed to Jael | Imperative *Stand*; classical Hebrew urgent command nuance documented in note | **PASS** |
| `4:21` | `#23` `וַיָּעַף` | Tagged `H5774` (*fly/hover*) | `H5888` *exhausted / grew-faint* (LXX `B` `ἐξεστὼς ἐσκοτώθη`); zero avian reading | **PASS** |
| `5:13` | `#2, #7` `יְרַד` | Glossed *scrape out* (`H7287b`) | *marched down* (`יָרַד`, LXX `B` `κατέβη`), noting `רָדָה I` (*had dominion*) in `OAV`/note | **PASS** |
| `5:17` | `#7` `יָגוּר` | Glossed *dread* (`H1481c`) | `H1481a` *sojourn / linger* (LXX `B` `παροικεῖ`) | **PASS** |
| `5:19–20` | `נִלְחָמוּ` / `נִלְחֲמוּ` (4×) | Glossed *use as food; eat* | `H3898b` *fought / waged war* | **PASS** |
| `5:26` | `#3` `תִּשְׁלַחְנָה` | `3fp` tag on sg. fem. `יָדָהּ` | Archaic `3fs` energic `-nâ` *she stretched out*; documented in note | **PASS** |
| `5:26, 30` | `רֹאשׁוֹ` / `לְרֹאשׁ` | Glossed proper name *Rôsh* | `H7218` *head* | **PASS** |
| `5:29` | `#3` `תַּעֲנֶינָּה` | Glossed *dwell* | `H6030a` *answer her* | **PASS** |
| `5:29` | `#4` `אַף` | **Genuine** `HTa` (`H637`) | *indeed, she herself* (correctly distinguished from `2:14, 20; 3:8`) | **PASS** |
| `5:30` | `#3` `יְחַלְּקוּ` | Glossed *be smooth* | `H2505b` *divide / apportion* | **PASS** |

### 3.2 Narrative & Theological Highlights (`JDG 1–4`)
- **`1:19, 27, 35` Swete LXX (B):** Accurately notes `Ῥηχάβ` (misreading `רֶכֶב`), `Σκυθῶν πόλις` (*Scythopolis*) & `τὰ περίοικα αὐτῆς`, and `ἐν τῷ ὄρει τῷ ὀστρακώδει... ἄρκοι... ἀλώπηκες`.
- **`2:1–5` Bochim:** Angel-theophany first-person shift preserved; Swete `B` expansion to Bethel & `Τάδε λέγει Κύριος` noted.
- **`2:16–19` `שֹׁפְטִים`:** Kept locked as *judges* across tiers with deliverer/chieftain nuance documented at `2:16`.
- **`3:3` `סַרְנֵי פְלִשְׁתִּים`:** Matches `glossary_historical.json` `H5633` (`OAV` `lords [rulers]`, `OLV` `lords`, `ODV` `rulers`); notes Swete `B` `ἀλλοφύλων`.
- **`3:15–16` Ehud:** Left-handed Benjaminite wordplay (*son of the right hand* / *restricted in his right hand*) + Swete `B` `ἀμφοτεροδέξιον` noted; `3:16` `גֹּמֶד` tightened in `OLV` to *a short cubit long*.
- **`3:22` `הַפַּרְשְׁדֹנָה`:** Both anatomical (*refuse/waste/bowels*, primary tiers) and spatial/Akkadian *parašdinnu* options documented neutrally; Swete `B` omission noted.
- **`3:30–31` Shamgar:** Swete `B` plus at `3:30` noted; `3:31` clean `χ᾽ ἄνδρας` (OCR glitch `ἄυδρας` NOT reproduced).

### 3.3 Song of Deborah Cruces & Exact 101-Line Cola Lock (`JDG 5:2–31`)
- **Flag check:** `ch_01..04` (`114` vv) and `5:1` (`1` v) ALL `is_poetry: false` with `0` `\n`; `5:2–31` (`30` vv) ALL `is_poetry: true`.
- **Exact line counts verified against `brief_JDG.md` §4.2 (`OAV = OLV = ODV`):**
  `5:2` (3), `5:3` (4), `5:4` (5), `5:5` (2), `5:6` (4), `5:7` (3), `5:8` (4), `5:9` (3), `5:10` (3), `5:11` (4), `5:12` (4), `5:13` (2), `5:14` (4), `5:15` (5), `5:16` (4), `5:17` (4), `5:18` (2), `5:19` (4), `5:20` (2), `5:21` (3), `5:22` (2), `5:23` (4), `5:24` (3), `5:25` (2), `5:26` (4), `5:27` (3), `5:28` (4), `5:29` (2), `5:30` (5), `5:31` (3 — bicolon + prose colophon) = **`101` lines total**.
- **Key archaic cruces:**
  - `5:2` `בִּפְרֹעַ פְּרָעוֹת`: Both *locks hung loose* (primary tiers) and *leaders took command* (`OAV` bracket + note), plus Swete `B` `Ἀπεκαλύφθη ἀποκάλυμμα` & slip `ἀκουσιασθῆναι`.
  - `5:5` `זֶה סִינַי`: Rendered *the One of Sinai* (`OAV`: `this [One of] Sinai`); `נָזְלוּ` (*flowed/melted* vs *quaked*) and Swete `B` `Κυρίου Ἐλωεί` documented.
  - `5:7, 11` `פְּרָזוֹן`: *villagers / rural folk / village life*; Swete `B` `δυνατοί` (`5:7`) and `αὔξησον` (`5:11`) documented.
  - `5:8` `אֱלֹהִים חֲדָשִׁים`: Strictly lowercase foreign **`gods`** across all three tiers (`H430`).
  - `5:11` `מְחַצְצִים`: *singers / musicians* (primary tiers, matching Swete `B` `ἀνακρουομένων`), with *archers* and *water-dividers* documented neutrally.
  - `5:20` Stars: Concrete storm-warfare imagery preserved (*from their courses/highways/heavenly paths*).
  - `5:24–27` Jael: Exact domestic-tool & lethal-blow sequence; `5:27` collapse preserved without flattening prose (`4:21`) into poetry (`5:27`).
  - `5:30` `רַחַם רַחֲמָתַיִם`: Candidly rendered (*a womb, two wombs* in `OAV`/`OLV`, *a captive woman or two* in `ODV`); Swete `B` euphemism `οἰκτείρμων οἰκτειρήσει` noted.

### 3.4 *Ketiv/Qere* Hard Lock (`2/2`)
Verified directly against `sources/morphhb/wlc/Judg.xml`:
1. **`1:27`:** *Ketiv* `ישב` (`yōšēb`) vs ***Qere* `יֹשְׁבֵי`** (`yōšĕbê`, *inhabitants of Dor*) — main tiers follow *Qere*; both cited explicitly in `exegetical_note`; Swete `B` `τὸν κατοικοῦντας` noted.
2. **`4:11`:** *Ketiv* `בצענים` vs ***Qere* `בְּצַעֲנַנִּים`** (*in Zaanannim*) — main tiers follow *Qere*; both cited explicitly in `exegetical_note`; Swete `B` `πλεονεκτούντων` noted.

### 3.5 Strict Qumran / DSS Bounds
- Zero Qumran `JDG` fragments cited as extant anywhere in `JDG 1–5`.
- Notes at `1:1`, `2:1`, `3:1`, `4:1`, and `5:1` explicitly confirm zero extant Qumran Judges witness in chapters 1–5; `5:1` (tightened in Edit #2) accurately lists `1Q6`, `4Q49`, and `4Q50` bounds as strictly `chapters 6, 8 [8:1 frag./disputed], 9, 19, and 21`.

---

## 4. Boundaries & Handoff
- Modified files: `json/ot/JDG/ch_03.json`, `json/ot/JDG/ch_05.json`.
- Audit report written: `audit/OT_JDG_01_05_fidelity_audit.md`.
- Untouched as instructed: `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS`, `JDG/ch_06..21.json`, `1SA`, `data/nt/`, `translations/nt/`, and `auditor_model` (`""` in all 5 chapters).
- Ready for **Pass 2B / Pass 3** poetic cadence, blind back-translation, and final stamp.
