# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — Joshua 1–4 (`JOS 1–4`)

> **Auditor Role:** Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Auditor  
> **Scope:** `json/ot/JOS/ch_01.json` through `ch_04.json` (`83` verses, `1,406` WLC/OSHB tokens)  
> **Stage 1 Blind Scratch File:** `<local-path>`  
> **Translator Model Preserved:** `Gemini Neon (XHigh)`  
> **Final `auditor_model` Stamp (all 4 chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance)  
> **Final Sign-Off Verdict:** **APPROVED & SIGNED OFF — `0 errors, 0 warnings` across all 4 chapters (`ch_01`–`ch_04`)**

---

## 1. Two-Stage Blind Methodology Confirmation

- **Stage 1 (Strict Blind Isolation):** Extracted exclusively `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) strings across all 83 verses (`ch_01`–`ch_04`). Zero access to WLC Hebrew source (`data/ot/JOS/`), `analytical` (`OAV`), `exegetical_note`, `brief_JOS.md`, `glossary_historical.json`, or Pass 2A/2B reports until after the blind back-translation and flag table were written verbatim to `stage1_blind_jos_01_04.md`.
- **Stage 2 (Source Reconciliation & Surgical Fixes):** Reconciled every blind flag directly against WLC/OSHB tokens, morphological tags, `brief_JOS.md`, `glossary_historical.json`, and prior Pass 2A/2B audit reports. Only genuine omissions, modal/sense shifts, internal inconsistencies, pronoun ambiguities, K/Q imprecisions, jarring colloquialisms, or overly stiff/wooden phrasings were edited (`17` content edits across `13` verses + `4` `auditor_model` stamps).

---

## 2. Final Chapter-by-Chapter Gate Verification

| Chapter | Verses | `H3068` (Src/`OAV`/`OLV`/`ODV`) | `LORD` | ASCII Quotes | Curly Balance (4 fields) | `is_poetry` | `\n`/`\r` | Single `[...]` `OLV`/`ODV` | `ODV` `shall` / Contr. | Stray MD in Notes | `auditor_model` Match | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_01`** | 18 | `10` / `10` / `10` / `10` | 0 | 0 | `[]` | `0/18` | 0 | 0 | `0` / `0` | 0 | **Yes** | **`0 errors, 0 warnings`** |
| **`ch_02`** | 24 | `6` / `6` / `6` / `6` | 0 | 0 | `[]` | `0/24` | 0 | 0 | `0` / `0` | 0 | **Yes** | **`0 errors, 0 warnings`** |
| **`ch_03`** | 17 | `6` / `6` / `6` / `6` | 0 | 0 | `[]` | `0/17` | 0 | 0 | `0` / `0` | 0 | **Yes** | **`0 errors, 0 warnings`** |
| **`ch_04`** | 24 | `14` / `14` / `14` / `14` | 0 | 0 | `[]` | `0/24` | 0 | 0 | `0` / `0` | 0 | **Yes** | **`0 errors, 0 warnings`** |
| **TOTAL** | **83** | **`36` / `36` / `36` / `36`** | **0** | **0** | **`[]` (16/16)** | **`0/83`** | **0** | **0** | **`0` / `0`** | **0** | **`4/4`** | **`0 errors, 0 warnings`** |

### Preserved Hard Locks (Post-Edit Verified)
- **`H3068`:** `36/36/36/36` (`OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`); **`0` `LORD`**.
- **`H136` (`3:11, 13`):** `Lord of all the earth` in all three tiers (`True`).
- **`H410` (`3:10`):** `living God` in all three tiers (`True`).
- **`1:14` `OLV` apposition:** `you—all the mighty warriors—` preserved verbatim (`True`).
- ***Ketiv/Qere* (`4/4`):** `2:13` (*my sisters*), `3:4` (*between yourselves and it*), `3:16` (*from Adam* / `ODV` *starting from the town of Adam* — **tightened in Pass 3 to reflect *Qere* `מֵאָדָם`!**), `4:18` (*the moment ... ascended* / *As soon as*).
- **Tier Differentiation (`OLV` ↔ `ODV`):** **`0` pairs** at `>= 0.85` sequence similarity across all 83 verses (`[]`).
- **Internal Consistency Fix (`2:18`/`2:21` `ODV`):** `crimson cord` harmonized across both verses (`True`).

