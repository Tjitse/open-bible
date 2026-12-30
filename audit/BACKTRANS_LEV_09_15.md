# Wave L1 Pass 3 — Two-Stage Blind Back-Translation Audit Report: Leviticus 9–15 (`LEV 9–15`, 248 Verses)

> **Scope:** `json/ot/LEV/ch_09.json`–`ch_15.json` (7 chapters, **248 verses**).
> **Method:** Strict **Two-Stage Blind Back-Translation Protocol** — **Stage 1** read *only* `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 248 verses with zero access to WLC/OSHB, `analytical`, `exegetical_note`, `brief_01_15.md`, `glossary_pentateuch.json`, `CHARTER.md`, or Pass 2A/2B reports. **Stage 2** unblinded against all primary source data, glossary locks, and prior reports, applying minimal surgical edits strictly where genuine meaning drift, pronoun/referent ambiguity, unintended modal shifts, or cross-verse stutters appeared.
> **Surgical Edits Applied:** **`7` targeted edits** (**`4` `OLV`**, **`3` `ODV`**, **`0` `OAV`**, **`0` `exegetical_note`** — all **8** Pass 2A note fixes and Pass 2B register locks preserved intact).
> **Final Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 7 chapters.
> **`auditor_model` Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_09.json`–`ch_15.json`.

---

## 1. Per-Chapter Summary & Verification Matrix

| Chapter | Verses | Pericope | `H3068` (`OAV`/`OLV`/`ODV`) | `is_poetry` | `OLV` Edits | `ODV` Edits | Total Edits | `dq` Balance (`OAV`/`OLV`/`ODV`) | Gate Status |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`LEV 9`** | 24 | Inaugural service & divine fire | `11` (`11`/`11`/`11`) | `0` / 24 | 0 | 0 | **0** | `3/3` · `3/3` · `3/3` | `0 err, 0 warn` |
| **`LEV 10`** | 20 | Nadab & Abihu, priestly discernment | `15` (`15`/`15`/`15`) | `0` / 20 | 0 | 0 | **0** | `7/7` · `7/7` · `7/7` | `0 err, 0 warn` |
| **`LEV 11`** | 47 | Clean & unclean animals | `3` (`3`/`3`/`3`) | `0` / 47 | 2 | 1 | **3** | `1/1` · `1/1` · `1/1` | `0 err, 0 warn` |
| **`LEV 12`** | 8 | Postpartum purification | `2` (`2`/`2`/`2`) | `0` / 8 | 0 | 0 | **0** | `1/1` · `1/1` · `1/1` | `0 err, 0 warn` |
| **`LEV 13`** | 59 | Skin disease & fabric mildew | `1` (`1`/`1`/`1`) | `0` / 59 | 0 | 0 | **0** | `1/1` · `1/1` · `1/1` | `0 err, 0 warn` |
| **`LEV 14`** | 57 | Cleansing rituals & house mildew | `11` (`11`/`11`/`11`) | `0` / 57 | 1 | 0 | **1** | `2/2` · `2/2` · `2/2` | `0 err, 0 warn` |
| **`LEV 15`** | 33 | Bodily discharges | `4` (`4`/`4`/`4`) | `0` / 33 | 1 | 2 | **3** | `1/1` · `1/1` · `1/1` | `0 err, 0 warn` |
| **TOTAL** | **248** | **`LEV 9–15`** | **`47` (`47`/`47`/`47`)** | **`0` / 248** | **4** | **3** | **7** | **100% balanced** | **`0 err, 0 warn`** |

---

## 2. Stage 1 Blind Reading — Key Probes Logged (Pre-Unblinding)

Pure English-only reading of `OLV` and `ODV` (248 verses) surfaced the following probe points for Stage 2 source verification:

