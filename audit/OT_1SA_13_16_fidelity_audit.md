# Pass 2A Fidelity & Lexical Audit Report — 1 Samuel 13–16 (`1SA 13–16`)

- **Scope:** 4 chapters (`ch_13.json` – `ch_16.json`), **133 verses**, **2,102 WLC/OSHB Hebrew tokens**
- **Governance:** `CHARTER.md` v2.0 • `data/ot/1SA/brief_1SA.md` • `data/ot/glossary_historical.json` (183 locked entries)
- **Status:** **PASS — 0 errors, 0 warnings** (`export_bible.audit_ot_chapter` across all 4 chapters; **7 surgical edits applied**)
- **`auditor_model`:** Intentionally left `""` on all 4 chapters (reserved for Pass 3).

---

## 1. Quantitative Verification Matrix

| Chapter | Verses | WLC Tokens | `is_paragraph_start` | `H3068` (`MT`/`OAV`/`OLV`/`ODV`) | `H430` | K/Q (vv/pairs) | Swete LXX Aligned | Poetry vv / Lines | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---|---:|---:|---:|---:|---|---|---|
| **13** | 23 | 355 | 4 (`1, 13, 15, 19`) | **`6 / 6 / 6 / 6`** | 1 (`13`) | `2 / 2` (`8, 19`) | `22 / 23` (`13:1` omitted in B) | `0` | `0 err / 0 warn` | `""` |
| **14** | 52 | 845 | 13 (`1, 6, 8, 13, 17, 20, 25, 36, 37, 41, 46, 49, 52`) | **`13 / 13 / 13 / 13`** | 8 (`15, 18 [2×], 36, 37, 41, 44, 45`) | `2 / 3` (`27, 32 [2×]`) | `52 / 52` | `0` | `0 err / 0 warn` | `""` |
| **15** | 35 | 529 | 12 (`1, 2, 4, 10, 16, 17, 20, 24, 27, 32, 33, 34`) | **`28 / 28 / 28 / 28`** | 3 (`15, 21, 30`) | `1 / 1` (`16`) | `35 / 35` | **`2` vv / `9` lines** (`15:22`: 5/5/5; `15:23`: 4/4/4) | `0 err / 0 warn` | `""` |
| **16** | 23 | 373 | 5 (`1, 3, 13, 14, 17`) | **`16 / 16 / 16 / 16`** | 3 (`15, 16, 23`) | `0 / 0` | `23 / 23` | `0` | `0 err / 0 warn` | `""` |
| **Total** | **133** | **2,102** | **34** | **`63 / 63 / 63 / 63`** | **15** | **`5 / 6`** | **`132 / 133`** | **`2` vv / `9` lines** | **`0 err / 0 warn`** | **`""`** |

### Additional Mechanical Gate Summary
- **All-caps `LORD`:** `0` across all 3 tiers (`133` verses).
- **`H3068` / `H3069` / `H3050` / `H136` / `H7585`:** `H3068 = 63` exact; `H3069 = 0`; `H3050 = 0`; `H136 = 0`; `H7585 = 0`.
- **`15:2` Divine Title Lock:** `יְהוָה צְבָאוֹת` rendered `YHWH of Hosts` (`OAV`) / `Yahweh of Hosts` (`OLV`/`ODV`).
- **Poetry & Lineation Lock:** `15:22` (`is_poetry: true`, **`5/5/5`**), `15:23` (`is_poetry: true`, **`4/4/4`**); `15:33` and all other **`131`** verses strictly `is_poetry: false` with `0` `\n`.
- **Single Brackets `[...]` in `OLV`/`ODV`:** `0`.
- **Straight ASCII Quotes (`'`/`"`):** `0` across `OAV`, `OLV`, `ODV`, and `exegetical_note`.
- **Chapter-Level Curly Quote Balance (`check_curly_balance`):** **100% balanced** on all 4 chapters across all 4 text fields.
- **Stray Markdown `*`/`_` in `exegetical_note`:** `0`.
- **`shall` or Contractions in `ODV`:** `0`.
- **Internal Filenames / Raw JSON Keys in Notes:** `0`. (Note: chapter-opening audit headers in `13:1, 14:1, 15:1, 16:1` match the established house style of `1SA 12:1` and were verified 100% accurate against WLC verse counts, token counts, `H3068`, `H430`, K/Q, and DSS bounds.)
- **Word-Count Ratio Range (`len(eng_words) / heb_tokens`):** **`[1.09, 3.50]`** — strictly within `[0.85, 4.20]`.
- **Automated OSHB Gloss Trap Check:** `0` leaked glosses (`forasmuch`, `Leb Qamay`, `kinsfolk`, `partridge`, `dragon-spring`, `Rôsh`, `thou`/`thee`/`thy`, `Pe-nehasi`, `eat` for `לָחַם`).

