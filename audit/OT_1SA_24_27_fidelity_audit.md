# Pass 2A Fidelity & Lexical Audit — 1 Samuel 24–27 (`1SA 24–27`)

- **Scope:** `1SA 24–27` (4 chapters, **104 prose verses**, **1,807 WLC/OSHB tokens** — En-gedi, Abigail & Nabal, Hachilah, and Ziklag)
- **Governance:** `CHARTER.md` v2.0 (clean-room MT/WLC base, Swete LXX [1909–1930, B] apparatus, BDB/Strong’s via `openscriptures/HebrewLexicon`, verified *DJD XVII* Qumran bounds)
- **Locked Glossary:** `data\ot\glossary_historical.json` (`183` locked entries)
- **Files Audited:** `json/ot/1SA/ch_24.json` – `ch_27.json`
- **Files Edited (surgical Pass 2A only):** `ch_24.json` (1 edit), `ch_25.json` (2 edits), `ch_26.json` (3 edits), `ch_27.json` (1 edit) — **7 total surgical edits**
- **`auditor_model`:** Retained as `""` across all 4 chapters (reserved for Pass 3).

---

## 1. Executive Gate Summary

| Verification Gate | Required | Verified Result | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter('1SA', c, src, tr)` | `0 errors, 0 warnings` (`c = 24–27`) | `ch_24`: `0/0` · `ch_25`: `0/0` · `ch_26`: `0/0` · `ch_27`: `0/0` | PASS |
| Verse & Token Coverage | `104` vv / `1,807` toks | `ch_24`: `23/373` · `ch_25`: `44/750` · `ch_26`: `25/475` · `ch_27`: `12/209` | PASS |
| `H3068` Divine Name Lock (`ch_24..26`) | `40/40/40` (`12/12/16`) | `ch_24`: `12/12/12` · `ch_25`: `12/12/12` · `ch_26`: `16/16/16` | PASS |
| `H3068` Divine Name Lock (`ch_27`) | **`0/0/0`** across all 3 tiers | `ch_27`: **`0/0/0`** (`YHWH`/`Yahweh` absent in `OAV`, `OLV`, `ODV`) | PASS |
| All-caps `LORD` in main tiers | `0` | `0` | PASS |
| *Ketiv/Qere* Hard Lock (`Qere` in tiers + both in note) | `13` vv / `15` pairs | `13/13` vv, `15/15` pairs verified verbatim | PASS |
| `Sp2fs` Pausal `2ms` Overrides | `8` tokens (`24:12–14; 25:7–8,26; 26:6; 27:5`) | `8/8` rendered masculine singular & annotated | PASS |
| Genuine `2fs` Abigail Tokens | `8` tokens (`25:32–35, 40`) | `8/8` rendered feminine singular & annotated | PASS |
| `26:10` `3ms` Energic Suffix Override (`יִגָּפֶנּוּ`) | `strike him` (not `Sp1cp` *us*) | Verified `strike him` / `strike him down` in all 3 tiers | PASS |
| `is_poetry: false` & `\n` line breaks | `104/104` `false`, `0` `\n` | `104/104` `false` (incl. `24:14` proverb), `0` `\n` | PASS |
| Straight ASCII quotes (`'`/`"`) | `0` across all fields | `0` | PASS |
| Chapter-level Curly Quote Balance | 100% balanced | 100% balanced (`check_curly_balance`, all tiers & notes) | PASS |
| Stray markdown `*`/`_` in `exegetical_note` | `0` | `0` | PASS |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall` or contractions in `ODV` | `0` | `0` | PASS |
| Internal filenames / raw `JSON` / `offset` in public notes | `0` | `0` | PASS |
| DSS Extant Scroll Bounds (`4Q51`, `4Q53`) | Verified extant ranges only | `0` out-of-bounds citations (`4Q53` strictly `25:30–32`) | PASS |
| Word-to-Token Length Ratio | `[0.85, 4.20]` | **`[1.09, 2.88]`** (min `27:7.dynamic`, max `25:35.analytical`) | PASS |
| `auditor_model` | `""` | `""` on `ch_24..27` | PASS |

---

## 2. Itemized Surgical Edits Applied (`7` total replacements)

All edits remove ungrounded words or cross-verse/LXX bleed-throughs to tighten strict Masoretic Text fidelity:

| Ref | Tier | Before | After | Audit Rationale |
|---|---|---|---|---|
| `1SA 24:19` | `ODV` | `Today you have proved how generously you have treated me: Yahweh placed me helplessly into your power, and still you did not kill me.` | `Today you have shown how well you have treated me: Yahweh placed me helplessly into your power, and still you did not kill me.` | MT `הִגַּדְתָּ ... אֲשֶׁר־עָשִׂיתָה אִתִּי טוֹבָה` denotes *declared/shown … good* (aligning with `24:18` *goodness* and `24:20` *kindness*), not *proved … generously*. |
| `1SA 25:6` | `ODV` | `Tell him, ‘Long life and prosperity to you! Peace to you, peace to your household, and peace to everything you own!` | `Tell him, ‘Long life to you! Peace to you, peace to your household, and peace to everything you own!` | MT reads simply `כֹּה לֶחָי` (*Thus for life*); removes the ungrounded addition *and prosperity*. |
| `1SA 25:18` | `ODV` | `...two large wineskins...` | `...two wineskins...` | MT `וּשְׁנַיִם נִבְלֵי־יַיִן` contains no adjective *large* (`גָּדוֹל`). |
| `1SA 26:5` | `OLV` | `...observed the exact spot where Saul lay sleeping, along with Abner son of Ner, commander of his army.` | `...observed the exact spot where Saul lay, along with Abner son of Ner, commander of his army.` | MT `26:5` reads `שָׁכַב־שָׁם` (*lay there*) without `יָשֵׁן` (*sleeping*, which first enters in `26:7` `שֹׁכֵב יָשֵׁן` and Swete LXX `26:5` `ἐκάθευδεν`). |
| `1SA 26:5` | `ODV` | `Then David went stealthily to the place where Saul had set up camp and observed the exact spot where Saul was lying alongside Abner son of Ner, the commander of his army. Saul was asleep inside the central camp barricade, with his troops bivouacked in a circle all around him.` | `Then David went to the place where Saul had set up camp and observed the exact spot where Saul lay alongside Abner son of Ner, the commander of his army. Saul was lying inside the camp barricade, with his troops bivouacked in a circle all around him.` | Removes three non-MT additions: *stealthily* (from Swete `λάθρα`), *asleep* (from `26:7`/Swete), and *central* (no Hebrew counterpart in `בַּמַּעְגָּל`). |
| `1SA 26:14` | `ODV` | `Abner called back, “Who are you, shouting out and waking the king?”` | `Abner called back, “Who are you, shouting out to the king?”` | MT `מִי אַתָּה קָרָאתָ אֶל־הַמֶּלֶךְ` says only *who are you [who] called to the king* — no reference to *and waking* (Saul first speaks in `26:17`). |
| `1SA 27:12` | `ODV` | `...so he will remain my loyal servant forever.”` | `...so he will remain my servant forever.”` | MT `וְהָיָה לִי לְעֶבֶד עוֹלָם` contains no adjective *loyal*; aligns strictly with Hebrew `עֶבֶד עוֹלָם`. |

---

## 3. Complete Verification Matrices

### 3.1 *Ketiv/Qere* Registry (`13` verses / `15` pairs — 100% Verified)

| # | Ref | *Ketiv* | *Qere* (Main Tiers) | Note Citation |
|---:|---|---|---|---|
| 1 | `24:5` | `איביך` | `אֹיִבְךָ` (*your enemy*, sg.) | Verified verbatim |
| 2 | `24:9` | `המערה` | `מֵהַמְּעָרָה` (*from the cave*) | Verified verbatim |
| 3 | `24:19` | `ואת` | `וְאַתָּה` (*and you*, 2ms) | Verified verbatim |
| 4 | `25:3` | `כלבו` | `כָלִבִּי` (*a Calebite*) | Verified verbatim |
| 5 | `25:18` (1/2) | `אבוגיל` | `אֲבִיגַיִל` (*Abigail*) | Verified verbatim |
| 6 | `25:18` (2/2) | `עשוות` | `עֲשׂוּיֹת` (*dressed/prepared*) | Verified verbatim |
| 7 | `25:34` | `ותבאתי` | `וַתָּבֹאת` (*and you came*, 2fs) | Verified verbatim |
| 8 | `26:5` | `סביבתו` | `סְבִיבֹתָיו` (*around him*) | Verified verbatim |
| 9 | `26:7` (1/2) | `מראשתו` | `מְרַאֲשֹׁתָיו` (*at his head*) | Verified verbatim |
| 10 | `26:7` (2/2) | `סביבתו` | `סְבִיבֹתָיו` (*around him*) | Verified verbatim |
| 11 | `26:11` | `מראשתו` | `מְרַאֲשֹׁתָיו` (*at his head*) | Verified verbatim |
| 12 | `26:16` | `מראשתו` | `מְרַאֲשֹׁתָיו` (*at his head*) | Verified verbatim |
| 13 | `26:22` | `החנית` | `חֲנִית` (*spear of the king*) | Verified verbatim |
| 14 | `27:4` | `יוסף` | `יָסַף` (*no more sought*) | Verified verbatim |
| 15 | `27:8` | `והגרזי` | `וְהַגִּזְרִי` (*the Gizrites*) | Verified verbatim |

### 3.2 `Sp2fs` Audit (`8` Pausal `2ms` Overrides vs. `8` Genuine `2fs` Abigail Tokens)

- **Pausal `2ms` mis-tagged `Sp2fs` (`8/8` rendered masculine singular & annotated):**
  - `24:12` token `#25` `לָךְ` (to Saul)
  - `24:13` token `#11` `בָּךְ` (to Saul)
  - `24:14` token `#11` `בָּךְ` (to Saul)
  - `25:7` token `#5` `לָךְ` (to Nabal)
  - `25:8` token `#5` `לָךְ` (to Nabal)
  - `25:26` token `#14` `לָךְ` (to David)
  - `26:6` token `#25` `עִמָּךְ` (to David)
  - `27:5` token `#23` `עִמָּךְ` (to Achish)
