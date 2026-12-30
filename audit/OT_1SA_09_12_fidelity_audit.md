# Pass 2A Fidelity & Lexical Audit — 1 Samuel 9–12 (`1SA 9–12`)

- **Scope:** `json/ot/1SA/ch_09.json` – `ch_12.json` (`4` chapters, **`94` prose verses**, **`1,618` WLC/OSHB tokens**)
- **Governance:** `CHARTER.md` v2.0, `data\ot\1SA\brief_1SA.md`, `data\ot\glossary_historical.json` (`183` locked terms)
- **Role / Stamp Policy:** Pass 2A Fidelity & Lexical Audit (`auditor_model` intentionally left `""` across all 4 chapters for Pass 3)
- **Final Verification Gate:** `export_bible.audit_ot_chapter('1SA', c, src_ch, tr_ch)` for `c in (9, 10, 11, 12)` → **`0 errors, 0 warnings`** on all 4 chapters (`ALL_OK=True`)

---

## 1. Per-Chapter Verification Matrix

| Ch | Vv | Tokens | `is_poetry` | `\n` | `H3068` (Src / OAV / OLV / ODV) | `H430` | `K/Q` (v/p) | `Sp2fs` Pausal `2ms` | `auditor_model` | Gate Result |
|---:|---:|---:|---:|---:|---|---:|---:|---:|---|---|
| `9` | 27 | 494 | 0 | 0 | **`2 / 2 / 2 / 2`** (vv. 15, 17) | 6 | 2 / 2 | 3 (`9:19, 23 [2×]`) | `""` | **0 errors, 0 warnings** |
| `10` | 27 | 442 | 0 | 0 | **`9 / 9 / 9 / 9`** (vv. 1, 6, 17, 18, 19, 22 [2×], 24, 25) | 8 | 2 / 2 | 2 (`10:7 [2×]`) | `""` | **0 errors, 0 warnings** |
| `11` | 15 | 257 | 0 | 0 | **`4 / 4 / 4 / 4`** (vv. 7, 13, 15 [2×]) | 1 | 2 / 2 | 0 | `""` | **0 errors, 0 warnings** |
| `12` | 25 | 425 | 0 | 0 | **`32 / 32 / 32 / 32`** (vv. 3, 5, 6, 7 [2×], 8 [2×], 9, 10 [2×], 11–13, 14 [3×], 15 [3×], 16, 17 [2×], 18 [3×], 19, 20 [2×], 22 [2×], 23, 24) | 4 | 1 / 1 | 0 | `""` | **0 errors, 0 warnings** |
| **Total** | **94** | **1,618** | **0** | **0** | **`47 / 47 / 47 / 47`** | **19** | **7 / 7** | **5 / 5** | **`""`** | **PASS (`0 / 0`)** |

Additional formatting & hygiene gates verified across all 94 verses:
- **Zero all-caps `LORD`** in `OAV`, `OLV`, or `ODV`
- **Zero straight ASCII quotes** (`'` / `"`) across all tiers and notes
- **100% balanced curly quotes** (`export_bible.check_curly_balance`) in `OAV`, `OLV`, `ODV`, and `exegetical_note` for every chapter
- **Zero single square brackets `[...]`** in `OLV` or `ODV`
- **Zero `shall` or contractions** in `ODV`
- **Zero stray markdown (`*` / `_`)** in `exegetical_note`
- **Zero internal filenames, raw JSON keys, or workflow stage references** in public notes (cleaned `per Pass 0 lock` at `10:12`)
- **All word-count ratios strictly inside `[0.85, 4.20]`** across all 94 verses × 3 tiers (`0` warnings)
- **`H3069` = 0, `H136` = 0** (matches `brief_1SA.md`)
- **Swete LXX (`Codex Vaticanus [B]`) alignment:** `94 / 94` verses aligned
- **Zero automated OSHB gloss leaks** (`H5921` `"forasmuch as"`, `H5869` `"spring"`, `H1004` `"between"`, `H6965` `"Leb Qamay"`, `H7218` `"Rôsh"`, `H5971` `"kinsman"`, `H3898` `"eat"`, `H5800` `"restore"`, archaic `thou/thee/thy/ye/shalt/wilt`)

---

## 2. Itemized Surgical Edits Applied (`6` Edits across `ch_09`–`ch_11`)

