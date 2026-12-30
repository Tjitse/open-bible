# Pass 2B Literary / Clean-Room Audit Report — Daniel (`DAN`) Chapters 4–6

- **Scope:** `DAN 4–6` (`3` chapters, `93` MT verses, `1,674` Biblical Aramaic tokens)
- **Files Audited & Edited:**
  - `json/ot/DAN/ch_04.json` (`34` vv, `599` tokens, `2` poetic / `32` prose)
  - `json/ot/DAN/ch_05.json` (`30` vv, `524` tokens, `0` poetic / `30` prose)
  - `json/ot/DAN/ch_06.json` (`29` vv, `551` tokens, `2` poetic / `27` prose)
- **Reference Sources Verified Against:** `data/ot/DAN/ch_04..06.json`, `data/ot/DAN/brief_DAN.md`, `data/ot/glossary_major_prophets.json`, `exports/audit/OT_DAN_4_6_pass2a.md`, `translations/ot/DAN/ch_02..03.json` (internal voice harmonization), and `CHARTER.md` v2.0.
- **Audit Status:** **PASS WITH `147` CLEAN-ROOM / LITERARY TIER EDITS (`93` `OLV` + `54` `ODV` across `93` verses).** `OAV` and all `exegetical_note` fields were untouched. **`auditor_model` deliberately left `""` across all 3 chapters** (reserved for Pass 3).

---

## 1. Executive Summary of Findings

A verse-by-verse adversarial clean-room audit revealed pervasive verbatim and near-verbatim echoes of ESV (and shared KJV/RSV phrases) throughout **`OLV`** across chapters 4–6—including extended 16–28 word verbatim runs (e.g., `4:4`, `4:26`, `5:1`, `5:4`, `5:18–20`, `5:22`, `5:24–29`, `6:1–3`, `6:5–6`, `6:10–11`, `6:17–19`, `6:21`, `6:23–29`)—alongside more moderate echo clusters in **`ODV`** (especially `ch 4` and key `ch 5` lines).

All `93` `OLV` verses and `54` `ODV` verses were freshly recast directly from the Masoretic Aramaic (`data/ot/DAN/ch_04..06.json`) and synchronized `OAV`, matching the crisp, dignified, clean-room literary register established in `DAN 2–3` (e.g., harmonizing `6:26` with `3:31`, `6:14` with `3:12`, and `4:31` with `3:33`).

### Per-Chapter Edit Counts

| Chapter | Verses | `OLV` Edited | `ODV` Edited | `OAV` Edited | `exegetical_note` Edited | `auditor_model` |
|---|---:|---:|---:|---:|---:|---|
| `DAN 4` | `34` | `34` | `30` | `0` | `0` | `""` |
| `DAN 5` | `30` | `30` | `18` | `0` | `0` | `""` |
| `DAN 6` | `29` | `29` | `6` | `0` | `0` | `""` |
| **Total** | **`93`** | **`93`** | **`54`** | **`0`** | **`0`** | **`""`** |

---

## 2. Spotlight Court-Tale & Doxology Clean-Room Revisions

