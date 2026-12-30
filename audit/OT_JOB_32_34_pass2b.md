# Pass 2B Literary & Clean-Room Audit Report — Job (`JOB`) Chapters 32–34

- **Scope:** `JOB 32:1–34:37` (`92` verses, `740` WLC/OSHB tokens — Elihu’s Opening Prose Intro & Speeches 1–2)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`
- **Translator Model:** `Gemini Neon (XHigh)` | **`auditor_model`:** `""` (left blank for Pass 3)
- **Files Audited:** `translations/ot/JOB/ch_32.json`, `ch_33.json`, `ch_34.json` (checked against `data/ot/JOB/ch_32..34.json` and `ch_12/29/31.json` for style continuity)
- **Pass 2B Edits Applied:** **`62` unique verses / `70` tier edits (`62` `OLV`, `8` `ODV`)** — **`16` vv / `19` edits in `ch_32`, `23` vv / `26` edits in `ch_33`, `23` vv / `25` edits in `ch_34`**

---

## 1. Automated Gate Verification (Post-Edit)

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 32..34, src, tr)` | **`([], [])`** on **all `3` chapters** (`ch_32`, `ch_33`, `ch_34`) |
| `verify_wisdom.verify_range("JOB", range(32, 35))` | `92` vv, `86` poetic, **`0` warnings, `0` non-auditor issues** (only the `3` expected `missing auditor_model` notices for Pass 3) |
| Divine Name & Hard Locks | `H3068=0`, `H3069=0`, `H3050=0`, `0` `LORD`, `H7585=0` |
| Prose / Mixed / Poetry Locks | Prose `32:1–5, 34:1` (`6` vv, `is_poetry: false`, `0` `\n`); Mixed 3-line `32:6` (`is_poetry: true`, `3` lines across all `3` tiers); Poetic `85` vv (`86` total `is_poetry: true`), exact `\n` parity across `OAV`/`OLV`/`ODV` |
| Ketiv/Qere (`3/3` vv, `4` pairs) | `kq_ok: 3/3`, `kq_pairs: 4` (`33:19` `וריב`/`וְרוֹב`, `33:21` `ושפי`/`וְשֻׁפּוּ`, `33:28` double `נפשי`/`נַפְשׁוֹ`, `וחיתי`/`וְחַיָּתוֹ`) — preserved cleanly |
| Quotes & Typography Hygiene | `0` ASCII quotes; `100%` balanced curly quotes (balance `0` at end of every chapter across all `3` tiers; spanning quotes `33:9–11`, `34:5–6`, `34:31–32` intact) |
| Archaicisms / Brackets / Contractions / Meta | `0` `behold`/`shall`/`unto`/`Of a truth`/`Would that`/contractions/`[...]` in `OLV`/`ODV`; `0` doubled words; `0` stray `*`/`_`; `0` internal meta-language |
| Word Ratios (`[0.85, 4.20]`) | `ch_32`: `1.36–3.00` • `ch_33`: `1.22–3.29` • `ch_34`: `1.22–3.29` |
| `auditor_model` Guardrail | **`""` across all `3` chapters** (Pass 3 stamps `auditor_model`, never Pass 2B) |

---

## 2. Pass 2A Fidelity Fixes — Preserved Verbatim (`7/7`)

| Ref | Field | Verified Exact String Present | Status |
|---|---|---|---|
| `JOB 32:9` | `literary` | `It is not the great in years who are wise,\nnor the elders who understand what is right.` | PRESERVED |
| `JOB 33:1` | `exegetical_note` | `(אִיּוֹב, here, v. 31, and 37:14).` | PRESERVED |
| `JOB 33:20` | `exegetical_note` | `καὶ ἡ ψυχὴ αὐτοῦ βρῶσιν ἐπιθυμήσει·` | PRESERVED |
| `JOB 33:25` | `analytical` + `exegetical_note` | `Becomes-fresh his flesh more-than youth;\nhe returns to [the] days of his youthful-vigor.` + `passive perfect` note | PRESERVED |
| `JOB 33:28` | `exegetical_note` | `σῶσον, ‘save’` | PRESERVED |
| `JOB 34:17` | `exegetical_note` | `7 of its 10 Hebrew Bible times in Job (8:2; 15:10; 31:25; 34:17, 24; 36:5 [2×]; the other 3 stand in Isa 16:14; 17:12; 28:2)` | PRESERVED |
| `JOB 34:25` | `exegetical_note` | `Dan 4:34 [EV 4:37]` | PRESERVED |

