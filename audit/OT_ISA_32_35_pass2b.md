# Pass 2B Literary / Clean-Room Audit — Isaiah (`ISA`) 32–35

**Scope:** `ISA 32:1–35:10` (`4` chapters, `71` verses, `824` WLC/OSHB tokens)
**Role:** Pass 2B Literary / Clean-Room Auditor (`auditor_model` intentionally left `""` for Pass 3)
**Prior Audit Preserved:** `exports/audit/OT_ISA_32_35_pass2a.md` — **all `9/9` Pass 2A fixes verified verbatim** post-edit.
**Edits Applied:** `67` verses updated (`69` field edits total: `67` `literary` + `2` `dynamic` [`32:10`, `35:3`]):
- `ch_32.json`: `19` vv (`19` `OLV` + `1` `ODV` [`32:10`])
- `ch_33.json`: `21` vv (`21` `OLV`)
- `ch_34.json`: `17` vv (`17` `OLV`)
- `ch_35.json`: `10` vv (`10` `OLV` + `1` `ODV` [`35:3`])

---

## 1. Hard Locks, Hygiene & Pass 2A Preservation Matrix

| Check | Target / Ground Truth | Verified Post-Edit | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `4` ch / `71` vv / `824` tok (`32`: `20`/`203`, `33`: `24`/`275`, `34`: `17`/`220`, `35`: `10`/`126`) | Exact match | PASS |
| Poetic Formatting & `\n` Parity | `71/71` `is_poetry: true`, `>= 2` lines, exact `\n` parity across `OAV`/`OLV`/`ODV` | `71/71` exact | PASS |
| Poetic Word-Ratio Bounds | `[0.85, 4.20]` across all `213` verse-tier pairs | Min `1.17` (`35:3` `OAV`), Max `3.75` (`34:3` `ODV`) | PASS |
| `H3068` (`יְהוָה`) | `16×` (`32`: `1`, `33`: `8`, `34`: `5`, `35`: `2`) | `16/16/16` (`YHWH` / `Yahweh` / `Yahweh`), `0` `LORD` | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`32:7`, `32:15`) | `2/2` preserved (primary text follows *Qere*; notes untouched) | PASS |
| Curly Quotes & ASCII Hygiene | `0` ASCII quotes, balanced curly quotes (`33:10–12` multi-verse speech) | `0` ASCII quotes; `12/12` chapter×tier streams balanced | PASS |
| `OLV`/`ODV` Register Locks | `0` `behold`, `0` `shall`, `0` archaicisms, `0` contractions, `0` `[...]` | `0` violations across all `142` `OLV`/`ODV` entries | PASS |
| Cleanliness | `0` doubled words, `0` stray `*`/`_`, `0` ASCII `->`, `0` meta-language | `0` violations across all fields (incl. `exegetical_note`) | PASS |
| `auditor_model` | `""` across all 4 chapters (reserved for Pass 3) | `""` on `ch_32..35` | PASS |

### Pass 2A Fixes Verified Verbatim (`9/9`)

| Ref | Field | Verified Substring | Status |
|---|---|---|---|
| `ISA 32:2` | `exegetical_note` | `ἐν Σειὼν` | PRESERVED |
| `ISA 32:5` | `exegetical_note` | `distinct from noun שׁוֹעַ ‘cry for help’ under שָׁוַע at 22:5` | PRESERVED |
| `ISA 33:1` | `exegetical_note` | `pointed feminine singular in MT` (`HR/Sp2fs`) | PRESERVED |
| `ISA 33:5` | `exegetical_note` | `ἅγιος ὁ θεὸς` | PRESERVED |
| `ISA 33:21` | `exegetical_note` | `H590 + H7885, ‘rowing / oars’, recurring only in Ketiv שיט at 28:15 [Qere שׁוֹט]` | PRESERVED |
| `ISA 34:6` | `exegetical_note` | `כַּר II H3733` | PRESERVED |
| `ISA 34:7` | `exegetical_note` | `οἱ ἁδροὶ` | PRESERVED |
| `ISA 34:14` | `exegetical_note` | `εὑρόντες αὑτοῖς ἀνάπαυσιν·` | PRESERVED |
| `ISA 34:17` | `dynamic` | `He himself has cast the lot for these wild creatures,\nand his hand has measured out their allotted territory with the line;` | PRESERVED |

