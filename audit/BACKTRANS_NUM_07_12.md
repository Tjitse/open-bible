# Wave N1 Pass 3 — Two-Stage Blind Back-Translation Audit (`NUM 7–12`)

- **Scope:** Numbers 7–12 (`NUM 07–12`, **6 chapters, 225 verses, 2,914 WLC/OSHB tokens**) — **closes out ALL 12/12 Wave N1 chapters!**
- **Files Audited:** `json/ot/NUM/ch_07.json` – `ch_12.json`
- **Protocol:** Strict Two-Stage Blind Back-Translation (`Stage 1` English-only blind read of `verse`, `is_poetry`, `OLV`, `ODV` with zero access to Hebrew WLC/OSHB, `analytical`, or `exegetical_note`; `Stage 2` unblind reconciliation against `data/ot/NUM/ch_07..12.json`, `OAV`, `exegetical_note`, `brief_01_12.md`, `glossary_pentateuch.json`, `CHARTER.md` v2.0, `OT_NUM_07_12_fidelity_audit.md`, and `OT_NUM_07_12_literary_audit.md`).
- **Translator Model (preserved):** `Gemini Neon (XHigh)`
- **Final `auditor_model` (applied to `ch_07.json`–`ch_12.json` after `0 errors, 0 warnings`):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Automated Gate Result (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`ch_07`–`ch_12`)
- **Total Surgical Edits Applied:** **`6` edits** (`0 OAV`, `0 OLV`, **`5 ODV`**, **`1 exegetical_note`**; `ch_07`, `ch_08`, `ch_12` required zero changes)

---

## 1. Edit Count Summary by Chapter & Tier

