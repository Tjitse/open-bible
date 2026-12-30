# Pass 2A Fidelity & Lexical Audit Report — Joshua 1–4 (`JOS 1–4`)

> **Auditor Role:** Pass 2A Fidelity & Lexical Auditor  
> **Scope:** `json/ot/JOS/ch_01.json` through `ch_04.json` (`83` verses, `1,406` WLC/OSHB tokens)  
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/JOS/brief_JOS.md`, `data/ot/glossary_historical.json` (`183` locked entries)  
> **Translator Model Preserved:** `Gemini Neon (XHigh)` | **`auditor_model` Left Unstamped (`""`)** per Pass 2A protocol (Pass 3 only)  
> **Final Gate Verdict:** **PASS — `0 errors, 0 warnings` across all 4 chapters (`ch_01`–`ch_04`)**

---

## 1. Quantitative Ground-Truth Verification

| Chapter | Verses | WLC Tokens | Para. Starts | `H3068` (Src / `OAV` / `OLV` / `ODV`) | `H3069` | `H430` (all `God`) | `H136` / `H410` | K/Q (`vv` / `pairs`) | Missing LXX | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_01`** | 18 | 320 | 3 (`1, 10, 12`) | `10` / `10` / `10` / `10` | 0 | 5 | 0 / 0 | 0 / 0 | 0 | `0 errors, 0 warnings` |
| **`ch_02`** | 24 | 403 | 1 (`1`) | `6` / `6` / `6` / `6` | 0 | 2 | 0 / 0 | 1 / 1 (`2:13`) | 0 | `0 errors, 0 warnings` |
| **`ch_03`** | 17 | 293 | 4 (`1, 5, 7, 9`) | `6` / `6` / `6` / `6` | 0 | 2 | 2 / 1 | 2 / 2 (`3:4, 16`) | 0 | `0 errors, 0 warnings` |
| **`ch_04`** | 24 | 390 | 5 (`1, 2, 4, 14, 15`) | `14` / `14` / `14` / `14` | 0 | 4 | 0 / 0 | 1 / 1 (`4:18`) | 0 | `0 errors, 0 warnings` |
| **TOTAL** | **83** | **1,406** | **13** | **`36` / `36` / `36` / `36`** | **0** | **13** | **2 / 1** | **4 / 4** | **0** | **`0 errors, 0 warnings`** |

### Divine Name & Epithet Lock Verification
- **`H3068` (`יהוה`, `36/36/36/36`):**
  - `ch_01` (`10×`): `1:1` (`#6, #8`), `1:9` (`#11`), `1:11` (`#25`), `1:13` (`#9, #11`), `1:15` (`#4, #13, #27`), `1:17` (`#11`).
  - `ch_02` (`6×`): `2:9` (`#7`), `2:10` (`#6`), `2:11` (`#11`), `2:12` (`#5`), `2:14` (`#15`), `2:24` (`#6`).
  - `ch_03` (`6×`): `3:3` (`#9`), `3:5` (`#9`), `3:7` (`#2`), `3:9` (`#11`), `3:13` (`#8`), `3:17` (`#6`).
  - `ch_04` (`14×`): `4:1` (`#10`), `4:5` (`#7`), `4:7` (`#10`), `4:8` (`#16`), `4:10` (`#13`), `4:11` (`#9`), `4:13` (`#7`), `4:14` (`#4`), `4:15` (`#2`), `4:18` (`#7`), `4:23` (`#3, #13`), `4:24` (`#8, #15`).
  - `OAV` = `YHWH` (`36×`); `OLV`/`ODV` = `Yahweh` (`36×`); all-caps `LORD` = **`0`** across all tiers and notes.
- **`H136` (`2×`):** `3:11#4` and `3:13#9` → `Lord of all the earth` across all three tiers.
- **`H410` (`1×`):** `3:10#6` (`אֵל חַי`) → `a living God` (`OAV`), `the living God` (`OLV`/`ODV`).
- **`H430` (`13×`):** All 13 occurrences capitalized `God` (`ch_01`: 5; `ch_02`: 2; `ch_03`: 2; `ch_04`: 4).

---

## 2. Morphology, OSHB Override & Clause-Fidelity Audit

1. **Pausal `2ms` `Sp2fs` Mis-Tags (3/3 Verified Masculine Singular):**
   - `1:5#13` `עִמָּךְ` (`HR/Sp2fs`) → 2ms addressed to Joshua in all tiers (`with you [sg.]` / `with you`).
   - `1:17#13` `עִמָּךְ` (`HR/Sp2fs`) → 2ms addressed to Joshua in all tiers.
   - `3:7#20` `עִמָּךְ` (`HR/Sp2fs`) → 2ms addressed to Joshua in all tiers.