| Ref (MT / EV) | Tier | Echo / Issue Flagged | Revised Clean-Room Rendering |
|---|---|---|---|
| **`4:14` [EV `4:17`]** | `OLV` | Near-verbatim ESV (`The sentence is by the decree of the watchers... to the end that the living may know...`) | `By decree of the watchers this sentence stands, and by word of the holy ones this verdict is declared—so that all who live may recognize that the Most High holds sway over the kingdom of humankind, bestows it on whomever he chooses, and raises even the lowliest of mortals to rule over it.’` |
| **`4:24` [EV `4:27`]** | `OLV` | Near-verbatim ESV (`let my counsel be acceptable to you: break off your sins by practicing righteousness...`) | `So then, O king, welcome my counsel: break free from your sins by doing right, and from your wrongs by showing compassion to the oppressed. Perhaps then your quiet prosperity will be prolonged.”` |
| **`4:27` [EV `4:30`]** | `OLV` | Near-verbatim ESV (`Is not this great Babylon, which I have built... as a royal residence... and for the glory of my majesty?`) | `The king spoke out, “Is this not Babylon the Great—which I myself built as my royal seat, by the strength of my power and for the splendor of my majesty?”` |
| **`4:31` [EV `4:34`]** *(poetry)* | `OLV` | Near-verbatim ESV across prose frame and doxology | `When those days drew to a close, I, Nebuchadnezzar, raised my eyes toward heaven, and my sanity came back to me.` / `I blessed the Most High; I praised and glorified the One who lives forever:` / `his dominion stands everlasting,` / `his kingdom abides through generation upon generation.` |
| **`4:32` [EV `4:35`]** *(poetry)* | `OLV` | Near-verbatim ESV (`all the inhabitants of the earth are accounted as nothing... none can stay his hand...`) | `Every dweller on earth counts as nothing;` / `he works his will among heaven’s armies and among the dwellers of earth.` / `No one can check his hand` / `or demand of him, “What have you done?”` |
| **`4:34` [EV `4:37`]** | `OLV` | Near-verbatim ESV (`praise and extol and honor the King of heaven, for all his works are... and his ways are...`) | `Now I, Nebuchadnezzar, praise, exalt, and glorify the King of heaven: all his deeds are truth, all his paths are justice—and those who walk in arrogance he is well able to bring low.` |
| **`5:5`** | `OLV` | Near-verbatim ESV (`Immediately the fingers of a human hand appeared and wrote...`) | `In that very instant, fingers of a human hand came forth and began writing directly across from the lampstand on the plaster wall of the royal palace. The king watched the palm of that hand as it wrote.` |
| **`5:25–28`** | `OLV` / `ODV` | Verbatim ESV/KJV (`inscribed`, `numbered the days`, `weighed in the balances and found wanting`, `divided and given to`) | `5:25` `And these are the words traced out: ‘Mene, Mene, Tekel, and Parsin.’` · `5:26` `Here is the interpretation of each word: Mene—God has reckoned your kingdom and brought it to a close;` · `5:27` `Tekel—you have been weighed upon the scales and found lacking;` *(ODV: `found too light;`)* · `5:28` `Peres—your kingdom has been split apart and handed over to the Medes and Persians.”` |
| **`6:10` [EV `6:9`]** | `OLV` | Verbatim ESV (`Therefore King Darius signed the document and interdict.`) | `With that, King Darius inscribed his signature to the decree and its interdict.` |
| **`6:11` [EV `6:10`]** | `OLV` | Verbatim ESV (`When Daniel knew that the document had been signed... upper chamber open toward Jerusalem...`) | `Once Daniel learned that the decree bore the king’s signature, he went home to his upper chamber, its windows standing open toward Jerusalem. Three times each day he knelt upon his knees, praying and offering thanks before his God, just as it had long been his custom.` |
| **`6:23` [EV `6:22`]** | `OLV` | Verbatim ESV (`My God sent his angel and shut the lions’ mouths... because I was found blameless...`) | `My God dispatched his angel and sealed shut the lions’ mouths; they did me no harm, because before him innocence was found in me—and before you as well, O king, I have done no harm.”` *(preserves Aramaic `חֲבַל`/`חֲבוּלָה` wordplay!)* |
| **`6:27` [EV `6:26`]** *(poetry)* | `OLV` | Verbatim ESV (`I make a decree, that in all my royal dominion...`) | `I issue this decree: across every corner of my royal dominion, let all tremble in fear before the God of Daniel:` / `for he is the living God, abiding forever;` / `his kingdom stands indestructible,` / `his dominion lasts to the very end.` |
| **`6:28` [EV `6:27`]** *(poetry)* | `OLV` | Verbatim ESV (`He delivers and rescues; he works signs and wonders...`) | `He rescues and delivers;` / `he works signs and wonders in the heavens and on the earth;` / `it is he who rescued Daniel from the grip of the lions.”` *(mirrors Aramaic `שְׁזַב` bis: `H7804`!)* |

### Notable Fidelity, Wordplay & Cadence Improvements Beyond De-Echoing

- **`DAN 4:4`:** Corrected `לא מהודעין` (*were not making known / failed to disclose*) from ESV-echoing `could not make known` to `did not disclose`.
- **`DAN 4:13, 20, 22, 29`:** Rendered `שִׁבְעָה עִדָּנִין` cleanly as `seven cycles of time` (`OLV`) / `seven full periods` (`ODV`), breaking ESV’s `seven periods of time` while avoiding any misleading quarter-year implication of bare `seasons`.
- **`DAN 4:32`:** Preserved the repeated Aramaic participle `דָּיְרֵי` / `וְדָיְרֵי` via `dweller` / `dwellers` in `OLV`.
- **`DAN 5:6, 12, 16`:** Restored the celebrated Aramaic pun between Belshazzar’s loosened `knots of his loins` (`קִטְרֵי חַרְצֵהּ מִשְׁתָּרַיִן`, `5:6`) and Daniel’s skill to `untie knots` (`מְשָׁרֵא קִטְרִין`, `5:12, 16`; `ODV`: `untangle knotty mysteries`).
- **`DAN 5:18`:** Restored locked Aramaic noun `kingdom` (`מַלְכוּתָא`, replacing ESV `kingship`).
- **`DAN 5:26`:** Removed unsourced `the days of` (`מְנָה־אֱלָהָא מַלְכוּתָךְ וְהַשְׁלְמַהּ`), tightening fidelity to the Aramaic.
- **`DAN 6:11`:** Preserved the `בָּרֵךְ עַל־בִּרְכוֹהִי` paronomasia (`knelt upon his knees`).
- **`DAN 6:26`:** Harmonized Darius’s encyclical greeting with our own Nebuchadnezzar prescript in `DAN 3:31` (`to all peoples, nations, and languages inhabiting the entire earth: “May peace abound for you!`).
- **`DAN 6:28`:** Verified `DAN 6:28` source tokens (`מְשֵׁיזִב` `H7804` + `וּמַצִּל` `H5338` … `שֵׁיזִיב` `H7804`) and mirrored the `שְׁזַב` repetition (`rescues` … `rescued`).

