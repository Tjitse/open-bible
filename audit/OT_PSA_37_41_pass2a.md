# Pass 2A Exegetical, Morphological, Lexical & Apparatus Audit — Psalms 37–41 (`B7`, Final Book I Batch)

- **Scope:** `translations/ot/PSA/ch_37.json` through `ch_41.json` (`5` chapters, `109` MT verses, `896` non-Ketiv WLC tokens / `899` total `<w>` tags including `3` `x-ketiv`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Primary Sources Verified Directly:** `sources/morphhb/wlc/Ps.xml` (plus all `39` WLC OT XML files for corpus counts and `Vj` Pealal search, excluding `x-ketiv`), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**`Swete Psa 36–40` = `MT 37–41`**, bypassing corrupted JSON `lxx_text`), `sources/SR/SR.tsv`
- **`auditor_model`:** Preserved untouched (`""`) across all `5` chapters (reserved for Pass 3)

---

## 1. Hard Locks & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `5` ch / `109` vv (`37`: 40, `38`: 23, `39`: 14, `40`: 18, `41`: 14) | `5` ch / `109` vv | PASS |
| Tokens | `899` total `<w>` tags (`896` non-Ketiv + `3` `x-ketiv`) | `37`: 298; `38`: 167+1K; `39`: 128+1K; `40`: 185; `41`: 118+1K → **`899 / 899`** (`896` non-Ketiv) | PASS |
| Prose / Poetry | `4` prose (`38:1, 39:1, 40:1, 41:1`) / `105` poetic (`37:1` Cat B inline heading + poetry) | `4` prose (`is_poetry: false`, `0` `\n`) / `105` poetic (exact `OAV == OLV == ODV >= 2` `\n` parity) | PASS |
| `H3068` (`יְהוָה`) | `35` (`37`: 15; `38`: 3; `39`: 2; `40`: 9 incl. `40:14 [2×]`; `41`: 6) | `OAV: 35 YHWH`, `OLV: 35 Yahweh`, `ODV: 35 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` / `Sheol` | `0` / `0` / `0` | `0` / `0` / `0` | PASS |
| `H5542` (*Selah*) | `2` (`39:6, 39:12`) on dedicated line `\nSelah` across all `3` tiers | `2/2` verified (`last_line == 'Selah'` on `OAV`/`OLV`/`ODV`) | PASS |
| `H136` (`אֲדֹנָי`) | `6` (`37:13; 38:10, 16, 23; 39:8; 40:18`) | `6/6` accurately rendered and noted | PASS |
| Ketiv/Qere | `3/3` (`38:21` `רדופי`/`רָדְפִי`; `39:1` `לידיתון`/`לִידוּתוּן`; `41:3` `יאשר`/`וְאֻשַּׁר`) | `3/3` *Qere* in main tiers, both K & Q verbatim in `exegetical_note` (`39:1` `62:1`/`77:1` note clarified below) | PASS (after edit) |
| Famous Crux (`40:7` [`40:6`]) | MT `אָזְנַיִם כָּרִיתָ לִּי` (*ears you have dug/opened for me*) vs Swete `39:7` `σῶμα δὲ κατηρτίσω μοι` + `Heb 10:5–7` | Accurately translated across all `3` tiers; `Heb 10:6` nuance added below | PASS (after edit) |
| False `Sp2fs` (pausal `2ms`) | `39:13` (`עִמָּךְ`), `41:5` (`לָךְ`) — masculine `you` | Both accurately translated and explained in `exegetical_note` | PASS |
| `Ps 37` Acrostic & `41:14` Doxology | `א–ת` (`ע` embedded in `לְעוֹלָם` at `37:28b`, `ת` in `וּתְשׁוּעַת` at `37:39`); Book I Closing Doxology (`41:14`) | Confirmed letter-by-letter against WLC `ch_37.json` & `ch_41.json` | PASS |
| `x-paseq` Citations | All `35` true WLC `x-paseq` markers across `30` vv (multi-paseq: `39:13` `2×`, `40:6` `3×`, `41:14` `2×`) | **`35/35` covered** (`0` missing mentions) | PASS |
| WLC `<note>` Markers | `4` non-KJV notes (`37:32` `n="1"`; `40:9, 40:16, 41:10` `n="c"`) | All `4` noted (`37:32` over-specific word attribution fixed below) | PASS (after edit) |
| Swete LXX (`Psa 36–40`) | Direct CSV check (`Swete ch = MT ch - 1`), NFC Greek, `0` bare OXIA | All `109/109` Greek quotations verified verbatim (`0` bare OXIA, `100%` NFC; see §2 note on `⸂⸆⸃` at `37:20` and `πὲνητα` at `41:2`) | PASS |
| `SR.tsv` NT Citations | `Matt 5:5` (`37:11`), `Heb 10:5–7` (`40:7–9`), `John 13:18` (`41:10`) | `2` precision edits applied below (`37:11` "verbatim" claim; `41:10` `μετ᾽ ἐμοῦ` vs Byz. `μου`) + `Heb 10:6` nuance (`40:7`) | PASS (after edit) |
| `BDB` Homonyms (`mod=`) | All `24` BDB Roman-numeral/lemma citations | **`24/24` exact** (`מָלַל III`, `רָעָה I/II`, `דָּמַם I`, `עָזַב I`, `כַּר II` [both `k.cx.af` pasture & `k.df.ab` he-lamb], `חָנַן I`, `כֶּסֶל`, `קָלָה I/II`, `חָרֵשׁ II`, `עָנָה I`, `חוּשׁ I`, `כָּרָה I`, `חֶסֶד I`, `עָקֵב I`, plus `עָרָה` Hithpael botanical metaphor verified) | PASS |
| Corpus Counts & Hapaxes | All `39` WLC OT XML files (non-Ketiv, zero K/Q double counts) | **`2` inaccuracies corrected below** (`38:11` Pealal `Vj`; `38:13` `H1942` `15× OT`); all remaining claims verified exact (`H4269`, `H8409`, `H7295` hapaxes; `H4862`, `H7459`, `H4703`, `H4571`, `H838`, `H5181`, `H4974`, `H4743`, `H2250`, `H3689`, `H6313`, `H5100`, `H5367`, `H6761`, `H7853`, `H1747`, `H1901`, `H2310`, `H2947`, `H2465`, `H8431`, `H4529`, `H1082`, `H3121`, `H7750`, `H2401`, `H4039`, `H661`, `H1741`, `H5582`, `H3907`, `H7321`) | PASS (after edit) |
| DSS Bounds | No unverified Qumran fragment citations | Zero unverified DSS citations | PASS |
| Formatting Gates | Balanced curly quotes (multi-verse speech quotes at `39:5–14` and `40:8–9`), `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions, `0` `leprosy` | `0` violations across all `109` verses | PASS |

---

## 2. Spot-Check Highlights & Source Observations

- **Multi-Verse Quotation Marks (`39:5–14` & `40:8–9`):** Double curly quotes intentionally span `39:5` (open `“`) through `39:14` (close `”`) and `40:8` (open `“`) through `40:9` (close `”`) across all three tiers (`OAV`, `OLV`, `ODV`). Verified balanced at the discourse level.
- **Swete CSV Upstream Artifacts (`37:20`, `41:2`):** `Swete 36:20` contains bare editorial marks `⸂⸆⸃` after `καὶ` (cleanly omitted in prose note, consistent with B4–B6). `Swete 40:2` literally prints `πὲνητα` (grave accent typo in the upstream Swete CSV); the `41:2` note quotes `πὲνητα` verbatim and normalizes to `πένητα` in its parenthetical gloss.
- **Psalm `40:14–18` // Psalm `70:2–6` Doublet:** Every variant cited across `40:14–18` was verified word-for-word against `Ps.70.2–6` in `sources/morphhb/wlc/Ps.xml` (`רְצֵה`/`אֱלֹהִים`, `יַחַד` + `לִסְפּוֹתָהּ`, `יָשֹׁמּוּ` + `לִי` vs `יָשׁוּבוּ`, `יְהוָה`/`אֱלֹהִים` + `תְּשׁוּעָתֶךָ`/`יְשׁוּעָתֶךָ`, `אֲדֹנָי יַחֲשָׁב`/`אֱלֹהִים חוּשָׁה` + `עֶזְרָתִי`/`עֶזְרִי` + `אֱלֹהַי`/`יְהוָה`).
- **Superscription Order & `לְהַזְכִּיר` (`38:1`, `40:1`, `41:1`):** Verified across all `150` `v.1` headings in `Ps.xml`: `H2142` (`לְהַזְכִּיר`) appears solely in `38:1` and `70:1` among Psalm superscriptions (`132:1` and `137:1` are body opening cola); `40:1` (`לַמְנַצֵּחַ לְדָוִד מִזְמוֹר`) vs `41:1` (`לַמְנַצֵּחַ מִזְמוֹר לְדָוִד`) confirmed exact.
- **Word-by-Word Poetic Audit (`109` vv):** All `109` verses reviewed side-by-side against WLC Hebrew across `OAV`/`OLV`/`ODV`. Prose superscriptions (`38:1, 39:1, 40:1, 41:1`) are cleanly untagged (`is_poetry: false`, `0` `\n`); Cat B `37:1` holds `Of David.` on Line 1 with balanced poetic bicolon below. Crisp, original English throughout with zero commercial translation echoes detected.

---

## 3. Exact Surgical Edits Applied (`8` Replacements across `5` Files)

1. **`ch_37.json` — `PSA 37:1` (`exegetical_note`):**
   - `EV 37:1–40 1:1,` → `EV 37:1–40, 1:1,` *(punctuation consistency with B5/B6)*
2. **`ch_37.json` — `PSA 37:11` (`exegetical_note`):**
   - `matching Swete 36:11 verbatim).` → `closely echoing Swete 36:11, which has δὲ and lacks Μακάριοι, ὅτι αὐτοὶ, and τὴν).` *(exact comparison between `SR.tsv` `Matt 5:5` and `Swete 36:11`)*
3. **`ch_37.json` — `PSA 37:32` (`exegetical_note`):**
   - `WLC notes Codex L’s vocalization of צוֹפֶה matches BHS directly.` → `WLC carries a standard note (n=1) confirming that its form follows Codex L directly where the reading might be questioned, matching BHS.` *(WLC `Ps.xml` `<note n="1">` is verse-level and not pinned specifically to `צוֹפֶה`)*
4. **`ch_38.json` — `PSA 38:11` (`exegetical_note`):**
   - `sole Pealal occurrence in the OT` → `sole Pealal of סָחַר, one of only 4 non-Ketiv Pealal occurrences in the OT alongside Lam 1:20; 2:11 and Ps 45:3, plus Job 16:16 Ketiv` *(verified across all `39` WLC OT XML files for `Vj` morph)*
5. **`ch_38.json` — `PSA 38:13` (`exegetical_note`):**
   - `הַוָּה H1942, 16× OT` → `הַוָּה H1942, 15× OT` *(verified non-Ketiv WLC count across all `39` XML files; `0` Ketiv)*
6. **`ch_39.json` — `PSA 39:1` (`exegetical_note`):**
   - `cf. Ps 62:1; 77:1, which shares the exact same K/Q` → `cf. Ps 62:1 [no K/Q] and Ps 77:1 [Ketiv ידיתון / Qere יְדוּתוּן]` *(verified directly in `Ps.xml`: `62:1` has no K/Q and `77:1` lacks `לְ` prefix)*
7. **`ch_40.json` — `PSA 40:7` (`exegetical_note`):**
   - `wording quoted directly in Heb 10:5–7 to portray Christ’s incarnational self-offering.` → `wording quoted directly in Heb 10:5–7 to portray Christ’s incarnational self-offering (note Heb 10:6 reads plural ὁλοκαυτώματα and οὐκ εὐδόκησας vs. Swete 39:7 singular ὁλοκαύτωμα and οὐκ ᾔτησας).` *(verified verbatim against `SR.tsv` `Heb 10:5–7` and `Swete 39:7`)*
8. **`ch_41.json` — `PSA 41:10` (`exegetical_note`):**
   - `ὁ τρώγων μου τὸν ἄρτον ἐπῆρεν ἐπ᾽ ἐμὲ τὴν πτέρναν αὐτοῦ` → `ὁ τρώγων μετ᾽ ἐμοῦ τὸν ἄρτον ἐπῆρεν ἐπ᾽ ἐμὲ τὴν πτέρναν αὐτοῦ [Byzantine: μου]` *(matches `SR.tsv` `John 13:18` verbatim)*

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(37, 42))`:**
  `{'book': 'PSA', 'chapters': 5, 'verses': 109, 'issues': ['PSA 37: missing auditor_model', 'PSA 38: missing auditor_model', 'PSA 39: missing auditor_model', 'PSA 40: missing auditor_model', 'PSA 41: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 35, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 35, 'olv_yahweh': 35, 'odv_yahweh': 35, 'poetry': 105, 'sheol_ok': 0, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 37`: `auditor_model=''`, `vv=40`, `errs=[]`, `warns=[]`
  - `PSA 38`: `auditor_model=''`, `vv=23`, `errs=[]`, `warns=[]`
  - `PSA 39`: `auditor_model=''`, `vv=14`, `errs=[]`, `warns=[]`
  - `PSA 40`: `auditor_model=''`, `vv=18`, `errs=[]`, `warns=[]`
  - `PSA 41`: `auditor_model=''`, `vv=14`, `errs=[]`, `warns=[]`
- **NFC / Bare OXIA / Quotes / Markdown Assertions:** All `109` verses passed cleanly (`0` violations).
- **Result:** `0` errors, `0` warnings (`5` expected `missing auditor_model` notices). Book I final batch ready for Pass 2B / Pass 3.
