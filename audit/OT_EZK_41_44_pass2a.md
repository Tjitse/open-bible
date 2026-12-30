# Pass 2A Fidelity & Apparatus Audit Report — Ezekiel (`EZK`) Chapters 41–44

- **Scope:** `EZK 41–44` (`4` chapters, `104` prose verses, `1,571` WLC/OSHB tokens)
- **Files Audited (edited in place, `"auditor_model": ""` preserved):**
  - `json/ot/EZK/ch_41.json` (`3` surgical edits)
  - `json/ot/EZK/ch_42.json` (`4` surgical edits)
  - `json/ot/EZK/ch_43.json` (`0` edits — clean pass)
  - `json/ot/EZK/ch_44.json` (`2` surgical edits)
- **Total Surgical Edits Applied:** **`9`** (all 100% source-verified)
- **Governance:** `CHARTER.md` (v2.0) & `data\ot\EZK\brief_EZK.md`
- **Primary Sources Verified Against:**
  - `sources/morphhb/wlc/Ezek.xml` + all `39` biblical WLC XML files (`VerseMap.xml` excluded; Qere-adjusted counts, zero K/Q double counts)
  - `data/ot/EZK/ch_41..44.json`
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`) & `LexicalIndex.xml`
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Eze.41–44`, `104` entries)
  - `sources/SR/SR.tsv` (`Rev 1:15` [`66001015`], `Rev 21:3` [`66021003`], `2 Cor 6:16` [`47006016`])

---

## 1. Quantitative & Lock Verification Summary

| Gate / Lock | Required | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `4` ch / `104` vv / `1,571` tok | `4` ch / `104` vv / `1,571` tok | PASS |
| Prose / Poetry Parity | `104` prose / `0` poetry / `0` `\n` | `104` prose / `0` poetry / `0` `\n` | PASS |
| `H3068` (`יְהוָה` / `יְהֹוָה`) | `13` | `13` (`41:22; 42:13; 43:4, 5, 24 [2]; 44:2 [2], 3, 4 [2], 5 [2]`) | PASS |
| `H3069` (`אֲדֹנָי יְהוִה` / `יְהֹוִה`) | `8` | `8` (`43:18, 19, 27; 44:6, 9, 12, 15, 27`; `43:27` holem `יְהֹוִה` noted) | PASS |
| `YHWH` / `Yahweh` Totals | `21 / 21 / 21` | `OAV: 21`, `OLV: 21`, `ODV: 21` | PASS |
| `H3069` Compound Locks | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `8 / 8 / 8` exact; `0` `LORD` / `0` `Lord GOD` | PASS |
| `H136` / `H430` | `8` / `2` (`43:2; 44:2`) | `8` / `2` | PASS |
| `בֶּן־אָדָם` (`4×`) | `son of man` (`OAV`/`OLV`) / `mortal` (`ODV`) | `4/4` (`43:7, 10, 18; 44:5`) | PASS |
| Masoretic *Ketiv/Qere* | `10v / 13p` | `10v / 13p` (`41:8, 15; 42:9 [2], 14, 16; 43:11 [2], 16, 26; 44:5, 24 [2]`) — primary tiers follow *Qere*; both K & Q cited verbatim | PASS |
| WLC *puncta extraordinaria* (`n="4"`) | `41:20` (`הַׄהֵׄיׄכָׄלׄ`) | Verified (`U+05C4` on all 6 letters; `n="4"`) and noted | PASS |
| WLC `n=` notes | `43:11, 15; 44:3, 24` | All verified: `43:11` (`n="q"`), `43:15` (`n="n"`, `n="q"`), `44:3` (`n="n"`, `n="q"` on `לֶאֱכָול` [qamets `U+05B8` + waw `U+05D5`]), `44:24` (`n="k"` — BHS reading sanitized) | PASS |
| WLC `x-paseq` & `x-pe`/`x-samekh` | Check all | All verified (`41:5,6,7,8,10,11,12,16[2],17,19; 42:10,13[2],15,20; 43:8,12` paseqs; `43:9, 27[2]` `x-samekh`; `44:14, 31` `x-pe`) | PASS |
| `44:19` MT Dittography | `אֶל־הֶחָצֵר הַחִיצוֹנָה` `2×` vs Swete `1×` | Verified verbatim in WLC & Swete `Eze.44:19` and noted | PASS |
| DSS / Qumran Bounds | Zero unverified citations | `0` DSS/Qumran references in `ch_41..44.json` | PASS |
| NFC / Bare `OXIA` | `0` non-NFC / `0` bare `OXIA` | `0` non-NFC / `0` bare `OXIA` across all 4 chapters | PASS |
| Typography & Register | `0` ASCII quotes, balanced curly, `0` `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` `shall`/`behold`/contractions in `OLV`/`ODV` | All PASS; multi-verse quotes balanced (`ch 41: “2/”2`, `ch 42: “1/”1`, `ch 43: “2/”2`, `ch 44: “2/”2 ‘1/’1`) | PASS |
| `auditor_model` | Keep `""` on all 4 chapters | `""` on `ch_41..44.json` | PASS |

