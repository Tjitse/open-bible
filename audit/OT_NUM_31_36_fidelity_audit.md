# Pass 2A — Fidelity, Source-Text & Glossary Audit Report: Numbers 31–36 (`NUM 31–36`)

> **Batch:** **FINAL audit batch of Numbers** — `ch_31.json`–`ch_36.json` (`6` chapters, **`228` verses**, **`2,693` WLC tokens**)
> **Governance:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_25_36.md`
> **Pass Status:** **PASS — `0` errors, `0` warnings** (`export_bible.audit_ot_chapter('NUM', ch, src_ch, tr_ch)` for `ch = 31..36`)
> **Edits Applied:** **`12` surgical replacements** across `ch_31.json` (`4`), `ch_32.json` (`4`), and `ch_33.json` (`4` edits covering `10` lines); `ch_34.json`–`ch_36.json` required `0` edits.
> **`auditor_model` Stamp:** Preserved as **`""`** across all 6 chapters (reserved for Pass 3).
> **Scope Safety:** Only `translations/ot/NUM/ch_31.json`–`ch_33.json` and this report were written. `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`, and `glossary_pentateuch.json` were untouched.

---

## 1. Per-Chapter Automated & Charter Gate Summary

| Chapter | Verses | WLC Tokens | `H3068` (`OAV`/`OLV`/`ODV`) | `H113` (`my lord`) | `H430` (`gods`) | Poetry / `\n` | K/Q Pairs | Double Curly `“/”` | Word Ratio (min–max) | `audit_ot_chapter` | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 31`** | 54 | 677 | `23` (`23/23/23`) | 0 | 0 | `0 / 0` | 0 | `18 / 18` | `1.00–3.29` | `0 err, 0 warn` | `""` |
| **`NUM 32`** | 42 | 555 | `18` (`18/18/18`) | **2** (`vv. 25, 27`) | 0 | `0 / 0` | **1** (`32:7`) | `24 / 24` | `0.89–2.89` | `0 err, 0 warn` | `""` |
| **`NUM 33`** | 56 | 464 | `5` (`5/5/5`) | 0 | **1** (`33:4#10`) | `0 / 0` | 0 | `3 / 3` | `1.07–2.83` | `0 err, 0 warn` | `""` |
| **`NUM 34`** | 29 | 303 | `4` (`4/4/4`) | 0 | 0 | `0 / 0` | **1** (`34:4`) | `9 / 9` | `1.00–2.75` | `0 err, 0 warn` | `""` |
| **`NUM 35`** | 34 | 482 | `3` (`3/3/3`) | 0 | 0 | `0 / 0` | 0 | `6 / 6` | `1.00–3.10` | `0 err, 0 warn` | `""` |
| **`NUM 36`** | 13 | 212 | `6` (`6/6/6`) | **2** (`v. 2` bis) | 0 | `0 / 0` | 0 | `6 / 6` | `1.11–2.81` | `0 err, 0 warn` | `""` |
| **TOTAL** | **228** | **2,693** | **`59` (`59/59/59`)** | **4** | **1** | **`0 / 0`** | **2** | **`66 / 66`** | **`0.89–3.29`** | **`0 err, 0 warn`** | **`""`** |

- **Additional Charter Checks (all `0` violations across 228 verses):**
  - Zero all-caps **`LORD`** in `OAV`, `OLV`, or `ODV` (all 4 `H113` human-address occurrences strictly lowercase **`my lord`**).
  - Zero **`H3069`**, **`H3050`**, **`H136`**, **`H410`**.
  - Zero single square brackets `[...]` in `OLV` or `ODV`.
  - Zero straight ASCII quotes (`'`/`"`) in any tier or `exegetical_note`.
  - Zero stray markdown (`*`/`_`) in any tier or `exegetical_note`.
  - Zero `\bshall\b` or English contractions in `ODV`.
  - Zero doubled adjacent words across all three tiers.
  - Non-empty `exegetical_note` on all `228/228` verses.
  - Nested single curly quotes verified balanced across all three multi-verse embedded quotations: `32:11–12` (`‘Surely … YHWH/Yahweh.’`), `35:10–34` (`‘When … Israel.’”`), and `36:6–9` (`‘To/Let/They … inheritance.’”`).

---

## 2. Itemized Surgical Edits Applied (`12` Replacements)

