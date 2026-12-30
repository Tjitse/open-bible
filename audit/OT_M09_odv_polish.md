# OT Batch M09 — `ODV` (`dynamic`) Polish Audit: Lamentations 1–5

- **Scope:** `json/ot/LAM/ch_01.json` through `ch_05.json` (`5` chapters, `154` verses — entire book, `100%` poetry)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\LAM\ch_01.json`–`ch_05.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_05.json`:

| State | SHA-256 |
|---|---|
| **Before** | `7142532ee86e2ff7cec78086f6289db6ea64903063c4a3dfdd887168f1180dbc` |
| **After** | `7142532ee86e2ff7cec78086f6289db6ea64903063c4a3dfdd887168f1180dbc` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | `Yahweh` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 22 | 747 | 821 | 652 | -12.7% | -20.6% | 11 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 7 | 1.35–2.21 | 0 / 0 |
| 2 | 22 | 823 | 872 | 681 | -17.3% | -21.9% | 16 → 0 | 1 → 0 | 2 → 0 | 0 | 0 | 7 | 1.55–2.12 | 0 / 0 |
| 3 | 66 | 889 | 967 | 745 | -16.2% | -23.0% | 11 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 12 | 1.29–3.00 | 0 / 0 |
| 4 | 22 | 568 | 628 | 459 | -19.2% | -26.9% | 11 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 3 | 1.24–2.27 | 0 / 0 |
| 5 | 22 | 316 | 348 | 244 | -22.8% | -29.9% | 6 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 3 | 1.22–2.33 | 0 / 0 |
| **TOT** | **154** | **3,343** | **3,636** | **2,781** | **-16.8%** | **-23.5%** | **55 → 0** | **9 → 0** | **4 → 0** | **0** | **0** | **32** | **1.22–3.00** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **LAM 1:1** (opening Aleph dirge — tightened while keeping the stark reversal & 6 lines / 5 `\n`):
  - **Before:** “How deserted the city sits,\nonce crowded with people!\nShe has become like a widow,\nthough once she stood great among the nations;\nonce a princess among the provinces,\nshe has now been driven into forced labor.”
  - **After:** “How deserted the city sits,\nonce crowded with people!\nShe has become like a widow,\nonce great among the nations.\nA princess among the provinces,\nshe is reduced to forced labor.”

- **LAM 1:22** (33w sentence split, `;` cleared, `rebellions` locked per glossary):
  - **Before:** “Bring all their evil before your sight,\nand treat them as severely\nas you have treated me\nfor all my rebellions;\nfor my groaning never ends,\nand my heart is sick and faint.”
  - **After:** “Let all their evil come before you.\nTreat them as severely\nas you treated me\nfor all my rebellions.\nMy groans are many,\nand my heart grows faint.”

- **LAM 2:11** (43w sentence split into crisp qinah cadence; `;` cleared; `very` trimmed):
  - **Before:** “My eyes are worn out from crying,\nand my stomach churns in grief;\nmy very heart feels poured out on the ground\nover the destruction of my dear people,\nas young children and nursing babies collapse\nin the open squares of the city.”
  - **After:** “My eyes are spent from weeping,\nand my insides churn.\nMy heart feels poured out on the ground\nover my ruined people.\nChildren and nursing infants faint\nin the city squares.”

- **LAM 2:15** (39w sentence split; `really` trimmed; nested curly quotes `‘…’` preserved):
  - **Before:** “Everyone who travels past\nclaps their hands in mockery at you;\nthey whistle in scorn and shake their heads\nat Daughter Jerusalem:\n“Is this really the city people used to call\n‘Perfection of beauty, joy of the whole earth’?””
  - **After:** “All who pass by\nclap their hands in mockery.\nThey hiss and shake their heads\nat Daughter Jerusalem:\n“Is this the city they called\n‘Perfection of beauty, joy of all the earth’?””

- **LAM 3:22–23** (Critical theological anchor — glossary `unfailing love`, exact `his mercies never end`, `Great is your faithfulness!`):
  - **Before (3:22):** “Because of Yahweh’s loyal acts of love we have not been wiped out,\nfor his tender mercies never run dry.”
  - **After (3:22):** “Because of Yahweh’s unfailing love we are not consumed,\nfor his mercies never end.”
  - **Before (3:23):** “They arrive fresh morning after morning;\nyour faithfulness is boundless.”
  - **After (3:23):** “They are new every morning.\nGreat is your faithfulness!”

- **LAM 4:17** (32w sentence split; `;` cleared; Qere `עוֹדֵינוּ` preserved):
  - **Before:** “Still our eyes strained until they gave out,\nwatching in vain for rescue to arrive;\nfrom our lookout posts we scanned the horizon\nfor a foreign nation that could never save us.”
  - **After:** “Still our eyes gave out,\nwatching in vain for rescue.\nFrom our lookout we watched\na nation powerless to save.”

- **LAM 5:21–22** (Critical closing anchor — em-dash removed, Qere `וְנָשׁוּבָה` preserved, filler `completely` replaced with idiomatic `for good` honoring `מָאֹס מְאַסְתָּנוּ`):
  - **Before (5:21):** “Bring us back to yourself, Yahweh, so that we may return;\nrenew our days as they were long ago—”
  - **After (5:21):** “Restore us to yourself, Yahweh, that we may return.\nRenew our days as long ago,”
  - **Before (5:22):** “unless you have completely rejected us\nand remain furiously angry with us beyond measure.”
  - **After (5:22):** “unless you have rejected us for good\nand remain angry with us beyond measure.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("LAM", ch, src, tr)` (chs 1–5):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_major_prophets.py LAM` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`5` chapters, `154` verses, `auditor_model: 5/5`, `H3068=32, H3069=0, H3050=0 | OAV YHWH=32, OLV Yahweh=32, ODV Yahweh=32`, `Poetry: 154`, `Sheol: 0/0`, `K/Q noted: 20/20 (22 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (32/32, `0` deficits).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Contractions (`is_poetry: true` across all 154 verses):** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`):** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,`, `Now it came to pass`, `And it happened that`):** `0`.
