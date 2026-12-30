# Pass 2B Literary & Clean-Room Audit Report — Song of Songs (`SNG`), Chapters 5–8

- **Scope:** `SNG 5:1–8:14` (`4` chapters, `56` poetic verses, `613` WLC/OSHB tokens)
- **Governance:** `CHARTER.md` (v2.0), `data/ot/SNG/brief_SNG.md`, `data/ot/glossary_wisdom.json`, `exports/audit/OT_SNG_5_8_pass2a.md`, and `exports/audit/OT_SNG_1_4_pass2b.md`
- **Files Audited & Edited:** `json/ot/SNG/ch_05.json` .. `ch_08.json`
- **Edit Summary:** **`55` verses edited, `60` tier edits** (`55` `OLV`, `5` `ODV`, `0` `OAV`, `0` `exegetical_note` — all 6 Pass 2A fixes preserved verbatim!)
- **`auditor_model` Policy:** Left `""` across all `4` chapters (reserved exclusively for Pass 3).

| Chapter | Verses Edited | `OLV` Edits | `ODV` Edits | `OAV` Edits | Notes Edited | Unchanged Verses |
|---|---:|---:|---:|---:|---:|---|
| `ch_05.json` | 16 | 16 | 3 | 0 | 0 | — |
| `ch_06.json` | 12 | 12 | 2 | 0 | 0 | — |
| `ch_07.json` | 14 | 14 | 0 | 0 | 0 | — |
| `ch_08.json` | 13 | 13 | 0 | 0 | 0 | `8:4` (refrain lock) |
| **Total** | **55** | **55** | **5** | **0** | **0** | **`8:4`** |

---

## 1. Literary Craft, Echo Removal & Cross-Batch Refrain Synchronization

Every `OLV` and `ODV` line across `SNG 5:1–8:14` was audited against KJV, NKJV, ESV, NIV, NASB, NRSV, BSB, and CSB cadences, eliminating verbatim and near-verbatim commercial echoes—especially across `5:2–8`, `5:10–16`, `6:3–10`, `7:1–14 [EV 6:13–7:13]`, `8:4–7`, and `8:14`—while sharpening rhythmic balance, Hebrew motif cohesion, and exact grammatical gender (`1cs`/`2ms`/`2fs`/`3mp`/`2mp`).

### Cross-Batch Refrain Locks Synchronized with `SNG 1–4` Pass 2B
- **`6:3` / `7:11` ↔ `2:16` (Mutual Belonging Triad):**
  - `2:16 OLV`: *“My beloved belongs to me, and I to him, / the one pasturing among the lilies.”*
  - `6:3 OLV`: *“I belong to my beloved, and my beloved to me, / the one pasturing among the lilies.”* (**synced verbatim!**)
  - `6:3 ODV`: *“I belong to my beloved, and my beloved belongs to me; / he tends his flock right where the lilies bloom.”* (**line 2 synced verbatim with `2:16 ODV`!**)
  - `7:11 OLV`: *“I belong to my beloved, / and his longing turns to me.”* (breaks ESV/KJV verbatim match; echoes `תְּשׁוּקָה` & Swete `ἐπιστροφή`!)
- **`6:5–7` ↔ `4:1–3` (*Waṣf* Reprise):**
  - `6:5b OLV`: *“Your hair ripples like a flock of goats / cascading down from Gilead.”* (mirrors `4:1b OLV`, omitting `Mount` per MT!)
  - `6:6 OLV`: *“Your teeth stand like a flock of ewes / emerging from the washing; / all of them bear twins, / and not a single one is bereaved.”* (mirrors `4:2 OLV`, substituting `ewes` for `freshly shorn ewes` per MT!)
  - `6:7 OLV`: *“Like a cleft pomegranate glows your cheek / behind your veil.”* (mirrors `4:3b OLV` with Hebrew fronting!)
- **`7:4` ↔ `4:5` (Twin Fawns):**
  - `7:4 OLV`: *“Your breasts are like a pair of fawns, / twin young of a gazelle.”* (**100% synced verbatim with `4:5a–b OLV`!**)
  - `7:4 ODV`: *“Your two breasts are soft and graceful as twin fawns, / the young of a gazelle.”* (**100% synced verbatim with `4:5a–b ODV`!**)
