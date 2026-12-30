# Pass 2A Fidelity & Lexical Audit — Book of Ruth (`RUT 1–4`)

**Auditor Role:** Pass 2A Fidelity & Lexical Auditor  
**Scope:** Complete Book of Ruth (`ch_01.json`–`ch_04.json`, `4` chapters, `85` verses, `1,295` WLC/OSHB tokens)  
**Base Text:** Masoretic Text (Westminster Leningrad Codex / `openscriptures/morphhb`, CC BY 4.0)  
**Secondary Witnesses:** Swete Septuagint (`1909–1930`, `85/85` verses aligned), verified extant Qumran manuscripts (`2Q16`, `2Q17`, `4Q104`, `4Q105`), Latin Vulgate, Syriac Peshitta, Aramaic Targum  
**Glossary:** `data\ot\glossary_historical.json` (`183` locked terms)  
**Charter:** `CHARTER.md` v2.0  
**`auditor_model` status:** Left `""` across all 4 chapter JSONs (reserved for Pass 3)

---

## 1. Executive Summary

Every single one of Ruth’s **85 verses** and **1,295 WLC/OSHB tokens** was audited line-by-line against `OAV` (`analytical`), `OLV` (`literary`), `ODV` (`dynamic`), `exegetical_note`, Swete LXX, the 13 Masoretic *Ketiv/Qere* pairs, `glossary_historical.json`, and verified Qumran extant bounds.

The Pass 1 draft was exceptionally accurate on Hebrew morphology, OSHB homograph overrides, *Ketiv/Qere* primary-tier choices, divine-name locks, and Qumran bounds. **15 targeted, source-verified surgical edits** were applied directly to `translations/ot/RUT/ch_01.json` through `ch_04.json`—most notably catching **two genuine ancient-witness misattributions** in `exegetical_note` (**`3:15` Aramaic Targum** and **`4:5` Latin Vulgate**), tightening one `OAV` idiomatic clause (`3:12`), fixing an `OLV` missing object (`1:8`), polishing two `ODV` phrasings (`2:5`, `2:7`), sharpening two technical philological/canon notes (`2:9`, `3:11`), adding a missing LXX word-order inversion (`3:3`), and adding English versification equivalents alongside Hebrew/MT citations (`1:2, 1:14, 2:12, 3:4, 3:9, 4:15`).

**Post-edit gate result:** `export_bible.audit_ot_chapter('RUT', c, src_ch, tr_ch)` returns **`([], [])` — 0 errors, 0 warnings** across ALL 4 chapters (`ch_01`–`ch_04`).

---

## 2. Quantitative & Charter v2.0 Compliance Matrix

