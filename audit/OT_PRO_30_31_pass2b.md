# Pass 2B Audit Report — Proverbs (`PRO`) 30–31 (`B9`, Final Proverbs Batch)

> **Scope:** `json/ot/PRO/ch_30.json` and `ch_31.json` (`2` chapters, `64` verses, `520` WLC tokens).
> **Focus:** Clean-room de-echoing (KJV, ESV, NIV, NASB, BSB, CSB), proverbial rhythm & poetic parallelism, tier separation (`OAV`/`OLV`/`ODV`), leitmotif/glossary consistency, and full typography/hygiene sweep.
> **Status:** Complete — **`54` verses / `73` tier fields surgically edited** (`26` vv / `33` fields in `ch_30.json`; `28` vv / `40` fields in `ch_31.json`; `1` `OAV`, `54` `OLV`, `18` `ODV`). Zero `exegetical_note` edits; all **5/5 Pass 2A fixes preserved intact**; **`auditor_model: ""` preserved** on both chapters.

---

## 1. Quantitative, Lock & Hygiene Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `2` ch / `64` vv | `30:1–33` (`33` vv) + `31:1–31` (`31` vv) = `64` vv | PASS |
| Prose vs. Poetry / `\n` Parity | `2` prose / `62` poetic | Prose: `30:1, 31:1` (`0` `\n`); Poetic: `62` vv (exact `OAV`/`OLV`/`ODV` `\n` parity) | PASS |
| Word-Count Ratio (`0.85–4.20`) | All `192` tier cells | `0` out-of-range ratios | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `2/2/2` (`0` `LORD`) | `30:9, 31:30` (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` all-caps `LORD`) | PASS |
| `H7585` (`Sheol`) | `1/1` (`30:16`) | Transliterated `Sheol` across all 3 tiers (`0` `hell`/`grave`) | PASS |
| Ketiv/Qere pairs | `5/5` | `30:10, 18; 31:4, 16, 18` — all intact | PASS |
| Pass 2A `exegetical_note` fixes | `5/5` intact | `30:1, 2, 20; 31:5, 7` — verified verbatim | PASS |
| Leitmotif & Glossary Locks | Harmonized | `31:10` `אֵשֶׁת־חַיִל` = `woman of noble strength` (matches `PRO 12:4` & `RUT 3:11`); `H6443` = `corals [jewels]` / `red coral` / `rarest jewels` (matches `PRO 3:15, 8:11, 20:15`); `31:26` `תּוֹרַת־חֶסֶד` = `instruction of steadfast love`; `31:6` `מָרֵי נָפֶשׁ` corrected `spirit` → `soul` (`H5315`) | PASS |
| `31:10–31` `א–ת` Acrostic | `22/22` | Exact acrostic tags & order preserved; poetic voice elevated | PASS |
| Typography & Hygiene | `0` defects | `0` ASCII quotes, `100%` balanced curly quotes, `0` banned archaicisms, `0` `shall`/`[...]`/contractions in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` double spaces, NFC Greek, `0` bare OXIA, `0` stray `.` after `;`/`·` | PASS |
| `auditor_model` | `""` on both | `""` on `ch_30.json` and `ch_31.json` | PASS |

---

## 2. Itemized Clean-Room De-Echoing & Poetic Edits

### Chapter 30 (`26` vv / `33` tier fields: `26` `OLV`, `7` `ODV`)

- **`30:3`** (`OLV`): `Wisdom I have never learned, / nor do I grasp knowledge of the Holy One.` *(breaks ESV/NASB “I have not learned wisdom”)*
- **`30:4`** (`OLV`, `ODV`): `OLV` → `Who has mounted the heavens and descended? / Who has gathered wind inside his cupped palms? / Who has bundled the waters in a mantle? / Who has fixed all the earth’s distant bounds? / What name does he bear, and what name his son? / Surely you know!` · `ODV` → `Who has ever traveled up to heaven and back down? / Who has captured the wind in his cupped hands? / Who has bundled up the waters inside a cloak? / Who has anchored every far edge of the earth? / What is he called, and what name does his son bear? / Tell me, if you really know!` *(also tightens `ocean waters` → `waters` for MT `מַיִם`)*
- **`30:5`** (`OLV`, `ODV`): `OLV` → `Every utterance of God comes out refined; / a shield he stands to those seeking shelter in him.` · `ODV` → `...for everyone who flees to him for refuge.` *(breaks “Every word of God proves…” and “to those who take refuge in him”)*
- **`30:7`** (`OLV`): `Two things I have requested of you; / do not hold them back before I die:`
- **`30:8`** (`OLV`): `Keep emptiness and lying words far away from me; / grant me neither poverty nor wealth; / supply me the bread of my measured portion,` *(breaks “give me neither poverty nor riches”)*
- **`30:9`** (`OLV`): `...and bring dishonor upon the name of my God.` *(breaks “and profane the name of my God”)*
- **`30:10`** (`OLV`, `ODV`): `OLV` → `Never malign a servant to his master, / lest he curse you and you be found guilty.` · `ODV` → `Never smear a servant before his master, / or he will curse you, and you will answer for the guilt.` *(breaks “Do not slander a servant to his master”)*
- **`30:12–14`** (`OLV`): `30:12` `who deem themselves pure, / yet remain unwashed from their filth;` · `30:13` `how lofty is their gaze, / and how high their eyelids lift;` · `30:14` `with swords for teeth / and slaughter-knives for fangs, / devouring the afflicted from the earth / and the needy out of humankind.`
- **`30:15`** (`OLV`, `ODV`): `OLV` → `Two daughters belong to the leech, crying, “Give! Give!” / Three things know no fullness, / four never cry, “Enough!”:` · `ODV` → `...Three things can never be filled, / and four never say, “Enough!”:`
- **`30:16`** (`OLV`, `ODV`): `OLV` → `Sheol and the closed-up womb, / thirsty ground never sated with water, / and fire that never cries, “Enough!”` · `ODV` → `Sheol, the womb denied children, / dry earth that drinks without ever being quenched, / and fire that never cries, “Enough!”` *(preserves `Sheol`; sharpens MT `עֹצֶר רָחַם`)*
- **`30:17`** (`OLV`, `ODV`): `OLV` → `An eye that jeers at a father / and disdains a mother’s command— / wadi ravens will pick it out, / and nestling vultures will devour it.` · `ODV` → `The eye that jeers at a father / and despises obeying a mother / will be picked out by valley ravens / and swallowed by young vultures.`
- **`30:18`** (`OLV`): `Three wonders lie beyond my grasp, / indeed four that elude my knowing:`
- **`30:19–20`** (`OLV`; `30:19` `ODV`): `OLV` harmonizes all 5× `דֶּרֶךְ` as `track` (`the track of an eagle across the sky, / the track of a serpent over rock, / the track of a ship through mid-sea, / and the track of a man with a young woman.` → `Such is the track of an adulterous woman: ... “I have committed no wrong.”`) · `ODV 30:19d` → `and the mystery of a man with a young woman.`
- **`30:21–23`** (`OLV`): Harmonizes triple `תַּחַת` as `Beneath` (`Beneath three things the earth quakes, / and beneath four it cannot endure: / beneath a servant who mounts a throne, / and a senseless fool stuffed with bread; / beneath an unloved woman when she wins a husband, ...`)
- **`30:24`** (`OLV`): `Four creatures upon the earth are tiny, / yet wise through and through:` *(captures Pual `חֲכָמִים מְחֻכָּמִים`)*
- **`30:26–28`** (`OLV`): `30:26` `yet they set their dwellings inside the cliff;` · `30:27` `locusts possess no king, / yet every one advances in tight formation;` · `30:28` `a gecko can be clasped by hand, / yet it dwells inside the halls of kings.`
- **`30:29–30`** (`OLV`): `30:29` `Three creatures carry a noble stride, / and four bear themselves proudly as they walk:` · `30:30` `the lion, champion among the beasts, / who turns aside from nothing;`
- **`30:32`** (`OLV`): `Should you have acted the fool in lifting yourself up, / or hatched a scheme, press your hand across your mouth!`

### Chapter 31 (`28` vv / `40` tier fields: `1` `OAV`, `28` `OLV`, `11` `ODV`)

- **`31:2`** (`OLV`): `What, my son? / What, O son from my very womb? / What, O son promised by my vows?`
- **`31:3`** (`OLV`): `Do not pour out your vigor upon women, / nor yield your course to those who ruin kings.`
- **`31:4`** (`OLV`): `Kings have no business, O Lemuel— / kings have no business drinking wine, / nor princes asking, “Where is the strong drink?”`
- **`31:5`** (`OLV`): `lest, once they drink, they forget the statute, / and twist the justice owed every afflicted child.`
- **`31:6`** (`OLV`): `Pour strong drink for the perishing, / and wine for the bitter of soul;` *(restores `נֶפֶשׁ` `soul` from `spirit`!)*
- **`31:7`** (`OLV`): `that they may drink and put poverty out of mind, / recalling their misery no longer.`
- **`31:8`** (`OLV`, `ODV`): `OLV` → `Speak up with open mouth for the voiceless, / guarding the cause of all the vanishing.` *(preserves `mouth` link to `31:9, 26`!)* · `ODV` → `Use your voice on behalf of the voiceless, / and defend the cause of all who are fragile and fading away.`
- **`31:9`** (`OLV`): `Open your mouth and pass upright judgment; / vindicate the poor and the needy.`
- **`31:10`** *(unchanged — already spotless & locked: `woman of noble strength`, `red coral` / `rarest jewels`)*
- **`31:12`** (`OLV`): `She returns him good and never harm, / across all the length of her days.`
- **`31:13`** (`OLV`): `She searches out wool and flax, / and sets her palms gladly to the work.`
- **`31:14`** (`OLV`): `Like a merchant’s cargo ships, / she fetches her provisions from afar.`
- **`31:15`** (`OLV`, `ODV`): `OLV` → `Before darkness yields she rises, / setting nourishment before her household, / and daily tasks before her serving women.` · `ODV` → `She is up and stirring before dawn breaks, / preparing meals for her whole household, / and assigning the day’s work to her attendants.`
- **`31:16`** (`OLV`): `She weighs a field and makes it hers; / from the yield of her palms she plants out a vineyard.`
- **`31:17`** (`OLV`): `She cinches strength about her waist / and toughens both her arms.`
- **`31:18`** (`OLV`, `ODV`): `OLV` → `She savors how well her trading thrives; / her lamp stays alight through the night.` · `ODV` → `She senses how prosperous her business has become; / her lamp remains burning deep into the night.`
- **`31:19`** (`OLV`): `She sets her hands upon the distaff, / and her palms clasp tight the spindle.` *(preserves `hands/palms` chiasm with `31:20`!)*
- **`31:20`** (`OLV`, `ODV`): `OLV` → `Her palm she spreads out to the afflicted, / stretching both hands toward the needy.` · `ODV` → `She holds her hands wide open to the poor / and reaches out to support the needy.`
- **`31:21`** (`OLV`): `She fears no snowfall for her household, / for her whole household dresses in scarlet.`
- **`31:22`** (`OLV`): `Tapestries she fashions for herself; / fine linen and purple are her garments.`
- **`31:23`** (`OLV`, `ODV`): `OLV` → `Known with honor in the gates is her husband, / taking his place beside the land’s elders.` · `ODV` → `...where he sits in council with the land’s elders.`
- **`31:24`** (`OLV`): `Linen wraps she crafts and sells, / delivering woven sashes to the trader.`
- **`31:25`** (`OLV`, `ODV`): `OLV` → `Strength and splendor clothe her round, / and she greets the coming day with laughter.` · `ODV` → `...and meets the future with a ready laugh.`
- **`31:26`** (`OLV`, `ODV`): `OLV` → `When she opens her mouth, wisdom speaks, / and instruction of steadfast love rests on her tongue.` *(locks `H8451` + `H2617a` & breaks 15-word ESV echo!)* · `ODV` → `When she speaks, her words ring with wisdom, / and loyal, loving instruction guides her tongue.`
- **`31:27`** (`OLV`, `ODV`): `OLV` → `She watches closely over every way of her household, / and no bread of idleness crosses her lips.` · `ODV` → `She keeps a watchful eye on everything happening in her home, / and refuses to eat lazy, unearned bread.`
- **`31:28`** (`OLV`, `ODV`): `OLV` → `Her children rise to acclaim her blessed; / her husband echoes them with praise:` · `ODV` → `Her children rise to say how blessed she is; / her husband joins in to sing her praise:`
- **`31:29`** (`OLV`, `ODV`): `OLV` → `“Many daughters have proved their noble strength, / yet you rise higher than every one.”` *(echoes `daughters` & `חַיִל` arc from `31:3, 10`!)* · `ODV` → `“Countless women have shown remarkable strength, / yet you stand tall above every single one!”`
- **`31:30`** (`OLV`, `ODV`): `OLV` → `Charm proves deceitful, and beauty a fleeting breath; / a woman fearing Yahweh—she is worthy of praise.` · `ODV` → `Charm can deceive, and outward beauty fades like vapor; / yet a woman who fears Yahweh deserves true praise.`
- **`31:31`** (`OAV`, `OLV`): `OAV` → `...and let her deeds praise her in the gates.` · `OLV` → `Yield to her what her own hands have borne, / and let her deeds sound her praise inside the gates.`

---

## 3. Post-Edit Automated Verification Output

```text
Pass 2A edits: 5/5 INTACT
auditor_model: '' on BOTH ch 30 and ch 31
Leitmotif & H3068/Sheol locks: ALL PASS
Hygiene issues: []

verify_wisdom.verify_range('PRO', range(30, 32)):
{'book': 'PRO', 'chapters': 2, 'verses': 64,
 'issues': ['PRO 30: missing auditor_model', 'PRO 31: missing auditor_model'],
 'warnings': [], 'info': [],
 'h3068': 2, 'h3069': 0, 'h3050': 0,
 'oav_yhwh': 2, 'olv_yahweh': 2, 'odv_yahweh': 2,
 'poetry': 62, 'sheol_ok': 1, 'kq_ok': 5, 'kq_total': 5, 'kq_pairs': 5,
 'auditor_ok': 0}

export_bible.audit_ot_chapter('PRO', 30, src, tr): ([], [])
export_bible.audit_ot_chapter('PRO', 31, src, tr): ([], [])
```
