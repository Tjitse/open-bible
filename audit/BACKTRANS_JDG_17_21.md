# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Audit — Judges 17–21 (`JDG 17–21`)

> **Milestone:** Closing **Judges** & **Milestone H1** (`5` chapters, `147` prose verses, `2,391` WLC tokens)  
> **Governance:** `CHARTER.md` v2.0 & `data\ot\JDG\brief_JDG.md`  
> **Stage 1 Blind Scratch Log:** [`stage1_blind_jdg_17_21.md`](<local-path>)  
> **Auditor Stamp Applied (`ch_17`–`ch_21`):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
> **Final Status:** **CERTIFIED PASS — 0 errors, 0 warnings** on `export_bible.audit_ot_chapter` across all 5 chapters (`ch_17.json`–`ch_21.json`)

---

## 1. Two-Stage Blind Methodology

1. **Stage 1 (Strict Blind Back-Translation):** Extracted *only* verse numbers, `OLV` (`literary`), and `ODV` (`dynamic`) from `translations/ot/JDG/ch_17..21.json` (zero access to Hebrew WLC, `OAV`, `exegetical_note`, `brief_JDG.md`, or Pass 2A/2B audit files). Reconstructed underlying Hebrew grammar and clause structure blindly across all `147` verses and recorded `51` blind flags in `stage1_blind_jdg_17_21.md`.
2. **Stage 2 (WLC Reconciliation, Surgical Edits & Final Stamp):** Opened `data/ot/JDG/ch_17..21.json`, full `translations/ot/JDG/ch_17..21.json`, `brief_JDG.md`, `OT_JDG_17_21_fidelity_audit.md`, `OT_JDG_17_21_literary_audit.md`, and `glossary_historical.json`. Reconciled every Stage 1 flag directly against WLC Hebrew and Swete LXX (B). Applied **only `8` genuine, source-verified surgical edits** across `4` chapters (`ch_17`, `ch_18`, `ch_20`, `ch_21`; `ch_19` required zero edits), stamped `auditor_model` on all `5` files, and ran full automated verification.

---

## 2. Final Verification Gate Matrix (`ch_17–21`)

| Ch | Verses | `is_poetry` | `\n` | `H3068` (Src / OAV / OLV / ODV) | All-Caps `LORD` | Single `[...]` (`OLV`/`ODV`) | ASCII Quotes | `ODV` `shall` / Contractions | Stray MD in Notes | Curly Balance (Full Ch) | Expansion Ratios (`OAV` / `OLV` / `ODV`) | `auditor_model` | Gate Result |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---|---|
| 17 | 13 | 0 | 0 | `3 / 3 / 3 / 3` | 0 | 0 | 0 | `0 / 0` | 0 | **100% balanced** | `[1.62,2.67]` / `[1.54,2.69]` / `[1.42,2.62]` | **Stamped** | **0 err / 0 warn** |
| 18 | 31 | 0 | 0 | `1 / 1 / 1 / 1` | 0 | 0 | 0 | `0 / 0` | 0 | **100% balanced** | `[1.42,2.33]` / `[1.21,2.42]` / `[1.31,2.23]` | **Stamped** | **0 err / 0 warn** |
| 19 | 30 | 0 | 0 | `1 / 1 / 1 / 1` | 0 | 0 | 0 | `0 / 0` | 0 | **100% balanced** | `[1.54,3.00]` / `[1.50,2.75]` / `[1.25,2.75]` | **Stamped** | **0 err / 0 warn** |
| 20 | 48 | 0 | 0 | `10 / 10 / 10 / 10` | 0 | 0 | 0 | `0 / 0` | 0 | **100% balanced** | `[1.18,2.77]` / `[1.18,2.57]` / `[1.00,2.50]` | **Stamped** | **0 err / 0 warn** |
| 21 | 25 | 0 | 0 | `7 / 7 / 7 / 7` | 0 | 0 | 0 | `0 / 0` | 0 | **100% balanced** | `[1.62,2.88]` / `[1.47,2.75]` / `[1.20,3.12]` | **Stamped** | **0 err / 0 warn** |
| **Total** | **147** | **0** | **0** | **`22 / 22 / 22 / 22`** | **0** | **0** | **0** | **`0 / 0`** | **0** | **100% balanced** | All 441 inside `[0.85, 4.20]` | **5/5 Stamped** | **0 err / 0 warn** |

---

## 3. Hard-Lock Compliance Confirmation

