# Pass 2A Fidelity & Lexical Audit — Judges 17–21 (`JDG 17–21`)

> **Milestone:** Closing Judges & Milestone H1 (`5` chapters, `147` prose verses, `2,391` WLC tokens)  
> **Governance:** `CHARTER.md` v2.0 & `data\ot\JDG\brief_JDG.md`  
> **Auditor Scope:** Pass 2A Fidelity, Morphology, Lexical Locking, *Ketiv/Qere*, DSS Bounds & Hygiene (`auditor_model` intentionally left as `""` for Pass 3)  
> **Status:** **PASS — 0 errors, 0 warnings** on `export_bible.audit_ot_chapter` across all 5 chapters (`ch_17.json`–`ch_21.json`)

---

## 1. Quantitative Verification Matrix (`ch_17–21`)

| Ch | Verses | WLC Tokens | `is_poetry` | `\n` | `H3068` (Src / OAV / OLV / ODV) | `H3069` | `H430` | `H136` | WLC Paragraph Starts | K/Q (v/p) | Swete LXX (B) | `auditor_model` | Gate Result |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---|---|
| 17 | 13 | 192 | 0 | 0 | `3 / 3 / 3 / 3` | 0 | 1 | 0 | `1, 7` | `1/1` (`v. 2`) | `13/13` | `""` | **0 err / 0 warn** |
| 18 | 31 | 548 | 0 | 0 | `1 / 1 / 1 / 1` | 0 | 4 | 0 | `1, 2, 7` | `0/0` | `31/31` | `""` | **0 err / 0 warn** |
| 19 | 30 | 529 | 0 | 0 | `1 / 1 / 1 / 1` | 0 | 0 | 0 | `1` | `2/2` (`vv. 3, 25`) | `30/30` | `""` | **0 err / 0 warn** |
| 20 | 48 | 747 | 0 | 0 | `10 / 10 / 10 / 10` | 0 | 3 | 0 | `1, 3, 12, 17, 20, 24, 30, 35` | `1/1` (`v. 13`) | `48/48` | `""` | **0 err / 0 warn** |
| 21 | 25 | 375 | 0 | 0 | `7 / 7 / 7 / 7` | 0 | 2 | 0 | `1, 5, 13, 19, 23` | `2/2` (`vv. 20, 22`) | `25/25` | `""` | **0 err / 0 warn** |
| **Total** | **147** | **2,391** | **0** | **0** | **`22 / 22 / 22 / 22`** | **0** | **10** | **0** | **19** | **`6/6`** | **147/147** | `""` | **0 err / 0 warn** |

### Word-Count Expansion Ratios (Strict Charter Window: `[0.85, 4.20]`)

| Ch | `OAV` [min, max] | `OLV` [min, max] | `ODV` [min, max] |
|---:|---|---|---|
| 17 | `[1.62, 2.67]` | `[1.46, 2.75]` | `[1.42, 2.62]` |
| 18 | `[1.42, 2.33]` | `[1.21, 2.42]` | `[1.31, 2.23]` |
| 19 | `[1.54, 3.00]` | `[1.50, 2.75]` | `[1.25, 2.75]` |
| 20 | `[1.18, 2.77]` | `[1.18, 2.57]` | `[1.00, 2.50]` |
| 21 | `[1.62, 2.88]` | `[1.47, 3.00]` | `[1.20, 3.12]` |

All 441 tier renderings (`147 × 3`) lie comfortably inside `[0.85, 4.20]`.

---

## 2. Hard-Lock Compliance Audit

### 2.1 Divine Name Policy (`H3068`)
- Exact **`22/22/22`** match across source tokens, `OAV` (`YHWH`), `OLV` (`Yahweh`), and `ODV` (`Yahweh`):
  - `ch_17`: `vv. 2, 3, 13` (`3×`)
  - `ch_18`: `v. 6` (`1×`)
  - `ch_19`: `v. 18` (`1×`)
  - `ch_20`: `vv. 1, 18, 23 [3×], 26 [2×], 27, 28, 35` (`10×`)
  - `ch_21`: `vv. 3, 5 [2×], 7, 8, 15, 19` (`7×`)
