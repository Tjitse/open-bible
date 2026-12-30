# Pass 2B Audit Report — Proverbs (`PRO`) Chapters 18–21

> **Scope:** `json/ot/PRO/ch_18.json` – `ch_21.json` (`4` chapters, `114` verses)
> **Governance:** `CHARTER.md` v2.0, `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`
> **Prior Report Preserved:** `audit/OT_PRO_18_21_pass2a.md` (`11/11` Pass 2A fixes intact)
> **`auditor_model` Status:** Kept strictly `""` on all 4 chapters (Pass 3 stamps it).

---

## 1. Executive Summary

- **Primary finding:** Prior to Pass 2B, `OLV` across nearly all `114` verses carried heavy verbatim 4–18 word echoes of modern commercial English Proverbs translations (especially **ESV**, alongside classic **KJV/NIV/NASB** lines such as `18:1, 2, 3, 5, 7, 10, 11, 12, 13, 14, 16, 17, 18, 19, 20, 21, 22, 24; 19:1, 2, 5, 10, 11, 12, 13, 14, 15, 16, 17, 19, 20, 21, 23, 24, 25, 27, 28; 20:1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30; 21:1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31`).
- **Surgical edits applied:** **`126` field edits across `114` verses** (`114` `OLV`, `11` `ODV`, and `1` `exegetical_note` internal meta-language cleanup at **`18:17`**).
  - **`OAV`** remained crisp, gloss-level literal with `YHWH` (`18×`), `[...]` supplied words, and exact MT syntax — zero unnecessary echoes required editing.
  - **`OLV`** was freshly recast across all `114` verses into taut, original, rhythmic wisdom poetry harmonized with `PRO 1–17` (e.g., `15:33`, `16:2`, `16:9`, `16:18`, `16:28`, `17:7`, `17:15`, `17:22`, `10:15`, `11:13`, `13:3`).
  - **`ODV`** was surgically de-echoed at **`11` verses**: `18:10, 14, 21, 22, 24; 19:5, 9, 11, 17; 21:1, 31` (breaking e.g. *sticks closer than a brother*, *in the hand of Yahweh*, *for the day of battle / victory belongs to Yahweh*, *to overlook an offense*, and aligning `19:17` to 3rd person matching MT `לוֹ`).
  - **`exegetical_note` meta-language fix (`18:17`):** Replaced internal tier tags `(rendered idiomatically as ‘until ... comes’ in OLV/ODV)` with `(rendered idiomatically as ‘until ... arrives’ in the literary and dynamic renderings)` (matching `PRO 1–17`, which has `0` `OAV`/`OLV`/`ODV` meta-tags in notes).
- **Intra-run catch fixed:** Initial rewrite of `19:17` `OLV` introduced a second `Yahweh` (`19` vs. expected `18`); caught immediately by `verify_wisdom.py` and restored to pronoun `he` (`18/18/18` exact parity).

---

## 2. Highlighted Clean-Room De-Echoing Samples (`OLV`)

