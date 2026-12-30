# Wave 3 Pass 2A — Lexical, Grammatical & Text-Critical Fidelity Audit (`GEN 31–36`)

> **Scope:** Genesis 31–36 (`6 chapters`, `210 verses`, `ch_31.json`–`ch_36.json`)
> **Governance:** `CHARTER.md` v2.0 (Section 5: Old Testament Governance)
> **Cross-Checked Inputs:**
> - `data\ot\glossary_pentateuch.json` (83 locked Pentateuch entries)
> - `data\ot\GEN\brief_26_36.md`
> - `data\ot\GEN\ch_{31..36}.json` (WLC Hebrew, OSHB morphology, Swete LXX Greek)
> - `sources\morphhb\wlc\Gen.xml` (raw WLC XML for *petuḥah* / *setumah* / *piska* / *puncta* / K-Q verification)
> - `json/ot/GEN\ch_{31..36}.json`
> **Automated Gate Result:** `audit_ot_chapter` — **`0 errors, 0 warnings`** across all 6 chapters (`210/210` verses verified)
> **Total Surgical Edits Applied:** **13** source-verified edits across 6 chapter JSON files (`1` tier punctuation fix + `12` Masoretic break / vocalization precision fixes in `exegetical_note`)

---

## 1. Executive Summary

Genesis 31–36 passed Pass 1 with exceptional lexical, morphological, and text-critical fidelity: exact Divine Name counts (`3× H3068`, `0× H3069`, `0× H136`), zero all-caps `LORD`, zero OSHB homograph gloss leaks (including all `43× אַלּוּף` = *chief* in ch. 36), zero pausal 2ms gender errors across all `8` mis-tagged `Sp2fs` tokens, accurate Swete LXX versification alignment (`31:44–54`, `32:1–33`, `35:16, 21–22`), verified extant Qumran/Judean Desert scroll bounds, and zero formatting/quote/bracket/ODV-`shall` gate violations.

Forensic cross-checking against raw **`sources/morphhb/wlc/Gen.xml`** uncovered **13 genuine, source-verified surgical fixes**—principally **3 false Masoretic paragraph-break claims** (`31:1`, `33:1`, `35:23`), **3 hedged `petuḥah/setumah` labels** (`36:1`, `36:20`, `36:31`), **5 generic break labels** sharpened to exact WLC `<seg>` tags (`32:4`, `33:18`, `34:1`, `35:1`, `35:9`), **1 punctuation harmonization** before the twelve-son roster (`35:22` `OLV`), and **1 pausal accent nuance** (`36:26` `דִישָׁן` at *atnaḥ*).

---

## 2. Divine Name Audit (`CHARTER.md` §5.1)

| Chapter | Verses | `H3068` (`יהוה`) WLC | `H3068` Verses | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | `LORD` (Main Tiers) | `H3069` | `H136` | `H430` | `H410` | `H7706` |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`GEN 31`** | 54 | **2×** | `31:3, 49` | 2× | 2× | 2× | **0** | 0 | 0 | 17× | `31:13, 29` (2×) | 0 |
| **`GEN 32`** | 33 | **1×** | `32:10` | 1× | 1× | 1× | **0** | 0 | 0 | 6× | 0 | 0 |
| **`GEN 33`** | 20 | **0×** | *none* | 0× | 0× | 0× | **0** | 0 | 0 | 4× | `33:20` (1×) | 0 |
| **`GEN 34`** | 31 | **0×** | *none* | 0× | 0× | 0× | **0** | 0 | 0 | 0× | 0 | 0 |
| **`GEN 35`** | 29 | **0×** | *none* | 0× | 0× | 0× | **0** | 0 | 0 | 10× | `35:1, 3, 7, 11` (4×) | `35:11` (1×) |
| **`GEN 36`** | 43 | **0×** | *none* | 0× | 0× | 0× | **0** | 0 | 0 | 0× | 0 | 0 |
| **TOTAL** | **210** | **3×** | `31:3, 49; 32:10` | **3×** | **3×** | **3×** | **0** | **0** | **0** | **37×** | **7×** | **1×** |

- **Compound `אֵל שַׁדַּי` (`35:11`, `H410 + H7706`):** Locked as `God Almighty` across all three tiers (`OAV`: `God Almighty [El Shaddai]`).
- **Pass:** Zero `H3068` drift, zero all-caps `LORD` in main tiers, zero capitalized `Lord` leaks (`0× H136` across `GEN 31–36`).

