# Pass 3 Two-Stage Blind Back-Translation Audit — Numbers 19–20 (`NUM 19–20`)

- **Scope:** `translations/ot/NUM/ch_19.json` (22 verses, 346 WLC tokens) and `translations/ot/NUM/ch_20.json` (29 verses, 418 WLC tokens) — **51 verses, 764 WLC tokens**
- **Protocol:** Strict Two-Stage Blind Back-Translation (Stage 1 drafted solely from `OLV`/`ODV` before viewing any WLC Hebrew, Swete LXX, `OAV`, `exegetical_note`, glossary, brief, or prior audit; Stage 2 adversarial comparison against all primary/secondary sources)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_13_24.md`, Pass 2A (`OT_NUM_19_20_fidelity_audit.md`), and Pass 2B (`OT_NUM_19_20_literary_audit.md`)
- **`auditor_model` Stamp (BOTH files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Total Pass 3 Surgical Edits Applied:** **8 verse-tier edits** (`ch_19.json`: **5 edits** — `1 OLV`, `4 ODV`; `ch_20.json`: **3 edits** — `3 ODV`; `0 OAV`, `0 exegetical_note`)
- **Automated Gate Status:** `export_bible.audit_ot_chapter('NUM', 19)` → **0 errors, 0 warnings**; `export_bible.audit_ot_chapter('NUM', 20)` → **0 errors, 0 warnings**

---

## 1. Stage 1 Blind Back-Translation Summary (Locked Before Stage 2)

Stage 1 extracted **strictly `literary` (`OLV`) and `dynamic` (`ODV`)** texts for all 51 verses (`NUM 19:1–22`, `20:1–29`) and locked independent Hebrew reconstructions and anomaly flags prior to reading `data/ot/NUM/`, `OAV`, or `exegetical_note`.

### Primary Blind Flags Raised in Stage 1 → Stage 2 Verification

| Ref | Stage 1 Blind Flag | Stage 2 Source Finding | Action |
| :---: | :--- | :--- | :---: |
| **`19:2`** | `ODV` adds `"lasting"` before `"regulation"` — verify whether `עוֹלָם` is present | **GENUINE DRIFT:** WLC `זֹאת חֻקַּת הַתּוֹרָה` (LXX `Αὕτη ἡ διαστολὴ τοῦ νόμου`) has **no `עוֹלָם`** (`H5769` enters at `19:10, 21`). | **EDITED (`ODV`)** |
| **`19:3`** | Verify 2pl vs 2sg `"Give her"` and impersonal vs passive `"led/slaughtered"` | WLC `וּנְתַתֶּם` (2mp), impersonal `וְהוֹצִיא … וְשָׁחַט` (LXX plural `ἐξάξουσιν … σφάξουσιν`). Accurately preserved. | Keep |
| **`19:4`** | `ODV` `"dip his finger in"` vs `OLV` `"take … on his finger"` — verify `לָקַח` vs `טָבַל` | **GENUINE DRIFT:** WLC uses **`וְלָקַח`** (`H3947` *take*), **NOT** `טָבַל` (`H2881` *dip*, reserved for `19:18`). Matches `LEV 4:25, 30, 34` (`ODV` `"take"`). | **EDITED (`ODV`)** |
| **`19:9, 17`** | Check `מֵי נִדָּה` and `חַטָּאת הִוא` gloss consistency | Locked `water for impurity` (`OLV`) / `water of cleansing` (`ODV`) and `purification offering` (`OLV`/`ODV`); zero `"impure water"`. | Keep |
| **`19:12`** | Verify `OLV` `"with it"` antecedent and conditional clause wording | Matches Swete LXX harmonization (`on the third day and on the seventh day`); `OAV` retains MT zaqef qatan; `19:12` note explains cleanly. | Keep |
| **`19:13`** | Check if `אֲשֶׁר־יָמוּת` (`who dies`) is subsumed | Subsumed idiomatically by `corpse` / `dead body`; `OAV` preserves `who dies`. Zero meaning loss. | Keep |
| **`19:16` vs `19:18`** | `ODV` `"killed by the sword"` (`19:16`) vs `"killed by violence"` (`19:18`) | **VERIFIED ACCURATE:** WLC `19:16` has `בַּחֲלַל־חֶרֶב` (*sword*); `19:18` has bare `בֶחָלָל` (*slain*, no `חֶרֶב`). | Keep |
| **`19:19`** | Check `וְטָהֵר בָּעָרֶב` (`"by evening"` vs `"at evening"`) | **GENUINE PRECISION DRIFT:** Hebrew `בָּעָרֶב` marks the **sunset transition (`at evening`)**, whereas `"by evening"` suggests prior completion; `OAV`, `LEV 23:32`, and `19:19` note all read **`at evening`**. | **EDITED (`OLV` + `ODV`)** |
| **`19:20`** | `ODV` `"refuses to undergo purification"` vs `OLV` `"does not purify himself"` | **GENUINE DRIFT:** WLC `וְלֹא יִתְחַטָּא` (LXX `καὶ μὴ ἀφαγνισθῇ`) is **simple negation** (covering neglect as well as defiance), NOT `מָאֵן` (*refuse*). Harmonizes with `19:12–13` `ODV` (`fails to`). | **EDITED (`ODV`)** |
| **`20:8`** | Verify `"plenty to drink"` and `"that rock"` in `ODV`; check `2pl`/`2sg` speaking vs striking | **GENUINE DRIFT on `"plenty"`:** WLC `וְהִשְׁקִיתָ` (`H8248`) has **no `רַב` / quantitative modifier** (`מַיִם רַבִּים` enters at `20:11`). `"that rock"` retained as natural spoken deixis; speaking (`וְדִבַּרְתֶּם`) vs striking (`20:11`) crystal clear. | **EDITED (`ODV`)** |
| **`20:10`** | Verify `1pl` `נוֹצִיא` and subject of `וַיֹּאמֶר` | Faithful (`Are we to bring` / `Must we bring`; `he`/`Moses said to them`). | Keep |
| **`20:12–13`** | Verify `2pl` verdict, `treat me as holy`, `Meribah`, and `among them` | 100% preserved from Pass 2A; exact `בָּם` alignment (`among them`). | Keep |
| **`20:14–19`** | Verify `King’s Highway`, `מַלְאָךְ`, `1pl`→`1sg` shift, `אֵין־דָּבָר` | All verified accurate against WLC & Swete LXX (`20:19` `מִכְרָם` = `its price` for mass noun water). | Keep |
| **`20:20`** | `ODV` `"show of military might"` vs `OLV` `"a strong hand"` | **GENUINE DRIFT:** WLC `וּבְיָד חֲזָקָה` (*strong hand*, Exodus echo) denotes **actual coercive military force**, not merely a `"show"` / display. | **EDITED (`ODV`)** |
| **`20:23`** | `ODV` `"near the border"` vs `OLV` `"on the border"` | **GENUINE DRIFT:** WLC `עַל־גְּבוּל` (`H5921`) and Swete LXX `ἐπὶ τῶν ὁρίων` denote **`on the border`** (cf. `NUM 33:37` `בִּקְצֵה אֶרֶץ אֱדוֹם`), not *near*. | **EDITED (`ODV`)** |
| **`20:24–29`** | Verify `עַמָּיו` (`people`/`ancestors`), `יֵאָסֵף` order, `priestly garments`, `saw`/`realized`, `wept`/`mourned` | All verified faithful; `20:26` unpacks abbreviated `יֵאָסֵף` transparently while `OAV` retains literal brevity. | Keep |

---

## 2. Final Governance, Quote, Ratio & Verification Matrix

| Check | `NUM 19` | `NUM 20` | Gate / Target | Status |
| :--- | :---: | :---: | :--- | :---: |
| Verses (src / tr) | 22 / 22 | 29 / 29 | Exact 1:1 | PASS |
| WLC Tokens | 346 | 418 | Match `brief_13_24.md` §1 | PASS |
| `H3068` (`יהוה`) exact map | **4×** (`vv. 1, 2, 13, 20`) | **10×** (`vv. 3, 4, 6, 7, 9, 12, 13, 16, 23, 27`) | `4 + 10 = 14`; `OAV=YHWH`, `OLV/ODV=Yahweh` | PASS |
| All-caps `LORD` in main tiers | 0 | 0 | Zero | PASS |
| Single brackets `[...]` in `OLV`/`ODV` | 0 | 0 | Zero | PASS |
| Straight ASCII quotes (`'`/`"`) | 0 | 0 | Zero | PASS |
| Curly double quote balance (`“ ”`) | `OAV 1/1`, `OLV 1/1`, `ODV 1/1` | `OAV 9/9`, `OLV 9/9`, `ODV 9/9` | 100% balanced | PASS |
| Notes curly single quotes | `125 ‘` / `139 ’` (0 unclosed) | `155 ‘` / `196 ’` (0 unclosed) | 0 unclosed `‘` | PASS |
| Stray markdown `*` / `_` | 0 | 0 | Zero | PASS |
| `ODV` `\bshall\b` / contractions | 0 / 0 | 0 / 0 | Zero | PASS |
| Doubled adjacent words | 0 | 0 | Zero | PASS |
| English/Hebrew word ratio (`0.85–4.2`) | `OAV 1.29–2.91` (avg `2.16x`)<br>`OLV 1.00–2.59` (avg `1.84x`)<br>`ODV 1.00–2.71` (avg `1.91x`) | `OAV 1.20–2.60` (avg `1.92x`)<br>`OLV 1.00–2.30` (avg `1.68x`)<br>`ODV 1.00–2.27` (avg `1.71x`) | Strictly `0.85–4.2` | PASS |
| `auditor_model` stamp | Exact required string | Exact required string | Match prompt verbatim | PASS |
| `export_bible.audit_ot_chapter` | **`0 errors, 0 warnings`** | **`0 errors, 0 warnings`** | `0 / 0` | PASS |

