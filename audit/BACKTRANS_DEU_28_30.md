# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Audit — Deuteronomy 28–30 (`DEU 28–30`)

**Auditor Role:** Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Auditor  
**Scope:** `DEU 28–30` — **117 verses**, **1,759 WLC/OSHB tokens** (`ch_28`: 69 vv / 994 tok; `ch_29`: 28 vv / 439 tok; `ch_30`: 20 vv / 326 tok)  
**Stage 1 Blind Scratch File:** [stage1_blind_deu_28_30.md](<local-path>) (generated strictly from `OLV` and `ODV` only, prior to inspecting Hebrew WLC, `OAV`, `exegetical_note`, briefs, glossary, or prior audit reports)  
**Files Audited, Surgically Refined & Stamped:**
- [ch_28.json](json/ot/DEU/ch_28.json) (6 surgical `OLV` edits + `auditor_model` stamp)
- [ch_29.json](json/ot/DEU/ch_29.json) (2 surgical `OLV` edits + `auditor_model` stamp)
- [ch_30.json](json/ot/DEU/ch_30.json) (2 `OLV` edits + 1 `ODV` edit + `auditor_model` stamp)  
**Total Surgical Pass 3 Edits Applied:** **11** (10 `OLV`, 1 `ODV`; 0 `OAV` or `exegetical_note` altered — preserving all Pass 2A & 2B fixes verbatim)  
**Final `auditor_model` Stamp (all 3 chapters):**  
`"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Executive Summary & Automated Verification Gate Results

| Chapter | Verses | Tokens | `H3068` (`src` / `OAV` / `OLV` / `ODV`) | `LORD` | Poetry / `\n` | ASCII Quotes | Stray Italics | `ODV` `shall` / Contr. | `OLV`/`ODV` `[...]` | `check_curly_balance` | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 28`** | 69 | 994 | **41 / 41 / 41 / 41** | 0 | 0 / 0 | 0 | 0 | 0 / 0 | 0 | `[] / [] / []` | **0 errors, 0 warnings** |
| **`DEU 29`** | 28 | 439 | **19 / 19 / 19 / 19** | 0 | 0 / 0 | 0 | 0 | 0 / 0 | 0 | `[] / [] / []` | **0 errors, 0 warnings** |
| **`DEU 30`** | 20 | 326 | **18 / 18 / 18 / 18** | 0 | 0 / 0 | 0 | 0 | 0 / 0 | 0 | `[] / [] / []` | **0 errors, 0 warnings** |
| **TOTAL** | **117** | **1,759** | **78 / 78 / 78 / 78** | **0** | **0 / 0** | **0** | **0** | **0 / 0** | **0** | **100% balanced** | **0 errors, 0 warnings** |

**Word-Count Ratios on 3-Token Verses:**
- `DEU 28:5` (3 tok): `OAV` `3.33` | `OLV` `3.33` | `ODV` `3.00` (PASS)
- `DEU 28:17` (3 tok): `OAV` `3.33` | `OLV` `3.33` | `ODV` `3.00` (PASS)

---

## 2. Two-Stage Blind Reconciliation — 11 Surgical Fixes Applied

Every edit below originated from a blind Stage 1 flag reconstructed solely from `OLV` and `ODV`, then verified against the WLC/OSHB Hebrew text in Stage 2:

