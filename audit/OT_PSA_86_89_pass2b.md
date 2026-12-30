# Pass 2B Literary & Clean-Room Audit — Psalms (`PSA`) Batch B16: Chapters 86–89 (Closing Batch of Book III)

> **Scope:** Literary Craft, Clean-Room De-Echoing, Poetic Parallelism, Register Separation, Leitmotif Continuity & Hygiene Audit on `translations/ot/PSA/ch_86.json`–`ch_89.json` (`4` chapters, `96` MT verses: `2` prose [`88:1, 89:1`] / `94` poetic incl. Cat B [`86:1, 87:1`]).
> **Governance:** Strictly bound by `CHARTER.md` (v2.0), `data\ot\PSA\brief_PSA.md`, and Pass 2A report (`OT_PSA_86_89_pass2a.md`), aligned with Book III (`PSA 73–85`) Pass 2B standards.
> **Status:** Complete — **`111` net unique field edits applied across `94` unique verses** (`1` `OAV` + `93` `OLV` + `17` `ODV`; **`0` `exegetical_note` changes — all `96` notes, including all `38` Pass 2A edits, verified byte-for-byte preserved!**). **`"auditor_model": ""` kept on all `4` chapters** (reserved for Pass 3).

---

## 1. Hard Locks, Hygiene & Post-Edit Verification Matrix

| Metric / Hard Lock | Required / Source | Verified Post-Edit | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `96` MT vv | `ch_86` (`17`), `ch_87` (`7`), `ch_88` (`19`), `ch_89` (`53`) = **`96` vv** | PASS |
| Prose / Poetry & `\n` Parity | `2` prose (`88:1, 89:1`) / `94` poetic (incl. Cat B `86:1, 87:1`) | `2` prose (`0` `\n`) / `94` poetic (`l_oav == l_olv == l_odv >= 2`) | PASS |
| **`H3068` (`יְהוָה`)** | `20` (`OAV: 20 YHWH`, `OLV/ODV: 20 Yahweh`, `0` `LORD`) | `OAV=20`, `OLV=20`, `ODV=20`, `LORD=0` | PASS |
| **`H3069` (`יְהוִה`)** | `0` | `0` | PASS |
| **`H3050` (*Yah*)** | `1` (`89:9`) — `Yah` in all 3 tiers | `1/1/1` (`OAV`/`OLV`/`ODV`) | PASS |
| **`H7585` (*Sheol*)** | `3/3` (`86:13, 88:4, 89:49`) — `Sheol` in all 3 tiers | `3/3/3` (`OAV`/`OLV`/`ODV`) | PASS |
| **`H5542` (*Selah*)** | `8/8` (`87:3,6; 88:8,11; 89:5,38,46,49`) — `\nSelah` | `8/8/8` dedicated `\nSelah` lines (`OAV`/`OLV`/`ODV`) | PASS |
| **Masoretic *Ketiv/Qere*** | `2/2` (`89:18` `תרים`/`תָּרוּם`; `89:29` `אשמור`/`אֶשְׁמָר`) | `2/2` follow Qere in all 3 tiers; both cited verbatim in notes | PASS |
| **Genuine `2fs` (`Sp2fs`) Zion** | `2` (`87:3, 7`) | Preserved as direct feminine Zion address across all 3 tiers | PASS |
| **Book III Closing Doxology** | `89:53` [EV `89:52`] | Unchanged, locked to Books I (`41:14`) & II (`72:18–19`) convention | PASS |
| **Pass 2A Apparatus Lock** | Preserve all `38` Pass 2A `exegetical_note` edits | All `96/96` `exegetical_note` fields asserted **byte-for-byte identical** | PASS |
| **Register & Hygiene Sweep** | `0` vocative `O` (`OLV`/`ODV`), `0` `shall` (`OLV`/`ODV`), `0` `behold` (`OLV`/`ODV`), `0` contractions (`OLV`/`ODV`), `0` tier collisions, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, balanced curly quotes | **`0` issues across all checks** (all `13` `’` tokens in `OLV`/`ODV` are genuine possessives or closing nested single quotes; multi-verse quotes `89:4–5` & `89:20–38` balanced) | PASS |
| **`auditor_model`** | Keep `""` on all `4` chapters | `""` on `ch_86.json`–`ch_89.json` | PASS |
| **`verify_wisdom.verify_range("PSA", range(86, 90))`** | Only `4` expected `missing auditor_model` notices; `0` warnings/info | Exact `4` `missing auditor_model` notices; `warnings=[]`, `info=[]` | PASS |
| **`export_bible.audit_ot_chapter`** | `errs=[], warns=[]` on all `4` chapters | `errs=[], warns=[]` on `PSA 86, 87, 88, 89` | PASS |

