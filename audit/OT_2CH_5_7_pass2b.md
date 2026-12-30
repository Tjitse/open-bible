# Pass 2B Audit Report — 2 Chronicles (`2CH`) Chapters 5–7

> **Scope:** `ch_05.json` (`14` vv), `ch_06.json` (`42` vv), `ch_07.json` (`22` vv) — **`78` verses, `1,382` WLC tokens**
> **Pass:** 2B (Literary Polish, 3-Tier Register Separation & Clean-Room Audit)
> **`auditor_model`:** Intentionally left `""` across all 3 JSON files for Pass 3 sign-off.
> **Final Gate Status:** `export_bible.audit_ot_chapter` returned **`([], [])`** on `2CH 5`, `2CH 6`, and `2CH 7`.

---

## 1. Automated Gate & Pass 2A Lock Verification

| Check | `ch_05` | `ch_06` | `ch_07` | Total / Status |
|---|---:|---:|---:|---|
| Verses / WLC tokens | `14` / `246` | `42` / `741` | `22` / `395` | **`78` vv / `1,382` tokens** |
| `H3068` (`OAV` `YHWH` / `OLV` `Yahweh` / `ODV` `Yahweh`) | `8 / 8 / 8` | `16 / 16 / 16` | `16 / 16 / 16` | **`40` (`0` all-caps `LORD`)** |
| `H430` (`אֱלֹהִים`) / `H136` (`אֲדֹנָי`) | `2` / `0` | `13` / `0` | `4` / `0` | **`19` / `0` (exact)** |
| Locked poetry line counts (`OAV/OLV/ODV`) | `—` | `6:1` `[2,2,2]`, `6:2` `[2,2,2]`, `6:41` `[4,4,4]`, `6:42` `[2,2,2]` | `—` | **`4` vv / `[2, 2, 4, 2] = 10` lines** |
| Prose verses (`is_poetry: false`, `0` `\n`) | `14` | `38` | `22` | **`74` vv / `0` `\n` in prose** (`5:13; 7:3, 6` inline) |
| `behold` / `shall` / contractions (`OLV`/`ODV`) | `0 / 0 / 0` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** (fixed `6:9, 16, 18; 7:18`) |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | `0` | **PASS** |
| Straight ASCII quotes / stray `*` or `_` | `0 / 0` | `0 / 0` | `0 / 0` | **PASS** |
| Curly quotes balance (`“ ”`, `‘ ’`) | Balanced (`1/1`) | Balanced (`3/3`, `4/4`) | Balanced (`3/3`, `3/3`) | **PASS** (sole unmatched `’` in `5:2` `OAV` is possessive `fathers’`) |
| Doubled English words | `0` | `0` | `0` | **PASS** (single-letter Hebrew tokens `י י`, `א א`, `ל ל` in notes are gloss citations) |
| `Ketiv/Qere` (`3/3`, *Qere* followed, both cited) | `5:12, 5:13` | `—` | `7:6` | **PASS** |
| False `Sp2fs` → masculine singular notes (`5/5`) | `—` | `6:2, 24, 26, 36, 39` | `—` | **PASS** |
| Lexical & note locks | `5:12` *harps*; `5:13` *steadfast love* / *unfailing love* | `6:14, 42` *steadfast love*; `6:18` `HTa` (*how much less*); `6:31` *living*; `6:26` note (`עָנָה II`) | `7:3, 6` *steadfast love* / *unfailing love*; `7:14` 4-fold/3-fold; `7:20` note (`וְאֶתְּנֶנּוּ`) | **PASS** (`glossary_historical.json` allows `ODV` *unfailing love* for `H2617`) |
| Qumran/DSS citations & forbidden meta-language | `0` | `0` | `0` | **PASS** (zero `locked` / `primary tiers` / `Overrides` / `WLC` / XML/OSHB tags / filenames) |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |

---

## 2. Itemized Pass 2B Surgical Edits (`30` verse-tier edits across `21` verses)

### Mandatory Register Violations Fixed (`4` verses)
- **`6:9` (`OLV`):** Removed 3× `shall` → “Nevertheless, you will not build the house, but your son who comes forth from your own loins—he will build the house for my name.”
- **`6:16` (`OLV`):** Removed `shall` and broke ESV *“There shall not fail you a man”* echo → “‘No man of yours will be cut off from before me to sit upon the throne of Israel, if only your sons guard their way, walking in my law as you have walked before me.’” (aligns directly with Niphal `יִכָּרֵת`).
- **`6:18` (`OLV` & `ODV`):** Removed `Behold` in `OLV` → “Yet will God truly dwell with humankind upon the earth? Even heaven and the highest heaven cannot contain you—how much less this house that I have built!” Sharpened `ODV` → “Can God truly dwell with humanity on the earth? Look—even the skies and the farthest heavens cannot hold you! How much less this temple that I have built!”
- **`7:18` (`OLV`):** Removed `shall`, broke ESV echo, and restored the Hebrew `כָּרַת` wordplay (`covenanted … cut off`, echoing `6:16`) → “‘No man of yours will be cut off from ruling in Israel.’”

