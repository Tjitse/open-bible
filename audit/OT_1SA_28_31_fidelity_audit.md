# Pass 2A Fidelity & Lexical Audit Report — 1 Samuel 28–31 (`1SA 28–31`)

> **Batch:** B8 — Endor, Aphek, Ziklag & Mount Gilboa (`ch_28.json` – `ch_31.json`, `4` chapters, `80` prose verses, `1,338` WLC/OSHB tokens)
> **Auditor Role:** Pass 2A Fidelity & Lexical Auditor (`auditor_model` intentionally left `""` for Pass 3 sign-off)
> **Governance:** `CHARTER.md` (v2.0), `data/ot/1SA/brief_1SA.md`, `data/ot/glossary_historical.json` (`183` locked entries)
> **Base & Witness Sources:** MT/WLC (`openscriptures/morphhb`, `1Sam.xml`), Swete LXX (`1909–1930`, Codex Vaticanus `[B]`), BDB (`1906`) / Strong’s (`1894`), `4QSamᵃ` (`4Q51`, *DJD XVII*)
> **Verification Gate:** **`0 errors, 0 warnings`** across all 4 chapters (`export_bible.audit_ot_chapter`)

---

## 1. Quantitative Verification Summary

| Chapter | Verses | Tokens | WLC `is_paragraph_start` | `H3068` (`src/OAV/OLV/ODV`) | `H430` | `K/Q` (v/p) | `Sp2fs` (true / pausal `2ms`) | Swete LXX | Poetry / `\n` | Word-Ratio Range | `errors` / `warnings` |
|---:|---:|---:|---|---:|---:|---:|---|---:|---:|---|---:|
| **`ch_28`** | `25` | `431` | `1, 3, 15, 16` | **`11 / 11 / 11 / 11`** (vv. 6×2, 10×2, 16, 17×2, 18×2, 19×2) | `2` (vv. 13, 15) | `1/1` (`28:8`) | `2` (`28:8, 10`) / **`1` (`28:11`)** | `25/25` | `0 / 0` | `[1.21, 2.91]` | **`0 / 0`** |
| **`ch_29`** | `11` | `218` | `1, 4, 6, 8` | **`1 / 1 / 1 / 1`** (v. 6) | `1` (v. 9) | `1/1` (`29:5`) | `0` / **`1` (`29:10`)** | `11/11` | `0 / 0` | `[1.57, 2.62]` | **`0 / 0`** |
| **`ch_30`** | `31` | `487` | `1, 7, 13, 22, 23, 25, 26, 29` | **`4 / 4 / 4 / 4`** (vv. 6, 8, 23, 26) | `2` (vv. 6, 15) | `1/1` (`30:6`) | `0 / 0` | `31/31` | `0 / 0` | `[1.00, 3.62]` | **`0 / 0`** |
| **`ch_31`** | `13` | `202` | `1, 8` | **`0 / 0 / 0 / 0`** | `0` | `0/0` | `0 / 0` | `13/13` | `0 / 0` | `[1.00, 2.27]` | **`0 / 0`** |
| **Total** | **`80`** | **`1,338`** | **`18`** | **`16 / 16 / 16 / 16`** | **`5`** | **`3/3`** | **`2` true / `2` pausal `2ms`** | **`80/80`** | **`0 / 0`** | **`[1.00, 3.62]`** | **`0 / 0`** |

### Formatting, Hygiene & Charter Lock Checklist
- **Divine Name Lock (`CHARTER.md` §5.1):** `ch_28..30` strictly `16/16/16` (`OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`, `0` cross-tier leaks, `0` all-caps `LORD`). **`ch_31` strictly `0/0/0` across all three tiers (including `ODV`).**
- **Poetry & Prose Lineation:** `80/80` verses (including the `29:5` inline victory-refrain citation) have `is_poetry: false` and `0` `\n` line breaks.
- **Quotes, Brackets & Markdown:** `0` straight ASCII quotes (`'`/`"`); `100%` chapter-level balanced curly quotes (`export_bible.check_curly_balance`); `0` single `[...]` in `OLV`/`ODV`; `0` stray `*`/`_` in `exegetical_note`.
- **ODV Register Lock:** `0` occurrences of `shall`, `0` English contractions, `0` archaic pronouns (`thou`/`thee`/`thy`/`thine`).
- **Word Ratios:** Every verse across all three tiers sits well inside `[0.85, 4.20]` (actual range `[1.00, 3.62]`).
- **Public Apparatus Cleanliness:** `0` internal filenames or raw JSON keys (`brief_*.md`, `has_lxx_text`, `CHARTER.md`, `JSON`, `offset`, `morphhb`, `ch_28..31`).
- **Scope Integrity:** `auditor_model` left `""` across all four chapter files. Only `ch_28..31.json` were modified.

---

## 2. Itemized Surgical Edits Applied (`9` replacements across `8` verse-field sites in `4` chapters)

