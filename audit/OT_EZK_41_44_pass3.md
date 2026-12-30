# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification Report — Ezekiel (`EZK`) Chapters 41–44

- **Scope:** `EZK 41–44` (`4` chapters, `104` prose verses)
- **Status:** **CERTIFIED & STAMPED** (`0` errors, `0` warnings across all 4 chapters)
- **Exact `auditor_model` Stamp Applied to `ch_41.json`–`ch_44.json`:**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Files Certified:**
  - `json/ot/EZK/ch_41.json` (`26` vv, `auditor_model` stamped)
  - `json/ot/EZK/ch_42.json` (`20` vv, `auditor_model` stamped)
  - `json/ot/EZK/ch_43.json` (`27` vv, `auditor_model` stamped)
  - `json/ot/EZK/ch_44.json` (`31` vv, `auditor_model` stamped)
- **Prior Reports Verified (read only in Stage 2):**
  - `audit/OT_EZK_41_44_pass2a.md` (`9/9` edits preserved intact)
  - `audit/OT_EZK_41_44_pass2b.md` (`42` verses / `52` field edits preserved intact)
- **Translation / Note Edits Applied in Pass 3:** **`0`** (all Stage 1 blind flags adjudicated against MT `data/ot/EZK/ch_41..44.json` and Swete LXX `00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`; zero genuine errors found)
- **Governance:** `CHARTER.md` (v2.0)

---

## 1. Strict Two-Stage Protocol Attestation

1. **Stage 1 (Strictly Blind — English Only):** Extracted solely `verse`, `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`) across `EZK 41–44` into isolated scratch files (`stage1_ch41.txt`–`stage1_ch44.txt`) and audited all `104` verses sequentially without opening `data/ot/EZK/`, WLC XML, Swete LXX CSV, `exegetical_note`, or Pass 2A/2B reports. Flagged `74` verses across `ch. 41` (`22`), `ch. 42` (`18`), `ch. 43` (`17`), and `ch. 44` (`17`) for source checking (text-critical cruxes, architectural directions/dimensions, person/number shifts, dynamic glossing, and tier alignment).
2. **Stage 2 (Source Check & Hard-Lock Audit):** Opened `data/ot/EZK/ch_41..44.json`, Swete `Eze.41–44`, `exegetical_note`, `OT_EZK_41_44_pass2a.md`, and `OT_EZK_41_44_pass2b.md`. Adjudicated every Stage 1 flag against Hebrew MT and Swete LXX Greek, ran full automated parity checks (divine names, `H136`/`H430`, `בֶּן־אָדָם`, K/Q, negations, numerals, directions, curly quotes, markup, register, NFC, bare `OXIA`), preserved all `9/9` Pass 2A edits and Pass 2B harmonization/de-echoing, stamped `auditor_model`, and ran both repo validators.

---

## 2. Hard Locks & Prior-Pass Preservation Matrix

