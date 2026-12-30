# OT Batch H16 ODV Polish Audit — 1 Chronicles 1–9

**Scope:** `dynamic` (`ODV`) field ONLY across `json/ot/1CH/ch_01.json` through `ch_09.json` (9 chapters, 407 verses; 138 verses edited).  
**Division Glossary:** `reader\data\HISTORICAL_glossary.json`  
**Source Hebrew:** `data\ot\1CH\ch_01.json`–`ch_09.json`

---

## Section 1: Before / After Non-`dynamic` SHA-256

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter/verse metadata) were hashed before and after editing. Every chapter matches **100% identically**.

| Chapter | Before Non-`dynamic` SHA-256 | After Non-`dynamic` SHA-256 | Match |
| --- | --- | --- | :---: |
| `ch_01.json` | `cdd5ffa12307d2d6cfd50b3cec6853dc1f6fcbb25d80324c671ce4eacd1dd585` | `cdd5ffa12307d2d6cfd50b3cec6853dc1f6fcbb25d80324c671ce4eacd1dd585` | PASS |
| `ch_02.json` | `676bfc24bc042c156dd3aaa41ad6933c8fb36fef6b05f8de00cdb951fa351baa` | `676bfc24bc042c156dd3aaa41ad6933c8fb36fef6b05f8de00cdb951fa351baa` | PASS |
| `ch_03.json` | `f8e2c5f3020de7a9351187cfee8f536c63cbc7d95416bfa33fbb775bca82e0a3` | `f8e2c5f3020de7a9351187cfee8f536c63cbc7d95416bfa33fbb775bca82e0a3` | PASS |
| `ch_04.json` | `abe54f2bf83fc7cb80d8fcef4cb6f0ee096152b2f2e22102f58583376c06417c` | `abe54f2bf83fc7cb80d8fcef4cb6f0ee096152b2f2e22102f58583376c06417c` | PASS |
| `ch_05.json` | `141ae2354960212f319ca73081678990dfe6a833c006ee064abd73f277f9f4bc` | `141ae2354960212f319ca73081678990dfe6a833c006ee064abd73f277f9f4bc` | PASS |
| `ch_06.json` | `c4cf6eff045d3b45c44fd8ddba1a09f6092a12254ac7ed1566556e4f63b2dac3` | `c4cf6eff045d3b45c44fd8ddba1a09f6092a12254ac7ed1566556e4f63b2dac3` | PASS |
| `ch_07.json` | `9fd23d4da9cb1160bf8713b39760ad4fa769fde3140ef651aab6f43b9e707135` | `9fd23d4da9cb1160bf8713b39760ad4fa769fde3140ef651aab6f43b9e707135` | PASS |
| `ch_08.json` | `b6e214857dc10fe951a156fdf098aeb178f87b5472cd28931dfc3dfa930f233a` | `b6e214857dc10fe951a156fdf098aeb178f87b5472cd28931dfc3dfa930f233a` | PASS |
| `ch_09.json` | `68c631b462abd274cee0352e10d3d2a7ff4f92df1204bf5a9e105435c9700dda` | `68c631b462abd274cee0352e10d3d2a7ff4f92df1204bf5a9e105435c9700dda` | PASS |
| **Combined** | `f7d93d506c2b0dbb4b66f87b6eb3c461c892dda71b31e33b1945a9756e544c44` | `f7d93d506c2b0dbb4b66f87b6eb3c461c892dda71b31e33b1945a9756e544c44` | **PASS** |

---

## Section 2: Per-Chapter Quantitative Metrics

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta | `;` (B→A) | `—` (B→A) | `≥32w` (B→A) | Ratio Min–Max | Audit E/W |
| --- | ---: | ---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: |
| `1CH 1` | 54 | 622 | 620 | 568 | -52 | 0 → 0 | 2 → 0 | 0 → 0 | `0.88–2.00` | `0 / 0` |
| `1CH 2` | 55 | 781 | 818 | 707 | -111 | 1 → 0 | 2 → 0 | 0 → 0 | `0.88–2.38` | `0 / 0` |
| `1CH 3` | 24 | 320 | 322 | 292 | -30 | 9 → 0 | 6 → 0 | 1 → 0 | `1.00–2.33` | `0 / 0` |
| `1CH 4` | 43 | 775 | 823 | 733 | -90 | 1 → 0 | 2 → 0 | 0 → 0 | `0.86–2.44` | `0 / 0` |
| `1CH 5` | 41 | 756 | 807 | 678 | -129 | 0 → 0 | 6 → 0 | 0 → 0 | `0.88–2.56` | `0 / 0` |
| `1CH 6` | 66 | 1,051 | 979 | 933 | -46 | 5 → 0 | 1 → 0 | 0 → 0 | `0.88–2.42` | `0 / 0` |
| `1CH 7` | 40 | 714 | 665 | 638 | -27 | 0 → 0 | 2 → 0 | 1 → 0 | `0.88–2.14` | `0 / 0` |
| `1CH 8` | 40 | 438 | 488 | 448 | -40 | 0 → 0 | 6 → 0 | 0 → 0 | `0.88–2.33` | `0 / 0` |
| `1CH 9` | 44 | 853 | 876 | 792 | -84 | 7 → 0 | 3 → 0 | 1 → 0 | `0.88–2.60` | `0 / 0` |
| **TOTAL** | **407** | **6,310** | **6,398** | **5,789** | **-609 (-9.5%)** | **23 → 0** | **30 → 0** | **3 → 0** | **`0.86–2.60`** | **`0 / 0`** |

