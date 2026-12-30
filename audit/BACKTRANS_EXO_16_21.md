# Wave E2 Pass 3: Two-Stage Blind Back-Translation Audit — Exodus 16–21 (`EXO 16–21`)

> **Scope:** 6 chapters, **167 verses** (`EXO 16`: 36 · `17`: 16 · `18`: 27 · `19`: 25 · `20`: 26 · `21`: 37)
> **Method:** Strict Two-Stage Blind Back-Translation Protocol
> - **Stage 1 (BLIND):** Read ONLY `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 167 verses (`ch_16.json`–`ch_21.json`), with zero exposure to WLC Hebrew, OSHB morphology, `analytical` (`OAV`), or `exegetical_note`.
> - **Stage 2 (UNBLIND):** Cross-checked every Stage 1 observation against `data/ot/EXO/ch_16..21.json`, `OAV`, `exegetical_note`, `brief_16_27.md`, `glossary_pentateuch.json`, `CHARTER.md` v2.0, `OT_EXO_16_21_fidelity_audit.md` (Pass 2A), and `OT_EXO_16_21_literary_audit.md` (Pass 2B).
> **Surgical Edits Applied:** **15 edits** (`6` `OLV`, `9` `ODV`, `0` `OAV`, `0` `exegetical_note`) across 5 chapters (`ch_16`: 2 · `ch_17`: 1 · `ch_18`: 4 · `ch_19`: 4 · `ch_20`: 0 · `ch_21`: 4).
> **Post-Edit Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`EXO 16–21`).
> **`auditor_model` Stamped:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_16.json`–`ch_21.json`.

---

## 1. Per-Chapter Summary & Hard-Lock Gate Status

| Chapter | Verses | `OLV` Edits | `ODV` Edits | Total Edits | `H3068` (MT / OAV / OLV / ODV) | Curly `“ ”` | `audit_ot_chapter` | `auditor_model` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 16`** | 36 | 0 | 2 | **2** | `22 / 22 / 22 / 22` | `42 / 42` | `0 err, 0 warn` | Stamped |
| **`EXO 17`** | 16 | 0 | 1 | **1** | `8 / 8 / 8 / 8` (+ `H3071`, `H3050`) | `30 / 30` | `0 err, 0 warn` | Stamped |
| **`EXO 18`** | 27 | 2 | 2 | **4** | `6 / 6 / 6 / 6` | `22 / 22` | `0 err, 0 warn` | Stamped |
| **`EXO 19`** | 25 | 1 | 3 | **4** | `18 / 18 / 18 / 18` | `24 / 24` | `0 err, 0 warn` | Stamped |
| **`EXO 20`** | 26 | 0 | 0 | **0** | `9 / 9 / 9 / 9` | `12 / 12` | `0 err, 0 warn` | Stamped |
| **`EXO 21`** | 37 | 3 | 1 | **4** | `0 / 0 / 0 / 0` | `3 / 3` | `0 err, 0 warn` | Stamped |
| **TOTAL** | **167** | **6** | **9** | **15** | **`63 / 63 / 63 / 63`** | **`133 / 133`** | **`0 err, 0 warn`** | **6 / 6** |

### Hard-Lock Verification Matrix (Post-Edit)
- **`H3068` (`יהוה`):** `22 / 8 / 6 / 18 / 9 / 0` = **`63`** exact match across MT, `OAV`, `OLV`, and `ODV`.
- **`17:15` `H3071`:** `“YHWH [Is] My Banner.”` (`OAV`) / `“Yahweh Is My Banner.”` (`OLV`/`ODV`) — intact.
- **`17:16` `H3050` & Poetry Parity:** `Yah` in `OAV`, `OLV`, and `ODV`; `is_poetry: true`; **`3 / 3 / 3`** lines — intact.
- **K/Q Apparatus Notes:** `16:2`, `16:7`, and `21:8` (`לא`/`לוֹ`) explicitly document both *Ketiv* and *Qere* — intact.
- **Lexical & Pass 2A Locks:** `20:13` `murder` (all tiers), `19:18` `billowing` (`ODV`), `20:25` zero `"iron"` (all tiers) — intact.
- **Mechanical Cleanliness:** `0` `LORD`/`Jehovah` in main text; `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes (`'`/`"`); `100%` chapter-balanced curly double quotes (`“ ”`) and curly single quotes (`‘ ’`, accounting for word-internal apostrophes and plural possessives); `0` stray markdown `*`/`_`; `0` `shall` and `0` contractions in `ODV`; `0` accidental doubled words; `0` archaisms in `OLV`/`ODV`.

