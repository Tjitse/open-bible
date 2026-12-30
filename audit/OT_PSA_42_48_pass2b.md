# Pass 2B Literary, Poetic Cadence & Clean-Room De-Echoing Audit — Psalms 42–48 (`B8`)

- **Scope:** `translations/ot/PSA/ch_42.json` through `ch_48.json` (`7` chapters, `99` MT verses: `6` prose [`42:1, 44:1, 45:1, 46:1, 47:1, 48:1`] / `93` poetic incl. Cat C untitled `43`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Prior Pass Preserved:** `exports/audit/OT_PSA_42_48_pass2a.md` — **all `6/6` Pass 2A edits preserved verbatim** (`45:10` note, `45:13` `ODV`, `46:1` note, `46:9` note, `48:3` `ODV`, `48:15` `ODV`)
- **`auditor_model`:** Preserved untouched (`""`) across all `7` chapters (reserved for Pass 3)
- **Total Verses Surgically Edited:** **`71` verses** (`ch_42`: `11` vv; `ch_43`: `5` vv; `ch_44`: `15` vv; `ch_45`: `11` vv; `ch_46`: `8` vv; `ch_47`: `9` vv; `ch_48`: `12` vv) — **`101` tier-field replacements** (`3` `OAV`, `70` `OLV`, `28` `ODV`). All `99` `exegetical_note` fields and all `6` prose superscriptions remain 100% untouched.

---

## 1. Hard Locks, Register Separation & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `7` ch / `99` vv (`42`: 12, `43`: 5, `44`: 27, `45`: 18, `46`: 12, `47`: 10, `48`: 15) | `7` ch / `99` vv | PASS |
| Prose / Poetry & Parity | `6` prose (`0` `\n`) / `93` poetic (`l_oav == l_olv == l_odv >= 2`, incl. Cat C `43`) | `6` prose / `93` poetic (exact parity) | PASS |
| Elohistic Psalter `H430` | `49` (`42`: 10, `43`: 7, `44`: 5, `45`: 4, `46`: 7, `47`: 8, `48`: 8) rendered as `God` | **`49/49`** `God` across all `3` tiers (plus `4/4` capital `God` for `H410` in `42:3, 9, 10; 43:4` and `1/1` lowercase `foreign god/deity` at `44:21`) | PASS |
| `H3068` (`יְהוָה`) | `8` (`42`: 1, `46`: 3, `47`: 2, `48`: 2) | `OAV: 8 YHWH`, `OLV: 8 Yahweh`, `ODV: 8 Yahweh`, `0` `LORD` | PASS |
| `H5542` (*Selah*) | `6` (`44:9; 46:4, 8, 12; 47:5; 48:9`) | **`6/6`** on dedicated `\nSelah` lines across all `3` tiers | PASS |
| Ketiv/Qere | `1/1` (`42:9`: `שירה`/`שִׁירוֹ`) | *Qere* (`his song`) across all `3` tiers | PASS |
| `45:7–8` Messianic Crux | Verbatim `Your throne, O God, is forever and ever` | Preserved verbatim across `OAV`/`OLV`/`ODV` (sole retained vocative `O` in `OLV`/`ODV`) | PASS |
| `45:11–13` vs. `45:15` | Genuine `2fs` bride (`11–13`) vs. pausal `2ms` king (`15`) | Preserved intact | PASS |
| `44:20` Lexical Trap | `תַּנִּים` (`H8577a`) = `jackals` | `jackals` across all `3` tiers | PASS |
| Refrain Harmonization | `42:6, 42:12, 43:5` (respecting MT `42:6` `פָּנָיו` vs `42:12/43:5` `פָּנַי וֵאלֹהָי`); `46:8 == 46:12` | **`42:12 == 43:5`** and **`46:8 == 46:12`** verbatim across ALL `3` tiers; shared opening lines harmonized with `42:6` | PASS |
| Register Locks | `0` `ODV` `shall`/contractions/archaisms/`lest`/vocative `O` (except `45:7` lock); `0` `OLV` vocative `O` (except `45:7` lock) / archaisms (`unto`/`behold`/`goodly`/`countenance`) | `0` violations (`4` dignified literary `shall` retained in `OLV`: `42:3, 6, 12; 43:5`) | PASS |
| Tier Separation | Minimize `OAV==OLV` / `OLV==ODV` line collisions | **`0`** `OAV==OLV` lines (all `9` cleared); **`1`** `OLV==ODV` line (hard-locked `45:7 L1`) | PASS |
| Clean-Room Echo Scan | `0` verbatim/near-verbatim echoes of KJV, ESV, NIV, NASB, BSB, CSB | **`0`** hits across `36`-phrase famous-passage scan | PASS |
| Formatting Gates | Balanced curly quotes, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words | `0` violations across all `99` vv | PASS |
| Pass 2A Apparatus & Tier Integrity | All `6/6` Pass 2A edits intact | `6/6` confirmed verbatim | PASS |
| `auditor_model` | Untouched (`""`) on all `7` chapters | `""` on `ch_42`–`ch_48` | PASS |

---

## 2. Highlighted Literary, Refrain & Clean-Room Improvements

- **Threefold Refrain (`42:6, 42:12, 43:5`) — Harmonized & De-Echoed:** Cleared KJV/ESV (`Why are you cast down, O my soul...`) and NIV/CSB/BSB (`my Savior and my God`) verbatim echoes while preserving the exact MT distinction between `42:6` (`יְשׁוּעוֹת פָּנָיו`, 3ms *his face*) and `42:12`/`43:5` (`יְשׁוּעֹת פָּנַי וֵאלֹהָי`, 1cs *my face and my God*), linking `42:6` `sunken low` ↔ `42:7` `sunk low` (`שָׁחַח`), and removing vocative `O` from `O my soul` in all three tiers (`OAV` mirrors Hebrew lack of vocative particle).
- **Twofold Zion Refrain (`46:8, 46:12`) — Exact Parity:** Preserved verbatim across all three tiers (`OAV`: `YHWH of Hosts [is] with us; / a stronghold to us [is the] God of Jacob. / Selah`; `OLV`: `Yahweh of Hosts is with us; / the God of Jacob is our stronghold. / Selah`; `ODV`: `Yahweh of Hosts stands with us; / the God of Jacob is our unbreakable fortress. / Selah`).
- **Famous Passages Cleared Cleanly:**
  - `42:2–3` (`EV 42:1–2`): Preserved repeated `תַּעֲרֹג` (`craves ... craves` in `OLV`), cleared `pants for flowing streams` / `My soul thirsts for God, for the living God`, and restored the exact doubled `God` (`H430 + H410`) in `42:3` `ODV` (`for God—yes, for the God who truly lives!`).
  - `42:8` (`EV 42:7`): Preserved `תְּהוֹם` (`Deep answers deep`) while clearing ESV/NIV echoes (`roar of your waterfalls` / `Deep cries out to deep`).
  - `43:3`: Cleared `Send out your light and your truth` (`Dispatch your light and your faithfulness;` / `Send your light and faithfulness out to find me;`).
  - `46:2–3, 5–6, 11` (`EV 46:1–2, 4–5, 10`): Cleared `refuge and strength`, `very present help`, `river whose streams make glad`, `she shall not be moved`, `be still and know`, and NASB `cease your striving` (`“Let your hands fall still and know that I am God! / High will I rise among the nations; / high will I rise throughout the earth!”`).
  - `47:2, 7`: Restored Hebrew-first vocative order in `47:2` (`All you peoples, strike your palms in applause;`) and broke the 100%-verbatim `Sing praises to God, sing praises!` echo in `47:7` (`Make melody to God, make melody! / Make melody to our King, make melody!`).
- **Elohistic Psalter Precision Caught During Pass 2B Verification:** Programmatic per-chapter audit of `H430` (`49` tokens) + `H410` (`5` tokens) caught and restored two omitted `God` tokens: `42:3` `ODV` (restored `for God—yes, for the God who truly lives!`) and `48:15` `OLV` (restored `That this very God is our God forever and ever;`).
- **Pre-Edit `OAV == OLV` Collisions Cleared (`9/9`):** `44:12 L2`, `44:14 L1`, `44:19 L1`, `44:25 L1`, `45:3 L3`, `45:8 L2`, `47:3 L2`, `47:4 L1`, `48:12 L1`.
- **Archaic / Register Items Cleared:** `42:12/43:5` `countenance`, `45:2` `goodly` → `noble`, `46:9` `behold` → `witness`, `48:15` `unto` → `to`, `shall` cleared from `44:9, 45:17 [2×], 45:18, 46:3, 46:6, 46:11 [2×]`, and all non-`45:7` vocative `O` instances cleared from `OLV` and `ODV`.

---

## 3. Complete Itemized Edits by Chapter

### `ch_42.json` (`11` verses edited; `12` total)
- **`42:2`:** `OLV` `As a deer yearns for streams of water, / so my soul yearns after you, O God.` → `As a deer craves the running brooks, / so my soul craves you, God.` | `ODV` `Just as a thirsty deer craves flowing streams of water, / so my whole being aches with longing for you, O God.` → `Just as a parched deer desperately seeks running water, / so my entire being longs for you, God.`
- **`42:3`:** `OLV` `My soul thirsts for God, for the living God; / when shall I come and stand before the face of God?` → `For God, the living God, my soul thirsts! / When shall I enter and appear before God’s face?` | `ODV` `My entire being thirsts for God, for the living God! / When will I arrive and appear in the presence of God?` → `My whole being thirsts for God—yes, for the God who truly lives! / When can I come back and stand in God’s presence?`
- **`42:4`:** `OLV` `My tears have been my bread both day and night,` → `Tears have served as my bread by day and by night,`
- **`42:5`:** `OLV` `These things I call to mind as I pour out my soul within me: / how I walked along with the throng and led them in procession to the house of God, / amid shouts of joy and thanksgiving, a festive multitude.` → `These memories I recall, pouring my soul out within me: / how I moved among the dense crowd, walking slowly with them to God’s house, / amid ringing cries and songs of thanks—a multitude keeping festival.` | `ODV` `how I used to move with the crowds, walking with them in procession to the house of God,` → `how I used to walk along in the solemn procession to God’s house,`
- **`42:6`:** `OAV` `O my soul,` → `my soul,` | `OLV` `Why are you bowed low, O my soul, / and why are you churning within me? / Wait in hope for God, for I shall yet give him thanks—the saving help of his presence!` → `Why are you sunken low, my soul, / and churning restlessly within me? / Wait expectantly on God, for I shall yet give him thanks—the deliverance of his face!` | `ODV` `Why are you weighed down in despair, my soul, / and why are you churning with turmoil inside me? / Put your hope in God, for I will yet thank him again—the saving help of his presence!` → `Why are you weighed down in despair, my soul, / and churning with turmoil inside me? / Hold on to hope in God, for I will thank him yet again—the deliverance his presence brings!`
- **`42:7`:** `OLV` `My God, my soul is bowed down within me; / therefore I remember you from the land of the Jordan and the peaks of Hermon, from Mount Mizar.` → `My God, deep within me my soul has sunk low; / so I call you to mind from the Jordan’s land, from Hermon’s ridges and Mount Mizar.` | `ODV` `therefore I call you to mind from the far land of the Jordan, from the heights of Hermon and Mount Mizar.` → `so I remember you from the Jordan region, from Hermon’s peaks and Mount Mizar.`
- **`42:8`:** `OLV` `Deep cries out to deep at the thunder of your waterfalls; / all your breakers and your billows have swept over me.` → `Deep answers deep at the thunder of your cataracts; / all your surging waves and breakers have rolled over me.` | `ODV` `all your crashing breakers and waves have surged over me.` → `all your pounding breakers and waves have swept right over me.`
- **`42:9`:** `OLV` `By day Yahweh commands his steadfast love, / and by night his song is with me—a prayer to the God of my life.` → `Each day Yahweh sends forth his steadfast love; / through the night his song abides with me—a prayer to the God of my life.`
- **`42:10`:** `OLV` `I say to God, my Rock, “Why have you forgotten me? / Why must I walk about in mourning / beneath the oppression of the enemy?”` → `I speak to God, my Rock, “Why have you forgotten me? / Why do I walk along in dark mourning / beneath an enemy’s oppression?”` | `ODV` `crushed by the oppression of my foe?”` → `weighed down by the oppression of my foe?”`
- **`42:11`:** `ODV` `continually mocking me all day long,` → `mocking me all day long,`
- **`42:12`:** `OAV` `O my soul,` → `my soul,` | `OLV` `Why are you bowed low, O my soul, / and why are you churning within me? / Wait in hope for God, for I shall yet give him thanks—the saving help of my countenance and my God!` → `Why are you sunken low, my soul, / and why are you churning restlessly within me? / Wait expectantly on God, for I shall yet give him thanks—the deliverance of my face and my God!` | `ODV` `and why are you churning with turmoil inside me? / Put your hope in God, for I will yet thank him again—my Savior and my God!` → `and why are you churning with turmoil inside me? / Hold on to hope in God, for I will thank him yet again—the one who rescues me, my God!`

### `ch_43.json` (`5` verses edited; `5` total)
- **`43:1`:** `OLV` `Vindicate me, O God, and plead my case / against an unfaithful nation; / from the deceitful and unjust man deliver me!` → `Judge in my favor, God, and argue my case / against a faithless nation; / from a man of deceit and wrong, rescue me!` | `ODV` `Vindicate me, O God, ... / rescue me from people of treachery and injustice!` → `Vindicate me, God, ... / rescue me from treacherous, unjust people!`
- **`43:2`:** `OLV` `For you are the God who is my stronghold; why have you cast me off? / Why must I walk about in mourning / beneath the oppression of the enemy?` → `For you are the God of my stronghold—why have you spurned me? / Why do I wander about in dark mourning / beneath an enemy’s oppression?` | `ODV` `crushed by the oppression of my foe?` → `weighed down by the oppression of my foe?`
- **`43:3`:** `OLV` `Send forth your light and your truth; / let them be my guides, / let them bring me to your holy mountain and to your dwelling places!` → `Dispatch your light and your faithfulness; / let them guide my way / and bring me to your holy mountain, to your dwellings!` | `ODV` `Send out your light and your faithfulness; / let them guide my steps / and lead me home to your holy mountain,` → `Send your light and faithfulness out to find me; / let them direct my steps / and bring me to your holy mountain,`
- **`43:4`:** `OLV` `Then I will come to the altar of God, / to God, the gladness of my rejoicing; / and I will give thanks to you with the lyre, O God, my God!` → `Then I will approach God’s altar, / God himself, the gladness of my exultation; / and upon the lyre I will give you thanks, God, my God!` | `ODV` `O God, my God!` → `God, my God!`
- **`43:5`:** Synchronized verbatim with **`42:12`** across `OAV`, `OLV`, and `ODV`.

### `ch_44.json` (`15` verses edited; `27` total)
- **`44:2`:** `OLV` `O God, with our own ears we have heard, / our ancestors have recounted to us / the mighty work you accomplished in their days, in days of old:` → `God, our own ears have heard it; / our ancestors told us the account / of the deed you wrought in their days, in the days of old:` | `ODV` `O God, we have heard it` → `God, we have heard it`
- **`44:3`:** `OLV` `You with your own hand drove out` → `By your own hand you drove out`
- **`44:4`:** `OLV` `For not by their own sword did they take possession of the land, / nor did their own arm win them victory; / but your right hand and your arm, and the light of your presence, / because you delighted in them.` → `Not by their sword did they seize the land, / nor did their own arm grant them rescue; / instead, it was your right hand, your arm, and your glowing face, / for your delight rested on them.`
- **`44:5`:** `OLV` `You yourself are my King, O God; / command victories for Jacob!` → `You yourself are my King, God; / decree victories for Jacob!` | `ODV` `O God;` → `God;`
- **`44:6`:** `OLV` `Through you we thrust down our foes; / through your name we trample down those who rise against us.` → `With you we drive back our foes; / in your name we trample those rising up against us.`
- **`44:9`:** `OLV` `In God we have boasted all day long, / and to your name we shall give thanks forever.` → `In God we have boasted the whole day through, / and to your name we will offer thanks forever.` | `ODV` `In God we have made our boast all day long, / and we will keep giving thanks to your name forever.` → `We have boasted in God every single day, / and we will keep thanking your name forever.` *(dedicates `\nSelah` unchanged)*
- **`44:12`:** `OLV` `and among the nations you have scattered us.` → `and have scattered us across the nations.` *(clears `OAV==OLV` L2)*
- **`44:14`:** `OLV` `You make us a reproach to our neighbors, / an object of mockery and scorn` → `You have turned us into a taunt to our neighbors, / a mockery and scorn` *(clears `OAV==OLV` L1)*
- **`44:15`:** `OLV` `You have made us a byword among the nations, / a shaking of the head among the peoples.` → `You have set us up as a proverb among the nations, / a thing to shake the head at among the peoples.`
- **`44:18`:** `OLV` `All this has come upon us, yet we have not forgotten you, / nor have we been false to your covenant.` → `Every bit of this has struck us, yet we have not forgotten you, / nor broken faith with your covenant.`
- **`44:19`:** `OLV` `Our heart has not turned back, / nor have our footsteps strayed from your path,` → `Our heart has not slipped backward, / nor have our footsteps strayed from your way,` *(clears `OAV==OLV` L1)*
- **`44:24`:** `OLV` `O Lord?` → `Lord?`
- **`44:25`:** `OLV` `Why do you hide your face, / and forget our affliction and our oppression?` → `Why do you keep your face hidden, / forgetting our affliction and our oppression?` *(clears `OAV==OLV` L1)*
- **`44:26`:** `OLV` `For our soul is bowed down to the dust; / our body clings to the ground.` → `For our soul lies pressed into the dust; / our body lies stuck to the ground.`
- **`44:27`:** `OLV` `Arise, come to our help, / and redeem us for the sake of your steadfast love!` → `Arise, come to our rescue, / and ransom us because of your steadfast love!`

### `ch_45.json` (`11` verses edited; `18` total — Pass 2A `45:10` note & `45:13` `ODV` intact)
- **`45:2`:** `OLV` `goodly theme; ... skilled scribe.` → `noble theme; ... swift scribe.`
- **`45:3`:** `OLV` `You are the fairest among the children of men; / grace is poured upon your lips; / therefore God has blessed you forever.` → `You surpass all humankind in beauty; / grace flows freely over your lips; / thus God’s blessing rests on you forever.` | `ODV` `therefore God has blessed you forever.` → `and so God has blessed you forever.` *(clears `OAV==OLV==ODV` L3)*
- **`45:4`:** `OLV` `Gird your sword upon your thigh, O mighty warrior, / in your splendor and your majesty!` → `Buckle your sword at your thigh, mighty warrior, / arrayed in splendor and majesty!` | `ODV` `O mighty warrior,` → `mighty warrior,`
- **`45:5`:** `OLV` `In your majesty ride forth in triumph / for the cause of truth, humility, and righteousness; / and let your right hand teach you awesome deeds!` → `Ride out in your majesty and prosper / in defense of truth, humility, and right; / let your right hand show you awe-inspiring deeds!`
- **`45:7`:** `OLV` `a scepter of uprightness is the scepter of your kingdom.` → `the scepter of your kingdom is an upright scepter.` | `ODV` `a scepter of uprightness is the scepter of your royal reign.` → `a scepter of fairness marks your royal reign.` *(hard-locked colon 1 `Your throne, O God, is forever and ever;` untouched across all 3 tiers!)*
- **`45:8`:** `OLV` `You love righteousness and hate wickedness; / therefore God, your God, has anointed you / with oil of exultation above your companions.` → `Because you love righteousness and detest wickedness, / God—your own God—has anointed you / with oil of joy above all your fellows.` | `ODV` `therefore God, your God, has anointed you` → `that is why God, your God, has anointed you` *(clears `OAV==OLV==ODV` L2)*
- **`45:10`:** `OLV` `Daughters of kings stand among your honored ladies; / at your right hand stands the queen consort, adorned in gold of Ophir.` → `Daughters of kings wait among your honored ladies; / at your right hand stands the queen consort, arrayed in Ophir’s gold.`
- **`45:11`:** `OLV` `Listen, O daughter, look closely, and incline your ear;` → `Listen, daughter, look closely, and lend your ear;` | `ODV` `O royal daughter,` → `royal daughter,`
- **`45:16`:** `OLV` `With joy and gladness they are led along; / they enter the palace of the king.` → `Amid jubilant gladness they are conducted in, / entering the palace of the king.`
- **`45:17`:** `OLV` `In place of your fathers shall be your sons; / you shall make them princes throughout all the earth.` → `Your sons will succeed your ancestors; / you will set them as princes across the whole earth.`
- **`45:18`:** `OLV` `I will make your name remembered through every generation; / therefore the peoples shall praise you forever and ever.` → `I will preserve your name’s memory from generation to generation; / for this the peoples will thank you forever and ever.`

### `ch_46.json` (`8` verses edited; `12` total — Pass 2A `46:1, 9` notes intact; `46:8 == 46:12` intact)
- **`46:2`:** `OLV` `God is our refuge and our strength, / an ever-ready help proved in times of distress.` → `God stands as our shelter and our strength, / a help abundantly proven in distress.` | `ODV` `God is our safe refuge and our strength, / a thoroughly dependable help whenever distress strikes.` → `God is our secure shelter and our strength, / a help we can fully count on whenever trouble strikes.`
- **`46:3`:** `OLV` `Therefore we shall not be afraid though the earth gives way, / though the mountains topple into the depths of the seas,` → `So we will not tremble in fear, even when the earth shifts, / even when mountains topple into the sea’s deep heart,` | `ODV` `even if the earth gives way beneath us, / and the mountains collapse into the heart of the seas,` → `even if the earth shifts beneath our feet, / and mountains plunge into the ocean’s depths,`
- **`46:4`:** `OLV` `though its waters roar and surge with foam, / though the mountains tremble at its swelling fury.` → `though its waters boom and churn with foam, / and the mountains shudder at its rising surge.` *(`\nSelah` unchanged)*
- **`46:5`:** `OLV` `There is a river whose streams bring gladness to the city of God, / the sacred dwelling place of the Most High.` → `A river flows—its channels gladden God’s city, / the holy seat where the Most High dwells.` | `ODV` `A life-giving river sends its streams to bring joy to the city of God,` → `A river divides into streams that fill God’s city with joy,`
- **`46:6`:** `OLV` `God dwells within her; she shall never be shaken; / God comes to her aid at the break of dawn.` → `God abides in her center—she will never totter; / God comes to her rescue as morning breaks.`
- **`46:7`:** `OLV` `The nations roar in uproar, the kingdoms totter; / he lifts his voice, and the earth dissolves.` → `Nations rumble in tumult, kingdoms totter; / he sounds his voice—the earth melts away.`
- **`46:9`:** `OLV` `Come and behold the mighty deeds of Yahweh, / the awesome desolations he has wrought upon the earth!` → `Come and witness the deeds of Yahweh— / the stark desolations he has placed across the earth!`
- **`46:11`:** `OLV` `“Cease your striving and know that I am God! / I shall be exalted among the nations; / I shall be exalted throughout the earth!”` → `“Let your hands fall still and know that I am God! / High will I rise among the nations; / high will I rise throughout the earth!”`

### `ch_47.json` (`9` verses edited; `10` total)
- **`47:2`:** `OLV` `Clap your hands, all you peoples; / shout in triumph to God with cries of joy!` → `All you peoples, strike your palms in applause; / raise a triumphal shout to God with ringing song!` | `ODV` `Clap your hands, all you peoples of the earth; / raise a triumphant shout to God with joyful acclaim!` → `Everyone among the nations, applaud with open hands; / greet God with joyful, ringing shouts!`
- **`47:3`:** `OLV` `For Yahweh, the Most High, is awesome, / a great King over all the earth!` → `For Yahweh Most High inspires awe— / sovereign, great King across the whole earth!` *(clears `OAV==OLV` L2)*
- **`47:4`:** `OLV` `He subdues peoples beneath us, / and brings nations under our feet.` → `He brings peoples under our sway, / setting nations beneath our feet.` *(clears `OAV==OLV` L1)*
- **`47:5`:** `OLV` `He chooses our inheritance for us, / the pride of Jacob, whom he loves.` → `For us he selects our allotted heritage— / the splendor of Jacob, whom he loves.` *(`\nSelah` unchanged)*
- **`47:6`:** `OLV` `Yahweh to the sound of the trumpet blast!` → `Yahweh with the blast of the ram’s horn!`
- **`47:7`:** `OLV` `Sing praises to God, sing praises! / Sing praises to our King, sing praises!` → `Make melody to God, make melody! / Make melody to our King, make melody!`
- **`47:8`:** `OLV` `For God is King over all the earth; / sing praises with a skillful song!` → `For God rules as King over the whole earth; / sing a psalm of skilled understanding!`
- **`47:9`:** `OLV` `God reigns as king over the nations; / God is seated upon his holy throne.` → `God has claimed kingship over the nations; / God takes his seat on his holy throne.`
- **`47:10`:** `OLV` `The princes of the peoples gather together / as the people of the God of Abraham; / for the shields of the earth belong to God—he is greatly exalted!` → `The nobles of the nations assemble / to be the people of Abraham’s God; / to God belong the earth’s shields—exceedingly high is he exalted!` *(clears `OLV==ODV` L2)*

### `ch_48.json` (`12` verses edited; `15` total — Pass 2A `48:3, 15` `ODV` intact)
- **`48:2`:** `OLV` `Great is Yahweh and worthy of supreme praise / in the city of our God, upon his holy mountain.` → `Yahweh is great and richly to be praised / within our God’s city, on his holy mount.` *(clears `OLV==ODV` L2)*
- **`48:3`:** `OLV` `is Mount Zion in the far reaches of the north, / the city of the great King!` → `is Mount Zion along the far northern flanks of Zaphon, / the royal city of the great King!` *(clears `OLV==ODV` L3)*
- **`48:4`:** `OLV` `Within her citadels, God / has shown himself a stronghold.` → `Throughout her citadels, God / has revealed himself as a stronghold.` *(clears `OLV==ODV` L1)*
- **`48:7`:** `OLV` `Trembling took hold of them there, / anguish like a woman in labor.` → `Shuddering gripped them on that spot, / writhing pain like a woman giving birth.`
- **`48:8`:** `OLV` `By an east wind / you shatter the ships of Tarshish.` → `With a gale from the east / you break apart the ships of Tarshish.`
- **`48:9`:** `OLV` `Just as we had heard, so now we have seen / in the city of Yahweh of Hosts, in the city of our God: / God will establish her forever!` → `As once we heard, so now our eyes have seen / within the city of Yahweh of Hosts, the city of our God: / God will make her stand firm forever!` *(clears `OLV==ODV` L2; `\nSelah` unchanged)*
- **`48:10`:** `OLV` `We have meditated on your steadfast love, O God, / within the midst of your temple.` → `We have pondered your steadfast love, God, / in the heart of your temple.` | `ODV` `O God,` → `God,`
- **`48:11`:** `OLV` `Like your name, O God, so does your praise reach / to the farthest ends of the earth; / your right hand is filled with righteousness.` → `As far as your name, God, your praise extends / to the farthest rims of the earth; / righteousness fills your right hand.` | `ODV` `O God,` → `God,`
- **`48:12`:** `OLV` `Let Mount Zion rejoice, / let the daughters of Judah be glad because of your judgments!` → `May Mount Zion be glad; / let the daughters of Judah exult over your judgments!` *(clears `OAV==OLV` L1)*
- **`48:13`:** `OLV` `Walk about Zion and go all around her; / count every one of her towers!` → `Pace around Zion and circle her perimeter; / tally up every tower she holds!`
- **`48:14`:** `OLV` `Mark well her rampart, / walk through her citadels, / so that you may recount it to a coming generation:` → `Fix your attention upon her rampart; / inspect her citadels closely, / so you can pass the tale to a generation yet to come:`
- **`48:15`:** `OLV` `That this God is our God forever and ever; / he will be our guide even unto death!` → `That this very God is our God forever and ever; / he himself will lead us onward, even to death!` *(clears `OLV==ODV` L1 + archaic `unto`, retains doubled `God` for `H430`)*

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(42, 49))`:**
  `{'book': 'PSA', 'chapters': 7, 'verses': 99, 'issues': ['PSA 42: missing auditor_model', 'PSA 43: missing auditor_model', 'PSA 44: missing auditor_model', 'PSA 45: missing auditor_model', 'PSA 46: missing auditor_model', 'PSA 47: missing auditor_model', 'PSA 48: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 8, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 8, 'olv_yahweh': 8, 'odv_yahweh': 8, 'poetry': 93, 'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 42`: `auditor_model=''`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 43`: `auditor_model=''`, `vv=5`, `errs=[]`, `warns=[]`
  - `PSA 44`: `auditor_model=''`, `vv=27`, `errs=[]`, `warns=[]`
  - `PSA 45`: `auditor_model=''`, `vv=18`, `errs=[]`, `warns=[]`
  - `PSA 46`: `auditor_model=''`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 47`: `auditor_model=''`, `vv=10`, `errs=[]`, `warns=[]`
  - `PSA 48`: `auditor_model=''`, `vv=15`, `errs=[]`, `warns=[]`
- **Elohistic Psalter `H430`/`H410` Per-Chapter `God` Token Audit:**
  - `PSA 42`: `H430=10, H410=3` (`sum=13`) | `God`: `OAV=13, OLV=13, ODV=13` `[OK]`
  - `PSA 43`: `H430=7, H410=1` (`sum=8`) | `God`: `OAV=8, OLV=8, ODV=8` `[OK]`
  - `PSA 44`: `H430=5, H410=1` (lowercase `foreign god/deity` at `44:21`) | `God`: `OAV=5, OLV=5, ODV=5` `[OK]`
  - `PSA 45`: `H430=4, H410=0` | `God`: `OAV=4, OLV=4, ODV=4` `[OK]`
  - `PSA 46`: `H430=7, H410=0` | `God`: `OAV=7, OLV=7, ODV=7` `[OK]`
  - `PSA 47`: `H430=8, H410=0` | `God`: `OAV=8, OLV=8, ODV=8` `[OK]`
  - `PSA 48`: `H430=8, H410=0` | `God`: `OAV=8, OLV=8, ODV=8` `[OK]`
- **Pass 2B Clean-Room & Hygiene Suite:** `Echo hits: 0 []`; `Hygiene issues: 0 []`; `vocative O outside 45:7: 0`; `OAV==OLV lines: 0`; `OLV==ODV lines: 1` (`45:7 L1` hard lock); `Pass 2A edits intact: 6/6`.
- **Result:** Clean-room original, poetically resonant, zero errors, zero warnings (`7` expected `missing auditor_model` notices). Ready for Pass 3 Final Sign-Off.