---

## 2. Per-Chapter Edit Summary (`111` Field Edits Across `94` Unique Verses)

| Ch | `OAV` | `OLV` | `ODV` | Unique vv | Unchanged vv | Key Issues Resolved |
|---:|---:|---:|---:|---:|---:|---|
| **`86`** | `0` | `17` | `7` | `17` | `0` | Cleared **`9` `OLV` vocative `O`s** (`86:2,3,4,5,8,9,12,14,15`), **`2` `OLV` `shall`s** (`86:9`), and heavy ESV/NIV/NASB/CSB verbatim echoes—especially **`86:5`** (*good and ready to pardon, rich in steadfast love*), **`86:11`** (*gather my heart into one* / *keep my heart undivided*), **`86:15`** (*God of compassion and grace, forbearing, rich in steadfast love and faithfulness*), **`86:16`** (fixed both `OLV` & `ODV` verbatim echoes of *give your strength to your servant / save the son of your maidservant* + removed unattested `faithful`), and **`86:17`** (25-word ESV run). Kept **`Sheol`** (`86:13`). |
| **`87`** | `0` | `7` | `3` | `7` | `0` | Cleared **`1` `OLV` vocative `O`** (`87:3`), **`2` `OLV` `shall`s** (`87:5, 7`), **`1` `OLV` `behold`** (`87:4` → `see`), and verbatim echoes on **`87:1–7`**, especially **`87:3`** (*Splendid things are declared of you, city of God!* / *Words of glory are spoken about you, city of God!*), preserving genuine `2fs` Zion (`87:3, 7`) and both `\nSelah` lines (`87:3, 6`). |
| **`88`** | `0` | `18` | `3` | `18` | `1` (`88:1`) | De-echoed all `18` poetic verses (`88:2–19`), keeping prose superscription `88:1` untouched. Key clean-room breaks: `88:2–4` (preserved **`Sheol`** at `88:4`), `88:5–14` (kept both `\nSelah` lines `88:8, 11`, concrete `open palms` at `88:10`, `shades` at `88:11`, `Abaddon` at `88:12`), `88:15` (linked `spurn` to `89:39` `זָנַח`), and **`88:19`** [EV `88:18`] (*my sole acquaintance is the dark* / *darkness alone keeps me company now*, eliminating *darkness is my only companion* in both `OLV` and `ODV`). |
| **`89`** | `1` | `51` | `4` | `52` | `1` (`89:53`) | Cleared **`2` `OLV` vocative `O`s** (`89:9, 51`), **`11` `OLV` `shall`s** (`89:22[2×], 23[2×], 25[2×], 27, 29, 37, 38`), **`2` tier collisions** (`89:1` `OLV==ODV` → `ODV: A Maskil by Ethan the Ezrahite.`; `89:21` `OAV==OLV` → `OAV: with [the] oil of my holiness`, `OLV: David my servant I have found; with my sacred oil`), and de-echoed **`89:2–52`**—especially **`89:2`**, **`89:15`**, **`89:16`** (*How happy the people familiar with the joyful shout*), **`89:27–38`** (covenant oracle with David, preserving Qere `89:29`, `חָלַל III` `profane` thread across `89:32, 35, 40`, and multi-verse quotes), **`89:40`**, **`89:43`**, **`89:47`**, and **`89:49`** (**`Sheol`** + `\nSelah`). Kept **`Yah`** (`89:9`), **`2/2` K/Q**, **`4/4` `\nSelah`**, and canonical closing doxology **`89:53`** intact. |
| **Total** | **`1`** | **`93`** | **`17`** | **`94`** | **`2`** | **`0` errors, `0` warnings, `0` known commercial echoes, `0` apparatus mutations.** |