| # | Ref | Tier | Stage 1 Blind Flag | WLC Source Verification | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | `28:30` | `OLV` | `OLV` “taste its fruit” loses *ḥll* nuance vs `ODV` “even begin to enjoy its fruit” | `תְחַלְּלֶּנּוּ` (`H2490c` Piel *ḥll* III: put to common use / deconsecrate for ordinary harvest enjoyment, `Lev 19:23–25; Deut 20:6`) | `though you plant a vineyard, you shall never taste its fruit.` | `though you plant a vineyard, you shall never claim its fruit for common use.` |
| 2 | `28:40` | `OLV` | “Olive groves” / “fall unharvested” slightly alters `זֵיתִים` + `יִשַּׁל` | `זֵיתִים` (`H2132` pl. olive trees); `יִשַּׁל` (`H5394` drop off) | `Olive groves shall stand throughout your borders, yet no oil shall touch your skin, for the olives shall fall unharvested.` | `Olive trees shall stand throughout your borders, yet no oil shall touch your skin, for the olives shall drop from the trees.` |
| 3 | `28:52` | `OLV` | **Number/referent drift:** `OLV` flips from singular “It” (`28:51`) to plural “They” (`28:52`) | Doubled Hiphil weqatal `וְהֵצַר` (`HVhq3ms`, 3ms = the nation of `28:49–51`; matches `OAV` “it shall besiege”) | `They shall hem you in behind every town gate ... indeed, they shall lay siege to every town` | `It shall hem you in behind every town gate ... indeed, it shall lay siege to every town` |
| 4 | `28:58` | `OLV` | **Negation-scope ambiguity:** “fail to perform ..., holding in reverence” can invert `לְיִרְאָה` | `אִם־לֹא תִשְׁמֹר לַעֲשׂוֹת ... לְיִרְאָה` (infinitive purpose/consequence governed by negated conditional) | `If you fail to perform diligently every word of this law inscribed in this scroll, holding in reverence this glorious and awesome name—Yahweh your God—` | `If you do not perform diligently every word of this law inscribed in this scroll, so as to revere this glorious and awesome name—Yahweh your God—` |
| 5 | `28:63` | `OLV` | “crossing into” adds “crossing”; “shatter” skews `לְהַאֲבִיד` | `בָא` (`H935` enter, NOT `עָבַר` cross); `לְהַאֲבִיד ... וּלְהַשְׁמִיד` (ruin/cause to perish & wipe out/destroy) | `to shatter and destroy you; you shall be torn from the soil you are crossing into to possess.` | `to ruin and wipe you out; you shall be torn from the soil you are entering to possess.` |
| 6 | `28:66` | `OLV` | Tautological phrasing “dangle suspended” | Single participle `תְּלֻאִים` (`H8511` hanging/suspended) | `Your very life shall dangle suspended before you;` | `Your very life shall hang suspended before you;` |
| 7 | `29:23` | `OLV` | Register shift `shall witness` (`29:21`) → `will ask` (`29:23`) in single suspended sentence | `וְאָמְרוּ כָל־הַגּוֹיִם` resumes `29:21` `וְאָמַר ... וְרָאוּ` | `all the nations will ask, “Why has Yahweh done this to this land?` | `all the nations shall ask, “Why has Yahweh done this to this land?` |
| 8 | `29:24` | `OLV` | Register shift matching `29:23` within `29:21–24` arc | `וְאָמְרוּ` (weqatal sequence continuing `29:23`) | `Then the reply will come, “Because they deserted the covenant` | `Then the reply shall come, “Because they deserted the covenant` |
| 9 | `30:2` | `ODV` | Mild pleonasm “wholeheartedly—with all your heart and all your being” | `בְּכָל־לְבָבְךָ וּבְכָל־נַפְשֶׁךָ` (single twin-organ phrase) | `and obey him wholeheartedly—with all your heart and all your being—in everything I am commanding you today,` | `and obey him with all your heart and all your being in everything I am commanding you today,` |
| 10 | `30:6` | `OLV` | “moving you to love” softens purpose/result force of `לְאַהֲבָה` | `לְאַהֲבָה ... לְמַעַן חַיֶּיךָ` (purpose/result infinitive following divine circumcision of the heart) | `moving you to love Yahweh your God with your whole heart and your whole soul, so that you may truly live.` | `so that you will love Yahweh your God with your whole heart and your whole soul, and truly live.` |
| 11 | `30:11` | `OLV` | Near-synonymous pair “beyond your reach” / “far removed” flattens `נִפְלֵאת` vs `רְחֹקָה` | `לֹא־נִפְלֵאת` (`H6381` too wondrous/difficult) vs `לֹא רְחֹקָה` (`H7350` distant/far off) | `is neither beyond your reach nor far removed from you.` | `is neither too hard for you to grasp nor far removed from you.` |

---

## 3. Notable Stage 1 Blind Flags Confirmed Faithful to MT (No Edit Needed)

