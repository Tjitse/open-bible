# Pass 2A Fidelity Audit — Proverbs (`PRO`) Chapters 5–9 (`B2` of 9, Completing Prologue `1–9`)

- **Scope:** `PRO 5:1–9:18` (`5` chapters, `139` verses, `1,009` WLC/OSHB tokens)
- **Governance:** `CHARTER.md` v2.0, `data\ot\PRO\brief_PRO.md`, `data\ot\glossary_wisdom.json`
- **Primary Sources Verified Against:**
  - `sources/morphhb/wlc/Prov.xml` (+ full OT `sources/morphhb/wlc/*.xml` for frequency/hapax/cross-ref counts)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml`
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Pro` & `Wis`)
- **Pass 2A Policy:** Surgical source-verified edits applied directly to `translations/ot/PRO/ch_06.json`, `ch_07.json`, `ch_08.json` (`0` edits needed in `ch_05.json`, `ch_09.json`). **`auditor_model` intentionally left `""` on all 5 chapters** (reserved for Pass 3).

---

## 1. Quantitative Hard-Lock & Verification Summary

| Gate | Expected (`brief_PRO.md`) | Verified Result | Status |
|---|---:|---:|---|
| Chapters / Verses | `5` ch / `139` vv | `5` ch / `139` vv | PASS |
| Poetic Verses (`>= 2` lines, exact `\n` parity across `OAV`/`OLV`/`ODV`) | `139 / 139` | `139 / 139` | PASS |
| `H3068` (`יְהוָה` — `YHWH` / `Yahweh` / `Yahweh`) | `6 / 6 / 6` (`5:21; 6:16; 8:13, 22, 35; 9:10`) | `6 / 6 / 6`, `0` `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (`שְׁאוֹל` → `Sheol` across all 3 tiers) | `3 / 3` (`5:5, 7:27, 9:18`) | `3 / 3`, `0` `hell`/`grave` | PASS |
| `9:10` *fear of Yahweh* inclusio with `1:7` | Locked verbatim across tiers | Verified (`OAV` *fear of YHWH*, `OLV`/`ODV` *fear of Yahweh*) | PASS |
| Masoretic *Ketiv/Qere* (`Qere` in primary, both noted) | `4 / 4` (`6:14, 6:16, 8:17, 8:35`) | `4 / 4` (`4` pairs; `Qere` in primary tiers) | PASS |
| False `Sp2fs` pausal `2ms` (`6:22, 7:1, 9:12`) | Documented as `2ms` | `3 / 3` explicitly documented | PASS |
| OSHB false `Vqj2ms` (`6:25` `תִּקָּחֲךָ`) | `3fs` jussive | Correctly translated & documented | PASS |
| `PRO 9:2` `HTa` (`אַף`) | Genuine adverbial `HTa` (*also*) | Verified (`also`) | PASS |
| `PRO 8:22` (`קָנָנִי`) & `8:30` (`אָמוֹן`) cruces | Balanced & precise | Verified (incl. Arian–Nicene note, `Wis 7:22` fix) | PASS |
| `PRO 8:33` genuine `LXX-B` omission | Documented, blank `lxx_text` | Verified (1 of 9 genuine blanks) | PASS |
| Swete LXX CSV (`Pro`) Greek quote audit | Verbatim, `0` OXIA, `0` stray `.` | `108` Greek spans verified (`103` exact same `ch:v`, `2` explicit cross-verse `7:23`/`8:34`, `2` Hexaplaric `ἐκτήσατό με`/`ἐκτήσατο`, `1` `Wis 7:22` `τεχνῖτις`) | PASS |
| DSS extant bounds (`4Q103`: `7:9, 11` only) | Zero citations outside bounds | Verified across all `14` DSS mentions (`ch 5, 6, 8, 9` explicitly state none extant) | PASS |
| Typography & hygiene (`'`, `"`, `*`, `_`, `->`, `behold`, `shall`, contractions, `[...]` in `OLV`/`ODV`, doubled words, meta-language, word ratio `[0.85, 4.20]`) | `0` violations | `0` violations across all 3 tiers & notes | PASS |
| Double curly quote balance (`“`/`”`) | Balanced across each speech & chapter | `ch 5`: `1/1`, `ch 6`: `0/0`, `ch 7`: `3/3` (`OAV`) & `2/2` (`OLV`/`ODV`), `ch 8`: `1/1`, `ch 9`: `4/4` (100% balanced; per-verse flags are multi-verse direct speeches `5:12–14`, `7:14–20`, `8:4–36`, `9:5–6`) | PASS |
| `export_bible.audit_ot_chapter("PRO", ch, src, tr)` (`ch 5–9`) | `([], [])` × 5 | `([], [])` on all 5 chapters | PASS |
| `verify_wisdom.verify_range("PRO", range(5, 10))` | `0` warnings, `0` non-auditor issues | `0` warnings, `5` expected `missing auditor_model` notices only | PASS |