---

## 3. Aramaic, *Ketiv/Qere*, *Toledot*, *Puncta*, *Piska* & Versification Audit

| Feature | Verse(s) | WLC / Swete Source Verification | Translation Status |
| :--- | :--- | :--- | :--- |
| **Aramaic Phrase** | `31:47` | Tokens 4–5 `יְגַר` (`H3026`, `is_aramaic: true`, `ANp`) + `שָׂהֲדוּתָא` (`H3026`, `is_aramaic: true`, `ANp`) vs. Hebrew `גַּלְעֵד` (`H1567`). | **PASS:** `Jegar-sahadutha` vs. `Galeed` across all 3 tiers (`OAV` glosses `[Aram.: Heap of Witness]` / `[Heb.: Heap of Witness]`); earliest Aramaic phrase in the Hebrew Bible thoroughly documented. |
| **Swete LXX Reordering** | `31:44–54` | `LXX 31:44` = MT `44+50b`; `LXX 31:46` = MT `46+48a`; `LXX 31:48` = MT `51+52a+48b`; `31:51` blank (`has_lxx_text: false`) — NOT omitted; `LXX 31:52` = MT `52b`; `LXX 31:53` = MT `53a` (`κρινεῖ`); `LXX 31:54` = MT `53b+54`. | **PASS:** Every single realignment accurately cited; zero misattributed omissions. |
| **Swete LXX −1 Shift** | `32:1–33` | MT `32:1` = Eng/LXX `31:55`; MT `32:2–33` = Eng/LXX `32:1–32`; MT `32:33` Greek text sits in `ch_32.json` v. `32` (`ἕνεκεν γὰρ τούτου…`). | **PASS:** MT versification (`32:1–33`) preserved; every Greek quote checked against `ch_32.json` `lxx_text` matches at `v − 1`. |
| **Masoretic *Puncta Extraordinaria*** | `33:4` | Raw WLC token 8 `וַׄיִּׄשָּׁׄקֵׄהׄוּׄ` contains **exactly 6** `U+05C4` supralinear dots (`0x5c4`), verified codepoint-by-codepoint (`Gen.xml` `<note n="4">Puncta extraordinaria...</note>`). | **PASS:** Accurately described with classical Jewish interpretations (*Gen. Rab.* 78:9). |
| **Swete LXX Transposition** | `35:16, 21, 22` | `LXX 35:16` pulls MT `35:21` (*tower of Gader*) ahead of Rachel’s labor; `LXX 35:21` = MT `35:22a` + `καὶ πονηρὸν ἐφάνη ἐναντίον αὐτοῦ`; `LXX 35:22` = MT `35:22b`. | **PASS:** Documented accurately at `35:16, 21, 22`. |
| **Masoretic *Piska be-emtsa pasuq*** | `35:22` | Raw WLC XML confirms mid-verse `<seg type="x-pe">פ</seg>` right after `יִשְׂרָאֵ֑ל` plus 4 dual-accentuation `<rdg type="x-accent">` notes (`וַיִּשְׁכַּב`, `בִּלְהָה`, `אָבִיו`, `יִשְׂרָאֵל`). | **FIXED:** `OLV` closing `.` harmonized to `:` (`twelve:`) matching `OAV`/`ODV`; `35:23` note corrected (no second `פ`/`ס` break after `35:22`). |
| ***Toledot* Headings** | `36:1, 9` | `וְאֵלֶּה תֹּלְדוֹת עֵשָׂו` (`H8435`). | **PASS:** Harmonized with `2:4; 5:1; 6:9; 10:1; 11:10, 27; 25:12, 19` (`OAV`: `And these [are the] generations of Esau…`; `OLV`: `These are the generations of Esau…`; `ODV`: `This is the account of the family line of Esau…`). |
| ***Ketiv / Qere* Pairs** | `36:5, 14` | Raw WLC confirms both pairs: *Ketiv* `יעיש` (`H3274`) / *Qere* `יְעוּשׁ` (`H3266`); MT `36:18` writes `יְעוּשׁ` directly. | **PASS:** All tiers follow *Qere* (`Jeush`) uniformly across `36:5, 14, 18`; *Ketiv* documented at `36:5, 14`. |
| **`הַיֵּמִם` Hapax** | `36:24` | `H3222` (sole OT occurrence); SP `האימים`, Swete LXX `τὸν Ἰαμείν`, Vulgate `aquas calidas`. | **PASS:** Locked `hot springs` across all 3 tiers (`OAV`: `hot-springs [Heb. hayyēmim, meaning uncertain]`); all four traditions documented. |
| **`אַלּוּף` (`43×`)** | `36:15–43` | Exact WLC `H441` count = **43** (`15:5, 16:4, 17:5, 18:4, 19:1, 21:1, 29:5, 30:5, 40:4, 41:3, 42:3, 43:3`). | **PASS:** Zero `tame/docile/ox/intimate` leaks anywhere. `36:30` `לְאַלֻּפֵיהֶם` idiomatically rendered `clan by clan` (`OLV`) / `by their clans` (`ODV`). |

