# Pass 2B Literary, Register & Clean-Room Audit — Judges 17–21 (`JDG 17–21`)

> **Milestone:** Closing Judges & Milestone H1 (`5` chapters, `147` prose verses, `2,391` WLC tokens)  
> **Governance:** `CHARTER.md` v2.0, `data\ot\JDG\brief_JDG.md`, & `audit/OT_JDG_17_21_fidelity_audit.md`  
> **Auditor Scope:** Pass 2B Clean-Room Originality, Poetic/Narrative Cadence, Register & Tier Differentiation (`auditor_model` intentionally left as `""` for Pass 3)  
> **Status:** **PASS — 0 errors, 0 warnings** on `export_bible.audit_ot_chapter` across all 5 chapters (`ch_17.json`–`ch_21.json`)

---

## 1. Quantitative Verification Gate (`ch_17–21`)

| Ch | Verses | `is_poetry` | `\n` | `H3068` (Src / OAV / OLV / ODV) | All-Caps `LORD` | Single `[...]` (`OLV`/`ODV`) | ASCII Quotes | Curly Balance (Full Ch) | `auditor_model` | Gate Result |
|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 17 | 13 | 0 | 0 | `3 / 3 / 3 / 3` | 0 | 0 | 0 | **100% balanced** | `""` | **0 err / 0 warn** |
| 18 | 31 | 0 | 0 | `1 / 1 / 1 / 1` | 0 | 0 | 0 | **100% balanced** | `""` | **0 err / 0 warn** |
| 19 | 30 | 0 | 0 | `1 / 1 / 1 / 1` | 0 | 0 | 0 | **100% balanced** | `""` | **0 err / 0 warn** |
| 20 | 48 | 0 | 0 | `10 / 10 / 10 / 10` | 0 | 0 | 0 | **100% balanced** | `""` | **0 err / 0 warn** |
| 21 | 25 | 0 | 0 | `7 / 7 / 7 / 7` | 0 | 0 | 0 | **100% balanced** | `""` | **0 err / 0 warn** |
| **Total** | **147** | **0** | **0** | **`22 / 22 / 22 / 22`** | **0** | **0** | **0** | **100% balanced** | `""` | **0 err / 0 warn** |

### Post-Edit Word-Count Expansion Ratios (Strict Charter Window: `[0.85, 4.20]`)

| Ch | `OAV` [min, max] | `OLV` [min, max] | `ODV` [min, max] |
|---:|---|---|---|
| 17 | `[1.62, 2.67]` | `[1.54, 2.75]` | `[1.42, 2.62]` |
| 18 | `[1.42, 2.33]` | `[1.21, 2.42]` | `[1.31, 2.23]` |
| 19 | `[1.54, 3.00]` | `[1.50, 2.75]` | `[1.25, 2.75]` |
| 20 | `[1.18, 2.77]` | `[1.18, 2.57]` | `[1.00, 2.50]` |
| 21 | `[1.62, 2.88]` | `[1.47, 2.75]` | `[1.20, 3.12]` |

All 441 tier renderings (`147 × 3`) remain strictly inside `[0.85, 4.20]`.

---

## 2. Hard-Lock & Pass 2A Preservation Check

- **All `8` Pass 2A Surgical Fixes Preserved Intact (`verify_locks.py` = 100% PASS):**
  - `18:1` note (`suspended nun`, zero `x-suspended`)
  - `18:3 ODV` (`While they were near Micah’s house`)
  - `18:10 ODV` (`lacks nothing on earth.”`)
  - `18:30` note (`SUSPENDED NUN IN מְנַשֶּׁה!` + clean WLC prose, zero `Judg.xml` / `x-suspended` / `digitized JSON`)
  - `19:12` note (`Searing dramatic irony`)
  - `20:4` note (`five-day stay`)
  - `20:13` note (`(literally reading ‘and Benjamin were not willing’)`)
