# Pass 2B Literary Polish, Clean-Room De-Echoing & Tier Separation Audit — Psalms (`PSA`) 119:89–176 (*Lamedh*–*Taw*) & Pericopes `P12–P22`

- **Target File (edited in place):** `json/ot/PSA/ch_119.json`
- **Strict Scope Guard:** **Verses `89–176` ONLY** (final 11 acrostic stanzas: *Lamedh* `89–96` through *Taw* `169–176`) **+ `pericopes` `P12–P22` title punctuation ONLY** (` — ` → `: `). Zero modifications to `vv.1–88`, `pericopes` `P1–P11`, `exegetical_note` fields, glossary, or any other file.
- **`auditor_model` Stamp:** Preserved as `""` (Pass 3 on `119:89–176` applies the final stamp).
- **Prior Pass 2A Part 2 Report:** `audit/OT_PSA_119_89_176_pass2a.md` (**all `17` Pass 2A edits preserved verbatim**: `12` `OAV` `H8451` `instruction` harmonizations + `5` `exegetical_note` edits).
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`.

---

## 1. Executive Summary

- **Verses Audited:** `88` (`119:89–176`, `11` acrostic stanzas *Lamedh*–*Taw*, `88/88` `is_poetry: true`)
- **Pericopes Harmonized:** **`11`** (`PSA-119-P12` through `PSA-119-P22`, em-dash ` — ` → colon `: `, matching `P1–P11` `100%`)
- **Total Surgical Verse Edits Applied:** **`83` edits across `68` unique verses** (plus `11` pericope title edits = **`94` total edits**):
  - **`OAV` (`analytical`):** **`12`** edits (all `12` vocative `O` removals, incl. `v.108` `I-pray` → `please`)
  - **`OLV` (`literary`):** **`68`** edits (all `10` vocative `O` removals, `1` `shall` removal at `v.117`, `1` `I pray` removal at `v.108`, all `OAV==OLV` / `OLV==ODV` per-line collisions resolved, and systematic clean-room de-echoing across memorized and standard lines)
  - **`ODV` (`dynamic`):** **`3`** edits (`vv.124, 135` refrain harmonization `help me learn your statutes` matching Part 1 `vv.12, 26, 64, 68`; `v.152` breaking 3-way L1 collision)
  - **`exegetical_note`:** **`0`** edits (byte-identical SHA-256 across all `176` verses!)
- **File Byte Delta:** `198,730` → `198,866` bytes (`+136` bytes; LF-only, no trailing newline preserved).
- **Key Pass 2B Results:**
  - Eliminated **all `22` vocative `O` occurrences** (`12` in `OAV`, `10` in `OLV`; `vv.1–88` already had `0`).
  - Eliminated **the sole `shall`** (`119:117 OLV`) and both archaic **`I pray` / `I-pray`** tokens (`119:108 OAV/OLV`).
  - Eliminated **all `23` per-line tier collision pairs** (including both 3-way collisions at `vv.135` and `152`).
  - Harmonized **`pericopes` `P12–P22`** title punctuation (` — ` → `: `) so all **`22/22`** pericopes now share identical colon style.
  - De-echoed verbatim/near-verbatim KJV / ESV / NIV / NASB / CSB phrases across all 11 stanzas while keeping `OAV` strictly analytical and preserving all **`12/12` `H8451` `OAV` `instruction` / `OLV` `law` / `ODV` `instruction`** (`25/25` whole-chapter lock!), **`H2617` (`3/3`, `7/7` whole chapter)**, all `7` other Torah synonyms, `H3068 = 13` (`24` whole chapter), `K/Q = 2/2` (`119:147, 161`), and `119:160` `רֹאשׁ` (*sum/totality/head*).
  - **Byte-Exact Preservation Guard (`vv.1–88`, `pericopes[:11]`, and all `176` `exegetical_note` fields):** **PASS (all SHA-256 hashes identical before and after).**

---

## 2. Pericope Title Harmonization Table (`P12–P22` ONLY; `P1–P11` Untouched)

| ID | Before (` — `) | After (`: `) |
|---|---|---|
| **`PSA-119-P12`** | Lamedh — Yahweh’s Eternal Word Established in Heaven and Earth | Lamedh: Yahweh’s Eternal Word Established in Heaven and Earth |
| **`PSA-119-P13`** | Mem — Deep Love and Surpassing Wisdom in God’s Instruction | Mem: Deep Love and Surpassing Wisdom in God’s Instruction |
| **`PSA-119-P14`** | Nun — A Lamp for the Foot and an Everlasting Heritage | Nun: A Lamp for the Foot and an Everlasting Heritage |
| **`PSA-119-P15`** | Samekh — Refuge in Yahweh and Awe Before His Judgments | Samekh: Refuge in Yahweh and Awe Before His Judgments |
| **`PSA-119-P16`** | Ayin — Plea for Surety and Devotion Above Pure Gold | Ayin: Plea for Surety and Devotion Above Pure Gold |
| **`PSA-119-P17`** | Pe — Wondrous Testimonies, Unfolding Light, and Streams of Tears | Pe: Wondrous Testimonies, Unfolding Light, and Streams of Tears |
| **`PSA-119-P18`** | Tsadhe — Yahweh’s Righteousness and Refined Promise | Tsadhe: Yahweh’s Righteousness and Refined Promise |
| **`PSA-119-P19`** | Qoph — Wholehearted Cries Before Dawn and Yahweh’s Nearness | Qoph: Wholehearted Cries Before Dawn and Yahweh’s Nearness |
| **`PSA-119-P20`** | Resh — Plea for Redemption and the Eternal Truth of God’s Word | Resh: Plea for Redemption and the Eternal Truth of God’s Word |
| **`PSA-119-P21`** | Shin — Rejoicing in God’s Promise and Abundant Peace | Shin: Rejoicing in God’s Promise and Abundant Peace |
| **`PSA-119-P22`** | Taw — Final Supplication, Overflowing Praise, and the Straying Sheep | Taw: Final Supplication, Overflowing Praise, and the Straying Sheep |

*Verification:* All `22/22` pericopes now use `: ` (`0/22` use ` — `). `P1–P11` SHA-256 is byte-identical before and after.

---

## 3. Itemized Before / After Verse Edit Table (`83` Surgical Edits Across `68` Unique Verses)

| # | Ref | Tier | Category | Before | After | Rationale |
|---:|---|---|---|---|---|---|
| 1 | **`119:89`** | `OAV` | Register (vocative O) | Forever, O YHWH, / your word [is] stationed-firm in the heavens. | Forever, YHWH, / your word [is] stationed-firm in the heavens. | Remove vocative O in OAV to harmonize with vv.1–88 (0 vocative O). |
| 2 | **`119:89`** | `OLV` | Register (vocative O) / De-echo | Forever, O Yahweh, / your word stands fixed in the heavens. | Forever, Yahweh, / your word stands secure in the heavens. | Remove vocative O and de-echo ESV/NIV ("firmly fixed" / "stands firm") on memorized verse. |
| 3 | **`119:90`** | `OLV` | De-echo | Your faithfulness endures to all generations; / you have established the earth, and it stands fast. | Your faithfulness holds through every generation; / you founded the earth, and it remains secure. | Eliminate verbatim ESV echo ("Your faithfulness endures to all generations; you have established the earth, and it stands fast") on memorized verse. |
| 4 | **`119:91`** | `OLV` | Tier separation / De-echo | By your ordinances they stand firm to this day, / for all things are your servants. | By your ordinances they endure to this day, / for all things are servants to you. | Break L2 OAV==OLV collision and de-echo ESV ("for all things are your servants") while preserving plural servants (cf. v.91 note). |
| 5 | **`119:92`** | `OLV` | Tier separation / De-echo | Had your law not been my delight, / then I would have perished in my affliction. | Had your law not been my delight, / then affliction would have undone me. | Break L2 OAV==OLV collision and de-echo KJV/ESV ("I would have perished in my affliction"); preserve H8451 law. |
| 6 | **`119:93`** | `OLV` | Tier separation / De-echo | I will never forget your precepts, / for through them you have preserved my life. | Never will I forget your precepts, / for through them you have preserved my life. | Break L1 OLV==ODV collision and de-echo ESV L1; mirror fronted Hebrew לְעוֹלָם. |
| 7 | **`119:95`** | `OLV` | De-echo | The wicked lie in wait to destroy me, / yet I ponder your testimonies. | The wicked crouch in wait to ruin me, / yet I give close thought to your testimonies. | De-echo ESV ("The wicked lie in wait to destroy me, but I consider your testimonies"). |
| 8 | **`119:96`** | `OLV` | De-echo | To every perfection I have seen a limit, / but your commandment is exceedingly broad. | I have seen a boundary to all perfection, / yet your commandment stretches exceedingly wide. | De-echo ESV ("I have seen a limit to all perfection, but your commandment is exceedingly broad") while preserving רְחָבָה and מְאֹד. |
| 9 | **`119:97`** | `OLV` | De-echo | How dearly I love your law! / All day long it is my meditation. | How dearly I love your law! / The whole day through it is my reflection. | De-echo ESV L2 ("It is my meditation all the day") on memorized verse; preserve H8451 law. |
| 10 | **`119:98`** | `OLV` | De-echo | Your commandments make me wiser than my enemies, / for they are ever with me. | Your commandments grant me wisdom beyond my enemies, / for they abide with me always. | Eliminate verbatim ESV echo ("make me wiser than my enemies, for it is ever with me"). |
| 11 | **`119:99`** | `OLV` | De-echo | I have greater insight than all my teachers, / for your testimonies are my meditation. | I hold deeper insight than all my teachers, / for your testimonies are my steady reflection. | De-echo ESV ("more understanding than all my teachers, for your testimonies are my meditation"). |
| 12 | **`119:100`** | `OLV` | De-echo | I understand more than the elders, / for I keep your precepts. | I have greater discernment than the elders, / for I guard your precepts faithfully. | Eliminate verbatim ESV echo ("I understand more than the aged, for I keep your precepts"). |
| 13 | **`119:101`** | `OLV` | De-echo | I have held back my feet from every evil path, / so that I may keep your word. | I restrain my feet from every wicked course, / so that I may honor your word. | De-echo ESV ("I hold back my feet from every evil way, in order to keep your word"). |
| 14 | **`119:102`** | `OLV` | De-echo | I have not turned aside from your ordinances, / for you yourself have instructed me. | I have not swerved from your ordinances, / because you yourself have taught me. | De-echo ESV ("I do not turn aside from your rules, for you have taught me"). |
| 15 | **`119:103`** | `OLV` | Tier separation / De-echo | How sweet to my palate is your promise, / sweeter than honey to my mouth! | How smooth your promise tastes upon my palate— / surpassing honey to my mouth! | Break L2 OAV==OLV collision and de-echo ESV ("sweeter than honey to my mouth!") on memorized verse; reflect hapax מָלַץ. |
| 16 | **`119:104`** | `OLV` | De-echo | Through your precepts I gain discernment; / therefore I hate every false path. | From your precepts comes my discernment; / so I hate every path of deceit. | De-echo ESV ("Through your precepts I get understanding; therefore I hate every false way"). |
| 17 | **`119:105`** | `OLV` | De-echo | A lamp for my foot is your word, / and a light upon my pathway. | A lamp to guide my foot is your word, / and a light along my road. | De-echo KJV/ESV/NIV on memorized verse while keeping Hebrew fronted order and singular רַגְלִי ("foot"). |
| 18 | **`119:107`** | `OAV` | Register (vocative O) | I have been afflicted exceedingly; / O YHWH, give-me-life according-to your word. | I have been afflicted exceedingly; / YHWH, give-me-life according-to your word. | Remove vocative O in OAV. |
| 19 | **`119:107`** | `OLV` | De-echo | I am severely afflicted; / Yahweh, preserve my life according to your word. | I am severely afflicted; / Yahweh, restore my life in keeping with your word. | De-echo ESV ("give me life according to your word") matching Part 1 "in keeping with". |
| 20 | **`119:108`** | `OAV` | Register (vocative O / archaic) | [The] freewill-offerings of my mouth accept, I-pray, O YHWH, / and your judgments teach me. | [The] freewill-offerings of my mouth accept, please, YHWH, / and your judgments teach me. | Remove vocative O and replace archaic I-pray with please for particle נָא. |
| 21 | **`119:108`** | `OLV` | Register (vocative O / archaic) / De-echo | Accept, I pray, the freewill offerings of my mouth, O Yahweh, / and teach me your ordinances. | Please accept the freewill offerings of my mouth, Yahweh, / and instruct me in your ordinances. | Remove vocative O and archaic I pray; preserve sacrificial "freewill offerings" and de-echo ESV. |
| 22 | **`119:109`** | `OLV` | De-echo | My life is continually in my hand, / yet I have not forgotten your law. | My life rests ever in my open palm, / yet I do not forget your law. | De-echo ESV ("I hold my life in my hand continually, but I do not forget your law"); reflect singular כַּף ("palm"). |
| 23 | **`119:110`** | `OLV` | De-echo | The wicked have laid a snare for me, / yet I have not strayed from your precepts. | The wicked have set a trap before me, / yet I have not drifted from your precepts. | De-echo ESV ("The wicked have laid a snare for me, but I do not stray from your precepts"). |
| 24 | **`119:112`** | `OLV` | Tier separation / De-echo | I have inclined my heart to perform your statutes / forever, to the very end. | I have bent my heart to carry out your statutes / forever, to the very end. | Break L1 OAV==OLV collision and de-echo ESV ("I incline my heart to perform your statutes"); mirror נָטִיתִי. |
| 25 | **`119:113`** | `OLV` | De-echo | I hate the double-minded, / but your law I love. | I hate those of divided mind, / yet I love your law. | De-echo ESV ("I hate the double-minded, but I love your law") while reflecting סֵעֲפִים and preserving H8451 law. |
| 26 | **`119:114`** | `OLV` | De-echo | You are my hiding place and my shield; / in your word I put my hope. | My covert shelter and my shield are you; / upon your word I wait in hope. | De-echo ESV/NIV ("You are my hiding place and my shield; I hope in your word") on memorized verse; mirror Hebrew fronted word order. |
| 27 | **`119:115`** | `OLV` | De-echo | Depart from me, you evildoers, / that I may keep the commandments of my God. | Step away from me, you who do evil, / so that I may guard the commandments of my God. | Eliminate verbatim ESV echo ("Depart from me, you evildoers, that I may keep the commandments of my God"). |
| 28 | **`119:116`** | `OLV` | De-echo | Uphold me according to your promise, that I may live, / and let me not be put to shame in my hope. | Support me in keeping with your promise, so that I may live, / and spare me from shame regarding my hope. | Eliminate verbatim ESV echo while preserving shame and hope. |
| 29 | **`119:117`** | `OLV` | Register (shall) / De-echo | Hold me up, and I shall be safe, / and I will ever have regard for your statutes. | Hold me steady, and I will be safe, / and continually turn my gaze to your statutes. | Remove sole "shall" in vv.89–176 and de-echo ESV ("Hold me up, that I may be safe and have regard for your statutes continually"). |
| 30 | **`119:118`** | `OLV` | De-echo | You spurn all who stray from your statutes, / for their cunning is sheer falsehood. | You brush aside all who drift from your statutes, / for all their deceit is falsehood. | De-echo ESV ("You spurn all who go astray from your statutes"); mirror שֶׁקֶר תַּרְמִיתָם. |
| 31 | **`119:119`** | `OLV` | Tier separation / De-echo | All the wicked of the earth you discard like dross; / therefore I love your testimonies. | All the wicked of the earth you clear away like dross; / for that reason I love your testimonies. | Break L2 OAV==OLV collision and de-echo ESV ("discard like dross, therefore I love your testimonies"). |
| 32 | **`119:120`** | `OLV` | De-echo | My flesh shudders in dread of you, / and I stand in awe of your judgments. | My flesh shudders in dread of you, / and your judgments fill me with fear. | De-echo ESV ("I stand in awe" / "afraid of your judgments"); preserve יָרֵאתִי and Pass 2A matrix H4941 "judgments". |
| 33 | **`119:124`** | `OLV` | Tier separation / De-echo | Deal with your servant according to your steadfast love, / and teach me your statutes. | Act toward your servant in your steadfast love, / and instruct me in your statutes. | Break L1 OAV==OLV and L2 OLV==ODV collisions and de-echo ESV; preserve H2617 steadfast love. |
| 34 | **`119:124`** | `ODV` | Refrain harmony / Tier separation | Treat your servant in keeping with your unfailing love, / and teach me your statutes. | Treat your servant in keeping with your unfailing love, / and help me learn your statutes. | Harmonize ODV לַמְּדֵנִי חֻקֶּיךָ refrain with Part 1 (vv.12, 26, 64, 68). |
| 35 | **`119:125`** | `OLV` | Tier separation / De-echo | I am your servant; grant me discernment, / that I may know your testimonies. | I am your servant; grant me discernment, / so I may come to know your testimonies. | Break L2 OAV==OLV collision and de-echo ESV ("that I may know your testimonies"). |
| 36 | **`119:126`** | `OLV` | De-echo | It is time for Yahweh to act, / for they have broken your law. | The time has come for Yahweh to act; / they have violated your law. | De-echo ESV ("It is time for the LORD to act") while preserving active verb הֵפֵרוּ and H8451 law. |
| 37 | **`119:127`** | `OLV` | Tier separation / De-echo | Therefore I love your commandments / above gold, above purest gold. | For this reason I love your commandments / far more than gold—more than refined gold. | Break L1 OAV==OLV collision and de-echo ESV ("Therefore I love your commandments above gold, above fine gold"). |
| 38 | **`119:128`** | `OLV` | De-echo | Therefore I count all your precepts to be right in every way; / every false path I hate. | So I judge all your precepts to be right in every matter; / every path of deceit I hate. | De-echo ESV ("Therefore I consider all your precepts to be right; I hate every false way"). |
| 39 | **`119:129`** | `OLV` | De-echo | Your testimonies are wonderful; / therefore my soul keeps them. | Wondrous beyond telling are your testimonies; / that is why my soul guards them. | Eliminate verbatim ESV echo ("Your testimonies are wonderful; therefore my soul keeps them") on memorized verse; mirror fronted Hebrew. |
| 40 | **`119:130`** | `OLV` | De-echo | The unfolding of your words sheds light, / imparting discernment to the simple. | The opening of your words radiates light, / bringing discernment to the naive. | De-echo ESV ("The unfolding of your words gives light; it imparts understanding to the simple") on memorized verse; preserve HVhrmsa participle. |
| 41 | **`119:131`** | `OLV` | De-echo | I open my mouth wide and pant, / for I long after your commandments. | I open wide my mouth and gasp, / for I crave your commandments. | De-echo ESV ("I open my mouth and pant, because I long for your commandments"); reflect שָׁאַף I and hapax יָאַב. |
| 42 | **`119:132`** | `OLV` | Tier separation / De-echo | Turn to me and be gracious to me, / as is your custom toward those who love your name. | Look toward me and show me grace, / as is your custom with those who love your name. | Break L1 OAV==OLV collision and de-echo ESV ("Turn to me and be gracious to me"). |
| 43 | **`119:133`** | `OLV` | De-echo | Steady my footsteps by your promise, / and let no iniquity have dominion over me. | Order my footsteps in your promise, / and let no iniquity master me. | De-echo ESV ("Keep steady my steps... get dominion over me"); mirror הָכֵן and תַּשְׁלֶט. |
| 44 | **`119:134`** | `OLV` | Tier separation / De-echo | Redeem me from human oppression, / that I may keep your precepts. | Redeem me from the tyranny of mortals, / so that I may observe your precepts. | Break L2 OAV==OLV collision and de-echo ESV ("Redeem me from man’s oppression, that I may keep your precepts"). |
| 45 | **`119:135`** | `OLV` | Tier separation / De-echo | Make your face shine upon your servant, / and teach me your statutes. | Let your face shine on your servant, / and instruct me in your statutes. | Break 3-way L2 collision and de-echo ESV ("Make your face shine upon your servant, and teach me your statutes"). |
| 46 | **`119:135`** | `ODV` | Refrain harmony / Tier separation | Look with radiant favor upon your servant, / and teach me your statutes. | Look with radiant favor upon your servant, / and help me learn your statutes. | Break 3-way L2 collision and harmonize ODV לַמְּדֵנִי חֻקֶּיךָ refrain with Part 1 (vv.12, 26, 64, 68). |
| 47 | **`119:136`** | `OLV` | De-echo | Streams of water flow down from my eyes, / because people do not keep your law. | Channels of water stream down my eyes, / because they fail to keep your law. | De-echo ESV ("My eyes shed streams of tears, because people do not keep your law"); mirror פַּלְגֵי־מַיִם and 3cp verb. |
| 48 | **`119:137`** | `OAV` | Register (vocative O) | Righteous [are] you, O YHWH, / and upright [are] your judgments. | Righteous [are] you, YHWH, / and upright [are] your judgments. | Remove vocative O in OAV (memorized verse). |
| 49 | **`119:137`** | `OLV` | Register (vocative O) / De-echo | Righteous are you, O Yahweh, / and upright are your ordinances. | You are righteous, Yahweh, / and upright in all your ordinances. | Remove vocative O and de-echo ESV ("Righteous are you, O LORD") on memorized verse. |
| 50 | **`119:139`** | `OLV` | De-echo | My zeal consumes me, / because my adversaries forget your words. | Burning zeal has undone me, / because my foes forget your words. | Eliminate verbatim ESV echo ("My zeal consumes me, because my foes forget your words"); preserve שָׁכְחוּ. |
| 51 | **`119:140`** | `OLV` | Tier separation / De-echo | Your promise is thoroughly refined, / and your servant loves it. | Your promise is thoroughly proved pure, / so your servant loves it. | Break L2 OAV==OLV collision and de-echo ESV ("well tried, and your servant loves it") on memorized verse. |
| 52 | **`119:141`** | `OLV` | De-echo | I am lowly and despised, / yet I have not forgotten your precepts. | Small though I am and held in contempt, / I have not forgotten your precepts. | De-echo ESV ("I am small and despised, yet I do not forget your precepts"). |
| 53 | **`119:142`** | `OLV` | De-echo | Your righteousness is an everlasting righteousness, / and your law is truth. | Your righteousness endures through every age, / and your law is truth itself. | De-echo KJV/ESV ("everlasting righteousness, and your law is truth"); preserve H8451 law. |
| 54 | **`119:144`** | `OLV` | De-echo | Your testimonies are righteous forever; / grant me discernment, that I may live. | Righteous forever are your testimonies; / grant me discernment, that I may live. | Mirror fronted Hebrew word order (צֶדֶק עֵדְוֺתֶיךָ) and de-echo ESV L1. |
| 55 | **`119:145`** | `OAV` | Register (vocative O) | I have called with all [my] heart—answer me, O YHWH! / Your statutes I will guard. | I have called with all [my] heart—answer me, YHWH! / Your statutes I will guard. | Remove vocative O in OAV. |
| 56 | **`119:145`** | `OLV` | Register (vocative O) / De-echo | I call with my whole heart; answer me, O Yahweh! / I will keep your statutes. | With all my heart I cry out; answer me, Yahweh! / I will observe your statutes. | Remove vocative O and de-echo ESV ("With my whole heart I cry; answer me, O LORD! I will keep your statutes"). |
| 57 | **`119:149`** | `OAV` | Register (vocative O) | My voice hear according-to your steadfast-love; / O YHWH, according-to your judgment give-me-life. | My voice hear according-to your steadfast-love; / YHWH, according-to your judgment give-me-life. | Remove vocative O in OAV. |
| 58 | **`119:149`** | `OLV` | Register (vocative O) / De-echo | Hear my voice according to your steadfast love; / O Yahweh, according to your ordinance preserve my life. | Hear my voice in keeping with your steadfast love; / Yahweh, preserve my life by your ordinance. | Remove vocative O and de-echo ESV; preserve H2617 steadfast love and H4941 ordinance. |
| 59 | **`119:151`** | `OAV` | Register (vocative O) | Near [are] you, O YHWH, / and all your commandments [are] truth. | Near [are] you, YHWH, / and all your commandments [are] truth. | Remove vocative O in OAV. |
| 60 | **`119:151`** | `OLV` | Register (vocative O) / Tier separation / De-echo | Yet you are near, O Yahweh, / and all your commandments are truth. | Yet near at hand are you, Yahweh, / and every commandment you give is truth. | Remove vocative O, break L2 OAV==OLV collision, and de-echo ESV ("But you are near, O LORD, and all your commandments are true"). |
| 61 | **`119:152`** | `OLV` | Tier separation / De-echo | Long ago I learned from your testimonies / that you have founded them forever. | Long since I learned from your testimonies / that you established them for all time. | Break 3-way L1 collision and de-echo ESV ("Long have I known from your testimonies that you have founded them forever"). |
| 62 | **`119:152`** | `ODV` | Tier separation | Long ago I learned from your testimonies / that you established them to stand forever. | Early on I learned from your testimonies / that you established them to stand forever. | Break L1 OAV==ODV collision with idiomatic dynamic diction. |
| 63 | **`119:153`** | `OLV` | De-echo | Look upon my affliction and deliver me, / for I have not forgotten your law. | Regard my affliction and set me free, / for I have not forgotten your law. | Eliminate verbatim ESV echo ("Look on my affliction and deliver me") while avoiding OAV L1 collision; preserve H8451 law. |
| 64 | **`119:154`** | `OLV` | De-echo | Plead my cause and redeem me; / preserve my life according to your promise. | Champion my cause and redeem me; / restore my life in keeping with your promise. | Eliminate verbatim ESV echo ("Plead my cause and redeem me; give me life according to your promise"). |
| 65 | **`119:155`** | `OLV` | De-echo | Salvation is far from the wicked, / for they do not seek your statutes. | Deliverance stands far from the wicked, / because they never seek your statutes. | Eliminate verbatim ESV echo ("Salvation is far from the wicked, for they do not seek your statutes"). |
| 66 | **`119:156`** | `OAV` | Register (vocative O) | Your compassions [are] abundant, O YHWH; / according-to your judgments give-me-life. | Your compassions [are] abundant, YHWH; / according-to your judgments give-me-life. | Remove vocative O in OAV. |
| 67 | **`119:156`** | `OLV` | Register (vocative O) / De-echo | Great is your compassion, O Yahweh; / preserve my life according to your ordinances. | Abundant are your mercies, Yahweh; / restore my life by your ordinances. | Remove vocative O, mirror plural רַחֲמֶיךָ, and de-echo ESV ("Great is your mercy, O LORD"). |
| 68 | **`119:157`** | `OLV` | De-echo | Many are my persecutors and my adversaries, / yet I have not swerved from your testimonies. | Numerous are those who hound and oppose me, / yet I have not strayed from your testimonies. | De-echo ESV ("Many are my persecutors and my adversaries, but I do not swerve from your testimonies"). |
| 69 | **`119:159`** | `OAV` | Register (vocative O) | See how your precepts I love! / O YHWH, according-to your steadfast-love give-me-life. | See how your precepts I love! / YHWH, according-to your steadfast-love give-me-life. | Remove vocative O in OAV. |
| 70 | **`119:159`** | `OLV` | De-echo | Consider how I love your precepts! / Yahweh, preserve my life according to your steadfast love. | Consider how I love your precepts! / Yahweh, restore my life in keeping with your steadfast love. | De-echo ESV L2 ("give me life according to your steadfast love"); preserve H2617 steadfast love. |
| 71 | **`119:160`** | `OLV` | De-echo | The very sum of your word is truth, / and every one of your righteous ordinances endures forever. | The very sum of your word is truth, / and each of your righteous ordinances abides forever. | De-echo ESV L2 ("and every one of your righteous rules endures forever") on memorized verse; preserve רֹאשׁ sum. |
| 72 | **`119:163`** | `OLV` | De-echo | I hate and abhor falsehood, / but your law I love. | I despise and reject falsehood, / yet your law I love. | De-echo ESV ("I hate and abhor falsehood, but I love your law") while preserving H8451 law and love. |
| 73 | **`119:165`** | `OLV` | De-echo | Abundant peace belongs to those who love your law, / and for them there is no stumbling block. | Full, steady peace belongs to lovers of your law; / no stumbling block stands in their way. | De-echo ESV/NASB/CSB on memorized verse while keeping concrete "stumbling block" (מִכְשׁוֹל) and H8451 law. |
| 74 | **`119:166`** | `OAV` | Register (vocative O) | I have hoped for your salvation, O YHWH, / and your commandments I have done. | I have hoped for your salvation, YHWH, / and your commandments I have done. | Remove vocative O in OAV. |
| 75 | **`119:166`** | `OLV` | Register (vocative O) | I hope for your salvation, O Yahweh, / and I carry out your commandments. | I hope for your salvation, Yahweh, / and I carry out your commandments. | Remove vocative O in OLV. |
| 76 | **`119:167`** | `OLV` | Tier separation / De-echo | My soul keeps your testimonies, / and I love them exceedingly. | My soul guards your testimonies, / and I cherish them beyond measure. | Break L2 OAV==OLV collision and de-echo ESV ("My soul keeps your testimonies; I love them exceedingly"). |
| 77 | **`119:168`** | `OLV` | Tier separation / De-echo | I keep your precepts and your testimonies, / for all my ways are before you. | I observe your precepts and your testimonies, / for all my paths stand open before you. | Break L2 OAV==OLV collision and de-echo ESV ("I keep your precepts and testimonies, for all my ways are before you"). |
| 78 | **`119:169`** | `OAV` | Register (vocative O) | Let my ringing-cry draw-near before you, O YHWH; / according-to your word give-me-understanding. | Let my ringing-cry draw-near before you, YHWH; / according-to your word give-me-understanding. | Remove vocative O in OAV. |
| 79 | **`119:169`** | `OLV` | Register (vocative O) / De-echo | Let my cry come near before you, O Yahweh; / grant me discernment according to your word. | Let my ringing cry draw near to you, Yahweh; / grant me discernment in keeping with your word. | Remove vocative O, reflect רִנָּתִי, and de-echo ESV ("Let my cry come before you, O LORD"). |
| 80 | **`119:171`** | `OLV` | Tier separation / De-echo | May my lips overflow with praise, / for you teach me your statutes. | May my lips spill over with praise, / because you instruct me in your statutes. | Break L2 OAV==OLV collision and de-echo ESV ("for you teach me your statutes"). |
| 81 | **`119:174`** | `OAV` | Register (vocative O) | I long for your salvation, O YHWH, / and your instruction [is] my delights. | I long for your salvation, YHWH, / and your instruction [is] my delights. | Remove vocative O in OAV while preserving Pass 2A H8451 instruction. |
| 82 | **`119:174`** | `OLV` | Register (vocative O) / De-echo | I long for your salvation, O Yahweh, / and your law is my delight. | I yearn for your salvation, Yahweh, / and your law remains my delight. | Remove vocative O and de-echo ESV ("I long for your salvation, O LORD, and your law is my delight") on memorized verse. |
| 83 | **`119:176`** | `OLV` | De-echo | I have wandered off like a lost sheep; seek out your servant, / for I have not forgotten your commandments. | I have drifted like a lost sheep; seek out your servant, / for I have not forgotten your commandments. | De-echo ESV ("I have gone astray like a lost sheep; seek your servant") on closing memorized verse. |

---

## 4. Clean-Room De-Echoing & Memorized-Line Review (`119:89–176`)

| Memorized Ref(s) | Status After Pass 2B | Notes |
|---|---|---|
| **`119:89–90`** | **CLEAN (Edited)** | `v.89`: removed vocative `O` in `OAV`/`OLV`; `OLV` `stands secure in the heavens` (de-echoed ESV `firmly fixed` / NIV `stands firm`). `v.90 OLV`: `holds through every generation; / you founded the earth, and it remains secure.` (eliminated verbatim ESV echo). |
| **`119:97`** | **CLEAN (Edited)** | `OAV` preserves Pass 2A `instruction`; `OLV` L2 de-echoed to `The whole day through it is my reflection.` (preserves `H8451` `law` and `כָּל־הַיּוֹם`). |
| **`119:103`** | **CLEAN (Edited)** | `OLV` broke L2 `OAV==OLV` collision and ESV echo: `How smooth your promise tastes upon my palate— / surpassing honey to my mouth!` (reflects hapax `מָלַץ`). |
| **`119:105`** | **CLEAN (Edited)** | `OLV` de-echoed KJV/ESV/NIV while preserving fronted Hebrew order and sg. `רַגְלִי` (`foot`): `A lamp to guide my foot is your word, / and a light along my road.`. |
| **`119:114`** | **CLEAN (Edited)** | `OLV` de-echoed ESV/NIV and mirrored fronted Hebrew order: `My covert shelter and my shield are you; / upon your word I wait in hope.`. |
| **`119:129–130`** | **CLEAN (Edited)** | `v.129 OLV`: `Wondrous beyond telling are your testimonies; / that is why my soul guards them.` (fronted Hebrew). `v.130 OLV`: `The opening of your words radiates light, / bringing discernment to the naive.` (preserves `HVhrmsa` participle, distinct from ESV). |
| **`119:137`** | **CLEAN (Edited)** | Removed vocative `O` in `OAV`/`OLV`; `OLV` de-echoed ESV: `You are righteous, Yahweh, / and upright in all your ordinances.`. |
| **`119:140`** | **CLEAN (Edited)** | `OLV` broke L2 `OAV==OLV` collision and ESV echo: `Your promise is thoroughly proved pure, / so your servant loves it.`. |
| **`119:160`** | **CLEAN (Edited)** | Preserves `רֹאשׁ` (`sum [head]` / `very sum` / `entirety`); `OLV` L2 de-echoed ESV `endures forever` → `and each of your righteous ordinances abides forever.`. |
| **`119:165`** | **CLEAN (Edited)** | `OAV` preserves Pass 2A `instruction`; `OLV` de-echoed ESV/NASB/CSB while keeping concrete `stumbling block` (`מִכְשׁוֹל`): `Full, steady peace belongs to lovers of your law; / no stumbling block stands in their way.`. |
| **`119:174–176`** | **CLEAN (Edited)** | `v.174`: removed vocative `O` in `OAV`/`OLV`, preserved Pass 2A `OAV` `instruction`, `OLV` `yearn` / `remains my delight`. `v.175`: already clean & distinct. `v.176 OLV`: `I have drifted like a lost sheep; seek out your servant, / for I have not forgotten your commandments.`. |

---

## 5. Torah Synonym, Divine Name & Pass 2A Preservation Matrix (`119:89–176`)

| Term / Lock | Strong’s | Verses (`89–176`) | Tokens (`89–176`) | Verified Pattern (`OAV` / `OLV` / `ODV`) | Misses | Status |
|---|---|---:|---:|---|---:|---|
| **`תּוֹרָה`** | `H8451` | 12 (`25` ch.) | 12 (`25` ch.) | `instruction` / `law` / `instruction` *(Note: `v.1 OAV` in Part 1 also includes `[law]` parenthetical gloss; `0` `law_only`)* | 0 | **12/12 (25/25 ch.) PASS** |
| **`עֵדָה` / `עֵדוּת`** | `H5713` / `H5715` | 13 | 13 | `testimonies` / `testimonies` / `testimonies` | 0 | **13/13 PASS** |
| **`פִּקּוּדִים`** | `H6490` | 11 | 11 | `precepts` / `precepts` / `precepts` | 0 | **11/11 PASS** |
| **`חֹק`** | `H2706` | 8 | 8 | `statutes` / `statutes` / `statutes` | 0 | **8/8 PASS** |
| **`מִצְוָה`** | `H4687` | 10 | 10 | `commandment(s)` / `commandment(s)` / `command(s)` | 0 | **10/10 PASS** |
| **`מִשְׁפָּט`** | `H4941` | 13 | 13 | `judgment(s)/justice` / `ordinance(s)/judgments (v.120)/justice (v.121)/custom (v.132)` / `ruling(s)/judgment(s)/just` | 0 | **13/13 PASS** |
| **`דָּבָר`** | `H1697` | 11 | 11 | `word(s)` / `word(s)` / `word(s)` | 0 | **11/11 PASS** |
| **`אִמְרָה`** | `H565` | 11 | 11 | `utterance` / `promise` / `promise` | 0 | **11/11 PASS** |
| **`חֶסֶד`** | `H2617` | 3 (`vv.124, 149, 159`) | 3 | `steadfast-love` / `steadfast love` / `unfailing love` | 0 | **3/3 (7/7 ch.) PASS** |
| **`יְהֹוָה`** | `H3068` | 13 (`24` ch.) | 13 (`24` ch.) | `YHWH` (`13`) / `Yahweh` (`13`) / `Yahweh` (`13`) — `0 LORD` | 0 | **13/13 (24/24 ch.) PASS** |
| **`H3069` / `H3050`** | — | 0 / 0 | 0 / 0 | Absent in `vv.89–176` | 0 | **PASS** |
| **Ketiv / Qere** | `119:147, 161` | 2 | 2 | Primary tiers follow Qere (`לִדְבָרְךָ`, `וּמִדְּבָרְךָ`); notes document Ketiv | 0 | **2/2 PASS** |
| **Pass 2A Part 2 Edits** | `17` edits | 15 vv | — | `12 OAV` `H8451` `instruction` + `5 exegetical_note` (`vv.91, 92, 102, 107, 174`) preserved verbatim | 0 | **17/17 PASS** |

---

## 6. Charter v2.0 Register, Hygiene & Tier Separation Gate (`119:89–176`)

| Gate Check | Pre-Edit | Post-Edit | Status |
|---|---:|---:|---|
| Vocative `O` (`OAV`/`OLV`/`ODV`) | `22` (`12 OAV`, `10 OLV`) | **`0`** | **PASS** |
| `shall` (`OAV`/`OLV`/`ODV`) | `1` (`v.117 OLV`) | **`0`** | **PASS** |
| Other archaisms (`unto`, `lest`, `thee`, `thy`, `thou`, `ye`, `thine`, `hath`, `doth`, `-eth`, `I pray`/`I-pray`) | `2` (`v.108 OAV/OLV`) | **`0`** | **PASS** |
| `ODV` contractions (incl. possessives) | `0` | **`0`** | **PASS** |
| Whole-verse & per-line tier collisions (`OAV==OLV`, `OLV==ODV`, `OAV==ODV`) | `23` per-line pairs | **`0`** | **PASS** |
| Single `[...]` brackets in `OLV`/`ODV` | `0` | **`0`** | **PASS** |
| All-caps `LORD` across all 4 fields | `0` | **`0`** | **PASS** |
| Straight ASCII quotes (`'`/`"`) across all 4 fields | `0` | **`0`** | **PASS** |
| Unbalanced curly double/single quotes (`OAV`/`OLV`/`ODV`, double across all 4) | `0` | **`0`** | **PASS** |
| Markdown `*`/`_` across all 4 fields | `0` | **`0`** | **PASS** |
| Doubled words (`OAV`/`OLV`/`ODV`) | `0` | **`0`** | **PASS** |
| Unicode NFC compliance (all 4 fields) | `100%` | **`100%`** | **PASS** |
| Poetry flag & exact line parity (`is_poetry: true`, `l_oav==l_olv==l_odv==2`) | `88/88` | **`88/88`** | **PASS** |
| Pericope title punctuation (`: ` vs ` — ` across `P1–P22`) | `11` / `11` | **`22/22` `: `** | **PASS** |
| `exegetical_note` edits | — | **`0`** | **PASS** |
| `auditor_model` | `""` | **`""`** | **PASS** |

