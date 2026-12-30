# Wave L2 Pass 3 — Two-Stage Blind Back-Translation Audit: Leviticus 22–27

- **Corpus & Scope:** `LEV 22–27` (6 chapters, **235 verses**, **3,059 WLC/OSHB tokens**) — **FINAL pass completing ALL 27/27 chapters (`859` verses, `11,950` tokens) of Leviticus!**
- **Base Text & Witnesses:** Masoretic Text (MT — Westminster Leningrad Codex via `openscriptures/morphhb`), Swete Septuagint (`LXX`, 235/235 exact 1:1 alignments), Samaritan Pentateuch (`SP`), verified DJD Qumran scrolls (`11Q1`, `4Q23`, `4Q24`, `4Q26a`, `1Q3`, `11Q2`, `4Q119`), `data/ot/glossary_pentateuch.json` (146 locked entries, unmodified), `data/ot/LEV/brief_16_27.md`
- **Prior Passes Preserved:** `OT_LEV_22_27_fidelity_audit.md` (Pass 2A: 2 `exegetical_note` edits) and `OT_LEV_22_27_literary_audit.md` (Pass 2B: 46 edits)
- **Pass 3 Files Modified:** `translations/ot/LEV/ch_22.json`, `ch_25.json`, `ch_27.json` (**9 surgical edits total**: `3` `OLV`, `6` `ODV`, `0` `OAV`, `0` `exegetical_note`); `auditor_model` stamped on **all 6 files** (`ch_22.json`–`ch_27.json`)
- **`auditor_model` Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Verification Gate (`verify_pentateuch.py LEV`):** **`PERFECT (0 errors, 0 warnings)`** across **27/27 chapters, 859/859 verses, 27/27 stamped**

---

## 1. Methodology & Blind Isolation Log

1. **Stage 1 (Strict Blind Pass):** Extracted **ONLY** `literary` (`OLV`) and `dynamic` (`ODV`) English texts for all 235 verses of `LEV 22–27` (`stage1_olv_odv.txt`, 711 lines). Zero `data/ot/LEV/` Hebrew, `analytical` (`OAV`), `exegetical_note`, `glossary_pentateuch.json`, `brief_16_27.md`, or prior audit reports were accessed before Stage 1 blind back-translation notes were written and locked (`stage1_blind_backtrans.md`).
2. **Stage 2 (Adversarial Comparison):** Read `data/ot/LEV/ch_22.json`–`ch_27.json`, `glossary_pentateuch.json`, `brief_16_27.md`, `OT_LEV_22_27_fidelity_audit.md`, and `OT_LEV_22_27_literary_audit.md`. Compared every Stage 1 blind reconstruction against WLC Hebrew morphology, `OAV`, Swete LXX, SP, verified DSS bounds, and Pentateuch glossary locks. Applied **only genuine, source-verified surgical edits** (avoiding false positives confirmed as locked or intentional by `glossary_pentateuch.json` and `brief_16_27.md`).

---

## 2. Stage 1 Blind Back-Translation Summary & Flags Raised (Pre-Source)

