# Pass 2B Literary & Clean-Room Audit Report — Job (`JOB`) Chapters 38–39

- **Scope:** `JOB 38–39` (`2` chapters, `71` verses, `512` WLC/OSHB tokens — Yahweh’s first speech from the whirlwind)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`
- **Baseline Preserved:** All `16` Pass 2A fidelity edits (`exports/audit/OT_JOB_38_39_pass2a.md`) verified **100% verbatim** in place
- **Files Edited:**
  - `translations/ot/JOB/ch_38.json` — **`44` surgical field edits** (`35` `OLV`, `9` `ODV`) across `35` verses
  - `translations/ot/JOB/ch_39.json` — **`25` surgical field edits** (`20` `OLV`, `5` `ODV`) across `20` verses
  - **Grand total:** **`69` surgical tier-field edits** (`55` `OLV`, `14` `ODV`) across `55` verses; `0` edits to `OAV` or `exegetical_note`
- **Auditor Stamp Policy:** `auditor_model` intentionally left **`""`** across both `ch_38.json` and `ch_39.json` (reserved for Pass 3)

---

## 1. Executive Summary & Verifier Gates

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 38, src, tr)` | `([], [])` |
| `export_bible.audit_ot_chapter("JOB", 39, src, tr)` | `([], [])` |
| `verify_wisdom.verify_range("JOB", range(38, 40))` | `chapters: 2, verses: 71, warnings: [], info: [], issues: ['JOB 38: missing auditor_model', 'JOB 39: missing auditor_model'], h3068: 1, oav_yhwh: 1, olv_yahweh: 1, odv_yahweh: 1, poetry: 70, kq_ok: 6, kq_total: 6, kq_pairs: 6, auditor_ok: 0` |
| `auditor_model` | `""` on `ch_38.json` and `ch_39.json` |
| Pass 2A fixes (`16/16`) | All `16` confirmed **verbatim** in place (incl. `38:29` `OAV` trailing `,`, `39:25` `OLV` `At every blast of the ram’s horn it cries, “Aha!”`, and all `14` `exegetical_note` fixes) |
| Divine names & K/Q | `H3068=1` (`38:1`: `YHWH` / `Yahweh` / `Yahweh`, `0` all-caps `LORD`); `6/6` K/Q preserved (primary tiers follow *Qere*, incl. plural young in `38:41`, Hiphil in `39:12`, plural wings in `39:26`, plural young in `39:30`) |
| Structural parity & tricola | `38:1` prose (`0` `\n`); `70` poetic vv with exact 3-tier `\n` parity; tricola intact at `38:41` and `39:25` |
| Word ratios (`[0.85, 4.20]`) | `OAV`: `[1.29, 3.00]` • `OLV`: `[1.43, 3.20]` • `ODV`: `[1.43, 3.20]` |
| Hygiene locks | `0` ASCII quotes, `100%` balanced curly double & single quotes, `0` `LORD`, `0` `behold`/`shall`/archaicisms/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` internal meta-language |
| Key literary & lexical locks | `laughs` triple Leitwort intact (`39:7, 18, 22`); `ram’s horn` harmonized across `39:24–25` in all 3 tiers; `סָלַע` (*cliffside/cliffs*) restored in `39:1` `OLV`/`ODV`; unattested *“my”* removed from `38:2` `ODV` (`עֵצָה` has no 1cs suffix); `the wicked` retained consistently across `38:13, 15` |

---

## 2. Clean-Room De-Echoing Highlights (Major Whirlwind Lines)

The initial draft carried several verbatim or near-verbatim echoes of KJV, ESV, NIV, NASB, and BSB across Job’s most famous verses. Key de-echoed replacements include:

- **`38:2` (`OLV`/`ODV`):** Replaced NIV/BSB-adjacent *“obscuring counsel / with words devoid of knowledge”* and unattested `ODV` *“my plan”* with **`“shrouding counsel / in words bereft of knowledge?”`** (`OLV`) and **`“clouding the design / with speeches lacking knowledge?”`** (`ODV`).
- **`38:3` (`OLV`/`ODV`):** Broke ESV/NASB blend *“I will question you, and you instruct me”* → **`“I will examine you—now explain it to me!”`** (`OLV`) and **`“let me ask the questions, and you inform me!”`** (`ODV`).
- **`38:4` (`ODV`):** Eliminated verbatim KJV/NIV/BSB *“Where were you when I laid the foundations of the earth?”* → **`“Where were you when I first anchored the earth? / Speak up, if you possess real understanding.”`**
- **`38:7` (`OLV`/`ODV`):** Eliminated verbatim NIV/BSB/CSB *“while the morning stars sang together”* and ESV/NASB *“shouted for joy”* → **`“as the dawn stars sang in unison, / and all the sons of God cried out in triumph?”`** (`OLV`).
- **`38:11` (`OLV`/`ODV`):** Eliminated major NIV/BSB echo *“This far you may advance/come and no farther; here your proud waves must...”* → **`“To this shore you come, no further; / here the surge of your proud waves is stayed”`** (`OLV`) and **`“Reach only this line, nothing more; / here your towering breakers are forced to stop”`** (`ODV`).
- **`38:14` (`OLV`):** Eliminated verbatim NIV *“The earth takes shape like clay under/beneath a seal; its features stand out like...”* → **`“Earth turns sculpted like clay pressed by a signet, / and its shapes stand forth like a draped garment;”`**.
- **`38:15–16` (`OLV`):** Eliminated verbatim NASB/ESV `38:15` and verbatim ESV `38:16` → **`“Their own light is refused to the wicked, / and every arm lifted high is shattered.”`** and **`“Have you reached the fountainheads of the sea, / or paced the farthest hollows of the deep?”`**.
- **`38:22–23`, `38:31–33`, `38:36–37` (`OLV`):** Broke verbatim ESV/NIV echoes across the meteorological vaults, constellations (`Pleiades`/`Orion`/`Mazzaroth`/`Bear`), and sky’s waterskins (*“storehouses of the snow,” “reserved for the time of trouble, for the day of battle and war,” “bind the chains of the Pleiades,” “ordinances of the heavens,” “wisdom in the inward parts,” “wisdom to count the clouds ... tilt the waterskins of the heavens”*).
- **`38:39–41` (`OLV`):** Eliminated close NIV/ESV echoes across lioness prey, crouching dens, and the raven tricolon.
- **`39:15–17` (`OLV`):** Broke verbatim ESV echoes (*“forgetting that a foot may crush them,” “though her labor be in vain,” “because God made her forget wisdom, and gave her no share in understanding”*).
- **`39:19–25` (`OLV`/`ODV`):** Eliminated NIV *“clothe its neck with a flowing mane,” “proud snorting strikes terror,”* and *“cannot stand still when the ... sounds”* while keeping **`39:25` `OLV` line 1 verbatim** (`ram’s horn` harmonized with `39:24`) and preserving the `רַעְמָה` (*thunderous mane*) wordplay!
- **`39:26–30` (`OLV`/`ODV`):** Broke verbatim/near-verbatim ESV/NIV echoes (*“by your understanding that the hawk...,” “at your command that the eagle mounts up,” “spies out its prey,” “wherever the slain lie, there it is”*).

---

## 3. Complete Itemized Edit Log (`69` Tier-Field Edits)

### A. `translations/ot/JOB/ch_38.json` (`44` edits: `35` `OLV`, `9` `ODV`)

| Ref | Tier | Before | After |
|---|---|---|---|
| `38:2` | `OLV` | Who is this obscuring counsel / with words devoid of knowledge? | Who is this shrouding counsel / in words bereft of knowledge? |
| `38:2` | `ODV` | Who is this clouding my plan / with speeches lacking knowledge? | Who is this clouding the design / with speeches lacking knowledge? |
| `38:3` | `OLV` | Brace your loins like a valiant man; / I will question you, and you instruct me. | Brace your loins like a champion; / I will examine you—now explain it to me! |
| `38:3` | `ODV` | Tighten your belt now like a warrior; / I will put questions to you, and you instruct me. | Tighten your belt now like a warrior; / let me ask the questions, and you inform me! |
| `38:4` | `OLV` | Where were you when I founded the earth? / Declare it, if you possess understanding. | Where were you when I founded the earth? / Declare it, if you hold understanding. |
| `38:4` | `ODV` | Where were you when I laid the foundations of the earth? / Speak up, if you truly have understanding. | Where were you when I first anchored the earth? / Speak up, if you possess real understanding. |
| `38:5` | `OLV` | Who fixed its dimensions—surely you know!— / or who stretched the measuring line across it? | Who set its proportions—no doubt you know!— / or who drew a measuring cord across it? |
| `38:5` | `ODV` | Who determined the earth’s dimensions—surely you know!— / or who stretched a surveyor’s line across it? | Who laid out the earth’s span—of course you know!— / or who pulled a surveyor’s cord across it? |
| `38:7` | `OLV` | while the morning stars sang together, / and all the sons of God raised a shout of joy? | as the dawn stars sang in unison, / and all the sons of God cried out in triumph? |
| `38:7` | `ODV` | while the morning stars sang out in chorus / and all the heavenly beings shouted for joy? | as the stars of morning sang out in chorus / and all the heavenly beings cried out in triumph? |
| `38:8` | `OLV` | Who shut in the sea behind double doors / when it gushed forth from the womb, | Who penned the sea inside double doors / as it broke rushing from the womb, |
| `38:8` | `ODV` | Who penned the sea behind double doors / when it burst out from the womb, | Who walled in the sea behind twin gates / as it erupted from the womb, |
| `38:9` | `OLV` | when I made the cloud its garment / and dense gloom its swaddling band, | when I set cloud upon it for a robe, / and thick gloom as its swaddling wrap, |
| `38:9` | `ODV` | when I clothed it in mist and cloud / and wrapped it in swaddling bands of darkness, | when I dressed it in towering cloud / and swaddled it tight in brooding gloom, |
| `38:11` | `OLV` | and declared, “This far you may advance and no farther; / here your proud waves must come to a halt”? | and decreed, “To this shore you come, no further; / here the surge of your proud waves is stayed”? |
| `38:11` | `ODV` | and commanded, “You may come this far and no farther; / here is where your surging waves must stop”? | and spoke the limit, “Reach only this line, nothing more; / here your towering breakers are forced to stop”? |
| `38:12` | `OLV` | Have you ever in your lifetime commanded the morning, / or shown the dawn its appointed place, | Once in all your days have you ordered the morning, / or taught the dawn its rightful station, |
| `38:13` | `OLV` | that it might grasp the skirts of the earth, / and shake the wicked out of it? | to catch the earth by its outer hems / and shake the wicked loose from it? |
| `38:13` | `ODV` | so that it might seize the earth by its edges / and shake the wicked loose from its cover? | so it might grip the earth’s far edges / and tumble the wicked out from cover? |
| `38:14` | `OLV` | The earth takes shape like clay beneath a seal, / and its features stand out like a garment; | Earth turns sculpted like clay pressed by a signet, / and its shapes stand forth like a draped garment; |
| `38:15` | `OLV` | From the wicked their light is withheld, / and the uplifted arm is broken. | Their own light is refused to the wicked, / and every arm lifted high is shattered. |
| `38:16` | `OLV` | Have you entered the springs of the sea, / or walked through the recesses of the deep? | Have you reached the fountainheads of the sea, / or paced the farthest hollows of the deep? |
| `38:17` | `OLV` | Have the gates of death been laid bare to you, / or have you seen the gates of deep shadow? | Were the gates of death laid bare before you? / Have you beheld the portals of deep shadow? |
| `38:18` | `OLV` | Have you grasped the vast expanses of the earth? / Declare it, if you know all of this. | Have you taken in the sweeping breadths of the earth? / Speak out, if you know its whole span. |
| `38:19` | `OLV` | Where is the road to the dwelling of light, / and as for darkness, where is its home, | Which path leads to where light makes its dwelling? / And darkness—where does it keep its place, |
| `38:21` | `OLV` | Surely you know, for you were already born then, / and the number of your days is vast! | You must know it—back then you were already born, / and the tally of your days runs long! |
| `38:22` | `OLV` | Have you entered the storehouses of the snow, / or looked upon the treasuries of the hail, | Have you stepped inside the vaults of snow, / or gazed into the storehouses of hail, |
| `38:23` | `OLV` | which I hold in reserve for the time of trouble, / for the day of battle and war? | which I keep stored up for an hour of distress, / for the day of clash and warfare? |
| `38:24` | `OLV` | Where is the path by which the light is dispersed, / or the east wind scattered across the earth? | Which route leads where daylight is parceled out, / or the east wind spreads across the land? |
| `38:26` | `OLV` | to bring rain on a land where no one lives, / on a wilderness with no mortal in it, | to pour rain across an unpeopled land, / a desert empty of human footsteps, |
| `38:27` | `OLV` | to drench the desolate wasteland, / and make the tender grass spring forth? | to soak the stark and barren waste / and bring young green shoots springing up? |
| `38:28` | `OLV` | Has the rain a father, / or who has fathered the drops of dew? | Does any father claim the rain, / or who sired the drops of dew? |
| `38:29` | `OLV` | From whose womb did the ice come forth, / and who gave birth to the frost of the skies, | Out of whose womb did the ice emerge, / and who birthed the hoarfrost of the sky, |
| `38:30` | `OLV` | when the waters harden like stone, / and the face of the deep freezes solid? | when waters lock up firm as stone / and the broad face of the deep turns solid? |
| `38:31` | `OLV` | Can you bind the chains of the Pleiades, / or unfasten the cords of Orion? | Can you fasten the bands of the Pleiades, / or untie the fetters of Orion? |
| `38:32` | `OLV` | Can you lead forth Mazzaroth in its season, / or guide the Bear along with her children? | Can you usher out Mazzaroth in its season, / or shepherd the Bear alongside her young? |
| `38:33` | `OLV` | Do you know the ordinances of the heavens, / or establish their dominion upon the earth? | Do you know the fixed statutes of the skies, / or set their charter over the earth? |
| `38:34` | `OLV` | Can you raise your voice to the storm clouds, / that a flood of waters may drench you? | Can you call out to the dark cloud-bank, / so a rush of water blankets you? |
| `38:36` | `OLV` | Who placed wisdom in the inward parts, / or gave understanding to the mind? | Who set wisdom in the hidden depths, / or endowed the mind with understanding? |
| `38:37` | `OLV` | Who has the wisdom to count the clouds, / or who can tilt the waterskins of the heavens, | Who by wisdom can tally the high clouds, / or tip the sky’s full waterskins to drain, |
| `38:38` | `OLV` | when the dust hardens into a solid mass, / and the clods cling fast together? | when dust pours into a single cast, / and earthen clods lock tight together? |
| `38:39` | `OLV` | Can you hunt prey for the lioness, / or satisfy the hunger of the young lions, | Will you track down game for the lioness, / or appease the craving of her young lions, |
| `38:40` | `OLV` | when they crouch in their dens, / and lie in wait within the thicket? | while they hunker low inside their lairs / and wait in ambush beneath the brush? |
| `38:41` | `OLV` | Who provides the raven with its prey, / when its young cry out to God, / and wander about for lack of food? | Who prepares the raven’s share / when its chicks call to God for aid / and roam about with nothing to eat? |

### B. `translations/ot/JOB/ch_39.json` (`25` edits: `20` `OLV`, `5` `ODV`)

| Ref | Tier | Before | After |
|---|---|---|---|
| `39:1` | `OLV` | Do you know the season when the mountain goats give birth? / Do you watch the calving of the wild deer? | Do you know the season the cliffside goats give birth? / Do you mark the labor of the wild does? |
| `39:1` | `ODV` | Do you know when the mountain goats bear their young? / Do you keep watch while wild deer go into labor? | Do you know when mountain goats drop their young on the cliffs? / Do you keep watch while wild deer go into labor? |
| `39:4` | `OLV` | Their young grow strong and thrive in the open wilds; / they go off and never return to them. | Their young grow sturdy out across the open plain; / they stride away and never return to their own. |
| `39:6` | `OLV` | to whom I gave the steppe as its home, / and the salt flats as its dwelling places? | for whom I shaped the steppe into a house, / and appointed the salt wastes for its haunts? |
| `39:8` | `OLV` | It ranges the mountains for its pasture, / and searches after every blade of green. | It roams high ridges as its grazing land, / foraging after every sprig of green. |
| `39:9` | `OLV` | Will the wild ox agree to serve you, / or spend the night beside your manger? | Will the wild ox agree to work for you, / or bed down overnight beside your trough? |
| `39:15` | `OLV` | forgetting that a foot may crush them, / or a wild beast of the field trample them. | unmindful that some foot may crush them, / or wild field beasts tread them flat. |
| `39:16` | `OLV` | She deals harshly with her young as though they were not hers; / though her labor be in vain, she feels no dread, | She treats her young harshly, as though not her own; / even if her toil is wasted, she feels no dread, |
| `39:17` | `OLV` | because God made her forget wisdom, / and gave her no share in understanding. | for God deprived her mind of wisdom, / and dealt her no portion of understanding. |
| `39:17` | `ODV` | for God left her without a gift for wisdom / and gave her no share of understanding. | for God left her without a gift for wisdom / and granted her no portion of understanding. |
| `39:18` | `OLV` | Yet the moment she spreads her wings aloft to run, / she laughs at the horse and its rider. | Yet the instant she whips her wings up tall, / she laughs aloud at steed and rider. |
| `39:19` | `OLV` | Do you bestow mighty strength upon the horse, / or clothe its neck with a flowing mane? | Did you endow the horse with battle might, / or vest its neck with a thunderous mane? |
| `39:20` | `OLV` | Do you make it bound like a locust? / Its proud snorting strikes terror. | Do you make it surge forward like a locust? / The grandeur of its snort spells dread. |
| `39:21` | `OLV` | It paws fiercely in the valley and exults in its strength; / it charges out to meet the clash of arms. | It strikes the valley dirt, jubilant in might, / and charges headlong to face the weapons. |
| `39:22` | `OLV` | It laughs at terror and knows no dismay; / it will not turn back from the sword. | It laughs at dread, refusing to be broken; / never retreating before the bare sword. |
| `39:23` | `OLV` | Upon its flanks the quiver rattles, / with the flashing point of spear and javelin. | Beside its ribs the quiver clatters, / with gleaming spearhead and javelin. |
| `39:24` | `OLV` | With thunder and fury it devours the ground; / it cannot stand still when the ram’s horn sounds. | In quivering frenzy it gulps down the ground; / it cannot hold firm once the ram’s horn rings. |
| `39:24` | `ODV` | Shaking with fierce excitement, it swallows up the ground; / it cannot stand still when the ram’s horn blows. | Shaking with fierce excitement, it swallows up the ground; / it can barely be held when the ram’s horn blows. |
| `39:25` | `OLV` | At every blast of the ram’s horn it cries, “Aha!” / From afar it catches the scent of battle, / the thunder of commanders and the battle shout. | At every blast of the ram’s horn it cries, “Aha!” / Far off, it scents the coming battle— / the thunder of commanders and the war-cry’s roar. *(L1 Pass 2A fix preserved verbatim!)* |
| `39:25` | `ODV` | At every blast of the ram’s horn it snorts, “Aha!” / From far away it catches the scent of battle, / the thundering orders of commanders and the roar of war. | At every blast of the ram’s horn it snorts, “Aha!” / From far away it picks up the scent of battle, / the thundering orders of commanders and the roar of war. |
| `39:26` | `OLV` | Is it by your understanding that the hawk takes wing, / and spreads its wings toward the south? | Does the hawk mount aloft by your understanding, / unfurling its wings toward the south? |
| `39:27` | `OLV` | Is it at your command that the eagle mounts up, / and builds its nest upon the heights? | Does the eagle soar skyward at your bidding, / and lift its nest onto the lofty heights? |
| `39:29` | `OLV` | From there it spies out its prey; / its eyes gaze intently from afar. | From that ledge it scouts out food; / far into the distance its eyes pierce. |
| `39:30` | `OLV` | Its young ones gulp up blood; / and wherever the slain lie, there it is. | Its fledglings gulp down blood; / and wherever slain bodies lie, there it waits. |
| `39:30` | `ODV` | Its chicks feast on blood, / and wherever corpses lie on the field, there it is found. | Its chicks swallow up blood, / and wherever corpses lie on the field, there it is found. |

---

## 4. Verification of All `16` Pass 2A Fixes (Preserved Verbatim)

1. `38:2` `exegetical_note` — `revia at בְמִלִּין` ✅
2. `38:3` `exegetical_note` — `(repeated nearly verbatim in 40:7, omitting the initial waw before אֶשְׁאָלְךָ)` ✅
3. `38:12` `exegetical_note` — `ἑωσφόρος δὲ ἴδεν τὴν ἑαυτοῦ τάξιν (continuing into v. 13).` ✅
4. `38:14` `exegetical_note` — `καὶ λαλητὸν αὐτὸν ἔθου ἐπὶ γῆς;` ✅
5. `38:20` `exegetical_note` — `εἰ δὲ καὶ ἐπίστασαι τρίβους αὐτῶν;` ✅
6. `38:24` `exegetical_note` — `ἢ διασκεδάννυται νότος εἰς τὴν ὑπ᾽ οὐρανόν;` ✅
7. `38:29` `analytical` — `and [the] frost of [the] heavens—who bore it,` ✅
8. `38:30` `exegetical_note` — `πρόσωπον δὲ ἀσεβοῦς τίς ἔπτηξεν;` ✅
9. `38:39` `exegetical_note` — `ψυχὰς δὲ δρακόντων ἐμπλήσεις;` ✅
10. `39:3` `exegetical_note` — `ὠδῖνας αὐτῶν ἐξαποστελεῖς;` ✅
11. `39:15` `exegetical_note` — `Qal תְּזוּרֶהָ (זוּר III H2115, ‘press down, squeeze, crush,’ cf. Judg 6:38; Isa 1:6; and related H2116 in Isa 59:5; Swete LXX-B σκορπιεῖ ‘will scatter’)` ✅
12. `39:18` `exegetical_note` — `sole Hiphil verb מָרָא (H4754, treated as a hapax in BDB; note Strong’s H4754 also groups Zeph 3:1 מֹרְאָה under the same number)` ✅
13. `39:20` `exegetical_note` — `hapax masculine noun נַחַר (‘snorting,’ H5170; feminine cognate נַחֲרָה occurs once in Jer 8:16)` ✅
14. `39:21` `exegetical_note` — `ἐκπορεύεται δὲ εἰς πεδίον ἐν ἰσχύι·` ✅
15. `39:25` `literary` (line 1) — `At every blast of the ram’s horn it cries, “Aha!”` (harmonized with `39:24` `ram’s horn`) ✅
16. `39:29` `exegetical_note` — `Qal חָפַר (חָפַר I H2658, here in its sense ‘search out, spy out, reconnoiter,’ as in Josh 2:2–3—contrasting with ‘dig/paw’ in v. 21, and distinct from homograph חָפֵר II ‘be ashamed,’ H2659; Swete LXX-B ζητεῖ τὰ σῖτα)` ✅

---

## 5. Sign-Off for Pass 3

`JOB 38–39` (`71` verses, `512` tokens) is now clean-room original, thunderously poetic, lexically faithful, hygienically spotless, and ready for Pass 3 Two-Stage Blind Back-Translation auditing and `auditor_model` stamping.
