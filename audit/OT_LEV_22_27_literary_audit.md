# Wave L2 Pass 2B — Literary, Clean-Room & Register Audit: Leviticus 22–27

- **Corpus & Scope:** `LEV 22–27` (6 chapters, **235 verses**, **3,059 WLC/OSHB tokens** — **FINAL Leviticus literary audit**, completing all 859 verses / 11,950 tokens of Leviticus!)
- **Governance & Inputs Cross-Checked:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/LEV/brief_16_27.md`, `data/ot/glossary_pentateuch.json` (146 locked entries, unmodified), `exports/audit/OT_LEV_22_27_fidelity_audit.md` (both Pass 2A `exegetical_note` fixes — `22:25` and `25:10` — verified intact!), and `LEV 1–21` speech-intro & idiom harmonization
- **Files Modified:** `translations/ot/LEV/ch_22.json`–`ch_27.json` (**46 surgical edits total**: `45` `OLV`, `1` `ODV`, `0` `OAV`, `0` `exegetical_note`)
- **`auditor_model` Field:** Left empty (`""`) across all 6 chapter JSONs (to be populated after Pass 3)
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`LEV 22–27`)

---

## 1. Edit Count Summary by Chapter & Tier

| Chapter | Verses | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | Automated Gate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ch_22.json`** | 33 | 0 | 6 | 0 | 0 | **6** | **`0 / 0`** |
| **`ch_23.json`** | 44 | 0 | 9 | 0 | 0 | **9** | **`0 / 0`** |
| **`ch_24.json`** | 23 | 0 | 4 | 0 | 0 | **4** | **`0 / 0`** |
| **`ch_25.json`** | 55 | 0 | 4 | 0 | 0 | **4** | **`0 / 0`** |
| **`ch_26.json`** | 46 | 0 | 15 | 1 | 0 | **16** | **`0 / 0`** |
| **`ch_27.json`** | 34 | 0 | 7 | 0 | 0 | **7** | **`0 / 0`** |
| **TOTAL** | **235** | **0** | **45** | **1** | **0** | **46** | **`0 / 0`** |

---

## 2. Key Literary, Clean-Room & Register Catches

1. **Speech-Intro Formula Harmonization with `LEV 1–21` (15 edits across `OLV`):** Eliminated every residual `, saying:` / `, saying,` formula (`22:1, 17, 26`; `23:1, 9, 23, 24, 26, 33, 34`; `24:1, 13, 15`; `25:1`; `27:1` — `23:24, 34` and `24:15` harmonized to `: ‘` matching `LEV 4:2, 6:18, 7:23, 7:29, 9:3, 11:2, 12:2, 21:17`; all 11 five-token `וַיְדַבֵּר יְהוָה אֶל־מֹשֶׁה לֵּאמֹר` intros harmonized to **`Then Yahweh spoke to Moses:`** = `5w/5t = 1.00`, matching all 20 parallel intros in `LEV 1–21`; `25:1` harmonized to **`Yahweh spoke to Moses on Mount Sinai:`** = `7w/7t = 1.00`, matching `ODV`). Zero residual `saying` remains in `OLV` or `ODV` across `LEV 22–27`.
2. **Major Clean-Room De-Echoing of ESV Phrase Memory (especially `LEV 23`, `25`, `26`, `27`):** Rewrote multi-clause sequences that echoed ESV closely/verbatim while sharpening Hebrew fidelity:
   - **`23:40` (Four Species):** Broke 21-word ESV string (*fruit of splendid trees, branches of palm trees, and boughs of leafy trees and willows of the brook*).
   - **`26:5` (`נָשַׂג` Hiphil):** Restored vivid Hebrew **`overtake`** instead of flattened `last until ... last until`.
   - **`26:10`:** Replaced 12-word verbatim ESV echo (*eat old store long kept, and you shall clear out the old to make way for the new*) with tight rendering of `יָשָׁן מִפְּנֵי חָדָשׁ תּוֹצִיאוּ`.
   - **`26:22, 25, 26, 30, 32, 36, 37, 40, 44`:** Broke heavy ESV clustering in the Covenant Curses & Mercy Climax — including **`26:26`** (*dole out your bread again by weight; and you shall eat and not be satisfied* → retains Hebrew `staff of bread` metaphor!), **`26:30`** (22-word echo → sharper `פֶּגֶר` *corpses / lifeless frames* pun), **`26:32`**, **`26:36`** (restores Hebrew `יִרְדֹּף` *shall chase them*), **`26:37`**, **`26:40`**, and **`26:44`** (28-word verbatim ESV echo!).
   - **`23:3`**, **`23:24`**, **`24:12`**, **`25:8`**, **`26:6`**, **`27:10`**, **`27:14`:** Tightened subtle ESV cadences into crisp, original Open Bible prose.
