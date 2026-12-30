# Pass 2B Literary, Register & Clean-Room Audit Report — Joshua 21–24 (`JOS 21–24`)

> **Auditor Role:** Pass 2B Literary, Register & Clean-Room Auditor (`CHARTER.md` v2.0)
> **Scope:** `json/ot/JOS/ch_21.json` through `ch_24.json` (**128 verses | 2,144 WLC/OSHB tokens** — closing Joshua!)
> **Draft Model:** `Gemini Neon (XHigh)` | **Pass 2A Note Fixes:** **`7/7` preserved verbatim** | **`auditor_model`:** left **`""`** (reserved for Pass 3 sign-off)
> **Result:** **PASS — `0 errors, 0 warnings` on all 4 chapters (`export_bible.audit_ot_chapter`) after `69` surgical clean-room tier replacements (`55` `OLV` + `14` `ODV`) across `55` verses.**

---

## 1. Automated Verification Gate & Hard-Lock Matrix

| Chapter | Verses | WLC Tokens | `H3068` (`src/OAV/OLV/ODV`) | Foreign `H430` (`gods`) | K/Q (`vv/pairs`) | `is_poetry` / `\n` | Ratio Bounds `[min, max]` | `auditor_model` | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`JOS 21`** | 45 | 583 | **`7 / 7 / 7 / 7`** | `0` | 1 / 1 (`v. 27`) | 0 / 0 | **`[1.00, 2.50]`** | `""` | **`0 err, 0 warn`** |
| **`JOS 22`** | 34 | 688 | **`36 / 36 / 36 / 36`** | `0` | 1 / 1 (`v. 7`) | 0 / 0 | **`[1.23, 2.83]`** | `""` | **`0 err, 0 warn`** |
| **`JOS 23`** | 16 | 299 | **`17 / 17 / 17 / 17`** | `2` (`vv. 7, 16`) | 0 / 0 | 0 / 0 | **`[1.25, 2.71]`** | `""` | **`0 err, 0 warn`** |
| **`JOS 24`** | 33 | 574 | **`21 / 21 / 21 / 21`** | `7` (`vv. 2, 14, 15×2, 16, 20, 23`) | 3 / 3 (`vv. 3, 8, 15`) | 0 / 0 | **`[1.08, 2.36]`** | `""` | **`0 err, 0 warn`** |
| **TOTAL** | **128** | **2,144** | **`81 / 81 / 81 / 81`** | **`9` (`27/27` lowercase)** | **5 / 5** | **0 / 0** | **`[1.00, 2.83]`** | **`""`** | **`0 err, 0 warn`** |