---

## 3. Complete Itemized Edit Log (`ch_86`–`ch_89`)

### `ch_86.json` (`17` vv: `17` `OLV` + `7` `ODV`)
- **`86:1`** (`OLV`): `Incline your ear, Yahweh, and answer me, / for I am afflicted and needy.` → `Turn your ear, Yahweh, and answer me, / for afflicted and needy am I.`
- **`86:2`** (`OLV`): Cleared `O` + echo → `Keep watch over my soul, for faithful am I; / my God, rescue the servant who trusts in you.`
- **`86:3`** (`OLV`): Cleared `O` + echo → `Be gracious to me, Lord, / for to you I cry throughout the day.`
- **`86:4`** (`OLV`): Cleared `O` + 15-word echo → `Bring gladness to your servant’s soul, / for to you, Lord, I raise my soul.`
- **`86:5`** (`OLV`): Cleared `O` + 17-word echo → `For you, Lord, are good and ready to pardon, / rich in steadfast love for all who call to you.`
- **`86:6`** (`OLV`): De-echoed → `Open your ear, Yahweh, to my prayer, / and listen to my pleas for grace.`
- **`86:7`** (`OLV`): De-echoed → `When the day of distress comes, I call to you, / for you will surely answer me.`
- **`86:8`** (`OLV`): Cleared `O` + 15-word echo → `None among the gods is like you, Lord, / and nothing equals your works.`
- **`86:9`** (`OLV` + `ODV`): Cleared `O` + `2×` `shall` + 21-word echo → `OLV`: `All the nations you have fashioned will come to bow before you, Lord, / and give glory to your name;` · `ODV`: `Every nation you created will come and kneel in worship before you, Lord, / and honor your name;`
- **`86:10`** (`OLV`): De-echoed → `for great are you, performing wonders; / you, and you alone, are God.`
- **`86:11`** (`OLV` + `ODV`): Cleared verbatim ESV/NIV echoes → `OLV`: `Instruct me in your way, Yahweh, / so I may walk steadfastly in your truth; / gather my heart into one to revere your name!` · `ODV`: `Show me how to walk your path, Yahweh, / so I live faithfully in your truth; / keep my heart undivided as I stand in awe of your name!`
- **`86:12`** (`OLV` + `ODV`): Cleared `O` + 17-word echo → `OLV`: `With my whole heart I give thanks to you, Lord my God, / and forever I will honor your name;` · `ODV`: `Lord my God, I will thank you with every part of my heart, / and I will bring glory to your name forever;`
- **`86:13`** (`OLV`): De-echoed (kept `Sheol`) → `for vast is your steadfast love upon me; / you have snatched my soul from lowest Sheol.`
- **`86:14`** (`OLV` + `ODV`): Cleared `O` + echo → `OLV`: `God, arrogant men have turned against me; / a mob of ruthless foes hunt my soul, / never placing you before them.` · `ODV`: `God, brazen attackers have risen against me; / a gang of ruthless men are hunting for my life, / and they pay no regard to you at all.`
- **`86:15`** (`OLV` + `ODV`): Cleared `O` + Sinai-formula echo → `OLV`: `Yet you, Lord, are a God of compassion and grace, / forbearing, rich in steadfast love and faithfulness.` · `ODV`: `Yet you, Lord, are a compassionate and gracious God, / patient and slow to burn with anger, overflowing with unfailing love and faithfulness.`
- **`86:16`** (`OLV` + `ODV`): Cleared 20-word ESV echo & unattested `faithful` → `OLV`: `Turn your gaze to me and show me grace; / confer your might upon your servant, / and deliver the son of your serving woman!` · `ODV`: `Look my way and show me kindness; / lend your strength to me, your servant, / and rescue the son born to your maidservant!`
- **`86:17`** (`OLV` + `ODV`): Cleared 25-word ESV echo → `OLV`: `Display a token of your favor toward me, / so those who despise me look on in disgrace, / for you yourself, Yahweh, have aided and consoled me!` · `ODV`: `Give me a clear sign of your goodness, / so that those who hate me will see it and be shamed, / for you yourself, Yahweh, have come to my aid and comforted me!`