---

## 3. Itemized Pass 3 Surgical Edits (8 Total)

### 3.1 Numbers 19 (`ch_19.json` — 5 Edits: `1 OLV`, `4 ODV`)

| # | Ref | Tier | Before | After | Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `19:2` | `ODV` | `“This is the lasting regulation of the law that Yahweh has commanded:` | `“This is the regulation of the law that Yahweh has commanded:` | No `עוֹלָם` (`H5769`) in WLC or LXX (`19:2`); `עוֹלָם` enters at `19:10, 21`. |
| 2 | `19:4` | `ODV` | `Then Eleazar the priest must dip his finger in some of her blood and sprinkle it seven times toward the front of the tent of meeting.` | `Then Eleazar the priest must take some of her blood on his finger and sprinkle it seven times toward the front of the tent of meeting.` | WLC reads `וְלָקַח` (`H3947` *take*), not `טָבַל` (`H2881` *dip*, `19:18`); aligns with `LEV 4:25, 30, 34`. |
| 3 | `19:19` | `OLV` | `and by evening he shall be clean.` | `and at evening he shall be clean.` | Exact sunset transition for WLC `וְטָהֵר בָּעָרֶב`; matches `OAV`, `LEV 23:32`, and `19:19` note. |
| 4 | `19:19` | `ODV` | `and by evening he will be clean.` | `and at evening he will be clean.` | Exact sunset transition for WLC `וְטָהֵר בָּעָרֶב`; matches `OLV`, `OAV`, and `19:19` note. |
| 5 | `19:20` | `ODV` | `However, if anyone becomes unclean and refuses to undergo purification, that person must be cut off from the assembly,` | `However, if anyone becomes unclean and fails to undergo purification, that person must be cut off from the assembly,` | WLC `וְלֹא יִתְחַטָּא` (LXX `καὶ μὴ ἀφαγνισθῇ`) is simple negation, not willful refusal (`מָאֵן`); matches `19:12–13` `ODV`. |

