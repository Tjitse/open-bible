# Pass 2B Literary & Clean-Room Audit Report — Zechariah (`ZEC 1–8`)

**Audit Stage:** Pass 2B (Clean-room de-echoing against KJV/ESV/NIV/NASB/BSB/CSB/NLT, vivid apocalyptic/vision cadence, poetic line-craft, cross-chapter lexical/pronoun symmetry, Charter v2.0 hard-lock hygiene, and preservation of all 11 Pass 2A fixes)  
**Scope:** `8` chapters · `121` verses (`113` prose, `8` poetic `2:10–17` [EV `2:6–13`]) · `1,745` WLC/OSHB tokens  
**Total Edits Applied:** `70` surgical field-level edits across `61` verses (`61` `OLV` edits, `9` `ODV` edits, `0` `OAV` edits, `0` `exegetical_note` edits)  
**`auditor_model` status:** Intentionally left blank (`""`) across all 8 chapter JSONs (`ch_01.json`–`ch_08.json`) for Pass 3 sign-off.

---

## 1. Executive Summary & Quantitative Parity

| Metric | WLC / Brief (`ZEC 1–8`) | Translations (`ZEC 1–8`) | Status |
|---|---:|---:|---|
| Chapters / Verses | 8 / 121 | 8 / 121 | **PASS** |
| Prose / Poetic verses | 113 / 8 (`2:10–17`) | 113 (`0` `\n`) / 8 (exact `\n` parity) | **PASS** |
| `H3068` (`יהוה`) | 85 | `OAV=85`, `OLV=85`, `ODV=85` | **PASS** |
| `H3069` (`יְהוִה`) / `H3050` | 0 / 0 | 0 / 0 | **PASS** |
| `LORD` (all-caps, main tiers) | — | 0 | **PASS** |
| `יְהוָה צְבָאוֹת` | 44 | `OAV=44`, `OLV=44`, `ODV=44` | **PASS** |
| `נְאֻם־יְהוָה` | 13 | `OAV=13`, `OLV=13`, `ODV=13` | **PASS** |
| *Ketiv/Qere* pairs (`1:4, 1:16, 4:2`) | 3 / 3 | 3 / 3 (*Qere* primary; *Ketiv* noted) | **PASS** |
| Pass 2A fixes preserved verbatim | 11 | **11 / 11 exact substring match** | **PASS** |
| Word ratios (all 121 vv × 3 tiers) | `[0.85, 4.20]` | min **`1.14`**, max **`3.00`** | **PASS** |
| Curly quote balance (`OAV`/`OLV`/`ODV`) | 0 errors | **0** (`check_chapter_quotes`) | **PASS** |
| Hygiene (`ASCII quotes`, `->`, `*`/`_`, `behold`/`shall`/archaic/contractions/`[...]` in `OLV`/`ODV`, doubled words, meta-language) | 0 | **0** | **PASS** |
| `auditor_model` across `ch_01..ch_08` | `""` | **All `""`** (held for Pass 3) | **PASS** |

---

## 2. Preservation of All 11 Pass 2A Fixes (Verified Verbatim)

| # | Ref | Field | Exact Preserved Text | Status |
|---|---|---|---|---|
| 1 | `1:10` | `exegetical_note` | `WLC where הַהַדַסִּים carries a full patah under the second he instead of the hataf-patah in 1:8 and 1:11 (הַהֲדַסִּים);` | **PASS** |
| 2 | `1:17` | `exegetical_note` | `(‘my cities’ → πόλεις ‘cities’)` | **PASS** |
| 3 | `2:4` | `exegetical_note` | `(from יָדָה, H3034,` | **PASS** |
| 4 | `2:10` | `exegetical_note` | `Swete ὢ ὢ` | **PASS** |
| 5 | `2:14` | `exegetical_note` | `—note that the chapter 2 versification shift aligns Masoretic 2:14–17 with Swete Zec.2:10–13` | **PASS** |
| 6 | `4:2` | `literary` | `and seven spouts each for the lamps on its top,` | **PASS** |
| 7 | `4:7` | `exegetical_note` | `The unique hapax modifier in הָאֶבֶן הָרֹאשָׁה (‘the topstone / headstone / capstone,’ H68 + H7222, tagged as a feminine adjective in OSHB and feminine noun ‘top’ in BDB,` | **PASS** |
| 8 | `7:2` | `literary` | `Sharezer and Regem-melech and his men` | **PASS** |
| 9 | `8:16` | `exegetical_note` | `is cited closely in Ephesians 4:25 (μετὰ τοῦ πλησίον αὐτοῦ for πρὸς τὸν πλησίον αὐτοῦ).` | **PASS** |
| 10 | `8:20` | `exegetical_note` | `Ἔτι ἥξουσιν λαοὶ πολλοὶ` | **PASS** |
| 11 | `8:22` | `exegetical_note` | `λαοὶ πολλοὶ καὶ ἔθνη πολλὰ` | **PASS** |

