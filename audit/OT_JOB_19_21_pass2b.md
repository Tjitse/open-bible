# Pass 2B Literary & Clean-Room Audit Report — Job (`JOB`) 19–21

- **Scope:** `JOB` `19–21` (`92` verses, `661` WLC/OSHB tokens; `3` prose intros, `89` poetic verses)
- **Status:** **PASS — clean-room literary polish applied; `auditor_model` left `""` for Pass 3**
- **Files Edited:**
  - `json/ot/JOB/ch_19.json` (`26` surgical edits)
  - `json/ot/JOB/ch_20.json` (`21` surgical edits)
  - `json/ot/JOB/ch_21.json` (`16` surgical edits)
  - **Total:** **`63` surgical edits** (`63` `OLV`, `4` `ODV` tightening/polish; `0` `OAV` changes; `0` `exegetical_note` changes — all Pass 2A apparatus fixes preserved intact).

---

## 1. Automated Gate Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 19..21)` | **`([], [])`** for all 3 chapters |
| `verify_wisdom.verify_range("JOB", range(19, 22))` | `0` non-auditor issues, `0` warnings; only expected `missing auditor_model` (`auditor_model == ""` left intentionally for Pass 3) |
| Divine names / Underworld | `H3068=0` (`0` `LORD`), `H433=5` (`19:6, 21, 26; 21:9, 19`), `H410=5` (`19:22; 20:15, 29; 21:14, 22`), `H430=1` (`20:29`), `H7706=2` (`21:15, 20`), `H7585=1` (`21:13` **`Sheol`** across all 3 tiers) |
| Masoretic *Ketiv/Qere* | **`4/4`** notes intact (`19:29, 20:11, 21:13, 21:20`) |
| Prose / Poetry / Line parity | `3` prose (`19:1, 20:1, 21:1`, `0` `\n`), `89` poetic (exact `\n` parity across `OAV`/`OLV`/`ODV`) |
| Word-ratio window `[0.85, 4.20]` | **All `276` tier renderings inside `[1.00, 3.60]`** (`19:14` `OLV` = `11/4 = 2.75`, `ODV` = `12/4 = 3.00`; `19:1, 21:1` `ODV` = `3/3 = 1.00`; `20:1` `ODV` = `5/4 = 1.25`; max = `21:11` `ODV` `18/5 = 3.60`) |
| Typography & hygiene | `0` ASCII quotes, balanced curly quotes (multi-verse quote opens `21:14` and closes `21:15`), `0` `behold`, `0` `shall`, `0` `O ` vocative archaism, `0` contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language |

### Pass 2A Fixes & Hard Locks Verified Intact
- `19:25`: **`my Redeemer lives`** (`OLV`/`ODV`) and **`my Redeemer [Kinsman-Vindicator] lives`** (`OAV`) preserved.
- `19:27`: `OLV` **`will see, and not a stranger—`** preserved verbatim.
- `19:26, 20:22, 20:29, 21:17` `exegetical_note` fixes verified intact (`ומבשרי`, `H5607`, `H430`/`H410`, `H2256`).

---

## 2. Itemized Clean-Room & Poetic-Cadence Edits

