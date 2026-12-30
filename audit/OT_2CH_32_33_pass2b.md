# Pass 2B Audit Report — 2 Chronicles (`2CH`) Chapters 32–33

- **Scope:** `ch_32.json` (`33` prose vv, `549` WLC tokens) and `ch_33.json` (`25` prose vv, `380` WLC tokens) — **`58` verses, `929` WLC tokens**
- **Governance:** `CHARTER.md` v2.0, `brief_2CH.md`, `glossary_historical.json`
- **Auditor Stamp:** `auditor_model` intentionally left `""` (reserved for Pass 3)
- **Automated Gate Status:**
  - `export_bible.audit_ot_chapter('2CH', 32, ...)` → **`([], [])`**
  - `export_bible.audit_ot_chapter('2CH', 33, ...)` → **`([], [])`**

---

## 1. Summary of Pass 2B Findings & Fixes

All mandatory register violations detected in `OLV` (**3× `shall`**, **3× `behold`**) were eliminated, and **`41` verses** received targeted literary polish (`41` `OLV` + `5` `ODV` = **`46` tier edits**) to sharpen 3-tier separation, smooth English cadence, and strip close phrasing echoes of modern commercial translations (especially in Hezekiah’s speech `32:7–8`, Sennacherib’s taunts `32:10–15`, Hezekiah’s closing narrative `32:21–33`, Manasseh’s apostasy/repentance `33:6–19`, and Amon `33:22–23`).

### Mandatory Register Violations Eliminated (`6/6`)
| Ref | Tier | Found | Resolved |
|---|---|---|---|
| `32:12` | `OLV` | `shall` (2×) | `“You will bow down before one altar, and upon it you will burn offerings”` |
| `32:32` | `OLV` | `behold` | Removed; recast cleanly as `As for the rest of the history of Hezekiah and his devout deeds, they are recorded…` |
| `33:4` | `OLV` | `shall` (1×) | `“In Jerusalem my name will endure forever.”` |
| `33:18` | `OLV` | `behold` | Removed; recast with em-dash pivot `…they are recorded in the Chronicles of the Kings of Israel.` |
| `33:19` | `OLV` | `behold` | Removed; recast with em-dash pivot `…they are written in the Chronicles of the Seers.` |

---

## 2. Itemized Surgical Edits

### Chapter 32 (`25` verses: `25` `OLV`, `4` `ODV`)
- **`32:1` (`OLV`):** `break through them` → `breach them` (tighter siege diction for `בָּקַע`).
- **`32:5` (`OLV`):** Recast ESV-adjacent clause cadence → `He took courage, rebuilt every broken section of the wall, and raised it to the height of the towers, with a second wall outside it. He also reinforced the Millo in the City of David and fashioned a great store of weapons and shields.`
- **`32:6` (`OLV`):** Trimmed redundant `to himself` and restored Hebrew heart idiom (`עַל־לְבָבָם`) → `…and spoke reassurance to their hearts, saying,`.
- **`32:7` (`OLV` + `ODV`):** Removed ESV/NIV echoes from Hezekiah’s rallying speech while keeping the canonical `Be strong and courageous!` echo (`OLV`) and urgent contemporary flow (`ODV`):
  - `OLV`: `“Be strong and courageous! Do not fear or be crushed in spirit before the king of Assyria and the whole throng with him, for one greater stands with us than with him.`
  - `ODV`: `“Stay strong and take courage! Do not panic or lose heart over the king of Assyria and the massive army he has brought—the one on our side is far greater than everything on his.`
- **`32:8` (`OLV` + `ODV`):** Removed near-verbatim ESV echo (`took confidence from the words of Hezekiah…`) and preserved `סָמַךְ` (*rested their trust on*) + `זְרוֹעַ בָּשָׂר` (*arm of flesh*):
  - `OLV`: `With him is an arm of flesh, yet Yahweh our God is with us to aid us and to fight our battles.” So the people rested their trust on the words of Hezekiah king of Judah.`
  - `ODV`: `Only human strength backs him, but Yahweh our God stands with us to help us and fight our battles.” The people drew fresh courage from the words of King Hezekiah of Judah.`