---

## 3. Preservation of All 6 Pass 2A Fixes (Verified Verbatim)

| # | Ref | Pass 2A Fix Checked | Status |
|---:|---|---|---|
| 1 | `DAN 4:13` | No `OLV/ODV` meta-language; verbatim `hence ‘mind’ (parallel to` | **PRESERVED VERBATIM** |
| 2 | `DAN 4:33` | Exact `הָתְקְנַת` / `הוּסְפַת` Hophal 3fs morphology note | **PRESERVED VERBATIM** |
| 3 | `DAN 4:33` | Exact Swete OG count `fifteen words` | **PRESERVED VERBATIM** |
| 4 | `DAN 5:3` | Exact Swete OG count `six words` | **PRESERVED VERBATIM** |
| 5 | `DAN 5:11` | Exact `H5094` distribution note (`נַהִירוּ` vs. `נְהִיר` / Qere `נְהוֹרָא` in `2:22`) | **PRESERVED VERBATIM** |
| 6 | `DAN 5:27` | Exact MT/EV offset `Ps 62:10 [EV 62:9]` | **PRESERVED VERBATIM** |

---

## 4. Hard Locks, Hygiene & Verification Gate Results

- **Divine Name Locks:** `H3068` / `H3069` / `H3050` = **`0` / `0` / `0`** (`0` `YHWH` / `Yahweh` / `LORD` in `DAN 4–6`).
- **Aramaic Glossary Locks (`data/ot/DAN/ch_04..06.json`):** `H426` (`26×`), `H5943` (`7×`), `H7328` (`1×`), `H6591` (`17×`), `H4437` (`30×`), `H7985` (`5×`), `H5957` (`6×`), `H1882` (`4×`), `H2942` (`3×`), `H6600` (`1×`), `H5894` (`3×`), `H6922` (`7×`), `H2423` (`9×`), `H2376` (`4×`), `H606` (`15×`) — all preserved faithfully across tiers.
- **Masoretic *Ketiv/Qere*:** **`33` vv / `52/52` pairs** verified (`verify_major_prophets.py DAN`: `K/Q noted: 80/80 (116 pairs)` book-wide).
- **Verse Structure:** **`89` prose (`0` `\n`) + `4` poetic (`4:31–32`, `6:27–28`, exact `\n` parity across `OAV`/`OLV`/`ODV`)**.
- **Word Ratios:** All `93 × 3 = 279` tier strings inside `[0.85, 4.20]` (`min=1.00` at `5:13` `ODV`, `max=2.67` at `4:2` `ODV`).
- **Typography & Clean-Room Hygiene:** `0` ASCII straight quotes (`'`/`"`); `100%` balanced curly double quotes across all `9` chapter×tier streams; balanced curly single quotes (`DAN 4`: `‘=2` / `’=2`, `DAN 5`: `‘=1` / `’=1`, `DAN 6`: `‘=0` / `’=0`, plus plural possessives); `0` `LORD` / `behold` / `shall` / archaicisms / contractions / single `[...]` in `OLV`/`ODV`; `0` doubled words; `0` stray `*`/`_`; `0` ASCII `->`; `0` internal meta-language in `exegetical_note`.
- **`auditor_model`:** Verified **`""`** across `ch_04.json`, `ch_05.json`, and `ch_06.json` (ready for Pass 3).
- **`export_bible.audit_ot_chapter("DAN", ch, src, tr)`:**
  - `DAN 4`: **`([], [])`**
  - `DAN 5`: **`([], [])`**
  - `DAN 6`: **`([], [])`**
- **`verify_major_prophets.py DAN` (filtered to `DAN 4–6`):** **`0` warnings, `0` non-auditor errors** — only the `3` expected notices:
  - `[ERR] DAN 4: missing auditor_model`
  - `[ERR] DAN 5: missing auditor_model`
  - `[ERR] DAN 6: missing auditor_model`
