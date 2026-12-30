# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B18: Chapters 98–104

- **Scope:** `PSA 98–104` (`7` chapters, `117` MT verses, `935` WLC tokens [`932` non-ketiv + `3` `x-ketiv`]; Enthronement & royal ethics `98–101` [`9, 9, 5, 8` vv], penitential lament `102` [`29` vv], covenant blessing `103` [`22` vv], creation hymn `104` [`35` vv] closing with the **Bible’s first `הַלְלוּ־יָהּ` at `104:35`!**)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md` (§1, §2, §4–§7)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on all `7` chapters** (`ch_98.json`–`ch_104.json`; Pass 2A only — awaiting Pass 2B / Pass 3)
- **Primary Sources Verified:**
  - **MT / WLC:** `data/ot/PSA/ch_98..104.json` & `sources/morphhb/wlc/Ps.xml` (all `24` `x-paseq` markers across `23` vv, `3` Ketiv/Qere pairs, `6` genuine `2fs` suffixes at `103:3–5`, `15` paragogic `-ûn` verbs in Ps `104`, and all divine-name tallies)
  - **Swete LXX (1909–1930, `Psa 97–103`):** Direct lookup from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`MT 98–104` → **`Swete 97–103`**, `(ch - 1, v)` — **zero reliance** on corrupted `data/ot/PSA/ch_*.json` `lxx_text`!), plus `Swete 104:1` check for `Ἁλληλουιά`
  - **BDB (1906) & Strong’s (1894):** `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` Roman-numeral verification on every citation) & `HebrewStrong.xml`
  - **WLC Frequency / Hapax Audit:** All `39` canonical OT XML files in `sources/morphhb/wlc/*.xml` (excluding `x-ketiv` tokens and `VerseMap.xml` to avoid K/Q double counts)
  - **NT Citations:** `sources/SR/SR.tsv` (`Heb 1:10–12` at `102:26–28`; `Heb 1:7` at `104:4`)
  - **DSS Bounds:** Zero unverified Qumran fragment/ink claims introduced

---

## 1. Summary Verdict & Batch B18 Hard Locks

| Gate / Hard Lock | Expected (`brief_PSA.md`) | Verified Value | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `7` / `117` / `935` | `7` (`9+9+5+8+29+22+35`) / `117` / `935` (`932` non-ketiv + `3` `x-ketiv`) | **PASS** |
| **`H3068` (`יְהֹוָה`)** | **`47`** (`OAV`: `47 YHWH`, `OLV/ODV`: `47 Yahweh`, `0` `LORD`, incl. `1×` in `102:1` heading) | `98`: `6` (`1, 2, 4, 5, 6, 9`), `99`: `7` (`1, 2, 5, 6, 8, 9×2`), `100`: `4` (`1, 2, 3, 5`), `101`: `2` (`1, 8`), `102`: `8` (`1, 2, 13, 16, 17, 20, 22, 23`), `103`: `11` (`1, 2, 6, 8, 13, 17, 19, 20, 21, 22×2`), `104`: `9` (`1×2, 16, 24, 31×2, 33, 34, 35`) = **`47`**; `0` all-caps `LORD` | **PASS** |
| **`H3069`** | `0` | `0` | **PASS** |
| **`H3050` (*Yah*)** | **`2`** (`102:19` non-impv → `Yah` ×3; `104:35` **first `הַלְלוּ־יָהּ` in Bible** → `Praise Yah!` / `Hallelujah!`) | `102:19` (`יְהַלֶּל־יָהּ` → `Yah` across `OAV`/`OLV`/`ODV`); `104:35` (`הַלְלוּ־יָהּ` → `Praise Yah!` in `OAV`/`OLV`, `Hallelujah!` in `ODV`) = **`2`** | **PASS** |
| `Sheol` / `Selah` | `0` / `0` | `0` / `0` | **PASS** |
| **Prose vs. Poetry** | `1` prose (`102:1`) / **`116` poetry** (`98:1, 100:1, 101:1, 103:1` Cat B; `99, 104` Cat C) | `1` prose (`102:1`, `is_poetry: false`, `0` `\n`, `1× H3068`) / `116` poetry (`l_oav == l_olv == l_odv >= 2` exact parity on all `116` vv) | **PASS** |
| **Ketiv / Qere** | `3/3` (`100:3` `ולא`/`וְלוֹ`, `101:5` `מלושני`/`מְלָשְׁנִי`, `102:24` `כחו`/`כֹּחִי`) | `3/3` — *Qere* in all main tiers; both K & Q verbatim in `exegetical_note` | **PASS** |
| **Genuine `2fs` (`103:3–5`)** | `6×` addressing feminine `נַפְשִׁי` (*my soul*) | `6/6` confirmed in `Ps.xml` (`103:3` `עֲוֺנֵכִי`, `תַּחֲלֻאָיְכִי`; `103:4` `חַיָּיְכִי`, `הַמְעַטְּרֵכִי`; `103:5` `עֶדְיֵךְ`, `נְעוּרָיְכִי`) | **PASS** |
| **BDB Roman-Numeral Homonyms** | All `40` citations match `BrownDriverBriggs.xml` `mod=` | **`2` genuine errors fixed (`102:24` & `103:20`: `BDB כֹּחַ I` → `BDB כֹּחַ II`, `OSHB H3581b`); all other `38` exact** | **PASS (Edited)** |
| **Strong’s / Hapax Precision** | Accurate OT counts (no K/Q double counts) | **`4` precision edits (`101:3` `H7750`, `102:10` `H8249` vs `H8250`, `102:18` `H6199` vs `H6176`, `104:15` `H6670b` vs `H6670a`)** | **PASS (Edited)** |
| **`x-paseq` Apparatus (`Ps.xml`)** | `24` markers across `23` vv | **Enriched from `0/24` explicitly named words to `24/24` exact preceding words verified against `Ps.xml` (incl. `2×` at `104:35`)** | **PASS (Edited)** |
| **Swete Greek (`Psa 97–103`)** | `100%` NFC, `0` bare OXIA, exact text | `117/117` verified directly from Swete CSVs (`98:9` & `104:26` cleanly note `LXX-B` omissions; `104:35` vs `105:1` `Ἁλληλουιά` shift verified; `100%` NFC, `0` bare OXIA) | **PASS** |
| **NT Citations (`SR.tsv`)** | `Heb 1:10–12` (`102:26–28`), `Heb 1:7` (`104:4`) | Verbatim match confirmed against `sources/SR/SR.tsv` (`58001010–12`, `58001007`) | **PASS** |
| **Literary Fidelity Polish** | Remove unstated qualifier | `1` surgical polish at `104:31` `OLV` (`in all his works—` → `in his works—`, matching MT `בְּמַעֲשָׂיו`) | **PASS (Edited)** |
| **Hygiene Gates** | Balanced curly quotes, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions | `0` hygiene issues across all `117` vv *(note `99:6` and `103:7` single apostrophes are plural possessive `Moses’`)* | **PASS** |
| **`auditor_model`** | Keep `""` on all `7` chapters | `""` on `ch_98.json`–`ch_104.json` | **PASS** |

---

## 2. Itemized Surgical Edits Applied (`30` Replacements Across `7` Chapters)

### A. BDB Roman-Numeral Homonym Errors (`2` Genuine Fixes)
1. **`PSA 102:24` (`ch_102.json`, `exegetical_note`):**
   - **Before:** `H3581 BDB כֹּחַ I ‘strength’—never OSHB homograph ‘chameleon’!`
   - **After:** `OSHB H3581b, BDB כֹּחַ II ‘strength’—never homograph כֹּחַ I ‘chameleon’!`
2. **`PSA 103:20` (`ch_103.json`, `exegetical_note`):**
   - **Before:** `BDB כֹּחַ I H3581 ‘strength’—never OSHB homograph ‘chameleon’!`
   - **After:** `BDB כֹּחַ II ‘strength’ (OSHB H3581b)—never homograph כֹּחַ I ‘chameleon’!`
   - **Source Verification (`#1–#2`):** In `BrownDriverBriggs.xml`, `k.bb.ae` (`כֹּחַ`, `mod="I"`) is *chameleon* and **`k.bd.ab`** (`כֹּחַ`, **`mod="II"`**) is *strength; power*. Both `Ps.102.24` and `Ps.103.20` are tagged `lemma="3581 b"` in `Ps.xml`.

### B. Strong’s / Hapax / Frequency Disambiguation (`4` Edits)
3. **`PSA 101:3` (`ch_101.json`, `exegetical_note`):**
   - **Before:** `biblical hapax plural סֵטִים (from root שׂוּט, ‘swerve, fall away,’ BDB H7750:`
   - **After:** `rare absolute plural סֵטִים (only here in this form; root שׂוּט, ‘swerve, fall away,’ BDB H7750, occurs 2× with construct participle וְשָׂטֵי in Ps 40:5:`
   - **Source Verification:** Across all `39` canonical WLC XMLs, `H7750` occurs `2×` (`Ps 40:5` `וְשָׂטֵי`; `Ps 101:3` `סֵטִים`).
4. **`PSA 102:10` (`ch_102.json`, `exegetical_note`):**
   - **Before:** `while rare plural-form שִׁקֻּוַי (‘my drink,’ H8249, occurring only here, Hos 2:7, and Prov 3:8)`
   - **After:** `while rare plural-form שִׁקֻּוַי (‘my drink,’ H8249 [1×], grouped in BDB under שִׁקּוּי with Hos 2:7 and Prov 3:8, OSHB H8250)`
   - **Source Verification:** `Ps 102:10` is tagged `8249` (`1×` OT), whereas `Hos 2:7` (`וְשִׁקּוּיָי`) and `Prov 3:8` (`וְשִׁקּוּי`) are tagged `8250` (`שִׁקּוּי`).
5. **`PSA 102:18` (`ch_102.json`, `exegetical_note`):**
   - **Before:** `הָעַרְעָר (‘the stripped bare, destitute one,’ BDB H6199, recurring only in Jer 17:6 as a desert bush`
   - **After:** `הָעַרְעָר (‘the stripped bare, destitute one,’ BDB H6199, 1× in OT; cf. cognate bush/juniper noun עֲרוֹעֵר/עַרְעָר, H6176, in Jer 17:6 and 48:6`
   - **Source Verification:** `H6199` occurs only at `Ps 102:18` (`1×`); `Jer 17:6` (`כְּעַרְעָר`) and `Jer 48:6` (`כַּעֲרוֹעֵר`) are both tagged `H6176`.
6. **`PSA 104:15` (`ch_104.json`, `exegetical_note`):**
   - **Before:** `biblical hapax Hiphil infinitive לְהַצְהִיל from BDB צָהַל II (‘make shining,’ H6670`
   - **After:** `biblical hapax Hiphil infinitive לְהַצְהִיל from BDB צָהַל II (‘make shining,’ OSHB H6670b, 1× vs. 7× for צָהַל I H6670a`
   - **Source Verification:** `6670 b` occurs `1×` (`Ps 104:15`); `6670 a` occurs `7×` (`Esth 8:15; Isa 10:30; 12:6; 24:14; 54:1; Jer 5:8; 31:7`).

### C. Literary Formal-Equivalence Precision (`1` Edit)
7. **`PSA 104:31` (`ch_104.json`, `literary`):**
   - **Before:** `may Yahweh rejoice in all his works—`
   - **After:** `may Yahweh rejoice in his works—`
   - **Source Verification:** MT reads `בְּמַעֲשָׂיו` without `כָּל` (*all*); `OAV` already reads `in his works—`.

### D. `Ps.xml` `x-paseq` Preceding-Word Precision (`23` Verses / `24` Markers Enriched!)

All `24` `x-paseq` markers in `PSA 98–104` previously carried generic wording (`WLC marks a paseq.` / `WLC marks two paseqs.`) without identifying the preceding Hebrew word. Every marker was verified directly against `sources/morphhb/wlc/Ps.xml` and enriched verbatim:

| # | Ref | Verified `Ps.xml` (`prev ׀ next`) | Updated Note Phrase |
|---:|---|---|---|
| 8 | `98:1` | `לַֽיהוָ֨ה ׀ שִׁ֣יר` | `WLC marks a Masoretic paseq after לַיהוָה.` |
| 9 | `98:3` | `חַסְדּ֨וֹ ׀ וֶֽאֱֽמוּנָתוֹ֮` | `WLC marks a Masoretic paseq after חַסְדּוֹ.` |
| 10 | `98:6` | `לִפְנֵ֤י ׀ הַמֶּ֬לֶךְ` | `WLC marks a Masoretic paseq after לִפְנֵי.` |
| 11 | `99:4` | `בְּיַעֲקֹ֤ב ׀ אַתָּ֬ה` | `WLC marks a Masoretic paseq after בְּיַעֲקֹב.` |
| 12 | `99:6` | `וְאַהֲרֹ֨ן ׀ בְּֽכֹהֲנָ֗יו` | `WLC marks a Masoretic paseq after וְאַהֲרֹן.` |
| 13 | `100:4` | `שְׁעָרָ֨יו ׀ בְּתוֹדָ֗ה` | `WLC marks a Masoretic paseq after שְׁעָרָיו.` |
| 14 | `101:2` | `אַשְׂכִּ֤ילָה ׀ בְּדֶ֬רֶךְ` | `WLC marks a Masoretic paseq after אַשְׂכִּילָה.` |
| 15 | `101:3` | `אָשִׁ֨ית ׀ לְנֶ֥גֶד` | `WLC marks a Masoretic paseq after אָשִׁית.` |
| 16 | `101:5` | `בַסֵּ֨תֶר ׀ רֵעֵהוּ֮` | `WLC marks a Masoretic paseq after בַסֵּתֶר.` |
| 17 | `101:6` | `עֵינַ֤י ׀ בְּנֶֽאֶמְנֵי` | `WLC marks a Masoretic paseq after עֵינַי.` |
| 18 | `101:7` | `יֵשֵׁ֨ב ׀ בְּקֶ֥רֶב` | `WLC marks a Masoretic paseq after יֵשֵׁב.` |
| 19 | `102:3` | `פָּנֶ֨יךָ ׀ מִמֶּנִּי֮` | `WLC marks a Masoretic paseq after פָּנֶיךָ.` |
| 20 | `102:20` | `מִשָּׁמַ֤יִם ׀ אֶל` | `WLC marks a Masoretic paseq after מִשָּׁמַיִם.` |
| 21 | `102:27` | `הֵ֤מָּה ׀ יֹאבֵדוּ֮` | `WLC marks a Masoretic paseq after הֵמָּה.` |
| 22 | `103:1` | `לְדָוִ֨ד ׀ בָּרֲכִ֣י` | `WLC marks a Masoretic paseq after לְדָוִד.` |
| 23 | `103:17` | `יְהוָ֨ה ׀ מֵעוֹלָ֣ם` | `WLC marks a Masoretic paseq after יְהוָה.` |
| 24 | `103:22` | `יְהוָ֨ה ׀ כָּֽל` | `WLC marks a Masoretic paseq after יְהוָה.` |
| 25 | `104:8` | `זֶ֤ה ׀ יָסַ֬דְתָּ` | `WLC marks a Masoretic paseq after זֶה.` |
| 26 | `104:14` | `חָצִ֨יר ׀ לַבְּהֵמָ֗ה` | `WLC marks a Masoretic paseq after חָצִיר.` |
| 27 | `104:15` | `וְיַ֤יִן ׀ יְשַׂמַּ֬ח` | `WLC marks a Masoretic paseq after וְיַיִן.` |
| 28 | `104:24` | `מַעֲשֶׂ֨יךָ ׀ יְֽהוָ֗ה` | `WLC marks a Masoretic paseq after מַעֲשֶׂיךָ.` |
| 29 | `104:25` | `זֶ֤ה ׀ הַיָּ֥ם` | `WLC marks a Masoretic paseq after זֶה.` |
| 30 | `104:35` | `חַטָּאִ֨ים ׀ מִן` & `וּרְשָׁעִ֤ים ׀ ע֤וֹד` | `WLC marks two Masoretic paseqs: after חַטָּאִים and after וּרְשָׁעִים.` |

*(Note: During editing of `ch_101.json`, Swete parentheticals for `vv. 2, 3, 5, 6, 7` were immediately restored verbatim from `sources/LXX-Swete-1930/` CSVs and verified 1:1 against the source CSVs.)*

---

## 3. Verified Apparatus, Lexical, Frequency & NT Checks (No Further Edits Needed)

- **Swete LXX `Psa 97–103`:** All `117/117` verses verified directly from `sources/LXX-Swete-1930/` CSVs (`100%` NFC, `0` bare OXIA). `98:9` (`Swete 97:9` `⸂⸆⸃`), `102:25` (`ἀνάγγειλόν μοι` at end of `101:24`), `104:26` (`Swete 103:26` omitting opening colon), and `104:35` (`Swete 103:35` omitting `Ἁλληλουιά`, placed at `Swete 104:1`) all confirmed verbatim. Minor accent note: `Swete 102:1` CSV carries acute `τό ὄνομα` before vowel; `ch_103.json` prints standard grave `τὸ ὄνομα` — retained as clean editorial normalization.
- **NT Citations (`sources/SR/SR.tsv`):**
  - `102:26–28` → **`Heb 1:10–12`** (`58001010–12`): exact verbatim matches confirmed (`Σὺ κατʼ ἀρχάς, ˚Κύριε, τὴν γῆν ἐθεμελίωσας...`; `Αὐτοὶ ἀπολοῦνται... ὡς ἱμάτιον καὶ ἀλλαγήσονται· σὺ δὲ ὁ αὐτὸς εἶ, καὶ τὰ ἔτη σου οὐκ ἐκλείψουσιν.`).
  - `104:4` → **`Heb 1:7`** (`58001007`): exact verbatim match confirmed (`Ὁ ποιῶν τοὺς ἀγγέλους αὐτοῦ πνεύματα, καὶ τοὺς λειτουργοὺς αὐτοῦ πυρὸς φλόγα`).
- **OT Frequency / Hapax / Superscription Checks (`39` Canonical WLC XMLs, excl. `x-ketiv`):**
  - `98:1` sole psalm headed solely by `מִזְמוֹר` (all 15 other `מִזְמוֹר`-initial psalms continue with an attribution/liturgical modifier) — **verified**.
  - `99:1` `H5120` `תָּנוּט` (`נוּט`): `1×` OT — **verified hapax**.
  - `100:1` `מִזְמוֹר לְתוֹדָה`: unique heading in Psalter — **verified**.
  - `101:5` `H3960` `לָשַׁן`: `2×` OT (`Ps 101:5` *Qere* + `Prov 30:10`) — **verified**.
  - `102:21` `H8546` `תְּמוּתָה`: `2×` OT (`Ps 79:11; 102:21`) — **verified**.
  - `103:1` `H7130` `קֶרֶב` plural (`קְרָבַי`): `1×` OT — **verified sole plural**.
  - `103:18` `H6490` `פִּקּוּדִים`: `24×` OT total, **`21×` in `Ps 119`** — **verified**.
  - `104:3` `H7398` `רְכוּב`: `1×` OT — **verified hapax**.
  - `104:7` paragogic `-ûn` count across `Ps 104`: **`15×` `/Sn` forms** (`7 [2×], 9 [2×], 10, 22 [2×], 26, 27, 28 [2×], 29 [3×], 30`; `104:12` `יִשְׁכּוֹן` is regular `3ms`, correctly excluded!) — **verified exact**.
  - `104:12` `H6073` `עֳפָאיִם`: `1×` OT (Hebrew hapax; Aramaic cognate `עֳפִי` `H6074` in `Dan 4:9`) — **verified**.
  - `104:29` `תֹּסֵף` tagged `lemma="622"` (`אָסַף`, not `יָסַף`) — **verified**.
  - `104:35` `הַלְלוּ־יָהּ`: **first imperative occurrence in the Bible** (`102:19` is first non-imperative `יְהַלֶּל־יָהּ`) — **verified**.
  - `104:18` `shelter` & `104:26` `Leviathan` hard locks confirmed across all 3 tiers.

---

## 4. Post-Edit Automated Verification Summary

- **`verify_wisdom.verify_range("PSA", range(98, 105))`:**
  - `chapters: 7`, `verses: 117`, `h3068: 47`, `h3069: 0`, `h3050: 2`, `oav_yhwh: 47`, `olv_yahweh: 47`, `odv_yahweh: 47`, `poetry: 116`, `sheol_ok: 0`, `kq_ok: 3/3`, `auditor_ok: 0`
  - `warnings: []`, `info: []`
  - `issues`: **ONLY the `7` expected `missing auditor_model` notices** (`PSA 98`–`PSA 104`)
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `ch_98`: `errs=[], warns=[], auditor_model=''`
  - `ch_99`: `errs=[], warns=[], auditor_model=''`
  - `ch_100`: `errs=[], warns=[], auditor_model=''`
  - `ch_101`: `errs=[], warns=[], auditor_model=''`
  - `ch_102`: `errs=[], warns=[], auditor_model=''`
  - `ch_103`: `errs=[], warns=[], auditor_model=''`
  - `ch_104`: `errs=[], warns=[], auditor_model=''`
- **Custom Checks:** `24/24` `x-paseq` preceding words `OK_WORD`, `0` BDB `mod=` mismatches, `0` non-NFC Greek, `0` bare OXIA, `0` ASCII quotes, `0` unbalanced quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions.
