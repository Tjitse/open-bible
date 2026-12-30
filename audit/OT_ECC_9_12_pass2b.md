# Pass 2B Literary & Clean-Room Audit Report — Ecclesiastes (`ECC`) Chapters 9–12

- **Corpus / Scope:** `ECC 9–12` (`4` chapters, `62` verses, `834` WLC/OSHB tokens — final Ecclesiastes batch)
- **Stage:** Pass 2B Literary / Clean-Room De-Echoing Audit (zero commercial translation echoes; poetic cadence; strict Charter hygiene & hard-lock preservation)
- **Governance:** `CHARTER.md` (v2.0), `data/ot/ECC/brief_ECC.md`, `data/ot/glossary_wisdom.json`, `exports/audit/OT_ECC_9_12_pass2a.md`
- **Files Audited & Surgically Edited:** `translations/ot/ECC/ch_09.json` .. `ch_12.json` (**`auditor_model: ""` preserved** on all 4 files per Pass 2B contract; Pass 3 stamps `auditor_model`)

---

## 1. Executive Summary

While `ECC 9–12` entered Pass 2B with flawless MT fidelity, `OAV` precision, apparatus accuracy, and `ODV` originality, close adversarial auditing revealed pervasive near-verbatim and exact verbatim echoes of commercial English translations (chiefly ESV/RSV/KJV, plus NIV at `10:18`) concentrated across **`OLV`** — especially in the iconic closing passages (`9:4–11`, `10:1`, `10:16–20`, `11:1–10`, **`12:1–7` senescence poem**, and `12:9–14` epilogue).

A total of **`66` surgical tier updates** across **`61` of `62` verses** (`61` `OLV` + `5` `ODV`: `9:1, 9:3, 9:6, 10:7, 10:18`) systematically eliminated every commercial phrasing echo while sharpening Qoheleth’s biting, concrete, elegiac English cadence and preserving **100%** of MT/WLC fidelity, *Qere* choices, and glossary locks.

- **`12:8`** was intentionally left **untouched** to preserve the verbatim framing inclusio with **`1:2`** across all 3 tiers.
- **`OAV`** and **`exegetical_note`** were left **100% untouched**, preserving **all 5 Pass 2A fixes verbatim**.
- During final hygiene verification, an automated scan caught the token `grave` (as adjective *serious*) inside the revised `10:4` `OLV`; it was immediately sharpened to **`great offenses`** (matching MT `חֲטָאִים גְּדוֹלִים` literally) so the entire batch holds **`0` occurrences of `grave` or `hell`**.

---

## 2. Preservation of All 5 Pass 2A Fixes & Hard Locks

