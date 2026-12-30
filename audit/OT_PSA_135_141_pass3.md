# Pass 3 Two-Stage Blind Back-Translation & Final Certification — Psalms (`PSA`) Batch B24: Chapters 135–141

- **Scope:** `json/ot/PSA/ch_135.json` through `ch_141.json` (`7` chapters, `112` verses: `1` prose [`140:1`] / `111` poetry)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`
- **Prior Passes:**
  - Pass 2A: `audit/OT_PSA_135_141_pass2a.md` (`7` edits — **all `7/7` preserved verbatim**)
  - Pass 2B: `audit/OT_PSA_135_141_pass2b.md` (`97` tier-field edits across `66` vv; `0` note edits)
- **Final Certification Stamp (Applied on all `7/7` chapters):**
  `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Total Pass 3 Surgical Edits Applied:** **`6` tier-field edits across `5` files** (`OAV`: `0`, `OLV`: `1`, `ODV`: `5`, `exegetical_note`: `0`)

---

## 1. Stage 1 — Blind English-Only Read (Zero Hebrew / LXX / Notes)

All `112` verses (`OAV`, `OLV`, `ODV` only, `878` extracted lines) were written to scratch (`blind_psa_135_141.txt`) and read in full **before** opening any Hebrew JSON, `strongs`, `lxx_text`, Swete CSV, `exegetical_note`, brief, or prior report. Stage 1 blind flags:

1. **`135:15` `OLV`:** `the craft of mortal hands.` — crisp; flagged to confirm doublet match against `115:4`.
2. **`135:18` `OLV`:** present tense `become` vs `OAV`/`ODV` `will become` — flagged to confirm `115:8` parity.
3. **`136:6` `OLV`:** `pressed the earth firm` vs `OAV`/`ODV` `spread out` — flagged to check Hebrew verb semantics.
4. **`136:21` `ODV`:** **`and he gave their territory as an inheritance,`** — ONLY one of six `and [verb]` continuation verses (`136:11, 14, 15, 18, 21, 24`) that inserts `"he"`! Flagged for parallel-syntax fix.
5. **`136:25` `OLV`:** `he who gives food to all flesh,` shifting back to relative clause after `136:23–24` — flagged to check Hebrew participle syntax.
6. **`137:3` `OLV`:** `“Sing us a song from Zion!”` — flagged to check partitive `מִן` + genitive nuance.
7. **`137:7` `OLV`:** plural `foundations` vs `OAV`/`ODV` singular `foundation` — flagged to check MT number.
8. **`138:1` `ODV`:** **`before all the gods`** — flagged possible ungrounded `"all"`.
9. **`138:2` `OAV`/`OLV`/`ODV`:** check difficult clause `your name [and] your word` / `promise`.
10. **`138:6` `ODV`:** `keeps the proud at a distance yet sees right through them` — flagged to verify against Hebrew verb.
11. **`138:8` `ODV`:** `the work your own hands have begun` — flagged singular `work` + `begun` vs `OAV`/`OLV` plural `works`.
12. **`139:4` `OLV`/`ODV`:** `Before` / `Even before` (causal `For` omitted vs `OAV`) — flagged to check `כִּי` nuance.
13. **`139:11` `OLV` & `ODV`:** **OPPOSITE metaphor direction vs `OAV`!** `OAV` has `night [become] the light around me`, whereas `OLV`/`ODV` invert to `light around me turn(s) to night`. Flagged for Stage 2 Hebrew check and clean-room echo check.
14. **`139:16` `OAV`/`OLV`/`ODV`:** jarring antecedentless `"him"` (`for him` / `belonging to him` / `belonged to him`) inside 1st/2nd-person prayer! Flagged for Stage 2 K/Q check.
15. **`139:20` `OLV`:** `take your name in vain` — familiar idiom check.
16. **`139:22` `ODV`:** **`I count your enemies as my own.`** — subject/agency shift and pronoun replacement vs `OAV`/`OLV` `they have become ... enemies`. Flagged for Stage 2 check.
17. **`140:2, 5, 9, 11`:** collective sg→pl shifts (`evil man / people`, `his / they`) and `OAV` `let him cast them` — flagged to verify MT number/person.
18. **`140:12` `ODV`:** **`hunt down ... brings him crashing down`** — awkward `"down ... down"` repetition within 6 words; also `Do not let` imperative vs jussive. Flagged for Stage 2 polish.
19. **`141:5` `ODV`:** `of the wicked` supplied for `their evil deeds` — flagged to confirm antecedent.
20. **`141:6` `ODV`:** **`how true and pleasant they are`** — flagged possible ungrounded `"true and"` addition.
21. **`141:8` `OLV`/`ODV`:** `expose my soul` / `leave my life exposed to ruin` — flagged to verify BDB semantic range.
22. **`141:10` `OAV`:** elliptical `while I—until I pass-over [safely]` — flagged to verify MT aposiopesis.

