# Wave E1 Pass 2A — Philological & Text-Critical Fidelity Audit (`EXO 1–8`)

> **Scope:** Exodus 1–8 (**8 chapters**, **210 verses**; `ch_01.json`–`ch_08.json`)
> **Base Witnesses Verified:** Westminster Leningrad Codex (`WLC`, MT via `openscriptures/morphhb`, CC BY 4.0), Swete Septuagint (`LXX`, Codex Vaticanus `B`, 1909–1930, Public Domain — accounting for `4:26` Codex `B` omission and full `-4` verse offset across `7:26–29` + `8:1–28`), Qumran DSS (`4Q1`, `4Q11`, `4Q13`, `4Q14`, `4Q22` strictly within DJD extant bounds), Samaritan Pentateuch (`SP`)
> **Governance & Glossary:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/glossary_pentateuch.json` (146 locked entries), `data/ot/EXO/brief_01_15.md`
> **Pass 2A Result:** **8 surgical edits applied** (`ch_04.json`: 2; `ch_05.json`: 3; `ch_08.json`: 3; `ch_01–03, 06–07`: 0 edits). All edits are confined strictly to `exegetical_note` apparatus fields — **zero defects** were found in the `analytical`, `literary`, or `dynamic` translation strings across all 210 verses.
> **Final Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 8 chapters (`auditor_model` intentionally left `""` for Pass 3).

---

## 1. Per-Chapter Quantitative Verification Summary

| Ch | Verses | `H3068` (`WLC`) | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | `H136` (`אֲדֹנָי`) | `H430` (`אֱלֹהִים`) | `is_poetry: true` | `K/Q` | Surgical Edits | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 1`** | 22 | **0** | 0 | 0 | 0 | 0 | 3 | **0** | 0 | 0 | `0 err, 0 warn` |
| **`EXO 2`** | 25 | **0** | 0 | 0 | 0 | 0 | 5 | **0** | 0 | 0 | `0 err, 0 warn` |
| **`EXO 3`** | 22 | **7** | 7 | 7 | 7 | 0 | 21 | **0** | 0 | 0 | `0 err, 0 warn` |
| **`EXO 4`** | 31 | **17** | 17 | 17 | 17 | 2 (`10, 13`) | 7 | **0** | **1** (`4:2`) | **2** (`4:21, 26`) | `0 err, 0 warn` |
| **`EXO 5`** | 23 | **7** | 7 | 7 | 7 | 1 (`22`) | 4 | **0** | 0 | **3** (`5:1, 19, 21`) | `0 err, 0 warn` |
| **`EXO 6`** | 30 | **14** | 14 | 14 | 14 | 0 | 3 | **0** | 0 | 0 | `0 err, 0 warn` |
| **`EXO 7`** | 29 | **16** | 16 | 16 | 16 | 0 | 2 | **0** | 0 | 0 | `0 err, 0 warn` |
| **`EXO 8`** | 28 | **20** | 20 | 20 | 20 | 0 | 6 | **0** | 0 | **3** (`8:4, 11, 25`) | `0 err, 0 warn` |
| **TOTAL** | **210** | **81** | **81** | **81** | **81** | **3** | **51** | **0** | **1** | **8** | **`0 err, 0 warn`** |

- **`LORD` / `Jehovah` check:** **`0`** occurrences across all 630 tier strings (`OAV`/`OLV`/`ODV`).
- **`H3069` (`יְהוִה`) / `H3050` (`יָהּ`):** **`0`** / **`0`** in `EXO 1–8` (verified against WLC source).
- **Standalone `H136` (`אֲדֹנָי`):** Exact **`Lord`** across all three tiers at `4:10`, `4:13`, and `5:22`.
- **Clean-room & formatting hygiene:** **`0`** single `[...]` in `OLV`/`ODV`, **`0`** straight ASCII quotes (`'`/`"`), **100%** chapter-level balanced curly quotes (`“ ”`), **`0`** stray markdown `*`/`_` inside translation strings or `exegetical_note` (after fixing `4:26` and `8:25`), **`0`** `\bshall\b` or contractions in `ODV`, **`0`** word-count ratio violations (`[0.85, 4.20]`).

