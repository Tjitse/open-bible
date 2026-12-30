# Pass 2B Audit Report — Proverbs (`PRO`) Chapters 22–24

> **Scope:** Literary Craft, Clean-Room De-Echoing, Poetic Parallelism, Leitmotif Consistency & Hygiene Audit (`ch_22.json`–`ch_24.json`, `98` verses × 3 tiers = `294` renderings)
> **Charter:** `CHARTER.md` (v2.0) — clean-room originality enforced against KJV, ESV, NIV, NASB, BSB, CSB stock phrasings; all `12` Pass 2A `exegetical_note` edits preserved verbatim.
> **Constraint:** `auditor_model` remains `""` across all three chapters (Pass 3 stamps it).

---

## 1. Summary Metrics & Verified Locks

| Check | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / Verses / Poetic | `3` / `98` / `98` | `3` / `98` / `98` (`0` line-parity errors) | PASS |
| Total Pass 2B surgical edits | — | **`119`** (`ch_22`: `39`, `ch_23`: `45`, `ch_24`: `35`; `OLV`: `94`, `ODV`: `24`, `note`: `1`) | PASS |
| Pass 2A `exegetical_note` edits preserved | `12 / 12` | `12 / 12` (`13 / 13` verbatim substring anchors verified) | PASS |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `9` / `9` / `9` | `9` / `9` / `9` (`0` all-caps `LORD`) | PASS |
| `H7585` (`Sheol`) | `1` (`23:14`) | `1` (`23:14`, transliterated in all 3 tiers) | PASS |
| Masoretic *Ketiv/Qere* | `14v / 18p` | `14v / 18p` (`Qere` followed in all 3 tiers) | PASS |
| Leitmotif & glossary alignment (`PRO 1–21`) | Consistent | `עָשָׂה` `make/Maker` (`22:2; 23:5`), `יִרְאַת יְהוָה` `14/14`, `מוּסָר` `discipline`, `גֹּאֵל` `Kinsman-Redeemer` (`23:11`), `תַּחְבֻּלוֹת` steering (`24:6`), `נֵר רְשָׁעִים` (`24:20`), `22:28`//`23:10`, `23:18`//`24:14` | PASS |
| Typography & hygiene sweep | `0` errors | `0` ASCII quotes, `0` unbalanced curly quotes, `0` banned archaicisms, `0` contractions or single `[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` word-ratio outliers, `0` meta-language, NFC Greek with `0` bare OXIA / bad punctuation | PASS |
| `auditor_model` | `""` on all 3 | `""` on `ch_22.json`, `ch_23.json`, `ch_24.json` | PASS |

> **Cross-Chapter Note (Out of Scope):** `PRO 6:10` `ODV` retains the earlier phrasing of the sluggard’s refrain (`“Just a little more sleep, a little more slumber…”`); `PRO 24:33` `ODV` was de-echoed in this pass while `ch_06.json` was left untouched per Pass 2B scope lock.

---

## 2. Key High-Risk Clean-Room De-Echoing & Lexical Highlights

- **`22:1–9`:** Broke KJV/ESV/NIV/NASB/CSB cadences in `22:1` (*good name outweighs abundant wealth*), `22:2` (*Yahweh is Maker to them all*; fixed `ODV` `created` → `made` for `עָשָׂה`), `22:3` (NIV *pay the penalty*), `22:4` (ESV/NASB *reward of humility*; trimmed unsupported `lasting` in `ODV`), `22:6` (*Initiate a youth in the path suited to him* / *Guide a young person early*), `22:7` (KJV/ESV *borrower is servant to the lender*), `22:8` (15w near-verbatim ESV match; trimmed unsupported `tyrant’s` in `ODV`), and `22:9` (ESV/NIV *shares his bread/food*).
- **`22:14–29`:** Pluralized `ODV` `22:14` (*adulterous women* matching `זָרוֹת`); broke ESV/NIV echoes in `22:15`, `22:17–18`, `22:20`, `22:22–27`, `22:28` (*boundary stone of old*, harmonized with `23:10`), and `22:29`.
- **`23:1–18`:** Broke exact/near-verbatim ESV/NIV matches in `23:2–9`, `23:11` (restored glossary `Kinsman-Redeemer`), `23:12–13`, `23:14` (removed internal `in accordance with Charter policy` from `exegetical_note`), `23:15–16`, `23:17`, and `23:18` (harmonized with `24:14`).
- **`23:20–35`:** Broke verbatim NIV/ESV matches in `23:20–28`, `23:29` (*Whose lot is woe? Whose cry is alas?...*), `23:30–32` (*it pierces like a viper*, matching BDB `פָּרַשׁ II`), and `23:33–35`.
- **`24:2–34`:** Broke verbatim ESV/NIV matches in `24:2`, `24:3–4`, `24:6` (harmonized with `11:14; 20:18`), `24:8–9`, `24:10` (preserved Hebrew `צָרָה`/`צַר` paronomasia: *tight distress / tight indeed*), `24:12–14`, `24:16` (NIV *seven times*), `24:17` (ESV/NIV *enemy falls / gloat*), `24:18–20` (harmonized `goes dark` with `13:9`), `24:23–29`, `24:30–32`, `24:33` (`ODV`), and `24:34` (reflected MT lacking `כְּ` before `מִתְהַלֵּךְ`).

