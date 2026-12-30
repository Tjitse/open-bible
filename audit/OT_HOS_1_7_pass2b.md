# Pass 2B Literary & Clean-Room Audit Report — Hosea (`HOS`) 1–7

**Scope:** `HOS 1:1–7:16` (`100` verses, `7` chapters, `1,251` WLC/OSHB tokens)  
**Files Edited:** `translations/ot/HOS/ch_01.json` through `ch_07.json` (`49` verses, `51` tier edits: `48` `OLV`, `3` `ODV`; `0` changes to `OAV`, `exegetical_note`, `brief_HOS.md`, or `glossary_minor_prophets.json`)  
**`auditor_model`:** Left `""` across all `7` chapters for Pass 3.

---

## 1. Automated Gate Verification (Post-Edit)

| Chapter | Verses | `export_bible.audit_ot_chapter` | `YHWH` / `Yahweh` / `Yahweh` | Mode & `\n` Parity | `auditor_model` |
|---:|---:|---|---|---|---:|
| `1` | `9` | `([], [])` | `6 / 6 / 6` | Prose (`0` `\n`) | `""` |
| `2` | `25` | `([], [])` | `4 / 4 / 4` | Poetry (exact parity) | `""` |
| `3` | `5` | `([], [])` | `4 / 4 / 4` | Prose (`0` `\n`) | `""` |
| `4` | `19` | `([], [])` | `5 / 5 / 5` | Poetry (exact parity) | `""` |
| `5` | `15` | `([], [])` | `3 / 3 / 3` | Poetry (exact parity) | `""` |
| `6` | `11` | `([], [])` | `2 / 2 / 2` | Poetry (exact parity) | `""` |
| `7` | `16` | `([], [])` | `1 / 1 / 1` | Poetry (exact parity) | `""` |
| **Total** | **`100`** | **ALL `([], [])`** | **`25 / 25 / 25`** | **100% Pass** | **ALL `""`** |

