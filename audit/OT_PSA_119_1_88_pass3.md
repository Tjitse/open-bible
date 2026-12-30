# Pass 3 Two-Stage Blind Back-Translation Audit — Psalms (`PSA`) 119:1–88 (*Aleph*–*Kaph*)

- **Target File (edited in place):** `json/ot/PSA/ch_119.json`
- **Strict Scope Guard:** **Verses `1–88` ONLY** (first 11 acrostic stanzas: *Aleph* `1–8` through *Kaph* `81–88`). Zero modifications to `vv.89–176`, `pericopes`, glossary, or any other file.
- **`auditor_model` Stamp:** Preserved as `""` (Pass 3 on `119:89–176` applies the final stamp to `ch_119.json`).
- **Prior Passes Preserved:**
  - Pass 2A Part 1: `audit/OT_PSA_119_1_88_pass2a.md` (`6/6` edits preserved verbatim: `119:41` `OLV` + `5` `exegetical_note` edits at `vv.17, 27, 51, 73, 85`)
  - Pass 2B Part 1: `audit/OT_PSA_119_1_88_pass2b.md` (`45` edits across `36` vv; `0` note edits)
- **Primary Sources Verified Against:**
  - `data\ot\PSA\ch_119.json` & `sources\morphhb\wlc\Ps.xml` (MT/WLC)
  - `sources\LXX-Swete-1930\{00-Swete_versification,01-Swete_word_with_punctuations}.csv` (`PSA 119:1–88 → Swete 118:1–88`; JSON `lxx_text` NOT used)
  - `data\ot\PSA\brief_PSA.md` & `CHARTER.md` v2.0

---

## 1. Executive Summary

- **Stage 1 Blind Read:** Extracted ONLY `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`) English text for all `88` verses (`vv.1–88`) to scratch file `stage1_blind_1_88.txt` and read all `88` verses completely blind prior to consulting Hebrew, morphology, Swete LXX, `exegetical_note`, or prior audit reports.
- **Stage 2 Source Check & Surgical Edits:** Applied **`7` surgical edits across `6` verses** (`vv.12 [×2], 14, 30, 56, 79, 84`):
  - **`OAV` (`analytical`):** **`1`** edit (`v.56`)
  - **`OLV` (`literary`):** **`4`** edits (`vv.12, 14, 79, 84`)
  - **`ODV` (`dynamic`):** **`2`** edits (`vv.12, 30`)
  - **`exegetical_note`:** **`0`** edits (untouched)
- **What Stage 1 + Bracket-Stripped Collision Audit Caught:**
  - `4` residual line-level collisions missed by earlier raw-string checks (`v.12` L1 `OLV~ODV`, `v.12` L2 `OAV~OLV`, `v.14` L1 bracket-stripped `OAV~OLV`, `v.30` L1 `OLV~ODV`, `v.84` L1 bracket-stripped `OAV~OLV`) — **now `0` across all `88` verses!**
  - `1` misleading analytical bracket gloss (`v.56` `OAV`: `that [for]` → `that [because]`).
  - `2` residual commercial echoes in `OLV` (`v.79` L1 `May those who fear you turn to me,` echoing ESV/NIV/NASB/NRSV + missing Hebrew `שׁוּב`/`וְ`; `v.84` L1 `How many are the days of your servant?` echoing KJV/NKJV/NASB/RSV).
- **Non-blocking note for repo owner (outside scope, NOT edited):** `brief_PSA.md` §2.B still prints `119:50a (ὅτι τὸ λόγιόν σου)` whereas `ch_119.json` `119:51` (`exegetical_note`) already carries the Swete-verified correction `119:50bα`.
- **Byte-Exact Preservation Guard (`vv.89–176`, raw EOF tail, & `pericopes`):** **PASS (all SHA-256 hashes identical before and after).**

---

## 2. Stage 1 Blind English-Only Flags & Stage 2 Verdicts

