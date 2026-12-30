# Pass 2A Audit Report — Proverbs (`PRO`) Chapters 18–21

> **Scope:** `json/ot/PRO/ch_18.json` – `ch_21.json` (`4` chapters, `114` verses)
> **Governance:** `CHARTER.md` v2.0, `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`
> **Primary Sources Verified Against:** `sources/morphhb/wlc/Prov.xml` (+ full WLC XML corpus for frequency checks), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/HebrewLexicon/HebrewStrong.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, `sources/SR/SR.tsv`
> **`auditor_model` Status:** Left strictly `""` on all 4 chapters (Pass 3 stamps it).

---

## 1. Quantitative Ground-Truth Verification Summary

| Check | Expected | Verified Result | Status |
|---|---:|---:|---|
| Chapters / Verses | `4` / `114` | `4` / `114` (`24 + 29 + 30 + 31`) | PASS |
| Poetic Verses / Line Parity | `114` / `114` | `114` / `114` (incl. tricolon `19:7`) | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `18` / `18` / `18` | `OAV: 18`, `OLV: 18`, `ODV: 18`, `0` `LORD` | PASS |
| `H3069` / `H3050` / `H7585` (*Sheol*) | `0` / `0` / `0` | `0` / `0` / `0` (`0` `hell`/`grave`) | PASS |
| Ketiv / Qere (`v` / `p`) | `12` / `13` | `12` / `13` (incl. double K/Q `21:29`) | PASS |
| `Sp2fs` False-Tag Check (`20:22` `לָךְ`) | pausal `2ms` | Correctly noted as pausal `2ms` | PASS |
| Masoretic `is_paragraph_start` | `18:1; 19:1, 10; 20:1; 21:1, 31` | Exact match (+ `x-pe` after `19:9; 21:30`) | PASS |
| Masoretic `x-paseq` Locations | `19:7` (`רָשׁ`), `19:10` (`לְעֶבֶד`), `21:20` (`אוֹצָר`), `21:29` (`הוּא`) | **`21:20` FIXED** (`חָכָם` → `אוֹצָר`) | PASS |
| Qumran / DSS Citations | `0` (`ch 18–21` outside `4Q102`/`4Q103`) | `0` DSS citations | PASS |
| Swete LXX Shift / Omission Checks | `18:23–24, 19:1–2` omitted; `MT 19:4–29 = Pro.19:1–26`; `20:10–30` transposed/omitted; `21:5` blank; `21:10, 18` shortened | Verified against Swete CSV (`20:10` accent fixed) | PASS |
| Glossary Locks (`H3374`, `H2451`, `H8394`, `H8454`, `H2617`, `H571`, `H6666`, `H4941`, `H3684`, `H191`, `H3887`, `H6612`, `H6102`, `H7496`, `H8441`, `H1892`, etc.) | Consistent across `OAV`/`OLV`/`ODV` | Verified | PASS |
| NT Citations (`Jas 3:5–10`, `Matt 25:40`, `Luke 14:31`, `Luke 15:12–13`, `Rom 12:17, 19`, `1 Thess 5:15`) | Verified against `SR.tsv` | Exact match | PASS |
| Typography / Quotes / Brackets / Markdown | `0` ASCII quotes, `0` `[...]` in `OLV`/`ODV`, `0` stray markdown | Verified | PASS |

---

## 2. Verified BDB Roman-Numeral Homonym Audit (`19` Citations Checked)

