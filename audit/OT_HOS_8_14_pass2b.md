# Pass 2B Literary & Clean-Room Audit Report — Hosea (`HOS`) 8–14

**Scope:** `HOS 8:1–14:10` (`97` verses, `7` chapters, `1,180` WLC/OSHB tokens)  
**Files Edited:** `translations/ot/HOS/ch_08.json` through `ch_14.json` (`94` verses, `97` tier edits: `94` `OLV`, `3` `ODV`; `0` edits to `OAV`, `exegetical_note`, `brief_HOS.md`, or `glossary_minor_prophets.json`)  
**`auditor_model`:** Left `""` across all `7` chapters for Pass 3.

---

## 1. Automated Gate Verification (Post-Edit)

| Chapter | Verses | `export_bible.audit_ot_chapter` | `YHWH` / `Yahweh` / `Yahweh` | Mode & `\n` Parity | `auditor_model` |
|---:|---:|---|---|---|---:|
| `8` | `14` | `([], [])` | `2 / 2 / 2` | Poetry (exact parity) | `""` |
| `9` | `17` | `([], [])` | `5 / 5 / 6` | Poetry (exact parity) | `""` |
| `10` | `15` | `([], [])` | `2 / 2 / 3` | Poetry (exact parity) | `""` |
| `11` | `11` | `([], [])` | `2 / 2 / 2` | Poetry (exact parity) | `""` |
| `12` | `15` | `([], [])` | `5 / 5 / 6` | Poetry (exact parity) | `""` |
| `13` | `15` | `([], [])` | `2 / 2 / 2` | Poetry (exact parity) | `""` |
| `14` | `10` | `([], [])` | `3 / 3 / 3` | Poetry (exact parity) | `""` |
| **Total** | **`97`** | **ALL `([], [])`** | **`21 / 21 / 24`** | **97/97 Pass** | **ALL `""`** |