- **`6/6` *Ketiv/Qere* Verses (`17:2, 19:3, 19:25, 20:13, 21:20, 21:22`):** Primary tiers strictly follow *Qere* (e.g., `19:25` `as dawn rose` for `כַּעֲלוֹת`; `21:22` `to contend` for `לָרִיב`), and every verse retains explicit `Ketiv`/`Qere` documentation in `exegetical_note`.
- **`18:30` Suspended *Nun* Lock:** Primary tiers retain **`Manasseh`** verbatim across `OAV`, `OLV`, and `ODV`.
- **`19:22 ODV` Parity Lock:** Retains `so we can have sex with him!`, matching `GEN 19:5 ODV` verbatim.
- **Editorial Refrain Lock (`17:6; 18:1; 19:1; 21:25`):**
  - **`17:6` and `21:25` match 100% verbatim across ALL three tiers:**
    - `OAV`: `In those days there [was] no king in Israel; each man would do [what was] right in his own eyes.`
    - `OLV`: `In those days there was no king in Israel; each person would do what was right in his own eyes.`
    - `ODV`: `In those days Israel had no king; each person did what looked right in their own eyes.`
  - **`18:1` and `19:1` preserve the exact matching half-form opening clauses** (`In those days there was no king in Israel.` / `In those days Israel had no king.`).
- **Pass 2A Non-Blocking Checks Resolved:**
  - **`20:10` & `20:33` (`גֶּבַע` / `גָבַע`):** Confirmed 100% internally consistent across all three tiers (`OAV`: `Geba [Gibeah]`, `OLV`: `Geba`, `ODV`: `Gibeah`, with transparent apparatus notes at both verses). No edit needed.
  - **`21:22 ODV`:** Tightened `voluntarily give your daughters to them` → `give your daughters to them yourselves` to sharpen the elders’ legalistic play on emphatic `לֹא אַתֶּם` (“you yourselves”), while keeping `in the battle at Jabesh-gilead` as a clear dynamic-equivalence referent for `בַּמִּלְחָמָה`.

---

## 3. Tier Differentiation & Register Audit

| Check | `OLV` | `ODV` | Status |
|---|---:|---:|---|
| `shall` | 8 | **`0`** | **PASS** |
| Contractions (`don’t`, `it’s`, etc.) | **`0`** | **`0`** | **PASS** |
| Archaisms (`unto`, `ye`, `thee`, `thou`, `thy`, `hither`, `thither`, `verily`, etc.) | **`0`** | **`0`** | **PASS** |
| `behold` / `sons of Israel` / `sons of Benjamin` / `sons of Dan` | `13 / 21 / 16 / 7` | **`0 / 0 / 0 / 0`** | **PASS** — Crisp formal vs. contemporary register separation |
| Exact `OLV == ODV` or `OAV == OLV` duplicates | **`0`** | **`0`** | **PASS** |
| Stray markdown `*` or `_` in `exegetical_note` | — | **`0`** | **PASS** |
| Internal filenames / raw XML tags / JSON jargon in notes | — | **`0`** | **PASS** |
| Sober, dignified register across `19:22–30` (Gibeah) | Checked | Checked | **PASS** — Unblinking accuracy with grave literary restraint |

---

## 4. Itemized Clean-Room & Literary Edits (`31` Verses / `36` Tier Fields Across `5` Files)

All edits remove 6+ word verbatim echoes of commercial modern English translations (principally ESV, NIV, NASB, NLT, CSB, NRSV, NKJV, BSB) and sharpen Hebrew faithfulness, cadence, and cross-verse verbal echoes—without disturbing any locked glossary term, `H3068`, K/Q reading, or Pass 2A edit.

### `ch_17.json` (`4` verses / `6` fields)

| Verse | Tier | Before | After | Rationale |
|---:|---|---|---|---|
| `17:1` | `OLV` | `Now there was a man from the hill country of Ephraim whose name was Micah.` | `Now there was a man from the hill country of Ephraim; his name was Micah.` | Break 9-word CSB/NRSV/NASB/BSB echo; match Hebrew parataxis `וּשְׁמוֹ` |
| `17:1` | `ODV` | `There was a man living in the hill country of Ephraim whose name was Micah.` | `A man named Micah lived in the hill country of Ephraim.` | Crisper contemporary opening; breaks commercial echo |
| `17:2` | `OLV` | `He said to his mother, “The eleven hundred pieces of silver that were taken from you, about which you uttered a curse and also spoke it in my hearing—behold, the silver is with me; I took it.” And his mother said, “May my son be blessed by Yahweh!”` | `He said to his mother, “The eleven hundred silver pieces taken from you—for which you invoked a curse and spoke of it in my hearing—behold, the silver is here with me; I myself took it.” And his mother answered, “Blessed be my son by Yahweh!”` | Remove 22-word near-verbatim ESV echo; reflect emphatic `אֲנִי` (“I myself”) |
| `17:6` | `OLV` | `In those days there was no king in Israel; each person did what was right in his own eyes.` | `In those days there was no king in Israel; each person would do what was right in his own eyes.` | Reflect habitual Qal *yiqtol* `יַעֲשֶׂה` (“would do”) and break commercial echo (paired verbatim with `21:25`) |
| `17:6` | `ODV` | `In those days Israel had no king, so everyone did whatever seemed right in their own eyes.` | `In those days Israel had no king; each person did what looked right in their own eyes.` | Break NLT 7-word echo (`whatever seemed right in their own eyes`) while keeping `eyes` (paired verbatim with `21:25`) |
| `17:13` | `OLV` | `Then Micah said, “Now I know that Yahweh will prosper me, because I have a Levite as my priest.”` | `Then Micah said, “Now I know that Yahweh will do good to me, because the Levite has become my priest.”` | Remove near-verbatim ESV echo; tighten `יֵיטִיב` (“do good”, echoing `18:20`) and `הַלֵּוִי` |

