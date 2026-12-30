# Pass 2B Literary & Clean-Room Audit Report — Song of Songs (`SNG`), Chapters 1–4

- **Scope:** `SNG 1:1–4:16` (`4` chapters, `61` verses, `638` WLC/OSHB tokens; `1` prose title + `60` poetic verses)
- **Governance:** `CHARTER.md` (v2.0), `data/ot/SNG/brief_SNG.md`, `data/ot/glossary_wisdom.json`, and `exports/audit/OT_SNG_1_4_pass2a.md`
- **Files Audited & Edited:** `json/ot/SNG/ch_01.json` .. `ch_04.json`
- **Edit Summary:** **`58` verses edited, `72` tier edits** (`58` `OLV`, `14` `ODV`, `0` `OAV`, `0` `exegetical_note` — all 6 Pass 2A apparatus fixes preserved verbatim!)
- **`auditor_model` Policy:** Left `""` across all `4` chapters (reserved exclusively for Pass 3).

| Chapter | Verses Edited | `OLV` Edits | `ODV` Edits | `OAV` Edits | Notes Edited | Unchanged Verses |
|---|---:|---:|---:|---:|---:|---|
| `ch_01.json` | 16 | 16 | 5 | 0 | 0 | `1:9` |
| `ch_02.json` | 16 | 16 | 7 | 0 | 0 | `2:7` (refrain lock) |
| `ch_03.json` | 10 | 10 | 0 | 0 | 0 | `3:5` (refrain lock) |
| `ch_04.json` | 16 | 16 | 2 | 0 | 0 | — |
| **Total** | **58** | **58** | **14** | **0** | **0** | **`1:9`, `2:7`, `3:5`** |

---

## 1. Literary Craft, Echo Removal & Cross-Chapter Motif Architecture

Every `OLV` and `ODV` line across `SNG 1:1–4:16` was audited against KJV, NKJV, ESV, NIV, NASB, NRSV, BSB, and CSB cadences, eliminating verbatim and near-verbatim commercial echoes while elevating musicality, rhythmic balance, and exact Hebrew morphology (`1fs`, `2ms`, `2fs`, `3ms`, `3fs`, `2fp`).

### Intentional Cross-Chapter Hebrew Motif Echoes Crafted in `OLV`
- **`1:15` ↔ `4:1a–b` (`הִנָּךְ יָפָה רַעְיָתִי`):** Linked cleanly via *“Look how lovely you are, my darling…”* (synced in `ODV` via *“You are so lovely, my darling…”*), answered in exact mirror image by `1:16` (*“Look how handsome you are, my beloved—yes, utterly charming!”*).
- **`1:2–3` ↔ `4:10` (`טוֹבִים דֹּדֶיךָ מִיָּיִן` / `רֵיחַ שְׁמָנֶיךָ`):** Unified via *“finer than wine”* and *“scent of your … oils”*.
- **`2:16` ↔ `4:5` (`רָעָה בַּשּׁוֹשַׁנִּים`):** Both render `הָרֹעֶה` / `הָרוֹעִים` as *“pasturing among/amid the lilies”*.
- **`3:1–4` (`בִּקֵּשׁ` / `סָבַב`):** Unified via *“searched for”* (`3:1–2`) and *“circle the city”* (`3:2–3`), preserving the ironic reversal between *“did not find him”* (`3:1–2`) and *“found me”* (`3:3`).
- **`3:7` ↔ `4:4` (`גִּבּוֹרִים`):** Unified as *“champions”*.
- **`4:13` ↔ `4:16` (`פְּרִי מְגָדִים` / `מְגָדָיו`):** Unified as *“prized fruits”*.

