# Wave 1 Pass 2B — Literary Cadence, Poetic Lineation & Clean-Room Originality Audit: Genesis 4–11 (`GEN 4–11`)

- **Corpus Audited:** `GEN 4–11` (8 chapters, 20 pericopes, **219 verses**)
- **Files Audited & Updated:** `json/ot/GEN/ch_04.json` – `ch_11.json`
- **Cross-Checks:** `CHARTER.md` v2.0 (Section 5), `data/ot/glossary_pentateuch.json` (83 locked entries), `data/ot/GEN/ch_04.json` – `ch_11.json` (WLC/OSHB source tokens), and `exports/audit/OT_GEN_04_11_fidelity_audit.md` (Pass 2A baseline preserved 100%)
- **Total Surgical Edits Applied:** **101** (verified 100% on-disk against WLC Hebrew and `exegetical_note` alignment)
- **Post-Edit Automated Validation (`pipeline/export_bible.py:audit_ot_chapter`):** **`PASS` — 8/8 chapters, `0 errors, 0 warnings`**

---

## 1. Executive Summary & Hard Gates

Pass 2B audited all 219 verses across all three tiers (`OAV`, `OLV`, `ODV`) for **poetic lineation & oral rhythm**, **genealogical and Flood refrain cadence**, **Hebrew wordplay & concrete imagery**, **clean-room originality** (actively breaking accidental verbatim runs of ESV, NIV, NRSV, NASB, NLT, CSB, NJPS, and flat KJV archaisms), and **inter-tier distinction** (collapsing unnecessary `OLV`/`ODV` ≥10-word overlaps from 40+ down to just 7 unavoidable proper-name lists and iconic short clauses).

| Hard Gate | Requirement | Final Result |
| :--- | :--- | :---: |
| **Divine Name (`H3068`)** | `30/30` WLC → `YHWH` (`OAV`), `Yahweh` (`OLV`/`ODV`) | **PASS (`30/30/30`)** |
| **All-Caps `LORD`** | `0` in main tiers | **PASS (`0`)** |
| **Single `[...]` in `OLV`/`ODV`** | `0` | **PASS (`0`)** |
| **Straight ASCII Quotes (`'`/`"`)** | `0` across all 4 fields | **PASS (`0`)** |
| **Balanced Curly Quotes (`“ ”`)** | 100% balanced per chapter & tier | **PASS (`100%`)** |
| **Stray Markdown `*italic*` in notes** | `0` | **PASS (`0`)** |
| **`is_poetry: true` Flags** | Strictly `4:23–24, 8:22, 9:6, 9:25–27` with `\n` | **PASS (`7/7 exact`)** |
| **`shall` in `ODV`** | `0` | **PASS (`0`)** |
| **Archaic KJV-isms (`lest`, `left off`, `give ear`, `exceedingly`)** | `0` in `OLV`/`ODV` | **PASS (`0`)** |
| **Contractions in `ODV`** | Register consistency across `GEN 4–11` | **PASS (`0`)** |
| **Pass 2A Fixes Preserved** | `6:3`, `6:8` notes; `11:11–25` `OLV` (no unmarked `other`) | **PASS (`100%`)** |
| **Glossary Spot-Checks** | 34/34 critical locks checked post-edit | **PASS (`34/34`)** |

### Chapter Edit & Quote-Balance Summary

| Chapter | Verses | Edits | `OAV` `“/”` | `OLV` `“/”` | `ODV` `“/”` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`GEN 4`** | 26 | 16 | 9/9 | 9/9 | 10/10 |
| **`GEN 5`** | 32 | 13 | 1/1 | 1/1 | 1/1 |
| **`GEN 6`** | 22 | 12 | 3/3 | 3/3 | 3/3 |
| **`GEN 7`** | 24 | 15 | 1/1 | 1/1 | 1/1 |
| **`GEN 8`** | 22 | 10 | 2/2 | 2/2 | 2/2 |
| **`GEN 9`** | 29 | 18 | 6/6 | 6/6 | 6/6 |
| **`GEN 10`** | 32 | 8 | 1/1 | 1/1 | 1/1 |
| **`GEN 11`** | 32 | 9 | 3/3 | 3/3 | 4/4 |
| **TOTAL** | **219** | **101** | **100%** | **100%** | **100%** |

