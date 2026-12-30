# Pass 2A Fidelity Audit — Book of Joel (`JOL 1–4`)

**Auditor Role:** Pass 2A Fidelity Auditor (adversarial check against WLC/OSHB, BDB, and Swete `LXX-B` CSVs)  
**Scope:** Entire book of Joel (`4` chapters · `73` verses · `957` WLC/OSHB tokens)  
**Pass 3 Handoff:** `auditor_model` intentionally left `""` across `ch_01.json`–`ch_04.json`  
**Files Edited:** `translations/ot/JOL/ch_03.json` (`1` edit), `translations/ot/JOL/ch_04.json` (`5` edits) — `data/ot/` untouched

---

## 1. Automated Gate Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOL", 1..4, src, tr)` | `([], [])` on all `4` chapters |
| `verify_minor_prophets.verify_book("JOL")` | **`0` non-auditor issues, `0` warnings, `0` info** (`issues`: only the `4` intentional `missing auditor_model` flags) |
| `H3068` (`יהוה`) exact parity | **`33/33/33/33`** (`OAV`=`YHWH`, `OLV`=`Yahweh`, `ODV`=`Yahweh`; `0` `LORD`) |
| `H3069` / `H3050` / `H136` / `H7585` | `0 / 0 / 0 / 0` (`H430` = `11`) |
| Masoretic *Ketiv/Qere* | `1/1` (`4:1`: *Ketiv* `אשוב` / *Qere* `אָשִׁיב`; primary tiers follow *Qere*, note documents *Ketiv*) |
| Prose vs. Poetry & `\n` parity | `1:1` prose (`is_poetry: false`, `0` `\n`); `72` poetic vv (`is_poetry: true`, exact `\n` parity across `OAV`/`OLV`/`ODV`) |
| Word-ratio bounds (`0.85 <= ratio <= 4.2`) | **`100%` pass** (`0` outliers) |
| `[EV ...]` versification tags | **`26/26` present** (`3:1–5` → `[EV 2:28–32]`; `4:1–21` → `[EV 3:1–21]`) |
| Hygiene (all tiers + notes) | `0` ASCII quotes, `0` unbalanced quotes (multi-verse quote opens `2:19`, closes `2:20` across all 3 tiers), `0` `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`), `0` prohibited/commercial references |

---

## 2. Hard Locks & Key Cruces Verified

- **`יוֹם יְהוָה` (`5×`):** Verified in `1:15`, `2:1`, `2:11`, `3:4 [EV 2:31]`, and `4:14 [EV 3:14]` (`day of YHWH` in `OAV`, `Day of Yahweh` in `OLV`/`ODV`).
- **`1:4` & `2:25` locust catalogue:** Locked consistently across all three tiers (`גָּזָם` *shearing locust*, `אַרְבֶּה` *swarming locust*, `יֶלֶק` *leaping locust*, `חָסִיל` *consuming locust*) in exact rotated order.
- **`2:12–13`:** `נְאֻם־יְהוָה` (sole `H5002` in `JOL`), `חֶסֶד` (sole `H2617` in `JOL`), `Exod 34:6` inversion (`חַנּוּן וְרַחוּם`), and `Jonah 4:2` parallel verified against WLC.
- **`2:23`:** `הַמּוֹרֶה לִצְדָקָה` (sole `H6666` in `JOL`) anchored on autumn rain in all 3 tiers; note covers homonymous ‘teacher of righteousness’ tradition and Swete `Joe.2:23` `τὰ βρώματα εἰς δικαιοσύνην`.
- **`3:1–5 [EV 2:28–32]`:** Fresh phrasing across all 3 tiers (`כָּל־בָּשָׂר`, `יִקְרָא בְּשֵׁם יְהוָה`); `Acts 2:17–21` & `Rom 10:13` notes verified against Swete `Joe.2:28–32`.
- **`4:10 [EV 3:10]`:** Reversal of `Isa 2:4` / `Mic 4:3` (`רְמָחִים` vs. `חֲנִיתוֹת`) verified against WLC.
- **`4:14 [EV 3:14]`:** `עֵמֶק הֶחָרוּץ` (*Valley of Decision / Verdict*) and threshing-sledge wordplay verified against WLC and Swete `Joe.3:14`.
- **`4:21 [EV 3:21]`:** `וְנִקֵּיתִי דָּמָם לֹא־נִקֵּיתִי` crux flagged transparently with all three scholarly readings and Swete `Joe.3:21` (tightened below).

---

## 3. Swete `LXX-B` CSV & WLC Programmatic Verification

- **Swete CSV extraction (`sources/LXX-Swete-1930/`, word IDs `420876..422448`, `73` verses):**
  - `ch 1` (`Joe.1:1–20`) & `ch 2` (`Joe.2:1–27`): `0/20` and `0/27` JSON vs. CSV diffs.
  - `ch 3` (`Joe.2:28–32`) & `ch 4` (`Joe.3:1–21`): verified **directly against CSVs** (bypassing the known `ch_03.json` shift trap and `21/21` blank `lxx_text` in `ch_04.json`).
  - **All `115+` quoted Greek words/phrases** across `exegetical_note` fields checked programmatically: **`110` exact matches, `5` benign grave/acute-or-case matches** (`1:8`, `2:5`, `2:11`, `4:7`, `4:16` — note Swete CSV prints `ὁ δέ κύριος` in `Joe.3:16`), **`3` ellipsis-abbreviated spans** (`2:18`, `2:20`, `4:15`) whose segments all match Swete verbatim, **`0` fabricated/misquoted Greek words**.