- **`8:3` ↔ `2:6` (Embrace Refrain):**
  - `8:3 OLV == 2:6 OLV`: **`True`** (*“His left hand rests beneath my head, / and his right folds me in its embrace.”*)
  - `8:3 ODV == 2:6 ODV`: **`True`** (*“His left arm cradles my head, / and his right arm holds me close in an embrace.”*)
- **`8:4` ↔ `2:7` / `3:5` (Adjuration Refrain):**
  - `8:4 OLV` lines 1–3 **match `2:7 / 3:5 OLV` lines 1, 3, 4 verbatim** (omitting the gazelles/does oath per MT and keeping `OAV`’s literal `מַה ... וּמַה` syntax!).
  - `8:4 ODV` lines 1–3 **match `2:7 / 3:5 ODV` lines 1, 3, 4 verbatim**!
- **`8:5a` ↔ `3:6a` (`מִי זֹאת` Desert Procession):**
  - `8:5a OLV == 3:6a OLV`: **`True`** (*“Who is this ascending from the desert,”*)
  - `8:5a ODV == 3:6a ODV`: **`True`** (*“Who is this approaching from the desert,”*)
- **`8:14` ↔ `2:17` / `4:6` (Closing Inclusio):**
  - `8:14 OLV` lines 2–3: *“become like / a gazelle or a young stag of the deer / over the mountains of spices!”* (**matches `2:17 OLV` verbatim!**)
  - `8:14 ODV` lines 2–3: *“a swift gazelle or a young stag / across the fragrant mountains of spices!”* (synced with `2:17 ODV`!)

### Additional Intra- & Cross-Batch Motif Echoes Crafted in `OLV`
- **`4:16` ↔ `5:1`:** `enter his garden` → *“I have entered my garden”* (`ODV`: `step into his garden` → *“I have stepped into my garden”*).
- **`1:8` ↔ `5:9` ↔ `6:1`:** Unified via *“O fairest of all women”* (`OLV`) and *“most lovely of all women”* (`ODV`).
- **`2:5` ↔ `5:8`:** Unified via *“I languish from love!”* (`חוֹלַת אַהֲבָה`).
- **`3:1–2` ↔ `5:6` ↔ `6:1`:** Unified via *“searched for”* / *“search for”* (`בִּקֵּשׁ`).
- **`3:3` ↔ `5:7`:** Unified via *“The watchmen who circle the city found me”*.
- **`5:5` ↔ `5:13`:** Unified via *“flowing myrrh”* (`מוֹר עֹבֵר`).
- **`6:4` ↔ `6:10`:** Unified via *“awesome as bannered hosts”* (`אֲיֻמָּה כַּנִּדְגָּלוֹת`; `ODV`: *“as breathtaking as an army advancing beneath its banners”*), plus `1:5`/`2:14` *“comely”* (`נָאוָה`) and `6:9`/`6:10` *“pure”* (`בָּרָה`).
- **`6:11` ↔ `7:13`:** Unified via *“if the vine had/has budded”* and *“if the pomegranates had/have bloomed”*.
- **`4:13, 16` ↔ `7:14`:** Unified via *“prized fruits”* (`מְגָדִים`).
- **`1:2, 4` ↔ `4:10` ↔ `7:13`:** Unified via *“lovemaking”* for plural `דֹּדִים` / `דֹּדַי`.
- **`1:13` ↔ `7:12`:** Unified via *“lodge”* (`לוּן I`).
- **`8:1` ↔ `8:7`:** Unified via *“scorn”* (`בּוּז`).
- **`8:11` ↔ `8:12`:** Unified via *“keepers”* (`נֹטְרִים`).
- **`4:12` ↔ `8:9`:** Echoes *“bar”* (`barred fast` / `bar her`), keeping *“seal”* reserved exclusively for `8:6`!

---

## 2. Itemized Surgical Edits (`60` Tier Edits Across `55` Verses)