---

## 2. Itemized Surgical Edits Applied (`8` Edits Across `3` Files)

| # | Ref | File | Issue Category | Original Text | Revised Text | Source Verification |
|---:|---|---|---|---|---|---|
| 1 | `PRO 6:10` | `ch_06.json` | False hapax claim | `and hapax noun חִבֻּק (‘folding/clasping [of hands],’ H2264, from חָבַק ‘clasp’).` | `and noun חִבֻּק (‘folding/clasping [of hands],’ H2264, from חָבַק ‘clasp’; occurring 2× in the OT, here and in the parallel refrain at 24:33).` | WLC `sources/morphhb/wlc/`: `H2264` = **`2×` OT** (`Prov.6.10`, `Prov.24.33`). |
| 2 | `PRO 6:14` | `ch_06.json` | Imprecise K/Q wording | `recurring in identical Ketiv/Qere pairs across Proverbs at 18:19; 21:19; 23:29; 25:24; 26:21; 27:15);` | `recurring in parallel Ketiv/Qere pairs across Proverbs (writing plene מדונים in Ketiv; 18:19 with prefixed waw) at 18:19; 21:19; 23:29; 25:24; 26:21; 27:15);` | `data/ot/PRO/ch_06..27.json` & `Prov.xml`: `6:14` Ketiv = `מדנים` (defective); `18:19` = `ומדונים`; `21:19; 23:29; 25:24; 26:21; 27:15` = `מדונים` (plene). |
| 3 | `PRO 7:21` | `ch_07.json` | BDB homonym precision | `alongside חֵלֶק שְׂפָתֶיהָ (‘smoothness of her lips,’ H2506/H2509)` | `alongside חֵלֶק שְׂפָתֶיהָ (‘smoothness of her lips,’ H2506, BDB חֵלֶק II ‘smoothness’—a hapax homonym of חֵלֶק I ‘portion’)` | `BrownDriverBriggs.xml` (`h.db.ab`): `חֵ֫לֶק` II = *"smoothness, seductiveness of speech, only sg. cstr. Pr 7:21."* |
| 4 | `PRO 7:22` | `ch_07.json` | Swete LXX verse boundary | `By contrast, Swete LXX reads καὶ ὥσπερ κύων ἐπὶ δεσμούς, ἢ ὡς ἔλαφος (‘and like a dog to bonds, or like a stag...’ linking into v. 23)` | `By contrast, Swete LXX reads καὶ ὥσπερ κύων ἐπὶ δεσμούς, (continuing in v. 23: ἢ ὡς ἔλαφος, ‘and like a dog to bonds, or like a stag...’)` | `01-Swete_word_with_punctuations.csv`: `Pro.7:22` ends at `ἐπὶ δεσμούς,`; `Pro.7:23` opens with `ἢ ὡς ἔλαφος`. |
| 5 | `PRO 8:6` | `ch_08.json` | BDB vs. OSHB hapax clarification | `pairs with hapax construct מִפְתַּח שְׂפָתַי (‘the opening of my lips,’ H4669 + H8193)` | `pairs with BDB hapax construct מִפְתַּח שְׂפָתַי (‘the opening of my lips,’ H4669 + H8193; distinct from מַפְתֵּחַ ‘key,’ BDB H4668, though OSHB tags 1 Chr 9:27 under H4669)` | `BrownDriverBriggs.xml` (`q.ea.ai` = `Pr 8:6` only vs. `q.ea.aj` = `key`); `1Chr.xml` tags `1Chr.9.27` `הַמַּפְתֵּחַ` as `4669`. |
| 6 | `PRO 8:22` | `ch_08.json` | BDB XML citation placement | `Verb קָנָנִי (קָנָה H7069) carries a rich lexical range (BDB): across all 13 other occurrences in Proverbs...` | `Verb קָנָנִי (קָנָה H7069; BDB ‘get, acquire’) carries a rich lexical range: across all 13 other occurrences in Proverbs...` | `BrownDriverBriggs.xml` (`s.cb.aa`, p. 888) headlines `get, acquire` (`Qal 81: get, acquire, buy`); origin/procreation sense derives from parallel contexts (`Gen 4:1; 14:19; Deut 32:6`). |
| 7 | `PRO 8:23` | `ch_08.json` | BDB homonym numbering & `Ps 139:13` root | `נָסַךְ I (H5258, ‘pour out [libation/metal], install/anoint,’ echoing royal installation in Ps 2:6 נָסַכְתִּי מַלְכִּי; Swete LXX ἐθεμελίωσέν με, ‘founded/established me’) or נָסַךְ II (‘weave/knit together in the womb,’ cf. Ps 139:13 תְּסֻכֵּנִי, preparing for the birth imagery of vv. 24–25).` | `נָסַךְ III (H5258, BDB ‘set, install,’ echoing royal installation in Ps 2:6 נָסַכְתִּי מַלְכִּי; Swete LXX ἐθεμελίωσέν με, ‘founded/established me’), distinct from נָסַךְ I (‘pour out [libation/metal]’); or נָסַךְ II (H5259, ‘weave,’ compared by some commentators with cognate סָכַךְ ‘knit together’ in Ps 139:13 תְּסֻכֵּנִי and the birth imagery of vv. 24–25).` | `BrownDriverBriggs.xml`: `n.du.aa` = `נָסַךְ` I (*pour out*), `n.dv.aa` = `נָסַךְ` II (*weave*), `n.dw.aa` = `נָסַךְ` III (*set, install*, citing `Ps 2:6` & `Prov 8:23`). `Ps.xml` `Ps.139.13` tags `תְּסֻכֵּנִי` under `5526 c` (`סָכַךְ`). |
| 8 | `PRO 8:30` | `ch_08.json` | False Wisdom citation | `and Wis 7:21 τεχνῖτις ‘artisan’)` | `and Wis 7:22 τεχνῖτις ‘artisan,’ cf. 8:6)` | Swete CSV: `Wis.7:21` = `ὅσα τέ ἐστιν κρυπτὰ καὶ ἐμφανῆ ἔγνων·`; **`Wis.7:22`** = `ἡ γὰρ πάντων τεχνῖτις ἐδίδαξέν με σοφία.` (also `Wis.8:6`). |