---

## 2. Clean-Room De-Echoing Summary (Key Famous Passages)

- **`32:1–2` (Righteous King & Desert Shelter):** Removed verbatim ESV/NIV/BSB echoes (`a king will reign in righteousness / princes will rule`, `Each one will be like a shelter from the wind`, `like streams of water in a dry place`). Rebuilt `32:1` `OLV` around MT’s topicalizing `לְ` (`Look, in righteousness a king will reign; / as for princes, with justice they will govern.`) and `32:2` `OLV` around vivid Hebrew lexemes (`hiding place from the wind`, `cover against the downpour`, `channels of water across parched ground`, `shade of a heavy crag in a weary land`).
- **`32:15–18` (Spirit Poured Out & Peace):** Broke ESV/NIV/NASB/KJV echoes (`until the Spirit is poured out upon us from on high`, `Then justice will dwell in the wilderness`, `The work of righteousness will be peace`, `My people will dwell in a peaceful habitation`). Preserved lexical locks (`righteousness`, `peace`, `fertile orchard`, `undisturbed`) with crisp original cadence (`haven of peace`, `secure homes`, `undisturbed places of rest`).
- **`33:2` (Morning Prayer):** Broke NIV/BSB echo (`Be their strength every morning, / and our salvation in the time of distress.`) while restoring literal MT `זְרֹעָם` (`Be their arm at every morning’s break, / our salvation in the day of distress.`).
- **`33:14–17` (Consuming Fire & King in Beauty):** Removed ESV verbatim matches (`Who among us can dwell with`, `shuts his eyes from looking upon evil`, `water will be sure`, `king in his beauty ... land that stretches far`). Kept exact `consuming fire` and `everlasting burnings` in `33:14` while switching to `abide` (capturing `גּוּר`), and rendered `33:17` as `a king arrayed in beauty; / they will gaze across a land of wide horizons.` (avoiding `behold` in `OLV`).
- **`33:20–24` (Zion Tent, Waterway & Forgiveness):** Broke ESV/NIV matches (`city of our appointed festivals`, `galley with oars ... stately ship`, `Your rigging hangs loose`, `No inhabitant will say, “I am sick”`). Preserved double `אַדִּיר` in `33:21` (`Majestic One` / `majestic vessel`) and Hebrew `נְשֻׂא עָוֺן` in `33:24` (`have their iniquity lifted away`).
- **`33:22` (Triple Confession):** Retained the irreducible biblical cadence (`For Yahweh is our judge, / Yahweh is our lawgiver, / Yahweh is our king; / he himself will save us.`).
- **`34:4` (Cosmic Scroll):** Broke ESV/NIV echoes with `All the heavenly host will rot away, / and the heavens will furl up like a scroll; / the entire array will droop and drop, / like a dead leaf from a vine, like a dried fig from a fig tree.`
- **`34:6–17` (Bozrah Sacrifice & Primordial Chaos):** Cleared heavy ESV/NIV echoes across `34:6–17`, including `34:6` (`steeped in blood, swollen with fatness`, `he-goats`, `rams’ kidneys`), `34:9` (`wadis`, `flaming pitch`), `34:10` (`die down`, `climb upward`, `endless ages`), `34:11` (`line of formlessness`, `plumb stones of void`), `34:13` (`lair for jackals` paired intertextually with `35:7` `lair`, `courtyard for ostriches`), and `34:17` `OLV` (`thrown the lot`, `parceled it out by the cord`, inclusio `generation after generation` echoing `34:10`).
- **`35:1–10` (Desert Bloom & Highway of Holiness):** Thoroughly de-echoed all 10 verses from ESV/NIV/BSB/KJV while preserving iconic Isaiah majesty (`flower like the crocus`, `gaze on the glory of Yahweh`, `Fortify the slackened hands`, `blind eyes will be opened, / and deaf ears will be unsealed`, `bound like a stag`, `scorching mirage`, `Way of Holiness`, `even fools will not wander off`, `overtake gladness and joy, / and grief and sighing will take flight`). Also avoided `behold` in `OLV` (`33:17`, `33:20`, `35:2`).