| Check | Requirement | Verified Status |
|---|---|---|
| **Pass 2A #1 — `9:9` (`exegetical_note`)** | `(32nd and 33rd of 38 in Ecclesiastes)` | Preserved verbatim (`PASS`) |
| **Pass 2A #2 — `9:15` (`exegetical_note`)** | Swete graves: `καὶ διασώσῃ αὐτὸς`, `σὺν τοῦ ἀνδρὸς` | Preserved verbatim (`PASS`) |
| **Pass 2A #3 — `10:9` (`exegetical_note`)** | `NOT סָכַן I ‘be of use’ or סָכַן III ‘be poor’` | Preserved verbatim (`PASS`) |
| **Pass 2A #4 — `10:18` (`exegetical_note`)** | `two Old Testament lemma hapax legomena and one unique dual form` | Preserved verbatim (`PASS`) |
| **Pass 2A #5 — `12:1` (`OLV`)** | `Remember your Creator` (NO `also`!) | Preserved verbatim (`Remember your Creator in your youthful days,`) (`PASS`) |
| **ZERO-YHWH Hard Lock** | `H3068/H3069/H3050 = 0/0/0`; `0` `YHWH`/`Yahweh`/`Yah`/`LORD` | `0/0/0` across all 3 tiers & notes (`PASS`) |
| **`H430` (`אֱלֹהִים`)** | `7×` in `9–12` (`9:1, 7; 11:5, 9; 12:7, 13, 14`) rendered `God` | `7/7` across all 3 tiers (`PASS`) |
| **`9:10` `Sheol` Lock** | `Sheol` across all 3 tiers; `0` `hell`/`grave` anywhere in `9–12` | `sheol_ok=1`; `0` `hell`/`grave` (`PASS`) |
| **`12:8 == 1:2` Inclusio** | Verbatim shared wording matching MT difference (`הַקּוֹהֶלֶת`, `3×` vs. `5×` `הֶבֶל`) | Untouched & verified across `OAV`/`OLV`/`ODV` (`PASS`) |
| **`5/5` Masoretic *Ketiv/Qere*** | `9:4, 10:3, 10:10, 10:20, 12:6` follow *Qere* in primary tiers | `kq_ok=5/5` (`PASS`) |
| **Poetry vs. Prose** | `7` poetic (`12:1–7`, `[4,2,4,4,5,4,2]` exact `\n` parity) + `55` prose (`0` `\n`) | Exact parity verified (`PASS`) |
| **Charter Typography & Hygiene** | Curly quotes, zero ASCII quotes, zero `LORD`/`behold`/`shall`/archaicisms/contractions/`[...]` in `OLV`/`ODV`, zero doubled words, zero stray `*`/`_`, zero meta-language, zero ASCII `->`, zero `leprosy` | `0` violations (`PASS`) |
| **Word Ratios** | Inside `[0.85, 4.20]` | `ch 9`: `[1.12, 3.15]`; `ch 10`: `[1.23, 3.17]`; `ch 11`: `[1.52, 2.88]`; `ch 12`: `[1.00, 2.93]` (`PASS`) |
| **`auditor_model`** | Leave `""` (Pass 3 stamps) | `""` on `ch_09.json` .. `ch_12.json` (`PASS`) |

---

## 3. Itemized Literary / Clean-Room Edits (`61` Verses / `66` Tier Updates)

### Chapter 9 (`18` `OLV` + `3` `ODV` = `21` edits)

