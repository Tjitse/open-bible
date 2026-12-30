# Wave E3 Pass 2B — Literary, Clean-Room & Register Audit Report: Exodus 35–40 (`EXO 35–40`)

- **Scope:** Exodus 35–40 (6 chapters, **214 verses**, **642 tier renderings** — final Exodus literary audit)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/EXO/brief_28_40.md`, `data/ot/glossary_pentateuch.json` (146 locked entries)
- **Companion Audit:** `exports/audit/OT_EXO_35_40_fidelity_audit.md` (**all 7 Pass 2A `exegetical_note` fixes verified preserved verbatim**)
- **Auditor Model Field:** Left empty (`""`) per protocol (to be populated after Pass 3)
- **Final Gate Status:** **`0 errors, 0 warnings`** across all 6 chapters (`export_bible.audit_ot_chapter`)

---

## 1. Edit Count Summary & Hard-Gate Verification

| Chapter | Verses | `OAV` Edits | `OLV` Edits | `ODV` Edits | Note Edits | Total Edits | `H3068` (Src / OAV / OLV / ODV) | `auditor_model` | Gate Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 35`** | 35 | 0 | 7 | 0 | 0 | **7** | `12 / 12 / 12 / 12` | `""` | **0 err / 0 warn** |
| **`EXO 36`** | 38 | 0 | 10 | 0 | 0 | **10** | `4 / 4 / 4 / 4` | `""` | **0 err / 0 warn** |
| **`EXO 37`** | 29 | 0 | 2 | 0 | 0 | **2** | `0 / 0 / 0 / 0` | `""` | **0 err / 0 warn** |
| **`EXO 38`** | 31 | 0 | 5 | 0 | 0 | **5** | `1 / 1 / 1 / 1` | `""` | **0 err / 0 warn** |
| **`EXO 39`** | 43 | 0 | 10 | 0 | 0 | **10** | `11 / 11 / 11 / 11` | `""` | **0 err / 0 warn** |
| **`EXO 40`** | 38 | 0 | 9 | 5 | 0 | **14** | `14 / 14 / 14 / 14` | `""` | **0 err / 0 warn** |
| **TOTAL** | **214** | **0** | **43** | **5** | **0** | **48** | **`42 / 42 / 42 / 42`** | `""` | **0 err / 0 warn** |

### Hard Locks & Register Gates (Post-Edit Verification)
- **Divine Names (`CHARTER.md` §5.1):** Exact 1:1 parity on all **`42× H3068`** (`12/4/0/1/11/14`; `OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`); **`0`** `LORD`, **`0`** `Jehovah`.
- **Poetry:** **`0 / 214`** verses flagged (`is_poetry: false` across all 214 verses).
- **Formatting & Register (`OLV`/`ODV`):**
  - **`0`** single square brackets `[...]` in `OLV`/`ODV`
  - **`0`** straight ASCII quotes (`'`/`"`) in tiers or `exegetical_note`
  - **100% balanced** curly double (`“ ”`) and non-apostrophe single (`‘ ’`) quotes per chapter across all tiers
  - **`0`** stray markdown `*` or `_`
  - **`0`** `\bshall\b` in `ODV`
  - **`0`** contractions in `ODV`
  - **`0`** doubled adjacent words
  - **`0`** occurrences of `lest`, `slew`, `behold`, `befall`, `hewed`, `thereof`, `herein`, `now therefore`, redundant `saying` markers, `of a willing heart`, `coat of mail`, `workmanship`, `solemn rest`, `according to all that`, `admit them to`, `a beka a head`, `from twenty years old and upward`, `devisers`, `so he did`, `so they did`, or `throughout all their journeys` in `OLV`/`ODV`.
