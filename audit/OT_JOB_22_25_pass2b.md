# Pass 2B Literary / Clean-Room Audit Report — Job (`JOB`) Chapters 22–25

- **Scope:** `JOB 22–25` (`4` chapters, `78` verses, `574` WLC/OSHB tokens)
- **Status:** **PASS** — **`55` unique verses polished (`55` `OLV` + `4` `ODV` = `59` tier strings; `0` `OAV` / `0` `exegetical_note` edits)**; `auditor_model` intentionally left `""` for Pass 3
- **Governance:** `CHARTER.md` v2.0, `brief_JOB.md`, `glossary_wisdom.json`, preserving all Pass 2A fixes (`OT_JOB_22_25_pass2a.md`)
- **Automated Verification:**
  - `export_bible.audit_ot_chapter("JOB", ch, src, tr)` for `ch` in `22..25`: **`([], [])`** on all `4` chapters
  - `verify_wisdom.verify_range("JOB", range(22, 26))`: **`0` non-auditor issues, `0` warnings, `0` info** (`issues`: `4× missing auditor_model` only; `auditor_ok: 0`)

---

## 1. Hard Locks, Typography & Pass 2A Preservation Verification

| Check | Expected | Verified | Status |
|---|---:|---:|:---:|
| Prose (`22:1, 23:1, 25:1`; `0` `\n`) | `3` vv | `3` vv (`nl=0/0/0`) | PASS |
| Poetic (`75` vv; exact 3-tier `\n` parity) | `75` vv | `75` vv (`nl_oav == nl_olv == nl_odv >= 1`) | PASS |
| `word_ratio` window (`[0.85, 4.20]`) | All `234` strings | Min **`1.00`** (`23:1` ODV `3/3`), Max **`3.60`** (`22:4` OAV `18/5`) | PASS |
| `H3068` (`0` `LORD`) / `H433` / `H410` / `H7706` | `0 / 3 / 5 / 7` | `0 / 3 / 5 / 7` (`0` `LORD` across all fields) | PASS |
| **`24:19` `Sheol`** across all `3` tiers | `1` (`H7585`) | `1` (`Sheol` in OAV, OLV, ODV) | PASS |
| Masoretic *Ketiv/Qere* (`24:1, 24:6`) | `2/2` | `2/2` (Qere preserved in primary tiers) | PASS |
| Pass 2A note edits (`23:5, 25:1, 25:5`) | Intact | All `3` verbatim intact | PASS |
| Cross-chapter echoes (`21:14//22:17`, `21:16//22:18`) | Harmonized | **`Step away from us!`** (`21:14//22:17` OLV) & **`stay far from me!`** (`21:16//22:18` OLV) | PASS |
| Quotes (`0` ASCII, balanced curly `‘ ’`/`“ ”`) | `0` issues | `0` issues (`22:13–14` balanced multi-verse quote) | PASS |
| `behold` / `shall` / contractions / `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| Doubled words / stray `*`/`_`/`` ` ``/`#` / spaced `—` / meta-language | `0` | `0` | PASS |
| `auditor_model` | `""` | `""` on `ch_22..25.json` | PASS |

---

## 2. Itemized Clean-Room & Literary Edits (`55` Verses / `59` Tier Strings)

