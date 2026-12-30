# Pass 2A Audit Report — Ezekiel (`EZK`) Chapters 13–16

**Scope:** `translations/ot/EZK/ch_13.json` through `ch_16.json` (`117` verses; `0` poetic / `117` prose).  
**Governance:** `CHARTER.md` v2.0, `data/ot/EZK/brief_EZK.md`, `data/ot/glossary_major_prophets.json`.  
**Sources Verified Directly:**
- **MT/WLC + OSHB Morphology:** `sources/morphhb/wlc/Ezek.xml` and full 39-book WLC corpus (`sources/morphhb/wlc/*.xml`).
- **BDB Lexicon (`mod=`):** `sources/HebrewLexicon/BrownDriverBriggs.xml` via `LexicalIndex.xml`.
- **Septuagint (Swete 1930):** `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (book code `Eze`; normalized parity with `data/ot/EZK/ch_13..16.json` `lxx_text`: `0` diffs across all `117` verses).
- **NT Citations:** `sources/SR/SR.tsv`.
- **`auditor_model`:** Preserved as `""` on all four chapters (reserved for Pass 3).

---

## 1. Quantitative & Structural Verification Summary

| Metric | Expected | Verified | Status |
|---|---:|---:|---|
| Total verses (`ch 13–16`) | `117` (`23 + 23 + 8 + 63`) | `117` | PASS |
| Prose / Poetic flags | `117` prose / `0` poetic | `117` prose / `0` poetic | PASS |
| `H3068` (`יְהוָה`) | `21` | `21` | PASS |
| `H3069` (`יְהוִה` / `יְהֹוִה` in compound `אֲדֹנָי יְהוִה`) | `30` | `30` (incl. `4×` holam `יְהֹוִה` at `13:16; 14:21, 23; 16:36`) | PASS |
| `H136` (`אֲדֹנָי`, standalone) | `30` total (`0` standalone) | `30` total (`0` standalone) | PASS |
| `H3050` (`יָהּ`) | `0` | `0` | PASS |
| `H430` (`אֱלֹהִים`) | `1` (`14:11`) | `1` (`14:11`) | PASS |
| Tier Divine Name Lock (`OAV` / `OLV` / `ODV`) | `51` / `51` / `51` | `51` `YHWH` / `51` `Yahweh` / `51` `Yahweh` (all `30` compounds locked `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `6×` (`13:2, 17; 14:3, 13; 15:2; 16:2`) | `6×` (`son of man` in `OAV`/`OLV`, `mortal` in `ODV`) | PASS |
| `H1544` (`גִּלּוּל`) glossary lock | `detestable-idol` / `detestable idol` | `100%` compliant across `OAV`/`OLV`/`ODV` | PASS |
| Ketiv/Qere (`v/p`) | `14v / 20p` | `14v / 20p` (`14:4, 14, 20; 16:13[2], 18, 20, 22, 25, 31[2], 43[2], 47, 51[2], 53[3], 59`) | PASS |
| Masoretic `petuchah` / `setumah` / `paseq` | Match `Ezek.xml` | All `petuchah`/`setumah` claims verified exact; `n=1` & `n=v` anchor words fixed (`13:19`, `16:54`) | PASS (post-edit) |
| Swete `Eze` CSV quotes & variants | Exact match | `100%` verified (fixed `16:44` verse split & `14:22` skipped span) | PASS (post-edit) |
| NT Citations (`SR.tsv`) | Exact match | All `8` quoted/cited refs verified (`Acts 23:3; Matt 23:27; 2 Cor 6:16; John 15:6; Eph 5:26; Rev 17:16; Matt 11:24; Rom 3:19`) + `Rev 6:8; 2 Thess 2:11; Heb 13:20` | PASS |
| Cruces verified | `13:10; 13:18; 14:14, 20; 16:4–6, 10, 53` | All verified against WLC XML, BDB, and Swete CSV (`16:53` `H7628a` clarified) | PASS (post-edit) |
| Formatting gates | `0` ASCII quotes, balanced curly quotes, `0` `[...]` in `OLV`/`ODV`, `0` stray markdown | PASS across all `117` verses & all `4` fields | PASS |

---

## 2. Itemized Surgical Edits Applied (`7` Edits in `3` Files)

No edits were required in `ch_15.json` (`0` errors). All edits below were applied strictly to `exegetical_note` fields in `ch_13.json`, `ch_14.json`, and `ch_16.json`; primary tiers (`analytical`, `literary`, `dynamic`) required zero changes.