---

## 2. Itemized Surgical Edits Applied (`8` Total)

All edits are verified directly against live WLC (`data/ot/`) and aligned Swete LXX (`data/ot/EXO/`).

| # | File & Ref | Field | Category | Defect Found | Before | After |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `ch_04.json` `4:21` | `exegetical_note` | Live Swete LXX count error | Claimed Swete LXX uses `σκληρύνω` **15×** across the 20 hardness clauses of `EXO 4–14` (carried over from `brief_01_15.md` §6.6). Live verification of all 20 clauses in `data/ot/EXO/` yields **`σκληρύνω` = `14×`**, **`βαρύνω` = `5×`** (`7:14; 8:11, 28; 9:7, 34`), **`κατισχύω` = `1×`** (`7:13`). | `whereas Swete LXX levels most into σκληρύνω (15×).` | `whereas Swete LXX levels most into σκληρύνω (14×; alongside βαρύνω 5× and κατισχύω 1×).` |
| 2 | `ch_04.json` `4:26` | `exegetical_note` | Formatting / apparatus hygiene | Raw JSON field identifier `lxx_text` introduced a literal underscore (`_`) inside `exegetical_note` (`CHARTER.md` §5.3). | `accounting for empty Swete lxx_text here;` | `accounting for the empty Swete LXX text here;` |
| 3 | `ch_05.json` `5:1` | `exegetical_note` | Factual / canon-order error | Claimed `כֹּה־אָמַר יְהוָה` *“enters Scripture here for the first time.”* In fact, the exact divine formula **already appeared at `EXO 4:22`** (`כֹּה אָמַר יְהוָה בְּנִי בְכֹרִי יִשְׂרָאֵל`), and the secular messenger formula appears in `Gen 32:5; 45:9`. `5:1` is its first spoken delivery to Pharaoh. | `The prophetic messenger formula כֹּה־אָמַר יְהוָה (‘Thus says Yahweh,’ Qal qatal אָמַר expressing authoritative royal pronouncement) enters Scripture here for the first time` | `The prophetic messenger formula כֹּה־אָמַר יְהוָה (‘Thus says Yahweh,’ Qal qatal אָמַר expressing authoritative royal pronouncement; already commanded in 4:22 and echoing patriarchal diplomatic usage in Gen 32:5; 45:9) is delivered directly to Pharaoh here for the first time` |
| 4 | `ch_05.json` `5:19` | `exegetical_note` | Discourse / factual error | Claimed `בְּרָע` *“directly echo[es] Pharaoh’s threat.”* Pharaoh makes no `רַע`/`רָעָה` threat in `EXO 5` (his sarcastic `רָעָה` taunt occurs later at `10:10`). | `paired with locked glossary adjective/noun בְּרָע (‘in evil / trouble / distress,’ רַע H7451 — directly echoing Pharaoh’s threat and setting up Moses’s complaint with the verbal root רָעַע in vv. 22–23).` | `paired with locked glossary adjective/noun בְּרָע (‘in evil / trouble / distress,’ רַע H7451 — setting up Moses’s complaint with the verbal root רָעַע in vv. 22–23).` |
| 5 | `ch_05.json` `5:21` | `exegetical_note` | Swete LXX grammatical precision | Wrote *“singular `αὐτοῦ` (‘his hand’)”*, obscuring that Swete LXX `εἰς τὰς χεῖρας αὐτοῦ` actually uses **plural** `τὰς χεῖρας` (*‘his hands’*); only the possessive pronoun `αὐτοῦ` is singular (vs. MT `בְּיָדָם`). | `and singular αὐτοῦ (‘his hand’) for MT plural בְּיָדָם (‘their hand’).` | `and singular pronoun αὐτοῦ in plural τὰς χεῖρας αὐτοῦ (‘his hands’) for MT בְּיָדָם (‘their hand’).` |
| 6 | `ch_08.json` `8:4` | `exegetical_note` | Live WLC occurrence count error | Claimed `H6279` (`עָתַר`) occurs **`7×`** across `Exod 8–10`. Live WLC `data/ot/EXO/` has **`8×`** (`6×` Hiphil at `8:4, 5, 24, 25; 9:28; 10:17` + `2×` Qal at `8:26; 10:18`; `10×` Torah, `20×` OT). | `occurring 7× across Exod 8–10 exclusively in Pharaoh’s plague negotiations).` | `occurring 8× across Exod 8–10—6× Hiphil at 8:4, 5, 24, 25; 9:28; 10:17 and 2× Qal at 8:26; 10:18—exclusively in Pharaoh’s plague negotiations).` |
| 7 | `ch_08.json` `8:11` | `exegetical_note` | Wrong lexeme & wrong OT cross-reference | Claimed **`H7309` (`רְוָחָה`)** occurs *“elsewhere in the OT only at Esth 4:14.”* Live WLC check: **`Esth 4:14`** is distinct masculine noun **`רֶוַח` (`H7305`)**! The **only** other OT occurrence of **`רְוָחָה` (`H7309`)** is **`Lam 3:56`** (`לְרַוְחָתִי`). | `occurring elsewhere in the OT only at Esth 4:14; LXX ἀνάψυξις).` | `occurring elsewhere in the OT only at Lam 3:56; cognate with masculine רֶוַח H7305 at Esth 4:14; LXX ἀνάψυξις).` |
| 8 | `ch_08.json` `8:25` | `exegetical_note` | Formatting / apparatus hygiene | Raw filename `ch_08.json` introduced a literal underscore (`_`) inside `exegetical_note` (`CHARTER.md` §5.3). | `(beyond the end of unshifted ch_08.json; LXX reads` | `(beyond the end of the unshifted source chapter file; LXX reads` |

