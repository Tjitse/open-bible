# Pass 2A Audit Report — Jeremiah (`JER`) 29–32

- **Scope:** `json/ot/JER/ch_29.json` – `ch_32.json` (`4` chapters, `140` verses, `2,247` WLC tokens)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`
- **Primary Sources Verified:** `sources/morphhb/wlc/Jer.xml` (and all 39-book WLC XML files for corpus counts), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/HebrewLexicon/HebrewStrong.xml`, `sources/HebrewLexicon/LexicalIndex.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Jer.36–39`), and `sources/SR/SR.tsv` (`Matt 2:18`, `Heb 8:8–12`, `Heb 10:16–17`).
- **`auditor_model`:** Preserved as `""` on all 4 chapters (Pass 3 stamps it).

---

## 1. Verified Quantitative Parity Table

| Chapter | Verses | WLC Tok | Poetry / Prose | `H3068` | `H3069` | `H136` | Divine Name (`OAV`/`OLV`/`ODV`) | `H6635` | K/Q (v/p) | Swete LXX Book/Ch | `auditor_model` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **JER 29** | 32 | 536 | 0 / 32 | 25 | 0 | 0 | 25 / 25 / 25 | 5 | 3 / 3 | `Jer.36` (`16–20` empty) | `""` |
| **JER 30** | 24 | 342 | 18 / 6 | 16 | 0 | 0 | 16 / 16 / 16 | 1 | 0 / 0 | `Jer.37` (`10–11, 15, 22` empty) | `""` |
| **JER 31** | 40 | 622 | 24 / 16 | 34 | 0 | 0 | 34 / 34 / 34 | 2 | 4 / 4 | `Jer.38` (`35–37` reordered) | `""` |
| **JER 32** | 44 | 747 | 0 / 44 | 17 | 2 | 2 | 19 / 19 / 19 | 3 | 4 / 4 | `Jer.39` | `""` |
| **Total** | **140** | **2,247** | **42 / 98** | **92** | **2** | **2** | **94 / 94 / 94** | **11** | **11 / 11** | **`Jer.36–39`** | **`""` (4/4)** |

- **Zero all-caps `LORD`** across all 3 tiers (`140 × 3 = 420` rendered verse texts).
- **Both `H136+H3069` compounds (`32:17, 25`)** locked verbatim: `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`).
- **`H6635` parity (`11/11`):** `YHWH of hosts` (`OAV`) / `Yahweh of hosts` (`OLV`) / `Yahweh of armies` (`ODV`) at `29:4, 8, 17, 21, 25; 30:8; 31:23, 35; 32:14, 15, 18`.
- **Ketiv/Qere (`11/11` verified directly against `Jer.xml`):** `29:14` (`שביתכם` / `שְׁבוּתְכֶם`), `29:18` (`לזועה` / `לְזַעֲוָה`), `29:23` (`הוידע` / `הַיּוֹדֵעַ`, incl. WLC `exegesis` note), `31:21` (`הלכתי` / `הָלָכְתְּ`), `31:38` (*qĕrê wĕlōʾ kĕtîb*: `—` / `בָּאִים`, WLC `n="a"`), `31:39` (`קוה` / `קָו`), `31:40` (`השרמות` / `הַשְּׁדֵמוֹת`), `32:1` (`בשנת` / `בַּשָּׁנָה`), `32:4` (`עינו` / `עֵינָיו`), `32:23` (`ובתרותך` / `וּבְתוֹרָתְךָ`), `32:35` (`החטי` / `הַחֲטִיא`). Primary tiers follow Qere on all 11; notes document both forms accurately.
- **Formatting & clean-room gates:** `0` straight ASCII quotes, `0` unmatched/unclosed double or single curly quotes across chapters, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_` in verses or `exegetical_note`, `0` `behold`/`shall`/contractions in `OLV`/`ODV`, `0` `leprosy`/`leper`/`leprous`, exact `\n` line parity across all 42 poetry verses.

---

## 2. Checks Verified Clean (Zero Errors Found)

1. **Key Exegetical Cruces (`29:10–14`, `31:15`, `31:22`, `31:31–34`, `31:35–37`, `32:17, 25`):**
   - `29:10–14`: Corporate plural address, 70-year exilic horizon, `אַחֲרִית וְתִקְוָה`, and `Deut 4:29` / `30:3` echoes verified accurate.
   - `31:15`: `Matt 2:18` `SR-GNT` quote matches `SR.tsv` character-for-character (`Φωνὴ ἐν Ῥαμὰ ἠκούσθη… ὅτι οὐκ εἰσίν`).
   - `31:22`: `בָּרָא I` (`H1254a`, sole `JER` occurrence), `תִּתְחַמָּקִין`, and `נְקֵבָה תְּסוֹבֵב גָּבֶר` crux balanced across tiers and note.
   - `31:31–34`: Elevated New Covenant prose (`is_poetry: false`), `בְּרִית חֲדָשָׁה` locked in all 3 tiers, `31:32` `בָּעַלְתִּי בָם` vs. Swete `Jer.38:32` / `Heb 8:9` `ἠμέλησα`, `31:33` singular `תּוֹרָתִי` vs. LXX/Heb plural `νόμους μου` and `Heb 10:16` clause transposition verified verbatim against `SR.tsv`.
   - `31:35–37`: Swete `Jer.38` reordering verified exact (`MT 31:35` = `Jer.38:36`, `MT 31:36` = `Jer.38:37`, `MT 31:37` = `Jer.38:35`).
   - `32:17, 25`: `H136+H3069` compounds, `כֹּחַ II` (`H3581b`), and `Jer.39:17` `Ὁ ὢν Κύριε` verified exact.
2. **All `petuchah` / `setumah` / `paseq` tags:** Verified 100% against `Jer.xml` `<seg type="x-pe|x-samekh|x-paseq">` across all 140 verses (`0` mismatches, `0` unmentioned paseqs).
3. **All `WLC` corpus / `JER` frequency counts & hapax claims:** Verified every sub-lemma (`Hxxxx[a-z]`) and base Strong’s count in `exegetical_note` directly against all 39 WLC XML files (effective non-Ketiv `<w>` + Qere `<rdg>`): `0` count errors. Unique `Jer 32:30` `H5271b` (`מִנְּעֻרֹתֵיהֶם`), `Jer 32:41` sole 1cs `לִבִּי…נַפְשִׁי`, `Jer 32:12` earliest canonical `H1263` (`בָּרוּךְ`), and all 5 `בֶּן/בְּנֵי אָדָם` references (`32:19, 49:18, 49:33, 50:40, 51:43`) verified exact.
4. **All Swete `Jer.36–39` CSV citations & empty slots:** Verified directly against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`. Confirmed genuine empty slots `Jer.36:16–20` (`MT 29:16–20`) and `Jer.37:10–11, 15, 22` (`MT 30:10–11, 15, 22`). *(Note: Swete CSV `Jer.39:35` itself contains `βδέλγυμα`, correctly untouched in translation notes.)*
5. **All BDB Roman-numeral homonyms (`91` checked directly against `BrownDriverBriggs.xml` `mod=`):** All Roman numerals match BDB entries; two headword-spelling conflations identified and repaired below (`32:23`, `32:41`).
6. **All OT parallel cross-references:** `0` invalid/missing references across all 4 chapters; MT/EV offsets (`Deut 13:6 [EV 13:5]`, `Deut 29:27 [EV 29:28]`, `Ezek 21:17 [EV 21:12]`, `Hos 2:10 [EV 2:8]`, `Hos 2:25 [EV 2:23]`, `Ps 36:11 [EV 36:10]`) verified accurate.

