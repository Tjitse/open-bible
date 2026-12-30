# Wave E3 Pass 2A — Philological & Text-Critical Fidelity Audit (`EXO 28–34`)

- **Corpus:** Open Bible Clean-Room Old Testament — Wave E3, Part A (`EXO 28–34`, 7 chapters, **238 verses**)
- **Primary Base Text:** Masoretic Text (`MT`) — Westminster Leningrad Codex (`WLC`) via `openscriptures/morphhb` (CC BY 4.0)
- **Secondary Witnesses Audited:** Henry Barclay Swete Septuagint (`LXX`, Codex Vaticanus `B` base), Samaritan Pentateuch (`SP`), verified Qumran biblical scrolls (`4QpaleoExodᵐ` [`4Q22`], `4QpaleoGen-Exodˡ` [`4Q11`], `2QExodᵇ` [`2Q3`]; `4Q17`, `4Q21`, `4Q13`, `4Q14` non-extant in chs. 28–34)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/EXO/brief_28_40.md`, and `data/ot/glossary_pentateuch.json` (146 locked entries; 76 active in `EXO 28–34`)
- **Files Audited:** `translations/ot/EXO/ch_28.json`–`ch_34.json` (cross-checked against `data/ot/EXO/ch_28.json`–`ch_34.json` and live WLC/OSHB counts across all 39 OT books)
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 7 chapters (`auditor_model` intentionally left `""` pending Pass 3)
- **Surgical Edits Applied:** **3 edits total** (`ch_28.json`: 2 `exegetical_note`; `ch_34.json`: 1 `exegetical_note`; `0` edits required in `ch_29`–`ch_33`)

---

## 1. Per-Chapter Quantitative Audit Matrix

| Ch. | Verses | `H3068` (WLC) | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | `H136` | `H113` | `H430` | `H410` | `is_poetry` | K/Q Pairs | Swete LXX Alignment | `auditor_model` | Gate |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: |
| **`EXO 28`** | 43 | **7** (`12, 29, 30` bis, `35, 36, 38`) | 7 | 7 | 7 | 0 | 0 | 0 | 0 | `0` | **1** (`28:28`) | `39/43` (`28:23–43` **`−4` offset**; `40–43` unaligned in JSON) | `""` | `0 err / 0 warn` |
| **`EXO 29`** | 46 | **13** (`11, 18` bis, `23, 24, 25` bis, `26, 28, 41, 42, 46` bis) | 13 | 13 | 13 | 0 | 0 | 3 | 0 | `0` | 0 | `46/46` (1:1) | `""` | `0 err / 0 warn` |
| **`EXO 30`** | 38 | **13** (`8, 10, 11, 12, 13, 14, 15, 16, 17, 20, 22, 34, 37`) | 13 | 13 | 13 | 0 | 0 | 0 | 0 | `0` | 0 | `38/38` (1:1) | `""` | `0 err / 0 warn` |
| **`EXO 31`** | 18 | **5** (`1, 12, 13, 15, 17`) | 5 | 5 | 5 | 0 | 0 | 2 | 0 | `0` | 0 | `18/18` (1:1) | `""` | `0 err / 0 warn` |
| **`EXO 32`** | 35 | **13** (`5, 7, 9, 11` bis, `14, 26, 27, 29, 30, 31, 33, 35`) | 13 | 13 | 13 | 0 | **1** (`32:22`) | 9 | 0 | **`1`** (`32:18`, `4/4/4`) | **1** (`32:19`) | `35/35` (1:1) | `""` | `0 err / 0 warn` |
| **`EXO 33`** | 23 | **8** (`1, 5, 7, 11, 12, 17, 19, 21`) | 8 | 8 | 8 | 0 | 0 | 0 | 0 | `0` | 0 | `23/23` (1:1) | `""` | `0 err / 0 warn` |
| **`EXO 34`** | 35 | **16** (`1, 4, 5` bis, `6` ter, `10, 14, 23, 24, 26, 27, 28, 32, 34`) | 16 | 16 | **17** (`34:10` +1 explicit) | **2** (`34:9` bis) | **1** (`34:23`) | 8 | **3** (`6, 14` bis) | `0` | 0 | `35/35` (1:1) | `""` | `0 err / 0 warn` |
| **TOTAL** | **238** | **75** | **75** | **75** | **76** | **2** | **2** | **22** | **3** | **`1`** | **2** | **234/238 aligned; offsets verified** | **`""`** | **`0 err / 0 warn`** |

- **Zero `H3069`**, **zero `H3050`**, **zero `LORD` / `Jehovah`** across all 238 verses.
- **`EXO 34:10` `ODV` explicit `Yahweh`:** MT has `1× H3068` (`אֶת־מַעֲשֵׂה יְהוָה`); `OAV` (`1× YHWH`) and `OLV` (`1× Yahweh`) preserve `And he said,` while `ODV` clarifies the speaker (`Then Yahweh replied,`) yielding `2× Yahweh` (`>= 1` per Charter §5.1).
- **`EXO 34:6` double-Tetragrammaton comma lock:** `“YHWH, YHWH,` (`OAV`) and `“Yahweh, Yahweh,` (`OLV`/`ODV`) — zero adjacent duplicated words anywhere across all 238 verses.
- **`EXO 34:9` bis standalone `H136` `אֲדֹנָי`:** Correctly rendered **`Lord`** twice across all three tiers (tokens `#7` and `#10`).
- **`EXO 32:22` human `H113` `אֲדֹנִי`:** Correctly rendered lowercase **`my lord`** across all three tiers (Aaron addressing Moses).
- **`EXO 34:23` articular `הָאָדֹן יְהוָה אֱלֹהֵי יִשְׂרָאֵל` (`H113 + H3068 + H430`):** Correctly rendered `the Lord YHWH, the God of Israel` (`OAV`), `the Lord Yahweh, the God of Israel` (`OLV`), and `the Sovereign Yahweh, the God of Israel` (`ODV`), with explicit distinction from `H136 + H3069`.
- **Poetry Lock:** Strictly **`32:18`** (`is_poetry: true`, exact **`4/4/4`** `\n`-separated lines across `OAV`/`OLV`/`ODV`, faithfully preserving the triple consonantal pun `עֲנוֹת` Qal inf. const. 2× vs. `עַנּוֹת` Piel inf. const. 1× on `H6030`). All other `237` verses have `is_poetry: false` and zero stray `\n` characters.
- **Formatting & Clean-Room Hygiene:** Zero straight ASCII quotes (`'`/`"`) in any tier or note; zero single `[...]` in `OLV`/`ODV`; zero `shall` and zero contractions in `ODV`; zero doubled adjacent words; zero stray markdown italics (`*` / `_`) in main tiers or notes; 100% balanced chapter-level curly double quotes (`“ ”`) across every field in every chapter. All 238 verses pass the `[0.85, 4.20]` English-to-Hebrew word-ratio gate, including `28:13` (3 tokens) and all speech-intro 5-token formulas (`30:11, 17, 22; 31:1, 12`).

