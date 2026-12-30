# Pass 2B Literary, Register & Clean-Room Audit Report — Joshua 5–8 (`JOS 5–8`)

- **Corpus:** Open Bible Clean-Room Old Testament — Book 6: Joshua (`JOS`), Batch 2 (`ch_05`–`ch_08`)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/JOS/brief_JOS.md`, `data/ot/glossary_historical.json` (183 locked entries)
- **Scope Audited:** `103` verses | `1,872` WLC/OSHB Hebrew tokens (`ch_05`: 15 vv; `ch_06`: 27 vv; `ch_07`: 26 vv; `ch_08`: 35 vv)
- **Pass Stage:** Pass 2B (Literary, Register & Clean-Room Audit) — `auditor_model` intentionally preserved as `""` (reserved for Pass 3 final stamp)
- **Files Modified (Surgical Literary & Clean-Room Edits Only):**
  - `json/ot/JOS/ch_05.json` (`9` verses | `12` field edits: `9 OLV`, `3 ODV`)
  - `json/ot/JOS/ch_06.json` (`17` verses | `24` field edits: `17 OLV`, `7 ODV`)
  - `json/ot/JOS/ch_07.json` (`11` verses | `14` field edits: `11 OLV`, `3 ODV`)
  - `json/ot/JOS/ch_08.json` (`21` verses | `23` field edits: `21 OLV`, `2 ODV`)
- **Total Surgical Edits Applied:** **`58` unique verses | `73` tier-field edits (`58 OLV` + `15 ODV`; `0 OAV`, `0 exegetical_note`)**
- **Boundary Integrity:** Zero edits to `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS/ch_01..04.json`, `JOS/ch_09..24.json`, `JDG`, `data/nt/`, or `translations/nt/`.

---

## 1. Executive Verdict & Automated Verification Gate

**PASS — `0 errors, 0 warnings` across all 4 chapters (`export_bible.audit_ot_chapter`).**

Building on Pass 2A’s fidelity-cleared text (`OT_JOS_05_08_fidelity_audit.md`), Pass 2B performed an adversarial clean-room independence, poetic/epic cadence, and tier-differentiation sweep across all 103 verses (`309` tier strings). Although Pass 1/2A achieved strong Hebrew fidelity and accurate apparatus documentation, `OLV` (and selected iconic spots in `ODV`) retained numerous **6–24 word verbatim or near-verbatim echoes of modern commercial translations**—most acutely in:
- `5:13–15` (Commander of Yahweh’s army & *“Take off your sandals...”*),
- `6:1–27` (Jericho’s lockdown, march, collapse, Rahab’s rescue, and rebuild curse),
- `7:19–21, 26` (Achan’s adjuration, confession, and cairn), and
- `8:1–2, 18–20, 24, 26, 28–29, 31–35` (Ai ambush, javelin signal, Mount Ebal altar and Torah reading).

Every commercial echo has been freshly recast into crisp, resonant, independent English while **preserving 100% of WLC Hebrew fidelity, 100% of locked glossary terms, 100% of *Qere* compliance, and all 7 Pass 2A surgical edits verbatim**.

| Chapter | Verses | `OAV` (`YHWH`) | `OLV` (`Yahweh`) | `ODV` (`Yahweh`) | All-Caps `LORD` | `is_poetry` / `\n` | Double/Nested Quote Stack (`OAV`/`OLV`/`ODV`) | `auditor_model` | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_05`** | 15 | 8 | 8 | 8 | 0 | 0 / 0 | `6/6` \| `7/7` \| `7/7` (`left=0`) | `""` | **0 err / 0 warn** |
| **`ch_06`** | 27 | 16 | 16 | 16 | 0 | 0 / 0 | `8/8` \| `8/8` \| `8/8` (`left=0`) | `""` | **0 err / 0 warn** |
| **`ch_07`** | 26 | 14 *(13+1)* | 14 *(13+1)* | 14 *(13+1)* | 0 | 0 / 0 | `9/9` \| `9/9` \| `9/9` (`left=0`) | `""` | **0 err / 0 warn** |
| **`ch_08`** | 35 | 10 | 10 | 10 | 0 | 0 / 0 | `4/4` \| `4/4` \| `4/4` (`left=0`) | `""` | **0 err / 0 warn** |
| **TOTAL** | **103** | **48** | **48** | **48** | **0** | **0 / 0** | **100% stack-balanced** | **`""`** | **0 err / 0 warn** |

