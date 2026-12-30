# Pass 2A Audit Report — Proverbs (`PRO`) Chapters 28–29

> **Scope:** `translations/ot/PRO/ch_28.json` and `ch_29.json` (`2` chapters, `55` verses, `433` WLC tokens).  
> **Governance:** `CHARTER.md` v2.0 · `brief_PRO.md` · `glossary_wisdom.json` (`261` entries).  
> **Sources Verified Directly:** `sources/morphhb/wlc/Prov.xml` (+ all `39` WLC XML books for corpus counts), `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`), `sources/HebrewLexicon/LexicalIndex.xml`, `sources/LXX-Swete-1930/` CSVs (`Pro.28:1–28`, `Pro.28:17[1]`, `Pro.29:1–27`, `Pro.29:28–49`), `sources/SR/SR.tsv` (`Matt 15:4; 23:12; Acts 7:51; 1 Tim 6:9; 1 John 1:9`).  
> **`auditor_model`:** Preserved as `""` on both chapters (Pass 3 stamps it).

---

## 1. Summary Metrics & Hard Gates

| Gate | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / Verses | `2` / `55` (`28` + `27`) | `2` / `55` | PASS |
| `is_poetry` / Line-Count Parity | `55/55` poetic, `0` monocola, `28:10` tricolon (`3` lines) | `55/55` poetic, `0` monocola, `28:10` = `3/3/3` lines | PASS |
| Divine Name `H3068` (`YHWH` / `Yahweh`) | `5/5/5` (`28:5, 25; 29:13, 25, 26`) | `5/5/5`, `0` all-caps `LORD` | PASS |
| `H7585` (`Sheol`) / `H3069` / `H3050` | `0` / `0` / `0` | `0` / `0` / `0` | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`28:8, 28:16`) | `2/2` Qere in primary tiers; K & Q documented in notes | PASS |
| Masoretic Paragraphing & *Paseq* | `4` `x-pe` (`28:4, 16; 29:17, 27`), `0` `x-samekh`, `2` `x-paseq` (`28:10, 24`) | `4/4` `x-pe`, `0` `x-samekh`, `2/2` `x-paseq` | PASS |
| Qumran DSS Bounds (`4Q102`/`4Q103`) | `0` extant fragments in chs. 28–29 | Correctly states no surviving fragments (`28:1; 29:1`) | PASS |
| Glossary Locks (`48` matched entries) | Consistent across `OAV`/`OLV`/`ODV` | All verified compliant | PASS |
| Typography (`CHARTER.md` §5.3.6) | `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, balanced curly quotes, `0` stray markdown in notes | All clean (`0` defects) | PASS |
| Word Ratio Window (`0.85–4.20`) | All `55 × 3` tiers inside range | All clean (highest: `29:4` `ODV` = `23/7` = `3.29`) | PASS |
| `auditor_model` untouched | `""` on `ch_28` & `ch_29` | `""` on both | PASS |

---

## 2. Programmatic Source Verification Results

- **BDB Roman-Numeral Homonyms (`44` distinct `(lemma, Roman)` citations):** Every citation verified directly against `BrownDriverBriggs.xml` (`mod=` attribute & `<def>`): `אֵת II`, `אַף I`, `בְּרָכָה I`, `בַּעַל I`, `בָּטַח I`, `גֶּבֶר I`, `גָּזַל I`, `הָלַל II`, `זָלַל II`, `חֲרָדָה I`, `חָזָה I`, `חָלַק I/II`, `חָנַן I`, `טוֹב III`, `כְּסִיל I`, `כֵּן I`, `כָּבוֹד II`, `כָּסָה I`, `כּוּן I`, `מָדוֹן I`, `מָשַׁל III`, `נַחַת I`, `נַעַר II`, `נָכַר I`, `נָצַר I`, `עִקֵּשׁ I`, `עֶבֶד I`, `עַד I`, `עַיִן I`, `עַם I`, `עָזַב I`, `עָלַם I`, `פָּרַע III`, `צָלֵחַ II`, `קָשָׁה I`, `רַב I`, `רַע II`, `רָבָה I`, `רָחָב I`, `רָעָה II`, `שָׁבַח I`, `שָׁלַח I`, `תִּקְוָה II`. Also verified `LexicalIndex.xml` mappings for all OSHB gloss traps (`H3651a/b/c`, `H6965a/b`, `H7462a/c`, `H7442a/b`, `H5183a/b`, `H6544a/b`, `H5234a/b`, `H5800a/b`, `H1984a/b`, `H2151a/b`, `H2603a/b`, `H5921a/b`, `H5971a/b`, `H5869a/b`, `H7389a/b`).
- **Key Cruces Verified Word-by-Word:**
  - `28:1`: chiastic number-agreement mismatch (`נָסוּ`/`רָשָׁע` & `צַדִּיקִים`/`יִבְטָח`), `כְּפִיר` (`H3715a`).
  - `28:10`: tricolon (`3` lines), `paseq` after `יְשָׁרִים`, `revia` on `רָע`, `atnach` on `יִפּוֹל`, hapax `שְׁחוּת` (`H7816`).
  - `28:13`: `וּמוֹדֶה` (`H3034` Hiphil `confessing`; BDB `j.at.aa` Qal `shoot/cast` vs Hiphil `give thanks/confess`, `Ps 32:5`).
  - `28:17`: `<note n="Q">`, `<note n="c">`, `<note n="n">` after `נָפֶשׁ`, no `atnach`, `revia mugrash` (`GERESH_MUQDAM` + `REVIA`) on `יָנוּס`; `3mp` jussive `אַל־יִתְמְכוּ־בוֹ`; Swete `Pro.28:17[1]` verified verbatim.
  - `28:22`: rare *ḥaṭef qāmeṣ* (`U+05B3`) under `ב` in `נִֽבֳהָ֥ל` verified directly in `Prov.xml`.
  - `29:1`: `אִישׁ תּוֹכָחוֹת` (`H8433b`, `24×/16×`), `מַקְשֶׁה־עֹרֶף`, verbatim `6:15b`, `פֶּתַע` (`7×` OT).
  - `29:11`: `שָׁבַח I` (`H7623a`, `3×` OT: `Ps 65:8` Hiphil, `Ps 89:10` Piel, `Prov 29:11` Piel).
  - `29:18`: `חָזוֹן` (`H2377`, `35×/1×`), `פָּרַע III` (`H6544b`, `15×/6×`: `1:25; 4:15; 8:33; 13:18; 15:32; 29:18`), vs `Judg 5:2` (`H6544a`); Swete `Pro.29:18` exact.
  - `29:21`: double hapax `פָּנַק` (`H6445`) & `מָנוֹן` (`H4497`, BDB `m.cm.ao` `thankless one`), `נֹעַר` (`4×` OT).
  - `29:22`: **false OSHB `HTa`** on `אַף` (`H639`, noun `anger`) confirmed in `Prov.xml` and `data/ot/PRO/ch_29.json`; all tiers translate accurately.
  - `29:24`: `חָלַק I` (`H2505a`, `share`, vs `H2505b` `flatter`), `אָלָה` (`36×/1×`), `Lev 5:1` forensic oath allusion verified.
- **WLC Corpus Counts (`39` XML books):** All ~`65` OT/Proverbs frequency claims verified, including exact OT hapax status (`שְׁחוּת`, `תְּכָכִים`, `פָּנַק`, `מָנוֹן`), `1870` dual (`2×` OT: `28:6, 18`), `6342` Piel (`2×` OT: `Isa 51:13; Prov 28:14`), `310b` `אַחֲרַי` (`1×` OT), `7623a` (`3×` OT), `5183a` (`7×` OT), `4658` (`8×` OT), `4574` (`4×` OT), `6621` (`7×` OT), `5290` (`4×` OT), `3944` (`3×` OT), `4642` (`2×` OT), `2639` (`2×` OT), `5502` (`2×` OT), `3994` (`5×` OT), `4617` (`8×/5×`, incl. `16:4`).
- **Swete LXX (`00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`):** Every Greek quotation across `Pro.28:1–28` (`28` vv), `Pro.28:17[1]`, `Pro.29:1–27` (`27` vv), and the `29:27` macro-note (`Pro.29:28–49` = `22` vv = `MT 31:10–31`; `Pro.24:24–77` = `54` vv relocating `MT 30:1–14, 24:23–34, 30:15–33, 31:1–9`) matched character-for-character (only non-verbatim item: lexical headword citation `νόμος` in `28:4` for inflected `τὸν νόμον`).
- **SR-GNT (`SR.tsv`):** All `5` NT Greek quotations (`Matt 15:4; 23:12; Acts 7:51; 1 Tim 6:9; 1 John 1:9`) verified verbatim.

---

## 3. Surgical Edits Applied (`4` Edits in `ch_28.json`, `0` in `ch_29.json`)

No primary-tier (`OAV`/`OLV`/`ODV`) translation errors were found in either chapter. Four factual/precision edits were applied inside `exegetical_note` of `translations/ot/PRO/ch_28.json`:

1. **`PRO 28:19` — Factual spelling error fixed (`H7389` `רִישׁ` vs `רֵישׁ`):**
   - *Before:* `רִישׁ (‘poverty,’ H7389b—spelled with yod only at 28:19 and 31:7 in the OT).`
   - *After:* `רִישׁ (‘poverty,’ H7389b—vocalized rîš with hireq-yod only at 28:19 and 31:7 in the OT, vs. tsere-yod רֵישׁ in 10:15; 13:18; 24:34 and aleph spellings in 6:11; 30:8).`
   - *Evidence:* `Prov.xml` has `yod` in `5/7` occurrences of `H7389` (`10:15` `רֵישָׁם`, `13:18` `רֵישׁ`, `24:34` `רֵישֶׁךָ`, `28:19` `רִישׁ`, `31:7` `רִישׁוֹ`); only `28:19` and `31:7` carry hireq-yod (`H7389b`, *rîš*).
2. **`PRO 28:22` — Ketiv/Qere count clarification (`H926` `בָּהַל`):**
   - *Before:* `39× in the OT, 2× in Proverbs alongside 20:21;`
   - *After:* `39× in the OT, 2× in Proverbs alongside 20:21 [Qere; 37×/1× under Ketiv];`
   - *Evidence:* WLC counts `39` under Qere (incl. `Ezra 4:4(Q)` and `Prov 20:21(Q)`) vs `37` under Ketiv.
3. **`PRO 28:23` — BDB citation accuracy (`a.cp.ad` `אַחֲרַי`):**
   - *Before:* `or BDB’s tentative ‘a person turning backwards.’`
   - *After:* `or BDB’s adjective reading ‘a man that turneth backwards.’`
   - *Evidence:* `BrownDriverBriggs.xml` (`id="a.cp.ad"`) gives `אַחֲרַי adj. Pr 28:23 a man that turneth backwards.` with no `?` or `dub.` qualifier.
4. **`PRO 28:25` — Ketiv/Qere count clarification (`H4066` `מָדוֹן`):**
   - *Before:* `BDB מָדוֹן I H4066 [11× in the OT, 8× in Proverbs], recurring verbatim in 29:22`
   - *After:* `BDB מָדוֹן I H4066 [11× in the OT, 8× in Proverbs under Qere; 16×/13× under Ketiv], recurring verbatim in 29:22`
   - *Evidence:* WLC counts `11×` OT / `8×` PRO under Qere (incl. `Prov 6:14(Q)` tagged `4066`, Ketiv `4090`) vs `16×` OT / `13×` PRO under Ketiv.

---

## 4. Post-Edit Verification Output

```text
verify_wisdom.verify_range("PRO", range(28, 30)):
{'book': 'PRO', 'chapters': 2, 'verses': 55, 'issues': ['PRO 28: missing auditor_model', 'PRO 29: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 5, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 5, 'olv_yahweh': 5, 'odv_yahweh': 5, 'poetry': 55, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}

export_bible.audit_ot_chapter("PRO", 28, src, tr): ([], [])
export_bible.audit_ot_chapter("PRO", 29, src, tr): ([], [])
ALL POST-EDIT ASSERTIONS PASSED
```
