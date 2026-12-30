# Pass 3 — Two-Stage Blind Back-Translation & Final Sign-Off Audit: Deuteronomy 27 (`DEU 27`)

- **Target:** `json/ot/DEU/ch_27.json` (1 chapter, 26 prose verses, 326 WLC tokens, 4 pericopes)
- **Stage 1 Blind Scratch File:** `<local-path>` (strictly `OLV` + `ODV` only — zero Hebrew, `OAV`, notes, briefs, or prior audit reports read during Stage 1)
- **Prior Baselines:** `OT_DEU_27_fidelity_audit.md` (Pass 2A PASS), `OT_DEU_27_literary_audit.md` (Pass 2B PASS)
- **Governance:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/DEU/brief_27_34.md` (`DEU 27`), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched)
- **Final `auditor_model` Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Pass Status:** **FINAL SIGN-OFF PASS** — `3` surgical tier edits across `3` verses (`2` `OLV` + `1` `ODV`) + `auditor_model` stamp; `export_bible.audit_ot_chapter('DEU', 27, src, tr)` = **`0 errors, 0 warnings`**.

---

## 1. Automated Verification & Hard-Lock Gate Summary

| Gate | Expected (`CHARTER.md` v2.0 / Pass 2A–2B) | Verified Post-Edit Result | Status |
| :--- | :--- | :--- | :---: |
| `export_bible.audit_ot_chapter('DEU', 27, src, tr)` | `0` errors, `0` warnings | **`0` errors, `0` warnings** | PASS |
| `auditor_model` stamp | Exact Pass 3 committee stamp | Exact match (`True`) | PASS |
| Verse / token count | `26` vv / `326` tokens | `26` vv / `326` tokens | PASS |
| Poetry / newline lock | `is_poetry: false` on all 26 vv, `0` `\n` | `is_poetry: []`, `newlines: []` | PASS |
| `H3068` (`יהוה`) exact count | `10×` (`vv. 2, 3 [2×], 5, 6 [2×], 7, 9, 10, 15`) | `OAV=10 YHWH`, `OLV=10 Yahweh`, `ODV=10 Yahweh`, `0` `LORD`, `0` per-verse mismatches | PASS |
| `27:4` MT location lock | `on Mount Ebal` in all 3 tiers | `True` (all 3 tiers) | PASS |
| `27:4` anti-forgery & lacuna exclusion | Zero forged/lacunose MSS (`F.154`, `APU 4`, etc.) | `0` hits across all 26 `exegetical_note` fields | PASS |
| `27:13` lock | `for the curse` in all 3 tiers | `True` (all 3 tiers) | PASS |
| `27:15` lock | `craftsman’s hands` (`OLV`/`ODV`) | `True` / `True` | PASS |
| `27:26` MT lock | Absent `all` before `the words` (all 3 tiers) | `True` (absent across all 3 tiers) | PASS |
| Single brackets `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| Straight ASCII quotes (`'`/`"`) & stray `*`/`_` | `0` | `0` | PASS |
| Balanced curly quotes (`check_curly_balance`) | `[]` across all tiers & all 26 notes | `analytical: []`, `literary: []`, `dynamic: []`, notes: `[]` | PASS |
| `ODV` `\bshall\b` & contractions | `0` | `shall: []`, contractions: `0` (only possessives `father’s`, `mother’s`) | PASS |
| Doubled adjacent words | `0` | `[]` | PASS |
| Word-ratio bounds (`0.85–4.20`) | All 78 tier-verse ratios inside bounds | min **`1.14`** (`27:11` `OLV`, `8/7`), max **`3.25`** (`27:7` `OAV`, `26/8`), `oob=[]` | PASS |

---

## 2. Stage 1 Blind Back-Translation Flag Reconciliation

Every flag raised blindly in Stage 1 (prior to seeing Hebrew WLC, `OAV`, notes, briefs, or Pass 2A/2B audits) was reconciled against `data/ot/DEU/ch_27.json` (WLC/OSHB + Swete LXX) and `glossary_pentateuch.json`.

