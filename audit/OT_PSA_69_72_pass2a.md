# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B12: Chapters 69–72

- **Scope:** `PSA 69–72` (`4` chapters, `87` MT verses, `703` WLC tokens; **Closing Batch of Book II** — Elohistic Psalter, featuring `Ps 70` doublet of `40:14–18`, Book II Closing Doxology `72:18–19`, and prose editorial colophon `72:20`)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md` (§1, §2, §4–§7)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on all `4` chapters** (Pass 2A only — awaiting Pass 2B / Pass 3)
- **Primary Sources Verified:**
  - **MT / WLC:** `data/ot/PSA/ch_69..72.json` & `sources/morphhb/wlc/Ps.xml` (all `23` `x-paseq` markers across `22` vv, `69:9` `n="c"`, `71:4` `n="1"`, `3v/4p` Ketiv/Qere, divine-name tallies, `Ps 40:14–18` vs `Ps 70:2–6` doublet)
  - **Swete LXX (1909–1930, `Psa 68–71`):** Direct lookup from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`MT 69–72` → **`Swete 68–71`**, `(ch - 1, v)` — **zero reliance** on corrupted `data/ot/PSA/ch_*.json` `lxx_text`!)
  - **BDB (1906) & OSHB Lexicon:** `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`), `LexicalIndex.xml`, and `HebrewStrong.xml`
  - **WLC Frequency / Hapax Audit:** All `39` canonical OT XML files in `sources/morphhb/wlc/*.xml` (`40` XML files total minus `VerseMap.xml`; excluding `x-ketiv` tokens to prevent K/Q double counts)
  - **NT Citations:** `sources/SR/SR.tsv` (`John 15:25`, `John 2:17`, `Rom 15:3`, `Matt 27:34`, `Matt 27:48`, `John 19:28–29`, `Rom 11:9–10`, `Acts 1:20`)
  - **DSS Bounds:** Zero unverified Qumran/Judean Desert fragment citations in `PSA 69–72`

---

## 1. Summary Verdict & Batch B12 Hard Locks

| Gate / Hard Lock | Expected (`brief_PSA.md`) | Verified Value | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `4` / `87` / `703` | `4` / `87` / `703` | **PASS** |
| Elohistic Psalter `H430` | Keep `God` (no harmonization to `Yahweh`) | `69`: `9`, `70`: `3`, `71`: `9`, `72`: `3` (`24` total) | **PASS** |
| `H3068` (`יְהֹוָה`) | `8` (`69:14, 17, 32, 34`; `70:2, 6`; `71:1`; `72:18`) | `8` (`YHWH` / `Yahweh` / `Yahweh`) | **PASS** |
| `H3069` (`יְהוִה`, standard `אֲדֹנָי יְהוִה`) | `3` (`69:7` + `צְבָאוֹת`; `71:5, 71:16`) | `3` (`Lord YHWH [of Hosts]` / `Lord Yahweh [of Hosts]` / `Sovereign Yahweh [of Hosts]`) | **PASS** |
| Total `YHWH` / `Yahweh` (`OAV`/`OLV`/`ODV`) | `11 / 11 / 11` | `11 / 11 / 11` (`0` all-caps `LORD`) | **PASS** |
| `H3050` (*Yah*) / `H7585` (*Sheol*) / `H5542` (*Selah*) | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| Prose vs. Poetry | `3` prose (`69:1`, `70:1`, `72:20` colophon; `0` `\n`) / `84` poetry (`71` Cat C, `72:1` Cat B `MT = EV`) | `3` prose / `84` poetry, exact `l_oav == l_olv == l_odv >= 2` parity on all `84` poetic vv | **PASS** |
| Ketiv / Qere (`3v/4p`) | `71:12` (`חישה`/`חוּשָׁה`), **`71:20` double** (`הראיתנו`/`הִרְאִיתַנִי` & `תחיינו`/`תְּחַיֵּינִי`), `72:17` (`ינין`/`יִנּוֹן`) | `3v/4p` — *Qere* in all 3 main tiers; both K & Q verbatim in `exegetical_note` (`72:17` K stem fixed) | **PASS (Edited)** |
| False `Sp2fs` (`2ms` pausal) | `1` (`71:23` `לָּךְ`) | Rendered masculine `you` across all 3 tiers & clearly noted | **PASS** |
| `72:18–19` Doxology & `70:2–6` Doublet (`40:14–18`) | Accurate main tiers & doublet variant notes | All 3 tiers & MT/doublet variant notes verified verbatim vs `Ps.xml` | **PASS** |
| `x-paseq` & Codex L Notes (`Ps.xml`) | `23` `x-paseq` tokens across `22` vv (`72:19` = `2×`); `69:9` `n="c"`; `71:4` `n="1"` | `22/22` vv (`23/23` markers, `0` false mentions); `69:9` `n="c"` & `71:4` `n="1"` noted accurately | **PASS** |
| BDB Roman-Numeral Homonyms & OSHB Sub-Tags | Exact match to `BrownDriverBriggs.xml` `mod=` & `LexicalIndex.xml` | **`3` genuine errors fixed (`69:14`, `71:9`, `71:23`)** | **PASS (Edited)** |
| Swete Greek NFC & Bare OXIA | `100%` NFC, `0` bare OXIA, verbatim match across `Psa 68–71` | `100%` NFC, `0` bare OXIA, verbatim match *(editorial `⸂⸆⸃` cleanly omitted at `72:4`)* | **PASS** |
| Hygiene Gates | Zero ASCII quotes, balanced curly quotes, zero single `[...]` in `OLV`/`ODV`, zero `*`/`_`, zero doubled words, zero `ODV` `shall`/contractions | `0` hygiene issues across all `87` vv | **PASS** |
| `auditor_model` | Keep `""` on all `4` chapters | `""` on `ch_69..72.json` | **PASS** |

---

## 2. Itemized Surgical Edits Applied (`5` Replacements Across `3` Chapters)

No edits were required in `ch_70.json` (all 6 verses, `Ps 40:14–18` doublet comparisons, Swete `69:1–6` superscription pull, `Ps 38:1` heading parallel, `x-paseq` notes, BDB `חוּשׁ I`, and divine-name counts passed clean). All edits are confined to `exegetical_note` — all main-tier translations (`analytical`, `literary`, `dynamic`) across all `87` verses passed full word-by-word Hebrew fidelity checks without change!

1. **`PSA 69:5` (`ch_69.json`, `exegetical_note`) — Cross-Reference Precision:**
   - **Before:** `Cola 1–2 (שֹׂנְאַי חִנָּם, ‘those who hate me without cause,’ חִנָּם H2600; cf. Ps 35:19; 40:13)`
   - **After:** `Cola 1–2 (cf. Ps 40:13 on the hairs of the head; שֹׂנְאַי חִנָּם, ‘those who hate me without cause,’ חִנָּם H2600; cf. Ps 35:19)`
   - **Source Verification:** In `Ps.xml`, `Ps 40:13` parallels colon 1 (`עָצְמוּ מִשַּׂעֲרוֹת רֹאשִׁי`), whereas `Ps 35:19` parallels `שֹׂנְאַי חִנָּם` (and `אֹיְבַי שֶׁקֶר`).

2. **`PSA 69:14` (`ch_69.json`, `exegetical_note`) — OSHB Strong’s Sub-Tag Error:**
   - **Before:** `BDB עָנָה I ‘answer me,’ H6030a`
   - **After:** `BDB עָנָה I ‘answer me,’ H6030b`
   - **Source Verification:** `BDB` `p.dt.aa` (`mod="I"`) is correct (`עָנָה`, *answer*), while `Ps.xml` (`Ps.69.14`) and `LexicalIndex.xml` tag *answer* as **`H6030b`** (`jpe`; `H6030a` = `jej`, `עוּן` *dwell*).

3. **`PSA 71:9` (`ch_71.json`, `exegetical_note`) — Critical BDB Roman-Numeral & Sub-Tag Error:**
   - **Before:** `כֹּחִי (BDB כֹּחַ I ‘my strength,’ H3581a, never homograph ‘chameleon’)`
   - **After:** `כֹּחִי (BDB כֹּחַ II ‘my strength,’ H3581b, never homograph כֹּחַ I ‘chameleon’)`
   - **Source Verification:** In `BrownDriverBriggs.xml`, `k.bb.ae` (`mod="I"`, `LexicalIndex` `fqw` = `H3581a`) is *chameleon*, whereas **`k.bd.ab` (`mod="II"`, `LexicalIndex` `fqx` = `H3581b`)** is *strength, power*. `Ps.xml` `Ps.71.9` explicitly reads `lemma="3581 b"`. *(Same homonym inversion fixed at `65:7` in Batch B11.)*

4. **`PSA 71:23` (`ch_71.json`, `exegetical_note`) — Erroneous BDB Roman Numeral:**
   - **Before:** `Piel תְּרַנֵּנָּה is BDB רָנַן II (‘shout for joy, ring out,’ H7442, never ‘overcome’)`
   - **After:** `Piel תְּרַנֵּנָּה is BDB רָנַן (‘shout for joy, ring out,’ H7442b, never distinct root רוּן H7442a ‘overcome’)`
   - **Source Verification:** In `BrownDriverBriggs.xml`, `t.de.aa` (`רָנַן`, *give a ringing cry*) has **no `mod=` Roman numeral** (not `רָנַן II`). `LexicalIndex.xml` separates distinct root `רוּן` (`lty` = `H7442a`, *overcome*) from `רָנַן` (`lzg` = `H7442b`, matching `Ps.xml` `Ps.71.23` `lemma="7442 b"`).

5. **`PSA 72:17` (`ch_72.json`, `exegetical_note`) — Ketiv Morphological Tag Precision:**
   - **Before:** `Ketiv ינין (Qal/Hiphil imperfect) vs Qere יִנּוֹן`
   - **After:** `Ketiv ינין (Hiphil jussive in OSHB) vs Qere יִנּוֹן`
   - **Source Verification:** `Ps.xml` `Ps.72.17` tags `<w type="x-ketiv" lemma="5125" morph="HVhj3ms">ינין</w>` (**Hiphil jussive 3ms**).

---

## 3. Verified Apparatus, Lexical & Frequency Checks (No Edits Needed)

### A. Swete LXX (`Psa 68–71`)
- All `87` verses (`Swete 68:1–37`, `69:1–6`, `70:1–24`, `71:1–20`) match the direct Swete CSV **100% verbatim** in NFC Greek with `0` bare OXIA.
- Editorial critical brackets `⸂⸆⸃` (`U+2E02 U+2E06 U+2E03`) before `τοῦ λαοῦ` in `Swete 71:4` (`MT 72:4`) are cleanly omitted in the readable quote.
- `69:18` (`Swete 68:18` omits colon 1), `70:1–2` (`Swete 69:1` pulls `εἰς τὸ Σῶσαί με Κύριον` into the heading), `71:1` (`Swete 70:1` Rechabite heading), `71:12` (`Swete 70:12` omits colon 2), `71:16` (`Κυρίου· Κύριε`), `71:21` (repeats `71:20` final clause), and `72:3–4` (shifts `ἐν δικαιοσύνῃ` into `71:4`) are all accurately documented.

### B. NT Citations (`sources/SR/SR.tsv`)
| OT Ref | NT Citation | `SR.tsv` Key | Verbatim Match |
|---|---|---|---|
| `69:5` | **John 15:25** (`Ἐμίσησάν με δωρεάν`) | `43015025` | **EXACT** |
| `69:10` | **John 2:17** (`Ὁ ζῆλος τοῦ οἴκου σου καταφάγεταί με`) | `43002017` | **EXACT** |
| `69:10` | **Rom 15:3** (`Οἱ ὀνειδισμοὶ τῶν ὀνειδιζόντων σε ἐπέπεσαν ἐπʼ ἐμέ`) | `45015003` | **EXACT** |
| `69:22` | **Matt 27:34** (`οἶνον μετὰ χολῆς μεμιγμένον`) | `40027034` | **EXACT** |
| `69:22` | **Matt 27:48** (`σπόγγον, πλήσας τε ὄξους... ἐπότιζεν αὐτόν`) | `40027048` | **EXACT** |
| `69:22` | **John 19:28–29** (`Διψῶ`; `ὄξους`) | `43019028–29` | **EXACT** |
| `69:23` | **Rom 11:9** (`Γενηθήτω ἡ τράπεζα αὐτῶν εἰς παγίδα, καὶ εἰς θήραν, καὶ εἰς σκάνδαλον, καὶ εἰς ἀνταπόδομα αὐτοῖς`) | `45011009` | **EXACT** |
| `69:24` | **Rom 11:10** (`Σκοτισθήτωσαν οἱ ὀφθαλμοὶ αὐτῶν, τοῦ μὴ βλέπειν, καὶ τὸν νῶτον αὐτῶν διὰ παντὸς σύγκαμψον`) | `45011010` | **EXACT** *(correctly preserves `σύγκαμψον` vs Swete `σύνκαμψον`)* |
| `69:26` | **Acts 1:20** (`Γενηθήτω ἡ ἔπαυλις αὐτοῦ ἔρημος, καὶ μὴ ἔστω ὁ κατοικῶν ἐν αὐτῇ`) | `44001020` | **EXACT** |

### C. Remaining BDB Roman-Numeral Homonyms Verified (`BrownDriverBriggs.xml` `mod=`)
- `69:3, 16` `שִׁבֹּלֶת I` (`v.as.ac`, `H7641a`) vs `II` (`v.as.ad`) — **EXACT**
- `69:5` `עָצֹם I` (`p.eq.aa`, `H6105a`) vs `עָצַם II` (`p.er.aa`) — **EXACT**
- `69:9` `זוּר I` (`g.ay.aa`, `H2114a`) — **EXACT**
- `69:14` `חֶסֶד I` (`h.ed.ab`, `H2617a`) vs `II` (`h.ee.ab`) — **EXACT**
- `69:27` `חָלָל I` (`h.cs.ab`, `H2491a`) vs `II` (`h.ct.ac`) — **EXACT**
- `69:29` `מָחָה I` (`m.bl.aa`, `H4229a`) vs `III` (`m.bn.ad`) — **EXACT**
- `69:31` `הָלַל II` (`e.bp.aa`, `H1984b`) — **EXACT**
- `70:2, 71:12` `חוּשׁ I` (`h.bn.aa`, `H2363a`) vs `II` (`h.bo.aa`) — **EXACT**
- `71:3` `מְצוּדָה II` (`r.ax.aj`, `H4686b`) vs `I` (`r.ax.ah`) — **EXACT**
- `71:4` `חָמַץ III` (`h.dm.aa`, `H2556c`) vs `I` (`h.dk.aa`) — **EXACT**
- `71:9, 11, 18` `עָזַב I` (`p.bv.aa`, `H5800a`) vs `II` (`p.bw.aa`) — **EXACT**
- `71:13` `עָטָה I` (`p.cb.aa`, `H5844a`) vs `II` (`p.cc.aa`) — **EXACT**
- `71:22` `נֵבֶל II` (`n.am.ac`, `H5035b`) vs `I` (`n.am.ab`) — **EXACT**
- `72:8` `רָדָה I` (`t.az.aa`, `H7287a`) vs `II` (`t.ba.aa`) — **EXACT**

### D. 39-Book WLC Hapax & Frequency Audit (Excluding `x-ketiv` & `VerseMap.xml`)
| Ref | Token / Strong’s | Note Claim | Verified WLC Count | Status |
|---|---|---|---|---|
| `69:3` | `יָוֵן` (`H3121`) | `only here and Ps 40:3` | `2` (`Ps 40:3; 69:3`) | **EXACT** |
| `69:3` | `מָעֳמָד` (`H4613`) | `biblical hapax` | `1` (`Ps 69:3`) | **EXACT** |
| `69:16` | `אָטַר` (`H332`) | `biblical hapax verb` | `1` (`Ps 69:16`) | **EXACT** |
| `69:21` | `נוּשׁ` (`H5136`) | `biblical hapax verb` | `1` (`Ps 69:21`) | **EXACT** |
| `69:22` | `בָּרוּת` (`H1267`) | `biblical hapax` | `1` (`Ps 69:22`) | **EXACT** |
| `69:26` | `טִירָה` (`H2918`) | `7× OT` | `7` (`Gen 25:16; Num 31:10; 1Chr 6:39; Ps 69:26; Song 8:9; Ezek 25:4; 46:23`) | **EXACT** |
| `69:32` | `מַקְרִן` (`H7160`) | `rare Hiphil` | `4` (`Exod 34:29, 30, 35` Qal; `Ps 69:32` sole Hiphil) | **EXACT** |
| `70:1` | `לְהַזְכִּיר` | `shared solely with Ps 38:1` | `2` (`Ps 38:1; 70:1`) | **EXACT** |
| `71:4` | `חָמַץ III` (`H2556c`) | `biblical hapax` | `1` (`Ps 71:4`; `6` total across `H2556a/b/c`) | **EXACT** |
| `71:6` | `גָּזָה` (`H1491`) | `biblical hapax` | `1` (`Ps 71:6`) | **EXACT** |
| `71:15` | `סְפֹרוֹת` (`H5615`) | `biblical hapax` | `1` (`Ps 71:15`) | **EXACT** |
| `71:22` | `קְדוֹשׁ יִשְׂרָאֵל` | `only 3× in Psalms` | `3` (`Ps 71:22; 78:41; 89:19`) | **EXACT** |
| `72:1` | `לִשְׁלֹמֹה` (`H8010`) | `only two Solomon psalms` | `2` (`Ps 72; 127`) | **EXACT** |
| `72:6` | `זַרְזִיף` (`H2222`) | `biblical hapax` | `1` (`Ps 72:6`) | **EXACT** |
| `72:10` | `אֶשְׁכָּר` (`H814`) | `only here and Ezek 27:15` | `2` (`Ezek 27:15; Ps 72:10`) | **EXACT** |
| `72:16` | `פִּסָּה` (`H6451`) | `biblical hapax` | `1` (`Ps 72:16`) | **EXACT** |
| `72:17` | `נוּן` (`H5125`, Q `יִנּוֹן`) | `biblical hapax` | `1` (`Ps 72:17` Qere; K excluded) | **EXACT** |
| `72:20` | Books III–V `לְדָוִד` headings | `Ps 86; 101; 103; 108–110; 122; 124; 131; 133; 138–145` | `18` superscriptions (`Ps 132:1` is body object, not heading) | **EXACT** |

---

## 4. Post-Edit Verification Results

- **`verify_wisdom.verify_range("PSA", range(69, 73))`:**
  ```text
  {'book': 'PSA', 'chapters': 4, 'verses': 87,
   'issues': ['PSA 69: missing auditor_model', 'PSA 70: missing auditor_model', 'PSA 71: missing auditor_model', 'PSA 72: missing auditor_model'],
   'warnings': [], 'info': [],
   'h3068': 8, 'h3069': 3, 'h3050': 0,
   'oav_yhwh': 11, 'olv_yahweh': 11, 'odv_yahweh': 11,
   'poetry': 84, 'sheol_ok': 0, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 4, 'auditor_ok': 0}
  ```
  - **Result:** **PASS** — ONLY the `4` expected `missing auditor_model` notices; `0` other issues, `0` warnings!
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `ch_69`: `auditor_model=""`, `errs=[]`, `warns=[]`
  - `ch_70`: `auditor_model=""`, `errs=[]`, `warns=[]`
  - `ch_71`: `auditor_model=""`, `errs=[]`, `warns=[]`
  - `ch_72`: `auditor_model=""`, `errs=[]`, `warns=[]`
  - **Result:** **PASS** — `errs=[]`, `warns=[]` on all `4` chapters!