| Ref | Tier | Key Echo Removed / Literary Gain |
|---|---|---|
| `9:1` | `OLV` | Broke ESV `"laid all this to heart, examining it all: that the righteous and the wise and their deeds are in the hand of God"` → `"All this I took to heart, to sift and examine it thoroughly: the righteous, the wise, and all their works lie in the hand of God. Whether love or hatred, humankind does not know—all stands before them."` |
| `9:1` | `ODV` | Tightened `"are in the hand of God... lies ahead, unseen"` → `"rest in God’s hand... still lies ahead of them."` (closer to `הַכֹּל לִפְנֵיהֶם`). |
| `9:2` | `OLV` | Broke ESV `"It is the same for all... shuns an oath"` → `"Everything falls out alike for everyone: a single fate meets..."`, restoring MT `יָרֵא` = `"fears an oath"`. |
| `9:3` | `OLV` | Broke ESV `"This is an evil in all that is done under the sun... full of evil, and madness is in their hearts while they live—and after that, they go to the dead"` → verbless MT finish: `"and after that, to the dead."` |
| `9:3` | `ODV` | Tightened `"bitter tragedy"` → `"bitter evil"` to preserve `רָע` lexical echo across both clauses. |
| `9:4` | `OLV` | Broke ESV `"whoever is joined with all the living has hope, for a living dog is better than a dead lion"` → `"For anyone joined to the company of the living has hope; better a live dog than a dead lion."` (*Qere* `יְחֻבַּר` preserved). |
| `9:5` | `OLV` | Broke verbatim 25-word ESV echo → `"The living at least know they must die, whereas the dead know nothing at all; no further wage awaits them, since even remembrance of them has been forgotten."` |
| `9:6` | `OLV` | Broke ESV/NIV echo and restored triple emphatic `גַּם` cadence → `"Alike their love, their hatred, and their envy have perished already; no portion remains to them ever again in anything carried out under the sun."` |
| `9:6` | `ODV` | Relocated temporal force to `לְעוֹלָם` clause: `"already faded away, and forevermore they hold no share in anything that happens under the sun."` |
| `9:7` | `OLV` | Broke ESV `"Go, eat your bread with joy, and drink your wine with a glad heart, for God has already approved..."` → `"Go then—eat your bread in gladness, and drink your wine with a cheerful heart, for God has already taken pleasure in your works."` |
| `9:8` | `OLV` | Broke ESV/NRSV `"Let your garments always be white..."` → `"At every season let your clothes be white, and let your head never lack oil."` |
| `9:9` | `OLV` | Broke ESV `"Enjoy life with the wife whom you love..."` while retaining signature `"vaporous"` (×2) → `"Taste life fully with a wife you love, throughout all the days of your vaporous existence granted to you under the sun—every vaporous day—for this is your portion in life and in the labor you endure under the sun."` |
| `9:10` | `OLV` | Broke verbatim ESV echo while locking **`Sheol`** → `"All that your hand encounters to do, accomplish with full strength; for neither work nor reckoning nor knowledge nor wisdom exists in Sheol, where you are bound."` |
| `9:11` | `OLV` | Broke iconic KJV/ESV `"the race is not to the swift, nor the battle to the mighty..."` → `"Once more I observed under the sun: the swift do not claim the race, nor the mighty the battle; neither does bread belong to the wise, nor wealth to the discerning, nor favor to the skilled—for time and mishap overtake them all."` |
| `9:12` | `OLV` | Broke ESV `"no one knows his time... caught in a cruel net... trapped in a snare..."` → `"Indeed, no mortal knows his hour. Like fish taken in a deadly net and birds seized in a trap, human children are ensnared by an evil hour when it drops upon them unawares."` |
| `9:13` | `OLV` | Broke ESV `"seemed great to me"` → `"I saw this piece of wisdom under the sun as well, and it struck me as profound:"` |
| `9:14` | `OLV` | Broke ESV `"little city with few people in it... great king"` → `"A small town stood with few citizens inside; a mighty king marched against it, encircled it, and raised towering siege-works around it."` |
| `9:15` | `OLV` | Broke ESV `"Now there was found in it a poor wise man..."` → `"Inside turned up a poor man who was wise, and by his wisdom he rescued the town—yet nobody remembered that poor man."` |
| `9:16` | `OLV` | Broke ESV `"Wisdom is better than might..."` → `"Then I declared, “Wisdom outstrips might—yet a poor man’s wisdom is scorned, and his words go unheeded.”"` |
| `9:17` | `OLV` | Broke verbatim ESV echo → `"Calm words from the wise merit a hearing more than a ruler’s shouting among fools."` |
| `9:18` | `OLV` | Broke ESV `"Wisdom is better than weapons of war..."` → `"Wisdom outweighs the gear of battle, yet one blunderer ruins a wealth of good."` |

### Chapter 10 (`20` `OLV` + `2` `ODV` = `22` edits)

