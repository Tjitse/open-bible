# Pass 2B Audit Report — Ezekiel (`EZK`) 29–32

- **Scope:** `EZK` chapters 29–32 (`97` verses, `1,479` WLC/OSHB tokens; `29` poetic [`32:2–15, 18–32`], `68` prose)
- **Files Audited & Edited:** `translations/ot/EZK/ch_29.json` – `ch_32.json`
- **Status:** **PASS — `89` surgical tier edits applied across `75` verses (`75` `OLV`, `14` `ODV`; `0` `OAV`, `0` `exegetical_note` touched)**
- **`auditor_model`:** Preserved as `""` on all 4 chapters (stamped only in Pass 3)
- **Pass 2A Locks Preserved:** All `5` Pass 2A `exegetical_note` edits (`30:5, 31:3, 31:8, 32:5, 32:27`) verified intact verbatim.

---

## 1. Hard Locks, Hygiene & Clean-Room Verification Summary

| Gate / Metric | Required | Verified | Status |
|---|---|---|---|
| Verses / Poetry / Prose | `97` vv (`29` poetic / `68` prose) | `97` vv (`29` poetic [`32:2–15, 18–32`] / `68` prose) | PASS |
| Line-break (`\n`) Parity | 100% across `OAV`/`OLV`/`ODV` | `97/97` exact (caught & fixed `EZK 32:22` `OLV` 3→4 lines) | PASS |
| `H3068` / `H3069` Tetragrammaton | `39/39/39` (`0` `LORD`) | `39/39/39` (`0` `LORD`, `0` `Lord GOD`) | PASS |
| `H136+H3069` Compounds | `21/21/21` | `21` `Lord YHWH` / `21` `Lord Yahweh` / `21` `Sovereign Yahweh` | PASS |
| `H7585` (`שְׁאוֹל` / `Sheol`) | `5/5` (`31:15, 16, 17; 32:21, 27`) | `5/5/5` across `OAV`/`OLV`/`ODV` | PASS |
| `בֶּן־אָדָם` vs. `בְּנֵי אָדָם` | `7×` sg. + `1×` pl. (`31:14`) | Preserved (`Son of man` / `Mortal` vs. `children of humanity`) | PASS |
| Masoretic *Ketiv/Qere* | `6/6` (`29:4, 7; 30:16; 31:5; 32:31, 32`) | Qere followed across all tiers; `exegetical_note` untouched | PASS |
| Classic Echo Spot-Check (`OLV`/`ODV`) | `0` verbatim 4+ word familiar echoes | **`0` hits** across 49 classic KJV/ESV/NIV/NASB/CSB/BSB phrases | PASS |
| Typography & Register | `0` ASCII quotes, balanced curly quotes, `0` archaic/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words/markdown/meta, NFC Greek, `0` bare OXIA, `0` stray `.` after `;`/`·` | **`0` hygiene issues** | PASS |
| Pass 2A `exegetical_note` Fixes | `5/5` intact (`30:5, 31:3, 31:8, 32:5, 32:27`) | **`5/5` verified intact** | PASS |

---

## 2. Itemized Summary of Surgical Edits (`89` Fields / `75` Verses)