---

## 3. Major Clean-Room De-Echoing & Fidelity Highlights

- **Verbatim / near-verbatim commercial echoes eliminated:**
  - `1:15` `OLV`: removed verbatim ESV `“they furthered the disaster”` → `“yet they gave their aid to ruin.”`
  - `1:17` `OLV`: de-echoed ESV `“My cities shall again overflow with prosperity, and the LORD will again comfort Zion and again choose Jerusalem”` → `“Once again my towns will brim over with goodness; Yahweh will again console Zion and again set his choice upon Jerusalem.”`
  - `2:17` (EV `2:13`) `OLV`: eliminated 100% verbatim ESV `“Be silent, all flesh, before the LORD, for he has roused himself from his holy dwelling”` → `“Hush before Yahweh, all mortal flesh! / For he has awakened from his holy abode.”`
  - `6:15` `OLV`: eliminated 100% verbatim ESV `“Those who are far off shall come and help build ... if you diligently obey the voice of”` → `“Those from afar will come and build within the temple of Yahweh ... if you earnestly heed the voice of Yahweh your God.”`
  - `7:11` `OLV`: de-echoed stacked triple ESV clause (`“refused to pay attention ... turned a stubborn shoulder and stopped their ears”`) → `“refused to listen; they presented a rebellious shoulder and dulled their ears against hearing.”`
  - `8:12` `OLV`: de-echoed near-verbatim ESV `“sowing of peace ... vine shall give its fruit ... cause the remnant of this people to possess all these things”` → `“peaceful sowing is coming: the vine will bear its fruit ... grant all these things as an inheritance to the remnant of this people.”`
  - `8:19` `OLV`: eliminated ESV `“seasons of joy and gladness and cheerful feasts”` **and restored exact MT order** (`שָׂשׂוֹן וְשִׂמְחָה וּלְמֹעֲדִים טוֹבִים` = `“occasions of gladness and joy and good appointed festivals”`).
- **Additional subtle MT-fidelity & consistency upgrades:**
  - `1:2` `ODV`: `“by your ancestors”` → `“against your ancestors”` (faithful to `עַל`).
  - `1:4` `ODV`: dropped unattested `“repeatedly”`.
  - `1:8` `ODV`: dropped LXX-only `“shaded”` → `“deep ravine”` (aligned to MT `בַּמְּצֻלָה`).
  - `1:16` / `2:5` `OLV`: distinguished `קָו` (`measuring line`) from `חֶבֶל` (`measuring cord`).
  - `2:6` (`OLV`/`ODV`) & `8:5` (`OLV`): unified personified Jerusalem pronouns (`her`/`she` matching `1:16, 2:8, 2:9`).
  - `2:10–11` `OLV`: harmonized triple `הוֹי` cry (`“Away! Away!”` / `“Away, Zion!”`).
  - `3:3–4` `OLV`: harmonized `“fouled garments”` (`צוֹאִים`).
  - `7:5` `OLV`: restored emphatic trailing `אָנִי` (`“truly for me—even for me—that you fasted?”`).
  - `7:7` `OLV`: harmonized `“earlier prophets”` to match `1:4` and `7:12`.
  - `7:10` / `8:17` `OLV`: harmonized `“plot evil in his heart against his brother/neighbor”` (`תַּחְשְׁבוּ ... בִּלְבַבְכֶם`).
  - `8:6` `OLV`: restored exact doubled `יִפָּלֵא` (`“too wondrous ... too wondrous”`).
  - `4:10` `ODV`: removed NLT signature phrase `“small beginnings”` → `“day of small things”`.
  - `8:16` `OLV`: matched MT `אֶת־רֵעֵהוּ` / Eph 4:25 `μετά` (`“each with his neighbor”`).