---

## 2. Itemized Surgical Edits Applied

| # | Ref | Field | Original | Revised | Rationale |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **`EXO 28:22`** | `exegetical_note` | `with hapax abstract noun גַּבְלֻת (H1383, ‘twisting/braiding,’ cognate with מִגְבָּלֹת in v. 14)` | `with rare abstract noun גַּבְלֻת (H1383, ‘twisting/braiding,’ occurring 2× in the OT: here and 39:15; cognate with מִגְבָּלֹת in v. 14)` | Live WLC/OSHB audit proves **`H1383` (`גַּבְלֻת`) occurs `2×` in the OT** (`EXO 28:22` and `EXO 39:15`), NOT as a hapax legomenon. |
| 2 | **`EXO 28:29`** | `exegetical_note` | `εἰσιόντι εἰς τὸ ἅγιον, μνημόσυνου ἔναντι τοῦ θεοῦ)` | `εἰσιόντι εἰς τὸ ἅγιον, μνημόσυνου [sic in Swete digital text for μνημόσυνον] ἔναντι τοῦ θεοῦ)` | The source Swete digital file literally prints `μνημόσυνου` (an OCR typo for neuter accusative `μνημόσυνον`). Flagging `[sic ...]` preserves verbatim transparency while alerting readers to the typo. |
| 3 | **`EXO 34:6`** | `exegetical_note` | `חַנּוּן (H2587 ‘gracious,’ echoing 33:19a; note LXX reverses order to οἰκτείρμων καὶ ἐλεήμων)` | `חַנּוּן (H2587 ‘gracious,’ echoing 33:19a; Swete LXX renders οἰκτείρμων καὶ ἐλεήμων in the same order as MT 34:6, reversing the 33:19 verb sequence)` | **Factual LXX order correction:** In `34:6`, MT reads `רַחוּם` (*compassionate*) → `חַנּוּן` (*gracious*), and Swete LXX reads `οἰκτείρμων` (*compassionate*) → `ἐλεήμων` (*gracious*) in the **exact same order**. The reversal is relative to `33:19` (`חָנַן` → `רָחַם` / `ἐλεήσω ... οἰκτειρήσω`), not MT `34:6`. |