### Chapter 5 (`ch_05.json` — `16` verses, `19` tier edits)
| Ref | Tier | De-Echoed Final Text | Literary / Clean-Room Rationale |
|---|---|---|---|
| `5:1` | `OLV` | I have entered my garden, my sister, my bride; / I have plucked my myrrh with my balsam; / I have eaten my honeycomb alongside my honey; / I have drunk my wine alongside my milk. / Eat, O friends; drink and be drunk, O lovers! | Breaks ESV/KJV/NRSV lines 1–4; syncs `entered` with `4:16 OLV`; **preserves Pass 2A fix #1 verbatim in line 5!** |
| `5:1` | `ODV` | *(line 1)* I have stepped into my garden, my sister, my bride! | Syncs with `4:16 ODV` (*step into his garden*). |
| `5:2` | `OLV` | I lay asleep, yet my heart was wakeful. / My beloved’s sound—knocking! / “Open for me, my sister, my darling, my dove, my flawless one, / for my head is filled with dew, / my locks with night’s dewdrops.” | Breaks ESV/NRSV echoes; mirrors `2:8 OLV` (*My beloved’s voice!*); restores literal `נִמְלָא` (*filled*). |
| `5:3` | `OLV` | I have removed my tunic— / how am I to put it on? / I have washed my feet— / how am I to soil them? | Breaks NIV/ESV echoes; keeps tight formal equivalence without unattested *again*. |
| `5:4` | `OLV` | My beloved reached his hand through the opening, / and my inmost self surged for him. | Breaks **verbatim NIV** (*thrust his hand through the latch opening*) and **verbatim ESV** (*heart thrilled within me*). |
| `5:5` | `OLV` | I myself rose to open for my beloved, / while my hands dripped myrrh, / and my fingers, flowing myrrh, / across the bolt’s handles. | Breaks near-verbatim ESV; preserves emphatic `קַמְתִּי אֲנִי` (*I myself*). |
| `5:5` | `ODV` | *(line 4)* onto the grip of the bolt. | Breaks ESV *handles of the bolt*. |
| `5:6` | `OLV` | I myself opened for my beloved, / yet my beloved had slipped away, had passed on. / My soul went faint at his speaking; / I searched for him, yet did not find him; I called him, yet he did not answer. | Breaks heavy ESV echo; captures asyndetic `חָמַק עָבָר`; syncs line 4 with `3:1–2 OLV`. |
| `5:7` | `OLV` | The watchmen who circle the city found me; / they struck me, they wounded me; / they stripped my mantle off me— / those watchmen along the walls. | Breaks ESV *they beat me, they bruised me / watchmen of the walls*; syncs line 1 verbatim with `3:3 OLV`. |
| `5:8` | `OLV` | I adjure you, O daughters of Jerusalem: / if you should find my beloved, / what are you to tell him? / That I languish from love! | Breaks ESV/NIV *faint/sick with love*; syncs line 4 verbatim with `2:5 OLV`; drops supplied *Tell him*. |
| `5:9` | `OLV` | What sets your beloved above another beloved, O fairest of all women? / What sets your beloved above another beloved, that you adjure us so? | Breaks heavy ESV/NIV echo; syncs `O fairest of all women` with `1:8` & `6:1`. |
| `5:9` | `ODV` | *(line 1)* …most lovely of all women? | Syncs with `1:8` & `6:1 ODV`. |
| `5:10` | `OLV` | My beloved is dazzling and ruddy, / singled out from ten thousand. | Breaks **100% verbatim ESV**; captures Swete `ἐκλελοχισμένος ἀπὸ μυριάδων`. |
| `5:11` | `OLV` | His head is pure, refined gold; / his locks are wavy clusters, black as the raven. | Breaks near-verbatim ESV; reflects `תַּלְתַּלִּים` (*wavy clusters*). |
| `5:12` | `OLV` | His eyes resemble doves beside channels of water, / bathing in milk, / resting in a full setting. | Breaks verbatim ESV; preserves both nuances of hapax `מִלֵּאת`. |
| `5:13` | `OLV` | His cheeks are like a garden bed of balsam, / towers of rich perfume; / his lips are lilies, / dripping with flowing myrrh. | Breaks close ESV echo; keeps MT noun `מִגְדְּלוֹת` (*towers*) and syncs `flowing myrrh` with `5:5`. |
| `5:14` | `OLV` | His arms are turned cylinders of gold, / studded with beryl; / his torso is smooth-worked ivory, / encrusted with lapis lazuli. | Refreshes ESV/NIV overlap; evokes Swete `τορευταί` and MT `גְּלִילֵי` / `עֶשֶׁת`. |
| `5:15` | `OLV` | His legs are columns of white alabaster, / founded upon sockets of refined gold; / his bearing resembles Lebanon, / noble as its cedars. | Breaks ESV/NIV echoes; *sockets* captures Tabernacle `אֶדֶן` resonance. |
| `5:16` | `OLV` | His palate is sheer sweetness, / and all of him is pure delight. / This one is my beloved, and this one is my companion, / O daughters of Jerusalem! | Breaks verbatim ESV lines 2–4; mirrors `4:7 OLV` (*All of you*). |

