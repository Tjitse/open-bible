# Pass 2B Literary / Clean-Room Audit Report — Jonah (`JON` 1–4) & Nahum (`NAM` 1–3)

**Scope:** `7` chapters · `95` verses (`JON 1–4`: `48` vv · `NAM 1–3`: `47` vv)  
**Edits Applied:** **`44` verses (`47` tier fields: `44` `OLV`, `3` `ODV`, `0` `OAV`, `0` `exegetical_note`)**  
**`auditor_model`:** `""` (left blank across all `7` chapters for Pass 3)

---

## 1. Automated Gate Verification (Post-Edit)

| Gate | `JON` (`1–4`) | `NAM` (`1–3`) | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter` | `JON 1–4`: `([], [])` | `NAM 1–3`: `([], [])` | PASS (`7/7`) |
| `verify_minor_prophets.verify_book` | `0` non-auditor issues, `0` warnings (`4` expected `missing auditor_model`) | `0` non-auditor issues, `0` warnings (`3` expected `missing auditor_model`) | PASS |
| `H3068` (`יהוה`) lock | `26/26` (`YHWH` OAV · `Yahweh` OLV/ODV · `0` `LORD`) | `13/13` (`YHWH` OAV · `Yahweh` OLV/ODV · `0` `LORD`) | PASS |
| `H7585` (`Sheol`) | `1/1` (`JON 2:3` across 3 tiers) | `0` | PASS |
| Prose vs. Poetry & `\n` Parity | `40` prose (`0` `\n`) · `8` poetry (`2:3–10`, exact parity) | `1` prose (`1:1`, `0` `\n`) · `46` poetry (`1:2–3:19`, exact parity) | PASS |
| *Ketiv/Qere* | `0/0` | `4/4` (`1:3`, `2:1`, `2:6`, `3:3` intact) | PASS |
| `[EV ...]` Versification Tags | `JON 2:1–11` (`[EV 1:17]`, `[EV 2:1..10]`) | `NAM 2:1–14` (`[EV 1:15]`, `[EV 2:1..13]`) | PASS |
| Pass 2A Note Fixes (`5/5`) | `JON 2:10` intact | `NAM 1:6, 1:7, 2:10, 3:2` intact | PASS |
| Typography & Hygiene | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in OLV/ODV, `0` *whale*/*gourd*/*hell*, `0` doubled words, `0` stray `*`/`_`, `0` meta-language | Same | PASS |
| Word Ratios (`[0.85, 4.20]`) | Min `1.14` (`JON 4:1` ODV `8/7`) | Max `3.62` (`NAM 2:6` ODV `29/8`) | PASS |

*(Note: `check_quotes.py` confirms `0` chapter-level double-quote imbalances, `0` nesting errors, and `0` real single-quote imbalances across all `95` verses and notes; the only raw single-quote count deltas are plural possessives `sailors’` [`JON 2:9`], `attackers’`/`defenders’` [`NAM 2:6`], and `lions’` [`NAM 3:1`].)*

---

## 2. Sinai Creed Alignment (`JOL 2:13` ↔ `JON 4:2` ↔ `NAM 1:3`)

| Ref | `OLV` | `ODV` |
|---|---|---|
| `JOL 2:13` (anchor) | `gracious and compassionate is he— slow to anger, rich in steadfast love, and ready to relent from calamity.` | `deeply gracious and compassionate, slow to become angry and overflowing with unfailing love, and he relents from sending calamity.` |
| `JON 4:2` | `gracious and compassionate God, slow to anger, rich in steadfast love, and ready to relent from calamity.` | `gracious and compassionate God, slow to become angry, overflowing with unfailing love, and one who relents from sending calamity.` *(aligned: replaced `quick to relent`)* |
| `NAM 1:3` | `slow to anger and great in power; yet Yahweh will certainly not acquit the guilty.` | `slow to become angry yet immense in power, and Yahweh will never let the guilty go unpunished.` *(aligned: `slow to become angry`)* |

---

## 3. Itemized Clean-Room & Literary Edits (`44` vv / `47` tier fields)

### Jonah (`JON` 1–4 — `28` vv / `30` fields)

| Ref | Tier | Reason | Summary of Edit |
|---|---|---|---|
| `JON 1:2` | `OLV` | De-echo KJV/ESV `that great city` | `that great city` → `the great city` (matching `הָעִיר הַגְּדוֹלָה`) |
| `JON 1:3` | `OLV` | De-echo ESV `rose to flee ... went down to Joppa and found a ship ... away from the presence` | Freshened cadence; `out from Yahweh’s presence` (2×), `paid her fare` (preserving fem. suffix `שְׂכָרָהּ`) |
| `JON 1:4` | `OLV` | De-echo ESV `threatened to break up` | `fierce tempest broke over the waters, so that the ship seemed ready to shatter` (reflecting `חִשְּׁבָה` personification) |
| `JON 1:5` | `OLV` | De-echo ESV `cargo that was in the ship ... to lighten it for them` | `the ship’s gear ... to lighten the weight upon them` |
| `JON 1:6` | `OLV` | De-echo ESV `So the captain came ...` | Kept ironic `Arise, call out` (`קוּם קְרָא` echo of v. 2); sharpened `What possesses you, deep sleeper? ... take notice of us` |
| `JON 1:7` | `OLV` | De-echo ESV `on whose account this evil has come upon us` | `to find out who has brought this calamity upon us` |
| `JON 1:8` | `OLV` | De-echo ESV staccato wording | `Tell us plainly: who is to blame for this calamity falling on us? What is your trade, and from where have you come? Which land is yours, and to what people do you belong?` |
| `JON 1:10` | `OLV` | De-echo ESV `What is this that you have done? ... fleeing from the presence` | `What have you done? ... fleeing from Yahweh’s presence, since he had disclosed it to them` |
| `JON 1:11` | `OLV` | De-echo ESV `growing more and more tempestuous` | `kept growing stormier and stormier` |
| `JON 1:12` | `OLV` | De-echo ESV `Pick me up ... on my account ... great tempest has come upon you` | `Lift me up and hurl me into the sea, and it will grow quiet for you; for I know I am the reason this great tempest has struck you.` |
| `JON 1:13` | `OLV` | De-echo ESV `growing ever more tempestuous` | `dug hard at their oars` (`וַיַּחְתְּרוּ`); `kept surging stormier against them` |
| `JON 1:14` | `OLV` | De-echo ESV `have done as it pleased you` | `have acted just as you pleased` |
| `JON 1:15` | `OLV` | De-echo ESV `picked up Jonah and hurled ... ceased from its raging` | `lifted Jonah up and hurled him into the sea, and the sea fell still from its fury` |
| `JON 1:16` | `OLV` | De-echo ESV `feared the LORD exceedingly, and they offered a sacrifice ... and made vows` | `feared Yahweh with great awe; they presented a sacrifice to Yahweh and pledged vows` |
| `JON 2:3` | `OLV` | De-echo ESV `Out of my distress I called ... I cried for help` | `In my anguish I called ... from the belly of Sheol I pleaded for help` (`Sheol` preserved) |
| `JON 2:4` | `OLV` | De-echo ESV `cast me into the deep, into the heart of the seas ... breakers and billows` | `threw me into the deep, into the seas’ own heart ... flood current ... rolling billows swept across me` (removed added `ocean`) |
| `JON 2:6` | `OLV` | De-echo ESV `waters closed around me ... deep surrounded me; seaweed was wrapped` | `Waters hemmed me in up to my very throat; / the deep closed in around me; / seaweed wound tight around my head` (concrete `נֶפֶשׁ` = throat, `deep` preserved) |
| `JON 2:7` | `OLV` | De-echo ESV `brought up my life from the pit, O LORD my God`; concrete `הָאָרֶץ` | `To the very roots of the mountains I went down; / the earth below locked its bars behind me forever; / yet you raised my life from the Pit, Yahweh my God!` |
| `JON 2:9` | `OLV` / `ODV` | De-echo NIV `Those who cling to worthless idols` | `OLV`: `keep faith with hollow idols / abandon their own steadfast love`; `ODV`: `devote themselves to empty, worthless idols` |
| `JON 2:10` | `OLV` | De-echo ESV `But I with the voice of thanksgiving will sacrifice` | `Yet with a grateful voice I will sacrifice to you` |
| `JON 3:2` | `OLV` | De-echo KJV/ESV `that great city` | `that great city` → `the great city` |
| `JON 3:4` | `OLV` | De-echo KJV `Yet forty days, and Nineveh shall be overthrown` | `Forty days more, and Nineveh will be overturned!` (sharpens `נֶהְפָּכֶת` double-entendre) |
| `JON 4:2` | `OLV` / `ODV` | De-echo ESV `is not this what I said ... made haste to flee`; align `ODV` creed with `JOL 2:13` | `OLV`: `was this not my very word while I was still in my own land? That is why I fled ahead to Tarshish—`; `ODV`: `quick to relent` → `one who relents` |
| `JON 4:3` | `OLV` | De-echo ESV `please take my life from me, for it is better for me to die than to live` | `take my life from me, please—for death is better for me than life` (mirrors `טוֹב מוֹתִי מֵחַיָּי`) |
| `JON 4:4` | `OLV` | De-echo KJV/ESV `Do you do well to be angry?` | `Is it right for you to be so angry?` |
| `JON 4:9` | `OLV` | De-echo KJV/ESV `Do you do well to be angry?` (echoing `4:4`) | `Is it right for you to be so angry over the plant? ... Yes, it is right for me to be angry—angry enough to die!` |
| `JON 4:10` | `OLV` | De-echo ESV `for which you did not labor ... make grow` | `You took pity on the plant, though you never toiled over it or made it grow—it sprang up in a single night and perished in a single night.` |
| `JON 4:11` | `OLV` | De-echo ESV `should I not have pity on Nineveh, that great city` | `And should I not take pity on Nineveh, the great city—home to more than a hundred and twenty thousand people who cannot tell their right hand from their left, and many animals besides?` |

### Nahum (`NAM` 1–3 — `16` vv / `17` fields)

| Ref | Tier | Reason | Summary of Edit |
|---|---|---|---|
| `NAM 1:3` | `OLV` / `ODV` | De-echo ESV/NIV/BSB `will by no means leave the guilty unpunished. His way is in the whirlwind`; align `ODV` with `JOL 2:13` | `OLV`: `Yahweh is slow to anger and great in power; / yet Yahweh will certainly not acquit the guilty. / Through whirlwind and tempest runs his course, / and cloud is the dust beneath his feet.`; `ODV`: `slow to become angry` |
| `NAM 1:4` | `OLV` | De-echo ESV/NIV `Bashan and Carmel wither ... bloom of Lebanon fades` | Restored Hebrew `אֻמְלַל` inclusio: `Bashan and Carmel languish, / and the blossom of Lebanon languishes.` |
| `NAM 1:5` | `OLV` | De-echo ESV `The mountains quake before him; the hills melt; the earth heaves` | `Mountains shudder before him, / and the hills melt down; / the earth heaves upward from before his face— / the whole world and all its inhabitants.` |
| `NAM 1:6` | `OLV` | De-echo ESV `Who can stand before his indignation? Who can endure the heat of his anger?` | `Who can hold ground before his indignation? / Who can withstand the blaze of his anger? / His wrath pours forth like molten fire, / and solid cliffs shatter before him.` |
| `NAM 1:7` | `OLV` | De-echo ESV/NIV `The LORD is good, a stronghold in the day of trouble` | Fronted `Good is Yahweh—` matching **Ṭêt** acrostic (`טוֹב יְהוָה`); `he knows those who shelter in him.` |
| `NAM 1:8` | `OLV` | De-echo ESV `make a complete end ... pursue his enemies into darkness` | `make an utter end of her place, / and chase his enemies straight into darkness.` |
| `NAM 1:9` | `OLV` | Link `כָּלָה` cleanly with `1:8` | `bring a complete end` → `bringing an utter end` |
| `NAM 2:1` | `OLV` | De-echo ESV/KJV `upon the mountains ... Keep your festivals, O Judah; fulfill your vows` | `Look—over the mountain ridges come the feet of a herald, / announcing peace! / Celebrate your pilgrim feasts, Judah, and pay your vows; / the wicked foe will never cross through you again—he is cut off completely.` |
| `NAM 2:2` | `OLV` | Fidelity / withheld naming (note at `2:9` states Nineveh is not named between `1:1` and `2:9`) | Removed premature `, Nineveh` from `OLV` (`against your face!`) |
| `NAM 2:9` | `OLV` | Keep MT `וְהֵמָּה נָסִים` distinct from LXX `her waters` | `her people drain away in flight. / “Halt! Halt!” they shout` |
| `NAM 3:2` | `OLV` | De-echo ESV `crack of the whip, and rumble` | `The snap of the whip, / the roar of clattering wheels, / galloping horses, / and leaping chariots!` |
| `NAM 3:3` | `OLV` | De-echo ESV `Horsemen charging, flashing swords, and glittering spears` | `Cavalry rearing, blades ablaze, and spears flashing bright! / Masses of the slain and heavy mounds of dead! / No end to the fallen bodies— / and they stumble over the corpses!` |
| `NAM 3:4` | `OLV` | Fidelity (`מָכַר` = sells, `מִשְׁפָּחוֹת` = clans) & freshness | `endless harlotries of the seductive prostitute, / that mistress of enchantments, / who sells nations by her harlotries / and clans by her sorceries.` |
| `NAM 3:10` | `OLV` | Remove unbracketed `iron` gloss (`זִקִּים` = fetters/chains) | `iron chains` → `chains` |
| `NAM 3:18` | `OLV` | Remove unbracketed `in death` / `in dust` glosses; preserve chilling euphemism | `Your shepherds slumber, king of Assyria; / your nobles lie unmoving. / Your people are scattered along the mountains, / and none can gather them in.` |
| `NAM 3:19` | `OLV` | De-echo ESV `All who hear the news about you clap their hands over you` | `No remedy eases your fracture; / your wound is past healing. / All who hear word of you clap their hands over you— / for over whom has your relentless cruelty not swept?` |

---

## 4. Pass 3 Handoff Notes

- Leave `auditor_model: ""` populated only during Pass 3 sign-off.
- Zero remaining echoes in targeted passages; `JON 4:2` and `NAM 1:3` now harmonize cleanly with `JOL 2:13`.
- All `7` chapters ready for Pass 3 Blind Back-Translation.