### `ch_18.json` (`9` verses / `9` fields)

| Verse | Tier | Before | After | Rationale |
|---:|---|---|---|---|
| `18:7` | `OLV` | `...and had no dealings with anyone.` | `...and had no ties to anyone.` | Break 6-word ESV/CSB echo (paired with `18:28`) |
| `18:10` | `OLV` | `When you go, you will come upon an unsuspecting people, and the land is wide and spacious, for God has delivered it into your hand—a place where there is no lack of anything on the earth.”` | `When you go, you will come upon an unsuspecting people, and the land is broad and open, for God has given it into your hand—a place lacking nothing of all that is on earth.”` | Break 8-word ESV/NASB echo (`a place where there is no lack of anything`) |
| `18:14` | `OLV` | `...Now therefore, consider what you should do.”` | `...Now therefore, decide what you will do.”` | Break ESV echo; crisp Hebrew `דְּעוּ מַה־תַּעֲשׂוּ` |
| `18:19` | `OLV` | `They answered him, “Keep quiet! Put your hand over your mouth and come with us, and be to us a father and a priest. Is it better for you to be priest to the house of one man, or to be priest to a tribe and a clan in Israel?”` | `They answered him, “Be silent! Lay your hand on your mouth, go with us, and serve us as father and priest. Which is better for you—to serve as priest for a single man’s house, or for a tribe and a clan in Israel?”` | Remove 28-word near-verbatim ESV echo; brisk, commanding cadence |
| `18:25` | `OLV` | `And the sons of Dan said to him, “Do not let your voice be heard among us, lest fierce-tempered men fall upon you, and you lose your own life and the lives of your household!”` | `And the sons of Dan said to him, “Let your voice not be heard among us, lest fierce-tempered men fall upon you, and you forfeit your own life and the lives of your household!”` | Break 9-word ESV/NASB/NKJV echo; sharper rendering of `אָסַף` (“forfeit”) |
| `18:26` | `OLV` | `So the sons of Dan went on their way; and when Micah saw that they were too strong for him, he turned and went back to his house.` | `So the sons of Dan continued on their way; and Micah, seeing that they were stronger than he, turned around and returned to his house.` | Remove 16-word ESV/CSB/NRSV echo; closer to MT `מִמֶּנּוּ` (`3ms`) and `וַיִּפֶן וַיָּשָׁב` |
| `18:27` | `OLV` | `Taking what Micah had made and the priest who had belonged to him, they came upon Laish, upon a quiet and unsuspecting people; they struck them down with the edge of the sword and burned the city with fire.` | `Taking what Micah had made and the priest who had belonged to him, they marched against Laish—a people quiet and unsuspecting—struck them down by the edge of the sword, and burned the city with fire.` | Break 11-word ESV/NASB/NKJV/BSB echo (`with the edge of the sword and burned the city with fire`) |
| `18:28` | `OLV` | `...and they had no dealings with anyone.` | `...and they had no ties to anyone.` | Break 7-word ESV/CSB echo (harmonized with `18:7`) |
| `18:30` | `OLV` | `And the sons of Dan set up the carved image for themselves; and Jonathan son of Gershom, son of Manasseh—he and his sons—served as priests to the tribe of the Danites until the day of the captivity of the land.` | `So the sons of Dan set up the carved image for themselves; and Jonathan son of Gershom, son of Manasseh—he and his sons—served as priests for the Danite tribe until the day of the land’s exile.` | Remove 15-word ESV/NASB/NKJV echo; poetic cadence; strictly retains `Manasseh` |

