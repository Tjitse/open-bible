# Pass 2B — Literary, Clean-Room & Register Audit: Deuteronomy 16–21 (`DEU 16–21`)

- **Scope:** `translations/ot/DEU/ch_16.json`–`ch_21.json` (6 chapters, 128 verses, 2,008 WLC/OSHB tokens)
- **Governing Standards:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_12_26.md` (`DEU 16–21`), `exports/audit/OT_DEU_16_21_fidelity_audit.md` (all 5 Pass 2A note fixes preserved verbatim), `translations/ot/LEV/ch_23.json` (festival harmonization preserved)
- **Audit Status:** **PASS — `0 errors, 0 warnings`** across all 6 chapters via `export_bible.audit_ot_chapter('DEU', ch, src, tr)`
- **`auditor_model`:** Intentionally left `""` across all 6 chapters (reserved for Pass 3 stamp)
- **Total Surgical Edits Applied:** **25 tier edits** across **20 verses** in **6 files** (`11` `OLV`, `14` `ODV`, `0` `OAV`, `0` `exegetical_note`)

---

## 1. Per-Chapter Edit Summary & Post-Edit Quantitative Matrix

| Chapter | Verses | WLC Tokens | Edits (`OLV` / `ODV` / Total) | `H3068` (`OAV`/`OLV`/`ODV`) | `LORD` | `gods` (`OLV`/`ODV`) | Poetry / `\n` | `ODV` `shall` / Contr. | Single `[...]` (`OLV`/`ODV`) | ASCII Quotes | Curly Quotes (`OAV`/`OLV`/`ODV`/`note`) | Ratio Range (`OAV` / `OLV` / `ODV`) | `audit_ot_chapter` | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 16`** | 22 | 334 | `6` / `5` / **11** | `22` (`22`/`22`/`22`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `0` / `0` | `0` | `0/0` / `0/0` / `0/0` / `0/0` | `[1.92–3.54]` / `[1.50–2.78]` / `[1.47–2.44]` | `0 err, 0 warn` | `""` |
| **`DEU 17`** | 20 | 368 | `1` / `4` / **5** | `11` (`11`/`11`/`11`) | `0` | `1` / `1` | `0` / `0` | `0` / `0` | `0` / `0` | `0` | `2/2` / `2/2` / `2/2` / `0/0` | `[1.50–2.69]` / `[1.29–2.62]` / `[1.04–2.86]` | `0 err, 0 warn` | `""` |
| **`DEU 18`** | 22 | 304 | `0` / `2` / **2** | `19` (`19`/`19`/`19`) | `0` | `1` / `1` | `0` / `0` | `0` / `0` | `0` / `0` | `0` | `3/3` / `3/3` / `3/3` / `0/0` | `[1.60–3.33]` / `[1.37–2.89]` / `[1.32–3.57]` | `0 err, 0 warn` | `""` |
| **`DEU 19`** | 21 | 332 | `2` / `0` / **2** | `9` (`9`/`9`/`9`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `0` / `0` | `0` | `1/1` / `1/1` / `1/1` / `0/0` | `[1.63–3.22]` / `[1.26–2.78]` / `[1.15–2.67]` | `0 err, 0 warn` | `""` |
| **`DEU 20`** | 20 | 316 | `2` / `1` / **3** | `7` (`7`/`7`/`7`) | `0` | `1` / `1` | `0` / `0` | `0` / `0` | `0` / `0` | `0` | `3/3` / `3/3` / `3/3` / `0/0` | `[1.77–2.75]` / `[1.26–2.33]` / `[1.39–2.11]` | `0 err, 0 warn` | `""` |
| **`DEU 21`** | 23 | 354 | `0` / `2` / **2** | `7` (`7`/`7`/`7`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `0` / `0` | `0` | `2/2` / `2/2` / `2/2` / `0/0` | `[1.79–2.94]` / `[1.58–2.44]` / `[1.47–2.40]` | `0 err, 0 warn` | `""` |
| **TOTAL** | **128** | **2,008** | **`11` / `14` / `25`** | **`75×` exact** | **`0`** | **`3` / `3`** | **`0` / `0`** | **`0` / `0`** | **`0` / `0`** | **`0`** | **100% balanced** | **`[1.04–3.57]` (all in `[0.85, 4.2]`)** | **`0 err, 0 warn`** | **`""`** |

---

## 2. Speech-Intro, Register & Clean-Room Findings

- **Speech-intro harmonization:** Scanned all 128 verses across `OLV` and `ODV` — **`0` residual `, saying:` / `, saying,` occurrences** found. Direct-speech introductions (`17:14`, `17:16`, `18:16`, `18:17`, `18:21`, `19:7`, `20:3`, `20:5`, `20:8`, `21:7`, `21:20`) are natural, varied, and idiomatic.
- **Archaic diction & register check:**
  - `ODV`: `0` `shall`, `0` contractions, `0` archaic tokens (`lest`, `unto`, `thou`, `thee`, `thy`, `shalt`, `thereof`, `wherein`, `therein`, `behold`, `lo,`).
  - `OLV`: `3` dignified literary uses of `lest` (`17:17`, `18:16`, `19:10`) retained appropriately for formal-equivalent cadence.
- **Clean-room anti-echo audit:** Identified and resolved ESV/NRSV multi-clause echoes (`16:1`, `16:2`, `16:5`, `16:16`, `19:11`, `19:19`, `20:1`, `20:4`), NIV multi-clause echoes (`16:2`, `16:6`, `16:11` `as a dwelling for his name`; `17:16`, `17:18`, `17:19`, `17:20`; `18:9`, `18:18`; `21:17`), redundant trailing Hebraisms (`to make his name dwell there` → `to make his name dwell` in `OLV` `16:2, 6, 11`), internal refrain inconsistency (`So you shall purge` at `19:19` → `Thus you shall purge` matching `17:7, 12; 21:21`), and minor phrasing awkwardness (`16:3` `ODV`, `17:4` `OLV`, `21:14` `ODV`).

---

## 3. Hard Locks & Pass 2A Fixes Verification

All required hard locks and Pass 2A apparatus fixes passed automated post-edit verification:

- **`H3068`:** `75×` exact (`OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`), **`0` `LORD`**.
- **Foreign `gods` (`H430`):** `3×` lowercase (`17:3` `other gods`, `18:20` `other gods`, `20:18` `their gods`).
- **Festival harmonization with `LEV 23`:** `Festival of Unleavened Bread` (`16:16`), `Festival of Weeks` (`16:10, 16`), `Festival of Booths` (`OLV`) / `Festival of Shelters` (`ODV`) (`16:13, 16`), `solemn assembly` (`16:8` `עֲצֶרֶת`).
- **Chapter-specific hard locks:**
  - `16:7` `וּבִשַּׁלְתָּ` (`boil [cook]` / `cook`) — **PASS**
  - `16:8` `solemn assembly` — **PASS**
  - `16:20` *Justice, and only justice* (`OLV`) — **PASS**
  - `17:18` `copy of this law` (`OLV`/`ODV`) — **PASS**
  - `18:1` `food offerings` (`OLV`/`ODV`) — **PASS**
  - `18:15–22` Prophet like Moses — **PASS**
  - `19:6, 12` `avenger of blood` & `manslayer` (`OLV`) — **PASS**
  - `20:19` `from it` (`OAV`) + rhetorical question (`OAV`/`OLV`/`ODV`) — **PASS**
  - `21:7` K/Q (`שפכה`/`שָׁפְכוּ`, plural base + explicit `Ketiv`/`Qere` note) — **PASS**
  - **`21:23` LOCKED (`a hanged man is cursed by God` / `anyone hung on a tree is under God’s curse`)** — **UNTOUCHED & PASS**
- **All 5 Pass 2A `exegetical_note` fixes (`ch_18` `18:15`, `18:19`; `ch_19` `19:21`; `ch_21` `21:23` [2×]):** **UNTOUCHED & PASS**
- **Formatting gates:** `0` poetry/`\n`, `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `100%` balanced curly quotes, `0` doubled adjacent words, `auditor_model: ""` on all 6 chapters.

---

## 4. Itemized Surgical Edits Applied (`25` Edits Across `6` Files)

### `ch_16.json` (`11` edits: `6` `OLV`, `5` `ODV`)

| # | Ref | Tier | Previous Text | Revised Text | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `16:1` | `OLV` | `Observe the month of Abib and keep the Passover to Yahweh your God, for in the month of Abib Yahweh your God brought you out of Egypt by night.` | `Keep the month of Abib and hold the Passover to Yahweh your God, for in the month of Abib Yahweh your God brought you out of Egypt at night.` | Remove verbatim ESV/NRSV echo |
| 2 | `16:1` | `ODV` | `Observe the month of Abib and celebrate the Passover to Yahweh your God, because it was in the month of Abib that Yahweh your God brought you out of Egypt by night.` | `Observe the month of Abib and celebrate the Passover to Yahweh your God, because in the month of Abib Yahweh your God led you out of Egypt during the night.` | Remove ESV/NRSV echo & tighten cadence |
| 3 | `16:2` | `OLV` | `You shall sacrifice the Passover offering to Yahweh your God, from the flock and the herd, at the place that Yahweh will choose to make his name dwell there.` | `You shall sacrifice the Passover to Yahweh your God from the flock and the herd, at the place Yahweh will choose to make his name dwell.` | Remove ESV echo, redundant Hebraism `there`, and match bare `פֶּסַח` |
| 4 | `16:2` | `ODV` | `Sacrifice the Passover offering to Yahweh your God from your flocks and herds at the place Yahweh will choose as a dwelling for his name.` | `Sacrifice the Passover offering to Yahweh your God from your flock and herd at the place Yahweh will choose to make his name dwell.` | Remove NIV echo `as a dwelling for his name`; match locked formula |
| 5 | `16:3` | `ODV` | `Do not eat bread made with yeast alongside it; for seven days you must eat unleavened bread with it, the bread of affliction, because you left the land of Egypt in urgent haste—so that all the days of your life you will remember the day you came out of the land of Egypt.` | `Do not eat bread made with yeast with it; for seven days eat unleavened bread alongside it, the bread of affliction, because you left the land of Egypt in urgent haste—so that every day of your life you will remember the day of your departure from the land of Egypt.` | Smooth cadence & reduce `came out` echo |
| 6 | `16:5` | `OLV` | `You may not sacrifice the Passover offering within any of your towns that Yahweh your God is giving you,` | `You may not sacrifice the Passover within any of the towns that Yahweh your God is giving you,` | Remove ESV echo; harmonize bare `the Passover` with `16:2, 6` |
| 7 | `16:6` | `OLV` | `but only at the place that Yahweh your God will choose to make his name dwell there shall you sacrifice the Passover offering, in the evening at sunset, at the appointed time of your departure from Egypt.` | `but only at the place Yahweh your God will choose to make his name dwell shall you sacrifice the Passover, in the evening as the sun sets, at the appointed time of your departure from Egypt.` | Remove redundant Hebraism `there`; harmonize `the Passover` |
| 8 | `16:6` | `ODV` | `instead, you must sacrifice the Passover offering only at the place Yahweh your God will choose as a dwelling for his name. Slaughter it in the evening at sunset, the very time of day you left Egypt.` | `instead, you must sacrifice the Passover offering only at the place Yahweh your God will choose to make his name dwell. Slaughter it in the evening at sunset, at the appointed time when you departed from Egypt.` | Remove NIV echoes `as a dwelling for his name` & `time of day` |
| 9 | `16:11` | `OLV` | `...at the place that Yahweh your God will choose to make his name dwell there.` | `...at the place Yahweh your God will choose to make his name dwell.` | Remove redundant Hebraism `there` (harmonized with `16:2, 6`) |
| 10 | `16:11` | `ODV` | `Rejoice in the presence of Yahweh your God at the place Yahweh your God will choose as a dwelling for his name—...` | `Rejoice in the presence of Yahweh your God at the place Yahweh your God will choose to make his name dwell—...` | Remove NIV echo `as a dwelling for his name` |
| 11 | `16:16` | `OLV` | `Three times a year all your males shall appear before Yahweh your God at the place that he will choose: at the Festival of Unleavened Bread, at the Festival of Weeks, and at the Festival of Booths. They shall not appear before Yahweh empty-handed;` | `Three times a year all your males shall appear before Yahweh your God at the place he will choose: at the Festival of Unleavened Bread, the Festival of Weeks, and the Festival of Booths. None shall appear before Yahweh empty-handed;` | Remove ESV echo `They shall not appear`; reflect MT 3ms `יֵרָאֶה` |

### `ch_17.json` (`5` edits: `1` `OLV`, `4` `ODV`)

| # | Ref | Tier | Previous Text | Revised Text | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 12 | `17:4` | `OLV` | `...and if the report proves true and confirmed that this abomination has been committed in Israel,` | `...and if the matter is confirmed as true—that this abomination has been committed in Israel—` | Fix tautological `proves true and confirmed` |
| 13 | `17:16` | `ODV` | `...because Yahweh has told you, “You must never go back that way again.”` | `...because Yahweh has told you, “Never travel back along that road again.”` | Remove ESV/NIV quotation echo |
| 14 | `17:18` | `ODV` | `When he takes his seat on the royal throne, he must write out for himself on a scroll a copy of this law, taken from the one kept by the Levitical priests.` | `When he assumes the royal throne, he must write out for himself on a scroll a copy of this law, copied from the scroll guarded by the Levitical priests.` | Remove NIV echo; preserve lock `copy of this law` |
| 15 | `17:19` | `ODV` | `He must keep it with him and read from it every day of his life, so that he may learn to revere Yahweh his God and carefully obey all the words of this law and these statutes.` | `He must keep it close at hand and read it throughout his life, learning to revere Yahweh his God and faithfully putting into practice every word of this law and these statutes.` | Remove NIV multi-clause echo |
| 16 | `17:20` | `ODV` | `This will keep him from considering himself superior to his fellow Israelites and from turning aside from the command to the right or to the left. Then he and his descendants will reign for a long time over his kingdom in Israel.` | `This will keep him humble rather than lifting himself above his fellow Israelites, and keep him from straying to the right or the left from the command. As a result, he and his sons will rule for many years over his kingdom in Israel.` | Remove NIV multi-clause echo; restore MT `בָּנָיו` (`his sons`) |

### `ch_18.json` (`2` edits: `0` `OLV`, `2` `ODV`)

| # | Ref | Tier | Previous Text | Revised Text | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 17 | `18:9` | `ODV` | `When you enter the land Yahweh your God is giving you, do not learn to imitate the detestable practices of those nations.` | `When you enter the land Yahweh your God is giving you, do not learn to copy the detestable customs of those nations.` | Remove NIV echo `do not learn to imitate the detestable...` |
| 18 | `18:18` | `ODV` | `I will raise up a prophet like you for them from among their fellow Israelites. I will put my words in his mouth, and he will tell them everything I command him.` | `I will raise up a prophet like you for them from among their fellow Israelites. I will place my words in his mouth, and he will declare to them everything I command him.` | Remove NIV multi-clause echo |

### `ch_19.json` (`2` edits: `2` `OLV`, `0` `ODV`)

| # | Ref | Tier | Previous Text | Revised Text | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 19 | `19:11` | `OLV` | `But if anyone hates his neighbor and lies in wait for him, rises up against him, and strikes him a fatal blow so that he dies, and then flees to one of these cities,` | `But if someone hates his neighbor, lies in wait for him, rises against him, and deals him a fatal blow so that he dies, and then flees into one of these cities,` | Remove ESV multi-clause echo |
| 20 | `19:19` | `OLV` | `then you shall do to him just as he had schemed to do to his brother. So you shall purge the evil from your midst.` | `then you shall do to him just as he had schemed to do to his brother. Thus you shall purge the evil from your midst.` | Harmonize purge refrain with `17:7, 12; 21:21`; avoid ESV `So` |

### `ch_20.json` (`3` edits: `2` `OLV`, `1` `ODV`)

| # | Ref | Tier | Previous Text | Revised Text | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 21 | `20:1` | `OLV` | `When you go out to war against your enemies and see horses and chariots and an army larger than yours, you shall not be afraid of them, for Yahweh your God is with you—the one who brought you up out of the land of Egypt.` | `When you march out to war against your enemies and see horses, chariots, and an army larger than yours, do not be afraid of them, for Yahweh your God is with you—the one who led you up out of the land of Egypt.` | Remove ESV multi-clause echo |
| 22 | `20:4` | `OLV` | `for Yahweh your God is the one who goes with you to fight for you against your enemies, to give you victory.”` | `for Yahweh your God marches with you to fight for you against your enemies and to deliver you.”` | Remove ESV echo; align martial verb with `20:1` |
| 23 | `20:4` | `ODV` | `because Yahweh your God is going with you to fight for you against your enemies and give you victory.”` | `because Yahweh your God marches with you to fight for you against your enemies and bring you victory.”` | Align martial cadence with `20:1` |

### `ch_21.json` (`2` edits: `0` `OLV`, `2` `ODV`)

| # | Ref | Tier | Previous Text | Revised Text | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 24 | `21:14` | `ODV` | `If you later lose delight in her, you must let her go completely free. ...` | `If you are no longer pleased with her, you must let her go completely free. ...` | Smooth awkward idiom `lose delight in her` |
| 25 | `21:17` | `ODV` | `Instead, he must acknowledge the son of the unloved wife as the firstborn by giving him a double share of everything he owns. That son is the first sign of his father’s strength, and the birthright belongs to him.` | `Instead, he must grant the son of the unloved wife his status as firstborn, leaving him twice the share of all his property. That son is the first sign of his strength, and the birthright rightfully belongs to him.` | Remove NIV multi-clause echo; preserve locked `first sign of his strength` |

---

## 5. Protected Files Confirmed Untouched

- `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..15.json`, `DEU/ch_22..34.json`, `data/ot/glossary_pentateuch.json`: **untouched**.
- `auditor_model`: **`""`** across all 6 chapters (`ch_16.json`–`ch_21.json`).
