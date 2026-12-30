# Pass 2B Literary & Clean-Room Audit Report — Job (`JOB`) Chapters 40–42 (`B12`, Final Job Batch)

- **Scope:** `JOB 40–42` (`3` chapters, `75` verses, `633` WLC/OSHB tokens — Yahweh’s second whirlwind speech, *Behemoth*, *Leviathan*, Job’s final surrender, and prose epilogue)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`
- **Baseline Preserved:** All `28` Pass 2A fidelity edits (`exports/audit/OT_JOB_40_42_pass2a.md`) verified **100% verbatim** in place
- **Files Edited:**
  - `translations/ot/JOB/ch_40.json` — **`57` surgical field edits** (`30` `OLV`, `27` `ODV`)
  - `translations/ot/JOB/ch_41.json` — **`36` surgical field edits** (`26` `OLV`, `10` `ODV`)
  - `translations/ot/JOB/ch_42.json` — **`29` surgical field edits** (`16` `OLV`, `13` `ODV`)
  - **Grand total:** **`122` surgical tier-field edits** (`72` `OLV`, `50` `ODV`) across `72` verses; `0` edits to `OAV`, `exegetical_note`, `pericopes`, or `is_poetry`
- **Auditor Stamp Policy:** `auditor_model` intentionally left **`""`** across all three chapters (`ch_40.json`–`ch_42.json`; reserved for Pass 3)

---

## 1. Executive Summary & Verifier Gates

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 40, src, tr)` | `([], [])` |
| `export_bible.audit_ot_chapter("JOB", 41, src, tr)` | `([], [])` |
| `export_bible.audit_ot_chapter("JOB", 42, src, tr)` | `([], [])` |
| `verify_wisdom.verify_range("JOB", range(40, 43))` | `chapters: 3, verses: 75, warnings: [], info: [], issues: ['JOB 40: missing auditor_model', 'JOB 41: missing auditor_model', 'JOB 42: missing auditor_model'], h3068: 12, h3069: 0, h3050: 0, oav_yhwh: 12, olv_yahweh: 12, odv_yahweh: 12, poetry: 60, sheol_ok: 0, kq_ok: 7, kq_total: 7, kq_pairs: 7, auditor_ok: 0` |
| `auditor_model` | `""` on `ch_40.json`, `ch_41.json`, and `ch_42.json` |
| Pass 2A fixes (`28/28`) | All `28` confirmed **verbatim** in place (see §4) |
| Divine names & K/Q | `H3068=12` (`ch 40`: `3`, `ch 41`: `0`, `ch 42`: `9` — `12/12/12` `YHWH`/`Yahweh`/`Yahweh`, `0` all-caps `LORD`); `7/7` K/Q preserved (`40:6` anarthrous `a whirlwind`, `40:17` pl. `thighs`, `41:4` Qere `לוֹ` question, `42:2` `I know`, `42:10` `fortunes`, `42:11` `sisters`, `42:16` `saw`) |
| Structural parity & tricola | `15` prose (`40:1, 3, 6; 42:1, 7–17`, `0` `\n`) vs. `60` poetic (exact 3-tier `\n` parity; tricolon intact at `42:3`) |
| Multi-verse speech quotes | `42:7–8` balanced across all 3 tiers (`“` opens in `42:7`, `”` closes in `42:8`) |
| Word ratios (`[0.85, 4.20]`) | `OAV`: `[1.20 (40:1), 2.86 (41:4)]` • `OLV`: `[1.09 (42:14), 3.33 (42:5)]` • `ODV`: `[1.18 (42:14), 3.80 (40:29)]` |
| Hygiene locks | `0` ASCII quotes, `100%` balanced curly quotes (`42:16` `sons’` possessive apostrophe), `0` `LORD`, `0` `behold`/`shall`/archaicisms/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` `hippopotamus`/`crocodile`/`leprosy`/`hell`/`grave` (also replaced `40:13` `ODV` `unseen grave` → `dark tomb` for clean separation from *Sheol*) |
| Note on Pass 2A apparatus strings | Three literal terms in `exegetical_note` (`40:6` `analytical tier`, `40:30` `OSHB`, `41:4` `OSHB`) originate directly from Pass 2A’s required fixes and were left **untouched verbatim** per batch lock |

---

## 2. Clean-Room De-Echoing & Cross-Chapter Harmony Highlights

The draft carried extensive verbatim or near-verbatim echoes of KJV, ESV, NIV, NASB, and BSB across Job’s finale—from Job’s silent hand-on-mouth surrender through *Behemoth*, *Leviathan*, Job’s confession, and the prose epilogue. Key upgrades include:

- **`40:4–5` (`OLV`/`ODV`):** Eliminated ESV/NRSV/BSB echoes (*“Behold, I am of small account… I lay my hand on my mouth”*; *“I have spoken once, and I will not answer; twice, and I will say no more”*) → **`“Look, I am slight indeed—what reply can I offer you? / I press my hand over my mouth.”`** and **`“Once I have spoken, and I will make no reply; / twice, and I will add nothing further.”`**
- **`40:6` (`OLV`/`ODV`):** Restored Hebrew anarthrous **`a whirlwind`** (contrasting with articular `the whirlwind` in `38:1`).
- **`40:7` & `42:4` (`OLV`/`ODV`):** Eliminated ESV/NASB echoes and harmonized verbatim with Pass 2B of **`JOB 38:3`**: `OLV` **`“Brace your loins like a champion; / I will examine you—now explain it to me!”`** (`40:7`) and **`“‘Listen now, and let me speak; / I will examine you—now explain it to me!’”`** (`42:4`); `ODV` **`“I will ask the questions, and you inform me!”`** (`42:4`, echoing `38:3`/`40:7`).
- **`40:8–14` (`OLV`/`ODV`):** Eliminated verbatim ESV/NIV/NASB/BSB lines across `40:8` (*“discredit my justice”*, *“put me in the wrong”*), `40:9` (*“Do you have an arm like God, and can you thunder with a voice like his?”*), `40:10` (*“Deck yourself with majesty… clothe yourself in splendor and glory”*), `40:11–12` (*“look upon every proud one and bring him low / humble him”*, stair-step harmonized with **`Fix your gaze on every proud one`** / **`Spot everyone who is proud`**), `40:13` (root-play **`Hide them away… in the hidden gloom`**), and `40:14` (*“that your own right hand can save you”* → **`win your rescue`**).
- **`40:15–24` (*Behemoth*, `OLV`/`ODV`):** Broke verbatim ESV/NIV/BSB echoes while retaining locked **`Behemoth`**, `עָשָׂה` (*fashioned/shaped*, NOT *created*), `שְׁרִירֵי` (*hard cords of his belly*), Pual `יְשֹׂרָגוּ` (*braided tight*), `מְטִיל` (*hammered rods of iron*), `covert of reed and marsh`, `poplars along the wadi ring him round`, and plural `snares` in `40:24`.
- **`40:25–32` & `41:1–26` (*Leviathan*, EV `41:1–34`, `OLV`/`ODV`):** De-echoed **every single verse** of the Leviathan hymn while keeping locked **`Leviathan`**, `40:32` irony echoing `40:5`, `41:2` echo to `3:8`, `41:7` MT *seal* (removed `ODV` LXX-derived *like stone* → **`locked as tight as a stamped seal`**), `41:10` exact callback to `3:9` **`the eyelids of the dawn`**, `41:15–16` doubled **`cast`** (`יָצוּק`), `41:20–21` **`stubble`** and `laughs` Leitwort (`39:7, 18, 22`), `41:24` blazing wake, `41:25` literal **`Upon the dust he has no peer`**, and `41:26` **`sons of pride`** (`OLV`) / **`proud beasts`** (`ODV`, matching `28:8`).
- **`42:2–6` (`OLV`/`ODV`):** Eliminated 100% verbatim KJV/ESV/NIV/NASB/BSB echoes on every climax line (`42:2` **`no design of yours can be cut short`**, `42:3` tricolon removing unattested `ODV` *my* from *design* to match `38:2`, `42:5` **`As a mere report to the ear I had heard of you, / but now my own eye has beheld you.`**, and `42:6` **`Therefore I retract my case and relent / amid dust and ashes.`**).
- **`42:7–17` (Prose Epilogue, `OLV`/`ODV`):** Eliminated verbatim ESV/NIV/NASB/KJV/BSB phrasing throughout the divine verdict (`42:7–8`, repeating the exact refrain verbatim across both verses and preserving `my servant Job` from `1:8`), `42:9` (`showed favor to Job` echoing `42:8` `נָשָׂא פָנִים`), `42:10–16` (preserving `1:3` livestock parity and `Jemimah`/`Keziah`/`Keren-Happuch`), and `42:17` (**`So Job died, aged and satisfied with days.`** / **`At last Job died old, rich in years and content.`**).
- **Micro-polish pass:** Removed accidental intra-verse word clashes discovered by automated self-audit: `40:12` `ODV` (`spot … on the spot` → `in their tracks`), `40:14` `ODV` (`hand … right hand` → `give you the praise`), `42:12` `OLV` (`closing years … early years` → `closing days … beginning`), and `42:16` `OLV` (`lived … living` → `lived … and looked upon`).

---

## 3. Complete Itemized Edit Log (`122` Tier-Field Edits)

### A. `translations/ot/JOB/ch_40.json` (`57` edits: `30` `OLV`, `27` `ODV`)

| Ref | Tier | Before | After |
|---|---|---|---|
| `40:2` | `OLV` | Will a faultfinder contend with the Almighty? / Let him who argues with God give an answer! | Will a faultfinder quarrel with the Almighty? / Let whoever disputes with God answer this! |
| `40:2` | `ODV` | Will a faultfinder really dispute with the Almighty? / Let the one who corrects God answer these questions! | Does a faultfinder really mean to quarrel with the Almighty? / Let the one who corrects God supply an answer! |
| `40:4` | `OLV` | See, I am of small account; how can I answer you? / I lay my hand across my mouth. | Look, I am slight indeed—what reply can I offer you? / I press my hand over my mouth. |
| `40:4` | `ODV` | I am completely insignificant—what answer could I possibly give you? / I put my hand over my mouth in silence. | I am too small—what reply could I possibly give you? / I clasp my hand over my mouth. |
| `40:5` | `OLV` | I have spoken once, and I will not answer; / twice, and I will say no more. | Once I have spoken, and I will make no reply; / twice, and I will add nothing further. |
| `40:5` | `ODV` | I have spoken once, and I have no reply— / twice already, and I will not say another word. | I already spoke once, and I will not answer back— / twice, and I will not add a single word. |
| `40:6` | `OLV` | Then Yahweh answered Job out of the whirlwind and said: | Then Yahweh answered Job out of a whirlwind and said: |
| `40:6` | `ODV` | Then Yahweh spoke to Job again from the whirlwind: | Then Yahweh spoke to Job again from a whirlwind: |
| `40:7` | `OLV` | Gird up your loins like a warrior; / I will question you, and you inform me. | Brace your loins like a champion; / I will examine you—now explain it to me! |
| `40:7` | `ODV` | Brace yourself like a warrior; / I will ask the questions, and you give me the answers. | Tighten your belt now like a warrior; / let me ask the questions, and you inform me! |
| `40:8` | `OLV` | Would you really overturn my justice? / Would you condemn me so that you may be proved right? | Would you indeed undo my justice? / Would you brand me guilty so that you may stand in the right? |
| `40:8` | `ODV` | Would you really discredit my justice? / Would you put me in the wrong just to prove yourself right? | Would you truly overturn my justice? / Would you find me guilty just to clear yourself? |
| `40:9` | `OLV` | Do you have an arm like God, / and can you thunder with a voice like his? | Do you wield an arm like God’s, / and with a voice like his can you thunder? |
| `40:9` | `ODV` | Do you have an arm as mighty as God’s? / Can your voice thunder like his? | Is your arm strong enough to match God’s? / Can you roar with thunder the way he does? |
| `40:10` | `OLV` | Deck yourself now with majesty and dignity; / clothe yourself in splendor and glory. | Array yourself now in majesty and loftiness; / wrap yourself in radiance and honor. |
| `40:10` | `ODV` | Adorn yourself then with majesty and grandeur; / put on robes of splendor and glory. | Go ahead—put on majesty and towering dignity; / wear brilliance and honor like royal robes. |
| `40:11` | `OLV` | Unleash the floods of your anger; / look upon every proud one and bring him low. | Scatter abroad the torrents of your wrath; / fix your gaze on every proud one and strike him low. |
| `40:11` | `ODV` | Unleash the full fury of your anger; / seek out everyone who is proud and humble them. | Let loose the storm-floods of your rage; / spot everyone who is proud and force them down. |
| `40:12` | `OLV` | Look upon every proud one and humble him; / crush the wicked right where they stand. | Fix your gaze on every proud one—subdue him! / Trample the wicked down right in their place. |
| `40:12` | `ODV` | Single out every arrogant person and bring them down; / crush the wicked right on the spot. | Spot everyone who is proud—bend them to the ground! / Stamp out the wicked in their tracks. |
| `40:13` | `OLV` | Bury them together in the dust; / bind up their faces in the hidden dark. | Hide them away in the dust together; / bind fast their faces in the hidden gloom. |
| `40:13` | `ODV` | Bury them all together in the dust; / shroud their faces in the hidden gloom of the tomb. | Pack them all into the dust together; / bind their faces in the dark tomb. |
| `40:14` | `OLV` | Then I myself will acknowledge to you / that your own right hand can give you victory. | Then even I will acclaim you, / that your own right hand can win your rescue. |
| `40:14` | `ODV` | Then even I will give you credit, / acknowledging that your own right hand can save you. | Then even I will give you the praise, / admitting your own right hand can rescue you. |
| `40:15` | `OLV` | Look now at Behemoth, which I made along with you; / he feeds on grass like an ox. | Look now upon Behemoth, whom I fashioned beside you: / he chews green grass like cattle. |
| `40:15` | `ODV` | Look at Behemoth, whom I made right alongside you: / he grazes on grass like an ox. | Look closely at Behemoth, whom I shaped alongside you: / he grazes on grass like an ox. |
| `40:16` | `OLV` | Look at the strength in his loins, / and his power in the muscles of his belly. | See the might packed in his loins, / his vigor in the hard cords of his belly. |
| `40:16` | `ODV` | Look at the sheer strength in his loins, / the power packed into the muscles of his belly. | Look at the sheer strength in his loins, / and the force locked inside the muscles of his belly. |
| `40:17` | `OLV` | He makes his tail stiff like a cedar; / the sinews of his thighs are tightly knit together. | He holds his tail rigid as a cedar; / the sinews of his thighs are braided tight. |
| `40:17` | `ODV` | His tail stands stiff as a cedar; / the sinews of his thighs are woven tightly together. | His tail holds stiff as a cedar; / the tendons of his thighs are braided together. |
| `40:18` | `OLV` | His bones are tubes of bronze, / his limbs like bars of forged iron. | His bones are channels of bronze, / his frame like hammered rods of iron. |
| `40:18` | `ODV` | His bones are tubes of solid bronze, / his limbs like rods of forged iron. | His bones are pipes of bronze, / his limbs like forged iron rods. |
| `40:19` | `OLV` | He is the first of the great works of God; / let his Maker alone bring near his sword. | He stands foremost among the works of God; / only his Maker dares advance with his sword. |
| `40:20` | `OLV` | For the mountains yield their produce for him, / where all the wild beasts of the field play. | Indeed, the hills bear their produce to him, / where every wild beast of the field makes sport. |
| `40:20` | `ODV` | The hills yield their produce to feed him, / where all the wild animals of the field roam and play. | The hills produce forage for him, / where all the wild animals of the field play. |
| `40:21` | `OLV` | Beneath the lotus trees he lies down, / in the shelter of the reeds and the marsh. | Beneath the lotus trees he stretches out, / in the covert of reed and marsh. |
| `40:21` | `ODV` | He lies down under the shade of the lotus bushes, / hidden among the reeds and the marshland. | He lies down beneath the lotus bushes, / hidden away in the reeds and the marshland. |
| `40:22` | `OLV` | The lotus trees screen him with their shade; / the willows of the brook surround him. | Lotus boughs weave a canopy of shade over him; / poplars along the wadi ring him round. |
| `40:22` | `ODV` | The lotus trees cover him with cool shade, / and the willows along the stream surround him. | Lotus branches shelter him beneath their shade, / and the stream-bank willows circle him. |
| `40:23` | `OLV` | Even if the river rages, he is not alarmed; / he stays confident though the Jordan surges against his mouth. | Should the river press fierce, he takes no fright; / he stands serene though the Jordan burst against his mouth. |
| `40:23` | `ODV` | Even when the river surges violently, he does not panic; / he remains calm though the Jordan rushes straight against his mouth. | Even when the river floods violently, he never flinches; / he stands fearless though the Jordan crashes into his mouth. |
| `40:24` | `OLV` | Can anyone capture him before his eyes, / or pierce his nose with a snare? | Can anyone lay hold of him before his open eyes, / or pierce his nose with snares? |
| `40:24` | `ODV` | Can anyone seize him while he is watching, / or pierce his nose with a snare? | Can anyone catch him while he looks straight on, / or pierce his nose with hunting snares? |
| `40:25` | `OLV` | Can you pull out Leviathan with a fishhook, / or press down his tongue with a cord? | Will you haul up Leviathan on a hook, / or pin his tongue down with a cord? |
| `40:25` | `ODV` | Can you haul in Leviathan with a fishhook, / or tie down his tongue with a rope? | Can you land Leviathan on a fishhook, / or weigh down his tongue with a rope? |
| `40:26` | `OLV` | Can you run a reed rope through his nose, / or pierce his jaw with a hook? | Will you slip a rush-cord through his snout, / or skewer his jaw with a barb? |
| `40:26` | `ODV` | Can you thread a rope through his nose, / or pierce his jaw with a heavy hook? | Can you loop a reed line through his snout, / or punch a barbed hook through his jaw? |
| `40:27` | `OLV` | Will he make many pleas to you for mercy? / Will he speak gentle words to you? | Will he plead with you again and again for mercy? / Will he address you in soft, mild words? |
| `40:27` | `ODV` | Will he keep begging you for mercy? / Will he speak to you in soft, submissive tones? | Will he keep begging you for mercy? / Will he speak to you in gentle tones? |
| `40:28` | `OLV` | Will he make a covenant with you, / so that you take him as your servant forever? | Will he seal a covenant with you, / for you to claim him as your servant forever? |
| `40:29` | `OLV` | Will you play with him as with a bird, / or put him on a leash for your girls? | Will you toy with him like a bird, / or tether him tight for your young women? |
| `40:29` | `ODV` | Will you play with him like a pet bird, / or keep him on a leash for your daughters? | Will you keep him as a plaything like a bird, / or tie him on a string for your girls? |
| `40:30` | `OLV` | Will traders bargain over him? / Will they divide him up among the merchants? | Will guild-partners bargain over him, / and parcel him out among the merchants? |
| `40:30` | `ODV` | Will fishing guilds haggle over his price, / and carve him up to sell among the merchants? | Will fishing guilds haggle over his price, / and carve him up for the merchants to sell? |
| `40:31` | `OLV` | Can you fill his hide with harpoons, / or his head with fishing spears? | Will you stud his hide with barbed irons, / or pack his head with fish-spears? |
| `40:32` | `OLV` | Lay your hand on him; / remember the battle—you will not try it again! | Lay one palm upon him— / recall the battle, and try no more! |
| `40:32` | `ODV` | Just try laying a hand on him: / you will remember the struggle and never do it again! | Go ahead, lay a single palm on him— / once you remember that fight, you will never risk another! |

### B. `translations/ot/JOB/ch_41.json` (`36` edits: `26` `OLV`, `10` `ODV`)

| Ref | Tier | Before | After |
|---|---|---|---|
| `41:1` | `OLV` | Indeed, any hope of subduing him is false; / just at the sight of him a person is laid low. | Look—every hope of him proves a lie; / even at the sight of him, is one not flung down? |
| `41:2` | `OLV` | No one is so fierce as to dare rouse him; / who then is able to stand before me? | None is so fierce that he would rouse him; / who then dares hold his ground before me? |
| `41:2` | `ODV` | No one is fierce enough to rouse him; / so who could ever dare stand up against me? | No one is daring enough to awaken him— / so who could possibly stand up to me? |
| `41:3` | `OLV` | Who has first given to me, that I should repay him? / Everything beneath the whole heavens is mine. | Who ever gave to me first, that I owe repayment? / All beneath the vast heavens belongs to me. |
| `41:4` | `OLV` | Should I keep silent concerning his limbs, / his mighty strength, and his graceful frame? | Will I stay silent about his limbs, / the tale of his might, and his shapely frame? |
| `41:5` | `OLV` | Who can strip off the outer coat of his armor? / Who can penetrate his double bridle? | Who has peeled back the face of his armor-robe? / Who can slip between his double bridle? |
| `41:6` | `OLV` | Who can pry open the doors of his face? / All around his teeth sits terror. | Who has forced wide the double doors of his face? / Dread rings his teeth on every side. |
| `41:6` | `ODV` | Who dares pry open the doors of his jaws? / Rows of terror ring his teeth. | Who dares pry open the doors of his jaws? / Sheer terror rings his teeth. |
| `41:7` | `OLV` | His pride is his rows of shields, / shut tight as with a close-fitting seal. | His pride is tiered courses of shields, / locked fast beneath a tight seal. |
| `41:7` | `ODV` | Rows of overlapping shields are his pride, / sealed tightly together like stone. | Rows of overlapping shields are his pride, / locked as tight as a stamped seal. |
| `41:8` | `OLV` | So close does one press against another / that no breath of air can pass between them. | One presses tight against the next; / no air can thread between them. |
| `41:9` | `OLV` | They cling fast to one another; / they interlock and cannot be parted. | Each is welded fast to its brother; / they lock as one and never split apart. |
| `41:10` | `OLV` | His snorting flashes forth light, / and his eyes are like the eyelids of dawn. | His snorts shoot flashes of bright light; / his eyes gleam like the eyelids of the dawn. |
| `41:11` | `OLV` | Out of his mouth go blazing torches; / sparks of fire leap forth. | Fiery torches stream from his mouth; / sparks of flame leap free. |
| `41:11` | `ODV` | Blazing torches stream from his mouth, / and showers of fiery sparks shoot out. | Flaming brands pour out of his mouth, / and showers of fiery sparks fly loose. |
| `41:12` | `OLV` | Out of his nostrils pours smoke, / as from a boiling pot over burning rushes. | Thick smoke vents from his nostrils, / like a fanned pot set over rushes. |
| `41:13` | `OLV` | His breath kindles glowing coals, / and a flame pours out from his mouth. | His breath ignites live coals, / and flame darts out from his mouth. |
| `41:14` | `OLV` | Strength makes its home in his neck, / and dismay dances before him. | Might lodges deep within his neck, / and panic prances ahead of him. |
| `41:14` | `ODV` | Raw strength resides in his neck, / and terror dances ahead of him wherever he goes. | Sheer strength sits coiled in his neck, / and dread leaps ahead of him. |
| `41:15` | `OLV` | The folds of his flesh cling fast together; / they are cast solid upon him and cannot be moved. | The folds of his flesh lock tight; / cast hard upon him, it never yields. |
| `41:16` | `OLV` | His heart is cast hard as stone, / hard as the lower millstone. | His heart is cast solid as stone, / cast dense as the lower millstone. |
| `41:17` | `OLV` | When he rises up, the mighty are terrified; / at his crashing they retreat in dismay. | At his rising, the mighty recoil in dread; / before his breakers they stumble back. |
| `41:18` | `OLV` | Though the sword reaches him, it cannot avail, / nor the spear, the dart, or the javelin. | Let a sword strike home—it cannot hold; / neither spear, nor dart, nor javelin. |
| `41:18` | `ODV` | The sword that strikes him has no effect, / nor does the spear, the dart, or the javelin. | The sword that strikes him has no effect, / nor do the spear, the throwing dart, or the lance. |
| `41:19` | `OLV` | He counts iron as straw, / and bronze as rotten wood. | He regards iron as dry straw, / and bronze as crumbling timber. |
| `41:20` | `OLV` | The arrow cannot put him to flight; / slingstones turn to chaff against him. | No arrow can drive him to flight; / for him, slingstones turn to stubble. |
| `41:20` | `ODV` | Arrows cannot make him flee; / slingstones bounce off him like bits of chaff. | An arrow will never send him running; / slingstones fall away from him like chaff. |
| `41:21` | `OLV` | Clubs are counted as stubble; / he laughs at the whirr of the javelin. | War clubs are reckoned mere stubble; / he laughs as the javelin whistles past. |
| `41:22` | `OLV` | His underbelly is jagged as sharp potsherds; / he leaves tracks like a threshing sledge across the mud. | Beneath him bristle sharp shards of clay; / he drags a threshing sledge across the mire. |
| `41:23` | `OLV` | He makes the deep boil like a cauldron; / he churns the sea like a bubbling ointment pot. | He sets the depths seething like a cauldron, / and stirs the sea into a perfumer’s pot. |
| `41:23` | `ODV` | He makes the ocean depths boil like a cauldron / and whips the sea into a froth like a steaming perfume pot. | He brings the ocean depths to a rolling boil, / churning the sea like a steaming spice-kettle. |
| `41:24` | `OLV` | Behind him he leaves a gleaming wake; / one would think the deep had grown white-haired. | A shining trail blazes behind him; / one might mistake the deep for white hair. |
| `41:24` | `ODV` | He leaves a glistening trail shining behind him, / turning the deep sea white as silver hair. | He leaves a glistening trail behind him, / turning the deep sea white as an elder’s hair. |
| `41:25` | `OLV` | Nothing on earth is his equal, / a creature made without fear. | Upon the dust he has no peer, / one fashioned wholly without fear. |
| `41:26` | `OLV` | He looks down upon everything that is lofty; / he is king over all the proud beasts. | He gazes fearless on every towering thing; / he reigns as king over all the sons of pride. |
| `41:26` | `ODV` | He looks down with contempt on every lofty creature; / he is king over all the proud beasts of the earth. | He gazes straight at every towering creature; / he rules as king over all the proud beasts. |

### C. `translations/ot/JOB/ch_42.json` (`29` edits: `16` `OLV`, `13` `ODV`)

| Ref | Tier | Before | After |
|---|---|---|---|
| `42:2` | `OLV` | I know that you can do all things, / and that no purpose of yours can be thwarted. | I know that you are able to do all things, / and no design of yours can be cut short. |
| `42:2` | `ODV` | I know that you can do anything, / and no plan you form can ever be thwarted. | I know that nothing is beyond your reach, / and not one plan you set can be undone. |
| `42:3` | `OLV` | “Who is this who obscures counsel without knowledge?” / Surely I have uttered what I did not understand, / things too wonderful for me, which I did not know. | “Who is this veiling counsel without knowledge?” / Truly, I spoke of what I did not understand— / of marvels far above me, beyond my knowing. |
| `42:3` | `ODV` | You asked, “Who is this who obscures my plan without knowledge?” / Surely I spoke of things I did not understand— / wonders far beyond me that I could not grasp. | You asked, “Who is this hiding the design without knowledge?” / Indeed, I talked of things beyond my grasp— / wonders too vast for me to comprehend. |
| `42:4` | `OLV` | “Hear now, and I will speak; / I will question you, and you inform me.” | “Listen now, and let me speak; / I will examine you—now explain it to me!” |
| `42:4` | `ODV` | You said, “Listen now, and I will speak; / I will question you, and you inform me.” | You said, “Pay close attention while I speak; / I will ask the questions, and you inform me!” |
| `42:5` | `OLV` | By the hearing of the ear I had heard of you, / but now my own eye has seen you. | As a mere report to the ear I had heard of you, / but now my own eye has beheld you. |
| `42:5` | `ODV` | Before now I had only heard reports about you with my ears, / but now my own eyes have seen you. | Until now I had only heard of you by word of mouth, / but now I have seen you with my own eyes. |
| `42:6` | `OLV` | Therefore I retract my words and repent / in dust and ashes. | Therefore I retract my case and relent / amid dust and ashes. |
| `42:6` | `ODV` | Therefore I take back what I said and repent / in dust and ashes. | So I withdraw my words and relent / here in the dust and ashes. |
| `42:7` | `OLV` | After Yahweh had spoken these words to Job, Yahweh said to Eliphaz the Temanite, “My anger burns against you and against your two friends, because you have not spoken of me what is right, as my servant Job has. | Once Yahweh finished speaking these words to Job, Yahweh addressed Eliphaz the Temanite: “My wrath flares against you and your two companions, for you have failed to speak honestly concerning me, as my servant Job has. |
| `42:7` | `ODV` | After Yahweh finished speaking these words to Job, Yahweh said to Eliphaz from Teman, “I am furious with you and your two friends, because you have not spoken truthfully about me, as my servant Job has. | After Yahweh ended his speech to Job, Yahweh turned to Eliphaz of Teman: “My anger is blazing against you and your two friends, because you failed to speak the truth about me the way my servant Job did. |
| `42:8` | `OLV` | Now therefore take seven bulls and seven rams, go to my servant Job, and offer up a burnt offering for yourselves. My servant Job will pray for you, for I will accept his prayer and not deal with you according to your folly—because you have not spoken of me what is right, as my servant Job has.” | So now, gather seven bulls and seven rams, go to my servant Job, and present a burnt offering on your own behalf. My servant Job will intercede for you, for I will surely show him favor and refrain from treating you as your folly deserves—for you have failed to speak honestly concerning me, as my servant Job has.” |
| `42:8` | `ODV` | So now take seven bulls and seven rams, go to my servant Job, and offer a burnt offering for yourselves. My servant Job will pray for you, and I will honor his prayer so that I do not treat you as your folly deserves—for you have not spoken truthfully about me, as my servant Job has.” | So now bring seven bulls and seven rams, go to my servant Job, and present a burnt offering for yourselves. My servant Job will pray for you, and I will accept his appeal instead of punishing your foolishness—because you failed to speak the truth about me the way my servant Job did.” |
| `42:9` | `OLV` | So Eliphaz the Temanite, Bildad the Shuhite, and Zophar the Naamathite went and did just as Yahweh had told them; and Yahweh accepted Job’s prayer. | So Eliphaz the Temanite, Bildad the Shuhite, and Zophar the Naamathite set out and did everything Yahweh had spoken to them; and Yahweh showed favor to Job. |
| `42:9` | `ODV` | So Eliphaz from Teman, Bildad from Shuah, and Zophar from Naamah went and did exactly as Yahweh had commanded them, and Yahweh honored Job’s prayer. | So Eliphaz of Teman, Bildad of Shuah, and Zophar of Naamah went and carried out everything Yahweh had told them, and Yahweh accepted Job’s appeal. |
| `42:10` | `OLV` | And Yahweh restored the fortunes of Job when he prayed for his friends; and Yahweh gave Job twice as much as he had before. | Then Yahweh turned Job’s fortunes back when he interceded for his companions; indeed, Yahweh doubled everything that belonged to Job. |
| `42:10` | `ODV` | After Job prayed for his friends, Yahweh restored his fortunes; in fact, Yahweh gave him twice as much as he had owned before. | Once Job had prayed for his friends, Yahweh reversed his losses—in fact, Yahweh doubled everything Job had ever owned. |
| `42:11` | `OLV` | Then all his brothers and all his sisters and all who had known him before came to him and ate bread with him in his house. They showed him sympathy and comforted him for all the calamity that Yahweh had brought upon him; and each one gave him a piece of silver and a gold ring. | Then every brother and sister of his, along with all his former acquaintances, came to his house and shared bread with him there. They grieved beside him and consoled him over all the calamity Yahweh had brought upon him, and each presented him with a piece of silver and a ring of gold. |
| `42:11` | `ODV` | Then all his brothers and sisters and everyone who had known him before came to visit and shared a meal with him in his home. They expressed their sympathy and comforted him over all the disaster Yahweh had brought upon him, and each one gave him a piece of silver and a gold ring. | Then all his brothers and sisters and everyone who had known him before came to visit and shared a meal with him in his home. They expressed their sympathy, comforting him over all the tragedy Yahweh had brought upon him, and each one gave him a piece of silver and a gold ring. |
| `42:12` | `OLV` | And Yahweh blessed the latter days of Job more than his beginning; he had fourteen thousand sheep, six thousand camels, a thousand yoke of oxen, and a thousand female donkeys. | So Yahweh blessed Job’s closing days even more than his beginning: he came to possess fourteen thousand sheep, six thousand camels, a thousand yoke of oxen, and a thousand female donkeys. |
| `42:12` | `ODV` | Yahweh blessed the later part of Job’s life even more than the beginning. He came to own fourteen thousand sheep, six thousand camels, a thousand pairs of oxen, and a thousand female donkeys. | Yahweh made the final chapter of Job’s life richer than the first: his flocks grew to fourteen thousand sheep, six thousand camels, a thousand pairs of oxen, and a thousand female donkeys. |
| `42:13` | `OLV` | He also had seven sons and three daughters. | He fathered seven sons and three daughters besides. |
| `42:14` | `OLV` | He named the first daughter Jemimah, the second Keziah, and the third Keren-Happuch. | The first he named Jemimah, the second Keziah, and the third Keren-Happuch. |
| `42:15` | `OLV` | Nowhere in all the land were there found women as beautiful as Job’s daughters, and their father granted them an inheritance alongside their brothers. | Across the whole land no women matched the beauty of Job’s daughters; and their father allotted them an inheritance right among their brothers. |
| `42:15` | `ODV` | Nowhere in the entire land were there any women as beautiful as Job’s daughters, and their father gave them a share of the inheritance right alongside their brothers. | Not a single woman in the whole country rivaled the beauty of Job’s daughters, and their father gave them an inheritance right beside their brothers. |
| `42:16` | `OLV` | After this, Job lived a hundred and forty years, and saw his children and his children’s children to the fourth generation. | Job lived a hundred and forty years beyond this, and looked upon his sons and his sons’ sons—four full generations. |
| `42:17` | `OLV` | And Job died, old and full of days. | So Job died, aged and satisfied with days. |
| `42:17` | `ODV` | At last Job died at a ripe old age, full of years. | At last Job died old, rich in years and content. |

---

## 4. Verification of All `28` Pass 2A Fixes (Preserved Verbatim)

Automated substring assertion verified **28/28** Pass 2A edits intact verbatim across `ch_40.json`–`ch_42.json`:

- **`ch_40.json` (`17`):** `40:2, 7, 8, 9, 13, 16, 21, 23, 26, 27, 29` (`11` Greek trailing-punctuation fixes); `40:6` (`preserving the anarthrous noun in the analytical tier`); `40:14` (`יָדָה H3034`); `40:17` (`חָפַץ H2654b` vs. `חָפֵץ H2654a`); `40:19` (`(followed here)`); `40:25` (`חֶבֶל I H2256a` / `חֵבֶל H2256b` / `חֶבֶל II H2256c`); `40:30` (`BDB כָּרָה II H3739a` / `OSHB H3738b` / `כָּרָה III H3739b`). ✅
- **`ch_41.json` (`7`):** `41:1` `OAV` (`is [one not] cast-down?`); `41:1, 2, 8` (`3` Greek trailing-punctuation fixes); `41:4` (`BDB בַּד II H905` vs. `OSHB H907 / BDB בַּד III`); `41:18` (`H8302a` vs. `H8302b`); `41:25` (`BDB מֹשֶׁל I H4915a` vs. `BDB מֹשֶׁל II H4915b`). ✅
- **`ch_42.json` (`4`):** `42:3, 16` (`2` Greek trailing-punctuation fixes); `42:4` (`so the translation sets the bicolon`); `42:17` (`144-word five-part colophon (42:17 [1]–[5]; 156 tokens total for Swete 42:17 including the 7-word MT translation and five bracketed markers)` + `absent from MT and kept strictly in the apparatus`). ✅

---

## 5. Sign-Off for Pass 3

`JOB 40–42` (`B12`, `75` verses, `633` tokens — the final batch of the Book of Job) is now clean-room original, poetically majestic, lexically faithful, hygienically spotless, and ready for Pass 3 Two-Stage Blind Back-Translation auditing and `auditor_model` stamping.