---

## 4. Complete Itemized Edit Log (`70` Field Edits / `61` Verses)

### Chapter 1 (`ch_01.json` — `15` edits across `10` verses)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `1:1` | `OLV` | `In the eighth month, in the second year of Darius,` | `In the eighth month of the second year of Darius,` | De-echo ESV opening cadence |
| `1:2` | `OLV` | `“Yahweh was fiercely angry with your ancestors.` | `“Yahweh raged against your ancestors in fierce wrath.` | Mirror cognate accusative `קָצַף ... קָצֶף`; de-echo CSB/NRSV |
| `1:2` | `ODV` | `“Yahweh was deeply angered by your ancestors.` | `“Yahweh burned with anger against your ancestors.` | Fix `עַל` (`against`, not `by`); sharper diction |
| `1:3` | `OLV` | `Therefore say to them, ‘Thus says Yahweh of Hosts: Return to me, declares Yahweh of Hosts, and I will return to you, says Yahweh of Hosts.` | `So tell them, ‘Thus says Yahweh of Hosts: Return to me—declares Yahweh of Hosts—and I will return to you, says Yahweh of Hosts.` | De-echo ESV framing while keeping consistent `Thus says` formula |
| `1:3` | `ODV` | `So tell the people, ‘This is what Yahweh of Hosts says: Come back to me, declares Yahweh of Hosts, and I will turn back to you, says Yahweh of Hosts.` | `So tell the people, ‘Yahweh of Hosts announces: Come back to me—declares Yahweh of Hosts—and I will come back to you, says Yahweh of Hosts.` | De-echo CSB/NIV; match reciprocal `שׁוּב` verbs |
| `1:4` | `OLV` | `Do not be like your ancestors, to whom the former prophets cried out, saying, “Thus says Yahweh of Hosts: Turn back now from your evil ways and from your evil deeds!” Yet they did not listen and paid no attention to me, declares Yahweh.` | `Do not become like your ancestors, to whom the earlier prophets called out, saying, “Thus says Yahweh of Hosts: Turn away now from your wicked paths and from your evil practices!” Yet they would not listen and refused to heed me, declares Yahweh.` | De-echo ESV; preserve *Qere* `evil practices` |
| `1:4` | `ODV` | `The earlier prophets repeatedly called out to them,` | `The earlier prophets called out to them,` | Remove unattested `repeatedly` |
| `1:6` | `OLV` | `Yet my words and my statutes, which I commanded my servants the prophets—did they not overtake your ancestors? So they turned back and said, “Just as Yahweh of Hosts purposed to deal with us according to our ways and according to our deeds, so he has dealt with us.”’”` | `Yet did not my words and my decrees, with which I charged my servants the prophets, overtake your ancestors? Then they turned back and confessed, “Just as Yahweh of Hosts resolved to act toward us in keeping with our ways and our practices, so he has done with us.”’”` | De-echo near-verbatim ESV |
| `1:8` | `OLV` | `I saw in the night, and look, a man riding upon a red horse! He was standing among the myrtle trees in the hollow, and behind him were red, sorrel, and white horses.` | `I looked during the night, and there was a man mounted on a red horse, standing among the myrtle trees down in the hollow; and behind him stood horses—red, sorrel, and white.` | De-echo ESV; crisper vision rhythm |
| `1:8` | `ODV` | `down in a shaded ravine.` | `down in a deep ravine.` | Remove LXX-only `shaded` from MT tier |
| `1:13` | `OLV` | `with gracious words, words of comfort.` | `with good words—words of comfort.` | Replace ESV `gracious` with exact `טוֹבִים` |
| `1:15` | `OLV` | `and I am deeply angry with the nations that sit at ease; for while I was only slightly angry, they furthered the disaster.` | `and I rage with fierce wrath against the complacent nations; for I was only slightly angry, yet they gave their aid to ruin.` | Eliminate verbatim ESV `furthered the disaster` |
| `1:15` | `ODV` | `with the arrogant nations resting in comfort. I was only moderately angry with my people, yet those nations went far beyond and compounded the disaster.` | `with the complacent nations resting in comfort. I was only mildly angry with my people, yet those nations went far beyond and multiplied the ruin.` | Closer to `שַׁאֲנַנִּים`; avoid CSB/NIV collocation |
| `1:16` | `OLV` | `Therefore, thus says Yahweh: I have returned to Jerusalem with compassion; my house will be rebuilt in her, declares Yahweh of Hosts, and a measuring line will be stretched out over Jerusalem.’` | `So thus says Yahweh: I have returned to Jerusalem in compassion; my house will be built within her, declares Yahweh of Hosts, and a measuring line will be drawn across Jerusalem.’` | De-echo ESV; retain `measuring line` (*Qere* `קָו`) |
| `1:17` | `OLV` | `Proclaim yet again, saying: ‘Thus says Yahweh of Hosts: My cities will again overflow with prosperity, and Yahweh will again comfort Zion and will again choose Jerusalem.’”` | `Announce once more: ‘Thus says Yahweh of Hosts: Once again my towns will brim over with goodness; Yahweh will again console Zion and again set his choice upon Jerusalem.’”` | Eliminate near-verbatim ESV; keep `טוֹב` nuance |