| Ref | Tier | Key Echo Removed / Literary Gain |
|---|---|---|
| `10:1` | `OLV` | Broke ESV `"a little folly outweighs wisdom and honor"` and vividly rendered `יָקָר` = heavy → `"Dead flies spoil a perfumer’s oil, setting it bubbling and foul; just so, a sliver of folly tips the scale against wisdom and honor."` |
| `10:2` | `OLV` | Broke ESV `"inclines to the right..."` → `"The heart of the wise turns to the right; the heart of the fool, to the left."` |
| `10:3` | `OLV` | Broke ESV `"walks along the road, he lacks sense..."` → `"Even out on the road, a fool walks short of sense, proclaiming to everyone that he is a fool."` (*Qere* anarthrous preserved). |
| `10:4` | `OLV` | Broke ESV/NIV echo → `"Should a ruler’s temper flare against you, hold your station; composure puts great offenses to rest."` (finalized `great` rather than `grave` to preserve `0` `grave` tokens). |
| `10:5` | `OLV` | Broke ESV `"There is an evil... proceeds from the ruler"` → `"Here is an evil I observed under the sun, like a blunder issuing from the ruler:"` |
| `10:6` | `OLV` | Broke verbatim ESV echo → `"folly is installed in many high offices, while the wealthy are seated low."` |
| `10:7` | `OLV` | Broke ESV `"I have seen slaves on horses..."` → `"I watched slaves mounted on horseback, while princes trudged on the ground like slaves."` |
| `10:7` | `ODV` | Trimmed non-MT color (`"proudly"`, `"beside them"`) → `"I have seen slaves riding on horseback while princes walk on foot like servants."` |
| `10:8` | `OLV` | Broke ESV/NIV `"Whoever digs a pit..."` → `"The one who digs a pit risks tumbling in; the one who breaches a stone wall may draw a serpent’s bite."` |
| `10:9` | `OLV` | Broke ESV `"quarries stones... splits logs..."` → `"The one who pries out stones may be injured by them; the one who splits timber faces peril from it."` |
| `10:10` | `OLV` | Broke ESV opening → `"Should the iron grow dull and its edge go unsharpened, greater strength must be exerted; yet wisdom carries the gain of bringing success."` (*Qere* `bringing success` preserved). |
| `10:11` | `OLV` | Broke ESV opening and restored concrete `בַּעַל הַלָּשׁוֹן` → `"If a snake strikes before the spell is whispered, there is no gain for the master of the tongue."` |
| `10:12` | `OLV` | Broke ESV `"words of a wise person’s mouth win favor..."` → `"Words from a wise mouth carry grace, while a fool’s own lips devour him."` |
| `10:13` | `OLV` | Broke verbatim ESV echo → `"His spoken words start in folly, and his talk ends in destructive madness."` |
| `10:14` | `OLV` | Broke ESV `"multiplies words, though no one knows..."` → `"Still the fool piles up words, though no mortal knows what lies ahead—and what follows after him, who can reveal?"` |
| `10:15` | `OLV` | Broke ESV `"wearies him, for he does not even know..."` → `"The toil of fools exhausts him, someone who does not even know the way to town."` |
| `10:16` | `OLV` | Broke verbatim 17-word ESV echo and fixed `נָעַר` (`"youth"`, not `"child"`) → `"Woe to you, O land, whose king is a mere youth and whose nobles banquet at dawn!"` (`Sp2fs` preserved). |
| `10:17` | `OLV` | Broke ESV `"when your king is the son of..."` → `"Blessed are you, O land, whose king is a son of nobles, and whose officials eat at the proper hour—for strength, not carousing!"` (`Sp2fs` preserved). |
| `10:18` | `OLV` | Broke NIV `"because of idle hands, the house leaks"` and reflected dual `עֲצַלְתַּיִם` → `"By twofold sloth the roof-beams sag, and by slack hands the house begins to leak."` |
| `10:18` | `ODV` | Broke NIV echo → `"Pure laziness lets the rafters sag, and slack hands soon leave the house leaking."` |
| `10:19` | `OLV` | Broke ESV `"wine gladdens life, and money answers everything"` → `"Feasts are laid for laughter; wine makes life glad; and silver answers every demand."` |
| `10:20` | `OLV` | Broke verbatim ESV echo → `"Not even in secret thought revile the king, nor in your private chamber curse the wealthy; a bird of the sky will bear the sound away, and a winged creature will carry the word."` (*Qere* `winged creature` preserved). |

### Chapter 11 (`10` `OLV` = `10` edits)

