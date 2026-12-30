# Pass 2B Literary, Register & Clean-Room Audit Report — Joshua 16–20 (`JOS 16–20`)

> **Scope:** `json/ot/JOS/ch_16.json` through `ch_20.json` (**5 chapters, 116 verses, 1,522 WLC/OSHB tokens**)
> **Stage:** Pass 2B Literary, Register & Clean-Room Audit (`auditor_model` left `""` for Pass 3 stamp)
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/JOS/brief_JOS.md`, `data/ot/glossary_historical.json`, and `exports/audit/OT_JOS_16_20_fidelity_audit.md`
> **Final Gate:** `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` for `c in (16, 17, 18, 19, 20)` → **`0 errors, 0 warnings`** on all 5 chapters.

---

## 1. Executive Summary & Quantitative Scorecard

All 116 verses across `JOS 16–20` underwent an adversarial Pass 2B review focused on **(1) clean-room originality** (breaking 6+ word verbatim echoes and cadential mirroring of ESV, NIV, NASB, NLT, CSB, NRSV, NKJV, and BSB across all hotspots), **(2) tier differentiation & literary cadence** (crisp boundary formulas, harmonious tribal refrains, eliminating tautological `"its limits ended"`, aligning `18:16` `Valley of Ben-hinnom` with `15:8`, differentiating `19:18, 25, 41` `ODV` from `OLV`, and replacing academic `"Cisjordan"` in `ODV 17:2`), and **(3) 100% hard-lock preservation** (`H3068`, `16:5` `H5945`, all 8 K/Q verses / 9 pairs, all 17 Pass 2A surgical note edits, prose/quote/bracket/ratio hygiene).

In total, **`70` surgical tier-field edits** (`59 OLV` + `11 ODV`) were applied across **`62` verses** in all 5 files (`OAV`: `0` edits; `exegetical_note`: `0` edits — all 17 Pass 2A note fixes preserved 100%).

| Ch | Verses | WLC Tokens | Verses Edited | Tier Edits (`OLV / ODV`) | `H3068` (`src/OAV/OLV/ODV`) | K/Q (`vv` / `pairs`) | Ratios (`min–max`) | `OLV==ODV` *(bare lists)* | Audit (`err/warn`) | `auditor_model` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`16`** | 10 | 123 | 9 | `9 / 2` (11) | `0/0/0/0` | 1 / 1 | `1.45–2.80` | 0 | `0 / 0` | `""` |
| **`17`** | 18 | 337 | 16 | `16 / 4` (20) | `3/3/3/3` | 0 / 0 | `1.12–3.25` | 0 | `0 / 0` | `""` |
| **`18`** | 28 | 405 | 15 | `15 / 0` (15) | `6/6/6/6` | 4 / **5** (`18:19`) | `1.00–2.38` | 4 | `0 / 0` | `""` |
| **`19`** | 51 | 485 | 16 | `13 / 4` (17) | `2/2/2/2` | 2 / 2 | `0.86–2.57` | 10 | `0 / 0` | `""` |
| **`20`** | 9 | 172 | 6 | `6 / 1` (7) | `1/1/1/1` | 1 / 1 | `1.20–2.24` | 0 | `0 / 0` | `""` |
| **TOTAL** | **116** | **1,522** | **62** | **`59 / 11` (70)** | **`12/12/12/12`** | **8 vv / 9 pairs** | **`[0.86, 3.25]`** | **14** *(100% town lists)* | **`0 / 0`** | **`""`** |

---

## 2. Clean-Room Hotspot Audit Summary

Every designated Pass 2B clean-room hotspot was rewritten directly from the WLC Hebrew syntax and locked glossary terms to eliminate commercial translation echoes while elevating literary voice:

| Hotspot | Verses | Primary Commercial Echoes Broken | Verification |
| :--- | :---: | :--- | :--- |
| **Ephraim Borders & Gezer** | `16:1–10` | Broke ESV/NASB/NRSV echoes in `16:1–5, 8–10` (incl. 18+ word `16:10` match `"did not drive out the Canaanites who lived in Gezer..."`); fixed `16:3` tautology while explicitly reflecting plural *Qere* (`"where its limits lay at the sea"`). | `16:5` `Upper Beth-horon` preserved in all 3 tiers (`0` *Most High*); `16:3` K/Q preserved. |
| **Daughters of Zelophehad** | `17:3–6` | Broke ESV/NASB/NRSV strings in `17:3` (15-word list intro), `17:4` (`"before Eleazar... in accordance with the command"`), `17:5` (`"besides the land of Gilead and Bashan..."`), and `17:6` (11-word verbatim match). | `17:4` `2× Yahweh`, locked `brothers` & `command`, and `4QJoshᵇ` bounds preserved. |
| **Joseph’s Complaint** | `17:14–18` | Broke major ESV/NASB echoes across all 5 verses (`17:14` 13-word match, `17:15` 25+ word match, `17:16` 32-word match, `17:17` cadence, `17:18` near-verbatim echo); tightened `ODV 17:15, 16, 18`. | `17:14` `Yahweh`, collective sg. `me/I` (`17:14`), masculine `2ms` (`17:17–18`), `iron chariots`, and `clear` (`H1254` III) preserved. |
| **Shiloh Tent & Land Survey** | `18:1–10` | Broke major ESV/NASB echoes across all 10 verses (incl. 22-word `18:1` match, `18:2` `"whose inheritance had not yet been apportioned"`, `18:3` `"going in to take possession..."`, `18:5`, `18:7`, `18:8`, `18:10`). | `18:3, 6, 7 [2×], 8, 10` `6× Yahweh` & `2× God` preserved; locked `congregation`, `tent of meeting`, `subdued`. |
| **Dan Migration & Colophon** | `19:47–51` | Broke 11-word `19:47` echo, `19:49–50` cadence, and **42-word near-verbatim `19:51` ESV echo**; tweaked `ODV 19:51` (`"doorway of the tent of meeting"`). | `19:50–51` `2× Yahweh`, locked `heads`, `lot`, `tent of meeting`, `dividing`, `Timnath-serah` preserved. |
| **Cities of Refuge** | `20:1–9` | Broke ESV/NASB echoes in `20:2` (`"of which I spoke to you through Moses"`), `20:3–5`, `20:6` (`"until he stands before the congregation for judgment"`), and `20:9` (`"die by the hand of the avenger of blood..."`); tightened `ODV 20:4`. | `20:1` `Yahweh`, locked `cities of refuge`, `avenger of blood` (3×), `manslayer`, `congregation`, `high priest`, `resident alien`, `20:8` *Qere* `Golan` preserved. |

---

## 3. Complete Itemized Edit Log (`62` Verses / `70` Tier-Field Edits)

### 3.1 Joshua 16 (`ch_16.json` — `9` verses, `9 OLV` + `2 ODV`)
| Ref | Tier | Rationale | Revised Text |
| :---: | :---: | :--- | :--- |
| `16:1` | `OLV` | Clean-room recast breaking ESV/NASB boundary echo | `Now the lot for the sons of Joseph ran out from the Jordan near Jericho, east of Jericho’s waters, through the wilderness that climbs from Jericho up to Bethel in the hill country.` |
| `16:2` | `OLV` | Break 9-word NASB/NRSV echo | `Then it proceeded from Bethel to Luz and crossed over to the Archite border at Ataroth.` |
| `16:2` | `ODV` | Crisp idiomatic tightening | `From Bethel it extended to Luz and crossed over into Archite territory at Ataroth.` |
| `16:3` | `OLV` | Break echo + remove `"limits ended"` tautology while retaining plural *Qere* | `It descended westward to the Japhletite border, stretching to the boundary of Lower Beth-horon and onward to Gezer, where its limits lay at the sea.` |
| `16:4` | `OLV` | Break 8-word NASB/NRSV/NKJV echo | `In this manner the sons of Joseph, Manasseh and Ephraim, acquired their inheritance.` |
| `16:5` | `OLV` | Break 8-word echo; retain `Upper Beth-horon` (`H5945`) | `Now the territory of Ephraim’s sons by their clans was this: eastward their inherited border ran from Ataroth-addar up to Upper Beth-horon,` |
| `16:6` | `OLV` | Cadence & clean-room independence | `and extended westward. Starting from Michmethath on the north, the line swung eastward toward Taanath-shiloh, passing just east of it to Janoah.` |
| `16:8` | `OLV` | Break 10+ word closing echo & tautology | `From Tappuah the boundary proceeded westward to the brook of Kanah, reaching its terminus at the sea. Such was the inheritance of the tribe of Ephraim’s sons by their clans,` |
| `16:9` | `OLV` | Break 9-word echo; retain `cities` & `villages` | `along with the cities marked off for Ephraim’s sons within Manasseh’s inheritance—every city and its villages.` |
| `16:10` | `OLV` | Break 18+ word ESV echo | `Yet they failed to expel the Canaanites dwelling in Gezer; consequently, Canaanites remained in the midst of Ephraim right down to this day, though pressed into forced labor.` |
| `16:10` | `ODV` | Break 7-word echo | `However, the Ephraimites failed to expel the Canaanites living in Gezer; as a result, the Canaanites have remained among the Ephraimites to this day, serving as forced laborers.` |

### 3.2 Joshua 17 (`ch_17.json` — `16` verses, `16 OLV` + `4 ODV`)
| Ref | Tier | Rationale | Revised Text |
| :---: | :---: | :--- | :--- |
| `17:1` | `OLV` | Break ESV cadence; retain `lot`, `firstborn`, `man of war` | `Then the lot was cast for the tribe of Manasseh, as Joseph’s firstborn. To Machir, Manasseh’s firstborn and the father of Gilead, went Gilead and Bashan, since he was a man of war.` |
| `17:2` | `OLV` | Break 8-word echo | `A share was also assigned to Manasseh’s remaining sons by their clans: the lines of Abiezer, Helek, Asriel, Shechem, Hepher, and Shemida. These were the male offspring of Manasseh son of Joseph, listed by their clans.` |
| `17:2` | `ODV` | Replace academic `"Cisjordan"` with contemporary `"western"` | `So this western allotment went to the remaining clans of Manasseh: the descendants of Abiezer, Helek, Asriel, Shechem, Hepher, and Shemida. These were the male descendants of Manasseh son of Joseph, organized by their clans.` |
| `17:3` | `OLV` | Break 15-word list-intro echo (Zelophehad) | `Now Zelophehad—son of Hepher, son of Gilead, son of Machir, son of Manasseh—had no sons, but daughters only; his daughters bore the names Mahlah, Noah, Hoglah, Milcah, and Tirzah.` |
| `17:4` | `OLV` | Break formulaic echo; keep `2× Yahweh`, `brothers`, `command` | `They approached Eleazar the priest, Joshua son of Nun, and the tribal chieftains, declaring, “Yahweh commanded Moses to assign us an inheritance among our brothers.” Therefore, following Yahweh’s command, he assigned them an inheritance alongside their father’s brothers.` |
| `17:5` | `OLV` | Break 10-word ESV/NASB echo | `So ten measured tracts fell to Manasseh, apart from the regions of Gilead and Bashan across the Jordan,` |
| `17:6` | `OLV` | Break 11-word verbatim echo | `since Manasseh’s daughters shared an inheritance alongside his sons, while the remaining sons of Manasseh held the land of Gilead.` |
| `17:8` | `OLV` | Break boundary echo | `The countryside of Tappuah went to Manasseh, yet Tappuah itself, resting on Manasseh’s frontier, belonged to Ephraim’s sons.` |
| `17:9` | `OLV` | Remove `"limits ended"` tautology & tighten phrasing | `Then the border went down to the brook of Kanah, south of the brook. These cities amid Manasseh’s cities belonged to Ephraim. The border of Manasseh lay along the north side of the brook, terminating at the sea.` |
| `17:10` | `OLV` | Break ESV cadence | `Southward the tract was Ephraim’s, northward it was Manasseh’s, with the sea serving as their border; on the north they met Asher and on the east Issachar.` |
| `17:12` | `OLV` | Clean-room + fidelity (`dispossess these cities`, no unbacked `"inhabitants"`) | `Yet the sons of Manasseh were unable to dispossess these cities; the Canaanites resolved to stay in that land.` |
| `17:13` | `OLV` | Break ESV/NASB cadence | `Once Israel’s sons had grown stronger, they imposed forced labor on the Canaanites, yet never drove them out completely.` |
| `17:14` | `OLV` | Break 13-word ESV echo; keep collective sg. `me/I` & `Yahweh` | `Then Joseph’s sons addressed Joshua, asking, “Why have you allotted me just a single lot and one measured tract for an inheritance, seeing that I am a populous people whom Yahweh has blessed so greatly until now?”` |
| `17:15` | `OLV` | Break 25+ word ESV echo | `Joshua answered them, “If you are so populous a people, make your way up into the forest and clear territory for yourself in Perizzite and Rephaite lands, since Ephraim’s hill country feels too tight for you.”` |
| `17:15` | `ODV` | Break 7-word phrase echo | `Joshua replied to them, “If you are such a large tribe, go up into the wooded highlands and clear land for yourselves there in the territory of the Perizzites and the Rephaim, since Ephraim’s hills are too crowded for you.”` |
| `17:16` | `OLV` | Break 32-word ESV echo | `Joseph’s sons replied, “The hill country will not suffice for us, and every Canaanite settled on the lowland plain drives iron chariots—those holding Beth-shean with its villages as well as those in the Jezreel Valley.”` |
| `17:16` | `ODV` | Break 6-word list echo | `The descendants of Joseph answered, “The hill country is not large enough for us, and all the Canaanites living in the lowland plain have iron chariots—including those in Beth-shean and its surrounding villages, and those across the Jezreel Valley.”` |
| `17:17` | `OLV` | Break ESV/NASB cadence; keep masculine 2ms | `Joshua then addressed Joseph’s house—Ephraim and Manasseh together: “You are indeed a populous nation of mighty strength; you shall not be confined to a single lot,` |
| `17:18` | `OLV` | Break near-verbatim ESV echo; elevated poetic rhythm | `rather, the hill country itself shall be yours. Forested though it is, you shall clear it, and its farthest reaches shall belong to you. Indeed, you shall expel the Canaanites, despite their iron chariots and despite their might.”` |
| `17:18` | `ODV` | Break 6-word NIV phrasing | `the wooded hill country will also belong to you. Even though it is covered with forest, you will clear it and claim it all the way to its farthest borders. You will indeed drive out the Canaanites, even though they wield iron chariots and are powerful.”` |

### 3.3 Joshua 18 (`ch_18.json` — `15` verses, `15 OLV`)
| Ref | Tier | Rationale | Revised Text |
| :---: | :---: | :--- | :--- |
| `18:1` | `OLV` | Break 22-word ESV echo; keep `congregation`, `tent of meeting`, `subdued` | `Then the entire congregation of Israel’s sons gathered at Shiloh and pitched the tent of meeting there; the land now lay subdued beneath them.` |
| `18:2` | `OLV` | Break 8-word ESV echo | `Yet seven tribes among Israel’s sons still remained without their inheritance apportioned.` |
| `18:3` | `OLV` | Break 8-word ESV/NASB/NRSV echoes; keep `Yahweh`, `God` | `Joshua therefore asked the sons of Israel, “How long will you linger in hesitation before entering to claim the land that Yahweh, God of your fathers, has granted to you?` |
| `18:4` | `OLV` | Break `"with a view to their inheritance"` echo | `Select three men from every tribe for me to dispatch. Let them arise, traverse the land, chart it in writing for their inheritance, and come back to me.` |
| `18:5` | `OLV` | Break ESV/NRSV echo | `They shall partition it into seven shares: Judah shall keep to its border on the south, and Joseph’s house shall keep to its border on the north.` |
| `18:6` | `OLV` | Break 6-word ESV/NASB echo; keep `Yahweh`, `God` | `Once you have mapped the land into seven shares, deliver the record to me here, and here I shall cast lots for you in Yahweh our God’s presence.` |
| `18:7` | `OLV` | Break near-verbatim ESV/NASB/NRSV echo; keep `2× Yahweh` | `The Levites hold no share among you, because Yahweh’s priesthood is their inheritance. As for Gad, Reuben, and half of Manasseh’s tribe, they already took hold of their inheritance across the Jordan to the east—the portion Moses, Yahweh’s servant, assigned to them.”` |
| `18:8` | `OLV` | Break ESV/NASB cadence; keep `Yahweh`, `Shiloh` | `So the men arose and set out, and Joshua instructed those departing to chart the land: “Go, traverse the country, record it in writing, and come back to me; then I shall cast lots for you right here before Yahweh in Shiloh.”` |
| `18:9` | `OLV` | Break echo & differentiate from `ODV` (`city`/`scroll`) | `So the men traveled across the land, registering it city by city in seven shares in a scroll, and returned to Joshua at the Shiloh camp.` |
| `18:10` | `OLV` | Break 8-word cadence echo; keep `Yahweh` | `Then Joshua cast lots for them before Yahweh at Shiloh, and there he apportioned the land to Israel’s sons according to their tribal divisions.` |
| `18:11` | `OLV` | Clean-room tightening | `Then the lot of the tribe of Benjamin’s sons came up according to their clans, and the territory of their lot fell between Judah’s sons and Joseph’s sons.` |
| `18:13` | `OLV` | Break boundary echo | `From there the line crossed southward to Luz, along the flank of Luz (that is, Bethel), and descended to Ataroth-addar on the mountain lying south of Lower Beth-horon.` |
| `18:16` | `OLV` | Align `Valley of Ben-hinnom` with `JOS 15:8` `OLV` | `Then the border went down to the edge of the mountain overlooking the Valley of Ben-hinnom, at the northern end of the Valley of Rephaim; it descended through the Valley of Hinnom to the southern slope of the Jebusites and went down to En-rogel.` |
| `18:20` | `OLV` | Break closing-formula echo; crisp rhythm | `The Jordan itself marked the eastern boundary. Such was the inheritance of Benjamin’s sons, framed by its borders on every side, clan by clan.` |
| `18:28` | `OLV` | Align closing refrain with `18:20` / `ch_19` | `Zelah, Haeleph, the Jebusite city (that is, Jerusalem), Gibeah, and Kiriath—fourteen towns with their villages. Such was the inheritance of Benjamin’s sons, organized by their clans.` |

### 3.4 Joshua 19 (`ch_19.json` — `16` verses, `13 OLV` + `4 ODV`)
| Ref | Tier | Rationale | Revised Text |
| :---: | :---: | :--- | :--- |
| `19:1` | `OLV` | Tighten opening formula | `Then the second lot came out for Simeon, for the tribal clans of Simeon; their inheritance lay inside the inheritance of Judah’s sons.` |
| `19:9` | `OLV` | Break enclave-explanation echo | `Simeon’s inheritance was drawn from Judah’s portion, because Judah’s share proved too large for them; so Simeon’s sons received an inheritance within the inheritance of Judah.` |
| `19:10` | `OLV` | Tighten border transition | `Then the third lot came up for the sons of Zebulun according to their clans, and their inherited border extended to Sarid.` |
| `19:14` | `OLV` | Remove `"limits ended"` tautology | `Then the border turned around it on the north to Hannathon, and it reached its terminus at the Valley of Iphtah-el—` |
| `19:16` | `OLV` | Harmonized clean-room closing refrain (reflects MT omission of `מַטֵּה`) | `Such was the inheritance of Zebulun’s sons, by their clans—these towns and their villages.` |
| `19:18` | `ODV` | Differentiate `ODV` from `OLV` | `Their allotted region covered Jezreel, Chesulloth, and Shunem,` |
| `19:23` | `OLV` | Harmonized clean-room closing refrain | `Such was the inheritance of the tribe of Issachar’s sons, by their clans—these towns and their villages.` |
| `19:25` | `ODV` | Differentiate `ODV` from `OLV` | `Their allotted region covered Helkath, Hali, Beten, and Achshaph,` |
| `19:31` | `OLV` | Harmonized clean-room closing refrain | `Such was the inheritance of the tribe of Asher’s sons, by their clans—these towns and their villages.` |
| `19:39` | `OLV` | Harmonized clean-room closing refrain | `Such was the inheritance of the tribe of Naphtali’s sons, by their clans—these towns and their villages.` |
| `19:41` | `ODV` | Differentiate `ODV` from `OLV` | `Their inherited region covered Zorah, Eshtaol, and Ir-shemesh,` |
| `19:47` | `OLV` | Break 11-word ESV/NASB echo | `When Dan’s sons lost their allotted territory, they marched north to attack Leshem. They seized the city, put it to the sword’s edge, claimed possession, and settled there, calling Leshem Dan after their ancestor Dan.` |
| `19:48` | `OLV` | Harmonized clean-room closing refrain | `Such was the inheritance of the tribe of Dan’s sons, by their clans—these towns and their villages.` |
| `19:49` | `OLV` | Break distribution-finish echo | `Once the land had been completely apportioned by its borders, Israel’s sons awarded an inheritance right in their midst to Joshua son of Nun.` |
| `19:50` | `OLV` | Break ESV cadence; keep `Yahweh`, `Timnath-serah` | `Honoring Yahweh’s command, they granted him the city he asked for—Timnath-serah amid Ephraim’s hill country; there he rebuilt the city and settled within it.` |
| `19:51` | `OLV` | Break **42-word near-verbatim ESV colophon echo**; keep `Yahweh`, `heads`, `lot`, `tent of meeting`, `dividing` | `Such were the inheritances that Eleazar the priest, Joshua son of Nun, and the heads of the ancestral households across Israel’s tribes assigned by lot before Yahweh at Shiloh, beside the doorway of the tent of meeting. So ended their work of dividing the land.` |
| `19:51` | `ODV` | Break 7-word `"at the entrance to the tent of meeting"` echo | `These were the ancestral territories that Eleazar the priest, Joshua son of Nun, and the heads of the ancestral families of the Israelite tribes assigned by lot at Shiloh in the presence of Yahweh, at the doorway of the tent of meeting. With that, they finished dividing the land.` |

### 3.5 Joshua 20 (`ch_20.json` — `6` verses, `6 OLV` + `1 ODV`)
| Ref | Tier | Rationale | Revised Text |
| :---: | :---: | :--- | :--- |
| `20:2` | `OLV` | Break 8-word echo; retain `cities of refuge` | `“Address Israel’s sons and say, ‘Designate for yourselves the cities of refuge concerning which I instructed you by Moses,` |
| `20:3` | `OLV` | Cadence & independence; retain `manslayer`, `avenger of blood` | `so that a manslayer who strikes down a person unintentionally, lacking forethought, may flee there; these shall be your refuge from the avenger of blood.` |
| `20:4` | `OLV` | Break multi-clause gate-hearing echo | `After fleeing to one of these cities, he shall stand before the city’s gate entrance and lay his case before that city’s elders. They shall welcome him inside the city and provide a place where he may live among them.` |
| `20:4` | `ODV` | Break 7-word echo | `The person who fled to one of those cities must stop at the city gate entrance and explain his case to the local elders. They must admit him into the city, provide him with a place to stay, and allow him to live among them.` |
| `20:5` | `OLV` | Break echo; elevated legal cadence | `Should the avenger of blood come in pursuit, they shall not surrender the manslayer into his custody, for he struck down his neighbor unintentionally and bore no prior hatred toward him.` |
| `20:6` | `OLV` | Break ESV/NASB trial-and-return echo | `There he shall dwell until appearing before the congregation to be judged, and until the passing of the high priest serving during that era. Only then may the manslayer go home—returning to his own household inside the very city he fled.’ ”` |
| `20:9` | `OLV` | Break ESV/NASB closing echoes; keep `resident alien`, `avenger of blood`, `congregation` | `Such were the cities appointed for every son of Israel and for the resident alien dwelling in their midst: anyone who accidentally struck down a person could escape there and avoid dying at the avenger of blood’s hand prior to standing before the congregation.` |

---

## 4. Verification Checklist & Hard-Lock Results

- **Hyphenated Place-Name Consistency (`JOS 15–20`):** **`0` spelling or hyphenation discrepancies** across all 6 chapters (`JOS 15` checked read-only). `18:16` `OLV` now aligns with `15:8` `OLV` on `Valley of Ben-hinnom`.
- **Divine Name (`H3068`):** Strictly **`12 / 12 / 12 / 12`** (`ch_16`: 0, `ch_17`: 3, `ch_18`: 6, `ch_19`: 2, `ch_20`: 1); **`0` all-caps `LORD`**.
- **`16:5` `H5945` (`עֶלְיוֹן`):** Strictly **`Upper Beth-horon`** across all 3 tiers (`0` *Most High*).
- **All `8` *Ketiv/Qere* Verses (`9` Pairs):** `16:3, 18:12, 18:14, 18:19 [2×], 18:24, 19:22, 19:29, 20:8` verified following *Qere* in primary tiers and preserving both `Ketiv` and `Qere` in `exegetical_note`.
- **All `17` Pass 2A Surgical Note Edits:** **`100%` preserved untouched** (including `brief_JOS.md` removal in `17:17–18` and Swete LXX addition in `20:8`).
- **Prose, Quotes, Brackets & `ODV` Register:** `116 / 116` `is_poetry: false`; `0` `\n`; `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes; **100% balanced curly quotes** (`export_bible.check_curly_balance` returned `[]` on every tier and notes field across all 5 chapters); `0` stray `*`/`_` in notes (only technical key `has_lxx_text` in `20:1, 4–6`); `0` `shall` and `0` contractions in `ODV`.
- **Word-Ratio Bounds `[0.85, 4.20]`:** **`0` violations** across all `348` tier-verse cells (global range `[0.86, 3.25]`; `CH 16`: `[1.45, 2.80]`; `CH 17`: `[1.12, 3.25]`; `CH 18`: `[1.00, 2.38]`; `CH 19`: `[0.86, 2.57]`; `CH 20`: `[1.20, 2.24]`).
- **`export_bible.audit_ot_chapter` Gate:** **`0 errors, 0 warnings`** on `CH 16`, `CH 17`, `CH 18`, `CH 19`, and `CH 20`.
- **`auditor_model`:** Confirmed `""` on all 5 files (`ch_16.json`–`ch_20.json`).

---

## 5. Handoff Status
**Joshua 16–20 (`JOS 16–20`) PASS 2B: COMPLETE — READY FOR PASS 3 FINAL GATE & `auditor_model` STAMP.**
No out-of-scope files were modified.