### 3.2 Numbers 20 (`ch_20.json` — 3 Edits: `3 ODV`)

| # | Ref | Tier | Before | After | Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 6 | `20:8` | `ODV` | `giving both the community and their livestock plenty to drink.”` | `giving both the community and their livestock water to drink.”` | Removes unsourced `"plenty"` (`וְהִשְׁקִיתָ` `H8248` simply means *give drink*; abundance enters in `20:11`). |
| 7 | `20:20` | `ODV` | `Then Edom marched out against Israel with a massive army and a show of military might.` | `Then Edom marched out against Israel with a massive army and strong force.` | `וּבְיָד חֲזָקָה` (*strong hand*, Exodus echo) denotes actual military force, not merely a *show* / display. |
| 8 | `20:23` | `ODV` | `At Mount Hor, near the border of the land of Edom, Yahweh said to Moses and Aaron:` | `At Mount Hor, on the border of the land of Edom, Yahweh said to Moses and Aaron:` | WLC `עַל־גְּבוּל` and LXX `ἐπὶ τῶν ὁρίων` mean *on the border* (cf. `NUM 33:37`), matching `OAV`, `OLV`, and `20:23` note. |

---

## 4. Untouched Scope & Final Certification

- **Untouched:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`, `data/ot/glossary_pentateuch.json`, `data/ot/NUM/`.
- **Stage 1 Locked Scratch Record:** `<local-path>`.
- **Verdict:** **PASS (5-Pass Committee Complete & Stamped).** Numbers 19–20 pass full blind back-translation fidelity, source-text accuracy, glossary lock integrity, verified Qumran/LXX alignment, clean-room originality, and `export_bible.audit_ot_chapter` (`0 errors, 0 warnings`).
