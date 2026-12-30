# Pass 2B Literary & Clean-Room Audit Report — Daniel (`DAN`) Chapters 7–9

- **Scope:** `DAN 7–9` (`3` chapters, `82` MT verses, `1,337` JSON tokens — Aramaic `ch 7` [`28` vv / `492` tok] + Hebrew `ch 8–9` [`54` vv / `845` tok])
- **Files Audited & Edited:**
  - [ch_07.json](json/ot/DAN/ch_07.json) (`28` vv, `492` tok, `9` poetic / `19` prose — **`50` tier-line edits**: `28` `OLV`, `22` `ODV`)
  - [ch_08.json](json/ot/DAN/ch_08.json) (`27` vv, `383` tok, `0` poetic / `27` prose — **`46` tier-line edits**: `27` `OLV`, `19` `ODV`)
  - [ch_09.json](json/ot/DAN/ch_09.json) (`27` vv, `462` tok, `0` poetic / `27` prose — **`41` tier-line edits**: `27` `OLV`, `14` `ODV`)
- **Total Clean-Room Edits:** **`137` tier-line replacements** across all **`82` verses** (`82` `OLV` + `55` `ODV`; `0` `OAV` edits; `0` `exegetical_note` edits).
- **Governance:** Strictly bound by [CHARTER.md](CHARTER.md) v2.0, [brief_DAN.md](data/ot/DAN/brief_DAN.md), [glossary_major_prophets.json](data/ot/glossary_major_prophets.json), and [OT_DAN_7_9_pass2a.md](audit/OT_DAN_7_9_pass2a.md).
- **Status:** **PASS — CLEAN-ROOM DE-ECHOING & LITERARY POLISH COMPLETE.** `auditor_model` intentionally left `""` across all 3 chapters (reserved for Pass 3).

---

## 1. Executive Summary of Clean-Room Findings

1. **Systemic Commercial Echoes Identified & Eliminated:** Across chapters 7–9, the prior `OLV` draft carried pervasive verbatim/near-verbatim echoes of **ESV** (`93–100%` lexical match on most verses, including `7:1, 5, 6, 7, 9, 10, 12, 13, 14, 16, 19, 20, 23, 24, 26, 27, 28`, `8:2, 3, 4, 5, 7, 8, 9, 10, 12, 13, 14, 15, 16, 17, 19, 20, 22, 23, 24, 25, 26, 27`, and `9:1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 19, 20, 21, 22, 23, 26, 27`). Prior `ODV` carried sporadic **NIV** echoes (notably `7:1, 5, 6, 10, 13, 15, 18, 23, 24, 26, 27`, `8:8, 11, 12, 14, 21`, and `9:2, 4, 13, 15, 16, 19, 24, 25, 26, 27`). Every single line in `OLV` and every echoed line in `ODV` was recast into crisp, original, dignified English anchored directly to the WLC Aramaic/Hebrew syntax and glossary locks while preserving majestic apocalyptic rhythm and fervent penitential cadence.
2. **Additional Philological/Precision Improvements Caught During Literary Review:**
   - `7:1`: `רֵאשׁ מִלִּין` plural nuance restored (`substance of its words` in `OLV`).
   - `7:4`: `לְבַב אֱנָשׁ` concrete Aramaic metaphor restored (`a human heart` in `OLV`).
   - `8:11`: Elliptical `הַתָּמִיד` no longer adds `burnt` in `OLV` (`continual offering` per glossary lock); `ODV` restores passive Qere `הוּרַם` (`the daily sacrifice was taken away from him`).
   - `8:12`: `וַתַּשְׁלֵךְ` exact verb action preserved (`flung truth to the ground` in `ODV`).
   - `8:13`: `קָדוֹשׁ` kept faithful without adding `angel` (`holy being` in `OLV`/`ODV`).
   - `8:14`: Niphal `נִצְדַּק` rendered cleanly as `vindicated` (`OLV`).
   - `8:24`: Dropped unsupported `alone` from `ODV` (`though not from his own strength`, matching MT `וְלֹא בְכֹחוֹ`).
   - `9:21`: Restored tactile `touching me` (`נֹגֵעַ אֵלַי`) alongside `swift flight` in both `OLV` and `ODV`.
   - `9:24`: Restored singular `prophet` (`וְנָבִיא`) and anarthrous lowercase `a most holy place` (`קֹדֶשׁ קָדָשִׁים`) in `ODV`.