### Verbatim Refrain Locks & Cross-Batch Notes for `SNG 5–8`
- **`2:7 == 3:5`:** **100% verbatim exact** across all three tiers (`OAV`, `OLV`, `ODV`), preserving `I adjure you` (`OLV`) / `Promise me` (`ODV`), `gazelles` / `does`, and `3fs` `שֶׁתֶּחְפָּץ` (*“until it desires”* / *“before it freely desires”*). Already diverges cleanly from KJV/ESV/NIV/NASB and remains synchronized with `SNG 8:4`.
- **`2:17a == 4:6a`:** **100% verbatim exact** across all three tiers, breaking ESV’s 8-word verbatim match while preserving *“day breathes”*:
  - `OLV`: *“Until the day breathes and shadows scatter,”*
  - `ODV`: *“Until the day breathes with cool breeze and the shadows fade,”*
- **`2:10b == 2:13b` (Qere `לָךְ`):** **100% verbatim exact** across all three tiers (stripping the opening `“` on `2:10b`), breaking ESV/NIV/KJV/BSB/CSB verbatim echoes:
  - `OLV`: *“Rise, my darling, my lovely one, and slip away!”*
  - `ODV`: *“Get up, my darling, my lovely one—come out and join me!”*
- **Cross-batch sync notes for `SNG 5–8` (not edited in this pass):** `6:3` (*“I am my beloved’s…”*), `6:5–7` (repeats `4:1–3`), `7:4` (repeats `4:5`), `8:3` (repeats `2:6`), `8:4` (shortened refrain), and `8:14` (echoes `2:17b–d`) may be harmonized in Pass 2B of `SNG 5–8` to match the refreshed `SNG 1–4` wording.

---

## 2. Itemized Surgical Edits (`72` Tier Edits Across `58` Verses)

