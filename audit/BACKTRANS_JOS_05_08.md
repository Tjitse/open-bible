# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — Joshua 5–8 (`JOS 5–8`)

- **Corpus:** Open Bible Clean-Room Old Testament — Book 6: Joshua (`JOS`), Batch 2 (`ch_05`–`ch_08`)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/JOS/brief_JOS.md`, `data/ot/glossary_historical.json`
- **Scope Audited:** **`103` verses** | **`1,872` WLC/OSHB Hebrew tokens** (`ch_05`: 15 vv / 288 tok; `ch_06`: 27 vv / 474 tok; `ch_07`: 26 vv / 494 tok; `ch_08`: 35 vv / 616 tok)
- **Pass Stage:** **Pass 3 FINAL SIGN-OFF** (Two-Stage Blind Back-Translation)
- **Stage 1 Blind Scratch File:** `<local-path>`
- **Stamped `auditor_model` (all 4 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Files Modified (Surgical Edits + Final Stamp Only):**
  - `json/ot/JOS/ch_05.json` (`1` note edit + stamp)
  - `json/ot/JOS/ch_06.json` (`1` `OLV` edit + stamp)
  - `json/ot/JOS/ch_07.json` (`2` `OLV` edits + stamp)
  - `json/ot/JOS/ch_08.json` (`2` `OLV` edits + `2` `ODV` edits + stamp)
- **Total Pass 3 Surgical Edits:** **`8` edits across `8` verses** (`5 OLV`, `2 ODV`, `1 exegetical_note`; `0 OAV`)
- **Boundary Integrity:** Zero edits to `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS/ch_01..04.json`, `JOS/ch_09..24.json`, `JDG`, `data/nt/`, or `translations/nt/`.

---

## 1. Executive Verdict & Final Automated Verification Gate

**FINAL SIGN-OFF — PASS (`0 errors, 0 warnings` across all 4 chapters via `export_bible.audit_ot_chapter`).**

All `103` verses of `JOS 5–8` were first reconstructed **completely blind** from `OLV` (`literary`) and `ODV` (`dynamic`) alone — with zero access to WLC Hebrew, `analytical` (`OAV`), `exegetical_note`, `brief_JOS.md`, `glossary_historical.json`, or prior Pass 2A/2B audit reports — and saved verbatim to `stage1_blind_jos_05_08.md`. Stage 2 then reconciled every blind flag against `data/ot/JOS/ch_05..08.json`, full translations, `brief_JOS.md`, `OT_JOS_05_08_fidelity_audit.md`, `OT_JOS_05_08_literary_audit.md`, and `glossary_historical.json`.

The Pass 2A/2B text proved remarkably resilient: the vast majority of Stage 1 flags resolved cleanly as intentional Masoretic fidelity, locked glossary phrasing, or accurately documented textual/syntactic features. Eight genuine blind catches (one pronoun collision, one register slip, one intra-chapter lexical shift, one unattested temporal word, one over-subordinating causal conjunction, one redundant collocation, one narrowed noun, and one temporal syntax note) were surgically repaired, all 4 chapters were stamped, and automated verification passed **100%**.

| Chapter | Verses | WLC Tokens | `OAV` (`YHWH`) | `OLV` (`Yahweh`) | `ODV` (`Yahweh`) | `LORD` | `is_poetry` / `\n` | Quote Stack (`OAV` / `OLV` / `ODV`) | ASCII Q | `[]` in `OLV`/`ODV` | MD in Notes | `ODV` `shall`/contr. | `auditor_model` Stamp | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_05`** | 15 | 288 | 8 | 8 | 8 | 0 | 0 / 0 | `6/6+0` \| `7/7+0` \| `7/7+0` (`ok`) | 0 | 0 | 0 | 0 / 0 | **YES** | **0 err / 0 warn** |
| **`ch_06`** | 27 | 474 | 16 | 16 | 16 | 0 | 0 / 0 | `7/7+1` \| `7/7+1` \| `7/7+1` (`ok`) | 0 | 0 | 0 | 0 / 0 | **YES** | **0 err / 0 warn** |
| **`ch_07`** | 26 | 494 | 14 *(13+1)* | 14 *(13+1)* | 14 *(13+1)* | 0 | 0 / 0 | `8/8+1` \| `8/8+1` \| `8/8+1` (`ok`) | 0 | 0 | 0 | 0 / 0 | **YES** | **0 err / 0 warn** |
| **`ch_08`** | 35 | 616 | 10 | 10 | 10 | 0 | 0 / 0 | `3/3+1` \| `3/3+1` \| `3/3+1` (`ok`) | 0 | 0 | 0 | 0 / 0 | **YES** | **0 err / 0 warn** |
| **TOTAL** | **103** | **1,872** | **48** | **48** | **48** | **0** | **0 / 0** | **100% stack-balanced** | **0** | **0** | **0** | **0 / 0** | **4 / 4** | **0 err / 0 warn** |