### Chapter 2 (`ch_02.json` — `13` edits across `12` verses)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `2:4` | `OLV` | `And I said, “What are these coming to do?” He answered, “Those are the horns that scattered Judah so completely that no one could lift his head; and these have come to terrify them, to strike down the horns of the nations that lifted a horn against the land of Judah to scatter her.”` | `And I asked, “What have these come to do?” He replied, “Those are the horns that dispersed Judah so utterly that no one dared raise his head; and these have arrived to throw them into panic, to hurl down the horns of the nations that raised a horn against the land of Judah to scatter her.”` | De-echo ESV; sharper `לְהַחֲרִיד` & `לְיַדּוֹת` |
| `2:5` | `OLV` | `Then I lifted my eyes and looked, and there was a man holding a measuring line in his hand.` | `Then I raised my eyes and looked—there stood a man with a measuring cord in his hand.` | De-echo ESV; distinguish `חֶבֶל` from `קָו` (`1:16`) |
| `2:6` | `OLV` | `And I asked, “Where are you going?” He answered me, “To measure Jerusalem, to see how wide it is and how long it is.”` | `And I asked, “Where are you heading?” He answered me, “To measure Jerusalem—to learn her width and her length.”` | Unify Jerusalem pronoun (`her`); crisper cadence |
| `2:6` | `ODV` | `I asked him, “Where are you going?” He replied, “I am going to measure Jerusalem, to determine its width and its length.”` | `I asked him, “Where are you going?” He replied, “I am going to measure Jerusalem, to find out how wide and how long she is.”` | Unify Jerusalem pronoun (`she`) with `2:8–9` |
| `2:8` | `OLV` | `and said to him, “Run, speak to that young man, saying: ‘Jerusalem will be inhabited as unwalled open country, because of the multitude of people and livestock in her midst.` | `and told him, “Run, speak to that young man: ‘Jerusalem will be settled as open country without walls, because of the vast throng of people and livestock within her.` | De-echo ESV `multitude of people and livestock` |
| `2:9` | `OLV` | `And I myself will be to her, declares Yahweh, a wall of fire all around, and I will be the glory in her midst.’”` | `As for me—declares Yahweh—I will be a wall of fire encircling her, and I will be glory within her.’”` | De-echo near-verbatim ESV; keep `lamed essentiae` |
| `2:10` | `OLV` | `“Up! Up! Flee from the land of the north!” declares Yahweh.\n“For I have scattered you abroad like the four winds of the heavens,” declares Yahweh.` | `“Away! Away! Flee from the land of the north!” declares Yahweh.\n“For like the four winds of the heavens I have dispersed you,” declares Yahweh.` | De-echo ESV `Up! Up!` & `scattered you abroad`; exact `\n` parity |
| `2:11` | `OLV` | `“Up, Zion! Escape,\nyou who dwell with Daughter Babylon!”` | `“Away, Zion! Escape,\nyou who dwell with Daughter Babylon!”` | Match `2:10` `הוֹי` cry; preserve MT vocative |
| `2:13` | `OLV` | `and they will become plunder for their own servants.”` | `and they will fall as plunder to their own servants.”` | Tighter poetic cadence |
| `2:14` | `OLV` | `“Sing aloud and rejoice, Daughter Zion!\nFor look, I am coming, and I will dwell in your midst,” declares Yahweh.` | `“Ring out and be glad, Daughter Zion!\nFor look, I am coming, and I will dwell among you,” declares Yahweh.` | De-echo ESV; preserve `שָׁכַן` (`dwell`) |
| `2:15` | `OLV` | `“Many nations will join themselves to Yahweh on that day,\nand they will become my people, and I will dwell in your midst.”` | `“On that day many nations will bind themselves to Yahweh\nand become my own people, and I will dwell among you.”` | De-echo near-verbatim ESV; vivid `לָוָה` |
| `2:16` | `OLV` | `And Yahweh will inherit Judah as his portion upon the holy ground,\nand he will again choose Jerusalem.` | `Yahweh will claim Judah as his allotted share on the holy ground,\nand once more he will choose Jerusalem.` | De-echo ESV `inherit Judah as his portion` |
| `2:17` | `OLV` | `Be silent, all flesh, before Yahweh!\nFor he has roused himself from his holy dwelling.` | `Hush before Yahweh, all mortal flesh!\nFor he has awakened from his holy abode.` | Eliminate 100% verbatim ESV |