---

## 3. Itemized Clean-Room & Poetic Cadence Edits

### Chapter 32 (`16` vv / `19` tier edits: `16` `OLV`, `3` `ODV`)

| Ref | Tier | Rationale | Revised Text |
|---|---|---|---|
| `32:1` | `OLV` | De-echo ESV `ceased answering Job, because he was righteous in his own eyes` | `So these three men stopped answering Job, because in his own eyes he stood righteous.` |
| `32:2` | `OLV` | De-echo ESV `because he justified himself rather than God` | `Then Elihu son of Barachel the Buzite, of the clan of Ram, blazed with anger; his anger burned against Job because he declared himself righteous above God.` |
| `32:3` | `OLV` | De-echo NASB `because they had found no answer, and yet had condemned Job` | `His anger burned against Job’s three friends as well, for they had produced no reply, yet still pronounced Job guilty.` |
| `32:4` | `OLV` | De-echo ESV/NASB `waited to speak to Job`; reflect `בִּדְבָרִים` | `Now Elihu had held back his words before Job, because the others were older than he in years.` |
| `32:5` | `OLV` | De-echo ESV opening; retain concrete singular `mouth` (`בְּפִי`) | `When Elihu saw that no answer remained in the mouth of those three men, his anger flared.` |
| `32:6` | `OLV` | De-echo ESV/NASB `young in years, and you are aged; therefore I was ... afraid to declare` | `Then Elihu son of Barachel the Buzite spoke in reply:` / `I am young in days, and you are advanced in age;` / `so I shrank back, afraid to lay my knowledge before you.` |
| `32:7` | `OLV` | De-echo ESV verbatim `Let days speak, and many years teach wisdom` | `I said to myself, “Let days speak first,` / `and let a wealth of years make wisdom known.”` |
| `32:7` | `ODV` | De-echo `teach wisdom` | `I told myself, “Let age speak first,` / `and let long years reveal wisdom.”` |
| `32:8` | `OLV` | De-echo ESV/NIV `it is the spirit in man, the breath of the Almighty, that gives understanding` | `Yet surely a spirit dwells within a mortal—` / `the breath of the Almighty grants them discernment.` |
| `32:8` | `ODV` | De-echo NIV verbatim cadence | `Yet truly, a spirit lives inside every person;` / `it is the Almighty’s breath that opens their minds.` |
| `32:10` | `OLV` | De-echo ESV `Listen to me; let me also declare` | `So I say, “Turn your ear to me;` / `I too will set forth my knowledge.”` |
| `32:11` | `OLV` | De-echo ESV `waited for your words ... while you searched out what to say` | `See, I stood waiting for your words;` / `I bent my ear for your insights,` / `while you hunted for what to say.` |
| `32:15` | `OLV` | Restore concrete Hebraism `הֶעְתִּיקוּ` (`moved away`) | `They stand stunned and answer no more;` / `words have moved away from them.` |
| `32:17` | `OLV` | De-echo ESV `I also will answer with my share; I also will declare` | `I will answer my share as well;` / `I will lay out my knowledge too.` |
| `32:19` | `OLV` | De-echo ESV `like new wineskins it is ready to burst` | `Look, my belly is like wine with no vent;` / `like new skins, it is about to split open.` |
| `32:20` | `OLV` | De-echo ESV/NRSV `I must speak, that I may find relief`; honor `רוּחַ`/`רָוַח` pun | `Let me speak to find breathing room;` / `I will unseal my lips and answer.` |
| `32:20` | `ODV` | De-echo `find relief / open my lips` | `I have to speak just to catch my breath;` / `I will part my lips and reply.` |
| `32:21` | `OLV` | Restore concrete courtroom idiom `נָשָׂא פָנִים` | `Let me never favor a person’s face,` / `nor heap flattering titles on any mortal.` |
| `32:22` | `OLV` | De-echo ESV `For I do not know how to flatter; else my Maker would soon take me away` | `For flattery is not a skill I know;` / `in an instant my Maker would carry me off.` |

