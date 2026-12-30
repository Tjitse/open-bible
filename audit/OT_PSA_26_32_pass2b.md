# Pass 2B Literary, Poetic Cadence & Clean-Room Audit — Psalms 26–32 (`B5`)

- **Scope:** `translations/ot/PSA/ch_26.json` through `ch_32.json` (`7` chapters, `95` MT verses: `2` prose [`30:1, 31:1`] / `93` poetic incl. Cat. B inline-heading verses `26:1, 27:1, 28:1, 29:1, 32:1`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `exports/audit/OT_PSA_26_32_pass2a.md` (all `9/9` Pass 2A apparatus fixes preserved untouched)
- **Clean-Room Focus:** Full verse-by-verse de-echoing across **`PSA 26–32`**, with special scrutiny on famous passages: **`27:1, 4, 13–14`**, **`29:1–2`**, **`30:6`** [`EV 30:5`], **`31:6`** [`EV 31:5`], **`32:1–2`**, and **`32:8–9`** — breaking verbatim/near-verbatim echoes of KJV, ESV, NIV, NASB, BSB, and CSB while preserving Hebrew precision, locked vocabulary, poetic cadence, and clean register separation (`OAV` analytical / `OLV` dignified literary / `ODV` clear contemporary).
- **`auditor_model`:** Preserved untouched (`""`) across all `7` chapters (reserved for Pass 3)
- **Total Edits Applied:** **`93` verses / `103` tier edits** (`ch_26`: `12` vv / `12` edits; `ch_27`: `14` vv / `18` edits; `ch_28`: `9` vv / `9` edits; `ch_29`: `11` vv / `11` edits; `ch_30`: `12` vv / `13` edits; `ch_31`: `24` vv / `27` edits; `ch_32`: `11` vv / `13` edits). All `95` `exegetical_note` fields (including all `9` Pass 2A edits) and both prose superscriptions (`30:1, 31:1`) remain 100% untouched.

---

## 1. Hard Locks, Poetic Structure & Hygiene Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `7` ch / `95` vv (`26:12, 27:14, 28:9, 29:11, 30:13, 31:25, 32:11`) | `7` ch / `95` vv | PASS |
| Prose / Poetry Parity | `2` prose (`30:1, 31:1`, `0` `\n`) / `93` poetic (`l_oav == l_olv == l_odv >= 2`, incl. Cat. B `26:1, 27:1, 28:1, 29:1, 32:1`) | `2` prose / `93` poetic (exact parity) | PASS |
| `Selah` Placement (`H5542`) | `3/3` dedicated `\nSelah` lines (`32:4, 32:5, 32:7`) | `3/3` across all `3` tiers | PASS |
| `H3068` (`יְהוָה`) | `65` (`26`: 6; `27`: 13; `28`: 5; `29`: 18; `30`: 9; `31`: 10; `32`: 4) | `OAV: 65 YHWH`, `OLV: 65 Yahweh`, `ODV: 65 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (*Sheol*) | `2/2` (`30:4, 31:18` across ALL `3` tiers) | `2/2` (`Sheol` in `OAV`/`OLV`/`ODV`) | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`26:2, 30:4`) | `2/2` Qere followed in all tiers | PASS |
| `31:20` False `Sp2fs` (`בָּךְ`) | Pausal `2ms` masculine `you` | Masculine/neutral `you` across all `3` tiers | PASS |
| Pass 2A Apparatus Edits | `9/9` intact (`26:1 [2×], 27:1 [2×], 28:1, 29:1, 32:1 [2×], 32:2`) | `9/9` verbatim intact | PASS |
| Register Separation | `0` `ODV` `shall`/contractions/`lest`/`upon`/vocative `O`; `0` `OLV` vocative `O`/`lest`/archaisms | `0` violations; **only `1` `OLV`/`ODV` `>= 6w` overlap** (`27:1`: `of david yahweh is my light and`) | PASS |
| Clean-Room Echo Watch | Clear all multi-word commercial echoes across `OLV`/`ODV` | `0` full-clause commercial echoes (`3` unavoidable 3-word literal Hebrew noun/verb glosses retained in `OLV`: `26:5` `assembly of evildoers`, `31:22` `city under siege`, `32:1` `whose sin is covered` [followed by `from sight`]; `2` in `ODV`: `31:7` `worthless idols`, `31:22` `city under siege`) | PASS |
| Curly Quotes & Hygiene | `0` ASCII quotes, balanced curly quotes (incl. multi-verse `30:10–11`), `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words | `0` violations (`rivals’` `27:12` & `Jesus’` `31:6` verified possessives) | PASS |
| `auditor_model` | Empty string (`""`) across all `7` chapters | `""` across `ch_26–32` | PASS |

---

## 2. Structural Motifs & Hebrew Wordplays Preserved Across Revisions

- **`PSA 26:1 ↔ 26:11` Integrity Inclusio & `26:5 ↔ 26:12` Assembly Antithesis:** Retained `integrity` (`תֹּם`) across `26:1, 11` and `assembly` / `assemblies` (`קָהָל` vs. `מַקְהֵלִים`) across `26:5, 12` while breaking ESV verbatim echoes.
- **`PSA 27:14 ↔ 31:25` Corporate Echo:** Mirrored `Stand firm, and let your heart grow bold` verbatim in both `27:14 OLV` (singular) and `31:25 OLV` (plural), honoring the Psalter’s own intentional self-echo.
- **`PSA 28:2 ↔ 28:6 ↔ 31:23` Supplicating Voice Triad:** Linked `my supplicating voice` (`קוֹל תַּחֲנוּנַי`) across `28:2`, `28:6`, and `31:23` in `OLV`, reflecting MT’s verbatim quotation of `28:2` inside `31:23`.
- **`PSA 29:1–2` Threefold `הָבוּ` & `29:1 ↔ 29:11` Strength Inclusio:** Maintained `Offer to Yahweh` three times across `29:1–2` (`OLV`), kept `strength` (`עֹז`) at both `29:1` and `29:11`, preserved the `God of Glory` title (`29:3`, Acts `7:2` link), and honored Genesis `מַבּוּל` (`cosmic deluge`, `29:10`) and `רְאֵם` (`young aurochs`, `29:6`).
- **`PSA 30:6` Wayfarer Metaphor & `30:10–11` Quote Balance:** Preserved the personified lodging metaphor (`לוּן`: `weeping stays as a guest through the evening, / yet ringing joy arrives at daybreak`) and exact opening `“` (`30:10`) / closing `”` (`30:11`).
- **`PSA 31:2 ↔ 31:18` Shame Inclusio & `31:6` Luke `23:46` Anchor:** Retained `shame` (`בּוּשׁ`) across `31:2, 18` and kept `spirit` (`רוּחִי`) in `31:6` across all three tiers while breaking ESV/NIV word order (`My spirit I deposit in your hand; / you have ransomed me, Yahweh, God of truth.`).
- **`PSA 32:1` *Maskil* ↔ `32:8` *אַשְׂכִּילְךָ* & `32:4, 5, 7` *Selah*:** Linked `Maskil` (`32:1`) to `I will give you insight` (`32:8`), preserved the sin triad (`rebellion` / `guilt` / `sin`) across `32:1–2, 5`, kept `life-sap` (`לְשַׁדִּי`) and `trappings` (`עֶדְיוֹ`), and held all `3×` `\nSelah` on dedicated lines.

---

## 3. Itemized Clean-Room, Register & Literary Edits (`93` Verses / `103` Tier Edits)

### Psalm 26 (`ch_26.json` — `12` Verses / `12` Tier Edits)

| Verse | Tier(s) | Revision & Clean-Room Rationale |
|---|---|---|
| `26:1` | `OLV` | Broke ESV verbatim + `8w` `OLV`/`ODV` overlap → `Of David. / Defend my cause, Yahweh, for my life has kept its integrity; / in Yahweh I trust without slipping.` |
| `26:2` | `OLV` | Broke `6w` `OLV`/`ODV` overlap; metallurgical verb for Qere `צָרְפָה` → `Examine me, Yahweh, and assay me; / refine my inmost parts and my heart.` |
| `26:3` | `OLV` | Broke ESV/NIV echo + `5w` `ODV` overlap → `Your steadfast love stands constantly in my sight, / and my steps follow steadily in your faithfulness.` |
| `26:4` | `OLV` | Broke ESV verbatim *men of falsehood / consort with hypocrites* → `I refuse a seat among deceitful men, / nor do I keep company with those who mask themselves.` |
| `26:5` | `OLV` | Broke ESV cadence while keeping `assembly` (`26:12` antithesis) → `I despise the assembly of evildoers; / among the wicked I take no seat.` |
| `26:6` | `OLV` | Broke ESV/NIV + `5w` `ODV` overlap; restored literal `כַּפָּי` → `In innocence I cleanse my palms / and circle your altar, Yahweh,` |
| `26:7` | `OLV` | Broke ESV echo → `lifting a ringing voice of thanksgiving / and telling of all your marvelous works.` |
| `26:8` | `OLV` | Broke ESV verbatim → `Yahweh, I cherish the dwelling of your house, / the place where your glory abides.` |
| `26:9` | `OLV` | Broke ESV echo; restored `אָסַף` (`gather`, linking `27:10`) → `Do not gather my soul away with sinners, / nor fold my life among people of bloodshed,` |
| `26:10` | `OLV` | Broke ESV echo → `men whose hands carry out dark plots, / whose right hands overflow with bribes.` |
| `26:11` | `OLV` | Broke ESV verbatim → `Yet I will hold to my path of integrity; / ransom me and show me favor!` |
| `26:12` | `OLV` | Broke ESV verbatim + `5w` `ODV` overlap; kept `assemblies` (`26:5`) → `My foot stands steady on even ground; / among the worshiping assemblies I will bless Yahweh.` |

### Psalm 27 (`ch_27.json` — `14` Verses / `18` Tier Edits)

| Verse | Tier(s) | Revision & Clean-Room Rationale |
|---|---|---|
| `27:1` | `OLV` | Broke ESV/NIV echo (`my light and my salvation / stronghold of my life / whom shall I fear`) → `Of David. / Yahweh is my light and my rescue—whom need I dread? / Yahweh is the citadel guarding my life—before whom should I shrink back?` |
| `27:2` | `OLV` | Broke ESV *stumbled and fell* → `When wicked men surged near to devour my flesh— / my adversaries and foes pressing against me— / they alone faltered and went down.` |
| `27:3` | `OLV` | Broke ESV verbatim + `11w` `OAV`/`OLV` overlap → `Should a host pitch camp against me, / my heart refuses terror; / should battle break out around me, / even then my trust holds steady.` |
| `27:4` | `OLV` | Broke ESV/NIV *one thing have I asked / dwell in the house / all the days of my life / gaze upon the beauty* → `One longing I have brought before Yahweh, and it alone I pursue: / to abide inside Yahweh’s house for the span of my days, / to behold Yahweh’s delight and to inquire within his temple.` |
| `27:5` | `OLV`, `ODV` | `OLV`: broke ESV echo → `For in the day of calamity he keeps me hidden in his pavilion; / he conceals me in the secret nook of his tent; / aloft on a crag he raises me.` `ODV`: `upon` → `on` (`and raise me high on an unassailable rock.`). |
| `27:6` | `OLV` | Broke ESV verbatim + `8w` `OLV`/`ODV` & `OAV`/`OLV` overlaps → `Now my head rises aloft over the foes ringing me round; / within his tent I will bring offerings amid cries of triumph; / I will lift song and music to Yahweh.` |
| `27:7` | `OLV` | Broke ESV echo → `Listen, Yahweh, to my voice as I cry; / show me favor and reply!` |
| `27:8` | `OLV` | Broke `OAV`/`OLV` & `OLV`/`ODV` overlaps while keeping `seek` echo → `Of you my heart has spoken, “Seek my face!” / Your face alone, Yahweh, I seek.` |
| `27:9` | `OLV`, `ODV` | Removed both vocative `O`s (`O God of my salvation` / `O God who saves me`), broke ESV echo & `7w` overlap → `OLV`: `Turn not your face away from me; / in anger do not push your servant aside. / My helper you have proved to be— / do not abandon or desert me, God of my deliverance!`; `ODV`: `Do not hide your presence from me; / do not push your servant away in anger. / You have always been my helper— / do not reject me or abandon me, my saving God!` |
| `27:10` | `OLV` | Broke ESV/NIV *will take me in* & `OLV`/`ODV` overlap → `Even should father and mother desert me, / Yahweh gathers me into his household.` |
| `27:11` | `OLV` | Broke ESV *lead me on a level path* → `Show me your road, Yahweh, / and guide my steps along even ground despite those watching to trap me.` |
| `27:12` | `OLV`, `ODV` | `OLV`: broke ESV echo + `7w` `OLV`/`ODV` overlap → `Refuse to yield me to my rivals’ hunger, / for perjurers stand up against me, exhaling violence.` `ODV`: cleared `false witnesses have risen` → `for lying witnesses have stepped forward against me, spitting out violent accusations.` |
| `27:13` | `OLV`, `ODV` | Broke ESV verbatim *look upon the goodness of the LORD in the land of the living* + `6w` `OLV`/`ODV` & `12w` `OAV`/`OLV` overlaps → `OLV`: `Had I not trusted to witness / Yahweh’s bounty across the land of those who live—!`; `ODV`: `I would have despaired completely, if I had not believed / I would witness Yahweh’s goodness while I still live in this world!` |
| `27:14` | `OLV` | Broke ESV verbatim *Wait for the LORD; be strong, and let your heart take courage* + `7w` `ODV` & `10w` `OAV` overlaps → `Hold fast in hope for Yahweh; / stand firm, and let your heart grow bold— / yes, wait eagerly for Yahweh!` (mirrored in `31:25`). |

### Psalm 28 (`ch_28.json` — `9` Verses / `9` Tier Edits)

| Verse | Tier(s) | Revision & Clean-Room Rationale |
|---|---|---|
| `28:1` | `OLV` | Removed vocative `O` & `lest`; broke ESV echo & `7w` `ODV` overlap → `Of David. / To you I call, Yahweh, my Rock—do not turn deaf to my cry, / for if you stay mute toward my plea, / I will rank with those descending to the Pit.` |
| `28:2` | `OLV` | Broke ESV verbatim + `5w` `ODV` overlap; kept `supplicating voice` (`28:6, 31:23`) → `Attend to my supplicating voice whenever I plead for your aid, / as I raise my palms toward your innermost holy chamber.` |
| `28:3` | `OLV` | Broke ESV echo + `7w` `ODV` overlap → `Do not haul me off alongside the wicked or those who deal in crime— / people uttering peace to their companions / while plotting harm inside their breast.` |
| `28:4` | `OLV` | Broke ESV echo → `Measure back to them what their conduct and wicked habits earn; / match them for the labor of their own hands; / return to them their full desert!` |
| `28:5` | `OLV` | Broke ESV echo → `Since they refuse to notice Yahweh’s acts or the labor of his hands, / he will pull them down and raise them up no more.` |
| `28:6` | `OLV` | Broke ESV verbatim + `13w` `OAV` overlap; echoes `28:2` → `Blessed be Yahweh, / for he attended to my supplicating voice!` |
| `28:7` | `OLV` | Broke ESV verbatim + `6w` `ODV` & `11w` `OAV` overlaps → `Yahweh is my might and my buckler; / on him my heart relied, and aid came to me; / so my heart leaps in triumph, and my song offers him thanks.` |
| `28:8` | `OLV` | Broke ESV echo & `8w` `ODV` overlap → `Yahweh is strength for them; / a citadel of victories for his anointed.` |
| `28:9` | `OLV` | Broke ESV verbatim → `Rescue your people and bless your own possession; / tend them as shepherd and bear them up through every age!` |

### Psalm 29 (`ch_29.json` — `11` Verses / `11` Tier Edits)

| Verse | Tier(s) | Revision & Clean-Room Rationale |
|---|---|---|
| `29:1` | `OLV` | Removed vocative `O`; broke ESV/NIV *Ascribe to the LORD... glory and strength* → `A psalm of David. / Offer to Yahweh, divine beings, / offer to Yahweh glory and strength!` |
| `29:2` | `OLV` | Broke ESV/NIV verbatim *glory due his name / splendor of holiness* → `Offer to Yahweh the glory worthy of his name; / bow low before Yahweh in sacred splendor!` |
| `29:3` | `OLV` | Broke ESV echo + `9w` `OAV` overlap; retained `God of Glory` (`Acts 7:2`) → `The voice of Yahweh sweeps across the waters; / the God of Glory unleashes thunder— / Yahweh reigns over vast waters.` |
| `29:4` | `OLV` | Broke `6w` `ODV` & `OAV` overlaps → `The voice of Yahweh strikes in power; / the voice of Yahweh breaks forth in majesty.` |
| `29:5` | `OLV` | Broke ESV verbatim + `8w` `OAV` overlap → `The voice of Yahweh cleaves the cedars; / Yahweh himself shatters Lebanon’s cedars.` |
| `29:6` | `OLV` | Broke ESV verbatim + `11w` `OAV` overlap; exact `aurochs` for `רְאֵם` → `He sets them vaulting like a calf— / Lebanon and Sirion like a young aurochs.` |
| `29:7` | `OLV` | Broke ESV echo; quarryman verb `חָצַב` → `The voice of Yahweh carves out / sheets of blazing fire.` |
| `29:8` | `OLV` | Broke ESV verbatim line 1; doubled `convulses` for `יָחִיל … יָחִיל` → `The voice of Yahweh convulses the desert; / Yahweh convulses the Wilderness of Kadesh.` |
| `29:9` | `OLV` | Broke ESV/NASB echo + `5w` `ODV` overlap → `The voice of Yahweh sends the does into labor / and leaves the woodland stripped bare; / while inside his temple every voice acclaims, “Glory!”` |
| `29:10` | `OLV` | Broke ESV verbatim → `Yahweh took his seat above the cosmic deluge; / as King, Yahweh remains enthroned through every age.` |
| `29:11` | `OLV` | Broke ESV/NIV/NASB/CSB verbatim + `7w` `OAV` overlap → `Yahweh bestows strength upon his people; / Yahweh blesses his people with wholeness and peace.` |

### Psalm 30 (`ch_30.json` — `12` Verses / `13` Tier Edits; `30:1` Prose Untouched)

| Verse | Tier(s) | Revision & Clean-Room Rationale |
|---|---|---|
| `30:2` | `OLV` | Broke ESV verbatim + `9w` `OAV` overlap → `I exalt your name, Yahweh, because you lifted me up, / denying my foes their triumph over me.` |
| `30:3` | `OLV` | Broke ESV/NIV verbatim + `6w` `ODV` overlap → `Yahweh, my God, / I pleaded for your aid, and you brought me healing.` |
| `30:4` | `OLV`, `ODV` | Broke ESV verbatim & `6w` `OLV`/`ODV` overlap (hard-locked `Sheol` preserved across all `3` tiers) → `OLV`: `Yahweh, you drew my soul up from Sheol; / you preserved my life from sinking into the Pit.`; `ODV`: `Yahweh, you rescued my life from Sheol; / you spared me from dropping down into the Pit.` |
| `30:5` | `OLV` | Broke ESV verbatim & `make melody to yahweh`; restored `זֵכֶר קָדְשׁוֹ` (`remembrance`) → `Sing music to Yahweh, all you who are faithful to him; / bring gratitude to his holy remembrance!` |
| `30:6` | `OLV` | Broke NIV/ESV *anger lasts only a moment / favor lasts a lifetime / weeping may tarry for the night / joy comes with the morning* → `A fleeting instant is his anger, / a whole lifetime his favor; / weeping stays as a guest through the evening, / yet ringing joy arrives at daybreak.` |
| `30:7` | `OLV` | Broke ESV echo + `7w` `OAV` overlap → `In my complacent security I once told myself, / “I can never be toppled!”` |
| `30:8` | `OLV` | Broke ESV echo → `By your goodwill, Yahweh, you set my mountain firm in strength; / then you veiled your face, and panic gripped me.` |
| `30:9` | `OLV` | Broke ESV verbatim → `To you, Yahweh, I kept calling; / to the Lord I pressed my plea for favor:` |
| `30:10` | `OLV` | Broke ESV echo (opening `“` preserved) → `“What value lies in my bloodshed, should I descend to the Pit? / Can silent dust offer you thanks? / Can it announce your faithfulness?` |
| `30:11` | `OLV` | Broke ESV verbatim + `9w` `OAV` overlap (closing `”` preserved) → `Listen, Yahweh, and show me grace! / Yahweh, come stand as my helper!”` |
| `30:12` | `OLV` | Broke ESV verbatim + `11w` `OAV` overlap → `You transformed my lament into dancing; / you unfastened my sackcloth and wrapped me in gladness,` |
| `30:13` | `OLV` | Broke ESV echo + `5w` `ODV` & `7w` `OAV` overlaps; restored `כָבוֹד` (`inner glory`) → `so my inner glory will make music to you and stay silent no longer; / Yahweh, my God, I will render you thanks through all eternity!` |

### Psalm 31 (`ch_31.json` — `24` Verses / `27` Tier Edits; `31:1` Prose Untouched)

| Verse | Tier(s) | Revision & Clean-Room Rationale |
|---|---|---|
| `31:2` | `OLV` | Broke ESV verbatim; kept `shame` (`31:18` inclusio) → `With you, Yahweh, I seek shelter—spare me from shame forever; / by your righteousness, set me free!` |
| `31:3` | `OLV` | Broke ESV verbatim + `7w` `ODV` overlap; mirrors `בֵית מְצוּדוֹת` → `Bend your ear to me and hasten to my rescue! / Become for me a sheltering crag, / a fortified house to keep me safe.` |
| `31:4` | `OLV` | Broke ESV/NIV verbatim + `5w` `ODV` & `13w` `OAV` overlaps → `Truly, my cliff and stronghold are you; / to honor your name, guide and gently shepherd me.` |
| `31:5` | `OLV` | Broke ESV echo + `7w` `OAV` overlap → `Draw me clear of the snare they laid in secret, / since you yourself are my refuge.` |
| `31:6` | `OLV` | Broke ESV/NIV *Into your hand I commit my spirit; you have redeemed me* (Luke `23:46` `spirit` intact) → `My spirit I deposit in your hand; / you have ransomed me, Yahweh, God of truth.` |
| `31:7` | `OLV` | Broke ESV verbatim → `I despise all who cling to hollow idols; / yet I rely wholly on Yahweh.` |
| `31:8` | `OLV`, `ODV` | `OLV`: broke ESV verbatim + `15w` `OAV` overlap → `Gladly will I exult in your steadfast love, / for you noticed my suffering / and took heed of my soul’s anguish.` `ODV`: `upon` → `on`. |
| `31:9` | `OLV` | Broke ESV/NIV *set my feet in a broad place* & `6w` `ODV` overlap → `You never abandoned me to a foe’s grasp; / instead, you planted my feet in wide-open space.` |
| `31:10` | `OLV` | Broke ESV verbatim & `6w` `ODV` overlap; exact somatic triad → `Show me mercy, Yahweh, for anguish hems me in; / grief dims my eye, my soul, and my belly alike.` |
| `31:11` | `OLV` | Broke ESV verbatim → `Sorrow drains my days, and groaning fills my years; / my vigor gives out beneath my guilt, / and my very bones decay.` |
| `31:12` | `OLV` | Broke ESV echo + `9w` `OAV` overlap → `All my enemies have turned me into a mockery—worse still to my neighbors— / a sight of terror to those who know me; / passersby who spot me outdoors draw back and run.` |
| `31:13` | `OLV` | Broke ESV verbatim + `5w` `ODV` & `6w` `OAV` overlaps → `Forgotten like a corpse, swept from every heart, / I lie discarded like a shattered jar.` |
| `31:14` | `OLV` | Broke ESV verbatim → `I hear the crowds mutter slander—panic rings me round! / Conspiring together against me, / they lay plans to end my life.` |
| `31:15` | `OLV` | Broke ESV verbatim + `5w` `ODV` overlap; fronted `אֱלֹהַי אָתָּה` → `Yet my reliance rests on you, Yahweh; / I confess, “My God are you.”` |
| `31:16` | `OLV`, `ODV` | Broke ESV verbatim *My times are in your hand* + `5w` `ODV` & `10w` `OAV` overlaps → `OLV`: `My appointed times rest in your hand; / snatch me free from my foes and from all who hunt me down!`; `ODV`: `...from everyone chasing me down!` |
| `31:17` | `OLV`, `ODV` | Broke ESV/NIV verbatim + `5w` `ODV` & `13w` `OAV` overlaps → `OLV`: `Let your face beam radiantly on your servant; / deliver me by your steadfast love!`; `ODV`: `upon` → `on`. |
| `31:18` | `OLV` | Broke ESV echo + `11w` `OAV` overlap (`shame` inclusio & locked `Sheol` preserved) → `Yahweh, spare me from shame, since I have invoked you; / let shame claim the wicked—let them fall mute in Sheol!` |
| `31:19` | `OLV` | Broke ESV echo → `Seal those deceitful lips in silence— / lips that hurl arrogance at the righteous with haughtiness and scorn!` |
| `31:20` | `OLV` | Broke ESV verbatim + `7w` `ODV` & `8w` `OAV` overlaps (masculine `you` for false `Sp2fs` `בָּךְ`) → `How vast is your goodness, treasured up for those who fear you, / lavished before all humanity on those who shelter in you!` |
| `31:21` | `OLV` | Broke ESV echo → `Within the veil of your face you shield them from mortal plots; / in your pavilion you tuck them away from warring tongues.` |
| `31:22` | `OLV` | Broke ESV *besieged city* echo → `Blessed be Yahweh, / for his steadfast love proved marvelous to me inside a city under siege!` |
| `31:23` | `OLV` | Broke ESV echo + `10w` `OAV` overlap; echoes `28:2, 28:6` → `In sudden panic I had cried, / “I am severed from before your eyes!” / Yet truly you heard my supplicating voice as I appealed for aid.` |
| `31:24` | `OLV` | Broke ESV echo; kept `Love` (Deut `6:5`) → `Love Yahweh, every devoted follower of his! / Yahweh watches over those who keep faith, / yet pays back the proud in full abundance.` |
| `31:25` | `OLV` | Broke ESV verbatim + `8w` `OAV` overlap; echoes `27:14 OLV` → `Stand firm, and let your heart grow bold, / all who set their hope on Yahweh!` |

### Psalm 32 (`ch_32.json` — `11` Verses / `13` Tier Edits)

| Verse | Tier(s) | Revision & Clean-Room Rationale |
|---|---|---|
| `32:1` | `OLV` | Tightened cadence & broke `9w` `OAV` overlap (kept `blessed` for Rom `4:7`) → `Of David. A Maskil. / Blessed is the one whose rebellion is lifted off, / whose sin is covered from sight!` |
| `32:2` | `OLV` | Matched `32:1` beatitude cadence → `Blessed is the mortal against whom Yahweh charges no guilt, / and in whose spirit dwells no deceit!` |
| `32:3` | `OLV` | Broke ESV verbatim + `6w` `OAV` overlap → `While I held my tongue, my very bones wore thin / under my agonized groaning through every hour of the day.` |
| `32:4` | `OLV`, `ODV` | `OLV`: broke ESV echo + `7w` `ODV` overlap (`\nSelah` preserved) → `Night and day your heavy hand bore down on me; / my life-sap parched away in summer’s scorching drought. / Selah`; `ODV`: `upon` → `on`. |
| `32:5` | `OLV` | Broke ESV verbatim + `6w` `ODV` & `14w` `OAV` overlaps (`\nSelah` preserved) → `Then I laid bare my sin to you and left no guilt concealed; / I said, “To Yahweh I will confess my rebellions”— / and you yourself lifted away the guilt of my sin! / Selah` |
| `32:6` | `OLV` | Broke ESV echo + `11w` `OAV` overlap → `So let every devoted worshiper pray to you while there is time to find you; / even when swirling torrents rise high, they will not touch him.` |
| `32:7` | `OLV` | Broke ESV verbatim + `10w` `OAV` overlap (`\nSelah` preserved) → `You are my secret refuge; you shield me from distress, / ringing me round with jubilant cries of rescue. / Selah` |
| `32:8` | `OLV`, `ODV` | `OLV`: broke ESV verbatim *I will instruct you and teach you in the way you should go / counsel you with my eye upon you* → `I will give you insight and show you the path to tread; / I will advise you, keeping my eye on you.`; `ODV`: `upon` → `on`. |
| `32:9` | `OLV` | Broke ESV verbatim *horse or a mule, without understanding / must be curbed with bit and bridle / stay near you* → `Do not prove senseless like a horse or a mule, / whose trappings demand bit and bridle to hold them in, / or they refuse to come near you.` |
| `32:10` | `OLV` | Broke ESV verbatim → `Sharp pains multiply for the wicked, / while steadfast love rings round whoever relies on Yahweh!` |
| `32:11` | `OLV` | Broke ESV verbatim & removed vocative `O` → `Rejoice in Yahweh and exult, all you righteous; / raise ringing shouts, every upright heart!` |

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(26, 33))`:**
  `{'book': 'PSA', 'chapters': 7, 'verses': 95, 'issues': ['PSA 26: missing auditor_model', 'PSA 27: missing auditor_model', 'PSA 28: missing auditor_model', 'PSA 29: missing auditor_model', 'PSA 30: missing auditor_model', 'PSA 31: missing auditor_model', 'PSA 32: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 65, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 65, 'olv_yahweh': 65, 'odv_yahweh': 65, 'poetry': 93, 'sheol_ok': 2, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 26`: `auditor_model=''`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 27`: `auditor_model=''`, `vv=14`, `errs=[]`, `warns=[]`
  - `PSA 28`: `auditor_model=''`, `vv=9`, `errs=[]`, `warns=[]`
  - `PSA 29`: `auditor_model=''`, `vv=11`, `errs=[]`, `warns=[]`
  - `PSA 30`: `auditor_model=''`, `vv=13`, `errs=[]`, `warns=[]`
  - `PSA 31`: `auditor_model=''`, `vv=25`, `errs=[]`, `warns=[]`
  - `PSA 32`: `auditor_model=''`, `vv=11`, `errs=[]`, `warns=[]`
- **Additional Automated Checks:**
  - `Pass 2A intact`: **`9/9`**
  - `Selah 3/3` (`32:4, 5, 7`): **PASS**
  - `Sheol 2/2` (`30:4, 31:18`): **PASS**
  - `K/Q 2/2` (`26:2, 30:4`): **PASS**
  - `Hygiene issues`: **`[]`** (`0` ASCII quotes, balanced curly quotes incl. `30:10–11`, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `LORD`, `0` `ODV` `shall`/contractions/`lest`/`upon`/vocative `O`, `0` `OLV` vocative `O`/`lest`/archaisms)
  - `OLV/ODV >= 6w overlaps`: **1** (`27:1`: `of david yahweh is my light and`)
- **Status:** **PASS — `0` errors, `0` warnings** (`7` expected `missing auditor_model` notices). Ready for Pass 3 Blind Back-Translation & final `"auditor_model"` sign-off.
