# Pass 2B Audit Report — Proverbs (`PRO`) Chapters 28–29

> **Scope:** `translations/ot/PRO/ch_28.json` and `ch_29.json` (`2` chapters, `55` verses, `433` WLC tokens).  
> **Pass Focus:** Clean-room de-echoing (KJV, ESV, NIV, NASB, BSB, CSB), proverbial rhythm, poetic parallelism, doublet/leitmotif harmonization (`PRO 1–27`), and typography/hygiene sweep.  
> **Pass 2A Preservation:** All `4` Pass 2A `exegetical_note` edits (`28:19, 22, 23, 25`) verified intact verbatim. **`auditor_model`:** Preserved as `""` on both chapters (Pass 3 stamps it).

---

## 1. Summary Metrics & Hard Gates

| Gate | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / Verses | `2` / `55` (`28` + `27`) | `2` / `55` | PASS |
| `is_poetry` / Line-Count Parity | `55/55` poetic, `0` monocola, `28:10` tricolon | `55/55` poetic, `0` monocola, `28:10` = `3/3/3` lines | PASS |
| Divine Name `H3068` (`YHWH` / `Yahweh`) | `5/5/5` (`28:5, 25; 29:13, 25, 26`) | `5/5/5`, `0` all-caps `LORD` | PASS |
| `H7585` (`Sheol`) / `H3069` / `H3050` | `0` / `0` / `0` | `0` / `0` / `0` | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`28:8, 28:16`) | `2/2` Qere in primary tiers; K & Q documented | PASS |
| Pass 2A `exegetical_note` Fixes | `4/4` preserved verbatim (`28:19, 22, 23, 25`) | `4/4` verified intact | PASS |
| Hygiene Sweep (Quotes/Brackets/Archaisms/Greek) | `0` ASCII quotes, balanced curly quotes, `0` `[...]`/contractions in `OLV`/`ODV`, `0` `shall`/`behold`, `0` doubled words/markup/meta, NFC Greek, `0` bare OXIA | All clean (`28:17` `grave` translates `בּוֹר` `H953a`, not `שְׁאוֹל`; `2` `shall`→`will` cleaned in LXX glosses `28:10, 29:18`) | PASS |
| Word Ratio Window (`0.85–4.20`) | All `55 × 3` tiers inside range | All clean (highest: `29:4` `ODV` = `23/7 = 3.29`, `28:19` `ODV` = `26/8 = 3.25`) | PASS |
| 4-Gram Echo Check (`48` Benchmark Lines) | Break commercial 4+ word echoes in `OLV`/`ODV` | **`0` hits in `ODV`**; only `5` unavoidable literal Hebrew idioms in `OLV` (`in his own eyes`, `is a wicked ruler`, `of bread a man will`, `the poor and the oppressor`, `abomination to the wicked`) | PASS |
| `auditor_model` untouched | `""` on `ch_28` & `ch_29` | `""` on both | PASS |

---

## 2. Doublets, Leitmotifs & Intra-Chapter Harmonization

- **`תּוֹרָה` (`H8451`) in `OLV`:** Locked consistently to **`instruction`** across all `4` occurrences (`28:4 bis, 7, 9; 29:18`), matching `glossary_wisdom.json` primary gloss and eliminating ESV/KJV `the law` echoes.
- **`28:6` ↔ `19:1` (and `28:18` dual `דְּרָכַיִם`):** Aligned `OLV` to `19:1` (`A poor person walking in integrity fares better / than one crooked in two ways, though wealthy.`), echoed in `28:18` (`crooked in two ways`).
- **`28:19` ↔ `12:11`:** Aligned `OLV` to `12:11` (`ground`, `empty pursuits`) while preserving the sharp verbal irony of repeated `יִשְׂבַּע` (`will have his fill of bread ... will have his fill of poverty` in `OLV`; `get all the food ... get all the poverty` in `ODV`).
- **`28:21` ↔ `24:23`:** Aligned `OLV` to `24:23` (`Favoring one face over another is not good,`).
- **`28:12` ↔ `28:28` ↔ `29:2` ↔ `29:16`:** Distinguished `28:12` (`יְחֻפַּשׂ`, `slip out of sight`) from `28:28` (`יִסָּתֵר`, `hide away`), linked `28:12/28:28` (`ascend`), and linked `28:28/29:2/29:16` (`multiply`).
- **`29:1` ↔ `6:15b`:** Restored near-verbatim doublet parity in both `OLV` (`in a single flash will be smashed beyond cure.`) and `ODV` (`in a single instant will be crushed beyond recovery.`).
- **`29:3` ↔ `28:7`:** Synced `רֹעֶה` (`H7462c`) (`keeps company with` in `OLV`, `runs with` in `ODV`).
- **`29:13` ↔ `22:2`:** Synced `OLV` (`share the same ground:`).
- **`29:20` ↔ `26:12`:** Synced line 2 verbatim in both `OLV` (`More hope awaits a fool than him.`) and `ODV` (`Even a fool has more hope than that person.`).
- **`29:22` ↔ `15:18`, `22:24`, `28:25`:** Synced `יְגָרֶה מָדוֹן` → `kindles strife` (`OLV` in `28:25, 29:22` matching `15:18`), `ruled by fury` (`OLV` `29:22` matching `22:24`), and `sparks quarrels` (`ODV` `29:22` matching `15:18`).
- **`29:18` (`חָזוֹן`/`פָּרַע III`) & `29:23` (`שׁפל` root-play):** Kept `Without prophetic revelation, a people runs unrestrained` and sharpened `lays him low / lowly in spirit takes hold of honor` with zero commercial echo.