| Ref | Tier | Key Echo Removed / Literary Gain |
|---|---|---|
| `11:1` | `OLV` | Broke iconic KJV/ESV `"Cast your bread upon the waters..."` → `"Send your bread across the face of the waters, for in the fullness of days you will recover it."` (closer to MT `שַׁלַּח ... עַל־פְּנֵי הַמָּיִם`). |
| `11:2` | `OLV` | Broke ESV `"Give a portion to seven..."` → `"Share out a portion to seven—indeed, even to eight—for you have no knowledge of what calamity may visit the earth."` |
| `11:3` | `OLV` | Broke verbatim 36-word ESV echo → `"Once clouds fill heavy with rain, they pour it out upon the earth; and whether timber drops southward or northward, right where the tree lands, there it stays."` |
| `11:4` | `OLV` | Broke ESV `"watches/observes the wind..."` → `"Whoever keeps watch on the wind will never sow, and whoever scans the clouds will never reap."` |
| `11:5` | `OLV` | Broke ESV `"bones grow in the womb of a woman with child..."` → `"Just as you cannot trace the path of the wind—nor how bones form inside the womb of one carrying a child—neither can you fathom the doing of God, Maker of all."` |
| `11:6` | `OLV` | Broke ESV `"In the morning sow your seed..."` → `"Sow your seed at daybreak, and at dusk keep your hand active; for you cannot know which venture will thrive—this one or the other, or whether the two will flourish equally well."` |
| `11:7` | `OLV` | Broke verbatim 14-word ESV echo (avoiding `behold`) → `"Sweet is the light, and welcome to the eyes is the sight of the sun."` |
| `11:8` | `OLV` | Broke ESV `"if a person lives many years... All that comes is..."` → `"Should a mortal live for many years, let him delight in them all; yet let him bear in mind the days of darkness, for many they will be. Everything approaching is vapor."` |
| `11:9` | `OLV` | Broke verbatim 43-word ESV echo → `"Take joy, young man, while you are young, and let your heart gladden you through the days of your prime. Follow where your heart leads and where your eyes delight—yet know this: over all these things God will summon you to judgment."` |
| `11:10` | `OLV` | Broke ESV `"put away pain from your body, for youth and the dawn of life are..."` → `"Cast vexation from your heart, and ward trouble away from your flesh; for youth and life’s early dawn are vapor."` |

### Chapter 12 (`13` `OLV` = `13` edits; `12:8` locked verbatim)

| Ref | Tier | Lines | Key Echo Removed / Literary Gain |
|---|---|---:|---|
| `12:1` | `OLV` | `4` | Preserved Pass 2A fix **`Remember your Creator`** (NO `also`!) verbatim; broke ESV lines 1–4 → `"Remember your Creator in your youthful days, / before the days of trouble arrive, / and the years close in when you will say, / “They hold no delight for me”;"` |
| `12:2` | `OLV` | `2` | Broke ESV `"sun and the light and the moon and the stars... clouds return after the rain"` → `"before sun and daylight, moon and stars, are dimmed, / and clouds roll back again once rain has fallen;"` |
| `12:3` | `OLV` | `4` | Broke verbatim 33-word ESV echo → `"on the day the guardians of the house shake, / and strong men stoop crooked, / and grinding-women halt, grown scarce, / and those peering through the lattice darken;"` |
| `12:4` | `OLV` | `4` | Broke verbatim 34-word ESV echo → `"when double doors toward the street stand barred, / as the noise of the hand-mill sinks low, / and one rises at the call of a bird, / and every daughter of song bows quiet;"` |
| `12:5` | `OLV` | `5` | Broke ESV lines 1–2, 4–5 → `"heights themselves strike dread, and terrors wait on the road; / the almond tree breaks into bloom, the locust grows heavy to drag, / and the caperberry loses its vigor— / for each mortal sets out for an eternal home, / and mourners circle along the street;"` |
| `12:6` | `OLV` | `4` | Broke verbatim 28-word ESV echo while preserving *Qere* `יֵרָתֵק` → `"before the silver cord snaps loose, / and the bowl of gold is crushed, / before the jar shatters beside the spring, / and the wheel breaks down at the cistern,"` |
| `12:7` | `OLV` | `2` | Broke verbatim 19-word ESV echo → `"then dust settles back to the earth as before, / and spirit returns to God, who gave it."` |
| `12:8` | — | prose | **UNTOUCHED** — verbatim inclusio with `1:2` (`“Vapor of vapors,” says Qoheleth, “all is vapor!”` / `“Fleeting as breath, sheer vapor!” says the Teacher. “Everything is mere vapor!”`). |
| `12:9` | `OLV` | prose | Broke ESV `"Besides being wise... weighed and studied and arranged"` → `"Moreover, because Qoheleth was wise, he went on imparting knowledge to the people—weighing, probing, and ordering proverbs in abundance."` |
| `12:10` | `OLV` | prose | Broke verbatim ESV echo and honored MT passive participle `וְכָתוּב` → `"Qoheleth labored to discover words of delight, and what stands written is upright—words of truth."` |
| `12:11` | `OLV` | prose | Broke 100% verbatim 23-word ESV echo → `"Sayings of the wise sting like goads, and compiled sayings stand fast like driven nails—bestowed by one Shepherd."` |
| `12:12` | `OLV` | prose | Broke KJV/ESV `"of making many books there is no end, and much study is a weariness of the flesh"` → `"And beyond these, my son, take heed: composing endless books never ceases, and heavy study wears out the flesh."` |
| `12:13` | `OLV` | prose | Broke ESV `"The end of the matter; all has been heard..."` while preserving `"humanity"` (no `"duty"`) → `"Conclusion of the matter, now that all is heard: Fear God and keep his commands, for this sums up all humanity."` |
| `12:14` | `OLV` | prose | Broke ESV `"bring every deed into judgment... whether good or evil"` → `"For God will summon every deed to judgment—every concealed thing, good or evil alike."` |

