# Pass 3 Audit Report — Ezekiel (`EZK`) Chapters 25–28

> **Scope:** `json/ot/EZK/ch_25.json` – `ch_28.json` (`4` chapters, `100` verses, `1,325` WLC tokens).
> **Protocol:** Strict Two-Stage Blind Back-Translation Audit (Stage 1 English-only read of all `100` verses across `OAV`/`OLV`/`ODV` **before** opening any Hebrew, Greek, lexicon, brief, glossary, or prior Pass 2A/2B file; Stage 2 MT/OSHB/Swete verification and surgical fixes).
> **Status:** **CERTIFIED — `4` surgical edits applied** (`ch_25`: `1`; `ch_26`: `2`; `ch_27`: `1`; `ch_28`: `0`). All `4` chapters stamped with `auditor_model`:
> `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 Blind Reading Snags & Stage 2 Resolution

| Ref | Stage 1 Blind Observation (English-Only) | Stage 2 Source Verification (`Ezek.xml` / Swete `Eze`) | Resolution |
|---|---|---|---|
| `25:3` | `OAV` `"into the exile"` (unusual article) | MT `בַּגּוֹלָה` (`HRd/Ncfsa`) carries definite article | Retain (faithful) |
| `25:4–5` | Singular `you` (`v.4`) → `you [pl.]` (`v.5`) | MT `2fs` (`נֹתְנָךְ`/`פִרְיֵךְ`/`חֲלָבֵךְ`) → `2mp` (`וִידַעְתֶּם`) | Retain (faithful) |
| `25:9, 13` | `his` (`Moab`) vs. `her` (`Edom`) | MT `3ms` (`מֵעָרָיו`) vs. `3fs` (`מִמֶּנָּה`, `וּנְתַתִּיהָ`) | Retain (faithful) |
| `25:10` | `OLV` `"hand it over"` after city list | MT `וּנְתַתִּיהָ` (`3fs`) resumes `כֶּתֶף מוֹאָב` (`flank of Moab`) / `אֶרֶץ` | Retain (reads smoothly across em-dash clause) |
| `25:12` | `OAV` dense `"avenging vengeance… took-vengeance"` | MT cognate `בִּנְקֹם נָקָם ... וַיֶּאְשְׁמוּ אָשׁוֹם וְנִקְּמוּ` | Retain (faithful) |
| **`25:14`** | **`OLV` ambiguous `"they"`**: `"they will deal with Edom… and they will know my vengeance"` | First `"they"` = Israel (`עַמִּי יִשְׂרָאֵל`); `וְיָדְעוּ` = **Edom** (judged nation) | **EDIT #1 (`OLV`)** → `"and Edom will know my vengeance"` |
| `25:15` | `OLV` `"perpetual enmity"` / `OAV` dense literalism | MT `אֵיבַת עוֹלָם` + cognate `√nqm`; Pass 2B de-echo | Retain |
| `26:1` | `ODV` `"eleventh year of exile"` | Contextual clarification; Pass 2A `exegetical_note` (`fifth dated oracle`) intact | Retain |
| `26:2` | `OAV` `"double-gate… it has swung-around"` vs. `OLV` `"its doors"` | MT `3fs` `נִשְׁבְּרָה` + plural/dual `דַּלְתוֹת` + `3fs` `נָסֵבָּה` | Retain |
| `26:7` | `Nebuchadrezzar` (`OAV`) vs. `Nebuchadnezzar` (`OLV`/`ODV`) | Explicitly documented in `26:7` `exegetical_note` | Retain |
| `26:10` | `OAV` `"like [the] entrances into a city"` | Literal MT `כִּמְבוֹאֵי עִיר מְבֻקָּעָה` | Retain |
| `26:14` | `OAV` `"you [she] will not be-built"` | MT `תִבָּנֶה` formally `2ms`/`3fs` (`OSHB` `HVNi3fs`) | Retain |
| **`26:16`** | **`OLV` singular→plural shift**: `"every prince… his throne… his robe… they will sit"` | MT `26:16` is **100% plural** (`כֹּל נְשִׂיאֵי … כִּסְאוֹתָם … מְעִילֵיהֶם … יֵשֵׁבוּ`) | **EDIT #2 (`OLV`)** → `"all the sea’s princes… their thrones… their robes… their embroidered vestments"` |
| **`26:17`** | **`2fs → 3fs` shift + `OAV` `"all her [its] inhabitants"` + `ODV` `"vanished from the seas, O celebrated city"`** | MT genuinely shifts `2fs` → `3fs` (`הָיְתָה`/`הִיא`/`יֹשְׁבֶיהָ`), retained in `OAV`/`OLV`. **`ODV` dropped MT `נוֹשֶׁבֶת` (*inhabited*) following Swete LXX `Πῶς κατελύθης ἐκ θαλάσσης` and echoed CSB `O celebrated city`.** | Retain `OAV`/`OLV`; **EDIT #3 (`ODV`)** → `"‘How completely you have perished, famed city populated from the seas!"` |
| `26:20` | Sudden positive `"splendor in the land of the living"` | Verified MT `וְנָתַתִּי צְבִי בְּאֶרֶץ חַיִּים` (LXX variant documented) | Retain |
| `27:5` | `OAV` `"built for you [for] all [your] double-planking"` | Literal MT `בָּנוּ לָךְ אֵת כָּל־לֻחֹתָיִם` | Retain |
| `27:6` | `OAV` `"ivory inlaid-in boxwood"` vs. `OLV`/`ODV` `"boxwood inlaid with ivory"` | MT `שֵׁן בַּת־אֲשֻׁרִים`; Pass 2A Lock #2 (`27:6 ODV` `boxwood`) | Retain |
| `27:6,9,10,13,19,23` | Mixed ancient/modern toponyms (`Cyprus`/`Gebal`/`Lydia`/`Javan`/`Asshur`) | `27:19` `Javan` (`מְאוּזָּל`) intentionally kept distinct from `27:13` `Greece` | Retain |
| `27:16` | `OAV` `"turquoise [carbuncle]"` vs. `OLV`/`ODV` `"turquoise"` | Pass 2A Lock #3 (`נֹפֶךְ` harmonized with `EXO 28:18` / `EZK 28:13`) | Retain |
| **`27:25`** | **`OAV` awkward double-possessive**: `"your carriers [caravans] of your merchandise"` | MT `שָׁרוֹתַיִךְ מַעֲרָבֵךְ` has two `2fs` nouns in apposition with NO `of` | **EDIT #4 (`OAV`)** → `"your carriers [caravans] [for] your merchandise;"` |
| `27:28` | `coastal-pasturelands` / `coastal plains` / `surrounding shores` | MT `מִגְרֹשׁוֹת` (rare fem. pl. of `מִגְרָשׁ`) | Retain |
| `27:30` | `OAV` `"make-heard over you with their voice"` | Literal intransitive Hiphil `וְהִשְׁמִיעוּ עָלַיִךְ בְּקוֹלָם` | Retain |
| `27:32–36` | Check 3-level quotation nesting (`v.2` `“` → `v.3` `‘` → `v.32` `“`) | Verified exact closure: `v.34` closes mariners’ dirge (`”`); `v.35–36` resume Yahweh’s speech; `v.36` closes `'”` | Retain (100% balanced) |
| `28:3` | `OAV` `"every hidden-thing… not dimmed"` / `Daniel` | Literal Hebraism `כָּל־סָתוּם לֹא עֲמָמוּךָ`; `Daniel` synced with `14:14, 20` | Retain |
| `28:12–19` | `28:13` 9 stones + `תֻּפֶּיךָ וּנְקָבֶיךָ`; `28:14` `אַתְּ`; `28:16` `"they filled"` (`OAV`), `"expelled you"` (`ODV`) | All `9/9` MT stones exact; `אַתְּ` masc.-functioning `2s` noted; `מָלוּ` indefinite `3cp`; `וָאַבֶּדְךָ` documented | Retain |
| `28:22` | `ODV` `you, Sidon… your midst` → `People will know… against her` | MT itself shifts `2fs` → `3fs` (`בְּתוֹכֵךְ` → `בָהּ` bis) right at `וְיָדְעוּ` (`3mp`) | Retain |

