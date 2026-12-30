# Pass 2B Literary Polish, Clean-Room De-Echoing & Tier Separation Audit — Psalms (`PSA`) Batch B25 (`142–150`)

> **Scope:** `json/ot/PSA/ch_142.json` through `ch_150.json` (`9` chapters, `115` verses: `1` prose [`142:1`] / `114` poetry — the **final 9 chapters of the 66-book Bible**).
> **Governance:** Strictly bound by `CHARTER.md` (v2.0) and `data\ot\PSA\brief_PSA.md`.
> **Auditor Stamp Guard:** `"auditor_model": ""` preserved on **all 9 chapters** (Pass 3 applies the stamp).
> **Pass 2A Preservation:** **`0` `exegetical_note` edits** — all `6` Pass 2A `exegetical_note` edits (`142:1, 6; 143:3, 9; 144:14; 145:17`) and every other `exegetical_note` hash verified **100% unchanged verbatim** (SHA-256 verified).

---

## 1. Executive Summary & Per-Chapter Edit Counts

All **`115` verses** of **Psalms 142–150** were audited line-by-line across `OAV` (`analytical`), `OLV` (`literary`), and `ODV` (`dynamic`) for clean-room originality (KJV / ESV / NIV / NASB / BSB / CSB de-echoing), refrain and Hallelujah harmonization, register hygiene, and tier separation. A total of **`130` surgical main-text edits** were applied across `OAV` (`9`), `OLV` (`108`), and `ODV` (`13`), with **`0` `exegetical_note` edits**.

| Chapter | Verses | Prose / Poetry | `OAV` Edits | `OLV` Edits | `ODV` Edits | Total Edits | `exegetical_note` Edits | `auditor_model` |
|---|---:|---|---:|---:|---:|---:|---:|---|
| **`PSA 142`** | 8 | `1` / `7` | 0 | 8 | 4 | **12** | 0 | `""` |
| **`PSA 143`** | 12 | `0` / `12` | 1 | 12 | 1 | **14** | 0 | `""` |
| **`PSA 144`** | 15 | `0` / `15` | 2 | 14 | 3 | **19** | 0 | `""` |
| **`PSA 145`** | 21 | `0` / `21` | 2 | 19 | 3 | **24** | 0 | `""` |
| **`PSA 146`** | 10 | `0` / `10` | 2 | 10 | 0 | **12** | 0 | `""` |
| **`PSA 147`** | 20 | `0` / `20` | 1 | 20 | 1 | **22** | 0 | `""` |
| **`PSA 148`** | 14 | `0` / `14` | 1 | 11 | 0 | **12** | 0 | `""` |
| **`PSA 149`** | 9 | `0` / `9` | 0 | 8 | 0 | **8** | 0 | `""` |
| **`PSA 150`** | 6 | `0` / `6` | 0 | 6 | 1 | **7** | 0 | `""` |
| **Total** | **115** | **`1` / `114`** | **9** | **108** | **13** | **130** | **0** | **All `""`** |

---

## 2. Hallelujah, Refrain, Superscription & Finale Harmonization

| Pattern / Lock | Refs | Verified Harmonization Across Tiers | Status |
|---|---|---|---|
| **`10×` Imperative `הַלְלוּ־יָהּ`** | `146:1, 10; 147:1, 20; 148:1, 14; 149:1, 9; 150:1, 6` | `OAV`: **`Praise Yah!`** (`10/10`) · `OLV`: **`Praise Yah!`** (`10/10`) · `ODV`: **`Hallelujah!`** (`10/10`) — exact match to `104:35; 105:45; 106:1, 48; 111:1; 112:1; 113:1, 9; 115:18; 116:19; 117:2; 135:1, 3, 21`. | **PASS** |
| **Non-Imperative `תְּהַלֵּל יָהּ`** | `150:6` (tok 4) | **`Yah`** in all 3 tiers (`OAV`: `Let all the breath [everything-breathing] praise Yah!` · `OLV`: `Let all that draws breath praise Yah!` · `ODV`: `Let every living breath ring out in praise to Yah!`). Never `Hallelujah`. | **PASS** |
| **Superscriptions (`4` psalms)** | `142:1, 143:1, 144:1, 145:1` | Tier-distinct, zero collisions: `142:1` (`A Maskil [contemplative-poem] of David...` / `A Maskil of David; a prayer from when he was in the cave.` / `A Maskil by David...`); `143:1` (`A psalm [melody] of David.` / `A psalm of David.` / `A psalm by David.`); `144:1` (`Belonging to [Of] David.` / `Of David.` / `By David.`); `145:1` (`A praise-song [hymn] of David.` / `A song of praise of David.` / `A praise song by David.`). Matches `138:1` (`By David.`) style. | **PASS** |
| **`144:8 & 144:11` Refrain** | `144:7–8, 11` | Verbatim refrain parity maintained in all 3 tiers (`OLV`: `Snatch me free and save me from the grasp of foreign men, / whose mouths utter hollow deceit, / and whose right hand is a pledge of fraud—`). | **PASS** |
| **`144:12–15` Blessing Anaphora** | `144:12–15` | `OLV` keeps cohesive `may` blessing chain across `vv.12–14` and crisp `Blessed is the nation... / blessed is the nation...` anaphora in `v.15` (`ODV`: `How blessed are those... / how truly blessed are those...`). | **PASS** |
| **`145:1–2, 21` Inclusio** | `145:1, 2, 21` | `OAV`/`OLV` lock `forever and ever` (`3×`); `ODV` locks `for all eternity` (`3×`), breaking `145:1` L3 `OAV==ODV` collision cleanly. `מַלְכוּת` (*kingdom*) preserved across `145:11–13`. | **PASS** |
| **`148:1–5, 7–13` `הַלְלוּ` Anaphora** | `148:1–5, 7–13` | Crisp cosmic `Praise` / `Praise him` / `Let them ... praise` cadence preserved across celestial (`vv.1–5`) and terrestrial (`vv.7–13`) choirs with zero line collisions. | **PASS** |
| **`150:1–6` Grand Hallel Finale** | `150:1–6` | Driving `Praise him with ...` instrumental crescendo across `vv.3–5` culminating in `150:6` (`Let all that draws breath praise Yah! / Praise Yah!` · `Let every living breath ring out in praise to Yah! / Hallelujah!`). Zero echoes, zero collisions. | **PASS** |

