# Pass 2B Literary & Clean-Room Audit Report — Job (`JOB`) 15–18

- **Scope:** `JOB` chapters `15–18` (`94` verses, `688` WLC/OSHB tokens; `3` prose intros + `91` poetic verses)
- **Status:** **PASS — ready for Pass 3** (`auditor_model` intentionally left `""` across `ch_15..18.json`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/glossary_wisdom.json`, `data/ot/JOB/brief_JOB.md`

---

## 1. Automated Gate Summary

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", ch, src, tr)` (`15..18`) | **`([], [])`** for all `4` chapters |
| `verify_wisdom.verify_range("JOB", range(15, 19))` | **`0`** non-auditor issues, **`0`** warnings (`auditor_ok: 0`, `auditor_model == ""`) |
| Prose / Poetry & `\n` Parity | `3` prose (`15:1, 16:1, 18:1`, `0` `\n`) + `91` poetry (`100%` 3-tier `\n` parity) |
| Divine Name & Underworld Locks | `H3068 = 0`, `0` `LORD`; **`17:13` & `17:16` `Sheol`** across all `3` tiers |
| Masoretic *Ketiv/Qere* Apparatus | **`4/4`** (`15:15, 15:22, 15:31, 16:16`) intact |
| Pass 2A Hard Locks Preserved | `15:28` `OAV` `[in] houses no one inhabits`; `17:16` `OAV` `if [when] together upon [the] dust`; `16:18` `2fs` vocative to `Earth`; `15:10` `כַּבִּיר` note |
| Typography & Clean-Room Hygiene | `0` ASCII quotes, `100%` balanced curly quotes, `0` `behold`/`shall`/`vaunts`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language |
| Observed Word-Ratio Window | **`[1.00, 3.71]`** (strictly inside `[0.85, 4.20]`) |

---

## 2. Itemized Surgical Edits (`45` Verses, `47` Tier Fields)

All edits targeted KJV/ESV/NIV/BSB phrasing echoes, archaicisms, and poetic rhythm while keeping `OAV` formally locked and preserving `ODV` vividness.

### Chapter 15 (`15` vv — `15` `OLV`, `1` `ODV`)
| Verse | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `15:2` | `OLV` | `wise person answer with windy knowledge, / and fill his belly with the scorching east wind?` | `wise man answer with wind for knowledge, / and stuff his belly with the east wind?` | De-echoes ESV/NRSV/BSB `windy knowledge` & KJV/ESV `fill his belly with the east wind`; crisp sarcasm |
| `15:4` | `OLV` | `hinder devotion` | `curtail devotion` | Tighter match to `גָּרַע`; de-echoes BSB/NIV |
| `15:7` | `OLV` | `before the hills existed?` | `before the hills rose?` | Tauter poetic cadence |
| `15:8` | `OLV` | `listened in the secret council of God, / and drawn all wisdom exclusively to yourself?` | `listened in God’s intimate council, / and drawn wisdom to yourself alone?` | Trims filler `exclusively`; sharpens `סוֹד` |
| `15:11` | `OLV` | `Are the consolations of God too small for you, / and a word spoken gently to you?` | `Are God’s consolations too meager for you, / or a gentle word spoken to you?` | De-echoes KJV/ESV `consolations of God too small for you` |
| `15:14` | `OLV` | `What is a mortal, that he should be pure, / or one born of woman, that he should be righteous?` | `What is a mere mortal, to prove himself pure, / or one born of woman, to stand in the right?` | De-echoes verbatim BSB/KJV/ESV clause; keeps `born of woman` link to `14:1` |
| `15:15` | `OLV` | `Even in his holy ones he puts no trust, / and the heavens themselves are not pure in his sight;` | `Look: even his holy ones he will not trust, / and the heavens are never clear before his eyes—` | De-echoes ESV/NIV/BSB `puts no trust` & `not pure in his sight`; preserves K/Q `holy ones` |
| `15:15` | `ODV` | `place full trust` | `trust` | Removes softener `full` against `לֹא יַאֲמִין` |
| `15:16` | `OLV` | `one who is loathsome and corrupt, / a man who drinks wrongdoing like water!` | `one detestable and tainted, / a man who drinks down wrongdoing like water!` | De-echoes ESV/NIV/BSB; exact order `נִתְעָב` / `נֶאֱלָח` |
| `15:19` | `OLV` | `given, / and no stranger ever passed among them.` | `granted, / where no outsider crossed among them.` | De-echoes KJV/ESV `land was given, and no stranger passed among them` |
| `15:24` | `OLV` | `poised for battle.` | `poised for the charge.` | Better fits `כִּידוֹר` (*onset/charge*); avoids NIV `ready for battle` |
| `15:25` | `OLV` | `has stretched out his hand against God, / and vaunts himself defiantly` | `lifted his hand against God, / and braced himself defiantly` | Removes archaic `vaunts` and KJV/ESV `stretched out his hand` |
| `15:31` | `OLV` | `trust in emptiness, deceiving himself, / for emptiness will be his only reward.` | `put trust in empty illusions, deceived, / for emptiness will be all he receives in exchange.` | De-echoes verbatim ESV; preserves K/Q `בַּשָּׁיו` & `תְּמוּרָה` |
| `15:33` | `OLV` | `drop his unripe grapes, / and like an olive tree, cast off his blossoms.` | `shake off his unripe grapes, / and like an olive tree, shed his blossoms.` | De-echoes ESV `cast off his blossom` |
| `15:34` | `OLV` | `company of the godless is barren, / and fire devours the tents of bribery.` | `assembly of the godless lies barren, / and fire swallows the tents of bribery.` | De-echoes ESV |
| `15:35` | `OLV` | `They conceive trouble and give birth to evil, / and their womb fashions deceit.` | `They conceive mischief and bear iniquity, / and their belly fashions deceit.` | De-echoes ESV/NIV/BSB; restores `בֶּטֶן` (*belly*) inclusio with `15:2` |

### Chapter 16 (`14` vv — `14` `OLV`, `1` `ODV`)
| Verse | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `16:2` | `OLV` | `many such things as these; / miserable comforters are you all!` | `many words like these before; / comforters of misery, every one of you!` | De-echoes verbatim KJV/ESV/NRSV/BSB `miserable comforters are you all` |
| `16:2` | `ODV` | `what miserable comforters` | `what wretched comforters` | Removes `miserable comforters` echo |
| `16:3` | `OLV` | `Will words of wind never come to an end? / What provokes you to keep answering?` | `Is there no end to words of wind? / What goads you into answering back?` | Tighter bite; vivid `מָרַץ` (*goads*) |
| `16:4` | `OLV` | `just as you do ... string fine words together ... shake my head over you in scorn.` | `the way you do ... stack up words ... wag my head over you.` | Cuts unattested `fine`; de-echoes ESV/NIV/BSB |
| `16:5` | `OLV` | `strengthen you with my mouth, / and the solace of my lips would ease your pain.` | `fortify you with my mouth, / and the comfort of my lips would spare you grief.` | De-echoes ESV `strengthen ... solace of my lips ... pain` |
| `16:6` | `OLV` | `how much of it leaves me?` | `what part of it departs from me?` | De-echoes verbatim ESV |
| `16:8` | `OLV` | `rises up against me and testifies to my face.` | `rises and testifies to my face.` | Tightens duplicate `against me` |
| `16:10` | `OLV` | `People gape ... in scorn ... mass themselves` | `Crowds gape ... in contempt ... close ranks` | De-echoes ESV `mass themselves` |
| `16:11` | `OLV` | `hands me over to the ungodly, / and casts me headlong into the hands of the wicked.` | `surrenders me to the unjust, / and hurls me into the grip of the wicked.` | De-echoes ESV |
| `16:12` | `OLV` | `at ease, and he shook me apart; / he seized me by the nape of the neck and dashed me to pieces; / he set me up as his target.` | `lived at peace, and he rattled me apart; / he gripped the back of my neck and shattered me; / he stood me up for his target.` | De-echoes near-verbatim ESV; preserves Pilpel percussive punch |
| `16:13` | `OLV` | `gall upon the ground.` | `gall to the earth.` | De-echoes ESV/KJV; faithful to `לָאָרֶץ` |
| `16:16` | `OLV` | `is flushed and swollen` | `burns red` | Tighter to `חֳמַרְמְרוּ` (K/Q plural intact) |
| `16:18` | `OLV` | `O earth, do not cover my blood, / and let my outcry find no resting place!` | `Earth, do not hide my blood, / and give my outcry no resting place!` | De-echoes verbatim ESV/BSB; keeps direct `2fs` imperative to `Earth` |
| `16:20` | `OLV` | `My own friends scorn me, / while my eye pours out tears to God,` | `My very friends are my scorners, / while my eye pours tears to God—` | De-echoes ESV; preserves MT plural nominal clause `מְלִיצַי רֵעָי` |
| `16:21` | `OLV` | `plead a man’s case with God, / as a mortal pleads for his friend!` | `argue a man’s cause with God, / as a mortal argues for his companion!` | De-echoes NIV/BSB `pleads for a friend`; sharp forensic `יוֹכַח` |

### Chapter 17 (`9` vv — `9` `OLV`)
| Verse | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `17:3` | `OLV` | `Lay down a pledge ... strike hands as my surety?` | `Set down a pledge ... strike hands for me?` | De-echoes ESV `Lay down a pledge`; leaner rhythm |
| `17:6` | `OLV` | `among the peoples, / and I have become one into whose face people spit.` | `to the peoples, / and a face for them to spit upon.` | Removes repeated `people`; sharper bite |
| `17:8` | `OLV` | `are appalled at this, / and the innocent stir themselves` | `stand stunned at this, / and the innocent rise` | De-echoes ESV |
| `17:9` | `OLV` | `righteous person holds fast to his way, / and the one with clean hands grows stronger and stronger.` | `righteous grips his course, / and the clean of hands gains strength upon strength.` | De-echoes ESV verbatim tail |
| `17:10` | `OLV` | `But as for all of you, come on again—come right ahead! / Yet I will not find a single wise person among you.` | `Come on, then, all of you—try once more! / Still I will find no wise one among you.` | Tighter, sharper Joban tone |
| `17:13` | `OLV` | `If the only home I wait for is Sheol, / if I have spread out my bed in the darkness,` | `If I await Sheol as my house, / and spread my couch in darkness,` | De-echoes NIV `the only home I ... is` & `spread out my bed`; `Sheol` locked |
| `17:14` | `OLV` | `called out to the Pit, “You are my father,” / and to the worm, “My mother and my sister”—` | `greeted the Pit, “My father,” / and called the worm, “My mother, my sister”—` | Tighter domestic irony |
| `17:15` | `OLV` | `where then is my hope? / And as for my hope, who can see any trace of it?` | `then where is this hope of mine? / And my hope—who will lay eyes on it?` | Preserves doubled `תִּקְוָתִי`; tauter cadence |
| `17:16` | `OLV` | `Will it go down to the bars of Sheol? / Will we descend together into the dust?` | `Will my hopes sink to the bars of Sheol, / when together we drop into the dust?` | De-echoes near-verbatim ESV; aligns plural `תֵּרַדְנָה`; `Sheol` locked & `OAV` untouched |

### Chapter 18 (`7` vv — `7` `OLV`)
| Verse | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `18:11` | `OLV` | `Terrors frighten him ... dog his steps` | `Terrors startle him ... hound him` | De-echoes verbatim ESV `Terrors frighten him on every side` |
| `18:12` | `OLV` | `His vigor is wasted by hunger, / and calamity stands ready at his stumbling.` | `His vigor grows hollow with hunger, / and ruin waits poised when he stumbles.` | De-echoes ESV; visceral cadence |
| `18:13` | `OLV` | `Disease eats away` | `Disease gnaws away` | Sharper imagery; preserves `firstborn of death` |
| `18:14` | `OLV` | `torn away from the tent where he trusted, / and marched off` | `wrenched from the tent of his security, / and marched` | De-echoes ESV; preserves `king of terrors` |
| `18:15` | `OLV` | `Nothing that belongs to him remains in his tent; / sulfur is scattered over his homestead.` | `Nothing of his own remains inside his tent; / sulfur is scattered across his homestead.` | Tighter rhythm |
| `18:17` | `OLV` | `His memory perishes from the earth, / ... broad land.` | `Remembrance of him vanishes from the earth, / ... open land.` | De-echoes verbatim KJV/ESV `His memory perishes from the earth` |
| `18:21` | `OLV` | `Surely such are the dwellings of the unrighteous, / and this is the place` | `Surely these are the homes of the unjust— / the place` | De-echoes verbatim ESV |