### Chapter 3 (`ch_03.json` — `9` edits across `9` verses)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `3:1` | `OLV` | `Then he showed me Joshua the high priest standing before the angel of Yahweh, and the Adversary standing at his right hand to accuse him.` | `Next he showed me the high priest Joshua stationed before the angel of Yahweh, with the Adversary posted at his right hand to bring accusation against him.` | De-echo near-verbatim ESV; crisp courtroom tone |
| `3:2` | `OLV` | `“May Yahweh rebuke you, O Adversary!` | `“May Yahweh rebuke you, Adversary!` | Remove archaic `O` |
| `3:3` | `OLV` | `Now Joshua was clothed in filthy garments as he stood before the angel.` | `Now Joshua stood before the angel clad in fouled garments.` | De-echo ESV `clothed with filthy garments`; vivid `צוֹאִים` |
| `3:4` | `OLV` | `And the angel spoke to those standing before him, saying, “Remove the filthy garments from him.” Then he said to Joshua, “See, I have taken your iniquity away from you, and I will clothe you with festal robes.”` | `And the angel addressed those standing before him: “Strip the fouled garments from him.” Then he told Joshua, “See, I have swept your iniquity away from you, and I will array you in festal robes.”` | De-echo ESV; harmonize `fouled`; vivid `הֶעֱבַרְתִּי` |
| `3:5` | `OLV` | `Then I said, “Let them place a clean turban upon his head.” So they placed the clean turban upon his head and clothed him with garments, while the angel of Yahweh stood by.` | `Then I spoke up: “Have them set a clean turban on his head.” So they set the clean turban on his head and arrayed him in new garments, while the angel of Yahweh remained standing nearby.` | De-echo near-verbatim ESV |
| `3:7` | `OLV` | `If you walk in my ways and if you keep my charge, then you will govern my house and you will also guard my courts, and I will grant you right of access among these who stand here.` | `If you walk in my ways and faithfully guard my trust, then you will preside over my house and watch over my courts, and I will grant you free passage among these attendants standing here.` | De-echo ESV `keep my charge ... right of access` |
| `3:8` | `OLV` | `Hear now, O Joshua the high priest, you and your companions sitting before you, for they are men who serve as a sign: look, I am bringing my servant Branch.` | `Listen now, Joshua the high priest—you and your fellow priests seated before you, for these are men marked as a portent: look, I am bringing forth my servant Branch.` | De-echo near-verbatim ESV; keep `Branch` lock |
| `3:9` | `OLV` | `For look at the stone that I have set before Joshua: upon a single stone are seven eyes. Look, I will engrave its inscription, declares Yahweh of Hosts, and I will remove the iniquity of that land in a single day.` | `See the stone I have placed before Joshua—one stone set with seven eyes! Look, I myself will carve its engraving, declares Yahweh of Hosts, and I will wipe away that land’s iniquity in a single day.` | De-echo ESV; preserve `that land` & `iniquity` motif |
| `3:10` | `OLV` | `On that day, declares Yahweh of Hosts, each of you will invite his neighbor under the vine and under the fig tree.”` | `On that day—declares Yahweh of Hosts—each of you will call his neighbor to sit beneath a vine and beneath a fig tree.”` | De-echo ESV; exact `תִּקְרְאוּ` & indefinite `גֶּפֶן`/`תְּאֵנָה` |

