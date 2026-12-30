# Pass 2B Literary / Clean-Room Audit Report — Habakkuk (`HAB`) 1–3 & Zephaniah (`ZEP`) 1–3

- **Scope:** `HAB 1–3` (`56` vv) + `ZEP 1–3` (`53` vv) — **`6` chapters · `109` verses**
- **Pass:** Pass 2B Literary / Clean-Room De-Echoing Audit (poetic cadence, originality against KJV/ESV/NIV/NASB/BSB/CSB, archaicism removal, inter-verse motif harmonization, hard locks & Pass 2A preservation)
- **Total Surgical Replacements Applied:** **`65` edits across `6` files** (`HAB 1`: 14 · `HAB 2`: 13 · `HAB 3`: 14 · `ZEP 1`: 10 · `ZEP 2`: 4 · `ZEP 3`: 10)
- **`auditor_model` Policy:** Kept strictly `""` on all `6` chapters (reserved for Pass 3).

---

## 1. Hard Locks, Hygiene & Pass 2A Preservation Summary

| Check | Status | Verified Result |
|---|---|---|
| `export_bible.audit_ot_chapter` (all `6` ch) | **PASS** | `([], [])` on `HAB 1–3` and `ZEP 1–3` |
| `verify_minor_prophets.verify_book("HAB")` | **PASS** | `0` warnings, `0` non-auditor issues (only expected `3` missing `auditor_model` notices) |
| `verify_minor_prophets.verify_book("ZEP")` | **PASS** | `0` warnings, `0` non-auditor issues (only expected `3` missing `auditor_model` notices) |
| Divine names (`H3068` + `H3069`) | **PASS** | `HAB`: `13/13/13` · `ZEP`: `34/34/34` · `0` all-caps `LORD` |
| `HAB 2:4` `by his faithfulness` & `HAB 2:5` `Sheol` | **PASS** | Preserved across all `3` tiers |
| `HAB 3` *Selah* (`H5542`) | **PASS** | `3×` (`3:3, 3:9, 3:13`) across all `3` tiers |
| Masoretic *Ketiv/Qere* (`3/3` pairs) | **PASS** | `HAB 3:14`, `ZEP 2:7`, `ZEP 2:9` intact verbatim |
| Pass 2A fixes (`12/12` preserved verbatim) | **PASS** | Verified exact substring preservation (`HAB 2:4` `OLV` `his soul is puffed up` & note, `2:8 & 2:17` `ODV` singular `the city`/`it`, `2:11` & `2:15` notes, `3:6` `נָתַר I, H5425a`, `3:17` & `3:19` notes, `ZEP 2:9` note, `3:19` `OLV` `and I will make them praised and renowned in every land of their shame.` & note) |
| Prose vs. poetry & `\n` line-count parity | **PASS** | `HAB`: `54` poetry / `2` prose (`1:1, 3:1`); `ZEP`: `52` poetry / `1` prose (`1:1`); `109/109` exact `OAV`/`OLV`/`ODV` line parity |
| Word ratios `[0.85, 4.20]` | **PASS** | `min = 0.94` (`HAB 1:4` `OAV`, `17/18`), `max = 3.75` (`ZEP 3:18` `ODV`, `30/8`) |
| Typography & clean register | **PASS** | `0` ASCII quotes, `100%` balanced curly quotes (chapter-level), `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` archaicisms (`unto` removed at `HAB 1:7` `ODV`), `0` doubled words, `0` stray `*`/`_` |
| `auditor_model` | **PASS** | Strictly `""` on all `6` chapters |

---

## 2. Itemized Surgical Edits (`65` Replacements Across `6` Files)

