# Pass 3 — Two-Stage Blind Back-Translation Audit: Deuteronomy 22–23 (`DEU 22–23`)

- **Scope:** `DEU 22:1–29` (29 vv, 437 WLC tokens) + `DEU 23:1–26` (26 vv, 339 WLC tokens) = **2 chapters, 55 verses, 776 WLC tokens**
- **Edited Files:** `json/ot/DEU/ch_22.json`, `json/ot/DEU/ch_23.json`
- **Translator Model:** `Gemini Neon (XHigh)`
- **Final `auditor_model` Stamp (BOTH files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_12_26.md`, `exports/audit/OT_DEU_22_23_fidelity_audit.md` (Pass 2A), `exports/audit/OT_DEU_22_23_literary_audit.md` (Pass 2B)
- **Final Automated Gate Status:** `export_bible.audit_ot_chapter('DEU', 22)` = **0 errors, 0 warnings**; `export_bible.audit_ot_chapter('DEU', 23)` = **0 errors, 0 warnings**
- **Total Surgical Edits Applied:** **5 tier edits** across **4 verses** (**2** in `ch_22.json`, **3** in `ch_23.json`)

---

## 1. Two-Stage Blind Protocol Execution

1. **Stage 1 (Strictly Blind):** Extracted **ONLY** `literary` (`OLV`) and `dynamic` (`ODV`) English text for all 55 verses of `DEU 22–23` prior to viewing any Hebrew (`data/ot/DEU/`), `analytical` (`OAV`), `exegetical_note`, glossary, brief, or prior audit report. Independently reconstructed the implied Hebrew syntax, lexical distinctions, tense/number, and polarity purely from English and locked all blind notes and flags before opening Stage 2 sources (`scratch/stage1_blind_deu_22_23.md`).
2. **Stage 2 (Adversarial Comparison):** Compared every locked Stage 1 blind reconstruction across all 55 verses directly against WLC Hebrew, `OAV`, Swete LXX (including `ch_23` triple offset & `23:24–25` swap), SP, verified Qumran/DSS bounds, Pentateuch glossary locks, and Passes 2A/2B. Every genuine drift, polarity ambiguity, or lexical inconsistency caught blindly was surgically corrected; intentional idiomatic renderings accurately documented in `exegetical_note` were left untouched.

---

## 2. Final Hard-Lock & Automated Verification Matrix

| Gate | `DEU 22` | `DEU 23` | Combined | Status |
| :--- | :---: | :---: | :---: | :---: |
| Verses / WLC Tokens | 29 / 437 | 26 / 339 | 55 / 776 | PASS |
| Surgical Edits Applied (Pass 3) | 2 (`ODV`: `22:16, 19`) | 3 (`OLV`: `23:15, 22`; `ODV`: `23:15`) | **5** | PASS |
| `H3068` (`יהוה`) `OAV=YHWH` / `OLV=Yahweh` / `ODV=Yahweh` | 1 / 1 / 1 (`22:5#14`) | 16 / 16 / 16 | **17 / 17 / 17** | PASS |
| Forbidden all-caps `LORD` | 0 | 0 | 0 | PASS |
| `H113` (`אָדוֹן`, human master) | 0 | 2 (`23:16` bis → lowercase `his master` all 3 tiers) | **2 / 2** | PASS |
| Poetry (`is_poetry: true` / `\n`) | 0 / 0 | 0 / 0 | 0 / 0 | PASS |
| Masoretic *Ketiv/Qere* (`young-woman` / `young woman` + `Ketiv`/`Qere` in note) | **11 / 11 vv (13 pairs)** | 0 / 0 | **11 / 11** | PASS |
| `ODV` `\bshall\b` / Contractions | 0 / 0 | 0 / 0 | 0 / 0 | PASS |
| Single `[...]` in `OLV` / `ODV` | 0 | 0 | 0 | PASS |
| Straight ASCII quotes (`'` / `"`) | 0 | 0 | 0 | PASS |
| Double curly quotes (`“`/`”`) balance | `OAV 2/2`, `OLV 2/2`, `ODV 2/2`, `note 0/0` | `0/0` all fields | 100% balanced | PASS |
| Single curly quotes (`‘`/`’`) stack balance | 0 issues across all fields (nested `22:17` OK) | 0 issues across all fields | 100% balanced | PASS |
| Stray markdown `*` / `_` / Doubled adjacent words | 0 / 0 | 0 / 0 | 0 / 0 | PASS |
| Word-ratio range (`0.85–4.20` gate) | `1.20` (`22:12` `ODV`) – `3.22` (`22:27` `ODV`) | `1.16` (`23:11` `ODV`) – `3.17` (`23:25` `OAV`) | All in bounds | PASS |
| `export_bible.audit_ot_chapter` | **`0 errors, 0 warnings`** | **`0 errors, 0 warnings`** | **`0 / 0`** | PASS |
| `auditor_model` stamp | Exact Pass 3 committee string | Exact Pass 3 committee string | Stamped | PASS |

---

## 3. Itemized Surgical Edits Applied (`5` Total — All Genuine Blind-Test Catches)

| # | File | Ref | Tier | Before | After | Blind-Audit & Source Rationale |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| 1 | `ch_22.json` | `22:16` | `ODV` | `...and now he dislikes her` | `...and now he has turned against her` | Restores legal weight of `וַיִּשְׂנָאֶהָ` (`שָׂנֵא` H8130 — marital alienation/rejection, not mere mild dislike) and aligns `ODV` `22:16` verbatim with `ODV` `22:13` (`turns against her`). Flows cleanly into v. 17 (`and has made false accusations against her`). |
| 2 | `ch_22.json` | `22:19` | `ODV` | `...because this man has publicly disgraced an Israelite virgin.` | `...because this man has publicly slandered an Israelite virgin.` | Precision fix for `כִּי הוֹצִיא שֵׁם רָע` (*brought out an evil name / defamed*): `publicly disgraced` blurs false accusation with actual disgrace, whereas `publicly slandered` preserves the falsity of the charge and aligns with v. 14 (`trumped-up charges ... to ruin her reputation`). |
| 3 | `ch_23.json` | `23:15` | `OLV` | `Therefore your camp shall be holy, so that he sees nothing indecent among you and turns away from you.` | `Therefore your camp shall be holy, so that he sees nothing indecent among you and does not turn back from you.` | **Major polarity catch!** Blind reading exposed that `so that he sees nothing indecent among you and turns away from you` parses ambiguously as positive purpose (*so that he does turn away*). Adding `does not` clarifies the negated purpose scope of `וְלֹא־יִרְאֶה ... וְשָׁב`, and `turn back` faithfully renders `וְשָׁב מֵאַחֲרֶיךָ` (*turn back from behind you*). Preserves Eden-echoing `walks`, `עֶרְוַת דָּבָר` (`nothing indecent`), and zero commercial echo. |
| 4 | `ch_23.json` | `23:15` | `ODV` | `Keep your camp holy, so that nothing indecent appears among you to drive him away from you.` | `Keep your camp holy, so that he sees nothing indecent among you and does not turn back from you.` | **Major agency/causative catch!** Stage 1 blind back-translation flagged both the passive drop of Yahweh as seeing subject (`nothing indecent appears` vs. `וְלֹא־יִרְאֶה בְךָ`) and the causative agency shift (`to drive him away from you` vs. Yahweh’s own withdrawal `וְשָׁב מֵאַחֲרֶיךָ`). Restores direct divine subject/gaze/decision while keeping Eden `walks`, `nothing indecent`, and zero NIV echo (`will not see ... and turn away`). |
| 5 | `ch_23.json` | `23:22` | `OLV` | `...for Yahweh your God will surely require it of you, and you would incur guilt.` | `...for Yahweh your God will surely require it of you, and sin would be charged to you.` | **Exact lexical-antithesis catch!** Caught purely from blind reading: WLC repeats identical wording `וְהָיָה בְךָ חֵטְא` (`23:22`) vs. `לֹא־יִהְיֶה בְךָ חֵטְא` (`23:23`). `OLV` previously switched `guilt` (v. 22) → `sin` (v. 23), breaking the `חֵטְא` pair. Restoring `and sin would be charged to you` mirrors v. 23 (`no sin will be charged to you`) exactly (`OAV` and `ODV` already preserve `sin` in both) with zero ESV echo. |

---

## 4. Stage 1 Blind Flag Disposition (Complete Check of All Flagged Verses)

| Verse(s) | Stage 1 Blind Flag | Stage 2 Verification | Disposition |
| :--- | :--- | :--- | :--- |
| `22:1, 4` | Plural `them` (`OLV`) vs. sg. `it` (`ODV`) | WLC `נִדָּחִים`/`מֵהֶם`/`תְּשִׁיבֵם` (v. 1) & `נֹפְלִים`/`מֵהֶם` (v. 4); `ODV` natural sg. for `X or Y` | Accurate — kept |
| `22:9` | Verify `תִּקְדַּשׁ` 3fs & `forfeited to the sanctuary` | WLC `תִּקְדַּשׁ` = Qal 3fs (OSHB `HVqi2fs` mis-tag overridden); sg. subj. `הַמְלֵאָה` | Accurate — kept |
| `22:12` | `attach` vs. `make for yourself` (`לָּךְ`) | Idiomatic `OLV`/`ODV`; `OAV` retains `make for yourself` | Accurate — kept |
| `22:13` | `שָׂנֵא` rendered `turns against her` | Standard legal Hebrew marital alienation (`21:15; 22:13; 24:3`), documented in note | Accurate — kept |
| `22:16` | `ODV` weakens `וַיִּשְׂנָאֶהָ` to `dislikes her` | Confirmed inconsistency with `22:13` `ODV` | **Edited (#1)** |
| `22:17` | `ODV` `wedding cloth` for `הַשִּׂמְלָה` | Accurate Tier 3 unpacking matching apparatus; nested quotes balanced | Accurate — kept |
| `22:19` | `ODV` `publicly disgraced` for `הוֹצִיא שֵׁם רָע` | Slightly blurs false defamation vs. actual disgrace | **Edited (#2)** |
| `22:26` | Does `OLV`/`ODV` drop `נֶפֶשׁ` in `וּרְצָחוֹ נֶפֶשׁ`? | Idiomatic Hebrew homicide accusative; `OAV` keeps `[as to] life`; `OLV`/`ODV` `murders him` | Accurate — kept |
| `23:5` | `שָׂכַר` 3ms (`he hired`) vs. `OLV`/`ODV` `they hired` | Matches Swete LXX `ἐμισθώσαντο`; `OAV` keeps `he hired`; shift noted | Accurate — kept |
| `23:9` | Check `לָהֶם` nuance in `OLV` | Faithful idiomatic English preserving MT word order | Accurate — kept |
| `23:10` | `ODV` adds `or defiling` to `דָּבָר רָע` | Accurately previews both moral and ritual impurity laws (`vv. 11–15`) | Accurate — kept |
| `23:14` | Verify `אֲזֵנֶךָ` (OT hapax `H240`) | Rendered `gear` / `equipment`; LXX `ζώνης` documented | Accurate — kept |
| `23:15` | `OLV` polarity ambiguity & `ODV` causative shift (`וְשָׁב מֵאַחֲרֶיךָ`) | Both genuine meaning/polarity drifts confirmed against WLC | **Edited (#3, #4)** |
| `23:19` | `ODV` unpacks `מְחִיר כֶּלֶב` as `male prostitute` | Deliberate Tier 3 unpacking explicitly noted; `OAV`/`OLV` keep `price of a dog` | Accurate — kept |
| `23:22–23` | `OLV` breaks `חֵטְא` pair (`guilt` vs. `sin`) | Confirmed identical `וְהָיָה בְךָ חֵטְא` / `לֹא־יִהְיֶה בְךָ חֵטְא` | **Edited (#5)** |
| `23:24` | `נְדָבָה` reduced to adverb `freely` | Valid adverbial accusative (`voluntarily`); `OAV` keeps noun `freewill-offering` | Accurate — kept |

---

## 5. Mandatory Matrix, K/Q & Prior-Pass Preservation Checks

- **ALL 11 *Ketiv/Qere* verses (`22:15, 16, 20, 21, 23, 24, 25, 26, 27, 28, 29`):** Verified `young-woman` (`OAV`) / `young woman` (`OLV`/`ODV`) + explicit `Ketiv` and `Qere` in every `exegetical_note` (**11/11 PASS**).
- **`22:22–29` sexual-assault verb matrix:**
  - `22:25`: `seizes [overpowers]` (`OAV`), `seizes her by force` (`OLV`), `overpowers her` (`ODV`) — **PASS**.
  - `22:26`: `murders him` (all 3 tiers) — **PASS**.
  - `22:28`: `seizes [lays-hold-of]` (`OAV`), `seizes her` (`OLV`/`ODV`); `0` `seduces` — **PASS**.
  - `22:24` & `22:29`: `violated` (all 3 tiers) — **PASS**.
- **`23:3` `מַמְזֵר`:** `0` `bastard` across all main tiers — **PASS**.
- **`23:15` `עֶרְוַת דָּבָר`:** `anything indecent` (`OAV`), `nothing indecent` (`OLV`/`ODV`) — **PASS**.
- **`23:16–17` `H113` & slave asylum:** lowercase `his master` (`2×`) across all 3 tiers — **PASS**.
- **`23:20–21` interest:** `charge-interest` / `charge interest` across all 3 tiers — **PASS**.
- **`23:25–26` gleaning & `ch_23` LXX triple offset:** Verified intact (`heads of grain`, `sickle`, `container`/`basket`, exact swap citations at `23:25–26`) — **PASS**.
- **All 4 Pass 2A fixes preserved verbatim:** `22:2` `inquires after it`, `22:8` `in your [sg.] house`, `23:5` `Moabites living in Ar`, `23:17` `οὐ θλίψεις αὐτόν` — **PASS**.
- **Untouched Scope Confirmed:** Only `translations/ot/DEU/ch_22.json`, `translations/ot/DEU/ch_23.json`, and this report were modified/created. Zero edits to `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..21, 24..34.json`, or `glossary_pentateuch.json`.