3. **Register, Archaism & Hebraism Cleanup:** Removed `thereby` (`22:9`, `26:15`), `in the midst of` (`22:32` → *treated as holy among*, sharpening Niphal `וְנִקְדַּשְׁתִּי`!), `so as to` (`22:8`, `26:44` `OLV` & `ODV`), archaic `should be` (`24:12`), `by these means` (`25:54`), `pine away` (`26:16`, `26:39`), `dole out` (`26:26`), `yet for all that` / `utterly` / `neither` (`26:44`), and unsupported `therefore` (`22:9`). Harmonized `27:17, 18, 23, 24` **`Year of Jubilee`** capitalization with `LEV 25` and `ODV`.
   - *Verified `LEV 1–21` harmonizations intentionally retained:* `keep my charge` (`22:9`, matching `8:35; 18:30`), `right up to its edge` (`23:22`, matching `19:9`), and `in perpetuity` (`25:23, 30`, matching `brief_16_27.md` §5.8).

---

## 3. Complete Itemized Surgical Edits (`46` Total)

### `ch_22.json` (6 edits — `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `LEV 22:1` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`, zero `saying:`). |
| `LEV 22:8` | `OLV` | `...so as to make himself unclean by it.` | `...and make himself unclean by it.` | Removes stiff `so as to`. |
| `LEV 22:9` | `OLV` | `They shall therefore keep my charge, so that they do not bear sin because of it and die thereby when they profane it. I am Yahweh who sanctifies them.` | `They shall keep my charge, so that they do not incur sin on account of it and die for profaning it. I am Yahweh who sanctifies them.` | Drops unsupported `therefore`, archaic `thereby`, and ESV echo; retains `keep my charge` (`LEV 8:35; 18:30`). |
| `LEV 22:17` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 22:26` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 22:32` | `OLV` | `...that I may be sanctified in the midst of the people of Israel.` | `...that I may be treated as holy among the people of Israel.` | Eliminates wooden Hebraism `in the midst of`; sharpens Niphal `וְנִקְדַּשְׁתִּי`. |

### `ch_23.json` (9 edits — `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `LEV 23:1` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 23:3` | `OLV` | `Six days shall work be done, but on the seventh day is a Sabbath of solemn rest, a holy convocation.` | `For six days work may be done, but the seventh day is a Sabbath of solemn rest, a holy convocation.` | Breaks ESV opening echo; preserves Tier 1 `no work at all` lock. |
| `LEV 23:9` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 23:23` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 23:24` | `OLV` | `“Speak to the people of Israel, saying, ‘In the seventh month, on the first day of the month, you shall observe a solemn rest, a memorial proclaimed with trumpet blasts, a holy convocation.` | `“Speak to the people of Israel: ‘In the seventh month, on the first day of the month, you shall observe a solemn rest, a memorial marked by trumpet blasts, a holy convocation.` | Harmonizes intro with `LEV 4:2…21:17`; breaks ESV `memorial proclaimed with` echo. |
| `LEV 23:26` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 23:33` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 23:34` | `OLV` | `“Speak to the people of Israel, saying, ‘On the fifteenth day of this seventh month and for seven days is the Festival of Booths to Yahweh.` | `“Speak to the people of Israel: ‘On the fifteenth day of this seventh month begins the Festival of Booths to Yahweh, for seven days.` | Harmonizes intro with `LEV 4:2…21:17`; smooths awkward `and for seven days is`. |
| `LEV 23:40` | `OLV` | `And you shall take for yourselves on the first day the fruit of splendid trees, branches of palm trees, and boughs of leafy trees and willows of the brook,` | `On the first day you shall take the fruit of majestic trees, palm branches, boughs of thick-foliaged trees, and willows beside the stream,` | Breaks 21-word ESV echo while retaining Four Species concrete imagery. |