- **`9:19–20`:** Abrupt hanging nominative in `OLV` (`9:19`) resumed by `they` in `9:20`; `ODV` supplies `They also brought`.
- **`9:22`:** `ODV` adds `from the altar` (`stepped down from the altar`).
- **`10:4`:** `ODV` renders relatives as `cousins` (Uzziel’s sons are Aaron’s first cousins; Nadab/Abihu are first cousins once removed).
- **`10:17`:** `OLV` uses pronoun `he` (`he has given it to you`) referring to Yahweh before naming `Yahweh` at clause end.
- **`10:19`:** `they have offered their sin offering` — verify 3cp referent.
- **`11:24`:** **`OLV` `By these also`** immediately after `11:20–23` (winged insects) strongly implies flying insects *also* convey carcass-touch defilement, conflicting with the forward shift to quadrupeds in `11:26–28`!
- **`11:26`:** `OLV` `everyone who touches them` vs. `ODV` `anyone who touches their carcasses`.
- **`11:32`:** `OLV` tautological phrase `a leather skin`.
- **`11:34`:** `OLV` omits `inside it` in first clause vs. `ODV` `inside it`.
- **`11:35`:** **`ODV` `must remain unclean for you`** reads deontically (as if commanded to keep them unclean) rather than stating irreversible status.
- **`11:36`:** `ODV` adds `inside it` (`the carcass inside it`).
- **`12:4–5`:** `ODV` unpacks `blood of purification` as `to be purified from her bleeding`.
- **`12:7`:** Singular pronoun `it` referring to the two-offering set (`12:6`).
- **`13:2, 6, 8, 39`:** `ODV` distinction between `rash` (`13:2`) and `harmless rash` (`13:6, 39`).
- **`13:30–37`:** Generic-masculine vs. `the person` alternation in `ODV`.
- **`13:52` vs. `13:55, 57, 58`:** Subject shift from 3rd person (`He shall burn`) to 2nd person (`you shall burn`).
- **`14:30–31`:** **`OLV` cross-verse verbatim stutter `whichever he can afford, whichever he can afford,`** + `one` preceding `the one ... and the other`.
- **`14:42`:** Subject shift from plural `they` to singular `he`.
- **`15:3`:** Concise `ODV` omits framing header `This is the rule for his uncleanness`.
- **`15:11`:** **`OLV` & `ODV` pronoun attachment ambiguity on `his hands`** — reading quickly, `touches without [first] rinsing his hands` risks attaching `his` to the touched person rather than the man with the discharge!
- **`15:18`:** `ODV` idiomatic `have sexual relations` vs. explicit `emission of semen`.
- **`15:23`:** Minor referent clarity on `touches it` (secondary object resting on the bed/seat vs. the bed itself).
- **`15:27`:** `that person ... his ... he` in `ODV`.

---

## 3. Stage 2 Unblinded Resolution — Itemized Surgical Edits Applied (`7` Total)

All edits below were verified directly against WLC/OSHB Hebrew, Swete LXX, `brief_01_15.md`, `glossary_pentateuch.json`, and `CHARTER.md` v2.0 §5.

