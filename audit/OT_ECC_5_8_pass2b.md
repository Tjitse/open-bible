# Pass 2B Literary / Clean-Room Audit — Ecclesiastes (`ECC`), Chapters 5–8

- **Scope:** `ECC 5–8` (`4` chapters, `77` verses, `1,047` WLC/OSHB tokens: ch. 5 = `19 vv / 266 tok`, ch. 6 = `12 vv / 170 tok`, ch. 7 = `29 vv / 330 tok`, ch. 8 = `17 vv / 281 tok`)
- **Governance:** `CHARTER.md` v2.0, `data\ot\ECC\brief_ECC.md`, `data\ot\glossary_wisdom.json`, and certified voice baseline from `ECC 1–4`
- **Prior Pass Preserved:** All `8` Pass 2A fixes from `audit/OT_ECC_5_8_pass2a.md` verified **100% verbatim intact** (`5:5`, `5:19`, `6:12 ODV`, `7:7`, `7:15 ODV`, `7:24`, `8:14 ODV`, `8:15`).
- **Auditor Stamp:** `auditor_model: ""` intentionally preserved across all `4` chapters (Pass 3 stamps `auditor_model`).
- **Summary of Changes:** **`85` tier-field edits across `74` verses** (`OLV`: `74` edits; `ODV`: `11` edits; `OAV` and `exegetical_note`: `0` edits — strictly clean-room de-echoing, poetic sharpening of `7:1–12`, and intra-book voice/term alignment with certified `ECC 1–4`).

---

## 1. Hard-Lock, Sync & Hygiene Verification Summary

| Gate | Requirement | Verified Result |
|---|---|---|
| **ZERO-YHWH Hard Lock** | `H3068=0, H3069=0, H3050=0`; `0` `YHWH`/`Yahweh`/`Yah`/`LORD` | **PASS** (`0` across WLC & all 3 tiers/notes) |
| **`H430` (`אֱלֹהִים`)** | `21×` (`9+2+5+5`), rendered `God` in all 3 tiers | **PASS** (`21/21`, `0` drops across all 3 tiers) |
| **`H1892` (`הֶבֶל`)** | `12×` in `11` vv (`33` tier-slots), locked `vapor` / `fleeting vapor` | **PASS** (`0 / 33` failures) |
| **`ECC 1–4` Voice & Term Sync** | `רְעוּת רוּחַ` (`6:9`): `a chase after wind` (`OLV`) / `grasping at the wind` (`ODV`); `עִנְיָן` (`5:2; 8:16` `OLV`): `occupation`; `חֵלֶק` (`5:17–18` `OLV`): `portion`; `יָרֵא` (`5:6; 8:12–13`): `awe`; `טוֹב לִפְנֵי הָאֱלֹהִים` (`7:26` `OLV`): `good before God` | **PASS** (`6:9` fixed in both `OLV` and `ODV`!) |
| **Pass 2A Fixes Verbatim (`8/8`)** | `5:5` (`חָבַל II`), `5:19` (`עָנָה II`), `6:12 ODV` (`vapor`), `7:7` (`הָלַל II`), `7:15 ODV` (`vapor`), `7:24` (`8-fold`), `8:14 ODV` (`vapor`), `8:15` (`שָׁבַח II`) | **PASS** (`8/8` verbatim intact; verified programmatically) |
| **Ketiv/Qere (`5/5`)** | `5:8, 5:10, 5:17, 6:10, 7:22` — Qere followed, both cited in note | **PASS** (`kq_ok: 5/5`, `kq_pairs: 5`) |
| **Poetry / Prose Lock** | `12` poetic (`7:1–12`, exact `\n` parity) + `65` prose (`0` `\n`) | **PASS** (`2, 4, 2, 2, 2, 3, 2, 2, 2, 2, 2, 2`) |
| **Word Ratios** | Inside `[0.85, 4.20]` on every verse across all 3 tiers | **PASS** (`[1.07, 3.10]`) |
| **Cleanliness & Typography** | Balanced curly quotes (incl. multi-verse `7:27–29`), `0` ASCII quotes, `0` `behold`/`shall`/archaicisms/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language, `0` ASCII `->` | **PASS** (`0` hygiene issues) |
| **`auditor_model`** | Left `""` across `ch 5–8` | **PASS** (`''` on all `4` chapters) |