---

## 4. Homograph, Lexical & Pausal 2ms Override Audit

### 4.1 All 8 Mis-Tagged `Sp2fs` Pausal 2ms Suffixes (+ 1 Authentic `Sp2fs`)
| Verse | Token | OSHB Tag | Actual Grammar | Translation Verified |
| :--- | :--- | :--- | :--- | :--- |
| `31:3` | #11 `עִמָּךְ` | `HR/Sp2fs` | Pausal 2ms (Yahweh → Jacob) | **PASS** (`with you`, masc. sg., override noted) |
| `31:12` | #21 `לָּךְ` | `HR/Sp2fs` | Pausal 2ms (Angel → Jacob) | **PASS** (`to you`, masc. sg., override noted) |
| `31:32` | #15 `לָךְ` | `HR/Sp2fs` | Pausal 2ms (Jacob → Laban) | **PASS** (`for yourself` / `take it`, masc. sg., override noted) |
| `32:10` | #16 `עִמָּךְ` | `HR/Sp2fs` | Pausal 2ms (Yahweh → Jacob) | **PASS** (`with you`, masc. sg., override noted) |
| `32:13` | #5 `עִמָּךְ` | `HR/Sp2fs` | Pausal 2ms (Yahweh → Jacob) | **PASS** (`with you`, masc. sg., override noted) |
| `33:5` | #12 `לָּךְ` | `HR/Sp2fs` | Pausal 2ms (Esau → Jacob) | **PASS** (`with you`, masc. sg., override noted) |
| `33:9` | #10 `לָךְ` | `HR/Sp2fs` | Pausal 2ms (Esau → Jacob) | **PASS** (`to you` / `yours`, masc. sg., override noted) |
| `33:11` | #7 `לָךְ` | `HR/Sp2fs` | Pausal 2ms (Jacob → Esau) | **PASS** (`to you`, masc. sg., override noted) |
| `35:17` | #12 `לָךְ` | `HR/Sp2fs` | **Authentic 2fs** (Midwife → Rachel) | **PASS** (`for you`, fem. sg., confirmed in note) |

### 4.2 Key Flagged Homographs & Morphology Traps
- **`31:42` `כַּפַּי` (`H3709`, mis-tagged `HNcfdc/Sp1cp`):** **PASS** — rendered `my palms [hands]` (`OAV`) / `my hands` (`OLV`/`ODV`), mis-tag explicitly noted.
- **`33:5, 11` `חָנַן` (`H2603a`):** **PASS** — rendered `graciously-given` / `been gracious to me` (zero `be loathsome` leaks).
- **`34:2` `נְשִׂיא` (`H5387a`) & `עָנָה` (`H6031b`):** **PASS** — `chieftain [prince]` / `prince` (zero `rising mist`) and `humiliated [violated]` / `violated` / `forced himself on her, and humiliated her` (zero `be occupied`).
- **`34:8` `חָשַׁק` (`H2836a`):** **PASS** — `longs for` across all 3 tiers (zero `furnish with fillets`).
- **`34:27` `חָלָל` (`H2491a`):** **PASS** — `the slain` across all 3 tiers (zero `profaned`).
- **Remaining `brief_26_36.md` §1.3A traps (`31:6, 7, 14, 32, 34, 38, 41, 43, 50, 51, 52, 54; 32:5, 8, 11, 14, 15, 22; 33:4, 9, 17; 34:7; 35:2, 27; 36:7, 24`):** **ALL PASS** across `OAV`/`OLV`/`ODV` (zero homograph gloss leaks).
- **Locked Glossary Consistency:** `H1285` (`covenant`, `31:44`), `H4676`/`H4678` (`pillar`, all `9×`), `H4503` (`gift`/`present`, all `5×` in `32:14, 19, 21, 22; 33:10`), `H3722` (`cover-over [appease]` / `appease`, `32:21`), `H2617` (`steadfast-love` / `steadfast love` / `unfailing love`, `32:11`), `H2580` (`favor`, all `4×` in `32:6; 33:8, 10, 15; 34:11`), `H1060` (`firstborn`, `35:23; 36:15`), `H5315` (`soul`/`life`/`persons`, all `5×`), `H7706` (`God Almighty`, `35:11`).
- **First-Occurrence Claims Verified in `data/ot/GEN/ch_01..36.json`:** `31:54` `זֶבַח`/`זָבַח` (`H2077`/`H2076`), `32:33` `בְנֵי־יִשְׂרָאֵל`, `35:2` `טָהֵר` (`H2891`), `35:5` `חִתַּת` (`H2847`), `35:14` `נֶסֶךְ`/`נָסַךְ` (`H5262`/`H5258`), `35:21` first narrator use of `יִשְׂרָאֵל` for Jacob. All **verified true**.