---

## 3. Itemized Surgical Edits Applied (`4` Edits across `3` Files)

| # | File / Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `ch_30.json` (`JER 30:8`) | `literary` | `break the yoke from off your neck` | `break his yoke from off your neck` | WLC `עֻלּוֹ` (3ms suffix), preserving antecedent parity with `make him serve them` later in the verse. |
| 2 | `ch_31.json` (`JER 31:34`) | `exegetical_note` | `both Heb 8:11–12 (SR-GNT: ὅτι ἵλεως ἔσομαι ταῖς ἀδικίαις αὐτῶν, καὶ τῶν ἁμαρτιῶν αὐτῶν οὐ μὴ μνησθῶ ἔτι)` | `both Heb 8:11–12 (v. 12 SR-GNT: Ὅτι ἵλεως ἔσομαι ταῖς ἀδικίαις αὐτῶν, καὶ τῶν ἁμαρτιῶν αὐτῶν οὐ μὴ μνησθῶ ἔτι)` | `SR.tsv` `58008012`: quoted forgiveness clause belongs strictly to `Heb 8:12` (v. 11 quotes `כִּי־כוּלָּם יֵדְעוּ אוֹתִי`) and opens with capitalized `Ὅτι`. |
| 3 | `ch_32.json` (`JER 32:23`) | `exegetical_note` | `(‘and you caused to befall/encounter’, קָרָה II H7122, 37× OT, 3× in Jeremiah, distinct from קָרָא I ‘call’)` | `(‘and you caused to befall/encounter’, קָרָא II H7122, by-form of קָרָה H7136, 37× OT, 3× in Jeremiah, distinct from קָרָא I ‘call’)` | `BrownDriverBriggs.xml` `s.cz.aa[mod=II]` & `HebrewStrong.xml` `H7122`: headword is `קָרָא` II (`H7136` `קָרָה` occurs `0×` in `JER`). |
| 4 | `ch_32.json` (`JER 32:41`) | `exegetical_note` | `(‘to do them good’, יָטַב I H2895, 24× OT, sole occurrence in Jeremiah)` | `(‘to do them good’, טוֹב I H2895, 24× OT, sole occurrence tagged H2895 in Jeremiah; cf. plene Hiphil לְהֵיטִיבִי from יָטַב H3190 in v. 40)` | `BrownDriverBriggs.xml` `i.ai.aa[mod=I]` & `HebrewStrong.xml` `H2895`: headword is `טוֹב` I (`24×` OT), whereas `יָטַב` (`j.bj.aa`, `mod=""`) is `H3190` (`112×` OT, used in `32:40`). |

*(`ch_29.json` required `0` edits — zero genuine errors confirmed.)*

---

## 4. Post-Edit Verification Output

- **`verify_major_prophets.verify_book("JER")` filtered to `ch 29..32`:**
  - `Issues (4)`: strictly the 4 expected `missing auditor_model` notices (`JER 29`–`JER 32`).
  - `Warnings (0)`, `Info (0)`.
- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (`ch 29..32`):**
  - `ch_29`: `verses=32, poetry=0, prose=32, auditor_model='', errs=0, warns=0`
  - `ch_30`: `verses=24, poetry=18, prose=6, auditor_model='', errs=0, warns=0`
  - `ch_31`: `verses=40, poetry=24, prose=16, auditor_model='', errs=0, warns=0`
  - `ch_32`: `verses=44, poetry=0, prose=44, auditor_model='', errs=0, warns=0`
  - **Totals `ch 29–32`: `verses=140, poetry=42, prose=98, errs=0, warns=0`.**