---

## 2. Key Clean-Room De-Echoing & Voice Improvements

### A. Certified `ECC 1–4` Synchronization
- **`ECC 6:9` (`רְעוּת רוּחַ`, 7th & final occurrence in `ECC`):** Replaced `a chasing after wind` (`OLV`) → **`a chase after wind`** and `like chasing the wind` (`ODV`) → **`like grasping at the wind`**, matching all prior `ECC 1–4` occurrences (`1:14, 1:17, 2:11, 2:17, 2:26, 4:4, 4:6, 4:16`).
- **`ECC 5:2; 8:16` (`עִנְיָן`, `H6045`):** Restored `occupation` in `OLV` (matching `1:13; 2:23; 2:26; 3:10; 4:8`).
- **`ECC 5:12, 5:15` (`רָעָה חוֹלָה`):** Unified both `OLV` clauses as **`sickening evil`** (matching `ODV` `sickening tragedy`).
- **`ECC 5:17; 6:12` (`מִסְפַּר יְמֵי־חַיֵּי`):** Unified `OLV` cadence as **`brief count of [the] days`**.
- **`ECC 6:1; 6:3; 7:26`:** Synced `I have observed` (`1:14; 4:4`), `takes no fill` (`4:8`), `savor good` (`2:24` in `5:17`), and `good before God` (`2:26`).
- **`ECC 7:25, 7:27` (`חֶשְׁבּוֹן`) & `7:29` (`חִשְּׁבֹנוֹת`):** Synced `reckoning` in `7:25` and `7:27`, sharpening the wordplay against `contrivances` in `7:29`.
- **`ECC 8:5–6` (`עֵת וּמִשְׁפָּט`):** Unified `hour and ... procedure` across both verses; **`ECC 8:4, 8:8` (`שִׁלְטוֹן`/`שַׁלִּיט`)**: unified `mastery`.

### B. `7:1–12` *Ṭôb* Poetic Proverbs (Exact Line Parity Preserved)
All `12` poetic verses were rewritten in `OLV` (plus `7:1, 7:7, 7:8` in `ODV`) to eliminate verbatim/near-verbatim ESV/KJV/NIV echoes (`7:1`, `7:2`, `7:3`, `7:4`, `7:5`, `7:6`, `7:7`, `7:8`, `7:9`, `7:10`, `7:11`, `7:12`), restore Hebrew-fronted **`Better...`** cadence (`7:1–3, 5, 8`), restore concrete **`choice oil`** (`7:1`), **`shelter under wisdom ... shelter under silver`** (`7:12`), and sharpen acoustic/poetic rhythm while keeping exact line counts (`2, 4, 2, 2, 2, 3, 2, 2, 2, 2, 2, 2`).

---

## 3. Complete Itemized Edit Log (`85` Tier-Field Edits across `74` Verses)

### Chapter 5 (`ch_05.json` — `25` field edits: `19` `OLV`, `6` `ODV`)

