# Wave E3 Pass 3 — Two-Stage Blind Back-Translation Audit (`EXO 28–34`)

- **Corpus:** Open Bible Clean-Room Old Testament — Wave E3, Part A (`EXO 28–34`, 7 chapters, **238 verses**)
- **Protocol:** Strict Two-Stage Blind Back-Translation (Stage 1: English-only `OLV`/`ODV` + `is_poetry` extraction without WLC/OSHB/`OAV`/`exegetical_note`; Stage 2: Unblind verification against `data/ot/EXO/ch_28..34.json`, `OAV`, `exegetical_note`, `brief_28_40.md`, `glossary_pentateuch.json`, `CHARTER.md` v2.0, `OT_EXO_28_34_fidelity_audit.md`, and `OT_EXO_28_34_literary_audit.md`)
- **Files Edited:** `translations/ot/EXO/ch_28.json`–`ch_34.json` (no other chapters or NT files touched)
- **Surgical Edits Applied:** **7 edits total across 6 verses** (`OAV`: `1`, `OLV`: `2`, `ODV`: `4`, `exegetical_note`: `0`)
- **`auditor_model` Stamped (all 7 chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 7 chapters

---

## 1. Per-Chapter Summary & Gate Matrix

| Ch. | Verses | `OAV` | `OLV` | `ODV` | `note` | Total Edits | `H3068` (`OAV`/`OLV`/`ODV`) | `is_poetry` | `ODV` `shall` / Contr. | `LORD` / `Jehovah` | Single `[...]` (`OLV`/`ODV`) | ASCII / MD / Dbl | Curly Quotes (`“ ”` & `‘ ’`) | Gate |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 28`** | 43 | 0 | 0 | 1 | 0 | **1** | `7 / 7 / 7` | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | 100% balanced | `0 err / 0 warn` |
| **`EXO 29`** | 46 | 0 | 1 | 1 | 0 | **2** | `13 / 13 / 13` | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | 100% balanced | `0 err / 0 warn` |
| **`EXO 30`** | 38 | 1 | 1 | 0 | 0 | **2** | `13 / 13 / 13` | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | 100% balanced\* | `0 err / 0 warn` |
| **`EXO 31`** | 18 | 0 | 0 | 0 | 0 | **0** | `5 / 5 / 5` | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | 100% balanced\* | `0 err / 0 warn` |
| **`EXO 32`** | 35 | 0 | 0 | 0 | 0 | **0** | `13 / 13 / 13` | **`1`** (`32:18`, `4/4/4`) | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | 100% balanced | `0 err / 0 warn` |
| **`EXO 33`** | 23 | 0 | 0 | 1 | 0 | **1** | `8 / 8 / 8` | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | 100% balanced | `0 err / 0 warn` |
| **`EXO 34`** | 35 | 0 | 0 | 1 | 0 | **1** | `16 / 16 / 17` | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | 100% balanced | `0 err / 0 warn` |
| **TOTAL** | **238** | **1** | **2** | **4** | **0** | **7** | **`75 / 75 / 76`** | **`1`** | **`0 / 0`** | **`0 / 0`** | **`0 / 0`** | **`0 / 0 / 0`** | **100% balanced** | **`0 err / 0 warn`** |

*\*Note: Nested multi-verse speech quotations properly open `‘` at `30:31` and `31:13` and close `’”` at `30:33` and `31:17` across all three tiers.*

---

## 2. Stage 1 (Blind) → Stage 2 (Unblind) Methodology

### Stage 1: Strict Blind Read
Only `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) were extracted from `translations/ot/EXO/ch_28.json`–`ch_34.json` into a clean blind file (`728` lines) and read end-to-end across all six pericopes:
1. Priestly vestments (`EXO 28`)
2. Ordination & daily *tamid* (`EXO 29`)
3. Incense altar, census ransom, basin, anointing oil, incense, artisans & Sabbath (`EXO 30–31`)
4. Golden Calf & poetic response `32:18` (`EXO 32`)
5. Provisional tent, intercession & cleft of the rock (`EXO 33`)
6. Thirteen Attributes, covenant renewal & Moses’s radiant face (`EXO 34`)

### Stage 2: Unblind Source Verification
Every blind English suspicion was audited directly against WLC/OSHB Hebrew (`data/ot/EXO/ch_28..34.json`), `OAV`, `exegetical_note`, `brief_28_40.md`, `glossary_pentateuch.json`, `CHARTER.md` v2.0, `EXO 20:5–6` and `25–27` cross-chapter parallels, and both prior Wave E3 reports. False alarms and intentional locked forms were left untouched; **7 genuine, minimal surgical edits** were applied.

---

## 3. Itemized Surgical Edits Applied (`7` Total)