- **Poetry `\n` Parity:** **154/154 exact match** (`0` mismatches; 6 lines in chs 1–2 except 8 lines in `1:7` & `2:19`; 2 lines in chs 3 & 5; 4 lines in ch 4).
- **Curly Quote Balance:** **0** imbalances across all 5 chapters (outer double `“ ”` balanced in every chapter; nested single `‘ ’` balanced in `2:15`).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.22–3.00`** (strictly inside bounds on every verse).
- **Critical Anchors & Glossary Locks Preserved:** `LAM 3:21–26` (`unfailing love`, `his mercies never end`, `Great is your faithfulness!`, `portion`), `LAM 5:19–22` (reverent open-ended lament), `Daughter Zion`/`Daughter Judah`/`Daughter Jerusalem`/`Daughter Edom`, `man` (`3:1, 27, 35, 39`), `sons` (`4:2`), `fathers` (`5:7`), `Most High` (`3:35, 38`), `rebellions` (`1:5, 14, 22`).
- **Ketiv/Qere Alignment:** All 20 Qere verses (22 pairs) faithfully reflected in `ODV`.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| LAM 1:12 | Does it mean nothing to you, all who pass by? | לוֹא אֲלֵיכֶם כָּל־עֹבְרֵי דֶרֶךְ | O you who pass along the road! | `לוֹא` may be negative `לֹא` in an elliptical rhetorical question or vocative `לוּ` (cf. LXX `Οἱ πρὸς ὑμᾶς`). |
| LAM 1:13 | overpowered them | וַיִּרְדֶּנָּה | brought it down | MT parses Qal of `רָדָה` (`subdue/overpower`); LXX vocalizes Hiphil of `יָרַד` (`send down`). |
| LAM 2:11 | My heart feels poured out on the ground | נִשְׁפַּךְ לָאָרֶץ כְּבֵדִי | My liver is poured out on the ground | Literally `כְּבֵדִי` (`my liver`, seat of anguish in ANE physiology); `ODV` uses natural English `heart`. |
| LAM 3:22 | we are not consumed | לֹא־תָמְנוּ | they never come to an end | MT points 1cp `tāmnû` (`we are not finished`); Peshitta/Targum reflect 3cp `tammû` (`[his mercies] do not end`). |
| LAM 3:36 | the Lord does not approve | אֲדֹנָי לֹא רָאָה | Does the Lord not see? | Ambiguous between negative statement (`does not regard favorably`) and unmarked rhetorical question (`does he not see?`). |
| LAM 4:10 | compassionate mothers | נָשִׁים רַחֲמָנִיּוֹת | compassionate women | Hapax adjective from `רֶחֶם` (`womb`); `mothers` clarifies context of `their own children`. |
| LAM 5:22 | unless you have rejected us for good | כִּי אִם־מָאֹס מְאַסְתָּנוּ | Even though you have utterly rejected us | `כִּי אִם` permits conditional-exceptive (`unless`, followed here), causal-adversative (`for indeed`), or concessive (`even though`). |

---

## Note-vs.-ODV Flags

No contradictory note-vs.-`ODV` mismatches found (zero `exegetical_note` entries quote `ODV` or `dynamic` directly). Two minor informational phrasing notes for future sync awareness:
- **LAM 2:11:** The note unpacks literal Hebrew `כְּבֵדִי` (`my liver`), matching `OLV`/`OAV`, while `ODV` idiomatically renders `My heart feels poured out on the ground`.
- **LAM 5:22:** The note cites the conditional-exceptive reading as `‘unless you have utterly rejected us’` (matching `OAV`/`OLV`), while `ODV` avoids the filler `utterly`/`completely` and renders `unless you have rejected us for good` to preserve the emphatic infinitive absolute `מָאֹס מְאַסְתָּנוּ`.