### `ch_87.json` (`7` vv: `7` `OLV` + `3` `ODV`)
- **`87:1`** (`OLV` + `ODV`): De-echoed Cat B opening → `OLV`: `Of the sons of Korah. A psalm, a song. / His foundation rests on the sacred mountains.` · `ODV`: `For the sons of Korah. A psalm and a song. / The city he founded stands firm upon the holy mountains.`
- **`87:2`** (`OLV`): De-echoed → `Yahweh treasures the gates of Zion / above every habitation of Jacob.`
- **`87:3`** (`OLV` + `ODV`): Cleared `O` + verbatim echo (kept `2fs` Zion + `\nSelah`) → `OLV`: `Splendid things are declared of you, / city of God! / Selah` · `ODV`: `Words of glory are spoken about you, / city of God! / Selah`
- **`87:4`** (`OLV`): Cleared `behold` + echo → `“I will name Rahab and Babylon among those who know me; / see, Philistia and Tyre, alongside Cush— / ‘This one was born there!’”`
- **`87:5`** (`OLV`): Cleared `shall` + 17-word echo → `Of Zion it will be told, “One after another was born within her,” / and the Most High himself will set her firmly in place.`
- **`87:6`** (`OLV`): De-echoed (kept `\nSelah`) → `Yahweh will write down in the roll of the peoples, / “This one was born there!” / Selah`
- **`87:7`** (`OLV` + `ODV`): Cleared `shall` + echo (kept `2fs` Zion) → `OLV`: `Singers and dancers alike proclaim, / “Every wellspring of mine is in you!”` · `ODV`: `Singers and dancers alike will shout in celebration, / “Every spring of my joy flows from you!”`

### `ch_88.json` (`18` vv edited: `18` `OLV` + `3` `ODV`; `88:1` unchanged prose)
- **`88:2–10`**: De-echoed `OLV` across every verse (`88:2` *God of my deliverance*; `88:3` *bend your ear to my piercing cry*; `88:4` *surfeited with anguish ... brink of Sheol*; `88:5` *reckoned ... warrior without strength*; `88:6` *turned loose ... fallen who lie in the tomb*; `88:7` *lowest Pit ... watery deep*; `88:8` *fury presses hard ... breaking wave ... Selah*; `88:9` *banished my closest friends ... caged inside*; `88:10` *eye wastes away ... stretching open my palms*, plus `ODV` tightened *and lift my open palms toward you.*).
- **`88:11–18`**: De-echoed `OLV` across every verse (`88:11` *display wonders ... shades stand up ... Selah*; `88:12` *proclaimed inside the tomb ... Abaddon*; `88:13` *marvels recognized ... realm of forgetting*; `88:14` *cry to you for rescue ... dawn ... goes out to meet you*; `88:15` `OLV`: *Why, Yahweh, do you spurn my soul? / Why turn your face away from me?*, `ODV`: *Why do you shut me out, Yahweh? / Why do you keep your face hidden from me?*; `88:16` *earliest days ... borne your dread and am left numb*; `88:17` *burning fury ... alarms have cut me off altogether*; `88:18` *ring me round like rising waters ... shut me in*).
- **`88:19`** (`OLV` + `ODV`): Cleared *darkness is my only companion* echo → `OLV`: `You have pushed far from me loved one and neighbor; / my sole acquaintance is the dark.` · `ODV`: `You have driven away every loved one and neighbor; / darkness alone keeps me company now.`

