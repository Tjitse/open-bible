# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B14: Chapters 78–79

- **Scope:** `PSA 78–79` (`2` chapters, `85` MT verses, `662` WLC tokens; Book III Elohistic Asaph collection — Historical Psalm `78` [`72` vv, `530` tok] + Communal Lament `79` [`13` vv, `132` tok])
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md` (§1, §2, §4–§7)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on both chapters** (Pass 2A only — awaiting Pass 2B / Pass 3)
- **Primary Sources Verified:**
  - **MT / WLC:** `data/ot/PSA/ch_78..79.json` & `sources/morphhb/wlc/Ps.xml` (all `16` `x-paseq` markers, `78:17` `n="c"`, `78:41` `n="1"`, `79:10` K/Q, divine-name tallies, Psalter lengths & midpoint check)
  - **Swete LXX (1909–1930, `Psa 77–78`):** Direct lookup from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`MT 78–79` → **`Swete 77–78`**, `(ch - 1, v)` — **zero reliance** on corrupted `data/ot/PSA/ch_*.json` `lxx_text`!)
  - **BDB (1906):** `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` Roman-numeral verification on every citation)
  - **WLC Frequency / Hapax Audit:** All `39` canonical OT XML files in `sources/morphhb/wlc/*.xml` (excluding `x-ketiv` tokens and `VerseMap.xml` to avoid K/Q double counts)
  - **NT Citations:** `sources/SR/SR.tsv` (`40013035` **Matt 13:35** at `78:2`; `43006031` **John 6:31** at `78:24`)
  - **DSS Bounds:** Zero unverified Qumran/Judean Desert scroll citations in `PSA 78–79`

---

## 1. Summary Verdict & Batch B14 Hard Locks

| Gate / Hard Lock | Expected (`brief_PSA.md`) | Verified Value | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `2` / `85` / `662` | `2` (`72` + `13`) / `85` / `662` (`530` + `132`) | **PASS** |
| Elohistic Psalter `H430` | Keep `God` (no harmonization to `Yahweh`) | `78`: `8` (`vv. 7, 10, 19, 22, 31, 35, 56, 59`); `79`: `3` (`vv. 1, 9, 10`) (`11` total); plus `H410 = 7` (`78:7, 8, 18, 19, 34, 35, 41`), `H5945 b = 3` (`78:17, 35, 56`), `H136 = 2` (`78:65; 79:12`) | **PASS** |
| `H3068` (`יְהֹוָה`) | `3` (`78:4, 21; 79:5`) | `3` (`OAV`: `3 YHWH`, `OLV/ODV`: `3 Yahweh`, `0` all-caps `LORD`) | **PASS** |
| `H3069` / `H3050` / `Sheol` / `Selah` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | **PASS** |
| Prose vs. Poetry | `0` prose / **`85` poetry** (both `78:1` & `79:1` Cat B inline heading + poetry, `MT = EV` 1:1) | `0` prose / `85` poetry; exact `l_oav == l_olv == l_odv >= 2` parity on all `85` vv | **PASS** |
| Ketiv / Qere | `1/1` (`79:10` `בגיים` / `בַּגּוֹיִם`) | `1/1` — *Qere* in all 3 main tiers; both `בגיים` and `בַּגּוֹיִם` verbatim in `exegetical_note` | **PASS** |
| False `HTa` mis-tag | **`78:21.9`** (`אַף` = masculine noun `H639` *anger*, NOT particle *also/nor*) | Rendered `anger` across all 3 tiers and explicitly flagged in `exegetical_note` *(token 8 `וְגַם` is genuine `HC/Ta`)* | **PASS** |
| Short verse (`<= 4` tok) | `78:58` (`4` WLC tokens) concise | `OAV`: `12`, `OLV`: `15`, `ODV`: `15` words — clean, crisp, `errs=[], warns=[]` | **PASS** |
| `x-paseq` Apparatus (`Ps.xml`) | `16` tokens across `16` vv (`11` in `78`, `5` in `79`) | **Enriched from `0/16` named words to `16/16` exact preceding words verified against `Ps.xml`** | **PASS (Edited)** |
| BDB Roman-Numeral Homonyms | All citations match `BrownDriverBriggs.xml` `mod=` | **`1` genuine error fixed (`78:42` `צַר I` → `צַר III` vs. `צַר IV`)** | **PASS (Edited)** |
| Traditional vs. WLC Midpoint (`78:38`) | Accurate claim matching `Ps.xml` & Masoretic tradition | **Fixed inaccurate “Ps 78 itself” midpoint claim & distinguished WLC `#1,264 = 78:36` vs. traditional Masorah `78:38`** | **PASS (Edited)** |
| Swete Greek NFC & Bare OXIA | `100%` NFC, `0` bare OXIA | `100%` NFC, `0` bare OXIA, `85/85` exact matches (`78:30` `οὐκ` added before `ἐστερήθησαν`) | **PASS (Edited)** |
| Formatting / Hygiene | Zero ASCII quotes, balanced curly quotes, zero single `[...]` in `OLV`/`ODV`, zero `*`/`_`, zero doubled words, zero `ODV` `shall`/contractions | `0` hygiene issues across all `85` vv *(multi-verse speech quote opens `78:19` `“` and closes `78:20` `”`; `78:10` `God’s` is possessive)* | **PASS** |
| `auditor_model` | Keep `""` on both chapters | `""` on `ch_78.json` & `ch_79.json` | **PASS** |

---

## 2. Itemized Surgical Edits Applied (`20` Replacements Across `2` Chapters)

### A. Critical BDB Roman-Numeral Error (`1` Edit)
1. **`PSA 78:42` (`ch_78.json`, `exegetical_note`):**
   - **Before:** `H6862 צַר I, not automated gloss ‘pebble; flint’`
   - **After:** `H6862 צַר III, not automated gloss ‘pebble; flint’ from homograph צַר IV`
   - **Source Verification:** In `BrownDriverBriggs.xml`: `r.dz.ab` (`mod="I"`) = *narrow, tight*; `r.dz.ac` (`mod="II"`) = *straits, distress*; **`r.ea.ab` (`mod="III"`) = *adversary, foe***; `r.eb.ab` (`mod="IV"`) = *pebble, flint*.

### B. Factual / Apparatus Precision (`3` Edits)
2. **`PSA 78:20` (`ch_78.json`, `analytical`):**
   - **Before:** `or can he prepare flesh [meat] for his people?”`
   - **After:** `or [can] he prepare flesh [meat] for his people?”`
   - **Rationale:** Hebrew `אִם־יָכִין שְׁאֵר לְעַמּוֹ` omits a repeated `יוּכַל`; bracketing `[can]` increases `OAV` structural transparency.
3. **`PSA 78:30` (`ch_78.json`, `exegetical_note`):**
   - **Before:** `Swete ἐστερήθησαν ‘were not deprived of’`
   - **After:** `Swete οὐκ ἐστερήθησαν ‘were not deprived of’`
   - **Rationale:** `Swete 77:30` reads `οὐκ ἐστερήθησαν` for the negated gloss.
4. **`PSA 78:38` (`ch_78.json`, `exegetical_note`):**
   - **Before:** `Masoretic note marks v. 38 as the exact midpoint of the entire Book of Psalms (in verse count) and of Ps 78 itself (with paseq in WLC)!`
   - **After:** `Traditional Masoretic counting (b. Qiddushin 30a; printed Masorah) marks v. 38 as the midpoint verse of the Book of Psalms (though in WLC’s 2,527-verse numbering, v. 36 is verse 1,264 and v. 38 is 1,266, while Ps 78’s 72 verses divide between vv. 36 and 37; Ps.xml carries a paseq after רַחוּם).`
   - **Source Verification:** Programmatic count in `sources/morphhb/wlc/Ps.xml` yields `2,527` total verses (`#1,264` = `Ps 78:36`; `#1,266` = `Ps 78:38`). `Ps 78` has `72` verses (`36 + 36`, word midpoint at `v. 34`: `265/530` WLC tokens), and `Ps.xml` carries no midpoint note on `78:38`.

### C. `Ps.xml` `x-paseq` Preceding-Word Precision (`16` Verses Enriched!)

All `16` verses previously carried a generic note (`with Masoretic paseq in WLC`) without identifying the exact preceding word. Every marker was verified directly against `sources/morphhb/wlc/Ps.xml` and updated verbatim:

| Ref | Verified `Ps.xml` (`prev ׀ next`) | Updated Note Phrase |
|---|---|---|
| `78:4` | `נְכַחֵ֨ד ׀ מִבְּנֵיהֶ֗ם` | `with Masoretic paseq after נְכַחֵד in WLC` |
| `78:5` | `עֵד֨וּת ׀ בְּֽיַעֲקֹ֗ב` | `with Masoretic paseq after עֵדוּת in WLC` |
| `78:6` | `יֵדְע֨וּ ׀ דּ֣וֹר` | `with Masoretic paseq after יֵדְעוּ in WLC` |
| `78:8` | `יִהְי֨וּ ׀ כַּאֲבוֹתָ֗ם` | `with Masoretic paseq after יִהְיוּ in WLC` |
| `78:20` | `צ֨וּר ׀ וַיָּז֣וּבוּ` | `with Masoretic paseq after צוּר in WLC` |
| `78:21` | `לָכֵ֤ן ׀ שָׁמַ֥ע` | `with Masoretic paseq after לָכֵן in WLC` |
| `78:31` | `אֱלֹהִ֨ים ׀ עָ֘לָ֤ה` | `with Masoretic paseq after אֱלֹהִים in WLC` |
| `78:38` | `רַח֨וּם ׀ יְכַפֵּ֥ר` | `Ps.xml carries a paseq after רַחוּם` |
| `78:49` | `בָּ֨ם ׀ חֲר֬וֹן` | `with Masoretic paseq after בָּם in WLC` |
| `78:55` | `מִפְּנֵיהֶ֨ם ׀ גּוֹיִ֗ם` | `with Masoretic paseq after מִפְּנֵיהֶם in WLC` |
| `78:65` | `כְּיָשֵׁ֥ן ׀ אֲדֹנָ֑י` | `with Masoretic paseq after כְּיָשֵׁן in WLC` |
| `79:1` | `גוֹיִ֨ם ׀ בְּֽנַחֲלָתֶ֗ךָ` | `with Masoretic paseq after גוֹיִם in WLC` |
| `79:3` | `דָמָ֨ם ׀ כַּמַּ֗יִם` | `With Masoretic paseq after דָמָם in WLC` |
| `79:9` | `עָזְרֵ֤נוּ ׀ אֱלֹ֘הֵ֤י` | `with Masoretic paseq after עָזְרֵנוּ in WLC` |
| `79:10` | `לָ֤מָּה ׀ יֹאמְר֣וּ` | `with Masoretic paseq after לָמָּה and variant note in WLC` |
| `79:13` | `עַמְּךָ֨ ׀ וְצֹ֥אן` | `with Masoretic paseq after עַמְּךָ in WLC` |

---

## 3. Verified Apparatus, Lexical & Frequency Checks (No Further Edits Needed)

- **Swete LXX `Psa 77–78`:** All `85/85` verses match `sources/LXX-Swete-1930/` verbatim (`100%` NFC, `0` bare OXIA), including `78:1` (`εἰς τά ῥήματα` matches Swete CSV exactly).
- **NT Citations (`sources/SR/SR.tsv`):**
  - `78:2` → **Matt 13:35** (`40013035`): `Ἀνοίξω ἐν παραβολαῖς τὸ στόμα μου, ἐρεύξομαι κεκρυμμένα ἀπὸ καταβολῆς κόσμου` — exact verbatim match.
  - `78:24` → **John 6:31** (`43006031`): `Ἄρτον ἐκ τοῦ οὐρανοῦ ἔδωκεν αὐτοῖς φαγεῖν` — exact verbatim match.
- **Psalter Structure & WLC Notes:**
  - `78:1` “second-longest psalm”: confirmed (`Ps 119`: `176` vv, **`Ps 78`: `72` vv**, `Ps 89`: `53` vv, `Ps 18`: `51` vv, `Ps 106`: `48` vv).
  - `78:17` WLC `n="c"` (*accents in L vs. BHS*) — exact.
  - `78:41` WLC `n="1"` (*BHS faithful to Codex L*) — exact.
- **WLC Frequency / Hapax Verification Across All `39` Canonical Books (Excluding `x-ketiv`):**
  - `78:47` `H2602` (`חֲנָמָל`, BDB headword `[חֲנָמֵל]`): **count = `1`** (`Ps.78.47` — true biblical hapax legomenon!)
  - `78:41` `H8428` (`תָּוָה II`): **count = `1`** (`Ps.78.41` — true hapax!)
  - `78:65` `H7442` Hithpolel (`מִתְרוֹנֵן`): **count = `1`** (`Ps.78.65` out of `53` `H7442` tokens — true Hithpolel hapax!)
  - `79:11` `H8546` (`תְּמוּתָה`): **count = `2`** (`Ps.79.11`, `Ps.102.21` — exact!)
- **All Other BDB Roman-Numeral Citations Verified Against `BrownDriverBriggs.xml`:**
  - `78:7` `כֶּסֶל` (`k.cj.ab`: `1. loins, 2. stupidity, 3. confidence`) — **EXACT**
  - `78:9` `נָשַׁק II` (`n.ga.aa`, `mod="II"`) vs. `I` (`n.fz.aa`); `רָמָה I` (`t.cv.aa`, `mod="I"`) vs. `II` (`t.cw.aa`) — **EXACT**
  - `78:25` `אַבִּיר` (`a.aq.af`, *mighty, valiant*) — **EXACT**
  - `78:30` `זוּר I` (`g.ay.aa`, `mod="I"`) — **EXACT**
  - `78:40` `עָצַב I` (`p.ei.aa`, `mod="I"`) vs. `II` (`p.ej.aa`) — **EXACT**
  - `78:41` `תָּוָה II` (`w.aj.aa`, `mod="II"`) vs. `I` (`w.ai.aa`/`w.ai.ad`) — **EXACT**
  - `78:47` `חֲנָמֵל` (`h.dy.ai`: `only ψ 78:47 as instr. of destroying sycomores`) — **EXACT**
  - `78:48` `רֶשֶׁף I` (`t.eu.ab`, `mod="I"`) vs. `II` (`t.eu.ac`) — **EXACT**
  - `78:50` `חַיָּה I` (`h.cd.ad`, `mod="I"`) vs. `II` (`h.cd.ae`) — **EXACT**
  - `78:51` `אוֹן I` (`a.cb.ab`, `mod="I"`) — **EXACT**
  - `78:55` `חֶבֶל I` (`h.af.ab`, `mod="I"`) — **EXACT**
  - `78:57` `רְמִיָּה` (`t.cw.ab` `mod="I"` *deceit, treachery*; `t.cx.ab` `mod="II"` *laxness, slackness*) — **EXACT**
  - `78:59, 67` `מָאַס I` (`m.af.aa`, `mod="I"`) vs. `II` (`m.ag.aa`) — **EXACT**
  - `78:63` `הָלַל II` (`e.bp.aa`, `mod="II"`) vs. `I` (`e.bo.aa`) — **EXACT**
  - `78:65` `רוּן` (`t.bn.aa`, *overcome;—Hithpō‛. ψ 78:65*) — **EXACT**
  - `78:71` `עוּל I` (`p.bg.aa`, `mod="I"`) — **EXACT**
  - `79:5` `בָּעַר I` (`b.cj.aa`, `mod="I"`) vs. `II` (`b.cj.ae`) — **EXACT**
- **Automated OSHB Gloss Traps Verified Against `data/ot/PSA/ch_78..79.json`:**
  - `78:5` `Leb Qamay`, `78:9` `beguile`, `78:19` `mouth`, `78:21` `HTa` (`anger`), `78:40` `shape; fashion`, `78:42` `pebble; flint`, `78:47` `aphis`, `78:50` `kinsfolk`, `78:55` `pain; pang`, `78:59` `flow; run`, `78:63` `shine`, `78:71` `binding-house of the shepherds`, `79:2` `Sp3ms` / `kinsfolk`, `79:5` `be brutish`, `79:8` `womb`, `79:13` `throw; cast` — **100% confirmed.**

---

## 4. Post-Edit Verification Results

- **`verify_wisdom.verify_range("PSA", range(78, 80))`:**
  - `{'book': 'PSA', 'chapters': 2, 'verses': 85, 'issues': ['PSA 78: missing auditor_model', 'PSA 79: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 3, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 3, 'olv_yahweh': 3, 'odv_yahweh': 3, 'poetry': 85, 'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 78: errs=[], warns=[]`
  - `PSA 79: errs=[], warns=[]`
- **Custom Re-Audit (`audit_psa_78_79.py`):** `16/16` exact `x-paseq` preceding words matched against `Ps.xml`, `0` ASCII quotes, `0` single brackets in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `LORD`, `0` `ODV` `shall`/contractions (`God’s` possessive at `78:10`).