- **`32:9` (`OLV`):** Freshened `was besieging Lachish with all his imperial forces` → `lay before Lachish with all his royal forces` (and smoothed `and to all Judah`).
- **`32:10` (`OLV`):** Recast ESV echo → `Upon what are you relying as you sit out the siege in Jerusalem?`.
- **`32:11` (`OLV`):** Refreshed clause rhythm while retaining `misleading` (`סוּת`) and `grasp` (`כַּף`).
- **`32:12` (`OLV` + `ODV`):** Eliminated `shall` (2×) and ESV phrasing in `OLV`; varied `ordering` → `telling` in `ODV` for clean tier separation.
- **`32:13` (`OLV`):** Recast ESV echo → `Are you unaware of what I and my fathers have done to all the peoples of the lands? Were the gods of the nations of those lands in any way able to deliver their land from my hand?` (retains singular `אַרְצָם`, plural *gods*, emphatic inf. abs. force).
- **`32:14` (`OLV`):** Broke verbatim ESV match with crisp em-dash syntax → `Which of all the gods of those nations—nations my fathers consigned to utter destruction—could deliver his people from my hand, that your God could deliver you from my hand?`.
- **`32:15` (`OLV` + `ODV`):** Refreshed ESV echo in `OLV` (`Therefore, do not let Hezekiah deceive you or lead you astray like this…`); tightened `much less` → `how much less` in `ODV` to align `HTa` `אַף` lock across all three tiers.
- **`32:16` (`OLV`):** `said still more` → `spoke even more` (matching `דִּבְּרוּ`).
- **`32:18` (`OLV`):** Refreshed ESV-adjacent cadence → `They called out loudly in the tongue of Judah to the people of Jerusalem standing on the wall, aiming to frighten and dismay them so that they might seize the city.`.
- **`32:21` (`OLV`):** Broke ESV cadence and rendered *Qere* `וּמִיצִיאֵי מֵעָיו` vividly → `Then Yahweh sent an angel who wiped out every valiant warrior, leader, and commander in the camp of the king of Assyria. He retreated to his own land disgraced; and when he entered the house of his god, some born of his own body struck him down there with the sword.`.
- **`32:23` (`OLV`):** Freshened `brought gifts… precious things… exalted in the sight of` → `brought tribute… costly gifts… stood exalted in the eyes of`.
- **`32:24` (`OLV`):** Sharpened fidelity to `וַיֹּאמֶר לוֹ` and `מוֹפֵת` → `fell gravely ill, near to death. He prayed to Yahweh, who spoke to him and granted him a wondrous sign.`.
- **`32:25` (`OLV`):** Refreshed ESV echo → `Yet Hezekiah did not respond as befitted the kindness shown to him, for his heart grew haughty; so wrath came upon him and upon Judah and Jerusalem.`.
- **`32:26` (`OLV`):** Refreshed ESV echo while retaining `humbled himself` and `in the days of Hezekiah` (distinct from `ODV` `during Hezekiah’s lifetime`).
- **`32:27` (`OLV`):** Tightened phrasing to `abundant riches and honor` (distinct from `ODV` `immense wealth`) and streamlined preposition chain.
- **`32:29` (`OLV`):** Refreshed ESV echo → `He also established towns for himself and acquired vast flocks and herds, for God had granted him abundant possessions.`.
- **`32:30` (`OLV`):** Restored `straight downward` (`יָשַׁר` + `לְמַטָּה`) and refreshed cadence → `prospered in all his undertakings.`.
- **`32:31` (`OLV`):** Broke verbatim ESV match → `Yet when the envoys of the princes of Babylon were sent to him to inquire about the wondrous sign that had occurred in the land, God withdrew from him to test him and to know all that was in his heart.`.
- **`32:32` (`OLV`):** Removed `behold`; retained locked `devout deeds` (`OLV`) / `faithful deeds` (`ODV`).
- **`32:33` (`OLV`):** `in the upper part of` → `on the ascent of` (closer to `בְּמַעֲלֵה`), `did him honor` → `paid him honor`.

