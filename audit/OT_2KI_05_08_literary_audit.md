# Pass 2B Literary, Register & Clean-Room Audit — 2 Kings (`2KI`) 5–8

- **Scope:** `2KI` chapters 5–8 (`109` prose verses; `0` poetic verses; `0` `\n`).
- **Files edited:** `translations/ot/2KI/ch_05.json` .. `ch_08.json` (`auditor_model` preserved as `""` for Pass 3).
- **Total edits:** `64` verses (`67` tier fields: `63` `OLV`, `4` `ODV`).
  - `ch_05`: `22` verses (`22` `OLV`, `3` `ODV`)
  - `ch_06`: `23` verses (`22` `OLV`, `1` `ODV`)
  - `ch_07`: `10` verses (`10` `OLV`)
  - `ch_08`: `9` verses (`9` `OLV`)

## 1. Key Literary, Register & Clean-Room Fixes
1. **Removed all `18` `OLV` `behold` leaks (`17` verses → `0`):**
   - `ch_05`: `5:11`, `5:15`, `5:20`
   - `ch_06`: `6:13`, `6:15`, `6:17`, `6:20`, `6:30`, `6:33`
   - `ch_07`: `7:2`, `7:5`, `7:6`, `7:10`, `7:13 (2×)`, `7:15`, `7:19`
   - `ch_08`: `8:5`
2. **Broke stale ESV/KJV/NIV/BSB cadences across `OLV`:**
   - **Ch. 5 (Naaman & Gehazi):** `5:1` (*warrior of great valor*), `5:2` (*served* vs. *waited on*), `5:3` (*stood before*), `5:4` (*Such and such were the words*), `5:7` (*looking for a pretext*), `5:8`, `5:10`, `5:12` (*swung about and stormed off in fury*), `5:13` (*laid some great task upon you*), `5:14` (*immersed ... young boy*), `5:15` (*token/blessing*), `5:16`, `5:17` (*burden of soil*), `5:18` (*pardon*), `5:19`, `5:21`, `5:23` (*Consent to take ... pouches*), `5:25` (*From where do you come*), `5:26` (*gather silver and garments, olive groves and vineyards, flocks and herds*).
   - **Ch. 6 (Axe head, Dothan, siege):** `6:2`, `6:5`, `6:6`, `6:7`, `6:9`, `6:11` (*heart ... raged in turmoil* for `וַיִּסָּעֵר`), `6:12`, `6:16`, `6:17` (distinct from `ODV`, `behold`-free, preserving *mountain stood full of horses and chariots of fire encircling Elisha*), `6:18` (*dazzling blindness* for `סַנְוֵרִים`), `6:19`, `6:22`, `6:24`, `6:28–29` (*What ails you? ... Hand over*), `6:31`, `6:32`.
   - **Ch. 7 (Four men with skin disease & siege relief):** `7:2`, `7:5`, `7:6`, `7:9` (*day of good tidings ... guilt will overtake us*), `7:10`, `7:13`, `7:15`, `7:17` (*the people trampled him underfoot*), `7:19` (echo parity with `7:2`), `7:20`.
   - **Ch. 8 (Shunammite, Hazael, regnal frames):** `8:1`, `8:4`, `8:5` (preserves threefold *restored to life*), `8:6` (*field* sg.), `8:7`, `8:11` (*locked his gaze ... flushed with shame*), `8:13` (*this dog* for articular `הַכֶּלֶב`), `8:15` (*heavy coverlet ... reigned in his place*), `8:17` (*At thirty-two years of age he ascended the throne*, eliminating the only >0.60 `OLV`/`ODV` bigram overlap).
3. **`ODV` refinements (`4` verses):**
   - `5:1` (*high standing* vs. *great stature*), `5:2` (*During Aram’s border raids*, matching pl. `גְדוּדִים`), `5:26` (*heart* for `לִבִּי`), `6:10` (removed tautology *Time and again ... more than once or twice*, preserving `men`).

## 2. Verification Summary
- **`export_bible.audit_ot_chapter`:**
  - `5 ([], [])`
  - `6 ([], [])`
  - `7 ([], [])`
  - `8 ([], [])`
- **Hard locks & hygiene:**
  - `H3068`: `27×` (`ch 5: 7`, `ch 6: 8`, `ch 7: 5`, `ch 8: 7`) — exact `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`), `0` all-caps `LORD`.
  - `H136` (`7:6`): `Lord` across all 3 tiers.
  - `tzaraat` (`5:1, 3, 6, 7, 11, 27 [2×]; 7:3, 8`): `skin disease` across all 3 tiers; **`0`** matches for `leprosy|leper|lepers|leprous` across all 4 files.
  - `K/Q`: `12/12` preserved (`5:9, 12, 18, 25; 6:10, 25 [חרייונים / דִּבְיוֹנִים]; 7:12, 13, 15; 8:1, 10, 17`).
  - Pass 2A locks preserved: `5:24` sg. *When he*, `6:10` *men*, `7:4` Piel/Hiphil note, `7:8` 12 wayyiqtol, `8:17` `2 Chr 21:5, 20` 8 yrs note.
  - `6Q4` bounds strictly `5:26; 6:32; 7:8–10, 20; 8:1–5`.
  - Register & typography: `0` `behold` in `OLV`/`ODV`, `0` contractions in `OLV`/`ODV`, `0` single `[...]` in `OLV`/`ODV`, `0` `shall` in `ODV`, `0` ASCII quotes, `100%` balanced chapter-level curly quotes (`“`/`”` and `‘`/`’`), `0` stray `*`/`_`, `0` `\n`, `0` doubled adjacent words, `109` vv `is_poetry: false`, `0` `OLV`/`ODV` bigram overlaps > `0.60`, `auditor_model == ""` on all 4 files.