### Chapter 4 (`ch_04.json` — `5` edits across `4` verses; `4:2` Pass 2A intact)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `4:1` | `OLV` | `returned and woke me, like a man who is awakened from his sleep.` | `returned and roused me, as a man is roused from sleep.` | De-echo ESV; match repeated Hebrew root `עוּר` |
| `4:7` | `OLV` | `‘Who are you, O great mountain? Before Zerubbabel you will become a level plain! And he will bring forth the topstone amid shouts of “Favor, favor to it!”’”` | `‘Who are you, great mountain? Before Zerubbabel you will turn into a flat plain! And he will bring out the topstone to shouts of “Favor, favor upon it!”’”` | De-echo ESV; drop `O`; keep `topstone` & `Favor` |
| `4:10` | `OLV` | `which range across the whole earth.”` | `roving back and forth across all the earth.”` | De-echo ESV `range through the whole earth`; match Polel `מְשׁוֹטְטִים` |
| `4:10` | `ODV` | `Who dares look down on this day of small beginnings?` | `Who dares look down on this day of small things?` | De-echo NLT `small beginnings` |
| `4:12` | `OLV` | `beside the two golden pipes that pour out the golden oil from themselves?”` | `beside the two golden channels that empty out the golden oil from themselves?”` | De-echo ESV `golden pipes ... poured out`; exact `הַמְרִיקִים` |

### Chapter 5 (`ch_05.json` — `3` edits across `3` verses)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `5:2` | `OLV` | `“I see a flying scroll; its length is twenty cubits and its width is ten cubits.”` | `“I see a flying scroll, twenty cubits long and ten cubits wide.”` | Natural literary phrasing; break ESV cadence |
| `5:4` | `OLV` | `and consume it, both its timbers and its stones.’”` | `and consume it—its timbers and its stones alike.’”` | De-echo ESV `both its timber and its stones` |
| `5:9` | `OLV` | `between earth and sky.` | `between earth and the heavens.` | Harmonize `שָׁמַיִם` with `OAV` and `6:5` |

### Chapter 6 (`ch_06.json` — `5` edits across `4` verses)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `6:1` | `OLV` | `and the mountains were mountains of bronze.` | `and the mountains were made of bronze.` | De-echo ESV verbatim repetition |
| `6:12` | `OLV` | `Look, a man whose name is Branch! From his place he will branch out, and he will build the temple of Yahweh.` | `Look—a man named Branch! From beneath himself he will branch forth, and he will build the temple of Yahweh.` | De-echo ESV; preserve `צֶמַח`/`יִצְמָח` pun & `מִתַּחְתָּיו` |
| `6:12` | `ODV` | `Here is the man whose name is Branch.` | `Look—here stands the man named Branch.` | De-echo NIV `Here is the man whose name is the Branch` |
| `6:13` | `OLV` | `Yes, it is he who will build the temple of Yahweh; he will bear royal majesty and sit and rule upon his throne. And there will be a priest by his throne, and a counsel of peace will exist between the two of them.’` | `Indeed, he himself will build the temple of Yahweh; he will bear royal majesty, sitting to rule upon his throne. A priest will stand beside his throne, and peaceful counsel will stand between the two of them.’` | De-echo near-verbatim ESV |
| `6:15` | `OLV` | `Those who are far off will come and help build the temple of Yahweh, and you will know that Yahweh of Hosts has sent me to you. And this will come to pass if you diligently obey the voice of Yahweh your God.”` | `Those from afar will come and build within the temple of Yahweh, and then you will know that Yahweh of Hosts has sent me to you. All this will happen if you earnestly heed the voice of Yahweh your God.”` | Eliminate 100% verbatim ESV; capture inf. abs. `שָׁמוֹעַ תִּשְׁמְעוּן` |

