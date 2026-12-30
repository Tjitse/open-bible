# Pass 2A Fidelity & Lexical Audit — 1 Samuel 5–8 (`1SA 5–8`)

- **Scope:** `json/ot/1SA/ch_05.json` – `ch_08.json` (**4 chapters, 72 prose verses, 1,171 WLC tokens**)
- **Governance:** `CHARTER.md` (v2.0), `data/ot/1SA/brief_1SA.md`, `data/ot/glossary_historical.json`
- **Source Baseline:** WLC/OSHB (`data/ot/1SA/ch_05..08.json`), Swete LXX (Codex Vaticanus [B], 72/72 aligned), *DJD XVII* (`4QSamᵃ` / `4Q51`)
- **`auditor_model`:** Intentionally left **`""`** across all 4 chapters (stamped exclusively in Pass 3)
- **Verification Gate:** `export_bible.audit_ot_chapter('1SA', c, src_ch, tr_ch)` for `c in (5, 6, 7, 8)` → **`0 errors, 0 warnings`** on ALL 4 chapters

---

## 1. Quantitative & Structural Ground Truth

| Ch | Vv | Tokens | `is_poetry: false` | `\n` Count | `H3068` (Src/OAV/OLV/ODV) | `H430` (Cap / Lower) | K/Q (v/p) | WLC Para Starts | Swete LXX | `4QSamᵃ` (`4Q51`) Extant Bounds | Ratio Range | Gate (`errs/warns`) |
|---:|---:|---:|---:|---:|---|---|---|---|---|---|---|---:|
| 5 | 12 | 218 | 12/12 | 0 | **`4/4/4/4`** (vv. 3, 4, 6, 9) | 12 (11 / 1 at `5:7`) | **3/3** (vv. 6, 9, 12) | 1, 6, 9 | 12/12 | `5:8–12` (NOT `5:1–7`) | `[1.29, 2.25]` | **`0 / 0`** |
| 6 | 21 | 395 | 21/21 | 0 | **`13/13/13/13`** (vv. 1, 2, 8, 11, 14, 15×2, 17, 18, 19×2, 20, 21) | 4 (3 / 1 at `6:5b`) | **2/2** (vv. 4, 5) | 1, 15, 17, 18, 21 | 21/21 | `6:1–13, 16–18, 20–21` (NOT `6:14–15, 19`) | `[1.44, 2.85]` | **`0 / 0`** |
| 7 | 17 | 287 | 17/17 | 0 | **`17/17/17/17`** (vv. 1×2, 2, 3×2, 4, 5, 6×2, 8, 9×3, 10, 12, 13, 17) | 2 (1 at `7:8` / 1 at `7:3`) | **1/1** (v. 9) | 1, 2, 3, 5 | 17/17 | `7:1` (NOT `7:2–17`) | `[1.19, 2.20]` | **`0 / 0`** |
| 8 | 22 | 271 | 22/22 | 0 | **`6/6/6/6`** (vv. 6, 7, 10, 18, 21, 22) | 1 (0 / 1 at `8:8`) | **1/1** (v. 3) | 1, 4, 7, 10, 11, 22 | 22/22 | `8:7, 9–20` (NOT `8:1–6, 8, 21–22`) | `[1.25, 3.83]` | **`0 / 0`** |
| **Total** | **72** | **1,171** | **72/72** | **0** | **`40/40/40/40`** | **19 (15 / 4)** | **7/7** | **18** | **72/72** | **100% strictly bounded** | **`[1.19, 3.83]`** | **`0 / 0`** |

---

## 2. Hygiene, Charter & Clean-Room Checks

