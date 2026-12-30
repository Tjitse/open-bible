# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B15: Chapters 80–85

- **Scope:** `PSA 80–85` (`6` chapters, `91` MT verses, `669` WLC tokens — **Elohistic Psalter ends at `Ps 83` → Yahwistic Appendix of Book III begins at `Ps 84–85`**)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md` (§1, §2, §4–§7)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on all `6` chapters** (Pass 2A only — awaiting Pass 2B / Pass 3)
- **Primary Sources Verified:**
  - **MT / WLC:** `data/ot/PSA/ch_80..85.json` & `sources/morphhb/wlc/Ps.xml` (all `15` `x-paseq` markers across `13` vv, **`80:14` suspended `עַ` [`x-suspended`, `n="7"`]**, **`85:2` Ketiv/Qere**, divine-name & `H5542` tallies, `Sp2fs` false pausal `2ms` tags)
  - **Swete LXX (1909–1930, `Psa 79–84`):** Direct lookup from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`MT 80–85` → **`Swete 79–84`**, `(ch - 1, v)` — **zero reliance** on corrupted `data/ot/PSA/ch_*.json` `lxx_text`!)
  - **BDB (1906):** `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` Roman-numeral verification on every citation)
  - **WLC Frequency / Hapax / `x-suspended` Audit:** All `39` canonical OT XML files (`40` XML files minus `VerseMap.xml`, excluding `x-ketiv` tokens to avoid K/Q double counts)
  - **NT Citations:** `sources/SR/SR.tsv` (`43010034–43010035` **John 10:34–35** at `82:6`; `43001014` **John 1:14** at `85:10`; `45001024–45001028` **Rom 1:24–28** at `81:13`)
  - **DSS Bounds:** `82:1` cites `4QDeutʲ` (`4Q37`) for `Deut 32:8` — confirmed strictly against locked `translations/ot/DEU/ch_32.json` (`DJD XIV`, extant strictly at `32:7–8` only). Zero unverified Qumran/Judean Desert citations in `PSA 80–85`.

---

## 1. Summary Verdict & Batch B15 Hard Locks

| Gate / Hard Lock | Expected (`brief_PSA.md`) | Verified Value | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `6` / `91` / `669` | `6` (`20+17+8+19+13+14`) / `91` / `669` (`141+125+61+130+116+96`) | **PASS** |
| Elohistic → Yahwistic (`H430`) | Keep `God` (no harmonization to `Yahweh`) | `24×` `H430` (`80`: 5; `81`: 4; `82`: 4; `83`: 3; `84`: 7; `85`: 1); plus `H410 = 7` (`80:11; 81:10 [2×]; 82:1; 83:2; 84:3; 85:9`), `H5945 = 2` (`82:6; 83:19`) | **PASS** |
| `H3068` (`יְהֹוָה`) | **`17`** | **`17`** (`80`: 2; `81`: 2; `82`: 0; `83`: 2; `84`: 7; `85`: 4) — `OAV`: `17 YHWH`, `OLV/ODV`: `17 Yahweh`, `0` all-caps `LORD` | **PASS** |
| `H3069` / `H3050` / `Sheol` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| Prose vs. Poetry | `5` prose / `86` poetry | Prose (`is_poetry: false`, `0` `\n`): `80:1, 81:1, 83:1, 84:1, 85:1`; Cat B `82:1` (`is_poetry: true`, `MT = EV`); all `86` poetic vv pass `l_oav == l_olv == l_odv >= 2` | **PASS** |
| `H5542` (*Selah*) | **`6`** (`81:8, 82:2, 83:9, 84:5, 84:9, 85:3`) | **`6`** — dedicated line `\nSelah` across ALL `3` tiers | **PASS** |
| Ketiv / Qere | **`1/1`** (`85:2` `שבות` / `שְׁבִית`) | **`1/1`** — *Qere* in all `3` main tiers; both `שבות` and `שְׁבִית` verbatim in `exegetical_note` | **PASS** |
| False `Sp2fs` (`7×`, pausal `2ms`) | `80:16, 80:18, 81:9, 83:2, 84:6, 84:13, 85:7` | **`7/7`** rendered masculine `you`/`yourself` and explicitly flagged in `exegetical_note` | **PASS** |
| `80:6` `שָׁלִישׁ` (`H7991`) | *measure / full bowl* (NOT *sistrum*) | `OAV`: `a full-measure [bowl]`; `OLV`: `by the full measure`; `ODV`: `by the brimming bowlful` — **0 `sistrum` in main tiers**; **fixed BDB Roman numeral `III` → `II` in `exegetical_note`** | **PASS (Edited)** |
| `80:14` Suspended `עַ` (`n="7"`) | Verify `Ps.xml` `x-suspended` | Verified `מִ/יָּ֑עַר` (`seg type="x-suspended"` `עַ`, `note n="7"`), one of exact `4` in WLC (`Judg 18:30; Job 38:13, 15; Ps 80:14`) | **PASS** |
| `x-paseq` Apparatus (`Ps.xml`) | **`15`** markers across **`13`** vv | **Enriched from `0/15` named words to `15/15` exact preceding words verified against `Ps.xml`** | **PASS (Edited)** |
| BDB Roman-Numeral Homonyms | All citations match `BrownDriverBriggs.xml` `mod=` | **`1` genuine error fixed (`80:6` `שָׁלִישׁ III` → `שָׁלִישׁ II`)**; all other `16` citations verified exact | **PASS (Edited)** |
| Apparatus & Fidelity Precision | Exact divine-title counts & faithful `OLV` | Fixed **`84:1`** (`4×` → `3× יְהוָה צְבָאוֹת` + `1× יְהוָה אֱלֹהִים צְבָאוֹת`), **`82:8` `OLV`** (`alone` → `yourself`), **`83:12`** note (`נְסִיכֵמוֹ`) | **PASS (Edited)** |
| Swete Greek NFC & Bare OXIA | `100%` NFC, `0` bare OXIA | `100%` NFC, `0` bare OXIA, verified against `Swete 79–84` CSV directly | **PASS** |
| Hygiene / Formatting | Zero ASCII quotes, balanced curly quotes, zero single `[...]` in `OLV`/`ODV`, zero `*`/`_`, zero doubled words, zero `ODV` `shall`/contractions | **`0` hygiene issues** across all `91` vv (`81:7–17`, `82:2–4`, `82:6–7` multi-verse speech quotes balanced; `80:7` `heart’s`, `81:4` `ram’s`, `81:7` `laborer’s`, `84:11` `God’s` are possessives) | **PASS** |
| `auditor_model` | Keep `""` on all `6` chapters | `""` on `ch_80..85.json` | **PASS** |

---

## 2. Itemized Surgical Edits Applied (`17` Replacements Across `6` Chapters)

### A. Critical BDB Roman-Numeral Error (`1` Edit)
1. **`PSA 80:6` (`ch_80.json`, `exegetical_note`):**
   - **Before:** `NEVER the homonym ‘sistrum’ (BDB שָׁלִישׁ III, 1 Sam 18:6)`
   - **After:** `NEVER the homonym ‘sistrum’ (BDB שָׁלִישׁ II, 1 Sam 18:6)`
   - **Source Verification (`BrownDriverBriggs.xml`):** `v.du.ag` (`mod="I"`) = *third (part, i.e. of ephah?), name of a measure*; **`v.du.ah` (`mod="II"`) = *musical instrument, perhaps a sistrum, or ‘triangle’, 1 S 18:6***; `v.du.ai` (`mod="III"`) = *adjutant or officer*.

### B. Fidelity & Apparatus Precision (`3` Edits)
2. **`PSA 82:8` (`ch_82.json`, `literary`):**
   - **Before:** `for you alone shall inherit all the nations!`
   - **After:** `for you yourself shall inherit all the nations!`
   - **Rationale:** MT reads `כִּי־אַתָּה תִנְחַל בְּכָל־הַגּוֹיִם` (emphatic `אַתָּה`, without `לְבַדְּךָ`, which appears in `83:19`). Aligns `OLV` formal equivalence tightly with `OAV` (`you yourself`).
3. **`PSA 83:12` (`ch_83.json`, `exegetical_note`):**
   - **Before:** `anticipatory pronoun + apposition).`
   - **After:** `anticipatory pronoun + apposition; repeated on נְסִיכֵמוֹ).`
   - **Rationale:** Notes that the poetic `3mp` suffix `־מוֹ` occurs a third time in the verse on `נְסִיכֵמוֹ`.
4. **`PSA 84:1` (`ch_84.json`, `exegetical_note`):**
   - **Before:** `including 4× יְהוָה צְבָאוֹת`
   - **After:** `including 3× יְהוָה צְבָאוֹת (vv. 2, 4, 13) and 1× יְהוָה אֱלֹהִים צְבָאוֹת (v. 9)`
   - **Rationale:** Exact MT distinction verified in `data/ot/PSA/ch_84.json`: `vv. 2, 4, 13` have bare `יְהוָה צְבָאוֹת`, while `v. 9` carries the appositional `יְהוָה אֱלֹהִים צְבָאוֹת` (matching `80:5, 20`).

### C. `Ps.xml` `x-paseq` Preceding-Word Precision (`13` Verses / `15` Markers Enriched!)

All `15` `x-paseq` markers across `13` verses previously read generically (`WLC marks a paseq.` / `WLC marks two paseqs.`). Every marker was verified directly against `sources/morphhb/wlc/Ps.xml` and updated verbatim:

| Ref | Verified `Ps.xml` (`prev ׀ next`) | Updated Note Phrase |
|---|---|---|
| `80:2` | `יִשְׂרָאֵ֨ל ׀ הַאֲזִ֗ינָ/ה` | `WLC marks a paseq after יִשְׂרָאֵל.` |
| `80:3` | `אֶפְרַ֨יִם ׀ וּ/בִנְיָ֘מִ֤ן` | `WLC marks a paseq after אֶפְרַיִם.` |
| `81:1` | `לַ/מְנַצֵּ֬חַ ׀ עַֽל` | `WLC marks a paseq after לַמְנַצֵּחַ.` |
| `81:6` | `עֵ֤דוּת ׀ בִּֽ/יה֘וֹסֵ֤ף` | `WLC marks a paseq after עֵדוּת.` |
| `81:11` | `אָנֹכִ֨י ׀ יְה֘וָ֤ה` | `WLC marks a paseq after אָנֹכִי.` |
| `82:5` | `יָֽדְע֨וּ ׀ וְ/לֹ֥א` | `WLC marks a paseq after יָדְעוּ.` |
| `84:3` | `כָּלְתָ֨ה ׀ נַפְשִׁ/י֮` | `WLC marks a paseq after כָּלְתָה.` |
| `84:4` (1/2) | `צִפּ֨וֹר ׀ מָ֪צְאָה` | `WLC marks two paseqs, after צִפּוֹר` |
| `84:4` (2/2) | `וּ/דְר֤וֹר ׀ קֵ֥ן` | `and after וּדְרוֹר.` |
| `84:7` | `עֹבְרֵ֤י ׀ בְּ/עֵ֣מֶק` | `WLC marks a paseq after עֹבְרֵי.` |
| `84:12` | `שֶׁ֨מֶשׁ ׀ וּ/מָגֵן֮` | `WLC marks a paseq after שֶׁמֶשׁ.` |
| `85:1` | `לַ/מְנַצֵּ֬חַ ׀ לִ/בְנֵי` | `WLC marks a paseq after לַמְנַצֵּחַ.` |
| `85:9` (1/2) | `הָ/אֵ֪ל ׀ יְה֫וָ֥ה` | `WLC marks two paseqs, after הָאֵל` |
| `85:9` (2/2) | `כִּ֤י ׀ יְדַבֵּ֬ר` | `and after כִּי.` |
| `85:10` | `אַ֤ךְ ׀ קָר֣וֹב` | `WLC marks a paseq after אַךְ.` |

---

## 3. Verified Apparatus, Lexical, Frequency & NT Checks (No Further Edits Needed)

- **Swete LXX `Psa 79–84` (`sources/LXX-Swete-1930/`):** All `91/91` verses verified directly from CSV (`100%` NFC, `0` bare OXIA). Apparent substring diffs in automated scanning stem solely from minor accent anomalies in the Swete CSV source itself (`80:10` `κατεφὺτευσας`, `80:16` `υἱόν`, `84:7` `κοίλαδι`), critical bracket `⸂⸆⸃` (`80:11`), and normal oxytone-before-pause citation forms (`81:15` `ἐν τῷ μηδενί`, `82:1` `θεούς`, `83:8` `Ναιβάλ`, `84:2` `ἀγαπητά`, `84:4` `τρυγών`).
- **NT Citations (`sources/SR/SR.tsv`):**
  - `82:6` → **John 10:34–35** (`43010034–43010035`): `Ἀπεκρίθη αὐτοῖς ὁ Ἰησοῦς, “Οὐκ ἔστιν γεγραμμένον ἐν τῷ νόμῳ ὑμῶν, ὅτι ‘Ἐγὼ εἶπα, “Θεοί ἐστε”’; Εἰ ἐκείνους εἶπεν ‘θεοὺς’, πρὸς οὓς ὁ λόγος τοῦ Θεοῦ ἐγένετο` — exact verbatim match (outer `“` opens Jesus' multi-verse speech in v. 34 and closes at `ἐγένετο...”` in the excerpt).
  - `85:10` → **John 1:14** (`43001014`): `ἐσκήνωσεν ἐν ἡμῖν` / `τὴν δόξαν αὐτοῦ` — conceptual echo accurately noted.
  - `81:13` → **Rom 1:24–28** (`45001024, 45001026, 45001028`): `παρέδωκεν αὐτοὺς ὁ Θεὸς` — conceptual echo accurately noted.
- **WLC Frequency / Hapax / `x-suspended` Verification Across All `39` Canonical Books (Excluding `x-ketiv` & `VerseMap.xml`):**
  - `x-suspended`: **exact count = `4`** (`Judg 18:30` `נַ` in `מְנַשֶּׁה`, `Job 38:13` `עִ` in `רְשָׁעִים`, `Job 38:15` `עִ` in `מֵרְשָׁעִים`, **`Ps 80:14` `עַ` in `מִיָּעַר`**).
  - `יְהוָה אֱלֹהִים צְבָאוֹת` (non-construct absolute `אֱלֹהִים`): **exact count = `4`** (`Ps 59:6; 80:5; 80:20; 84:9` — `Amos 4:13; 5:14, 15, 27` all have construct `אֱלֹהֵי`).
  - `80:13` `H717` (`אָרָה`): **count = `2`** (`Ps 80:13; Song 5:1`).
  - `80:14` `H3765` (`כִּרְסֵם`): **count = `1`** (true biblical hapax).
  - `80:16` `H3657` (`כַּנָּה`): **count = `1`** (true biblical hapax).
  - `80:17` `H3683` (`כָּסַח`): **count = `2`** (`Isa 33:12; Ps 80:17`).
  - `81:4` `H3677` (`כֶּסֶא/כֶּסֶה`): **count = `2`** (`Prov 7:20; Ps 81:4`).
  - `81:6` `H3084` (`בִּיהוֹסֵף`): **count = `1`** (sole occurrence in OT).
  - `81:13` `H8307` (`שְׁרִירוּת`): **count = `10`** (`Deut 29:18`, `Jer` `8×` [`3:17; 7:24; 9:13; 11:8; 13:10; 16:12; 18:12; 23:17`], `Ps 81:13` — **exact**).
  - `84:11` `H5605` (`סָפַף`): **count = `1`** (true biblical hapax).
  - `84:11` `H1752` (`דּוּר`): **count = `1`** (sole Hebrew OT occurrence; Aramaic `H1753` distinct).
  - `84:12` `שֶׁמֶשׁ וּמָגֵן`: **count = `1`** (`Ps 84:12` — unique in the Hebrew Bible).
- **All Other BDB Roman-Numeral Citations Verified Exact Against `BrownDriverBriggs.xml`:**
  - `80:2, 14` `רָעָה I` (`t.dk.aa`, `mod="I"`); `80:12` `קָצִיר II` (`s.cx.ac`, `mod="II"`) vs. `I` (`s.cx.ab`); `80:14` `יַעַר I` (`j.cl.ab`, `mod="I"`); `81:3` `נֵבֶל II` (`n.am.ac`, `mod="II"`) vs. `I` (`n.am.ab`); `81:8` `עָנָה I` (`p.dt.aa`, `mod="I"`); `81:15` `צַר III` (`r.ea.ab`, `mod="III"`); `83:9` `לָוָה I` (`l.as.aa`, `mod="I"`) vs. `II` (`l.at.aa`); `83:12` `נָסִיךְ II` (`n.dw.ab`, `mod="II"`); `83:15` `בָּעַר I` (`b.cj.aa`, `mod="I"`), `יַעַר I` (`j.cl.ab`, `mod="I"`); `84:3` `חָצֵר I` (`h.fa.ab`, `mod="I"`); `84:4` `דְּרוֹר II` (`d.cl.ad`, `mod="II"`), `אֵת II` (`a.gn.aa`, `mod="II"`) vs. `אֵת I` (`a.gm.aa`, `mod="I"`); `84:7` `עָטָה I` (`p.cb.aa`, `mod="I"`); `85:5` `פָּרַר I` (`q.dl.aa`, `mod="I"`) vs. `II` (`q.dm.aa`); `85:8` `חֶסֶד I` (`h.ed.ab`, `mod="I"`); `85:11` `נָשַׁק I` (`n.fz.aa`, `mod="I"`) vs. `II` (`n.ga.aa`).
- **OT Cross-References Verified Against `data/ot/PSA/` & `DEU`:**
  - `80:1` (`45:1` `עַל שֹׁשַׁנִּים`, `60:1` `עַל שׁוּשַׁן עֵדוּת`, `69:1` `עַל שׁוֹשַׁנִּים`), `80:11` (`36:7` `כְּהַרְרֵי אֵל`), `84:1` (`8:1; 81:1` `עַל הַגִּתִּית`), `84:10` (`89:19` `מָגִנֵּנוּ`), `85:2` (`126:4` `שְׁבִיתֵנוּ`), `82:1` (`DEU 32:8` `4QDeutʲ`/`4Q37`).
- **Automated OSHB Gloss Traps Verified Against `data/ot/PSA/ch_80..85.json`:**
  - `80:2` `binding-house of the shepherds`, `80:6` `sistrum`, `80:12` `harvesting`, `80:14` `honeycomb`, `81:2` `overcome`, `81:3` `skin-bottle`, `81:8` `dwell`, `81:15` `pebble; flint`, `82:4` `strip; plunder`, `82:8` `Leb Qamay`, `83:3` `Rôsh`, `83:9` `borrow`, `83:15` `be brutish` / `honeycomb`, `83:16` `forasmuch as` / `Suphah`, `84:3` `settled abode` / `overcome` / `kinsfolk`, `84:4` `between`, `84:5` `shine`, `84:7` `grasp`, `85:5` `split; divide`, `85:8` `shame; reproach`, `85:11` `shame; reproach` / `handle; be equiped with` — **100% overridden cleanly.**

---

## 4. Post-Edit Verification Results

- **`verify_wisdom.verify_range("PSA", range(80, 86))`:**
  - `{'book': 'PSA', 'chapters': 6, 'verses': 91, 'issues': ['PSA 80: missing auditor_model', 'PSA 81: missing auditor_model', 'PSA 82: missing auditor_model', 'PSA 83: missing auditor_model', 'PSA 84: missing auditor_model', 'PSA 85: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 17, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 17, 'olv_yahweh': 17, 'odv_yahweh': 17, 'poetry': 86, 'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 80: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 81: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 82: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 83: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 84: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 85: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
- **Final `x-paseq` Check (`verify_paseq_final.py`):** **`15/15`** exact consonantal preceding-word matches verified against `sources/morphhb/wlc/Ps.xml`.
- **Hygiene Re-Scan:** `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` all-caps `LORD`, `0` `sistrum` in main tiers, `0` `ODV` `shall`/contractions, `100%` NFC Greek with `0` bare OXIA.