### Chapter 6 (`ch_06.json` — `12` verses, `14` tier edits)
| Ref | Tier | De-Echoed Final Text | Literary / Clean-Room Rationale |
|---|---|---|---|
| `6:1` | `OLV` | Where has your beloved gone, / O fairest of all women? / Which way did your beloved turn, / so we may search for him with you? | Breaks verbatim ESV lines 2–4; syncs `O fairest of all women` (`1:8, 5:9`) and `search for` (`3:1–2, 5:6`). |
| `6:1` | `ODV` | *(lines 1–2)* Where did your beloved go, / most lovely of all women? | Distinct from `OLV`/NIV; syncs with `1:8` & `5:9 ODV`. |
| `6:2` | `OLV` | My beloved went down into his garden, / to the terraced beds of balsam, / to pasture among the gardens / and to pluck lilies. | Breaks near-verbatim ESV/KJV; mirrors `5:13` *balsam* and `2:16`/`6:3` *pasture*. |
| `6:3` | `OLV` | I belong to my beloved, and my beloved to me, / the one pasturing among the lilies. | Breaks verbatim ESV; **synced verbatim with `2:16 OLV` (inverted order)!** |
| `6:3` | `ODV` | *(line 2)* he tends his flock right where the lilies bloom. | **Synced verbatim with `2:16 ODV`!** |
| `6:4` | `OLV` | Fair are you, my darling, like Tirzah, / comely as Jerusalem, / awesome as bannered hosts! | Breaks verbatim ESV/NKJV; links `comely` (`1:5, 2:14`) & **locks line 3 with `6:10 OLV`**. |
| `6:5` | `OLV` | Avert your eyes from facing me, / for they overpower me! / Your hair ripples like a flock of goats / cascading down from Gilead. | Breaks verbatim ESV lines 1–2; **syncs lines 3–4 with `4:1b OLV`** (no `Mount`). |
| `6:6` | `OLV` | Your teeth stand like a flock of ewes / emerging from the washing; / all of them bear twins, / and not a single one is bereaved. | Breaks ESV/NRSV echo; **syncs verbatim with `4:2 OLV`** (*ewes* per MT). |
| `6:7` | `OLV` | Like a cleft pomegranate glows your cheek / behind your veil. | Breaks near-verbatim ESV; **syncs with `4:3b OLV`** while preserving Hebrew fronting. |
| `6:8` | `OLV` | Sixty in number are the queens, / and eighty the concubines, / and maidens beyond counting. | Breaks **100% verbatim ESV/NRSV**; echoes `1:3 OLV` *maidens*. |
| `6:9` | `OLV` | One alone is my dove, my flawless one, / her mother’s only one, pure delight to her who bore her. / Daughters saw her and pronounced her blessed; / queens and concubines gave her praise. | Breaks close ESV lines 3–4; keeps `אַחַת`, `בָּרָה`, and `בָנוֹת`. |
| `6:10` | `OLV` | Who is this peering forth like the dawn, / lovely as the moon, / pure as the sun, / awesome as bannered hosts? | Breaks near-verbatim ESV; links `6:9` *pure* and **locks line 4 with `6:4 OLV`**. |
| `6:11` | `OLV` | Down to the walnut garden I walked, / to view the valley’s fresh shoots, / to see if the vine had budded, / if the pomegranates had bloomed. | Breaks near-verbatim ESV; **syncs lines 3–4 with `7:13 OLV`**. |
| `6:12` | `OLV` | Before I realized it, / my desire placed me with the chariots of my noble people. | Breaks verbatim ESV *Before I was aware, my desire set me among*. |