| # | Ref | Field(s) | Issue Identified (Source-Verified) | Before → After |
|---:|---|---|---|---|
| 1 | **`9:24`** | `analytical`, `literary`, `dynamic`, `exegetical_note` | **Morphological fidelity error:** Token #12 `שִׂים` is `HVqv2ms` (**Qal imperative 2ms**, confirmed by Swete LXX `B` `παράθες αὐτὸ ἐνώπιόν σου`), NOT a passive participle (`is set before you`). | `OAV`: `what was kept-over [is] set before you; eat,` → `what was left-over! Set [it] before you, eat,` <br>`OLV`: `what was kept is set before you. Eat,` → `what was reserved! Set it before you and eat,` <br>`ODV`: `what has been saved for you. Eat,` → `what has been saved for you. Put it in front of you and eat,` <br>`note`: Added explicit verification of Qal imperative 2ms `שִׂים` matching Swete LXX `παράθες`. |
| 2 | **`10:12`** | `exegetical_note` | **Public note hygiene:** Contained internal workflow phrase `per Pass 0 lock`. | `(kept strictly prose, non-poetic, per Pass 0 lock)` → `(kept strictly prose, non-poetic)` |
| 3 | **`10:22`** | `analytical` | **Definiteness precision in `OAV`:** Token #6 `אִישׁ` (`HNcmsa`) is **anarthrous** in MT (`Has a man come here yet?`), whereas Swete LXX (`B`) reads articular `ὁ ἀνὴρ` (`the man`). | `OAV`: `“Has [the] man come here yet?”` → `“Has a man come here yet?”` (`OLV`/`ODV` retain idiomatic `the man`; note already documents both MT and LXX). |
| 4 | **`10:27`** | `exegetical_note` | **Factual/geographical error in `4QSamᵃ` (4Q51) summary:** Gad, Reuben, and Jabesh-gilead are all *east* of the Jordan (`עֵבֶר הַיַּרְדֵּן`). In `4QSamᵃ` (*DJD XVII*), the 7,000 men escaped **from the Ammonites** into Jabesh-gilead, NOT *across the Jordan*. | `until seven thousand Israelite fugitives escaped across the Jordan and entered Jabesh-gilead` → `until seven thousand men escaped from the Ammonites and entered Jabesh-gilead` |
| 5 | **`11:12`** | `analytical` | **Interrogative syntax & punctuation polish:** Unmarked incredulous question `שָׁאוּל יִמְלֹךְ עָלֵינוּ` read awkwardly with declarative word order inside quotes (`‘Saul shall reign over us?’`). | `OAV`: `‘Saul shall reign over us?’` → `‘Shall Saul reign over us?’` (aligning with `OLV` and `exegetical_note`). |
| 6 | **`11:15`** | `analytical` | **Apposition vs. construct distinction:** Tokens #14–15 `זְבָחִים שְׁלָמִים` are both absolute (`HNcmpa` + `HNcmpa`), unlike construct `זִבְחֵי שְׁלָמִים` in `10:8`. Bracketed `[of]` marks the implied English linker cleanly in `OAV`. | `OAV`: `sacrifices of peace-offerings` → `sacrifices [of] peace-offerings` |

*(No edits were required in `ch_12.json` — all 25 verses, 32 `H3068`, 4 `H430`, 1 `K/Q`, `4QSamᵃ`/`4QSamᵇ` bounds, `מָשִׁיחַ` locks, `בְּדָן` vs. `Barak`, `12:14` aposiopesis, `12:15` LXX variant, and `12:22` covenant fidelity passed clean.)*

---

## 3. Pass 2A Checklist Verification

### 3.1 Morphology, Syntax & Key Lexemes
- **All `5` `Sp2fs` pausal `2ms` overrides verified:**
  - `9:19` `לָךְ` (`HR/Sp2fs` → pausal `2ms`, Samuel to Saul) — **PASS**
  - `9:23` `לָךְ` & `עִמָּךְ` (`HR/Sp2fs` → pausal `2ms`, Samuel to male cook) — **PASS**
  - `10:7` `לָךְ` & `עִמָּךְ` (`HR/Sp2fs` → pausal `2ms`, Samuel to Saul) — **PASS**