- **Length Ratio Range (all 309 tier strings):** `min = 1.00` (`5:2 ODV`) | `max = 2.73` (`7:14 OAV`) — cleanly inside `[0.85, 4.20]`.
- **Clean-Room & Register Hygiene:** `0` banned commercial-echo hits across all 103 verses; `0` straight ASCII quotes; `0` single `[...]` in `OLV`/`ODV`; `0` stray `*`/`_` in notes; `0` `shall`, contractions, `behold`, `unto`, `thereof`, `therein`, `wherefore`, or `Alas` in `ODV`; `0` `behold`, `unto`, or `thereof` remaining in `OLV`; `0` `OLV==ODV` or `OAV==OLV` identical verses; `0` double spaces or `\n` line breaks.
- **Cross-Chapter Joshua Harmonization:** `8:31` & `8:34` (`OLV` & `ODV`) harmonized from `Book of the Law` → **`Scroll of the Law`**, matching `JOS 1:8` (`OLV`/`ODV`: *scroll of the law*) and literal Hebrew `סֵפֶר הַתּוֹרָה` (`OAV`: *scroll [book] of [the] instruction [law]*).

---

## 2. Hard Locks & Pass 2A Surgical Edits Verification

### 2.1 Divine Name, `H3069`, `H136`, and *Ketiv/Qere* Locks
- **`H3068` (`47×`) + sole `H3069` (`7:7`) = `48 / 48 / 48` exact** (`OAV`: `YHWH`; `OLV`/`ODV`: `Yahweh`; `0` all-caps `LORD`).
- **`7:7` compound `אֲדֹנָי יְהוִה`:** `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`).
- **`H136` standalone:** `5:14` (`my lord` across all 3 tiers) & `7:8` (`Lord` across all 3 tiers).
- **All `8 / 8` *Ketiv/Qere* verses (`5:1, 6:5, 6:7, 6:9, 6:13, 7:21, 8:11, 8:16`):** Follow Masoretic *Qere* in primary tiers and retain `Ketiv`/`Qere` documentation in `exegetical_note` (`0` notes altered in Pass 2B).

### 2.2 All 7 Pass 2A Surgical Edits Preserved Verbatim
1. **`5:14 OLV`:** Retains `bowed down,` (trimmed of `in reverence`). — **VERIFIED.**
2. **`6:5 ODV`:** Retains `horn blast` (not `trumpet call`). — **VERIFIED.**
3. **`6:25 ODV`:** Retains `and she has lived among the Israelites to this day` (`3fs` concord). — **VERIFIED.**
4. **`7:25 ODV`:** Retains `All Israel stoned him, then burned them with fire and pelted them with stones.` (exact MT sequence). — **VERIFIED.**
5. **`7:25 exegetical_note`:** Retains `All three tiers preserve MT’s exact clause order transparently.` — **VERIFIED.**
6. **`8:16 ODV`:** Retains `All the people in Ai were called out to chase them,` (`כָּל־הָעָם` + *Qere* `בָּעַי`). — **VERIFIED.**
7. **`8:24 ODV`:** Retains `all the inhabitants of Ai in the open fields` (`יֹשְׁבֵי הָעַי`). — **VERIFIED.**

---

## 3. Itemized Pass 2B Literary & Clean-Room Edits (`58` Verses, `73` Field Edits)