| Ref | Stage 1 Blind Observation | Stage 2 Source / Hygiene Verdict | Action |
|---|---|---|---|
| `119:1` | `OAV` `instruction [law]` vs plain `instruction` later. | Intentional first-occurrence dual gloss introducing `H8451` (`instruction`/`law`/`instruction`). | Keep |
| `119:2–3` | `OLV` joins `v.2–3` into one sentence with comma; `OAV` `not they have practiced`. | Valid poetic subordination in `OLV`; literal word order in `OAV` (`אַף לֹא־פָעֲלוּ`). | Keep |
| `119:5` | `ODV` `Oh, how I long...` (exclamation, not vocative `O`). | Reflects `אַחֲלַי` (`H305`); zero vocative `O`. | Keep |
| `119:7` | `OAV` `ordinances [judgments]` vs `judgments` in `vv.13, 20, 30, 39, 43, 52, 62, 75, 84`. | Intentional first-occurrence dual gloss introducing `H4941` (`ordinances` in `OLV`/`ODV`, `judgments` in `OAV`). | Keep |
| `119:11, 38, 41, 50, 58, 67, 76, 82` | `OLV`/`ODV` shift `H565` between `utterance`/`spoken word` (`vv.11, 67`) and `promise` (`vv.38, 41, 50, 58, 76, 82`). | Contextually accurate distinction: treasured/kept utterance vs fulfilled/comforting promise. | Keep |
| **`119:12`** | Punctuation-only collisions across tiers (`OLV` L1~`ODV` L1; `OAV` L2~`OLV` L2). | Genuine tier-separation defect confirmed. | **EDIT #1 (`OLV`), EDIT #2 (`ODV`)** |
| **`119:14`** | `OAV` L1 & `OLV` L1 identical once `[the]` bracket is stripped. | Genuine near-collision confirmed; `OLV` can use natural English order and `path`. | **EDIT #3 (`OLV`)** |
| `119:20` | `ODV` `aches and breaks` for single verb. | Vivid dynamic rendering of rare `גָּרְסָה` (`H1638`, 2× in OT, *crushed/ground down*). | Keep |
| `119:24` | `OLV` `my delight` (sg.) vs `OAV` `my delights` (pl.); `counselors`. | Natural English plural-of-intensity → sg.; accurate idiom for `אַנְשֵׁי עֲצָתִי`. | Keep |
| `119:28` | `ODV` `My heart dissolves` vs `OAV`/`OLV` `My soul`. | Idiomatic dynamic rendering of `נַפְשִׁי` (`H5315`). | Keep |
| **`119:30`** | `OLV` L1 & `ODV` L1 word-for-word identical differing only by `;` vs `,`. | Genuine punctuation-only collision confirmed. | **EDIT #4 (`ODV`)** |
| `119:32` | `OAV` `for [when] you enlarge my heart.` | Transparently flags causal/temporal ambiguity of `כִּי`. | Keep |
| `119:38` | `ODV` repeats `promise` in L1–L2. | Clear dynamic unpacking of `אִמְרָתֶךָ אֲשֶׁר לְיִרְאָתֶךָ`. | Keep |
| `119:41` | `OAV` `steadfast-loves` (pl.), `OLV` `acts of steadfast love`, `ODV` `unfailing love`. | Exact MT plural `חֲסָדֶךָ` (`H2617`) + Pass 2A locked rendering preserved verbatim. | Keep |
| `119:43` | `OLV` `altogether snatch`. | Poetic inversion echoing `v.8` (`altogether`), accurately mirrors `עַד־מְאֹד` + `נָצַל`. | Keep |
| `119:44` | `ODV` `for every age to come.` | Clean dynamic rendering of `לְעוֹלָם וָעֶד` avoiding 3-way collision. | Keep |
| `119:48` | `ODV` `in devotion` after `lift my hands`; repeats `which I have loved` (`v.47`). | MT genuinely repeats `אֲשֶׁר אָהָבְתִּי`; `in devotion` conveys posture of `נָשָׂא כַפַּי` (`H3709`). | Keep |
| `119:49` | `OLV` `for upon it you have set my hope.` | Retains `2ms` divine agency of Piel `יִחַלְתָּנִי` (`you caused me to hope`). | Keep |
| `119:51` | Smooth English; verify genuine `LXX-B` blank. | Direct Swete CSV confirms `Swete 118:51 == ''` (parablepsis fusing `119:50bα` `ὅτι τὸ λόγιόν σου` onto `119:51b` `οὐκ ἐξέκλινα` inside `Swete 118:50`). | Keep |
| `119:53` | `OAV` `Raging-heat [Indignation]`. | Exact dual gloss for `זַלְעָפָה` (`H2152`). | Keep |
| **`119:56`** | `OAV` `that [for] your precepts I have guarded.` reads like preposition `for` before `your precepts`. | Genuine ambiguity! `כִּי` (`H3588`) is explicative `that` or causal `because` (per `exegetical_note`). | **EDIT #5 (`OAV`)** |
| `119:57` | `OAV` breaks after `I have said` while `OLV`/`ODV` break after `portion;`. | MT `rebi‘a` rests on `אָמַרְתִּי` (no `atnah` in 5-word verse); `OAV` mirrors Masoretic accent while `OLV`/`ODV` match Swete/English cadence (both documented in note). | Keep |
| `119:66–67` | `OAV` `taste [judgment]`; `OAV` `I have kept` vs `OLV` `I observe`. | Accurate literal `טַעַם` (`H2940`) and valid Qatal gnomic present in `OLV`/`ODV`. | Keep |
| `119:70` | `ODV` `tallow`. | Clear, evocative modern noun for `חֵלֶב` (`H2459`). | Keep |
| `119:72` | `OLV` `thousands in gold and silver`; `ODV` `pieces of`. | Faithful idiom, avoids echoing KJV/ESV `thousands of gold and silver` in `OLV`. | Keep |
| `119:77` | `OLV` `compassion` (sg.) vs `OAV` `compassions` (pl.). | Natural English rendering of Hebrew plural `רַחֲמֶיךָ` (`H7356`). | Keep |
| `119:78` | `ODV` `subverting me with lies`. | Accurate vivid rendering of Piel `עִוְּתוּנִי` (`H5791`). | Keep |
| **`119:79`** | `OLV` drops `and` and `back`; L1 echoes ESV/NIV/NASB/NRSV (`May those who fear you turn to me,`). | Verified against Qere `וְיֹדְעֵי` and Swete `καὶ οἱ γινώσκοντες`. Restoring `turn back` and `and` removes echo and aligns closer to MT Qere. | **EDIT #6 (`OLV`)** |
| `119:80` | `OLV` `wholly blameless`. | Fair literary rendering of `תָּמִים` (`H8549`). | Keep |
| `119:82` | `OAV` `my eyes ... saying`. | Literal Hebrew infinitive `לֵאמֹר` (`OLV`: `asking`, `ODV`: `I ask`). | Keep |
| `119:83` | `OAV` `For` vs `OLV`/`ODV` `Though`. | Documents concessive `כִּי` (`H3588`) vs literal gloss `For`. | Keep |
| **`119:84`** | `OAV` L1 & `OLV` L1 identical once `[are the]` is stripped; verbatim KJV/NKJV/NASB/RSV echo (`How many are the days of your servant?`). | Genuine near-collision + commercial echo confirmed while preserving interrogative `כַּמָּה` (`H4100`). | **EDIT #7 (`OLV`)** |
| `119:85` | `OAV` `[people] who [are] not according-to your instruction.` | Transparently tracks difficult relative `אֲשֶׁר לֹא כְתוֹרָתֶךָ` (ambiguity explained in Pass 2A note). | Keep |
| `119:86, 88` | `OAV` `faithfulness` (nominal `אֱמוּנָה`); `OLV` `that I may keep` (cohortative `וְאֶשְׁמְרָה`). | Exact Hebrew fidelity in both verses. | Keep |