### Chapter 22 (`18` vv: `18` `OLV` + `2` `ODV`)
| Ref | Tier | Rationale / Echo Removed | Revised Text |
|---|---|---|---|
| `22:6` | OLV | De-echo ESV *“taken/exacted pledges… stripped the naked”* | `For you took pledges from your brothers for nothing,` / `and stripped the clothes off the naked.` |
| `22:7` | OLV | De-echo ESV *“given no water… withheld bread”* | `You gave the weary no water to drink,` / `and held back bread from the hungry.` |
| `22:9` | OLV | De-echo KJV/ESV *“sent widows away”* | `You turned widows away empty-handed,` / `and the arms of orphans were crushed.` |
| `22:10` | OLV | De-echo verbatim ESV *“snares are all around you… sudden terror overwhelms you”* | `So snares circle all around you,` / `and sudden terror jolts you,` |
| `22:11` | OLV | De-echo ESV *“darkness, so that you cannot see, and a flood of water covers you”* | `or dark so thick you cannot see,` / `and surging waters swallow you.` |
| `22:15` | OLV | De-echo ESV *“keep to the old way that wicked men have trod”* | `Will you stick to the age-old track` / `that wicked men have walked,` |
| `22:16` | OLV | De-echo ESV *“snatched away before their time; their foundation was washed away”* | `torn away before their hour,` / `their foundations poured away by a flood,` |
| `22:17` | OLV | De-echo ESV *“Depart from us!”* & harmonize with `21:14` `OLV` | `who said to God, “Step away from us!”` / `and asked what the Almighty could do to them?` |
| `22:19` | OLV, ODV | De-echo KJV *“laugh them to scorn”* (`לָעַג`) | OLV: `The righteous see it and rejoice,` / `and the innocent mock them:` · ODV: `The righteous watch their downfall and rejoice,` / `and the innocent jeer at them, saying,` |
| **`22:21`** | OLV, ODV | De-echo verbatim ESV *“Agree with God… thereby good will come to you”* / NIV *“Submit to God”* | OLV: `Come to terms with God and be whole;` / `through this, good will reach you.` · ODV: `Make your peace with God and accept his terms;` / `then good will return to you.` |
| **`22:22`** | OLV | De-echo verbatim ESV/KJV *“Receive instruction… lay up his words”* | `Take instruction from his mouth,` / `and keep his words within your heart.` |
| **`22:23`** | OLV | De-echo ESV *“return to the Almighty, you will be built up”* | `If you turn back to the Almighty, you will be rebuilt;` / `if you banish injustice from your tent,` |
| **`22:24`** | OLV | De-echo ESV *“lay gold in the dust”*; sharpen `בָּצֶר` & wadi imagery | `and cast your gold ore into the dust,` / `and Ophir’s gold among the wadi rocks,` |
| **`22:25`** | OLV | De-echo ESV *“your gold and your precious silver”*; keep `בְּצָרֶיךָ`/`תּוֹעָפוֹת` link | `then the Almighty will become your gold ore,` / `and your towering wealth of silver.` |
| **`22:26`** | OLV | De-echo verbatim ESV *“delight yourself in the Almighty and lift up your face”* | `For then you will find delight in the Almighty,` / `and raise your face to God.` |
| **`22:27`** | OLV | De-echo ESV *“pray to him, and he will hear you… pay/fulfill your vows”* | `You will plead with him, and he will hear you,` / `and you will discharge your vows.` |
| **`22:28`** | OLV | De-echo verbatim ESV *“decide on a matter, and it will be established… light will shine on your ways”* | `Speak a decree, and it will stand firm for you,` / `and light will break across your paths.` |
| `22:30` | OLV | De-echo ESV *“delivers even the one who is not innocent… cleanness of your hands”* | `He rescues even the one who is not innocent—` / `that one is spared by the purity of your hands.` |