### Chapter 1 (`ch_01.json` — `16` verses, `21` tier edits; `1:9` unchanged)
| Ref | Tier | De-Echoed Final Text | Literary / Clean-Room Rationale |
|---|---|---|---|
| `1:1` | `OLV` | The Song of Songs, belonging to Solomon. | Breaks KJV/ESV/NKJV/NRSV *“which is Solomon’s”*; prose, `0` `\n`, honors polyvalent `לְ`. |
| `1:2` | `OLV` | May he kiss me with kisses from his mouth, / for your lovemaking is finer than wine. | Breaks verbatim *“Let him kiss me with the kisses of his mouth”*; reflects partitive `מִן`; preserves `3ms`/`1cs`/`2ms`. |
| `1:2` | `ODV` | Oh, let him lavish kisses from his mouth upon me, / for your love is far richer than wine! | Removes *“kiss me with the kisses of his mouth”* echo. |
| `1:3` | `OLV` | Fragrant is the scent of your fine oils; / your name is oil poured freely out; / that is why the maidens love you. | Breaks ESV *“oil poured out; therefore virgins love you”*; keeps `שֶׁמֶן`/`שְׁמֶךָ` oil/name echo. |
| `1:3` | `ODV` | The scent of your oils is enchanting; / your very name drifts like poured-out perfume— / that is why every young woman adores you! | Removes NIV *“No wonder the young women”* & ESV *“perfume poured out”*. |
| `1:4` | `OLV` | Pull me along—in your wake let us run! / The king has led me inside his inner rooms. / We will thrill with joy and be glad in you; / we will celebrate your lovemaking more than wine. / How deservedly they love you! | Breaks heavy ESV match across lines 1–5; keeps `2ms` `בָּךְ` & `1cp` cohortative force. |
| `1:5` | `OLV` | I am dark and comely, daughters of Jerusalem— / like the tents of Kedar, / like the hangings of Solomon. | Breaks ESV/NIV/CSB *“Dark am I… like the curtains of Solomon”*; keeps coordinating **and** (`וְנָאוָה`). |
| `1:6` | `OLV` | Do not stare at me because I am swarthy, / for the sun has scorched me with its gaze. / The sons of my mother burned with anger at me; / they set me to guard the vineyards, / yet my own vineyard I have not guarded! | Breaks heavy ESV match; restores `שָׁזַף` (*scorched… gaze*), `נִחֲרוּ` (*burned with anger*), and `נָטַר` (*guard/guarded*). |
| `1:7` | `OLV` | Tell me, you whom my soul loves: / where do you tend your flock, where do you rest it at midday? / For why must I be like a veiled woman / by the flocks of your companions? | Refreshes ESV echoes in lines 2–4 while retaining `נַפְשִׁי` motif. |
| `1:7` | `ODV` | *(final line)* lingering near your companions’ flocks? | Eliminates verbatim *“beside the flocks of your companions”*. |
| `1:8` | `OLV` | If you yourself do not know, / O fairest of all women, / step out along the footprints of the flock, / and graze your young goats near the shepherds’ dwellings. | Breaks ESV/NIV/CSB *“most beautiful among women… tracks of the flock… shepherds’ tents”*; keeps `2fs` grammar. |
| `1:10` | `OLV` | Your cheeks are graceful with circlets of ornament, / your neck with strands of beads. | Breaks ESV *“cheeks are lovely with ornaments… strings of jewels”*. |
| `1:11` | `OLV` | Golden circlets we will fashion for you, / dappled with beads of silver. | Breaks ESV/NIV/BSB *“ornaments of gold, studded with silver”*; preserves fronted `תּוֹרֵי זָהָב` & `נְקֻדּוֹת`. |
| `1:12` | `OLV` | While the king rested at his banquet couch, / my spikenard released its scent. | Breaks ESV/KJV *“on his couch, my nard gave forth its fragrance”*. |
| `1:13` | `OLV` | A sachet of myrrh is my beloved to me; / all night he lodges between my breasts. | Breaks ESV syntax; avoids KJV *“bundle of myrrh”*; preserves `לוּן I` *lodges*. |
| `1:14` | `OLV` | A flowering sprig of henna is my beloved to me, / in the vineyards of En-gedi. | Breaks ESV/NIV *“cluster of henna blossoms”*; fixes `בְּכַרְמֵי` to *in*. |
| `1:15` | `OLV` | Look how lovely you are, my darling; / yes, look how lovely—your eyes are doves. | Breaks NIV/CSB/BSB *“How beautiful you are, my darling!”*; pairs cleanly with `1:16` & `4:1`. |
| `1:15` | `ODV` | You are so lovely, my darling! / Truly, so lovely! Your eyes are gentle as doves. | Breaks NIV opening cadence; syncs with `4:1 ODV`. |
| `1:16` | `OLV` | Look how handsome you are, my beloved—yes, utterly charming! / Yes, lush and green is our couch. | Breaks ESV/NIV echoes; mirrors `1:15` & doubled emphatic `אַף… אַף`. |
| `1:16` | `ODV` | You are so handsome, my beloved—so deeply charming! / Our leafy bed is fresh and green. | Mirrors `1:15 ODV`. |
| `1:17` | `OLV` | Cedars frame the beams of our dwelling; / cypresses form our rafters. | Breaks ESV/KJV/NIV *“The beams of our house are…”*; follows Qere `רַהִיטֵנוּ`. |

