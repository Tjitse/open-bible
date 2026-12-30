# Pass 2A — Fidelity, Source-Text & Glossary Audit: Deuteronomy 16–21 (`DEU 16–21`)

- **Scope:** `translations/ot/DEU/ch_16.json`–`ch_21.json` (6 chapters, 128 verses, 2,008 WLC/OSHB tokens)
- **Governing Standards:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_12_26.md` (§§3.2, 6.5–6.8, 7.1), `translations/ot/LEV/ch_23.json`
- **Base Text & Witnesses:** Westminster Leningrad Codex (WLC / `openscriptures/morphhb`), Swete Septuagint (`128/128` 1:1 aligned), Samaritan Pentateuch (`SP`), and verified Judaean Desert manuscripts (`DJD I, III, V, IX, XIV`)
- **Audit Status:** **PASS — `0 errors, 0 warnings`** across all 6 chapters via `export_bible.audit_ot_chapter('DEU', ch, src, tr)`
- **`auditor_model`:** Intentionally left `""` across all 6 chapters (reserved for Pass 3 stamp)
- **Total Surgical Edits Applied:** **5 edits** across **3 files** (`ch_18.json`, `ch_19.json`, `ch_21.json`); `0` edits required to main English tiers (`OAV`/`OLV`/`ODV`)

---

## 1. Per-Chapter Quantitative Verification Matrix

| Chapter | Verses | WLC Tokens | `H3068` (`YHWH`/`Yahweh`) | `H430` (`God`/`gods`) | `H3069/H3050/H136/H113/H410/H4733` | Poetry | K/Q Pairs | Swete LXX | Curly Quotes (`OAV`/`OLV`/`ODV`) | Ratio Range (`OAV` / `OLV` / `ODV`) | `audit_ot_chapter` | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 16`** | 22 | 334 | **22** (`1[2], 2[2], 5, 6, 7, 8, 10[2], 11[2], 15[3], 16[2], 17, 18, 20, 21, 22`) | **19** (`19 God / 0 gods`) | `0` | `0` | `0` | `22/22` | `0/0` / `0/0` / `0/0` | `[1.92–3.54]` / `[1.58–2.69]` / `[1.50–2.44]` | `0 err, 0 warn` | `""` |
| **`DEU 17`** | 20 | 368 | **11** (`1[2], 2[2], 8, 10, 12, 14, 15, 16, 19`) | **10** (`9 God / 1 gods [17:3#3]`) | `0` | `0` | `0` | `20/20` | `2/2` / `2/2` / `2/2` | `[1.50–2.69]` / `[1.29–2.63]` / `[1.04–2.86]` | `0 err, 0 warn` | `""` |
| **`DEU 18`** | 22 | 304 | **19** (`1, 2, 5[2], 6, 7[2], 9, 12[2], 13, 14, 15, 16[2], 17, 21, 22[2]`) | **10** (`9 God / 1 gods [18:20#16]`) | `0` | `0` | `0` | `22/22` | `3/3` / `3/3` / `3/3` | `[1.60–3.33]` / `[1.47–2.89]` / `[1.32–3.57]` | `0 err, 0 warn` | `""` |
| **`DEU 19`** | 21 | 332 | **9** (`1[2], 2, 3, 8, 9, 10, 14, 17`) | **8** (`8 God / 0 gods`) | `0` (`0× מִקְלָט`) | `0` | `0` | `21/21` | `1/1` / `1/1` / `1/1` | `[1.63–3.22]` / `[1.33–2.78]` / `[1.15–2.67]` | `0 err, 0 warn` | `""` |
| **`DEU 20`** | 20 | 316 | **7** (`1, 4, 13, 14, 16, 17, 18`) | **8** (`7 God / 1 gods [20:18#11]`) | `0` | `0` | `0` | `20/20` | `3/3` / `3/3` / `3/3` | `[1.77–2.75]` / `[1.43–2.33]` / `[1.39–2.11]` | `0 err, 0 warn` | `""` |
| **`DEU 21`** | 23 | 354 | **7** (`1, 5[2], 8, 9, 10, 23`) | **5** (`5 God / 0 gods`) | `0` | `0` | **`1`** (`21:7`) | `23/23` | `2/2` / `2/2` / `2/2` | `[1.79–2.94]` / `[1.58–2.50]` / `[1.47–2.40]` | `0 err, 0 warn` | `""` |
| **TOTAL** | **128** | **2,008** | **75× exact** | **60×** (`57 God / 3 gods`) | **`0`** | **`0`** | **`1`** | **`128/128`** | **100% balanced** | **`[1.04–3.57]` (all in `[0.85, 4.2]`)** | **`0 err, 0 warn`** | **`""`** |

