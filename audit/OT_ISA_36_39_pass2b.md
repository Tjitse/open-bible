# Pass 2B Literary & Clean-Room Audit Report — Isaiah (`ISA`) 36–39 (`B8`, Hezekiah Narrative Bridge)

- **Scope:** `ISA 36–39` (`4` chapters, `90` verses, `1,379` WLC/OSHB tokens)
- **Governance:** `CHARTER.md` v2.0, `data/ot/ISA/brief_ISA.md`, `data/ot/glossary_major_prophets.json`
- **Baseline Preserved:** `exports/audit/OT_ISA_36_39_pass2a.md` — **all `17` Pass 2A fixes preserved verbatim** (zero `exegetical_note` fields modified!)
- **`auditor_model` Status:** Strictly left empty (`""`) across `ch_36.json`–`ch_39.json` (Pass 3 stamps `auditor_model`, never Pass 2B).

---

## 1. Quantitative Hard-Lock & Hygiene Verification

| Metric | Required / Source | Verified Post-Edit | Status |
|---|---|---|---|
| Chapters / Verses | `4` / `90` | `4` / `90` (`22+38+22+8`) | PASS |
| Prose / Poetry Split | `71` prose (`0` `\n`) + `19` poetic (`37:22–29; 38:10–20`) | `71` prose + `19` poetic; exact `\n` parity across `OAV`/`OLV`/`ODV` | PASS |
| `H3068` (`יְהוָה`) | `39` (`7+19+10+3`) | `39 / 39 / 39` (`YHWH` / `Yahweh` / `Yahweh`; `0` `LORD`) | PASS |
| `H3050` (`יָהּ`) | `2` (`38:11` `יָהּ יָהּ`) | `2 / 2 / 2` (`Yah, Yah` in all 3 tiers) | PASS |
| `H136` standalone (`אֲדֹנָי`) | `3` (`37:24; 38:14, 16`) | `3 / 3 / 3` (`Lord`) | PASS |
| `H7585` (`שְׁאוֹל`) | `2` (`38:10, 18`) | `2 / 2` (`Sheol` in `OLV`/`ODV`; `0` `hell`/`grave`) | PASS |
| Masoretic *Ketiv/Qere* | `3` vv / `4` pairs (`36:12` ×2, `37:30`, `39:2`) | Qere in primary tiers; K/Q intact verbatim in notes | PASS |
| Word Ratios (`[0.85, 4.20]`) | All `270` tier strings inside bounds | **`[1.00, 3.71]`** (`0` outliers) | PASS |
| Straight ASCII Quotes (`"`, `'`) | `0` | `0` across all tiers and notes | PASS |
| Balanced Curly Double Quotes | `100%` chapter-level | `ch 36`: 10/10; `ch 37`: 9/9; `ch 38`: 9/9; `ch 39`: 7/7 | PASS |
| `[...]` / `behold` / `shall` / Contractions (`OLV`/`ODV`) | `0` | `0` | PASS |
| Archaicisms (`lest`, `go/went forth`, etc.) | `0` | `0` (`36:18` `lest` and `37:32, 36` `go/went forth` eliminated) | PASS |
| Doubled Words / Stray `*`/`_` / ASCII `->` / Meta-language | `0` | `0` | PASS |
| Micro-typography (`  `, space-before-punct, `a`+vowel) | `0` | `0` | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch 36, 37, 38, 39` | PASS |

---

## 2. Preservation of All 17 Pass 2A Fixes (Verified Verbatim)

Zero `exegetical_note` fields were edited during Pass 2B. Programmatic verification confirmed `17 / 17` Pass 2A fixes remain intact verbatim:
- **Numeric count (`1`):** `36:14` (`eight times across vv. 14–20`)
- **BDB homonym numeral (`1`):** `38:14` (`סוּס I`)
- **Swete LXX verbatim alignments (`15`):** `36:20` (`ὁ θεὸς`); `37:3` (`Ἡμέρα θλίψεως καὶ ὀνειδισμοῦ καὶ ἐλεγμοῦ καὶ ὀργῆς`); `37:16` (`Κύριος σαβαὼθ`); `37:29` (`φιμὸν`, `χαλινὸν`); `37:35` (`Ὑπερασπιῶ`); `38:7` (`ὁ θεὸς`); `38:9` (`Προσευχὴ`); `38:10` (`Ἐν τῷ ὕψει τῶν ἡμερῶν μου`, `ἐν πύλαις ᾅδου`); `38:11` (`...ἐπὶ γῆς, οὐκέτι μὴ ἴδω ἄνθρωπον`); `38:20` (`θεὲ ... τοῦ θεοῦ`); `39:1` (`Μαρωδὰχ Βαλαδὰν`); `39:2` (`τὸν οἶκον τοῦ νεχωθὰ`); `39:6` (`εἶπεν δὲ ὁ θεὸς`).

---

## 3. Itemized Surgical Edits Applied (`57` Verses, `64` Tier Replacements)

### Chapter 36 (`15` verses, `20` replacements)

| Ref | Tier | Rationale | Before → After |
|---|---|---|---|
| `36:1` | `OLV` | De-echo ESV/NASB; match `OAV` `seized` (`וַיִּתְפְּשֵׂם`) | `all the fortified cities of Judah and captured them.` → `all Judah’s fortified cities and seized them.` |
| `36:4` | `OLV` | De-echo KJV/NASB verbatim question | `What is this confidence in which you trust?` → `What is this confidence in which you place your trust?` |
| `36:4` | `ODV` | De-echo **verbatim NIV** (`What is the basis of this confidence of yours?`) | `What is the basis of this confidence of yours?` → `Where does this confidence of yours come from?` |
| `36:5` | `OLV` | Restore **`ISA 11:2` echo** (`counsel and might`, `עֵצָה וּגְבוּרָה`); de-echo BSB/NIV | `mere words of the lips are not strategy and strength for war!` → `mere lip-talk is not counsel and might for war!` |
| `36:5` | `ODV` | De-echo NIV near-match; tighten cadence | `your talk of strategy and military power is nothing but empty words! Who are you relying on now` → `talk of strategy and power is nothing but empty words! Who are you counting on now` |
| `36:6` | `OLV` | De-echo **verbatim NIV** (`that splintered reed of a staff`); restore `palm` (`כַּף`) + `trust` (`בָּטַח`) | `relying on Egypt, that splintered reed of a staff—if a man leans on it, it runs into his hand and pierces it! Such is Pharaoh king of Egypt to everyone who relies on him.` → `trust in Egypt, a staff made of a crushed reed—if someone leans on it, it jabs into his palm and pierces it. So is Pharaoh king of Egypt to everyone who trusts in him.` |
| `36:6` | `ODV` | De-echo NIV (`splintered reed`); sharpen prose | `leaning on Egypt, that splintered reed of a walking stick—anyone who leans on it gets his palm jabbed and pierced straight through! That is what Pharaoh king of Egypt proves to be` → `counting on Egypt, a walking stick made from a crushed reed—anyone who leans on it will have it drive into his palm and puncture it! That is all Pharaoh king of Egypt amounts to` |
| `36:7` | `OLV` | De-echo ESV/NASB; capture `תִּשְׁתַּחֲווּ` (`bow down`) | `Hezekiah removed, telling Judah and Jerusalem, “Before this altar you must worship”?` → `Hezekiah tore away, telling Judah and Jerusalem, “You must bow in worship before this altar”?` |
| `36:9` | `OLV` | De-echo stock ESV/NASB/KJV collocation | `a single governor among the least of my master’s servants` → `a single governor from the lowest of my master’s servants` |
| `36:10` | `OLV` | Parallelism with `marched up`; de-echo KJV/ESV | `“Go up against this land and destroy it.”’”` → `“March up against this land and destroy it.”’”` |
| `36:11` | `OLV` | De-echo verbatim ESV/NRSV (`within the hearing of`) | `within the hearing of the people on the wall.` → `within earshot of the people on the wall.` |
| `36:14` | `OLV` | De-echo ESV/NASB; keep `deceive`/`deliver` distinction | `for he will not be able to deliver you;` → `for he will be unable to deliver you;` |
| `36:15` | `OLV` | De-echo ESV (`make you trust in`) | `make you trust in Yahweh` → `lead you to trust in Yahweh` |
| `36:16` | `OLV` | De-echo verbatim ESV/NASB cadence; keep `vine`/`fig tree`/`cistern` | `‘Make your peace with me and come out to me! Then each of you will eat from his own vine and his own fig tree, and each will drink water from his own cistern,` → `‘Settle peace with me and come out to me! Then every man among you will eat from his vine and his fig tree, and drink the water of his cistern,` |
| `36:18` | `OLV` | Eliminate **`lest`** + de-echo verbatim ESV; honor `פֶּן` syntax | `Beware lest Hezekiah mislead you by saying, “Yahweh will deliver us.” Has any of the gods of the nations ever delivered his land` → `Watch that Hezekiah does not mislead you by saying, “Yahweh will deliver us.” Did any god among the nations ever deliver his land` |
| `36:19` | `OLV` | De-echo verbatim ESV/NIV/NASB/CSB | `Have they delivered Samaria from my hand?` → `Did they deliver Samaria from my hand?` |
| `36:19` | `ODV` | Tighten to MT `וְכִי הִצִּילוּ` (clearer antecedent) | `And did any of their gods rescue Samaria from my grasp?` → `And did they rescue Samaria from my grasp?` |
| `36:20` | `OLV` | **MT plural fidelity (`אַרְצָם`)** + de-echo ESV | `Who among all the gods of these lands has delivered his land` → `Which of all the gods of these lands have delivered their land` |
| `36:20` | `ODV` | **MT plural fidelity (`אַרְצָם`)** | `has ever rescued his land` → `have ever rescued their land` |
| `36:21` | `OLV` | Modernize `commandment` (`מִצְוַת`); tauter prose | `for the king’s commandment was` → `for the king’s order was` |

### Chapter 37 (`23` verses, `24` replacements)

| Ref | Tier | Rationale | Before → After |
|---|---|---|---|
| `37:1` | `OLV` | De-echo near-verbatim ESV/NASB | `As soon as King Hezekiah heard this, he tore his garments, covered himself with sackcloth, and went into the house of Yahweh.` → `When King Hezekiah heard it, he tore his garments, wrapped himself in sackcloth, and entered the house of Yahweh.` |
| `37:3` | `OLV` | De-echo verbatim ESV; vivid concrete `מַשְׁבֵּר` (`mouth of the womb`); preserve `rebuke` link to v. 4 | `They said to him, “Thus says Hezekiah: ‘This day is a day of distress, rebuke, and disgrace; for children have come to the point of birth, yet there is no strength to deliver them.` → `They told him, “Thus says Hezekiah: ‘This is a day of anguish, rebuke, and contempt; children have reached the mouth of the womb, yet there is no strength to give birth.` |
| `37:4` | `OLV` | De-echo cliché `lift up a prayer`; trim tautological `still remains` | `Therefore lift up a prayer for the remnant that still remains.’”` → `Therefore raise a prayer for the remnant that remains.’”` |
| `37:6` | `OLV` | De-echo verbatim ESV; tighten syntax | `Do not fear because of the words you have heard, with which the underlings` → `Do not fear the words you have heard, by which the underlings` |
| `37:10` | `OLV` | De-echo verbatim ESV/NASB | `your God in whom you trust deceive you by saying, “Jerusalem will not be handed over` → `your God, the one you trust in, deceive you by promising, “Jerusalem will not be given over` |
| `37:14` | `OLV` | De-echo verbatim ESV/NASB; drop redundant `Hezekiah`; preserve both `Yahweh` | `Hezekiah received the letter from the hand of the messengers and read it; then he went up to the house of Yahweh, and Hezekiah spread it out before Yahweh.` → `Hezekiah took the letter from the messengers and read it; then he went up to the house of Yahweh and spread it out before Yahweh.` |
| `37:17` | `OLV` | De-echo verbatim KJV/ESV/NASB prayer opening | `Incline your ear, Yahweh, and hear; open your eyes, Yahweh, and see! Listen to all the words of Sennacherib, which he has sent` → `Bend your ear, Yahweh, and listen; open your eyes, Yahweh, and see! Hear every word Sennacherib has sent` |
| `37:18` | `OLV` | De-echo ESV/NASB; restore `lands ... land` (`H776` ×2) | `Truly, Yahweh, the kings of Assyria have laid waste all the lands and their own territory,` → `It is true, Yahweh, that the kings of Assyria have devastated all the lands and their own land,` |
| `37:20` | `OLV` | De-echo verbatim ESV/NIV/NASB/NRSV; smooth `that ... may` | `So now, Yahweh our God, save us from his hand, that all the kingdoms of the earth may know` → `Now, Yahweh our God, save us from his hand, so that all the kingdoms of the earth will know` |
| `37:22` | `OLV` | **Poetry:** de-echo verbatim ESV; taut *qînâ* cadence; keep 2 `\n` | `this is the word that Yahweh has spoken against him:\n‘She despises you, she scorns you—the virgin daughter of Zion;\nbehind your back she shakes her head—the daughter of Jerusalem!` → `this is the word Yahweh has spoken against him:\n‘She holds you in contempt, she derides you—virgin Daughter Zion;\nbehind you she shakes her head—Daughter Jerusalem!` |
| `37:22` | `ODV` | **Poetry:** de-echo KJV (`laughs you to scorn`); keep 2 `\n` | `‘Virgin Daughter Zion despises you and laughs you to scorn;\nDaughter Jerusalem shakes her head in derision behind your back!` → `‘Virgin Daughter Zion looks down on you and mocks you;\nDaughter Jerusalem shakes her head behind your back in derision!` |
| `37:23` | `OLV` | **Poetry:** exact `מָרוֹם` (`so high`) vs. interpretive `haughty`; crisp rhythm | `Against whom have you raised your voice\nand lifted up your haughty eyes?` → `Against whom did you raise your voice\nand lift your eyes so high?` |
| `37:24` | `OLV` | **Poetry:** de-echo verbatim ESV (`far recesses of Lebanon`, `tallest cedars, the choicest of its cypresses`); keep future yiqtols & 5 `\n` | `the mountain heights, the far recesses of Lebanon;\nI will fell its tallest cedars, the choicest of its cypresses;\nI will reach its remotest summit,\nits dense and verdant woodland.` → `the heights of the mountains, the distant slopes of Lebanon;\nI will cut down its tall cedars, the choicest of its cypresses;\nI will reach its highest crest,\nthe dense forest of its lush heights.` |
| `37:26` | `OLV` | **Poetry:** de-echo ESV/NASB/NIV; thunderous oracle cadence | `Long ago I determined it;\nfrom days of old I formed it!\nNow I have brought it to pass,\nthat you should turn fortified cities into crashing heaps of ruins,` → `Long ago I ordained it;\nfrom ancient days I shaped it!\nNow I have brought it about,\nthat you might shatter fortified cities into heaps of ruin,` |
| `37:27` | `OLV` | **Poetry:** de-echo **verbatim ESV** (`shorn of strength`); crisp imagery | `while their inhabitants, shorn of strength,\nwere dismayed and put to shame;\nthey became like plants of the field and tender green shoots,\nlike grass on the rooftops, blighted before it reaches full stalk.` → `while their people, helpless and weak-handed,\nwere shattered and put to shame;\nthey became like plants of the open field and tender sprouts,\nlike grass sprouting on rooftops, blighted before it stands as grain.` |
| `37:28` | `OLV` | **Poetry:** de-echo verbatim ESV/NASB/NIV; crisp 3-infinitive merism | `I know your sitting down, your going out, and your coming in,\nand your raging fury against me.` → `Yet I know your sitting, your leaving, and your returning—\nand your fierce rage against me.` |
| `37:29` | `OLV` | **Poetry:** de-echo verbatim ESV/NASB/KJV (`put my hook in your nose...`) | `Because you have raged against me,\nand your insolent arrogance has risen to my ears,\nI will put my hook in your nose and my bit in your lips,\nand turn you back along the very road by which you came.’` → `Because you have raged against me\nand your insolent pride has risen to my ears,\nI will thrust my hook through your nose and my bit between your lips,\nand turn you back down the very road you traveled.’` |
| `37:30` | `OLV` | De-echo verbatim ESV/NRSV (`what grows of itself ... what springs up from that`) | `the sign for you: this year you will eat what grows of itself, and in the second year what springs up from that; then in the third year sow and reap, plant vineyards and eat` → `your sign: this year eat what springs up on its own, and in the second year what regrows from it; then in the third year sow and harvest, plant vineyards, and eat` |
| `37:31` | `OLV` | De-echo ESV (`bear fruit upward`) | `and bear fruit upward;` → `and yield fruit upward;` |
| `37:32` | `OLV` | Restore exact **`ISA 9:6` refrain**; eliminate `go forth` & ESV echo | `a remnant will go forth, and a band of survivors from Mount Zion. The zeal of Yahweh of hosts will accomplish this.` → `a remnant will emerge, and a band of survivors from Mount Zion. The zeal of Yahweh of hosts will bring this to pass.` |
| `37:33` | `OLV` | De-echo verbatim ESV/NASB siegecraft series; exact `שָׁפַךְ` (`pile up`) | `nor shoot an arrow there, nor come before it with a shield, nor cast up a siege ramp against it.` → `shoot an arrow into it, confront it with a shield, or pile up a siege ramp against it.` |
| `37:34` | `OLV` | Tighten cadence | `By the road on which he came he will return, and he will not enter this city` → `By the same road he came, he will return; he will not enter this city` |
| `37:35` | `OLV` | Restore **`ISA 31:5` echo** (`shield`, `גָּנַן`); de-echo verbatim ESV/NIV/NRSV | `For I will defend this city to save it` → `For I will shield this city to save it` |
| `37:36` | `OLV` | Eliminate archaic `went forth`; sharpen reveal cadence | `went forth and struck down one hundred and eighty-five thousand in the camp of the Assyrians; and when people rose early in the morning, all of them lay there—dead corpses!` → `went out and struck down one hundred and eighty-five thousand in the Assyrian camp; and when people rose early in the morning, there they all lay—dead corpses!` |

### Chapter 38 (`16` verses, `16` replacements)

| Ref | Tier | Rationale | Before → After |
|---|---|---|---|
| `38:1` | `OLV` | De-echo verbatim ESV/NIV/NASB/CSB; match participle `מֵת אַתָּה` (`you are dying`) | `fell mortally ill. And Isaiah son of Amoz the prophet came to him and said, “Thus says Yahweh: ‘Set your house in order, for you are about to die;` → `fell gravely ill. Isaiah son of Amoz the prophet came to him and said, “Thus says Yahweh: ‘Give final orders for your household, for you are dying;` |
| `38:3` | `OLV` | De-echo near-verbatim ESV/NASB (`wept bitterly`, `good in your sight`) | `how I have walked before you in faithfulness and with an undivided heart, and have done what is good in your sight.” And Hezekiah wept bitterly.` → `how faithfully I have walked before you, with an undivided heart, doing what pleases your eyes.” And Hezekiah broke down in bitter weeping.` |
| `38:5` | `OLV` | Naturalize `Go and say to` | `“Go and say to Hezekiah,` → `“Go and tell Hezekiah,` |
| `38:6` | `OLV` | Restore **`ISA 31:5` / `37:35` echo** (`shield`); de-echo verbatim ESV/NIV; `grasp` (`כַּף`) | `from the hand of the king of Assyria, and I will defend this city.”` → `from the grasp of the king of Assyria, and I will shield this city.”` |
| `38:9` | `OLV` | De-echo **verbatim ESV** (`after he had been sick and had recovered from his sickness`) | `after he had been sick and had recovered from his sickness:` → `when he fell ill and revived from his sickness:` |
| `38:10` | `OLV` | **Psalm:** heighten poetic force (`bereft`, Pual `פֻּקַּדְתִּי`); preserve `Sheol` | `I am deprived of the remainder of my years.”` → `I am bereft of the years remaining to me.”` |
| `38:11` | `OLV` | **Psalm:** differentiate from `ODV`; preserve `Yah, Yah` (`H3050` ×2) | `I will gaze on humanity no more among those who dwell in this fleeting world.”` → `I will look on humanity no more among the dwellers of this fleeting world.”` |
| `38:12` | `OLV` | **Psalm:** de-echo **near-verbatim ESV** (`plucked up and removed... cuts me off from the loom... bring me to an end`) | `My dwelling is plucked up and carried away from me\nlike a shepherd’s tent;\nlike a weaver I have rolled up my life—he cuts me off from the loom;\nfrom day until night you bring me to an end.` → `My dwelling is uprooted and swept from me\nlike a shepherd’s tent;\nlike a weaver I rolled up my life—he severs me from the loom;\nfrom day until night you bring me to my end.` |
| `38:13` | `OLV` | **Psalm:** de-echo verbatim ESV (`calmed myself until morning`); match v. 12 refrain | `I calmed myself until morning;\nlike a lion, he shatters all my bones;\nfrom day until night you bring me to an end.` → `I steadied myself until morning;\nlike a lion he shatters all my bones;\nfrom day until night you bring me to my end.` |
| `38:14` | `OLV` | **Psalm:** de-echo ESV (`oppressed—be my pledge`); exact `לַמָּרוֹם`, `עָשְׁקָה־לִּי`, `עָרְבֵנִי` | `Like a swift or a crane, so I chirp;\nI moan like a dove.\nMy eyes grow dim looking up to the heights:\nO Lord, I am oppressed—be my pledge!` → `Like a swift or a crane I chirp;\nI moan like a dove.\nMy eyes grow faint gazing to the height:\nO Lord, oppression is upon me—stand surety for me!` |
| `38:15` | `OLV` | **Psalm:** de-echo ESV/NASB; lyrical solemnity | `What can I say? He has spoken to me,\nand he himself has done it!\nI will walk softly all my years because of the bitterness of my soul.` → `What can I say? He gave me his word,\nand he himself brought it to pass!\nI will tread softly all my years over the bitterness of my soul.` |
| `38:16` | `OLV` | **Psalm:** de-echo ESV; preserve `חָלַם I` & `חָיָה` | `O Lord, by these things people live,\nand in all of them is the life of my spirit;\nrestore me to health and let me live!` → `O Lord, upon these things people live,\nand in them all is the life of my spirit;\nmake me healthy and keep me alive!` |
| `38:17` | `OLV` | **Psalm:** de-echo ESV (`welfare ... great bitterness ... cast all my sins`); link `peace` (`שָׁלוֹם`) to `39:8` | `Look, it was for my welfare that I had such great bitterness;\nyet in love you kept my life from the pit of nothingness,\nfor you have cast all my sins behind your back.` → `Look—it was for my peace that such bitterness struck me;\nyet in love you held back my soul from the pit of nothingness,\nfor you have thrown all my sins behind your back.` |
| `38:18` | `OLV` | **Psalm:** de-echo ESV; distinct from `ODV`; preserve `Sheol` | `For Sheol cannot give thanks to you;\ndeath cannot praise you;\nthose who go down to the pit cannot hope for your faithfulness.` → `For Sheol has no thanks for you;\ndeath cannot praise you;\nthose who go down to the pit cannot look in hope for your faithfulness.` |
| `38:19` | `OLV` | **Psalm:** de-echo ESV word order (`makes known to his children your faithfulness`) | `The living, the living—they give thanks to you,\nas I do this very day;\na father makes known to his children your faithfulness.` → `The living, the living—they give you thanks,\neven as I do this day;\na father declares your faithfulness to his children.` |
| `38:21` | `OLV` | De-echo verbatim ESV/NASB; exact `מָרַח` (`rub`) | `apply it to the boil, that he may recover.”` → `rub it on the boil, so that he may recover.”` |

### Chapter 39 (`3` verses, `4` replacements)

| Ref | Tier | Rationale | Before → After |
|---|---|---|---|
| `39:2` | `OLV` | De-echo near-verbatim ESV; preserve `dominion` (`מֶמְשַׁלְתּוֹ`) | `showed them his treasure house—the silver, the gold, the spices, the precious oil, his entire armory, and everything found in his storehouses. There was nothing in his palace or in all his realm that Hezekiah did not show them.` → `led them through his treasure house—the silver and gold, the spices, the fine oil, his entire armory, and all that lay in his storehouses. There was not a thing in his palace or in all his dominion that Hezekiah failed to show them.` |
| `39:7` | `OLV` | Remove redundant double `your own`; tauter MT syntax | `And some of your own sons, your own descendants whom you will father, will be taken away, and they will become eunuchs` → `And some of your sons, who will come from you and whom you will father, will be taken away and made eunuchs` |
| `39:8` | `OLV` | De-echo **verbatim ESV** (`peace and security in my days`); faithful MT word order & `כִּי` | `“The word of Yahweh that you have spoken is good.” For he thought, “At least there will be peace and security in my own lifetime.”` → `“Good is the word of Yahweh that you have spoken.” For he thought to himself, “There will be peace and stability in my days.”` |
| `39:8` | `ODV` | Differentiate from `OLV` `stability`; glossary `שָׁלוֹם` (`safety`) | `peace and stability during my own lifetime.”` → `peace and safety during my own lifetime.”` |

---

## 4. Final Verification Output

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ISA 36`: `([], [])` | `auditor_model=''`
  - `ISA 37`: `([], [])` | `auditor_model=''`
  - `ISA 38`: `([], [])` | `auditor_model=''`
  - `ISA 39`: `([], [])` | `auditor_model=''`
- **`verify_major_prophets.verify_book("ISA")` (filtered to `36–39`):**
  - **`0` warnings**
  - **`0` non-auditor issues**
  - `4` expected notices: `ISA 36: missing auditor_model`, `ISA 37: missing auditor_model`, `ISA 38: missing auditor_model`, `ISA 39: missing auditor_model`.
- **Pass 2A Preservation Check:** `17 / 17` fixes verified intact verbatim (`0` `exegetical_note` edits).