---

## 2. Key Blind Back-Translation Catches

1. **Critical Legal Referent Misdirection — `EXO 21:31` (`OLV`):** Reading blind without Hebrew, *“If it gores a man’s son or daughter, he shall be dealt with according to this same rule”* points **`he`** toward the victim’s father (*“a man”*) instead of the **negligent ox owner** (`יֵעָשֶׂה לּוֹ`). Removing the unmotivated `a man’s` (absent in MT `אוֹ־בֵן יִגָּח אוֹ־בַת יִגָּח`) and naming `the owner` restores the exact Israelite legal safeguard highlighted in the note.
2. **Three-Pronoun Collision — `EXO 18:11` (`OLV`):** Reading blind, *“greater than all the gods; for in the very matter where **they** acted arrogantly against **them**, **he** proved greater”* forced backtracking and grammatically linked `they` to the closest plural noun, **`all the gods`**, instead of the Egyptians. Specifying `the Egyptians` and `Israel` resolves the collision cleanly while keeping `1× Yahweh` exact.
3. **Referent Jump Across Sentences — `EXO 19:13` (`OLV` & `ODV`):** Immediately after describing the trespasser (*“such a one … that one”* / *“that trespasser … it”*), both tiers jumped abruptly to *“**they** may come up to the mountain.”* Naming `the people` clarifies MT `הֵמָּה` against the singular offender.
4. **Alternating Male Pronouns — `EXO 21:19` (`OLV`):** *“if **he** gets up … the striker shall be cleared; **he** shall pay only for **his** lost time and ensure that **he** is thoroughly healed”* alternated victim and attacker across four consecutive pronouns. Naming `the injured man` / `the man’s` eliminates all ambiguity.
5. **Nuance, Consistency & Register Polish:** Fixed `16:7` `ODV` overwrought gloss (*“against him—Yahweh himself!”* → `against Yahweh` + `your complaints` matching `16:8, 9, 12`), `16:16` `ODV` person clash (`he needs … your tent` → `his tent`, matching `בְּאָהֳלוֹ`), `17:12` `ODV` `יָד` lexical shift (`arms` → `hands`), `18:6` `OLV` chronological jump (`sent word` → `sent word ahead`), `18:14` `ODV` corporate jargon (`system you are using` → `what is this that you are doing`), `18:23` `ODV` softened verb (`approves it` → `directs you to do it` for `וְצִוְּךָ אֱלֹהִים`), `19:2` `ODV` same-sentence flip (`Wilderness … desert` → `Wilderness … wilderness`), `19:16` `ODV` softened terror (`trembled in awe` → `trembled with fear` for `וַיֶּחֱרַד`), `21:21` `ODV` awkward phrasing (`his own financial loss` → `represents his own money`), and `21:32` `OLV` number clash (`male or female slave … their master` → `the slave’s master`).

---

## 3. Itemized Surgical Edits Applied (15 Edits)