### `ch_19.json` (`8` verses / `8` fields)

| Verse | Tier | Before | After | Rationale |
|---:|---|---|---|---|
| `19:9` | `OLV` | `...“Behold, now the day has waned toward evening; please spend the night. Behold, the day is drawing to its close; lodge here and let your heart be merry, and tomorrow you may rise early for your journey and go to your home.”` | `...“Behold, the day is already sinking toward evening; please stay the night. See, the day is nearly spent; lodge here and let your heart be glad, and tomorrow rise early for your journey and head for your home.”` | Remove 25-word near-verbatim ESV echo; warm, natural rhythm |
| `19:22` | `OLV` | `...“Bring out the man who came into your house, so that we may know him!”` | `...“Bring out the man who entered your house, so that we may know him!”` | Break 9-word ESV/NASB/NIV echo; preserve `GEN 19:5` parity (`so that we may know him!`) |
| `19:23` | `OLV` | `...Since this man has come into my house, do not commit this outrageous folly.` | `...Now that this man has entered my house, do not commit this outrageous folly.` | Break 7-word ESV echo; match `entered` in `19:22` |
| `19:24` | `OLV` | `Behold, here are my virgin daughter and his concubine; let me bring them out now. Violate them and do to them whatever is good in your eyes, but to this man do not commit such an outrageous deed.”` | `Behold, my virgin daughter and his concubine—let me bring them out to you. Violate them and do to them whatever is good in your eyes, but do not commit this outrageous folly against this man.”` | Remove 16-word near-verbatim ESV echo; harmonize `outrageous folly` (`נְבָלָה`) with `19:23` |
| `19:25` | `OLV` | `But the men would not listen to him. So the man seized his concubine and thrust her outside to them; and they knew her and abused her all night until the morning, and as dawn was breaking they let her go.` | `Yet the men refused to listen to him. So the man took hold of his concubine and thrust her outside to them; they knew her and abused her through the entire night until morning, and as dawn rose they let her go.` | Remove 14-word + 11-word ESV echoes; sober, dignified register; preserves Qere `כַּעֲלוֹת` |
| `19:27` | `OLV` | `...with her hands on the threshold.` | `...with her hands upon the threshold.` | Break 6-word ESV echo; grave literary cadence matching Hebrew `עַל` |
| `19:29` | `OLV` | `...and sent her throughout all the territory of Israel.` | `...and sent her out across the whole territory of Israel.` | Break 9-word ESV echo; dignified restraint |
| `19:30` | `OLV` | `And everyone who saw it said, “Nothing like this has ever happened or been seen from the day the sons of Israel came up out of the land of Egypt until this day! Consider it carefully, take counsel, and speak!”` | `And everyone who saw it said, “Never has anything like this happened or been seen since the day the sons of Israel came up from the land of Egypt until this day! Set your minds on it, take counsel, and speak!”` | Break 11-word ESV/NASB/NRSV/NKJV echo; preserve `שִׂימוּ־לָכֶם עָלֶיהָ` (`Set your minds on it`) |

### `ch_20.json` (`3` verses / `4` fields)

| Verse | Tier | Before | After | Rationale |
|---:|---|---|---|---|
| `20:1` | `OLV` | `Then all the sons of Israel marched out, and the congregation assembled as one man, from Dan to Beersheba, including the land of Gilead, before Yahweh at Mizpah.` | `Then all the sons of Israel marched out, and the congregation assembled as one man—from Dan to Beersheba, along with the land of Gilead—before Yahweh at Mizpah.` | Break 9-word ESV echo (`from Dan to Beersheba, including the land of Gilead`) |
| `20:13` | `OLV` | `...But the sons of Benjamin would not listen to the voice of their brothers, the sons of Israel.` | `...Yet the sons of Benjamin refused to heed the voice of their brothers, the sons of Israel.` | Break 9-word ESV echo; dignified diction; strictly preserves Qere `בְּנֵי` |
| `20:16` | `OLV` | `Among all these troops were seven hundred chosen left-handed men; every one of them could sling a stone at a hair and not miss.` | `Among all this force were seven hundred chosen left-handed men; every one of them could sling a stone straight at a hair and not miss.` | Break 9-word ESV/NIV/CSB/NRSV/BSB echo (`sling a stone at a hair and not miss`) |
| `20:16` | `ODV` | `Among all these soldiers were seven hundred elite left-handed warriors, every single one of whom could sling a stone at a hair and never miss.` | `Among all these soldiers were seven hundred elite left-handed warriors—each one able to hit a single hair with a slung stone without missing.` | Break commercial echo; sharp, kinetic contemporary English |