### Habakkuk 1 (`14` edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 1 | `HAB 1:1` | `OLV` | De-echo superscription (ESV/NASB/NIV) | `The oracle that Habakkuk the prophet saw.` → `The oracle the prophet Habakkuk saw in vision.` |
| 2 | `HAB 1:2` | `OLV` | De-echo ESV/NASB opening lament | `How long, O Yahweh, have I cried for help, / and you do not hear? / I cry out to you, “Violence!” / and you do not save.` → `How long, O Yahweh, have I pleaded for help, / and still you do not listen? / I shout out to you, “Violence!” / yet you do not rescue.` |
| 3 | `HAB 1:4` | `OLV` | De-echo ESV (`justice never goes forth ... perverted`) | `Therefore the law grows numb, / and justice never goes forth; / for the wicked hem in the righteous, / so justice goes forth perverted.` → `Therefore the law grows numb, / and true justice never emerges; / the wicked encircle the righteous, / so verdicts come out twisted.` |
| 4 | `HAB 1:5` | `OLV` | De-echo ESV/NIV famous verse | `“Look among the nations and watch; / be utterly astonished and dumbfounded! / For I am doing a work in your own days / that you would not believe even if it were told.` → `“Survey the nations and stare; / stand stunned—be struck with amazement! / For in your own lifetime I am performing a deed / that you would not believe even when recounted.` |
| 5 | `HAB 1:5` | `ODV` | De-echo NIV (`Look ... watch ... told`) | `“Look out across the nations and watch closely; / prepare to be shocked and left speechless! / For I am carrying out a deed in your very own lifetime / that you would never believe even if someone told you.` → `“Scan the nations and keep a close watch; / prepare to be shocked beyond words! / In your very own days I am carrying out an act / you would refuse to believe even if someone spelled it out.` |
| 6 | `HAB 1:6` | `OLV` | De-echo ESV (`raising up ... bitter and hasty ... dwellings not their own`) | `For look, I am raising up the Chaldeans, / that bitter and impetuous nation, / which marches across the wide expanses of the earth / to seize dwelling places not its own.` → `Look—I am raising up the Chaldeans, / a fierce and headlong nation, / striding across the wide stretches of the earth / to claim dwellings belonging to others.` |
| 7 | `HAB 1:7` | `ODV` | **Remove archaicism `unto`** | `they are a law unto themselves and answer to no higher authority.` → `they invent their own rules and answer to no higher authority.` |
| 8 | `HAB 1:8` | `OLV` | De-echo `swifter than leopards`; preserve `evening wolves` | `Their horses are swifter than leopards / and fiercer than evening wolves; / their horsemen gallop forward, charging in from afar, / swooping like an eagle rushing down to devour.` → `Their warhorses outpace leopards / and prowl more savagely than evening wolves; / their riders bound ahead, sweeping in from afar, / diving like an eagle rushing to devour.` |
| 9 | `HAB 1:10` | `OLV` | De-echo ESV (`scoff at kings`) | `They scoff at kings, / and rulers are a laughingstock to them; / they laugh at every fortified stronghold, / heap up earthen ramps, and capture it.` → `They deride kings, / and turn potentates into a mockery; / they laugh at every fortified stronghold, / piling up earthen ramps to capture it.` |
| 10 | `HAB 1:11` | `OLV` | De-echo ESV/NIV (`sweep on like the wind ... whose own strength is their god`) | `Then they sweep on like the wind, pass through, and incur guilt— / these whose own strength is their god.”` → `Then they surge past like a wind and press onward, loaded with guilt— / people whose sole god is their own strength.”` |
| 11 | `HAB 1:12` | `OLV` | De-echo ESV (`from everlasting ... appointed ... ordained`) | `Are you not from everlasting, O Yahweh, / my God, my Holy One? We will never perish! / O Yahweh, you have appointed them for judgment; / O Rock, you have ordained them for correction.` → `Are you not from ages past, O Yahweh, / my God, my Holy One? We will not die! / O Yahweh, you have designated them for judgment; / O Rock, you have set them firm for discipline.` |
| 12 | `HAB 1:13` | `OLV` | De-echo NIV (`Your eyes are too pure to look on evil`) | `Your eyes are too pure to look upon evil, / and you cannot gaze idly at wrongdoing. / Why then do you look upon the treacherous / and stay silent while the wicked swallow up those more righteous than themselves?` → `Your eyes are far too pure to gaze approvingly at evil; / you cannot bear the sight of oppressive wrong. / Why then do you watch the treacherous / and keep quiet while the wicked devour those more righteous than they?` |
| 13 | `HAB 1:14` | `OLV` | De-echo ESV (`made mankind like the fish of the sea`) | `You have made humankind like the fish of the sea, / like swarming creatures that have no ruler over them.` → `You reduce humankind to fish in the sea, / like teeming creatures without a ruler.` |
| 14 | `HAB 1:16` | `OLV` | Tighten cadence & echo-free phrasing | `for by these their portion is rich / and their food is sumptuous.` → `for through them their share grows rich / and their food is choice.` |

