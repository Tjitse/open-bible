# Wave 3 Pass 2A — Lexical, Grammatical & Text-Critical Fidelity Audit: Genesis 26–30 (`GEN 26–30`)

- **Corpus Audited:** `json/ot/GEN/ch_26.json` – `ch_30.json` (5 chapters, **15 pericopes**, **181 verses**: `35 + 46 + 22 + 35 + 43`)
- **Primary Source Base:** Westminster Leningrad Codex (WLC) / Open Scriptures Hebrew Bible (`data/ot/GEN/ch_26.json` – `ch_30.json`)
- **Secondary Witnesses Verified:** Henry Barclay Swete Septuagint (`LXX`, Codex Alexandrinus base in `data/ot/GEN/ch_26.json` – `ch_30.json`), Samaritan Pentateuch (`SP`), and verified Qumran Dead Sea Scrolls (`4QpaleoGenᵐ` / `4Q12` and `4QGen-Exodᵃ` / `4Q1`, plus clearly distinguished non-biblical composition `4Q364` / `4QRPᵇ`)
- **Governance:** `CHARTER.md` v2.0 (Section 5: Old Testament Governance), `data/ot/glossary_pentateuch.json` (83 locked entries), and `data/ot/GEN/brief_26_36.md`
- **Final Automated Audit Status:** **`PASS` — 5/5 chapters, `0 errors, 0 warnings`** via `pipeline/export_bible.py:audit_ot_chapter`
- **Surgical Edits Applied:** **2 targeted verbatim Swete LXX citation-precision edits** across 2 files (`ch_28.json` v. `3`; `ch_30.json` v. `42`; see §7)

---

## 1. Executive Summary

