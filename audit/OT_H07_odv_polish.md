# OT Batch H07 — ODV Polish Audit Report (`1SA 18–24`)

- **Scope:** `json/ot/1SA/ch_18.json` through `ch_24.json` (7 chapters, 186 verses)
- **Field Modified:** Top-level `dynamic` (`ODV`) only
- **Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Verifiers:** `export_bible.audit_ot_chapter("1SA", ch, src, tr)` & `verify_historical.py 1SA`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed across all non-`dynamic` JSON fields (`metadata`, `pericopes`, `analytical`, `literary`, `exegetical_note`, `is_poetry`, etc.) for `ch_18.json`–`ch_24.json` (canonical sorted JSON serialization, UTF-8):

| Check | SHA-256 |
| --- | --- |
| **Before** | `e51723d572035bda64b98a53a0acc11e6bc3b885eb65da333cfd0f3df1d90391` |
| **After** | `e51723d572035bda64b98a53a0acc11e6bc3b885eb65da333cfd0f3df1d90391` |
| **Status** | **MATCH (`100% identical`)** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Vv | OLV words | ODV before | ODV after | Δ vs. before | Δ vs. OLV | `;` | `—` | `>=32w` | `\bshall\b` | Contr. (NQ/P) | Ratio min–max | `Yahweh` err | `audit_ot_chapter` (E/W) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | ---: | :---: |
| 18 | 30 | 790 | 803 | 643 | −160 | −147 | 1 → 0 | 2 → 0 | 3 → 0 | 0 → 0 | 0 → 0 | 1.00–2.22 | 0 | 0 / 0 |
| 19 | 24 | 671 | 685 | 539 | −146 | −132 | 2 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | 1.00–2.22 | 0 | 0 / 0 |
| 20 | 42 | 1,191 | 1,223 | 925 | −298 | −266 | 2 → 0 | 4 → 0 | 4 → 0 | 0 → 0 | 0 → 0 | 0.89–1.89 | 0 | 0 / 0 |
| 21 | 16 | 447 | 503 | 382 | −121 | −65 | 0 → 0 | 3 → 0 | 2 → 0 | 0 → 0 | 0 → 0 | 1.04–2.40 | 0 | 0 / 0 |
| 22 | 23 | 688 | 721 | 571 | −150 | −117 | 2 → 0 | 2 → 0 | 2 → 0 | 0 → 0 | 0 → 0 | 1.08–1.73 | 0 | 0 / 0 |
| 23 | 28 | 724 | 782 | 606 | −176 | −118 | 0 → 0 | 2 → 0 | 1 → 0 | 0 → 0 | 0 → 0 | 1.05–1.92 | 0 | 0 / 0 |
| 24 | 23 | 651 | 635 | 520 | −115 | −131 | 0 → 0 | 4 → 0 | 1 → 0 | 0 → 0 | 0 → 0 | 0.93–1.83 | 0 | 0 / 0 |
| **Total** | **186** | **5,162** | **5,352** | **4,186** | **−1,166** | **−976** | **7 → 0** | **17 → 0** | **13 → 0** | **0 → 0** | **0 → 0** | **0.89–2.40** | **0** | **0 / 0** |

- **Contractions in dialogue:** Used naturally inside outer `“ ... ”` conversational human dialogue in 37 verses; **0** contractions in narrative prose, `is_poetry: true` (`18:7`), prayers (`23:10–11`), oaths/covenant vows (`19:6`, `20:3` oath clause, `20:12–15`, `20:21` oath clause, `20:42`, `24:7`, `24:11`, `24:22`), divine oracles (`23:2, 4, 11–12`, `24:5`), or prophetic directives (`22:5`).

---

## 3. Notable Before / After Samples

- **1SA 18:1**
  - **Before:** As soon as David finished talking with Saul, Jonathan felt a deep, lasting bond with David, and he loved him as deeply as his own life.
  - **After:** As soon as David finished talking with Saul, Jonathan’s soul was bound to David’s. He loved him as his own life.
  - *(Removes redundant filler intensifiers, restores Hebrew `נֶפֶשׁ` [soul], splits cleanly.)*

