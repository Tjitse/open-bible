# Pass 2B Audit Report — 2 Chronicles (`2CH`) Chapters 21–24

- **Scope:** `2CH 21–24` (`80` prose verses, `1,404` WLC tokens)
- **Target files modified:**
  - `json/ot/2CH/ch_21.json` (`20` vv — `15` edit blocks)
  - `json/ot/2CH/ch_22.json` (`12` vv — `7` edit blocks)
  - `json/ot/2CH/ch_23.json` (`21` vv — `12` edit blocks)
  - `json/ot/2CH/ch_24.json` (`27` vv — `8` edit blocks)
- **`auditor_model`:** Left unstamped (`""`) on all 4 chapters for Pass 3.

---

## 1. Automated Verification Summary

| Chapter | Verses | `export_bible.audit_ot_chapter` | `H3068` (`OAV`/`OLV`/`ODV`) | `H430` | `H136` | `is_poetry` | `\n` | `OLV` `behold` | `OLV`/`ODV` `shall` | Contractions | Single `[...]` | `LORD` |
|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `21` | `20` | `([], [])` | `7` (`7`/`7`/`7`) | `2` | `0` | `0` true | `0` | `0` | `0` | `0` | `0` | `0` |
| `22` | `12` | `([], [])` | `3` (`3`/`3`/`3`) | `2` | `0` | `0` true | `0` | `0` | `0` | `0` | `0` | `0` |
| `23` | `21` | `([], [])` | `12` (`12`/`12`/`12`) | `2` | `0` | `0` true | `0` | `0` | `0` | `0` | `0` | `0` |
| `24` | `27` | `([], [])` | `19` (`19`/`19`/`19`) | `10` | `0` | `0` true | `0` | `0` | `0` | `0` | `0` | `0` |
| **Total** | **`80`** | **`4/4 ([], [])`** | **`41` (`41`/`41`/`41`)** | **`16`** | **`0`** | **`0` true** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** |

