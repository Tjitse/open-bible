# Pass 2A Exegetical, Morphological, Lexical & Apparatus Fidelity Audit — Proverbs (`PRO`) 14–17

> **Scope:** `translations/ot/PRO/ch_14.json` – `ch_17.json` (`4` chapters, `129` poetic verses)
> **Sources Verified Directly:** `sources/morphhb/wlc/Prov.xml` (+ full 39-book WLC XML corpus for frequency/hapax checks), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/HebrewLexicon/HebrewStrong.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, `sources/SR/SR.tsv`, `data/ot/PRO/brief_PRO.md`, and `data/ot/glossary_wisdom.json`.
> **Governance:** `auditor_model` kept `""` on all four chapters (reserved for Pass 3). Only `ch_14.json`, `ch_16.json`, `ch_17.json`, and this report were modified (`ch_15.json` required `0` edits).

---

## 1. Verified Quantitative Baseline & Hard-Lock Matrix

| Check | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / Verses | `4` / `129` | `4` / `129` (`35 + 33 + 33 + 28`) | PASS |
| Poetic Verses / Line Parity (`OAV = OLV = ODV ≥ 2`) | `129` | `129` (`0` monocola, `0` prose) | PASS |
| **`H3068` (`YHWH` / `Yahweh` / `Yahweh`)** | `25/25/25` | **`25/25/25`** (`ch 14: 3`, `15: 9`, `16: 11`, `17: 2`; `0` `LORD`) | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| **`H7585` (`Sheol` in all 3 tiers)** | `2` (`15:11, 24`) | **`2/2`** (`15:11` Sheol + Abaddon `H11`; `15:24` Sheol; `0` `hell`/`grave`) | PASS |
| **Masoretic *Ketiv/Qere* (Qere primary + note)** | `6/6` | **`6/6`** (`14:21`, `15:14`, `16:19`, `16:27`, `17:13`, `17:27`) | PASS |
| **Exact Doublet `14:12 == 16:25`** | Identical ×3 tiers | `analytical: True`, `literary: True`, `dynamic: True` | PASS |
| **Special WLC Markings** | `16:28` `x-small` `ן`; paseqs | Confirmed raw `Prov.xml`: `1` `x-small` (`16:28` `וְ֝נִרְגָּ֗ן`, `n="6"`), `0` `x-large`/`x-suspended`/`x-invertednun`; paseqs at `15:25`, `16:10`, `16:11`; unpointed `waw` `15:3`; missing vocal shewa `15:18` | PASS |
| **Qumran DSS Bounds (`4QProvᵇ` / `4Q103`)** | `14:5–10, 12–13, 31–35; 15:1–8, 19–31` | `0` out-of-bounds DSS citations across all `129` vv | PASS |
| **Glossary Lock & Charter Typography** | `0` violations | `0` ASCII quotes, `0` single `[...]` in OLV/ODV, `0` `behold`/`shall`/contractions in OLV/ODV, `0` stray markdown italics, balanced curly quotes | PASS |
| **`auditor_model`** | `""` on all 4 ch | `""` on `PRO 14`, `15`, `16`, `17` | PASS |

---

## 2. Programmatic Fact-Checking of Claims in `exegetical_note`