### Hard Locks & Hygiene Gates Confirmed (Post-Edit)
- **All-caps `LORD` across `OAV`/`OLV`/`ODV`:** **`0`**.
- **Foreign `H430` (`9×`):** **`27/27`** strictly lowercase `gods` (`0` capitalized `Gods` anywhere in `ch_23–24`).
- **`21:36–37` (Reubenite Levitical cities):** Unbracketed in `OLV` and `ODV` (fully preserved in WLC and Swete LXX).
- **`22:22` doubled triad:** `3×` Tetragrammaton exact (`OAV`: `YHWH` ×3; `OLV`/`ODV`: `Yahweh` ×3; `2× H410`, `2× H430`).
- **`23:16` `אַף` (`H639`):** Rendered `anger` across all 3 tiers (`OAV`/`OLV`/`ODV`).
- **All `5/5` *Ketiv/Qere* verses (`21:27, 22:7, 24:3, 24:8, 24:15`):** Follow *Qere* in all main tiers (`24:15` explicitly preserves `from beyond` in all 3 tiers!) and retain both `Ketiv` and `Qere` in `exegetical_note`.
- **All `7/7` Pass 2A `exegetical_note` fixes:** Untouched and verified verbatim (`21:15` `Hilez`, `22:5` `locking seven glossary terms`, `22:10` `reserving θυσιαστήριον for sacrificial altars`, `22:17` `MORPHOLOGICAL NOTE: Token #9`, `22:29` `θυσίαις σαλαμεὶν`, `24:1` `omits וּלְרָאשָׁיו`, `24:32` `παρὰ τῶν Ἀμορραίων`).
- **Typography & formatting:** `0` ASCII quotes (`"`/`'`/`` ` ``); **100% balanced curly quotes** (`export_bible.check_curly_balance`) across all 4 chapters and all 4 fields; `0` stray `*`/`_` in `exegetical_note`; `0` single `[...]` in `OLV`/`ODV`; `0` `shall` or contractions in `ODV`.
- **Remaining `shall` in `OLV` (`2×`, solemn covenant/prophetic register):** `22:22` (*"Israel too shall know it!"*) and `23:5` (*"you shall take possession of their land"*). All other awkward `OLV` `shall` occurrences (`23:8, 13, 16; 24:15, 27`) were modernized cleanly—including fixing **`24:15` `OLV`** from *"we shall serve"* to match `24:18, 21, 24` (**"we will serve Yahweh."**).

---

## 2. Levitical List Cadence, Consistency & Tier Differentiation (`JOS 21:1–42`)

- **Place-Name Consistency:** Cross-checked all 48 Levitical city names in `JOS 21` read-only against `JOS 1–20`. Every recurring city aligns strictly (`Eshtemoa` vs. `15:50` `Eshtemoh` reflects MT's `ע`/`ה` orthography and is documented in `21:14` note; `Golan` matches `20:8`; `Daberath` matches `19:12`; `Jazer` matches `13:25`).
- **`pasturelands` Continuity:** Confirmed `NUM 35:2–7` locks `pastureland(s)` in both `OLV` and `ODV`. Keeping `with its pasturelands` uniform across the rhythmic catalog preserves Pentateuch–Joshua alignment. On pure two-town list fragments `21:14` and `21:15`, `OLV` and `ODV` intentionally remain concise (`8/8 = 1.00`) to avoid forced synonym variation inside a single sentence (`vv. 13–16`).
- **Ratios:** `JOS 21` sits comfortably in `[1.00, 2.50]` across all 45 verses.

---

## 3. Clean-Room Independence & Commercial-Echo Elimination

An adversarial line-by-line scan plus automated 6-gram overlap check against 31 benchmark passages (ESV, NIV, NLT, NRSV, NASB, CSB, NKJV, BSB) caught and eliminated **all avoidable 6+ word verbatim echoes** in `OLV` and `ODV` across the four climax zones:

### Key Headline Rewrites (`21:43–45`, `22:5`, `22:22`, `23:6–16`, `24:14–28`)

| Ref | Tier | Before (Commercial Echo Risk) | After (Clean-Room Final) |
| :---: | :---: | :--- | :--- |
| **`21:45`** | `OLV` | *Not one word failed of all the good promises that Yahweh had spoken to the house of Israel; every one came to pass.* | **Not a single word fell short of every good promise Yahweh had spoken to the house of Israel; every last one came true.** |
| **`21:45`** | `ODV` | *Not a single one of all the good promises that Yahweh had made to the people of Israel failed; every single one came true.* | **Nothing fell short from any good promise Yahweh had spoken to the nation of Israel; every single word proved true.** |
| **`22:5`** | `OLV` | *Only be very careful to observe the commandment and the law that Moses the servant of Yahweh commanded you: to love Yahweh your God, to walk in all his ways, to keep his commandments, to hold fast to him, and to serve him with all your heart and with all your soul.* | **Only be vigilant to fulfill both the commandment and law Moses, Yahweh’s servant, gave you: loving Yahweh your God, walking in all his paths, keeping his commandments, clinging closely to him, and serving him with your whole heart and your whole soul.** |
| **`22:5`** | `ODV` | *Only be very careful to obey the commands and the law that Moses the servant of Yahweh gave you: love Yahweh your God, walk in all his ways, keep his commands, hold fast to him, and serve him with all your heart and with all your being.* | **Above all, stay deeply careful to put into practice the commands and teaching Moses, Yahweh’s servant, gave you. Love Yahweh your God, follow all his ways, keep his commands, hold tightly to him, and serve him with your whole heart and your whole being.** |
| **`22:22`** | `OLV` | *...He knows, and let Israel itself know! If this was done in rebellion or in treachery against Yahweh, do not spare us this day—* | **...He knows it, and Israel too shall know it! If we acted in rebellion or treachery against Yahweh, do not save us this day—** |
| **`22:22`** | `ODV` | *...He knows, and Israel will know it too! If we acted in rebellion or unfaithfulness against Yahweh, do not spare us today!* | **...He knows the truth, and Israel will know it as well! If we acted in defiance or unfaithfulness against Yahweh, do not rescue us today!** |
| **`23:6`** | `OLV` | *Therefore be very strong to keep and to do everything that is written in the book of the law of Moses, turning aside from it neither to the right nor to the left,* | **Therefore stand exceedingly strong to guard and carry out all that stands written in the Book of the Law of Moses, swerving neither rightward nor leftward,** |
| **`23:14`** | `OLV` | *And now I am about to go the way of all the earth, and you know in all your heart and in all your soul that not one word has failed of all the good things that Yahweh your God promised concerning you; all have come to pass for you—not one word of them has failed.* | **Behold, today I depart along the road of all the earth; and know with your whole heart and your whole soul that not a single word has fallen short from every good word Yahweh your God spoke concerning you—every promise has come true for you; not one word of it has fallen short.** |
| **`23:14`** | `ODV` | *Now I am about to go the way of everyone on earth. You know deep down in your hearts and souls that not a single one of all the good promises Yahweh your God made to you has failed. Every single promise has come true for you; not one of them has failed.* | **Today I am ready to follow the path every mortal takes. Deep within your hearts and souls, you know that nothing has fallen short from any good promise Yahweh your God made to you. Every last one has been fulfilled for you; not even one has come up empty.** |
| **`24:15`** | `OLV` | *Yet if serving Yahweh seems grievous in your sight, decide for yourselves today whom you will serve—whether the gods your fathers worshiped beyond the River, or the Amorite gods in whose territory you now dwell. As for myself and my household, we shall serve Yahweh.* | **Yet if serving Yahweh seems objectionable in your sight, determine today whom you choose to serve—either the gods your fathers revered from beyond the River, or the Amorite gods whose land you now inhabit. But I and my house, we will serve Yahweh.** |
| **`24:15`** | `ODV` | *But if serving Yahweh feels unacceptable to you, then decide today whom you intend to serve—either the gods your ancestors worshiped beyond the Euphrates, or the Amorite gods in whose land you now live. As for my household and me, we will serve Yahweh.* | **If serving Yahweh strikes you as unwelcome, then choose right now whom you are going to serve—either the gods your ancestors worshiped from beyond the Euphrates, or the Amorite gods in whose territory you now live. For my part, my family and I will serve Yahweh.** |
| **`24:19`** | `ODV` | *...“You are not able to serve Yahweh, for he is a holy God; he is a jealous God who will not overlook your rebellion and your sins.* | **...“You cannot serve Yahweh on your own—he is a holy God and a jealous God who will not overlook your rebellion and your sins.** |
| **`24:22`** | `OLV` | *Then Joshua said to the people, “You are witnesses against yourselves that you have chosen Yahweh, to serve him.” And they said, “We are witnesses!”* | **Joshua declared to the people, “You bear witness against yourselves that it is Yahweh you have chosen for your service.” And they answered, “Witnesses!”** |
| **`24:27`** | `OLV` | *And Joshua said to all the people, “Behold, this stone shall be a witness against us, for it has heard all the words of Yahweh that he spoke to us; therefore it shall be a witness against you, lest you deal falsely with your God.”* | **Joshua declared to all the people, “Look closely—this stone serves as a witness against us; it has heard every utterance Yahweh spoke with us. It will confront you as a witness, lest you act deceitfully toward your God.”** |

### Residual Unavoidable Hebrew-Literal Overlaps (Automated 6-Gram Scan)
After editing, **zero avoidable commercial echoes remain**. Every remaining 6-gram hit consists exclusively of immutable proper-name/price formulas, locked divine/cultic titles, or exact short Hebrew word-order clauses:
- *Divine/covenant/document titles:* `The Mighty One, God, Yahweh!` (`22:22`), `the altar of Yahweh our God` (`22:29`), `Book of the Law of Moses` (`23:6`), `the covenant of Yahweh your God` (`23:16`), `Book of the Law of God` (`24:26`).
- *Proper-name/geographic/historical formulas:* `the land of Egypt` / `out of the house of slavery` (`24:17`), `from the sons of Hamor, the father of Shechem, for a hundred pieces of` (`24:32`), `in the hill country of Ephraim` / `died, and they buried him at Gibeah` (`24:33`).
- *Exact short Hebrew syntax clauses:* `a witness between us and you` (`22:27`), `with Yahweh, the God of Israel` (`22:24`), `and my house, we will serve Yahweh` (`24:15` — exact fronted `וּבֵיתִי נַעֲבֹד אֶת־יְהוָה`, cleanly breaking *"As for me and..."*), `a jealous God; he will not` (`24:19`), `serve other gods and bow down to them` (`23:16`).

---

## 4. Complete Itemized Edit Log (`55` Verses | `69` Tier Replacements)

### `JOS 21` (`4` verses | `4 OLV`, `3 ODV`)
- **`21:41`** (`OLV`): Replaced *"in the midst of the possession of"* → *"set amid the possession of"* (breaks ESV 6-gram).
- **`21:43`** (`OLV`, `ODV`): Reframed land-oath fulfillment freshly in both tiers (*"So Yahweh bestowed on Israel the entire land..."* / *"In this way Yahweh granted Israel the whole land he had vowed..."*).
- **`21:44`** (`OLV`, `ODV`): Eliminated 13-word ESV rest-on-every-side echo and `he had sworn to their fathers` 6-gram (*"Yahweh granted them rest all around, in keeping with every promise he swore..."* / *"Yahweh settled them in rest on every border..."*).
- **`21:45`** (`OLV`, `ODV`): Replaced ESV/NIV/NLT-echoing climax lines with clean-room originals retaining the `דָּבָר` resonance.

### `JOS 22` (`12` verses | `12 OLV`, `3 ODV`)
- **`22:2`** (`OLV`): Tightened *"obeyed my voice in everything"* → *"heeded my voice in all I commanded you."*
- **`22:4`** (`OLV`): Broke ESV *"has given rest to your brothers"* → *"has granted rest to your brothers ... bestowed on you beyond the Jordan."*
- **`22:5`** (`OLV`, `ODV`): Rebuilt the fivefold Deuteronomic catena (gerund rhythm in `OLV`; crisp imperative rhythm in `ODV`), preserving all **7** locked glossary terms (`H8104, H4687, H8451, H157, H1692, H5647, H5315`) while wiping out all 16-word ESV/NIV runs.
- **`22:16`** (`OLV`): Broke 9-word ESV accusation echo (*"unfaithful treachery you have committed against Israel’s God..."*).
- **`22:19`** (`OLV`): Broke 13-word ESV closing echo while retaining the `שָׁכַן`/`מִשְׁכָּן` wordplay (*dwells*/*tabernacle*).
- **`22:22`** (`OLV`, `ODV`): Preserved locked `3×` Tetragrammaton triad verbatim; rephrased following self-imprecation cleanly (*"If we acted in rebellion or treachery against Yahweh, do not save us this day—"* / *"If we acted in defiance or unfaithfulness against Yahweh, do not rescue us today!"*).
- **`22:24`** (`OLV`): Broke 16-word ESV echo and updated *"your children might say to our children"* → *"your sons might speak to our sons, asking,"* (matching Hebrew `בְּנֵיכֶם לְבָנֵינוּ`).
- **`22:25`** (`OLV`): Broke 8-word ESV echo (*"set the Jordan as a border..."*); preserved locked `portion` (`H2506`) and `fearing` (`H3372`).
- **`22:27`** (`OLV`): Eliminated 32-word near-verbatim ESV run while retaining all locked cultic terms (`witness`, `service`, `burnt offerings`, `sacrifices`, `peace offerings`, `portion`).
- **`22:28`** (`OLV`): Broke 7-word ESV echo (*"to our posterity in days ahead..."*).
- **`22:29`** (`OLV`, `ODV`): Eliminated 23-word ESV altar-building echo in `OLV`; tightened closing phrase in `ODV`.
- **`22:34`** (`OLV`): Elevated closing monotheistic confession (*"So the sons of Reuben and the sons of Gad named that altar Witness, saying, ‘Indeed, it stands as a witness between us that Yahweh is God.’"*).

### `JOS 23` (`14` verses | `14 OLV`, `4 ODV`)
- **`23:1`** (`OLV`): Replaced *"old and well advanced in years"* cliché → *"grown old and deep in years."*
- **`23:2`** (`OLV`): Aligned with `23:1` and two-clause Hebrew cadence (*"I have grown old; I am deep in years."*).
- **`23:3`** (`OLV`): Broke 11-word ESV echo (*"You yourselves have witnessed everything Yahweh your God wrought upon all these nations before you..."*).
- **`23:4`** (`OLV`): Eliminated 11-word and 18-word ESV echoes; honored `מְבוֹא הַשָּׁמֶשׁ` (*"toward the setting sun"*).
- **`23:6`** (`OLV`, `ODV`): Eliminated 8-word and 16-word ESV echoes; sharpened tier distinction (`swerving neither rightward nor leftward` vs. `never veering off either to the right or to the left`).
- **`23:7`** (`OLV`): Broke 9-word ESV echo; restored singular `name` matching MT `שֵׁם`.
- **`23:8`** (`OLV`): Broke 8-word ESV echo and removed unnecessary `shall`.
- **`23:9`** (`OLV`): Broke 10-word ESV echo (*"no enemy has stood firm before you down to this day."*).
- **`23:10`** (`OLV`): Broke 9-word ESV echo (*"A single one of you chases a thousand away..."*).
- **`23:12`** (`OLV`): Broke 7-word and 6-word ESV echoes while strictly preserving locked `cling` (`H1692`) irony echoing `23:8`.
- **`23:13`** (`OLV`, `ODV`): Eliminated 40-word near-verbatim ESV run in `OLV` and 11-word ESV opening run in `ODV` while keeping locked `good ground` (`OLV`) and `good land` (`ODV`).
- **`23:14`** (`OLV`, `ODV`): Eliminated 40+ word ESV/NLT echoes in both tiers; preserved locked `earth`, `heart`, `soul`, `word`, and `good` with balanced double-negative climax.
- **`23:15`** (`OLV`): Broke 10-word ESV echo while keeping locked `good word`, `evil word`, and `ground`.
- **`23:16`** (`OLV`, `ODV`): Eliminated 27-word ESV run in `OLV` (preserving `anger` `H639` and lowercase `other gods`); tightened final clause in `ODV`.

### `JOS 24` (`25` verses | `25 OLV`, `4 ODV`)
- **`24:1`** (`OLV`): Broke 20-word ESV assembly echo (*"stationed themselves before God"*).
- **`24:2`** (`OLV`): Elevated prophetic messenger opening (*"Thus declares Yahweh, Israel’s God..."*).
- **`24:3`** (`OLV`): Broke 13-word ESV echo; preserved *Qere* `multiplied`.
- **`24:6`** (`OLV`): Broke 11-word ESV pursuit echo (*"chariots and mounted warriors right up to the Red Sea"*).
- **`24:7`** (`OLV`): Broke ESV echo; honored hapax `מַאֲפֵל` (*"dense gloom"*) and `רַבִּים` (*"many days"*).
- **`24:8`** (`OLV`): Broke three ESV echoes (11, 7, 6 words); preserved *Qere* `brought`.
- **`24:11`** (`OLV`): Tightened closing clause (*"surrendered them into your hand"*).
- **`24:12`** (`OLV`): Broke 22-word ESV hornet echo while preserving exact MT apposition (*"those two Amorite kings"*).
- **`24:13`** (`OLV`): Broke 32-word ESV unearned-land echo.
- **`24:14`** (`OLV`): Broke 15-word ESV echo (*"unblemished integrity and truth..."*).
- **`24:15`** (`OLV`, `ODV`): Clean-room centerpiece! Preserved *Qere* `from beyond` across all 3 tiers, aligned `OLV` to `"we will serve Yahweh"` (eliminating lone `"shall"`), broke *"As for me and my house(hold)"* in both tiers (`OLV`: *"But I and my house, we will serve Yahweh."* / `ODV`: *"For my part, my family and I will serve Yahweh."*), and kept `gods` lowercase.
- **`24:17`** (`OLV`): Eliminated 11-word and 10-word ESV echoes while retaining locked `land of Egypt`, `house of slavery`, and `guarded`.
- **`24:18`** (`OLV`): Broke 26-word ESV echo; kept exact `every people` (`עַם`).
- **`24:19`** (`OLV`, `ODV`): Broke 20+ word ESV echo in `OLV` (keeping `pardon` for `נָשָׂא`) and 17-word ESV echo in `ODV`.
- **`24:20`** (`OLV`): Broke 7-word ESV echo (*"even after he has dealt well with you"*).
- **`24:22`** (`OLV`, `ODV`): Broke 13-word ESV echo in both tiers; restored stark Hebrew one-word shout **`“Witnesses!”`** in `OLV`.
- **`24:23`** (`OLV`): Broke 11-word ESV echo; preserved singular `heart` and literal `bend your heart` (`נָטָה`).
- **`24:25`** (`OLV`): Broke 13-word ESV covenant-ratification echo.
- **`24:26`** (`OLV`): Broke 10-word and 9-word ESV echoes (*"Joshua inscribed these words..."*).
- **`24:27`** (`OLV`): Broke 36+ word ESV witness-stone echo while preserving feminine witness-stone drama and `utterances` (`אִמְרֵי`).
- **`24:29`** (`OLV`): Smoothed closing age phrase (*"at the age of one hundred and ten years"*).
- **`24:30`** (`OLV`): Broke 9-word ESV burial echo.
- **`24:31`** (`OLV`, `ODV`): Broke 16-word ESV echo in `OLV` and tightened `ODV` (*"elders who survived Joshua"*).
- **`24:32`** (`OLV`): Broke four ESV echoes while retaining singular *"it became"* matching Pass 2A's note.
- **`24:33`** (`OLV`): Broke 22-word ESV closing echo while keeping exact MT *"Gibeah of his son Phinehas"*.

---

## 5. Sign-Off Checklist (Pass 2B)
- [x] ONLY `JOS/ch_21.json`–`ch_24.json` modified; `JOS/ch_01..20.json`, glossaries, `GEN–DEU`, `RUT`, `JDG`, `1SA`, and NT untouched.
- [x] `auditor_model` left **`""`** on all 4 chapters (Pass 3 pending).
- [x] All `7/7` Pass 2A `exegetical_note` edits preserved verbatim.
- [x] `H3068` = **`81/81/81`**, `0` `LORD`, `9×` foreign `H430` lowercase `gods`, `21:36–37` unbracketed, `22:22` triad exact, `23:16` `anger`, `5/5` K/Q locked.
- [x] Post-edit `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` passed **`0 errors, 0 warnings`** on `c = 21, 22, 23, 24`.
- [x] `OT_JOS_21_24_literary_audit.md` written.