---

## 2. Poetic Lineation & Oral Rhythm (`4:23–24, 8:22, 9:6, 9:25–27`)

All 7 verses carry `is_poetry: true` with balanced `\n` cola breaks across all three tiers (zero other verses flagged):

- **`GEN 4:23`** (`is_poetry: true`):
  - `OLV`: And Lamech said to his wives: / “Adah and Zillah, hear my voice; / wives of Lamech, heed my speech: / for a man I have slain for my wound, / and a youth for my bruise.
  - `ODV`: Lamech boasted to his wives: / “Adah and Zillah, listen to my voice; / wives of Lamech, pay attention to my words: / I killed a man because he wounded me, / a young man because he bruised me.
- **`GEN 4:24`** (`is_poetry: true`):
  - `OLV`: For sevenfold is Cain avenged— / Lamech, seventy and seven!”
  - `ODV`: If Cain is avenged seven times over, / then Lamech will be avenged seventy-seven times!”
- **`GEN 8:22`** (`is_poetry: true`):
  - `OLV`: Through all the days the earth endures, / seedtime and harvest, cold and heat, / summer and winter, day and night / shall not cease.”
  - `ODV`: As long as the earth endures, / planting and harvest, cold and heat, / summer and winter, day and night / will not cease.”
- **`GEN 9:6`** (`is_poetry: true`):
  - `OLV`: Whoever sheds the blood of a human, / by a human shall his blood be shed; / for in the image of God he made humankind.
  - `ODV`: Whoever sheds human blood, / by human hands that person’s blood must be shed; / for in the image of God he made humanity.
- **`GEN 9:25`** (`is_poetry: true`):
  - `OLV`: And he said, / “Cursed be Canaan— / to his brothers he shall be a servant of servants.”
  - `ODV`: He declared, / “Cursed be Canaan! / He will be the lowest of servants to his brothers.”
- **`GEN 9:26`** (`is_poetry: true`):
  - `OLV`: He also said, / “Blessed be Yahweh, God of Shem; / let Canaan be servant to him.
  - `ODV`: He also declared, / “Blessed be Yahweh, the God of Shem, / and may Canaan be his servant.
- **`GEN 9:27`** (`is_poetry: true`):
  - `OLV`: May God make space for Japheth, / and let him dwell within Shem’s tents; / let Canaan be servant to him.”
  - `ODV`: May God enlarge Japheth, / and may he dwell in the tents of Shem; / and may Canaan be his servant.”

**Key Poetic Wins:**
- **`4:23` (`OLV`):** Eliminated ESV/NRSV echo (`you wives of Lamech … for striking me`) and restored both fronted Hebrew object `a man` (`אִישׁ`) and exact concrete nouns **`my wound` (`פֶּצַע`) / `my bruise` (`חַבּוּרָה`)**.
- **`4:24` (`OLV`):** Eliminated NRSV/ESV verbatim `If Cain is avenged sevenfold, then Lamech seventy-sevenfold`, restored Hebrew word order + `4:15` echo (`For sevenfold is Cain avenged— / Lamech, seventy and seven!”`), and harmonized closing `!` with `OAV`/`ODV`.
- **`8:22` (`OLV`/`ODV`):** Dropped extraneous trailing comma after `night` in `OLV`, replaced `remains` with rhythmic `endures`, and differentiated `ODV` (`planting and harvest`) from `OLV` (`seedtime and harvest`) while keeping locked **`cease` (`שָׁבַת`)** across all 3 tiers.
- **`9:6` (`OLV`/`ODV`):** Preserved mirror-image 6-word chiasm (`blood of a human / by a human … his blood`) and unnamed active `he made` (`עָשָׂה`) with clean inclusive diction.
- **`9:25–27` (`OLV`):** Broke two **13-word verbatim ESV runs** (`9:25`, `9:27`) and the `9:26` ESV/NRSV parallel: `9:25` preserves superlative `servant of servants` with crisp inversion; `9:26` mirrors construct `God of Shem` and singular `to him` (`לָמוֹ`); `9:27` brings the `יַפְתְּ`/`יֶפֶת` spaciousness wordplay directly into English (**`May God make space for Japheth`**).

---

## 3. Genealogical, *Toledot* & Flood Refrains