---

## 2. Hard Gate & Formatting Audit

- **Divine Name (`H3068`):** Exact per-verse match across all 128 verses (`OAV = YHWH` 75×, `OLV = Yahweh` 75×, `ODV = Yahweh` ≥75×). **Zero `LORD`** anywhere in `OAV`, `OLV`, or `ODV`.
- **Foreign `gods` (`H430`):** Verified lowercase at all 3 required locations (`17:3#3` *other gods*, `18:20#16` *other gods*, `20:18#11` *their gods*).
- **Poetry Lock:** `0` poetic verses (`is_poetry: false` across all 128 verses; `0` `\n` line breaks).
- **Formatting & Clean-Room Hygiene:** `0` straight ASCII quotes (`'`/`"`) in any tier or `exegetical_note`; `100%` balanced curly double quotes (`“...”`) in all tiers and notes; `0` single square brackets `[...]` in `OLV`/`ODV`; `0` stray markdown `*`/`_` in any tier or note; `0` `\bshall\b` in `ODV`; `0` English contractions in `ODV`; `0` archaic diction (`unto/thou/thee/thy/shalt/lest/thereof/wherein`) in `ODV`; `0` doubled adjacent words; `0` double spaces; `0` raw OSHB gloss leaks (`forasmuch`, `Leb Qamay`, `brutish`, `partridge`, `Ēl persisteth`, `fillets`, `honeycomb`, `bind sheaves`, `murmur`, `smoothness`, `kinsman`, `villagers`, `profaned`, `pollute`, `shoot`, `occupied`, `delineate`, etc.).
- **Token-Index & Cross-Reference Audit:** Every `token #N <Hebrew>` citation in `exegetical_note` verified against `data/ot/DEU/ch_16..21.json` (`0` mismatches, `0` out-of-range indices). All WLC paragraph starts match source JSONs (`16`: `[1,9,13,18,21,22]`, `17`: `[1,2,8,14]`, `18`: `[1,3,6,9,14]`, `19`: `[1,8,11,14,15]`, `20`: `[1,10,19]`, `21`: `[1,10,15,18,22]`). All quoted Swete LXX Greek terms match actual `lxx_text` in source JSONs letter-for-letter.

---

## 3. Ketiv/Qere Verification (`DEU 21:7`)

- **Only K/Q in `DEU 16–21`:** `DEU 21:7` token `#5` (`source ketiv_qere: [{"ketiv": "שפכה", "qere": "שָׁפְכוּ"}]`).
- **Primary Tiers:** Follow Masoretic *Qere* **`שָׁפְכוּ`** (3cp plural: *Our hands did not shed this blood*).
- **`exegetical_note`:** Explicitly documents both *Ketiv* **`שפכה`** (`שָׁפְכָה`, 3fs collective) and *Qere* **`שָׁפְכוּ`** (3cp plural), plus Swete LXX `Αἱ χεῖρες ἡμῶν οὐκ ἐξέχεαν`, SP `שפכו`, and extant `4QDeutᶠ` (`4Q33`, `21:4–12`).

---

## 4. Key Cruces, Glossary Locks & `LEV 23` Harmonization Checks

- **`DEU 16` (Festivals & Judges):**
  - Harmonized with `LEV 23`: `Festival of Unleavened Bread` (`16:3, 8, 16` ↔ `LEV 23:6`), `Festival of Weeks` (`16:10, 16`), `Festival of Booths` (`OAV`/`OLV`) / `Festival of Shelters` (`ODV`) (`16:13, 16` ↔ `LEV 23:34`), `solemn-assembly [closing-gathering]` / `solemn assembly` (`16:8` `עֲצֶרֶת` ↔ `LEV 23:36`).
  - `16:7` `וּבִשַּׁלְתָּ`: `boil [cook]` (`OAV`) / `cook` (`OLV`/`ODV`), documenting tension with `EXO 12:9`, harmonization in `2 Chr 35:13`, and Swete LXX doubling `καὶ ἑψήσεις καὶ ὀπτήσεις`.
  - `16:9` BOTH `H2490a` tokens (`#5 מֵהָחֵל`, `#8 תָּחֵל`): rendered **`begin` / `start`** (overriding OSHB `pollute`).
  - `16:10` `מִסַּת` (`H4530`, confirmed `1×` Torah OT hapax) and `16:20` *Justice, and only justice* (`OLV`) / *You must pursue justice, and justice alone* (`ODV`) verified.
