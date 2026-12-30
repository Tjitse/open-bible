# Pass 2B Literary & Clean-Room Audit — Psalms (`PSA`) Batch B15: Chapters 80–85

- **Scope:** `PSA 80–85` (`6` chapters, `91` MT verses: `5` prose superscriptions [`80:1, 81:1, 83:1, 84:1, 85:1`] / `86` poetic incl. Cat B `82:1`; Elohistic Psalter concludes at `Ps 83` → Yahwistic appendix begins at `Ps 84–85`)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`
- **Prior Audit Preserved:** `audit/OT_PSA_80_85_pass2a.md` (**all `17/17` Pass 2A edits preserved** — `0` changes made to `exegetical_note`; `82:8 OLV` retains Pass 2A `yourself` verbatim!)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on all `6` chapters** (`ch_80..85.json`, awaiting Pass 3 / final sign-off)
- **Summary of Pass 2B Edits:** **`107` distinct verse-tier field edits** (`109` total replacement operations incl. two follow-up echo-probe polishes) across **`76` unique verses** (`0` `exegetical_note` edits):
  - **`ch_80.json`:** `18` vv, `27` field edits (`4 OAV`, `18 OLV`, `5 ODV`)
  - **`ch_81.json`:** `14` vv, `18` field edits (`1 OAV`, `14 OLV`, `3 ODV`)
  - **`ch_82.json`:** `8` vv, `13` field edits (`1 OAV`, `8 OLV`, `4 ODV`)
  - **`ch_83.json`:** `14` vv, `17` field edits (`1 OAV`, `14 OLV`, `2 ODV`)
  - **`ch_84.json`:** `11` vv, `18` field edits (`3 OAV`, `11 OLV`, `4 ODV`)
  - **`ch_85.json`:** `11` vv, `14` field edits (`1 OAV`, `11 OLV`, `2 ODV`)
  - **Key wins:** cleared **all verbatim/near-verbatim KJV/ESV/NIV/NASB/BSB/CSB echoes** (`0/58` echo-probe hits post-edit), **harmonized the threefold `80:4, 8, 20` refrain** across all `3` tiers while preserving real MT divine-name escalations and `80:20` asyndeton, eliminated **all vocative `O`s across ALL `3` tiers** (`0` remaining in `OAV`, `OLV`, or `ODV`), cleared **all `OLV` `shall`s** (`0` in `OLV`/`ODV`, incl. `82:8 OLV` `shall inherit → will inherit` preserving Pass 2A `yourself`), cleared both `OAV` `unto` archaisms (`80:12, 84:8`), broke **all `12` high-similarity tier collisions** (`0` remaining), and restored explicit masculine `you`/`yourself` across all `3` tiers on all `7/7` false `Sp2fs` verses (`80:18 ODV`, `83:2 OLV/ODV`).

---

## 1. Summary Verdict & Hard-Lock Matrix

| Gate / Hard Lock | Expected | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Prose / Poetry | `6` / `91` / `5` prose / `86` poetic (Cat B `82:1`) | `6` / `91` / `5` prose (`0` `\n`) / `86` poetic (`l_oav == l_olv == l_odv >= 2` on all `86` vv) | **PASS** |
| `H430` (`God` / `gods`) | `24` (`80`: 5; `81`: 4; `82`: 4; `83`: 3; `84`: 7; `85`: 1) | **`24`** in WLC source; plus `7× H410` (`80:11; 81:10 [2×]; 82:1; 83:2; 84:3; 85:9`) — faithfully rendered across all `3` tiers (`82:1, 6` preserve `gods`!) | **PASS** |
| `H3068` (`יְהֹוָה`) | **`17`** (`80`: 2; `81`: 2; `82`: 0; `83`: 2; `84`: 7; `85`: 4) | `OAV`: **`17 YHWH`**, `OLV`: **`17 Yahweh`**, `ODV`: **`17 Yahweh`**, `0` all-caps `LORD` | **PASS** |
| `H3069` / `H3050` / `Sheol` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| `H5542` (*Selah*) | **`6`** (`81:8, 82:2, 83:9, 84:5, 84:9, 85:3`) | **`6/6`** on dedicated `\nSelah` lines across all `3` tiers | **PASS** |
| Ketiv / Qere (`85:2`) | `1/1` (`שבות` / `שְׁבִית`) | `1/1` (*Qere* in all `3` main tiers; both forms untouched in note) | **PASS** |
| False `Sp2fs` (`7×` pausal `2ms`) | `80:16, 80:18, 81:9, 83:2, 84:6, 84:13, 85:7` | **`7/7` explicit masculine `you`/`yourself` across ALL `3` tiers** *(tightened `80:18 ODV` and `83:2 OLV/ODV`)* | **PASS (Edited)** |
| `80:6` `שָׁלִישׁ` (`H7991`) | *measure / bowl* (`0` `sistrum`) | `OAV`: `full-measure [bowl]`; `OLV`: `full measure`; `ODV`: `brimming bowlful` — `0` `sistrum` | **PASS** |
| Pass 2A Edits Preserved | **`17/17`** | **`17/17` verified intact** (`0` `exegetical_note` edits; `82:8 OLV` preserves `yourself`) | **PASS** |
| Vocative `O` (`OAV`/`OLV`/`ODV`) | `0` | **`0`** across ALL `3` tiers *(cleared `OAV`, `OLV`, `ODV`)* | **PASS (Edited)** |
| `OLV` / `ODV` Register Gate | `0` `shall`, `Oh`, contractions, archaisms, `lest`, vocative `O` | **`0`** in `OLV` & `ODV` *(incl. `80:4, 8, 19, 20; 81:10; 82:7, 8` `shall` cleared; analytical `OAV` retains `shall` only in `81:10` Decalogue formula & `82:7` prophetic decree; both `OAV` `unto`s at `80:12, 84:8` → `to`)* | **PASS (Edited)** |
| Tier Collisions (Jaccard > `0.85` `OAV`/`OLV`, > `0.78` `OLV`/`ODV`) | `0` collisions | **Cleared all `12` pre-edit flags; now `0` collisions across all `86` poetic vv** | **PASS (Edited)** |
| Clean-Room Echo Probe (`58` targeted patterns) | `0` verbatim commercial echoes | **`0/58` hits** across `OLV` and `ODV` | **PASS (Edited)** |
| Quote / Bracket / Hygiene / NFC | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, NFC | **`0` issues** across all `91` vv (`NFC=True` on all `6` files) | **PASS** |
| `auditor_model` | Keep `""` on all `6` chapters | `""` on `ch_80..85.json` | **PASS** |

---

## 2. Threefold Refrain Harmonization (`PSA 80:4, 8, 20`)

Preserves exact MT divine-name progression (`אֱלֹהִים` → `אֱלֹהִים צְבָאוֹת` → `יְהוָה אֱלֹהִים צְבָאוֹת`) and `80:20`’s asyndetic break between `הֲשִׁיבֵנוּ` and `הָאֵר` (`;` in vv. `4, 8` → `!` in v. `20`):

| Ref | `OAV` | `OLV` | `ODV` |
|---|---|---|---|
| **`80:4`** (`אֱלֹהִים`) | `God, restore [turn-back] us, / and make your face shine, that we may be-saved!` | `God, turn us back to you; / brighten your face over us, and we will be delivered!` | `God, bring us back to favor; / turn your radiant face our way, and rescue us!` |
| **`80:8`** (`אֱלֹהִים צְבָאוֹת`) | `God of Hosts, restore us, / and make your face shine, that we may be-saved!` | `God of Hosts, turn us back to you; / brighten your face over us, and we will be delivered!` | `God of Hosts, bring us back to favor; / turn your radiant face our way, and rescue us!` |
| **`80:20`** (`יְהוָה אֱלֹהִים צְבָאוֹת`) | `YHWH, God of Hosts, restore us! / Make your face shine, that we may be-saved!` | `Yahweh, God of Hosts, turn us back to you! / Brighten your face over us, and we will be delivered!` | `Yahweh, God of Hosts, bring us back to favor! / Turn your radiant face our way, and rescue us!` |

---

## 3. High-Risk Clean-Room Spotlight Clearances

| Ref | Prior Commercial Echo Risk | Pass 2B Resolution (`OLV` / `ODV`) |
|---|---|---|
| **`84:2`** [`84:1`] | ESV/CSB *How lovely is your dwelling place* | `OLV`: *How cherished are your dwelling places, / Yahweh of Hosts!* · `ODV`: *How deeply treasured is your home, / Yahweh of Hosts!* |
| **`84:3`** [`84:2`] | ESV/NIV *My soul longs/yearns, faints, for the courts of the LORD* | `OLV`: *My very soul pines, growing faint for Yahweh’s courts; / my heart and my flesh break forth in song to the living God.* |
| **`84:4`** [`84:3`] | ESV/NIV *Even the sparrow finds a home, and the swallow a nest for herself* | `OLV`: *Even the small bird secures a lodging, / and the swallow weaves herself a nest to shelter her young— / right near your altars, Yahweh of Hosts, / my King and my God!* · `ODV`: *Even a tiny bird discovers a place to live, / and the swallow builds a nest to raise her chicks— / close beside your altars, Yahweh of Hosts, / my King and my God!* |
| **`84:5`** [`84:4`] | ESV/NIV *Blessed are those who dwell in your house, ever singing your praise* | `OLV`: *Blessed are all who make their home in your house; / endlessly they sing forth your praise. / Selah* |
| **`84:11`** [`84:10`] | ESV/NIV *Better is one day in your courts than a thousand elsewhere* | Already clean-room: `OLV`: *For a single day within your courts surpasses a thousand elsewhere; / I would rather stand at the threshold of my God’s house / than make my home inside the tents of wickedness.* |
| **`84:12`** [`84:11`] | ESV *sun and shield; bestows favor and honor; no good thing does he withhold* | `OLV`: *For Yahweh God stands as both sun and shield; / Yahweh grants grace and honor; / he refuses no good gift to those who walk in integrity.* |
| **`85:11`** [`85:10`] | ESV/NRSV *Steadfast love and faithfulness meet; righteousness and peace kiss each other* | `OLV`: *Steadfast love and truth have come face to face; / righteousness and peace have met with a kiss.* · `ODV`: *Unfailing love and faithfulness arrive in warm embrace; / righteousness and peace greet each other with a kiss.* |

---

## 4. Itemized Surgical Edits (`107` Distinct Field Edits Across `76` Verses)

### `ch_80.json` (`18` vv, `27` field edits: `4 OAV`, `18 OLV`, `5 ODV`)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `80:2` | `OLV` | Clear ESV/NRSV echo + drop vocative `O` + break `OAV`/`OLV` 0.90 overlap | `Pay heed, Shepherd of Israel,\nyou who guide Joseph as a flock;\nyou who sit above the cherubim, break forth in light!` |
| `80:3` | `OLV` | Clear ESV `stir up your might` echo | `Before Ephraim, Benjamin, and Manasseh,\nawaken your strength,\nand come to our deliverance!` |
| `80:4` | `OAV` | Drop vocative `O` (no Hebrew particle) | `God, restore [turn-back] us,\nand make your face shine, that we may be-saved!` |
| `80:4` | `OLV` | Harmonized refrain (`אֱלֹהִים`); clear KJV/ESV/NIV echo, `O`, `shall` | `God, turn us back to you;\nbrighten your face over us, and we will be delivered!` |
| `80:4` | `ODV` | Harmonized refrain (`אֱלֹהִים`); clear ESV/NIV echo, `O` | `God, bring us back to favor;\nturn your radiant face our way, and rescue us!` |
| `80:5` | `OLV` | Drop vocative `O`; match MT sg. `תְּפִלַּת` (`prayer`) | `Yahweh, God of Hosts,\nhow long will you fume with wrath against your people’s prayer?` |
| `80:6` | `OLV` | Clear ESV/KJV echo; retain `שָׁלִישׁ I` (`full measure`) | `You have fed them bread soaked in tears,\nand poured them tears to drink by the full measure.` |
| `80:8` | `OAV` | Drop vocative `O` | `God of Hosts, restore us,\nand make your face shine, that we may be-saved!` |
| `80:8` | `OLV` | Harmonized refrain (`אֱלֹהִים צְבָאוֹת`); clear echo, `O`, `shall` | `God of Hosts, turn us back to you;\nbrighten your face over us, and we will be delivered!` |
| `80:8` | `ODV` | Harmonized refrain (`אֱלֹהִים צְבָאוֹת`); clear echo, `O` | `God of Hosts, bring us back to favor;\nturn your radiant face our way, and rescue us!` |
| `80:9` | `OLV` | Clear NIV verbatim echo; retain `נָסַע + גָּרַשׁ + נָטַע` | `Out of Egypt you pulled up a vine;\nyou cast out the nations and planted it.` |
| `80:10` | `OLV` | Clear ESV echo | `You swept the soil clear before it;\nit drove down deep roots and overspread the land.` |
| `80:11` | `OLV` | Clear ESV verbatim echo + break `OAV`/`OLV` 0.86 overlap | `The mountains lay hidden beneath its shade,\nand the cedars of God beneath its spreading boughs.` |
| `80:12` | `OAV` | Replace archaic `unto` → `to` | `It sent-out its branches as-far-as [the] Sea,\nand to [the] River its shoots.` |
| `80:12` | `OLV` | Clear ESV echo | `It stretched its boughs out to the Sea,\nand extended its young shoots to the River.` |
| `80:13` | `OLV` | Clear ESV echo | `Why then have you breached its stone fences,\nso that every traveler on the road strips its grapes?` |
| `80:14` | `OLV` | Distance from ESV `boar from the forest ravages it` | `The wild boar out of the woodland ravages it,\nand the roaming creatures of the field graze upon it.` |
| `80:15` | `OAV` | Drop vocative `O` | `God of Hosts, turn-back, please!\nLook-down from [the] heavens and see,\nand attend-to [visit] this vine,` |
| `80:15` | `OLV` | Drop vocative `O` + clear ESV/KJV echo | `God of Hosts, turn back to us, we pray!\nLook down from the heavens and watch;\nvisit and tend this vine,` |
| `80:15` | `ODV` | Drop vocative `O` | `God of Hosts, please turn back to us!\nLook down from heaven and see our plight;\ncome tend and care for this vine,` |
| `80:16` | `OLV` | Clear ESV echo; retain masculine `yourself` (false `Sp2fs`) | `the very rootstock planted by your right hand,\nand the son you braced with strength for yourself.` |
| `80:17` | `OLV` | Clear ESV/KJV echo | `Set ablaze with fire and hacked away—\nbefore the rebuke of your face, let them perish!` |
| `80:18` | `OLV` | Clear ESV echo; retain `son of man` & masculine `yourself` | `Place your hand upon the man at your right side,\nupon the son of man you fortified for yourself!` |
| `80:18` | `ODV` | Restore explicit masculine `yourself` (false `Sp2fs` `לָּךְ`) | `May your hand rest in power upon the man at your right hand,\nupon the son of man whom you strengthened for yourself!` |
| `80:19` | `OLV` | Clear `OLV` `shall` + ESV echo | `Then we will never pull away from you;\nrestore our life, and we will invoke your name!` |
| `80:20` | `OLV` | Harmonized refrain (`יְהוָה אֱלֹהִים צְבָאוֹת` + `!`); clear `O`, `shall`, echo | `Yahweh, God of Hosts, turn us back to you!\nBrighten your face over us, and we will be delivered!` |
| `80:20` | `ODV` | Harmonized refrain (`יְהוָה אֱלֹהִים צְבָאוֹת` + `!`); clear echo | `Yahweh, God of Hosts, bring us back to favor!\nTurn your radiant face our way, and rescue us!` |

### `ch_81.json` (`14` vv, `18` field edits: `1 OAV`, `14 OLV`, `3 ODV`)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `81:2` | `OLV` | Clear ESV echo + break `OAV`/`OLV` 0.93 overlap | `Ring out with joy to God our stronghold;\nraise a festival shout to the God of Jacob!` |
| `81:5` | `OLV` | Clear ESV/NASB echo | `For this stands as a fixed decree for Israel,\na ruling belonging to the God of Jacob.` |
| `81:6` | `OLV` | Clear ESV echo; preserve `עֵדוּת, עַל, שְׂפַת` | `He laid it down as a witness within Joseph\nwhen he marched forth against the land of Egypt.\nA speech I never knew now reaches my ears:` |
| `81:7` | `OLV` | Clear ESV echo; keep MT `3ms` `his` | `“I lifted the forced load off his shoulder;\nhis hands were released from the clay basket.` |
| `81:8` | `OLV` | Clear ESV verbatim echo; retain `\nSelah` | `When trouble struck you cried out, and I pulled you free;\nfrom the hidden shroud of thunder I answered you;\nat the waters of Meribah I put you to the proof.\nSelah` |
| `81:9` | `OAV` | Drop vocative `O`; keep masculine `you` | `Hear, my people, and let me admonish [testify-against] you;\nIsrael, if-only you would listen to me!` |
| `81:9` | `OLV` | Drop `2×` vocative `O` + clear ESV echo; keep masculine `you` | `Listen, my people, while I bring my charge against you;\nIsrael, if only you would heed my voice!` |
| `81:9` | `ODV` | Drop vocative `O`; keep masculine `you` | `Listen, my people, while I give you a solemn warning:\nIsrael, if only you would listen to me!` |
| `81:10` | `OLV` | Clear `2×` `OLV` `shall` + verbatim ESV Decalogue echo | `No alien god is to stand among you,\nnor may you bow low before any foreign god.` |
| `81:11` | `OLV` | Clear ESV echo + break `OLV`/`ODV` 0.95 overlap; lock `Yahweh` | `I am Yahweh your God,\nthe one who led you up from the land of Egypt.\nPart your lips wide, and I will fill your mouth!` |
| `81:11` | `ODV` | Break `OLV`/`ODV` 0.95 overlap; lock `Yahweh` | `I am Yahweh, your own God,\nwho brought you out of Egypt.\nOpen wide your mouth, and I will fill it to overflowing!` |
| `81:12` | `OLV` | Clear ESV echo + break `OLV`/`ODV` 0.79 overlap | `Still my people refused to heed my voice;\nIsrael would not bend its will to me.` |
| `81:12` | `ODV` | Break `OLV`/`ODV` 0.79 overlap | `Yet my people ignored my voice,\nand Israel refused to yield to me.` |
| `81:13` | `OLV` | Clear ESV verbatim echo; preserve `שְׁרִירוּת + מוֹעֲצוֹת` | `So I let them go to follow their hardened hearts,\nto tread the path of their own devising.` |
| `81:14` | `OLV` | Clear ESV verbatim echo (`Oh, that my people...`) | `If only my people would give heed to me,\nand Israel would journey in my ways!` |
| `81:15` | `OLV` | Clear ESV echo; preserve `כִּמְעַט, כָּנַע, צַר III` | `Swiftly would I humble their enemies,\nand swing my hand back against their oppressors!` |
| `81:16` | `OLV` | Clear ESV echo; keep neutral `עִתָּם` (`appointed time`) | `Those who despise Yahweh would cower before him,\nand their appointed time would never end.` |
| `81:17` | `OLV` | Clear ESV echo; restore MT `3ms` `him` (`וַיַּאֲכִילֵהוּ`) | `He would nourish him on the choicest wheat,\nand with wild honey from the crag I would satisfy you.”` |

### `ch_82.json` (`8` vv, `13` field edits: `1 OAV`, `8 OLV`, `4 ODV`)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `82:1` | `OLV` | Clear ESV verbatim echo; keep Cat B inline heading + `עֲדַת־אֵל` | `A psalm of Asaph.\nGod stands up within the assembly of God;\namong the gods he pronounces judgment:` |
| `82:2` | `OLV` | Clear ESV verbatim echo; preserve `נָשָׂא פָּנִים` + `\nSelah` | `“How long will you pass crooked judgments\nand favor the faces of the wicked?\nSelah` |
| `82:3` | `OLV` | Clear ESV/NIV echo | `Vindicate the lowly and the orphan;\nstand up for the rights of the poor and destitute!` |
| `82:3` | `ODV` | Clear NIV echo (`weak and the fatherless`) caught by echo probe | `Defend the vulnerable and the orphaned;\nchampion justice for the oppressed and the destitute!` |
| `82:4` | `OLV` | Clear ESV/NIV verbatim echo + break `OAV`/`OLV` 1.00 overlap | `Set free the helpless and the needy;\npull them from the clutches of the wicked!”` |
| `82:4` | `ODV` | Clear ESV/NIV echo (`rescue the weak and the needy`) + avoid `free...free` repeat | `Free the powerless and the needy;\ntear them loose from the grip of the wicked!”` |
| `82:5` | `OLV` | Clear ESV verbatim echo | `Ignorant and blind to discernment,\nthey grope onward through the gloom,\nwhile every foundation of the earth gives way.` |
| `82:6` | `OLV` | Clear ESV echo + break `OAV`/`OLV` 0.86 & `OLV`/`ODV` 0.92 overlaps | `“I myself spoke the sentence: ‘Gods you are,\nall of you sons of the Most High.’` |
| `82:6` | `ODV` | Break `OLV`/`ODV` 0.92 overlap; retain John 10:34 clarity | `“I myself proclaimed, ‘You are gods—\nall of you rank as sons of the Most High.’` |
| `82:7` | `OLV` | Clear `2×` `OLV` `shall` + ESV echo | `Yet like humankind you will die,\nand tumble down like any earthly prince!”` |
| `82:8` | `OAV` | Drop vocative `O` | `Arise, God, judge the earth,\nfor you yourself will inherit [take-possession] among all the nations!` |
| `82:8` | `OLV` | Drop vocative `O` + `shall inherit → will inherit`; **PRESERVES Pass 2A `yourself`** | `Rise up, God, and judge the earth,\nfor you yourself will inherit all the nations!` |
| `82:8` | `ODV` | Drop vocative `O` | `Rise up, God, and judge the whole earth,\nfor every nation on earth belongs to you as your inheritance!` |

### `ch_83.json` (`14` vv, `17` field edits: `1 OAV`, `14 OLV`, `2 ODV`)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `83:2` | `OAV` | Drop `2×` vocative `O`; keep masculine `to you` (false `Sp2fs`) | `God, let there be no stillness [quiet] to you;\ndo not keep-silent, and do not remain-quiet, God [El]!` |
| `83:2` | `OLV` | Drop `2×` vocative `O` + clear ESV echo; restore explicit masculine `you` | `God, let no silence rest upon you;\nkeep neither mute nor idle, God!` |
| `83:2` | `ODV` | Drop `2×` vocative `O`; restore explicit masculine `you` | `God, do not let silence hold you back!\nDo not stay quiet or stand idle, God!` |
| `83:3` | `OLV` | Clear ESV echo | `See how your enemies surge in tumult,\nand your haters lift their heads in pride.` |
| `83:5` | `OLV` | Clear ESV verbatim echo | `They say, “Come, let us blot them out from nationhood,\nso that Israel’s name will be recalled no more!”` |
| `83:7` | `OLV` | Break `OAV`/`OLV` 1.00 overlap; keep all `4` ethnic names exact | `the encampments of Edom alongside the Ishmaelites,\nMoab together with the Hagrites,` |
| `83:8` | `OLV` | Break `OAV`/`OLV` 0.91 overlap; keep all `5` names exact | `Gebal, Ammon, and Amalek,\nPhilistia with the citizens of Tyre.` |
| `83:9` | `OLV` | Clear ESV echo; retain `לָוָה I` + `בְּנֵי־לוֹט` + `\nSelah` | `Even Assyria has allied with them,\nlending its arm of strength to the sons of Lot.\nSelah` |
| `83:10` | `OLV` | Clear ESV echo | `Strike them down just as you dealt with Midian,\nlike Sisera and Jabin beside the Wadi Kishon,` |
| `83:12` | `OLV` | Clear ESV verbatim echo + break `OAV`/`OLV` 0.92 overlap | `Turn their chiefs into the likes of Oreb and Zeeb,\nand all their royal rulers into Zebah and Zalmunna,` |
| `83:14` | `OLV` | Drop vocative `O` + clear ESV `whirling dust` echo (`גַּלְגַּל` / Swete `τροχόν`) | `My God, spin them away like rolling wheels,\nlike stubble swept across the wind!` |
| `83:15` | `OLV` | Clear ESV verbatim echo; retain `בָּעַר I` + `יַעַר I` | `As fire devours woodland trees,\nand flame scorches the mountainsides,` |
| `83:16` | `OLV` | Clear ESV echo | `so chase them down with your roaring gale,\nand drive them into panic with your whirlwind!` |
| `83:17` | `OLV` | Drop vocative `O` + soften ESV echo; lock `Yahweh` | `Cover their faces in disgrace,\nso that they turn to seek your name, Yahweh!` |
| `83:18` | `OLV` | Clear ESV echo | `May shame and terror overtake them forever;\nmay they crumble in disgrace and vanish,` |
| `83:19` | `OLV` | Clear ESV/NIV verbatim echo + break `OLV`/`ODV` 0.80 overlap; lock `Yahweh` | `that they may learn that you—Yahweh by name—\nalone stand Most High over every land on earth!` |
| `83:19` | `ODV` | Break `OLV`/`ODV` 0.80 overlap; lock `Yahweh` | `so they will finally realize that you alone, called Yahweh,\nreign as Most High over the entire world!` |

### `ch_84.json` (`11` vv, `18` field edits: `3 OAV`, `11 OLV`, `4 ODV`)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `84:2` | `OLV` | Drop vocative `O`; lock `Yahweh of Hosts`; distant from ESV `lovely` | `How cherished are your dwelling places,\nYahweh of Hosts!` |
| `84:2` | `ODV` | Separate cleanly from `OLV` | `How deeply treasured is your home,\nYahweh of Hosts!` |
| `84:3` | `OLV` | Clear ESV/NIV echo; retain `בְּשָׂרִי` & `Yahweh` | `My very soul pines, growing faint for Yahweh’s courts;\nmy heart and my flesh break forth in song to the living God.` |
| `84:4` | `OLV` | Clear ESV/NIV verbatim echo + drop vocative `O`; lock `Yahweh` | `Even the small bird secures a lodging,\nand the swallow weaves herself a nest to shelter her young—\nright near your altars, Yahweh of Hosts,\nmy King and my God!` |
| `84:4` | `ODV` | Clear remaining ESV/NIV phrasing | `Even a tiny bird discovers a place to live,\nand the swallow builds a nest to raise her chicks—\nclose beside your altars, Yahweh of Hosts,\nmy King and my God!` |
| `84:5` | `OLV` | Clear ESV/NIV verbatim echo; retain `\nSelah` | `Blessed are all who make their home in your house;\nendlessly they sing forth your praise.\nSelah` |
| `84:6` | `OLV` | Clear ESV verbatim echo; drop unattested `to Zion`; keep masculine `you` | `Blessed is the traveler whose strength resides in you—\nthe pilgrim roads run straight through their hearts!` |
| `84:7` | `OLV` | Clear ESV verbatim echo; keep `עָטָה I` + `בְּרָכוֹת` | `Crossing the Valley of Baca, they transform it into a spring;\nthe autumn rain drapes it in blessings.` |
| `84:8` | `OAV` | Replace archaic `unto` → `to` | `They go from strength to strength;\n[each] appears before [to] God in Zion.` |
| `84:8` | `OLV` | Clear ESV echo | `Onward they climb from vigor to vigor,\nuntil every traveler appears before God in Zion.` |
| `84:9` | `OAV` | Drop vocative `O`; keep `\nSelah` | `YHWH, God of Hosts, hear my prayer;\ngive-ear, God of Jacob!\nSelah` |
| `84:9` | `OLV` | Drop `2×` vocative `O`; keep `\nSelah` | `Yahweh, God of Hosts, hear my prayer;\nbend your ear, God of Jacob!\nSelah` |
| `84:9` | `ODV` | Drop vocative `O`; keep `\nSelah` | `Yahweh, God of Hosts, hear my prayer;\nlisten closely, God of Jacob!\nSelah` |
| `84:10` | `OAV` | Drop vocative `O` | `Our shield, behold, God,\nand look-upon [the] face of your anointed-one!` |
| `84:10` | `OLV` | Drop vocative `O` + clear ESV echo | `Turn your gaze on our shield, God,\nand regard with favor the face of your anointed!` |
| `84:10` | `ODV` | Drop vocative `O` | `Look upon our shield, God,\nand gaze with favor upon your anointed king!` |
| `84:12` | `OLV` | Clear ESV echo; lock `2× Yahweh` | `For Yahweh God stands as both sun and shield;\nYahweh grants grace and honor;\nhe refuses no good gift to those who walk in integrity.` |
| `84:13` | `OLV` | Drop vocative `O` + clear ESV verbatim echo; keep masculine `you` | `Yahweh of Hosts,\nhow blessed is every soul who relies on you!` |

### `ch_85.json` (`11` vv, `14` field edits: `1 OAV`, `11 OLV`, `2 ODV`)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `85:2` | `OLV` | Drop vocative `O` + clear ESV echo; preserve K/Q *Qere* | `You showed goodwill toward your land, Yahweh;\nyou turned back the fortunes of Jacob.` |
| `85:3` | `OLV` | Clear ESV verbatim echo; retain `\nSelah` | `You carried away your people’s wrongdoing;\nyou veiled every single sin of theirs.\nSelah` |
| `85:4` | `OLV` | Clear ESV verbatim echo | `You drew back all your blazing fury;\nyou pulled away from the heat of your wrath.` |
| `85:5` | `OAV` | Drop vocative `O` | `Restore us, God of our salvation,\nand break-off [put-an-end-to] your vexation toward us!` |
| `85:5` | `OLV` | Drop vocative `O` + clear ESV echo; keep BDB `פָּרַר I` | `Bring us back again, God of our deliverance,\nand break off your displeasure with us!` |
| `85:5` | `ODV` | Drop vocative `O` | `Restore us once again, God of our salvation,\nand lay aside your anger against us!` |
| `85:6` | `OLV` | Clear ESV verbatim echo | `Will your wrath burn against us without end?\nWill you stretch your anger from age to age?` |
| `85:7` | `OLV` | Clear ESV verbatim echo + break `OAV`/`OLV` 0.88 overlap; keep masculine `you` | `Will you not turn once more and restore our life,\nso that your people may take joy in you?` |
| `85:8` | `OLV` | Drop vocative `O` + clear ESV verbatim echo; lock `Yahweh` | `Let us witness your steadfast love, Yahweh,\nand bestow your deliverance upon us!` |
| `85:9` | `OLV` | Clear ESV echo; lock `Yahweh` | `I will attend to what God, Yahweh, declares;\nfor he proclaims peace to his people and his loyal ones—\nonly let them never drift back into folly!` |
| `85:10` | `OLV` | Clear ESV verbatim echo | `Truly his deliverance stands close to those who fear him,\nso that splendor may abide within our land.` |
| `85:11` | `OLV` | Polish spotlight verse (`EV 85:10`); preserve `חֶסֶד, אֱמֶת, צֶדֶק, שָׁלוֹם, נָשַׁק I` | `Steadfast love and truth have come face to face;\nrighteousness and peace have met with a kiss.` |
| `85:11` | `ODV` | Polish spotlight verse (`EV 85:10`); distinct from `OLV` & commercial echoes | `Unfailing love and faithfulness arrive in warm embrace;\nrighteousness and peace greet each other with a kiss.` |
| `85:13` | `OLV` | Clear ESV echo; lock `Yahweh` | `Surely Yahweh will grant what is good,\nand our land will bring forth its full yield.` |

*(Note: `82:4 ODV` and `83:14 OLV` each underwent a second clean-room polish during the post-probe pass, giving `109` total replacement operations across `107` distinct verse-tier field slots and `76` unique verses.)*

---

## 5. Post-Edit Verification Results

- **`verify_wisdom.verify_range("PSA", range(80, 86))`:**
  - `{'book': 'PSA', 'chapters': 6, 'verses': 91, 'issues': ['PSA 80: missing auditor_model', 'PSA 81: missing auditor_model', 'PSA 82: missing auditor_model', 'PSA 83: missing auditor_model', 'PSA 84: missing auditor_model', 'PSA 85: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 17, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 17, 'olv_yahweh': 17, 'odv_yahweh': 17, 'poetry': 86, 'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 80: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 81: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 82: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 83: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 84: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
  - `PSA 85: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor=''`
- **Custom Hygiene / Register / Echo / Parity / Pass 2A Verification (`verify_pass2b_psa_80_85.py`):**
  - `Selah refs (6/6): ['81:8', '82:2', '83:9', '84:5', '84:9', '85:3']`
  - `Hygiene issues: 0` (zero vocative `O` across ALL `3` tiers, zero `OLV`/`ODV` `shall`/`Oh`/contractions/archaisms/`lest`, zero `OAV` `unto`, zero ASCII quotes, balanced curly quotes, zero single `[...]` in `OLV`/`ODV`, zero `*`/`_`, zero doubled words, zero `LORD`, zero `sistrum`, `NFC=True`)
  - `Tier similarity collisions (OAV/OLV > 0.85, OLV/ODV > 0.78): 0`
  - `Commercial echo probe hits: 0/58`
  - `Pass 2A edits preserved: 17/17`
  - `Masculine 2ms false Sp2fs explicit across all 3 tiers: 7/7` (`80:16, 80:18, 81:9, 83:2, 84:6, 84:13, 85:7`)
