# Pass 2A Exegetical, Morphological, Lexical & Apparatus Audit — Psalms 26–32 (`B5`)

- **Scope:** `translations/ot/PSA/ch_26.json` through `ch_32.json` (`7` chapters, `95` MT verses, `848` non-Ketiv tokens / `850` total WLC XML `<w>` tokens incl. `2` `x-ketiv`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Primary Sources Verified Directly:** `sources/morphhb/wlc/Ps.xml` (plus all `40` WLC XML files for corpus counts, deduplicating `x-ketiv`), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**`Swete Psa 25–31` = `MT 26–32`**, bypassing corrupted JSON `lxx_text`), `sources/SR/SR.tsv`
- **`auditor_model`:** Preserved untouched (`""`) across all `7` chapters (reserved for Pass 3)

---

## 1. Hard Locks & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `7` ch / `95` vv (`26:12`, `27:14`, `28:9`, `29:11`, `30:13`, `31:25`, `32:11`) | `7` ch / `95` vv | PASS |
| Tokens | `848` non-Ketiv (`850` WLC `<w>` incl. `2` `x-ketiv`) | `26`: 85/86; `27`: 149; `28`: 96; `29`: 91; `30`: 97/98; `31`: 220; `32`: 110 → **`848 / 850`** | PASS |
| Prose / Poetry | `2` prose (`30:1, 31:1`) / `93` poetic (incl. Cat. B `26:1, 27:1, 28:1, 29:1, 32:1`) | `2` prose (`0` `\n`) / `93` poetic (exact `OAV == OLV == ODV >= 2` `\n` parity) | PASS |
| `H3068` (`יְהוָה`) | `65` (`26`: 6; `27`: 13; `28`: 5; `29`: 18; `30`: 9; `31`: 10; `32`: 4) | `OAV: 65 YHWH`, `OLV: 65 Yahweh`, `ODV: 65 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (*Sheol*) | `2` (`30:4` [`EV 30:3`] & `31:18` [`EV 31:17`]) | `2/2` (`Sheol` across all 3 tiers) | PASS |
| `H5542` (*Selah*) | `3` (`32:4, 32:5, 32:7`) | `3/3` (dedicated line `\nSelah` across all 3 tiers) | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`26:2` `צרופה`/`צָרְפָה`, tok 4; `30:4` `מיורדי`/`מִיָּרְדִי`, tok 7) | `2/2` Qere in main tiers, both K & Q cited verbatim in `exegetical_note` | PASS |
| `27:13` *puncta extraordinaria* | `לׅׄוּלֵׅׄ֗אׅׄ`, WLC `n="4"` (sole in Psalms) | Confirmed in `Ps.xml` (`15` verses with `U+05C4`/`U+05C5` across `40` WLC files; `16` `n="4"` tags because `Deut 29:28` has `2`); `exegetical_note` matches WLC exact glyph sequence | PASS |
| Other WLC `<note>` markers | `29:11` (`n="c"`), `30:11` (`n="1"`), `31:20` (`n="1"`), `32:2` (`n="1"`) | `4/4` accurately documented in `exegetical_note` | PASS |
| `x-paseq` Citations | All `28` WLC `x-paseq` markers across `26` vv | **`28/28` (`26/26` vv) matched** after adding missing `26:1` (`1×`) and `27:1` (`2×`) notes below | PASS (after edit) |
| Swete LXX (`Psa 25–31`) | Direct CSV check (`Swete ch = MT ch - 1`) | All Greek quotes verified against CSV (`0` bare `OXIA`; lexical acute citations `κατακλυσμόν`/`ὀργή` acceptable; see §2 notes on `28:1` CSV typo `ἑμοί` & `31:2` bare `⸆`) | PASS |
| `SR.tsv` NT Quotes | `Luke 23:46` (`31:6`), `Rom 4:7` (`32:1`), `Rom 4:8` (`32:2`), `Acts 7:2` (`29:3`), `Acts 9:1` (`27:12`) | `5/5` verified word-for-word (`2` comma alignments polished at `32:1, 32:2` below) | PASS (after edit) |
| `BDB` Homonyms (`mod=`) | All `19` `BDB <heb> [I/II/III/IV]` citations | **`19/19` exact** (`חֶסֶד I`, `רָעַע I`, `עָנָה I`, `חָרֵשׁ II`, `מָשַׁל I`, `חוּל I`, `לוּן I`, `דָּמַם I`, `מְצוּדָה II`, `צָרַר I` [`31:10`], `צָרַר II` [`31:12`]) | PASS |
| Corpus Counts & Hapaxes | All `40` WLC XML files (no K/Q double count) | **All `31` claims verified exact** (`H3307, H7407, H1629, H7959, H2725, H7438, H1102` = `1× OT`; `H4721, H8303, H3955, H6405` = `2× OT`; `H6244` = `3× OT`; `H5520, H6277` = `4× OT`; `H5356` = `5×` total / `4×` moral; `H1802` = `5× OT`, sole Piel; `H8324` = `5×` all Ps; `H1927` = `5×`; `H7858` = `6×` sole Ps; `H5278` = `7×`; `H1239` = `7×` sole Ps; `H355, H2598, H4032, H2401` = `8×`; `H3999` = `13×`; `H3884, H5716` = `14×`; `H2098` = `15×`; `H1687` = `16×`; `H7281` = `22×`; `H4692` = `26×`) | PASS |
| `31:20` False `Sp2fs` | Pausal `2ms` (`בָּךְ`) | Rendered masculine `you` across all 3 tiers; explained cleanly in `exegetical_note` | PASS |
| DSS Bounds | No unverified Qumran ink claims | Zero unverified DSS citations | PASS |
| Formatting Gates | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` `ODV` `shall`/contractions, `0` doubled words, `0` `leprosy` | `0` violations across all `95` verses | PASS |