| Chapter | Verses | Key Structures & Legal Categories Reconstructed Blind | Stage 1 Flags Raised for Stage 2 Check |
| :--- | :---: | :--- | :--- |
| **`LEV 22`** | 33 | Priestly impurity disqualifications (`22:4–7`), household food boundaries (`10–16`), unblemished sacrificial animals (`17–25`), 7-day newborn & dam/young rules (`26–30`), sanctification refrain (`31–33`). | `22:2` ODV softens Niphal separation; `22:4` ODV `"infectious"` skin disease; `22:10` ODV `"guest"` vs. legal resident & `"family"` vs. household; `22:11` ODV `"servant"` vs. purchased person; `22:16` pronoun ambiguity; `22:21` OLV drops `"special"` vow; `22:25` foreigner animal `"accept ... to present"` vs. `"present"`; `22:28` sheep/goat scope. |
| **`LEV 23`** | 44 | Master festival calendar with clean **two-tier work ban**: Tier 1 total cessation (`3, 28, 30, 31`) vs. Tier 2 laborious/ordinary work (`7, 8, 21, 25, 35, 36`); Passover (1/14 twilight), Unleavened Bread (1/15–21), Firstfruits sheaf, Weeks (+50 days, 2 leavened loaves), gleaning (`22`), Trumpet Blast (7/1), Day of Atonement (7/10, eve of 9th–eve of 10th), Booths (7/15–21 + 8th-day `עֲצֶרֶת`). | `23:18` sg/pl grain offering; `23:20` awkward resumptive `"wave them ... along with the two lambs"`; `23:24` `tĕrûʿâ` rendering. |
| **`LEV 24`** | 23 | Pure beaten olive oil lamp (`1–4`), 12 loaves of showbread (`5–9`), blasphemy narrative & *lex talionis* (`10–23`). | `24:7` `"on"` vs. `"beside"` each row; `24:8` sg active vs. passive; `24:9` sg `"to him"` vs. pl `"for them"`; `24:18` `"someone else’s"`; `24:19` `"permanent injury"`. |
| **`LEV 25`** | 55 | Sabbatical year (`1–7`), 7×7=49 → 50th-year Jubilee (`8–17`, `ram’s horn` / `liberty` / `Jubilee`), 6th-year 3× harvest (`18–22`), Yahweh’s land ownership (`23`), 4-tier redemption code (land `24–28`, walled city vs. village `29–31`, Levites `32–34`, poor brother `35–38`, Israelite/foreign slavery `39–46`, resident-alien master `47–55`). | **`25:12` ODV adds `"only"`** (conflicts with `25:20–22`!); `25:30` K/Q; `25:33` syntactic crux; `25:35` comparative `"as you would"`; **`25:45` ODV drops `"children of"`**; **`25:50–52` redemption math** (`"price of his release"` vs. original sale price!). |
| **`LEV 26`** | 46 | Anti-idolatry hinge (`1–2`), agricultural/peace/indwelling blessings (`3–13`), 5 escalating curse cycles with 4× sevenfold refrains (`14–39`), confession, reverse patriarchal triad (`Jacob → Isaac → Abraham`) & covenant mercy (`40–45`), Sinai colophon (`46`). | `26:34–35, 41, 43` `רָצָה` II double valence; `26:39` 2nd/3rd person shift; `26:43` ODV `"First"`. |
| **`LEV 27`** | 34 | Human vow tariff schedule (`2–8`: 50/30, 20/10, 5/3, 15/10 + poverty relief), clean/unclean animal vows (`9–13`), houses (`14–15`), ancestral & bought fields (`16–24`), 20-gerah shekel (`25`), firstborn exception (`26–27`), `חֵרֶם` (`28–29`), produce & herd tithes (`30–33`), Sinai colophon (`34`). | **`27:20` OLV `"does not wish to redeem"`** & subject of `"has sold"`; `27:29` ODV `"judicial sentence"`. |

---

## 3. Stage 2 Adversarial Comparison & Surgical Edits Applied (`9` Total)

### Edit Count Summary by Chapter & Field

