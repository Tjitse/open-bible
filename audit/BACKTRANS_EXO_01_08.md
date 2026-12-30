# Wave E1 Pass 3 — Two-Stage Blind Back-Translation Audit (`EXO 1–8`)

> **Scope:** Exodus 1–8 (**8 chapters**, **210 verses**; `translations/ot/EXO/ch_01.json`–`ch_08.json`)
> **Protocol:** Strict Two-Stage Blind Back-Translation (`CHARTER.md` v2.0 §5 OT Governance)
> - **Stage 1 (BLIND):** Read ONLY `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 210 verses — zero access to WLC Hebrew, OSHB morphology, `analytical` (`OAV`), `exegetical_note`, or prior audit reports.
> - **Stage 2 (UNBLIND):** Cross-checked every Stage 1 flag against `data/ot/EXO/ch_01.json`–`ch_08.json`, `OAV`, `exegetical_note`, `data/ot/EXO/brief_01_15.md`, `data/ot/glossary_pentateuch.json`, `CHARTER.md`, `OT_EXO_01_08_fidelity_audit.md`, and `OT_EXO_01_08_literary_audit.md`.
> **Pass 3 Result:** **5 minimal surgical edits applied** (**4 `OLV`**, **1 `ODV`**, **0 `OAV`**, **0 `exegetical_note`**) across 3 chapters (`ch_01`: 2 `OLV`; `ch_04`: 1 `OLV`; `ch_06`: 1 `OLV` + 1 `ODV`; `ch_02–03, 05, 07–08`: 0 edits).
> **Final Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 8 chapters.
> **Committee Sign-off:** `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` set on `ch_01.json`–`ch_08.json`.

---

## 1. Per-Chapter Quantitative & Edit Summary

| Ch | Verses | `H3068` (`WLC`/`OAV`/`OLV`/`ODV`) | `H136` (`אֲדֹנָי`) | `OLV` Edits | `ODV` Edits | `OAV`/Note Edits | Total Edits | `audit_ot_chapter` | `auditor_model` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 1`** | 22 | **0** / 0 / 0 / 0 | 0 | **2** (`1:10, 11`) | 0 | 0 | **2** | `0 err, 0 warn` | SET |
| **`EXO 2`** | 25 | **0** / 0 / 0 / 0 | 0 | 0 | 0 | 0 | **0** | `0 err, 0 warn` | SET |
| **`EXO 3`** | 22 | **7** / 7 / 7 / 7 | 0 | 0 | 0 | 0 | **0** | `0 err, 0 warn` | SET |
| **`EXO 4`** | 31 | **17** / 17 / 17 / 17 | 2 (`10, 13`) | **1** (`4:25`) | 0 | 0 | **1** | `0 err, 0 warn` | SET |
| **`EXO 5`** | 23 | **7** / 7 / 7 / 7 | 1 (`22`) | 0 | 0 | 0 | **0** | `0 err, 0 warn` | SET |
| **`EXO 6`** | 30 | **14** / 14 / 14 / 14 | 0 | **1** (`6:1`) | **1** (`6:19`) | 0 | **2** | `0 err, 0 warn` | SET |
| **`EXO 7`** | 29 | **16** / 16 / 16 / 16 | 0 | 0 | 0 | 0 | **0** | `0 err, 0 warn` | SET |
| **`EXO 8`** | 28 | **20** / 20 / 20 / 20 | 0 | 0 | 0 | 0 | **0** | `0 err, 0 warn` | SET |
| **TOTAL** | **210** | **81** / 81 / 81 / 81 | **3** | **4** | **1** | **0** | **5** | **`0 err, 0 warn`** | **8/8 SET** |

---

## 2. Itemized Surgical Edits Applied (`5` Total)

