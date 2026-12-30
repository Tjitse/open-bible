# Pass 2B Literary / Clean-Room Audit Report — Amos (`AMO`) 6–9 + Obadiah (`OBA`) 1

- **Scope:** `AMO 6–9` (`60` vv) + `OBA 1` (`21` vv) = **`5` chapters, `81` verses**
- **Role:** Pass 2B Literary / Clean-Room Auditor (`auditor_model` intentionally left `""` across all `5` files for Pass 3)
- **Files Edited:** `translations/ot/AMO/ch_06.json`, `ch_07.json`, `ch_08.json`, `ch_09.json`, `translations/ot/OBA/ch_01.json` (**`30` surgical edits / `32` tier refinements** across `AMO 6–9` and `OBA 1`; `0` `exegetical_note` changes so all Pass 2A note fixes remain intact)

---

## 1. Automated Gate Verification (Post-Edit)

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("AMO", 6..9)` | **`([], [])`** on all `4` chapters |
| `export_bible.audit_ot_chapter("OBA", 1)` | **`([], [])`** |
| `verify_minor_prophets.verify_book("AMO")` | `0` non-auditor issues, `0` warnings; `h3068=60`, `h3069=21`, `oav_yhwh=81`, `olv_yahweh=81`, `odv_yahweh=81`, `poetry=124`, `sheol_ok=1`, `kq_ok=3/3`, `auditor_ok=5` (`AMO 6–9` only list `missing auditor_model`) |
| `verify_minor_prophets.verify_book("OBA")` | `0` non-auditor issues, `0` warnings; `h3068=6`, `h3069=1`, `oav_yhwh=7`, `olv_yahweh=7`, `odv_yahweh=7`, `poetry=21`, `sheol_ok=0`, `kq_ok=1/1`, `auditor_ok=0` (`OBA 1` only lists `missing auditor_model`) |
| `auditor_model` on audited files | **`""`** on all `5` files |
| Straight ASCII quotes (`'`/`"`) | **`0`** across all tiers, pericopes, and notes |
| Curly quote balance (double & nested single, excl. possessives) | **`100%` balanced** across all `5` ch × `3` tiers (`15/15`) |
| `OLV`/`ODV` banned tokens (`behold`, `shall`, `LORD`, contractions, `[...]`) | **`0`** (`harvester’s` and `heart’s` are possessives) |
| `OAV` all-caps `LORD` / doubled words / stray `*`/`_` | **`0`** |
| Internal meta-language in `exegetical_note` (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`) | **`0`** |
| Poetic line parity (`\n` count across 3 tiers) & prose/poetry mode | **`100%` pass** (`AMO 6` & `OBA 1` poetry; `AMO 7, 8:1–3, 9:1` prose) |
| Word ratio bounds `[0.85, 4.20]` | **`100%` pass** (highest dynamic ratio `AMO 6:3` at `3.67`, `AMO 8:6` at `3.56`, `AMO 9:2` at `3.45`) |

---

## 2. Hard Locks & Pass 2A Preservation Check

| Lock / Fix | Status |
|---|---|
| `AMO 8:5` `OAV` `pass` (Pass 2A fix) | **PRESERVED** |
| `OBA 1:11` `ODV` `Jacob’s wealth ... his gates ... divide up Jerusalem` (Pass 2A fix) | **PRESERVED** |
| All `6` Pass 2A `exegetical_note` fixes (`AMO 6:7, 6:10, 7:1, 9:9, 9:12; OBA 1:13`) | **PRESERVED** (`0` note edits made) |
| Compound `אֲדֹנָי יְהוִה` (`H136+H3069`): `13/13` in `AMO 6–9` + `1/1` in `OBA 1:1` | **PASS (`14/14`)** |
| `AMO 9:2` `Sheol` across all 3 tiers (`H7585`) | **PASS (`3/3`)** |
| K/Q notes (`AMO 8:4, 8:8, 9:6; OBA 1:11`) | **PASS (`4/4`)** |

---

## 3. Itemized Clean-Room & Literary Refinements (`30` Verses / `32` Tier Edits)

### Amos 6 (`ch_06.json` — `10` vv)
| Ref | Tier(s) | Commercial/Style Issue Found | Fresh Edit Applied |
|---|---|---|---|
| `AMO 6:1` | `OLV` | ESV/NIV echo (`feel secure on Mount Samaria ... notable leaders ... foremost of the nations ... to whom the house of Israel comes`) | `Woe to the carefree resting in Zion, / and those relying on Samaria’s ridge— / the titled notables of the chief of nations, / whom the house of Israel approaches!` |
| `AMO 6:2` | `OLV` | Verbatim ESV (`is their territory greater than your territory?`) | `...move on from there... descend... / are you better than those kingdoms, / or is their domain broader than your own?` |
| `AMO 6:3` | `OLV` | NIV/BSB/ESV splice (`put off the day of disaster ... bring near a reign of violence`) | `You who thrust aside the day of ruin, / yet usher in a seat of violence;` (also restores literal `שֶׁבֶת`) |
| `AMO 6:4` | `OLV` | KJV Luke 15 echo (`fatted calves`) | `and calves straight from the fattening stall;` (sharper `מַרְבֵּק`) |
| `AMO 6:5` | `OLV` | ESV echo (`to the sound of the harp`) | `who strum idle tunes to the voice of the harp / and fancy themselves like David, devising instruments of song;` (mirrors `עַל־פִּי`) |
| `AMO 6:6` | `OLV`, `ODV` | NIV (`drink wine by the bowlful`) + ESV (`anoint themselves with the finest oils ... grieve over the ruin of Joseph`); unattested `coming` in `ODV` | `OLV`: `who drain wine from wide basins / and rub themselves with the choicest oils, / yet feel no ache for the shattering of Joseph.` · `ODV`: `...over the shattering of Joseph.` |
| `AMO 6:7` | `OLV` | ESV echo (`will pass away`); muted `בְּרֹאשׁ` / `סָר` / `סְרוּחִים` pun | `Therefore they will now march at the head of the exiles, / and the revelry of those who sprawl will vanish.` |
| `AMO 6:8` | `OLV` | ESV echo (`I abhor the pride of Jacob ... deliver up the city`) | `“I loathe the pride of Jacob / and despise his citadels; / I will surrender the city and all that fills it.”` |
| `AMO 6:12` | `OLV` | Verbatim ESV (`turned justice into poison and the fruit of righteousness into wormwood`) | `Yet you have warped justice into venom / and the fruit of righteousness into wormwood—` (`justice` & `righteousness` preserved) |
| `AMO 6:13` | `OLV` | ESV echo (`Have we not by our own strength captured Karnaim for ourselves?`) | `you who boast over Lo-debar, / who claim, “Was it not by our own might / that we took Karnaim for ourselves?”` |

### Amos 7 (`ch_07.json` — `3` vv)
| Ref | Tier(s) | Commercial/Style Issue Found | Fresh Edit Applied |
|---|---|---|---|
| `AMO 7:13` | `OLV` | Tautology (`a royal temple of the kingdom`) | `a temple of the realm.”` |
| `AMO 7:14` | `OLV` | Verbatim ESV (`a dresser of sycamore figs`) | `“I am no prophet, nor am I a prophet’s son; I am a herdsman, and I tend sycamore figs.` |
| `AMO 7:15` | `OLV`, `ODV` | ESV echo (`took me from following the flock, and ... said to me`) in `OLV`; `tending` repeat from `7:14` in `ODV` | `OLV`: `Yet Yahweh took me from behind the flock, and Yahweh spoke to me, ‘Go, prophesy to my people Israel.’` · `ODV`: `...from watching over the flock...` |

### Amos 8 (`ch_08.json` — `3` vv)
| Ref | Tier(s) | Commercial/Style Issue Found | Fresh Edit Applied |
|---|---|---|---|
| `AMO 8:9` | `OLV` | Verbatim ESV (`make the sun go down at noon and darken the earth in broad daylight`) | `I will sink the sun at midday / and darken the earth on a day of light.` (restores `בְּיוֹם אוֹר`) |
| `AMO 8:11` | `OLV` | ESV/NIV/BSB echo (`the days are coming ... send a famine ... not a famine for bread, nor a thirst for water, but a famine for hearing the words of Yahweh`) | `Look, days are coming—declares the Lord Yahweh— / when I will loose a famine across the land: / not hunger for bread, nor thirst for water, / but starving to hear the words of Yahweh.` |
| `AMO 8:12` | `OLV` | ESV/KJV echo (`roaming to and fro to seek the word of Yahweh, yet they will not find it`) | `They will stagger from sea to sea, / and reel from north across to east, / racing frantically in search of Yahweh’s word, yet finding none.` |

### Amos 9 (`ch_09.json` — `4` vv)
| Ref | Tier(s) | Commercial/Style Issue Found | Fresh Edit Applied |
|---|---|---|---|
| `AMO 9:11` | `OLV` | Verbatim ESV/BSB (`raise up its ruins, and rebuild it as in the days of old`) | `“On that day I will raise up / the collapsing booth of David— / wall up its breaches, lift up its ruins, / and build it anew as in days long ago,` (honors active participle `הַנֹּפֶלֶת`) |
| `AMO 9:12` | `OLV` | ESV echo (`who does this`) | `who accomplishes this.` (`remnant` & `my name is called` preserved) |
| `AMO 9:13` | `OLV` | Nearly verbatim ESV/BSB (`plowman will overtake the reaper ... treader of grapes the one who sows the seed; the mountains will drip with sweet wine, and all the hills will flow with it`) | `“Look, days are coming,” declares Yahweh, / “when the plowman catches the harvester’s heels, / and the grape-treader crowds the one drawing out seed; / sweet wine will run from the mountains, / and every hill will melt and flow.` (restores `9:5` `מוּג` callback!) |
| `AMO 9:14` | `OLV` | ESV echo (`rebuild the ruined cities ... plant vineyards and drink their wine`) | `...rebuild desolated cities and settle within them; / they will plant vineyards and drink their own wine, / and cultivate gardens and eat their fruit.` |

### Obadiah 1 (`ch_01.json` — `10` vv)
| Ref | Tier(s) | Commercial/Style Issue Found | Fresh Edit Applied |
|---|---|---|---|
| `OBA 1:1` | `OLV` | ESV echo (`Thus says ... concerning Edom: We have heard a report ... rise up against her for battle!`) | `So speaks the Lord Yahweh concerning Edom: / We have heard word from Yahweh, / and an envoy has been dispatched among the nations: / “Up! Let us rise against her for war!”` (preserves `קוּמוּ וְנָקוּמָה` pun) |
| `OBA 1:2` | `OLV` | ESV echo (`I will make you small among the nations; you will be utterly despised`) | `“Look, I have made you small among the nations; / you are deeply despised!` (honors prophetic perfect `נְתַתִּיךָ`) |
| `OBA 1:3` | `OLV` | ESV/KJV/BSB echo (`clefts of the rock ... bring me down to the ground`) | `Your heart’s arrogance has deceived you, / you who lodge in the fissures of the cliff, / whose dwelling stands high aloft, / saying in your heart, ‘Who can bring me down to earth?’` |
| `OBA 1:4` | `OLV` | **100% verbatim ESV** (`Though you soar aloft like the eagle ... though your nest is set among the stars, from there I will bring you down`) | `Though you climb high like the eagle, / and though your nest rests between the stars, / from there I will pull you down,” declares Yahweh.` |
| `OBA 1:6` | `OLV` | ESV echo (`How Esau has been pillaged`) | `How Esau has been searched through, / his secret treasures uncovered!` |
| `OBA 1:10` | `OLV` | Minor ESV echo (`shame will cover you`) | `shame will cloak you, and you will be cut off forever.` |
| `OBA 1:15` | `OLV` | Nearly verbatim ESV (`Day of Yahweh is near upon all the nations! As you have done, it will be done to you; your deeds will return upon your own head`) | `For the Day of Yahweh draws near against all the nations! / Just as you acted, so will it be done to you; / your own dealing will return upon your head.` |
| `OBA 1:16` | `OLV` | ESV echo (`drink continually ... become as though they had never been`) | `...so all the nations will drink endlessly; / they will drink and gulp it down, / and be as if they never were.` |
| `OBA 1:19` | `OLV` | ESV rhythm & `territory of ... territory of` repeat | `Those of the Negev will possess Mount Esau, / and those of the Shephelah, the Philistine territory; / they will possess the open land of Ephraim and Samaria, / and Benjamin will hold Gilead.` |
| `OBA 1:20` | `OLV` | Modern-historical `Phoenicia` obscured Hebrew `כְּנַעֲנִים` | `will possess the Canaanite lands as far as Zarephath;` |

---

**Pass 2B Verdict:** **CLEAN-ROOM & LITERARY READY FOR PASS 3** (`auditor_model` remains `""` on `AMO 6–9` and `OBA 1`).