---

## 3. Hygiene, Tier Separation & Hard-Lock Verification

| Gate / Lock | Pre-Edit Flags | Post-Edit Result | Status |
|---|---:|---|---|
| **Vocative `O`** (`OAV`/`OLV`/`ODV`) | `11` tokens / `9` tier-verse fields (`144:9 [3×], 146:1 [2×], 146:10 [2×], 147:12 [4×]`) | **`0`** across all 115 vv / 3 tiers | **PASS** |
| **Archaisms** (`shall`/`lest`/`unto`/`thee`/`thy`/`thou`/`ye`/`thine`/`hath`/`doth`/`-eth`) | `15` tokens / `12` tier-verse fields (`14× shall`: `143:7 OAV`, `145:4 [2×], 6, 7, 10 [2×], 11, 21 OLV`, `145:10 [2×] OAV`, `146:10 OLV`, `148:6 OAV/OLV`; `1× lest`: `143:7 OLV`) | **`0`** across all 115 vv / 3 tiers | **PASS** |
| **`ODV` Contractions** (excl. possessives) | `0` | **`0`** | **PASS** |
| **Unintended Tier Collisions** (whole-verse & line-level) | `15` line collisions across `14` vv (`142:6, 8; 143:1, 7, 9; 144:1 [ALL_EQ]; 145:1 [2×], 20; 147:12; 148:1, 2, 3, 5; 150:4`) | **`0`** unintended collisions (only hard-locked `Praise Yah!` [`10×`] & `Selah` [`1×` `143:6`]) | **PASS** |
| **Clean-Room Echo Scan** (`OLV`/`ODV` vs KJV/ESV/NIV/NASB/BSB/CSB) | Heavy verbatim matches across `142–150` | **`0`** hits across 47 targeted high-risk published-translation clause checks | **PASS** |
| **Quotes / Brackets / Markdown / Doubled Words / NFC** | `0` | **`0`** ASCII quotes, **`0`** unbalanced curly quotes, **`0`** single `[...]` in `OLV`/`ODV`, **`0`** `*`/`_`, **`0`** doubled words, `100%` NFC | **PASS** |
| **`H3068` / `H3069` / `H3050`** | `40` / `0` / `11` | **`40 YHWH / 40 Yahweh / 40 Yahweh`**, `0` `LORD`, `H3069=0`, `H3050=11` (`10×` impv + `150:6` `Yah`) | **PASS** |
| **Prose / Poetry / *Selah* / K/Q** | `1 / 114 / 1 / 3` | **`prose=1 (142:1)`, `poetry=114`, `Selah=1 (143:6)`, `K/Q=3/3 (145:6; 147:19; 148:2)`** | **PASS** |
| **Gender / Lexical Locks** | Exact | `144:9` (`2×` false `Sp2fs` → `2ms`), `146:10 (1×)` + `147:12–14 (6×)` genuine `2fs`, `148:7` *sea monsters/dragons*, `145` missing *nun* notes-only, `150:6` `Swete Ps 151` notes-only | **PASS** |
| **Pass 2A `exegetical_note` Preservation** | `6` edits | **`6 / 6` exact verbatim + SHA-256 unchanged across all 115 notes (`0` edits)** | **PASS** |

---

## 4. Complete Itemized Before / After Edit Log (`130` Edits)