| # | Ref | File & Field | Category | Before | After | Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **`31:19`** | `ch_31.json` `dynamic` | Grammar / Person Concord | `Anyone who has killed someone or touched a dead body must purify both yourselves and your captives on the third day and on the seventh day.` | `Every one of you who has killed someone or touched a dead body must undergo purification—both you and your captives—on the third day and on the seventh day.` | Fixes 3sg→2pl concord clash (`Anyone … yourselves`) while faithfully reflecting MT `כֹּל … תִּתְחַטְּאוּ` (privative Hithpael). |
| 2 | **`31:32`** | `ch_31.json` `literary` | Lexical Consistency (`צֹאן`) | `…six hundred seventy-five thousand sheep,` | `…six hundred seventy-five thousand from the flocks,` | Harmonizes `צֹאן` (`sheep and goats`) consistently as `flocks` across `31:28, 32, 36, 37, 43` in `OLV` (matching `OAV`). |
| 3 | **`31:36`** | `ch_31.json` `literary` | Lexical Consistency (`צֹאן`) | `…three hundred thirty-seven thousand five hundred sheep,` | `…three hundred thirty-seven thousand five hundred from the flocks,` | Same chapter-wide `צֹאן` lock matching `31:28, 32, 37, 43`. |
| 4 | **`31:37`** | `ch_31.json` `literary` | Lexical Consistency (`צֹאן`) | `and Yahweh’s tribute of the sheep was six hundred seventy-five.` | `and Yahweh’s tribute of the flocks was six hundred seventy-five.` | Same chapter-wide `צֹאן` lock matching `31:28, 32, 36, 43`. |
| 5 | **`32:2`** | `ch_32.json` `exegetical_note` | **Factual / Arithmetic Error** | `perhaps reflecting Gad’s larger military muster (40,500 vs. Reuben’s 43,730 in ch. 26, yet Gad’s active prominence in Transjordanian fortification, vv. 34–36);` | `perhaps reflecting—despite Gad’s slightly smaller military muster (40,500 vs. Reuben’s 43,730 in ch. 26)—Gad’s active prominence in Transjordanian fortification (vv. 34–36);` | `40,500` is **smaller** (not larger!) than `43,730`. Caught in adversarial reading of note prose. |
| 6 | **`32:17`** | `ch_32.json` `dynamic` | Lexical Fidelity (`טַפֵּנוּ`) | `Meanwhile, our women and children will stay in the fortified towns, safe from the local inhabitants of the region.` | `Meanwhile, our children and dependents will stay in the fortified towns, safe from the local inhabitants of the region.` | MT specifies `טַפֵּנוּ` (*little ones/dependents*), not `נָשֵׁינוּ` (*our wives/women*, first introduced at `32:26`). |
| 7 | **`32:32`** | `ch_32.json` `literary` | Directional Clarity / Clean-Room | `…and the possession of our inheritance shall remain with us beyond the Jordan.”` | `…and the possession of our inheritance shall remain with us on this side of the Jordan.”` | Disambiguates `מֵעֵבֶר לַיַּרְדֵּן` from Israel’s Transjordan vantage (matching `32:19` `OLV` & `32:32` `ODV`) and avoids ambiguous/ESV-echoic `beyond the Jordan`. |
| 8 | **`32:33`** | `ch_32.json` `literary` | Lexical Fidelity (`סָבִיב`) | `…the land and its cities with their territories, the cities of the land throughout.` | `…the land and its cities with their territories, the cities of the land all around.` | Replaces slightly awkward/echoic `throughout` with direct rendering of `סָבִיב`. |
| 9 | **`33:48`** | `ch_33.json` `analytical`/`literary`/`dynamic` | Cross-Chapter Consistency | `Plains of Moab` (3 tiers) | `plains of Moab` (3 tiers) | Harmonizes capitalization with `NUM 22:1; 26:3, 63; 31:12; 35:1; 36:13`. |
| 10 | **`33:49`** | `ch_33.json` `analytical`/`literary`/`dynamic` | Cross-Chapter Consistency | `Plains of Moab` (3 tiers) | `plains of Moab` (3 tiers) | Harmonizes capitalization with all other Numbers occurrences. |
| 11 | **`33:50`** | `ch_33.json` `analytical`/`literary`/`dynamic` | Cross-Chapter Consistency | `Plains of Moab` (3 tiers) | `plains of Moab` (3 tiers) | Harmonizes capitalization with all other Numbers occurrences. |
| 12 | **`33:55`** | `ch_33.json` `exegetical_note` | Apparatus Count Accuracy | `THREE OSHB OVERRIDES & OT HAPAX:` | `FOUR OSHB OVERRIDES & OT HAPAX:` | Note lists four numbered overrides `(1)–(4)`: `H7899`, `H5869`, `H6887b`, and `H5921`. |

---

## 3. Source-Text, Ketiv/Qere, Crux & Glossary Verification