---

## 3. Audit Checklist Verification

### 3.1 Masoretic *Ketiv / Qere* (`28:28, 32:19`) & *Qere Perpetuum* (`ch. 31`)
| Ref | *Ketiv* | *Qere* (Main Tiers) | Status |
| :--- | :--- | :--- | :--- |
| **`EXO 28:28`** | `מטבעתו` | **`מִטַּבְּעֹתָיו`** (`by its rings`, token `#4`) | **PASS** — Primary tiers follow *Qere*; note documents *Ketiv*, archaic defective orthography, Swete ch. 28 omission, and parallel `LXX 36:29` (`= MT 39:21`, `ἀπὸ τῶν δακτυλίων`). |
| **`EXO 32:19`** | `מידו` | **`מִיָּדָיו`** (`from his hands`) | **PASS** — Primary tiers follow *Qere*; note documents *Ketiv*, contrast with `32:15` `בְּיָדוֹ`, Swete LXX plural `ἀπὸ τῶν χειρῶν αὐτοῦ`, and OSHB mis-tag of token `#11` `אַף` (`HTa` instead of `H639`). |
| **`EXO 31:13, 14, 17`** | `הוא` (4×) | **`הִוא`** (`31:13#13, 31:14#6, 31:14#18, 31:17#6`) | **PASS** — All 4 Pentateuchal *Qere Perpetuum* `HPp3fs` tokens accurately noted and translated. |

