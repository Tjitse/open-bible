# Pass 2B Audit Report — Jeremiah (`JER`) Chapters 5–8

- **Scope:** `json/ot/JER/ch_05.json`–`ch_08.json` (`4` chapters, **`118` verses**, `OAV`/`OLV`/`ODV`)
- **Governance:** `CHARTER.md` v2.0, `data\ot\JER\brief_JER.md`, `data\ot\glossary_major_prophets.json`, prior Pass 2A report `exports\audit\OT_JER_5_8_pass2a.md`
- **Status:** **`auditor_model` kept `""` on all 4 chapters** (reserved for Pass 3). **`73` surgical verse edits** applied (`ch_05`: `18`, `ch_06`: `18`, `ch_07`: `21`, `ch_08`: `16`). Zero `exegetical_note` edits (all Pass 2A philological, BDB, WLC, and Swete LXX verifications left completely untouched).

---

## 1. Ground-Truth & Hygiene Verification Summary

| Check | Result | Notes |
|---|---|---|
| Verse / poetry / prose counts | **`118` vv (`82` poetry / `36` prose)** | Matches `brief_JER.md` §3 (`5:1–31`, `6:1–30`, `7:29`, `8:4–23` poetry); `0` `\n` parity mismatches across `OAV`/`OLV`/`ODV` |
| Divine name locks (`H3068`/`H3069`) | **`54/54/54`** | `H3068=53`, `H3069=1` (`7:20` compound `אֲדֹנָי יְהֹוִה`: `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`); `0` all-caps `LORD` |
| All 11 Pass 2A locks | **11/11 intact** | Verified programmatically: `5:1, 5:6, 5:7, 6:1, 6:7, 6:9, 6:29` (`OAV`: *“In vain refining has gone-on,”*; `OLV`: *“In vain the refining continues,”*; `ODV`: *“All the refining goes on in vain,”*), `7:21, 7:32` (`fifteen times`), `8:14, 8:15`; plus `11v/12p` K/Q & `8:23 [EV 9:1]` |
| Internal parallel consistency | **Pass** | Exact tier parity across `5:9 == 5:29`, `6:13 == 8:10b`, `6:14 == 8:11`, `6:15 == 8:12`, `7:3/5/7`, `7:4/8`, and `7:10/11/14/30` (*“carries my name”* in `OLV`) |
| Leitmotifs & glossary | **Pass** | `נְאֻם־יְהוָה` (`16×`), `כֹּה אָמַר יְהוָה`, `יְהוָה צְבָאוֹת` (`6×` title + `8:2` astral host), `שׁוּב`/`מְשׁוּבָה` (`7+2×`), `בָּגַד` (`2×`), `שַׁמָּה` (`5:30`, `8:21` tightened `OLV` `dismay` → **`horror`**), `תֹּפֶת` (`3×`), `מָאַס` (`5×`), `מוּסָר` (`2×`), `אֱמוּנָה` (`3×`), `שֶׁקֶר` (`9×`), `שֶׁבֶר` (`6:1, 6:14, 8:11, 8:21` restored via **`fracture`/`shattering`**!), `כָּלָה` (`2×`), `פָּקַד` (`4×`) |
| Typography & register hygiene | **Pass** | `0` ASCII quotes, balanced curly quotes across all 3 tiers and notes (single-quote count in `ch_08 OLV` checked manually: `8:8` `scribes’` is a plural possessive apostrophe; all pairs `8:6, 8:8, 8:11` are balanced), `0` `behold`/`shall`/`thee`/`thou`/`unto`/`lo` in `OLV`/`ODV` (and removed `shall` from `OAV` **`5:9`** and **`6:10`**!), `0` contractions or `[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` meta-language, `0` `lepro*`, `100%` NFC, `0` bare OXIA (`U+1F71..1F7D`, `U+0384`, `U+1FFD`), `0` stray `.` after `;`/`·`, all `word_ratio` within `[0.85, 4.20]` |
| `export_bible.audit_ot_chapter` | **`0` err / `0` warn** | `CH 5–8` all report `errors=0, warnings=0, auditor_model=''` |
| `verify_major_prophets.py JER` | **`4` expected only** | Filtered to `ch 5..8`: **only** `[ERR] JER 5..8: missing auditor_model` (`0` other errors or warnings) |

