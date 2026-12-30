# Pass 2B Audit Report — Jeremiah (`JER`) 29–32

- **Scope:** `json/ot/JER/ch_29.json` – `ch_32.json` (`4` chapters, `140` verses, `2,247` WLC tokens)
- **Pass Focus:** Literary Craft, Clean-Room De-Echoing, Poetic Parallelism, Tier Differentiation, Leitmotif Consistency & Typography Hygiene
- **Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`, and prior Pass 2A report (`OT_JER_29_32_pass2a.md`)
- **`auditor_model`:** Preserved as `""` on all 4 chapters (Pass 3 stamps it).

---

## 1. Pass 2A Locks & Quantitative Parity Confirmed Intact

| Metric | Verified Value | Status |
|---|---:|---|
| Chapters / Verses | `4` ch / `140` vv | Exact (`29`: `32`, `30`: `24`, `31`: `40`, `32`: `44`) |
| Poetry / Prose | `42` poetry / `98` prose | Exact (`29`: `0/32`, `30`: `18/6`, `31`: `24/16`, `32`: `0/44`) |
| `\n` line-break parity | `140 / 140` vv | Exact across `OAV`, `OLV`, `ODV` (`0` mismatches) |
| Divine Name (`H3068` + `H3069`) | `94 / 94 / 94` | `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`), `0` all-caps `LORD` |
| `H136+H3069` compounds (`32:17, 25`) | `2 / 2 / 2` | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` |
| `H6635` (`צְבָאוֹת`) | `11 / 11 / 11` | `YHWH of hosts` / `Yahweh of hosts` / `Yahweh of armies` |
| `auditor_model` | `""` on `4 / 4` ch | Untouched |
| Pass 2A surgical edits | `4 / 4` intact | `30:8 OLV` `break his yoke from off your neck`; `31:34` `exegetical_note` (`v. 12 SR-GNT: Ὅτι ἵλεως…`); `32:23` `exegetical_note` (`קָרָא II H7122, by-form of קָרָה H7136`); `32:41` `exegetical_note` (`טוֹב I H2895…`) |

---

## 2. Hygiene, Typography & Tier-Differentiation Sweep

- **Quotes:** `0` straight ASCII quotes (`'`/`"`), `0` unbalanced double or single curly quotes at chapter level across all `3` tiers and `4` chapters.
- **Brackets & archaicisms in `OLV`/`ODV`:** `0` single `[...]`, `0` contractions, `0` banned archaicisms (`behold`, `shall`, `thee`/`thou`, `unto`, `lo`, etc.).
- **Clean-room formatting:** `0` doubled words, `0` double spaces, `0` stray markdown (`*`/`_`/`->`), `0` non-NFC characters, `0` bare Greek OXIA code points, `0` stray `.` after `;`/`·`.
- **Tier differentiation:** `0` identical `OAV`/`OLV`, `OLV`/`ODV`, or `OAV`/`ODV` pairs (resolved identical `OLV`/`ODV` at **`29:13`** and **`32:38`**).
- **Leitmotif & glossary locks:** Verified across all `140` verses (`נְאֻם־יְהוָה` → `declaration of YHWH` / `declares Yahweh`; `כֹּה אָמַר יְהוָה` → `Thus says YHWH` / `Thus says Yahweh` / `This is what Yahweh says`; `בְּרִית חֲדָשָׁה` → `new covenant`; `בְּרִית עוֹלָם` → `everlasting covenant`; `שׁוּב שְׁבוּת` → `turn-back [the] captivity` / `restore [their/your] fortunes`; `בָּרָא` → `create`; `עָשָׂה` → `make`; `כָּלָה` → `complete end`; `חֶסֶד` → `steadfast love`).

*(Note on `31:3`: `OAV` retains MT `לִי` `to me`, while `OLV` `to him` and `ODV` `to them` follow the explicit speaker-smoothing note in `31:3` `exegetical_note` reflecting Swete `Jer.38:3`.)*

---

## 3. Itemized Surgical Edits Applied (`76` Edits across `4` Files)

