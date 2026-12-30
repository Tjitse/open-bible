# Pass 2B Audit Report — Ezekiel (`EZK`) Chapters 1–4

> **Scope:** Literary craft, clean-room de-echoing (against KJV, ESV, NIV, NASB, NRSV, CSB, BSB), visionary prose cadence, tier separation, leitmotif consistency, and typography/hygiene audit on `translations/ot/EZK/ch_01.json`–`ch_04.json` (`82` prose verses, `0` poetic).
> **Governance:** `auditor_model` intentionally preserved as `""` on all four chapters (reserved for Pass 3). All `14` Pass 2A fixes verified intact (`15/15` anchor substrings). No files modified outside `ch_01.json`–`ch_04.json` and this report.

---

## 1. Quantitative & Hygiene Verification Summary

| Check | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / Verses | `4` ch / `82` vv (`28 + 10 + 27 + 17`) | `4` ch / `82` vv | PASS |
| Poetry / Prose & `\n` Parity | `0` poetic / `82` prose; exact `\n` parity | `0` poetic / `82` prose; `0` parity errors | PASS |
| Divine Names (`H3068` / `H3069`) | `13/13/13` (`0` `LORD`) | `OAV YHWH=13`, `OLV Yahweh=13`, `ODV Yahweh=13`, `0` `LORD` | PASS |
| Compound `אֲדֹנָי יְהוִה` (`2:4; 3:11, 27; 4:14`) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `4/4` exact across all 3 tiers | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `12/12` `son of man` (no capital `M`) / `mortal` | `OAV=12`, `OLV=12`, `ODV mortal=12` (`0` `Son of Man`) | PASS |
| Pass 2A Fixes Intact | All `14` itemized edits preserved | `15/15` anchor substrings verified intact | PASS |
| Clean-Room Flagged Echoes | `0` classic 4+ word verbatim stock echoes | `0` in `OLV`; `1` idiomatic phrase (`3:3` `ODV` *tasted as sweet as honey*) + `1` literal `OAV` gloss (`4:15` *human dung*) | PASS |
| Word Ratios (`0.85–4.20`) | All `246` tier strings in range | `0` out-of-range | PASS |
| Typography & Hygiene | `0` ASCII quotes, balanced curly quotes, `0` `[...]`/contractions/archaicisms in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` meta-language, NFC Greek, `0` bare OXIA, `0` stray `.` after `;`/`·` | `0` errors (`thither` removed from `OAV 1:20`; `behold` retained in `OAV` matching `JER` convention) | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch_01`–`ch_04` | PASS |

---

## 2. Leitmotif & Glossary Consistency Locks Applied

- **`עַיִן` (`H5869`, visionary luster — `1:4, 7, 16, 22, 27`):** Unified in `OLV` as **`gleam`** across all 5 occurrences (eliminating `sheen of gleaming` at `1:4, 27` and restoring missing `gleam` at `1:22`).
- **`נֹגַהּ` (`H5051`, radiance — `1:4, 13, 27, 28`):** Unified in `OLV` as **`brilliance`**.
- **`חַשְׁמַל` (`H2830` — `1:4, 27`):** `OAV` `electrum [glowing-amber]` / `OLV` `electrum` / `ODV` `glowing amber-gold` (avoiding ESV *gleaming metal*).
- **`נְהַר־כְּבָר` (`1:1, 3; 3:15, 23`):** Unified as **`the Chebar River`** (`OLV`, breaking KJV/NASB *by the river Chebar*) and **`the Chebar Canal`** (`ODV`).
- **`בֵּית [הַ]מֶּרִי` / `מְרִי` (`2:5, 6, 7, 8; 3:9, 26, 27`):** Unified in `OLV` as **`house of rebellion`** (and `2:7` **`rebellion itself`**), preserving the Hebrew concrete noun `מְרִי` and breaking the stock KJV/ESV/NIV *rebellious house*. `ODV` uses **`rebellious people`**.
- **`אִם־יִשְׁמְעוּ וְאִם־יֶחְדָּלוּ` (`2:5, 7; 3:11, 27`):** Tightened in `OLV` to **`listen or refuse`** (`3:27`: *Whoever listens, let him listen; whoever refuses, let him refuse*).
- **`כְּבוֹד־יְהוָה` (`1:28; 3:12, 23`):** Preserved faithfully (`Yahweh’s glory` / `the glory of Yahweh`) while breaking ESV/KJV syntax at `1:28`.
- **`יַד־יְהוָה` (`1:3; 3:14, 22`):** Sharp prophetic-seizure rendering across tiers (`1:3` `ODV` updated from gentle *rested* to *took hold of him*; `3:14` `OLV` restores `חזק` wordplay: *lay strong upon me*).
- **`צֹפֶה` / `זָהַר II` (`3:17–21`):** `OLV` locks **`watchman`** (*stationed you as a watchman over the house of Israel*) and `ODV` uses glossary alternative **`lookout`**; `3:18, 20` replace verbatim KJV/ESV *his blood I will require at your hand* with **`his blood I will demand from your hand`**.
- **`עָוֺן` (`H5771` — `3:18, 19; 4:4, 5, 6, 17`):** Preserved as **`iniquity`** in `OAV`/`OLV` (never flattened to ESV *punishment*) and **`guilt`** in `ODV`.
- **`שְׂפָתַיִם / לָשׁוֹן` (`3:5–6`) & `חָזָק` (`3:7–9`):** Unified `3:5–6` `OLV` as **`unfathomable speech and heavy tongue`**; preserved `hard` across `3:7–9` for Ezekiel’s name-pun (`יְחֶזְקֵאל`).
- **`גֶּלְלֵי צֵאַת הָאָדָם` / `צְפִיעֵי הַבָּקָר` (`4:12, 15`):** `OLV` distinguishes **`clods of human excrement`** (`4:12`) and **`human excrement`** (`4:15`) from **`cattle dung`** (`4:15`).