---

## 2. Itemized Pass 2B Surgical Edits (`73` Verses Modified)

### Chapter 5 (`ch_05.json` — `18` edits)
| Ref | Tier(s) | Reason / Edit Summary |
|---|---|---|
| **`5:1`** | `OLV` | Broke ESV/NRSV *“to and fro through the streets of Jerusalem”* → *“Range back and forth through Jerusalem’s streets…”* |
| **`5:3`** | `OLV` | Broke ESV *“do not your eyes look for… refused to accept discipline… made their faces harder than”* → *“are your eyes not set on faithfulness? … knew no pain; you spent them, yet they refused discipline. They hardened their faces more than crag;”* (keeps `2× refused` & `מוּסָר` `discipline`) |
| **`5:5`** | `OLV` | Broke ESV/NRSV *“broken the yoke and burst the bonds”* → *“together had broken the yoke and torn away the bonds.”* |
| **`5:6`** | `OLV` | Tightened `עָצְמוּ` (*mighty/numerous*): *“have multiplied”* → *“have grown mighty.”* |
| **`5:9`** | `OAV`, `OLV`, `ODV` | Removed `Shall`/`shall` in `OAV` → `Will`/`will` (matching `5:29` `OAV`). Broke KJV/ESV *“on a nation such as this”* in `OLV`/`ODV` (matching `5:29`). |
| **`5:11`** | `OLV` | Broke KJV/ESV *“dealt most treacherously with me”* → *“have been utterly treacherous toward me—”* |
| **`5:15`** | `OLV` | Broke 10+ word ESV echo *“an enduring nation, it is an ancient nation, a nation whose language you do not know”* → *“It is an enduring nation, a nation from times of old, one whose tongue you do not know, whose speech you cannot grasp.”* |
| **`5:17`** | `OLV` | Freshened *“fortified cities in which you trust”* → *“walled strongholds where you put your trust.”* |
| **`5:19`** | `OLV`, `ODV` | Broke ESV *“in a land that is not yours”* → *“in a land not your own.”* (`OLV`: *foreigners* → *strangers*) |
| **`5:21`** | `OLV` | Broke ESV *“Hear this, O foolish and senseless people, who have eyes…”* → *“Listen to this, you foolish people without sense, who possess eyes, yet see nothing, who possess ears, yet hear nothing!”* |
| **`5:22`** | `OLV` | Broke ESV *“the sand as the boundary for the sea… though its waves toss, they cannot prevail”* → *“It was I who set sand as the sea’s limit, an enduring ordinance it may never break; its waves may heave, yet they cannot triumph; they may roar, yet they cannot pass beyond it.”* |
| **`5:23`** | `OLV` | Broke ESV *“But this people has a stubborn and rebellious heart; they have turned aside”* → *“Yet this people carries a stubborn, rebellious heart; they have turned off and departed.”* |
| **`5:24`** | `OLV` | Broke ESV *“who gives the rain in its season, the autumn rain and the spring rain, and keeps for us the weeks appointed for the harvest”* → *“who pours out rain in its season—early rain and late rain alike—and guards for us the fixed weeks of harvest.”* |
| **`5:27`** | `OLV` | Broke ESV *“Like a cage full of birds, their houses are full of deceit”* → *“As a wicker cage teems with birds, so their houses teem with deceit; therefore they have grown mighty and rich.”* |
| **`5:28`** | `OLV`, `ODV` | Broke ESV *“They have grown fat and sleek; they know no bounds in deeds of evil…”* → `OLV` *“Fat and sleek they have become; in evil deeds they cross all bounds. They will not plead the orphan’s case so that it prospers, nor do they settle justice for the needy.”*; `ODV` *“plump and glossy”* (enhanced tier separation; `fat and sleek` in `OLV` is the lone 3-word literal rendering of `שָׁמְנוּ עָשְׁתוּ`). |
| **`5:29`** | `OLV`, `ODV` | Synced refrain verbatim with `5:9` (preserving MT’s `?—declares Yahweh—` and asyndetic `Against`). |
| **`5:30`** | `OLV` | Broke ESV/KJV *“An appalling and horrible thing”* → *“A thing of horror and shuddering has occurred in the land:”* (preserves `שַׁמָּה` `horror`). |
| **`5:31`** | `OLV`, `ODV` | Broke iconic KJV/ESV *“prophets prophesy falsely… my people love to have it so”* → `OLV` *“prophets prophesy deceit, the priests hold sway by their own authority, and my people welcome it gladly! Yet what will you do when its end arrives?”*; `ODV` *“love it just like that!”* |