---

## 3. Itemized Before / After Edit Table (`7` Surgical Edits)

| # | Ref | Tier | Before | After | Source / Charter Rationale |
|---:|---|---|---|---|---|
| 1 | **`119:12`** | `OLV` | `Blessed are you, Yahweh;\nteach me your statutes!` | `Blessed are you, Yahweh;\ninstruct me in your statutes!` | Break punctuation-only L2 `OAV~OLV` collision (`teach me your statutes.` vs `!`) and harmonize `OLV` `לַמְּדֵנִי חֻקֶּיךָ` with `vv.26, 68`. |
| 2 | **`119:12`** | `ODV` | `Blessed are you, Yahweh—\nhelp me learn your statutes!` | `You are blessed, Yahweh—\nhelp me learn your statutes!` | Break punctuation-only L1 `OLV~ODV` collision (`Blessed are you, Yahweh;` vs `—`) with crisp dynamic phrasing for nominal `בָּרוּךְ אַתָּה יְהוָה`. |
| 3 | **`119:14`** | `OLV` | `In the way of your testimonies I have exulted,\nas much as over all riches.` | `I have exulted in the path of your testimonies,\nas much as over all riches.` | Break bracket-stripped L1 `OAV~OLV` collision (`In [the] way of your testimonies I have exulted,`), adopt natural English clause order, and harmonize `OLV` `path` (`vv.1, 30`). |
| 4 | **`119:30`** | `ODV` | `I have chosen the path of faithfulness,\nplacing your ordinances squarely before me.` | `I have chosen a life of faithfulness,\nplacing your ordinances squarely before me.` | Break punctuation-only L1 `OLV~ODV` collision (`I have chosen the path of faithfulness;` vs `,`) with warm dynamic English for `דֶּרֶךְ־אֱמוּנָה`. |
| 5 | **`119:56`** | `OAV` | `This has been to me,\nthat [for] your precepts I have guarded.` | `This has been to me,\nthat [because] your precepts I have guarded.` | Remove misleading `[for]` after `that` (flagged in Stage 1 blind read); `[because]` unambiguously glosses `כִּי`'s causal nuance alongside explicative `that`. |
| 6 | **`119:79`** | `OLV` | `May those who fear you turn to me,\nthose who know your testimonies.` | `May those who fear you turn back to me,\nand those who know your testimonies.` | Remove verbatim ESV/NIV/NASB/NRSV L1 echo (`May those who fear you turn to me,`) and accurately preserve Hebrew `יָשׁוּבוּ` (`turn back`) and Qere `וְיֹדְעֵי` (`and those who know`, matching Swete `καὶ οἱ γινώσκοντες`). |
| 7 | **`119:84`** | `OLV` | `How many are the days of your servant?\nWhen will you execute judgment upon my pursuers?` | `How many days remain for your servant?\nWhen will you execute judgment upon my pursuers?` | Break bracket-stripped L1 `OAV~OLV` collision (`How many [are the] days of your servant?`) and eliminate verbatim KJV/NKJV/NASB/RSV echo while preserving interrogative `כַּמָּה` (`H4100`). |

