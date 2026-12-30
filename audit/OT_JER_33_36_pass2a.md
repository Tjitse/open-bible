# Pass 2A Audit Report — Jeremiah (`JER`) 33–36

- **Scope:** `json/ot/JER/ch_33.json` – `ch_36.json` (`4` chapters, `99` verses, `1,829` WLC tokens)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`
- **Primary Sources Verified:** `sources/morphhb/wlc/Jer.xml` (and all 39-book WLC XML files for corpus counts, excluding `<w type="x-ketiv">` and `<rdg type="x-ketiv">` double-counts), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/HebrewLexicon/HebrewStrong.xml`, `sources/HebrewLexicon/LexicalIndex.xml`, and `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Jer.40–43`). *(Zero NT citations appear in `ch 33–36`.)*
- **`auditor_model`:** Preserved as `""` on all 4 chapters (Pass 3 stamps it).

---

## 1. Verified Quantitative Parity Table

| Chapter | Verses | WLC Tok | Poetry / Prose | `H3068` | `H3069` | `H136` | `H430` | Divine Name (`OAV`/`OLV`/`ODV`) | `H6635` (Divine / Total) | K/Q (v/p) | Swete LXX Book/Ch | `auditor_model` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **JER 33** | 26 | 418 | 0 / 26 | 20 | 0 | 0 | 1 | 20 / 20 / 20 | 2 / 3† | 2 / 2 | `Jer.40` (13 rows; `MT 33:14–26` absent) | `""` |
| **JER 34** | 22 | 425 | 0 / 22 | 13 | 0 | 0 | 2 | 13 / 13 / 13 | 0 / 0 | 2 / 2 | `Jer.41` (22 rows) | `""` |
| **JER 35** | 19 | 368 | 0 / 19 | 9 | 0 | 0 | 7 | 9 / 9 / 9 | 4 / 4 | 0 / 0 | `Jer.42` (19 rows) | `""` |
| **JER 36** | 32 | 618 | 0 / 32 | 17 | 0 | 0 | 0 | 17 / 17 / 17 | 0 / 0 | 0 / 0 | `Jer.43` (32 rows) | `""` |
| **Total** | **99** | **1,829** | **0 / 99** | **59** | **0** | **0** | **10** | **59 / 59 / 59** | **6 / 7†** | **4 / 4** | **`Jer.40–43` (86 rows)** | **`""` (4/4)** |

