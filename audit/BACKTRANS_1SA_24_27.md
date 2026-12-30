# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off — 1 Samuel 24–27 (`1SA 24–27`)

- **Scope:** `1SA 24–27` (4 chapters, **104 prose verses**, **1,807 WLC/OSHB tokens** — En-gedi, Abigail & Nabal, Hachilah, and Ziklag)
- **Governance:** `CHARTER.md` v2.0 (strict Two-Stage Blind Back-Translation Protocol, clean-room independence, locked glossary, verified extant Qumran bounds)
- **Stage 1 Blind Scratch File:** `<local-path>` *(saved verbatim prior to reading ANY `OAV`, `exegetical_note`, WLC Hebrew, `brief_1SA.md`, `glossary_historical.json`, or prior Pass 2A/2B audit reports)*
- **Files Audited & Stamped:** `json/ot/1SA/ch_24.json` through `ch_27.json`
- **Pass 3 Surgical Edits Applied:** **`13` total edits** (`ch_24`: `4` `ODV`; `ch_25`: `1` `OLV` + `4` `ODV`; `ch_26`: `2` `ODV`; `ch_27`: `1` `OLV` + `1` `ODV` — `2` `OLV`, `11` `ODV`, `0` `OAV`, `0` `exegetical_note`)
- **`auditor_model` Stamp (ALL 4 chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Executive Final Gate Summary

| Verification Gate | Required | Final Verified Result | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter('1SA', c, src, tr)` | `0 errors, 0 warnings` (`c = 24–27`) | `ch_24`: `0/0` · `ch_25`: `0/0` · `ch_26`: `0/0` · `ch_27`: `0/0` | PASS |
| Exact `auditor_model` Stamp (`ch_24..27`) | Exact 5-Pass Committee string | Matches identically across all 4 JSON files | PASS |
| Verse & Prose Format Lock | `104` vv, `is_poetry: false`, `0` `\n` | `104/104` `false` (incl. `24:14`), `0` `\n` | PASS |
| `H3068` Divine Name Lock (`ch_24..26`) | `40/40/40` (`12, 12, 16`; `0` `LORD`) | `ch_24`: `12/12/12` · `ch_25`: `12/12/12` · `ch_26`: `16/16/16` · `0` `LORD` | PASS |
| `H3068` Divine Name Lock (`ch_27`) | **`0/0/0`** across all 3 tiers | **`0/0/0`** (`0` `YHWH`, `0` `Yahweh`, `0` `LORD`) | PASS |
| Locked *Yahweh’s anointed* (`24:7[×2],11; 26:9,11,16,23`) | 100% locked | `7/7` exact in `OLV` (*Yahweh’s anointed*) & `ODV` (*Yahweh’s anointed one*) | PASS |
| `26:19` *other gods* / `26:10` *strike him* | Lowercase / `3ms` energic override | Verified in all 3 tiers (`OAV`, `OLV`, `ODV`) | PASS |
| *Ketiv/Qere* Hard Lock (`13` vv / `15` pairs) | `Qere` in tiers + `Ketiv`/`Qere` in notes | `13/13` vv, `15/15` pairs verified verbatim (`24:5,9,19; 25:3,18[×2],34; 26:5,7[×2],11,16,22; 27:4,8`) | PASS |
| All `7` Pass 2A Surgical Edits Preserved | 100% intact | `24:19 ODV`, `25:6 ODV`, `25:18 ODV`, `26:5 OLV/ODV`, `26:14 ODV`, `27:12 ODV` intact | PASS |
| Straight ASCII Quotes (`'`/`"`) | `0` across all fields & notes | `0` | PASS |
| Chapter-Level Curly Quote Balance (`check_curly_balance`) | `0` issues across all 4 chapters | `ch_24..27`: `PASS (0 issues)` across all 3 tiers + notes | PASS |
| Stray Markdown `*`/`_` in `exegetical_note` | `0` | `0` | PASS |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall` or Contractions in `ODV` | `0` | `0` | PASS |
| Word-to-Token Ratio Bounds | `[0.85, 4.20]` | **`[1.09, 2.88]`** (`ch_24`: `[1.13, 2.58]` · `ch_25`: `[1.19, 2.88]` · `ch_26`: `[1.16, 2.33]` · `ch_27`: `[1.09, 2.33]`) | PASS |

---

## 2. Complete Itemized Pass 3 Surgical Edits (`13` Total: `2` `OLV`, `11` `ODV`)

Every edit below resolved a genuine ambiguity, omission, undertranslation, semantic error, theological drift, or awkward English construction caught blindly in Stage 1 and confirmed directly against the WLC Hebrew text in Stage 2:

| # | Ref | Tier | Stage 1 Blind Flag | Before | After | Source Verification (WLC / Lock) |
|---:|---|---|---|---|---|---|
| 1 | `1SA 24:5` | `ODV` | Theological/tense drift (`promised` / `I will hand`) | `“This is the very day Yahweh promised you when he said, ‘I will hand your enemy over to you so you can do to him whatever you see fit.’”` | `“This is the very day Yahweh spoke of when he said, ‘I am handing your enemy over to you so you can do to him whatever you see fit.’”` | MT `אֲשֶׁר־אָמַר ... הִנֵּה אָנֹכִי נֹתֵן` (*spoke of … I am handing*); aligns with `24:5` note noting no prior canonical oracle exists. |
| 2 | `1SA 24:6` | `ODV` | Broken lexeme echo (`a piece of`) | `for having cut off a piece of Saul’s robe.` | `for having cut off the corner of Saul’s robe.` | Restores royal `כָּנָף` (`H3671`) *corner* echo linking `24:5–6, 12`. |
| 3 | `1SA 24:18` | `ODV` | Lost identical-verb parallelism (`treated` vs. `repaid`) | `You have treated me with goodness, while I have repaid you with evil.` | `You have treated me with goodness, while I have treated you with evil.` | Restores exact parallel verb `גָּמַל` (`H1580`) across both clauses. |
| 4 | `1SA 24:22` | `ODV` | Omission of `אַחֲרָי` | `that you will never destroy my descendants or erase my name from my father’s line.”` | `that you will never destroy my descendants after me or erase my name from my father’s line.”` | Restores omitted MT `אַחֲרָי` (*after me*). |
| 5 | `1SA 25:3` | `ODV` | Undertranslation of `רַע` (`ill-mannered`) | `while Nabal was harsh and ill-mannered in all his dealings;` | `while Nabal was harsh and evil in all his dealings;` | MT `וְרַע מַעֲלָלִים` (`H7451`, locked *evil* — stronger than mere etiquette). |
| 6 | `1SA 25:5` | `ODV` | Omission of `בִשְׁמִי` + ungrounded `warm` | `and convey my warm greetings of peace to him.` | `and greet him with peace in my name.` | Restores diplomatic formula `בִשְׁמִי` (*in my name*), echoed in `25:9` (*in David’s name*), and removes ungrounded *warm*. |
| 7 | `1SA 25:27` | `OLV` | Major semantic error (`parting gift`) | `And now let this parting gift which your servant has brought to my lord` | `And now let this gift of blessing which your servant has brought to my lord` | MT `הַבְּרָכָה הַזֹּאת` (`H1293`, goodwill/blessing gift — no parting is taking place). |
| 8 | `1SA 25:29` | `ODV` | Tone/metaphor drift (`tucked safely`) | `Yahweh your God will keep my lord’s life tucked safely inside the bundle of the living—` | `Yahweh your God will keep my lord’s life securely bound inside the bundle of the living—` | Restores dignified Hebrew metaphor `צְרוּרָה` (*bound*) inside locked *bundle of the living*. |
| 9 | `1SA 25:39` | `ODV` | Glossary inconsistency (`Praise be` vs. `Blessed be`) | `“Praise be to Yahweh,` | `“Blessed be Yahweh,` | Matches `25:32 ODV` and glossary lock `H1288` (`בָּרַךְ` = *bless*). |
| 10 | `1SA 26:1` | `ODV` | Ungrounded addition (`Once again`) | `Once again the people of Ziph went to Saul at Gibeah and reported,` | `The people of Ziph went to Saul at Gibeah and reported,` | MT has no *once again*; removes interpretive stance on the `23:19` / `26:1` doublet question. |
| 11 | `1SA 26:19` | `ODV` | Narrowing gloss (`appeasing`) | `let him accept an appeasing offering.` | `let him accept an offering.` | MT `מִנְחָה` (`H4503`) denotes an *offering/tribute*; removes narrower *appeasing* gloss. |
| 12 | `1SA 27:3` | `OLV` | Awkward repeated subject (`along with David`) | `every man with his household, along with David and his two wives,` | `every man with his household—David and his two wives,` | Mirrors Hebrew apposition (`דָּוִד וּשְׁתֵּי נָשָׁיו`), eliminating implication of two Davids. |
| 13 | `1SA 27:5` | `ODV` | Theological/idiomatic drift (`earned your favor`) | `“If I have earned your favor, please assign me a place` | `“If I have found favor with you, please assign me a place` | MT `מָצָאתִי חֵן` (`H2580`) denotes *favor found/granted*, not merit *earned*. |

---

## 3. Disposition of Remaining Stage 1 Blind Flags (Verified Acceptable — No Edit Required)

All other Stage 1 flags were reconciled against WLC, Swete LXX (`B`), `glossary_historical.json`, and existing `exegetical_note` entries and judged **faithful, idiomatic, or already locked** (preventing unnecessary churn):

- **`24:1–4, 7–11, 13, 15–17, 19–20, 23`:** Dynamic compressions/expansions (`rocky`, `messengers`, `stone`, `shadows`, `really`, `broke down`, `mountain`, `helplessly`, `richly`) and register differences (`lord`/`master`, `anointed`/`anointed one`, `deep recesses`/`shadows`, `cover his feet`/`relieve himself`, `arbiter`/`judge`, `good road`/`unharmed`) accurately reflect MT within the three-tier register spectrum. `24:19 ODV` Pass 2A edit preserved verbatim.
- **`24:11` (`wəʾāmar` / `wattāḥos`):** `OLV` (*One spoke of killing you, yet I had pity on you*) and `ODV` (*Someone urged me to kill you, yet I chose to spare your life*) accurately resolve MT’s terse impersonal/elliptic syntax (explained in note).
- **`25:2, 6, 8–10, 14, 17–18, 20, 22, 24–26, 28, 31, 33–34, 36–37, 41`:** `25:6` (*To life!* / *May you live long!* — Pass 2A edit intact), `25:9` (`wayyānûḥû` *waited*), `25:14` (`wayyāʿaṭ` *flew into a rage* / *screamed insults*), `25:18` (*seahs* in `OAV`/`OLV`, *measures* in `ODV`; `two wineskins` Pass 2A edit intact), `25:22, 34` (decorous euphemism for `maštîn bəqîr`), `25:25` (Nabal/*Fool* wordplay), `25:36 ODV` (*anything at all* for merism `qāṭōn wəgādôl`), and `25:41` (`ʾāmâ` vs. `šipḥâ` contrast in `OLV`) all verified accurate.
- **`26:5, 7–11, 13, 15–16, 20, 22, 24–25`:** `26:5 OLV/ODV` and `26:14 ODV` Pass 2A edits intact; `26:10` locked `strike him` / `strike him down`; `26:13 ODV` *valley* matches Judean ravine note; `26:20` *partridge* (`H7124`) & *mountains* (`OLV`)/*hills* (`ODV`); `26:24` *stood dear* (`gādəlâ`) vivid in `OLV`; `26:25` supplied object *great deeds/things* idiomatic for absolute `ʿāśōh taʿăśeh`.
- **`27:1, 4, 7–12`:** Strictly **`0/0/0`** `YHWH`/`Yahweh`/`LORD`; `27:7` *a year and four months* (`yāmîm` idiom); `27:10` interrogative *Where* (`ʾal` crux annotated); `27:11` direct quote preserved in `OLV` (*‘This is what David has done.’*); `27:12 ODV` Pass 2A edit (*servant*, zero *loyal*) intact.

---

## 4. Final Sign-Off

`1SA 24–27` (**4 chapters, 104 prose verses, 1,807 WLC tokens**) has completed **all 5 passes** (`0` Philological Brief, `1` Draft, `2A` Fidelity, `2B` Literary/Clean-Room, `3` Two-Stage Blind Back-Translation) with **`0 errors, 0 warnings`** on `export_bible.audit_ot_chapter`, **`0` curly-quote issues**, **100% locked glossary & K/Q compliance**, **strict `0/0/0` `YHWH`/`Yahweh` in `ch_27`**, and the exact 5-Pass Committee `auditor_model` stamp written to `ch_24.json` through `ch_27.json`.

**Status: SIGNED OFF — READY FOR EXPORT & PUBLICATION.**