3. **Self-Catch During Post-Edit Verification (Fixed Immediately):**
   - `7:10` `OLV`: Replaced `a thousand thousand` (tripped `DOUBLED` check) with `thousands times thousands` (and differentiated `ODV` line 3 to `Thousands multiplied by thousands`).
   - `8:12` `ODV`: Replaced `In the midst of rebellion` (`\bmidst\b` ban) with `Amid rebellion`.
   - `9:19` `OLV`: Tightened duplicate `own` (`since your own name` → `since your name`).

---

## 2. Highlights of Showcase De-Echoed Passages

### Throne-Room Vision & One Like a Son of Man (`DAN 7:9–10, 13–14`)
- **`7:9` (`OLV`, 6 lines):** *“I watched until thrones were set, / and the Ancient of Days took the throne; / his robe gleamed white as snow, / the hair of his head like unblemished wool; / his throne was tongues of flame, / its wheels were burning fire.”*
- **`7:10` (`OLV`, 5 lines):** *“A river of fire poured forth, / streaming out from his presence; / thousands times thousands ministered to him, / myriads of myriads stood ready before him; / the court convened, and scrolls were opened.”*
- **`7:13` (`OLV`, 4 lines; lowercase lock preserved):** *“I kept watching in the visions of night, / and with the clouds of heaven came one like a son of man; / he approached the Ancient of Days, / and he was ushered into his presence.”*
- **`7:14` (`OLV`, 5 lines):** *“To him were granted dominion, honor, and a kingdom, / so that every people, nation, and tongue would serve him. / His dominion is an everlasting dominion / that endures without passing away, / and his kingdom will never be destroyed.”*

### Penitential Prayer Climax (`DAN 9:19`)
- **`9:19` (`OLV`):** *“Hear, Lord! Forgive, Lord! Attend and act, Lord! Do not linger—for your own sake, my God, since your name rests over your city and your people!”*
- **`9:19` (`ODV`):** *“Lord, listen to us! Lord, pardon us! Lord, take heed and act! Do not wait any longer—for your own sake, my God, because your city and your people carry your name!”*

### Seventy Sevens (`DAN 9:24–27`)
- **`9:24` (`OLV`):** *“Seventy sevens are determined upon your people and your holy city: to curb transgression, to bring sin to closure, and to make atonement for iniquity; to usher in eternal righteousness, to set a seal upon vision and prophet, and to anoint a most holy place.”*
- **`9:25` (`OLV`, exact Masoretic *athnach* separation after `seven sevens`):** *“Take knowledge, then, and understand: from the issuing of a word to restore and rebuild Jerusalem until an anointed one—a ruler—seven sevens will pass; then through sixty-two sevens it will be restored and built again, with public square and moat, even amid distressed times.”*
- **`9:26` (`OLV`):** *“Once those sixty-two sevens conclude, an anointed one will be cut off, left with nothing. The people of an approaching ruler will lay waste the city and the sanctuary; its end will come amid a sweeping flood, and warfare will persist to the close—desolations stand decreed.”*
- **`9:27` (`OLV`):** *“He will forge a firm covenant with the many for one seven, and for half of that seven he will silence sacrifice and grain offering. Upon the wing of abominations will come one who brings desolation, until complete and decreed destruction pours out upon the desolator.”*

---

## 3. Itemized Per-Chapter Edit Register

