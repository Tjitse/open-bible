# Pass 3 Two-Stage Blind Back-Translation Audit Report — Isaiah (`ISA`) 13–18

- **Scope:** `ISA 13–18` (`6` chapters, `98` verses, `1,249` WLC/OSHB tokens)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Applied (`ch_13.json`–`ch_18.json`):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Governance:** `CHARTER.md` v2.0, `data\ot\ISA\brief_ISA.md`, `data\ot\glossary_major_prophets.json`

## 1. Stage 1 — Blind Back-Translation Summary (Pre-Source)
All `98` verses across `analytical`, `literary`, `dynamic`, and pericope titles were read blind prior to opening WLC/OSHB source files, Swete LXX, `brief_ISA.md`, or `exegetical_note`.

Key blind flags carried into Stage 2:
- **Clean-room / OLV differentiation echoes:** `14:3` (`hard service with which you were made to serve`), `16:8` (`fields of Heshbon languish ... spread abroad and passed over the sea`), `16:9` (`weep with the weeping of Jazer ... I drench you with my tears`), `17:8` (`look to the altars, the work of their hands`), `17:9` (`fortified cities will be like the abandoned places...`).
- **Referent / narrowing / agreement checks:** `13:14` (`ODV` `every resident foreigner`), `13:22` (`its` → `her`), `14:25` (`them` → `his shoulder`), `14:30` (`he will slay`), `15:5` (`her fugitives`), `15:7` (`he` vs. `their`), `17:7` (`OLV` `its Maker` → `their eyes`), `18:2/7` (`ODV` `near and far`).
- **Locked terms & cruces verified visually:** `14:9, 11, 15` `Sheol`; `14:12` `0` *Lucifer*; `17:7` `Holy One of Israel`; `13:16, 16:3, 18:4` K/Q targets.

## 2. Stage 2 — Verified Source Check & Surgical Edits (`7` Edits Applied)

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `13:14` | `ODV` | `every resident foreigner will turn back to his own people,` | `every foreigner will turn back to his own people,` | Removes Pentateuchal `גֵּר` (*resident foreigner*) echo where MT reads `אִישׁ`; reserves *resident alien* for `14:1` (`הַגֵּר`). |
| `14:3` | `OLV` | `And in the day when Yahweh gives you rest\nfrom your sorrow and your turmoil,\nand from the hard service with which you were made to serve,` | `On the day Yahweh grants you rest\nfrom your sorrow and your torment,\nand from the grinding labor exacted from you,` | Eliminates near-verbatim RSV/ESV echo; honors Pual `עֻבַּד־בָּךְ` (*exacted from you*); preserves `3`-line parity and distinguishes from `ODV`. |
| `16:8` | `OLV` | `For the fields of Heshbon languish, and the vine of Sibmah;\nthe lords of the nations have struck down its choice tendrils,\nwhich reached to Jazer and strayed to the desert;\nits shoots spread abroad and passed over the sea.` | `Heshbon’s terraced slopes lie withered, and Sibmah’s vine as well;\nforeign rulers have battered down its prized red clusters—\nvines that once climbed to Jazer and wandered out across the steppe,\nwhose trailing branches stretched beyond the sea.` | Eliminates near-verbatim RSV/ESV echo; restores `שַׁדְמוֹת` (*terraced slopes*) and `שְׂרוּקֶּיהָ` (*prized red clusters*); preserves `4`-line parity. |
| `16:9` | `OLV` | `Therefore I weep with the weeping of Jazer\nfor the vine of Sibmah;\nI drench you with my tears, O Heshbon and Elealeh,\nfor over your summer fruit and your harvest the shout has fallen!` | `So I join in Jazer’s weeping\nover Sibmah’s ruined vine;\nmy tears drench you, Heshbon and Elealeh,\nfor the shout has dropped across your summer fruit and harvest!` | Eliminates near-verbatim RSV/ESV echo; crisp original poetic cadence; preserves `4`-line parity. |
| `17:7` | `OLV` | `In that day humankind will gaze toward its Maker,\nand their eyes will turn to the Holy One of Israel.` | `In that day humankind will gaze toward their Maker,\nand their eyes will turn to the Holy One of Israel.` | Harmonizes `its` → `their` within the bicolon while preserving `Holy One of Israel` lock and `2`-line parity. |
| `17:8` | `OLV` | `They will not look to the altars,\nthe work of their hands,\nnor will they regard what their own fingers have made—\nneither the Asherah poles nor the incense altars.` | `They will turn away from the altars\nraised by their own hands,\nand refuse to glance at what their fingers fashioned—\nneither the Asherah poles nor the incense altars.` | Eliminates near-verbatim ESV/NRSV echo; distinct from `ODV`; faithful to `לֹא יִשְׁעֶה ... לֹא יִרְאֶה`; preserves `4`-line parity. |
| `17:9` | `OLV` | `In that day their fortified cities will be\nlike the abandoned places of the wooded heights and hilltops that were deserted before the sons of Israel;\nand there will be desolation.` | `On that day their fortress cities will stand\nlike the forsaken thickets and hilltops abandoned before the sons of Israel,\nand all will fall to waste.` | Eliminates flat ESV/RSV echo and tightens line 2 poetic balance; faithful to `הַחֹרֶשׁ וְהָאָמִיר` and `בְּנֵי יִשְׂרָאֵל`; preserves `3`-line parity. |

