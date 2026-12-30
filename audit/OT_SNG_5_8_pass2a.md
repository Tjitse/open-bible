# Pass 2A Fidelity Audit Report — Song of Solomon (`SNG`) Chapters 5–8

> **Scope:** `SNG 5–8` (`4` chapters, `56` verses, `613` WLC/OSHB tokens)  
> **Governance:** `CHARTER.md` v2.0, `data\ot\SNG\brief_SNG.md`, `data\ot\glossary_wisdom.json`  
> **Primary Witnesses Checked:** `sources\morphhb\wlc\Song.xml` (+ all 39 WLC XML files for OT-wide frequency counts), `sources\HebrewLexicon\BrownDriverBriggs.xml` & `HebrewStrong.xml` & `LexicalIndex.xml`, `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Sol.5:1–8:14`), `data\ot\SNG\ch_05..08.json`, `translations\ot\SNG\ch_05..08.json`  
> **`auditor_model` Status:** Left strictly `""` on all 4 chapters (Pass 3 stamps `auditor_model`).

---

## 1. Executive Summary

Across all **56 poetic verses** (`613` WLC/OSHB tokens) of Song of Solomon 5–8, the translation exhibits exceptionally high fidelity to the Masoretic Text, accurate speaker-gender morphology tracking, exact Swete LXX (`Sol`) versification shift handling across chapters 5–7, strict adherence to Qumran extant bounds (`4Q107` at `5:1`; `4Q106` at `6:11–7:7`; `0` Qumran for `5:2–6:10` and `7:8–8:14`), and full compliance with every divine-name, `Sheol`, poetry, and typography lock.

**6 genuine, source-verified surgical edits** (across 5 verses in `ch_05.json`, `ch_07.json`, and `ch_08.json`) were applied directly to fix BDB Roman-numeral homonym mismatches, eliminate an unattested lexical addition (`conceived and`) in `8:5 ODV`, tighten `OLV` 1-to-1 formal equivalence for `דּוֹדִים` at `5:1`, and clarify OSHB-vs-BDB homograph/root tagging for `סוּג` (`7:3`) and `דּוּדַי` (`7:14`).

| Gate | Result |
|---|---|
| `H3068` / `H3069` Tetragrammaton | **`0` / `0`** (`0` `YHWH` / `Yahweh` / `LORD` / `God`) |
| `H3050` `יָהּ` (`8:6` `שַׁלְהֶבֶתְיָה`) | **`1` / `1` LOCKED** (`OAV`: *a flame of Yah*; `OLV`: *the very flame of Yah*; `ODV`: *a blazing flame of Yah*) |
| `H7585` `שְׁאוֹל` (`8:6` `כִשְׁאוֹל`) | **`1` / `1` LOCKED** (`Sheol` in all 3 tiers; `0` `hell`/`grave`) |
| Masoretic *Ketiv/Qere* (`ch 5–8`) | **`0` / `0`** confirmed against `Song.xml` (including `7:10`!) |
| Anomalous Leningrad pointings (`5:2, 11, 16; 6:3; 8:1, 12, 13`) | **`7` / `7` verified** against `Song.xml` |
| Swete LXX (`Sol`) shifts & Greek quotes | **`100%` verified verbatim** against `01-Swete_word_with_punctuations.csv` (`0` bare OXIA, `0` stray `.;`/`·.`) |
| OT frequency / hapax / homonym claims | **All checked** against 39 WLC XMLs & `BrownDriverBriggs.xml` (`4` surgical fixes applied) |
| DSS extant bounds | **`100%` compliant** (`4Q107` only at `5:1`; `4Q106` only at `6:11–7:7`; `0` in `5:2–6:10`, `7:8–8:14`) |
| Poetic lineation & `\n` parity | **`56` / `56` poetic** (`>= 2` lines, exact `OAV`/`OLV`/`ODV` parity) |
| Typography & word ratios | **`0` errors** (`0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` stray `*`/`_`/`->`, `0` meta-language, ratios inside `[0.85, 4.20]`) |
| `export_bible.audit_ot_chapter` (`ch 5–8`) | **`([], [])` on all 4 chapters** |
| `verify_wisdom.verify_range("SNG", range(5, 9))` | **`0` warnings, `0` non-auditor issues** (only the 4 expected `missing auditor_model` notices; `h3050=1, sheol_ok=1, poetry=56`) |