| Ref | Tier | Rationale | New Rendering |
|---|---|---|---|
| `5:1` | `OLV` | De-echo KJV/ESV (`Do not be rash with your mouth… let your words be few`) | `Do not rush ahead with your mouth, and do not let your heart hurry to bring forth a word before God; for God is in the heavens, and you are upon the earth—therefore keep your words few.` |
| `5:1` | `ODV` | Tighten cadence; keep `word` (`דָבָר`) & avoid echo of `OLV` closing | `Do not be quick to open your mouth, and do not let your heart rush to blurt out a word before God. God is in heaven and you are on earth, so say little.` |
| `5:2` | `OLV` | De-echo ESV; sync `עִנְיָן` → `occupation` (`ECC 1–4`) | `For a dream comes through heavy occupation, and a fool’s voice through a crowd of words.` |
| `5:3` | `OLV` | De-echo ESV/NASB; mirror fronted `אֵת אֲשֶׁר־תִּדֹּר שַׁלֵּם` | `Whenever you vow a vow to God, do not stall in paying it, for fools give him no delight. What you vow, pay.` |
| `5:3` | `ODV` | De-echo NIV (`When you make a vow to God, do not delay…`) | `If you make a vow to God, do not drag your feet in keeping it—fools give him no delight. Follow through on whatever you pledge.` |
| `5:4` | `OLV` | De-echo KJV/ESV (`It is better that you should not vow…`) | `Better not to vow at all than to vow and fail to pay.` |
| `5:4` | `ODV` | De-echo NIV (`It is better not to make a vow…`) | `You are better off never making a vow than making one and leaving it unkept.` |
| `5:5` | `OLV` | De-echo ESV/NIV (`lead your flesh into sin` / `work of your hands`); preserve `חָבַל II` (`ruin`) | `Do not permit your mouth to bring sin upon your flesh, and do not claim before the messenger, “It was an unwitting error.” Why should God grow incensed at your voice and ruin what your hands have made?` |
| `5:5` | `ODV` | De-echo `ruin the work of your hands` | `Do not let your mouth bring guilt upon yourself, and do not tell the temple messenger, “My vow was just a mistake.” Why provoke God to anger over your careless words and risk seeing him ruin everything your hands have made?` |
| `5:6` | `OLV` | Trim triple `many`; echo Hebrew `רָבָה` (`multiply`) | `For where dreams multiply, vapors and words multiply too; rather, stand in awe of God.` |
| `5:7` | `OLV` | De-echo ESV; reflect `גֵּזֶל` (`robbery`) literally | `Should you witness the oppression of the poor and the robbery of justice and righteousness in a province, do not be startled by the affair; for one high official watches above another, and loftier ones stand over them both.` |
| `5:7` | `ODV` | Break ESV `high official is watched by a higher` | `If you see the poor oppressed and justice and righteousness violently stripped away in a province, do not be shocked by it. One high official is monitored by a higher one, and higher authorities still loom over them both.` |
| `5:8` | `OLV` | Tighten redundant `for all in every way`; reflect Qere `הוּא` | `Yet the gain of a land overall is this: even a king is served by a tilled field.` |
| `5:9` | `OLV` | De-echo ESV; preserve `כֶּסֶף` (`silver`) | `A lover of silver never has his fill of silver, nor a lover of abundance of his yield. This too is vapor.` |
| `5:9` | `ODV` | De-echo NIV (`Whoever loves money never has enough…`) | `Those who crave money never have enough of it, and those who crave a vast fortune are never content with what it yields. This, too, is fleeting vapor.` |
| `5:10` | `OLV` | De-echo ESV/NIV (`feast his eyes`); follow Qere `רְאוּת` | `As wealth multiplies, so do those who eat it; what advantage remains to its owner, except looking at it with his eyes?` |
| `5:11` | `OLV` | De-echo ESV (`Sweet is the sleep… will not let him sleep`); `surfeit` for `שָׂבָע` | `A laborer’s sleep is sweet, whether he eats little or much; yet the surfeit of the rich denies him sleep.` |
| `5:12` | `OLV` | De-echo ESV (`grievous evil… to his own hurt`); match `רָעָה חוֹלָה` (`sickening evil`) | `I have seen a sickening evil under the sun: wealth guarded by its owner to his own harm.` |
| `5:13` | `OLV` | De-echo ESV (`lost in a bad venture`) | `That wealth vanished in an ill-fated enterprise; when he fathered a son, not a thing remained in his hand.` |
| `5:14` | `OLV` | De-echo ESV; remove clunky `return to depart as he came` | `Just as he emerged from his mother’s womb, he will go back naked, the way he came; nothing from his toil will he bear off in his hand.` |
| `5:15` | `OLV` | De-echo ESV; sync `sickening evil` with `5:12` and `This too` with `ECC 1–4` | `This too is a sickening evil: in every respect, as he arrived, so he departs; what gain belongs to the one who toils for the wind?` |
| `5:16` | `OLV` | De-echo ESV (`Moreover, all his days…`) | `All his days as well he eats in darkness, with heavy vexation, illness, and resentment.` |
| `5:17` | `OLV` | De-echo ESV (`Behold, what I have seen…`); sync `savor good` (`2:24`) & preserve Qere `חַיָּיו` (`of his life`) | `Look—this is what I have seen to be good and seemly: to eat and drink and savor good in all the toil at which a person labors under the sun, through the brief count of the days of his life that God gives him, for that is his portion.` |
| `5:18` | `OLV` | De-echo ESV (`Everyone also to whom God has given…`) | `So too, whenever God grants someone wealth and holdings and empowers him to enjoy them, to take up his portion and be glad in his toil—this is the gift of God.` |
| `5:19` | `OLV` | De-echo ESV (`keeps him occupied with joy in his heart`); honor `עָנָה II` (`busied`) | `For he will seldom dwell on the days of his life, because God keeps him busied with the gladness of his heart.` |