---

## 3. Complete Itemized Edits (`119` Total)

### `ch_22.json` (`39` edits)

| Ref | Field | After (Pass 2B) |
|---|---|---|
| `PRO 22:1` | `OLV` | A good name outweighs abundant wealth, / and gracious favor surpasses silver and gold. |
| `PRO 22:2` | `OLV` | Rich and poor share the same ground: / Yahweh is Maker to them all. |
| `PRO 22:2` | `ODV` | Wealthy and poor stand on equal footing: / Yahweh made every single one of them. |
| `PRO 22:3` | `OLV` | The shrewd sees trouble coming and takes shelter, / but the naive walk straight on and bear the penalty. |
| `PRO 22:3` | `ODV` | A perceptive person spots trouble ahead and takes shelter, / but the naive walk right into it and pay a steep price. |
| `PRO 22:4` | `OLV` | What follows humility and the fear of Yahweh / is wealth, honor, and life. |
| `PRO 22:4` | `ODV` | Humility together with the fear of Yahweh / brings wealth, honor, and life. |
| `PRO 22:5` | `OLV` | Thorns and traps wait on the crooked person’s path; / whoever watches over his soul keeps well clear of them. |
| `PRO 22:6` | `OLV` | Initiate a youth in the path suited to him; / even in old age he will not turn from it. |
| `PRO 22:6` | `ODV` | Guide a young person early down the path made for him, / and he will not abandon it even in old age. |
| `PRO 22:7` | `OLV` | The wealthy rule over the poor, / and a borrower serves the lender as a slave. |
| `PRO 22:8` | `OLV` | He who plants injustice harvests trouble, / and the staff of his rage will come to nothing. |
| `PRO 22:8` | `ODV` | Anyone who plants injustice will harvest disaster, / and his raging rod will break down completely. |
| `PRO 22:9` | `OLV` | The open-handed man will himself be blessed, / for he divides his bread with the needy. |
| `PRO 22:9` | `ODV` | A generous person will surely be blessed, / because he willingly gives his own meals to those in need. |
| `PRO 22:10` | `OLV` | Expel the scoffer, and friction leaves with him; / lawsuits and insults come to an end. |
| `PRO 22:11` | `OLV` | One who loves a pure heart and wears grace upon his lips / finds the king himself for a friend. |
| `PRO 22:12` | `OLV` | Yahweh’s eyes stand guard over knowledge, / yet he subverts the words of the treacherous. |
| `PRO 22:13` | `OLV` | “A lion waits outdoors!” cries the sluggard; / “I will be murdered in the open square!” |
| `PRO 22:14` | `OLV` | A deep pit yawns in the mouth of forbidden women; / whoever draws Yahweh’s indignation plunges into it. |
| `PRO 22:14` | `ODV` | The seductive words of adulterous women are a deep trap; / anyone under Yahweh’s displeasure falls straight into it. |
| `PRO 22:15` | `OLV` | Folly is tied tightly in a youth’s heart, / but the correcting rod sends it far away. |
| `PRO 22:16` | `OLV` | He who squeezes the needy to swell his own purse, / or lavishes gifts on the rich, comes only to scarcity. |
| `PRO 22:17` | `OLV` | Bend your ear and heed the sayings of the wise; / fix your heart upon my knowledge, |
| `PRO 22:18` | `OLV` | for it brings delight to store them deep within you, / so they stand ready together upon your lips. |
| `PRO 22:18` | `ODV` | You will find it deeply rewarding to treasure them within you, / so every saying sits ready on your lips. |
| `PRO 22:20` | `OLV` | Have I not penned thirty sayings for you, / all rich with counsel and knowledge, |
| `PRO 22:21` | `OLV` | to show you the certainty of true sayings, / so you may carry truthful reports back to those who sent you? |
| `PRO 22:22` | `OLV` | Never plunder the poor just because he is poor, / nor grind down the afflicted at the gate; |
| `PRO 22:23` | `OLV` | for Yahweh himself will take up their case / and strip the very lives from those who strip them. |
| `PRO 22:24` | `OLV` | Do not bind yourself in friendship to a hot-tempered man, / nor walk alongside one ruled by fury, |
| `PRO 22:24` | `ODV` | Do not make friends with someone prone to anger, / or spend your time with someone quick to explode in rage, |
| `PRO 22:25` | `OLV` | lest you absorb his paths / and trap your own life in a snare. |
| `PRO 22:26` | `OLV` | Do not stand with those who clasp palms in pledge, / who guarantee another’s loans. |
| `PRO 22:27` | `OLV` | Should you lack the means to settle what you owe, / why let him haul your bed right out from under you? |
| `PRO 22:27` | `ODV` | If you lack the means to pay the debt, / why let a creditor seize the very bed you sleep on? |
| `PRO 22:28` | `OLV` | Do not push back the boundary stone of old / that your forefathers fixed in place. |
| `PRO 22:28` | `ODV` | Never tamper with the old property markers / that your ancestors put in place long ago. |
| `PRO 22:29` | `OLV` | Have you observed a worker deft in his craft? / Before kings he will take his post; / he will never wait on men of no renown. |