| Chapter | Verses | WLC Tokens | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | Gate (`E/W`) | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 07`** | 89 | 1,072 | 0 | 0 | 0 | 0 | **0** | `0 / 0` | Set |
| **`NUM 08`** | 26 | 361 | 0 | 0 | 0 | 0 | **0** | `0 / 0` | Set |
| **`NUM 09`** | 23 | 354 | 0 | 0 | **1** | 0 | **1** | `0 / 0` | Set |
| **`NUM 10`** | 36 | 382 | 0 | 0 | **2** | **1** | **3** | `0 / 0` | Set |
| **`NUM 11`** | 35 | 549 | 0 | 0 | **2** | 0 | **2** | `0 / 0` | Set |
| **`NUM 12`** | 16 | 196 | 0 | 0 | 0 | 0 | **0** | `0 / 0` | Set |
| **TOTAL** | **225** | **2,914** | **0** | **0** | **5** | **1** | **6** | **`0 / 0`** | **6 / 6 Set** |

---

## 2. Complete Itemized Surgical Edits (`6` Edits)

| # | File | Ref | Tier / Field | Before | After | Stage 1 Catch & Stage 2 Source Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `ch_09.json` | `9:21` | `ODV` | `Whether by day or by night, whenever the cloud lifted, they broke camp and moved on.` | `Or if it remained a full day and night, whenever the cloud lifted, they broke camp and moved on.` | **Meaning drift catch:** Stage 1 flagged `OLV` (*“a day and a night”*, duration) vs. `ODV` (*“Whether by day or by night”*, disjunction). Stage 2 confirms MT `אוֹ־יוֹמָם וָלַיְלָה` continues the ascending duration ladder of vv. 21–22 (overnight → a full day and night → two days → a month → a longer time/year); old `ODV` echoed Swete LXX’s condensed `ἡμέρας ἢ νυκτός`. Restores exact MT sense in crisp contemporary English. |
| 2 | `ch_10.json` | `10:11` | `ODV` | `from above the tabernacle of the covenant tablets.` | `from above the tabernacle of the testimony.` | **Internal `NUM 1–12` inconsistency catch:** Stage 1 flagged `9:15` (*“tent of the testimony”*) vs. `10:11` (*“tabernacle of the covenant tablets”*). Stage 2 confirms `5/6` `H5715` occurrences in `NUM 1–12 ODV` (`1:50`, `1:53` bis, `4:5`, `7:89`, `9:15`) use `of the testimony`; only `10:11` switched to the `EXO`/`LEV` `ODV` phrase. Harmonizing delivers **`6/6` internal consistency across `NUM 1–12`**. |
| 3 | `ch_10.json` | `10:11` | `exegetical_note` | `‘tabernacle of the covenant tablets’ in ODV; matching 1:50, 53;` | `‘tabernacle of the testimony’ in ODV; matching 1:50, 53;` | Aligns the apparatus parenthetical directly with edit #2. |
| 4 | `ch_10.json` | `10:21` | `ODV` | `while the Gershonites and Merarites set up the tabernacle before they arrived.` | `while the Gershonites and Merarites set up the tabernacle before the Kohathites arrived.` | **Pronoun disambiguation catch:** Blind English read showed `they` immediately after `the Gershonites and Merarites` risked referent confusion with the builders rather than the arriving Kohathites (`עַד־בֹּאָם`). Naming `the Kohathites` makes the marching choreography unambiguous. |
| 5 | `ch_11.json` | `11:4` | `ODV` | `Then the rabble traveling among them began to crave other food,` | `Then the rabble traveling among them were gripped by an intense craving,` | **Hebrew intensity & clean-addition catch:** Stage 1 spotted mild `ODV` phrasing (*“began to crave other food”*) vs. `OLV` (*“gave way to fierce craving”*). Stage 2 confirms MT’s emphatic cognate accusative `הִתְאַוּוּ תַּאֲוָה` (*“craved a craving”*, foreshadowing `קִבְרוֹת הַתַּאֲוָה` *“Graves of Craving”* in v. 34), with no mention of *“other food”* until meat is named later in the verse. |
| 6 | `ch_11.json` | `11:25` | `ODV` | `and spoke with Moses, and he took some of the Spirit that was on him and placed it on the seventy elders.` | `and spoke with Moses, and took some of the Spirit that was on Moses and placed it on the seventy elders.` | **Pronoun bump catch:** Blind English read flagged `spoke with Moses, and he [Yahweh] took some of the Spirit that was on him [Moses]`. Dropping the redundant `he` and naming `Moses` removes all pronoun friction while preserving `1× H3068` exact parity. |

---

## 3. Stage 1 (Blind) Pericope Probe & Stage 2 Adjudication Log

### 3.1 `NUM 7` — Altar Dedication & 12-Day Leaders’ Offerings (`89` verses; `0` edits)
- **Overall blind read:** Dignified, rhythmic, effortless liturgical parallelism; all 12 days (`7:12–83`) and summary totals (`7:84–88`, `2,400` silver / `120` gold / `252` livestock) read cleanly and consistently.
- **`7:3` (`for` vs. `from`):** Verified against MT `עַל`/`לְ` and Swete LXX `παρὰ δύο ἀρχόντων ... παρὰ ἑκάστου`; `OLV` (`for`) and `ODV` (`from`) accurately represent the paired contribution idiom. Kept intact; locked `covered wagons` preserved.
- **`7:8` (`ODV` `heavier duties`):** Contextual dynamic clarification matching Merari’s structural timbers (Num 4:31–32), documented in `exegetical_note`. Kept intact.
- **`7:12, 18, 24–78` (Day 1 / Day 2 / Days 3–12 syntactic shifts):** Confirmed deliberate MT micro-diffs (`וַיְהִי הַמַּקְרִיב` / finite `הִקְרִיב` / verbless `נָשִׂיא לִבְנֵי`). Kept intact.
- **`7:89` (repeated `him` / `he`):** **Verified intentional MT restraint (`0× H3068`)** — note explicitly contrasts Swete LXX’s added `Κυρίου`. Locked `atonement cover` preserved. Do NOT insert `Yahweh`.

### 3.2 `NUM 8` — Lampstand & Levitical Consecration (`26` verses; `0` edits)
- **Overall blind read:** Clear, authoritative cultic instruction; smooth flow from Menorah (`8:1–4`) through purification (`8:5–22`) to retirement law (`8:23–26`).
- **`8:2` (`mount` vs. `set up and light`), `8:4` (`hammered from one piece`):** Both justified by Hiphil `בְּהַעֲלֹתְךָ` and `מִקְשָׁה` (LXX `στερεὰ ὅλη`). Kept intact.
- **`8:11, 13, 15, 21` (`wave offering` / `special offering`):** Matches `NUM 6:20` and Pentateuch glossary for `תְּנוּפָה`. Kept intact.
- **`8:16` (`ODV` `every firstborn son`):** Matches `NUM 3:12 ODV` verbatim. Kept intact.
- **`8:19` (5× `the people of Israel` in `OLV`):** Authentic P liturgical repetition; `ODV` antecedent (`Israelites ... if they`) reads clearly. Kept intact.
- **`8:26` (`keep guard duty ... perform no service`):** Preserves locked lexical distinction between `מִשְׁמֶרֶת` (*guard duty*) and `עֲבֹדָה` (*service*, continuous with `8:24–25`); `ODV` smoothly clarifies *heavy work*. Kept intact.

### 3.3 `NUM 9` — Second Passover & Guiding Cloud (`23` verses; `1` edit)
- **Overall blind read:** Crisp legal casuistry (`9:1–14`) and serene meditative cadence for the cloud/fire (`9:15–23`).
- **`9:7` (`OLV` `to him`):** Mirrors MT singular `אֵלָיו` (Moses as chief mediator after v. 6); `ODV` cleanly specifies `to Moses`. Ideal tier synchronization. Kept intact.
- **`9:10–13` (`he` → `they` → `he`):** Follows MT number shifts faithfully. Kept intact.
- **`9:16` (absent `by day` in `OAV`/`OLV`):** Faithfully follows MT; Swete LXX plus `ἡμέρας` documented in `exegetical_note`. Kept intact.
- **`9:21` (`ODV`):** **EDITED** (see §2 #1).
- **`9:22` (`a longer time` vs. `a full year`):** Both documented idiomatic senses of `יָמִים` (cf. Lev 25:29). Kept intact.

### 3.4 `NUM 10` — Silver Trumpets, Sinai Departure, Hobab & Ark Song (`36` verses; `3` edits)
- **Overall blind read:** Commanding trumpet statutes (`10:1–10`), majestic marching sequence (`10:11–28`), warm Hobab dialogue (`10:29–32`), and soaring **Song of the Ark (`10:35–36`)**.
- **`10:10` (`New Moon festivals`):** Clear contemporary capitalization, zero conflicts in `EXO`–`NUM`. Kept intact.
- **`10:11` (`ODV` + `exegetical_note`):** **EDITED** (see §2 #2–#3).
- **`10:13` (`for the first time`):** Matches MT `בָּרִאשֹׁנָה` and LXX `πρῶτοι`. Kept intact.
- **`10:21` (`ODV`):** **EDITED** (see §2 #4).
- **`10:29` (`Hobab son of Reuel ..., Moses’s father-in-law`):** Deliberately preserves MT’s syntactic kinship ambiguity (`חֹתֵן מֹשֶׁה`), thoroughly noted. Kept intact.
- **`10:33` (`three days’ journey`):** Faithful to MT `דֶּרֶךְ שְׁלֹשֶׁת יָמִים`. Kept intact.
- **`10:35–36` [POETRY]:** Soaring, clean-room original; **active Qal `scatter`**, `4/4/4` and `3/3/3` exact cola parity intact. Zero edits needed!

### 3.5 `NUM 11` — Taberah, Rabble, Seventy Elders & Quail (`35` verses; `2` edits)
- **Overall blind read:** Vivid emotional contrast from complaining (`11:1–6`) to Moses’s anguished lament (`11:10–15`), generous Spirit-sharing (`11:25–29`), and sober judgment (`11:31–34`).
- **`11:4` (`ODV`):** **EDITED** (see §2 #5).
- **`11:8–9` (`cakes`/`flatbreads`, `upon it`/`with it`):** Clean and faithful; `exegetical_note` accurately documents `לְשַׁד הַשָּׁמֶן` and `עָלָיו`. Kept intact.
- **`11:12` (`nurse`), `11:25` (`ODV`):** `11:12` matches `הָאֹמֵן` + LXX `τιθηνός` (kept intact); **`11:25 ODV` EDITED** (see §2 #6).
- **`11:28` (`my lord Moses`, `since his youth`):** Human honorific lowercase `my lord` locked; `since his youth` reflects standard BDB `מִבְּחֻרָיו`. Kept intact.
- **`11:31` (`drop` vs. `flying`):** Both interpretations of `וּכְאַמָּתַיִם עַל־פְּנֵי הָאָרֶץ` explicitly documented in `exegetical_note`. Kept intact.
- **`11:32` (`ten homers`):** Matches brief lock. Kept intact.

### 3.6 `NUM 12` — Miriam/Aaron Challenge & Prophetic Oracle (`16` verses; `0` edits)
- **Overall blind read:** Exceptionally tight, dramatic, reverent prose and **stunning elevated poetry in the Prophetic Oracle (`12:6–8`)**.
- **Key checks verified:** `12:1` Miriam-first naming (3fs `וַתְּדַבֵּר` noted); `12:3` `Ketiv ענו / Qere עָנָיו` intact; `12:6–8` exact `4/4/4`, `2/2/2`, `4/4/4` cola parity with `1× Yahweh` in `12:6`; `12:10` `skin disease` 2× across all tiers (`0` `leper`/`leprosy`/`leprous`); `12:11` lowercase `my lord`; `12:13` `O God, please heal her, please!` (sole `H410` in `NUM 1–12`). **Zero edits needed!**

---

## 4. Hard Locks, Formatting Hygiene & Final Post-Edit Gate Output

```text
NUM 07: vv=89 H3068= 3 (OAV= 3, OLV= 3, ODV= 3) errs=0 warns=0 auditor_set=True
NUM 08: vv=26 H3068=13 (OAV=13, OLV=13, ODV=13) errs=0 warns=0 auditor_set=True
NUM 09: vv=23 H3068=17 (OAV=17, OLV=17, ODV=17) errs=0 warns=0 auditor_set=True
NUM 10: vv=36 H3068=12 (OAV=12, OLV=12, ODV=12) errs=0 warns=0 auditor_set=True
NUM 11: vv=35 H3068=20 (OAV=20, OLV=20, ODV=20) errs=0 warns=0 auditor_set=True
NUM 12: vv=16 H3068= 9 (OAV= 9, OLV= 9, ODV= 9) errs=0 warns=0 auditor_set=True
NUM 1-12 ODV H5715 phrases: ['testimony:1:50', 'testimony:1:53', 'testimony:4:5', 'testimony:7:89', 'testimony:9:15', 'testimony:10:11']
OVERALL: H3068=74, ERRORS=0, WARNINGS=0
```

- **All Hard Locks Verified (`PASS`):**
  - `H3068`: **`74` exact** (`OAV`: 74 `YHWH`, `OLV`: 74 `Yahweh`, `ODV`: 74 `Yahweh`); `0` `LORD` / `Jehovah`.
  - Human `H113`: `11:28` & `12:11` strictly lowercase **`my lord`**.
  - `H410`: `12:13` **`O God`** across all 3 tiers.
  - Poetry: **`10:35–36`** (`4/4/4`, `3/3/3`, active **`scatter`**) and **`12:6–8`** (`4/4/4`, `2/2/2`, `4/4/4`) `is_poetry: true`; all other `220` verses `is_poetry: false` with zero `\n`.
  - `12:3` `Ketiv`/`Qere` apparatus intact.
  - `12:10` (2×) **`skin disease`** (`0` `leper` / `leprosy` / `leprous`).
  - `7:3` **`covered wagons`**; `7:89` **`atonement cover`**.
  - All **`5/5` Pass 2A `exegetical_note` fixes** intact (`9:10`, `10:1`, `11:25`, `12:1`, `12:13`).
- **Formatting Hygiene Verified (`PASS`):**
  - `0` single square brackets `[...]` in `OLV` / `ODV`.
  - `0` straight ASCII quotes (`'`/`"`) across all tiers and notes.
  - `100%` balanced curly double (`“ ”`) and nested single (`‘ ’`) quotes across all 6 chapters (`OAV`/`OLV`/`ODV`).
  - `0` stray markdown `*`/`_` in translation tiers or `exegetical_note`.
  - `0` `shall` and `0` English contractions in `ODV`.
  - `0` doubled adjacent words and `0` double spaces.
  - `0` archaisms in `OLV` / `ODV` (note: `11:22 ODV` contains only standard modern interrogative *“would that be enough?”*, not optative *“would that”*).
  - `NUM 7` slots `+2, +3, +4` verified `100%` verbatim across all 12 days in all 3 tiers.
- **Wave N1 Status:** **Numbers 7–12 PASS (5-Pass Committee complete); ALL 12/12 Wave N1 chapters (`NUM 1–12`) are now closed out!**

*No other chapters (`NUM 1–6, 13–36`), `GEN`, `EXO`, `LEV`, `DEU`, or NT files were modified.*