| Verse | Stage 1 Blind Flag | WLC / LXX / Glossary Reconciliation | Disposition |
| :---: | :--- | :--- | :---: |
| **`27:1`** | Plural subject (`Moses and the elders`) → 1sg `I charge you`; `ODV` `Make sure you keep` | Authentic MT: `וַיְצַו מֹשֶׁה וְזִקְנֵי יִשְׂרָאֵל ... אֲשֶׁר אָנֹכִי מְצַוֶּה אֶתְכֶם`. Emphatic `ODV` matches Qal inf. abs. `שָׁמֹר`. | Keep (verified) |
| **`27:2`** | Mid-verse pl.→sg. shift; `OLV` `for yourself` vs. `ODV` omitted; `lime plaster` | Authentic Deuteronomic *Numeruswechsel* (`תַּעַבְרוּ` → `אֱלֹהֶיךָ` / `לָךְ`). `שִׂיד` (`H7875`) = `lime plaster`. | Keep (verified) |
| **`27:3`** | Fronted `When you cross over ... so that you may enter`; `every word` vs. `all the words` | MT `בְּעָבְרֶךָ לְמַעַן אֲשֶׁר תָּבֹא` preserves the same sequence; Pass 2B fronting breaks ESV 14-word echo cleanly. | Keep (verified) |
| **`27:4`** | **`OLV` awkward preposition `these stones of which I charge you today`**; `ODV` `exactly` | MT `אֶת־הָאֲבָנִים הָאֵלֶּה אֲשֶׁר אָנֹכִי מְצַוֶּה אֶתְכֶם`. English `charge` takes `about/concerning`, not `of` for the topic of command. | **FIXED (`OLV` → `about which`)** |
| **`27:5`** | `ODV` collapses double-`altar` apposition; adds `tool to shape` | Dynamic clarification matching Exod 20:25 altar law without distorting `לֹא־תָנִיף עֲלֵיהֶם בַּרְזֶל`; `OLV` retains apposition & `wield`. | Keep (verified) |
| **`27:6`** | `OLV` hendiadys `whole, unhewn stones` for single adj. `שְׁלֵמוֹת` | Preserves intentional acoustic/thematic `whole` (`שְׁלֵמוֹת`) ↔ `שְׁלָמִים` (`v. 7`) link while keeping architectural sense clear. | Keep (verified) |
| **`27:7`** | Implied `them` in `eat them there`; `peace` vs. `fellowship offerings` | `CHARTER.md` forbids `[...]` in `OLV`/`ODV`; `H8002` glossary locks `OLV` `peace offering` / `ODV` `fellowship offering`. | Keep (verified) |
| **`27:8`** | `ODV` `so that it is completely clear` & `Record` (vs. `v. 3` `write`) | Acceptable dynamic rendering of double inf. abs. `בַּאֵר הֵיטֵב` and monumental stone inscription `כָּתַב`. | Keep (verified) |
| **`27:9`** | Hapax `הַסְכֵּת`; `OLV` `a people` vs. `ODV` `the people` | `H5535` hapax rendered accurately (`Keep still` / `Be silent`); `לְעָם` indefinite preserved in `OLV`, natural English in `ODV`. | Keep (verified) |
| **`27:10`** | **`ODV` omits `his` before `commands and statutes`**; defective plural `מִצְוֺתָו` | MT has explicit 3ms suffixes on both nouns (`מִצְוֺתָו וְאֶת־חֻקָּיו`). Restoring `his` with `, which I am issuing` preserves both suffixes cleanly. | **FIXED (`ODV` → `his commands and statutes, which`)** |
| **`27:11`** | No flags | Exact match to `וַיְצַו מֹשֶׁה אֶת־הָעָם בַּיּוֹם הַהוּא לֵאמֹר`. | Keep (verified) |
| **`27:12–13`** | Tribe order & count; `to bless` vs. `for the curse`; `ODV` supplies `tribes` | Exact 6+6 tribal order match vs. MT. `עַל־הַקְּלָלָה` locked as `for the curse` across all 3 tiers. | Keep (verified) |
| **`27:14`** | `OLV` `every man of Israel` vs. `ODV` `all the people of Israel` | Exact literal (`OLV`) vs. faithful collective idiom (`ODV`) for `כָּל־אִישׁ יִשְׂרָאֵל`. | Keep (verified) |
| **`27:15`** | Blind guess: MT switches `וְעָנוּ ... וְאָמְרוּ` (`v. 15`) → `וְאָמַר` (`vv. 16–26`); `carved or cast metal image` | Confirmed in MT! `OLV` mirrors the exact shift (`shall answer, saying` vs. `shall respond`). `ODV` clarifies `carved idol or a cast metal image`. `craftsman’s hands` lock intact. | Keep (verified) |
| **`27:16`** | `shall respond` / `will reply` for `וְאָמַר` | Context is antiphonal call-and-response (`vv. 15–26`); Pass 2B clean-room refrain breaks verbatim ESV/NRSV echo. | Keep (verified) |
| **`27:17`** | `OLV` `boundary stone` vs. `ODV` `boundary marker`; `moves back` | Accurate for `מַסִּיג גְּבוּל` (`H5253` *move back/displace* + `H1366`). | Keep (verified) |
| **`27:18`** | `OLV` `astray upon the way`; `ODV` `sends ... off the road` | Elevated literalism for `מַשְׁגֶּה עִוֵּר בַּדָּרֶךְ`; Pass 2B clean-room wording avoids 18-word NRSV/ESV echo. | Keep (verified) |
| **`27:19`** | Glossary check `גֵּר` (`sojourner` / `resident alien`); `and` vs. `or` | Exact match to `glossary_pentateuch.json` (`H1616` & `H4941`). Legal disjunctive `or` acceptable in `ODV`. | Keep (verified) |
| **`27:20`** | `OLV` `robe` implied; `ODV` `violated his father’s marriage bed` | Faithful rendering of `גִלָּה כְּנַף אָבִיו` idiom (cf. `Deut 23:1`; `Ruth 3:9`). | Keep (verified) |
| **`27:21`** | `ODV` `has sex with any animal` breaks `sleeps with` series | Natural, unambiguous English for bestiality (`שֹׁכֵב עִם־כָּל־בְּהֵמָה`); breaks 10-word NIV echo. | Keep (verified) |
| **`27:22–23`** | No flags | Faithful to MT single curse at `v. 23` (vs. LXX extra 13th curse) and `v. 22` `sister` (vs. LXX `aunt`). | Keep (verified) |
| **`27:24`** | Lethal sense (`strikes down` / `fatally strikes`) for `מַכֵּה` | Supported by `H5221` legal homicide usage (`Exod 21:12`; `Deut 19:11`) and `v. 25` parallel (`לְהַכּוֹת נֶפֶשׁ`). | Keep (verified) |
| **`27:25`** | **`OLV` awkward genitive `to strike down a life of innocent blood`** | MT `נֶפֶשׁ דָּם נָקִי` is appositional (*a life, innocent blood*), NOT a construct chain. Em-dash restores exact MT apposition and eliminates the awkward parse while keeping every concrete Hebrew word. | **FIXED (`OLV` → `a life—innocent blood`)** |
| **`27:26`** | Confirm MT absence of `all`; `ODV` `by living them out` | Confirmed absent across all 3 tiers (`MT` vs. `SP`/`LXX`/`Gal 3:10`). `by living them out` is crisp, natural contemporary English. | Keep (verified) |