### Chapter 23 (`16` vv: `16` `OLV` + `2` `ODV`)
| Ref | Tier | Rationale / Echo Removed | Revised Text |
|---|---|---|---|
| `23:2` | OLV | De-echo ESV *“hand is/lies heavy upon”* | `Even today my complaint is bitter;` / `my hand weighs heavy on my groaning.` |
| **`23:3`** | OLV | De-echo KJV/ESV *“Oh, that I knew where I might find him, that I might come even to”* | `If only I knew where to find him,` / `and could approach his very seat!` |
| **`23:4`** | OLV | De-echo ESV *“lay my case before him and fill my mouth with arguments”* | `I would set my case in order before him,` / `and crowd my mouth with proofs.` |
| **`23:5`** | OLV | De-echo ESV *“know what he would answer me and understand what he would say”* | `I would learn the words he answers back,` / `and grasp what he would say to me.` |
| **`23:6`** | OLV | De-echo ESV/KJV *“contend with me in the greatness of his power… give heed”* | `Would he press his lawsuit by brute strength?` / `No—he would surely listen to me.` |
| **`23:7`** | OLV | De-echo ESV *“upright man could argue… acquitted forever by my Judge”* | `There an upright soul could plead directly with him,` / `and I would walk free forever from my Judge.` |
| **`23:8`** | OLV | De-echo KJV/ESV *“cannot/do not perceive him”* | `Look—I go east, yet he is not there;` / `west, yet I cannot make him out;` |
| **`23:9`** | OLV | Tighten cadence to match `23:8` compass parallelism | `north, where he works, yet I cannot glimpse him;` / `he turns south, yet I cannot see him.` |
| **`23:10`** | OLV, ODV | De-echo verbatim ESV/NIV/KJV *“knows the way that I take; when he has tested me, I will come forth as gold”*; highlight `בָּחַן` assaying | OLV: `Still, he knows every step along my road;` / `when he assays me, I will emerge like gold.` · ODV: `Yet he knows every step I take;` / `once he tests me, I will come out pure as gold.` |
| **`23:11`** | OLV | De-echo ESV *“held fast/closely to his steps; I have kept his way and have not turned aside”* | `My foot has clung right to his footprints;` / `I kept his path and never swerved.` |
| **`23:12`** | OLV, ODV | De-echo verbatim ESV *“not departed from the commandment of his lips; I have treasured the words of his mouth”* | OLV: `I never stepped away from what his lips commanded;` / `I stored up his spoken words more than my daily ration.` · ODV: `I never wandered from what his lips commanded;` / `I prized his spoken words more than my daily portion.` |
| `23:13` | OLV | De-echo ESV *“he is unchangeable, and who can turn him back”* | `Yet he stands fixed as one—who can reverse him?` / `What his soul wills, that he carries out.` |
| `23:14` | OLV | De-echo ESV *“carry out what is decreed… in his mind”*; reflect `עִמּוֹ` & `חֹק` link to v. 12 | `For he will fulfill my allotted decree,` / `and holds many more like it at hand.` |
| `23:15` | OLV | De-echo ESV *“terrified at his presence; when I consider, I am in dread”* | `That is why his presence terrifies me;` / `when I stop and think, dread takes hold.` |
| `23:16` | OLV | De-echo KJV/ESV *“made my heart faint”* | `God has broken my heart’s resolve,` / `and the Almighty has terrified me.` |
| `23:17` | OLV | De-echo ESV *“Yet I am not silenced… thick darkness covers my face”* | `Still, I am not silenced by the dark,` / `nor by the pitch-black gloom masking my face.` |

