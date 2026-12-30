# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B9: Chapters 49–54

- **Scope:** `PSA 49–54` (`6` chapters, `92` MT verses, `727` WLC tokens — Book II, Elohistic Psalter)
- **Files audited (edited in place; `"auditor_model": ""` preserved on all `6` chapters):**
  - `translations/ot/PSA/ch_49.json` (`21` vv, `167` WLC tok)
  - `translations/ot/PSA/ch_50.json` (`23` vv, `178` WLC tok)
  - `translations/ot/PSA/ch_51.json` (`21` vv, `153` WLC tok)
  - `translations/ot/PSA/ch_52.json` (`11` vv, `90` WLC tok)
  - `translations/ot/PSA/ch_53.json` (`7` vv, `77` WLC tok)
  - `translations/ot/PSA/ch_54.json` (`9` vv, `62` WLC tok)
- **Primary sources checked directly:** `sources/morphhb/wlc/Ps.xml` (and all `39` biblical WLC XML files, excluding `VerseMap.xml`), `data/ot/PSA/ch_49..54.json` (excluding `lxx_text`!), `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**Swete `Psa 48–53`**), `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`), and `sources/SR/SR.tsv`.
- **Outcome:** **PASS WITH `15` SURGICAL EDITS APPLIED** (`12` wrong WLC `x-paseq` locations corrected + `1` unspecified double-paseq pair itemized, `1` `OLV` lexical-fidelity edit, `1` `Rom 3:13–18` catena provenance correction, and `1` `Rom 3:4` verb-mood note refinement). Post-edit verification passes **100%** cleanly (`0` non-`auditor_model` issues, `0` warnings).

---

## 1. Hard-Lock & Hygiene Verification Matrix

| Gate | Required Lock (`CHARTER.md` v2.0 & `brief_PSA.md`) | Verified Result | Status |
|---|---|---|---|
| Verses / Tokens | `6` ch, `92` vv, `727` WLC tokens | `92` vv, `727` tok (`49`: 21/167, `50`: 23/178, `51`: 21/153, `52`: 11/90, `53`: 7/77, `54`: 9/62) | **PASS** |
| Elohistic Psalter / `H3068` | `H3068 = 2` (`50:1`, `54:8`); `OAV: 2 YHWH`, `OLV/ODV: 2 Yahweh`, `0` `LORD` | `H3068 = 2` (`50:1.5`, `54:8.6`); `OAV=2`, `OLV=2`, `ODV=2`, `LORD=0` | **PASS** |
| `H3069` / `H3050` | `H3069 = 0`, `H3050 = 0` | `H3069 = 0`, `H3050 = 0` | **PASS** |
| `H430` / `H410` / `H433` / `H136` | Faithful `God` / `Lord` renderings; exact per-psalm counts | `H430 = 31` (`49`: 2, `50`: 9, `51`: 6, `52`: 3, `53`: 7, `54`: 4), `H410 = 3`, `H433 = 1` (`50:22`), `H136 = 2` (`51:17`, `54:6`) | **PASS** |
| Prose vs. Poetry | `8` prose (`49:1, 51:1–2, 52:1–2, 53:1, 54:1–2`, `0` `\n`) / `84` poetry (`50:1` Cat B `is_poetry: true`; `l_oav == l_olv == l_odv >= 2`) | `8` prose (`0` `\n`), `84` poetry with exact line parity | **PASS** |
| MT / EV Tags | `[EV heading]` & shifted `[EV ch:v]` across `49, 51–54`; `MT = EV` on `50` | `0` missing EV tags (`92/92` tagged) | **PASS** |
| `H7585` (*Sheol*) | `3` tokens (`2` vv): `49:15` (`2×`), `49:16` (`1×`), all `Sheol` across 3 tiers | `3/3` tokens rendered `Sheol` across `OAV`/`OLV`/`ODV` | **PASS** |
| `H5542` (*Selah*) | `6`: `49:14, 49:16, 50:6, 52:5, 52:7, 54:5` on dedicated line `\nSelah` | `6/6` on dedicated `\nSelah` line across all 3 tiers | **PASS** |
| Ketiv / Qere | `3/3`: `49:15` (`וצירם`/`וְצוּרָם`), `51:4` (`הרבה`/`הֶרֶב`), `54:7` (`ישוב`/`יָשִׁיב`) | `3/3` *Qere* in main tiers; both K & Q cited in `exegetical_note` | **PASS** |
| False `Sp2fs` (pausal `2ms`) | `5`: `49:19, 50:7, 50:12, 53:6, 54:8` | `5/5` translated masculine `you` and explained in `exegetical_note` | **PASS** |
| WLC `x-paseq` | `19` tokens across `18` verses | **12 wrong word locations fixed + `49:15` specified** → **19/19 verified** | **PASS (fixed)** |
| Swete LXX (`Psa 48–53`) | Direct CSV fetch, NFC Greek, `0` bare OXIA | `92/92` verified against `sources/LXX-Swete-1930/`; `0` bare OXIA; `100%` NFC (note: CSV row `49:19` carries trailing editorial glyph `⸆` `U+2E06`, rightly omitted from apparatus quote) | **PASS** |
| BDB Homonyms | All Roman-numeral citations vs. `BrownDriverBriggs.xml` (`mod=`) | `25/25` exact `mod=` matches | **PASS** |
| Hapax / Frequency Claims | Verified across all `39` biblical WLC XML files (no K/Q double counts) | All `11` lexical counts verified exact (`זִיז I` `H2123` = `Ps 50:11; 80:14`, distinct from `זִיז II` `Isa 66:11`) | **PASS** |
| Strong’s `H####` Citations | Cross-checked against `Ps.xml` lemmas per verse | `0` erroneous `H####` numbers (`5` flagged entries are explicit alt-parse / *Qere* / triad-preview references) | **PASS** |
| NT Citations (`SR.tsv`) | Verified verbatim against `sources/SR/SR.tsv` | `Rom 3:4` (`51:6`) & `Rom 3:10–12` (`53:3–4`) verified; catena provenance corrected & `νικήσῃς`/`νικήσεις` noted | **PASS (fixed)** |
| Clean-Room & Typography | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions, `0` `leprosy`/`leper` | `0` violations (`50:7–15` & `50:16–23` are valid multi-verse speech quotes; `17` apostrophe flags are standard English possessives) | **PASS** |
| `auditor_model` | Keep `""` on all `6` chapters | `""` on all `6` chapters | **PASS** |