---

## 3. Verification of Required Locks, Cruces & Automated-Ingest Traps

### 3.1 Key Locked Readings & Text-Critical Cruces

| Ref | Check Item | Verified Status |
| :---: | :--- | :--- |
| **`1:5`** | `70` (MT/SP) vs `75` (`4QExodᵇ` `4Q13` / Swete LXX / Acts 7:14) | **PASS** — All 3 tiers render MT `seventy`; note accurately cites `4Q13` `חמש ושבעים נפש`, LXX `πέντε καὶ ἑβδομήκοντα` (with verse-initial `Ἰωσὴφ δὲ ἦν ἐν Αἰγύπτῳ`), and Acts 7:14. |
| **`2:3, 5`** | `תֵּבָה` (`H8392`, Noah ark link) + Egyptian loanwords | **PASS** — `OAV`/`OLV` keep `ark` (`ODV` `basket`); note links `Gen 6–9` (verified `26×` in Genesis, `2×` in Exodus), `גֹּמֶא`/`סוּף`/`יְאֹר`, and LXX `θῖβιν`. |
| **`3:14`** | `אֶהְיֶה אֲשֶׁר אֶהְיֶה` / LXX `Ἐγώ εἰμι ὁ ὤν` / `Ὁ ὤν` | **PASS** — All 3 tiers preserve `I AM WHO I AM` / `I AM`; note unpacks *idem per idem* dynamic presence (`3:12`→`3:15`) and LXX ontological reading. |
| **`4:2`** | Sole *Ketiv/Qere* pair (`מזה` / `מַה־זֶּה`) | **PASS** — Main text follows *Qere* (`What is this/that in your hand?`); note explicitly documents *Ketiv* (`מזה`) and *Qere* (`מַה־זֶּה`). |
| **`4:6`** | `מְצֹרַעַת כַּשָּׁלֶג` (`H6879`) — **NO `leprosy`/`leprous`** | **PASS** — `OAV` `afflicted with skin disease like snow`; `OLV` `afflicted with a skin disease, white as snow`; `ODV` `covered with a scaly skin disease, as white as snow`. Zero `lepros*`/`leper` anywhere in `EXO 1–8`. |
| **`4:24–26`** | Bridegroom of blood + Codex `B` `4:26` homoeoteleuton | **PASS** — Preserves ambiguous `him`, concrete `his feet`, and `a bridegroom of blood` across all 3 tiers; documents LXX `ἄγγελος Κυρίου` (`4:24`), paraphrastic `4:25`, Vaticanus `B` homoeoteleuton omission of `4:26`, uncials `A, F, M`, and `4Q1` confirmation. |
| **`6:3`** | `בְּאֵל שַׁדָּי` (`God Almighty`) + disclosure crux | **PASS** — All 3 tiers retain MT declarative syntax with `God Almighty`; note verifies `6×` compound in Torah (`Gen 17:1; 28:3; 35:11; 43:14; 48:3; Exod 6:3`), `163×` `H3068` in Genesis, experiential-disclosure vs. unmarked rhetorical-question options, and Swete LXX `θεὸς ὢν αὐτῶν` / `οὐκ ἐδήλωσα`. |
| **`6:6`** | `H1350` `גָּאַל` = verb `redeem` (not OSHB `redemption`) | **PASS** — All 3 tiers render verb `redeem` (`OAV` glosses `[act-as-kinsman-redeemer for]`); also overrides `H5337` Hiphil `deliver`. |
| **`7:26–29` + `8:1–28`** | Swete LXX `-4` chapter-wide offset | **PASS** — Every `7:26–29` (`LXX 8:1–4`) and `8:1–28` (`LXX 8:5–32`) Greek quotation cross-checked against aligned Swete LXX (`ch_08.json` shifted `+4` plus verified `8:29–32` Greek); zero offset errors found. |

