# Pass 2A Fidelity & Apparatus Audit Report — Ezekiel (`EZK`) Chapters 45–48 (FINAL Ezekiel Audit Batch)

- **Scope:** `EZK 45–48` (`4` chapters, `107` prose verses, `1,669` WLC/OSHB tokens)
- **Files Audited (edited in place, `"auditor_model": ""` preserved):**
  - `json/ot/EZK/ch_45.json` (`3` surgical edits)
  - `json/ot/EZK/ch_46.json` (`2` surgical edits)
  - `json/ot/EZK/ch_47.json` (`4` surgical edits)
  - `json/ot/EZK/ch_48.json` (`4` surgical edits)
- **Total Surgical Edits Applied:** **`13`** (all 100% source-verified)
- **Governance:** `CHARTER.md` (v2.0) & `data\ot\EZK\brief_EZK.md`
- **Primary Sources Verified Against:**
  - `sources/morphhb/wlc/Ezek.xml` + `Jer.xml` + all `39` biblical WLC XML files (`VerseMap.xml` excluded; Qere-adjusted counts, zero K/Q double counts)
  - `data/ot/EZK/ch_45..48.json`
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`)
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Eze.45–48`, `107` entries)
  - `sources/SR/SR.tsv` (`Rev 22:1` [`66022001`], `Rev 22:2` [`66022002`], `Rev 21:12–13` [`66021012`–`66021013`], `Rev 21:3` [`66021003`], `Col 2:16` [`51002016`], `Eph 2:19` [`49002019`])

---

## 1. Quantitative & Lock Verification Summary

