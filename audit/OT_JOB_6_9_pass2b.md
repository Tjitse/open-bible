# Pass 2B Literary & Clean-Room Audit Report — Job (`JOB`) Chapters 6–9

- **Scope:** `JOB 6–9` (`4` chapters, `108` verses: `3` prose intros + `105` poetic verses, `817` WLC tokens)
- **Status:** **PASS — `auditor_model` intentionally left `""` for Pass 3**
- **Governance:** `CHARTER.md` v2.0, `brief_JOB.md`, `glossary_wisdom.json` (clean-room MT/WLC, Swete `LXX-B`, BDB/Strong’s, verified DJD DSS bounds)
- **Files Edited:** `translations/ot/JOB/ch_06.json` (`14` edits), `ch_07.json` (`19` edits), `ch_08.json` (`18` edits), `ch_09.json` (`30` edits) — **`81` total surgical `OLV` clean-room / poetic edits**

---

## 1. Automated Gate Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 6..9)` | **All `([], [])`** (`0` issues, `0` warnings) |
| `verify_wisdom.verify_range("JOB", range(6, 10))` | **`0` warnings, `0` non-auditor issues** (`4` expected `missing auditor_model` notices; `auditor_model == ""` preserved) |
| Prose / Poetry & `\n` Parity | **`3` prose** (`6:1, 8:1, 9:1`, `0` `\n`), **`105` poetic** (exact `OAV`/`OLV`/`ODV` line parity) |
| Word Ratios (`[0.85, 4.20]`) | Min **`1.00`** (`6:1` `ODV`, `3/3`) • Max **`3.75`** (`9:19` `ODV`, `30/8`) |
| 4-Token Poetic Watch (`7:14, 7:18`) | `7:14`: `3.00 / 2.75 / 3.00` • `7:18`: `2.25 / 2.50 / 3.00` (all `<= 4.20`) |
| Divine Names (`H3068=0, H3069=0, H3050=0`) | **`0` `YHWH`/`Yahweh`/`LORD`** in all main tiers (`7` contextual `Yahweh` cross-refs in `exegetical_note` only: `8:4, 7, 20; 9:3, 9, 17, 19`) |
| Hard Locks & K/Q Registry | **`7:9` `Sheol`** (3/3 tiers) • **`7/7` K/Q notes** (`6:2, 21, 29; 7:1, 5; 9:13, 30`) • **`9:13` `Rahab`** (3/3 tiers) |
| Typography & Hygiene | `0` ASCII quotes, `100%` balanced curly quotes, `0` stray `*`/`_`, `0` `behold`, `0` `shall`/contractions/archaisms/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` internal meta-language |

### Preserved Pass 2A Fixes
- `6:29` `my righteousness` (`OAV`/`OLV`) — preserved
- `7:1` `3ms` *his* (all 3 tiers) — preserved
- `7:17–18` `3ms` *him* (all 3 tiers) — preserved
- `7:20` `what do I do` (`OAV`/`OLV`; `ODV` keeps present-tense `what harm does that do to you`) — preserved
- `8:2` `7× in Job` (in `exegetical_note`) — preserved
- `8:4` `sinned ... delivered` (`OLV`) — preserved
- `6:1, 8:1, 9:1` speaker intros kept consistent with `3:2` and `4:1` (`Then [X] answered and said:` / `Then [X] replied:`)

---

## 2. Itemized Surgical Edits (`81` `OLV` Refinements)

All edits targeted KJV/ESV/NIV/BSB echoes in `OLV`, sharpened Joban imagery and parallelism, tightened MT fidelity (e.g., `6:21` removing LXX-influenced *“to me”*), and aligned `9:10` to echo our own `5:9`. `OAV`, `ODV`, and `exegetical_note` required zero edits.

### Chapter 6 (`14` edits)
| Ref | Change Rationale & Updated `OLV` |
|---|---|
| `6:2` | De-echo ESV (*“laid in the balances”*); literal to `יִשְׂאוּ־יָחַד`: *If only my vexation were truly weighed, / and my calamity lifted onto the scales together!* |
| `6:3` | De-echo ESV (*“therefore my words have been rash”*): *For then it would outweigh the sand of the seas; / that is why my words have been wild.* |
| `6:4` | De-echo ESV/NRSV (*“terrors of God are arrayed against me”*): *For the arrows of the Almighty are lodged in me, / and my spirit drinks their venom; / the terrors of God marshal against me.* |
| `6:5` | De-echo ESV: *Does a wild donkey bray over tender grass, / or does an ox low beside its fodder?* |
| `6:7` | De-echo ESV: *My appetite recoils from touching them; / they are like revolting food to me.* |
| `6:9` | Break verbatim ESV: *that God would consent to crush me, / unleash his hand and cut me off!* |
| `6:10` | Break close ESV; literal `כִּחַדְתִּי`: *Then that would still be my consolation; / I would exult despite unsparing anguish, / for I have not suppressed the words of the Holy One.* |
| `6:11` | Break verbatim ESV: *What strength is left me, that I should wait? / What end awaits me, that I should endure?* |
| `6:12` | De-echo ESV: *Is mine the fortitude of stone, / or is my flesh forged of bronze?* |
| `6:17` | De-echo ESV; vivid `נִדְעֲכוּ`: *yet when scorched they dwindle away; / under the heat they are snuffed from their place.* |
| `6:18` | Break near-verbatim ESV: *Caravans bend away from their beaten road; / they climb into the barren waste and perish.* |
| `6:21` | **MT Qere precision:** drop *“to me”* (reflects LXX `λִי`, not Qere `לוֹ`); tighten `חֲתַת`: *For now you have become just like it; / you witness terror and recoil in fear.* |
| `6:24` | Drop KJV *“hold my peace”* & verbatim ESV line 2: *Instruct me, and I will keep silent; / make clear to me where I have gone astray.* |
| `6:27` | De-echo ESV: *You would even cast lots for an orphan, / and trade away your own companion!* |

### Chapter 7 (`19` edits)
| Ref | Change Rationale & Updated `OLV` |
|---|---|
| `7:1` | De-echo ESV; keep `3ms` *his*: *Does not a mortal serve hard duty on earth, / with his days measured like a hired worker’s?* |
| `7:2` | De-echo ESV: *Like a slave who gasps for evening shade, / like a hired worker awaiting his wages,* |
| `7:3` | Break near-verbatim ESV; literal `הָנְחַלְתִּי`/`מִנּוּ`: *so months of futility are my inheritance, / and nights of misery are counted out to me.* |
| `7:4` | De-echo ESV; vivid `וְשָׂבַעְתִּי`: *When I lie down I ask, “When will I get up?” / Still the evening drags on, / and I am sated with tossing until daybreak.* |
| `7:5` | De-echo ESV; active `לָבַשׁ`: *My flesh wears worms and a crust of dust; / my skin scabs over, then breaks and oozes.* |
| `7:6` | Break verbatim KJV/ESV: *My days outpace a weaver’s shuttle, / and run out without a trace of hope.* |
| `7:7` | De-echo ESV; preserve `לֹא־תָשׁוּב`: *Remember that my life is a passing breath; / no more will my eye return to see good.* |
| `7:8` | De-echo ESV: *No eye watching me will see me again; / your eyes rest upon me—and I am gone.* |
| `7:9` | De-echo ESV; preserve **`Sheol`**: *Like a cloud that thins and drifts away, / the one who descends to Sheol never ascends.* |
| `7:10` | Break verbatim ESV: *He never comes back to his own house, / and his place recognizes him no longer.* |
| `7:11` | Break verbatim ESV; bold Joban voice: *So I too will not muzzle my mouth; / I will speak from the distress of my spirit, / I will lament out of my bitter soul.* |
| `7:12` | Break verbatim ESV: *Am I the Sea, or some sea monster, / that you post a watch over me?* |
| `7:14` | Freshen `4`-token bicolon (`11/4 = 2.75`): *then you startle me with dreams / and terrify me with visions,* |
| `7:15` | De-echo ESV: *until my soul prefers strangling— / death sooner than my own bones.* |
| `7:16` | Break verbatim ESV; crisp `הֶבֶל` = *vapor*: *I despise my life; I will not live forever. / Let me be, for my days are only vapor!* |
| `7:17` | De-echo ESV; keep `3ms` *him*: *What is a mortal, that you magnify him, / and fix your heart upon him,* |
| `7:19` | De-echo ESV: *How long will you refuse to turn your gaze from me, / or grant me space to swallow my spittle?* |
| `7:20` | Tighten rhythm; preserve **`what do I do`**: *If I have sinned, what do I do to you, O Watcher of humanity? / Why have you set me up as your target, / until I am a burden to myself?* |
| `7:21` | Break verbatim ESV line 1; preserve `no more` inclusio (`7:8`): *Why do you not forgive my offense and clear away my guilt? / Soon I will lie down in the dust; / you will seek me earnestly, and I will be no more.* |

### Chapter 8 (`18` edits)
| Ref | Change Rationale & Updated `OLV` |
|---|---|
| `8:2` | Smooth syntax (`and ... be` → `with`): *How long will you speak such things, / with the words of your mouth a blustering wind?* |
| `8:3` | De-echo ESV; echo repeated `עָוַת`: *Does God bend justice, / or does the Almighty bend what is right?* |
| `8:6` | De-echo ESV: *if you are pure and upright, / then surely he will wake to act for you / and restore your rightful homestead.* |
| `8:7` | Break near-verbatim ESV; keep `beginning`/`latter end` (`42:12`): *Though your beginning seemed small, / your latter end will grow exceedingly great.* |
| `8:8` | De-echo ESV: *Ask now the former generation, / and pay heed to what their ancestors discovered;* |
| `8:9` | Break near-verbatim ESV; remove archaic *“but”*: *for we are only from yesterday and know nothing, / and our days on earth pass like a shadow.* |
| `8:10` | Break verbatim ESV; literal `מִלִּבָּם`: *Will they not instruct you and speak to you, / bringing forth words from their own heart?* |
| `8:11` | Break verbatim ESV: *Can papyrus sprout where no marsh lies? / Can reeds thrive without water?* |
| `8:12` | De-echo ESV; literal `אֵב`: *While still in green shoot, unplucked, / it dries up before all other grass.* |
| `8:13` | Break near-verbatim ESV: *Such are the ways of all who forget God; / the hope of the godless dies out.* |
| `8:14` | Tighten strictly to MT `יָקוֹט` (drop unbracketed *“like a thread”*): *His confidence snaps apart, / and his trust is a mere spider’s web.* |
| `8:15` | De-echo ESV: *He leans on his house, yet it fails to stand; / he grips it tightly, yet it cannot endure.* |
| `8:16` | De-echo ESV; literal `רָטֹב`: *Full of sap, he thrives beneath the sun, / and his tendrils spread across his garden.* |
| `8:17` | De-echo ESV line 1: *His roots tangle around a heap of stones; / he looks for a home among the rocks.* |
| `8:18` | De-echo ESV; literal `בָּלַע` (`2:3` link): *Yet if he is swallowed from his place, / it denies him: “I never saw you!”* |
| `8:19` | De-echo ESV; drop filler *“in his place”*: *Look—that is all the joy of his way, / and out of the dust others sprout up.* |
| `8:21` | Break near-verbatim ESV: *Still he will fill your mouth with laughter / and set shouts of triumph on your lips.* |
| `8:22` | Break verbatim ESV: *Those who hate you will put on shame, / and the tent of the wicked will not remain.* |

### Chapter 9 (`30` edits)
| Ref | Change Rationale & Updated `OLV` |
|---|---|
| `9:2` | De-echo ESV; literal `עִם־אֵל`: *Yes, I know well that this is so; / yet how can a mortal stand right with God?* |
| `9:3` | Break verbatim ESV: *If anyone tried to argue a case with him, / he could not answer one point in a thousand.* |
| `9:4` | De-echo ESV line 1; echo `8:6` (`שָׁלַם`): *Wise in mind and formidable in power— / who has defied him and come out whole?* |
| `9:5` | De-echo ESV: *He shifts mountains without their knowing, / upending them in his anger;* |
| `9:6` | De-echo ESV: *he dislodges the earth from its place, / and its pillars shudder;* |
| `9:7` | De-echo ESV; literal `וּבְעַד כּוֹכָבִים יַחְתֹּם`: *he orders the sun not to rise, / and sets a seal over the stars;* |
| `9:8` | De-echo ESV; keep `heavens` & `crests`: *by himself he unfurls the heavens, / and strides across the crests of the sea;* |
| `9:9` | De-echo ESV; keep all 4 star groups: *he fashioned the Bear, Orion, and the Pleiades, / with the hidden chambers of the south;* |
| `9:10` | **Break verbatim ESV & align intentionally with `5:9 OLV`** (preserving added `וְ`!): *he works great deeds beyond fathoming, / and wonders too vast to number.* |
| `9:11` | De-echo ESV: *Watch—he passes close by me, yet I cannot see him; / he glides onward, yet I fail to perceive him.* |
| `9:12` | De-echo ESV: *If he snatches away, who can call him back? / Who dares say to him, “What are you doing?”* |
| `9:13` | De-echo ESV line 1; preserve **`Rahab`**: *God refuses to call back his anger; / beneath him cowered the helpers of Rahab.* |
| `9:15` | Break verbatim ESV line 1; literal `מְשֹׁפְטִי`: *Even if I stand in the right, I could not reply; / I must beg mercy from the one judging me.* |
| `9:16` | De-echo ESV: *If I called him to court and he answered, / I could never believe he would heed my voice—* |
| `9:17` | Break verbatim ESV; preserve **`without cause`** Leitwort (`1:9; 2:3`): *for he crushes me with a storm / and heaps up my wounds without cause.* |
| `9:20` | Break near-verbatim ESV; literal `עָקַשׁ`: *Even if I am right, my own mouth would convict me; / blameless though I am, it would brand me crooked.* |
| `9:22` | Break verbatim ESV: *It comes to the same thing—so I say it: / “He wipes out the blameless and the wicked alike.”* |
| `9:23` | Break near-verbatim ESV; concrete `שׁוֹט` *scourge*: *When a scourge strikes down with sudden death, / he derides the despair of the innocent.* |
| `9:24` | De-echo ESV: *The earth lies surrendered to wicked hands; / he blindfolds the faces of its judges— / if not he, then who?* |
| `9:25` | De-echo ESV; parallel `7:6` *outpace*: *My days outpace a runner; / they flee away and see no good.* |
| `9:26` | De-echo ESV: *They glide past like boats of reed, / like an eagle plunging onto prey.* |
| `9:27` | De-echo ESV: *If I tell myself, “I will forget my complaint, / smooth out my face and brighten up,”* |
| `9:28` | Break verbatim ESV line 2: *I still dread all my torments, / knowing you will never acquit me.* |
| `9:29` | De-echo ESV: *I am already counted guilty— / why then spend my labor in vain?* |
| `9:30` | De-echo ESV; concrete `כַּפָּי`: *Even if I washed myself in snow water / and scrubbed my palms clean with lye,* |
| `9:31` | Break near-verbatim ESV: *still you would plunge me deep in the pit, / so my own garments would loathe me.* |
| `9:32` | De-echo ESV: *For he is no mortal like me, whom I might answer, / that the two of us could enter judgment together.* |
| `9:33` | Break near-verbatim ESV: *No arbiter stands between us / to place a hand upon us both.* |
| `9:34` | Break verbatim ESV: *Let him lift his rod away from me, / and let his dread stop terrifying me.* |
| `9:35` | Break near-verbatim ESV; preserve Hebrew ellipsis: *Then I would speak with no fear of him; / for that is not how I stand within myself.* |

---

## 3. Handoff for Pass 3
All `108` verses across `JOB 6–9` are clean-room original, crisp, faithful to MT/WLC, verified against all hard locks and hygiene gates, with `auditor_model: ""` ready for Pass 3 sign-off.
