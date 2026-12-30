# Pass 2A Fidelity & Lexical Audit Report — Deuteronomy 31–32 (`DEU 31–32`)

- **Scope:** `DEU 31–32` (`82` verses: `30` prose in ch. 31; `43` poetic + `9` prose in ch. 32; `1,168` WLC/OSHB tokens: `553` in ch. 31, `615` in ch. 32).
- **Files Audited & Surgically Edited:**
  - `json/ot/DEU/ch_31.json` (`auditor_model` left strictly `""`)
  - `json/ot/DEU/ch_32.json` (`auditor_model` left strictly `""`)
- **Governance:** `CHARTER.md` v2.0, `data\ot\DEU\brief_27_34.md`, and `data\ot\glossary_pentateuch.json` (`146` locked entries; `49` active in `DEU 31–32`, unmodified).
- **Pass 2A Verdict:** **PASS — `0 errors, 0 warnings`** on both chapters after **8 surgical edits** (`2` in `ch_31.json`, `6` in `ch_32.json`).

---

## 1. Quantitative & Hard-Lock Verification Matrix

| Gate | `DEU 31` | `DEU 32` | Status |
| :--- | :---: | :---: | :---: |
| Verses / WLC Tokens | `30` vv / `553` tok | `52` vv / `615` tok | PASS |
| `H3068` (`יהוה`: `src / OAV / OLV / ODV`) | **`19 / 19 / 19 / 19`** | **`9 / 9 / 9 / 9`** | PASS |
| `H3069 / H3050 / H136 / H113` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | PASS |
| All-caps `LORD` in `OAV`/`OLV`/`ODV` | `0` | `0` | PASS |
| `H430` (`אֱלֹהִים`) | `10×` (`7×` God; `3×` lowercase `gods`: `31:16, 18, 20`) | `4×` (`1×` God: `32:3`; `3×` lowercase `gods`/`god`: `32:17, 37, 39`) | PASS |
| `H410` (`אֵל`) | `0` | `4×` (`2×` God: `32:4, 18`; `2×` lowercase `god`: `32:12, 21`) | PASS |
| `H433` (`אֱלוֹהַ`, sole `2×` in Torah) | `0` | `2×` (`32:15, 17` = `God`) | PASS |
| `H5945` (`עֶלְיוֹן`) | `0` | `1×` (`32:8` = `Most High`) | PASS |
| `H6697` (`צוּר`, `8×` in ch. 32) | `0` | `5×` `Rock` (`32:4, 15, 18, 30, 31a`), `2×` `rock` (`32:31b, 37`), `1×` literal `flinty rock` / `flint of rock` (`32:13`) | PASS |
| `H7585` (`שְׁאוֹל` hard lock) | `0` | **`32:22` = `Sheol` (`3/3` tiers; `0` `hell`/`grave`)** | PASS |
| *Ketiv/Qere* hard lock | `0` pairs | **`32:13`: primary tiers follow *Qere* `בָּמֳתֵי`; note cites both `Ketiv` (`במותי`) and `Qere` (`בָּמֳתֵי`)** | PASS |
| Poetic / Prose Bounds & Line-Count Parity | `0` poetic / `30` prose (`0` `\n`) | **`43/43` poetic (`32:1–43`, `OAV = OLV = ODV` matching `brief_27_34.md` §3.1, incl. `32:39` pentacolon `5/5/5` & `32:43` MT tetracolon `4/4/4`) + `9` prose (`32:44–52`, `0` `\n`)** | PASS |
| `Sp2fs` pausal `2ms` overrides | `3×` (`31:6#13, 31:8#7, 31:23#22` = `2ms`) | `1×` (`32:7#13` = `2ms`) | PASS |
| `auditor_model` | `""` | `""` | PASS |
| Straight ASCII quotes (`"`/`'`) | `0` | `0` | PASS |
| `export_bible.check_curly_balance` | `[] / [] / []` | `[] / [] / []` | PASS |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall` / contractions in `ODV` | `0 / 0` | `0 / 0` | PASS |
| Markdown `*` / `_` in `exegetical_note` | `0` | `0` | PASS |
| Word-count ratios (`[0.85, 4.20]`) | `[1.11, 2.73]` | `[1.00, 3.75]` | PASS |
| `export_bible.audit_ot_chapter` | **`([], [])`** (`0` errors, `0` warnings) | **`([], [])`** (`0` errors, `0` warnings) | PASS |

Note on `ch_32` curly-quote counts: raw counts show `‘=3 ’=4` in `OLV`/`ODV` due to the single possessive apostrophe `Yahweh’s` at `32:9` (verified balanced by `export_bible.check_curly_balance` returning `[]` on all three tiers).

---

## 2. Itemized Surgical Edits Applied (`8` Total)

| # | Ref | Field | Before | After | Source Basis / Justification |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **1** | `DEU 31:20` | `analytical` | `and spurn [despise] me and break [annul] my covenant.` | `and spurn [despise] me and [it will] break [annul] my covenant.` | MT `וְהֵפֵר` reverts from 3cp (`וַעֲבָדוּם`, `וְנִאֲצוּנִי`) back to collective 3ms (`it`); analytical bracket preserves exact Hebrew verb-number tracking. |
| **2** | `DEU 31:20` | `exegetical_note` | `serving them (וַעֲבָדוּם, shifting from collective 3ms to 3cp; omitted by Swete LXX)` | `serving them (וַעֲבָדוּם, shifting from collective 3ms to 3cp alongside וְנִאֲצוּנִי before reverting to 3ms at וְהֵפֵר; וַעֲבָדוּם omitted by Swete LXX)` | Precision on the complete 3ms → 3cp → 3ms sequence and clarifying specifically which clause Swete LXX omits. |
| **3** | `DEU 32:2` | `literary` | `and like downpours upon green plants.` | `and like rich showers upon green plants.` | `רְבִיבִים` (`H7241`, BDB *copious showers*) conveys life-giving, nourishing rain parallel to dew and gentle showers (`שְׂעִירִם`); `downpours` over-intensified the imagery toward a storm, while `rich showers` maintains crisp distinction from `OAV` (`copious-showers`) and `ODV` (`abundant rain`). |
| **4** | `DEU 32:9` | `dynamic` | `Jacob is his treasured inheritance.` | `Jacob is his allotted heritage.` | `חֶבֶל נַחֲלָתוֹ` denotes *measured-cord / allotted territory of his inheritance* (`H2256a` + `H5159`); `treasured` imported an unrelated nuance from `סְגֻלָּה` (`7:6; 14:2; 26:18`). |
| **5** | `DEU 32:12` | `dynamic` | `Yahweh alone led them;\nno foreign god was at his side.` | `Yahweh alone led him;\nno foreign god was at his side.` | Fixed jarring intra-verse 3mp → 3ms pronoun mismatch (`them` / `his`) where MT carries two matched 3ms suffixes (`יַנְחֶנּוּ` and `עִמּוֹ`), harmonizing cleanly with `32:10` (`him`), `OAV`/`OLV`, and preserving the Hebrew ambiguity of `עִמּוֹ` (*with Israel* / *at Yahweh’s side*). |
| **6** | `DEU 32:22` | `exegetical_note` | `kindled בְאַפִּי (‘in my anger/nostril,’ concrete wordplay on אַף H639), ... and igniting מוֹסְדֵי הָרִים (‘the foundations of the mountains,’ echoed verbatim in Jer 15:14; 17:4).` | `kindled בְאַפִּי (‘in my anger/nostril,’ concrete wordplay on אַף H639; colon 1 echoed in Jer 15:14; 17:4), ... and igniting מוֹסְדֵי הָרִים (‘the foundations of the mountains’).` | Fixed misplaced cross-reference attachment: verified WLC `JER 15:14` (`כִּי־אֵשׁ קָדְחָה בְאַפִּי עֲלֵיכֶם תּוּקָד`) and `JER 17:4` (`כִּי־אֵשׁ קְדַחְתֶּם בְּאַפִּי עַד־עוֹלָם תּוּקָד`) echo **colon 1** (*fire kindled in my anger ... burns*), NOT colon 4 (*foundations of the mountains*). |
| **7** | `DEU 32:36` | `exegetical_note` | `cola 1–2 are quoted nearly verbatim in Ps 135:14,` | `cola 1–2 are quoted verbatim in Ps 135:14,` | Verified character-for-character match in WLC `PSA 135:14` (`כִּי־יָדִין יְהוָה עַמּוֹ וְעַל־עֲבָדָיו יִתְנֶחָם`). |
| **8** | `DEU 32:48` | `exegetical_note` | `occurring 14× across Gen–Lev and Josh 5:11 [e.g., Gen 7:13; 17:23; Exod 12:17, 41, 51], here in its SOLE appearance in Deuteronomy;` | `occurring 11× across Gen–Lev (10× בְּעֶצֶם + Lev 23:14 עַד־עֶצֶם; e.g., Gen 7:13; 17:23, 26; Exod 12:17, 41, 51; Lev 23:21, 28–30), here in its SOLE appearance in Deuteronomy, plus Josh 5:11; 10:27; Ezek 2:3; 24:2 [2×]; and 40:1 (18× OT total; 14× with prefixed בְּ־);` | Corrected inaccurate OT distribution count verified directly against all 39 WLC/OSHB OT books (`H6106 + H3117`, excluding `Isa 38:13` *my bones*). |

---

## 3. Major Cruces, Witness Bounds & Fact-Check Verification

### 3.1 Major Cruces Verified (`DEU 31–32`)
- **`31:1`:** MT `וַיֵּלֶךְ ... וַיְדַבֵּר` (*went and spoke*) translated faithfully across all 3 tiers; `1Q5` (`ויכל`) and Swete LXX (`συνετέλεσεν ... λαλῶν`) documented accurately.
- **`31:6, 8`:** `Heb 13:5` citation via Swete LXX (`οὔτε μή σε ἀνῇ οὔτε μή σε ἐνκαταλίπῃ` at `31:6`) and pausal `Sp2fs` → `2ms` (`עִמָּךְ` at `31:6#13, 31:8#7, 31:23#22`) verified.
- **`31:10`:** `שְׁמִטָּה` (`H8059`, 5th & final OT occurrence: `DEU 15:1, 2 [2×], 9; 31:10`) verified.
- **`31:14–15`:** Sole DEU occurrences of `אֹהֶל מוֹעֵד` (*tent of meeting*, `2×`) and `עַמּוּד עָנָן` (*pillar of cloud*, `2×`) verified.
- **`31:19`:** Plural `כִּתְבוּ` (`write [pl.]`) vs singular `וְלַמְּדָהּ`/`שִׂימָהּ` (`teach [sg.]`/`put [sg.]`) preserved accurately in `OAV` and explained in note.
- **`31:21`:** `יִצְרוֹ` (*inclination*, `Gen 6:5; 8:21`) and forensic `וְעָנְתָה` (*testify*, overriding `dwell`) verified.
- **`31:23`:** Yahweh’s 1cs commissioning (`I swore ... I will be with you`), `0` `H3068`, and Swete LXX 3ms harmonization verified.
- **`31:26`:** Written Torah scroll placed **beside** (`מִצַּד`) the ark of the covenant verified across all 3 tiers.
- **`32:8`:** MT `sons of Israel` / `people of Israel`, `4Q37` (`4QDeutʲ`, extant strictly `32:7–8` ONLY) `בני אלהים`, and Swete LXX `ἀγγέλων θεοῦ` verified; `4Q45` lacuna at end of `32:8` and `4Q44` total lacuna at `32:8` explicitly respected.
- **`32:11`:** `יְרַחֵף` (`H7363b`, *hover*, `Gen 1:2`, overriding `grow soft`; `3×` OT total confirmed) verified.
- **`32:13`:** *Ketiv* `במותי` / *Qere* `בָּמֳתֵי` documented accurately; primary tiers follow *Qere*; sole literal geological `צוּר` (`H6697#13`) preserved.
- **`32:15`:** `יְשֻׁרוּן` (*Jeshurun*, `4×` OT total: `DEU 32:15; 33:5, 26; ISA 44:2` confirmed), `אֱלוֹהַ` (`H433` #1, `59×` OT total confirmed), and `וַיְנַבֵּל` (*scoffed at*, overriding `wither`) verified.
- **`32:17`:** `לַשֵּׁדִים` (*demons*, `H7700`, `2×` OT total: `DEU 32:17; PSA 106:37` confirmed), `אֱלוֹהַ` (`H433` #2), lowercase `gods`, and `שְׂעָרוּם` (*dreaded*, overriding `sweep`) verified.
- **`32:22`:** Hard lock `Sheol` across all 3 tiers (`0` `hell`/`grave`); `7×` Torah / `66×` OT confirmed; `4Q44` lacuna disclaimer accurate.
- **`32:35–36`:** `Rom 12:19` & `Heb 10:30` quotations accurately analyzed (`שִׁלֵּם` `H8005` OT hapax confirmed; `עָצוּר וְעָזוּב` `5×` OT refs confirmed).
- **`32:39`:** 5-colon pentacolon (`5/5/5`), lowercase `no god`, `Isa 43:13` verbatim echo confirmed.
- **`32:43`:** MT 4-colon tetracolon (`4/4/4`) in primary tiers; complete 3-way comparison with `4Q44` (`4QDeutᑫ`, extant `32:9–10, 37–43` ONLY) 6-colon and Swete LXX 8-colon (matching `lxx_text` verbatim) + `Heb 1:6` & `Rom 15:10` verified.
- **`32:44`:** MT `Hoshea` (`H1954`, overriding `salvation`) preserved across all 3 tiers; SP/LXX `Joshua` and duplicated LXX `31:22` documented accurately.

### 3.2 Qumran / Early Papyrus Extant-Bound Verification (`brief_27_34.md` §8.1)
- Automated check across all 82 `exegetical_note`s confirmed **ZERO** out-of-bound lacuna citations and **ZERO** forbidden/forgery citations (`DSS F.154` / `APU 4`, `4Q28/31/32/33/34/36/38/41/42/43/46/122`, `2Q10–12`, `5Q1`, Nash Papyrus, `P.Ryl.`, `P.Giss.`, `MasDeut`).
- Every manuscript cited (`1Q5`, `4Q29`, `4Q30`, `4Q35`, `4Q37`, `4Q39`, `4Q44`, `4Q45`, and non-Qumran Egyptian Greek `P.Fouad 266b`) stays strictly within DJD I, IX, and XIV extant verse bounds.

### 3.3 OT-Wide Corpus Checks (`data/ot/`, All 39 Books)
- Confirmed exact ground-truth counts for `H8059` (`5`), `H7892` (`90`), `H433` (`59`), `H7700` (`2`), `H7585` (`66`), `H3484` (`4`), `H7363` (`3`), `H8414` (`2` in Torah: `GEN 1:2, DEU 32:10`), `H4725+H977` centralization formulas (`21` + `23:17` slave refuge = `22`), `בָּנָיו וּבְנֹתָיו` (`DEU 32:19` sole in Torah), and all **11** `DEU 32` OT hapaxes (`H8164, H6618, H3214, H2561, H3780, H7876, H4198, H4815, H6284, H3647, H8005` = `1` each).
- Found and fixed the single factual count error at `DEU 32:48` (`H6106+H3117` = `11×` Gen–Lev, `1×` DEU, `2×` JOS, `4×` EZK = `18×` OT total, `14×` with prefixed `בְּ־`).

### 3.4 Clean-Room Originality & Poetic Cadence Check
- Key high-profile passages (`31:6`, `32:4`, `32:10–11`, `32:18`, `32:22`, `32:35`, `32:39`, `32:43`) reviewed across `OAV`, `OLV`, and `ODV`: crisp, distinct tier registers, natural rhythm, zero commercial-translation echoing (e.g., `32:4` uses `complete / blameless / flawless` for `תָּמִים` and `injustice / wrong` for `עָוֶל`).

---

## 4. Final Sign-Off
- **Pass 2A Status:** **COMPLETE & CLEAN** (`0 errors, 0 warnings` on `DEU 31` & `DEU 32`).
- **`auditor_model`:** Left strictly `""` on both `ch_31.json` and `ch_32.json` (ready for Pass 2B / Pass 3 stamping).
- **Files Modified Outside Scope:** None.