### Habakkuk 2 (`13` edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 15 | `HAB 2:1` | `OLV` | De-echo ESV (`take my stand at my watchpost ... concerning my complaint`) | `I will take my stand at my watchpost / and station myself upon the rampart; / I will keep watch to see what he will speak to me, / and how I will answer concerning my complaint.` → `I will post myself at my guard station / and take my place upon the rampart, / watching closely for what he will speak to me, / and how I should respond regarding my protest.` |
| 16 | `HAB 2:1` | `ODV` | De-echo NIV (`stand at my watch ... fortress wall`) | `I will take my post on the watchtower / and station myself on the fortress wall. / I will stay alert to see what he will say to me, / and what answer I will give regarding my complaint.` → `I will climb to my lookout post / and stand firm on the fortress wall. / I will stay alert to hear what he speaks to me, / and what reply I should give about my protest.` |
| 17 | `HAB 2:2` | `OLV` | De-echo ESV famous watchtower mandate | `Then Yahweh answered me and said: / “Write down the vision and engrave it plainly on tablets, / so that a herald who reads it may run with it.` → `Then Yahweh answered me: / “Write the vision and carve it clearly on tablets, / so that whoever reads it aloud may run with it.` |
| 18 | `HAB 2:3` | `OLV` | De-echo ESV/NIV; keep `appointed time` lock | `For the vision still awaits its appointed time; / it presses eagerly toward the end and will not prove false. / Though it seems to linger, wait for it; / for it will surely come, it will not delay.` → `For the vision still holds for its appointed time; / it strains toward the end and will never deceive. / Even if it tarries, hold steady for it; / it is certain to come—it will not miss its hour.` |
| 19 | `HAB 2:4` | `OLV` | De-echo ESV tail (`it is not upright within him`); **preserve Pass 2A `his soul is puffed up` verbatim & `by his faithfulness`** | `Look, his soul is puffed up; it is not upright within him, / but the righteous one will live by his faithfulness.` → `Look—his soul is puffed up; it holds no uprightness within him, / but the righteous one will live by his faithfulness.` |
| 20 | `HAB 2:5` | `OLV` | De-echo ESV; preserve `Sheol` lock | `Moreover, wine is treacherous; / the arrogant man will never stay at rest. / He widens his appetite like Sheol, / and like death he is never satisfied; / he gathers to himself all the nations / and sweeps together to himself all the peoples.”` → `What is more, wine betrays; / an arrogant man cannot abide in peace. / He stretches his appetite wide like Sheol, / and like death he knows no fullness; / he rounds up every nation for himself / and assembles every people for himself.”` |
| 21 | `HAB 2:6` | `OLV` | Sharpen taunt verb away from ESV (`take up a taunt`) | `Will not all these peoples take up a taunt against him, / with mocking satire and riddles about him, and say: / “Woe to the one who piles up what is not his own—for how long?—` → `Will not all these peoples raise a taunt against him, / with biting satire and riddles about him, and say: / “Woe to the one who hoards what is not his own—for how long?—` |
| 22 | `HAB 2:10` | `OLV` | De-echo ESV (`plotted shame ... forfeited your own life`) | `You have plotted shame for your own house; / by cutting off many peoples, / you have forfeited your own life.` → `You have courted disgrace for your own house; / by cutting off many peoples, / you have forfeited your very life.` |
| 23 | `HAB 2:14` | `OLV` | **De-echo KJV/ESV/NIV famous verse**; honor `לָדַעַת` (`knowing`) | `For the earth will be filled with the knowledge of the glory of Yahweh, / as the waters cover the sea.` → `For the earth will be filled with knowing the glory of Yahweh, / just as the waters overspread the sea.` |
| 24 | `HAB 2:14` | `ODV` | **De-echo KJV/ESV/NIV famous verse** | `For the entire earth will be filled with the knowledge of Yahweh’s glory, / as completely as the waters fill the sea.` → `For every corner of the earth will brim with knowing Yahweh’s glory, / as fully as the waters blanket the sea.` |
| 25 | `HAB 2:16` | `OLV` | De-echo ESV lines 3–4; sharpen `קִיקָלוֹן` pun | `Drink, you too, and lay bare your uncircumcision! / The cup in Yahweh’s right hand will come around to you, / and utter disgrace will fall upon your glory.` → `Drink, you too, and expose your uncircumcision! / The cup from Yahweh’s right hand is coming around to you, / and foul ignominy will bury your glory.` |
| 26 | `HAB 2:19` | `OLV` | De-echo ESV (`no breath at all in it`) | `Woe to the one who says to wood, “Wake up!” / or “Rouse yourself!” to a silent stone—can it give instruction? / Look, it is plated with gold and silver, / yet there is no breath at all within it.` → `Woe to the one who calls to wood, “Wake up!” / or “Bestir yourself!” to a mute stone—can it instruct anyone? / Look, it is encased in gold and silver, / yet not a wisp of breath lives inside it.` |
| 27 | `HAB 2:20` | `OLV` | **De-echo KJV/ESV famous verse**; honor `הַס` (`Hush!`) | `But Yahweh is in his holy temple; / let all the earth keep silence before him!` → `Yet Yahweh presides in his holy temple; / hush in his presence, all the earth!` |