---

## 2. Itemized Surgical Edits Applied

| # | Ref | Field | Issue (Source-Verified) | Before | After |
|---:|---|---|---|---|---|
| 1 | `SNG 5:1` | `literary` | Single Hebrew word `דּוֹדִים` (`H1730`, `Ncmpa`) was double-rendered in `OLV` as both *with love* and *O lovers*. `OAV` signals both options; `ODV` conveys *intoxicated with love*. | `Eat, O friends; drink and be drunk with love, O lovers!` | `Eat, O friends; drink and be drunk, O lovers!` |
| 2 | `SNG 7:3` | `exegetical_note` | `סוּג` (`H5473`) is an OSHB Strong’s hapax (`1×`) and occurs in Qal only here, but `BrownDriverBriggs.xml` (`o.an.aa`, `mod="II"`) groups Pilpel `תְּשַׂגְשֵׂגִי` (`Isa 17:11`, OSHB `H7735`) under the same root `סוּג II`. | `framed by Qal passive hapax participle סוּגָה (סוּג H5473, ‘hedged about, encircled’; Swete πεφραγμένη)` | `framed by Qal passive participle סוּגָה (סוּג II H5473, ‘hedged about, encircled’; hapax in OSHB and Qal only here, though BDB groups Pilpel תְּשַׂגְשֵׂגִי in Isa 17:11 [OSHB H7735] under the same root; Swete πεφραγμένη)` |
| 3 | `SNG 7:14` | `exegetical_note` | WLC/OSHB tags `H1736` **`7×`** (`5×` `Gen 30:14–16`, `1×` `Song 7:14`, and **`1×` `Jer 24:1`** `דּוּדָאֵי תְאֵנִים` *baskets of figs*). Clarified that `Jer 24:1` is the homographic plural *baskets*, assigned by BDB to `דּוּד` (`H1731`). | `Rare botanical noun הַדּוּדָאִים (‘the mandrakes,’ דּוּדַי H1736, occurring elsewhere in the Old Testament only in Gen 30:14–16 as aromatic ‘love-apples’ prized for romance and fertility)` | `Rare botanical noun הַדּוּדָאִים (‘the mandrakes,’ דּוּדַי H1736, occurring elsewhere in the Old Testament as ‘mandrakes’ only in Gen 30:14–16 [5×], as aromatic ‘love-apples’ prized for romance and fertility; distinct from the homographic plural דּוּדָאֵי ‘baskets’ in Jer 24:1, tagged H1736 in OSHB but assigned to דּוּד H1731 by BDB)` |
| 4 | `SNG 8:5` | `dynamic` | Hebrew `חִבְּלַתְךָ` means *travailed / was in labor with you* (Piel `חָבַל`). `ODV` added unattested *conceived and*. | `there where your mother conceived and travailed with you,` | `there where your mother travailed in labor with you,` |
| 5 | `SNG 8:5` | `exegetical_note` | **BDB Roman-numeral error:** `BrownDriverBriggs.xml` classifies *bind / pledge / Pi. travail* as **`חָבַל I`** (`h.af.aa`, `mod="I"`), whereas `חָבַל II` (`h.ag.aa`, `mod="II"`) means *act corruptly / ruin*. | `invoking his birth-place with Piel חָבַל II (H2254, ‘be in labor, travail,’ cf. Ps 7:15; Swete ὠδίνησέν σε).` | `invoking his birth-place with Piel חָבַל I (H2254, ‘be in labor, travail,’ cf. Ps 7:15; Swete ὠδίνησέν σε).` |
| 6 | `SNG 8:9` | `exegetical_note` | **BDB Roman-numeral errors:** `BrownDriverBriggs.xml` lists `צוּר I` (`r.bj.aa`), **`צוּר II`** (`r.bk.aa`, `mod="II"`, *confine, bind, besiege*, `6696a`), `צוּר III` (`r.bl.aa`, `mod="III"`, *show hostility*, `6696b`), and **`צוּר IV`** (`r.bm.aa`, `mod="IV"`, *fashion, delineate*, `6696c`). | `they will barricade her (נָצוּר from צוּר I H6696, ‘enclose, confine, besiege’; note Swete διαγράψωμεν reads homograph צוּר II ‘engrave/panel’)` | `they will barricade her (נָצוּר from צוּר II H6696, ‘enclose, confine, besiege’; note Swete διαγράψωμεν reads homograph צוּר IV ‘fashion, delineate’)` |

