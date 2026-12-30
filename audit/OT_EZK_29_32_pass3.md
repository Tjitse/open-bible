# Pass 3 Audit Report — Ezekiel (`EZK`) 29–32 (Strict Two-Stage Blind Back-Translation & Final Certification)

- **Scope:** `EZK` chapters 29–32 (`4` chapters, `97` verses, `1,479` WLC/OSHB tokens; `29` poetic [`32:2–15, 18–32`], `68` prose)
- **Files Certified & Stamped:**
  - `translations/ot/EZK/ch_29.json`
  - `translations/ot/EZK/ch_30.json`
  - `translations/ot/EZK/ch_31.json`
  - `translations/ot/EZK/ch_32.json`
- **Status:** **PASS — CERTIFIED & STAMPED (`0` surgical text edits required; all `5` Pass 2A apparatus edits and all `89` Pass 2B tier edits preserved intact)**
- **Exact `auditor_model` Stamp Applied (all `4` files):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 — Strictly Blind English-Only Audit Flags

Prior to opening `data/ot/EZK/`, Swete `Eze` CSV, `exegetical_note` fields, or Pass 2A/2B reports, every verse of `EZK 29–32` (`analytical`, `literary`, `dynamic` strings only) was read and audited blind for negations, subjects/pronouns/possessives, active/passive voice, tense, antecedents, litany refrains, and inter-tier drift. The following flags were logged for Stage 2 source verification:

1. **`29:3` (Reflexive pronoun / ambiguity):** `OAV` retains `“I myself made myself [or: made it for myself]!”` while `OLV`/`ODV` commit to `it for myself` / `made it`.
2. **`29:9` (Definiteness of `Nile`):** `OAV` reads `“A Nile [is] mine”` vs. `OLV`/`ODV` `“The Nile”` / `“This Nile”`.
3. **`29:16` (Speaker explicitness & pronoun):** `ODV` adds `reminds me of their sin` (vs. `OAV` `bringing iniquity to-remembrance when they turn after them`, `OLV` `turn after Egypt`).
4. **`29:20` (Number shift):** `OAV`/`OLV` switch to plural `they` (`worked/labored for me`) after singular `he` (`his recompense`).
5. **`30:5` (Number of `land`/`lands`):** `ODV` pluralizes `Egypt’s allied lands` vs. `OAV` `land of the covenant` / `OLV` `allied land`.
6. **`30:7` (Gender/number shift):** `OAV` reads `they will be-desolated ... and his cities`, while `OLV` reads `They ... her cities` and `ODV` reads `Egypt ... her cities`.
7. **`30:13` (`native` qualifier):** `OLV`/`ODV` render `native prince` vs. `OAV` `a prince from [the] land of Egypt`.
8. **`30:16` (`by-day` idiom):** `ODV` expands `day after day` vs. `OAV` `by-day!` / `OLV` `by day`.
9. **`30:17` (3fp pronoun referent):** `OAV`/`OLV` gloss `they [the cities]` / `the cities themselves`, while `ODV` renders `their inhabitants`.
10. **`31:5` (Object of `sent out`):** `OAV`/`OLV` `when it sent [them] out` / `as it sent them forth` leave `them` unspecified, while `ODV` specifies `feeding its shoots`.
11. **`31:10` (Person shift within clause):** `OAV` shifts `Because you grew-high ... and it set its treetop ... and its heart`, whereas `OLV`/`ODV` harmonize to 3rd person `it`.
12. **`31:11` (Tense shift across tiers):** `OAV` reads future `I will give it ... he will surely deal with it`, whereas `OLV`/`ODV` read past `I handed it over ... to deal with it`.
13. **`32:2` (Voice & pronoun shifts):** `OAV` passive `you were-likened` vs. `OLV`/`ODV` reflexive `You deemed yourself` / `You imagined yourself`; all tiers shift `your rivers` → `their rivers/streams`.
14. **`32:6` (Line 3 referent):** `OAV` `from you` / `OLV` `with you` vs. `ODV` `with your body`.
15. **`32:9` (Active vs. nominalized):** `ODV` `when word of your downfall spreads` vs. `OAV`/`OLV` `when I bring your shattering`.
16. **`32:12` (Verb nuance):** `OLV` `shatter the pride of Egypt` vs. `OAV` `despoil` / `ODV` `strip away`.
17. **`32:16` (3× refrain object):** `OAV` `chant-a-dirge over it` (3×) vs. `OLV` `intone it`.
18. **`32:20` (Number/gender shift & expansion):** All tiers shift `they will fall` → `drag her away`; `ODV` expands `has already been drawn and handed over`.
19. **`32:21` (Modifier attachment):** `OAV` `from [the] midst of Sheol with his helpers:` slightly ambiguous compared to `OLV`/`ODV` (`address him along with his allies` / `call out to Pharaoh and his allies`).
20. **`32:22, 25, 26` (3fs/3ms pronoun shifts in Sheol roll-call):** `OAV` exhibits `her`/`him`/`his` (`32:22`), `her`/`her`/`him`/`her`/`it [he]` (`32:25`), `her`/`him`/`her` (`32:26`), while `OLV`/`ODV` harmonize per nation; `32:25` line 4 passive `was-spread`/`was cast` (`OAV`/`OLV`) vs. active `spread` (`ODV`).
21. **`32:27` (Negation check):** Verify `do not lie` / `Nor do they lie` / `They do not even lie in honor` against MT vs. LXX.
22. **`32:30` (Active vs. passive `terror`):** `OAV` adds `[dread]` beside `in their terror`, while `OLV`/`ODV` render terror *inspired by* their might.
23. **`32:32` (1cs `my terror`):** Verify `my terror` across all 3 tiers.

