# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) Chapters 56–60 (`B12`)

- **Scope:** `ISA 56–60` (`5` chapters, `90` verses, `1,240` JSON tokens / `1,247` WLC tokens counting Ketiv+Qere? — exact WLC counting Qere: `1,247` incl. 3 Qere `w` + note tags; `data/ot/ISA/ch_56..60.json` = `179+260+222+284+295 = 1,240` tokens)
- **Primary Sources Checked:**
  - `data\ot\ISA\brief_ISA.md`
  - `data\ot\glossary_major_prophets.json`
  - `sources\morphhb\wlc\Isa.xml` and all OT XMLs in `sources\morphhb\wlc\`
  - `sources\HebrewLexicon\BrownDriverBriggs.xml`, `LexicalIndex.xml`, `HebrewStrong.xml`
  - `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`
  - `sources\SR\SR.tsv`
- **Auditor Status:** Pass 2A completed; `auditor_model` intentionally left `""` across all 5 files (`ch_56.json`–`ch_60.json`) for Pass 3 stamping.

---

## 1. Executive Summary & Automated Gate Results

| Check | Result |
|---|---|
| Chapter / Verse coverage | `5` ch / `90` vv (`12 + 21 + 14 + 21 + 22`) — exact match with WLC |
| Divine Name parity (`H3068` + `H3069`) | `31 + 1 = 32` (`6[+1] + 1 + 7 + 8 + 9`) → **`32 / 32 / 32`** (`OAV`=`YHWH`, `OLV`/`ODV`=`Yahweh`; `0` all-caps `LORD`) |
| Compound `אֲדֹנָי יְהוִה` (`H136+H3069`) | `56:8` (#21 of 25 in Isaiah) → `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` |
| `H3050` (*Yah*) | `0` in `ISA 56–60` (confirmed against `Isa.xml`) |
| `קְדוֹשׁ יִשְׂרָאֵל` (`H6918+H3478`) | `2/2` (`60:9, 14`) — locked `Holy-One of Israel` (`OAV`) / `Holy One of Israel` (`OLV`/`ODV`) |
| `H7585` (*Sheol*) | `1/1` (`57:9`) — locked `Sheol` across all 3 tiers (`0` `hell`/`grave`); final `שְׁאוֹל` in Isaiah |
| Masoretic *Ketiv/Qere* | `3/3` (`56:10`, `57:19`, `60:21`) — `Qere` in primary text, exact `Ketiv`/`Qere` in `exegetical_note` |
| `58:14` `בָּמֳותֵי` | Confirmed WLC/Codex Leningradensis plene *waw* + *ḥaṭep qamets* without formal K/Q tag |
| Swete LXX minus (`56:12`) | Confirmed absent (`Swete Isa 56` stops at `56:11`); note corrected (`3` genuine minuses vs. `8:23` relocated to Swete `9:1`) |
| Swete LXX & `SR.tsv` Greek quotes | Verified verbatim against CSV/TSV; `0` bare OXIA, `0` stray `.` after `;`/`·` |
| `1QIsaᵃ` / Qumran citations | `0` (zero fabricated or unverified scroll claims) |
| Poetry / line parity / word ratios | `90/90` `is_poetry: true`, `>= 2` lines, exact `\n` parity across `OAV`/`OLV`/`ODV`, all ratios within `[0.85, 4.20]` |
| Hygiene (quotes, banned words, stray MD) | `0` ASCII quotes, `0` `LORD`, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` stray `*`/`_`, `0` ASCII `->`, `0` doubled English words |
| `export_bible.audit_ot_chapter` (`56..60`) | `([], [])` on all 5 chapters |
| `verify_major_prophets.py ISA` (`56..60`) | `0` warnings, `0` non-auditor errors (only the `5` expected `missing auditor_model` notices) |
| `auditor_model` lock | `""` on all 5 chapters |

---

## 2. Per-Chapter Verified Quantitative Table