### Chapter 2 (`ch_02.json` — `16` verses, `23` tier edits; `2:7` unchanged)
| Ref | Tier | De-Echoed Final Text | Literary / Clean-Room Rationale |
|---|---|---|---|
| `2:1` | `OLV` | I am Sharon’s crocus, / a lily in the valleys. | Breaks *“rose of Sharon, a lily of the valleys”*; exact `חֲבַצֶּלֶת` botanical accuracy. |
| `2:2` | `OLV` | Like a lily amid thorny briers, / so stands my darling among the maidens. | Breaks ESV *“As a lily among brambles, so is my love among the young women”*. |
| `2:3` | `OLV` | Like an apple tree amid the woodland trees, / so stands my beloved among the young men. / I longed for his shadow and rested beneath it, / and his fruit tasted sweet on my palate. | Breaks ESV/NIV/KJV echoes; preserves literal `לְחִכִּי` (*palate*). |
| `2:4` | `OLV` | He led me into the wine house, / and love was his standard above me. | Breaks KJV/NKJV/NASB/CSB *“his banner over me was love”*. |
| `2:4` | `ODV` | He took me into the festive wine hall, / unfurling love as his banner above me. | Crisp dynamic distinction from `OLV`. |
| `2:5` | `OLV` | Prop me up with raisin cakes; / revive me with apples, / for I languish from love! | Breaks ESV/NIV *“Sustain me… faint/sick with love”*; preserves `סָמַךְ` (*prop up*). |
| `2:5` | `ODV` | Restore me with sweet raisin cakes; / spread fragrant apples around me, / for I am weak and dizzy with love! | Avoids repeating `OLV` *revive*; captures `רָפַד` (*spread around*). |
| `2:6` | `OLV` | His left hand rests beneath my head, / and his right folds me in its embrace. | Breaks ESV/NIV *“left hand/arm is under my head, and his right… embraces me”*. |
| `2:8` | `OLV` | My beloved’s voice! Look—he is coming, / springing across the mountains, / vaulting over the hills! | Breaks ESV/NIV/NASB/CSB *“leaping over the mountains, bounding over the hills”*. |
| `2:9` | `OLV` | My beloved is like a gazelle or a young stag of the deer. / See—he stands right behind our wall, / keeping watch from the windows, / glancing through the latticework. | Breaks ESV/NIV *“gazing through the windows, peering through the lattice”*; keeps `עֹפֶר הָאַיָּלִים`. |
| `2:10` | `OLV` | My beloved answered and called to me: / “Rise, my darling, my lovely one, and slip away! | Breaks ESV/NIV/KJV/CSB; **locked verbatim with `2:13b`**. |
| `2:10` | `ODV` | My beloved spoke up and called to me: / “Get up, my darling, my lovely one—come out and join me! | Breaks NIV/CSB/BSB; **locked verbatim with `2:13b`**. |
| `2:11` | `OLV` | For look, the winter has retreated; / the rain has ceased and gone its way. | Breaks KJV/ESV/NIV *“the rain is over and gone”*; follows Qere `הַסְּתָיו` & `הָלַךְ לוֹ`. |
| `2:12` | `OLV` | Blossoms appear across the land; / the season of song has arrived, / and the turtledove’s call is heard throughout our land. | Breaks ESV/KJV/NASB *“the voice of the turtledove is heard in our land”*. |
| `2:13` | `OLV` | The fig tree ripens its green figs, / and the flowering vines breathe out their scent. / Rise, my darling, my lovely one, and slip away! | Breaks ESV echo; **Qere `לָךְ` locked with `2:10b`**. |
| `2:13` | `ODV` | *(final line)* Get up, my darling, my lovely one—come out and join me! | **Locked with `2:10b`**. |
| `2:14` | `OLV` | My dove in the fissures of the crag, / in the hidden shelter of the steep cliff, / let me look on your face, let me hear your voice— / for sweet is your voice, and comely is your face.” | Breaks ESV/KJV; keeps chiasm (*face/voice → voice/face*); zero `behold`. |
| `2:14` | `ODV` | *(lines 3–4)* let me glimpse your face and hear your voice; / for your voice is so sweet, and your face is radiant.” | Tightens line 3 away from ESV *“see your face… hear your voice”*. |
| `2:15` | `OLV` | Snare the foxes for us— / the little foxes wrecking the vineyards, / now that our own vineyards are flowering! | Breaks ESV/NIV/CSB/BSB *“Catch… the little foxes that ruin/spoil the vineyards”*. |
| `2:15` | `ODV` | Trap those foxes for us— / the mischievous little foxes tearing up the vines, / while our own vineyards are bursting into bloom! | Removes ESV *“Catch the foxes for us”*. |
| `2:16` | `OLV` | My beloved belongs to me, and I to him, / the one pasturing among the lilies. | Breaks ESV/KJV/NIV *“My beloved is mine, and I am his”*; preserves participle `הָרֹעֶה`. |
| `2:16` | `ODV` | *(line 2)* he tends his flock right where the lilies bloom. | Breaks KJV/ESV closing echo. |
| `2:17` | `OLV` | Until the day breathes and shadows scatter, / turn back, my beloved—become like / a gazelle or a young stag of the deer / over the cleft mountains. | Breaks ESV verbatim; **locks `2:17a == 4:6a` (*day breathes*)**. |