---

## 3. Verified Numeric, Hapax, Rare-Word & Cross-Reference Audit (Clean — No Edit Needed)

| Ref | Lemma / Strong’s | Claim in Note | WLC / Swete Programmatic Count |
|---|---|---|---|
| `PRO 6:6` | `עָצֵל` (`H6102`) | `14 times in Proverbs` | **EXACT:** `14` OT / `14` `PRO` |
| `PRO 6:6` | `נְמָלָה` (`H5244`) | `recurring only at 30:25` | **EXACT:** `2` OT (`Prov 6:6; 30:25`) |
| `PRO 6:8` | `אָגַר` (`H103`) | `elsewhere only at Prov 10:5 and Deut 28:39` | **EXACT:** `3` OT (`Deut 28:39; Prov 6:8; 10:5`) |
| `PRO 6:19` | `פּוּחַ` (`H6315`) | `recurring at 14:5, 25; 19:5, 9` | **VERIFIED** (`14` OT, `7` `PRO`; all 4 cited are exact `עֵד` witness parallels) |
| `PRO 6:21` | `עָנַד` (`H6029`) | `elsewhere only at Job 31:36` | **EXACT:** `2` OT (`Job 31:36; Prov 6:21`) |
| `PRO 6:28` | `כָּוָה` (`H3554`) | `elsewhere only at Isa 43:2` | **EXACT:** `2` OT (`Isa 43:2; Prov 6:28`) |
| `PRO 7:6` | `אֶשְׁנָב` (`H822`) | `elsewhere only in Judg 5:28` | **EXACT:** `2` OT (`Judg 5:28; Prov 7:6`) |
| `PRO 7:8` | `שׁוּק` (`H7784`) | `only in Eccl 12:4–5; Song 3:2` | **EXACT:** `4` OT (`Eccl 12:4, 5; Prov 7:8; Song 3:2`) |
| `PRO 7:10` | `שִׁית` (`H7897`) | `elsewhere only Ps 73:6` | **EXACT:** `2` OT (`Prov 7:10; Ps 73:6`) |
| `PRO 7:16` | `חֲטֻבוֹת` (`H2405`) | `hapax` | **EXACT:** `1` OT (`Prov 7:16`) |
| `PRO 7:16` | `אֵטוּן` (`H330`) | `hapax` | **EXACT:** `1` OT (`Prov 7:16`) |
| `PRO 7:16` | `מַרְבַד` (`H4765`) | `recurs only ... in 31:22` | **EXACT:** `2` OT (`Prov 7:16; 31:22`) |
| `PRO 7:20` | `כֵּסֶא` (`H3677`) | `elsewhere only at Ps 81:4 [Eng. 81:3]` | **EXACT:** `2` OT (`Prov 7:20; Ps 81:4`) |
| `PRO 8:3` | `קֶרֶת` (`H7176`) | `recurring at 9:3, 14; 11:11; Job 29:7` | **EXACT:** `5` OT (`Job 29:7; Prov 8:3; 9:3, 14; 11:11`) |
| `PRO 8:4` | `אִישִׁים` (`H376`) | `elsewhere only at Ps 141:4; Isa 53:3` | **EXACT:** `3` OT (`Isa 53:3; Prov 8:4; Ps 141:4`) |
| `PRO 8:13` | `גֵּאָה` (`H1344`) | `hapax` | **EXACT:** `1` OT (`Prov 8:13`) |
| `PRO 8:18` | `עָתֵק` (`H6276`) | `hapax` | **EXACT:** `1` OT (`Prov 8:18`) |
| `PRO 8:22` | `קָנָה` (`H7069`) | `13 other occurrences in Proverbs` | **EXACT:** `14` `PRO` (`14 - 1 = 13`) |
| `PRO 8:35` | `פּוּק` (`H6329`) | `echoing 3:13 and recurring at 12:2; 18:22` | **EXACT:** `4` `PRO` (`3:13; 8:35; 12:2; 18:22`; `7` OT) |
| `PRO 9:13` | `כְּסִילוּת` (`H3687`) | `hapax` | **EXACT:** `1` OT (`Prov 9:13`) |
| `PRO 9:13` | `פְּתַיּוּת` (`H6615`) | `hapax` | **EXACT:** `1` OT (`Prov 9:13`) |
| `PRO 6:8[1–3]`, `6:11[1]`, `7:1[1]`, `8:21[1]`, `9:12[1–3]`, `9:18[1–3]` | Swete LXX bracketed additions | Exact Greek quotations | **100% VERBATIM** against `01-Swete_word_with_punctuations.csv` |

