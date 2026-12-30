# Wave D1 Pass 3 — Two-Stage Blind Back-Translation Audit: Deuteronomy 4–9 (`DEU 4–9`)

> **Corpus Scope:** `translations/ot/DEU/ch_04.json`–`ch_09.json` (6 chapters, **182 verses**, **2,807 WLC/OSHB tokens**)
> **Protocol:** Strict **Two-Stage Blind Back-Translation** (`CHARTER.md` v2.0 §5 Old Testament Governance)
> - **Stage 1 (Blind):** Extracted **only `OLV` (`literary`) and `ODV` (`dynamic`)** English text across all 182 verses. Reconstructed implied Hebrew morphology, syntax, theology, and terminology locks **before** opening any `data/ot/DEU/` Hebrew JSON, `OAV`, `exegetical_note`, `glossary_pentateuch.json`, `brief_01_11.md`, `EXO 20`, or prior audits. Stage 1 blind notes locked prior to Stage 2.
> - **Stage 2 (Adversarial Comparison):** Compared locked Stage 1 blind reconstructions against WLC Hebrew tokens/Strong’s/morphology, `OAV`, Swete LXX (`lxx_text`), SP, verified DSS bounds (`brief_01_11.md`), `glossary_pentateuch.json` (146 locked entries — **unmodified**), `translations/ot/EXO/ch_20.json` (`5:6–21` Decalogue), `translations/ot/EXO/ch_32.json` (`9:14` intercession parallel), and prior audits (`OT_DEU_04_09_fidelity_audit.md`, `OT_DEU_04_09_literary_audit.md`).
> **Final Committee Stamp Applied (All 6 Files `ch_04.json`–`ch_09.json`):**
> `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
> **Result Summary:** **9 surgical tier-edits applied across 7 verses** (`OAV: 0`, `OLV: 5`, `ODV: 4`); **`export_bible.audit_ot_chapter('DEU', ch, src, tr)`** returns **`0 errors, 0 warnings`** on all 6 chapters; **`142 / 142`** Tetragrammaton match verified.

---

## 1. Per-Chapter Quantitative & Verification Matrix

| Chapter | Verses | WLC Tokens | `H3068` | `H3069` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | Double Quotes (`“…”`) | K/Q Verified | Edits (`OLV`/`ODV`) | `auditor_model` Stamped | `audit_ot_chapter` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 4`** | 49 | 813 | 29 | 0 | 29 | 29 | 29 | `2/2` (all tiers) | — | **7** (`3`/`4`) | **YES** | **`0 err / 0 warn`** |
| **`DEU 5`** | 33 | 472 | 24 | 0 | 24 | 24 | 24 | `3/3` (all tiers) | `5:10` (`Qere`) | **0** | **YES** | **`0 err / 0 warn`** |
| **`DEU 6`** | 25 | 318 | 22 | 0 | 22 | 22 | 22 | `2/2` (all tiers) | — | **0** | **YES** | **`0 err / 0 warn`** |
| **`DEU 7`** | 26 | 412 | 20 | 0 | 20 | 20 | 20 | `1/1` (all tiers) | `7:9` (`Qere`) | **1** (`1`/`0`) | **YES** | **`0 err / 0 warn`** |
| **`DEU 8`** | 20 | 293 | 13 | 0 | 13 | 13 | 13 | `1/1` (all tiers) | `8:2` (`Qere`) | **0** | **YES** | **`0 err / 0 warn`** |
| **`DEU 9`** | 29 | 499 | 33 | **1** (`9:26`) | 34 | 34 | 34 | `6/6` (all tiers) | — | **1** (`1`/`0`) | **YES** | **`0 err / 0 warn`** |
| **TOTAL** | **182** | **2,807** | **141** | **1** | **142** | **142** | **142** | **`15/15` (all tiers)** | **`3/3` K/Q** | **9** (`5`/`4`) | **6 / 6** | **`0 err / 0 warn`** |