### Chapter 6 (`ch_06.json` — `11` field edits: `10` `OLV`, `1` `ODV`; `6:4–5` & `6:12 ODV` untouched)

| Ref | Tier | Rationale | New Rendering |
|---|---|---|---|
| `6:1` | `OLV` | De-echo ESV; sync `I have observed` (`1:14; 4:4`) | `There is an evil I have observed under the sun, and it presses heavily on humankind:` |
| `6:2` | `OLV` | De-echo ESV; literal `evil sickness` (`חֳלִי רָע`) | `someone to whom God grants wealth, holdings, and honor, leaving him short of nothing his soul craves—yet God does not give him leave to enjoy it, and an outsider consumes it instead. This is vapor and an evil sickness.` |
| `6:3` | `OLV` | De-echo ESV; sync `takes no fill` (`4:8`) | `Even if a man sires a hundred children and lives many years—long as the count of his years may run—yet his soul takes no fill of good, and no burial is given him either, I say a stillborn child is better off than he.` |
| `6:6` | `OLV` | De-echo ESV; tighten `one same` → `one place`, literal `see good` | `Even should he live a thousand years twice over yet never see good, do not all arrive at one place?` |
| `6:7` | `OLV` | Tighten dry gnomic cadence | `All human toil is for the mouth, yet the appetite goes unfilled.` |
| `6:8` | `OLV` | De-echo ESV (`what advantage… conduct himself before the living`) | `What advantage does the wise person hold over the fool? What gain has the poor person who knows how to walk before the living?` |
| `6:9` | `OLV` | **Sync `ECC 1–4` (`a chase after wind`)** + de-echo ESV | `Better the sight of the eyes than roaming desire. This too is vapor and a chase after wind.` |
| `6:9` | `ODV` | **Sync `ECC 1–4` (`grasping at the wind`)** | `It is far better to enjoy what is right in front of your eyes than to let your cravings drift endlessly. Yet this, too, is fleeting vapor—like grasping at the wind.` |
| `6:10` | `OLV` | De-echo ESV; preserve legal nuance of `דִּין` (`plead a case`) | `Whatever exists has already received its name, and what a mortal is lies plainly known; he cannot plead a case against One stronger than he.` |
| `6:11` | `OLV` | De-echo ESV/NIV (`The more words, the more…`) | `For many words multiply vapor; what advantage does that yield to humankind?` |
| `6:12` | `OLV` | De-echo ESV; remove `life… life` repetition; sync `brief count` (`5:17`) | `Who knows what is truly good for a mortal while he lives his brief count of vaporous days, spent like a passing shadow? And who can tell him what will unfold after him under the sun?` |

### Chapter 7 (`ch_07.json` — `32` field edits: `28` `OLV`, `4` `ODV`; `7:15` & Pass 2A notes untouched)

