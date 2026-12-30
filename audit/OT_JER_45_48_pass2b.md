# Pass 2B Literary & Clean-Room Audit — Jeremiah (`JER`) Chapters 45–48

- **Scope:** `JER 45–48` (`4` chapters, `87` verses: `9` prose / `78` poetry — Baruch colophon + Oracles Against the Nations: Egypt, Philistia, Moab)
- **Files Audited & Edited in Place:**
  - `json/ot/JER/ch_45.json` (`5` vv — `4` vv / `8` field edits)
  - `json/ot/JER/ch_46.json` (`28` vv — `22` vv / `27` field edits)
  - `json/ot/JER/ch_47.json` (`7` vv — `5` vv / `6` field edits)
  - `json/ot/JER/ch_48.json` (`47` vv — `37` vv / `40` field edits)
- **Total Pass 2B Surgical Edits:** **`68` verses / `81` field replacements** (`68` `OLV`, `12` `ODV`, `1` `exegetical_note`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`
- **Prior Report Preserved:** `audit/OT_JER_45_48_pass2a.md` — **ALL `5` Pass 2A edits preserved verbatim (`46:4, 48:22, 48:28, 48:31, 48:45 ODV`).**
- **`auditor_model` Status:** Kept `""` on all `4` chapters per Pass 2B protocol.

---

## 1. Quantitative, Lock & Verification Summary

| Check | Expected / Lock | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `87` vv (`5 + 28 + 7 + 47`) | `4` ch / `87` vv | PASS |
| Prose / Poetry Parity | `9` prose (`0` `\n`) / `78` poetry (`l_oav == l_olv == l_odv >= 2`) | Exact parity on all `87` vv | PASS |
| `H3068` (`33`) + `H3069` (`2`, `46:10` ×2) | **`35 / 35 / 35`** (`YHWH` / `Yahweh` / `Yahweh`) | **`35 / 35 / 35`** | PASS |
| All-caps `LORD` / `Lord GOD` | `0 / 0` | `0 / 0` | PASS |
| `H136 + H3069` (`46:10` ×2) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | Exact match ×2 | PASS |
| `H6635` (`צְבָאוֹת`) parity | **`6 / 6 / 6`** (`of hosts` / `of hosts` / `of armies`) | **`6 / 6 / 6`** | PASS |
| `45:5` `שָׁלָל` (`H7998`) harmonization | `OAV` `war-booty` / `OLV` `plunder` / `ODV` `plunder` | Harmonized with `JER 38:2` & `39:18` (note updated too; `ch_21.json` untouched) | PASS |
| Masoretic *Ketiv/Qere* | `9` vv / `11` pairs (`46:11`; `48:4, 5, 7×2, 18, 20×2, 21, 27, 44`) | `9/9` vv intact (`Ketiv` & `Qere` documented, primary tiers follow `Qere`) | PASS |
| All `5` Pass 2A edits preserved | `46:4, 48:22, 48:28, 48:31, 48:45 ODV` | `5/5` verified exact | PASS |
| `word_ratio` (`[0.85, 4.20]`) | `261` tier strings | `0` out of range | PASS |
| Curly quote balance (all tiers & notes) | `0` ASCII quotes; `100%` balanced `“ ”` & `‘ ’` | `ch 45`: `“2/2 ‘2/2`; `ch 46`: `“7/7 ‘0/0`; `ch 47`: `“3/3 ‘0/0`; `ch 48`: `“3/3 ‘5/5` | PASS |
| Hygiene Gates (`OLV`/`ODV`) | `0` `shall`/`behold`/`lest`/contractions/archaisms/`[...]`/`*`/`_`/doubled words/double spaces; `100%` NFC | `0` violations across all `87` vv | PASS |
| Remaining flagged echo triggers | `0` verbatim commercial echoes | `0` hits across all `19` tested phrases | PASS |
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on `ch. 45–48` | `errs=[], warns=[]` on all `4` ch | PASS |
| `verify_major_prophets.py JER` (`45–48`) | Only `4` expected `missing auditor_model` notices | ONLY `JER 45–48: missing auditor_model` (`0` other errors/warnings) | PASS |
| `auditor_model` field | Kept `""` on all `4` ch | `""` on all `4` ch | PASS |

---

## 2. Highlighted Priority Fixes (Clean-Room & Harmonization)

1. **`JER 45:5` (`שָׁלָל` / `H7998` + verbatim echo *seek great things for yourself*):**
   - Harmonized `OLV` and `ODV` (plus `exegetical_note` gloss) from `prize of war` → **`plunder`** to match **`JER 38:2`** and **`JER 39:18`** while keeping `OAV` **`war-booty`** (`JER 21:9` remains outside scope; `ch_21.json` was not modified).
   - Cleared the verbatim *seek great things for yourself / do not seek them* echo:
     - `OLV`: *“And as for you—are you striving for grand things for yourself? Do not strive for them! For look, I am about to bring calamity upon all flesh—declares Yahweh—yet I will grant you your own life as plunder in every place where you go.’ ”*
     - `ODV`: *“As for you, are you chasing after greatness for yourself? Stop looking for it! I am about to bring disaster on everyone alive, declares Yahweh, yet wherever you travel I will let you walk away with your own life as plunder.’ ”*
2. **`JER 46:27–28` (doublet comfort oracle — *fear not, O Jacob my servant / I am with you / discipline you in just measure*):**
   - Replaced verbatim commercial echoes in `OLV` and sharpened `ODV` while preserving MT’s repeated opening address across vv. 27–28 and the paired `אֶעֱשֶׂה כָלָה … לֹא־אֶעֱשֶׂה כָלָה` antithesis (*sweep … into utter ruin* / *wipe … out*).
3. **`JER 48:10` (*cursed is he who does the work of the Lord with slackness*):**
   - Cleared verbatim ESV phrasing in `OLV`: *“Cursed be whoever executes Yahweh’s task with negligence, / and cursed be whoever restrains his sword from drawing blood!”* (exact to `רְמִיָּה II` and Swete LXX `ἀμελῶς`), and refined `ODV` (`halfheartedly`).
4. **`JER 48:11` (*Moab has been at ease from his youth*):**
   - De-echoed both `OLV` (*“Untroubled has Moab rested since his early years, / left quiet upon his own lees … his original tang lingers in him, and his bouquet has never altered.”*) and `ODV` (*“Moab has enjoyed an easy life since his earliest days, / like wine left sitting undisturbed on its sediment…”*), achieving crisp three-register viticultural separation (`dregs` / `lees` / `sediment`).
5. **`JER 48:47` (*restore the fortunes of Moab in the latter days / Thus far is the judgment of Moab*):**
   - De-echoed both `OLV` (*“Yet in days still ahead I will turn back Moab’s fortunes—declares Yahweh.” / Here concludes the verdict upon Moab.”*) and `ODV` (*“Yet in the years to come I will rebuild Moab’s fortunes, declares Yahweh.” / This closes the judgment pronounced against Moab.”*).

---

## 3. Itemized Edits by Chapter

### `ch_45.json` (`4` verses / `8` field replacements)

| Ref | Field | After (Clean-Room Final) | Rationale |
|---|---|---|---|
| `45:1` | `OLV` | `The word that Jeremiah the prophet spoke to Baruch son of Neriah when he recorded these words on a scroll at Jeremiah’s dictation, in the fourth year of Jehoiakim son of Josiah, king of Judah:` | Breaks `when he wrote these words` overlap |
| `45:3` | `OLV` | `You have said, ‘Woe to me now! For Yahweh has heaped grief upon my pain; I am spent from my groaning, and no rest have I found.’ ”` | Clears *added grief to my pain / worn out with my groaning / found no rest* echo |
| `45:3` | `ODV` | `You have cried out, ‘Oh, woe to me! Yahweh has piled grief on top of my pain. I am exhausted from groaning, and I can find no relief.’ ”` | Replaces KJV *Woe is me!* idiom in contemporary tier |
| `45:4` | `OLV` | `“Thus you are to speak to him, ‘Thus says Yahweh: Look, what I have built I am tearing down, and what I have planted I am pulling up—indeed, this entire land.` | Clearer separation from `ODV` and ESV phrasing |
| `45:4` | `ODV` | `“Tell him this: ‘Here is what Yahweh says: I am pulling down everything I built, and I am uprooting everything I planted—yes, throughout the whole land.` | Fresh contemporary register, zero echo |
| `45:5` | `OLV` | `And as for you—are you striving for grand things for yourself? Do not strive for them! For look, I am about to bring calamity upon all flesh—declares Yahweh—yet I will grant you your own life as plunder in every place where you go.’ ”` | Clears *seek great things for yourself* echo + harmonizes `plunder` (`38:2, 39:18`) |
| `45:5` | `ODV` | `As for you, are you chasing after greatness for yourself? Stop looking for it! I am about to bring disaster on everyone alive, declares Yahweh, yet wherever you travel I will let you walk away with your own life as plunder.’ ”` | Clears echo + harmonizes `walk away with your own life as plunder` (`38:2, 39:18`) |
| `45:5` | `note` | `‘your own life as plunder / war-booty’` | Keeps apparatus note aligned with harmonized tiers |

### `ch_46.json` (`22` verses / `27` field replacements; `46:4` Pass 2A note preserved)

| Ref | Field(s) | Key Change Summary |
|---|---|---|
| `46:3` | `OLV` | *Prepare buckler and shield, and advance to battle* → `Array buckler and tower shield, / and step forward to the fight!` |
| `46:4` | `OLV` | *Harness the horses, mount up, O horsemen … polish the spears* → `Harness the chargers and mount, O riders! / Hold your posts with helmets fitted; / burnish the lances, buckle on your mail!` (`exegetical_note` Pass 2A edit untouched) |
| `46:5` | `OLV`, `ODV` | De-echoed `Why do I see this? Dismayed, they recoil … race away in full flight`; `ODV` tightened to `bolt in panic without even looking back` (preserves watchword `Terror on every side!`) |
| `46:6` | `OLV` | De-echoed *Let not the swift flee away … stumbled and fallen* → `Let no swift runner slip away, / nor any champion break free! / Northward, along the bank of the Euphrates, / they stumble and collapse.` |
| `46:7` | `OLV`, `ODV` | De-echoed verbatim *Who is this rising like the Nile* → `OLV`: `climbing high … streams whose waters churn and heave`; `ODV`: `cresting like the flooded Nile … wild waters boil over their banks` |
| `46:8` | `OLV` | Matched v. 7 (`Egypt climbs high … engulf the earth; / I will lay waste the city and all who live within it!`), preserving collective singular `עִיר` |
| `46:9` | `OLV` | De-echoed *skilled in bending the bow* → `who bear the shield, / and the Ludim, who draw and bend the bow!` |
| `46:10` | `OLV` | Preserved `Lord Yahweh of hosts` ×2; de-echoed *avenge himself on his foes / drink its fill of their blood* → `to demand redress from his foes … quenching its thirst in their blood … claims a sacrifice / in the northern country, beside the Euphrates.` |
| `46:11` | `OLV` | De-echoed *Go up to Gilead and fetch balm … multiplied medicines* → `Journey up to Gilead and gather balm … To no avail you multiply your remedies; / no new flesh will knit over your wound.` (illuminating `תְּעָלָה II`) |
| `46:12` | `OLV` | De-echoed *nations have heard of your shame … warrior has stumbled* → `hear of your disgrace, / and your piercing cry fills the earth; / for champion trips against champion, / and the two of them collapse together.` |
| `46:14` | `OLV` | De-echoed *Declare it in Egypt … Take your stand* → `Broadcast it in Egypt, sound it out in Migdol; / announce it … Stand firm and brace yourselves, / for a sword has consumed everything around you!` |
| `46:15` | `OLV` | De-echoed *mighty ones been swept away … thrust them down* → `Why are your champions swept headlong? / They could not hold firm, for Yahweh hurled them down!` |
| `46:16` | `OLV` | De-echoed *made many stumble … back to our own people … land of our birth* → `multiplied their stumbling until each crashed into his neighbor … return to our kindred / and to our native soil, / to escape the oppressing sword!` |
| `46:19` | `OLV` | De-echoed *Pack your baggage for exile* and restored fire imagery of `וְנִצְּתָה` → `Gather your gear for banishment … blackened by fire, with none left to live there.` |
| `46:21` | `OLV` | De-echoed *turned and fled together … day of their calamity* → `hired soldiers … fattened calves in the stall … wheel about and flee as one, unable to keep their footing, / because their day of ruin has overtaken them, / the appointed hour of their reckoning.` |
| `46:22` | `OLV` | Minor polish: `like woodcutters` → `like fellers of timber.` |
| `46:23` | `OLV` | De-echoed *impenetrable though it be* → `unfathomable though it stands, / for they are thicker than locusts, / beyond all numbering.` |
| `46:24` | `OLV` | De-echoed *put to shame … handed over to a people from the north* → `Daughter Egypt stands disgraced, / surrendered to the grasp of a northern nation.` |
| `46:25` | `OLV` | De-echoed *bringing punishment on Amon of Thebes* → `Thus announces Yahweh of hosts, the God of Israel: / “Look, I am calling to account Amon of Thebes and Pharaoh, / Egypt with her deities and her monarchs— / yes, Pharaoh himself and every soul relying on him.` |
| `46:26` | `OLV`, `ODV` | De-echoed *seek their life … inhabited as in days of old* → `OLV`: `hunt their lives … officials … settled again as in bygone days`; `ODV`: `just as she once was long ago` |
| `46:27` | `OLV`, `ODV` | **Major de-echo:** `OLV`: `“Yet you—have no fear, my servant Jacob, / and do not lose heart, O Israel! / For look, I am rescuing you from far off, / and your offspring from their captive country. / Jacob will come home to stillness and untroubled calm, / with none left to startle him.` `ODV`: `“So do not let fear grip you, my servant Jacob, / and do not panic, Israel! …` |
| `46:28` | `OLV`, `ODV` | **Major de-echo:** `OLV`: `Have no fear, my servant Jacob—declares Yahweh— / for I myself am with you. / I will sweep every nation where I banished you into utter ruin, / yet you I will never sweep into utter ruin. / I will correct you as justice demands, / yet I will never declare you guiltless.”` `ODV`: `Do not let fear grip you … right here with you … wipe out … correct you fairly and with restraint` |

### `ch_47.json` (`5` verses / `6` field replacements)

| Ref | Field(s) | Key Change Summary |
|---|---|---|
| `47:2` | `OLV` | De-echoed *waters are rising from the north … all that fills it* → `waters swell from the north to form an overflowing wadi; / they will overflow the land and everything within it, the city and all who inhabit it. / Humanity will cry aloud, and every dweller in the land will wail` |
| `47:4` | `OLV` | De-echoed *day that is coming to devastate … remnant from the coastland of Caphtor* → `on account of the day approaching to ruin all the Philistines, / and to sever from Tyre and Sidon every last ally left alive; / for Yahweh is laying waste the Philistines, / the remnant of Caphtor’s island shore.` |
| `47:5` | `OLV` | De-echoed *Baldness has come upon Gaza* & restored exact `עִמְקָם` (`valley`) → `Gaza’s head is shorn bare; / Ashkelon has fallen silent! O remnant of their valley, / how long will you keep cutting your flesh?”` |
| `47:6` | `OLV`, `ODV` | De-echoed *rest and be still* → `OLV`: `how long before you cease? / Withdraw into your scabbard; / take your rest and fall silent!`; `ODV`: `finally halt? / Slip back into your sheath— / settle down and stay quiet!` |
| `47:7` | `OLV` | De-echoed *How can it be quiet when Yahweh has given it a charge* → `“How can it cease when Yahweh has issued his command? / Against Ashkelon and along the ocean coast— / there he has directed it!”` |

### `ch_48.json` (`37` verses / `40` field replacements; Pass 2A edits at `48:22, 28, 31, 45 ODV` preserved)

| Ref | Field(s) | Key Change Summary |
|---|---|---|
| `48:1` | `OLV` | `devastated … disgraced and seized … lofty citadel lies shamed and dismayed` |
| `48:2` | `OLV` | De-echoed *cut her off from being a nation* → `Gone is the proud praise of Moab! … devise ruin … erase her as a nation! … fall hushed; / the sword will stalk close behind you.` |
| `48:5` | `OLV` | Replaced *continual weeping* with exact Hebrew repetition `with weeping upon weeping` |
| `48:7` | `OLV` | `relied on your own works and your treasure-houses … taken captive … depart into banishment … priests and princes together` |
| `48:8` | `OLV` | `A ravager will sweep against every town, / no town escaping his hand; / the valley will perish, and the tableland be ruined, / just as Yahweh declared.` |
| `48:9` | `OLV` | `Grant wings to Moab, / so that soaring she may escape; / her cities will turn into barren wastes, / with no resident left within them.` |
| `48:10` | `OLV`, `ODV` | **Major de-echo:** `OLV`: `Cursed be whoever executes Yahweh’s task with negligence, / and cursed be whoever restrains his sword from drawing blood!`; `ODV`: `carries out Yahweh’s work halfheartedly` |
| `48:11` | `OLV`, `ODV` | **Major de-echo:** `OLV`: `Untroubled has Moab rested since his early years, / left quiet upon his own lees … original tang lingers … bouquet has never altered.`; `ODV`: `easy life since his earliest days … undisturbed on its sediment` |
| `48:12` | `OLV` | `they will drain out his flasks / and shatter his clay jars.` |
| `48:13` | `OLV` | De-echoed *ashamed of Chemosh … house of Israel was ashamed of Bethel* → `hang his head in shame over Chemosh, / just as Israel’s house was shamed by Bethel, the ground of their trust.` |
| `48:16` | `OLV` | De-echoed *calamity of Moab is near at hand* → `Moab’s downfall draws swiftly near, / his disaster hurrying on apace.` |
| `48:17` | `OLV` | `Lament for him, all his surrounding neighbors … How snapped is the staff of power, / that scepter of splendor!` |
| `48:18` | `OLV` | `Descend from your splendor and sit upon thirsty earth, / O daughter Dibon, once enthroned! … ravager … demolished your walled forts.` |
| `48:19` | `OLV` | `Take your post by the highway and watch, / O dweller in Aroer! / Stop the man in flight and the woman escaping; / question them, ‘What has come about?’` |
| `48:20` | `OLV` | `Moab hangs disgraced, for she is crushed! / Raise a wail and shout aloud! / Sound the tidings along the Arnon / that Moab lies in ruins!` |
| `48:25` | `OLV` | De-echoed *horn of Moab is cut off* → `Moab’s horn has been hewn away, / his arm snapped in two—declares Yahweh.` |
| `48:26` | `OLV` | De-echoed *wallow in his vomit* → `Steep him in drink, for he magnified himself against Yahweh! / Let Moab sprawl in his own vomit, / becoming in turn an object of mockery.` |
| `48:27` | `OLV` | `Did you not hold Israel up to mockery? / Was he ever discovered among thieves … wag your head in disdain?` |
| `48:28` | `OLV` | `Forsake your towns and shelter among the crags, / O dwellers in Moab! / Make your nest like a dove / on the sheer walls above a chasm’s mouth.` (`exegetical_note` Pass 2A edit untouched) |
| `48:29` | `OLV` | De-echoed verbatim *We have heard of the pride of Moab* → `Reports have reached us of Moab’s pride—how swollen his pride!— / his high bearing, his majesty, his arrogance, / and the haughty lift of his heart.` |
| `48:30` | `OLV` | `I myself know his furious insolence … empty claims ring hollow; / nothing true has come of his deeds.` |
| `48:32` | `OLV` | De-echoed *More than for Jazer* → `Deeper than Jazer’s tears I weep for you … trailing shoots stretched across the sea, / creeping all the way to Jazer’s waters … summer harvest and your ripened grapes a ravager has fallen.` |
| `48:33` | `OLV` | De-echoed *Joy and gladness are swept away* → `Gladness and delight are stripped away / from the fruitful orchard and from Moab’s land. / I have stilled the wine inside the presses; / no treaders raise their joyful call—the shout ringing out is no vintage shout!` |
| `48:34` | `OLV` | `Heshbon’s cry carries to Elealeh, swelling to Jahaz as their voices rise; / from Zoar onward to Horonaim and Eglath-shelishiyah, / for even the waters of Nimrim / will turn into barren wastes.` |
| `48:35` | `OLV` | `I will silence in Moab—declares Yahweh— / every worshiper ascending a high place and offering smoke to his gods.` |
| `48:36` | `OLV` | `Therefore my heart throbs for Moab like reed pipes, / and like mourning flutes it aches for the people of Kir-heres; / for all the surplus they gathered has vanished.` |
| `48:37` | `OLV` | `Every head stands shorn, every beard trimmed bare; / gashes mark every hand, / and sackcloth wraps every waist.` |
| `48:38` | `OLV` | De-echoed *nothing but lamentation* → `Atop every roof in Moab and through her open squares, only mourning sounds; / for I have dashed Moab to pieces like an unwanted vessel— / declares Yahweh.` |
| `48:39` | `OLV` | De-echoed *turned his back in shame* & highlighted `עֹרֶף` (`neck`) → `How crushed she lies! Listen to their wailing! / How Moab turns away his neck in disgrace! / Moab is now a byword of mockery and dread / to every people surrounding him!”` |
| `48:40` | `OLV` | `Like a hunting eagle he dives / and stretches his wings wide over Moab.` |
| `48:41` | `OLV` | De-echoed *like the heart of a woman in labor* → `The towns fall captive, the mountain forts are overtaken; / in that day the courage of Moab’s fighting men will falter / like the heart of a woman in childbirth.` |
| `48:42` | `OLV` | `Moab will be blotted out as a people, / because he dared to swell high against Yahweh.` |
| `48:43` | `OLV` | `Terror, pit, and snare / close in on you, O dweller in Moab!—declares Yahweh.` |
| `48:44` | `OLV` | `The fugitive racing from terror will tumble into the pit, / and the survivor scrambling out of the pit will snag in the snare; / for I bring upon Moab the appointed year of their accounting— / declares Yahweh.` |
| `48:45` | `OLV` | `Beneath Heshbon’s shadow exhausted fugitives come to a halt; / for a fire blazed out of Heshbon, a flame from the midst of Sihon; / it has consumed Moab’s forehead / and the crown of the sons of uproar.` (`ODV` Pass 2A edit `from the midst of Sihon!` preserved exact) |
| `48:46` | `OLV` | `The people of Chemosh are lost! / Your sons have been dragged into captivity, / and your daughters into captive exile.` |
| `48:47` | `OLV`, `ODV` | **Major de-echo:** `OLV`: `Yet in days still ahead I will turn back Moab’s fortunes—declares Yahweh.” / Here concludes the verdict upon Moab.`; `ODV`: `Yet in the years to come I will rebuild Moab’s fortunes, declares Yahweh.” / This closes the judgment pronounced against Moab.` |

---

## 4. Cross-Book Follow-Up Note (Out of Scope for This Batch)

- **`JER 21:9` `שָׁלָל` (`H7998`):** Currently reads `prize of war` in `OLV`/`ODV`, whereas `JER 38:2`, `39:18`, and now `45:5` all align on **`plunder`** (`OAV` `war-booty` 4/4). Left untouched per instruction to stay inside `ch_45..48`.
- **`JER 48:40–41` / `49:22` and `JER 48:47` / `49:6, 39`:** Checked against `ch_49.json`; `ch_49.json` was not modified in this batch.