| # | Ref | Tier | Category | Before | After | Source Verification |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | **`EXO 16:7`** | `ODV` | Gloss / Consistency | because he has heard your grumbling against him—Yahweh himself! After all, who are we that you should grumble against us?” | because he has heard your complaints against Yahweh. After all, who are we that you should grumble against us?” | Removes intrusive gloss on `עַל־יְהוָה` while keeping `H3068` (`2×`); pluralizes `תְּלֻנֹּתֵיכֶם` (`complaints`) to match `16:8, 9, 12` `ODV`. |
| 2 | **`EXO 16:16`** | `ODV` | Pronoun Person | ‘Each of you is to gather as much as he needs to eat—one omer for each person, according to the number of people living in your tent.’” | ‘Each of you is to gather as much as he needs to eat—one omer for each person, according to the number of people living in his tent.’” | Eliminates `he` → `your` shift; matches MT 3ms suffix `בְּאָהֳלוֹ` (*in his tent*). |
| 3 | **`EXO 17:12`** | `ODV` | Lexical Echo | When Moses’s arms grew heavy with exhaustion, they brought a stone and set it under him to sit on. | When Moses’s hands grew heavy with exhaustion, they brought a stone and set it under him to sit on. | Restores 3-fold `יָד` (`hands`) repetition matching `וִידֵי`, `בְיָדָיו`, `יָדָיו` in the same verse. |
| 4 | **`EXO 18:6`** | `OLV` | Sequence Clarity | And he sent word to Moses, “I, your father-in-law Jethro, am coming to you, along with your wife and her two sons with her.” | And he sent word ahead to Moses, “I, your father-in-law Jethro, am coming to you, along with your wife and her two sons with her.” | Smooths anterior/resumptive transition following v. 5 (*arriving where Moses was encamped*), aligning naturally with `ODV`. |
| 5 | **`EXO 18:11`** | `OLV` | Pronoun Collision | Now I know that Yahweh is greater than all the gods; for in the very matter where they acted arrogantly against them, he proved greater.” | Now I know that Yahweh is greater than all the gods; for in the very matter where the Egyptians acted arrogantly against Israel, he proved greater.” | Eliminates ambiguous `they … them … he` sequence where English syntax falsely links `they` to `all the gods` (matches `ODV` clarity and keeps `1× Yahweh`). |
| 6 | **`EXO 18:14`** | `ODV` | Register | “What is this system you are using with the people? | “What is this that you are doing with the people? | Replaces anachronistic corporate jargon (`system`) with natural rendering of `מָה־הַדָּבָר הַזֶּה אֲשֶׁר אַתָּה עֹשֶׂה לָעָם`. |
| 7 | **`EXO 18:23`** | `ODV` | Lexical Fidelity | If you follow this plan and God approves it, you will be able to bear the strain, | If you follow this plan and God directs you to do it, you will be able to bear the strain, | Restores active personal force of Piel `וְצִוְּךָ אֱלֹהִים` (*commands/directs you*, `H6680`), avoiding passive softening (`approves`). |
| 8 | **`EXO 19:2`** | `ODV` | Lexical Echo | they entered the Wilderness of Sinai and set up camp in the desert; Israel camped right there in front of the mountain. | they entered the Wilderness of Sinai and set up camp there in the wilderness; Israel camped right in front of the mountain. | Eliminates jarring same-sentence switch `Wilderness` → `desert`, mirroring MT `מִדְבַּר סִינַי … בַּמִּדְבָּר`. |
| 9 | **`EXO 19:13`** | `OLV` | Referent Jump | When the ram’s horn draws out a long blast, they may come up to the mountain.’” | When the ram’s horn draws out a long blast, the people may come up to the mountain.’” | Disambiguates `הֵמָּה` after singular `the offender … such a one … that one`. |
| 10 | **`EXO 19:13`** | `ODV` | Referent Jump | Only when the ram’s horn sounds a long blast may they come up to the mountain.’” | Only when the ram’s horn sounds a long blast may the people come up to the mountain.’” | Disambiguates `הֵמָּה` after singular `that trespasser … it`. |
| 11 | **`EXO 19:16`** | `ODV` | Lexical Nuance | Everyone in the camp trembled in awe. | Everyone in the camp trembled with fear. | Preserves dread/alarm force of `וַיֶּחֱרַד` (`חָרַד H2729`), matching `20:18–19` panic and avoiding softened `awe`. |
| 12 | **`EXO 21:19`** | `OLV` | Pronoun Collision | if he gets up and walks outside leaning on his staff, the striker shall be cleared; he shall pay only for his lost time and ensure that he is thoroughly healed. | if the injured man gets up and walks outside leaning on his staff, the striker shall be cleared; he shall pay only for the man’s lost time and ensure that he is thoroughly healed. | Eliminates confusing alternating `he` / `his` / `he` pronouns between striker and victim. |
| 13 | **`EXO 21:21`** | `ODV` | Idiom Clarity | the owner is not to be punished, since the slave is his own financial loss. | the owner is not to be punished, since the slave represents his own money. | Fixes illogical English (*the slave* is not a *loss* while surviving) and brings `ODV` closer to `כִּי כַסְפּוֹ הוּא`. |
| 14 | **`EXO 21:31`** | `OLV` | Legal Referent | If it gores a man’s son or daughter, he shall be dealt with according to this same rule. | If it gores a son or a daughter, the owner shall be dealt with according to this same rule. | Removes unmotivated `a man’s` (absent in MT `אוֹ־בֵן … אוֹ־בַת`) and fixes critical ambiguity so `he` cannot mis-point to the victim’s father instead of the negligent owner (`לּוֹ`). |
| 15 | **`EXO 21:32`** | `OLV` | Pronoun / Order | If the ox gores a male slave or a female slave, the owner shall give to their master thirty shekels of silver, and the ox shall be stoned. | If the ox gores a male slave or a female slave, the owner shall give thirty shekels of silver to the slave’s master, and the ox shall be stoned. | Removes singular-`their` inconsistency with the rest of `OLV` ch. 21 and smooths dative word order. |