### Chapter 7 (`ch_07.json` — `14` verses, `14` tier edits; MT `7:1–14` = EV `6:13–7:13`)
| Ref | Tier | De-Echoed Final Text | Literary / Clean-Room Rationale |
|---|---|---|---|
| `7:1` | `OLV` | Turn back, turn back, O Shulammite; / turn back, turn back, so we may gaze at you! / Why do you stare at the Shulammite / as at the dance of two camps? | Breaks near-verbatim ESV/NRSV/KJV; literal `camps` for `הַמַּחֲנָיִם`. |
| `7:2` | `OLV` | How lovely are your sandaled steps, O daughter of a noble! / The curves of your thighs are like fine jewels, / the craft of a master artisan’s hands. | Breaks near-verbatim ESV; exact `בַּת־נָדִיב` & `אָמָּן` (*master artisan*). |
| `7:3` | `OLV` | Your navel is a crescent bowl— / may it never run short of mixed wine! / Your belly is a stack of wheat, / hedged round with lilies. | Breaks near-verbatim ESV; restores jussive `אַל־יֶחְסַר` & literal `סוּגָה` (*hedged*); **Pass 2A note fix #2 untouched!** |
| `7:4` | `OLV` | Your breasts are like a pair of fawns, / twin young of a gazelle. | Breaks **100% verbatim ESV/NRSV/NKJV**; **synced verbatim with `4:5a–b OLV`!** |
| `7:5` | `OLV` | Your neck rises like a tower of ivory; / your eyes are Heshbon’s pools at Bath-rabbim’s gate; / your nose stands like Lebanon’s watchtower, / facing out toward Damascus. | Breaks close ESV; syncs `rises like` with `4:4 OLV`. |
| `7:6` | `OLV` | Your head rises over you like Carmel, / the flowing strands of your hair like purple; / a king is ensnared in those tresses! | Breaks near-verbatim ESV; drops un-Hebrew `Mount` & `royal`. |
| `7:7` | `OLV` | How lovely you are, and how charming, / O love, in all your delights! | Breaks close ESV/NRSV; echoes `1:15/4:1` *lovely* and `1:16` *charming*. |
| `7:8` | `OLV` | This stature of yours mirrors a date palm, / and your breasts its hanging clusters. | Breaks close ESV/NIV; restores demonstrative `זֹאת` (*This*) and `date palm`. |
| `7:9` | `OLV` | I said, “I will climb up the date palm, / I will grasp its fruit stalks.” / Now may your breasts be like vine clusters, / and the aroma of your breath like apples, | Breaks near-verbatim ESV; preserves bold `1cs` resolve and `date palm`. |
| `7:10` | `OLV` | and your palate like the choicest wine— / streaming smoothly to my beloved, / gliding softly across the lips of sleepers. | Breaks near-verbatim ESV/NRSV; syncs `palate` (`2:3, 5:16`); keeps MT `sleepers`. |
| `7:11` | `OLV` | I belong to my beloved, / and his longing turns to me. | Breaks **100% verbatim ESV/KJV/NRSV**; syncs with `6:3 OLV`; `10` words / `4` tok (`2.50`). |
| `7:12` | `OLV` | Come, my beloved, let us step into the fields; / let us lodge among the villages. | Breaks near-verbatim ESV/NIV; syncs `lodge` (`לוּן I`) with `1:13 OLV`. |
| `7:13` | `OLV` | Let us rise early for the vineyards; / let us see if the vine has budded, / if the grape blossom has opened, if the pomegranates have bloomed; / there I will give my lovemaking to you. | Breaks near-verbatim ESV; syncs with `6:11 OLV` and uses `lovemaking` for `דֹּדַי` (`1:2, 4; 4:10`). |
| `7:14` | `OLV` | The mandrakes release their scent, / and over our doorways lie all prized fruits, / new alongside old; / my beloved, I have treasured them for you! | Breaks **100% verbatim ESV/KJV**; syncs `prized fruits` with `4:13, 16 OLV`; **Pass 2A note fix #3 untouched!** |

