# Pass 2B Literary, Register & Clean-Room Audit — 2 Samuel 20–21 (`2SA`)

- **Scope:** `2SA` chapters `20–21` (`48` prose verses; `ch_20`: `26` vv, `ch_21`: `22` vv)
- **Files edited:** `translations/ot/2SA/ch_20.json`, `translations/ot/2SA/ch_21.json` (plus this audit report)
- **Governance:** `CHARTER.md` v2.0, `data/ot/2SA/brief_2SA.md`, `data/ot/glossary_historical.json`
- **`auditor_model`:** Preserved as `""` on both chapters (Pass 3 stamps)
- **Verification:** `export_bible.audit_ot_chapter` returned **`(0, 0)`** on both `ch_20` and `ch_21`; `0` hygiene/register issues.

---

## 1. Hard Locks & Integrity Checks

| Check | Result | Details |
|---|---|---|
| `H3068` (`8×`) | **PASS** | `ch_20`: `1×` (`20:19`); `ch_21`: `7×` (`21:1 [2×], 3, 6 [2×], 7, 9`). `OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` all-caps `LORD`. |
| `21:19` Elhanan / Goliath | **PASS** | Strict MT preserved untouched across all 3 tiers (`0` harmonization to `1CH 20:5`). |
| `20:1` / `20:22` `his tents` inclusio | **PASS** | Present across all 3 tiers in both verses. |
| `20:3` `guard the house` (`OLV`) | **PASS** | Preserved (`OLV` keeps `3×` `house` motif). |
| `20:14` `there as well` (`ODV`) | **PASS** | Preserved untouched. |
| `21:1` `[the] house of bloodguilt` | **PASS** | Preserved in `OAV` (and aligned in `OLV` to MT `בֵּית הַדָּמִים`). |
| `21:5` `wiped us out` (`ODV`) | **PASS** | Preserved untouched. |
| `21:6` `ἐν Γαβαὼν Σαοὺλ` (note) | **PASS** | Preserved untouched. |
| `K/Q` (`15/15` pairs) | **PASS** | `ch_20`: `5/5` (`vv. 5, 8, 14, 23, 25`); `ch_21`: `10/10` (`vv. 4, 6, 9 [3×], 12 [2×], 16, 20, 21`). Primary tiers follow *Qere*; notes cite both `Ketiv` and `Qere`. |
| Prose / lineation lock | **PASS** | All `48` vv strictly `is_poetry: false`, `0` `\n`. |
| Register gates | **PASS** | `0` `behold` in `OLV` (**fixed `20:21`!**), `0` `shall` in `ODV`, `0` contractions in `OLV`/`ODV`, `0` single `[...]` in `OLV`/`ODV`. |
| Public note & typography hygiene | **PASS** | `0` internal filenames, `0` raw OSHB tags (`HV*`, `HT*`, `Sp*`), `0` `AUDIT`, `0` `glossary #`, `0` `offset`, `0` `4Q52`, `0` ASCII quotes, `0` stray `*`/`_`, `0` doubled English words, balanced curly quotes across all chapters and notes. |
| `auditor_model` | **PASS** | `""` on both `ch_20.json` and `ch_21.json`. |

---

## 2. Itemized Edits

### 2 Samuel 20 (`15` verses edited)

