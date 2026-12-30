# Pass 2B Literary & Clean-Room Audit Report — Isaiah (`ISA`) Chapters 19–23

- **Scope:** `ISA 19–23` (`91` vv, `1,150` WLC/OSHB tokens)
- **Files Edited:** `translations/ot/ISA/ch_19.json`–`ch_23.json` (**`78` surgical `OLV` edits** — `ch_19: 20`, `ch_20: 4`, `ch_21: 17`, `ch_22: 20`, `ch_23: 17`)
- **Auditor Status:** `auditor_model` intentionally left `""` across all `5` chapters for Pass 3.

---

## 1. Gate Verification Summary

| Chapter | Verses | Tokens | Genre / `\n` Parity | `H3068` | `H3069` | K/Q (v/p) | `audit_ot_chapter` | `auditor_model` | Edits |
|---:|---:|---:|---|---:|---:|---:|---|---|---:|
| **19** | 25 | 327 | Poetry (`25` vv, exact `\n`) | 17 | 0 | 0/0 | `([], [])` | `""` | 20 |
| **20** | 6 | 96 | Prose (`6` vv, `0` `\n`) | 2 | 0 | 0/0 | `([], [])` | `""` | 4 |
| **21** | 17 | 202 | Poetry (`17` vv, exact `\n`) | 2 | 0 | 0/0 | `([], [])` | `""` | 17 |
| **22** | 25 | 308 | Poetry (`25` vv, exact `\n`) | 4 | **4** | 0/0 | `([], [])` | `""` | 20 |
| **23** | 18 | 217 | Poetry (`18` vv, exact `\n`) | 5 | 0 | **2/2** | `([], [])` | `""` | 17 |
| **Total** | **91** | **1,150** | **`6` prose / `85` poetic** | **30** | **4** | **2/2** | **ALL `([], [])`** | **ALL `""`** | **78** |

- **Divine Names (`34` exact parity, `0` `LORD`):** `H3068=30` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`) + `H3069=4` (`22:5, 22:12, 22:14, 22:15` — all `4/4` compound `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`).
- **Masoretic *Ketiv/Qere* (`2/2`):** `23:12` (*Qere* `Kittim`), `23:13` (*Qere* `siege towers`); both *Ketiv* forms preserved in `exegetical_note`.
- **Pass 2A Fixes Preserved Intact (`6/6`):** `19:17` `OAV`, `21:2` `OAV`, `21:6` `OAV`, `21:8` `exegetical_note`, `21:16` `OAV`, `22:21` `exegetical_note`.
- **Typography, Hygiene & Ratios:** `0` ASCII quotes, `100%` chapter-balanced curly double and single quotes, `0` `behold`, `0` `shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language (`locked away` in `23:18` is literal phrasing), all word ratios within `[0.85, 4.20]`.
- **`verify_major_prophets.py`:** `0` warnings and `0` non-auditor errors on `ISA 19–23` (only expected `missing auditor_model` for chs. `19–23`).

---

## 2. High-Impact Clean-Room, Accuracy & Glossary Improvements

| Ref | Key Fix (`OLV`) | Rationale |
|---|---|---|
| **`19:1–4`** | `rides a racing cloud` / `reel at his presence` / `heart of Egypt dissolves`; `incite Egypt against Egypt`; `drain away` / `swallow up its plans`; `surrender Egypt into the grip` / `brutal king will reign` | Eliminates verbatim ESV/KJV/NIV phrasing while restoring visceral Hebrew verbs (`נוּעַ`, `מָסַס`, `סִכְסֵךְ`, `בָּלַע`, `עַז`). |
| **`19:10, 14, 19`** | `heavy of soul` (`אַגְמֵי־נָפֶשׁ`); `mixed` (`מָסַךְ`) + `staggering` root echo (`תָּעָה`); `standing pillar` (`מַצֵּבָה`) | Sharpens Hebrew lexical accuracy (`נֶפֶשׁ` vs `רוּחַ`; removes unattested *sacred* in `19:19`). |
| **`19:23–25`** | `highway will run` / `worship alongside the Assyrians`; `stand third alongside Egypt and Assyria`; `“Blessed be my people, Egypt, / the work of my hands, Assyria, / and my inheritance, Israel!”` | Breaks verbatim ESV match in `19:23–25` and restores MT’s bold appositional Hebrew word order (title before nation name). |
| **`21:8–9`** | `“On the watchtower, Lord, I stand unceasingly by day, / and at my guard post I stay stationed through every night!`; `Then he answered: ... Every carved image of her gods he has smashed to the ground!` | Breaks verbatim ESV cadence, honors plural `כָּל־הַלֵּילוֹת`, and preserves MT active `שִׁבַּר` (`he has smashed`). |
| **`21:10`** | `My threshed one, child of my threshing floor,` | **Accuracy + echo fix:** removes unattested `"and winnowed"` (absent from MT `מְדֻשָׁתִי וּבֶן־גָּרְנִי`, leaked from ESV/NRSV). |
| **`21:17`** | `remnant of the bowmen among the mighty warriors of Kedar’s sons` | **Glossary lock fix (`H7605`):** upgrades `"remaining number"` → `"remnant"`. |
| **`22:1, 13–14`** | `What is the matter with you now... rooftops?`; `mirth and celebration! ... “Eat and drink, for tomorrow we die!”`; `disclosed himself in my ears: “By no means will this iniquity be atoned for until you die,”` | Removes KJV `"What ails you"` / `"housetops"`, removes ESV `"Let us"` (matching bare MT infinitives absolute `אָכוֹל וְשָׁתוֹ`), and breaks verbatim ESV `22:14`. |
| **`22:19, 22–23, 25`** | `from your post he will tear you down!`; `he opens, and no one shuts; / he shuts, and no one opens.`; `drive him like a peg into a firm place ... throne of glory` (harmonized with `22:25` `peg driven into a firm place`) | Restores `22:19` 3ms shift, breaks verbatim ESV `22:22–23`, uses Hebrew participial present cadence (`22:22`), sharpens `כָּבוֹד` glory/weight pun across `22:23–24`, and harmonizes `22:23`/`22:25`. |
| **`23:4–5, 7–9, 15–18`** | Fresh prophetic cadence across the Tyre lament; restores `profane` (`H2490`) & `splendor` (`23:9`), `face of the ground` (`הָאֲדָמָה`, `23:17`), `holy to Yahweh` (`H6944`) & `stately clothing` (`23:18`). | Clears remaining verbatim ESV matches across the final oracle (`23:5, 7–9, 11, 15–18`) and matches `23:1`/`23:14` inclusio (`Wail, ships of Tarshish! ... ruined`). |

---

## 3. Full List of Modified Verses (`78` `OLV` Edits)

- **`ch_19.json` (`20`):** `19:1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13, 14, 17, 18, 19, 21, 23, 24, 25`
- **`ch_20.json` (`4`):** `20:2, 3, 4, 6`
- **`ch_21.json` (`17`):** `21:1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17`
- **`ch_22.json` (`20`):** `22:1, 2, 3, 4, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17, 19, 21, 22, 23, 25`
- **`ch_23.json` (`17`):** `23:1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18`

*Pass 2B complete. All `OAV`/`ODV` tiers, Pass 2A fixes, hard locks, and `auditor_model: ""` preserved cleanly for Pass 3.*
