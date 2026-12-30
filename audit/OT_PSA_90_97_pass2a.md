# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B17: Chapters 90–97 (Book IV Begins!)

- **Scope:** `PSA 90–97` (`8` chapters, `113` MT verses, `874` WLC tokens; Book IV opening — Moses’ prayer `90` [`17` vv], shelter psalm `91` [`16` vv], Sabbath psalm `92` [`16` vv], Enthronement & royal justice cluster `93–97` [`5, 23, 11, 13, 12` vv])
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md` (§1, §2, §4–§7)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on all `8` chapters** (`ch_90.json`–`ch_97.json`; Pass 2A only — awaiting Pass 2B / Pass 3)
- **Primary Sources Verified:**
  - **MT / WLC:** `data/ot/PSA/ch_90..97.json` & `sources/morphhb/wlc/Ps.xml` (all `22` `x-paseq` markers, `2` Ketiv/Qere pairs, `4` `n="c"` accent variance notes at `94:9, 13; 97:10, 11`, all divine-name tallies, and `1Chr.xml` / `Deut.xml` / `Exod.xml` / `Ps.xml` cross-references)
  - **Swete LXX (1909–1930, `Psa 89–96`):** Direct lookup from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`MT 90–97` → **`Swete 89–96`**, `(ch - 1, v)` — **zero reliance** on corrupted `data/ot/PSA/ch_*.json` `lxx_text`!), plus `1Ch.16:23–29` check
  - **BDB (1906) & Strong’s (1894):** `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` Roman-numeral verification on every citation) & `HebrewStrong.xml`
  - **WLC Frequency / Hapax Audit:** All `39` canonical OT XML files in `sources/morphhb/wlc/*.xml` (excluding `x-ketiv` tokens and `VerseMap.xml` to avoid K/Q double counts)
  - **NT Citations:** `sources/SR/SR.tsv` (`2 Pet 3:8`, `Matt 4:6`, `Luke 4:10–11`, `Luke 10:19`, `1 Cor 3:20`, `1 Cor 10:20`, `Rom 11:2`, `Phil 2:9`, `Heb 1:6`, `Heb 3:7–11; 3:15; 4:3, 5, 7`)
  - **DSS Bounds:** `91:6` cites `11QPsApᵃ` (`11Q11`, col. VI) preserving Psalm 91 alongside exorcistic hymns — **verified extant**; zero unverified fragment ink claims

---

## 1. Summary Verdict & Batch B17 Hard Locks

| Gate / Hard Lock | Expected (`brief_PSA.md`) | Verified Value | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `8` / `113` / `874` | `8` (`17+16+16+5+23+11+13+12`) / `113` / `874` | **PASS** |
| **`H3068` (`יְהֹוָה`)** | **`44`** (`OAV`: `44 YHWH`, `OLV/ODV`: `44 Yahweh`, `0` `LORD`) | `90`: `1` (`13`), `91`: `2` (`2, 9`), `92`: `7` (`2, 5, 6, 9, 10, 14, 16`), `93`: `5` (`1×2, 3, 4, 5`), `94`: `9` (`1, 3, 5, 11, 14, 17, 18, 22, 23`), `95`: `3` (`1, 3, 6`), `96`: `11` (`1×2, 2, 4, 5, 7×2, 8, 9, 10, 13`), `97`: `6` (`1, 5, 8, 9, 10, 12`) = **`44`**; `0` all-caps `LORD` | **PASS** |
| **`H3069`** | `0` | `0` | **PASS** |
| **`H3050` (*Yah*)** | **`2`** (`94:7`, `94:12`) → **`Yah`** across ALL 3 tiers | `94:7` (`Yah` ×3 tiers), `94:12` (`Yah` ×3 tiers) = **`2`** | **PASS** |
| `Sheol` / `Selah` | `0` / `0` | `0` / `0` | **PASS** |
| **Prose vs. Poetry** | `1` prose (`92:1`) / **`112` poetry** (`90:1` Cat B, `91, 93–97` Cat C, `MT = EV`) | `1` prose (`92:1`, `is_poetry: false`, `0` `\n`) / `112` poetry (`l_oav == l_olv == l_odv >= 2` exact parity on all `112` vv) | **PASS** |
| **Ketiv / Qere** | `2/2` (`90:8` `שת`/`שַׁתָּה`, `92:16` `עלתה`/`עַוְלָתָה`) | `2/2` — *Qere* in main tiers; both K & Q verbatim in `exegetical_note` | **PASS** |
| **False `Sp2fs` (`2ms`)** | `91:4` (`לָךְ`), `91:11` (`לָּךְ`) | Masculine `you` across all 3 tiers; both explicitly flagged in `exegetical_note` | **PASS** |
| **`91:13` `תַּנִּין` (`H8577`)** | `serpent / dragon` (zero `jackal`) | `OAV`: `serpent [dragon]`, `OLV`: `serpent`, `ODV`: `great serpent` — zero `jackal` in main tiers; clarified BDB vs. OSHB `H8577b`/`a` & Strong’s `H8565` in note | **PASS (Edited)** |
| **`x-paseq` Apparatus (`Ps.xml`)** | `22` tokens across `22` vv | **Enriched from `0/22` named words to `22/22` exact preceding words verified against `Ps.xml`** | **PASS (Edited)** |
| **BDB Roman-Numeral Homonyms** | All match `BrownDriverBriggs.xml` `mod=` | **`4` genuine errors fixed (`90:14; 92:5; 95:1; 96:12` `BDB רָנַן I` → `BDB רָנַן`); all `31` other citations exact** | **PASS (Edited)** |
| **Cross-Refs & NT Versification** | Exact OT/NT text & verse references | **Fixed `97:4` (`Ps 77:19a` → `77:19b`), `97:2` (`Ps 89:15` suffix adaptation), `95:9–10` (`Heb 3:9–10` `τεσσεράκοντα ἔτη` versification), `96:13` (`cola 3–4`)** | **PASS (Edited)** |
| **Swete Greek (`Psa 89–96`)** | `100%` NFC, `0` bare OXIA, exact text | `113/113` exact matches (`93:3; 94:7; 97:12` cleanly omit Swete editorial `⸆` sigla), `100%` NFC, `0` bare OXIA | **PASS** |
| **Hygiene Gates** | Balanced curly quotes, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions | `0` hygiene issues across all `113` vv *(multi-verse speech quotes `91:14–16` & `95:8–11` balanced; `91:3` `trapper’s` is possessive)* | **PASS** |
| **`auditor_model`** | Keep `""` on all `8` chapters | `""` on `ch_90.json`–`ch_97.json` | **PASS** |

---

## 2. Itemized Surgical Edits Applied (`32` Replacements Across `8` Chapters)

### A. BDB Roman-Numeral & Strong’s/OSHB Disambiguation (`5` Edits)
1. **`PSA 90:14` (`ch_90.json`, `exegetical_note`):**
   - **Before:** `BDB רָנַן I, ‘ring out in joy,’ H7442—not homograph ‘overcome’`
   - **After:** `BDB רָנַן, ‘give a ringing cry / ring out in joy,’ H7442—not automated gloss ‘overcome’`
2. **`PSA 92:5` (`ch_92.json`, `exegetical_note`):**
   - **Before:** `BDB רָנַן I, ‘ring out in joy,’ H7442—not homograph ‘overcome’`
   - **After:** `BDB רָנַן, ‘give a ringing cry / ring out in joy,’ H7442—not automated gloss ‘overcome’`
3. **`PSA 95:1` (`ch_95.json`, `exegetical_note`):**
   - **Before:** `BDB רָנַן I, ‘ring out in joy,’ H7442—not homograph ‘overcome’`
   - **After:** `BDB רָנַן, ‘give a ringing cry / ring out in joy,’ H7442—not automated gloss ‘overcome’`
4. **`PSA 96:12` (`ch_96.json`, `exegetical_note`):**
   - **Before:** `BDB רָנַן I (‘ring out in joy,’ H7442—not ‘overcome’)`
   - **After:** `BDB רָנַן (‘give a ringing cry / ring out in joy,’ H7442—not automated gloss ‘overcome’)`
   - **Source Verification (`#1–#4`):** In `BrownDriverBriggs.xml`, `id="t.de.aa"` (`רָנַן`) has `mod=""` (no Roman numeral `I`, single root entry: *give a ringing cry*). Automated gloss `'overcome'` confirmed in `data/ot/PSA/ch_90, 92, 95, 96.json`.
5. **`PSA 91:13` (`ch_91.json`, `exegetical_note`):**
   - **Before:** `BDB תַּנִּין H8577b, ‘great serpent, dragon,’ paired identically with פֶּתֶן in Deut 32:33 and rendered δράκοντα in Swete—never homograph תַּן H8577a ‘jackal’!`
   - **After:** `BDB תַּנִּין (‘serpent, dragon, sea-monster,’ OSHB H8577b, paired identically with פֶּתֶן in Deut 32:33 and rendered δράκοντα in Swete—never automated gloss ‘jackal’ from distinct noun תַּן, OSHB H8577a / Strong’s H8565!)`
   - **Source Verification:** In `BrownDriverBriggs.xml`, `w.be.ac` (`תַּנִּין`) has no Roman numeral and lists *serpent, dragon, sea-monster*; `תַּן` (*jackal*) is a separate BDB entry (`Strong’s H8565`), while `Ps.xml` tags `91.13` as `8577 b` and `44.20` (`תַּנִּים`) as `8577 a`.

### B. Cross-Reference, NT Versification & Editorial Precision (`5` Edits)
6. **`PSA 95:9` (`ch_95.json`, `exegetical_note`):**
   - **Before:** `which pulls ‘forty years’ from the start of v. 10 into v. 9!`
   - **After:** `syntactically pulling ‘forty years’ (placed at the start of Heb 3:10 in SR-GNT/standard versification) onto ‘saw my works’!`
7. **`PSA 95:10` (`ch_95.json`, `exegetical_note`):**
   - **Before:** `Heb 3:9–10 shifts τεσσεράκοντα ἔτη onto v. 9 (‘saw my works for forty years’)`
   - **After:** `Heb 3:9–10 connects τεσσεράκοντα ἔτη (opening v. 10 in SR-GNT versification) backward onto v. 9 (‘saw my works for forty years’)`
   - **Source Verification (`#6–#7`):** In `sources/SR/SR.tsv`, `58003009` ends at `καὶ εἶδον τὰ ἔργα μου,` and `58003010` opens with `τεσσεράκοντα ἔτη. Διὸ προσώχθισα τῇ γενεᾷ ταύτῃ...`.
8. **`PSA 96:13` (`ch_96.json`, `exegetical_note`):**
   - **Before:** `crowns the psalm with colon 3–4`
   - **After:** `crowns the psalm with cola 3–4`
9. **`PSA 97:2` (`ch_97.json`, `exegetical_note`):**
   - **Before:** `verbatim echo of Ps 89:15`
   - **After:** `echo of Ps 89:15 (adapting 2ms כִּסְאֶךָ to 3ms כִּסְאוֹ)`
   - **Source Verification:** `Ps.89.15` reads `צֶדֶק וּמִשְׁפָּט מְכוֹן כִּסְאֶךָ` (2ms suffix) vs. `Ps.97.2` `כִּסְאוֹ` (3ms suffix).
10. **`PSA 97:4` (`ch_97.json`, `exegetical_note`):**
    - **Before:** `Verbatim echo of Ps 77:19a (הֵאִירוּ בְרָקִים תֵּבֵל,`
    - **After:** `Echo of Ps 77:19b (הֵאִירוּ בְרָקִים תֵּבֵל, here with suffix בְרָקָיו ‘his lightnings’;`
    - **Source Verification:** `Ps.77.19` opens with `קוֹל רַעַמְךָ בַּגַּלְגַּל` (`19a`); `הֵאִירוּ בְרָקִים תֵּבֵל` is **`19b`** (and `97:4` adapts `בְרָקִים` → `בְרָקָיו`).

### C. `Ps.xml` `x-paseq` Preceding-Word Precision (`22` Verses Enriched!)

All `22` `x-paseq` occurrences previously carried a generic note (`WLC marks a Masoretic paseq...`) without naming the exact preceding Hebrew word. Every marker was verified directly against `sources/morphhb/wlc/Ps.xml` and enriched verbatim:

| # | Ref | Verified `Ps.xml` (`prev ׀ next`) | Updated Note Phrase |
|---:|---|---|---|
| 11 | `90:2` | `בְּטֶ֤רֶם ׀ הָ֘רִ֤ים` | `WLC marks a Masoretic paseq after בְּטֶרֶם.` |
| 12 | `90:10` | `בִּגְבוּרֹ֨ת ׀ שְׁמ֘וֹנִ֤ים` | `WLC marks a Masoretic paseq after בִּגְבוּרֹת in this 4-colon verse.` |
| 13 | `90:17` | `וִיהִ֤י ׀ נֹ֤עַם` | `WLC marks a Masoretic paseq after וִיהִי in this closing tricolon.` |
| 14 | `91:4` | `בְּאֶבְרָת֨וֹ ׀ יָ֣סֶךְ` | `WLC marks a Masoretic paseq after בְּאֶבְרָתוֹ in this tricolon.` |
| 15 | `91:7` | `מִצִּדְּךָ֨ ׀ אֶ֗לֶף` | `WLC marks a Masoretic paseq after מִצִּדְּךָ in this tricolon.` |
| 16 | `91:15` | `יִקְרָאֵ֨נִי ׀ וְֽאֶעֱנֵ֗הוּ` | `WLC marks a Masoretic paseq after יִקְרָאֵנִי in this tricolon.` |
| 17 | `92:8` | `רְשָׁעִ֨ים ׀ כְּמ֥וֹ` | `WLC marks a Masoretic paseq after רְשָׁעִים in this tricolon.` |
| 18 | `92:10` | `אֹיְבֶ֡יךָ ׀ יְֽהוָ֗ה` | `WLC marks a Masoretic paseq after אֹיְבֶיךָ;` |
| 19 | `93:3` | `נְהָר֨וֹת ׀ יְֽהוָ֗ה` | `WLC marks a Masoretic paseq after נְהָרוֹת;` |
| 20 | `93:4` | `מִקֹּל֨וֹת ׀ מַ֤יִם` | `WLC marks a Masoretic paseq after מִקֹּלוֹת;` |
| 21 | `93:5` | `עֵֽדֹתֶ֨יךָ ׀ נֶאֶמְנ֬וּ` | `WLC marks a Masoretic paseq after עֵדֹתֶיךָ;` |
| 22 | `94:3` | `רְשָׁעִ֥ים ׀ יְהוָ֑ה` | `WLC marks a Masoretic paseq after רְשָׁעִים;` |
| 23 | `94:12` | `אַשְׁרֵ֤י ׀ הַגֶּ֣בֶר` | `WLC marks a Masoretic paseq after אַשְׁרֵי;` |
| 24 | `94:14` | `כִּ֤י ׀ לֹא` | `WLC marks a Masoretic paseq after כִּי;` |
| 25 | `94:17` | `כִּמְעַ֓ט ׀ שָֽׁכְנָ֖ה` | `WLC marks a Masoretic paseq after כִּמְעַט;` |
| 26 | `94:23` | `עֲלֵיהֶ֨ם ׀ אֶת` | `WLC marks a Masoretic paseq after עֲלֵיהֶם;` |
| 27 | `95:10` | `שָׁנָ֨ה ׀ אָ֘ק֤וּט` | `WLC marks a Masoretic paseq after שָׁנָה in this tricolon.` |
| 28 | `96:5` | `כִּ֤י ׀ כָּל` | `WLC marks a Masoretic paseq after כִּי;` |
| 29 | `96:10` | `בַגּוֹיִ֨ם ׀ יְה֘וָ֤ה` | `WLC marks a Masoretic paseq after בַגּוֹיִם;` |
| 30 | `96:13` | `יְהוָ֨ה ׀ כִּ֬י` | `WLC marks a Masoretic paseq after יְהוָה;` |
| 31 | `97:7` | `יֵבֹ֤שׁוּ ׀ כָּל` | `WLC marks a Masoretic paseq after יֵבֹשׁוּ in this tricolon.` |
| 32 | `97:8` | `וַתִּשְׂמַ֨ח ׀ צִיּ֗וֹן` | `WLC marks a Masoretic paseq after וַתִּשְׂמַח;` |

---

## 3. Verified Apparatus, Lexical, Frequency & Parallel Checks (No Further Edits Needed)

- **Swete LXX `Psa 89–96`:** All `113/113` verses verified directly from `sources/LXX-Swete-1930/` CSVs (`100%` NFC, `0` bare OXIA). `93:3`, `94:7`, and `97:12` cleanly omit Swete editorial `⸆` / `⸂⸆⸃` sigla with zero Greek word discrepancies.
- **NT Citations (`sources/SR/SR.tsv`):**
  - `90:4` → `2 Pet 3:8` (`61003008`): exact verbatim match (`μία ἡμέρα παρὰ Κυρίῳ ὡς χίλια ἔτη, καὶ χίλια ἔτη ὡς ἡμέρα μία`).
  - `91:11–12` → `Matt 4:6` (`40004006`), `Luke 4:10–11` (`42004010–11`): exact verbatim matches.
  - `91:13` → `Luke 10:19` (`42010019`): exact (`τοῦ πατεῖν ἐπάνω ὄφεων καὶ σκορπίων`).
  - `94:11` → `1 Cor 3:20` (`46003020`): exact verbatim match (`Κύριος γινώσκει τοὺς διαλογισμοὺς τῶν σοφῶν, ὅτι εἰσὶν μάταιοι`).
  - `94:14` → `Rom 11:2` (`45011002`): exact (`Οὐκ ἀπώσατο ὁ Θεὸς τὸν λαὸν αὐτοῦ`).
  - `95:7–11` → `Heb 3:7–11; 3:15; 4:3, 5, 7` (`58003007–11, 15; 58004003, 5, 7`): exact matches (with `95:9–10` `τεσσεράκοντα ἔτη` versification clarified above).
  - `96:5` → `1 Cor 10:20` (`46010020`): exact (`δαιμονίοις`).
  - `97:7` → `Heb 1:6` (`58001006`): exact verbatim match (`Καὶ προσκυνησάτωσαν αὐτῷ πάντες ἄγγελοι Θεοῦ`).
  - `97:9` → `Phil 2:9` (`50002009`): exact shared verb (`ὑπερύψωσεν`).
- **WLC Frequency / Hapax Verification Across All `39` Canonical Books (Excluding `x-ketiv` & `VerseMap.xml`):**
  - `90:10` `H7296` (`רָהְבָּם`): **`1`** (`Ps.90.10` — true biblical hapax!)
  - `91:4` `H5507` (`סֹחֵרָה`): **`1`** (`Ps.91.4` — true biblical hapax!)
  - `91:8` `H8011` (`שִׁלֻּמַת`): **`1`** (`Ps.91.8` — true biblical hapax!)
  - `92:12` `H7790` (`בְּשׁוּרָי`): **`1`** (`Ps.92.12` — true biblical hapax!)
  - `93:3` `H1796` (`דָּכְיָם`): **`1`** (`Ps.93.3` — true biblical hapax!)
  - `95:4` `H4278` (`מֶחְקְרֵי`): **`1`** (`Ps.95.4` — true biblical hapax!)
  - `94:4` `H559` (`אָמַר`) Hithpael (`יִתְאַמְּרוּ`): **`1`** (`Ps.94.4` — sole Hithpael in the Hebrew Bible!)
  - `90:5` `H2229` (`זָרַם`): **`2`** (`Ps.77.18`, `Ps.90.5` — exact!)
  - `94:19` `H8312` (`שַׂרְעַפִּי`): **`2`** (`Ps.94.19`, `Ps.139.23` — exact!)
  - `90:9` `H1899` (`הֶגֶה`): **`3`** (`Ezek.2.10`, `Job.37.2`, `Ps.90.9` — exact!)
  - `90:15` `יְמוֹת` (`H3117`) + `שְׁנוֹת` (`H8141`) co-occurrence: **`2`** (`Deut.32.7`, `Ps.90.15` — exact!)
- **OT Parallel Verification (`PSA 96` ↔ `1 Chr 16:23–33`):** All WLC textual comparisons verified verbatim, including Codex Vaticanus’s genuine omission of `1 Chr 16:24` (`1Ch.16:24` empty in Swete CSV) and `1 Chr 16:26` reading `εἴδωλα` vs. Swete `Psa 95:5` `δαιμόνια`.
- **All `31` Remaining BDB Roman-Numeral Citations Verified Against `BrownDriverBriggs.xml`:**
  - `חוּל I` (`90:2; 97:4`), `מָלַל III` (`90:6`), `חֶסֶד I` (`90:14; 92:3; 94:18`), `עָנָה III` (`90:15; 94:5`), `לוּן I` (`91:1`), `מְצוּדָה II` (`91:2`), `סָכַךְ I` (`91:4`), `צִנָּה III` (`91:4`), `חָשַׁק I` (`91:14`), `עָנָה I` (`91:15`), `צָרָה I` (`91:15`), `נֵבֶל II` (`92:4`), `בָּלַל I` (`92:11`), `בָּעַר II` (`94:8`), `עָזַב I` (`94:14`), `שָׁעַע II` (`94:19`), `מַסָּה II` (`95:8`), `הָלַל II` (`96:4; 97:7`), `יַעַר I` (`96:12`), `צַר III` (`97:3`).
- **WLC `n="c"` Notes Verified:** `94:9, 13; 97:10, 11` (all `4/4` noted accurately).
- **DSS Bound Check:** `91:6` cites `11QPsApᵃ` (`11Q11`, col. VI) accurately as preserving Psalm 91 alongside exorcistic hymns without claiming an unverified `שד` ink reading.
- **Psalm 92 Symmetry:** `92:1` prose heading + `15` poetic vv (`vv. 2–8` = `7`, `92:9` midpoint with 4th of 7 `H3068` occurrences, `vv. 10–16` = `7`).

---

## 4. Post-Edit Verification Results

- **`verify_wisdom.verify_range("PSA", range(90, 98))`:**
  - `chapters: 8`, `verses: 113`, `h3068: 44`, `h3069: 0`, `h3050: 2`, `oav_yhwh: 44`, `olv_yahweh: 44`, `odv_yahweh: 44`, `poetry: 112`, `sheol_ok: 0`, `kq_ok: 2/2`, `kq_pairs: 2`, `auditor_ok: 0`.
  - `issues`: **ONLY the `8` expected `missing auditor_model` notices** (`PSA 90..97`); `warnings: []`, `info: []`.
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`ch_90`–`ch_97`):**
  - **`errs=[], warns=[]` on all `8` chapters** (`auditor=''` preserved on all `8`).
- **Custom Verification (`final_verify_b17.py`):**
  - `paseq_ok = 22/22`, `0` remaining `BDB רָנַן I`, `0` bare OXIA, `100%` NFC `exegetical_note` fields, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions, `8/8` empty `auditor_model`.

**Pass 2A Result: PASS (with `32` surgical source-verified edits applied). Ready for Pass 2B / Pass 3.**
