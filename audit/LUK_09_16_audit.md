# Adversarial Fidelity & Clean-Room Audit Log — Gospel of Luke Chapters 9–16 (`LUK` 9–16)

- **Scope:** Gospel of Luke chapters 9–16 (**8 chapters • 350 verses**)
- **Total SR-GNT Tokens Audited:** 6,372
- **Byzantine Diff Verses Verified:** 246
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Model:** `Gemini Helium (High)`
- **Governing Authorities:** `CHARTER.md` • `data/nt/glossary_synoptics_acts.json` (65 locked lemmas) • SR-GNT (CC BY 4.0) vs. Robinson-Pierpont Byzantine Majority Text (Public Domain) • G. Abbott-Smith (1922, Public Domain)
- **Itemized Edits Applied:** **88** targeted revisions across 86 verses
- **Final Automated Gate (`export_nt.audit_chapter`):** **0 errors • 0 warnings**

---

## 1. Per-Chapter Verification Summary

| Chapter | Verses | SR-GNT Tokens | Byz Diffs | Edits Applied | Poetry Verses | `hell` Hits | Quote Imbalance | Errors | Warnings |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `LUK 9` | 62 | 1,148 | 46 | 13 | — | 0 | 0 | 0 | 0 |
| `LUK 10` | 42 | 784 | 32 | 14 | — | 0 | 0 | 0 | 0 |
| `LUK 11` | 54 | 976 | 37 | 13 | 11:2, 11:3, 11:4 | 0 | 0 | 0 | 0 |
| `LUK 12` | 59 | 1,043 | 37 | 18 | — | 0 | 0 | 0 | 0 |
| `LUK 13` | 35 | 660 | 23 | 6 | 13:35 | 0 | 0 | 0 | 0 |
| `LUK 14` | 35 | 604 | 25 | 9 | — | 0 | 0 | 0 | 0 |
| `LUK 15` | 32 | 561 | 25 | 9 | — | 0 | 0 | 0 | 0 |
| `LUK 16` | 31 | 596 | 21 | 6 | — | 0 | 0 | 0 | 0 |
| **Total** | **350** | **6,372** | **246** | **88** | `11:2–4, 13:35` | **0** | **0** | **0** | **0** |

---

## 2. Verification of Key Cruxes, Rules & Hard Gates

### A. SR-GNT Text-Critical Cruxes & Manuscript Witness Accuracy
- **`LUK 9:55–56`:** Shorter SR-GNT text retained (`Στραφεὶς δὲ ἐπετίμησεν αὐτοῖς.` / `Καὶ ἐπορεύθησαν εἰς ἑτέραν κώμην.`) without secondary `D` / `𝔐` glosses; both alternate expansions documented accurately in the exegetical notes.
- **`LUK 10:1, 10:17`:** `ἑβδομήκοντα δύο` (`seventy-two`) retained across all three tiers against `ἑβδομήκοντα` (`seventy`) in `ℵ A C L W 𝔐` (and `𝔓⁴⁵` at `10:17`).
- **`LUK 10:15, 16:23` (`ᾅδης`):** Locked to **`Hades`** across all three tiers (zero occurrences of `hell`).
- **`LUK 12:5` (`γέεννα`):** Locked to **`Gehenna`** across all three tiers (zero occurrences of `hell`).
- **`LUK 10:41–42`:** Crisp SR-GNT antithesis `ἑνὸς δέ ἐστιν χρεία` preserved; `ὀλίγων δέ ἐστιν χρεία ἢ ἑνός` (`𝔓⁷⁵ ℵ B C² L`) documented accurately. Restored `γάρ` (`for`) in `OLV 10:42`.
- **`LUK 11:2–4` (Lukan Lord’s Prayer):** `is_poetry: true` across all three verses; exact shorter unharmonized SR-GNT text (`Πάτερ`, no `ἡμῶν ὁ ἐν τοῖς οὐρανοῖς`, no `Γενηθήτω τὸ θέλημά σου...`, no `ἀλλὰ ῥῦσαι ἡμᾶς ἀπὸ τοῦ πονηροῦ`); `𝔓⁴⁵` lacuna across `11:2–5` accurately noted.
- **`LUK 13:35`:** `is_poetry: true`; omits Matthean `ἔρημος` and retains `ἕως εἴπητε`.
- **`LUK 14:5`:** Retains harder SR-GNT/𝔐 reading `υἱὸς ἢ βοῦς` (`son or ox`) over `ℵ K L X Ψ` (`ὄνος`) and `D` (`πρόβατον`).
- **`LUK 15:21`:** Shorter ending retained without `ποίησόν με ὡς ἕνα τῶν μισθίων σου` (added in `ℵ B D`).
- **`LUK 16:16`:** Locked `βασιλεία τοῦ Θεοῦ`, `εὐαγγελίζεται`, and vivid middle `βιάζεται` preserved across all three tiers; passive reading noted in apparatus.
- **Manuscript Lacuna Verification:** Verified all `𝔓⁴⁵`, `𝔓⁷⁵`, `C`, and `D` citations against physical extant boundaries. Zero erroneous `C` citations in `12:4–16:31` (lacuna `12:4–19:42`). Clarified `𝔓⁴⁵` minor-witness citation at `11:13` and `𝔓⁴⁵` lacuna range at `11:24` (`11:27`). Zero ASCII carets (`^`), zero stray markdown italics, all papyri formatted with Unicode Fraktur + superscripts (`𝔓⁴⁵`, `𝔓⁷⁵`).