- **Zero all-caps `LORD`** across all 3 tiers (`99 × 3 = 297` rendered verse texts; lowercase human address `lord` in `34:5` `ODV` translates `אָדוֹן` `H113`).
- **`H3069` = `0`**, **`H136` = `0`**, **`H3050` = `0`**, **`H7585` = `0`** across `ch 33–36`.
- **`† H6635` parity (`6/6` divine titles):** `of hosts` (`OAV`/`OLV`) / `of armies` (`ODV`) at `33:11, 12; 35:13, 17, 18, 19`. The 7th `H6635` token is non-titular astral `צְבָא הַשָּׁמַיִם` (`host of the heavens` / `host of heaven` / `stars of the sky`) in `33:22`.
- **Ketiv/Qere (`4/4` verified directly against `Jer.xml`):** `33:8` (`לכול` / `לְכָל`), `33:26` (`אשוב` / `אָשִׁיב`), `34:11` (`ויכבישום` / `וַיִּכְבְּשׁוּם`), `34:17` (`לזועה` / `לְזַעֲוָה`, `H2113` / `H2189`). Primary tiers follow Qere on all 4; `exegetical_note` records both forms accurately.
- **Formatting & clean-room gates:** `0` straight ASCII quotes, `0` unmatched/unclosed double or single curly quotes across chapters, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_` in verses or `exegetical_note`, `0` `behold`/`shall`/contractions in `OLV`/`ODV`, `0` `leprosy`/`leper`/`leprous`, `0` unexpected `\n` in all 99 prose verses.

---

## 2. Checks Verified Clean

1. **Key Exegetical & Morphological Cruces (`33:3, 14–26`, `34:14, 18–19`, `35:6–19`, `36:18, 22–23, 29, 32`):**
   - `33:3`: `וְאֶעֱנֶךָּ` (`HC/Vqh1cs/Sp2ms`, Qal cohortative) and `וְאַגִּידָה` (`HC/Vhh1cs`, Hiphil cohortative) verified directly in `Jer.xml`.
   - `33:16`: Feminine `לָהּ` (`HR/Sp3fs`) applying `יְהוָה צִדְקֵנוּ` to Jerusalem faithfully preserved in all 3 tiers; parallel `23:6` masculine `יִקְרְאוֹ` (`HVqi3ms/Sp3ms`) verified exact in `Jer.xml`.
   - `33:18`: WLC note `n="p"` verified verbatim (`We read punctuation in L differently from BHS.`).
   - `33:19` vs. `33:23`: Plene `לֵאמוֹר` (`33:19`) vs. defective `לֵאמֹר` (`33:23`) verified exact in `Jer.xml`.
   - `33:26`: `יִשְׂחָק` (`H3446`, `4×` OT: `Ps 105:9; Jer 33:26; Amos 7:9, 16`) verified exact.
   - `34:14`: `מִקֵּץ שֶׁבַע שָׁנִים` / `וַעֲבָדְךָ שֵׁשׁ שָׁנִים` synthesis of `Deut 15:1, 12` and `Exod 21:2` verified exact.
   - `34:18–19`: Self-maledictory calf covenant ritual, `כָּרַת`/`עָבַר` double wordplay, and `בֶּתֶר` (`H1335`, `3×` OT: `Gen 15:10; Jer 34:18, 19`) verified exact.
   - `35:14`: `הוּקַם` (`HVHp3ms`, Hophal perfect) and `הַשְׁכֵּם` (`35:14`) vs. plene `הַשְׁכֵּים` (`35:15`) verified exact in `Jer.xml`.
   - `36:18, 22–23, 29, 32`: Hapax `בַּדְּיוֹ` (`H1773`, `1×` OT), Pual feminine participle `מְבֹעָרֶת` (`HVPsfsa`), `אָח II` (`H254`, `3×` OT all in ch. 36), `דְּלָתוֹת` (`H1817`), `תַּעַר` (`H8593`), `בֹּא יָבוֹא` (`HVqa` + `HVqi3ms`), and impersonal Niphal `נוֹסַף` (`HVNp3ms`) verified exact.
2. **All `petuchah` / `setumah` / `paseq` tags:** Verified against `Jer.xml` `<seg type="x-pe|x-samekh|x-paseq">` across all 99 verses. One paseq-placement error discovered and repaired in `35:15` (see §3).
3. **All WLC corpus / `JER` frequency counts & hapax claims:** Verified every count claim in `exegetical_note` directly against all 39 WLC XML files (properly excluding `<w type="x-ketiv">` and `<rdg type="x-ketiv">` from effective counts): **`0` count errors**. True hapax legomena confirmed: `H6283` (`33:6`), `H2262` (`35:3`), `H3012` (`35:4`), `H1773` (`36:18`), `H5655` (`36:26`). Sole `JER` occurrences confirmed: `H7257` (`33:12`), `H4487` (`33:13`), `H6779` (`33:15`), `H3446` (`33:26`), `H3923`/`H5825` (`34:7`), `H2970` (`35:3`), `אִישׁ הָאֱלֹהִים` (`35:4`), `H1375` (`35:5`), `H2779` (`36:22`), `H5837` (`36:26`), `H7140` (`36:30`).
4. **All Swete `Jer.40–43` CSV citations (`86` rows):** Verified directly against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`. Confirmed exact Greek quotes, omissions, and major divergences:
   - `MT 33:14–26` **100% absent** in Swete `Jer.40` (ends at `40:13`: `ἐπὶ χεῖρα ἀριθμοῦντος, εἶπεν Κύριος`).
   - `34:14` (`Jer.41:14`): `ἓξ ἔτη` for MT `seven years`.
   - `35:11` (`Jer.42:11`): `τῶν Ἀσσυρίων` for MT `אֲרָם`.
   - `36:9` (`Jer.43:9`): `ἐν τῷ ἔτει τῷ ὀγδόῳ` for MT `fifth year`.
   - `36:25` (`Jer.43:25`): drops `לְבִלְתִּי` negation (`ὑπέθεντο τῷ βασιλεῖ πρὸς τὸ κατακαῦσαι τὸ χαρτίον`).