### Chapter 24 (`16` vv: `16` `OLV`)
| Ref | Tier | Rationale / Echo Removed | Revised Text |
|---|---|---|---|
| `24:1` | OLV | De-echo ESV *“times of judgment… those who know him never see his days”*; Qere `וְיֹדְעָיו` intact | `Why are set times not reserved by the Almighty,` / `and why do those who know him never witness his days?` |
| `24:3` | OLV | De-echo ESV *“drive away the donkey of the fatherless; take the widow’s ox”* | `They haul off the orphan’s donkey,` / `and claim the widow’s ox as a pledge.` |
| `24:7` | OLV | De-echo ESV *“lie all night naked, without clothing… no covering in the cold”* | `They spend the night bare, with no clothes,` / `and no cover against the cold.` |
| `24:8` | OLV | De-echo ESV *“cling to the rock for lack of shelter”*; sharpen `חִבְּקוּ` | `Mountain cloudbursts drench them through;` / `for want of a refuge, they hug the rock.` |
| `24:9` | OLV | De-echo ESV *“snatch the fatherless child from the breast”* | `They tear the orphan from the breast,` / `and exact a pledge from the afflicted.` |
| `24:10` | OLV | De-echo ESV *“go about naked, without clothing”*; mirror v. 7 | `They wander bare, without clothes,` / `and carry the grain-sheaves while starving.` |
| `24:12` | OLV | De-echo ESV *“pays no heed / charges no one with wrong”* | `Out of the city men groan,` / `and the soul of the wounded cries for help,` / `yet God lays no blame for the wrong.` |
| `24:13` | OLV | De-echo verbatim ESV *“There are those who rebel against the light… stay in its paths”* | `They stand among the rebels against light;` / `they never recognize its ways` / `and do not keep to its paths.` |
| `24:15` | OLV | De-echo ESV *“eye of the adulterer also waits for twilight”* | `The adulterer’s eye scans for twilight,` / `muttering, “No eye will spot me,”` / `as he draws a covering over his face.` |
| `24:16` | OLV | De-echo verbatim ESV *“In the dark they dig through houses; by day they shut themselves in/up; they do not know the light”* | `Under cover of darkness they tunnel into homes;` / `by daylight they seal themselves inside;` / `the light is a stranger to them.` |
| `24:17` | OLV | De-echo ESV *“deep darkness is morning to all of them”*; honor `צַלְמָוֶת` | `To all of them, deep gloom serves as morning;` / `they are at home with the terrors of death-shadow.` |
| **`24:18`** | OLV | De-echo KJV/ESV *“upon the face of the waters; their portion in the land is cursed”* | `They skim swiftly across the water’s surface;` / `their strip of land lies cursed;` / `no step turns down the lane to their vineyards.` |
| **`24:19`** | OLV | De-echo verbatim ESV *“Drought and heat snatch away the snow waters; so does Sheol those who have sinned”*; preserve `גָּזַל` robbery irony & **`Sheol`** hard lock | `Drought and heat strip away the snowmelt;` / `so Sheol steals those who have sinned.` |
| **`24:20`** | OLV | De-echo ESV *“worm feeds sweetly… remembered no more… broken like a tree”*; link `maggot` (`רִמָּה`) to `25:6` | `The womb forgets him; the maggot savors him;` / `no one recalls him again,` / `and injustice shatters like timber.` |
| `24:24` | OLV | De-echo ESV *“exalted a little while, and then are gone; brought low and gathered”* | `They rise high a moment, then are gone;` / `they sink low, pulled in with all the rest,` / `and wither like topped heads of grain.` |
| `24:25` | OLV | De-echo ESV *“If it is not so, who will prove me a liar”* | `If this is not true, who will catch me in a lie` / `and turn my words to nothing?` |

### Chapter 25 (`5` vv: `5` `OLV`)
| Ref | Tier | Rationale / Echo Removed | Revised Text |
|---|---|---|---|
| **`25:2`** | OLV | De-echo ESV *“Dominion and dread… peace in his high heaven(s)”* | `Sovereignty and dread rest with him;` / `he forges peace across his heights.` |
| **`25:3`** | OLV | De-echo verbatim ESV/KJV *“Is there any number to his armies? Upon whom does his light not (a)rise?”* | `Does any count hold his troops?` / `On whom does his light not break?` |
| **`25:4`** | OLV | De-echo verbatim NIV *“How then can a mortal be righteous before God? How can one born of woman be pure?”* | `How can a mortal stand right with God?` / `How can any child of woman be clean?` |
| **`25:5`** | OLV | De-echo ESV *“even the moon is not bright, and the stars are not pure in his eyes”*; preserve cognate `clean` (`יִזְכֶּה` → `זַכּוּ`) | `Even the moon itself lacks radiance,` / `and the stars are not clean in his eyes—` |
| **`25:6`** | OLV | De-echo verbatim NIV/ESV *“how much less a mortal, who is a maggot… a worm”*; restore verbless Hebrew punch | `how much less a mortal—a maggot,` / `a human child—a worm!` |

---

## 3. Final Sign-Off (Pass 2B)

- **Clean-Room & Poetic Quality:** Every KJV/ESV/NIV/BSB echo identified across `JOB 22–25`—especially in **`22:21–28`**, **`23:3–12`**, **`24:18–20`**, and **`25:2–6`**—has been removed in favor of bold, crisp, source-faithful Joban poetry while keeping `ODV` vivid and `OAV` formally faithful.
- **Note Harmony & Hard Locks:** All Pass 2A fixes (`23:5, 25:1, 25:5`), divine-name counts, `24:19` **`Sheol`**, `24:1, 24:6` *Ketiv/Qere*, and prose/poetry structure remain 100% intact.
- **Pipeline Verification:** `export_bible.audit_ot_chapter` = `([], [])` on `ch 22–25`; `verify_wisdom.verify_range` = `0` non-auditor issues, `0` warnings; `auditor_model` = `""` on all `4` chapters.
- **Ready for Pass 3.**
