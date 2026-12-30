# Pass 2A — Fidelity & Lexical Audit Report: 1 Kings (`1KI`) Chapters 1–3

- **Scope:** `1KI 1–3` (`127` prose verses: `ch 1` = `53`, `ch 2` = `46`, `ch 3` = `28`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/1KI/brief_1KI.md`, `data/ot/glossary_historical.json`
- **Base & Witness Sources:** WLC/MT (`data/ot/1KI/ch_01..03.json`), Swete LXX (`3 Kingdoms`, Codex Vaticanus `[B]`), verified Qumran bounds (*DJD III*)
- **`auditor_model` Status:** Left `""` across all three chapters (reserved for Pass 3 final stamp)

---

## 1. Hard-Lock Verification Matrix

| Lock | Ch 1 | Ch 2 | Ch 3 | Total | Status |
|---|---:|---:|---:|---:|:---:|
| Verses (`is_poetry: false`, `0` `\n`) | 53 | 46 | 28 | **127** | PASS |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`, `0` `LORD`) | 6 | 17 | 5 | **28** | PASS |
| `H3069` (`2:26` `Lord YHWH` / `the Lord Yahweh` / `Sovereign Yahweh`) | 0 | 1 | 0 | **1** | PASS |
| `H430` (`ʾĕlōhîm`) | 5 | 2 | 4 | **11** | PASS |
| `H136` (`ʾădōnāy`) | 0 | 1 | 2 | **3** | PASS |
| `H7585` (`שְׁאוֹל` → `Sheol` in all 3 tiers, `0` `hell`/`grave`) | 0 | 2 (`2:6, 9`) | 0 | **2** | PASS |
| Masoretic *Ketiv/Qere* (primary follows *Qere*; both documented) | 3 (`1:27, 37, 47`) | 1 (`2:24`) | 0 | **4/4** | PASS |
| `5QKgs` (`5Q2`, *DJD III*: `1:1, 16–17, 27–37` only) | Verified | `0` | `0` | Bounded | PASS |
| `6QpapKgs` (`6Q4`, *DJD III*: `3:12–14` only) | `0` | `0` | Verified | Bounded | PASS |
| `4Q54` (`4QKgs`) forbidden in `1KI 1–3` | `0` | `0` | `0` | `0` | PASS |
| Swete `LXX-B` miscellanies (`2:35a–o`, `2:46a–l`) & `3:1` in `2:35c` | Aligned (`53/53`) | Aligned (`46/46`) | `27/28` (`3:1` in `2:35c`) | Verified | PASS |
| Balanced curly quotes, `0` ASCII quotes, `0` stray `*`/`_`, `0` `[...]` in `OLV`/`ODV`, `0` doubled words | PASS | PASS | PASS | **PASS** | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **(0, 0)** | PASS |

---

## 2. Itemized Main-Tier Surgical Edits (`16` edits across `12` verses)