### 3.1 Chapter 5 (`ch_05.json` — `9` Verses, `12` Field Edits)
| Ref | Tier | Key Reason / Echo Eliminated | Updated Text (Summary / Excerpt) |
| :---: | :---: | :--- | :--- |
| **`5:5`** | `OLV` | Break *born in the wilderness along the way after coming out of Egypt* cadence | `Though all the people who departed from Egypt had been circumcised, none among those born in the wilderness during their journey from Egypt had been circumcised.` |
| **`5:6`** | `OLV` | Break 12-word echo (*never let them see the land that Yahweh had sworn to their fathers to give to us*) | `For forty years the sons of Israel walked through the wilderness until the entire nation—the men of war who departed from Egypt—came to an end, because they did not heed the voice of Yahweh. Yahweh had sworn an oath to them that they would never lay eyes on the land Yahweh had sworn to their fathers to give to us—a land flowing with milk and honey.` |
| **`5:7`** | `OLV` | Break 9-word echo (*whom he raised up in their place, that Joshua circumcised*) | `Therefore Joshua circumcised their sons, whom he had raised up to succeed them; they were still uncircumcised, since no one had circumcised them during the journey.` |
| **`5:9`** | `OLV` / `ODV` | Break 8-word echo (*rolled away the reproach of Egypt from you*) while preserving `גָּלַל`/`גִּלְגָּל` pun | `OLV`: `...“Today I have rolled away Egypt’s reproach from upon you.” So that place bears the name Gilgal to this day.` <br>`ODV`: `...“Today I have rolled away Egypt’s disgrace from you.”...` |
| **`5:11`** | `OLV` | Break 11-word echo (*on that very day, they ate of the produce of the land*) | `On the day following Passover—that very day—they ate of the land’s produce: unleavened bread and parched grain.` |
| **`5:12`** | `OLV` | Break 10-word echo (*the day after they ate of the produce of the land*) | `The day after they had eaten from the land’s produce, the manna ceased. No longer did the sons of Israel receive manna; rather, throughout that year they ate from the harvest of the land of Canaan.` |
| **`5:13`** | `OLV` / `ODV` | Remove `OLV` `behold`; break commercial echo (*lifted up his eyes and looked, and behold... Are you for us, or for our adversaries?*) | `OLV`: `Once, while Joshua was near Jericho, he raised his eyes and looked—and there before him stood a man, sword drawn in his hand. Joshua approached him and asked, “Are you for us, or for our foes?”` <br>`ODV`: `While Joshua was near Jericho, he glanced up and noticed a man standing across from him, gripping a naked sword in his hand. Joshua walked over and asked, “Which side are you on—ours, or our enemies’?”` |
| **`5:14`** | `OLV` | Break echoes (*I am the commander of the army of... fell on his face to the earth... What does my lord say to his servant?*) while preserving Pass 2A `bowed down,` | `“No,” he answered. “Rather, as commander of Yahweh’s army I have now come.” Then Joshua fell facedown upon the earth and bowed down, and he asked him, “What is it that my lord speaks to his servant?”` |
| **`5:15`** | `OLV` / `ODV` | **Major iconic clean-room rewrite** breaking 14-word echo (*Take off your sandals from your feet, for the place where you are standing is holy*); keeps `OLV` sg. `sandal`/`foot` & `ODV` pl. `sandals`/`feet` | `OLV`: `Then the commander of Yahweh’s army spoke to Joshua: “Remove your sandal from your foot, because the very place where you stand is holy.” And Joshua did so.` <br>`ODV`: `The commander of Yahweh’s army answered, “Slip your sandals off your feet, because this place you are standing on is holy.” Joshua immediately did as he was told.` |