---

## 3. Itemized Edits Log

### `ch_32.json` (`19` vv edited)
- **`32:1` `OLV`:** Refreshed to topicalized `Look, in righteousness a king will reign; / as for princes, with justice they will govern.`
- **`32:2` `OLV`:** Refreshed to `Each man will be a hiding place from the wind, / a cover against the downpour, / like channels of water across parched ground, / like the shade of a heavy crag in a weary land.`
- **`32:3` `OLV`:** De-echoed NIV → `Then the eyes of the seeing will not be blinded, / and the ears of the hearing will pay heed.`
- **`32:5` `OLV`:** De-echoed NIV → `Never again will a fool be named noble, / nor the scoundrel be praised as honorable.`
- **`32:6` `OLV`:** Tightened line 5 to `to leave the hungry soul empty` (echoing `נֶפֶשׁ`).
- **`32:7` `OLV`:** De-echoed ESV and restored `כֵּלָיו` weapon pun → `The scoundrel’s weapons are evil; / he counsels corrupt plots / to destroy the afflicted with deceitful speech, / even when the needy speaks a just cause.`
- **`32:8` `OLV`:** De-echoed ESV/NIV → `Yet the noble person counsels noble acts, / and on noble acts he will stand firm.`
- **`32:9` `OLV`:** De-echoed ESV and matched MT vocative-first order → `You women at ease, rise up and hear my voice; / you carefree daughters, listen closely to my speech!`
- **`32:10` `OLV` / `ODV`:** De-echoed ESV/BSB opening (`In little more than a year`) → `OLV`: `Days past a year from now you will tremble, you carefree ones, / for the vintage has come to an end, / and no ingathering will arrive.`; `ODV`: `Just over a year from now, you carefree women will tremble,`
- **`32:11` `OLV`:** De-echoed ESV → `Quake, you women at ease; shudder, you carefree ones! / Cast off your clothing and bare yourselves, / and bind sackcloth around your loins!`
- **`32:12` `OLV`:** De-echoed ESV/NIV → `Lament and beat your breasts / over the fields of delight, / over the bountiful vine,`
- **`32:13` `OLV`:** Aligned `over` anaphora with `32:12` and de-echoed ESV → `over the ground of my people, sprouting thorns and briers— / yes, over every house of mirth / throughout the jubilant city.`
- **`32:14` `OLV`:** De-echoed ESV → `For the palace lies deserted, the teeming city abandoned; / the citadel mound and watchtower turn into caves forever, / a delight for wild donkeys, / a feeding ground for flocks—`
- **`32:15` `OLV`:** De-echoed ESV/NIV → `until from on high the Spirit is poured over us, / and the wilderness turns into a fertile orchard, / and the fertile orchard is reckoned as a forest.`
- **`32:16` `OLV`:** De-echoed ESV/NASB/BSB → `Then justice will settle within the wilderness, / and righteousness will abide in the fertile orchard.`
- **`32:17` `OLV`:** De-echoed KJV/ESV/NIV/NASB → `What righteousness accomplishes will be peace, / and the service of righteousness, quietness and safety forever.`
- **`32:18` `OLV`:** De-echoed ESV → `My people will live in a haven of peace, / in secure homes, / and in undisturbed places of rest.`
- **`32:19` `OLV`:** De-echoed ESV → `Yet hail will beat down as the forest falls, / and the city will sink low in humiliation.`
- **`32:20` `OLV`:** De-echoed BSB/ESV → `Blessed are you who cast seed beside all waters, / who turn the ox and donkey loose to roam.`