- **Genuine `2fs` addressed to Abigail (`8/8` rendered feminine singular & annotated):**
  - `25:32` token `#9` `שְׁלָחֵךְ`
  - `25:33` token `#2` `טַעְמֵךְ`
  - `25:34` token `#9` `אֹתָךְ`
  - `25:35` tokens `#12` `לְבֵיתֵךְ`, `#15` `בְקוֹלֵךְ`, `#17` `פָּנָיִךְ`
  - `25:40` tokens `#12` `אֵלַיִךְ`, `#13` `לְקַחְתֵּךְ`

### 3.3 Key Lexical Locks, Cruces & Textual Checks (`100%` Verified)

- **`24:1 = EV 23:29`:** MT/Swete 1:1 alignment vs. English `-1` versification shift explicitly documented at `24:1` and tracked across `24:2–23`.
- **`24:4` `לְהָסֵךְ אֶת־רַגְלָיו`:** *cover his feet* preserved in `OAV`/`OLV`; *relieve himself* in `ODV`.
- **`24:7[×2], 11; 26:9, 11, 16, 23` `מְשִׁיחַ יְהוָה`:** Locked *anointed-one of YHWH* (`OAV`), *Yahweh’s anointed* (`OLV`), *Yahweh’s anointed one* (`ODV`).
- **`25:17, 25` `בְּלִיַּעַל` (`H1100`):** Locked *worthlessness* (`OAV`), *worthless man* (`OLV`), *worthless scoundrel / man* (`ODV`).
- **`25:22, 34` `מַשְׁתִּין בְּקִיר`:** Literal *one urinating against a wall* (`OAV`); dignified *a single male* / *even one male* (`OLV`/`ODV`). `25:22` also documents scribal euphemism `לְאֹיְבֵי דָוִד` vs. Swete LXX `τῷ Δαυείδ`.
- **`25:25` `נָבָל שְׁמוֹ וּנְבָלָה עִמּוֹ`:** *Nabal [Fool] / folly* paronomasia preserved in all 3 tiers.
- **`25:29` `צְרוּרָה בִּצְרוֹר הַחַיִּים`:** *bundle of the living* locked in all 3 tiers.
- **`25:30` `נָגִיד` (`H5057`):** Locked *ruler [prince]* (`OAV`), *ruler* (`OLV`/`ODV`).
- **`26:10` `יִגָּפֶנּוּ`:** Token `#8` (`HVqi3ms/Sp1cp` mis-tag) properly rendered 3ms *strike him* / *strike him down* across all 3 tiers.
- **`26:19` `אֱלֹהִים אֲחֵרִים`:** Strictly lowercase *other gods* across all 3 tiers.
- **`26:20` `הַקֹּרֵא` (`H7124`):** Genuine *partridge* (not an `H5869` *eye/spring* gloss trap).
- **`27:7` `יָמִים וְאַרְבָּעָה חֳדָשִׁים`:** *days [a full year] and four months* (`OAV`), *a year and four months* (`OLV`), *a full year and four months* (`ODV`); Swete LXX `τέσσαρας μῆνας` (*four months*) documented in note.
- **`27:10` `אַל־פְּשַׁטְתֶּם`:** Interrogative rendered across all 3 tiers (*Where [Against whom] / Where*), with MT `אַל` vs. Swete LXX `Ἐπὶ τίνα` crux documented in note.