### 3.2 Key Exegetical Cruces, Offsets & Locked Terms
- **`28:17–20` 12 Gemstones:** All 12 stone locks match `brief_28_40.md` §5.1 identically across `OAV`/`OLV`/`ODV` (Row 1: carnelian, chrysolite, emerald; Row 2: turquoise, lapis lazuli, quartz; Row 3: jacinth, agate, amethyst; Row 4: beryl, onyx, jasper), with mineralogical uncertainty and LXX swaps (`ἴασπις`/`ὀνύχιον`) transparently documented. *(Note: `ch_39.json` is not yet drafted; verify 1:1 mirror with `39:10–13` during Wave E3 Part B.)*
- **`28:30` Urim and Thummim:** Transliterated `Urim and Thummim` across all three tiers; `H224` (`7× OT, 4× Torah`) and `H8550` (`5× OT, 3× Torah`) verified exact; Swete `LXX 28:26` `τὴν δήλωσιν καὶ τὴν ἀλήθειαν` accurately documented.
- **`28:23–43` Swete LXX `−4` Offset:** Every offset note across `28:23–43` verified against live `data/ot/EXO/ch_28.json` (`28:29` accurately cites six-verse gap to `LXX 28:23`; `28:30–43` accurately map to `LXX 28:26–39`; `28:40–43` correctly explain JSON `has_lxx_text: false` as offset effect rather than omission). `28:29` `μνημόσυνου` OCR typo clarified (`Edit #2`).
- **`30:1–10` `4Q22` / SP Relocation:** Accurately documented at `30:1` (placed after `26:35` in `4Q22`/SP; retained here in MT and Swete LXX, though LXX omits execution in chs. 36–39).
- **`30:12` `כֹּפֶר נַפְשׁוֹ`:** Locked as `ransom for his life` across all three tiers (overriding OSHB *pitch*).
- **`31:3` `רוּחַ אֱלֹהִים`:** Locked as `the Spirit of God` across all three tiers, echoing `GEN 1:2` and noting LXX `πνεῦμα θεῖον`.
- **`32:32` Moses’s Aposiopesis:** Em-dash aposiopesis preserved across all three tiers (`if you will lift [forgive] their sin—and if not, blot me out, please...`), overriding OSHB *full of marrow* on `מְחֵנִי`, noting SP/LXX `ἄφες` and Rom 9:3.
- **`32:29` Ordination Idiom Note:** `OAV` preserves MT Qal imperative plural (`Fill your hand [ordain yourselves]`); `OLV`/`ODV` reflect the resultative sense alongside Swete LXX aorist indicative `Ἐπληρώσατε`, transparently explained in `exegetical_note` — no edit required.
- **`33:19` Sovereign Grace Formula (Rom 9:15):** Overrides OSHB *be loathsome* on `H2603` (`חָנַן I`); preserves *idem per idem* parallelism across all three tiers; notes Swete LXX `τῇ δόξῃ μου` and verbatim quotation in Rom 9:15.
- **`34:6–7` Thirteen Attributes:** Exact phrase lock matches `brief_28_40.md` §5.6 across all three tiers (including comma-locked doubled Tetragrammaton, `long of nostrils [slow to anger]` / `slow to anger`, `steadfast love` / `unfailing love`, threefold sin triad `iniquity / transgression [rebellion] / sin`, infinitive absolute `clearing he will not clear [the guilty]` / `by no means clear the guilty` / `never leave the guilty unpunished`). False LXX reversal claim fixed (`Edit #3`).
- **`34:10` `בָּרָא`:** Locked as `created` across all three tiers (overriding OSHB *be fat*; sole `בָּרָא` in Exodus).
- **`34:29–35` `קָרַן` Shining Face & `מַסְוֶה` Veil:** Locked as `shone` (`OAV`/`OLV`) / `was radiant` (`ODV`) and `veil` (`34:33–35`); apparatus documents Hab 3:4, Swete LXX `δεδόξασται` / 2 Cor 3:7–18, Aquila `κερατώδης`, and Vulgate *cornuta*.

### 3.3 OSHB Homograph Traps, Mis-Tags & Glossary Locks
- **Zero homograph gloss leaks** and **zero core sanctuary/priestly glossary misses** across all 238 verses (`alabaster`, `candlestick`, `breastplate`, `tabernacle of the congregation`, `heave offering`, `badger`, `forasmuch`, `Leb Qamay`, `chameleon`, `partridge`, `marrow`, `kinsman`, `loathsome`, `rising mist`, `mercy seat`, `Non`, `Rôsh`, `offering made by fire`, `desire` [H176], `scale` [H7827], `chief` [H352/H7227], `magic knot` all absent from main tiers).
- **All 7 `Sp2fs` pausal 2ms mis-tags** verified masculine singular across all tiers (`32:13#9`, `32:34#9`, `33:5#25`, `33:14#5`, `34:3#4`, `34:10#33`, `34:17#5`).
- **All 4 `מִמֶּנּוּ` `HR/Sp1cp`→3ms mis-tags** in `EXO 28–34` verified 3ms (`28:8#6`, `30:2#9`, `30:19#4`, `30:33#7`).
- **All 76 active Pentateuch glossary entries** (out of 146 total in `glossary_pentateuch.json`) checked and verified contextually aligned across `EXO 28–34`.
- **All 30 token-index references** inside `exegetical_note` verified exact against `data/ot/EXO/ch_28..34.json`.
- **All measurement/weight conversions** verified exact (`28:16` span ~22.5 cm / ~9 in; `29:40` tenth ephah ~2.2 L, quarter hin ~0.9–1 L; `30:2` cubit ~45 cm / 18 in, `1×1×2` = `45×45×90 cm`; `30:13` half-shekel ~5.7 g, shekel ~11.4 g, 20 gerahs ~0.57 g each; `30:23–24` `500+250+250+500 = 1,500` shekels ≈ `17.1 kg / ~38 lb`, 1 hin ~3.6–4 L / ~1 gal).