---

## 2. Hard-Lock Verification Details

### 2.1 *Ketiv/Qere* Registry (`5` vv / `6` pairs)
All 5 verses follow Masoretic *Qere* in `OAV`, `OLV`, and `ODV` and explicitly document both `Ketiv` and `Qere` in `exegetical_note`:
1. **`13:8`** — `Ketiv` `וייחל` / `Qere` `וַיּוֹחֶל` (*and he waited*) — **Verified.**
2. **`13:19`** — `Ketiv` `אמר` / `Qere` `אָמְרוּ` (*for the Philistines said*) — **Verified.**
3. **`14:27`** — `Ketiv` `ותראנה` / `Qere` `וַתָּאֹרְנָה` (*and his eyes grew bright*) — **Verified.**
4. **`14:32` (pair 1/2)** — `Ketiv` `ויעש` / `Qere` `וַיַּעַט` (*and swooped upon*) — **Verified.**
5. **`14:32` (pair 2/2)** — `Ketiv` `שלל` / `Qere` `הַשָּׁלָל` (*the plunder*) — **Verified.**
6. **`15:16`** — `Ketiv` `ויאמרו` / `Qere` `וַיֹּאמֶר` (*and he [Saul] said to him*) — **Verified.**

### 2.2 Confirmed OSHB Morphological Overrides & Key Cruces
- **`Sp2fs` pausal `2ms` mis-tags (4/4 verified):**
  - `13:13` `צִוָּךְ` (`HVpp3ms/Sp2fs`) → rendered 2ms (*commanded you*), override noted.
  - `14:7` `לָךְ` (`HR/Sp2fs`) → rendered 2ms (*for yourself*), override noted.
  - `15:26` `עִמָּךְ` (`HR/Sp2fs`) → rendered 2ms (*with you*), override noted.
  - `16:16` `לָךְ` (`HR/Sp2fs`) → rendered 2ms (*for you*), override noted.
- **`Sp2mp` singular mis-tag (1/1 verified):** `16:3` `אוֹדִיעֲךָ` (`HVhi1cs/Sp2mp`) → rendered 2ms (*to you*), override noted.
- **Genuine `HTa` `אַף` (`14:30`):** `H637` (`HTa`) confirmed genuine particle (*How much more*).
- **Major Textual & Theological Cruces:**
  - `13:1` — Transparent MT regnal formula without invented tens-digits; Swete LXX (`B`) omission & zero DSS attestation documented.
  - `14:18` — MT *ark of God* retained in main tiers; Swete LXX (`B`) *ephod* reading documented.
  - `14:41` — MT terse *tāmîm* retained; Swete LXX (`B`) long Urim/Thummim (*δήλους* / *ὁσιότητα*) prayer documented.
  - `15:22–23` — Exact `5+4 = 9` cola parity, clean-room original wording (zero KJV/commercial cliché echoes), locked `H8655` `תְּרָפִים` (*household-idols [teraphim]* / *household idols* / *household gods*).
  - `15:29` — `נֵצַח יִשְׂרָאֵל` (*Glory [Eminence / Enduring-One]* / *Glory* / *Splendor*) harmonized dialectically with `15:11, 35` (`נָחַם`).
  - `16:7` — Clean-room original rendering of `לַעֵינַיִם` / `לַלֵּבָב` (zero commercial *“outward appearance”* cliché echo).
  - `16:14–16, 23` — Consistent *harmful spirit* (`OAV`/`OLV`) / *troubling spirit* (`ODV`) rendering for `רוּחַ־רָעָה` / `רוּחַ הָרָעָה`.