### Chapter 6 (`ch_06.json` — `18` edits)
| Ref | Tier(s) | Reason / Edit Summary |
|---|---|---|
| **`6:1`** | `OLV` | Broke ESV *“Flee for safety, O people of Benjamin, from the midst of Jerusalem”* → *“Run for refuge, O children of Benjamin, out of Jerusalem’s midst! Blast the ram’s horn in Tekoa, and lift a beacon over Beth-hakkerem, for disaster peers down from the north, with a great shattering!”* |
| **`6:4`** | `OLV` | Restored MT `קַדְּשׁוּ` (*consecrate*): *“Prepare for holy war”* → *“Consecrate the battle against her!”* |
| **`6:6`** | `OLV` | Broke ESV *“cast up a siege mound against Jerusalem. This is the city that must be punished”* → *“Fell her timber, and heap a siege mound against Jerusalem! She is the city marked for reckoning; nothing fills her core but oppression.”* |
| **`6:7`** | `OLV` | Broke ESV *“keeps its water fresh… sickness and wounds”* → *“Just as a cistern holds its water fresh, so Jerusalem holds her evil fresh; the din of violence and ruin fills her; sickness and wounds stay always before me.”* |
| **`6:8`** | `OLV` | Restored anatomical `תֵּקַע` (*dislocated/wrenched*): *“Be warned, O Jerusalem, or my soul will wrench itself from you,”* |
| **`6:9`** | `OLV` | Broke ESV *“pass your hand again, like a grape-gatherer”* → *“reach your hand back like a vintner through the curling shoots.”* |
| **`6:10`** | `OAV`, `OLV` | Removed `shall` in `OAV` → *“should I speak”* (deliberative cohortative). Broke ESV *“an object of scorn to them; they take no pleasure in it”* → *“Yahweh’s word has become a reproach to them; they take no delight in it.”* |
| **`6:11`** | `OLV` | Broke ESV *“full of the wrath of the LORD; I am weary of holding it in…”* → *“Yet I brim with the fury of Yahweh; I have grown tired of keeping it pent up. ‘Empty it onto the child in the street, onto the circle of young men together! Husband and wife alike will be seized, the old alongside the full of days.’”* |
| **`6:12`** | `OLV` | Broke ESV *“houses will be turned over to others”* → *“Their homes will pass over to others, along with their fields and wives, for I am extending my hand against all who inhabit this land—declares Yahweh.”* |
| **`6:13`** | `OLV` | Broke ESV *“from the least to the greatest… greedy for unjust gain… deals falsely”* → *“from their smallest to their greatest, every one grasps after crooked profit; from prophet down to priest, every one practices deceit.”* (synced with **`8:10b`**) |
| **`6:14`** | `OLV`, `ODV` | Broke famous ESV/NRSV *“treated the wound of my people lightly, saying, ‘Peace, peace,’ when there is no peace”* → `OLV` *“They patch my people’s fracture carelessly, crying, ‘Peace! Peace!’—while no peace exists.”*; `ODV` *“They slap a bandage on my people’s brokenness as if it were nothing, promising, ‘Peace! Peace!’—yet peace is nowhere to be found.”* (restores `שֶׁבֶר` `fracture`; synced verbatim with **`8:11`**!) |
| **`6:15`** | `OLV`, `ODV` | Broke ESV *“did not even know how to blush”* → `OLV` *“Did they feel shame at the abominations they committed? Not a trace of shame did they feel; they knew nothing of disgrace! So they will drop among the fallen; the hour I visit them in judgment, they will stumble,”*; `ODV` *“they did not know the meaning of disgrace!”* (synced with **`8:12`**) |
| **`6:16`** | `OLV`, `ODV` | Broke famous ESV/NRSV *“Stand at the crossroads… ask for the ancient paths… find rest for your souls”* → `OLV` *“Pause along the roads and gaze, inquire for the trails of old—ask which road is good, and travel it, so your souls may discover repose!”*; `ODV` *“Stop where the roads meet and look carefully; ask for the enduring paths of long ago, find which way is truly good, and follow it—there you will find quiet rest for your souls!”* |
| **`6:18`** | `OLV` | Broke ESV *“Therefore hear, O nations, and know, O congregation, what will happen to them”* → *“Listen then, you nations; take note, O assembly, of what awaits them!”* |
| **`6:20`** | `OLV` | Broke ESV *“What use to me is frankincense… sweet cane from a distant land… burnt offerings are not acceptable”* → *“Why bring me frankincense imported from Sheba, or fragrant reed from far-off soil? Your burnt offerings win no acceptance; your sacrifices bring me no delight.”* |
| **`6:22`** | `OLV` | Broke ESV *“north country… nation is stirring from the farthest”* → *“advances out of the northern land, and a mighty nation wakes from the earth’s remotest rim.”* |
| **`6:26`** | `OLV` | Broke ESV *“O daughter of my people, put on sackcloth and roll in ashes”* → *“Wrap yourself in sackcloth, my people’s daughter, and wallow in the ashes! Keep mourning as for an only child, with bitterest wailing, for suddenly the ravager descends upon us!”* |
| **`6:29`** | `OLV` | Broke ESV *“The bellows blow fiercely; the lead is consumed by the fire…”* and restored MT `נָחַר` (*scorched/charred*) while **strictly preserving Pass 2A’s finite `צָרַף צָרוֹף`** (*“In vain the refining continues,”*). `OAV`, `ODV`, and `exegetical_note` untouched! |

