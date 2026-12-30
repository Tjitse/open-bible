# OT Batch H18 — `ODV` (`dynamic`) Polish Audit: 1 Chronicles 20–29

- **Scope:** `json/ot/1CH/ch_20.json` through `ch_29.json` (`10` chapters, `268` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\1CH\ch_20.json`–`ch_29.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_20.json`–`ch_29.json`:

| State | SHA-256 |
|---|---|
| **Before** | `2dd3efd16e8e8ea1b61bf36a4d67b2a7797f6810bc2df7c791c9c68af33615fd` |
| **After** | `2dd3efd16e8e8ea1b61bf36a4d67b2a7797f6810bc2df7c791c9c68af33615fd` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 8 | 274 | 247 | 217 | -20.8% | -12.1% | 1 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.17–2.11 | 0 / 0 |
| 21 | 30 | 865 | 841 | 708 | -18.2% | -15.8% | 0 → 0 | 2 → 0 | 3 → 0 | 0 | 0 | 0.86–2.17 | 0 / 0 |
| 22 | 19 | 566 | 567 | 473 | -16.4% | -16.6% | 0 → 0 | 0 → 0 | 2 → 0 | 0 | 0 | 1.06–2.11 | 0 / 0 |
| 23 | 32 | 623 | 656 | 498 | -20.1% | -24.1% | 0 → 0 | 7 → 0 | 5 → 0 | 0 | 0 | 1.00–2.33 | 0 / 0 |
| 24 | 31 | 493 | 509 | 398 | -19.3% | -21.8% | 0 → 0 | 2 → 0 | 5 → 0 | 0 | 0 | 1.05–2.00 | 0 / 0 |
| 25 | 31 | 467 | 499 | 422 | -9.6% | -15.4% | 24 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.06–1.89 | 0 / 0 |
| 26 | 32 | 687 | 663 | 519 | -24.5% | -21.7% | 0 → 0 | 6 → 0 | 1 → 0 | 0 | 0 | 0.90–2.50 | 0 / 0 |
| 27 | 34 | 727 | 738 | 583 | -19.8% | -21.0% | 16 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.13–2.00 | 0 / 0 |
| 28 | 21 | 747 | 776 | 606 | -18.9% | -21.9% | 6 → 0 | 5 → 0 | 9 → 0 | 0 | 0 | 1.19–2.33 | 0 / 0 |
| 29 | 30 | 915 | 899 | 746 | -18.5% | -17.0% | 1 → 0 | 3 → 0 | 6 → 0 | 0 | 0 | 0.93–2.23 | 0 / 0 |
| **TOT** | **268** | **6,364** | **6,395** | **5,170** | **-18.8%** | **-19.2%** | **48 → 0** | **33 → 0** | **35 → 0** | **0** | **0** | **0.86–2.50** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **1CH 20:2** (semicolon split, filler `enormous` trimmed):
  - **Before:** David took the crown of their king from his head; it weighed a talent of gold and was set with a precious stone, and it was placed on David’s head. He also carried off an enormous amount of plunder from the city.
  - **After:** David took the crown from their king’s head. It weighed a talent of gold, was set with a precious stone, and was placed on David’s head. He also carried off a great deal of plunder from the city.

- **1CH 21:3** (natural conversational dialogue contraction `aren’t` in Joab’s reply to David):
  - **Before:** But Joab replied, “May Yahweh multiply his people a hundred times over! My lord the king, are they not all your servants? Why does my lord want to do this? Why bring guilt upon Israel?”
  - **After:** Joab replied, “May Yahweh multiply his people a hundred times over! My lord the king, aren’t they all your servants? Why do you want to do this? Why bring guilt on Israel?”

- **1CH 21:12** (66w oracle choice split into crisp modern sentences; em-dash removed; nested curly quotes preserved):
  - **Before:** either three years of famine, or three months of being swept away before your adversaries while the swords of your enemies overtake you, or three days of the sword of Yahweh—a plague across the land, with the angel of Yahweh bringing destruction throughout all the territory of Israel.’ Now decide what answer I should take back to the one who sent me.”
  - **After:** three years of famine, or three months fleeing before your foes as their swords overtake you. Or choose three days of Yahweh’s sword, a plague across the land, with the angel of Yahweh destroying Israel’s territory.’ Now tell me what answer to take back to the one who sent me.”

- **1CH 25:9–10** (24 semicolons eliminated across musician lot roster; tighter than `OLV`):
  - **Before:** `25:9` The first lot fell to Joseph, of the family of Asaph; the second fell to Gedaliah, along with his relatives and sons, twelve in all; / `25:10` the third to Zaccur, his sons and relatives, twelve in all;
  - **After:** `25:9` The first lot fell to Joseph of Asaph’s family. The second fell to Gedaliah, his sons and brothers, twelve. / `25:10` The third fell to Zaccur, his sons and brothers, twelve.

- **1CH 27:16** (16 semicolons cleared across tribal leaders list):
  - **Before:** These were the leaders over the tribes of Israel: Eliezer son of Zichri was the leader of the Reubenites; Shephatiah son of Maacah led the Simeonites;
  - **After:** These led the tribes of Israel: Eliezer son of Zichri led Reuben. Shephatiah son of Maacah led Simeon.

- **1CH 28:1** (long assembly roster split cleanly while preserving `every capable man`):
  - **Before:** David summoned all the officials of Israel to Jerusalem: the tribal leaders, the commanders of the divisions that served the king, the commanders of thousands and hundreds, the stewards overseeing all the property and livestock of the king and his sons, along with the court officials, the elite warriors, and every capable fighting man.
  - **After:** David summoned all Israel’s officials to Jerusalem: tribal leaders, division commanders serving the king, and commanders of thousands and hundreds. With them came the royal property and livestock stewards, court officials, mighty warriors, and every capable man.

- **1CH 29:16** (dignified prayer preserved uncontracted; filler `vast` trimmed):
  - **Before:** Yahweh our God, all this vast supply that we have gathered to build a temple for your holy name comes from your hand, and all of it belongs to you.
  - **After:** Yahweh our God, all this abundance we have gathered to build a house for your holy name comes from your hand, and all of it belongs to you.

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("1CH", ch, src, tr)` (chs 20–29):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_historical.py 1CH` (whole-book read-only check):** **PERFECT — `0` errors, `0` warnings** (`29` chapters, `943` verses, `auditor_model: 29/29`, `H3068=175, H3069=0 | OAV YHWH=175, OLV Yahweh=175, ODV Yahweh=175`, `Poetry: 30/30`, `K/Q noted: 40/40 (41 pairs)`). Note: `ch_01`–`ch_19` were not touched by H18.
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (0 deficits across all 268 verses; `28:13` explicitly preserves both occurrences of `Yahweh’s house`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For ` conjunction, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`, `Furthermore,`, `Accordingly,`):** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `enormous`, `extraordinarily`, `exceedingly`, `immense`):** `0`.
- **Contractions:** `4` (`21:3` `aren’t`, `21:13` `I’m` / `Don’t`, `21:23` `I’m`), ALL strictly inside conversational human dialogue (`dq_depth == 1`). **0** in narrative prose, **0** in prayers (`21:8, 17`; `29:10–19`), **0** in divine speeches (`21:10–12, 15`; `22:8–10`; `28:3, 6–7`), **0** in royal charges/lists/genealogies.
- **Poetry `\n` Parity:** `0` poetry verses in chs 20–29 (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances across all 10 chapters.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.86–2.50`** (strictly inside bounds; `21:7` raised from transient `0.78` to `0.89`).
- **Charter §4.2 / §4.3 & Glossary Locks Preserved:** `man of great height` (`20:6`), `man of rest` (`22:9`), `man of God` (`23:14`), `man of war` (`28:3`), `brothers` / `men` / `sons` preserved where explicit in Hebrew, `gold darics` (`29:7`), `temple complex` (`29:1, 19`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 1CH 20:3 | cut them with a saw, iron picks, and saws | וַיָּשַׂר בַּמְּגֵרָה וּבַחֲרִיצֵי הַבַּרְזֶל וּבַמְּגֵרוֹת | put them to work with saws, iron picks, and axes | Follows MT Chronicles hapax `וַיָּשַׂר` (`שׂוּר`, H7787) faithfully without harmonizing to 2 Sam 12:31 (`וַיָּשֶׂם`). |
| 1CH 20:5 | Elhanan son of Jair killed Lahmi, the brother of Goliath from Gath | וַיַּךְ אֶלְחָנָן בֶּן־יָעִיר אֶת־לַחְמִי אֲחִי גָּלְיָת הַגִּתִּי | Elhanan son of Jaare-oregim killed Goliath the Gittite | Retains MT 1 Chr 20:5 (with Qere `יָעִיר`) without harmonizing to 2 Sam 21:19. |
| 1CH 21:1 | Satan rose against Israel | וַיַּעֲמֹד שָׂטָן עַל־יִשְׂרָאֵל | an adversary rose against Israel | Anarthrous `שָׂטָן` (H7854) permits either the proper name `Satan` or an unspecified `adversary`; `Satan` reflects the Chronicler’s theological reading alongside 2 Sam 24:1. |
| 1CH 27:5 | Benaiah son of Jehoiada the chief priest | בְּנָיָהוּ בֶן־יְהוֹיָדָע הַכֹּהֵן רֹאשׁ | Benaiah son of Jehoiada, the priest, as chief | `הַכֹּהֵן רֹאשׁ` may modify Jehoiada (`the chief priest`, matching `OLV`/`ODV`) or identify Benaiah himself as `chief`. |
| 1CH 28:12 | all the Spirit had placed in his mind | כֹּל אֲשֶׁר הָיָה בָרוּחַ עִמּוֹ | everything he had in his spirit | `בָרוּחַ` (H7307) admits both divine inspiration (`the Spirit`, cf. v. 19) and David’s own inner conception (`his spirit/mind`, LXX `ἐν πνεύματι αὐτοῦ`). |
| 1CH 28:18 | the golden chariot, the cherubim | הַמֶּרְכָּבָה הַכְּרֻבִים זָהָב | the golden chariot-throne formed by the cherubim | Appositional syntax linking the Ark’s cherubim throne to later `merkabah` chariot imagery. |
| 1CH 29:1 | this temple complex | הַבִּירָה | this palace / citadel | Late Biblical Hebrew `בִּירָה` (H1002; cf. `29:19`) refers to a grand fortified compound or palace-temple complex. |

---

## Note-vs.-ODV Flags

None. All 4 `exegetical_note` entries referencing `ODV`/`dynamic` across 1 Chronicles 20–29 (`24:23` supplying `Hebron`, `27:5` `the chief priest`, `27:12` `Benjamin`, and `28:12` inner reception of Spirit-given design) remain 100% consistent with the polished `ODV` text.
