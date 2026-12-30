# Pass 3 — Two-Stage Blind Back-Translation Audit: Deuteronomy 16–21 (`DEU 16–21`)

- **Scope:** `translations/ot/DEU/ch_16.json`–`ch_21.json` (6 chapters, **128 verses**, **2,008 WLC/OSHB tokens**)
- **Governing Standards:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_12_26.md`, `translations/ot/LEV/ch_23.json`, `exports/audit/OT_DEU_16_21_fidelity_audit.md`, `exports/audit/OT_DEU_16_21_literary_audit.md`
- **Base Text & Witnesses:** Westminster Leningrad Codex (WLC / `openscriptures/morphhb`), Swete Septuagint (`128/128` 1:1 aligned), Samaritan Pentateuch (`SP`), verified Judaean Desert manuscripts (`DJD I, III, V, IX, XIV`)
- **Audit Method:** Strict Two-Stage Blind Back-Translation Protocol
  1. **Stage 1 (Blind):** Extracted **only `literary` (`OLV`) and `dynamic` (`ODV`)** English strings for all 128 verses (zero access to `data/ot/DEU/`, `analytical` / `OAV`, `exegetical_note`, glossary, brief, or prior audits). Locked all 128 verse-by-verse blind back-translation notes in scratch file prior to Stage 2.
  2. **Stage 2 (Adversarial Comparison):** Read full WLC Hebrew, morphology, `OAV`, `exegetical_note`, Swete LXX, SP, verified DSS bounds, glossary locks, `LEV 23`, and prior Pass 2A/2B audits, comparing every Stage 1 blind reconstruction against source texts.
- **Total Surgical Edits Applied:** **6 tier edits** across **5 files** (`1` `OLV`, `5` `ODV`, `0` `OAV`, `0` `exegetical_note`) + exact `auditor_model` stamp on all **6 files**
- **Final `auditor_model` Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Verification Status:** **PASS — `0 errors, 0 warnings`** across all 6 chapters (`export_bible.audit_ot_chapter('DEU', ch, src, tr)`)

---

## 1. Per-Chapter Post-Edit Verification Matrix

| Chapter | Verses | WLC Tokens | Pass 3 Edits (`OLV`/`ODV`) | `H3068` (`OAV`/`OLV`/`ODV`) | `LORD` | Poetry / `\n` | Single `[...]` (`OLV`/`ODV`) | ASCII / MD | Curly Quotes (`OAV`/`OLV`/`ODV`/`note`) | `ODV` `shall` / Contr. / Dup | Ratio Range (`OAV` / `OLV` / `ODV`) | `audit_ot_chapter` | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 16`** | 22 | 334 | `0` / `1` | `22` (`22`/`22`/`22`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `0/0` / `0/0` / `0/0` / `0/0` | `0` / `0` / `0` | `[1.92–3.54]` / `[1.50–2.78]` / `[1.47–2.44]` | `0 err, 0 warn` | Exact stamp ✓ |
| **`DEU 17`** | 20 | 368 | `0` / `0` | `11` (`11`/`11`/`11`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `2/2` / `2/2` / `2/2` / `0/0` | `0` / `0` / `0` | `[1.50–2.69]` / `[1.29–2.62]` / `[1.04–2.86]` | `0 err, 0 warn` | Exact stamp ✓ |
| **`DEU 18`** | 22 | 304 | `1` / `0` | `19` (`19`/`19`/`19`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `3/3` / `3/3` / `3/3` / `0/0` | `0` / `0` / `0` | `[1.60–3.33]` / `[1.37–2.89]` / `[1.32–3.57]` | `0 err, 0 warn` | Exact stamp ✓ |
| **`DEU 19`** | 21 | 332 | `0` / `1` | `9` (`9`/`9`/`9`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `1/1` / `1/1` / `1/1` / `0/0` | `0` / `0` / `0` | `[1.63–3.22]` / `[1.26–2.78]` / `[1.15–2.67]` | `0 err, 0 warn` | Exact stamp ✓ |
| **`DEU 20`** | 20 | 316 | `0` / `1` | `7` (`7`/`7`/`7`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `3/3` / `3/3` / `3/3` / `0/0` | `0` / `0` / `0` | `[1.77–2.75]` / `[1.26–2.33]` / `[1.39–2.11]` | `0 err, 0 warn` | Exact stamp ✓ |
| **`DEU 21`** | 23 | 354 | `0` / `2` | `7` (`7`/`7`/`7`) | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `2/2` / `2/2` / `2/2` / `0/0` | `0` / `0` / `0` | `[1.79–2.94]` / `[1.58–2.44]` / `[1.47–2.40]` | `0 err, 0 warn` | Exact stamp ✓ |
| **TOTAL** | **128** | **2,008** | **`1` / `5` (`6` total)** | **`75/75` exact** | **`0`** | **`0` / `0`** | **`0` / `0`** | **`0` / `0`** | **100% balanced** | **`0` / `0` / `0`** | **`[1.04–3.57]` (all in `[0.85, 4.2]`)** | **`0 err, 0 warn`** | **6/6 stamped ✓** |

---

## 2. Stage 1 Blind Flags → Stage 2 Disposition Summary

| Ref | Stage 1 Blind Observation (Locked Before Hebrew) | Stage 2 Source Verification | Disposition |
| :--- | :--- | :--- | :--- |
| **`16:7`** | `cook` rather than `boil`/`roast` | `וּבִשַּׁלְתָּ` (`H1310`) intentionally broad (`OAV`: `boil [cook]`; tension with `EXO 12:9`, `2 Chr 35:13`, LXX `ἑψήσεις καὶ ὀπτήσεις` noted) | **PASS — keep** |
| **`16:8`** | `solemn assembly` (`עֲצֶרֶת`) | Exact match to `LEV 23:36` (`solemn assembly`) & `NUM 29:35` | **PASS — keep** |
| **`16:9`** | `ODV` drops repeated `seven weeks` | Stylistic condensation; `starting the day` conveys temporal anchor clearly | **PASS — keep** |
| **`16:10`** | `ODV` omits `tribute` (`מִסַּת`, hapax) | Unpacked directly by following clause `giving in proportion to how Yahweh your God has blessed you`; `OAV`/`OLV` retain `measure [tribute]` / `tribute` | **PASS — keep** |
| **`16:11, 14` vs `16:5, 18`** | `OLV` alternates `gates` and `towns` for `שְׁעָרֶיךָ` | Consistent register split: liturgical formula `within your gates` (`16:11, 14`) & literal gate (`17:5`) vs. local settlements `towns` (`16:5, 18; 17:2, 8; 18:6`) | **PASS — keep** |
| **`16:17`** | `ODV` `each person ... his means` clashes with `16:16` `all your men` | MT `אִישׁ כְּמַתְּנַת יָדוֹ` (`H376`, masculine referent continuing `16:16` `כָל־זְכוּרְךָ`) | **EDIT #1 (`ODV`)** |
| **`16:19`** | `OLV` `case` vs `ODV` `words` for `דִּבְרֵי` | Both attested senses of `דִּבְרֵי צַדִּיקִם`; `OAV` prints `[the] words [cause]` | **PASS — keep** |
| **`16:20`** | Both `OLV`/`ODV` render `ṣedeq ṣedeq` as `justice, and only justice` | Matches `brief_12_26.md` §4 lock (`16:20` *justice, and only justice*) | **PASS — keep** |
| **`17:18`** | `OLV` `in the presence of` vs `ODV` `copied from the scroll guarded by` | `מִלִּפְנֵי הַכֹּהֲנִים הַלְוִיִּם` legitimately encodes both priestly supervision and exemplar source (both explained in `exegetical_note`; `copy of this law` locked in both tiers) | **PASS — keep** |
| **`18:1`** | `food offerings` (`אִשֵּׁי`) | Exact match to `glossary_pentateuch.json` | **PASS — keep** |
| **`18:10`** | `ODV` `sacrifice ... in the fire` vs `OLV` `passes ... through the fire` | Valid contemporary unpacking of `מַעֲבִיר ... בָּאֵשׁ` (cf. `DEU 12:31`; `exegetical_note` documents literal idiom) | **PASS — keep** |
| **`18:13`** | `OLV` `before` vs MT `with` (`עִם`) | **MT reads `עִם` (`H5973`, `with`)**; `before` derives from LXX `ἐναντίον` (`OAV` has `with`) | **EDIT #2 (`OLV`)** |
| **`18:15–22`** | Prophet like Moses (`18:15–22`) | Faithful across all tiers (`ODV` merges `from your midst, from your brothers` naturally into `from among your own fellow Israelites`) | **PASS — keep** |
| **`19:6, 12`** | `avenger of blood` & `manslayer` | Locked exact in `OAV`/`OLV`; `ODV` unpacks `rōṣēaḥ` cleanly without flattening `avenger of blood` | **PASS — keep** |
| **`19:15`** | `ODV` `to convict` narrows judicial rule | MT `לֹא יָקוּם עֵד אֶחָד בְּאִישׁ` governs establishing *any* charge/case, not solely criminal conviction (cf. `1 Tim 5:19; Matt 18:16`) | **EDIT #3 (`ODV`)** |
| **`20:15`** | `ODV` drops `very` (`מְאֹד`) | MT `הָרְחֹקֹת מִמְּךָ מְאֹד` marks crucial geographic distinction (`OLV`/`OAV` retain `very`) | **EDIT #4 (`ODV`)** |
| **`20:19`** | Check sg `מִמֶּנּוּ` + rhetorical question | `OAV` retains 3ms `from it` + `it` + singular `the tree of the field` + rhetorical question; `OLV`/`ODV` maintain clean collective-plural concord + rhetorical question; `Sp1cp` mis-tag documented in note | **PASS — keep** |
| **`21:7`** | Ketiv/Qere on verb | Source `ketiv_qere: [{"ketiv": "שפכה", "qere": "שָׁפְכוּ"}]`; primary tiers follow *Qere* 3cp (`Our hands did not shed`), note cites *Ketiv*, *Qere*, LXX, SP, `4Q33` | **PASS — keep** |
| **`21:8`** | **DOUBLE DRIFT IN `ODV`:** (a) `accept atonement for` reverses agency; (b) `for shedding innocent blood` falsely implicates Israel | **(a)** `כַּפֵּר` (`H3722` Piel impv. to Yahweh; LXX `ἵλεως γενοῦ`) addresses Yahweh as *active* forgiver/atoner (directly contradicting the verse's own `exegetical_note`!), AND echoed ESV/NIV `"accept atonement for"`; **(b)** `וְאַל־תִּתֵּן דָּם נָקִי בְּקֶרֶב עַמְּךָ יִשְׂרָאֵל` forbids charging unsolved bloodguilt onto Israel, which just swore innocence in `21:7` | **EDIT #5 (`ODV`)** |
| **`21:14`** | `ODV` `completely free` drops autonomy nuance of `לְנַפְשָׁהּ` | MT `וְשִׁלַּחְתָּהּ לְנַפְשָׁהּ` (`lit. to her own desire`); `OLV` keeps `wherever she wishes` | **EDIT #6 (`ODV`)** |
| **`21:15–17`** | `unloved` for `שְׂנוּאָה` | Valid Semitic comparative polarity (`Gen 29:31–33`; `OAV` shows `hated [unloved]`) | **PASS — keep** |
| **`21:23`** | Locked phrasing | `OLV`: `a hanged man is cursed by God` / `ODV`: `anyone hung on a tree is under God’s curse` — **UNTOUCHED & PASS** | **PASS — LOCKED** |

---

## 3. Itemized Surgical Edits Applied (`6` Edits Across `5` Files)

| # | File | Ref | Tier | Previous Text | Revised Text | Stage 1→2 Source Rationale |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| 1 | `ch_16.json` | `16:17` | `ODV` | `each person must give in proportion to his means, according to the blessing that Yahweh your God has given you.` | `each man must give in proportion to his means, according to the blessing that Yahweh your God has given you.` | Align `אִישׁ` (`H376`) with `16:16` (`all your men`) and remove `person ... his` pronoun clash |
| 2 | `ch_18.json` | `18:13` | `OLV` | `You shall be blameless before Yahweh your God.` | `You shall be blameless with Yahweh your God.` | Restore exact MT covenant-intimacy preposition **`עִם`** (`H5973`, *with*) in formal-equivalent `OLV` (moves closer to MT and away from ESV/NIV `before`) |
| 3 | `ch_19.json` | `19:15` | `ODV` | `One witness alone is not enough to convict a person of any crime or wrongdoing he may have committed. A charge must be confirmed by the testimony of two or three witnesses.` | `One witness alone is not enough to establish a case against someone for any crime or wrongdoing he may have committed. A charge must be confirmed by the testimony of two or three witnesses.` | Restore full forensic breadth of `לֹא יָקוּם עֵד אֶחָד בְּאִישׁ` (governs establishing *any* charge/case, not solely criminal conviction) |
| 4 | `ch_20.json` | `20:15` | `ODV` | `This is how you must treat all the cities that are far away from you and do not belong to the nations nearby.` | `This is how you must treat all the cities that are very far away from you and do not belong to the nations nearby.` | Restore dropped MT intensifier **`מְאֹד`** (`H3966`, *very*) marking the geographic distinction between distant cities and Canaanite border towns |
| 5 | `ch_21.json` | `21:8` | `ODV` | `Yahweh, accept atonement for your people Israel, whom you redeemed, and do not hold your people Israel guilty for shedding innocent blood.” Then the guilt of that bloodshed will be removed from them.` | `Yahweh, forgive your people Israel, whom you redeemed, and do not lay the guilt of innocent blood upon your people Israel.” Then the guilt of that bloodshed will be removed from them.` | **Key Pass 3 catch:** fixes theological agency reversal (active divine Piel `כַּפֵּר` / LXX `ἵλεως γενοῦ`, contradicting the verse’s own `exegetical_note` and echoing ESV/NIV), and removes the false implication that Israel *shed* the unsolved victim’s blood (cf. `21:7`) |
| 6 | `ch_21.json` | `21:14` | `ODV` | `If you are no longer pleased with her, you must let her go completely free. You must never sell her for money or treat her as a slave, because you have humiliated her.` | `If you are no longer pleased with her, you must release her to go her own way. You must never sell her for money or treat her as a slave, because you have humiliated her.` | Restore self-determination nuance of `לְנַפְשָׁהּ` (*to her own desire*) without echoing ESV/NIV phrasing |

---

## 4. Final Hard-Lock & Clean-Room Checklist

- **`export_bible.audit_ot_chapter('DEU', ch, src, tr)` (`ch = 16..21`):** **`0 errors, 0 warnings`** on all 6 chapters.
- **`H3068` (`יהוה`):** **`75/75`** exact (`OAV` = `YHWH`, `OLV` = `Yahweh`, `ODV` = `Yahweh`), **`0` `LORD`**.
- **Festival Harmonization (`DEU 16` ↔ `LEV 23`):** `Festival of Unleavened Bread`, `Festival of Weeks`, `Festival of Booths` (`OAV`/`OLV`) / `Festival of Shelters` (`ODV`), `solemn assembly` (`16:8`).
- **Key Chapter Locks:** `16:7` (`boil [cook]` / `cook`), `16:8` (`solemn assembly`), `16:20` (`Justice, and only justice`), `17:6` (2/3 witnesses), `17:14–20` (Law of the King / `copy of this law`), `18:1` (`food offerings`), `18:15–22` (Prophet like Moses), `19:6, 12` (`avenger of blood`, `manslayer`), `19:15` (2/3 witnesses), `20:19` (`from it` + rhetorical question), `21:7` K/Q (`שפכה`/`שָׁפְכוּ` plural base + explicit note), **`21:23` LOCKED** (`a hanged man is cursed by God` / `anyone hung on a tree is under God’s curse`).
- **Token-Index & Leak Scan:** `0` out-of-range `#N` token references; `0` raw OSHB gloss leaks; `0` doubled adjacent words; `0` `shall` or contractions in `ODV`; `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes; `0` stray markdown `*`/`_`; `100%` balanced curly quotes.
- **`auditor_model` Stamp:** Exact string applied to all 6 files (`ch_16.json`–`ch_21.json`):
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Protected Files Confirmed Untouched:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..15, 22..34.json`, and `data/ot/glossary_pentateuch.json`.