### Chapter 7 (`ch_07.json` — `8` edits across `7` verses; `7:2` Pass 2A intact)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `7:5` | `OLV` | `for these seventy years, was it really for me that you fasted?` | `throughout these seventy years, was it truly for me—even for me—that you fasted?` | De-echo ESV; restore emphatic `אָנִי` |
| `7:7` | `OLV` | `through the former prophets` | `through the earlier prophets` | Harmonize `הַנְּבִיאִים הָרִאשֹׁנִים` with `1:4` & `7:12` |
| `7:10` | `OLV` | `Do not oppress the widow or the orphan, the sojourner or the poor, and let none of you devise evil in your hearts against his brother.’` | `Do not exploit the widow or the orphan, the sojourner or the poor; and let no one plot evil in his heart against his brother.’` | De-echo ESV; match `8:17` `plot evil in his heart` |
| `7:11` | `OLV` | `Yet they refused to pay attention; they turned a stubborn shoulder and stopped their ears so that they would not hear.` | `Yet they refused to listen; they presented a rebellious shoulder and dulled their ears against hearing.` | Eliminate near-verbatim ESV triple clause; exact `הִכְבִּידוּ` |
| `7:11` | `ODV` | `They shrugged their shoulders in stubborn defiance` | `They pulled their shoulders back in stubborn defiance` | Closer to rebellious ox-yoke metaphor |
| `7:12` | `OLV` | `They made their hearts as hard as adamant so as not to hear the instruction and the words that Yahweh of Hosts had sent by his Spirit through the former prophets. Therefore great wrath came from Yahweh of Hosts.` | `They hardened their hearts like adamant stone, refusing to hear the instruction and the words that Yahweh of Hosts dispatched by his Spirit through the earlier prophets. So great wrath came from Yahweh of Hosts.` | De-echo ESV; harmonize `earlier prophets` |
| `7:13` | `OLV` | `they would not listen, so they called and I would not listen,` | `they did not listen, so they called and I did not listen,` | Exact Qal perfect negation (not modal `would`) |
| `7:14` | `OLV` | `I scattered them with a whirlwind among all the nations that they had not known. Thus the land was left desolate behind them, so that no one went to and fro; and they turned a pleasant land into a desolation.”` | `I stormed them away among all the nations they had never known. Behind them the land fell desolate, empty of anyone passing through or returning; thus they turned a land of delight into a desolation.”` | De-echo ESV; vivid `וְאֵסָעֲרֵם`, `מֵעֹבֵר וּמִשָּׁב`, `אֶרֶץ־חֶמְדָּה` |

