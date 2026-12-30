# Pass 2A Fidelity & Lexical Audit — 2 Samuel 12–15 (`2SA`)

- **Scope:** `translations/ot/2SA/ch_12.json` .. `ch_15.json` (`140` prose verses, `2,376` WLC tokens)
- **Base & Secondary Witnesses Verified:** MT/WLC (`data/ot/2SA/ch_12..15.json`, `sources/morphhb/wlc/2Sam.xml`), Swete LXX (`B`, *kaige* `βγ` section), `glossary_historical.json`, `brief_2SA.md`, and verified `DJD XVII` Qumran bounds (`4Q51`, `4Q53`; `0× 4Q52`).
- **Status:** **PASS (`0` errors, `0` warnings; `auditor_model: ""` preserved for Pass 3)**

---

## 1. Per-Chapter Quantitative Lock Table

| Ch | Verses | Tokens | `H3068` | `H3069` | `H430` | `H136` | K/Q (vv/pairs) | `is_poetry` | `auditor_model` | `export_bible.audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 12 | 31 | 527 | 13 | 0 | 2 | 0 | 5/5 (`9, 20, 22, 24, 31`) | all `false` | `""` | `([], [])` |
| 13 | 39 | 648 | 0 | 0 | 0 | 0 | 3/3 (`8, 34, 37`) | all `false` | `""` | `([], [])` |
| 14 | 33 | 598 | 3 | 0 | 7 | 0 | 4/4 (`7, 11, 22, 30`) | all `false` | `""` | `([], [])` |
| 15 | 37 | 603 | 6 | 0 | 5 | 0 | 3/3 (`8, 20, 28`) | all `false` | `""` | `([], [])` |
| **Total** | **140** | **2,376** | **22** | **0** | **14** | **0** | **15/15** | **140 `false`** | **`""`** | **All `([], [])`** |

- **`H3068`:** Exact per-verse match across all 140 verses (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` all-caps `LORD`).
- **Confirmed non-K/Q checks:** `2SA 13:33`, `13:39`, and `14:21` have **no** Masoretic *Ketiv/Qere* in `2Sam.xml`.
- **DSS Bounds:** `4Q51` (`4QSamᵃ`) cited strictly within extant bounds (`13:1–6, 13–34, 36–39`; `14:1–3, 14, 18–19, 33`; `15:1–7, 20–23, 26–31, 37`); `4Q53` (`4QSamᶜ`) cited strictly within `14:7–15:15`; **`0× 4Q52` (`4QSamᵇ`)**.

---

## 2. Itemized Surgical Edits Applied (`22` edits across `4` files)

### Chapter 12 (`ch_12.json` — 4 edits)
1. **`12:5` `OAV`:** `who did this!` → `who does this!` (matches active participle `הָעֹשֶׂה`).
2. **`12:5` `exegetical_note`:** Removed raw morph tag `HTa` → `affirmation particle tag`.
3. **`12:14` `OLV` / `ODV`:** `the child who is born to you` → `even the son who is born to you` (`OLV`, restoring dropped `גַּם` and exact masculine noun `הַבֵּן`); `the child born to you` → `the son born to you` (`ODV`).
4. **`12:31` `exegetical_note`:** Standardized *Ketiv* to unpointed consonants `במלכן` (matching MT source rather than invented vocalization `בַּמַּלְכֵּן`) and noted iterative imperfect `יַעֲשֶׂה` (*would do / kept doing*).

### Chapter 13 (`ch_13.json` — 5 edits)
1. **`13:13` `ODV`:** `he will not refuse to let you marry me.` → `he will not refuse to give me to you.` (avoids over-specifying `יִמְנָעֵנִי מִמֶּךָּ`).
2. **`13:15` `ODV`:** `than his earlier lust had been.` → `than his earlier love had been.` (restores locked `H157`/`H160` *love* echoing vv. 1, 4, 15 and preserving the ironic reversal against `שִׂנְאָה`).
3. **`13:26` `exegetical_note`:** Removed raw morph code `HR/Sp2fs (feminine singular suffix) by OSHB` → `as a second-person feminine singular suffix in the morphological database`.
4. **`13:32` `OAV` / `OLV`:** `has been fixed` → `had been fixed` (`OAV`); `has been determined` → `had been determined` (`OLV`) (pluperfect sense with `מִיּוֹם עַנֹּתוֹ`, matching `ODV`).
5. **`13:37` `exegetical_note`:** Standardized *Ketiv* to unpointed consonants `עמיחור`.