### `ch_33.json` (`21` vv edited; `33:4`, `33:12`, `33:22` retained verbatim)
- **`33:1` `OLV`:** De-echoed NIV/ESV → `Woe to you who devastate yet have never been devastated, / you who deal falsely when no one has dealt falsely with you! / Once your devastation ends, you will be devastated; / once your treachery is done, others will betray you.`
- **`33:2` `OLV`:** De-echoed NIV/BSB; restored literal `arm` → `Yahweh, show us grace; for you we wait. / Be their arm at every morning’s break, / our salvation in the day of distress.`
- **`33:3` `OLV`:** De-echoed NIV → `At the sound of the roar, peoples take flight; / at your rising, nations disperse.`
- **`33:5` `OLV`:** De-echoed ESV/BSB/NIV → `Exalted stands Yahweh, for he inhabits the height; / with justice and righteousness he has filled Zion.`
- **`33:6` `OLV`:** De-echoed ESV; aligned `his treasure` (`אוֹצָרוֹ`) → `He will be the steadfastness of your times, / a rich storehouse of salvation, wisdom, and knowledge; / the fear of Yahweh—that is his treasure.`
- **`33:7` `OLV`:** De-echoed ESV/NIV → `Look, their champions cry out in the open street; / the messengers of peace shed bitter tears.`
- **`33:8` `OLV`:** De-echoed ESV and restored 3ms indicting verbs → `The highways stand empty; / the wayfarer is gone from the path. / He has shattered the covenant, scorned the towns, / and counted mortal life as nothing.`
- **`33:9` `OLV`:** De-echoed ESV/BSB → `The land grieves and wastes away; / Lebanon is shamed and fades; / Sharon has turned to arid plain, / and Bashan and Carmel shake bare their boughs.`
- **`33:10` `OLV`:** Refreshed opening → `“Now I will rise,” declares Yahweh; / “now I will exalt myself, / now I will be lifted high!` (opening `“` balanced in `33:12`).
- **`33:11` `OLV`:** De-echoed ESV/NIV → `Chaff is what you conceive, stubble what you bear; / your very breath is a fire that will consume you.`
- **`33:13` `OLV`:** De-echoed ESV/NIV → `“Listen to what I have done, you who stand afar; / know my mighty strength, you who are close at hand!”`
- **`33:14` `OLV`:** De-echoed ESV while retaining `consuming fire` & `everlasting burnings` → `Dread fills the sinners inside Zion; / trembling lays hold of the godless: / “Which of us can abide with a consuming fire? / Which of us can abide with everlasting burnings?”`
- **`33:15` `OLV`:** De-echoed ESV → `Whoever walks in right deeds and speaks upright words, / who spurns profit gained by oppression, / who shakes a bribe clear from his palms, / who seals his ears against tales of bloodshed / and closes his eyes against looking at evil—`
- **`33:16` `OLV`:** De-echoed ESV/BSB → `that person will inhabit the lofty heights; / high rocky citadels will be his stronghold; / his bread will be provided, / and his waters will remain unfailing.`
- **`33:17` `OLV`:** De-echoed ESV/NIV (no `behold`) → `Your eyes will look upon a king arrayed in beauty; / they will gaze across a land of wide horizons.`
- **`33:18` `OLV`:** De-echoed ESV/BSB → `Your heart will recall that past dread: / “Where is the one who tallied? Where is the one who weighed? / Where is the one who numbered the towers?”`
- **`33:19` `OLV`:** De-echoed ESV → `No more will you see that defiant people, / a people of speech too deep to decipher, / of a stammering tongue past all comprehension.`
- **`33:20` `OLV`:** De-echoed ESV → `Gaze upon Zion, city of our sacred feasts! / Your eyes will see Jerusalem, an undisturbed dwelling, / a tent that will never wander away, / none of its pegs uprooted forever, none of its cords snapped.`
- **`33:21` `OLV`:** De-echoed ESV; preserved double `אַדִּיר` → `Instead, there the Majestic One, Yahweh, will be ours— / a realm of wide rivers and expansive canals, / on which no oared galley may sail, / and no majestic vessel may cross.`
- **`33:23` `OLV`:** De-echoed NIV/ESV → `Your tackle hangs slack; / they cannot steady the base of the mast nor unfurl a sail. / Then rich plunder and booty will be shared out; / even the lame will seize the spoil.`
- **`33:24` `OLV`:** De-echoed ESV; reflected `נְשֻׂא עָוֺן` → `No resident will ever say, “I am ill”; / the people dwelling inside her will have their iniquity lifted away.`

