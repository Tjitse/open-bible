# Pass 2A Fidelity Audit Report — Ecclesiastes (`ECC`) Chapters 9–12

- **Corpus / Scope:** `ECC 9–12` (`4` chapters, `62` verses, `834` WLC/OSHB tokens — final Ecclesiastes batch)
- **Stage:** Pass 2A Fidelity Audit (MT/WLC + OSHB morph + BDB + *Ketiv/Qere* + Swete LXX CSV `Ecc` + OT frequency/hapax verification)
- **Governance:** `CHARTER.md` (v2.0), `data/ot/ECC/brief_ECC.md`, `data/ot/glossary_wisdom.json`
- **Base & Secondary Witnesses Checked:**
  - `sources/morphhb/wlc/Eccl.xml` + all `40` WLC XML files (for OT-wide Strong’s/hapax counts)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml`
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (book code `Ecc`, `222` verses)
- **Files Audited & Surgically Edited:** `translations/ot/ECC/ch_09.json` .. `ch_12.json` (**`auditor_model: ""` preserved** on all 4 files per Pass 2A contract)

---

## 1. Executive Summary

Across all `62` verses (`834` tokens), `ECC 9–12` exhibited exceptionally strong initial MT fidelity, poetic structure, *Ketiv/Qere* handling, `Sheol` locking, `Sp2fs` marking, and Swete LXX alignment. Five targeted, source-verified surgical edits were applied directly to `ch_09.json`, `ch_10.json`, and `ch_12.json`:

1. **`ECC 9:9` (`exegetical_note`):** Corrected factual `H1892` (`הֶבֶל`) ordinal error from `(27th and 28th of 38 in Ecclesiastes)` → **`(32nd and 33rd of 38 in Ecclesiastes)`** (verified against `Eccl.xml`: `31` occurrences in chs. `1–8`; `11:8` = `34th`, `11:10` = `35th`, `12:8` = `36th–38th`).
2. **`ECC 9:15` (`exegetical_note`):** Tightened two multi-word Swete LXX `Ecc.9:15` phrases to match `01-Swete_word_with_punctuations.csv` verbatim with grave accents: `καὶ διασώσῃ αὐτός` → **`καὶ διασώσῃ αὐτὸς`** and `σὺν τοῦ ἀνδρός` → **`σὺν τοῦ ἀνδρὸς`**.
3. **`ECC 10:9` (`exegetical_note`):** Expanded BDB homograph precision for `סָכַן` (`H5533`) from `NOT ‘be poor’` → **`NOT סָכַן I ‘be of use’ or סָכַן III ‘be poor’`** (BDB `o.bd.aa`, `o.be.aa`, `o.bf.aa`).
4. **`ECC 10:18` (`exegetical_note`):** Corrected over-broad `hapax` claim on `עֲצַלְתַּיִם` (`H6103`): programmatically verified across all WLC XMLs that `H6103` occurs `2×` in OT (`Eccl 10:18` dual `עֲצַלְתַּיִם` and `Prov 19:15` sg. `עַצְלָה`), so the verse contains **`two Old Testament lemma hapax legomena and one unique dual form`** (`H4746`, `H8220` + dual form of `H6103`), not three lemma hapax legomena.
5. **`ECC 12:1` (`literary`):** Removed unsupported `"also"` from `OLV` (`Remember also your Creator` → **`Remember your Creator`**), as MT has bare `וּזְכֹר` (`HC/Vqv2ms`) without `גַּם`.

---

## 2. Itemized Hard-Lock & Structural Verification Matrix

| Check | Requirement | Verified Result | Status |
|---|---|---|---|
| **Chapter / Verse / Token Totals** | `4` ch, `62` vv, `834` tokens | `ch 9`: `18` vv / `309` tok; `ch 10`: `20` vv / `196` tok; `ch 11`: `10` vv / `143` tok; `ch 12`: `14` vv / `186` tok (sum = **`62` vv / `834` tok**) | PASS |
| **ZERO-YHWH Hard Lock** | `H3068=0, H3069=0, H3050=0, H136=0`; `0` `YHWH`/`Yahweh`/`LORD`/`Yah` | Full book: `H3068=0, H3069=0, H3050=0, H136=0`. `ch 9–12`: `0` `YHWH`/`Yahweh`/`Yah`/`LORD` across all 3 tiers & notes | PASS |
| **`H430` (`אֱלֹהִים`)** | `7×` in `9–12` (`40×` full book, `32×` articular) | `7/7` in `9–12` are articular `הָאֱלֹהִים` (`9:1, 7; 11:5, 9; 12:7, 13, 14`), all rendered `God`; full book `40` (`32` articular) | PASS |
| **`H7585` (`שְׁאוֹל` / `Sheol`)** | `1×` (`9:10`) transliterated `Sheol` across all 3 tiers; `0` `hell`/`grave` | `sheol_ok=1`; `Sheol` in `OAV`/`OLV`/`ODV` at `9:10`; `0` `hell`/`grave` anywhere in `9–12` | PASS |
| **`H1892` (`הֶבֶל`) Leitwort** | `7×` in `9–12`; `38×` full book (`vapor` / `fleeting vapor`) | `ch 9`: `2×` (`9:9`, #32–33); `ch 10`: `0×`; `ch 11`: `2×` (`11:8` #34, `11:10` #35); `ch 12`: `3×` (`12:8` #36–38). All consistent (`vapor` / `vaporous` / `fleeting vapor`) | PASS (fixed `9:9` ordinal) |
| **`12:8` vs. `1:2` Inclusio** | Verbatim lexical match honoring MT difference | MT `1:2` (`8` tok, `5×` `הֶבֶל`, anarthrous `קֹהֶלֶת`) vs. MT `12:8` (`6` tok, `3×` `הֶבֶל`, articular `הַקּוֹהֶלֶת`). Shared wording matches verbatim in all 3 tiers: `“Vapor [mere-breath] of vapors,” says [the] Qoheleth [the-Assembler], “the whole [is] vapor!”` (`OAV`); `“Vapor of vapors,” says Qoheleth, “all is vapor!”` (`OLV`); `“Fleeting as breath, sheer vapor!” says the Teacher. “Everything is mere vapor!”` (`ODV`) | PASS |
| **`Sp2fs` Morphology (`10:16–17`)** | `6×` genuine `2fs` addressing `אֶרֶץ` | All `6` (`10:16`: `לָךְ`, `שֶׁמַּלְכֵּךְ`, `וְשָׂרַיִךְ`; `10:17`: `אַשְׁרֵיךְ`, `שֶׁמַּלְכֵּךְ`, `וְשָׂרַיִךְ`) marked `[f.s.]` in `OAV` and verified genuine | PASS |
| **Poetry vs. Prose** | `7` poetic (`12:1–7`, `[4,2,4,4,5,4,2]` lines) + `55` prose (`0` `\n`) | Exact line counts `[4,2,4,4,5,4,2]` and exact `\n` parity across `OAV`/`OLV`/`ODV` on `12:1–7`; `0` `\n` on all `55` prose vv | PASS |
| **Qumran / DSS Bounds** | `0` Qumran citations in `9–12` | `0` DSS witnesses cited; chapter overviews (`9:1, 10:1, 11:1, 12:1`) accurately note `zero extant Qumran manuscripts` | PASS |
| **Hygiene & Charter Locks** | Zero ASCII quotes, balanced curly quotes, zero `LORD`/`behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, zero doubled words, zero stray `*`/`_`, zero meta-language, zero ASCII `->`, zero `leprosy` | `0` violations across all `62` vv × `3` tiers + `exegetical_note` | PASS |
| **Word Ratios** | Within `[0.85, 4.20]` | `ch 9`: `[1.18, 3.20]`; `ch 10`: `[1.40, 3.33]`; `ch 11`: `[1.54, 2.88]`; `ch 12`: `[1.14, 2.93]` | PASS |
| **`auditor_model`** | Leave `""` (Pass 3 stamps) | `""` on `ch_09.json` .. `ch_12.json` | PASS |

