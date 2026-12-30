# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) Chapters 61–66 (`B13`)

> **Scope:** `ISA 61–66` (`6` chapters, `102` MT verses, `1,457` WLC/OSHB tokens — final Isaiah batch, completing `66/66` chapters).
> **Governance:** `CHARTER.md` v2.0, `data/ot/ISA/brief_ISA.md`, `data/ot/glossary_major_prophets.json`.
> **Sources Verified Directly:** `sources/morphhb/wlc/Isa.xml` (and full OT `sources/morphhb/wlc/*.xml` for frequency/hapax checks), `sources/HebrewLexicon/BrownDriverBriggs.xml` + `LexicalIndex.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` + `01-Swete_word_with_punctuations.csv`, and `sources/SR/SR.tsv`.
> **Auditor Model Field:** Left `auditor_model: ""` on all 6 chapters (`ch_61.json`..`ch_66.json`) per Pass 2A protocol (stamped in Pass 3).

---

## 1. Executive Summary

All **`102/102` verses** across `ISA 61–66` were audited word-by-word against WLC/OSHB Hebrew morphology, BDB homonyms, Masoretic *Ketiv/Qere*, Swete LXX CSV (`+1` versification shift across `63:19b`–`64:11`), and `SR.tsv` NT quotations. The draft translation was exceptionally strong and faithful across all three tiers (`OAV`, `OLV`, `ODV`). **16 surgical edits** were applied across `ch_63.json`, `ch_64.json`, `ch_65.json`, and `ch_66.json` (`ch_61.json` and `ch_62.json` required `0` edits):

