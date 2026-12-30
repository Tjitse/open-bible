# OT Batch P13 — Numbers 1–9 (`ODV` Polish Audit Report)

- **Scope:** `json/ot/NUM/ch_01.json` through `ch_09.json` (`dynamic` field only)
- **Source Hebrew:** `data\ot\NUM\ch_01.json`–`ch_09.json`
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Verifier:** `export_bible.audit_ot_chapter("NUM", ch, src, tr)` (`pipeline`)
- **Total Verses:** 384 (all 9 chapters verified clean)

## Section 1: Before/After Non-`dynamic` SHA-256

All fields other than top-level `dynamic` on each verse object (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and metadata) were hashed canonically (`json.dumps(..., ensure_ascii=False, sort_keys=True)`) across `ch_01.json`–`ch_09.json` before and after editing.

| Check | SHA-256 |
| :--- | :--- |
| **Before** | `d7e4996a4e52801623cb41ee6d6152b5422f5a7463d68c162c81e019589a9750` |
| **After** | `d7e4996a4e52801623cb41ee6d6152b5422f5a7463d68c162c81e019589a9750` |
| **Match** | **100% IDENTICAL (`True`)** |

## Section 2: Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta vs Before | Delta vs OLV | `;` | `—` | `>=32w` | Ratio Band | `dQ` (open/close) | `sQ` (open/close) | Verifier |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **NUM 1** | 54 | 1,119 | 1,167 | 1,023 | -144 | -96 | 10 → 0 | 1 → 0 | 13 → 0 | 0.91–2.50 | 2/2 | 0/0 | `errs=[], warns=[]` |
| **NUM 2** | 34 | 677 | 692 | 611 | -81 | -66 | 0 → 0 | 0 → 0 | 2 → 0 | 1.29–2.33 | 1/1 | 0/0 | `errs=[], warns=[]` |
| **NUM 3** | 51 | 1,175 | 1,095 | 1,054 | -41 | -121 | 6 → 0 | 3 → 0 | 2 → 0 | 1.15–3.00 | 5/5 | 0/0 | `errs=[], warns=[]` |
| **NUM 4** | 49 | 1,299 | 1,218 | 1,143 | -75 | -156 | 2 → 0 | 8 → 0 | 6 → 0 | 1.06–2.86 | 3/3 | 0/0 | `errs=[], warns=[]` |
| **NUM 5** | 31 | 893 | 843 | 783 | -60 | -110 | 3 → 0 | 5 → 0 | 8 → 0 | 0.93–2.62 | 3/3 | 3/3 | `errs=[], warns=[]` |
| **NUM 6** | 27 | 715 | 686 | 659 | -27 | -56 | 3 → 0 | 5 → 0 | 5 → 0 | 1.26–2.33 | 3/3 | 1/1 | `errs=[], warns=[]` |
| **NUM 7** | 89 | 1,829 | 1,747 | 1,717 | -30 | -112 | 48 → 0 | 2 → 0 | 13 → 0 | 1.00–2.50 | 2/2 | 0/0 | `errs=[], warns=[]` |
| **NUM 8** | 26 | 661 | 679 | 599 | -80 | -62 | 2 → 0 | 3 → 0 | 4 → 0 | 1.20–2.44 | 3/3 | 1/1 | `errs=[], warns=[]` |
| **NUM 9** | 23 | 645 | 619 | 584 | -35 | -61 | 3 → 0 | 4 → 0 | 3 → 0 | 1.00–2.47 | 4/4 | 1/1 | `errs=[], warns=[]` |
| **Total** | **384** | **9,013** | **8,746** | **8,173** | **-573** | **-840** | **77 → 0** | **31 → 0** | **56 → 0** | **0.91–3.00** | **26/26** | **6/6** | **0 errs, 0 warns** |

*Notes:*
- Previously, three chapters (`NUM 1` +48, `NUM 2` +15, `NUM 8` +18) were slightly longer in `ODV` than `OLV`. Every chapter is now crisply tighter than `OLV` (-9.3% overall).
- Ratio band stays strictly within `[0.85, 4.20]` across all 384 verses (`0.91–3.00`).
- Zero contractions appear in `NUM 1–9`, appropriate to census lists, legal ordinances, divine speech, sanctuary instructions, and the Aaronic Blessing. (Even the formal petition in `NUM 9:7` remains dignified and uncontracted.)