### Chapter 7 (`DAN 7:1–28` — `28` `OLV`, `22` `ODV` = `50` edits)
| Ref | Tiers Edited | Summary of Clean-Room & Literary Change |
|---|---|---|
| `7:1` | `OLV`, `ODV` | Broke ESV/NIV openings; restored plural `substance of its words` (`OLV`). |
| `7:2` | `OLV`, `ODV` | Replaced `declared … stirring up` (ESV) and `churned up` (NIV) with `spoke out … churned` / `burst across`. |
| `7:3` | `OLV` | Tightened to `rose out of the sea, one unlike another`. |
| `7:4` | `OLV`, `ODV` | Restored Aramaic `human heart` (`OLV`); recast ESV/NIV clause chain. |
| `7:5` | `OLV`, `ODV` | Recast `another beast, a second one …` (ESV/NIV) to tilted/reared bear imagery. |
| `7:6` | `OLV`, `ODV` | Kept `dominion` lock (`OLV`); broke ESV/NIV `authority to rule` echo. |
| `7:7` | `OLV`, `ODV` | Fully recast ESV verbatim fourth-beast description; tightened `ODV` close. |
| `7:8` | `OLV` | Recast `plucked up by the roots` (ESV) to `torn out by the roots … uttering grand boasts`. |
| `7:9` | `OLV`, `ODV` | Rebuilt 6-line throne-room theophany poetry (zero ESV/NIV echo). |
| `7:10` | `OLV`, `ODV` | Rebuilt 5-line fiery-river & court poetry; fixed `thousands times thousands` / `Thousands multiplied by thousands`. |
| `7:11` | `OLV`, `ODV` | Recast ESV `burned with fire` and NIV `thrown into the blazing fire`. |
| `7:12` | `OLV`, `ODV` | Recast ESV `lives were prolonged for a season and a time`. |
| `7:13` | `OLV`, `ODV` | Rebuilt 4-line cloud-coming poetry; lowercase `one like a son of man` locked. |
| `7:14` | `OLV`, `ODV` | Rebuilt 5-line everlasting-kingdom poetry; kept cognate `dominion … everlasting dominion`. |
| `7:15` | `OLV`, `ODV` | Preserved `sheath` metaphor (`OLV`); broke NIV `visions passing through my mind`. |
| `7:16` | `OLV`, `ODV` | Kept `interpretation` lock; broke ESV/NIV phrasing. |
| `7:17` | `OLV` | Recast to `four in number, represent four kings who will rise from the earth`. |
| `7:18` | `OLV`, `ODV` | Removed NIV `—yes, forever and ever`; kept `holy ones of the Most High`. |
| `7:19` | `OLV` | Fully recast ESV bronze-claw beast description. |
| `7:20` | `OLV`, `ODV` | Recast ESV `before which three of them fell … spoke great things`. |
| `7:21` | `OLV` | Recast to `waged battle against the holy ones and overpowered them`. |
| `7:22` | `OLV`, `ODV` | Kept passive `was pronounced` (`OLV`); broke ESV/NIV `pronounced judgment in favor`. |
| `7:23` | `OLV`, `ODV` | Rebuilt 4-line poetic oracle; kept `crush it fine` / `kingdom` lock. |
| `7:24` | `OLV`, `ODV` | Rebuilt 4-line poetic oracle; eliminated ESV/NIV echoes. |
| `7:25` | `OLV` | Rebuilt 4-line poetic oracle; kept `Most High`, `holy ones`, `time, times, and half a time`. |
| `7:26` | `OLV`, `ODV` | Rebuilt 3-line courtroom verdict; eliminated ESV/NIV echoes. |
| `7:27` | `OLV`, `ODV` | Rebuilt 5-line climax; kept `people of the holy ones of the Most High` & `everlasting`. |
| `7:28` | `OLV`, `ODV` | Recast ESV colophon and NIV `kept the matter to myself`. |

### Chapter 8 (`DAN 8:1–27` — `27` `OLV`, `19` `ODV` = `46` edits)
| Ref | Tiers Edited | Summary of Clean-Room & Literary Change |
|---|---|---|
| `8:1` | `OLV` | Recast ESV `appeared to me, Daniel, after the one…`. |
| `8:2` | `OLV`, `ODV` | Recast ESV `in Susa the citadel, which is in the province of Elam`. |
| `8:3` | `OLV`, `ODV` | Recast ESV/NIV ram-horn descriptions. |
| `8:4` | `OLV`, `ODV` | Fully recast 100%-ESV `OLV` and NIV `ODV` close. |
| `8:5` | `OLV`, `ODV` | Recast ESV `across the face of the whole earth` and NIV `prominent horn`. |
| `8:6` | `OLV` | Recast ESV `ram with the two horns … ran at him`. |
| `8:7` | `OLV`, `ODV` | Fully recast ESV clash scene; trimmed added `underfoot` in `ODV`. |
| `8:8` | `OLV`, `ODV` | Recast ESV/NIV `when he was strong / height of its strength`. |
| `8:9` | `OLV`, `ODV` | Replaced ESV `Glorious Land` with `Beautiful Land` (`הַצֶּבִי`, matching `OAV`). |
| `8:10` | `OLV`, `ODV` | Recast ESV `trampled on them` and NIV `starry host` (kept both nouns distinct). |
| `8:11` | `OLV`, `ODV` | Removed added `burnt` (`OLV` `continual offering`); restored passive Qere `הוּרַם` (`ODV`). |
| `8:12` | `OLV`, `ODV` | Recast ESV `given over … acted and prospered`; removed `midst` (`ODV` `Amid rebellion`). |
| `8:13` | `OLV`, `ODV` | Recast 99%-ESV `OLV`; replaced added `angel` with `holy being` (`OLV`/`ODV`). |
| `8:14` | `OLV`, `ODV` | Replaced ESV `restored to its rightful state` with `vindicated`; broke NIV `It will take`. |
| `8:15` | `OLV`, `ODV` | Recast ESV `one having the appearance of a man` and NIV `someone who looked like a man`. |
| `8:16` | `OLV` | Recast ESV `make this man understand the vision`. |
| `8:17` | `OLV` | Recast ESV `came near where I stood … fell on my face`; kept `son of man`. |
| `8:18` | `OLV`, `ODV` | Recast ESV `deep sleep … made me stand up`; dignified `lost consciousness` (`ODV`). |
| `8:19` | `OLV` | Recast ESV `make known to you what will happen…`. |
| `8:20` | `OLV`, `ODV` | Broke 100%-ESV `OLV` and NIV-mirrored `ODV`. |
| `8:21` | `OLV`, `ODV` | Recast ESV/NIV shaggy-goat identification. |
| `8:22` | `OLV` | Recast ESV `horn that was broken, in place of which four others arose`. |
| `8:23` | `OLV`, `ODV` | Recast ESV/NIV bold-faced king; restored personal `transgressors`/`rebels`. |
| `8:24` | `OLV`, `ODV` | Preserved `people of the holy ones` (`OLV`); dropped unsupported `alone` (`ODV`). |
| `8:25` | `OLV` | Recast 96%-ESV `OLV` (`make deceit prosper … broken—by no human hand`). |
| `8:26` | `OLV`, `ODV` | Recast ESV `refers to many days from now` and NIV `concerns the distant future`. |
| `8:27` | `OLV` | Recast ESV `overcome and lay sick … went about the king’s business`. |