---

## 2. Hard Locks & Pass 2A/2B Invariants Verified

- **`H3068` (`47×`) + sole `H3069` (`7:7`) = `48 / 48 / 48` exact:** `OAV` `YHWH` (`48×`), `OLV`/`ODV` `Yahweh` (`48×`), zero all-caps `LORD`.
- **`7:7` compound `אֲדֹנָי יְהוִה` (`H136` + `H3069`):** `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`) — **verified**.
- **`H136` standalone:** `5:14` `my lord` (all 3 tiers) & `7:8` `Lord` (all 3 tiers) — **verified**.
- **All `8 / 8` *Ketiv/Qere* verses (`5:1, 6:5, 6:7, 6:9, 6:13, 7:21, 8:11, 8:16`):** Primary tiers follow *Qere* and every `exegetical_note` cites both `Ketiv` and `Qere` — **verified**.
- **`8:31, 34` cross-chapter harmonization:** `Scroll of the Law` locked in both `OLV` and `ODV` (matching `JOS 1:8`) — **verified**.
- **Prose lock:** `is_poetry: false` and `0` `\n` line breaks across all `103` verses — **verified**.

---

## 3. Itemized Pass 3 Surgical Edits Applied (`8` Edits Across `8` Verses)

| # | Ref | Field | Category | Before | After | Source Reconciliation & Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | **`JOS 5:12`** | `exegetical_note` | Apparatus precision (temporal syntax) | `...overrides homograph gloss ‘merchant.’ Pairs rare עָבוּר...` | `...overrides homograph gloss ‘merchant.’ Syntactically, מִמָּחֳרָת בְּאָכְלָם (‘on the morrow, as/when they ate,’ preserved literally in OAV) is read either as resuming Nisan 15 from v. 11 or sequentially as Nisan 16 (‘the day after they ate,’ reflected in OLV/ODV). Pairs rare עָבוּר...` | Blind Stage 1 flagged Nisan 15 vs. Nisan 16 nuance; documents the exact Hebrew infinitive construct `בְּאָכְלָם` transparently without introducing echo-prone wording into `OLV`/`ODV`. |
| 2 | **`JOS 6:24`** | `literary` (`OLV`) | Semantic precision (`כָּל־אֲשֶׁר־בָּהּ`) | `...the city and all that remained within it;` | `...the city and all that was within it;` | Removes unattested temporal nuance `remained`; matches Hebrew `כָּל־אֲשֶׁר־בָּהּ` literally while staying distinct from `ODV` (`everything in it`). |
| 3 | **`JOS 7:11`** | `literary` (`OLV`) | Register & verb fidelity (`שָׂמוּ`, H7760) | `...resorted to deceit, and stashed it with their own goods.` | `...resorted to deceit, and placed it among their own goods.` | Replaces colloquial `stashed` (flagged blindly as off-register for `OLV`) with exact, dignified `placed` matching Hebrew `שָׂמוּ` (*put/placed*). |
| 4 | **`JOS 7:24`** | `literary` (`OLV`) | Intra-chapter lexical consistency | `...together with the silver, the mantle, and the bar of gold,` | `...together with the silver, the mantle, and the wedge of gold,` | Harmonizes `לְשׁוֹן זָהָב` in `OLV` back to `wedge of gold`, matching `7:21` `OLV` (`a wedge of gold`) three verses earlier. |
| 5 | **`JOS 8:20`** | `dynamic` (`ODV`) | Clause coordination (`וְהָעָם`) | `...in any direction, because the Israelites who had been fleeing toward the wilderness suddenly wheeled around on their pursuers.` | `...in any direction, and the Israelites who had been fleeing toward the wilderness wheeled around on their pursuers.` | Restores Hebrew paratactic `waw` coordination (avoiding false exclusive causation — both the burning city behind and the turning army ahead cut off Ai’s escape) and trims unattested `suddenly`. |
| 6 | **`JOS 8:22`** | `dynamic` (`ODV`) | Collocation & verb fidelity (`הִשְׁאִיר`) | `...until not a single survivor or fugitive escaped.` | `...until not a single survivor or fugitive was left.` | Eliminates redundant `fugitive escaped` phrasing caught blindly in Stage 1 and aligns cleanly with Hebrew `הִשְׁאִיר` (*left/remained*). |
| 7 | **`JOS 8:31`** | `literary` (`OLV`) | Lexical fidelity (`בַּרְזֶל`) | `...whole, unhewn stones untouched by any iron blade.` | `...whole, unhewn stones untouched by iron.` | Avoids narrowing stone-dressing tools to `blade`; mirrors Hebrew `בַּרְזֶל` (*iron*) crisply and stays distinct from `ODV` (`iron tool`). |
| 8 | **`JOS 8:32`** | `literary` (`OLV`) | Referent disambiguation (`וַיִּכְתָּב` vs. `כָּתַב`) | `There, in the presence of the sons of Israel, he inscribed upon the stones a duplicate of Moses’s law—the very law he had written.` | `There, in the presence of the sons of Israel, Joshua inscribed upon the stones a duplicate of Moses’s law—the very law he had written.` | Eliminates the double-`he` referent collision caught blindly in Stage 1 (first `he` = Joshua, second `he` = Moses), harmonizing cleanly with `ODV` and `8:32` `exegetical_note`. |