---

## 2. Stage 2 — Source Check Verdicts & Itemized Surgical Edits (`6` Edits)

Verified against WLC/OSHB (`data/ot/PSA/ch_135..141.json`), `ch_115.json` (read-only), and **direct Swete LXX CSV** (`sources/LXX-Swete-1930/{00-Swete_versification,01-Swete_word_with_punctuations}.csv`, map **`PSA 135–141 → Swete 134–140`**).

### 2.1 Applied Surgical Edits (`6` Tier-Field Edits across `5` Chapters)

| # | Chapter / Ref | Tier | Before | After | Stage 2 Source Verification |
|---:|---|---|---|---|---|
| 1 | `ch_136.json` **`136:21`** | `ODV` | `and he gave their territory as an inheritance,` | `and gave their territory as an inheritance,` | Restores parallel-syntax consistency across all six `and [verb]` continuation verses in `PSA 136` `ODV` (`136:11, 14, 15, 18, 21, 24`; `OLV` omits `he` on all 6). |
| 2 | `ch_138.json` **`138:1`** | `ODV` | `before all the gods I will sing your praises.` | `before the gods I will sing your praises.` | MT `נֶגֶד אֱלֹהִים אֲזַמְּרֶךָּ` (Swete `137:1` `καὶ ἐναντίον ἀγγέλων`) contains **no** `כֹּל` (`all`). Removes ungrounded universalizer while preserving full tier separation vs `OAV`/`OLV`. |
| 3 | `ch_139.json` **`139:11`** | `OLV` | `and the light around me turn to night,”` | `and night will be light around me,”` | Restores MT’s bold paradoxical subject/predicate (`וְלַיְלָה אוֹר בַּעֲדֵנִי`; Swete `138:11` `καὶ νὺξ φωτισμὸς`) instead of inverting `light → night` (and removes subtle commercial echo), while keeping `ODV` idiomatic unpacking (`will turn into night`) intact and zero collision with `OAV` (`and night [become] the light around me,”`). |
| 4 | `ch_139.json` **`139:22`** | `ODV` | `I count your enemies as my own.` | `they have become my enemies too.` | Restores exact MT subject/stative verb (`לְאוֹיְבִים הָיוּ לִי`, Swete `138:22` `εἰς ἐχθροὺς ἐγένοντό μοι`) without reversing agency to `"I count"` or repeating `"enemies"` in place of pronoun `"they"`. |
| 5 | `ch_140.json` **`140:12`** | `ODV` | `let disaster hunt down the violent person until it brings him crashing down!` | `let disaster hunt the violent person relentlessly until he collapses!` | Eliminates awkward `"hunt down ... crashing down"` repetition and renders hapax `לְמַדְחֵפֹת` (*blow upon blow / relentless thrusts*, `H4073`) crisply in contemporary diction with zero overlap vs `OLV` (`hunt down the violent man to sudden ruin!`). |
| 6 | `ch_141.json` **`141:6`** | `ODV` | `the people will listen to my words and recognize how true and pleasant they are.` | `the people will listen to my words and discover how pleasant they are.` | MT `כִּי נָעֵמוּ` (`H5276` *be pleasant/sweet*) contains **no** `אֱמֶת` (`true`). Removes ungrounded `"true and"` addition while preserving crisp dynamic readability distinct from `OLV` (`sweet`) and `OAV` (`for they are pleasant`). |

### 2.2 Per-Chapter Edit & Stamp Summary

| Chapter | Swete | Verses | `OAV` Edits | `OLV` Edits | `ODV` Edits | Note Edits | Total | `auditor_model` |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **`PSA 135`** | `134` | 21 | 0 | 0 | 0 | 0 | **0** | Certified |
| **`PSA 136`** | `135` | 26 | 0 | 0 | 1 | 0 | **1** | Certified |
| **`PSA 137`** | `136` | 9 | 0 | 0 | 0 | 0 | **0** | Certified |
| **`PSA 138`** | `137` | 8 | 0 | 0 | 1 | 0 | **1** | Certified |
| **`PSA 139`** | `138` | 24 | 0 | 1 | 1 | 0 | **2** | Certified |
| **`PSA 140`** | `139` | 14 | 0 | 0 | 1 | 0 | **1** | Certified |
| **`PSA 141`** | `140` | 10 | 0 | 0 | 1 | 0 | **1** | Certified |
| **Total** | **`134–140`** | **`112`** | **`0`** | **`1`** | **`5`** | **`0`** | **`6`** | **`7 / 7` stamped** |