- **1SA 18:17**
  - **Before:** Then Saul told David, “Here is my oldest daughter Merab. I will give her to you as your wife—only prove yourself a brave warrior for me and fight the battles of Yahweh.” For Saul was thinking, “I will not lift my own hand against him; let the Philistines finish him off instead.”
  - **After:** Saul told David, “Here’s my oldest daughter Merab. I’ll give her to you as your wife. Just be a brave warrior and fight Yahweh’s battles.” Saul thought, “I will not strike him myself. Let the Philistines do it.”
  - *(Eliminates `—`, `;`, and stiff `For ` opener; keeps natural dialogue contractions distinct from Saul’s stark inner calculation.)*

- **1SA 19:4**
  - **Before:** Jonathan spoke up warmly for David to his father Saul. “Your Majesty must not sin against your servant David,” he pleaded. “He has never wronged you; on the contrary, everything he has done has been of tremendous benefit to you.
  - **After:** Jonathan spoke well of David to Saul. “Please don’t sin against your servant David,” he urged. “He hasn’t wronged you. Everything he’s done has brought you great benefit.
  - *(Removes `;` and `tremendous`, adds crisp conversational cadence.)*

- **1SA 20:21**
  - **Before:** Then I will send my attendant out and tell him, ‘Go find the arrows.’ If I call out to him, ‘Look, the arrows are on this side of you—pick them up,’ then come out, because as surely as Yahweh lives, you are completely safe and have nothing to fear.
  - **After:** Then I’ll send my boy out to find them. If I shout, ‘Look, the arrows are on this side of you! Pick them up!’ then come out. As Yahweh lives, you are safe and have nothing to fear.
  - *(Eliminates `—`, `completely`, and 35-word run-on; preserves dignified uncontracted oath clause.)*

- **1SA 21:2** *(EV 21:1; cf. Mark 2:26 note)*
  - **Before:** David went to the priestly town of Nob to see Ahimelech the priest. Ahimelech came out trembling to meet him and asked, “Why are you completely alone, with no one else with you?”
  - **After:** David went to Nob to see Ahimelech the priest. Ahimelech met him trembling. “Why are you alone,” he asked, “with no one else with you?”
  - *(Trims `completely` and glossing bloat `the priestly town of`, preserving Ahimelech clearly.)*

- **1SA 22:17**
  - **Before:** Then the king ordered the royal guards standing around him, “Turn and kill the priests of Yahweh! They have sided with David too—they knew he was running away and never told me!” But the king’s guards refused to lift a hand to strike down the priests of Yahweh.
  - **After:** The king ordered the royal guards, “Turn and kill the priests of Yahweh! They sided with David too. They knew he fled and never told me.” But the guards refused to strike down the priests of Yahweh.
  - *(Removes `—`, tightens pacing, preserves both `priests of Yahweh` tokens verbatim.)*

- **1SA 23:23**
  - **Before:** Scout out every single hiding place he uses and come back to me with solid facts. Then I will march with you, and if he is anywhere in the region, I will track him down through every clan in Judah.”
  - **After:** Scout out every hiding place he uses and bring solid facts. Then I’ll go with you. If he’s anywhere in the land, I’ll track him through every clan in Judah.”
  - *(Trims `every single` filler; breaks cleanly into crisp dialogue.)*

- **1SA 24:5** *(EV 24:4)*
  - **Before:** David’s men urged him, “This is the very day Yahweh spoke of when he said, ‘I am handing your enemy over to you so you can do to him whatever you see fit.’” So David crept forward and quietly sliced off the edge of Saul’s robe.
  - **After:** David’s men whispered, “This is the day Yahweh promised: ‘I am handing your enemy over. Do to him whatever you see fit.’” So David crept up and quietly cut the corner of Saul’s robe.
  - *(Splits quoted oracle cleanly, preserves `corner of Saul’s robe` linking directly to v. 6, v. 12, and 15:27–28.)*

---

## 4. Verifier & Gate Results