- **WLC / BDB claim verification (all verified programmatically against `data/ot/`):**
  - Hapax legomena (`OT = 1`): `H7111` (`1:7`), `H421` (`1:8`), `H5685`/`H6507`/`H4053`/`H4460` (`1:17`; cognate `H4035` confirmed in `HAG 2:19`), `H6709` (`2:20`), `H2523` (`4:10`), `H5789` (`4:11`).
  - Exact multi-occurrence counts: `H4973` (`3×`: `JOB 29:17`, `JOL 1:6`, `PRO 30:14`), `H6165` (`3×` in `2` vv: `JOL 1:20`, `PSA 42:2` bis), `H6289` (`2×`: `JOL 2:6`, `NAM 2:11`), `H2646` (`3×`: `ISA 4:5`, `JOL 2:16`, `PSA 19:6`), `H8490` (`2×`: `JOL 3:3`, `SNG 3:6`), `H3032` (`3×`: `JOL 4:3`, `NAM 3:10`, `OBA 1:11`), `נָקִיא` with final *aleph* (`2×`: `JOL 4:19`, `JON 1:14`), `H7725` `שׁוּב` (`6×` in `JOL`).
  - Homograph check: `H5670` (`2:7` `עָבַט` II distinct from `5×` `עָבַט` I in `DEU`); note also **source-data tag alert**: OSHB tags `2:11` `חֵילוֹ` as `H2426` (*rampart*) rather than `H2428` (*army*), which the `2:11` note already distinguishes cleanly (`data/ot/` left untouched).
  - Cross-reference checks verified against WLC: `1:1` (`HOS 1:1`, `MIC 1:1`, `ZEP 1:1`), `1:15` (`ISA 13:6`), `2:2` (`ZEP 1:15`), `2:13` (`EXO 34:6`, `JON 4:2`), `2:14` (`JON 3:9`), `3:5` (`OBA 1:17`), `4:4` (`OBA 1:15`), `4:10` (`ISA 2:4`, `MIC 4:3`), `4:15` (`JOL 2:10`), `4:16` (`AMO 1:2`), `4:18` (`AMO 9:13`), `4:19` (`OBA 1:10`, `JON 1:14`), `GEN 9:5` (`אֶדְרֹשׁ` ↔ `ἐκζητήσω`).

---

## 4. Surgical Edits Applied (`6` total)

| Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `3:5` | `analytical` | `and among the survivors [will be] whom YHWH calls.` | `and among the survivors [will be those] whom YHWH calls.` | Completes supplied English antecedent clearly in `OAV` while retaining brackets. |
| `4:11` | `exegetical_note` | `(H5789, traditionally rendered ‘hasten/hurry’ or ‘assemble,’ the latter supported by Swete Septuagint 3:11 συναθροίζεσθε, ‘gather yourselves together’).` | `(H5789, traditionally rendered ‘hasten/hurry’ or ‘assemble,’ with BDB noting ‘lend aid / come to help’ as dubious; ‘assemble’ is supported by Swete Septuagint 3:11 συναθροίζεσθε, ‘gather yourselves together’).` | Aligns apparatus with BDB `H5789` gloss (`lend aid; come to help;—Qal but dub.`). |
| `4:16` | `exegetical_note` | `is shared verbatim with the opening oracle of Amos 1:2,` | `is shared virtually verbatim with the opening oracle of Amos 1:2 (where Amos prefixes וַיֹּאמַר and spells מִצִיּוֹן defectively),` | Precision vs. WLC (`JOL 4:16` `וַיהוָה מִצִּיּוֹן` vs. `AMO 1:2` `וַיֹּאמַר יְהוָה מִצִיּוֹן`). |
| `4:19` | `exegetical_note` | `exact parallel in Obad 1:10` | `exact syntactic parallel in Obad 1:10` | Precision: `OBA 1:10` reads `מֵחֲמַס אָחִיךָ יַעֲקֹב`, not `מֵחֲמַס בְּנֵי יְהוּדָה`. |
| `4:21` | `analytical` | `And I will avenge [lit. cleanse] their blood [which] I have not yet avenged;` | `And I will avenge [lit. acquit / cleanse] their blood [which] I have not [yet] avenged;` | Brackets supplied `[yet]` (no `עוֹד` in MT `לֹא־נִקֵּיתִי`) and adds BDB Piel primary sense *acquit*. |
| `4:21` | `exegetical_note` | `likely reflecting or interpreting the first verb as נִקַּמְתִּי ‘I will avenge’ alongside Syriac Peshitta` | `—note that ἐκζητήσω normally renders דָּרַשׁ, ‘seek/require [blood],’ cf. Gen 9:5, whereas the Syriac Peshitta reflects נִקַּמְתִּי, ‘I will avenge’` | Corrects loose LXX/Hebrew mapping (`ἐκζητήσω` = `דָּרַשׁ`, verified in `GEN 9:5`; `נָקַם` is normally `ἐκδικέω`) and removes nested single curly quotes. |

---

## 5. Sign-Off

Joel `1–4` (`73` vv, `957` tokens) passes Pass 2A fidelity, Swete `LXX-B` verification, WLC/BDB verification, hard-lock checks, and Charter v2.0 hygiene with **zero** remaining defects. Ready for Pass 3 blind back-translation and `auditor_model` stamp.