| Check | Result |
|---|---|
| `H3068` Divine Name Lock (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`) | **PASS** (`40/40/40/40`, `0` all-caps `LORD`, `0` stray `Lord`) |
| `H430` Foreign deity lowercase (`5:7` *our god*, `6:5` *your gods*, `7:3` *foreign gods*, `8:8` *other gods*) | **PASS** (100% lowercase in all 3 tiers; Israel’s God 15/15 capitalized) |
| Prose / Line-Break Lock (`is_poetry: false`, `0` `\n`) | **PASS** (`72/72` verses, `0` `\n`) |
| ASCII Quotes (`'` / `"`), Backticks, Stray `*` / `_` | **PASS** (`0` hits across all tiers, notes, and pericope titles) |
| Curly Quote Balance (`export_bible.check_curly_balance` + per-verse double-quote parity) | **PASS** (`0` imbalances across all 4 chapters) |
| Single Square Brackets `[...]` in `OLV`/`ODV` | **PASS** (`0` hits) |
| `ODV` `shall` / Contractions (`’t`, `’re`, `’ve`, `’ll`, `’d`, `’m`, `it’s` etc.) | **PASS** (`0` hits) |
| Internal Filenames / Raw JSON Keys in `exegetical_note` | **PASS** (`0` hits) |
| Word-to-Token Ratios (`[0.85, 4.20]`) | **PASS** (all verses inside `[1.19, 3.83]`) |
| Verified `Token #N` Index Citations in `exegetical_note` | **PASS** (`17/17` verified exact against WLC `tokens[N-1]`) |
| Verified Swete LXX (B) Greek Quotations | **PASS** (1 minor slip caught & fixed at **`8:16`**; `8:18` enriched) |
| Clean-Room Originality & Archaism Scan (`thou`, `thee`, `thy`, `hath`, `unto`, `emerods`, KJV clones) | **PASS** (`0` violations; minor KJV-ish phrasing at `OLV 6:19` tightened) |

---

## 3. *Ketiv/Qere* Hard-Lock Audit (`7/7`)

| # | Ref | Tok# | *Ketiv* (written) | *Qere* (read — primary tiers) | Primary Tiers Match *Qere*? | Note Documents Both? |
|---:|---|---:|---|---|---|---|
| 1 | `5:6` | `#9` | `בעפלים` | `בַּטְּחֹרִים` | YES (*tumors*) | YES |
| 2 | `5:9` | `#21` | `עפלים` | `טְחֹרִים` | YES (*tumors*) | YES |
| 3 | `5:12` | `#6` | `בעפלים` | `בַּטְּחֹרִים` | YES (*tumors*) | YES |
| 4 | `6:4` | `#12` | `עפלי` | `טְחֹרֵי` | YES (*tumors of gold / golden tumors*) | YES |
| 5 | `6:5` | `#3` | `עפליכם` | `טְחֹרֵיכֶם` | YES (*images of your tumors*) | YES |
| 6 | `7:9` | `#6` | `ויעלה` | `וַיַּעֲלֵהוּ` | YES (*offered it up*) | YES |
| 7 | `8:3` | `#4` | `בדרכו` | `בִּדְרָכָיו` | YES (*in his ways*) | YES |

---

## 4. Key Morphology, Cruces & OSHB Trap Verification

- **`5:4` `רַק דָּגוֹן נִשְׁאַר עָלָיו`:** Faithfully rendered across all tiers (*only Dagon [his trunk] remained to him* / *only the trunk of Dagon remained* / *only his torso was left*), documenting metonymy, possible `גֵּו` elision, and Swete B `πλὴν ἡ ῥάχις Δαγὼν ὑπελείφθη`.
- **`5:6, 9; 6:1` Swete LXX (B) Pluses:** All three expansions (ashdod/mice/ships at `5:6`, Gittites’ votive seats at `5:9`, mice swarm at `6:1`) verified verbatim against `lxx_text` and accurately documented.
- **`5:8, 11; 6:4×2, 12, 16, 18; 7:7` (`סֶרֶן`, `H5633`, `8×`):** Strictly locked as `lord [ruler]` (`OAV`), `lord` (`OLV`), and `ruler` (`ODV`).
- **`6:19` Beth-shemesh Casualty Crux:** Exact MT `שִׁבְעִים אִישׁ חֲמִשִּׁים אֶלֶף אִישׁ` preserved in all 3 tiers without silent deletion; both `H3068` tokens preserved 1:1; Swete B `sons of Jechoniah` + `καί` documented; `4QSamᵃ` explicitly marked NOT extant.
- **`7:12` *Ebenezer*:** Locked `Ebenezer` (`Stone of Help`) with `עַד־הֵנָּה` rendered accurately and `הַשֵּׁן` vs. Swete B `τῆς παλαιᾶς` documented.
- **`8:7` Fronted Rejection:** Fronted objects `אֹתְךָ`/`אֹתִי` preserved clearly in all 3 tiers; both `מָאַס` tokens (`#15`, `#18`) override OSHB homograph gloss `flow; run`.
- **`8:8` Pausal `2ms` (`Sp2fs` Mis-Tag):** Token `#20` `לָךְ` correctly treated as `2ms` addressed to Samuel (never feminine) and explicitly documented as OSHB `HR/Sp2fs` mis-tag; `וַיַּעַזְבֻנִי` (`#12`) overrides `restore; repair`.
- **`8:11–18` `מִשְׁפַּט הַמֶּלֶךְ`:** Locked `custom` in `OAV`/`OLV` after surgical fix (see §5); all OSHB traps overridden (`8:12` `#7` `חָרַשׁ I` plow, `#9` `קָצַר II` reap; `8:18` `#10` `עָנָה I` answer; `8:20` `#10` `לָחַם II` fight).

---

## 5. Itemized Surgical Edits Applied (`12` replacements across `3` files)

### `ch_05.json` (`0` edits)
Clean pass — zero textual, lexical, morphological, glossary, or Swete LXX quotation defects found.

### `ch_06.json` (`4` edits)
1. **`6:5` (`ODV`):** `Make models of your tumors` → **`Make images of your tumors`** — enforces explicit `glossary_historical.json` `H6754` (`צֶלֶם`) 3-tier lock (*Lock ‘image’ across all three tiers*).
2. **`6:11` (`ODV`):** `and the models of their tumors.` → **`and the images of their tumors.`** — same `H6754` (`צֶלֶם`) 3-tier glossary lock.
3. **`6:18` (`ODV`):** `still stands as a landmark to this day` → **`remains to this day`** — removes subtle conceptual bleed from the LXX/Tg `great stone` variant (`הָאֶבֶן הַגְּדוֹלָה`) so `ODV` cleanly matches MT’s `אָבֵל הַגְּדוֹלָה` (*great meadow*), keeping the stone variant strictly in `exegetical_note`.
4. **`6:19` (`OLV`):** `he struck down of the people seventy men, fifty thousand men.` → **`he struck down seventy men, fifty thousand men, among the people.`** — tightens KJV-ish phrasing (`of the people`) into crisp formal English while keeping MT’s exact asyndetic numeral order.

### `ch_07.json` (`2` edits)
1. **`7:1` (`ODV`):** `and they consecrated his son Eleazar to take care of the ark of Yahweh.` → **`and they set his son Eleazar apart as holy to take care of the ark of Yahweh.`** — aligns `קִדְּשׁוּ` (`H6942`) with `glossary_historical.json` `ODV` lock (`set apart as holy / declare holy`).
2. **`7:17` (`exegetical_note`):** `Noun תְּשׁוּבָתוֹ (‘his return,’ H8666)` → **`Noun תְּשֻׁבָתוֹ (‘his return,’ defective WLC orthography from תְּשׁוּבָה H8666)`** — matches exact WLC token `#1` (`וּתְשֻׁבָתוֹ`).

### `ch_08.json` (`6` edits)
1. **`pericopes[1].title`:** `Samuel’s Warning on the Ways of a King` → **`Samuel’s Warning on the Custom of a King`** — aligns heading with `מִשְׁפַּט הַמֶּלֶךְ` and `brief_1SA.md`.
2. **`8:9` (`OLV`):** `the ways of the king` → **`the custom of the king`** — enforces `glossary_historical.json` `H4941` (`מִשְׁפָּט`) lock and restores the Hebrew distinction from `דֶּרֶךְ` (*ways* in `8:3, 5`).
3. **`8:11` (`OLV`):** `These will be the ways of the king` → **`This will be the custom of the king`** — same `H4941` (`מִשְׁפָּט`) lock and `דֶּרֶךְ` contrast.
4. **`8:15` (`OLV`):** `of your grainfields` → **`of your grain crops`** — tightens fidelity to `וְזַרְעֵיכֶם` (`H2233` `זֶרַע`, ‘seed / grain crops’; Swete `τὰ σπέρματα ὑμῶν`), distinguishing from `שְׂדוֹתֵיכֶם` (*fields*) in `8:14`.
5. **`8:16` (`exegetical_note`):** Corrected Swete LXX (B) exact quote from `τὰ βουκόλια ὑμῶν τὰ ἀγαθά` (‘your finest herds/cattle’) to exact `lxx_text` **`τὰ βουκόλια ὑμῶν καὶ τὰ ἀγαθὰ`** (lit. ‘your herds and the good things,’ noting the anomalous `καί`).
6. **`8:18` (`exegetical_note`):** Added Swete LXX (B)’s plural temporal shift **`ἐν ταῖς ἡμέραις ἐκείναις`** (‘in those days’) alongside the `ὅτι` explanatory plus.

---

## 6. Post-Edit Verdict

**PASS 2A COMPLETE — APPROVED FOR PASS 2B / PASS 3.**
All 4 chapters (`ch_05.json` – `ch_08.json`) pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**, exact **`40/40/40`** `H3068` parity, **`7/7`** *Ketiv/Qere* hard locks, strict `4QSamᵃ` (`4Q51`) extant bounds, verified Swete LXX quotes, and `auditor_model` preserved as `""`.