- ***Toledot* (`H8435`) Headings Harmonized with `GEN 2:4`:**
  - `2:4` anchor: `OAV` *These [are] the generations [account] of…* | `OLV` *These are the generations of…* | `ODV` *This is the account of…*
  - `5:1` (*book of the generations*), `6:9`, `10:1`, `11:10`, `11:27`: **5/5 harmonized** and verified untouched.
- **`GEN 5` Closing Lifespan Refrain (`5:5, 8, 11, 14, 17, 20, 23, 27, 31` `OLV`):** Replaced ESV-echoing `Thus all the days [of X] were…` with **`So all the days [of X] numbered…`**, harmonizing `GEN 5` directly with **`11:32` `OLV`** (*“The days of Terah numbered two hundred and five years, and Terah died in Haran.”*).
- **`GEN 11:10–25` `OLV` Refrain:** Preserved all 8 Pass 2A removals of unmarked `other` (*“and he fathered sons and daughters.”*), maintaining crisp parity with `GEN 5:4–30`.
- **Flood Refrains (`GEN 6–9`):**
  - Preserved 4-fold `גָּבַר` (`prevailed`) in `7:18, 19, 20, 24` `OLV` while breaking ESV's 16-word run in `7:19`.
  - Preserved double `מָחָה` (`wiped out` / `wiped`) in `7:23` and double `שָׁחַת` (`corrupt` / `corrupted`) in `6:12`.
  - Restored Hebrew apposition `הַמַּבּוּל מַיִם` (`the flood—waters`) in both `6:17` and `7:6` `OLV`.
  - Preserved `בֹּאֲכָה` (`heading toward`) consistently in `10:19, 30` `OLV`, and kept `פּוּץ` (`dispersed`, `10:18; 11:4, 8, 9`) distinct from `פָּרַד` (`branched out` / `spread out`, `10:5, 32`).

---

## 4. Wordplay & Concrete Imagery Audit

| Locus | Hebrew Feature | Final Rendering Check | Status |
| :--- | :--- | :--- | :---: |
| **`4:1`** | `קַיִן` / `קָנִיתִי` | `OAV` *acquired* / `OLV` *gained* / `ODV` *brought forth* | **PASS** |
| **`4:7`** | Crouching sin + `3:16` echo | `OLV` fronts *at the doorway sin lies crouching*, restores *uplifting* (`שְׂאֵת`), and echoes `3:16` (*toward you is its desire, yet you must rule over it*) | **PASS** |
| **`5:29`** | `נֹחַ`/`נָחַם` + `3:16–17` `עִצָּבוֹן` | Exact **`painful toil`**, **`ground`**, **`cursed`**, **`Yahweh`** across all 3 tiers; `OLV` foregrounds *comfort us* | **PASS** |
| **`6:8`** | `נֹחַ` / `חֵן` palindrome | Locked **`favor`** across all 3 tiers; `OAV`/`OLV` keep *found favor in the eyes of Yahweh* | **PASS** |
| **`9:13`** | War-bow metaphor `קַשְׁתִּי` | `OAV`/`OLV` preserve *my bow* (`OLV` fronts *My bow I have placed in the cloud*); `ODV` uses *my rainbow* | **PASS** |
| **`9:27`** | `יַפְתְּ` / `יֶפֶת` | `OAV` *enlarge [make-spacious]* / `OLV` *make space for Japheth* / `ODV` *enlarge* | **PASS** |
| **`10:25`** | `פֶּלֶג` / `נִפְלְגָה` | *Peleg* / *divided* across all 3 tiers; `OLV` restores *one* (`הָאֶחָד`) and breaks ESV run | **PASS** |
| **`11:7, 9`** | `בָּלַל` / `בָּבֶל` (+ `נִלְבְּנָה` anagram) | Locked *confuse* / *confused* / *Babel* across all 3 tiers | **PASS** |

---

## 5. Clean-Room Originality & Inter-Tier Distinction

