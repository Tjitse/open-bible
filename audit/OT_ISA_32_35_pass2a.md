# Pass 2A Fidelity Audit — Isaiah (`ISA`) 32–35

**Scope:** `ISA 32:1–35:10` (`4` chapters, `71` verses, `824` WLC/OSHB tokens)
**Role:** Pass 2A Fidelity Auditor (`auditor_model` left `""` for Pass 3)
**Sources:** MT/WLC (`sources/morphhb/wlc/Isa.xml` and `data/ot/ISA/ch_32..35.json`), OSHB morphology, BDB (1906, `sources/HebrewLexicon/BrownDriverBriggs.xml` + `LexicalIndex.xml`), Swete LXX CSV (1909–1930, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`), SR-GNT (`sources/SR/SR.tsv`), `data/ot/glossary_major_prophets.json`, `data/ot/ISA/brief_ISA.md`, and Charter v2.0.
**Edits Applied:** `9` surgical, source-verified edits (`ch_32.json`: `2`; `ch_33.json`: `3`; `ch_34.json`: `4`; `ch_35.json`: `0`).

---

## 1. Quantitative Hard Locks & Structural Parity

| Check | Target / Ground Truth | Verified | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `4` ch / `71` vv / `824` tok (`32`: `20`/`203`, `33`: `24`/`275`, `34`: `17`/`220`, `35`: `10`/`126`) | Exact match (`Isa.xml` = `824` `w`-tags) | PASS |
| Poetic Formatting & `\n` Parity | `71/71` `is_poetry: true`, `>= 2` lines, exact `\n` parity across `OAV`/`OLV`/`ODV` | `71/71` exact | PASS |
| Poetic Word-Ratio Bounds | `0.85 <= word_ratio <= 4.20` across all `213` verse-tier pairs | Min `1.17` (`35:3` `OAV`), Max `3.75` (`34:3` `ODV`) | PASS |
| `H3068` (`יְהוָה`) | `16×` (`32`: `1` [`32:6`], `33`: `8` [`33:2, 5, 6, 10, 21, 22×3`], `34`: `5` [`34:2, 6×2, 8, 16`], `35`: `2` [`35:2, 10`]) | `16/16/16` (`YHWH` / `Yahweh` / `Yahweh`), `0` all-caps `LORD` | PASS |
| `H3069` / `H3050` / `H7585` | `0` / `0` / `0` (verified in `Isa.xml`) | `0` / `0` / `0` | PASS |
| Masoretic *Ketiv/Qere* | `2` vv / `2` pairs (`32:7` `ענוים`/`עֲנִיִּים`, `32:15` `וכרמל`/`וְהַכַּרְמֶל`) | `2/2` primary text follows *Qere*; verbatim *Ketiv*/*Qere* in `exegetical_note` | PASS |
| `auditor_model` | `""` (reserved for Pass 3) | `""` on `ch_32..35` | PASS |

---

## 2. Word-by-Word Cruces & Theological Fidelity Check

- **`ISA 32:15–17` (`מִשְׁפָּט` / `צְדָקָה` / `שָׁלוֹם`):** Consistent across all three tiers (`justice` / `righteousness` / `peace`). `32:15` `יֵעָרֶה` (`H6168`, Niphal `3ms`) verified as unique Niphal in the Hebrew Bible (`1` of `15` occurrences of `H6168`).
- **`ISA 33:1` (`בָךְ` / `כַּנְּלֹתְךָ`):** `בָךְ` verified as `HR/Sp2fs` in `Isa.xml` (note sharpened); `כַּנְּלֹתְךָ` (`H5239`) verified `1×` OT.
- **`ISA 33:2` (`זְרֹעָם`):** Preserved faithfully as *their arm* (`OAV`) / *their strength* (`OLV`) / *their strong arm* (`ODV`); note correctly records the enallage and Swete LXX misreading as `זַרְעָם` (`τὸ σπέρμα`).
- **`ISA 33:14` (Consuming Fire / Everlasting Burnings):** *consuming fire* and *everlasting burnings* (`ODV`: *flames that burn forever*) faithfully preserve `אֵשׁ אוֹכֵלָה` and `מוֹקְדֵי עוֹלָם`; `Heb 12:29` `πῦρ καταναλίσκον` verified exact in `SR.tsv`.
- **`ISA 34:6` (`הֻדַּשְׁנָה`):** BDB `d.co.aa` confirms *Hothpaal* (`“Hothp. of Yahweh’s sword:—it hath fattened itself”`), matching `data/ot/ISA/ch_34.json`; `כַּר` BDB Roman numeral corrected from `כַּר I` → `כַּר II` (`k.df.ab`, `lemma="3733 c"`).
- **`ISA 34:11` (`תֹהוּ`/`בֹהוּ`):** Glossary lock verified (`formlessness` / `emptiness` [OAV], `formlessness` / `void` [OLV], `formless chaos` / `empty ruin` [ODV]); `בֹּהוּ` (`H922`) confirmed `3×` OT (`Gen 1:2`, `Isa 34:11`, `Jer 4:23`).
- **`ISA 34:14` (`לִילִית` / `ὀνοκένταυροι`):** `לִילִית` (`H3917`) confirmed `1×` OT; Swete LXX `ὀνοκένταυροι` and clause trailing punctuation fixed to verbatim ano teleia `·`.
- **`ISA 34:16` (`פִי הוּא צִוָּה` / `וְרוּחוֹ הוּא קִבְּצָן`):** `OAV` preserves `1cs` `my mouth` and `3ms` `his Spirit`; `OLV`/`ODV` harmonize smoothly to `his own mouth` with transparent explanation in `exegetical_note` (`עָדַר III H5737` vs. `עָדַר II` verified exact in BDB `p.az.aa`/`p.ay.aa`).
- **`ISA 34:17` (`וְהוּא` + `וְיָדוֹ`):** `ODV` tightened to preserve both subjects (`He himself ... and his hand`).
- **`ISA 35:1–10` (*Way/Highway of Holiness*):** `35:3` (`Heb 12:12`), `35:5` (`Matt 11:5`), and `35:6` (`Mark 7:32` `μογιλάλον`) verified verbatim against `SR.tsv`; `35:7` `חָצִיר II` (`H2682`) reversing `34:13` `חָצִיר I` (`H2681`) verified exact in BDB; `35:8` `מַסְלוּל` (`H4547`) confirmed `1×` OT; `35:10` `עַל־רֹאשָׁם` (`sg.` preserved in `OAV`).

---

## 3. Programmatic Swete LXX, SR-GNT, OT Frequency, BDB & Qumran Verification

- **Swete LXX CSV (`01-Swete_word_with_punctuations.csv`):** Post-edit check confirms **`48/48`** multi-word and contextual Greek quotes verbatim in Swete CSV (`0` bare OXIA codepoints `U+1F71..U+1F7D` or `U+0341` in any note). One isolated single-word lexical citation (`32:7` `ταπεινούς`) retains standard acute citation accent (Swete mid-clause: `ταπεινοὺς`).
- **SR-GNT (`sources/SR/SR.tsv`):** **`7/7`** NT Greek quotes verified verbatim (`33:14` `Heb 12:29`, `33:18` `1 Cor 1:20`, `34:4` `Rev 6:14`, `34:10` `Rev 19:3`, `35:3` `Heb 12:12`, `35:5` `Matt 11:5`, `35:6` `Mark 7:32`).
- **Whole-OT Strong’s Frequencies (`sources/morphhb/wlc/*.xml`):**
  - Confirmed **`1×` OT (*hapax*)**: `H5926` (`32:4`), `H975` (`32:14`), `H1258` (`32:19`), `H8218` (`32:19`), `H5239` (`33:1`), `H7427` (`33:3`), `H4944` (`33:4`), `H1357` (`33:4`), `H691` (`33:7`), `H3267` (`33:19`), `H6813` (`33:20`), `H2681` (`34:13`), `H3917` (`34:14`), `H7091` (`34:15`), `H4547` (`35:8`).
  - Confirmed **`2×` OT**: `H6724` (`32:2`: `Isa 25:5; 32:2`), `H3596` (`32:5, 7`), `H7060` (`33:9`: `Isa 19:6; 33:9`), `H3683` (`33:12`: `Isa 33:12; Ps 80:17`), `H1716` (`34:15`: `Isa 34:15; Jer 17:11`), `H1772` (`34:15`: `Deut 14:13; Isa 34:15`), `H2261` (`35:1`: `Isa 35:1; Song 2:1`), `H8273` (`35:7`: `Isa 35:7; 49:10`).
  - Confirmed **`3×` OT**: `H922` (`34:11`: `Gen 1:2; Isa 34:11; Jer 4:23`).
  - **Corrected (`1×` claim → `2×` actual):** `33:21` **`H7885`** (`שַׁיִט`) occurs **`2×`** in WLC (`Isa 28:15` *Ketiv* `שיט` [*Qere* `שׁוֹט`], `Isa 33:21` `שַׁיִט`).
- **BDB Roman-Numeral Homonyms (`22` cited):** `20/22` exact; **`2` corrected** (`32:5` `שׁוֹעַ II` → noun under `שָׁוַע`; `34:6` `כַּר I` → `כַּר II`).
- **MT/EV Versification Brackets in Notes:** Verified in WLC XML (`32:15` `Joel 3:1 [EV 2:28]`, `33:12` `Ps 80:17 [EV 80:16]`, `34:9` `Deut 29:22 [EV 29:23]`).
- **`1QIsaᵃ` / Qumran Citations:** **`0`** present in `ISA 32–35` (`0` fabricated scroll citations).

---

## 4. Hygiene & Typography Audit

- **ASCII quotes (`"` / `'`):** `0`
- **Curly quote balance (stream-level per chapter × tier, `12/12` streams):** `final_depth=0, max_depth<=1, err=None` (multi-verse divine speech `33:10–12` opens in `33:10` and closes in `33:12`).
- **`OLV`/`ODV` register locks:** `0` `behold`, `0` `shall`, `0` contractions, `0` single `[...]` brackets.
- **Cleanliness:** `0` doubled words, `0` stray `*`/`_`, `0` ASCII `->`, `0` meta-language, `0` commercial-version references.
- **Note Strong’s alignment:** Only `32:7` cites `H6035` (`עָנָו`), intentionally documenting the Masoretic *Ketiv* `ענוים` (matching `Isa.xml` `lemma="6035"`).

---

## 5. Itemized Surgical Edits Applied

| Ref | Field | Issue | Fix Applied |
|---|---|---|---|
| **`ISA 32:2`** | `exegetical_note` | Swete LXX contextual accent (`ἐν Σειών`) | Changed `ἐν Σειών` → `ἐν Σειὼν` (verbatim Swete CSV) |
| **`ISA 32:5`** | `exegetical_note` | BDB places `שׁוֹעַ` *‘cry’* (`v.bv.ac`) under root `שָׁוַע` with no Roman numeral `II` | Changed `distinct from homograph שׁוֹעַ II ‘cry for help’` → `distinct from noun שׁוֹעַ ‘cry for help’ under שָׁוַע at 22:5` |
| **`ISA 33:1`** | `exegetical_note` | Clarify MT `בָךְ` suffix tagging (`HR/Sp2fs` in `Isa.xml`) | Changed `second-person pausal בָךְ (‘with you’)` → `second-person pausal בָךְ (‘with you’, pointed feminine singular in MT)` |
| **`ISA 33:5`** | `exegetical_note` | Swete LXX contextual accent (`ἅγιος ὁ θεός`) | Changed `ἅγιος ὁ θεός` → `ἅγιος ὁ θεὸς` (verbatim Swete CSV) |
| **`ISA 33:21`** | `exegetical_note` | **Factual error:** labeled `H7885` a *hapax*; occurs **`2×`** in WLC (`Isa 28:15` *Ketiv* `שיט`, `Isa 33:21` `שַׁיִט`) | Changed `(אֳנִי־שַׁיִט, H590 + hapax H7885)` → `(אֳנִי־שַׁיִט, H590 + H7885, ‘rowing / oars’, recurring only in Ketiv שיט at 28:15 [Qere שׁוֹט])` |
| **`ISA 34:6`** | `exegetical_note` | **BDB homonym error:** labeled `כַּר` (*he-lamb*) `כַּר I`; BDB `k.df.ab` marks it **`כַּר II`** (`lemma="3733 c"`) | Changed `כַּר I H3733` → `כַּר II H3733` |
| **`ISA 34:7`** | `exegetical_note` | Swete LXX contextual accent (`οἱ ἁδροί`) | Changed `οἱ ἁδροί` → `οἱ ἁδροὶ` (verbatim Swete CSV) |
| **`ISA 34:14`** | `exegetical_note` | **Swete trailing punctuation error:** `.` instead of ano teleia `·` | Changed `εὑρόντες αὑτοῖς ἀνάπαυσιν.` → `εὑρόντες αὑτοῖς ἀνάπαυσιν·` (verbatim Swete CSV) |
| **`ISA 34:17`** | `dynamic` | Slightly collapsed MT dual subject (`וְהוּא` + `וְיָדוֹ`) into `His own hand` | Changed `His own hand has cast the lot for these wild creatures,\nand measured out their allotted territory with the line;` → `He himself has cast the lot for these wild creatures,\nand his hand has measured out their allotted territory with the line;` |

---

## 6. Post-Edit Pipeline Gate Results

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ch_32`: **`([], [])`** (`auditor_model: ""`)
  - `ch_33`: **`([], [])`** (`auditor_model: ""`)
  - `ch_34`: **`([], [])`** (`auditor_model: ""`)
  - `ch_35`: **`([], [])`** (`auditor_model: ""`)
- **`pipeline/verify_major_prophets.py ISA` (filtered to `ISA 32–35`):** **`0`** warnings and **`0`** non-auditor issues (only the `4` expected `[ERR] ISA 32..35: missing auditor_model` notices reserved for Pass 3).
- **Verdict:** **PASS (Pass 2A Complete — Ready for Pass 3 Final Audit).**