---

## 4. Hard Locks, Torah Synonyms & Charter v2.0 Verification (`119:1–88`)

| Check | Expected | Verified Post-Edit | Status |
|---|---|---|---|
| Poetic format & line parity | `88/88` `is_poetry: true`, `l_oav==l_olv==l_odv>=2` | `88/88` exact | **PASS** |
| `H3068` (`יְהֹוָה`) | `11` (`11 YHWH / 11 Yahweh / 11 Yahweh`) | `11` (`vv.1, 12, 31, 33, 41, 52, 55, 57, 64, 65, 75`) — `0 LORD` | **PASS** |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | **PASS** |
| **`H8451` (`תּוֹרָה`)** | `13/13` in `1–88`, `25/25` whole chapter | `13/13` (`OAV: instruction`, `OLV: law`, `ODV: instruction`); **`25/25` whole chapter** | **PASS** |
| **`H2617` (`חֶסֶד`)** | `4/4` (`vv.41, 64, 76, 88`) | `4/4` (`v.41 OLV` `your acts of steadfast love` preserved verbatim) | **PASS** |
| Other 7 Torah synonyms | `100%` distinct & consistent | `H5713` (`6`), `H5715` (`4`), `H6490` (`10`), `H2706` (`13`), `H2708` (`1`), `H4687` (`12`), `H4941` (`10`), `H1697` (`13` tok / `12` vv), `H565` (`8`) | **PASS** |
| `K/Q` (`119:79`) | `1/1` (`וידעו` / `וְיֹדְעֵי`) | All 3 tiers follow Qere `וְיֹדְעֵי`; note cites Ketiv, Qere & Swete `καὶ οἱ γινώσκοντες` | **PASS** |
| False `Sp2fs` (`119:11, 62`) | `2/2` translated `2ms` | Both `לָךְ` pausal `2ms` translated addressing God (`you`) | **PASS** |
| Swete LXX CSV (`118:1–88`) | `87/87` verbatim + `118:51` blank | **`87/87` exact character match (NFC)** + **`118:51 == ''`** confirmed | **PASS** |
| Pass 2A edits preserved | `6/6` verbatim | `vv.17, 27, 41, 51, 73, 85` — **`6/6` OK** | **PASS** |
| Vocative `O` | `0` | `0` | **PASS** |
| `shall` / `unto` / `lest` / archaisms | `0` | `0` | **PASS** |
| `ODV` contractions (excl. possessives) | `0` | `0` | **PASS** |
| Tier collisions (incl. punct-only & bracket-stripped) | `0` | **`0`** (down from `5` pre-edit!) | **PASS** |
| Straight ASCII quotes (`'`/`"`) | `0` | `0` | **PASS** |
| Curly quote balance | `100%` balanced | `100%` balanced (`v.70` `foes’` and `v.86` `adversaries’` are valid plural possessives) | **PASS** |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | **PASS** |
| Markdown `*`/`_` across all 4 fields | `0` | `0` | **PASS** |
| Doubled words | `0` | `0` | **PASS** |
| Unicode NFC | `100%` | `100%` | **PASS** |
| `auditor_model` | `""` | `""` | **PASS** |