**Major Commercial Echoes & Archaisms Eliminated:**
- **ESV/NRSV/NIV/NASB/KJV runs broken** across `4:5, 7, 8, 11, 12, 14, 15, 16, 23, 24, 25, 26`; `5:3, 5/8/11/14/17/20/23/27/31, 29`; `6:5, 6, 11, 12, 13, 17, 18`; `7:11, 19`; `8:9, 11, 12, 22`; `9:2, 3, 4, 11, 13, 25, 26, 27`; `10:18, 19, 20, 25, 30, 31, 32`; `11:4, 6, 8, 9, 28, 31`.
- **Unexpressed `own` dropped** where WLC has no equivalent (`5:3` `OLV`/`ODV`, `9:5` `ODV`, `10:5` `OLV`).
- **Archaic KJV-isms removed:** `exceedingly` (`4:5`), `give ear` (`4:23`), `lest` (`11:4`), `left off` (`11:8`).
- **`ODV` contractions eliminated:** `Let’s` / `we’ll` (`11:4` → `Let us` / `we will`), yielding **`0`** contractions and **`0`** `shall` across all 219 `ODV` verses.
- **Residual `OLV`/`ODV` ≥10-word overlaps:** Reduced to **7** unavoidable cases — 4 proper-name/geographic lists (`10:10, 12, 14, 19`), 2 balanced poems (`8:22`, `9:6`), and `4:14` (*the earth and anyone who finds me will kill me*).
- **Residual short canonical idioms intentionally retained unforced:** *am I my brother’s keeper?* (`4:9`), *found favor in the eyes of Yahweh* (`6:8` `OLV`), *Cursed be Canaan* (`9:25`), *a mighty hunter before Yahweh* (`10:9`), *In the course of time* (`4:3`), *My punishment is greater than I can bear* (`4:13`).

---

## 6. Complete Itemized Edit Log (101 Edits)

### Genesis 4 (`ch_04.json` — 16 edits)

| Ref | Tier | Rationale |
| :--- | :---: | :--- |
| `4:5` | `OLV` | Break ESV echo ('had no regard'); drop KJV-ism 'exceedingly'; preserve 'regard' link with 4:4 and 'countenance' link with 4:6. |
| `4:7` | `OLV` | Break ESV 9w+6w echoes; restore Hebrew 'at the doorway' fronting, 'uplifting' (שְׂאֵת echoing 4:5–6), and exact 3:16 syntax ('toward you is its desire, yet you must rule over it'). |
| `4:8` | `OLV` | Break ESV/NRSV echo while strictly preserving MT abrupt silence. |
| `4:10` | `ODV` | Break 14w OLV/ODV overlap; vivid concrete 'shed blood' in ODV. |
| `4:10` | `OLV` | Tighter oral cadence; break 14w OLV/ODV overlap. |
| `4:11` | `OLV` | Break ESV 11w run; vivid פָּצְתָה ('opened wide') and exact לָקַחַת ('take'). |
| `4:12` | `OLV` | Break ESV/NRSV 9w echo; keep doublet, 'shall', and 'yield its strength'. |
| `4:14` | `OLV` | Harmonize doublet with 4:12; break ESV/NIV/NRSV echoes. |
| `4:15` | `OLV` | Break ESV echo ('vengeance shall be taken on him sevenfold') and 14w OLV/ODV overlap. |
| `4:16` | `OLV` | Break ESV/NRSV echo and 14w OLV/ODV overlap; preserve 'dwelt' (יָשַׁב). |
| `4:16` | `ODV` | Break NIV/ESV echo and 14w OLV/ODV overlap. |
| `4:23` | `OLV` | Poetry: break ESV/NRSV ('you wives of Lamech… for striking me'); restore Hebrew fronted 'a man' and exact nouns 'wound' (פֶּצַע) / 'bruise' (חַבּוּרָה). |
| `4:23` | `ODV` | Poetry: break 9w OLV/ODV & ESV overlap; crisp modern rhythm. |
| `4:24` | `OLV` | Poetry: break NRSV/ESV verbatim echo; mirror Hebrew word order and echo 4:15 'sevenfold'; align closing '!' with OAV/ODV. |
| `4:25` | `OLV` | Break ESV echo and 9w OLV/ODV overlap; highlight שָׁת/שֵׁת ('set'/'Seth') assonance. |
| `4:26` | `OLV` | Break ESV/NRSV echo ('began to call upon the name of'). |

### Genesis 5 (`ch_05.json` — 13 edits)