*(Pass 2A fixes preserved untouched: `HAB 2:4` note, `2:8` `ODV`, `2:11` note, `2:15` note, `2:17` `ODV`.)*

### Habakkuk 3 (`14` edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 28 | `HAB 3:1` | `OLV` | De-echo ESV/NASB superscription | `A prayer of Habakkuk the prophet, according to Shigionoth.` → `A prayer of the prophet Habakkuk, set to Shigionoth.` |
| 29 | `HAB 3:2` | `OLV` | De-echo ESV famous prayer; preserve `בְּקֶרֶב שָׁנִים` repetition | `O Yahweh, I have heard the report of you, and I stand in awe. / O Yahweh, revive your work in the midst of the years; / in the midst of the years make it known! / In wrath, remember compassion.` → `O Yahweh, word of your renown has reached me, and I stand in awe. / O Yahweh, restore your deed to life in the heart of the years; / in the heart of the years make it known! / Amid turmoil and wrath, remember compassion.` |
| 30 | `HAB 3:3` | `OLV` | De-echo ESV theophany; preserve `Selah` | `God comes from Teman, / and the Holy One from Mount Paran. Selah. / His splendor covers the heavens, / and the earth is full of his praise.` → `God advances from Teman, / the Holy One strides from Mount Paran. Selah. / His majesty blankets the heavens, / and praise of him fills the earth.` |
| 31 | `HAB 3:5` | `OLV` | De-echo ESV (`followed at his heels`) | `Before him marches Pestilence, / and Plague follows close at his heels.` → `Pestilence marches ahead of him, / and Plague stalks at his feet.` |
| 32 | `HAB 3:6` | `OLV` | De-echo ESV (`everlasting hills sank low`); note untouched | `He stood and shook the earth; / he looked and made the nations leap in terror. / The ancient mountains were shattered; / the everlasting hills sank low— / his pathways are from eternity.` → `He halted and shook the earth; / he looked, and nations startled in dread. / The primeval mountains shattered apart; / the ageless hills bowed low— / his ancient pathways endure forever.` |
| 33 | `HAB 3:7` | `OLV` | De-echo ESV phrasing | `I saw the tents of Cushan in distress; / the tent curtains of the land of Midian trembled.` → `I saw Cushan’s tents bowed under affliction; / the tent curtains of Midian’s land trembled.` |
| 34 | `HAB 3:10` | `OLV` | De-echo ESV (`mountains saw you and writhed ... lifted its hands on high`) | `The mountains saw you and writhed in anguish; / a torrent of waters swept past; / the deep gave forth its thunderous voice / and lifted its hands on high.` → `At the sight of you the mountains writhed; / a downpour of waters swept past; / the deep sent forth its voice, / raising its hands aloft.` |
| 35 | `HAB 3:13` | `OLV` | De-echo ESV (`crushed the head of the house of the wicked`); preserve `Selah` | `You went forth to save your people, / to save your anointed one. / You crushed the head of the house of the wicked, / stripping him bare from foundation to neck. Selah.` → `You marched out for the rescue of your people, / for the rescue of your anointed one. / You shattered the chief of the wicked house, / baring it from foundation up to the neck. Selah.` |
| 36 | `HAB 3:14` | `OLV` | De-echo ESV `whirlwind`; match `יִסְעֲרוּ`; K/Q `his warriors` kept | `they came like a whirlwind to scatter us,` → `they stormed in to scatter us,` |
| 37 | `HAB 3:15` | `OLV` | De-echo ESV (`trampled the sea with your horses`) | `You trampled the sea with your horses, / the churning surge of mighty waters.` → `You drove your horses straight into the sea, / into the foaming heap of mighty waters.` |
| 38 | `HAB 3:16` | `OLV` | De-echo ESV famous trembling-wait verse | `I heard, and my belly trembled; / my lips quivered at the sound. / Decay crept into my bones, / and my steps trembled beneath me; / yet I will wait quietly for the day of distress / to come up upon the people who invade us.` → `I heard, and my core convulsed; / at that sound my lips quivered. / Decay worked deep into my bones, / and beneath me I began to shake; / yet in stillness I will await the day of distress / as it rises against the people who raid us.` |
| 39 | `HAB 3:17` | `OLV` | **De-echo ESV/KJV famous sixfold famine litany**; note untouched | `Though the fig tree does not blossom / and there is no fruit on the vines, / though the olive crop fails / and the terraced fields produce no food, / though the flock is cut off from the fold / and there are no cattle in the stalls,` → `Even when the fig tree puts out no blossom / and the vines carry no harvest, / when the olive’s yield proves barren / and the terraced fields produce no food, / when the flock is swept away from the fold / and no cattle remain in the stalls,` |
| 40 | `HAB 3:18` | `OLV` | De-echo ESV/KJV famous pivot; mirror Hebrew chiasm | `yet I will exult in Yahweh; / I will rejoice in the God of my salvation.` → `still in Yahweh I will exult; / in the God of my salvation I will rejoice.` |
| 41 | `HAB 3:19` | `OLV` | De-echo ESV lines 2–3; keep `Lord Yahweh` lock & note untouched | `he makes my feet like the feet of a deer, / and he causes me to tread upon my heights.` → `he shapes my feet like a doe’s / and sets me treading upon my high places.` |