Pass 1 retained significant verbatim modern commercial English (`ESV`/`NIV`) stretches in `OLV` (and a few in `ODV`), especially across the **Book of Consolation** (`30:7–24`, `31:2–37`), the **Exile Letter** (`29:5–18`), and **Jeremiah’s Prayer & Restoration Oracle** (`32:14–42`). All **`76`** edits break verbatim 4+ word commercial echoes while sharpening poetic cadence, Hebrew lexical fidelity, and tier separation—without altering any Pass 2A edit or any `exegetical_note`.

### `ch_29.json` (`10` Edits)
| Ref | Tier | Key Change (Echo Broken / Differentiation) |
|---|---|---|
| `29:5` | `OLV` | `settle down … eat their fruit` → `dwell in them … taste their yield` |
| `29:7` | `OLV` | `Seek the welfare … for in its welfare you will find your own welfare` → `Pursue the peace … because its peace will be your peace` |
| `29:10` | `OLV` | `seventy years are completed … fulfill my good promise` → `seventy years have run their course … keep my good word toward you` |
| `29:11` | `OLV` | `have in mind … plans for your welfare … to give you a future and a hope` → `am shaping … plans meant for welfare … granting you a future and a hope` |
| `29:11` | `ODV` | `For I know the plans I have for you` (verbatim NIV/CSB) → `For I myself know the plans I am forming for you … plans for peace and well-being, not disaster—to bring you a hopeful future.` |
| `29:12` | `OLV` | `call upon me and come and pray to me, and I will listen` → `call on me, approaching me in prayer, and I will hear you` |
| `29:13` | `OLV` | Identical to `ODV` + verbatim ESV/NIV → `You will seek me and discover me, when you inquire after me with your whole heart.` |
| `29:13` | `ODV` | Identical to `OLV` + verbatim ESV/NIV → `When you look for me wholeheartedly and pursue me, you will certainly find me.` |
| `29:14` | `OLV` | `let myself be found … gather you from all the nations` → `be found by you … gathering you out of every nation and every region where I drove you` |
| `29:18` | `OLV` | `a curse, a terror, a hissing, and a reproach` → `a curse, a desolation, a hissing, and a disgrace` (`שַׁמָּה`) |

### `ch_30.json` (`15` Edits)
| Ref | Tier | Key Change (Echo Broken / Fidelity) |
|---|---|---|
| `30:3` | `OLV` | `bring them back to the land that I gave … take possession of it` → `return them to the land I granted … inherit it` |
| `30:7` | `OLV` | `How awful is that day! … time of distress for Jacob, yet out of it he will be saved` → `So great is that day / that none can compare with it! / It is a season of anguish for Jacob, / yet from it he will be rescued.` (`גָדוֹל`) |
| `30:10` | `OLV` | `Jacob will return and have quiet and ease, and no one will make him afraid` → `Jacob will return to stillness and rest, / with no one left to startle him.` |
| `30:11` | `OLV` | `discipline you in just measure, yet I will by no means leave you unpunished` → `chasten you with measured justice, / yet I will never declare you guiltless` (retains glossary `complete end`) |
| `30:12` | `OLV` | `Your hurt is incurable, and your wound is grievous` → `Your fracture is past all cure, / your wound is gravely sore.` |
| `30:13` | `OLV` | `uphold your cause, no remedy for your sore` → `pleads your legal cause, / no remedy dresses your wound; / no healing cure / remains for you.` |
| `30:14` | `OLV` | `All your lovers have forgotten you … blow of an enemy … merciless foe` → `Every lover has abandoned you to oblivion … struck you as an enemy strikes, / with the chastisement of one without pity` |
| `30:15` | `OLV` | `Why do you cry out over your hurt? Your pain is incurable` → `Why do you lament over your fracture? / Your torment resists every cure.` |
| `30:16` | `OLV` | `all who devour you … plunder … despoil … spoil` → `every devourer … raided … every pillager … surrender as pillage` |
| `30:17` | `OLV` | `restore health to you, and I will heal your wounds` → `make new flesh grow over you, / and bind your wounds to health` (`אַעֲלֶה אֲרֻכָה`) |
| `30:18` | `OLV` | `rebuilt upon its mound … citadel will stand in its rightful place` → `rise again atop its ruin-mound, / and the citadel will sit upon its ordained ground.` |
| `30:19` | `OLV` | `songs of thanksgiving … sound of those who celebrate … brought low` → `voices of gratitude / and the clamor of joyful revelers … dwindle … diminished` |
| `30:20` | `OLV` | `days of old … congregation … punish all who oppress them` → `ancient days … assembly … call to account every oppressor of his` |
| `30:21` | `OLV` | `Their prince will be one of their own … ruler will arise from their midst` → `His noble leader will come from among his own, / his sovereign will step forth from his midst` |
| `30:24` | `OLV` | `fierce anger … carried out and fulfilled the purposes of his heart` → `blazing wrath … subside … executes and accomplishes the designs of his heart` |

