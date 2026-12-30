# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B13: Chapters 73–77

> **Governance:** Strictly audited against `CHARTER.md` (v2.0) and `data\ot\PSA\brief_PSA.md`.
> **Status:** Complete. **5 genuine source-verified surgical apparatus edits applied in place** (`ch_73.json`: 2; `ch_74.json`: 1; `ch_75.json`: 1; `ch_77.json`: 1; `ch_76.json`: 0). **`"auditor_model": ""` preserved** on all 5 chapter files per Pass 2A protocol.

---

## 1. Executive Summary & Batch Metrics

| Metric | Expected (`brief_PSA.md`) | Verified | Status |
|---|---:|---:|---|
| Chapters audited | `5` (`73–77`) | `5` (`73–77`) | PASS |
| Total verses (MT) | `96` | `96` (`28+23+11+13+21`) | PASS |
| WLC/OSHB tokens | `719` | `719` | PASS |
| Prose / Poetry split | `3` prose / `93` poetry | `3` prose (`75:1, 76:1, 77:1`, `0` `\n`) / `93` poetry (incl. Cat B `73:1, 74:1`) | PASS |
| `H3068` (`יְהֹוָה`) | `3` | `3` (`74:18; 75:9; 76:12`) | PASS |
| `H3069` (`יְהוִה`) | `1` | `1` (`73:28`, standard `בַּאדֹנָי יְהֹוִה`) | PASS |
| `YHWH` / `Yahweh` tier totals | `4 / 4 / 4` | `4 / 4 / 4` (`0` all-caps `LORD`) | PASS |
| `H3050` (*Yah*) | `1` (`77:12`) | `1` (`Yah` across `OAV`/`OLV`/`ODV`) | PASS |
| `H5542` (*Selah*) | `6` | `6` (`75:4; 76:4, 10; 77:4, 10, 16`, dedicated `\nSelah` line in all 3 tiers) | PASS |
| *Ketiv/Qere* | `8` vv / `9` pairs | `8 / 9` exact (*Qere* in main tiers; both K & Q verbatim in notes) | PASS |
| `H7585` (*Sheol*) | `0` | `0` | PASS |
| False `Sp2fs` (`2ms`) | `2` (`73:22, 73:23`) | `2` (masculine `you` verified) | PASS |
| `74:13` `H8577b` (`תַנִּינִים`) | `sea monsters / dragons` | `sea-monsters` (`OAV`) / `sea monsters` (`OLV`) / `sea dragons` (`ODV`); `0` jackals in main tiers | PASS |
| Swete LXX `Psa 72–76` CSV parity | `96 / 96` | `96 / 96` verbatim CSV match (NFC, `0` bare OXIA) | PASS |
| `auditor_model` | `""` | `""` on all 5 files | PASS |

---

## 2. Itemized Surgical Edits Applied (`5` Edits Across `4` Files)

All `96` verses of `OAV`/`OLV`/`ODV` were audited word-by-word against `data/ot/PSA/ch_73..77.json` and `sources/morphhb/wlc/Ps.xml`; no translation-tier errors required modification. Five genuine factual errors were identified and fixed surgically in `exegetical_note`:

| # | File | Ref | Category | Before | After | Primary-Source Evidence |
|---:|---|---|---|---|---|---|
| 1 | `ch_73.json` | **`PSA 73:3`** | BDB homonym # | `BDB הָלַל III (‘boastful, arrogant ones,’ H1984—not homograph הָלַל I ‘shine’; recurring in Ps 75:5)` | `BDB הָלַל II (‘boastful, arrogant ones,’ H1984—not homograph הָלַל I ‘shine’; recurring in Ps 75:5)` | `BrownDriverBriggs.xml`: `e.bo.aa` `mod="I"` (`shine`), **`e.bp.aa` `mod="II"`** (`be boastful, Pi. praise`). BDB 1906 has no `הָלַל III`. |
| 2 | `ch_73.json` | **`PSA 73:20`** | `x-paseq` word | `WLC marks a Masoretic paseq after אֲדֹנָי (‘Lord,’ H136).` | `WLC marks a Masoretic paseq after בָּעִיר (following אֲדֹנָי ‘Lord,’ H136).` | `sources/morphhb/wlc/Ps.xml` `Ps.73.20`: `<w lemma="b/5782">בָּ/עִ֤יר</w><seg type="x-paseq">׀</seg><w lemma="6754">צַלְמָ֬/ם</w>`. |
| 3 | `ch_74.json` | **`PSA 74:10`** | BDB homonym # | `BDB צַר II, H6862—not homograph ‘flint’` | `BDB צַר III, H6862—not homograph צַר IV ‘flint’` | `BrownDriverBriggs.xml`: `צַר` `mod="I"` (`narrow, tight`), `mod="II"` (`straits, distress`), **`r.ea.ab` `mod="III"`** (`adversary, foe`), `r.eb.ab` `mod="IV"` (`hard pebble, flint`). |
| 4 | `ch_75.json` | **`PSA 75:5`** | BDB homonym # | `BDB הָלַל III (‘to the boasters, do not boast/act arrogantly,’ H1984—echoing Ps 73:3; not homograph הָלַל I ‘shine’)` | `BDB הָלַל II (‘to the boasters, do not boast/act arrogantly,’ H1984—echoing Ps 73:3; not homograph הָלַל I ‘shine’)` | Same as #1: `BrownDriverBriggs.xml` `e.bp.aa` `mod="II"` (`be boastful, Pi. praise`). |
| 5 | `ch_77.json` | **`PSA 77:1`** | False K/Q parallel | `cf. identical K/Q in Ps 39:1 and Ps 62:1` | `cf. identical K/Q in Ps 39:1; Ps 62:1 reads עַל־יְדוּתוּן without K/Q` | `data/ot/PSA/ch_39.json` (`לידיתון`/`לִידוּתוּן`) vs. `ch_62.json` (`ketiv_qere: []`, plain `עַל־יְדוּתוּן`). |

---

## 3. Complete `x-paseq` Verification (`18` Tokens Across `16` Verses in `Ps.xml`)

Verified directly against `sources/morphhb/wlc/Ps.xml`:

| Ref | Count | Exact Preceding Word (`Ps.xml`) | Exact Following Word | Note Status |
|---|---:|---|---|---|
| `Ps.73.8` | 1 | `יָמִ֤יקוּ` | `וִ/ידַבְּר֣וּ` | Noted (generic; accurate) |
| `Ps.73.10` | 1 | `לָ/כֵ֤ן` | `ישיב` *(Q `יָשׁוּב`)* | Noted (generic; accurate) |
| **`Ps.73.20`** | 1 | **`בָּ/עִ֤יר`** | `צַלְמָ֬/ם` | **FIXED** (previously stated `אֲדֹנָי`) |
| `Ps.73.28` | 2 | `וַ/אֲנִ֤י`, `שַׁתִּ֤י` | `קִֽרֲבַ֥ת`, `בַּ/אדֹנָ֣/י` | Noted (`two Masoretic paseqs`; accurate) |
| `Ps.74.2` | 2 | `עֲדָתְ/ךָ֨`, `זֶ֤ה` | `קָ֘נִ֤יתָ`, `שָׁכַ֬נְתָּ` | Noted (`two Masoretic paseqs`; accurate) |
| `Ps.74.18` | 1 | `חֵרֵ֣ף` | `יְהוָ֑ה` | Noted (generic; accurate) |
| `Ps.75.2` | 1 | `לְּ/ךָ֨` | `אֱֽלֹהִ֗ים` | Noted (generic; accurate) |
| `Ps.75.9` | 1 | `חָמַ֨ר` | `מָ֥לֵא` | Noted (generic; accurate) |
| `Ps.76.6` | 1 | `אֶשְׁתּוֹלְל֨וּ` | `אַבִּ֣ירֵי` | Noted (generic; accurate) |
| `Ps.76.8` | 1 | `אַתָּ֤ה` | `נ֥וֹרָא` | Noted (generic; accurate) |
| `Ps.77.3` | 1 | `יָדִ֤/י` | `לַ֣יְלָה` | Noted (generic; accurate) |
| `Ps.77.4` | 1 | `אָשִׂ֓יחָה` | `וְ/תִתְעַטֵּ֖ף` | Noted (generic; accurate) |
| `Ps.77.8` | 1 | `יִזְנַ֥ח` | `אֲדֹנָ֑/י` | Noted (generic; accurate) |
| `Ps.77.17` | 1 | `מַּ֨יִם` | `אֱֽלֹהִ֗ים` | Noted (generic; accurate) |
| `Ps.77.18` | 1 | `מַ֨יִם` | `עָב֗וֹת` | Noted (generic; accurate; `n="c"` accent note also confirmed) |
| `Ps.77.19` | 1 | `רַעַמְ/ךָ֨` | `בַּ/גַּלְגַּ֗ל` | Noted (generic; accurate) |