### 3.1 Masoretic *Ketiv/Qere* (`2` Pairs — Both Verified Against WLC & Documented)
- **`32:7#2`**: *Ketiv* **`תנואון`** / *Qere* **`תְנִיאוּן`** (`נוּא` `H5106`, Hiphil yiqtol 2mp + paragogic *nun*). Primary tiers follow *Qere* (*discourage*); `exegetical_note` documents both WLC forms, SP `תניאון`, Swete LXX `διαστρέφετε τὰς διανοίας`, and extant `4Q27`. **PASS.**
- **`34:4#9`**: **CRITICAL WLC polarity verified!** *Ketiv* **`והיה`** (3ms) / *Qere* **`וְהָיוּ`** (3cp agreeing with fem. pl. `תּוֹצְאֹתָיו` and harmonizing with `vv. 5, 8, 9, 12`). Primary tiers follow *Qere*; `exegetical_note` documents exact polarity, SP `והיו`, Swete LXX collective singular `καὶ ἔσται ἡ διέξοδος αὐτοῦ`, and extant `4Q27`. **PASS.**

### 3.2 Key Cruces, OSHB Overrides & Arithmetic Checks (`NUM 31–36`)
- **`NUM 31`:**
  - `0× חֵרֶם` (`H2764`) / `0× חָרַם` (`H2763`) confirmed in source JSON.
  - `מֶכֶס` (`H4371`, `6/6` OT) locked as `tribute` across `vv. 28, 37, 38, 39, 40, 41`.
  - `מָסַר` (`H4560`, `2/2` OT) rendered `supplied [selected]` (`31:5`) and `induce-treachery / act treacherously` (`31:16`).
  - Privative Hithpael `חָטָא` (`H2398`) rendered **`purify / be purified`** (`0× sin`) at **`31:19, 20, 23`**; **`מֵי נִדָּה`** locked as `water of cleansing` (`31:23`).
  - Exact plunder math verified: **`675,000 / 72,000 / 61,000 / 32,000`**, exact halves **`337,500 / 36,000 / 30,500 / 16,000`**, `1/500` priestly tribute **`675 / 72 / 61 / 32`**, `1/50` Levitical share (`6,750 / 720 / 610 / 320` noted in `31:47`), and Swete LXX `31:36` numeral slip **`335,500`** (`πεντακισχίλιοι` vs. `43` `ἑπτακισχίλια`) verified directly in `data/ot/NUM/ch_31.json`.
  - **`31:49#14`** `מִמֶּנּוּ` (`HR/Sp1cp`) verified as genuine 1cp **`of us`**.
  - **`31:28`** Swete LXX note verified directly (`5` items, omits donkeys); **`31:52#18`** `וּמֵאֵת` (`H853` mis-tag) verified directly in source JSON.
- **`NUM 32`:**
  - `32:4#10` Pentateuchal *Qere Perpetuum* **`הִוא`** (`HPp3fs`) verified.
  - `32:14` `תַּרְבּוּת` (`H8635` hapax) = `brood`; `32:17` `חֻשִׁים` (`H2363a`) = `hastening / ready to go ahead / march swiftly at the front`; `32:22, 29` `כָּבַשׁ` (`H3533`) = **`subdued`**; `32:23` Qal `חָטָא` (`H2398`) = **`sinned`**.
  - `32:30` Swete LXX ~20-word plus verified verbatim (`…καὶ συνκατακληρονομηθήσονται ἐν ὑμῖν ἐν τῇ γῇ Χανάαν`).
  - `32:35` **`Jogbehah`** (LXX `καὶ ὕψωσαν αὐτάς` verified); `32:38` **`מוּסַבֹּת שֵׁם`** (LXX `περικεκυκλωμένας` verified); `32:42` WLC **`לָה`** without mappiq verified directly in source JSON.
- **`NUM 33`:**
  - All **42 stations (`vv. 5–49`)** verified **zero spelling drift** across every departure/arrival pair (`Pi-hahiroth` `33:7` vs. MT `Hahiroth` `33:8` noted with SP/versional witness; `Iye-abarim` `33:44` → MT shortened `Iim` `33:45` noted; `Kadesh` `33:36–37` exact).
  - `33:4#10` `H430` = lowercase **`gods`**; `33:9#8` `H5869` = **`springs of water`**; `33:13` LXX **`Αἰλείμ`** (`Elim`) slip verified; `33:36#7` **`הִוא`** (`HPp3fs`) + Swete LXX extra **Wilderness of Paran** station verified; `33:52` **`cast metal images`** (`צֶלֶם` `H6754` sole NUM× + `מַסֵּכָה` `H4541a`); `33:53` LXX `καὶ ἀπολεῖτε πάντας τοὺς κατοικοῦντας τὴν γῆν` verified; `33:55` **`שֵׂךְ`** (`H7899` hapax = `barbs`) / **`צָנִין`** (`H6796` = `thorns`).