### Chapter 8 (`ch_08.json` — `13` verses, `13` tier edits; `8:4` unchanged)
| Ref | Tier | De-Echoed Final Text | Literary / Clean-Room Rationale |
|---|---|---|---|
| `8:1` | `OLV` | If only you were like a brother to me, / one nursed at my mother’s breasts! / Finding you outdoors, I would kiss you, / yet they would not scorn me. | Breaks near-verbatim ESV/NRSV; preserves `3mp` `יָבוּזוּ`; links `scorn` with `8:7`. |
| `8:2` | `OLV` | I would guide you, bring you home to my mother’s house— / she would instruct me! / I would pour you spiced wine to drink, / the pressed juice of my pomegranate. | Breaks near-verbatim ESV; syncs `my mother’s house` (`3:4`); exact singular `pomegranate`. |
| `8:3` | `OLV` | His left hand rests beneath my head, / and his right folds me in its embrace. | Breaks ESV/NIV; **100% synced verbatim with `2:6 OLV`!** |
| `8:5` | `OLV` | Who is this ascending from the desert, / leaning close upon her beloved? / Under the apple tree I awakened you; / there your mother travailed with you, / there she who bore you travailed. | Breaks near-verbatim ESV; **syncs line 1 verbatim with `3:6a OLV`**; preserves `awakened` irony from `8:4` and `travailed` echoing **Pass 2A fixes #4 & #5 untouched!** |
| `8:6` | `OLV` | Press me like a seal against your heart, / like a seal across your arm; / for love is mighty as death, / passion relentless as Sheol; / its sparks are sparks of fire, / the very flame of Yah. | Breaks **95% verbatim ESV**; preserves cognate `sparks`/`sparks` (`רֶשֶׁף`/`רִשְׁפֵּי`), **`Sheol` (`H7585`), and `the very flame of Yah` (`H3050`) locks!** |
| `8:7` | `OLV` | Mighty waters cannot quench love, / nor can rivers sweep it away. / If a man gave all his house’s wealth for love, / they would scorn him utterly. | Breaks **100% verbatim ESV**; preserves `3mp` `יָבוּזוּ` + infinitive absolute `utterly`; links `scorn` with `8:1`. |
| `8:8` | `OLV` | Ours is a young sister, / whose breasts have not yet formed. / What will we do for our sister / when the day comes she is spoken for? | Breaks **100% verbatim ESV/NRSV**; dignified, natural cadence. |
| `8:9` | `OLV` | If she proves a wall, / we will raise a silver turret upon her; / and if she proves a door, / we will bar her with a plank of cedar. | Breaks near-verbatim ESV; exact singular `plank`; echoes `4:12` *bar*; **Pass 2A note fix #6 untouched!** |
| `8:10` | `OLV` | I myself am a wall, / and my breasts stand tall as towers; / and so, in his eyes, I became / one who brings peace. | Breaks close ESV/NIV; preserves emphatic `אֲנִי` and Hiphil `כְּמוֹצְאֵת`. |
| `8:11` | `OLV` | A vineyard belonged to Solomon in Baal-hamon; / he leased that vineyard out to keepers; / each man would bring a thousand silver pieces for its fruit. | Breaks near-verbatim ESV; preserves `יָבִיא` (*bring*) and `keepers` synced with `8:12`. |
| `8:12` | `OLV` | My vineyard—my very own—stands before me! / Keep the thousand for yourself, Solomon, / and two hundred go to the keepers of its fruit. | Breaks near-verbatim ESV/NIV; keeps exact `לְפָנָי` (*before me*) and `keepers`. |
| `8:13` | `OLV` | You who dwell amid the gardens, / companions listen closely for your voice— / let me hear it! | Breaks **100% verbatim ESV**; removes un-Hebrew `my` before `companions`. |
| `8:14` | `OLV` | Flee swiftly, my beloved—become like / a gazelle or a young stag of the deer / over the mountains of spices! | Breaks **100% verbatim ESV**; **syncs lines 2–3 verbatim with `2:17 OLV`!** |