### `ch_31.json` (`32` Edits)
| Ref | Tier | Key Change (Echo Broken / Fidelity) |
|---|---|---|
| `31:2` | `OLV` | `people who survived the sword found favor in the wilderness` → `people spared from the blade / received favor across the wilderness, / as Israel walked toward his rest.` |
| `31:3` | `OLV` | `With an everlasting love … continued my steadfast love` → `With an undying love I have loved you; / therefore I have drawn you in steadfast love.` |
| `31:3` | `ODV` | `I have loved you with an everlasting love` → `My love for you endures forever; / that is why I keep drawing you close with unfailing love.` |
| `31:4` | `OLV` | `Again I will build you … take up your tambourines` → `Once more I will build you up, and rebuilt you will stand … deck yourself with timbrels` |
| `31:5` | `OLV` | `plant vineyards on the hills of Samaria; the planters will plant` → `lay out vineyards / along Samaria’s heights; / those who plant them / will gather and enjoy their yield.` |
| `31:6` | `OLV` | `day when watchmen call in the hill country of Ephraim` → `day waits when sentinels will cry aloud / across Ephraim’s highlands` |
| `31:7` | `OLV` | `Sing aloud with gladness … chief of the nations` → `Burst into glad song … crest of the nations … Deliver your people, Yahweh` |
| `31:8` | `OLV` | `bringing them from the land of the north … farthest parts of the earth` → `lead them home from the northern land / and assemble them from earth’s remotest edges` |
| `31:9` | `OLV` | `With weeping they will come … beside streams of water … straight path` → `Tears will mark their homecoming … by flowing brooks along a level road free of stumbling` |
| `31:10` | `OLV` | `Hear the word … distant coastlands … watch over him` → `Listen, O nations, to Yahweh’s word … far sea-coasts … One who dispersed Israel will draw him back` |
| `31:11` | `OLV` | `ransomed Jacob and redeemed him from hands too strong` → `paid Jacob’s ransom, / buying him free from the grasp of a mightier foe.` |
| `31:12` | `OLV` | `sing aloud on the height of Zion … well-watered garden` → `ascend Zion’s ridge with ringing song, / beaming at the bounty of Yahweh … irrigated garden` |
| `31:13` | `OLV` | `young women will rejoice … turn their mourning into joy` → `maidens will whirl gladly … transform their lament into exultation` |
| `31:14` | `OLV` | `feast the priests with abundance … satisfied with my goodness` → `drench the priests’ appetite with choice plenty … drink their fill of my bounty` |
| `31:15` | `OLV` | `A voice is heard in Ramah, lamentation and bitter weeping` → `Out of Ramah a cry resounds— / wailing and weeping most bitter. / Rachel mourns aloud over her children; / she will not accept comfort … for they are gone.` |
| `31:15` | `ODV` | `Rachel is weeping for her children; she refuses to be comforted` → `A cry rings out from Ramah— / bitter sobbing and wrenching grief! / Rachel weeps aloud for her children; / no comfort can reach her, because they are gone.` |
| `31:16` | `OLV` | `Keep your voice from weeping and your eyes from tears` → `Restrain your voice from crying / and hold your eyes back from tears, / for your labor has its reward` |
| `31:17` | `OLV` | `There is hope for your future … return to their own country` → `Hope awaits your coming days … come home to their own border.` |
| `31:18` | `OLV` | `surely heard Ephraim grieving … untrained calf … may be restored` → `plainly heard Ephraim rocking in grief … young bull never broken to the yoke. / Turn me back so I may return` |
| `31:19` | `OLV` | `after I had turned away, I repented … struck my thigh in grief` → `After my straying, sorrow turned my heart; / once insight broke upon me, I beat my thigh` |
| `31:20` | `OLV` | `dear son … darling child … heart yearns for him` → `treasured son … child of my delight … For every time I speak against him, I carry him still in remembrance! / My inmost heart aches for him` (`מִדֵּי דַבְּרִי בּוֹ`) |
| `31:21` | `OLV` | `Set up road markers … make yourself guideposts … Consider well` → `Plant cairns along your route; / raise signposts to mark your track! / Fix your mind on the open highway` |
| `31:22` | `OLV` | `waver, O faithless daughter … created a new thing on the earth` → `drift back and forth, / O wayward daughter? / For Yahweh has created something new upon the earth: / a woman surrounds a man.` (retains glossary `create` + crisp ambiguity) |
| `31:25` | `OLV` | `satisfy the weary soul, and every languishing soul I will replenish` → `refresh the weary soul, and every drooping soul I fill with strength.` |
| `31:28` | `OLV` | `watched over them to pluck up and break down … build and to plant` → `kept watch over them to uproot and tear down, to pull apart, ruin, and bring harm … build up and plant` |
| `31:32` | `OLV` | `not like the covenant that I made … took them by the hand` → `unlike the covenant I forged … clasped their hand to bring them forth from the land of Egypt—a covenant they themselves shattered` |
| `31:33` | `OLV` | `put my law within them, and I will write it on their hearts` → `seal with the house of Israel … place my law within their inmost being and inscribe it upon their hearts` |
| `31:34` | `OLV` | `from the least of them to the greatest … remember their sin no more` → `from smallest to greatest … because I will pardon their guilt, and their sin I will call to mind no more.` |
| `31:35` | `OLV` | `gives the sun for light by day … fixed order … waves roar` → `appoints the sun as daylight, / and the set decrees of moon and stars for light at night, / who rouses the sea until its surges thunder` |
| `31:36` | `OLV` | `fixed order departs … cease from being a nation before me forever` → `these decrees vanish from my sight … cease to endure as a nation before me for all time.` |
| `31:37` | `OLV` | `heavens above can be measured … cast off all the offspring` → `heights of heaven above could be measured, / and earth’s foundations beneath could be sounded out, / would I cast aside all Israel’s descendants because of all they have done` (`עַל־כָּל־אֲשֶׁר עָשׂוּ`) |
| `31:40` | `OLV` | `entire valley of dead bodies … as far as the Wadi Kidron` → `all the valley of corpses and ashes, with every terraced field extending to the Kidron Wadi … set apart as holy to Yahweh` |

