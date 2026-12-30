# Pass 2A Exegetical, Morphological, Lexical & Apparatus Audit — Psalms 42–48 (`B8`)

- **Scope:** `translations/ot/PSA/ch_42.json` through `ch_48.json` (`7` chapters, `99` MT verses, `837` non-Ketiv WLC tokens — **Book II & Elohistic Psalter Begin!**)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Primary Sources Verified Directly:** `sources/morphhb/wlc/Ps.xml` (plus all `40` WLC XML files for corpus counts, strictly excluding `x-ketiv`), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/HebrewLexicon/HebrewStrong.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**`Swete Psa 41–47` = `MT 42–48`**, bypassing corrupted JSON `lxx_text`), `sources/SR/SR.tsv`
- **`auditor_model`:** Preserved untouched (`""`) across all `7` chapters (reserved for Pass 3)

---

## 1. Hard Locks & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `7` ch / `99` vv (`42`: 12, `43`: 5, `44`: 27, `45`: 18, `46`: 12, `47`: 10, `48`: 15) | `7` ch / `99` vv | PASS |
| Tokens | `837` WLC tokens | `42`: 132; `43`: 59; `44`: 198; `45`: 160; `46`: 100; `47`: 77; `48`: 111 → **`837 / 837`** | PASS |
| Prose / Poetry | `6` prose (`42:1, 44:1, 45:1, 46:1, 47:1, 48:1`) / `93` poetic (`43` Cat C) | `6` prose (`is_poetry: false`, `0` `\n`) / `93` poetic (exact `OAV == OLV == ODV >= 2` `\n` parity) | PASS |
| Elohistic Psalter `H430` | Kept as `God` | `49` tokens (`42`: 10, `43`: 7, `44`: 5, `45`: 4, `46`: 7, `47`: 8, `48`: 8), all rendered `God` | PASS |
| `H3068` (`יְהוָה`) | `8` (`42`: 1, `46`: 3, `47`: 2, `48`: 2) | `OAV: 8 YHWH`, `OLV: 8 Yahweh`, `ODV: 8 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` / `Sheol` | `0` / `0` / `0` | `0` / `0` / `0` (`H136 = 1` at `44:24`, `H410 = 5`, `H433 = 0`) | PASS |
| `H5542` (*Selah*) | `6` (`44:9; 46:4, 8, 12; 47:5; 48:9`) | **`6/6`** on dedicated `\nSelah` lines across all `3` tiers | PASS |
| Ketiv/Qere | `1/1` (`42:9` [`42:8`]: `שירה`/`שִׁירוֹ`) | *Qere* in main tiers; both *Ketiv* `שירה` and *Qere* `שִׁירוֹ` verbatim in `exegetical_note` | PASS |
| Messianic Crux (`45:7–8` [`45:6–7`]) | Vocative `Your throne, O God, is forever and ever` across all `3` tiers | Confirmed verbatim across `OAV`/`OLV`/`ODV`, with `Heb 1:8–9` (`SR.tsv`) and alternative predicate/subject construals accurately documented | PASS |
| `Sp2fs` Pronoun Trap | `45:11–13` (`6×` genuine `2fs`) vs `45:15` (false `Sp2fs` pausal `2ms` addressing the king) | `7/7` `Sp2fs` tags verified (`45:11` `3×`, `45:12` `2×`, `45:13` `1×` genuine bride; `45:15` `לָךְ` pausal `2ms` king) — all accurately translated & explained | PASS |
| Lexical Traps | `44:20` `תַּנִּים` (`H8577a`) = `jackals`; `H2617 חֶסֶד` = `steadfast love` | `44:20` = `jackals` across all `3` tiers (`NOT` sea monsters); `H2617` (`3×`: `42:9; 44:27; 48:10`) = `steadfast love` (`OAV`/`OLV`) / `unfailing love` (`ODV`) | PASS |
| `x-paseq` Citations | All `31` WLC `x-paseq` markers across `26` vv | **`26/26` vv (`31/31` markers)** noted in `exegetical_note` | PASS |
| WLC Non-KJV `<note>` Markers | `4` markers (`42:9` K/Q, `44:9` `n="1"`, `45:16` `n="c"`, `46:7` `n="c"`) | **`4/4`** accurately documented in `exegetical_note` | PASS |
| Swete LXX (`Psa 41–47`) | Direct CSV check (`MT ch - 1`), **`MT 44:8` = `Swete 43:8` blank**, NFC Greek, `0` bare OXIA | **`98/98`** populated Greek quotations match verbatim (`43:1` inline verified exact); **`MT 44:8` = `Swete 43:8` confirmed `''`** (one of exactly `7` empty Swete `Psa` rows); `0` bare OXIA, `100%` NFC | PASS |
| `SR.tsv` NT Citations | `Matt 26:38`, `Mark 14:34`, `John 12:27` (`42:6`), `Rom 8:36` (`44:23`), `Mark 4:38` (`44:24`), `Heb 1:8–9` (`45:7–8`), `Rev 22:1–2` (`46:5`), `Eph 4:8–10` (`47:6`), `1 Cor 14:15` (`47:8`), `Matt 5:35` (`48:3`) | All quoted Greek strings (`Rom 8:36`, `Heb 1:8–9`, `Matt 5:35`) match `SR.tsv` verbatim (nomina sacra `˚` omitted cleanly) | PASS |
| `BDB` Homonyms (`mod=`) | All Roman-numeral homonym citations verified against `BrownDriverBriggs.xml` | **`100%` exact** (`גִּיל I/II`, `רָעַע I/II`, `צַר III`, `הָלַל II`, `מֵן I`, `חָלָה I/II`, `חָמַר I`, `דָּמָה I`, plus `תַּן` vs `תַּנִּין` & `דָּבַר` Hiphil) | PASS |
| Corpus Counts, Strong's & Hapaxes | All `40` WLC XML files (non-Ketiv, zero K/Q double counts) & `HebrewStrong.xml` | All hapaxes and counts verified exact; **`3` Strong's precision refinements** applied (`45:10`, `46:1`, `46:9`) | PASS (after edit) |
| DSS Bounds | No unverified Qumran fragment citations | **`0`** unverified DSS citations across all `99` verses | PASS |
| Formatting Gates | Balanced curly quotes, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions, `0` `leprosy` | **`0`** violations across all `99` verses | PASS |

