# Pass 2A Fidelity Audit Report — Daniel (`DAN`) Chapters 7–9

- **Scope:** `DAN 7–9` (`3` chapters, `82` MT verses, `1,337` JSON tokens — Aramaic `ch 7` [`28` vv / `492` tok] + Hebrew `ch 8–9` [`54` vv / `845` tok])
- **Files Audited:**
  - `json/ot/DAN/ch_07.json` (`28` vv, `492` tokens, `9` poetic / `19` prose)
  - `json/ot/DAN/ch_08.json` (`27` vv, `383` tokens, `0` poetic / `27` prose)
  - `json/ot/DAN/ch_09.json` (`27` vv, `462` tokens, `0` poetic / `27` prose)
- **Primary Sources Verified Against:** `sources/morphhb/wlc/Dan.xml` (and full 39-book WLC corpus), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (BOTH Old Greek `Dan` AND Theodotion `Dat`), `sources/SR/SR.tsv`, `sources/byzantine-majority-text/editions/rp2018-2023/csv/accented/no-variants/REV.csv`, `data/ot/DAN/brief_DAN.md`, `data/ot/glossary_major_prophets.json`, and `CHARTER.md` v2.0.
- **Audit Status:** **PASS WITH 7 SURGICAL EDITS APPLIED** (`ch_07.json`: `2` note edits; `ch_08.json`: `4` note edits; `ch_09.json`: `1` note edit). `auditor_model` deliberately left `""` across all three chapters (reserved for Pass 3).

---

## 1. Itemized Surgical Edits Applied

| # | File & Ref | Field | Issue Found | Source Verification | Fix Applied |
|---:|---|---|---|---|---|
| 1 | `ch_07.json` (`DAN 7:21`) | `exegetical_note` | `Rev 13:7` quoted clause `ποιῆσαι πόλεμον μετὰ τῶν ἁγίων καὶ νικῆσαι αὐτούς` cited without noting NT textual variant | `SR.tsv` (`66013007`) omits this clause; RP2018-2023 Byzantine Majority (`REV.csv` `13,7`) includes it verbatim | `directly echoed in the Byzantine/Majority text of Rev 13:7 (ποιῆσαι πόλεμον μετὰ τῶν ἁγίων καὶ νικῆσαι αὐτούς; clause omitted in SR-GNT).` |
| 2 | `ch_07.json` (`DAN 7:24`) | `exegetical_note` | Gloss `‘he will surpass all the former ones in evils’` conflated OG and Th wording (`all` is in Th only) | `Dan.7:24` (`διοίσει κακοῖς ὑπὲρ τοὺς πρώτους`) vs. `Dat.7:24` (`ὑπεροίσει κακοῖς πάντας τοὺς ἔμπροσθεν`) | Distinguished verbatim OG (`διοίσει κακοῖς ὑπὲρ τοὺς πρώτους`) and Th (`ὑπεροίσει κακοῖς πάντας τοὺς ἔμπροσθεν`) and noted that Theodotion also adds `‘all’`. |
| 3 | `ch_08.json` (`DAN 8:6`) | `exegetical_note` | Wrong OSHB/BDB homonym suffix **`H3581a`** for `כֹּחוֹ` (*strength/power*) | `Dan.xml` tags `כֹּחֽ/וֹ` as **`3581 b`** (`125×` OT; `3581 a` is `1×` homonym in Lev 11:30) | `H2534 + H3581a` → `H2534 + H3581b` |
| 4 | `ch_08.json` (`DAN 8:9`) | `exegetical_note` | Omitted note that Theodotion `Dat 8:9` also omits *east* (unlike OG `Dan 8:9` `ἐπ᾽ ἀνατολάς`) | `Dat.8:9`: `πρὸς τὸν νότον καὶ πρὸς τὴν δύναμιν` | Added `, and omitting ‘east’` to the Th parenthetical. |
| 5 | `ch_08.json` (`DAN 8:11`) | `exegetical_note` | Conflated OG and Th verb forms under future indicative `ῥύσεται` | `Dan.8:11`: `ἕως ὁ ἀρχιστράτηγος ῥύσεται τὴν αἰχμαλωσίαν` (fut. ind.) vs. `Dat.8:11`: `καὶ ἕως ὁ ἀρχιστράτηγος ῥύσηται τὴν αἰχμαλωσίαν` (aor. subj. + initial `καί`) | Quoted both OG (`ῥύσεται`, future indicative) and Th (`καὶ ἕως … ῥύσηται`, aorist subjunctive) verbatim. |
| 6 | `ch_08.json` (`DAN 8:24`) | `exegetical_note` | Wrong OSHB/BDB homonym suffix **`H3581a`** for `בְכֹחוֹ` (*by his own power*) | `Dan.xml` tags `כֹח֔/וֹ` as **`3581 b`** (`125×` OT) | `H3581a` → `H3581b` |
| 7 | `ch_09.json` (`DAN 9:21`) | `exegetical_note` | Internal tier meta-language (`analytical tier`) | Hygiene audit (`META_RE`) | `Here the literary and dynamic renderings adopt the ‘swift flight’ sense attested in OG/Th, while the analytical tier displays both derivations transparently.` → `Here the ‘swift flight’ sense attested in OG/Th is adopted in the flowing renderings, with the alternate ‘extreme weariness’ derivation retained in brackets in the literal rendering.` |

