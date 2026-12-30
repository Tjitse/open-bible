# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification — Jeremiah (`JER`) Chapters 45–48

- **Scope:** `JER 45–48` (`4` chapters, `87` verses: `9` prose / `78` poetry — Baruch colophon + Oracles Against the Nations: Egypt, Philistia, Moab)
- **Files Certified & Stamped:**
  - `json/ot/JER/ch_45.json` (`5` vv — `0` Pass 3 edits; stamped)
  - `json/ot/JER/ch_46.json` (`28` vv — `3` vv / `3` field edits; stamped)
  - `json/ot/JER/ch_47.json` (`7` vv — `0` Pass 3 edits; stamped)
  - `json/ot/JER/ch_48.json` (`47` vv — `1` v / `2` field edits; stamped)
- **Total Pass 3 Surgical Edits Applied:** **`4` verses / `5` field replacements** (`3` `OLV`, `2` `ODV`; `0` `OAV`, `0` `exegetical_note`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`
- **Prior Reports Preserved:** `OT_JER_45_48_pass2a.md` (all `5` edits preserved verbatim) and `OT_JER_45_48_pass2b.md` (`45:5` `plunder` harmonization and de-echoing preserved; `ch_21.json` untouched).
- **Exact `auditor_model` Stamp Applied (all `4` files):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 — Strictly Blind English-Only Audit Flags

*Protocol:* Only the raw English `analytical`, `literary`, and `dynamic` strings of `JER 45–48` (`87` vv) were extracted and audited **before** opening `data/ot/JER/`, Swete LXX TSV files, `exegetical_note`, or the Pass 2A/2B reports.

| Ref | Blind Flag / Observation | Category |
|---|---|---|
| `45:1` | `OAV` closes with `saying:`; `OLV`/`ODV` omit it. | Minor smoothing |
| `45:2` | `OAV`/`OLV` `concerning you` vs. `ODV` `to you`. | Preposition nuance |
| `45:3` | `OAV` `please` / `OLV` `now` / `ODV` `Oh`; `OAV` `I have not found` vs. `ODV` `I can find no relief`. | Particle / modal nuance |
| `45:4` | `OAV` `and [so with] all the land [earth] it [is]!` vs. `OLV`/`ODV` `indeed, this entire land` / `yes, throughout the whole land`. | Elliptical clause check |
| `45:5` | `OAV` `war-booty` vs. `OLV`/`ODV` `plunder`; `OAV` `where you will go there` pleonasm. | Term harmony / syntax |
| `46:2, 13, 26` | `OAV` `Nebuchadrezzar` vs. `OLV`/`ODV` `Nebuchadnezzar`; `46:2 ODV` active → passive `was crushed by`. | Orthography / voice |
| `46:4` | `OAV` `Take-your-stand in helmets` vs. `OLV` `Hold your posts` vs. `ODV` `Fall into line`. | Imperative nuance |
| `46:5` | `OAV`/`OLV` `Why` vs. `ODV` `what`; `ODV` adds `finest` (`warriors`). | Interrogative / intensifier |
| `46:6` | `OAV`/`OLV` jussive `Let not ... flee/escape` vs. `ODV` indicative `cannot get away/escape`. | Mood check |
| `46:8` | `OAV`/`OLV` singular collective `the city` vs. `ODV` plural `cities`; personified `he` for Egypt. | Number / pronoun |
| `46:9` | `ODV` compresses doubled participle `wielders [and] benders of [the] bow` to `drawing their bows`. | Compression |
| **`46:10`** | **`OAV`/`ODV` open with adversative `Yet` while `OLV` opens with causal `For` (and line 4 also starts with `for`).** | **Connector / tier drift** |
| **`46:14`** | **`OAV`/`ODV` use singular `yourself`, while `OLV` shifts to plural `yourselves` (`brace yourselves`).** | **Number mismatch** |
| `46:15` | `OAV` preserves singular verb (`mighty-one [mighty-ones] ... He ... him`); `OLV`/`ODV` pluralize (`champions ... They ... them`). | Number crux |
| `46:16` | `OAV` `He` antecedent (Yahweh from v. 15). | Antecedent clarity |
| `46:17` | `OAV` `a din [Shaon]` vs. `OLV` `bluster` vs. `ODV` `empty noise`; `there` across all tiers. | Wordplay check |
| `46:18` | `ODV` supplies `conqueror` and `towers` for `one will come`. | Dynamic clarity |
| `46:19` | `ODV` drops `Daughter` (`people living in Egypt`); `OAV` `Noph` vs. `OLV`/`ODV` `Memphis`. | Epithet / placename |
| `46:20` | `OAV`/`OLV` past `has come` vs. `ODV` present/imminent `is coming—it is already on the way`. | Tense check |
| `46:22` | `OAV`/`OLV` `Her sound/voice ... like the serpent` vs. `ODV` `Egypt slithers away hissing`. | Subject shift |
| `46:23` | `ODV` `impenetrable as it seems` (vs. `cannot be searched-out`); past/present/future verb spread. | Epistemic / tense |
| **`46:28`** | **`ODV` reads `not let you off completely unpunished` — adverb `completely` subtly softens/blurs emphatic `acquitting I will not acquit you`.** | **Negation / emphasis** |
| `47:7` | `OAV` shifts `you` → `it` mid-verse; `OLV`/`ODV` use `it` throughout. | Pronoun shift |
| `48:1` | `OAV` `the high-fortress [Misgab]` vs. `OLV`/`ODV` common noun. | Proper vs. common noun |
| `48:12` | `OAV` shifts `his vessels ... their wine-jars`; `OLV`/`ODV` keep `his` throughout. | Pronoun shift |
| `48:15` | `OAV` supplies `[the invader]` and shifts `her cities ... his young-men`; `ODV` pluralizes `invaders`. | Subject / gender |
| `48:21` vs. `48:34` | `Jahzah` (`48:21`) vs. `Jahaz` (`48:34`) across all three tiers. | Placename spelling |
| `48:29` | `OLV` varies third `pride` to `majesty`. | Lexical range |
| `48:30` | `OAV` `not right have they done` (`they`) vs. `OLV`/`ODV` `his deeds` / `his schemes`. | Subject / number |
| `48:31` | `OAV` `one moans` vs. `OLV` `my heart moans` vs. `ODV` `mourn deeply`. | Person / subject |
| **`48:36`** | **`OAV` renders `therefore` (consequence) while `OLV`/`ODV` switch to `for` (cause), inverting logic relative to line 1.** | **Causal inversion** |
| `48:39` | `OAV`/`OLV` shift `she` → `he` inside verse; `ODV` uses `Moab ... his`. | Gender shift |
| `48:41` | `OAV` `Kerioth [the towns]` vs. `OLV`/`ODV` `The towns` / `The fortified towns`. | Proper vs. common noun |
| `48:44` | `OAV` `upon her, upon Moab ... their reckoning`; `OLV`/`ODV` omit `upon her`. | Gender / number |
| `48:45` | `ODV` `boisterous boasters` slightly alliterative/playful for a battle epitaph. | Tone check |
| `48:47` | Closing colophon is 2 lines across all tiers; verify genre parity. | Format check |

---

## 2. Stage 2 — Source Verification & Verdicts

All flagged verses were cross-checked directly against `data/ot/JER/ch_45..48.json` (WLC consonants, morphology, lemmas, *Ketiv/Qere*), Swete LXX TSV (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`: `Jer.51:31–35`, `Jer.26:1–28` [empty `26:26` confirmed], `Jer.29:1–7`, `Jer.31:1–44` [`31:45` absent]), `OT_JER_45_48_pass2a.md`, and `OT_JER_45_48_pass2b.md`.