*(Also confirmed blind: `0` `LORD`/`Lord GOD` occurrences, `7×` sg. `Son of man` / `Mortal`, `5/5` `Sheol` across `31:15, 16, 17; 32:21, 27`, consistent `Nebuchadrezzar` spelling, clean `29:12; 30:23; 30:26` exile refrain, consistent `32:22–30` roll-call refrains.)*

---

## 2. Stage 2 — Source Verification Verdicts (MT WLC, Swete `Eze` CSV, Pass 2A/2B Reports)

Every Stage 1 blind flag was adjudicated against `data/ot/EZK/ch_29..32.json` (WLC/OSHB morphology & K/Q), `sources/LXX-Swete-1930/` (`Eze.30:5`, `32:19`, `32:20`, `32:21`, `32:25`, `32:27`), and `OT_EZK_29_32_pass2a.md` / `OT_EZK_29_32_pass2b.md`:

| Verse(s) | MT / Swete Evidence | Stage 2 Verdict | Edit? |
|---|---|---|---|
| `29:3` | `לִי יְאֹרִי וַאֲנִי עֲשִׂיתִנִי` (1cs suffix, dative-reflexive crux) | `OAV` surfaces crux; `OLV`/`ODV` cleanly render standard sense. | No |
| `29:9` | `יְאֹר לִי וַאֲנִי עָשִׂיתִי` (anarthrous `יְאֹר`) | `OAV` literal `A Nile`; `OLV`/`ODV` idiomatic `The/This Nile`. | No |
| `29:16` | `מַזְכִּיר עָוֺן בִּפְנוֹתָם אַחֲרֵיהֶם` (Yahweh speaking) | All tiers accurate; `ODV` validly clarifies Yahweh as reminder’s subject. | No |
| `29:20` | `אֲשֶׁר עָשׂוּ לִי` (3cp!) | Authentic MT shift (Nebuchadnezzar’s troops); faithful in all tiers. | No |
| `30:5` | `וּבְנֵי אֶרֶץ הַבְּרִית`; Swete `Eze.30:5` `Πέρσαι καὶ Κρῆτες … ἐν αὐτῇ.` | Pass 2A Swete note intact; `ODV` `allied lands` acceptable dynamic generalization. | No |
| `30:7` | `וְנָשַׁמּוּ … וְעָרָיו` (3mp + 3ms!) | Authentic MT suffix shift preserved hyper-literally in `OAV` (`they` / `his cities`); harmonized in `OLV`/`ODV`. | No |
| `30:13` | `וְנָשִׂיא מֵאֶרֶץ־מִצְרַיִם` | `native prince` accurately captures `מִן` + `אֶרֶץ־מִצְרַיִם`. | No |
| `30:16` | `צָרֵי יוֹמָם` (K/Q `תחיל`/`תָּחוּל`) | Faithful across tiers; both K and Q verified in `exegetical_note`. | No |
| `30:17` | `וְהֵנָּה` (3fp; Swete `αἱ γυναῖκες`) | `OAV`/`OLV` mark cities; `ODV` generalizes `their inhabitants`. | No |
| `31:5` | `בְּשַׁלְּחוֹ` (K/Q `פארתו`/`פֹארֹתָיו`) | Ambiguous suffix accurately preserved in `OAV`/`OLV`; clarified in `ODV`; K & Q verified. | No |
| `31:10` | `גָּבַהְתָּ` (2ms!) → `וַיִּתֵּן צַמַּרְתּוֹ` (3ms!) | Authentic MT shift preserved in `OAV`; harmonized in `OLV`/`ODV`. | No |
| `31:11` | `וְאֶתְּנֵהוּ` (`HC/Vqi1cs/Sp3ms`, simple *waw* + yiqtol; Swete `παρέδωκα`) | `OAV` exact to MT pointing (`I will give`); `OLV`/`ODV` align with historical past / Swete. | No |
| `32:2` | `נִדְמֵיתָ` (Niphal) & `נַהֲרוֹתָם` (3mp!) | Passive (`OAV`) vs. estimative/reflexive (`OLV`/`ODV`) both valid; 3mp `their` preserved in all 3 tiers. | No |
| `32:6` | `וַאֲפִקִים יִמָּלְאוּן מִמֶּךָּ` | `OAV`/`OLV` literal `from/with you`; `ODV` vivid `with your body`. | No |
| `32:9, 12, 16, 20, 21` | `שִׁבְרְךָ`, `וְשָׁדְדוּ`, `וְקוֹנְנוּהָ`, `יִפֹּלוּ`/`מָשְׁכוּ אוֹתָהּ`, `יְדַבְּרוּ־לוֹ … אֶת־עֹזְרָיו` | All faithful across register gradient; `OLV`/`ODV` smoothly resolve English word-order ambiguity in `32:21`. | No |
| `32:22, 25, 26` | `קְהָלָהּ/סְבִיבוֹתָיו/קִבְרֹתָיו` (`22`); `לָהּ/הֲמוֹנָהּ/סְבִיבוֹתָיו/קִבְרֹתֶהָ/נִתָּן` (`25`, Swete 3-word minus `ἐν μέσῳ τραυματιῶν.`); `הֲמוֹנָהּ/סְבִיבוֹתָיו/קִבְרוֹתֶיהָ` (`26`) | Authentic MT 3fs/3ms alternation preserved verbatim in `OAV`; smoothly harmonized in `OLV`/`ODV`; `32:25` passive `was cast` kept in `OLV`. | No |
| `32:27` | `וְלֹא יִשְׁכְּבוּ`; Swete `Eze.32:27` omits `לֹא`, reads `ἀπὸ αἰῶνος` & `καὶ ἐγενήθησαν` | Negation accurately preserved in all 3 tiers; Pass 2A `32:27` note intact. | No |
| `32:30` | `בְּחִתִּיתָם מִגְבוּרָתָם בּוֹשִׁים` | Accurate across all 3 tiers. | No |
| `32:32` | K `חתיתו` (`LXX` `τὸν φόβον αὐτοῦ`) / Q `חִתִּיתִי` (1cs) | All 3 tiers follow Qere `my terror`; both K and Q verified in `exegetical_note`. | No |