- All-caps `LORD` occurrences in main tiers: **`0`**.

### 2.2 Masoretic *Ketiv/Qere* Registry (`6/6` Verified Directly Against `Judg.xml`)
All 6 pairs follow *Qere* in `OAV`, `OLV`, and `ODV`, and explicitly document both `Ketiv` and `Qere` in `exegetical_note`:

| # | Ref | *Ketiv* (WLC) | *Qere* (Main Tiers) | Status |
|---:|---|---|---|---|
| 15 | `17:2` | `ואתי` (archaic 2fs *ʾattî*) | `וְאַתְּ` (*wĕʾatt*) | **PASS** — `OAV/OLV/ODV` follow *Qere*; both documented |
| 16 | `19:3` | `להשיבו` (3ms suffix) | `לַהֲשִׁיבָהּ` (3fs suffix, “to bring her back”) | **PASS** — `OAV/OLV/ODV` follow *Qere*; both documented |
| 17 | `19:25` | `בעלות` (*băʿălôt*) | `כַּעֲלוֹת` (*kaʿălôt*, “as dawn rose”) | **PASS** — `OAV/OLV/ODV` follow *Qere*; both documented |
| 18 | `20:13` | *(omitted — qere wĕlōʾ kĕtîb)* | `בְּנֵי` (“sons of Benjamin”) | **PASS** — `OAV/OLV/ODV` follow *Qere*; note polished (see §4) |
| 19 | `21:20` | `ויצו` (3ms *wayṣaw*) | `וַיְצַוּוּ` (3mp *wayṣawwû*, “and they commanded”) | **PASS** — `OAV/OLV/ODV` follow *Qere*; both documented |
| 20 | `21:22` | `לרוב` (*lārôb/lĕrôb*) | `לָרִיב` (*lārîb*, “to contend / complain”) | **PASS** — `OAV/OLV/ODV` follow *Qere*; both documented |

### 2.3 Morphological & Special Marking Locks
- **`Sp2fs` tokens checked (`4/4`):**
  - `17:2` `לָךְ` — genuine `2fs` (Micah to his mother) → **PASS** (`OAV`: `you [fs.]`)
  - `17:3` `לָךְ` — pausal `2ms` mis-tag (mother to Micah) → **PASS** (`OAV`: `you [ms.]`)
  - `18:24` `לָּךְ` — pausal `2ms` mis-tag (Micah quoting Danites) → **PASS** (`OAV`: `you [ms.]`)
  - `19:20` `לָךְ` — pausal `2ms` mis-tag (old man to Levite) → **PASS** (`OAV`: `you [ms.]`, `your [ms.]`)
- **Homographic `מִמֶּנּוּ` (`Sp1cp` mis-tags):**
  - `18:26` — strictly `3ms` (“stronger than he” / “too strong for him”) → **PASS**
  - `20:45` — strictly `3ms` (“from him” / “of them” [Benjamin]) → **PASS**
  - `21:1` — genuinely `1cp` (“from us” / “among us”) → **PASS**
- **Special WLC Marking (`18:30`):** Verified directly in `sources/morphhb/wlc/Judg.xml` (`מְ<seg type="x-suspended">נַ</seg>שֶּׁ֜ה` + `<note n="7">Suspended letter(s)...</note>`). Primary tiers follow MT **`Manasseh`**; `exegetical_note` documents the suspended *nun*, *Moses* (`מֹשֶׁה`), Vulgate (`Moysi`), `LXX-A` (`Μωυσῆ`), `Swete LXX (B)` (`Μανασσή`), and *b. Bava Batra* 109b. Internal filename `Judg.xml`, raw attribute `x-suspended`, and JSON pipeline talk removed (see §4).
- **Editorial Refrain (`17:6; 18:1; 19:1; 21:25`):**
  - `17:6` and `21:25` match **verbatim** across all three tiers:
    - `OAV`: `In those days there [was] no king in Israel; each man would do [what was] right in his own eyes.`
    - `OLV`: `In those days there was no king in Israel; each person did what was right in his own eyes.`
    - `ODV`: `In those days Israel had no king, so everyone did whatever seemed right in their own eyes.`
  - `18:1` and `19:1` preserve the exact half-form opening clause.
