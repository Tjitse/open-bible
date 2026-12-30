# Pass 2B Literary & Clean-Room Audit Report — Isaiah (`ISA`) Chapters 24–27

- **Scope:** `ISA 24–27` (`69` vv, `824` WLC/OSHB tokens — *Isaiah Apocalypse*)
- **Files Edited:** `translations/ot/ISA/ch_24.json`–`ch_27.json` (**`62` surgical `OLV` edits** — `ch_24: 22`, `ch_25: 9`, `ch_26: 19`, `ch_27: 12`)
- **Auditor Status:** `auditor_model` intentionally left `""` across all `4` chapters for Pass 3.

---

## 1. Gate Verification Summary

| Chapter | Verses | Tokens | Genre / `\n` Parity | `H3068` | `H3069` | `H3050` | K/Q (v/p) | `audit_ot_chapter` | `auditor_model` | Edits |
|---:|---:|---:|---|---:|---:|---:|---:|---|---|---:|
| **24** | 23 | 256 | Poetry (`23/23`, exact `\n`) | 7 | 0 | 0 | 0/0 | `([], [])` | `""` | 22 |
| **25** | 12 | 161 | Poetry (`12/12`, exact `\n`) | 5 | **1** | 0 | **1/1** | `([], [])` | `""` | 9 |
| **26** | 21 | 233 | Poetry (`21/21`, exact `\n`) | 11 | 0 | **1** | **1/2** | `([], [])` | `""` | 19 |
| **27** | 13 | 174 | Poetry (`13/13`, exact `\n`) | 4 | 0 | 0 | 0/0 | `([], [])` | `""` | 12 |
| **Total** | **69** | **824** | **`69/69` poetic (`100%`)** | **27** | **1** | **1** | **2/3** | **ALL `([], [])`** | **ALL `""`** | **62** |

- **Divine Names (`29` exact parity, `0` `LORD`):** `H3068=27` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`) + `H3069=1` (`25:8` `Lord YHWH` / `the Lord Yahweh` / `Sovereign Yahweh`) + `H3050=1` (`26:4` `Yah YHWH` / `Yah Yahweh` / `Yah Yahweh`).
- **Masoretic *Ketiv/Qere* (`2` vv / `3` pairs):** `25:10` (*Qere* `בְּמוֹ` `in`), `26:20` pair 1 (*Qere* sg. `דְּלָתְךָ` `your door`), `26:20` pair 2 (*Qere* `יַעֲבָר` `passes by`); all *Ketiv* forms preserved in `exegetical_note`.
- **Pass 2A Fixes & Hard Locks Preserved Intact:**
  - `24:4` `OLV`: **`people of the earth`** preserved.
  - `25:2` `ODV`: no `ruthless`.
  - `25:3` `OLV`: **`a strong people`** preserved (`25:3` untouched).
  - `26:3` `OLV`/`ODV`: Pass 2A de-echoed wording preserved untouched (`no "perfect peace"`, `no "minds are stayed on you"`).
  - `26:8` `OLV`: **`Indeed, in the path`** preserved.
  - `26:20` `OLV`: **`Go`** preserved (`לֵךְ`).
  - `27:1` all tiers: **`Leviathan`** preserved.
  - `27:4` `OAV`: **`them [lit. it]`** preserved.
  - `26:19` all tiers: MT `1cs` suffix preserved (`my corpse` / `my dead bodies`).
- **Typography, Hygiene & Ratios:** `0` ASCII quotes, `100%` balanced curly double & single quotes (`25:2` `strangers’` is plural possessive apostrophe; `26:1–6` and `27:3–5` multi-verse quotes balanced), `0` `behold`, `0` `shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language (`locked away` in `24:22` is literal dungeon phrasing), word ratios within **`[1.33, 3.50]`** (inside `[0.85, 4.20]`).
- **`verify_major_prophets.py ISA`:** `0` non-auditor errors and `0` warnings on `ISA 24–27` (only expected `missing auditor_model` for chs. `24–27`).

---

## 2. High-Impact Clean-Room, Prophetic Craft & Lexical Sharpness Fixes