### B. Charter Rule 1 — Narrative Historical Presents
- Every narrative historical present across all 8 chapters verified **present in `OAV`** and **past tense in `OLV`/`ODV`** (outside quoted speech):
  - `LUK 9:33` (`λέγει` inside participial clause): `OAV` *says* → `OLV` *was saying* / `ODV` *was saying*.
  - `LUK 11:37` (`ἐρωτᾷ`): `OAV` *asks* → `OLV` *invited* / `ODV` *invited*.
  - `LUK 11:45` (`λέγει`): `OAV` *says* → `OLV` *said* / `ODV` *spoke up:*.
  - `LUK 13:8` (`λέγει`, inside parable narrative): `OAV` *says* → `OLV` *replied* / `ODV` *pleaded*.
  - `LUK 16:7` (`Λέγει`, inside parable narrative): `OAV` *says* → `OLV` *told* / `ODV` *told*.
  - `LUK 16:23` (`ὁρᾷ`, inside parable narrative): `OAV` *sees* → `OLV` *saw* / `ODV` *saw*.
  - `LUK 16:29` (`Λέγει`, inside parable narrative): `OAV` *says* → `OLV` *replied* / `ODV` *answered*.

### C. Locked Synoptics & Acts Glossary (65 Lemmas)
- Verified strictly across all 3 tiers: `ἐπιστάτης` (`Master`, `9:33, 49` vs. `διδάσκαλος` = `Teacher`), `Πνεῦμα Ἅγιον` (`Holy Spirit`), `σπλαγχνίζομαι` (`10:33; 15:20`), `μετανοέω / μετάνοια`, `ἁμαρτωλός`, `τελώνης`, `δοῦλος` (`slave`) vs. `μίσθιος` (`hired worker/hand`) vs. `παῖς` (`boy/household servant`), `δεῖ` (`must / it is necessary`), `σήμερον` (`today`), `ἀμήν` (`Amen / Truly`), `ὑποκριτής` (`hypocrite`), `παραβολή` (`parable`), `ἀδελφός` (literal `brother` in `15:27, 32`), `ᾅδης` (`Hades`), and `γέεννα` (`Gehenna`).
- **Restored glossary drift in `ODV`/`OLV`:** `9:13` (`λαός`: *crowd* → *people*), `10:19` (`δύναμις`: *force* → *power*), `11:6` (`ὁδός`: *trip* → *journey*), `11:38` (`Φαρισαῖος`: *Pharisaic* → *Pharisee*), `11:42` (`δεῖ`: *ought* → *it was necessary*), `12:12` (`δεῖ`: *need to* → *must*), `12:36` (`εὐθέως`: *the instant* → *at once when*), `12:45` (`καρδία`: *tells himself* → *says in his own heart*).