### Clean-Room Originality, Poetic Cadence & 3-Tier Register Polish (`17` verses)
- **`5:9` (`ODV`):** Differentiated from `OLV` (was Jaccard `0.79`) and smoothed closing clause → `“…their tips could be seen from the ark right outside the inner sanctuary, though not from farther out; and they are still there today.”`
- **`5:13` (`OLV` & `ODV`):** Rewrote `OLV` from scratch to break near-verbatim ESV echo (*“it was the duty of the trumpeters…”*) → `“trumpeters and singers joined as one, lifting a single voice in praise and thanksgiving to Yahweh; and as the sound rose with trumpets, cymbals, and other instruments of song, praising Yahweh, ‘For he is good, for his steadfast love endures forever,’ the house—the house of Yahweh—was filled with a cloud,”` Polished `ODV` cadence cleanly (`performed as one… music swelled… lasts forever`), keeping all `3` `Yahweh` tokens and prose inline format.
- **`5:14` (`OLV`):** Broke verbatim ESV echo → `“so that the priests were unable to stand and minister because of the cloud, for the glory of Yahweh filled the house of God.”`
- **`6:1` (`OLV` & `ODV`, poetry `2` lines):** Tightened `OLV` (“Yahweh said that he would dwell in thick darkness.”) and enriched `ODV` (*proclaimed / a dense cloud of darkness*), keeping exact `[2,2,2]` lineation.
- **`6:5` (`OLV` & `ODV`):** Broke ESV echo in `OLV` (`From the day I brought… where my name would remain`) and tightened `ODV` (`Ever since I brought my people out of Egypt, I never chose a single city from any of Israel’s tribes as the site for a temple bearing my name, nor did I choose anyone to lead my people Israel.`).
- **`6:6` (`OLV` & `ODV`):** Differentiated `OLV` (`Yet I have chosen Jerusalem for my name to dwell there…`) and `ODV` (`Instead, I chose Jerusalem to bear my name, and I chose David to reign over my people Israel.’`).
- **`6:7` (`OLV`):** Broke verbatim ESV echo → `“Now it rested in the heart of my father David to build a house for the name of Yahweh, the God of Israel.”`
- **`6:21` (`ODV`):** Separated from `OLV` (was `0.88`) → `“Pay attention to the urgent pleas of your servant and your people Israel whenever they pray facing this place. Listen from your home in heaven; hear them, and forgive.”`
- **`6:24` (`ODV`):** Separated from `OLV` (was `0.87`) → `“When your people Israel suffer defeat at an enemy’s hands because of their sin against you—if they turn back, honor your name, and pray to you for mercy in this temple,”`
- **`6:25` (`ODV`):** Separated from `OLV` (was `0.79`) → `“then listen from heaven, forgive their sin, and restore your people Israel to the land you gave them and their ancestors.”`
- **`6:26` (`ODV`):** Separated from `OLV` (was `0.85`; Pass 2A `exegetical_note` untouched) → `“When the skies stay closed and no rain falls because they have sinned against you—if they pray facing this place, honor your name, and turn back from their sin under your discipline,”`
- **`6:39` (`ODV`):** Separated from `OLV` (was `0.83`) → `“then listen from heaven where you dwell to their prayer and desperate pleas. Defend their cause, and forgive your people for sinning against you.”`
- **`6:41` (`OLV` & `ODV`, poetry `4` lines):** Polished `OLV` line 4 (`take joy in goodness`) and crafted vivid fresh `ODV` (was `0.79` similarity) preserving all `4` lines and both `Yahweh` tokens.
- **`6:42` (`OLV` & `ODV`, poetry `2` lines):** Broke verbatim ESV echo in `OLV` (`do not turn back the face… steadfast love shown to your servant David`) and tightened `ODV` (`pledged to your servant David`), preserving `[2,2,2]` lineation and `steadfast love`.
- **`7:1` (`OLV` & `ODV`):** Separated nearly identical tiers (was `0.87`), restoring `house` in `OLV` (`When Solomon had finished praying, fire descended… filled the house.`) vs. `temple` in `ODV` (`As soon as Solomon finished his prayer, fire came down… filled the temple.`).
- **`7:12` (`ODV`):** Separated from `OLV` (was `0.82`) → “That night Yahweh appeared to Solomon and told him, ‘I have heard your prayer, and I have chosen this place as my temple of sacrifice.’”
- **`7:14` (`OLV` & `ODV`):** Re-crafted dignified, original cadence free of verbatim NIV/ESV phrasing while strictly preserving the fourfold repentance sequence (*humble themselves, pray, seek my face, turn back from their evil/wicked ways*) and threefold divine promise (*hear/listen from heaven, forgive their sin, heal their land*), highlighting `וַאֲנִי` (`then I myself`) in `OLV`.

---

## 3. Notes & Handoff
- `ch_05.json`, `ch_06.json`, and `ch_07.json` retain `auditor_model: ""` and are ready for Pass 3 final verification.
- No files outside `translations\ot\2CH\ch_05..07.json` and this report were modified.