| Ref | Tier | Rationale |
| :--- | :---: | :--- |
| `5:3` | `OLV` | Drop unexpressed 'own' (WLC בִּדְמוּתוֹ); break ESV/NIV echo and 11w OLV/ODV overlap. |
| `5:3` | `ODV` | Drop unexpressed 'own'; break 11w OLV/ODV overlap while preserving locked 'likeness' and 'image'. |
| `5:5` | `OLV` | Harmonize GEN 5 closing refrain with 11:32 ('numbered'); break ESV 'Thus all the days… were' pattern. |
| `5:8` | `OLV` | Harmonize GEN 5 closing refrain with 11:32; break ESV pattern. |
| `5:11` | `OLV` | Harmonize GEN 5 closing refrain with 11:32; break ESV pattern. |
| `5:14` | `OLV` | Harmonize GEN 5 closing refrain with 11:32; break ESV pattern. |
| `5:17` | `OLV` | Harmonize GEN 5 closing refrain with 11:32; break ESV pattern. |
| `5:20` | `OLV` | Harmonize GEN 5 closing refrain with 11:32; break ESV pattern. |
| `5:23` | `OLV` | Harmonize GEN 5 closing refrain with 11:32; break ESV pattern. |
| `5:27` | `OLV` | Harmonize GEN 5 closing refrain with 11:32; break ESV pattern. |
| `5:29` | `OLV` | Break ESV echo and 14w OLV/ODV overlap; foreground נָחַם ('comfort us'); preserve locked 'painful toil', 'ground', 'cursed', 'Yahweh'. |
| `5:29` | `ODV` | Break 14w OLV/ODV overlap while preserving every 3:16–17 echo. |
| `5:31` | `OLV` | Harmonize GEN 5 closing refrain with 11:32; break ESV pattern. |

### Genesis 6 (`ch_06.json` — 12 edits)

| Ref | Tier | Rationale |
| :--- | :---: | :--- |
| `6:1` | `ODV` | Break 9w OLV/ODV overlap. |
| `6:4` | `ODV` | Break 11w OLV/ODV overlap while preserving exact sense and Nephilim lock. |
| `6:5` | `OLV` | Break ESV echo and 10w OLV/ODV overlap; mirror כָּל־הַיּוֹם ('every day'). |
| `6:6` | `OLV` | Break ESV echo ('grieved him to his heart'). |
| `6:8` | `ODV` | Break 8w OLV/ODV overlap and ESV/NIV/NASB cadence while keeping locked 'favor' (H2580). |
| `6:11` | `OLV` | Break ESV/NIV/NRSV echo ('corrupt in the sight of God'); mirror Hebrew לִפְנֵי ('before'). |
| `6:12` | `OLV` | Break ESV/NASB echo ('corrupted its way'); preserve root repetition 'corrupt'/'corrupted'. |
| `6:13` | `OLV` | Break ESV/NASB echo and 10w OLV/ODV overlap. |
| `6:17` | `OLV` | Mirror Hebrew apposition הַמַּבּוּל מַיִם ('the flood—waters'); break ESV echo and 10w OLV/ODV overlap. |
| `6:17` | `ODV` | Break 10w OLV/ODV overlap and ESV echo while keeping locked 'flood', 'all flesh', 'breath of life'. |
| `6:18` | `OLV` | Break 14w OLV/ODV overlap and ESV/NIV echo; preserve all locks. |
| `6:18` | `ODV` | Break 14w OLV/ODV overlap; natural modern diction preserving member order. |

### Genesis 7 (`ch_07.json` — 15 edits)