- **Swete LXX (`B`) Verse-Boundary Splits & Key Variants:**
  - `18:17–18` split documented accurately with Greek citations → **PASS**
  - `18:31–19:1` shift (`19:1a` appended to `18:31`) documented accurately → **PASS**
  - `20:27–28` clause shift (MT `27a` inquiry verb moved into Swete `28`) documented accurately → **PASS**
  - `19:2` MT *was unfaithful* (`וַתִּזְנֶה`) faithfully translated; `Swete LXX (B)` (`ἐπορεύθη`) and `LXX-A` (`ὠργίσθη`) transparently contrasted → **PASS**
  - `19:22` `בְּנֵי־בְלִיַּעַל` and `וְנֵדָעֶנּוּ` (`ODV` locked to `GEN 19:5` parity: `so we can have sex with him!`) → **PASS**
  - `20:16` 700 left-handed slingers (`אִטֵּר יַד־יְמִינוֹ`, `קֹלֵעַ`, `וְלֹא יַחֲטִא`) → **PASS**

### 2.4 Qumran DSS Extant Bounds (`4QJudgᵇ` / `4Q50`, *DJD XIV*)
- **`ch_17`, `ch_18`, `ch_20`:** Zero extant DSS citations (`v. 1` notes explicitly state zero confirmed Qumran Judges fragments survive for those chapters).
- **`ch_19`:** `4Q50` cited **exclusively** on **`19:5–7`** (plus boundary overview in `19:1`).
- **`ch_21`:** `4Q50` cited **exclusively** on **`21:12–25`** (plus boundary overview in `21:1`).
- Zero hallucinated citations of `1Q6`, `4Q49`, or `4Q50` outside extant bounds.

### 2.5 Glossary Locking (`glossary_historical.json`, 44 Occurring Terms)
Spot-checked and verified across all 147 verses, including: `H3068` (`YHWH` / `Yahweh`), `H430` (`God` / `gods`), `H646` (`ephod`), `H6459` (`carved-image` / `carved image` / `carved idol`), `H4541` (`cast-metal-image` / `cast metal image`), `H8655` (`household-idols [teraphim]` / `household idols`), `H3548` (`priest`), `H3881` (`Levite`), `H1100` (`worthlessness [scoundrel]` / `worthless` / `wicked scoundrels`), `H2763` (`devote-to-destruction` / `devote to destruction` / `completely destroy`), `H5930` (`burnt offering`), `H8002` (`peace offering` / `fellowship offering`), `H5712` (`congregation` / `community`), `H6951` (`assembly`), `H2282` (`pilgrim-festival` / `festival`), `H7621` (`oath`), `H779` (`cursed`), `H1285` (`covenant`), `H727` (`ark`), `H4150` (`appointed-signal` / `appointed signal` at `20:38`), `H2428` (`valor`), `H4428` (`king`), `H7626` (`tribe`), `H5159` (`inheritance`), `H7965` (`peace`), and `H2490` (`began` override vs homograph *profane*).

---

## 3. Charter Formatting & Hygiene Checks
- `is_poetry: false` on **`147/147`** verses; **`0`** `\n` characters across all tiers.
- Single `[...]` brackets in `OLV`/`ODV`: **`0`**.
- Straight ASCII quotes (`'`/`"`): **`0`** across all tiers and notes.
- Curly quote balance (`export_bible.check_curly_balance`): **`100%` balanced** across all 5 full chapters in `OAV`, `OLV`, and `ODV` (single-verse flags on `18:9–10`, `19:18–19`, `19:23–24`, `20:4–7`, `20:8–10`, `20:12–13`, `21:6–7`, `21:10–11`, `21:17–18`, `21:20–22` are standard multi-verse continuous quotation marks that balance cleanly across each speech).
- Stray markdown `*` or `_` in `exegetical_note`: **`0`**.
- `shall` or contractions in `ODV`: **`0`**.
- Internal filenames / raw XML tags / JSON pipeline jargon in public notes: **`0`** (after surgical edits below).

