# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B16: Chapters 86–89 (Closing Batch of Book III)

> **Governance:** Strictly bound by `CHARTER.md` (v2.0) and `data\ot\PSA\brief_PSA.md`.
> **Status:** Complete — **`38` verified surgical apparatus edits applied in place** (`0` main-text errors requiring edit). **`"auditor_model": ""` preserved** on all 4 chapters (`ch_86.json`–`ch_89.json`).
> **Post-Edit Gate:** `verify_wisdom.verify_range("PSA", range(86, 90))` reports **only** the `4` expected `missing auditor_model` notices (`0` other issues, `0` warnings); `export_bible.audit_ot_chapter` returns **`errs=[], warns=[]`** on all `4` chapters.

---

## 1. Scope & Exact Hard-Lock Verification Matrix

| Metric / Hard Lock | Required (`brief_PSA.md`) | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `4` ch / `96` vv / `727` tok | `ch_86` (`17` vv), `ch_87` (`7` vv), `ch_88` (`19` vv), `ch_89` (`53` vv) = **`96` vv / `727` tok** | PASS |
| **`H3068` (`יְהוָה`)** | `20` (`OAV: 20 YHWH`, `OLV/ODV: 20 Yahweh`, `0` `LORD`) | `20` tok (`86:1,6,11,17`; `87:2,6`; `88:2,10,14,15`; `89:2,6,7[2×],9,16,19,47,52,53`); `OAV=20`, `OLV=20`, `ODV=20`, `LORD=0` | PASS |
| **`H3069` (`יְהוִה`)** | `0` | `0` | PASS |
| **`H3050` (*Yah*)** | `1` (`89:9`) — `Yah` in all 3 tiers | `1` (`89:9.7` `יָהּ`) — `Yah` in `OAV`, `OLV`, `ODV` | PASS |
| **Prose vs. Poetry** | `2` prose / `94` poetry (`88:1, 89:1` prose; `86:1, 87:1` Cat B) | `88:1, 89:1` (`is_poetry: false`, `0` `\n`); `86:1, 87:1` (`is_poetry: true`, Cat B `MT = EV`); **`94` poetic vv**, all `l_oav == l_olv == l_odv >= 2` | PASS |
| **`H7585` (*Sheol*)** | `3/3` (`86:13, 88:4, 89:49`) — `Sheol` in all 3 tiers | `3/3` (`86:13.7`, `88:4.6`, `89:49.10`) — `Sheol` in `OAV`, `OLV`, `ODV` | PASS |
| **`H5542` (*Selah*)** | `8/8` (`87:3,6; 88:8,11; 89:5,38,46,49`) — `\nSelah` | `8/8` dedicated line `\nSelah` in `OAV`, `OLV`, `ODV` (note: `Swete 87:11` omits `διάψαλμα`, confirmed!) | PASS |
| **Ketiv/Qere** | `2/2` (`89:18` `תרים`/`תָּרוּם`; `89:29` `אשמור`/`אֶשְׁמָר`) | Both follow **Qere** in all 3 main tiers; both **Ketiv & Qere** cited verbatim in `exegetical_note` | PASS |
| **Genuine `2fs` (`Sp2fs`)** | `2` (`87:3, 7` — Zion) | `87:3.3` (`בָּךְ`) & `87:7.5` (`בָּךְ`) — both addressed to feminine Zion | PASS |
| **Book III Closing Doxology** | `89:53` [EV `89:52`] | `Blessed [be] YHWH forever!\nAmen and Amen!` / `Blessed be Yahweh forever!\nAmen and Amen!` / `May Yahweh be blessed forever!\nAmen and Amen!` | PASS |
| **Swete LXX (`Psa 85–88`)** | Direct CSV lookup (`(ch - 1, v)`), NFC, `0` bare OXIA | `96/96` notes match direct `sources/LXX-Swete-1930/` CSV word-for-word; `100%` NFC; **`0` bare OXIA** (`U+1F71`–`U+1F7D`, etc.) | PASS |
| **Charter Hygiene** | Balanced curly quotes, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions | All `4` chapters pass `100%` (`89:4–5` and `89:20–38` multi-verse quotes balanced at chapter level) | PASS |
| **`auditor_model`** | Keep `""` | `""` on `ch_86.json`, `ch_87.json`, `ch_88.json`, `ch_89.json` | PASS |

---

## 2. WLC `Ps.xml` `x-paseq` Verification (`19 / 19` Exact Match)

Every `<seg type="x-paseq">` in `sources/morphhb/wlc/Ps.xml` across `Ps 86–89` was checked directly with its exact preceding WLC word and compared to `exegetical_note`:

| Ref | Count in WLC | Exact Preceding Word(s) | Count in Note | Status |
|---|---:|---|---:|---|
| `86:8` | `1` | `בָ/אֱלֹהִ֥ים` (`b/430`) | `1` | PASS |
| `86:9` | `2` | `גּוֹיִ֤ם` (`1471 a`), `יָב֤וֹאוּ` (`935`) | `2` | PASS |
| `86:11` | `1` | `יְהוָ֨ה` (`3068`) | `1` | PASS |
| `86:12` | `1` | `אוֹדְ/ךָ֤` (`3034`) | `1` | PASS |
| `86:14` | `1` | `אֱלֹהִ֤ים` (`430`) | `1` | PASS |
| `87:4` | `1` | `אַזְכִּ֤יר` (`2142`) | `1` | PASS |
| `87:5` | `1` | `וּֽ/לֲ/צִיּ֨וֹן` (`c/l/6726`) | `1` | PASS |
| `88:6` | `1` | `חֲלָלִ֨ים` (`2491 a`) | `1` | PASS |
| `88:11` | `1` | `יָק֤וּמוּ` (`6965 b`) | `1` | PASS |
| `88:14` | `1` | `וַ/אֲנִ֤י` (`c/589`) | `1` | PASS |
| `89:2` | `1` | `וָ/דֹ֓ר` (`c/1755`) | `1` | PASS |
| `89:3` | `1` | `שָׁמַ֓יִם` (`8064`) | `1` | PASS |
| `89:9` | `2` | `יְהוָ֤ה` (`3068`), `חֲסִ֥ין` (`2626`) | `2` | PASS |
| `89:50` | `2` | `אַיֵּ֤ה` (`346`), `הָ/רִאשֹׁנִ֥ים` (`d/7223`) | `2` | PASS |
| `89:52` | `1` | `אוֹיְבֶ֥י/ךָ` (`341`) | `1` | PASS |
| `89:53` | `1` | `אָ֘מֵ֥ן` (`543`) | `1` | PASS |
| **Total** | **`19`** | **`16` verses** | **`19`** | **100% MATCH** |

Also confirmed WLC `<note n="1">` scribal notes at **`89:7`** (after `אֵלִים`) and **`89:41`** (after `מְחִתָּה`), both properly documented in `exegetical_note`.

---

## 3. BDB Homonym Verification (`sources/HebrewLexicon/BrownDriverBriggs.xml`)