---

## 3. Detailed Verification Logs

### 3.1 Speaker-Gender Morphology, Negation & Special Syntax
- **`5:1`:** `2mp` imperatives (`אִכְלוּ`, `שְׁתוּ`, `וְשִׁכְרוּ`) accurately marked in `OAV`.
- **`5:2–3`:** `1cs` fem. adj. `יְשֵׁנָה` (`5:2`), `2fs` impv `פִּתְחִי`, `3mp` suffix `אֲטַנְּפֵם` on fem. dual `רַגְלַי` (`5:3`) all accurately reflected and annotated.
- **`5:8` & `8:4`:** Late Hebrew `2mp` gender neutralization addressing Daughters of Jerusalem (`אֶתְכֶם`, `תִּמְצְאוּ`, `תַּגִּידוּ`; `תָּעִירוּ`, `תְּעֹרְרוּ`). At `8:4`, `מַה ... וּמַה` emphatic prohibitive polarity preserved literally in `OAV` (*why [would you] rouse...*) and idiomatically negated in `OLV`/`ODV` (*do not disturb...*).
- **`6:5–6, 8–9`:** Late Hebrew `3mp` pronouns/verbs with fem. referents (`שֶׁהֵם`, `שֶׁכֻּלָּם`, `בָּהֶם`, `הֵמָּה`, `וַיְאַשְּׁרוּהָ`, `וַיְהַלְלוּהָ`) verified against `Song.xml`.
- **`7:1`:** MT `7:1–14` = EV `6:13–7:13` explicitly flagged; `4×` `2fs` `שׁוּבִי` + `בָּךְ` and `2mp` `תֶּחֱזוּ` accurately reflected.
- **`7:13–14`:** Both **FALSE `Sp2fs` pausal `2ms` `לָךְ`** occurrences rendered `[m.s.]` in `OAV`, addressing `דוֹדִי`, and explicitly explained in `exegetical_note`.
- **`8:1–2`:** Unambiguous `2ms` suffixes (`יִתֶּנְךָ`, `אֶמְצָאֲךָ`, `אֶשָׁקְךָ`, `אֶנְהָגֲךָ`, `אֲבִיאֲךָ`, `אַשְׁקְךָ`); `תְּלַמְּדֵנִי` ambiguity (`3fs` vs. `2ms`) noted cleanly.
- **`8:5b`:** Fourfold unambiguous `2ms` suffixes (`עוֹרַרְתִּיךָ`, `חִבְּלַתְךָ`, `אִמֶּךָ`, `יְלָדַתְךָ`) preserved strictly per MT (Syriac Peshitta `2fs` noted only in apparatus).
- **`8:6`:** `שִׂימֵנִי` (`2ms`), `לִבֶּךָ`, `זְרוֹעֶךָ`, `כִשְׁאוֹל` (`H7585`), `שַׁלְהֶבֶתְ יָה` (`H7957` + `H3050`, split in WLC with `note type="exegesis"`).
- **`8:10`:** `כְּמוֹצְאֵת שָׁלוֹם` (`H4672`, WLC `HR/Vhrfsa` Hiphil participle) accurately rendered *one-who-brings* with Aramaizing Qal (*finds*) noted.
- **`8:13–14`:** `8:13` `2fs` (`הַיוֹשֶׁבֶת`, `לְקוֹלֵךְ`, `הַשְׁמִיעִינִי`); `8:14` `2ms` (`בְּרַח`, `וּדְמֵה־לְךָ`).