---

## 3. *Ketiv/Qere* Verification (`5/5` in `ECC 9–12`)

| Ref | *Ketiv* (WLC) | *Qere* (Primary) | OSHB Morph (`Qere`) | Primary Tiers | `exegetical_note` |
|---|---|---|---|---|---|
| `9:4` | `יבחר` | `יְחֻבַּר` (`H2266`) | `HVPi3ms` (Pual impf. 3ms) | Follow *Qere* (`is-joined` / `is joined` / `remains among`) | Verbatim *Ketiv* & *Qere* + Swete `κοινωνεῖ` |
| `10:3` | `כ/ש/ה/סכל` | `כְּשֶׁסָּכָל` (`H5530`) | `HR/Tr/Ncmsa` | Follow *Qere* anarthrous (`[a] fool` / `a fool`) | Verbatim *Ketiv* & *Qere* + WLC yathir + Swete `ἄφρων` |
| `10:10` | `הכשיר` | `הַכְשֵׁר` (`H3787`) | `HVhc` (Hiphil inf. const.) | Follow *Qere* (`bringing-success` / `bringing success`) | Verbatim *Ketiv* & *Qere* + WLC yathir |
| `10:20` | `ה/כנפים` | `כְּנָפַיִם` (`H3671`) | `HNcfda` | Follow *Qere* anarthrous (`winged creature`) | Verbatim *Ketiv* & *Qere* + Swete `ὁ τὰς πτέρυγας` |
| `12:6` | `ירחק` | `יֵרָתֵק` (`H7576`) | `HVNi3ms` (Niphal impf. 3ms) | Follow *Qere* (`is-snapped` / `is snapped` / `snaps`) | Verbatim *Ketiv* & *Qere* + Swete `ἀνατραπῇ` |