| Ref | Lemma & Claim | BDB `mod=` Verification | Action |
|---|---|---|---|
| **`86:1`** | `עָנָה I ‘answer me,’ H6030, not homograph ‘dwell’` | `עָנָה I` (`p.dt.aa`) = *answer*; `II` = *be occupied*; `III` = *be bowed down, afflicted*; `IV` = *sing*. **NONE means ‘dwell’!** | **FIXED** → `not homograph עָנָה III ‘be bowed down, afflicted’` |
| `86:3` | `חָנַן I` (*be gracious*) vs. *be loathsome* | `h.dz.aa mod='I'` vs. `h.ea.aa mod='II'` (*be loathsome*) | PASS |
| **`86:11`** | `BDB יָרָה III (‘instruct, teach,’ H3384)` | `j.di.aa mod=''` (*throw, shoot*; **Hiphil** = *direct, teach, instruct*). **NO `III` homonym in BDB!** | **FIXED** → `BDB יָרָה (‘instruct, teach,’ H3384—Hiphil sense of ‘throw, point out,’ ...)` |
| `87:7` | `חָלַל II` (*pipe-players*) vs. `חָלַל III` (*pollute/defile*) | `h.cs.af mod='II'` (*play the pipe*) vs. `h.ct.aa mod='III'` (*pollute, defile, profane*) | PASS |
| `88:1` | `עָנָה III` (*affliction*) / `עָנָה IV` (*antiphonal singing*) | `p.dv.aa mod='III'` / `p.dw.aa mod='IV'` | PASS |
| `88:6` | `חָלָל I` (*pierced, slain*) vs. *profaned* | `h.cs.ab mod='I'` vs. `h.ct.ac mod='II'` (*profaned*) | PASS |
| `88:8` | `עָנָה III` (*afflicted/overwhelmed*) | `p.dv.aa mod='III'` | PASS |
| `88:18` | `נָקַף II` (*encompass, close in*) | `n.fi.aa mod='II'` (*go around, surround*) | PASS |
| `89:10` | `שָׁבַח I` (*soothe, still*) vs. `שָׁבַח II` (*praise*) | `v.ap.aa mod='I'` vs. `v.aq.aa mod='II'` | PASS |
| `89:11` | `חָלָל I` (*pierced/slain*) vs. *profaned* | `h.cs.ab mod='I'` vs. `h.ct.ac mod='II'` | PASS |
| `89:13, 48` | `בָּרָא I` (*create*) vs. *be fat* | `b.cw.aa mod='I'` vs. `b.cx.aa mod='II'` | PASS |
| `89:20` | `שָׁוָה II` (*set, place*) | `v.bq.aa mod='II'` (*set; place*) | PASS |
| `89:23` | `נָשָׁא I` (*creditor*) vs. `נָשָׁא II` (*deceive*) | `n.fp.aa mod='I'` vs. `n.fq.aa mod='II'` | PASS |
| **`89:24, 43`** | `צַר III` (*adversaries*) vs. *pebble* | `r.ea.ab mod='III'` vs. `r.eb.ab mod='IV'` (*pebble; flint*) | **POLISHED** → `צַר IV ‘pebble, flint’` |
| `89:31` | `עָזַב I` (*forsake*) vs. *restore* | `p.bv.aa mod='I'` vs. `p.bw.aa mod='II'` (*restore; repair*) | PASS |
| `89:32, 35, 40` | `חָלַל III` (*profane, violate*) | `h.ct.aa mod='III'` | PASS |
| **`89:35`** | `שָׁנָה I` (*change, alter*) vs. *repeat* | `v.ek.aa mod='I'` vs. **`v.em.aa mod='III'`** (*repeat; do again*; `II` is stub) | **POLISHED** → `never homograph שָׁנָה III ‘repeat’` |
| `89:39` | `מָאַס I` (*reject, spurn*) vs. *flow* | `m.af.aa mod='I'` vs. `m.ag.aa mod='II'` (*flow; run*) | PASS |
| `89:46` | `עָטָה I` (*wrap, cloak*) vs. `עָטָה II` (*grasp*) | `p.cb.aa mod='I'` vs. `p.cc.aa mod='II'` | PASS |
| `89:47` | `בָּעַר I` (*burn*) vs. `בָּעַר II` (*be brutish*) | `b.cj.aa mod='I'` vs. `b.cj.ae mod='II'` | PASS |

---

## 4. 39-File WLC Hapax & Frequency Verification (No K/Q Double Counts)

*(Note: `sources/morphhb/wlc/` contains `39` canonical OT XML files + `VerseMap.xml` = `40` XML files total.)*

| Ref | Claim | Verified WLC Count | Status |
|---|---|---|---|
| `86:1` | `5` psalms titled `תְּפִלָּה` (`H8605`): `17, 86, 90, 102, 142` | Exact `5` psalms | PASS |
| `86:1` | `4× H3068` (`vv. 1,6,11,17`), `7× H136` (`vv. 3,4,5,8,9,12,15`) | Exact `4×` / `7×` | PASS |
| `86:5` | `סַלָּח` (`H5546`) hapax legomenon | `1×` (`Ps 86:5`) | PASS |
| `86:6` | `תַּחֲנוּנוֹתָי` (`H8469`) sole `-ôt` plural form | `18×` total; `17×` `-îm`/`-ê` masc. pl., `1×` `-ôt` (`Ps 86:6`) | PASS |
| `86:11` | `יָחַד` (`H3161`) sole Piel in HB | `3×` total (`Gen 49:6` Qj, `Isa 14:20` Qi, **`Ps 86:11` Piel impv.**) | PASS |
| `87:1` | `יְסוּדָתוֹ` (`H3248`) hapax legomenon | `1×` (`Ps 87:1`) | PASS |
| `88:5` | `אֱיָל` (`H353`) hapax legomenon | `1×` (`Ps 88:5`) | PASS |
| `88:10` | `דָאֲבָה` (`H1669`) rare Qal (`Jer 31:12, 25`) | `3×` total (`Jer 31:12, 25; Ps 88:10`) | PASS |
| **`88:12`** | `אֲבַדּוֹן` (`H11`) cited as `Job 26:6; 28:22; 31:12; Prov 15:11; 27:20` | **`5×` `H11`** (`Job 26:6; 28:22; 31:12; Prov 15:11; Ps 88:12`). `Prov 27:20` is Ketiv `אבדה` (**`H10`**) / Qere `אֲבַדּוֹ`! | **FIXED** |
| `88:13` | `נְשִׁיָּה` (`H5388`) hapax legomenon | `1×` (`Ps 88:13`) | PASS |
| `88:16` | `אָפוּנָה` (`H6323`) hapax legomenon | `1×` (`Ps 88:16`) | PASS |
| `88:17` | `חֲרוֹנֶיךָ` (`H2740`) rare pl.; `בִּעוּתֶיךָ` (`H1161`) only here & `Job 6:4` | `H2740` pl. `1×`; `H1161` = `2×` (`Job 6:4; Ps 88:17`) | PASS |
| `89:2` | `H2617` (`7×`) and `H530` (`7×`) in Ps 89 | `H2617`: `2,3,15,25,29,34,50`; `H530`: `2,3,6,9,25,34,50` | PASS |
| `89:9` | `חֲסִין` (`H2626`) hapax legomenon | `1×` (`Ps 89:9`) | PASS |
| `89:10` | `בְּשׂוֹא` (`H7721`) rare Qal inf. const. | `1×` (`Ps 89:10`) | PASS |
| `89:19` | `קְדוֹשׁ יִשְׂרָאֵל` `3×` in Psalms (`71:22; 78:41; 89:19`) | Exact `3×` | PASS |
| `89:40` | `נֵאַרְתָּה` (`H5010`) only here & `Lam 2:7` | `2×` (`Lam 2:7; Ps 89:40`) | PASS |
| `89:45` | `טְהָר` (`H2892b`) hapax; `מָגַר` (`H4048`) sole Piel | `H2892b` = `1×` (`H2892a` = `Exod 24:10`); `H4048` = `2×` (`Ezek 21:17` Qs, `Ps 89:45` Piel) | PASS |