### Chapter 3 (`ch_03.json` — `10` verses, `10` tier edits; `3:5` unchanged)
| Ref | Tier | De-Echoed Final Text | Literary / Clean-Room Rationale |
|---|---|---|---|
| `3:1` | `OLV` | Throughout the nights upon my bed / I searched for the one my soul loves; / I searched for him, yet did not find him. | Breaks ESV *“sought him… found him not”*; aligns `בִּקֵּשׁ` across `3:1–2`. |
| `3:2` | `OLV` | Let me rise now and circle the city, / along its lanes and its wide plazas; / I will search for the one my soul loves. / I searched for him, yet did not find him. | Breaks ESV; pairs `וַאֲסוֹבְבָה` (*circle*) with `3:3` `הַסֹּבְבִים`. |
| `3:3` | `OLV` | The watchmen who circle the city found me: / “The one my soul loves—have you seen him?” | Restores breathless Hebrew object fronting & `סָבַב`/`מָצָא` wordplay. |
| `3:4` | `OLV` | I had hardly stepped past them / when I found the one my soul loves. / I caught hold of him and refused to release him / until I led him into my mother’s house, into the inner room of her who conceived me. | Breaks verbatim ESV *“Scarcely had I passed… would not let him go… chamber of her who conceived me”*. |
| `3:6` | `OLV` | Who is this ascending from the desert / like tall plumes of smoke, / fragrant with myrrh and frankincense, / with all the merchant’s spiced powders? | Breaks ESV *“like columns of smoke, perfumed with myrrh and frankincense”*. |
| `3:7` | `OLV` | Look—it is Solomon’s own litter! / Sixty champions encircle it, / drawn from the champions of Israel. | Trims un-Hebrew *royal*; tightens `גִּבֹּרִים` (*champions*, matching `4:4`). |
| `3:8` | `OLV` | All of them grasp a sword, / skilled and seasoned in war— / each man’s blade strapped at his thigh / against dread through the nights. | Breaks ESV *“against terror by night”*; matches plural `בַּלֵּילּוֹת`. |
| `3:9` | `OLV` | A palanquin King Solomon crafted for himself / out of timber from Lebanon. | Breaks verbatim ESV/NRSV; restores fronted `אַפִּרְיוֹן`. |
| `3:10` | `OLV` | Its columns he wrought of silver, / its frame of gold, its cushion of royal purple; / within, it was inlaid with love / from the daughters of Jerusalem. | Breaks near-verbatim ESV *“its interior was inlaid with love by the daughters of Jerusalem”*. |
| `3:11` | `OLV` | Step out and look, daughters of Zion, / at King Solomon / in the crown his mother crowned him with / on his wedding day, the day of his heart’s gladness. | Breaks verbatim ESV/KJV lines 3–4; keeps `2fp` address and `crown`/`crowned` cognate play. |

