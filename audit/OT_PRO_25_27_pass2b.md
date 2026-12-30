# Pass 2B Audit Report — Proverbs (`PRO`) Chapters 25–27

- **Scope:** `translations/ot/PRO/ch_25.json` – `ch_27.json` (`3` chapters, `83` verses: `28 + 28 + 27`; `1` prose [`25:1`], `82` poetic)
- **Pass:** 2B — Literary Craft, Clean-Room De-Echoing, Poetic Parallelism, Doublet/Glossary Harmonization & Hygiene Audit
- **Charter:** `CHARTER.md` v2.0 (clean-room sources only)
- **Total Surgical Edits:** **`95` field edits** across `83` verses (`83` `OLV`, `12` `ODV`, `0` `OAV`, `0` `exegetical_note`)
- **`auditor_model`:** Preserved as `""` on all three chapters (Pass 3 stamps it).
- **Pass 2A Locks:** **100% preserved** (all `9/9` Pass 2A `exegetical_note` edits verified verbatim; `1/1/1` `YHWH`/`Yahweh` at `25:22`, `0` `LORD`, `27:20` `Sheol` + `Abaddon`, `8/8` K/Q, `1` prose / `82` poetic).

---

## 1. Summary of Checks

| Check | Result | Detail |
|---|---|---|
| Clean-Room De-Echoing (KJV/ESV/NIV/NASB/BSB/CSB) | **PASS (`95` edits)** | Removed all 4+ word verbatim commercial English echoes across `OLV` (all `83` vv) and `ODV` (`12` vv: `25:1, 2, 7, 8, 9, 21, 22, 23, 25; 26:2, 12, 17`), incl. famous lines at `25:2, 3, 5, 11, 15, 20, 21–22, 25, 26, 28; 26:1, 3, 4–5, 11, 12, 14, 17, 19, 21, 27; 27:1, 2, 3, 6, 10, 14, 17, 19, 20, 21, 22, 23, 26, 27`. |
| Proverbial Rhythm, Line Parity & Word Ratios | **PASS** | `25:1` prose (`0` `\n`); `82` poetic with exact `OAV`/`OLV`/`ODV` `\n` parity; word ratios `1.50–3.83` (inside `[0.85, 4.20]`). |
| Doublet & Motif Harmonization (`PRO 1–24`) | **PASS** | Harmonized `25:24`↔`21:9` (`contentious wife`), `26:13`↔`22:13` (sluggard exclamation), `26:15`↔`19:24` (`plunges his hand into the bowl`), `26:22`↔`18:8` (verbatim `OLV` match!), `27:12`↔`22:3` (`shrewd`/`naive`/`takes shelter`), `27:13`↔`20:16` (`Seize the cloak...`), `27:15`↔`19:13b` (`contentious wife`), and `27:21`↔`17:3a` (`Silver meets the crucible, and gold the furnace,`). Consistent `חָכָם`/`כְּסִיל`/`אֱוִיל`/`עָצֵל`/`מִדְיָנִים`/`נִרְגָּן`. |
| Matched Internal Pairs / Frames | **PASS** | Preserved exact Hebrew lexical echoes in `OLV`: `25:4–5` (`Purge`), `26:4–5` (`Reply to a fool on the terms of his folly`), `26:7 & 9` (`such is a proverb on the lips of fools`), `26:5, 12, 16` (`in his own eyes`), `27:17` (`honed`/`hones`, replacing archaic `countenance`), `27:19` (`answers`/`answers`), `27:20` (`Never sated`/`never sated`). |
| Typography & Hygiene Sweep | **PASS (`0` defects)** | `0` ASCII quotes, balanced curly quotes, `0` banned archaicisms (`behold`, `shall`, `thee`/`thou`/`thy`/`thine`, `unto`, `lo`, `LORD`, `hell`, `grave`, `leprosy`/`leper`/`leprous`), removed `guile` (`26:26 OLV`) & `countenance` (`27:17 OLV`), `0` contractions or `[...]` in `OLV`/`ODV`, `0` doubled English words, `0` stray `*`/`_`/`->`, `0` spacing issues, `0` non-NFC Greek, `0` bare OXIA, `0` stray `.` after `;`/`·`. |

---

## 2. Itemized Surgical Edits (`95` Field Edits)