---

## 5. New Testament Citations (`sources/SR/SR.tsv`) & DSS Bounds

All `8` required NT citations were verified word-for-word against `sources/SR/SR.tsv`:

- **`86:9` → `Rev 15:4`:** `Τίς οὐ μὴ φοβηθῇ, Κύριε, καὶ δοξάσει τὸ ὄνομά σου, ὅτι μόνος ὅσιος; Ὅτι πάντα τὰ ἔθνη ἥξουσιν καὶ προσκυνήσουσιν ἐνώπιόν σου` — **exact match**.
- **`89:4` → `Acts 2:30`:** `ὅρκῳ ὤμοσεν αὐτῷ ὁ Θεός` — **exact match**.
- **`89:5` → `Luke 1:32–33`:** `δώσει αὐτῷ Κύριος ὁ Θεὸς τὸν θρόνον Δαυὶδ τοῦ πατρὸς αὐτοῦ... καὶ τῆς βασιλείας αὐτοῦ οὐκ ἔσται τέλος` — **exact match**.
- **`89:21` → `Acts 13:22`:** `Εὗρον Δαυὶδ τὸν τοῦ Ἰεσσαί, ἄνδρα κατὰ τὴν καρδίαν μου` — **exact match**.
- **`89:28` → `Rev 1:5` & `Col 1:15`:** `ὁ πρωτότοκος τῶν νεκρῶν, καὶ ὁ ἄρχων τῶν βασιλέων τῆς γῆς` / `πρωτότοκος πάσης κτίσεως` — **exact match**.
- **`89:37` → `John 12:34`:** `ὁ Χριστὸς μένει εἰς τὸν αἰῶνα` — **exact match**.
- **`89:38` → `Rev 1:5` & `Rev 3:14`:** `ὁ μάρτυς ὁ πιστός` / `ὁ μάρτυς ὁ πιστὸς καὶ ὁ ἀληθινός` — **exact match**.
- *(Bonus checks: `87:5` → `Gal 4:26` and `89:49` → `Luke 2:26; Heb 11:5` — both verified.)*
- **DSS Bounds:** `0` unverified or lacunose Qumran fragment citations present in `ch_86`–`ch_89`.

---

## 6. Complete Itemized Edit Log (`38` Surgical Apparatus Edits)

### `ch_86.json` (`3` edits)
1. **`86:1` (`exegetical_note`):** Corrected bogus homograph gloss `not homograph ‘dwell’` → `not homograph עָנָה III ‘be bowed down, afflicted’`; added Cat A1 EV tags `Ps 40:18 [EV 40:17]; 70:6 [EV 70:5]`.
2. **`86:11` (`exegetical_note`):** Corrected bogus BDB Roman numeral `BDB יָרָה III` → `BDB יָרָה (‘instruct, teach,’ H3384—Hiphil sense of ‘throw, point out,’ verbal root of Torah; echoing Ps 27:11)`.
3. **`86:14` (`exegetical_note`):** Added Cat A2 EV tag `Ps 54:5 [EV 54:3]`.