### Chapter 19 (`26` edits)
| Ref | Tier | Rationale / Commercial Echo Removed | Before → After |
|---|---|---|---|
| `19:2` | `OLV`/`ODV` | De-echo KJV/ESV `in/to pieces` & NIV/BSB `torment me and crush me` | `crush me to pieces` → **`shatter me`**; `ODV`: `keep wearing me down / tearing me apart` |
| `19:3` | `OLV` | De-echo ESV `cast reproach on me` | `Ten times now you have cast reproach on me` → **`Ten times over you have humiliated me`** |
| `19:4` | `OLV` | De-echo ESV `remains with me`; capture `תָּלִין` (*lodge*) | `Even if it were true… remains with me` → **`Even if I truly went astray, / my error lodges with me alone.`** |
| `19:5` | `OLV` | De-echo ESV/NIV `If indeed… argument against me` | **`If you truly set yourselves above me, / and turn my humiliation into your case against me,`** |
| `19:6` | `OLV` | De-echo ESV `know then that God` | **`then know that it is God who has wronged me, / and pulled his hunting net tight around me.`** |
| `19:7` | `OLV` | De-echo ESV/NRSV `yet I am not answered… yet there is no justice` | **`Look, I cry, “Violence!” and silence meets me; / I shout for help, and no justice comes.`** |
| `19:8` | `OLV` | De-echo ESV `walled up my way… cannot pass… darkness` | **`He has walled off my road so I cannot cross, / and cast darkness across my paths.`** |
| `19:9` | `OLV` | De-echo NIV/BSB `stripped… honor… removed the crown` | **`He has stripped away all honor from me, / and lifted the crown from my head.`** |
| `19:10` | `OLV` | De-echo ESV `on every side, and I am gone` | **`He tears me down all around, and I am finished; / he rips up my hope like a tree.`** |
| `19:11` | `OLV` | De-echo KJV/ESV `kindled his anger`; capture Hiphil `וַיַּחַר` | **`He sets his anger blazing against me, / and counts me among his foes.`** |
| `19:12` | `OLV` | De-echo ESV `cast/throw up their siege ramp` | **`His troops advance as one, / they heap up their siege ramp against me, / and pitch their camp around my tent.`** |
| `19:13` | `OLV` | De-echo ESV verbatim `put my brothers far from me… wholly estranged` | **`He has driven my brothers far away, / and those who know me have turned into strangers.`** |
| `19:14` | `OLV` | De-echo ESV/NIV verbatim `My relatives have failed me, and my close friends` | **`My near kin have failed, / and my confidants have forgotten me.`** (`11/4 = 2.75`) |
| `19:15` | `OLV` | De-echo ESV/NIV `guests in my house… foreigner in their eyes` | **`Resident guests and serving women in my house count me a stranger; / I have turned into a foreigner in their eyes.`** |
| `19:16` | `OLV` | De-echo ESV `gives no answer`; restore `חָנַן` (*favor*) | **`I call my servant, and no answer comes; / with my own mouth I must plead for his favor.`** |
| `19:17` | `OLV` | Sharpen raw diction for `זָרָה` / `חָנַן II` | **`My breath is foul to my wife, / and I sicken my own mother’s sons.`** |
| `19:19` | `OLV` | De-echo ESV/NIV `intimate friends`; render `מְתֵי סוֹדִי` | **`Every man in my inner circle abhors me, / and the ones I loved have turned against me.`** |
| `19:20` | `OLV` | Singular `עַצְמִי` + `וָאֶתְמַלְּטָה` (`slip away`), preserve idiom | **`My bone clings tight to my skin and flesh, / and I have slipped away by the skin of my teeth.`** |
| `19:21` | `OLV` | Remove archaic vocative `O ` & KJV/ESV echo | **`Have pity on me, pity me, my friends, / for the hand of God has struck me!`** |
| `19:23` | `OLV` | Remove unrepresented `permanent`, soften double `Oh, that` | **`Oh, if only my words were written down— / if only they were inscribed in a scroll,`** |
| `19:24` | `OLV` | Capture `יֵחָצְבוּן` (*hewn*); tighten parallel cadence | **`with an iron stylus and lead, / hewn into the rock forever!`** |
| `19:25` | `OLV`/`ODV` | De-echo ESV (`at the last he will stand`) & NIV/BSB (`in the end he will stand`); lock `my Redeemer lives` + `יָקוּם` (`rise`) + `עָפָר` (`dust`) | **`Yet I myself know my Redeemer lives, / and at the last he will rise over the dust.`**; `ODV`: `…over the dust.` |
| `19:26` | `OLV` | Tighten vs. ESV/NIV `after my skin has been…`; keep `from my own flesh` | **`Even after my skin is stripped off like this, / from my own flesh I will see God,`** |
| `19:27` | `OLV` | De-echo ESV/NIV `heart faints/yearns`; preserve Pass 2A **`will see, and not a stranger—`** | Line 3: **`my very heart is spent inside my chest!`** |
| `19:28` | `OLV` | Soften KJV/ESV `root of the matter` | **`and claim the root of this trouble is found in me,`** |
| `19:29` | `OLV` | De-echo ESV verbatim tricolon; maintain Qere `שַׁדּוּן` | **`then tremble for yourselves before the sword, / for wrath draws down the sword’s penalty, / so you may know there is judgment.`** |