---

## 2. Spot-Check Highlights & Source Observations

- **Verified Genuine `LXX-B` Blank & Editorial Marks:** Direct enumeration of all `2,534` rows of `sources/LXX-Swete-1930/00-Swete_versification.csv` confirms exactly **`7`** empty `LXX-B` verses across `Psa 1–150` (`Swete 43:8, 54:6, 63:3, 115:5, 117:4, 118:51, 135:23` = `MT 44:8, 55:6, 64:3, 116:14, 118:4, 119:51, 136:23`), confirming `44:8`’s apparatus note verbatim. Upstream Swete CSV editorial marks `⸆` (`42:6`) and `⸂⸆⸃` (`44:3`) are cleanly omitted in prose quotation (matching B6).
- **Verified Swete Divergences in B8:** `43:1` (`Swete 42:1`) adds `Ψαλμὸς τῷ Δαυείδ.` (matched verbatim inline); `46:12` (`Swete 45:12`) omits closing `διάψαλμα`; `48:15` (`Swete 47:15`) terminates at `εἰς τὸν αἰῶνα τοῦ αἰῶνος.` and omits colon 2 entirely.
- **OSHB Morphological Traps Verified Against `Ps.xml`:**
  - `44:15`: `<w lemma="3816" morph="HTn">בַּל</w><seg type="x-maqqef">־</seg><w lemma="3816" morph="HNcmpa">אֻמִּֽים</w>` — mis-tagged `HTn`, accurately flagged in `exegetical_note`.
  - `45:4`: `<w lemma="c/1926" morph="HC/Ncmsc/Sp2mp">וַ/הֲדָרֶֽ/ךָ</w>` — typographical `Sp2mp` tag for pausal `2ms`, accurately flagged in `exegetical_note`.
  - `48:15`: `<w lemma="5921 a" morph="HR">עַל</w><seg type="x-maqqef">־</seg><w lemma="4192" morph="HVqc">מֽוּת</w>` — exact match to `H5921 + H4192` cited in `exegetical_note`.
- **Non-Ketiv Corpus Count Verification (`40` WLC XML files):**
  - `H4905` (`13×`), `H6165` (`3×`: `42:2` `2×`, `Joel 1:20`), `H5519` (`1×`), `H1718` (`2×`: `42:5`, `Isa 38:15`), `H6794` (`2×`: `42:8`, `2 Sam 5:8`), `H7524` (`2×`: `42:11`, `Ezek 21:27`), `H4493` (`1×`), `H8587` (`3×`: `44:22`, `Job 11:6; 28:11`), `H7370` (`1×`), `H3302` Pealal (`1×` `HVjp2ms` at `45:3`), `H7102` (`1×`), `H4482` (`2×`: `45:9; 150:4`), `H7694` (`2×`: `45:10; Neh 2:6` vs Aram. `H7695` `3×`: `Dan 5:2, 3, 23`), `H5961` (`2×`: `46:1; 1 Chr 15:20`), `H4659b` (`2×`: `46:9; 66:5` vs `H4659a` `1×`: `Prov 8:22`), `H1696` Hiphil (`2×`: `47:4; 18:48`), `H5131` (`1×`), `H6448` (`1×`), `H8577a` (`12×` *jackals*) vs `H8577b` (`14×` *sea monster*).
  - Korahite collection (`H7141` in `v.1`): `[42, 44, 45, 46, 47, 48, 49, 84, 85, 87, 88]` — exact match to `42:1`.
  - MT cross-references verified exact: `Jonah 2:4`, `Isa 9:5`, `Ps 18:48`, `Joel 4:18`, `1 Kgs 22:49`, `Ps 65:6`.