### Chapter 4 (`ch_04.json` — `16` verses, `18` tier edits)
| Ref | Tier | De-Echoed Final Text | Literary / Clean-Room Rationale |
|---|---|---|---|
| `4:1` | `OLV` | Look how lovely you are, my darling—yes, look how lovely! / Your eyes are doves behind your veil. / Your hair ripples like a flock of goats / cascading down Mount Gilead. | Breaks verbatim ESV/NIV; mirrors `1:15 OLV`; catches `שֶׁגָּלְשׁוּ` (*cascading*). |
| `4:1` | `ODV` | *(line 1)* You are so lovely, my darling—truly, so lovely! | Syncs with `1:15 ODV`; removes NIV opening echo. |
| `4:2` | `OLV` | Your teeth stand like a flock of freshly shorn ewes / emerging from the washing; / all of them bear twins, / and not a single one is bereaved. | Breaks ESV/NIV echoes; restores exact `שַׁכֻּלָה` (*bereaved*). |
| `4:3` | `OLV` | Your lips are a slender crimson thread, / and graceful is your speech; / your cheek glows like a cleft pomegranate / behind your veil. | Breaks ESV; highlights `מִדְבָּרֵיךְ` (*speech*). |
| `4:4` | `OLV` | Your neck rises like David’s tower, / erected in layered courses; / upon it a thousand shields are hung, / every buckler of the champions. | Breaks ESV; matches `3:7` *champions* and architectural `תַּלְפִּיּוֹת`. |
| `4:5` | `OLV` | Your breasts are like a pair of fawns, / twin young of a gazelle, / pasturing amid the lilies. | Breaks verbatim ESV/NIV/BSB/CSB; echoes `2:16` *pasturing*. |
| `4:6` | `OLV` | Until the day breathes and shadows scatter, / I will set out for the myrrh mountain / and the frankincense hill. | Breaks verbatim ESV; **locks `4:6a == 2:17a` (*day breathes*)**. |
| `4:7` | `OLV` | All of you is lovely, my darling; / and no blemish is found in you. | Breaks verbatim ESV/NIV/NKJV *“You are altogether beautiful…”*; literal `כֻּלָּךְ`. |
| `4:8` | `OLV` | With me from Lebanon, my bride—with me from Lebanon, come! / Descend from Amana’s crest, from the heights of Senir and Hermon, / away from the lions’ dens, / away from the leopards’ crags. | Breaks ESV; restores fronted `אִתִּי מִלְּבָנוֹן`. |
| `4:8` | `ODV` | *(line 1)* Journey from Lebanon with me, my bride; come away from Lebanon with me! | Eliminates verbatim ESV *“come with me from Lebanon”*. |
| `4:9` | `OLV` | You have seized my heart, my sister, my bride; / you have seized my heart with one look from your eyes, / with one jewel of your necklace. | Breaks verbatim ESV *“captivated my heart… one glance of your eyes”*; follows Qere `בְּאַחַת`. |
| `4:10` | `OLV` | How lovely is your lovemaking, my sister, my bride! / How much finer is your lovemaking than wine, / and the scent of your oils than all spices! | Breaks near-verbatim ESV; echoes `1:2–3` (*finer than wine*, *scent of your oils*). |
| `4:11` | `OLV` | Pure honeycomb drips from your lips, my bride; / honey and milk wait under your tongue, / and the scent of your garments is like Lebanon’s. | Breaks near-verbatim ESV/NIV; keeps fronted `נֹפֶת`. |
| `4:12` | `OLV` | A garden barred fast is my sister, my bride— / a spring barred fast, a fountain under seal. | Breaks verbatim ESV; lyrical, faithful to `נָעוּל` / `חָתוּם`. |
| `4:13` | `OLV` | Your shoots make an orchard of pomegranates, / yielding prized fruits, / henna blooms alongside nard, | Breaks verbatim ESV/NIV/NRSV; pairs *prized fruits* with `4:16`. |
| `4:14` | `OLV` | nard and saffron, sweet cane and cinnamon, / with every kind of frankincense tree, / myrrh and aloes, / and every finest spice. | Breaks near-verbatim ESV; keeps all **7** named aromatics + closing summary. |
| `4:15` | `OLV` | You are a spring for gardens, a well of living waters, / with streams tumbling down from Lebanon. | Breaks verbatim ESV/NIV/NRSV; restores plural `מַיִם חַיִּים` (*living waters*). |
| `4:16` | `OLV` | Rouse yourself, north wind; come, south wind! / Breathe over my garden until its spices drift free. / May my beloved enter his garden / and eat its prized fruits. | Breaks verbatim ESV/KJV; preserves `2fs` wind imperatives & `גַּנִּי`→`גַּנּוֹ` pivot. |