---

## 3. Itemized Surgical Edits Applied in Pass 3 (`17` Content Edits + `4` Stamps)

| # | File | Ref | Field | Blind Flag & Hebrew Reconciliation | Before | After |
| :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `ch_01.json` | `1:6` | `literary` | **Real omission:** `לָתֵת לָהֶם` (*to give to them*) omitted in `OLV` | `...I pledged by oath to their fathers.` | `...I pledged by oath to their fathers to give to them.` |
| 2 | `ch_01.json` | `1:6` | `dynamic` | **Real omission:** `לָתֵת לָהֶם` (*to give them*) omitted in `ODV` | `...I pledged by oath to their ancestors.` | `...I pledged by oath to give their ancestors.` |
| 3 | `ch_01.json` | `1:8` | `literary` | **Clause-syntax fidelity:** `לְמַעַן תִּשְׁמֹר לַעֲשׂוֹת` is purposive (*so that*), not participial (`being careful`) | `...day and night, being careful to perform all that stands written within it.` | `...day and night, so that you take care to perform all that stands written within it.` |
| 4 | `ch_01.json` | `1:17` | `dynamic` | **Modal drift:** `כֵּן נִשְׁמַע אֵלֶיךָ` is an oath/promise (*we will obey*), weakened by `intend to obey` | `We obeyed Moses in everything, and we intend to obey you the same way.` | `We obeyed Moses in everything, and we will obey you the same way.` |
| 5 | `ch_02.json` | `2:10` | `dynamic` | **Idiom & omission:** `parched` is odd for a sea and dropped `מֵי` (*waters*); harmonized with `4:23` `ODV` | `We heard how Yahweh parched the Red Sea ahead of you...` | `We heard how Yahweh made the Red Sea’s waters run dry ahead of you...` |
| 6 | `ch_02.json` | `2:13` | `literary` | **Semantic narrowing:** `כָּל־אֲשֶׁר לָהֶם` includes dependents and possessions, not solely persons (`all who are theirs`); preserves K/Q `my sisters` | `...and all who are theirs, rescuing our lives from death.”` | `...and all that belongs to them, rescuing our lives from death.”` |
| 7 | `ch_02.json` | `2:13` | `dynamic` | **Semantic narrowing:** `everyone belonging to them` narrowed `כָּל־אֲשֶׁר לָהֶם`; preserves K/Q `my sisters` | `...and everyone belonging to them, and save us all from death.”` | `...and everything belonging to them, and save us all from death.”` |
| 8 | `ch_02.json` | `2:19` | `dynamic` | **Register / slang:** `carry zero blame` sounded jarring/corporate inside a solemn oath | `...and we carry zero blame.` | `...and we remain free of blame.` |
| 9 | `ch_02.json` | `2:21` | `dynamic` | **Internal inconsistency:** `ODV` read `crimson cord` in `2:18` vs `scarlet cord` in `2:21` for identical `תִּקְוַת הַשָּׁנִי` | `...she tied the scarlet cord in the window.` | `...she tied the crimson cord in the window.` |
| 10 | `ch_02.json` | `2:22` | `dynamic` | **Number fidelity:** `בְּכָל־הַדֶּרֶךְ` is singular (*the entire road* toward the Jordan fords), not plural `every road` | `Although the search party combed every road, they failed to find them.` | `Although the search party combed the entire road, they failed to find them.` |
| 11 | `ch_03.json` | `3:16` | `dynamic` | **K/Q precision:** `near the town of Adam` blurred Masoretic *Qere* `מֵאָדָם` (*from Adam*) back toward *Ketiv* `בְּאָדָם` | `...far away, near the town of Adam beside Zarethan...` | `...far away, starting from the town of Adam beside Zarethan...` |
| 12 | `ch_03.json` | `3:16` | `exegetical_note` | Sync parenthetical note with updated `ODV` wording | `smoothed naturally in ODV as ‘near the town of Adam’` | `rendered in ODV as ‘starting from the town of Adam’` |
| 13 | `ch_04.json` | `4:5` | `literary` | **Interpretive addition:** `עִבְרוּ` literally means *Pass over*, not `Go back` | `“Go back ahead of the ark of Yahweh your God...` | `“Pass over ahead of the ark of Yahweh your God...` |
| 14 | `ch_04.json` | `4:13` | `dynamic` | **Sense shift:** `marched past Yahweh` suggested a reviewing stand rather than `לִפְנֵי יְהוָה` (*before Yahweh*) | `...marched past Yahweh into battle on the plains of Jericho.` | `...marched before Yahweh into battle on the plains of Jericho.` |
| 15 | `ch_04.json` | `4:14` | `literary` | **Pronoun ambiguity:** `throughout his lifetime` attached to nearest antecedent `Moses` rather than Joshua (`כָּל־יְמֵי חַיָּיו`) | `...and they held him in awe as they had held Moses in awe throughout his lifetime.` | `...and throughout his lifetime they held him in awe just as they had held Moses in awe.` |
| 16 | `ch_04.json` | `4:18` | `literary` | **Awkward cadence:** `as formerly` read stiffly at the climax of the returning flood | `...and spilled over every bank as formerly.` | `...and spilled over every bank as they had before.` |
| 17 | `ch_04.json` | `4:24` | `literary` | **Wooden Hebraism:** `through all days` (`כָּל־הַיָּמִים`) read unnaturally | `...revere Yahweh your God through all days.”` | `...revere Yahweh your God for all time.”` |

