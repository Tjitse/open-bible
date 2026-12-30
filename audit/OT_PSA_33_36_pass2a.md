# Pass 2A Exegetical, Morphological, Lexical & Apparatus Audit — Psalms 33–36 (`B6`)

- **Scope:** `translations/ot/PSA/ch_33.json` through `ch_36.json` (`4` chapters, `86` MT verses, `655` non-Ketiv WLC tokens / `655` total `<w>` tags)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Primary Sources Verified Directly:** `sources/morphhb/wlc/Ps.xml` (plus all `40` WLC XML files for corpus counts, excluding `x-ketiv`), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**`Swete Psa 32–35` = `MT 33–36`**, bypassing corrupted JSON `lxx_text`), `sources/SR/SR.tsv`
- **`auditor_model`:** Preserved untouched (`""`) across all `4` chapters (reserved for Pass 3)

---

## 1. Hard Locks & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `86` vv (`33`: 22, `34`: 23, `35`: 28, `36`: 13) | `4` ch / `86` vv | PASS |
| Tokens | `655` WLC tokens (`0` `x-ketiv`) | `33`: 161; `34`: 165; `35`: 229; `36`: 100 → **`655 / 655`** | PASS |
| Prose / Poetry | `2` prose (`34:1, 36:1`) / `84` poetic (`33` Cat C; `35:1` Cat B inline heading + poetry) | `2` prose (`is_poetry: false`, `0` `\n`) / `84` poetic (exact `OAV == OLV == ODV >= 2` `\n` parity) | PASS |
| `H3068` (`יְהוָה`) | `40` (`33`: 13; `34`: 16; `35`: 8; `36`: 3 incl. `1×` in `36:1` heading) | `OAV: 40 YHWH`, `OLV: 40 Yahweh`, `ODV: 40 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` / `Sheol` / `Selah` / `K/Q` | `0` / `0` / `0` / `0` / `0` | `0` / `0` / `0` / `0` / `0` | PASS |
| `H136` (`אֲדֹנָי`) | `3` (`35:17, 22, 23`) | `3/3` accurately rendered and noted | PASS |
| Gender / Pronoun Checks | `33:22` false `Sp2fs` (`לָךְ`, pausal `2ms`); `35:3` genuine `2fs` (`יְשֻׁעָתֵךְ`, addressing `נַפְשִׁי`) | Both accurately translated and explained in `exegetical_note` | PASS |
| `Ps 34` Acrostic | `א–ת` (`vv. 2–22`, omitting `ו`) + extra `פ` coda (`34:23`) | Confirmed letter-by-letter against WLC `ch_34.json` (`א` `34:2` through `ת` `34:22`, no `ו` verse, extra `פּוֹדֶה` at `34:23`) | PASS |
| `x-paseq` Citations | All `9` WLC `x-paseq` markers across `9` vv (`33:12; 35:1, 10, 13, 21, 26; 36:1, 5, 7`) | **`9/9` noted verbatim** in `exegetical_note` | PASS |
| WLC `<note>` Markers | `1` non-KJV note (`33:3`, `n="c"` accent difference between L and BHS) | Accurately noted in `33:3` `exegetical_note` | PASS |
| Swete LXX (`Psa 32–35`) | Direct CSV check (`Swete ch = MT ch - 1`), NFC Greek, `0` bare OXIA | All `86/86` Greek quotations verified verbatim (`0` bare OXIA, `100%` NFC; see §2 note on `⸆` editorial daggers in `35:1, 3, 6`) | PASS |
| `SR.tsv` NT Citations | `1 Pet 2:3` (`34:9`), `1 Pet 3:10–12` (`34:13–17`), `John 19:36` (`34:21`), `John 15:25` (`35:19`), `John 20:28` (`35:23`), `Rom 3:18` (`36:2`) | All verified word-for-word against `SR.tsv` | PASS |
| `BDB` Homonyms (`mod=`) | All `23` unique `BDB` Roman-numeral homonym citations | **`23/23` exact** (`נֵבֶל II`, `חֶסֶד I`, `גּוּר III`, `כֹּחַ II`, `שָׁנָה I`, `הָלַל II`, `עָנָה I`, `נָהַר II`, `חָפֵר II`, `חָפַר I`, `חָלַץ I`, `דַּכָּא I`, `לָחַם I`, `צִנָּה III`, `סָגַר I`, `עָנָה III`, `דָּמַם I`, `חָרֵשׁ II`, `נָצַח I`, `חָלַק II`, `מָאַס I`, `עֵדֶן I`, plus `רָנַן`/`רוּן`/`נֵכֶה` entries) | PASS |
| Corpus Counts & Hapaxes | All `40` WLC XML files (non-Ketiv, zero K/Q double counts) | **`9` inaccuracies corrected below** (`33:5, 33:10 [2×], 33:16, 33:18, 34:5, 35:8, 35:15, 36:12`); all remaining claims verified exact | PASS (after edit) |
| DSS Bounds | No unverified Qumran fragment citations | Zero unverified DSS citations | PASS |
| Formatting Gates | Balanced curly quotes, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions, `0` `leprosy` | `0` violations across all `86` verses | PASS |

