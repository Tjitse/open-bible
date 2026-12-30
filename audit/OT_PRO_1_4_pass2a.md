# Pass 2A Fidelity Audit Report — Proverbs (`PRO`) Chapters 1–4 (`B1` of 9)

- **Scope:** `PRO 1:1–4:27` (`4` chapters, `117` verses, `838` WLC/OSHB tokens)
- **Governance:** `CHARTER.md` (v2.0) & `data/ot/PRO/brief_PRO.md`
- **Primary Sources Checked:**
  - `sources/morphhb/wlc/Prov.xml` (and all 39 WLC XML files for OT frequency/hapax verification)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml`
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (book code `Pro`)
  - `sources/SR/SR.tsv` (NT quotation checks)
- **`auditor_model` Policy:** Left `""` across `ch_01.json`–`ch_04.json` (reserved for Pass 3 stamping).

---

## 1. Executive Summary

Overall translation fidelity across `PRO 1–4` (`OAV`/`OLV`/`ODV`) is exceptionally tight and disciplined, with exact divine-name locks, `Sheol` lock, `9/9` Ketiv/Qere compliance, `4/4` false-`Sp2fs` pausal `2ms` handling, verbatim Swete `Pro` and `SR.tsv` Greek quotes, clean poetry/prose lineation, and clean typography. Programmatic adversarial verification against `BrownDriverBriggs.xml`, all 39 WLC XML files, and manuscript-witness checks uncovered **14 surgical edits across 13 verses** (`ch_01.json`: `2`, `ch_02.json`: `0`, `ch_03.json`: `5`, `ch_04.json`: `7`):

- **1 false hapax legomenon claim** (`PRO 4:24`: `עִקְּשׁוּת`, `H6143`, occurs `2×` in OT — `Prov 4:24; 6:12`)
- **4 BDB Roman-numeral homonym swaps** (`PRO 1:25, 4:15`: `פָּרַע II` → **`III`**; `PRO 3:14`: `חָרוּץ IV` → **`V`**, `H2742d`; `PRO 3:24`: `עָרֵב II` → verb **`עָרַב III`**)
- **4 non-BDB (HALOT-style) Roman numerals removed** (`PRO 4:4, 4:11`: `יָרָה III` → **`יָרָה`** `H3384b`; `PRO 4:12`: `יָצַר II / צָרַר` → **`צָרַר I` (by-form `יָצַר`)**; `PRO 4:14`: `אָשַׁר I` → **`אָשַׁר`**)
- **1 Strong’s cognate misattribution** (`PRO 3:8`: `H8250` occurs only in `Prov 3:8; Hos 2:7`; `Ps 102:10` = `H8249` and `Job 21:24` = Pual verb `שָׁקָה`, `H8248`)
- **1 missing OSHB cross-reference** (`PRO 1:20`: `H2454` appears `5×` in WLC, incl. `14:1` `חַכְמוֹת` tagged `H2454` though functionally fem. pl. adj. of `H2450`)
- **1 LXX uncial attribution fix** (`PRO 3:12`: `παιδεύει` matches **Codex Alexandrinus [A]** and later witnesses, whereas **Vaticanus [B]** and original hand of **Sinaiticus [א]** read `ἐλέγχει`)
- **1 speaker attribution fix** (`PRO 4:1`: at `8:32` **Lady Wisdom**, not the father, addresses plural `בָנִים`)
- **1 minor `OLV` definiteness polish** (`PRO 3:12`: `the son` → `a son`, matching anarthrous `בֵּן`, `OAV` `a son`, and `ODV` `a cherished son`)

---

## 2. Hard Locks & Structural Verification (`PRO 1–4`)

| Gate | Target | Verified Result | Status |
|---|---|---|---|
| `H3068` (`יְהוָה`) | `13` (`1:7, 29; 2:5, 6; 3:5, 7, 9, 11, 12, 19, 26, 32, 33`) | `13` (`OAV` `YHWH` = `13`, `OLV` `Yahweh` = `13`, `ODV` `Yahweh` = `13`, `0` `LORD`) | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H410` (`3:27`) | Idiom *power of your hand* (not divine name) | Correctly rendered & noted | PASS |
| `H430` (`אֱלֹהִים`) | `3` in ch. 1–4 (`2:5, 17; 3:4`) | `3/3` (*God*) | PASS |
| `H7585` (`שְׁאוֹל` `Sheol`) | `1` (`1:12`), `0` `hell`/`grave` | `1/1/1` (`Sheol` in all 3 tiers; `0` `hell`/`grave`) | PASS |
| Masoretic *Ketiv/Qere* | `9/9` (`1:27; 2:7, 8; 3:15, 27, 28, 30, 34; 4:16`) | `9/9` `Qere` in primary tiers; `Ketiv`/`Qere` verbatim in notes | PASS |
| False `Sp2fs` (pausal `2ms`) | `4` (`2:1; 3:2, 28, 29`) | `4/4` rendered `2ms` and explicitly flagged in `exegetical_note` | PASS |
| False `Sp1cp` (`4:23` `מִמֶּנּוּ`) | `3ms` (*from it*, referring to heart) | Correctly rendered *from it* and flagged in `exegetical_note` | PASS |
| Prose vs. Poetry & Parity | `1:1` prose (`0` `\n`) + `116` poetic (`>= 2` lines, exact `\n` parity) | `1` prose + `116` poetic, `100%` line parity | PASS |
| DSS Bounds (`4Q102`) | `1:27–2:1` ONLY | Cited solely in `1:1` overview, `1:27–33`, and `2:1`; explicitly disclaimed elsewhere | PASS |
| Swete `LXX-B` Omissions | `1:16`, `4:7` | Both verified blank (`''`) in Swete CSV and accurately noted | PASS |
| Swete Additions `[1]`/`[2]` | `3:16[1]`, `3:22[1]`, `4:27[1–2]` | All `3` verified verbatim against `01-Swete_word_with_punctuations.csv` | PASS |
| Greek Hygiene | `0` bare OXIA, `0` stray `.` after `;`/`·` | `0` bare OXIA, `0` stray punctuation | PASS |
| Typography & Clean-Room | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` meta-language, `0` `->` | Clean across all `117` vv (multi-verse speeches `1:11–14`, `1:22–33`, `4:4–9` balanced across speech span) | PASS |
| Word Ratios | `[0.85, 4.20]` | All `351` tier strings inside `[0.85, 4.20]` | PASS |
| `auditor_model` | `""` (Pass 2A does not stamp) | `""` on `ch_01..04.json` | PASS |

---

## 3. Swete LXX CSV (`Pro`) & `SR.tsv` Verbatim Verification

All Greek quotations in `exegetical_note` across `PRO 1–4` were programmatically compared in NFC against `sources/LXX-Swete-1930/01-Swete_word_with_punctuations.csv` and `sources/SR/SR.tsv`:

- **Swete `Pro` exact matches verified:** `1:7` (double translation blending Ps 110:10), `1:9` (`στέφανον ... χαρίτων`, `κλοιὸν χρύσεον`), `1:12`, `1:14`, `1:15`, `1:16` (blank `''`), `1:17`, `1:18`, `1:20`, `1:21`, `1:22`, `1:23`, `1:24`, `1:25`, `1:27`, `1:29`, `1:30`, `1:31`, `1:32`, `1:33`, `2:2`, `2:4`, `2:5`, `2:6`, `2:7`, `2:8`, `2:9`, `2:10`, `2:11`, `2:12`, `2:15`, `2:16`, `2:17`, `2:18`, `2:19`, `2:20`, `2:22`, `3:1`, `3:2`, `3:3` (omits 3rd colon), `3:4`, `3:5`, `3:6`, `3:7`, `3:8`, `3:9`, `3:11`, `3:12`, `3:13`, `3:15` (4 clauses), `3:16[1]`, `3:17`, `3:18`, `3:20`, `3:21`, `3:22[1]`, `3:23`, `3:24`, `3:25`, `3:26`, `3:27`, `3:28`, `3:29`, `3:30`, `3:31`, `3:32`, `3:33`, `3:34`, `3:35`, `4:1`, `4:2`, `4:3`, `4:4`, `4:5` (omits opening 4-word Hebrew colon), `4:6`, `4:7` (blank `''`), `4:8`, `4:9`, `4:10`, `4:11`, `4:12`, `4:14`, `4:15`, `4:16` (omits final condition), `4:17`, `4:21`, `4:22`, `4:23`, `4:25`, `4:26`, `4:27[1–2]`.
- **`SR.tsv` NT parallels exact matches verified:**
  - `1:16` → `Rom 3:15` (`45003015`): `Ὀξεῖς οἱ πόδες αὐτῶν, ἐκχέαι αἷμα…`
  - `3:4` → `Luke 2:52` (`42002052`), `2 Cor 8:21` (`47008021`), `Rom 12:17` (`45012017`)
  - `3:7` → `Rom 12:16` (`45012016`): `Μὴ γίνεσθε φρόνιμοι παρʼ ἑαυτοῖς.`
  - `3:11–12` → `Heb 12:5–6` (`58012005–06`): `παιδεύει` vs. Swete `ἐλέγχει`
  - `3:34` → `Jas 4:6` (`59004006`) & `1 Pet 5:5` (`60005005`): `Ὁ Θεὸς ὑπερηφάνοις ἀντιτάσσεται, ταπεινοῖς δὲ δίδωσιν χάριν.`
  - `4:26` → `Heb 12:13` (`58012013`): `τροχιὰς ὀρθὰς ποιεῖτε τοῖς ποσὶν ὑμῶν`

*(Minor benign ellipses in Greek glosses — omitting postpositive `γὰρ`/`δὲ` in short lexical citations at `1:9`, `2:11`, `3:32`, `4:2`, and enclitic shift `συνκλεισθήσεται` for `συνκλεισθήσεταί σου` at `4:12` — remain accurate lexical citations and were left untouched.)*

---

## 4. Programmatic WLC Frequency & Hapax Verification

| Ref | Strong’s / Phrase | Claim Checked | WLC OT Count | PRO Count | Exact Locations / Status |
|---|---|---|---:|---:|---|
| `1:1` | `PRO` ch. 1 overview | `2` `H3068`, `1` `Sheol`, `1` K/Q, `1` LXX blank | — | — | Exact |
| `1:2` | `H4148` `מוּסָר` | `30×` in `PRO` | `50` | `30` | Exact |
| `1:6` | `H4426` `מְלִיצָה` | elsewhere only `Hab 2:6` | `2` | `1` | `Prov 1:6; Hab 2:6` — Exact |
| `1:7` | `H3374+H3068` | `14×` in `PRO` | — | `14` | Exact (`1:7,29; 2:5; 8:13; 9:10; 10:27; 14:26,27; 15:16,33; 16:6; 19:23; 22:4; 23:17`) |
| `1:9` | `H1621` `גַּרְגְּרוֹת` | only in `PRO` (`1:9; 3:3, 22; 6:21`) | `4` | `4` | Exact |
| `1:16` | `Isa 59:7` quote | verbatim Hebrew quote | — | — | Exact (`WLC Isa.59.7`) |
| `1:20` | `H2454` `חָכְמוֹת` | `9:1; 24:7; Ps 49:4` | `5` | `4` | **FIXED:** noted `14:1` (`חַכְמוֹת`, tagged `H2454` in OSHB) |
| `2:5` | `H430` `אֱלֹהִים` | `5×` in `PRO` (`2:5, 17; 3:4; 25:2; 30:9`) | — | `5` | Exact |
| `2:8` | `H2623` `חָסִיד` | sole occ. in `PRO` | `32` | `1` | Exact |
| `3:8` | `H7500` `רִפְאוּת` | hapax | `1` | `1` | Exact |
| `3:8` | `H8250` `שִׁקּוּי` | cf. `Ps 102:10; Job 21:24` | `2` | `1` | **FIXED:** `H8250` = `Prov 3:8; Hos 2:7`; `Ps 102:10` = `H8249`; `Job 21:24` = `H8248` |
| `3:10` | `H618` `אָסָם` | only `Deut 28:8` and here | `2` | `1` | Exact |
| `3:26` | `H3921` `לֶכֶד` | hapax | `1` | `1` | Exact |
| `3:32` | `H8441+H3068` | `11×` in `PRO` | — | `11` | Exact (`3:32; 11:1,20; 12:22; 15:8,9,26; 16:5; 17:15; 20:10,23`) |
| `4:1` | `H1121` pl. voc. `בָנִים` | `4:1; 5:7; 7:24; 8:32` | — | `4` voc. | **FIXED:** Lady Wisdom (not father) speaks at `8:32` |
| `4:9` | `H4042` `מָגַן` | elsewhere only `Gen 14:20; Hos 11:8` | `3` | `1` | Exact |
| `4:24` | `H6143` `עִקְּשׁוּת` | claimed hapax | **`2`** | **`2`** | **FIXED:** `Prov 4:24` & **`6:12`** (NOT hapax!) |
| `4:24` | `H3891` `לְזוּת` | hapax | `1` | `1` | Exact |

Also verified all `Strong’s` tags cited in `exegetical_note` against `Prov.xml` tokens (`0` mismatches; `H2617a` at `3:3` accurately distinguishes BDB `חֶסֶד I` from `H2617b`), and verified all `oleh-weyored` / `atnach` / `paseq` / `x-pe` accent notes (`1:11, 1:22, 1:23, 1:27, 3:3`).

---

## 5. Complete Itemized Edit Log (`14` Edits / `13` Verses)

| # | Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `PRO 1:20` | `exegetical_note` | `(H2454, recurring at 9:1; 24:7; Ps 49:4 [Eng. 49:3])` | `(H2454, recurring at 9:1; 24:7; Ps 49:4 [Eng. 49:3]; OSHB also tags construct חַכְמוֹת ‘wisest of [women]’ at 14:1 under H2454, though it functions there as a feminine plural adjective of H2450)` | WLC `Prov.xml` (`H2454` = `5×`) |
| 2 | `PRO 1:25` | `exegetical_note` | `פָּרַע II (H6544, ...)` | `פָּרַע III (H6544b, ...)` | `BrownDriverBriggs.xml` (`q.dh.aa`, `mod="III"`) |
| 3 | `PRO 3:8` | `exegetical_note` | `(‘refreshing drink, moistening, marrow-nourishment,’ H8250; cf. Ps 102:10 [Eng. 102:9]; Job 21:24)` | `(‘refreshing drink, moistening, marrow-nourishment,’ H8250, occurring elsewhere only at Hos 2:7; cf. variant H8249 at Ps 102:10 [Eng. 102:9] and cognate Pual verb שָׁקָה at Job 21:24)` | WLC OT scan (`H8250`/`H8249`/`H8248`) |
| 4 | `PRO 3:12` | `literary` | `as a father corrects the son in whom he delights.` | `as a father corrects a son in whom he delights.` | WLC anarthrous `בֵּן` parity with `OAV`/`ODV` |
| 5 | `PRO 3:12` | `exegetical_note` | `matching Codices Sinaiticus and Alexandrinus) in place of Vaticanus’s ἐλέγχει.` | `matching Codex Alexandrinus [A] and later LXX witnesses) in place of Vaticanus [B] and the original hand of Sinaiticus [א] (ἐλέγχει).` | Uncial witness check (`B`/`א*` = `ἐλέγχει`; `A` = `παιδεύει`; no stray `*`) |
| 6 | `PRO 3:14` | `exegetical_note` | `poetic חָרוּץ (‘fine gold,’ H2742 IV, ...)` | `poetic חָרוּץ (‘fine gold,’ BDB חָרוּץ V, H2742d, ...)` | `BrownDriverBriggs.xml` (`h.gd.ab`, `mod="V"`) |
| 7 | `PRO 3:24` | `exegetical_note` | `(עָרֵב II H6149, ‘sweet, pleasant,’ ...)` | `(Qal weqatal 3fs of verb עָרַב III, H6149, ‘be sweet, pleasant,’ ...)` | `BrownDriverBriggs.xml` (`p.fd.aa`, `mod="III"`) + OSHB `HVqq3fs` |
| 8 | `PRO 4:1` | `exegetical_note` | `Uniquely here (and at 5:7; 7:24; 8:32), the father addresses plural בָנִים` | `Uniquely in this corpus (4:1; 5:7; 7:24, and Lady Wisdom at 8:32), plural vocative בָנִים` | Literary context of `Prov 8:32` |
| 9 | `PRO 4:4` | `exegetical_note` | `יָרָה III (H3384, ...)` | `יָרָה (H3384b, ...)` | `BrownDriverBriggs.xml` (`j.di.aa`, single verb, no Roman numeral) |
| 10 | `PRO 4:11` | `exegetical_note` | `יָרָה III H3384` | `יָרָה H3384b` | `BrownDriverBriggs.xml` (`j.di.aa`) |
| 11 | `PRO 4:12` | `exegetical_note` | `יָצַר II / צָרַר H3334` | `צָרַר I, by-form יָצַר, H3334` | `BrownDriverBriggs.xml` (`r.dz.aa`, `mod="I"`) |
| 12 | `PRO 4:14` | `exegetical_note` | `אָשַׁר I (H833, ...)` | `אָשַׁר (H833, ...)` | `BrownDriverBriggs.xml` (`a.gj.aa`, single verb, no Roman numeral) |
| 13 | `PRO 4:15` | `exegetical_note` | `פָּרַע II H6544` | `פָּרַע III H6544b` | `BrownDriverBriggs.xml` (`q.dh.aa`, `mod="III"`) |
| 14 | `PRO 4:24` | `exegetical_note` | `built on two Hebrew hapax legomena: עִקְּשׁוּת (‘crookedness, twistedness,’ H6143, from עָקַשׁ) and לְזוּת` | `built on two rare Hebrew nouns: עִקְּשׁוּת (‘crookedness, twistedness,’ H6143, from עָקַשׁ, occurring elsewhere only at Prov 6:12) and the hapax legomenon לְזוּת` | WLC OT scan (`H6143` = `2×`: `Prov 4:24; 6:12`) |

*(Note: `ch_02.json` required `0` edits.)*

---

## 6. Post-Edit Verification Output

- `export_bible.audit_ot_chapter("PRO", ch, src, tr)`:
  - `ch 1`: `([], [])` (`auditor_model: ""`)
  - `ch 2`: `([], [])` (`auditor_model: ""`)
  - `ch 3`: `([], [])` (`auditor_model: ""`)
  - `ch 4`: `([], [])` (`auditor_model: ""`)
- `verify_wisdom.verify_range("PRO", range(1, 5))`:
  - `chapters: 4`, `verses: 117`, `warnings: []`, `info: []`
  - `h3068: 13`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 13`, `olv_yahweh: 13`, `odv_yahweh: 13`
  - `poetry: 116`, `sheol_ok: 1`, `kq_ok: 9`, `kq_total: 9`, `kq_pairs: 9`, `auditor_ok: 0`
  - `issues`: `['PRO 1: missing auditor_model', 'PRO 2: missing auditor_model', 'PRO 3: missing auditor_model', 'PRO 4: missing auditor_model']` (expected; Pass 3 stamps `auditor_model`).
- Typography scan: `0` ASCII `'`, `0` ASCII `"`, `0` `*`, `0` `_` across all 4 chapters.