Also verified special WLC markings: **`74:17`** `n="1"` (`BHS has been faithful to the Leningrad Codex...`) and **`77:18`** `n="c"` (accent difference L vs. BHS) — both accurately documented.

---

## 4. Masoretic *Ketiv/Qere* Verification (`8` Verses / `9` Pairs)

| # | Ref [EV] | *Ketiv* | *Qere* | Main Tiers Follow *Qere*? | Both Verbatim in Note? |
|---:|---|---|---|:---:|:---:|
| 1 | `73:2` [`73:2`] (1/2) | `נטוי` | `נָטָיוּ` | Yes (`had turned-aside` / `turned aside`) | Yes |
| 2 | `73:2` [`73:2`] (2/2) | `שפכה` | `שֻׁפְּכוּ` | Yes (`had been-poured-out` / `slipped`) | Yes |
| 3 | `73:10` [`73:10`] | `ישיב` | `יָשׁוּב` | Yes (`turn-back` / `turn back`) | Yes |
| 4 | `73:16` [`73:16`] | `היא` | `הוּא` | Yes (`it`) | Yes |
| 5 | `74:6` [`74:6`] | `ועת` | `וְעַתָּה` | Yes (`And now` / `and then`) | Yes |
| 6 | `74:11` [`74:11`] | `חוקך` | `חֵיקְךָ` | Yes (`your bosom` / `fold of your garment/robe`) | Yes |
| 7 | `77:1` [`77:h`] | `ידיתון` | `יְדוּתוּן` | Yes (`Jeduthun`) | Yes *(fixed false `Ps 62:1` K/Q note)* |
| 8 | `77:12` [`77:11`] | `אזכיר` | `אֶזְכּוֹר` | Yes (`I will remember`) | Yes |
| 9 | `77:20` [`77:19`] | `ושביליך` | `וּשְׁבִילְךָ` | Yes (`your path` sg.) | Yes |

---

## 5. Complete BDB Roman-Numeral Homonym Audit (`BrownDriverBriggs.xml`)

| Ref | Word Cited | Claimed BDB | Verified `mod=` in XML | Entry Summary | Status |
|---|---|---|---|---|---|
| **`73:3`** | `הָלַל` | `III` (vs. `I`) | **`II`** (`e.bp.aa`) | `I` = *shine*; `II` = *be boastful, Pi. praise* | **FIXED → `II`** |
| `73:4` | `אוּל` | `I` (vs. `II`) | `I` (`a.bx.ab`) | `I` = *body, belly*; `II` = *leading man, noble* | PASS |
| `73:6` | `עָטַף` | `II` (vs. `III`) | `II` (`p.cf.aa`) | `II` = *envelop oneself*; `III` = *be feeble, faint* | PASS |
| `73:18` | `חֶלְקָה` | `II` (vs. `I`) | `II` (`h.db.ad`) | `I` = *portion of ground*; `II` = *smooth part, slippery places* | PASS |
| `73:21` | `חָמֵץ` | `I` | `I` (`h.dk.aa`) | `I` = *be sour, leavened*; Hithp. *be soured, embittered* | PASS |
| `73:26` | `חֵלֶק` | `I` (vs. `III`) | `I` (`h.da.ab`) | `I` = *portion, tract, territory*; `III` = *smoothness* | PASS |
| **`74:10`** | `צַר` | `II` (vs. ‘flint’) | **`III`** (`r.ea.ab`) | `I` = *narrow*; `II` = *straits*; `III` = *adversary, foe*; `IV` = *flint* | **FIXED → `III` (vs. `IV`)** |
| `74:13` | `פָּרַר` | `II` (vs. `I`) | `II` (`q.dm.aa`) | `I` = *break, frustrate*; `II` = *split, divide* | PASS |
| **`75:5`** | `הָלַל` | `III` (vs. `I`) | **`II`** (`e.bp.aa`) | `I` = *shine*; `II` = *be boastful, Pi. praise* | **FIXED → `II`** |
| `75:9` | `חָמַר` | `I` | `I` (`h.do.aa`) | `I` = *ferment, boil or foam up* | PASS |
| `76:4` | `רֶשֶׁף` | `I` | `I` (`t.eu.ab`) | `I` = *flame, fire-bolt*; `II` = pr.n.m. | PASS |
| `76:6` | `שָׁלַל` | `II` (vs. `I`) | `II` (`v.dr.aa`) | `I` = *draw out* (`Ruth 2:16`); `II` = *spoil, plunder* | PASS |
| `77:4` | `עָטַף` | `III` (vs. `II`) | `III` (`p.cg.aa`) | `III` = *be feeble, faint*; `II` = *envelop oneself* | PASS |
| `77:11` | `חָלָה` | `I` / `II` | `I` (`h.cn.aa`), `II` (`h.co.aa`) | `I` = *be weak, sick*; `II` = *mollify, appease, entreat* | PASS |
| `77:11` | `שָׁנָה` | `I` | `I` (`v.ek.aa`) | `I` = vb. *change* (WLC `Ps.77.11` lemma `8141` / morph `HVqc` confirmed!) | PASS |