2. **Genuine `2fs` Forms Addressed to Rahab (`ch_02`: 19 total — Verified Feminine Singular):**
   - **12 `Sp2fs` suffixes:** `2:3` (`#10, #13`), `2:14` (`#20`), `2:17` (`#6`), `2:18` (`#16, #18, #20, #24, #26`), `2:19` (`#6, #15`), `2:20` (`#8`).
   - **7 finite `2fs` verbs:** `2:3` (`#7` `הוֹצִיאִי`), `2:17` (`#9` `הִשְׁבַּעְתָּנוּ`), `2:18` (`#10` `תִּקְשְׁרִי`, `#13` `הוֹרַדְתֵּנוּ`, `#25` `תַּאַסְפִי`), `2:20` (`#2` `תַּגִּידִי`, `#10` `הִשְׁבַּעְתָּנוּ`).
   - *Surgical note fixes applied at `2:1` and `2:18` (see §6).*
3. **Mis-Tagged `Sp1cp` Override:**
   - `1:7#15` `מִמֶּנּוּ` (`HR/Sp1cp` in OSHB) → accurately translated 3ms `from it` across all three tiers and documented in `1:7` `exegetical_note`.
4. **Infinitive Absolutes (6/6 Verified):**
   - `1:13#1` `זָכוֹר` (`HVqa`) → imperative `Remember`.
   - `2:5#13` `מַהֵר` (`HVpa`) → adverbial `quickly` / `swiftly`.
   - `2:16#14` `שׁוֹב` (`HVqa`) → `returning` / `return`.
   - `3:10#9` `וְהוֹרֵשׁ` (`HC/Vha` + `יוֹרִישׁ`) → `surely dispossess [lit. dispossessing will dispossess]` (`OAV`), `surely drive out` (`OLV`), `certainly drive out` (`ODV`).
   - `3:16#8` `הַרְחֵק` (`HVha`) → `exceedingly far-away` / `very far away` / `far away`.
   - `3:17#10` `הָכֵן` (`HVha`) → `firmly` / `firm`.
5. **Key OSHB Auto-Gloss Traps Overridden Correctly (Verified):**
   - `H6965` (`1:2#5, 2:11#5, 3:16#5, 4:9#4, 4:20#10`, *not* `Leb Qamay`).
   - `H6030` (`1:16#1` `וַיַּעֲנוּ` = *answered*, *not* `dwell`).
   - `H2791` (`2:1#10` `חֶרֶשׁ` = *secretly*, *not* `magic art`).
   - `H2617` (`2:12#9, 2:12#16, 2:14#21` `חֶסֶד` = *steadfast love / loyal kindness*, *not* `shame; reproach`).
   - `H2256` (`2:15#2` `בַּחֶבֶל` = *rope*, *not* `pain; pang`).
   - `H8615` (`2:18#6, 2:21#9` `תִּקְוַת` = *cord*, *not* `hope`; homonym wordplay noted). *(Note: brief_JOS.md listed `2:21#15`, while actual token index in `data/ot/JOS/ch_02.json` is `2:21#9`; translation note correctly omitted any wrong index.)*
   - `H3885` (`3:1#13, 4:3#23` = *lodge / spend the night*, *not* `murmur`).
   - `H520` / `H4060` (`3:4#7, 3:4#8` = *cubit* / *measure*, *not* `foundation` / `tribute`).
   - `H2490` (`3:7#7` `אָחֵל` = *begin*, *not* `pollute; defile`).
   - `H5869` (`3:7#9, 4:14#7` `בְּעֵינֵי` = *eyes / sight*, *not* `spring`).
   - `H2502` (`4:13#3` `חֲלוּצֵי` = *equipped*, *not* `draw off; withdraw`).