| Chapter | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | `auditor_model` Stamped |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_22.json`** | 0 | 1 | 3 | 0 | **4** | Yes |
| **`ch_23.json`** | 0 | 0 | 0 | 0 | **0** | Yes |
| **`ch_24.json`** | 0 | 0 | 0 | 0 | **0** | Yes |
| **`ch_25.json`** | 0 | 1 | 3 | 0 | **4** | Yes |
| **`ch_26.json`** | 0 | 0 | 0 | 0 | **0** | Yes |
| **`ch_27.json`** | 0 | 1 | 0 | 0 | **1** | Yes |
| **TOTAL** | **0** | **3** | **6** | **0** | **9** | **6 / 6** |

### Complete Itemized Surgical Edits

| # | File | Ref | Tier | Before | After | Source-Verified Rationale |
| :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `ch_22.json` | `LEV 22:2` | `ODV` | `to treat with sacred reverence the holy offerings that the Israelites dedicate to me` | `to keep themselves reverently separate from the sacred offerings that the Israelites dedicate to me` | Restores Niphal **`וְיִנָּזְרוּ`** (`נָזַר` `H5144`, *separate themselves / abstain reverently*) which Pass 1–2 flattened into generic `"treat with sacred reverence"`, and harmonizes `"sacred offerings"` with `22:3, 4, 6, 7, 10, 15, 16` ODV. |
| 2 | `ch_22.json` | `LEV 22:10` | `ODV` | `No one outside a priest’s family may eat any sacred offering—neither a guest staying with a priest nor a hired worker may eat it.` | `No one outside a priest’s household may eat any sacred offering—neither a temporary resident living with a priest nor a hired worker may eat it.` | Fixes two legal drifts: (a) **`household`** vs. `"family"` (v. 11 *includes* purchased/house-born dependents; v. 12 *excludes* a blood daughter married out); (b) **`תּוֹשָׁב`** (`H8453`, locked **`temporary resident`**, matching all 6 occurrences in `LEV 25`) vs. casual `"guest"`. |
| 3 | `ch_22.json` | `LEV 22:11` | `ODV` | `if a priest purchases a servant with his own money, that servant may eat it` | `if a priest purchases a slave with his own money, that slave may eat it` | Eliminates euphemistic softening of **`נֶפֶשׁ קִנְיַן כַּסְפּוֹ`** (*a person, purchase of his silver*) in line with `glossary_pentateuch.json` (`H5650`: *render ‘slave’ for ... chattel/debt slavery laws*) and `25:44–46` ODV. |
| 4 | `ch_22.json` | `LEV 22:21` | `OLV` | `to fulfill a vow or as a freewill offering` | `to fulfill a special vow or as a freewill offering` | Restores **`פָּלָא`** (`H6381`, **`לְפַלֵּא־נֶדֶר`** *make distinct/special a vow*), matching `OAV`, `ODV`, and `OLV 27:2` (`makes a special vow`). |
| 5 | `ch_25.json` | `LEV 25:12` | `ODV` | `you may eat only what the fields produce on their own.` | `you may eat directly from the fields whatever they produce on their own.` | **Major legal/logical fix:** removes unsupported **`"only"`**, which **contradicted `25:20–22`** (eating stored sixth-year grain during the fallow year!), and restores **`מִן־הַשָּׂדֶה`** (*directly from the fields*). |
| 6 | `ch_25.json` | `LEV 25:45` | `ODV` | `You may also buy some of the temporary residents living among you` | `You may also buy from among the children of the temporary residents living among you` | Restores dropped **`מִבְּנֵי`** (*from among the children of* the temporary residents), aligning with `OAV`, `OLV`, and Swete LXX `ἀπὸ τῶν υἱῶν τῶν παροίκων`. |
| 7 | `ch_25.json` | `LEV 25:50` | `OLV` | `and the price of his release shall be according to the number of years;` | `and the price of his sale shall be according to the number of years;` | **Redemption-math precision fix:** separates **`כֶּסֶף מִמְכָּרוֹ`** (*price of his sale*, v. 50) from **`גְּאֻלָּתוֹ`** (*his redemption price*, vv. 51–52), matching `OAV` and removing conflation. |
| 8 | `ch_25.json` | `LEV 25:50` | `ODV` | `The price for his release will be based on the number of years,` | `His sale price will be based on the number of years,` | Same redemption-math fix as #7 in `ODV`, making vv. 50–52 proration algebra unambiguous. |
| 9 | `ch_27.json` | `LEV 27:20` | `OLV` | `But if he does not wish to redeem the field,` | `But if he does not redeem the field,` | **Legal accuracy fix:** Hebrew **`וְאִם־לֹא יִגְאַל`** contains no volitional verb (*wish to*) — unlike the inf. abs. phrasing of `27:13, 15, 19, 31`. Forfeiture applies to *any* failure to redeem (inability as well as unwillingness), matching `OAV` and `ODV`. |

---

## 4. Stage 1 Flags Audited & Confirmed Faithful (No Edit Required)

- **`22:4` ODV (`infectious skin disease`):** Confirmed **locked** in `glossary_pentateuch.json` (`צָרַעַת` `H6883`: ODV = `infectious skin disease`, consistent across `LEV 13, 14, 22`).
- **`22:16` OLV (`cause them to bear iniquity`):** Faithfully retains MT’s genuine pronoun ambiguity; Swete LXX reflexive `ἐφ᾽ ἑαυτούς` accurately noted.
- **`22:25` (foreigner animals):** `מִיַּד בֶּן־נֵכָר לֹא תַקְרִיבוּ` accurately rendered in `OLV` (`from the hand of a foreigner`) and `ODV` (`accept ... from a foreigner to present`); `מָשְׁחָת` (`H4893`, Torah hapax) note intact.
- **`23` (two-tier work prohibitions & festival dates):** All 4 Tier 1 bans (`23:3, 28, 30, 31`: `no work at all`) and all 6 Tier 2 bans (`23:7, 8, 21, 25, 35, 36`: `no laborious work` / `no ordinary work`), dates, `23:11/15` LXX split, `23:18` quota vs. `NUM 28:27`, and `23:41a` LXX homoioteleuton minus verified exact. `23:20` preserves MT resumptive `עַל־שְׁנֵי כְּבָשִׂים` cleanly with explanatory note.
- **`24:7–9` & `24:10–23`:** Showbread prepositions/number shifts accurately handled; `נָקַב` (`blasphemed`/`blasphemes`) + `the Name` + Swete LXX `ὀνομάζων` note intact; *lex talionis* chiasm (`24:17–21`) and `24:22` equal justice exact.
- **`25:9–10` & `25:30` K/Q:** `ram’s horn` (`שׁוֹפָר`), `liberty`/`freedom` (`דְּרוֹר`), `Jubilee` (`יוֹבֵל`, `14×` ch. 25 / `6×` ch. 27), and **`25:30` K/Q `לא`/`לוֹ`** (confirmed by `11Q1`, SP, Swete LXX) all verified spotless.
- **`25:33` (`וַאֲשֶׁר יִגְאַל מִן־הַלְוִיִּם`):** Faithfully retains positive MT/SP/LXX/`11Q1`/`11Q2` text without importing Vulgate’s conjectural negation; crux explained in apparatus.
- **`26:3–45`:** `26:11` (`מִשְׁכָּנִי` / `dwelling place` vs. `4Q119`/LXX `διαθήκην`), `26:19` (`sky like iron, earth like bronze` vs. `DEU 28:23`), all 7× `קֶרִי`, `רָצָה` II (`26:34, 41, 43`, noting `2 Chr 36:21`), `26:39` 2mp `your enemies` + `אִתָּם`, and `26:42` reverse triad (`Jacob → Isaac → Abraham → land`) verified spotless.
- **`27:1–34`:** Complete valuation schedule (`50/30, 20/10, 5/3, 15/10`), `27:16` homer = 50 shekels, `27:25` 20 gerahs = 1 shekel, `27:28–29` `חֵרֶם` active-sanctuary vs. passive-judicial distinction (excluding human sacrifice), and `27:34` Sinai colophon all verified spotless.

---

## 5. Final Verification — ALL 27/27 Chapters of Leviticus

```text
=== LEV VERIFICATION ===
Chapters: 27 | Verses: 859 | auditor_model: 27/27
Divine Name tokens: H3068=311, H3069=0, H3050=0 | OAV YHWH=311, OLV Yahweh=311, ODV Yahweh=311
Poetry: 0/0 | Sheol: 0/0 | K/Q noted: 5/5 (5 pairs)
Status: PERFECT (0 errors, 0 warnings)
```
