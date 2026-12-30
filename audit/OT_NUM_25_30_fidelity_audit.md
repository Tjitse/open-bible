# Pass 2A — Fidelity, Source-Text & Glossary Audit Report: Numbers 25–30

**Corpus:** Open Bible Clean-Room Old Testament — Numbers 25–30 (`ch_25.json`–`ch_30.json`, 6 chapters, 194 verses, 2,256 WLC/OSHB tokens)  
**Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_25_36.md` (§§2–7), and `translations/ot/LEV/ch_23.json`  
**Audit Date:** 2026-12-29  
**Translator Model:** `Gemini Neon (XHigh)`  
**`auditor_model` Status:** Left strictly empty (`""`) across all 6 chapters (stamped only at Pass 3).  
**Final Pipeline Status:** `export_bible.audit_ot_chapter('NUM', ch, src, tr)` = **`0 errors, 0 warnings`** on ALL 6 chapters (`25–30`).  
**Total Surgical Edits Applied:** **5 replacements** across **2 files** (`ch_25.json`: 1 edit; `ch_29.json`: 4 edits; `ch_26.json`, `ch_27.json`, `ch_28.json`, `ch_30.json`: 0 edits needed).

---

## 1. Per-Chapter Summary & Governance Gate Results

| Chapter | Verses | WLC Tokens | `H3068` (`יהוה`) | `H430` (`אֱלֹהִים`) | Poetry (`is_poetry` / `\n`) | K/Q Pairs | `audit_ot_chapter` | Bad Ratios (`<0.85` / `>4.2`) | Quote / MD / Bracket / `LORD` | `auditor_model` | Edits |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 25`** | 19 | 232 | **6** (`3, 4[3×], 10, 16`) | **3** (`25:2[2×]` *gods*, `25:13` *God*) | `0` / `0` | `0` | **0 err, 0 warn** | `0` | `0` | `""` | **1** |
| **`NUM 26`** | 65 | 674 | **6** (`1, 4, 9, 52, 61, 65`) | `0` | `0` / `0` | **1** (`26:9`) | **0 err, 0 warn** | `0` | `0` | `""` | `0` |
| **`NUM 27`** | 23 | 319 | **12** (`3, 5, 6, 11, 12, 15, 16, 17, 18, 21, 22, 23`) | **1** (`27:16` *God*) | `0` / `0` | `0` | **0 err, 0 warn** | `0` | `0` | `""` | `0` |
| **`NUM 28`** | 31 | 348 | **13** (`1, 3, 6, 7, 8, 11, 13, 15, 16, 19, 24, 26, 27`) | `0` | `0` / `0` | `0` | **0 err, 0 warn** | `0` | `0` | `""` | `0` |
| **`NUM 29`** | 39 | 420 | **7** (`2, 6, 8, 12, 13, 36, 39`) | `0` | `0` / `0` | `0` | **0 err, 0 warn** | `0` | `0` | `""` | **4** |
| **`NUM 30`** | 17 | 263 | **8** (`1, 2, 3, 4, 6, 9, 13, 17`) | `0` | `0` / `0` | `0` | **0 err, 0 warn** | `0` | `0` | `""` | `0` |
| **TOTAL** | **194** | **2,256** | **52×** | **4×** (`2×` *gods*, `2×` *God*) | **`0` / `0`** | **1** | **0 err, 0 warn** | **`0`** | **`0`** | **`""`** | **5** |

- **Divine Name Policy (`CHARTER.md` §5.1):** `100%` exact per-verse match across all 52 `H3068` occurrences (`OAV = YHWH`, `OLV = Yahweh`, `ODV = Yahweh`). Zero `LORD` occurrences in any tier. Zero `H3069`, `H3050`, `H136`, `H410`, or `H113` in `NUM 25–30`.
- **Formatting & Quote Balance:** Zero straight ASCII quotes (`'`/`"`), 100% balanced curly double quotes (`“ ”`) per chapter across all three tiers and per verse in `exegetical_note`, zero single square brackets `[...]` in `OLV`/`ODV`, zero stray markdown italics (`*...*` / `_..._`), zero `\bshall\b` or contractions in `ODV`, and zero doubled adjacent words.