| Ref | Cited Form | BDB Entry ID / `mod=` | Verdict |
|---|---|---|---|
| `18:22` | `פּוּק II` (`H6329`) | `q.at.aa` (`mod="II"`, *bring out, obtain*) | OK |
| `18:23` | `עָנָה I` (`H6030`) | `p.dt.aa` (`mod="I"`, *answer, respond*) | OK |
| `18:24` | `רָעַע II` (`H7489`) | `t.dr.aa` (`mod="II"`, *break*) | OK |
| `19:6` | `חָלָה II` (`H2470`) | `h.co.aa` (`mod="II"`, *Pi. entreat favour*) | OK |
| `19:15` | `רְמִיָּה II` (`H7423`) | `t.cx.ab` (`mod="II"`, *laxness, slackness*) | OK |
| `19:17` | `לָוָה II` (`H3867`) | `l.at.aa` (`mod="II"`, *borrow; Hiph. lend*) | OK |
| `19:17` | `חָנַן I` (`H2603`) | `h.dz.aa` (`mod="I"`, *be gracious*) | OK |
| `19:23` | `לוּן I` (`H3885`) | `l.az.aa` (`mod="I"`, *lodge, pass night*) | OK |
| **`20:2`** | **`עָבַר II`** (`H5674`) | `p.ah.aa` (**no `mod`** — undivided root!) | **FIXED → `עָבַר`** |
| `20:4` | `חָרַשׁ I` (`H2790`) | `h.gk.aa` (`mod="I"`, *cut, plough*) | OK |
| **`20:13`** | **`יָרַשׁ II`** (`H3423`) | `j.dq.aa` (**no `mod`** — undivided root!) | **FIXED → `יָרַשׁ`** |
| `20:14` | `הָלַל II` (`H1984`) | `e.bp.aa` (`mod="II"`, *be boastful, praise*) | OK |
| `20:16` | `חָבַל I` (`H2254`) | `h.af.aa` (`mod="I"`, *bind, pledge*) | OK |
| **`20:19`** | **`פָּתָה I`** (`H6601`) | `q.dz.aa` (**no `mod`** — undivided root!) | **FIXED → `פָּתָה`** |
| **`20:29`** | **`כֹּחַ I`** (`H3581`) | `k.bb.ae` (`mod="I"` = *lizard/chameleon*!) vs `k.bd.ab` (`mod="II"` = *strength*) | **FIXED → `כֹּחַ II`** |
| `21:4` | `נִיר I` / `נִיר II` | `n.ch.ad` (`mod="I"` *lamp*) / `n.dg.ab` (`mod="II"` *fallow ground*) | OK |
| `21:10` | `חָנַן I` (`H2603`) | `h.dz.aa` (`mod="I"`, *be gracious*) | OK |
| `21:13` | `עָנָה I` (`H6030`) | `p.dt.aa` (`mod="I"`, *answer, respond*) | OK |
| `21:18` | `כֹּפֶר I` (`H3724`) | `k.ct.ab` (`mod="I"`, *ransom*) | OK |

---

## 3. WLC Corpus Frequency & Hapax Claims Verified

| Ref | Word / Strong's | Note Claim | WLC Corpus Verified | Verdict |
|---|---|---|---|---|
| `18:1, 20:3` | `גָּלַע` (`H1566`) | only `17:14; 18:1; 20:3` | `3×`: `Prov 17:14; 18:1; 20:3` | OK |
| `18:6` | `מַהֲלֻמוֹת` (`H4112`) | only `18:6; 19:29` | `2×`: `Prov 18:6; 19:29` | OK |
| `18:8` | `מִתְלַהֲמִים` (`H3859`) | only `18:8; 26:22` | `2×`: `Prov 18:8; 26:22` | OK |
| `18:22` | `וַיָּפֶק` (`H6329`) | `"identical to 8:35; 12:2"` | `8:35` = `וַיָּפֶק`; `12:2` = `יָפִיק` (impf!) | **FIXED** |
| **`19:15`** | **`עַצְלָה`** (`H6103`) | `"Hapax feminine noun"` | **`2×`**: `Prov 19:15` + dual **`Eccl 10:18`** | **FIXED** |
| `19:23` | `יִרְאָה` (`H3374`) | `14×` in `PRO` | `14×`: `1:7,29; 2:5; 8:13; 9:10; 10:27; 14:26,27; 15:16,33; 16:6; 19:23; 22:4; 23:17` | OK |
| `21:6` | `הֶבֶל` (`H1892`) | `3×` in `PRO` (`13:11; 21:6; 31:30`) | `3×`: `Prov 13:11; 21:6; 31:30` | OK |
| `21:8` | `הֲפַכְפַּךְ` (`H2019`), `וָזָר` (`H2054`) | two hapax legomena | `1×` each in WLC OT | OK |
| `21:14` | `כָּפָה` (`H3711`) | hapax verb | `1×` in WLC OT | OK |
| `21:24` | `יָהִיר` (`H3093`) | elsewhere only `Hab 2:5` | `2×`: `Prov 21:24; Hab 2:5` | OK |

---

## 4. Itemized Surgical Edits Applied (`11` Edits across `4` Files)

