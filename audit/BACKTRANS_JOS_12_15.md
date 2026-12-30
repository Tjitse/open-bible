# Pass 3 Two-Stage Blind Back-Translation & Final Certification — Joshua 12–15 (`JOS 12–15`)

- **Audit Pass:** Pass 3 (Two-Stage Blind Back-Translation, Source Reconciliation, Surgical Fixes & Final Sign-Off)
- **Scope:** `json/ot/JOS/ch_12.json` – `ch_15.json` (`135` verses, `1,518` WLC/OSHB tokens)
- **Stage 1 Blind Scratch Log:** `<local-path>` (written strictly prior to reading `data/ot/JOS/`, `analytical`/`OAV`, `exegetical_note`, `brief_JOS.md`, `glossary_historical.json`, or prior Pass 2A/2B reports)
- **Final `auditor_model` Stamp (all 4 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Verification Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** on ALL `4` chapters (`ch_12`, `ch_13`, `ch_14`, `ch_15`)
- **Total Pass 3 Surgical Edits Applied:** **`6` genuine source-verified edits** (`ch_12`: 0, `ch_13`: 4, `ch_14`: 2, `ch_15`: 0) + `4` `auditor_model` stamps

---

## 1. Final Quantitative, Charter v2.0 & Hard-Lock Certification

| Chapter | Verses | `auditor_model` | `H3068` (`src`/`OAV`/`OLV`/`ODV`) | `LORD` | `is_poetry` / `\n` | ASCII | `ODV` `shall` / Contr. | Single `[...]` (`OLV`/`ODV`) | Md Italic (`note`) | Curly Balance | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`JOS 12`** | 24 | **Stamped** | **2 / 2 / 2 / 2** | 0 | 0 / 0 | 0 | 0 / 0 | 0 | 0 | **100% OK** | `0 err, 0 warn` |
| **`JOS 13`** | 33 | **Stamped** | **4 / 4 / 4 / 4** | 0 | 0 / 0 | 0 | 0 / 0 | 0 | 0 | **100% OK** | `0 err, 0 warn` |
| **`JOS 14`** | 15 | **Stamped** | **12 / 12 / 12 / 12** | 0 | 0 / 0 | 0 | 0 / 0 | 0 | 0 | **100% OK** | `0 err, 0 warn` |
| **`JOS 15`** | 63 | **Stamped** | **1 / 1 / 1 / 1** | 0 | 0 / 0 | 0 | 0 / 0 | 0 | 0 | **100% OK** | `0 err, 0 warn` |
| **TOTAL** | **135** | **`4 / 4` Stamped** | **`19 / 19 / 19 / 19`** | **0** | **0 / 0** | **0** | **0 / 0** | **0** | **0** | **100% OK** | **`0 err, 0 warn`** |

### Verified Pass 2A/2B Hard Locks Preserved
- **`H3068` (`יהוה`):** `19/19/19` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`), `0` all-caps `LORD`.
- **All `4` *Ketiv/Qere* verses (`15:4, 47, 53, 63`):** Primary tiers follow ***Qere***; `exegetical_note` documents both `Ketiv` and `Qere` on all 4.
- **`13:26`:** `OAV` and `OLV` retain **`Lidebir`** (collating cleanly against southern/northern `Debir`); `ODV` gives the recognized Transjordan equivalent **`Lo-debar`**, explicitly explained in `13:26`'s `exegetical_note`.
- **`14:8, 9, 14` (`OLV`):** Locked Pentateuch echo **`wholly followed Yahweh`** preserved verbatim (`DEU 1:36`).
- **`15:18`:** **`the donkey`** aligned across `OAV`, `OLV`, and `ODV` (matching MT definite article `מֵעַל הַחֲמוֹר`).
- **`15:52`:** **`Rumah`** preserved across `OAV` (`Rumah [Dumah]`), `OLV`, and `ODV` (following WLC `וְרוּמָה` / LXX `Ῥεμνά`).
- **Prose lock:** `is_poetry: false` and `0` `\n` line breaks across all `135` verses.
- **Cross-tier list consistency check:** Automated comparison confirmed **100% identical king-name spellings** across `OAV`/`OLV`/`ODV` in `12:9–24` (`31` kings listed = `31` stated) and **100% identical town-name spellings** across `OAV`/`OLV`/`ODV` in `15:21–62` (with MT’s classic `36` vs. `29` Negeb total at `15:32` and `15` vs. `14` Shephelah total at `15:36` preserved and transparently explained in their exegetical notes).
- **Zero out-of-scope edits:** Only `translations/ot/JOS/ch_12..15.json` and this report were modified (plus the Stage 1 scratch log).

---

## 2. Itemized Pass 3 Surgical Edits (`6` Content Fixes)

| Ref | Tier | Before | After | Source Basis & Blind-Read Diagnosis |
| :---: | :---: | :--- | :--- | :--- |
| **`13:9`** | `ODV` | `across the entire high plateau from Medeba to Dibon;` | `across the entire high plateau of Medeba as far as Dibon;` | Stage 1 blind read flagged `from Medeba to Dibon` vs. `OLV` `Medeba tableland up to Dibon`. WLC reads `וְכָל־הַמִּישֹׁר מֵידְבָא עַד־דִּיבוֹן` — `מֵידְבָא` is the proper name **Medeba** (NOT `מִן` + Medeba), and Dibon lies south of Medeba. |
| **`13:17`** | `OLV` | `Heshbon with every city on the tableland:` | `Heshbon with all its cities on the tableland:` | Stage 1 blind read flagged missing possessive `its`. WLC reads `חֶשְׁבּוֹן וְכָל־עָרֶיהָ אֲשֶׁר בַּמִּישֹׁר` — 3fs suffix `-hā` (*its cities*, referring specifically to Heshbon’s dependent towns) had been dropped during Pass 2B’s clean-room rewrite. |
| **`13:21`** | `ODV` | `Sihon’s allied rulers who lived in that region.` | `Sihon’s vassal rulers who lived in that region.` | Stage 1 blind read flagged `allied` vs. `vassal`. WLC `נְסִיכֵי סִיחוֹן` (`H5257`, *vassal-princes / sub-rulers*) denotes subordination, matching `OAV` (`vassal-princes`), `OLV` (`vassal princes`), and `13:21` `exegetical_note`. |
| **`13:27`** | `ODV` | `all the way north to the southern tip of the Sea of Chinnereth.` | `all the way north to the southern tip of the Sea of Chinnereth, east of the Jordan.` | Stage 1 blind read flagged omission of the final phrase. WLC closes with `עֵבֶר הַיַּרְדֵּן מִזְרָחָה` (*beyond the Jordan eastward*), anchoring Gad’s Transjordan side. |
| **`14:12`** | `ODV` | `Yet if Yahweh is with me, I will drive them out, just as Yahweh promised.”` | `Perhaps Yahweh will stand with me, and I will drive them out, just as Yahweh promised.”` | Stage 1 blind read flagged epistemic modality drift (`Yet if` conditional vs. humble hope). WLC `אוּלַי` (`H194`, *perhaps / maybe*) expresses reverent non-presumption in Yahweh’s freedom (`14:12` note). Preserves all `3×` `Yahweh` (`H3068` = `12/12/12` in ch. 14). |
| **`14:13`** | `ODV` | `So Joshua blessed Caleb and granted Hebron to him, son of Jephunneh, as his inheritance.` | `So Joshua blessed him and assigned Hebron to Caleb son of Jephunneh as his own inheritance.` | Stage 1 blind read flagged awkward split appositive `to him, son of Jephunneh`. Smooth, natural, clean-room English differentiated from `OLV` (`So Joshua blessed him and granted Hebron as an inheritance to Caleb son of Jephunneh.`). |

---

## 3. Stage 1 Blind Flags Cleared Without Modification

| Ref | Blind Flag Raised in Stage 1 | Stage 2 WLC / Apparatus Reconciliation (No Edit Needed) |
| :---: | :--- | :--- |
| **`12:2`** | `ODV` adds `the town in` | Accurately resolves elliptical `וְתוֹךְ הַנַּחַל` via parallel `13:9, 16` (`וְהָעִיר אֲשֶׁר בְּתוֹךְ־הַנַּחַל`); `OLV` keeps MT’s ellipse faithfully. |
| **`12:3`** | `OLV` repeats `eastward`; `ODV` uses `Mount Pisgah` | Exact rendering of WLC’s doubled `מִזְרָחָה` in `OLV`; `ODV` gives natural north–south geographic summary. |
| **`12:5`** | `ODV` adds `northern` before `half of Gilead` | Geographically accurate clarifier for Og’s portion of Gilead. |
| **`12:23`** | `OLV` `Naphath-dor` vs. `ODV` `the heights of Dor` | Faithful literal transliteration vs. dynamic gloss of `נָפָה II` (`H5299`, *heights/ridge*); explained in `12:23` note. |
| **`13:3–4`** | Sentence boundary at `Avvim / to the south` | `ODV` mirrors MT verse break (`מִתֵּימָן` opens `13:4`); `OLV` runs clause smoothly across verse boundary. Both valid. |
| **`13:7`** | `ODV` adds `remaining` before `half-tribe` | Clear contextual clarifier contrasting Cisjordan half-Manasseh with Transjordan half-Manasseh (`13:8`). |
| **`13:11`** | `ODV` adds `east` before `as far as Salecah` | Geographically accurate clarifier for Bashan’s eastern limit. |
| **`13:12`** | Pronoun shift: `he` (Og) → `them` | Faithful to MT 3mp suffixes `וַיַּכֵּם … וַיֹּרִשֵׁם` (Sihon, Og, and their peoples; explained in `13:12` note). |
| **`13:14`** | `food offerings` (`אִשֵּׁי יְהוָה`) & explicit `Moses` | Locked `glossary_historical.json` **`H801`** rendering (`DEU 18:1`); `Moses` accurately supplies context subject from `13:8, 12`. |
| **`13:16`** | `around Medeba` vs. `13:9` `Medeba tableland` | Reflects distinct MT preposition `עַל־מֵידְבָא` (explained in `13:16` note). |
| **`13:23`** | `OLV` `and its bank` vs. `ODV` omits, adds `western` | Reflects idiomatic `הַיַּרְדֵּן וּגְבוּל` (literally *the Jordan and border*, explained in `13:23` note). |
| **`13:25`** | `on the east` from `עַל־פְּנֵי רַבָּה` | Standard Biblical Hebrew eastward orientation (*facing* = *east of*, `OAV`: `before [east of]`). |
| **`13:26`** | `OLV` `Lidebir` vs. `ODV` `Lo-debar` | Intentional cross-tier clarity (`OAV`/`OLV` lock `Lidebir`; `ODV` gives familiar `2 Sam 9:4` form `Lo-debar`), explained in `13:26` note. |
| **`13:27`** | `Chinnereth` (sg.) vs. `12:3` `Chinneroth` (pl.) | Faithful to MT orthographic variation (`כִּנֶּרֶת` here vs. `כִּנְרוֹת` in `12:3`). |
| **`13:30–31`** | `sixty cities` scope & `These` antecedent | Faithful to MT syntax (`שִׁשִּׁים עִיר` following `חַוֺּת יָאִיר אֲשֶׁר בַּבָּשָׁן`). |
| **`14:2`** | `ODV` adds `sacred` before `lots` | Accurate dynamic clarifier for `גּוֹרָל` cleromancy before Yahweh. |
| **`14:6, 9`** | `me and you`; `Yahweh my God` inside Moses’s oath | Faithful to MT `עַל אֹדוֹתַי וְעַל אֹדוֹתֶיךָ` and `יְהוָה אֱלֹהָי` (`14:9` note highlights LXX `our God`). |
| **`14:15`** | Explicit `Arba` supplied | Clarifies MT `הוּא` cleanly (`Kiriath-arba`). |
| **`15:4`** | `OLV` `This shall be your` vs. `ODV` `That was their` | Intentional preservation of MT’s `Num 34:3–6` 2mp quotation seam (`לָכֶם`) in `OAV`/`OLV` vs. LXX-aligned 3mp narrative smoothing in `ODV` (documented in `15:4` note). |
| **`15:5, 61`** | `ODV` adds `northern` (`bay`), `Judean` (`wilderness`) | Accurate geographical clarifiers. |
| **`15:10`** | `ran past Timnah` vs. `continued on to Timnah` | Both valid renderings of `וְעָבַר תִּמְנָתָה`. |
| **`15:13–14`** | `father of Anak`; `ODV` `three Anakite clans` | Faithful to `15:13–14` MT and notes (`Num 13:22`). |
| **`15:18–19`** | `she pressed him`; `parting blessing` | Confirmed `וַתְּסִיתֵהוּ` (*she urged him*) and `בְרָכָה` (*wedding/parting gift*, `15:19` note). |
| **`15:32, 36`** | `36` vs. `29` (Negeb); `15` vs. `14` (Shephelah) | Known MT administrative totals faithfully retained and explained via Swete LXX in `15:32, 36` notes. |
| **`15:47, 53, 63`** | *Ketiv/Qere* verification | All follow ***Qere*** (`the Great Sea`, `Janum`, past `could not expel / were unable to drive out`) with both `Ketiv` and `Qere` documented. |

---

## 4. Final Pass 3 Certification Statement
**Joshua 12–15 (`ch_12.json`–`ch_15.json`, `135` verses)** has completed the full 5-Pass Committee audit (Pass 2A Fidelity, Pass 2B Literary/Clean-Room, Pass 3 Two-Stage Blind Back-Translation), carries the exact `auditor_model` stamp across all `4` chapter files, passes `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**, preserves every Charter v2.0 rule and hard lock, and is **CERTIFIED FINAL**.