### 3.4 Programmatic Fact-Check Results

- **Chapter header stats (`24:1, 25:1, 26:1, 27:1`):** Exact match on verse counts, token counts, `is_paragraph_start` lists, `H3068` counts (`12/12/16/0`), `H430` counts (`0/4/2/0`), and K/Q counts (`13` vv / `15` pairs).
- **Specific internal counts in notes:** `25:24–31` `אֲדֹנִי` (`14×`), `25:11` 1cs pronouns/verbs (`8×`), `25` `אָמָה` (`24,25,28,31,41`) vs. `שִׁפְחָה` (`27,41`) — all exact.
- **Greek citations, token `#` indices, and Strong’s `H\d+` numbers:** **0** mis-citations across all 104 verses.
- **DSS Extant Bounds:** `4Q51` (`4QSamᵃ`: `24:3–5, 8–10, 14–23`; `25:3–12, 20–21, 25–27, 38–40`; `26:9–12, 21–24`; `27:1–2, 8–12`) and `4Q53` (`4QSamᶜ`: strictly `25:30–32`) verified with **0** out-of-bounds claims.
- **Automated OSHB gloss trap leaks:** **0** (`forasmuch`, `Leb Qamay`, `kinsfolk`, `spring` for eyes, `thou`, `Rôsh`, `eat` for *fight*).
