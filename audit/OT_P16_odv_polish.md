# OT Batch P16 ODV Polish Audit — Numbers 28–36

- **Scope:** `json/ot/NUM/ch_28.json` through `ch_36.json` (`315` verses; `122` verses polished in `dynamic` only)
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Source Hebrew:** `data\ot\NUM\ch_28.json`–`ch_36.json`
- **Verifier:** `export_bible.audit_ot_chapter("NUM", ch, src, tr)` (`pipeline`)

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over all top-level chapter metadata and all verse fields **excluding** `dynamic` (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, etc.), serialized with `json.dumps(..., ensure_ascii=False, sort_keys=True).encode('utf-8')`:

- **BEFORE:** `3970000abd2b54e4ba922b7513ac985ffd5a5577b401191b02c70fbd8a6905de`
- **AFTER:**  `3970000abd2b54e4ba922b7513ac985ffd5a5577b401191b02c70fbd8a6905de`
- **Status:** **100% IDENTICAL** (`MATCH = True`)

---

## 2. Per-Chapter Quantitative Metrics Table

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` (Before → After) | `—` (Before → After) | `>=32w` Sent. (Before → After) | Ratio Band (After) | `audit_ot_chapter` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| NUM 28 | 31 | 742 | 723 | 695 | -28 | 6 → 0 | 1 → 0 | 2 → 0 | 1.00–3.20 | `errs=[], warns=[]` |
| NUM 29 | 39 | 872 | 881 | 803 | -78 | 2 → 0 | 4 → 0 | 3 → 0 | 1.31–2.69 | `errs=[], warns=[]` |
| NUM 30 | 17 | 469 | 462 | 399 | -63 | 4 → 0 | 0 → 0 | 6 → 0 | 1.09–2.40 | `errs=[], warns=[]` |
| NUM 31 | 54 | 1,092 | 1,044 | 1,003 | -41 | 3 → 0 | 18 → 0 | 4 → 0 | 1.00–2.86 | `errs=[], warns=[]` |
| NUM 32 | 42 | 954 | 928 | 880 | -48 | 1 → 0 | 9 → 0 | 5 → 0 | 0.89–2.89 | `errs=[], warns=[]` |
| NUM 33 | 56 | 899 | 857 | 842 | -15 | 0 → 0 | 0 → 0 | 2 → 0 | 1.07–2.50 | `errs=[], warns=[]` |
| NUM 34 | 29 | 564 | 514 | 484 | -30 | 12 → 0 | 0 → 0 | 2 → 0 | 1.00–2.12 | `errs=[], warns=[]` |
| NUM 35 | 34 | 923 | 899 | 848 | -51 | 9 → 0 | 2 → 0 | 6 → 0 | 1.00–2.60 | `errs=[], warns=[]` |
| NUM 36 | 13 | 405 | 359 | 324 | -35 | 1 → 0 | 4 → 0 | 4 → 0 | 1.11–1.85 | `errs=[], warns=[]` |
| **TOTAL** | **315** | **6,920** | **6,667** | **6,278** | **-389 (-5.8%)** | **38 → 0** | **38 → 0** | **34 → 0** | **0.89–3.20** | **0 errs, 0 warns** |

- Final `ODV` is **642 words (-9.3%) crisper than `OLV`** overall, and every individual chapter is strictly tighter than its `OLV` counterpart (including **NUM 29**, trimmed from `881` to `803` vs. `OLV 872`).
- The short-verse floor (`0.85`) is honored on every verse, including the tightest verse `NUM 32:34` (`r = 0.89`, `8` words / `9` Hebrew tokens) and all short itinerary verses in `NUM 33` (`min r = 1.07` at `33:7`).
- During verification, `NUM 31:22` briefly dipped to `0.77` after trimming repeated articles (`the`); restoring Hebrew's six articles (`As for the gold, the silver, the bronze, the iron, the tin, and the lead,`) raised it back to `1.15` and cleared the sole warning.

---

## 3. Notable Before / After Samples

1. **NUM 28:12** (removed 2 semicolons, split 38w sentence)
   - *Before:* `With each bull present a grain offering of three-tenths of an ephah of fine flour mixed with olive oil; with the ram present a grain offering of two-tenths of an ephah of fine flour mixed with olive oil;`
   - *After:* `With each bull, offer a grain offering of three-tenths of an ephah of fine flour mixed with olive oil. With the ram, offer two-tenths of an ephah of fine flour mixed with olive oil.`

2. **NUM 29:6** (split 44w sentence, trimmed padding)
   - *Before:* `These are in addition to the monthly new-moon burnt offering and its grain offering, as well as the regular daily burnt offering with its grain offering and their drink offerings according to the prescribed regulation, as a pleasing aroma, a food offering to Yahweh.`
   - *After:* `Offer these besides the new-moon burnt offering and its grain offering, and the regular burnt offering with its grain offering and drink offerings. Follow the prescribed regulation: a pleasing aroma, a food offering to Yahweh.`

3. **NUM 30:10** (glossary/note harmonization: `אֱסָר` → `binding pledge`)
   - *Before:* `However, any vow or obligation taken by a widow or a divorced woman will remain fully binding on her.`
   - *After:* `However, any vow or binding pledge taken by a widow or a divorced woman remains binding on her.`

4. **NUM 30:15** (removed semicolon, split 42w sentence)
   - *Before:* `If her husband says nothing at all to her from one day to the next, he confirms all the vows or binding pledges she has placed on herself; he has confirmed them by remaining silent on the day he heard about them.`
   - *After:* `If her husband says nothing to her from one day to the next, he confirms all her vows and binding pledges. He confirms them by staying silent on the day he hears them.`

5. **NUM 31:50** (removed 2 em-dashes, replaced stiff `Therefore`, split cleanly)
   - *Before:* `Therefore we have brought an offering to Yahweh—the gold articles each of us found, including armlets, bracelets, signet rings, earrings, and necklaces—to make atonement for our lives before Yahweh.”`
   - *After:* `So we have brought an offering to Yahweh from the gold articles each man found: armlets, bracelets, signet rings, earrings, and necklaces. This is to make atonement for our lives before Yahweh.”`

6. **NUM 32:1** (trimmed filler `vast`, tightened prose)
   - *Before:* `Now the tribes of Reuben and Gad owned vast herds and flocks of livestock. When they looked over the regions of Jazer and Gilead, they saw that the land was ideal for raising livestock.`
   - *After:* `The tribes of Reuben and Gad owned large herds and flocks. When they saw the lands of Jazer and Gilead, they realized the region was ideal for livestock.`

7. **NUM 33:55** (removed filler `constantly`, tightened 32w sentence)
   - *Before:* `However, if you fail to drive out the inhabitants of the land ahead of you, those you allow to remain will become like barbs in your eyes and thorns in your sides. They will constantly harass you in the land where you settle.`
   - *After:* `However, if you fail to drive out the inhabitants ahead of you, those who remain will become barbs in your eyes and thorns in your sides. They will harass you in the land where you settle.`

8. **NUM 34:14** (removed stiff sentence-initial `For `)
   - *Before:* `For the tribe of Reuben and the tribe of Gad, organized by their ancestral families, along with the half-tribe of Manasseh, have already received their inheritance.`
   - *After:* `The tribes of Reuben and Gad, by their ancestral families, and the half-tribe of Manasseh have already received their inheritance.`

9. **NUM 35:28** (removed `Because ` fragment opener and semicolon)
   - *Before:* `Because he must stay in his city of refuge until the death of the high priest; only after the high priest’s death may he return to his own property.`
   - *After:* `He must stay in his city of refuge until the high priest dies. Only after the high priest’s death may he return to his own property.`

10. **NUM 36:1** (removed 2 em-dashes, split 39w sentence)
    - *Before:* `Then the heads of the ancestral families from the clan of Gilead son of Machir, son of Manasseh—one of the clans of Joseph—came forward and spoke before Moses and the tribal leaders who headed the ancestral families of Israel.`
    - *After:* `Then the family heads from the clan of Gilead son of Machir, son of Manasseh, one of Joseph’s clans, came forward. They spoke before Moses and the tribal leaders of Israel.`

---

## 4. Verifier & Gate Results

| Gate | Result |
|---|---|
| Non-`dynamic` SHA-256 unchanged | **PASS** (`3970000a…6905de` = `3970000a…6905de`) |
| `export_bible.audit_ot_chapter` (`NUM 28–36`) | **PASS** (`0` errors, `0` warnings across all 9 chapters) |
| Divine Name Lock (`H3068`/`H3069` → `Yahweh`) | **PASS** (`0` missing `Yahweh`) |
| No all-caps `LORD` | **PASS** (`0` hits) |
| OT Ratio Band `[0.85, 4.20]` | **PASS** (`0.89` at `NUM 32:34` – `3.20` at `NUM 28:22`) |
| Quote balance (outer `“ ”`, nested `‘ ’`) | **PASS** (`0` stack errors across all 9 chapters) |
| Straight ASCII quotes (`"`/`'`) | **PASS** (`0` hits) |
| Single brackets `[...]` | **PASS** (`0` hits) |
| Markdown italics (`*`/`_`) | **PASS** (`0` hits) |
| Unicode NFC clean | **PASS** (`0` non-NFC verses) |
| Poetry `\n` parity | **PASS** (`0` mismatches; 0 poetic verses in NUM 28–36) |
| Semicolons (`;`) | **PASS** (`0` across all 315 verses) |
| Em-dashes (`—`) | **PASS** (`0` across all 315 verses) |
| Verse sentences `>= 32` words | **PASS** (`0` across all 315 verses) |
| Uncontracted register | **PASS** (offering calendars, vow laws, itineraries, boundaries, refuge laws, divine/formal speeches kept dignified and uncontracted) |
| `exegetical_note` quoted `ODV` phrase checks | **PASS** (`13/13` verified: `purification offering`, `festival`, `sacred assembly`, `no ordinary work`, `pleasing aroma`, `solemn assembly`, `binding pledge`, 5-word `NUM 31:25`, `the clan of Machir … they settled` at `NUM 32:40`) |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| NUM 28:7 | fermented drink | שֵׁכָר (`H7941`) | strong drink / beer | Traditional “strong drink” matches `OLV`; `שֵׁכָר` typically denotes grain-fermented beer or date wine distinct from grape wine (`יַיִן`). |
| NUM 29:7 | deny yourselves | וְעִנִּיתֶם אֶת־נַפְשֹׁתֵיכֶם (`H6031` + `H5315`) | afflict yourselves / fast | Idiomatic Day of Atonement formula; “fast” specifies the primary outward practice, while “deny yourselves” preserves broader ascetic self-humbling. |
| NUM 30:3 | binding pledge | אִסָּר (`H632`) | binding obligation / vow of abstinence | All 11 OT occurrences of `אֱסָר` appear in Numbers 30; “vow of abstinence” highlights the negative self-restraint contrast with positive `נֶדֶר` (`H5088`). |
| NUM 31:16 | unfaithfulness | לִמְסָר־מַעַל (`H4560` + `H4604`) | treachery / covenant betrayal | `מָסַר` is rare (2× OT); “treachery” captures the gravity of `מַעַל` as covenant sacrilege against Yahweh (cf. `OLV` “commit treachery”). |
| NUM 32:14 | brood of sinners | תַּרְבּוּת אֲנָשִׁים חַטָּאִים (`H8635` + `H376` + `H2400`) | new crop of sinful men / offspring of sinners | `תַּרְבּוּת` is a biblical hapax legomenon; Moses deliberately echoes the wilderness generation’s rebellion with sharp prophetic sarcasm. |
| NUM 33:3 | boldly | בְּיָד רָמָה (`H3027` + `H7311`) | defiantly / with heads held high | Literally “with a raised hand”; “boldly” conveys triumphant confidence, while “defiantly” emphasizes the open challenge to Egypt’s gods (v. 4). |
| NUM 34:5 | Wadi of Egypt | נַחְלָה מִצְרָיִם (`H5158` + `H4714`) | Brook of Egypt / Wadi el-Arish | `נַחַל` denotes a seasonal streambed; “Wadi of Egypt” reflects modern geographic usage (conventionally Wadi el-Arish, distinct from the Nile). |
| NUM 35:19 | avenger of blood | גֹּאֵל הַדָּם (`H1350` + `H1818`) | blood avenger / next-of-kin avenger | Locked Pentateuch glossary compound; “next-of-kin avenger” clarifies the family-redeemer (`גֹּאֵל`) role legally bounded by the cities of refuge. |

---

## Note-vs.-ODV Flags

None. All `13` explicit `ODV` wording citations across `NUM 28–36` (`28:15`, `28:17`, `28:18`, `29:1`, `29:2`, `29:5`, `29:35`, `30:3`, `31:25`, `32:40`) were verified verbatim against the final `dynamic` text. (For consistency with the `NUM 30:3` note on locked `אֱסָר`, `NUM 30:10` was harmonized from `obligation` to `binding pledge`.)
