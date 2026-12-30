# Pass 2A Exegetical, Morphological, Lexical & Apparatus Audit — Psalms 21–25 (`B4`)

- **Scope:** `translations/ot/PSA/ch_21.json` through `ch_25.json` (`5` chapters, `84` MT verses, `660` non-Ketiv tokens / `662` total WLC XML `<w>` tokens incl. `2` `x-ketiv`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Primary Sources Verified Directly:** `sources/morphhb/wlc/Ps.xml` (plus all `40` WLC XML files for corpus counts, deduplicating `x-ketiv`), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**`Swete Psa 20–24` = `MT 21–25`**, bypassing corrupted JSON `lxx_text`), `sources/SR/SR.tsv`
- **`auditor_model`:** Preserved untouched (`""`) across all `5` chapters (reserved for Pass 3)

---

## 1. Hard Locks & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `5` ch / `84` vv (`21:14`, `22:32`, `23:6`, `24:10`, `25:22`) | `5` ch / `84` vv | PASS |
| Tokens | `662` (WLC `<w>` incl. `2` `x-ketiv`) | `662` all / `660` non-Ketiv | PASS |
| Prose / Poetry | `2` prose (`21:1, 22:1`) / `82` poetic (incl. Cat. B `23:1, 24:1, 25:1`) | `2` prose (`0` `\n`) / `82` poetic (exact `OAV == OLV == ODV >= 2` `\n` parity) | PASS |
| `H3068` (`יְהוָה`) | `28` (`21`: 4; `22`: 6; `23`: 2; `24`: 6; `25`: 10) | `OAV: 28 YHWH`, `OLV: 28 Yahweh`, `ODV: 28 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` / `Sheol` | `0` / `0` / `0` | `0` / `0` / `0` | PASS |
| `H5542` (*Selah*) | `3` (`21:3, 24:6, 24:10`) | `3/3` (dedicated line `\nSelah` across all 3 tiers; `#10, #11, #12` of `71` in `Ps.xml`) | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`21:2` `יגיל`/`יָּגֶל` [WLC `n="q"`]; `24:6` `דרשו`/`דֹּרְשָׁיו`) | `2/2` Qere in tiers, both K & Q cited verbatim in `exegetical_note` | PASS |
| `x-paseq` Citations | All WLC `x-paseq` markers | `14` WLC `x-paseq` markers across `14` vv — **100% matched** (`21:5, 10; 22:16, 24, 27, 28, 30; 23:5, 6; 24:4, 7, 9; 25:5, 7`) | PASS |
| Swete LXX (`Psa 20–24`) | Direct CSV check (`Swete ch = MT ch - 1`) | All Greek quotes verified against CSV (`NFC`, `0` bare `OXIA`, exact punctuation except minor trailing `·`/`,`, empty `⸂⸆⸃` omitted at `21:14`) | PASS |
| `SR.tsv` NT Quotes | `Matt 27:35, 39, 43, 46`, `Mark 15:24, 29, 34`, `Luke 23:34`, `John 19:24`, `1 Cor 10:26`, `Heb 2:12` | All `11` verified word-for-word (`22:1` note clarified for `Heb 2:12`) | PASS |
| `BDB` Homonyms (`mod=`) | All `22` `BDB <heb> [I/II/III]` citations | `18/22` exact; **`4` fixed below** (`22:16` `כֹּחַ II`, `22:19` `חָלַק I`, `25:8 & 25:12` `יָרָה` [no `III`]) | PASS (after edit) |
| Corpus Counts & Hapaxes | All `40` WLC XML files (no K/Q double count) | `H782, H360, H6039` = `1× OT`; `H7310` = `2× OT`; `H1747` = `4× OT` (all Psalms); `H4455 b` = `1× OT` (vs `7×` `H4455 a`); `H2302` = `3× OT` (sole Piel); `H5545` = `46× OT` (all God); **`2` fixed below** (`22:16` `H8239`, `24:8` `H5808` vs `H5807`) | PASS (after edit) |
| `22:17` Crux & DSS Bound | MT `כָּאֲרִי` (`OAV`), `they have pierced` (`OLV`/`ODV`), `5/6ḤevPs` ONLY | `OAV`: `like a lion [they are at] my hands and my feet`; `OLV`/`ODV`: `they have pierced my hands and my feet`; note cites `5/6ḤevPs` (`XḤev/Se 4`) `כארו` & `Swete 21:17` `ὤρυξαν`, explicitly noting `4QPsᶠ` breaks off and `1QPs` is not extant | PASS |
| `25:20` False `Sp2fs` | Pausal `2ms` (`בָךְ`) | Rendered masculine `you` across all 3 tiers; explained in `exegetical_note` | PASS |
| `23:4` `צַלְמָוֶת` | *ṣalmût* vs folk-etymological *ṣēl-māwet* | Both thoroughly documented in `exegetical_note` | PASS |
| `25` Acrostic | Double *aleph* (`vv.1–2`), omitted *waw*, omitted *qoph*/double *resh* (`vv.18–19`), extra *pe* (`v.22`) | 100% verified against `Ps.xml` and documented accurately across `vv.1–22` | PASS |
| Cross-References | All `32` MT OT cross-references checked against WLC XML | `32 / 32` verified exact MT versification and lexical match | PASS |
| Formatting Gates | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` `ODV` `shall`/contractions, `0` doubled words, `0` `leprosy` | `0` violations across all `84` verses (note `22:22, 23; 25:9, 14, 17` slightly exceed 3.0 `odv/tok` only due to terse `5–6`-token poetic verses) | PASS |

---

## 2. Spot-Check Highlights (Key Cruces & Variants)

- **`21:2` K/Q (`n="q"`):** Verified WLC `Ps.xml` carries `x-ketiv` `יגיל` + `variant` `יָּגֶל` + `<note n="q">` (*agree with L against BHS*). Primary tiers follow Qere; note cites both verbatim.
- **`22:17` [`22:16`] Crux:** `Ps.xml` tags `כָּאֲרִי` under `k/3738 a` (`כָּרָה`); note transparently documents MT consonantal `כְּ + אֲרִי` (`H738`), `5/6ḤevPs` (`XḤev/Se 4`) `כארו` (`כּוּר`/`כָּרָה` `H3738`), and `Swete 21:17` `ὤρυξαν χεῖράς μου καὶ πόδας` (strict DSS bound honored).
- **`22:19` / `John 19:24`:** `Swete 21:19` (`διεμερίσαντο τὰ ἱμάτιά μου ἑαυτοῖς, καὶ ἐπὶ τὸν ἱματισμόν μου ἔβαλον κλῆρον.`) matches `SR.tsv` `John 19:24` verbatim (capitalized initial `Δ`).
- **`22:30` (`n="1"` + dagesh in waw):** Confirmed `Ps.xml` has `וַ/יִּֽשְׁתַּחֲוּ֨וּ` with `x-paseq` and `<note n="1">`.
- **`23:6` (`וְשַׁבְתִּי`):** `Ps.xml` tags `c/3427` (`יָשַׁב`); note accurately distinguishes MT vocalization `wĕšabtî` (formally Qal weqatal 1cs of `שׁוּב`, `H7725`) from `Swete 22:6` `καὶ τὸ κατοικεῖν με` (`יָשַׁב`, `H3427`).
- **`24:4` (`נַפְשִׁי` vs `נַפְשׁוֹ`):** Confirmed `Ps.xml` prints `1cs` `נַפְשִׁי` (`HNcbsc/Sp1cs`, no `x-ketiv` tag) — `OAV` stays transparent (`my soul [or: his soul]`).
- **`24:6` K/Q:** Ketiv `דרש/ו` (`HVqrmsc/Sp3ms`) vs. Qere `דֹּרְשָׁיו`; tiers follow Qere; note cites both verbatim.
- **`25:22` (`n="1"`):** Confirmed `Ps.xml` carries `<note n="1">` on the extra *pe* coda (`פְּדֵה אֱלֹהִים`).

---

## 3. Exact Surgical Edits Applied (`7` Replacements across `3` Files)

1. **`ch_22.json` — `PSA 22:1` (`exegetical_note`):**
   - **Before:** `and major New Testament Passion citations (vv. 2, 8–9, 19, 23).`
   - **After:** `and major New Testament citations (vv. 2, 8–9, 19 in the Passion narratives; v. 23 in Heb 2:12).`
   - **Basis:** Precision fix — `Heb 2:12` is not a Passion narrative citation.

2. **`ch_22.json` — `PSA 22:16` (`exegetical_note`):**
   - **Before:** `כֹּחִי (BDB כֹּחַ I, ‘strength, vigor,’ H3581, matching Swete ἡ ἰσχύς μου)`
   - **After:** `כֹּחִי (BDB כֹּחַ II, ‘strength, power,’ H3581, matching Swete ἡ ἰσχύς μου)`
   - **Basis:** `BrownDriverBriggs.xml`: `k.bb.ae` (`mod="I"`) is `כֹּחַ` = *chameleon / small reptile* (`Lev 11:30`); **`k.bd.ab` (`mod="II"`)** is *strength, power*.

3. **`ch_22.json` — `PSA 22:16` (`exegetical_note`):**
   - **Before:** `Rare verb תִּשְׁפְּתֵנִי (שָׁפַת, ‘set, lay,’ H8239, 4× OT)`
   - **After:** `Rare verb תִּשְׁפְּתֵנִי (שָׁפַת, ‘set, lay,’ H8239, 5× OT across 4 verses: 2 Kgs 4:38; Ezek 24:3 [2×]; Isa 26:12; Ps 22:16)`
   - **Basis:** Full `40`-file WLC XML scan confirms `5` occurrences of `H8239` across `4` verses.

4. **`ch_22.json` — `PSA 22:19` (`exegetical_note`):**
   - **Before:** `Piel יְחַלְּקוּ (BDB חָלַק II, ‘divide, apportion,’ H2505)`
   - **After:** `Piel יְחַלְּקוּ (BDB חָלַק I, ‘divide, apportion,’ H2505)`
   - **Basis:** `BrownDriverBriggs.xml`: **`h.da.aa` (`mod="I"`)** is `חָלַק` = *divide, share, apportion*; `h.db.aa` (`mod="II"`) is *be smooth, slippery*.

5. **`ch_24.json` — `PSA 24:8` (`exegetical_note`):**
   - **Before:** `Rare adjective עִזּוּז (‘strong, fierce,’ H5808, only 3× OT: here, Ps 78:4, Isa 43:17)`
   - **After:** `Rare adjective עִזּוּז (‘strong, fierce,’ H5808, only 2× OT: here and Isa 43:17; distinct from cognate noun עֱזוּז ‘might, strength,’ H5807, e.g., Ps 78:4; Isa 42:25)`
   - **Basis:** Full `40`-file WLC XML scan confirms `H5808` occurs only `2×` (`Ps 24:8; Isa 43:17`); `Ps 78:4` (`וֶעֱזוּזוֹ`) is `H5807` (alongside `Isa 42:25` `וֶעֱזוּז`).

6. **`ch_25.json` — `PSA 25:8` (`exegetical_note`):**
   - **Before:** `Hiphil יוֹרֶה (BDB יָרָה III, ‘teach, instruct,’ H3384, cognate with תּוֹרָה; Swete νομοθετήσει)`
   - **After:** `Hiphil יוֹרֶה (BDB יָרָה, Hiphil ‘teach, instruct,’ H3384, cognate with תּוֹרָה; Swete νομοθετήσει)`
   - **Basis:** `BrownDriverBriggs.xml`: `j.di.aa` (`mod=""`) is a single unified verb entry (`יָרָה`: Qal *throw, shoot*; Hiphil *direct, teach, instruct*) with no Roman numeral `III`.

7. **`ch_25.json` — `PSA 25:12` (`exegetical_note`):**
   - **Before:** `Hiphil יוֹרֶנּוּ (BDB יָרָה III, ‘instruct him,’ H3384, resuming v. 8)`
   - **After:** `Hiphil יוֹרֶנּוּ (BDB יָרָה, Hiphil ‘instruct him,’ H3384, resuming v. 8)`
   - **Basis:** Same `BrownDriverBriggs.xml` entry (`j.di.aa`, no `III`).

*(No edits required in `ch_21.json` or `ch_23.json`.)*

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(21, 26))`:**
  `{'book': 'PSA', 'chapters': 5, 'verses': 84, 'issues': ['PSA 21: missing auditor_model', 'PSA 22: missing auditor_model', 'PSA 23: missing auditor_model', 'PSA 24: missing auditor_model', 'PSA 25: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 28, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 28, 'olv_yahweh': 28, 'odv_yahweh': 28, 'poetry': 82, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 21`: `auditor_model=''`, `errs=[]`, `warns=[]`
  - `PSA 22`: `auditor_model=''`, `errs=[]`, `warns=[]`
  - `PSA 23`: `auditor_model=''`, `errs=[]`, `warns=[]`
  - `PSA 24`: `auditor_model=''`, `errs=[]`, `warns=[]`
  - `PSA 25`: `auditor_model=''`, `errs=[]`, `warns=[]`
- **Result:** `0` errors, `0` warnings (`5` expected `missing auditor_model` notices). Ready for Pass 2B / Pass 3.