Genesis 26–30 exhibits exceptional lexical, morphological, poetic, and text-critical fidelity across all 181 verses and all three synchronized tiers (`OAV`, `OLV`, `ODV`). Every hard Charter gate passed with zero defects on baseline check and post-edit re-verification:
- **Divine Name (`H3068`):** **21/21** exact (`7 + 3 + 4 + 4 + 3 = 21×`; `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, **0** all-caps `LORD`; `H3069`: `0×`, `H136`: `0×`, `H113`: `0×`).
- **Divine Epithet (`אֵל שַׁדַּי`, `H410 + H7706`):** **1/1** (`28:3`) locked as **`God Almighty`** across all tiers (`OAV` adds `[El Shaddai]`).
- **Poetic Lineation:** `is_poetry: true` with explicit `\n` cola breaks strictly on **`27:27–29, 27:39–40`** (**5 verses**); remaining **176 verses** `is_poetry: false` with zero embedded `\n`.
- **Masoretic *Ketiv/Qere* Pairs:** All **3/3** pairs (`27:3`, `27:29`, `30:11`) follow *Qere* in main tiers and thoroughly document *Ketiv* (plus Swete LXX `Ἐν τύχῃ` at `30:11`) in `exegetical_note`.
- **Wordplays, Sanctuaries & Tribal Etymologies:** `26:8` `צָחַק`, `26:20–22` Esek/Sitnah/Rehoboth, `26:33` Shibah/Beersheba, `27:36` `יַעֲקֹב`/`וַיַּעְקְבֵנִי` + `בְּכֹרָתִי`/`בִּרְכָתִי`, `28:12` `סֻלָּם` (with exact project NT `JHN 1:51` Greek citation), `28:18, 22` `מַצֵּבָה`, `28:19` Bethel/Luz, `29:32–35` (Reuben–Judah), `30:6–24` (Dan–Joseph + Dinah), and `30:35–42` breeding/wordplay idioms all verified accurate.
- **OSHB Homograph & Morphological Mis-Tag Overrides:** **100%** cleanly overridden across all tiers, including **all 11** pausal 2ms tokens (`10× Sp2fs` + **`1× Sp3fs`** at `26:28` idx=17), verified genuine 2fs forms (`30:2, 14, 15` [3×]), and **`30:2` `אַף`** (`H639`, `HTa` mis-tag).
- **Verified DSS Bounds:** Zero fabricated or lacunose scroll citations; `4QpaleoGenᵐ` (`26:21–28`) and `4QGen-Exodᵃ` (`27:38–39, 42–43`) strictly respected; `4Q364` consistently labeled non-biblical *Reworked Pentateuch B*; zero biblical Qumran scrolls affirmed for `GEN 28–30`.
- **Hard Formatting & Clean-Room Gates:** `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `100%` balanced curly quotes (chapter-level multi-verse discourse nesting and every `exegetical_note`), `0` stray markdown asterisks in `exegetical_note`, `0` `shall` in `ODV`, `0` prohibited commercial acronyms.

Only **two minor verbatim Swete LXX citation-precision fixes** (`28:3`, `30:42`) were needed so every Greek quotation omits zero internal particles.

---

## 2. Divine Name & Title Audit (`H3068` = `21×` Exact)

| Chapter | Verses | WLC `H3068` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | `H3069` | `H136` | `H113` | `H430` | `H410` / `H7706` | All-Caps `LORD` | Exact `H3068` Verses |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`GEN 26`** | 35 | **7** | 7 | 7 | 7 | 0 | 0 | 0 | 1 | 0 / 0 | 0 | `26:2, 12, 22, 24, 25, 28, 29` |
| **`GEN 27`** | 46 | **3** | 3 | 3 | 3 | 0 | 0 | 0 | 2 | 0 / 0 | 0 | `27:7, 20, 27` |
| **`GEN 28`** | 22 | **4** | 4 | 4 | 4 | 0 | 0 | 0 | 8 | 1 / 1 | 0 | `28:13` (2×), `16, 21` |
| **`GEN 29`** | 35 | **4** | 4 | 4 | 4 | 0 | 0 | 0 | 0 | 0 / 0 | 0 | `29:31, 32, 33, 35` |
| **`GEN 30`** | 43 | **3** | 3 | 3 | 3 | 0 | 0 | 0 | 9 | 0 / 0 | 0 | `30:24, 27, 30` |
| **TOTAL** | **181** | **21** | **21** | **21** | **21** | **0** | **0** | **0** | **20** | **1 / 1** | **0** | **Per-verse 1:1 match across all 3 tiers** |

- **`אֵל שַׁדַּי` (`28:3`):** Locked as **`God Almighty`** in `OLV`/`ODV` and **`God Almighty [El Shaddai]`** in `OAV`. **PASS.**
- **Note-Level `LORD` Mentions:** Appear solely in Charter-rule explanations (`26:2`, `30:24`: *"never all-caps ‘LORD’"*). **PASS.**
- **In-Note Ordinal & Cross-OT Count Verification (checked against WLC):**
  - `26:5`: `H4931`, `H4687`, `H2708`, `H8451` — all confirmed first occurrences in Genesis. **PASS.**
  - `26:12`: `H8180` (`שְׁעָרִים`) — `1×` OT hapax. **PASS.**
  - `26:14`: `H5657` (`עֲבֻדָּה`) — `2×` OT (`GEN 26:14; JOB 1:3`). **PASS.**
  - `26:20`: `H6229` (`עָשַׂק`) — `1×` OT hapax. **PASS.**
  - `26:24`: `H5650` `עַבְדִּי` (*my servant*) — first divine application to a patriarch in Genesis. **PASS.**
  - `26:35`: `H4786` (`מֹרַת`) — `1×` OT hapax; `H7307` (`רוּחַ`) — sole occurrence across `GEN 26–36`. **PASS.**
  - `27:4`: `H4303` (`מַטְעַמִּים`) — `6×` in `GEN 27` (`4, 7, 9, 14, 17, 31`), `2×` elsewhere (`PRO 23:3, 6`). **PASS.**
  - `27:12`: `H8591` (Pilpel `מְתַעְתֵּעַ`) — `2×` OT (`GEN 27:12; 2CH 36:16`). **PASS.**
  - `27:29, 37`: `H1376` (`גְבִיר`) — `2×` OT (`GEN 27:29, 37`). **PASS.**
  - `28:11`: `H4725` (`מָקוֹם`) — `6×` across `28:11–19` (`11` [3×], `16, 17, 19`). **PASS.**
  - `28:12`: `H5551` (`סֻלָּם`) — `1×` OT hapax. **PASS.**
  - `28:18`: `H4676` (`מַצֵּבָה`) — `9×` in Genesis (`28:18, 22; 31:13, 45, 51, 52` [2×]; `35:14, 20`). **PASS.**
  - `28:20`: `H5087` / `H5088` (`נָדַר` / `נֶדֶר`) — first formal vow in Genesis. **PASS.**
  - `29:15`: `עבד` leitwort across `29:15–30` — exact `7×` (`6× H5647` verb + `1× H5656` noun at `29:27`). **PASS.**
  - `30:2–23`: `H430` — exact `9×` in `GEN 30` (`2, 6, 8, 17, 18, 20, 22` [2×], `23`). **PASS.**
  - `30:8, 13, 20, 37`: `H5319` (`1×`), `H837` (`1×`), `H2064` (`1×`), `H2065` (`1×`), `H2082` (`1×`), `H3869` (`1×`), `H6479` (`1×`), `H4286` (`1×`) — all confirmed OT hapaxes. **PASS.**

---

## 3. Poetry, Masoretic *Ketiv/Qere*, Wordplays & Tribal Etymologies

### 3.1 Poetic Lineation Lock (`is_poetry: true` — Strictly 5 Verses)
| Ref | Status |Cola / Structure | Verified All 3 Tiers (`\n`) |
| :--- | :---: | :--- | :---: |
| **`27:27`** | `is_poetry: true` | Prose intro + 2 parallel cola (`scent of my son / field Yahweh blessed`) | **PASS** |
| **`27:28`** | `is_poetry: true` | 3 balanced cola (`dew of heaven / fatness of earth / grain and new wine`) | **PASS** |
| **`27:29`** | `is_poetry: true` | 6 parallel cola (3 bicola: nations, supremacy, Abrahamic echo `12:3`) | **PASS** |
| **`27:39`** | `is_poetry: true` | Prose intro + 2 parallel cola (privative `מִן` inversion of `27:28`) | **PASS** |
| **`27:40`** | `is_poetry: true` | 4 parallel cola (2 bicola: sword/servitude, restlessness/breaking yoke) | **PASS** |
| All other `176v` | `is_poetry: false` | Prose narrative/dialogue; `0` embedded `\n` | **PASS** |

### 3.2 Masoretic *Ketiv / Qere* Pairs (3/3 Exact)
| Ref | *Ketiv* | *Qere* (Main Tiers) | Main-Tier Rendering & Apparatus Check | Status |
| :--- | :--- | :--- | :--- | :---: |
| **`27:3`** | `צידה` (`H6720`) | `צָיִד` (`H6718`) | `OAV`: *hunt game for me* \| `OLV`/`ODV`: *hunt [some] wild game for me*; *Ketiv* noted | **PASS** |
| **`27:29`** | `וישתחו` (3ms) | `וְיִשְׁתַּחֲווּ` (3mp) | Plural *bow down* agreeing with `לְאֻמִּים`; defective 3ms *Ketiv* noted | **PASS** |
| **`30:11`** | `בגד` (*bĕgād*) | `בָּא גָד` (*bāʾ gād*) | `OAV`: *Fortune has come!* \| `OLV`: *Good fortune has come!* \| `ODV`: *Good fortune has arrived!*; *Ketiv* + Swete LXX `Ἐν τύχῃ` noted | **PASS** |

### 3.3 Wordplays, Sanctuaries & Tribal Etymologies
- **`26:8` (`יִצְחָק מְצַחֵק`):** `OAV` *laughing [sporting / caressing]* \| `OLV`/`ODV` *caressing*; `צָחַק` (`H6711`) pun and `21:9; 39:14, 17` parallels documented. **PASS.**
- **`26:20–22, 33` (Wells):** *Esek* (`עָשַׂק`), *Sitnah* (`שָׂטַן`), *Rehoboth* (`רָחַב`), and *Shibah*/*Beersheba* transliterated cleanly with all Hebrew etymologies and Swete LXX translations documented. **PASS.**
- **`27:36` (Jacob Puns):** Both `יַעֲקֹב`/`וַיַּעְקְבֵנִי` (`עָקַב`, `H6117`; LXX `ἐπτέρνικεν`) and the `בְּכֹרָתִי`/`בִּרְכָתִי` (`b-k-r` / `b-r-k`) anagram pun preserved in main tiers and analyzed in `exegetical_note`. **PASS.**
- **`28:12` (`סֻלָּם` + `JHN 1:51`):** Locked as **`stairway`** across all tiers (`OAV`: *stairway [ladder]*); OT hapax, Akkadian *simmiltu* ziggurat-ramp background, Babel `11:4` inversion, Swete LXX `κλίμαξ`, and verbatim project NT `JHN 1:51` Greek (`τοὺς ἀγγέλους τοῦ θεοῦ ἀναβαίνοντας καὶ καταβαίνοντας ἐπὶ τὸν υἱὸν τοῦ ἀνθρώπου`) all verified. **PASS.**
- **`28:18, 22` (`מַצֵּבָה`):** Locked as `pillar [standing-stone]` (`OAV`), `pillar` (`OLV`), `memorial pillar` (`ODV`); legitimate pre-Sinai commemoration distinguished from later Canaanite bans. **PASS.**
- **`29:32–35` (Leah’s 4 Sons):** Reuben (`רְאוּ בֵן` / `רָאָה בְּעָנְיִי`), Simeon (`שָׁמַע`), Levi (`יִלָּוֶה`, overriding *borrow/lend*; MT 3ms `קָרָא` preserved vs. SP/LXX!), Judah (`אוֹדֶה`, overriding *throw/cast/shoot*). **PASS.**
- **`30:6–24` (Dan–Joseph + Dinah):** Dan (`דָּנַנִּי`), Naphtali (`נַפְתּוּלֵי`/`נִפְתַּלְתִּי`), Gad (K/Q #3), Asher (`אָשְׁרִי`/`אִשְּׁרוּנִי`, overriding *go straight*), Issachar (`שָׂכָר`, WLC `יִשָּׂשכָר` verified with unpointed second `ש`!), Zebulun (dual `זְבָדַנִי`/`יִזְבְּלֵנִי`), Dinah (`דִּינָה` + LXX addition), Joseph (`אָסַף`/`יֹסֵף`). **PASS.**

---

## 4. Homographs, Pausal 2ms Overrides & `30:2` `אַף`

### 4.1 All 11 Pausal 2ms Mis-Tags + Genuine 2fs Forms Verified
| Ref | Token(s) | OSHB Tag | True Parse & Addressee | Audit Result |
| :--- | :--- | :--- | :--- | :---: |
| **`26:28`** | #7 `עִמָּךְ`, #17 `עִמָּךְ` | `HR/Sp2fs`, **`HR/Sp3fs`** | **Both** pausal 2ms (*Isaac*) | **PASS** — masc. sg. + both noted |
| **`27:8`** | #8 `אֹתָךְ` | `HTo/Sp2fs` | Pausal 2ms (*Jacob*) | **PASS** — masc. sg. + noted |
| **`27:37`** | #8 `לָךְ` | `HR/Sp2fs` | Pausal 2ms (*Esau*) | **PASS** — masc. sg. + noted |
| **`28:4`** | #8 `אִתָּךְ` | `HR/Sp2fs` | Pausal 2ms (*Jacob*) | **PASS** — masc. sg. + noted |
| **`28:15`** | #3 `עִמָּךְ`, #22 `לָךְ` | `HR/Sp2fs` (2×) | **Both** pausal 2ms (*Jacob*) | **PASS** — masc. sg. + both noted |
| **`28:22`** | #15 `לָךְ` | `HR/Sp2fs` | Pausal 2ms (*God*) | **PASS** — masc. sg. + noted |
| **`29:19`** | #6 `לָךְ` | `HR/Sp2fs` | Pausal 2ms (*Jacob*) | **PASS** — masc. sg. + noted |
| **`29:25`** | #16 `עִמָּךְ` | `HR/Sp2fs` | Pausal 2ms (*Laban*) | **PASS** — masc. sg. + noted |
| **`30:31`** | #4 `לָךְ` | `HR/Sp2fs` | Pausal 2ms (*Jacob*) | **PASS** — masc. sg. + noted |
| **`30:2`** | #11 `מִמֵּךְ` | `HR/Sp2fs` | **Genuine 2fs** (*Rachel*) | **PASS** — *from you* + noted |
| **`30:14`** | #22 `בְּנֵךְ` | `HNcmsc/Sp2fs` | **Genuine 2fs** (*Leah*) | **PASS** — *your son* + noted |
| **`30:15`** | #4 `קַחְתֵּךְ`, #16 `עִמָּךְ`, #20 `בְנֵךְ` | `Sp2fs` (3×) | **Genuine 2fs** (*Rachel / Leah*) | **PASS** — all 3 fem. sg. + noted |

### 4.2 `30:2` `אַף` & Automated Bad-Gloss Trap Scan
- **`30:2` `אַף` (`H639`):** OSHB mis-tags as `HTa` (`Part-Affirm`). Correctly translated as somatic anger idiom (`OAV`: *And [the] anger [lit. nostril] of Jacob burned*; `OLV`: *Then Jacob’s anger burned*; `ODV`: *Jacob flared up in anger*), with the `HTa` mis-tag explicitly documented in `exegetical_note`. **PASS.**
- **Bad-Gloss Leak Scan (19 high-risk homograph traps across 181v × 3 tiers):** **0 leaks.** *(Single regex hit at `27:40` `ODV` “throw his yoke off your neck” is idiomatic for `וּפָרַקְתָּ עֻלּוֹ`, not a `H3034a` leak.)*
- **Glossary Locks (`H3068, H7706, H4676, H1285, H7621, H2580, H1060, H1062, H2492, H6666, H7965, H5869`):** **100% compliant.** *(Single regex hit at `27:12` `OLV` “seem to him” idiomatically renders `בְעֵינָיו`.)*

---

## 5. Verified DSS Bounds & Swete LXX Verification

### 5.1 Qumran & Non-Biblical Scroll Citations (`GEN 26–30`)
| Scroll Siglum | Official ID & Status | Verified Extant Bounds | Citations in `ch_26..30` | Audit Result |
| :--- | :--- | :--- | :--- | :---: |
| **`4QpaleoGenᵐ`** | `4Q12` (biblical, DJD IX) | **`26:21–28`** | `26:1` (intro), `26:21–28` (exact bounds), `26:29` (ends) | **PASS** |
| **`4QGen-Exodᵃ`** | `4Q1` (biblical, DJD XII) | **`27:38–39, 42–43`** | `27:1` (intro), `27:38–39, 42–43` (exact bounds) | **PASS** |
| **`4Q364`** | `4QRPᵇ` (**non-biblical**, DJD XIII) | `26:7–8; 27:39; 28:6; 29:32–33; 30:8–14, 26–36` | Explicitly labeled *non-biblical / Reworked Pentateuch B* at every citation (`26:7–8; 27:39; 28:1, 6; 29:1, 32–33; 30:1, 8, 11, 26, 36`) | **PASS** |
| **Lacunose Chapters** | — | Zero biblical Qumran scrolls | Explicitly affirmed for `26:1–20, 29–35`, `27:1–37, 40–41, 44–46`, and all of `GEN 28, 29, 30` | **PASS** |

### 5.2 Swete LXX Greek Quote Audit
Every Greek phrase across all 181 `exegetical_note` fields was extracted and verified (accent-normalized) against `data/ot/GEN/ch_{26..30}.json` `lxx_text` (and `translations/nt/JHN/ch_01.json` for `28:12`). All non-local strings were verified as:
- **Omitted-word citations (2):** `26:15` (`Ἀβραάμ`, accurately noted as dropped by LXX) and `30:24` (`Κύριος`, accurately noted as replaced by `ὁ θεός`).
- **Adjacent-verse / cross-verse Swete LXX quotes (5):** `26:31` (`μετ᾽ εἰρήνης` → verified in `26:29`), `27:44` (`τὸν θυμὸν καὶ τὴν ὀργὴν` → verified in `27:45`), `28:13` (`κλίμαξ` → verified in `28:12`), `30:39` (`ἐνκισσήσωσιν`, `εἰς τὰς ῥάβδους` → both verified in `30:38`).
- **Elided quote & NT quote (2):** `28:20` (`ηὔξατο ... εὐχήν` → exact in `28:20` around `Ἰακὼβ`) and `28:12` (`JHN 1:51` → exact match with project NT Greek).
- **Source-verified verbatim edits applied (2):** `28:3` and `30:42` (see §7).

---

## 6. Hard Formatting, Pericope & Clean-Room Gates

| Gate | Requirement | Result |
| :--- | :--- | :---: |
| Pericope map vs. `brief_26_36.md` | 15 pericopes (`GEN-26-P1` – `GEN-30-P2`), 100% verse coverage | **PASS** |
| Single brackets `[...]` in `OLV`/`ODV` | Strictly `0` | **PASS (`0`)** |
| Straight ASCII quotes (`'` / `"`) | Strictly `0` across all 4 fields | **PASS (`0`)** |
| Curly quote balance | `100%` balanced (chapter-level multi-verse nesting + all `exegetical_note`s) | **PASS** |
| Stray markdown `*italic*` / `*` in `exegetical_note` | Strictly `0` | **PASS (`0`)** |
| `shall` in `ODV` | Strictly `0` | **PASS (`0`)** |
| Prohibited commercial acronyms (`ESV/NIV/NASB/NRSV/NLT/CSB/NJPS/BDAG/HALOT/NA28/BHS/BHQ`) | Strictly `0` | **PASS (`0`)** |
| `pipeline/export_bible.py:audit_ot_chapter` | `0 errors, 0 warnings` on all 5 chapters | **PASS (`5/5`)** |

---

## 7. Itemized Surgical Edits Applied

| File | Verse & Field | Before | After | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| `ch_28.json` | **`28:3`** (`exegetical_note`) | `Swete LXX characteristically replaces the Hebrew divine epithet with a possessive formula—ὁ θεός μου (‘my God’).` | `Swete LXX characteristically replaces the Hebrew divine epithet with a possessive formula—ὁ δὲ θεός μου (‘and my God’).` | Restores verbatim Swete LXX Codex A text (`ὁ δὲ θεός μου`, rendering `וְאֵל שַׁדַּי`) without silently dropping `δὲ`. |
| `ch_30.json` | **`30:42`** (`exegetical_note`) | `contrasting τὰ ἄσημα (‘the unmarked’) for Laban against τὰ ἐπίσημα (‘the marked’) for Jacob.` | `contrasting τὰ ἄσημα (‘the unmarked’) for Laban against τὰ δὲ ἐπίσημα (‘and the marked’) for Jacob.` | Restores verbatim Swete LXX Codex A text (`τὰ δὲ ἐπίσημα`) without silently dropping contrastive `δὲ`. |

---

## 8. Post-Edit Verification Summary

```text
GEN 26: 35v | errors=0, warnings=0
GEN 27: 46v | errors=0, warnings=0
GEN 28: 22v | errors=0, warnings=0
GEN 29: 35v | errors=0, warnings=0
GEN 30: 43v | errors=0, warnings=0
```
*(No further Pass 2A edits required. Ready for Wave 3 Pass 2B Literary, Poetic Cadence & Blind Back-Translation Audit.)*