6. **`HTa` Trap Check:** `0` mis-tagged `אַף` tokens in `JOS 1–4` (those occur at `7:1` and `23:16`). All 6 `HTa`/`Ta` tokens (`רַק`, `גַּם`, `אַךְ`) are correctly tagged and translated.
7. **Glossary Lock Spot-Check (all 6 `JOS`-tagged entries in `glossary_historical.json` present in `1–4` + Pentateuch carryover locks):**
   - `H7919` (`1:7, 8` `תַּשְׂכִּיל`): `act-wisely [succeed]` (`OAV`), `act wisely and succeed` (`OLV`/`ODV`). PASS.
   - `H2617` (`2:12, 14` `חֶסֶד`): `steadfast-love [covenant-loyalty]` (`OAV`), `steadfast love` (`OLV`), `kindness and loyalty` / `loyal kindness` (`ODV`). PASS.
   - `H2763` (`2:10` `הֶחֱרַמְתֶּם`): `devoted-to-destruction` (`OAV`), `devoted to destruction` (`OLV`), `completely destroyed` (`ODV`). PASS.
   - `H1368` / `H2428` (`1:14` `גִּבּוֹרֵי הַחַיִל`): `mighty-men of valor [strength]` (`OAV`), `mighty warriors` (`OLV`/`ODV`). PASS.
   - `H4428` (`2:2, 3, 10` `מֶלֶךְ`): `king` / `kings`. PASS.
   - `H6635` (`4:13` `הַצָּבָא`): `the army [host]` (`OAV`) + locked `equipped for war` (`OLV`/`ODV`). PASS.
   - `H5715` (`4:16` `הָעֵדוּת`): `testimony` (`OAV`/`OLV`), `covenant tablets` (`ODV`). PASS.
   - `H7626`, `H4264`, `H1285`, `H8451`, `H5650`, `H3548`, `H727`, `H5315`, `H6942`, `H3372`, `H3772`, `H8085`, `H8104`, `H7621`, `H1471`, `H2416`: 100% locked. PASS.

---

## 3. *Ketiv/Qere* Hard Lock (`4/4` PASS)

| # | Ref | *Ketiv* | *Qere* (Primary Tiers) | `OAV`/`OLV`/`ODV` Follows *Qere*? | `exegetical_note` Documents Both `Ketiv` & `Qere`? |
| :---: | :---: | :--- | :--- | :---: | :---: |
| 1 | `2:13` | `אחותי` | `אַחְיוֹתַי` | Yes (`my sisters`) | Yes (`Ketiv אחותי` / `Qere אַחְיוֹתַי`) |
| 2 | `3:4` | `ובינו` | `וּבֵינָיו` | Yes (`between you and it`) | Yes (`Ketiv ובינו` / `Qere וּבֵינָיו`) |
| 3 | `3:16` | `באדם` | `מֵאָדָם` | Yes (`from Adam` / ODV `near the town of Adam`) | Yes (`Ketiv באדם` / `Qere מֵאָדָם`) |
| 4 | `4:18` | `בעלות` | `כַּעֲלוֹת` | Yes (`as [soon as] ... came up`) | Yes (`Ketiv בעלות` / `Qere כַּעֲלוֹת`) |

---

## 4. Strict DSS Bounds & Apparatus Accuracy Check

- **`4QJoshᵇ` (`4Q48`, DJD XIV):** Cited strictly within **`2:11–12`**, **`3:15–17`**, and **`4:1, 3`** only. All other verses explicitly note zero archaeologically provenanced Qumran biblical fragments where summarized (`1:1`, `2:1`, `2:12`, `3:1`, `4:1`, `4:3`).
- **`XJosh` / Schøyen MS 2713 / `4QJoshᵃ` (`4Q47`):** **`0` occurrences** across all 4 chapters.
- **LXX Cross-Check:** All Swete LXX citations verified directly against `data/ot/JOS/ch_01..04.json` `lxx_text` (one Greek grammatical description error fixed at `4:2`; see §6). All `token #N` references in `exegetical_note` cross-checked programmatically — **100% matched**. All running `H3068`/`H430`/`KETIV/QERE` counts verified — **100% accurate**.

---

## 5. Prose, Formatting & Hygiene Gates