---

## 3. Itemized Surgical Edits Applied (`3` Tier Edits + `auditor_model` Stamp)

| Location | Field | Before | After | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Header** | `auditor_model` | `""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Required Pass 3 final sign-off stamp. |
| **`27:4`** | `literary` | `So when you have crossed the Jordan, you shall erect on Mount Ebal these stones of which I charge you today, and you shall coat them with lime plaster.` | `So when you have crossed the Jordan, you shall erect on Mount Ebal these stones about which I charge you today, and you shall coat them with lime plaster.` | Blind-read fix: replaces unidiomatic `of which I charge you` with grammatical `about which I charge you`; preserves `on Mount Ebal`, `erect`, and `charge` links. |
| **`27:10`** | `dynamic` | `So listen to and obey Yahweh your God, putting into practice the commands and statutes I am issuing to you today.”` | `So listen to and obey Yahweh your God, putting into practice his commands and statutes, which I am issuing to you today.”` | Blind-read fix: restores both MT 3ms possessive suffixes (`מִצְוֺתָו` / `חֻקָּיו`) dropped in `ODV` with clean, natural English syntax. |
| **`27:25`** | `literary` | `‘Cursed be the one who accepts a bribe to strike down a life of innocent blood.’ And all the people shall respond, ‘Amen.’` | `‘Cursed be the one who accepts a bribe to strike down a life—innocent blood.’ And all the people shall respond, ‘Amen.’` | Blind-read fix: resolves awkward genitive parse (`a life of innocent blood`) and restores exact MT appositional grammar (`נֶפֶשׁ דָּם נָקִי`) using house-style em-dash (matching `vv. 3, 15, 22`). |

---

## 4. Scope Confirmation & Final Status
- **Modified:** `json/ot/DEU/ch_27.json` (only).
- **Created:**
  - `<local-path>`
  - `audit/BACKTRANS_DEU_27.md`
- **Untouched:** `glossary_pentateuch.json`, `GEN–NUM`, `DEU/ch_01..26.json`, `DEU/ch_28..34.json`, `data/nt/`, `translations/nt/`, `data/ot/DEU/ch_27.json`.
- **Final Verdict:** **Deuteronomy 27 (`DEU 27`) is SIGNED OFF and cleared for publication.**