### A. Surgical Edits Applied in Pass 3 (`4` Verses / `5` Field Replacements)

| # | Ref | Field | Before | After | Source Rationale |
|---:|---|---|---|---|---|
| 1 | **`46:10`** | `OLV` | `For that day belongs to the Lord Yahweh of hosts—` | `Yet that day belongs to the Lord Yahweh of hosts—` | MT opens with *waw*-adversative `וְהַיּוֹם הַהוּא` contrasting Egypt’s muster (v. 9) with Yahweh’s vengeance; aligns `OLV` with `OAV`/`ODV` and removes `For ... for` echo against line 4 (`כִּי זֶבַח`). |
| 2 | **`46:14`** | `OLV` | `Call out, “Stand firm and brace yourselves,` | `Call out, “Stand firm and brace yourself,` | MT imperatives and suffixes inside the quotation are **singular** (`הִתְיַצֵּב` 2ms, `וְהָכֵן` 2ms, `לָךְ` 2fs, `סְבִיבֶיךָ` 2ms), addressing personified Egypt; restores exact parity with `OAV` and `ODV`. |
| 3 | **`46:28`** | `ODV` | `yet I will not let you off completely unpunished.”` | `yet I will never let you off unpunished.”` | MT uses emphatic infinitive absolute `וְנַקֵּה לֹא אֲנַקֶּךָּ` (“acquitting I will not acquit you”); drops the hedging adverb `completely` while staying clean-room original (no commercial echo). |
| 4 | **`48:36`** | `OLV` | `for all the surplus they gathered has vanished.` | `so all the surplus they gathered has vanished.` | MT repeats `עַל־כֵּן` (“therefore/so”, consequential, not causal `כִּי`); prevents causal inversion against `Therefore` in line 1 while avoiding verbatim repetition. |
| 5 | **`48:36`** | `ODV` | `for all the wealth they managed to gather has vanished!` | `so all the wealth they managed to gather has vanished!` | Same Hebrew `עַל־כֵּן` correction as `OLV`, restoring accurate logical flow matching `OAV` `therefore`. |

### B. Representative Stage 1 Flags Verified Faithful (No Edit Needed)