| Ref | Tier | Rationale | New Rendering |
|---|---|---|---|
| `7:1` | `OLV` | De-echo ESV/NIV; front `Better`; literal `choice oil` (`2` lines) | `Better a good name than choice oil,\nand the day of death than the day of birth.` |
| `7:1` | `ODV` | Break echo `is better than the day of birth` (`2` lines) | `A good reputation is worth more than costly perfume,\nand the day of death surpasses the day of birth.` |
| `7:2` | `OLV` | De-echo KJV/ESV (`4` lines) | `Better to enter a house of mourning\nthan to go to a banquet hall;\nfor that is the end of every mortal,\nand the living will set it upon his heart.` |
| `7:3` | `OLV` | De-echo KJV/ESV (`sadness of countenance… heart is made glad`) (`2` lines) | `Better is grief than laughter,\nfor through a sober face the heart grows well.` |
| `7:4` | `OLV` | De-echo KJV/ESV/NRSV/NASB (`2` lines) | `The heart of the wise stays in the house of mourning,\nthe heart of fools in the house of revelry.` |
| `7:5` | `OLV` | De-echo KJV/ESV/NIV; preserve participle `שֹׁמֵעַ` (`2` lines) | `Better to hear the rebuke of the wise\nthan to be the one hearing a fool’s song.` |
| `7:6` | `OLV` | De-echo KJV/ESV (`crackling of thorns under a pot`) (`3` lines) | `Like the snap of burning thorns under a kettle,\nso goes the laughter of a fool;\nthis too is vapor.` |
| `7:7` | `OLV` | De-echo NIV verbatim (`Extortion turns a wise person into a fool…`) (`2` lines) | `Surely extortion makes a fool of the wise,\nand a bribe destroys the heart.` |
| `7:7` | `ODV` | De-echo NIV (`2` lines) | `Extortion can turn even a wise person senseless,\nand taking a bribe clouds the mind.` |
| `7:8` | `OLV` | De-echo ESV verbatim; literal `lofty` (`גְּבַהּ`) (`2` lines) | `Better a matter’s close than its opening;\nbetter a patient spirit than a lofty one.` |
| `7:8` | `ODV` | De-echo NIV/ESV (`2` lines) | `How something finishes matters more than how it starts,\nand a steady spirit outweighs an arrogant one.` |
| `7:9` | `OLV` | De-echo ESV/KJV (`2` lines) | `Do not rush in spirit toward anger,\nfor anger makes its home in the bosom of fools.` |
| `7:10` | `OLV` | De-echo ESV/NIV (`2` lines) | `Do not say, “How is it that bygone days outshone these?”\nFor it is not out of wisdom that you pose such a question.` |
| `7:11` | `OLV` | De-echo ESV (`2` lines) | `Good is wisdom paired with an inheritance,\nan advantage for those who see the sun.` |
| `7:12` | `OLV` | De-echo ESV; concrete `shelter` (`בְּצֵל`) & `silver` (`כָּסֶף`) (`2` lines) | `For shelter under wisdom is like shelter under silver,\nyet knowledge holds this edge: wisdom keeps its owner alive.` |
| `7:13` | `OLV` | De-echo KJV/ESV/NIV (`Consider the work of God…`) | `Look upon the work of God: who has power to straighten what he has made crooked?` |
| `7:14` | `OLV` | De-echo ESV (`In the day of prosperity…`) | `On a day of prosperity, rejoice; on a day of adversity, reflect: God has set this beside that, so no human being can find out what follows after him.` |
| `7:16` | `OLV` | De-echo ESV; Hithpael nuance `play the sage` | `Do not be righteous to excess, nor play the sage overmuch; why undo yourself?` |
| `7:17` | `OLV` | De-echo ESV/NIV; mirror `7:16` & literal `בְּלֹא עִתֶּךָ` | `Do not be wicked to excess, and do not become a fool; why die when it is not your time?` |
| `7:18` | `OLV` | De-echo ESV; preserve `כֻּלָּם` (`all`) | `Well it is to grip the one without letting go of the other; the one who fears God will come out clear of them all.` |
| `7:19` | `OLV` | De-echo ESV (`Wisdom gives strength to the wise man…`) | `Wisdom gives the wise greater strength than ten rulers seated in a city.` |
| `7:20` | `OLV` | De-echo ESV (`Surely there is not a righteous man on earth…`) | `No righteous person exists on earth who does good without sinning.` |
| `7:20` | `ODV` | De-echo NIV (`not a single righteous person on earth`) | `Indeed, no one on earth is so righteous that they always do good and never sin.` |
| `7:21` | `OLV` | De-echo ESV; literal `lend your heart` | `Do not lend your heart to every word people speak, or you may hear your own servant cursing you;` |
| `7:22` | `OLV` | De-echo ESV | `for in your own heart you know how often you too have cursed others.` |
| `7:23` | `OLV` | De-echo ESV (`All this I have tested by wisdom…`) | `All of this I put to the proof with wisdom. I said, “I will become wise”—yet it kept its distance from me.` |
| `7:24` | `OLV` | De-echo ESV (`deep, very deep`) | `What has been lies far away, deep beyond depth—who can uncover it?` |
| `7:25` | `OLV` | De-echo ESV; restore `אֲנִי וְלִבִּי` & `reckoning` (`חֶשְׁבּוֹן`) | `I set myself—my very heart—to know, to search, and to track down wisdom and the reckoning of things, and to recognize wickedness as folly and foolishness as madness.` |
| `7:26` | `OLV` | De-echo ESV; sync `good before God` (`2:26`); keep `dragnets` (`חֵרֶם II`) | `And I find her more bitter than death—the woman who is snares, her heart dragnets, her hands fetters. The one who is good before God escapes her, yet the sinner is seized by her.` |
| `7:27` | `OLV` | De-echo ESV; sync `reckoning` (`7:25`); keep `Qoheleth` | `“Look—this I have found,” says Qoheleth, “setting one thing beside another to reach the reckoning,` |
| `7:28` | `OLV` | De-echo KJV/ESV; preserve triple `found` (`מָצָא` motif) | `what my soul kept seeking yet did not find: one man out of a thousand I found, yet among all these I found no woman.` |
| `7:29` | `OLV` | De-echo ESV; mirror `חֶשְׁבּוֹן` / `חִשְּׁבֹנוֹת` (`contrivances`) | `Only this I found: God made humankind upright, yet they went searching for many contrivances.”` |