5. **All BDB Roman-numeral homonyms:** Verified directly against `BrownDriverBriggs.xml` (`mod=`) and `LexicalIndex.xml`. One attribution conflation repaired in `36:26` (see §3).
6. **All 66 checked OT cross-references:** `0` invalid/missing references; MT/EV offset `Gen 32:13 [EV 32:12]` verified exact. One parallel-title overclaim repaired in `35:17` (see §3).

---

## 3. Itemized Surgical Edits Applied (`4` Edits across `2` Files)

| # | File / Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `ch_35.json` (`JER 35:7`) | `dynamic` | `build houses, plant crops, or plant or own vineyards;` | `build houses, sow crops, or plant or own vineyards;` | WLC `וְזֶרַע לֹא־תִזְרָעוּ וְכֶרֶם לֹא־תִטָּעוּ`: distinguishes `זָרַע` (`H2232` *sow*) from `נָטַע` (`H5193` *plant*) and removes doubled `plant … or plant`. |
| 2 | `ch_35.json` (`JER 35:15`) | `exegetical_note` | `Punctuated by two WLC paseq marks (following שֻׁבוּ־נָא and וְלֹא)` | `Punctuated by two WLC paseq marks (following הַנְּבִאִים and וְשָׁלֹחַ)` | `Jer.xml` (`Jer.35.15`): the two `<seg type="x-paseq">׀</seg>` tags stand immediately after `הַנְּבִאִים` and `וְשָׁלֹחַ`, not `שֻׁבוּ־נָא` and `וְלֹא`. |
| 3 | `ch_35.json` (`JER 35:17`) | `exegetical_note` | `יְהוָה אֱלֹהֵי צְבָאוֹת אֱלֹהֵי יִשְׂרָאֵל (H3068 + H430 + H6635 + H430, echoing 5:14; 15:16; 38:17; 44:7;` | `יְהוָה אֱלֹהֵי צְבָאוֹת אֱלֹהֵי יִשְׂרָאֵל (H3068 + H430 + H6635 + H430, matching 38:17 and 44:7; cf. 5:14 and 15:16 without אֱלֹהֵי יִשְׂרָאֵל;` | `Jer.xml`: `5:14` and `15:16` contain only the shorter three-word title `יְהוָה אֱלֹהֵי צְבָאוֹת`; only `38:17` and `44:7` carry the full four-word formula. |
| 4 | `ch_36.json` (`JER 36:26`) | `exegetical_note` | `though BDB מֶלֶךְ II also records a proper-name reading ‘son of Hammelech’` | `though Strong’s H4429—linking to BDB מֶלֶךְ II ‘Melech’, 1 Chr 8:35; 9:41—also records a proper-name reading ‘Hammelech’ by including the article` | `BrownDriverBriggs.xml` (`m.cd.af`, `mod="II"`) & `HebrewStrong.xml` (`H4429`): BDB `מֶלֶךְ II` records only Benjamite `Melech` (`son of Micah`); Strong’s `H4429` records `Hammelech (by including the article)` for OSHB `d/4429` (`Jer 36:26; 38:6`). |

*(`ch_33.json` and `ch_34.json` required `0` edits — zero genuine errors confirmed.)*

---

## 4. Post-Edit Verification Output

- **`verify_major_prophets.verify_book("JER")` filtered to `ch 33..36`:**
  - `Issues (4)`: strictly the 4 expected `missing auditor_model` notices (`JER 33`–`JER 36`).
  - `Warnings (0)`, `Info (0)`.
- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (`ch 33..36`):**
  - `ch_33`: `verses=26, poetry=0, prose=26, auditor_model='', errs=0, warns=0`
  - `ch_34`: `verses=22, poetry=0, prose=22, auditor_model='', errs=0, warns=0`
  - `ch_35`: `verses=19, poetry=0, prose=19, auditor_model='', errs=0, warns=0`
  - `ch_36`: `verses=32, poetry=0, prose=32, auditor_model='', errs=0, warns=0`
  - **Totals `ch 33–36`: `verses=99, poetry=0, prose=99, errs=0, warns=0`.**
