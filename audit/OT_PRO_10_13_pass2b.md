# Pass 2B Audit Report — Proverbs (`PRO`) Chapters 10–13

> **Scope:** Literary Craft, Clean-Room De-Echoing, Poetic Parallelism, Leitmotif Consistency & Hygiene Audit (Pass 2B) of `translations/ot/PRO/ch_10.json`–`ch_13.json` (`116` verses, `842` WLC/OSHB tokens).
> **Governance:** Strictly bound by `CHARTER.md` (v2.0), `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`, `PRO 1–9` voice benchmarks, and prior Pass 2A report (`exports/audit/OT_PRO_10_13_pass2a.md`).
> **`auditor_model`:** Preserved as `""` on ALL 4 chapters (unstamped per Pass 2B protocol; only Pass 3 stamps it).

---

## 1. Executive Summary & Major Findings

The Pass 1 draft of `PRO 10–13` had heavy verbatim **ESV/NIV/KJV/NASB** echoing across `OLV` (many entire bicola copied near-verbatim, in stark contrast to the fresh, dignified literary voice of `PRO 1–9`), plus a handful of `ODV` echoes, glossary drift, identical cross-tier lines, and **one critical *Ketiv* vs. *Qere* slip in `ODV` `13:20`**.

Pass 2B applied **`143` unique surgical field edits** (`115` `literary`, `28` `dynamic`, `0` `analytical`, `0` `exegetical_note`) across all 4 chapters:

| Chapter | Vv | `OLV` Edits | `ODV` Edits | Total Field Edits | `auditor_model` |
|---:|---:|---:|---:|---:|---|
| `PRO 10` | 32 | 31 *(vv. 2–32)* | 15 | **46** | `""` |
| `PRO 11` | 31 | 31 *(vv. 1–31)* | 5 | **36** | `""` |
| `PRO 12` | 28 | 28 *(vv. 1–28)* | 5 | **33** | `""` |
| `PRO 13` | 25 | 25 *(vv. 1–25)* | 3 | **28** | `""` |
| **Total** | **116** | **115** | **28** | **143** | **All `""`** |

---

## 2. Key Corrections Beyond De-Echoing

1. **`13:20` (`ODV`) — *Ketiv/Qere* alignment fix:** Pass 1 `ODV` used imperative *“Walk with the wise ... keep company with fools”* (reflecting **Ketiv** `הלוך`/`וחכם`), contradicting `OAV`/`OLV` and the `exegetical_note` which explicitly lock **Qere** declarative participles (`הוֹלֵךְ`/`יֶחְכָּם`). Updated to: *“Spending time with the wise makes you wise, / while keeping company with fools brings harm.”*
2. **Glossary & `PRO 1–9` Consistency Locks:**
   - **`12:1` (`ODV`):** `H1847` (`דָּעַת`) — *“loves learning”* → *“loves knowledge”* (per `glossary_wisdom.json`).
   - **`13:14` (`OLV`):** `H8451` (`תּוֹרָה`) — *“The teaching”* → *“Wise instruction”* (matching `PRO 1:8; 3:1; 4:2` `OLV`).
   - **`12:16, 23; 13:16` (`OLV`):** `H6175` (`עָרוּם`) — *“prudent”* → *“shrewd”* (matching `glossary_wisdom.json`).
   - **Verbatim MT internal echoes preserved:** `10:8b` = `10:10b` (*“a fool of loose lips plunges to downfall”* in `OLV`; Pass 2A *“a reckless-talking fool”* preserved in `ODV`), `10:6b` = `10:11b` (*“the mouth of the wicked masks violence”* in `OLV`; *“wicked mouths mask violence underneath”* in `ODV`).
   - **Recurring motifs preserved:** `fountain of life` (`10:11; 13:14`), `tree of life` (`11:30; 13:12`), `fear of Yahweh` (`10:27`), `abomination to Yahweh` (`11:1, 20; 12:22` — `12:22` *“Yahweh’s abomination”*), `woman of noble strength` (`12:4`).
3. **Eliminated Cross-Tier Identical Lines:**
   - `10:2` L2 (`OAV == OLV`: *“but righteousness delivers from death.”*) → resolved.
   - `10:18` L2 (`OLV == ODV`: *“and whoever spreads slander is a fool.”*) → resolved.
   - `11:4` L2 (`OAV == OLV`: *“but righteousness delivers from death.”*) → resolved.
   - Also broke close 5-gram `OLV`/`ODV` overlaps at `10:15`, `11:30`, `12:6`, `12:27`, `13:9`, and `13:19`.
4. **High-Risk Famous Proverbs Re-Crafted Clean-Room (Zero Verbatim Commercial Echoes):**
   - `10:1` (`ODV`), `10:12`, `10:19`, `11:2`, `11:14` (restored nautical `תַּחְבֻּלוֹת` *“steady steering”*), `11:21` (restored hand-clasp `יָד לְיָד` *“Strike hands on it”*), `11:22`, `11:24` (restored scattering seed `מְפַזֵּר`), `11:25` (restored water/rain `מַרְוֶה`/`יוֹרֶא`), `12:10`, `12:18`, `12:19` (kept `אַרְגִּיעָה` *“in a blink”*), `12:25`, `12:26` (reflected `תּוּר` *“scouts a path”*), `12:27` (kept abstract `רְמִיָּה` *“Slackness”*), `12:28` (preserved `אַל־מָוֶת` *“no death”*), `13:9` (captured joyful `יִשְׂמָח` *“dances bright”*), `13:11` (preserved `הֶבֶל` *“vapor”*), `13:12`, `13:20`, `13:24`.