---

## 3. Itemized Surgical Edits (`63` Field Edits Across `47` Verses)

### Proverbs 28 (`25` `OLV`, `9` `ODV`, `1` `exegetical_note` — `28:1, 2` untouched)

| Verse | Tier | Final Edited Text / Note Change | Reason |
|---|---|---|---|
| `28:3` | `OLV` | `One in poverty who crushes the weak\nis a pounding rain leaving no bread.` | De-echo ESV/NIV/CSB `A poor man who oppresses... leaving no food` |
| `28:4` | `OLV` | `Those who abandon instruction praise the wicked,\nbut those who guard instruction contend against them.` | Break 8-word ESV/KJV echo; lock `תּוֹרָה`→`instruction` |
| `28:5` | `OLV` | `Evil people fail to discern justice,\nbut those who seek Yahweh discern everything.` | Break CSB/KJV `Evil people do not understand justice` / `all things` |
| `28:6` | `OLV` | `A poor person walking in integrity fares better\nthan one crooked in two ways, though wealthy.` | Break NASB/ESV 9-word echo; sync doublet `19:1` |
| `28:7` | `OLV` / `ODV` | `OLV`: `A discerning son guards instruction,\nbut whoever keeps company with gluttons puts his father to shame.` · `ODV`: `...brings disgrace on his father.` | Break ESV/NIV `is a discerning son` / `companion of gluttons disgraces his father` |
| `28:8` | `OLV` | `One who swells his wealth with interest and usury\namasses it for someone kind to the weak.` | Break ESV `Whoever multiplies his wealth by interest... generous to the poor` |
| `28:9` | `OLV` | `Should someone turn aside his ear from instruction,\nhis very prayer stands as an abomination.` | Break ESV/KJV `turns away his ear from hearing the law, even his prayer is an abomination` |
| `28:10` | `OLV` / `Note` | `OLV`: `One who misguides the upright onto an evil road\nwill himself plunge into his very own pit,\nwhile the blameless will inherit what is good.` · `Note`: `shall`→`will` (2× in LXX gloss) | Break ESV/NASB `will fall into his own pit`; remove `shall` from note |
| `28:11` | `OLV` | `In his own eyes a rich man deems himself wise,\nbut a discerning poor one searches him through.` | Break NASB/ESV `A rich person is wise in his own eyes`; preserve fronted Hebrew |
| `28:12` | `OLV` | `When the righteous exult, splendor abounds,\nbut as the wicked ascend, people slip out of sight.` | Break NIV 8-word & ESV 6-word echo; distinguish `יְחֻפַּשׂ` vs `28:28` |
| `28:13` | `OLV` / `ODV` | `OLV`: `One who conceals his offenses will never thrive,\nbut whoever confesses them and turns away receives compassion.` · `ODV`: `Anyone who covers up his sins will never prosper,\nbut whoever admits them and turns away will be shown mercy.` | Break famous ESV/KJV/NASB echoes |
| `28:14` | `OLV` / `ODV` | `OLV`: `Blessed is the one who lives in constant awe,\nbut a person hardening his heart sinks into disaster.` · `ODV`: `Fortunate is anyone who stays reverently vigilant,\nbut anyone with a hardened heart will stumble into disaster.` | Break NASB 9-word & ESV 6-word echoes |
| `28:15` | `OLV` / `ODV` | `OLV`: `A roaring lion, a rushing bear—\nsuch is a wicked ruler set over a helpless people.` · `ODV`: `A wicked ruler lording it over vulnerable people\nis as deadly as a roaring lion and a rushing bear.` | Break ESV 13-word echo; mirror Hebrew asyndetic simile |
| `28:16` | `OLV` | `A prince devoid of insight multiplies extortion,\nbut whoever despises crooked gain lengthens his days.` | Break ESV 12-word echo; preserve Qere `שֹׂנֵא` & `מַעֲשַׁקּוֹת` |
| `28:17` | `ODV` | `Someone burdened with the guilt of murder\nwill stay on the run until the grave; let no one step in to shield him.` | Break ESV/CSB `will be a fugitive until` |
| `28:18` | `OLV` | `One who walks blamelessly will be rescued,\nbut one crooked in two ways will fall in one of them.` | Echo `28:6` dual `דְּרָכַיִם`; break NIV `kept safe` |
| `28:19` | `OLV` / `ODV` | `OLV`: `One who tills his ground will have his fill of bread,\nbut one who chases empty pursuits will have his fill of poverty.` · `ODV`: `Those who work their land will get all the food they want,\nwhile those who chase empty schemes will get all the poverty they can handle.` | Break ESV 9-word & NIV/CSB `plenty of food`; sync `12:11` & repeat `יִשְׂבַּע` |
| `28:20` | `OLV` | `A person of steady faithfulness brims with blessings,\nbut one who rushes after wealth will not be acquitted.` | Break ESV `will abound with blessings` / `will not go unpunished` |
| `28:21` | `OLV` | `Favoring one face over another is not good,\nyet for a morsel of bread a man will transgress.` | Break ESV/NASB 13-word echo; sync `24:23` |
| `28:22` | `OLV` | `One with an envious eye chases wealth in haste,\nunaware that scarcity is overtaking him.` | Break ESV echo; preserve `רַע עָיִן` idiom |
| `28:23` | `OLV` | `One who reproves another wins greater favor in the end\nthan the one with a flattering tongue.` | Break ESV 7-word echo |
| `28:24` | `OLV` | `One who plunders father and mother, saying, “There is no offense,”\njoins ranks with a destroyer.` | Break ESV/NASB/KJV 12-word echo; restore MT `and` |
| `28:25` | `OLV` | `An insatiable spirit kindles strife,\nbut whoever relies on Yahweh will flourish.` | Break ESV 8-word echo; sync `15:18` `kindles strife` |
| `28:26` | `OLV` / `ODV` | `OLV`: `Relying on one’s own heart proves a fool,\nbut walking in wisdom brings rescue.` · `ODV`: `Anyone who relies solely on his own thinking is a fool,\nbut someone who follows wisdom will come through safely.` | Break famous ESV/KJV/NASB/CSB echoes in both tiers |
| `28:27` | `OLV` / `ODV` | `OLV`: `Giving to the poor brings no lack,\nbut whoever averts his eyes invites many curses.` · `ODV`: `Generous people who give to the needy will never go lacking,\nbut those who look the other way will draw down many curses.` | Break ESV/NIV echoes |
| `28:28` | `OLV` / `ODV` | `OLV`: `When the wicked ascend, people hide away,\nbut at their ruin the righteous multiply.` · `ODV`: `When wicked leaders seize control, people duck for cover,\nbut when those rulers perish, righteous people thrive.` | Break ESV 10-word & NIV `go into hiding` echoes; sync `28:12` & `29:2` |

