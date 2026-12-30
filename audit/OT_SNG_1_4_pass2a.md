# Pass 2A Fidelity Audit Report — Song of Songs (`SNG`), Chapters 1–4

- **Scope:** `SNG 1:1–4:16` (`4` chapters, `61` verses, `638` WLC/OSHB tokens; `1` prose title + `60` poetic verses)
- **Sources Verified Against:**
  - `CHARTER.md` (v2.0)
  - `data\ot\SNG\brief_SNG.md` & `data\ot\glossary_wisdom.json`
  - `sources\morphhb\wlc\Song.xml` (and all 39 WLC XMLs for OT counts & hapax)
  - `sources\HebrewLexicon\BrownDriverBriggs.xml` & `HebrewStrong.xml`
  - `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (book code `Sol`, `Sol.1:1–5:1`)
- **Files Audited:** `json/ot/SNG/ch_01.json` .. `ch_04.json`
- **Files Edited:** `ch_01.json` (`1` edit), `ch_02.json` (`1` edit), `ch_04.json` (`4` edits); `ch_03.json` clean (`0` edits)
- **`auditor_model` Policy:** Left `""` across all `4` chapters (reserved for Pass 3).

---

## 1. Itemized Surgical Edits Applied (`6` Total)

| # | File & Ref | Field | Issue Found (Source-Verified) | Surgical Fix Applied |
|---:|---|---|---|---|
| 1 | `ch_01.json` (`1:9`) | `exegetical_note` | Claimed `רַעְיָה H7474` occurs `"9 times in the Old Testament, exclusively in Song of Songs"`. Programmatic WLC/OSHB scan found **10** `H7474` tokens: `9×` in `SNG` (`1:9, 15; 2:2, 10, 13; 4:1, 7; 5:2; 6:4`) **plus `1×` Ketiv in `Judg 11:37`** (`ו/רעית/י`, Qere `וְרֵעוֹתָי` from `רֵעוּת` `H7464`). | Qualified as `"occurring 9 times in Song of Songs, the only uncontested occurrences in the Old Testament, alongside a single Ketiv instance in Judg 11:37 tagged H7474 where Qere reads וְרֵעוֹתָי from H7464"`. |
| 2 | `ch_02.json` (`2:12`) | `exegetical_note` | Paired verb lemma `זָמַר I/II` directly with noun Strong’s `H2158`/`H2159` (`זָמִיר I/II`). | Sharpened to `"as זָמִיר I (H2158, from verb זָמַר I)"` and `"as זָמִיר II (H2159, from verb זָמַר II)"`. |
| 3 | `ch_04.json` (`4:1`) | `exegetical_note` | Stated the *waṣf* moves `"across seven features, vv. 1–5"`, whereas `4:1–5` lists **7 physical features plus speech** (`מִדְבָּרֵיךְ`, `4:3`): eyes, hair, teeth, lips, speech, temple/cheek, neck, breasts. | Clarified to `"across seven physical features—plus her speech in v. 3—in vv. 1–5"`. |
| 4 | `ch_04.json` (`4:8`) | `exegetical_note` | **Reversed BDB Roman numerals** for `שׁוּר`: cited `שׁוּר II` as ‘descend, travel, journey’ and `שׁוּר I (H7789)` as ‘look down, gaze’. Verified in `BrownDriverBriggs.xml` (`v.ca.aa` `mod="I"`, `v.cb.aa` `mod="II"`) and `HebrewStrong.xml`: **`שׁוּר I (H7788)` = travel/journey**, **`שׁוּר II (H7789)` = behold/regard/gaze**. | Swapped to `"שׁוּר I (H7788, ‘travel, journey, descend,’ ...)"` and `"שׁוּר II (H7789, ‘look down, gaze’)"`. |
| 5 | `ch_04.json` (`4:9`) | `exegetical_note` | Stated Swete LXX renders masculine `ἑνὶ ἀπὸ ὀφθαλμῶν σου` without noting the immediately following feminine doublet `ἐν μιᾷ,` in `Sol.4:9`. | Updated to `"Swete LXX reads masculine ἑνὶ ἀπὸ ὀφθαλμῶν σου followed immediately by feminine ἐν μιᾷ"`. |
| 6 | `ch_04.json` (`4:14`) | `exegetical_note` | Claimed `4:14` enumerates `"nine exotic aromatics"`. Verified MT `4:14` lists **`7`** named aromatics (`נֵרְדְּ`, `כַרְכֹּם`, `קָנֶה`, `קִנָּמוֹן`, `עֲצֵי לְבוֹנָה`, `מֹר`, `אֲהָלוֹת`) **plus** the closing summary `כָּל־רָאשֵׁי בְשָׂמִים` (*all the finest spices*). | Fixed to `"enumerating seven named aromatics (plus the closing summary ‘all the finest spices’)"`. |

---

## 2. Core Fidelity & Verification Matrix

### A. Word-by-Word MT / OSHB Morph & Gender/Number Check (`61/61` vv, `638` tok)
- **All 61 verses** verified token-by-token against `Song.xml`: zero omitted/added substantive words, accurate voice/stem/aspect, negation polarity, singular vs. plural nouns, and prepositions (`1:5` `וְנָאוָה` rendered **`and lovely`**, never `but`, across all 3 tiers).
- **Speaker & Gender Locks:**
  - `1:4` pausal `בָּךְ` (false `Sp2fs` tag in OSHB): correctly rendered **`2ms`** (`in you [m.s.]` in `OAV`) and explicitly documented in `exegetical_note`.
  - `2:7` & `3:5` `שֶׁתֶּחְפָּץ`: correctly **`3fs`** agreeing with feminine `הָאַהֲבָה` (`until it [she] desires` in `OAV`; `until it desires` in `OLV`; `before it freely desires` in `ODV`).
  - `1:6; 2:5, 7, 15; 3:5` Late Hebrew `2mp` neutralization addressing feminine vocatives: preserved in `OAV` and documented.
  - `3:11` `צְאֶינָה וּרְאֶינָה`: the sole explicit **`2fp`** imperatives in `Song.xml`, explicitly marked `[f.p.]` in `OAV` and noted.
  - `4:1–15`: verified **`30`** total `2fs` tokens in ch. 4 (`23` `Sp2fs` suffixes across `4:1–15` + `4` `2fs` verbs in `4:8–9` + `3` `2fs` imperatives in `4:16`). Exact match to `ch_04.json` `4:1` note (`"23 unambiguous 2fs suffixes"` in `vv. 1–15`).
  - `4:16`: `2fs` wind imperatives (`עוּרִי`, `וּבוֹאִי`, `הָפִיחִי`), `1cs` `גַנִּי`, and `3ms` `בְשָׂמָיו` / `לְגַנּוֹ` / `מְגָדָיו` accurately rendered.
- **OSHB Gloss Traps Checked:** `2:7; 3:5` `בִּצְבָאוֹת` (*by the gazelles*, not *beauty*); `2:7, 9, 17; 3:5` `אוֹ` (*or*, not *desire*); `1:13` `יָלִין` (*lodges/spends the night*, not *murmurs*); `2:10` `עָנָה` (*spoke*, not *dwelt*); `1:2, 4; 4:10` plural `דֹּדִים` (*lovemaking/caresses*) vs. singular `דּוֹד` (*beloved*); `4:4` `לְתַלְפִּיּוֹת` (not *fatal thing*); `4:14` `רָאשֵׁי בְשָׂמִים` (*finest spices*, not *Rosh*).
- **Glossary Locks (`glossary_wisdom.json`):** `שִׁיר` (`song`), `דּוֹד` (`beloved` / `lovemaking`), `רַעְיָה` (`my darling`), `כַּלָּה` (`bride`), `אַהֲבָה` (`love`), `מָגֵן` (`shield` `4:4`), `צִיּוֹן` (`Zion` `3:11`). All consistent.
- **Refrain Parity (`3/3` Exact Across All 3 Tiers):**
  - `2:7 == 3:5`: **100% exact** (`OAV`, `OLV`, `ODV`).
  - `2:17a == 4:6a`: **100% exact** (`OAV`, `OLV`, `ODV`).
  - `2:10b == 2:13b`: **100% exact** (`OAV`, `OLV`, `ODV`, stripping opening `“` on `2:10b`).

### B. Divine Name Hard Lock
- `H3068 = 0`, `H3069 = 0`, `H3050 = 0`; `0` occurrences of `YHWH`/`Yahweh`/`LORD`/`Lord`/`Yah`/`God`/`god`/`gods` across all primary tiers (`OAV`, `OLV`, `ODV`) in `SNG 1–4`.

### C. Masoretic *Ketiv/Qere* Registry (`4/4` Verified)
1. **`1:17`**: Ketiv `רחיטנו` / Qere **`רַהִיטֵנוּ`** — Qere in primary tiers; both cited verbatim in `exegetical_note`.
2. **`2:11`**: Ketiv `הסתו` / Qere **`הַסְּתָיו`** — Qere in primary tiers; both cited verbatim in `exegetical_note`.
3. **`2:13`**: Ketiv `לכי` / Qere **`לָךְ`** (first occurrence in `קוּמִי לָךְ`) — Qere in primary tiers; both cited verbatim in `exegetical_note`.
4. **`4:9`**: Ketiv `באחד` / Qere **`בְּאַחַת`** — Qere in primary tiers; both cited verbatim in `exegetical_note`.

### D. Swete LXX CSV (`Sol.1:1–5:1`) Verification
- Every Greek quotation across all `61` `exegetical_note` entries checked verbatim against `01-Swete_word_with_punctuations.csv` (NFC normalized).
- **Zero bare OXIA codepoints** (`U+1F71/1F73/...`) in notes; all Greek quotes NFC-normalized with standard accents/breathings (note: `2:11` `ὁ χειμών` and `3:11` `αὐτόν` use standard acute citation forms vs. contextual grave before following word in Swete).
- **Key Vaticanus variants verified:**
  - `1:13–14` homoeoteleuton confirmed: `Sol.1:13` = `ἀπόδεσμος τῆς στακτῆς ἀδελφιδός μου ἐμοί,` and `Sol.1:14` = `ἐν ἀμπελῶσιν Ἐνγαδδεί.`.
  - `4:16b → Sol.5:1` split confirmed verbatim: `Sol.4:16` ends at `ῥευσάτωσαν ἀρώματά μου.`, and `Sol.5:1` opens with `καταβήτω ἀδελφιδός μου εἰς κῆπον αὐτοῦ καὶ φαγέτω καρπὸν ἀκροδρύων αὐτοῦ.`.
  - `4:13` omits `רִמּוֹנִים` (`pomegranates`); `4:14` reads `ξύλων τοῦ Λιβάνου`; `3:11` omits `בְּנוֹת צִיּוֹן`; `3:5` adds `ταῖς` (vs. anarthrous `2:7`).

### E. OT Frequencies, Hapax Legomena & BDB Homonyms
- All **18** OT hapax claims verified `total=1` in WLC/OSHB: `H7840` (`1:6`), `H1429` (`1:8`), `H5484` (`1:9`), `H2737` (`1:10`), `H5351` (`1:11`), `H7351` (`1:17`), `H1266` (`1:17`), `H3796` (`2:9`), `H2762` (`2:9`), `H5638` (`2:11`), `H5339` (`2:12`), `H6291` (`2:13`), `H81` (`3:6`), `H668` (`3:9`), `H7507` (`3:10`), `H7528` (`3:10`), `H2861` (`3:11`), `H4057a` (`4:3`), `H8530` (`4:4`), `H6677b` (`4:9`), `H3750` (`4:14`). (Note: `H1336` `בֶּתֶר` `2:17` also verified `1×`.)
- All multi-occurrence claims verified exact: `H834` (`0×` in `SNG` outside `1:1`), `H7805` (`3×`: `Job 20:9; 28:7; Song 1:6`), `H5373` (`3×`: `1:12; 4:13, 14`), `H2261` (`2×`: `Isa 35:1; Song 2:1`), `H2530` Piel (`1×`: `2:3`), `H7092` Piel (`1×`: `2:8`), `H5563` (`3×`: `2:13, 15; 7:13`), `H2288` (`3×`: `Jer 49:16; Obad 3; Song 2:14`), `H4095` (`2×`: `Ezek 38:20; Song 2:14`), `H7784` (`4×`: `Eccl 12:4, 5; Prov 7:8; Song 3:2`), `H8490` (`2×`: `Joel 3:3; Song 3:6`), `H1570` (`2×`: `4:1; 6:5`), `H7367` (`2×`: `4:2; 6:6`), `H6646` (`2×`: `4:5; 7:4`), `H6508` (`3×`: `Eccl 2:5; Neh 2:8; Song 4:13`).
- BDB Roman numerals verified against `BrownDriverBriggs.xml`: `לוּן` I/II (`1:13`), `כֹּפֶר` III (`1:14`), `יַעַר` I/II (`2:3`), `צוּץ` II (`2:9`), `זָמִיר` I/II (`2:12` — **sharpened**), `מִדְבָּר` I/II (`4:3`), `שׁוּר` I/II (`4:8` — **fixed**), `לָבַב` I/II (`4:9`), `צְבִי` I/II (`2:7`). `אַפִּרְיוֹן` (`3:9`, `BDB a.fh.ad`) matches.
- **Song.xml anomalies verified:** `2:14` `אֶתּ` + `x-maqqef` (`אֶתּ־מַרְאַיִךְ`), `3:8` `בַּלֵּילּוֹת` (anomalous dagesh in second lamed), all `x-paseq` positions (`1:13, 14; 2:7, 13; 3:5, 11; 4:8, 12, 14`).

### F. Qumran / DSS Bounds (`brief_SNG.md` §6)
- `6Q6` (`1:1–7`): cited only within `1:1–7`. Lacuna `1:8–2:8` respected.
- `4Q107` (`2:9–17; 3:1–2, 5, 9–11; 4:1–3, 8–11, 14–16`): every extant/omitted notice exact (`3:6–8` and `4:4–7` correctly flagged as omitted).
- `4Q106` (`3:4–5; 3:7–11; 4:1–7`): every extant/omitted notice exact (`4:1–7` jump to `6:11` noted).
- `4Q108` (`3:7–8`): cited strictly at `3:7–8` (and noted absent at `3:6`).

### G. Hygiene, Formatting & Word Ratios
- **Prose/Poetry:** `1:1` prose (`is_poetry: false`, `0` `\n`); `1:2–4:16` (`60` vv) `is_poetry: true` with exact 3-tier `\n` parity (`>= 2` lines, `0` monocola).
- **Word Ratios (all within `[0.85, 4.20]`):**
  - `OAV`: min `1.57` (`4:14`), max `4.00` (`1:9`)
  - `OLV`: min `1.36` (`4:14`), max `3.00` (`4:9`)
  - `ODV`: min `1.56` (`2:7`), max `3.60` (`2:1`)
- **Typography & Bans:** `0` ASCII quotes, balanced curly quotes (including cross-verse `2:10–14` quotation speech), `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language, `0` ASCII `->`.

---

## 3. Automated Post-Edit Verification Output

```text
audit_ot_chapter ch 1: ([], [])
audit_ot_chapter ch 2: ([], [])
audit_ot_chapter ch 3: ([], [])
audit_ot_chapter ch 4: ([], [])
--- verify_wisdom ---
{'book': 'SNG', 'chapters': 4, 'verses': 61, 'issues': ['SNG 1: missing auditor_model', 'SNG 2: missing auditor_model', 'SNG 3: missing auditor_model', 'SNG 4: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 60, 'sheol_ok': 0, 'kq_ok': 4, 'kq_total': 4, 'kq_pairs': 4, 'auditor_ok': 0}
```

**Verdict:** `SNG 1–4` **PASSES Pass 2A Fidelity Audit** (`0` warnings, `0` non-auditor issues; `auditor_model` retained `""` for Pass 3). Ready for Pass 2B / Pass 3.