| Gate / Lock | Required | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `104` vv | `4` ch / `104` vv (`41:26`, `42:20`, `43:27`, `44:31`) | PASS |
| Prose / Poetry / `\n` | `104` prose / `0` poetry / `0` `\n` | `104` prose / `0` poetry / `0` `\n` | PASS |
| `H3068` (`יְהוָה` / `יְהֹוָה`) | `13` | `13` (`41:22; 42:13; 43:4, 5, 24 [2]; 44:2 [2], 3, 4 [2], 5 [2]`) | PASS |
| `H3069` (`אֲדֹנָי יְהוִה` / `יְהֹוִה`) | `8` | `8` (`43:18, 19, 27; 44:6, 9, 12, 15, 27`) | PASS |
| `YHWH` / `Yahweh` Totals | `21 / 21 / 21` | `OAV: 21`, `OLV: 21`, `ODV: 21` | PASS |
| `H3069` Compound Locks | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` (`8/8/8`) | `OAV: 8`, `OLV: 8`, `ODV: 8`; `0` `LORD`, `0` `Lord GOD` | PASS |
| Exact `H136` / `H430` | `8` / `2` | `H136: 8` (`43:18,19,27; 44:6,9,12,15,27`), `H430: 2` (`43:2; 44:2`) | PASS |
| `בֶּן־אָדָם` (`4×`) | `son of man` (`OAV`/`OLV`) / `mortal` (`ODV`) | `OAV: 4`, `OLV: 4`, `ODV: 4` (`43:7, 10, 18; 44:5`) | PASS |
| Masoretic *Ketiv/Qere* | `10v / 13p` intact | `10v / 13p` (`41:8, 15; 42:9 [2], 14, 16; 43:11 [2], 16, 26; 44:5, 24 [2]`) | PASS |
| Curly Quotes Balanced (per tier/ch) | 100% balanced; `0` ASCII quotes | `ch_41: “2/”2`, `ch_42: “1/”1`, `ch_43: “2/”2`, `ch_44: “2/”2 ‘1/’1` (all 3 tiers); `ascii_q=0` | PASS |
| Brackets / Markdown / Register | `0` `[...]` in `OLV`/`ODV`; `0` `*`/`_` in notes; `0` `ODV` `shall`/contractions; `0` doubled words; `0` identical `OLV`/`ODV` | `single_bracket=0`, `stray_md=0`, `odv_shall=0`, `odv_contr=0`, `doubled_words=[]`, `olv_odv_identical=[]` | PASS |
| Architectural & Archaic Locks | `0` `courtyard` in `OLV`; `0` `court` in `ODV`; `0` `shall`/`behold`/`beheld`/`lest` in `OLV`/`ODV` | `0` / `0` / `0` | PASS |
| Unicode Hygiene | `0` non-NFC / `0` bare `OXIA` (`U+1FFD`) | `non_nfc=0`, `bare_oxia=0` | PASS |
| Pass 2A Edits Preserved | `9/9` intact | `9/9` verified intact (`41:15 ODV`, `41:19 note`, `41:21 note`, `42:3 note H862b`, `42:5 note H862b`, `42:10 OLV/ODV`, `42:16 note πεντακοσίων πηχῶν`, `44:12 note 3:20; 21:20`, `44:24 note` sanitized) | PASS |

---

## 3. Itemized Stage 1 Blind Flags & Stage 2 Verdicts

### Ezekiel 41 (`22` verses reviewed blind; `0` edits required)

| Ref | Stage 1 Blind Flag | Stage 2 Verdict (MT / Swete LXX Basis) |
|---|---|---|
| `41:1` | Odd phrase `width of the tent` | **PASS.** MT `רֹחַב הָאֹהֶל` (`H168`, Tabernacle echo; Swete `τὸ αἰλάμ`); noted in `exegetical_note`. |
| `41:2` | `its length` pronoun clarification | **PASS.** Unambiguous main-hall dimensions (`40 × 20`). |
| `41:3` | `width of the doorway: seven cubits` after `6` cubits; ODV `by himself` | **PASS.** MT `וְרֹחַב הַפֶּתַח שֶׁבַע אַמּוֹת` (Swete clarifies `ἐπωμίδας ... ἑπτὰ ἔνθεν καὶ ... ἑπτὰ ἔνθεν`); ODV `by himself` captures Qal `וּבָא` shift vs. Hiphil `וַיְבִיאֵנִי` (`41:1`). |
| `41:4` | `facing` (`OAV`) vs. `beyond` (`OLV`/`ODV`) | **PASS.** MT `אֶל־פְּנֵי הַהֵיכָל`; valid architectural rendering of inner sanctuary position. |
| `41:5–6` | Triple `round-about`; `three and thirty times`; seemingly paradoxical support clause | **PASS.** Faithful to MT `סָבִיב ׀ סָבִיב ... סָבִיב`, `שָׁלוֹשׁ וּשְׁלֹשִׁים פְּעָמִים`, and stepped ledge beams (`אֲחוּזִים`); `OLV`/`ODV` clarify cleanly. |
| `41:7` | Dense stepped-wall syntax; ODV `a stairway led` | **PASS.** MT `מוּסַב` hapax; `יַעֲלֶה` (`one goes up`). ODV dynamic clarity acceptable, zero factual drift. |
| `41:8` | K/Q & `to [the] joint [full-cubit]` | **PASS.** Primary tiers follow Qere `מוּסְדוֹת`; `אַצִּילָה` explained in note. |
| `41:9–11` | `open-space` / `terrace`; `OLV`/`ODV` supply `priestly` / `priests’` | **PASS.** MT `הַמֻּנָּח` / `הַלְּשָׁכוֹת` (detailed in `42:1–14`); accurate architectural referent. |
| `41:12–14` | ODV `behind the temple` & `ninety cubits long inside`; `OLV`/`ODV` `western building` | **PASS.** Geometrically exact (`5 + 90 + 5 = 100` exterior, `90` interior; `5 + 70 + 5 + 20 = 100`); matches `41:15`. |
| `41:15` | Sentence break into `41:16`; ODV locative `Inside the inner main hall and the vestibules facing the courtyard,` | **PASS.** Preserves Pass 2A edit #1 (`2` architectural zones matching MT `וְהַהֵיכָל הַפְּנִימִי וְאֻלַמֵּי הֶחָצֵר`). |
| `41:16` | `latticed` (`OLV`) vs. `covered` (`OAV`/`ODV`); `for [the] three of them` | **PASS.** MT `מְכֻסּוֹת` (`covered/latticed`) and `לִשְׁלָשְׁתָּם` (`three stories`). |
| `41:17` | Two inner/outer pairs in MT | **PASS.** Both `OLV` and `ODV` preserve both inner/outer specifications cleanly. |
| `41:19` | ODV adds `interior` | **PASS.** Accurate to context (`41:19–20`). Note preserves Pass 2A edit #2 (`H3715a` `31× OT`). |
| `41:21` | `OLV` retains `an appearance like the same appearance` | **PASS.** Intentional fidelity to opaque MT `הַמַּרְאֶה כַּמַּרְאֶה`; note preserves Pass 2A edit #3 (`across vv. 21–22a`). |
| `41:22` | `OAV` repeats `length` vs. `OLV`/`ODV` `base` | **PASS.** MT `וְאָרְכּוֹ` vs. Swete `ἡ βάσις αὐτοῦ`; documented verbatim in note. |
| `41:24, 26` | `hinged folding` (`ODV`); `carved palm trees` (`OLV`); `canopies` (`עֻבִּים`) | **PASS.** Faithful to MT `מוּסַבּוֹת`, `תִּמֹרִים`, and `הָעֻבִּים`. |

### Ezekiel 42 (`18` verses reviewed blind; `0` edits required)

| Ref | Stage 1 Blind Flag | Stage 2 Verdict (MT / Swete LXX Basis) |
|---|---|---|
| `42:1–2` | `western building`; clipped `42:2` | **PASS.** Matches `41:12` referent and MT `אַמּוֹת הַמֵּאָה`. |
| `42:4` | `a way of one cubit` beside `ten cubits width` | **PASS.** MT `דֶּרֶךְ אַמָּה אֶחָת`; Swete LXX `πήχεις ἑκατὸν` documented in note. |
| `42:5–6` | Stepped-back setback phrasing | **PASS.** Accurate inverse of `41:7`; Pass 2A edits #4–5 (`H862b`) intact. |
| `42:8–9` | ODV `inner row`; K/Q `וּמִתַּחַת הַלְּשָׁכוֹת` / `הַמֵּבִיא` | **PASS.** Exact layout match to `v. 7` (`50 + 50 = 100`); primary tiers follow Qere. |
| `42:10` | MT `toward the east` vs. LXX `south` | **PASS.** Preserves Pass 2A edit #6 (`בְּרֹחַב גֶּדֶר` = width) and Pass 2B `court` lock (`OLV`); LXX crux noted. |
| `42:11–12` | `OLV` `just like the appearance`; `ODV` `from the east` vs. `toward the east` | **PASS.** Faithful to `כְּמַרְאֵה`; `from the east as one enters them` accurately reflects approach direction in `ODV`. |
| `42:13–14` | Negation/sequence logic in `42:14` (`and` vs. `but` vs. `until`) | **PASS.** All 3 tiers accurately render the priestly garment-change requirement (`וְלֹא־יֵצְאוּ ... וְשָׁם יַנִּיחוּ ... וְלָבְשׁוּ`); `sacred chambers` harmonized with `44:19`; Qere `וְלָבְשׁוּ` followed. |
| `42:15–20` | `reeds` vs. `cubits`; `round-about` absent in `18–19`; `ODV` `five hundred units` in `42:20` | **PASS.** Follows MT Qere `מֵאוֹת` (`42:16`), preserves absence of `סָבִיב` in `18–19`, and preserves unitless MT `42:20`; Pass 2A edit #7 (`πεντακοσίων πηχῶν`) intact. |

### Ezekiel 43 (`17` verses reviewed blind; `0` edits required)

| Ref | Stage 1 Blind Flag | Stage 2 Verdict (MT / Swete LXX Basis) |
|---|---|---|
| `43:3` | 1st-person `when I came to destroy the city`; `visions` plural | **PASS.** Exact MT `בְּבֹאִי לְשַׁחֵת` and plural `וּמַרְאוֹת`; Swete `χρῖσαι` noted. |
| `43:6` | `ODV` adds `bronze-like` | **PASS.** Callback to `40:3` (`אִישׁ` bronze surveyor); clean dynamic clarity. |
| `43:7–8` | `high-places`; `ODV` splits `43:7`–`8` | **PASS.** MT `בָּמוֹתָם` (and `בְּמוֹתָם` alternate) explained; independent sentence in `ODV` `43:8` smooths English cleanly. |
| `43:10–11` | Repeated `all its designs` in `OAV`/`OLV` | **PASS.** MT genuinely repeats `וְכָל־צוּרֹתָו ... וְכָל־צוּרֹתָיו` (both Qere `its designs` + WLC `n=q`); `ODV` compresses idiomatically. |
| `43:13–14` | `the cubit [high]`; `base-height [back]`; `width the cubit` | **PASS.** Faithful to MT `הָאַמָּה` and `גַּב`; `OLV`/`ODV` harmonize `lower`/`upper` ledge clearly. |
| `43:15–17` | `Harel`/`Ariel` K/Q; `ODV` `surrounding the base` | **PASS.** `OAV` marks `[Harel]`/`[Ariel]`; `v. 16` follows Qere `וְהָאֲרִיאֵל`; `surrounding the base` in `ODV 43:17` avoids ambiguous `it` antecedent. |
| `43:20–22` | `ODV` specifies `upper ledge` & `the priests`; voice shift in `43:21` | **PASS.** `43:21` renders impersonal `וּשְׂרָפוֹ` (`one will burn it` / `it will be burned` / `have it burned`); `43:20` upper ledge matches `43:17` rim. |
| `43:25–27` | `2ms → 3mp` shift in `43:25`; `fill its hands` K/Q in `43:26`; `OLV` drops `and onward` phrasing | **PASS.** `OAV`/`OLV` preserve `you … they` (`43:25`); `43:26` follows Qere `יָדָיו` (`dual`); `OLV` `starting on the eighth day` cleanly conveys `וָהָלְאָה`. |

### Ezekiel 44 (`17` verses reviewed blind; `0` edits required)

| Ref | Stage 1 Blind Flag | Stage 2 Verdict (MT / Swete LXX Basis) |
|---|---|---|
| `44:3` | `ODV` adds `inside its vestibule` / `from the courtyard side` | **PASS.** Faithful spatial clarity for `יֵשֶׁב־בּוֹ` (`gate` stays shut; enters via `אֻלָם הַשַּׁעַר`). |
| `44:5` | `ODV` `who may enter … who must be excluded` | **PASS.** Legitimate clean-room dynamic rendering of `לִמְבוֹא הַבַּיִת בְּכֹל מוֹצָאֵי הַמִּקְדָּשׁ` framing vv. 6–31; Qere `תּוֹרֹתָיו` followed. |
| `44:6–9` | `2mp → 3mp` `they broke` (`44:7`); `ODV` `Instead of` (`44:8`); nested quote `‘` opened at `44:6` | **PASS.** MT `וַיָּפֵרוּ` (`44:7`) preserved in `OAV`/`OLV` and smoothed cleanly in `ODV`; `44:8` `Instead of` captures `לֹא שְׁמַרְתֶּם` without losing negation; `‘` stays open through `44:31` (`’ ”`). |
| `44:11, 13` | `oversight [guards]`; `ODV` merges `shame of the detestable things` | **PASS.** Faithful to MT `פְּקֻדּוֹת` and `כְּלִמָּתָם וְתוֹעֲבוֹתָם`. Pass 2A edit #8 (`44:12` note `3:20; 21:20`) intact. |
| `44:15–16` | `ODV` adds `alone` (`they alone`) | **PASS.** Directly reflects emphatic fronted MT pronouns `הֵמָּה ... הֵמָּה ... וְהֵמָּה`. |
| `44:19–20` | Double `to the outer court` in `OAV`; `long-hair [locks]` | **PASS.** Classic MT dittography in `44:19` preserved transparently in `OAV` and collapsed in `OLV`/`ODV` (matching Swete `1×`). |
| `44:24–26` | `K/Q` pairs (`44:24`); `sg → pl` shift (`44:25`); `ODV` active `wait` (`44:26`) | **PASS.** Primary tiers follow Qere `לְמִשְׁפָּט` / `יִשְׁפְּטוּהוּ`; Pass 2A edit #9 (`44:24` note) intact; `44:25` MT `יָבוֹא ... יִטַּמָּאוּ` faithfully handled; `44:26` dynamic clarity clean. |
| `44:28, 31` | `ODV` `This priesthood`; nested quote close `’ ”` | **PASS.** Matches feminine `וְהָיְתָה` referent explained in note; `44:31` cleanly closes both `‘` (`44:6`) and `“` (`44:5`). |

---

## 4. Automated Negation, Numeral & Directional Parity Audit

- **Negation parity (`H3808`, `H408`, `H369`, `H1115`, `H1077`):** `0` dropped negations across all `104` verses (`44:8 ODV` `Instead of` expresses the `לֹא ... וַתְּשִׂימוּן` contrast idiomatically; `43:7 OLV` uses dignified English negative concord `No more ... neither ... nor`).
- **Directional & numeral parity (`north`/`south`/`east`/`west`, numerals `two`–`hundred`):** `0` genuine mismatches; minor automated hits confirmed benign (`lowest` substring, `each`/`double`/`square` idioms, contextual `western building`/`northern block` clarifications).

---

## 5. Post-Stamp Validator Outputs

### `python pipeline\verify_major_prophets.py EZK`
```text
=== EZK VERIFICATION ===
Chapters: 48 | Verses: 1273 | auditor_model: 44/48
Divine Name tokens: H3068=217, H3069=217, H3050=0 | OAV YHWH=434, OLV Yahweh=434, ODV Yahweh=434
Poetry: 110 | Sheol: 5/5 | K/Q noted: 99/99 (134 pairs)
Errors (4):
  [ERR] EZK 45: missing auditor_model
  [ERR] EZK 46: missing auditor_model
  [ERR] EZK 47: missing auditor_model
  [ERR] EZK 48: missing auditor_model
```
*(**`0` errors and `0` warnings for `EZK 41–44`**; `auditor_model: 44/48` confirmed.)*

### `export_bible.audit_ot_chapter("EZK", ch, src, tr)`
```text
EZK 41: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EZK 42: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EZK 43: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EZK 44: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
```

**Final Verdict:** **Ezekiel Chapters 41–44 (`104` prose verses) are CERTIFIED COMPLETE and stamped under Pass 3 Strict Two-Stage Blind Back-Translation.**
