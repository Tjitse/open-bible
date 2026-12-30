# Pass 2A Fidelity Audit Report — Zechariah 9–14 (`B11`)

**Scope:** `ZEC 9–14` (`6` chapters · `90` verses · `36` poetry, `54` prose)  
**Charter:** `CHARTER.md` v2.0  
**Sources Verified Against:**
- WLC / OSHB XML: `sources/morphhb/wlc/Zech.xml` (+ full OT corpus `sources/morphhb/wlc/*.xml` for frequency/hapax verification)
- Lexicon: `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml`
- Secondary Witness (LXX): `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`
- NT Reference Check: `sources/SR/SR.tsv`
- Brief & Glossary: `data/ot/ZEC/brief_ZEC.md`, `data/ot/glossary_minor_prophets.json`

**`auditor_model` status:** Intentionally left `""` across `ch_09.json`–`ch_14.json` (reserved for Pass 3).

---

## 1. Quantitative Ground Truth & Hard-Lock Verification

| Ch | Verses | `H3068` | `H3069` | `H136` | `H430` | `H7585` | OAV `YHWH` | OLV `Yahweh` | ODV `Yahweh` | `LORD` | K/Q | Poetry | Prose |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|
| 9 | 17 | 5 | 1 | 2 | 2 | 0 | 6 | 6 | 6 | 0 | 0/0 | 17 | 0 |
| 10 | 12 | 8 | 0 | 0 | 1 | 0 | 8 | 8 | 8 | 0 | 0/0 | 12 | 0 |
| 11 | 17 | 7 | 0 | 0 | 1 | 0 | 7 | 7 | 7 | 0 | 1/1 (`11:2`) | 4 (`1–3, 17`) | 13 |
| 12 | 14 | 7 | 0 | 0 | 2 | 0 | 7 | 7 | 7 | 0 | 0/0 | 0 | 14 |
| 13 | 9 | 5 | 0 | 0 | 1 | 0 | 5 | 5 | 5 | 0 | 0/0 | 3 (`7–9`) | 6 |
| 14 | 21 | 15 | 0 | 0 | 1 | 0 | 15 | 15 | 15 | 0 | 2/2 (`14:2, 6`) | 0 | 21 |
| **Total** | **90** | **47** | **1** | **2** | **8** | **0** | **48** | **48** | **48** | **0** | **3/3** | **36** | **54** |