### Verified Non-Issues (Confirmed Against WLC / OSHB / Swete LXX)
- `13:22`: `its` (`בְּאַלְמנוֹתָיו`, 3ms) → `her` (`עִתָּהּ וְיָמֶיהָ`, 3fs) faithfully tracks MT suffix shift.
- `14:4` (`מַדְהֵבָה` vs. `1QIsaᵃ` `מרהבה`) & `15:5` (`בְּרִיחֶהָ` vs. `בֹּרְחֶיהָ`): transparently flagged inline in `OAV` and documented in `exegetical_note`.
- `14:25`: `them` (`מֵעֲלֵיהֶם`) → `his shoulder` (`שִׁכְמוֹ`) faithfully preserved in `OAV` and explained in `exegetical_note`.
- `14:30`: `I` (`וְהֵמַתִּי`) → `he` (`יַהֲרֹג`) faithfully preserved and explained in `exegetical_note`.
- `15:7`: `he` (`עָשָׂה`) / `their` (`פְקֻדָּתָם`) faithfully preserved in `OAV`.
- `18:2, 7`: `מִן־הוּא וָהָלְאָה` supports both temporal (*from its beginning onward*, `OAV`/`OLV`) and spatial (*near and far*, `ODV`) readings.
- All Masoretic paragraph break citations in `exegetical_note` (`14:1, 24; 16:7; 17:4, 7, 12; 18:4`) match WLC `is_paragraph_start`.

## 3. Hard-Lock & Quantitative Certification

| Ch | Vv | Tokens | Prose / Poetry | `H3068` (`YHWH`/`Yahweh`) | `H7585` (*Sheol*) | K/Q Notes | `audit_ot_chapter` | Stamp |
|---:|---:|---:|---:|---:|---:|---:|---|---|
| `13` | `22` | `253` | `1` (`13:1`) / `21` | `5` (exact) | `0` | `1/1` (`13:16`) | `([], [])` | Exact |
| `14` | `32` | `376` | `1` (`14:28`) / `31` | `10` (exact) | `3/3` (`14:9, 11, 15`) | `0` | `([], [])` | Exact |
| `15` | `9` | `125` | `0` / `9` | `0` (exact) | `0` | `0` | `([], [])` | Exact |
| `16` | `14` | `192` | `0` / `14` | `2` (exact) | `0` | `1/1` (`16:3`) | `([], [])` | Exact |
| `17` | `14` | `179` | `0` / `14` | `2` (exact) | `0` | `0` | `([], [])` | Exact |
| `18` | `7` | `124` | `0` / `7` | `3` (exact) | `0` | `1/1` (`18:4`) | `([], [])` | Exact |
| **Total** | **`98`** | **`1,249`** | **`2` / `96`** | **`22`** | **`3/3`** | **`3/3`** | **`([], [])` × 6** | **6/6 Exact** |

- **Additional Charter Locks Verified (`0` Violations):**
  - `0` all-caps `LORD`, `0` *Lucifer* in main text (`14:12` Vulgate etymology notes-only)
  - `17:7` `Holy One of Israel` exact across all `3` tiers
  - `3/3` K/Q notes verified: `13:16` (`תשגלנה`/`תִּשָּׁכַבְנָה`), `16:3` (`הביאו`/`הָבִיאִי`), `18:4` (`אשקוטה`/`אֶשְׁקֳטָה`)
  - Prose `13:1, 14:28` (`0` `\n`); poetry `96` vv (exact `\n` parity across `OAV`/`OLV`/`ODV`)
  - `0` ASCII quotes; 100% balanced curly double and single quotes (including cross-verse quotes `14:13–14` and `14:16–17`)
  - `0` `behold`, `0` `shall`, `0` contractions, `0` `[...]` brackets in `OLV`/`ODV`
  - `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language
  - `0.85 <= word_ratio <= 4.2` on all `98 × 3 = 294` tier texts
  - `verify_major_prophets.py ISA`: **`0` issues** on `ISA 13–18` (including `0` missing `auditor_model` errors)

**Certification:** **PASS — Certified for Pass 3 Sign-Off.**