| # | Ref | Tier | Blind Flag Category | Original | Revised | MT Verification & Ratio Check |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | **`EXO 28:38`** | `ODV` | Referent narrowing (`OLV` vs. `ODV`) | `so that their offerings will be accepted before Yahweh.` | `so that they will be accepted before Yahweh.` | MT `לְרָצוֹן לָהֶם` (`3mp` pronoun) denotes **the Israelites themselves** (and their worship), matching `OAV` (`for them`), `OLV` (`they`), `exegetical_note`, and Swete LXX `δεκτὸν αὐτοῖς`. (`24t`: `41w`, `1.71`) |
| 2 | **`EXO 29:5`** | `OLV` | Pronoun antecedent misfire | `and the breastpiece, and fasten it on him with the skillfully woven waistband of the ephod.` | `and the breastpiece, and fasten the ephod on him with its skillfully woven waistband.` | Blind English attached `it` to the immediately preceding noun *the breastpiece*; MT `וְאָפַדְתָּ` governs *the ephod* (aligned with `ODV` and eliminates duplicate `of the ephod`). (`19t`: `32w`, `1.68`) |
| 3 | **`EXO 29:22`** | `ODV` | Structural / list taxonomy error | `Take the fat from this ram: the fat tail, the fat covering the internal organs, the lobe of the liver, both kidneys with the fat on them, and the right thigh, because this is the ram of ordination.` | `Take from this ram the fat, the fat tail, the fat covering the internal organs, the lobe of the liver, both kidneys with the fat on them, and the right thigh, because this is the ram of ordination.` | Blind colon placed *the lobe of the liver, both kidneys,* and *the right thigh* under *the fat from this ram*. MT lists them as coordinate objects (`הַחֵלֶב וְהָאַלְיָה ... וְאֵת שׁוֹק הַיָּמִין`). (`27t`: `38w`, `1.41`) |
| 4 | **`EXO 30:4`** | `OAV` | Unsupported `corners` gloss | `upon its two corners [flanks] you shall make [them], upon its two sides,` | `upon its two flanks [sides] you shall make [them], upon its two sides,` | MT `שְׁתֵּי צַלְעֹתָיו` (`צֵלָע` `H6763`) means *flanks/sides*, never *corners* (consistent with `EXO 25:12, 14; 26:20, 26; 27:7`). (`20t`: `44w`, `2.20`) |
| 5 | **`EXO 30:4`** | `OLV` | Blind ambiguity & unsupported gloss | `on two of its corners, on its two opposite sides, you shall attach them,` | `on its two flanks, on its two opposite sides, you shall attach them,` | Removes ambiguous *on two of its corners* (which two of four?) and aligns `צַלְעֹתָיו` (`H6763`) with `EXO 25–27` (`sides`/`flanks`) while preserving MT’s doubled side phrasing (`צַלְעֹתָיו` / `צִדָּיו`). (`20t`: `37w`, `1.85`) |
| 6 | **`EXO 33:22`** | `ODV` | Register clash in theophany | `I will tuck you into a crevice in the rock` | `I will place you in a crevice in the rock` | *Tuck* reads overly domestic/informal against the Sinai theophany; *place* matches MT `וְשַׂמְתִּיךָ` (`שׂוּם`) cleanly in reverent contemporary English. (`11t`: `26w`, `2.36`) |
| 7 | **`EXO 34:9`** | `ODV` | Covenant term conflation | `and claim us as your own treasured possession.”` | `and claim us as your own inheritance.”` | MT `וּנְחַלְתָּנוּ` (`נָחַל` `H5157`) means *take as an inheritance*, distinct from `סְגֻלָּה` (`H5459`, *treasured possession* at `EXO 19:5`). Restores exact lexical distinction matching `OAV`/`OLV`. (`20t`: `40w`, `2.00`) |

---

## 4. Stage 1 Blind Flags Reviewed & Deliberately Retained (Zero Churn)

