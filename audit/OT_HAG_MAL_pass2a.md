# Pass 2A Fidelity Audit Report — Haggai (`HAG 1–2`) & Malachi (`MAL 1–3`)

**Audit Stage:** Pass 2A (Word-by-word MT/OSHB morphology, BDB/Strong’s, Ketiv/Qere, Swete LXX CSV, OT frequency/hapax, SR-GNT cross-reference, and Charter v2.0 hard-lock fidelity)  
**Scope:** `5` chapters · `93` verses (`HAG`: 2 ch, 38 vv, 600 tokens; `MAL`: 3 ch, 55 vv, 876 tokens)  
**Base Text:** Westminster Leningrad Codex / `openscriptures/morphhb` (`Hag.xml`, `Mal.xml`)  
**Secondary Witness:** Swete Septuagint CSV (`sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`)  
**Lexicon & NT Witness:** `sources/HebrewLexicon/HebrewStrong.xml`, `sources/SR/SR.tsv`  
**`auditor_model` status:** Intentionally left blank (`""`) across all 5 chapter JSONs for Pass 3 sign-off.

---

## 1. Executive Summary & Quantitative Parity

| Metric | `HAG` (WLC) | `HAG` (Trans) | `MAL` (WLC) | `MAL` (Trans) | Status |
|---|---:|---:|---:|---:|---|
| Chapters / Verses | 2 / 38 | 2 / 38 | 3 / 55 | 3 / 55 | **PASS** |
| `H3068` (`יהוה`) | 35 | `OAV=35`, `OLV=35`, `ODV=35` | 46 | `OAV=46`, `OLV=46`, `ODV=46` | **PASS** |
| `H3069` / `H3050` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | **PASS** |
| `LORD` (all-caps, main tiers) | — | 0 | — | 0 | **PASS** |
| `H136` (`אֲדֹנָי`) | 0 | 0 | 2 (`1:12, 14`) | `Lord` 2/2/2 | **PASS** |
| `יְהוָה צְבָאוֹת` | 14 | 14 / 14 / 14 | 24 | 24 / 24 / 24 | **PASS** |
| `נְאֻם־יְהוָה` | 12 | 12 / 12 / 12 | 1 (`1:2`) | 1 / 1 / 1 | **PASS** |
| `H430` (`אֱלֹהִים`) | 3 | 3 / 3 / 3 | 7 | 7 / 7 / 7 | **PASS** |
| `H7585` (*Sheol*) | 0 | 0 | 0 | 0 | **PASS** |
| *Ketiv/Qere* pairs | 1 (`1:8`) | 1 / 1 documented | 0 | 0 | **PASS** |
| `is_poetry: false` | — | 38 / 38 | — | 55 / 55 | **PASS** |
| Per-verse `H3068` parity | — | 38 / 38 match | — | 55 / 55 match | **PASS** |

