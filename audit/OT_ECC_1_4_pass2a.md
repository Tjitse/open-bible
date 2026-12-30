# Pass 2A Fidelity Audit — Ecclesiastes (`ECC`), Chapters 1–4

- **Scope:** `ECC 1–4` (`4` chapters, `83` verses, `1,106` WLC/OSHB tokens: ch. 1 = `18 vv / 215 tok`, ch. 2 = `26 vv / 381 tok`, ch. 3 = `22 vv / 273 tok`, ch. 4 = `17 vv / 237 tok`)
- **Governance:** `CHARTER.md` v2.0, `data\ot\ECC\brief_ECC.md`, `data\ot\glossary_wisdom.json`
- **Primary Sources Verified Against:**
  - `sources\morphhb\wlc\Eccl.xml` + all `39` OT WLC XML files (frequency/hapax verification)
  - `sources\HebrewLexicon\BrownDriverBriggs.xml` (Roman-numeral homonym verification)
  - `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (book code `Ecc`)
- **Auditor Stamp:** `auditor_model: ""` intentionally preserved on all 4 chapters (Pass 3 stamps `auditor_model`).

---

## 1. Hard-Lock & Hygiene Verification Summary

| Gate | Requirement | Verified Result |
|---|---|---|
| **ZERO-YHWH Hard Lock** | `H3068=0, H3069=0, H3050=0`; `0` `YHWH`/`Yahweh`/`Yah`/`LORD` | **PASS** (`0` in WLC & `0` in `OAV`/`OLV`/`ODV`/notes) |
| **`H430` (`אֱלֹהִים`)** | `12×` in `ECC 1–4` (`1+2+8+1`: `3` anarthrous, `9` articular), rendered `God` | **PASS** (`12/12` in all 3 tiers) |
| **`H1892` (`הֶבֶל`)** | `19×` in `ECC 1–4` (`6+8+1+4`), locked `vapor` / `fleeting vapor` | **PASS** (`4:7 ODV` tightened from `fleeting absurdity` → `as fleeting as vapor`) |
| **Other Leitworte** | `קֹהֶלֶת` (`H6953`), `יִתְרוֹן` (`H3504`), `עָמָל` (`H5999`), `רְעוּת/רַעְיוֹן רוּחַ` (`H7469`/`H7475`) | **PASS** across all 83 vv |
| **Ketiv/Qere (`2/2`)** | `4:8` (`עיניו`/`עֵינוֹ`), `4:17` (`רגליך`/`רַגְלְךָ`) — Qere in primary text, both cited in note | **PASS** (`kq_ok: 2/2`) |
| **Versification Shift** | `MT 4:17 = EV 5:1` (and `MT 5:1–19 = EV 5:2–20`) noted at `4:17` | **PASS** |
| **Poetry / Prose Lock** | `15` poetic (`1:4–11`, `3:2–8` at `4` lines/v, exact `\n` parity) + `68` prose (`0` `\n`) | **PASS** (`15/15` poetic, `68/68` prose) |
| **Swete LXX CSV (`Ecc`)** | All Greek quotes verified verbatim vs. `01-Swete_word_with_punctuations.csv`; `0` bare OXIA; `0` stray `.` after `;`/`·` | **PASS** (`0` word/spelling diffs; only editorial `ἐκκλησία` at `1:1` & `εὖ πράττειν` at `3:12`; `1:16–17`, `2:24–25`, `3:16`, `3:21` all confirmed exact) |
| **DSS Extant Bounds** | Cite Qumran ONLY inside `4Q110` (`4QQohᵇ`, `1:10–15`) | **PASS** (explicitly scoped to `1:10–15`; disclaimers only elsewhere) |
| **Word Ratios & Hygiene** | Ratios in `[0.85, 4.20]`; curly quotes; `0` ASCII quotes; `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`; `0` doubled words; `0` stray `*`/`_`; `0` meta-language; `0` ASCII `->` | **PASS** (100% clean) |

---

## 2. Itemized Surgical Edits Applied (`11` Edits across `ch_01.json`–`ch_04.json`)

Every edit below was verified directly against `BrownDriverBriggs.xml` and `sources/morphhb/wlc/Eccl.xml` (+ full 39-book WLC corpus).

| # | Ref | Field | Issue Found | Fix Applied | Source Evidence |
|---:|---|---|---|---|---|
| 1 | `ECC 1:13` | `exegetical_note` | Swapped BDB homonym numerals for `עָנָה` (`III` ↔ `II`) | `עָנָה II, H6031, ‘be busied/occupied with,’ carrying an undertone of עָנָה III ‘be afflicted/humbled’` | `BrownDriverBriggs.xml` `p.du.aa` (`עָנָה II` = *be occupied*, `p.du.ab` `עִנְיָן`), `p.dv.aa` (`עָנָה III` = *be afflicted*); `Eccl.xml` `l/6031 a` |
| 2 | `ECC 2:2` | `exegetical_note` | Non-BDB homonym `הָלַל III (H1984c)` (BDB has no `הָלַל III`) | `הָלַל II (H1984b; BDB groups ‘be boastful, rave/be mad’ in Qal/Poel/Poal alongside ‘praise’ in Piel under הָלַל II, cognate with הוֹלֵלוֹת in 1:17; 2:12—distinct from הָלַל I ‘shine’)` | `BrownDriverBriggs.xml` `e.bo.aa` (`I` = *shine*), `e.bp.aa` (`II` = *be boastful / Poal be mad / Pi. praise*); `Eccl.xml` `1984 b` |
| 3 | `ECC 2:10` | `exegetical_note` | Swapped/wrong BDB homonym numerals for `חֵלֶק` (`II` vs. `I` and `I` vs. `III`) | `חֵלֶק (ḥēleq I, H2506, ‘portion, allotted share’—distinct from homograph חֵלֶק III ‘smoothness’; חֵלֶק II is the proper name Heleq; 8 times in Ecclesiastes` | `BrownDriverBriggs.xml` `h.da.ab` (`I` = *portion*), `h.da.ac` (`II` = *Heleq*), `h.db.ab` (`III` = *smoothness*); `Eccl.xml` `2506 a` |
| 4 | `ECC 3:2` | `exegetical_note` | Spurious Roman numerals `עָקַר I` / `עָקַר II` (unnumbered in BDB) | `derives from עָקַר (H6131, Qal ‘uproot, pluck up’; Swete τοῦ ἐκτῖλαι), distinct from the Piel denominative עִקֵּר (‘hamstring’)` | `BrownDriverBriggs.xml` `p.ez.ac` (`[עָקַר]`), `p.ez.ad` (`עִקֵּר`); `Eccl.xml` `l/6131 a` |
| 5 | `ECC 3:10` | `exegetical_note` | Swapped BDB homonym numeral for `עָנָה` (`III` → `II`) | `לַעֲנוֹת (עָנָה II, H6031, ‘be busied/occupied with’` | `BrownDriverBriggs.xml` `p.du.aa` (`עָנָה II`); `Eccl.xml` `l/6031 a` |
| 6 | `ECC 4:1` | `exegetical_note` | Swapped BDB homonym numerals for `כֹּחַ` (`I` ↔ `II`) | `Hebrew כֹּחַ (H3581) is כֹּחַ II (‘power, force,’ Swete ἰσχύς—distinct from homograph כֹּחַ I ‘monitor lizard/chameleon’).` | `BrownDriverBriggs.xml` `k.bb.ae` (`I` = *lizard/chameleon*), `k.bd.ab` (`II` = *strength, power*); `Eccl.xml` `3581 b` |
| 7 | `ECC 4:2` | `exegetical_note` | Swapped BDB homonym numerals for `שָׁבַח` (`I` ↔ `II`) | `(from שָׁבַח II, H7623, ‘praise, congratulate, count fortunate’—distinct from homograph שָׁבַח I ‘still/soothe’` | `BrownDriverBriggs.xml` `v.ap.aa` (`I` = *soothe, still*), `v.aq.aa` (`II` = *laud, praise*); `Eccl.xml` `c/7623 b` |
| 8 | `ECC 4:6` | `exegetical_note` | Lemma vowel precision (`נָחַת` pausal; `נַחַת II` verb root is `נָחֵת` in BDB) | `נָחַת (pausal for נַחַת, H5183)` and `from נָחֵת` | `BrownDriverBriggs.xml` `n.by.ae` (`נַחַת I`), `n.cy.aa` (`[נָחֵת]`), `n.cy.ab` (`נַחַת II`); `Eccl.xml` `5183 a` |
| 9 | `ECC 4:7` | `dynamic` | `ODV` dropped concrete `vapor` *Leitwort* and added `another` (`another fleeting absurdity`) | `Once again I looked and saw something as fleeting as vapor under the sun:` | `Eccl 4:7` MT `הֶבֶל`; `glossary_wisdom.json` `H1892` lock |
| 10 | `ECC 4:12` | `exegetical_note` | Unqualified `only 3 times in OT` for `תָּקַף` (`H8630`) omitted `Eccl 6:10` Ketiv `שהתקיף` | `3 times in MT Qere: here, Job 14:20; 15:24, plus the Ketiv שהתקיף at 6:10` | `Eccl.xml` (`4:12` `8630`, `6:10` Ketiv `s/8630` / Qere `s/8623`), `Job.xml` (`14:20`, `15:24`) |
| 11 | `ECC 4:13` | `exegetical_note` | Clarified exact occurrence count for `מִסְכֵּן` (`H4542`) across 3 verses | `(4 times in 3 verses: 4:13; 9:15 [2×], 16; cf. Deut 8:9 מִסְכֵּנֻת)` | `Eccl.xml` (`4:13; 9:15 [2×]; 9:16`) |

---

## 3. Verified Numeric Frequency & Exclusivity Claims (All Confirmed Exact)

Checked programmatically against all `39` WLC XML files:
- `H6953` (`קֹהֶלֶת`): `7×` in `ECC` (`1:1, 2, 12; 7:27; 12:8, 9, 10`), `7×` OT
- `H1892` (`הֶבֶל`): `38×` in `30` vv in `ECC` (`19×` in ch. 1–4: `6+8+1+4`), `73×` OT
- `H3504` (`יִתְרוֹן`): `10×` OT, exclusive to `ECC`
- `H5999` (`עָמָל`): `22×` in `ECC`, `55×` OT
- `תַּחַת הַשָּׁמֶשׁ` (`H8478` + `H8121`): `29×` in `ECC`; `תַּחַת הַשָּׁמָיִם`: `3×` (`1:13; 2:3; 3:1`)
- `H5769` (`עוֹלָם`): `7×` in `ECC` (`1:4, 10; 2:16; 3:11, 14; 9:6; 12:5`)
- `H3528` (`כְּבָר`): `9×` OT, exclusive to `ECC`
- `H6045` (`עִנְיָן`): `8×` OT, exclusive to `ECC`
- `H7469` (`רְעוּת`): `7×` OT, exclusive to `ECC`
- `H2642` (`חֶסְרוֹן`): `1×` OT (hapax legomenon, `1:15`)
- `H7475` (`רַעְיוֹן`): `3×` OT (`1:17; 2:22; 4:16`), exclusive to `ECC`
- `Vqw` (`wayyiqtol`): `3×` in `ECC` (`1:17; 4:1; 4:7`)
- `H2090` (`זֹה`): `6×` in `ECC` (`2:2, 24; 5:15, 18; 7:23; 9:13`)
- `H6508` (`פַּרְדֵּס`): `3×` OT (`Neh 2:8; Eccl 2:5; Song 4:13`)
- `H7705` (`שִׁדָּה`): `2×` in `ECC 2:8` (single-verse hapax)
- `H637` (`אַף`): `1×` in `ECC` (`2:9`)
- `H2506` (`חֵלֶק`): `8×` in `ECC`
- `H3148` (`יוֹתֵר`): `7×` in `ECC` (`8×` OT)
- `H2976` (`יָאַשׁ` Piel): `1×` OT (`2:20`)
- `H3788` (`כִּשְׁרוֹן`): `3×` OT, exclusive to `ECC` (`2:21; 4:4; 5:10`)
- `H1933` (`הָוָה` Qal part.): `2×` OT (`Eccl 2:22; Neh 6:6`)
- `H2165` (`זְמָן`): `4×` OT (`Neh 2:6; Esth 9:27, 31; Eccl 3:1`)
- `H6256` (`עֵת`): `28×` across `3:2–8`
- `H5728` (`עֲדֶנָה`/`עֲדֶן`): `2×` OT (`4:2, 3`)
- `H337` (`אִי`): `2×` OT (`4:10; 10:16`)
- `H430` (`אֱלֹהִים`): `40×` in `ECC` (`32` articular, `8` anarthrous); ch. 3 = `6` articular + `2` anarthrous (`3:10, 13`)

> **Cross-Note:** In `brief_ECC.md` §5B, `עָנָה` was also listed as `עָנָה III` for *be occupied/afflicted*; actual BDB separates `עָנָה II` (*be occupied*, `p.du.aa`) from `עָנָה III` (*be afflicted*, `p.dv.aa`). Brief not modified (outside Pass 2A scope). Also note `ECC 3:11` in Swete CSV actually reads `σύμπαντα τὸν αἰῶνα` (which the JSON note cites accurately!).

---

## 4. Word-by-Word MT + OSHB Morph Audit Notes

All `83` verses (`1,106` tokens) were read side-by-side (`MT`, `tokens/strong/morph`, `OAV`, `OLV`, `ODV`). Aside from the `ECC 4:7 ODV` `vapor` polish above, **zero** tense/aspect, stem/voice, pronominal suffix, sg/pl, negation polarity, preposition, connector, omission, or addition defects were found across all three tiers. The two minor K/Q verses (`4:8`, `4:17`), the syntactic cruces (`1:5–6`, `1:16–17`, `2:12`, `2:24–25`, `3:11`, `3:15`, `3:17–18`, `3:21`, `4:14–16`), and the poetic lineation (`1:4–11`, `3:2–8` locked at `4` lines/v) are all faithfully represented and transparently annotated.

---

## 5. Post-Edit Automated Verifier Output

- `export_bible.audit_ot_chapter("ECC", ch, src, tr)` for `ch = 1..4`:
  - `ch 1: ([], [])`
  - `ch 2: ([], [])`
  - `ch 3: ([], [])`
  - `ch 4: ([], [])`
- `verify_wisdom.verify_range("ECC", range(1, 5))`:
  - `{'book': 'ECC', 'chapters': 4, 'verses': 83, 'issues': ['ECC 1: missing auditor_model', 'ECC 2: missing auditor_model', 'ECC 3: missing auditor_model', 'ECC 4: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 15, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}`
  - **`0` warnings**, **`0` non-auditor issues** (only the 4 expected `missing auditor_model` notices).
