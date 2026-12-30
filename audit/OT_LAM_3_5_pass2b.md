# Pass 2B Literary & Clean-Room Audit Report — Lamentations (`LAM`) 3–5

- **Scope:** `LAM 3:1–5:22` (`110` poetic verses, `784` WLC/OSHB tokens)
- **Files Edited:**
  - `json/ot/LAM/ch_03.json` (`22` surgical edit blocks / `28` tier lines refined)
  - `json/ot/LAM/ch_04.json` (`8` surgical edits)
  - `json/ot/LAM/ch_05.json` (`6` surgical edits)
- **`auditor_model`:** Left `""` on `ch_03.json`, `ch_04.json`, and `ch_05.json` for Pass 3 sign-off.
- **Note on `OAV`:** Verified faithful and typo-free across all `110` verses; `0` changes required to `OAV` or `exegetical_note` fields (all Pass 2A apparatus locks preserved verbatim).

---

## 1. Automated Gate Verification

| Gate | Result | Notes |
|---|---|---|
| `export_bible.audit_ot_chapter("LAM", 3/4/5)` | **`([], [])` / `([], [])` / `([], [])`** | Clean pass on all 3 chapters |
| `auditor_model` | **`""`** (ch. 3, 4, 5) | Reserved for Pass 3 |
| Poetry lock (`is_poetry: true`) | **`110 / 110`** | 100% poetic |
| Exact `\n` line parity (`OAV`/`OLV`/`ODV`) | **`110 / 110`** | Zero mismatches |
| `H3068` (`YHWH` / `Yahweh`) | **`18`** (`12` / `3` / `3`), **`0` `LORD`** | Exact token match |
| `H136` standalone (`Lord`) | **`4`** (`3:31, 3:36, 3:37, 3:58`) | Exact match |
| Masoretic *Ketiv/Qere* notes | **`14 / 14` vv (`16` pairs)** | All preserved (`3:10,20,32,39; 4:3,12,16,17,21; 5:1,3,5,7,21`) |
| `LXX-B` blank slots | **`4`** (`3:22, 3:23, 3:24, 3:29`) | Verified & noted |
| `[EV ...]` versification tags | **`20`** notes | Preserved |
| `3:46`, `3:66`, `4:17–18` note fixes | **Preserved** | Intact (including `4QLam` Pe–Ayin note at `3:46`, LXX vocative at `3:66`, LXX shift at `4:17–18`) |
| ASCII quotes / curly quote balance | **`0` ASCII / `0` unbalanced** | Verified via depth parser (including trailing plural possessives `enemies’`, `survivors’`) |
| `behold` (all tiers) | **`0`** | Clean |
| `shall`, contractions, `[...]` (`OLV`/`ODV`) | **`0`** | Clean |
| Doubled words / stray `*` or `_` | **`0`** | Clean |
| Internal meta-language in notes | **`0`** | Clean |
| Word-ratio bounds `[0.85, 4.20]` | **`[1.29, 3.75]`** | Min: `5:18` `OAV` (`9/7`); Max: `3:15` `ODV` (`15/4`). Short vv: `3:6` (`2.50/3.25/3.50`), `3:13` (`2.75/2.75/2.50`), `3:15` (`2.50/3.25/3.75`), `3:23` (`2.50/2.50/2.50`) |

---

## 2. Leitmotif Alignment with Certified `LAM 1–2`

- **`without sparing` (`H2550` *ḥāmal*):** Verified aligned at `3:43` `OLV` (*“you have slaughtered without sparing”*, matching `2:2, 17, 21`).
- **`restore` (`H7725` *šûb*):** Verified aligned at `5:21` `OLV` (*“Restore us to yourself, Yahweh, that we may return”*, matching `1:11, 16, 19`).
- **`pain` (`H3511`/`H4341`):** Absent in `LAM 3–5` WLC tokens; `3:33` `ODV` already echoes *“causing pain”*.
- **`comforter` (`H5162`):** Absent in `LAM 3–5` WLC tokens.
- **`shattering` / `daughter of my people` (`H7667`):** Preserved at `3:47` (`OLV` *shattering*), `3:48` & `4:10` (`OAV` *shattering of Daughter my-people*; `OLV` *destruction of the daughter of my people*, matching `2:11`).
- **Chapter-internal poetic echoes restored:**
  - `3:14` ↔ `3:63` (`נְגִינָתָם` / `מַנְגִּינָתָם`): unified on *“the refrain of their mocking song”*.
  - `3:22` ↔ `3:32` (plural `חַסְדֵי` / `חֲסָדָיו`): unified on `OLV` *“loyal mercies”* and `ODV` *“loyal acts of love” / “acts of loyal love”*.
  - `3:43` ↔ `3:44` (`סַכֹּתָה` / `סַכּוֹתָה`): unified on `OLV` *“cloaked yourself”* and `ODV` *“wrapped yourself”*.
  - `5:14` ↔ `5:15` (`שָׁבַת`): unified on `OLV` *“ceased”*.