| Gate | Requirement | Result |
| --- | --- | --- |
| Non-`dynamic` SHA-256 | Before == After | **PASS** (`e51723d5...d90391`) |
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on all 7 ch | **PASS** (`0/0` on all 7 chapters; `1SA 20:28` ratio fixed `0.82 → 1.09`) |
| `verify_historical.py 1SA` | Whole-book verification | **PASS** (`PERFECT — 0 errors, 0 warnings`) |
| Divine Name lock (`H3068`/`H3069`) | `Yahweh` count per verse `>= count(H3068+H3069)` | **PASS** (0 violations) |
| All-caps `LORD` | `0` | **PASS** (`0`) |
| Archaic `\bshall\b` | `0` | **PASS** (`0`) |
| Ratio band `[0.85, 4.20]` | Strict per-verse compliance | **PASS** (`0.89–2.40`) |
| Poetry `\n` parity | Exact match on `is_poetry: true` (`18:7`) | **PASS** (`2` `\n` / `3` lines) |
| Curly quotes balance | Outer `“ ”`, nested `‘ ’` balanced | **PASS** (`0` double/single balance issues) |
| ASCII quotes (`'`/`"`) | `0` | **PASS** (`0`) |
| Single brackets (`[...]`) | `0` | **PASS** (`0`) |
| Markdown italics (`*`/`_`) | `0` | **PASS** (`0`) |
| Doubled words | `0` | **PASS** (`0`) |
| Unicode NFC clean | 100% NFC | **PASS** (100%) |
| UTF-8 formatting | `indent=2`, `ensure_ascii=False`, trailing `\n` | **PASS** (all 7 files) |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| --- | --- | --- | --- | --- |
| 1SA 18:7 | sang back and forth | וַתַּעֲנֶינָה (H6030) | answered one another in song / led the chorus | Homograph עָנָה IV (‘sing antiphonally’), cf. Exod 15:21; LXX ἐξῆρχον (‘led the chorus’). |
| 1SA 18:9 | with an envious eye | עוֹיֵן (H5770) | with growing suspicion / eyeing him jealously | Biblical hapax denominative participle from עַיִן (‘eye’); LXX ὑποβλεπόμενος (‘looking askance’). |
| 1SA 18:18 | my family | חַיַּי (H2416) | my kinsfolk / my community | Single canonical instance of BDB homograph חַי III (‘kinsfolk/family’), parallel to מִשְׁפַּחַת אָבִי. |
| 1SA 19:13 | a cushion of goat’s hair | כְּבִיר הָעִזִּים (H3523 + H5795) | a quilt of goat’s hair / goat-hair netting | Occurs only here and v. 16; likely a woven hairpiece mimicking a sleeper’s dark hair (LXX misread כָּבֵד ‘liver’). |
| 1SA 20:14 | While I still live, show me… | וְלֹא אִם־עוֹדֶנִּי חָי | If indeed I remain alive, will you not show me… | Triple וְלֹא crux; either optative/rhetorical negative or LXX splits final clause into v. 15’s protasis. |
| 1SA 20:19 | beside the stone Ezel | אֵצֶל הָאֶבֶן הָאָזֶל (H68 + H237) | beside the stone of departure / that stone cairn | Unclear toponym; LXX reads παρὰ τὸ ἐργὰβ ἐκεῖνο (‘beside that cairn’, reflecting הָאַרְגָּב). |
| 1SA 21:6 | My men’s gear stays consecrated | וַיִּהְיוּ כְלֵי־הַנְּעָרִים קֹדֶשׁ | My men’s bodies stay ritually pure | Noun כְּלִי (‘vessel/gear’) may denote soldiers’ packs/equipment or euphemistically their bodies (cf. 1 Thess 4:4). |
| 1SA 23:28 | Rock of Escape | סֶלַע הַמַּחְלְקוֹת (H5555) | Rock of Divisions / Rock of Partings | Root חָלַק covers both ‘divide/part’ (LXX Πέτρα ἡ μερισθεῖσα) and ‘be smooth / slip away’. |

---

## Note-vs.-ODV Flags

None. All four `exegetical_note` entries that explicitly reference `ODV` wording or the `Mark 2:25–26` parallel remain 100% consistent with the polished `dynamic` text:
- `1SA 21:2` — `Ahimelech the priest` retained clearly (aligned with Mark 2:25–26 note).
- `1SA 21:7` — `consecrated bread` and `bread of the Presence` retained clearly (aligned with Mark 2:25–26 note).
- `1SA 24:4` — `relieve himself` retained verbatim (matches note citation `while ODV renders naturally (‘relieve himself’)`).
- `1SA 24:22` — `descendants` and `cut off` retained verbatim (matches note citation `ODV ‘descendants’` and locked `כָּרַת`).