### `ch_34.json` (`17` vv edited; `34:17` `ODV` untouched)
- **`34:1` `OLV`:** De-echoed ESV → `Step forward, you nations, to hear; / pay heed, you peoples! / Let the earth hear, and all its fullness, / the inhabited world, and all its offspring!`
- **`34:2` `OLV`:** De-echoed ESV → `For Yahweh holds wrath against all the nations, / and fury against all their armies; / he has placed them under the ban, surrendered them to slaughter.`
- **`34:3` `OLV`:** Tightened to MT (`melt`, dropped explanatory `unburied` in `OLV`) → `Their slain will be flung out, / the stench of their corpses will ascend, / and the mountains will melt with their blood.`
- **`34:4` `OLV`:** De-echoed ESV/NIV → `All the heavenly host will rot away, / and the heavens will furl up like a scroll; / the entire array will droop and drop, / like a dead leaf from a vine, like a dried fig from a fig tree.`
- **`34:5` `OLV`:** De-echoed ESV → `For my sword has drunk deep in the heavens; / look, it drops down upon Edom, / upon the people of my ban, to pass judgment.`
- **`34:6` `OLV`:** De-echoed ESV → `A sword belongs to Yahweh, steeped in blood, / swollen with fatness— / with the blood of lambs and he-goats, / with the fat of rams’ kidneys; / for Yahweh prepares a sacrifice in Bozrah, / a vast slaughter throughout Edom’s land.`
- **`34:7` `OLV`:** De-echoed ESV → `Wild oxen will go down beside them, / young bulls alongside the mighty ones; / their land will be drenched with blood, / and their dust will lie thick with fat.`
- **`34:8` `OLV`:** De-echoed ESV/NIV → `For a day of vengeance belongs to Yahweh, / a year of recompense in Zion’s dispute.`
- **`34:9` `OLV`:** De-echoed NIV (dropped extra `burning` on `sulfur`) → `Her wadis will turn into pitch, / and her dust into sulfur; / her land will become flaming pitch.`
- **`34:10` `OLV`:** De-echoed ESV; aligned `her` → `Night and day it will not die down; / her smoke will climb upward forever. / Generation after generation she will lie ruined; / to endless ages no one will tread through her.`
- **`34:11` `OLV`:** De-echoed ESV while preserving `formlessness`/`void` → `The desert owl and the porcupine will claim it as theirs, / the great owl and the raven will settle within it; / across it he will stretch the line of formlessness / and the plumb stones of void.`
- **`34:12` `OLV`:** De-echoed ESV → `As for her nobles—no one remains there to acclaim a kingdom, / and every prince of hers will be reduced to nothing.`
- **`34:13` `OLV`:** De-echoed ESV; aligned `her` and set `lair` link to `35:7` → `Thorns will spring up through her palaces, / nettles and brambles across her fortresses; / she will turn into a lair for jackals, / a courtyard for ostriches.`
- **`34:14` `OLV`:** De-echoed ESV → `Beasts of the desert will cross paths with hyenas, / the wild goat will call out to his companion; / there indeed the night creature will settle down / and claim for herself a place of rest.`
- **`34:15` `OLV`:** De-echoed ESV → `There the darting snake will nest and deposit her eggs, / hatch them out and shelter her young beneath her shade; / there too the falcons will flock together, / each female beside her mate.`
- **`34:16` `OLV`:** De-echoed ESV → `Inquire of the scroll of Yahweh and read it: / not one of these will go missing, / none will go short of her mate; / for his own mouth gave the command, and his Spirit gathered them in.`
- **`34:17` `OLV`:** De-echoed ESV (preserving `34:17` `ODV` Pass 2A fix verbatim) → `He himself has thrown the lot on their behalf, / and his hand has parceled it out by the cord; / forever they will claim it as their inheritance, / generation after generation they will inhabit it.`