*(Pass 2A fixes preserved untouched: `HAB 3:6` note, `3:17` note, `3:19` note.)*

### Zephaniah 1 (`10` edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 42 | `ZEP 1:2` | `OLV` | De-echo ESV (`utterly sweep away everything`) | `“I will utterly sweep away everything / from the face of the ground,” declares Yahweh.` → `“I will sweep away—utterly erase—every single thing / from the face of the ground,” declares Yahweh.` |
| 43 | `ZEP 1:3` | `OLV` | De-echo ESV (`sweep away man and beast`) | `“I will sweep away humankind and beast; / I will sweep away the birds of the heavens and the fish of the sea, / and the ruins along with the wicked.` → `“I will remove both humankind and beast; / I will clear away the birds of the heavens and the fish of the sea, / and the stumbling blocks together with the wicked.` |
| 44 | `ZEP 1:7` | `OLV` | De-echo ESV; harmonize `הַס` (`Hush!`) with `HAB 2:20` | `Be silent before the Lord Yahweh! / For the Day of Yahweh is near; / Yahweh has prepared a sacrifice / and consecrated his invited guests.` → `Hush before the Lord Yahweh! / The Day of Yahweh stands close at hand; / Yahweh has readied a sacrificial feast / and set apart his invited guests.` |
| 45 | `ZEP 1:12` | `OLV` | **De-echo ESV famous dregs/lamps verse** | `At that time I will search Jerusalem with lamps, / and I will punish the complacent men who thicken upon their dregs, / who say in their hearts, / ‘Yahweh will not do good, nor will he do harm.’` → `In that hour I will scour Jerusalem with lamps / and call to account the men thickening upon their dregs, / who whisper inside their own hearts, / ‘Yahweh works no good, and he works no harm.’` |
| 46 | `ZEP 1:13` | `OLV` | De-echo ESV futility curses | `Their wealth will become plunder, / and their houses a desolation. / Though they build houses, they will not inhabit them; / though they plant vineyards, they will not drink their wine.”` → `Their riches will be carried off as plunder, / and their homes turned into wasteland. / Houses they build, yet they will never inhabit them; / vineyards they plant, yet they will never drink their wine.”` |
| 47 | `ZEP 1:14` | `OLV` | **De-echo ESV famous Day of Yahweh herald** | `The great Day of Yahweh is near— / near and hastening swiftly! / The sound of the Day of Yahweh is bitter; / there the mighty warrior cries out in anguish!` → `Near stands the great Day of Yahweh— / near, and rushing rapidly on! / Bitter is the roar of the Day of Yahweh; / there the battle hero screams aloud!` |
| 48 | `ZEP 1:15` | `OLV` | **De-echo ESV *Dies Irae* litany** | `A day of wrath is that day, / a day of distress and anguish, / a day of ruin and devastation, / a day of darkness and deep gloom, / a day of clouds and thick darkness,` → `A day of fury—that very day! / A day of torment and tight straits, / a day of wreck and desolation, / a day of blackness and heavy gloom, / a day of dense cloud and swirling darkness,` |
| 49 | `ZEP 1:16` | `OLV` | De-echo ESV `battle cry` | `a day of ram’s horn and battle cry` → `a day of ram’s horn and battle shout` |
| 50 | `ZEP 1:17` | `OLV` | De-echo ESV (`poured out like dust`) | `“I will bring such distress upon humankind / that they will grope like the blind, because they have sinned against Yahweh; / their blood will be poured out like dust,` → `“I will press humankind into distress / so they stumble like the blind, because they sinned against Yahweh; / their blood will be spilled like dust,` |
| 51 | `ZEP 1:18` | `OLV` | De-echo ESV; harmonize `devour` with `ZEP 3:8` | `Neither their silver nor their gold will be able to deliver them / on the day of Yahweh’s wrath. / In the fire of his jealousy the whole earth will be consumed, / for a sudden, complete end he will make of all who dwell on the earth.` → `Neither silver nor gold of theirs can rescue them / on the day of Yahweh’s fury. / The fire of his jealousy will devour the entire earth, / for he will bring all earth’s dwellers to a swift, total end.` |