### Chapter 7 (`ch_07.json` — `21` edits)
| Ref | Tier(s) | Reason / Edit Summary |
|---|---|---|
| **`7:3`** | `OLV` | Broke ESV *“Amend your ways and your deeds”* → *“Set right your ways and your deeds, and I will let you live in this place.”* (synced with `7:5, 7:7`) |
| **`7:4`** | `OLV` | Broke ESV outer frame while preserving the iconic triple chant verbatim → *“Put no faith in lying slogans that chant, ‘The temple of Yahweh, the temple of Yahweh, the temple of Yahweh!’”* (synced with `7:8`) |
| **`7:5`** | `OLV` | Synced with `7:3`: *“truly set right your ways and your deeds, if you truly uphold justice between one neighbor and another,”* |
| **`7:6`** | `OLV` | Broke ESV *“the sojourner… orphan, or the widow, or shed innocent blood in this place”* → *“resident alien, the orphan, or the widow, nor spill innocent blood in this place, nor trail after other gods to your own ruin,”* |
| **`7:7`** | `OLV` | Synced with `7:3`: *“let you live in this place, in the land that I granted to your ancestors from ages past and forever.”* |
| **`7:8`** | `OLV` | Synced with `7:4`: *“Look, you rely on lying claims that profit you nothing!”* |
| **`7:10`** | `OLV` | Synced sanctuary formula across `7:10, 11, 14, 30`: *“which carries my name”* |
| **`7:11`** | `OLV`, `ODV` | Broke famous KJV/ESV/NIV/NRSV *“become a den of robbers in your eyes”* → `OLV` *“turned into a lair of brigands in your eyes? See—I myself have witnessed it—declares Yahweh!”*; `ODV` *“Do you really regard this temple that bears my name as a hideout for bandits?”* (`OAV` `[den of robbers]` and `exegetical_note` `σπήλαιον λῃστῶν` bridge preserved!) |
| **`7:12`** | `OLV` | Broke ESV *“Go now to my place that was in Shiloh”* → *“Travel now to my place at Shiloh, where I first set my name to live, and look at what I brought upon it for the evil of my people Israel.”* |
| **`7:14`** | `OLV` | Synced sanctuary formula: *“the house that carries my name”* |
| **`7:15`** | `OLV` | Broke ESV *“cast you out of my sight, as I cast out”* → *“fling you from my presence, just as I flung out all your brothers, the whole seed of Ephraim.”* |
| **`7:16`** | `OLV` | Broke ESV *“do not lift up a cry or prayer… do not intercede”* → *“offer no prayer for this people; raise neither plea nor petition on their behalf, and do not press me, for I refuse to listen to you.”* |
| **`7:18`** | `OLV` | Broke ESV *“make cakes for the Queen of Heaven… provoke me to anger”* → *“shape sacred cakes… only to provoke me.”* (exact MT `לְהַכְעִסֵנִי`) |
| **`7:22`** | `OLV` | Broke ESV/NRSV *“in the day that I brought your ancestors out of the land of Egypt”* → *“For on the day I led your ancestors out of Egypt’s land, I neither spoke to them nor gave orders about burnt offerings and sacrifices;”* |
| **`7:23`** | `OLV`, `ODV` | Broke verbatim ESV/NASB *“Obey my voice, and I will be your God, and you will be my people”* → `OLV` *“Heed my voice, and I will be God for you, and you will be a people for me; travel every path I command you, so that things may go well for you.”*; `ODV` *“Listen closely and obey me, and I will be your God, and you will be my people; follow every path I command you, so that life goes well for you.”* |
| **`7:24`** | `OLV` | Broke ESV *“did not obey or incline their ear… stubbornness of their evil heart”* → *“would not listen or turn an ear toward me; instead they followed their own schemes and the hard resolve of their evil hearts, slipping backward instead of forward.”* |
| **`7:26`** | `OLV` | Broke ESV *“did not listen to me or incline their ear, but stiffened their neck”* → *“refused to listen or bend their ear to me; they braced their necks stiffly and behaved even worse than their ancestors.”* |
| **`7:29`** | `OLV` | Broke ESV *“Cut off your consecrated hair… raise a lamentation on the bare heights”* → *“Shear off your sacred locks and fling them aside; lift up a dirge upon the bare heights, for Yahweh has rejected and abandoned the generation of his wrath!”* (keeps `מָאַס` *rejected*) |
| **`7:30`** | `OLV` | Synced sanctuary formula: *“the house that carries my name”* |
| **`7:31`** | `OLV` | Restored concrete MT `עַל־לִבִּי`: *“nor did it ever enter my mind.”* → *“nor did it ever cross my heart.”* |
| **`7:34`** | `OLV` | Broke KJV/ESV *“voice of mirth and the voice of gladness, the voice of the bridegroom”* → *“And I will hush in Judah’s cities and Jerusalem’s streets the sound of rejoicing and the sound of gladness, the sound of a bridegroom and the sound of a bride; for the land will turn into a wasteland.”* |

