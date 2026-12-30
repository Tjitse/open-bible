# Pass 2A Word-by-Word Fidelity Audit — Psalms (`PSA`) 119:89–176 (*Lamedh*–*Taw*)

- **Target File (edited in place):** `json/ot/PSA/ch_119.json`
- **Strict Scope Guard:** **Verses `89–176` ONLY** (final 11 acrostic stanzas: *Lamedh* `89–96` through *Taw* `169–176`). Zero modifications to `vv.1–88`, `pericopes`, glossary, or any other file.
- **`auditor_model` Stamp:** Preserved as `""` (Pass 3 on `119:89–176` applies the final stamp).
- **Primary Sources Verified Against:**
  - `data\ot\PSA\ch_119.json` & `sources\morphhb\wlc\Ps.xml` (MT/WLC)
  - `sources\HebrewLexicon\BrownDriverBriggs.xml` (`mod=` Roman-numeral check)
  - `sources\LXX-Swete-1930\{00-Swete_versification,01-Swete_word_with_punctuations}.csv` (`PSA 119:89–176 → Swete 118:89–176`; JSON `lxx_text` NOT used)
  - `data\ot\PSA\brief_PSA.md`, `CHARTER.md` v2.0, & `audit/OT_PSA_119_1_88_pass2a.md`
  - All 39 OT book JSONs (`data/ot/*/*.json`) for corpus frequency / hapax & cross-reference verification, plus `data/nt/*/*.json` for all 5 `SR:` NT Greek quotes

---

## 1. Executive Summary

- **Total Verses Audited Word-by-Word:** `88` (`119:89–176`)
- **Surgical Edits Applied:** **`17` edits across `15` unique verses** (`12` `analytical` [`OAV`] + `5` `exegetical_note`; `v.92` and `v.174` each received both an `OAV` and a note edit):
  - **`12` `OAV` Torah-synonym lock edits (`vv. 92, 97, 109, 113, 126, 136, 142, 150, 153, 163, 165, 174`):** Harmonized `H8451` (`תּוֹרָה`) in `OAV` from `law` → `instruction`, matching `vv.1–88` (`13/13` `instruction`) for **`25/25`** whole-chapter lock (`OAV`: `instruction`, `OLV`: `law`, `ODV`: `instruction`).
  - **`5` `exegetical_note` factual/BDB/morphological fixes (`vv. 91, 92, 102, 107, 174`):**
    - `119:91`: Noted `עֲבָדֶיךָ` (`H5650`) is the lone plural occurrence in `Ps 119` (`1×` plural vs. `13×` singular; harmonizing with Part 1 `v.17`).
    - `119:92`: Fixed false consistency claim (`locked consistently as ‘law’ in OAV/OLV` → `‘instruction’ in OAV/ODV and ‘law’ in OLV`).
    - `119:102`: Fixed non-existent BDB Roman numeral `יָרָה III` → `יָרָה H3384, BDB j.di.aa [no mod=III]`.
    - `119:107`: Fixed wrong BDB homonym numeral `עָנָה IV ‘be occupied’` → `עָנָה II ‘be occupied’` (`p.du.aa`, `mod='II'`; `IV` is *sing*).
    - `119:174`: Fixed false morphological claim `and participle in v. 40` → `and Qal Qatal תָּאַבְתִּי in v. 40` (`HVqp1cs`, NOT a participle).
- **Byte-Exact Preservation Guard (`vv.1–88` & `pericopes`):** **PASS (all four SHA-256 hashes identical before and after).**
- **File Byte Delta:** `198,398` → `198,624` bytes (`+226` bytes; LF-only, no trailing newline preserved).

---

## 2. Itemized Before / After Edit Table (`17` Surgical Edits)