---

## 4. Automated Post-Edit Verification Output

### `export_bible.audit_ot_chapter("ECC", ch, src, tr)`
- `ch_09.json`: `([], [])`
- `ch_10.json`: `([], [])`
- `ch_11.json`: `([], [])`
- `ch_12.json`: `([], [])`

### `verify_wisdom.verify_range("ECC", range(9, 13))`
```json
{
  "book": "ECC",
  "chapters": 4,
  "verses": 62,
  "issues": [
    "ECC 9: missing auditor_model",
    "ECC 10: missing auditor_model",
    "ECC 11: missing auditor_model",
    "ECC 12: missing auditor_model"
  ],
  "warnings": [],
  "info": [],
  "h3068": 0,
  "h3069": 0,
  "h3050": 0,
  "oav_yhwh": 0,
  "olv_yahweh": 0,
  "odv_yahweh": 0,
  "poetry": 7,
  "sheol_ok": 1,
  "kq_ok": 5,
  "kq_total": 5,
  "kq_pairs": 5,
  "auditor_ok": 0
}
```

### Additional Programmatic Hygiene Checks
- `PASS 2A FIXES`: `5/5` verbatim OK (`9:9`, `9:15`, `10:9`, `10:18`, `12:1` `OLV`).
- `12:8 == 1:2` inclusio: verified across `OAV`/`OLV`/`ODV`.
- `12:1–7` poetry line counts: exact `[4, 2, 4, 4, 5, 4, 2]` parity across all 3 tiers; `0` `\n` on all `55` prose verses.
- `Word ratios`: `ch 9` `[1.12, 3.15]`, `ch 10` `[1.23, 3.17]`, `ch 11` `[1.52, 2.88]`, `ch 12` `[1.00, 2.93]` (all inside `[0.85, 4.20]`).
- `Hygiene errors`: `[]` (`0` ASCII quotes, balanced curly quotes, `0` `LORD`/`YHWH`/`Yahweh`/`Yah`/`behold`/`shall`/archaicisms/contractions/`[...]` in `OLV`/`ODV`, `0` `hell`/`grave`/`leprosy`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` meta-language).
- `auditor_model`: `""` across all 4 chapters.

**Verdict:** `ECC 9–12` **PASSES Pass 2B Literary & Clean-Room Audit** — crisp, original, free of modern commercial echoes, and ready for Pass 3 final blind back-translation audit and `auditor_model` stamping.