| # | Ref | Tier | Before | After |
|---:|---|---|---|---|
| 1 | `PSA 142:1` | `OLV` | A Maskil of David, when he was in the cave. A prayer. | A Maskil of David; a prayer from when he was in the cave. |
| 2 | `PSA 142:1` | `ODV` | A Maskil of David, composed while he was hiding in the cave. A prayer. | A Maskil by David, composed while he was hiding in the cave. A prayer. |
| 3 | `PSA 142:2` | `OLV` | With my voice I cry aloud to Yahweh; / with my voice I plead for mercy from Yahweh. | My voice cries out aloud to Yahweh; / my voice entreats Yahweh for favor. |
| 4 | `PSA 142:3` | `OLV` | I pour out my complaint before him; / before him I lay bare my distress. | I pour out my grievance before him; / my distress I lay open before him. |
| 5 | `PSA 142:4` | `OLV` | When my spirit grows faint within me, / it is you who know my path; / along the way where I walk they have concealed a snare for me. | When my spirit ebbs low within me, / you still know my track; / along the road I tread they have buried a snare for me. |
| 6 | `PSA 142:5` | `OLV` | Look to the right and see— / there is no one who takes notice of me; / every place of escape has vanished from me, / and no one cares for my life. | Turn to the right and look— / no acquaintance stands to recognize me; / every refuge of flight has failed me; / not one person looks after my life. |
| 7 | `PSA 142:6` | `OLV` | I cry out to you, Yahweh; / I declare, “You are my refuge, / my portion in the land of the living.” | To you, Yahweh, I raise my cry; / I declare, “You are my refuge, / my allotted portion in the land of the living.” |
| 8 | `PSA 142:6` | `ODV` | I cry out to you, Yahweh; / I say, “You alone are my shelter, / my cherished portion in the land of the living.” | I cry out to you, Yahweh; / I say, “You alone are my shelter, / my cherished share in the land of the living.” |
| 9 | `PSA 142:7` | `OLV` | Attend to my urgent cry, for I am brought exceedingly low; / rescue me from my pursuers, for they are too strong for me. | Hear my ringing cry, for I have sunk very low; / snatch me from my pursuers, for they outmatch me in strength. |
| 10 | `PSA 142:7` | `ODV` | Pay close attention to my desperate cry, for I have been brought very low; / rescue me from my pursuers, for they are far stronger than I am. | Listen closely to my desperate cry, for I have been pressed down low; / save me from the ones hunting me, for they far outmatch me. |
| 11 | `PSA 142:8` | `OLV` | Bring my soul out of this prison, / so that I may give thanks to your name; / the righteous will gather around me, / for you will deal bountifully with me. | Draw my soul out of this prison, / that I may offer thanks to your name; / the righteous will gather around me, / because you will act generously toward me. |
| 12 | `PSA 142:8` | `ODV` | Lead me out of this place of confinement, / so that I may give thanks to your name; / then the righteous will crowd around me in celebration, / because you have treated me with such kindness. | Lead me out of this place of confinement, / so that I may give thanks to your name; / then the righteous will crowd around me in celebration, / because you will bless me so generously. |
| 13 | `PSA 143:1` | `OLV` | A psalm of David. / Yahweh, hear my prayer; / give ear to my pleas for mercy; / in your faithfulness answer me, and in your righteousness. | A psalm of David. / Hear my prayer, Yahweh; / lend your ear to my pleas for mercy; / answer me in your faithfulness, in your righteousness. |
| 14 | `PSA 143:1` | `ODV` | A psalm of David. / Yahweh, listen to my prayer; / turn your ear to my heartfelt pleas; / in your faithfulness answer me, and in your righteousness rescue me. | A psalm by David. / Yahweh, listen to my prayer; / turn your ear to my heartfelt pleas; / in your faithfulness answer me, and in your righteousness rescue me. |
| 15 | `PSA 143:2` | `OLV` | Do not enter into judgment with your servant, / for no one living stands righteous before you. | Do not put your servant on trial in judgment, / for not one living person is righteous before you. |
| 16 | `PSA 143:3` | `OLV` | For the enemy has hunted down my soul; / he has crushed my life down to the dust; / he has consigned me to dark places like those long dead. | For the enemy has hunted down my soul; / he has crushed my life down to the dust; / he has relegated me to gloomy depths like those dead long ago. |
| 17 | `PSA 143:4` | `OLV` | Therefore my spirit grows faint within me; / my heart within me is stricken with numbness. | So my spirit flags within me; / inside my chest my heart grows desolate. |
| 18 | `PSA 143:5` | `OLV` | I remember the days of old; / I meditate on all that you have done; / I ponder the works of your hands. | I recall the days of antiquity; / I reflect on all you have accomplished; / I contemplate the work of your hands. |
| 19 | `PSA 143:6` | `OLV` | I stretch out my hands toward you; / my soul thirsts for you like a parched land. / Selah | I spread my hands wide toward you; / like parched earth, my soul yearns for you. / Selah |
| 20 | `PSA 143:7` | `OAV` | Hasten, answer me, YHWH—my spirit has come-to-an-end! / Do not hide your face from me, / or I shall be-likened with those-going-down [to the] pit. | Hasten, answer me, YHWH—my spirit has come-to-an-end! / Do not hide your face from me, / or I will be-likened with those-going-down [to the] pit. |
| 21 | `PSA 143:7` | `OLV` | Answer me swiftly, Yahweh—my spirit fails! / Do not hide your face from me, / lest I become like those who go down to the pit. | Hurry to answer me, Yahweh—my spirit is failing! / Do not conceal your face from me, / or I will be counted among those descending to the pit. |
| 22 | `PSA 143:8` | `OLV` | Let me hear of your steadfast love in the morning, / for in you I have placed my trust; / make known to me the way I should walk, / for to you I lift up my soul. | By morning let me hear your steadfast love, / for my trust rests in you; / show me the path I ought to tread, / for I raise my soul to you. |
| 23 | `PSA 143:9` | `OLV` | Rescue me from my enemies, Yahweh; / to you I flee to hide myself. | Save me from my foes, Yahweh; / with you I have hidden myself. |
| 24 | `PSA 143:10` | `OLV` | Teach me to carry out your will, / for you are my God; / may your good Spirit lead me upon level ground. | Instruct me to fulfill your will, / for indeed you are my God; / may your good Spirit guide me across a level land. |
| 25 | `PSA 143:11` | `OLV` | For the sake of your name, Yahweh, preserve my life; / in your righteousness lead my soul out of distress. | For your name’s honor, Yahweh, keep me alive; / in your righteousness guide my soul out of trouble. |
| 26 | `PSA 143:12` | `OLV` | In your steadfast love silence my enemies, / and destroy all the adversaries of my soul, / for I am your servant. | By your steadfast love cut off my foes, / and sweep away all who oppose my soul, / for I am your servant. |
| 27 | `PSA 144:1` | `OAV` | Of David. / Blessed [be] YHWH my Rock, / the-one-training my hands for the battle, / my fingers for the war— | Belonging to [Of] David. / Blessed [be] YHWH my Rock, / the-one-training my hands for the battle, / my fingers for the war— |
| 28 | `PSA 144:1` | `OLV` | Of David. / Blessed be Yahweh my Rock, / who trains my hands for combat / and my fingers for battle— | Of David. / Praise be to Yahweh, my Rock, / who schools my hands for combat / and prepares my fingers for battle— |
| 29 | `PSA 144:1` | `ODV` | Of David. / May Yahweh my Rock be blessed, / the one who trains my hands for combat / and steadies my fingers for battle— | By David. / May Yahweh my Rock be blessed, / the one who trains my hands for combat / and steadies my fingers for battle— |
| 30 | `PSA 144:2` | `OLV` | my steadfast love and my fortress, my stronghold and my deliverer, / my shield and the one in whom I take refuge, / who subdues my people beneath me. | my steadfast love and my bastion, my high refuge and my rescuer, / my shield in whom I shelter, / the one who subjects my people to me. |
| 31 | `PSA 144:3` | `OLV` | Yahweh, what is a mortal that you take note of him, / or a human being that you think of him? | Yahweh, what is a mortal that you should care to know him, / or a human child that you pay him regard? |
| 32 | `PSA 144:4` | `OLV` | A mortal is like a fleeting vapor; / his days are like a passing shadow. | A mortal resembles a vanishing breath; / his days drift past like a fading shadow. |
| 33 | `PSA 144:5` | `OLV` | Yahweh, bow your heavens and come down; / touch the mountains, and they will smoke! | Bend down your heavens, Yahweh, and descend; / lay your touch on the mountains until they smoke! |
| 34 | `PSA 144:6` | `OLV` | Flash forth lightning and scatter them; / shoot your arrows and throw them into rout! | Hurl out lightning flashes and disperse them; / fire your arrows and panic their ranks! |
| 35 | `PSA 144:7` | `OLV` | Reach down your hands from on high; / rescue me and deliver me from the surging waters, / from the hand of foreigners, | Extend your hands from above; / snatch me free and save me from deep waters, / out of the grasp of foreign men, |
| 36 | `PSA 144:8` | `OLV` | whose mouths speak empty lies, / and whose right hand is a right hand of falsehood. | whose mouths utter hollow deceit, / and whose right hand is a pledge of fraud. |
| 37 | `PSA 144:9` | `OAV` | O God, a new song I will sing to you; / on a harp [lute] of ten-strings I will make-melody to you— | God, a new song I will sing to you; / on a harp [lute] of ten-strings I will make-melody to you— |
| 38 | `PSA 144:9` | `OLV` | O God, I will sing a new song to you; / on a ten-stringed harp I will make music to you— | God, a fresh song I will sing to you; / upon a ten-stringed harp I will sound melody to you— |
| 39 | `PSA 144:9` | `ODV` | O God, I will sing a brand-new song to you; / I will play melodies of praise to you on a ten-stringed harp— | God, I will sing a brand-new song to you; / I will play melodies of praise to you on a ten-stringed harp— |
| 40 | `PSA 144:10` | `OLV` | to him who grants victory to kings, / who rescues David his servant from the deadly sword. | to the one granting triumph to kings, / who delivers his servant David from the brutal sword. |
| 41 | `PSA 144:11` | `OLV` | Rescue me and deliver me from the hand of foreigners, / whose mouths speak empty lies, / and whose right hand is a right hand of falsehood— | Snatch me free and save me from the grasp of foreign men, / whose mouths utter hollow deceit, / and whose right hand is a pledge of fraud— |
| 42 | `PSA 144:13` | `OLV` | may our granaries be brimming, supplying every kind of produce, / and our flocks bring forth thousands and tens of thousands in our pastures; | may our granaries be brimming, supplying every kind of produce, / and may our flocks multiply by thousands, by tens of thousands in our fields; |
| 43 | `PSA 144:14` | `OLV` | may our cattle be heavy with young, / with no breach in the walls and no exile, / and no cry of distress in our city squares. | may our cattle be heavy with young, / with no breach in the walls and no exile, / and no outcry of anguish in our public squares. |
| 44 | `PSA 144:15` | `OLV` | Blessed are the people to whom such blessings fall; / blessed are the people whose God is Yahweh! | Blessed is the nation that knows such bounty; / blessed is the nation whose God is Yahweh! |
| 45 | `PSA 144:15` | `ODV` | How blessed are the people who enjoy such peace and plenty; / how truly blessed are the people whose God is Yahweh! | How blessed are those who enjoy such peace and plenty; / how truly blessed are those whose God is Yahweh! |
| 46 | `PSA 145:1` | `OAV` | A song-of-praise of David. / I will exalt you, my God the King, / and I will bless your name forever and ever. | A praise-song [hymn] of David. / I will exalt you, my God the King, / and I will bless your name forever and ever. |
| 47 | `PSA 145:1` | `ODV` | A song of praise of David. / I will lift you high, my God, the King, / and I will bless your name forever and ever. | A praise song by David. / I will lift you high, my God, the King, / and bless your name for all eternity. |
| 48 | `PSA 145:2` | `ODV` | Day after day I will bless you, / and celebrate your name forever and ever. | Day after day I will bless you, / and celebrate your name for all eternity. |
| 49 | `PSA 145:3` | `OLV` | Great is Yahweh and worthy of boundless praise; / his greatness is beyond all searching out. | Yahweh is great and richly to be praised; / no mind can measure the reach of his greatness. |
| 50 | `PSA 145:4` | `OLV` | One generation shall commend your works to another, / and they shall proclaim your mighty acts. | One generation will laud your works to the next, / and declare your mighty acts. |
| 51 | `PSA 145:5` | `OLV` | On the glorious splendor of your majesty, / and on the account of your wondrous works I will meditate. | Of the radiant splendor of your majesty, / and the story of your wonders I will muse. |
| 52 | `PSA 145:6` | `OLV` | They shall speak of the power of your awesome deeds, / and I will recount your greatness. | They will declare the force of your awesome acts, / and I will tell out your greatness. |
| 53 | `PSA 145:7` | `OLV` | They shall pour forth the renown of your abundant goodness, / and ring out in joyful song over your righteousness. | They will pour out the memory of your rich goodness, / and sing aloud with joy over your righteousness. |
| 54 | `PSA 145:8` | `OLV` | Gracious and compassionate is Yahweh, / slow to anger and abounding in steadfast love. | Gracious and compassionate is Yahweh, / slow to anger and great in steadfast love. |
| 55 | `PSA 145:9` | `OLV` | Yahweh is good to all, / and his tender mercies rest upon all that he has made. | Yahweh extends goodness to everyone, / and his compassion rests over all his works. |
| 56 | `PSA 145:10` | `OAV` | All your works shall give-thanks-to you, YHWH, / and your faithful-ones shall bless you. | All your works will give-thanks-to you, YHWH, / and your faithful-ones will bless you. |
| 57 | `PSA 145:10` | `OLV` | All your works shall give thanks to you, Yahweh, / and your faithful ones shall bless you. | All that you have made will give thanks to you, Yahweh, / and your faithful ones will bless you. |
| 58 | `PSA 145:11` | `OLV` | They shall tell of the glory of your kingdom, / and speak of your mighty power, | They will recount the glory of your kingdom, / and tell of your mighty power, |
| 59 | `PSA 145:12` | `OLV` | to make known to all humankind his mighty deeds, / and the glorious splendor of his kingdom. | so humankind may know his mighty works, / and the dazzling glory of his kingdom. |
| 60 | `PSA 145:13` | `OLV` | Your kingdom is an everlasting kingdom, / and your dominion endures through every generation. | Your kingdom is a reign of all ages, / and your dominion lasts through every generation. |
| 61 | `PSA 145:14` | `OLV` | Yahweh upholds all who are falling, / and raises up all who are bowed down. | Yahweh sustains everyone who stumbles, / and lifts upright all who are bent low. |
| 62 | `PSA 145:15` | `OLV` | The eyes of all look expectantly to you, / and you give them their food in due season. | All eyes wait in hope upon you, / and you provide their food at the right time. |
| 63 | `PSA 145:16` | `OLV` | You open wide your hand, / and satisfy the desire of every living creature. | You spread open your hand, / and fill every living creature to its heart’s desire. |
| 64 | `PSA 145:17` | `OLV` | Yahweh is righteous in all his ways, / and faithful in all his deeds. | Yahweh is righteous throughout all his ways, / and loyal in every single work. |
| 65 | `PSA 145:18` | `OLV` | Yahweh is near to all who call upon him, / to all who call upon him in truth. | Yahweh draws close to all who invoke him, / to everyone who calls on him in truth. |
| 66 | `PSA 145:19` | `OLV` | He fulfills the desire of those who fear him; / he hears their cry for help and delivers them. | He grants the longing of those who revere him; / he listens to their cry and brings them rescue. |
| 67 | `PSA 145:20` | `OLV` | Yahweh watches over all who love him, / but all the wicked he will destroy. | Yahweh guards everyone who loves him, / yet he will destroy each of the wicked. |
| 68 | `PSA 145:21` | `OLV` | My mouth shall speak the praise of Yahweh, / and let all flesh bless his holy name forever and ever! | My mouth will voice the praise of Yahweh, / and let all flesh bless his holy name forever and ever! |
| 69 | `PSA 145:21` | `ODV` | My mouth will proclaim the praise of Yahweh, / and let every living creature bless his holy name forever and ever! | My mouth will proclaim the praise of Yahweh, / and let every living creature bless his holy name for all eternity! |
| 70 | `PSA 146:1` | `OAV` | Praise Yah! / Praise, O my soul, YHWH! | Praise Yah! / Praise, my soul, YHWH! |
| 71 | `PSA 146:1` | `OLV` | Praise Yah! / Praise Yahweh, O my soul! | Praise Yah! / Praise Yahweh, my soul! |
| 72 | `PSA 146:2` | `OLV` | I will praise Yahweh as long as I live; / I will sing praise to my God while I have my being. | Through all my days I will praise Yahweh; / while breath remains in me, I will make music to my God. |
| 73 | `PSA 146:3` | `OLV` | Do not put your trust in princes, / in a mortal human who cannot save. | Place no trust in earthly nobles, / or in a mortal child who holds no power to save. |
| 74 | `PSA 146:4` | `OLV` | When his breath departs, he returns to the ground; / on that very day his plans perish. | Once his breath leaves, he goes back to the soil; / that very day his plans come to nothing. |
| 75 | `PSA 146:5` | `OLV` | Blessed is the one whose help is the God of Jacob, / whose hope rests upon Yahweh his God— | Blessed is the soul whose helper is the God of Jacob, / whose hope stays fixed on Yahweh his God— |
| 76 | `PSA 146:6` | `OLV` | the Maker of heaven and earth, / the sea, and all that fills them, / who keeps faithfulness forever; | who shaped the heavens and the earth, / the sea, and all that lives within them, / who stays true to his word forever; |
| 77 | `PSA 146:7` | `OLV` | who executes justice for the oppressed / and gives bread to the hungry. / Yahweh sets the prisoners free; | who secures justice for the oppressed, / and provides bread for the hungry. / Yahweh breaks open the chains of prisoners; |
| 78 | `PSA 146:8` | `OLV` | Yahweh opens the eyes of the blind; / Yahweh lifts up those who are bowed down; / Yahweh loves the righteous. | Yahweh unseals the eyes of the blind; / Yahweh straightens those who are stooped low; / Yahweh holds dear the righteous. |
| 79 | `PSA 146:9` | `OLV` | Yahweh watches over the sojourners; / he upholds the fatherless and the widow, / but the way of the wicked he brings to ruin. | Yahweh safeguards the sojourners; / he relieves the orphan and the widow, / yet he thwarts the road of the wicked. |
| 80 | `PSA 146:10` | `OAV` | YHWH will reign forever— / your God, O Zion, to generation and generation! / Praise Yah! | YHWH will reign forever— / your God, Zion, to generation and generation! / Praise Yah! |
| 81 | `PSA 146:10` | `OLV` | Yahweh shall reign forever— / your God, O Zion, to all generations! / Praise Yah! | Yahweh will reign forever— / your God, Zion, from age to age! / Praise Yah! |
| 82 | `PSA 147:1` | `OLV` | Praise Yah! / How good it is to sing praises to our God, / for he is gracious, and praise is fitting and lovely. | Praise Yah! / Good indeed it is to sing melody to our God; / what a joy it is, how fitting to offer praise. |
| 83 | `PSA 147:1` | `ODV` | Hallelujah! / How good it is to sing melodies of praise to our God, / for he is delightful, and offering praise to him is right and lovely. | Hallelujah! / How good it is to sing melodies of praise to our God, / for it is a joy, and offering praise to him is right and lovely. |
| 84 | `PSA 147:2` | `OLV` | Yahweh rebuilds Jerusalem; / he gathers the outcasts of Israel. | Yahweh raises Jerusalem up again; / he gathers back Israel’s banished ones. |
| 85 | `PSA 147:3` | `OLV` | He heals the brokenhearted / and binds up their wounds. | He mends those shattered in heart, / and wraps their aching wounds. |
| 86 | `PSA 147:4` | `OLV` | He determines the number of the stars; / he calls every one of them by name. | He tallies the full host of the stars; / he names each single one of them. |
| 87 | `PSA 147:5` | `OLV` | Great is our Lord and mighty in power; / his understanding is beyond all measure. | Our Lord is great and vast in strength; / his insight knows no count. |
| 88 | `PSA 147:6` | `OLV` | Yahweh lifts up the humble, / but casts the wicked down to the ground. | Yahweh sustains the humble, / yet thrusts the wicked low to the ground. |
| 89 | `PSA 147:7` | `OLV` | Sing to Yahweh with thanksgiving; / make music to our God upon the lyre— | Answer Yahweh with songs of thanks; / play to our God upon the lyre— |
| 90 | `PSA 147:8` | `OLV` | who covers the heavens with clouds, / who prepares rain for the earth, / who makes grass sprout upon the mountains; | who drapes the heavens with clouds, / who readies rain for the land, / who sprouts fresh grass across the mountains; |
| 91 | `PSA 147:9` | `OLV` | who gives to the animals their food, / and to the young ravens when they cry. | who hands the wild beast its daily meal, / and feeds the fledgling ravens as they call. |
| 92 | `PSA 147:10` | `OLV` | His delight is not in the strength of the horse, / nor is his pleasure in the legs of a warrior. | He seeks no joy in the power of a horse, / nor favors the swift legs of a man. |
| 93 | `PSA 147:11` | `OLV` | Yahweh takes pleasure in those who fear him, / in those who hope in his steadfast love. | Yahweh finds delight in those who revere him, / in those awaiting his steadfast love. |
| 94 | `PSA 147:12` | `OAV` | Laud, O Jerusalem, YHWH; / praise your God, O Zion! | Laud, Jerusalem, YHWH; / praise your God, Zion! |
| 95 | `PSA 147:12` | `OLV` | Extol Yahweh, O Jerusalem; / praise your God, O Zion! | Extol Yahweh, Jerusalem; / give praise to your God, Zion! |
| 96 | `PSA 147:13` | `OLV` | For he has strengthened the bars of your gates; / he has blessed your children within you. | He has bolted fast the bars of your gates, / and showered blessing on the children inside you. |
| 97 | `PSA 147:14` | `OLV` | He makes peace within your borders; / he fills you with the finest of wheat. | He sets calm peace along your border; / with the richest wheat he makes you full. |
| 98 | `PSA 147:15` | `OLV` | He sends out his command to the earth; / his word runs swiftly. | He dispatches his decree to the earth; / his word speeds swiftly onward. |
| 99 | `PSA 147:16` | `OLV` | He spreads snow like fleece of wool; / he scatters hoarfrost like ashes. | He lays down snow like soft white wool; / he tosses hoarfrost across the ground like ash. |
| 100 | `PSA 147:17` | `OLV` | He hurls down his ice like crumbs of bread; / who can stand before his icy blast? | He casts his hail down like scattered crumbs; / who can bear up against his biting cold? |
| 101 | `PSA 147:18` | `OLV` | He sends forth his word and melts them; / he makes his wind blow, and the waters flow. | He speaks his word and thaws them out; / he stirs his wind, and streams begin to run. |
| 102 | `PSA 147:19` | `OLV` | He declares his words to Jacob, / his statutes and his ordinances to Israel. | He proclaims his words to Jacob, / his decrees and judgments to Israel. |
| 103 | `PSA 147:20` | `OLV` | He has not dealt thus with any other nation; / they do not know his ordinances. / Praise Yah! | With no other nation has he acted so; / they remain strangers to his decrees. / Praise Yah! |
| 104 | `PSA 148:1` | `OLV` | Praise Yah! / Praise Yahweh from the heavens; / praise him in the heights above! | Praise Yah! / From the heavens, praise Yahweh; / praise him up in the highest realms! |
| 105 | `PSA 148:2` | `OLV` | Praise him, all his angels; / praise him, all his heavenly hosts! | Praise him, every one of his angels; / praise him, all his heavenly hosts! |
| 106 | `PSA 148:3` | `OLV` | Praise him, sun and moon; / praise him, all you shining stars! | Praise him, both sun and moon; / praise him, every star of light! |
| 107 | `PSA 148:4` | `OLV` | Praise him, you highest heavens, / and you waters above the heavens! | Praise him, highest of heavens, / and waters spread above the heavens! |
| 108 | `PSA 148:5` | `OLV` | Let them praise the name of Yahweh, / for he commanded and they were created! | Let them all praise the name of Yahweh, / for he gave command, and they were created! |
| 109 | `PSA 148:6` | `OAV` | And he caused-them-to-stand forever [and] ever; / a decree he set, and it shall not pass-away. | And he caused-them-to-stand forever [and] ever; / a decree he set, and it will not pass-away. |
| 110 | `PSA 148:6` | `OLV` | He established them forever and ever; / he fixed a decree that shall not pass away. | He fixed them firmly forever and ever; / he set a law that will never pass away. |
| 111 | `PSA 148:8` | `OLV` | lightning fire and hail, snow and thick mist, / stormy wind fulfilling his word; | lightning fire and hail, snow and thick mist, / fierce storm wind obeying his word; |
| 112 | `PSA 148:10` | `OLV` | wild beasts and all livestock, / creeping things and winged birds; | wild creatures and tame herds, / small creeping life and winged fowl; |
| 113 | `PSA 148:11` | `OLV` | kings of the earth and all peoples, / princes and all rulers of the earth; | kings of the earth and every nation, / princes and every judge on earth; |
| 114 | `PSA 148:13` | `OLV` | Let them praise the name of Yahweh, / for his name alone is exalted; / his majesty towers above earth and heaven! | Let them lift praise to Yahweh’s name, / for his name alone is lifted high; / his majesty crowns both earth and heaven! |
| 115 | `PSA 148:14` | `OLV` | He has raised up a horn of strength for his people, / the praise of all his faithful ones, / of the people of Israel, the nation close to his heart. / Praise Yah! | He has lifted high a horn for his people, / the praise of all his faithful ones, / for Israel, the people kept close to him. / Praise Yah! |
| 116 | `PSA 149:1` | `OLV` | Praise Yah! / Sing to Yahweh a new song, / his praise in the assembly of the faithful! | Praise Yah! / Raise a new song to Yahweh, / sounding his praise among the faithful gathered! |
| 117 | `PSA 149:2` | `OLV` | Let Israel be glad in its Maker; / let the children of Zion rejoice in their King! | Let Israel delight in its Maker; / let Zion’s children exult in their King! |
| 118 | `PSA 149:3` | `OLV` | Let them praise his name with dancing, / and make music to him with tambourine and lyre! | Let them praise his name in dancing, / and sound melody with tambourine and lyre! |
| 119 | `PSA 149:4` | `OLV` | For Yahweh takes pleasure in his people; / he crowns the humble with deliverance. | For Yahweh delights in his own people; / he adorns the humble with deliverance. |
| 120 | `PSA 149:5` | `OLV` | Let the faithful exult in glory; / let them sing for joy upon their beds. | Let the faithful rejoice in honor; / let them ring out with joy upon their beds. |
| 121 | `PSA 149:6` | `OLV` | Let the high praises of God be in their throats, / and two-edged swords in their hands, | With exalted praises of God in their throats, / and a two-edged sword gripped in their hands, |
| 122 | `PSA 149:7` | `OLV` | to execute vengeance upon the nations / and punishments upon the peoples; | to carry out vengeance among the nations / and punishment among the peoples; |
| 123 | `PSA 149:8` | `OLV` | to bind their kings with chains / and their nobles with fetters of iron; | to fasten their kings in fetters / and their nobles in iron shackles; |
| 124 | `PSA 150:1` | `OLV` | Praise Yah! / Praise God in his sanctuary; / praise him in his mighty expanse! | Praise Yah! / Praise God inside his sanctuary; / praise him across the vault of his strength! |
| 125 | `PSA 150:2` | `OLV` | Praise him for his mighty deeds; / praise him according to his surpassing greatness! | Praise him for his acts of might; / praise him as his vast greatness deserves! |
| 126 | `PSA 150:3` | `OLV` | Praise him with the blast of the ram’s horn; / praise him with harp and lyre! | Praise him with the ram’s horn blast; / praise him with the lute and lyre! |
| 127 | `PSA 150:4` | `OLV` | Praise him with tambourine and dance; / praise him with stringed instruments and flute! | Praise him with timbrel and dance; / praise him with strings and flute! |
| 128 | `PSA 150:5` | `OLV` | Praise him with resounding cymbals; / praise him with clashing cymbals! | Praise him with clear-toned cymbals; / praise him with triumphant clashing cymbals! |
| 129 | `PSA 150:6` | `OLV` | Let everything that breathes praise Yah! / Praise Yah! | Let all that draws breath praise Yah! / Praise Yah! |
| 130 | `PSA 150:6` | `ODV` | Let everything that has breath sing praise to Yah! / Hallelujah! | Let every living breath ring out in praise to Yah! / Hallelujah! |

---

## 5. Post-Edit Official Verifier Outputs

### `verify_wisdom.verify_range("PSA", range(142, 151))`
```python
{
  'book': 'PSA', 'chapters': 9, 'verses': 115,
  'issues': [
    'PSA 142: missing auditor_model', 'PSA 143: missing auditor_model',
    'PSA 144: missing auditor_model', 'PSA 145: missing auditor_model',
    'PSA 146: missing auditor_model', 'PSA 147: missing auditor_model',
    'PSA 148: missing auditor_model', 'PSA 149: missing auditor_model',
    'PSA 150: missing auditor_model'
  ],
  'warnings': [], 'info': [],
  'h3068': 40, 'h3069': 0, 'h3050': 11,
  'oav_yhwh': 40, 'olv_yahweh': 40, 'odv_yahweh': 40,
  'poetry': 114, 'sheol_ok': 0,
  'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0
}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)`
```python
[(142, ([], [])), (143, ([], [])), (144, ([], [])), (145, ([], [])),
 (146, ([], [])), (147, ([], [])), (148, ([], [])), (149, ([], [])), (150, ([], []))]
```