- **`NUM 34`:**
  - `34:5` `Brook/Wadi of Egypt` (not Nile); `34:7–8` northern Mt. Hor clearly distinguished from Aaron’s Edomite Mt. Hor; `34:10` `H184` verified; `34:11` **`Ain`** (`H5871`) + **`וּמָחָה`** (`H4229b` = `strike / reach`), LXX `Βηλά` / `ἐπὶ πηγάς` verified; `34:14` defective `הָראוּבֵנִי` verified.
  - All **12 commissioners (`34:17–28`)** verified exact spelling: *Eleazar, Joshua son of Nun, Caleb son of Jephunneh, Shemuel son of Ammihud, Elidad son of Chislon, Bukki son of Jogli, Hanniel son of Ephod, Kemuel son of Shiphtan, Elizaphan son of Parnach, Paltiel son of Azzan, Ahihud son of Shelomi, Pedahel son of Ammihud* (with LXX `Σαλαμιήλ`, `Ἀχιώρ`, `Βενιαμειούδ` verified).
- **`NUM 35`:**
  - `35:4` **`1,000` cubits** vs. `35:5` **`2,000` cubits** faithful to MT (Swete LXX `δισχιλίους πήχεις` in `35:4` verified); **`מִגְרָשׁ`** locked to **`pastureland`**; `רֹצֵחַ` (`H7523`) distinguished cleanly (`manslayer` accidental/unadjudicated vs. `murderer` intentional); **`גֹּאֵל הַדָּם`** locked to **`avenger of blood`** (`7/7`).
  - `35:30` two-witness rule & `עָנָה` (`H6030a`) = **`testify`**; `35:31–32` **`כֹּפֶר`** (`H3724a`) = **`ransom`** (MT `הַכֹּהֵן` vs. LXX `ὁ ἱερεὺς ὁ μέγας` at `35:32` verified); `35:33–34` **`חָנֵף`** (`H2610`) = **`pollute`** & indwelling presence climax (`I, Yahweh, dwell in the midst of the people of Israel`).
- **`NUM 36`:**
  - `36:1` LXX Eleazar plus verified; `36:2` double **`H113`** = lowercase **`my lord`**; `36:4` sole **`יוֹבֵל`** (`H3104`) in Numbers = **`Jubilee`**.
  - **`36:11`** exact MT daughter order verified: **`Mahlah, Tirzah, Hoglah, Milcah, Noah`** (LXX `Θερσὰ … Ἑγλὰ … Μελχὰ … Νουὰ … Μααλά` verified).
  - **`36:13`** closing colophon mirrors `LEV 27:34` (LXX triad `καὶ τὰ δικαιώματα` verified).

---

## 4. Strict Anti-Lacuna Qumran / Judaean Desert Audit (`brief_25_36.md` §6.1)

Every single Qumran/Judaean Desert mention in `ch_31.json`–`ch_36.json` was machine-checked against verified DJD extant bounds:
- **`4QNumᵇ` (`4Q27`, DJD XII):** Cited strictly within extant stretches (`31:2–6, 21–25, 30–36, 38, 43–44, 46–54`; `32:1, 4–5, 7–10, 13–17, 19, 21–30, 35–39, 41`; `33:1–4, 23, 25, 28, 31, 45, 47–48, 50–52`; `34:4–9, 19–21, 23`; `35:3–5, 11–15, 18–25, 27–28, 33–34`; `36:1–2, 4–7`).
- **`4QLev-Numᵃ` (`4Q23`, DJD XII):** Cited strictly within extant stretches (`32:8–15, 23–42`; `33:4–9, 22, 25, 28, 31, 33–34, 52–54`; `35:4–5`).
- **`2QNumᵇ` (`2Q7`, DJD III):** Cited strictly within `33:47–53` (`47, 49, 51–53`).
- **`1QpaleoLev-Num` (`1Q3`, DJD I):** Cited strictly within `36:7–8`.
- **`MurGen-Exod-Num` (`Mur1`, DJD II):** Cited strictly within `34:10` and `36:7–11`.
- **Excluded Scrolls (`4Q121`/`4QLXXNum`, `2Q6`, `2Q8`, `2Q9`, `5/6Hev1a`, `XHev/Se2`, `4Q175`):** **`0` false extant citations** anywhere in `NUM 31–36` (referenced solely inside chapter-opening `v. 1` scope/exclusion statements listing them as completely lacunose).

---

## 5. Final Sign-Off (Pass 2A)

- **Numbers 31–36 Pass 2A Status:** **PASS — ready for Pass 2B / Pass 3 (`auditor_model: ""` preserved).**
- **Note on Full Book of Numbers:** With this batch, all 36 chapters of Numbers (`1,289` verses) have completed Pass 2A fidelity auditing; final `H3068` total in `NUM 31–36` = **`59×`**, matching `brief_25_36.md` exactly (`23 + 18 + 5 + 4 + 3 + 6 = 59`).