| # | Ref | Tier / Field | Before | After | Audit Rationale |
|---:|---|---|---|---|---|
| 1 | `28:4` | `ODV` | `marched north, and set up camp at Shunem` | `marched in, and set up camp at Shunem` | Fidelity: MT reads bare `וַיָּבֹאוּ` (“came”) without an explicit compass direction; Aphek is not introduced until `29:1`. |
| 2 | `28:19` | `exegetical_note` | `μετὰ σοῦ πεσοῦνται (‘will fall with you’)` | `μετὰ σοῦ πεσοῦνται (literally ‘with you will fall,’ likely an inner-Greek slip for μετ᾽ ἐμοῦ ‘with me’ plus added ‘will fall’)` | Text-critical precision: clarifies the awkward literal Greek (`μετὰ σοῦ`, not `μετ᾽ ἐμοῦ`). |
| 3 | `29:3` | `ODV` | `He has been with me now for over a year,` | `He has been with me now for months, even years,` | Fidelity: reflects MT idiom `זֶה יָמִים אוֹ־זֶה שָׁנִים` directly without importing `27:7`’s sixteen-month calculation into Achish’s mouth. |
| 4 | `29:4` | `OAV` | `were wroth against him` | `were angry against him` | Clean-room / register: replaces archaic KJV diction (*wroth*) for `וַיִּקְצְפוּ` (`H7107`). |
| 5 | `29:4` | `OAV` | `[the] heads of these men?` | `[the] heads of those men?` | Demonstrative fidelity: `הָאֲנָשִׁים הָהֵם` (`H1992`) is distal *those*, distinct from proximal `הָאֵלֶּה` in `29:3`. |
| 6 | `29:5` | `OLV` | `‘Saul has slain his thousands, and David his ten thousands’?”` | `‘Saul has felled his thousands, and David his ten thousands’?”` | Cross-chapter refrain lock & clean-room fix: aligns verbatim with `1SA 18:7` and `21:12` (`felled`), eliminating KJV/ESV/NRSV *slain* echo. |
| 7 | `29:5` | `ODV` | `‘Saul has struck down his thousands, and David his tens of thousands’?”` | `‘Saul has cut down his thousands, and David his tens of thousands’?”` | Cross-chapter refrain lock: aligns verbatim with `1SA 18:7` and `21:12` (`cut down`). |
| 8 | `30:19` | `OLV` | `David brought back all.` | `David brought it all back.` | Literary prose cadence: smooths clipped closing phrase while faithfully translating `הַכֹּל הֵשִׁיב דָּוִד`. |
| 9 | `31:2` | `exegetical_note` | `Abinadab corresponds to Ishvi in 14:49 (transmitted as Ἰωναδὰβ in Swete LXX [B])` | `Abinadab is traditionally identified with Ishvi in 14:49 (or represents a son omitted from that earlier list; transmitted as Ἰωναδὰβ in Swete LXX [B])` | Historical precision: acknowledges unsettled scholarly identification rather than stating it as unqualified fact. |

*(Count note: 9 individual text replacements across 8 verse-field sites in 4 chapter files.)*

---

## 3. Core Audit Verification Checks

### 3.1 Masoretic *Ketiv/Qere* Hard Lock (`3/3`)
| Ref | *Ketiv* (written) | *Qere* (read — primary tiers) | Status |
|---|---|---|---|
| **`28:8`** | `קסומי` | `קָסֳמִי` (2fs Qal impv. *divine!*) | ✅ Primary tiers follow *Qere*; both `Ketiv` and `Qere` explicitly documented in `exegetical_note`. |
| **`29:5`** | `ברבבתו` | `בְּרִבְבֹתָיו` (*his ten thousands*) | ✅ Primary tiers follow *Qere*; both `Ketiv` and `Qere` explicitly documented in `exegetical_note`. |
| **`30:6`** | `בנו` | `בָּנָיו` (*his sons*) | ✅ Primary tiers follow *Qere*; both `Ketiv` and `Qere` explicitly documented in `exegetical_note`. |

### 3.2 `Sp2fs` Pausal `2ms` Overrides vs. Genuine `2fs`
- **Genuine `2fs` (`2` tokens in `ch_28`):** `28:8` (`אֵלָיִךְ`, addressed to the medium alongside genuine 2fs imperatives `קָסֳמִי`, `וְהַעֲלִי`) and `28:10` (`יִקְּרֵךְ`, addressed to the medium). All three tiers render accurately and notes identify them correctly.
- **Pausal `2ms` mis-tagged `Sp2fs` (`2` tokens):** `28:11` (`לָּךְ`, medium speaking to Saul) and `29:10` (`אִתָּךְ`, Achish speaking to David). Both accurately translated as masculine-addressed *“for you”* / *“with you”* and explicitly flagged in `exegetical_note`.