| Ch | Vv | Src JSON Tokens | `H3068` | `H3069` | `H3050` | `H7585` | `Holy One` | `OAV`/`OLV`/`ODV` DN | K/Q | Swete LXX Vv |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|
| `56` | `12` | `179` | `6` | `1` (`56:8`) | `0` | `0` | `0` | `7 / 7 / 7` | `56:10` (`צפו`/`צֹפָיו`) | `11` (`56:12`−) |
| `57` | `21` | `260` | `1` (`57:19`) | `0` | `0` | `1` (`57:9`) | `0` | `1 / 1 / 1` | `57:19` (`נוב`/`נִיב`) | `21` |
| `58` | `14` | `222` | `7` | `0` | `0` | `0` | `0` | `7 / 7 / 7` | `0` (`58:14` `בָּמֳותֵי`) | `14` |
| `59` | `21` | `284` | `8` | `0` | `0` | `0` | `0` | `8 / 8 / 8` | `0` | `21` |
| `60` | `22` | `295` | `9` | `0` | `0` | `0` | `2` (`60:9, 14`) | `9 / 9 / 9` | `60:21` (`מטעו`/`מַטָּעַי`) | `22` |
| **Total** | **`90`** | **`1,240`** | **`31`** | **`1`** | **`0`** | **`1`** | **`2`** | **`32 / 32 / 32`** | **`3 / 3`** | **`89 / 90`** |

*(Note: `Isa.xml` yields `180/261/222/284/296 = 1,243` `<w>` tokens when each K/Q pair’s Qere replaces Ketiv plus its Ketiv element counts as 1 extra `w` in raw walk.)*

---

## 3. Itemized Surgical Edits Applied (`11` Edits across `5` Files)

All edits are strictly primary-source-verified against `Isa.xml`, `BrownDriverBriggs.xml`, `LexicalIndex.xml`, and `00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`.