| Ref | Tier | Rationale | Edit Summary |
|---|---|---|---|
| `1:2` | `OAV` | Lexical precision on `סֹכֶנֶת` | `[nurse]` → `[caregiver]` (avoids confusion with wet-nurse `מֵינֶקֶת`) |
| `1:2` | `ODV` | 1cs suffix fidelity on `לַאדֹנִי` | `for our lord the king` → `for my lord the king` |
| `1:4` | `OAV` | Lexical precision on `סֹכֶנֶת` | `[nurse]` → `[caregiver]` |
| `1:39` | `ODV` | Remove unattested modifier (`קֶרֶן הַשֶּׁמֶן`) | `horn of sacred oil` → `horn of oil` |
| `2:3` | `OLV` | Closer lexical match on `מִשְׁפָּטָיו` & `תּוֹרַת מֹשֶׁה`; fresher cadence | `ordinances` → `judgments`; `law of Moses` → `Law of Moses`; `prosper` → `succeed` |
| `2:5` | `OLV` | Remove NRSV paraphrase echo; match MT `דְּמֵי־מִלְחָמָה בְּשָׁלֹם` & sg. `וּבְנַעֲלוֹ` | `murdered, avenging in peacetime blood shed in war, ... sandals` → `slew, shedding the blood of war in peacetime ... sandal` |
| `2:5` | `ODV` | Distinguish MT `דְּמֵי מִלְחָמָה` from `2:31` `דְּמֵי חִנָּם`; match sg. `וּבְנַעֲלוֹ` | `sandals ... with innocent blood` → `sandal ... with that wartime blood` |
| `2:6` | `OAV` | Hiphil causative fidelity on `וְלֹא־תוֹרֵד` (matches `2:9` `וְהוֹרַדְתָּ`) | `let his gray-head go-down` → `bring-down his gray-head` |
| `2:6` | `OLV` | Hiphil causative fidelity & parallelism with `2:9` | `do not let his gray head go down` → `do not bring his gray head down` |
| `2:26` | `OLV` | Exact temporal fidelity on `וּבַיּוֹם הַזֶּה` | `at this time` → `today` |
| `2:29` | `ODV` | Remove LXX/`2:28` conflation (`MT`: `וְהִנֵּה אֵצֶל הַמִּזְבֵּחַ`) | `was clinging right beside the altar` → `was right there beside the altar` |
| `2:39` | `OLV` | Lexical accuracy on runaway `עֲבָדִים` (matching `OAV`/`ODV`) | `servants` → `slaves` (×2) |
| `2:40` | `OLV` | Lexical accuracy on runaway `עֲבָדִים` (matching `OAV`/`ODV`) | `servants` → `slaves` (×2) |
| `3:6` | `ODV` | Restore omitted prepositional phrase `עִמָּךְ` | Added `toward you` after `integrity of heart` |
| `3:26` | `OLV` | Clean-room originality (avoid ESV echo `her heart yearned`) | `her heart yearned with compassion for her son` → `her deep compassion was stirred for her son` |
| `3:27` | `ODV` | Remove minor unattested modifier (`MT`: `הִיא אִמּוֹ`) | `his true mother` → `his mother` |

---

## 3. Public-Note Hygiene & Grammatical Fixes (`93` notes cleaned + `2` residual cleanups)

1. **Grammar fix at `1:1`:** Corrected `Opening waw-consecutive-style circumstantial clause` → `Opening disjunctive-waw circumstantial clause` for `וְהַמֶּלֶךְ דָּוִד זָקֵן`.
2. **Removed internal/raw tags across all 127 notes:** Eliminated every occurrence of `AUDIT`, `Sp2fs`, `HR/Sp1cp`, `JSON`, `HARD LOCK`, `STRICT DSS BOUNDS`, `CRITICAL OSHB`, `OSHB MORPHOLOGY`, `token N`, `WLC paragraph start`, `locked lemma`, and repetitive `Strictly overrides OSHB …` pipeline boilerplate (`87` notes previously mentioned `OSHB`), plus expanded shorthand grammar tags (`2fs`, `2ms`, `3ms`, `3fs`, `1cs`, `1cp`, `2mp`) to plain English prose.
3. **Preserved genuine scholarly substance:** Retained every verified homograph distinction (`עָצַב` I/II at `1:6`, `חָלַל` I/II at `1:40`, `חֶסֶד` I/II at `2:7` & `3:6`, `עָנָה` II/III at `2:26`, `מִדְבָּר` I/II at `2:34`, `עָנָה` I at `1:28`), morphological note (including `2:20` `מֵאִתָּךְ` pausal 2ms!), `2:32` `מִמֶּנּוּ` (3ms vs. 1cp), every K/Q explanation, every Swete `LXX-B` citation (all verified present or explicitly noted as absent in `lxx_text`), and exact DSS scroll bounds.
4. **Additional observation for Pass 0/editorial note (outside `ch_01..03.json`):** `2:20.7` (`מֵאִתָּךְ`, Bathsheba to Solomon, paired with 2ms jussive `אַל־תָּשֶׁב`) is an additional pausal 2ms suffix tagged `Sp2fs` in OSHB beyond the `22` listed in `brief_1KI.md` (not modified in `brief_1KI.md` per task scope).

---

## 4. Final Verification Output

- `export_bible.audit_ot_chapter` on `1KI 1–3`:
  - `1 ([], [])`
  - `2 ([], [])`
  - `3 ([], [])`
- `final_verify_1_3.py`: `0` hard-lock errors, `0` raw-tag leaks, `0` paren/bracket/quote imbalances, `0` dangling fragments (`1` benign English substring hit: `"automatically"` in `1:20`), `auditor_model == ""` on all three chapters.