- **ODV vs. OLV:** ODV is **521 words tighter than OLV** (-8.3%), reversing the pre-polish surplus (+88 words) primarily by streamlining repetitive genealogy formulas (`X was the father of Y` → `X fathered Y`) while protecting the `0.85` ratio floor on short list verses (e.g., `1:20` held at `9w/10t = 0.90`, `4:6` at `12w/14t = 0.86`, `8:36` and `9:42` at `14w/16t = 0.88`).
- **Formatting:** Written with UTF-8, `json.dump(..., ensure_ascii=False, indent=2)` + trailing `\n`.

---

## Section 3: Notable Before / After Samples

- **`1CH 1:46` (Edomite kings — em-dashes removed, tighter clause):**
  - *Before:* When Husham died, Hadad son of Bedad—the one who defeated Midian in the territory of Moab—succeeded him as king. His capital city was Avith.
  - *After:* When Husham died, Hadad son of Bedad, who defeated Midian in Moab’s territory, succeeded him as king. His capital was Avith.

- **`1CH 3:1` (David’s sons in Hebron — semicolons cleared, 32w sentence trimmed):**
  - *Before:* These were the sons born to David while he was in Hebron: his firstborn was Amnon, whose mother was Ahinoam from Jezreel; his second was Daniel, whose mother was Abigail from Carmel;
  - *After:* These sons were born to David in Hebron: Amnon, his firstborn, by Ahinoam of Jezreel, and Daniel, his second, by Abigail of Carmel.

- **`1CH 4:9` (Filler `deeply` trimmed, cleaner quote lead-in):**
  - *Before:* Jabez was more deeply respected than any of his brothers. His mother had named him Jabez because, as she said, “I gave birth to him in pain.”
  - *After:* Jabez was more honored than his brothers. His mother had named him Jabez, saying, “I gave birth to him in pain.”

- **`1CH 4:10` (Prayer of Jabez — dignified, clear, uncontracted, infinitive absolute preserved):**
  - *Before:* Jabez prayed to the God of Israel, “If only you would richly bless me and expand my lands! Let your hand stay with me, and guard me from harm so that pain does not overtake me.” And God brought about what he asked.
  - *After:* Jabez prayed to the God of Israel, “If only you would truly bless me and expand my territory! Keep your hand with me, and guard me from harm so that pain does not overtake me.” God granted what he asked.

- **`1CH 4:41` (Filler `completely` removed, `H2763` glossary alignment `devoted them to destruction`):**
  - *Before:* During the reign of King Hezekiah of Judah, these men who were registered by name came and destroyed the tents of the inhabitants along with the Meunites living there. They completely wiped them out, so that none remain to this day, and they settled in their place because the land had good pasture for their flocks.
  - *After:* During the reign of King Hezekiah of Judah, these registered men came and attacked the tents of the inhabitants and the Meunites living there. They devoted them to destruction, so none remain to this day, and settled there because the land had good pasture for their flocks.

- **`1CH 5:26` (Stiff opener `Therefore` smoothed, em-dashes replaced, `Tiglath-pileser` note preserved):**
  - *Before:* Therefore the God of Israel stirred up the spirit of Pul king of Assyria—that is, King Tiglath-pileser of Assyria—and he deported the Reubenites, the Gadites, and the eastern half-tribe of Manasseh. He carried them away to Halah, Habor, Hara, and the river Gozan, where they remain to this day.
  - *After:* So the God of Israel stirred up the spirit of Pul, king of Assyria (that is, King Tiglath-pileser of Assyria). He deported the Reubenites, Gadites, and eastern half-tribe of Manasseh to Halah, Habor, Hara, and the river Gozan, where they remain to this day.

- **`1CH 9:19` (Em-dashes removed, 46w sentence split, `Yahweh` lock preserved):**
  - *Before:* Shallum—son of Kore, son of Ebiasaph, son of Korah—along with his relatives from the Korahite clan, was in charge of the service as guardians of the thresholds of the tent, just as their ancestors had been responsible for guarding the entrance to the camp of Yahweh.
  - *After:* Shallum (son of Kore, son of Ebiasaph, son of Korah) and his Korahite relatives oversaw the service. They guarded the tent’s thresholds, just as their ancestors guarded the entrance to the camp of Yahweh.

