# Pass 2B Audit Report — Ezekiel (`EZK`) Chapters 21–24

> **Scope:** Literary Craft, Clean-Room De-Echoing, Poetic Parallelism & Typography/Hygiene Audit on `translations/ot/EZK/ch_21.json`–`ch_24.json` (`144` verses, `1,916` WLC tokens).
> **Governance:** Strictly aligned with `CHARTER.md` v2.0, `data/ot/EZK/brief_EZK.md`, `data/ot/glossary_major_prophets.json`, and prior Pass 2A report (`OT_EZK_21_24_pass2a.md`). `auditor_model` remains `""` on all four chapters (reserved for Pass 3).

---

## 1. Pass 2A Lock & Quantitative Preservation

| Metric | `EZK 21–24` Total | Status |
|---|---:|---|
| Verses (`ch 21–24`) | **`144`** (`37 / 31 / 49 / 27`) | PASS |
| Poetic / Prose | **`14 / 130`** (`21:14–22, 33–37` poetic) | PASS (exact `\n` parity across `OAV`/`OLV`/`ODV`) |
| `H3068` + `H3069` (`YHWH` / `Yahweh`) | **`49 / 49 / 49`** (`24` + `25`) | PASS (`0` all-caps `LORD`) |
| `H136 + H3069` compound | **`25 / 25 / 25`** (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | PASS |
| Standalone `H136` (`Lord`) | **`1 / 1`** (`21:14`) | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | **`16 / 16 / 16`** (`son of man` lowercase / `mortal`) | PASS |
| Ketiv/Qere (`vv / pairs`) | **`7 / 8`** | PASS (all Qere intact in text & notes) |
| All 12 Pass 2A edits (incl. `24:26 OAV` `?`) | **`13 / 13` anchor checks** | PASS (100% intact) |
| `auditor_model` | `""` on all 4 chapters | Preserved untouched for Pass 3 |

---

## 2. Clean-Room De-Echoing & Literary Craft Summary (`99` surgical edits)

Total edits applied across `OAV` (`3`), `OLV` (`84`), `ODV` (`11`), and `exegetical_note` (`1`): **`99` edits** (`EZK 21: 34`, `EZK 22: 24`, `EZK 23: 20`, `EZK 24: 21`).

### Major De-Echoed & Refined Passages

- **`EZK 21` (`34` edits):**
  - **Fire & Sword opening (`21:2–12`):** Replaced stock echoes (`"set your face toward..."`, `"every green tree and every dry tree"`, `"blazing flame will not be quenched"`, `"maker of parables"`, `"draw my sword from its sheath"`, `"turn to water"`) with exact MT-rooted English (`"face southward, pour forth your word"`, `"every moist tree and every dry tree"`, `"raging flame will not die out"`, `"simply a composer of parables"`, `"bringing my sword out of its sheath"`, `"every spirit will dim, and all knees will flow with water"` / `ODV` `"buckle and run with water"`).
  - **Song of the Sword (`21:14–22`, poetic):** Broke stock `"sharpened and also polished"` / `"flash like lightning"` / `"Cry out and wail, son of man"` echoes with unified poetic diction across `OLV` (`"honed keen and burnished too"`, `"cast a lightning gleam"`, `"Shout aloud and wail"`, `"double back—even a third time"`, `"forged for a lightning flash"`) and `ODV` (`"Whetted sharp and burnished bright"`, `"glint like lightning"`, `"Shout out and lament, mortal!"`), keeping `palm against palm` paired across `21:19, 22` and exact `\n` parity.
  - **Crossroads & Crown (`21:26, 28, 31–32`):** Broke verbatim echoes of `"stands at the parting of the way"`, `"Remove the turban and take off the crown. Things will not remain as they are"`, and `"A ruin, a ruin, a ruin I will make it!"` (`OLV`: `"Wreckage, wreckage, wreckage I will make of it!"`; `ODV`: `"Lay it waste—ruin upon ruin upon ruin!"`).
  - **Ammon Sword Poem (`21:33–36`, poetic):** Harmonized `21:33` with `21:14–15` (`"unsheathed... burnished... cast a lightning gleam"`), broke `21:35` `"In the place where you were created, in the land of your origin"` while preserving locked `בָּרָא` = `created`, and refreshed `21:34, 36` (`"conjure empty visions"`, `"brutal men, artisans skilled in ruin"`).
  - **Meta-language fix (`21:33` `exegetical_note`):** Removed internal file path/field name (`data/ot/EZK/ch_21.json ... lxx_text`) → `"Some Septuagint alignments leave vv. 33–37 blank due to the five-verse versification shift; Swete Eze.21:28–32 preserves all five verses."`

- **`EZK 22` (`24` edits):**
  - Replaced heavy verbatim commercial echoes across `22:2–13, 15–16, 20–22, 25–30` — notably `22:2` (`"city of blood"`), `22:6` (`"princes of Israel inside your walls have each relied on his own might"`), `22:7` (rhythmic spatial triad), `22:26` (priestly Torah indictment), `22:29`, and the famous **`22:30`** (`OLV`: `"repair the stone wall and step into the breach before me for the land"`; `ODV`: `"patch up the wall and block the gap before me to plead for the land"`).
  - Preserved exact **`22:28` level-3 curly-quote nesting** (`“Thus says the Lord Yahweh,”`) inside `22:24` `“` → `‘` → `22:28` `“`…`”` → `22:31` `’”`.

- **`EZK 23` (`20` edits):**
  - Maintained dignified, candid, non-gratuitous prophetic prose across Oholah & Oholibah while breaking verbatim echoes at `23:3, 6, 9–10, 12–13, 15–17, 20, 23–26, 29, 40–41, 45, 47`.
  - **`23:20`:** Broke both ESV (`OLV`: `"whose private flesh was like that of donkeys and whose flow was like that of horses"`) and NIV (`ODV`: `"men whose male organs rivaled donkeys and whose surge was like that of stallions"`).

- **`EZK 24` (`21` edits):**
  - Broke verbatim echoes across the siege-kettle parable (`24:2–3, 6–7, 9–12, 14` — notably `24:2` `"pressed his siege"`, `24:6` `"city of blood—the caldron crusted with corrosion"`, `24:10` `"Stack the timber high, ignite the blaze, cook the flesh through, stir in the spiced broth, and leave the bones charred!"`, and `24:14` active MT 3cp `"they will sentence you"`).
  - **Locked fresh `מַחְמַד עֵינֶיךָ` (`H4261`) 3× leitmotif (`24:16, 21, 25`):** Replaced cliché `"delight of your eyes"` with **`"desire [delight] of your eyes"`** (`OAV`), **`"treasure of your eyes"`** (`OLV`), and **`"the one your eyes most cherish"` / `"what your/their eyes most cherish"`** (`ODV`), preserving the wife↔Temple echo.
  - Refreshed `24:17, 22, 27` (`"observe no lament"`, `"leave your upper lip uncovered"`, `"refuse the bread of mourners"`, `"mute no longer"`). Preserved `24:18`’s stark eleven-word restraint and `24:26 OAV`’s Pass 2A `?`.

---

## 3. Leitmotif, Typography & Hygiene Sweep

- **Leitmotifs & Glossary:** Verified `בֶּן־אָדָם` (`16×`: `son of man` / `mortal`), `וִידַעְתֶּם כִּי־אֲנִי יְהוָה` (`6×` recognition clauses), `נְאֻם` (`6×`), `גִּלּוּלִים` (`7×` `detestable-idols` / `detestable idols`), `שַׁמָּה וּשְׁמָמָה` (`23:33`: `horror and desolation`), `תַּזְנוּת` (`11×` `harlotries`), `זָנָה`/`זְנוּנִים`/`זְנוּת`.
- **Hygiene (`0` errors across all `144` verses):**
  - Balanced curly quotes (`0` chapter-level quote errors; `22:28` level-3 nesting verified intact)
  - `0` ASCII quotes (`"`/`'`), `0` `[...]` brackets in `OLV`/`ODV`, `0` all-caps `LORD`
  - `0` banned archaicisms and `0` contractions in `OLV`/`ODV`
  - `0` doubled words, `0` stray `*`/`_`/`->`, `0` internal meta-language
  - 100% NFC Unicode & Greek, `0` bare OXIA, `0` stray `.` after `;`/`·`
  - 100% `\n` line-break parity across `OAV`/`OLV`/`ODV` and all `word_ratio` within `[0.85, 4.20]`

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `EZK 21`: `([], [])` (`0` errors, `0` warnings)
  - `EZK 22`: `([], [])` (`0` errors, `0` warnings)
  - `EZK 23`: `([], [])` (`0` errors, `0` warnings)
  - `EZK 24`: `([], [])` (`0` errors, `0` warnings)
- **`pipeline/verify_major_prophets.py EZK` (filtered to `ch 21..24`):**
  - `[ERR] EZK 21: missing auditor_model`
  - `[ERR] EZK 22: missing auditor_model`
  - `[ERR] EZK 23: missing auditor_model`
  - `[ERR] EZK 24: missing auditor_model`
  - *(Zero other errors or warnings on `ch 21–24`; `auditor_model: ""` preserved untouched for Pass 3.)*