| # | Ref | Field | Before | After | Primary-Source Basis |
|---:|---|---|---|---|---|
| 1 | `ISA 56:8` | `exegetical_note` | `Isaiah’s twenty-first occurrence of the compound sovereign title נְאֻם אֲדֹנָי יְהוִה` | `נְאֻם אֲדֹנָי יְהוִה (H5002 + H136 + H3069—Isaiah’s twenty-first occurrence of the compound sovereign title אֲדֹנָי יְהוִה, and only the second time after 3:15 introduced by נְאֻם;` | `Isa.xml`: `אֲדֹנָי יְהוִה` (`H136+H3069`) occurs `25×` (`56:8` = #21), whereas `נְאֻם אֲדֹנָי יְהוִה` occurs only `2×` (`3:15`, `56:8`). |
| 2 | `ISA 56:12` | `exegetical_note` | `one of four major Septuagint minuses in Isaiah alongside 2:22 and 38:15.` | `one of three genuine Septuagint minuses in Isaiah alongside 2:22 and 38:15 (whereas 8:23 is not absent, but relocated to Swete 9:1).` | `00-Swete_versification.csv` & `brief_ISA.md §2.1`: `2:22`, `38:15`, `56:12` are genuine minuses; `8:23` appears at `Swete Isa 9:1`. |
| 3 | `ISA 57:9` | `exegetical_note` | `שׁוּר II H7788` | `שׁוּר I H7788` | `BrownDriverBriggs.xml` `v.ca.aa` (`mod="I"`): *travel, journey* (`שׁוּר II`, `v.cb.aa`, = *behold, regard*). |
| 4 | `ISA 58:3` | `exegetical_note` | `Piel עָנָה II H6031` | `Piel עָנָה III H6031` | `BrownDriverBriggs.xml` `p.dv.aa` (`mod="III"`): *be bowed down, afflicted* (`עָנָה II`, `p.du.aa`, = *be occupied*). |
| 5 | `ISA 58:10` | `exegetical_note` | `Niphal עָנָה II H6031` | `Niphal עָנָה III H6031` | `BrownDriverBriggs.xml` `p.dv.aa` (`mod="III"`). |
| 6 | `ISA 58:14` | `exegetical_note` | `marked in WLC/Codex Leningradensis as an anomalous form without a Ketiv/Qere tag (whereas BHS prints a Ketiv/Qere).` | `preserved in Codex Leningradensis without a formal Ketiv/Qere tag (though some printed editions supply a marginal Qere).` | Clean-room neutrality + removal of bare `WLC` meta-acronym and specific `BHS` apparatus claim. |
| 7 | `ISA 59:5` | `exegetical_note` | `זוּר II H2116` | `זוּר III H2116` | `BrownDriverBriggs.xml` `g.ba.aa` (`mod="III"`): *press down and out* (`זוּר II`, `g.az.aa`, = *be loathsome*). |
| 8 | `ISA 59:15` | `exegetical_note` | `עָדַר II H5737` | `עָדַר III H5737` | `BrownDriverBriggs.xml` `p.az.aa` (`mod="III"`): *be lacking, fail* (`עָדַר II`, `p.ay.aa`, = *hoe*). |
| 9 | `ISA 59:15` | `exegetical_note` | `שָׁלַל I H7997` | `שָׁלַל II H7997` | `BrownDriverBriggs.xml` `v.dr.aa` (`mod="II"`): *spoil, plunder* (`שָׁלַל I`, `v.dq.aa`, = *draw out*, Ruth 2:16). |
| 10 | `ISA 59:21` | `exegetical_note` | `(‘with them’, preposition אֵת H854)` | `(‘with them’, preposition אֵת H854, though pointed like the direct object marker H853)` | `Isa.xml` tags `אוֹתָ/ם` as `lemma="853" morph="HTo/Sp3mp"`; note now transparently notes the pointing ambiguity. |
| 11 | `ISA 60:14` | `exegetical_note` | `עָנָה II H6031` | `עָנָה III H6031` | `BrownDriverBriggs.xml` `p.dv.aa` (`mod="III"`). |
| 12 | `ISA 60:21` | `exegetical_note` | `Ketiv מטעו (‘his planting’, 3ms suffix; compare Swete LXX ἔργα χειρῶν αὐτοῦ ‘works of his hands’)` | `Ketiv מטעו (‘his planting’, 3ms suffix) ... Compare Swete LXX τὸ φύτευμα, ἔργα χειρῶν αὐτοῦ (‘the planting, works of his hands’), which leaves ‘planting’ without a suffix while shifting ‘my hands’ to 3ms ‘his hands’.` | Clarifies exact `Swete Isa 60:21` correspondence so `αὐτοῦ` is not misattributed solely to `מטעו`. |

*(Total JSON lines edited: `11` replacements across `5` files; item #8 and #9 reside in the same `59:15` `exegetical_note`.)*

---

## 4. Programmatic Verification Details

### 4.1 Exact OT Hapax & Rare-Word Frequencies (`sources/morphhb/wlc/*.xml`)
All hapax and restricted-occurrence claims in `exegetical_note` verified **100% accurate**:
- **True OT Hapax (`1×`):** `H5024` `לִנְבֹּחַ` (`56:10`), `H1957` `הֹזִים` (`56:10`), `H7547` `רִקֻּחָיִךְ` (`57:9`), `H6899` `קִבּוּצַיִךְ` (`57:13`), `H7516` `רֶפֶשׁ` (`57:20`), `H6092` `עַצְּבֵיכֶם` (`58:3`), `H6710` `צַחְצָחוֹת` (`58:11`), `H5054` `נְגֹהוֹת` (`59:9`), `H820` `בָּאַשְׁמַנִּים` (`59:10`), `H8516` `תִּלְבֹּשֶׁת` (`59:17`), `H2225` `זַרְחֵךְ` (`60:3`).
- **Restricted Occurrences Verified:** `H106` `אֶגְרֹף` (`2×`: Exod 21:18; Isa 58:4), `H1659` `גָּשַׁשׁ` (`2×`, both in Isa 59:10).
- **Verified BDB Homonyms Unchanged:** `57:1` `חֶסֶד I`, `57:16` `עָטַף III`, `58:2` `עָזַב I`, `58:9` `עָנָה I`, `59:3` `גָּאַל II`, `59:12` `עָנָה I`, `60:5` `נָהַר II`, `60:7, 9, 13, 21` `פָּאַר I`, `60:15` `עָזַב I`, `60:22` `חוּשׁ I`.
- **Verified Other Counts:** `57:9` `שְׁאוֹל` is Isaiah’s final underworld `H7585` (`9×` + `7:11` `שְׁאָלָה`); `57:19` is the sole `H3068` in ch. 57; `56:8` is #21 of 25 `H136+H3069` in Isaiah.

### 4.2 Swete LXX CSV & `SR.tsv` NT Quote Audit
Every Greek quotation across all 90 verses matched `01-Swete_word_with_punctuations.csv` or `sources/SR/SR.tsv`:
- `56:7` `Mark 11:17` (`Ὁ οἶκός μου, οἶκος προσευχῆς κληθήσεται πᾶσιν τοῖς ἔθνεσιν`) — `EXACT_NFC` in `SR.tsv`; Swete `ὁ γάρ οἶκός μου οἶκος προσευχῆς κληθήσεται πᾶσιν τοῖς ἔθνεσιν` — `EXACT_NFC`.
- `56:11` `πονηροί` (standalone lexical citation vs. contextual `πονηροὶ` in Swete CSV).
- `57:19` `Heb 13:15` (`καρπὸν χειλέων`) & `Eph 2:17` (`εἰρήνην ὑμῖν τοῖς μακρὰν, καὶ εἰρήνην τοῖς ἐγγύς`) — both `EXACT_NFC` in `SR.tsv`; Swete `εἰρήνην ἐπ᾽ εἰρήνην τοῖς μακρὰν καὶ τοῖς ἐγγὺς οὖσιν` — `EXACT_NFC`.
- `58:6` `Luke 4:18` (`ἀποστεῖλαι τεθραυσμένους ἐν ἀφέσει`) — `EXACT_NFC` in `SR.tsv`; Swete `ἀπόστελλε τεθραυσμένους ἐν ἀφέσει` — `EXACT_NFC`.
- `59:7–8` `Rom 3:15–17` (`Ὀξεῖς οἱ πόδες αὐτῶν, ἐκχέαι αἷμα… σύντριμμα καὶ ταλαιπωρία ἐν ταῖς ὁδοῖς αὐτῶν`, `καὶ ὁδὸν εἰρήνης οὐκ ἔγνωσαν`) — `EXACT_NFC` in `SR.tsv`; Swete quotes — `EXACT_NFC`.
- `59:17` `Eph 6:14` (`ἐνδυσάμενοι τὸν θώρακα τῆς δικαιοσύνης`) & `Eph 6:17` (`τὴν περικεφαλαίαν τοῦ σωτηρίου`) — both `EXACT_NFC` in `SR.tsv`; Swete quotes — `EXACT_NFC`.
- `59:20–21` `Rom 11:26–27` (`Ἥξει ἐκ Σιὼν ὁ ῥυόμενος, ἀποστρέψει ἀσεβείας ἀπὸ Ἰακώβ`, `Καὶ αὕτη αὐτοῖς, ἡ παρʼ ἐμοῦ διαθήκη`) — both `EXACT_NFC` in `SR.tsv`; Swete quotes — `EXACT_NFC`.
- `60:1, 3, 6, 11, 14, 19` Swete quotes (incl. `60:14` `Πόλις Κυρίου, Σειὼν Ἁγίου Ἰσραήλ`) and `SR.tsv` quotes (`Rev 21:23, 24, 25–26`, `Matt 2:11`) — all `EXACT_NFC`.
- Note on multi-verse direct-speech quotes (`56:4–7`, `57:3–13`, `57:15–18`): standard English multi-verse opening-quote-only style matching the rest of `ISA` (`183` multi-verse speech verses across `ISA 1–55`).

### 4.3 Word-by-Word Hebrew Fidelity & Cruces
All `90` verses were audited token-by-token against `Isa.xml`:
- No dropped clauses, reversed negations, erroneous suffixes, or mistranslated stems across `OAV`/`OLV`/`ODV`.
- Cruces verified: `56:5` (`לָהֶם`→`לוֹ`), `56:10` (K/Q `צפו`/`צֹפָיו` + 2 hapax), `57:5` (`בָּאֵלִים` *oaks / gods* explicitly marked in `OAV`), `57:8` (`יָד חָזִית`), `57:9` (`שְׁאוֹל` locked), `57:15` (transcendence + contrite spirit), `57:19` (K/Q `נוב`/`נִיב`), `57:21` (`48:22` refrain with `אֱלֹהַי` vs. `יְהוָה`), `58:6–7` (true fast), `58:14` (`בָּמֳותֵי`), `59:10` (`בָּאַשְׁמַנִּים`), `59:19` (`כַנָּהָר צָר רוּחַ יְהוָה נֹסְסָה בוֹ`), `59:20–21` (Redeemer + Spirit-Word covenant), `60:1–22` (unsetting light, `60:16` `שֹׁד` vs. `60:18` `שֹׁד`, `60:21` K/Q `מטעו`/`מַטָּעַי`).

---

## 5. Final Post-Edit Verification Output

```
audit_ot_chapter ch 56: ([], []) | auditor_model=''
audit_ot_chapter ch 57: ([], []) | auditor_model=''
audit_ot_chapter ch 58: ([], []) | auditor_model=''
audit_ot_chapter ch 59: ([], []) | auditor_model=''
audit_ot_chapter ch 60: ([], []) | auditor_model=''
```

`verify_major_prophets.py ISA` (filtered to `ISA 56–60`):
- `0` warnings
- `0` non-auditor errors
- Only the `5` expected `missing auditor_model` notices (`ISA 56`–`ISA 60`).

**Pass 2A verdict for `ISA 56–60` (`B12`): PASS — ready for Pass 2B / Pass 3.**