### 3.2 Hardness-of-Heart 3-Root Matrix in `EXO 1–8` (`8` of `20` Clauses)

| # | Ref | Root & Form | Live Subject | `OAV` | `OLV` | `ODV` | Swete LXX *(shifted ch. 8)* |
| :-: | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `4:21` | `חָזַק` Piel `אֲחַזֵּק` (`H2388`) | Yahweh (future) | `strengthen [harden]` | `harden` | `harden` | `σκληρυνῶ` *(note fixed `15×`→`14×`)* |
| 2 | `7:3` | `קָשָׁה` Hiphil `אַקְשֶׁה` (`H7185`) | Yahweh (future) | `make-stiff [hard]` | `make ... obstinate` | `make ... stubborn` | `σκληρυνῶ` |
| 3 | `7:13` | `חָזַק` Qal `וַיֶּחֱזַק` (`H2388`) | Pharaoh’s heart | `grew-firm [hard]` | `grew hard` | `remained hard` | `κατίσχυσεν` |
| 4 | `7:14` | `כָּבֵד` adj. `כָּבֵד` (`H3515`) | Pharaoh’s heart | `heavy [dull]` | `heavy` | `stubbornly unresponsive` | `Βεβάρηται` |
| 5 | `7:22` | `חָזַק` Qal `וַיֶּחֱזַק` (`H2388`) | Pharaoh’s heart | `grew-firm [hard]` | `remained hard` | `stayed unyielding` | `ἐσκλήρυνεν` |
| 6 | `8:11` | `כָּבַד` Hiphil inf. abs. `וְהַכְבֵּד` (`H3513`) | Pharaoh | `made-heavy [dull]` | `made his heart heavy` | `made his heart unresponsive` | `ἐβαρύνθη` *(LXX `8:15`)* |
| 7 | `8:15` | `חָזַק` Qal `וַיֶּחֱזַק` (`H2388`) | Pharaoh’s heart | `grew-firm [hard]` | `grew hard` | `stayed unyielding` | `ἐσκληρύνθη` *(LXX `8:19`)* |
| 8 | `8:28` | `כָּבַד` Hiphil `וַיַּכְבֵּד` (`H3513`) | Pharaoh | `made-heavy [dull]` | `made his heart heavy` | `made his heart unresponsive` | `ἐβάρυνεν` *(LXX `8:32`)* |

