# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B21: Chapters 112–118

> **Governance:** Strictly audited under `CHARTER.md` (v2.0) and `data\ot\PSA\brief_PSA.md` (§1, §2, §4–§7).
> **Scope:** `7` chapters (`ch_112.json`–`ch_118.json`), **`95` poetic verses** (`0` prose), **`672` WLC tokens** (`112`: 79, `113`: 60, `114`: 52, `115`: 135, `116`: 131, `117`: 17, `118`: 198).
> **Auditor Stamp:** `"auditor_model": ""` **preserved on all 7 chapters** (Pass 2A only — awaiting Pass 2B / final stamp).
> **Summary Verdict:** **PASS WITH 12 SOURCE-VERIFIED APPARATUS EDITS APPLIED** across 6 chapters (`112, 113, 115, 116, 117, 118`; `ch_114` spotless with 0 edits). Translation main tiers (`OAV`, `OLV`, `ODV`) required **0 edits** — crisp, faithful, original, and 100% compliant with all lexical, poetic, and Charter v2.0 locks.

---

## 1. Hard-Lock & Quantitative Verification Matrix

| Gate / Hard Lock | Expected (`brief_PSA.md`) | Verified Post-Edit | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `7` ch / `95` vv / `672` tok | `7` ch / `95` vv / `672` tok | ✅ |
| Prose / Poetry split | `0` prose / `95` poetry | `0` prose / `95` poetry (`l_oav == l_olv == l_odv >= 2`) | ✅ |
| Acrostic `PSA 112` parity (`vs. PSA 111`) | `v.1`=3L, `vv.2–8`=2L, `vv.9–10`=3L | Exact `3/2/2/2/2/2/2/2/3/3` parity with `PSA 111` | ✅ |
| `H3068` Tetragrammaton (`יְהוָה`) | `57` (`112`:2, `113`:6, `114`:0, `115`:10, `116`:15, `117`:2, `118`:22) | `OAV: 57 YHWH`, `OLV: 57 Yahweh`, `ODV: 57 Yahweh`, `0` `LORD` | ✅ |
| `H3069` (`יְהוִה`) | `0` | `0` | ✅ |
| `H3050` (`יָהּ` / *Yah*) | `14` (`6×` impv, `1×` non-impv `115:17`, `7×` standalone) | `OAV: 14 Yah`, `OLV: 14 Yah`, `ODV: 8 Yah + 6 Hallelujah = 14` | ✅ |
| `H7585` (`שְׁאוֹל` / *Sheol*) | `1` (`116:3`) | `Sheol` across all 3 tiers (`0` *hell*/*grave*) | ✅ |
| `H5542` *Selah* / Ketiv-Qere | `0` / `0` | `0` / `0` | ✅ |
| `115:6.5` false `HTa` (`אַף`) | Noun `H639` *noses* (contrast `135:17.5`) | Rendered `a nose`/`noses` ×3 tiers; mis-tag documented | ✅ |
| Genuine `2fs` suffixes | `116:7` (`2×` `-āykî`), `116:19` (`-ēkî`) | Correctly addressed (`my soul` / `Jerusalem`) & noted | ✅ |
| `118:14` ↔ `EXO 15:2` sync | Word-for-word match ×3 tiers | Exact 100% match across `OAV`, `OLV`, `ODV` | ✅ |
| `115:4–8` ↔ `135:15–18` doublet | Harmonized lexical continuity | Exact 100% match on shared lines in `OLV` | ✅ |
| WLC `x-paseq` positions (`Ps.xml`) | `14` exact markers | **`6` OK + `8` FIXED → `14 / 14` exact** | ✅ |
| Direct Swete LXX (`00`/`01` CSVs) | `93` populated + `2` `LXX-B` blanks | **`93 / 93` verbatim in notes + `2 / 2` blanks confirmed** (`116:14→115:5`, `118:4→117:4`) | ✅ |
| Greek Unicode hygiene | NFC, `0` bare OXIA (`U+1F71..`, `U+0301`) | `0` OXIA / `0` non-NFC in all 7 JSONs & Swete 111–117 | ✅ |
| Quotes / Brackets / Markdown / `ODV` | Balanced curly, `0` ASCII, `0` `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` `ODV` `shall`/contractions, `0` doubled words | `0` violations across all 95 verses & notes | ✅ |
| DSS / Qumran bounds | Extant only | `0` DSS citations in B21 notes (0 fabricated/lacunose claims) | ✅ |

---

## 2. Itemized Surgical Edits Applied (`12` Edits Across `6` Chapters)

### A. Eight Incorrect WLC `x-paseq` Preceding-Word Citations Fixed (`sources/morphhb/wlc/Ps.xml`)

| # | Ref | Previous (Incorrect) Note | Corrected (Verified in `Ps.xml`) | Exact `Ps.xml` Context (`AFTER` \| `BEFORE`) |
|---:|---|---|---|---|
| 1 | `PSA 112:10` | `after רָשָׁע.` | **`after יִרְאֶה.`** | `('יִרְאֶ֨ה', '7200', 'HVqi3ms')` \| `וְ/כָעָ֗ס` |
| 2 | `PSA 113:4` | `after עַל.` | **`after גּוֹיִם.`** | `('גּוֹיִ֥ם', '1471 a', 'HNcmpa')` \| `יְהוָ֑ה` |
| 3 | `PSA 113:9` | `after שְׂמֵחָה.` | **`after מוֹשִׁיבִי.`** | `('מֽוֹשִׁיבִ֨י', '3427', 'HVhrmsc')` \| `עֲקֶ֬רֶת` |
| 4 | `PSA 115:18` | `after עוֹלָם.` | **`after וַאֲנַחְנוּ.`** | `('וַ/אֲנַ֤חְנוּ', 'c/587', 'HC/Pp1cp')` \| `נְבָ֘רֵ֤ךְ` |
| 5 | `PSA 116:1` | `after יְהוָה.` | **`after יִשְׁמַע.`** | `('יִשְׁמַ֥ע', '8085', 'HVqi3ms')` \| `יְהוָ֑ה` |
| 6 | `PSA 116:19` | `after יְרוּשָׁלִָם.` | **`after בְּחַצְרוֹת.`** | `('בְּ/חַצְר֤וֹת', 'b/2691 a', 'HR/Ncbpc')` \| `בֵּ֤ית` |
| 7 | `PSA 117:2` | `after לְעוֹלָם.` | **`after עָלֵינוּ.`** | `('עָלֵ֨י/נוּ', '5921 a', 'HR/Sp1cp')` \| `חַסְדּ֗/וֹ` |
| 8 | `PSA 118:15` | `after צַדִּיקִים.` | **`after קוֹל.`** | `('ק֤וֹל', '6963 a', 'HNcmsc')` \| `רִנָּ֬ה` |

*(The other `6` `x-paseq` notes verified exact against `Ps.xml`: `112:1` `יָהּ`, `112:9` `פִּזַּר`, `113:1` `יָהּ`, `115:7` `יְדֵיהֶם`, `116:3` `אֲפָפוּנִי`, `118:27` `אֵל`.)*

### B. Four Lexical, Frequency & Historical-Note Corrections

| # | Ref | File | Edit & Primary-Source Proof |
|---:|---|---|---|
| 9 | `PSA 117:1` | `ch_117.json` | Corrected `Rare Aramaizing masculine plural הָאֻמִּים` → **`Rare Aramaizing -îm plural form of the feminine noun אֻמָּה (‘the peoples/tribes,’ H523, occurring 3× in OT [Gen 25:16; Num 25:15; Ps 117:1], only here in Psalms)`** (verified in `BrownDriverBriggs.xml` `a.dx.ag`: `n.f. tribe, people`, WLC `morph=HTd/Ncfpa`, and 39-file WLC scan). Also sharpened the `Rom 15:11` note to explicitly flag the transposed word order and compound verb **`ἐπαινεσάτωσαν`** vs. Swete 116:1 **`αἰνεσάτωσαν`**, while retaining the full verbatim Swete 116:1 Greek quote. |
| 10 | `PSA 118:5` | `ch_118.json` | Corrected `the ONLY verse in the entire Hebrew Bible with two standalone occurrences of יָהּ` → **`the only verse in Psalms with two standalone occurrences of יָהּ (alongside Isa 38:11 in the Hebrew Bible)`**. Verified across all `39` WLC XML book files: **`Isa.38.11`** also prints two consecutive standalone `H3050` tokens (`יָ֔הּ יָ֖הּ`!). |
| 11 | `PSA 118:8` | `ch_118.json` | Corrected misleading attribution `By traditional Masoretic verse-count reckoning, MT 118:8 stands at the exact midpoint of the Christian Protestant Bible’s verses.` → **`In traditional English Protestant 66-book verse counting, Psalm 118:8 is famously cited as the center verse of the Christian Bible.`** (Masoretic counting applies to the Hebrew Tanakh only, not the Christian NT.) |
| 12 | `PSA 118:16` | `ch_118.json` | Sharpened BDB headword citation `(רָמַם I / רוּם H7426, ‘exalted, lifted high’)` → **`(BDB רָמֹם I / רוּם H7426, ‘exalted, lifted high’)`**, matching `BrownDriverBriggs.xml` `t.cz.aa` (`mod='I'`, `[רָמֹם] vb. be exalted`). |

*(No edits needed in `ch_114.json` — all 8 verses, Swete `113:1–8` merge mapping, shorter `LXX-B` `114:6`, `H3937` hapax, `H433` count, and BDB `אַיִל I`/`III` verified 100%.)*

---

## 3. Primary-Source Apparatus Audit Summary

### 3.1 Split / Merged Swete LXX Verification (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`)
- `MT 112:1–10` → `Swete 111:1–10` (`10/10` verbatim match)
- `MT 113:1–9` → `Swete 112:1–9` (`9/9` verbatim match; `Ἁλληλουιά` transfer noted)
- `MT 114:1–8` → **`Swete 113:1–8`** (`8/8` verbatim match; shorter `113:6` noted)
- `MT 115:1–18` → **`Swete 113:9–26`** (`18/18` verbatim match)
- `MT 116:1–9` → **`Swete 114:1–9`** (`9/9` verbatim match)
- `MT 116:10–19` → **`Swete 115:1–10`** (`9/9` verbatim match + **`116:14` = `Swete 115:5` confirmed genuine `LXX-B` blank**; shorter `115:8` noted)
- `MT 117:1–2` → `Swete 116:1–2` (`2/2` verbatim match)
- `MT 118:1–29` → `Swete 117:1–29` (`28/28` verbatim match + **`118:4` = `Swete 117:4` confirmed genuine `LXX-B` blank**; shorter `117:16` and expanded `117:28` noted)
- **Result:** `93 / 93` populated Greek strings match direct Swete CSV output byte-for-byte; `2 / 2` genuine `LXX-B` blanks verified; `0` reliance on corrupted `data/ot/PSA/ch_112..118.json` `lxx_text`.

### 3.2 BDB Roman-Numeral Homonym Verification (`BrownDriverBriggs.xml`)
All cited homonyms verified against `mod=`:
- `אַיִל I` (*ram*) / `III` (*leader; chief*) — `a.bx.af`, `a.bx.ah` (`114:4, 6`) ✅
- `אַף I` (*nostril, nose*) / `II` (*also*) — `a.em.ab`, `a.ex.aa` (`115:6`) ✅
- `דּוּמָה I` (*silence*) — `d.aw.ab` (`115:17`) ✅
- `הָגָה I` (*moan, utter*) — `e.aj.aa` (`115:7`) ✅
- `הָלַל II` (*praise*) / `I` (*shine*) — `e.bp.aa`, `e.bo.aa` (`112:1; 113:1, 3, 9; 115:17–18; 116:19; 117:1–2`) ✅
- `חֶבֶל I` (*cord*) — `h.af.ab` (`116:3`) ✅
- `חֶסֶד I` (*goodness, kindness*) — `h.ed.ab` (`115:1; 117:2; 118:1, 29`) ✅
- `חַי I` (*alive, living*) — `h.cd.ab` (`116:9`) ✅
- `חָנַן I` (*show favor*) / `II` (*be loathsome*) — `h.dz.aa`, `h.ea.aa` (`112:5`) ✅
- `חָצֵר I` (*enclosure, court*) / `II` (*village*) — `h.fa.ab`, `h.fb.ab` (`116:19`) ✅
- `כּוֹס I` (*cup*) / `II` (*owl*) — `k.aw.am`, `k.aw.an` (`116:13`) ✅
- `מָאַס I` (*reject*) / `II` (*flow*) — `m.af.aa`, `m.ag.aa` (`118:22`) ✅
- `מוּל II` (*circumcise / cut off*) — `m.az.aa` (`118:10`) ✅
- `מוּשׁ II` (*feel*) — `m.bd.aa` (`115:7`) ✅
- `עַיִן I` (*eye*) — `p.ck.aa` (`115:5; 116:8, 15; 118:23`) ✅
- `עָנָה I` (*answer*) / `II` (*be busied*) / `III` (*be afflicted*) — `p.dt.aa`, `p.du.aa`, `p.dv.aa` (`116:10; 118:5, 21`) ✅
- `צַר III` (*adversary, foe*) / `IV` (*flint*) — `r.ea.ab`, `r.eb.ab` (`112:8`) ✅
- `צָרָה I` (*straits, distress*) — `r.dz.ad` (`116:3`) ✅
- `שָׁבַח I` (*soothe*) / `II` (*laud, praise*) — `v.ap.aa`, `v.aq.aa` (`117:1`) ✅
- `רָמֹם I` (*be exalted*) — `t.cz.aa` (`118:16`, **fixed headword spelling**) ✅

### 3.3 WLC 39-Book Frequency & Hapax Verification (No K/Q Double Counts)
- `H3937` (`לֹעֵז`, `114:1`): **`1×` OT** (confirmed true OT hapax) ✅
- `H8408` (`תַּגְמוּלוֹהִי`, `116:12`): **`1×` OT** (confirmed true OT hapax) ✅
- `H1762` (`דֶּחִי`, `116:8`): **`2×` OT** (`Ps 56:14; 116:8`) ✅
- `H523` (`אֻמָּה`, `117:1`): **`3×` OT** (`Gen 25:16; Num 25:15; Ps 117:1`, only here in Psalms; **gender fixed to fem.**) ✅
- `H433` (`אֱלוֹהַּ`, `114:7`): **`59×` OT / `7×` PSA** (`18:32, 47; 50:22; 114:7; 139:19; 143:10; 145:1`) ✅
- `H2603 b` (`חָנַן II`, `112:5` note): **`1×` OT** (`Job 19:17`) ✅
- `H6862 d` (`צַר IV`, `112:8` note): **`1×` OT** (`Isa 5:28`) ✅
- `H3050` (`יָהּ`, `118:5` note): `Isa 38:11` also has `2×` standalone `יָהּ` (**note fixed**) ✅
- WLC `Ps.112.4` `n="c"` accentuation note: confirmed in `Ps.xml` (`We read one or more accents in L differently than BHS...`) ✅

### 3.4 New Testament Citations Verified Against `sources/SR/SR.tsv`
All cited NT texts match `SR.tsv` accurately:
- `2 Cor 9:9` (`112:9`), `2 Cor 4:13` (`116:10`), `Rom 3:4` (`116:11`), `Rev 11:18; 19:5` (`115:13`), `Rom 15:11` (`117:1`, sharpened note on order & `ἐπαινεσάτωσαν`), `Heb 13:6` (`118:6`), `2 Cor 6:9` (`118:18`), `Matt 21:42; Mark 12:10–11; Luke 20:17; Acts 4:11; 1 Pet 2:7` (`118:22–23`), `Matt 21:9; Mark 11:9–10; John 12:13` (`118:25`), `Matt 21:9; 23:39; Mark 11:9; Luke 13:35; 19:38; John 12:13` (`118:26`).

---

## 4. Post-Edit Validator Outputs

### `verify_wisdom.verify_range("PSA", range(112, 119))`
- `chapters: 7`, `verses: 95`, `poetry: 95`
- `h3068: 57`, `h3069: 0`, `h3050: 14`, `oav_yhwh: 57`, `olv_yahweh: 57`, `odv_yahweh: 57`, `sheol_ok: 1`, `kq_ok: 0`, `kq_total: 0`, `kq_pairs: 0`
- `auditor_ok: 0`
- `ISSUES (7)`: **ONLY** `PSA 112..118: missing auditor_model` (`0` other issues)
- `WARNINGS (0): []`, `INFO (0): []`

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)`
- `ch_112`: `errs=[], warns=[], auditor_model='', vv=10`
- `ch_113`: `errs=[], warns=[], auditor_model='', vv=9`
- `ch_114`: `errs=[], warns=[], auditor_model='', vv=8`
- `ch_115`: `errs=[], warns=[], auditor_model='', vv=18`
- `ch_116`: `errs=[], warns=[], auditor_model='', vv=19`
- `ch_117`: `errs=[], warns=[], auditor_model='', vv=2`
- `ch_118`: `errs=[], warns=[], auditor_model='', vv=29`

### Direct Swete & `x-paseq` Verification
- `x-paseq`: **`14 / 14 OK`**
- Swete LXX CSV quotes: **`SWETE BAD: 0`**, **`BLANKS: [(116, 14, 115, 5), (118, 4, 117, 4)]`**