- **Typography & note hygiene:** `0` straight ASCII quotes (`"`/`'`), `100%` balanced curly double quotes (`“ ”`) across chapter-spanning speeches (`21:12–15`, `23:3–7`) and single curly quotes (`‘ ’`) in notes, `0` stray `*`/`_`, `0` doubled English words, `0` internal meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OAV`/`OLV`/`ODV`, filenames), `0` Qumran/DSS citations.
- *(Note: `Lord` appears only in `exegetical_note` glossing Swete LXX `Κύριος` at `23:20`, `24:20`, `24:22`.)*

---

## 2. Pass 2A Locks Preserved

- **`22:2`**: MT accession age **`42`** (`forty and two` / `forty-two`) retained across all three tiers; `2 Kgs 8:26` (`22`) and Swete LXX (`20`) explained in note.
- **`22:6`**: `OLV` retains MT `Azariah` and **`because he was sick`**.
- **`24:4`**: Clean public `exegetical_note` explaining `אַחֲרֵיכֵן` in Codex Leningradensis.
- **`24:9`**: **`wilderness`** retained across all three tiers.
- **`24:14`**: `OLV` has zero unattested `for incense`.
- **`24:20–22`**: Zechariah’s martyrdom preserves `clothed` (`OLV`) / `enveloped` (`ODV`), ironic `commands`/`command` link (`24:20–21`), and `H2617` (`steadfast love` `OLV`, `loyal kindness` `ODV`).
- **`24:25`**: K/Q (`במחליים` / `בְּמַחֲלוּיִם`) follows *Qere*; both cited.
- **`24:26`**: Note cites parallel **`Jozabad`** (`2 Kgs 12:22`).
- **`24:27`**: K/Q (`ורב` / `יִרֶב`) follows *Qere*; both cited; **`midrash`** preserved; singular **`oracle`** enforced across **all three tiers** (fixing prior plural `prophetic pronouncements` in `ODV` and harmonizing the note’s gloss to singular).

---

## 3. Itemized Surgical Edits (42 Edit Blocks)

### Chapter 21 (`15` edits)
- **`21:4` (`OLV`)**: `ascended the kingdom` → `took charge of his father’s kingdom` for natural literary idiom.
- **`21:7` (`OLV`/`ODV`)**: Removed close ESV echo (`was not willing ... because of the covenant ... forever`) → `refused to destroy ... covenant he had forged ... grant a lamp ... for all time` (`OLV`); tightened `ODV` `keep a lamp burning ... always` → `leave a lamp burning ... forever`.
- **`21:8` (`OLV`)**: Fresh phrasing (`rebelled against Judah’s dominion and set a king over themselves`) removing ESV echo.
- **`21:9` (`OLV`/`ODV`)**: Fresh phrasing in `OLV` (`chariot force`, `encircled`); fixed unattested possessive in `ODV` (`his chariot commanders` → `the chariot commanders`, matching MT `שָׂרֵי הָרָכֶב`).
- **`21:10` (`OLV`/`ODV`)**: Removed ESV echo in `OLV` (`remained in rebellion against Judah’s hand down to this day`); fixed `ODV` connective (`Yet` → `So`).
- **`21:11` (`OLV`)**: Tightened cadence (`built high places ... drew ... into unfaithfulness, and led Judah astray`).
- **`21:12–13` (`OLV`/`ODV`, Elijah’s letter)**: Removed ESV/NIV formulaic echoes (`Thus declares Yahweh`, `Here is the declaration of Yahweh`, `seducing ... men better than yourself`).
- **`21:14` (`OLV`/`ODV`)**: Removed **`behold`** in `OLV` (`behold, ... great plague` → `see now: ... heavy blow`); sharpened `ODV` (`watch now` → `mark this`).
- **`21:15` (`OLV`/`ODV`)**: Removed **`shall`** in `OLV` (`will be afflicted with severe sicknesses`); tightened `ODV` (`intestines`, dropping redundant `lingering`).
- **`21:16` (`OLV`)**: `stirred up` → `roused` (distancing from ESV).
- **`21:17` (`OLV`)**: Fresh phrasing (`marched up ... broke into it ... carried off ... royal palace`).
- **`21:18–19` (`OLV`/`ODV`)**: Consistent `bowels` (`OLV`) / `intestines` (`ODV`); replaced ESV `died in great agony` (`OLV`) with `died in grievous afflictions`; `sickness beyond all healing` (`OLV`).
- **`21:20` (`OLV`)**: Removed verbatim ESV `departed with no one’s regret` → `passed away unlamented`.

### Chapter 22 (`7` edits)
- **`22:1` (`OLV`)**: Smoothed closing (`Thus Ahaziah son of Jehoram, king of Judah, became king`).
- **`22:4` (`OLV`)**: Removed verbatim ESV `to his undoing` → `bringing about his ruin`.
- **`22:6` (`OLV`)**: Removed ESV phrasing in first half while **strictly preserving** MT `Azariah` and locked `because he was sick`.
- **`22:7` (`OLV`)**: Replaced ESV `was ordained by God` with `came from God`.
- **`22:9` (`OLV`)**: `able to retain power over the kingdom` → `with the strength to hold the kingdom` (mirroring `עָצַר כֹּחַ`).
- **`22:10` (`OLV`)**: `arose and destroyed` → `rose up and wiped out`.
- **`22:11` (`ODV`)**: Conservative lexical fidelity (`infant son` → `young son`, as MT does not specify `infant`).

### Chapter 23 (`12` edits)
- **`23:1` (`OLV`)**: Removed ESV `took courage` → `steeled himself`.
- **`23:3` (`OLV`)**: Removed **`behold`** and **`shall`** (`“See now, the king’s son will reign...`).
- **`23:4` (`OLV`)**: Removed **`shall` (`2×`)** (`This is what you are to do ... will stand as gatekeepers`).
- **`23:5` (`OLV`)**: Removed **`shall` (`2×`)** (`will be ... will remain`).
- **`23:6` (`OLV`)**: Removed **`shall`** (`are to keep the watch of Yahweh`).
- **`23:7` (`OLV`)**: Removed **`shall` (`2×`)** (`will surround ... will be put to death. Remain with the king...`).
- **`23:9` (`OLV`)**: Removed ESV `large and small shields` → `shields, and bucklers` (matching MT `הַמָּגִנּוֹת וְאֶת־הַשְּׁלָטִים`).
- **`23:10` (`ODV`)**: `all the guards` → `all the people` (preserving Chronicles’ deliberate shift away from `2 Kgs 11:11` royal guards).
- **`23:13` (`OLV`)**: Removed **`behold`** (`She looked, and there stood the king by his pillar...`).
- **`23:14` (`OLV`)**: Removed **`shall`** (`is to be put to death by the sword`).
- **`23:18` (`OLV`)**: Fresh phrasing reflecting `חָלַק` (`divided for service`), avoiding ESV echo.
- **`23:21` (`OLV`)**: Removed verbatim ESV cadence → `All the people of the land rejoiced, and the city remained at rest; Athaliah had been slain with the sword.`

### Chapter 24 (`8` edits)
- **`24:7` (`OLV`)**: Removed verbatim ESV phrasing (`given all the consecrated things ... over to the Baals`).
- **`24:15` (`OLV`)**: Removed ESV echo (`When Jehoiada had grown old and full of days, he died...`).
- **`24:16` (`OLV`)**: `with the kings` (matching `עִם־הַמְּלָכִים`), tightened cadence.
- **`24:20` (`OLV`/`ODV`)**: Removed ESV/NIV echoes; preserved `clothed` (`OLV`) and vivid `enveloped` (`ODV`), aligning `abandoned`/`abandoned` parallelism.
- **`24:21` (`ODV`)**: `on the king’s orders` → `at the king’s command` (restoring the ironic echo of `Yahweh’s commands` in `24:20`).
- **`24:22` (`OLV`)**: Replaced verbatim ESV `May Yahweh see and avenge!` with `May Yahweh look on this and demand a reckoning!`, preserving **`steadfast love`** (`H2617`).
- **`24:25` (`OLV`)**: Smoothed closing (`killed him on his bed, and he died. They buried him ... yet not in the tombs of the kings`).
- **`24:27` (`OLV`/`ODV`/`note`)**: Removed **`behold`** in `OLV`; replaced plural `prophetic pronouncements` in `ODV` with singular **`oracle`** (`how heavy the oracle against him grew`); harmonized note gloss to singular **`oracle`**.

---

**Verdict:** **PASS 2B COMPLETE — READY FOR PASS 3.** All 4 chapters pass `export_bible.audit_ot_chapter` cleanly (`([], [])`) with zero register violations, zero commercial-translation clichés, zero hygiene defects, and all Pass 2A locks intact.