---

## 2. Spot-Check Highlights & Source Observations

- **Swete CSV Editorial Daggers (`35:1, 35:3, 35:6`):** Upstream digitized `sources/LXX-Swete-1930/01-Swete_word_with_punctuations.csv` contains bare editorial marks `⸆` (`35:1` after `ἀδικοῦντάς`, `35:6` after `καταδιώκων`) and `⸂⸆⸃` (`35:3` initial). Cleanly omitted in prose quotation (consistent with `PSA 21:14` and `PSA 31:2`).
- **Book I Untitled Psalms (`33:1`) & Superscriptional `עֶבֶד־יְהוָה` (`36:1`):** Verified directly against all `150` `v.1` verses of `Ps.xml`: Book I contains strictly `4` untitled psalms (`1, 2, 10, 33`), and strictly `2` superscriptions apply `עֶבֶד־יְהוָה` to David (`18:1` and `36:1`). Also confirmed `Swete 17:1` prints `παιδὶ` while `Swete 35:1` prints `δούλῳ`.
- **Ketiv-Excluded Corpus Count Audit:** Several inherited counts in the notes reflected `x-ketiv` double-counts across the `40` WLC XML files (`H2617a` `+4` Ketiv: `Lam 3:32; Neh 9:17; Ps 59:11; 106:45`; `H5106` `+1`: `Num 32:7`; `H3581b` `+1`: `Ps 102:24`; `H3176` `+1`: `1 Sam 13:8`; `H5110` `+1`: `Ps 11:1`). Additionally, three specific verse citations in rare-word lists were mis-referenced (`Isa 24:19` [`H6565b`] instead of `Ezek 17:19` [`H6331`]; `Isa 66:4` [`H4035`] instead of `Prov 10:24` [`H4034`]; `Job 18:12` [`H6763`] instead of `Jer 20:10` [`H6761`]), and `35:8` cited the combined `H7722` total (`12×`) rather than `H7722b` (`11×`). All corrected below.
- **Orthography & Accents:** Verified `35:22` Codex L `אֲל־תִּרְחַק` (`hatef-patah`), `36:6` unassimilated `בְּהַשָּׁמַיִם`, `36:13` `דֹּחוּ` (`H1760a` sole Pual in OT: `N=4, q=5, P=1`), and all `ole-weyored` (`U+05AB`) / `athnach` (`U+0591`) claims (`35:8, 10, 15, 17, 21, 26, 27; 36:5, 7`).
- **Word-by-Word Poetic Audit (`86` vv):** All `86` verses reviewed side-by-side against WLC Hebrew across `OAV`/`OLV`/`ODV`. Prose superscriptions (`34:1, 36:1`) are cleanly untagged (`is_poetry: false`, `0` `\n`); Cat B `35:1` holds `Of David.` / `By David.` on Line 1 with balanced poetic bicolon below. `36:2` faithfully follows MT `1cs` `לִבִּי` (`within my heart`) while noting `Swete 35:2` `ἐν ἑαυτῷ` (`לִבּוֹ`). Zero commercial translation echoes detected.