- **Word-by-Word Poetic & Fidelity Review (`99` vv):** All `99` verses reviewed side-by-side against WLC Hebrew across `OAV`/`OLV`/`ODV`. Zero commercial translation echoes detected. Three genuine `ODV` fidelity drifts corrected below (`45:13`, `48:3`, `48:15`).

---

## 3. Exact Surgical Edits Applied (`6` Replacements across `3` Files)

1. **`ch_45.json` — `PSA 45:10` (`exegetical_note`):**
   - `rare Akkadian loanword שֵׁגָל (‘queen consort,’ H7694, occurring elsewhere only in Neh 2:6 and Aramaic Dan 5:2, 3, 23)` → `rare Akkadian loanword שֵׁגָל (‘queen consort,’ Hebrew H7694, occurring only here and Neh 2:6; Aramaic cognate H7695 in Dan 5:2, 3, 23)` *(separates Hebrew `H7694` `2×` from Aramaic `H7695` `3×`)*
2. **`ch_45.json` — `PSA 45:13` (`dynamic`):**
   - `the wealthiest among the nations will seek your favor.` → `the wealthiest among the people will seek your favor.` *(MT reads singular `עֲשִׁירֵי עָם`, ‘the rich ones of the people’, matching `OAV`, `OLV`, and Swete `44:13` `τοῦ λαοῦ`)*
3. **`ch_46.json` — `PSA 46:1` (`exegetical_note`):**
   - `Musical rubric עַל־עֲלָמוֹת (‘according to Alamoth,’ plural of עַלְמָה ‘young woman,’ H5961; cf. 1 Chr 15:20 of harps pitched high or soprano voices)` → `Musical rubric עַל־עֲלָמוֹת (‘according to Alamoth,’ H5961, 2× OT: here and 1 Chr 15:20; plural of עַלְמָה ‘young woman,’ H5959, likely referring to high-pitched harps or soprano voices)` *(distinguishes `H5961` musical term from singular `H5959` `עַלְמָה`)*
4. **`ch_46.json` — `PSA 46:9` (`exegetical_note`):**
   - `rare feminine plural מִפְעֲלוֹת יְהוָה (‘the deeds/exploits of Yahweh,’ H4659, occurring only here and Ps 66:5)` → `rare feminine plural מִפְעֲלוֹת יְהוָה (‘the deeds/exploits of Yahweh,’ H4659b, occurring only here and Ps 66:5; distinct from masculine H4659a in Prov 8:22)` *(aligns with exact WLC/OSHB `H4659a`/`H4659b` split)*
5. **`ch_48.json` — `PSA 48:3` (`dynamic`):**
   - `is Mount Zion, rising like the fabled peaks of Zaphon,` → `is Mount Zion, in the far northern heights of Zaphon,` *(removes ungrounded modern gloss ‘fabled’ absent from MT `יַרְכְּתֵי צָפוֹן`)*
6. **`ch_48.json` — `PSA 48:15` (`dynamic`):**
   - `he himself will guide us all the way to death and beyond!` → `he himself will guide us all the way to death!` *(removes unsupported expansion ‘and beyond’ absent from MT `הוּא יְנַהֲגֵנוּ עַל־מוּת`; alternative vocalization `עַלְמוּת`/`עוֹלָמוֹת` remains documented in `exegetical_note`)*

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(42, 49))`:**
  `{'book': 'PSA', 'chapters': 7, 'verses': 99, 'issues': ['PSA 42: missing auditor_model', 'PSA 43: missing auditor_model', 'PSA 44: missing auditor_model', 'PSA 45: missing auditor_model', 'PSA 46: missing auditor_model', 'PSA 47: missing auditor_model', 'PSA 48: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 8, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 8, 'olv_yahweh': 8, 'odv_yahweh': 8, 'poetry': 93, 'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 42`: `auditor_model=''`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 43`: `auditor_model=''`, `vv=5`, `errs=[]`, `warns=[]`
  - `PSA 44`: `auditor_model=''`, `vv=27`, `errs=[]`, `warns=[]`
  - `PSA 45`: `auditor_model=''`, `vv=18`, `errs=[]`, `warns=[]`
  - `PSA 46`: `auditor_model=''`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 47`: `auditor_model=''`, `vv=10`, `errs=[]`, `warns=[]`
  - `PSA 48`: `auditor_model=''`, `vv=15`, `errs=[]`, `warns=[]`
- **Result:** `0` errors, `0` warnings (`7` expected `missing auditor_model` notices). Ready for Pass 2B / Pass 3.
