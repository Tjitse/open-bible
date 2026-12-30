# Pass 2A Fidelity Audit Report — Daniel (`DAN`) Chapters 1–3

> **Auditor Role:** Pass 2A Fidelity Auditor (word-by-word Hebrew/Aramaic + OSHB morph + BDB/LexicalIndex + Ketiv/Qere + Swete `Dan` [OG] / `Dat` [Theodotion] CSV + WLC OT-wide frequency/hapax + Qumran DSS bounds + hard locks & hygiene)
> **Scope:** `DAN 1–3` (`3` chapters, `103` MT verses, `1,778` WLC/OSHB tokens; Hebrew `1:1–2:4a` + Biblical Aramaic `2:4b–3:33`)
> **Governance:** `CHARTER.md` v2.0, `data/ot/DAN/brief_DAN.md`, `data/ot/glossary_major_prophets.json`
> **`auditor_model` Status:** Left strictly `""` across `ch_01.json`–`ch_03.json` (reserved for Pass 3 sign-off).

---

## 1. Executive Summary

Across all `103` verses and `1,778` tokens of `DAN 1–3`, the Pass 1 translation demonstrates exceptional Hebrew and Aramaic fidelity, accurate Ketiv/Qere handling (`29/29` verses, `37/37` pairs), clean separation of Swete Old Greek (`Dan`) vs. Theodotion (`Dat`) including the `3:24–90` Prayer of Azariah exclusion and `3:91–100` shift, and spotless Charter hygiene. This adversarial Pass 2A audit identified and surgically corrected **7 genuine, primary-source-verified defects** in `exegetical_note` fields — most notably a **factual Qumran DSS lacuna error at `DAN 2:4`** (`4QDanᵃ` does not preserve `2:4b`), a **BDB Roman-numeral homonym error at `DAN 1:1`** (`צוּר I` vs. `II`/`III`), and **4 Swete OG/Th citation precision issues** (`1:5`, `2:23`, `2:40`, `3:29`).

No main-text (`OAV`/`OLV`/`ODV`) errors required editing.

---

## 2. Primary-Source Verification Scorecard

