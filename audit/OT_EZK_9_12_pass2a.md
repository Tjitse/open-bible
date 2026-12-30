# Pass 2A Audit Report — Ezekiel (`EZK`) Chapters 9–12

> **Scope:** `EZK 9–12` (`86` verses: `0` poetic / `86` prose) — Exegetical, Morphological, Lexical, Apparatus, Swete LXX (`Eze` CSV), BDB (`BrownDriverBriggs.xml`), WLC (`Ezek.xml` + 39-book corpus), and NT (`SR.tsv`) fidelity audit.
> **Charter:** `CHARTER.md` (v2.0). `auditor_model` intentionally preserved as `""` on all four chapters (reserved for Pass 3).

---

## 1. Quantitative & Compliance Verification Matrix

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `86` vv (`11, 22, 25, 28`) | `4` ch / `86` vv (`11, 22, 25, 28`) | PASS |
| Prose / Poetry split | `86` prose / `0` poetic | `86` prose / `0` poetic | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch_09`–`ch_12` | PASS |
| `H3068` (`יְהוָה`) | `25` (`3, 4, 9, 9`) | `25/25/25` (`YHWH` OAV / `Yahweh` OLV, ODV) | PASS |
| `H3069` (`אֲדֹנָי יְהוִה`) | `13` (`1, 0, 6, 6`) | `13/13/13` (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | PASS |
| `H136` (`אֲדֹנָי`) | `13` (`1, 0, 6, 6`, all compound) | `13` (0 standalone) | PASS |
| `H430` (`אֱלֹהִים`) | `6` (`1, 2, 3, 0`) | `6` | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `9` (`0, 0, 3, 6`) | `9` (`son of man` OAV/OLV, `mortal` ODV) | PASS |
| Ketiv / Qere pairs | `4` vv / `5` pairs (`9:4, 9:5 [2×], 9:11, 12:14`) | `4` vv / `5` pairs; primary tiers follow Qere; notes record both | PASS |
| All-caps `LORD` / ASCII quotes / `[...]` in OLV–ODV | `0` | `0` | PASS |
| Stray markdown `*`/`_` in `exegetical_note` | `0` | `0` | PASS |
| Balanced curly quotes (ch-level, all 3 tiers) | `12/12` balanced | `DQ` & `SQ` `12/12` balanced | PASS |
| `behold` / `shall` / contractions in OLV–ODV | `0` | `0` | PASS |
| Word ratio `[0.85, 4.20]` | `0` violations | `0` violations | PASS |
| Glossary lock spot-check (`H3742, H3519, H7549, H8441, H5387, H1473, H4159, H5771, H8077, H2534, H3617`) | `0` misses | `0` misses | PASS |
| DSS / Qumran / SP citations | No unverified claims | `0` DSS/SP claims present | PASS |

---

## 2. Primary-Source Verification Summary

### 2.1 Swete LXX (`sources/LXX-Swete-1930/`, book code `Eze`)
- Verified every LXX citation in `ch_09.json`–`ch_12.json` directly against `00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv` (including cross-references `Eze.1:10, 1:16, 1:18, 1:24, 8:11, 8:12, 8:16`).
- Confirmed genuine `LXX-B` empty slots: **`Eze.10:14`** (`500852`) and **`Eze.11:11–12`** (`501236–501237`) — all faithfully documented.
- Two precision edits applied (`9:9` `λαῶν πολλῶν` and `11:16` full-verse future tense shift + `εἰς πᾶσαν γῆν`).

### 2.2 New Testament Citations (`sources/SR/SR.tsv`)
- All quoted Greek NT texts verified verbatim against `SR.tsv`: `Rev 7:3` (`9:4`), `1 Pet 4:17` (`9:6`), `Rev 8:5` (`10:2`), `Rev 4:6, 8` (`10:12`), `2 Cor 3:3` (`11:19`), `Mark 8:18` (`12:2`). Cross-references (`Rev 9:4; 21:3; 2 Cor 6:16; Matt 13:13`) confirmed relevant and accurate.

### 2.3 BDB Homonyms (`sources/HebrewLexicon/BrownDriverBriggs.xml`, `mod=`)
- Verified exact match: `עֶלְיוֹן I` (`p.cs.ai`, `9:2`), `תוה I` (`w.ai.aa` / `w.ai.ad`) vs `תָּוָה II` (`w.aj.aa`, `9:4`), `חָלַל III` (`h.ct.aa`, `9:6`), `חָלָל I` (`h.cs.ab`) vs `חָלָל II` (`h.ct.ac`, `9:7, 11:6–7`), `עָזַב I` (`p.bv.aa`) vs `עָזַב II` (`p.bw.aa`, `9:9`), `סִיר I` (`o.az.as`) vs `סִיר II` (`o.az.at`, `11:3, 7`), `מַעֲלָה I` (`p.cs.an`) vs `מַעֲלָה II` (`p.cs.ao`, `11:5`), `זוּר I` (`g.ay.aa`, `11:9`), `נָשִׂיא I` (`n.fm.ad`) vs `נָשִׂיא II` (`n.fm.ae`, `12:10`), `מַשָּׂא III` (`n.fm.ag`) vs `מַשָּׂא II` (`n.fm.af`, `12:10`), `מְצוּדָה I` (`r.ax.ah`) vs `מְצוּדָה II` (`r.ax.aj`, `12:13`), `מָשַׁל II` (`m.dv.ac`) vs `מָשַׁל I` (`m.dv.aa`) and `מָשַׁל III` (`m.dw.aa`, `12:23`).
- Caught and corrected: **`שָׁבַת`** (`12:23`, `v.az.aa` has `mod=''`, NOT `I`) and BDB headword vocalization **`חָרֵב II` / `חָרֵב I`** (`12:20`, `h.fj.aa` / `h.fi.aa`).

### 2.4 WLC 39-Book Word Frequencies & Masoretic Markers (`sources/morphhb/wlc/`)
- Verified exact OT/book counts: `H4892` `1`, `H4660` `1`, `H7083` `3`, `H4670` `8/5`, `H8427` `2`, `H8428` `1`, `H8420` `3`, `H584` `12`, `H602` `4`, `H4297` `1`, `H1534` `11/5`, `H2651` `6`, `H7706` `2` EZK (`1:24; 10:5`), `H8658` `7` OT, `H7426` `6/3`, `H4609a` `1`, `H8201` `16/10`, `H4181` `9/7`, `אַדְמַת יִשְׂרָאֵל` `17` EZK, `כֹּה אָמַר יְהוָה` `3` EZK (`11:5; 21:8; 30:6`) vs `122` `כֹּה אָמַר אֲדֹנָי יְהוִה`, `H4805` `23/16`, `H1473` `11` EZK, `H194` `1` EZK, `H2864` `8/5`, `H5939` `4/3`, `H4159` `4` EZK (`12:6, 11; 24:24, 27`), `H102` `7/7`, `H7269` `1`, `H1674` `6/3`, `H8078` `2/2`, `H3456` `4/3`, `H8077` `22` EZK (`21` `a` + `1` `b` at `35:7`), `H4738` `2/2`, `H2509` `4`.
- Verified all `x-paseq` (`9:2 [2×], 9:3, 9:11, 10:2, 12:25`), `x-pe` (`11:1, 11:6, 11:13, 11:25, 12:7, 12:16, 12:20, 12:25`), `x-samekh` (`9:3, 9:11, 11:15, 11:16, 12:28`), and WLC `/v` & `/c` notes (`9:11, 12:10, 12:12`).
- Verified all cross-references (`Lev 16:4, 23, 32; Exod 12:13; Jer 32:39; Ezek 1:26; 4:14; 5:2, 7, 12; 8:16, 18; 16:43; 17:20; 22:31; Dan 8:26; 10:5, 14; 12:6–7`).
- Caught and corrected: **`לְעֵינֵיהֶם` in `12:3–7`** occurs **`7×`**, NOT `6×`; **`אֶבֶן תַּרְשִׁישׁ`** (`10:9`) occurs **`1×`** (only `תַּרְשִׁישׁ` `H8658` occurs `7×`); **`קָרְבוּ`** (`9:1`) is pointed **`qŏrĕbû`** (*qamets-ḥātûf*), NOT `qirĕbû`.

### 2.5 Key Cruces Verified
- **`9:4`** `וְהִתְוִיתָ תָּו`: Hiphil *weqatal* of `תָּוָה` (`H8427`) + `תָּו` (`H8420`), K/Q `אלו`/`אֵלָיו` — PASS.
- **`9:8`** `וְנֵאשֲׁאַר אָנִי`: hybrid conflation of `וָאֶשָּׁאֵר` + `וְנִשְׁאָר`, omitted in Swete LXX — PASS.
- **`10:14`** cherub face vs `1:10` ox + `LXX-B` blank `500852` — PASS.
- **`11:16`** `מִקְדָּשׁ מְעַט`: dual temporal/qualitative nuance preserved; Swete future note sharpened — PASS (edited).
- **`11:19`** `לֵב אֶחָד` vs Swete `καρδίαν ἑτέραν` (`לֵב אַחֵר`) + `3mp→2mp` shift `בְּקִרְבְּכֶם` — PASS.
- **`12:12–13`** `הַנָּשִׂיא`/`הַמַּשָּׂא` (`12:10` `√nśʾ` wordplay), blind-flight paradox, `לַעַיִן` WLC `/c` note — PASS.

---

## 3. Itemized Surgical Edits Applied (`8` Edits in `exegetical_note`)

| # | Ref | Field | Issue | Edit Applied |
|---:|---|---|---|---|
| 1 | `9:1` | `exegetical_note` | Wrong transliteration `qirĕbû` for WLC `קָרְבוּ` (`HVqv2mp`) | Replaced with `qŏrĕbû, with qamets-ḥātûf—contrast regular קִרְבוּ elsewhere in Exod 16:9; Lev 10:4; Josh 10:24; Isa 34:1; 48:16; 57:3—‘Draw near!’` |
| 2 | `9:9` | `exegetical_note` | `עַמִּים` alone left `πολλῶν` unexplained in Swete `λαῶν πολλῶν` | Clarified: `misread דָּמִים as עַמִּים ‘peoples’ and expanded with πολλῶν, rendering λαῶν πολλῶν ‘of many peoples’` |
| 3 | `10:9` | `exegetical_note` | Ambiguous `occurring 7× OT` on two-word phrase `אֶבֶן תַּרְשִׁישׁ` | Clarified: `the phrase occurs solely here, while the stone-noun תַּרְשִׁישׁ H8658 occurs 7× OT` |
| 4 | `11:16` | `exegetical_note` | Noted future tense only on `ἔσομαι` | Clarified Swete shifts all three verbs to future (`Ἀπώσομαι … διασκορπιῶ … καὶ ἔσομαι`) and reads `εἰς πᾶσαν γῆν` for `בָּאֲרָצוֹת` |
| 5 | `12:2` | `exegetical_note` | Missing EV versification tag for MT `Deut 29:3` | Updated `Deut 29:3` → `Deut 29:3 [EV 29:4]` |
| 6 | `12:6` | `exegetical_note` | Wrong count `six times across vv. 3–7` for `לְעֵינֵיהֶם` | Corrected to `seven times across vv. 3–7: 12:3 bis, 12:4 bis, 12:5, 12:6, 12:7!` |
| 7 | `12:20` | `exegetical_note` | BDB headword vocalization `חָרַב II` / `חָרַב I` | Updated to BDB XML headwords `חָרֵב II` / `חָרֵב I` |
| 8 | `12:23` | `exegetical_note` | Spurious Roman numeral `BDB שָׁבַת I` (`v.az.aa` has `mod=''`) | Corrected to `BDB שָׁבַת ‘cease, desist’, Hiphil ‘cause to cease’, H7673a` |

*(No edits were required in `analytical`, `literary`, or `dynamic` main text across all 86 verses.)*

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch 9–12`):**
  - `Ch  9: vv=11, poetry=0, auditor_model='', audit_errors=0, audit_warnings=0`
  - `Ch 10: vv=22, poetry=0, auditor_model='', audit_errors=0, audit_warnings=0`
  - `Ch 11: vv=25, poetry=0, auditor_model='', audit_errors=0, audit_warnings=0`
  - `Ch 12: vv=28, poetry=0, auditor_model='', audit_errors=0, audit_warnings=0`
- **`verify_major_prophets.py EZK` (filtered to `ch 9..12`):**
  - `[ERR] EZK 9: missing auditor_model`
  - `[ERR] EZK 10: missing auditor_model`
  - `[ERR] EZK 11: missing auditor_model`
  - `[ERR] EZK 12: missing auditor_model`
  - *(0 other errors; 0 warnings for EZK 9–12.)*