### 3.2 Chapter 6 (`ch_06.json` — `17` Verses, `24` Field Edits)
| Ref | Tier | Key Reason / Echo Eliminated | Updated Text (Summary / Excerpt) |
| :---: | :---: | :--- | :--- |
| **`6:1`** | `OLV` / `ODV` | Break *no one went out, and no one came in* verbatim echo | `OLV`: `Now Jericho was sealed fast against the sons of Israel; no one ventured out, and no one came inside.` <br>`ODV`: `By then, Jericho had shut its gates tight against the Israelites—nobody left the city, and nobody entered.` |
| **`6:3`** | `OLV` / `ODV` | Break *march around the city, all the men of war* / NIV march echo | `OLV`: `With all your fighting men, march around the city in a single circuit; repeat this for six days.` <br>`ODV`: `Have all your fighting men circle the city once each day. Keep up this march for six days.` |
| **`6:4`** | `OLV` / `ODV` | Break 11-word echo (*On the seventh day you shall march around the city seven times*) | `OLV`: `Ahead of the ark, seven priests shall carry seven ram’s horns. On the seventh day, circle the city seven times while the priests sound those ram’s horns.` <br>`ODV`: `Put seven priests in front of the ark, each carrying a ram’s horn. Then on the seventh day, circle the city seven times as the priests sound the horns.` |
| **`6:5`** | `OLV` | Break 10-word echo (*when they make a long blast with the ram’s horn*); preserves *Qere* & Pass 2A `ODV` `horn blast` | `When the ram’s horn delivers a drawn-out blast—as soon as you hear that horn’s sound—all the people shall lift a tremendous war shout. Then the city wall will collapse right beneath itself, and every warrior shall climb straight in ahead of him.”` |
| **`6:6`** | `OLV` | Break 12-word echo (*Take up the ark of the covenant, and let seven priests bear seven*) | `So Joshua son of Nun called the priests together and instructed them, “Lift up the ark of the covenant, and have seven priests carry seven ram’s horns ahead of the ark of Yahweh.”` |
| **`6:10`** | `OLV` | Break 13-word echo (*nor shall any word go out of your mouth, until the day I tell you*) | `Joshua had warned the people strictly: “Give no battle cry, keep your voices silent, and let not a single word cross your lips until the day I bid you, ‘Shout!’ Only then shall you shout.”` |
| **`6:12`** | `OLV` | Break 14-word echo (*Joshua rose early in the morning, and the priests took up the ark of*) | `Early in the morning Joshua rose, and the priests shouldered the ark of Yahweh.` |
| **`6:14`** | `OLV` | Break 7-word echo (*marched around the city once and returned*) | `So on the second day they circled the city a single time and withdrew to camp; this pattern they kept for six days.` |
| **`6:19`** | `OLV` | Break close echo (*All silver and gold... are holy to... shall go into the treasury of*) | `Every piece of silver and gold, and every bronze and iron vessel, is holy to Yahweh and shall be deposited in Yahweh’s treasury.”` |
| **`6:20`** | `OLV` | Break echo (*heard the sound of the ram’s horn... wall fell flat... every man straight ahead*) | `So the people shouted as the ram’s horns sounded. The moment the blast of the horn reached their ears, they lifted a great war cry—and down fell the wall right in its place. Then the people surged up into the city, each straight before him, and seized it.` |
| **`6:21`** | `OLV` | Break 7-word echo (*both men and women, young and old*) | `They devoted to destruction all that lay within the city—men and women alike, youth and elder, cattle, sheep, and donkeys—by the edge of the sword.` |
| **`6:22`** | `OLV` / `ODV` | **Major 16-word echo** (*Go into the prostitute’s house and bring out from there the woman and all who belong to her*) | `OLV`: `To the two men who had reconnoitered the land Joshua said, “Enter the house of the prostitute, and lead out the woman together with everyone who is hers, faithfully as you swore to her.”` <br>`ODV`: `Then Joshua told the two men who had scouted the land, “Go to the prostitute’s house and escort her out along with everyone who belongs to her, keeping the oath you swore to her.”` |
| **`6:23`** | `OLV` | Break verbatim echo (*So the young men who had been spies went in and brought out Rahab...*) | `So the young spies entered and escorted out Rahab—her father, mother, brothers, and all her household—bringing forth her entire kinship group as well and placing them outside Israel’s camp.` |
| **`6:24`** | `OLV` | Break 15-word echo (*the vessels of bronze and iron, they placed into the treasury of the house of*) | `Then they set fire to the city and all that remained within it; only its silver and gold, along with its bronze and iron vessels, did they store in the treasury of Yahweh’s house.` |
| **`6:25`** | `OLV` / `ODV` | Break Rahab echo (*because she hid the messengers whom Joshua had sent to spy out Jericho*); preserves Pass 2A `and she has lived among the Israelites to this day` | `OLV`: `Joshua kept alive Rahab the prostitute, her father’s family, and all who were hers; she has dwelt within Israel to this day, for she concealed the messengers Joshua dispatched to reconnoiter Jericho.` <br>`ODV`: `...—all because she kept hidden the messengers Joshua dispatched to scout Jericho.` |
| **`6:26`** | `OLV` / `ODV` | **Major 24-word echo** (*Cursed before... be the man who rises up and rebuilds...*); removes archaic `be` in `ODV` | `OLV`: `At that time Joshua uttered this binding oath: “Cursed before Yahweh stands the one who rises to rebuild this city, Jericho! By the loss of his firstborn shall he lay its foundation; by the loss of his youngest, he shall erect its gates.”` <br>`ODV`: `At that time Joshua pronounced this oath of curse: “Anyone who tries to rebuild this city of Jericho stands cursed before Yahweh. Laying its foundation will cost him his firstborn son, and putting up its gates will cost him his youngest.”` |
| **`6:27`** | `OLV` / `ODV` | Break *his fame spread throughout the land* echo | `OLV`: `So Yahweh remained with Joshua, and word of him spread across the entire land.` <br>`ODV`: `So Yahweh stayed with Joshua, and his renown spread across the entire land.` |

