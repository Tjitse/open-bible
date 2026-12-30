# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — Joshua 16–20 (`JOS 16–20`)

> **Scope:** `json/ot/JOS/ch_16.json` through `ch_20.json` (**5 chapters, 116 verses, 1,522 WLC/OSHB tokens**)
> **Stage:** Pass 3 Final Sign-Off (`Two-Stage Blind Back-Translation` + Source Reconciliation + `auditor_model` Stamp)
> **Stage 1 Blind Scratch Log:** `<local-path>` *(generated strictly from `OLV` and `ODV` alone, with zero access to WLC Hebrew, `OAV`, `exegetical_note`, `brief_JOS.md`, glossary, or prior audits)*
> **`auditor_model` Stamp (All 5 Files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
> **Final Gate:** `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` for `c in (16, 17, 18, 19, 20)` → **`0 errors, 0 warnings`** on all 5 chapters.

---

## 1. Executive Summary & Final Quantitative Scorecard

All 116 verses of Joshua 16–20 underwent a strict **Two-Stage Blind Back-Translation Audit**:
1. **Stage 1 (Blind):** Reconstructed underlying Hebrew grammar, geography, directionality, number, and clause relations solely from `OLV` and `ODV`, flagging anomalies across all 5 chapters.
2. **Stage 2 (Reconciled):** Checked every blind flag directly against WLC/OSHB Hebrew source JSON (`data/ot/JOS/ch_16..20.json`), `OAV`, `exegetical_note`, `brief_JOS.md`, `OT_JOS_16_20_fidelity_audit.md`, and `OT_JOS_16_20_literary_audit.md`.

The blind read caught **1 critical factual inversion** (`ODV 18:19`: Jordan River described as emptying into the Dead Sea *"from the south"* instead of *"at the southern end of the Jordan"*), **13 additional source-verified surgical improvements** across `OLV`/`ODV`, and **4 raw JSON snake_case key cleanups** (`has_lxx_text: false` → natural prose) in `20:1, 4–6` `exegetical_note` fields — totaling **`18` surgical content edits** across **`15` verses** (`8 OLV`, `6 ODV`, `4 note`), plus **`5` `auditor_model` stamps**.

| Ch | Verses | WLC Tokens | Pass 3 Edits (`OLV/ODV/note`) | `H3068` (`src/OAV/OLV/ODV`) | `LORD` | K/Q (`vv` / `pairs`) | Poetry / `\n` | ASCII `'`/`"` | Single `[...]` | `ODV` `shall`/contr. | Note `_`/`*` | Curly Bal | Ratios (`min–max`) | Audit (`err/warn`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`16`** | 10 | 123 | `3 / 0 / 0` | `0/0/0/0` | 0 | 1 / 1 | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `1.45–2.80` | **`0 / 0`** |
| **`17`** | 18 | 337 | `0 / 2 / 0` | `3/3/3/3` | 0 | 0 / 0 | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `1.17–3.25` | **`0 / 0`** |
| **`18`** | 28 | 405 | `1 / 1 / 0` | `6/6/6/6` | 0 | 4 / **5** | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `1.00–2.38` | **`0 / 0`** |
| **`19`** | 51 | 485 | `2 / 1 / 0` | `2/2/2/2` | 0 | 2 / 2 | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `0.86–2.57` | **`0 / 0`** |
| **`20`** | 9 | 172 | `2 / 2 / 4` | `1/1/1/1` | 0 | 1 / 1 | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `1.20–2.24` | **`0 / 0`** |
| **TOTAL** | **116** | **1,522** | **`8 / 6 / 4` (18)** | **`12/12/12/12`** | **`0`** | **`8 / 9`** | **`0 / 0`** | **`0`** | **`0`** | **`0 / 0`** | **`0 / 0`** | **100% pass** | **`[0.86, 3.25]`** | **`0 / 0`** |

---

## 2. Itemized Surgical Edits Applied (`18` Edits Across `15` Verses + `5` Stamps)

| # | Ref | Field | Severity | Before | After | WLC Source Rationale |
| :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | **`16:5`** | `OLV` | High | `eastward their inherited border ran from Ataroth-addar up to Upper Beth-horon,` | `on the east, their inherited border ran from Ataroth-addar up to Upper Beth-horon,` | `מִזְרָחָה` marks the *eastern starting side*, not direction of travel (Ataroth-addar → Upper Beth-horon runs westward). Preserves `Upper Beth-horon` (`H5945`). |
| 2 | **`16:6`** | `OLV` | High | `and extended westward. Starting from Michmethath...` | `and extended westward to the sea. Starting from Michmethath...` | WLC `הַיָּמָּה` (*seaward/westward*) finishes the southern border at the Mediterranean; removes abrupt clause clipping vs. `ODV`. |
| 3 | **`16:10`** | `OLV` | Medium | `...right down to this day, though pressed into forced labor.` | `...right down to this day, pressed into forced labor.` | WLC `וַיְהִי לְמַס־עֹבֵד` is sequential/result (*and became forced labor*), not concessive (*though*). |
| 4 | **`17:11`** | `ODV` | Medium | `...received Beth-shean, Ibleam, Dor, En-dor, Taanach, and Megiddo—along with their inhabitants and surrounding villages—` | `...received Beth-shean and Ibleam with their surrounding villages, as well as the inhabitants of Dor, En-dor, Taanach, and Megiddo with their surrounding villages—` | Preserves MT’s exact distinction: `יֹשְׁבֵי` (*inhabitants of*) governs only the last four enclaves (Dor, En-dor, Taanach, Megiddo), not Beth-shean or Ibleam. |
| 5 | **`17:14`** | `ODV` | Medium | `...because Yahweh has blessed us so abundantly!”` | `...because Yahweh has blessed us so abundantly up to now!”` | Restores WLC `עַד־כֹּה` (*until now*), which had been dropped in `ODV`. |
| 6 | **`18:13`** | `OLV` | High | `From there the line crossed southward to Luz, along the flank of Luz (that is, Bethel),` | `From there the line crossed to Luz, along the southern flank of Luz (that is, Bethel),` | WLC `אֶל־כֶּתֶף לוּזָה נֶגְבָּה` attaches *southward* to the **flank/slope** of Luz (keeping Bethel north of the border), matching `OAV` and `ODV`. |
| 7 | **`18:19`** | `ODV` | **CRITICAL** | `...ended at the northern bay of the Dead Sea, right where the Jordan River empties into it from the south.` | `...ended at the northern bay of the Dead Sea, at the southern end of the Jordan River.` | Fixes geographic inversion! The Jordan enters the Dead Sea from the **north**, not the south; WLC `אֶל־קְצֵה הַיַּרְדֵּן נֶגְבָּה` = *at the southern end of the Jordan*. |
| 8 | **`19:49`** | `OLV` | Minor | `...awarded an inheritance right in their midst to Joshua son of Nun.` | `...awarded an inheritance in their midst to Joshua son of Nun.` | WLC `נַחֲלָה` is concrete *inheritance* (town Timnath-serah in v. 50), not abstract legal *right*. |
| 9 | **`19:49`** | `ODV` | Minor | `...they granted an inheritance right among themselves to Joshua son of Nun.` | `...they granted an inheritance among themselves to Joshua son of Nun.` | Removes unbacked *right* to match concrete `נַחֲלָה` and `OLV`. |
| 10 | **`19:50`** | `OLV` | Minor | `Honoring Yahweh’s command, they granted him...` | `Following Yahweh’s command, they granted him...` | Tightens `עַל־פִּי יְהוָה` to exact `OLV` rendering used at `17:4` (*following Yahweh’s command*). |
| 11 | **`20:1`** | `note` | Hygiene | `(20:4–6, has_lxx_text: false — major Old Greek minus!)` | `(20:4–6, absent in Swete LXX — major Old Greek minus!)` | Removes raw JSON snake_case key from public-facing apparatus (`0` underscores remain across all 5 files). |
| 12 | **`20:3`** | `OLV` | High | `...who strikes down a person unintentionally, lacking forethought, may flee there;` | `...who strikes down a person unintentionally and unwittingly may flee there;` | WLC `בִּבְלִי־דָעַת` means *without knowledge / unwittingly*, not negligence (*lacking forethought*). |
| 13 | **`20:4`** | `note` | Hygiene | `(20:4–6; has_lxx_text: false)` | `(20:4–6; absent in Swete LXX)` | Removes raw JSON snake_case key from public-facing apparatus. |
| 14 | **`20:5`** | `ODV` | Medium | `...must not surrender the one who killed accidentally into his hand,` | `...must not surrender the manslayer into his hand,` | Aligns `ODV 20:5` terminology (`הָרֹצֵחַ`) cleanly with `ODV 20:6` (*the manslayer*). |
| 15 | **`20:5`** | `note` | Hygiene | `(20:4–6; has_lxx_text: false)` | `(20:4–6; absent in Swete LXX)` | Removes raw JSON snake_case key from public-facing apparatus. |
| 16 | **`20:6`** | `OLV` | High | `...and until the passing of the high priest serving during that era. Only then may the manslayer go home—returning to his own household inside the very city he fled.’ ”` | `...and until the death of the high priest serving in those days. Only then may the manslayer return to his own home and household—to the city from which he fled.’ ”` | Replaces euphemistic *passing* (`מוֹת` = death) and loose *era* (`בַּיָּמִים הָהֵם` = in those days); fixes ambiguous *very city he fled* → *city from which he fled* (`אֲשֶׁר־נָס מִשָּׁם`). |
| 17 | **`20:6`** | `note` | Hygiene | `(20:4–6; has_lxx_text: false)` | `(20:4–6; absent in Swete LXX)` | Removes raw JSON snake_case key from public-facing apparatus. |
| 18 | **`20:9`** | `ODV` | High | `...and avoid being executed by the avenger of blood before standing trial before the assembly.` | `...and avoid being killed by the avenger of blood before standing trial before the assembly.` | WLC `לָמוּת בְּיַד גֹּאֵל הַדָּם` denotes kin-group blood vengeance, not judicial state *execution*. |

---

## 3. Stage 1 Blind Flags Reconciled Without Edit (Confirmed Faithful / Documented Choices)

- **`16:1`** (`up to Bethel` vs. `toward Bethel`): Both accurately convey `בָּהָר בֵּית־אֵל` in distinct tier registers.
- **`16:2`** (Bethel vs. Luz vs. `18:13`): Literal MT (`מִבֵּית־אֵל לוּזָה`); documented in `16:2` note.
- **`17:1`** (`father of Gilead` vs. `ancestor of the Gileadites`): WLC `אֲבִי הַגִּלְעָד` carries the definite article, permitting either personal or gentilic/regional sense.
- **`17:4`** (`he assigned` vs. `Joshua obeyed... and gave`): `OLV` preserves MT’s ambiguous 3ms `וַיִּתֵּן`; `ODV` resolves contextually to Joshua.
- **`17:6`** (`remaining sons`): Literal MT `הַנּוֹתָרִים` (reusing the word from v. 2 for the complementary half-tribe branch).
- **`17:7`** (`ODV` `southern` border): Accurate dynamic geographical clarification of Manasseh’s shared southern line with Ephraim (documented in `17:7` note).
- **`17:9`** (`south of the brook`): Both `OLV` and `ODV` faithfully reflect WLC clause flow; enclave note preserved.
- **`17:14`** (`OLV` collective sg. `me / I` vs. `ODV` plural `us / We`): Intentional Hebrew concord preservation in `OLV` and natural English in `ODV`.
- **`18:15`** (`ODV` omits `westward`): Intentional, explicitly documented dynamic smoothing of the classic `יָמָּה` crux (`OAV`/`OLV` retain `westward`).
- **`18:18–19`** (`Arabah` / `Salt Sea` vs. `Jordan Rift Valley` / `Dead Sea`): Consistent tier register differentiation.
- **`19:1, 32`** (duplicate tribal formula in `OLV`, condensed in `ODV`): Literal MT preservation vs. dynamic concision.
- **`19:2–6, 15, 28/30, 35–38`** (town-list count discrepancies: `14 vs 13`, `5 vs 12`, repeated `Rehob`, `16 vs 19`): Authentic MT archival totals, transparently explained in `exegetical_note`.
- **`19:11`** (`east of Jokneam` vs. `facing Jokneam`): Both validly capture `עַל־פְּנֵי יָקְנְעָם`.
- **`19:13`** (`ODV` condenses `קֵדְמָה מִזְרָחָה` to `eastward`): Clean dynamic concision.
- **`19:34`** (`Judah at the Jordan on the east`): Literal MT crux (`וּבִיהוּדָה הַיַּרְדֵּן`), preserved and noted.
- **`19:47`** (`lost` / `could not hold on to`): Idiomatic rendering of `וַיֵּצֵא גְבוּל־בְּנֵי־דָן מֵהֶם`, matching `19:47` note.
- **`20:8`** (`east of Jericho` vs. `across from Jericho`): `ODV` cleanly renders `וּמֵעֵבֶר לְיַרְדֵּן יְרִיחוֹ מִזְרָחָה` without repeating `"east"`.

---

## 4. Final Hard-Lock & Publication Readiness Verification

- **Divine Name (`H3068`):** Strictly **`12 / 12 / 12 / 12`** (`ch_16`: 0, `ch_17`: 3, `ch_18`: 6, `ch_19`: 2, `ch_20`: 1); **`0` all-caps `LORD`**.
- **`16:5` `H5945` (`עֶלְיוֹן`):** Strictly **`Upper Beth-horon`** across all three tiers (`0` *Most High*).
- **All `8` *Ketiv/Qere* Verses (`9` Pairs):** `16:3, 18:12, 18:14, 18:19 [2×], 18:24, 19:22, 19:29, 20:8` verified following *Qere* in primary tiers and documenting both `Ketiv` and `Qere` in `exegetical_note`.
- **Prose, Quotes, Brackets, Apparatus & Ratios:** `116 / 116` `is_poetry: false`; `0` `\n`; `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes; **100% balanced curly quotes** (`export_bible.check_curly_balance` returned `[]` on every tier and notes field across all 5 chapters); `0` `shall` / contractions in `ODV`; **`0` underscores (`_`) and `0` asterisks (`*`)** in public `exegetical_note` fields; global word-count ratios **`[0.86, 3.25]`** (within `[0.85, 4.20]`).
- **`export_bible.audit_ot_chapter` Gate:** **`0 errors, 0 warnings`** on `JOS 16`, `17`, `18`, `19`, and `20`.
- **`auditor_model` Stamp:** Verified exact string `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` in all 5 JSON files (`ch_16.json`–`ch_20.json`).

## 5. Sign-Off
**Joshua 16–20 (`JOS 16–20`, 116 verses) PASS 3: COMPLETE — APPROVED FOR PUBLICATION.**
No out-of-scope files were modified.