### 2.3 Qumran / DSS Extant Bounds Audit
- **`ch 13`:** Zero positive DSS citations; `13:1` explicitly notes no Qumran scroll (`1Q7`, `4Q51`, `4Q52`, `4Q53`) is extant. **Verified.**
- **`ch 14`:** `4Q51` (`4QSamᵃ`) cited strictly at `14:24–25, 28–34, 47–51`; `4Q52` (`4QSamᵇ`) cited strictly at `14:41–42`. **Verified.**
- **`ch 15`:** `4Q51` (`4QSamᵃ`) cited strictly at `15:20–21, 24–32`; `4Q52` (`4QSamᵇ`) cited strictly at `15:18`. Neither cited at `15:22–23`. **Verified.**
- **`ch 16`:** `4Q52` (`4QSamᵇ`) cited strictly at `16:1–11`; `4Q51` (`4QSamᵃ`) never falsely cited as extant (only explicitly disclaimed as absent in `16:1, 7`). **Verified.**

---

## 3. Itemized Surgical Edits Applied (`7` Edits Across `4` Chapters)

| # | Ref | Field(s) | Issue Identified | Before → After |
|---:|---|---|---|---|
| 1 | `13:21` | `dynamic`, `exegetical_note` | `ODV` double-rendered the two Hebrew words `וְלִשְׁלֹשׁ קִלְּשׁוֹן` as **both** *“one-third of a shekel”* **and** *“pitchforks”*, blending two mutually exclusive philological readings. | `ODV`: *“...to sharpen axes, pitchforks, or reset an ox-goad.”* → *“...to sharpen axes or reset an ox-goad.”* Note updated to state cleanly that `OLV`/`ODV` adopt the rate reading while `OAV` retains the traditional *‘three-pronged pitchfork’* rendering. |
| 2 | `14:30` | `analytical` | `OAV` rendered Qal qatal `רָבְתָה` (*been great / multiplied*) with English comparative *“greater”* and `has not` instead of counterfactual `would not` matching `13:13` (`כִּי עַתָּה`). | `OAV`: *“For now has not [the] slaughter among the Philistines been greater?”* → *“For now would not [the] slaughter among the Philistines have been great [lit. multiplied]?”* |
| 3 | `15:18` | `exegetical_note` | Note glossed `עַד כַּלּוֹתָם אֹתָם` as *“impersonal ‘until they are completely consumed’”*, blurring that 3mp suffix `-ām` on `כַּלּוֹתָם` refers to Israel finishing Amalek (`אֹתָם`). | Updated to: *“(literally ‘until their [Israel’s] finishing them [Amalek]’ = ‘until they are completely consumed’; ...)”* |
| 4 | `15:20` | `exegetical_note` | **Inaccurate cross-reference:** Note cited `cf. 1 Sam 15:15` for emphatic/asseverative `אֲשֶׁר` (*‘indeed / surely’*), but `15:15` (`אֲשֶׁר חָמַל הָעָם`) uses causal `אֲשֶׁר` (*‘for / because’*). | Updated to: *“Rare asseverative/conjunctive opening אֲשֶׁר (‘indeed / surely,’ contrasting with causal אֲשֶׁר in v. 15; see BDB אֲשֶׁר 8c) introduces...”* |
| 5 | `15:23` | `analytical` (line 4) | Unbracketed *“also”* had no Hebrew counterpart in `וַיִּמְאָסְךָ מִמֶּלֶךְ`, while the initial wayyiqtol `וַ` consecutive was omitted. | *“he has also rejected you from [being] king.””* → *“and he has rejected you from [being] king.””* (**`4/4/4` line parity preserved.**) |
| 6 | `15:32` | `exegetical_note` | `OLV`/`ODV` interpret `וַיֹּאמֶר אֲגָג` as inner speech (*“saying to himself”* / *“thinking”*) without noting MT’s plain verb of speaking. | Appended: *“MT simply reads וַיֹּאמֶר אֲגָג (‘and Agag said,’ understood as inner speech in OLV/ODV).”* |
| 7 | `16:18` | `analytical` | `OAV` left implied adjective *“handsome”* unbracketed in `וְאִישׁ תֹּאַר` (`H376` + `H8389`, *“man of form/figure”*). | *“and a man of handsome-form,”* → *“and a man of [handsome] form,”* |

---

## 4. Final Sign-Off

All 4 files (`ch_13.json` – `ch_16.json`) pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**, exact `H3068 = 63/63/63`, exact poetic cola parity (`15:22` = `5/5/5`, `15:23` = `4/4/4`), verified `Ketiv/Qere` (`5` vv / `6` pairs), strictly bounded DSS attestation, balanced curly quotes, clean-room originality, and `auditor_model: ""`. Ready for Pass 2B / Pass 3.
