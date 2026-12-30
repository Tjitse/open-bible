# Pass 2 Adversarial Fidelity & Clean-Room Audit — Gospel of Matthew 20–28 (`MAT` 20–28)

- **Scope:** 9 chapters • 423 verses (20: 34, 21: 46, 22: 46, 23: 39, 24: 51, 25: 46, 26: 75, 27: 66, 28: 20)
- **Draft Source:** `translations/nt/MAT/drafts/ch_20.json`–`ch_28.json` (`Gemini Neon (XHigh)`)
- **Finalized Output:** `translations/nt/MAT/ch_20.json`–`ch_28.json` (`"auditor_model": "Gemini Helium (High)"`)
- **Greek Base:** `data/nt/MAT/ch_20.json`–`ch_28.json` (SR-GNT CC BY 4.0 + RP Byzantine Majority Text)
- **Locked Glossary:** `data/nt/glossary_synoptics_acts.json` (65 locked Synoptics & Acts lemmas)
- **Charter:** `CHARTER.md`
- **Total Itemized Edits Applied:** **64**

---

## Executive Verification Summary

| Gate | Status | Result |
|---|---|---|
| `export_nt.audit_chapter` (ch. 20–28) | PASS | **0 errors, 0 warnings** |
| Verse count parity | PASS | 423 / 423 verses |
| `byzantine_only: true` (`MAT 23:14`) | PASS | Exact RP text wrapped in `[[ ... ]]` in all 3 tiers; RP vs. TR versification offset documented |
| Word-ratio bounds (`0.65x–2.85x`) | PASS | 1,269 / 1,269 tier strings within bounds (vs. RP Byzantine count for 23:14) |
| Single square brackets `[...]` in OLV/ODV | PASS | 0 violations |
| Straight ASCII quotes (`'`, `"`) | PASS | 0 violations |
| Balanced curly quotes (`“ ”`, `‘ ’`) | PASS | 100% balanced across all 9 chapters and 3 tiers |
| Stray markdown italics / ASCII carets / non-superscript papyri | PASS | 0 violations |
| Manuscript lacuna accuracy (`A`, `C`, `D`, `L`, `Z`, `𝔓⁴⁵`, `𝔓³⁷`, `𝔓⁷⁰`, `𝔓⁷⁷`, `𝔓⁸³`, `𝔓¹⁰⁴`) | PASS | **17 lacuna mis-citations caught & corrected** (0 remaining) |
| `is_poetry: true` | PASS | Exact set: `21:5`, `21:42`, `22:44`, `23:39` |
| `γέεννα` = `Gehenna` (zero `hell`) | PASS | Verified at `23:15`, `23:33` across all 3 tiers (0 `hell` hits) |
| `ἱερόν` vs. `ναός` distinction | PASS | `ἱερόν` (`21:12–15, 23; 24:1; 26:55`) vs. `ναός` (`23:16–17, 21, 35; 26:61; 27:5, 40, 51`) rigidly distinct |
| `RULE 1` Narrative Historical Presents | PASS | All 48 candidate 3S/3P present-indicative narrative verbs audited; kept present in OAV and past in OLV outside quoted speech |
| `ἀδελφοί` congregational plural (`23:8; 25:40; 28:10`) | PASS | `brothers` (OAV) / `brothers and sisters` (OLV & ODV) |
| `βασιλεία τοῦ Θεοῦ` (`21:31, 43`) vs. `τῶν οὐρανῶν` | PASS | Verified intact across all 3 tiers |
| `MAT 21:28–32` SR-GNT sequence | PASS | Verified (`first` does the will; `tax collectors and prostitutes`) |
| `MAT 22:44` (`ὑποκάτω`), `24:36` (`οὐδὲ ὁ Υἱός`), `26:28` (no `καινῆς`), `27:46` (`Ἐλωί`), `27:49` (no spear-thrust), `28:18–20` (`οὖν`, no `Ἀμήν`) | PASS | Verified intact across all 3 tiers |
| `auditor_model` metadata | PASS | `"Gemini Helium (High)"` present in all 9 JSON files |

---

## 1. Manuscript Witness Lacuna Corrections (17 edits)