1. **`ch_18.json` — `PRO 18:19` (`exegetical_note`):** Distinguished Ketiv `מדונים` (`H4066`) at `21:19; 23:29; 25:24; 26:21; 27:15` from Ketiv `מדנים` (`H4090`, without *waw*) at `6:14`.
2. **`ch_18.json` — `PRO 18:22` (`exegetical_note`):** Clarified `identical to 8:35; 12:2` → `identical to 8:35; cf. imperfect יָפִיק at 12:2` (verified `Prov.xml`).
3. **`ch_19.json` — `PRO 19:15` (`exegetical_note`):** Corrected false hapax claim `Hapax feminine noun עַצְלָה ... H6103` → `Rare feminine noun עַצְלָה ... H6103—occurring elsewhere in the OT only in the dual בַּעֲצַלְתַּיִם at Eccl 10:18`.
4. **`ch_19.json` — `PRO 19:25` (`exegetical_note`):** Corrected morphological mislabel `Hiphil infinitive absolute הוֹכִיחַ` → `Hiphil infinitive construct הוֹכִיחַ` (verified `Prov.xml` `HC/Vhc`; *chireq-yod* vs. inf. abs. `הוֹכֵחַ`).
5. **`ch_20.json` — `PRO 20:2` (`exegetical_note`):** Removed non-existent BDB homonym numeral `עָבַר II` → `עָבַר` (`p.ah.aa`).
6. **`ch_20.json` — `PRO 20:10` (`exegetical_note`):** Matched exact Swete `Pro.20:13` grave accent before comma: `δισσά,` → `δισσὰ,`.
7. **`ch_20.json` — `PRO 20:13` (`exegetical_note`):** Removed non-existent BDB homonym numeral `יָרַשׁ II` → `יָרַשׁ` (`j.dq.aa`).
8. **`ch_20.json` — `PRO 20:19` (`exegetical_note`):** Removed non-existent BDB homonym numeral `פָּתָה I` → `פָּתָה` (`q.dz.aa`).
9. **`ch_20.json` — `PRO 20:29` (`exegetical_note`):** Corrected inverted BDB homonym `כֹּחַ I` (*lizard/chameleon*, `Lev 11:30`, `k.bb.ae`) → **`כֹּחַ II`** (*strength, power*, `k.bd.ab`).
10. **`ch_21.json` — `PRO 21:19` (`exegetical_note`):** Same K/Q precision as `18:19` (distinguishing `6:14` Ketiv `מדנים` from `מדונים`).
11. **`ch_21.json` — `PRO 21:20` (`exegetical_note`):** Corrected wrong Masoretic *paseq* location: `Masoretic paseq after חָכָם` → `Masoretic paseq after אוֹצָר` (verified directly in `Prov.xml`).

---

## 5. Additional Observations Logged (No Edit Required)

- **Main-tier translations (`OAV`, `OLV`, `ODV`):** All `114` verses verified word-by-word against `Prov.xml` morphology, Ketiv/Qere (*Qere* followed in all `12/12` vv, `13/13` pairs), poetic line parity (`114/114`), and glossary locks. Zero substantive translation, gender/number/tense, or added/dropped-particle defects found.
- **OSHB Tag Quirks Correctly Handled:** `19:7` `מִמֶּנּוּ` (OSHB `Sp1cp`, rightly rendered `from him` = `3ms`); `20:22` `לָךְ` (OSHB `Sp2fs`, rightly noted as pausal `2ms`); `20:22` `וְיֹשַׁע` (OSHB `Vhi3ms`, rightly analyzed as shortened Hiphil jussive); `18:9` `מַשְׁחִית` (OSHB `HNcmsa`, substantival Hiphil participle).
- **`20:25` `יָלַע` (`H3216`):** `cf. Job 6:3` (`לָעוּ`, `H3886b`) is the standard comparative parallel in BDB `l.bc.aa` (`לוּעַ II`).
- **`19:29` Swete `Pro.19:26`:** Swete CSV places a period after `μάστιγες.` before `καὶ τιμωρίαι`. Minor editorial punctuation; meaning unaffected.

---

## 6. Post-Edit Verification Output

```text
verify_wisdom.verify_range('PRO', range(18, 22)):
  book: PRO | chapters: 4 | verses: 114 | poetry: 114
  h3068: 18 | h3069: 0 | h3050: 0 | oav_yhwh: 18 | olv_yahweh: 18 | odv_yahweh: 18
  sheol_ok: 0 | kq_ok: 12 | kq_total: 12 | kq_pairs: 13 | auditor_ok: 0
  warnings: []
  issues: ['PRO 18: missing auditor_model', 'PRO 19: missing auditor_model',
           'PRO 20: missing auditor_model', 'PRO 21: missing auditor_model']

export_bible.audit_ot_chapter('PRO', ch, src, tr):
  ch 18: ([], []) | auditor_model: ''
  ch 19: ([], []) | auditor_model: ''
  ch 20: ([], []) | auditor_model: ''
  ch 21: ([], []) | auditor_model: ''
```
