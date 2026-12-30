# Pass 2B Literary, Register & Clean-Room Audit — 2 Kings (`2KI`) 23–25

**Scope:** Chapters 23–25 (`87` prose verses; final audit batch of **2 Kings & Milestone H3**).
**Governance:** `CHARTER.md` v2.0.
**Status:** Complete (`0 errors, 0 warnings` on all 3 chapters; `auditor_model: ""` preserved for Pass 3 stamp).

---

## 1. Summary of Quantitative & Hard-Lock Verification

| Chapter | Verses | `H3068` (Src / OAV / OLV / ODV) | `K/Q` Pairs | `is_poetry: false` | `auditor_model` | `audit_ot_chapter` |
|---:|---:|---|---:|---:|---|---|
| **23** | 37 | 19 / 19 / 19 / 19 | 3 (`23:10, 33, 36`) | 37/37 | `""` | `([], [])` |
| **24** | 20 | 10 / 10 / 10 / 10 | 4 (`24:10, 14, 15, 18`) | 20/20 | `""` | `([], [])` |
| **25** | 30 | 4 / 4 / 4 / 4 | 1 (`25:17`) | 30/30 | `""` | `([], [])` |
| **Total** | **87** | **33 / 33 / 33 / 33** | **8/8** | **87/87** | **`""`** | **`0` errors, `0` warnings** |