## Section 3: Notable Before / After Samples

- **NUM 1:20** (census formula split & trimmed from 42w to two crisp sentences)
  - *Before:* From the descendants of Reuben, Israel’s oldest son, all the men twenty years old and older who were able to serve in the army were registered by name, one by one, according to the family records of their clans and ancestral families.
  - *After:* The descendants of Reuben, Israel’s firstborn, were listed by their family records, clans, and ancestral families. Every man twenty and older who could serve in the army was registered by name, one by one.
- **NUM 1:48** (stiff `For ` opener removed; kept above `0.85` ratio floor)
  - *Before:* For Yahweh had spoken to Moses and said:
  - *After:* Yahweh had spoken to Moses and said:
- **NUM 3:41** (em-dashes removed; 34w split into three dignified clauses)
  - *Before:* Take the Levites for me—I am Yahweh—in place of all the firstborn sons of Israel, and take the livestock of the Levites in place of all the firstborn among the livestock of the Israelites.”
  - *After:* Take the Levites for me in place of all Israel’s firstborn sons. I am Yahweh. Take the Levites’ livestock in place of all the Israelites’ firstborn livestock.”
- **NUM 4:14** (em-dashes removed; 43w split & tightened)
  - *Before:* Then they must place on it all the utensils used in serving at the altar—the firepans, the meat forks, the shovels, and the sprinkling basins, every utensil belonging to the altar—spread a covering of fine leather over it, and insert its carrying poles.
  - *After:* On it they must place all the altar utensils: the firepans, meat forks, shovels, and sprinkling basins. Then they must cover it with fine leather and insert its carrying poles.
- **NUM 5:14** (filler `actually` and em-dashes removed; 41w split cleanly)
  - *Before:* and a spirit of jealousy comes over her husband so that he suspects his wife when she actually has defiled herself—or even if a spirit of jealousy comes over him and he suspects his wife when she has not defiled herself—
  - *After:* Suppose a spirit of jealousy comes over her husband so he suspects his wife, though she has defiled herself. Or suppose jealousy comes over him when she has not defiled herself.
- **NUM 6:24–26** (Aaronic Blessing — exact `\n` parity, majestic, uncontracted, `; → .`)
  - *Before:* `“May Yahweh bless you\nand keep/protect you;` … `may Yahweh smile on you\nand show his grace to you;` … `may Yahweh look on you with favor\nand grant you his peace.”’`
  - *After:*
    - `6:24`: `“May Yahweh bless you\nand protect you.`
    - `6:25`: `May Yahweh smile on you\nand show his grace to you.`
    - `6:26`: `May Yahweh look on you with favor\nand grant you his peace.”’`
- **NUM 7:13–17** (12-day offering cycle: semicolons converted to crisp standalone list sentences; preserves MT variation `He presented` in `7:19` vs `His offering was` in `7:13, 25–79`)
  - *Before (`7:13`):* His offering was one silver platter weighing one hundred thirty shekels and one silver bowl weighing seventy shekels, measured by the sanctuary shekel, both filled with fine flour mixed with olive oil for a grain offering;
  - *After (`7:13`):* His offering was a silver platter of one hundred thirty shekels and a silver bowl of seventy shekels, by the sanctuary shekel. Both were full of fine flour mixed with oil for a grain offering.
- **NUM 8:16 & 8:19** (stiff `For `, filler `completely`, em-dashes removed; 53w split into 3 crisp sentences)
  - *Before (`8:16`):* For they have been completely dedicated to me from among the Israelites. I have taken them for myself in place of every firstborn son—the first to open the womb—among all the Israelites.
  - *After (`8:16`):* They are wholly given to me from among the Israelites. I have taken them in place of every firstborn son, the first to open the womb, among the Israelites.
  - *Before (`8:19`):* I have given the Levites as a gift to Aaron and his sons from among the Israelites, to perform the work of the tent of meeting on behalf of the Israelites and to make atonement for them, so that no deadly plague will break out among the Israelites if they approach the sanctuary.”
  - *After (`8:19`):* I have given the Levites as a gift to Aaron and his sons from among the Israelites. They will serve at the tent of meeting on Israel’s behalf and make atonement for them. Then no plague will strike the Israelites if they approach the sanctuary.”