---

## 4. Itemized Surgical Edits Applied (`8` Replacements Across `3` Files)

| File | Verse & Field | Before | After | Rationale |
|---|---|---|---|---|
| `ch_18.json` | `18:1` `exegetical_note` | `(x-suspended nun in מְנַשֶּׁה at 18:30—the sole special WLC marking in Judges!)` | `(suspended nun in מְנַשֶּׁה at 18:30—the sole special WLC marking in Judges!)` | Remove raw XML attribute label from public reader note |
| `ch_18.json` | `18:3` `dynamic` | `While they were staying near Micah’s house, they recognized the voice of the young Levite.` | `While they were near Micah’s house, they recognized the voice of the young Levite.` | Align with `18:2` (they lodged *at* Micah’s house) and MT `הֵמָּה עִם־בֵּית מִיכָה` (no verb “staying”) |
| `ch_18.json` | `18:10` `dynamic` | `a place that lacks nothing good on earth.”` | `a place that lacks nothing on earth.”` | Remove unsourced addition “good” (`טוֹבָה` is in v. 9, not v. 10) |
| `ch_18.json` | `18:30` `exegetical_note` | `SUSPENDED NUN (x-suspended) IN מְנַשֶּׁה!` | `SUSPENDED NUN IN מְנַשֶּׁה!` | Remove raw XML attribute tag from public heading |
| `ch_18.json` | `18:30` `exegetical_note` | `In WLC XML (Judg.xml), this word explicitly marks the letter nun as x-suspended (raised above the line inside מְנַשֶּׁה, flattened to ordinary Unicode in digitized JSON)—one of only four...` | `In the Westminster Leningrad Codex (WLC), this word explicitly raises the letter nun above the line as a suspended letter inside מְנַשֶּׁה—one of only four...` | Remove internal filename (`Judg.xml`), raw XML tag (`x-suspended`), and pipeline reference (`flattened to ordinary Unicode in digitized JSON`) |
| `ch_19.json` | `19:12` `exegetical_note` | `Seering dramatic irony drives the entire epilogue:` | `Searing dramatic irony drives the entire epilogue:` | Fix spelling typo (`Seering` → `Searing`) |
| `ch_20.json` | `20:4` `exegetical_note` | `(his concubine’s flight, his four-day delay, his servant, and the old Ephraimite host).` | `(his concubine’s flight, his five-day stay, his servant, and the old Ephraimite host).` | Accuracy vs `19:4–8` (three days + fourth day + lingering into the fifth day) |
| `ch_20.json` | `20:13` `exegetical_note` | `(ketiv: empty / omitted, reading literally ‘and Benjamin were not willing’)` | `(literally reading ‘and Benjamin were not willing’)` | Remove redundant JSON-like phrasing while keeping explicit `Ketiv`/`Qere` documentation |

*(No edits were required in `ch_17.json` or `ch_21.json`; both passed full lexical, textual, and formatting inspection clean.)*

---

## 5. Minor Non-Blocking Notes for Pass 2B / Pass 3
- **`20:33` (`גָבַע`):** Source dataset tags token #14 as `H1390` (*Gibeah*), while `OAV`/`OLV` render `Geba [Gibeah]` / `Geba` and `ODV` renders `Gibeah`, with the apparatus note clarifying the masculine/pausal spelling cleanly. Pass 2B may verify whether consistent `Gibeah` or `Geba` phrasing reads smoothest with `20:10`.
- **`21:22` (`ODV`):** `in the battle at Jabesh-gilead` and `voluntarily` are defensible dynamic-equivalence clarifications of `בַּמִּלְחָמָה` and the elders’ casuistic argument; leave to Pass 2B cadence review if tighter diction is desired.
- **`ch_17`–`21` `auditor_model`:** Left intentionally as `""` for Pass 3 final certification.
- **`sources/data` OCR observations (do NOT edit source JSON):** `ch_18:22` digitized Swete `lxx_text` contains `Μειξαίας` (for `Μειχαίας`) and `ch_20:30` contains `ἡμὲρᾳ` (grave accent for acute); neither was copied into translations or notes.