### Hard Gates & Formatting Verification
- **Tetragrammaton (`H3068`/`H3069`):** **`142 / 142`** exact per-verse match across `OAV` (`YHWH`), `OLV` (`Yahweh`), and `ODV` (`Yahweh`); **`0`** all-caps `LORD`; **`0`** cross-tier leaks.
- **Compound Title Lock (`DEU 9:26` `אֲדֹנָי יְהוִה`, `H136 + H3069`):** **`OAV`: `Lord YHWH`**, **`OLV`: `Lord Yahweh`**, **`ODV`: `Sovereign Yahweh`** (`2×` Tetragrammaton incl. standalone `H3068` at `#3`).
- **Short Decalogue Prohibitions (`DEU 5:17–19`):** `5:17` = `[4, 4, 4]` words, `5:18` = `[6, 6, 5]` words, `5:19` = `[5, 5, 4]` words (all strictly `2–8w`).
- **Masoretic *Ketiv/Qere* (`5:10`, `7:9`, `8:2`):** All 3 follow traditional *Qere* (`my commandments` / `his commandments` / `his commandments`) with explicit `Ketiv`/`Qere` apparatus notes.
- **Curly Quotes & Clean Mechanics:** **`0`** straight ASCII quotes (`'`/`"`); **`0`** stray markdown `*`/`_` in tiers or `exegetical_note`; **`0`** single `[...]` in `OLV`/`ODV`; **`100%`** balanced curly double quotes (`“...”`, max depth `1`) across all 6 chapters and all 3 tiers; **`0`** `shall` and **`0`** English contractions in `ODV`.
- **Poetry Hard Lock:** `is_poetry: false` and **`0`** `\n` newlines across all 182 verses.
- **Word-Ratio Bounds (`0.85–4.20`):** **MIN `0.95`** (`4:42` `ODV`, `21w / 22t`), **MAX `3.80`** (`6:7` `OAV`, `38w / 10t`).

---

## 2. Itemized Surgical Edits Applied (`9` Tier-Edits Across `7` Verses)

Every edit below resolved a genuine discrepancy discovered during the **Stage 1 blind back-translation** and confirmed directly against WLC Hebrew and Pentateuch parallels:

| # | Ref | Tier | Stage 1 Blind Catch & WLC Verification | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 1 | **`DEU 4:15`** | `OLV` | Dropped **`לְנַפְשֹׁתֵיכֶם`** (`for your souls`, echoing `4:9 OLV` `guard your soul` and locked `נֶפֶשׁ` H5315 noted in `4:15` apparatus). | `Guard yourselves closely, therefore, since you saw no form on the day Yahweh spoke to you at Horeb from within the fire.` | `Guard your souls closely, therefore, since you saw no form on the day Yahweh spoke to you at Horeb from within the fire.` |
| 2 | **`DEU 4:19`** | `ODV` | Unwarranted editorial qualifier **`merely`** inserted before `חָלַק` (`assigned/allotted`), injecting interpretive spin absent from WLC. | `...Yahweh your God has merely assigned those lights to all the peoples everywhere under heaven.` | `...Yahweh your God has assigned those lights to all the peoples everywhere under heaven.` |
| 3 | **`DEU 4:20`** | `ODV` | **Glossary conflation:** injected **`treasured`** (locked to `עַם סְגֻלָּה` H5459 in `7:6`) into **`עַם נַחֲלָה`** (H5159 *people of inheritance*, echoing `9:26, 29`). | `...to be his very own treasured people, as you are today.` | `...to be a people belonging to him as his inheritance, as you are today.` |
| 4 | **`DEU 4:23`** | `OLV` | Subordinated coordinate warning **`וַעֲשִׂיתֶם`** (*and make/fashion*) into instrumental gerund **`by fashioning`**, narrowing covenant-forgetting to idolatry alone. | `Watch yourselves carefully, never forgetting the covenant Yahweh your God made with you by fashioning a carved image—any form Yahweh your God has forbidden.` | `Watch yourselves carefully, so that you never forget the covenant Yahweh your God made with you and fashion a carved image—any form Yahweh your God has forbidden.` |
| 5 | **`DEU 4:23`** | `ODV` | Same coordinate-to-instrumental shift (`by crafting`) on **`וַעֲשִׂיתֶם`**. | `Be careful that you do not forget the covenant Yahweh your God made with you by crafting an idol in the form of anything Yahweh your God has forbidden.` | `Be careful not to forget the covenant Yahweh your God made with you, and do not craft an idol in the form of anything Yahweh your God has forbidden.` |
| 6 | **`DEU 4:34`** | `OLV` | Dropped adjective **`גְּדֹלִים`** (`great`, H1419) from `וּבְמוֹרָאִים גְּדֹלִים` (`OAV`: *great terrors*). | `...and through terrifying deeds—like everything Yahweh your God accomplished for you in Egypt before your very eyes?` | `...and through great, terrifying deeds—like everything Yahweh your God accomplished for you in Egypt before your very eyes?` |
| 7 | **`DEU 4:34`** | `ODV` | Same dropped **`גְּדֹלִים`** (`great`, H1419) in `terrifying displays of power` (automated check noted `mighty` was `חֲזָקָה` H2389, not H1419). | `...and terrifying displays of power—like everything Yahweh your God did for you in Egypt right before your eyes?` | `...and great, terrifying displays of power—like everything Yahweh your God did for you in Egypt right before your eyes?` |
| 8 | **`DEU 7:4`** | `OLV` | Subject/number mismatch: `OLV` used plural **`they`** for 3ms **`יָסִיר`** (*he* — the foreign father-in-law of `7:3`'s singular `his son / his daughter`), obscuring the 3ms → 3cp shift to **`וְעָבְדוּ`** (*and they would serve*). | `for they would pull your son away from following me to serve other gods; then Yahweh’s anger would flare against you and swiftly destroy you.` | `for he would turn your son away from following me, and they would serve other gods; then Yahweh’s anger would flare against you and swiftly destroy you.` |
| 9 | **`DEU 9:14`** | `OLV` | Metaphor softening: **`Stand aside`** weakened **`הֶרֶף מִמֶּנִּי`** (`רָפָה` H7503 Hiphil impv., *Let go of me / Leave me alone*), breaking the direct intercessory parallel with **`EXO 32:10` `OLV`** (`Now leave me alone`) and `DEU 9:14 ODV`. | `Stand aside, so I can destroy them and blot out their name from under heaven; I will raise up from you a nation stronger and larger than they.”` | `Leave me alone, so I can destroy them and blot out their name from under heaven; I will raise up from you a nation stronger and larger than they.”` |

---

## 3. Stage 2 Adjudication of Required Cruces & Remaining Blind Flags

| Ref | Blind Flag / Required Check | Verdict | Verification Detail |
| :--- | :--- | :---: | :--- |
| **`4:2`** | Singular `from it` (`מִמֶּנּוּ`) | **PASS (No edit)** | All 3 tiers render singular `from it` (overriding OSHB `Sp1cp` tag). |
| **`4:15`** | Dropped `לְנַפְשֹׁתֵיכֶם` in `OLV` | **FIXED (#1)** | Restored `Guard your souls closely, therefore,`. |
| **`4:19`** | `ODV` `"merely"` + `"those lights"` | **FIXED (#2)** | Removed `"merely"`; `"those lights"` retained as clear dynamic antecedent for `אֹתָם`. |
| **`4:20`** | `ODV` `"treasured"` on `עַם נַחֲלָה` | **FIXED (#3)** | Replaced with `a people belonging to him as his inheritance`, reserving `treasured` strictly for `7:6` `סְגֻלָּה`. |
| **`4:23`** | `וַעֲשִׂיתֶם` coordinate syntax | **FIXED (#4–5)** | Restored coordinate warning in both `OLV` and `ODV`. |
| **`4:24 / 9:3`** | `consuming fire` (`אֵשׁ אֹכְלָה`) | **PASS (No edit)** | Exact `consuming fire` across all 3 tiers in both verses. |
| **`4:34`** | Dropped `גְּדֹלִים` (`great`) | **FIXED (#6–7)** | Restored `great, terrifying` in both `OLV` and `ODV`. |
| **`4:35, 39`** | Monotheism (`אֵין עוֹד מִלְבַדּוֹ` / `אֵין עוֹד`) | **PASS (No edit)** | `OAV`/`OLV` exact (`Yahweh is God; there is no other besides him` / `there is no other`); `ODV` (`Yahweh alone is God`) faithfully conveys exclusivity. |
| **`4:41, 47, 49`** | Geographical idioms (`east of the Jordan River`, `Dead Sea`) | **PASS (No edit)** | Clean `ODV` geographic clarity; `OAV`/`OLV` retain literal `facing/toward the sunrise` and `Sea of the Arabah`. |
| **`5:3`** | `ODV` `"merely"` in rhetorical negation | **PASS (Retained)** | Intentionally unpacks dialectical negation (`5:3` note: *not merely with a vanished past generation*, since the older generation stood at Horeb 40 years earlier). |
| **`5:6–21`** | Decalogue harmonization w/ `EXO 20:2–17` | **PASS (No edit)** | Verbatim alignment preserved on shared MT (`5:6, 7, 10, 11, 13, 17`); all intentional Deuteronomic differences (`5:8, 9, 12, 14–16, 18–21`) faithfully preserved. |
| **`5:10, 7:9, 8:2`** | Masoretic *Ketiv/Qere* | **PASS (No edit)** | All 3 follow *Qere* (`my/his commandments`) and document `Ketiv`/`Qere` + witnesses in `exegetical_note`. |
| **`5:17–19`** | 2-token prohibitions (`2–8w`) | **PASS (No edit)** | `5:17` `4w/4w/4w` (`murder`), `5:18` `6w/6w/5w`, `5:19` `5w/5w/4w`. |
| **`5:27`** | Defective `וְאַתְּ` (`Pp2fs` = 2ms Moses) | **PASS (No edit)** | Rendered masculine/neutral 2ms (`yourself`) in all 3 tiers; mis-tag documented in note. |
| **`6:4–5`** | *Shema* prose, syntax & NT echoes | **PASS (No edit)** | Prose (`is_poetry: false`); `OAV`/`OLV` primary reading, `ODV` (`Yahweh is our God; Yahweh alone is one.`) locked per `brief_01_11.md` §3.2; all 4 classical readings documented. |
| **`6:13`** | `ODV` `"alone"` / `"only"` | **PASS (Retained)** | Dynamically unpacks emphatic fronted objects (`וְאֹתוֹ`, `וּבִשְׁמוֹ`) and matches `Matt 4:10` / `Luke 4:8` context noted in apparatus. |
| **`7:4`** | 3ms `יָסִיר` → 3cp `וְעָבְדוּ` | **FIXED (#8)** | `OLV` updated to `for he would turn your son away from following me, and they would serve other gods;`. |
| **`7:6`** | `treasured possession` (`סְגֻלָּה`) | **PASS (No edit)** | Exact lock preserved (`treasured-possession` / `treasured possession`). |
| **`7:7–8`** | Election love (`חָשַׁק`, sole Torah `אַהֲבָה`) | **PASS (No edit)** | Faithfully rendered across all 3 tiers. |
| **`7:9, 12`** | `ODV` `covenant of unfailing love` | **PASS (Retained)** | Acceptable dynamic hendiadys for `הַבְּרִית וְהַחֶסֶד`; `OAV`/`OLV` preserve coordinate `covenant and steadfast love`. |
| **`7:25–26`** | `תּוֹעֵבָה` (`abomination` / `detestable thing`) | **PASS (No edit)** | Both glosses authorized in `brief_01_11.md` §4.1; `7:26` pairs smoothly with `detest/abhor`. |
| **`8:3`** | *Not by bread alone* (`מוֹצָא` vs. LXX `ῥήματι`) | **PASS (No edit)** | `OAV`/`OLV` mirror MT `מוֹצָא` literally without inserting `word`; `ODV` bridges cleanly to Gospel quotation (`Matt 4:4; Luke 4:4`), explicitly noted. |
| **`9:4–6`** | Anti-meritocratic `צְדָקָה` | **PASS (No edit)** | All 3 occurrences render `righteousness` across all 3 tiers. |
| **`9:14`** | `הֶרֶף מִמֶּנִּי` (`EXO 32:10` parallel) | **FIXED (#9)** | `OLV` updated from `Stand aside` to `Leave me alone`, harmonizing with `EXO 32:10 OLV` and `DEU 9:14 ODV`. |
| **`9:26`** | Compound `אֲדֹנָי יְהוִה` (`H136 + H3069`) | **PASS (No edit)** | Hard lock verified: `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`). |
| **`9:28`** | Collective metonymy `הָאָרֶץ` | **PASS (No edit)** | `OAV`/`OLV` keep literal `the land`; `ODV` unpacks `the people of the land` (matching Swete LXX). |

---

## 4. Protected-File Integrity Sign-Off

- **Modified:** `translations/ot/DEU/ch_04.json`, `ch_05.json`, `ch_06.json`, `ch_07.json`, `ch_08.json`, `ch_09.json` (9 surgical tier-edits + exact `auditor_model` stamp).
- **Created:** `exports/audit/BACKTRANS_DEU_04_09.md`.
- **Untouched:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01.json`–`ch_03.json`, `data/ot/glossary_pentateuch.json`.
