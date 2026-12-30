# Pass 2B Audit Report — Jeremiah (`JER`) Chapters 37–40

- **Pass:** 2B — Literary Craft, Clean-Room De-Echoing, Prophetic Cadence & Hygiene Audit
- **Scope:** `json/ot/JER/ch_37.json` – `ch_40.json` (`4` chapters, **`83` prose verses**, `0` poetic verses, `1,545` WLC tokens)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`
- **Prior Baseline:** `exports/audit/OT_JER_37_40_pass2a.md` (**`8/8`** Pass 2A edits preserved verbatim — including **`40:5 OAV` `“Return to Gedaliah`**)
- **`auditor_model`:** Preserved as `""` on all four chapters (reserved for Pass 3).

---

## 1. Summary Table

| Chapter | Vv | Prose / Poetry | Verses Edited | Tier Strings Updated | `YHWH` / `Yahweh` (`OAV`/`OLV`/`ODV`) | `H6635` (`OAV`/`OLV`/`ODV`) | `auditor_model` |
|---|---:|---:|---:|---:|---:|---:|---|
| **JER 37** | 21 | 21 / 0 | 20 | 25 (`OLV` 18, `ODV` 7) | 6 / 6 / 6 | 0 / 0 / 0 | `""` |
| **JER 38** | 28 | 28 / 0 | 25 | 30 (`OLV` 25, `ODV` 5) | 7 / 7 / 7 | 1 / 1 / 1 | `""` |
| **JER 39** | 18 | 18 / 0 | 15 | 18 (`OLV` 15, `ODV` 3) | 4 / 4 / 4 | 1 / 1 / 1 | `""` |
| **JER 40** | 16 | 16 / 0 | 15 | 16 (`OLV` 15, `ODV` 1) | 4 / 4 / 4 | 0 / 0 / 0 | `""` |
| **Total** | **83** | **83 / 0** | **75** | **89** (`OLV` 73, `ODV` 16) | **21 / 21 / 21** | **2 / 2 / 2** | **`""` (4/4)** |

*Zero `OAV` fields modified; zero `exegetical_note` fields modified.*

---

## 2. Pass 2A Locks & Cross-Chapter Consistency

- **All `8` Pass 2A edits verified byte-for-byte intact:** `37:9`, `38:8`, `38:23`, `39:4`, `39:6` (both `שָׁחַט` and `Jer 52:10`), **`40:5 OAV` (`[he said]: “Return to Gedaliah`)**, and `40:12`.
- **Core locks intact:** `21/21/21` `YHWH`/`Yahweh`, `0` all-caps `LORD`, `2/2` `H6635` (`of hosts`/`of hosts`/`of armies` at `38:17; 39:16`), `10/10` K/Q, `83` prose / `0` poetic, `0` `\n` line breaks.
- **Leitmotif & glossary harmonization:**
  - **`כֹּה אָמַר יְהוָה`** (`37:7, 9; 38:2, 3, 17; 39:16`): locked `Thus says YHWH` / `Thus says Yahweh` / `This is what Yahweh says`.
  - **`נְאֻם־יְהוָה`** (`39:17–18`): locked `declaration of YHWH` / `declares Yahweh` / `declares Yahweh`.
  - **`Nebuchadrezzar`** (`37:1; 39:1, 5, 11`): consistent MT `נְבוּכַדְרֶאצַּר` spelling across all 3 tiers.
  - **`שָׁלָל` (`38:2; 39:18`):** `OAV` retains `for war-booty` (matching `21:9; 45:5`). `OLV`/`ODV` shifted from the 5-word ESV/CSB/NRSV stock phrasing *“as a prize of war”* to **`as plunder`** (`will belong to him/you as plunder` in `OLV`; `walking/walk away with their/your own life as plunder` in `ODV`), preserving exact `הָיְתָה לְ־` syntax while eliminating the echo. *(Note for Pass 3: `21:9` and `45:5` still retain `prize of war` in `OLV`/`ODV` if book-wide uniformity is desired later.)*
  - **`נֹפֵל אֶל`** (*defect*): harmonized `defecting`/`defected` across `OLV` `37:13–14; 38:19`.
  - **`סֹפֵר`** (*scribe*): harmonized `scribe` across `OLV` `37:15, 20` (distinct from `ODV` `secretary`).
  - **`בְּלוֹא / סְחָבָה / מֶלַח`** (*rags/cloths*): harmonized `worn-out rags and frayed cloths` in `OLV` `38:11–12` (distinct from `ODV` `old worn-out rags and tattered cloths`).
  - **`שָׂרִים` (`commanders`)**: harmonized `commanders` across `OLV` `38:17–18, 22; 39:3, 13; 40:7, 13`.
  - **`אֲזִקִּים` (`manacles`)**: harmonized `manacles` in `OLV` `40:1, 4` (distinct from `ODV` `chains`).
  - **`עָשָׂה` (`38:16 ODV`)**: changed `created` → **`made`** to keep `עָשָׂה` distinct from `בָּרָא` per glossary lock.
  - **`40:5` spurious leading `Or`:** removed from `OLV` (`“Go back to Gedaliah`) and `ODV` (`“Go back to Gedaliah`) to match Pass 2A’s fix in `40:5 OAV` (no Hebrew `אוֹ` in MT). *(Note for Pass 3: `40:5 exegetical_note` still contains the parenthetical gloss `“Or return...”` — left untouched here to preserve Pass 2A notes verbatim.)*
  - **Archaisms removed:** eliminated both occurrences of **`lest`** in `OLV` (`37:20` → `so that I do not die there`; `38:19` → `they might hand me over to them`).

---

## 3. Major Clean-Room De-Echoing Highlights

| Ref | Prior Echo Broken | Revised Rendering (`OLV` / `ODV`) |
|---|---|---|
| **`37:2`** | 16-word ESV/NASB/NIV echo (`neither he nor his servants nor the people of the land listened to the words of`) | `OLV`: *“Yet he did not heed—neither he, nor his servants, nor the people of the land—the words Yahweh had spoken through the prophet Jeremiah.”* |
| **`37:21`** | 37-word ESV echo (`gave orders, and they committed Jeremiah to the court of the guard...`) | `OLV`: *“So King Zedekiah issued an order to hold Jeremiah in the court of the guard, bringing him a round loaf of bread each day from the street of the bakers until the city’s bread supply was exhausted. So Jeremiah stayed in the court of the guard.”* |
| **`38:2`** | ESV/CSB/NRSV stock phrasing (`his own life as a prize of war`) | `OLV`: *“his own life will belong to him as plunder, and he will live.”* / `ODV`: *“walking away with their own life as plunder, and they will live.”* |
| **`38:4`** | 35-word ESV echo (`Let this man be put to death, for he is weakening the hands of...`) | `OLV`: *“This man must be executed! By speaking words like these, he is slackening the hands of the warriors left in this city, and the hands of all the people. This man does not seek this people’s well-being, but their disaster.”* |
| **`38:6`** | 43-word ESV muddy-cistern echo | `OLV`: *“So they took hold of Jeremiah and tossed him into the cistern of Prince Malchiah inside the court of the guard, letting him down on ropes. The cistern held no water—only thick mud—and Jeremiah sank into the mud.”* |
| **`38:17`** | 41-word ESV conditional-surrender echo | `OLV`: *“If you truly go out to the commanders of Babylon’s king, your own life will survive, this city will not be burned in flames, and you and your household will live.”* |
| **`39:4, 6, 9, 14`** | 22–32 word ESV fall-of-Jerusalem echoes | Rebuilt around exact MT syntax, preserving double `שָׁחַט` (`39:6`), double `יֶתֶר הָעָם` (`39:9`), singular `וַיֵּצֵא` (`39:4`), and `court of the guard` (`39:14`). |
| **`39:18`** | ESV/NIV/CSB stock phrasing (`your life as a prize of war, because you have put your trust in me`) | `OLV`: *“For I will certainly deliver you, and you will never fall to the sword; your own life will belong to you as plunder, because you trusted in me—declares Yahweh.’ ”* / `ODV`: *“For I will certainly rescue you; you will not die by the sword. You will walk away with your own life as plunder, because you placed your trust in me, declares Yahweh.’ ”* |
| **`40:3–5`** | 22-word ESV echo (`40:3`), Nebuzaradan release echo (`40:4`), spurious `Or` (`40:5`) | Tightened `40:3` (`carried it out, doing precisely as he spoke`); restored `manacles` & `keep my eye on you` in `40:4` (echoing `39:12`); removed spurious `Or` in `40:5` `OLV`/`ODV`. |
| **`40:9, 11, 12, 15`** | 21–35 word ESV Gedaliah-remnant echoes | Refreshed with crisp prose cadence while preserving `remnant`, `driven` (`נִדְּחוּ`), and `vast abundance` (`40:12`). |

---

## 4. Complete Itemized Edit List (`75` Verses / `89` Tier Strings)

- **`ch_37.json` (`20` vv / `25` strings):**
  - `OLV` (`18`): `37:1` (`enthroned as king over`), `37:2` (MT word order, broke 16-word echo), `37:4` (`At that time ... cast him into`), `37:7` (`Answer ... consult me ... to your aid ... turning back to Egypt, its own land`), `37:8` (`assault ... seize ... burn it in flames`), `37:9` (`delude yourselves ... sure to leave us`), `37:10` (`cut down ... battling ... get to their feet and burn this city in flames`), `37:11` (`force had pulled back ... on account of`), `37:12` (`set out ... territory ... claim his share`), `37:13` (`captain of the watch ... defecting`), `37:14` (`“False!” ... defecting ... refused to heed ... took hold of`), `37:15` (removed `prison ... prison`, restored `detention house` vs. `jail`, `scribe`), `37:16` (tightened to MT `כִּי־בָא`), `37:17` (`fetched him ... message ... surrendered into the hands`), `37:18` (`offense ... you all have locked me away`), `37:19` (`those prophets of yours ... move against`), `37:20` (removed `lest`, harmonized `scribe`, broke 12-word echo), `37:21` (broke 37-word ESV echo; restored `round loaf` & `street of the bakers`).
  - `ODV` (`7`): `37:3` (`intercede with Yahweh our God for us`, broke NIV echo), `37:5` (`broke off the siege and pulled back`), `37:7` (`Egypt, its own homeland`), `37:8` (`attack this city`, tier sep. from `OLV`), `37:10` (`no one remained`), `37:12` (`region ... share of property`), `37:17` (`“Has Yahweh sent any word?”`, broke NIV/ESV echo).

- **`ch_38.json` (`25` vv / `30` strings):**
  - `OLV` (`25`): `38:1` (`message`), `38:2` (`belong to him as plunder`), `38:4` (broke 35-word echo; `slackening the hands ... well-being ... disaster`), `38:5` (broke 11-word echo), `38:6` (broke 43-word cistern echo), `38:7` (`learned ... holding session`), `38:9` (`because no bread remains`), `38:10` (`commanded ... from this place ... draw`), `38:11` (`palace basement beneath the treasury ... frayed cloths`), `38:12` (`tuck ... frayed cloths beneath your armpits`), `38:13` (broke 17-word echo), `38:14` (`third entryway of Yahweh’s house ... asking you about a matter; conceal nothing`), `38:15` (broke 21-word echo), `38:16` (`made this life ... hunting for your life`), `38:17` (broke 41-word echo; `commanders of Babylon’s king`), `38:18` (harmonized `commanders ... burn it in flames`), `38:19` (removed `lest`; harmonized `defected`), `38:20` (`heed Yahweh’s voice ... things go well ... life endures`), `38:21` (`laid before my eyes`), `38:22` (harmonized `commanders`; `closest allies ... turned back`), `38:23` (`wives and sons ... cause this city to burn in flames`), `38:24` (`learn what we have spoken`), `38:25` (`confront you demanding ... conceal nothing ... spare your life`), `38:26` (broke 10-word echo; `return me`), `38:28` (`stayed ... Now when`).
  - `ODV` (`5`): `38:2` (`walking away with their own life as plunder`), `38:4` (`this people` for MT `הָעָם הַזֶּה`), `38:13` (`hoisted him free ... remained in`), `38:16` (`made` for `עָשָׂה`, replacing `created`), `38:26` (`put me back`).

- **`ch_39.json` (`15` vv / `18` strings):**
  - `OLV` (`15`): `39:3` (`commanders`), `39:4` (broke 26-word echo), `39:5` (`gave chase ... marched him up ... passed sentence`), `39:6` (broke 22-word echo; preserved double `slaughtered`), `39:7` (`blinded ... clamped bronze fetters`), `39:8` (`ablaze in flames ... pulled down`), `39:9` (broke 32-word echo; preserved double `remaining`), `39:10` (`possessed nothing at all ... cultivated fields`), `39:11` (`issued orders regarding`), `39:12` (`keep your eyes on him ... grant whatever`), `39:13` (`high commanders`), `39:14` (broke 31-word echo), `39:16` (`bringing my words ... for ruin ... stand fulfilled right before you`), `39:17` (`rescue you ... hands of the men you dread`), `39:18` (`deliver you ... belong to you as plunder, because you trusted in me`).
  - `ODV` (`3`): `39:5` (`hauled him up`, tier sep. from `OLV`), `39:17` (`save you`, tier sep.), `39:18` (`rescue you ... die by the sword ... walk away with your own life as plunder`).

- **`ch_40.json` (`15` vv / `16` strings):**
  - `OLV` (`15`): `40:1` (`set him free ... shackled in manacles ... exiles`), `40:3` (broke 22-word echo), `40:4` (`loosed ... manacles ... keep my eye on you ... lies open`), `40:5` (removed spurious `Or`; `food rations and a gift`), `40:6` (`made his way ... settled ... remaining`), `40:7` (`field commanders ... deported`), `40:8` (`together with their men`), `40:9` (broke 21-word echo), `40:10` (`stand before ... oil ... storage jars ... claimed`), `40:11` (broke 25-word echo), `40:12` (broke 27-word echo), `40:13` (`field commanders`), `40:14` (`truly realize ... strike you dead ... did not believe them`), `40:15` (broke 35-word echo), `40:16` (`Do not do this! What you are saying about Ishmael is false.`).
  - `ODV` (`1`): `40:5` (removed spurious `Or if you prefer,`).

---

## 5. Post-Edit Verification Output

- **Full Hygiene & Charter Sweep (`ch 37–40`, `83` vv × `4` fields):**
  - `prose=83, poetry=0`, `0` unexpected `\n`, `word_ratio` range **`[1.18, 2.44]`** (well inside `[0.85, 4.20]`).
  - `YHWH`/`Yahweh`: **`21 / 21 / 21`**, `0` `LORD`, `H6635`: **`2 / 2 / 2`**.
  - `0` ASCII quotes, `100%` balanced & properly nested curly double quotes at chapter level across all 4 fields, `0` `[...]` brackets / banned archaisms / `lest` / contractions / `leprosy` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` meta-language, `0` bare OXIA, `0` non-NFC Greek, `0` stray `.` after `;`/`·`.
  - **`8 / 8`** Pass 2A edits verified intact.
  - `auditor_model`: `""` on all 4 chapters.
- **`export_bible.audit_ot_chapter("JER", ch, src, tr)`:**
  - `CH 37`: `auditor_model=''` `vv=21` `([], [])` — **0 errors, 0 warnings**
  - `CH 38`: `auditor_model=''` `vv=28` `([], [])` — **0 errors, 0 warnings**
  - `CH 39`: `auditor_model=''` `vv=18` `([], [])` — **0 errors, 0 warnings**
  - `CH 40`: `auditor_model=''` `vv=16` `([], [])` — **0 errors, 0 warnings**
- **`pipeline/verify_major_prophets.py JER` (filtered to `JER 37–40`):**
  - **Only the 4 expected notices:** `[ERR] JER 37..40: missing auditor_model` (`0` other errors or warnings).
- **Ready for Pass 3** (final adversarial check & `auditor_model` stamping).