- **`H3069` (`9:14`):** `וַאדֹנָי יְהֹוִה` (`H136+H3069`) rendered `Lord YHWH` (`OAV`), `Lord Yahweh` (`OLV`), `Sovereign Yahweh` (`ODV`).
- **Poetry / line parity:** Exact `\n` parity across `OAV`/`OLV`/`ODV` on all `36` poetic verses (`9:1–17, 10:1–12, 11:1–3, 11:17, 13:7–9`); `0` `\n` on all `54` prose verses.
- **Hygiene & typography:** `0` ASCII quotes (`'`/`"`), `0` unbalanced curly double quotes, `0` `LORD`, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` ASCII `->`, `0` meta-language, `0` bare OXIA Greek codepoints (`U+1F71..U+1F7D` odd codepoints etc.), all word ratios within `[0.85, 4.20]`.
- **Book-level `verify_minor_prophets.verify_book("ZEC")` totals:** `h3068=132, h3069=1, h3050=0, oav_yhwh=133, olv_yahweh=133, odv_yahweh=133, kq_ok=6/6`.

---

## 2. Itemized Surgical Edits Applied (`5` edits across `4` chapters)

| Ref | Field | Category | Before | After | Source Evidence |
|---|---|---|---|---|---|
| `10:2` | `exegetical_note` | BDB Roman-numeral homonym | `Qal יַעֲנוּ from עָנָה II ‘be afflicted/humbled,’ H6031` | `Qal יַעֲנוּ from עָנָה III ‘be afflicted/humbled,’ H6031` | `BrownDriverBriggs.xml`: `p.dt.aa` `עָנָה I` (*answer*), `p.du.aa` `עָנָה II` (*be occupied*), **`p.dv.aa` `עָנָה III`** (*be bowed down, afflicted*), `p.dw.aa` `עָנָה IV` (*sing*). |
| `11:2` | `exegetical_note` | Strong/OSHB lexical precision | `reads הַבָּצִיר (H1219, morphologically ‘the vintage / grape-harvest,’` | `reads הַבָּצִיר (noun בָּצִיר, H1210, tagged under root verb H1219 in OSHB; morphologically ‘the vintage / grape-harvest,’` | `Zech.xml` tags Qere `הַבָּצִיר` as `d/1219` (verb `בָּצַר`), while `LexicalIndex.xml` / BDB (`b.cp.ai`) assigns the noun `בָּצִיר` (*vintage*) to **`H1210`** (and `בָּצוֹר` to `H1208`). |
| `12:2` | `exegetical_note` | BDB Roman-numeral homonym inversion | `סַף־רַעַל (‘a cup/bowl of reeling,’ H5592 II + H7478)` … `homonymous סַף I (‘threshold’)` | `סַף־רַעַל (‘a cup/bowl of reeling,’ H5592 I + H7478)` … `homonymous סַף II (‘threshold’)` | `BrownDriverBriggs.xml`: **`o.ci.ab` `סַף I`** (*basin, goblet*; `5592 a` in `Zech.xml`) vs. **`o.ci.ac` `סַף II`** (*threshold, sill*). |
| `14:20` | `exegetical_note` | Torah frequency overstatement + BDB Roman-numeral homonym inversion | `The motto קֹדֶשׁ לַיהוָה (‘Holiness / Holy to Yahweh,’ H6944 + H3068)—reserved in the Torah exclusively for the pure gold plate on the high priest’s forehead (Exod 28:36; 39:30)—will now be engraved even on מְצִלּוֹת הַסּוּס` … `(הַסִּירוֹת, H5518 II ‘pots/cauldrons,’ used to boil sacrificial meat)` | `The phrase קֹדֶשׁ לַיהוָה (‘Holiness / Holy to Yahweh,’ H6944 + H3068)—used nine times in the Torah for what is wholly consecrated (Exod 16:23; 31:15; Lev 27:14, 21, 23, 30, 32) and uniquely inscribed as a motto on the pure gold plate on the high priest’s forehead (Exod 28:36; 39:30)—will now be engraved even on מְצִלּוֹת הַסּוּס` … `(הַסִּירוֹת, H5518 I ‘pots/cauldrons,’ used to boil sacrificial meat)` | Full Torah WLC XML scan confirms `קֹדֶשׁ לַיהוָה` occurs **9×** (`Exod 16:23; 28:36; 31:15; 39:30; Lev 27:14, 21, 23, 30, 32`), uniquely *inscribed* as a motto on the gold plate in `Exod 28:36; 39:30`. `BrownDriverBriggs.xml`: **`o.az.as` `סִיר I`** (*pot*; `5518 a` in `Zech.xml`) vs. **`o.az.at` `סִיר II`** (*thorn, hook*). |
| `14:21` | `exegetical_note` | BDB Roman-numeral homonym inversion | `(כָּל־סִיר, H5518 II)` | `(כָּל־סִיר, H5518 I)` | Same BDB homonym check: **`o.az.as` `סִיר I`** (*pot*). |

*Note: All primary translation tiers (`OAV`/`OLV`/`ODV`) across all 90 verses required **zero** edits — tense/aspect, stem/voice, pronominal suffixes, singular/plural alignment, negation polarity, prepositions, logical connectors, and cruces were verified faithful to WLC/OSHB.*

---

## 3. Verified Numeric, Hapax, Homonym, K/Q, Crux & Witness Checks

### 3.1 Programmatic WLC OT Frequency & Hapax Checks
| Ref | Claim | WLC Verification | Status |
|---|---|---|---|
| `9:1` | `חַדְרָךְ` (`H2317`) | `1×` (`Zech 9:1`) | PASS |
| `9:6` | `מַמְזֵר` (`H4464`) “elsewhere only at Deut 23:3” | `2×` (`Deut 23:3; Zech 9:6`) | PASS |
| `9:12` | `בִצָּרוֹן` (`H1225`) “hapax” | `1×` (`Zech 9:12`) | PASS |
| `9:14` | `אֲדֹנָי יְהֹוִה` (`H136+H3069`) “sole occurrence in Zechariah” | `1×` in `ZEC` (`9:14`) | PASS |
| `9:15` | `זָוִית` (`H2106`), `מִזְרָק` (`H4219`) | `2×` (`Ps 144:12; Zech 9:15`), `32×` | PASS |
| `9:16` | `נָסַס` (`H5264`) | `1×` tagged `H5264` (`Zech 9:16`; Ps 60:6 Hithpolel) | PASS |
| `9:17` | `נוּב` (`H5107`) “rare” | `4×` (`Ps 62:11; 92:15; Prov 10:31; Zech 9:17`) | PASS |
| `10:1` | `חֲזִיזִים` (`H2385`) “elsewhere only in Job 28:26; 38:25” | `3×` (`Job 28:26; 38:25; Zech 10:1`) | PASS |
| `11:14` | `אַחֲוָה` (`H264`) “hapax” | `1×` (`Zech 11:14`) | PASS |
| `11:16` | `נַעַר` (`H5289`) “rare noun … distinct from H5288” | `1×` (`Zech 11:16`) | PASS |
| `12:2` | `רַעַל` (`H7478`) | `1×` (`Zech 12:2`) | PASS |
| `12:3` | `בַּיּוֹם הַהוּא` “seventeen times across ch 12–14”; `מַעֲמָסָה` (`H4614`) “hapax” | Exact `17×` (`12:3, 4, 6, 8 bis, 9, 11; 13:1, 2, 4; 14:4, 6, 8, 9, 13, 20, 21`); `H4614` `1×` | PASS |
| `12:5` | `אַמְצָה` (`H556`) “hapax” | `1×` (`Zech 12:5`) | PASS |
| `13:7` | `עָמִית` (`H5997`) “eleven times in Leviticus … nowhere else outside the Torah except here” | `12×` total (`11×` Lev + `Zech 13:7`) | PASS |
| `14:4` | `הַר הַזֵּתִים` “sole explicit OT occurrence” | Confirmed across all WLC XMLs | PASS |
| `14:5` | `אָצַל` (`H682b`, place) “otherwise unattested locality” | `H682a` (person *Azel*) in `1 Chr 8–9`; `H682b` (place *Azal*) `1×` (`Zech 14:5`) | PASS |
| `14:20` | `מְצִלּוֹת` (`H4698`) “hapax”; `קֹדֶשׁ לַיהוָה` Torah count | `H4698` `1×`; `קֹדֶשׁ לַיהוָה` **`9×` in Torah** (EDITED!) | FIXED |

### 3.2 Remaining BDB Roman-Numeral Checks
- `9:12`: `קָוָה II` (*collect*) — PASS (`s.ar.aa`).
- `10:6`: `עָנָה I` (*answer*) — PASS (`p.dt.aa`).
- `11:17`: `כָּהָה I` (*grow dim/faint*) — PASS (`k.aq.aa`).
- `10:2` (`עָנָה III`), `12:2` (`סַף I` / `סַף II`), `14:20–21` (`סִיר I`) — **FIXED**.

### 3.3 Ketiv/Qere Registry (`3/3`)
- **`11:2`**: *Ketiv* `הבצור` (`d/1208`) / *Qere* `הַבָּצִיר` (`d/1219` OSHB, noun `H1210`) — primary tiers follow *Qere*; both documented verbatim.
- **`14:2`**: *Ketiv* `תשגלנה` (`H7693`) / *Qere* `תִּשָּׁכַבְנָה` (`H7901`) — primary tiers follow *Qere*; both documented verbatim.
- **`14:6`**: *Ketiv* `יקפאון` (`H7087b`) / *Qere* `וְקִפָּאוֹן` (`H7087b`) — primary tiers follow *Qere*; both documented verbatim.

### 3.4 Swete LXX CSV & SR-GNT Verification
Every Greek quotation across all 90 notes was checked verbatim against `01-Swete_word_with_punctuations.csv` and `sources/SR/SR.tsv` (zero OXIA codepoints; only standard tonos/varia polytonic NFC):
- **`Matt 21:5`** (`9:9`): verbatim SR-GNT match.
- **`John 12:15`** (`9:9`): verbatim SR-GNT match.
- **`Matt 26:28 / Mark 14:24`** (`9:11`): `τὸ αἷμά μου τῆς διαθήκης` verbatim SR-GNT match.
- **`Matt 26:15`** (`11:12`): `Οἱ δὲ ἔστησαν αὐτῷ τριάκοντα ἀργύρια` verbatim SR-GNT match.
- **`Matt 27:9–10`** (`11:13`): `Καὶ ἔλαβον τὰ τριάκοντα ἀργύρια, τὴν τιμὴν τοῦ τετιμημένου, ὃν ἐτιμήσαντο … καὶ ἔδωκαν αὐτὰ εἰς τὸν Ἀγρὸν τοῦ Κεραμέως, καθὰ συνέταξέν μοι Κύριος.` verbatim SR-GNT match (with `…` cleanly eliding `ἀπὸ υἱῶν Ἰσραήλ,`).
- **`John 19:37`** (`12:10`): `Ὄψονται εἰς ὃν ἐξεκέντησαν` verbatim SR-GNT match.
- **`Rev 1:7`** (`12:10`): `καὶ ὄψεται αὐτὸν πᾶς ὀφθαλμὸς, καὶ οἵτινες αὐτὸν ἐξεκέντησαν, καὶ κόψονται ἐπʼ αὐτὸν πᾶσαι αἱ φυλαὶ τῆς γῆς` verbatim SR-GNT match.
- **`Matt 26:31`** (`13:7`): `Πατάξω τὸν ποιμένα, καὶ διασκορπισθήσονται τὰ πρόβατα τῆς ποίμνης` verbatim SR-GNT match.
- **`Mark 14:27`** (`13:7`): `Πατάξω τὸν ποιμένα καὶ τὰ πρόβατα διασκορπισθήσονται` verbatim SR-GNT match.
- **`Rev 21:25; 22:5`** (`14:7`): verbatim SR-GNT matches.
- **`Rev 22:1`** (`14:8`): `ποταμὸν ὕδατος ζωῆς` verbatim SR-GNT match.
- **`Rev 22:3`** (`14:11`): `Καὶ πᾶν κατάθεμα οὐκ ἔσται ἔτι` verbatim SR-GNT match.
- **Swete LXX `Zec.9:1–14:21`:** All quoted Greek readings verified verbatim (e.g., `9:1`, `9:2`, `9:5`, `9:9`, `9:10`, `9:11`, `9:12`, `9:14`, `9:16`, `9:17`, `10:1`, `10:2`, `10:3`, `10:4`, `10:5`, `10:6`, `10:7`, `10:8`, `10:9`, `10:10`, `10:11`, `10:12`, `11:2`, `11:3`, `11:4`, `11:5`, `11:6`, `11:7`, `11:8`, `11:10`, `11:11`, `11:12`, `11:13` `εἰς τὸ χωνευτήριον`, `11:14`, `11:15`, `11:16`, `11:17`, `12:1`, `12:2`, `12:3`, `12:5`, `12:6`, `12:7`, `12:8`, `12:9`, `12:10` `πρὸς μὲ ἀνθ᾽ ὧν κατωρχήσαντο`, `12:11`, `12:13`, `13:1`, `13:2`, `13:3`, `13:4`, `13:5`, `13:6`, `13:7`, `13:8`, `14:1`, `14:5`, `14:6`, `14:8`, `14:9`, `14:10`, `14:11`, `14:13`, `14:14`, `14:16`, `14:17`, `14:18`, `14:19`, `14:20`, `14:21`). Standalone citation forms (`ἀμνούς` in `10:3`, `δαλὸν πυρός` in `12:6`, `φυλὴ τοῦ Συμεών` in `12:13`, `Ῥαμά` in `14:10`) use standard lexical acute accents.

### 3.5 Key Cruces & DSS Checks
- **`9:9` (`עָנִי וְנוֹשָׁע`):** Niphal passive/reflexive preserved; single-animal parallelism preserved; Swete `σώζων` flagged.
- **`9:11`:** Blood of the covenant (`Exod 24:8`; `Matt 26:28; Mark 14:24`).
- **`9:14`:** `H136+H3069` holem vocalization verified in WLC (`יְהֹוִה`).
- **`10:2`:** *teraphim* (`H8655`) retained in `OAV` and glossed in `OLV`/`ODV` + note.
- **`10:5`:** OSHB `H3001` tagging quirk on `וְהֹבִישׁוּ` (morphologically Hiphil `בּוּשׁ` `H954`) verified in `Zech.xml`.
- **`10:6`:** Hybrid `וְהוֹשְׁבוֹתִים` (`יָשַׁב` + `שׁוּב`) verified.
- **`11:4–17`:** `Favor`/`Union` locked; `11:12–13` *potter* in main tiers, Syriac/Tg *treasury* (`אוֹצָר`) + Swete `χωνευτήριον` + `Matt 27:9–10` in note.
- **`12:10`:** MT `וְהִבִּיטוּ אֵלַי אֵת אֲשֶׁר־דָּקָרוּ` (1cs → 3ms shift) preserved faithfully; `אֵלָיו` MSS + Swete `κατωρχήσαντο` + `John 19:37; Rev 1:7` documented.
- **`13:7`:** `עֲמִיתִי` (`H5997`) accurately tracked (`11×` Lev + `Zech 13:7`).
- **`14:1` / `14:5`:** OSHB `Sp3fs` mistags noted on `שְׁלָלֵךְ` (`14:1`, actually 2fs) and pausal `עִמָּךְ` (`14:5`, 2ms addressing Yahweh); Uzziah earthquake (`Amos 1:1`) noted.
- **`14:9`:** Shema fulfillment (`Deut 6:4`).
- **`14:11`:** `חֵרֶם` (`H2764`) paired with `Mal 3:24` & `Rev 22:3`.
- **`14:21`:** `כְנַעֲנִי` (*Canaanite / trader*) preserved with double resonance & `Χαναναῖος`.
- **DSS check:** Zero Qumran scroll citations in `ZEC 9–14` notes (`brief_ZEC.md` makes none; the single regex hit `14:8` is geographical “Dead Sea”).

---

## 4. Post-Edit Verification Output

```text
audit_ot_chapter ZEC 9: ([], [])
audit_ot_chapter ZEC 10: ([], [])
audit_ot_chapter ZEC 11: ([], [])
audit_ot_chapter ZEC 12: ([], [])
audit_ot_chapter ZEC 13: ([], [])
audit_ot_chapter ZEC 14: ([], [])

verify_book ZEC issues (filtered for ch 9-14 + general):
  ISSUE: ZEC 9: missing auditor_model
  ISSUE: ZEC 10: missing auditor_model
  ISSUE: ZEC 11: missing auditor_model
  ISSUE: ZEC 12: missing auditor_model
  ISSUE: ZEC 13: missing auditor_model
  ISSUE: ZEC 14: missing auditor_model
verify_book ZEC warnings (filtered for ch 9-14): (none)
ZEC summary: {'book': 'ZEC', 'chapters': 14, 'verses': 211, 'h3068': 132, 'h3069': 1, 'h3050': 0, 'oav_yhwh': 133, 'olv_yahweh': 133, 'odv_yahweh': 133, 'poetry': 44, 'sheol_ok': 0, 'kq_ok': 6, 'kq_total': 6, 'kq_pairs': 6, 'auditor_ok': 0}
```

**Status:** **PASS 2A COMPLETE — Ready for Pass 2B (Poetic Cadence / Clean-Room Blind Back-Translation) & Pass 3 Sign-off.**