Also verified `73:18` `מַשּׁוּאוֹת`: BDB `n.fq.ac` (`deceptions`, under `נשׁא`), matching the note. And `74:13` `תַנִּינִים`: `Ps.xml` literally encodes `lemma="8577 b"` (`H8577b`, *sea monsters, dragons*).

---

## 6. Swete LXX, WLC Frequencies, NT/OT Citations & DSS Verification

- **Swete LXX (`sources/LXX-Swete-1930/`, `Psa 72–76`):** **`96 / 96` verses** match the direct CSV text **100% verbatim** in NFC Unicode with **`0` bare OXIA**. Three inline lexical citation forms (`73:26` `ὁ θεός`, `77:3` `τὸν θεόν` with acute vs. contextual grave in CSV; `76:12` `τῷ φοβερῷ` explicitly cross-referencing `Swete 75:13`) are valid. All `LXX-B` omissions (`73:18`, `74:4`, `74:14`, `74:15`, `77:19`) and additions (`73:28`, `76:4`) are accurately documented.
- **WLC Cross-Corpus Frequencies (all `40` WLC XMLs, no K/Q double counts):**
  - `73:4` `H2784` `חַרְצֻבּוֹת`: **`2×`** (`Isa.58.6`, `Ps.73.4`) — PASS.
  - `73:4` `H193` `אוּלָם`: **`1×`** hapax (`Ps.73.4`) — PASS.
  - `73:6` `H7897` `שִׁית`: **`2×`** (`Prov.7.10`, `Ps.73.6`) — PASS.
  - `73:8` `H4167` `יָמִיקוּ`: **`1×`** hapax (`Ps.73.8`) — PASS.
  - `73:18`/`74:3` `H4876` `מַשּׁוּאוֹת`: **`2×`** (`Ps.73.18`, `Ps.74.3`) — PASS.
  - `73:21` `H8150` `אֶשְׁתּוֹנָן`: **`1×`** Hithpolel (`HVri1cs`, `Ps.73.21`; root `9×`) — PASS.
  - `73:28` `H7132` `קִרֲבַת`: **`2×`** (`Isa.58.2`, `Ps.73.28`) — PASS.
  - `74:6` `H3781` `כַּשִּׁיל` / `H3597` `כֵּילַפֹּת`: **`1×` / `1×`** twin hapaxes — PASS.
  - `75:9` `H4538` `מֶסֶךְ`: **`1×`** hapax (`Ps.75.9`) — PASS.
  - `76:5` `H215` `נָאוֹר`: **`1×`** Niphal participle (`VNrmsa`, `Ps.76.5`; sole other Niphal is `Job.33.30` `VNc`) — PASS.
  - `76:6` `H7997` `אֶשְׁתּוֹלְלוּ`: rare Hithpolel (`2×` w/ `Isa.59.15` `מִשְׁתּוֹלֵל`) — PASS.
  - `76:12` `H7862` `שַׁי`: **`3×`** (`Isa.18.7`, `Ps.68.30`, `Ps.76.12`) — PASS.
  - `77:5` `H8109` `שְׁמֻרוֹת`: **`1×`** hapax (`Ps.77.5`) — PASS.
  - `77:20` `H7635` `וּשְׁבִילְךָ`: **`2×`** (`Jer.18.15` + `Ps.77.20` Qere) — PASS.
  - Internal counts: `73` `אַךְ` (`vv. 1, 13, 18`), `וַאֲנִי` (`vv. 2, 22, 23, 28`); `74` `H5331` `4×` (`vv. 1, 3, 10, 19`), `אַתָּה` `7×` in `vv. 13–17`, divine names `אֱלֹהִים 4×, אֵל 1×, יְהוָה 1×`; `75` `H7161` `4×` (`vv. 5, 6, 11 [2×]`), divine names `אֱלֹהִים 3×, יְהוָה 1×`; `76` divine names `אֱלֹהִים 4×, יְהוָה 1×`; `77` divine names `אֱלֹהִים 6×, אֵל 3×, אֲדֹנָי 2×, H3068 0×, H3050 1×` — **ALL PASS**.