- **`9:2` `מִמֶּנּוּ` (`HR/Sp1cp` → `3ms` comparative `'than he'`):** Verified in all 3 tiers and noted (`Swete LXX [B] ὑπὲρ αὐτόν`). — **PASS**
- **`9:9` `רֹאֶה` (`H7203`) vs. `נָבִיא` (`H5030`):** *seer* vs. *prophet* locked consistently in `9:9 (2×), 11, 18, 19`. — **PASS**
- **`9:16; 10:1` `נָגִיד` (`H5057`):** `ruler [prince]` (`OAV`), `ruler` (`OLV`/`ODV`), distinguished cleanly from `מֶלֶךְ` (`H4428`). — **PASS**
- **`10:27` `וַיְהִי כְּמַחֲרִישׁ`:** MT *kept silent* translated in all 3 tiers; `4QSamᵃ` (4Q51) Nahash paragraph, Josephus *Antiquities* 6.68–70, and Swete LXX `11:1` `ὡς μετὰ μῆνα` thoroughly documented (now corrected for the 7,000 escaping *from the Ammonites*). — **PASS**
- **`12:3, 5` `מָשִׁיחַ` (`H4899`):** `anointed-one` (`OAV`), `anointed one` (`OLV`/`ODV`). — **PASS**
- **`12:11` `בְּדָן` (`H917`):** MT *Bedan* faithfully retained in all 3 tiers; Swete LXX (`B`) / Peshitta *Barak* (`Βαρὰκ`) and graphic comparison (`בדן` vs. `ברק`) documented accurately. — **PASS**
- **Glossary locks spot-checked & passed:** `H1100` (`10:27` *sons of worthlessness / worthless men*), `H1116` (*high-place / high place*), `H1285` (`11:1` *covenant / treaty*), `H4941` (`10:25` *ordinance / rights and duties / regulations*), `H8414` (`12:21` *empty-things [formlessness] / empty*). — **PASS**

### 3.2 Masoretic *Ketiv/Qere* Hard Lock (`7 / 7`)

| # | Ref | *Ketiv* | *Qere* (Main Tiers) | Main Tiers Follow *Qere*? | Both Cited in `exegetical_note`? |
|---:|---|---|---|---|---|
| 1 | `9:1` | `ימין` | `מִבִּנְיָמִין` | YES | YES |
| 2 | `9:26` | `הגג` | `הַגָּגָה` | YES | YES |
| 3 | `10:7` | `תבאינה` | `תָבֹאנָה` | YES | YES |
| 4 | `10:21` | `למשפחתו` | `לְמִשְׁפְּחֹתָיו` | YES | YES |
| 5 | `11:6` | `בשמעו` | `כְּשָׁמְעוֹ` | YES | YES |
| 6 | `11:9` | `בחם` | `כְּחֹם` | YES | YES |
| 7 | `12:10` | `ויאמר` | `וַיֹּאמְרוּ` | YES | YES |

### 3.3 Qumran DSS Extant Bounds (`brief_1SA.md` §6)
- **`4QSamᵃ` (`4Q51`, *DJD XVII*):**
  - `ch 9`: strictly `9:6–8, 10–12, 16–24` — **VERIFIED** (negative citations explicitly mark non-extant vv. `1–5, 9, 13–15, 25–27`).
  - `ch 10`: strictly `10:3–12, 14, 16, 18, 24–27` — **VERIFIED** (non-extant vv. `1–2, 13, 15, 17, 19–23`).
  - `ch 11`: strictly `11:1–2, 7–12` — **VERIFIED** (non-extant vv. `3–6, 13–15`).
  - `ch 12`: strictly `12:7–8, 10–19` — **VERIFIED** (non-extant vv. `1–6, 9, 20–25`).
- **`4QSamᵇ` (`4Q52`, *DJD XVII*, c. 250 BCE):**
  - `ch 12`: strictly `12:3, 5–6` — **VERIFIED** (non-extant everywhere else in `ch 9–12`).
- Zero out-of-bounds Qumran citations found.

### 3.4 Clean-Room & Minor Pass 3 Observations
- All 94 verses display fresh, original English free of copyrighted modern translation echoes.
- Acceptable dynamic rendering noted without change: `11:13` `ODV` `"won a great victory"` for `עָשָׂה־יְהוָה תְּשׁוּעָה` (adds idiomatic intensifier `"great"`, faithful in dynamic sense to `11:11`'s complete rout).
- Note convention parity: `ch_09..12` follow the established `1SA` note convention (`CHAPTER X AUDIT & VERIFIED QUMRAN BOUNDS`, `OSHB` homograph notes, `Sp2fs` morphology notes) matching `ch_08` read-only baseline.

---

*Pass 2A Fidelity & Lexical Audit complete — ready for Pass 2B / Pass 3 (`auditor_model` remains `""`).*