| # | File & Ref | Tier | Stage 1 Blind Flag | Stage 2 Philological Diagnosis | Before | After |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | `ch_01.json` `1:10` | `OLV` | English-only puzzle: *weren’t the Israelites already multiplying in 1:7, 9?* | Hebrew `פֶּן־יִרְבֶּה` carries continuative force (“keep multiplying / multiply further”). Adding `further` eliminates the blind-read contradiction while preserving crisp cadence (`ODV` already had `multiply any further`). | `Come, let us deal shrewdly with them, or else they will multiply, and if war breaks out, they too will join our enemies, fight against us, and escape from the land.”` | `Come, let us deal shrewdly with them, or else they will multiply further, and if war breaks out, they too will join our enemies, fight against us, and escape from the land.”` |
| 2 | `ch_01.json` `1:11` | `OLV` | Pronoun ping-pong within one clause (`they` Egyptians → `them` → `them` → `they` Israelites) | Hebrew flips subject from plural `וַיָּשִׂימוּ` (Egyptians/Pharaoh’s people) to singular collective `וַיִּבֶן` (Israel, `it`). Naming `Israel` in clause 2 eliminates the `they` flip, matches singular `וַיִּבֶן`, and keeps `1:12`’s pronoun reference cleanly anchored. | `Therefore they set taskmasters over them to afflict them with heavy burdens, and they built store-cities for Pharaoh: Pithom and Raamses.` | `Therefore they set taskmasters over them to afflict them with heavy burdens, and Israel built store-cities for Pharaoh: Pithom and Raamses.` |
| 3 | `ch_04.json` `4:25` | `OLV` | **Syntax/punctuation defect:** verb collision `“foreskin touched his feet”` | Regression introduced by Pass 2B edit #24 (dropped `and` before `touched` without adding a comma after `foreskin`). Converted to a clean 4-verb parallel series mirroring the 4 sequential Hebrew *wayyiqtols* (`וַתִּקַּח ... וַתִּכְרֹת ... וַתַּגַּע ... וַתֹּאמֶר`). | `Then Zipporah took a flint and cut off her son’s foreskin touched his feet with it, and said, “Surely you are a bridegroom of blood to me!”` | `Then Zipporah took a flint, cut off her son’s foreskin, touched his feet with it, and said, “Surely you are a bridegroom of blood to me!”` |
| 4 | `ch_06.json` `6:1` | `OLV` | **Referent ambiguity:** *“with a mighty hand he will let them go”* falsely reads as Pharaoh’s mighty hand | Hebrew doubled `בְיָד חֲזָקָה` (echoing `3:19` *compelled by a mighty hand*) designates **Yahweh’s** irresistible hand compelling Pharaoh (`OAV`: *by a strong hand*; `ODV`: *Because of my mighty hand*). Changing `with` → `by` (2×) preserves formal equivalence while eliminating the misreading. | `Then Yahweh said to Moses, “Now you shall see what I will do to Pharaoh; for with a mighty hand he will let them go, and with a mighty hand he will drive them out of his land.”` | `Then Yahweh said to Moses, “Now you shall see what I will do to Pharaoh; for by a mighty hand he will let them go, and by a mighty hand he will drive them out of his land.”` |
| 5 | `ch_06.json` `6:19` | `ODV` | Logical awkwardness: *“clans of the Levites in order of their birth”* | Over-narrow rendering of locked glossary `H8435` `תּוֹלְדוֹת` (`לְתֹלְדֹתָם`). While `in order of their birth` suits the three named sons in `6:16`, `6:19` summarizes the Levitical *clans* (`מִשְׁפְּחֹת הַלֵּוִי`). Updated to `according to their family lines`. | `Merari’s sons were Mahli and Mushi. These were the clans of the Levites in order of their birth.` | `Merari’s sons were Mahli and Mushi. These were the clans of the Levites according to their family lines.` |

---

## 3. Stage 1 Blind Flags Reviewed & Deliberately Retained (No Edit Warranted)