---

## 4. Word-by-Word Spot & Structural Notes (MT Fidelity — `PRO 5–9`)

- **No omissions, mistranslations, polarity inversions, or unjustified tier drift** were found across any of the `139` verses (`OAV`/`OLV`/`ODV`).
- `PRO 5:6` (`תֵדָע` consonantal `3fs`/`2ms` ambiguity), `5:16` (unmarked rhetorical question `יָפוּצוּ`), `5:19–20, 23` (threefold `שָׁגָה` arc), `6:3` (plural-form suffix `רֵעֶיךָ` for singular neighbor), `6:13` (defective `בְּעֵינָו`/`בְּרַגְלָו` without K/Q), `6:22` (`אֹתָךְ`), `6:25` (`תִּקָּחֲךָ` false `Vqj2ms` → `3fs`), `6:26` (`כִּכַּר לָחֶם` two readings), `7:1` (`אִתָּךְ`), `7:22` (`עֶכֶס` crux), `8:22` (`קָנָנִי`), `8:30` (`אָמוֹן`), `8:33` (`LXX-B` omission), `9:10` (`קְדֹשִׁים` intensive plural of majesty + `1:7` inclusio), `9:12` (`לָּךְ`), and `9:18` (`רְפָאִים` + `Sheol`) are all accurately rendered across `OAV`/`OLV`/`ODV` and transparently documented.
- Minor non-blocking stylistic observation for Pass 2B / Pass 3: in `PRO 5:19`, `ODV` renders `יַעֲלַת` (*ibex / mountain goat*) as `mountain gazelle` (whereas `6:5` renders `צְבִי` as `gazelle`); left untouched in Pass 2A as non-erroneous dynamic diction.

---

## 5. Final Verification Output

```text
=== EXPORT_BIBLE AUDIT ===
PRO 5: ([], []) | auditor_model=''
PRO 6: ([], []) | auditor_model=''
PRO 7: ([], []) | auditor_model=''
PRO 8: ([], []) | auditor_model=''
PRO 9: ([], []) | auditor_model=''

=== VERIFY_WISDOM ===
{'book': 'PRO', 'chapters': 5, 'verses': 139, 'issues': ['PRO 5: missing auditor_model', 'PRO 6: missing auditor_model', 'PRO 7: missing auditor_model', 'PRO 8: missing auditor_model', 'PRO 9: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 6, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 6, 'olv_yahweh': 6, 'odv_yahweh': 6, 'poetry': 139, 'sheol_ok': 3, 'kq_ok': 4, 'kq_total': 4, 'kq_pairs': 4, 'auditor_ok': 0}
```

**Pass 2A Verdict:** **PASS** (ready for Pass 2B Poetic/Originality/Back-Translation & Pass 3 `auditor_model` sign-off).