- **Preserved Locks:**
  - **12 Gemstones (`39:10–13` vs. `28:17–20`):** Untouched — **12 / 12** gemstone names remain locked across all three tiers (`carnelian`, `chrysolite`, `emerald`, `turquoise`, `lapis lazuli`, `quartz`, `jacinth`, `agate`, `amethyst`, `beryl`, `onyx`, `jasper`).
  - **Sanctuary Terminology (`EXO 25–28` ↔ `35–40`):** Locked consistently across `tabernacle`, `tent of meeting`, `atonement cover`, `bread of the Presence`, `lampstand`, `basin`, `stand`, `screen`, `curtain`, `frames`, `crossbars`, `pillars`/`posts`, `bases`, `fine leather`, `ram skins dyed red`, `finely twisted linen`, `skillfully woven waistband`, `ephod`, `breastpiece`, `turban`, `caps`, `undergarments`, `plate`/`medallion`, `the work of an embroiderer` (matching `26:36; 27:16`), and **`woven corselet`** (`39:23`, newly aligned with `28:32 OLV` `collar of a corselet`!).
  - **Ketiv / Qere Notes (`37:8, 39:4, 39:33`):** **3 / 3** verified intact.
  - **Pass 2A Note Fixes (`35:12, 35:18, 38:1, 38:21, 38:24, 39:1, 39:25`):** **7 / 7** verified preserved verbatim.

---

## 2. Headline Literary, Clean-Room & Consistency Catches