| Ref(s) | Blind Observation | Decision & Unblind Rationale |
| :--- | :--- | :--- |
| **`28:5` `OLV`** | `receive` vs. `ODV` `use` (`יִקְחוּ`) | **RETAINED** — Accurately conveys taking/receiving the donated sanctuary materials from ch. 25. |
| **`29:9` `OLV`/`ODV`** | `Aaron and his sons` before `tie caps on them` | **RETAINED** — MT itself places `לָהֶם` immediately after `אַהֲרֹן וּבָנָיו`; `exegetical_note` clearly explains the distinction between Aaron’s turban (`28:4, 39; 29:6`) and his sons’ caps (`28:40`). |
| **`30:21` `OLV`** | `for them, for him and for his offspring` | **RETAINED** — Faithful formal mirror of MT `לָהֶם לוֹ וּלְזַרְעוֹ`; `ODV` already smooths to `for Aaron and his offspring`. |
| **`30:36` `ODV`** | `place it` vs. `OLV` `place some of it` | **RETAINED** — First clause already captures partitive `מִמֶּנָּה` (*Grind some of it*); second `it` naturally refers to the pulverized portion without implying waste. |
| **`32:3` `ODV`** | `their gold earrings` | **RETAINED** — Matches MT `בְּאָזְנֵיהֶם` (*in their ears*). |
| **`32:4, 8, 11; 34:9` `OLV`** | Vocative `O` (`O Israel`, `O Yahweh`, `O Lord`) | **RETAINED** — Dignified liturgical `OLV` register (`brief_28_40.md` §2.1 explicitly models `O Lord` at `34:9`; `0` `O` vocatives in `ODV`). |
| **`32:29` `OLV`/`ODV`** | Resultative `have been ordained` vs. `OAV` imperative | **RETAINED** — Reflects Swete LXX aorist indicative `Ἐπληρώσατε` and idiomatically explains the Levites’ costly loyalty; `OAV` retains MT imperative and `exegetical_note` documents both. |
| **`32:35` `OLV`** | `made the calf that Aaron made` | **RETAINED** — Intentional MT double-agency paradox (`עָשׂוּ אֶת־הָעֵגֶל אֲשֶׁר עָשָׂה אַהֲרֹן`); `ODV` clarifies cleanly while `exegetical_note` unpacks the rhetorical force. |
| **`33:7` `OLV`/`ODV`** | `the tent` (`OLV`) vs. `a tent` (`ODV`) | **RETAINED** — Intentional formal vs. dynamic rendering of articular `הָאֹהֶל`, well documented in `exegetical_note`. |
| **`33:9` `OLV`/`ODV`** | `he would speak with Moses` (implicit subject) | **RETAINED** — Preserves MT’s exact implicit subject (`וְדִבֶּר`) and exact `H3068` count; `exegetical_note` confirms Yahweh as speaker. |
| **`34:7` `ODV`** | `parents’` vs. `EXO 20:5 ODV` `fathers’` | **RETAINED** — Matches `brief_28_40.md` §5.6 locked `ODV` wording verbatim. *(Cross-wave note: consider harmonizing `20:5` / `34:7` in a future Pentateuch-wide pass.)* |
| **`34:28` `OLV`/`ODV`** | `he wrote` (syntactic Moses vs. canonical Yahweh in `34:1`, `Deut 10:4`) | **RETAINED** — Preserves MT’s exact grammatical ambiguity (`וַיִּכְתֹּב`); `exegetical_note` thoroughly documents the crux. |
| **`34:29, 35` `OLV`** | `with him` (vs. `ODV` `with God`) | **RETAINED** — Preserves exact `0× H3068 / 0× H430` discipline in `OLV`; `ODV` resolves the blind-reader antecedent explicitly. |

---

## 5. Hard-Lock & Final Gate Verification

| Hard Lock / Gate | Status |
| :--- | :---: |
| `H3068` (`7/13/13/5/13/8/16 = 75`, `34:10` `ODV` explicit `Yahweh` → `76`) | **PASS** |
| `34:6` double Tetragrammaton comma lock (`“YHWH, YHWH,` / `“Yahweh, Yahweh,`) | **PASS** |
| `34:9` bis standalone `H136` → `Lord` (all 3 tiers) | **PASS** |
| `32:22` human `H113` → lowercase `my lord` (all 3 tiers) | **PASS** |
| `34:23` articular `הָאָדֹן יְהוָה אֱלֹהֵי יִשְׂרָאֵל` (`the Lord YHWH` / `the Lord Yahweh` / `the Sovereign Yahweh`) | **PASS** |
| `32:18` `is_poetry: true` with strict `4/4/4` `\n` line parity (sole poetic verse in `EXO 28–34`) | **PASS** |
| `28:28` (`מטבעתו`/`מִטַּבְּעֹתָיו`) & `32:19` (`מידו`/`מִיָּדָיו`) `Ketiv`/`Qere` notes | **PASS** |
| `32:32` aposiopesis em-dash (`—`) across all 3 tiers | **PASS** |
| `34:29–35` `shone` (`OAV`/`OLV`) / `radiant` (`ODV`) and `veil` (`34:33–35`) | **PASS** |
| `28:17–20` all 12 locked gemstones intact across all 3 tiers | **PASS** |
| All 3 Pass 2A `exegetical_note` fixes preserved verbatim (`28:22`, `28:29`, `34:6`) | **PASS** |
| `0` `LORD`/`Jehovah`; `0` single `[...]` in `OLV`/`ODV`; `0` ASCII quotes; `0` stray `*`/`_`; `0` `shall` or contractions in `ODV`; `0` doubled words; `0` archaisms in `OLV`/`ODV`; `100%` balanced curly double & single quotes per chapter/field | **PASS** |
| `auditor_model` set identically on `ch_28.json`–`ch_34.json` | **PASS** |
| `export_bible.audit_ot_chapter` across all 7 chapters | **`0 errors, 0 warnings`** |