All 3 Hebrew roots remain cleanly distinguished across `OAV`/`OLV`/`ODV` — **PASS**.

### 3.3 OSHB Gloss Traps, `Sp2fs` Pausal Mis-Tags & `Qere Perpetuum` `הִוא`

- **OSHB gloss traps checked & overridden across `EXO 1–8`:** `H1197a` *burn* (`3:2–3`), `H1350` *redeem* (`6:6`), `H3898b` *fight* (`1:10`), `H8577b` *sea-monster / great serpent* (`7:9, 10, 12`, vs `H5175` `נָחָשׁ` `4:3; 7:15`), `H6879` *skin disease* (`4:6`), `H5327a` *fighting* (`2:13`), `H6105a` *grow mighty* (`1:7, 20`), `H6286a` *have the honor* (`8:5`), `H4723c` *reservoir/pool* (`7:19`), `H3384b` *instruct/teach* (`4:12, 15`), `H2563a` *mortar* (`1:14`) vs `H2563c` *heaps* (`8:10`), `H2560c` *coat with bitumen* (`2:3`), `H7298a` *watering-troughs* (`2:16`), `H6030a` *answered* (`4:1`), `H6031b` *afflict* (`1:11–12`), `H3835b` *make bricks* (`5:7, 14`), `H5401a` *kissed* (`4:27`), `H5800a` *leave* (`2:20`), `H6544b` *distract/pull away* (`5:4`), `H1481a` *sojourn* (`3:22; 6:4`), `H539` Hiphil *believe* (`4:1, 5, 8, 9, 31`), `H5337` Hiphil *deliver* (`2:19; 3:8; 5:23; 6:6`) vs Piel *plunder* (`3:22`), `H6372` *Phinehas* (`6:25`, zero obsolete glosses), `H3500` *Jether* (`4:18`), `H8096` *Shimei* (`6:17`). — **100% PASS.**
- **`Sp2fs` tokens checked (`EXO 1–8`):** Genuine 2fs at `2:7` (bis) and `2:9`; pausal 2ms mis-tags correctly translated masc. sg. *you* and documented at **`3:12` (`עִמָּךְ`)**, **`4:8` (`לָךְ`)**, and **`8:25` (`מֵעִמָּךְ`)**. — **100% PASS.**
- **`Sp1cp` homonymous suffix alerts checked:** `4:23` (`וְיַעַבְדֵנִי`), `4:26` (`מִמֶּנּוּ`), `5:8` (`מִמֶּנּוּ`). — **100% PASS.**
- **`Qere Perpetuum` `הִוא`:** `3:8` (`הַהִוא`) and `8:15` (`הִוא`) correctly translated feminine and documented. — **100% PASS.**

### 3.4 Live WLC Occurrence Count Spot-Audit (`data/ot/`)

