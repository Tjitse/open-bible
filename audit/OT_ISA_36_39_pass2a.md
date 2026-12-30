# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) 36–39 (`B8`, Hezekiah Narrative Bridge)

- **Scope:** `ISA 36–39` (`4` chapters, `90` verses, `1,379` WLC/OSHB tokens)
- **Governance:** `CHARTER.md` v2.0, `data/ot/ISA/brief_ISA.md`, `data/ot/glossary_major_prophets.json`
- **Primary Sources Verified:**
  - `sources/morphhb/wlc/Isa.xml` and `2Kgs.xml` (MT/WLC + OSHB morphology)
  - `sources/morphhb/wlc/*.xml` (full OT Strong’s frequency & hapax verification)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` & `HebrewStrong.xml`
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`
- **`auditor_model` Status:** Left strictly empty (`""`) on `ch_36.json`–`ch_39.json` per Pass 2A rule (Pass 3 stamps `auditor_model`).

---

## 1. Quantitative Ground-Truth Verification (`Isa.xml` vs. Translations)

| Metric | Expected | Verified (`Isa.xml`) | Translations (`OAV`/`OLV`/`ODV`) | Status |
|---|---:|---:|---:|---|
| Chapters / Verses | `4` / `90` | `4` / `90` | `4` / `90` | PASS |
| `H3068` (`יְהוָה`) | `39` (`7+19+10+3`) | `39` (`36:7, 37:19, 38:10, 39:3`) | `39 / 39 / 39` (`YHWH` / `Yahweh` / `Yahweh`; `0` `LORD`) | PASS |
| `H3069` (`יְהוִה`) | `0` | `0` | `0 / 0 / 0` | PASS |
| `H3050` (`יָהּ`) | `2` (`38:11`) | `2` (`38:11` `יָהּ יָהּ`) | `2 / 2 / 2` (`Yah, Yah`) | PASS |
| Standalone `H136` (`אֲדֹנָי`) | `3` (`37:24; 38:14, 16`) | `3` (`37:24; 38:14, 16`) | `3 / 3 / 3` (`Lord`) | PASS |
| `יְהוָה צְבָאוֹת` | `3` (`37:16, 32; 39:5`) | `3` | `hosts` / `hosts` / `armies` | PASS |
| `קְדוֹשׁ יִשְׂרָאֵל` | `1` (`37:23`) | `1` | `Holy One of Israel` (all 3 tiers) | PASS |
| `H7585` (`שְׁאוֹל`) | `2` (`38:10, 18`) | `2` | `Sheol` (all 3 tiers; `0` `hell`/`grave`) | PASS |
| Masoretic *Ketiv/Qere* | `3` vv / `4` pairs | `3` vv / `4` pairs (`36:12` ×2, `37:30`, `39:2`) | Qere in primary text; verbatim K/Q in `exegetical_note` | PASS |
| Prose / Poetry Split | `71` / `19` | `71` prose (`0` `\n`) + `19` poetic (`37:22–29; 38:10–20`) | Exact `\n` parity across 3 tiers | PASS |
| Word Ratios | `[0.85, 4.20]` | — | `0` outliers across all 270 tier strings | PASS |
| Qumran / `1QIsaᵃ` Refs | `0` fabricated | — | `0` references | PASS |
| Swete LXX Missing Verse | `38:15` | Blank slot in `00-Swete_versification.csv` | Noted accurately in `38:15` `exegetical_note` | PASS |

---

## 2. Itemized Surgical Edits Applied (`17` replacements across `4` files)

### A. Numeric Intra-Chapter Frequency Correction (`1` edit)
1. **`ch_36.json` — `ISA 36:14` (`exegetical_note`):**
   - **Finding:** Note claimed `H5337` (`נָצַל`, *deliver / rescue*) recurs *"six times across vv. 14–20."* Full count in `Isa.xml` yields **8 occurrences** (`36:14`: `לְהַצִּיל`; `36:15`: `הַצֵּל`, `יַצִּילֵנוּ`; `36:18`: `יַצִּילֵנוּ`, `הַהִצִּילוּ`; `36:19`: `הִצִּילוּ`; `36:20`: `הִצִּילוּ`, `יַצִּיל`).
   - **Before:** `recurring six times across vv. 14–20.`
   - **After:** `recurring eight times across vv. 14–20 (including the infinitive absolute in v. 15).`