### Typography, Hygiene & Hard-Lock Matrix
- **All-caps `LORD`:** `0` across all tiers and chapters.
- **ASCII quotes (`'`/`"`):** `0` across all fields (`analytical`, `literary`, `dynamic`, `exegetical_note`).
- **Curly quote balance:** 100% balanced across every chapter and multi-verse speech (`1:4–5`, `1:6–7`, `6:1–3`).
- **`OLV`/`ODV` banned register:** `0` `behold`, `0` `shall`, `0` contractions, `0` single `[...]`, `0` archaicisms (`mirth`, `even as`, `slay` all removed).
- **Formatting hygiene:** `0` stray `*`/`_`, `0` double spaces, `0` leading/trailing whitespace, `0` internal meta-language (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`), all word ratios inside `[0.85, 4.20]`.
- **Intentional Hebrew reduplications (not typos):** `OAV` `I—I` (`1:9`, `2:10`, `5:3`, `5:14`, `7:13`), `OAV` `sin [sin-offering]` (`4:8`), `OLV` `I—I alone` (`5:14`, reflecting MT `אֲנִי אֲנִי`).
- **EV versification tags:** All `25/25` `[EV 1:10]`–`[EV 2:23]` tags verified in `ch_02.json`.
- **Pass 2A & Charter Hard Locks preserved:**
  - `1:6` & `1:9`: no inserted `YHWH`/`Yahweh` (matches MT `וַיֹּאמֶר לוֹ` / `וַיֹּאמֶר`); exact `25/25/25` total.
  - `2:25`: singular `he will say` across all 3 tiers.
  - `5:13`: `King Jareb` across all 3 tiers.
  - `6:10`: K/Q note preserved (`שעריריה` / `שַׁעֲרוּרִיָּה`).
  - `7:9`: `כֹּחַ II H3581` preserved in note.
  - `7:13`: `two occurrences in Hosea` preserved in note.
  - Locked lemmas intact: `חֶסֶד` (`2:21`, `4:1`, `6:4`, `6:6`), `דַּעַת אֱלֹהִים` (`4:1`, `6:6`), `אֱמוּנָה` (`2:22`), `לֹא עַמִּי` (`1:9`, `2:25`), `לֹא רֻחָמָה` (`1:6`, `1:8`, `2:25`).

---

## 2. Itemized Surgical Edits (`49` Verses, `51` Tier Edits)

Primary objective: eliminate verbatim or near-verbatim commercial translation echoes (principally ESV/KJV cadences) in `OLV`, remove remaining archaicisms (`mirth`, `even as`, `slay`), sharpen Hebrew lexical/grammatical fidelity (`2:5` causative Hiphil, `2:11–12` `נָצַל` link, `2:14` collective singulars, `2:17` `מִשָּׁם`, `6:1` sequential rather than telic clause, `6:6` `חָפַצְתִּי`), and tighten `ODV` fidelity (`1:6`, `2:5`, `2:7`).

| Ref | Tier | Rationale | Edit Summary (After) |
|---|---|---|---|
| `1:6` | `OLV` | Remove ESV echo (`to forgive them at all`) | `…that I should ever forgive them.` |
| `1:6` | `ODV` | Tighten infinitive-absolute idiom | `…or ever pardon them.` |
| `2:2` | `OLV` | Freshen ESV cadence; preserve `וְעָלוּ` double meaning | `…will gather as one, / set one leader over themselves, / and rise up out of the land;` |
| `2:5` | `OLV` | Remove archaic `slay` & ESV cadence | `or I will strip her naked, / leave her exposed as on the day of her birth; / I will turn her into a wilderness, / make her like a parched land, and kill her with thirst.` |
| `2:5` | `ODV` | Restore causative Hiphil `וַהֲמִתִּיהָ` (not `let her die`) | `…and kill her with thirst.` |
| `2:7` | `ODV` | Remove ungrounded adjective `fine` (`שִׁקּוּיָי`) | `my olive oil and my drink.` |
| `2:9` | `OLV` | Break ESV 2:7 echo; keep `go and return` | `She will chase after her lovers, yet never overtake them; / she will search for them, yet never find them. / Then she will say, “I will go and return to my first husband, / for I was better off then than now.”` |
| `2:10` | `OLV` | Break verbatim ESV 2:8 echo (`lavished upon her… used for Baal`) | `Yet she did not know that I myself gave her / the grain, the new wine, and the fresh oil, / and multiplied her silver / and gold—which they devoted to Baal.` |
| `2:11` | `OLV` | Break ESV 2:9 echo; align `נָצַל` (`snatch`) with `2:12` | `Therefore I will reclaim my grain when its time comes, / and my new wine at its appointed season; / I will snatch back my wool and my flax, / given to cover her nakedness.` |
| `2:12` | `OLV` | Break ESV 2:10 echo; echo `לְעֵינֵי` & `נָצַל` | `Now I will bare her disgrace before her lovers’ eyes, / and no one will snatch her from my hand.` |
| `2:13` | `OLV` | Remove archaic `mirth` & ESV 2:11 echo; keep MT singulars & `appointed times` | `I will bring all her rejoicing to an end: / her pilgrim festival, her new moon, her Sabbath, and all her appointed times.` |
| `2:14` | `OLV` | Break ESV 2:12 echo; restore MT collective singulars (`גַּפְנָהּ וּתְאֵנָתָהּ`) | `I will devastate her vine and her fig tree, / about which she said, “My hire, given to me by my lovers.” / I will turn them into a wild thicket, / and animals of the field will devour them.` |
| `2:16` | `OLV` | Break ESV 2:14 echo (`allure… speak tenderly`) | `Therefore I myself will woo her, / lead her out into the wilderness, / and speak gently to her heart.` |
| `2:17` | `OLV` | Break ESV 2:15 echo; honor `מִשָּׁם` & `פֶּתַח` | `From there I will restore her vineyards, / and turn the Valley of Achor into a doorway of hope; / there she will answer as in the days of her youth, / as on the day she went up from the land of Egypt.` |
| `2:19` | `OLV` | Break ESV 2:17 echo; differentiate from `ODV` `banish` | `I will take away the names of the Baals from her mouth, / and their names will never be invoked again.` |
| `2:20` | `OLV` | Break ESV 2:18 echo; keep creation triad & `shatter` link to `1:5` | `On that day I will forge a covenant for them / with the wild beasts… / I will shatter bow, sword, and battle from the land, / and let them lie down in safety.` |
| `3:1` | `OLV` | Remove archaic `even as` & ESV cadence; retain 4× `love` & `adulteress` | `“Go, love a woman loved by another man—an adulteress—just as Yahweh loves the people of Israel, though they turn to other gods and love raisin cakes.”` |
| `4:2` | `OLV` | Break verbatim ESV 4:2 echo; restore vivid `נָגָעוּ` (`touches`) | `Cursing, lying, murder, theft, and adultery burst every limit, / and bloodshed touches bloodshed.` |
| `4:3` | `OLV` | Break ESV 4:3 cadence | `Therefore the land mourns, / and all who live in it waste away— / beasts of the field and birds of the heavens alike; / even the fish of the sea are swept off.` |
| `4:4` | `OLV` | Break ESV 4:4 opening echo; keep `רִיב` root echo (`dispute`) | `Yet let no one dispute, and let no one bring reproof, / for your people are like those who dispute with a priest.` |
| `4:6` | `OLV` | Smooth Hebraism (`to me` → `my priest`) | `…from serving as my priest;` |
| `4:8` | `OLV` | Break verbatim ESV 4:8 echo (`greedy for their iniquity`) | `They feed on the sin of my people, / and hunger for their iniquity.` |
| `4:11` | `OLV` | Break ESV 4:11 echo | `Prostitution, wine, and new wine / steal away discernment.` |
| `4:12` | `OLV` | Break ESV 4:12 opening echo | `My people consult a piece of wood, / and their wooden staff answers them;` |
| `4:14` | `OLV` | Break verbatim ESV 4:14 echo; keep `brides` matching `4:13` | `for the men themselves slip off with prostitutes / and offer sacrifices alongside shrine prostitutes— / a people without understanding will tumble down.` |
| `4:17` | `OLV` | Break ESV/KJV echo; reflect `חֲבוּר` (`allied`) | `Ephraim is allied with idols; / let him be!` |
| `4:18` | `OLV` | Break ESV 4:18 echo | `When their drink runs dry, they rush into prostitution; / her rulers passionately love dishonor.` |
| `5:1` | `OLV` | Break ESV 5:1 cadence; sharpen `לָכֶם הַמִּשְׁפָּט` | `Hear this, O priests! / Listen closely, O house of Israel! / Give ear, O royal house—the verdict rests on you! / For you have been a snare at Mizpah, / a net spread wide across Tabor.` |
| `5:14` | `OLV` | Break verbatim ESV 5:14 echo; preserve doubled `אֲנִי אֲנִי` | `I—I alone—will tear and depart; / I will carry off, with no one to rescue.` |
| `5:15` | `OLV` | Break ESV 5:15 echo | `I will depart and return to my place, / until they admit their guilt and seek my face; / when trouble presses them, they will search for me earnestly.` |
| `6:1` | `OLV` | Break verbatim ESV 6:1 echo; reflect emphatic `הוּא` & sequential `וְיִרְפָּאֵנוּ` | `“Come, let us return to Yahweh; / it is he who has torn us, yet he will heal us; / he has struck us, yet he will dress our wounds.` |
| `6:2` | `OLV` | Break verbatim ESV 6:2 echo | `After two days he will restore us to life; / on the third day he will raise us again, / so we may live in his sight.` |
| `6:3` | `OLV` | Break ESV 6:3 echo | `Let us know Yahweh—let us pursue knowing him! / His rising is as certain as the dawn; / he will come to us like the rain, / like the spring rain soaking the earth.”` |
| `6:5` | `OLV` | Break ESV 6:5 echo; preserve `חָצַב` & MT suffix `וּמִשְׁפָּטֶיךָ` | `Therefore I have hewn them down by the prophets, / killed them by the sayings of my mouth, / and judgment against you breaks forth like light.` |
| `6:6` | `OLV` | Break verbatim ESV 6:6 echo; sharpen `חָפַצְתִּי` (`delight in`); retain both locks | `For I delight in steadfast love, not sacrifice, / in the knowledge of God more than burnt offerings.` |
| `6:7` | `OLV` | Break ESV 6:7 echo; keep `בָּגַד` link to `5:7` | `Yet like Adam they broke the covenant; / there they acted treacherously against me.` |
| `6:9` | `OLV` | Break ESV 6:9 echo; align `raiders`/`company` with `6:9` note | `As raiders ambush a traveler, / so a company of priests commit murder on the road to Shechem; / yes, they carry out deliberate outrage.` |
| `7:2` | `OLV` | Sharpen cadence away from ESV 7:2 | `Yet they never reflect in their hearts / that I remember all their wickedness. / Now their own deeds encircle them; they stand before my face.` |
| `7:4` | `OLV` | Break ESV 7:4 echo | `All of them are adulterers, like a blazing oven fired by a baker / who stops stoking the flame / from kneading the dough until it has risen.` |
| `7:5` | `OLV` | Break ESV 7:5 echo; keep `heat of wine` | `On the day of our king, / the officials grew sick with the burning heat of wine; / he reached out his hand to scorners.` |
| `7:6` | `OLV` | Sharpen `בְּאָרְבָּם` (`ambush`); keep MT `אֹפֵהֶם` | `For with hearts like an oven they creep close in ambush; / all night long their baker sleeps; / by morning it burns like a leaping flame.` |
| `7:7` | `OLV` | Break verbatim ESV 7:7 echo | `Every one of them burns hot like an oven, / and they consume their rulers. / All their kings have fallen, / yet not one among them calls out to me.` |
| `7:8` | `OLV` | Break verbatim ESV 7:8 echo; clarify `עֻגָה` (`flatbread`) | `Ephraim mingles among the nations; / Ephraim is a flatbread never turned.` |
| `7:9` | `OLV` | Break ESV 7:9 echo; keep exact double refrain `וְהוּא לֹא יָדָע` | `Foreigners consume his strength, / yet he does not know; / gray hairs too are dusted upon him, / yet he does not know.` |
| `7:10` | `OLV` | Replace archaic `for all this` | `…nor seek him, despite all this.` |
| `7:11` | `OLV` | Break verbatim ESV 7:11 echo | `Ephraim is like a gullible dove, lacking sense, / calling out to Egypt, / flying off to Assyria.` |
| `7:12` | `OLV` | Break ESV 7:12 echo | `Wherever they go, I will cast my net over them; / like birds of the heavens I will pull them down; / I will discipline them as reported to their assembly.` |
| `7:13` | `OLV` | Break verbatim ESV 7:13 echo; honor emphatic `וְאָנֹכִי` | `Woe to them, because they have wandered from me! / Ruin to them, because they have rebelled against me! / I myself would redeem them, / yet they tell lies against me.` |
| `7:14` | `OLV` | Tighten cadence; retain MT `יִתְגּוֹרָרוּ` (`gather`) | `They never cry out to me from the heart / while they wail upon their beds; / over grain and new wine they gather in frenzy, / yet they rebel against me.` |
| `7:15` | `OLV` | Break verbatim ESV 7:15 echo; keep `evil` lock | `Though I disciplined them and made their arms strong, / they plot evil against me.` |
| `7:16` | `OLV` | Break ESV 7:16 echo; keep `Most High` & `רְמִיָּה`/`זַעַם` nuance | `They turn, yet not upward to the Most High; / they have become like a deceitful bow. / Their officials will fall by the sword because of the rage of their tongue; / this will be their mockery in the land of Egypt.` |

---

## 3. Ready for Pass 3

All `7` chapters pass `export_bible.audit_ot_chapter("HOS", ch, src, tr)` with **`([], [])`**, preserve every Pass 2A philological fix and Charter v2.0 lock, read with vivid clean-room prophetic cadence, and retain `auditor_model: ""` for final Pass 3 sign-off.