| # | Ref | Tier | Defect Type | Before | After | Source / Philological Verification |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | **`LEV 11:24`** | `OLV` | **False backward link / meaning drift** | `By these also you shall become unclean: whoever touches their carcass shall be unclean until the evening,` | `By these you shall become unclean: whoever touches their carcass shall be unclean until the evening,` | Hebrew **`וּלְאֵלֶּה`** has **no `גַּם`/`אַף`/`עוֹד` (*also*)** and points strictly **cataphorically forward** to unclean quadrupeds (`vv. 26–28`), NOT back to winged insects (`vv. 20–23`, which do not convey carcass-touch defilement per `exegetical_note`). |
| 2 | **`LEV 11:32`** | `OLV` | **Tautology** | `whether an article of wood, or a garment, or a leather skin, or sackcloth—any article used for work.` | `whether an article of wood, or a garment, or leather, or sackcloth—any article used for work.` | Single Hebrew noun **`עוֹר`** (`H5785`, skin/hide/leather); removes redundant *leather skin*, aligning with `11:32` `ODV` and `13:48` (`leather`). |
| 3 | **`LEV 11:35`** | `ODV` | **Unintended deontic modal shift** | `they are unclean and must remain unclean for you.` | `they are unclean and will remain unclean for you.` | Hebrew **`וּטְמֵאִים יִהְיוּ לָכֶם`** expresses irreversible unclean status (*cannot be salvaged by washing*), not an imperative to keep them dirty; harmonizes with `OLV` (`shall remain unclean to you`). |
| 4 | **`LEV 14:31`** | `OLV` | **Cross-verse 4-word stutter & resumptive clarity** | `whichever he can afford, the one for a sin offering and the other for a burnt offering,` | `even whichever he can afford—the one for a sin offering and the other for a burnt offering,` | Eliminates the **sole 4-word cross-verse repeat** in all 248 verses (`14:30–31`: *whichever he can afford, whichever he can afford,*), restoring MT’s resumptive **`אֵת אֲשֶׁר־תַּשִּׂיג יָדוֹ`** (`OAV`: *even what his hand can reach [afford]—*). |
| 5 | **`LEV 15:11`** | `OLV` | **Pronoun attachment ambiguity** | `And anyone whom the one with a discharge touches without having rinsed his hands in water shall wash his clothes and bathe in water, and be unclean until the evening.` | `If the one with a discharge has not rinsed his hands in water and touches someone, that person shall wash his clothes and bathe in water, and be unclean until the evening.` | Circumstantial Hebrew **`וְיָדָיו לֹא־שָׁטַף בַּמָּיִם`** specifies the **afflicted man’s** hands (`הַזָּב`), not the touched person’s. Restructuring removes attachment ambiguity completely while keeping dignified formal cadence. |
| 6 | **`LEV 15:11`** | `ODV` | **Pronoun attachment ambiguity** | `Anyone whom the man with a discharge touches without first rinsing his hands in water must wash his clothes and bathe in water, and he will be unclean until evening.` | `If the man with a discharge has not rinsed his hands in water and touches someone, that person must wash his clothes and bathe in water, and he will be unclean until evening.` | Matches `OLV` fix with crisp contemporary syntax; zero `shall`, zero contractions, `until evening` lock intact. |
| 7 | **`LEV 15:23`** | `ODV` | **Secondary-contact referent clarity** | `anyone who touches it will be unclean until evening.` | `anyone who touches that object will be unclean until evening.` | Prevents momentary misreading of `it` as referring to `the bed` itself (direct contact with the bed requires laundering and bathing per vv. 21–22, whereas v. 23 governs secondary contact with an object resting *on* the bed or seat!). |

### Probes Verified Faithful (Intentionally Left Untouched)
- **`9:19–20`:** `ODV` smoothing (`They also brought...`) faithfully unpacks MT’s `casus pendens`; `OLV` faithfully preserves Hebrew clause rhythm.
- **`9:22`:** `ODV` `from the altar` accurately reflects `וַיֵּרֶד` (altar ramp/platform).
- **`10:4`:** `ODV` `cousins` is natural contemporary English for broad kinship `אֲחֵיכֶם`.
- **`10:17`:** `OLV` `he` faithfully reflects `נָתַן` (3ms) without adding an unattested `H3068`/`H430`; `ODV` resolves via passive.
- **`10:19`:** `they` faithfully preserves MT 3cp `הִקְרִיבוּ` / `חַטָּאתָם` without over-interpreting between Israel and Aaron’s sons.
- **`11:26`, `11:34`, `11:36`:** `OLV` retains exact MT concision/ellipsis; `ODV` cleanly supplies contextually implied `their carcasses` / `inside it` (aligned with `exegetical_note` and Swete LXX where applicable).
- **`12:4–5`, `12:7`:** `ODV` *to be purified from her bleeding* accurately unpacks `דְּמֵי טָהֳרָה`; singular `it` mirrors `וְהִקְרִיבוֹ` (collective 3ms).
- **`13:2, 6, 8, 39`:** Matches `brief_01_15.md` §5.6 locked diagnostic mapping exactly.
- **`13:52` vs. `13:55, 57, 58` & `14:42`:** Verified exact MT grammatical person/number shifts (`3ms` → `2ms`; `3cp` → `3ms`).
- **`15:3`, `15:18`:** `ODV` smoothly renders Hebrew idiomatic legal prose without loss of legal meaning; `OAV`/`OLV` retain literal `emission of seed/semen` and framing header.