### B. BDB Homonym Numeral Correction (`1` edit)
2. **`ch_38.json` — `ISA 38:14` (`exegetical_note`):**
   - **Finding:** Verified against `BrownDriverBriggs.xml` (`p. 692`): `o.as.ae` (`mod="I"`) is **`סוּס I`** (*swallow or swift*, matching OSHB `H5483 a`), whereas `o.as.af` (`mod="II"`) is **`סוּס II`** (*horse*, `138×`). The note inverted the Roman numeral as `סוּס II`.
   - **Before:** `סוּס (homonym סִיס/סוּס II ‘swift / swallow’, rendered ὡς χελιδών in Swete LXX)`
   - **After:** `סוּס (homonym סִיס/סוּס I ‘swift / swallow’, as distinct from סוּס II ‘horse’; rendered ὡς χελιδών in Swete LXX)`

### C. Swete LXX Verbatim Quote, Capitalization & Accent Alignment (`15` edits)
Verified character-for-character against `sources/LXX-Swete-1930/01-Swete_word_with_punctuations.csv` (zero OXIA codepoints, zero stray `.` after `;`/`·`):

| Ref (`ch:v`) | Before | After (Verbatim Swete CSV) |
|---|---|---|
| `36:20` | `ὁ θεός` | `ὁ θεὸς` |
| `37:3` | `ἡμέρα θλίψεως καὶ ὀνειδισμοῦ καὶ ἐλεγμοῦ καὶ ὀργῆς` | `Ἡμέρα θλίψεως καὶ ὀνειδισμοῦ καὶ ἐλεγμοῦ καὶ ὀργῆς` |
| `37:16` | `Κύριος σαβαώθ` | `Κύριος σαβαὼθ` |
| `37:29` | `φιμόν` / `χαλινόν` | `φιμὸν` / `χαλινὸν` |
| `37:35` | `ὑπερασπιῶ` | `Ὑπερασπιῶ` |
| `38:7` | `ὁ θεός` | `ὁ θεὸς` |
| `38:9` | `Προσευχή` | `Προσευχὴ` |
| `38:10` | `ἐν τῷ ὕψει τῶν ἡμερῶν μου` | `Ἐν τῷ ὕψει τῶν ἡμερῶν μου` |
| `38:10` | `πύλαις ᾅδου` | `ἐν πύλαις ᾅδου` |
| `38:11` | `...ἐπὶ γῆς` (truncated final clause) | `...ἐπὶ γῆς, οὐκέτι μὴ ἴδω ἄνθρωπον` |
| `38:20` | `θεέ ... τοῦ θεοῦ` | `θεὲ ... τοῦ θεοῦ` |
| `39:1` | `Μαρωδὰχ Βαλαδάν` | `Μαρωδὰχ Βαλαδὰν` |
| `39:2` | `τὸν οἶκον τοῦ νεχωθά` | `τὸν οἶκον τοῦ νεχωθὰ` |
| `39:6` | `εἶπεν δὲ ὁ θεός` | `εἶπεν δὲ ὁ θεὸς` |

*(Re-verification against `01-Swete_word_with_punctuations.csv` confirmed only `3` intentional `...` ellipses [`37:11`, `38:12`, `38:20`] and `1` English-syntax trailing comma [`38:10`] remain non-literal substrings; all other Greek citations match Swete verbatim in NFC.)*

---

## 3. Additional Verified Checks (No Edits Needed)

- **Word-by-Word MT + OSHB Morph Fidelity (`90/90` vv):** All tenses/aspects, stems/voices, pronominal suffixes, singular/plural nouns, double-duty negation (`38:18`), infinitive absolutes (`36:15`, `37:19`, `37:30`, `38:5`), prepositions, and connectors checked across `OAV`/`OLV`/`ODV`. No mistranslations, omitted clauses, or commercial echoes found.
- **OT Frequency, Hapax & Homonym Claims Verified (`sources/morphhb/wlc/*.xml` & `BrownDriverBriggs.xml`):**
  - `בָּטַח` (`H982`) across `36:4–15`: **`7×`** exact (+ `1×` `H986` `הַבִּטָּחוֹן` in `36:4`).
  - `שָׁחִיס` (`H7823`, `37:30`): `2×` OT (`Isa 37:30`, `2 Kgs 19:29` `סָחִישׁ`) — *"hapax in Isaiah"* verified.
  - `חָדֶל` (`H2309`, `38:11`): `1×` OT — hapax verified.
  - `קָפַד` (`H7088`, `38:12`): `1×` OT — hapax verified.
  - `דָּדָה` (`H1718`, `38:15`): `2×` OT (`Isa 38:15`, `Ps 42:5 [EV 42:4]`) — verified.
  - `עָשְׁקָה` (`H6234`, `38:14`): `1×` OT — hapax verified.
  - `חָלַם I` (`H2492`, `38:16`): BDB `h.cu.aa` (`mod="I"`, *be healthy, strong*) vs. `h.cv.aa` (`mod="II"`, *dream*) — verified.
  - `מָרַח` (`H4799`, `38:21`): `1×` OT — hapax verified.
  - `H2426`/`H2428` (`36:2` `בְּחֵיל`) & `H2716`/`H7890` (`36:12` Ketiv): verified in `Isa.xml` and `HebrewStrong.xml`.
  - `37:5` token count (`6` tokens) and `37:6`/`37:10` paragogic-nun `תֹאמְרוּן`: verified.