*(Plus `auditor_model` stamped identically across `ch_01.json`, `ch_02.json`, `ch_03.json`, and `ch_04.json`.)*

---

## 4. Notable Stage 1 Blind Flags Verified Faithful (No Edit Needed)

- **`1:8` `OLV` `your paths`:** Verified plural construct `דְּרָכֶךָ` (`HNcbpc/Sp2ms`).
- **`1:8` `OLV`/`ODV` `act wisely and succeed`:** Glossary lock for `H7919` (`תַּשְׂכִּיל`).
- **`1:14` `east of the Jordan`:** Accurate contextual disambiguation of `בְּעֵבֶר הַיַּרְדֵּן` (explicitly confirmed by `מִזְרַח הַשָּׁמֶשׁ` in `1:15`).
- **`2:4` `them`:** MT carries singular suffix `וַתִּצְפְּנוֹ`; `OAV` prints `him [each of them]`, `OLV`/`ODV` follow LXX/Syr/Vg plural `them`, and `exegetical_note` documents the crux thoroughly.
- **`3:6` `ODV` `cross over ahead of the people`:** Directly translates `וְעִבְרוּ לִפְנֵי הָעָם`.
- **`3:12` abrupt insertion of 12-man command:** Reflects actual Hebrew text structure resumed in ch. 4.
- **`4:9` `also erected`:** Deliberate commitment to the second set of 12 stones inside the Jordan (`בְּתוֹךְ הַיַּרְדֵּן`).
- **`4:21` `their fathers`:** Reflects exact MT 3rd pl. possessive `אֶת־אֲבוֹתָם` inside 2nd pl. address.
- **`4:23` `you` → `us` pronoun shift:** Faithfully preserves the famous generational Hebrew pronoun shift (`עַד־עָבְרְכֶם` → `עַד־עָבְרֵנוּ`).

---

## 5. Boundary Compliance

- **Files modified:** ONLY `translations/ot/JOS/ch_01.json` through `ch_04.json`.
- **Files created:** Stage 1 blind scratch (`stage1_blind_jos_01_04.md`) and this report (`exports/audit/BACKTRANS_JOS_01_04.md`).
- **Untouched:** `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS/ch_05..24.json`, `JDG`, `data/nt/`, and `translations/nt/`.

**Sign-Off:** **Joshua 1–4 (`JOS 1–4`, 83 verses) is finalized, stamped, and cleared for production export.**