### Chapter 33 (`23` vv / `26` tier edits: `23` `OLV`, `3` `ODV`)

| Ref | Tier | Rationale | Revised Text |
|---|---|---|---|
| `33:2` | `OLV` | Fix repeated `mouth ... mouth`; restore `palate` (`חֵךְ`) | `Look now, I have opened my mouth;` / `my tongue speaks from my palate.` |
| `33:3` | `OLV` | De-echo ESV `My words declare the uprightness of my heart...` | `My words carry the uprightness of my heart,` / `and my lips utter pure, clear knowledge.` |
| `33:4` | `OLV` | De-echo ESV/NIV/NASB/CSB verbatim `The Spirit of God has made me, and the breath of the Almighty gives me life` | `It is the Spirit of God who made me;` / `the Almighty’s own breath keeps me alive.` |
| `33:4` | `ODV` | De-echo NIV/NLT cadence | `God’s own Spirit brought me into being,` / `and the Almighty’s breath fills me with life.` |
| `33:5` | `OLV` | De-echo ESV `Answer me if you can ... take your stand`; sharpen forensic `עָרַךְ` | `Reply to me, if you are able;` / `marshal your case before me—stand your ground!` |
| `33:8` | `OLV` | De-echo ESV; reflect iterative yiqtol `אֶשְׁמָע` without repeating `hearing` | `Surely you spoke right into my ears,` / `and the sound of your words I kept hearing:` |
| `33:9` | `OLV` | De-echo ESV `I am pure, without transgression; I am innocent, and there is no iniquity in me` (preserve opening `“`) | `“I am pure, free of transgression;` / `I am clean, with no guilt against me.` |
| `33:10` | `OLV` | De-echo ESV `he counts me as his enemy` | `Yet look—he finds pretexts of hostility;` / `he treats me as an enemy.` |
| `33:12` | `OLV` | De-echo ESV `in this you are not right. I will answer you, for God is greater than man` | `Look, on this point you are not in the right—hear my reply—` / `for God towers higher than any mortal.` |
| `33:13` | `OLV` | Smooth awkward `any of one’s words` while matching `אֱנוֹשׁ` in v. 12b | `Why do you contend against him,` / `saying he answers none of a mortal’s words?` |
| `33:14` | `OLV` | De-echo ESV verbatim `For God speaks in one way, and in two, though man does not perceive it` | `For God speaks through one means, and a second,` / `yet no one catches sight of it.` |
| `33:14` | `ODV` | De-echo NIV/NLT cadence | `In fact, God speaks in one way after another,` / `even when people completely miss what he is saying.` |
| `33:15` | `OLV` | De-echo ESV/NASB `In a dream, in a vision of the night, when deep sleep falls on men` | `In a dream, a night vision,` / `when deep sleep descends upon mortals,` / `in drowsy slumber on their beds,` |
| `33:17` | `OLV` | Match singular `מִגֶּבֶר` (`a mortal`) with tighter cadence | `to turn a person aside from wrongdoing,` / `and shut pride away from a mortal,` |
| `33:18` | `OLV` | De-echo ESV `keep his life from perishing by the sword`; retain `עָבַר בַּשָּׁלַח` nuance | `holding his soul back from the Pit,` / `his life from crossing over by the sword.` |
| `33:22` | `OLV` | De-echo ESV `His soul draws near the pit, and his life to those who bring death` | `His soul draws close to the Pit,` / `and his life nears the agents of death.` |
| `33:23` | `OLV` | De-echo ESV `If there be for him an angel, a mediator ... to declare to man what is right for him` | `Yet if an angel stands for him as mediator,` / `one chosen out of a thousand,` / `to tell that mortal what is right,` |
| `33:24` | `OLV` | De-echo ESV opening; keep `1cs` `I have found a ransom!` | `and grants him favor, declaring,` / `“Release him from going down to the Pit;` / `I have found a ransom!”` |
| `33:25` | `OLV` | De-echo ESV `return to the days of his youthful vigor` (`OAV` + `note` untouched!) | `Then his flesh grows fresher than youth itself;` / `he is restored to the days of his young strength.` |
| `33:26` | `OLV` | De-echo ESV `he sees his face with a shout of joy, and he restores to man his righteousness` | `He entreats God, who welcomes him in favor;` / `he sees his face amid joyful shouting,` / `and God restores that mortal’s righteous standing.` |
| `33:27` | `OLV` | De-echo ESV `He sings before men and says: ‘I sinned and perverted what was right’` | `He sings out before the people and declares,` / `“I sinned and twisted what was straight,` / `yet it was not repaid to me in full measure.”` |
| `33:29` | `OLV` | De-echo ESV `Behold, God does all these things, twice, three times, with a man` | `See, God works all of this,` / `twice over, even three times, for a mortal,` |
| `33:30` | `OLV` | De-echo ESV `to bring back his soul from the pit, that he may be lighted with the light of life` | `to turn his soul back from the Pit,` / `so he may glow in the light of the living.` |
| `33:30` | `ODV` | De-echo NIV `that the light of life may shine on him` | `to pull his soul back from the edge of the Pit,` / `so that he may be filled with the light of the living.` |
| `33:31` | `OLV` | De-echo ESV verbatim `Pay attention, O Job, listen to me; be silent, and I will speak` | `Take heed, Job, and hear me out;` / `stay quiet, for now I will speak.` |
| `33:33` | `OLV` | De-echo ESV verbatim `If not, listen to me; be silent, and I will teach you wisdom` | `If not, then hear what I say;` / `hold your peace, and I will instruct you in wisdom.` |

