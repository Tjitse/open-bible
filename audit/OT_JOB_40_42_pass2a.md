# Pass 2A Fidelity Audit Report — Job (`JOB`) Chapters 40–42 (`B12`, Final Job Batch)

> **Scope:** `JOB 40–42` (`3` chapters, `75` verses, `633` WLC/OSHB tokens; `15` prose / `60` poetic incl. tricolon `42:3`)
> **Governance:** `CHARTER.md` v2.0, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`
> **Primary Sources Verified Against:** `sources/morphhb/wlc/Job.xml` (+ all `40` WLC XML files for OT frequency counts), `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, and `data/ot/JOB/ch_40..42.json`.
> **Pass 2A Gate:** `auditor_model` intentionally left `""` across all three chapters (`ch_40.json`–`ch_42.json`) for Pass 3 sign-off.

---

## 1. Quantitative & Hard-Lock Verification

| Gate | Expected (`brief_JOB.md` / `Job.xml`) | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `3` ch / `75` vv / `633` tok | `ch 40`: `32` vv (`215` tok); `ch 41`: `26` vv (`177` tok); `ch 42`: `17` vv (`241` tok) = **`75` vv / `633` tok** | PASS |
| Prose vs. Poetry Lock | `15` prose / `60` poetic | Prose (`0` `\n`): `40:1, 3, 6; 42:1, 7–17` (`15` vv); Poetic (exact `\n` parity, tricolon `42:3`): `60` vv | PASS |
| `is_paragraph_start` | `40: 1, 3, 6`; `41: 1`; `42: 1, 7, 12, 16` | Exact match with WLC section breaks (`x-pe` after `39:30, 40:2, 40:5, 42:6`; `x-samekh` after `41:26, 42:11, 42:15`) | PASS |
| `H3068` (`יְהוָה`) | `12` (`ch 40`: `3`; `ch 41`: `0`; `ch 42`: `9`) | `40:1, 3, 6` (`3`) + `42:1, 7[2×], 9[2×], 10[2×], 11, 12` (`9`) = **`12/12/12`** (`YHWH`/`Yahweh`/`Yahweh`), `0` `LORD` | PASS |
| `H3069` / `H3050` / `H136` / `H7585` | `0 / 0 / 0 / 0` | Verified absent in `Job.xml` (`ch 40–42`) | PASS |
| Other Divine Names | `40`: `H433=1` (`v.2`), `H410=2` (`vv.9,19`), `H7706=1` (`v.2`); `41`: `H410=1` (`v.17`); `42`: `0` | Verified exact against `Job.xml` | PASS |
| *Ketiv / Qere* | `7/7` verses / `7` pairs | `40:6` (multi-word `מנ סערה` [`n="M"`] / `מִן סְעָרָה`), `40:17` (`פחדו` / `פַחֲדָיו`), `41:4` (`לא` / `לוֹ`), `42:2` (`ידעת` / `יָדַעְתִּי`), `42:10` (`שבית` / `שְׁבוּת`), `42:11` (`אחיתיו` / `אַחְיוֹתָיו`), `42:16` (`וירא` / `וַיִּרְאֶה`) — **primary text follows *Qere*; notes document both verbatim** | PASS |
| False `Sp2fs` Pausal `2ms` Tags | `40:9` (`לָךְ`), `40:15` (`עִמָּךְ`), `40:28` (`עִמָּךְ`) | All `3` correctly rendered as `2ms` addressing Job and noted in apparatus | PASS |
| WLC `x-paseq` & Special Notes | `40:9, 23; 42:3, 8` (`paseq`); `40:6` (`M`), `40:10` (`1`), `40:19, 29` (`c`); `34` `KJV:` notes (`40:25–41:26`) | All verified exact against `Job.xml` | PASS |
| Hard Lexical Locks | `Behemoth` (`40:15`), `Leviathan` (`40:25`) | Transliterated across all 3 tiers; `0` *hippopotamus* / *crocodile* / *leprosy* / *hell* / *grave* in main text | PASS |
| Qumran / DSS Bounds | `0` Hebrew MSS; `11Q10` ends at `42:11` | Correctly stated in `40:1`, `41:1`, `42:1`, `42:11`, `42:12` | PASS |
| Hygiene & Typography | Curly quotes, `0` ASCII quotes, `0` contractions/`shall`/`behold`/`[...]` in OLV/ODV, `0` doubled words, `0` `*/_`/`->`, ratio `[0.85, 4.20]` | Clean (`42:7–8` multi-verse speech intentionally opens `“` in `42:7` and closes `”` in `42:8`); `0` `double-punct`; `0` meta-terms | PASS |

---