| Ref | Before (`OLV` — echoed commercial English) | After (`OLV` — original, MT-faithful) |
|---|---|---|
| `18:10` | `The name of Yahweh is a strong tower; / the righteous runs into it and is set securely on high.` | `Yahweh’s name stands as a mighty tower; / into it the righteous runs and is lifted high.` |
| `18:12` | `Before destruction a person’s heart grows haughty, / and humility goes before honor.` | `Ahead of shattering a human heart swells with pride, / yet ahead of honor walks humility.` *(syncs `15:33`, `16:18`)* |
| `18:21` | `Death and life are in the power of the tongue, / and those who love it will eat its fruit.` | `Death and life lie in the tongue’s grasp, / and whoever loves it feeds upon its fruit.` |
| `18:22` | `Whoever finds a wife finds what is good / and obtains favor from Yahweh.` | `To find a wife is to find good, / securing favor from Yahweh.` |
| `18:24` | `A person of many companions may come to ruin, / but there is a friend who clings closer than a brother.` | `A company of friends may leave one shattered, / yet one who loves cleaves nearer than a brother.` |
| `19:5 / 9` | `A false witness will not go unpunished, / and whoever breathes out lies will not escape [perish].` | `A perjuring witness will not escape penalty, / and one venting lies will not slip free [will perish].` |
| `19:7` | `All the brothers of a poor person despise him; ...` | `Every brother of the poor hates him; / far more swiftly his friends pull back! / He chases after talk, and words alone are his.` *(tricolon + Qere `לוֹ`)* |
| `19:11` | `Good sense makes a person slow to anger, / and it is his glory to overlook an offense.` | `Sound insight checks a person’s anger, / and excusing a wrong brings him splendor.` |
| `19:17` | `Whoever is gracious to the poor lends to Yahweh, / and he will repay him for his deed.` | `One who shows grace to the poor lends to Yahweh, / and he will pay back his deed in full.` |
| `19:21` | `Many are the plans in a person’s heart, / but it is the purpose of Yahweh that will stand.` | `Schemes multiply inside the human heart, / yet Yahweh’s counsel alone stands firm.` |
| `20:1` | `Wine is a mocker, strong drink a brawler, / and whoever is led astray by it is not wise.` | `Wine turns scoffer; strong drink raises brawls; / anyone staggering beneath it misses wisdom.` |
| `20:7` | `The righteous walks in his integrity; / blessed are his children after him!` | `Steadfast in integrity, the righteous walks his path— / how blessed are the children coming after him!` *(syncs `אַשְׁרֵי` `8:32; 14:21; 16:20`)* |
| `20:11` | `Even a child makes himself known by his deeds, / whether his conduct is pure and right.` | `Even by his deeds a young one reveals himself, / showing if his actions are pure and upright.` |
| `20:24` | `A person’s steps are directed by Yahweh; / how then can a mortal understand his own way?` | `A mortal’s footsteps come from Yahweh; / how could a human fathom his own path?` |
| `20:27` | `The human breath is the lamp of Yahweh, / searching every innermost chamber of one’s being.` | `A human’s breath serves as Yahweh’s lamp, / ransacking all the chambers of the belly.` *(syncs `18:8; 20:30`)* |
| `21:1` | `A king’s heart is a stream of water in the hand of Yahweh; / he turns it wherever he wills.` | `Like water channels in Yahweh’s hand sits a king’s heart; / he steers its course wherever he delights.` |
| `21:2` | `Every way of a person seems right in his own eyes, / but Yahweh weighs the heart.` | `Every human path looks upright in its own sight, / yet Yahweh weighs the hearts.` *(syncs `16:2`)* |
| `21:19` | `It is better to live in a desert land / than with a quarrelsome and fretful wife.` | `Far better to dwell out in barren wilderness / than alongside a contentious, irksome wife.` |
| `21:23` | `Whoever keeps his mouth and his tongue / keeps himself out of trouble.` | `One who keeps watch on mouth and tongue / spares his own life from distress.` *(syncs `13:3`)* |
| `21:30` | `No wisdom, no understanding, / no counsel can avail against Yahweh.` | `No wisdom exists, no understanding, / no counsel that can stand against Yahweh.` |
| `21:31` | `The horse is made ready for the day of battle, / but the victory belongs to Yahweh.` | `Warhorses stand harnessed for the battle day, / yet deliverance belongs wholly to Yahweh.` |

---

## 3. Leitmotif, Glossary & Typography Verification