| # | Ref | Field | Before | After | Source Rationale |
|---:|---|---|---|---|---|
| 1 | **`119:91`** | `exegetical_note` | `הַכֹּל עֲבָדֶיךָ (‘the whole/all things are your servants,’ H3605 + H5650)` | `הַכֹּל עֲבָדֶיךָ (‘the whole/all things are your servants,’ H3605 + H5650—the lone plural occurrence of עֶבֶד in Ps 119 vs. 13× singular)` | Harmonizes with Part 1 `v.17` fix: WLC `PSA 119` contains `14×` `H5650` (`13×` sg. + `1×` pl. `עֲבָדֶיךָ` at `v.91`). |
| 2 | **`119:92`** | `analytical` (`OAV`) | `If-not your law [had been] my delights,` | `If-not your instruction [had been] my delights,` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88` (`13/13` `instruction`). |
| 3 | **`119:92`** | `exegetical_note` | `locked consistently as ‘law’ in OAV/OLV and ‘instruction’ in ODV across Ps 119` | `locked consistently as ‘instruction’ in OAV/ODV and ‘law’ in OLV across Ps 119` | Fixes false lock description to match actual `vv.1–176` tier lock (`25/25`). |
| 4 | **`119:97`** | `analytical` (`OAV`) | `How I love your law!` | `How I love your instruction!` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 5 | **`119:102`** | `exegetical_note` | `(יָרָה III H3384, ‘teach, instruct,’` | `(יָרָה H3384, BDB j.di.aa [no mod=III], Hiphil ‘direct, teach, instruct,’` | BDB XML check: `יָרָה` is `j.di.aa` with `mod=''` (no `יָרָה III` exists in BDB; matches Part 1 `v.33`). |
| 6 | **`119:107`** | `exegetical_note` | `עָנָה IV ‘be occupied’` | `עָנָה II ‘be occupied’` | BDB XML check: `p.du.aa mod='II'` is *be occupied; busied with* (`p.dw.aa mod='IV'` is *sing*). |
| 7 | **`119:109`** | `analytical` (`OAV`) | `yet your law I have not forgotten.` | `yet your instruction I have not forgotten.` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 8 | **`119:113`** | `analytical` (`OAV`) | `and your law I love.` | `and your instruction I love.` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 9 | **`119:126`** | `analytical` (`OAV`) | `they have broken your law!` | `they have broken your instruction!` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 10 | **`119:136`** | `analytical` (`OAV`) | `because they have not kept your law.` | `because they have not kept your instruction.` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 11 | **`119:142`** | `analytical` (`OAV`) | `and your law [is] truth.` | `and your instruction [is] truth.` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 12 | **`119:150`** | `analytical` (`OAV`) | `from your law they are far-off.` | `from your instruction they are far-off.` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 13 | **`119:153`** | `analytical` (`OAV`) | `for your law I have not forgotten.` | `for your instruction I have not forgotten.` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 14 | **`119:163`** | `analytical` (`OAV`) | `[but] your law I love.` | `[but] your instruction I love.` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 15 | **`119:165`** | `analytical` (`OAV`) | `Abundant peace [belongs] to those-loving your law,` | `Abundant peace [belongs] to those-loving your instruction,` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 16 | **`119:174`** | `analytical` (`OAV`) | `and your law [is] my delights.` | `and your instruction [is] my delights.` | Harmonizes `H8451` (`תּוֹרָה`) in `OAV` with `vv.1–88`. |
| 17 | **`119:174`** | `exegetical_note` | `and participle in v. 40, forging an internal Ps 119 inclusio` | `and Qal Qatal תָּאַבְתִּי in v. 40, forging an internal Ps 119 inclusio` | Factual morphological error fixed: WLC `119:40` is `תָּאַבְתִּי` (`HVqp1cs`, Qal Qatal 1cs), NOT a participle. |

---

## 3. Hard Locks & Charter v2.0 Gate Audit (`119:89–176`)

| Check | Expected | Verified Result | Status |
|---|---|---|---|
| Verse count & poetry | `88` poetic (`prose=0`) | `88/88` `is_poetry: true`; exact line parity `l_oav == l_olv == l_odv == 2` on `88/88` | **PASS** |
| Acrostic stanzas | `11` stanzas × `8` vv (*Lamedh*–*Taw*) | `Lamedh` (`89–96`) through `Taw` (`169–176`); *Shin* stanza verified in `Ps.xml` (`161, 162, 166` = `שׂ` U+05C2; `163–165, 167–168` = `שׁ` U+05C1) | **PASS** |
| `H3068` (`יְהֹוָה`) | `13` (`OAV`: `YHWH`, `OLV/ODV`: `Yahweh`) | `H3068 = 13` (`vv. 89, 107, 108, 126, 137, 145, 149, 151, 156, 159, 166, 169, 174`); `OAV YHWH = 13`, `OLV Yahweh = 13`, `ODV Yahweh = 13` (whole-chapter total `24`) | **PASS** |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | **PASS** |
| All-caps `LORD` | `0` | `0` across all 4 fields | **PASS** |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | **PASS** |
| Straight ASCII quotes (`'`/`"`) | `0` | `0` across all 4 fields | **PASS** |
| Curly quote balance | `100%` balanced | `0` unbalanced double or single curly quotes across all 88 verses | **PASS** |
| Markdown italics/asterisks in notes | `0` | `0` | **PASS** |
| `ODV` `shall` / contractions | `0` / `0` | `0` / `0` | **PASS** |
| Doubled words | `0` | `0` | **PASS** |
| Ketiv / Qere (`119:147`, `119:161`) | `2/2` verbatim with `Ps.xml` | `147`: Ketiv `לדבריך` / Qere `לִדְבָרְךָ` (Swete `εἰς τοὺς λόγους σου`); `161`: Ketiv `ומדבריך` / Qere `וּמִדְּבָרְךָ` (Swete `ἀπὸ τῶν λόγων σου`). Both follow Qere in primary tiers | **PASS** |
| `119:160` `רֹאשׁ` (`H7218`) | *sum / totality / head* | `OAV`: `[The] sum [head] of your word [is] truth,`; `OLV`: `The very sum of your word is truth,`; `ODV`: `The entirety of your word is utterly true,`; note explains `רֹאשׁ I` vs. OSHB `Rôsh` and Swete `ἀρχὴ` | **PASS** |
| `119:130` `מֵבִין` (`H995`) | Hiphil participle (NOT imperative) | Confirmed `HVhrmsa` in WLC, rendered as participle across all 3 tiers (`giving-understanding` / `imparting discernment` / `giving clear understanding`), and correctly parsed in note | **PASS** |
| `119:91` `עֲבָדֶיךָ` (`H5650`) | Plural (`1×` pl. vs. `13×` sg.) | Confirmed `HNcmpc/Sp2ms`; note updated to flag lone plural occurrence in `Ps 119` | **PASS** |
| `119:99` raphe `לִֽֿי` | WLC raphe verified | Confirmed U+05BF on `ל` in `Ps.xml` | **PASS** |
| `119:133` `תַּשְׁלֶט` / `119:171` `תַּבַּעְנָה` / `119:175` `וּמִשְׁפָּטֶךָ` | Morph anomalies noted | All verified verbatim in `Ps.xml`: `133` `HVhj3fs`, `171` `HVhi3fs` (for 3fp `-nâ`), `175` sg. `HC/Ncmsc/Sp2ms` + 3mp `HVqi3mp/Sp1cs` | **PASS** |
| WLC `x-paseq` positions | `3` in `vv.89–176` | `104`: after `שָׂנֵ֤אתִי`; `128`: after `כֵּ֤ן` (`עַל־כֵּן`); `156`: after `רַבִּ֥ים` (between `רַבִּים` and `יְהוָה`) — **3/3 EXACT** | **PASS** |
| `Sp2fs` / `HTa` tags | `0` / `0` | `0` / `0` | **PASS** |
| `auditor_model` | `""` | `""` | **PASS** |

---

## 4. BDB (`BrownDriverBriggs.xml` `mod=`), OSHB Gloss Traps & 39-Book WLC Verification

| Verse(s) | Lemma / Form | BDB Entry (`id` / `mod=`) | Verified Result |
|---|---|---|---|
| `v.102` | `יָרָה` (`H3384`) | `j.di.aa` **`mod=''`** (`throw; shoot`; Hi. *direct, teach*) | **FIXED** (removed non-existent `III`) |
| `v.107` | `עָנָה III` (`H6031`) vs. `עָנָה II` | `p.dv.aa` `mod='III'` (*afflicted*) vs. `p.du.aa` **`mod='II'`** (*be occupied*) | **FIXED** (`IV` → `II`) |
| `v.113` | `סֵעֵף II` (`H5588`) | `o.bz.af` `mod='II'` (*divided; half-hearted*) vs. `o.bz.ad` `mod='I'` (*lop off boughs*) | **EXACT** |
| `v.118` | `סָלָה I` (`H5541`) | `o.bl.aa` `mod='I'` (*make light of, toss aside*) vs. `o.bm.aa` `mod='II'` (*weigh, balance*) | **EXACT** |
| `v.124, 149, 159` | `חֶסֶד I` (`H2617`) | `h.ed.ab` `mod='I'` (*goodness, kindness*) vs. `h.ee.ab` `mod='II'` (*shame, reproach*) | **EXACT** |
| `v.126` | `פָּרַר I` (`H6565`) | `q.dl.aa` `mod='I'` (*break, frustrate*) vs. `q.dm.aa` `mod='II'` (*split, divide*) | **EXACT** |
| `v.131` | `שָׁאַף I` (`H7602`) | `v.ai.aa` `mod='I'` (*gasp, pant*) vs. `v.aj.aa` `mod='II'` (*crush, trample on*) | **EXACT** |
| `v.132` | `חָנַן I` (`H2603`) | `h.dz.aa` `mod='I'` (*shew favour, be gracious*) vs. `h.ea.aa` `mod='II'` (*be loathsome*) | **EXACT** |
| `v.139, 157` | `צַר III` (`H6862`) | `r.ea.ab` `mod='III'` (*adversary, foe*) vs. `r.eb.ab` `mod='IV'` (*pebble, flint*) | **EXACT** |
| `v.143` | `צַר II` (`H6862`) | `r.dz.ac` `mod='II'` (*straits, distress*) vs. `r.eb.ab` `mod='IV'` (*pebble, flint*) | **EXACT** |
| `v.160` | `רֹאשׁ I` (`H7218`) | `t.ad.aa` `mod='I'` (*head, sum*) vs. `t.ad.al` `mod='IV'` (*Rôsh*) | **EXACT** |
| `v.164, 175` | `הָלַל II` (`H1984`) | `e.bp.aa` `mod='II'` (*be boastful, praise*) vs. `e.bo.aa` `mod='I'` (*shine*) | **EXACT** |
| `v.172` | `עָנָה IV` (`H6030`) | `p.dw.aa` `mod='IV'` (*sing*) vs. `p.dt.aa` `mod='I'` (*answer*) | **EXACT** |

**All `26` "never automated OSHB gloss" notes verified directly against `data/ot/PSA/ch_119.json` `gloss` fields:** **`26 / 26` EXACT** (incl. `v.106` `Leb Qamay`, `v.124/149/159` `shame; reproach`, `v.160` `Rôsh`, `v.139/143/157` `pebble; flint`, `v.164/175` `shine`, `v.145/172` `dwell`, `v.156/162/165` `chief`, `v.156` `womb`, `v.170` `strip; plunder`, `v.152` `eastward`, `v.123` `spring; partridge-spring`).

**39-Book WLC Corpus Frequency Claims Verified (no K/Q double-counting):**
- `H8502` `תִּכְלָה`: `1×` hapax (`Ps 119:96`) — **EXACT**
- `H4452` `מָלַץ`: `1×` hapax (`Ps 119:103`) — **EXACT**
- `H5588` `סֵעֵף`: `1×` hapax (`Ps 119:113`) — **EXACT**
- `H7664` `שֵׂבֶר`: `2×` (`Ps 119:116`, `Ps 146:5`) — **EXACT**
- `H6608` `פֵּתַח`: `1×` hapax (`Ps 119:130`) — **EXACT**
- `H2968` `יָאַב`: `1×` hapax (`Ps 119:131`) — **EXACT**
- `H8373` `תָּאַב`: `2×` (`Ps 119:40` **Qal Qatal**, `Ps 119:174` Qal Qatal) — **FIXED in `v.174`**
- `H8375` `תַּאֲבָה`: `1×` hapax (`Ps 119:20`) — **EXACT**
- `H5568` `סָמַר`: `2×` (`Job 4:15`, `Ps 119:120`) — **EXACT**
- `H5541` `סָלָה`: `4×` (`Job 28:16, 19`, `Lam 1:15`, `Ps 119:118`) — **EXACT**
- `H6962` `קוּט`: `6×` (`Ezek 6:9; 20:43; 36:31`; `Ps 95:10; 119:158; 139:21`) — **EXACT**
- `H7663` `שָׂבַר`: `8×` (`Esth 9:1`, `Isa 38:18`, `Neh 2:13, 15`, `Ps 104:27; 119:166; 145:15`, `Ruth 1:13`) — **EXACT**
- `H5509` `סִיג`: `8×` (`Ezek 22:18 [2×], 19`, `Isa 1:22, 25`, `Prov 25:4; 26:23`, `Ps 119:119`) — **EXACT**
- `H430` `אֱלֹהִים`: `1×` in `Ps 119` (`v.115`) — **EXACT**
- `H2086` `זֵדִים`: `6×` in `Ps 119` (`vv. 21, 51, 69, 78, 85, 122`) — **EXACT**
- `H8191` `שַׁעֲשֻׁעָי`: `5×` in `Ps 119` (`vv. 24, 77, 92, 143, 174`) — **EXACT**
- `H2421` `חַיֵּנִי` (Piel impv.): `9×` in `Ps 119` (`vv. 25, 37, 40, 88, 107, 149, 154, 156, 159`) — **EXACT**
- **All `70+` external OT cross-references** cited in `vv.89–176` checked against `data/ot/*/*.json` — **100% EXACT** (note MT references `Hos 14:3` [EV `14:2`] and `Isa 9:2` [EV `9:3`] are exact MT citations).

---

## 5. Swete LXX CSV & NT `SR-GNT` Verification (`PSA 119:89–176 → Swete 118:89–176`)

- **Verbatim Parenthetical Swete Greek Quote Check:** **`88 / 88` populated verses match Swete `118:89–176` character-for-character (NFC)!** (No JSON `lxx_text` used.)
- **NT `SR:` Greek Quote Check against `data/nt/*/*.json`:** **`5 / 5` exact verbatim matches:**
  - `119:89` → `1 Pet 1:25`: `τὸ δὲ ῥῆμα Κυρίου μένει εἰς τὸν αἰῶνα` — **EXACT**
  - `119:108` → `Heb 13:15`: `θυσίαν αἰνέσεως ... καρπὸν χειλέων` — **EXACT**
  - `119:139` → `John 2:17`: `Ὁ ζῆλος τοῦ οἴκου σου καταφάγεταί με` — **EXACT**
  - `119:165` → `1 John 2:10`: `καὶ σκάνδαλον ἐν αὐτῷ οὐκ ἔστιν` — **EXACT**
  - `119:176` → `1 Pet 2:25`: `Ἦτε γὰρ ὡς πρόβατα πλανώμενοι` — **EXACT**
- **Notable Swete Text-Critical Divergences Accurately Documented:** `118:95` (omits opening colon `95a`), `118:102` (`κλιμάτων` for `κριμάτων`), `118:104` (appends `ὅτι σὺ ἐνομοθέτησάς μοι`), `118:114` (`εἰς τὸν λαόν σου` for `λόγον`), `118:119` (`παραβαίνοντας ἐλογισάμην ... διὰ παντός`), `118:120` (`καθήλωσον`), `118:124` & `118:149` (`κατὰ τὸ λόγιόν σου`), `118:139` (`ὁ ζῆλος τοῦ οἴκου σου`), `118:166` (`ἠγάπησα` for `עָשִׂיתִי`), `118:169` (doubled `Κύριε, Κύριε`), `118:176` (`ζῆσον` for `ζήτησον`).

---

## 6. Torah & Way Synonym Consistency Matrix (`119:89–176`, harmonized with `vv.1–88`)

| Hebrew Term | Strong’s | Hits (`89–176`) | `OAV` | `OLV` | `ODV` | Status |
|---|---|---:|---|---|---|---|
| `תּוֹרָה` | `H8451` | `12` | **`instruction`** (**`12/12` fixed!**) | `law` | `instruction` | **`25/25` Whole-Ch. Locked** |
| `עֵדָה` / `עֵדוּת` | `H5713` / `H5715` | `8` / `5` | `testimonies` | `testimonies` | `testimonies` | **`23/23` Locked** |
| `פִּקּוּדִים` | `H6490` | `11` | `precepts` | `precepts` | `precepts` | **`21/21` Locked** |
| `חֹק` | `H2706` | `8` | `statutes` | `statutes` | `statutes` | **`22/22` Locked** (`+1× H2708` in `v.16`) |
| `מִצְוָה` | `H4687` | `10` | `commandment(s)` | `commandment(s)` | `command(s)` | **`22/22` Locked** |
| `מִשְׁפָּט` | `H4941` | `13` | `judgment(s)` (`v.121`: `justice`; `v.132`: `judgment [custom]`) | `ordinance(s)` (`v.120`: `judgments`; `v.121`: `justice`; `v.132`: `custom`) | `rulings` / `judgments` / `just way` | **Consistent** |
| `דָּבָר` | `H1697` | `11` | `word(s)` | `word(s)` | `word(s)` | **`24/24` Locked** |
| `אִמְרָה` | `H565` | `11` | `utterance` | `promise` | `promise` | **`19/19` Consistent** |
| `חֶסֶד` | `H2617` | `3` | `steadfast-love` | `steadfast love` | `unfailing love` | **`7/7` Locked** |

*(Verses with none of the 8 Torah synonyms in `vv.89–176`: `vv. 90, 122` — both flagged cleanly; `v.90` carries `אֱמוּנָתְךָ` and `v.122` carries `עַבְדְּךָ` / `טוֹב`.)*

---

## 7. Byte-Exact Preservation Guard (`vv.1–88` & `pericopes`)

| Slice | Pre-Edit SHA-256 | Post-Edit SHA-256 | Match |
|---|---|---|---|
| `verses[:88]` (`sort_keys=True`) | `9b998c9ab3fb2489c61461d025e8b325903ab2b94d1d5d766d959d84afe69a95` | `9b998c9ab3fb2489c61461d025e8b325903ab2b94d1d5d766d959d84afe69a95` | **IDENTICAL** |
| `verses[:88]` (raw JSON dump) | `b0225027defa72d3171a88aab454ed044b19f992c576b2d96cd14fbd138438bc` | `b0225027defa72d3171a88aab454ed044b19f992c576b2d96cd14fbd138438bc` | **IDENTICAL** |
| Raw file prefix `[:idx89]` | `658414c352259cc3aa457369c4c927f40fea7a4585cccccfa07a69875f93c757` | `658414c352259cc3aa457369c4c927f40fea7a4585cccccfa07a69875f93c757` | **IDENTICAL** |
| `pericopes` (`sort_keys=True`) | `33d01099111e6ad2a8b5ebb444ff3447ac13ea6f757aad236822e0ea3864913a` | `33d01099111e6ad2a8b5ebb444ff3447ac13ea6f757aad236822e0ea3864913a` | **IDENTICAL** |

*Note carried forward to Pass 2B Part 2 (untouched in Pass 2A):* `PSA-119-P1` through `P11` pericope titles use colons (`:`), whereas `PSA-119-P12` through `P22` use em-dashes (`—`).

---

## 8. Post-Edit Official Verifier Output

```text
verify_wisdom.verify_range('PSA', [119]):
{'book': 'PSA', 'chapters': 1, 'verses': 176, 'issues': ['PSA 119: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 24, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 24, 'olv_yahweh': 24, 'odv_yahweh': 24, 'poetry': 176, 'sheol_ok': 0, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}

export_bible.audit_ot_chapter('PSA', 119, src, tr):
([], [])

Whole-chapter H8451 (25 vv): OAV instruction=25, law_only=0 | OLV law=25 | ODV instruction=25
```