### 3.2 Ketiv/Qere & Anomalous Pointing Verification (`Song.xml`)
- **K/Q pairs (`ch 5–8`):** **`0`** (`rdg` / `variant` = `0`). Note at **`7:10`** explicitly confirms no Masoretic K/Q.
- **Exegetical notes in `Song.xml`:** `6:12` (*WLC has this word divided as `עַמִּי`.*) and `8:6` (*A single word in the text has been divided for exegesis.*) — both accurately documented.
- **Anomalous pointings verified:**
  - `5:2`: `קְוֻּצּוֹתַי` — double vowel pointing (`וּ` + `ֻ`), WLC `n="U"`.
  - `5:11`: `קְוּצּוֹתָיו` — anomalous shureq (`וּ`), WLC `n="U"`.
  - `5:16`: `מַחֲּמַדִּים` — dagesh in guttural `ḥet`, WLC `n="Q,n,p"`.
  - `6:3`: `בַּשׁוֹשַׁנִּים` — missing dagesh in `shin` after article, WLC `n="Q,n,p"`.
  - `8:1`: `אֶשָׁקְךָ` — missing dagesh in `shin`, WLC `n="Q,n,p"`.
  - `8:12`: `כָּרְמִי` — qamets ḥatuf under `kaf`, WLC `n="Q,n,v"`.
  - `8:13`: `הַיוֹשֶׁבֶת` — missing dagesh in `yod`, WLC `n="Q,n,p"`.

### 3.3 Swete LXX (`Sol`) Shift & Greek Quote Verification
Verified against `00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv`:
- `Sol.5:1` prepends `MT 4:16b` before `MT 5:1` — accurately documented in `5:1`.
- `Sol.5:17 = MT 6:1` — accurately documented in `5:16` and `6:1`.
- `Sol.6:1–11 = MT 6:2–12` — every quote checked verbatim (`6:2` rightly contrasts Swete `Ἀδελφός μου` with usual `ἀδελφιδός μου`).
- `Sol.6:12 = MT 7:1a` and `Sol.7:1 = MT 7:1b + 7:2` — accurately documented in `6:12`, `7:1`, and `7:2`.
- `Sol.7:2–13 = MT 7:3–14` (`MT 7:14` has `has_lxx_text: false` in source JSON) — accurately documented across `7:3–14`.
- `Sol.8:1–14 = MT 8:1–14` — 1:1 parity resumed and verified.
- **Unicode / punctuation scan:** **`0` bare OXIA codepoints** (`0x1F71..0x1F7D`) and **`0` stray `.;`/`·.` sequences**. All Greek quotes match Swete consonants, accents, and breathings (standard citation-form acute at `5:10` `λευκός` and `5:16` `γλυκασμοί` where Swete uses context grave before `καὶ`).