| Check | `ch_01` | `ch_02` | `ch_03` | `ch_04` | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `is_poetry: false` | 18/18 | 24/24 | 17/17 | 24/24 | PASS |
| `\n` / `\r` line breaks | 0 | 0 | 0 | 0 | PASS |
| Straight ASCII quotes (`'` / `"`) | 0 | 0 | 0 | 0 | PASS |
| `export_bible.check_curly_balance` (4 fields) | `[]` | `[]` | `[]` | `[]` | PASS |
| Stray `*` / `_` / `` ` `` in `exegetical_note` | 0 | 0 | 0 | 0 | PASS |
| Single `[...]` in `OLV` / `ODV` | 0 | 0 | 0 | 0 | PASS |
| `shall` / contractions in `ODV` | 0 | 0 | 0 | 0 | PASS |
| All-caps `LORD` (text & notes) | 0 | 0 | 0 | 0 | PASS |
| Word-ratio bounds (`[0.85, 4.20]`) | `1.23–2.43` | `1.37–2.80` | `1.08–2.67` | `1.00–2.56` | PASS |
| `auditor_model` left `""` | Yes | Yes | Yes | Yes | PASS |

---

## 6. Itemized Surgical Edits Applied (`6` Total)

| # | File | Ref | Field | Issue Found | Before | After |
| :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `ch_01.json` | `1:14` | `literary` | Restrictive clause narrowed Hebrew apposition (`וְאַתֶּם ... כֹּל גִּבּוֹרֵי הַחַיִל`) to an apparent subset | `but all of you who are mighty warriors shall cross over armed for battle ahead of your brothers and aid them,` | `but you—all the mighty warriors—shall cross over armed for battle ahead of your brothers and aid them,` |
| 2 | `ch_02.json` | `2:1` | `exegetical_note` | Conflated 12 `Sp2fs` suffixes with total `2fs` forms (omitting 7 finite `2fs` verbs) | `12 genuine 2fs forms addressed to Rahab (2:3 [2×], 14, 17, 18 [5×], 19 [2×], 20),` | `12 genuine Sp2fs pronominal suffixes addressed to Rahab (2:3 [2×], 14, 17, 18 [5×], 19 [2×], 20) plus 7 genuine 2fs finite verbs (2:3, 17, 18 [3×], 20 [2×]),` |
| 3 | `ch_02.json` | `2:18` | `exegetical_note` | Factual count mismatch: stated `five` while enumerating `8` forms (3 verbs + 5 suffixes) | `Contains five genuine 2fs forms addressing Rahab (תִּקְשְׁרִי, הוֹרַדְתֵּנוּ, אָבִיךְ [2×], אִמֵּךְ, אַחַיִךְ, תַּאַסְפִי, אֵלַיִךְ)` | `Contains eight genuine 2fs forms addressing Rahab—three 2fs finite verbs (תִּקְשְׁרִי, הוֹרַדְתֵּנוּ, תַּאַסְפִי) and five Sp2fs pronominal suffixes (אָבִיךְ [2×], אִמֵּךְ, אַחַיִךְ, אֵלַיִךְ)—` |
| 4 | `ch_03.json` | `3:4` | `analytical` | Hebrew `בַּדֶּרֶךְ` has definite article, not demonstrative `הַזֶּה`; supply bracket for `OAV` transparency | `for you [pl.] have not passed-over by this way formerly [lit. from yesterday the-day-before].”` | `for you [pl.] have not passed-over on [this] way formerly [lit. from yesterday the-day-before].”` |
| 5 | `ch_04.json` | `4:2` | `exegetical_note` | Misidentified Greek aorist active participle `Παραλαβὼν` as a singular imperative (only `σύνταξον` in v. 3 is imperative) | `Swete LXX alters both to singular imperatives Παραλαβὼν ... σύνταξον addressed to Joshua alone and drops δώδεκα ‘twelve’` | `Swete LXX alters both to a singular construction addressed to Joshua alone (aorist participle Παραλαβὼν ‘taking’ paired with singular imperative σύνταξον ‘command’ in v. 3) and drops δώδεκα ‘twelve’` |
| 6 | `ch_04.json` | `4:13` | `analytical` | Construct participle phrase `חֲלוּצֵי הַצָּבָא` rendered ambiguously as `equipped-for [armed-of] the army` | `about forty thousand equipped-for [armed-of] the army [host] crossed-over before [the] face of YHWH for battle, to [the] plains of Jericho.` | `about forty thousand equipped-ones [armed] of the army [host] crossed-over before [the] face of YHWH for battle, to [the] plains of Jericho.` |

---

## 7. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)`:**
  - `CH 1: 0 errors, 0 warnings`
  - `CH 2: 0 errors, 0 warnings`
  - `CH 3: 0 errors, 0 warnings`
  - `CH 4: 0 errors, 0 warnings`
- **`export_bible.check_curly_balance`:** `[]` on all `16/16` chapter-tier fields (`analytical`, `literary`, `dynamic`, `exegetical_note` across `ch_01`–`ch_04`).
- **Boundaries Respected:** Only `translations/ot/JOS/ch_01..04.json` and this report (`exports/audit/OT_JOS_01_04_fidelity_audit.md`) were modified/created. Zero changes to glossaries, other books, `ch_05..24.json`, or NT data/translations. `auditor_model` remains `""` on all 4 files.

**Status:** **Pass 2A COMPLETE — Ready for Pass 2B (Poetic Cadence / Clean-Room / Blind Back-Translation Audit).**
