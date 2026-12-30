# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification — Psalms (`PSA`) Batch B17: Chapters 90–97 (Book IV Begins!)

- **Scope:** `PSA 90–97` (`8` chapters, `113` MT verses: `1` prose [`92:1`, `0` `\n`] / `112` poetic incl. Cat B `90:1`, `MT = EV`)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`
- **Prior Reports Audited (Stage 2 Only):**
  - `audit/OT_PSA_90_97_pass2a.md` (`32/32` `exegetical_note` edits verified intact)
  - `audit/OT_PSA_90_97_pass2b.md` (`130` literary/clean-room edits preserved with `6` surgical Pass 3 refinements)
- **Final Certification Stamp (`auditor_model` on ALL `8` files `ch_90.json`–`ch_97.json`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Pass 3 Verdict:** **CERTIFIED & STAMPED (`0` errors, `0` warnings, `auditor_ok: 8/8`)**

---

## 1. Strict Two-Stage Protocol Confirmation

1. **Stage 1 (Strictly Blind — English Only):** Extracted ONLY `verse`, `analytical`, `literary`, and `dynamic` strings from `ch_90.json`–`ch_97.json` (`460` lines) and audited every verse blindly — without opening `data/ot/PSA/`, WLC XML, Swete CSVs, `exegetical_note`, or Pass 2A/2B reports. Also executed a blind mechanical scan across all `113` verses confirming zero ASCII quotes, zero `LORD`, zero `jackal`, zero doubled words, zero single `[...]` in `OLV`/`ODV`, zero `shall`/contractions/vocative `O` in `OLV`/`ODV`, and balanced multi-verse quotation marks (`91:14–16`, `95:8–11`).
2. **Stage 2 (Source Check & Surgical Fixes):** Cross-checked every Stage 1 flag against `data/ot/PSA/ch_90..97.json`, true **Swete LXX `Psa 89–96`** directly from `sources/LXX-Swete-1930/` CSVs (zero reliance on JSON `lxx_text`), `exegetical_note` fields, and Pass 2A/2B reports. Applied **`6` genuine, source-verified surgical fixes across `5` verses** (`ch_91.json`, `ch_94.json`, `ch_95.json`, `ch_97.json`), then verified all hard locks, hygiene checks, and Pass 2A/2B preservation before applying the exact Pass 3 stamp.

---

## 2. Hard-Lock & Final Gate Matrix

| Gate / Hard Lock | Expected | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `8` / `113` | `8` (`17+16+16+5+23+11+13+12`) / `113` | **PASS** |
| Prose vs. Poetry | `1` prose (`92:1`, `0` `\n`) / `112` poetic (Cat B `90:1`, exact parity) | `1` prose (`92:1`, `is_poetry: false`, `0` `\n`) / `112` poetic (`is_poetry: true`, exact line parity) | **PASS** |
| `H3068` (`יְהֹוָה`) | `44` (`OAV: 44 YHWH`, `OLV/ODV: 44 Yahweh`, `0` `LORD`) | `h3068: 44`, `oav_yhwh: 44`, `olv_yahweh: 44`, `odv_yahweh: 44`, `0` `LORD` | **PASS** |
| `H3069` | `0` | `0` | **PASS** |
| `H3050` (*Yah*) | `2` (`94:7, 12`) → `Yah` across ALL `3` tiers | `6/6` hits verified (`94:7` `OAV`/`OLV`/`ODV`, `94:12` `OAV`/`OLV`/`ODV`) | **PASS** |
| Ketiv / Qere | `2/2` (`90:8`, `92:16`) | `kq_ok: 2/2`, `kq_pairs: 2` | **PASS** |
| False `Sp2fs` (`2ms`) | `91:4` (`לָךְ`), `91:11` (`לָּךְ`) masculine `you` | Masculine `you` across all `3` tiers; flagged in `exegetical_note` | **PASS** |
| `91:13` `תַּנִּין` (`H8577b`) | `serpent / dragon` (zero `jackal`) | `OAV`: `serpent [dragon]`, `OLV`: `serpent`, `ODV`: `great serpent` (`0` `jackal`) | **PASS** |
| Pass 2A Preservation | `32/32` `exegetical_note` edits (`22/22` `x-paseq`, BDB, cross-refs) | `22/22` named `paseq`, `10/10` spot-checked lexical/cross-ref edits intact; `0` note edits touched | **PASS** |
| Pass 2B Clean-Room De-Echoing | Zero echoes; zero `OLV`/`ODV` `shall`, `lest`, `behold`, vocative `O`, contractions | Preserved (and `97:1` edits carefully avoid ESV `rejoice ... be glad` order!) | **PASS** |
| Hygiene & Typography | Balanced curly quotes, `0` ASCII quotes, `0` `[...]` in `OLV`/`ODV`, `0` `*`/`_` in notes, `0` bare OXIA, `100%` NFC, `0` doubled words | `0` issues across all `113` verses & notes | **PASS** |
| Exact `auditor_model` Stamp | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Confirmed on all `8/8` chapters (`auditor_ok: 8`) | **PASS** |

---

## 3. Surgical Fixes Applied in Stage 2 (`6` Edits Across `5` Verses)

Every fix below originated from a **Stage 1 blind English flag**, verified against MT WLC and Swete `Psa 89–96`:

| # | Ref | Tier | Before | After | Stage 1 Blind Flag & Stage 2 Source Verdict |
|---:|---|---|---|---|---|
| 1 | `91:2` | `ODV` | `I will confess to Yahweh, “You are my safe haven and my fortress,\nmy God, the one I trust completely!”` | `I will confess to Yahweh, “My safe haven and my fortress,\nmy God—I trust completely in him!”` | **Person/pronoun shift:** MT reads verbless 3ms `בּוֹ` (*in him*), not 2nd-person `You are` (`אֱלֹהַי אֶבְטַח־בּוֹ`). Restores strict MT pronoun alignment while staying distinct from `OAV`/`OLV` and zero echo. |
| 2 | `94:2` | `OLV` | `Rise up, Judge of all the earth;\nreturn to the arrogant what their deeds deserve!` | `Rise up, Judge of the earth;\nreturn to the arrogant what their deeds deserve!` | **Unwarranted quantifier `all`:** MT `שֹׁפֵט הָאָרֶץ` (no `כָּל`) and Swete `93:2` `ὁ κρίνων τὴν γῆν` (no `πάσης`). `all` imported Gen 18:25. Removed cleanly; distinct from `OAV`/`ODV`, zero vocative `O`. |
| 3 | `94:23` | `OLV` | `He will turn their own iniquity back on their heads\nand cut them off in their wickedness—\nYahweh our God will cut them off!` | `He will turn their own iniquity back upon them\nand cut them off in their wickedness—\nYahweh our God will cut them off!` | **Unwarranted anatomical metaphor:** MT `וַיָּשֶׁב עֲלֵיהֶם אֶת־אוֹנָם` (*upon them*, no `רֹאשׁ`) and Swete `93:23` `καὶ ἀποδώσει αὐτοῖς`. Tightened `OLV` to exact MT sense while keeping dynamic `upon their heads` in `ODV`. |
| 4 | `95:7` | `OLV` | `For this one is our God,\nand we are the people he shepherds, the flock beneath his care.\nThis very day, if only you would heed his voice!` | `For he himself is our God,\nand we are the people he shepherds, the flock beneath his care.\nThis very day, if only you would heed his voice!` | **Stiff demonstrative translationese:** MT has personal pronoun `כִּי הוּא אֱלֹהֵינוּ` (Swete `94:7` `ὅτι αὐτός ἐστιν ὁ θεὸς ἡμῶν`), not demonstrative `זֶה`. `For he himself` renders the emphatic fronted pronoun naturally with zero echo. |
| 5 | `97:1` | `OLV` | `Yahweh reigns! Let the earth be glad;\nlet the distant coastlands rejoice!` | `Yahweh reigns! Let the earth be glad;\nlet the many islands rejoice!` | **Genuine lexical drift:** MT `אִיִּים רַבִּים` (`H339` + `H7227` *many*, NOT `רְחוֹקִים` *distant*) and Swete `96:1` `νῆσοι πολλαί`. Restores *many* (`islands` avoids collision with `OAV` `let many coastlands rejoice!` and keeps `be glad ... rejoice` order distinct from ESV). |
| 6 | `97:1` | `ODV` | `Yahweh reigns as king! Let the whole earth rejoice;\nlet all the distant islands and coastlands be glad!` | `Yahweh reigns as king! Let the whole earth celebrate;\nlet the many coastlands and islands be glad!` | **Genuine lexical drift + echo guard:** Replaces `all the distant` with exact `the many` (`רַבִּים` / `πολλαί`), and shifts `rejoice` → `celebrate` so the line pair avoids echoing ESV’s `rejoice ... be glad` cadence. |

---

## 4. Stage 1 Blind Flags Reviewed & Kept (Source-Verified Valid Choices)

All other Stage 1 blind flags were checked directly against MT, Swete `Psa 89–96`, and `exegetical_note` and confirmed faithful and defensible (no unnecessary churn):

- **`90:2` (`OAV` syntax / `from everlasting`):** Accurate literal rendering of `וַתְּחוֹלֵל` and `מֵעוֹלָם עַד־עוֹלָם`.
- **`90:3` (`ODV` `to the earth`):** Valid dynamic clarification of Gen 3:19 dust-return parallelism.
- **`90:5` (`ODV` similes `like a sudden flood ... like a brief sleep`):** Valid dynamic rendering of `זְרַמְתָּם שֵׁנָה יִהְיוּ`.
- **`90:8` (`OAV` sg `hidden [sin]` vs. `OLV`/`ODV` pl `faults`/`sins`):** Exact! `עֲלֻמֵנוּ` is a collective singular Qal passive participle (documented in `exegetical_note`).
- **`90:15` (`OLV` `endured hardship`):** Valid rendering of idiom `רָאִינוּ רָעָה` (*firsthand experience of hardship*).
- **`90:17` (`ODV` `Give lasting worth`):** Valid dynamic rendering of `כּוֹנְנָה עָלֵינוּ` alongside line 3 `endure!`.
- **`91:3` (`ODV` `every devastating plague`):** Generic `every` naturally renders anarthrous `מִדֶּבֶר הַוּוֹת`.
- **`91:4` (`OLV` `wing-feathers ... pinions`):** Crisp rendering of `אֶבְרָתוֹ // כְּנָפָיו`.
- **`91:9` (`ODV` `confess ... and have made`):** Ongoing liturgical confession grounded in completed commitment; natural.
- **`91:15` (`OLV` `I stand beside him`):** Exact present tense matching MT verbless clause `עִמּוֹ־אָנֹכִי` and Swete `90:15` `μετ᾽ αὐτοῦ εἰμι`.
- **`92:7` (`OLV` `cannot know / cannot understand`):** Valid gnomic nuance for Hebrew `yiqtol` (`לֹא יֵדָע ... לֹא־יָבִין`).
- **`92:11` (`ODV` `you have poured fresh, fragrant oil`):** Valid dynamic rendering making God the implied agent of stative `בַּלֹּתִי` (`בָּלַל I`).
- **`92:12` (`OLV` `has seen` / `hear`):** Faithfully mirrors MT’s authentic verb-form shift (`wayyiqtol` `וַתַּבֵּט` // `yiqtol` `תִּשְׁמַעְנָה`, Swete `ἐπεῖδεν` // `εἰσακούσεται`).
- **`92:13–15` (`OLV` present vs. `OAV`/`ODV` future):** Valid gnomic present across all 3 verses for MT `yiqtol` verbs.
- **`93:4` (`OAV` concessive vs. `OLV`/`ODV` comparative):** Famous documented MT syntactic crux explicitly explained in `exegetical_note`.
- **`94:10` (`OAV`/`OLV` suspended colon 2 vs. `ODV` supplied `will he not know?`):** Faithful preservation of MT aposiopesis `הַמְלַמֵּד אָדָם דָּעַת` (explained in `exegetical_note`).
- **`94:13` (`OLV` `quietness from days of adversity`):** Exact match to MT `לְהַשְׁקִיט לוֹ מִימֵי רָע`.
- **`95:3` (`OLV` `an awesome God, / a great King`):** Preserves Pass 2B clean-room de-echoing against commercial `"great God ... great King"`.
- **`96:2` (`OLV` `proclaim his deliverance`):** Clean poetic rendering preserving Pass 2B de-echoing and `1CH 16:23` continuity.
- **`96:13` (`OLV` `rule` for `יִשְׁפֹּט`):** Captures the royal-governance register of `שָׁפַט` while avoiding repetitive `judge`.
- **`97:8` (`OLV`/`ODV` present vs. `OAV` past):** Valid enthronement-hymn prophetic/gnomic present for `Qatal + wayyiqtol`.
- **`97:12` (`ODV` `his holy name!`):** Reflects covenantal parallelism between `זֵכֶר` (*remembrance/memorial*) and `שֵׁם` (*name*, Exod 3:15; documented in `exegetical_note`).

---

## 5. Exact Post-Stamp Verification Output

### `verify_wisdom.verify_range("PSA", range(90, 98))`
```text
{'book': 'PSA', 'chapters': 8, 'verses': 113, 'issues': [], 'warnings': [], 'info': [],
 'h3068': 44, 'h3069': 0, 'h3050': 2,
 'oav_yhwh': 44, 'olv_yahweh': 44, 'odv_yahweh': 44,
 'poetry': 112, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 8}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`ch = 90..97`)
```text
PSA 90: errs=[], warns=[], auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 91: errs=[], warns=[], auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 92: errs=[], warns=[], auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 93: errs=[], warns=[], auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 94: errs=[], warns=[], auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 95: errs=[], warns=[], auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 96: errs=[], warns=[], auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 97: errs=[], warns=[], auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'

ALL_CLEAN = True
```

**Pass 3 Status: COMPLETE — Psalms Batch B17 (`PSA 90–97`) is certified, stamped, and publication-ready.**