| Ref | Stage 1 Blind Observation | Stage 2 Unblind Verification & Rationale for Retaining |
| :---: | :--- | :--- |
| `1:5` | `ODV` adds `direct` before `descendants` | Faithfully unpacks Hebrew concrete idiom `יֹצְאֵי יֶרֶךְ־יַעֲקֹב` (*going forth from the thigh of Jacob*). |
| `1:7` | `ODV` `so numerous and powerful` | Faithfully captures `וַיִּרְבּוּ וַיַּעַצְמוּ בִּמְאֹד מְאֹד` alongside `multiplied`. |
| `1:12` | `OLV` `they ... them ... they` alternation | Now cleanly anchored by `1:11` (`Israel` explicit) and closed by `the Egyptians came to dread the people of Israel`. |
| `1:16` | `OLV` `birthing stones` vs. `ODV` `birthing stool` | Reflects dual `הָאָבְנָיִם` (`H70`, lit. *two stones*); documented in note. |
| `1:21` | `gave/blessed them with families` | Accurate idiomatic rendering of `עָשָׂה לָהֶם בָּתִּים` (*made them houses*); `OAV` retains literal `houses`. |
| `2:2` | `ODV` `fine, healthy baby` | Valid dynamic unpacking of `טוֹב` (`H2896`, encompassing vitality, wholeness, beauty). |
| `2:3` | `OLV` `ark` vs. `ODV` `basket` | Intentional Noah’s-ark typology (`תֵּבָה` `H8392`, 26× Gen 6–9 + Exod 2:3, 5); documented in note. |
| `2:15` | `OLV` `beside the well` vs. `ODV` `a well` | MT has definite article `עַל־הַבְּאֵר` (local oasis well); `OLV` preserves it accurately. |
| `2:18 / 3:1 / 4:18` | `Reuel` → `Jethro` → `Jether`/`Jethro` | Matches MT exactly (`רְעוּאֵל` / `יִתְרוֹ` / `יֶתֶר` `H3500` + `יִתְרוֹ` `H3503`); documented in notes. `ODV` smooths `4:18` to `Jethro`. |
| `2:25` | Stark `OLV` `and God knew.` | Intentional objectless MT climax (`וַיֵּדַע אֱלֹהִים`); `ODV` unpacks thoughtfully and note explains. |
| `3:2–3` | `burned away` vs. `burn up` | Reflects two distinct Hebrew verbs (`אֻכָּל` `H398` vs. `יִבְעַר` `H1197a`). |
| `3:4` | Sudden `Yahweh` → `God` shift | Mirrors MT exactly (`וַיַּרְא יְהוָה ... וַיִּקְרָא אֵלָיו אֱלֹהִים`). |
| `3:12` | `OLV` ambiguous `you` (sg./pl.) | `OAV` marks `[pl.]`, `ODV` reads `you will all`; `OLV` retains natural formal register. |
| `3:15–22` | No closing `”` at end of `3:15` | Intentional continuous divine speech spanning `3:15–22`; full quote-by-quote verification confirms 100% balanced nested `“ ”` / `‘ ’`. |
| `3:16` | `of Abraham, of Isaac, and of Jacob` | Faithfully mirrors MT’s single construct `אֱלֹהֵי` (contrasting repeated `אֱלֹהֵי` in `3:6, 15`). |
| `4:13` | `ODV` drops `whomever you choose` | Valid dynamic equivalent for compact Hebrew idiom `שְׁלַח־נָא בְּיַד־תִּשְׁלָח`. |
| `4:23` | `OLV` `I say ... If you refuse` vs. `ODV` `I told ... Yet you have refused` | Valid rendering of dramatic prophetic conditional (`וָאֹמַר ... וַתְּמָאֵן`; LXX `εἰ μὲν οὖν μὴ βούλει`), documented in `4:23` note. |
| `4:24–26` | Ambiguous `him` / `he` / `his feet` | Deliberately preserved per `brief_01_15.md` §6.4 and `4:24–26` notes; never over-specified. |
| `4:29–30` | `OLV` omits `to Egypt` (`4:29`); keeps `he` (`4:30`) | Faithful to MT (omits `to Egypt`, leaves 3ms `וַיַּעַשׂ` open); documented in note. |
| `5:9` | `ODV` `deceptive promises` | Valid dynamic unpacking of `דִּבְרֵי־שָׁקֶר` in context of Moses’s deliverance promise. |
| `5:16` | `the fault lies with your own people` | Primary MT analysis of syntactic crux `וְחָטָאת עַמֶּךָ`; LXX alternative documented in note. |
| `6:3` | `ODV` `did not make myself fully known` | Explicitly approved canonical-coherence clarification, documented in `6:3` note. |
| `7:11` | `wise men and sorcerers; and the magicians` | Standard formal equivalence mirroring MT; `OAV`/`ODV` preserve apposition `גַּם־הֵם`. |
| `7:14` | `ODV` `stubbornly unresponsive` | Approved Pass 2A/2B 3-root distinction (`כָּבֵד` vs. `7:3` `קָשָׁה` vs. `7:13, 22` `חָזַק`); matches `7:14` note. |
| `7:17` | Voice shift `“Thus says Yahweh ... in my hand”` | Deliberate prophetic voice fusion in MT; explicitly documented in `7:17` note. |
| `7:20` | `OLV` implicit `he raised the staff` | Deliberate syntactic faithfulness to MT (`וַיָּרֶם ... וַיַּךְ`); `ODV` clarifies `Aaron`, documented in note. |
| `8:13` | `OLV` `And they did so: Aaron stretched out` | Faithful to MT plural `וַיַּעֲשׂוּ־כֵן` transitioning to Aaron’s action. |