1. **`ch_13.json` — `13:19` (`exegetical_note`) — Wrong WLC `n="1"` anchor word**
   - **Finding:** In `Ezek.xml`, `<note n="1">` sits on the opening Piel verb **`וַתְּחַלֶּלְנָה`** (`וַ/תְּחַלֶּלְ֨נָה`, `חָלַל III`, `H2490c`), NOT on `וּבִפְתוֹתֵי` (`H6595b`).
   - **Edit:** Relocated the `WLC marks n=1` statement from `בִפְתוֹתֵי` to **`וַתְּחַלֶּלְנָה`**.

2. **`ch_14.json` — `14:22` (`exegetical_note`) — Incomplete homoioteleuton span**
   - **Finding:** Swete `Eze.14:22` ends at `καὶ ὄψεσθε τὰς ὁδοὺς αὐτῶν` and `Eze.14:23` opens with `καὶ τὰ ἐνθυμήματα αὐτῶν`. The skipped MT span ends with the full repeated pair `אֶת־דַּרְכָּם וְאֶת־עֲלִילוֹתָם`, not just `אֶת־דַּרְכָּם`.
   - **Edit:** Extended the skipped-span citation to **`וְנִחַמְתֶּם ... וְנִחֲמוּ אֶתְכֶם כִּי־תִרְאוּ אֶת־דַּרְכָּם וְאֶת־עֲלִילוֹתָם`**.

3. **`ch_16.json` — `16:15` (`exegetical_note`) — Swapped `H8457` (`תַּזְנוּת`) chapter counts**
   - **Finding:** WLC XML (counting Qere, matching `data/ot/EZK`) has **`20×` `H8457` total in OT/Ezekiel**: **`9×` in ch. 16** (`16:15, 20, 22, 25, 26, 29, 33, 34, 36`) and **`11×` in ch. 23** (`23:7, 8[2×], 11, 14, 17, 18, 19, 29, 35, 43`). The note had them swapped (`11× in ch. 16 and 9× in ch. 23`).
   - **Edit:** Corrected to **`(9× in ch. 16 and 11× in ch. 23, counting Qere; Swete LXX πορνείαν)`**.

4. **`ch_16.json` — `16:37` (`exegetical_note`) — Swapped BDB `עָרַב` I vs. II homonyms**
   - **Finding:** Direct inspection of `BrownDriverBriggs.xml` confirms `p.fb.aa` **`mod="I"`** = `ערב` (*mix, mingle*, nouns `עֵרֶב I/II`), `p.fc.aa` **`mod="II"`** = `עָרַב` (*take on pledge, give in pledge*), and `p.fd.aa` **`mod="III"`** = `עָרַב` (*be sweet, pleasant*). The note had `I` and `II` swapped.
   - **Edit:** Corrected to **`distinct from עָרַב I ‘mix’ [reflected in Swete LXX ἐπεμίγης ‘you mingled’] and עָרַב II ‘pledge’`**.

5. **`ch_16.json` — `16:44` (`exegetical_note`) — Swete LXX verse-boundary split**
   - **Finding:** In Swete CSV, `Eze.16:44` ends with `Καθὼς ἡ μήτηρ,` and `καὶ ἡ θυγάτηρ·` opens `Eze.16:45`.
   - **Edit:** Clarified as **`Swete LXX splits the proverb across the verse boundary: Καθὼς ἡ μήτηρ, [v. 44] / καὶ ἡ θυγάτηρ [v. 45]`**.

6. **`ch_16.json` — `16:53` (`exegetical_note`) — `H7628a` vs. `H7622` distinction**
   - **Finding:** In `Ezek.xml`, opening `שְׁבִיתְהֶן` and the triple K/Q `שבית`/`שְׁבוּת` are **`H7622`**, whereas closing **`שְׁבִיתַיִךְ`** is tagged **`H7628a`** (*your captives*, distinct plural noun).
   - **Edit:** Explicitly distinguished `שְׁבִיתְהֶן [H7622]` from closing **`שְׁבִיתַיִךְ`** (`H7628a` ‘your captives’).

7. **`ch_16.json` — `16:54` (`exegetical_note`) — Named WLC `n="v"` anchor word**
   - **Finding:** In `Ezek.xml`, `<note n="v">` is anchored specifically on **`וְנִכְלַמְתְּ`** (`וְ/נִכְלַ֕מְתְּ`).
   - **Edit:** Named **`וְנִכְלַמְתְּ`** explicitly as the anchor word for `n=v`.