*(Note: A naive regex for doubled word characters in `exegetical_note` matches Hebrew character `י` in `119:166`; `exegetical_note` is untouched and byte-identical to Pass 2A.)*

---

## 7. Byte-Exact Preservation Guard (`vv.1–88`, `pericopes[:11]` & All `exegetical_note` Fields)

| Slice | Pre-Edit SHA-256 | Post-Edit SHA-256 | Match |
|---|---|---|---|
| `verses[:88]` (`sort_keys=True`) | `b7a86504d300442f039480b7324bcd552fcdbb05b3f7ad3c72272eef01dc974d` | `b7a86504d300442f039480b7324bcd552fcdbb05b3f7ad3c72272eef01dc974d` | **IDENTICAL** |
| `verses[:88]` (raw JSON dump) | `618eb8cf10c4f559784aedb7cc204abea95601d814881481177f2bcddd239e25` | `618eb8cf10c4f559784aedb7cc204abea95601d814881481177f2bcddd239e25` | **IDENTICAL** |
| Raw file slice `"verses": [` .. `{"verse": 89,` | `9b9f9ccf6f28591d36152bf9efb971b72deaee4dee6bbb0a64331e72d935015b` | `9b9f9ccf6f28591d36152bf9efb971b72deaee4dee6bbb0a64331e72d935015b` | **IDENTICAL** |
| `pericopes[:11]` (`sort_keys=True`) | `534ac987a18f0d9ada6a529d9b36d76c01f32f8af406cd81187ecf3395dadd4e` | `534ac987a18f0d9ada6a529d9b36d76c01f32f8af406cd81187ecf3395dadd4e` | **IDENTICAL** |
| All `176` `exegetical_note` fields | `42a2d632c567925a95f2fed1dbec645e494b16b885613dcdd64a4820f28f6383` | `42a2d632c567925a95f2fed1dbec645e494b16b885613dcdd64a4820f28f6383` | **IDENTICAL** |

*(Because `pericopes` `P12–P22` sit before `"verses"` in `ch_119.json`, the raw file prefix before `"verse": 89` shifted solely due to the 11 ` — ` → `: ` title edits; `verses[:88]` itself is 100% byte-identical inside the file and in both JSON serializations, and `pericopes[:11]` is 100% byte-identical.)*

---

## 8. Official Verifier Output (Post-Edit)

```text
verify_wisdom.verify_range("PSA", [119]):
{'book': 'PSA', 'chapters': 1, 'verses': 176, 'issues': ['PSA 119: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 24, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 24, 'olv_yahweh': 24, 'odv_yahweh': 24, 'poetry': 176, 'sheol_ok': 0, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}

export_bible.audit_ot_chapter("PSA", 119, src, tr):
([], [])
```