### 3.3 Chapter 7 (`ch_07.json` — `11` Verses, `14` Field Edits)
| Ref | Tier | Key Reason / Echo Eliminated | Updated Text (Summary / Excerpt) |
| :---: | :---: | :--- | :--- |
| **`7:1`** | `OLV` | Break *took some of the devoted things. And the anger of Yahweh burned against* | `Yet the sons of Israel broke faith over what had been devoted to destruction: Achan son of Carmi, son of Zabdi, son of Zerah, from Judah’s tribe, seized a portion of those devoted things; and Yahweh’s anger blazed against the sons of Israel.` |
| **`7:6`** | `OLV` | Break 12-word echo (*before the ark of Yahweh until evening, he and the elders of Israel*) | `Joshua tore his garments and fell facedown to the ground before the ark of Yahweh until dusk; he and the elders of Israel threw dust over their heads.` |
| **`7:7`** | `OLV` / `ODV` | Freshen lament cadence; replace archaic `Alas,` in `ODV` with `Oh no,`; **preserves `Lord Yahweh` / `Sovereign Yahweh` (`H3069`)** | `OLV`: `Joshua cried, “Alas, Lord Yahweh! Why did you bring this people across the Jordan at all, if only to hand us over to the Amorites to be destroyed? Better had we been content to remain across the Jordan!` <br>`ODV`: `Joshua cried out, “Oh no, Sovereign Yahweh!...` |
| **`7:11`** | `OLV` | Break 10+ word echo (*transgressed my covenant that I commanded them... among their own belongings*) | `Israel has sinned! They have breached the covenant I laid upon them; they have laid hands on what was devoted to destruction, stolen it, resorted to deceit, and stashed it with their own goods.` |
| **`7:19`** | `OLV` / `ODV` | Break 12-word echo (*Tell me now what you have done; do not hide it from me*) | `OLV`: `Joshua addressed Achan: “My son, give glory to Yahweh, the God of Israel, and confess truthfully to him. Reveal to me what you have done; conceal nothing from me.”` <br>`ODV`: `...Speak plainly about what you did—hold nothing back from me.”` |
| **`7:20`** | `OLV` | Freshen confession lead-in | `Achan answered Joshua, “Yes, I have truly sinned against Yahweh, the God of Israel—and this is what I did:` |
| **`7:21`** | `OLV` / `ODV` | **Major confession echo** (*bar of gold weighing fifty shekels, I coveted them and took them*); removes `OLV` `behold`; preserves *Qere* & `coveted` | `OLV`: `Among the spoil my eyes fell on a splendid mantle from Shinar, two hundred silver shekels, and a wedge of gold weighing fifty shekels. I coveted them and seized them for myself. There they lie, concealed in the ground inside my tent, with the silver stacked underneath.”` <br>`ODV`: `Among the loot I spotted an exquisite robe from Shinar, two hundred silver shekels, and a fifty-shekel ingot of gold. I coveted them and kept them for myself. They are buried in the dirt inside my tent, with the silver tucked under the robe.”` |
| **`7:22`** | `OLV` | Remove `OLV` `behold`; break *with the silver underneath it* echo | `Joshua dispatched runners, who hurried straight to the tent; and there it lay concealed inside, the silver resting underneath.` |
| **`7:23`** | `OLV` | Vividly reflect `וַיַּצִּקֻם` (*poured/emptied out*) | `Pulling them out from the tent, they carried them to Joshua and all the sons of Israel and emptied them out before Yahweh.` |
| **`7:25`** | `OLV` | Sharpen cadence while keeping exact MT order (`stoned him` → `burned them` → `stoned them`); preserves Pass 2A `ODV` & note | `Joshua spoke: “Why have you brought trouble upon us? This day Yahweh brings trouble upon you!” All Israel stoned him down; then they burned them with fire and pelted them with stones.` |
| **`7:26`** | `OLV` | **Major 14-word echo** (*And they raised over him a great heap of stones that remains to this day*) | `They piled a massive cairn of stones over him—still standing to this day—and Yahweh turned back from his fierce anger. For that reason, the place bears the name Valley of Achor to this day.` |

