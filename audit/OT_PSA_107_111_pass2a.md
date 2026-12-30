# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B20: Chapters 107–111

- **Corpus / Book:** Psalms (`PSA`, #19), Book V opening (`107–111`)
- **Scope:** `5` chapters, `105` verses (`43 + 14 + 31 + 7 + 10`), `743` WLC tokens (`278 + 99 + 227 + 65 + 74`)
- **Governance:** `CHARTER.md` (v2.0) & `data\ot\PSA\brief_PSA.md` (§1, §4–§7)
- **Status:** **PASS — `12` surgical `exegetical_note` edits applied in place** (`auditor_model` deliberately retained as `""` on all `5` files pending final Pass 3 sign-off)

---

## 1. Hard-Lock Verification Matrix

| Metric / Hard Lock | Required (`brief_PSA.md`) | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `5` ch / `105` vv / `743` tok | `5` ch / `105` vv / `743` tok (`107`: 278, `108`: 99, `109`: 227, `110`: 65, `111`: 74) | PASS |
| `H3068` (`יְהוָה`) | `26` | `26` (`107`: 12, `108`: 1, `109`: 6, `110`: 3, `111`: 4) | PASS |
| `H3069` (`יְהוִה` inverted) | `1` (`109:21`) | `1` (`109:21`: `OAV` `YHWH my Lord` [zero brackets], `OLV` `Yahweh my Lord`, `ODV` `Yahweh my Sovereign`) | PASS |
| Total `YHWH`/`Yahweh` (`OAV`/`OLV`/`ODV`) | `27 / 27 / 27` | `27 / 27 / 27` (`0` all-caps `LORD` in main tiers) | PASS |
| `H3050` (*Yah*) | `1` (`111:1` `הַלְלוּ יָהּ`) | `1` (`111:1`: `OAV`/`OLV` `Praise Yah!`, `ODV` `Hallelujah!`) | PASS |
| `110:1` `H3068` vs. `H113` | `YHWH`/`Yahweh` vs. lowercase `my lord` | `OAV`: `Oracle of YHWH to my lord:`; `OLV`: `The oracle of Yahweh to my lord:`; `ODV`: `Yahweh declares to my lord:` (`H136` divine `Lord` reserved for `110:5`!) | PASS |
| `Sheol` / `Selah` / `K/Q` | `0 / 0 / 0` | `0 / 0 / 0` | PASS |
| Prose vs. Poetry | `1` prose / `104` poetry | `1` prose (`108:1`, `is_poetry: false`, `0` `\n`) / `104` poetry (`109:1, 110:1` Cat B; `107, 111` Cat C; exact line parity) | PASS |
| `PSA 111` 22-Colon Acrostic | `v.1` = 3L, `vv.2–8` = 2L, `vv.9–10` = 3L | Verified exact `א–ת` (`22/22` cola outside `הַלְלוּ יָהּ` frame on `111:1` Line 1) | PASS |
| `x-reversednun` (`n="8"`) | `7` (`107:20–25, 39`) | `7/7` verified in `Ps.xml` and documented in `107:20–25, 39` | PASS |
| `x-paseq` | All `14` verified w/ preceding word | `14/14` verified in `Ps.xml`; `9` notes enriched with exact preceding word (see §3) | PASS |
| `n="c"` accent notes | All `4` verified | `4/4` verified (`109:12, 109:19, 110:3, 111:10`) | PASS |
| Swete LXX (`Psa 106–110`) | Direct CSV, NFC, `0` bare OXIA | `100/105` full parenthetical verbatim matches + `5/105` exact inline `v.1` citations (`107:1–111:1`); `0` bare OXIA (odd `U+1F71..1F7D`), `100%` NFC | PASS |
| Formatting / Charter Gates | Clean curly quotes, no `[...]` in `OLV`/`ODV`, no `*`/`_`, no doubled words, no `ODV` `shall`/contractions | `0` ASCII quotes, `0` unbalanced double quotes (`108:8` opens `“`, `108:10` closes `”`), `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions, `0` leprosy terms | PASS |
| `auditor_model` | Keep `""` | `""` on all `5` files (`ch_107.json`–`ch_111.json`) | PASS |

---

## 2. Source & Apparatus Verification Detail

### 2.1 `x-paseq` Verification (`14/14` in `sources/morphhb/wlc/Ps.xml`)

| Ref | Preceding WLC Word | Pre-Audit Note Status | Action Taken |
|---|---|---|---|
| `108:4` | `בָעַמִּ֥ים` | Generic (`With Masoretic paseq in WLC`) | Added `after בָעַמִּים` |
| `108:8` | `אֱלֹהִ֤ים` | Generic | Added `after אֱלֹהִים` |
| `108:9` | `גִלְעָ֨ד` | Generic | Added `after גִלְעָד` |
| `108:10` | `מוֹאָ֤ב` | Generic | Added `after מוֹאָב` |
| `109:14` | `יִזָּכֵ֤ר` | Generic | Added `after יִזָּכֵר` |
| `109:16` | `אֲשֶׁ֤ר` | Generic | Added `after אֲשֶׁר` |
| `109:21` | `וְאַתָּ֤ה` | Generic | Added `after וְאַתָּה` |
| `109:25` | `וַאֲנִ֤י` | Generic | Added `after וַאֲנִי` |
| `109:28` | `קָ֤מוּ` | Generic | Added `after קָמוּ` |
| `110:1` | `יְהוָ֨ה` | Exact (`after יְהוָה`) | Confirmed |
| `110:4` | `יְהוָ֨ה` | Exact (`after יְהוָה`) | Confirmed |
| `111:1` | `יָ֨הּ` | Exact (`after יָהּ`) | Confirmed |
| `111:9` | `פְּד֤וּת` | Exact (`after פְּדוּת`) | Confirmed |
| `111:10` | `חָכְמָ֨ה` | Exact (`after חָכְמָה`) | Confirmed |

### 2.2 BDB Roman-Numeral Homonym Audit (`sources/HebrewLexicon/BrownDriverBriggs.xml`)

| Ref | Cited Entry | Actual BDB XML (`id`, `mod=`, gloss) | Result |
|---|---|---|---|
| `107:5` | `עָטַף III` (`H5848`) | `p.cg.aa`, `mod='III'` (*be feeble, faint*) | PASS |
| **`107:17`** | **`עָנָה II` (`H6031`)** | `p.du.aa` `mod='II'` (*be occupied*); **`p.dv.aa` `mod='III'` (*be bowed down, afflicted*)** | **FIXED → `BDB עָנָה III`** |
| `108:3` | `נֵבֶל II` (`H5035`) | `n.am.ac`, `mod='II'` (*harp, lute*; `I` = *skin-bottle*) | PASS |
| `109:1` | `חָרַשׁ II` (`H2790`) | `h.gl.aa`, `mod='II'` (*be silent, dumb*; `I` = *cut in, engrave*) | PASS |
| `109:11` | `נָשָׁה I` (`H5383`) / `II` (`H5382`) | `n.ft.aa` `mod='I'` (*lend, creditor*); `n.fu.aa` `mod='II'` (*forget*) | PASS |
| `109:22` | `חָלַל I` (`H2490`) | `h.cs.aa`, `mod='I'` (*bore, pierce*; `II` = *pipe*, `III` = *profane*) | PASS |
| `109:23` | `נָעַר II` (`H5287`) | `n.eh.aa`, `mod='II'` (*shake, shake out*; `I` = *growl*) | PASS |
| `110:2` | `רָדָה I` (`H7287`) | `t.az.aa`, `mod='I'` (*have dominion, rule*; `II` = *scrape out*) | PASS |
| **`111:6`** | **`BDB כֹּחַ I` (`H3581`)** | `k.bb.ae` `mod='I'` (*chameleon*); **`k.bd.ab` `mod='II'` (*strength, power*)** | **FIXED → `BDB כֹּחַ II`** |

### 2.3 WLC 40-File Frequency / Hapax Audit (Zero K/Q Double Counts)

| Ref | Lemma / Form | Claim in Note | Verified Count Across `40` WLC XMLs | Status |
|---|---|---|---|---|
| `107:20` | `H7825` `שְׁחִית` | Elsewhere only `Lam 4:20` | `2` (`Ps.107.20`, `Lam.4.20`) | PASS |
| `107:29` | `H1827` `דְּמָמָה` | Rare (`1 Kgs 19:12; Job 4:16`) | `3` (`1Kgs.19.12`, `Job.4.16`, `Ps.107.29`) | PASS |
| `107:30` | `H4231` `מָחוֹז` | OT hapax | `1` (`Ps.107.30`) | PASS |
| `107:34` | `H4420` `מְלֵחָה` | Only here, `Job 39:6`, `Jer 17:6` | `3` (`Jer.17.6`, `Job.39.6`, `Ps.107.34`) | PASS |
| `107:39` | `H6115` `עֹצֶר` | Rare noun | `3` (`Isa.53.8`, `Prov.30.16`, `Ps.107.39`) | PASS |
| `109:19` | `H4206` `מֵזַח` | Elsewhere only `Isa 23:10`, `Job 12:21` | `3` (`Isa.23.10`, `Job.12.21`, `Ps.109.19`) | PASS |
| `109:23` | `H1980` Niphal `הָלַךְ` | Unique Niphal | `1` (`Ps.109.23` `נֶהֱלָכְתִּי`, `HVNp1cs`) | PASS |
| `110:3` | `H4891` `מִשְׁחָר` | OT hapax | `1` (`Ps.110.3`) | PASS |

### 2.4 NT Citations (`sources/SR/SR.tsv`), DSS Bounds & Cross-References

- **SR-GNT Verified Verbatim:**
  - `109:8` → **`Acts 1:20`** (`“Γέγραπται γὰρ ἐν βίβλῳ Ψαλμῶν, ‘Γενηθήτω ἡ ἔπαυλις αὐτοῦ ἔρημος, καὶ μὴ ἔστω ὁ κατοικῶν ἐν αὐτῇ’, καί, ‘Τὴν ἐπισκοπὴν αὐτοῦ, λαβέτω ἕτερος.’”`): exact match.
  - `110:1` → **`Matt 22:44`** (`Εἶπεν Κύριος τῷ Κυρίῳ μου... ὑποκάτω τῶν ποδῶν σου`), **`Mark 12:36`**, **`Luke 20:42–43`**, **`Acts 2:34–35`** (`ὑποπόδιον`), **`Heb 1:13`** (comma preserved): exact match.
  - `110:4` → **`Heb 5:6`**, **`Heb 7:17`** (`“Σὺ ἱερεὺς εἰς τὸν αἰῶνα κατὰ τὴν τάξιν Μελχισέδεκ.”`), **`Heb 7:21`** (`“Ὤμοσεν Κύριος, καὶ οὐ μεταμεληθήσεται, ‘Σὺ ἱερεὺς εἰς τὸν αἰῶνα’”`): exact match.
  - `111:9` → **`Luke 1:68`** (`ἐποίησεν λύτρωσιν τῷ λαῷ αὐτοῦ`): exact match.
  - Also verified allusions: `John 15:25` (`109:3`), `Matt 27:39` / `Mark 15:29` (`109:25`).
- **DSS Bounds:** Zero unverified Qumran/DSS fragment citations across all `105` notes (the sole regex hit for “Dead Sea” was geographic `Dead Sea / Sodom motif` in `107:34`).
- **OT Doublet & Cross-Reference Audit:** All `13` doublet pairs of `PSA 108` vs. `57:8–12` and `60:7–14` verified directly against `Ps.xml` (`108:8, 13, 14` consonantally identical; `108:4` replaces `אֲדֹנָי` with `יְהוָה` and adds `וַ`; `108:7` fixes `60:7` K/Q to `וַעֲנֵנִי`; `108:10` flips `60:10` `הִתְרֹעָעִי` to `אֶתְרוֹעָע`; `108:11` substitutes `מִבְצָר` for `מָצוֹר`; `108:12` omits `אַתָּה`). All `24` spot-checked OT cross-references (`Deut 29:22 [EV 29:23]`, `Jonah 2:8 [EV 2:7]`, `Exod 22:23 [EV 22:24]`, `Ps 69:26 [EV 69:25]`, `Ps 69:5 [EV 69:4]`, `Ps 68:22 [EV 68:21]`, etc.) follow exact MT versification.
- **`Swete 59:8` / `59:14` double-check (cited in `108:8, 14`):** Verified `Ἀγαλλιάσομαι` (`Psa.59:8`) and `τοὺς θλίβοντας ἡμᾶς` (`Psa.59:14`) verbatim from Swete CSVs.
- **Note on `PSA 108:4`:** `H430 = 6` in `Ps 108` (`vv. 2, 6, 8, 12 [2×], 14`) and `H3068 = 1` (`v. 4`), matching `108:1, 4` notes. `H3068/69 = 7` in `Ps 109` (`vv. 14, 15, 20, 21 [H3069], 26, 27, 30`), matching `109:14, 21` notes.

---

## 3. Itemized Edits Applied (`12` Surgical Edits, `exegetical_note` Only)

| File | Verse | Type | Summary of Edit |
|---|---|---|---|
| `ch_107.json` | `107:17` | **BDB homonym error** | Corrected `עָנָה II ‘be afflicted, bring affliction upon oneself,’ H6031` → `BDB עָנָה III ‘be bowed down, afflicted,’ H6031` (`p.dv.aa`, `mod='III'`). |
| `ch_108.json` | `108:4` | `x-paseq` precision | Specified exact preceding word: `after בָעַמִּים`. |
| `ch_108.json` | `108:8` | `x-paseq` precision | Specified exact preceding word: `after אֱלֹהִים`. |
| `ch_108.json` | `108:9` | `x-paseq` precision | Specified exact preceding word: `after גִלְעָד`. |
| `ch_108.json` | `108:10` | `x-paseq` precision | Specified exact preceding word: `after מוֹאָב`. |
| `ch_109.json` | `109:14` | `x-paseq` precision | Specified exact preceding word: `after יִזָּכֵר`. |
| `ch_109.json` | `109:16` | `x-paseq` precision | Specified exact preceding word: `after אֲשֶׁר`. |
| `ch_109.json` | `109:21` | `x-paseq` precision | Specified exact preceding word: `after וְאַתָּה`. |
| `ch_109.json` | `109:25` | `x-paseq` precision | Specified exact preceding word: `after וַאֲנִי`. |
| `ch_109.json` | `109:28` | `x-paseq` precision | Specified exact preceding word: `after קָמוּ`. |
| `ch_109.json` | `109:29` | **Lexical count precision** | Corrected `the third occurrence of שׂוֹטְנַי (‘my accusers,’ H7853; vv. 4, 20, 29)` → `the second occurrence of substantival participle שֹׂטְנַי / שׂוֹטְנַי (‘my accusers,’ vv. 20, 29; third occurrence of verbal root שׂטן H7853 after finite verb יִשְׂטְנוּנִי in v. 4, alongside noun שָׂטָן H7854 in v. 6)`. |
| `ch_111.json` | `111:6` | **BDB homonym error** | Corrected `BDB כֹּחַ I H3581` → `BDB כֹּחַ II H3581` (`k.bd.ab`, `mod='II'`; flagged `‘chameleon’` explicitly as `BDB כֹּחַ I`). |

---

## 4. Post-Edit Automated Verification

- **`verify_wisdom.verify_range("PSA", range(107, 112))`:**
  - `chapters: 5`, `verses: 105`, `poetry: 104`, `h3068: 26`, `h3069: 1`, `h3050: 1`, `oav_yhwh: 27`, `olv_yahweh: 27`, `odv_yahweh: 27`, `sheol_ok: 0`, `kq_ok: 0`, `kq_total: 0`, `warnings: []`, `info: []`.
  - `issues`: **ONLY** the `5` expected `missing auditor_model` notices (`PSA 107`–`PSA 111`).
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 107`: `errs=[], warns=[], auditor_model=''`
  - `PSA 108`: `errs=[], warns=[], auditor_model=''`
  - `PSA 109`: `errs=[], warns=[], auditor_model=''`
  - `PSA 110`: `errs=[], warns=[], auditor_model=''`
  - `PSA 111`: `errs=[], warns=[], auditor_model=''`
- **Post-edit hygiene assertions:** `0` ASCII quotes, `0` markdown `*`/`_`, `100%` NFC, `0` bare OXIA across all `4` fields of all `105` verses.

---

*Ready for Pass 2B / Pass 3 review.*