- **`DEU 17` (High Court & Law of the King):**
  - `17:6` 2/3 witnesses rule (+ `Heb 10:28` note) verified.
  - `17:9` Swete LXX Codex `B` omission (`הַכֹּהֲנִים הַלְוִיִּם וְאֶל־`) confirmed against actual `lxx_text` and accurately noted.
  - `17:10–11` `יוֹרוּךָ` (`H3384b`): `instruct` / `direct` / `give [legal instruction]` (overriding `shoot; pour`).
  - `17:14–20` Law of the King: `מֶלֶךְ` → LXX `ἄρχοντα` confirmed; `17:18` `מִשְׁנֵה הַתּוֹרָה הַזֹּאת` → LXX `τὸ δευτερονόμιον τοῦτο` confirmed; `17:14#11` `וְיָשַׁבְתָּה` and `17:20#10` `וּשְׂמֹאול` plene spellings verified.
- **`DEU 18` (Levites & Prophet Like Moses):**
  - `18:1` `אִשֵּׁי` (`H801`): locked `food-offerings [gift-offerings]` (`OAV`) / `food offerings` (`OLV`/`ODV`) matching `glossary_pentateuch.json`.
  - `18:3` `הַקֵּבָה` (`H6896`, confirmed `1×` Torah OT hapax) verified.
  - `18:6#10` `גָּר` (`H1481a` = `sojourning` / `residing` / `living`) vs. `18:22#21` `תָגוּר` (`H1481c` = `be afraid of`) cleanly separated.
  - `18:10#8–9` OSHB `H7081`/`H7080` transposition confirmed in source JSON and documented.
  - `18:15–22` Prophet like Moses: `18:15` & `18:18` `יָקִים`/`אָקִים` override `Leb Qamay`; `4Q175` (*Testimonia*), `SP EXO 20:21b`, `Acts 3:22–23; 7:37`, `Mark 9:7`, and `John 1:21, 25; 6:14; 7:40` documented cleanly.
- **`DEU 19` (Asylum Cities & Witnesses):**
  - `0× מִקְלָט` (`H4733`) verified in source JSON; `19:3` Swete LXX `καταφυγή` verified.
  - `רֹצֵחַ` (`H7523`) = `manslayer` (`19:3, 4, 6`); `גֹּאֵל הַדָּם` (`H1350`) = `avenger of blood` (`19:6, 12`), matching `glossary_pentateuch.json`.
  - `19:11` `הָאֵל` (`H411`) verified: `8×` in Torah (`GEN 19:8, 25; 26:3, 4; LEV 18:27; DEU 4:42; 7:22; 19:11`) + `1×` `1CH 20:8`.
  - `19:15` 2/3 witnesses rule and `19:17` LXX `γνώσονται` verified.
  - `19:21` *lex talionis* (`בְּ` vs. `תַּחַת`, `Matt 5:38`) verified; `LEV 24:20` cross-reference tightened (see §6).
- **`DEU 20` (Holy War & Fruit Trees):**
  - `20:6` bis `H2490c`: `put it to common-use [enjoyed its fruit]` (`OAV`) / `enjoyed its fruit` (`OLV`) / `enjoyed its harvest` (`ODV`).
  - `20:16–18` 6-nation `חֵרֶם` list verified in both MT (`H2850, H567, H3669, H6522, H2340, H2983`) and Swete LXX.
  - `20:19#18` `מִמֶּנּוּ` (mis-tagged `HR/Sp1cp` in OSHB): correctly rendered **3ms** (`for from it you [sg.] may eat` in `OAV`; `You may eat from them` in `OLV`; `You can eat their fruit` in `ODV`), mis-tag documented, and both rhetorical-question (primary, matching `HTi` & LXX `μὴ ἄνθρωπος`) and causal nominal-clause readings explained.
- **`DEU 21` (Bloodguilt, Captive Wife, Firstborn, Rebellious Son & Hanged Corpse):**
  - `21:4` `נַחַל אֵיתָן`: `ever-flowing wadi` (`OAV`/`OLV`) / `valley with a flowing stream` (`ODV`) + LXX `φάραγγα τραχεῖαν`.
  - `21:7` K/Q verified (§3).
  - `21:8` `וְנִכַּפֵּר` (`HC/VDq3ms` Nithpael passive) verified and documented.
  - `21:14` `תִתְעַמֵּר` (`H6014b` = `treat harshly / enslave`, override `bind sheaves`) and `עִנִּיתָהּ` (`H6031b` = `humiliated / dishonored`, override `be occupied`) verified.
  - `21:22–23` *hanged on a tree*: post-mortem MT order vs. `11Q19` (*Temple Scroll*, Col. 64:6–13) live-crucifixion application, objective vs. subjective genitive on `קִלְלַת אֱלֹהִים`, Swete LXX `κεκαταραμένος ὑπὸ θεοῦ πᾶς κρεμάμενος ἐπὶ ξύλου`, and `Gal 3:13` (`ἐπικατάρατος πᾶς ὁ κρεμάμενος ἐπὶ ξύλου`) all accurately documented (see §6).

