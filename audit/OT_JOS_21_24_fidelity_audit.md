# Pass 2A Fidelity & Lexical Audit Report — Joshua 21–24 (`JOS 21–24`)

> **Auditor Role:** Pass 2A Adversarial Fidelity & Lexical Auditor (`CHARTER.md` v2.0 §5)
> **Scope:** `json/ot/JOS/ch_21.json` through `ch_24.json` (**128 verses | 2,144 WLC/OSHB tokens**)
> **Draft Model:** `Gemini Neon (XHigh)` | **`auditor_model`:** left **`""`** (reserved for Pass 3 sign-off)
> **Result:** **PASS — `0 errors, 0 warnings` on all 4 chapters (`export_bible.audit_ot_chapter`) after `7` surgical apparatus edits.**

---

## 1. Quantitative Ground Truth & Automated Gate Summary

| Chapter | Verses | WLC Tokens | Para. Starts | `H3068` (`src/OAV/OLV/ODV`) | `H3069` / `H136` | `H410` | `H430` (`God` / `gods`) | K/Q (`vv/pairs`) | `is_poetry` / `\n` | Ratio Bounds `[min, max]` | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`JOS 21`** | 45 | 583 | 17 | **`7 / 7 / 7 / 7`** | 0 / 0 | 0 | `0 (0G/0g)` | 1 / 1 (`v. 27`) | 0 / 0 | `[1.00, 2.50]` | **`0 err, 0 warn`** |
| **`JOS 22`** | 34 | 688 | 6 | **`36 / 36 / 36 / 36`** | 0 / 0 | 2 (`v. 22`) | `11 (11G/0g)` | 1 / 1 (`v. 7`) | 0 / 0 | `[1.23, 2.83]` | **`0 err, 0 warn`** |
| **`JOS 23`** | 16 | 299 | 1 | **`17 / 17 / 17 / 17`** | 0 / 0 | 0 | `15 (13G/2g)` | 0 / 0 | 0 / 0 | `[1.28, 2.71]` | **`0 err, 0 warn`** |
| **`JOS 24`** | 33 | 574 | 5 | **`21 / 21 / 21 / 21`** | 0 / 0 | 1 (`v. 19`) | `16 (9G/7g)` | 3 / 3 (`vv. 3, 8, 15`) | 0 / 0 | `[1.12, 2.36]` | **`0 err, 0 warn`** |
| **TOTAL** | **128** | **2,144** | **29** | **`81 / 81 / 81 / 81`** | **0 / 0** | **3** | **`42 (33G/9g)`** | **5 / 5** | **0 / 0** | **`[1.00, 2.83]`** | **`0 err, 0 warn`** |