### Proverbs 29 (`21` `OLV`, `6` `ODV`, `1` `exegetical_note` — `29:6, 10, 11, 16, 21, 24` untouched)

| Verse | Tier | Final Edited Text / Note Change | Reason |
|---|---|---|---|
| `29:1` | `OLV` / `ODV` | `OLV`: `One who hardens his neck under repeated reproof\nin a single flash will be smashed beyond cure.` · `ODV`: `Someone who stays stubborn despite repeated warnings\nin a single instant will be crushed beyond recovery.` | Sync verbatim doublet `6:15b`; de-echo ESV/NASB |
| `29:2` | `OLV` | `When the righteous multiply, the people celebrate,\nbut when a wicked one holds sway, a people groans.` | Break 16-word ESV/CSB/KJV/NASB verbatim echo; sync `28:28` |
| `29:3` | `OLV` / `ODV` | `OLV`: `A man devoted to wisdom brings gladness to his father,\nbut whoever keeps company with prostitutes ruins his wealth.` · `ODV`: `Anyone who loves wisdom gives his father joy,\nbut someone who runs with prostitutes throws his wealth away.` | Break ESV 14-word & NIV echoes; sync `28:7` |
| `29:4` | `OLV` | `Through justice a king steadies a land,\nbut a ruler given to exactions tears it down.` | Break ESV/NIV `By justice a king` |
| `29:5` | `OLV` / `ODV` | `OLV`: `One who lavishes flattery on his neighbor\nstretches a net across his steps.` · `ODV`: `Anyone who charms his neighbor with smooth flattery\nis laying a trap right under his feet.` | Break ESV 11-word echo; restore `פְּעָמָיו` (`steps`) |
| `29:7` | `OLV` / `ODV` | `OLV`: `The righteous knows the cause of the weak,\nbut the wicked cannot grasp such knowledge.` · `ODV`: `A righteous person defends the poor’s cause,\nbut a wicked person has no mind to understand it.` | Break ESV & NIV echoes |
| `29:8` | `OLV` | `Mockers fan a city into flames,\nbut wise people turn anger back.` | Break ESV 10-word echo |
| `29:9` | `OLV` | `Should a wise person dispute in court against a fool,\nthere comes only raging and laughter, never rest.` | Break NIV 10-word & ESV 8-word echoes; keep pronoun ambiguity |
| `29:12` | `OLV` | `When a ruler gives ear to falsehood,\nevery minister serving him turns wicked.` | Break NIV 10-word & ESV echoes |
| `29:13` | `OLV` | `The poor and the oppressor share the same ground:\nYahweh shines light on the eyes of them both.` | Break NIV 9-word & ESV 6-word echoes; sync `22:2` |
| `29:14` | `OLV` | `When a king judges the weak in faithfulness,\nhis throne endures forever.` | Break KJV/ESV/NASB/CSB `his throne will be established forever` |
| `29:15` | `OLV` | `Rod and reproof together yield wisdom,\nbut a youth turned loose shames his mother.` | Break ESV `brings shame to his mother`; show sg. `יִתֵּן` |
| `29:17` | `OLV` | `Discipline your son; he will grant you rest\nand shower delights upon your soul.` | Break ESV 10-word echo |
| `29:18` | `OLV` / `ODV` / `Note` | `OLV`: `Without prophetic revelation, a people runs unrestrained,\nbut blessed is whoever guards instruction.` · `ODV`: `...anyone who obeys the law.` · `Note`: `shall`→`will` (LXX gloss) | Break famous ESV/NIV echo; lock `תּוֹרָה`→`instruction` in `OLV`; remove `shall` |
| `29:19` | `OLV` | `Words alone cannot discipline a servant;\neven when he grasps them, he offers no reply.` | Break ESV `for though he understands, he` |
| `29:20` | `OLV` / `ODV` | `OLV`: `Have you observed someone hasty with his words?\nMore hope awaits a fool than him.` · `ODV`: `Have you ever met someone who blurts out words without thinking?\nEven a fool has more hope than that person.` | Break ESV 15-word echo; sync twin `26:12` |
| `29:22` | `OLV` | `An angry person kindles strife,\nand one ruled by fury multiplies transgression.` | Break ESV/CSB echoes; sync `15:18`, `22:24`, `28:25` |
| `29:23` | `OLV` | `A person’s pride lays him low,\nbut the lowly in spirit takes hold of honor.` | Break ESV 8-word echo; keep `שׁפל` paronomasia |
| `29:25` | `OLV` | `Dread of mortals sets a snare,\nbut one who relies on Yahweh is lifted to safety.` | Break ESV echo; sync `28:25` `relies on Yahweh` |
| `29:26` | `OLV` | `Crowds seek a ruler’s face,\nbut from Yahweh comes a person’s justice.` | Break NASB/CSB 7-word & ESV echoes; restore `face` & fronted `מֵיְהוָה` |
| `29:27` | `OLV` | `To the righteous, an unjust person is an abomination;\nto the wicked, one of upright way is an abomination.` | Break ESV 6-word & 7-word echoes; keep `H8441` lock |

---

## 4. Post-Edit Verification Output

```text
verify_wisdom.verify_range("PRO", range(28, 30)):
{'book': 'PRO', 'chapters': 2, 'verses': 55, 'issues': ['PRO 28: missing auditor_model', 'PRO 29: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 5, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 5, 'olv_yahweh': 5, 'odv_yahweh': 5, 'poetry': 55, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}

export_bible.audit_ot_chapter("PRO", 28, src, tr): ([], [])
export_bible.audit_ot_chapter("PRO", 29, src, tr): ([], [])
ALL POST-EDIT ASSERTIONS PASSED
```