1. **`40:1 OLV` — Redundant `saying:` Marker & Word-Ratio Guard:** Removed `saying:` (`Yahweh spoke to Moses, saying:` → **`Then Yahweh spoke to Moses:`**), keeping **5 words** for the 5-token Hebrew formula (`ratio = 1.00`, safely above the `0.85` floor).
2. **`39:23 OLV` — Verbatim ESV/NRSV Echo & `EXO 28:32` Consistency Fix:** Replaced **`coat of mail`** (`the opening of a coat of mail`) with **`the collar of a woven corselet`**, eliminating a direct commercial-translation echo while locking with `EXO 28:32 OLV` (`collar of a corselet`) and `39:23 OAV` (`woven-corselet`).
3. **`35:22 OLV` — Archaic `of a willing heart` & Internal Lock with `35:5`:** Replaced **`all who were of a willing heart`** with **`everyone with a generous heart`**, eliminating the classic KJV/ESV archaism and matching `נְדִיב לֵב` at `35:5 OLV` (`with a generous heart`).
4. **`40:34–38` — Cloud & Glory Climax (`OLV` & `ODV`):** Eliminated identical `OLV`/`ODV` text (`40:34`) and multiple consecutive-word ESV echoes (`40:34–38`, including 4 distinct echoes in `40:38 OLV`), crafting a crisp, awe-struck, original close to the Book of Exodus while preserving `כָּסָה` (*enveloped*/*covered*) vs. `שָׁכַן` (*settled*), `לְעֵינֵי` (*before the eyes of*), `בּוֹ` (*within it*), and `בְּכָל־מַסְעֵיהֶם` (*through every stage of their journey*).
5. **`38:18, 21, 24–26 OLV` — Wooden Hebraism & Metal-Audit Echo Cluster:** Smoothed obscure `its height in breadth` (`38:18`), broke ESV double-hit `at the command of Moses … under the direction of Ithamar` (`38:21`), and broke the triple-echo census phrase cluster (`a beka a head`, `according to the shekel of the sanctuary`, `from twenty years old and upward`, `38:24–26`).
6. **`36:1–8, 13, 18, 35 OLV` — Surplus-Donation Narrative & Skilled-Craft Formulas:** Cleared stiff triple-genitive chains (`all the work of the service of the sanctuary`), ESV idioms (`far more than enough for doing the work`, `restrained from bringing`, `enough to do all the work, and more than enough`, `the work of a skilled designer`), and Hebraic `became one` / `might be one` clauses.
7. **`39:3, 5, 6, 8, 14, 30, 32, 42–43 OLV` & `40:15–16, 23 OLV` — Vestment & Obedience Refrain Polish:** Modernized `workmanship` → `craftsmanship` (`39:5, 8`, matching `35:31, 33`), tightened `like the engravings of a signet` → `like signet engravings` (`39:6, 14, 30`), eliminated ESV `admit them to a perpetual priesthood throughout their generations` (`40:15`) and `set the bread in order` (`40:23`), and broke verbatim `according to all that Yahweh had commanded` / `did … so they did` refrains while keeping the `GEN 1:31; 2:3` inclusio (`looked over … indeed … blessed them`) vivid at `39:43`.

---

## 3. Complete Itemized Edit Log (48 Surgical Edits)

### `ch_35.json` (`7` `OLV`, `0` `ODV`)
| Verse | Tier | Before | After | Reason |
| :---: | :---: | :--- | :--- | :--- |
| **`35:2`** | `OLV` | Six days work shall be done, but on the seventh day you shall have a holy day, a Sabbath of solemn rest to Yahweh; whoever does any work on it shall be put to death. | For six days work may be done, but the seventh day shall be holy to you—a Sabbath of complete rest to Yahweh; anyone who does any work on it shall be put to death. | Breaks verbatim 15-word ESV streak (`solemn rest`, etc.); aligns `complete rest` with `ODV` and `יִהְיֶה לָכֶם קֹדֶשׁ`. |
| **`35:3`** | `OLV` | You shall kindle no fire in any of your dwellings on the Sabbath day.” | You shall not kindle a fire anywhere in your dwellings on the Sabbath day.” | Breaks verbatim ESV clause while preserving elevated literary register. |
| **`35:20`** | `OLV` | Then all the congregation of the people of Israel departed from the presence of Moses. | Then all the congregation of the people of Israel withdrew from Moses’s presence. | Breaks verbatim ESV `departed from the presence of Moses`. |
| **`35:21`** | `OLV` | Everyone whose heart was stirred and everyone whose spirit moved him came and brought Yahweh’s contribution for the work of the tent of meeting, for all its service, and for the holy garments. | Everyone whose heart was stirred and whose spirit prompted them came and brought Yahweh’s contribution for the work of the tent of meeting, for all its service, and for the holy garments. | Breaks ESV echo; harmonizes collective `them` with `35:26, 29 OLV`. |
| **`35:22`** | `OLV` | So they came, both men and women; all who were of a willing heart brought brooches, earrings, signet rings, and armlets—all kinds of gold jewelry—everyone presenting a wave offering of gold to Yahweh. | So they came, both men and women; everyone with a generous heart brought brooches, earrings, signet rings, and armlets—all kinds of gold jewelry—each presenting a wave offering of gold to Yahweh. | Eliminates archaic ESV `of a willing heart`; locks `נְדִיב לֵב` with `35:5 OLV`. |
| **`35:30`** | `OLV` | Then Moses said to the people of Israel, “See, Yahweh has called by name Bezalel the son of Uri, son of Hur, of the tribe of Judah; | Then Moses said to the people of Israel, “See, Yahweh has called Bezalel son of Uri, son of Hur, of the tribe of Judah, by name; | Breaks awkward ESV inversion `called by name Bezalel`. |
| **`35:35`** | `OLV` | …makers of every craft and devisers of artistic designs.” | …practitioners of every craft and planners of artistic designs.” | Replaces stilted/archaic `devisers`. |

### `ch_36.json` (`10` `OLV`, `0` `ODV`)
| Verse | Tier | Before | After | Reason |
| :---: | :---: | :--- | :--- | :--- |
| **`36:1`** | `OLV` | …every skilled person in whom Yahweh had put skill and understanding to know how to do all the work of the service of the sanctuary were to carry it out according to all that Yahweh had commanded. | …every skilled artisan in whom Yahweh had placed skill and understanding to know how to do all the work for the service of the sanctuary were to carry it out just as Yahweh had commanded. | Smooths triple-`of` genitive chain; breaks ESV `according to all that Yahweh had commanded`. |
| **`36:2`** | `OLV` | …every skilled person in whose heart Yahweh had put skill—everyone whose heart stirred him to come forward to do the work. | …every skilled artisan in whose heart Yahweh had placed skill—everyone whose heart moved them to step forward and do the work. | Breaks ESV `whose heart stirred him`; aligns `them` with `35:21, 26, 29`. |
| **`36:3`** | `OLV` | And they received from Moses all the contribution that the people of Israel had brought for doing the work of the service of the sanctuary. Yet… | They received from Moses all the contribution that the people of Israel had brought for the work in the service of the sanctuary. Yet… | Smooths ESV `for doing the work of the service of the sanctuary`. |
| **`36:5`** | `OLV` | …“The people are bringing far more than enough for doing the work that Yahweh has commanded us to do.” | …“The people are bringing far more than is needed for the work Yahweh has commanded us to do.” | Breaks verbatim ESV phrase. |
| **`36:6`** | `OLV` | …“Let no man or woman make anything more as a contribution for the sanctuary.” So the people were restrained from bringing more, | …“Let no man or woman prepare anything more as a contribution for the sanctuary.” So the people were held back from bringing more, | Breaks ESV `restrained from bringing`. |
| **`36:7`** | `OLV` | for the material they had was enough to do all the work, and more than enough. | for the supplies already in hand were sufficient for all the work, with plenty to spare. | Breaks verbatim ESV phrase; vividly renders `הוֹתֵר`. |
| **`36:8`** | `OLV` | …and blue, purple, and scarlet yarn; with cherubim, the work of a skilled designer, they were made. | …and blue, purple, and scarlet yarn, woven with cherubim by the craft of a skilled designer. | Fixes awkward passive tail and breaks ESV `the work of a skilled designer`. |
| **`36:13`** | `OLV` | And he made fifty clasps of gold and joined the curtain panels one to another with the clasps, so that the tabernacle became one. | He made fifty clasps of gold and joined the curtain panels together with the clasps, so that the tabernacle formed a single whole. | Smooths wooden Hebraism `one to another … became one`. |
| **`36:18`** | `OLV` | And he made fifty clasps of bronze to join the tent together so that it might be one. | He made fifty clasps of bronze to join the tent together into a single whole. | Parallel smoothing with `36:13 OLV`. |
| **`36:35`** | `OLV` | …and finely twisted linen; he made it with cherubim, the work of a skilled designer. | …and finely twisted linen, woven with cherubim by the craft of a skilled designer. | Harmonizes with `36:8 OLV`. |

### `ch_37.json` (`2` `OLV`, `0` `ODV`)
| Verse | Tier | Before | After | Reason |
| :---: | :---: | :--- | :--- | :--- |
| **`37:19`** | `OLV` | …—so for the six branches going out of the lampstand. | …—so for the six branches extending from the lampstand. | Matches `37:18 OLV` (`extended from`); removes clunky `going out of`. |
| **`37:21`** | `OLV` | …—for the six branches going out of it. | …—for the six branches extending from it. | Parallel crispness with `37:18–19 OLV`. |

### `ch_38.json` (`5` `OLV`, `0` `ODV`)
| Verse | Tier | Before | After | Reason |
| :---: | :---: | :--- | :--- | :--- |
| **`38:18`** | `OLV` | …It was twenty cubits long, and its height in breadth was five cubits, matching the hangings of the courtyard. | …It was twenty cubits long, and its height—measured across the width—was five cubits, matching the hangings of the courtyard. | Smooths wooden Hebraism `its height in breadth` (`וְקוֹמָה בְרֹחַב`); keeps `the work of an embroiderer` locked with `26:36; 27:16`. |
| **`38:21`** | `OLV` | These are the records of the tabernacle, the tabernacle of the testimony, as they were recorded at the command of Moses, through the service of the Levites under the direction of Ithamar the son of Aaron the priest. | These are the tallied records of the tabernacle, the tabernacle of the testimony, compiled at the instruction of Moses through the service of the Levites overseen by Ithamar son of Aaron the priest. | Breaks double ESV hit (`at the command of Moses`, `under the direction of Ithamar`). |
| **`38:24`** | `OLV` | All the gold that was used for the work, in all the construction of the sanctuary—the gold from the wave offering—was twenty-nine talents and seven hundred and thirty shekels, according to the shekel of the sanctuary. | All the gold used in all the construction of the sanctuary—the gold from the wave offering—amounted to twenty-nine talents and seven hundred and thirty shekels, by the standard of the sanctuary shekel. | Breaks ESV `according to the shekel of the sanctuary`; tightens opening. |
| **`38:25`** | `OLV` | And the silver from those of the congregation who were numbered was a hundred talents and one thousand seven hundred and seventy-five shekels, according to the shekel of the sanctuary: | The silver from those of the congregation who were enrolled came to a hundred talents and one thousand seven hundred and seventy-five shekels, by the standard of the sanctuary shekel: | Locks `by the standard of the sanctuary shekel` with `38:24`; smooths `numbered`. |
| **`38:26`** | `OLV` | a beka a head (that is, half a shekel, according to the shekel of the sanctuary), for everyone who was numbered in the census, from twenty years old and upward, for six hundred and three thousand, five hundred and fifty men. | a beka per person (that is, half a shekel by the standard of the sanctuary shekel), for everyone enrolled in the census from twenty years of age and older—six hundred and three thousand, five hundred and fifty men. | Breaks triple ESV echo cluster (`a beka a head`, `according to the shekel of the sanctuary`, `from twenty years old and upward`). |

### `ch_39.json` (`10` `OLV`, `0` `ODV`)
| Verse | Tier | Before | After | Reason |
| :---: | :---: | :--- | :--- | :--- |
| **`39:3`** | `OLV` | …to work into the blue, purple, and scarlet yarn, and into the fine linen, the work of a skilled designer. | …to weave into the blue, purple, and scarlet yarn, and into the fine linen, crafted by a skilled designer. | Breaks ESV `the work of a skilled designer`; matches `36:8, 35`. |
| **`39:5`** | `OLV` | …of the same workmanship:… | …of the same craftsmanship:… | Modernizes `workmanship` to match `35:31, 33`. |
| **`39:6`** | `OLV` | They made the onyx stones, enclosed in filigree settings of gold, engraved like the engravings of a signet according to the names of the sons of Israel. | They prepared the onyx stones, enclosed in filigree settings of gold, carved like signet engravings with the names of the sons of Israel. | Breaks verbatim ESV `like the engravings of a signet`; keeps plural + `signet` lock. |
| **`39:8`** | `OLV` | He made the breastpiece, the work of a skilled designer, like the workmanship of the ephod:… | He made the breastpiece, crafted by a skilled designer like the craftsmanship of the ephod:… | Harmonizes `craftsmanship` with `39:5`; breaks ESV phrase. |
| **`39:14`** | `OLV` | …; like the engravings of a signet, each with its own name, for the twelve tribes. | …; carved like signet engravings, each with its own name, for the twelve tribes. | Harmonizes with `39:6 OLV`. |
| **`39:23`** | `OLV` | …like the opening of a coat of mail,… | …like the collar of a woven corselet,… | Eliminates verbatim ESV/NRSV `coat of mail`; locks with `28:32 OLV` and `39:23 OAV`. |
| **`39:30`** | `OLV` | …and wrote on it an inscription, like the engravings of a signet: “Holy to Yahweh.” | …and inscribed it like signet engravings: “Holy to Yahweh.” | Breaks ESV phrase; eliminates tautology `wrote … an inscription`. |
| **`39:32`** | `OLV` | …and the people of Israel did according to all that Yahweh had commanded Moses—so they did. | …everything Yahweh had commanded Moses, the people of Israel carried out. | Breaks ESV refrain and clunky `did … so they did`. |
| **`39:42`** | `OLV` | According to all that Yahweh had commanded Moses, so the people of Israel had done all the work. | In keeping with all that Yahweh had commanded Moses, the people of Israel completed all the work. | Breaks verbatim ESV sentence. |
| **`39:43`** | `OLV` | And Moses saw all the work, and indeed, they had done it; just as Yahweh had commanded, so they had done. Then Moses blessed them. | Moses looked over all the work, and indeed, they had carried it out just as Yahweh had commanded. Then Moses blessed them. | Breaks 4-hit ESV echo; preserves `GEN 1:31; 2:3` inclusio. |

### `ch_40.json` (`9` `OLV`, `5` `ODV` — includes Cloud Climax `40:34–38`)
| Verse | Tier | Before | After | Reason |
| :---: | :---: | :--- | :--- | :--- |
| **`40:1`** | `OLV` | Yahweh spoke to Moses, saying: | Then Yahweh spoke to Moses: | Register gate: removes `saying:` while keeping **5 words** (`ratio = 1.00`). |
| **`40:15`** | `OLV` | …and their anointing shall admit them to a perpetual priesthood throughout their generations.” | …and their anointing shall establish for them a perpetual priesthood through all their generations.” | Breaks signature ESV `admit them to a perpetual priesthood`. |
| **`40:16`** | `OLV` | And Moses did according to all that Yahweh commanded him; so he did. | Moses carried out all that Yahweh had commanded him; thus he did. | Breaks ESV refrain and `did … so he did`. |
| **`40:23`** | `OLV` | And he set the bread in order upon it before Yahweh, just as Yahweh had commanded Moses. | He arranged the row of bread upon it before Yahweh, just as Yahweh had commanded Moses. | Breaks ESV `set the bread in order`; mirrors Hebrew `עֶרֶךְ לֶחֶם`. |
| **`40:34`** | `OLV` | Then the cloud covered the tent of meeting, and the glory of Yahweh filled the tabernacle. | Then the cloud enveloped the tent of meeting, and the glory of Yahweh filled the tabernacle. | Majestic clean-room climax; distinguishes `כָּסָה` from `שָׁכַן` (`40:35`). |
| **`40:34`** | `ODV` | Then the cloud covered the tent of meeting, and the glory of Yahweh filled the tabernacle. | Just then the cloud covered the tent of meeting, and Yahweh’s glory filled the tabernacle. | Differentiates `ODV` from `OLV` with crisp contemporary immediacy. |
| **`40:35`** | `OLV` | Moses could not enter the tent of meeting because the cloud had settled upon it, and the glory of Yahweh filled the tabernacle. | Moses was not able to enter the tent of meeting, for the cloud had settled upon it and the glory of Yahweh filled the tabernacle. | Elevated cadence echoing `וְלֹא־יָכֹל`; preserves locked `settled`. |
| **`40:35`** | `ODV` | Moses was unable to enter the tent of meeting because the cloud had settled over it, and the glory of Yahweh filled the tabernacle. | Moses could not step inside the tent of meeting, because the cloud had settled over it and Yahweh’s glory filled the tabernacle. | Crisp, vivid contemporary prose; preserves locked `settled`. |
| **`40:36`** | `OLV` | Throughout all their journeys, whenever the cloud was lifted from over the tabernacle, the people of Israel would set out. | Whenever the cloud rose from above the tabernacle, the people of Israel would set out through every stage of their journey. | Restores MT clause order; breaks ESV opening. |
| **`40:36`** | `ODV` | Throughout all their journeys, whenever the cloud lifted from above the tabernacle, the Israelites would break camp and set out. | Whenever the cloud lifted from above the tabernacle, the Israelites would break camp and move on at every stage of their journey. | Restores MT clause order; clean-room contemporary cadence. |
| **`40:37`** | `OLV` | But if the cloud was not lifted, then they did not set out until the day that it was lifted. | If the cloud did not rise, they did not set out until the day it rose. | Crisp, symmetrical cadence echoing `40:36 OLV`. |
| **`40:37`** | `ODV` | But if the cloud did not lift, they remained in camp and did not set out until the day it lifted. | If the cloud stayed down, they remained in camp and did not move on until the day it rose. | Crisp, clean-room cadence echoing `40:36 ODV`. |
| **`40:38`** | `OLV` | For the cloud of Yahweh was upon the tabernacle by day, and fire was in it by night, in the sight of all the house of Israel throughout all their journeys. | For the cloud of Yahweh rested over the tabernacle by day, and fire glowed within it by night, before the eyes of all the house of Israel through every stage of their journey. | Clears 4 verbatim ESV echoes; majestic, luminous close to Exodus. |
| **`40:38`** | `ODV` | For the cloud of Yahweh rested over the tabernacle by day, and fire shone in the cloud by night, in full sight of the entire house of Israel throughout all their journeys. | For Yahweh’s cloud hovered over the tabernacle by day, and fire shone inside it by night, clearly visible to the entire house of Israel at every stage of their journey. | Crisp, original contemporary close aligned with `40:36 ODV`. |

---

## 4. Post-Edit Automated Audit Confirmation

Verified via `export_bible.audit_ot_chapter` across `EXO 35–40`:
- `EXO 35`: **0 errors, 0 warnings** (`auditor_model=''`)
- `EXO 36`: **0 errors, 0 warnings** (`auditor_model=''`)
- `EXO 37`: **0 errors, 0 warnings** (`auditor_model=''`)
- `EXO 38`: **0 errors, 0 warnings** (`auditor_model=''`)
- `EXO 39`: **0 errors, 0 warnings** (`auditor_model=''`)
- `EXO 40`: **0 errors, 0 warnings** (`auditor_model=''`)
- **Combined:** **214 / 214 verses PASS — `0 errors, 0 warnings`.** Ready for Wave E3 Pass 3.