---

## 2. Itemized Surgical Edits Applied (`9` Edits)

| # | Ref | Field | Issue Found | Before | After | Source Basis |
|---:|---|---|---|---|---|---|
| 1 | `EZK 41:15` | `dynamic` | Expanded 2 architectural zones (`וְהַהֵיכָל הַפְּנִימִי וְאֻלַמֵּי הֶחָצֵר`) into 3 (`main hall, the inner sanctuary, and the vestibules`). | `Inside the main hall, the inner sanctuary, and the vestibules facing the courtyard,` | `Inside the inner main hall and the vestibules facing the courtyard,` | WLC `Ezek.41:15` |
| 2 | `EZK 41:19` | `exegetical_note` | Frequency error: `H3715a` (`כְּפִיר`, ‘young lion’) occurs `31×` OT (not `32×`; the 32nd base `H3715` occurrence is `H3715b` `כְּפִירִים` ‘villages’ at `Neh 6:2`). | `כְּפִיר H3715a ‘young lion’, 32× OT / 7× EZK` | `כְּפִיר H3715a ‘young lion’, 31× OT / 7× EZK; base H3715 32× incl. Neh 6:2 H3715b ‘villages’` | All `39` biblical WLC XMLs |
| 3 | `EZK 41:21` | `exegetical_note` | Swete LXX quote spans verse boundary (`θυσιαστηρίου ξυλίνου` begins `Eze.41:22`). | `as Swete LXX construes it: κατὰ πρόσωπον…` | `as Swete LXX construes it across vv. 21–22a: κατὰ πρόσωπον…` | Swete `Eze.41:21–22` |
| 4 | `EZK 42:3` | `exegetical_note` | Strong’s sub-index inconsistency (`H862` vs `H862b` used in `41:15` and WLC `862 b`). | `(אַתִּיק H862, 5× OT / 5× EZK; …)` | `(אַתִּיק H862b, 5× OT / 5× EZK; …)` | WLC `862 b` & `41:15` |
| 5 | `EZK 42:5` | `exegetical_note` | Same Strong’s sub-index standardization (`H862` → `H862b`). | `(אַתִּיקִים H862)` | `(אַתִּיקִים H862b)` | WLC `862 b` & `41:15` |
| 6 | `EZK 42:10` | `literary` & `dynamic` | `At the start of` / `Where … began` followed LXX `ἐν ἀρχῇ` rather than MT `בְּרֹחַב גֶּדֶר` (‘in the width/thickness of the wall’). | `OLV`: `At the start of the courtyard wall toward the east…` / `ODV`: `Where the courtyard wall began on the east side…` | `OLV`: `Along the width of the courtyard wall toward the east…` / `ODV`: `Along the wide courtyard wall on the east side…` | WLC `Ezek.42:10` |
| 7 | `EZK 42:16` | `exegetical_note` | Inaccurate Swete LXX quote for `Eze.42:20`: `v. 20` reads genitive `πεντακοσίων πηχῶν`, not accusative `πήχεις πεντακοσίους` (which appears only in `v. 17`). | `explicitly specifies πήχεις πεντακοσίους (‘five hundred cubits’) in vv. 17 and 20` | `explicitly specifies ‘five hundred cubits’ in v. 17 (πήχεις πεντακοσίους) and v. 20 (πεντακοσίων πηχῶν)` | Swete `Eze.42:17, 20` |
| 8 | `EZK 44:12` | `exegetical_note` | Incomplete verse list for `H4383` (`8× EZK:` listed only the `6` `מִכְשׁוֹל עָוֺן` verses, omitting `3:20` and `21:20`). | `14× OT / 8× EZK: 7:19; 14:3, 4, 7; 18:30; 44:12` | `14× OT / 8× EZK; phrase מִכְשׁוֹל עָוֺן 6×: 7:19; 14:3, 4, 7; 18:30; 44:12, plus 3:20; 21:20` | WLC `Ezek.xml` |
| 9 | `EZK 44:24` | `exegetical_note` | Clean-room provenance fix: WLC `n="k"` states only `"We read one or more consonants in L differently from BHS."` without giving `וישפטהו`. | `WLC note n=k records that Codex Leningradensis reads ושפטהו against BHS וישפטהו` | `WLC note n=k notes that Codex Leningradensis differs consonantally from BHS here` | WLC `Ezek.44:24` (`n="k"`) |

---

## 3. Additional Source Verifications Confirmed Clean