### 2.3 Cleared Stage 1 Blind Flags (Verified Faithful / Intentional — No Edit Needed)

- **`135:15` & `135:18` `OLV`:** Verified **exact** parity with certified `ch_115.json` (`115:4` `the craft of mortal hands.`; `115:8` `become`).
- **`136:6` `OLV`:** `pressed the earth firm` faithfully reflects `לְרֹקַע` (`רָקַע`, *beat/hammer out firmly*, Swete `στερεώσαντι`).
- **`136:25` `OLV`:** Bare Hebrew participle `נֹתֵן` (Swete `ὁ διδοὺς`) — dignified liturgical recap before `v.26`.
- **`137:3` `OLV`:** `“Sing us a song from Zion!”` — intentional Pass 2B rendering preserving `מִן`.
- **`137:7` `OLV`:** Plural `foundations` is natural English city idiom (`OAV`/`ODV` retain singular `foundation`).
- **`138:2`:** Difficult Hebrew `עַל־כָּל־שִׁמְךָ אִמְרָתֶךָ` transparently documented in `exegetical_note`.
- **`138:6` `ODV`:** `keeps the proud at a distance yet sees right through them` faithfully unpacks `מִמֶּרְחָק יְיֵדָע`.
- **`138:8` `ODV`:** `the work your own hands have begun` — smooth collective dynamic rendering echoing Phil 1:6 cited in note.
- **`139:4` `OLV`/`ODV`:** `Before` / `Even before` faithfully captures pre-verbal force of `כִּי אֵין מִלָּה בִּלְשׁוֹנִי`.
- **`139:16` (`him`):** Intentional **Charter §5.2** requirement — primary tiers follow Masoretic **Qere `וְלוֹ`** (`for him` / `to him`), with Ketiv `ולא` (*not one*) + Swete `138:16` `καὶ οὐδεὶς ἐν αὐτοῖς` documented verbatim in `exegetical_note`.
- **`139:20` `OLV`:** `take your name in vain` matches Exod 20:7 idiom; `עָרֶיךָ` (*adversaries*, BDB `עָר II`) accurate.
- **`140:2, 5, 9, 11`:** Collective singular/plural shifts (`אָדָם`/`אִישׁ חֲמָסִים`, `זְמָמוֹ`/`יָרוּמוּ`) and `140:11` Qere `יִמּוֹטוּ` faithfully reflected.
- **`141:5, 8, 10`:** `141:5` `ODV` `of the wicked` clarifies plural suffix antecedent from `v.4`; `141:8` `expose` matches `אַל־תְּעַר` (`עָרָה`, *lay bare/pour out*); `141:10` `OAV` faithfully exposes Hebrew ellipsis (`עַד־אֶעֱבוֹר`).

---

## 3. Hard Locks, Swete Direct CSV & Hygiene Matrix