### `ch_35.json` (`10` vv edited)
- **`35:1` `OLV`:** De-echoed ESV → `The wilderness and the parched earth will be filled with joy; / the arid plain will exult and flower like the crocus.`
- **`35:2` `OLV`:** De-echoed ESV (no `behold`) → `It will flower richly and overflow with delight, / breaking forth in gladness and ringing song! / The glory of Lebanon will be bestowed upon it, / with the splendor of Carmel and Sharon; / they will gaze on the glory of Yahweh, / the splendor of our God.`
- **`35:3` `OLV` / `ODV`:** De-echoed ESV/NIV → `OLV`: `Fortify the slackened hands, / and brace the knees that falter!`; `ODV`: `and brace the knees that tremble and give way!`
- **`35:4` `OLV`:** De-echoed ESV/NIV → `Tell those whose hearts are hurried with fear, / “Grow strong; have no fear! / Look, your God is coming with vengeance, / with God’s own recompense; he himself will come to deliver you!”`
- **`35:5` `OLV`:** De-echoed ESV/NIV/BSB/KJV → `Then blind eyes will be opened, / and deaf ears will be unsealed.`
- **`35:6` `OLV`:** De-echoed ESV → `Then the lame will bound like a stag, / and the mute tongue will shout with joy; / for waters will burst through the wilderness, / and streams surge across the arid plain.`
- **`35:7` `OLV`:** De-echoed ESV; echoed `34:13` `lair` → `The scorching mirage will turn into a pool, / and thirsty earth into gushing springs; / in the lair where jackals stretch out, / grass will spring up with reeds and papyrus.`
- **`35:8` `OLV`:** De-echoed ESV → `A raised highway and a road will stretch there, / and it will be named the Way of Holiness; / no unclean one will cross it—it belongs to those who walk that road, / and even fools will not wander off.`
- **`35:9` `OLV`:** De-echoed ESV → `No lion will tread there, / nor any savage beast climb onto it; / none will ever be seen there— / only the redeemed will journey there.`
- **`35:10` `OLV`:** De-echoed ESV; captured literal `יַשִּׂיגוּ` (`overtake`) → `Those ransomed by Yahweh will come back, / arriving in Zion with singing, everlasting joy resting on their heads; / they will overtake gladness and joy, / and grief and sighing will take flight.`

---

## 4. Post-Edit Pipeline Gate Results

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ch_32`: **`([], [])`** (`auditor_model: ""`)
  - `ch_33`: **`([], [])`** (`auditor_model: ""`)
  - `ch_34`: **`([], [])`** (`auditor_model: ""`)
  - `ch_35`: **`([], [])`** (`auditor_model: ""`)
- **`pipeline/verify_major_prophets.py ISA` (filtered to `ISA 32–35`):** **`0`** warnings and **`0`** non-auditor issues (only the `4` expected `[ERR] ISA 32..35: missing auditor_model` notices reserved for Pass 3).
- **Verdict:** **PASS (Pass 2B Literary / Clean-Room Complete — Ready for Pass 3 Final Audit).**