### Chapter 9 (`DAN 9:1–27` — `27` `OLV`, `14` `ODV` = `41` edits)
| Ref | Tiers Edited | Summary of Clean-Room & Literary Change |
|---|---|---|
| `9:1` | `OLV` | Broke 100%-ESV `by descent a Mede … realm of the Chaldeans`. |
| `9:2` | `OLV`, `ODV` | Broke NIV `understood from the Scriptures…` (`ODV`); polished `OLV` with `scrolls` + `Yahweh`. |
| `9:3` | `OLV`, `ODV` | Broke 100%-ESV `OLV`; kept `fasting, sackcloth, and ashes` order. |
| `9:4` | `OLV`, `ODV` | Broke 100%-ESV `OLV` and NIV `ODV`; kept 3rd-person Hebrew syntax (`his`). |
| `9:5` | `OLV`, `ODV` | Broke 98%-ESV `OLV` (preserving Qere paired structure) and NIV `ODV`. |
| `9:6` | `OLV` | Broke 100%-ESV `kings, our princes, and our fathers…`. |
| `9:7` | `OLV` | Broke 99%-ESV `open shame, as at this day…`. |
| `9:8` | `OLV` | Broke 98%-ESV `To us, O Yahweh, belongs open shame…`. |
| `9:9` | `OLV` | Broke 97%-ESV `belong mercy and forgiveness`. |
| `9:10` | `OLV` | Broke 98%-ESV `obeyed the voice … walking in his laws`. |
| `9:11` | `OLV` | Broke 100%-ESV `curse and oath … poured out upon us`. |
| `9:12` | `OLV` | Broke 98%-ESV `confirmed his word … under the whole heaven`. |
| `9:13` | `OLV`, `ODV` | Broke 99%-ESV `OLV` and NIV `ODV` (`sought the favor … paying attention`). |
| `9:14` | `OLV` | Broke 96%-ESV `kept watch … righteous in all the works`. |
| `9:15` | `OLV`, `ODV` | Broke 100%-ESV `OLV` and NIV `made for yourself a name that endures to this day`. |
| `9:16` | `OLV`, `ODV` | Broke ESV/NIV `in keeping with all your righteous acts … object of scorn`. |
| `9:17` | `OLV`, `ODV` | Broke 93%-ESV `OLV`; kept `for the sake of the Lord` and Aaronic `face shine`. |
| `9:18` | `OLV` | Broke ESV `incline your ear … open your eyes` (zero `behold`). |
| `9:19` | `OLV`, `ODV` | Broke 100%-ESV `OLV` and 98%-NIV `ODV` while preserving triple-`Lord` cadence; tightened `since your name`. |
| `9:20` | `OLV` | Broke 97%-ESV `still speaking and praying… presenting my plea`. |
| `9:21` | `OLV`, `ODV` | Broke 99%-ESV `OLV`; kept `swift flight` + tactile `touching me` (`נֹגֵעַ אֵלַי`). |
| `9:22` | `OLV` | Broke 100%-ESV `made me understand, speaking with me`. |
| `9:23` | `OLV` | Broke 99%-ESV `At the beginning of your pleas for mercy…`. |
| `9:24` | `OLV`, `ODV` | Recast all 6 infinitives; restored singular `prophet` & lowercase `a most holy place` (`ODV`). |
| `9:25` | `OLV`, `ODV` | Recast ESV/NIV openings; preserved exact Masoretic *athnach* break (`seven sevens` / `sixty-two sevens`). |
| `9:26` | `OLV`, `ODV` | Broke 99%-ESV `OLV` and NIV `ODV`; kept lowercase `anointed one`, `people`, `desolations`. |
| `9:27` | `OLV`, `ODV` | Broke 98%-ESV `OLV` and NIV `ODV`; kept `one seven`, `abominations`, `desolator`. |