---

## 2. Complete Itemized Surgical Edits (`15` Edits Across `6` Files)

| # | Ref | Field | Defect Found (Source-Verified) | Applied Fix |
|---:|---|---|---|---|
| 1 | **`49:11`** | `exegetical_note` | Wrong `x-paseq` location: stated `after כִּי`, but WLC `Ps.xml` places the paseq after **`יִרְאֶה`** (`כִּי יִרְאֶה ׀ חֲכָמִים`). | `after כִּי` → `after יִרְאֶה` |
| 2 | **`49:12`** | `exegetical_note` | Wrong `x-paseq` location: stated `after לְעוֹלָם`, but WLC `Ps.xml` places it after **`בָּתֵּימוֹ`** (`קִרְבָּם בָּתֵּימוֹ ׀ לְעוֹלָם`). | `after לְעוֹלָם` → `after בָּתֵּימוֹ` |
| 3 | **`49:14`** | `exegetical_note` | Wrong `x-paseq` location: stated `after דַרְכָּם`, but WLC `Ps.xml` places it after **`וְאַחֲרֵיהֶם`** (`לָמוֹ וְאַחֲרֵיהֶם ׀ בְּפִיהֶם`). | `after דַרְכָּם` → `after וְאַחֲרֵיהֶם` |
| 4 | **`49:15`** | `exegetical_note` | Unspecified double `x-paseq` pair (`two paseqs`). | Specified `two paseqs (after כַּצֹּאן and יְשָׁרִים)` |
| 5 | **`50:7`** | `exegetical_note` | Wrong `x-paseq` location: stated `after אֱלֹהִים`, but WLC `Ps.xml` places it after **`עַמִּי`** (`שִׁמְעָה עַמִּי ׀ וַאֲדַבֵּרָה`). | `after אֱלֹהִים` → `after עַמִּי` |
| 6 | **`50:9`** | `literary` | `from your stall,` loosely paraphrased Hebrew `מִבֵּיתְךָ` (*from your house*; also mildly reminiscent of NIV wording). | `from your stall,` → `from your house,` |
| 7 | **`50:16`** | `exegetical_note` | Wrong `x-paseq` location: stated `after אֱלֹהִים`, but WLC `Ps.xml` places it after **`וְלָרָשָׁע`** (`וְלָרָשָׁע ׀ אָמַר אֱלֹהִים`). | `after אֱלֹהִים` → `after וְלָרָשָׁע` |
| 8 | **`50:21`** | `exegetical_note` | Wrong `x-paseq` location: stated `after אֵלֶּה`, but WLC `Ps.xml` places it after **`עָשִׂיתָ`** (`אֵלֶּה עָשִׂיתָ ׀ וְהֶחֱרַשְׁתִּי`). | `after אֵלֶּה` → `after עָשִׂיתָ` |
| 9 | **`51:6`** | `exegetical_note` | (a) Wrong `x-paseq` location: stated `after לְךָ`, but WLC `Ps.xml` places it after **`לְבַדְּךָ`** (`לְךָ לְבַדְּךָ ׀ חָטָאתִי`). (b) Note did not flag the minor mood shift between Swete `50:6` aorist subjunctive **`νικήσῃς`** and `SR` `Rom 3:4` future indicative **`νικήσεις`**. | `after לְךָ` → `after לְבַדְּךָ`; appended `; note Swete aorist subjunctive νικήσῃς vs. SR future indicative νικήσεις` |
| 10 | **`51:16`** | `exegetical_note` | Wrong `x-paseq` location: stated `after אֱלֹהִים`, but WLC `Ps.xml` places it after **`מִדָּמִים`** (`הַצִּילֵנִי מִדָּמִים ׀ אֱלֹהִים`). | `after אֱלֹהִים` → `after מִדָּמִים` |
| 11 | **`52:2`** | `exegetical_note` | Wrong `x-paseq` location: stated `after לְשָׁאוּל`, but WLC `Ps.xml` places it after **`בְּבוֹא`** (`בְּבוֹא ׀ דּוֹאֵג הָאֲדֹמִי`). | `after לְשָׁאוּל` → `after בְּבוֹא` |
| 12 | **`52:5`** | `exegetical_note` | Wrong `x-paseq` location: stated `after מִטּוֹב`, but WLC `Ps.xml` places it after **`שֶׁקֶר`** (`מִטּוֹב שֶׁקֶר ׀ מִדַּבֵּר`). | `after מִטּוֹב` → `after שֶׁקֶר` |
| 13 | **`52:10`** | `exegetical_note` | Wrong `x-paseq` location: stated `after רַעֲנָן`, but WLC `Ps.xml` places it after **`וַאֲנִי`** (`וַאֲנִי ׀ כְּזַיִת רַעֲנָן`). | `after רַעֲנָן` → `after וַאֲנִי` |
| 14 | **`53:4`** | `exegetical_note` | Inaccurate provenance phrasing: `drawn from Rom 3:13–18` overstates the direction of dependence for the Swete `13:3` catena. | Replaced with `paralleling Rom 3:13–18 (assembled from Ps 5:10; 140:4; 10:7; Isa 59:7–8; Ps 36:2)` |
| 15 | **`54:5`** | `exegetical_note` | Wrong `x-paseq` location: stated `after אֱלֹהִים`, but WLC `Ps.xml` places it after **`זָרִים`** (`כִּי זָרִים ׀ קָמוּ עָלַי`). | `after אֱלֹהִים` → `after זָרִים` |