- **`2 Kgs 18–20` Parallels (`2Kgs.xml`):** Every cross-ref claim verified, including `36:5` (`אָמַרְתִּי` vs. `אָמַרְתָּ`), `36:7` (`תֹאמַר` vs. `תֹאמְרוּן`), `36:12` (`2 Kgs 18:27` K/Q), `36:17` (`2 Kgs 18:32`), `36:19` (`2 Kgs 18:34` Hena/Ivvah), `36:21` (`2 Kgs 18:36` `הָעָם`), `37:9` (`2 Kgs 19:9` `וַיָּשָׁב וַיִּשְׁלַח`), `37:12` (`תְלַשָּׂר` vs. `תְּלַאשָּׂר`), `37:18` (`הָאֲרָצוֹת` vs. `הַגּוֹיִם`), `37:20` (`2 Kgs 19:19` `אֱלֹהִים`), `37:21` (`2 Kgs 19:20` `שָׁמָעְתִּי`), `37:24` (`עֲבָדֶיךָ`/`מַלְאָכֶיךָ`, `מְרוֹם קִצּוֹ`/`מְלוֹן קִצֹּה`), `37:25` (`2 Kgs 19:24` `זָרִים`), `37:27` (`שְׁדֵמָה`/`שְׁדֵפָה`), `37:32` (`2 Kgs 19:31` Qere `צְבָאוֹת`), `37:36` (`2 Kgs 19:35` `וַיְהִי בַּלַּיְלָה הַהוּא`), `37:38` (`2 Kgs 19:37` Qere `בָּנָיו`), `38:21–22` transposition (`2 Kgs 20:7–8`), `39:1` (`מְרֹדַךְ` vs. `בְּרֹאדַךְ`), `39:2` (`וַיִּשְׂמַח` vs. `וַיִּשְׁמַע`, Ketiv `נכתה`/`נְכֹתֹה`), `39:5` (`צְבָאוֹת` absent in `2 Kgs 20:16`), and `39:8` (`2 Kgs 20:19` `הֲלוֹא אִם שָׁלוֹם וֶאֱמֶת`).
- **Ketiv/Qere (`Isa.xml`):**
  - `36:12`: Ketiv `חראי/הם` / Qere `צוֹאָתָם`; Ketiv `שיני/הם` / Qere `מֵימֵי רַגְלֵיהֶם`.
  - `37:30`: Ketiv `ו/אכול` / Qere `וְאִכְלוּ`.
  - `39:2`: Ketiv `נכת/ה` / Qere `נְכֹתוֹ`.
- **Hygiene & Charter Gates:** `0` straight ASCII quotes; `100%` balanced chapter-level curly quotes (`ch 36`: 10/10 DQ; `ch 37`: 9/9 DQ; `ch 38`: 9/9 DQ; `ch 39`: 7/7 DQ); `0` `[...]`, `behold`, `shall`, or contractions in `OLV`/`ODV`; `0` `LORD` in main tiers; `0` doubled words; `0` stray `*`/`_`; `0` ASCII `->`; `0` prohibited translation/lexicon references; `0` bare OXIA codepoints.

---

## 4. Final Verification Output

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ISA 36`: `([], [])` | `auditor_model=''`
  - `ISA 37`: `([], [])` | `auditor_model=''`
  - `ISA 38`: `([], [])` | `auditor_model=''`
  - `ISA 39`: `([], [])` | `auditor_model=''`
- **`verify_major_prophets.verify_book("ISA")` (filtered to `36–39`):**
  - **`0` warnings**
  - **`0` non-auditor errors**
  - `4` expected notices: `ISA 36: missing auditor_model`, `ISA 37: missing auditor_model`, `ISA 38: missing auditor_model`, `ISA 39: missing auditor_model`.