| Audit Dimension | Result | Verified Details |
|---|---|---|
| **MT / OSHB Morph & Stem Fidelity** | **PASS (`103/103` vv)** | Hebrew (`1:1–2:4a`) and Aramaic (`2:4b–3:33`) clause structure, tense/aspect, suffixes, sg/pl, negations, and `67/67` + `4` checked Aramaic stem citations (*Peal, Peil, Pael, Haphel, Aphel, Shaphel, Hithpeel, Ithpeel, Hithpaal, Hophal*) verified against `sources/morphhb/wlc/Dan.xml`. |
| **Divine Name Parity** | **PASS** | `H3068=0`, `H3069=0`, `H3050=0` (`0` `YHWH`/`Yahweh`/`LORD`); `H136=1` (`1:2` `Lord` across all 3 tiers; verified sole `H136` outside `ch. 9`, `DAN` total `11`). `H430=5` (ch. 1), `H426=25` MT tokens (`12` ch. 2 + `13` ch. 3; `2` extra `<rdg>` tags in `Dan.xml` for `3:12, 18` K/Q). |
| **Glossary-Locked Aramaic Terms** | **PASS** | `אֱלָהּ`, `אֱלָהּ שְׁמַיָּא`, `עִלָּאָה`, `רָז`, `פְּשַׁר`, `מַלְכוּ`, `שָׁלְטָן`, `עָלַם`, `חֵיוָה`, `חֵזֶו`, `דָּת`, `טְעֵם`, `פִּתְגָם` verified across all `3` tiers (at `2:9` `ODV`, verbal cognate *“interpret it”* naturally renders `פִשְׁרֵהּ`). |
| **Ketiv/Qere (`29` vv / `37` pairs)** | **PASS (`37/37`)** | All `29` K/Q verses (`37` pairs) in `DAN 1–3` verified NFC-exact against `Dan.xml`; primary text follows *Qere* throughout; verbatim *Ketiv* and *Qere* appear in `exegetical_note`. |
| **Swete `Dan` (OG) vs. `Dat` (Th) CSV** | **PASS (4 notes refined)** | Verified against `01-Swete_word_with_punctuations.csv` & `00-Swete_versification.csv` (`Dan=170`, `Dat=170` verses in chs. 1–3). Zero true OXIA codepoints (`0x1F71..0x1FFB`; `47` valid Greek grave/VARIA accents inside quoted phrases). Zero stray `.` after `;`/`·`. `3:24–90` Prayer of Azariah excluded from main tiers; `MT 3:24–33 = Swete 3:91–100 = EV 3:24–30, 4:1–3` explicitly documented. |
| **`DAN 3:25` Crux & Greek Recensions** | **PASS** | Lowercase `a son of gods` (`OAV`) / `a son of the gods` (`OLV`/`ODV`); verbatim `Dan 3:92` OG `ὁμοίωμα ἀγγέλου θεοῦ` and `Dat 3:92` Th `ὁμοία υἱῷ θεοῦ`. |
| **WLC Frequency / Hapax / Counts** | **PASS** | All OT-wide and `DAN` counts verified against `sources/morphhb/wlc/*.xml` (`H136`, `H6579=3`, `H1524b=1`, `H4453=2`, `H6591=31` distinct MT words [`32` XML tags incl. `5:8` K/Q], `H5023=2`, `H8579=1`, `H1149=1`, `H7328=9`, `H2827=1`, `H5326=1`, `H3487=1`, `H6656=1`, `H2761=1`). |
| **BDB Homonyms & Strong’s Sub-tags** | **PASS (2 notes fixed)** | Checked against `BrownDriverBriggs.xml`, `HebrewStrong.xml`, and `LexicalIndex.xml`. Corrected `DAN 1:1` (`צוּר`) and sharpened `DAN 1:4` (`כֹּחַ`). Confirmed `1:8` (`גָּאַל II`), `1:9` (`חֶסֶד` I / `H2617a`), `1:10` (`גִּיל II` / `H1524b`), `2:22` (`סְתַר I` / `H5642a`), `2:40` (`רְעַע` Peal/Pael). |
| **Qumran DSS Bounds** | **PASS (1 critical fix)** | Verified `1QDanᵃ` (`1Q71`: `1:10–17; 2:2–6`), `1QDanᵇ` (`1Q72`: `3:22–30`), and `4QDanᵃ` (`4Q112`: `1:16–20; 2:9–11, 19–49; 3:1–2`). Fixed false `4QDanᵃ` claim at `DAN 2:4`. |
| **Poetic Lineation & Hygiene** | **PASS** | `98` prose vv (`0` `\n`) + `5` poetic vv (`2:20–23` `[4, 4, 3, 4]` lines; `3:33` `[4]` lines) with exact `\n` parity across `OAV`/`OLV`/`ODV`. Zero straight ASCII quotes, balanced chapter-level curly quotes (`ch 1: 2/2`, `ch 2: 13/13`, `ch 3: 9/9` per tier), zero `LORD`/`behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, zero stray `*`/`_`, zero ASCII `->`, zero meta-language. All word ratios within `[0.85, 4.20]` (actual extremes: `1.11` at `2:8 ODV` to `3.62` at `2:13 ODV`). |

---

## 3. Itemized Surgical Edits Applied

All `7` edits were applied directly to `json/ot/DAN/ch_01.json` – `ch_03.json` (`exegetical_note` only).

| # | Ref | Defect Category | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | **`DAN 1:1`** | BDB Roman-numeral homonym swap (`צוּר`) | `Note Qal wayyiqtol וַיָּצַר from צוּר II (‘besiege’, BDB H6696a), not homograph צוּר I (‘fashion’).` | `Note Qal wayyiqtol וַיָּצַר from צוּר I (‘confine, besiege’, BDB H6696a), not homographs צוּר II (‘be hostile’, H6696b) or צוּר III (‘fashion’, H6696c).` | `BrownDriverBriggs.xml` (`r.bk.aa` I, `r.bl.aa` II, `r.bm.aa` III) & `LexicalIndex.xml` (`kry`/`ksc`/`krx`) |
| 2 | **`DAN 1:4`** | Homonym Strong’s/BDB precision (`כֹּחַ`) | `Note כֹּחַ (H3581) denotes physical and intellectual vigor/capacity (not homograph ‘chameleon’)` | `Note כֹּחַ II (H3581b) denotes physical and intellectual vigor/capacity (not homograph כֹּחַ I, ‘chameleon’, H3581a)` | `Dan.xml` (`3581 b`) & `LexicalIndex.xml` (`k.bb.ae` `fqw` / `k.bd.ab` `fqx`) |
| 3 | **`DAN 1:5`** | Swete OG vs. Th Greek quotation precision | `both Swete Old Greek and Theodotion render it ἀπὸ τῆς τραπέζης (‘from the table’).` | `Swete Old Greek renders it ἀπὸ τῆς βασιλικῆς τραπέζης (‘from the royal table’) and Theodotion ἀπὸ τῆς τραπέζης τοῦ βασιλέως (‘from the table of the king’).` | Swete CSV `Dan.1:5` & `Dat.1:5` |
| 4 | **`DAN 2:4`** | **CRITICAL DSS lacuna error (`4QDanᵃ`)** | `Both Qumran scrolls 1QDanᵃ and 4QDanᵃ physically confirm this exact Hebrew-to-Aramaic transition at 2:4b.` | `Qumran scroll 1QDanᵃ (1Q71, extant for 1:10–17; 2:2–6) physically confirms this exact Hebrew-to-Aramaic transition at 2:4b (while 4QDanᵃ [4Q112] is lacunose at 2:4, resuming Aramaic at 2:9–11, 19–49).` | DJD XVI (Ulrich 2000): `4Q112` starts ch. 2 at `2:9` |
| 5 | **`DAN 2:23`** | Swete OG vs. Th plural-to-singular claim | `Swete Old Greek levels both plurals into first-person singular.` | `Swete Old Greek levels the first plural to singular (ἠξίωσα, ‘I requested’) and paraphrases the final clause as τοῦ δηλῶσαι τῷ βασιλεῖ πρὸς ταῦτα (‘to declare these things to the king’), while Theodotion retains plural ἠξιώσαμεν (‘we requested’) yet levels the second plural to singular ἐγνώρισάς μοι (‘made known to me’).` | Swete CSV `Dan.2:23` & `Dat.2:23` |
| 6 | **`DAN 2:40`** | Swete Th paraphrase precision | `whereas Theodotion closely mirrors the MT.` | `whereas Theodotion follows the MT’s sense closely (repeating λεπτύνει καὶ δαμάζει for the parallel destruction verbs).` | Swete CSV `Dat.2:40` |
| 7 | **`DAN 3:29`** | Swete OG/Th form precision | `OG/Th βλασφημία, ‘blasphemy’` | `OG βλασφημήσῃ, Th βλασφημίαν, ‘blasphemy’` | Swete CSV `Dan.3:96` & `Dat.3:96` |

---

## 4. Notable Verified False-Positive Checks (No Edit Needed)

- **`DAN 2:4` `H6591` (`פְּשַׁר`) `31` occurrences in Daniel:** `Dan.xml` shows `32` `<w>` tags containing `6591`, but `Dan.5.8` is a K/Q pair (`ו/פשר/א` Ketiv + `וּ/פִשְׁרֵ֖/הּ` Qere), so there are exactly **`31`** distinct MT occurrences in Daniel.
- **`DAN 2:1`, `2:37` doubled-word scan hits:** `Nebuchadnezzar, Nebuchadnezzar` (`2:1 OAV`/`OLV`) and `king, king of kings` (`2:37 OAV`) faithfully mirror MT repetition; `2:9 ODV` (`you. You`) and `2:34 ODV` (`it; it`) are separated by sentence punctuation.
- **Greek `VARIA` codepoints (`47` hits):** All `47` are legitimate grave-accented syllables in continuous quoted Greek phrases (e.g., `ἀπὸ`, `καὶ`, `τὸν`, `τιμὴν`, `θεὸς`), matching standard polytonic Greek orthography. Zero bare OXIA codepoints (`0x1F71..0x1FFB`) exist.
- **`DAN 2:40` `מְרָעַע` (`H7490`) “Peal/Pael”:** Confirmed in BDB `xt.am.aa` (`Pe. Pa.`).
- **`DAN 2:22` `שְׁרֵא` (`H8271`) “Peal passive/stative participle”:** Confirmed in `Dan.xml` (`AVqsmsa`).
- **`DAN 3:22–24, 30` `1QDanᵇ` (`1Q72`):** Extant for `3:22–30`, proceeding directly across `3:23–24` without the Prayer of Azariah.

---

## 5. Post-Edit Verification Output

### `export_bible.audit_ot_chapter("DAN", ch, src, tr)`
- `DAN 1`: `([], [])`
- `DAN 2`: `([], [])`
- `DAN 3`: `([], [])`

### `verify_major_prophets.py DAN` (filtered to `DAN 1–3`)
- `0` warnings
- `0` non-auditor errors
- Only the `3` expected notices:
  - `[ERR] DAN 1: missing auditor_model`
  - `[ERR] DAN 2: missing auditor_model`
  - `[ERR] DAN 3: missing auditor_model`

### Additional Hygiene Assertions
- `auditor_model == ""` on all 3 chapters: **PASS**
- Zero ASCII straight quotes (`'`/`"`), zero stray `*`/`_`, zero ASCII `->`, zero OXIA codepoints across all `103` verses and notes: **PASS**