---

## 4. Swete LXX CSV (`Ecc`) Verification

All Greek quotations in `exegetical_note` across `ECC 9–12` were verified programmatically against `01-Swete_word_with_punctuations.csv` (using `00-Swete_versification.csv`):

- **`9:1a → Ecc.8:17b` shift:** Verified verbatim (`ὅτι σύμπαν τοῦτο ἔδωκα εἰς καρδίαν μου, καὶ καρδίᾳ μου σύμπαν ἴδον τοῦτο·`).
- **`9:1b` & `9:2`:** Verified verbatim (`ὡς οἱ δίκαιοι καὶ οἱ σοφοὶ καὶ ἐργασίαι αὐτῶν ἐν χειρὶ τοῦ θεοῦ`, `ματαιότης ἐν τοῖς πᾶσιν`, `τῷ ἀγαθῷ καὶ τῷ κακῷ, καὶ τῷ καθαρῷ καὶ τῷ ἀκαθάρτῳ`).
- **`9:9` `ἀτμοῦ σου`:** Verified verbatim (`πᾶσαι ἡμέραι ἡμέραι ἀτμοῦ σου`, `ματαιότητός σου`).
- **`9:15`:** Edited `αὐτός` → `αὐτὸς` and `ἀνδρός` → `ἀνδρὸς` to match Swete CSV verbatim within connected multi-word quotes.
- **`11:9` moralizing insertion:** Verified verbatim (`καὶ περιπάτει ἐν ὁδοῖς ἄμωμος καὶ μὴ ἐν ὁράσει ὀφθαλμῶν σου`).
- **`12:6` `ἀνατραπῇ`:** Verified verbatim (`ἀνατραπῇ`, `τὸ σχοινίον`).
- **`12:8–14`:** All quotes verified verbatim against `Ecc.12:8–14` (incl. `12:9` `σὺν τὸν ἄνθρωπον` and `καὶ οὖς ἐξιχνιάσεται`; `12:12` `καὶ περισσὸν ἐξ αὐτῶν` cross-boundary phrasing; `12:13` `Τέλος λόγου τὸ πᾶν ἄκουε`).
- **Character hygiene:** **`0` bare OXIA** codepoints; **`0` stray `.` after `;`/`·`**.
- *(Note: Isolated single-word lexical citations such as `λογισμός` [`9:10`], `κραυγήν` [`9:17`], and `γλυκύ` [`11:7`] retain standard acute citation-form accentuation; connected clause excerpts match Swete grave accents verbatim.)*

---

## 5. BDB Homonym, Special Orthography & OT Frequency Audit