## 2. Swete LXX CSV Verification (`sources/LXX-Swete-1930/`)

- **`JOB 40` (`-5` shift):** Verified exact alignment across `MT 40:1–5 = Swete Job.39:31–35` and `MT 40:6–32 = Swete Job.40:1–27`. Every Greek quotation in `ch_40.json` matches `01-Swete_word_with_punctuations.csv` verbatim (note `Swete Job.40:20` contains critical sign `⸂⸆⸃`, omitted cleanly in `40:25` note).
- **`JOB 41` (`-1` shift):** Verified exact alignment across `MT 41:1–2 = Swete Job.41:1–2a` and `MT 41:3–26 = Swete Job.41:2b–25`. Every Greek quotation in `ch_41.json` matches `01-Swete_word_with_punctuations.csv` verbatim.
- **`JOB 42` (`1:1` alignment):** Every Greek quotation in `ch_42.json` matches `01-Swete_word_with_punctuations.csv` verbatim. Primary tiers translate **only** the `5` Hebrew words of MT `42:17`; the LXX-only colophon `[1]–[5]` remains strictly inside `exegetical_note`.
- **Word-count correction at `42:17`:** Programmatic inspection of Swete `Job.42:17` yields **`156` total whitespace tokens** = `7` Greek words translating MT `42:17` + `5` bracketed section markers (`[1]`–`[5]`) + **`144` Greek words** in the five-part colophon itself (`[1]`: 10, `[2]`: 24, `[3]`: 29, `[4]`: 61, `[5]`: 20 = `144`; `151` Greek words total for the verse). Updated `42:17` `exegetical_note` accordingly.

---

## 3. Programmatic OT Frequency, Hapax & BDB Homonym Verification

All `22` claimed hapax / rare / sole-occurrence forms (`H3250`, `H1915`, `H930`, `H8306`, `H6344`, `H4300`, `H6628`, `H3882`, `H2271`, `H7905`, `H2433`, `H5846`, `H3590`, `H5156`, `H1750`, `H1670`, `H8302a`, `H4551`, `H8455`, `H2303`, `H7192`, `H7658`, `H3224`, `H7103`, `H7163`, `H4915a`, `H7830`, `H4841`, `H4651`, `H944`, `H6752`) were verified programmatically against all WLC XML files in `sources/morphhb/wlc/` and BDB `mod` attributes in `sources/HebrewLexicon/BrownDriverBriggs.xml`. All key cross-references (`1 Kgs 8:48`, `Ps 140:13`, `Ps 126:4`, `Gen 11:6`, `Ps 131:1`, `Gen 18:27`, `Num 23:1`, `Gen 20:7`, `Deut 30:3`, `Ps 14:7`, `Ps 126:1`, `Gen 33:19`, `Josh 24:32`, `Ps 45:9`, `2 Kgs 9:30`, `Jer 4:30`, `Gen 50:23`, `Ps 128:6`, `Gen 25:8`, `Gen 35:29`, `Gen 36:33`, `Prov 8:22`, `Lev 23:40`, `Ps 74:14`, `Ps 104:26`, `Isa 27:1`, `2 Chr 33:11`, `Prov 15:1`, `Exod 21:6`, `Deut 15:17`, `Prov 31:24`, `Isa 23:8`, `Jer 1:13`, `Exod 15:11`, `Ps 29:1`, `Lam 3:13`, `Isa 41:15`) were confirmed in WLC XML.

**BDB Roman-numeral / OSHB tagging discrepancies caught & fixed:**
- `40:14`: `יָדָה II` → `יָדָה` (single root in BDB `j.at.aa`, no Roman numeral)
- `40:17`: `חָפֵץ II` / `חָפֵץ I` → `חָפַץ` (`H2654b`, `h.er.aa`, no `mod` numeral) vs. `חָפֵץ` (`H2654a`, `h.eq.aa`)
- `40:25`: `חֶבֶל III` → `חֵבֶל` (`H2256b`, `h.af.ac`, *pain, pang*) and `חֶבֶל II` (`H2256c`, `h.ag.ab`, *destruction*)
- `40:30`: Added note that OSHB tags `יִכְרוּ` as `H3738b` (*dig*) while BDB separates `כָּרָה I` (*dig*), `כָּרָה II` (*trade*, `H3739a`), and `כָּרָה III` (*feast*, `H3739b`)
- `41:4`: Added note that **OSHB mis-tags `בַּדָּיו` as `H907`** (BDB `בַּד III`, *idle talk/boasts*), whereas `Job 18:13` correctly carries `H905` (BDB `בַּד II`, *limbs/members*)
- `41:18`: Clarified `שִׁרְיָה` is **`H8302a` (`1×` in OT)**, distinct from `H8302b` (*body-armor*, `8×` in OT)
- `41:25`: Fixed **inverted BDB Roman numerals** — `מֹשֶׁל I` (`H4915a`, `m.dv.ad`, *likeness*, `1×`: `Job 41:25`) vs. `מֹשֶׁל II` (`H4915b`, `m.dw.ab`, *dominion*, `2×`: `Zech 9:10; Dan 11:4`)