### `ch_32.json` (`19` Edits)
| Ref | Tier | Key Change (Echo Broken / Fidelity) |
|---|---|---|
| `32:4` | `OLV` | `escape from the hand … face to face and see him eye to eye` → `slip from Chaldean grasp … speaking mouth to mouth and looking him squarely in the eye` |
| `32:7` | `OLV` | `Buy my field … right of redemption by purchase belongs to you` → `Purchase my field … kinsman’s right to redeem and buy it rests with you` |
| `32:14` | `OLV` | `sealed deed of purchase and this open deed … earthenware jar … last a long time` → `sealed deed of sale alongside this open copy … clay jar so they may endure for many years` |
| `32:15` | `OLV` | `Houses and fields and vineyards will again be bought in this land` → `Once more, houses, fields, and vineyards will be purchased in this land.` |
| `32:17` | `OLV` | `great power and by your outstretched arm; nothing is too hard for you` → `great might and extended arm; nothing lies beyond your power.` (keeps `Lord Yahweh` & `made`) |
| `32:18` | `OLV` | `show steadfast love … repay the guilt of fathers` → `extend steadfast love … yet return the guilt of ancestors upon the lap of their children after them` |
| `32:19` | `OLV` | `great in counsel and mighty in deed … reward every person` → `vast in counsel and abundant in mighty acts … rendering to each person according to his conduct and the fruit of his doings` |
| `32:20` | `OLV` | `performed signs and wonders … made a name for yourself` → `wrought signs and wonders in Egypt’s land—continuing even now … forging for yourself a name` |
| `32:27` | `OLV` | `the God of all flesh. Is anything too hard for me?` → `God over all flesh. Is any deed beyond my reach?` |
| `32:30` | `OLV` | `done nothing but evil … nothing but provoke me to anger` → `practiced only evil … done only what provokes me to anger through what their own hands crafted` (`אַךְ`) |
| `32:33` | `OLV` | `turned their backs to me … taught them persistently` → `gave me the back of their necks rather than their faces … instructed them tirelessly, morning after morning` |
| `32:35` | `OLV` | `high places of Baal … pass through the fire to Molech` → `erected shrines to Baal … sending their sons and daughters through the fire for Molech` |
| `32:37` | `OLV` | `gather them from all the lands … let them dwell in safety` → `gathering them back from every country … settle them again in this place to live securely` |
| `32:38` | `OLV` | Identical to `ODV` → `They will be my people, and I myself will be their God.` (`וַאֲנִי`) |
| `32:38` | `ODV` | Identical to `OLV` → `They will belong to me as my people, and I will be their God.` |
| `32:39` | `OLV` | `singleness of heart … for their own good and for the good of their children` → `single heart and a single path, to revere me all their days—bringing lasting good to them and to the children who follow them` |
| `32:40` | `OLV` | Double `turn away` + verbatim ESV → `seal an everlasting covenant with them: I will never draw back from doing them good, and I will place reverence for me within their hearts so that they never turn aside from me.` (`אָשׁוּב` vs. `סוּר`) |
| `32:41` | `OLV` | `rejoice in doing them good, and I will faithfully plant them` → `take delight in bringing them good, and in faithfulness I will plant them in this land with my whole heart and my whole soul.` |
| `32:42` | `OLV` | `Just as I have brought all this great calamity … good that I promise` → `As surely as I poured all this immense disaster over this people, so surely will I bring upon them every good thing I speak concerning them.` |

