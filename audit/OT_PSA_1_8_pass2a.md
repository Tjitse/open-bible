# Pass 2A Audit Report — Psalms (`PSA`) 1–8 (`B1`)

> **Scope:** Exegetical, Morphological, Lexical & Apparatus Fidelity Audit on `translations/ot/PSA/ch_01.json`–`ch_08.json` (`8` chapters, `88` MT verses, `720` non-*Ketiv* WLC tokens).
> **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`.
> **Status:** Complete — **`4` surgical edits applied** (`ch_02`, `ch_03`, `ch_05`, `ch_07`). `auditor_model: ""` preserved untouched on all `8` chapters (reserved for Pass 3).

---

## 1. Hard Locks & Verified Source Counts

| Metric | Required / Source | Verified Post-Edit | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `8` ch / `88` vv / `720` non-*Ketiv* tok (`Ps.xml`) | `8` / `88` / `720` | PASS |
| Prose superscriptions (`is_poetry: false`, `0` `\n`) | `6` (`3:1, 4:1, 5:1, 6:1, 7:1, 8:1`) | `6` (`0` `\n` each) | PASS |
| Poetic verses (`is_poetry: true`, exact line parity) | `82` (`l_oav == l_olv == l_odv >= 2`) | `82` (`0` mismatches) | PASS |
| `H3068` (`יְהֹוָה`) | `39` (`OAV: YHWH`, `OLV/ODV: Yahweh`, `0` `LORD`, incl. **`7:1` in heading**) | `39 / 39 / 39` (`0` `LORD`) | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (`שְׁאוֹל`) | `1/1` (`6:6` `Sheol` across all 3 tiers) | `1/1` | PASS |
| `H5542` (`סֶלָה`) | `6/6` (`3:3, 3:5, 3:9; 4:3, 4:5; 7:6` `Selah` on dedicated line across all 3 tiers) | `6/6` | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`5:9` `הושר`/`הַיְשַׁר`; `6:4` `ואת`/`וְאַתָּה`) — Qere in tiers, K & Q in notes | `2/2` | PASS |
| Per-chapter `H3068` claims in `v.1` notes | `1: 2` (`2,6`), `2: 3` (`2,7,11`), `3: 6` (`2,4,5,6,8,9`), `4: 5` (`4[2×],6,7,9`), `5: 5` (`2,4,7,9,13`), `6: 8` (`2,3[2×],4,5,9,10[2×]`), `7: 8` (`1,2,4,7,9[2×],18[2×]`), `8: 2` (`2,10`) | All `8` exact | PASS |
| `auditor_model` | Keep `""` on all `8` files | `""` on `ch 1–8` | PASS |
| Formatting gates | `0` ASCII quotes, `0` markdown `*_` backticks, `0` single `[...]` in `OLV`/`ODV`, balanced curly quotes | Clean (`2:7` opens / `2:9` closes multi-verse royal decree) | PASS |

---

## 2. Surgical Edits Applied (`4` Total)

| # | File / Ref | Field | Before → After | Primary-Source Verification |
|---:|---|---|---|---|
| 1 | `ch_02.json` · `PSA 2:11` | `exegetical_note` | `גִּיל H1523, 46× OT, 20× Psalms)` → **`גִּיל H1523, 44× OT, 19× Psalms)`** | WLC XML corpus count excluding `x-ketiv`: **`44` OT / `19` PSA** (`46`/`20` double-counted `x-ketiv` at **`Prov 23:24`** `יגול` and **`Ps 21:2`** `יגיל`). |
| 2 | `ch_03.json` · `PSA 3:7` | `exegetical_note` | `רְבָבָה H7233, 18× OT, 2× Psalms;` → **`רְבָבָה H7233, 16× OT, 2× Psalms;`** | WLC XML corpus count excluding `x-ketiv`: **`16` OT / `2` PSA** (`18` double-counted `x-ketiv` at **`1 Sam 21:12`** `ב/רבבת/ו` and **`1 Sam 29:5`** `ב/רבבת/ו`). |
| 3 | `ch_05.json` · `PSA 5:6` | `exegetical_note` | `distinct from הָלַל I ‘shine’ and Piel ‘praise’;` → **`distinct from הָלַל I ‘shine’ and from the Piel sense ‘praise’ within הָלַל II;`** | `BrownDriverBriggs.xml` (`e.bp.aa`, `mod="II"`): Qal *be boastful* and Piel *praise* both reside inside **`הָלַל II`** rather than separate homonyms. |
| 4 | `ch_07.json` · `PSA 7:8` | `exegetical_note` | `(Polel jussive תְּסוֹבְבֶךָּ, סָבַב H5437)` → **`(Poel jussive תְּסוֹבְבֶךָּ, סָבַב H5437)`** | Verified against **both** `Ps.xml` OSHB morphology (`HVmj3fs/Sp2ms`, `m` = **Poel**) and `BrownDriverBriggs.xml` (`o.ad.aa`: **`Po‛.`**). Contrasts with `כּוֹנֵן` in `7:10, 13; 8:4` (`HVoi`/`HVow`/`HVop` = Polel). |

---

## 3. Comprehensive Source Verification Summary

### 3.1 Word-by-Word Hebrew, OSHB Morphology & Cruces (`88` vv / `720` tok)
- **All `88` verses checked token-by-token** against `sources/morphhb/wlc/Ps.xml` alongside `OAV`, `OLV`, and `ODV`. Zero misparsed stems, number/gender/tense errors, dropped/added particles, or wrong Strong’s numbers in any main tier or note.
- **False `Sp2fs` pausal `2ms` tokens** (`5:11` `בָֽךְ`, `5:12` `בָ֡ךְ`, `6:6` `לָּֽךְ`): all `3` correctly rendered as masculine singular addressing God (explicitly noted at `5:11`).
- **OSHB `H2962` mis-tag verified (`PSA 5:6`):** `Ps.xml` tags `לְ/נֶ֣גֶד` as `l/2962` (`טֶרֶם`), whereas the lexical word is **`H5048` (`נֶגֶד`, ‘before’)**; `ch_05.json` already cites `H5048` accurately (no edit needed).
- **Strong’s cross-check:** Every `H`-code cited in `exegetical_note` across all `88` verses was verified against `Ps.xml`; the only codes outside their verse token set are intentional overview/comparative/homograph citations (`1:1 H1288`; `1:2 H3050, H3069`; `2:9 H7462`; `2:12 H1249, H1250`; `5:3 H7775`; `5:6 H5048`).
- **Key cruces verified sound:** `1:1` (gnomic qatals + descending progression), `2:7` (royal adoption formula + multi-verse quote opening), `2:9` (`רָעַע II` vs. LXX `רָעָה I` `ποιμανεῖς`), `2:12` (`נַשְּׁקוּ־בַר`, `בַּר I`/`II`/`III`, Swete `δράξασθε παιδείας`), `4:5` (`רִגְזוּ` vs. LXX `ὀργίζεσθε` / Eph `4:26`), `5:10` (distributive 3ms `בְּפִיהוּ` vs. 3mp suffixes), `7:1` (*Shiggaion* + `H3068` in heading), `7:5` (all `3` construals of `וָאֲחַלְּצָה`), `7:6` (hybrid Qal/Piel pointing `יִרַדֹּף`), `8:2` (crux `אֲשֶׁר תְּנָה`), `8:3` (`עֹז` vs. LXX `αἶνον`), `8:5–7` (MT `מֵאֱלֹהִים` ‘than God’ vs. LXX `παρ᾽ ἀγγέλους` / Heb `2:6–8`).

### 3.2 BDB Roman-Numeral Homonyms (`BrownDriverBriggs.xml`)
- All `32` explicit BDB Roman-numeral citations verified directly against `mod=` attributes in `BrownDriverBriggs.xml`: `נָבַל II` (`1:3`, verb `נָבֵל` = `n.ao.aa` `mod=''`), `צָלֵחַ II` (`1:3`), `נָסַךְ III` (`2:6`), `רָעַע II` / `רָעָה I` (`2:9`), `נָשַׁק I` / `בַּר I` / `בַּר II` / `בַּר III` / `בָּעַר I` (`2:12`), `צַר III` (`3:2`), `עָנָה I` (`3:5; 4:2`), `לְחִי I` (`3:8`), `נָצַח I` (`4:1`), `צַר II` / `חָנַן I` (`4:2`), `דָּמַם I` (`4:5`), `גּוּר I` (`5:5`), `הָלַל II` (**refined in Edit #3**, `5:6`), `חָלַק II` (`5:10`), `סָכַךְ I` (`5:12`), `צִנָּה III` (`5:13`), `חָנַן I` (`6:3`), `חָלַץ I` (`6:5; 7:5`), `צָרַר II` (`6:8`), `תְּחִנָּה I` (`6:10`), `חָבַל I` (`7:15`, confirmed `h.af.aa mod='I'` includes `Pi. writhe, twist, hence travail`!), `כָּרָה I` / `חָפַר I` (`7:16`), `עֶלְיוֹן II` (`7:18`), `הוֹד I` (`8:2`), `מָשַׁל III` (`8:7`), `אֶלֶף I` (`8:8`).

### 3.3 WLC Corpus Frequencies, `x-paseq` Markers & `n="c"` Notes
- All `55+` OT/Psalms frequency and hapax claims audited directly against all `39` WLC XML files (excluding `x-ketiv` duplicates) and `data/ot/ot_manifest.json` (`150` ch, `2,527` vv, `19,589` tok, `68` K/Q):
  - **2 errors found & fixed:** `H1523` (`2:11`: `46/20` → **`44/19`**) and `H7233` (`3:7`: `18/2` → **`16/2`**).
  - **All others exact**, including hapax/rare items (`H7283`, `H5155`, `H7773`, `H536`, `H1901`, `H7692`, `H6792`, `H8067`, `H6244`, `H1665`, `H8324`, `H1584`, `H7811` sole Hiphil, `H816` sole Hiphil, `H4529` `4× OT`, `H5329` `55×` in Psalm headings + `Hab 3:19`).
  - **Book/overview counts verified:** `H3068=687`, `H3069=8`, `H3050=43`, `H136=55`, `H6726=38`, `H4210=57`, `H5542=71` (`74` OT), `H2623=25`, `H2617=127`, `H7585=16`, `H5945=22`, `H8451=36`, `4` prose superscriptions holding `H3068` (`7:1, 18:1, 36:1, 102:1`).
  - **All `x-paseq` & `n="c"` citations verified exact against `Ps.xml`:** `1:1` (`paseq=1` + `n="c"`), `1:3, 1:5, 2:2, 2:12, 3:1, 3:8, 4:2, 5:2, 5:3, 5:5 [2×], 5:7, 5:9, 5:11, 6:7, 6:11, 7:6 [2×], 7:7, 7:10, 8:3`; `n="c"` accent notes at `1:1, 4:7, 5:4`.
  - **Cross-references verified:** `Dan 6:7, 12, 16` (`H7284` MT), `Exod 8:18; 9:4; 11:7; 33:16` (`H6395` MT), `Josh 14:8; Ps 6:7; 39:12; 147:18` (`H4529`), `Ps 6:8; 31:10, 11` (`H6244`).

### 3.4 Swete LXX (`Psa 1–8` CSV) & NT Citations (`SR.tsv`)
- **Swete LXX (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`):** Every Greek citation across `PSA 1–8` (plus `Swete 13:3` [MT `14:3`] referenced at `5:10`) verified verbatim (minor acute/grave citation-form accents only on standalone dictionary/clause forms `ψαλμός`, `κατάσχεσιν`, `ἐπὶ τὸ αὐτό`, `καρδίας καὶ νεφρούς`, lemma `ποιμαίνω`, and omitted `διάψαλμα` at `3:9`).
- **NT Citations (`sources/SR/SR.tsv`):** Verified verbatim for all `12` cited passages (`15` verses): `Acts 4:25`, `Acts 4:26`, `Acts 13:33`, `Heb 1:5`, `Heb 5:5`, `Rev 2:27`, `Rev 19:15`, `Eph 4:26`, `Rom 3:13`, `Matt 7:23`, `Luke 13:27`, `Matt 21:16`, `Heb 2:6`, `Heb 2:7`, `Heb 2:8`.

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(1, 9))`:**
  - `chapters: 8`, `verses: 88`, `h3068: 39`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 39`, `olv_yahweh: 39`, `odv_yahweh: 39`, `poetry: 82`, `sheol_ok: 1`, `kq_ok: 2/2`, `kq_pairs: 2`, `auditor_ok: 0`.
  - `warnings: []`, `info: []`.
  - `issues`: **ONLY** the `8` expected `PSA 1..8: missing auditor_model` notices.
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`ch 1..8`):**
  - `errs=[]`, `warns=[]`, `auditor_model=''` on **all `8` chapters**.