---

## 4. Verification of All 7 Pass 2A Fixes (100% Preserved Verbatim)

No `exegetical_note` field was modified in Pass 2B. All 7 Pass 2A fixes were verified programmatically to remain intact verbatim:
- `DAN 7:21` — `Rev 13:7` Byzantine/Majority note (`clause omitted in SR-GNT`): **OK**
- `DAN 7:24` — OG (`διοίσει κακοῖς ὑπὲρ τοὺς πρώτους`) vs. Th (`ὑπεροίσει κακοῖς πάντας τοὺς ἔμπροσθεν`; `Theodotion also adds ‘all’`): **OK**
- `DAN 8:6` — `H2534 + H3581b`: **OK**
- `DAN 8:9` — `and omitting ‘east’`: **OK**
- `DAN 8:11` — OG (`ἕως ὁ ἀρχιστράτηγος ῥύσεται τὴν αἰχμαλωσίαν, future indicative`) vs. Th (`καὶ ἕως ὁ ἀρχιστράτηγος ῥύσηται τὴν αἰχμαλωσίαν, aorist subjunctive`): **OK**
- `DAN 8:24` — `H3581b`: **OK**
- `DAN 9:21` — meta-language-stripped note (`Here the ‘swift flight’ sense attested in OG/Th is adopted in the flowing renderings, with the alternate ‘extreme weariness’ derivation retained in brackets in the literal rendering.`): **OK**

---

## 5. Hard Locks, Hygiene & Automated Gate Results

| Check | Result |
|---|---|
| `H3068` (`יְהוָה`, all `8×` in `ch 9`: `9:2, 4, 8, 10, 13, 14 [2×], 20`) | **`8/8/8`** (`YHWH`/`Yahweh`/`Yahweh`), **`0` `LORD`** |
| `H136` (`אֲדֹנָי`, all `10×` in `ch 9`) | **`10/10/10`** (`Lord`) |
| `7:13` lowercase `one like a son of man` | **`3/3` tiers locked** |
| `9:24–26` `מָשִׁיחַ` lowercase (`anointed one` / `anointed ruler`) | **`0` capitalized `Messiah` / `Anointed One` / `Son of Man`** |
| `9:25` Masoretic *athnach* separation (`seven sevens` / `sixty-two sevens`) | **`3/3` tiers locked** (`OAV`: `sixty and two sevens`) |
| Poetic / Prose structure & `\n` parity | **`9` poetic (`7:9–10, 13–14, 23–27`, exact `\n` parity) + `73` prose (`0` `\n`)** |
| Word ratios across all `246` tier strings | **`min=1.09` (`7:17 analytical`), `max=2.90` (`8:11 dynamic`)** — all inside `[0.85, 4.20]` |
| Quotes & typography | **`0` ASCII quotes, 100% balanced curly double & single quotes, `0` stray `*`/`_`, `0` ASCII `->`, `0` doubled words** |
| `OLV`/`ODV` bans | **`0` `LORD`, `0` `behold`, `0` `shall`, `0` `midst`/archaicisms, `0` contractions, `0` `[...]`** |
| Internal meta-language in `exegetical_note` | **`0`** (`9:11` `"covenant charter"` is theological English) |
| `auditor_model` | **`""` on `ch_07.json`, `ch_08.json`, `ch_09.json`** (reserved for Pass 3) |
| `export_bible.audit_ot_chapter("DAN", ch, src, tr)` | **`DAN 7`: `([], [])`, `DAN 8`: `([], [])`, `DAN 9`: `([], [])`** |
| `verify_major_prophets.py DAN` (filtered to `DAN 7–9`) | **`0` warnings, `0` non-auditor errors** — only the `3` expected `missing auditor_model` notices |