---

## 3. Pass 2A Preservation & Hard-Lock Checklist

- **Pass 2A Apparatus Fixes Preserved Verbatim (`6/6`):**
  1. `1:9` (`Judg 11:37` Ketiv `H7474` / Qere `H7464` qualification) — **VERBATIM OK**
  2. `2:12` (`זָמִיר I [H2158]` / `זָמִיר II [H2159]` from verbs `זָמַר I/II`) — **VERBATIM OK**
  3. `4:1` (`across seven physical features—plus her speech in v. 3—in vv. 1–5`) — **VERBATIM OK**
  4. `4:8` (`שׁוּר I [H7788]` travel/descend, `שׁוּר II [H7789]` look down/gaze) — **VERBATIM OK**
  5. `4:9` (Swete LXX `ἑνὶ ἀπὸ ὀφθαλμῶν σου` followed by feminine `ἐν μιᾷ`) — **VERBATIM OK**
  6. `4:14` (`enumerating seven named aromatics (plus the closing summary ‘all the finest spices’)`) — **VERBATIM OK**
- **Divine Names:** `H3068 = 0`, `H3069 = 0`, `H3050 = 0`; `0` `YHWH`/`Yahweh`/`LORD`/`Lord`/`Yah`/`God`/`god`/`gods` across all primary tiers.
- **Masoretic *Ketiv/Qere*:** `4/4` (`1:17, 2:11, 2:13, 4:9`) follow Qere in primary tiers and retain both K and Q in `exegetical_note`.
- **Prose / Poetry & Line Parity:** `1:1` prose (`is_poetry: false`, `0` `\n`); `1:2–4:16` (`60` poetic vv) exact `\n` parity across `OAV`/`OLV`/`ODV`.
- **Typography & Banned Patterns:** `0` ASCII quotes, `100%` balanced double curly quotes (including cross-verse `2:10–14`), `0` `behold`/`shall`/archaicisms/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language, `0` ASCII `->`.
- **Commercial Echo Scan:** `0` non-scriptural commercial echo hits across `OLV`/`ODV` (the single scanner flag in `4:15 OLV` is the literal biblical idiom *“a well of living waters”* = `בְּאֵר מַיִם חַיִּים`).
- **Word Ratios (all well inside `[0.85, 4.20]`):**
  - `OAV`: min `1.57` (`4:14`), max `4.00` (`1:9`)
  - `OLV`: min `1.36` (`2:8`), max `3.00` (`2:6`)
  - `ODV`: min `1.56` (`2:7`), max `3.60` (`2:1`)
- **`auditor_model`:** `""` on all `4` chapters (reserved for Pass 3).

---

## 4. Automated Post-Edit Verification Output

```text
audit_ot_chapter ch 1: ([], [])
audit_ot_chapter ch 2: ([], [])
audit_ot_chapter ch 3: ([], [])
audit_ot_chapter ch 4: ([], [])
verify_wisdom: {'book': 'SNG', 'chapters': 4, 'verses': 61, 'issues': ['SNG 1: missing auditor_model', 'SNG 2: missing auditor_model', 'SNG 3: missing auditor_model', 'SNG 4: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 60, 'sheol_ok': 0, 'kq_ok': 4, 'kq_total': 4, 'kq_pairs': 4, 'auditor_ok': 0}
```

**Verdict:** `SNG 1–4` **PASSES Pass 2B Literary & Clean-Room Audit** (`0` warnings, `0` non-auditor issues; `auditor_model` left `""` for Pass 3). Ready for Pass 3 final verification and stamping.
