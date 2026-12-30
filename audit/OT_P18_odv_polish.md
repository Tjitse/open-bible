# OT Batch P18 (`DEU 12–22`) — ODV Polish Audit Report

**Scope:** `json/ot/DEU/ch_12.json`–`ch_22.json` (11 chapters, 259 verses; `dynamic` / `ODV` field only)  
**Division Glossary:** `reader\data\PENTATEUCH_glossary.json`  
**Source Hebrew:** `data\ot\DEU\ch_12.json`–`ch_22.json`  
**Edited Verses:** 110 verses updated across DEU 12–22 (note: `15:2` updated in refinement pass alongside `14:24` and `16:3`)  
**Special Anchors Verified (Uncontracted & Preserved):**
- `DEU 17:14–20` (Law of the King)
- `DEU 18:15–18` (Prophet like Moses — NT-quoted anchor)
- `DEU 21:23` (`because anyone hung on a tree is cursed by God` — `GAL 3:13` anchor, also harmonizing `ODV` with the verse's existing `exegetical_note`)

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over all 11 chapter JSON objects (`ch_12.json`–`ch_22.json`) with every verse's `dynamic` key stripped, sorted keys, UTF-8, `ensure_ascii=False`.

| Check | SHA-256 |
|---|---|
| **Before** | `467702c8fe45a04e7c85e832aeb63dafde69c28cf1350bf48739203485781687` |
| **After** | `467702c8fe45a04e7c85e832aeb63dafde69c28cf1350bf48739203485781687` |
| **Match** | **100% IDENTICAL** (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and all metadata untouched) |

---

## 2. Per-Chapter Quantitative Metrics Table

| Ch | Vv | OLV | ODV Before | ODV After | Delta (After − Before) | `;` (B→A) | `—` (B→A) | `>=32w` (B→A) | Ratio Min–Max (After) | `audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 12 | 31 | 902 | 945 | 847 | −98 | 4→0 | 8→0 | 11→0 | 1.042–2.417 | `e=0 w=0` |
| 13 | 19 | 571 | 568 | 512 | −56 | 3→0 | 11→0 | 3→0 | 1.077–2.273 | `e=0 w=0` |
| 14 | 29 | 611 | 636 | 579 | −57 | 4→0 | 6→0 | 5→0 | 1.000–2.571 | `e=0 w=0` |
| 15 | 23 | 608 | 640 | 615 | −25 | 4→0 | 4→0 | 2→0 | 1.308–3.000 | `e=0 w=0` |
| 16 | 22 | 671 | 627 | 574 | −53 | 5→0 | 3→0 | 5→0 | 1.333–2.444 | `e=0 w=0` |
| 17 | 20 | 662 | 648 | 584 | −64 | 4→0 | 6→0 | 7→0 | 0.917–2.857 | `e=0 w=0` |
| 18 | 22 | 552 | 554 | 538 | −16 | 3→0 | 2→0 | 2→0 | 1.316–3.571 | `e=0 w=0` |
| 19 | 21 | 581 | 583 | 560 | −23 | 0→0 | 3→0 | 4→0 | 1.111–2.667 | `e=0 w=0` |
| 20 | 20 | 604 | 556 | 523 | −33 | 1→0 | 3→0 | 4→0 | 1.087–2.111 | `e=0 w=0` |
| 21 | 23 | 688 | 668 | 656 | −12 | 1→0 | 0→0 | 3→0 | 1.474–2.400 | `e=0 w=0` |
| 22 | 29 | 884 | 842 | 813 | −29 | 2→0 | 6→0 | 6→0 | 1.200–3.222 | `e=0 w=0` |
| **Total** | **259** | **7,334** | **7,267** | **6,801** | **−466 (−6.4%)** | **31→0** | **52→0** | **52→0** | **0.917–3.571** | **all `e=0 w=0`** |

*`ODV After` (6,801 words) is **533 words (−7.3%)** crisper than `OLV` (7,334 words).*

---

## 3. Notable Before / After Samples

- **`DEU 12:2`** *(bloat & em-dash)*  
  - **Before:** You must completely destroy every single place where the nations you are driving out worshiped their gods—on the high mountains, on the hills, and under every lush green tree.  
  - **After:** Destroy every place where the nations you are driving out worshiped their gods, on the high mountains, on the hills, and under every green tree.

- **`DEU 12:18`** *(2 em-dashes, 44w sentence; preserves `them` per note & all 3 `Yahweh your God`)*  
  - **Before:** Instead, you must eat them in the presence of Yahweh your God at the place Yahweh your God will choose—you, your son and daughter, your male and female servant, and the Levites in your towns—and rejoice before Yahweh your God in everything you accomplish.  
  - **After:** Instead, eat them before Yahweh your God at the place Yahweh your God chooses. Gather your son, daughter, male and female servant, and the town Levites, and rejoice before Yahweh your God in all your work.

- **`DEU 13:5`** *(2 semicolons)*  
  - **Before:** You must follow Yahweh your God and revere him; keep his commands and obey his voice; serve him and hold fast to him.  
  - **After:** Follow Yahweh your God and revere him. Keep his commands and obey his voice. Serve him and hold fast to him.

- **`DEU 15:4`** *(mistranslated opener `Indeed,` for `אֶפֶס כִּי` + em-dash)*  
  - **Before:** Indeed, there will be no needy people among you, because Yahweh will richly bless you in the land that Yahweh your God is giving you as an inheritance to possess—  
  - **After:** However, there should be no needy people among you, because Yahweh will richly bless you in the land Yahweh your God is giving you to possess as an inheritance,

- **`DEU 17:16–17`** *(Law of the King — split, uncontracted, `vast` removed)*  
  - **Before (`17:16`):** However, the king must not accumulate large numbers of horses for himself, nor send the people back to Egypt in order to obtain more horses, because Yahweh has told you, “Never travel back along that road again.”  
  - **After (`17:16`):** However, the king must not accumulate many horses for himself, nor send the people back to Egypt to obtain more. Yahweh has told you, “Never go back along that road again.”  
  - **Before (`17:17`):** He must not marry many wives, or his heart will drift astray; nor may he hoard vast fortunes of silver and gold for himself.  
  - **After (`17:17`):** He must not marry many wives, or his heart will drift astray. Neither may he hoard great amounts of silver and gold for himself.

- **`DEU 18:15`** *(Prophet like Moses anchor — semicolon split, uncontracted)*  
  - **Before:** Yahweh your God will raise up for you a prophet like me from among your own fellow Israelites; you must listen to him.  
  - **After:** Yahweh your God will raise up for you a prophet like me from among your own fellow Israelites. You must listen to him.

- **`DEU 20:17`** *(2 em-dashes, `completely` → glossary `חֵרֶם` concept)*  
  - **Before:** Instead, you must completely destroy them—the Hittites, Amorites, Canaanites, Perizzites, Hivites, and Jebusites—just as Yahweh your God has commanded you,  
  - **After:** Instead, devote them to destruction: the Hittites, Amorites, Canaanites, Perizzites, Hivites, and Jebusites, just as Yahweh your God commanded you,

- **`DEU 21:23`** *(`GAL 3:13` anchor — aligns `ODV` with `exegetical_note`)*  
  - **Before:** you must not leave his body on the tree overnight. You must certainly bury him that same day, because anyone hung on a tree is under God’s curse. Do not defile the land that Yahweh your God is giving you as an inheritance.  
  - **After:** you must not leave his body on the tree overnight. You must be sure to bury him that same day, because anyone hung on a tree is cursed by God. Do not defile the land that Yahweh your God is giving you as an inheritance.

---

## 4. Verifier & Gate Results

| Gate | Result |
|---|---|
| `export_bible.audit_ot_chapter("DEU", ch, src, tr)` (ch. 12–22) | **PASS** (`errs=[]`, `warns=[]` on all 11 chapters) |
| Non-`dynamic` SHA-256 identical | **PASS** (`467702c8...781687`) |
| OT Ratio Band `[0.85, 4.20]` | **PASS** (actual `0.917–3.571`) |
| Semicolons (`;`) | **PASS** (`0`) |
| Em-dashes (`—`) | **PASS** (`0`) |
| Sentences `>= 32` words | **PASS** (`0`) |
| Straight ASCII quotes (`'` / `"`) | **PASS** (`0`) |
| Single brackets (`[...]`) | **PASS** (`0`) |
| Markdown italics (`*` / `_`) | **PASS** (`0`) |
| Unicode NFC clean | **PASS** (`0` issues) |
| Outer `“ ”` / nested `‘ ’` balance & nesting stack | **PASS** (`0` issues) |
| Poetry `\n` parity (`is_poetry: true` vs `literary`) | **PASS** (`0` mismatches; 0 poetic verses in DEU 12–22) |
| Divine Name Lock (`H3068`/`H3069` → `Yahweh`) | **PASS** (`0` misses) |
| No all-caps `LORD` | **PASS** (`0` occurrences) |
| Filler / stiff opener scan | **PASS** (`0` hits) |
| UTF-8 JSON formatting (`ensure_ascii=False, indent=2` + trailing `\n`) | **PASS** |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| `DEU 12:5` | `to establish his name as his dwelling place` | `לָשׂוּם אֶת־שְׁמוֹ שָׁם לְשִׁכְנוֹ` (`H7760`, `H7933`) | `to put his name there to dwell` / `as his habitation` | `שֶׁכֶן` (`H7933`) is a hapax nominal form echoing `שָׁכַן` (‘dwell’); could be linked to ‘his name’ or to the sanctuary’s dwelling place. |
| `DEU 15:2` | `every creditor must release what he lent his neighbor` | `שָׁמוֹט כָּל־בַּעַל מַשֵּׁה יָדוֹ` (`H8058`, `H4874`) | `every creditor must suspend collection on the loan` | Scholars debate whether `שְׁמִטָּה` (`H8059`) denotes permanent debt forgiveness or a seventh-year moratorium on repayment demands. |
| `DEU 16:7` | `You must cook it and eat it ... head back to your homes` | `וּבִשַּׁלְתָּ ... לְאֹהָלֶיךָ` (`H1310`, `H168`) | `boil it ... return to your tents` | `בָּשַׁל` normally means ‘boil’ (tension with `EXO 12:9` fire-roasting; harmonized in `2CH 35:13` and LXX); `לְאֹהָלֶיךָ` is idiom for ‘homes’ or pilgrim tents. |
| `DEU 16:10` | `by bringing a freewill offering from your own hand` | `מִסַּת נִדְבַת יָדְךָ` (`H4530`, `H5071`) | `according to the sufficiency of your freewill offering` | `מִסַּת` (`H4530`) is an OT hapax legomenon meaning ‘measure/sufficiency/tribute,’ emphasizing proportional voluntary giving. |
| `DEU 18:15` | `from among your own fellow Israelites` | `מִקִּרְבְּךָ מֵאַחֶיךָ` (`H7130`, `H251`) | `from your midst, from your brothers` | Literal `מֵאַחֶיךָ` (‘from your brothers’) is rendered ‘fellow Israelites’ in ODV for clarity while remaining uncontracted and faithful to the NT-quoted anchor. |
| `DEU 21:12` | `trim her nails` | `וְעָשְׂתָה אֶת־צִפָּרְנֶיהָ` (`H6213`, `H6856`) | `let her nails grow untended` | Idiomatic ‘do/attend to her nails’ is read either as trimming/purification (LXX, Targum Onqelos, Rashi) or leaving untended in mourning (*b. Yevamot* 48a). |
| `DEU 21:23` | `because anyone hung on a tree is cursed by God` | `כִּי־קִלְלַת אֱלֹהִים תָּלוּי` (`H7045`, `H430`, `H8518`) | `for a hanged corpse is an affront/insult to God` | Classic objective vs. subjective genitive crux; ODV follows the objective genitive confirmed by LXX, `11Q19` (Temple Scroll), and Paul’s citation in `GAL 3:13`. |
| `DEU 22:9` | `will be forfeited to the sanctuary` | `פֶּן־תִּקְדַּשׁ הַמְלֵאָה` (`H6942`, `H4395`) | `will become consecrated/set aside` / `be defiled` | `קָדַשׁ` here denotes tabu/forfeiture to sacred custody so the farmer cannot enjoy mixed produce. |

---

## Note-vs.-ODV Flags

- **`DEU 21:23` (resolved in this pass):** Prior to this edit, `ODV` read `under God’s curse` while `exegetical_note` stated `‘cursed by God,’ primary in OLV/ODV`. Updating `ODV` to `cursed by God` brings `ODV` into exact alignment with both `exegetical_note` and the `GAL 3:13` anchor. No edits were made to `exegetical_note`.
- All other `exegetical_note` references to `ODV` across `DEU 12–22` (`12:1`, `12:4`, `12:18`, `13:13`, `14:2`, `16:7`, `16:10`, `16:13`, `18:2`, `21:12`) remain fully aligned with `ODV` after polishing.