### Zephaniah 2 (`4` edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 52 | `ZEP 2:1` | `OLV` | De-echo ESV (`Gather together, yes, gather`); evoke `קָשַׁשׁ` | `Gather together, yes, gather together, / O shameless nation,` → `Assemble yourselves—pack tightly together, / O shameless nation,` |
| 53 | `ZEP 2:2` | `OLV` | De-echo ESV; restore `לֶדֶת חֹק` birth metaphor | `before the decree takes effect— / like chaff the day sweeps past— / before the fierce anger of Yahweh comes upon you, / before the day of Yahweh’s anger comes upon you!` → `before the decree is brought to birth— / like chaff a day blows past— / before Yahweh’s blazing anger overtakes you, / before the day of Yahweh’s anger breaks upon you!` |
| 54 | `ZEP 2:3` | `OLV` | Light de-echo (`all you humble` → `all the humble`); keep `humble`/`perhaps` | `Seek Yahweh, all you humble of the land,` → `Seek Yahweh, all the humble of the land,` |
| 55 | `ZEP 2:5` | `OLV` | De-echo ESV (`inhabitants of the seacoast ... no inhabitant is left`); keep `The word of Yahweh` | `Woe to you inhabitants of the seacoast, / you nation of the Cherethites! / The word of Yahweh is against you, O Canaan, land of the Philistines: / “I will destroy you until not a single inhabitant remains.”` → `Woe to those who live along the coastal strip, / nation of the Cherethites! / The word of Yahweh stands against you, O Canaan, land of the Philistines: / “I will destroy you until not one resident remains.”` |