### Chapter 20 (`21` edits)
| Ref | Tier | Rationale / Commercial Echo Removed | Before → After |
|---|---|---|---|
| `20:3` | `OLV` | Crisp diction & force | **`I hear a stinging rebuke meant to shame me, / and a spirit from my understanding forces my reply.`** |
| `20:4` | `OLV` | Remove archaic `from of old` (ESV verbatim) | **`Do you not know this from ancient days, / since humankind was set upon the earth,`** |
| `20:5` | `OLV` | De-echo ESV `exulting of the wicked` & NIV `lasts only a moment` | **`that the wicked shout in triumph only briefly, / and the joy of the godless fades in an instant?`** |
| `20:6` | `OLV` | De-echo ESV `mounts up to the heavens`; capture `עָב` (*storm clouds*) | **`Though his pride towers into the heavens, / and his head brushes the storm clouds,`** |
| `20:7` | `OLV` | De-echo ESV `perish forever like his own dung` | **`like his own dung he will be gone for good; / those who saw him will ask, “Where is he?”`** |
| `20:8` | `OLV` | De-echo ESV verbatim `flies away like a dream… chased away` | **`He darts off like a dream and leaves no trace, / driven away like a night vision.`** |
| `20:9` | `OLV` | De-echo ESV `eye that saw him will see him no more` | **`The eye that saw him loses sight of him, / and his own place will never look on him again.`** |
| `20:10` | `OLV` | De-echo ESV `seek the favor of the poor`; vivid `רָצָה` | **`His children will make amends to the poor, / and his own hands will pay back his wealth.`** |
| `20:11` | `OLV` | De-echo ESV `bones are full of youthful vigor`; keep K/Q Qere & `21:26` echo | **`His bones still brim with the vigor of youth, / yet beside him in the dust it will lie down.`** |
| `20:12` | `OLV` | Sharpen ESV-adjacent diction | **`Though evil drips sweet inside his mouth, / and he conceals it under his tongue,`** |
| `20:14` | `OLV` | De-echo ESV `venom of cobras within him` | **`yet his meal turns poison in his gut; / it becomes cobra venom inside him.`** |
| `20:15` | `OLV` | Tighten visceral pace | **`He gulps down wealth, then vomits it back; / God forces it out of his belly.`** |
| `20:16` | `OLV` | De-echo ESV `suck the poison of cobras… will kill/slay him` | **`He will suck up cobra venom; / a viper’s tongue will finish him.`** |
| `20:19` | `OLV` | De-echo ESV verbatim `crushed and abandoned the poor; seized a house` | **`Because he ground down the poor and left them broken, / and took over a house he never built.`** |
| `20:20` | `OLV` | Restore concrete `שָׁלֵו` (*peace*) | **`Because his appetite knew no peace,`** |
| `20:21` | `OLV` | Connect `שָׂרִיד` (*survive*) to `20:26` | **`Nothing survived his ravenous bite; / so his fortune will never last.`** |
| `20:22` | `OLV` | De-echo NIV `full force of misery`; capture `יַד עָמֵל` | **`the heavy hand of misery will fall upon him.`** |
| `20:24` | `OLV` | De-echo ESV verbatim `flees from an iron weapon… bronze bow` | **`Should he bolt from an iron weapon, / a bronze bow will pierce him clean through.`** |
| `20:25` | `OLV` | Remove `comes forth` archaism; highlight `בָּרָק` (*lightning*) | **`He wrenches it out—it clears his back, / the lightning-bright point slick from his gall; / and terrors close around him.`** |
| `20:26` | `OLV` | De-echo ESV `Utter darkness… consumed` | **`Total darkness waits for his hidden wealth; / a fire unfanned by human breath will devour him, / and strip bare whatever survives in his tent.`** |
| `20:28` | `OLV` | De-echo NIV `floodwaters in the day of God’s wrath`; exact `אַפּוֹ` | **`The yield of his house will be carried off, / swept away like torrents on the day of his anger.`** |