---

## 3. Verified Non-Errors Worth Recording

- **All `25+` BDB Roman-numeral homonym checks** (`נָבָל I`, `שׁוּעָל I`, `פֶּרֶץ I`, `תָּפֵל I/II`, `צוּד I`, `חָלַל III`, `פָּרַח III`, `מְצוּדָה I/II`, `עָנָה I/IV`, `זוּר I/II`, `מַעַל I`, `חָרַר I`, `צָלַח I/II`, `מָלַח I/III`, `סוּךְ I`, `תַּחַשׁ I`, `שֵׁשׁ II/III`, `צָמִיד I/II`, `רָמָה I`, `זִמָּה I`, `נָדָן I/II`, `נְחֹשֶׁת I/II`, `מָשַׁל I/II/III`, `שׁוּט II`, `פָּרַר I`) matched `BrownDriverBriggs.xml` (`mod=`) **100%** (aside from `16:37` `עָרַב I/II` fixed above).
- **All OT/book word-frequency & hapax claims** verified against full WLC XML (`H5036=18/1`, `H7776=7/1`, `H1443=10/2`, `H1447=11/3`, `H4236=4/1`, `H4738=2/2`, `H5475=21/1`, `H3791=16/1`, `H2937=1`, `H2434=1`, `H2902=12/7`, `H8602b=5/5`, `H417=3/3`, `H2915=1`, `H3704=2/2`, `H679=3/2`, `H4555=2/2`, `H8168=3/1`, `H6524c=2/2`, `H4686a=4`, `H4686b=19`, `H3512a=3` + `H3512b=1`, `H3510=8/2`, `H1544=48/39`, `H4383=14/8`, `H5144a=5` [`H5144=10/1`], `H6601b=2` in EZK, `H8201=16/10`, `H6413=28/1`, `H2156=5/2`, `H3489=24/1`, `H402=18/10`, `H2787=11/4`, `H8441=9` in ch. 16, `H4351=3/3`, `H8270=2/1`, `H4935=1`, `H2853=2/2`, `H1604=1`, `H5480=9/1`, `H7553=12/8`, `H8476=14` [`6` Exod + `7` Num + `1` Ezek], `H4897=2/2`, `H7242=2/1`, `H5694=2/1`, `H2921=8/1`, `H7413=5/4`, `H6589=2/1`, `H2154=29/14`, `H7654=6/2`, `H3826=7/1`, `H7986=1`, `H7046=4/2`, `H5078=1`, `H5083=1`, `H5084=1`, `H7809=2/1`, `H2016=2/2`, `H5178b=1` / `H5178a=139`, `H6149=7/1`, `H1333=1`, `H1887=2/1`, `H1602=10/2`, `H6985=1`, `H7653=1`, `H6419=84/1`, `H3639=30/13`, `H6927=6/4`, `H7590=3/3`, `H6610=2/2`).
- **Archaic `2fs` `-tî` Ketiv/Qere list in `16:13`:** All `7` verses / `9` forms (`16:13, 18, 22, 31 bis, 43 bis, 47, 51`) confirmed exact.
- **`13:16` `H3069` holam + `הַנִבְּאִים` (`n=1`, lacks dagesh in nun)** and **`16:24` `גֶּב` (`n=1`)** and **`16:55` `תָּשֹׁבְןָ` (final nun in MT)** all confirmed exact in `Ezek.xml`.

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `EZK 13`: `errors=[]`, `warnings=[]` (`auditor_model=''`, `23` vv, `0` poetic)
  - `EZK 14`: `errors=[]`, `warnings=[]` (`auditor_model=''`, `23` vv, `0` poetic)
  - `EZK 15`: `errors=[]`, `warnings=[]` (`auditor_model=''`, `8` vv, `0` poetic)
  - `EZK 16`: `errors=[]`, `warnings=[]` (`auditor_model=''`, `63` vv, `0` poetic)
- **`verify_major_prophets.py EZK` (filtered to `ch 13..16`):** `0` errors and `0` warnings except the `4` expected `missing auditor_model` notices (`EZK 13`, `EZK 14`, `EZK 15`, `EZK 16`).
- **`verify_major_prophets.check_chapter_quotes`:** `[]` across `OAV`, `OLV`, `ODV`, and `NOTE` for all `4` chapters.