---

## 4. Post-Edit Verification Output

- **Custom Pass 2B Hygiene & Lock Sweep (`verify_2b.py`):**
  - `TOTAL: vv=140, poetry=42, prose=98`
  - `Divine Name counts: {'analytical': 94, 'literary': 94, 'dynamic': 94}`
  - `H136+H3069 compounds: {'analytical': 2, 'literary': 2, 'dynamic': 2}`
  - `H6635 hosts/armies: {'analytical': 11, 'literary': 11, 'dynamic': 11}`
  - **`Errors (0)`** (`0` quote errors, `0` ASCII quotes, `0` banned archaicisms, `0` contractions, `0` `[...]` in `OLV`/`ODV`, `0` doubled words, `0` bare OXIA, `0` non-NFC, `0` identical tiers, `4/4` Pass 2A edits intact)
- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (`ch 29..32`):**
  - `ch_29`: `([], [])` (`0` errors, `0` warnings)
  - `ch_30`: `([], [])` (`0` errors, `0` warnings)
  - `ch_31`: `([], [])` (`0` errors, `0` warnings)
  - `ch_32`: `([], [])` (`0` errors, `0` warnings)
- **`verify_major_prophets.verify_book("JER")` filtered to `ch 29..32`:**
  - `issues (4/26)`: strictly the 4 expected `missing auditor_model` notices (`JER 29`–`JER 32`)
  - `warnings (0/0)`
  - `info (0/0)`