*(Pass 2A fix preserved untouched: `ZEP 2:9` note. Ketiv/Qere `2:7`, `2:9` preserved verbatim.)*

### Zephaniah 3 (`10` edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 56 | `ZEP 3:1` | `OLV` | **De-echo ESV verbatim opening** | `Woe to her who is rebellious and defiled, / the oppressing city!` → `Woe to the defiant, polluted one, / the city of oppression!` |
| 57 | `ZEP 3:8` | `OLV` | Harmonize closing fiery refrain with `ZEP 1:18` (`devour`) | `for in the fire of my jealousy the whole earth will be consumed.”` → `for the fire of my jealousy will devour the entire earth.”` |
| 58 | `ZEP 3:9` | `OLV` | **De-echo ESV Babel-reversal verse**; preserve `lip`/`shoulder to shoulder` | `“For at that time I will change the speech of the peoples to a pure speech, / that all of them may call upon the name of Yahweh / and serve him shoulder to shoulder.` → `“Then I will turn the peoples’ lips to a purified tongue, / so every one of them may invoke Yahweh’s name / and serve him shoulder to shoulder.` |
| 59 | `ZEP 3:10` | `OLV` | De-echo ESV (`From beyond the rivers of Cush ... worshipers`) | `From beyond the rivers of Cush, / my worshipers, the daughter of my dispersed ones, will bring my offering.` → `From beyond the streams of Cush, / my suppliants—the daughter of my scattered ones—will bear my offering.` |
| 60 | `ZEP 3:12` | `OLV` | De-echo ESV (`leave in your midst a people humble and lowly`) | `But I will leave in your midst a humble and lowly people, / and they will take refuge in the name of Yahweh.` → `In your midst I will leave a people humble and lowly, / and their refuge will be in Yahweh’s name.` |
| 61 | `ZEP 3:13` | `OLV` | De-echo ESV; keep `remnant of Israel` & `do no injustice` (`3:5` link) | `The remnant of Israel will do no injustice / and speak no lies, / nor will a deceitful tongue be found in their mouths; / for they will graze and lie down in peace, with no one to make them afraid.”` → `The remnant of Israel will do no injustice / and utter no falsehood; / no deceitful tongue will live inside their mouths. / They will graze and rest undisturbed, with no one to startle them.”` |
| 62 | `ZEP 3:14` | `OLV` | De-echo ESV (`Sing aloud ... Rejoice and exult`) | `Sing aloud, O Daughter Zion! / Shout for joy, O Israel! / Be glad and exult with all your heart, / O Daughter Jerusalem!` → `Ring out in song, O Daughter Zion! / Raise a glad shout, O Israel! / Rejoice and leap for joy with your whole heart, / O Daughter Jerusalem!` |
| 63 | `ZEP 3:16` | `OLV` | De-echo ESV (`hands grow weak`); match `רָפָה` | `do not let your hands grow weak!` → `do not let your hands hang limp!` |
| 64 | `ZEP 3:17` | `OLV` | **De-echo ESV famous summit verse**; preserve MT `silent in his love` | `Yahweh your God is in your midst, / a warrior who brings deliverance. / He will delight over you with gladness; / he will be silent in his love; / he will exult over you with loud singing.”` → `Yahweh your God stands in your midst— / a warrior mighty to save! / He will celebrate over you with gladness; / he will keep silent in his love; / he will ring out over you in joyful song.”` |
| 65 | `ZEP 3:20` | `OLV` | **De-echo ESV closing verse**; preserve `3:19–20` chiasm & `restore your fortunes` | `At that time I will bring you home; / at that very time I will gather you. / Indeed, I will make you renowned and praised among all the peoples of the earth, / when I restore your fortunes before your very eyes,” says Yahweh.` → `At that hour I will bring you home; / at the moment of my gathering you, / I will give you renown and praise among every people on earth, / as I restore your fortunes right before your eyes,” says Yahweh.` |

