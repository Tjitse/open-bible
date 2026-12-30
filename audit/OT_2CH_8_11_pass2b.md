# Pass 2B Audit Report — 2 Chronicles (`2CH`) Chapters 8–11

- **Scope:** `2CH` ch. 8–11 (`91` verses: `18 + 31 + 19 + 23`; `1,381` WLC tokens)
- **Stage:** Pass 2B — Literary Polish, Register Separation & Clean-Room Audit (post-Pass 2A)
- **Files edited:**
  - `json/ot/2CH/ch_08.json`
  - `json/ot/2CH/ch_09.json`
  - `json/ot/2CH/ch_10.json`
  - `json/ot/2CH/ch_11.json`
- **`auditor_model`:** Left `""` across all 4 chapters (reserved for Pass 3).

---

## 1. Automated Gate & Lock Verification Summary

| Chapter | Vv | `audit_ot_chapter` | `H3068` (`YHWH`/`Yahweh`) | `H430` (`God`/`gods`) | `H136` | K/Q (`Ketiv`+`Qere` cited) | `is_poetry` / `\n` | `auditor_model` |
|---:|---:|---|---|---:|---:|---|---|---|
| **8** | 18 | `([], [])` | `6 / 6 / 6` (0 `LORD`) | `1 / 1 / 1` | 0 | `8:10`, `8:18` (2/2) | `0` poetry, `0` `\n` | `""` |
| **9** | 31 | `([], [])` | `4 / 4 / 4` (0 `LORD`) | `4 / 4 / 4` | 0 | `9:10`, `9:29` (2/2) | `0` poetry, `0` `\n` | `""` |
| **10** | 19 | `([], [])` | `1 / 1 / 1` (0 `LORD`) | `1 / 1 / 1` | 0 | 0/0 | **`10:16` `true`, `[6, 6, 6]` lines**; 18 prose `0` `\n` | `""` |
| **11** | 23 | `([], [])` | `6 / 6 / 6` (0 `LORD`) | `3 / 3 / 3` | 0 | `11:18` (`בן`/`בַּת`, 1/1) | `0` poetry, `0` `\n` | `""` |
| **Total** | **91** | **All `([], [])`** | **17 / 17 / 17** | **9 / 9 / 9** | **0** | **5 / 5** | **`1` poetic v (`[6, 6, 6]`), `90` prose vv** | **`""`** |

