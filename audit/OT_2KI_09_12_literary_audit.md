# Pass 2B Literary, Register & Clean-Room Audit — 2 Kings (`2KI`) Chapters 9–12

- **Scope:** `2KI` chapters `9–12` (`115` prose verses, `0` poetic lines)
- **Files edited:** `translations/ot/2KI/ch_09.json`, `ch_10.json`, `ch_11.json`, `ch_12.json`
- **Hard locks preserved:** `H3068` (`44×`: ch 9 `10`, ch 10 `9`, ch 11 `11`, ch 12 `14`), `OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` all-caps `LORD`, `K/Q` (`15 vv / 16 pairs`), `6Q4` bounds (`9:1–2; 10:19–21`, `10:20` lacunose caution, `0` DSS in `ch 11–12`), `is_poetry: false`, `0` `\n`, `auditor_model: ""`.
- **Pass 2A locks verified intact:** `9:8` (harmonized with `1KI 14:10; 21:21`), `9:11` (`his master’s officers`), `9:33` (3ms `he trampled her`), `10:12` (`came` in `OAV`), `10:16` (3mp `they had him ride`), `10:27` (euphemistic K/Q `latrine`), `11:4, 19` (`Carites`), `11:12` (`testimony`), `ch_12` `22/22` shifted Swete LXX + EV versification notes.

## Summary of Surgical Edits (`91` `OLV` Verse Replacements)

| Chapter | Verses Edited | Key Register & Clean-Room Fixes |
|---|---:|---|
| **Ch 9** (`37` vv) | **32** (`vv. 1–7, 9–13, 15–22, 24–27, 29–30, 32–37`) | Removed forbidden `OLV` `behold` (`9:5`). Aligned `כֹּה אָמַר יְהוָה` to `2KI 1:4, 6` house style (`Thus Yahweh declares:` in `9:3, 6, 12`). Replaced KJV/ESV echoes (`sons of the prophets`, `Gird up your loins`, `do not linger`, `turn in behind me`, `what have you to do with peace`, `Make ready!`, `drew his bow with his full strength`, `Now therefore`, `in accordance with the word`, `began to reign`, `looked out of the window`, `Who is on my side?`, `trampled her underfoot`, `no more of her than`, `face of the field`). Unified `חֵלֶק` across `9:10, 36, 37` (`on the plot of Jezreel`). Restored MT singular `one asked him` (`9:11`) and clipped `‘Peace?’` (`9:19`). Kept `9:8`, `9:11` `his master’s officers`, and `9:33` 3ms `he trampled her` intact. |
| **Ch 10** (`36` vv) | **24** (`vv. 1–2, 4–6, 8, 10–11, 17, 19–23, 25, 27, 29–36`) | Removed forbidden `OLV` `behold` (`10:4`). Replaced ESV/KJV echoes (`exceedingly afraid`, `in your sight`, `none remaining`, `Now therefore`, `Sanctify a solemn assembly`, `filled from one end to the other`, `put them to the sword`, `to this day`, `was not careful to walk in the law`, `made Israel to sin`, `slept with his fathers`, `reigned in his place`). Aligned `10:34` to `2KI 1:18` (`Scroll of the Annals of the Kings of Israel`). Aligned `10:1` (`officials of Jezreel`) and `10:20` (`Consecrate` for `H6942`) with `glossary_historical.json`. Kept `10:12`, `10:16` (`they had him ride`), and `10:27` (`latrine`) locked. |
| **Ch 11** (`20` vv) | **14** (`vv. 1–2, 4–8, 10, 12, 14, 16–18, 20`) | Removed forbidden `OLV` `behold` (`11:14`). Freshened stiff/borrowed phrases (`This is the thing that you shall do`, `laid hands on her`, `thoroughly shattered`, `she arose and destroyed`). Preserved glossary-locked `commanders` (`H8269`), `testimony` (`H5715`, `11:12`), `people of the land` (`עַם הָאָרֶץ`), and Pass 2A `Carites` (`11:4, 19`). Kept MT verb `she went` in `11:16`. |
| **Ch 12** (`22` vv) | **21** (`vv. 1–6, 8–22`) | Replaced ESV/KJV echoes (`began to reign`, `in the eyes of`, `bored a hole in the lid`, `require an accounting`, `set his face to go up`, `house of Millo`, `reigned in his place`). Aligned `12:20` to `2KI 1:18` (`Scroll of the Annals of the Kings of Judah`). Removed clunky `repair the disrepair` repetition (`12:6, 13` → `breaches` / `damage`). Standardized `כֶּסֶף` to `silver` across `OLV` (`vv. 5, 8–11, 14, 17`). Kept `H2803` (`reckon accounts` in `12:16`) and all `22/22` shifted Swete LXX + EV versification notes intact. |

## Verification Output

### 1. Mandatory `export_bible.audit_ot_chapter`
```
9 ([], [])
10 ([], [])
11 ([], [])
12 ([], [])
```

### 2. Full Lock & Hygiene Verification
```
TOTAL_VV=115 | H3068=44 | KQ=15vv/16pairs
ERRORS=0
STALE_OLV_HITS=0
PASS_2A_LOCKS=ALL_OK
```

- **`OAV`:** Concordant/analytical; `YHWH` `44/44`; `[...]` brackets preserved exclusively in `OAV`.
- **`OLV`:** `0` `behold`, `0` contractions, `0` single `[...]`, `Yahweh` `44/44`, `0` all-caps `LORD`.
- **`ODV`:** Clear contemporary English; `0` `shall`, `0` contractions, `0` single `[...]`, `Yahweh` `44/44`, `0` all-caps `LORD`.
- **Typography & notes:** Balanced curly quotes (chapter-level depth `0` across all 3 tiers × 4 chapters), `0` straight ASCII quotes, `0` stray `*`/`_`, `0` doubled adjacent words, `0` internal filenames or raw XML/JSON/OSHB tags, `22/22` Swete LXX + EV shift notes in `ch_12`, `auditor_model == ""` across all 4 chapters.
- **Note for Pass 3:** Existing `exegetical_note` fields retain the established `2KI` phrase `"automated gloss trap"` (matching `ch_01..08.json`) and contain zero raw tags or filenames. `auditor_model` remains `""` for Pass 3 stamping.