### `ch_24.json` (4 edits — `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `LEV 24:1` | `OLV` | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`, matches `ODV` & `LEV 1–21`). |
| `LEV 24:12` | `OLV` | `They put him in custody until a decision should be made clear to them by the command of Yahweh.` | `They placed him under guard until the ruling was made clear to them by the word of Yahweh.` | Eliminates archaic `should be` and ESV `in custody` echo; retains `פִּי יְהוָה`. |
| `LEV 24:13` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 24:15` | `OLV` | `And speak to the people of Israel, saying, ‘Whoever curses his God shall bear his sin.` | `And speak to the people of Israel: ‘Whoever curses his God shall bear his sin.` | Harmonizes secondary intro with `LEV 9:3`, zero `saying,`. |

### `ch_25.json` (4 edits — `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `LEV 25:1` | `OLV` | `Yahweh spoke to Moses on Mount Sinai, saying:` | `Yahweh spoke to Moses on Mount Sinai:` | Drops `, saying:` (`7w/7t = 1.00`, matches `ODV`). |
| `LEV 25:8` | `OLV` | `You shall count off seven weeks of years, seven times seven years, so that the period of the seven weeks of years gives you forty-nine years.` | `You shall count off seven weeks of years—seven years seven times—so that the span of those seven weeks of years totals forty-nine years.` | Breaks ESV `the period of … gives you` echo; keeps `weeks of years`. |
| `LEV 25:51` | `OLV` | `If many years still remain, he shall pay back for his redemption in proportion to them out of his purchase price.` | `If many years remain, he shall repay his redemption price from his purchase money in proportion to them.` | Tightens word order; drops awkward `pay back for his redemption`. |
| `LEV 25:54` | `OLV` | `And if he is not redeemed by these means, then he and his children with him shall be released in the Year of Jubilee.` | `If he is not redeemed in any of these ways, then he and his children with him shall be released in the Year of Jubilee.` | Removes stiff `by these means`. |