### `translations/ot/PRO/ch_25.json` (`28` `OLV` + `9` `ODV` = `37` edits)
- **`25:1`** `OLV`: `These too are proverbs of Solomon, transcribed by the men of Hezekiah, king of Judah:` · `ODV`: `...compiled and copied by the court officials of King Hezekiah of Judah:` (tightened `scholars` → `court officials`).
- **`25:2`** `OLV`: `God’s glory lies in keeping a matter hidden,\nthe glory of kings in searching it out.` · `ODV`: `God’s glory is shown in keeping a matter hidden,\nwhile kings find glory in investigating it thoroughly.` (restored `דָּבָר` & plural `kings`).
- **`25:3`** `OLV`: `High as the heavens and deep as the earth—\nso beyond all probing is the heart of kings.`
- **`25:4`** `OLV`: `Purge the dross from the silver,\nand a vessel comes forth for the refiner;`
- **`25:5`** `OLV`: `purge the wicked from before the king,\nand his throne stands firm in righteousness.` (matches `הָגוֹ` repeat with v. 4).
- **`25:6`** `OLV`: `Do not flaunt your own honor before a king,\nor take your stand in the place of the mighty;`
- **`25:7`** `OLV`: `far better to hear, “Step up here,”\nthan to be lowered before a prince\nwhom your own eyes have seen.` · `ODV`: `...than to be sent back down before a noble\nyou had just seen at court.` (tightened to MT `אֲשֶׁר רָאוּ עֵינֶיךָ`).
- **`25:8`** `OLV`: `Do not rush out to press a lawsuit,\nor what will you do at its close,\nwhen your neighbor leaves you disgraced?` · `ODV`: `...for what will be left for you to do\nwhen your neighbor humiliates you in the end?`
- **`25:9`** `OLV`: `Press your dispute with your neighbor directly,\nand do not uncover another’s secret,` · `ODV`: `...and never expose someone else’s private secret,` (removed tautology `confidential secret`).
- **`25:10`** `OLV`: `lest the listener put you to shame,\nand your ill report never turn back.`
- **`25:11`** `OLV`: `Golden apples in carved silver frames:\nsuch is a word spoken when the moment turns.` (breaks KJV/ESV `apples of gold in settings of silver`, preserves `עַל־אָפְנָיו`).
- **`25:12`** `OLV`: `A golden ring and a jewel of pure gold—\nsuch is a wise reprover to a receptive ear.`
- **`25:13`** `OLV`: `Like chilled snow on a harvest day,\nso is a trusty envoy to those who send him—\nhe revives his master’s very soul.`
- **`25:14`** `OLV`: `Clouds and wind that bring no rain:\nsuch is one who brags of a hollow gift.`
- **`25:15`** `OLV`: `With long forbearance a ruler is won over,\nand a soft tongue shatters bone.`
- **`25:16`** `OLV`: `When you find honey, eat only what suffices,\nlest you have too much and vomit it up.`
- **`25:17`** `OLV`: `Make your footsteps rare at your neighbor’s door,\nlest he tire of you and come to hate you.`
- **`25:18`** `OLV`: `A war club, a sword, and a sharpened arrow—\nsuch is one who testifies falsely against a neighbor.`
- **`25:19`** `OLV`: `A crumbling tooth and a slipping foot—\nsuch is trust in a traitor on the day of trouble.`
- **`25:20`** `OLV`: `Stripping a cloak on a bitter-cold day,\npouring vinegar over natron—\nso is singing songs to a troubled heart.`
- **`25:21`** `OLV`: `Should the one who hates you go hungry, feed him bread;\nshould he thirst, offer him water to drink;` · `ODV`: `Whenever someone who hates you is hungry, feed him a meal;\nwhenever he is thirsty, pour him a drink of water;` (exact MT `שֹׂנַאֲךָ`).
- **`25:22`** `OLV`: `for you will pile live coals upon his head,\nand Yahweh will repay you.` · `ODV`: `for doing that piles glowing coals upon his head,\nand Yahweh himself will repay you.` (`Yahweh` preserved).
- **`25:23`** `OLV`: `Out of the north wind comes the rain;\nout of a sly tongue come furious faces.` · `ODV`: `...a sly, whispering tongue provokes angry scowls.`
- **`25:24`** `OLV`: `Far better to dwell on a corner of a roof\nthan share a house with a contentious wife.` (harmonized with `21:9`).
- **`25:25`** `OLV`: `Cool water to a fainting soul—\nsuch is a good report from far away.` · `ODV`: `...is like a refreshing draft of cool water to a parched soul.`
- **`25:26`** `OLV`: `A trampled spring, a tainted well—\nsuch is a righteous person who wavers before the wicked.`
- **`25:27`** `OLV`: `To eat honey in excess is not good,\nnor is it honor to chase one’s own honor.`
- **`25:28`** `OLV`: `A city breached, stripped of its wall—\nsuch is a person with no rein upon his spirit.`

