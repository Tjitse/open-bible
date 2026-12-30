# Pass 2A Exegetical, Morphological, Lexical & Apparatus Audit — Psalms 55–61 (`B10`)

- **Scope:** `translations/ot/PSA/ch_55.json` through `ch_61.json` (`7` chapters, `103` MT verses, `856` non-Ketiv WLC tokens — **Book II, Elohistic Psalter**)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`
- **Primary Sources Verified Directly:** `sources/morphhb/wlc/Ps.xml` (plus all `40` WLC XML files for corpus counts, strictly excluding `x-ketiv`), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**`Swete Psa 54–60` = `MT 55–61`**, bypassing corrupted JSON `lxx_text`), `sources/SR/SR.tsv`
- **`auditor_model`:** Preserved untouched (`""`) across all `7` chapters (reserved for Pass 3)

---

## 1. Hard Locks & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `7` ch / `103` vv (`55`: 24, `56`: 14, `57`: 12, `58`: 12, `59`: 18, `60`: 14, `61`: 9) | `7` ch / `103` vv | PASS |
| Tokens | `856` WLC tokens | `55`: 193; `56`: 120; `57`: 106; `58`: 100; `59`: 156; `60`: 113; `61`: 68 → **`856 / 856`** | PASS |
| Prose / Poetry | `8` prose (`55:1, 56:1, 57:1, 58:1, 59:1, 60:1–2, 61:1`) / `95` poetic | `8` prose (`is_poetry: false`, `0` `\n`, `[EV heading]` tags, `60` 2-v heading with `-2` EV shift) / `95` poetic (exact `OAV == OLV == ODV >= 2` `\n` parity) | PASS |
| Elohistic Psalter `H430` | Kept as `God` | `39` tokens (`55`: 5, `56`: 9, `57`: 6, `58`: 2, `59`: 9, `60`: 5, `61`: 3); all rendered `God` (`55:1` and `57:1` apparatus counts corrected — see §3) | PASS (after edit) |
| `H3068` (`יְהוָה`) | `7` (`55`: 2, `56`: 1, `58`: 1, `59`: 3) | `OAV: 7 YHWH`, `OLV: 7 Yahweh`, `ODV: 7 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` (`H136 = 3` at `55:10; 57:10; 59:12`; `H410 = 2` at `55:20; 57:3`; `H433 = 0`) | PASS |
| `H7585` (*Sheol*) | `1` (`55:16` [`55:15`]) | **`1/1`** `Sheol` across all `3` tiers | PASS |
| `H5542` (*Selah*) | `8` (`6` verse-final + `2` mid-verse) | **`8/8`** across all `3` tiers: verse-final `\nSelah` at `55:8, 57:7, 59:6, 59:14, 60:6, 61:5`; mid-verse `\nSelah\n` at **`55:20`** (tok 6/13) and **`57:4`** (tok 6/10) | PASS |
| Ketiv/Qere | `6/6` (`55:16, 56:7, 58:8, 59:11, 59:16, 60:7`) | **`6/6`** *Qere* in main tiers; both *Ketiv* and *Qere* verbatim in `exegetical_note` (`55:16` `ישימות`/`יַשִּׁי מָוֶת`, `56:7` `יצפינו`/`יִצְפּוֹנוּ`, `58:8` `חצו`/`חִצָּיו`, `59:11` `חסדו`/`חַסְדִּי`, `59:16` `ינועון`/`יְנִיעוּן`, `60:7` `ועננו`/`וַעֲנֵנִי`) | PASS |
| False `Sp2fs` (pausal `2ms`) | `55:24, 56:13` | **`2/2`** masculine `you` addressing God (`בָּךְ` at `55:24`, `לָךְ` at `56:13`) with explicit grammatical note | PASS |
| `x-paseq` Citations | All WLC `x-paseq` markers in `Ps.xml` | **`25/25`** `x-paseq` verses accurately flagged in `exegetical_note` (`0` mismatches; `55:20, 55:24` accurately marked two paseqs) | PASS |
| WLC Non-KJV `<note>` Markers | `6` K/Q variants + `1` `n="1"` (`60:13` `עֶזְרָת`) | **`7/7`** accurately documented in `exegetical_note` | PASS |
| Swete LXX (`Psa 54–60`) | Direct CSV check (`MT ch - 1`), **`MT 55:6` = `Swete 54:6` blank**, NFC Greek, `0` bare OXIA | **`102/102`** populated Greek quotations match verbatim (`0` mismatches after parsing `60:1` inline prose); **`MT 55:6` = `Swete 54:6` confirmed genuine empty `LXX-B` omission** (slot `304314`); `0` bare OXIA, `100%` NFC | PASS |
| `SR.tsv` NT Citations | `1 Pet 5:7` (`55:23`), `Rom 8:31` (`56:10`), `Heb 13:6` (`56:12`), `John 8:12` (`56:14`) | All verified against `sources/SR/SR.tsv`; quoted Greek in `55:23` (`1 Pet 5:7`) matches verbatim (nomina sacra `˚` omitted cleanly) | PASS |
| `BDB` Homonyms | All Roman-numeral homonym citations checked vs `BrownDriverBriggs.xml` (`mod=`) | **`100%` exact** (`לוּן I/II`, `חוּשׁ I/II`, `נָשָׁא II`, `עָנָה I/III`, `חָנַן I/II`, `שָׁאַף I/II`, `לָחַם I/II`, `עָצַב I/II`, `גּוּר I/II/III`, `מָאַס I/II`, `מוּל II`, `מָלַל IV`, `סִיר I/II`, `נָצָה II/III`, `נָסַס II`, `עָטַף III/II`, plus `קֹשֶׁט` `s.du.ab`) | PASS |
| Hapax & Frequency Claims | Verified across all `40` WLC XML files (non-Ketiv) | All hapaxes and counts verified exact; `3` precision refinements applied (`55:3`, `55:15`, `55:20`) | PASS (after edit) |
| DSS Bounds | No unverified Qumran fragment citations | **`0`** unverified DSS citations across all `103` verses | PASS |
| Formatting Gates | Balanced curly quotes, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions, `0` `leprosy` | **`0`** violations across all `103` verses (multi-verse oracle quote `“` in `60:8` → `”` in `60:10` matches corpus convention at `50:7–15, 16–23`) | PASS |

---

## 2. Primary-Source Verification Highlights

- **Genuine `LXX-B` Blank Confirmed (`MT 55:6` = `Swete 54:6`):** `00-Swete_versification.csv` lines 13915–13917 show `['304302', 'Psa.54:5']`, `['304314', 'Psa.54:6']`, `['304315', 'Psa.54:7']` (single empty slot `304314` → `''`), confirming the apparatus note in `PSA 55:6`.
- **Swete Critical Marks Verified Exact:** Upstream Swete CSV editorial markers quoted in `59:14` (`⸆`), `60:6` (`⸂⸆⸃`), `60:10` (`⸂⸆⸃`), `60:13` (`⸆`), and `61:1` (`⸂⸆⸃`) match `01-Swete_word_with_punctuations.csv` verbatim.
- **OSHB Morphological Traps Verified Against `Ps.xml`:**
  - `57:10` (and parallel `108:4`): `<w lemma="1077" morph="HTn">בַּל</w><seg type="x-maqqef">־</seg><w lemma="3816" morph="HNcmpa">אֻמִּֽים</w>` — anomalous Codex L spacing mis-tagged `HTn` instead of `בַּלְאֻמִּים` (`בְּ` + `לְאֹם`, `H3816`), accurately documented.
  - `55:24` (`בָּךְ`) & `56:13` (`לָךְ`): tagged `HR/Sp2fs` in OSHB, correctly rendered masculine `you` and noted.
  - `59:10`: WLC `עֻזּוֹ` (`3ms`, `5797`) vs. `59:18` `עֻזִּי` (`1cs`) and Swete `58:10` `τὸ κράτος μου` — accurately handled (`OAV` transparent to MT, `OLV`/`ODV` vocative `O my Strength`).
  - `61:5`: WLC `סֶּלָה` (dagesh forte conjunctivum) confirmed verbatim.
- **Non-Ketiv Corpus Frequency Checks (`40` WLC XML files):**
  - `H7300` (`רוּד`): `4×` (`Gen 27:40` `תָּרִיד` Hiph.; `Jer 2:31` `רַדְנוּ` Qal; `Hos 12:1` `רָד` Qal; `Ps 55:3` `אָרִיד` Hiph.).
  - `H6125` (`עָקָה`): `1×` (`Ps 55:4`).
  - `H6427` (`פַּלָּצוּת`): `4×` (`Job 21:6; Ps 55:6; Isa 21:4; Ezek 7:18`).
  - `H4655` (`מִפְלָט`): `1×` (`Ps 55:9`).
  - `H5584` (`סָעָה`): `1×` (`Ps 55:9`).
  - `H7285` (`רֶגֶשׁ`/`רִגְשָׁה`): `2×` total — masculine `H7285a` `רֶגֶשׁ` `1×` (`Ps 55:15`, BDB `t.ax.ab`), feminine `H7285b` `רִגְשָׁה` `1×` (`Ps 64:3`, BDB `t.ax.ac`).
  - `H4260` (`מַחְמָאֹת`): `1×` (`Ps 55:22`).
  - `H6609` (`פְּתִחָה`): `1×` (`Ps 55:22`).
  - `H3053` (`יְהָב`): `1×` (`Ps 55:23`).
  - `H5112` (`נוֹד`/`נֹד`): `1×` (`Ps 56:9`, BDB `n.bu.ab`).
  - `H5612b` (`סִפְרָה`): `1×` (`Ps 56:9`, BDB `o.ck.ab`; feminine variant of `H5612`).
  - `H1762` (`דֶּחִי`): `2×` (`Ps 56:14; 116:8`).
  - `H4459` (`מַלְתְּעוֹת`): `1×` (`Ps 58:7`; metathetic variant `H4973` `מְתַלְּעוֹת` = `3×`: `Job 29:17; Joel 1:6; Prov 30:14`).
  - `H7642` (`שַׁבְּלוּל`): `1×` (`Ps 58:9`).
  - `H8557` (`תֶּמֶס`): `1×` (`Ps 58:9`).
  - `H6480` (`פָּצַם`): `1×` (`Ps 60:4`).
  - `H8653` (`תַּרְעֵלָה`): `3×` (`Ps 60:5; Isa 51:17, 22`).
- **OT Cross-References Verified Against WLC XML:** `2 Sam 8:13`, `1 Chr 18:12`, `Gen 20:13; 35:7`, `Josh 24:19`, `Jonah 2:1`, `Prov 20:28`, `Deut 22:1, 4`, `Isa 58:7`, `Ps 80:5, 20; 84:9`, `Ps 108:2–14` (full doublet parity with `57:8–12` and `60:7–14`), `Ps 116:8`, `Ps 118:6`.
- **Clean-Room Check & Literary Quality:** Zero commercial translation echoes detected. All three tiers maintain crisp distinction (`OAV` structural transparency, `OLV` dignified poetic cadence, `ODV` natural contemporary flow without `shall` or contractions).

---

## 3. Itemized Surgical Edits Applied (`8` Edits Across `4` Files)

All edits are strictly factual/apparatus refinements grounded directly in `Ps.xml`, `BrownDriverBriggs.xml`, `00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`, and all `40` WLC XML files. Zero changes were needed in `ch_56.json`, `ch_58.json`, or `ch_61.json`.

| # | Ref | Field | Issue Found | Fix Applied |
|---:|---|---|---|---|
| 1 | **`PSA 55:1`** | `exegetical_note` | **Wrong `אֱלֹהִים` count:** stated `6 occurrences of אֱלֹהִים`; actual `Ps.xml` `H430` count = **`5`** (`vv. 2, 15, 17, 20, 24`; `H410` `אֵל` = `1×` at `v. 20`) | Corrected to `5 occurrences of אֱלֹהִים (vv. 2, 15, 17, 20, 24)` |
| 2 | **`PSA 55:3`** | `exegetical_note` | Unverified claim `BDB cites this exact form`: `BrownDriverBriggs.xml` (`t.bi.aa`) summarizes `רוּד` without citing `אָרִיד` or `ψ 55:3` | Replaced with verified WLC corpus count: `occurring 4× OT: Gen 27:40; Jer 2:31; Hos 12:1; Ps 55:3` |
| 3 | **`PSA 55:15`** | `exegetical_note` | Called `H7285` `OT hapax legomenon רֶגֶשׁ` without noting feminine cognate `רִגְשָׁה` (`H7285b`) at `Ps 64:3` | Specified `masculine OT hapax legomenon רֶגֶשׁ` + `cf. feminine cognate רִגְשָׁה at Ps 64:3` |
| 4 | **`PSA 55:20`** | `exegetical_note` | Implied `H6031` belongs only to Piel `וִיעַנֵּם` without noting OSHB itself tags `וְיַעֲנֵם` as `H6031` (`Qal` of `עָנָה III`) while vocalization matches `עָנָה I` (`H6030`) | Clarified both `H6030` vocalization and `H6031` OSHB tagging + BDB `עָנָה III` (‘be bowed down;’ Piel `וִיעַנֵּם` ‘humble, afflict’) |
| 5 | **`PSA 57:1`** | `exegetical_note` | **Wrong `אֱלֹהִים` count:** stated `7 occurrences of אֱלֹהִים`; actual `Ps.xml` `H430` count = **`6`** (`vv. 2, 3, 4, 6, 8, 12`; `H410` `אֵל` = `1×` at `v. 3`) | Corrected to `6 occurrences of אֱלֹהִים [vv. 2, 3, 4, 6, 8, 12]` |
| 6 | **`PSA 59:12`** | `exegetical_note` | Minor Swete pronoun divergence omitted: `Swete 58:12` reads `1cs` `ὁ ὑπερασπιστής μου` (*my protector*) vs. MT `1cp` `מָגִנֵּנוּ` (*our shield*) | Added `; Swete reads 1cs ὁ ὑπερασπιστής μου ‘my protector’` |
| 7 | **`PSA 59:16`** | `exegetical_note` | Stem precision on `וַיָּלִינוּ`: WLC/OSHB tags `Qal` (`Vqw3mp`) on `3885 b` (`BDB לוּן II`), though BDB `לוּן II` (`l.ba.aa`) attests only `Niphal` and `Hiphil` | Added parenthetical note: `note OSHB tags Qal on H3885b, though BDB לוּן II attests only Niphal and Hiphil` |
| 8 | **`PSA 60:2`** | `exegetical_note` | `Swete 59:2` omits `Edom` before `τὴν φάραγγα τῶν ἁλῶν`; also clarified `2 Sam 8:13` MT reads `18,000 Arameans` (with Edom garrisons in `v. 14`) | Added `; omitting ‘Edom’` and clarified `18,000 Arameans [MT] in the Valley of Salt before garrisons are placed in Edom in v. 14` |

---

## 4. Post-Edit Automated Verification

- **`verify_wisdom.verify_range("PSA", range(55, 62))`:**
  - `chapters: 7, verses: 103, warnings: [], info: []`
  - `issues`: **ONLY the `7` expected `missing auditor_model` notices** (`PSA 55`–`PSA 61`); **`0` other errors or warnings**
  - `h3068: 7, h3069: 0, h3050: 0, oav_yhwh: 7, olv_yahweh: 7, odv_yahweh: 7, poetry: 95, sheol_ok: 1, kq_ok: 6, kq_total: 6, kq_pairs: 6, auditor_ok: 0`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 55`–`PSA 61`: **`errs=[] warns=[]`** on all `7` chapters; **`auditor_model=""`** confirmed untouched on all `7` chapters
- **Unicode & Quote Check:** `100%` NFC normalized, `0` bare OXIA, `0` straight ASCII quotes across all `4` fields of all `103` verses.
