# Pass 2B Literary, Register & Clean-Room Audit — 2 Samuel (`2SA`) 12–15

**Scope:** `140` prose verses across `ch_12.json`–`ch_15.json` (`2SA 12:1–15:37`).  
**Status:** Complete — **`70` surgical edits** applied (`ch_12`: 21, `ch_13`: 22, `ch_14`: 14, `ch_15`: 13).  
**`auditor_model`:** Preserved as `""` on all 4 chapters (Pass 3 stamps).  
**Files modified:** Only `translations/ot/2SA/ch_12.json`–`ch_15.json` and this report.

---

## 1. Quantitative Gate Verification (Post-Edit)

| Chapter | Verses | `export_bible.audit_ot_chapter` | `H3068` (`OAV`/`OLV`/`ODV`) | `OLV` `behold` | `ODV` `behold`/`shall` | Contractions | Single `[...]` (`OLV`/`ODV`) | `LORD` | ASCII / `*` / `_` / `\n` | `Sp2fs` / `HTa` / `4Q52` / `glossary` / `AUDIT` | K/Q (`Ketiv`+`Qere`) | `is_poetry` | `auditor_model` |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `ch_12` | 31 | `([], [])` (`0, 0`) | `13 / 13 / 13` | `0` *(was 2)* | `0 / 0` | `0` | `0` | `0` | `0` | `0` | `5/5` | `all false` | `""` |
| `ch_13` | 39 | `([], [])` (`0, 0`) | `0 / 0 / 0` | `0` *(was 4)* | `0 / 0` | `0` | `0` | `0` | `0` | `0` *(was 3 `Sp2fs`)* | `3/3` | `all false` | `""` |
| `ch_14` | 33 | `([], [])` (`0, 0`) | `3 / 3 / 3` | `0` *(was 1)* | `0 / 0` | `0` | `0` | `0` | `0` | `0` *(was 4 `Sp2fs`)* | `4/4` | `all false` | `""` |
| `ch_15` | 37 | `([], [])` (`0, 0`) | `6 / 6 / 6` | `0` *(was 3)* | `0 / 0` | `0` | `0` | `0` | `0` | `0` *(was 2 `Sp2fs`, 1 `glossary`)* | `3/3` | `all false` | `""` |
| **Total** | **140** | **`0` errors, `0` warnings** | **`22 / 22 / 22`** | **`0` *(was 10)*** | **`0 / 0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`15/15`** | **`140 false`** | **`""`** |

- **Curly-quote balance:** 100% balanced across every verse/chapter stream (incl. multi-verse quotations) and all `140` `exegetical_note` entries.
- **Doubled adjacent words / double spaces:** `0`.

## 2. Pass 2A Hard Locks Verified Intact

- **`12:14`:** `OLV` retains `even the son`; all 3 tiers use `son` (not `child`).
- **`13:15`:** All 3 tiers use `love` / `loved` (`0` `lust`).
- **`14:7`:** All 3 tiers render `H127` as `ground`.
- **`15:24`:** `ODV` retains `while Abiathar went up`.
- **`15:25`:** `OLV` retains `his dwelling place`.
- **`15:34`:** All 3 tiers retain unbracketed `I will be`.

## 3. Itemized Edits by Chapter

### Chapter 12 (`21` edits)
- **Public note hygiene (`12:1`):** `CHAPTER 12 AUDIT` → `CHAPTER 12 SUMMARY`.
- **`OLV` `behold` removals (`2`):**
  - `12:11`: `‘Behold, I am about to raise up...` → `‘Look—I am raising up...`
  - `12:18`: `“Behold, while the child was still alive...` → `“Look—while the child still lived...`
- **Clean-room freshness & literary cadence (`18` `OLV` polishes):**
  - `12:1`: `There were two men in a certain city` → `Two men lived in one city—one rich, and the other poor.`
  - `12:3`: Freshened ESV-like sequence to `He nurtured her... ate from his own morsel, drank from his own cup, and nestled in his bosom—like a daughter to him.`
  - `12:4`: Restored `חָמַל` echo (`spared his own flock and herd`) linking cleanly to `12:6`.
  - `12:5`: `burned fiercely... who has done this` → `flared fiercely... who did this` (aligns with Hebrew participle `הָעֹשֶׂה`).
  - `12:6`: `restore... did this thing and because he showed no pity` → `repay... carried out this deed and spared no pity` (echoes `spared` in v. 4).
  - `12:7`: Broke `Thus says` and restored emphatic double `אָנֹכִי`: `Yahweh, the God of Israel, declares: ‘I myself anointed you... and I myself rescued you from the grip of Saul.`
  - `12:8`: Broke ESV `if that had been too little, I would have added to you as much more besides` → `And had that been too little, I would have added as much again and still more.`
  - `12:9`: Restored Hebrew fronted-object courtroom rhythm (`Uriah the Hittite you struck down... his wife you took... and him you killed`), keeping Qere `in my sight`.
  - `12:10`: Broke ESV `Now therefore, the sword shall never depart...` → `Therefore the sword shall never leave your house, because you scorned me...` (echoes `scorned` from v. 9).
  - `12:11`: Replaced `Thus says Yahweh:` with `Yahweh declares:` and `in the sight of this very sun` with `in full view of this very sun`.
  - `12:12`: Tightened `For you did it in secret` → `You acted in secret`.
  - `12:13`: Broke KJV/ESV `has put away your sin` → `Nathan answered him, “Yahweh too has lifted away your sin; you shall not die.`
  - `12:16`: Broke ESV `David therefore pleaded... and went in and lay all night` → `So David entreated God for the child. He kept a fast, went inside, and lay through the night upon the ground.`
  - `12:20`: Broke ESV `changed his clothes` / `went into` / `when he asked` → `rose... changed his garments. He entered the house of Yahweh and bowed in worship; afterward he returned... at his request they set food before him`.
  - `12:21`: Replaced flat `got up` and `What is this thing that you have done?` → `Why have you acted this way?... you rose and ate food!`
  - `12:23`: Broke KJV/ESV `I shall go to him` and matched Hebrew active participle `אֲנִי הֹלֵךְ` → `I am going to him, yet he will not return to me.”`
  - `12:28`: Broke `Now therefore... lest` → `Therefore gather the rest of the army, lay siege to the city, and take it, or else I shall capture it myself and it will bear my name.”`
  - `12:30`: `in very great quantity` → `in vast measure`.
  - `12:31`: `and thus he did to all` → `and so he treated all`.

### Chapter 13 (`22` edits)
- **Public note hygiene (`4`):**
  - `13:1`: `CHAPTER 13 AUDIT` → `CHAPTER 13 SUMMARY`.
  - `13:7`, `13:20`, `13:26`: Removed raw `Sp2fs` tags → plain-English `feminine-suffix mis-tag` / `(PAUSAL 2ms)`.
- **`OLV` `behold` removals (`4`):**
  - `13:24`: `“Behold, your servant now has sheepshearers...` → `“Your servant now has sheepshearers at work. May it please the king and his servants to come with your servant.”`
  - `13:34`: `lifted up his eyes and looked, and behold, a great company...` → `looked up and saw a great multitude approaching on the road behind him, along the side of the mountain.`
  - `13:35`: `“Behold, the king’s sons have arrived!... so it has come to pass.”` → `“Look, the king’s sons have come! Just as your servant declared, so it has turned out.”`
  - `13:36`: `behold, the king’s sons came in...` → `Scarcely had he finished speaking when the king’s sons entered... likewise wept with great bitterness.`
- **Clean-room freshness & register separation (`14` edits: `13` `OLV`, `1` `ODV`):**
  - `13:2` (`OLV`): Smoothed `in Amnon’s eyes` → `to Amnon it seemed impossible`.
  - `13:3` (`OLV`): `very shrewd` → `remarkably shrewd`.
  - `13:4` (`ODV`): Broke ESV `so haggard` → `so thin and worn`.
  - `13:5` (`OLV`): Varied `please let` tic → `Let my sister Tamar come, please... where I can see it, so that I may watch and eat`.
  - `13:9` (`OLV`): Sharpened `Have everyone leave my presence!` → `Clear every man out from before me! So every man withdrew.`
  - `13:10` (`OLV`): Matched directional `הֶחָדְרָה` (`in the inner chamber` → `into the inner chamber`).
  - `13:13` (`OLV`): Strengthened `reckless fools` → `shameless fools` (echoing Tamar’s `shame`).
  - `13:14` (`OLV`): Smoothed NRSV-like `being stronger than she` → `and because he was stronger than she, he overpowered her`.
  - `13:15` (`OLV`): Tightened cognate clause while preserving Pass 2A lock `love` (`surpassed the love he had borne for her... “Rise, and go!”`).
  - `13:17` (`OLV`): `Put this woman out` → `Cast this woman out of my sight`.
  - `13:19` (`OLV`): Broke ESV `laid her hand on her head and went away, crying aloud` → `placed ashes upon her head and tore... Laying her hand on her head, she walked away, crying aloud`.
  - `13:28` (`OLV`): Fresh command cadence (`grows warm with wine... Stand firm and prove yourselves men of valor!`).
  - `13:32` (`OLV`): Removed `answered and said` and ESV `Let not my lord suppose` → `spoke up: “My lord should not suppose... By Absalom’s decree this had been determined`.
  - `13:33` (`OLV`): Removed `Now therefore` → `So my lord the king must not take this matter to heart... it is Amnon alone who is dead.”`

### Chapter 14 (`14` edits)
- **Public note hygiene (`5`):**
  - `14:1`: `CHAPTER 14 AUDIT` → `CHAPTER 14 SUMMARY`.
  - `14:5`, `14:8`, `14:17`, `14:18`: Removed all 4 raw `Sp2fs` tags → plain-English `feminine-suffix mis-tag` / `(PAUSAL 2ms)`.
- **`OLV` `behold` removal (`1`):**
  - `14:21`: `“Behold now, I grant this thing; go, therefore...` → `“So be it—I grant this thing. Go now and bring back the young man Absalom.”`
- **Clean-room freshness & register separation (`8` edits: `7` `OLV`, `1` `ODV`):**
  - `14:5` (`ODV`): Removed archaic `Alas,` → `Truly,`.
  - `14:11` (`OLV`): Varied `Please let the king` → `May the king invoke Yahweh your God`.
  - `14:12` (`OLV`): Varied `Please let your maidservant` → `Allow your maidservant to speak one word`.
  - `14:14` (`OLV`): Broke ESV/NIV cadence → `All of us must surely die—we are like water poured upon the ground, never to be gathered again. Yet God does not take away a life; instead he devises a way so that the banished one will not stay driven from him.`
  - `14:18` (`OLV`): Removed `answered and said` → `replied to the woman, “Hide nothing from me in what I am about to ask you.”`
  - `14:19` (`OLV`): Removed `answered and said` and freshened `חֵי־נַפְשְׁךָ` → `As your life endures, my lord the king, no one can turn aside to the right or to the left...`
  - `14:20` (`OLV`): Tightened `all things that are on the earth` → `all that is in the earth`.
  - `14:32` (`OLV`): Removed `Now therefore` and smoothed `to be there still` → `to remain there.’ Let me now see the king’s face`.

### Chapter 15 (`13` edits)
- **Public note hygiene (`4`):**
  - `15:1`: `CHAPTER 15 AUDIT` → `CHAPTER 15 SUMMARY`.
  - `15:20`, `15:26`: Removed raw `Sp2fs` tags → `(PAUSAL 2ms)`.
  - `15:27`: `LOCKED GLOSSARY LEMMA & TEXTUAL CRUX` → `KEY LEXICAL & TEXTUAL CRUX`.
- **`OLV` `behold` removals (`3`):**
  - `15:15`: `“Behold, your servants are ready...` → `“Whatever my lord the king chooses, your servants stand ready.”`
  - `15:26`: `behold, here I am; let him do to me whatever seems good to him.”` → `here I am—let him do to me whatever seems good in his sight.”` (restores echo of `בְּעֵינֵי` in v. 25).
  - `15:32`: `behold, Hushai the Archite came to meet him with his tunic torn and dirt on his head.` → `Hushai the Archite met him there, his tunic torn and earth upon his head.`
- **Clean-room freshness & register separation (`6` edits: `5` `OLV`, `1` `ODV`):**
  - `15:1` (`OLV`): `provided himself` → `outfitted himself`.
  - `15:6` (`OLV`): Aligned `men of Israel` with `15:13` (`Thus Absalom treated every Israelite... stole the hearts of the men of Israel`).
  - `15:6` (`ODV`): Tightened doublet `won over and stole` → `quietly stole the loyalty of the people of Israel`.
  - `15:14` (`OLV`): Broke awkward `Go quickly, lest he overtake us quickly` → `Make haste to depart, lest he swiftly overtake us`.
  - `15:20` (`OLV`): Broke wordy `seeing that I go wherever I may go` → `You arrived only yesterday; should I make you wander about with us today, when I go wherever I must go?`
  - `15:34` (`OLV`): Freshened ESV cadence while preserving unbracketed `I will be` and 3× `servant` (`‘I will be your servant, O king; I was your father’s servant before, and now I will be your servant,’ then you can thwart Ahithophel’s counsel for me.`).

## 4. Mandatory Verification Output

```text
ch_12 export_bible.audit_ot_chapter -> ([], []) (errors=0, warnings=0)
  vv=31, auditor_model='', H3068 OAV/OLV/ODV=13/13/13
ch_13 export_bible.audit_ot_chapter -> ([], []) (errors=0, warnings=0)
  vv=39, auditor_model='', H3068 OAV/OLV/ODV=0/0/0
ch_14 export_bible.audit_ot_chapter -> ([], []) (errors=0, warnings=0)
  vv=33, auditor_model='', H3068 OAV/OLV/ODV=3/3/3
ch_15 export_bible.audit_ot_chapter -> ([], []) (errors=0, warnings=0)
  vv=37, auditor_model='', H3068 OAV/OLV/ODV=6/6/6
TOTAL VERSES VERIFIED: 140
PASS 2A LOCKS: ALL 6 OK
TOTAL ERRORS: 0
```
