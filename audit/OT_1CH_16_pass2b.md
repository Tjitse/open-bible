# Pass 2B Audit Report — 1 Chronicles (`1CH`) Chapter 16 (Solo Poetry Batch)

- **Target file:** `json/ot/1CH/ch_16.json` (`43` verses, `409` WLC tokens)
- **Stage:** Pass 2B — Literary Polish, Register & Clean-Room Originality Audit
- **Status:** **PASS — `audit_ot_chapter` = `([], [])`, `auditor_model` left `""` (unstamped for Pass 3)**

## 1. Summary of Quantitative & Structural Checks

| Gate | Result |
|---|---|
| `export_bible.audit_ot_chapter('1CH', 16, src, tr)` | **`([], [])`** |
| Verse count / prose boundaries | `43` vv (`16:1–7` & `16:37–43`, incl. `16:41`, `is_poetry: false`, `0` `\n`) |
| Poetic boundaries & exact line counts (`16:8–36`) | **`29` vv / `62` lines exact in ALL 3 tiers** (`26×2` at `vv. 8–28, 30–34` + `2×3` at `vv. 29, 36` + `1×4` at `v. 35`) |
| Divine name (`H3068`) | **`25`** `YHWH` (`OAV`) / **`25`** `Yahweh` (`OLV`) / **`25`** `Yahweh` (`ODV`) / **`0`** `LORD` |
| `H430` / `H136` / `H3050` / `K/Q` | `10` (plural *gods* in `16:25–26`) / `0` / `0` / `0/0` |
| `16:24` `LXX-B` omission note | Intact (Swete Codex Vaticanus blank explicitly documented) |
| Qumran / DSS citations | **`0`** (zero extant Qumran fragments of `1CH`) |
| Register & hygiene (`behold`, `shall`, contractions, straight quotes, `*`/`_`, doubled words, `[...]` in `OLV`/`ODV`, meta-language) | **`0` hits** across all 4 fields (`analytical`, `literary`, `dynamic`, `exegetical_note`) |
| Curly quote balance | **100% balanced** (`“ ”` and `‘ ’`; `patriarchs’` in `v. 20` and `Moses’` in `v. 39` verified as valid possessives) |
| `auditor_model` | `""` (left unstamped for Pass 3) |

## 2. Itemized Surgical Edits Applied (`22` Replacements in `ch_16.json`)

### A. Register & Meta-Language Fixes (Hard Gates)
- **`16:30` `OLV`:** `it shall not be shaken.` → `it will not be shaken.` (eliminated `shall`).
- **`16:33` `OAV`:** `Then shall [the] trees` → `Then will [the] trees` (eliminated `shall`).
- **`16:33` `OLV`:** `Then the trees of the forest shall sing for joy` → `Then the trees of the forest will sing for joy` (eliminated `shall`).
- **`16:34` `exegetical_note`:** `Crucial lexical lock:` → `Key lexical precision:` (eliminated `"lock"` meta-language).
- **`16:36` `exegetical_note`:** `(‘and shall say’)` → `(‘and will say’)` (eliminated `shall`).