*(Unchanged verified `x-paseq` locations: `49:1` `לַמְנַצֵּחַ`, `50:1` `אֵל`, `50:6` `אֱלֹהִים`, `51:18` `כִּי`, `53:6` `שָׁם` — all `5` exact in Pass 1.)*

---

## 3. Verified Apparatus Spot-Checks (No Edits Needed)

- **WLC Special Notes:** `52:7` `note[n="c"]` (*L vs. BHS accent difference*) is accurately noted in `52:7`. No `puncta extraordinaria`, suspended letters, or inverted nuns appear in `PSA 49–54`.
- **Psalm `14` vs. Psalm `53` Doublet:** Verified word-by-word against `Ps.xml`: `Ps 14` (`H3068 = 4`, `H430 = 3`) vs. `Ps 53` (`H3068 = 0`, `H430 = 7`), plus `53:2` (`וְהִתְעִיבוּ עָוֶל` vs. `14:1` `הִתְעִיבוּ עֲלִילָה`), `53:4` (`כֻּלּוֹ סָג` vs. `14:3` `הַכֹּל סָר`), `53:5` (omits `כָּל` before `פֹּעֲלֵי אָוֶן`), `53:6` (military oracle diverging from `14:5–6`), and `53:7` (pl. `יְשֻׁעוֹת` vs. sg. `יְשׁוּעַת`).
- **Superscription & Historical References Verified:** `1 Sam 22:18` (`85` priests slain by Doeg, `52:2`); `H4905` `מַשְׂכִּיל` (`13×` in Psalms, `52:1`); `H623` `אָסָף` (`12` Asaph psalms: `50; 73–83`, `50:1`); `H4257` `מַחֲלַת` (`2×` in Psalms: `53:1; 88:1`, `53:1`); `H5058` `נְגִינָה` (`6` other heading hits: `4:1; 6:1; 55:1; 61:1 [sg.]; 67:1; 76:1`, plus `69:13; 77:7` in body, `54:1`); `רוּחַ קָדְשׁ-` (`H7307+H6944`, `3×` OT: `Ps 51:13; Isa 63:10, 11`).
- **Frequency / Hapax Check (all `39` biblical WLC XML files):**
  - `H1900` `הָגוּת` (`49:4`): `1×` OT (true hapax)
  - `H4359` `מִכְלָל` (`50:2`): `1×` OT (true hapax)
  - `H1848` `דֹּפִי` (`50:20`): `1×` OT (true hapax)
  - `H2910` `טֻחָה` (`51:8`): `2×` OT (`Job 38:36; Ps 51:8`)
  - `H444` `אָלַח` (`53:4`): `3×` OT (`Job 15:16; Ps 14:3; 53:4`)
  - `H4356` `מִכְלָאָה` (`50:9`): `3×` OT (`Hab 3:17; Ps 50:9; 78:70`)
  - `H2465` `חֶלֶד` (`49:2`): `5×` OT (`Job 11:17; Ps 17:14; 39:6; 49:2; 89:48`)
  - `H6775` `צָמַד` (`50:19`): `5×` OT (`Num 25:3, 5; 2Sam 20:8; Ps 50:19; 106:28`; **sole Hiphil** `תַּצְמִיד`)
  - `H8324` `שׁוֹרֵר` (`54:7`): `5×` in Psalms (`5:9; 27:11; 54:7; 56:3; 59:11`)
  - `H433` `אֱלוֹהַּ` (`50:22`): `7×` in Psalms, `41×` in Job
  - `H2123` `זִיז I` (`50:11`): `2×` (`Ps 50:11; 80:14`; distinct from BDB `זִיז II` in `Isa 66:11`)
- **DSS Bounds:** No unverified Qumran/DSS fragment ink readings are cited anywhere in `PSA 49–54`.

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(49, 55))`:**
  ```python
  {'book': 'PSA', 'chapters': 6, 'verses': 92,
   'issues': ['PSA 49: missing auditor_model', 'PSA 50: missing auditor_model',
              'PSA 51: missing auditor_model', 'PSA 52: missing auditor_model',
              'PSA 53: missing auditor_model', 'PSA 54: missing auditor_model'],
   'warnings': [], 'info': [], 'h3068': 2, 'h3069': 0, 'h3050': 0,
   'oav_yhwh': 2, 'olv_yahweh': 2, 'odv_yahweh': 2, 'poetry': 84,
   'sheol_ok': 2, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`49–54`):**
  - `ch_49`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_50`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_51`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_52`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_53`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_54`: `auditor_model=''` `errs=[]` `warns=[]`
- **Re-verified `x-paseq` parity vs. `sources/morphhb/wlc/Ps.xml`:** `19/19` exact matches (`0` mismatches).