---

## 4. Complete Itemized Surgical Edits Applied

### `translations/ot/JOB/ch_40.json` (`17` edits)
1. `40:2, 7, 8, 9, 13, 16, 21, 23, 26, 27, 29` (`exegetical_note`, `11` edits): Removed redundant trailing period immediately after Greek `;` / `·` punctuation (`;.`, `·.`).
2. `40:6` (`exegetical_note`): Replaced internal siglum `OAV` with reader-facing prose (`preserving the anarthrous noun in the analytical tier`).
3. `40:14` (`exegetical_note`): Removed non-existent BDB numeral `II` from `יָדָה H3034`.
4. `40:17` (`exegetical_note`): Corrected `חָפֵץ II` → `חָפַץ (H2654b, ‘bend down, stiffen,’ distinct from common חָפֵץ ‘delight in,’ H2654a)`.
5. `40:19` (`exegetical_note`): Replaced meta-phrase `followed in primary tiers` → `followed here`.
6. `40:25` (`exegetical_note`): Corrected `חֶבֶל III ‘labor pain’` → `חֵבֶל ‘pain, pang,’ H2256b, and חֶבֶל II ‘destruction,’ H2256c` (with `H2256a` on `חֶבֶל I`).
7. `40:30` (`exegetical_note`): Distinguished BDB `כָּרָה II` (`H3739a`) from OSHB's `H3738b` tag on `יִכְרוּ` and `כָּרָה III` (`H3739b`).

### `translations/ot/JOB/ch_41.json` (`7` edits)
1. `41:1` (`analytical`): Bracketed supplied rhetorical negative — `is [one] not cast-down?` → `is [one not] cast-down?` (Hebrew `הֲגַם אֶל־מַרְאָיו יֻטָל` has no `לֹא`).
2. `41:1, 2, 8` (`exegetical_note`, `3` edits): Removed redundant trailing period immediately after Greek `;` / `·` punctuation.
3. `41:4` (`exegetical_note`): Documented OSHB mis-tag `H907` (BDB `בַּד III` *idle talk/boasts*) vs. correct `BDB בַּד II H905` (*limbs/members*, cf. `18:13`).
4. `41:18` (`exegetical_note`): Clarified `H8302a` (`1×` in OT) vs. `H8302b` (*body-armor, coat of mail*, `8×` in OT).
5. `41:25` (`exegetical_note`): Fixed inverted BDB numerals: `BDB מֹשֶׁל I H4915a, 1× in OT` vs. `BDB מֹשֶׁל II H4915b, 2× in OT: Zech 9:10; Dan 11:4`.

### `translations/ot/JOB/ch_42.json` (`4` edits)
1. `42:3, 16` (`exegetical_note`, `2` edits): Removed redundant trailing period immediately after Greek `;` / `·` punctuation.
2. `42:4` (`exegetical_note`): Replaced meta-phrase `primary tiers set` → `the translation sets`.
3. `42:17` (`exegetical_note`): Corrected colophon word count (`156-word five-part colophon` → `144-word five-part colophon (42:17 [1]–[5]; 156 tokens total for Swete 42:17 including the 7-word MT translation and five bracketed markers)`) and replaced `apparatus note only; absent from MT and excluded from primary tiers` → `absent from MT and kept strictly in the apparatus`.

---

## 5. Post-Edit Pipeline Verification Output

- **`export_bible.audit_ot_chapter("JOB", ch, src, tr)`:**
  - `ch 40`: `([], [])` (`auditor_model=''`)
  - `ch 41`: `([], [])` (`auditor_model=''`)
  - `ch 42`: `([], [])` (`auditor_model=''`)
- **`verify_wisdom.verify_range("JOB", range(40, 43))`:**
  - `chapters: 3`, `verses: 75`, `poetry: 60`
  - `h3068: 12`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 12`, `olv_yahweh: 12`, `odv_yahweh: 12`
  - `kq_ok: 7`, `kq_total: 7`, `kq_pairs: 7`
  - `warnings: []`, `info: []`
  - `issues: ['JOB 40: missing auditor_model', 'JOB 41: missing auditor_model', 'JOB 42: missing auditor_model']` (`0` non-auditor issues; `auditor_model` intentionally left `""` for Pass 3).