- **NT Citation (`sources/SR/SR.tsv`):** **`75:9`** citing `Rev 14:10` (`τοῦ κεκερασμένου ἀκράτου ἐν τῷ ποτηρίῳ τῆς ὀργῆς αὐτοῦ`) — verified **verbatim** against `SR.tsv` `66014010`.
- **OT Cross-References:** Verified `Ps 9:15`, `Ps 46:10`, `Ps 48:3`, `Ps 50:6`, `Ps 68:30, 36`, `Ps 75:10`, `Ps 76:7`, `Ps 78:52`, `Ps 79:13`, `Ps 80:2, 5`, `Ps 81:2, 5, 6`, `Ps 84:9`, `Ps 97:4`, `Ps 142:2, 6`, `Deut 23:22`, `Deut 29:19`, `Exod 9:23`, `Exod 15:11, 13, 16`, `Isa 18:7`, `Isa 58:2, 6`, `Prov 7:10`, `Jer 18:15`, `Ezek 23:43`, `Ruth 2:16`, `Hab 3:11`, etc. — **ALL PASS**.
- **DSS Bounds:** `0` Qumran/DSS citations present in `PSA 73–77` (`0` unverified fragment claims).

---

## 7. Charter v2.0 Hygiene & Post-Edit Verifier Results

- **Zero** ASCII quotes (`'`/`"`), **zero** unbalanced curly double/single quotes (multi-verse quote continuations balanced at chapter level in `75:5–6` & `77:8–10`), **zero** single `[...]` in `OLV`/`ODV`, **zero** markdown `*`/`_` in any field, **zero** all-caps `LORD` in main tiers, **zero** doubled words, **zero** `ODV` `shall` or contractions, **zero** `leprosy`/`leper`, exact `l_oav == l_olv == l_odv >= 2` parity across all `93` poetic verses, `0` `\n` across all `3` prose superscriptions (`75:1, 76:1, 77:1`).
- **`verify_wisdom.verify_range("PSA", range(73, 78))`:**
  ```
  {'book': 'PSA', 'chapters': 5, 'verses': 96,
   'issues': ['PSA 73: missing auditor_model', 'PSA 74: missing auditor_model',
              'PSA 75: missing auditor_model', 'PSA 76: missing auditor_model',
              'PSA 77: missing auditor_model'],
   'warnings': [], 'info': [],
   'h3068': 3, 'h3069': 1, 'h3050': 1,
   'oav_yhwh': 4, 'olv_yahweh': 4, 'odv_yahweh': 4,
   'poetry': 93, 'sheol_ok': 0, 'kq_ok': 8, 'kq_total': 8, 'kq_pairs': 9, 'auditor_ok': 0}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `ch_73 (auditor_model='')`: `([], [])`
  - `ch_74 (auditor_model='')`: `([], [])`
  - `ch_75 (auditor_model='')`: `([], [])`
  - `ch_76 (auditor_model='')`: `([], [])`
  - `ch_77 (auditor_model='')`: `([], [])`