### A. Full 39-Book WLC Corpus Frequency & Hapax Verification
| Ref | Lemma / Strong’s | Note Claim | WLC Corpus Verified Count | Status |
|---|---|---|---|---|
| `14:1` | `חַכְמוֹת` (`H2454`) | rare plural construct (echoing `1:20; 9:1`) | `5×` OT (`Prov 1:20; 9:1; 14:1; 24:7; Ps 49:4`) | PASS |
| `14:3` | `חֹטֶר` (`H2415`) | only here and `Isa 11:1` | `2×` OT (`Isa 11:1; Prov 14:3`) | PASS |
| `14:10` | `מָרַּת` (`H4787`) | hapax | `1×` OT (`Prov 14:10`) | PASS |
| `14:28` | `רָזוֹן` (`H7333`) | hapax | `1×` OT (`Prov 14:28`) | PASS |
| `14:34` | `חֶסֶד II` (`H2617b`) | rare homograph (`cf. Lev 20:17`) | `2×` OT (`Lev 20:17; Prov 14:34`) | PASS |
| `15:11` | `אֲבַדּוֹן` (`H11`) / `שְׁאוֹל` (`H7585`) | `5th` of `9` `Sheol` in PRO; `cf. Job 26:6; Prov 27:20` | `H7585`: `9×` PRO (`66×` OT); `H11`: `5×` OT (`1×` PRO; `27:20` Qere `אֲבַדּוֹ` `H10`) | PASS |
| `16:1` | `מַעַרְכֵי` (`H4633`) | hapax | `1×` OT (`Prov 16:1`) | PASS |
| `16:10` | `קֶסֶם` (`H7081`) | uniquely positive royal-judicial sense | `11×` OT; `1×` PRO (`16:10`) | PASS |
| `16:26` | `אָכַף` (`H404`) | hapax | `1×` OT (`Prov 16:26`) | PASS |
| `16:28` | `נִרְגָּן` (`H5372`) | sole `x-small` letter in `Prov.xml` | `1` `x-small` tag in `Prov.xml` (`16:28` final `ן`); `4×` OT | PASS |
| `16:30` | `עֹצֶה` (`H6095`) | hapax | `1×` OT (`Prov 16:30`) | PASS |
| `17:3` | `לִבּוֹת` (`H3826`) | plural `לִבּוֹת` | `7×` OT (`4×` PRO: `15:11; 17:3; 21:2; 24:12`) | PASS |
| `17:7` | `נָבָל` (`H5036`) | 1st of `3×` in PRO (`17:7, 21; 30:22`) | `3×` PRO (`18×` OT) | PASS |
| `17:14` | `גָּלַע` (`H1566`) | only in `Prov 17:14; 18:1; 20:3` | `3×` OT (`Prov 17:14; 18:1; 20:3`) | PASS |
| `17:22` | `גֵּהָה` (`H1456`) | hapax | `1×` OT (`Prov 17:22`) | PASS |
| `17:25` | `מֶמֶר` (`H4470`) | hapax | `1×` OT (`Prov 17:25`) | PASS |

### B. Swete LXX CSV (`Pro.14–17`) & NT (`SR.tsv`) Verification
- **Every Greek quotation** in `PRO 14–17` `exegetical_note` verified verbatim against `00-Swete_versification.csv` + `01-Swete_word_with_punctuations.csv` (the two ellipsis quotes at `16:25` — `ὁδὸς ... ἔρχεται` and `ὁδοὶ ... βλέπει εἰς πυθμένα ᾅδου` — also confirmed verbatim in `Pro.14:12` and `Pro.16:25`).
- **Swete `15:27–16:9` reordering** verified completely: `Pro.15:27` appends `MT 16:6`; `Pro.15:28` appends `MT 16:7`; `Pro.15:29` appends `MT 16:8`; `Pro.16:1` = `MT 16:9`; `Pro.16:2` = `MT 15:30`; `Pro.16:3` = `MT 15:32` (`MT 15:31` omitted); `Pro.16:4` = `MT 15:33`; `Pro.16:5a` echoes `MT 16:2a`; `Pro.16:6` = `MT 16:5`; `Pro.16:9` = `MT 16:4`; realigns at `Pro.16:10`.
- **Swete `17:16–21` transposition** verified: `MT 17:19b` moved to `Pro.17:16`; `Pro.17:19` retains `17:19a` only; `Pro.17:20` renders `MT 17:20` directly (one inaccurate clause fixed in `17:20`, see §3).
- **NT (`SR.tsv`)**: `Jas 3:6` (`16:27` note) verified (`Καὶ ἡ γλῶσσα πῦρ, ὁ κόσμος τῆς ἀδικίας...`).
- **External OT cross-references**: All `22` spot-checked (`Lev 20:17`, `Isa 11:1`, `Mic 7:4`, `Exod 34:6`, `Deut 25:3`, `Gen 32:21 [20]`, `2 Sam 17:8`, `Hos 5:13; 13:8`, `Isa 9:6 [7]`, `Ezek 21:3 [20:47]`, `Ps 2:12; 4:7 [6]; 7:10 [9]; 19:11 [10]; 22:9 [8]; 34:9 [8]; 36:5 [4]; 37:5; 49:16 [15]; 73:24`, `Jer 17:10`) confirmed exact in WLC XML including MT/English versification splits.
- **Note on `glossary_wisdom.json` (read-only informational flag, NOT modified):** Under `H2617 חֶסֶד`, the glossary summary accidentally transposed the Roman numerals (`חֶסֶד I ‘reproach’` vs `חֶסֶד II ‘steadfast love’`). BDB (`h.ed.ab` = `I` goodness/kindness; `h.ee.ab` = `II` shame/reproach) confirms `ch_14.json` (`14:34`) is **correct**.

