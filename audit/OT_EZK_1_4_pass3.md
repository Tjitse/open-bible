# Pass 3 Audit Report — Ezekiel (`EZK`) Chapters 1–4

> **Scope:** Strict Two-Stage Blind Back-Translation Audit & Final Certification Stamp on `translations/ot/EZK/ch_01.json`–`ch_04.json` (`82` prose verses, `0` poetic, `1,213` WLC tokens).
> **Certification Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` applied to `ch_01.json`–`ch_04.json` **only after** all checks passed.
> **Governance:** Strictly followed Two-Stage order (all `82` verses read in English-only **before** opening any Hebrew/Greek source, XML, Swete CSV, brief, glossary, or Pass 2A/2B report). Zero files modified outside `ch_01.json`–`ch_04.json` and this report.

---

## 1. Quantitative & Charter v2.0 Certification Summary

| Check | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / Verses | `4` ch / `82` vv (`28 + 10 + 27 + 17`) | `4` ch / `82` vv | PASS |
| Poetry / Prose Lock | `0` poetic / `82` prose | `0` poetic / `82` prose (`is_poetry: false`) | PASS |
| Divine Names (`H3068` / `H3069`) | `13/13/13` (`0` `LORD`) | `OAV YHWH=13`, `OLV Yahweh=13`, `ODV Yahweh=13`, `0` `LORD` | PASS |
| Compound `אֲדֹנָי יְהוִה` (`2:4; 3:11, 27; 4:14`) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `4/4` exact across all 3 tiers | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `12/12` `son of man` (lowercase) / `mortal` | `OAV=12`, `OLV=12`, `ODV mortal=12`, `0` `Son of Man` | PASS |
| Masoretic *Ketiv/Qere* (`1:8, 3:15, 4:6, 4:15`) | `4/4` pairs following Qere & noted | `4/4` verified (`1:8, 3:15, 4:6, 4:15`) | PASS |
| Pass 2A Fixes Intact | All `14` itemized edits preserved | `15/15` anchor substrings verified intact | PASS |
| Swete `Eze` CSV Spot Check | `1:14` blank; `1:28` boundary match | Confirmed (`496999 Eze.1:14`, `497261 Eze.1:28`) | PASS |
| Word Ratios (`0.85–4.20`) & `\n` Parity | All `246` tier strings in range; `0` parity errors | `0` out-of-range; `0` parity errors | PASS |
| Typography & Hygiene | `0` ASCII quotes, balanced curly quotes, `0` `[...]`/contractions/archaicisms in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, NFC Greek | `0` errors *(note: `ch 3 OLV` single-quote regex hit `creatures’` plural possessive at `3:13`; actual quote pairs `3:11, 18, 27` are `3/3` balanced)* | PASS |
| `auditor_model` Stamp | Exact required string on `ch_01`–`ch_04` | Verified exact on `4/4` chapters (`4/48` book-wide) | PASS |

---

## 2. Stage 1 — Strict Blind English-Only Read Summary

All `82` verses (`analytical`, `literary`, `dynamic` ONLY; zero Hebrew, zero Greek, zero `exegetical_note`) were printed and read end-to-end before touching any source document. Key blind-read flags raised for Stage 2 source verification fell into three buckets:

- **Genuine defects resolved surgically (`12` edits across `4` chapters — see §3):**
  - `1:13` (`OLV`): `"the fire"` appeared abruptly after `"like torches darting..."`, and `"brilliance ringed the fire"` imported `"ringed"` without `סָבִיב`.
  - `1:15` (`OLV`): `"a single wheel ... one for each of their four faces"` read self-contradictorily.
  - `1:21` (`OLV`): `"the one ... the other ... they ... the wheels"` caused unnamed antecedent whiplash.
  - `1:23` (`OLV`): `"two wings to veil one side ... and two to veil the other"` implied **four** covering wings (contradicting `1:6, 11`).
  - `2:9` (`OLV`): `"a hand stood extended"` used an awkward mixed posture verb for a hand.
  - `3:4` (`OLV`): `"go right into the house of Israel"` made `"house"` sound like a physical building rather than a nation.
  - `3:7` (`OLV`): `"hard brow"` broke the `מֵצַח` (`forehead`) echo running directly into `3:8–9`.
  - `3:13` (`OLV`): `"That sound was the wings..."` dropped `"the sound of"` before the first of the three items.
  - `3:15` (`OLV`): `"took my seat ... remained seated seven days"` sounded stiffly modern rather than prophetic grief posture.
  - `3:20` (`OLV`): `"turns back from righteousness"` dropped the possessive `"his"`.
  - `3:25` (`ODV`): `"ropes will be put on you, and they will tie you up"` shifted abruptly from passive to unexplained active `"they"`.
  - `4:17` (`OLV`): `"each and his brother"` clipped the noun after `"each"`.
- **Verified faithful / intentional / note-supported (retained without edit):**
  - `1:4` (`OLV` repeated `heart` = MT `מִתּוֹכָהּ ... מִתּוֹךְ הָאֵשׁ`); `1:7` (`OLV` `they sparkled` = MT masc. pl. `וְנֹצְצִים`); `1:10` (`ODV` `in front` / `at the back` dynamic spatial clarification); `1:11` (`OLV` `met the adjacent wing`); `1:20` (`OLV` clean smoothing of MT repetition); `1:24–25` (MT doublet retained faithfully); `2:3` (`גּוֹיִם` plural nations; `selfsame day` literary register); `2:8` (`OLV` `turn to rebellion` valid for `תְּהִי`); `3:12` (`ODV` `in his dwelling place` idiomatic while `OAV`/`OLV` keep `from his place!`); `3:26` (`ODV` `mediator who rebukes them` supported by BDB `H3198` & `exegetical_note`); `4:2` (`ODV` `siege walls` collective); `4:4` (`OAV`/`OLV` `upon it` = masc. sg. `עָלָיו`, `ODV` `upon yourself`); `4:10–11` (`OLV` Pass 2B choice `at set intervals from one day to the next`); `4:15` (`OAV` plural `upon them` = `עֲלֵיהֶם`).

---

## 3. Stage 2 — Itemized Surgical Edits Applied (`12` edits, zero commercial echoes)

### `ch_01.json` (`4` edits)
1. **`EZK 1:13` (`OLV`) — Referent of `הִיא` & unattested `ringed`:**
   - Before: `And the likeness of the living creatures—their appearance looked like burning coals of fire, like torches darting back and forth between the living creatures; brilliance ringed the fire, and from the fire lightning struck outward.`
   - After: `And the likeness of the living creatures—their appearance looked like burning coals of fire, like torches; the fire darted back and forth between the living creatures. Brilliance radiated from the fire, and from the fire lightning struck outward.`
   - Basis: MT `הִיא מִתְהַלֶּכֶת` refers to fem. `אֵשׁ` (*fire*), and `וְנֹגַהּ לָאֵשׁ` has **no** `סָבִיב` (unlike `1:4, 27, 28`).
2. **`EZK 1:15` (`OLV`) — Self-contradictory wheel count:**
   - Before: `As I watched the living creatures, there stood a single wheel upon the earth beside them, one for each of their four faces.`
   - After: `As I watched the living creatures, there stood one wheel upon the earth beside them—for each of their four faces.`
   - Basis: Removes clash between `"a single wheel"` and `"one for each"` while preserving MT `אוֹפַן אֶחָד ... לְאַרְבַּעַת פָּנָיו` (*faces*).
3. **`EZK 1:21` (`OLV`) — Ambiguous unnamed pronouns:**
   - Before: `When the one moved, the other moved; when the one halted, the other halted; and when they lifted off the earth, the wheels lifted beside them—for the spirit of the living creatures was inside the wheels.`
   - After: `When the creatures advanced, the wheels advanced; when the creatures halted, the wheels halted; and when they lifted off the earth, the wheels lifted beside them—for the spirit of the living creatures was inside the wheels.`
   - Basis: Eliminates abrupt `"the one / the other → they / the wheels"` shift and harmonizes with `1:19` `OLV` (`advanced`).
4. **`EZK 1:23` (`OLV`) — False 6-wing implication & MT doublet fidelity:**
   - Before: `Beneath that expanse their wings reached straight out, each meeting its neighbor; every creature used two wings to veil one side of its body and two to veil the other.`
   - After: `Beneath that expanse their wings reached straight out, each meeting its neighbor; each had two wings veiling them—two wings veiling their bodies.`
   - Basis: Preserves the MT doubled clause (`לְאִישׁ שְׁתַּיִם מְכַסּוֹת לָהֵנָּה וּלְאִישׁ שְׁתַּיִם מְכַסּוֹת לָהֵנָּה אֵת גְּוִיֹּתֵיהֶם`) without inventing `"one side ... the other"` (= 4 covering wings contradicting `1:6, 11`), keeping `OLV` leitmotif `veil`.

### `ch_02.json` (`1` edit)
5. **`EZK 2:9` (`OLV`) — Unidiomatic posture verb for a hand:**
   - Before: `Then I looked, and a hand stood extended toward me—and inside it lay a written scroll.`
   - After: `Then I looked, and a hand extended toward me—and inside it lay a written scroll.`
   - Basis: Natural, crisp English matching MT `וְהִנֵּה־יָד שְׁלוּחָה אֵלָי` without KJV/ESV/NIV/NASB echo.

### `ch_03.json` (`6` edits)
6. **`EZK 3:4` (`OLV`) — Building-like phrasing for `בֵּית יִשְׂרָאֵל`:**
   - Before: `He told me, “Son of man, go right into the house of Israel and speak my words to them.`
   - After: `He told me, “Son of man, go straight to the house of Israel and speak my words to them.`
   - Basis: Harmonizes `לֶךְ־בֹּא אֶל` directly with `3:11` `OLV` (`go straight to`).
7. **`EZK 3:7` (`OLV`) — Broken `מֵצַח` leitmotif (`brow` vs `forehead`):**
   - Before: `every member of the house of Israel has a hard brow and a stubborn heart.`
   - After: `every member of the house of Israel has a hard forehead and a stubborn heart.`
   - Basis: Restores 4× `מֵצַח` (`H4696`) continuity across `3:7–9` (`forehead` in `3:8, 9`).
8. **`EZK 3:13` (`OLV`) — Missing `"the sound of"` & threefold `וְקוֹל` anaphora:**
   - Before: `That sound was the wings of the living creatures grazing one another, the sound of the wheels alongside them, and the sound of a mighty rumbling.`
   - After: `It was the sound of the living creatures’ wings grazing one another, the sound of the wheels alongside them, and the sound of a mighty rumbling.`
   - Basis: Fixes grammar (`"sound was the wings"`) and restores MT threefold `וְקוֹל` anaphora.
9. **`EZK 3:15` (`OLV`) — Stiff `"took my seat / remained seated"` idiom:**
   - Before: `So I came to the exiles at Tel-abib, who lived beside the Chebar River, and I took my seat where they dwelt; there I remained seated seven days, stunned among them.`
   - After: `So I came to the exiles at Tel-abib, who lived beside the Chebar River, and I settled where they dwelt; there I sat for seven days, stunned among them.`
   - Basis: Natural English preserving Masoretic Qere doublet `וָאֵשֵׁב ... וָאֵשֵׁב` without modern seating-chart awkwardness.
10. **`EZK 3:20` (`OLV`) — Restored possessive `his`:**
    - Before: `Again, when a righteous person turns back from righteousness and commits injustice,`
    - After: `Again, when a righteous person turns back from his righteousness and commits injustice,`
    - Basis: Exact fidelity to MT `מִצִּדְקוֹ` (`his righteousness`).
11. **`EZK 3:25` (`ODV`) — Passive-to-active voice mismatch:**
    - Before: `And as for you, mortal, ropes will be put on you, and they will tie you up so that you cannot go out among the people.`
    - After: `And as for you, mortal, ropes will be put on you and you will be tied up so that you cannot go out among the people.`
    - Basis: Eliminates unexplained active `"they"` matching impersonal/passive reading (`OLV` & Swete LXX `δέδονται`).

### `ch_04.json` (`1` edit)
12. **`EZK 4:17` (`OLV`) — Clipped idiom (`each and his brother`):**
    - Before: `so that they run short of bread and water; each and his brother will stand appalled, rotting away in their iniquity.”`
    - After: `so that they run short of bread and water; each man and his brother will stand appalled, rotting away in their iniquity.”`
    - Basis: Fixes missing noun after `"each"` while preserving exact MT `אִישׁ וְאָחִיו` without commercial echoes.

---

## 4. Final Post-Stamp Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch 1..4`):**
  - `EZK ch 01 | stamp_ok=True | result=([], [])`
  - `EZK ch 02 | stamp_ok=True | result=([], [])`
  - `EZK ch 03 | stamp_ok=True | result=([], [])`
  - `EZK ch 04 | stamp_ok=True | result=([], [])`
- **`pipeline/verify_major_prophets.py EZK` (filtered strictly to `ch 1..4`):**
  - `EZK ch 1..4 -> errors: 0, warnings: 0, info: 0`
  - Book-wide header updated: `auditor_model: 4/48` (`46` remaining book-level errors are all outside `ch 1–4`: missing `auditor_model` on `ch 5–15` and unbuilt `ch 16–48`).
- **Pass 2A Locks & Hygiene Suite:**
  - `Verses: 82 (prose=82, poetic=0)`
  - `YHWH/Yahweh: OAV=13, OLV=13, ODV=13, LORD=0`
  - `Compounds H136+H3069: OAV=4, OLV=4, ODV=4`
  - `son of man / mortal: OAV=12, OLV=12, ODV=12, cap_SoM=0`
  - `K/Q verses: 4 -> ['1:8', '3:15', '4:6', '4:15']`
  - `Pass 2A anchors: 15/15`
  - `Hygiene errors: 0` (`ch 3 OLV` single quotes verified balanced: `3` quote pairs + plural possessive `creatures’` in `3:13`).