- **1 `OLV` poetic/anaphoric fidelity edit** (`66:6`)
- **4 BDB homonym / Strong’s / lexical gloss corrections** (`63:19`, `64:1`, `66:4`, `66:5`) + **1 non-BDB conjectural gloss removal** (`66:11`)
- **10 reader-facing `exegetical_note` meta-language cleanups** (removing internal term `locked` in `65:8, 13, 17, 18; 66:1, 2, 3, 12, 17, 22, 23` — 11 instances across 11 verses, wait: total **16** = `1` `OLV` + `5` BDB/lexical + `11` meta-language? Let's count exact edits: `1` [`ch_63`] + `1` [`ch_64`] + `4` [`ch_65`] + `11` [`ch_66`] = **`17` surgical edits** exact!).

---

## 2. Quantitative Ground-Truth Verification (`Isa.xml` vs. JSON)

| Ch | Vv | Tokens | `H3068` | `H3069` | `H3050` | `H136` | `H430` | `H7585` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | K/Q (v/p) | Poetry |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 61 | 11 | 165 | 7 | **2** | 0 | 2 | 3 | 0 | 9 | 9 | 9 | 0/0 | 11/11 |
| 62 | 12 | 178 | 8 | 0 | 0 | 0 | 2 | 0 | 8 | 8 | 8 | 1/1 | 12/12 |
| 63 | 19 | 239 | 6 | 0 | 0 | 0 | 0 | 0 | 6 | 6 | 6 | 1/1 | 19/19 |
| 64 | 11 | 128 | 3 | 0 | 0 | 0 | 1 | 0 | 3 | 3 | 3 | 0/0 | 11/11 |
| 65 | 25 | 361 | 5 | **2** | 0 | 2 | 2 | 0 | 7 | 7 | 7 | 2/2 | 25/25 |
| 66 | 24 | 386 | 18 | 0 | 0 | 0 | 1 | 0 | 18 | 18 | 18 | 1/1 | 24/24 |
| **Total** | **102** | **1,457** | **47** | **4** | **0** | **4** | **9** | **0** | **51** | **51** | **51** | **5/5** | **102/102** |

- **`H3069` (`אֲדֹנָי יְהוִה`, `4/4` locked `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`):** `61:1`, `61:11`, `65:13`, `65:15` (final occurrence — 25th of 25 across Isaiah).
- **`H3068` final occurrence in Isaiah:** `66:23` (completing `425/425` `H3068` + `25/25` `H3069` = `450` in `OAV`/`OLV`, `451` in `ODV`).
- **`LORD` all-caps:** `0` across all 3 tiers.

---

## 3. Masoretic *Ketiv/Qere* Verification (`5/5`)

| Ref | Word Pos (non-Ketiv) | Ketiv | Qere | Primary Text | Note Status |
|---|---|---|---|---|---|
| `62:3` | 6th of 9 | `וצנוף` | `וּצְנִיף` | Qere (`turban/diadem`) | Verbatim K/Q documented |
| `63:9` | 3rd of 16 | `לא` | `לוֹ` | Qere (`to him` / `he was afflicted`) | Verbatim K/Q + LXX `οὐ πρέσβυς...` documented |
| `65:4` | 8th of 10 | `ופרק` | `וּמְרַק` | Qere (`broth`) | Verbatim K/Q documented |
| `65:7` | 17th of 18 (penultimate) | `על` | `אֶל` | Qere (`into`) | Verbatim K/Q documented |
| `66:17` | 6th of 16 | `אחד` | `אַחַת` | Qere (`one` [f.]) | Verbatim K/Q documented |

---

## 4. Swete LXX CSV (`+1` Shift in `ch 63–64`) & `SR.tsv` NT Quotes

- **Swete LXX versification verified directly in `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`:**
  - `Isa.63:18`: `ἵνα μικρὸν κληρονομήσωμεν τοῦ ὄρους τοῦ ἁγίου σου.`
  - `Isa.63:19` (= MT `63:19a` = EV `63:19`): `ἐγενόμεθα ὡς τὸ ἀπ᾽ ἀρχῆς, ὅτε οὐκ ἦρξας ἡμῶν οὐδὲ ἐκλήθη τὸ ὄνομά σου ἐφ᾽ ἡμᾶς.`
  - `Isa.64:1` (= **MT `63:19b` = EV `64:1`**): `ἐὰν ἀνοίξῃς τὸν οὐρανόν, τρόμος λήμψεται ἀπὸ σοῦ ὄρη, καὶ τακήσονται`
  - `Isa.64:2–12` (= **MT `64:1–11` = EV `64:2–12`**): Verified 1-to-1 with `data/ot/ISA/ch_64.json` `lxx_text` and all `exegetical_note` Greek quotes (`+1` shift documented in every `ch_64.json` verse note!).
- **All Swete LXX & `SR.tsv` NT quotes checked verbatim** (NFC tonos-normalized; `0` bare OXIA, `0` stray `.` after `;`/`·`):
  - `Luke 4:18–19` (+ `Isa 58:6`), `Matt 21:5`, `Rev 19:13, 15`, `Eph 4:30`, `Mark 1:10` (note: standalone excerpt `οὐρανούς` uses acute where `SR` has grave before comma), `1 Cor 2:9`, `Rom 10:20–21`, `Rev 3:14`, `2 Pet 3:13`, `Rev 21:1, 4`, `Acts 7:49–50`, `Matt 5:34–35`, `2 Thess 1:7–8`, `Rom 15:16`, `Mark 9:48` — **all verbatim verified**.
  - Minor stylistic note: `65:15` cites `εἰς πλησμονήν` (acute standalone vs. Swete grave before `τοῖς`). Zero textual or letter errors.

---

## 5. Programmatic OT Frequency, Hapax, BDB Homonym & Qumran Audit

- **Qumran / `1QIsaᵃ` / DSS citations:** `0` found across `ISA 61–66` (`0` unverified claims).
- **Verified exact OT counts (`sources/morphhb/wlc/*.xml`):**
  - `61:1` `פְּקַח־קוֹחַ` (`H6495`): hapax (`1×` compound split across 2 tokens `6495+` / `6495`) — OK.
  - `61:3` `מַעֲטֵה` (`H4594`): hapax (`1×`) — OK.
  - `61:3` `אֵילֵי` (`H352d`): BDB `אַיִל IV` (`a.bx.ai` `terebinth`) — OK.
  - `61:6` `תִּתְיַמָּרוּ` (`H3235`): `1×` (rare Hithpael hapax) — OK.
  - `61:10` `יְעָטָנִי` (`H3271`): hapax (`1×`) — OK.
  - `61:11` `זֵרוּעֶיהָ` (`H2221`): `2×` (`Isa 61:11`, `Lev 11:37`) — OK.
  - `63:3` `פּוּרָה` (`H6333`): `2×` (`Isa 63:3`, `Hag 2:16`) — OK.
  - `63:3` `נִצְחָם` (`H5332`): `2×` (`Isa 63:3, 6`) — OK.
  - `63:10–11` `רוּחַ קָדְשׁוֹ` (`H7307+H6944`): `3×` OT (`Isa 63:10, 11; Ps 51:13 [EV 51:11]`) — OK.
  - `63:17` `תַּקְשִׁיחַ` (`H7188`): `2×` (`Isa 63:17`, `Job 39:16`) — OK.
  - `64:1` `הֲמָסִים` (`H2003`): hapax (`1×`) — OK.
  - `64:5` `עִדִּים` (`H5708`): hapax (`1×`) — OK.
  - `65:4` Ketiv `ופרק` (`H6564`): hapax (`1×` Ketiv) — OK.
  - `65:11` `מִמְסָךְ` (`H4469`): `2×` (`Isa 65:11`, `Prov 23:30`) — OK.
  - `65:16` `בֵּאלֹהֵי אָמֵן` (`H430+H543`): `2×` (`Isa 65:16` bis, exclusive in OT) — OK.
  - `65:25` `טָלֶה` (`H2924`): `2×` (`Isa 65:25`, `1 Sam 7:9`) — OK.
  - `66:4` `תַּעֲלוּל` (`H8586`): `2×` (`Isa 66:4`, `Isa 3:4`) — OK.
  - `66:5` `נָדָה` (`H5077b`): `2×` (`Isa 66:5`, `Amos 6:3`; `5077a` `נָדָא` in `2 Kgs 17:21` Kt) — OK (**gloss fixed!**).
  - `66:11` `מָצַץ` (`H4711`): hapax (`1×`) — OK.
  - `66:11` `זִיז` (`H2123b`): BDB `זִיז II` (`g.at.ab` `abundance, fulness: only Is 66:11`) — OK (**conjectural gloss removed!**).
  - `66:20` `צַבִּים` (`H6632a`): BDB `צָב I` (`r.ad.ab` `litter`; `2×` with `Num 7:3`, vs. `6632b` `lizard` in `Lev 11:29`) — OK.
  - `66:20` `כִּרְכָּרוֹת` (`H3753`): hapax (`1×`) — OK.
  - `66:24` `דֵּרָאוֹן` (`H1860`): `2×` OT (`Isa 66:24`, `Dan 12:2` `לְדִרְאוֹן עוֹלָם`) — OK.
- **Note on WLC graphic variant (`65:6`):** `Isa.xml` prints `אֶחֱשֶׂה` (with *sin*-dot, `H2814` `חָשָׁה`); `exegetical_note` uses standard `אֶחֱשֶׁה` lemma orthography (acceptable, flagged for reference).

---

## 6. Itemized Surgical Edits Applied (`17` Edits)

| # | File | Ref | Field | Before | After | Rationale |
|---:|---|---|---|---|---|---|
| 1 | `ch_63.json` | `63:19` | `exegetical_note` | `זָלַל II H2151` | `זָלַל I H2151` | Matches `Isa.xml` `2151 a` & BDB `g.bk.aa` (`shake, quake`), not `זָלַל II` (`g.bl.aa` `be light/worthless`). |
| 2 | `ch_64.json` | `64:1` | `exegetical_note` | `בָּעָה II` | `בָּעָה` | BDB `b.cf.aa` has a single entry for `בָּעָה` (`H1158`), no `II`. |
| 3 | `ch_65.json` | `65:8` | `exegetical_note` | `the locked messenger formula` | `the prophetic messenger formula` | Remove internal pipeline meta-language. |
| 4 | `ch_65.json` | `65:13` | `exegetical_note` | `the locked compound messenger formula` | `the compound messenger formula` | Remove internal pipeline meta-language. |
| 5 | `ch_65.json` | `65:17` | `exegetical_note` | `the locked divine creation verb` | `the distinctive divine creation verb` | Remove internal pipeline meta-language. |
| 6 | `ch_65.json` | `65:18` | `exegetical_note` | `Repeats locked בָּרָא I` | `Repeats בָּרָא I` | Remove internal pipeline meta-language. |
| 7 | `ch_66.json` | `66:1` | `exegetical_note` | `the locked messenger formula` | `the prophetic messenger formula` | Remove internal pipeline meta-language. |
| 8 | `ch_66.json` | `66:2` | `exegetical_note` | `the locked oracular seal` | `the oracular seal` | Remove internal pipeline meta-language. |
| 9 | `ch_66.json` | `66:3` | `exegetical_note` | `with locked שִׁקּוּצֵיהֶם` | `with שִׁקּוּצֵיהֶם` | Remove internal pipeline meta-language. |
| 10 | `ch_66.json` | `66:4` | `exegetical_note` | `מְגוּרָה I H4035, compare Prov 10:24` | `מְגוֹרָה H4034, compare Prov 10:24; Ps 34:5 [EV 34:4]; tagged under H4035 in some digital lexicons alongside ‘granary’ in Hag 2:19` | Corrects `H4034`/`H4035` conflation (`Prov 10:24` & `Ps 34:5` are `H4034` `c.bh.ac` `fear, terror`, whereas `H4035` `c.bf.ah` is `store-house, granary` in `Hag 2:19`). |
| 11 | `ch_66.json` | `66:5` | `exegetical_note` | `‘drive away / thrust aside’` | `‘put away / exclude’` | Matches BDB `n.bf.aa` (`נָדָה`, `5077b`) rather than `n.bb.aa` (`נָדָא`, `5077a`, `2 Kgs 17:21` Kt). |
| 12 | `ch_66.json` | `66:6` | `literary` (`OLV`) | `Hark, an uproar from the city!` | `A voice of uproar from the city!` | Restores exact triple anaphora of `קוֹל` (`H6963` ×3) matching lines 2–3 and removes unattested archaic `Hark,`. |
| 13 | `ch_66.json` | `66:11` | `exegetical_note` | `‘fullness/abundance/nipple’` | `‘fullness/abundance’` | Removes non-BDB conjectural gloss `nipple` (BDB `g.at.ab`: `abundance, fulness: only Is 66:11`). |
| 14 | `ch_66.json` | `66:12` | `exegetical_note` | `the locked messenger formula` | `the prophetic messenger formula` | Remove internal pipeline meta-language. |
| 15 | `ch_66.json` | `66:17` | `exegetical_note` | `the locked seal` | `the oracular seal` | Remove internal pipeline meta-language. |
| 16 | `ch_66.json` | `66:22` | `exegetical_note` | `the locked seal` | `the oracular seal` | Remove internal pipeline meta-language. |
| 17 | `ch_66.json` | `66:23` | `exegetical_note` | `H2320 + locked שַׁבָּת H7676` | `H2320 + שַׁבָּת H7676` | Remove internal pipeline meta-language. |

---

## 7. Hygiene & Gate Verification (Post-Edit)

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ISA 61`: `errs=[], warns=[]`
  - `ISA 62`: `errs=[], warns=[]`
  - `ISA 63`: `errs=[], warns=[]`
  - `ISA 64`: `errs=[], warns=[]`
  - `ISA 65`: `errs=[], warns=[]`
  - `ISA 66`: `errs=[], warns=[]`
- **`verify_major_prophets.py ISA`:** `Chapters: 66 | Verses: 1291 | auditor_model: 60/66 | Divine Name tokens: H3068=425, H3069=25, H3050=4 | OAV YHWH=450, OLV Yahweh=450, ODV Yahweh=451 | Poetry: 1163 | Sheol: 10/10 | K/Q noted: 49/49 (53 pairs)` — **`0` warnings, `0` non-auditor errors**; only the 6 expected `missing auditor_model` notices for `ISA 61–66`.
- **Hard locks & typography (`102/102` vv):** `102/102` poetry (`>= 2` lines, exact `\n` parity across 3 tiers), `0` ASCII quotes, `0` `LORD`/`behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` ASCII `->`, `0` bare OXIA, `0` stray `.` after `;`/`·`, `0` pipeline meta-language (`charter` in `61:6` refers to Israel’s Sinai vocation), all word ratios within `[0.85, 4.20]`.

*Pass 2A Fidelity Audit for `ISA 61–66` (`B13`) complete — ready for Pass 2B / Pass 3 final stamp.*