### Chapter 29 (`17` verses — `17` `OLV`, `6` `ODV` = `23` edits)
- **`29:3` (`OLV`/`ODV`):** Broke verbatim ESV 9-word echo (`“My Nile is my own; I made it for myself!”`) → `OLV` `the great dragon sprawled amid his Nile streams… “Mine is my Nile, and I fashioned it for myself!”`; `ODV` `“The Nile belongs to me—I am the one who made it!”` (honors emphatic `וַאֲנִי`).
- **`29:4` (`OLV`):** Broke `“I will put hooks in your jaws”` → `I will set hooks into your jaws and fasten the fish of your Nile streams to your scales…`.
- **`29:5` (`OLV`):** Broke 3 multi-word echoes (`you and all the fish of your streams`, `fall upon the open field`, `birds of the sky I have given you`) and removed interpretive gloss `for burial` from `OLV`.
- **`29:6` (`OLV`):** Broke verbatim 9-word echo (`a staff of reed to the house of Israel`) → `a walking staff of reed for the house of Israel`.
- **`29:8` (`OLV`):** Tightened cadence (`against you, cutting off from you both human and beast`).
- **`29:9` (`OLV`/`ODV`):** Harmonized Pharaoh’s reprise without `-nî` suffix (`“The Nile belongs to me, and I fashioned it!”` / `“This Nile belongs to me—I am the one who made it!”`), breaking ESV verbatim match.
- **`29:10` (`OLV`):** Broke 14-word near-match (`make the land of Egypt an utter waste and desolation, from Migdol to Syene`) → `reduce Egypt’s land to desolate ruins and wasteland, stretching from Migdol to Syene, clear to the border of Cush`.
- **`29:11` (`OLV`):** Chiastic break (`No human foot will cross it, and no foot of any beast will tread across it; for forty years it will remain uninhabited`).
- **`29:12` (`OLV`/`ODV`):** Broke 12-word ESV/NIV echo (`scatter the Egyptians among the nations and disperse them`); locked exact recurring couplet across `29:12; 30:23; 30:26`: `OLV` `disperse… and winnow them across the lands` (honors `זָרָה`), `ODV` `drive the Egyptians out among the nations, scattering them across foreign lands`.
- **`29:13` (`OLV`/`ODV`):** Broke 17-word verbatim ESV echo (`At the end of forty years I will gather the Egyptians from the peoples among whom they were scattered`).
- **`29:14` (`OLV`/`ODV`):** Broke 25-word ESV echo (`restore the fortunes of Egypt and bring them back to the land of Pathros, the land of their origin`).
- **`29:15` (`OLV`/`ODV`):** Broke 16-word ESV echo (`make them so small that they will never again rule over the nations`), keeping glossary term `dominion` (`רָדָה`) in `OLV`.
- **`29:16` (`OLV`):** Tightened to MT `בִּפְנוֹתָם אַחֲרֵיהֶם` (`prop of trust… calling their iniquity back to mind whenever they turn after Egypt`).
- **`29:18` (`OLV`):** Broke NIV phrasing (`every head was worn bald and every shoulder stripped raw`).
- **`29:19–20` (`OLV`):** Broke ESV echoes (`haul off her wealth, strip her spoil, and pillage her plunder`; `For the toil he expended against her, I have granted him Egypt’s land as his due, because they labored on my behalf`).
- **`29:21` (`OLV`):** Broke 12-word ESV echo (`On that day I will cause a horn to sprout for the house of Israel`) → `When that day arrives, I will make a horn spring forth for the house of Israel, and I will give you an open mouth in their midst`.