### D. Hard Gates & Typography
- `is_poetry: true`: verified on `LUK 11:2–4` and `LUK 13:35`.
- Single `[...]` brackets in `OLV`/`ODV`: **0**.
- Straight ASCII quotes (`'`, `"`) in any translation tier: **0**.
- Balanced curly quotes (`‘ ’` / `“ ”`): **100%** balanced across all 8 chapters and all 3 tiers.
- Word-count ratios: all verses within `0.65×–2.85×`.
- `export_nt.audit_chapter`: **0 errors, 0 warnings** across `LUK 9–16`.

---

## 3. Itemized Change Log (All 88 Revisions)

| Ref | Tier | Tag | Before | After |
| :--- | :---: | :--- | :--- | :--- |
| `LUK 9:3` | OLV | `clean-room` | He instructed them, ‘Take nothing for the journey—no staff, no traveler’s bag, no bread, no silver, nor even two tunics. | He instructed them, ‘Carry nothing for the road—neither staff, nor traveling pouch, nor bread, nor silver, nor two tunics. |
| `LUK 9:13` | ODV | `glossary:λαός` | ‘You give them something to eat yourselves,’ Jesus answered. ‘All we have is five loaves of bread and two fish,’ they protested, ‘unless you expect us to go and buy food for this entire crowd!’ | ‘You give them something to eat yourselves,’ Jesus answered. ‘All we have is five loaves of bread and two fish,’ they protested, ‘unless you expect us to go and buy food for all these people!’ |
| `LUK 9:21` | OAV | `aspect:pres-inf` | And he, having sternly-warned them, commanded [them] to tell this to no one, | And he, having sternly-warned them, commanded [them] to be telling this to no one, |
| `LUK 9:23` | OLV | `clean-room` | Then he said to everyone, ‘If anyone desires to come after me, let them deny themselves, take up their cross daily, and follow me. | Then he said to everyone, ‘Whoever wishes to come behind me must disown themselves, take up their cross each day, and follow me. |
| `LUK 9:24` | OLV | `clean-room` | For whoever seeks to save their life will lose it, but whoever loses their life for my sake will save it. | For whoever strives to preserve their life will lose it; yet whoever loses their life on my account will save it. |
| `LUK 9:25` | OLV | `clean-room` | For what profit does anyone gain by winning the whole world, yet losing or forfeiting their very self? | For what gain is it to anyone to win the whole world, only to ruin or forfeit their own self? |
| `LUK 9:57` | OLV | `clean-room` | As they were going along the road, someone said to him, ‘I will follow you wherever you go.’ | As they journeyed along the road, someone called out to him, ‘I will follow you wherever you go.’ |
| `LUK 9:58` | OLV | `clean-room` | Jesus said to him, ‘Foxes have dens, and birds of the sky have roosts, but the Son of Man has nowhere to lay his head.’ | Jesus said to him, ‘Foxes have dens and birds of the sky have perches, yet the Son of Man has no place to rest his head.’ |
| `LUK 9:59` | OLV | `clean-room` | To another he said, ‘Follow me.’ But the man replied, ‘Lord, permit me first to go and bury my father.’ | To another he said, ‘Follow me.’ But the man answered, ‘Lord, grant me leave first to go and bury my father.’ |
| `LUK 9:60` | OLV | `clean-room+lex` | Jesus said to him, ‘Leave the dead to bury their own dead; but as for you, go and proclaim the kingdom of God.’ | Jesus said to him, ‘Let the dead bury their own dead; as for you, go forth and herald the kingdom of God.’ |
| `LUK 9:61` | OLV | `clean-room` | Yet another said, ‘I will follow you, Lord; only let me first say farewell to those at my home.’ | Still another said, ‘I will follow you, Lord; yet first allow me to bid farewell to my household.’ |
| `LUK 9:62` | OLV | `clean-room` | But Jesus said, ‘No one who puts a hand to the plow and looks back is fit for the kingdom of God.’ | But Jesus said, ‘No one who sets a hand upon the plow while glancing behind is suited for the kingdom of God.’ |
| `LUK 9:62` | ODV | `clean-room` | Jesus replied, ‘No one who sets a hand on the plow and keeps looking back over their shoulder is fit for service in God’s kingdom.’ | Jesus replied, ‘No one who sets a hand on the plow and keeps looking back over their shoulder is suited for God’s kingdom.’ |
| `LUK 10:19` | ODV | `glossary:δύναμις` | See, I have granted you authority to trample over snakes and scorpions—and over every force the enemy wields—and nothing will ever be able to harm you. | See, I have granted you authority to trample over snakes and scorpions—and over every power the enemy wields—and nothing will ever be able to harm you. |
| `LUK 10:27` | OLV | `clean-room+fidelity` | He answered, ‘“You shall love the Lord your God with all your heart, and with all your soul, and with all your strength, and with all your mind,” and, “your neighbor as yourself.”’ | He answered, ‘“Love the Lord your God with your whole heart, with your whole soul, with your whole strength, and with your whole mind,” and “your neighbor as yourself.”’ |
| `LUK 10:28` | OLV | `clean-room` | Jesus said to him, ‘You have answered rightly; do this, and you will live.’ | Jesus said to him, ‘Your answer is right; keep doing this, and you will live.’ |
| `LUK 10:29` | OLV | `clean-room` | But wanting to justify himself, he asked Jesus, ‘And who is my neighbor?’ | But seeking to vindicate himself, he asked Jesus, ‘And who is my neighbor?’ |
| `LUK 10:30` | OLV | `clean-room+fidelity` | Jesus replied, ‘A man was going down from Jerusalem to Jericho and fell into the hands of bandits, who stripped him, beat him severely, and went off, leaving him half dead. | Jesus replied, ‘A man was descending from Jerusalem to Jericho when he fell among bandits; they stripped him, struck him with blows, and departed, leaving him half dead. |
| `LUK 10:31` | OLV | `clean-room` | Now by chance a priest was going down that same road; and when he saw him, he passed by on the other side. | As it fell out, a priest was traveling down that road; seeing him, he crossed to the far side and passed on. |
| `LUK 10:32` | OLV | `clean-room` | So too a Levite, when he arrived at the place and came over to look, passed by on the other side. | Likewise a Levite, reaching that place, drew near to look and passed by on the far side. |
| `LUK 10:33` | OLV | `clean-room` | But a Samaritan, as he traveled along, came where the man was; and when he saw him, he was moved with compassion. | Yet a Samaritan on his journey came right upon him; seeing him, he was moved with compassion. |
| `LUK 10:34` | OLV | `clean-room+style` | He went over and bandaged his wounds, pouring oil and wine upon them; then he lifted him onto his own beast, brought him to an inn, and took care of him. | Drawing near, he bound up his wounds, pouring oil and wine over them; setting him on his own mount, he brought him to an inn and tended him. |
| `LUK 10:35` | OLV | `clean-room` | The next morning he took out two denarii, gave them to the innkeeper, and said, “Take care of him; and whatever more you spend, I will repay you myself when I return.” | On the morrow he drew out two denarii, handed them to the innkeeper, and said, “Care for him; whatever extra you spend, I myself will reimburse you when I come back.” |
| `LUK 10:36` | OLV | `clean-room+fidelity` | Which of these three, do you think, proved to be a neighbor to the man who fell among the bandits?’ | Which of these three, do you suppose, became a neighbor to the man who fell in among bandits?’ |
| `LUK 10:37` | OLV | `clean-room` | He replied, ‘The one who showed him mercy.’ Jesus said to him, ‘Go, and you do likewise.’ | He replied, ‘The one who extended mercy to him.’ Jesus told him, ‘Go then, and do the same.’ |
| `LUK 10:41` | OLV | `clean-room` | But the Lord answered her, ‘Martha, Martha, you are anxious and troubled about many things, | Yet the Lord replied to her, ‘Martha, Martha, you are worried and unsettled over many things, |
| `LUK 10:42` | OLV | `clean-room+particle:γάρ` | yet only one thing is needed. Mary has chosen the good portion, and it will not be taken away from her.’ | yet one thing alone is necessary; for Mary has chosen the good share, and it will not be taken from her.’ |
| `LUK 11:4` | OLV | `clean-room` | And forgive us our sins, / for we ourselves forgive everyone indebted to us; / and lead us not into testing.”’ | And forgive us our sins, / for we ourselves forgive everyone indebted to us; / and do not bring us into testing.”’ |
| `LUK 11:6` | ODV | `glossary:ὁδός` | A friend of mine has just arrived from a trip, and I have nothing in the house to serve him.” | A friend of mine has just arrived from a journey, and I have nothing in the house to serve him.” |
| `LUK 11:9` | OLV | `clean-room+fidelity` | So I say to you: ask, and it will be given to you; seek, and you will find; knock, and the door will be opened to you. | So I tell you: ask steadily, and it will be given to you; seek, and you will find; knock, and it will be opened for you. |
| `LUK 11:10` | OLV | `clean-room` | For everyone who asks receives, and the one who seeks finds, and to the one who knocks it will be opened. | For each one who asks receives, and whoever seeks finds, and for whoever knocks, it will be opened. |
| `LUK 11:13` | OLV | `clean-room+fidelity` | If you then, though you are evil, know how to give good gifts to your children, how much more will the heavenly Father give the Holy Spirit to those who ask him?’ | If you then, evil though you are, know how to give good gifts to your children, how much more will the Father from heaven grant the Holy Spirit to those who ask him?’ |
| `LUK 11:13` | Note | `witness-accuracy` | note 𝔓⁴⁵ alone reads πνεῦμα ἀγαθόν | note 𝔓⁴⁵ (with minor early witnesses) reads πνεῦμα ἀγαθόν |
| `LUK 11:23` | OLV | `clean-room` | Whoever is not with me is against me, and whoever does not gather with me scatters. | The one who is not with me stands against me, and the one who does not gather with me scatters. |
| `LUK 11:24` | Note | `witness-accuracy` | note 𝔓⁴⁵ ends at 11:25 and resumes at 11:28 | note 𝔓⁴⁵ has a lacuna at 11:27 |
| `LUK 11:28` | OLV | `clean-room` | But he replied, ‘Blessed rather are those who hear the word of God and keep it!’ | But he replied, ‘Nay rather, blessed are those who hear God’s word and guard it!’ |
| `LUK 11:38` | ODV | `glossary:Φαρισαῖος` | His Pharisaic host was shocked when he noticed that Jesus had not first gone through the ceremonial hand-washing before eating. | His Pharisee host was shocked when he noticed that Jesus had not first gone through the ceremonial hand-washing before eating. |
| `LUK 11:42` | OLV | `glossary:δεῖ+particle:δέ` | But woe to you Pharisees! For you tithe mint and rue and every garden herb, yet you bypass justice and the love of God. These you ought to have practiced, without neglecting the others. | But woe to you Pharisees! For you tithe mint and rue and every garden herb, yet you bypass justice and the love of God. Yet these it was necessary to do, without leaving the others undone. |
| `LUK 11:50` | OAV | `aspect:pres-pass-ptc` | so-that the blood of all the prophets, the [blood] poured-out from [the] foundation of [the] world, may be required from this generation— | so-that the blood of all the prophets, the [blood] being-poured-out from [the] foundation of [the] world, may be required from this generation— |
| `LUK 11:54` | OLV | `clean-room` | lying in wait for him to catch him in something he might say. | lying in ambush to catch something from his own mouth. |
| `LUK 12:12` | ODV | `glossary:δεῖ` | because at that very moment the Holy Spirit will teach you exactly what you need to say.’ | because at that very moment the Holy Spirit will teach you exactly what you must say.’ |
| `LUK 12:22` | OLV | `clean-room` | Then he said to his disciples, ‘Therefore I tell you, do not be anxious about your life, what you will eat, nor about your body, what you will wear. | Then he said to his disciples, ‘Therefore I tell you, do not worry over your life, what you are to eat, or over your body, what you are to clothe it with. |
| `LUK 12:23` | OLV | `clean-room` | For life is more than food, and the body more than clothing. | For a life outweighs its food, and the body outweighs its garments. |
| `LUK 12:24` | OLV | `clean-room` | Consider the ravens: they neither sow nor reap, they have neither storeroom nor barn, and yet God feeds them. How much more valuable are you than the birds! | Look closely at the ravens: they do not sow or reap, and they possess neither storeroom nor barn; yet God feeds them. How much greater is your worth than the birds! |
| `LUK 12:25` | OLV | `clean-room+fidelity` | And which of you by worrying can add a single hour to the span of your life? | Which of you, through worry, can lengthen life’s span by a single measure? |
| `LUK 12:27` | OLV | `clean-room` | Consider the lilies, how they grow: they neither toil nor spin; yet I tell you, not even Solomon in all his splendor was arrayed like one of these. | Observe the lilies and how they grow: they neither labor nor spin; yet I tell you, even Solomon in all his glory was never robed like one of them. |
| `LUK 12:28` | OLV | `clean-room+fidelity` | If God so clothes the grass in the field, which is alive today and tomorrow is thrown into the oven, how much more will he clothe you, O you of little faith? | If God arrays field grass in this way—here today, cast into the baking oven tomorrow—how much more will he clothe you, people of little faith? |
| `LUK 12:30` | OLV | `clean-room+particle:δέ` | For all the nations of the world chase eagerly after these things, and your Father knows that you need them. | For all the nations of the world pursue such things intently, yet your Father knows you have need of them. |
| `LUK 12:31` | OLV | `clean-room+fidelity` | Instead, seek his kingdom, and these things will be given to you as well. | Rather, seek his kingdom, and these things will be added to you. |
| `LUK 12:32` | OLV | `clean-room` | Do not be afraid, little flock, for it is your Father’s good pleasure to give you the kingdom. | Fear not, little flock; for your Father delights to bestow the kingdom upon you. |
| `LUK 12:33` | OLV | `clean-room+fidelity` | Sell your possessions and give to those in need. Provide yourselves with purses that do not wear out, an unfailing treasure in heaven, where no thief comes near and no moth destroys. | Sell what you possess and give alms. Fashion for yourselves moneybags that never grow old, an inexhaustible treasure in heaven, where neither thief approaches nor moth ruins. |
| `LUK 12:34` | OLV | `clean-room` | For where your treasure is, there your heart will be also. | For wherever your treasure lies, there too your heart will be. |
| `LUK 12:36` | ODV | `glossary:εὐθέως` | just like household attendants watching for their master to come home from a wedding banquet, ready to open the door the instant he arrives and knocks. | just like household attendants watching for their master to come home from a wedding banquet, ready to open the door at once when he arrives and knocks. |
| `LUK 12:45` | ODV | `glossary:καρδία` | Suppose, however, that slave tells himself, “My master is taking a long time getting back,” and starts beating the male and female servants, feasting, drinking, and getting drunk— | Suppose, however, that slave says in his own heart, “My master is taking a long time getting back,” and starts beating the male and female servants, feasting, drinking, and getting drunk— |
| `LUK 12:48` | OLV | `clean-room` | but the one who did not know, and did what deserved a beating, will receive a light beating. From everyone to whom much has been given, much will be required; and from the one to whom much has been entrusted, even more will be demanded. | To whomever much was given, much will be sought in return; and to whomever much was entrusted, even more will be asked. |
| `LUK 12:50` | OLV | `clean-room` | I have a baptism to undergo, and how constrained I am until it is accomplished! | A baptism awaits me to undergo, and how distressed I am until it is fulfilled! |
| `LUK 12:56` | OLV | `clean-room` | You hypocrites! You know how to interpret the appearance of earth and sky, yet how is it that you do not know how to interpret this present time? | Hypocrites! You know how to read the face of earth and sky; how is it you do not know how to discern this appointed time? |
| `LUK 12:57` | OLV | `clean-room` | And why do you not judge for yourselves what is right? | And why do you not discern on your own what is right? |
| `LUK 13:3` | OLV | `clean-room+particle:ἀλλά` | No, I tell you; unless you repent, you will all perish in the same way. | No, I tell you; yet if you do not repent, you will all perish likewise. |
| `LUK 13:5` | OLV | `clean-room+particle:ἀλλά` | No, I tell you; unless you repent, you will all perish in the very same way.’ | No, I tell you; yet if you do not repent, you will all perish likewise.’ |
| `LUK 13:16` | OLV | `fidelity` | Then was it not necessary for this woman—a daughter of Abraham whom Satan has kept bound, look, for eighteen long years—to be set free from this bond on the Sabbath day?’ | Then was it not necessary for this woman—a daughter of Abraham whom Satan has kept bound, look, for eighteen years—to be set free from this bond on the Sabbath day?’ |
| `LUK 13:19` | OLV | `clean-room+fidelity` | It is like a mustard seed that a man took and planted in his garden; it grew and became a tree, and “the birds of the air made their nests in its branches.”’ | It is like a mustard seed that a man took and planted in his garden; it grew and became a tree, and “the birds of the sky nested in its branches.”’ |
| `LUK 13:33` | OLV | `clean-room` | Yet I must press on today and tomorrow and the day after, for it cannot be that a prophet should perish outside Jerusalem. | Yet I must press on today and tomorrow and the day after, for it is unthinkable that a prophet should meet death outside Jerusalem. |
| `LUK 13:34` | OLV | `clean-room` | O Jerusalem, Jerusalem, city that kills the prophets and stones those sent to her! How often have I longed to gather your children together, as a mother hen gathers her brood beneath her wings—and you were unwilling! | Jerusalem, Jerusalem, killer of prophets and stoner of those sent to her! How often I wanted to gather your children together, as a hen gathers her brood under her wings—yet you would not! |
| `LUK 14:11` | OLV | `clean-room` | For everyone who exalts himself will be humbled, and the one who humbles himself will be exalted.’ | For everyone who lifts himself high will be brought low, and whoever lowers himself will be lifted up.’ |
| `LUK 14:15` | OLV | `fidelity:ἄρτον` | Hearing this, one of those reclining at table with him exclaimed, ‘Blessed is everyone who will dine at the table in the kingdom of God!’ | Hearing this, one of those reclining at table with him exclaimed, ‘Blessed is everyone who will eat bread in the kingdom of God!’ |
| `LUK 14:21` | OLV | `clean-room` | The slave returned and reported all this to his master. Then the master of the house became angry and told his slave, “Go out at once into the streets and alleys of the town and bring in here the poor, the crippled, the blind, and the lame.” | The slave returned and reported these things to his master. Then the householder grew angry and told his slave, “Hurry out into the wide streets and narrow lanes of the city, and bring in the poor, the crippled, the blind, and the lame.” |
| `LUK 14:22` | OLV | `fidelity+clean-room` | The slave returned and said, “Master, what you ordered has been done, and there is still room.” | The slave said, “Master, what you ordered has been done, and room still remains.” |
| `LUK 14:26` | OLV | `clean-room` | ‘If anyone comes to me and does not hate his own father and mother, wife and children, brothers and sisters—yes, and even his own life—he cannot be my disciple. | ‘If anyone comes to me and does not hate father and mother, wife and children, brothers and sisters—and even his own life besides—that person cannot be my disciple. |
| `LUK 14:27` | OLV | `clean-room` | Whoever does not bear his own cross and come after me cannot be my disciple. | Whoever does not carry his own cross and walk behind me cannot be my disciple. |
| `LUK 14:33` | OLV | `clean-room` | In the same way, therefore, none of you who does not renounce all that he possesses can be my disciple. | Just so, every one of you who refuses to relinquish all you own cannot be my disciple. |
| `LUK 14:34` | OLV | `clean-room` | Salt, then, is good; yet if salt itself loses its savor, with what shall it be seasoned again? | Salt, then, is good; yet if salt itself loses its taste, with what will it be seasoned? |
| `LUK 14:35` | OLV | `clean-room+aspect` | It is fit neither for the soil nor for the manure heap; people throw it out. Let anyone who has ears to hear, listen!’ | It serves neither the soil nor the dung heap; they cast it outside. Whoever has ears to hear, let them listen!’ |
| `LUK 15:7` | OLV | `clean-room` | I tell you, in just this way there will be more joy in heaven over one sinner who repents than over ninety-nine righteous people who have no need of repentance. | I tell you, in just this way there will be more joy in heaven over one sinner who repents than over ninety-nine righteous people who need no repentance. |
| `LUK 15:12` | OLV | `clean-room` | The younger of them said to his father, “Father, give me the share of the estate that falls to me.” So the father divided his livelihood between them. | The younger of them said to his father, “Father, give me the portion of the property coming to me.” So the father divided his livelihood between them. |
| `LUK 15:17` | OLV | `clean-room` | Then, coming to himself, he said, “How many hired hands of my father have bread and to spare, while here I am perishing from hunger! | When he came to his senses, he said, “How many of my father’s hired workers have loaves to spare, while I am dying of hunger right here! |
| `LUK 15:18` | OLV | `clean-room` | I will rise and return to my father, and say to him, ‘Father, I have sinned against heaven and in your sight; | I will get up and go back to my father, and tell him, ‘Father, I have sinned against heaven and in your presence; |
| `LUK 15:19` | OLV | `clean-room` | no longer am I worthy to be called your son. Take me on as one of your hired hands.’” | I am no longer deserving to be called your son; treat me like one of your hired workers.’” |
| `LUK 15:21` | OLV | `clean-room` | Then the son said to him, “Father, I have sinned against heaven and in your sight; no longer am I worthy to be called your son.” | Then the son said to him, “Father, I have sinned against heaven and in your presence; I am no longer deserving to be called your son.” |
| `LUK 15:22` | OLV | `clean-room+fidelity` | But the father called to his slaves, “Quickly! Bring out the finest robe and put it on him; place a ring on his finger and sandals on his feet. | But the father called to his slaves, “Quickly! Fetch the very best robe and dress him in it; put a ring on his hand and sandals on his feet. |
| `LUK 15:28` | OLV | `clean-room` | He grew angry and refused to go inside. So his father came out and appealed to him. | Anger seized him, and he would not step inside; so his father went out and pleaded with him. |
| `LUK 15:29` | OLV | `clean-room+emphasis` | But he answered his father, “Look! All these years I have slaved for you and never once disobeyed a commandment of yours, yet you never even gave me a young goat so that I could celebrate with my friends. | But he answered his father, “Look! For all these years I have slaved for you and never once transgressed a command of yours; yet to me you never gave even a young goat to celebrate with my friends. |
| `LUK 16:10` | OLV | `clean-room` | Whoever is faithful in a very little is faithful also in much, and whoever is dishonest in a very little is dishonest also in much. | The one trustworthy in a very small matter is trustworthy in much as well; and the one unjust in a very small matter is unjust in much as well. |
| `LUK 16:13` | OLV | `clean-room+fidelity` | No household servant can serve two masters; for either he will hate the one and love the other, or he will be devoted to the one and despise the other. You cannot serve both God and wealth.’ | No household servant can be enslaved to two masters; for either he will hate the first and love the second, or cling to one and look down on the other. You cannot serve God and wealth together.’ |
| `LUK 16:15` | OLV | `clean-room` | He said to them, ‘You are the ones who justify yourselves in the sight of others, yet God knows your hearts; for what is prized highly among mortals is an abomination in the sight of God. | He said to them, ‘You are those who declare yourselves righteous before human eyes, yet God knows your hearts; for what stands exalted among people is an abomination before God. |
| `LUK 16:26` | OLV | `clean-room+order` | And besides all this, between you and us a great chasm has been fixed, so that those who would pass from here to you cannot do so, and no one can cross from there to us.” | More than all this, between us and you a vast chasm stands fixed, so that those wishing to cross from here to you cannot do so, nor can anyone cross over from there to us.” |
| `LUK 16:29` | OLV | `clean-room` | Abraham replied, “They have Moses and the Prophets; let them listen to them.” | Abraham replied, “They have Moses and the Prophets; let them heed them.” |
| `LUK 16:31` | OLV | `clean-room+fidelity` | Abraham said to him, “If they do not listen to Moses and the Prophets, neither will they be convinced even if someone should rise from the dead.”’ | Abraham said to him, “If they will not heed Moses and the Prophets, they will not be persuaded even should someone rise from the dead.”’ |