### Typography, Hygiene & Hard-Lock Matrix
- **All-caps `LORD`:** `0` across all tiers and chapters.
- **ASCII quotes (`'`/`"`):** `0` across all fields (`analytical`, `literary`, `dynamic`, `exegetical_note`).
- **Curly quote balance:** 100% balanced across every chapter and multi-verse speech (`14:3–4`).
- **`OLV`/`ODV` banned register:** `0` `behold`, `0` `shall`, `0` contractions, `0` single `[...]`, `0` archaicisms (`slay`, `slayer`, `unto`, `mirth`, `even as`, `for all this`, `for see`, `thus has` — all cleared).
- **Formatting hygiene:** `0` doubled words, `0` stray `*`/`_`, `0` double spaces, `0` leading/trailing spaces, `0` internal meta-language (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`), all word ratios inside `[0.85, 4.20]`.
- **Pass 2A & Charter Hard Locks preserved verbatim:**
  - `H3068`: `21` source = `21 YHWH` (`OAV`), `21 Yahweh` (`OLV`), `24 Yahweh` (`ODV`, including the `3` idiomatic antecedent clarifications at `9:9`, `10:2`, `12:15`).
  - `13:14`: `2× Sheol` across all 3 tiers (`0` *hell*/*grave*); `אֱהִי` rendered `Where?`; untouched in Pass 2B.
  - K/Q (`3` vv / `4` pairs): `8:12` (*Qere* `אֶכְתָּב`/`רֻבֵּי`), `9:16` (*Qere* `בַל`), `10:10` (*Qere* `עוֹנֹתָם`) — all *Qere*-aligned with *Ketiv* notes intact.
  - `11:1`: exact `out of Egypt I called my son` preserved in all 3 tiers.
  - `12:1–15`: EV `11:12–12:14` mappings intact; `12:6` untouched with restored Swete `δὲ` intact.
  - `14:3`: MT `bulls of our lips` preserved in `OLV`.
  - Pass 2A note edits (`8:13`, `9:7`, `9:9`, `12:6`, `14:9`) untouched and verified intact.

---

## 2. Leitmotif Alignment with Certified `HOS 1–7`

| Leitmotif / Hebrew | `HOS 1–7` Certified Form | `HOS 8–14` Alignment Applied |
|---|---|---|
| `זָנָה` (`H2181`) | `play the prostitute` (`OLV`); `acted like / prostituted` (`ODV`) | **`9:1`** updated `OLV` → `played the prostitute`, `ODV` → `prostituted yourself` |
| `חֶסֶד` (`H2617`) | `steadfast love` | Retained in **`10:12`**, **`12:7`** (`OLV`) |
| `שׁוּב` (`H7725`) | `return` / `turn back` | Aligned across **`8:13`, `9:3`, `11:5`, `11:9`, `12:7`, `14:2–3`, `14:5`, `14:8`** |
| `עָבַר בְּרִית` | `broke the covenant` (`6:7`) | **`8:1`** aligned → `broken my covenant` |
| `כַּעֲנַן בֹּקֶר וְכַטַּל מַשְׁכִּים הֹלֵךְ` | `like a morning cloud, / like the dew that vanishes early` (`6:4`) | **`13:3`** `OLV` restored exact echo (`ODV`: `like a morning cloud`), replacing ESV `morning mist` |
| `שׁוּר` (`H7789`) & `פְּרִי` (`H6529`) | Internal `HOS 13–14` callbacks | **`13:7`** (`watch closely`) ↔ **`14:9`** (`watch over him`); **`9:16`** (`fruit`) ↔ **`13:15`** (`bears fruit`) ↔ **`14:9`** (`fruit is found`) |
| `זָנַח` (`H2186`) | Paired irony in `8:3, 5` | Both aligned to `cast off` |
| `8:13` ↔ `9:9` refrain | Almost-verbatim WLC judgment refrain | Both `OLV` lines aligned (`remember their guilt` / `punish their sins`) |

---

## 3. Itemized Surgical Edits (`94` Verses, `97` Tier Edits)

Primary objective: eliminate verbatim or near-verbatim ESV/NIV/KJV/BSB phrasings in `OLV` (with targeted `ODV` fixes at `9:1`, `11:4`, `13:3`), remove remaining archaicisms (`slay`, `slayer`, `for see`, `thus has`), sharpen Hebrew imagery (`10:2` `break the necks of their altars`, `8:8` `a vessel none desires`, `11:8` `My heart turns over within me`, `11:9` `enter the city`), and align Hosean leitmotifs across the whole book.

### Chapter 8 (`13` edits; `8:12` untouched)
- **`8:1` (`OLV`):** Broken ESV `Set the trumpet…` / aligned `6:7` `broken my covenant` → `To your lips with the ram’s horn! / One sweeps down like an eagle on the house of Yahweh, / for they have broken my covenant / and rebelled against my instruction.`
- **`8:2` (`OLV`):** Restored Hebrew word order (`יְדַעֲנוּךָ יִשְׂרָאֵל`) → `To me they cry aloud, / “My God, we know you—we are Israel!”`
- **`8:3` (`OLV`):** Paired `זָנַח` (`cast off`) with `8:5` → `Israel has cast off what is good; / an adversary will pursue him.`
- **`8:4` (`OLV`):** De-echoed ESV → `They enthrone kings, yet not by me; / they install officials, yet without my knowing. / Out of their silver and gold they shaped idols for themselves, / only to be cut down.`
- **`8:5` (`OLV`):** De-echoed ESV; paired `cast off` with `8:3` → `Cast off is your calf, O Samaria! / My fury burns against them. / How long before they prove capable of innocence?`
- **`8:6` (`OLV`):** De-echoed ESV → `For it too comes from Israel: / an artisan crafted it—it is no God! / Yes, the calf of Samaria will be smashed to splinters.`
- **`8:7` (`OLV`, iconic):** De-echoed ESV while preserving `wind`, `whirlwind`, `sprout`/`flour`, and `swallow` (`בָּלַע` link to `8:8`) → `Wind is what they sow, / and whirlwind they will reap! / No head stands on the stalk; no flour comes from the sprout; / even if it yielded any, foreigners would swallow it.`
- **`8:8` (`OLV`):** Restored `חֵפֶץ` nuance → `Israel is swallowed whole; / now among the nations they lie like a vessel none desires.`
- **`8:9` (`OLV`):** De-echoed ESV; echoed `תָּנָה` (`paid`) with `8:10` → `For they have climbed up to Assyria, / a lone wild donkey straying on its own; / Ephraim has paid for lovers.`
- **`8:10` (`OLV`):** De-echoed ESV; kept MT `king of princes` → `Even when they pay off the nations, / now I will gather them in; / soon they will writhe under the burden of the king of princes.`
- **`8:11` (`OLV`):** De-echoed ESV; preserved `sin`/`sinning` double-entendre → `Though Ephraim built altar upon altar to clear away sin, / for him they became altars only for sinning.`
- **`8:13` (`OLV`):** De-echoed ESV; kept `remember their guilt` / `punish their sins` echoing `9:9` → `The sacrifices meant as gifts to me—they butcher meat and eat it, / yet Yahweh takes no delight in them. / Now he will remember their guilt and punish their sins; / back to Egypt they will return!`
- **`8:14` (`OLV`):** De-echoed ESV (`strongholds` → `citadels`) → `Israel forgot his Maker and raised palaces; / Judah heaped up walled cities. / So I will send fire against his cities, / and it will devour her citadels.`

### Chapter 9 (`18` edits: `9:1–17` `OLV`, `9:1` `ODV`)
- **`9:1` (`OLV` & `ODV`):** Aligned `זָנָה` with `HOS 1–7` → `OLV`: `…For you have played the prostitute, turning away from your God; / you have loved a prostitute’s hire on every threshing floor of grain.` | `ODV`: `…for you have prostituted yourself by turning away from your God;…`
- **`9:2` (`OLV`):** Restored vivid `כָּחַשׁ` (`betray`) → `Neither threshing floor nor winepress will nourish them, / and the new wine will betray her.`
- **`9:3` (`OLV`):** De-echoed ESV; kept `return` → `They will no longer live in Yahweh’s land; / instead Ephraim must return to Egypt, / and in Assyria they will eat what is unclean.`
- **`9:4` (`OLV`):** Tightened & captured `נַפְשָׁם` (`appetite`) → `They will pour out no wine offerings to Yahweh, / and their sacrifices will give him no pleasure. / To them these will be like mourners’ bread—all who eat it become unclean; / for their food serves only their own appetite, / never entering the house of Yahweh.`
- **`9:5` (`OLV`):** De-echoed ESV; honored `pilgrim feast` (`חַג`) → `What will you do when the appointed festival arrives, / on the day of Yahweh’s pilgrim feast?`
- **`9:6` (`OLV`):** Removed archaic `For see` & ESV echo → `Even though they flee from ruin, / Egypt will round them up, and Memphis will bury them. / Nettles will claim their treasured silver, / and thorns will choke their tents.`
- **`9:7` (`OLV`):** De-echoed ESV; kept `man of the spirit` → `The days of reckoning have arrived; / the days of repayment are here—Israel will know it! / “The prophet is a fool; the man of the spirit is deranged!”— / all because of the weight of your iniquity and your fierce animosity.`
- **`9:8` (`OLV`):** De-echoed ESV → `Ephraim’s watchman stands beside my God; / as for the prophet, a bird-catcher’s snare waits on every path he treads, / and animosity inside the house of his God.`
- **`9:9` (`OLV`):** De-echoed ESV opening; synced refrain with `8:13` → `They have plunged deep into corruption, just as in the days of Gibeah; / he will remember their guilt; he will punish their sins.`
- **`9:10` (`OLV`):** De-echoed ESV → `Like grapes in the desert I discovered Israel; / like an early fig on the fig tree in its first season I saw your ancestors. / Yet they went to Baal-peor and devoted themselves to Shame, / becoming as loathsome as what they loved.`
- **`9:11` (`OLV`):** Restored Hebrew `מִן` triad → `Like a bird, Ephraim’s glory will take flight— / away from birth, from womb, and from conception!`
- **`9:12` (`OLV`):** De-echoed ESV; kept `bereave` → `Even should they raise their children, / I will bereave them so that none remains. / Yes, woe to them when I turn away from them!`
- **`9:13` (`OLV`):** Removed archaic `slayer` → `Ephraim, as I once looked on Tyre, stands planted in a lush meadow; / yet Ephraim must bring out his sons to the executioner.`
- **`9:14` (`OLV`):** De-echoed ESV → `Give them, O Yahweh—what should you give? / Give them a womb that miscarries, / and breasts gone dry!`
- **`9:15` (`OLV`):** De-echoed ESV → `All their evil lies at Gilgal; there I came to hate them. / Because of their wicked deeds I will cast them out of my house. / I will never love them again; / every one of their officials is a rebel.`
- **`9:16` (`OLV`):** Removed archaic `slay`; kept *Qere* `בַל` & `fruit` pun → `Ephraim is struck down; their root has withered; / no fruit will they yield. / Even if they bear children, / I will put to death the treasured ones of their womb.`
- **`9:17` (`OLV`):** De-echoed ESV → `My God will cast them aside, for they refused to listen to him; / they will drift as wanderers among the nations.`

### Chapter 10 (`15` edits: `10:1–15` `OLV`)
- **`10:1` (`OLV`):** De-echoed ESV → `Israel is a sprawling vine, / bearing fruit only for itself. / As his harvest swelled, he multiplied his altars; / as his land prospered, they adorned their sacred pillars.`
- **`10:2` (`OLV`):** Restored vivid `יַעֲרֹף` (`break the necks of`) → `Their heart is deceitful; / now they must bear their guilt. / He himself will break the necks of their altars and devastate their sacred pillars.`
- **`10:3` (`OLV`):** Smoothed `and as for` & ESV echo → `Soon they will say, “We have no king, / for we have not feared Yahweh— / and even a king, what could he do for us?”`
- **`10:4` (`OLV`):** De-echoed ESV; restored `מִשְׁפָּט` (`judgment`) → `They spout mere words, swear hollow oaths, and seal treaties; / so judgment sprouts like poisonous weeds / across the plowed furrows of the field.`
- **`10:5` (`OLV`):** De-echoed ESV → `Samaria’s people dread for the calf of Beth-aven; / its worshipers mourn for it, and its pagan priests wail— / grieving over its splendor, / because it has gone into exile from them.`
- **`10:6` (`OLV`):** De-echoed ESV; kept `King Jareb` → `The calf itself will be hauled to Assyria / as tribute to King Jareb. / Shame will seize Ephraim, and Israel will be disgraced by his own counsel.`
- **`10:7` (`OLV`):** De-echoed ESV → `Samaria’s king will be cut off, / like a drifting chip upon the water.`
- **`10:8` (`OLV`):** De-echoed ESV opening; kept Luke 23:30 speech → `The high places of Aven—Israel’s sin—will be wiped out; / thorns and thistles will climb across their altars. / Then they will cry to the mountains, “Cover us!” / and to the hills, “Fall upon us!”`
- **`10:9` (`OLV`):** De-echoed ESV → `Since the days of Gibeah you have sinned, O Israel; / there they held their ground. / Will battle not catch up with them in Gibeah, against the children of injustice?`
- **`10:10` (`OLV`):** Bridged `harnessed` to v. 11; kept *Qere* `double guilt` → `As soon as I choose, I will discipline them, / and peoples will gather against them / when they are harnessed to their double guilt.`
- **`10:11` (`OLV`):** De-echoed ESV → `Ephraim was a trained heifer, glad to tread the grain, / and I spared her fine neck; / now I will harness Ephraim— / Judah will plow, and Jacob will harrow for himself.`
- **`10:12` (`OLV`, iconic):** De-echoed ESV while keeping `righteousness`, `steadfast love`, and Hebrew `לָכֶם` (`for you`) → `Sow righteousness for yourselves; / reap as steadfast love measures; / break open your unplowed ground, for now is the time to seek Yahweh, / until he comes and rains down righteousness for you.`
- **`10:13` (`OLV`):** De-echoed ESV → `Instead you plowed wickedness and reaped injustice; / you ate the fruit of falsehood, / trusting in your own path and in the host of your mighty warriors.`
- **`10:14` (`OLV`):** De-echoed ESV → `So the roar of battle will surge among your peoples, / and every fortress of yours will be laid waste, / just as Shalman ruined Beth-arbel in the day of war, / when mothers were shattered beside their children.`
- **`10:15` (`OLV`):** Removed archaic `Thus has` & ESV echo → `This is what Bethel has brought upon you, / because of the depth of your evil; / when dawn breaks, the king of Israel will be utterly cut off.`

### Chapter 11 (`12` edits: `11:1–11` `OLV`, `11:4` `ODV`)
- **`11:1` (`OLV`, lock):** Preserved exact `out of Egypt I called my son`; de-echoed ESV line 1 → `When Israel was young, I loved him, / and out of Egypt I called my son.`
- **`11:2` (`OLV`):** De-echoed ESV → `The more they were summoned, the farther they drifted away; / they went on sacrificing to the Baals and offering incense to carved images.`
- **`11:3` (`OLV`):** De-echoed ESV; preserved MT 3ms `their arms` matching note → `Yet I myself taught Ephraim to walk, / lifting them up by their arms; / still they never knew that I healed them.`
- **`11:4` (`OLV` & `ODV`, iconic):** Broke ESV/NIV `cords of human kindness, bands of love` → `OLV`: `With ropes of human tenderness I drew them, / with ties of love. / I was to them like one who lifts a yoke off their jaws; / I stooped down low and fed him.` | `ODV`: `I drew them with human cords of gentleness, / with ties of tender love.…`
- **`11:5` (`OLV`):** De-echoed ESV; omitted ungrounded `to me` in MT → `Back to the land of Egypt he will not return; / Assyria instead will be his king, / because they refused to turn back.`
- **`11:6` (`OLV`):** Tightened cadence → `A sword will whirl through his cities, / consume his gate-bars, / and devour them for all their scheming.`
- **`11:7` (`OLV`):** De-echoed ESV → `My people cling stubbornly to drifting from me; / though called upward to the Most High, / not a single one will rise up.`
- **`11:8` (`OLV`, iconic):** Broke verbatim ESV; restored literal `נֶהְפַּךְ` (`turns over`) → `How could I surrender you, O Ephraim? / How could I abandon you, O Israel? / How could I make you like Admah, or set you like Zeboiim? / My heart turns over within me; all my compassion burns warm!`
- **`11:9` (`OLV`, iconic):** De-echoed ESV; honored MT `בְּעִיר` (`enter the city`) → `I will not vent the heat of my anger; / I will not turn back to ruin Ephraim. / For I am God and not a mortal, / the Holy One among you—I will not enter the city.`
- **`11:10` (`OLV`):** De-echoed ESV → `They will follow after Yahweh, who roars like a lion; / indeed, when he lets out his roar, / his children will hurry trembling from the west.`
- **`11:11` (`OLV`):** De-echoed ESV → `They will flutter trembling like birds out of Egypt, / like doves out of the land of Assyria; / and I will bring them home to dwell in their houses, declares Yahweh.`

### Chapter 12 (`14` edits: `12:1–5, 7–15` `OLV`; `12:6` untouched)
- **`12:1`–`12:5` (`OLV`):** Systematic de-echo of ESV `11:12–12:4` (aligned `lawsuit` in `12:3` with `4:1`; kept MT ambiguous 3ms `he met him` in `12:5`).
- **`12:7` (`OLV`):** De-echoed ESV `12:6`; retained `return`, `steadfast love`, `justice` → `As for you, return to your God; / guard steadfast love and justice, / and keep hoping in your God always.`
- **`12:8`–`12:15` (`OLV`):** Systematic de-echo of ESV `12:7–14` (`12:8` `rigged scales… extortion is what he loves!`; `12:10` synced `from the land of Egypt` with `13:4`; `12:15` kept `his Lord` for `H136`).

### Chapter 13 (`15` edits: `13:1–13, 15` `OLV`, `13:3` `ODV`; `13:14` untouched)
- **`13:1`–`13:2` (`OLV`):** De-echoed ESV.
- **`13:3` (`OLV` & `ODV`):** Restored exact `6:4` intra-book echo (`like a morning cloud, / like the dew that vanishes early` in `OLV`; `like a morning cloud` in `ODV`), breaking ESV `morning mist`.
- **`13:4`–`13:6` (`OLV`):** De-echoed ESV; preserved covenant `knew you` in `13:5`.
- **`13:7` (`OLV`):** De-echoed ESV; preserved `שׁוּר` (`watch closely`) anticipating `14:9` reversal.
- **`13:8`–`13:13` (`OLV`):** De-echoed ESV; preserved `unwise son` (`13:13`, contrasting `14:10`), gnomic `grant… snatch` (`13:11`).
- **`13:14`:** Untouched — `2× Sheol` & `אֱהִי` (`Where?`) lock preserved verbatim across all 3 tiers.
- **`13:15` (`OLV`):** De-echoed ESV; restored `אֶפְרַיִם`/`יַפְרִיא` pun (`bears fruit`) & `treasured vessel`.

### Chapter 14 (`10` edits: `14:1–10` `OLV`)
- **`14:1` (`OLV`):** De-echoed ESV `13:16` → `Samaria must bear her guilt, for she defied her God; / by the sword her people will fall— / their infants shattered, and their pregnant women ripped open.`
- **`14:2` (`OLV`):** Restored `עַד` (`all the way to`) & echoed `stumble` (`14:10`) → `Return, O Israel, all the way to Yahweh your God, / for you stumbled through your own guilt!`
- **`14:3` (`OLV`, lock):** Preserved MT `bulls of our lips`; de-echoed ESV → `Bring words with you and return to Yahweh; / say to him, “Lift away all guilt; / accept what is good, / and let us render the bulls of our lips.`
- **`14:4` (`OLV`):** De-echoed ESV; preserved `רָחַם` (`shown compassion`) → `Assyria cannot save us; we will not mount warhorses; / never again will we call the work of our hands ‘Our God’— / for in you the orphan is shown compassion.”`
- **`14:5` (`OLV`):** De-echoed ESV; echoed `שׁוּב` (`turned back`) → `I will heal their waywardness; / freely I will love them, / for my anger has turned back from them.`
- **`14:6`–`14:8` (`OLV`):** De-echoed ESV; preserved the lyrical 3× `like Lebanon` refrain and `14:8` construct `Those who live in his shade`.
- **`14:9` (`OLV`):** De-echoed ESV; restored `שׁוּר` callback (`watch over him`) & `אֶפְרַיִם`/`פֶּרְיְךָ` pun (`from me your fruit is found`) → `Ephraim asks, “What have I to do with idols anymore?” / I myself answer him and watch over him. / I am like a lush green cypress; / from me your fruit is found.`
- **`14:10` (`OLV`):** De-echoed ESV; restored Hebrew rhetorical questions & `יְשָׁרִים` (`Straight`) → `Who is wise enough to grasp these things? / Who is discerning enough to know them? / Straight are the ways of Yahweh: / the righteous walk in them, while rebels stumble along them.`

---

## 4. Ready for Pass 3

All `7` chapters (`ch_08.json`–`ch_14.json`) pass `export_bible.audit_ot_chapter("HOS", ch, src, tr)` with **`([], [])`**, preserve every Pass 2A philological fix and Charter v2.0 hard lock, achieve crisp clean-room Hosean cadence aligned with certified `HOS 1–7`, and retain `auditor_model: ""` for final Pass 3 sign-off.