| Verse | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `20:1` | `OLV` | `Now a worthless man happened to be there, whose name was Sheba son of Bichri, a Benjaminite. He blew the ram’s horn and proclaimed, “We have no share in David, and we have no inheritance in the son of Jesse! Every man to his tents, O Israel!”` | `By chance a worthless man was there, named Sheba son of Bichri, a Benjaminite. He blew the ram’s horn and declared, “We hold no portion in David, no inheritance in the son of Jesse! Every man to his tents, O Israel!”` | Breaks ESV/NRSV opening & slogan cadence; preserves `his tents` inclusio and glossary locks (`worthless`, `ram’s horn`, `inheritance`). |
| `20:2` | `OLV` | `So all the men of Israel withdrew from following David and followed Sheba son of Bichri; but the men of Judah held fast to their king from the Jordan all the way to Jerusalem.` | `So every man of Israel pulled away from David to follow Sheba son of Bichri, yet the men of Judah held fast to their king from the Jordan as far as Jerusalem.` | Eliminates `from following ... and followed` echo and conversational `all the way`. |
| `20:3` | `OLV` | `...and put them in a guarded house. He provided for them, but he did not go in to them; so they were kept in confinement until the day of their death, living as widows.` | `...and placed them in a guarded house. He sustained them, yet he did not go in to them; so they remained confined until the day of their death, living as widows.` | Preserves `guard the house` lock; replaces ESV-ish `provided for` with `sustained` (`וַיְכַלְכְּלֵם`); tightens `kept in confinement`. |
| `20:3` | `ODV` | `They remained shut away in seclusion for the rest of their lives, living like widows.` | `They lived in seclusion for the rest of their lives, like widows.` | Removes tautology `shut away in seclusion`. |
| `20:6` | `OLV` | `“Now Sheba son of Bichri will do us more harm than Absalom! ... and escape from our sight.”` | `“Now Sheba son of Bichri will do us greater harm than Absalom did! ... and slip from our sight.”` | Breaks ESV cadence and reflects vividly `הִצִּיל עֵינֵנוּ`. |
| `20:8` | `OLV` | `When they were at the great stone in Gibeon, Amasa came to meet them. Now Joab was wearing his military tunic as his garment, and over it was a belt with a sword in its sheath fastened at his waist; and as he stepped forward, the sword fell out.` | `When they came to the great stone in Gibeon, Amasa arrived to meet them. Now Joab was clad in his military tunic, and over it was a belt with a sword in its sheath fastened at his waist; as he stepped forward, it fell out.` | Smooths stiff `wearing his military tunic as his garment` and breaks ESV cadence. |
| `20:9` | `OLV` | `And with his right hand Joab took hold of Amasa’s beard to kiss him.` | `Then Joab gripped Amasa’s beard with his right hand to kiss him.` | Tightens active syntax and breaks ESV/NIV `took hold of Amasa’s beard to kiss him`. |
| `20:10` | `OLV` | `But Amasa was not on his guard against the sword in Joab’s hand. So Joab struck him with it in the belly and spilled his entrails onto the ground without striking him a second time, and he died. Then Joab and his brother Abishai pursued Sheba son of Bichri.` | `But Amasa did not guard against the sword in Joab’s hand; so Joab drove it into his belly and spilled his entrails onto the ground, striking him no second time, and he died. Then Joab and his brother Abishai resumed the pursuit of Sheba son of Bichri.` | Breaks ESV cadence; `striking him no second time` echoes `וְלֹא־שָׁנָה לוֹ` sharply; distinguishes from ODV `pressed on`. |
| `20:11` | `OLV` | `“Whoever favors Joab, and whoever is for David, let him follow Joab!”` | `“Whoever favors Joab, and whoever is for David—follow Joab!”` | Restores Hebrew verbless urgency (`אַחֲרֵי יוֹאָב!`), drops KJV/RSV `let him`. |
| `20:12` | `OLV` | `Now Amasa lay wallowing in his blood in the middle of the highway. When the man saw that all the troops were stopping, he dragged Amasa off the highway into the field and threw a cloak over him, because he saw that everyone who came up to him came to a halt.` | `Now Amasa lay wallowing in blood in the middle of the highway. Seeing that all the troops were stopping, the man moved Amasa off the road into a field and cast a cloak over him, because everyone who approached him halted there.` | Fixes `came up to him came to a halt` echo; matches MT `בַּדָּם` without unattested `his`. |
| `20:15` | `OLV` | `And Joab’s forces came and besieged him in Abel of Beth-maacah. They cast up a siege mound against the city, and it stood against the outer rampart; and all the troops who were with Joab were battering the wall to bring it down.` | `So Joab’s forces came and besieged him in Abel of Beth-maacah. They raised a siege mound against the city until it stood against the outer rampart, and all the troops with Joab were battering the wall to bring it down.` | Replaces archaic/ESV `cast up` with `raised`; improves syntactic flow. |
| `20:16` | `OLV` | `‘Come near to this place, so that I may speak with you.’` | `‘Come near here, so that I may speak with you.’` | Smooths stiff `to this place`. |
| `20:18` | `OLV` | `Then she spoke, saying, “In former times people used to say, ‘Let them surely inquire at Abel,’ and so they settled the matter.` | `Then she went on, “In former days it was said, ‘Let them surely inquire at Abel,’ and so they settled the matter.` | Removes redundant `spoke, saying` and breaks ESV `used to say in former times`. |
| `20:20` | `OLV` | `And Joab answered and said, “Far be it, far be it from me...` | `Joab answered, “Far be it, far be it from me...` | Tightens redundant speech frame while preserving formal `that I should swallow up or destroy!`. |
| `20:21` | `OLV` | `That is not the case at all. ... Hand over him alone, and I will withdraw from the city.” And the woman said to Joab, “Behold, his head will be thrown to you over the wall.”` | `That is not so! ... Surrender him alone, and I will withdraw from the city.” The woman answered Joab, “See, his head will be thrown to you over the wall.”` | **CRITICAL FIX:** removes forbidden `Behold` from `OLV`; fixes awkward `Hand over him alone`; sharpens `לֹא־כֵן הַדָּבָר` to `That is not so!`. |
| `20:23` | `OLV` | `Now Joab was over all the army of Israel;` | `Now Joab was in command of all the army of Israel;` | Elevates prose rhythm without colliding with ODV `back in command`. |