| Gate / Lock | Required | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `4` ch / `107` vv / `1,669` tok | `4` ch / `107` vv / `1,669` tok (`ch 45: 25`, `ch 46: 24`, `ch 47: 23`, `ch 48: 35`) | PASS |
| Prose / Poetry Parity | `107` prose / `0` poetry / `0` `\n` | `107` prose / `0` poetry / `0` `\n` | PASS |
| `H3068` (`יְהוָה` / `יְהֹוָה`) | `13` | `13` (`ch 45: 3` [`45:1, 4, 23`]; `ch 46: 6` [`46:3, 4, 9, 12, 13 יְהֹוָה, 14`]; `ch 47: 0`; `ch 48: 4` [`48:9, 10, 14, 35` — #217 final in `EZK`]) | PASS |
| `H3069` (`אֲדֹנָי יְהוִה` / `יְהֹוִה`) | `9` | `9` (`ch 45: 4` [`45:9 [2], 15, 18`]; `ch 46: 2` [`46:1, 16 יְהֹוִה`]; `ch 47: 2` [`47:13, 23`]; `ch 48: 1` [`48:29` — #217 final in `EZK`]) | PASS |
| `YHWH` / `Yahweh` Totals | `22 / 22 / 22` | `OAV: 22`, `OLV: 22`, `ODV: 22` | PASS |
| `H3069` Compound Locks | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `9 / 9 / 9` exact; `0` all-caps `LORD` / `0` `Lord GOD` | PASS |
| `H136` / `H430` | `9` / `0` | `9` / `0` (all `9` `H136` paired with `H3069`) | PASS |
| `בֶּן־אָדָם` (`47:6`) | `son of man` (`OAV`/`OLV`) / `mortal` (`ODV`) | `1/1` (`47:6` — 93rd and final vocative `בֶּן־אָדָם` in `EZK`; `31:14` plural brings total to `94`) | PASS |
| Masoretic *Ketiv/Qere* | `14v / 14p` | `14v / 14p` (`45:3, 5; 46:9, 15, 19; 47:8, 10, 11, 12; 48:14, 15, 16 KwQ, 18, 21`) — primary tiers follow *Qere*; both K & Q cited verbatim | PASS |
| `48:16` *Ketiv welo qere* | `חמש` / *(none)* | Verified in WLC `Ezek.48.16` (`חֲמֵ֥שׁ` + `x-ketiv` `חמש` + empty Qere note + `מֵא֖וֹת`); primary tiers omit dittography (matching Swete `πεντακόσιοι καὶ τέσσαρες χιλιάδες`) | PASS |
| WLC `46:12` `n="1"` | Verify exact form | Verified: `אֶת` (segol, no maqqef) before `הַשַּׁעַר`, marked `n="1"` in `Ezek.46.12` | PASS |
| WLC `46:22` *puncta extraordinaria* (`n="4"`) | `מְׄהֻׄקְׄצָׄעֽׄוֹׄתׄ` | Verified: `7` consonants + `7` `U+05C4` dots (fixed from `eight` → `seven`!); `15` marked verses across all `39` biblical WLC XMLs confirmed exact | PASS |
| WLC `x-paseq` & `x-pe`/`x-samekh` | `23` paseqs / `10` breaks | All `23` paseqs audited (`6` misplaced citations fixed: `45:1, 47:9, 47:16, 48:1, 48:18, 48:22`). All `10` breaks verified (`x-samekh`: `45:8, 17, 25; 46:11, 19; 47:12, 23; 48:11`; `x-pe`: `46:15; 48:29`; `47:1` lacks preceding WLC break and fixed) | PASS |
| `48:35` Grand Finale | `יְהוָה שָׁמָּה` | `OAV`: `“YHWH [is] There.”` / `OLV` & `ODV`: `“Yahweh Is There.”`; Swete `ἔσται τὸ ὄνομα αὐτῆς` verified verbatim | PASS |
| DSS / Qumran Bounds | Zero unverified citations | `0` DSS/Qumran references in `ch_45..48.json` | PASS |
| NFC / Bare `OXIA` | `0` non-NFC / `0` bare `OXIA` | `0` non-NFC / `0` bare `OXIA` across all 4 chapters | PASS |
| Typography & Register | `0` ASCII quotes, balanced curly, `0` `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` `shall`/`behold`/contractions in `OLV`/`ODV` | All PASS; double quotes balanced across all 4 chapters (`ch 45: 9/9`, `ch 46: 12/12`, `ch 47: 9/9`, `ch 48: 6/6`); note parens/quotes balanced | PASS |
| `auditor_model` | Keep `""` on all 4 chapters | `""` on `ch_45..48.json` | PASS |

---

## 2. Itemized Surgical Edits Applied (`13` Edits)

| # | Ref | Field | Issue Found | Before | After | Source Basis |
|---:|---|---|---|---|---|---|
| 1 | `EZK 45:1` | `exegetical_note` | Misplaced WLC `x-paseq` citation | `with a WLC paseq after בְּנַחֲלָה` | `with a WLC paseq after לַיהוָה, before קֹדֶשׁ` | WLC `Ezek.45.1` |
| 2 | `EZK 45:12` | `exegetical_note` | Incomplete Swete LXX quote & imprecise 50-shekel summary | `Swete LXX (δέκα καὶ πεντήκοντα σίκλοι ἡ μνᾶ, following a disturbed numeral series) aligns toward the older 50-shekel Syro-Palestinian mina.` | `Swete LXX reads a disturbed numeral series (πέντε σίκλοι, πέντε καὶ σίκλοι, δέκα καὶ πεντήκοντα σίκλοι ἡ μνᾶ, literally ‘five shekels, five and shekels, ten and fifty shekels [will be] your mina’—its final pair literally sums to 60, though πεντήκοντα is often compared to the older 50-shekel Syro-Palestinian mina).` | Swete `Eze.45:12` |
| 3 | `EZK 45:20` | `exegetical_note` | Frequency error: `H6612a` occurs `18×` OT (not `19×`; `Prov 1:22` is `H6612b` ‘simplicity’) | `(פֶּתִי, BDB פֶּתִי H6612a, 19× OT / 1× EZK)` | `(פֶּתִי, BDB פֶּתִי H6612a, 18× OT / 1× EZK; base H6612 19× incl. Prov 1:22 H6612b ‘simplicity’)` | All `39` biblical WLC XMLs |
| 4 | `EZK 46:20` | `exegetical_note` | Overstatement: `44:19` uses Yiqtol 3mp, not infinitive construct | `echoing 44:19 verbatim!` | `echoing 44:19’s וְלֹא יְקַדְּשׁוּ אֶת־הָעָם` | WLC `Ezek.44.19` |
| 5 | `EZK 46:22` | `exegetical_note` | Wrong *puncta extraordinaria* letter count (`מְׄהֻׄקְׄצָׄעֽׄוֹׄתׄ` has `7` consonants & `7` `U+05C4` dots; `ֻ` under `ה` is kibbuts, not waw) | `dots above all eight letters` | `dots above all seven letters` | WLC `Ezek.46.22` |
| 6 | `EZK 47:1` | `exegetical_note` | Imprecise paragraph-break claim (`Ezek.46.24` has no WLC `x-pe`/`x-samekh`) | `(47:1–12; Masoretic paragraph start)` | `(47:1–12; chapter opening, no WLC petuchah/setumah after 46:24)` | WLC `Ezek.46.24` |
| 7 | `EZK 47:9` | `exegetical_note` | Misplaced WLC `x-paseq` citation | `, with a WLC paseq preceding אֶל כָּל־אֲשֶׁר)` | `, with a WLC paseq between חַיָּה and אֲשֶׁר)` | WLC `Ezek.47.9` |
| 8 | `EZK 47:10` | `exegetical_note` | Unexplained K/Q behind Qere-adjusted `H1728` `1× OT` count | `H1728, 1× OT / 1× EZK, variant of דַּיָּג H1771` | `H1728, 1× OT / 1× EZK Qere-adjusted, variant of דַּיָּג H1771; Jer 16:16 reads Ketiv לדוגים / Qere לְדַיָּגִים` | WLC `Jer.16.16` |
| 9 | `EZK 47:16` | `exegetical_note` | Misplaced WLC `x-paseq` citation | `with a WLC paseq before אֲשֶׁר` (at `חָצֵר הַתִּיכוֹן`) | Moved to `with a WLC paseq between חֲמָת and בֵּרוֹתָה` | WLC `Ezek.47.16` |
| 10 | `EZK 48:1` | `exegetical_note` | Misplaced WLC `x-paseq` citation | `with a WLC paseq after וְהָיוּ־לוֹ` | `with a WLC paseq between חֶתְלֹן and לְבוֹא` | WLC `Ezek.48.1` |
| 11 | `EZK 48:11` | `exegetical_note` | Overstatement: `44:15` differs in phrasing (`מִשְׁמֶרֶת מִקְדָּשִׁי` vs `מִשְׁמַרְתִּי`) | `echoing 44:10–15 verbatim` | `echoing 44:10–15 closely` | WLC `Ezek.44.10–15` |
| 12 | `EZK 48:18` | `exegetical_note` | Misplaced WLC `x-paseq` citation | `(with a WLC paseq after וְהָיְתָה)` | `(with a WLC paseq after the first לְעֻמַּת, before תְּרוּמַת)` | WLC `Ezek.48.18` |
| 13 | `EZK 48:22` | `exegetical_note` | Misplaced WLC `x-paseq` citation | `(with a WLC paseq after וּבֵין)` | `(with a WLC paseq after the first בֵּין, before גְּבוּל יְהוּדָה)` | WLC `Ezek.48.22` |

*(No edits were required in the main translation tiers `OAV`/`OLV`/`ODV` across `EZK 45–48` — all `107` verses passed word-by-word Hebrew fidelity, K/Q Qere alignment, divine-name locks, architectural/metrological precision, and clean-room English originality checks.)*

---

## 3. Additional Source Verifications Confirmed Clean

### BDB Roman-Numeral Homonyms (`BrownDriverBriggs.xml` `mod=`)
All `15` BDB citations verified exact against `BrownDriverBriggs.xml` `mod=`:
- `45:7` `נָשִׂיא I` (`n.fm.ad`, `mod='I'`), `45:10` `בַּת II` (`b.dm.ad`, `mod='II'`), `45:11` `תֹּכֶן I` (`w.aq.ab`, `mod='I'`), `45:11` `חֹמֶר III` (`h.dp.ac`, `mod='III'`), `45:12` `גֵּרָה II` (`c.df.ac`, `mod='II'`), `45:15` `מַשְׁקֶה II` (`v.fo.ae`, `mod='II'`), `45:20` `פֶּתִי` (`q.dz.ab`), `46:14` `רָסַס I` (`t.dg.aa`, `mod='I'`), `46:17` `דְּרוֹר I` (`d.cl.ac`, `mod='I'`), `46:22` `קָטַר II` (`s.bh.aa`, `mod='II'`), `47:3` `אֹפֶס` (`a.fd.ac`), `47:5` `נַחַל I` (`n.cq.ab`, `mod='I'`), `47:10` `חֵרֶם II` (`h.fw.ab`, `mod='II'`), `47:12` `נָבֵל` (`n.ao.aa`), `47:13` `חֶבֶל I` (`h.af.ab`, `mod='I'`).

### WLC Hapax & Frequency Audit (`39` Biblical XMLs, Qere-Adjusted, Zero K/Q Double Counts)
All `11` OT hapax legomena (`גְּרֻשָׁה H1646`, `שִׁשָּׁה H8341`, `רָסַס H7450`, `קָטַר II H7000`, `מְבַשְּׁלוֹת H4018`, `פָּכָה H6379`, `שָׂחוּ H7813`, `קַדְמוֹן H6930`, `תְּרוּפָה H8644`, `גֵּה H1454`, `תְּרוּמִיָּה H8642`, plus `דַּוָּג H1728` Qere-adjusted `1×` clarified in Edit #8!) and all other cited frequencies (`H8641 76/20`, `H4054 115/5`, `H3957 47/23`, `H3238 19/7`, `H8506 2/1`, `H4971 5/1`, `H1626 5/1`, `H4488 5/1`, `H3734 9/1`, `H5835 9/6`, `H7686 21/2`, `H1969 22/6`, `H4670 8/5`, `H4991 6/2`, `H5381 50/1`, `H5226 2/1`, `H5071 26/2`, `H1865 8/1`, `H1310 28/4`, `H644 25/1`, `H4740 12/5`, `H2905 26/1`, `H2918 7/2`, `H1342 7/1`, `H1552 5/1`, `H8317 14/1`, `H4894 3/3`, `H4327 31/1` [sole occurrence outside Pentateuch!], `H1207 3/1`, `H1360 2/1`, `H1069 4/1`, `H2362 2/2`, `H249 17/1`, `H4171 15/1`, `H2455 7/4`, `H8393 42/1`, `H4256 42/1`, `H8444 23/1`) verified exact after Edits #3 and #8.

### Swete LXX (`Eze.45–48`) & NT `SR.tsv` Citations
- **Swete LXX:** Every quoted Greek reading across `45:1, 2, 3, 4, 5, 8, 9, 12 (fixed), 13, 15, 18, 20, 21, 22, 24, 25; 46:6, 7, 9, 10, 12, 13, 14, 15, 16, 19, 22, 23; 47:2, 3, 4, 5, 7, 8, 9, 12, 13, 15, 16, 17, 18, 22; 48:9, 10, 11, 12, 13, 16, 19, 20, 21, 28, 30, 35` verified exact (`48:35` `καὶ τὸ ὄνομα τῆς πόλεως, ἀφ᾽ ἧς ἂν ἡμέρας γένηται, ἔσται τὸ ὄνομα αὐτῆς` verbatim!). Cross-verse splits at `45:7–8` and `46:2–3` verified exact.
- **`SR.tsv` NT Citations:**
  - `47:1` → `Rev 22:1` (`66022001`): `ποταμὸν ὕδατος ζωῆς ... ἐκπορευόμενον ἐκ τοῦ θρόνου τοῦ Θεοῦ καὶ τοῦ Ἀρνίου` — exact verbatim match (`˚` omitted cleanly).
  - `47:12` → `Rev 22:2` (`66022002`): `ξύλον ζωῆς ποιοῦν καρποὺς δώδεκα, κατὰ μῆνα ἕκαστον ἀποδιδοῦν τὸν καρπὸν αὐτοῦ, καὶ τὰ φύλλα τοῦ ξύλου εἰς θεραπείαν τῶν ἐθνῶν` — exact verbatim match.
  - `48:31` → `Rev 21:12–13` (`66021012–66021013`): `ἔχουσα πυλῶνας δώδεκα ... καὶ ὀνόματα ἐπιγεγραμμένα, ἅ ἐστιν τῶν δώδεκα φυλῶν υἱῶν Ἰσραήλ. Ἀπὸ ἀνατολῆς πυλῶνες τρεῖς, καὶ ἀπὸ βορρᾶ πυλῶνες τρεῖς, καὶ ἀπὸ δυσμῶν πυλῶνες τρεῖς, καὶ ἀπὸ νότου πυλῶνες τρεῖς` — exact verbatim match.

---

## 4. Post-Edit Validator Outputs

### `python pipeline\verify_major_prophets.py EZK`
```text
=== EZK VERIFICATION ===
Chapters: 48 | Verses: 1273 | auditor_model: 44/48
Divine Name tokens: H3068=217, H3069=217, H3050=0 | OAV YHWH=434, OLV Yahweh=434, ODV Yahweh=434
Poetry: 110 | Sheol: 5/5 | K/Q noted: 99/99 (134 pairs)
Errors (4):
  [ERR] EZK 45: missing auditor_model
  [ERR] EZK 46: missing auditor_model
  [ERR] EZK 47: missing auditor_model
  [ERR] EZK 48: missing auditor_model
```
*(ONLY the `4` expected `missing auditor_model` notices; `0` other errors or warnings across the entire 48-chapter book of Ezekiel!)*

### `export_bible.audit_ot_chapter("EZK", ch, src, tr)`
```text
EZK 45: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0, dquotes=9/9
EZK 46: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0, dquotes=12/12
EZK 47: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0, dquotes=9/9
EZK 48: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0, dquotes=6/6
```

**Verdict:** `EZK 45–48` passes **Pass 2A Fidelity & Apparatus Audit** cleanly and is ready for Pass 2B blind back-translation / final editorial sign-off (do NOT stamp `auditor_model` until Pass 2B completes).