### `ch_21.json` (`7` verses / `9` fields)

| Verse | Tier | Before | After | Rationale |
|---:|---|---|---|---|
| `21:1` | `OLV` | `Now the men of Israel had sworn at Mizpah, saying, “No one among us shall give his daughter in marriage to Benjamin.”` | `Earlier, the men of Israel had taken an oath at Mizpah: “No one among us shall give his daughter in marriage to Benjamin.”` | Break 8-word ESV/NASB echo; highlight pluperfect flashback `וְאִישׁ יִשְׂרָאֵל נִשְׁבַּע` |
| `21:17` | `OLV` | `And they said, “There must be an inheritance for the survivors of Benjamin, so that a tribe will not be blotted out from Israel.` | `And they said, “The escaped remnant of Benjamin must have an inheritance, so that no tribe may be blotted out from Israel.` | Break 9-word ESV echo; closer to `יְרֻשַּׁת פְּלֵיטָה`; keeps multi-verse quote open into `21:18` |
| `21:19` | `OLV` | `So they said, “Behold, there is a yearly festival of Yahweh at Shiloh, which lies north of Bethel, east of the highway that goes up from Bethel to Shechem, and south of Lebonah.”` | `So they said, “Behold, there is an annual festival of Yahweh at Shiloh, north of Bethel, toward the sunrise from the main road ascending from Bethel to Shechem, and south of Lebonah.”` | Break 10-word ESV/NASB/CSB echo; vivid `מִזְרְחָה הַשֶּׁמֶשׁ` (“toward the sunrise”) |
| `21:20` | `OLV` | `And they instructed the sons of Benjamin, saying, “Go and lie in ambush in the vineyards,` | `And they instructed the sons of Benjamin, saying, “Go and lie in wait in the vineyards,` | Break 8-word ESV echo; echoes `OAV` (`lying-in-wait`) |
| `21:22` | `OLV` | `And when their fathers or their brothers come to complain to us, we will say to them, ‘Grant them graciously to us, because we did not capture a wife for each man in the battle; nor did you yourselves give them to them, or else you would now be guilty.’”` | `And if their fathers or brothers come to contend with us, we will say to them, ‘Be gracious to us regarding them, for we did not take a wife for every man in the battle; nor did you yourselves hand them over, otherwise you would now be guilty.’”` | Remove 22-word near-verbatim ESV echo; reflect Qere `לָרִיב` (`contend`) and `חָנּוּנוּ` |
| `21:22` | `ODV` | `...and since you did not voluntarily give your daughters to them, you are not guilty of breaking the oath.’”` | `...and since you did not give your daughters to them yourselves, you are not guilty of breaking the oath.’”` | Resolve Pass 2A note: tighten `voluntarily` → `yourselves` for crisp legalistic force (`לֹא אַתֶּם`) |
| `21:24` | `OLV` | `And the sons of Israel departed from there at that time, every man to his tribe and to his clan; and they went out from there, every man to his own inheritance.` | `Then the sons of Israel dispersed from there at that time, each man returning to his tribe and clan; and from there they set out, each to his own inheritance.` | Break 11-word + 8-word ESV echoes; sharper rendering of Hithpael `וַיִּתְהַלְּכוּ` (`dispersed`) |
| `21:25` | `OLV` | `In those days there was no king in Israel; each person did what was right in his own eyes.` | `In those days there was no king in Israel; each person would do what was right in his own eyes.` | Exact verbatim match with `17:6` (habitual `יַעֲשֶׂה`) |
| `21:25` | `ODV` | `In those days Israel had no king, so everyone did whatever seemed right in their own eyes.` | `In those days Israel had no king; each person did what looked right in their own eyes.` | Exact verbatim match with `17:6` (breaks NLT 7-word echo) |

---

## 5. Final Boundary & Sign-Off Note
- Only `translations/ot/JDG/ch_17.json`–`ch_21.json` and `exports/audit/OT_JDG_17_21_literary_audit.md` were written or modified.
- `auditor_model` remains `""` on all five chapters, ready for **Pass 3 Blind Back-Translation & Final Certification** (closing Judges & Milestone H1).