- **Divine Name (`H3068`):** Exact **`22/22/22`** (`OAV`: `YHWH`, `OLV`/`ODV`: `Yahweh`), **`0`** all-caps `LORD`.
- **Editorial Refrain Lock:**
  - **`17:6` == `21:25` (`100%` verbatim across all 3 tiers):**
    - `OAV`: `In those days there [was] no king in Israel; each man would do [what was] right in his own eyes.`
    - `OLV`: `In those days there was no king in Israel; each person would do what was right in his own eyes.`
    - `ODV`: `In those days Israel had no king; each person did what looked right in their own eyes.`
  - **`18:1` & `19:1` half-form opening clauses:** Preserved intact (`In those days there was no king in Israel.` / `In those days, when there was no king in Israel,`).
- **`18:30` Suspended *Nun* Lock:** Primary tiers retain **`Manasseh`** verbatim in `OAV`, `OLV`, and `ODV`; `exegetical_note` documents WLC’s suspended *nun*, *Moses*, Vulgate (`Moysi`), `LXX-A` (`Μωυσῆ`), `Swete LXX (B)` (`Μανασσή`), and *b. Bava Batra* 109b with zero internal filenames or raw XML tags.
- **Masoretic *Ketiv/Qere* (`6/6`):** `17:2`, `19:3`, `19:25`, `20:13`, `21:20`, and `21:22` all follow *Qere* in main tiers and explicitly cite both `Ketiv` and `Qere` in `exegetical_note`.
- **Poetry & Formatting:** `is_poetry: false` and **`0`** `\n` on all `147` verses.

---

## 4. Itemized Pass 3 Surgical Edits (`8` Edits Across `4` Files)

| File | Verse & Tier | Before | After | Blind Catch / Hebrew Basis |
|---|---|---|---|---|
| `ch_17.json` | `17:3` `OLV` | `“I wholly consecrate the silver from my hand to Yahweh for my son,` | `“I have wholly consecrated the silver from my hand to Yahweh for my son,` | Stage 1 tense flag: reflects emphatic Hiphil inf. abs. + Qatal `הַקְדֵּשׁ הִקְדַּשְׁתִּי` and aligns with `OAV` (`I have consecrated`). |
| `ch_17.json` | `17:4` `OLV` | `and it was placed in the house of Micah.` | `and it was in the house of Micah.` | Stage 1 unsourced-verb flag: MT has stative `וַיְהִי בְּבֵית מִיכָיְהוּ` with no verb “placed.” |
| `ch_17.json` | `17:7` `ODV` | `Now there was a young Levite who had been staying in Bethlehem in Judah, living among the clan of Judah.` | `Now there was a young Levite from the clan of Judah who had been living temporarily in Bethlehem in Judah.` | **Genuine semantic drift:** restores MT `מִמִּשְׁפַּחַת יְהוּדָה` (“from the clan of Judah”) instead of flattening to mere residence, while keeping `גָר־שָׁם` (“living temporarily”). |
| `ch_17.json` | `17:13` `ODV` | `Now I know that Yahweh will bless me with good fortune, since I have a Levite serving as my priest!` | `Now I know that Yahweh will be good to me, since I have a Levite serving as my priest!` | Stage 1 lexical-tone flag: removes pagan/luck overtone of “good fortune” for `יֵיטִיב יְהוָה לִי` (H3190 `יָטַב`). |
| `ch_18.json` | `18:1` `OLV` | `for until that day no territory had fallen to them as an inheritance among the tribes of Israel.` | `for until that day no territory had fallen to it as an inheritance among the tribes of Israel.` | **Number-agreement catch:** removes intra-sentence drift (`for itself … to them`), matching MT singular `לוֹ … לּוֹ`. |
| `ch_20.json` | `20:42` `ODV` | `while Israelites pouring out from the towns cut them down from behind.` | `while Israelites pouring out from the towns cut right through the middle of them.` | **Directional-accuracy catch:** MT `בְּתוֹכוֹ` (“in its midst”; Swete LXX [B] `ἐν μέσῳ αὐτῶν`) depicts a vise attack hitting Benjamin in the middle, not merely from behind. |
| `ch_21.json` | `21:15` `OLV` | `And the people grieved for Benjamin,` | `And the people felt remorse for Benjamin,` | Stage 1 echo flag: harmonizes `נִחָם` (H5162) with `21:6` (`felt remorse for Benjamin`), matching `OAV`’s consistent root lock. |
| `ch_21.json` | `21:22` `OLV` | `for we did not take a wife for every man in the battle; nor did you yourselves hand them over, otherwise you would now be guilty.’”` | `for we did not take a wife for every man in the battle. Besides, you did not give them away yourselves—otherwise you would now be guilty.’”` | **Syntax/clarity catch:** eliminates misleading `nor` chaining two separate `כִּי` clauses and sharpens the elders’ casuistic defense on emphatic `לֹא אַתֶּם` and `כָּעֵת תֶּאְשָׁמוּ`. |