---

## 2. Spot-Check Highlights & Source Observations

- **`27:13` Combining-Mark Order (Non-NFC Preservation):** `Ps.xml` encodes `לׅׄוּלֵׅׄ֗אׅׄ` with `U+05C4` (upper dot) before `U+05C5` (lower dot). Unicode NFC reorders these to `U+05C5` before `U+05C4` (CCC `220` vs `230`). The note intentionally preserves the exact `Ps.xml` WLC byte sequence (`0x5c4 0x5c5`).
- **`28:1` (`Swete 27:1`) CSV Typo:** The upstream digitized `sources/LXX-Swete-1930/01-Swete_word_with_punctuations.csv` prints rough-breathing `ἑμοί·` (`U+1F11`) before smooth-breathing `ἐμοὶ` (`U+1F10`). `ch_28.json` faithfully reproduces the CSV verbatim; left unchanged to maintain strict CSV fidelity.
- **`31:2` (`Swete 30:2`) Editorial Dagger:** Upstream Swete CSV contains a bare editorial `⸆` between `αἰῶνα·` and `ἐν`. Omitted cleanly in prose quotation (consistent with `PSA 21:14` handling in `B4`).
- **`31:6` (`Luke 23:46`):** `SR.tsv` reads `εἰς χεῖράς σου παρατίθεμαι τὸ Πνεῦμά μου` (omitting `˚` marker) vs. `Swete 30:6` future `παραθήσομαι`; `ch_31.json` accurately cites both.
- **Word-by-Word Poetic Audit (`95` vv):** All `95` verses inspected side-by-side against WLC Hebrew across `OAV`/`OLV`/`ODV`. All `5` Category B inline-heading verses (`26:1, 27:1, 28:1, 29:1, 32:1`) place the superscription on Line 1 with exact poetic line parity below; `30:1` and `31:1` remain clean prose (`is_poetry: false`, `0` `\n`). `30:10` correctly differentiates `שָׁחַת` (`H7845`, `the Pit`) from `30:4` & `31:18` `שְׁאוֹל` (`H7585`, `Sheol`). Zero commercial translation echoes detected.

---

## 3. Exact Surgical Edits Applied (`9` Replacements across `5` Files)

1. **`ch_26.json` — `PSA 26:1` (`exegetical_note`, 2 edits):**
   - `EV 26:1–12 1:1,` → `EV 26:1–12, 1:1,` (punctuation clarity)
   - `and 1 Masoretic Ketiv/Qere pair (v. 2).` → `and 1 Masoretic Ketiv/Qere pair (v. 2); Masoretic paseq after לְדָוִד.` (records missing `Ps.xml` `x-paseq`)

2. **`ch_27.json` — `PSA 27:1` (`exegetical_note`, 2 edits):**
   - `EV 27:1–14 1:1,` → `EV 27:1–14, 1:1,` (punctuation clarity)
   - `and the Psalter’s sole puncta extraordinaria (v. 13).` → `and the Psalter’s sole puncta extraordinaria (v. 13; Masoretic paseq after לְדָוִד and after first יְהוָה).` (records both missing `Ps.xml` `x-paseq` markers)

3. **`ch_28.json` — `PSA 28:1` (`exegetical_note`, 1 edit):**
   - `EV 28:1–9 1:1,` → `EV 28:1–9, 1:1,` (punctuation clarity)

4. **`ch_29.json` — `PSA 29:1` (`exegetical_note`, 1 edit):**
   - `EV 29:1–11 1:1,` → `EV 29:1–11, 1:1,` (punctuation clarity)

5. **`ch_32.json` — `PSA 32:1` (`exegetical_note`, 2 edits):**
   - `EV 32:1–11 1:1,` → `EV 32:1–11, 1:1,` (punctuation clarity)
   - `(Μακάριοι ὧν` → `(Μακάριοι, ὧν` (exact `SR.tsv` `Rom 4:7` comma alignment)

6. **`ch_32.json` — `PSA 32:2` (`exegetical_note`, 1 edit):**
   - `(Μακάριος ἀνὴρ οὗ` → `(Μακάριος ἀνὴρ, οὗ` (exact `SR.tsv` `Rom 4:8` comma alignment)

*(No edits required in `ch_30.json` or `ch_31.json`.)*

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(26, 33))`:**
  `{'book': 'PSA', 'chapters': 7, 'verses': 95, 'issues': ['PSA 26: missing auditor_model', 'PSA 27: missing auditor_model', 'PSA 28: missing auditor_model', 'PSA 29: missing auditor_model', 'PSA 30: missing auditor_model', 'PSA 31: missing auditor_model', 'PSA 32: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 65, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 65, 'olv_yahweh': 65, 'odv_yahweh': 65, 'poetry': 93, 'sheol_ok': 2, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 26`: `auditor_model=''`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 27`: `auditor_model=''`, `vv=14`, `errs=[]`, `warns=[]`
  - `PSA 28`: `auditor_model=''`, `vv=9`, `errs=[]`, `warns=[]`
  - `PSA 29`: `auditor_model=''`, `vv=11`, `errs=[]`, `warns=[]`
  - `PSA 30`: `auditor_model=''`, `vv=13`, `errs=[]`, `warns=[]`
  - `PSA 31`: `auditor_model=''`, `vv=25`, `errs=[]`, `warns=[]`
  - `PSA 32`: `auditor_model=''`, `vv=11`, `errs=[]`, `warns=[]`
- **`x-paseq` parity:** `28 / 28` markers across `26 / 26` verses noted (`missing_notes=[]`).
- **Result:** `0` errors, `0` warnings (`7` expected `missing auditor_model` notices). Ready for Pass 2B / Pass 3.