All witness citations inside `exegetical_note` across chapters 20–28 were audited programmatically against INTF/NA28 extant extents:
- **Codex `A` (02):** lacunose `1:1–25:6` (0 errors found in drafts; clean).
- **Codex `D` (05):** lacunose `27:2–12` (0 errors found in drafts; `27:2` already noted lacuna).
- **Codex `C` (04):** lacunose `22:21–23:17; 24:10–45; 25:30–26:22; 27:11–46; 28:15–20` (**9 errors fixed**).
- **Codex `L` (019):** lacunose `28:17–20` (**1 error fixed**).
- **Codex `Z` (035):** extant only `20:7–21:8; 21:23–30; 22:16–25; 22:37–23:3; 23:15–23; 24:15–25; 25:1–11; 26:21–29; 26:62–71` (**7 errors fixed**).
- **Papyri (`𝔓⁴⁵`, `𝔓³⁷`, `𝔓⁷⁰`, `𝔓⁷⁷`, `𝔓⁸³`, `𝔓¹⁰⁴`):** verified 100% accurate and Unicode superscript formatted.

| Ref | Before | After | Reason |
|---|---|---|---|
| MAT 20:2 | `(ℵ B L Z)` | `(ℵ B L)` | Codex Z lacunose in 20:1–6 |
| MAT 21:22 | `(ℵ B D L Z)` | `(ℵ B D L)` | Codex Z lacunose in 21:9–22 |
| MAT 21:32 | `(ℵ B C L Z)` | `(ℵ B C L)` | Codex Z lacunose in 21:31–22:15 |
| MAT 21:38 | `(‘gain possession of’, ℵ B D L Z)` | `(‘gain possession of’, ℵ B D L)` | Codex Z lacunose in 21:31–22:15 |
| MAT 21:44 | `(ℵ B C L W Z Θ f¹ f¹³ 𝔐)` | `(ℵ B C L W Θ f¹ f¹³ 𝔐)` | Codex Z lacunose in 21:31–22:15 |
| MAT 23:13 | `(ℵ B D L Z Θ f¹ 33)` | `(ℵ B D L Θ f¹ 33)` | Codex Z lacunose in 23:4–14 |
| MAT 23:14 | `(absent from SR-GNT ... ℵ B D L Z Θ ...; note papyrus 𝔓⁷⁷ is lacunose here, extant only for 23:30–39)` | `(absent from SR-GNT ... ℵ B D L Θ ...; note papyrus 𝔓⁷⁷ is extant only for 23:30–39 and Codex Z is lacunose in 23:4–14)` | Codex Z lacunose in 23:4–14 |
| MAT 23:17 | `(‘that sanctifies’, C L W Θ)` | `(‘that sanctifies’, L W Θ)` | Codex C lacunose in 22:21–23:17 |
| MAT 26:8 | `(A C W Θ 𝔐)` | `(A W Θ 𝔐)` | Codex C lacunose in 25:30–26:22 |
| MAT 26:9 | `(A C W Θ 𝔐)` | `(A W Θ 𝔐)` | Codex C lacunose in 25:30–26:22 |
| MAT 26:10 | `(A C W 𝔐)` | `(A W 𝔐)` | Codex C lacunose in 25:30–26:22 |
| MAT 26:17 | `(A C W 𝔐)` | `(A W 𝔐)` | Codex C lacunose in 25:30–26:22 |
| MAT 26:22 | `(‘each single one of them’, ℵ B C L)` | `(‘each single one of them’, ℵ B L)` | Codex C lacunose in 25:30–26:22 |
| MAT 27:11 | `(A C W 𝔐)` | `(A W 𝔐)` | Codex C lacunose in 27:11–46 |
| MAT 28:15 | `(A C L W 𝔐)` | `(A L W 𝔐)` | Codex C lacunose in 28:15–20 |
| MAT 28:19 | `supported by ℵ A B D L)` | `supported by ℵ A B D; note L is lacunose in 28:17–20)` | Codex L lacunose in 28:17–20 |
| MAT 28:20 | `(A² C W 𝔐)` | `(A² W 𝔐)` | Codex C lacunose in 28:15–20 |

---

## 2. Greek Fidelity, Particles & Awkward Phrasing (7 edits)