*(No edits were required in `ch_19.json`; all `14` Stage 1 blind flags in ch. 19 resolved cleanly against MT, Swete LXX [B], and Pass 2A/2B locks.)*

---

## 5. Reconciliation Summary of Remaining Stage 1 Blind Flags (`43` Cleared Without Edit)

- **`17:2`** — `OLV` “taken” / `ODV` “stolen” accurate; mother’s optative blessing appropriate; `Ketiv/Qere` (`ואתי`/`וְאַתְּ`) locked.
- **`17:5`** — `house of gods` / `shrine for gods` faithfully reflects anarthrous `בֵּית אֱלֹהִים` contrasting with `18:31` articular `בֵּית־הָאֱלֹהִים`.
- **`17:6 / 21:25`** — Exact verbatim refrain across all 3 tiers (`OLV` habitual `would do`; `ODV` natural singular-they).
- **`17:10`** — `וַיֵּלֶךְ הַלֵּוִי` (“went [in]”) properly rendered and documented with Swete LXX (B) split to v. 11.
- **`18:2`** — `מִקְצוֹתָם` (“representing all their number”) accurate and explained in apparatus.
- **`18:6`** — `נֹכַח יְהוָה` (`directly before Yahweh` / `watching closely over`) accurately noted as dual favor/scrutiny irony.
- **`18:7`** — Hapax `עֶצֶר` + `מַכְלִים` and `Sidonians`/`Sidon` accurately rendered and noted.
- **`18:12`** — `Mahaneh-dan` (`OLV`) vs `Camp of Dan` (`ODV`) reflects healthy tier differentiation.
- **`18:14`** — MT plural `בַּבָּתִּים הָאֵלֶּה` preserved in `OLV` (`these houses`) and smartly clarified in `ODV` (`in one of these houses`).
- **`18:15, 17–18, 20`** — Apposition, resumptive repetition (`Swete LXX [B]` split noted), and MT omission of `מַסֵּכָה` in `18:20` all verified exact.
- **`18:21, 24, 25, 30, 31`** — `heavy goods`/`valuable possessions`, `the priest`/`my priest`, `fierce-tempered`/`hot-tempered`, `Manasseh` suspended *nun*, and `maintained`/`continued to worship` all verified faithful.
- **`19:2, 3, 4–5, 9, 13, 15, 18, 19, 22, 25, 26, 29, 30`** — Every flag reflects authentic MT grammar, number shifts, idioms (`to your tent` → `home`, `your servants`), `Ketiv/Qere` (`19:3, 25`), `GEN 19:5` parity (`19:22 ODV`), or sober literary restraint (`19:25–30`).
- **`20:10, 33`** — Locked Pass 2B distinction (`OAV`: `Geba [Gibeah]`, `OLV`: `Geba`, `ODV`: `Gibeah`) matches MT `גֶּבַע`/`גָבַע` vs Swete LXX `Γαβαά` with full notes.
- **`20:12, 16, 22–23, 27, 31, 39, 43, 45, 48`** — All verified exact MT (`שִׁבְטֵי`, 700 slingers, flashback pairing of vv. 22–23, `בַּמְסִלּוֹת`, `וַיַּהֲפֹךְ`, `הִדְרִיכֻהוּ` range, `gleaned` echo of `19:25`, and `מֵעִיר מְתֹם`).
- **`21:1, 6, 17, 20, 22 ODV`** — Pluperfect flashback, `נָחַם`, `heirs` dynamic clarification, `21:20` K/Q, and `21:22 ODV` emphatic `yourselves` all verified faithful.

---

## 6. Sign-Off & Boundaries
- Only `translations/ot/JDG/ch_17.json`–`ch_21.json` and `exports/audit/BACKTRANS_JDG_17_21.md` (plus the Stage 1 scratch log) were created or modified.
- Zero modifications to glossaries, `GEN–DEU`, `RUT`, `JOS`, `JDG/ch_01..16.json`, `1SA`, `2SA`, `data/nt/`, or `translations/nt/`.
- **Judges 17–21 (`JDG 17–21`) — and the entire Book of Judges / Milestone H1 — is hereby certified complete and signed off for Pass 3.**