---

## 3. Itemized Surgical Edits (`36` Edit Blocks)

### Lamentations 3 (`22` edit blocks)

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `3:6` | `OLV` | In dark places he has made me dwell, | In dark places he has set me to dwell, | De-echo KJV/ESV *“made me dwell”*; faithful to `H3427`. |
| `3:7` | `OLV` | he has weighted me with heavy bronze chains. | he has weighed me down with bronze chains. | Remove *weighted/heavy* redundancy. |
| `3:7` | `ODV` | he has weighed me down with heavy bronze shackles. | he has weighed me down with bronze shackles. | Remove *weighed/heavy* redundancy. |
| `3:12` | `OLV` | …set me up / as a target for his arrow. | …planted me / as a mark for his arrow. | De-echo ESV *“set me as a target”*; drop colloquial *set me up*. |
| `3:14` | `OLV` | the theme of their mocking song… | the refrain of their mocking song… | Poetic lift + inclusion with `3:63`. |
| `3:17` | `OLV` | I have forgotten what happiness is. | I have forgotten all well-being. | Remove verbatim 6-word ESV echo; matches `OAV` *well-being*. |
| `3:20` | `OLV` | My soul continually remembers them | My soul keeps remembering them | De-echo ESV *“continually remembers”*. |
| `3:21` | `OLV` | Yet this I call back to mind, / and therefore I have hope: | Yet this I bring back to my heart, / and therefore I wait in hope: | De-echo iconic ESV; preserve concrete `אֶל־לִבִּי` metaphor. |
| `3:21` | `ODV` | Yet I deliberately call this truth to mind, / and because of it I still have hope: | Yet I deliberately set my heart back on this truth, / and because of it I still wait in hope: | De-echo ESV *“call … to mind”*. |
| `3:22` | `OLV` | Because of Yahweh’s steadfast loves we are not cut off, / for his compassions do not come to an end. | By Yahweh’s loyal mercies we are not spent, / for his compassions know no end. | De-echo ESV/NIV/KJV; retain plural `ḥasdê` & exact `תָּמְנוּ`/`כָלוּ` nuance; elevate *qînāh* cadence. |
| `3:22` | `ODV` | …unfailing acts of love… | …loyal acts of love… | De-echo NIV *“unfailing love”*. |
| `3:23` | `OLV` | They are new every morning; | Morning by morning they are new; | De-echo iconic 5-word KJV/ESV/NIV phrase; literal distributive `לַבְּקָרִים`. |
| `3:23` | `ODV` | They arrive fresh every single morning; | They arrive fresh morning after morning; | Align distributive `לַבְּקָרִים`. |
| `3:24` | `OLV` | “Yahweh is my portion,” my soul declares; / “therefore I will wait in hope for him.” | “My portion is Yahweh,” my soul declares; / “therefore I wait in hope for him.” | Preserve Hebrew fronted `חֶלְקִי יְהוָה` emphasis. |
| `3:25` | `OLV` | Yahweh is good to those who wait for him, / to the soul who seeks him. | Good is Yahweh to the ones who wait for him, / to every soul that seeks him. | De-echo KJV/ESV; preserve fronted `טוֹב יְהוָה`. |
| `3:27` | `OLV` | It is good for a man to carry / the yoke in his youth. | It is good for a man to shoulder / a yoke while he is young. | De-echo KJV/ESV/NIV cadence. |
| `3:31` | `OLV` | For the Lord will not cast off / forever; | For he will not reject forever, / the Lord; | De-echo verbatim ESV/KJV; preserve delayed `אֲדֹנָי` & exact `יִזְנַח`. |
| `3:32` | `OLV` | according to the abundance of his steadfast loves. | out of his abundant loyal mercies. | De-echo ESV; align plural `חֲסָדָיו` with `3:22`. |
| `3:32` | `ODV` | out of the richness of his unfailing love. | out of his boundless acts of loyal love. | De-echo NIV; preserve plural `חֲסָדָיו`. |
| `3:36` | `OLV` | the Lord does not approve of such things. | the Lord does not regard it with favor. | De-echo ESV; closer to Hebrew `לֹא רָאָה`. |
| `3:39` | `OLV` | Why should any living mortal complain, / a man concerning the punishment of his sins? | Why should a living mortal complain, / a man over the penalty for his sins? | Tighter *qînāh* cadence & fresher diction. |
| `3:40` | `OLV` | Let us search and examine our ways, / and let us return to Yahweh! | Let us search our ways and probe them deeply, / and turn back to Yahweh! | De-echo KJV/ESV; sharp `חָפַשׂ`/`חָקַר`/`שׁוּב` rendering. |
| `3:42` | `OLV` | and you have not forgiven. | yet you—you have not pardoned. | De-echo ESV; preserve stark Hebrew `אַתָּה` contrast. |
| `3:44` | `OLV` | You have wrapped yourself in a cloud | You have cloaked yourself in a cloud | Restore `סַכֹּתָה`/`סַכּוֹתָה` repetition with `3:43`. |
| `3:44` | `ODV` | You have hidden yourself behind a thick cloud | You have wrapped yourself in a thick cloud | Restore repetition with `3:43` `ODV`. |
| `3:45` | `OLV` | You have made us offscouring and refuse | You have made us scrapings and refuse | Replace archaic KJV/ESV *offscouring*; matches `exegetical_note`. |
| `3:62` | `OLV` | the whispered lips and mutterings… | the whispering lips and mutterings… | Grammatical precision. |
| `3:63` | `OLV` | I am the butt of their mocking song. | I am the refrain of their mocking song. | Elevate register + restore `3:14`/`3:63` inclusion. |