### `ch_23.json` (`45` edits)

| Ref | Field | After (Pass 2B) |
|---|---|---|
| `PRO 23:1` | `OLV` | When you sit down to dine with a ruler, / observe with keen discernment what lies before you, |
| `PRO 23:2` | `OLV` | and press a blade against your throat / if your appetite rules over you. |
| `PRO 23:3` | `OLV` | Keep your longing off his choicest dishes, / for such bread is laced with deceit. |
| `PRO 23:4` | `OLV` | Do not toil to the point of weariness for wealth; / let discernment curb your striving. |
| `PRO 23:4` | `ODV` | Do not exhaust yourself chasing riches; / have the good sense to know when to stop. |
| `PRO 23:5` | `OLV` | One blink of your eyes upon it, and it has vanished; / for surely it makes wings for itself / and sweeps like an eagle skyward. |
| `PRO 23:5` | `ODV` | Glance at money for a moment, and it disappears; / it sprouts a pair of wings on its own / and flies off like an eagle into the sky. |
| `PRO 23:6` | `OLV` | Refuse the bread of a begrudging host, / and keep your longing off his choicest dishes; |
| `PRO 23:7` | `OLV` | for inwardly he weighs the price of every bite; / “Eat, drink!” he bids you, / though his heart stands far from you. |
| `PRO 23:8` | `OLV` | The little bread you swallowed will come back up, / and every graceful word you spoke will go to ruin. |
| `PRO 23:9` | `OLV` | Speak nothing where a fool may hear it, / for he will scorn the insight of your speech. |
| `PRO 23:9` | `ODV` | Do not waste your breath talking to a fool; / he will only mock the sound wisdom you offer. |
| `PRO 23:10` | `OLV` | Do not push back the boundary stone of old, / nor trespass on the fields of the fatherless; |
| `PRO 23:10` | `ODV` | Never tamper with an old property marker, / or take over fields belonging to orphans; |
| `PRO 23:11` | `OLV` | for their Kinsman-Redeemer is mighty; / he himself will argue their case against you. |
| `PRO 23:12` | `OLV` | Turn your heart toward firm discipline, / and open your ears to sayings of knowledge. |
| `PRO 23:12` | `ODV` | Open your heart to moral training / and tune your ears to teachings of true knowledge. |
| `PRO 23:13` | `OLV` | Never keep discipline back from a youth; / should you strike him with the rod, he will live. |
| `PRO 23:14` | `OLV` | Apply the rod to him yourself, / and you will snatch his life back from Sheol. |
| `PRO 23:14` | `note` | transliterated consistently as ‘Sheol’ across all three tiers; |
| `PRO 23:15` | `OLV` | My son, should your heart grow wise, / my own heart will rejoice as well; |
| `PRO 23:16` | `OLV` | deep within, my inmost self will exult / when your lips utter upright words. |
| `PRO 23:17` | `OLV` | Never let your heart burn with envy at sinners, / but hold fast in the fear of Yahweh through every day; |
| `PRO 23:18` | `OLV` | for a true future surely waits, / and your hope will never be severed. |
| `PRO 23:20` | `OLV` | Keep clear of those who drown themselves in wine, / of those who feast greedily on meat; |
| `PRO 23:20` | `ODV` | Steer clear of heavy wine drinkers / and people who gorge themselves on feasts of meat; |
| `PRO 23:21` | `OLV` | for drunkards and gluttons are stripped to poverty, / and drowsy stupor dresses them in tatters. |
| `PRO 23:21` | `ODV` | for drunkards and gluttons end up impoverished, / and drowsy idleness leaves them dressed in rags. |
| `PRO 23:22` | `OLV` | Heed the father who brought you into being, / and never scorn your mother when she grows old. |
| `PRO 23:23` | `OLV` | Purchase truth and never sell it away— / take hold of wisdom, discipline, and understanding. |
| `PRO 23:23` | `ODV` | Invest in truth and never trade it away; / acquire wisdom, discipline, and understanding. |
| `PRO 23:24` | `OLV` | The father of a righteous child leaps with joy; / he who sires a wise child finds gladness in him. |
| `PRO 23:25` | `OLV` | Give gladness to your father and your mother; / let the woman who birthed you exult! |
| `PRO 23:26` | `OLV` | Hand over your heart to me, my son, / and keep your eyes fixed on my paths; |
| `PRO 23:26` | `ODV` | My son, entrust your heart to me, / and pay close attention to the paths I follow; |
| `PRO 23:27` | `OLV` | for a prostitute yawns like a deep trench, / and an adulterous woman traps like a narrow well. |
| `PRO 23:28` | `OLV` | She crouches in ambush like a bandit / and swells the ranks of the faithless among humankind. |
| `PRO 23:29` | `OLV` | Whose lot is woe? Whose cry is alas? / Whose share is quarreling? Whose voice is lament? / Whose wounds come for no cause? / Whose eyes stare red and bleary? |
| `PRO 23:30` | `OLV` | Those who tarry late over wine, / who come seeking out mixed blends. |
| `PRO 23:31` | `OLV` | Do not linger with your eyes on reddened wine, / as its bright bead flashes in the cup / and glides past the lips in smoothness. |
| `PRO 23:32` | `OLV` | At the last, its fangs strike like a serpent; / it pierces like a viper. |
| `PRO 23:33` | `OLV` | Your eyes will look on uncanny sights, / and your heart will speak twisted words. |
| `PRO 23:33` | `ODV` | Your eyes will gaze on strange illusions and forbidden attractions, / and your tongue will spill out wild, distorted talk. |
| `PRO 23:34` | `OLV` | You will be as one stretched out in the heart of the sea, / as one resting high atop the masthead. |
| `PRO 23:35` | `OLV` | “They struck me—yet I felt no ache; / they battered me—yet I never knew! / When will I wake? / I will seek it out once more!” |

