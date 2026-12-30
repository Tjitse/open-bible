# Pass 2A: Fidelity & Lexical Audit Report — 2 Kings (`2KI`) Chapters 23–25

**Scope:** `87` prose verses (`ch. 23`: `37` vv; `ch. 24`: `20` vv; `ch. 25`: `30` vv) — final audit batch of **2 Kings** & Milestone H3.  
**Sources verified against:** WLC/MT Hebrew + `morph` + *Ketiv/Qere* (`data/ot/2KI/ch_23..25.json`), Swete LXX (`4 Kingdoms`, Codex Vaticanus `[B]`, *kaige* recension), `brief_2KI.md`, `glossary_historical.json`, and `CHARTER.md` v2.0.  
**Status:** Complete. **`auditor_model` left `""`** for Pass 3 stamping.

---

## 1. Hard-Lock Verification Summary

| Chapter | Verses | `is_poetry` | `\n` | `H3068` (src / OAV / OLV / ODV) | `H3069` | `H136` | `H430` | K/Q (v/p) | Swete LXX | Qumran / DSS | `auditor_model` | `export_bible` |
|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|---|---|
| 23 | 37 | 0 `true` | 0 | `19 / 19 / 19 / 19` | 0 | 0 | 3 | `3/3` (`23:10, 33, 36`) | `37/37` | 0 | `""` | `([], [])` |
| 24 | 20 | 0 `true` | 0 | `10 / 10 / 10 / 10` | 0 | 0 | 0 | `4/4` (`24:10, 14, 15, 18`) | `20/20` | 0 | `""` | `([], [])` |
| 25 | 30 | 0 `true` | 0 | `4 / 4 / 4 / 4` | 0 | 0 | 0 | `1/1` (`25:17`) | `29/30` (`25:10` blank in `LXX-B`) | 0 | `""` | `([], [])` |
| **Total** | **87** | **0 `true`** | **0** | **`33 / 33 / 33 / 33`** | **0** | **0** | **3** | **`8/8`** | **`86/87`** | **0** | **`""`** | **`0` issues** |

### Cruces & Hard Locks Confirmed
- **Divine Name (`H3068`):** `0` all-caps `LORD` across all tiers; `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`. `H3069 = 0`, `H136 = 0`, `H3050 = 0`, `H7585 = 0`.
- ***Ketiv/Qere* (`8/8`):**
  - `23:10`: *Ketiv* `בני` / *Qere* `בֶן` (primary tiers follow *Qere*, note cites both).
  - `23:33`: *Ketiv* `במלך` / *Qere* `מִמְּלֹךְ` (primary tiers follow *Qere*, note cites both).
  - `23:36`: *Ketiv* `זבידה` / *Qere* `זְבוּדָּה` (primary tiers follow *Qere*, note cites both).
  - `24:10`: *Ketiv* `עלה` / *Qere* `עָלוּ` (primary tiers follow *Qere*, note cites both).
  - `24:14`: *Ketiv* `עשרה` / *Qere* `עֲשֶׂרֶת` (primary tiers follow *Qere*, note cites both).
  - `24:15`: *Ketiv* `אולי` / *Qere* `אֵילֵי` (primary tiers follow *Qere*, note cites both).
  - `24:18`: *Ketiv* `חמיטל` / *Qere* `חֲמוּטַל` (primary tiers follow *Qere*, note cites both).
  - `25:17`: *Ketiv* `אמה` / *Qere* `אַמּוֹת` (primary tiers follow *Qere*, note cites both).
- **`23:7`:** `הַקְּדֵשִׁים` rendered *male-shrine-attendants / male shrine attendants*; `בָּתִּים` rendered *hangings [lit. houses] / hangings*.
- **`23:10`:** *Topheth*, *Valley of Ben-hinnom*, *Molech* verified.
- **`23:11; 24:12, 15; 25:19` (`סָרִיס`, `H5631`):** Rendered *court-official(s) / court official(s) / royal official / officer* across all tiers.
- **`23:24` (`אוֹב` / `יִדְּעֹנִי`):** Rendered *mediums* and *necromancers* (`OAV`/`OLV`) / *spiritists* (`ODV`).
- **`24:20` (`אַף`, `H639`):** Mis-tagged `HTa` in source morph, verified correctly rendered **`anger`** across all 3 tiers (`OAV`, `OLV`, `ODV`).
- **`25:10` (`LXX-B` omission):** Verified `has_lxx_text: false`, `lxx_text: ""` in source JSON; genuine Codex Vaticanus homoioteleuton omission (from `25:9` ending in `ὁ ἀρχιμάγειρος`) cleanly documented in public prose.
- **`25:27–30`:** *Evil-merodach* (*Amēl-Marduk*), *lifted up the head of Jehoiachin* (`GEN 40:13, 20` echo), and daily allowance (`אֲרֻחַת תָּמִיד`) verified.
- **Qumran/DSS:** `0` citations (strictly outside `6Q4` extant bounds).
- **Typography & Public-Note Hygiene:** `0` ASCII quotes, `0` unbalanced curly double/single quotes, `0` stray `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` doubled adjacent words, `0` internal filenames, `0` raw XML/OSHB tags, `0` pipeline meta-talk (`automated`/`override`) remaining.