---

## 4. Verification of Hard Locks, Pass 2A Notes & Automated Gates

### 4.1 Hard Locks & Pass 2A Note Fixes
- **`H3068` (`יהוה`):** Exact per-chapter parity `0 / 0 / 7 / 17 / 7 / 14 / 16 / 20` = **`81`** (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, **`0`** `LORD`/`Jehovah`).
- **Standalone `H136` (`אֲדֹנָי`):** Exact **`Lord`** across all three tiers at `4:10`, `4:13`, and `5:22` (`3×`).
- **`3:14`:** `I AM WHO I AM` / `I AM` intact across all three tiers.
- **`4:2`:** Masoretic *Ketiv* (`מזה`) / *Qere* (`מַה־זֶּה`) note intact.
- **`4:6`:** `skin disease` locked across all three tiers (**`0`** `leprosy`/`leprous`/`leper`).
- **`6:6`:** `redeem` (`H1350` `גָּאַל` verb) intact across all three tiers.
- **3-root hardness-of-heart matrix (`EXO 1–8`):** `חָזַק` (`4:21; 7:13, 22; 8:15`), `קָשָׁה` (`7:3`), `כָּבֵד` (`7:14; 8:11, 28`) cleanly distinguished.
- **All 8 Pass 2A note fixes verified intact:** `4:21` (`14× / 5× / 1×`), `4:26` (no underscore), `5:1` (`already commanded in 4:22`), `5:19` (`setting up Moses’s complaint`), `5:21` (`singular pronoun αὐτοῦ in plural τὰς χεῖρας αὐτοῦ`), `8:4` (`8× across Exod 8–10`), `8:11` (`Lam 3:56`), `8:25` (no underscore).

### 4.2 Final Automated Gate Output

```text
EXO ch_01: errs=0, warns=0, v=22, H3068=0, H136=0, auditor_model=SET
EXO ch_02: errs=0, warns=0, v=25, H3068=0, H136=0, auditor_model=SET
EXO ch_03: errs=0, warns=0, v=22, H3068=7, H136=0, auditor_model=SET
EXO ch_04: errs=0, warns=0, v=31, H3068=17, H136=2, auditor_model=SET
EXO ch_05: errs=0, warns=0, v=23, H3068=7, H136=1, auditor_model=SET
EXO ch_06: errs=0, warns=0, v=30, H3068=14, H136=0, auditor_model=SET
EXO ch_07: errs=0, warns=0, v=29, H3068=16, H136=0, auditor_model=SET
EXO ch_08: errs=0, warns=0, v=28, H3068=20, H136=0, auditor_model=SET
FINAL SUMMARY: 210 verses | 0 errors, 0 warnings | H3068=81 | H136=3 | poetry=0 | note_md=0 | archaisms=0
```

- **Hygiene Checks:** `0` `LORD`/`Jehovah`, `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `100%` balanced curly double & single quotes per chapter/tier, `0` stray markdown `*`/`_` in translation strings or `exegetical_note`, `0` `shall` or contractions in `ODV`, `0` doubled words, `0` archaisms in `OLV`/`ODV`, `0` `leprosy`/`leprous`.
- **Scope Verified:** Only `ch_01.json`, `ch_04.json`, `ch_06.json` received text edits; `auditor_model` updated on `ch_01.json`–`ch_08.json`. No other chapters or NT files modified.

**Status:** **Wave E1 Pass 3 COMPLETE — Exodus 1–8 (`210` verses) APPROVED & LOCKED.**