---

## 4. Stage 1 Blind Flags Adjudicated as Verified-Clean (No Edit Needed)

| Ref(s) | Stage 1 Blind Flag | Stage 2 Resolution |
| :---: | :--- | :--- |
| **`5:1`** | `ODV` `Mediterranean coast`; 3pl `they crossed over` | Clean dynamic gloss for `עַל־הַיָּם`; 3pl matches Masoretic *Qere* `עָבְרָם` (1cp *Ketiv* `עברנו` noted). |
| **`5:4, 5:5`** | Apposition & gender narrowing in `ODV` | Faithful dynamic summary; `OAV`/`OLV` retain exact `all the people` / `those born` structure. |
| **`5:6`** | Sudden 1cp `to give to us` | **Exact MT `לָנוּ`** — faithfully preserved across all 3 tiers. |
| **`5:7`** | Ambiguous `he` in `whom he had raised up` | **Exact MT implicit 3ms subject** referring to Yahweh in v. 6 (explicitly documented in `5:7` `exegetical_note`, zero added divine name). |
| **`5:11, 5:13`** | `ODV` compression of `that very day`; `OLV` `Once,` | Natural tier differentiation; `OAV`/`OLV` preserve `that very day`, narrative cadence clean. |
| **`5:14`** | `my lord` lowercase; `ODV` `in reverence` | Exact `H136` `אֲדֹנִי`; Pass 2A trimmed `OLV` strictly to `bowed down,`. |
| **`5:15`** | `OLV` sg. `sandal/foot` vs. `ODV` pl. `sandals/feet` | **Intentional & documented**: MT is singular (`נַעַלְךָ`/`רַגְלֶךָ`, preserved in `OAV`/`OLV`); `ODV` smooths to natural English plural (documented in `5:15` note). |
| **`6:4, 6:6, 6:17`** | `ram’s horns`, `ark of the covenant` vs. `of Yahweh`, `we sent` | All faithful to exact WLC lemmas and persons (`שֹׁפְרוֹת הַיּוֹבְלִים`, `אֲרוֹן הַבְּרִית`, `שָׁלָחְנוּ`). |
| **`6:5, 6:7, 6:9, 6:13`** | K/Q & infinitive-absolute syntax | All 4 follow Masoretic *Qere* strictly and document both `Ketiv`/`Qere`. |
| **`6:18`** | `OLV` `lest when you devote them`; `ODV` `irrevocably devoted to God` | `OLV` faithfully reflects MT circumstantial `פֶּן־תַּחֲרִימוּ` (crux vs. LXX `תַּחְמְדוּ` noted); `ODV` matches **locked `glossary_historical.json` `H2764`** (`thing irrevocably devoted to God`). |
| **`6:20, 6:26`** | Subject of horn-blowing; `וַיַּשְׁבַּע` (`adjured`) | Impersonal 3pl `וַיִּתְקְעוּ` clearly refers to priests; Hiphil `שׁבע` with elliptical object legitimately renders `uttered this binding oath`. |
| **`7:1, 7:12`** | `ODV` `irrevocably devoted to God` | **Locked `glossary_historical.json` `H2764`** dynamic rendering (not an unauthorized `Elohim` insertion). |
| **`7:7, 7:8`** | Compound `Lord Yahweh` / `Sovereign Yahweh`; `O Lord` | Exact `H136`+`H3069` (`7:7`) and `H994`+`H136` (`7:8`) locks. |
| **`7:13–7:15`** | Quote-nesting check across `7:13–15` | **Confirmed 100% stack-balanced!** `7:10` opens `“` (Yahweh→Joshua); `7:13` opens `‘` (Joshua→Israel) and opens/closes `“…”` (Yahweh’s oracle); `7:14–15` continue Joshua’s speech in 3rd-person `Yahweh`; `7:15` closes `’ ”`. Zero error. |
| **`7:17, 7:19, 7:22, 7:25`** | `laggvarim` vs. `family heads`; `todah`; fem. sg. `it`; double stoning | All faithful to MT and thoroughly documented in `exegetical_note` (`7:25` preserves exact MT `stoned him` → `burned them` → `pelted them with stones`). |
| **`8:3, 8:11, 8:13, 8:16`** | `30,000` vs. `5,000`; K/Q `him`/`them`; `went down` & `rear guard`; K/Q `in Ai` | Non-harmonized MT fidelity preserved; K/Q `8:11` & `8:16` follow *Qere* with both variants documented; `8:13` missing-LXX & `4QJoshᵃ` noted. |
| **`8:26, 8:33, 8:34`** | Passive/active `devoted`; `flanked by`; sg./pl. `blessing(s) and curse(s)` | All verified faithful to WLC and documented cleanly (`8:26` missing-LXX; `8:33–34` relocated to Swete LXX `9:6–7`; `8:34` extant in `4QJoshᵃ`). |

---

## 5. Final Sign-Off Confirmation

**`JOS 5–8` (`ch_05.json`–`ch_08.json`, `103` verses, `1,872` tokens) is hereby SIGNED OFF as Pass 3 Complete:**
- Stage 1 strictly blind back-translation saved to `stage1_blind_jos_05_08.md`.
- Stage 2 source reconciliation applied `8` surgical fixes across `8` verses; `0` regressions introduced.
- Exact `auditor_model` stamped on all 4 files (`"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`).
- `export_bible.audit_ot_chapter` returns **`0 errors, 0 warnings`** on all 4 chapters.
- All divine name, `H3069`, `H136`, *Ketiv/Qere*, `Scroll of the Law`, prose, quote-balance, ASCII-quote, markdown-hygiene, and `ODV` style invariants pass **100%**.