| Check | Target / Charter Rule | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `4` ch / `85` vv / `1,295` tokens | `4` ch / `85` vv / `1,295` tokens | PASS |
| `H3068` (`יהוה`) | `18/18/18` (`ch_01`: 7, `ch_02`: 5, `ch_03`: 2, `ch_04`: 4); `OAV`=`YHWH`, `OLV`/`ODV`=`Yahweh` | `ch_01`: 7, `ch_02`: 5, `ch_03`: 2, `ch_04`: 4 (`18/18/18`) | PASS |
| All-caps `LORD` in main tiers | `0` | `0` | PASS |
| `H7706` (`שַׁדַּי`) at `1:20, 21` | `OAV`=`Shaddai [Almighty]`, `OLV`/`ODV`=`the Almighty` | Exact match (`2/2/2`) | PASS |
| `H113` (`אֲדֹנִי`) at `2:13` | Lowercase `my lord` | Exact match (`1/1/1`) | PASS |
| `H430` (`אֱלֹהִים`) | `4×` (`1:15` pl. *her gods*; `1:16` `2×` sg. *God*; `2:12` sg. *God of Israel*) | Exact match (`4/4/4`) | PASS |
| `is_poetry` / `\n` line breaks | `is_poetry: false` on all `85` vv; `0` `\n` | `85/85` `false`; `0` `\n` | PASS |
| Straight ASCII quotes (`'`/`"`) | `0` across all fields | `0` | PASS |
| Curly quote balance (`check_curly_balance`) | `100%` balanced chapter-level & notes | `[]` on all `4×3` chapter tiers & all `85` notes | PASS |
| Stray markdown (`*`/`_`) in `exegetical_note` | `0` | `0` | PASS |
| Single `[...]` brackets in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall` / contractions in `ODV` | `0` | `0` | PASS |
| Length ratios (`tr_len / hebrew_text_len`) | Within `[0.85, 4.20]` | Min `0.86` (`4:21` `OLV`), Max `1.94` (`3:9` `OAV`) | PASS |
| `auditor_model` | `""` (Pass 3 only) | `""` across all 4 chapters | PASS |
| `export_bible.audit_ot_chapter` | `0 errors, 0 warnings` | `([], [])` on `ch_01, ch_02, ch_03, ch_04` | PASS |

---

## 3. Core Lexical Lock & Thematic Echo Verification

| Term / Strong | Exact Source Count | Verified Tier Rendering & Echo Status |
|---|---:|---|
| `חֶסֶד` (`H2617`) | `3×` (`1:8; 2:20; 3:10`) | Locked `steadfast-love [covenant-loyalty]` (`OAV`) / `steadfast love` (`OLV`) / `covenant loyalty` (`ODV`). Overrides OSHB homograph `H2617b` (‘shame; reproach’). |
| `גָּאַל / גֹּאֵל / גְּאֻלָּה` (`H1350`/`H1353`) | `23×` (`21× H1350` + `2× H1353` at `4:6, 7`) | Locked `redeem` / `kinsman-redeemer` / `right-of-redemption` (`OAV`/`OLV`), `family redeemer` / `right of redemption` (`ODV`). Overrides OSHB noun gloss `redemption`. Culminates at `4:14` (infant Obed named Naomi’s `גֹּאֵל`). |
| `כָּנָף` (`H3671`) | `2×` (`2:12; 3:9`) | Mandatory echo verified and cross-referenced in both notes (`2:12` Yahweh’s *wings* ↔ `3:9` Boaz’s *wing / corner of garment*). |
| `חַיִל` (`H2428`) | `3×` (`2:1; 3:11; 4:11`) | Triad linked across all three notes (`2:1` *noble standing*, `3:11` *woman of noble character*, `4:11` *act worthily*). |
| `שׁוּב` (`H7725`) | `15×` (`ch_01`: 12, `ch_02`: 1, `ch_04`: 2) | Controlling *Leitwort* of ch. 1 crowned by `4:15` (`לְמֵשִׁיב נֶפֶשׁ`, *restorer of life*). |
| `דָּבַק` (`H1692`) | `4×` (`1:14; 2:8, 21, 23`) | Locked `cling` (`OAV`), `cling / stay close` (`OLV`/`ODV`). |
| `רֵיקָם` (`H7387`) | `2×` (`1:21; 3:17`) | Arc linked across `1:21` (*empty*) ↔ `3:17` (*empty-handed*). |
| `מְנוּחָה` / `מָנוֹחַ` (`H4496`/`H4494`) | `2×` (`1:9; 3:1`) | Linked across both notes (*resting place / security*). |
| `תּוֹלְדוֹת` (`H8435`) | `1×` (`4:18`) | Locked `generations [account]` (`OAV`), `generations` (`OLV`), `family line` (`ODV`). |
| `אָהַב` (`H157`) | `1×` (`4:15`) | Locked `love` across all tiers; sole occurrence in Ruth verified. |
| Infinitive Absolutes (`H5046`, `H7997`) | `2×` (`2:11; 2:16`) | `2:11`: `Telling, it has been told` (`OAV`) / `fully reported` (`OLV`) / `told the full story` (`ODV`). `2:16`: `drawing-out, you [pl.] shall draw-out` (`OAV`) / `deliberately pull out` (`OLV`) / `purposefully pull out` (`ODV`). |

---

## 4. Complete *Ketiv/Qere* Audit (`11` Verses / `13` Pairs)

| # | Ref | *Ketiv* | *Qere* | Tiers Follow *Qere*? | Documented in `exegetical_note`? | Verified |
|---:|---|---|---|:-:|:-:|---|
| 1 | `1:8` | `יעשה` | `יַעַשׂ` | Yes (`May YHWH/Yahweh deal/show/treat`) | Yes | PASS |
| 2 | `2:1` | `מידע` | `מוֹדַע` | Yes (`relative / kinsman`) | Yes | PASS |
| 3 | `3:3a` | `שמלתך` | `שִׂמְלֹתַיִךְ` | Yes (pl. `garments / best garments / finest clothes`) | Yes | PASS |
| 4 | `3:3b` | `וירדתי` | `וְיָרַדְתְּ` | Yes (2fs `go-down / go down`) | Yes (archaic `-tî` flagged) | PASS |
| 5 | `3:4` | `ושכבתי` | `וְשָׁכָבְתְּ` | Yes (2fs `lie-down / lie down`) | Yes (archaic `-tî` flagged) | PASS |
| 6 | `3:5` | `""` *(absent)* | `אֵלַי` | Yes (`to me` / `to me` / `told me`) | Yes (*Qere wəlo ketiv* + LXX omission) | PASS |
| 7 | `3:12` | `אם` | `""` *(absent)* | Yes (no conditional `if`) | Yes (*Ketiv wəlo qere* + LXX omission) | PASS |
| 8 | `3:14a` | `מרגלתו` | `מַרְגְּלוֹתָיוֹ` | Yes (`place-of his feet / at his feet`) | Yes (extra WLC final *waw* noted) | PASS |
| 9 | `3:14b` | `בטרום` | `בְּטֶרֶם` | Yes (`before`) | Yes | PASS |
| 10 | `3:17` | `""` *(absent)* | `אֵלַי` | Yes (`to me`) | Yes (*Qere wəlo ketiv* + LXX `πρὸς μέ` + no argument from silence on fragmentary `2Q17`) | PASS |
| 11 | `4:4` | `ואדע` | `וְאֵדְעָה` | Yes (cohortative `so that I may know`) | Yes | PASS |
| 12 | `4:5` | `קניתי` | `קָנִיתָה` | Yes (2ms `you [sg.] have acquired / acquire / must also marry`) | Yes (**Vulgate misattribution corrected!**) | PASS |
| 13 | `4:6` | `לגאול` | `לִגְאָל` | Yes (`to redeem`) | Yes | PASS |

---

## 5. Key Cruces, OSHB Traps & Qumran Bounds Audit

- **`1:8–13, 19, 22` gender neutralization:** Masculine plural suffixes/pronouns (`עִמָּכֶם, עֲשִׂיתֶם, לָכֶם, מִכֶּם, שְׁתֵּיהֶם, וְהֵמָּה`) verified accurately marked in `OAV` and documented.
- **`2:7` crux (`זֶה שִׁבְתָּהּ הַבַּיִת מְעָט`):** Primary tiers faithfully render MT sense; Swete LXX (`οὐ κατέπαυσεν ἐν τῷ ἀγρῷ μικρόν`, `ἕως ἑσπέρας`) quoted verbatim.
- **`3:3` LXX `ἀναβήσῃ`:** Geographic contradiction with MT `וְיָרַדְתְּ` (and LXX’s own `κατέβη` at `3:6`) verified; LXX `πιεῖν καὶ φαγεῖν` word-order reversal added.
- **`3:4, 7–8, 14` `מַרְגְּלֹתָיו`:** Literally and faithfully rendered without sanitizing or over-sexualizing; balanced scholarly note at `3:4` verified.
- **`3:15` `וַיָּבֹא הָעִיר`:** All three primary tiers follow MT masculine (`he went`); **critical witness fix** corrected Aramaic Targum from feminine to masculine.
- **`4:1` `פְּלֹנִי אַלְמֹנִי`:** Literary irony and Swete LXX `κρύφιε` verified.
- **`4:4` Swete LXX JSON dittography:** Confirmed mechanical duplication (`Ἐγώ εἰμι ἀγχιστεῦσαι, κἀγώ εἰμι μετὰ σέ. ὁ δὲ εἶπεν ...`) and properly excluded as a genuine variant.
- **`4:5` `וּמֵאֵת` (`H853` OSHB trap) & K/Q:** Properly treated as compound preposition `מִן + אֵת`; **critical witness fix** moved Latin Vulgate (`debes accipere`) from *Ketiv* to *Qere*.
- **`4:7` sandal custom (`DEU 25:9` contrast) & `4:8` OSHB `Sp2fs` trap on `לָךְ`:** Verified verbatim.
- **`4:18–22` genealogy:** All 10 names verified (`Perez → Hezron → Ram → Amminadab → Nahshon → Salmah/Salmon → Boaz → Obed → Jesse → David`), including MT `שַׂלְמָה`/`שַׂלְמוֹן`, `עוֹבֵד`/`עֹבֵד`, `יִשָׁי`/`יִשַׁי`, and Swete LXX `Ἀρράν`/`Ἁρράν`.
- **Qumran / DSS strict bounds:** Automated regex scan confirmed ONLY `4Q104` (`1:1–12`), `4Q105` (`1:1–6, 12–15`), `2Q16` (`2:13–23; 3:1–8; 4:3–4`), and `2Q17` (`3:13–18`) are cited as extant. Zero out-of-bounds citations exist anywhere in `1:16–22`, `2:1–12`, `3:9–12`, `4:1–2`, or `4:5–22`.

---

## 6. Itemized Log of All 15 Surgical Edits Applied

| # | Ref | Field | Issue Found | Exact Change Applied |
|---:|---|---|---|---|
| 1 | `1:2` | `exegetical_note` | MT/Eng versification mismatch | `Mic 5:1` → `Mic 5:1 [Eng. 5:2]` |
| 2 | `1:8` | `literary` | Missing direct object after `shown` | `just as you have shown toward the dead` → `just as you have shown it toward the dead` |
| 3 | `1:14` | `exegetical_note` | MT/Eng versification mismatch | `Deut 13:5` → `Deut 13:5 [Eng. 13:4]` |
| 4 | `2:5` | `dynamic` | Awkward dangling preposition for `לְמִי` | `“Who is that young woman with?”` → `“Whose household does that young woman belong to?”` |
| 5 | `2:7` | `dynamic` | Internal contradiction (`nonstop` vs `pausing`) | `working nonstop from early morning` → `working steadily from early morning` |
| 6 | `2:9` | `exegetical_note` | Imprecise phrasing for WLC `וְהָלַכְתִּ` | `rare archaic 2fs trace in WLC וְהָלַכְתִּ` → `rare defective archaic 2fs vocalization in WLC וְהָלַכְתִּ (ḥiriq without yod)` (verified Unicode codepoints) |
| 7 | `2:12` | `exegetical_note` | MT/Eng versification mismatch | `Pss 17:8; 36:8; 57:2; 91:4` → `Pss 17:8; 36:8 [Eng. 36:7]; 57:2 [Eng. 57:1]; 91:4` |
| 8 | `3:3` | `exegetical_note` | Unnoted Swete LXX clause reversal | Added: `Swete LXX also reverses ‘to eat and to drink’ to πιεῖν καὶ φαγεῖν (‘to drink and to eat’).` |
| 9 | `3:4` | `exegetical_note` | MT/Eng versification mismatch | `1 Sam 24:4` → `1 Sam 24:4 [Eng. 24:3]` |
| 10 | `3:9` | `exegetical_note` | MT/Eng versification mismatch | `Deut 23:1` → `Deut 23:1 [Eng. 22:30]` |
| 11 | `3:11` | `exegetical_note` | Overstated canonical-order claim (*Bava Batra* 14b places Ruth first) | `(the chapter immediately preceding Ruth in the traditional Hebrew canon order of the Writings!)` → `(the chapter immediately preceding Ruth in the Tiberian Masoretic order of Leningrad Codex/BHS)` |
| 12 | `3:12` | `analytical` | Awkward `truly, that` for idiomatic `כִּי אָמְנָם כִּי` | `And now, truly, that a kinsman-redeemer [am] I;` → `And now, truly, indeed a kinsman-redeemer [am] I;` |
| 13 | `3:15` | `exegetical_note` | **Critical witness error:** Targum misattributed to feminine `וַתָּבֹא` | Corrected to state Aramaic Targum preserves masculine (`Boaz went`), while Latin Vulgate (`ingressa est`), Syriac Peshitta, and several medieval Hebrew MSS read feminine `וַתָּבֹא` |
| 14 | `4:5` | `exegetical_note` | **Critical witness error:** Latin Vulgate misattributed to *Ketiv* `קניתי` | Moved Latin Vulgate (`debes accipere ‘you must take’`) to support *Qere* `קָנִיתָה` (alongside Swete LXX & Syriac Peshitta); updated *Ketiv* note to `favored by several modern commentators, though not the ancient versions` |
| 15 | `4:15` | `exegetical_note` | MT/Eng versification mismatch | `Ps 19:8; 23:3` → `Ps 19:8 [Eng. 19:7]; 23:3` |

---

## 7. Ready for Pass 2B

All four chapters (`ch_01.json`–`ch_04.json`) pass every automated and philological fidelity gate with **`0 errors, 0 warnings`**, **`auditor_model: ""`**, and **100% Charter v2.0 compliance**. Hand off to **Pass 2B** for clean-room originality / anti-echo screening (especially `1:16–17`), poetic-prose cadence, and stylistic polish.