---

## 5. Swete LXX & Qumran / Judean Desert Bounds Audit

### 5.1 Swete LXX Greek Quotations
Every contiguous Greek quote across all 210 `exegetical_note` fields was programmatically normalized and verified verbatim against `data/ot/GEN/ch_{31..36}.json` `lxx_text` (including `-1` offset lookup for `ch_32`, `ch_31:51` → `31:48`, `ch_35:22` → `35:21`, and cross-chapter references such as `28:3` `ὁ θεός μου` cited at `35:11`, `34:2` `Χορραῖος` cited at `36:2`, and `36:31` Codex A `ἐν Ἰερουσαλήμ` vs. other LXX mss `ἐν Ἰσραήλ`). **Result: 100% verbatim match, zero fabricated or garbled Greek.**

### 5.2 Qumran / Judean Desert Manuscript Bounds
All scroll citations across all 210 verses were programmatically extracted and checked against `brief_26_36.md` §4.1:
- **Zero lacunose/excluded scrolls cited** (`1Q1`, `4Q2–4`, `4Q6–11`, `6Q1`, `8Q1` absent across all 210 verses).
- **`GEN 31`:** Zero biblical DSS cited; `4Q364` explicitly labeled non-biblical *Reworked Pentateuch B* (`31:47–53`).
- **`GEN 32`:** `Mur 1` (distinguished as non-Qumran Bar Kokhba refuge-cave scroll) cited strictly at `32:4–5, 30, 33`; `4Q364` explicitly labeled non-biblical (`32:18–20, 26–30`).
- **`GEN 33`:** `Mur 1` cited strictly at `33:1`.
- **`GEN 34`:** `4QGenⁿ` (`4Q576`: `34:7, 9–10`), `4QGen-Exodᵃ` (`4Q1`: `34:17–21`), `Mur 1` (`34:5–7, 30–31`); `4Q364` labeled non-biblical (`34:2`).
- **`GEN 35`:** `4QGen-Exodᵃ` (`4Q1`: `35:17–29`), `Mur 1` (`35:1, 4–7`), `Sdeir 1` (`35:6–10, 24, 26–29`); `4Q364` labeled non-biblical (`35:28`).
- **`GEN 36`:** `4QGen-Exodᵃ` (`4Q1`: `36:2–10, 12–13, 19, 21–22, 24–27`), `2QGen` (`2Q1`: `36:6, 35–37`), `4QGenᵉ` (`4Q5`: `36:43`), `Sdeir 1` (`36:1–2, 5–17`).
- **Pass:** 100% bounds-verified.

---

## 6. Itemized Surgical Edits Applied (13 Edits)