*(Note: `DAN 9:11` contains `"God’s binding covenant charter"` — benign theological English, not project meta-language, left intact.)*

---

## 2. Quantitative, Divine-Name & Language-Boundary Verification

| Metric | Verified Value | Exact Locations / Notes |
|---|---|---|
| `H3068` (`יְהוָה` / Tetragrammaton) | **`8`** (`ch 7=0, ch 8=0, ch 9=8`) | **ALL `8×` in `DAN`:** **`9:2, 4, 8, 10, 13, 14 [2×], 20`** → **`8/8/8`** (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` all-caps `LORD`) |
| `H3069` (`יְהוִה`) / `H3050` (`יָהּ`) | **`0` / `0`** | Verified absent in `Dan.xml` and JSON |
| `H136` (`אֲדֹנָי`, standalone *Lord*) | **`10`** in `ch 9` (`11` total in `DAN`, +`1:2`) | `9:3, 4, 7, 9, 15, 16, 17, 19 [3×]` — rendered **`Lord`** across all 3 tiers |
| `H430` (`אֱלֹהִים`, Heb. *God*) | **`13`** in `ch 9` (`22` total in `DAN`) | `9:3, 4, 9, 10, 11, 13, 14, 15, 17, 18, 19, 20 [2×]` (verified in `Dan.xml`) |
| `H426` (`אֱלָהּ`, Aram. *God*) | **`0`** in `ch 7–9` | Verified in `Dan.xml` and JSON |
| `H410` (`אֵל`, Heb. *God*) | **`1`** in `ch 9` | `9:4` (`הָאֵל הַגָּדוֹל וְהַנּוֹרָא`) |
| `H5943` (`עִלָּאָה`, *Most High*) | **`1`** in `ch 7` | `7:25` (Qere) — rendered `Most-High` (`OAV`) / `Most High` (`OLV`/`ODV`) |
| `H5946` (`עֶלְיוֹנִין`, *Most High* pl. maj.) | **`4`** exclusively in `ch 7` | `7:18, 22, 25, 27` (verified `4×` total in full WLC) |
| `H6922` (`קַדִּישׁ`) / `H6918` (`קָדוֹשׁ`) | **`6`** in `ch 7` / **`3`** in `ch 8` | `7:18, 21, 22 [2×], 25, 27` / `8:13 [2×], 24` |
| `H7620` (`שָׁבוּעַ`, *seven*) / `H4899` (`מָשִׁיחַ`, *anointed one*) | **`6`** / **`2`** in `ch 9` | `9:24, 25 [2×], 26, 27 [2×]` / `9:25, 26` |
| Aramaic→Hebrew Boundary | **Verified** | `7:28` closes Aramaic (`2:4b–7:28`, `200` vv / `3,599` tok); `8:1` resumes Hebrew (`8:1–12:13`) — both clearly milestone-annotated |
| Masoretic *petuchah* (`x-pe`) | **`4`** verified | `Dan.7.14`, `Dan.7.28`, `Dan.8.27`, `Dan.9.27` (confirmed in `Dan.xml`) |

---

## 3. Masoretic *Ketiv/Qere* Verification (`14` vv / `21` pairs)

Programmatically extracted all `21` `<w type="x-ketiv">` / `<rdg type="x-qere">` pairs from `Dan.xml` chapters `7–9`:

- **`ch 7` (`9` vv / `15` pairs):** `7:5` (`שניה`/`שִׁנַּהּ`), `7:6` (`גביה`/`גַּבַּהּ`), `7:7` (`רביעיה`/`רְבִיעָאָה`, `ברגליה`/`בְּרַגְלַהּ`), `7:8` (`ביניהון`/`בֵּינֵיהֵן`, `אתעקרו`/`אֶתְעֲקַרָה`, `קדמיה`/`קֳדָמַהּ`), `7:10` (`אלפים`/`אַלְפִין`, `רבון`/`רִבְבָן`), `7:19` (`כלהון`/`כָּלְּהֵין`, `שניה`/`שִׁנַּהּ`), `7:20` (`ונפלו`/`וּנְפַלָה`, `קדמיה`/`קֳדָמַהּ`), `7:23` (`רביעיא`/`רְבִיעָאָה`), `7:25` (`עליא`/`עִלָּאָה`).
- **`ch 8` (`1` v / `1` pair):** `8:11` (`הרים`/`הוּרַם`).
- **`ch 9` (`4` vv / `5` pairs):** `9:5` (`והרשענו`/`הִרְשַׁעְנוּ`), `9:12` (`דבריו`/`דְּבָרוֹ`), `9:18` (`פקחה`/`פְּקַח`), `9:24` (`ולחתם`/`וּלְהָתֵם`, `חטאות`/`חַטָּאת`).
- **Result:** **`21 / 21`** verbatim pointed matches inside `exegetical_note` (`0` pointing diffs), and **`21 / 21`** primary tiers follow *Qere*.

---

## 4. Swete `Dan` (OG) vs. `Dat` (Th) & `SR.tsv` Verification

Verified all Greek quotations and recension claims directly against `01-Swete_word_with_punctuations.csv` and `sources/SR/SR.tsv` (plus `RP2018-2023 REV.csv` for `Rev 13:7`):
- **`DAN 7:13`:** OG `Dan.7:13` `ἐπὶ τῶν νεφελῶν τοῦ οὐρανοῦ ὡς υἱὸς ἀνθρώπου ἤρχετο, καὶ ὡς παλαιὸς ἡμερῶν παρῆν` vs. Th `Dat.7:13` `μετὰ τῶν νεφελῶν … καὶ ἕως τοῦ παλαιοῦ τῶν ἡμερῶν ἔφθασεν· καὶ προσήχθη αὐτῷ` — **exact verbatim match**.
- **`DAN 7:13` NT Allusions (`SR.tsv`):** `Mark 14:62` (`ἐρχόμενον μετὰ τῶν νεφελῶν τοῦ οὐρανοῦ`), `Matt 26:64` (`ἐρχόμενον ἐπὶ τῶν νεφελῶν τοῦ οὐρανοῦ`), `Rev 1:13` (`ὅμοιον Ὑιῷ Ἀνθρώπου`), `Rev 1:14` (`αἱ τρίχες λευκαὶ ὡς ἔριον λευκὸν ὡς χιών` — benign omission of commas) — **exact**.
- **`DAN 7:21`:** `Rev 13:7` variant disclosed in Edit #1 (RP Byzantine includes; `SR.tsv` omits).
- **`DAN 7:24`:** OG vs. Th `κακοῖς` / `πάντας` clarified in Edit #2.
- **`DAN 7:25`:** OG `Dan.7:25` (`πάντα`, `κατατρίψει`), Th `Dat.7:25` (`παλαιώσει`, `δοθήσεται`), `Rev 12:14` (`SR.tsv` `καιρὸν καὶ καιροὺς καὶ ἥμισυ καιροῦ`, benign omission of commas) — **exact**.
- **`DAN 8:9`, `8:11`:** Th omission of `east` and OG `ῥύσεται` vs. Th `καὶ ἕως … ῥύσηται` clarified in Edits #4–5.
- **`DAN 8:14`:** `Dan.8:14` / `Dat.8:14` (`καὶ εἶπεν αὐτῷ`, `ἡμέραι δισχίλιαι [καὶ] τριακόσιαι`, `καθαρισθήσεται`) — **exact**.
- **`DAN 8:25`:** `Dat.8:25` (`ὁ ζυγὸς τοῦ κλοιοῦ αὐτοῦ`, `ὡς ὠὰ χειρὶ συντρίψει`) — **exact**.
- **`DAN 9:24–27`:** OG `Dan.9:24` (`εὐφρᾶναι ἅγιον ἁγίων`) vs. Th `Dat.9:24` (`χρῖσαι ἅγιον ἁγίων`, `σφραγίσαι`, `ἁμαρτίας`); Th `Dat.9:25` (`ἕως χριστοῦ ἡγουμένου ἑβδομάδες ἑπτὰ καὶ ἑβδομάδες ἑξήκοντα δύο·`); OG `Dan.9:26` (`ἀποσταθήσεται χρίσμα καὶ οὐκ ἔσται`, `βασιλεία ἐθνῶν`) vs. Th `Dat.9:26` (`ἐξολοθρευθήσεται χρίσμα, καὶ κρίμα οὐκ ἔστιν ἐν αὐτῷ`, ignoring Swete's `⸆` symbol); OG `Dan.9:27` & Th `Dat.9:27` (`καὶ ἐπὶ τὸ ἱερὸν βδέλυγμα τῶν ἐρημώσεων`); `Matt 24:15` / `Mark 13:14` (`SR.tsv` `τὸ βδέλυγμα τῆς ἐρημώσεως`) — **all exact**.
- **Greek Encoding Hygiene:** `0` bare OXIA codepoints (`U+1F71..1F7D`); `0` stray periods after `;`/`·`.

---

## 5. Cruces, Frequencies, Hapax, BDB Homonyms & DSS Audit

- **Word-by-word MT Fidelity:** All `82` verses across `ch 7–9` inspected against `Dan.xml` and `data/ot/DAN/ch_07..09.json` (`OAV`/`OLV`/`ODV`):
  - `7:13`: `one like a son of man` lowercase across all 3 tiers.
  - `7:18, 22, 25, 27`: `עֶלְיוֹנִין` (`H5946`) consistently rendered `Most-High`/`Most High`.
  - `8:14`: `2,300 evenings and mornings` accurately rendered with balanced note on both the 1,150-day (*tamid*) and 2,300-day (OG/Th) interpretations.
  - `9:24–27`: All `6` infinitives in `9:24` present across all 3 tiers; Masoretic *athnach* beneath `שִׁבְעָה` (`U+0591`) in `9:25` faithfully preserved; `מָשִׁיחַ` (`9:25–26`) lowercase (`anointed one`); neutral apparatus throughout covering both historical and messianic traditions.
- **WLC Corpus Frequency / Hapax Verification:**
  - `H574` (`אֵימְתָנִי`, `7:7`): **`1×`** hapax — **verified**.
  - `H8120` (`שְׁמַשׁ`, `7:10`): **`1×`** hapax in BA — **verified**.
  - `H3735` (`כְּרָא`, `7:15`): **`1×`** hapax — **verified**.
  - `H5085` (`נִדְנֶה`, `7:15`): **`1×`** in WLC — **verified**.
  - `H5946` (`עֶלְיוֹנִין`, `7:18, 22, 25, 27`): **`4×`** exclusively here — **verified**.
  - `H180` (`אוּבַל`, `8:2, 3, 6`): **`3×`** exclusively here — **verified**.
  - `H4843` (`מָרַר` Hithpalpel, `8:7, 11:11`): **`2×`** exclusively in `DAN` — **verified**.
  - `H6422` (`פַּלְמוֹנִי`, `8:13`): **`1×`** sole occurrence — **verified**.
  - `H6663` (`צָדַק` Niphal, `8:14`): **`1×`** sole Niphal in OT — **verified**.
  - `H1403` (`גַּבְרִיאֵל`, `8:16, 9:21`): **`2×`** in OT (first named angel) — **verified**.
  - `בֶּן־אָדָם` (`H1121 + H120` sg. construct): **`1×`** in `DAN` (`8:17`; `10:16` is pl. `בְּנֵי אָדָם`) and **`93×`** in `EZEK` (`31:14` is pl.) — **exact**.
  - `H2852` (`חָתַךְ`, `9:24`): **`1×`** hapax — **verified**.
  - `H2742c` (`חָרוּץ` III, `9:25`): **`1×`** hapax (`trench, moat`) — **verified**.
- **BDB Homonym Verification (`BrownDriverBriggs.xml`):**
  - `H3581a` → **`H3581b`** fixed in `8:6` and `8:24` (Edits #3, #6).
  - `H2742c` (`חָרוּץ` III *trench, moat*, `9:25`) — **verified**.
  - `H2470` (`חָלָה` I *be weak/sick* `8:27` vs. `חָלָה` II *appease/entreat favour* `9:13`) — **verified**.
- **Strong’s Letter-Suffix Audit:** Post-edit **`0`** mismatches across all `H`-number citations (`9:21 H5774` is an explicit alternate-root citation `√עוֹף`).
- **Qumran / DSS Audit:** **`0`** Qumran/DSS citations or false lacuna claims in `DAN 7–9`.

---

## 6. Hard Locks, Hygiene & Post-Edit Verification Results

- **Structure & Lineation:** `9` poetic verses (`7:9–10, 13–14, 23–27`, exact `\n` parity across `OAV`/`OLV`/`ODV`) + `73` prose verses (`0` `\n`).
- **Word Ratios:** All `82 × 3 = 246` tier strings inside `[0.85, 4.20]`.
- **Quotes & Typography:** `0` straight ASCII quotes (`'`/`"`); balanced curly double quotes across all `9` chapter×tier streams (`final_depth=0`, `0` nesting/unmatched errors); `0` stray `*`/`_`; `0` ASCII `->`; `0` doubled words.
- **OLV/ODV Bans:** `0` `LORD`, `0` `behold`, `0` `shall`, `0` contractions, `0` single `[...]`.
- **Note Hygiene (post-edit):** `0` internal tier meta-language (`9:21` fixed), `0` bare OXIA, `0` stray `.` after `;`/`·`.
- **`auditor_model`:** Intentionally left `""` on `ch_07.json`, `ch_08.json`, and `ch_09.json` (Pass 3 stamps `auditor_model`).
- **`export_bible.audit_ot_chapter`:**
  - `DAN 7`: `([], [])`
  - `DAN 8`: `([], [])`
  - `DAN 9`: `([], [])`
- **`verify_major_prophets.py DAN` (filtered to `DAN 7–9`):** **`0` warnings, `0` non-auditor errors** — only the `3` expected notices:
  - `[ERR] DAN 7: missing auditor_model`
  - `[ERR] DAN 8: missing auditor_model`
  - `[ERR] DAN 9: missing auditor_model`