### BDB Roman-Numeral Homonyms (`BrownDriverBriggs.xml` `mod=`)
Every `BDB` Roman-numeral citation across all 4 chapters (`אַיִל I/II`, `אַמָּה II`, `קִיר I`, `עֶלְיוֹן I`, `סַף II`, `כָּסָה I`, `מִדָּה I`, `עָב I`, `חָצֵר I`, `רִצְפָּה I`, `קָצֵר I`, `שָׁלַשׁ I`, `מוֹצָא I`, `גְּדֵרָה I`, `בֶּגֶד II`, `כָּלָה I`, `מֵאָה I`, `צָפוֹן I`, `כָּבוֹד II`, `רַב I`, `כְּבָר II`, `אֵצֶל I`, `אֵת II`, `אַף I`, `רֹאשׁ I`, `רֶבַע I`, `מַעֲלָה II`, `עֹלָה I`, `לֵוִי II`, `שָׂעִיר II`, `מֶלַח II`, `סָגַר I`, `נָשִׂיא I`, `חָלַל III`, `פָּרַר I`, `שׂוּם I`, `זֶבַח I`, `כָּהַן II`, `חֵלֶב I`, `פֶּרַע II`, `שָׁתָה I`, `טָמֵא I/II`, `חֵרֶם I/II`, `בְּרָכָה I`) matches `BrownDriverBriggs.xml` `mod=` exactly (`100%`).

### WLC Hapax & Frequency Audit (`39` Biblical XMLs, Qere-Adjusted, No K/Q Double Counts)
All `6` OT hapax legomena (`מוּסָב H4141`, `בִּנְיָה H1140`, `שָׁחִיף H7824`, `הָגִין H1903`, `הַרְאֵל H2025`, `יֶזַע H3154`) and all other checked counts (`41:1` `H352b 22/21`, `H168 345/1`; `41:8` `H4145 2×`; `41:12` `H1146 7×`; `41:15` `H862b 5×`; `41:25` `H5646 3×`; `42:4` `H4109 4×`; `42:10` `H1444 2×`; `43:3` `H3529 8×`; `43:10` `H8508 2×`; `43:11` `H6699 4×`, `H8498 2×`, `H4126 2×`; `43:13` `H2948 5/3`; `43:14` `H5835 9×`; `43:15` `H741 2×`; `43:19` `H6659 53/4`; `43:21` `H4662 4×`; `44:3` `H5387a 37 EZK`; `44:17` `H6593 16/4`; `44:18` `H4370 5×`; `44:20` `H6545 2×`, `H3697 2×`; `44:29` `H2764a 29/1`, `H2764b 4 EZK`; `44:30` `H6182 4×`, etc.) verified exact after edits #2 and #8.

### NT Citations (`sources/SR/SR.tsv`)
- **`43:2` → `Rev 1:15` (`66001015`):** `καὶ ἡ φωνὴ αὐτοῦ ὡς φωνὴ ὑδάτων πολλῶν` — exact verbatim match.
- **`43:7` → `Rev 21:3` (`66021003`):** `ἡ σκηνὴ τοῦ Θεοῦ μετὰ τῶν ἀνθρώπων, καὶ σκηνώσει μετʼ αὐτῶν` — exact match (`SR.tsv` `˚` nomina-sacra marker omitted cleanly).
- **`43:7` → `2 Cor 6:16` (`47006016`):** `Ἐνοικήσω ἐν αὐτοῖς` — exact verbatim match.

### Swete LXX CSV Minor Note
- In `Eze.43:24`, Swete CSV prints `ἃλα` (digitization typo for `ἅλα`); `ch_43.json` rightly cites standard `ἅλα`. Grave accents in running CSV text (`αἰλὰμ`, `ἀνατολὰς`, `Σαδδοὺκ`, `ἁριὴλ`/`ἀριὴλ`, `θυρωροὶ`, `λαὸν`) are properly normalized to citation acute accents in `exegetical_note` (`0` bare `OXIA`, `100%` NFC).

---

## 4. Post-Edit Validator Outputs

### `python pipeline\verify_major_prophets.py EZK` (filtered to `41–44`)
```text
Divine Name tokens: H3068=217, H3069=217, H3050=0 | OAV YHWH=434, OLV Yahweh=434, ODV Yahweh=434
Poetry: 110 | Sheol: 5/5 | K/Q noted: 99/99 (134 pairs)
  [ERR] EZK 41: missing auditor_model
  [ERR] EZK 42: missing auditor_model
  [ERR] EZK 43: missing auditor_model
  [ERR] EZK 44: missing auditor_model
```
*(ONLY the `4` expected `missing auditor_model` notices; `0` other errors or warnings across `EZK 41–44`.)*

### `export_bible.audit_ot_chapter("EZK", ch, src, tr)`
```text
EZK 41: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0
EZK 42: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0
EZK 43: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0
EZK 44: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0
```

**Verdict:** `EZK 41–44` passes **Pass 2A Fidelity & Apparatus Audit** cleanly and is ready for Pass 2B blind back-translation / editorial sign-off (do NOT stamp `auditor_model` until Pass 2B completes).