---

## 2. Itemized Surgical Edits Applied

| # | File & Ref | Field | Before | After | Source-Verified Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `ch_25.json` (`25:13`) | `exegetical_note` | `refers to Israel’s covenant Lord` | `refers to Israel’s covenant God` | Precision fix: `25:13` (`לֵאלֹהָיו`, `H430`) refers to *God* (`אֱלֹהִים`), not `אֲדֹנָי` (`H136`). |
| 2 | `ch_29.json` (`29:1`) | `analytical` (`OAV`) | `a holy convocation shall be for you` | `a sacred-convocation shall be for you` | Harmonization lock with `LEV 23:2, 3, 4, 7, 8, 21, 24, 27, 35, 36, 37` and `NUM 28:18, 25, 26` (`OAV` = `sacred-convocation` on `מִקְרָא־קֹדֶשׁ`, `H4744 + H6944`). |
| 3 | `ch_29.json` (`29:1`) | `exegetical_note` | `OAV/OLV ‘holy convocation,’ ODV ‘sacred assembly’` | `OAV ‘sacred-convocation,’ OLV ‘holy convocation,’ ODV ‘sacred assembly’` | Updates note to match the corrected `OAV` lock and `NUM 28:18` note verbatim. |
| 4 | `ch_29.json` (`29:7`) | `analytical` (`OAV`) | `a holy convocation shall be for you` | `a sacred-convocation shall be for you` | Harmonization lock with `LEV 23:27` and `NUM 28:18, 25, 26` (`OAV` = `sacred-convocation`). |
| 5 | `ch_29.json` (`29:12`) | `analytical` (`OAV`) | `a holy convocation shall be for you` | `a sacred-convocation shall be for you` | Harmonization lock with `LEV 23:35` and `NUM 28:18, 25, 26` (`OAV` = `sacred-convocation`). |

---

## 3. Chapter-by-Chapter Crux, Text-Critical & Harmonization Verification