*(Pass 2A fixes preserved untouched: `ZEP 3:19` `OLV` `and I will make them praised and renowned in every land of their shame.` & `ZEP 3:19` `exegetical_note`.)*

---

## 3. Post-Edit Verification Output

```text
export_bible.audit_ot_chapter:
  HAB 1: ([], []) | auditor_model=''
  HAB 2: ([], []) | auditor_model=''
  HAB 3: ([], []) | auditor_model=''
  ZEP 1: ([], []) | auditor_model=''
  ZEP 2: ([], []) | auditor_model=''
  ZEP 3: ([], []) | auditor_model=''

verify_minor_prophets.verify_book:
  HAB: issues=['HAB 1: missing auditor_model', 'HAB 2: missing auditor_model', 'HAB 3: missing auditor_model'], warnings=[], h3068=12, h3069=1, h3050=0, oav_yhwh=13, olv_yahweh=13, odv_yahweh=13, poetry=54, sheol_ok=1, kq_ok=1/1, auditor_ok=0
  ZEP: issues=['ZEP 1: missing auditor_model', 'ZEP 2: missing auditor_model', 'ZEP 3: missing auditor_model'], warnings=[], h3068=33, h3069=1, h3050=0, oav_yhwh=34, olv_yahweh=34, odv_yahweh=34, poetry=52, sheol_ok=0, kq_ok=2/2, auditor_ok=0

Hygiene & Locks:
  Pass 2A verbatim checks: 13/13 substrings PASSED
  min_ratio=0.94 (HAB 1:4 analytical, 17/18) | max_ratio=3.75 (ZEP 3:18 dynamic, 30/8)
  HAB 3 Selah: [3, 9, 13] in all 3 tiers
  HAB 2:4 "by his faithfulness" in all 3 tiers: OK
  HAB 2:5 "Sheol" in all 3 tiers: OK
  Zero ASCII quotes, balanced curly quotes, zero LORD/behold/shall/archaic/contractions/[...]/doubled/markup: OK
```

- **Status:** Clean-room literary audit complete. Ready for **Pass 3** final QA & `auditor_model` stamping.