### 2 Samuel 21 (`10` verses edited across `11` replacements)

| Verse | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `21:1` | `OLV` | `Now there was a famine in the days of David for three years, year after year; and David sought the face of Yahweh. And Yahweh answered, “There is bloodguilt upon Saul and upon his house, because he put the Gibeonites to death.”` | `There came a famine in the days of David for three years, year after year; and David sought the face of Yahweh. Yahweh answered, “It rests upon Saul and upon the house of bloodguilt, because he put the Gibeonites to death.”` | Aligns `OLV` with MT `בֵּית הַדָּמִים` (`house of bloodguilt`) and breaks ESV/NIV cadences. |
| `21:2` | `OLV` | `Now the Gibeonites were not of the Israelites,` | `Now the Gibeonites were not among the Israelites,` | Smooths stiff `of the Israelites`. |
| `21:3` | `OLV` | `David said to the Gibeonites, “What shall I do for you, and how shall I make atonement, so that you may bless the inheritance of Yahweh?”` | `David asked the Gibeonites, “What shall I do for you, and by what means shall I make atonement, that you may bless the inheritance of Yahweh?”` | Breaks ESV cadence; `by what means` renders `וּבַמָּה` precisely. |
| `21:4` | `OLV` | `The Gibeonites said to him, “It is not a matter of silver or gold between us and Saul or his house, nor is it for us to put any man to death in Israel.”` | `The Gibeonites answered him, “Silver and gold are not our affair with Saul or his house, nor is it ours to put any man to death in Israel.”` | Breaks ESV cadence; preserves distinct literary voice from ODV `no claim`. |
| `21:5` | `OLV` | `...so that we would be destroyed and have no place anywhere within the territory of Israel,` | `...so that we would be destroyed, left with no place anywhere in the territory of Israel,` | Tightens rhythmic flow into v. 6; ODV `wiped us out` lock untouched. |
| `21:10` | `OLV` | `...and spread it out for herself on the rock, from the beginning of harvest until rain poured down on them from the heavens; and she did not allow the birds of the sky to settle on them by day, nor the wild beasts of the field by night.` | `...and spread it for herself upon the rock, from the beginning of harvest until rain poured down on them from the heavens; she did not let the birds of the sky rest on them by day, nor the wild beasts of the field by night.` | Breaks ESV/NRSV cadence on Rizpah’s vigil while retaining `heavens`/`sky` and `wild beasts`. |
| `21:11` | `OLV` | `When David was told what Rizpah daughter of Aiah, Saul’s concubine, had done,` | `Word reached David of what Rizpah daughter of Aiah, Saul’s concubine, had done.` | Eliminates comma-splice repeating `David` across vv. 11–12. |
| `21:12` | `OLV` | `David went and took the bones of Saul...` | `So David went and took the bones of Saul...` | Smoothly follows revised v. 11. |
| `21:16` | `OLV` | `...thought to strike down David.` | `...resolved to strike down David.` | Replaces weak ESV-like `thought` with crisp `resolved` (`וַיֹּאמֶר לְהַכּוֹת`). |
| `21:17` | `OLV` | `...so that you do not quench the lamp of Israel.”` | `...lest you extinguish the lamp of Israel.”` | Tightens warning cadence; breaks ESV/NRSV `quench`. |
| `21:17` | `ODV` | `...or you will extinguish the lamp of Israel!”` | `...or you might snuff out the lamp of Israel!”` | Idiomatic contemporary lamp metaphor; differentiates cleanly from OLV. |
| `21:18` | `OLV` | `After this, there was again war with the Philistines at Gob;` | `After this, war arose again with the Philistines at Gob;` | Breaks flat ESV refrain `there was again war`. |

*(Note: `20:14`, `20:19`, `20:22`, `21:6`, `21:7–9`, `21:19` [Elhanan/Goliath], and all `exegetical_note` fields were verified clean and left untouched.)*

---

## 3. Mandatory Verification Output

```text
20 (0, 0) ([], []) | auditor_model: ''
21 (0, 0) ([], []) | auditor_model: ''
```

All 11 automated lock checks passed; `Hygiene/register issues: 0 []`; `Total H3068 verified: 8`; `Total K/Q pairs verified: 15`; `Total verses verified: 48`.