### Chapter 21 (`16` edits)
| Ref | Tier | Rationale / Commercial Echo Removed | Before → After |
|---|---|---|---|
| `21:3` | `ODV` | Tighten high ratio (`22/6 → 16/6 = 2.67`) | **`Put up with me while I speak; / once I finish, go right ahead and mock.`** |
| `21:6` | `OLV` | De-echo ESV `shuddering seizes my flesh` | **`When I call it to mind, horror strikes me, / and a shudder grips my flesh.`** |
| `21:7` | `OLV` | De-echo ESV/NIV `live on, grow old, and increase` | **`Why do the wicked go on living, / grow old, and pile up mighty strength?`** |
| `21:8` | `OLV` | De-echo ESV `established before them` | **`Their offspring are settled securely beside them, / and their descendants thrive right before their eyes.`** |
| `21:10` | `OLV` | De-echo ESV verbatim `Their bull breeds without fail` | **`Their bull mates and never fails; / their cow drops her calf without miscarrying.`** |
| `21:11` | `OLV` | De-echo ESV `send out their little ones like a flock` | **`They turn their little ones loose like a flock,`** |
| `21:12` | `OLV` | De-echo ESV verbatim `sing to the tambourine and the lyre` | **`They lift their song to tambourine and lyre, / and revel in the sound of the pipe.`** |
| `21:14` | `OLV` | De-echo ESV `Depart from us… knowledge of your ways` | **`Yet they say to God, “Step away from us! / We care nothing to learn your ways.`** |
| `21:15` | `OLV` | De-echo NIV verbatim `Who is the Almighty… gain by praying` | **`What is the Almighty, that we should serve him? / What good does it buy us to plead with him?”`** |
| `21:23` | `OLV` | Remove `wholeness`/`wholly` echo & ESV `wholly at ease` | **`One dies with his full strength intact, / utterly peaceful and at ease,`** |
| `21:24` | `OLV` | Tighten cadence | **`his pails brimming with milk, / the marrow of his bones still moist.`** |
| `21:25` | `OLV` | De-echo ESV/NIV `dies in bitterness of soul` | **`Another dies bitter to the soul, / having never tasted a single good thing.`** |
| `21:26` | `OLV` | De-echo NIV verbatim `Side by side… worms cover them both`; link `20:11` | **`Together they lie down on the dust, / and worms shroud them both.`** |
| `21:27` | `OLV` | Tighten vs. Hebrew `מְזִמּוֹת` | **`Look, I know what you are thinking, / and the schemes you plot to wrong me.`** |
| `21:31` | `OLV` | De-echo ESV `to his face… repays him` | **`Who dares expose his ways to his face, / and who pays him back for what he has done?`** |
| `21:34` | `OLV`/`ODV` | Tighten `ODV` (`22/6 → 17/6 = 2.83`), eliminate `empty vapor` tautology | `OLV`: **`How then can you comfort me with sheer vapor, / when all that remains of your answers is treachery?`**; `ODV`: **`So how can you comfort me with empty air, / when your answers end up as nothing but treachery?`** |

---

## 3. Pass 3 Readiness
- All three chapters (`JOB 19–21`) are clean-room original, poetic, lexically locked, typographically spotless, and ready for Pass 3 final sign-off and `auditor_model` stamping.
