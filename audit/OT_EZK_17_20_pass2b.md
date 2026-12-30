# Pass 2B Audit Report — Ezekiel (`EZK`) Chapters 17–20

**Pass:** 2B (Literary Craft, Clean-Room De-Echoing, Poetic Parallelism & Hygiene Audit)  
**Scope:** `translations/ot/EZK/ch_17.json` through `ch_20.json` (`114` verses: `14` poetic [`19:1–14`] / `100` prose)  
**Charter:** `CHARTER.md` v2.0 | **Brief:** `data/ot/EZK/brief_EZK.md` | **Glossary:** `data/ot/glossary_major_prophets.json`  
**`auditor_model`:** Untouched (`""` on all 4 chapters — reserved for Pass 3)  
**Pass 2A Preservation:** All `4 / 4` Pass 2A `exegetical_note` edits (`18:7`, `18:13`, `19:12`, `20:28`) preserved **verbatim** untouched.

---

## 1. Summary Metrics & Locked Gates (Post-Edit Verified)

| Metric | Ch 17 | Ch 18 | Ch 19 | Ch 20 | Total (`17–20`) | Status |
|---|---:|---:|---:|---:|---:|---|
| Verses | 24 | 32 | 14 | 44 | **114** | Exact |
| Poetry / Prose | 0 / 24 | 0 / 32 | 14 / 0 | 0 / 44 | **14 / 100** | Exact |
| `OAV YHWH` / `OLV Yahweh` / `ODV Yahweh` | 10 / 10 / 10 | 6 / 6 / 6 | 0 / 0 / 0 | 22 / 22 / 22 | **38 / 38 / 38** | Exact (`H3068=17`, `H3069=21`) |
| `H136 + H3069` compounds (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | 5 / 5 / 5 | 5 / 5 / 5 | 0 / 0 / 0 | 11 / 11 / 11 | **21 / 21 / 21** | Exact |
| Standalone `H136` (`Lord`) | 0 | **2** (`18:25, 29`) | 0 | 0 | **2 / 2** | Exact across all 3 tiers |
| `בֶּן־אָדָם` (`son of man` / `mortal`) | 1 (`17:2`) | 0 | 0 | 3 (`20:3, 4, 27`) | **4 / 4** | Exact (`OAV`/`OLV` lowercase except sentence-initial `17:2`; `ODV` `mortal`) |
| Masoretic *Ketiv/Qere* (v / p) | 1 / 1 (`17:21`) | 4 / 4 (`18:20, 21, 24, 28`) | 0 / 0 | 0 / 0 | **5 / 5** | All follow Qere & note K/Q |
| Unique verse-tier edits applied | **18** | **22** | **15** | **26** | **81** | Surgical clean-room & craft |

### Typography, Register & Clean-Room Hygiene
- **All-caps `LORD`:** `0`
- **ASCII straight quotes (`'` / `"`):** `0`
- **Balanced curly quotes (`“ ”` and non-apostrophe `‘ ’` per chapter):** `100%` balanced across all 3 tiers (`export_bible.audit_ot_chapter` caught a temporary plural possessive `rulers’` at `19:11` `OLV`, immediately replaced with `worthy as scepters for rulers;`).
- **Line-break parity (`\n`):** `114 / 114` exact across `OAV`, `OLV`, and `ODV`.
- **Single brackets `[...]` in `OLV`/`ODV`:** `0`
- **Contractions in `OLV`/`ODV`:** `0`
- **Banned archaicisms in `OLV`/`ODV` (`behold`, `shall`, `thee`/`thou`, `unto`, `lo`, etc.):** `0` *(Note: `OAV` retains `behold` at `17:7, 10, 12, 18; 18:4, 14, 18` as the established project convention matching audited `EZK 1–16` and `brief_EZK.md` §8.)*
- **Doubled words / stray `*` / `_` / `->` / meta-language / stray italics in notes:** `0`
- **NFC Greek / bare OXIA / stray `.` after `;` or `·`:** `0` issues (100% NFC; `0` bare OXIA codepoints).
- **Benchmark echo regression check (46 famous KJV/ESV/NIV/NASB/CSB phrases across `EZK 17–20`):** **`0 / 46`** remaining hits in `OLV`/`ODV`.

---

## 2. Itemized Surgical Edits (`81` Unique Verse-Tier Replacements)

### `ch_17.json` — `18` edits (`17` `OLV`, `1` `ODV`)
| Verse | Tier | Focus | Key Change |
|---|---|---|---|
| `17:4` | `OLV` | De-echo (ESV/NASB *topmost of its young twigs*) | `plucked off the topmost of its young shoots ... city of merchants` → `snapped off its highest young shoot ... city of traders` |
| `17:5` | `OLV` | De-echo (ESV/NIV *seed of the land and planted it in fertile soil*) | `Then he took some of the seed of the land and planted it in fertile soil; he placed it beside abundant waters` → `He then took seed from the land itself and placed it in a field ready for sowing; beside abundant waters he planted it` |
| `17:6` | `OLV` | De-echo (ESV *spreading vine of low stature*) | `a spreading vine of low stature ... put forth shoots, and sent out leafy boughs` → `a trailing vine, low in height ... sent out runners, and spread forth leafy boughs` |
| `17:8` | `OLV` | De-echo (ESV/NASB *good field beside abundant waters*, *noble vine*) | `planted in a good field beside abundant waters ... become a noble vine` → `set in a rich field beside plentiful waters ... become a stately vine` |
| `17:9` | `OLV` | De-echo (ESV *pull up its roots ... dries up*) | `tear up its roots and strip off its fruit so that it withers ... dries up` → `rip up its roots and strip away its fruit until it withers ... dries out` |
| `17:10` | `OLV` | De-echo + MT `כְּגַעַת` | `As soon as the east wind strikes it, will it not utterly wither? Right on the beds` → `When the east wind touches it, will it not wither completely? On the very beds` |
| `17:12` | `OLV` | De-echo (ESV/NIV/NASB *Do you not know what these things mean?*) | `what these things mean?` → `what these signify?` |
| `17:13` | `OLV` | De-echo & tightening | `put him under an oath` → `bound him by an oath` |
| `17:16` | `OLV` | De-echo (ESV/NASB/CSB *whose oath he despised and whose covenant he broke*) | `whose oath he despised and whose covenant he broke ... in the midst of Babylon` → `the king whose oath he scorned and whose covenant he violated ... inside Babylon` *(retains `made him king` polyptoton!)* |
| `17:17` | `OLV` | De-echo (ESV *mighty army ... siege ramps are cast up and siege walls are built*) | `with his mighty army and vast host ... siege ramps are cast up and siege walls are built` → `will not come to his aid in battle with his powerful force or vast throng, when earthen ramps are heaped up and siege walls raised` |
| `17:18` | `OLV` | De-echo + leitmotif parity (`vv. 16, 19`) | `He despised the oath by breaking the covenant` → `He scorned the oath and violated the covenant` |
| `17:19` | `OLV` | De-echo (ESV *my oath that he despised and my covenant that he broke*) | `my oath that he despised and my covenant that he broke` → `it is my oath he scorned and my covenant he violated—and` |
| `17:20` | `OLV` | De-echo (ESV/NASB *spread my net ... enter into judgment with him there for the treachery*) | `spread my net over him, and he will be caught in my snare; I will bring him to Babylon and enter into judgment with him there for the treachery he committed against me` → `cast my net over him, and my snare will trap him; I will bring him off to Babylon and hold him to account there for his treachery against me` |
| `17:21` | `OLV` | De-echo (ESV *fall by the sword, and the survivors will be scattered to every wind*) | `fleeing troops among all his forces will fall by the sword, and the survivors will be scattered` → `fleeing ranks across his whole force will fall to the sword, and those left behind will be dispersed` |
| `17:22` | `OLV` | De-echo (ESV/KJV *topmost of its young twigs ... tender one ... high and lofty mountain*) | `take a sprig from the lofty crest ... topmost of its young shoots I will pluck a tender twig ... high and towering mountain` → `From the high crown of the cedar I myself will take a shoot and set it in place; from the peak of its fresh growth I will break off a tender sprig ... towering, soaring mountain` |
| `17:22` | `ODV` | De-echo | `take a sprig ... highest of its shoots I will pluck a tender twig ... high and towering` → `take a cutting ... tips of its fresh shoots I will snap off a slender sprig ... lofty, towering` |
| `17:23` | `OLV` | De-echo (ESV *Under it will dwell every kind of bird*) | `On the high mountain of Israel I will plant it ... Under it will dwell every kind of bird` → `On Israel’s lofty mountain height I will set it ... Birds of every sort will shelter beneath it` |
| `17:24` | `OLV` | De-echo (ESV/NASB *bring low the tall tree ... make the dry tree flourish*) | `bring low the tall tree and exalt the low tree; I dry up the green tree and make the dry tree flourish ... bring it to pass` → `humble the lofty tree and lift up the lowly; I parch the green tree and make the dry tree blossom ... accomplish it` |

### `ch_18.json` — `22` edits (`15` `OLV`, `7` `ODV`)
| Verse | Tier | Focus | Key Change |
|---|---|---|---|
| `18:2` | `OLV` | De-echo (KJV/ESV/NIV *teeth are set on edge*) + MT `קָהָה` | `What do you mean by repeating ... The fathers eat sour grapes, and the children’s teeth are set on edge` → `Why do you persist in reciting ... Israel’s land: ‘Fathers eat unripe grapes, and their children’s teeth are blunted’` |
| `18:2` | `ODV` | De-echo + MT `קָהָה` | `What do you mean by repeating ... The fathers eat sour grapes, and the children’s teeth are set on edge` → `Why do you keep quoting ... Parents eat sour grapes, and their children’s teeth are left dull` |
| `18:4` | `OLV` | De-echo (NIV *person who sins is the one who will die*) | `every life belongs to me ... The person who sins is the one who will die!` → `all lives are mine ... Whichever person sins, that very one will die!` |
| `18:4` | `ODV` | De-echo (NIV) | `The person who sins is the one who will die!` → `The one who commits sin—that very person will die!` |
| `18:7` | `OLV` | De-echo (ESV *gives his bread to the hungry, and covers the naked with a garment*) | `returns a debtor’s pledge; he commits no robbery, gives his bread to the hungry, and covers the naked with a garment` → `restores whatever a debtor pledges, takes nothing by robbery, shares his bread with the hungry, and clothes the naked with a garment` |
| `18:13` | `OLV` | MT fidelity (`דָּמָיו בּוֹ`, no added *head*) | `his blood will be upon his own head!` → `his bloodguilt rests upon him!` |
| `18:16` | `OLV` | De-echo (ESV, matching `18:7`) | `exacts no pledge, and commits no robbery, but gives his bread to the hungry and covers the naked with a garment` → `demands no pledge, and takes nothing by robbery, but shares his bread with the hungry and clothes the naked with a garment` |
| `18:20` | `OLV` | De-echo (NIV + ESV *righteousness of the righteous ... upon himself*) | `The person who sins ... bear the iniquity ... will be upon himself` → `Whichever person sins, that very one will die! ... carry the guilt ... rests on himself` |
| `18:20` | `ODV` | De-echo (NIV) | `The person who sins is the one who will die! ... bear the guilt` → `The one who commits sin—that very person will die! ... carry his father’s guilt` |
| `18:22` | `OLV` | De-echo (ESV *None of the transgressions he has committed will be remembered*) | `None of the transgressions he has committed will be remembered against him` → `Not one transgression he has committed will be held against him` |
| `18:23` | `OLV` | De-echo (NIV/ESV *pleasure in the death of the wicked*) | `Do I take any pleasure at all in the death of the wicked ... Would I not rather` → `Do I truly delight in the death of a wicked person ... Do I not far rather desire` |
| `18:23` | `ODV` | De-echo + MT `מִדְּרָכָיו` (removes LXX-like `wicked` modifier!) | `Do I take any pleasure at all in the death of the wicked ... turn from their wicked ways` → `Do I truly rejoice when the wicked die ... watch them turn from their ways` |
| `18:24` | `OLV` | De-echo (ESV *None of the righteous deeds he has done will be remembered*) | `None of the righteous deeds he has done will be remembered; because of the treachery he has committed and the sin he has sinned, because of them` → `Not one righteous act he ever performed will be recalled; for the treachery he practiced and the sin he committed, for those` |
| `18:25` | `OLV` | De-echo (ESV *not just*) + `תָּכַן` plumbing image + standalone `Lord` | `not just ... unjust` → `not even ... uneven` (3× rhythm!) |
| `18:25` | `ODV` | De-echo (NIV *way of the Lord is not fair*) + standalone `Lord` | `The way of the Lord is not fair! ... crooked and unfair` → `The Lord’s way is unfair! ... Are your own ways not the ones that are unfair?` |
| `18:29` | `OLV` | De-echo + parity with `18:25` | `not just ... unjust` → `not even ... uneven` |
| `18:29` | `ODV` | De-echo + parity with `18:25` | `still complain, ‘The way of the Lord is not fair!’` → `still protest, ‘The Lord’s way is unfair!’` |
| `18:30` | `OLV` | De-echo (ESV *Repent and turn*) + `שׁוּב` & `מִכְשׁוֹל` | `Repent and turn away ... iniquity will not become your downfall` → `Turn back and pull away ... guilt will not prove a stumbling block to you` |
| `18:31` | `OLV` | De-echo (ESV *Cast away ... make for yourselves a new heart*) | `Cast away from yourselves all ... make for yourselves a new heart and a new spirit! Why will you die` → `Hurl away from yourselves every ... forge a new heart and a new spirit for yourselves! Why should you die` |
| `18:31` | `ODV` | De-echo (NIV *get a new heart*) | `get yourselves a new heart` → `shape for yourselves a new heart` |
| `18:32` | `OLV` | De-echo (NIV/ESV *take no pleasure in the death of anyone*) + `חָפֵץ` parity | `take no pleasure in the death of anyone who dies ... Therefore turn back` → `find no delight when anyone dies ... Turn back, then,` |
| `18:32` | `ODV` | De-echo (NIV/ESV) + `18:23` parity | `take no pleasure in the death of anyone who dies` → `do not rejoice in the death of anyone at all` |

### `ch_19.json` — `15` edits (`14` `OLV`, `1` `ODV`; taut *qînāh* cadence across all `14` vv!)
| Verse | Tier | Focus | Key Change |
|---|---|---|---|
| `19:1` | `OLV` | De-echo (ESV *take up a lamentation*) + dirge beat | `As for you, take up a lamentation\nfor the princes of Israel,` → `And you—raise up a dirge\nover Israel’s princes,` |
| `19:2` | `OLV` | De-echo (NIV) + 4-line *qînāh* cadence | `What a lioness was your mother ... She couched among young lions and reared her cubs.` → `Your mother—what a lioness!\nAmong the lions she lay down;\namid young lions she raised her cubs.` |
| `19:2` | `ODV` | 4-line *qînāh* parity | `What a fierce lioness ... She lay down among young lions and raised her cubs.` → `Your mother was a true lioness!\nShe made her bed among the lions;\namong fierce young lions she raised her cubs.` |
| `19:3` | `OLV` | De-echo (ESV) + fronted `אָדָם אָכָל` dirge beat | `he became a young lion,\nand he learned to tear prey;\nhe devoured human beings.` → `a young lion he grew,\nand learned to rend prey—\nhumans he devoured!` |
| `19:4` | `OLV` | De-echo + taut beat | `heard of him ... trapped ... dragged him with hooks` → `caught wind of him ... snared ... with hooks they hauled him` |
| `19:5` | `OLV` | De-echo (ESV) | `waiting was in vain\nand her hope had perished` → `long wait had failed\nand her hope had vanished` |
| `19:6` | `OLV` | Verbatim refrain parity with `19:3` | `prowled among the lions\nand became a young lion...` → `strode back and forth among the lions;\na young lion he grew,\nand learned to rend prey—\nhumans he devoured!` |
| `19:7` | `OLV` | De-echo (ESV) + vivid verbs | `ravaged ... laid waste ... appalled\nat the sound of his roaring.` → `battered down ... turned their cities to rubble ... shuddered in dismay\nat the voice of his roar.` |
| `19:8` | `OLV` | De-echo + `19:4` pit echo | `arrayed themselves ... surrounding provinces ... spread their net ... trapped in their pit.` → `gathered round ... provinces on every side ... threw their net over him—in their pit he was caught.` |
| `19:9` | `OLV` | Haunting closing *qînāh* cadence | `locked him in strongholds, so that his roar would never again be heard` → `shut him in strongholds, so his voice would sound no more` |
| `19:10` | `OLV` | De-echo (ESV *fruitful and full of branches*) | `like a vine ... planted ... fruitful and full of branches was she\nbecause of abundant waters.` → `a vine ... set ... fruitful and thick with branches she stood,\nfed by abundant waters.` |
| `19:11` | `OLV` | De-echo + quote-safe plural possessive | `grew strong branches\nfit for the scepters of rulers;\nher stature towered up among the thick boughs` → `bore sturdy stems\nworthy as scepters for rulers;\nher stature rose high through the tangled canopy` |
| `19:12` | `OLV` | De-echo (ESV *dried up her fruit*) + keeps all 6 verbs | `uprooted ... hurled down ... dried up her fruit ... strong branch was snapped off and withered` → `torn up ... flung down to the earth ... parched her fruit ... sturdy stem snapped off and shriveled` |
| `19:13` | `OLV` | De-echo (ESV *dry and thirsty land*) + MT noun pair | `And now she is planted ... dry and thirsty land.` → `Now she stands set ... land of drought and thirst.` |
| `19:14` | `OLV` | De-echo (ESV *This is a lamentation*) + `19:1` inclusio | `gone out from her own branching rod ... This is a lamentation, and it has become a lamentation.` → `flared from her own branching stem ... This is a dirge—and a dirge it has become.` |

### `ch_20.json` — `26` edits (`22` `OLV`, `4` `ODV`)
| Verse | Tier | Focus | Key Change |
|---|---|---|---|
| `20:6` | `OLV` | De-echo (ESV *most glorious of all lands*) | `the most glorious of all lands` → `the crowning beauty of all lands` |
| `20:8` | `ODV` | Glossary `H1544` lock consistency | `detestable gods of Egypt` → `detestable idols of Egypt` |
| `20:9` | `OLV` | De-echo (ESV 30-word *sake of my name* run) | `acted for the sake of my name, so that it would not be profaned in the sight of the nations` → `acted for the sake of my own name, refusing to let it be profaned before the watching nations` |
| `20:11` | `OLV` | De-echo (ESV Lev 18:5 quote) | `by which the person who does them will live` → `through which a person who keeps them will live` |
| `20:12` | `OLV` | De-echo (ESV *Sabbaths, as a sign... sanctifies them*) | `Moreover ... so that they might know that I am Yahweh who sanctifies them.` → `Furthermore ... that they would know I am Yahweh who consecrates them.` |
| `20:13` | `OLV` | Refrain parity with `20:11` | `by which the person who does them will live` → `through which a person who keeps them will live` |
| `20:14` | `OLV` | Refrain parity with `20:9` | `acted for the sake of my name, so that it would not be profaned in the sight of the nations` → `acted for the sake of my own name, refusing to let it be profaned before the watching nations who had seen me bring them out.` |
| `20:15` | `OLV` | De-echo parity with `20:6` | `the most glorious of all lands` → `the crowning beauty of all lands` |
| `20:17` | `OLV` | De-echo + glossary `H3617` (`complete end`) | `did not make a complete end of them` → `did not bring them to a complete end` |
| `20:18` | `ODV` | Irony parity with `20:19` (`חֹק`/`מִשְׁפָּט`) | `ways of your parents, do not adopt their customs` → `decrees of your ancestors, do not follow their rules` |
| `20:21` | `OLV` | Refrain parity with `20:11, 13` | `by which the person who does them will live` → `through which a person who keeps them will live` |
| `20:22` | `OLV` | Refrain parity with `20:9, 14` | `withheld my hand and acted for the sake of my name...` → `drew back my hand and acted for the sake of my own name, refusing to let it be profaned before the watching nations who had seen me bring them out.` |
| `20:25` | `OLV` | De-echo (ESV/NIV *statutes that were not good*) | `Moreover, I also gave them statutes that were not good and ordinances by which they could not live;` → `Then I myself also gave them statutes—not good ones—and ordinances in which they could never live;` |
| `20:25` | `ODV` | De-echo (ESV/NIV) | `Moreover, I even handed them over to decrees that were not good and laws by which they could not live;` → `Beyond that, I even handed them over to decrees with no good in them—laws by which no one could live—` |
| `20:28` | `OLV` | De-echo (ESV *any high hill or any leafy tree*) + `עָבֹת` | `wherever they saw any high hill or any leafy tree` → `they saw every high hill and every thick-leafed tree` |
| `20:32` | `OLV` | De-echo & syntax tightening | `what you are saying:` → `you who keep saying:` |
| `20:33` | `OLV` | De-echo (ESV *mighty hand and an outstretched arm, and with wrath poured out*) | `with a mighty hand and an outstretched arm, and with wrath poured out, I will be king over you!` → `by a strong hand, a stretched-out arm, and outpoured fury, I will claim kingship over you!` |
| `20:34` | `OLV` | Refrain parity with `20:33` | `bring you out ... with a mighty hand and an outstretched arm and with wrath poured out;` → `lead you out ... across which you were scattered—by a strong hand, a stretched-out arm, and outpoured fury;` |
| `20:35` | `OLV` | De-echo (ESV *enter into judgment with you face to face*) | `bring you ... enter into judgment with you face to face.` → `lead you ... stand in judgment with you face to face.` |
| `20:36` | `OLV` | Refrain parity with `20:35` | `entered into judgment ... enter into judgment` → `stood in judgment ... stand in judgment` |
| `20:37` | `OLV` | De-echo (ESV *pass under the rod ... bond of the covenant*) | `make you pass under the rod, and I will bring you into the bond of the covenant;` → `have you pass beneath the rod and bring you under the covenant’s binding terms;` |
| `20:37` | `ODV` | MT fidelity (removes LXX-like `my` before `rod`!) | `under my shepherd’s staff` → `under a shepherd’s staff` |
| `20:40` | `OLV` | De-echo (ESV 40-word run) | `high mountain ... accept them ... require your contributions and the choicest of your gifts, along with all your sacred offerings.` → `lofty peak ... receive them with favor ... ask for your sacred contributions and the finest of your lifted offerings, together with every consecrated gift.` |
| `20:41` | `OLV` | De-echo (ESV 35-word run) + `vv. 9, 14, 22` echo | `As a pleasing aroma I will accept you ... manifest my holiness among you in the sight of the nations.` → `Like a soothing fragrance I will welcome you ... show myself holy before the watching nations.` |
| `20:43` | `OLV` | De-echo (ESV *remember your ways ... loathe yourselves for all the evils*) | `remember your ways and all your deeds by which you defiled yourselves, and you will loathe yourselves in your own sight for all the evils you have committed.` → `recall your past ways and every deed that defiled you, and in your own eyes you will loathe yourselves over every evil you have done.` |
| `20:44` | `OLV` | Refrain parity with `vv. 9, 14, 22` | `when I deal with you for the sake of my name, not according to your evil ways or your corrupt deeds` → `when I act toward you for the sake of my own name—not as your evil ways or corrupt practices deserve` |

*(Intentionally preserved: `20:39` `OLV` emphatic-oath reading documented explicitly in `exegetical_note`, and `OAV` hyper-literal `behold` markers matching `EZK 1–16`.)*

---

## 3. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `ch_17`: `auditor_model=''` | `vv=24 (poet=0, prose=24)` | `errs=[] warns=[]`
  - `ch_18`: `auditor_model=''` | `vv=32 (poet=0, prose=32)` | `errs=[] warns=[]`
  - `ch_19`: `auditor_model=''` | `vv=14 (poet=14, prose=0)` | `errs=[] warns=[]`
  - `ch_20`: `auditor_model=''` | `vv=44 (poet=0, prose=44)` | `errs=[] warns=[]`
- **`verify_major_prophets.py EZK` (filtered to `ch 17..20`):**
  - `[ERR] EZK 17: missing auditor_model`
  - `[ERR] EZK 18: missing auditor_model`
  - `[ERR] EZK 19: missing auditor_model`
  - `[ERR] EZK 20: missing auditor_model`
  - **`0` other errors, `0` warnings.**
- **Pass 2A fix check:** `18:7`, `18:13`, `19:12`, `20:28` verified verbatim intact (`5/5` substring assertions passed).