### Lamentations 4 (`8` edit blocks)

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `4:1` | `OLV` | How the gold has grown dim, / how the pure gold has lost its luster! / The sacred stones lie scattered… | How dimmed the gold has become, / how altered the pure fine gold! / The sacred stones lie strewn… | De-echo ESV *“has grown dim”*; tighter to `יוּעַם`/`יִשְׁנֶא`. |
| `4:2` | `OLV` | The precious sons of Zion, / once worth their weight in refined gold— / how they are now regarded as earthen jars, / the common work of a potter’s hands! | The prized sons of Zion, / weighed against refined gold— / how they are reckoned as clay jars, / mere work of a potter’s hands! | De-echo ESV; crisp *qînāh* pulse & exact `הַמְסֻלָּאִים`. |
| `4:5` | `OLV` | …reared in crimson luxury / now cling to ash heaps. | …reared upon crimson / now embrace ash heaps. | Drop added *luxury*; exact `חִבְּקוּ`, avoid repeating *clings* from `4:4`. |
| `4:6` | `OLV` | For the punishment of the daughter of my people was greater / than the penalty of Sodom, / which was overthrown in a single moment / without human hands lingering over her. | Greater was the penalty of the daughter of my people / than the punishment of Sodom, / which was overturned in a moment / with no hands lingering over her. | Tighter *qînāh* line 1; echoes `הֲפוּכָה`. |
| `4:8` | `OLV` | Now their visage is blacker than soot; | Now their features are darker than soot; | Crisp modern diction matching `OAV` *darker* & `תָּאֳרָם`. |
| `4:11` | `OLV` | that devoured its very foundations. | that devoured her very foundations. | Restore feminine Zion consistency with `OAV`/`ODV`. |
| `4:18` | `OLV` | …our days were numbered, | …our days were spent, | Closer to Hebrew `מָלְאוּ` (fulfilled/spent). |
| `4:20` | `OLV` | was caught in their traps— | was caught in their pits— | Exact to `בִּשְׁחִיתוֹתָם`; echoes `3:47, 53, 55`. |

### Lamentations 5 (`6` edit blocks)

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `5:2` | `OLV` | Our inheritance has been turned over to strangers, / our homes to foreigners. | Our inheritance has been handed to strangers, / our houses to foreigners. | De-echo verbatim ESV; aligns *houses* with `OAV`. |
| `5:3` | `OLV` | We have become orphans, fatherless; | We have become orphans, and without a father; | De-echo verbatim ESV; honors Qere `וְאֵין`. |
| `5:15` | `OLV` | Joy has departed from our hearts; | Joy has ceased in our hearts; | Restores `שָׁבַת` verbal echo with `5:14`. |
| `5:20` | `OLV` | Why do you forget us forever? / Why do you forsake us for so many days? | Why do you forget us without end? / Why forsake us through the length of days? | De-echo verbatim KJV/ESV; literal `לָנֶצַח` & `לְאֹרֶךְ יָמִים`. |
| `5:21` | `OLV` | renew our days as of old— | renew our days as in days of old— | De-echo ESV; matches `OAV` *days-of-old*; keeps `restore` leitmotif & Qere cohortative. |
| `5:22` | `OLV` | unless you have utterly rejected us / and remain exceedingly angry with us. | unless you have wholly rejected us / and remain angry with us beyond measure. | De-echo ESV; stark elegiac close. |