### Chapter 8 (`ch_08.json` — `16` edits)
| Ref | Tier(s) | Reason / Edit Summary |
|---|---|---|
| **`8:5`** | `OLV` | Broke ESV/NRSV *“turned away in perpetual backsliding? They hold fast to deceit”* → *“keep drifting in endless backsliding? They grip fast to deception; they refuse to turn back!”* |
| **`8:6`** | `OLV` | Broke ESV *“Every one turns to his own course, like a horse plunging headlong”* → *“Each rushes back along his own track, like a stallion charging straight into battle.”* |
| **`8:7`** | `OLV` | Broke ESV/NRSV/KJV *“Even the stork in the heavens knows her appointed seasons…”* → *“Even the stork high overhead knows her set seasons; turtledove, swift, and crane alike keep the hour of their arrival—yet my people do not know the ordinance of Yahweh.”* (keeps `יָדַע` contrast!) |
| **`8:8`** | `OLV` | Freshened *“the lying pen of the scribes has turned it into a lie”* → *“the scribes’ lying pen has forged it into falsehood!”* |
| **`8:10`** | `OLV` | Broke ESV *“give their wives to others and their fields to conquerors”* → *“hand over their wives to other men and their fields to dispossessors”* + synced `8:10b` verbatim with **`6:13`**! |
| **`8:11`** | `OLV`, `ODV` | Synced verbatim with **`6:14`** (expanding `my people` → `my people’s daughter` / `my dear people`). |
| **`8:12`** | `OLV`, `ODV` | Synced verbatim with **`6:15`** (preserving MT `of their reckoning` / `when their time of punishment arrives`). |
| **`8:13`** | `OLV` | Broke ESV *“There are no grapes on the vine, no figs on the fig tree”* → *“Not a cluster hangs on the vine, not a fig on the fig tree, and the leaves lie shriveled; what I granted them will slip away from them.”* |
| **`8:14`** | `OLV` | Broke ESV *“Why do we sit still? Gather together, and let us go into the fortified cities”* and restored `דָּמַם I` wordplay: *“Why stay seated here? Rally together—let us slip inside the walled cities and fall silent there! For Yahweh our God has doomed us to silence…”* |
| **`8:15`** | `OLV` | Broke ESV *“We hoped for peace, but no good came; for a time of healing, but there was only terror!”* → *“We looked for peace, yet no good followed; for a season of healing, yet terror broke in!”* |
| **`8:16`** | `OLV` | Broke ESV *“snorting of his horses is heard from Dan… sound of the neighing of his stallions”* → *“Out of Dan echoes the snort of his warhorses; at the thunderous whinny of his stallions the entire country quakes! They arrive to consume the land and all it holds, the city and everyone living within it.”* |
| **`8:19`** | `OLV` | Broke ESV *“Is Yahweh not in Zion? Is her King not in her?”* → *“Is Yahweh absent from Zion? Is her King gone from within her?”* (with *“my people’s daughter”*) |
| **`8:20`** | `OLV`, `ODV` | Broke iconic KJV/ESV/NIV/NASB *“The harvest is past, the summer is ended, and we are not saved!”* → `OLV` *“Harvest has slipped by, summer has closed, and still we remain unsaved!”*; `ODV` *“The grain harvest is gone, the summer fruit is over, and still we have not been rescued!”* |
| **`8:21`** | `OLV` | Broke ESV *“For the wound of the daughter of my people I am crushed; I mourn, and dismay has taken hold of me!”* → *“Over the shattering of my people’s daughter I am shattered; I walk in dark mourning; horror has seized me!”* (restores both `שֶׁבֶר`/`הָשְׁבָּרְתִּי` wordplay and `שַׁמָּה` `horror` lock!) |
| **`8:22`** | `OLV` | Broke iconic KJV/ESV/NIV *“Is there no balm in Gilead? Is there no physician there?”* → *“Does Gilead have no balm at all? Does no healer live there? Why then has no fresh healing risen for my people’s daughter?”* |
| **`8:23`** | `OLV`, `ODV` | Broke iconic KJV/ESV/NRSV *“Oh that my head were waters, and my eyes a fountain of tears”* → `OLV` *“If only my head were brimming water, my eyes a wellspring of tears, so I could weep through day and night for the slain of my people’s daughter!”*; `ODV` *“a fountain of tears”* → *“a stream of tears”*. (`[EV 9:1]` note preserved!) |