### 3.3 Key Lexical Locks & Automated OSHB Mis-Tags Verified
- **`28:13` `אֱלֹהִים` (`H430`):** Strictly lowercase *divine being* across `OAV`/`OLV`/`ODV` (`0` capitalized `God`), paired with plural participle `עֹלִים` and explained against `28:14` (`אִישׁ זָקֵן`) and `28:15` (`וֵאלֹהִים` = God of Israel).
- **`28:3, 7–9` `אוֹב` / `יִדְּעֹנִי`:** Consistently *medium* / *spiritist* (`OAV` glosses `[ghost-spirits]` / `[necromancers]`); `בַּעֲלַת־אוֹב` explained transparently.
- **`29:2, 6, 7` `סֶרֶן` (`H5633`) vs. `29:3, 4, 9` `שַׂר` (`H8269`):** Strictly distinguished across all three tiers (`OAV` *lords [rulers]* / `OLV` *lords* / `ODV` *rulers* vs. *commanders*), matching `glossary_historical.json`.
- **`29:4` `לְשָׂטָן` (`H7854`):** Strictly lowercase *an adversary* across all three tiers (common-noun military/forensic sense, not cosmic proper name).
- **`30:6` `מָרָה` → `מָרַר` (`H4843`):** Correctly translated *was bitter* / *were bitter in soul* / *was bitter in spirit*; WLC/OSHB mis-tag to `H4784` (*rebel*) explicitly overridden and documented.
- **`30:7` `אֵפוֹד` (`H646`):** Locked *ephod* across all three tiers (`2×` each).
- **`30:22` `בְּלִיַּעַל` (`H1100`):** Locked *worthlessness* (`OAV`) / *worthless* (`OLV`/`ODV`), matching `glossary_historical.json`; all `6` occurrences in `1SA` verified (`1:16; 2:12; 10:27; 25:17, 25; 30:22`).
- **`30:25` `לְחֹק וּלְמִשְׁפָּט` (`H2706 + H4941`):** Matches `glossary_historical.json` (`statute` + `judgment/ordinance`).
- **`31:1–13`:** `חֲלָלִים` (`H2491a` *slain*, overriding *profaned*), `עָזַב I` (`H5800a` *abandoned*), `בֵּית שָׁן` (*Beth-shan*), `כָּל־אִישׁ חַיִל` (*every man of valor* / *valiant men* / *valiant warriors*), `יָבֵישׁ גִּלְעָד` (*Jabesh-gilead*), `הָאֶשֶׁל` (*tamarisk tree*). Parallel readings verified directly against `data/ot/1CH/ch_10.json` (`1 Chr 10:3–12`).
- **Additional rare-form facts verified directly against `sources/morphhb/wlc/`:** `H7521` Hithpael (`יִתְרַצֶּה`, `29:4`) = `1×` across the entire OT; `H6296` (`פִּגְּרוּ`, `30:10, 21`) = `2×` across the entire OT.
- **Glossary claim spot-checks:** Every lemma cited in `exegetical_note` as a locked glossary term (`H646`, `H1100`, `H2428`, `H2706`, `H4682`, `H4941`, `H5633`, `H7451`, `H7965`, `H8269`) verified present in `glossary_historical.json`.

### 3.4 Verified `4QSamᵃ` (`4Q51`, *DJD XVII*) Extant Bounds
Every Qumran citation in `ch_28..31` was audited line by line against `brief_1SA.md` §6:
- **`ch_28`:** Strictly `28:1–3` and `28:22–25` (explicitly noted as **not** extant across `28:4–21`). ✅
- **`ch_29`:** Strictly `29:1` alone (explicitly noted as **not** extant across `29:2–11`). ✅
- **`ch_30`:** Strictly `30:22–31` (explicitly noted as **not** extant across `30:1–21`). ✅
- **`ch_31`:** Strictly `31:1–4` (explicitly noted as **not** extant across `31:5–13`). ✅

### 3.5 Cross-Chapter Victory Refrain Alignment (`18:7` / `21:12` / `29:5`)
| Tier | `18:7` (Poetry) & `21:12` (Prose) | `29:5` (Prose — Post-Edit) | Status |
|---|---|---|---|
| **`OAV`** | `Saul has struck-down his thousands, and David his ten-thousands` | `Saul has struck-down his thousands, and David his ten-thousands` | ✅ Verbatim lock |
| **`OLV`** | `Saul has felled his thousands, and David his ten thousands` | `Saul has felled his thousands, and David his ten thousands` | ✅ Verbatim lock |
| **`ODV`** | `Saul has cut down his thousands, and David his tens of thousands` | `Saul has cut down his thousands, and David his tens of thousands` | ✅ Verbatim lock |

---

## 4. Final Sign-Off Status

- **Pass 2A Fidelity & Lexical Audit:** **PASS (`0 errors, 0 warnings`)**
- **Files Modified:** `ch_28.json`, `ch_29.json`, `ch_30.json`, `ch_31.json` (`auditor_model` preserved as `""`)
- **Ready for:** Pass 2B Literary/Originality/Back-Translation Review & Pass 3 Final Sign-Off.