| Gate / Lock | Verified Result |
|---|---|
| Prose / Poetry split | **`1` prose (`140:1`, `0` `\n`) / `111` poetry** (exact `OAV`/`OLV`/`ODV` line parity) |
| `H3068` (`יְהֹוָה`) | **`35`** (`YHWH` / `Yahweh` / `Yahweh`; `0` all-caps `LORD`) |
| `H3069` (`יְהוִה`, inverted `140:8, 141:8`) | **`2`** — `OAV: YHWH my Lord` (**`0` brackets!**), `OLV: Yahweh my Lord`, `ODV: Yahweh my Sovereign` (`oav_yhwh=37`, `olv_yahweh=37`, `odv_yahweh=37`) |
| `H3050` (`יָהּ`) | **`4`** (`135:1, 3, 21` `Praise Yah!` / `Hallelujah!` + `135:4` standalone `Yah`) |
| `H7585` (*Sheol*) | **`2`** (`139:8, 141:7` — `Sheol` across all 3 tiers; `0` `hell`/`grave`) |
| `H5542` (*Selah*) | **`3`** (`140:4, 6, 9` — dedicated final line across all 3 tiers) |
| Masoretic *Ketiv / Qere* | **`5 / 5`** (`139:6, 16; 140:10 [n="k"], 11, 13`) |
| Swete `136:23` (`Swete 135:23`) | Confirmed **genuine `LXX-B` blank (`''`)**; `0` other blanks in Swete `134–140` |
| Swete `135:21 → 136:1` | Confirmed `Ἁλληλουιά.` moves from `134:21` to opening of `135:1` |
| `PSA 136` `26×` refrain | **100% verbatim** per tier: `OAV` `for to everlasting [is] his steadfast-love` · `OLV` `for his steadfast love abides forever` · `ODV` `for his unfailing love lasts forever` |
| `135:15–18 ↔ 115:4–8` | `135:15` `OLV` L2 = `'the craft of mortal hands.'` (exact match to `115:4`); `135:16 == 115:5` & `135:18 == 115:8` exact across all 3 tiers |
| Key philological locks | `135:7` `rising clouds` (`נָשִׂיא II`); `138:7` `wrath`/`fury` (false `HTa`); `140:14` `ODV` NO `"forever"`; genuine `2fs` (`135:9; 137:5–6, 8–9`); false `Sp2fs` (`139:18; 141:1`) `2ms` |
| Hygiene scan (all `112` vv) | **`0`** vocative `O`, **`0`** `shall`, **`0`** `unto`, **`0`** `lest`, **`0`** archaisms, **`0`** `ODV` contractions, **`0`** unintended tier collisions *(only locked `Selah`, `Praise Yah!`, `138:1 L1 Of David.`, `141:1 L1 A psalm of David.`)*, **`0`** ASCII quotes, **`100%`** balanced curly quotes, **`0`** `[...]` in `OLV`/`ODV`, **`0`** markdown `*`/`_` (tiers & notes), **`0`** doubled words, **`100%`** NFC |

### Pass 2A Preservation Proof (`7 / 7` Verbatim)
1. `ch_135.json` `135:17` `exegetical_note` (`unique to Ps 135:17 in WLC; cf. ... וְאִין יֶשׁ [H371 + H3426] in 1 Sam 21:9 [EV 21:8]`): **OK**
2. `ch_136.json` `136:16` `exegetical_note` (`BDB מִדְבָּר II, H4057`): **OK**
3. `ch_139.json` `139:11` `exegetical_note` (`occurring only 4× across 3 OT verses: Gen 3:15 [2×], Job 9:17, and here`): **OK**
4. `ch_139.json` `139:19` `exegetical_note` (`WLC marks a paseq divider after אֱלוֹהַּ.`): **OK**
5. `ch_139.json` `139:21` `exegetical_note` (`WLC marks a paseq divider after יְהוָה.`): **OK**
6. `ch_140.json` `140:14` `dynamic` (`and the upright will live in your presence.` — NO `"forever"`): **OK**
7. `ch_141.json` `141:4` `exegetical_note` (`WLC marks two paseq dividers (after לְדָבָר and עֲלִלוֹת).`): **OK**

---

## 4. Final Verifier Outputs (Certified)

```text
verify_wisdom.verify_range("PSA", range(135, 142)):
  {'book': 'PSA', 'chapters': 7, 'verses': 112,
   'issues': [], 'warnings': [], 'info': [],
   'h3068': 35, 'h3069': 2, 'h3050': 4,
   'oav_yhwh': 37, 'olv_yahweh': 37, 'odv_yahweh': 37,
   'poetry': 111, 'sheol_ok': 2, 'kq_ok': 5, 'kq_total': 5, 'kq_pairs': 5,
   'auditor_ok': 7}

export_bible.audit_ot_chapter('PSA', ch, src, tr) — all 7 chapters:
  ch_135: ([], [])
  ch_136: ([], [])
  ch_137: ([], [])
  ch_138: ([], [])
  ch_139: ([], [])
  ch_140: ([], [])
  ch_141: ([], [])

Custom hygiene & doublet check:
  stamp_ok: 7 / 7
  hygiene_err: []
  PSA 136 refrains: {
    'OAV': {'for to everlasting [is] his steadfast-love'},
    'OLV': {'for his steadfast love abides forever'},
    'ODV': {'for his unfailing love lasts forever'}
  }
  135:15 OLV L2 == 115:4 OLV L2: True 'the craft of mortal hands.'
  135:16 == 115:5 (all 3): True
  135:18 == 115:8 (all 3): True
  135:7 rising clouds: True True True
  138:7 wrath/fury: True True True
  140:14 ODV no forever: True
```

**Certification Status:** **PASS — `PSA 135–141` (`7` chapters, `112` verses) CERTIFIED (`0` errors, `0` warnings, `auditor_ok: 7`).**