| # | Verse | Field | Issue Found (Source-Verified in Raw `Gen.xml`) | Fix Applied |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `GEN 31:1` | `exegetical_note` | Falsely claimed *“WLC opens a petuḥah paragraph break”*; raw `Gen.xml` shows `Gen.30.43` has **no** `x-pe`/`x-samekh` marker. | Revised to state accurately that `Gen 30:43` carries no formal *petuḥah* or *setumah* marker in WLC. |
| 2 | `GEN 32:4` | `exegetical_note` | Generic *“paragraph break”* (`Gen.32.3` closes with `x-pe`). | Sharpened to *“petuḥah (פ) paragraph break (following the x-pe marker closing 32:3)”*. |
| 3 | `GEN 33:1` | `exegetical_note` | Falsely claimed *“WLC opens a paragraph break”*; raw `Gen.xml` shows `Gen.32.33` has **no** `x-pe`/`x-samekh` marker. | Revised to state accurately that WLC carries no formal *petuḥah* or *setumah* marker at `32:33`. |
| 4 | `GEN 33:18` | `exegetical_note` | Generic *“paragraph break”* (`Gen.33.17` closes with `x-samekh`). | Sharpened to *“setumah (ס) paragraph break (following the x-samekh marker closing 33:17)”*. |
| 5 | `GEN 34:1` | `exegetical_note` | Generic *“paragraph break”* (`Gen.33.20` closes with `x-samekh`). | Sharpened to *“setumah (ס) paragraph break (following the x-samekh marker closing 33:20)”*. |
| 6 | `GEN 35:1` | `exegetical_note` | Generic *“paragraph break”* (`Gen.34.31` closes with `x-pe`). | Sharpened to *“petuḥah (פ) paragraph break (following the x-pe marker closing 34:31)”*. |
| 7 | `GEN 35:9` | `exegetical_note` | Generic *“paragraph break”* (`Gen.35.8` closes with `x-pe`). | Sharpened to *“petuḥah (פ) paragraph break (following the x-pe marker closing 35:8)”*. |
| 8 | `GEN 35:22` | `literary` | Trailing period (`twelve.`) before the twelve-son list (`35:23–26`), inconsistent with `OAV` and `ODV` (`twelve:`). | Harmonized to `twelve:`. |
| 9 | `GEN 35:23` | `exegetical_note` | Falsely claimed *“WLC opens a paragraph break”*; raw `Gen.xml` places `Gen.35.22`’s sole `<seg type="x-pe">פ</seg>` **mid-verse** (*piska be-emtsa pasuq*), not at verse end. | Corrected to state accurately that `35:23` continues directly from `35:22`’s closing header and that WLC’s `פ` sits mid-verse inside `35:22`. |
| 10 | `GEN 36:1` | `exegetical_note` | Hedged *“petuḥah/setumah”* (`Gen.35.29` closes with `x-pe`). | Sharpened to exact *“petuḥah (פ) paragraph break (following the x-pe marker closing 35:29)”*. |
| 11 | `GEN 36:20` | `exegetical_note` | Hedged *“petuḥah/setumah”* (`Gen.36.19` closes with `x-samekh`). | Sharpened to exact *“setumah (ס) paragraph break (following the x-samekh marker closing 36:19)”*. |
| 12 | `GEN 36:26` | `exegetical_note` | Omitted pausal accent context for WLC’s pointing `דִישָׁן`. | Added *“at atnaḥ (major pause)”* (verified directly in raw `Gen.xml` `n="1"`). |
| 13 | `GEN 36:31` | `exegetical_note` | Hedged *“petuḥah/setumah”* (`Gen.36.30` closes with `x-pe`). | Sharpened to exact *“petuḥah (פ) paragraph break (following the x-pe marker closing 36:30)”*. |

---

## 7. Final Hard-Gate Verification Matrix

| Gate | Requirement | Result (`GEN 31–36`, 210 Verses) |
| :--- | :--- | :---: |
| `audit_ot_chapter` | `0 errors, 0 warnings` on all 6 chapters | **PASS (`0 errors, 0 warnings`)** |
| Poetry flag | `is_poetry: false` on all 210 verses | **PASS (`210/210 false`)** |
| Single brackets `[...]` | Zero in `OLV` and `ODV` | **PASS (`0`)** |
| Straight ASCII quotes | Zero `'` or `"` in tiers and `exegetical_note` | **PASS (`0`)** |
| Balanced curly quotes | 100% balanced `‘ ’` / `“ ”` per chapter and note | **PASS (`100%`)** |
| Stray markdown italics | Zero `*italic*` / `*` in `exegetical_note` | **PASS (`0`)** |
| `ODV` `shall` | Zero `shall` / `shan’t` in `ODV` | **PASS (`0`)** |
| `H3068` Divine Name | `3× YHWH` (`OAV`), `3× Yahweh` (`OLV`/`ODV`), `0× LORD` | **PASS (`3/3/3`, `0 LORD`)** |
| Raw WLC break fidelity | Exact `פ`/`ס` match against `sources/morphhb/wlc/Gen.xml` | **PASS (post-edit `100%`)** |

**Pass 2A Verdict:** **CLEARED** for Wave 3 Pass 2B (Literary Cadence, Poetic Voice & Clean-Room Originality Audit) and Pass 3 (Blind Back-Translation Audit).