### Chapter 14 (`ch_14.json` — 6 edits)
1. **`14:7` `OLV` / `ODV`:** **Glossary lock fix (`H127` `אֲדָמָה` = `ground`, distinct from `H776` `אֶרֶץ` `earth`):** `face of the earth.` → `face of the ground.` (both `OLV` and `ODV`).
2. **`14:10` `OLV`:** `never trouble you again.` → `never harm you again.` (tighter to `לָגַעַת בָּךְ`).
3. **`14:14` `exegetical_note`:** Added Swete `LXX-B`'s second omitted negative (`לְבִלְתִּי`, quoting `καὶ λογιζόμενος τοῦ ἐξῶσαι ἀπ᾽ αὐτοῦ ἐξεωσμένον`), and removed raw tag `HR/Sp1cp in OSHB` → `as sometimes parsed`.
4. **`14:17` `exegetical_note`:** Removed raw morph code `HR/Sp2fs (feminine singular suffix) by OSHB` → `as a second-person feminine singular suffix in the morphological database`.
5. **`14:21` `exegetical_note`:** Corrected `some ancient mss/Qere traditions` → `some Hebrew manuscript traditions` (verified `2Sam.xml` has no Masoretic K/Q at `14:21`).
6. **`14:26` `OAV`:** `at [the] end of year to year` → `at [the] end of days to days [year to year]` (preserves literal Hebrew idiom `מִקֵּץ יָמִים לַיָּמִים`).

### Chapter 15 (`ch_15.json` — 7 edits)
1. **`15:19` `exegetical_note`:** Restored omitted `σὺ` in Swete `LXX-B` quote: `μετῴκηκας ἐκ τοῦ τόπου σου` → `μετῴκηκας σὺ ἐκ τοῦ τόπου σου`.
2. **`15:20` `exegetical_note`:** Removed raw morph code `HR/Sp2fs (feminine singular suffix) by OSHB` → `as a second-person feminine singular suffix in the morphological database`.
3. **`15:24` `ODV` & `exegetical_note`:** Removed unattested `stood by and offered sacrifices` (conflating two verbs + repointed Hiphil) → `while Abiathar went up,` (aligned with WLC Qal `וַיַּעַל` and `OAV`/`OLV`); updated note cross-reference and corrected accentuation `καί γε` → `καὶ γε` matching Swete JSON.
4. **`15:25` `OLV`:** `its dwelling place.` → `his dwelling place.` (aligned with `OAV`/`ODV` referring `נָוֵהוּ` to Yahweh's habitation).
5. **`15:26` `exegetical_note`:** Removed raw morph code `HR/Sp2fs (feminine singular suffix) by OSHB` → `as a second-person feminine singular suffix in the morphological database`.
6. **`15:27` `exegetical_note`:** **Public note hygiene leak removed:** stripped `locked glossary #166` and `OSHB tags H7200 HTd/Vqrmsa`.
7. **`15:34` `OAV`:** `‘Your servant I [will be], O king! I was servant of your father formerly, and now I [will be] your servant,’` → `‘Your servant I will be, O king! Servant of your father I [was] formerly, and now I [am] your servant,’` (reflects explicit `אֶהְיֶה` without brackets).

---

## 3. Automated Post-Edit Verification

- `export_bible.audit_ot_chapter('2SA', c, src, tr)` for `c in range(12, 16)`:
  - `12 ([], [])`
  - `13 ([], [])`
  - `14 ([], [])`
  - `15 ([], [])`
- Custom full-suite scan (`ISSUES: 0`):
  - `0` `H3068` mismatches (`22/22`), `0` `H3069`, `0` all-caps `LORD`
  - `15/15` Masoretic K/Q pairs followed in main tiers & documented in `exegetical_note`
  - `0` `is_poetry: true`, `0` `\n` in prose
  - `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `100%` chapter-level balanced curly double quotes
  - `0` stray markdown italics (`*`/`_`) in `exegetical_note`
  - `0` `4Q52`, `0` `glossary #`, `0` raw morph/XML/JSON/filename leaks
  - `0` Swete LXX Greek quote mismatches
  - `auditor_model == ""` across all 4 chapters