### `ch_89.json` (`52` vv edited: `1` `OAV` + `51` `OLV` + `4` `ODV`; `89:53` unchanged doxology)
- **`89:1`** (`ODV`): Cleared `OLV==ODV` collision → `A Maskil by Ethan the Ezrahite.`
- **`89:2–5`**: De-echoed `OLV` (`89:2` *Forever I will celebrate in song Yahweh’s acts of steadfast love*; `89:3` *stands built for all time*, plus `ODV` removed unattested `Your`; `89:4` *struck a covenant*; `89:5` *secure your descendants ... raise up your throne ... Selah*).
- **`89:6–19`**: De-echoed `OLV` across entire cosmic hymn: cleared `O` in `89:9` (kept **`Yah`**!), restored `?` on `89:8` `ODV`, de-echoed **`89:15`** (*anchor your throne ... stride before your face*) and **`89:16`** (*How happy the people familiar with the joyful shout*), kept Qere `89:18` (*our horn rises high*).
- **`89:20–38`**: Resolved `89:21` `OAV==OLV` collision (`OAV`: *with [the] oil of my holiness I have anointed him,*; `OLV`: *David my servant I have found; / with my sacred oil I have anointed him,*); cleared **all `10` `OLV` `shall`s** (`89:22[2×], 23[2×], 25[2×], 27, 29, 37, 38`); de-echoed **`89:27–38`** completely while keeping Qere `89:29`, the `חָלַל III` `profane` thread (`89:32, 35, 40`), balanced multi-verse quotes (`89:20–38`), and `\nSelah` (`89:38`).
- **`89:39–52`**: De-echoed royal lament (`89:39` *spurned him* linking to `88:15`; `89:40` *profaned his crown down into the dirt*; `89:41–46` martial ruin + `\nSelah` at `89:46`; `89:47` `OLV`/`ODV` separated *blaze* vs *fierce anger*; `89:48–49` brief span + **`Sheol`** + `\nSelah`; `89:50` *earlier acts of steadfast love*; `89:51` cleared `O` + echo; `89:52` *jeering at every step of your anointed*).
- **`89:53`**: Preserved canonical Book III Closing Doxology unchanged across all 3 tiers.

---

## 4. Post-Edit Verification Output

```text
echo_and_quote_check.py:
  Total known-echo hits: 0
  PSA 86 [OAV/OLV/ODV]: double 0/0, single 0/0 -> OK
  PSA 87 [OAV/OLV/ODV]: double 4/4, single 1/1 -> OK
  PSA 88 [OAV/OLV/ODV]: double 0/0, single 0/0 -> OK
  PSA 89 [OAV/OLV/ODV]: double 3/3, single 2/2 -> OK

verify_wisdom.verify_range('PSA', range(86, 90)):
  book='PSA', chapters=4, verses=96
  issues=['PSA 86: missing auditor_model', 'PSA 87: missing auditor_model',
          'PSA 88: missing auditor_model', 'PSA 89: missing auditor_model']
  warnings=[], info=[]
  h3068=20, h3069=0, h3050=1, oav_yhwh=20, olv_yahweh=20, odv_yahweh=20
  poetry=94, sheol_ok=3, kq_ok=2, kq_total=2, kq_pairs=2, auditor_ok=0

export_bible.audit_ot_chapter:
  PSA 86: errs=[], warns=[], auditor_model=''
  PSA 87: errs=[], warns=[], auditor_model=''
  PSA 88: errs=[], warns=[], auditor_model=''
  PSA 89: errs=[], warns=[], auditor_model=''

Hard-lock counts:
  H3068: OAV_YHWH=20, OLV_Yahweh=20, ODV_Yahweh=20, LORD=0
  H3050 Yah: OAV=1, OLV=1, ODV=1
  H7585 Sheol: OAV=3, OLV=3, ODV=3
  H5542 \nSelah: OAV=8, OLV=8, ODV=8
```