### `ch_24.json` (`35` edits)

| Ref | Field | After (Pass 2B) |
|---|---|---|
| `PRO 24:2` | `OLV` | for their hearts mutter plans of havoc, / and their lips speak of trouble alone. |
| `PRO 24:3` | `OLV` | Wisdom raises a house, / and understanding sets it on firm footing; |
| `PRO 24:4` | `OLV` | knowledge fills its inner chambers / with every costly and delightful wealth. |
| `PRO 24:5` | `OLV` | A wise warrior holds true strength; / one steeped in knowledge fortifies his might, |
| `PRO 24:6` | `OLV` | for seasoned strategy steers a war, / and deliverance rests with many advisors. |
| `PRO 24:7` | `OLV` | Wisdom towers beyond a fool’s grasp; / at the gate he dares not open his mouth. |
| `PRO 24:8` | `OLV` | He who bends his thoughts toward harm / will be named a master of intrigue. |
| `PRO 24:9` | `OLV` | Even a fool’s plotting counts as sin, / and the scoffer stands loathsome to humankind. |
| `PRO 24:10` | `OLV` | If you grow slack in a day of tight distress, / tight indeed is your strength. |
| `PRO 24:11` | `OLV` | Deliver those marched away to die; / pull back the ones tottering toward slaughter. |
| `PRO 24:12` | `OLV` | Should you say, “See, we knew nothing of it,” / does not the Weigher of hearts discern it? / Does not the Guardian of your soul know, / and return to each person what his deed deserves? |
| `PRO 24:13` | `OLV` | Eat of the honey, my son, for it is good; / comb-honey runs sweet upon your palate. |
| `PRO 24:14` | `OLV` | Just so, know wisdom for your own soul: / find it, and a true future awaits, / and your hope will never be severed. |
| `PRO 24:15` | `OLV` | Do not ambush, O wicked one, the dwelling of the righteous, / nor lay waste his resting place; |
| `PRO 24:16` | `OLV` | for seven times the righteous may fall, yet he stands up anew, / while the wicked collapse in disaster. |
| `PRO 24:17` | `OLV` | Feel no gladness when your enemy goes down, / and keep your heart from exulting when he trips, |
| `PRO 24:17` | `ODV` | Never celebrate your enemy’s downfall, / and never let your heart cheer when he stumbles, |
| `PRO 24:18` | `OLV` | lest Yahweh watch and find the sight offensive, / and draw his wrath back from your foe. |
| `PRO 24:19` | `OLV` | Waste no anger over evildoers, / nor nurse envy toward the wicked; |
| `PRO 24:20` | `OLV` | for no future awaits the evil person; / the lamp of the wicked goes dark. |
| `PRO 24:20` | `ODV` | for evil people have no lasting future, / and the lamp of the wicked will flicker out for good. |
| `PRO 24:21` | `OLV` | Fear Yahweh, my son, and the king, / and keep your distance from restless dissenters; |
| `PRO 24:22` | `OLV` | for calamity springs from them without warning, / and who knows what ruin those two can deal? |
| `PRO 24:23` | `OLV` | These too belong to the wise: / Favoring one face over another in judgment is not good. |
| `PRO 24:24` | `OLV` | He who tells the wicked, “You stand in the right”— / peoples will curse him, / nations will condemn him; |
| `PRO 24:25` | `OLV` | yet those who reprove wrongdoing will know delight, / and a blessing of good will fall on them. |
| `PRO 24:26` | `OLV` | He who answers with candid words / offers a kiss upon the lips. |
| `PRO 24:27` | `OLV` | Set your labor in order outdoors, / and ready your fields to serve you; / only then raise your house. |
| `PRO 24:28` | `OLV` | Do not stand as a groundless accuser against your neighbor, / nor mislead with your lips. |
| `PRO 24:29` | `OLV` | Do not say, “As he treated me, so will I treat him; / I will hand back to that man what his deeds earned.” |
| `PRO 24:30` | `OLV` | I strolled beside the sluggard’s field, / past the vineyard of a person devoid of sense; |
| `PRO 24:31` | `OLV` | and look—thistles had sprung up across it all, / wild nettles blanketed its face, / and its wall of stones stood tumbled down. |
| `PRO 24:32` | `OLV` | I gazed closely and laid it to heart; / I watched, and took in its discipline: |
| `PRO 24:33` | `ODV` | Just a quick nap, a moment more of sleep, / just crossing the hands to rest a bit longer— |
| `PRO 24:34` | `OLV` | and poverty comes prowling upon you, / and want like a warrior bearing a shield. |

---

## 4. Post-Edit Verification Output

- **Pass 2A anchor check:** `13 / 13` verbatim substring anchors verified intact across all `12` Pass 2A edited notes.
- **Pass 2B hygiene & typography sweep:** `0` errors across all `98` verses (`OAV`/`OLV`/`ODV` + `exegetical_note`).
- **`verify_wisdom.verify_range("PRO", range(22, 25))`:**
  - `chapters: 3`, `verses: 98`, `poetry: 98`, `h3068: 9`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 9`, `olv_yahweh: 9`, `odv_yahweh: 9`, `sheol_ok: 1`, `kq_ok: 14`, `kq_total: 14`, `kq_pairs: 18`, `auditor_ok: 0`
  - `warnings: []`, `info: []`
  - `issues: ['PRO 22: missing auditor_model', 'PRO 23: missing auditor_model', 'PRO 24: missing auditor_model']` *(only the 3 expected Pass 3 notices)*
- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)`:**
  - `ch 22`: `([], [])`, `auditor_model=''`
  - `ch 23`: `([], [])`, `auditor_model=''`
  - `ch 24`: `([], [])`, `auditor_model=''`