- **Divine Name lock:** `YHWH` (`OAV`) and `Yahweh` (`OLV`/`ODV`) on all 33 `H3068` occurrences; `0` all-caps `LORD`.
- **Register gates:** `0` `behold` in `OLV`; `0` `shall` in `ODV`; `0` contractions and `0` single `[...]` in `OLV`/`ODV`; `0` `\n` line breaks.
- **Typography & note hygiene:** `0` straight ASCII quotes; 100% balanced curly quotes (`“ ”`); `0` stray markdown `*`/`_`/`` ` ``; `0` doubled adjacent words; `0` DSS/Qumran citations; `0` internal `"locked"` meta-language remaining in `exegetical_note`.
- **Pass 2A locks verified intact:** `23:3` `the covenant`, `23:7` *male shrine attendants* / *hangings*, `23:10` *Topheth/Ben-hinnom/Molech*, `23:15` `an Asherah` (now also harmonized in `ODV`!), `23:16` `these words` (now harmonized in `OAV` as well as `OLV`!), `23:18` `Leave him [alone]`, `24:13` `treasures`, `24:20` `anger`, `25:4` `went along`, `25:10` `LXX-B` omission note, `25:12` `some`, `25:19` `men of the land` (`ODV`; MT-faithful `men of the people of the land` in `OLV`), `25:27` *lifted up the head*.

---

## 2. Itemized Edits by Chapter

### Chapter 23 (`2KI/ch_23.json` — 23 edits)
- **`23:2` `ODV`:** `from the least to the greatest` → `from the humblest to the highest` (broke stale cliché; matches rank/age merism).
- **`23:4` `ODV`:** `starry host of heaven` → `heavenly host` (removed NIVism `starry host`).
- **`23:5` `OLV`/`ODV`:** `surrounding places of Jerusalem` → `areas encircling Jerusalem` (`OLV`); `host of heaven` → `heavenly host` (`ODV`).
- **`23:9` `OLV`:** `in the midst of their brothers` → `among their brothers` (broke KJV/ESV cadence).
- **`23:10` `OLV`:** `so that no one might cause his son or his daughter to pass through the fire` → `so that no one could send his son or his daughter through the fire` (freshened KJV/ESV cadence while retaining `Topheth`, `Ben-hinnom`, `Molech`, and K/Q Qere).
- **`23:12` `OLV`:** `he smashed them from there and cast their dust` → `he shattered them on the spot and hurled their dust` (smoothed awkward `from there` wording).
- **`23:15` `OLV`/`ODV`:** Tightened `OLV` em-dash cadence (`who led Israel into sin—he tore down, both altar and high place`); corrected `ODV` `the Asherah pole` → **`an Asherah pole`** (anarthrous MT `אֲשֵׁרָה`, harmonizing Pass 2A lock across all 3 tiers).
- **`23:16` `OAV`:** `these things` → `these words` (matches `כִּדְבַר` / `דְּבָרִים` wordplay and Pass 2A lock alongside `OLV`).
- **`23:17` `OLV`:** `What is yonder monument that I see?` → `What is that monument I see?` (removed mock-Elizabethan `yonder`).
- **`23:19` `OLV`:** `doing to them according to every deed` → `doing to them every deed` (trimmed KJV/ESV `according to`).
- **`23:21` `OLV`:** `commanded all the people, saying, “Observe` → `commanded all the people: “Observe` (trimmed Semitic `saying` participle in `OLV`; kept in `OAV`).
- **`23:27` `OLV`:** `from before my face` → `from my presence` (elevated register; kept `from before my face` in `OAV`).
- **`23:28, 31, 36` `OLV`:** Harmonized regnal closing and accession formulas with `2KI 21–22` (`As for the remaining acts of…`, `when he took the throne, and he reigned in Jerusalem for…`, `daughter of…, from…`).
- **`23:32, 37` `OLV`/`ODV`:** Harmonized condemnation formula with `2KI 21–22` (`He did what was evil in Yahweh’s sight, matching all that his fathers had done.` / `He did what Yahweh considered evil…`), breaking ESV/NIV/NRSV cadence.
- **`23:34` `OLV`:** `and he came to Egypt` → `who came to Egypt` (resolved ambiguous pronoun while keeping MT Qal verb).
- **Public note hygiene (`23:3, 5, 6, 9, 13, 14, 21, 24`):** Removed internal pipeline phrasing (`Honors locked` / `Strictly honors locked` / `locked H…`) in favor of public-facing `Renders` / `Retains` phrasing with zero loss of Hebrew or Strong’s data.

### Chapter 24 (`2KI/ch_24.json` — 13 edits)
- **`24:1` `OLV`:** `his vassal servant` → `his vassal` (removed redundancy).
- **`24:2` `OLV`:** `spoken by the hand of his servants` → `spoken through his servants` (broke KJVism in `OLV`; kept `by [the] hand of` in `OAV`).
- **`24:3, 20` `OLV`:** `from before his face` → `from his presence` (consistent with `23:27`); `24:3` `according to all that` → `for all that`.
- **`24:5` `OLV`:** Harmonized regnal closing formula with `2KI 21, 23:28`.
- **`24:6` `OLV`/`ODV`:** Harmonized `OLV` with `2KI 21:18` (`Then Jehoiakim rested with his fathers, and Jehoiachin his son succeeded him as king.`); replaced NIV cliché `rested with his ancestors` in `ODV` with `died and joined his ancestors`.
- **`24:8, 18` `OLV`:** Harmonized accession formulas with `2KI 21–23`.
- **`24:9, 19` `OLV`/`ODV`:** Harmonized condemnation formulas with `23:32, 37` and `2KI 21–22`.
- **`24:14` `OLV`:** `save the poorest` → `except the poorest` (removed archaic preposition `save`).
- **`24:16` `OLV`:** `men of valor` → `valiant men` (broke KJV/ESV echo).
- **Public note hygiene (`24:4`):** Removed internal `locked` phrasing before `סָלַח H5545`.

### Chapter 25 (`2KI/ch_25.json` — 9 edits)
- **`25:7` `OLV`:** `blinded the eyes of Zedekiah` → `blinded Zedekiah’s eyes` (tighter rhythm while preserving `עֵינֵי` irony).
- **`25:26` `ODV`:** `from the least to the greatest` → `from the humblest to the highest` (harmonized with `23:2` `ODV`).
- **`25:28` `OLV`/`ODV`:** Replaced ESV/NIV/NLT echoes (`spoke kindly`, `seat of honor`) with `He spoke graciously with him` (`OLV`, keeping MT collective singular `the throne of the kings`) and `He spoke favorably to him and placed him on a higher throne than all the other kings held with him in Babylon.` (`ODV`).
- **`25:29` `OLV`/`ODV`:** `OLV` `laid aside … all the days of his life` → `put off his prison garments and ate bread continually in the king’s presence as long as he lived.`; `ODV` `took off … dined regularly … for the rest of his life` → `shed his prison clothes and ate regularly at the king’s own table for the remainder of his life.`
- **`25:30` `OLV`/`ODV`:** `OLV` `all the days of his life` → `as long as he lived.` (clean closing inclusio with `25:29`); `ODV` `a daily portion for every single day, for the rest of his life` → `one portion for each day, until the end of his life.`
- **Public note hygiene (`25:6, 21, 24, 25, 28`):** Removed internal `locked` / `Honors locked` meta-language with zero loss of philological content.

---

## 3. Clean-Room & Register Notes
- All three tiers now maintain sharp, consistent separation across the entire closing arc of 2 Kings: **`OAV`** concordant and bracket-transparent, **`OLV`** dignified literary prose harmonized with `2KI 21–22` regnal formulas and free of archaic Tudorisms (`yonder`, `save`) or stale KJV/ESV cadences, and **`ODV`** clear, vivid contemporary English free of NIV/NLT/CSB echoes (`starry host`, `rested with his ancestors`, `seat of honor`, `dined regularly`, `from the least to the greatest`).
- Milestone **H3** (`2 Kings`, final batch `ch. 23–25`) is ready for **Pass 3** sign-off and `auditor_model` stamping.
