# Pass 2A Fidelity Audit Report — Daniel (`DAN`) Chapters 4–6

- **Scope:** `DAN 4–6` (`3` chapters, `93` MT verses, `1,674` JSON tokens / `1,726` WLC XML element nodes incl. K/Q dual nodes, `100%` Biblical Aramaic)
- **Files Audited:**
  - `json/ot/DAN/ch_04.json` (`34` vv, `599` tokens, `2` poetic / `32` prose)
  - `json/ot/DAN/ch_05.json` (`30` vv, `524` tokens, `0` poetic / `30` prose)
  - `json/ot/DAN/ch_06.json` (`29` vv, `551` tokens, `2` poetic / `27` prose)
- **Primary Sources Verified Against:** `sources/morphhb/wlc/Dan.xml`, `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (BOTH Old Greek `Dan` AND Theodotion `Dat`), `data/ot/DAN/brief_DAN.md`, `data/ot/glossary_major_prophets.json`, and `CHARTER.md` v2.0.
- **Audit Status:** **PASS WITH 5 SURGICAL EDITS APPLIED** (`ch_04.json`: 3 note edits; `ch_05.json`: 3 note edits; `ch_06.json`: 0 edits required). `auditor_model` deliberately left `""` across all three chapters (reserved for Pass 3).

---

## 1. Itemized Surgical Edits Applied

| # | File & Ref | Field | Issue Found | Source Verification | Fix Applied |
|---:|---|---|---|---|---|
| 1 | `ch_04.json` (`DAN 4:13`) | `exegetical_note` | Internal tier meta-language (`OLV/ODV`) violating clean-room note hygiene | Hygiene audit (`META_RE`) | `hence ‘mind’ in OLV/ODV (parallel to…` → `hence ‘mind’ (parallel to…` |
| 2 | `ch_04.json` (`DAN 4:33`) | `exegetical_note` | Swapped morph label (`two Hophal 3fs/1cs perfects`) — `הָתְקְנַת` is parsed `AVHp3fs` in `Dan.xml` (while read as 1cs *I was re-established*, matching `Dat 4:33` `ἐκραταιώθην`), and `הוּסְפַת` is `AVHp3fs` (*was added*, agreeing with f. `רְבוּ`) | `Dan.xml` (`8627 AVHp3fs`, `3255 AVHp3fs`), `Dat 4:33` (`ἐκραταιώθην`) | `two Hophal perfects—הָתְקְנַת (תְּקַן H8627, ‘I was set in order / re-established’, 1cs sense matching Theodotion ἐκραταιώθην though morphologically 3fs) and הוּסְפַת (יְסַף H3255, 3fs ‘was added’, agreeing with feminine רְבוּ)` |
| 3 | `ch_04.json` (`DAN 4:33`) | `exegetical_note` | Inaccurate Swete OG word count (`twelve words`) | `01-Swete_word_with_punctuations.csv` (`Dan 4:33` = **`15`** words: `ἐν ἐκείνῳ τῷ καιρῷ ἀποκατεστάθη ἡ βασιλεία μου ἐμοὶ καὶ ἡ δόξα μου ἀπεδόθη μοι.`) | `twelve words` → `fifteen words` |
| 4 | `ch_05.json` (`DAN 5:3`) | `exegetical_note` | Inaccurate Swete OG word count (`seven words`) | `01-Swete_word_with_punctuations.csv` (`Dan 5:3` = **`6`** words: `καὶ ἠνέχθη, καὶ ἔπινον ἐν αὐτοῖς·`) | `seven words` → `six words` |
| 5 | `ch_05.json` (`DAN 5:11`) | `exegetical_note` | Imprecise `H5094` distribution claim (`occurring only here and v. 14`) — `Dan.xml` tags `H5094` `4×` (`5094 a` `נְהִיר`/Q `נְהוֹרָא` in `2:22` bis, plus `5094 b` `נַהִירוּ` in `5:11, 14`) | `Dan.xml` (`Dan.2.22` `c/5094 a`, `Dan.5.11` `5094 b`, `Dan.5.14` `5094 b`) | `נַהִירוּ (‘illumination / light’, H5094, the abstract feminine noun occurring only here and v. 14; cognate with נְהִיר / Qere נְהוֹרָא in 2:22, also tagged H5094)` |
| 6 | `ch_05.json` (`DAN 5:27`) | `exegetical_note` | MT/EV offset clarity on `Ps 62:10` (consistent with `DAN 6:11`'s `Ps 55:18 (EV 55:17)`) | MT `Ps 62:10` = EV `62:9` | `; cf. Job 31:6; Ps 62:10)` → `; cf. Job 31:6; Ps 62:10 [EV 62:9])` |

*(Note: Items 2 and 3 both occur in `DAN 4:33`, yielding 6 targeted replacements across 5 verses in `ch_04.json` and `ch_05.json`. `ch_06.json` required `0` edits.)*

---

## 2. Quantitative & Divine-Name / Glossary Verification

| Metric | Verified Result | Notes |
|---|---|---|
| `H3068` / `H3069` / `H3050` | **`0` / `0` / `0`** | `0` `YHWH` / `Yahweh` / `LORD` across all 3 tiers in `DAN 4–6` |
| `H426` (`אֱלָהּ`, Aram. *God/gods*) | **`26`** (`4` / `10` / `12`) | Exact match to brief/target |
| `H5943` (`עִלָּאָה`, Aram. *Most High*) | **`7`** (`5` / `2` / `0`) | Rendered `Most-High` (`OAV`) / `Most High` (`OLV`/`ODV`) |
| `H7328` (`רָז`, *mystery*) | **`1`** (`1` / `0` / `0`) | `4:6` = 9th and final occurrence in `DAN` (`Dan.xml` confirmed) |
| `H6591` (`פְּשַׁר`, *interpretation*) | **`17`** (`8` / `9` / `0`) | Consistent across all tiers |
| `H4437` (`מַלְכוּ`, *kingdom*) | **`30`** (`11` / `9` / `10`) | Consistent across all tiers |
| `H7985` (`שָׁלְטָן`, *dominion*) | **`5`** (`3` / `0` / `2`) | Consistent across all tiers |
| `H5957` (`עָלַם`, *everlasting/age*) | **`6`** (`2` / `1` / `3`) | Consistent across all tiers |
| `H1882` (`דָּת`, *law/decree*) | **`4`** (`0` / `0` / `4`) | All 4 in `ch 6` (`6:6, 9, 13, 16`) |
| `H2942` (`טְעֵם`, *decree/taste*) | **`3`** (`1` / `0` / `2`) | Consistent across all tiers |
| `H6600` (`פִּתְגָם`, *sentence/decree*) | **`1`** (`1` / `0` / `0`) | `4:14` |
| `H5894` (`עִיר`, *watcher*) | **`3`** (`3` / `0` / `0`) | Exclusively `4:10, 14, 20` (`Dan.xml` confirmed) |
| `H6922` (`קַדִּישׁ`, *holy / holy one*) | **`7`** (`6` / `1` / `0`) | Consistent across all tiers |
| `H2423` (`חֵיוָה`, *beast*) | **`9`** (`8` / `1` / `0`) | Consistent across all tiers |
| `H2376` (`חֵזֶו`, *vision*) | **`4`** (`4` / `0` / `0`) | Consistent across all tiers |
| `H606` (`אֱנָשׁ`, *humankind/man*) | **`15`** (`8` / `4` / `3`) | Consistent across all tiers |

---

## 3. Masoretic *Ketiv/Qere* Verification (`33` vv / `52` pairs)

- Programmatically extracted all `52` `<w type="x-ketiv">` / `<rdg type="x-qere">` pairs across `Dan.xml` chapters `4–6` (`ch 4`: `12` vv / `21` pairs; `ch 5`: `14` vv / `24` pairs; `ch 6`: `7` vv / `7` pairs).
- **Result:** **`52 / 52`** verified exact pointed NFC matches (ignoring cantillation/meteg/slashes) inside `exegetical_note` (`0` real pointing diffs), and **`52 / 52`** primary tiers faithfully follow *Qere*.

---

## 4. MT-vs-EV Offsets & Swete `Dan` (OG) vs. `Dat` (Th) CSV Verification

- **Offsets Verified:**
  - `DAN 4:1–34` = `EV 4:4–37` (`+3` shift, noted in `4:1`–`4:34`).
  - `DAN 6:1` = `EV 5:31` = Swete `Dan`/`Dat 5:31`; `DAN 6:2–29` = `EV 6:1–28` = Swete `Dan`/`Dat 6:1–28` (`-1` shift, noted in `6:1`–`6:29`).
- **All `17` JSON `lxx_text` Blanks Verified Against Swete CSV:**
  - `4:3–6` (`4` vv): empty in OG `Dan 4:3–6`, extant in `Dat 4:3–6`.
  - `4:31–32` (`2` vv): empty in OG `Dan 4:31–32`, extant in `Dat 4:31–32`.
  - `5:14–15` (`2` vv): empty in OG `Dan 5:14–15`, extant in `Dat 5:14–15`.
  - `5:18–22` (`5` vv): empty in OG `Dan 5:18–22`, extant in `Dat 5:18–22`.
  - `5:24–25` (`2` vv): empty in OG `Dan 5:24–25`, extant in `Dat 5:24–25` (`Μανή, θεκέλ, φαρές`).
  - `6:8` (`1` v): **accurately diagnosed** in `DAN 6:8` note! MT `6:8` = EV `6:7` = Swete `Dan/Dat 6:7` (extant in both OG and Th); it is MT `6:9` (= EV `6:8` = Swete `6:8`) that is blank in OG `Dan 6:8` and extant in `Dat 6:8`.
  - `6:29` (`1` v): **accurately diagnosed** in `DAN 6:29` note! Absent solely due to the `-1` offset; extant at both `Dan 6:28` and `Dat 6:28`.
- **Greek Quotes (`42` spans checked directly against `01-Swete_word_with_punctuations.csv`):**
  - `0` bare OXIA codepoints in notes; `0` stray periods after `;`/`·`.
  - `35/42` exact NFC substring matches in `Dan`/`Dat` ch `3–7`.
  - Remaining `7` verified benign: `4:12` `χόρτος` (lemma for `χόρτῳ`), `4:13` `ἑπτὰ καιροί` (contextual acute vs. Swete grave `καιροὶ`), `4:20` `εἲρ καὶ ἅγιον` (Swete CSV carries typo rough-grave `ἃγιον`; note properly preserves `ἅγιον`), `5:5` `τοὺς ἀστραγάλους τῆς χειρός` (TONOS vs. Swete OXIA `ἀστραγάλους`), `5:7` `τρίτος … ἄρξει` (ellipsis), `6:3` `τακτικούς` (acc. pl. for nom. pl. `τακτικοὶ`), `6:23` `ἔφραξαν στόματα λεόντων` (NT citation of Heb 11:33).

---

## 5. Cruces, Hapax, BDB & Qumran DSS Verification

- **Cruces Checked:** `4:10, 14, 20` (*watcher*, `עִיר` `H5894`); `4:13` (*seven periods of time*, `שִׁבְעָה עִדָּנִין`); `4:24` (`פְּרֻק` `H6562` *break off* vs. OG/Th *redeem*); `5:25–28` (*Mene, Mene, Tekel, Parsin* / *Peres*); `5:30–6:1` (Belshazzar / Darius the Mede; OG `5:31` *Artaxerxes of the Medes*); `6:9` (*law of the Medes and Persians*); `6:23` (*his angel* `מַלְאֲכֵהּ`, omitted in OG `Dan 6:22`, extant in `Dat 6:22`).
- **Hapax & Exclusive-Distribution Checks (`Dan.xml` & full WLC):**
  - All `19` hapax tags (`H2031`, `H598`, `H5043`, `H1528`, `H7672`, `H280`, `H2103`, `H5396`, `H3745`, `H5330`, `H1079`, `H7712`, `H956`, `H2908`, `H5075`, `H1761`, `H8238`, `H5053`, `H2868`, `H773`) verified `1×` in full WLC.
  - `H363` (`אִילָן`, `6×` exclusively `DAN 4`), `H5894` (`עִיר`, `3×` exclusively `DAN 4`), `H5632` (`סָרְכִין`, `5×` exclusively `DAN 6`), `H8411` (`תְּדִירָא`, `2×` `DAN 6:17, 21`), `מֶלֶךְ שְׁמַיָּא` (`1×` WLC, `Dan 4:34`), `מָרֵא־שְׁמַיָּא` (`1×` WLC, `Dan 5:23`) — all verified.
  - `H5094` (`נַהִירוּ` vs. `נְהִיר` in `2:22`) clarified in Edit #5.
- **BDB Verification (`BrownDriverBriggs.xml`):**
  - `DAN 6:19` `דַּחֲוָה` (`H1761`, p. 1087): confirmed `<def>instr. of music</def>`.
  - `DAN 4:33` `תְּקַן` (p. 1118) & `יְסַף` (p. 1095): confirmed `Hoph.`.
- **DSS Extant Bounds Verification (DJD XVI / `4QDanᵃ/ᵇ/ᵈ`):**
  - `4QDanᵈ` (`4Q115`): extant MT `4:5–9, 12–14` (= EV `4:8–12, 15–17`) → `DAN 4:5` citation **verified**.
  - `4QDanᵃ` (`4Q112`): extant MT `4:29–30` (= EV `4:32–33`), `5:5–7, 12–14, 16–19` → `DAN 4:29, 5:5, 5:14, 5:18` citations **verified**.
  - `4QDanᵇ` (`4Q113`): extant MT `5:10–12, 14–16, 19–22`, `6:8–22, 27–29` (= EV `6:7–21, 26–28`) → `DAN 5:10, 5:14, 5:15, 5:18` (*correctly assigns `4QDanᵃ` to `5:18–19` and `4QDanᵇ` to `5:19–22`!*), `5:21, 5:22, 6:8, 6:27` citations **verified**.
  - Zero false lacuna claims found in `DAN 4–6`.

---

## 6. Hard Locks, Hygiene & Post-Edit Gate Results

- **Verse structure:** `89` prose (`0` `\n`) + `4` poetic (`4:31–32`, `6:27–28`, exact `\n` parity across `OAV`/`OLV`/`ODV`).
- **Word ratios:** all `93 × 3 = 279` tier strings inside `[0.85, 4.20]`.
- **Quotes & Typography:** `0` straight ASCII quotes (`'`/`"`); chapter-level double curly-quote balance `final_depth=0, errs=[]` across all `9` chapter×tier streams; `0` stray `*`/`_`; `0` ASCII `->`; `0` doubled words.
- **OLV/ODV bans:** `0` `LORD`, `0` `behold`, `0` `shall`, `0` contractions, `0` single `[...]`.
- **Exegetical-note hygiene (post-edit):** `0` meta-language, `0` bare OXIA codepoints, `0` stray `.` after `;`/`·`.
- **`export_bible.audit_ot_chapter`:**
  - `DAN 4`: `([], [])` (`auditor_model=''`)
  - `DAN 5`: `([], [])` (`auditor_model=''`)
  - `DAN 6`: `([], [])` (`auditor_model=''`)
- **`verify_major_prophets.py DAN` (filtered to `DAN 4–6`):** **`0` warnings, `0` non-auditor errors** — only the `3` expected notices:
  - `[ERR] DAN 4: missing auditor_model`
  - `[ERR] DAN 5: missing auditor_model`
  - `[ERR] DAN 6: missing auditor_model`