### 3.4 Programmatic WLC/OT Frequency & BDB Homonym Verification
Every frequency/hapax claim in `ch_05..08.json` checked across all 39 WLC XML files (`sources/morphhb/wlc/`):
- **Confirmed exact:** `H717` (`2×`: `Ps 80:13; Song 5:1`), `H1313` (`1×`), `H8535` (`14×`; `1cs` suffix only `5:2; 6:9`), `H6977` (`2×`: `5:2, 11`), `H7447` (`2×`: `a` `5:2`, `b` `Amos 6:11`), `H349c` `אֵיכָכָה` (`4×`: `5:3×2; Esth 8:6×2`), `H2936` (`1×`), `H4514` (`6×`: `Neh 3:3, 6, 13, 14, 15; Song 5:5`), `H2559` (`2×`; Qal only `5:6`), `H7289` (`2×`: `Isa 3:23; Song 5:7`), `H1713` (`4×`: `dāgûl` only `5:10`, `nidgālôt` only `6:4, 10`), `H8534` (`1×`), `H4402` (`1×`), `H4840` (`1×`), `H6247` (`1×`), `H4477` (`2×`: `Neh 8:10; Song 5:16`), `H3842` & `H2535` (co-occur elsewhere only `Isa 24:23; 30:26`), `H93` (`1×`), `H3` (`2×`: `Job 8:12; Song 6:11`), `H7759` (`2×`, both `7:1`), `H2542` (`1×`), `H2481` (`2×`: `Prov 25:12; Song 7:2`), `H542` (`1×`), `H8326` (`1×`), `H5469` (`1×`), `H4197` (`1×`), `H5577` (`1×`), `H1680` (`1×`), `H8669` (`3×`: `Gen 3:16; 4:7; Song 7:11`), `H7544` (`1×`), `H7514` (`1×`), `H1174` (`1` compound name `בַּעַל הָמוֹן` at `8:11`).
- **Confirmed BDB homonyms (after edits #5 & #6):** `יַעַר II` (`5:1`, `j.cm.ab`), `רָסִיס I` (`5:2`, `t.dg.ab`), `עָנָה I` (`5:6`, `p.dt.aa`), `בַּר II` (`6:9`, `b.dg.ab`), `רַהַט II` (`7:6`, `t.bh.ab`), `לוּן I` (`7:12`, `l.az.aa`), `כֹּפֶר III` (`7:12`, `k.cv.ac`), `נָשַׁק I` (`8:1`, `n.fz.aa`), `חָבַל I` (`8:5`, `h.af.aa`), `צוּר II` & `צוּר IV` (`8:9`, `r.bk.aa` & `r.bm.aa`), `סוּג II` (`7:3`, `o.an.aa`).
- **Clarified OSHB/BDB discrepancies:** `H5473` (`7:3`) and `H1736` (`7:14`) — see edits #2 and #3 above.

### 3.5 Cross-References Spot-Checked
All `27` cross-references checked against WLC XML (`Exod 28:17, 20; Esth 1:6; 1 Kgs 1:3; 11:3; 14:17; 16:23; 22:39; Gen 30:38; 38:18; 42:28; Jer 2:31; 22:24; 31:20; Hag 2:23; Prov 23:31, 35; 27:20; 30:16; 1 Sam 14:27; 16:12; 25:39; Job 31:1; Ps 7:15; 29:3; 93:4; Isa 16:11; 43:2`) — **100% accurate**.

---

## 4. Final Automated Verification Output

```text
=== EXPORT_BIBLE AUDIT_OT_CHAPTER ===
  ch 5: auditor_model='' | audit=([], [])
  ch 6: auditor_model='' | audit=([], [])
  ch 7: auditor_model='' | audit=([], [])
  ch 8: auditor_model='' | audit=([], [])

=== VERIFY_WISDOM VERIFY_RANGE ===
{'book': 'SNG', 'chapters': 4, 'verses': 56,
 'issues': ['SNG 5: missing auditor_model', 'SNG 6: missing auditor_model',
            'SNG 7: missing auditor_model', 'SNG 8: missing auditor_model'],
 'warnings': [], 'info': [],
 'h3068': 0, 'h3069': 0, 'h3050': 1,
 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0,
 'poetry': 56, 'sheol_ok': 1,
 'kq_ok': 0, 'kq_total': 0, 'kq_pairs': 0, 'auditor_ok': 0}
```

**Status:** **PASS 2A COMPLETE — Ready for Pass 2B (Blind Back-Translation / Poetic Cadence) & Pass 3 (Final Seal + `auditor_model` Stamp).**