### Chapter 30 (`20` verses — `20` `OLV`, `5` `ODV` = `25` edits)
- **`30:2` (`OLV`/`ODV`):** Broke `“Wail, ‘Alas for the day!’”` → `OLV` `Howl, “Alas, the day!”`; `ODV` `Wail aloud, “Alas, what a day!”`.
- **`30:3` (`OLV`/`ODV`):** Broke 19-word verbatim ESV match (`For the day is near… day of clouds, a time of doom for the nations`) → `OLV` `For a day draws close—Yahweh’s own day draws close! A day draped in cloud, the appointed hour of the nations it will be` (restores MT singular `עָנָן` and removes unattested `doom`).
- **`30:4` (`OLV`):** Sharpened `חַלְחָלָה` (`convulsive anguish`) and broke echoes (`when the slain fall in Egypt`, `foundations will be torn down`).
- **`30:6` (`OLV`):** Broke 10-word ESV match (`from Migdol to Syene they will fall within her by the sword`) and echoed `יָרַד` (`sink low`).
- **`30:7` (`OLV`):** Harmonized verbatim with `29:12` (`lie desolate amid desolated lands… sit amid ruined cities`).
- **`30:9` (`OLV`):** Removed unattested `doom` (`on Egypt’s day`) and echoed `30:4`’s `convulsive anguish`.
- **`30:10–11` (`OLV`):** Broke 14-word (`30:10`) and 23-word (`30:11`) ESV echoes while preserving `most ruthless among the nations` (`עָרִיצֵי גוֹיִם`).
- **`30:12–16, 18` (`OLV`):** Broke echoes on selling the land (`30:12`), native prince (`30:13`), Thebes judgment (`30:14`), Pelusium/Thebes (`30:15`: 12-word echo broken), fire in Egypt (`30:16`), and Tahpanhes (`30:18`: preserved `daughter-towns` for `בְּנוֹתֶיהָ`).
- **`30:21–22` (`OLV`):** Captured rare `חִתּוּל` (`splint-wrap`, `30:21`) and broke arm-breaking echoes (`30:22`).
- **`30:23, 26` (`OLV`/`ODV`):** Synchronized exact exile couplet with `29:12`.
- **`30:24` (`OLV`/`ODV`):** Broke 25-word ESV echo in `OLV` (`brace the arms of Babylon’s king… dying soldier`) and remaining 8-word echo in `ODV` (`I will give strength to the arms of the king of Babylon`).
- **`30:25` (`OLV`):** Broke 21-word ESV echo while retaining Mosaic gesture (`extends it out against Egypt’s land`, `נָטָה`).

### Chapter 31 (`12` verses — `12` `OLV`, `1` `ODV` = `13` edits)
- **`31:4–9` (`OLV`):** De-echoed the cosmic cedar of Lebanon while elevating prose cadence: `31:4` (`Waters swelled it high; the deep raised its trunk skyward`), `31:5` (K/Q plural `boughs`), `31:6` (`made their dwelling`), `31:7` (singular MT `root`, broke 11-word echo), `31:8` (broke 10-word verbatim echo; sharpened `עָמַם II` to `dim its splendor`), `31:9` (`lush crown of branches`).
- **`31:12` (`OLV`):** Broke ESV echo while keeping `most ruthless among the nations` (`עָרִיצֵי גוֹיִם`).
- **`31:14` (`OLV`):** Tightened `every tree that drinks water`; preserved plural `children of humanity` (`בְּנֵי אָדָם`) and `with those who go down to the Pit`.
- **`31:15` (`OLV`/`ODV`):** Broke 10-word ESV echo (`On the day it went down to Sheol, I caused mourning`) → `OLV` `plunged down to Sheol, I called forth mourning`; `ODV` `sank down to Sheol` (clean tier separation; `Sheol` locked).
- **`31:16` (`OLV`):** Broke 14-word ESV echo while preserving `Sheol`, `with those who go down to the Pit`, and grim `found comfort` (`נָחַם`, echoed at `32:31`).
- **`31:17–18` (`OLV`):** Tightened `31:17` (`descended with it to Sheol`) and broke 10-word closing echo in `31:18` (`Such is Pharaoh with all his multitude`).