### Chapter 34 (`23` vv / `25` tier edits: `23` `OLV`, `2` `ODV`)

| Ref | Tier | Rationale | Revised Text |
|---|---|---|---|
| `34:2` | `OLV` | De-echo ESV verbatim `Hear my words, you wise men, and give ear to me, you who know` | `Listen to my words, you sages,` / `and bend your ears to me, you who know;` |
| `34:3` | `OLV` | De-echo ESV verbatim `for the ear tests words as the palate tastes food` (distinct from `JOB 12:11`) | `for the ear weighs words` / `just as the palate savors what it eats.` |
| `34:4` | `OLV` | Restore `נִבְחֲרָה` (`choose`) + `נֵדְעָה` (`discern`) cleanly | `Let us choose together what is just;` / `let us discern among ourselves what is good.` |
| `34:5` | `OLV` | De-echo ESV `For Job has said, ‘I am in the right, and God has taken away my right` (preserve opening `“`) | `For Job has claimed, “My cause is righteous,` / `yet God has stripped away my justice;` |
| `34:7` | `OLV` | De-echo ESV verbatim `What man is like Job, who drinks up scoffing like water` | `Is there any man like Job,` / `who drinks derision down like water,` |
| `34:8` | `OLV` | De-echo ESV `travels in company with evildoers and walks with wicked men` | `who joins the company of workers of iniquity,` / `and walks arm in arm with wicked men?` |
| `34:9` | `OLV` | De-echo ESV `It profits a man nothing that he should take delight in God` | `For he has declared, “A person gains nothing` / `by seeking delight with God.”` |
| `34:10` | `OLV` | De-echo ESV/NASB `far be it from God that he should do wickedness`; sharper `חָלִלָה` syntax | `So hear me out, you men of understanding:` / `far from God be wickedness,` / `far from the Almighty be injustice!` |
| `34:10` | `ODV` | De-echo `far be it from God` idiom; avoid split infinitive | `Therefore, listen to me, you people of insight:` / `it is unthinkable for God to do anything wicked,` / `or for the Almighty ever to act unjustly!` |
| `34:11` | `OLV` | De-echo ESV; sharpen concrete `מָצָא` idiom | `For he pays each mortal what his deeds earn,` / `and makes a person’s own path catch up with him.` |
| `34:12` | `OLV` | Remove **archaic `Of a truth`** + de-echo KJV/ESV/NASB verbatim | `In truth, God never acts wickedly;` / `the Almighty never bends justice.` |
| `34:13` | `OLV` | De-echo ESV `Who gave him charge over the earth` | `Who entrusted the earth into his hands?` / `Who laid the whole world upon his shoulders?` |
| `34:16` | `OLV` | De-echo NASB verbatim `If you have understanding, hear this; listen to the sound of my words` | `If you possess understanding, listen to this;` / `bend your ear to what I speak.` |
| `34:19` | `OLV` | De-echo ESV; preserve concrete `נָשָׂא פְנֵי` imagery | `how much less to the One who favors no prince’s face,` / `who sets the wealthy no higher than the poor,` / `for all of them were made by his hands?` |
| `34:20` | `OLV` | De-echo ESV `In a moment they die; at midnight the people are shaken and pass away` | `In an instant they die; in the heart of night` / `a nation convulses and slips away,` / `and the mighty are dislodged with no human hand.` |
| `34:21` | `OLV` | De-echo ESV/NASB `For his eyes are on the ways of a man, and he sees all his steps` | `For his eyes track every mortal’s road,` / `and not a single step escapes his sight.` |
| `34:22` | `OLV` | De-echo ESV `where evildoers may hide themselves` | `There is no darkness and no deep gloom` / `where workers of iniquity may slip from view.` |
| `34:24` | `OLV` | De-echo ESV verbatim `He shatters the mighty without investigation and sets others in their place` (keep `כַּבִּיר` = `mighty`) | `He shatters mighty rulers without inquiry,` / `and installs others where they stood.` |
| `34:25` | `OLV` | De-echo ESV `he overturns them in the night, and they are crushed` (`note` untouched!) | `Because he recognizes all their works,` / `he topples them by night until they lie crushed.` |
| `34:31` | `OLV` | De-echo ESV `I have borne punishment; I will not offend any more` (preserve opening `“`) | `Has anyone ever told God,` / `“I have accepted my discipline; I will do wrong no more;` |
| `34:32` | `OLV` | De-echo ESV verbatim `teach me what I do not see; if I have done iniquity, I will do it no more` + eliminate `no more` echo | `instruct me in what I fail to see;` / `if I have acted unjustly, I will never repeat it”?` |
| `34:35` | `OLV` | De-echo ESV `Job speaks without knowledge; his words are without insight` | `“Job speaks empty of knowledge;` / `his words show no discernment.”` |
| `34:36` | `OLV` | Remove **archaic `Would that`** + de-echo ESV `Would that Job were tried to the end` | `If only Job were tested to the very end,` / `for answering like men of iniquity!` |
| `34:36` | `ODV` | De-archaize `Oh, that Job might` for crisp contemporary voice | `I wish Job would be tested all the way to the limit,` / `for giving replies like wicked people!` |
| `34:37` | `OLV` | De-echo ESV `adds rebellion to his sin; he claps his hands among us and multiplies his words against God` | `For he piles rebellion upon his sin;` / `right in our midst he claps his hands,` / `and pours out word after word against God.` |

---

## 4. Pass 3 Handoff Notes

- All `3` chapters pass `export_bible.audit_ot_chapter` cleanly (`([], [])`) and `verify_wisdom.verify_range` with **`0` warnings and `0` non-auditor issues**.
- All `7` Pass 2A fidelity edits remain intact verbatim.
- **`auditor_model` remains `""`** in `ch_32.json`, `ch_33.json`, and `ch_34.json` — ready for Pass 3 Blind Back-Translation audit and final stamping.