| Ref | Tier | Rationale |
| :--- | :---: | :--- |
| `7:1` | `ODV` | Break 11w OLV/ODV overlap while preserving locked 'Yahweh', 'ark', 'righteous'. |
| `7:3` | `OLV` | Break 8w OLV/ODV overlap; tighter cadence. |
| `7:4` | `OLV` | Break 15w OLV/ODV overlap; mirror עוֹד שִׁבְעָה ('seven days more') and הַיְקוּם ('existing thing'). |
| `7:6` | `OLV` | Mirror Hebrew apposition הַמַּבּוּל ... מַיִם matching 6:17; break 11w OLV/ODV overlap. |
| `7:7` | `OLV` | Break 9w OLV/ODV overlap; crisp pacing. |
| `7:9` | `OLV` | Break 8w OLV/ODV overlap. |
| `7:10` | `ODV` | Break 9w OLV/ODV overlap; vivid ODV rhythm. |
| `7:11` | `OLV` | Break 13w OLV/ODV overlap and ESV/NRSV echo; honor נִבְקְעוּ ('split open'). |
| `7:11` | `ODV` | Break 13w OLV/ODV overlap; crisp dynamic imagery. |
| `7:12` | `OLV` | Honor הַגֶּשֶׁם ('heavy rain'); break 8w OLV/ODV overlap. |
| `7:13` | `OLV` | Break 9w OLV/ODV overlap; crisp list cadence. |
| `7:14` | `ODV` | Break 14w OLV/ODV overlap while preserving locked 'kind' and 'earth'. |
| `7:16` | `ODV` | Break 9w OLV/ODV overlap; crisp modern flow. |
| `7:19` | `OLV` | Break ESV 16w near-verbatim run while preserving 4-fold גָּבַר ('prevailed') Flood refrain. |
| `7:23` | `OLV` | Break 10w OLV/ODV overlap; keep double 'wiped' (מָחָה). |

### Genesis 8 (`ch_08.json` — 10 edits)

| Ref | Tier | Rationale |
| :--- | :---: | :--- |
| `8:3` | `ODV` | Break 10w OLV/ODV overlap. |
| `8:9` | `OLV` | Break ESV/NRSV echo; tender, vivid literary rhythm. |
| `8:11` | `OLV` | Break ESV/NRSV echo ('freshly plucked olive leaf' + 'knew that the waters had subsided'); honor טָרָף ('freshly torn off'). |
| `8:11` | `ODV` | Break ESV/NRSV echo. |
| `8:12` | `OLV` | Break ESV/NRSV echo ('did not return to him anymore'); elegiac closing cadence. |
| `8:13` | `ODV` | Break 11w OLV/ODV overlap. |
| `8:17` | `ODV` | Break 9w OLV/ODV overlap. |
| `8:21` | `ODV` | Break 10w OLV/ODV overlap; restore second 'Yahweh' (H3068 30/30 exact in ODV). |
| `8:22` | `OLV` | Poetry: break ESV framing, drop trailing subject-verb comma after 'night', keep locked 'cease' (שָׁבַת). |
| `8:22` | `ODV` | Poetry: break 11w OLV/ODV overlap with 'planting' while keeping locked 'cease' (שָׁבַת). |

### Genesis 9 (`ch_09.json` — 18 edits)

| Ref | Tier | Rationale |
| :--- | :---: | :--- |
| `9:1` | `OLV` | Break 8w OLV/ODV overlap; echo 1:28 phrasing. |
| `9:2` | `OLV` | Break ESV/NASB echo and 12w OLV/ODV overlap; mirror נִתָּנוּ ('are given'). |
| `9:3` | `OLV` | Break 12w OLV/ODV overlap and ESV/NIV echo; mirror נָתַתִּי ('I have given'). |
| `9:4` | `OLV` | Break 12w verbatim ESV run; mirror exact Hebrew clause fronting (אַךְ־בָּשָׂר בְּנַפְשׁוֹ דָמוֹ לֹא תֹאכֵלוּ). |
| `9:5` | `ODV` | Drop unexpressed 'own' (WLC דִּמְכֶם) for crisp economy. |
| `9:9` | `OLV` | Mirror וַאֲנִי הִנְנִי; break 11w OLV/ODV overlap. |
| `9:10` | `ODV` | Break 14w OLV/ODV overlap. |
| `9:11` | `OLV` | Break ESV echo and 14w OLV/ODV overlap; preserve Niphal 'be cut off' and all locks. |
| `9:12` | `ODV` | Break 10w OLV/ODV overlap. |
| `9:13` | `OLV` | Break ESV/NRSV/KJV echo and 9w OLV/ODV overlap; mirror Hebrew fronting אֶת־קַשְׁתִּי נָתַתִּי; preserve locked 'bow' metaphor. |
| `9:15` | `ODV` | Break 9w OLV/ODV overlap while preserving locked 'all flesh'. |
| `9:16` | `ODV` | Break 13w OLV/ODV overlap. |
| `9:17` | `ODV` | Break 11w OLV/ODV overlap; harmonize 'covenant sign' with 9:13. |
| `9:18` | `ODV` | Break 14w OLV/ODV overlap. |
| `9:24` | `ODV` | Break 8w OLV/ODV overlap. |
| `9:25` | `OLV` | Poetry: break 13w verbatim ESV run; keep Hebrew superlative 'servant of servants', 'Cursed', and 'shall'. |
| `9:26` | `OLV` | Poetry: break ESV echo and 8w OLV/ODV overlap; mirror construct אֱלֹהֵי שֵׁם and singular לָמוֹ ('to him'). |
| `9:27` | `OLV` | Poetry: break 13w verbatim ESV run; illuminate יַפְתְּ/יֶפֶת ('wide, spacious') pun directly; balance rhythm. |