---

## 2. Itemized Pass 3 Surgical Edits (`4` Total)

| # | Ref | Field | Before | After | Justification |
|---:|---|---|---|---|---|
| 1 | **`EZK 25:14`** | `literary` | `and they will know my vengeance, declares the Lord Yahweh.”` | `and Edom will know my vengeance, declares the Lord Yahweh.”` | Resolves Stage 1 pronoun collision (`they` = Israel in clause 2 vs. `they` = Edom in clause 3) while matching `ODV` and avoiding modern echo |
| 2 | **`EZK 26:16`** | `literary` | `Then every prince of the sea will descend from his throne, lay aside his robe, and cast off his embroidered vestments.` | `Then all the sea’s princes will descend from their thrones, lay aside their robes, and cast off their embroidered vestments.` | Restores MT 100% plural agreement (`כֹּל נְשִׂיאֵי הַיָּם … כִּסְאוֹתָם … מְעִילֵיהֶם … יֵשֵׁבוּ`), fixes `his → they` shift, zero ESV echo |
| 3 | **`EZK 26:17`** | `dynamic` | `‘How completely you have vanished from the seas, O celebrated city!` | `‘How completely you have perished, famed city populated from the seas!` | Restores MT `אֲבַדְתְּ נוֹשֶׁבֶת מִיַּמִּים` (previous wording dropped `נוֹשֶׁבֶת` for Swete LXX), eliminates CSB `O celebrated city` echo, keeps consistent `2fs` in `ODV` |
| 4 | **`EZK 27:25`** | `analytical` | `[The] ships of Tarshish [were] your carriers [caravans] of your merchandise;` | `[The] ships of Tarshish [were] your carriers [caravans] [for] your merchandise;` | Eliminates awkward `"your X of your Y"` English while keeping both literal `2fs` MT suffixes (`שָׁרוֹתַיִךְ מַעֲרָבֵךְ`) |

