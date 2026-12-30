# Wave L1 Pass 2B — Literary, Clean-Room & Register Audit Report: Leviticus 9–15 (`LEV 9–15`, 248 Verses)

> **Scope:** `json/ot/LEV/ch_09.json`–`ch_15.json` (7 chapters, **248 verses**, cross-checked against `brief_01_15.md`, `glossary_pentateuch.json`, `LEV 1–8` style benchmarks, `OT_LEV_09_15_fidelity_audit.md` [Pass 2A], and `CHARTER.md` v2.0 §5).
> **Mode:** Adversarial Literary Cadence, Clean-Room Originality, Register & Harmonization Audit (Pass 2B).
> **Gate Result (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 7 chapters (`ch_09`–`ch_15`). `auditor_model` intentionally left empty (`""`) pending Pass 3 completion.
> **Surgical Edits Applied:** **`28` targeted edits** (**`27` `OLV`**, **`1` `ODV`**, **`0` `OAV`**, **`0` `exegetical_note`**, **`0` metadata** — preserving **ALL 8 Pass 2A `exegetical_note` fixes** untouched!).

---

## 1. Executive Summary & Per-Chapter Verification Matrix

| Chapter | Verses | `H3068` (`יהוה`) | `OAV` `YHWH` / `OLV` `Yahweh` / `ODV` `Yahweh` | `is_poetry: false` | `OLV` / `ODV` `saying` | `OLV` `until the evening` / `ODV` `until evening` | `OLV` Edits | `ODV` Edits | Total Edits | Gate Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`LEV 9`** | 24 | 11 | 11 / 11 / 11 | 24 / 24 | 0 / 0 | — | 1 | 0 | **1** | `0 err, 0 warn` |
| **`LEV 10`** | 20 | 15 | 15 / 15 / 15 | 20 / 20 | 0 / 0 | — | 6 | 0 | **6** | `0 err, 0 warn` |
| **`LEV 11`** | 47 | 3 | 3 / 3 / 3 | 47 / 47 | 0 / 0 | 9 / 9 | 5 | 0 | **5** | `0 err, 0 warn` |
| **`LEV 12`** | 8 | 2 | 2 / 2 / 2 | 8 / 8 | 0 / 0 | — | 3 | 0 | **3** | `0 err, 0 warn` |
| **`LEV 13`** | 59 | 1 | 1 / 1 / 1 | 59 / 59 | 0 / 0 | — | 5 | 0 | **5** | `0 err, 0 warn` |
| **`LEV 14`** | 57 | 11 | 11 / 11 / 11 | 57 / 57 | 0 / 0 | 1 / 1 | 5 | 0 | **5** | `0 err, 0 warn` |
| **`LEV 15`** | 33 | 4 | 4 / 4 / 4 | 33 / 33 | 0 / 0 | 15 / 15 | 2 | 1 | **3** | `0 err, 0 warn` |
| **TOTAL** | **248** | **47** | **47 / 47 / 47** | **248 / 248** | **0 / 0** | **25 / 25** | **27** | **1** | **28** | **`0 err, 0 warn`** |

---

## 2. Itemized Surgical Edits Applied (`28` Total)

Every edit below was cross-checked directly against the Masoretic WLC Hebrew, `brief_01_15.md`, `LEV 1–8` style precedent, and the `0.85–4.2` word-ratio gate (with all 5-token speech intros kept at `>= 1.00`).

### `LEV 9` (`ch_09.json` — `1` edit)

| # | Ref | Tier | Defect Type | Before | After |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | **`LEV 9:3`** | `OLV` | Redundant `saying,` speech-intro (harmonize with `LEV 4:2, 7:23, 7:29`) | `And speak to the people of Israel, saying, ‘Take a male goat` | `And speak to the people of Israel: ‘Take a male goat` |

### `LEV 10` (`ch_10.json` — `6` edits)

| # | Ref | Tier | Defect Type | Before | After |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 2 | **`LEV 10:3`** | `OLV` | Redundant `saying,` inside nested divine dictum | `“This is what Yahweh has declared, saying, ‘Among those who are near me` | `“This is what Yahweh has declared: ‘Among those who are near me` |
| 3 | **`LEV 10:6`** | `OLV` | Archaic/echo register (`bewail the burning`; Heb `יִבְכּוּ` *weep over*) | `bewail the burning that Yahweh has kindled.` | `weep over the burning that Yahweh has kindled.` |
| 4 | **`LEV 10:8`** | `OLV` | Redundant `saying,` + stray comma (`5t` ratio `= 1.00`; matches `LEV 1–8`) | `Then Yahweh spoke to Aaron, saying,` | `Then Yahweh spoke to Aaron:` |
| 5 | **`LEV 10:11`** | `OLV` | Wooden Hebraism (`by the hand of Moses`; harmonize with `LEV 8:36`) | `spoken to them by the hand of Moses.”` | `spoken to them through Moses.”` |
| 6 | **`LEV 10:13`** | `OLV` | KJV/ESV echo (`for so I have been commanded.`) | `for so I have been commanded.` | `for that is what I have been commanded.` |
| 7 | **`LEV 10:16`** | `OLV` | Redundant `saying,` before direct question | `the surviving sons of Aaron, saying,` | `the surviving sons of Aaron, and asked,` |

### `LEV 11` (`ch_11.json` — `5` edits)

| # | Ref | Tier | Defect Type | Before | After |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 8 | **`LEV 11:1`** | `OLV` | Redundant `saying to them:` (`8t` ratio `= 1.25`, faithful to `אֲלֵהֶם`) | `Yahweh spoke to Moses and Aaron, saying to them:` | `Yahweh spoke to Moses and Aaron and said to them:` |
| 9 | **`LEV 11:2`** | `OLV` | Redundant `saying,` speech-intro (harmonize with `LEV 4:2, 7:23, 7:29`) | `“Speak to the people of Israel, saying, ‘These are the living creatures` | `“Speak to the people of Israel: ‘These are the living creatures` |
| 10 | **`LEV 11:26`** | `OLV` | Internal taxonomy harmony (`11:3, 7` *has a cloven hoof* vs `cloven-footed`) | `Every animal that parts the hoof but is not cloven-footed,` | `Every animal that parts the hoof yet does not have a cloven hoof,` |
| 11 | **`LEV 11:36`** | `OLV` | Stiff register (`Nevertheless,`) + unnatural `collection of water` (`מִקְוֵה־מַיִם`) | `Nevertheless, a spring or a cistern holding a collection of water shall remain clean,` | `However, a spring or a cistern holding a pool of water shall remain clean,` |
| 12 | **`LEV 11:44`** | `OLV` | KJV/ESV post-posed `therefore` (`Consecrate yourselves therefore,`) | `Consecrate yourselves therefore, and be holy, for I am holy.` | `Therefore consecrate yourselves and be holy, for I am holy.` |

### `LEV 12` (`ch_12.json` — `3` edits)

| # | Ref | Tier | Defect Type | Before | After |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 13 | **`LEV 12:1`** | `OLV` | Redundant `saying:` (`5t` ratio `= 1.00`; matches `LEV 1–8`) | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 14 | **`LEV 12:2`** | `OLV` | Redundant `saying,` speech-intro (harmonize with `LEV 4:2, 7:23, 7:29`) | `“Speak to the people of Israel, saying, ‘If a woman conceives` | `“Speak to the people of Israel: ‘If a woman conceives` |
| 15 | **`LEV 12:7`** | `OLV` | Stiff/commercial `for her who bears a child, either male or female` | `This is the law for her who bears a child, either male or female.` | `This is the law for a woman who bears a child, whether male or female.` |

### `LEV 13` (`ch_13.json` — `5` edits)

| # | Ref | Tier | Defect Type | Before | After |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 16 | **`LEV 13:1`** | `OLV` | Redundant `saying:` (`7t` ratio `= 1.00`; matches `LEV 1–8`) | `Yahweh spoke to Moses and Aaron, saying:` | `Then Yahweh spoke to Moses and Aaron:` |
| 17 | **`LEV 13:12`** | `OLV` | Filler `Now if` + awkward `breaks out widely on the skin` (`פָּרוֹחַ תִּפְרַח`) | `Now if the skin disease breaks out widely on the skin,` | `If the skin disease breaks out fully over the skin,` |
| 18 | **`LEV 13:33`** | `OLV` | Unidiomatic `except he shall not shave` | `then he shall shave himself, except he shall not shave the itch;` | `then he shall shave himself, but he shall not shave the itch;` |
| 19 | **`LEV 13:38`** | `OLV` | Smooth stiff comma apposition (`bright spots, white bright spots,`) | `bright spots, white bright spots, on the skin of the body,` | `bright spots—white bright spots—on the skin of the body,` |
| 20 | **`LEV 13:55`** | `OLV` | Harmonize with `OAV` (`worn-back`/`worn-front`) & `ODV` (`back side`/`front side`) | `whether on the inside or on the outside of the fabric.` | `whether on the back or on the front of the fabric.` |

### `LEV 14` (`ch_14.json` — `5` edits)

| # | Ref | Tier | Defect Type | Before | After |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 21 | **`LEV 14:1`** | `OLV` | Redundant `saying:` (`5t` ratio `= 1.00`; matches `LEV 1–8`) | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 22 | **`LEV 14:31`** | `OLV` | Slightly archaic `such as he can afford` (harmonize with `14:22, 30` *whichever*) | `such as he can afford, the one for a sin offering` | `whichever he can afford, the one for a sin offering` |
| 23 | **`LEV 14:32`** | `OLV` | Stiff ESV/KJV `for him in whom there is a case of skin disease` | `This is the law for him in whom there is a case of skin disease, who cannot afford` | `This is the law for a person who has a case of skin disease and cannot afford` |
| 24 | **`LEV 14:33`** | `OLV` | Redundant `saying:` (`7t` ratio `= 1.00`; matches `LEV 1–8`) | `Yahweh spoke to Moses and Aaron, saying:` | `Then Yahweh spoke to Moses and Aaron:` |
| 25 | **`LEV 14:46`** | `OLV` | Stiff `Moreover,` + harmonize `until evening` → `until the evening` (25/25 `OLV`!) | `Moreover, whoever enters the house while it is shut up shall be unclean until evening.` | `Anyone who enters the house while it is shut up shall be unclean until the evening.` |

### `LEV 15` (`ch_15.json` — `3` edits)

| # | Ref | Tier | Defect Type | Before | After |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 26 | **`LEV 15:1`** | `OLV` | Redundant `saying:` (`7t` ratio `= 1.00`; matches `LEV 1–8`) | `Then Yahweh spoke to Moses and Aaron, saying:` | `Then Yahweh spoke to Moses and Aaron:` |
| 27 | **`LEV 15:3`** | `OLV` | Wooden triple-`discharge` + `stopped up from his discharge` (`רָר` `H7325`) | `And this is the manner of his uncleanness in his discharge: whether his body runs with his discharge or his body is stopped up from his discharge, it is his uncleanness.` | `This is the rule for his uncleanness from his discharge: whether his body flows with the discharge or is obstructed by it, it is his uncleanness.` |
| 28 | **`LEV 15:31`** | `ODV` | Contemporary register (`in their midst` → `among them`) + `uncleanness`/`impurity` consistency | `keep the Israelites separate from their uncleanness, so that they will not die in their impurity by defiling my tabernacle, which stands in their midst.` | `keep the Israelites separate from their impurity, so that they will not die in their impurity by defiling my tabernacle, which stands among them.` |

---

## 3. Register, Clean-Room & Hard-Lock Verification Results

### 3.1 Archaism, Register & Speech-Intro Gate — PASS
- **`0` occurrences** in `OLV`/`ODV` of `lest`, `slew`, `behold`, `befall`/`befell`, `hewed`/`hewn`, `thereof`, `herein`, `whereof`, `therein`, `thereon`, `thereby`, `wherewith`, `wherein`, `unto`, `thee`, `thou`, `thy`, `hath`, `doth`, `ye`, `shalt`, `wilt`, `saith`, `spake`, `smote`, `clave`, `shew`, `divers`, `nought`, `aught`, `verily`, `peradventure`, `whosoever`, `whatsoever`, `whence`, `thence`, `hither`, `thither`, `whither`, `straightway`, `fain`, `kine`, `swine`, `coney`, `beetle`, `ossifrage`, `ospray`, `lapwing`, `scall`, `tetter`, `fuller`, `satyr`, `sweet savor`, `offering made by fire`, `Now therefore`, `and it came to pass`, `answered and said`, `bewail`, `by the hand of`, or **`saying`**.
- **All `5`-token speech intros** verified **`>= 1.00`**: `10:8` (`5w/5t = 1.00`), `12:1` (`5w/5t = 1.00`), `14:1` (`5w/5t = 1.00`), plus `11:1` (`10w/8t = 1.25`), `13:1` (`7w/7t = 1.00`), `14:33` (`7w/7t = 1.00`), `15:1` (`7w/7t = 1.00`).
- **`ODV` hard register locks:** **`0` `\bshall\b`**, **`0` English contractions**.
- **Deliberate literary retentions (NOT over-edited):** `offer ... up in smoke` in `OLV` preserved to match `LEV 1–8` (`27×`); `from before Yahweh` retained in `9:24` and `10:2` to preserve the exact verbal mirror between acceptance fire and judgment fire; `in their midst` retained in `15:31` `OLV` (dignified formal register) while updated to `among them` in `15:31` `ODV`; `itch` (`נֶתֶק`, `14/14`) retained in `OLV` per `brief_01_15.md` §5.6 (`ODV`: `scalp or beard infection` / `infected patch`).

### 3.2 Diagnostic Terminology Harmony (`LEV 13–14`) — PASS
- **`0` occurrences** of `leprosy`, `leper`, or `leprous` across all 3 tiers (`OAV`/`OLV`/`ODV`).
- **`weft` (`H6154b`):** **`9/9`** in `13:48, 49, 51, 52, 53, 56, 57, 58, 59` across all 3 tiers; **`warp`:** **`9/9`**.
- **`skin disease` / `infectious skin disease`** (human) vs. **`mildew`** (fabric/house) kept 100% distinct across all 116 verses; `destructive mildew` (`3/3`: `13:51, 52; 14:44`), `corrosive rot` (`13:55`), `depressions` (`14:37`), `bright spot`, `swelling`, `raw flesh`, `boil`, `burn`, `bald head`/`bald crown`, `bald forehead`, `harmless rash` harmonized consistently.

### 3.3 Hard Locks & Pass 2A Preservation — PASS
- **`H3068` (`יהוה`):** **`47/47`** exact per-verse match (`OAV` `YHWH`, `OLV` `Yahweh`, `ODV` `Yahweh`); **`0`** `LORD`/`JEHOVAH`/`Jehovah`.
- **Poetry lock:** **`0/248`** poetic verses (`is_poetry: false`, `0` `\n` line breaks).
- **Ketiv/Qere locks:** `9:22` (`ידו`/`יָדָיו`) and `11:21` (`לא`/`לוֹ`) intact in main text and `exegetical_note`.
- **Lexical locks:** `9:24` *shouted for joy*, `10:3` *was silent* (`OAV`/`OLV`) / *remained silent* (`ODV`), `10:10` *common*, `11:16` *hawk*, `13:45` *‘Unclean, unclean!’*, `14:41` *scraped-off* / *scrape off* / *scraped off*.
- **ALL 8 Pass 2A `exegetical_note` fixes verified 100% intact:** `9:11`, `11:11`, `11:21`, `11:43`, `13:3`, `13:5`, `13:30`, `15:31`.
- **Formatting & quote balance:** **`0`** straight ASCII quotes (`'`/`"`), **`0`** stray markdown `*`/`_`, **`0`** single `[...]` in `OLV`/`ODV`, **`0`** doubled adjacent words, **100% balanced curly double quotes (`“...”`) and curly single quotes (`‘...’`)** across every chapter (`ch_09` 3/3 & 1/1, `ch_10` 7/7 & 1/1, `ch_11` 1/1 & 1/1, `ch_12` 1/1 & 1/1, `ch_13` 1/1 & 1/1, `ch_14` 2/2 & 1/1, `ch_15` 1/1 & 1/1 — excluding intra-word/possessive apostrophes).

### 3.4 Final Automated Gate (`export_bible.audit_ot_chapter`)
```text
ch_09: verses=24, auditor_model='', res=([], [])
ch_10: verses=20, auditor_model='', res=([], [])
ch_11: verses=47, auditor_model='', res=([], [])
ch_12: verses=8,  auditor_model='', res=([], [])
ch_13: verses=59, auditor_model='', res=([], [])
ch_14: verses=57, auditor_model='', res=([], [])
ch_15: verses=33, auditor_model='', res=([], [])
TOTAL: errors=0, warnings=0
```

> **Isolation Confirmation:** Only `LEV ch_09.json`–`ch_15.json` and this report were modified. No other Leviticus chapters, `GEN`, `EXO`, `NUM`, `DEU`, `glossary_pentateuch.json`, or NT files were touched. **Ready for Wave L1 Pass 3.**