---

## 5. Strict Anti-Lacuna Qumran Scroll Audit (`brief_12_26.md` §7.1)

- **Extant Biblical Scrolls Audited (all strictly inside verified DJD bounds):**
  - `4QDeutᶜ` (`4Q30`): `16:2–3, 6–11, 21–22`; `17:1–5, 7, 15–20`; `18:1` — **PASS**
  - `1QDeutᵃ` (`1Q4`): `16:4, 6–7` — **PASS**
  - `2QDeutᵇ` (`2Q11`): `17:12–15` — **PASS**
  - `4QDeutᶠ` (`4Q33`): `17:17–18`; `18:6–10, 18–22`; `19:17–21`; `20:1–6`; `21:4–12` — **PASS**
  - `4QpaleoDeutʳ` (`4Q45`): `19:2–3` — **PASS**
  - `4QDeutᵏ²` (`4Q38a`): `19:8–16`; `20:6–19`; `21:16` — **PASS**
  - `4QDeutⁱ` (`4Q36`): `20:9–13`; `21:23` — **PASS**
  - `1QDeutᵇ` (`1Q5`): `21:8–10` — **PASS**
- **Non-Biblical / Rewritten-Torah Citations:**
  - `4Q175` (*Testimonia*, DJD V, lines 5–8) at `18:1, 15, 18, 19` — explicitly labeled **non-biblical** across all mentions after Pass 2A edits!
  - `11Q19` (*Temple Scroll*, Col. 64:6–13) at `21:1, 22, 23` — explicitly labeled **rewritten-Torah** across all mentions after Pass 2A edits!
- **Forbidden / Lacunose Scrolls (`4Q28, 4Q29, 4Q31, 4Q32, 4Q34, 4Q35, 4Q37, 4Q41, 4Q43, 4Q44, 4Q46, 4Q122, 4QPhyl, Nash, MasDeut/Mas1c, 2Q10, 2Q12, 5Q1, P.Ryl. 458`):** **`0` citations** anywhere in `DEU 16–21`!

---

## 6. Itemized Surgical Edits Applied (`5` Edits in `3` Files)

| # | File | Ref | Field | Change Summary | Source / Audit Rationale |
| :---: | :--- | :---: | :---: | :--- | :--- |
| 1 | `ch_18.json` | `18:15` | `exegetical_note` | `Qumran anthology 4Q175` → `non-biblical Qumran anthology 4Q175` | Harmonize explicit non-biblical category label with `18:1` |
| 2 | `ch_18.json` | `18:19` | `exegetical_note` | `quoted in 4Q175` → `quoted in non-biblical anthology 4Q175` | Ensure explicit non-biblical label on every `4Q175` reference |
| 3 | `ch_19.json` | `19:21` | `exegetical_note` | `harmonized verbatim with Exod 21:23–24 and Lev 24:20)` → `harmonized verbatim with Exod 21:23–24; parallel eye-for-eye and tooth-for-tooth formula in Lev 24:20).` | Source check: `LEV 24:20` lists *fracture/eye/tooth*, not all 5 terms of `DEU 19:21`/`EXO 21:23–24` |
| 4 | `ch_21.json` | `21:23` | `exegetical_note` | `and 11Q19 Col. 64:12` → `and rewritten-Torah citation 11Q19, Temple Scroll Col. 64:12,` | Ensure explicit non-biblical category label on first mention inside `21:23` |
| 5 | `ch_21.json` | `21:23` | `exegetical_note` | `(ἐπικατάρατος πᾶς ὁ κρεμάμενος ἐπὶ ξύλου, purposefully omitting ὑπὸ θεοῦ)` → `(ἐπικατάρατος πᾶς ὁ κρεμάμενος ἐπὶ ξύλου, replacing κεκαταραμένος with ἐπικατάρατος as in Deut 27:26 LXX, adding article ὁ, and purposefully omitting ὑπὸ θεοῦ)` | Verified directly against `data/nt/GAL/ch_03.json` `3:13` and `lxx_text` of `DEU 21:23` |

---

## 7. Post-Edit Verification Confirmation

- `export_bible.audit_ot_chapter('DEU', ch, src, tr)` for `ch = 16..21`: **`0 errors, 0 warnings`** on every chapter.
- `auditor_model`: `""` on all 6 chapters (`ch_16.json`–`ch_21.json`).
- Protected files (`data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..15.json`, `glossary_pentateuch.json`): **untouched**.