---

## 3. Exact Surgical Edits Applied (`11` Replacements across `4` Files)

1. **`ch_33.json` — `PSA 33:1` (`exegetical_note`):**
   - `EV 33:1–22 1:1;` → `EV 33:1–22, 1:1;` *(punctuation consistency with B5)*
2. **`ch_33.json` — `PSA 33:5` (`exegetical_note`):**
   - `H2617a, 245× OT,` → `H2617a, 241× OT,` *(non-Ketiv WLC count across 40 XML files)*
3. **`ch_33.json` — `PSA 33:10` (`exegetical_note`, 2 edits):**
   - `H6331, 3× OT: here, Ps 89:34, and Isa 24:19)` → `H6331, 3× OT: here, Ps 89:34, and Ezek 17:19)` *(`Isa 24:19` is `H6565b` `פָּרַר`)*
   - `H5106, 8× OT)` → `H5106, 7× OT)` *(non-Ketiv WLC count; excludes `Num 32:7` `x-ketiv`)*
4. **`ch_33.json` — `PSA 33:16` (`exegetical_note`):**
   - `H3581b, 125× OT,` → `H3581b, 124× OT,` *(non-Ketiv WLC count; excludes `Ps 102:24` `x-ketiv`)*
5. **`ch_33.json` — `PSA 33:18` (`exegetical_note`):**
   - `H3176, 41× OT, 19× in Psalms,` → `H3176, 39× OT, 19× in Psalms,` *(non-Ketiv WLC count; `40×` incl. `1 Sam 13:8` `x-ketiv`)*
6. **`ch_34.json` — `PSA 34:5` (`exegetical_note`):**
   - `occurring only 2× OT: here and Isa 66:4)` → `occurring only 2× OT: here and Prov 10:24)` *(`Isa 66:4` is `H4035` `מְגוּרָה`, not `H4034`)*
7. **`ch_35.json` — `PSA 35:1` (`exegetical_note`):**
   - `EV 35:1–28 1:1,` → `EV 35:1–28, 1:1,` *(punctuation consistency with B5)*
8. **`ch_35.json` — `PSA 35:8` (`exegetical_note`):**
   - `H7722b, 12× OT;` → `H7722b, 11× OT;` *(separates `H7722b` `11×` from `H7722a` `1×` at `v. 17`)*
9. **`ch_35.json` — `PSA 35:15` (`exegetical_note`):**
   - `3× OT: here, Ps 38:18, and Job 18:12,` → `3× OT: here, Ps 38:18, and Jer 20:10,` *(`Job 18:12` is tagged `H6763` in OSHB/WLC)*
10. **`ch_36.json` — `PSA 36:12` (`exegetical_note`):**
    - `H5110, 24× OT;` → `H5110, 23× OT;` *(non-Ketiv WLC count; excludes `Ps 11:1` `x-ketiv`)*

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(33, 37))`:**
  `{'book': 'PSA', 'chapters': 4, 'verses': 86, 'issues': ['PSA 33: missing auditor_model', 'PSA 34: missing auditor_model', 'PSA 35: missing auditor_model', 'PSA 36: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 40, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 40, 'olv_yahweh': 40, 'odv_yahweh': 40, 'poetry': 84, 'sheol_ok': 0, 'kq_ok': 0, 'kq_total': 0, 'kq_pairs': 0, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 33`: `auditor_model=''`, `vv=22`, `errs=[]`, `warns=[]`
  - `PSA 34`: `auditor_model=''`, `vv=23`, `errs=[]`, `warns=[]`
  - `PSA 35`: `auditor_model=''`, `vv=28`, `errs=[]`, `warns=[]`
  - `PSA 36`: `auditor_model=''`, `vv=13`, `errs=[]`, `warns=[]`
- **Result:** `0` errors, `0` warnings (`4` expected `missing auditor_model` notices). Ready for Pass 2B / Pass 3.