---

## 3. Verification of All 15 Pass 2A Fixes (100% Intact)

- [x] `10:2` `exegetical_note`: `οὐκ ὠφελήσουσιν θησαυροὶ ἀνόμους`
- [x] `10:4` `exegetical_note`: `רְמִיָּה I` / `רְמִיָּה II`
- [x] `10:8` `dynamic`: `a reckless-talking fool`
- [x] `10:10` `dynamic`: `a reckless-talking fool`
- [x] `10:26` `exegetical_note`: `paseq after כַּחֹמֶץ`
- [x] `11:8` `exegetical_note`: `Dan 6:25 [Eng. 6:24]`
- [x] `11:9` `dynamic`: `through knowledge`
- [x] `11:15` `exegetical_note`: `רָעַע I H7489a`
- [x] `11:25` `exegetical_note`: `יָרָה H3384` / `רָוָה H7301`
- [x] `12:9` `exegetical_note`: `מִמְּתַכַּבֵּד`
- [x] `12:19` `exegetical_note`: `רָגַע I H7280`
- [x] `12:26` `exegetical_note`: `ἁμαρτάνοντας δὲ καταδιώξεται κακά`
- [x] `13:13` `exegetical_note`: `חָבַל II`
- [x] `13:17` `dynamic`: `A wicked messenger`
- [x] `13:20` `exegetical_note`: `רָעַע I H7489a`

---

## 4. Hygiene, Typography & Clean-Room Check Results

| Check | Result |
|---|---|
| Balanced curly quotes (`“`/`”`, `‘`/`’`) | **100% PASS** (`0` unbalanced) |
| Straight ASCII quotes (`'`/`"`) | **`0`** |
| Banned archaicisms (`behold`, `shall`, `thee`/`thou`, `unto`, `lo`, etc.) | **`0`** |
| Contractions or `[...]` brackets in `OLV`/`ODV` | **`0`** |
| Doubled words / stray `*`/`_`/`->` / `LORD` / `hell`/`grave`/`leprosy` | **`0`** |
| Internal meta-language | **`0`** *(note: `13:15` note uses philological term `gloss` for a Greek marginal/textual gloss — retained)* |
| NFC Greek normalization / bare OXIA / stray `.` after `;`/`·` | **100% NFC**, **`0` bare OXIA**, **`0` stray `.`** |
| Exact `\n` poetic line-break parity across `OAV`/`OLV`/`ODV` | **`116 / 116` PASS** |
| Identical lines across any tier pair | **`0`** |
| Word ratio (`0.85 <= ratio <= 4.20`) | **`116 / 116` PASS** |
| Famous commercial echo check (`79` tracked ESV/NIV/KJV/NASB phrases) | **`0` multi-word echoes** *(only literal Hebrew primitives `plenty of bread` at `12:11` `ODV` and `no death` [`אַל־מָוֶת`] at `12:28` remain)* |

---

## 5. Post-Edit Pipeline Verification Output

- **`verify_wisdom.verify_range("PRO", range(10, 14))`:**
  - `chapters: 4`, `verses: 116`, `poetry: 116`
  - `h3068: 8`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 8`, `olv_yahweh: 8`, `odv_yahweh: 8`
  - `kq_ok: 3`, `kq_total: 3`, `kq_pairs: 4`, `sheol_ok: 0`, `auditor_ok: 0`
  - `warnings: []`, `info: []`
  - `issues: ['PRO 10: missing auditor_model', 'PRO 11: missing auditor_model', 'PRO 12: missing auditor_model', 'PRO 13: missing auditor_model']` *(expected — Pass 2B leaves `auditor_model: ""`)*
- **`export_bible.audit_ot_chapter("PRO", 10..13, src, tr)`:**
  - `ch 10`: `([], [])`
  - `ch 11`: `([], [])`
  - `ch 12`: `([], [])`
  - `ch 13`: `([], [])`

---

## 6. Chapter-by-Chapter Summary of Highlights

- **Chapter 10 (`46` edits):** De-echoed `vv. 2–32` in `OLV` and `15` verses in `ODV` (incl. `10:1` NIV echo, `10:12` *“Hatred awakens bitter strife, / but love casts its cover over every transgression”*, `10:19`, `10:20` bullion imagery *“weighs next to nothing”*, `10:24`, `10:26`, `10:31`).
- **Chapter 11 (`36` edits):** De-echoed all `31` `OLV` verses and `5` `ODV` verses (`11:4, 11, 22, 30, 31`); sharpened `11:14` nautical steering, `11:21` hand-clasp guarantee, `11:22` pig-snout satire, `11:24` seed scattering, `11:25` water/rain metaphor, `11:28` green foliage contrast.
- **Chapter 12 (`33` edits):** De-echoed all `28` `OLV` verses and `5` `ODV` verses (`12:1, 6, 10, 18, 26`); locked `12:1` `ODV` `knowledge` (`H1847`) and `12:16, 23` `OLV` `shrewd` (`H6175`); sharpened `12:4`, `12:10`, `12:18`, `12:19`, `12:25`, `12:26` (*“scouts a path”*), `12:27`, `12:28`.
- **Chapter 13 (`28` edits):** De-echoed all `25` `OLV` verses and `3` `ODV` verses (`13:9, 20, 24`); fixed `13:20` `ODV` *Ketiv* imperative → *Qere* declarative aphorism; locked `13:14` `OLV` `instruction` (`H8451`) and `13:16` `OLV` `shrewd` (`H6175`); sharpened `13:9` dancing flame, `13:11` vapor windfall, `13:12` delayed hope / tree of life, `13:24` loving discipline.