- **`46:15`:** MT mixes `3ms` verbs (`נִסְחַף`, `עָמַד`, `הֲדָפוֹ`) with plural-form `אַבִּירֶיךָ`. `OAV` preserves literal singular; `OLV`/`ODV` smooth to plural; `exegetical_note` cites Swete `Jer.26:15` (`ὁ Ἆπις`).
- **`47:7`:** MT itself shifts `2fs` (`תִּשְׁקֹטִי`) → `3fs` (`לָהּ`, `יְעָדָהּ`). `OAV` exact; `OLV`/`ODV` smooth to `3fs` (matching Swete `Jer.29:7` `πῶς ἡσυχάσει;`).
- **`48:12`:** MT itself shifts `3ms` (`וְכֵלָיו`) → `3mp` (`וְנִבְלֵיהֶם`). `OAV` exact; `OLV`/`ODV` harmonize.
- **`48:15, 39, 44`:** MT itself shifts gender/number (`וְעָרֶיהָ`/`בַּחוּרָיו`; `חַתָּה`/`סְבִיבָיו`; `אֵלֶיהָ`/`פְּקֻדָּתָם`). `OAV` tracks MT; `OLV`/`ODV` smooth naturally.
- **`48:21` vs. `48:34`:** `יַהְצָה` (`Jahzah`, directional `-āh`) vs. `יַהַץ` (`Jahaz`). Both exact.
- **`48:29`:** `OLV` `majesty` is an exact BDB lexical sense of `וּגְאוֹנוֹ` (`H1347`).
- **`48:30`:** MT reads `3cp` `לֹא־כֵן עָשׂוּ`; `OAV` exact (`they`), `OLV`/`ODV` idiomatic.
- **`48:31`:** `yehgeh` (`3ms` impersonal/heart) well-explained in `exegetical_note` (Pass 2A edit preserved).
- **`48:41`:** Articular `הַקְּרִיּוֹת` (`H7152`) properly documented in `exegetical_note`.
- **`48:45` `ODV`:** `boisterous boasters` (`בְּנֵי שָׁאוֹן`) noted as slightly jaunty dynamic register, **left untouched** to strictly preserve the Pass 2A edit (`from the midst of Sihon!`) verbatim.

---

## 3. Hard-Lock & Preservation Audit

| Check | Requirement | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `87` vv | `5 + 28 + 7 + 47 = 87` | PASS |
| Prose / Poetry Parity | `prose=9`, `poetry=78`, `l_oav == l_olv == l_odv >= 2` | `prose=9`, `poetry=78`, exact line parity on all `87` vv | PASS |
| `H3068` + `H3069` | `35 / 35 / 35` (`YHWH` / `Yahweh` / `Yahweh`) | `35 / 35 / 35` | PASS |
| `46:10` ×2 (`H136+H3069`) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | Exact match ×2 | PASS |
| `LORD` / `Lord GOD` | `0 / 0` | `0 / 0` | PASS |
| `H6635` (`צְבָאוֹת`) | `6 / 6 / 6` (`of hosts` / `of hosts` / `of armies`) | `6 / 6 / 6` | PASS |
| Masoretic *Ketiv/Qere* | `9` vv / `11` pairs | `9` vv / `11` pairs intact | PASS |
| Pass 2A Edits Preserved | `46:4, 48:22, 48:28, 48:31, 48:45 ODV` | `5/5` verified exact | PASS |
| Pass 2B Harmonization | `45:5` `war-booty` / `plunder` / `plunder`; `ch_21.json` untouched | Verified exact | PASS |
| Curly Quotes & ASCII | `0` straight ASCII quotes; `100%` balanced curly quotes | `ch 45`: `“2/2 ‘2/2`; `ch 46`: `“7/7 ‘0/0`; `ch 47`: `“3/3 ‘0/0`; `ch 48`: `“3/3 ‘5/5` (`0` ASCII) | PASS |
| Hygiene Gates | `0` single `[...]` in `OLV`/`ODV`, `0` `ODV` `shall`/contractions, `0` doubled words, `0` double spaces, `0` markdown `*`/`_` in notes, `100%` NFC | `0` violations | PASS |
| Exact `auditor_model` Stamp | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Verified exact on `ch_45.json`–`ch_48.json` | PASS |

---

## 4. Post-Stamp Verifier Output

### `python -X utf8 pipeline\verify_major_prophets.py JER`
```text
=== JER VERIFICATION ===
Chapters: 52 | Verses: 1364 | auditor_model: 48/52
Divine Name tokens: H3068=712, H3069=14, H3050=0 | OAV YHWH=726, OLV Yahweh=726, ODV Yahweh=726
Poetry: 629 | Sheol: 0/0 | K/Q noted: 124/124 (141 pairs)
Errors (4):
  [ERR] JER 49: missing auditor_model
  [ERR] JER 50: missing auditor_model
  [ERR] JER 51: missing auditor_model
  [ERR] JER 52: missing auditor_model
```
**Result:** **`0` errors, `0` warnings for `JER 45–48`**, `auditor_model: 48/52`.

### `export_bible.audit_ot_chapter("JER", ch, src, tr)`
```text
JER 45: stamp=EXACT, errs=[], warns=[]
JER 46: stamp=EXACT, errs=[], warns=[]
JER 47: stamp=EXACT, errs=[], warns=[]
JER 48: stamp=EXACT, errs=[], warns=[]
```
**Certification Status:** **PASS — FINAL CERTIFIED (`JER 45–48`).**