### `ch_26.json` (16 edits — `15` `OLV`, `1` `ODV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `LEV 26:5` | `OLV` | `Your threshing shall last until the grape harvest, and the grape harvest shall last until the time of sowing; you shall eat your bread to the full and dwell securely in your land.` | `Your threshing shall overtake the grape harvest, and the grape harvest shall overtake the sowing; you shall eat your bread to the full and live securely in your land.` | Restores vivid Hebrew `נָשַׂג` (*overtake*); breaks ESV echo. |
| `LEV 26:6` | `OLV` | `I will grant peace in the land, and you shall lie down with no one to make you afraid. I will rid the land of harmful wild beasts, and no sword shall pass through your land.` | `I will establish peace in the land, and you shall lie down with none to frighten you. I will clear harmful wild animals from the land, and no sword shall sweep through your land.` | Clean-room cadence while keeping concrete land/sword imagery. |
| `LEV 26:10` | `OLV` | `You shall eat old store long kept, and you shall clear out the old to make way for the new.` | `You shall still eat grain long stored away, and clear out the old before the new.` | Eliminates 12-word verbatim ESV echo. |
| `LEV 26:15` | `OLV` | `...thereby breaking my covenant,` | `...and so break my covenant,` | Removes archaic `thereby`. |
| `LEV 26:16` | `OLV` | `...that waste the eyes and cause life to pine away.` | `...that dim the eyes and drain away life.` | Removes archaic `pine away` and `waste`/`wasting` echo. |
| `LEV 26:22` | `OLV` | `I will let loose the wild beasts against you, which shall bereave you of your children and destroy your livestock and make you few in number, so that your roads shall become deserted.` | `I will release wild animals among you to strip you of your children, cut down your livestock, and reduce your numbers, until your roads lie empty.` | Breaks 22-word near-verbatim ESV echo. |
| `LEV 26:25` | `OLV` | `I will bring a sword upon you that shall execute vengeance for the covenant. And if you gather within your cities, I will send pestilence among you, and you shall be delivered into the hand of the enemy.` | `I will bring upon you a sword to avenge the broken covenant. When you huddle inside your cities, I will send plague among you, and you shall be handed over to your enemy.` | Breaks ESV `execute vengeance for the covenant` echo; brisk dramatic prose. |
| `LEV 26:26` | `OLV` | `When I break your staff of bread, ten women shall bake your bread in a single oven and shall dole out your bread again by weight; and you shall eat and not be satisfied.` | `When I break your staff of bread, ten women shall bake your bread in a single oven and ration it back to you by weight; you shall eat, yet never be full.` | Eliminates verbatim ESV `dole out your bread again by weight`; preserves `staff of bread`. |
| `LEV 26:30` | `OLV` | `I will destroy your high places and cut down your incense altars and cast your dead bodies upon the dead bodies of your idols, and my soul shall abhor you.` | `I will ruin your high places, shatter your incense altars, and hurl your corpses upon the lifeless frames of your idols; my soul shall abhor you.` | Eliminates 22-word ESV echo; sharpens `פֶּגֶר` pun. |
| `LEV 26:32` | `OLV` | `And I myself will devastate the land, so that your enemies who settle in it shall be appalled at it.` | `I myself will lay the land desolate, until even the enemies who occupy it stand appalled.` | Eliminates verbatim ESV echo. |
| `LEV 26:36` | `OLV` | `And as for those of you who are left, I will send faintness into their hearts in the lands of their enemies; the sound of a driven leaf shall put them to flight, and they shall flee as one flees from the sword, and they shall fall when no one pursues.` | `As for those who survive among you, I will put dread into their hearts in the lands of their enemies; the rustle of a windblown leaf shall chase them, and they shall flee as from a sword, falling when no one pursues.` | Eliminates ESV `sound of a driven leaf` echo; restores `יִרְדֹּף` (*shall chase them*). |
| `LEV 26:37` | `OLV` | `They shall stumble over one another, as if to escape a sword, though no one pursues; and you shall have no power to stand before your enemies.` | `They shall trip over one another as though fleeing a sword, though no one chases them; you shall have no strength to stand against your enemies.` | Eliminates near-verbatim ESV echo. |
| `LEV 26:39` | `OLV` | `And those of you who are left shall pine away in the lands of your enemies because of their iniquity, and also because of the iniquities of their fathers they shall pine away like them.` | `Those who survive among you shall waste away in the lands of your enemies for their own iniquity, and for the iniquities of their fathers they shall waste away with them.` | Removes archaic `pine away`; preserves MT 2mp `your enemies` and `אִתָּם` (*with them*). |
| `LEV 26:40` | `OLV` | `But if they confess their iniquity and the iniquity of their fathers in their treachery that they committed against me, and also in walking contrary to me,` | `Yet if they confess their iniquity and the iniquity of their fathers—the unfaithfulness they committed against me, and how they walked contrary to me—` | Breaks ESV echo; preserves `walked contrary` lock (`קֶרִי`). |
| `LEV 26:44` | `OLV` | `Yet for all that, when they are in the land of their enemies, I will not spurn them, neither will I abhor them so as to destroy them utterly and break my covenant with them; for I am Yahweh their God.` | `Even so, while they remain in the land of their enemies, I will not reject them or abhor them to the point of wiping them out and annulling my covenant with them; for I am Yahweh their God.` | Breaks 28-word verbatim ESV echo; drops `Yet for all that`, `neither`, `so as to`, `utterly`. |
| `LEV 26:44` | `ODV` | `...turn away from them in disgust so as to wipe them out completely...` | `...turn away from them in disgust and wipe them out completely...` | Drops stiff `so as to` in `ODV`. |