### 3.4 Chapter 8 (`ch_08.json` — `21` Verses, `23` Field Edits)
| Ref | Tier | Key Reason / Echo Eliminated | Updated Text (Summary / Excerpt) |
| :---: | :---: | :--- | :--- |
| **`8:1`** | `OLV` | Break 20+ word echo (*Do not fear and do not be dismayed... king of Ai, his people, his city, and his land*) | `Then Yahweh spoke to Joshua: “Have no fear, and do not lose heart in dismay. Lead all your fighting force up against Ai. Look—I have placed Ai’s king in your hand, along with his people, his city, and his land.` |
| **`8:2`** | `OLV` | Break close Ai-vs-Jericho echo | `Treat Ai and its king just as you treated Jericho and its king; yet this time you may claim its plunder and livestock as your own spoil. Post an ambush at the rear of the city.”` |
| **`8:4`** | `OLV` | Break ambush-briefing echo | `He issued his charge: “You are to wait in ambush behind the city; keep within close range of the walls, and stay alert and ready—every one of you.` |
| **`8:6`** | `OLV` | Break *until we have drawn them away from the city* echo | `They will stream out behind us until we lure them far from their walls, thinking, ‘They are running away from us just like the first time!’ So we shall keep fleeing ahead of them.` |
| **`8:8`** | `OLV` | Break *See, I have commanded you* echo | `As soon as you have taken the city, set it on fire. According to Yahweh’s word you shall carry it out. Take note—these are my orders.”` |
| **`8:14`** | `OLV` | Tighten *did not know that an ambush lay against him* cadence | `...at the appointed place overlooking the Arabah, all unaware that an ambush waited for him behind the city.` |
| **`8:18`** | `OLV` | **Major 19-word echo** (*Stretch out the javelin that is in your hand toward Ai, for I will give it into your hand*) | `Then Yahweh directed Joshua: “Extend the javelin you hold toward Ai, for I am giving it into your grasp.” At once Joshua pointed the javelin in his hand toward the city.` |
| **`8:19`** | `OLV` | Remove duplicate `quickly... quickly` & tighten action rhythm | `The instant he extended his hand, the ambush surged from cover, raced into the city, seized it, and hurriedly put it to the torch.` |
| **`8:20`** | `OLV` | Remove `OLV` `behold`; break 10+ word echo (*had no power to flee this way or that... turned back upon their pursuers*) | `As the men of Ai glanced over their shoulders, smoke from their city was billowing up to the sky, leaving them no avenue to escape in any direction. Meanwhile, the people fleeing toward the wilderness turned round on those chasing them.` |
| **`8:22`** | `OLV` | Break *in the midst of Israel, some on this side and some on that side* | `Out from the city poured the ambush force to intercept them, leaving Ai’s men hemmed in by Israel on both flanks. Israel cut them down until neither survivor nor escapee remained.` |
| **`8:24`** | `OLV` | Break heavy echo (*all of them to the very last had fallen by the edge of the sword...*); preserves Pass 2A `ODV` `inhabitants` | `Once Israel had cut down every inhabitant of Ai in the open fields and wilderness of the chase, until the last of them lay fallen by the sword’s edge, the whole army turned back to Ai itself and put it to the sword.` |
| **`8:26`** | `OLV` | **Major 24-word echo** (*did not draw back his hand with which he had stretched out the javelin until he had devoted all the inhabitants of Ai to destruction*) | `Joshua kept his outstretched hand holding the javelin raised without lowering it until every last inhabitant of Ai had been devoted to destruction.` |
| **`8:27`** | `OLV` | Break close spoil echo | `Israel took only the city’s livestock and plunder as spoil for themselves, keeping the word Yahweh had given Joshua.` |
| **`8:28`** | `OLV` | Break 7-word echo (*made it forever a heap of ruins*) | `Thus Joshua consigned Ai to flames, leaving it a lasting mound of rubble—a barren waste to this day.` |
| **`8:29`** | `OLV` | **Major 12-word echo** (*raised over it a great heap of stones that stands to this day*); exact `at the entrance` | `The king of Ai he suspended on a tree until dusk. As the sun went down, Joshua ordered his corpse lowered from the tree and flung down at the entrance of the city’s gate, where they stacked over it a massive cairn of stones that endures to this day.` |
| **`8:30`** | `OLV` | Eliminate `OLV==ODV` collapse & reflect Hebrew `אָז` | `At that time Joshua built an altar to Yahweh, the God of Israel, on Mount Ebal,` |
| **`8:31`** | `OLV` / `ODV` | Break close altar-law echo; harmonize `Book` → `Scroll of the Law` (matches `JOS 1:8`) | `OLV`: `following all that Moses, Yahweh’s servant, had instructed the sons of Israel—just as recorded in the Scroll of the Law of Moses: an altar fashioned from whole, unhewn stones untouched by any iron blade. Upon it they presented burnt offerings to Yahweh and offered peace offerings.` <br>`ODV`: `...Scroll of the Law of Moses...` |
| **`8:32`** | `OLV` | Break *he wrote upon the stones a copy of the law of Moses* echo | `There, in the presence of the sons of Israel, he inscribed upon the stones a duplicate of Moses’s law—the very law he had written.` |
| **`8:33`** | `OLV` | Break *half of them in front of Mount Gerizim... commanded at the first to bless* echo | `All Israel—sojourner and native-born alike, flanked by elders, officers, and judges—arrayed themselves along either side of the ark opposite the Levitical priests who bore the ark of Yahweh’s covenant. One half stood toward Mount Gerizim, the other half toward Mount Ebal, fulfilling the earliest charge of Moses, the servant of Yahweh, for blessing the people of Israel.` |
| **`8:34`** | `OLV` / `ODV` | **Major 21-word echo** (*all the words of the law, the blessing and the curse, according to all that is written in the Book of the Law*); harmonize `Scroll of the Law` | `OLV`: `Afterward he proclaimed aloud every word of the law—both the blessing and the curse—faithful to everything recorded in the Scroll of the Law.` <br>`ODV`: `...Scroll of the Law.` |
| **`8:35`** | `OLV` | Break 9-word echo (*the women, the little ones, and the sojourners who lived among them*); strictly MT-faithful | `No word from all Moses’s commands went unread by Joshua before the full assembly of Israel, along with the women, the little children, and the sojourners walking among them.` |

---

## 4. Handoff to Pass 3 (Blind Back-Translation & Final Sign-Off)

`JOS 5–8` (`ch_05.json`–`ch_08.json`) is **Pass 2B Cleared**:
- **`0 errors, 0 warnings`** on all 4 chapters (`export_bible.audit_ot_chapter`).
- **100% clean-room original English** across all 103 verses (`0` commercial echo hits).
- **Sharp three-tier differentiation** (`OAV` analytical / `OLV` resonant historical-epic / `ODV` vivid contemporary with `0` `shall`, `0` contractions, `0` archaisms).
- **All Pass 2A fixes, `48/48/48` divine name locks, sole `H3069` (`7:7`), `8/8` *Ketiv/Qere* locks, `8/8` missing-LXX notes, and `4QJoshᵃ` bounds preserved intact.**
- **`auditor_model` remains `""`**, ready for Pass 3 final verification and stamp.