### Chapter 32 (`26` verses — `26` `OLV`, `2` `ODV` = `28` edits)
- **`32:2` (`OLV`):** De-echoed the crocodile/sea-monster opening (`You deemed yourself a young lion among nations, / yet you are a dragon amidst the seas; / you broke loose through your rivers, / muddying the waters with your feet, / and trampling their streams foul!`); kept `lamentation` to lock inclusio with `32:16`.
- **`32:3–4, 6` (`OLV`):** Broke 8-word echo (`haul you up in my dragnet` → `hoist you up inside my dragnet`), sharpened `32:4` (`abandon… seat… glut`), and tightened `32:6` to MT `מִמֶּךָּ` (`run full with you`).
- **`32:7` (`OLV`/`ODV`):** Broke 15-word ESV match (`cover the sun with a cloud, and the moon will not give its light`) → `OLV` `shroud the heavens… veil the sun, / and the moon will withhold its gleam`; `ODV` `blot out the skies… shroud the sun`.
- **`32:8–10, 12–13, 15` (`OLV`):** Elevated apocalyptic *qînāh* cadence across the un-creation dirge: `32:8` (`bright light-bearer`, `lay darkness across your land`), `32:9` (`grieve`, `shattering`), `32:10` (broke 19-word ESV echo), `32:12` (`her entire multitude will be wiped out`), `32:13` (restored eerie doubled `muddy` for `תִדְלָחֵם`), `32:15` (broke 10-word echo).
- **`32:16` (`OLV`):** Broke 22-word ESV echo while keeping the solemn threefold toll of `קִינֵן` (`intone it`).
- **`32:19` (`OLV`):** Broke 16-word verbatim ESV match (`Whom do you surpass in beauty? Go down and be laid to rest with the uncircumcised!`) into brutal 2+3 *qînāh*: `Than whom are you fairer? / Go down—be laid among the uncircumcised!`.
- **`32:20` (`OLV`/`ODV`):** Restored tier register consistency (`OLV` `multitudes`, `ODV` `hordes`).
- **`32:21` (`OLV`):** Broke 12-word verbatim ESV speech echo while preserving `Sheol` (`From deep within Sheol the warrior chiefs / will address him along with his allies: / ‘Down they have gone; motionless they lie— / the uncircumcised, felled by the sword!’`).
- **`32:22–26, 29–30` (`OLV`):** Crafted hypnotic underworld roll-call litany opening on `There lies / There lie` (`שָׁם`), exact 4-line parity restored at **`32:22`** (`slain are they all, / struck down by the sword,`), uniform **`cast [their] terror across the land of the living`** refrain (`חִתִּית`, breaking 7× ESV/NIV/NASB `spread terror in the land of the living`), and uniform **`bear their shame with those who go down to the Pit`** (`32:24, 25, 30`).
- **`32:27` (`OLV`):** Broke 16-word ESV echo while strictly preserving `Sheol`, `weapons of war`, `heads`, `iniquities`, and `bones`.
- **`32:28` (`OLV`):** Fronted `You too, among the uncircumcised` (`וְאַתָּה`).
- **`32:31` (`OLV`):** Rendered `Pharaoh will look upon them / and find comfort over his whole multitude` (zero `behold`; harmonizes with `31:16` `found comfort`).
- **`32:32` (`OLV`):** Closed the entire OAN corpus (chs. 25–32) with the solemn refrain honoring Qere `חִתִּיתִי` (`For I have cast my terror across the land of the living`).

---

## 3. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `ch_29`: `auditor_model=''` | `errs=[]` | `warns=[]`
  - `ch_30`: `auditor_model=''` | `errs=[]` | `warns=[]`
  - `ch_31`: `auditor_model=''` | `errs=[]` | `warns=[]`
  - `ch_32`: `auditor_model=''` | `errs=[]` | `warns=[]`
- **`pipeline/verify_major_prophets.py EZK` (filtered to `EZK 29–32`):**
  - `0` errors and `0` warnings except the **4 expected** `missing auditor_model` notices (`EZK 29`, `EZK 30`, `EZK 31`, `EZK 32`).
- **Automated Pass 2B Hygiene & Echo Suite:**
  - `Counts: poetry=29, prose=68, vv=97, yhwh=39/39/39, comp=21/21/21, sheol=5/5/5`
  - `Hygiene issues: 0`
  - `Classic echo hits (OLV/ODV): 0`
  - `ALL 5 Pass 2A exegetical_note edits (30:5, 31:3, 31:8, 32:5, 32:27) VERIFIED INTACT!`