### 3.4 Qumran (`DSS`) Extant Bounds & Swete LXX Quote Verification
- **DSS Bounds (`27` citations):** **Zero out-of-bounds or lacuna violations.** Every citation of `4Q22` (`6:25–37:16`), `4Q11` (`28:32–36, 39–43`), and `2Q3` (`31:16–17; 34:10`) strictly respects verified DJD bounds; `4Q17`, `4Q21`, `4Q13`, `4Q14` are cited strictly as non-extant in chs. 28–34.
- **Swete LXX Greek Verification:** **444 Greek phrases** checked against `data/ot/EXO/ch_28.json`–`ch_34.json` (applying the `−4` offset for `ch. 28` vv. 23–43). All 21 script-flagged items (containing `...` ellipses, cross-chapter refs such as `LXX 25:6` / `LXX 36:29` / `LXX 23:19`, NT citations such as `John 1:14` / `Rom 3:25`, Aquila `κερατώδης`, or lexical headwords) were manually confirmed exact, with `28:29` `μνημόσυνου` flagged (`Edit #2`) and `34:6` order claim corrected (`Edit #3`).
- **All 78 LXX variant-claim sentences** (`reverses`, `swaps`, `omits`, `adds`, `plural`, `singular`, `replaces`) checked side-by-side against live `lxx_text`; only `34:6` (`Edit #3`) contained an error.

### 3.5 Live WLC/OSHB Occurrence Count Verification
Checked all quantitative claims in `exegetical_note` across all 39 OT books in `data/ot/`:

| Strong / Lemma | Note Claim | Live WLC (`OT / Torah / EXO`) | Status |
| :--- | :--- | :---: | :---: |
| `H1383` `גַּבְלֻת` (`28:22`) | *(edited)* `2× OT: here and 39:15` (was `hapax`) | `2 / 2 / 2` | **FIXED** |
| `H8331` `שַׁרְשָׁה` (`28:22`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H8333` `שַׁרְשְׁרֹת` (`28:14, 22`) | *(no conflicting claim)* | `7 / 3 / 3` | **EXACT** |
| `H4020` `מִגְבָּלֹת` (`28:14`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H8665` `תַּשְׁבֵּץ` (`28:4`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H642` `אֵפֻדָּה` (`28:8`) | `3× OT` (`28:8; 39:5; Isa 30:22`) | `3 / 2 / 2` | **EXACT** |
| `H224` `אוּרִים` (`28:30`) | `7× OT, 4× Torah` | `7 / 4 / 1` | **EXACT** |
| `H8550` `תֻּמִּים` (`28:30`) | `5× OT, 3× Torah` | `5 / 3 / 1` | **EXACT** |
| `H6472` `פַּעֲמֹן` (`28:33`) | `ONLY in 28:33–34 and 39:25–26` | `7 / 7 / 7` | **EXACT** |
| `H4021` `מִגְבָּעָה` (`28:40`) | `4× OT` (`28:40; 29:9; 39:28; Lev 8:13`) | `4 / 4 / 3` | **EXACT** |
| `H4370` `מִכְנָס` (`28:42`) | `5× OT` | `5 / 4 / 2` | **EXACT** |
| `H352` `אַיִל` (`29:1`) | `16× in ch. 29` | `16` in `EXO 29` (`23` `EXO`) | **EXACT** |
| `H3947` `לְקַח` imp. (`29:1`) | `sole occurrence in the Torah` | `1` lamed-imp. in Torah (`EXO 29:1`) | **EXACT** |
| `H640` `אָפַד` (`29:5`) | `only here and Lev 8:7` | `2 / 2 / 1` | **EXACT** |
| `H801` `אִשֶּׁה` (`29:18; 30:20`) | `65× OT, 63× Torah, 4× EXO` (first) | `65 / 63 / 4` (`0` in `GEN`) | **EXACT** |
| `H8573` `תְּנוּפָה` (`29:24`) | `30× OT, 28× Torah, 6× EXO` (first) | `30 / 28 / 6` | **EXACT** |
| `H3725` `כִּפֻּרִים` (`29:36`) | first occurrence in Scripture | `7 / 7 / 2` (`EXO 29:36, 30:10`) | **EXACT** |
| `H4729` `מִקְטָר` (`30:1`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H3595` `כִּיּוֹר` (`30:18`) | `23× OT, 9× in Exod 30–40` | `23 / 10 / 9` | **EXACT** |
| `H6916` `קִדָּה` (`30:24`) | `only here and Ezek 27:19` | `2 / 1 / 1` | **EXACT** |
| `H3251` `יָסַךְ` (`30:32`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H7827` `שְׁחֵלֶת` (`30:34`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H2464` `חֶלְבְּנָה` (`30:34`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H5198` `נָטָף` (`30:34`) | *(no conflicting claim)* | `2 / 1 / 1` | **EXACT** |
| `H2799` `חֲרֹשֶׁת` (`31:5`) | `4× OT` (`31:5; 35:33`) | `4 / 4 / 4` | **EXACT** |
| `H5314` `נָפַשׁ` (`31:17`) | `3× OT` (`23:12; 31:17; 2 Sam 16:14`) | `3 / 2 / 2` | **EXACT** |
| `H954` `בּוּשׁ` Polel (`32:1`) | `only 2× OT in Polel` (`32:1; Judg 5:28`) | `2` Polel tokens | **EXACT** |
| `H2747` `חֶרֶט` (`32:4`) | `2× OT` (`32:4; Isa 8:1`) | `2 / 1 / 1` | **EXACT** |
| `H2801` `חָרַת` (`32:16`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H7452` `רֵעַ` (`32:17`) | `3× OT` (`32:17; Mic 4:9; Job 36:33`) | `3 / 1 / 1` | **EXACT** |
| `H2476` `חֲלוּשָׁה` (`32:18`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H8103` `שִׁמְצָה` (`32:25`) | `hapax` | `1 / 1 / 1` | **EXACT** |
| `H2580` `חֵן` (`33:12`) | `5× across vv. 12–17` | `5` in `33:12–17` (`9` `EXO`) | **EXACT** |
| `H5366` `נְקָרָה` (`33:22`) | `2× OT` (`33:22; Isa 2:21`) | `2 / 1 / 1` | **EXACT** |
| `H5545` `סָלַח` (`34:9`) | `47× OT` (first occurrence) | `47 / 20 / 1` | **EXACT** |
| `H1254` `בָּרָא` (`34:10`) | `SOLE occurrence in Exodus` | `54 / 14 / 1` | **EXACT** |
| `H842` `אֲשֵׁרָה` (`34:13`) | first occurrence in Hebrew Bible | `40 / 4 / 1` | **EXACT** |
| `H7067` `קַנָּא` (`34:14`) | `6× OT` (all in Torah) | `6 / 6 / 3` | **EXACT** |
| `H7160` `קָרַן` (`34:29–35`) | Qal ONLY `34:29, 30, 35`; Hiphil `Ps 69:32` | `4 / 3 / 3` | **EXACT** |
| `H4533` `מַסְוֶה` (`34:33–35`) | `3× OT` (`34:33–35`) | `3 / 3 / 3` | **EXACT** |