### Chapter 8 (`ch_08.json` — `17` field edits: `17` `OLV`, `0` `ODV`; `8:14 ODV` & `8:15` note untouched)

| Ref | Tier | Rationale | New Rendering |
|---|---|---|---|
| `8:1` | `OLV` | De-echo ESV; resolve antecedent cleanly (`a stern countenance`) | `Who compares with the wise? Who knows how to interpret a matter? Wisdom brightens a person’s face, and a stern countenance is softened.` |
| `8:2` | `OLV` | De-echo ESV; drop unsourced `sacred`; literal `the oath of God` | `My word is this: heed the king’s decree, for the sake of the oath of God.` |
| `8:3` | `OLV` | De-echo ESV; vivid `plant your feet` (`תַּעֲמֹד`) | `Do not rush to withdraw from his sight, nor plant your feet behind an evil cause; he carries out whatever he desires,` |
| `8:4` | `OLV` | De-echo ESV; sync `mastery` (`שִׁלְטוֹן`) with `8:8` | `since a king’s word bears royal mastery; who can ask him, “What are you doing?”` |
| `8:5` | `OLV` | De-echo ESV; sync `hour and … procedure` with `8:6` | `One who guards a command meets no harm, and a wise heart discerns both the appointed hour and the right procedure;` |
| `8:6` | `OLV` | De-echo ESV; clean antecedent `every mortal` | `for every affair has its hour and its procedure, even though human misery weighs heavily upon every mortal.` |
| `8:7` | `OLV` | De-echo ESV verbatim | `He has no knowledge of what lies ahead; who can declare to him how it will unfold?` |
| `8:8` | `OLV` | De-echo KJV/ESV; keep doubled `spirit` & `imprisoned` (`כָּלָא`) | `No mortal holds mastery over the spirit to keep the spirit imprisoned, nor rules the day of death; there is no release from battle, and wickedness will never rescue the one who wields it.` |
| `8:9` | `OLV` | De-echo ESV; avoid repeating `ODV` `lords over` | `I saw all of this as I turned my heart to every deed carried out under the sun—a time when one human rules over another to his harm.` |
| `8:10` | `OLV` | Tighten cadence; keep MT `faded from memory` (`were forgotten`) | `Then I watched the wicked borne to their graves—those who came and went from the sacred precinct—yet they faded from memory in the city where they had acted so. This too is vapor.` |
| `8:11` | `OLV` | De-echo KJV/ESV verbatim (`sentence against an evil deed…`) | `Because the verdict against a wicked deed is not swiftly carried out, the heart of humanity grows full within them to do evil.` |
| `8:12` | `OLV` | De-echo ESV verbatim; keep `fear God` + `awe before him` | `Though a sinner commits wrong a hundred times and stretches out his life, still I know good awaits those who fear God, who hold themselves in awe before him;` |
| `8:13` | `OLV` | De-echo ESV; mirror `8:12` (`good awaits` / `awe before God`) | `yet no good awaits the wicked, nor will he lengthen his days—fleeting as a shadow—because he holds no awe before God.` |
| `8:14` | `OLV` | De-echo ESV verbatim; keep doubled `vapor` | `Here is a vapor playing out upon the earth: the righteous receive what matches the deeds of the wicked, and the wicked receive what matches the deeds of the righteous. I concluded that this too is vapor.` |
| `8:15` | `OLV` | De-echo ESV/NIV; honor `שָׁבַח II` (`praised`) & clean `a person… him` | `So I praised gladness, because a person holds nothing better under the sun than to eat, drink, and take joy—and this will travel beside him through his toil, across the days of life God grants him under the sun.` |
| `8:16` | `OLV` | De-echo ESV; sync `occupation` (`עִנְיָן`, `ECC 1–4`) | `When I set my heart to know wisdom and to survey the occupation carried on upon the earth—where neither by day nor by night do one’s eyes see sleep—` |
| `8:17` | `OLV` | De-echo ESV; keep triple `מָצָא` (`grasp / find / find`) | `then I saw the whole work of God: no human can grasp the work unfolding under the sun. However hard a mortal labors in searching, he will never find it; even if the wise claim to know, they cannot find it.` |