| Ref | Key Fix (`OLV`) | Rationale |
|---|---|---|
| **`24:1–6`** | `empties the earth and ravages it; / he warps its face and disperses its inhabitants`; `It will be the same for the people as for the priest...`; `emptied to ruin and plundered bare`; `mourns and fades / languishes and fades / people of the earth languish`; `overstepped instructions, cast aside the statute, / and shattered the everlasting covenant`; `curse consumes ... answer for their guilt ... scarcely a few mortals are left` | Breaks heavy verbatim ESV/KJV echoes across the opening cosmic judgment oracle, mirrors the interlocking `AB/CB/C` Hebrew repetition in `24:4`, preserves plural anarthrous `תוֹרֹת` (`instructions`) & singular `חֹק` (`statute`) in `24:5`, and locks `people of the earth` in `24:4`. |
| **`24:8, 11, 14–21, 23`** | Harmonizes `מְשׂוֹשׂ` → `gladness` (`24:8, 11`); breaks verbatim ESV in `24:14–16` (`lands of the dawn`, `edge of the earth`, `Splendor to the Righteous One!`); P-P-S alliteration `Panic, pit, and snare` (`24:17–18`); omits unattested `in the wind` (`24:20`); restores **`host of the height in the height`** & **`kings of the ground upon the ground`** (`24:21`); `grow abashed ... turn pale with shame` (`24:23`) | Eliminates near-verbatim ESV phrasing and restores exact Hebrew lexical distinctions (`הַמָּרוֹם` vs. `שָׁמַיִם`; `הָאֲדָמָה` vs. `אֶרֶץ` `H127`; `כְּנַף` singular `edge`; `בָּאֻרִים` `dawns`). |
| **`25:1, 4, 6, 8–12`** | `lift you high and give thanks to your name, / for you have accomplished marvels—counsels forged long ago, faithful and firm`; `fortress` (`25:4`, harmonized with `27:5`!) + doubled `downpour` (`זֶרֶם`×2); `banquet of rich fare ... matured wines ... brimming with marrow ... strained pure`; `wipe the tears from every face; / the disgrace of his people he will banish from across the whole earth`; `felled/pull down ... grind to the ground, even to the dust` | Eliminates verbatim ESV echoes in `25:1, 4, 6, 8, 10–12` while preserving `Lord Yahweh` (`25:8`), `swallow up` (`25:7–8`), `hands`×3 (`25:11`), and `25:10` *Qere* `בְּמוֹ`. |
| **`26:1–2, 4–17, 19–21`** | `fortress city belongs to us; / salvation he appoints as walls and rampart`; `Yah Yahweh is the Rock enduring through all ages`; `pulls low—pulls it down`; `remembrance hold our soul’s desire` (`26:8`); restores `אַף` (`indeed` `26:9`, `Indeed` `26:11`); breaks verbatim ESV in `26:5–6, 9–10, 14, 16`; **`Awaken and ring out in joy, all who dwell in the dust! ... bring to birth the departed shades`** (`26:19`); **`Go, my people ... close your door ... until the indignation passes by`** (`26:20`); `strides forth from his place ... uncover her bloodshed` (`26:21`) | Clears verbatim ESV echoes across the entire hymn, lament, resurrection proclamation, and Passover shelter oracle while locking `26:3`, `26:4`, `26:8`, `26:19`, and `26:20` double K/Q. |
| **`27:1–7, 9–13`** | `fierce, vast, and unyielding sword ... fleeing serpent ... coiling serpent ... sea dragon` (`27:1`); `Sing to her, the vineyard of delight:` + `her` (`27:2–3`); `No wrath lies within me! ... stride against them and burn them all to ash` (`27:4`); `cling to my fortress` (`27:5`, matching `25:4`); `In coming days Jacob will strike root ... fill the face of the world with fruit` (`27:6`); `iniquity` (`27:9`); `Maker` / `Former` (`27:11`); `beat out the grain ... Wadi of Egypt ... gleaned one by one, O children of Israel!` (`27:12`); `great ram’s horn will sound out ... perishing ... banished ... bow in worship` (`27:13`) | Eliminates verbatim ESV matches across the Leviathan triumph, Vineyard Song (`27:2–6`), expiation oracle (`27:9`), desolate city (`27:10–11`), and final ingathering (`27:12–13`), tightening internal echoes (`fortress`, `gleaned`, `her`). |

---

## 3. Full List of Modified Verses (`62` `OLV` Edits)

- **`ch_24.json` (`22`):** `24:1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 23`
- **`ch_25.json` (`9`):** `25:1, 2, 4, 6, 8, 9, 10, 11, 12`
- **`ch_26.json` (`19`):** `26:1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 19, 20, 21`
- **`ch_27.json` (`12`):** `27:1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13`

*Pass 2B complete. All `OAV`/`ODV` tiers, Pass 2A fixes, hard locks, and `auditor_model: ""` preserved cleanly for Pass 3.*