*(Also independently verified Swete `Eze.32:19` genuine empty slot, content relocated to `Eze.32:21` `τίνος κρείττων εἶ; καὶ κατάβηθι καὶ κοιμήθητι μετὰ ἀπεριτμήτων`.)*

**Total Pass 3 Tier / Note Edits:** `0` — Pass 2A fidelity edits (`5/5` intact verbatim: `30:5`, `31:3`, `31:8`, `32:5`, `32:27`) and Pass 2B literary/clean-room edits (`89/89` preserved cleanly) pass strict blind back-translation with zero fidelity regressions or unverified drifts.

---

## 3. Hard-Lock & Final Hygiene Audit Table

| Hard Lock / Check | Target | Verified | Status |
|---|---|---|---|
| Verses / Prose / Poetry | `97` vv (`68` prose / `29` poetic [`32:2–15, 18–32`]) | `97` vv (`68` prose / `29` poetic) | **PASS** |
| Poetic Line Parity | `l_oav == l_olv == l_odv >= 2`; `0` `\n` in prose | `0` mismatches | **PASS** |
| `H3068` + `H3069` Tetragrammaton | `18` `H3068` (`29`:5, `30`:9, `31`:1, `32`:3) + `21` `H3069` (`29`:6, `30`:5, `31`:3, `32`:7) = `39/39/39` | `18 + 21 = 39/39/39` | **PASS** |
| `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `21/21/21` | `21/21/21` | **PASS** |
| All-caps `LORD` / `Lord GOD` | `0` / `0` | `0` / `0` | **PASS** |
| `Sheol` (`H7585`) | `5/5/5` (`31:15, 16, 17; 32:21, 27`) | `5/5/5` | **PASS** |
| `בֶּן־אָדָם` sg. vs. `בְּנֵי אָדָם` pl. | `7×` sg. (`29:2, 18; 30:2, 21; 31:2; 32:2, 18`) + `1×` pl. (`31:14`) | `7×` sg. + `1×` pl. (`31:14`) | **PASS** |
| Masoretic *Ketiv/Qere* (`6/6`) | `29:4, 7; 30:16; 31:5; 32:31, 32` — both K & Q verbatim in `exegetical_note` | `6/6` (`True, True` on all `6`) | **PASS** |
| Curly Quotes Balanced (chapter/tier) | 100% balanced `“”` & `‘’` | `ch 29`: `4/4, 1/1`; `ch 30`: `3/3, 1/1`; `ch 31`: `1/1, 1/1`; `ch 32`: `2/2, 2/2` (all 3 tiers) | **PASS** |
| ASCII Quotes (`"` / `'`) | `0` | `0` | **PASS** |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | **PASS** |
| `ODV` `shall` / Contractions | `0` / `0` | `0` / `0` | **PASS** |
| Doubled Words / Markdown Italics in Notes | `0` / `0` | `0` / `0` | **PASS** |
| Pass 2A Apparatus Edits Intact | `5/5` (`30:5, 31:3, 31:8, 32:5, 32:27`) | `5/5` (`True` on all `5`) | **PASS** |