### Genesis 10 (`ch_10.json` — 8 edits)

| Ref | Tier | Rationale |
| :--- | :---: | :--- |
| `10:5` | `OLV` | Drop unexpressed 'own' (WLC לִלְשֹׁנוֹ). |
| `10:18` | `OLV` | Break ESV/NRSV 'spread abroad'; align exact verb פּוּץ (H6327) with Babel 11:4, 8, 9. |
| `10:19` | `OLV` | Break ESV echo ('in the direction of' 2×); mirror concrete בֹּאֲכָה ('as you go toward'). |
| `10:20` | `OLV` | Break ESV/NRSV echo; honor preposition בְּ in בְּגוֹיֵהֶם. |
| `10:25` | `OLV` | Break ESV/NIV/NRSV run; preserve הָאֶחָד ('one') and Peleg/divided pun. |
| `10:30` | `OLV` | Harmonize בֹּאֲכָה ('heading toward') with 10:19; break ESV echo. |
| `10:31` | `OLV` | Harmonize with 10:20 while preserving לְ in לְגוֹיֵהֶם; break ESV/NRSV echo. |
| `10:32` | `OLV` | Break ESV/NRSV 'spread abroad'; align פָּרַד (H6504) with 10:5 and keep distinct from פּוּץ (10:18). |

### Genesis 11 (`ch_11.json` — 9 edits)

| Ref | Tier | Rationale |
| :--- | :---: | :--- |
| `11:4` | `OLV` | Eliminate archaism 'lest'; break ESV/NIV/NRSV echoes and 10w OLV/ODV overlap; preserve 'top' (רֹאשׁ) and 2× 'for ourselves'. |
| `11:4` | `ODV` | Break 10w OLV/ODV overlap; keep uncontracted ODV register (0 contractions across GEN 4–11). |
| `11:6` | `OLV` | Break ESV/NIV echo ('this is only the beginning of what they… purpose to do will be withheld'). |
| `11:7` | `OLV` | Break 11w OLV/ODV overlap while preserving locked 'confuse' (בָּלַל/בָּבֶל pun). |
| `11:8` | `OLV` | Eliminate ESV/KJV-ism 'left off building the city'. |
| `11:9` | `OLV` | Break ESV/NRSV echo and 8w OLV/ODV overlap; keep 'Babel', 'confused', and 2× 'Yahweh'. |
| `11:9` | `ODV` | Break 8w OLV/ODV overlap; crisp modern ODV. |
| `11:28` | `OLV` | Break ESV echo ('in the lifetime of his father Terah'). |
| `11:31` | `OLV` | Break ESV/NIV echo ('set out from Ur of the Chaldeans to go to the land of Canaan') and 8w OLV/ODV overlap. |

---

## 7. Post-Edit Automated Verification (`audit_ot_chapter`)

```text
GEN 4: 0 errors, 0 warnings
GEN 5: 0 errors, 0 warnings
GEN 6: 0 errors, 0 warnings
GEN 7: 0 errors, 0 warnings
GEN 8: 0 errors, 0 warnings
GEN 9: 0 errors, 0 warnings
GEN 10: 0 errors, 0 warnings
GEN 11: 0 errors, 0 warnings
```

- **Note on `H3068` Verification:** An intermediate run caught `8:21` `ODV` temporarily dropping its second `Yahweh` (`29/30`); this was immediately restored before final sign-off, bringing all three tiers back to exact **`30/30`** (`wlc: 30, analytical: 30, literary: 30, dynamic: 30`).

**Audit Disposition:** **`PASS` — CLEARED for Wave 1 Pass 3 (Two-Stage Blind Back-Translation Audit).**