- **Prohibited items verified `0` across all 4 chapters:**
  - `LORD` (all-caps): `0` in all tiers & notes.
  - `shall` in `OLV`/`ODV`: `0` (fixed `4×` in `OLV`: `8:11`, `10:10` [2×], `11:4`).
  - `behold` in `OLV`/`ODV`: `0`.
  - Contractions in `OLV`/`ODV`: `0`.
  - Single `[...]` in `OLV`/`ODV`: `0`.
  - Archaic diction (`unto`, `thou`, `thee`, `thy`, `hath`, `doth`, `verily`, etc.) in `OLV`/`ODV`: `0`.
  - Straight ASCII quotes (`"`/`'`) or stray markdown (`*`/`_`): `0`.
  - Curly quotes (`“ ” ‘ ’`): 100% balanced across all tiers (including nested multi-verse quotes `10:10–11`) and notes.
  - Qumran/DSS/`4Q118` citations: `0`.
  - Internal filenames, XML/OSHB tags, or meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OSHB`, `JSON`, `pipeline`, `pass`): `0` (note: `"brief"` in `8:13` and `"briefly"` in `9:28` are ordinary English adjectives/adverbs describing `1 Kgs 9:25` and the horse-trade verse).
- **Lexical locks verified:**
  - `8:4`: `wilderness` (`OAV`/`OLV`), `desert` (`ODV`).
  - `8:9`: `royal-officers` (`OAV`), `royal officers` (`OLV`), `adjutants` (`ODV`).
  - `8:17`: `Eloth` (all 3 tiers).
  - `9:11`: `harps` (all 3 tiers).
  - `10:6`: `alive` (`OAV`/`OLV`), `lifetime` (`ODV`).
  - `11:15`: `goat-demons` (`OAV`), `goat-idols` (`OLV`/`ODV`).

---

## 2. Itemized Surgical Edits Applied (`24` Edits Across `4` Chapters)

### Chapter 8 (`8` edits)
- **`8:6` (`ODV`):** Removed essayistic `—in short,` → `—everything Solomon wanted to build...`
- **`8:8` (`OLV`, `ODV`):** Rebalanced register (`wiped out` moved from `OLV` to `ODV`; dignified `destroyed` in `OLV`).
- **`8:9` (`ODV`):** `his senior military officers` → `the commanders of his adjutants` (tighter fidelity to `שָׂרֵי שָׁלִישָׁיו` and explicit lock match).
- **`8:11` (`OLV`):** `My wife shall not dwell` → `My wife will not dwell` (removed `shall`).
- **`8:13` (`ODV`):** Trimmed triple repetition of `Festival of` and differentiated phrasing from `OLV` (`...the three annual pilgrim festivals—Unleavened Bread, Weeks, and Booths.`).
- **`8:15` (`OLV`):** Harmonized mixed prepositions (`regarding ... nor concerning` → `concerning ... in any matter, or concerning`).
- **`8:16` (`OLV`):** `was completed` → `stood complete` (distinct rendering echoing `שָׁלֵם`).

### Chapter 9 (`7` edits — Queen of Sheba & Clean-Room Polish)
- **`9:1` (`OLV`, `ODV`):** Tightened `OLV` (`Solomon’s renown ... test him with riddles`); freshened `ODV` (`Solomon’s reputation ... every matter weighing on her heart`, avoiding NIV/NLT echoes).
- **`9:4` (`OLV`, `ODV`):** Differentiated `OLV` from ESV (`no breath remained in her`); sharpened `ODV` (`utterly breathless`).
- **`9:6` (`ODV`):** Replaced `you far exceed` (NIV echo) with `you go far beyond anything I had heard!`.
- **`9:7` (`ODV`):** Aligned `your people` → `your men` (`אֲנָשֶׁיךָ`) and replaced `continually` with `every day` for natural modern cadence.
- **`9:8` (`ODV`):** Replaced `Praise be to Yahweh your God, who took delight` (NIV echo) with `May Yahweh your God be praised! He delighted in you... to sustain them forever...`.
- **`9:11` (`ODV`):** Differentiated closing clause from `OLV` (`Nothing comparable had ever been seen in the land of Judah.`).
- **`9:14` (`OAV`):** Smoothed syntax (`besides [what came] from [the] men of the traders and the merchants bringing [it];`).

### Chapter 10 (`7` edits — Rehoboam at Shechem & `10:16` Poetry)
- **`10:4` (`OLV`):** Replaced stiff `Now therefore` with `So now lighten the harsh labor of your father and the heavy yoke he laid upon us`.
- **`10:10` (`OLV`):** Removed both `shall` occurrences (`Thus you will say ... thus you will say to them:`) and clarified emphatic `וְאַתָּה` (`but as for you, lighten it for us`).
- **`10:11` (`OLV`):** Replaced NIV/ESV echo `scourged you with whips, but I will scourge you with scorpions!` with `lashed you with whips, but I will lash you with scorpions!` (and `laid a heavy yoke`).
- **`10:14` (`OLV`):** Mirrored `10:11` (`lashed you with whips, but I will lash you with scorpions!`).
- **`10:15` (`OLV`):** Tightened clause flow (`so that Yahweh might fulfill the word he had spoken`).
- **`10:16` (`OLV`, `ODV` — locked poetry, `[6, 6, 6]` lines preserved):**
  - `OLV`: `We hold no inheritance` / `Each man to your tents, O Israel!` (crisp parallelism, zero commercial echo).
  - `ODV`: Fresh, rhythmic 6-line rendering eliminating NIV echo (`What stake do we have in David? / We claim no heritage in the son of Jesse! / Back to your tents, every man of Israel! / Now tend to your own house, David!`).
- **`10:18` (`OLV`):** Eliminated tautology `stoned him to death with stones` → `stoned him with stones, and he died`.

### Chapter 11 (`2` net edits; `11:6–10` polysyndeton restored)
- **`11:4` (`OLV`):** `You shall not go up or fight` → `You will not go up or fight` (removed `shall`).
- **`11:14` (`OLV`):** Replaced awkward `had rejected them from serving` with `had cast them out from serving as priests to Yahweh`.
- *Note on `11:6–10` (`OLV`):* Removing `and` in the fortress list initially triggered Hebrew-to-English word-ratio warnings on `11:7–9` (`0.57–0.67`) in `export_bible.audit_ot_chapter`. Restored dignified biblical polysyndeton (`and ... and ... and`) across `11:6–10`, returning `ch 11` to `([], [])`.

---

## 3. Conclusion

`2CH` chapters 8, 9, 10, and 11 pass all Pass 2B register, literary polish, clean-room originality, typography, divine-name, *Ketiv/Qere*, lexical-lock, poetry-lineation (`10:16` `[6, 6, 6]`), and `export_bible.audit_ot_chapter` (`([], [])` × 4) gates. **`auditor_model` remains `""` and the batch is ready for Pass 3 final verification.**