---

## 4. Exact Stamp Confirmation & Post-Stamp Verifier Output

- **Stamp applied** (1-line edit per file, preserving exact `indent=2` JSON formatting and no trailing newline):
  - `ch_29.json`: `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
  - `ch_30.json`: `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
  - `ch_31.json`: `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
  - `ch_32.json`: `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

### `export_bible.audit_ot_chapter("EZK", ch, src, tr)`
```text
EZK 29: res=([], []) | stamp_exact=True | stamp='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EZK 30: res=([], []) | stamp_exact=True | stamp='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EZK 31: res=([], []) | stamp_exact=True | stamp='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EZK 32: res=([], []) | stamp_exact=True | stamp='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
```

### `python pipeline\verify_major_prophets.py EZK`
```text
=== EZK VERIFICATION ===
Chapters: 48 | Verses: 1166 | auditor_model: 32/48
Divine Name tokens: H3068=204, H3069=208, H3050=0 | OAV YHWH=412, OLV Yahweh=412, ODV Yahweh=412
Poetry: 110 | Sheol: 5/5 | K/Q noted: 85/85 (120 pairs)
Errors (18):
  [ERR] EZK 33: missing auditor_model
  ...
  [ERR] EZK 44: missing auditor_model
  [ERR] EZK 45: missing ch_45.json
  ...
  [ERR] EZK 48: missing ch_48.json
  [ERR] EZK: total verses 1166 != expected 1273
  [ERR] EZK: token count mismatch H3068=204/217 H3069=208/217 H3050=0/0
```

**`EZK 29–32` Result:** **`0` errors, `0` warnings, exact `auditor_model` stamp verified on all `4` chapters (`auditor_model: 32/48` book-wide).**
