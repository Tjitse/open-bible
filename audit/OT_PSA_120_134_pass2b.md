# Pass 2B Literary Polish, Clean-Room De-Echoing & Tier Separation Audit — Psalms (`PSA`) Batch B23: Chapters 120–134

> **Collection:** All `15` *Songs of Ascents* (`PSA 120–134`, `101` poetic verses, `810` WLC tokens)  
> **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`  
> **File Scope:** `translations/ot/PSA/ch_120.json` – `ch_134.json` (in-place surgical edits only; **`"auditor_model": ""` preserved on ALL `15` files** for Pass 3 stamping)  
> **Prior Pass 2A Preservation:** All **`24` Pass 2A edits** (`2` `OAV` in `132:11–12` + `22` `exegetical_note`) preserved **verbatim (`24/24`)**; **`0` edits** made to `exegetical_note`!

---

## 1. Executive Summary & Exact Edit Counts

- **Total Verses Audited:** **`101` / `101`** across `OAV`, `OLV`, and `ODV` (`303` tier-verse units)
- **Total Surgical Edit Operations Applied:** **`88`** (`82` unique `(ch, v, tier)` cells modified across all `15` chapters)
  - **By Tier (operations / unique cells):**
    - **`OAV` (`analytical`):** **`28`** ops / **`25`** cells
    - **`OLV` (`literary`):** **`31`** ops / **`31`** cells
    - **`ODV` (`dynamic`):** **`29`** ops / **`26`** cells
    - **`exegetical_note`:** **`0`** ops (`100%` untouched!)
  - **By Category (operations):**
    - `superscription` harmonization (all `15` `v.1` headings × `2` tiers): **`30`**
    - `vocative_O` removal (`OAV`/`OLV`): **`16`**
    - `de_echo` (KJV/ESV/NIV/NASB/BSB/CSB clean-room de-echoing): **`16`**
    - `archaism` removal (`unto`, `lest`, `Sorely`, archaic particle `pray`): **`11`**
    - `refrain` & root-motif harmonization: **`9`**
    - `collision` elimination (non-superscription line-level): **`5`**
    - `polish` (idiomatic flow): **`1`**
- **Verifier Status:**
  - `verify_wisdom.verify_range("PSA", range(120, 135))`: **ONLY** the `15` expected `missing auditor_model` notices (`0` other issues, `0` warnings, `0` info).
  - `export_bible.audit_ot_chapter`: **`([], [])` on `15/15` chapters**.

### Per-Chapter × Per-Tier Edit Matrix (Edit Operations)

| Chapter | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total |
|---|---:|---:|---:|---:|---:|
| `PSA 120` | `2` | `2` | `1` | `0` | **`5`** |
| `PSA 121` | `1` | `3` | `5` | `0` | **`9`** |
| `PSA 122` | `3` | `2` | `2` | `0` | **`7`** |
| `PSA 123` | `2` | `2` | `1` | `0` | **`5`** |
| `PSA 124` | `2` | `1` | `2` | `0` | **`5`** |
| `PSA 125` | `2` | `2` | `1` | `0` | **`5`** |
| `PSA 126` | `1` | `0` | `1` | `0` | **`2`** |
| `PSA 127` | `2` | `1` | `1` | `0` | **`4`** |
| `PSA 128` | `1` | `2` | `1` | `0` | **`4`** |
| `PSA 129` | `2` | `3` | `4` | `0` | **`9`** |
| `PSA 130` | `3` | `4` | `3` | `0` | **`10`** |
| `PSA 131` | `2` | `1` | `1` | `0` | **`4`** |
| `PSA 132` | `2` | `5` | `2` | `0` | **`9`** |
| `PSA 133` | `2` | `0` | `1` | `0` | **`3`** |
| `PSA 134` | `1` | `3` | `3` | `0` | **`7`** |
| **Total** | **`28`** | **`31`** | **`29`** | **`0`** | **`88`** |

---

## 2. Superscription Harmonization Table (All `15` Category B `v.1` Headings)

Harmonized per tier across all `15` chapters: `OAV` preserves the Hebrew definite article `הַ-` (`of the ascents` vs. `for the ascents`), `OLV` keeps the dignified literary title (`of ascents` vs. `for ascents`), and `ODV` renders idiomatically (`pilgrim song of ascent` vs. `pilgrim song for the ascent`). `121:1` (`לַמַּעֲלוֹת`) remains distinct across all three tiers; Davidic (`122, 124, 131, 133`) and Solomonic (`127`) attributions are preserved; **zero `OAV==OLV`, `OLV==ODV`, or `OAV==ODV` collisions remain**.

| Ref | Hebrew Superscription | `OAV` L1 | `OLV` L1 | `ODV` L1 |
|---|---|---|---|---|
| `PSA 120:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |
| `PSA 121:1` | `שִׁיר לַמַּעֲלוֹת` (`לְ`) | `A song for the ascents.` | `A song for ascents.` | `A pilgrim song for the ascent.` |
| `PSA 122:1` | `שִׁיר הַמַּעֲלוֹת לְדָוִד` | `A song of the ascents. Of David.` | `A song of ascents, of David.` | `A pilgrim song of ascent, of David.` |
| `PSA 123:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |
| `PSA 124:1` | `שִׁיר הַמַּעֲלוֹת לְדָוִד` | `A song of the ascents. Of David.` | `A song of ascents, of David.` | `A pilgrim song of ascent, of David.` |
| `PSA 125:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |
| `PSA 126:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |
| `PSA 127:1` | `שִׁיר הַמַּעֲלוֹת לִשְׁלֹמֹה` | `A song of the ascents. Of Solomon.` | `A song of ascents, of Solomon.` | `A pilgrim song of ascent, of Solomon.` |
| `PSA 128:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |
| `PSA 129:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |
| `PSA 130:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |
| `PSA 131:1` | `שִׁיר הַמַּעֲלוֹת לְדָוִד` | `A song of the ascents. Of David.` | `A song of ascents, of David.` | `A pilgrim song of ascent, of David.` |
| `PSA 132:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |
| `PSA 133:1` | `שִׁיר הַמַּעֲלוֹת לְדָוִד` | `A song of the ascents. Of David.` | `A song of ascents, of David.` | `A pilgrim song of ascent, of David.` |
| `PSA 134:1` | `שִׁיר הַמַּעֲלוֹת` | `A song of the ascents.` | `A song of ascents.` | `A pilgrim song of ascent.` |

---

## 3. Internal Refrain & Root-Motif Harmonization Table

| Refrain / Motif | `OAV` | `OLV` | `ODV` | Status |
|---|---|---|---|---|
| `124:1–2` (`לוּלֵי יְהוָה שֶׁהָיָה לָנוּ`) | `“If-not YHWH who was for us”—` / `“If-not YHWH who was for us` | `“Had Yahweh not been on our side”—` / `“Had Yahweh not been on our side` | `“If Yahweh had not stood on our side”—` / `“If Yahweh had not stood on our side` | PASS |
| `129:1–2` (`רַבַּת צְרָרוּנִי מִנְּעוּרַי`) | `“Greatly [Often] have they afflicted me from my youth”—` / `“Greatly [Often] have they afflicted me from my youth,` | `“Relentlessly have they assailed me from my youth”—` / `“Relentlessly have they assailed me from my youth,` | `“Time and again they have oppressed me since my youth”—` / `“Time and again they have oppressed me since my youth,` | PASS |
| `130:6` (`שֹׁמְרִים לַבֹּקֶר`, 2×) | `more-than watchmen for the morning—` / `[yes,] watchmen for the morning.` | `more than sentries straining for the morning,` / `sentries straining for the morning.` | `more intently than guards keeping watch for dawn—` / `yes, guards keeping watch for dawn.` | PASS |
| `130:7 / 131:3` (`יַחֵל יִשְׂרָאֵל אֶל־יְהוָה`) | `Wait-in-hope, Israel, for YHWH,` = `Wait-in-hope, Israel, for YHWH,` | `Set your hope in Yahweh, Israel,` = `Set your hope in Yahweh, Israel,` | `Israel, place your hope in Yahweh,` = `Israel, place your hope in Yahweh,` | PASS |
| `121:3–8` (`שֹׁמֵר` / `שָׁמַר`, 6×) | `keeper` (3×) / `keep` (3×) | `guardian` (3×) / `guard` (3×) | `guards` / `guardian` / `stands guard` / `shield` / `preserve` / `guard` | PASS |
| `125:5 / 128:6` (`שָׁלוֹם עַל־יִשְׂרָאֵל`) | `Peace upon Israel!` = `Peace upon Israel!` | `Peace be upon Israel!` = `Peace be upon Israel!` | `May peace rest upon Israel!` = `May peace rest upon Israel!` | PASS |
| `121:2 / 124:8 / 134:3` (`עֹשֵׂה שָׁמַיִם וָאָרֶץ`) | `Maker of heavens and earth.` (all 3×) | `who made the heavens and the earth.` (all 3×) | `who made both sky and earth.` (3rd: `he who made...`) | PASS |
| `121:8 / 125:2 / 131:3` (`מֵעַתָּה וְעַד־עוֹלָם`) | `from now and to everlasting.` (all 3×) | `from this hour onward forever.` (all 3×) | `from this moment on and forevermore.` (all 3×) | PASS |
| `132:9 / 132:16 / 132:18` (`לָבַשׁ`, 3×) | `be-clothed` / `clothe` / `clothe` | `be robed` / `robe` / `robe` | `dressed` / `dress` / `cover` | PASS |

---

## 4. Hygiene, Register & Hard-Lock Verification

| Check | Expected | Verified Result | Status |
|---|---|---|---|
| `auditor_model` guard | `""` on all `15` files | `""` on all `15` files | PASS |
| Vocative `O` (`OAV` / `OLV` / `ODV`) | `0` | **`0`** (removed all `16` instances across `120:3, 122:2, 123:1, 127:2 [2×], 130:2, 130:3, 130:7, 131:3, 132:8`) | PASS |
| `shall` / `unto` / `lest` / `thee` / `thy` / `thou` / `ye` / `thine` / `hath` / `doth` / `-eth` / `Sorely` / archaic `pray` | `0` | **`0`** (`122:6` `OAV` `[Pray]` and `ODV` `Pray earnestly` are the ordinary modern verb *to pray*, not the archaic particle) | PASS |
| `ODV` real contractions | `0` | **`0`** (`13` ordinary possessive `’s` forms verified OK: `warrior’s` [2×], `David’s` [2×], `Jerusalem’s`, `trapper’s`, `Zion’s`, `reaper’s`, `Yahweh’s` [2×], `mother’s`, `Aaron’s`) | PASS |
| Tier collisions (`OAV==OLV`, `OLV==ODV`, `OAV==ODV`) | `0` full / `0` line | **`0` full / `0` line** (even on 1-word lines!) | PASS |
| `[...]` brackets in `OLV` / `ODV` | `0` | **`0`** | PASS |
| Straight ASCII quotes (`'` / `"`) | `0` | **`0`** | PASS |
| Double curly quotes balance (`“` / `”`) | Balanced | `OAV: 11/11`, `OLV: 11/11`, `ODV: 11/11` | PASS |
| Single curly quotes (non-apostrophe `‘` / `’`) | Balanced | `OAV: 0/0`, `OLV: 0/0`, `ODV: 0/0` | PASS |
| Markdown `*` / `_` (`OAV`/`OLV`/`ODV` & notes) | `0` | **`0`** | PASS |
| Doubled words | `0` | **`0`** | PASS |
| Unicode NFC | `100%` | **`100%`** (`0` non-NFC) | PASS |
| Line parity (`OAV` = `OLV` = `ODV`) | `101/101` | **`101/101`** (`0` mismatches) | PASS |
| `prose` / `poetry` lock | `0 / 101` | **`0 / 101`** | PASS |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`, `0` `LORD`) | `51 / 51 / 51` | **`51 / 51 / 51`**, `0` `LORD` | PASS |
| `H3069` | `0` | **`0`** | PASS |
| `H3050` (`Yah`, `122:4, 130:3`) | `2` | **`2`** | PASS |
| Masoretic `K/Q` (`126:4, 129:3`) | `2/2` | **`2/2`** | PASS |
| False `Sp2fs` (`120:3, 128:2, 132:11–12`) | Kept `2ms` | Verified `2ms` | PASS |
| Genuine `2fs` (`122:2, 6–9`) | Kept `2fs` | Verified `2fs` (Lady Jerusalem) | PASS |
| `132:11–12` `OAV` lock | `upon [a] throne for you` | **Preserved verbatim** in both `132:11` and `132:12` | PASS |
| Pass 2A preservation | `24/24` verbatim | **`24/24` verified verbatim**; `0` `exegetical_note` edits | PASS |

---

## 5. Complete Itemized Before / After Edit Log (`88` Operations)

| # | Ref | Tier | Category | Before | After | Rationale |
|---:|---|---|---|---|---|---|
| 1 | `120:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting Hebrew article הַ- (avoids OAV==OLV==ODV collision) |
| 2 | `120:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription idiomatically (avoids OLV==ODV collision) |
| 3 | `120:3` | `OAV` | `vocative_O` | [O] tongue of deceit? | tongue of deceit? | Remove archaic vocative [O] in OAV |
| 4 | `120:3` | `OLV` | `vocative_O` | O treacherous tongue? | treacherous tongue? | Remove archaic vocative O in OLV (keeps distinct from ODV “you treacherous tongue?”) |
| 5 | `120:5` | `OLV` | `de_echo` | Woe to me, that I sojourn in Meshech, | Alas for me, that I sojourn in Meshech, | De-echo verbatim KJV/ESV “Woe to me, that I sojourn in Meshech” |
| 6 | `121:1` | `OLV` | `superscription` | A song for the ascents. /  | A song for ascents. /  | Harmonize OLV superscription while preserving לְ (distinct from OAV “for the ascents” & ODV) |
| 7 | `121:1` | `ODV` | `superscription` | A song for the ascents. /  | A pilgrim song for the ascent. /  | Harmonize ODV superscription while preserving לְ (avoids OLV==ODV collision) |
| 8 | `121:1` | `ODV` | `polish` | where will help for me come from? | from what place will my help come? | Smooth awkward ODV phrasing “help for me” |
| 9 | `121:2` | `OLV` | `de_echo` | the Maker of heaven and earth. | who made the heavens and the earth. | De-echo iconic KJV/ESV/NIV/NASB/CSB “Maker of heaven and earth” & harmonize 121:2/124:8/134:3 (honors plural שָׁמַיִם) |
| 10 | `121:2` | `ODV` | `de_echo` | who made both heaven and earth. | who made both sky and earth. | De-echo & sharpen ODV phrasing; harmonize 121:2/124:8/134:3 |
| 11 | `121:5` | `ODV` | `refrain` | Yahweh himself watches over you; / Yahweh stands beside your right hand as your protective shade. | Yahweh himself stands guard over you; / Yahweh is at your right hand, your protective shade. | Echo שֹׁמֵר “guard” motif across 121:3–8 and tighten repeated “stands” |
| 12 | `121:8` | `OAV` | `archaism` | from now and unto everlasting. | from now and to everlasting. | Remove archaic “unto” in OAV; harmonize 121:8/125:2/131:3 |
| 13 | `121:8` | `OLV` | `archaism` | from this hour and unto everlasting. | from this hour onward forever. | Remove archaic “unto” & de-echo “from this time forth and forevermore”; harmonize 121:8/125:2/131:3 |
| 14 | `121:8` | `ODV` | `refrain` | Yahweh will watch over every departure and every return, | Yahweh will guard every departure and every return, | Echo שֹׁמֵר “guard” motif across 121:3–8 in ODV |
| 15 | `122:1` | `OAV` | `superscription` | A song of ascents. Of David. /  | A song of the ascents. Of David. /  | Harmonize OAV Davidic superscription reflecting הַ- |
| 16 | `122:1` | `ODV` | `superscription` | A song of ascents, of David. /  | A pilgrim song of ascent, of David. /  | Harmonize ODV Davidic superscription (avoids OLV==ODV collision) |
| 17 | `122:2` | `OAV` | `vocative_O` | within your gates, O Jerusalem— | within your gates, Jerusalem— | Remove archaic vocative O in OAV |
| 18 | `122:2` | `OLV` | `vocative_O` | within your gates, O Jerusalem! | within your gates, Jerusalem! | Remove archaic vocative O in OLV |
| 19 | `122:6` | `OLV` | `de_echo` | Pray for the peace of Jerusalem; | Ask for the peace of Jerusalem; | De-echo verbatim KJV/ESV/NIV/NASB/CSB “Pray for the peace of Jerusalem”; faithful to שַׁאֲלוּ |
| 20 | `122:8` | `OAV` | `archaism` | let me speak, pray, “Peace [be] within you!” | let me speak, please, “Peace [be] within you!” | Replace archaic particle gloss “pray” (נָא) with “please” |
| 21 | `122:9` | `ODV` | `collision` | For the sake of the house of Yahweh our God, | Because of the house of Yahweh our God, | Eliminate OLV==ODV L1 collision |
| 22 | `123:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting הַ- |
| 23 | `123:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription (avoids OLV==ODV collision) |
| 24 | `123:1` | `OAV` | `vocative_O` | [O] you-who-sit-enthroned in the heavens! | you-who-sit-enthroned in the heavens! | Remove archaic vocative [O] in OAV |
| 25 | `123:1` | `OLV` | `vocative_O` | To you I lift up my eyes, / O you who sit enthroned in the heavens! | Toward you I raise my eyes, / you who dwell enthroned in the heavens! | Remove vocative O & de-echo ESV “To you I lift up my eyes, O you who are enthroned in the heavens” |
| 26 | `123:2` | `OLV` | `de_echo` | so our eyes look to Yahweh our God, | so our eyes turn toward Yahweh our God, | De-echo ESV/NIV “so our eyes look to the LORD our God” |
| 27 | `124:1` | `OAV` | `superscription` | A song of ascents. Of David. /  | A song of the ascents. Of David. /  | Harmonize OAV Davidic superscription reflecting הַ- |
| 28 | `124:1` | `ODV` | `superscription` | A song of ascents, of David. /  | A pilgrim song of ascent, of David. /  | Harmonize ODV Davidic superscription (avoids OLV==ODV collision) |
| 29 | `124:1` | `OAV` | `archaism` | let Israel say, pray— | let Israel say, please— | Replace archaic particle gloss “pray” (נָא) with “please” |
| 30 | `124:8` | `OLV` | `de_echo` | the Maker of heaven and earth. | who made the heavens and the earth. | De-echo “Maker of heaven and earth” & harmonize 121:2/124:8/134:3 |
| 31 | `124:8` | `ODV` | `de_echo` | who made both heaven and earth. | who made both sky and earth. | De-echo & harmonize 121:2/124:8/134:3 |
| 32 | `125:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting הַ- |
| 33 | `125:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription (avoids OLV==ODV collision) |
| 34 | `125:2` | `OAV` | `archaism` | from now and unto everlasting. | from now and to everlasting. | Remove archaic “unto” in OAV; harmonize 121:8/125:2/131:3 |
| 35 | `125:2` | `OLV` | `archaism` | from this hour and unto everlasting. | from this hour onward forever. | Remove archaic “unto” & de-echo; harmonize 121:8/125:2/131:3 |
| 36 | `125:3` | `OLV` | `archaism` | lest the righteous stretch out their hands to wrongdoing. | so that the righteous will not stretch out their hands to wrongdoing. | Remove archaic “lest” in OLV |
| 37 | `126:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting הַ- |
| 38 | `126:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription (avoids OLV==ODV collision) |
| 39 | `127:1` | `OAV` | `superscription` | A song of ascents. Of Solomon. /  | A song of the ascents. Of Solomon. /  | Harmonize OAV Solomonic superscription reflecting הַ- |
| 40 | `127:1` | `ODV` | `superscription` | A song of ascents, of Solomon. /  | A pilgrim song of ascent, of Solomon. /  | Harmonize ODV Solomonic superscription (avoids OLV==ODV collision) |
| 41 | `127:2` | `OAV` | `vocative_O` | O early-risers to get-up, late-stayers to sit-down, / O eaters of [the] bread of painful-toils; | early-risers to get-up, late-stayers to sit-down, / eaters of [the] bread of painful-toils; | Remove both archaic vocative O markers in OAV (absent in Hebrew) |
| 42 | `127:4` | `OLV` | `de_echo` | Like arrows in a warrior’s hand, / so are the children born in one’s youth. | Like arrows in the grip of a mighty warrior, / so are the children of one’s youth. | De-echo NIV “Like arrows in the hands of a warrior” & reflect גִּבּוֹר |
| 43 | `128:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting הַ- |
| 44 | `128:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription (avoids OLV==ODV collision) |
| 45 | `128:1` | `OLV` | `de_echo` | Blessed is everyone who fears Yahweh, / who walks steadily in his ways! | Blessed are all who fear Yahweh, / walking faithfully in his ways! | De-echo ESV “Blessed is everyone who fears the LORD, who walks in his ways” |
| 46 | `128:2` | `OLV` | `de_echo` | blessed are you, and all will go well with you! | blessed are you, and good will come to you! | De-echo NIV/ESV “and it shall be well with you”; transparent to טוֹב לָךְ |
| 47 | `129:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting הַ- |
| 48 | `129:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription (avoids OLV==ODV collision) |
| 49 | `129:1` | `OAV` | `archaism` | let Israel say, pray— | let Israel say, please— | Replace archaic particle gloss “pray” (נָא) with “please” |
| 50 | `129:1` | `OLV` | `archaism` | “Sorely have they assailed me from my youth”— | “Relentlessly have they assailed me from my youth”— | Replace archaic “Sorely” in OLV; harmonize 129:1–2 refrain |
| 51 | `129:1` | `ODV` | `refrain` | “Time and again they have brutally oppressed me since my youth”— | “Time and again they have oppressed me since my youth”— | Harmonize ODV 129:1–2 internal refrain verbatim |
| 52 | `129:2` | `OLV` | `archaism` | “Sorely have they assailed me from my youth, | “Relentlessly have they assailed me from my youth, | Replace archaic “Sorely” in OLV; harmonize 129:1–2 refrain |
| 53 | `129:2` | `ODV` | `refrain` | “Time and again they have oppressed me since my earliest days, | “Time and again they have oppressed me since my youth, | Harmonize ODV 129:1–2 internal refrain verbatim |
| 54 | `129:8` | `OLV` | `de_echo` | “The blessing of Yahweh be upon you; / we bless you in the name of Yahweh!” | “May the blessing of Yahweh come upon you; / we bless you in Yahweh’s name!” | De-echo verbatim KJV/ESV “The blessing of the LORD be upon you; we bless you in the name of the LORD” |
| 55 | `129:8` | `ODV` | `collision` | we bless you in the name of Yahweh!” | we give you our blessing in Yahweh’s name!” | Eliminate OLV==ODV L3 collision & de-echo |
| 56 | `130:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting הַ- |
| 57 | `130:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription (avoids OLV==ODV collision) |
| 58 | `130:2` | `OLV` | `vocative_O` | O Lord, listen to my voice; / let your ears be attentive to the sound of my pleas for mercy. | Lord, listen to my voice; / may your ears stay open to my pleas for mercy. | Remove vocative O & de-echo ESV “let your ears be attentive to the voice of my pleas for mercy” |
| 59 | `130:3` | `OAV` | `vocative_O` | If iniquities you should keep [mark], O Yah, | If iniquities you should keep [mark], Yah, | Remove archaic vocative O in OAV |
| 60 | `130:3` | `OLV` | `vocative_O` | If you kept a strict account of iniquities, O Yah, | If you kept a strict account of iniquities, Yah, | Remove archaic vocative O in OLV |
| 61 | `130:6` | `OLV` | `refrain` | more than sentries straining for the morning, / more than sentries straining for daybreak. | more than sentries straining for the morning, / sentries straining for the morning. | Restore exact Hebrew epizeuxis שֹׁמְרִים לַבֹּקֶר in OLV |
| 62 | `130:6` | `ODV` | `refrain` | more intently than night guards watching for dawn— / yes, more than guards yearning for morning light. | more intently than guards keeping watch for dawn— / yes, guards keeping watch for dawn. | Restore exact Hebrew epizeuxis שֹׁמְרִים לַבֹּקֶר in ODV |
| 63 | `130:7` | `OAV` | `vocative_O` | Wait-in-hope, O Israel, for YHWH, | Wait-in-hope, Israel, for YHWH, | Remove archaic vocative O in OAV; harmonize 130:7/131:3 |
| 64 | `130:7` | `OLV` | `vocative_O` | Put your hope in Yahweh, O Israel, | Set your hope in Yahweh, Israel, | Remove vocative O & de-echo NIV; harmonize 130:7/131:3 |
| 65 | `130:7` | `ODV` | `refrain` | Israel, set your hope firmly on Yahweh, | Israel, place your hope in Yahweh, | Harmonize ODV 130:7/131:3 refrain verbatim |
| 66 | `131:1` | `OAV` | `superscription` | A song of ascents. Of David. /  | A song of the ascents. Of David. /  | Harmonize OAV Davidic superscription reflecting הַ- |
| 67 | `131:1` | `ODV` | `superscription` | A song of ascents, of David. /  | A pilgrim song of ascent, of David. /  | Harmonize ODV Davidic superscription (avoids OLV==ODV collision) |
| 68 | `131:3` | `OAV` | `vocative_O` | Wait-in-hope, O Israel, for YHWH, / from now and unto everlasting! | Wait-in-hope, Israel, for YHWH, / from now and to everlasting! | Remove vocative O & archaic “unto” in OAV; harmonize 130:7/131:3 & 121:8/125:2/131:3 |
| 69 | `131:3` | `OLV` | `vocative_O` | Put your hope in Yahweh, O Israel, / from this hour and unto everlasting! | Set your hope in Yahweh, Israel, / from this hour onward forever! | Remove vocative O & archaic “unto”; harmonize 130:7/131:3 & 121:8/125:2/131:3 |
| 70 | `132:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting הַ- |
| 71 | `132:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription (avoids OLV==ODV collision) |
| 72 | `132:8` | `OAV` | `vocative_O` | Arise, O YHWH, to your resting-place, | Arise, YHWH, to your resting-place, | Remove archaic vocative O in OAV |
| 73 | `132:8` | `OLV` | `vocative_O` | Arise, O Yahweh, to your resting place, / you and the ark of your might! | Rise up, Yahweh, to your resting place, / you and the ark of your strength! | Remove vocative O & de-echo ESV/NASB “Arise, O LORD, ... of your might” |
| 74 | `132:9` | `OLV` | `de_echo` | May your priests be clothed with righteousness, | May your priests be robed in righteousness, | De-echo ESV “clothed with righteousness”; harmonize לָבַשׁ across 132:9, 16, 18 |
| 75 | `132:10` | `ODV` | `collision` | For the sake of your servant David, | For your servant David’s sake, | Eliminate OLV==ODV L1 collision (echoes 132:1 “for David’s sake”) |
| 76 | `132:12` | `OLV` | `collision` | If your sons keep my covenant | If your sons observe my covenant | Eliminate OAV==OLV L1 collision |
| 77 | `132:16` | `OLV` | `refrain` | Her priests I will clothe with salvation, | Her priests I will robe in salvation, | Harmonize לָבַשׁ “robe” across 132:9, 16, 18 |
| 78 | `132:18` | `OLV` | `refrain` | His enemies I will clothe with shame, | His enemies I will robe in shame, | Harmonize לָבַשׁ “robe” across 132:9, 16, 18 |
| 79 | `133:1` | `OAV` | `superscription` | A song of ascents. Of David. /  | A song of the ascents. Of David. /  | Harmonize OAV Davidic superscription reflecting הַ- |
| 80 | `133:1` | `ODV` | `superscription` | A song of ascents, of David. /  | A pilgrim song of ascent, of David. /  | Harmonize ODV Davidic superscription (avoids OLV==ODV collision) |
| 81 | `133:3` | `OAV` | `archaism` | life unto the everlasting! | life to the everlasting! | Remove archaic “unto” in OAV |
| 82 | `134:1` | `OAV` | `superscription` | A song of ascents. /  | A song of the ascents. /  | Harmonize OAV superscription reflecting הַ- |
| 83 | `134:1` | `ODV` | `superscription` | A song of ascents. /  | A pilgrim song of ascent. /  | Harmonize ODV superscription (avoids OLV==ODV collision) |
| 84 | `134:1` | `OLV` | `de_echo` | Come, bless Yahweh, | Now bless Yahweh, | De-echo verbatim ESV “Come, bless the LORD” |
| 85 | `134:1` | `ODV` | `collision` | all you servants of Yahweh, | all of you who serve Yahweh, | Eliminate OLV==ODV L3 collision |
| 86 | `134:2` | `OLV` | `de_echo` | Lift up your hands toward the sanctuary, / and bless Yahweh! | Lift your hands toward the sanctuary, / and give blessing to Yahweh! | De-echo ESV “Lift up your hands ... and bless the LORD” |
| 87 | `134:3` | `OLV` | `de_echo` | the Maker of heaven and earth! | who made the heavens and the earth! | De-echo “Maker of heaven and earth” & harmonize 121:2/124:8/134:3 |
| 88 | `134:3` | `ODV` | `de_echo` | he who made both heaven and earth! | he who made both sky and earth! | De-echo & harmonize 121:2/124:8/134:3 |

---

## 6. Final Verifier Outputs

### `verify_wisdom.verify_range("PSA", range(120, 135))`
```python
{'book': 'PSA', 'chapters': 15, 'verses': 101,
 'issues': [
   'PSA 120: missing auditor_model', 'PSA 121: missing auditor_model',
   'PSA 122: missing auditor_model', 'PSA 123: missing auditor_model',
   'PSA 124: missing auditor_model', 'PSA 125: missing auditor_model',
   'PSA 126: missing auditor_model', 'PSA 127: missing auditor_model',
   'PSA 128: missing auditor_model', 'PSA 129: missing auditor_model',
   'PSA 130: missing auditor_model', 'PSA 131: missing auditor_model',
   'PSA 132: missing auditor_model', 'PSA 133: missing auditor_model',
   'PSA 134: missing auditor_model'
 ],
 'warnings': [], 'info': [],
 'h3068': 51, 'h3069': 0, 'h3050': 2,
 'oav_yhwh': 51, 'olv_yahweh': 51, 'odv_yahweh': 51,
 'poetry': 101, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`ch = 120..134`)
```text
Clean chapters: 15/15 (every chapter returned ([], []))
```