---

## 3. Summary of Surgical Edits (`82` Verses Reviewed & Polished)

- **`ch_01.json` (`28` edit blocks: `1:1–28`):**
  - `1:20` (`OAV`): Replaced archaic `thither` → `there`.
  - `1:1–28` (`OLV`): Systematic clean-room de-echoing of dense ESV/KJV parallels across the entire *Merkavah* vision, notably `1:1` (*the heavens opened* / *Chebar River*), `1:2` (*King Jehoiachin’s exile*), `1:3` (*came surely*, *land of Chaldea*), `1:4` (*gale-force wind*, *gleam of electrum*, *brilliance*), `1:5` (full ESV break: *out of its center emerged… Their appearance was like this*), `1:7–15` (removed verbatim ESV clusters, restored `לְאַרְבַּעַת פָּנָיו` at `1:15`), `1:16` (*wheel nested inside another*), `1:17–25` (full ESV break, restored `עֵין` = `gleam` at `1:22`, synced `veil` at `1:11, 23` and `let their wings drop` at `1:24–25`), `1:26` (removed ESV-interpolated *seated*), `1:27` (unified `gleam` + `brilliance`), and `1:28` (broke 8-word verbatim *appearance of the likeness of the glory of* → *That was what the likeness of Yahweh’s glory looked like… I fell facedown, and I heard a voice speaking*).
  - `1:1, 2, 3, 5, 16, 28` (`ODV`): De-echoed opening date lines, `1:3` (*took hold of him*), `1:5` (*Here is how they looked:*), `1:16` (*two wheels crossing inside each other*), and `1:28` (*That was what the likeness of Yahweh’s glory looked like*).
- **`ch_02.json` (`10` edit blocks: `2:1–10`):**
  - `2:1–10` (`OLV`): De-echoed ESV/KJV wording throughout; locked `house of rebellion` (`2:5, 6, 8`), `rebellion itself` (`2:7`), `selfsame day` (`2:3`), `defiant of face` (`2:4`), `listen or refuse` (`2:5, 7`), `do not be shaken by their faces` (`2:6`), and **`dirges, groaning, and woe`** (`2:10`, matching glossary `קִינָה` and Hebrew `הֶגֶה`).
  - `2:2–3` (`ODV`): Polished `2:2` (*filled me and brought me to my feet… addressing me*) and `2:3` (*all the way down to this day*).
- **`ch_03.json` (`27` edit blocks: `3:1–27`):**
  - `3:1–27` (`OLV`): De-echoed ESV/KJV lines across the scroll, stubbornness, watchman, and muteness units—notably `3:3` (*sweet like honey in my mouth*), `3:5–6` (*unfathomable speech and heavy tongue*), `3:7–9` (`hard` pun + `house of rebellion`), `3:12` (*thunderous rumbling voice*, retaining liturgical *Blessed be the glory of Yahweh from his place!*), `3:14` (*lay strong upon me*), `3:15` (preserved Qere doublet + *Chebar River*), `3:17` (*stationed you as a watchman over the house of Israel*), `3:18, 20` (*his blood I will demand from your hand*; `wicked course`), `3:19, 21` (*rescued your own life*), `3:22–25` (*Chebar River*, synced Spirit formula with `2:2`), `3:26–27` (*fasten your tongue*, *a reprover*, `house of rebellion`).
  - `3:17` (`ODV`): Switched to glossary `lookout` (*set you up as a lookout for the house of Israel*) for sharper tier differentiation.
- **`ch_04.json` (`17` edit blocks: `4:1–17`):**
  - `4:1–17` (`OLV`): De-echoed all four sign-act paragraphs from ESV/KJV while keeping priestly vocabulary sharp—`4:2` (triple `siege` cadence), `4:3` (*hem it in with your siege*), `4:4–6` (preserved `iniquity`, *a day per year*), `4:7–8` (*bare arm exposed*, *roll from one side to the other*), `4:9–11` (*set intervals from one day to the next*), `4:12` (*flat barley cake… clods of human excrement*), `4:13` (*unclean bread… where I banish them*), `4:14` (*foul sacrificial flesh ever entered my mouth*), `4:15` (*cattle dung in place of human excrement*), `4:16` (*staff of bread… dread… horror*), and `4:17` (removed ESV-added *look at*, restored *each and his brother will stand appalled, rotting away in their iniquity*).

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch 1–4`):**
  - `EZK ch 01 | auditor_model='' | result=([], [])`
  - `EZK ch 02 | auditor_model='' | result=([], [])`
  - `EZK ch 03 | auditor_model='' | result=([], [])`
  - `EZK ch 04 | auditor_model='' | result=([], [])`
- **`pipeline/verify_major_prophets.py EZK` (filtered to `ch 1..4`):**
  - `[ERR] EZK 1: missing auditor_model` *(expected)*
  - `[ERR] EZK 2: missing auditor_model` *(expected)*
  - `[ERR] EZK 3: missing auditor_model` *(expected)*
  - `[ERR] EZK 4: missing auditor_model` *(expected)*
  - **`0` other errors, `0` warnings.**
- **Custom Pass 2B Hygiene & Pass 2A Lock Suite:**
  - `Verses: 82 (poetic=0, prose=82)`
  - `Pass 2A substrings verified: 15/15`
  - `YHWH/Yahweh: OAV=13, OLV=13, ODV=13`
  - `Compounds H136+H3069: Lord YHWH=4, Lord Yahweh=4, Sovereign Yahweh=4`
  - `son of man / mortal: OAV=12, OLV=12, ODV mortal=12` (`0` `Son of Man`)
  - `Hygiene errors: 0`