| Strong / Phrase | Note Citation | Live WLC Count | Verdict |
| :--- | :--- | :--- | :---: |
| `H3068` (`יהוה`) | `GEN`: `163×`; `EXO`: `397×`; `EXO 1–8`: `0, 0, 7, 17, 7, 14, 16, 20` | `GEN=163`, `EXO=397`, `Torah=1815`, `OT=6521` | **EXACT** |
| `H6944` (`קֹדֶשׁ`) | `3:5`: `70× EXO, 221× Torah, 466× OT` | `EXO=70, Torah=221, OT=466` | **EXACT** |
| `H4294` (`מַטֶּה`) | `4:2`: `19× in Exod 1–15` | `EXO 1–15 = 19` | **EXACT** |
| `H6531` (`פֶּרֶךְ`) | `1:13`: `6× OT` (`Exod 1:13–14; Lev 25:43, 46, 53; Ezek 34:4`) | `OT=6` (exact list) | **EXACT** |
| `H8392` (`תֵּבָה`) | `2:3`: `Gen 6–9 (26×)` + `Exod 2:3, 5` | `GEN=26, EXO=2, OT=28` | **EXACT** |
| `H4871` (`מָשָׁה`) | `2:10`: elsewhere only `2 Sam 22:17 // Ps 18:17` | `OT=3` (exact list) | **EXACT** |
| `H5572` (`סְנֶה`) | `3:2`: `6× OT` (`vv. 2 3×, 3, 4; Deut 33:16`) | `OT=6` (exact list) | **EXACT** |
| `H3827` / `H2422` / `H4139` / `H7115` | Hapax claims (`3:2, 1:19, 4:26, 6:9`) | `OT=1` each | **EXACT** |
| `H3006` (`יַבֶּשֶׁת`) / `H8506` (`תֹּכֶן`) | `4:9`: elsewhere only `Ps 95:5`; `5:18`: only `Ezek 45:11` | `OT=2` each (exact refs) | **EXACT** |
| `H4181` (`מוֹרָשָׁה`) | `6:8`: `9× OT`, `2× Torah` (`Exod 6:8; Deut 33:4`) | `OT=9, Torah=2` | **EXACT** |
| `H4397+H3068` | `3:2`: `1× in Exodus` | `EXO=1` (`3:2`) | **EXACT** |
| `אֶרֶץ זָבַת חָלָב וּדְבָשׁ` | `3:8`: `20× OT` | `OT=20` | **EXACT** |
| **`H6279` (`עָתַר`)** | **`8:4`: originally claimed `7× across Exod 8–10`** | **`EXO=8` (`6×` Hiphil + `2×` Qal), `Torah=10`, `OT=20`** | **FIXED** |
| **`H7309` (`רְוָחָה`)** | **`8:11`: originally claimed elsewhere only `Esth 4:14`** | **`OT=2` (`Exod 8:11; Lam 3:56`); `Esth 4:14` = `H7305` `רֶוַח`** | **FIXED** |
| **Swete LXX hardness verbs** | **`4:21`: originally claimed `σκληρύνω (15×)`** | **`σκληρύνω=14, βαρύνω=5, κατισχύω=1` (`20` total)** | **FIXED** |

### 3.5 Qumran Dead Sea Scrolls Extant Bounds Check

Automated verification of every non-negated Qumran citation (`4Q1`, `4Q11`, `4Q13`, `4Q14`, `4Q22`) against the DJD extant verse lists in `brief_01_15.md` §4.1 returned **`0` lacuna violations**. `4Q22` is never cited before `6:25`, `4Q13` is never cited after `5:14`, `4Q14` is introduced strictly at `7:17`, and `4Q1` is correctly cited at `4:26` against Vaticanus `B`.

---

## 4. Final Automated Gate Output

```text
EXO ch_01: errs=0, warns=0, v=22, auditor_model=''
EXO ch_02: errs=0, warns=0, v=25, auditor_model=''
EXO ch_03: errs=0, warns=0, v=22, auditor_model=''
EXO ch_04: errs=0, warns=0, v=31, auditor_model=''
EXO ch_05: errs=0, warns=0, v=23, auditor_model=''
EXO ch_06: errs=0, warns=0, v=30, auditor_model=''
EXO ch_07: errs=0, warns=0, v=29, auditor_model=''
EXO ch_08: errs=0, warns=0, v=28, auditor_model=''
SUMMARY: 210 verses | 0 errors, 0 warnings | H3068=81 | H136=3 | poetry=0 | note_md=0
```

*Note:* `brief_01_15.md` was NOT modified (per scope); recommend updating `σκληρύνω (15×)` / `βαρύνω (4×)` → **`σκληρύνω (14×)` / `βαρύνω (5×)`** in §6.6 of the brief before Wave E1 Pass 2A on `EXO 9–15`.

**Status:** **Pass 2A COMPLETE — Ready for Pass 2B / Pass 3 Blind Back-Translation Audit.**