### Formatting & Hygiene Gates (All 4 Chapters)
- **All-caps `LORD` in `OAV`/`OLV`/`ODV`:** **`0`** (only allowed uppercase token is `YHWH` in `OAV`, `81×`).
- **Single square brackets `[...]` in `OLV`/`ODV`:** **`0`**.
- **Straight ASCII quotes (`'`/`"`/`` ` ``) across all tiers & notes:** **`0`**.
- **Chapter-level curly-quote balance (`export_bible.check_curly_balance`):** **100% balanced** across `analytical`, `literary`, `dynamic`, and `exegetical_note` on all 4 chapters. (Verse-level unpaired counts correspond strictly to multi-verse quotations that close cleanly within each chapter.)
- **Stray markdown italics (`*`/`_`) in `exegetical_note`:** **`0`**.
- **`shall` or contractions in `ODV`:** **`0`**.
- **Internal filenames (`brief_JOS.md`, `glossary_*.json`, etc.) or raw `snake_case` keys in public notes:** **`0`**.
- **Poetry / `\n` line breaks:** **`0`** (all 128 verses strictly `is_poetry: false`, `0` `\n`).
- **Aramaic tokens:** **`0`**.
- **Word-count ratio bounds `[0.85, 4.20]`:** **100% compliant** (`[1.00, 2.83]`).
- **`auditor_model`:** **`""`** on `ch_21.json`–`ch_24.json`.

---

## 2. Divine Name & Foreign `H430` Verification

- **`H3068` (`יהוה`):** Verified per-verse and per-chapter exact **`81/81/81`** (`OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`).
- **`H410` (`אֵל`):** All **`3×`** capitalized for Yahweh (`22:22#1, 22:22#4, 24:19#14`).
- **Doubled Triad (`22:22`):** `אֵל אֱלֹהִים יְהוָה` ×2 rendered cleanly without extra `Yahweh`:
  - `OAV`: `God [El], God [Elohim], YHWH! God [El], God [Elohim], YHWH!`
  - `OLV`/`ODV`: `The Mighty One, God, Yahweh! The Mighty One, God, Yahweh!`
- **Foreign `H430` (`9×`, ALL lowercase `gods` across all 3 tiers — `27/27`):**
  - `23:7#9` (`אֱלֹהֵיהֶם`): `their gods` (all tiers)
  - `23:16#11` (`אֱלֹהִים אֲחֵרִים`): `other gods` (all tiers)
  - `24:2#22` (`אֱלֹהִים אֲחֵרִים`): `other gods` (all tiers)
  - `24:14#11` (`אֱלֹהִים`): `the gods` (all tiers)
  - `24:15#15` (`אֱלֹהִים`): `the gods` (all tiers)
  - `24:15#24` (`אֱלֹהֵי הָאֱמֹרִי`): `the gods of the Amorites` (`OAV`) / `the Amorite gods` (`OLV`/`ODV`)
  - `24:16#10` (`אֱלֹהִים אֲחֵרִים`): `other gods` (all tiers)
  - `24:20#6` (`אֱלֹהֵי נֵכָר`): `foreign gods` (all tiers)
  - `24:23#4` (`אֱלֹהֵי הַנֵּכָר`): `the foreign gods` (all tiers)

---

## 3. *Ketiv/Qere* Hard Lock (`5/5` Verified)

| # | Ref | *Ketiv* | *Qere* (Base) | Primary Tiers Follow *Qere* | Note Cites Both `Ketiv` & `Qere` |
| :---: | :---: | :--- | :--- | :---: | :---: |
| 28 | **`21:27`** | `גלון` (*Galon*) | `גּוֹלָן` (*Golan*) | **PASS** (`Golan` in all 3 tiers) | **PASS** |
| 29 | **`22:7`** | `מעבר` (*from across*) | `בְּעֵבֶר` (*across / on the side of*) | **PASS** (`across` / `on the west side of`) | **PASS** |
| 30 | **`24:3`** | `וארב` (apocopated) | `וָאַרְבֶּה` (full-*heh*) | **PASS** (`multiplied` in all 3 tiers) | **PASS** |
| 31 | **`24:8`** | `ואבאה` (archaic) | `וָאָבִיא` (standard Hiphil) | **PASS** (`brought` in all 3 tiers) | **PASS** |
| 32 | **`24:15`** | `בעבר` (*on the side beyond*) | `מֵעֵבֶר` (*from beyond*) | **PASS** (`from beyond` / `beyond`) | **PASS** |

---

## 4. Morphology, Critical Cruces & OSHB Mis-Tag Checks

- **`21:36–37` (Reubenite Levitical Cities):** Present in both WLC (`B19a`) and Swete LXX (`B`); **unbracketed** in all 3 tiers; Ben Chayyim / Bomberg homoioteleuton (`עָרִים אַרְבַּע` at end of `vv. 35, 37`) accurately documented.
- **`22:17#9` (`מִמֶּנּוּ`):** OSHB tags `Sp1cp` (*from us*), actually **3ms** (*from it* — Peor’s iniquity; LXX `ἀπ᾽ αὐτοῦ`). Primary tiers rendered accurately (`from which` / `from its stain`); **note added** (Edit #4 below).
- **`22:29#3` (`מִמֶּנּוּ`):** OSHB tags `Sp1cp`, ambiguous with `3ms` (*from him [Yahweh]* / *from it*). `OAV` retains `away-from him [us]`; **note clarified** (Edit #5 below).
- **`22:34` (Altar of Witness):** MT ellipsis properly marked `[Witness]` in `OAV` only and smoothed without brackets in `OLV`/`ODV`; Swete LXX `ἐπωνόμασεν Ἰησοῦς` accurately noted.
- **`23:6#13` & `23:14#31` (`מִמֶּנּוּ`):** Both mis-tagged `Sp1cp` in OSHB; accurately rendered **3ms** (`from it` / `of it`) in all 3 tiers and transparently documented in notes.
- **`23:16#16` (`אַף`):** OSHB mis-tags `HTa` (*also*); accurately rendered as **`H639` *anger*** across all 3 tiers and documented in note.
- **`24:19` (`אֱלֹהִים קְדֹשִׁים` & `אֵל־קַנּוֹא`):** Plural-adjective concord with plural-of-majesty `אֱלֹהִים` and rare plene `קַנּוֹא` (`H7072`, verified `2×` OT: `JOS 24:19`, `NAM 1:2`) accurately translated and annotated.
- **Full-OT Hapax & Rarity Claims Verified Against `data/ot/`:**
  - `H7850` (`וּלְשֹׁטֵט`, `23:13#17`): **`1×`** OT (true hapax — confirmed).
  - `H3990` (`מַאֲפֵל`, `24:7#5`): **`1×`** OT (true hapax — confirmed).
  - `H427` (`הָאַלָּה`, `24:26#15`): **`1×`** OT (true hapax — confirmed).
  - `H7072` (`קַנּוֹא`, `24:19#15`): **`2×`** OT (`JOS 24:19; NAM 1:2` — confirmed).
  - `H7192` (`קְשִׂיטָה`, `24:32#22`): **`3×`** OT (`GEN 33:19; JOS 24:32; JOB 42:11` — confirmed).
  - `H5233` (`נְכָסִים`, `22:8#4`): **`5×`** OT (`JOS 22:8; 2CH 1:11–12; ECC 5:18; 6:2` — confirmed).
- **OSHB Auto-Gloss Leak Scan:** **`0` leaks** across all 128 verses (`wail`, `opulence`, `Rôsh`, `rising mist`, `vapour`, `fortunatus`, `Leb Qamay`, `partridge`, `Kenaanite`, `Tarah`, `Gaba`, `Dabareh`, `Jaazer` all absent from main tiers).
- **All 51 `glossary_historical.json` terms appearing in `JOS 21–24`** verified consistent (`H2764`, `H5159`, `H1285`, `H8451`, `H5387`, `H4294`, `H7626`, `H1486`, `H5712`, `H4908`, `H4196`, `H5930`, `H4503`, `H2077`, `H8002`, `H3548`, `H3881`, `H1471`, `H4428`, `H8199`, `H6635`, `H127`, `H776`, `H1697`, `H5647`, `H5650`, `H8104`, `H1692`, `H3372`, `H1288`, `H5315`, etc.).

---

## 5. Swete LXX & Qumran / DSS Witness Audit

- **Qumran / DSS Extant Bounds:** **PASS.** All four chapter-opening notes (`21:1, 22:1, 23:1, 24:1`) explicitly state that **zero archaeologically provenanced Qumran biblical manuscripts survive** for Joshua 21–24. Zero spurious citations of `4Q47`/`4Q48` or unprovenanced `XJosh` (MS 2713).
- **Swete LXX Alignment (`128/128` populated):**
  - `21:13–32` `τὰ ἀφωρισμένα` vs. `21:2–11, 34–42` `περισπόρια`: **verified exact**.
  - `21:22` (Kibzaim omitted, tally `τέσσαρες` retained), `21:35` (subtotal reduced to `τρεῖς`), `21:42 [1]–[4]` (Timnath-serah + flint knives): **verified exact**.
  - `22:10–34` `βωμός` (`vv. 10, 11, 16, 19a, 23, 26, 34`) vs. `θυσιαστήριον` (`vv. 19b, 28, 29a, 29b`): **corrected `22:10` precision** (Edit #3 below).
  - `22:34` (`ἐπωνόμασεν Ἰησοῦς`): **verified exact**.
  - `23:5` (wild beasts plus), `23:16` (abrupt minus after `προσκυνήσητε αὐτοῖς`): **verified exact**.
  - `24:1, 25` (*Shiloh* `εἰς Σηλώ` / `ἐν Σηλώ`), `24:30 [1]` (flint knives buried in Joshua’s tomb), `24:33 [1]–[2]` (Judges bridge / Eglon of Moab): **verified exact**.
  - All sixteen `1 Chr 6` verse-number cross-references in `ch_21.json` verified against `data/ot/1CH/ch_06.json` (`MT 6:39–64` = `ET 6:54–79`); WLC `1 Chr 6:43` (`חִילֵז`) precision added at `21:15` (Edit #1 below).

---

## 6. Itemized Surgical Edits Applied (`7` Apparatus Edits)

No main-tier (`OAV`/`OLV`/`ODV`) wording errors were found requiring Pass 2A correction. All **7** edits tighten factual, morphological, and text-critical precision inside `exegetical_note` fields:

| # | Ref | Field | Issue Caught | Surgical Fix Applied |
| :---: | :---: | :--- | :--- | :--- |
| **1** | `JOS 21:15` | `exegetical_note` | `1 Chr 6:58 [MT 6:43]` cited as `Hilen`, whereas WLC `1CH 6:43` writes `חִילֵז` (*Hilez*, final *zayin*). | Clarified: `spelled Hilen in English tradition (WLC 1 Chr 6:58 [MT 6:43] writes חִילֵז, ‘Hilez,’ a zayin/nun interchange)`. |
| **2** | `JOS 22:5` | `exegetical_note` | Count error: note said `locking six glossary terms` before listing **seven** (`H8104, H4687, H8451, H157, H1692, H5647, H5315`). | Corrected `six` → `seven`. |
| **3** | `JOS 22:10` | `exegetical_note` | Imprecision: claimed Swete LXX reserves `θυσιαστήριον` `strictly for Yahweh’s legitimate tabernacle altar (vv. 19b, 28, 29)`, overlooking that **`22:29a`** also uses `θυσιαστήριον` for the hypothetical disavowed sacrificial altar. | Refined to: `reserving θυσιαστήριον for sacrificial altars (Yahweh’s legitimate tabernacle altar in vv. 19b, 28, 29b, and the hypothetical sacrificial altar disavowed in v. 29a)`. |
| **4** | `JOS 22:17` | `exegetical_note` | Undocumented OSHB `Sp1cp` homographic mis-tag on **`22:17#9` `מִמֶּנּוּ`** (actually **3ms** *from it*, i.e., Peor’s iniquity; LXX `ἀπ᾽ αὐτοῦ`). | Appended `MORPHOLOGICAL NOTE` documenting 3ms reading vs. OSHB `Sp1cp` tag (aligning with `23:6` and `23:14`). |
| **5** | `JOS 22:29` | `exegetical_note` | Undocumented OSHB `Sp1cp` tag vs. `3ms` reading on **`22:29#3` `מִמֶּנּוּ`**, double `θυσιαστήριον` usage in LXX `22:29`, and unique LXX transliterated doublet `θυσίαις σαλαμεὶν`. | Added concise transparent annotation covering both `מִמֶּנּוּ` parsing and LXX `θυσιαστήριον`/`σαλαμεὶν`. |
| **6** | `JOS 24:1` | `exegetical_note` | Unnoted Swete LXX omission of `וּלְרָאשָׁיו` (*and its heads*) and officers/judges inversion matching `23:2`. | Appended concise note sentence on `וּלְרָאשָׁיו` omission and `γραμματεῖς ... δικαστάς` order. |
| **7** | `JOS 24:32` | `exegetical_note` | Unnoted Swete LXX substitution `παρὰ τῶν Ἀμορραίων τῶν κατοικούντων ἐν Σικίμοις` (*from the Amorites who dwelt in Shechem*) + omission of closing inheritance clause; unnoted 3mp `וַיִּהְיוּ` concord in MT. | Appended concise note covering both the LXX variant and MT 3mp `וַיִּהְיוּ` (`they became` in `OAV`, smoothed to `it became` in `OLV`/`ODV`). |

*(Note for Pass 2B Literary/Clean-Room Auditor: `ch_21..24.json` are ready for Pass 2B stylistic/echo scrutiny—e.g., light look at `21:45` `OLV` phrasing cadence alongside `23:14` and `24:15`.)*

---

## 7. Sign-Off Checklist (Pass 2A)
- [x] Only `JOS/ch_21.json`–`ch_24.json` edited; `ch_01..20.json`, glossaries, Pentateuch, Ruth, Judges, 1 Samuel, and NT untouched.
- [x] `auditor_model` left `""` on all 4 chapters.
- [x] `H3068` exact **`81/81/81`** (`7 + 36 + 17 + 21`).
- [x] All `9×` foreign `H430` strictly lowercase `gods`.
- [x] All `5/5` *Ketiv/Qere* pairs follow *Qere* and document both `Ketiv` and `Qere`.
- [x] Zero Qumran `JOS` fragments cited; all Swete LXX notes verified directly against `data/ot/JOS/ch_21..24.json`.
- [x] Post-edit `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` passed **`0 errors, 0 warnings`** on `c = 21, 22, 23, 24`.