### 3.1 Numbers 25 (`ch_25.json`, 19 vv)
- **`25:1` `חָלַל` IV:** Properly rendered *began* (Hiphil `וַיָּחֶל`, overriding OSHB *profane*), with Swete LXX `ἐβεβηλώθη` (*was profaned*) documented in `exegetical_note`.
- **`25:2` `H430` (`2×`):** Both occurrences (`אֱלֹהֵיהֶן`, `לֵאלֹהֵיהֶן`) strictly lowercase **`gods`** across all three tiers (LXX `τῶν εἰδώλων αὐτῶν` noted).
- **`25:4` `וְהוֹקַע`:** Rendered *impale [publicly-expose]* / *impale* (LXX `παραδειγμάτισον` noted).
- **`25:5` `ב/פ` Variant:** MT `שֹׁפְטֵי` (*judges*) preserved in all tiers; Swete LXX `ταῖς φυλαῖς` (*tribes*) documented.
- **`25:8` Double OT Hapax:** `הַקֻּבָּה` (`H6898`, *vaulted-tent / inner tent*) and `קֳבָתָהּ` (`H6897`, *her belly*) translated accurately and paired acoustic pun + LXX `κάμινον`/`μήτρας` documented.
- **`25:9` Plague Toll:** **`twenty-four thousand`** (`24,000`), matching MT/SP/LXX; `1 Cor 10:8` (*23,000*) noted transparently without harmonizing MT.
- **`25:12` `בְּרִיתִי שָׁלוֹם`:** Suffix-construct anomaly (`my covenant of peace`) preserved across all tiers; classical *vav qeti’a* tradition (`b. Qiddushin` 66b; *Soferim*) documented.
- **`25:13` `H430` (`1×`):** Strictly capitalized **`God`** (`his God`). Note tightened from *covenant Lord* → **`covenant God`** (Edit #1).
- **`25:19` Hinge (`3` tokens: `וַיְהִי אַחֲרֵי הַמַּגֵּפָה`):** Word counts/ratios verified within `3–12w` (`OAV`: 6w / `2.00`; `OLV`: 7w / `2.33`; `ODV`: 4w / `1.33`). `MT 25:19 = Eng/LXX 26:1a` *pisqa beʾemṣaʿ pasuq* boundary split documented at both `25:19` and `26:1`.

### 3.2 Numbers 26 (`ch_26.json`, 65 vv)
- **`26:9` Masoretic *Ketiv/Qere* Hard Lock:** Verified directly against `data/ot/NUM/ch_26.json`:
  - **`ketiv_qere`:** `[{'ketiv': 'קרואי', 'qere': 'קְרִיאֵי'}]` (exact mirror inversion of `NUM 1:16`, where WLC Ketiv is `קריאי` and Qere is `קְרוּאֵי` — confirmed against `translations/ot/NUM/ch_01.json`).
  - Primary tiers follow *Qere* (`called-ones [chosen]` / `chosen` / `chosen leaders`), harmonized with `NUM 1:16`; both exact forms documented in `exegetical_note`.
- **`26:11` Korah’s Sons Spared:** Accurately rendered (*Yet [the] sons of Korah did not die.* / *Yet the sons of Korah did not die.* / *However, the sons of Korah did not die.*).
- **`26:15–47` 33-Verse Swete LXX Tribal Reordering Audit:** Verified every single `LXX 26:NN` verse citation and Greek transliteration/numeral in `ch_26.json` notes directly against the actual `lxx_text` array in `data/ot/NUM/ch_26.json`:
  - Gad (`MT 15–18`) → correctly mapped to `LXX 26:24–27` (`44,500` at `LXX 26:27`).
  - Judah (`MT 19–22`) → correctly mapped to `LXX 26:15–18` (`76,500`).
  - Issachar (`MT 23–25`) → correctly mapped to `LXX 26:19–21` (`64,300`).
  - Zebulun (`MT 26–27`) → correctly mapped to `LXX 26:22–23` (`60,500`).
  - Joseph / Manasseh & Ephraim (`MT 28–37`) → correctly mapped to `LXX 26:32–41` (Manasseh `52,700`, Ephraim `32,500`, Becher omitted at `LXX 26:39`, Zelophehad’s daughters at `LXX 26:37`).
  - Benjamin (`MT 38–41`) → correctly mapped to `LXX 26:42–45` (`35,500`, Hupham omitted at `LXX 26:43`).
  - Dan (`MT 42–43`) → correctly mapped to `LXX 26:46–47` (`64,600` = `χʹ`).
  - Asher (`MT 44–47`) → correctly mapped to `LXX 26:28–31` (`43,600`, Serah as `Κάρα` at `LXX 26:30`).
  - Naphtali (`MT 48–50`) → resynced 1:1 (`30,300` at `LXX 26:50`).
  - **ZERO** notes cite a misaligned `lxx_text` entry as a parallel for the wrong tribe!
- **`26:33` Daughters of Zelophehad:** Exact MT order **`Mahlah, Noah, Hoglah, Milcah, Tirzah`**.
- **`26:46` `Serah` (NOT `Sarah`):** Verified **`Serah`** across all 3 tiers (`0` occurrences of `Sarah` anywhere in `NUM 25–30`).
- **`26:51` Arithmetic:** MT tribal counts sum exactly to **`601,730`** (`43,730+22,200+40,500+76,500+64,300+60,500+52,700+32,500+45,600+64,400+53,400+45,400 = 601,730`; delta `-1,820` vs `NUM 1:46` `603,550`). Swete LXX B tribal figures sum to **`570,930`** (`-30,800` vs stated `601,730`). Levites (`26:62`) = **`23,000`** (`+1,000` vs `NUM 3:39` `22,000`).

### 3.3 Numbers 27 (`ch_27.json`, 23 vv)
- **`27:1` Daughters of Zelophehad:** Exact MT order **`Mahlah, Noah, Hoglah, Milcah, Tirzah`** (matching `26:33`; contrast `36:11`).
- **`27:16` `H430` (`1×`):** Strictly capitalized **`God`** (*the God of the spirits of all flesh*, harmonized with `NUM 16:22`).
- **`27:17` Shepherd Simile:** OSHB `binding-house of the shepherds` overridden on `H7462` → `OAV` *like sheep which have no shepherd*, `OLV` *like sheep that have no shepherd*, `ODV` *like sheep without a shepherd* (echoing `1 Kgs 22:17; Ezek 34:5; Matt 9:36; Mark 6:34`).
- **`27:18–23` Joshua’s Investiture:** `מֵהוֹדְךָ` (`27:20`, sole Torah× of `H1935`), `Urim` (`27:21`, `מִשְׁפַּט הָאוּרִים`), singular `יָדְךָ` (`27:18`) vs dual `יָדָיו` (`27:23`), and **`4Q27`/SP `DEU 3:21–22` expansion** after `27:23` all accurately rendered and documented.

### 3.4 Numbers 28–29 (`ch_28.json`, 31 vv; `ch_29.json`, 39 vv) — `LEV 23` Harmonization Audit
- **`אִשֶּׁה` (`H801`, `10×`: 7× ch. 28 + 3× ch. 29):** **10/10** rendered **`food-offering`** (`OAV`) / **`food offering`** (`OLV`/`ODV`), overriding OSHB *offering made by fire* and wrong lemma `אִשָּׁה`.
- **`מִקְרָא־קֹדֶשׁ` (`H4744 + H6944`, `6×`):** `NUM 28:18, 25, 26` matched `LEV 23` verbatim (`sacred-convocation` / `holy convocation` / `sacred assembly`), while **`NUM 29:1, 7, 12` `OAV` drifted to `holy convocation`** — **fixed to `sacred-convocation`** (Edits #2–#5).
- **Two-Tier Work Bans (`H4399`):** `6/6` Tier 2 festival bans (`28:18, 25, 26; 29:1, 12, 35`) match `LEV 23` verbatim (*any work of laborious-service* / *no laborious work* / *no ordinary work*); Tier 1 Day of Atonement ban (`29:7`) matches `LEV 23:3, 28, 30, 31` verbatim (*no work at all*).
- **`28:7` `נֶסֶךְ שֵׁכָר`:** Rendered *drink-offering [libation] of strong-drink* / *strong drink* / *fermented drink* (LXX `σίκερα`).
- **`28:27` vs `LEV 23:18–19` Quota Difference:** MT `2` bulls, `1` ram, `7` lambs preserved faithfully without harmonization; `LEV 23:18–19` (`1` bull, `2` rams, `7` lambs + `2` peace-offering lambs) documented transparently.
- **`29:7` `וְעִנִּיתֶם` (`H6031b`):** OSHB *be occupied* overridden → *afflict [humble]* / *afflict* / *deny* (matching `LEV 23:27`).
- **`29:12–34` 70-Bull Countdown:** Descending **`13→12→11→10→9→8→7` = `70` bulls**, `14` rams, `98` lambs, `7` goats verified.
- **`29:15#1` *Punctum Extraordinarium*:** Verified directly in WLC source JSON (`וְעִשָּׂרׄוֹן`, `U+05E8 U+05C4`) and documented accurately alongside Swete LXX omitting `καί` (`δέκατον δέκατον`).
- **`29:35` `עֲצֶרֶת` (`H6116`):** Harmonized verbatim with `LEV 23:36` (**`solemn-assembly`** / **`solemn assembly`** / **`solemn assembly`**).

### 3.5 Numbers 30 (`ch_30.json`, 17 vv)
- **Swete LXX & English Numbering:** 100% 1:1 with Swete LXX across all 17 verses; **`MT/LXX 30:1 = English 29:40`** and **`MT/LXX 30:2–17 = English 30:1–16`** explicitly flagged at `30:1` and `30:2`.
- **`אֱסָר` (`H632`):** All **11/11** OT occurrences verified (`30:3, 4, 5[2×], 6, 8, 11, 12, 13, 14, 15`), consistently rendered *binding-obligation [pledge]* / *binding pledge*.
- **`30:3` `חָלַל` III (`לֹא יַחֵל דְּבָרוֹ`):** Properly distinguished from `25:1` (`חָלַל` IV *began*) → *profane [break]* / *break*.
- **`30:7, 9` `מִבְטָא` (`H4008`, `2/2` OT):** Rendered *rash-utterance* / *rash utterance* in both verses.
- **`30:14` `לְעַנֹּת` (`H6031b`):** OSHB *be occupied* overridden → *afflict [humble]* / *afflict* / *deny*.
- **`30:16` MT vs Swete LXX Suffix Variant:** MT **`עֲוֺנָהּ`** (*her guilt*) preserved across all three tiers; Swete LXX `τὴν ἁμαρτίαν αὐτοῦ` (*his own sin*) accurately documented.

---

## 4. Strict Anti-Lacuna Qumran / DSS Audit (`brief_25_36.md` §6.1)

Every single Qumran/Judaean Desert mention in `NUM 25–30` was machine-scanned and manually verified:

| Manuscript | Authorized Extant Bounds (`NUM 25–30`) | Actual Affirmative Citations Found | Lacuna Violations |
| :--- | :--- | :--- | :---: |
| **`4QNumᵇ` (`4Q27`)** | `25:4–8, 16–18`; `26:1–32, 62–65`; `27:1–10, 18–23`; `28:13–17, 28–31`; `29:10–13, 16–18, 26–30`; `30:1–3, 5–9, 15–17` | Strictly inside authorized bounds (explicit lacuna notes at `25:12, 19`, `26:33, 51`, `27:17`, `28:7, 27`, `29:15`, `30:4, 14` state it is **lacunose**) | **0** |
| **`4QLev-Numᵃ` (`4Q23`)** | `26:5–7`; `30:7–13` | Strictly at `26:5–7` and `30:7–13` | **0** |
| **`XHev/SeNumᵇ` (`XHev/Se2`)** | `27:2–13` | Strictly at `27:2–13` | **0** |
| **`4Q121`, `1Q3`, `2Q6–2Q9`, `5/6Hev1a`, `Mur1`** | NONE in `NUM 25–30` | Zero affirmative citations (mentioned solely inside `v. 1` chapter-header anti-lacuna disclaimers stating they are completely lacunose) | **0** |

---

## 5. Additional Note Accuracy Spot-Checks
- **Token-index verification:** All `Token N <hebrew>` citations matched `sv['tokens'][N-1]` (`30:3` cites `token 14 לֹא יַחֵל דְּבָרוֹ`, where token 14 is indeed `יַחֵל`).
- **Swete LXX Greek-phrase verification:** All quoted Greek readings in `ch_25`, `ch_26` (`1–14, 48–65`, plus remapped `15–47`), `ch_27`, `ch_28`, `ch_29`, and `ch_30` matched `lxx_text` accurately (flagged items were explicit `omits` notes or dictionary nominative `ὁρισμός` for `ὁρισμῷ` at `30:3`).
- **`H3068`, `H801`, `H352`, `H8163`, `H632` counts:** Confirmed exact (`ch_28`: `H3068=13, H801=7, H352=7, H8163=3`; `ch_29`: `H3068=7, H801=3, H352=21, H8163=10`; `ch_30`: `H3068=8, H632=11`).
- **Untouched Directories:** Zero modifications made to `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`, or `data/ot/glossary_pentateuch.json`.