---

## 4. Programmatic Cross-Checks & Hard-Lock Preservation

- **Cross-Verse Stutter Scan (`3–5`-word repeats across adjacent verses, `OLV`/`ODV`):** Only `11:2–3` `ODV` (*you may eat* across colon) remains; the sole `4`-word stutter (`14:30–31` `OLV`) is **eliminated**.
- **Stray `also` Scan (`OLV` without `גַּם`/`אַף`/`עוֹד`):** Only `15:20` (valid additive English parallelism for `וְכֹל`) remains; the false backward-linking `also` at `11:24` is **eliminated**.
- **`H3068` (`יהוה`):** **`47 / 47`** exact per-verse match (`OAV` `YHWH`, `OLV` `Yahweh`, `ODV` `Yahweh`); **`0`** `LORD`/`JEHOVAH`/`Jehovah`.
- **Poetry Lock:** **`0 / 248`** (`is_poetry: false` across all chapters; `0` `\n` line breaks).
- **Masoretic *Ketiv/Qere* Locks:** `9:22` (`ידו`/`יָדָיו`) and `11:21` (`לא`/`לוֹ`) intact in main text and `exegetical_note`.
- **`LEV 13–14` Skin Disease / Mildew Lock:** **`0`** occurrences of `leprosy`, `leper`, or `leprous` across all tiers.
- **Core Lexical Locks:** `13:45` **`‘Unclean, unclean!’`** (`3/3` tiers), `13:48–59` **`weft` `9/9`** (`3/3` tiers), `9:24` *shouted for joy*, `10:3` *was silent* (`OAV`/`OLV`) / *remained silent* (`ODV`), `10:10` *common*, `11:16` *hawk*, `14:41` *scrape off* / *scraped off*.
- **All `8` Pass 2A `exegetical_note` Fixes Verified Intact:** `9:11`, `11:11`, `11:21`, `11:43`, `13:3`, `13:5`, `13:30`, `15:31`.
- **Formatting, Quote Balance & Register Gates:** **`0`** straight ASCII quotes, **`0`** stray markdown `*`/`_`, **`0`** single `[...]` in `OLV`/`ODV`, **`0`** `\bshall\b` in `ODV`, **`0`** contractions in `ODV`, **`0`** doubled adjacent words, **`0`** archaisms/`saying` in `OLV`/`ODV`, **100% balanced curly double & single quotes** across all 7 chapters and all 3 tiers (`LEV 10` `OLV` single quotes verified: `1` pair `‘…’` + `2` plural possessives `sons’` in `10:13, 14`).

---

## 5. Final Automated Gate Output (`export_bible.audit_ot_chapter`)

```text
ch_09: verses=24, auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)', errs=0, warns=0
ch_10: verses=20, auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)', errs=0, warns=0
ch_11: verses=47, auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)', errs=0, warns=0
ch_12: verses=8,  auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)', errs=0, warns=0
ch_13: verses=59, auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)', errs=0, warns=0
ch_14: verses=57, auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)', errs=0, warns=0
ch_15: verses=33, auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)', errs=0, warns=0
TOTAL: errs=0, warns=0
```

> **Isolation Confirmation:** Only `json/ot/LEV/ch_11.json`, `ch_14.json`, `ch_15.json` (plus `auditor_model` metadata on `ch_09.json`–`ch_15.json`) and this report were modified. Zero changes were made to any other chapters, `GEN`, `EXO`, `NUM`, `DEU`, `glossary_pentateuch.json`, or NT files. **Wave L1 (`LEV 9–15`) Pass 3 Complete.**