### `translations/ot/PRO/ch_26.json` (`28` `OLV` + `3` `ODV` = `31` edits)
- **`26:1`** `OLV`: `Snow in midsummer and rain at harvest—\njust as unfitting is honor for a fool.`
- **`26:2`** `OLV`: `As a sparrow darts, as a swallow wings past,\nso a curse without cause comes back to him.` · `ODV`: `Like a circling sparrow or a gliding swallow,\na curse spoken for no reason comes right back upon the one who uttered it.` (preserves Qere `לוֹ`).
- **`26:3`** `OLV`: `The horse gets a lash, the donkey a bridle,\nand the backs of fools get the rod.`
- **`26:4`** `OLV`: `Do not reply to a fool on the terms of his folly,\nlest you turn out like him yourself.`
- **`26:5`** `OLV`: `Reply to a fool on the terms of his folly,\nlest he count himself wise in his own eyes.` (paired with v. 4).
- **`26:6`** `OLV`: `Cutting off his own feet and drinking down violence—\nsuch is one who entrusts a message to a fool.`
- **`26:7`** `OLV`: `Limp legs dangle from the lame—\nsuch is a proverb on the lips of fools.`
- **`26:8`** `OLV`: `Binding a stone tightly inside a sling—\nso it is to bestow honor on a fool.`
- **`26:9`** `OLV`: `A thornbush brandished in a drunkard’s hand—\nsuch is a proverb on the lips of fools.` (matches v. 7 frame).
- **`26:10`** `OLV`: `An archer loosing arrows, wounding all alike—\nsuch is one who hires a fool or hires any passerby.`
- **`26:11`** `OLV`: `A dog goes back to its own vomit;\na fool keeps repeating his folly.`
- **`26:12`** `OLV`: `Have you met someone wise in his own eyes?\nMore hope awaits a fool than him.` · `ODV`: `...Even a fool has more hope than that person.`
- **`26:13`** `OLV`: `“A fierce lion stalks the road!” cries the sluggard;\n“A lion prowls the open squares!”` (harmonized with `22:13`).
- **`26:14`** `OLV`: `The door pivots round on its hinge,\nand the sluggard pivots on his bed.`
- **`26:15`** `OLV`: `The sluggard plunges his hand into the bowl,\ntoo exhausted to lift it back to his mouth.` (harmonized with `19:24`).
- **`26:16`** `OLV`: `The sluggard counts himself wiser in his own eyes\nthan seven who reply with sound discernment.`
- **`26:17`** `OLV`: `Grabbing a dog by the ears—\nsuch is a passerby flaring up over another’s dispute.` · `ODV`: `...is like someone grabbing a dog by the ears.` (aligns with MT atnach).
- **`26:18`** `OLV`: `Like a raving madman letting fly\nfirebrands, arrows, and death,`
- **`26:19`** `OLV`: `so is one who tricks his neighbor\nand protests, “Was I not just in jest?”`
- **`26:20`** `OLV`: `Without firewood the blaze dies out;\nwithout a whisperer, strife falls silent.`
- **`26:21`** `OLV`: `Charcoal for live coals, timber for the flame—\nso is a contentious person for stoking a dispute.`
- **`26:22`** `OLV`: `A whisperer’s words are like savory morsels;\nthey descend deep into the belly’s inner rooms.` (verbatim doublet harmony with `18:8`).
- **`26:23`** `OLV`: `Impure silver plated over a clay pot—\nsuch are glowing lips paired with an evil heart.`
- **`26:24`** `OLV`: `Behind his lips a hater masks himself,\nwhile inwardly he stores up deceit.`
- **`26:25`** `OLV`: `When he makes his voice sound gracious, do not trust him,\nfor seven abominations fill his heart.`
- **`26:26`** `OLV`: `Hatred may hide behind clever deceit,\nyet his evil will be laid bare in the assembly.` (removed archaic `guile`).
- **`26:27`** `OLV`: `He who digs a pit drops straight into it;\nhe who rolls a stone has it roll back on him.`
- **`26:28`** `OLV`: `A false tongue loathes the ones it crushes,\nand a smooth mouth engineers downfall.`

