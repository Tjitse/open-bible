# Wave N3 Pass 3 — Two-Stage Blind Back-Translation Audit Report: Numbers 25–30

**Corpus:** Open Bible Clean-Room Old Testament — Numbers 25–30 (`ch_25.json`–`ch_30.json`, 6 chapters, 194 verses, 2,256 WLC/OSHB tokens)  
**Governance:** [CHARTER.md](CHARTER.md) v2.0 (§5 Old Testament Governance), [glossary_pentateuch.json](data/ot/glossary_pentateuch.json) (146 locked entries — untouched), [brief_25_36.md](data/ot/NUM/brief_25_36.md), [OT_NUM_25_30_fidelity_audit.md](audit/OT_NUM_25_30_fidelity_audit.md), [OT_NUM_25_30_literary_audit.md](audit/OT_NUM_25_30_literary_audit.md)  
**Audit Date:** 2026-12-29  
**Protocol:** Strict Two-Stage Blind Back-Translation (Stage 1 extracted **ONLY `OLV`/`ODV`** English strings for all 194 verses and locked blind notes *before* reading any WLC Hebrew, `OAV`, `exegetical_note`, glossary, brief, or prior audits; Stage 2 performed adversarial comparison against WLC Hebrew, `OAV`, Swete LXX, SP, verified DSS bounds, `LEV 23`, and `EXO 6:20`).  
**`auditor_model` Stamp (ALL 6 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
**Final Pipeline Status:** `export_bible.audit_ot_chapter('NUM', ch, src, tr)` = **`0 errors, 0 warnings`** on ALL 6 chapters (`25–30`).  
**Total Surgical Edits Applied:** **8 content edits** across **3 files** (`ch_25.json`: 5; `ch_26.json`: 1; `ch_27.json`: 2) + **6 `auditor_model` stamps** (`ch_25.json`–`ch_30.json`) = **14 field replacements total**.

---

## 1. Per-Chapter Gate Verification Summary

| Chapter | Verses | WLC Tokens | `H3068` (`src/OAV/OLV/ODV`) | K/Q Pairs | `audit_ot_chapter` | Bad Ratios | Quote / ASCII / MD / `[...]` / `LORD` / `ODV shall` | `is_poetry` / `\n` | Content Edits | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 25`** | 19 | 232 | **6 / 6 / 6 / 6** | 0 | **0 err, 0 warn** | 0 | 0 | 0 / 0 | **5** | Stamped |
| **`NUM 26`** | 65 | 674 | **6 / 6 / 6 / 6** | **1** (`26:9`) | **0 err, 0 warn** | 0 | 0 | 0 / 0 | **1** | Stamped |
| **`NUM 27`** | 23 | 319 | **12 / 12 / 12 / 12** | 0 | **0 err, 0 warn** | 0 | 0 | 0 / 0 | **2** | Stamped |
| **`NUM 28`** | 31 | 348 | **13 / 13 / 13 / 13** | 0 | **0 err, 0 warn** | 0 | 0 | 0 / 0 | 0 | Stamped |
| **`NUM 29`** | 39 | 420 | **7 / 7 / 7 / 7** | 0 | **0 err, 0 warn** | 0 | 0 | 0 / 0 | 0 | Stamped |
| **`NUM 30`** | 17 | 263 | **8 / 8 / 8 / 8** | 0 | **0 err, 0 warn** | 0 | 0 | 0 / 0 | 0 | Stamped |
| **TOTAL** | **194** | **2,256** | **52 / 52 / 52 / 52** | **1** | **0 err, 0 warn** | **0** | **0** | **0 / 0** | **8** | **6 / 6** |

- **Additional Lock Counts:** `H801` (`אִשֶּׁה` = *food offering*): **`10/10`**; `H632` (`אֱסָר` = *binding pledge/obligation/oath*): **`11/11`** (exclusive to `NUM 30`).
- **Automated Hygiene:** `0` `LORD`, `0` `Sarah` in translation tiers (`26:46` = `Serah`), `0` straight ASCII quotes, `100%` balanced curly double quotes per chapter across all three tiers (and `25:15` edited `exegetical_note` verified `9/9` balanced curly single quotes), `0` stray markdown (`*`/`_`), `0` single square brackets `[...]` in `OLV`/`ODV`, `0` `\bshall\b` or contractions in `ODV`, `0` doubled adjacent words, `0` ratio violations.

---

## 2. Stage 1 (Blind) Methodology & Key Blind Flags

Blind extraction isolated strictly `literary` (`OLV`) and `dynamic` (`ODV`) across all 194 verses before inspecting any source file. Blind notes were locked in `scratch/num_25_30_stage1_blind.md` and raised 8 high-priority verification targets that drove Stage 2:
1. **`25:15` relative-pronoun antecedent ambiguity:** English `Cozbi daughter of Zur, who was...` left unclear whether `who` referred to Cozbi or Zur. **Confirmed real defect in Stage 2.**
2. **`25:18` aspect check:** `have treated` vs ongoing hostility implied by nominal participle. **Confirmed real defect in Stage 2.**
3. **`26:59` genealogy wording:** `descendant of Levi who was born to Levi in Egypt` sounded internally awkward vs `daughter of Levi` (`EXO 6:20`). **Confirmed real defect in Stage 2.**
4. **`27:14` `you rebelled` number ambiguity:** Immediately following v. 13 mentioning Aaron, bare `you` in `OLV` sounded singular rather than 2mp Moses + Aaron. **Confirmed real defect in Stage 2.**
5. **`27:16` `ODV` doctrinal/lexical narrowing:** `who gives spirit to all flesh` shifted away from `God of the spirits of all flesh`. **Confirmed real defect in Stage 2.**
6. **`27:18` vs `27:23` hand count & `27:21` `At his word` antecedent:** Verified accurate in Stage 2 (`יָדְךָ` sg. in `27:18` vs dual `יָדָיו` in `27:23`; `ODV` `27:21` cleanly clarifies `Joshua` as `הוּא` and `his` as Eleazar’s oracle).
7. **`28–29` sacrificial arithmetic & `LEV 23` locks + `29:19, 31` drink-offering suffix numbers:** Verified 100% accurate in Stage 2.
8. **`30:4–5` `and`/`or` & `30:16` `some time after`:** Verified defensible in `ODV` (`30:4–5` matches Swete LXX `ἢ ὁρίσηται`; `30:16` preserves MT `her guilt` and cleanly conveys post-deadline delay without importing LXX `day`).

---

## 3. Complete Itemized Pass 3 Surgical Edit Log (8 Content Edits + 6 Stamps)

| # | File & Ref | Field | Before | After | Source-Verified Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `ch_25.json` (`25:15`) | `OLV` | `Cozbi daughter of Zur, who was the tribal head of an ancestral house in Midian.` | `Cozbi daughter of Zur—he was the tribal head of an ancestral house in Midian.` | **Stage 1 blind catch:** MT masculine `הוּא` proves `רֹאשׁ אֻמּוֹת בֵּית־אָב` modifies **Zur**, not Cozbi (aligned with `OAV` and `NUM 31:8`). |
| 2 | `ch_25.json` (`25:15`) | `ODV` | `Cozbi daughter of Zur, who was a tribal chief of an ancestral family in Midian.` | `Cozbi daughter of Zur; he was a tribal chief of an ancestral family in Midian.` | Same antecedent disambiguation matching MT masculine `הוּא` (*he*). |
| 3 | `ch_25.json` (`25:15`) | `exegetical_note` | `...a high-level political-cultic alliance. Qumran scrolls are lacunose through v. 15.` | `...a high-level political-cultic alliance. Note masculine pronoun הוּא (‘he’), confirming that Zur—not Cozbi—is the tribal head. Qumran scrolls are lacunose through v. 15.` | Transparently records the grammatical basis for disambiguating Zur vs. Cozbi. |
| 4 | `ch_25.json` (`25:18`) | `OLV` | `for they have treated you as enemies with the schemes by which they deceived you concerning Peor` | `for they are treating you as enemies with the schemes by which they deceived you concerning Peor` | **Aspect restoration:** MT nominal clause + active participle `צֹרְרִים הֵם לָכֶם` (`OAV` *harassing are they*; Swete LXX `ἐχθραίνουσιν`) denotes ongoing present hostility, contrasting with past qatal `נִכְּלוּ` (*deceived*). |
| 5 | `ch_25.json` (`25:18`) | `ODV` | `because they have treated you as enemies through the deceitful schemes they used against you` | `because they are treating you as enemies through the deceitful schemes they used against you` | Same present-ongoing participle vs. past qatal contrast matching MT and Swete LXX. |
| 6 | `ch_26.json` (`26:59`) | `ODV` | `a descendant of Levi who was born to Levi in Egypt.` | `a daughter of Levi who was born to him in Egypt.` | **Stage 1 blind catch + `EXO 6:20` harmonization:** `בַּת־לֵוִי` is literally `daughter of Levi` (matching `EXO 6:20` *his father’s sister*) and eliminates the awkward repetition `descendant of Levi ... born to Levi`. |
| 7 | `ch_27.json` (`27:14`) | `OLV` | `because you rebelled against my word in the wilderness of Zin` | `because you both rebelled against my word in the wilderness of Zin` | **Stage 1 blind catch:** MT 2mp `מְרִיתֶם` addresses both Moses and Aaron; bare `you` right after v. 13 sounded singular. Matches `ODV` `both of you rebelled`. |
| 8 | `ch_27.json` (`27:16`) | `ODV` | `“May Yahweh, the God who gives spirit to all flesh, appoint a man over the community,` | `“May Yahweh, the God over the spirits of all humanity, appoint a man over the community,` | **Stage 1 blind catch:** Preserves plural `הָרוּחֹת` (*spirits*) and the sovereignty/discernment nuance of `אֱלֹהֵי הָרוּחֹת לְכָל־בָּשָׂר` (echoing `16:22` and setting up `27:18`). |
| 9–14 | `ch_25.json`–`ch_30.json` | `auditor_model` | `""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Required exact Pass 3 stamp across all 6 chapters. |

---

## 4. Stage 2 Mandatory Checklist Verification (`NUM 25–30`)

| Ref / Scope | Verification Item | Status | Evidence |
| :--- | :--- | :---: | :--- |
| **`25:2`** | Foreign `H430` (`2×`) lowercase `gods` | **PASS** | `sacrifices of their gods ... to their gods` across all 3 tiers. |
| **`25:12`** | `בְּרִיתִי שָׁלוֹם` (*covenant of peace*) + *vav qeti’a* note | **PASS** | Exact `my covenant of peace` in all 3 tiers; *vav qeti’a* noted. |
| **`25:19`** | `3t` ultra-short hinge (`MT 25:19 = Eng/LXX 26:1a`) | **PASS** | `OAV` = 6w (`2.00`), `OLV` = 6w (`2.00`), `ODV` = 4w (`1.33`); split noted at `25:19` & `26:1`. |
| **`26:9`** | Masoretic *Ketiv/Qere* (`קרואי` / `קְרִיאֵי`, mirror of `1:16`) | **PASS** | Primary tiers follow *Qere* (`chosen` / `called-ones`); exact WLC K/Q documented in note. |
| **`26:46`** | `Serah` (NOT `Sarah`) | **PASS** | `Serah` across all 3 tiers; `0` occurrences of `Sarah` in translation tiers. |
| **`26:51`** | Exact 12-tribe census total `601,730` | **PASS** | Machine-verified: `43,730+22,200+40,500+76,500+64,300+60,500+52,700+32,500+45,600+64,400+53,400+45,400 = 601,730`. |
| **`26:62`** | Levites `23,000` (1 month and upward) | **PASS** | `twenty-three thousand` across all 3 tiers. |
| **`27:17`** | Shepherd simile (OSHB `binding-house` overridden) | **PASS** | `sheep which have no shepherd` / `sheep that have no shepherd` / `sheep without a shepherd`. |
| **`28–29`** | `LEV 23` locks, `10/10` `food offering`, `28:27` `2/1/7` | **PASS** | `10/10` `H801` = `food offering`; `6/6` `מִקְרָא־קֹדֶשׁ` & `1/1` `עֲצֶרֶת` harmonized; `28:27` = `2` bulls, `1` ram, `7` lambs (vs `LEV 23:18` noted); Booths total = `70` bulls, `14` rams, `98` lambs, `7` goats. |
| **`29:15`** | *Punctum extraordinarium* on `וְעִשָּׂרׄוֹן` | **PASS** | Documented accurately alongside Swete LXX omitting `καί` and `4Q27` lacuna status. |
| **`29:19, 31, 33`** | Suffix precision (`וְנִסְכֵּיהֶם`, `וּנְסָכֶיהָ`, `כְּמִשְׁפָּטָם`) | **PASS** | `their drink offerings` (`29:19`), `its drink offerings` (`29:31`), `their rule` (`29:33`) preserved cleanly. |
| **`30:1–17`** | `11/11` `אֱסָר` (`H632`) + MT/LXX vs Eng offset | **PASS** | All `11/11` locked (`binding-obligation` / `binding pledge` / `binding oath`); `MT 30:1 = Eng 29:40` noted. |
| **`30:16`** | MT `עֲוֺנָהּ` (*her guilt*) vs LXX *his own sin* | **PASS** | `her guilt` preserved across all 3 tiers; Swete LXX suffix variant noted. |

---

## 5. Untouched Paths & Final Sign-Off
- **Zero modifications** made to `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`, or `data/ot/glossary_pentateuch.json`.
- **Stage 1 blind artifact** retained in scratch (`num_25_30_stage1_blind.md`); **Stage 2 full comparison dump** retained in scratch (`num_25_stage2.txt`–`num_30_stage2.txt`).
- **Wave N3 Pass 3 COMPLETE** for Numbers 25–30 (`ch_25.json`–`ch_30.json`): **`0 errors, 0 warnings, 0 issues`**, **`52/52 H3068`**, all 6 chapters stamped.