- **Typography & register locks (all 93 vv × 3 tiers + notes):** `0` ASCII quotes (`'`/`"`), `0` stray markdown `*`/`_`, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` meta-language, **15/15 chapter-tier quote stacks balanced** (both double and single curly quotes).
- **Paragraph starts verified against source JSONs:**
  - `HAG 1`: `1, 3, 7, 12, 15` (all documented in notes)
  - `HAG 2`: `1, 6, 10, 20` (all documented in notes)
  - `MAL 1`: `1, 14` (all documented in notes)
  - `MAL 2`: `1, 10, 13, 17` (all documented in notes)
  - `MAL 3`: `1, 13, 19, 22` (all documented in notes)

---

## 2. Swete LXX CSV Verification (`01-Swete_word_with_punctuations.csv`)

### Versification Offsets (Confirmed Verbatim)
- **`HAG 1:15` = Swete `Hag.2:1` opening:** `τῇ τετράδι καὶ εἰκάδι τοῦ μηνὸς τοῦ ἕκτου τῷ δευτέρῳ ἔτει ἐπὶ Δαρίου τοῦ βασιλέως.` (JSON `lxx_text` blank in `data/ot/HAG/ch_01.json` for v15 as expected; note reproduces Swete Greek verbatim.)
- **`HAG 2:1` = Swete `Hag.2:1` continuation:** `Τῷ μηνὶ τῷ ἑβδόμῳ μιᾷ καὶ εἰκάδι τοῦ μηνὸς ἐλάλησεν Κύριος ἐν χειρὶ Ἁγγαίου τοῦ προφήτου λέγων` (verbatim match).
- **`MAL 3:18` / `3:19` [EV `4:1`] boundary:** Swete `Mal.3:18` ends at `τοῦ δουλεύοντος θεῷ`, and `Mal.4:1` opens with `καὶ τοῦ μὴ δουλεύοντος.` before `διότι ἰδοὺ ἡμέρα ἔρχεται καιομένη ὡς κλίβανος` (verbatim match).
- **`MAL 3:20` [EV `4:2`] = Swete `Mal.4:2`:** `καὶ ἀνατελεῖ ὑμῖν τοῖς φοβουμένοις τὸ ὄνομά μου ἥλιος δικαιοσύνης, καὶ ἴασις ἐν ταῖς πτέρυξιν αὐτοῦ` / `σκιρτήσετε` (verbatim match).
- **`MAL 3:21` [EV `4:3`] = Swete `Mal.4:3`:** `καὶ καταπατήσετε ἀνόμους, διότι ἔσονται σποδὸς ὑποκάτω τῶν ποδῶν ὑμῶν ἐν τῇ ἡμέρᾳ ᾗ ἐγὼ ποιῶ, λέγει Κύριος Παντοκράτωρ` (verbatim match).
- **`MAL 3:22` [EV `4:4`] = Swete `Mal.4:6`:** `Μνήσθητε νόμου Μωσῆ τοῦ δούλου μου, καθότι ἐνετειλάμην αὐτῷ ἐν Χωρὴβ πρὸς πάντα τὸν Ἰσραήλ, προστάγματα καὶ δικαιώματα` (verbatim match; canonical order reversal clearly documented!).
- **`MAL 3:23` [EV `4:5`] = Swete `Mal.4:4`:** `Καὶ ἰδοὺ ἐγὼ ἀποστέλλω ὑμῖν Ἠλίαν τὸν Θεσβίτην πρὶν ἐλθεῖν ἡμέραν Κυρίου τὴν μεγάλην καὶ ἐπιφανῆ` (verbatim match).
- **`MAL 3:24` [EV `4:6`] = Swete `Mal.4:5`:** `ὃς ἀποκαταστήσει καρδίαν πατρὸς πρὸς υἱὸν καὶ καρδίαν ἀνθρώπου πρὸς τὸν πλησίον αὐτοῦ, μὴ ἔλθω καὶ πατάξω τὴν γῆν ἄρδην` (verbatim match after normalizing 5 OXIA codepoints to TONOS; see Edit #8 below).

All other quoted Swete Greek words/phrases across `HAG 1:2, 4, 5, 6, 8, 9, 10, 11, 12, 13; 2:3, 5, 6, 7, 8, 9, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 23` and `MAL 1:1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14; 2:1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17; 3:1, 2, 3, 4, 6–7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17` verified verbatim against Swete CSV (`MAL 1:12` case and `MAL 3:10` `καταῥάκτας` fixed below). Single-word citation forms (`ἀφορία`, `ἀνεμοφθορία`, `ἐπιφανές`, `ἡ ἐντολή`, `Παντοκράτορος`, `πτερνίζω`) retained cleanly in standard lexical/citation accentuation.

*(Note: Swete CSV `Hag.1:14` contains an OCR typo `Ἰσύδα` for `Ἰούδα`; not quoted in the chapter note.)*

---

## 3. *Ketiv/Qere*, Cruces, OT Frequency/Hapax & SR-GNT Verification

### *Ketiv/Qere*
- **`HAG 1:8`:** WLC `Hag.xml` confirms *Ketiv* `ו/אכבד` (`HC/VNi1cs`, standard Niphal *yiqtol*) / *Qere* `וְ/אֶכָּבְדָ֖ה` (`HC/VNh1cs`, Niphal cohortative). Primary tiers follow ***Qere*** (`OAV`: *and let me be honored*; `OLV`: *and be glorified*; `ODV`: *and receive the honor due to me*), and `exegetical_note` accurately documents both *Ketiv* and *Qere* plus Swete `καὶ ἐνδοξασθήσομαι`.
- **`MAL 1–3`:** WLC `Mal.xml` confirms **`0`** *Ketiv/Qere* pairs.

### Programmatic OT Frequency / Hapax Checks (All 39 WLC XMLs)
| Ref | Token / Strong’s | Claim in Note | WLC/OSHB Verified Count | Verdict |
|---|---|---|---|---|
| `HAG 1:13` | `מַלְאֲכוּת` (`H4400`) | OT hapax | **1×** (`Hag 1:13`) | **VERIFIED** |
| `HAG 1:13` | `מַלְאַךְ יְהוָה` (human prophet) | Only individual prophet | Only `Hag 1:13` (`Mal 2:7` = priest) | **VERIFIED** |
| `HAG 2:16` | `פּוּרָה` (`H6333`) | Elsewhere only Isa 63:3 | **2×** (`Hag 2:16`, `Isa 63:3`) | **VERIFIED** |
| `HAG 2:19` | `מְגוּרָה` (`H4035`) | “a rare noun” | **2×** (`Hag 2:19` *granary*, `Isa 66:4` *fright/terror*) | **REFINED** (Edit #2) |
| `MAL 1:1` | `מַשָּׂא דְבַר־יְהוָה` | Shared only with Zech 9:1; 12:1 | **3×** (`Mal 1:1`, `Zech 9:1`, `Zech 12:1`) | **VERIFIED** |
| `MAL 1:2` | `נְאֻם־יְהוָה` | Only time in Malachi | **1×** (`Mal 1:2`) | **VERIFIED** |
| `MAL 1:3` | `תַּנּוֹת` (`H8568`) | “hapax plural” | **3 tokens** (`Lam 4:3` K/Q `תנין`/`תַּנִּים` + `Mal 1:3` fem. pl. `תַּנּוֹת`) | **REFINED** (Edit #3) |
| `MAL 1:4` | `רָשַׁשׁ` (`H7567`) | Elsewhere only Jer 5:17 | **2×** (`Jer 5:17`, `Mal 1:4`) | **VERIFIED** |
| `MAL 1:12` | `נִיב` (`H5108 b`) | Elsewhere only Isa 57:19 | **2 vv** (`Isa 57:19` K `נוב`/Q `נִיב`, `Mal 1:12`) | **VERIFIED** |
| `MAL 1:13` | `מַתְּלָאָה` (`H4972`) | OT hapax | **1×** (`Mal 1:13`) | **VERIFIED** |
| `MAL 2:10–16` | `בָּגַד` (`H898`) | 5× across 2:10–16 | **5×** (`2:10, 11, 14, 15, 16`) | **VERIFIED** |
| `MAL 2:14` | `חֲבֶרְתְּךָ` (`H2278`) | OT hapax | **1×** (`Mal 2:14`) | **VERIFIED** |
| `MAL 3:1` | `מַלְאַךְ הַבְּרִית` (`H4397+H1285`) | OT hapax title | **1×** (`Mal 3:1`) | **VERIFIED** |
| `MAL 3:8` | `קָבַע` (`H6906`) | Elsewhere only Prov 22:23 bis | **6×** (`Mal 3:8` 3×, `3:9` 1×, `Prov 22:23` 2×) | **VERIFIED** |
| `MAL 3:14` | `קְדֹרַנִּית` (`H6941`) | OT hapax adverb | **1×** (`Mal 3:14`) | **VERIFIED** |
| `MAL 3:20` | `פּוּשׁ` (`H6335 a`) | cf. Jer 50:11; Hab 1:8 | **3 vv** (`Hab 1:8`, `Jer 50:11` K/Q, `Mal 3:20`; + `Nah 3:18` `6335 b`) | **VERIFIED** |
| `MAL 3:21` | `עָסַס` (`H6072`) | OT hapax verb | **1×** (`Mal 3:21`) | **VERIFIED** |

### Key Cruces & Qumran Check
- **`HAG 2:5`:** Syntactic freestanding `אֶת` and Swete omission of opening clause accurately handled and noted.
- **`HAG 2:7`:** Collective plural `וּבָאוּ חֶמְדַּת כָּל־הַגּוֹיִם` faithfully rendered (*desired-things / treasures*), with Swete `τὰ ἐκλεκτὰ πάντων τῶν ἐθνῶν` and Vulgate *Desideratus* tradition transparently noted.
- **`HAG 2:9`:** `הָאַחֲרוֹן` modifying `כְּבוֹד` (*latter glory*, confirmed by Swete feminine agreement) + appended Swete gloss accurately documented.
- **`HAG 2:23`:** `כַּחוֹתָם` reversal of `Jer 22:24` accurately presented and documented.
- **`MAL 1:2–3`:** Covenant election/preference idiom (`אָהַב`/`שָׂנֵא`) rendered faithfully and cross-referenced with `Rom 9:13`.
- **`MAL 1:11`:** Nominal/Hophal-participle timeless present preserved accurately (`מֻקְטָר מֻגָּשׁ`), with both Diaspora/present and eschatological readings documented.
- **`MAL 2:15`:** Enigmatic Hebrew syntax faithfully translated (`OAV` preserves the 2ms `your youth` → 3ms `let him` shift) and transparently explained alongside Swete `Mal.2:15`.
- **`MAL 2:16`:** MT 3ms `שָׂנֵא שַׁלַּח` rendered accurately in all 3 tiers. Qumran **`4QXIIᵃ`** citation restricted strictly to what `brief_MAL.md` attests (`כי אם שנא שלח`), gloss refined in Edit #5 to match `brief_MAL.md` and Swete 2nd-person `ἐξαποστείλῃς`.
- **`MAL 3:1, 3:6, 3:8–10, 3:19–24`:** All verified accurate (see Edit #6 on `MAL 3:3` `OLV` *weqatal*, Edit #7 on `MAL 3:10` Swete `καταῥάκτας`, Edit #8 on `MAL 3:24` OXIA normalization).

### OT & SR-GNT Cross-Reference Verification
- All **15 checked OT cross-references** (`Exod 22:17`, `Hos 2:10`, `Joel 3:4`, `Ps 47:3; 48:3; 56:9; 68:9; 69:29; 84:12; 102:28`, `Isa 64:7`, `Lev 6:20`, `Neh 10:38–39`, `Jer 22:24`) match WLC MT versification and content.
- All **16 checked NT cross-references** in `sources/SR/SR.tsv` (`Rom 9:13`, `Heb 12:26`, `Matt 11:10, 14; 17:3, 10`, `Mark 1:2; 9:11`, `Luke 1:17, 78; 7:27`, `Acts 2:20`, `Jas 4:8`, `1 Pet 2:9`, `Rev 6:17; 20:12`) verified verbatim.

---

## 4. Itemized Surgical Edits Applied (`8` Edits across `4` Files)

| # | File | Ref | Field | Before | After | Reason |
|---|---|---|---|---|---|---|
| 1 | `HAG/ch_02.json` | `2:16` | `exegetical_note` | `H4480 + Qal infinitive construct of הָיָה H1961` | `prefix מִ־ + Qal infinitive construct of הָיָה H1961` | OSHB tags `מִהְיוֹתָם` as `m/1961` (`HR/Vqc/Sp3mp`), not standalone `H4480` |
| 2 | `HAG/ch_02.json` | `2:19` | `exegetical_note` | `H4035, a rare noun;` | `H4035—occurring only here in the sense ‘granary,’ distinct from the homograph ‘fright / terror’ in Isa 66:4;` | Clarify `H4035` homograph split (`HebrewStrong.xml` conflates both senses; `מְגוּרָה` *granary* is unique to Hag 2:19) |
| 3 | `MAL/ch_01.json` | `1:3` | `exegetical_note` | `The hapax plural תַּנּוֹת (H8568, feminine plural of תַּן ‘jackal’)` | `The hapax feminine plural form תַּנּוֹת (H8568, feminine plural of תַּן ‘jackal’; compare the masculine plural Qere תַּנִּים in Lam 4:3)` | Prevent confusing Strong’s `H8568` (also in `Lam 4:3` K/Q) with the hapax fem. pl. form `תַּנּוֹת` |
| 4 | `MAL/ch_01.json` | `1:12` | `exegetical_note` | `rendered Κύριος in Swete Septuagint` | `rendered genitive Κυρίου in Swete Septuagint` | Exact match to Swete `Mal.1:12` (`Τράπεζα Κυρίου`) |
| 5 | `MAL/ch_02.json` | `2:16` | `exegetical_note` | `‘for if one hates, send away’` | `‘for if you hate, send away’` | Align `4QXIIᵃ` gloss with `brief_MAL.md` and Swete’s 2nd-person `ἐξαποστείλῃς` |
| 6 | `MAL/ch_03.json` | `3:3` | `literary` | `until they present offerings to Yahweh in righteousness.` | `and they will present offerings to Yahweh in righteousness.` | Match MT *weqatal* `וְהָיוּ` (result/purpose, not temporal terminus *until*) |
| 7 | `MAL/ch_03.json` | `3:10` | `exegetical_note` | `Swete Septuagint τοὺς καταράκτας τοῦ οὐρανοῦ` | `Swete Septuagint τοὺς καταῥάκτας τοῦ οὐρανοῦ` | Exact verbatim orthography of Swete CSV (`ῥ` U+1FE5) |
| 8 | `MAL/ch_03.json` | `3:24` | `exegetical_note` | `καρδίαν ... καρδίαν ... ἀνθρώπου ... πλησίον ... πατάξω` (5 OXIA codepoints) | `καρδίαν ... καρδίαν ... ἀνθρώπου ... πλησίον ... πατάξω` (standard TONOS) | Normalize Greek Unicode encoding to consistent NFC tonos (`0` OXIA remaining) |

*`HAG/ch_01.json`: `0` edits required (clean pass).*

---

## 5. Automated Post-Edit Verification Results

- **`export_bible.audit_ot_chapter`:**
  - `HAG 1`: `([], [])`
  - `HAG 2`: `([], [])`
  - `MAL 1`: `([], [])`
  - `MAL 2`: `([], [])`
  - `MAL 3`: `([], [])`
- **`verify_minor_prophets.verify_book("HAG")`:**
  - `chapters: 2, verses: 38, warnings: [], h3068: 35 (35/35/35), kq_ok: 1/1, poetry: 0`
  - `issues: ['HAG 1: missing auditor_model', 'HAG 2: missing auditor_model']` *(expected — Pass 3 stamps `auditor_model`)*
- **`verify_minor_prophets.verify_book("MAL")`:**
  - `chapters: 3, verses: 55, warnings: [], h3068: 46 (46/46/46), kq_ok: 0/0, poetry: 0`
  - `issues: ['MAL 1: missing auditor_model', 'MAL 2: missing auditor_model', 'MAL 3: missing auditor_model']` *(expected — Pass 3 stamps `auditor_model`)*
- **Post-edit check on `MAL/ch_03.json`:** `0` Greek OXIA characters remaining; `auditor_model == ""`.

**Status:** **READY FOR PASS 2B / PASS 3.**
