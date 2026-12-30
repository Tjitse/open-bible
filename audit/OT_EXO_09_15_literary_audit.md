# Wave E1 Pass 2B — Literary, Clean-Room & Register Audit (`EXO 9–15`)

> **Corpus:** Open Bible Clean-Room Old Testament Wave E1 — **Exodus 9–15** (`7` chapters, `205` verses)  
> **Governance:** `CHARTER.md` v2.0 (§5 OT Governance) | `data/ot/glossary_pentateuch.json` | `data/ot/EXO/brief_01_15.md` | `exports/audit/OT_EXO_09_15_fidelity_audit.md` (all 7 Pass 2A note fixes preserved untouched)  
> **Audit Scope:** Clean-room originality vs. commercial English translations (ESV/KJV/NIV/NASB/NRSV), register & archaism elimination (`OLV`/`ODV`), wooden Hebraism & redundant discourse-marker tightening, and **Song of the Sea (`EXO 15:1–18, 21`)** poetic cadence renewal while preserving exact **`53/53/53`** `\n` line-count parity.  
> **Gate Status:** **`0 errors, 0 warnings`** (`export_bible.audit_ot_chapter`, post-edit). **`auditor_model`** left empty (`""`) pending Pass 3.

---

## 1. Executive Summary & Edit Totals

All **205 verses** (`615` main-text tier strings) across **Exodus 9–15** were read line-by-line and edited surgically to eliminate unintended commercial-translation echoes, archaic discourse markers (`Now therefore`, `Moreover`, `Even so`, `loins girded`, `give ear`, `lift up`, `look,`), redundant `saying,` markers (`9:5; 11:8; 12:1; 13:1, 19; 14:1; 15:1, 24`), wooden Hebraisms (`in the midst of`, `in the hearing of`, `from before`), and borrowed poetic cadences across the **Song of the Sea (`15:1–18, 21`)**.