### B. Clean-Room Poetic Polish & MT Fidelity Refinements (`16:8–36, 41`)
- **`16:8` `OLV`:** `make known his deeds among the peoples.` → `announce his deeds among the peoples.` (breaks ESV/NIV/CSB cliché while keeping `עֲלִילֹתָיו` = *deeds* and *peoples*).
- **`16:9` `OLV`:** `sing praises to him; / recount all his wondrous works.` → `make melody to him; / recount aloud all his wondrous works.` (breaks ESV cliché; sharpens `זַמְּרוּ` & `שִׂיחוּ`).
- **`16:10` `OLV`:** `Glory in his holy name; / let the heart of those who seek Yahweh rejoice.` → `Exult in his holy name; / let the heart of all who seek Yahweh rejoice.` (breaks ESV/KJV cliché; preserves singular `לֵב`).
- **`16:12` `OLV`:** `wondrous works that he has done, / his wonders` → `wondrous works he has done, / his marvels` (removes awkward `wondrous… wonders` repetition; distinguishes `נִפְלְאֹתָיו` vs. `מֹפְתָיו`).
- **`16:13` `OLV`/`ODV`:** Added comma after `Israel` (`O offspring of Israel, his servant,` / `you descendants of Israel, his servant,`) for reading cadence while preserving MT `Israel`.
- **`16:14` `OLV`:** `his judgments are in all the earth.` → `in all the earth are his judgments.` (restores Hebrew fronting of `בְּכָל־הָאָרֶץ`; breaks ESV wording).
- **`16:15` `OLV`:** `the word that he commanded for a thousand generations,` → `the word he decreed to a thousand generations,` (tighter rhythm; keeps MT imperative `Remember!` and `word`).
- **`16:19–20` `OLV`/`ODV`:** Resolved dangling participle/comma splice and surfaced MT’s `2mp → 3mp` shift visibly (`v. 19` `OLV` `;` / `ODV` `.`; `v. 20` `OLV` `they wandered` / `ODV` `They wandered`), keeping `very few` + `when you were` in `v. 19`.
- **`16:21` `OLV`:** `He allowed no one to oppress them, / and he rebuked kings on their account:` → `He permitted no one to oppress them, / and he rebuked kings on their behalf:` (breaks verbatim ESV phrasing).
- **`16:23` `OLV`:** `proclaim his salvation from day to day.` → `herald his salvation day after day.` (captures `בַּשְּׂרוּ` messenger imagery cleanly).
- **`16:25` `ODV`:** `above all other gods.` → `above all gods.` (tighter fidelity to `עַל־כָּל־אֱלֹהִים`).
- **`16:26` `ODV`:** `gods of the nations` → `gods of the peoples` (distinguishes `עַמִּים` from `גּוֹיִם` while keeping `worthless idols`).
- **`16:28` `ODV`:** `Ascribe … ascribe` → `Give … give` (natural contemporary song cadence echoing `v. 29`).
- **`16:29` `ODV`:** `come into his presence;` → `come before him;` (matches MT pre-Temple `לְפָנָיו` across all 3 tiers).
- **`16:32` `ODV`:** `all that lives in them.` → `everything in them.` (avoids narrowing `כָל־אֲשֶׁר־בּוֹ`).
- **`16:34` `ODV`:** `unfailing love` → `steadfast love` (breaks NIV echo; harmonizes `חֶסֶד` lock across all 3 tiers).
- **`16:35` `OLV`/`ODV`:** `OLV` `and glory in your praise.` → `and triumph in your praise.` (breaks ESV cliché; reflects `לְהִשְׁתַּבֵּחַ`); `ODV` `O God who saves us!` → `O God of our salvation!` (preserves MT lock across all 3 tiers).
- **`16:41` `ODV` & `exegetical_note`:** `unfailing love` → `steadfast love` in `ODV`; updated note gloss pair to `‘steadfast love / covenant loyalty’` for full cross-tier harmony.

## 3. Pass 2A Locks & Pass 3 Flag
- **All Pass 2A locks verified intact:** `16:5` *harps*, `16:11` *seek*, `16:13` *Israel*, `16:15` *Remember!*, `16:19` *very few* + *when you were*, `16:24` `LXX-B` blank note, `16:25–26` plural *gods*, `16:26` *worthless idols*, `16:27` *joy* + *in his place*, `16:29` *before him*, `16:30` `אַף` = *indeed/surely*, `16:31` *heavens rejoice / earth be glad*, `16:34, 41` *steadfast love*, `16:35` *God of our salvation*.
- **Note for Pass 3 on `16:36` (`וְהַלֵּל לַיהוָה`):** All 3 tiers retain `and praised Yahweh.` (construing Piel infinitive absolute `וְהַלֵּל` as continuing narrative `וַיֹּאמְרוּ`, matching Swete LXX `Καὶ ᾔνεσαν τῷ κυρίῳ` and Pass 2A). The `exegetical_note` explicitly documents the alternate direct-speech acclamation rendering (`“Amen, and praise to Yahweh!”`) and confirms zero `H3050` occurrences in `1CH`.