- **`28:2` (`OLV` “because” vs `ODV` “when”):** Faithful dual coverage of causal/temporal `כִּי` (`H3588`; `OAV` has `because [when]`).
- **`28:20` (“in abandoning me”):** Confirmed exact 1cs suffix in WLC MT `עֲזַבְתָּנִי` (`HVqp2ms/Sp1cs/H5800`).
- **`28:26` (`OLV` sg. “fallen body” vs `ODV` pl. “corpses”):** MT `נִבְלָתְךָ` is grammatically singular collective; both tiers accurate.
- **`28:36` (`OLV` “yourself” vs `ODV` “yourselves”):** MT `עָלֶיךָ` is 2ms collective; `OLV` tracks singular grammar, `ODV` uses idiomatic collective plural.
- **`28:68` (“of which I told you”):** Confirmed 1cs `אָמַרְתִּי` in WLC MT.
- **`29:4` (“I led you” / “clothes” + “sandal”):** Confirmed exact MT 1cs `וָאוֹלֵךְ` + pl. `שַׂלְמֹתֵיכֶם` + sg. `וְנַעַלְךָ`.
- **`29:6` (“you came” → “against us ... we struck”):** Confirmed authentic Deuteronomic pronoun shift (`וַתָּבֹאוּ ... לִקְרָאתֵנוּ ... וַנַּכֵּם`).
- **`29:15` (“we dwelt ... we marched ... you journeyed”):** Confirmed authentic MT shift (`יָשַׁבְנוּ ... עָבַרְנוּ ... עֲבַרְתֶּם`).
- **`29:21–22` (suspended `and declare—` frame):** Preserved as faithful structural reflection of MT anacoluthon (`וְאָמַר הַדּוֹר ... וְרָאוּ` [v.22] `וְאָמְרוּ כָל־הַגּוֹיִם` [v.23]), harmonized via `shall ask`/`shall come` in `29:23–24`.
- **`30:18` (2mp shift after 2ms `30:17`):** Confirmed exact MT shift (`וְנִדַּחְתָּ` 2ms → `לָכֶם ... תֹּאבֵדוּן` 2mp).

---

## 4. Hard-Lock & Final Sign-Off Matrix

| Hard Lock | Verification Result | Status |
| :--- | :--- | :---: |
| **`H3068` Exact Counts (`78/78/78`)** | `ch_28`: `41/41/41/41`; `ch_29`: `19/19/19/19`; `ch_30`: `18/18/18/18`; `0` `LORD` | **PASS** |
| **3 *Ketiv/Qere* Locks** | `28:27` (`tumors` + K/Q note); `28:30` (`lie with her`/`sleep with her` + K/Q note); `29:22` (`Zeboiim` + K/Q note) | **PASS** |
| **`28:5, 17` 3-Token Ratios** | Both `OAV 3.33 / OLV 3.33 / ODV 3.00` (inside `[0.85, 4.20]`) | **PASS** |
| **`28:32` `H410` Idiom** | `power` (`OAV`/`OLV`), `powerless` (`ODV`) | **PASS** |
| **`28:69` Empty Swete LXX Colophon** | `has_lxx_text: false` in source; accurate offset note preserved | **PASS** |
| **`29:19, 26` `HTa` → `H639`** | `anger` across all 3 tiers | **PASS** |
| **`29:28` 11 *Puncta Extraordinaria* Note** | Notes both classical 11 and digitally encoded 10 `U+05C4` | **PASS** |
| **`30:1` vs `30:3` Lexical Contrast** | `30:1` `banished` (`OLV`) / `driven` (`ODV`) vs `30:3` `scattered` (`OLV`/`ODV`) | **PASS** |
| **`30:6` Heart Circumcision** | `circumcise your [sg.] heart` (`OAV`), `circumcise your heart` (`OLV`), `circumcise your hearts` (`ODV`) | **PASS** |
| **`30:17` Singular *yourself*** | `yourself` intact in both `OLV` and `ODV` | **PASS** |
| **Prose / Poetry Lock** | `is_poetry: false` & `0` `\n` on all `117 / 117` verses | **PASS** |
| **Boundary Integrity** | Only `DEU/ch_28..30.json`, `stage1_blind_deu_28_30.md`, and `BACKTRANS_DEU_28_30.md` written/edited | **PASS** |

---

## 5. Sign-Off

**Deuteronomy 28–30 (`DEU 28–30`, 117 verses) is SIGNED OFF as publication-ready.**  
All three chapters pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**, 100% balanced curly quotes, zero charter violations, verified hard locks, and stamped `auditor_model`.