| Chapter | Verses | `analytical` (`OAV`) | `literary` (`OLV`) | `dynamic` (`ODV`) | `exegetical_note` | Total Edits | Gate (`audit_ot_chapter`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 9`** | 35 | 0 | **7** | **2** | 0 | **9** | `0 errors, 0 warnings` |
| **`EXO 10`** | 29 | 0 | **8** | **1** | 0 | **9** | `0 errors, 0 warnings` |
| **`EXO 11`** | 10 | 0 | **5** | 0 | 0 | **5** | `0 errors, 0 warnings` |
| **`EXO 12`** | 51 | 0 | **9** | 0 | 0 | **9** | `0 errors, 0 warnings` |
| **`EXO 13`** | 22 | 0 | **4** | **1** | 0 | **5** | `0 errors, 0 warnings` |
| **`EXO 14`** | 31 | 0 | **12** | 0 | 0 | **12** | `0 errors, 0 warnings` |
| **`EXO 15`** | 27 | 0 | **21** | 0 | 0 | **21** | `0 errors, 0 warnings` |
| **TOTAL** | **205** | **0** | **66** | **4** | **0** | **70** | **`0 errors, 0 warnings`** |

---

## 2. Hard Locks, Hygiene & Pass 2A Preservation Verification

| Gate / Lock Item | Status | Post-Edit Result |
| :--- | :---: | :--- |
| **`H3068` (`יהוה`) exact parity** | PASS | `24 / 21 / 6 / 19 / 15 / 17 / 16` = **`118`** (`OAV` `YHWH` = `OLV` `Yahweh` = `ODV` `Yahweh` = `118`, `0` all-caps `LORD`, `0` `Jehovah`). |
| **`15:2` `H3050` (`יָהּ`)** | PASS | **`Yah`** locked across `OAV`, `OLV`, and `ODV` (`0` `YHWH`/`Yahweh` in `15:2`). |
| **`15:17` `H136` (`אֲדֹנָי`)** | PASS | **`Lord`** locked across `OAV`, `OLV`, and `ODV` (paired with `YHWH`/`Yahweh`). |
| **`15:13` `H1350` (`גָּאַל`)** | PASS | **`redeemed`** locked across all 3 tiers (`steadfast love` / `unfailing love` preserved). |
| **`10:19; 13:18; 15:4, 22` `יַם־סוּף`** | PASS | `OAV` **`Sea of Reeds [Red Sea]`**, `OLV` **`Sea of Reeds`**, `ODV` **`Red Sea`** (4/4 exact). |
| **`15:1–18, 21` `is_poetry: true` & cola parity** | PASS | Strictly 19 poetic verses (`>= 2` lines each); exact **`53 / 53 / 53`** `\n` line counts (`OAV`/`OLV`/`ODV`). `15:1` 1cs cohortative (`I will sing`) vs. `15:21` 2mp imperative (`Sing!`) preserved. |
| **Passover / Unleavened Bread locks (`ch. 12–13`)** | PASS | `Passover`, `pass over`, `unleavened bread`, `leaven`, `leavened`, `festival`, `congregation`, `assembly`, `unblemished`, `sojourner`, `statute`, `law`, `basin`, `raw` all intact. |
| **Pass 2A 7 `exegetical_note` fixes** | PASS | All 7 untouched and verified verbatim: `12:8`, `13:3`, `14:30`, `15:11`, `15:17`, `15:20`, `15:22`. |
| **Register & archaism gate (`OLV`/`ODV`)** | PASS | **`0`** hits for `lest`, `slew`, `behold`, `befall`, `hewed`, `thereof`, `herein`, `Now therefore`, `Moreover`, `Even so`, `Look,`, `lift up`, `saying,`, `loins girded`, `give ear`, `from before`, `in the hearing of`, `midst` (`OLV`/`ODV`), `came to pass`. **`0`** `shall` and **`0`** contractions in `ODV`. |
| **Formatting hygiene** | PASS | **`0`** single `[...]` in `OLV`/`ODV`, **`0`** straight ASCII quotes (`'`/`"`), **`100%`** balanced curly double and single quotes across all 7 chapters and all tiers, **`0`** stray markdown `*`/`_`, **`0`** doubled words. |
| **Word-ratio guardrail (`0.85–4.20`)** | PASS | Caught and resolved `13:1` `OLV` dip (`Yahweh spoke to Moses:` = 4w/5t `0.80` → `Then Yahweh spoke to Moses:` = 5w/5t `1.00`). All 615 tier strings now pass `[0.85, 4.20]`. |
| **`auditor_model`** | PASS | Empty (`""`) on all 7 chapters, pending Pass 3. |

---

## 3. Key Literary & Clean-Room Highlights

1. **Song of the Sea (`EXO 15:1–18, 21`) — Fresh, Majestic Clean-Room Poetry (`53/53/53` Parity):**
   - Replaced verbatim commercial-translation cadences across `15:1–17, 21` while keeping every Hebrew root, metaphor, tense, and locked term razor-sharp:
     - `15:1` / `15:21`: Paired antiphonal refrain (*“for towering high he has triumphed; / horse and its rider he hurled into the sea”*) honoring `גָאֹה גָּאָה`, `רָמָה`, and the `I will sing` vs. `Sing!` mood contrast.
     - `15:2`: *“Yah is my strength and my anthem, / … my father’s God—I will lift him high.”*
     - `15:3–6`: *“Yahweh is a warrior”*, *“chariot officers plunged into the Sea of Reeds”*, *“The deeps rolled over them; / down to the depths they dropped like a stone”*, *“Your right hand, Yahweh, glorious in power— / your right hand, Yahweh, shatters the foe.”*
     - `15:7–8`: *“By your soaring majesty”* (echoing `גָּאָה` in v. 1!), *“waters piled in heaps; / rushing currents stood upright like a ridge; / the deeps thickened in the sea’s very heart.”*
     - `15:9`: Fierce staccato enemy boast (*“The foe boasted, ‘I will chase, I will overtake, / I will split up the plunder; / my appetite will glut itself on them. / I will unsheathe my sword; my hand will crush them.’”*).
     - `15:11`: *“Who among the gods compares to you, Yahweh? / Who matches you—splendid in holiness, / awesome in deeds of praise, / doer of wonders?”*
     - `15:13–17`: Clean-room overhaul removing archaic `O` and ESV/NRSV syntax while locking `redeemed`, `steadfast love`, `still as stone`, `acquired`, `inheritance`, and `Lord`.
2. **Plagues (`EXO 9–11`) & Sea Crossing (`EXO 14`):**
   - Eliminated verbatim echoes in `9:14` (*none like me in all the earth*), `10:21` (*a darkness that can be felt* → `OLV` *a thick, palpable darkness*; `ODV` *a darkness thick enough to touch*), `10:23` (*all the Israelites had light where they lived*), `10:26` (*not a hoof shall be left behind*), `14:13` (*Stand firm and see the salvation...*), `14:14` (*you have only to be still* → *you need only stay still*), `14:22, 29` (*the waters being a wall to them on their right hand and on their left* → *with the waters standing as a wall on their right and on their left*), and `14:30`.
   - Unified `midst` across the Sea crossing (`14:22, 23, 27, 29; 15:19`) to *heart* (`9:24` `OLV`/`ODV` → *inside*).
   - Removed archaic/wooden `loins girded` (`12:11` `OLV` → *waist belted*), `slave girl` (`11:5` `OLV` → *slave woman*), `give ear` (`15:26` `OLV` → *pay heed*), `perpetual statute` (`12:14, 17` → *enduring statute*), and all 9 redundant `saying,` markers (`OLV` + `13:19` `ODV`).

---

## 4. Itemized Surgical Edits (70 Total)

### `EXO 9` (9 Edits: 7 `OLV`, 2 `ODV`)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 1 | `9:3` | `OLV` | Calque (`look,`) | `look, the hand of Yahweh is coming upon your livestock that are in the field—upon the horses, the donkeys, the camels, the cattle, and the flocks—with a very severe pestilence.` | `indeed, the hand of Yahweh is coming upon your livestock in the field—upon the horses, donkeys, camels, cattle, and flocks—with a very severe pestilence.` |
| 2 | `9:5` | `OLV` | Redundant `saying,` | `And Yahweh set an appointed time, saying, “Tomorrow Yahweh will do this thing in the land.”` | `Yahweh set an appointed time: “Tomorrow Yahweh will do this in the land.”` |
| 3 | `9:7` | `ODV` | Archaic-leaning `Even so` | `...Even so, Pharaoh’s heart remained stubbornly unresponsive, and he refused to let the people go.` | `...Still, Pharaoh’s heart stayed stubbornly unresponsive, and he refused to let the people go.` |
| 4 | `9:14` | `OLV` | Clean-room echo | `...so that you may know that there is none like me in all the earth.` | `...so that you may know that no one is like me in all the earth.` |
| 5 | `9:19` | `OLV` | Archaic `Now therefore` | `Now therefore, send and bring your livestock and everything you have in the field into shelter; for every person and animal found in the field and not brought indoors—the hail will come down on them, and they will die.”’”` | `So now send word and bring your livestock and everything you have in the field into shelter; for every person and animal found in the field and not brought home—the hail will come down on them, and they will die.”’”` |
| 6 | `9:24` | `OLV` | Hebraism (`in the midst of`) | `There was hail, with fire flashing continually in the midst of the hail—very severe, such as had never been in all the land of Egypt since it became a nation.` | `Hail fell with fire flashing continually inside the hail—a storm of extreme severity, unlike any in Egypt since it became a nation.` |
| 7 | `9:24` | `ODV` | Hebraism (`through the midst of`) | `Hail pounded down with continuous lightning flashing right through the midst of it—a storm so severe that nothing like it had ever struck anywhere in Egypt since it became a nation.` | `Hail pounded down with continuous lightning flashing right inside the storm—so severe that nothing like it had ever struck Egypt since it became a nation.` |
| 8 | `9:25` | `OLV` | Repetitive syntax | `Throughout all the land of Egypt the hail struck down everything that was in the field, both people and animals; the hail also struck down every plant of the field and shattered every tree of the field.` | `Across the entire land of Egypt the hail struck down everything out in the open field, from people to animals; it also battered every field plant and shattered every tree in the countryside.` |
| 9 | `9:29` | `OLV` | Cadence | `...the thunder will cease and there will be no more hail, so that you may know that the earth belongs to Yahweh.` | `...the thunder will cease and the hail will end, so that you may know that the earth belongs to Yahweh.` |

### `EXO 10` (9 Edits: 8 `OLV`, 1 `ODV`)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 10 | `10:2` | `OLV` | Hebraism (`in the hearing of`) | `and so that you may tell in the hearing of your son and your grandson how I dealt harshly with the Egyptians, and what signs I performed among them—that you may know that I am Yahweh.”` | `and so that you may recount to your son and your grandson how harshly I dealt with the Egyptians, and the signs I performed among them—so that you may know that I am Yahweh.”` |
| 11 | `10:6` | `OLV` | Hebraism / clean-room echo | `They will fill your houses, and the houses of all your officials, and the houses of all the Egyptians—something that neither your fathers nor the fathers of your fathers have ever seen, from the day they came upon the ground to this day.’” Then he turned and went out from Pharaoh.` | `They will fill your houses, the houses of all your officials, and the houses of every Egyptian—a sight neither your ancestors nor their fathers before them have ever seen, from the day they first lived on this land until today.’” Then Moses turned and left Pharaoh’s court.` |
| 12 | `10:10` | `OLV` | Calque (`Look,`) | `He said to them, “May Yahweh indeed be with you, if ever I let you and your little ones go! Look, you have evil right before your faces.` | `He answered them, “May Yahweh truly be with you if I ever release you and your little ones! Clearly evil is right in front of you.` |
| 13 | `10:17` | `OLV` | Archaic `Now therefore` | `Now therefore, please forgive my sin just this once, and plead with Yahweh your God only to remove this deadly plague from me.”` | `So now please forgive my sin just this once, and plead with Yahweh your God only to lift this deadly plague from me.”` |
| 14 | `10:18` | `OLV` | Clean-room echo | `So Moses went out from Pharaoh and pleaded with Yahweh.` | `So Moses left Pharaoh and pleaded with Yahweh.` |
| 15 | `10:21` | `OLV` | Clean-room echo | `Then Yahweh said to Moses, “Stretch out your hand toward the heavens, that there may be darkness over the land of Egypt, a darkness that can be felt.”` | `Then Yahweh said to Moses, “Stretch out your hand toward the sky, so that darkness may cover Egypt—a thick, palpable darkness.”` |
| 16 | `10:21` | `ODV` | Clean-room echo | `Then Yahweh said to Moses, “Stretch out your hand toward the sky so that darkness will spread over the land of Egypt—a darkness so thick it can be felt.”` | `Then Yahweh said to Moses, “Stretch out your hand toward the sky so that darkness will spread over Egypt—a darkness thick enough to touch.”` |
| 17 | `10:23` | `OLV` | Clean-room echo | `No one could see another, nor did anyone rise from his place for three days; yet all the Israelites had light where they lived.` | `No one could see another, and no one moved from his place for three days; yet throughout their dwellings the Israelites had light.` |
| 18 | `10:26` | `OLV` | Clean-room echo | `Our livestock must also go with us; not a hoof shall be left behind, for from them we must take to serve Yahweh our God, and we do not know with what we must serve Yahweh until we arrive there.”` | `Our livestock must go with us as well; not a single hoof will remain behind, because we must choose from them to serve Yahweh our God, and we do not know how we are to serve Yahweh until we get there.”` |

### `EXO 11` (5 Edits: 5 `OLV`)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 19 | `11:2` | `OLV` | Hebraism (`in the hearing of`) | `Speak now in the hearing of the people, that each man may ask his neighbor, and each woman her neighbor, for articles of silver and articles of gold.”` | `Speak now directly to the people, instructing every man to ask his neighbor, and every woman her neighbor, for articles of silver and gold.”` |
| 20 | `11:3` | `OLV` | Archaic `Moreover` / 3× `in the sight of` | `And Yahweh gave the people favor in the sight of the Egyptians. Moreover, the man Moses was greatly esteemed in the land of Egypt, in the sight of Pharaoh’s servants and in the sight of the people.` | `Yahweh won the people favor from the Egyptians; besides, Moses himself was held in high regard across Egypt, both by Pharaoh’s officials and by the people.` |
| 21 | `11:4` | `OLV` | Hebraism (`through the midst of`) | `So Moses declared, “Thus says Yahweh: ‘About midnight I will go out through the midst of Egypt,` | `So Moses declared, “Thus says Yahweh: ‘Around midnight I will go out into the heart of Egypt,` |
| 22 | `11:5` | `OLV` | Clean-room echo / diction | `and every firstborn in the land of Egypt shall die, from the firstborn of Pharaoh who sits upon his throne to the firstborn of the slave girl who works behind the handmill, as well as every firstborn of the livestock.` | `and every firstborn in the land of Egypt will die—from the firstborn of Pharaoh seated on his throne to the firstborn of the slave woman working behind the millstones, along with every firstborn among the livestock.` |
| 23 | `11:8` | `OLV` | Redundant `saying,` / clean-room | `And all these servants of yours will come down to me and bow low before me, saying, ‘Leave—you and all the people who follow you!’ After that, I will depart.” And he went out from Pharaoh in burning anger.` | `Then all these officials of yours will come down to me and bow low before me, pleading, ‘Leave—you and all the people who follow you!’ Only then will I depart.” In fierce anger, Moses walked out from Pharaoh.` |

### `EXO 12` (9 Edits: 9 `OLV`)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 24 | `12:1` | `OLV` | Redundant `saying,` | `And Yahweh spoke to Moses and Aaron in the land of Egypt, saying,` | `Yahweh spoke to Moses and Aaron in the land of Egypt:` |
| 25 | `12:6` | `OLV` | Clean-room echo | `You shall keep it until the fourteenth day of this month, and the whole assembly of the congregation of Israel shall slaughter it at twilight.` | `Keep it under watch until the fourteenth day of this month; then the entire assembly of Israel’s congregation shall slaughter it at twilight.` |
| 26 | `12:11` | `OLV` | Archaic `loins girded` / echo | `In this manner you shall eat it: with your loins girded, your sandals on your feet, and your staff in your hand; and you shall eat it in haste. It is Yahweh’s Passover.` | `Eat it in this manner: waist belted, sandals on your feet, and staff in your hand; eat it hurriedly. It is Yahweh’s Passover.` |
| 27 | `12:14` | `OLV` | Clean-room echo | `This day shall be a memorial day for you, and you shall celebrate it as a festival to Yahweh; throughout your generations, as a perpetual statute, you shall observe it.` | `This day shall stand as a memorial for you; celebrate it as a festival to Yahweh across every generation, observing it as an enduring statute.` |
| 28 | `12:17` | `OLV` | Clean-room echo | `You shall observe the Festival of Unleavened Bread, for on this very day I brought your hosts out of the land of Egypt; therefore you shall observe this day throughout your generations as a perpetual statute.` | `Observe the Festival of Unleavened Bread, because on this very day I brought your hosts out of Egypt; keep this day across every generation as an enduring statute.` |
| 29 | `12:22` | `OLV` | Clean-room echo | `...And none of you shall go out of the doorway of his house until morning.` | `...None of you shall leave the doorway of his house until morning.` |
| 30 | `12:30` | `OLV` | Clean-room echo / `rose up` | `And Pharaoh rose up in the night, he and all his servants and all the Egyptians; and there was a great outcry in Egypt, for there was not a house where someone was not dead.` | `Pharaoh rose in the night—he, all his officials, and all Egypt—and a great outcry broke out across Egypt, for not a single house was without a death.` |
| 31 | `12:38` | `OLV` | Register (`very many`) | `A mixed multitude also went up with them, together with very many livestock, both flocks and herds.` | `A mixed multitude also went up with them, along with vast numbers of livestock—both flocks and herds.` |
| 32 | `12:39` | `OLV` | Archaic genitive / echo | `And they baked unleavened cakes of the dough that they had brought out of Egypt, for it was not leavened, because they were driven out of Egypt and could not delay, nor had they prepared any provisions for themselves.` | `From the dough they had brought out of Egypt they baked unleavened cakes; it had not risen, because they were forced out of Egypt and could not linger, nor had they packed provisions for themselves.` |

### `EXO 13` (5 Edits: 4 `OLV`, 1 `ODV`)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 33 | `13:1` | `OLV` | Redundant `saying,` *(ratio-safe 5w/5t)* | `Yahweh spoke to Moses, saying,` | `Then Yahweh spoke to Moses:` |
| 34 | `13:2` | `OLV` | Hebraism / clean-room echo | `“Consecrate to me every firstborn, whatever first opens the womb among the people of Israel, both of human and of animal; it is mine.”` | `“Consecrate to me every firstborn among the Israelites—the first to open any womb, whether human or animal; it belongs to me.”` |
| 35 | `13:19` | `OLV` | Redundant `saying,` | `Moses took the bones of Joseph with him, for Joseph had solemnly bound the people of Israel by an oath, saying, “God will surely visit you, and you shall carry my bones up from here with you.”` | `Moses carried Joseph’s bones with him, for Joseph had solemnly placed the Israelites under oath: “God will surely visit you, and then you shall carry my bones up from here with you.”` |
| 36 | `13:19` | `ODV` | Redundant `saying,` | `Moses took the bones of Joseph with him, because Joseph had made the Israelites swear a solemn oath, saying, “God will surely come to your aid, and when he does, you must carry my bones up from here with you.”` | `Moses took Joseph’s bones with him, because Joseph had made the Israelites swear a solemn oath: “God will surely come to your aid, and when he does, you must take my bones up from here with you.”` |
| 37 | `13:22` | `OLV` | Hebraism (`from before`) / echo | `The pillar of cloud by day and the pillar of fire by night did not depart from before the people.` | `By day the pillar of cloud and by night the pillar of fire never withdrew from ahead of the people.` |

### `EXO 14` (12 Edits: 12 `OLV`)

| # | Ref | Tier | Category | Before | After |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 38 | `14:1` | `OLV` | Redundant `saying,` | `Then Yahweh spoke to Moses, saying,` | `Then Yahweh spoke to Moses:` |
| 39 | `14:10` | `OLV` | Hebraism / clean-room echo | `As Pharaoh drew near, the people of Israel lifted up their eyes, and there were the Egyptians marching after them! And they were greatly afraid, and the people of Israel cried out to Yahweh.` | `As Pharaoh approached, the Israelites looked up and saw the Egyptians marching after them. Deeply afraid, the Israelites cried out to Yahweh.` |
| 40 | `14:13` | `OLV` | Clean-room echo | `But Moses said to the people, “Do not be afraid! Stand firm and see the salvation of Yahweh, which he will work for you today; for the Egyptians whom you see today, you shall never see again.` | `But Moses replied to the people, “Do not be afraid! Hold your ground and witness the salvation Yahweh will accomplish for you today; the Egyptians you see today, you will never see again.` |
| 41 | `14:14` | `OLV` | Clean-room echo | `Yahweh will fight for you, and you have only to be still.”` | `Yahweh will fight for you; you need only stay still.”` |
| 42 | `14:16` | `OLV` | Archaic-leaning `lift up` | `And you, lift up your staff and stretch out your hand over the sea and divide it, so that the people of Israel may walk through the sea on dry ground.` | `As for you, raise your staff and stretch your hand out over the sea to divide it, so that the Israelites may cross through the sea on dry ground.` |
| 43 | `14:19` | `OLV` | Hebraism (`from before`) | `Then the angel of God who was going before the camp of Israel moved and went behind them; and the pillar of cloud moved from before them and stood behind them,` | `Then the angel of God, who had gone ahead of Israel’s camp, shifted behind them; the pillar of cloud likewise moved from in front of them and took its stand behind them,` |
| 44 | `14:22` | `OLV` | Hebraism / clean-room echo | `And the people of Israel went into the midst of the sea on dry ground, the waters being a wall to them on their right hand and on their left.` | `So the Israelites marched into the heart of the sea on dry ground, while the waters stood as a wall on their right and on their left.` |
| 45 | `14:23` | `OLV` | Hebraism (`midst`) | `The Egyptians pursued and went in after them into the midst of the sea—all Pharaoh’s horses, his chariots, and his horsemen.` | `The Egyptians pursued and went in after them into the heart of the sea—all Pharaoh’s horses, his chariots, and his horsemen.` |
| 46 | `14:25` | `OLV` | Hebraism (`from before`) / `כבד` | `and he made their chariot wheels swerve so that they drove heavily. And the Egyptians said, “Let us flee from before Israel, for Yahweh is fighting for them against the Egyptians!”` | `and he made their chariot wheels swerve so that they drove with heavy strain. And the Egyptians cried out, “Let us flee away from Israel, for Yahweh is fighting for them against Egypt!”` |
| 47 | `14:27` | `OLV` | Hebraism (`midst`) / vividness | `So Moses stretched out his hand over the sea, and as morning appeared, the sea returned to its normal course; and as the Egyptians fled into it, Yahweh tossed the Egyptians into the midst of the sea.` | `So Moses stretched out his hand over the sea; as dawn broke, the sea surged back to its normal course. As the Egyptians fled straight into it, Yahweh shook them into the heart of the sea.` |
| 48 | `14:29` | `OLV` | Hebraism / clean-room echo | `But the people of Israel walked on dry ground through the midst of the sea, the waters being a wall to them on their right hand and on their left.` | `Meanwhile, the Israelites had walked through the heart of the sea on dry ground, with the waters standing as a wall on their right and on their left.` |
| 49 | `14:30` | `OLV` | Clean-room echo | `Thus Yahweh saved Israel that day from the hand of the Egyptians, and Israel saw the Egyptians dead on the seashore.` | `That day Yahweh saved Israel from the power of Egypt, and Israel saw Egypt’s dead lying along the seashore.` |

### `EXO 15` (21 Edits: 21 `OLV`, exact `53/53/53` line parity preserved)

| # | Ref | Lines | Category | Before (`OLV`) | After (`OLV`) |
| :-: | :---: | :---: | :--- | :--- | :--- |
| 50 | `15:1` | 3 | Redundant `saying,` / poetry | `Then Moses and the Israelites sang this song to Yahweh, saying:` / `“I will sing to Yahweh, for he has risen in glorious triumph;` / `horse and its rider he has hurled into the sea.` | `Then Moses and the Israelites sang this song to Yahweh:` / `“I will sing to Yahweh, for towering high he has triumphed;` / `horse and its rider he hurled into the sea.` |
| 51 | `15:2` | 4 | Clean-room poetry (`Yah` locked) | `My strength and my song is Yah,` / `and he has become my salvation;` / `this is my God, and I will praise him,` / `my father’s God, and I will exalt him.` | `Yah is my strength and my anthem,` / `and he has become my salvation;` / `this is my God—I will praise him,` / `my father’s God—I will lift him high.` |
| 52 | `15:3` | 2 | Clean-room poetry | `Yahweh is a man of war;` / `Yahweh is his name.` | `Yahweh is a warrior;` / `Yahweh is his name.` |
| 53 | `15:4` | 2 | Clean-room poetry (`Sea of Reeds`) | `Pharaoh’s chariots and his army he has cast into the sea,` / `and his choicest chariot officers were sunk in the Sea of Reeds.` | `Pharaoh’s chariots and army he cast into the sea;` / `his choicest chariot officers plunged into the Sea of Reeds.` |
| 54 | `15:5` | 2 | Clean-room poetry | `The deeps covered them;` / `they went down into the depths like a stone.` | `The deeps rolled over them;` / `down to the depths they dropped like a stone.` |
| 55 | `15:6` | 2 | Clean-room poetry (drop `O`) | `Your right hand, O Yahweh, is glorious in power;` / `your right hand, O Yahweh, shatters the enemy.` | `Your right hand, Yahweh, glorious in power—` / `your right hand, Yahweh, shatters the foe.` |
| 56 | `15:7` | 4 | Clean-room poetry | `In the greatness of your majesty` / `you overthrow those who rise against you;` / `you unleash your burning wrath,` / `and it consumes them like stubble.` | `By your soaring majesty` / `you topple all who rise against you;` / `you loose your burning fury,` / `and it devours them like stubble.` |
| 57 | `15:8` | 3 | Clean-room poetry | `At the blast of your nostrils the waters piled high;` / `the surging currents stood upright like a mound;` / `the deeps congealed in the heart of the sea.` | `With a blast of your nostrils, waters piled in heaps;` / `rushing currents stood upright like a ridge;` / `the deeps thickened in the sea’s very heart.` |
| 58 | `15:9` | 4 | Clean-room poetry | `The enemy said, ‘I will pursue, I will overtake,` / `I will divide the spoil;` / `my desire will have its fill of them.` / `I will bare my sword; my hand will destroy them.’` | `The foe boasted, ‘I will chase, I will overtake,` / `I will split up the plunder;` / `my appetite will glut itself on them.` / `I will unsheathe my sword; my hand will crush them.’` |
| 59 | `15:10` | 2 | Clean-room poetry | `You blew with your breath, and the sea covered them;` / `they sank like lead in the mighty waters.` | `One breath from you, and the sea covered them;` / `like lead they plunged into the mighty waters.` |
| 60 | `15:11` | 4 | Clean-room poetry (drop `O`) | `Who is like you among the gods, O Yahweh?` / `Who is like you, majestic in holiness,` / `awesome in glorious deeds,` / `worker of wonders?` | `Who among the gods compares to you, Yahweh?` / `Who matches you—splendid in holiness,` / `awesome in deeds of praise,` / `doer of wonders?` |
| 61 | `15:12` | 2 | Clean-room poetry | `You stretched out your right hand;` / `the earth swallowed them.` | `You extended your right hand;` / `the earth swallowed them.` |
| 62 | `15:13` | 2 | Clean-room poetry (`redeemed`) | `In your steadfast love you have led the people whom you redeemed;` / `in your strength you have guided them to your holy abode.` | `By your steadfast love you led the people you redeemed;` / `by your strength you guided them to your holy dwelling.` |
| 63 | `15:14` | 2 | Clean-room poetry | `The peoples heard and trembled;` / `anguish seized the inhabitants of Philistia.` | `Nations heard and shuddered;` / `anguish gripped those dwelling in Philistia.` |
| 64 | `15:15` | 3 | Clean-room poetry | `Then the chiefs of Edom were dismayed;` / `trembling seized the mighty leaders of Moab;` / `all the inhabitants of Canaan melted away.` | `Then Edom’s chiefs stood stunned in dismay;` / `shivering fear seized Moab’s mighty lords;` / `all who lived in Canaan melted away.` |
| 65 | `15:16` | 4 | Clean-room poetry (drop `O`) | `Terror and dread fall upon them;` / `by the might of your arm they grow still as a stone,` / `until your people pass by, O Yahweh,` / `until the people pass by whom you have acquired.` | `Dread and terror fall on them;` / `before your mighty arm they stand still as stone,` / `until your people cross over, Yahweh—` / `until the people you acquired cross over.` |
| 66 | `15:17` | 3 | Clean-room poetry (`Lord` locked) | `You will bring them in and plant them on the mountain of your inheritance,` / `the place, O Yahweh, that you have made for your dwelling,` / `the sanctuary, O Lord, that your hands have established.` | `You will bring them in and plant them on the mountain of your inheritance—` / `the fixed place, Yahweh, you prepared for your dwelling,` / `the sanctuary, Lord, your own hands established.` |
| 67 | `15:19` | prose | Hebraism (`through the midst of`) | `For Pharaoh’s horses, with his chariots and his horsemen, went into the sea, and Yahweh brought the waters of the sea back over them; but the Israelites walked on dry ground through the midst of the sea.` | `For Pharaoh’s horses, along with his chariots and horsemen, entered the sea, and Yahweh brought the sea’s waters back over them; yet the Israelites walked on dry ground right through the heart of the sea.` |
| 68 | `15:21` | 3 | Clean-room poetry (`Sing!`) | `And Miriam sang responsively to them:` / `“Sing to Yahweh, for he has risen in glorious triumph;` / `horse and its rider he has hurled into the sea!”` | `Miriam answered them in song:` / `“Sing to Yahweh, for towering high he has triumphed;` / `horse and its rider he hurled into the sea!”` |
| 69 | `15:24` | prose | Redundant `saying,` | `So the people grumbled against Moses, saying, “What shall we drink?”` | `So the people grumbled against Moses: “What shall we drink?”` |
| 70 | `15:26` | prose | Archaism (`give ear`) / echo | `He said, “If you diligently listen to the voice of Yahweh your God, and do what is right in his sight, and give ear to his commandments and keep all his statutes, I will put none of the diseases upon you that I put upon the Egyptians, for I am Yahweh, your healer.”` | `He said, “If you listen closely to the voice of Yahweh your God, do what is right in his eyes, pay heed to his commandments, and keep all his statutes, I will lay none of the diseases upon you that I laid upon Egypt, for I am Yahweh, your healer.”` |

*(Unchanged poetic finale: `15:18` `OLV` `Yahweh will reign\nforever and ever!”` — 2 lines, 4 Hebrew tokens, stark and monumental.)*

---

## 5. Final Automated Verification Output

```text
=== export_bible.audit_ot_chapter ===
EXO 09: errors=0 warnings=0 auditor_model=''
EXO 10: errors=0 warnings=0 auditor_model=''
EXO 11: errors=0 warnings=0 auditor_model=''
EXO 12: errors=0 warnings=0 auditor_model=''
EXO 13: errors=0 warnings=0 auditor_model=''
EXO 14: errors=0 warnings=0 auditor_model=''
EXO 15: errors=0 warnings=0 auditor_model=''
TOTAL H3068: 118 (expected 118)
POETRY LINE PARITY: 53/53/53 (expected 53/53/53)
TOTAL: 0 errors, 0 warnings
```

No other chapters (`EXO 1–8`, `16–40`) or NT files were modified. Ready for **Pass 3** (Two-Stage Blind Back-Translation & final `auditor_model` stamp).
