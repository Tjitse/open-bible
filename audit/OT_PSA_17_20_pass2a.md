# Pass 2A Exegetical, Morphological, Lexical & Apparatus Audit — Psalms 17–20 (`B3`)

- **Scope:** `translations/ot/PSA/ch_17.json` through `ch_20.json` (`4` chapters, `91` MT verses, `714` non-Ketiv tokens / `717` total WLC XML `<w>` tokens incl. `3` `x-ketiv`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Primary Sources Verified Directly:** `sources/morphhb/wlc/Ps.xml` & `2Sam.xml` (plus all `40` WLC XML files for corpus counts), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**`Swete Psa 16–19` = `MT 17–20`**, bypassing corrupted JSON `lxx_text`), `sources/SR/SR.tsv`
- **`auditor_model`:** Preserved untouched (`""`) across all `4` chapters (reserved for Pass 3)

---

## 1. Hard Locks & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `91` vv (`17:15`, `18:51`, `19:15`, `20:10`) | `4` ch / `91` vv | PASS |
| Tokens | `717` (WLC `<w>` incl. `3` `x-ketiv`) | `717` all / `714` non-Ketiv | PASS |
| Prose / Poetry | `3` prose (`18:1, 19:1, 20:1`) / `88` poetic (incl. `18:2`) | `3` prose (`0` `\n`) / `88` poetic (exact `\n` parity) | PASS |
| `H3068` (`יְהוָה`) | `34` (`17`: 3; `18`: 19 [incl. `3×` in `18:1` heading]; `19`: 7; `20`: 5) | `OAV: 34 YHWH`, `OLV: 34 Yahweh`, `ODV: 34 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (*Sheol*) | `1/1` (`18:6`) | `1/1` (`Sheol` across all 3 tiers) | PASS |
| `H5542` (*Selah*) | `1/1` (`20:4`) | `1/1` (`Selah` on dedicated line across all 3 tiers) | PASS |
| Masoretic *Ketiv/Qere* | `3/3` (`17:11, 17:14, 18:51`) | `3/3` Qere in tiers, K & Q cited verbatim in `exegetical_note` | PASS |
| `x-paseq` Citations | All WLC `x-paseq` markers | `22` WLC `x-paseq` markers across `20` vv — **100% accurately cited** | PASS |
| Swete LXX (`Psa 16–19`) | Direct CSV check (`Swete ch = MT ch - 1`) | All Greek citations verified against CSV (`17:14` `ὑείων`, `18:21` doublet of `18a`, `18:36` `παιδία`, `19:5–6`, `20:6/8` `μεγαλυνθησόμεθα`, `20:10`, etc.) | PASS |
| `SR.tsv` NT Quotes | `Luke 1:69`, `Acts 2:24`, `Rom 10:18`, `Rom 15:9`, `Heb 2:13` | All `5` verified word-for-word (`18:50` parenthetical clarified below) | PASS |
| `BDB` Homonyms (`mod=`) | All `101` `BDB <heb> [I/II/III]` citations | `101 / 101` matched `BrownDriverBriggs.xml` (`mod=` & sense) | PASS |
| Corpus Counts & Hapaxes | WLC XML across all `40` files (no K/Q double count) | All counts verified (`H1825, H2391, H1399, H2727, H7691, H2841` = `1× OT`; `H380` = `5× OT` incl. `Prov 20:20` K/Q; `H6490` = `24×` all in `PSA`; `H7355` clarified below) | PASS |
| DSS Bounds | `0` `5/6ḤevPs` citations outside `22:17` | `0` improper DSS citations | PASS |
| Formatting Gates | `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` `ODV` `shall`/contractions, `0` doubled words, `0` `leprosy` | `0` violations (multi-verse quote `“...` in `18:2` closes cleanly with `...”` in `18:51`) | PASS |

---

## 2. Spot-Check Highlights (Key Cruces & Parallels)

- **`17:11` K/Q:** Ketiv `סבבוני` (`1cs`) vs. Qere `סְבָבוּנוּ` (`1cp`); tiers follow Qere (`us`), note cites both verbatim.
- **`17:14` K/Q & crux:** Ketiv `וצפינך` (`H6840`, sole WLC occurrence) vs. Qere `וּצְפוּנְךָ` (`H6845`); Swete `16:14` `ἐχορτάσθησαν ὑείων` verified directly in CSV.
- **`18:1` heading & `18:2` poetry:** `18:1` prose (`3× H3068`, `עֶבֶד יְהוָה`, paseqs after `לַמְנַצֵּחַ` and `דִּבֶּר`); `18:2` poetic (`2` lines), `אֶרְחָמְךָ` sole Qal of `H7355`.
- **`18:3` & `2 Sam 22:3` & `Heb 2:13`:** Swete `17:3` reads `ἐλπιῶ ἐπ᾽ αὐτόν`; Swete `2Sa 22:3` and `Isa 8:17` read `πεποιθὼς ἔσομαι ἐπ᾽ αὐτῷ`; `SR.tsv` `Heb 2:13` reads `Ἐγὼ ἔσομαι πεποιθὼς ἐπʼ αὐτῷ`. `Luke 1:69` reads `κέρας σωτηρίας`.
- **`18:8` & `2 Sam 22:8`:** Confirmed `2Sam.xml` `22:8` has Ketiv `ותגעש` / Qere `וַיִּתְגָּעַשׁ`, while `Ps 18:8` has unambiguous Qal `וַתִּגְעַשׁ`.
- **`18:11` (`וַיֵּדֶא` vs `2 Sam 22:11` `וַיֵּרָא`) & `18:27` (`תִּתְבָּרָר`/`תִּתְפַּתָּל`):** All verified against `Ps.xml`, `2Sam.xml`, and Swete `17:11, 27`.
- **`18:12`–`18:49` vs `2 Sam 22`:** All cited lexical, stem, K/Q (`2Sa 22:15, 23, 33, 34, 51`), and word-order variants verified against `2Sam.xml`.
- **`19:5` (`קַוָּם` vs `Rom 10:18`):** `OAV`/`OLV` keep `measuring-line`/`measuring line`; `ODV` gives `message`; `Swete 18:5` and `SR.tsv` `Rom 10:18` match verbatim.
- **`19:7` (`מֵחַמָּתוֹ`):** Confirmed WLC `n="1"` note and absent silluq on final `מֵחַמָּתוֹ`; `18:38` `אָשׁוּב` also carries WLC `n="1"`.
- **`19:14` (`אֵיתָם` / `וְנִקֵּיתִי`) & `20:10` (`הַמֶּלֶךְ`):** `19:14` `אֵיתָם` (`HVqi1cs`) verified; `20:10` MT athnach separates `הוֹשִׁיעָה` from subject `הַמֶּלֶךְ`, contrasted accurately against Swete `19:10`.

---

## 3. Exact Surgical Edits Applied (`4` Edits)

1. **`ch_18.json` — `PSA 18:2` (`exegetical_note`):**
   - **Before:** `all other 46 OT occurrences are Piel or Pual;`
   - **After:** `of the other 46 OT occurrences, 45 are Piel or Pual verbs and 1 is the Pual-based proper name רֻחָמָה in Hos 2:25;`
   - **Basis:** Full WLC XML scan of `H7355` (`47` total: `1` Qal [`Ps 18:2`], `42` Piel, `3` Pual [`Hos 2:3; 14:4; Prov 28:13`], `1` `HNp` proper name [`Hos 2:25` `רֻחָמָה`]).

2. **`ch_18.json` — `PSA 18:50` (`exegetical_note`):**
   - **Before:** `Paul quotes Swete 17:50 (διὰ τοῦτο ἐξομολογήσομαί σοι ἐν ἔθνεσιν, Κύριε, καὶ τῷ ὀνόματί σου ψαλῶ—omitting vocative Κύριε) verbatim in Rom 15:9 (Διὰ τοῦτο ἐξομολογήσομαί σοι ἐν ἔθνεσιν, καὶ τῷ ὀνόματί σου ψαλῶ)`
   - **After:** `Paul quotes Swete 17:50 (διὰ τοῦτο ἐξομολογήσομαί σοι ἐν ἔθνεσιν, Κύριε, καὶ τῷ ὀνόματί σου ψαλῶ) verbatim in Rom 15:9 (Διὰ τοῦτο ἐξομολογήσομαί σοι ἐν ἔθνεσιν, καὶ τῷ ὀνόματί σου ψαλῶ—omitting vocative Κύριε)`
   - **Basis:** Misplaced parenthetical — `Swete Psa 17:50` retains `Κύριε`; `SR.tsv` `Rom 15:9` omits it.

3. **`ch_18.json` — `PSA 18:51` (`exegetical_note`):**
   - **Before:** `Ketiv מגדל (noun מִגְדֹּל/מִגְדּוֹל, ‘a tower of salvations,’ H4024—matching the Qere of parallel 2 Sam 22:51!)`
   - **After:** `Ketiv מגדל (vocalizable as noun מִגְדֹּל/מִגְדּוֹל, ‘a tower of salvations,’ matching 2 Sam 22:51 Qere H4024a, though OSHB tags Ps 18:51’s Ketiv under H1431)`
   - **Basis:** Direct check of `Ps.xml` (`18:51` K `מגדל` = `lemma="1431" morph="HVprmsa"`), `2Sam.xml` (`22:51` Q `מִגְדּוֹל` = `lemma="4024 a" morph="HNcmsc"`), and `BrownDriverBriggs.xml` (`c.aq.aq` `מִגְדּוֹל` = *tower*, `2 S 22:51 Qr`).

4. **`ch_19.json` — `PSA 19:14` (`exegetical_note`):**
   - **Before:** `Paired with intransitive וְנִקֵּיתִי (נָקָה, ‘be cleared/innocent,’ H5352, echoing Piel נַקֵּנִי in v. 13)`
   - **After:** `Paired with intransitive וְנִקֵּיתִי (Niphal weqatal of נָקָה, ‘be cleared/innocent,’ H5352—tagged as Piel in OSHB, echoing Piel נַקֵּנִי in v. 13)`
   - **Basis:** Direct check of `BrownDriverBriggs.xml` (`n.fe.aa`: Niphal = *be clean, free from guilt, innocent*; Piel = *hold innocent, acquit*) and `Ps.xml` (`19:14` `וְנִקֵּיתִי` tagged `HC/Vpq1cs`, contrasting with `Judg 15:3` `HVNp1cs`).

*(No edits required in `ch_17.json` or `ch_20.json`.)*

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(17, 21))`:**
  `{'book': 'PSA', 'chapters': 4, 'verses': 91, 'issues': ['PSA 17: missing auditor_model', 'PSA 18: missing auditor_model', 'PSA 19: missing auditor_model', 'PSA 20: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 34, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 34, 'olv_yahweh': 34, 'odv_yahweh': 34, 'poetry': 88, 'sheol_ok': 1, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 17`: `errs=[], warns=[]`
  - `PSA 18`: `errs=[], warns=[]`
  - `PSA 19`: `errs=[], warns=[]`
  - `PSA 20`: `errs=[], warns=[]`
- **Result:** `0` errors, `0` warnings (`4` expected `missing auditor_model` notices). Ready for Pass 2B / Pass 3.