---

## 5. Byte-Exact Preservation Guard (`vv.89–176` & `pericopes`)

| Slice | Pre-Edit SHA-256 | Post-Edit SHA-256 | Match |
|---|---|---|---|
| `verses[88:]` (`sort_keys=True`) | `f83b8a1f16ff808983f534fabd4ed9f9188258b8a6e1c5071607db4d61a47f5a` | `f83b8a1f16ff808983f534fabd4ed9f9188258b8a6e1c5071607db4d61a47f5a` | **IDENTICAL** |
| `pericopes` (`sort_keys=True`) | `b7b8758be8f1977a051a988eac0910a8e4b789ad991ef36536a7e65567ba04b5` | `b7b8758be8f1977a051a988eac0910a8e4b789ad991ef36536a7e65567ba04b5` | **IDENTICAL** |
| Raw EOF tail from `"verse": 89` | `c586a7d2aeb9f325216aa92c40efcd1c76db098f68d6c2dc6cf9d80f246b9cb6` | `c586a7d2aeb9f325216aa92c40efcd1c76db098f68d6c2dc6cf9d80f246b9cb6` | **IDENTICAL** |

---

## 6. Official Post-Edit Verifier Output

```text
verify_wisdom.verify_range('PSA', [119]):
{'book': 'PSA', 'chapters': 1, 'verses': 176, 'issues': ['PSA 119: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 24, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 24, 'olv_yahweh': 24, 'odv_yahweh': 24, 'poetry': 176, 'sheol_ok': 0, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}

export_bible.audit_ot_chapter('PSA', 119, src, tr):
([], [])
```