| Ref | Tier | Before | After | Reason |
|---|---|---|---|---|
| MAT 21:35 | OAV | `beat one, and killed another,` | `beat one indeed, and killed another,` | Restore correlative particle `μέν` (`ὃν μὲν ... ὃν δέ`) |
| MAT 22:39 | OAV | `And [a] second [is] like it:` | `[A] second [is] like it:` | Remove ungrounded `And` (`Δευτέρα ὁμοία αὐτῇ` has no `καί`) |
| MAT 25:15 | OAV | `And to one he gave five talents,` | `And to one indeed he gave five talents,` | Restore correlative particle `μέν` (`ᾧ μὲν ... ᾧ δέ`) |
| MAT 25:33 | OAV | `And he will set the sheep on his right,` | `And he will set the sheep indeed on his right,` | Restore correlative particle `μέν` (`τὰ μὲν ... τὰ δέ`) |
| MAT 26:64 | OAV | `Moreover I say to you,` | `Nevertheless I say to you,` | Preserve adversative turn of Greek `Πλὴν` |
| MAT 27:9 | OLV | `the price of the one on whom a price had been set by some of the people of Israel,` | `the price of the one valued by sons of Israel,` | Tighter fidelity to `ὃν ἐτιμήσαντο ἀπὸ υἱῶν Ἰσραήλ`; removes ESV phrasing echo |
| MAT 27:23 | OAV | `‘Why, what evil did he do?’` | `‘Why—for what evil did he do?’` | Restore dropped explanatory particle `γάρ` |

*(Plus `MAT 22:39` OLV and `MAT 23:27` OLV counted below under Clean-Room rewrites.)*

---

## 3. Locked Glossary Enforcement (4 edits)

| Ref | Tier | Before | After | Locked Lemma |
|---|---|---|---|---|
| MAT 21:43 | OLV | `and given to a people producing its fruits.` | `and handed over to a nation that bears its fruits.` | `ἔθνος` (`nation`) vs. `λαός` (`people`) polarity |
| MAT 21:43 | ODV | `and entrusted to a people who actually produce its harvest.` | `and entrusted to a nation that actually produces its harvest.` | `ἔθνος` (`nation`) vs. `λαός` (`people`) polarity |
| MAT 24:32 | OLV | `Now learn this lesson from the fig tree:` | `Now learn the parable from the fig tree:` | `παραβολή` locked as `parable` |
| MAT 24:32 | ODV | `Now learn this clear lesson from the fig tree:` | `Now learn from the parable of the fig tree:` | `παραβολή` alignment |

---