- **Wisdom pairs & glossary locks:**
  - `צַדִּיק` / `רָשָׁע`: consistent *righteous* / *wicked* across all 3 tiers.
  - `חָכָם` / `אֱוִיל` / `כְּסִיל`: *wise* / *fool* (`20:3` `אֱוִיל`; `18:2, 6, 7; 19:1, 10, 13, 29; 21:20` `כְּסִיל`).
  - `חֶסֶד` (`19:22; 20:6; 20:28 ×2; 21:21`): locked *steadfast love* in `OLV` (*unfailing love/loyalty* in `ODV`).
  - `יִרְאַת יְהוָה` (`19:23`): *fear of YHWH* (`OAV`) / *fear of Yahweh* (`OLV`/`ODV`).
  - `לֵץ` (`19:25, 29; 20:1; 21:11, 24`): *scoffer* across `OLV`; `פְּתִי` (`19:25; 21:11`): *naive*; `עָצֵל` (`19:24; 20:4; 21:25`): *sluggard* (`OLV`); `תּוֹעֵבָה` (`20:10, 23; 21:27`): *abomination* (`OLV`); `תּוּשִׁיָּה` (`18:1`): *sound wisdom*; `הֶבֶל` (`21:6`): *vapor*; `מוּסָר` (`19:20, 27`): *discipline*; `רְפָאִים` (`21:16`): *assembly of the shades* (`OAV`/`OLV`, matching `2:18; 9:18`) / *the departed* (`ODV`); `תּוֹרָה`: `0×` in `PRO 18–21`.
  - Cross-chapter cohesion: `18:1/20:3` (*erupts* for `יִתְגַּלָּע`), `18:8/20:27/20:30` (*chambers/inner rooms of the belly*), `18:11/10:15` (*walled stronghold*), `18:12/15:33/16:18` (*Ahead of...*), `19:5/19:9` (tight judicial frame), `20:7/8:32/14:21/16:20` (*how blessed are...*), `20:10/20:23/17:15/11:1` (*abomination to Yahweh*), `21:2/16:2` (*weighs the hearts*), `21:23/13:3` (*keeps watch on mouth and tongue*).
- **Typography & hygiene sweep (`114/114` verses, all 4 fields):** `0` ASCII quotes, `100%` balanced curly double quotes, `0` `[...]` brackets in `OLV`/`ODV`, `0` contractions in `OLV`/`ODV`, `0` banned archaicisms, `0` doubled words, `0` stray `*`/`_`/`->`, `0` internal meta-language (`OAV`/`OLV`/`ODV` in notes), `0` non-NFC characters, `0` bare OXIA (only valid precomposed NFC polytonic breathing+acute), `0` stray `.` after `;`/`·`.
- **Poetic parity & word-ratio windows (`[0.85..4.20]`):**
  - `114/114` exact `\n` line-count parity across all 3 tiers (incl. 3-line tricolon `19:7`).
  - `ch 18`: `OAV [1.50..3.00]`, `OLV [1.50..2.67]`, `ODV [1.75..3.43]`.
  - `ch 19`: `OAV [1.40..2.57]`, `OLV [1.38..2.71]`, `ODV [1.80..3.29]`.
  - `ch 20`: `OAV [1.44..2.50]`, `OLV [1.44..2.67]`, `ODV [1.25..3.33]`.
  - `ch 21`: `OAV [1.43..2.71]`, `OLV [1.43..2.83]`, `ODV [1.64..3.67]`.

---

## 4. Pass 2A Preservation & Automated Verification

- **All `11/11` Pass 2A fixes verified intact** (with zero regressions): `18:19`, `18:22`, `19:15`, `19:25`, `20:2`, `20:10`, `20:13`, `20:19`, `20:29`, `21:19`, `21:20`.
- **Script output:**

```text
verify_wisdom.verify_range('PRO', range(18, 22)):
  book: PRO | chapters: 4 | verses: 114 | poetry: 114
  h3068: 18 | h3069: 0 | h3050: 0 | oav_yhwh: 18 | olv_yahweh: 18 | odv_yahweh: 18
  sheol_ok: 0 | kq_ok: 12 | kq_total: 12 | kq_pairs: 13 | auditor_ok: 0
  warnings: []
  issues: ['PRO 18: missing auditor_model', 'PRO 19: missing auditor_model',
           'PRO 20: missing auditor_model', 'PRO 21: missing auditor_model']

export_bible.audit_ot_chapter('PRO', ch, src, tr):
  ch 18: ([], []) | auditor_model: ''
  ch 19: ([], []) | auditor_model: ''
  ch 20: ([], []) | auditor_model: ''
  ch 21: ([], []) | auditor_model: ''
```