All BDB entries and OT-wide counts cited in `exegetical_note` were checked programmatically against `BrownDriverBriggs.xml` and all `40` WLC XML files:

- **Verified homonyms:** `10:9` `עָצַב I` (`H6087`, `p.ei.aa`, *hurt/pain*), `סָכַן II` (`H5533`, `o.be.aa`, *incur danger*; note sharpened to exclude both `סָכַן I` `o.bd.aa` and `סָכַן III` `o.bf.aa`), `10:19` `עָנָה I` (`H6030`, `p.dt.aa`, *answer*), `11:4` `קָצַר II` (`H7114`, `s.cx.aa`, *reap/harvest*), `12:1` `בָּרָא I` (`H1254`, `b.cw.aa`, *create*), `12:6` `חֶבֶל` (`H2256a`, `h.af.ab`, *cord*), `12:12` `זָהַר II` (`H2094b`, `g.ao.aa`, *be warned*).
- **Verified hapax legomena (`ot=1`):** `H952` (`9:1`), `H5652` (`9:1`), `H4793` (`9:11`), `H5529` (`10:6`), `H1475` (`10:8`), `H1948` (`10:13`), `H8358` (`10:17`), `H4746` (`10:18`), `H8220` (`10:18`), `H7839` (`11:10`), `H988` (`12:3`), `H2913` (`12:4`), `H2849` (`12:5`), `H35` (`12:5`), `H239` (`12:9`), `H627` (`12:11`), `H3854` (`12:12`), `H3024` (`12:12`).
- **Corrected non-lemma hapax:** `H6103` (`10:18` dual `עֲצַלְתַּיִם` — `ot=2` with `Prov 19:15` sg. `עַצְלָה`).
- **Verified rare counts & ordinals:** `H986` (`3×`: `2 Kgs 18:19; Isa 36:4; Eccl 9:4`), `H6294` (`2×`: `1 Kgs 5:18; Eccl 9:11`), `H4542` (`4×`: `Eccl 4:13; 9:15` ×2, `9:16`), `H8216` (`2×`: `Eccl 10:6; Ps 136:23`), `H337` (`2×`: `Eccl 4:10; 10:16`), `H3504` (`10×` total OT: `10:10` #9, `10:11` #10), `H5769` (`7×` ECC: `9:6` #6, `12:5` #7), `H6953` (`7×` OT: `12:8` #5, `12:9` #6, `12:10` #7), `H1892` (`38×` ECC: `9:9` **#32–33** [fixed], `11:8` #34, `11:10` #35, `12:8` #36–38), `H430` (`40×` ECC, `32×` articular; `12:14` #40 / #32nd art.).
- **Verified WLC orthographies:** `9:15` `הַהּוּא` (`dagesh/mappiq`), `11:6` `יוֹדֵע` (no furtive *patach*), `12:5` `וְיָנֵאץ` & `בָשּׁוּק` (*qamets*).

---

## 6. Automated Post-Edit Verification Output

### `export_bible.audit_ot_chapter("ECC", ch, src, tr)`
- `ch_09.json`: `([], [])`
- `ch_10.json`: `([], [])`
- `ch_11.json`: `([], [])`
- `ch_12.json`: `([], [])`

### `verify_wisdom.verify_range("ECC", range(9, 13))`
```json
{
  "book": "ECC",
  "chapters": 4,
  "verses": 62,
  "issues": [
    "ECC 9: missing auditor_model",
    "ECC 10: missing auditor_model",
    "ECC 11: missing auditor_model",
    "ECC 12: missing auditor_model"
  ],
  "warnings": [],
  "info": [],
  "h3068": 0,
  "h3069": 0,
  "h3050": 0,
  "oav_yhwh": 0,
  "olv_yahweh": 0,
  "odv_yahweh": 0,
  "poetry": 7,
  "sheol_ok": 1,
  "kq_ok": 5,
  "kq_total": 5,
  "kq_pairs": 5,
  "auditor_ok": 0
}
```

**Verdict:** `ECC 9–12` **PASSES Pass 2A Fidelity Audit** with `0` warnings and `0` non-auditor issues, ready for Pass 3 final audit and `auditor_model` stamping.