---

## 3. Itemized Surgical Edits Applied (`5` Edits Across `3` Files)

| # | Ref | Field | Severity | Before | After | Source Basis |
|---:|---|---|---|---|---|---|
| 1 | **`PRO 14:4`** | `exegetical_note` | **HIGH (BDB homonym swap)** | `בָּר: as adjective בָּר I (‘clean, spotless, empty,’ H1249 ...); as noun בָּר III (‘threshed grain,’ H1250)` | `בַּר (pausal בָּר): as adjective בַּר II (‘clean, spotless,’ H1249; Strong’s also notes ‘empty’ ...); as noun בַּר III (‘threshed grain,’ H1250; BDB reserves בַּר I for ‘son’)` | `BrownDriverBriggs.xml`: `b.cv.ac` `בַּר I` = *son*; `b.dg.ab` `בַּר II` = *pure, clean* (`H1249`); `b.dg.ac` `בַּר III` = *grain* (`H1250`). |
| 2 | **`PRO 14:16`** | `exegetical_note` | LOW–MED (BDB label precision) | `מִתְעַבֵּר (עָבַר II H5674, ...)` | `מִתְעַבֵּר (denominative עָבַר, H5674b, ...)` | `BrownDriverBriggs.xml` `p.ah.ah` assigns no `mod="II"` (lists denominative `[עָבַר]` Hithp.); OSHB tags `5674 b`. |
| 3 | **`PRO 14:24`** | `exegetical_note` | LOW (Greek gloss precision) | `Swete LXX reads πανοῦργος, ‘prudence/shrewdness,’ for עָשְׁרָם` | `Swete LXX reads πανοῦργος, ‘a shrewd [one],’ for עָשְׁרָם` | Swete `Pro.14:24` uses substantive adjective `πανοῦργος` (masc. sg.), not abstract noun `πανουργία`. |
| 4 | **`PRO 16:14`** | `literary` (`OLV`) | **MED (MT number fidelity)** | `A king’s wrath is a messenger of death,` | `A king’s wrath is like messengers of death,` | MT `Prov.16.14` has plural construct `מַלְאֲכֵי־מָוֶת` (*messengers of death*); old `OLV` singularized to Swete LXX `ἄγγελος θανάτου`. Now aligned with `OAV` and `ODV`. |
| 5 | **`PRO 17:20`** | `exegetical_note` | **MED (Swete LXX note error)** | `Because Swete LXX shifted 17:19b to 17:16, Swete Pro.17:20 aligns closely with MT 17:20 while shifting MT 17:21a into Pro.17:21.` | `Because Swete LXX moved MT 17:19b up to Pro.17:16, Swete Pro.17:20 renders MT 17:20 directly (ὁ δὲ σκληροκάρδιος οὐ συναντᾷ ἀγαθοῖς. ἀνὴρ εὐμετάβολος γλώσσῃ ἐμπεσεῖται εἰς κακά), with MT 17:21 opening Pro.17:21 (paraphrased as καρδία δὲ ἄφρονος ὀδύνη τῷ κεκτημένῳ αὐτήν).` | Direct check of Swete `Pro.17:19–21`: `MT 17:21a` was not "shifted into `Pro.17:21`" — it opens `Pro.17:21`. |

*(Chapter 15 `ch_15.json`: `0` errors found, `0` edits made.)*

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PRO", range(14, 18))`:**
  - `chapters: 4, verses: 129, poetry: 129`
  - `h3068: 25, h3069: 0, h3050: 0, oav_yhwh: 25, olv_yahweh: 25, odv_yahweh: 25`
  - `sheol_ok: 2, kq_ok: 6, kq_total: 6, kq_pairs: 6`
  - `warnings: [], info: []`
  - `issues: ['PRO 14: missing auditor_model', 'PRO 15: missing auditor_model', 'PRO 16: missing auditor_model', 'PRO 17: missing auditor_model']` *(expected — Pass 3 stamps it)*
- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)`:**
  - `PRO 14`: `([], [])` | `auditor_model=''`
  - `PRO 15`: `([], [])` | `auditor_model=''`
  - `PRO 16`: `([], [])` | `auditor_model=''`
  - `PRO 17`: `([], [])` | `auditor_model=''`
- **Custom Charter/Typography/DSS/Quote Audit:** `0` issues.
