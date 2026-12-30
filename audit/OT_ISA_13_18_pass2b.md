# Pass 2B Literary & Clean-Room Audit Report — Isaiah (`ISA`) 13–18

- **Scope:** `ISA 13:1–18:7` (`6` chapters, `98` verses, `1,249` WLC/OSHB tokens)
- **Role:** Pass 2B Literary / Clean-Room Auditor
- **Governance:** `CHARTER.md` v2.0, `data/ot/ISA/brief_ISA.md`, `data/ot/glossary_major_prophets.json`
- **`auditor_model`:** `""` (left blank intentionally for Pass 3)
- **Total Changes Applied:** **`89` field replacements** across **`87` unique verses** (`87` `OLV`, `1` `ODV` [`14:14`], `1` pericope heading [`ISA-14-P3`]). Zero Pass 2A `exegetical_note` fixes altered; zero `OAV` structural locks altered.

---

## 1. Automated Gate & Hard-Lock Verification

| Gate | Expected | Result | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter("ISA", ch, src, tr)` (`13..18`) | `([], [])` × 6 | `([], [])` × 6 | **PASS** |
| `verify_major_prophets.py` non-auditor issues (`ISA 13–18`) | `0` | `0` (only expected `missing auditor_model` × 6) | **PASS** |
| `auditor_model` | `""` | `""` × 6 | **PASS** |
| Prose vs. Poetry split | `2` prose (`13:1, 14:28`), `96` poetic | `2` prose (`0` `\n`), `96` poetic (100% `\n` parity) | **PASS** |
| `H3068` parity (`יְהוָה`) | `22` across src / OAV / OLV / ODV; `0` `LORD` | `22 / 22 / 22 / 22`; `0` `LORD` | **PASS** |
| `17:7` `Holy One of Israel` | Present across all 3 tiers | Verified (`OAV`/`OLV`/`ODV`) | **PASS** |
| `14:9, 14:11, 14:15` `Sheol` (`H7585`) | Present across all 3 tiers | Verified (`OAV`/`OLV`/`ODV`) | **PASS** |
| `14:12` *Lucifer* ban (main text & heading) | `0` | `0` (*Shining One, son of the Dawn* / *son of Dawn*) | **PASS** |
| `3/3` Ketiv/Qere notes | `13:16, 16:3, 18:4` | All `3/3` preserved intact (`תשגלנה`/`תִּשָּׁכַבְנָה`, `הביאו`/`הָבִיאִי`, `אשקוטה`/`אֶשְׁקֳטָה`) | **PASS** |
| All `8` Pass 2A BDB/morph notes | `13:8, 14:3, 14:10, 15:5, 16:4, 17:10, 17:11, 18:6` | All `8/8` preserved intact | **PASS** |
| ASCII quotes / curly quote balance | `0` ASCII, 100% balanced `“ ”` | `0` ASCII, balanced in all 6 chapters & notes | **PASS** |
| `OLV`/`ODV` register bans | `0` `behold`, `0` `shall`, `0` contractions, `0` `[...]` | `0` / `0` / `0` / `0` | **PASS** |
| Hygiene & meta-language | `0` doubled words, `0` stray `*`/`_`, `0` meta terms | `0` / `0` / `0` | **PASS** |
| Word ratio bounds | `[0.85, 4.20]` | **`[1.25, 3.33]`** (`16:13 oav` – `13:12 olv`) | **PASS** |

---

## 2. Spotlight Clean-Room De-Echoes & Prophetic Craft Highlights

All six priority echo zones were systematically rewritten in `OLV` (plus `14:14` `ODV` and `ISA-14-P3` heading) while preserving glossary locks (`H2617` *steadfast love* and `H6664` *righteousness* in `16:5`; `H7605` *remnant* in `14:22, 14:30, 15:9, 16:14, 17:3`; `H4853` *oracle*; `H3068+H6635` *Yahweh of hosts*):

- **`ISA 13:6–13` (Day of Yahweh):** Shattered near-verbatim ESV/NRSV cadences across `13:6` (*“Howl aloud—the day of Yahweh stands near! / Like ruin from the Almighty it sweeps in”*), `13:7` (*“every hand will drop slack, / and every mortal heart will dissolve”*), `13:8` (*“spasms and birth-throes seize them… neighbor stares speechless at neighbor, / their faces burning like flame”*), `13:9` (*“Look—the day of Yahweh advances, / merciless, blazing with rage and burning anger”*), `13:10` (*“withhold their glow… blacken the moment it rises… cast no radiance”*), `13:11` (*“silence the arrogance of the proud / and cast down the swagger of tyrants”*), `13:12`, and `13:13` (*“set the heavens shuddering, / and the earth will reel from its place”*).
- **`ISA 14:4–15` (Taunt Song & *Hêlēl*):** De-echoed verbatim ESV/NIV phrasing in `14:4` (*“How silent the taskmaster lies! / How his insolent rage has ended!”*), `14:5–6`, `14:7` (*“lies calm and still; / they erupt into ringing song”*), `14:8`, `14:9` (*“Sheol below quakes with excitement”*), `14:10` (*“matched to our measure”*, echoing `מָשַׁל`/`מָשָׁל` wordplay), `14:11` (*“Down to Sheol plunges all your splendor… maggots form the pallet under you, / and worms your woven shroud”*), **`14:12`** (*“How you have plunged out of the sky, / O Shining One, son of the Dawn! / Hewn down flat to the earth, / you who brought nations to their knees!”* — also updated `ISA-14-P3` title from *Day Star* to *Shining One*), `14:13`, **`14:14`** (`OLV`: *“rise upon the ridges of the clouds; / I will rank myself like the Most High”*; `ODV`: *“climb high above the clouds; / I will stand as equal to the Most High”*), and `14:15` (*“down into Sheol you go, / into the deepest hollows of the Pit!”*).
- **`ISA 14:24–27` (Yahweh’s Unstoppable Purpose):** Unified the `יָעַץ`/`עֵצָה` motif without ESV verbatim echo: *“as I designed it, so it comes about; / and as I purposed it, so it holds firm”* (`14:24`), *“shatter Assyria within my own land”* (`14:25`), *“Such is the purpose decreed over all the earth; / such is the hand extended over every nation”* (`14:26`), *“When Yahweh of hosts sets his purpose, who can undo it? / His hand stands extended—who can force it back?”* (`14:27`).
- **`ISA 15:1–5` (Moab Lament):** Freshened every line with crisp elegiac movement (*“ravaged and silenced”* in `15:1`, *“every scalp is shaved bare”* in `15:2`, *“collapsing in tears”* in `15:3`, *“armed soldiers howl in panic; / his very soul quivers inside him”* in `15:4`, *“My heart aches aloud for Moab; / her refugees bolt to Zoar…”* in `15:5`).
- **`ISA 16:1–5` (Refuge & Davidic Throne):** De-echoed `16:1–4` (*“Offer counsel; decide our case! / Throw your shadow dark as night right through high noon”*; *“shield them out of reach of the ravager”*) and `16:5` while keeping glossary locks *steadfast love*, *faithfulness*, and *righteousness* (*“then a throne will stand grounded in steadfast love, / and in David’s tent one will sit on it in faithfulness— / a judge who pursues justice / and acts promptly in righteousness”*).
- **`ISA 17:12–14` (Roaring Nations Rebuked):** Shattered ESV’s rhythmic template with surging storm-cadence (*“Woe to the surge of many peoples— / they rumble like crashing seas! / And the boom of nations— / they crash like surging, mighty waters!”*; *“scattered like hilltop chaff in a gale, / like dust-whirls spun across a tempest”*; *“At dusk—sudden panic! / Before daybreak—not a trace remains!”*).

---

## 3. Itemized Edit Ledger (`89` Replacements)

| Chapter | Field Replacements | Edited Verses / Headings | Notable De-Echo / Craft Fixes |
|---|---:|---|---|
| **`ISA 13`** | `20` | `OLV`: `13:2, 4–22` | `13:2` *windswept summit*; `13:6–13` full Day-of-Yahweh de-echo; `13:14–22` *startled gazelle*, *trade calls across her strongholds* |
| **`ISA 14`** | `30` | Title `ISA-14-P3`; `OLV`: `14:1–2, 4–19, 22–27, 29–32`; `ODV`: `14:14` | `14:1` *cleave* → *cling*; `14:4–15` taunt & `14:12` *Shining One, son of the Dawn* de-echo; `14:24–27` unified *purpose/extended hand*; `14:29–32` Philistia de-echo |
| **`ISA 15`** | `9` | `OLV`: `15:1–9` | Complete clean-room pass across Moab elegy; `15:1` *ravaged and silenced*; `15:5` *cry of shattering*; `15:9` preserves Dimon/*dām* cadence & *remnant* |
| **`ISA 16`** | `11` | `OLV`: `16:1–7, 10–12, 14` | `16:1–5` sanctuary & Davidic throne de-echo (glossary locks intact); `16:12` retains cultic *appears* (`נִרְאָה`); `16:14` *weight of glory* |
| **`ISA 17`** | `12` | `OLV`: `17:1–7, 10–14` | `17:1–6` Damascus/Ephraim/olive gleanings; `17:7` retains *Holy One of Israel*; `17:12–14` cosmic-waters rebuke de-echo |
| **`ISA 18`** | `7` | `OLV`: `18:1–7` | `18:2`/`18:7` harmonized Cush epithets; `18:4` retains *harvest heat* (`חֹם קָצִיר`); `18:6` de-echoes ESV *summer/winter upon them* while keeping `עָלָיו` (*on them*) |
| **Total** | **`89`** | **`87` unique vv + `1` title** | **Ready for Pass 3 Final Sign-Off** |