---

## 4. Stage 1 Blind Observations Adjudicated as Non-Defects (No Edit Applied)

- **`EXO 16:4` `ODV` (`instructions` pl. vs. sg. `בְּתוֹרָתִי`):** Natural dynamic idiom for `torah`; `OLV` retains exact singular `instruction`.
- **`EXO 16:20` vs. `16:24` `OLV` (`worms` vs. `maggots`):** Verified intentional MT lexical variation — `תּוֹלָעִים` (`16:20`) vs. `רִמָּה` (`16:24`), both documented in notes.
- **`EXO 16:29` `ODV` (`as a gift`):** Clear dynamic unpacking of `נָתַן לָכֶם הַשַּׁבָּת` and explicitly echoed in the note.
- **`EXO 16:34` (`before the testimony` / `covenant tablets`):** Known MT prolepsis (`לִפְנֵי הָעֵדֻת`), faithfully preserved and explained in the note.
- **`EXO 17:3` `OLV` (`to kill me`):** Vivid MT 1sg collective shift (`אֹתִי`), preserved in `OAV`/`OLV` and smoothed in `ODV`.
- **`EXO 17:13` `ODV` (`Amalek and his army`):** Accurately reflects MT `אֶת־עֲמָלֵק וְאֶת־עַמּוֹ` and bridges smoothly to `Amalek` in vv. 14 & 16.
- **`EXO 18:2` `OLV` (`after she had been sent home`):** Faithfully mirrors MT passive-nominal `אַחַר שִׁלּוּחֶיהָ`; `ODV` supplies `whom Moses had previously sent back home`.
- **`EXO 19:8–9` (double reporting clause):** Genuine MT *Wiederaufnahme* (resumptive frame), explained in `19:9` note.
- **`EXO 19:24` (`Yahweh … he will break out`):** Exact MT 3rd-person self-reference (`אֶל־יְהוָה פֶּן־יִפְרָץ־בָּם`).
- **`EXO 20:11` `ODV` (`declared it holy`):** Explicitly approved dynamic gloss in `glossary_pentateuch.json` (`קָדַשׁ H6942`).
- **`EXO 20:23` `ODV` (`anything to rival me`):** Faithfully follows Masoretic *athnach* pause after `אִתִּי`, explicitly explained in `20:23` note.
- **`EXO 20:24` `ODV` (`honored`):** Retained per Pass 2A §3.5 note (`OAV`/`OLV` retain `remembered`).
- **`EXO 21:12, 15, 17` `ODV` (`them`/`their`):** Retained per Pass 2A §3.5 decision to avoid churn in idiomatic contemporary English.
- **`EXO 21:26–27` `OLV` (`his eye`/`his tooth`):** Inclusive MT 3ms suffix documented in notes; `ODV` removes `his`.

---

## 5. Final Sign-Off

- **Automated Gate (`export_bible.audit_ot_chapter`, post-edit & post-stamp):**
  - `EXO 16`: `0 err, 0 warn` | `H3068: 22/22/22/22`
  - `EXO 17`: `0 err, 0 warn` | `H3068: 8/8/8/8` (+ `17:15 H3071`, `17:16 H3050 Yah`, `3/3/3` poetry)
  - `EXO 18`: `0 err, 0 warn` | `H3068: 6/6/6/6`
  - `EXO 19`: `0 err, 0 warn` | `H3068: 18/18/18/18`
  - `EXO 20`: `0 err, 0 warn` | `H3068: 9/9/9/9`
  - `EXO 21`: `0 err, 0 warn` | `H3068: 0/0/0/0`
- **`auditor_model` (all 6 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Scope Verified:** Only `translations/ot/EXO/ch_16.json`–`ch_21.json` and `exports/audit/BACKTRANS_EXO_16_21.md` modified; zero other chapters or NT files touched.
- **Status:** **WAVE E2 PASS 3 COMPLETE — `EXO 16–21` CLEARED.**
