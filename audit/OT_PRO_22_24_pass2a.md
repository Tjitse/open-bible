# Pass 2A Audit Report — Proverbs (`PRO`) Chapters 22–24

> **Scope:** Exegetical, Morphological, Lexical & Apparatus Fidelity Audit (`ch_22.json`–`ch_24.json`, `98` verses)
> **Charter:** `CHARTER.md` (v2.0) — clean-room sources only (`sources/morphhb/wlc/Prov.xml` + full 39-book WLC XML corpus, `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml`, `sources/LXX-Swete-1930/` CSVs, `sources/SR/SR.tsv`, `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`)
> **Constraint:** `auditor_model` remains `""` across all three chapters (Pass 3 stamps it).

---

## 1. Summary Metrics & Verified Ground Truth

| Check | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / Verses / Poetic | `3` / `98` / `98` | `3` / `98` / `98` (`0` line-parity errors) | PASS |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `9` / `9` / `9` | `9` / `9` / `9` (`22:2, 4, 12, 14, 19, 23; 23:17; 24:18, 21`); `0` `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (`Sheol`) | `1` (`23:14`) | `1` (`23:14`, 7th of 9 in `PRO`, transliterated in all 3 tiers) | PASS |
| Masoretic *Ketiv/Qere* | `14v / 18p` | `14v / 18p` (`22:3, 8, 11, 14, 20, 25; 23:5×2, 6, 24×4, 26, 29, 31; 24:1, 17`), Qere in all 3 tiers + documented | PASS |
| False `Sp2fs` OSHB tags corrected in notes | `4 / 4` | `4 / 4` (`23:7` `לָךְ` & `עִמָּךְ`; `23:11` `אִתָּךְ`; `24:27` `לָךְ` — all pausal `2ms`) | PASS |
| BDB Roman-numeral homonyms (`BrownDriverBriggs.xml`) | `25` refs checked | `25 / 25` Roman numerals verified (`לָוָה II`, `קָצַר II`, `שָׁלִישׁ III`, `רָעָה II`, `אָלַף I`, `עָרַב II`, `סוּג I`, `לָחַם II`, `עוּף I`, `שָׁעַר II`, `גָּאַל I`, `זָלַל II`, `צַר I`, `כּוֹס I`, `פָּרַשׁ II`, `כֹּחַ II`, `נָוֶה I`, `שָׁנָה I`, `נָכַר I`, `נָקַב II`, `נָשַׁק I`, etc.) | PASS |
| `יִרְאַת יְהוָה` (`H3374 + H3068`) | `14×` in `PRO` | `14×` verified (`22:4` = #13, `23:17` = #14) | PASS |
| DSS / Qumran bounds | `0` extant | `0` false DSS citations in chs. 22–24 (`4Q102`/`4Q103` bounds respected) | PASS |
| Masoretic `x-pe` / `x-samekh` | `Prov.xml` | Verified: `21:30[pe]`, `22:21[pe]`, `22:29[pe]`, `23:5[pe]`, `24:14[pe]`, `24:22[samekh]`, `24:27[pe]`, `24:34[pe]` | PASS |
| Swete `Pro` CSV alignment & Greek quotes | Direct CSV | `0` Greek-quote mismatches across all `98` vv; `Pro.22:6` & `Pro.23:23` blank confirmed; `Pro.22:8[1]`, `9[1]`, `14[1]`, `24:22[1–5]` confirmed; `MT 24:23–34` = `Swete Pro.24:38–49` verified | PASS |
| Displaced `ch_24.json[24–34]` `lxx_text` guard | `0` bleed-through | Confirmed `ch_24.json[24–34]` holds `MT 30:1–11` (Agur); `11/11` primary-tier verses (`OAV`/`OLV`/`ODV`) translate pure MT `24:24–34` | PASS |
| NT citations (`sources/SR/SR.tsv`) | `4 / 4` | `2 Cor 9:7` (`22:8[1]`), `Rom 2:6` (`24:12`), `1 Pet 2:17` (`24:21`), `Rom 12:17` (`24:29`) — exact Greek verified | PASS |
| Corpus frequency counts & hapax claims | Full WLC XML | Verified against all 39 WLC XML files (1 minor clarification applied at `23:20` for `Deut 21:20` `H5435` vs `H5433`) | PASS (1 edit) |
| Glossary locks & typography | Charter v2.0 | `0` ASCII quotes, `0` unbalanced quote pairs, `0` stray markdown italics, `0` single `[...]` in `OLV`/`ODV`, `0` `behold`/`shall`/contractions in `OLV`/`ODV` | PASS |
| `auditor_model` | `""` on all 3 | `""` on `ch_22.json`, `ch_23.json`, `ch_24.json` | PASS |

---

## 2. Itemized Surgical Edits Applied (`12` Total: `ch_22`: `1`, `ch_23`: `4`, `ch_24`: `7`)

All edits are strictly inside `exegetical_note`; **zero primary-tier (`OAV`/`OLV`/`ODV`) defects were found**.

### `ch_22.json` (`1` edit)
1. **`PRO 22:21`** *(BDB/Strong’s precision)* — Clarified `קֹשְׁטְ` (`H7189b`, Aramaic cognate `קְשֹׁט` *truth*, `Dan 2:47; 4:34`) occurs strictly once in BDB, whereas Strong’s `H7189` also groups `Ps 60:6` [Eng. `60:4`] (`H7189a`), which BDB separates as homograph `קֹ֫שֶׁט` (*bow*).

### `ch_23.json` (`4` edits)
2. **`PRO 23:7`** *(factual `paseq` error)* — Corrected `"paseq after כֶּן־הוּא"` → **`"paseq after כִּי"`** (verified in `Prov.xml`: `כִּ֤י [x-paseq] כְּמוֹ...`; also `כֶּן הוּא` has no maqqef).
3. **`PRO 23:20`** *(OSHB mistag precision)* — Clarified `סָבָא` (`H5433`) occurs in `5` verses tagged `H5433` across the OT (`6` lexically counting `Deut 21:20`, where OSHB mis-tags participle `וְסֹבֵא` [`Vqrmsa`] under noun `H5435`).
4. **`PRO 23:24`** *(OSHB tag/gloss precision)* — Clarified pair (1) `גול`/`גִּיל`: WLC/OSHB tags noun `H1524a` (*rejoicing*) on verb `Vqa` (`H1523`), and the *automated OSHB gloss* conflates homograph `גִּיל II` (*circle; age*).
5. **`PRO 23:29`** *(factual `paseq` error)* — Corrected `"paseq after לְמִי in colon 4"` → **`"paseq after מִדְיָנִים [K: מדונים] in colon 3"`** (verified in `Prov.xml`: `K:מדונים [x-paseq] לְ/מִ֥י שִׂ֗יחַ`).

### `ch_24.json` (`7` edits)
6. **`PRO 24:12`** *(factual `paseq` error)* — Corrected `"paseq after הוּא in colon 2"` → **`"paseq after לִבּוֹת before הוּא in colon 2"`** (verified in `Prov.xml`: `לִבּ֨וֹת [x-paseq] הֽוּא`).
7. **`PRO 24:14`** *(Hebrew quote precision)* — Corrected `"identical future-hope assurance of 23:18 (וְיֵשׁ אַחֲרִית...)"` → **`"nearly identical future-hope assurance of 23:18 (יֵשׁ אַחֲרִית וְתִקְוָתְךָ לֹא תִכָּרֵת; here prefixed with apodotic waw, וְיֵשׁ)"`**.
8. **`PRO 24:16`** *(factual `paseq` error)* — Corrected `"paseq after כִּי"` → **`"paseq after שֶׁבַע"`** (verified in `Prov.xml`: `כִּ֤י שֶׁ֨בַע [x-paseq] יִפּ֣וֹל`).
9. **`PRO 24:24`** *(factual `paseq` error + OSHB sub-tag note)* — Corrected `"paseq after אָתָּה"` → **`"paseq after אֹמֵר"`** (verified in `Prov.xml`: `אֹ֤מֵ֨ר [x-paseq] לְ/רָשָׁע֮`), and noted WLC/OSHB mis-tags sub-lemma `5344a` (*pierce*) on `יִקְּבֻהוּ` (`נָקַב II` *curse*, `5344b`).
10. **`PRO 24:27`** *(factual `paseq` error)* — Corrected `"revia on מְלַאכְתֶּךָ, paseq after אַחַר"` → **`"paseq after בַּחוּץ, revia on מְלַאכְתֶּךָ"`** (verified in `Prov.xml`: `בַּ/ח֨וּץ [x-paseq] מְלַאכְתֶּ֗/ךָ`; `אַחַר` carries `revia`, not `paseq`).
11. **`PRO 24:31`** *(factual `paseq` error)* — Corrected `"paseq after וְהִנֵּה"` → **`"paseq after כֻלּוֹ"`** (verified in `Prov.xml`: `וְ/הִנֵּ֨ה עָ֘לָ֤ה כֻלּ֨/וֹ [x-paseq] קִמְּשֹׂנִ֗ים`).
12. **`PRO 24:33`** *(cantillation precision)* — Sharpened `"paseq on the third מְעַט"` → **`"shalshelet + paseq [shalshelet gedolah] on the third מְעַט"`** (verified `מְעַ֓ט [x-paseq]`).

---

## 3. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PRO", range(22, 25))`:**
  - `chapters: 3`, `verses: 98`, `poetry: 98`, `h3068: 9`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 9`, `olv_yahweh: 9`, `odv_yahweh: 9`, `sheol_ok: 1`, `kq_ok: 14`, `kq_total: 14`, `kq_pairs: 18`, `auditor_ok: 0`
  - `warnings: []`, `info: []`
  - `issues: ['PRO 22: missing auditor_model', 'PRO 23: missing auditor_model', 'PRO 24: missing auditor_model']` *(only the 3 expected Pass 3 notices)*
- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)`:**
  - `ch 22`: `([], [])`, `auditor_model=''`
  - `ch 23`: `([], [])`, `auditor_model=''`
  - `ch 24`: `([], [])`, `auditor_model=''`