### Chapter 33 (`16` verses: `16` `OLV`, `1` `ODV`)
- **`33:3` (`OLV`):** Dropped `For` → `He rebuilt…`.
- **`33:4` (`OLV`):** Eliminated `shall` → `“In Jerusalem my name will endure forever.”`.
- **`33:6` (`OLV`):** Broke verbatim ESV match while preserving `mediums` and `necromancers` lock and literal `passed his sons through the fire` → `He passed his sons through the fire in the Valley of the Son of Hinnom; he practiced soothsaying, divination, and sorcery, and consulted mediums and necromancers. He multiplied evil in the eyes of Yahweh, provoking him to anger.`
- **`33:7` (`OLV`):** Tightened ESV-adjacent cadence and used `I will set my name forever;` (differentiated from `ODV` `establish`).
- **`33:8` (`OLV`):** Elevated cadence → `and never again will I remove the foot of Israel from the land I appointed for your fathers, if only they take care to do all that I have commanded them—the entire law, the statutes, and the ordinances delivered through Moses.”`.
- **`33:9` (`OLV`):** Smoothed clause connection → `Manasseh led Judah and the inhabitants of Jerusalem astray, so that they did more evil than the nations whom Yahweh had destroyed before the people of Israel.`.
- **`33:11` (`OLV`):** Refreshed cadence while preserving locked `hooks` and `bronze fetters`.
- **`33:12` (`OLV` + `ODV`):** Removed verbatim ESV match (`entreated the favor…`) and kept tiers distinct while preserving `humbled`:
  - `OLV`: `In his distress he sought the favor of Yahweh his God and humbled himself greatly before the God of his fathers.`
  - `ODV`: `When distress struck, he cried out for mercy from Yahweh his God and humbled himself deeply before the God of his ancestors.`
- **`33:13` (`OLV`):** Removed verbatim ESV match (`was moved by his entreaty`) with a precise rendering of tolerative Niphal `וַיֵּעָתֶר לוֹ` → `He prayed to him, and God yielded to his entreaty, heard his supplication, and restored him to Jerusalem and to his kingdom. Then Manasseh knew that Yahweh is God.`.
- **`33:14` (`OLV`):** Refreshed ESV-adjacent fortification report into fluid literary prose.
- **`33:15` (`OLV`):** Tightened phrasing while preserving `mountain of the house of Yahweh` formally.
- **`33:16` (`OLV`):** Eliminated `sacrificed… sacrifices` repetition while keeping *Qere*-based `rebuilt`.
- **`33:18` (`OLV`):** Removed `behold`; polished closing source formula.
- **`33:19` (`OLV`):** Removed `behold`, echoed `yielded to his entreaty` (`v. 13`), and preserved locked `Chronicles of the Seers`.
- **`33:22` (`OLV`):** `images` → `carved images` (consistent with `הַפְּסִילִים` in `v. 19`).
- **`33:23` (`OLV`):** Refreshed ESV echo → `Yet he did not humble himself before Yahweh as Manasseh his father had humbled himself; instead, this Amon multiplied his guilt.`.

---

## 3. Pass 2A Locks & Hygiene Verification Matrix

| Check | `ch_32.json` | `ch_33.json` | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | PASS |
| Verse / WLC Token Counts | `33` vv / `549` tok | `25` vv / `380` tok | PASS |
| `H3068` (`OAV` `YHWH` / `OLV`+`ODV` `Yahweh`) | `9 / 9 / 9` (`0` `LORD`) | `19 / 19 / 19` (`0` `LORD`) | PASS |
| `H430` (*God* / plural *gods* in `32:13–19`) | `15` (plural *gods* kept) | `10` | PASS |
| `H136` / `H3069` / `H3050` | `0 / 0 / 0` | `0 / 0 / 0` | PASS |
| `is_poetry: false` & `0` `\n` | `33/33` | `25/25` | PASS |
| K/Q (*Qere* followed + both cited) | `32:21` (`ומיציאו` / `וּמִיצִיאֵי`) | `33:16` (`ויכן` / `וַיִּבֶן`) | PASS |
| `32:15` `HTa` `אַף` (*how much less*) | All 3 tiers | — | PASS |
| `32:32` *devout/faithful deeds* | `OLV` `devout deeds`, `ODV` `faithful deeds` | — | PASS |
| `33:6` *mediums / necromancers / spiritists* + Swete | — | Present + `ἐνγαστριμύθους` | PASS |
| `33:11` Assyrian *hooks* / `33:12–13` *humbled* | — | All 3 tiers | PASS |
| `33:19` `OLV` *Chronicles of the Seers* | — | Exact match | PASS |
| Zero Qumran / DSS citations | `0` | `0` | PASS |
| `OLV` / `ODV` `behold`, `shall`, contractions, `[...]` | `0` | `0` | PASS |
| Straight ASCII quotes, stray `*`/`_`, doubled words | `0` | `0` | PASS |
| Curly quotes (`“ ”` chapter-balanced, `‘ ’` balanced) | PASS | PASS | PASS |
| Note meta-language / raw XML / internal filenames | `0` | `0` | PASS |
| `auditor_model` | `""` (unstamped) | `""` (unstamped) | PASS |

**Pass 2B Verdict:** **PASS — ready for Pass 3 final verification & stamping.**