### `ch_87.json` (`5` edits)
1. **`87:3` (`exegetical_note`):** Added Cat A1 EV tags `Ps 46:5 [EV 46:4]; 48:2, 9 [EV 48:1, 8]`.
2. **`87:4` (`exegetical_note`):** Added Cat A1 EV tag `Ps 89:11 [EV 89:10]`.
3. **`87:5` (`exegetical_note`):** Added Cat A1 EV tags `Ps 46:5 [EV 46:4]; 48:9 [EV 48:8]`.
4. **`87:6` (`exegetical_note`):** Added Cat A1 EV tag `Ps 69:29 [EV 69:28]`.
5. **`87:7` (`exegetical_note`):** Added Cat A1 EV tags `Ps 36:10 [EV 36:9]; 46:5 [EV 46:4]`.

### `ch_88.json` (`9` edits)
1. **`88:1` (`exegetical_note`):** Added EV tag `1 Chr 6:18 [EV 6:33]` (verified WLC `KJV:1Chr.6.33`).
2. **`88:5` (`exegetical_note`, `2` edits):** Added Cat A1 EV tags `Ps 30:4 [EV 30:3]` and `Ps 22:20 [EV 22:19]`.
3. **`88:8` (`exegetical_note`):** Added Cat A1 EV tag `Ps 42:8 [EV 42:7]`.
4. **`88:11` (`exegetical_note`):** Added Cat A1 EV tags `Ps 6:6 [EV 6:5]; 30:10 [EV 30:9]`.
5. **`88:12` (`exegetical_note`):** Corrected `H11` `אֲבַדּוֹן` frequency note (`5×`, removing `Prov 27:20` from the `H11` list and accurately noting `cf. Prov 27:20 Ketiv אבדה [H10] / Qere אֲבַדּוֹ`).
6. **`88:14` (`exegetical_note`):** Added Cat A1 EV tags `Ps 5:4 [EV 5:3]; 46:6 [EV 46:5]`.
7. **`88:15` (`exegetical_note`, `2` edits):** Added Cat A1 EV tags `Ps 22:2 [EV 22:1]; 42:10 [EV 42:9]; 44:25 [EV 44:24]` and `Ps 89:39 [EV 89:38]`.

### `ch_89.json` (`21` edits)
1. **`89:7, 8, 9, 10, 13, 16 [2×], 18, 19, 27, 39, 41, 42, 48, 49, 53` (`exegetical_note`, `16` edits):** Added verified WLC `KJV:` EV versification tags on all Category A1 Psalms cross-references (`40:6`, `62:3`, `80:5, 20`, `84:9`, `65:8`, `42:7`, `47:6`, `81:2`, `4:7`, `44:4`, `75:11`, `47:10`, `84:10`, `18:47`, `88:15`, `80:13`, `39:6`, `49:16`, `41:14`).
2. **`89:21` (`exegetical_note`):** Sharpened phonetic explanation from bare `Greek itacism` to `Koine Greek vowel merger (αι/ε) confusing ἔλαιον (‘oil’) with ἔλεος (‘mercy’)`.
3. **`89:24` & `89:43` (`exegetical_note`, `2` edits):** Specified exact BDB homonym numeral `צַר IV ‘pebble, flint’`.
4. **`89:35` (`exegetical_note`, `2` edits):** Added verified EV tags `Num 30:13 [EV 30:12]; Deut 23:24 [EV 23:23]`, and specified exact BDB homonym numeral `שָׁנָה III ‘repeat’`.

---

## 7. Post-Edit Automated Verification Output

```text
verify_wisdom.verify_range("PSA", range(86, 90)):
  book='PSA', chapters=4, verses=96
  issues=['PSA 86: missing auditor_model', 'PSA 87: missing auditor_model',
          'PSA 88: missing auditor_model', 'PSA 89: missing auditor_model']
  warnings=[], info=[]
  h3068=20, h3069=0, h3050=1, oav_yhwh=20, olv_yahweh=20, odv_yahweh=20
  poetry=94, sheol_ok=3, kq_ok=2, kq_total=2, kq_pairs=2, auditor_ok=0

export_bible.audit_ot_chapter("PSA", ch, src, tr):
  PSA 86: errs=[], warns=[], auditor_model=''
  PSA 87: errs=[], warns=[], auditor_model=''
  PSA 88: errs=[], warns=[], auditor_model=''
  PSA 89: errs=[], warns=[], auditor_model=''
```
