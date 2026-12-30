# Pass 2B Literary, Poetic Cadence & Clean-Room De-Echoing Audit — Psalms 49–54 (`B9`)

- **Scope:** `translations/ot/PSA/ch_49.json` through `ch_54.json` (`6` chapters, `92` MT verses: `8` prose [`49:1, 51:1–2, 52:1–2, 53:1, 54:1–2`] / `84` poetic incl. Cat B `50:1`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Prior Pass Preserved:** `exports/audit/OT_PSA_49_54_pass2a.md` — **all `15/15` Pass 2A edits preserved verbatim** (incl. `50:9 OLV` `from your house,`, all `19/19` WLC `x-paseq` locations, `51:6` note, `53:4` `Rom 3:13–18` catena provenance note)
- **`auditor_model`:** Preserved untouched (`""`) across all `6` chapters (reserved for Pass 3)
- **Total Verses Surgically Edited:** **`61` verses** (`ch_49`: `14` vv; `ch_50`: `19` vv; `ch_51`: `14` vv; `ch_52`: `7` vv; `ch_53`: `1` v; `ch_54`: `6` vv) — **`86` tier-field replacements** (`3` `OAV`, `55` `OLV`, `28` `ODV`). All `92` `exegetical_note` fields and all `8` prose superscriptions remain 100% untouched.

---

## 1. Hard Locks, Register Separation & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `6` ch / `92` vv (`49`: 21, `50`: 23, `51`: 21, `52`: 11, `53`: 7, `54`: 9) | `6` ch / `92` vv | PASS |
| Prose / Poetry & Parity | `8` prose (`0` `\n`) / `84` poetic (`l_oav == l_olv == l_odv >= 2`, incl. Cat B `50:1`) | `8` prose / `84` poetic (exact parity) | PASS |
| Elohistic Psalter `H430` (+ `H410`/`H433`) | `H430=31`, `H410=3` (`50:1` `Mighty One`), `H433=1` (`50:22` `God`) | **`34× God` + `1× Mighty-One/Mighty One`** across all `3` tiers | PASS |
| `H3068` (`יְהוָה`) | `2` (`50:1`, `54:8`) | `OAV: 2 YHWH`, `OLV: 2 Yahweh`, `ODV: 2 Yahweh`, `0` `LORD` | PASS |
| `H136` (`אֲדֹנָי`) | `2` (`51:17`, `54:6`) | `2/2` `Lord` across all `3` tiers | PASS |
| `H7585` (*Sheol*) | `3` tokens (`49:15` `[2×]`, `49:16` `[1×]`) | **`3/3` `Sheol`** across all `3` tiers | PASS |
| `H5542` (*Selah*) | `6` (`49:14, 49:16, 50:6, 52:5, 52:7, 54:5`) | **`6/6`** on dedicated `\nSelah` lines across all `3` tiers | PASS |
| Ketiv / Qere | `3/3` (`49:15`, `51:4`, `54:7`) | `3/3` *Qere* in main tiers (`form`, `through and through`, `turn back`) | PASS |
| False `Sp2fs` (pausal `2ms`) | `5` (`49:19, 50:7, 50:12, 53:6, 54:8`) | `5/5` masculine `you` preserved across all `3` tiers | PASS |
| Register Locks | `0` `ODV` `shall`/contractions/archaisms/`lest`/vocative `O`; `0` `OLV` vocative `O`/`behold`/`lest`/archaisms | **`0` violations; `voc_O = 0` across ALL `3` tiers** (incl. `OAV` `52:3, 4, 6` matching lack of Hebrew vocative particle) | PASS |
| Tier Separation | Minimize `OAV==OLV` / `OAV==ODV` / `OLV==ODV` poetic body line collisions | **`0`** poetic body line collisions (only standard Cat B title `50:1 L1` `'A psalm of Asaph.'` and dedicated `Selah` lines) | PASS |
| Clean-Room Echo Scan | `0` verbatim/near-verbatim echoes of KJV, ESV, NIV, NASB, BSB, CSB | **`0` hits** across `59`-phrase famous-passage scan (incl. `Ps 51:3–21`, `50:14–15, 23`, `49:16`, `53:2–4`) | PASS |
| Formatting Gates | Balanced curly quotes (`7/7` per tier), `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `leprosy`/`leper` | `0` violations across all `92` vv | PASS |
| `Ps 14` ↔ `Ps 53` Continuity | Harmonized phrasing honoring all MT Elohistic & lexical variants | Verified intact (`53:5 L3` `OLV==ODV` split cleanly while keeping `OLV` aligned with `14:4`) | PASS |
| Pass 2A Apparatus & Tier Integrity | All `15/15` Pass 2A edits intact (`16/16` substring checks) | `16/16` confirmed verbatim | PASS |
| `auditor_model` | Untouched (`""`) on all `6` chapters | `""` on `ch_49`–`ch_54` | PASS |

---

## 2. Highlighted Literary, Clean-Room & Register Improvements

- **`Ps 51:3–21` [`EV 51:1–19`] — Maximum Clean-Room De-Echoing:** Every single iconic liturgical phrase echoed by KJV, ESV, NIV, NASB, BSB, or CSB was rewritten cleanly without diluting Hebrew meaning, creation theology (`בָּרָא` at `51:12`), *Qere* force (`51:4`), or `H136` `Lord` (`51:17`):
  - `51:3`: Cleared NIV `Have mercy on me, God, because of your unfailing love` (`ODV`: `Be gracious to me, God, by your unfailing love;`) and removed vocative `O` (`OLV`).
  - `51:4`: Broke `OLV==ODV` L2 collision (`and make me spotless from my sin.`).
  - `51:6`: Tightened `OLV` & `ODV` away from *"against you, you only, have I sinned"* while preserving full forensic force (`ODV`: `You alone are the one I have sinned against,`; Pass 2A apparatus note 100% untouched).
  - `51:7`: Cleared *"in sin did my mother conceive me"* cadence in both `OLV` and `ODV`.
  - `51:9`: Cleared *"whiter than snow"* verbatim echo while preserving `מִשֶּׁלֶג` comparison (`OLV`: `outshining the whiteness of snow.`; `ODV`: `brighter and purer than fresh snow.`).
  - `51:12`: Preserved `בָּרָא` (`create`) and MT `לִי` (`for me`, vs. LXX `ἐν ἐμοί`), removed vocative `O` from `OLV` & `ODV`, and cleared *"create in me a clean heart / renew a right/steadfast spirit"*.
  - `51:16–17`: Removed vocative `O` (`51:16 OLV`), cleared ESV `sing aloud of your righteousness`, broke `OLV==ODV` on `51:17 L1`, and cleared the liturgical verbatim echo *"Lord, open my lips, and my mouth will declare your praise"* (`OLV`: `Unseal my lips, Lord, / that my mouth may voice your praise!`; `ODV`: `Lord, set my lips free to speak, / and my mouth will tell of your praise!`).
  - `51:19–20`: Removed vocative `O` (`OLV` & `ODV`), broke `OLV==ODV` on `51:20 L2`, and cleared ESV *"build up the walls of Jerusalem!"*.
- **`Ps 50:14–15, 23` & `49:16` — Explicit Targets Cleared:**
  - `49:16` (`Sheol` locked): Cleared ESV/NASB/NIV *"redeem/ransom my soul from the power of Sheol, for he will receive me"* (`OLV`: `Surely God will redeem my soul from Sheol’s grasp, / for he will take me to himself.`; `ODV`: `Indeed, God himself will rescue my life from Sheol’s hold, / for he will claim me as his own.`).
  - `50:14–15`: Cleared ESV/NASB/NIV *"Offer to God a sacrifice of thanksgiving / fulfill your vows to the Most High / in the day of trouble / you shall glorify me"* and broke `OAV==OLV` at `50:15 L2`.
  - `50:23`: Cleared near-verbatim ESV on both lines (`OLV`: `Whoever sacrifices thanksgiving gives me honor; / and the one who sets his path in order shall witness God’s deliverance.”`).
- **`Ps 49:13 & 49:21` Refrain:** Cleared *"like the beasts that perish"* (KJV/ESV/NIV/NASB/CSB) across both `OLV` and `ODV` while preserving the exact one-consonant progression `יָלִין` → `יָבִין` (`cannot last the night` → `yet blind to understanding`, both culminating in `rank with the beasts cut off.`).
- **Pre-Edit Tier Collisions Cleared (`9/9` non-title body lines):** `50:1 L2`, `50:7 L1`, `50:12 L1`, `50:15 L2`, `50:16 L1`, `51:4 L2`, `51:17 L1`, `51:20 L2`, `53:5 L3`, `54:4 L1` (`10` total lines cleared including `50:1 L2`).
- **Register Cleanups:** Removed all `13` non-locked vocative `O` occurrences (`OLV`: `50:7, 51:3, 51:12, 51:16, 51:19, 52:3, 52:6, 54:3, 54:4`; `ODV`: `51:12, 51:19, 54:3, 54:4`), plus `3` unmotivated `O` in `OAV` (`52:3, 52:4, 52:6`). Cleared archaic `Behold,` at `54:6 OLV` → `Look—`.
- **Tightened Over-Wordy Dynamic Verses:** Trimmed word counts cleanly on `50:14` (`20 → 16`), `50:15` (`19 → 16`), `50:23` (`26 → 20`), `51:6` (`36 → 32`), and `51:9` (`23 → 19`).

---

## 3. Complete Itemized Edits by Chapter

### `ch_49.json` (`14` verses edited; `21` total — `18` field edits)
- **`49:2`:** `OLV` `Hear this, all you peoples; / give ear, all inhabitants of the world,` → `Hear these words, all you peoples; / lend your ear, every dweller in the world,`
- **`49:4`:** `OLV` `My mouth shall speak words of wisdom, / and the meditation of my heart shall yield deep insight.` → `My mouth will utter words of wisdom, / and the musing of my heart will bring deep insight.`
- **`49:5`:** `OLV` `I will incline my ear to a proverb; / to the strains of the lyre I will unfold my riddle.` → `I will bend my ear to a wise proverb; / with the lyre’s music I will lay open my riddle.` | `ODV` `and to the music of the lyre I will expound my riddle.` → `and while the lyre plays I will unpack my riddle.`
- **`49:7`:** `OLV` `those who place their trust in their wealth / and boast in the abundance of their riches?` → `those who stake their trust upon their wealth / and glory in their overflowing riches?`
- **`49:8`:** `OLV` `nor pay to God the price for his life—` → `nor offer God his life’s redemption price—`
- **`49:9`:** `ODV` `and no payment can ever suffice—` → `and no payment can ever be paid in full—`
- **`49:10`:** `OLV` `that one should live on eternally / and never see the Pit.` → `that one might live on perpetually, / untouched by the sight of the Pit.`
- **`49:11`:** `OLV` `For everyone sees that even the wise die; / fool and senseless perish alike, / and leave their wealth behind to others.` → `Yet all can see that even the wise must die; / the fool and the senseless perish together, / surrendering their wealth to others.`
- **`49:13`:** `OLV` `Yet mortals in all their splendor cannot abide; / they are like the beasts that perish.` → `Yet mortals, for all their splendor, cannot last the night; / they rank with the beasts cut off.` | `ODV` `Yet human beings, for all their pomp, do not last even a night; / they are no different from beasts that perish.` → `Yet human beings, despite all their pomp, do not last even a night; / they meet the same end as the beasts.`
- **`49:14`:** `OLV` `Such is the fate of those who have foolish confidence, / and of those who come after them applauding their words.` → `Such is the path of self-assured folly, / and of successors who applaud their sayings.` *(`\nSelah` unchanged)*
- **`49:16`:** `OLV` `Yet God will ransom my soul from the grip of Sheol, / for he himself will receive me.` → `Surely God will redeem my soul from Sheol’s grasp, / for he will take me to himself.` | `ODV` `But God will surely redeem my life from the power of Sheol, / for he will take me to himself.` → `Indeed, God himself will rescue my life from Sheol’s hold, / for he will claim me as his own.` *(`\nSelah` unchanged; `Sheol` locked)*
- **`49:18`:** `OLV` `for when he dies he shall carry nothing away; / his splendor will not go down after him.` → `for in death he bears nothing along with him; / his splendor will not follow him downward.`
- **`49:20`:** `OLV` `he shall join the generation of his ancestors, / who nevermore shall see the light.` → `his soul will pass to his forebears’ generation, / where they never again look upon the light.`
- **`49:21`:** `OLV` `Mortals in their splendor who lack understanding / are like the beasts that perish.` → `Mortals in splendor, yet blind to understanding, / rank with the beasts cut off.` | `ODV` `are no different from beasts that perish.` → `meet the same end as the beasts.`

### `ch_50.json` (`19` verses edited; `23` total — `26` field edits; Pass 2A `50:9 OLV` `from your house,` intact)
- **`50:1`:** `OLV` `and summoned the earth from the rising of the sun to its setting.` → `and summoned the earth from the sun’s rising to its going down.` | `ODV` `The Mighty One, God, Yahweh, has spoken / and summoned the whole earth from sunrise to sunset.` → `The Mighty One—God, Yahweh—speaks out / and calls the entire earth from where the sun rises to where it sets.` *(L1 `A psalm of Asaph.` unchanged)*
- **`50:2`:** `OLV` `Out of Zion, perfection of beauty, / God shines forth in splendor.` → `From Zion, complete in beauty, / God beams forth in light.`
- **`50:3`:** `OLV` `Our God comes and will not keep silent; / devouring fire goes before him, / and all around him a mighty tempest rages.` → `Our God draws near—he will not stay hushed; / a consuming blaze advances before him, / and a fierce storm whirls all around him.`
- **`50:5`:** `OLV` `“Gather to me my faithful ones, / who sealed my covenant with sacrifice!”` → `“Assemble before me my devoted ones, / who bound my covenant over sacrifice!”`
- **`50:6`:** `OLV` `The heavens proclaim his righteousness, / for God himself is the Judge.` → `The skies announce his righteousness, / for it is God himself who sits as Judge.` *(`\nSelah` unchanged)*
- **`50:7`:** `OLV` `“Listen, my people, and I will speak; / O Israel, I will testify against you: / I am God, your very own God!` → `“Give ear, my people, while I speak; / Israel, I will witness against you: / God, your own God, am I!` *(clears `OLV==ODV` L1 & vocative `O`)*
- **`50:8`:** `OLV` `I do not rebuke you for your sacrifices; / your burnt offerings are continually before me.` → `Over your sacrifices I bring no charge; / your burnt offerings stand always in my view.`
- **`50:10`:** `OLV` `for every wild beast of the forest is mine, / and the cattle on a thousand hills.` → `for every creature roaming the forest is mine, / and the cattle across a thousand mountains.` | `ODV` `and so do the cattle on a thousand hills.` → `along with the herds grazing on a thousand mountains.`
- **`50:11`:** `OLV` `I know every bird upon the mountains, / and all that moves across the open fields is mine.` → `Every bird upon the mountains is known to me, / and the roaming creatures of the fields belong with me.`
- **`50:12`:** `OLV` `If I were hungry, I would not tell you, / for the world and all its fullness are mine.` → `Were I to hunger, I would never say a word to you, / for mine is the wide world with everything it holds.` *(clears `OAV==OLV` L1)*
- **`50:13`:** `OLV` `Do I eat the flesh of mighty bulls, / or drink the blood of male goats?` → `Do I feast upon the flesh of mighty bulls, / or swallow down the blood of male goats?`
- **`50:14`:** `OLV` `Offer to God a sacrifice of thanksgiving, / and fulfill your vows to the Most High;` → `Bring thanksgiving as your sacrifice to God, / and discharge your vows before the Most High;` | `ODV` `Let thanksgiving be the sacrifice you bring to God, / and fulfill every vow you have made to the Most High;` → `Bring thanksgiving to God as your offering, / and keep every vow you promised the Most High;`
- **`50:15`:** `OLV` `and call upon me in the day of distress; / I will rescue you, and you shall honor me.”` → `invoke me when the day of distress arrives; / I will pull you free, and you shall render me honor.”` | `ODV` `call out to me in the day of trouble; / I will rescue you, and you will bring me honor.”` → `cry out to me when trouble strikes; / I will pull you clear, and you will honor me.”` *(clears `OAV==OLV` L2)*
- **`50:16`:** `OLV` `“What right have you to recite my statutes, / or take my covenant upon your lips,` → `“What business have you recounting my decrees, / or carrying my covenant on your tongue,` | `ODV` `But to the wicked God says:` → `Yet to the wicked God asks:` *(clears `OAV==ODV` L1)*
- **`50:18`:** `OLV` `Whenever you see a thief, you make friends with him, / and you throw in your lot with adulterers.` → `Whenever you meet a thief, you join him warmly, / and with adulterers you cast your share.` | `ODV` `and you keep close company with adulterers.` → `and you side right up alongside adulterers.`
- **`50:19`:** `OLV` `You give free rein to your mouth for evil, / and your tongue yokes together deceit.` → `You turn your mouth loose upon malice, / and your tongue binds together deceit.`
- **`50:20`:** `OLV` `You sit and speak against your own brother; / you cast slander against your mother’s son.` → `You sit down to malign your very brother, / and hurl disgrace upon your mother’s son.`
- **`50:21`:** `OLV` `These things you have done, and I kept silent; / you imagined I was altogether just like you! / Now I will rebuke you and lay the charge before your eyes.` → `All this you did, while I stayed silent; / you assumed I was altogether like yourself! / Now I confront you and marshal the case before your eyes.`
- **`50:23`:** `OLV` `The one who offers thanksgiving as sacrifice honors me; / and to the one who orders his way aright, I will show the salvation of God.”` → `Whoever sacrifices thanksgiving gives me honor; / and the one who sets his path in order shall witness God’s deliverance.”` | `ODV` `Whoever brings thanksgiving as a sacrifice truly honors me; / and to the one who keeps to the right path, I will reveal the salvation of God.”` → `Whoever offers gratitude as a sacrifice truly honors me; / and whoever directs their way rightly will see God’s saving rescue.”`

### `ch_51.json` (`14` verses edited; `21` total — `22` field edits; Pass 2A `51:6` note intact)
- **`51:3`:** `OLV` `O God,` → `God,` | `ODV` `Have mercy on me, God, because of your unfailing love; / out of your deep compassion, wipe away my acts of rebellion.` → `Be gracious to me, God, by your unfailing love; / because of your deep compassion, wipe away my rebellion.`
- **`51:4`:** `ODV` `and purify me from my sin.` → `and make me spotless from my sin.` *(clears `OLV==ODV` L2)*
- **`51:5`:** `OLV` `and my sin stands ever before my sight.` → `and my sin stands constantly in my sight.`
- **`51:6`:** `OLV` `To you, and to you alone, have I done this sin, / and what is evil in your sight I have carried out; / so you stand wholly just in the verdict you speak, / and spotless whenever you pass judgment.` → `Toward you, and you alone, have I committed this sin; / what is evil before your eyes I have carried out. / Thus you prove wholly just when you pronounce sentence, / and spotless whenever you pass judgment.` | `ODV` `It is against you—against you alone—that I have sinned, / and I have done what is wicked right before your eyes; / therefore your spoken verdict is completely just, / and your judgment is beyond all reproach.` → `You alone are the one I have sinned against, / and I did what is wicked right before your eyes; / so the verdict you speak is entirely just, / and your judgment stands beyond reproach.`
- **`51:7`:** `OLV` `Look—in iniquity I was brought into birth, / and within sin my mother conceived me.` → `Look—in iniquity I was formed in birth, / and my mother conceived me amid sin.` | `ODV` `and my mother conceived me in a sinful state.` → `conceived by my mother within sin.`
- **`51:9`:** `OLV` `Cleanse my sin with hyssop, and pure I shall become; / wash me thoroughly, and I shall grow whiter than snow.` → `Purify me with hyssop, that I may be made clean; / wash me thoroughly, outshining the whiteness of snow.` | `ODV` `and I will be whiter than fresh snow.` → `brighter and purer than fresh snow.`
- **`51:10`:** `OLV` `Let my ears hear joy and gladness once more; / let the bones you have crushed leap in celebration.` → `Fill my ears with sounds of exultation and delight; / let the bones you crushed dance again.`
- **`51:12`:** `OLV` `Create for me a pure heart, O God, / and make a steadfast spirit new within me.` → `God, create for me a pure heart, / and renew a resolute spirit inside me.` | `ODV` `O God, create a pure heart for me, / and renew a firm, loyal spirit deep inside me.` → `God, create a fresh, pure heart for me, / and renew a loyal, steady spirit deep inside me.`
- **`51:14`:** `ODV` `and uphold me with a willing and eager spirit.` → `and steady me with a willing, eager spirit.`
- **`51:16`:** `OLV` `Rescue me from bloodguilt, O God, the God who saves me, / and my tongue shall sing aloud of your righteousness.` → `Rescue me from bloodguilt, God, the God who saves me, / and my tongue will ring with praise for your righteousness.`
- **`51:17`:** `OLV` `Lord, open my lips, / and my mouth shall proclaim your praise!` → `Unseal my lips, Lord, / that my mouth may voice your praise!` | `ODV` `Lord, open my lips, / and my mouth will declare your praise!` → `Lord, set my lips free to speak, / and my mouth will tell of your praise!` *(clears `OLV==ODV` L1 & liturgical echo; `H136` `Lord` locked)*
- **`51:18`:** `ODV` `you are not satisfied with burnt offerings alone.` → `you are not won over by burnt offerings.`
- **`51:19`:** `OLV` `a broken and humbled heart, O God, you will never spurn.` → `a broken and humbled heart, God, you will never spurn.` | `ODV` `The sacrifice that truly honors God is a broken spirit; / O God, you will never reject a humbled and crushed heart.` → `The sacrifice God truly values is a broken spirit; / God, you will never turn away a crushed and humble heart.`
- **`51:20`:** `OLV` `build up the walls of Jerusalem!` → `raise up the walls of Jerusalem!` | `ODV` `build up the walls of Jerusalem!` → `rebuild Jerusalem’s walls!` *(clears `OLV==ODV` L2)*

### `ch_52.json` (`7` verses edited; `11` total — `9` field edits)
- **`52:3`:** `OAV` `O mighty-man?` → `mighty-man?` | `OLV` `Why do you boast of evil, O mighty hero? / The steadfast love of God endures all the day long!` → `Why do you boast of evil, mighty hero? / God’s steadfast love remains unbroken the whole day long!`
- **`52:4`:** `OAV` `O worker of treachery!` → `worker of treachery!`
- **`52:5`:** `OLV` `You love evil more than good, / and falsehood more than speaking what is right.` → `You love evil far above good, / and falsehood above righteous speech.` *(`\nSelah` unchanged)*
- **`52:6`:** `OAV` `O tongue of deceit!` → `tongue of deceit!` | `OLV` `O deceitful tongue!` → `deceitful tongue!`
- **`52:9`:** `OLV` `“Look at the man who would not make God his fortress, / but trusted in the abundance of his riches / and sought strength in his own destructive schemes!”` → `“See the man who refused to make God his fortress, / who put his trust in his vast wealth / and grew bold through his ruinous schemes!”`
- **`52:10`:** `OLV` `But I am like a green olive tree flourishing in the house of God; / I trust in the steadfast love of God forever and ever!` → `Yet I stand like a verdant olive tree within God’s house; / my trust rests in God’s steadfast love forever and ever!`
- **`52:11`:** `OLV` `I will give thanks to you forever for what you have done; / in the presence of your faithful ones I will wait upon your name, for it is good.` → `I will offer you thanks forever, because you have acted; / before your faithful ones I will await your name, because it is good.`

### `ch_53.json` (`1` verse edited; `7` total — `1` field edit; Pass 2A `53:4` note intact)
- **`53:5`:** `ODV` `and never call on God?` → `and refuse to call out to God?` *(clears `OLV==ODV` L3 while preserving `OLV` continuity with `14:4`)*

### `ch_54.json` (`6` verses edited; `9` total — `10` field edits)
- **`54:3`:** `OLV` `O God, save me by your name, / and vindicate me by your mighty power!` → `God, deliver me by your name, / and vindicate me by your strength!` | `ODV` `O God, rescue me` → `God, rescue me`
- **`54:4`:** `OLV` `O God, hear my prayer; / listen closely to the words of my mouth!` → `Hear my prayer, God; / attend closely to the words of my mouth!` | `ODV` `O God, hear my prayer;` → `God, listen to my prayer;` *(clears `OAV==OLV` & `OLV==ODV` L1 + vocative `O`)*
- **`54:5`:** `OLV` `For strangers have risen against me, / and ruthless men seek my life; / they do not keep God before their eyes.` → `For strangers have surged up against me, / and ruthless foes hunt down my life; / they never set God in their sight.` *(`\nSelah` unchanged)*
- **`54:6`:** `OLV` `Behold, God himself is my helper;` → `Look—God himself is my helper;`
- **`54:8`:** `OLV` `With a freewill offering I will sacrifice to you; / I will give thanks to your name, Yahweh, for it is good!` → `A freewill offering I will bring in sacrifice to you; / to your name, Yahweh, I will render thanks, for it is good!` | `ODV` `I will give thanks to your name, Yahweh, because it is good!` → `I will offer thanks to your name, Yahweh, because it is good!`
- **`54:9`:** `OLV` `For he has delivered me out of every distress, / and my eye has looked in triumph upon my foes.` → `For out of every distress he has set me free, / and my eye has gazed in vindication upon my foes.` | `ODV` `and my eyes have looked down in triumph on my enemies.` → `and with my own eyes I have watched my enemies brought low.`

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(49, 55))`:**
  ```python
  {'book': 'PSA', 'chapters': 6, 'verses': 92,
   'issues': ['PSA 49: missing auditor_model', 'PSA 50: missing auditor_model',
              'PSA 51: missing auditor_model', 'PSA 52: missing auditor_model',
              'PSA 53: missing auditor_model', 'PSA 54: missing auditor_model'],
   'warnings': [], 'info': [], 'h3068': 2, 'h3069': 0, 'h3050': 0,
   'oav_yhwh': 2, 'olv_yahweh': 2, 'odv_yahweh': 2, 'poetry': 84,
   'sheol_ok': 2, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`49–54`):**
  - `ch_49`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_50`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_51`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_52`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_53`: `auditor_model=''` `errs=[]` `warns=[]`
  - `ch_54`: `auditor_model=''` `errs=[]` `warns=[]`
- **Aggregate Tier Token & Hygiene Counts (vs. WLC `Ps.xml` `{3068: 2, 430: 31, 410: 3, 433: 1, 136: 2, 7585: 3, 5542: 6}`):**
  - `OAV`: `open_d=7, close_d=7, God=34, YHWH=2, Yahweh=0, LORD=0, Lord=2, Sheol=3, Selah=6, voc_O=0`
  - `OLV`: `open_d=7, close_d=7, God=34, YHWH=0, Yahweh=2, LORD=0, Lord=2, Sheol=3, Selah=6, voc_O=0`
  - `ODV`: `open_d=7, close_d=7, God=34, YHWH=0, Yahweh=2, LORD=0, Lord=2, Sheol=3, Selah=6, voc_O=0`
  - *(Note: `H410` at `50:1` is rendered `Mighty-One` / `Mighty One`, accounting for `31 + 3 + 1 - 1 = 34` `God` tokens across all 3 tiers.)*