---

## 2. Itemized Surgical Edits Applied

### Chapter 23 (`translations/ot/2KI/ch_23.json` — `13` edits)
- **`23:3` `literary`:** `cut a covenant` → `cut the covenant` (matches definite `אֶת־הַבְּרִית`, `OAV`, `ODV`).
- **`23:7` `dynamic`:** `wove sacred hangings` → `wove hangings` (removes unattested modifier `sacred` on idolatrous Asherah cloth).
- **`23:7` `exegetical_note`:** Refined `pointing to Hebrew כֻּתֳּנוֹת ‘tunics’` → `perhaps reflecting a form related to Hebrew כֻּתֹּנֶת ‘tunic’` (Greek `-εὶν` ≠ `-ôt`).
- **`23:10` `literary`:** `might ever cause` → `might cause` (removes unattested temporal `ever`).
- **`23:15` `literary`:** `burned the Asherah.` → `burned an Asherah.` (matches anarthrous MT `אֲשֵׁרָה`, distinct from `23:6` `הָאֲשֵׁרָה`).
- **`23:16` `literary`:** `foretold these deeds.` → `foretold these words.` (matches MT `אֶת־הַדְּבָרִים הָאֵלֶּה`, parallel to `23:17`).
- **`23:16` `exegetical_note`:** `the only OT prophecy naming Josiah before birth` → `a famous prophecy naming Josiah centuries before his birth` (avoids overstatement given Isa 44:28; 45:1).
- **`23:18` `analytical`:** `“Leave [it] to him;` → `“Leave him [alone];` (clearer hyper-literal rendering of `הַנִּיחוּ לוֹ`).
- **Public-prose cleanup (`exegetical_note`):** Removed internal `automated gloss` / `strictly overrides` phrasing at **`23:2, 3, 7, 12, 24, 25, 27, 32, 37`** while retaining all Hebrew/LXX lexical explanations.

### Chapter 24 (`translations/ot/2KI/ch_24.json` — `6` edits)
- **`24:13` `analytical`:** `all [the] treasuries [treasures]` → `all [the] treasures` (harmonizes both occurrences of `אוֹצְרוֹת` in the same clause).
- **`24:20` `exegetical_note`:** `Parallels Jer 52:3 verbatim.` → `Parallels Jer 52:3 almost verbatim (minor orthographic differences).`
- **Public-prose cleanup (`exegetical_note`):** Removed internal `automated` / `overrides` phrasing at **`24:9, 11, 13, 14, 19, 20`** while retaining all Hebrew/LXX lexical explanations.

### Chapter 25 (`translations/ot/2KI/ch_25.json` — `14` edits)
- **`25:4` `literary`:** `and the king fled along the way of the Arabah.` → `and the king went along the way of the Arabah.` (matches MT `וַיֵּלֶךְ` and avoids repeating `fled` in the same sentence).
- **`25:12` `literary`:** `left behind a remnant` → `left behind some` (matches MT `הִשְׁאִיר` without importing `שְׁאֵרִית`).
- **`25:19` `dynamic`:** `sixty prominent citizens` → `sixty prominent men of the land` (retains `הָאָרֶץ`).
- **`25:25` `analytical`:** `and also the Judeans` → `and the Judeans` (removes unattested `also`; MT has `וְאֶת`).
- **Public-prose cleanup (`exegetical_note`):** Removed internal `automated gloss` / `overrides` phrasing at **`25:7, 9, 12, 13, 14, 17, 18, 26, 27, 29, 30`** while retaining all Hebrew/LXX lexical explanations.

---

## 3. Mandatory Verification Output

```text
23 ([], [])
24 ([], [])
25 ([], [])
```

`auditor_model` verified `""` on `ch_23.json`, `ch_24.json`, and `ch_25.json`.