### Chapter 8 (`ch_08.json` — `12` edits across `12` verses; `8:16/20/22` Pass 2A intact)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `8:3` | `OLV` | `“I have returned to Zion and will dwell in the midst of Jerusalem; Jerusalem will be called the City of Faithfulness, and the mountain of Yahweh of Hosts will be called the Holy Mountain.”` | `“I have returned to Zion, and I will dwell at the heart of Jerusalem; Jerusalem will be named the City of Faithfulness, and the mount of Yahweh of Hosts, the Mountain of Holiness.”` | De-echo ESV; parallel `of`-genitives |
| `8:4` | `OLV` | `“Old men and old women will once again sit in the public squares of Jerusalem, each with a staff in hand because of great age.` | `“Aged men and aged women will once again sit in Jerusalem’s open squares, each gripping a walking staff from fullness of days.` | De-echo ESV; vivid `מֵרֹב יָמִים` |
| `8:5` | `OLV` | `And the squares of the city will be filled with boys and girls playing in its squares.”` | `And the city’s squares will teem with boys and girls laughing and playing in her squares.”` | De-echo ESV; unify `her`; vivid `שָׂחַק` |
| `8:6` | `OLV` | `“Even if this seems too marvelous in the eyes of the remnant of this people in those days, should it also be too marvelous in my eyes?”` | `“Though this looks too wondrous in the eyes of the remnant of this people in those days, will it also be too wondrous in my eyes?”` | De-echo ESV `marvelous`; preserve doubled `יִפָּלֵא` |
| `8:8` | `OLV` | `I will bring them back to dwell in the midst of Jerusalem;` | `I will lead them home to settle in Jerusalem;` | De-echo ESV; glossary `settle` (`שָׁכַן`) |
| `8:9` | `OLV` | `you who in these days are hearing these words from the mouth of the prophets who spoke on the day the foundation of the house of Yahweh of Hosts was laid, that the temple might be rebuilt.` | `you who hear these words in these days from the lips of the prophets—the prophets who spoke on the day the foundation of the house of Yahweh of Hosts was laid so the temple might be rebuilt.` | De-echo ESV; keep exact `on the day` |
| `8:10` | `OLV` | `For before those days there were no wages for man and no wages for beast; neither was there any peace from the foe for the one who went out or came in, for I set everyone against his neighbor.` | `For before those days no wages existed for humankind, nor any hire for livestock; whoever went out or came in found no peace from the adversary, for I turned every person loose against his neighbor.` | De-echo ESV; vivid Piel `וַאֲשַׁלַּח` |
| `8:12` | `OLV` | `For there will be a sowing of peace: the vine will yield its fruit, the land will yield its produce, and the heavens will give their dew. And I will cause the remnant of this people to possess all these things.` | `For peaceful sowing is coming: the vine will bear its fruit, the land will offer its harvest, and the heavens will shed their dew; and I will grant all these things as an inheritance to the remnant of this people.` | Eliminate near-verbatim ESV; exact `וְהִנְחַלְתִּי` |
| `8:16` | `OLV` | `These are the things that you are to do: speak truth, each of you to his neighbor; render true and peace-making justice in your gates;` | `These are the things you must do: speak truth, each with his neighbor; judge with truth and justice that fosters peace in your gates;` | De-echo ESV; match MT `אֶת` & Eph 4:25 `μετά` |
| `8:17` | `OLV` | `and let none of you devise evil in your hearts against his neighbor, and do not love a false oath—for all these are things that I hate,”` | `and let no one plot evil in his heart against his neighbor, and never love a false oath—for I hate every one of these,”` | De-echo ESV; harmonize `7:10` `plot evil in his heart` |
| `8:19` | `OLV` | `will become seasons of joy and gladness and cheerful appointed festivals for the house of Judah. Therefore love truth and peace!”` | `will become occasions of gladness and joy and good appointed festivals for the house of Judah. So love truth and peace!”` | Eliminate ESV; **restore MT order** (`שָׂשׂוֹן` then `שִׂמְחָה` then `טוֹבִים`) |
| `8:21` | `OLV` | `The inhabitants of one city will go to another, saying, ‘Let us eagerly go to entreat the favor of Yahweh and to seek Yahweh of Hosts! I myself am going as well.’` | `The residents of one city will walk to another and say, ‘Come, let us surely go to entreat the favor of Yahweh and to seek Yahweh of Hosts! I too will go.’` | De-echo ESV; retain `entreat the favor of Yahweh` motif |

---

## 5. Automated Post-Edit Verification Results

- **`export_bible.audit_ot_chapter("ZEC", ch, src, tr)` (`ch = 1..8`):**
  - `ZEC ch_01`: `([], [])` · `auditor_model=''`
  - `ZEC ch_02`: `([], [])` · `auditor_model=''`
  - `ZEC ch_03`: `([], [])` · `auditor_model=''`
  - `ZEC ch_04`: `([], [])` · `auditor_model=''`
  - `ZEC ch_05`: `([], [])` · `auditor_model=''`
  - `ZEC ch_06`: `([], [])` · `auditor_model=''`
  - `ZEC ch_07`: `([], [])` · `auditor_model=''`
  - `ZEC ch_08`: `([], [])` · `auditor_model=''`
- **`verify_minor_prophets.verify_book("ZEC")` (`ZEC 1–8` range):**
  - **`0` warnings**
  - **`0` info notices**
  - **`0` non-auditor issues** (only the 8 expected `ZEC 1..8: missing auditor_model` notices; `auditor_model` intentionally left blank for Pass 3)
  - Full-book checks verified: `H3068=132`, `H3069=1`, `H3050=0`, `OAV=133`, `OLV=133`, `ODV=133`, `K/Q=6/6`.