## 4. Clean-Room Originality Rewrites — ESV/NIV/NRSV/KJV Echoes Eliminated (36 edits)

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| MAT 20:16 | OLV | `So the last will be first, and the first will be last.’` | `Thus the last will become first, and the first will become last.’` | Break verbatim ESV/NIV/NRSV echo; honor `Οὕτως` |
| MAT 20:26 | OLV | `It shall not be so among you. Instead, whoever wants to become great among you must be your servant,` | `It must not be that way among you. Rather, whoever longs to become great among you shall be your servant,` | Break verbatim ESV/NRSV echo |
| MAT 20:27 | OLV | `and whoever wants to be first among you must be your slave—` | `and whoever longs to be first among you shall be your slave—` | Harmonize with v. 26; break ESV/NRSV echo |
| MAT 20:28 | OLV | `just as the Son of Man came not to be served, but to serve, and to give his life as a ransom for many.’` | `just as the Son of Man did not come to be waited on, but to serve, and to offer his life as a ransom in place of many.’` | Break verbatim ESV echo; sharpen substitutionary `ἀντί` |
| MAT 21:9 | OLV | `“Blessed is he who comes in the name of the Lord!”` | `“Blessed is the one who comes in the name of the Lord!”` | Harmonize `ὁ ἐρχόμενος` with 23:39; break traditional echo |
| MAT 21:16 | OLV | `“Out of the mouth of infants and nursing babies you have prepared praise”?’` | `“From the mouths of infants and nursing children you prepared praise”?’` | Honor aorist `κατηρτίσω`; break verbatim ESV/NRSV echo |
| MAT 21:42 | OLV | `“The stone that the builders rejected— / this very stone has become the cornerstone; / this was the Lord’s doing, / and it is marvelous in our eyes”?` | `“A stone the builders rejected— / this one became the chief cornerstone; / from the Lord this came to be, / and it is wondrous in our eyes”?` | Break near-verbatim ESV/KJV/NRSV Ps 118:22–23 echo; honor aorists |
| MAT 22:14 | OLV | `For many are called, yet few are chosen.’` | `For many receive the call, yet few are chosen.’` | Break verbatim KJV/ESV/NRSV echo |
| MAT 22:21 | OLV | `‘Give back therefore to Caesar the things that are Caesar’s, and to God the things that are God’s.’` | `‘Pay back therefore Caesar’s due to Caesar, and God’s due to God.’` | Break near-verbatim ESV/NRSV echo; sharper `ἀπόδοτε` |
| MAT 22:37 | OLV | `“You shall love the Lord your God with all your heart, and with all your soul, and with all your mind.”` | `“You shall love the Lord your God with your whole heart, and with your whole soul, and with your whole mind.”` | Break verbatim ESV/NRSV/KJV echo; closer to `ἐν ὅλῃ` |
| MAT 22:38 | OLV | `This is the great and first commandment.` | `This is the great and foremost commandment.` | Break verbatim ESV echo |
| MAT 22:39 | OLV | `And a second is like it:` | `A second resembles it:` | Remove ungrounded `And` and break verbatim ESV echo |
| MAT 22:40 | OLV | `On these two commandments hang all the Law and the Prophets.’` | `Upon these two commandments the whole Law and the Prophets hang.’` | Break verbatim ESV/NRSV echo; matches Greek word order |
| MAT 23:12 | OLV | `Whoever exalts himself will be humbled, and whoever humbles himself will be exalted.` | `Whoever raises himself up will be brought low, and whoever lowers himself will be raised up.` | Break verbatim ESV/NRSV echo |
| MAT 23:27 | OLV | `which outward look handsome, yet inside are full of the bones of the dead and every kind of uncleanness.` | `which look attractive on the outside, yet inside are filled with dead bones and every uncleanness.` | Fix awkward `outward` adverb and refresh cadence |
| MAT 23:37 | OLV | `O Jerusalem, Jerusalem, the city that kills the prophets and stones those who are sent to her! How often have I longed to gather your children together as a hen gathers her brood under her wings, and you were unwilling!` | `Jerusalem, Jerusalem, who kills the prophets and stones those sent to her! How many times I desired to gather your children together, the way a hen gathers her chicks under her wings—and you refused!` | Break near-verbatim ESV/NRSV echo; honor aorists |
| MAT 23:38 | OLV | `Behold, your house is left to you desolate!` | `Behold, your house stands left desolate to you!` | Break verbatim ESV/NRSV echo |
| MAT 23:39 | OLV | `For I tell you, you will not see me again from now on until you say, / “Blessed is he who comes / in the name of the Lord!”’` | `For I tell you, from now on you will by no means see me until you say, / “Blessed is the one who comes / in the name of the Lord!”’` | Honor `οὐ μή`, harmonize with 21:9, break ESV echo |
| MAT 24:14 | OLV | `And this gospel of the kingdom will be proclaimed throughout the whole inhabited world as a testimony to all the nations, and then the end will come.` | `And this gospel of the kingdom shall be heralded throughout the entire inhabited earth as a witness to all the nations, and then the end will arrive.` | Break near-verbatim ESV/NRSV echo |
| MAT 24:35 | OLV | `Heaven and earth will pass away, yet my words will never pass away.` | `Heaven and earth will pass away, yet my words will by no means pass away.` | Break verbatim ESV/NIV/NRSV echo; capture `οὐ μή` |
| MAT 24:36 | OLV | `Yet concerning that day and hour no one knows—neither the angels of heaven nor the Son—but only the Father.` | `As for that day and hour, no one knows—neither the angels of heaven nor the Son—except the Father alone.` | Break near-verbatim ESV echo; reflect `μόνος` |
| MAT 25:21 | OLV | `“Well done, good and faithful slave! You have been faithful over a little; I will set you in charge of much. Enter into the joy of your master.”` | `“Well done, good and trustworthy slave! Over a little you proved faithful; over much I will appoint you. Come into the joy of your master.”` | Break near-verbatim ESV echo; mirror Greek fronting |
| MAT 25:23 | OLV | `“Well done, good and faithful slave! You have been faithful over a little; I will set you in charge of much. Enter into the joy of your master.”` | `“Well done, good and trustworthy slave! Over a little you proved faithful; over much I will appoint you. Come into the joy of your master.”` | Keep verbatim refrain synced with 25:21 |
| MAT 25:34 | OLV | `“Come, you who are blessed by my Father; inherit the kingdom prepared for you from the foundation of the world.` | `“Come, blessed ones of my Father; take your inheritance—the kingdom prepared for you since the world’s foundation.` | Break verbatim ESV/NRSV echo |
| MAT 25:35 | OLV | `For I was hungry and you gave me food to eat, I was thirsty and you gave me something to drink, I was a stranger and you welcomed me in,` | `For when I hungered, you gave me food; when I thirsted, you gave me drink; when I was a stranger, you welcomed me in;` | Break near-verbatim ESV/NIV echo |
| MAT 25:36 | OLV | `I was naked and you clothed me, I was sick and you cared for me, I was in prison and you came to visit me.”` | `when naked, you clothed me; when sick, you looked after me; when in prison, you came to me.”` | Break near-verbatim ESV/NIV echo; match v. 35 rhythm |
| MAT 25:46 | OLV | `And these will go away into eternal punishment, but the righteous into eternal life.’` | `And these will depart into eternal punishment, yet the righteous into eternal life.’` | Break verbatim ESV/NRSV echo |
| MAT 26:26 | OLV | `Jesus took bread, and after blessing it he broke it, gave it to the disciples, and said, ‘Take, eat; this is my body.’` | `Jesus took a loaf of bread, spoke a blessing, broke it, and handed it to the disciples, saying, ‘Take and eat; this is my body.’` | Break verbatim ESV/NRSV echo |
| MAT 26:28 | OLV | `for this is my blood of the covenant, which is poured out for many for the forgiveness of sins.` | `for this is my blood of the covenant, poured out on behalf of many for the forgiveness of sins.` | Break verbatim ESV/NRSV echo; sharpen `περὶ πολλῶν` |
| MAT 26:39 | OLV | `Going a little farther, he fell facedown on the ground and prayed, ‘My Father, if it is possible, let this cup pass from me; yet not as I will, but as you will.’` | `Advancing a little farther, he fell upon his face and prayed, ‘My Father, if it is possible, may this cup pass away from me; nevertheless, not as I will, but as you will.’` | Break verbatim ESV/NRSV echo; honor `Πλὴν` |
| MAT 26:41 | OLV | `Stay awake and pray, so that you may not enter into temptation. The spirit indeed is willing, but the flesh is weak.’` | `Keep watch and pray, lest you step into temptation. The spirit is eager indeed, yet the flesh is frail.’` | Break verbatim ESV/NRSV/KJV echo |
| MAT 26:52 | OLV | `‘Put your sword back into its sheath, for all who take up the sword will perish by the sword.` | `‘Return your sword to its place, for everyone who seizes a sword will perish by a sword.` | Break verbatim ESV/NRSV echo; literal `τόπον` & anarthrous `μάχαιραν` |
| MAT 27:24 | OLV | `declaring, ‘I am innocent of the blood of this righteous man; see to it yourselves.’` | `declaring, ‘I stand guiltless of this righteous man’s blood; see to it yourselves.’` | Break near-verbatim ESV/NRSV echo |
| MAT 27:46 | OLV | `‘My God, my God, why have you forsaken me?’` | `‘My God, my God, why did you forsake me?’` | Honor aorist `ἐγκατέλιπες`; break verbatim ESV/KJV/NRSV echo |
| MAT 27:51 | OLV | `the curtain of the sanctuary was torn in two from top to bottom;` | `the curtain of the sanctuary was split from top to bottom into two;` | Break verbatim ESV/NRSV echo; mirror SR-GNT word order |
| MAT 27:54 | OLV | `When the centurion and those with him who were keeping watch over Jesus saw the earthquake and all that had taken place, they were filled with awe and said, ‘Truly this man was the Son of God!’` | `When the centurion and those keeping watch over Jesus with him beheld the earthquake and what had happened, they were greatly afraid and said, ‘Truly this one was the Son of God!’` | Break verbatim ESV/NRSV echo; honor `ἐφοβήθησαν σφόδρα` |

---

## 5. Final Sign-Off

All 9 chapters (`json/nt/MAT/ch_20.json` through `ch_28.json`, 423 verses) passed every structural, textual-critical, grammatical, glossary, formatting, and clean-room hard gate with **0 errors and 0 warnings**.