## Section 4: Verifier & Gate Results

| Gate | Requirement | Result |
| :--- | :--- | :--- |
| Non-`dynamic` SHA-256 | Exact match before/after | **PASS** (`d7e4996a4e52801623cb41ee6d6152b5422f5a7463d68c162c81e019589a9750`) |
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on all 9 chapters | **PASS** (0 errs, 0 warns) |
| Divine Name Lock (`H3068`/`H3069`) | `Yahweh` present, 0 all-caps `LORD` | **PASS** (0 missing, 0 `LORD`) |
| OT Ratio Band | Strictly within `[0.85, 4.20]` | **PASS** (`0.91–3.00`) |
| Semicolons (`;`) | Target `0` | **PASS** (`77 → 0`) |
| Em-dashes (`—`) | Target `0` | **PASS** (`31 → 0`) |
| Sentences `>= 32w` | Target `0` | **PASS** (`56 → 0`) |
| Outer `“ ”` / Nested `‘ ’` Balance | 100% balanced per chapter | **PASS** (`dQ=26/26`, `sQ=6/6`, `qBad=0`) |
| Straight ASCII Quotes (`'`/`"`) | `0` | **PASS** (`0`) |
| Single Brackets (`[...]`) | `0` | **PASS** (`0`) |
| Markdown Italics (`*`/`_`) | `0` | **PASS** (`0`) |
| Unicode NFC & Trailing `\n` | 100% clean, UTF-8 `indent=2` + `\n` | **PASS** (`nfcBad=0`, `nlBad=0`) |
| Poetry `\n` Parity | Exact match on `is_poetry: true` (`6:24–26`) | **PASS** (`pMM=0`) |
| Filler Intensifiers / Stiff Openers | Removed | **PASS** (0 filler intensifiers, 0 stiff openers; `For ` in `7:17–83` is the preposition *for*) |

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| `NUM 1:4` | head of his ancestral family | רֹאשׁ לְבֵית אֲבֹתָיו | head of his father’s house | Keeps explicit patriarchal idiom while reading smoothly in modern English. |
| `NUM 3:9` / `8:16` | wholly given over / wholly given | נְתוּנִם נְתוּנִם | dedicated as a gift | Preserves the Hebrew doubling/intensification (echoing *netinim*). |
| `NUM 5:21` | make your womb waste away and your abdomen swell | בְּתֵת יְהוָה אֶת־יְרֵכֵךְ נֹפֶלֶת וְאֶת־בִּטְנֵךְ צָבָה | make your thigh waste away and your belly swell | `יָרֵךְ` (“thigh”) is a well-known Hebrew euphemism for reproductive organs; ODV renders the sense plainly. |
| `NUM 6:25` | May Yahweh smile on you | יָאֵר יְהוָה פָּנָיו אֵלֶיךָ | May Yahweh make his face shine on you | `smile on you` conveys the royal-favor idiom vividly, while the literal light metaphor (`OLV`: *make his face shine toward you*) remains prominent in liturgy and the note. |
| `NUM 6:26` | grant you his peace | וְיָשֵׂם לְךָ שָׁלוֹם | establish peace and well-being for you | *shalom* encompasses wholeness and flourishing beyond absence of conflict; `peace` preserves the poetic conciseness of the 7-word climactic colon. |
| `NUM 7:13` (cycle) | fine flour mixed with oil | סֹלֶת בְּלוּלָה בַשֶּׁמֶן | choice flour mixed with olive oil | Honors glossary lock `fine flour` (`H5560`) and concise repetition across the 12-day cycle. |
| `NUM 9:3` | at twilight | בֵּין הָעֲרְבַּיִם | between the two evenings / at dusk | Locked with `Exod 12:6` and explicitly referenced in the `NUM 9:3` exegetical note. |

## Note-vs.-ODV Flags

None. All 14 `exegetical_note` entries that explicitly cite `ODV` wording (`NUM 1:52`, `3:7`, `3:36`, `4:5`, `4:6`, `4:34`, `6:11`, `6:12`, `6:20`, `7:16`, `7:17`, `8:8`, `8:11`, `9:3`) remain 100% aligned with the polished `ODV` text.