---

## 3. Pass 2A Preservation & Hard-Lock Checklist

- **Pass 2A Fixes Preserved Verbatim (`6/6`):**
  1. `5:1` `literary`: `Eat, O friends; drink and be drunk, O lovers!` — **VERBATIM OK**
  2. `7:3` `exegetical_note` (`סוּג II`, `H5473` vs `H7735`) — **VERBATIM OK**
  3. `7:14` `exegetical_note` (`H1736` mandrakes vs Jer 24:1 baskets) — **VERBATIM OK**
  4. `8:5` `dynamic`: `there where your mother travailed in labor with you,` — **VERBATIM OK**
  5. `8:5` `exegetical_note` (`חָבַל I`) — **VERBATIM OK**
  6. `8:9` `exegetical_note` (`צוּר II` / `צוּר IV`) — **VERBATIM OK**
- **Divine Names & `Sheol`:** `H3068 = 0`, `H3069 = 0`, **`H3050 = 1` (`8:6` `flame of Yah` in all 3 tiers)**, **`H7585 = 1` (`8:6` `Sheol` in all 3 tiers)**; `0` `YHWH`/`Yahweh`/`LORD`/`Lord`/`God` across all primary tiers.
- **Masoretic *Ketiv/Qere*:** `0/0` in `SNG 5–8`.
- **Poetry & Line Parity:** `56/56` poetic verses (`>= 2` lines, exact `OAV`/`OLV`/`ODV` `\n` parity).
- **Typography & Banned Patterns:** `0` ASCII quotes, `100%` balanced double curly quotes, `0` `behold`/`beheld`/`shall`/archaicisms/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language, `0` ASCII `->`, `0` `leprosy`/`leper`/`leprous`.
- **Commercial Echo Scan:** `0` non-scriptural 6+ word commercial echo hits across `OLV`/`ODV` (the lone 5-word match in `6:1 OLV` is the irreducible literal Hebrew question `אָנָה הָלַךְ דּוֹדֵךְ` = *“Where has your beloved gone”*).
- **Word Ratios (all comfortably inside `[0.85, 4.20]`):**
  - `OAV`: min `1.25` (`6:8`), max `3.45` (`8:2`)
  - `OLV`: min `1.24` (`8:7`), max `3.00` (`8:3`)
  - `ODV`: min `1.25` (`8:4`), max `3.44` (`8:10`)
- **`auditor_model`:** `""` on all `4` chapters (reserved for Pass 3).

---

## 4. Automated Post-Edit Verification Output

```text
=== 1. EXPORT_BIBLE AUDIT_OT_CHAPTER ===
  ch 5: auditor_model='' | audit=([], [])
  ch 6: auditor_model='' | audit=([], [])
  ch 7: auditor_model='' | audit=([], [])
  ch 8: auditor_model='' | audit=([], [])

=== 2. VERIFY_WISDOM VERIFY_RANGE ===
  {'book': 'SNG', 'chapters': 4, 'verses': 56,
   'issues': ['SNG 5: missing auditor_model', 'SNG 6: missing auditor_model',
              'SNG 7: missing auditor_model', 'SNG 8: missing auditor_model'],
   'warnings': [], 'info': [],
   'h3068': 0, 'h3069': 0, 'h3050': 1,
   'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0,
   'poetry': 56, 'sheol_ok': 1,
   'kq_ok': 0, 'kq_total': 0, 'kq_pairs': 0, 'auditor_ok': 0}
```

**Verdict:** `SNG 5–8` **PASSES Pass 2B Literary & Clean-Room Audit** (`0` warnings, `0` non-auditor issues; `auditor_model` left `""` for Pass 3). Together with `SNG 1–4`, the entire **Song of Songs (`117` vv, `1,251` tokens)** is now de-echoed, refrain-synchronized, and ready for Pass 3 final verification and `auditor_model` stamping.