### `ch_27.json` (7 edits — `OLV`)

| Ref | Tier | Before | After | Rationale |
| :--- | :---: | :--- | :--- | :--- |
| `LEV 27:1` | `OLV` | `Then Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` | Speech-intro harmonization (`5w/5t = 1.00`). |
| `LEV 27:10` | `OLV` | `He shall not substitute anything for it or exchange it, a good for a bad, or a bad for a good; and if he does indeed exchange one animal for another, then both it and its substitute shall be holy.` | `He shall not replace it or swap it—good for bad, or bad for good. If he does exchange one animal for another, then both the original and its replacement shall be holy.` | Breaks ESV echo; crisp Hebrew inf. abs. rhythm. |
| `LEV 27:14` | `OLV` | `When a man dedicates his house as holy to Yahweh, the priest shall value it as either good or bad; as the priest values it, so shall it stand.` | `When a man dedicates his house as holy to Yahweh, the priest shall assess it as either good or bad; the priest’s assessment shall stand.` | Breaks ESV echo; faithful concise rendering. |
| `LEV 27:17` | `OLV` | `...from the year of Jubilee,` | `...from the Year of Jubilee,` | Capitalization harmonization with `LEV 25` & `ODV`. |
| `LEV 27:18` | `OLV` | `...until the year of Jubilee,` | `...until the Year of Jubilee,` | Capitalization harmonization with `LEV 25` & `ODV`. |
| `LEV 27:23` | `OLV` | `...up to the year of Jubilee,` | `...up to the Year of Jubilee,` | Capitalization harmonization with `LEV 25` & `ODV`. |
| `LEV 27:24` | `OLV` | `In the year of Jubilee` | `In the Year of Jubilee` | Capitalization harmonization with `LEV 25` & `ODV`. |

---

## 4. Hard-Lock & Gate Verification Status

- **`export_bible.audit_ot_chapter` (`ch_22..27`):** `0/0`, `0/0`, `0/0`, `0/0`, `0/0`, `0/0` (**TOTAL: `0 errors, 0 warnings`**)
- **`H3068` Exact Parity:** **`99 / 99`** across `OAV` (`YHWH`), `OLV` (`Yahweh`), `ODV` (`Yahweh`) (`22`: 21, `23`: 36, `24`: 12, `25`: 6, `26`: 6, `27`: 18); **0** `LORD`/`Jehovah`
- **Poetry Lock:** `is_poetry: false` on all **235 / 235** verses; **0** `\n` inside any tier
- **Pass 2A Fixes Preserved:** **`22:25`** (`Torah hapax; 2× in OT`) and **`25:10`** (`14× in ch. 25 … 6× in ch. 27`) verified intact
- **Key Locks Preserved:** `25:30` K/Q note, `LEV 23` two-tier work prohibition lock (`no work at all` at `23:3, 28, 30, 31`; `work of laborious-service` / `no laborious work` / `no ordinary work` at `23:7, 8, 21, 25, 35, 36`), `25:9–10` `ram’s horn` / `liberty` / `Jubilee`, `26:19` iron-sky / bronze-earth cosmos, `26:34, 41, 43` `רָצָה` II, `27:17–24` `Year of Jubilee`, `27:28–29` `חֵרֶם` distinction
- **Register & Cleanliness Gates:** `0` archaisms (`lest`/`slew`/`behold`/`befall`/`hewed`/`thereof`/`herein`/`thereby`/`pine away`/`dole out`), `0` residual `saying` in `OLV`/`ODV`, `0` `\bshall\b` & `0` English contractions in `ODV`, `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, **100% alternating-stack balanced curly quotes** (including **`25:20`** Level-3 nested quotes!), `0` stray markdown `*`/`_`, `0` doubled words, `0` double spaces, all word ratios inside `0.85–4.2` (`11×` speech intros at `5w/5t = 1.00`, `25:1` at `7w/7t = 1.00`)
- **`auditor_model`:** Empty (`""`) across all 6 chapter JSONs (ready for Pass 3)