---

## Section 4: Verifier & Gate Results

- **`export_bible.audit_ot_chapter("1CH", ch, src, tr)`:** `errs=[]`, `warns=[]` on all 9 chapters (`ch_01`–`ch_09`).
- **`verify_historical.py 1CH` (whole book, 29 ch / 943 v):** `Status: PERFECT (0 errors, 0 warnings)`
  - `auditor_model`: `29/29`
  - Divine Name tokens (book total): `H3068=175, H3069=0 | OAV YHWH=175, OLV Yahweh=175, ODV Yahweh=175`
  - Divine Name per verse in Batch H16 (`1CH 1–9`): **7/7 exact 1:1 match** (`2:3`, `5:41`, `6:16`, `6:17`, `9:19`, `9:20`, `9:23`).
  - Poetry (book total): `30/30` (`1CH 1–9` contains **0** `is_poetry: true` verses; book poetry is `12:19` and `16:8–36`).
  - K/Q noted (book total): `40/40 (41 pairs)`.
- **Punctuation & Hygiene Gates (Batch H16):**
  - `;` = `0` (down from 23)
  - `—` = `0` (down from 30)
  - Sentences `≥32w` = `0` (down from 3)
  - Stiff openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`) = `0`
  - Archaic `\bshall\b` = `0`
  - All-caps `LORD` = `0`
  - Straight ASCII quotes (`"` / `'`) = `0`
  - Single brackets `[...]` = `0`
  - Markdown italics (`*` / `_`) = `0`
  - Unicode NFC clean = `100%` (0 non-NFC verses)
  - Curly quote balance (outer `“ ”`, nested `‘ ’`): balanced in all 9 chapters (`ch_04`: 2/2 double quotes for `4:9` and `4:10`; 0 unclosed; all `’` occurrences across all 9 chapters are possessive apostrophes).
  - Contractions: **0** across the entire batch (0 in narrative prose, genealogies, lists, and the Prayer of Jabez `4:10`).
  - Ratio range: **`0.86–2.60`** (strictly within `[0.85, 4.20]`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| --- | --- | --- | --- | --- |
| `1CH 1:46` | Moab’s territory | בִּשְׂדֵה מוֹאָב (`H7704` + `H4124`) | the open country / plains of Moab | `שָׂדֶה` means ‘field, open country’; `territory` fits the military skirmish context cleanly. |
| `1CH 2:42` | founder of Ziph | אֲבִי־זִיף (`H1` + `H2128`) | father of Ziph / clan head of Ziph | Consistent across `2:42–55` and `4:4–18` per `exegetical_note` (`ODV` clarifies town-founder sense). |
| `1CH 4:10` | truly bless me | בָּרֵךְ תְּבָרֲכֵנִי (`H1288` ×2) | surely bless me / bless me abundantly | Infinitive absolute intensifies the optative plea; `truly bless` is dignified and unpadded. |
| `1CH 4:10` | so that pain does not overtake me | לְבִלְתִּי עָצְבִּי (`H1115` + `H6087`) | so that it causes me no pain | Preserves the direct paronomasia between Jabez (`יַעְבֵּץ`) and pain (`עֹצֶב` / `עצב`). |
| `1CH 4:41` | devoted them to destruction | וַיַּחֲרִימוּם (`H2763`) | utterly destroyed them / put them under the ban | Matches `HISTORICAL_glossary.json` (`H2763`: `devote to destruction`) while eliminating filler `completely`. |
| `1CH 5:2` | royal leader | נָגִיד (`H5057`) | ruler / prince | Glossary lists `ruler / leader`; `royal leader` clarifies the Davidic monarchy foreshadowing. |
| `1CH 5:26` | Pul, king of Assyria (that is, King Tiglath-pileser of Assyria) | פּוּל מֶלֶךְ־אַשּׁוּר ... תִּלְּגַת פִּלְנֶסֶר (`H6322`, `H8407`) | Pul … and Tiglath-pileser | Epexegetical reading mirrors the singular deportation verb and is documented in the verse’s `exegetical_note`. |
| `1CH 9:1` | unfaithfulness | בְּמַעֲלָם (`H4604`) | treachery / covenant breach | Signature Chronicles noun `מַעַל` denoting cultic-covenantal disloyalty. |

---

## Note-vs.-ODV Flags

None. All 16 `exegetical_note` entries referencing `ODV` wording (`1:14`, `1:41`, `2:3`, `2:8`, `2:18`, `2:31`, `2:42`, `2:53`, `4:17`, `5:6`, `5:26`, `6:39`, `9:19`, `9:20`, `9:23`, `9:40`) remain aligned with the polished `ODV` text.