*(No edits needed in `ch_28.json` or any `exegetical_note`.)*

---

## 3. Verified Quantitative, Structural & Hygiene Locks

| Check | Result | Status |
|---|---|---|
| Pass 2A Edits (`5/5`) | `26:1` note (`with the book’s fifth dated oracle:`), `27:6 ODV` (`boxwood inlaid with ivory`), `27:16 OAV` (`with turquoise [carbuncle],`), `27:33` note (`(ἐπλούτησαν / οἱ πλουτήσαντες ‘grew rich / who grew rich’)`), `28:13` note (`BDB עֵדֶן III H5731b`) | **PASS** |
| Divine Names (`H3068` + `H3069`) | **`39/39/39`** (`YHWH` / `Yahweh` / `Yahweh`); **`24/24/24`** compounds (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`); **`0`** all-caps `LORD` / `Lord GOD` | **PASS** |
| `בֶּן־אָדָם` (`6/6`) | `25:2, 26:2, 27:2, 28:2, 28:12, 28:21` — lowercase `son of man` (`OAV`/`OLV`), `mortal` (`ODV`) | **PASS** |
| Masoretic *Ketiv/Qere* (`6/6`) | `25:7, 25:9, 27:3, 27:6, 27:15, 28:3` — primary tiers follow *Qere*; both documented in `exegetical_note` | **PASS** |
| `EZK 28:13` 9-Stone MT List | `carnelian, chrysolite, quartz, beryl, onyx, jasper, lapis lazuli, turquoise, emerald` — exact order across all 3 tiers | **PASS** |
| Poetry / Prose & Line Parity | **`27` poetic / `73` prose** (`100` vv total); **100% `\n` parity** across `OAV`/`OLV`/`ODV` | **PASS** |
| Typography, Register & Greek Hygiene | `0` ASCII quotes, balanced curly quotes (tiers & notes, incl. `27:32–36` nesting), `0` `[...]` / archaicisms / contractions in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` double spaces, `0` non-NFC Greek / bare OXIA / stray `;.`/`·.` | **PASS** |
| `auditor_model` Stamp (`4/4`) | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | **PASS** |

---

## 4. Final Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `EZK 25 (17 vv) audit_ot_chapter -> ([], []) | stamp OK`
  - `EZK 26 (21 vv) audit_ot_chapter -> ([], []) | stamp OK`
  - `EZK 27 (36 vv) audit_ot_chapter -> ([], []) | stamp OK`
  - `EZK 28 (26 vv) audit_ot_chapter -> ([], []) | stamp OK`
- **`verify_major_prophets.py EZK` (filtered to `ch = 25..28`):**
  - **`0` errors, `0` warnings, `0` info flags** (`Filtered ch 25-28 hits: 0` out of `27` total stdout lines).