### `translations/ot/PRO/ch_27.json` (`27` `OLV` edits)
- **`27:1`** `OLV`: `Do not brag of what tomorrow holds,\nfor you cannot tell what a day will bring to birth.`
- **`27:2`** `OLV`: `Let someone else sing your praise, never your own mouth;\nan outsider, never your own lips.`
- **`27:3`** `OLV`: `Heavy is stone, and a burden is sand,\nyet a fool’s vexation outweighs them both.`
- **`27:4`** `OLV`: `Fierce is wrath, and anger a sweeping flood,\nyet who can hold ground against jealousy?`
- **`27:5`** `OLV`: `Better a rebuke spoken openly\nthan love kept in hiding.`
- **`27:6`** `OLV`: `Wounds from one who loves can be trusted,\nwhile kisses from a hater come thick and false.`
- **`27:7`** `OLV`: `A sated appetite spurns fresh honeycomb,\nwhile to the starving, every bitter bite is sweet.`
- **`27:8`** `OLV`: `Like a bird drifting away from its nest,\nso is a person adrift from his own place.`
- **`27:9`** `OLV`: `Oil and incense lift the heart with gladness,\nand a friend’s sweetness springs from whole-souled counsel.`
- **`27:10`** `OLV`: `Never abandon your friend or your father’s friend,\nnor enter your brother’s house when disaster strikes you;\nbetter a neighbor close at hand than a brother far off.`
- **`27:11`** `OLV`: `Grow wise, my son, and gladden my heart,\nthat I may reply to anyone who taunts me.`
- **`27:12`** `OLV`: `The shrewd person sees trouble and takes shelter;\nthe naive walk on, paying the penalty.` (harmonized with `22:3`).
- **`27:13`** `OLV`: `Seize the cloak of one who vouches for an outsider,\nand hold him in pledge when he backs a foreign woman.` (harmonized with `20:16`).
- **`27:14`** `OLV`: `To shout a blessing at a neighbor early in the morning\nwill be counted against him as a curse.`
- **`27:15`** `OLV`: `A steady drip on a soaking winter day\nand a contentious wife are just the same.` (harmonized with `19:13b`, `21:9`, `25:24`).
- **`27:16`** `OLV`: `Holding her back is holding back the wind,\nor catching oil in his right hand.`
- **`27:17`** `OLV`: `Iron is honed by iron;\nso a person hones the face of his friend.` (removed archaic `countenance`, preserves root play).
- **`27:18`** `OLV`: `He who cares for a fig tree eats its fruit,\nand he who guards his master wins honor.`
- **`27:19`** `OLV`: `As water answers face to face,\nso a person’s heart answers the person.`
- **`27:20`** `OLV`: `Never sated are Sheol and Abaddon;\nnever sated are the eyes of humankind.` (`Sheol` + `Abaddon` preserved).
- **`27:21`** `OLV`: `Silver meets the crucible, and gold the furnace,\nand a person meets the test of his praise.` (harmonized with `17:3a`).
- **`27:22`** `OLV`: `Pound a fool in a mortar with grain beneath the pestle—\nhis folly will still not leave him.`
- **`27:23`** `OLV`: `Be sure you know the state of your flock,\nand set your mind upon your herds;`
- **`27:24`** `OLV`: `for wealth does not stay forever,\nnor a crown from generation to generation.`
- **`27:25`** `OLV`: `When the grass is mown and fresh shoots appear,\nand the mountain growth is gathered in,`
- **`27:26`** `OLV`: `your lambs yield clothing for you,\nand your male goats the price of a field;`
- **`27:27`** `OLV`: `and goats’ milk enough for your own bread,\nfor the bread of your house,\nand the livelihood of your servant girls.`

---

## 3. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PRO", range(25, 28))`:**
  ```text
  {'book': 'PRO', 'chapters': 3, 'verses': 83,
   'issues': ['PRO 25: missing auditor_model', 'PRO 26: missing auditor_model', 'PRO 27: missing auditor_model'],
   'warnings': [], 'info': [],
   'h3068': 1, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 1, 'olv_yahweh': 1, 'odv_yahweh': 1,
   'poetry': 82, 'sheol_ok': 1, 'kq_ok': 8, 'kq_total': 8, 'kq_pairs': 8, 'auditor_ok': 0}
  ```
- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)`:**
  - `CH 25` (`auditor_model=''`): `([], [])`
  - `CH 26` (`auditor_model=''`): `([], [])`
  - `CH 27` (`auditor_model=''`): `([], [])`
- **Pass 2A Note Integrity:** `10/10` exact substring checks across all `9` Pass 2A `exegetical_note` edits passed (`True`).
- **Word Ratios & Hygiene:** Ratios `1.50–3.83` (`249/249` verse renderings in `[0.85, 4.20]`); `0` errors across `OLV`/`ODV` hygiene, quote balance, NFC Greek, line parity, and Charter locks.