---

## 4. Post-Edit Automated Verification Output

- **`export_bible.audit_ot_chapter("ECC", ch, src, tr)` (`ch = 5..8`):**
  - `ch 05: ([], [])` (`auditor_model=''`)
  - `ch 06: ([], [])` (`auditor_model=''`)
  - `ch 07: ([], [])` (`auditor_model=''`)
  - `ch 08: ([], [])` (`auditor_model=''`)
- **`verify_wisdom.verify_range("ECC", range(5, 9))`:**
  - `{'book': 'ECC', 'chapters': 4, 'verses': 77, 'issues': ['ECC 5: missing auditor_model', 'ECC 6: missing auditor_model', 'ECC 7: missing auditor_model', 'ECC 8: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 12, 'sheol_ok': 0, 'kq_ok': 5, 'kq_total': 5, 'kq_pairs': 5, 'auditor_ok': 0}`
  - **`0` warnings**, **`0` non-auditor issues** (only the `4` expected `missing auditor_model` notices).
- **Pass 2A Verbatim Check:** `8/8` **PASS**.
- **`H1892` (`vapor`) Lock (`33` tier-slots):** **`0 / 33` failures**.
- **`H430` (`God`) Lock (`21×` across `3` tiers):** **`0` drops**.
- **Word Ratio Range:** **`[1.07, 3.10]`** (well inside `[0.85, 4.20]`).
- **Poetry Line Counts (`7:1–12`):** `[(1, 2, 2, 2), (2, 4, 4, 4), (3, 2, 2, 2), (4, 2, 2, 2), (5, 2, 2, 2), (6, 3, 3, 3), (7, 2, 2, 2), (8, 2, 2, 2), (9, 2, 2, 2), (10, 2, 2, 2), (11, 2, 2, 2), (12, 2, 2, 2)]`.
- **Hygiene Issues:** **`0`**.
