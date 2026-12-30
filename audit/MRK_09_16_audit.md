# Pass 2 Adversarial Fidelity & Clean-Room Audit — Gospel of Mark (Chapters 9–16)

- **Scope:** `MRK` 9–16 (8 chapters, 355 verses, 16 `byzantine_only` verses)
- **Draft Translator:** `Gemini Neon (XHigh)` (`translations/nt/MRK/drafts/ch_09.json`–`ch_16.json`)
- **Pass 2 Auditor:** `Gemini Helium (High)`
- **Finalized Outputs:** `translations/nt/MRK/ch_09.json`–`ch_16.json`
- **Base Sources Audited Against:** `data/nt/MRK/ch_09.json`–`ch_16.json` (SR-GNT CC BY 4.0 + Robinson-Pierpont Byzantine Majority Text), `CHARTER.md`, `data/nt/glossary_synoptics_acts.json` (65 locked lemmas), and `pipeline/export_nt.py`

## 1. Final Hard-Gate Verification Matrix

| Chapter | Verses | `byzantine_only` | `audit_chapter` Errors | `audit_chapter` Warnings | Quotes (Curly/ASCII) | Ratios (`0.65x–2.85x`) | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `MRK` 9 | 50 / 50 | 2 (`9:44, 46`) | 0 | 0 | PASS (0 ASCII, balanced) | PASS | `Gemini Helium (High)` |
| `MRK` 10 | 52 / 52 | 0 | 0 | 0 | PASS (0 ASCII, balanced) | PASS | `Gemini Helium (High)` |
| `MRK` 11 | 33 / 33 | 1 (`11:26`) | 0 | 0 | PASS (0 ASCII, balanced) | PASS | `Gemini Helium (High)` |
| `MRK` 12 | 44 / 44 | 0 | 0 | 0 | PASS (0 ASCII, balanced) | PASS | `Gemini Helium (High)` |
| `MRK` 13 | 37 / 37 | 0 | 0 | 0 | PASS (0 ASCII, balanced) | PASS | `Gemini Helium (High)` |
| `MRK` 14 | 72 / 72 | 0 | 0 | 0 | PASS (0 ASCII, balanced) | PASS | `Gemini Helium (High)` |
| `MRK` 15 | 47 / 47 | 1 (`15:28`) | 0 | 0 | PASS (0 ASCII, balanced) | PASS | `Gemini Helium (High)` |
| `MRK` 16 | 20 / 20 | 12 (`16:9–20`) | 0 | 0 | PASS (0 ASCII, balanced) | PASS | `Gemini Helium (High)` |
| **Total** | **355 / 355** | **16** | **0** | **0** | **PASS (100%)** | **PASS (100%)** | **`Gemini Helium (High)`** |

### Additional Programmatic Checks Verified
- **Zero straight ASCII quotes** (`'` / `"`) across all 3 translation tiers, all `exegetical_note` entries, and all `pericopes` titles.
- **100% balanced curly quotes** (`‘ ’` and `“ ”`) verified by whole-chapter state machine across all 8 chapters × 3 tiers (0 nested opens, 0 stray closes, 0 unclosed quotes).
- **Zero single square brackets `[...]`** inside `OLV` or `ODV`; double brackets `[[ ... ]]` strictly wrap all 16 `byzantine_only` verses (`9:44, 46; 11:26; 15:28; 16:9–20`) in all 3 tiers.
- **Zero dropped `γάρ`, `οὖν`, `εὐθύς`/`εὐθέως`, or `ἰδού`/`ἴδε` particles** in `OAV` across all 355 verses.
- **Zero ASCII papyrus notations** (e.g., `P45`) and **zero ASCII carets** (e.g., `it^k`, `syr^s`, `cop^sa,bo`) remaining anywhere in `ch_09`–`ch_16`.
- **Zero occurrences of `hell`** in any tier across all 355 verses; `γέεννα` locked rigidly to `Gehenna` (`MRK 9:43, 45, 47`).
- **`ἱερόν` vs. `ναός` strictly distinct:** `ἱερόν` rendered `temple-complex` / `temple courts` / `temple grounds` (`11:15, 16, 27; 12:35; 13:1, 3; 14:49`), and `ναός` rendered `sanctuary [inner-temple]` / `inner sanctuary` (`14:58; 15:29, 38`).
- **`MRK 15:34` Aramaic:** `Eloi, Eloi, lema sabachthani?` preserved cleanly across all 3 tiers.
- **`MRK 16:8` & `16:9` Endings:** Abrupt `ἐφοβοῦντο γάρ` documented thoroughly at `16:8`; comprehensive four-ending apparatus (Abrupt `ℵ B`, Shorter `k L Ψ 083 099 274ᵐᵍ 579`, Longer `16:9–20`, and Freer Logion in `W` after `16:14`) verified at `16:9` and `16:14`.

## 2. RULE 1 — Narrative Historical Presents Audit

Every 3rd-person present indicative verb (`Pres-*-Ind-3S/3P`) across SR-GNT tokens in `MRK 9–16` was extracted and inspected (`83` verses total, including every Markan narrative historical present such as `παραλαμβάνει`, `ἀναφέρει`, `λέγει`/`λέγουσιν`, `ἔρχεται`/`ἔρχονται`, `ἀποστέλλει`/`ἀποστέλλουσιν`, `λύουσιν`, `ἄγουσιν`, `ἐπιβάλλουσιν`, `ἐγγίζουσιν`, `φωνοῦσιν`, `κρατοῦσιν`, `συνέρχονται`, `παραγίνεται`, `συγκαλοῦσιν`, `ἐνδιδύσκουσιν`, `περιτιθέασιν`, `ἐξάγουσιν`, `ἀγγαρεύουσιν`, `φέρουσιν`, `διαμερίζονται`, `σταυροῦσιν`, and `θεωροῦσιν`).

- **Result:** **100% retained as present tense in `OAV`** and **100% converted to past tense in `OLV`** outside direct speech (with timeless/speech presents properly preserved inside quotes). Zero `export_nt.audit_chapter` historical-present warnings.

## 3. Summary of Audit Interventions

- **Total itemized changes applied:** **73**

### By Category
| Category | Count |
| :--- | :---: |
| Clean-Room Originality | 19 |
| Typography (Plain-Text Note) | 16 |
| MS Lacuna Accuracy | 6 |
| Glossary Locking (ἀκολουθέω) | 4 |
| Clean-Room Originality & Greek Fidelity | 4 |
| Clean-Room Originality & Lexical Fidelity | 3 |
| MS Witness Accuracy & Typography | 2 |
| MS Witness Accuracy | 2 |
| Typography | 2 |
| Clean-Room Polish | 2 |
| MS Witness & Lacuna Accuracy | 1 |
| Glossary Locking (ἐντολή) | 1 |
| Fidelity (Aspect/Verb) | 1 |
| Fidelity & Glossary | 1 |
| Glossary Locking (συνέδριον) | 1 |
| Glossary Locking (δεῖ) | 1 |
| Glossary Locking (παραβολή) | 1 |
| Glossary Alignment | 1 |
| Ratio & Clean-Room Polish | 1 |
| Glossary Locking (σταυρόω) | 1 |
| Awkward Phrasing / Redundancy | 1 |
| Glossary Locking (σάββατον) | 1 |
| Clean-Room Originality & Glossary (ἐγείρω) | 1 |

### By Chapter
| Chapter | Changes |
| :--- | :---: |
| `MRK` 9 | 10 |
| `MRK` 10 | 15 |
| `MRK` 11 | 8 |
| `MRK` 12 | 6 |
| `MRK` 13 | 10 |
| `MRK` 14 | 6 |
| `MRK` 15 | 5 |
| `MRK` 16 | 13 |

## 4. Major Structural Findings Highlighted

1. **Actual Manuscript Lacunae Corrected (7 entries, incl. `9:29`):**
   - **`MRK 13:3, 6, 7`:** Removed erroneous citations of **Codex Ephraemi Rescriptus (`C`, 04)**, which is physically lacunose across **Mark 12:30–13:19**.
   - **`MRK 16:9, 19, 20`:** Qualified **Codex Bezae (`D`, 05)** to reflect that its original 5th-century hand breaks off at **Mark 16:15a** (16:15b–20 supplied by a later supplement hand); removed erroneous citations of `D` at `16:19` and `16:20`.
   - **`MRK 9:29`:** Clarified that **`𝔓⁴⁵`** is physically fragmentary/damaged at the exact phrase `καὶ νηστείᾳ` (often debated as `𝔓⁴⁵ᵛⁱᵈ`) rather than unambiguously intact.
2. **Forged Minuscule `2427` Removed (5 fixes):** Removed `2427` (‘Archaic Mark’, exposed as a modern forgery) as a cited witness in `MRK 9:29, 44, 46; 10:7; 15:28` (noting its explicit exclusion at `9:29`).
3. **Synoptic Glossary Drift Corrected (11 fixes):**
   - `ἀκολουθέω` (‘follow’): `MRK 9:38, 10:32, 11:9, 14:54` (`ODV`).
   - `ἐντολή` (‘command’): `MRK 10:5` (`ODV`).
   - `συνέδριον` (‘local councils’): `MRK 13:9` (`ODV`).
   - `δεῖ` (‘must’): `MRK 13:14` (`OLV`).
   - `παραβολή` (‘illustrative parable’): `MRK 13:28` (`ODV` + note).
   - `σταυρόω` (‘crucify’): `MRK 15:24` (`ODV`).
   - `σάββατον` (‘week’ idiom): `MRK 16:2` (`ODV`).
   - `ἐγείρω` (divine passive `ἠγέρθη` = ‘He was raised!’): `MRK 16:6` (`OLV`).
4. **Clean-Room Originality & Polish Rewrites (30 entries across OLV/ODV):** Refreshed verbatim or near-verbatim ESV/NIV/NRSV phrasing echoes across `9:23–24, 43, 45, 47; 10:14–15, 25, 45; 11:24–25; 12:17, 29, 31; 13:13, 31–32; 14:24, 36, 38, 50; 15:39; 16:6, 8, 10, 15–20` (plus `10:43–44` future `ἔσται` polish).
5. **Typography & Plain-Text Note Cleanup:** Converted all ASCII carets (`it^k`, `syr^s`, `cop^sa,bo`, `it^k,l`) to Unicode superscripts and stripped raw markdown `*word*` emphasis inside plain-text `exegetical_note` strings (while preserving manuscript corrector asterisks such as `ℵ*`, `C*`, `A*`, `892*`).

## 5. Complete Itemized Audit Changelog

| Ref | Field | Category | Before | After | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `MRK 9:23` | `literary` | Clean-Room Originality | ‘“If you can”! All things are possible for the one who believes.’ | ‘“If you can”! For the one who believes, all things are possible.’ | Avoids near-verbatim ESV/NRSV cadence (‘All things are possible for one who believes’) while preserving Greek Πάντα δυνατὰ τῷ πιστεύοντι. |
| `MRK 9:24` | `literary` | Clean-Room Originality | ‘I believe; help my unbelief!’ | ‘I believe; lend help to my unbelief!’ | Breaks verbatim ESV/NRSV/NKJV echo (‘I believe; help my unbelief!’) while keeping continuous imperative force of βοήθει and noun ἀπιστίᾳ. |
| `MRK 9:29` | `exegetical_note` | MS Witness & Lacuna Accuracy | However, the earliest extant papyrus and Alexandrian witnesses (𝔓⁴⁵ ℵ* B 0274 2427 it^k) omit καὶ νηστείᾳ, reading simply ἐν προσευχῇ (‘by prayer alone’). Textual critics debate whether early ascetic piety added ‘and fasting’ (paralleling Matt 17:21’s late interpolation and 1 Cor 7:5) or whether early scribes accidentally omitted it; SR-GNT retains the longer reading while the apparatus documents the early 𝔓⁴⁵ ℵ* B omission transparently. | However, the earliest Alexandrian and Old Latin witnesses (ℵ* B 0274 itᵏ; 𝔓⁴⁵ is physically fragmentary/damaged at this exact phrase—often debated as 𝔓⁴⁵ᵛⁱᵈ) omit καὶ νηστείᾳ, reading simply ἐν προσευχῇ (‘by prayer alone’). Note that minuscule 2427 (‘Archaic Mark’) is excluded from the apparatus as a modern forgery. Textual critics debate whether early ascetic piety added ‘and fasting’ (paralleling Matt 17:21’s late interpolation and 1 Cor 7:5) or whether early scribes accidentally omitted it; SR-GNT retains the longer reading while the apparatus documents the early 𝔓⁴⁵ / ℵ* B witness tradition transparently. | Corrects overstatement of damaged 𝔓⁴⁵ (marking physical lacuna / 𝔓⁴⁵ᵛⁱᵈ), removes forged minuscule 2427, and converts ASCII it^k to Unicode superscript itᵏ. |
| `MRK 9:38` | `dynamic` | Glossary Locking (ἀκολουθέω) | because he is not part of our group.’ | because he is not following us.’ | Restores locked Synoptic glossary verb ἀκολουθέω (‘follow’) in ODV rather than paraphrasing as ‘part of our group’. |
| `MRK 9:43` | `literary` | Clean-Room Originality | If your hand causes you to stumble, cut it off; it is better for you to enter life maimed than with two hands to go into Gehenna, into the unquenchable fire. | If your hand leads you to stumble, cut it off. Better for you to enter into life maimed than to go with both hands into Gehenna, into the fire that cannot be quenched. | Breaks close ESV/NIV parallel phrasing while strictly locking γέεννα as ‘Gehenna’ and preserving κυλλόν (‘maimed’) and ἄσβεστον. |
| `MRK 9:44` | `exegetical_note` | MS Witness Accuracy & Typography | ℵ B C L W Δ Ψ 0274 2427 it^k syr^s cop^sa,bo | ℵ B C L W Δ Ψ itᵏ syrˢ copˢᵃ,ᵇᵒ | Removes forged minuscule 2427, omits uncertain 0274 citation here (retaining rock-solid 0274 citation at 9:29), and converts ASCII carets to Unicode superscripts. |
| `MRK 9:45` | `literary` | Clean-Room Originality | And if your foot causes you to stumble, cut it off; it is better for you to enter life lame than with two feet to be thrown into Gehenna. | And if your foot leads you to stumble, cut it off. Better for you to enter into life lame than to be thrown with both feet into Gehenna. | Harmonizes with refreshed 9:43 cadence and avoids close ESV/NIV echo while locking ‘Gehenna’. |
| `MRK 9:46` | `exegetical_note` | MS Witness Accuracy & Typography | ℵ B C L W Δ Ψ 0274 2427 it^k syr^s cop^sa,bo | ℵ B C L W Δ Ψ itᵏ syrˢ copˢᵃ,ᵇᵒ | Removes forged minuscule 2427, omits uncertain 0274 citation here, and converts ASCII carets to Unicode superscripts. |
| `MRK 9:47` | `literary` | Clean-Room Originality | And if your eye causes you to stumble, tear it out; it is better for you to enter the kingdom of God with one eye than with two eyes to be thrown into Gehenna, | And if your eye leads you to stumble, cast it out. Better for you to enter the kingdom of God with a single eye than to be thrown with both eyes into Gehenna, | Matches refreshed triad cadence, honors ἔκβαλε (‘cast it out’), and avoids close ESV/NIV echo while locking ‘Gehenna’. |
| `MRK 10:5` | `dynamic` | Glossary Locking (ἐντολή) | Moses wrote that regulation for you | Moses wrote that command for you | Aligns ODV rendering of ἐντολή with locked Synoptic glossary (‘command’ rather than ‘regulation’). |
| `MRK 10:7` | `exegetical_note` | MS Witness Accuracy | ℵ B Ψ 892* 2427 | ℵ B Ψ 892* | Removes forged minuscule 2427 (‘Archaic Mark’). |
| `MRK 10:14` | `literary` | Clean-Room Originality | ‘Let the little children come to me, and do not hinder them; for to such as these belongs the kingdom of God. | ‘Allow the little children to come to me, and stop hindering them; for the kingdom of God belongs to such as these. | Eliminates verbatim NIV/ESV echo while accurately conveying present prohibition μὴ κωλύετε (‘stop hindering’). |
| `MRK 10:15` | `literary` | Clean-Room Originality | Truly I tell you, whoever does not receive the kingdom of God like a little child will never enter it.’ | Truly I say to you, no one who fails to receive the kingdom of God like a little child shall ever enter it.’ | Breaks verbatim NRSV/NIV echo while retaining emphatic double negation οὐ μὴ εἰσέλθῃ. |
| `MRK 10:24` | `exegetical_note` | Typography | cop^sa,bo | copˢᵃ,ᵇᵒ | Converts ASCII caret notation to Unicode superscripts. |
| `MRK 10:25` | `literary` | Clean-Room Originality | It is easier for a camel to pass through the eye of a needle than for a rich person to enter the kingdom of God.’ | It is easier for a camel to go through a needle’s eye than for a wealthy person to enter the kingdom of God.’ | Refreshes phrasing away from standard ESV/NRSV wording while preserving crisp Greek structure. |
| `MRK 10:32` | `dynamic` | Glossary Locking (ἀκολουθέω) | and those trailing behind were filled with dread. | and those following behind were filled with dread. | Restores locked Synoptic glossary verb ἀκολουθέω (‘follow’) in ODV. |
| `MRK 10:43` | `literary` | Fidelity (Aspect/Verb) | whoever wants to become great among you must be your servant, | whoever wants to become great among you must become your servant, | Reflects Greek future ἔσται (‘shall/must become’) cleanly in OLV. |
| `MRK 10:44` | `literary` | Fidelity & Glossary | and whoever wants to be first among you must be slave of all. | and whoever wishes to be first among you must become the slave of all. | Reflects ἔσται and matches locked ‘slave’ cadence alongside 10:43. |
| `MRK 10:45` | `literary` | Clean-Room Originality & Greek Fidelity | For even the Son of Man did not come to be served, but to serve, and to give his life as a ransom for many.’ | For the Son of Man himself did not come to be served, but rather to serve—and to give his life as a ransom in place of many.’ | Breaks verbatim ESV/NIV/NRSV echo and more transparently renders καὶ γάρ and substitutionary ἀντί (‘in place of’). |
| `MRK 11:9` | `dynamic` | Glossary Locking (ἀκολουθέω) | and those trailing behind shouted in unison, | and those following behind shouted in unison, | Restores locked Synoptic glossary verb ἀκολουθέω (‘follow’) in ODV. |
| `MRK 11:24` | `literary` | Clean-Room Originality & Greek Fidelity | Therefore I tell you, whatever you ask for in prayer, believe that you have received it, and it will be yours. | So I tell you, everything you pray and ask for—believe that you have already received it, and it shall be granted to you. | Breaks verbatim NIV/ESV echo while preserving both Greek verbs προσεύχεσθε καὶ αἰτεῖσθε and the proleptic aorist ἐλάβετε. |
| `MRK 11:25` | `literary` | Clean-Room Originality | And whenever you stand praying, forgive if you hold anything against anyone, so that your Father in heaven may also forgive you your trespasses.’ | Whenever you stand to pray, forgive whatever grievance you hold against anyone, so that your Father in the heavens will likewise forgive your offenses.’ | Breaks verbatim ESV/NIV echo while preserving plural ἐν τοῖς οὐρανοῖς and core forgiveness syntax. |
| `MRK 11:26` | `exegetical_note` | Typography | it^k,l syr^s cop^sa,bo | itᵏ,ˡ syrˢ copˢᵃ,ᵇᵒ | Converts ASCII caret notation to Unicode superscripts. |
| `MRK 12:17` | `literary` | Clean-Room Originality & Lexical Fidelity | ‘Give back to Caesar the things that are Caesar’s, and to God the things that are God’s.’ | ‘Repay to Caesar what belongs to Caesar, and to God what belongs to God.’ | Eliminates near-verbatim NRSV/NIV echo and sharpens ἀπόδοτε (‘repay / render what is owed’). |
| `MRK 12:29` | `literary` | Clean-Room Polish | ‘The foremost is this: “Hear, O Israel: | ‘The first is this: “Hear, O Israel: | Aligns directly with Greek Πρώτη (‘first’). |
| `MRK 12:31` | `literary` | Clean-Room Originality | There is no other commandment greater than these.’ | No other commandment stands greater than these.’ | Avoids verbatim ESV/NRSV cadence while mirroring Greek fronted Μείζων τούτων. |
| `MRK 13:3` | `exegetical_note` | MS Lacuna Accuracy | whereas A C D Θ 𝔐 conform the verb | whereas A D Θ 𝔐 conform the verb (C is lacunose in 12:30–13:19) | Codex Ephraemi Rescriptus (C, 04) is physically lacunose across Mark 12:30–13:19; removed erroneous witness claim. |
| `MRK 13:6` | `exegetical_note` | MS Lacuna Accuracy | whereas A C D Θ 𝔐 insert explanatory γὰρ (‘for’). | whereas A D Θ 𝔐 insert explanatory γὰρ (‘for’; C is lacunose in 12:30–13:19). | Codex Ephraemi Rescriptus (C, 04) is lacunose across Mark 12:30–13:19; removed erroneous witness claim. |
| `MRK 13:7` | `exegetical_note` | MS Lacuna Accuracy | whereas A C D L W 𝔐 add connective γὰρ | whereas A D L W 𝔐 add connective γὰρ (C is lacunose in 12:30–13:19) | Codex Ephraemi Rescriptus (C, 04) is lacunose across Mark 12:30–13:19; removed erroneous witness claim. |
| `MRK 13:9` | `dynamic` | Glossary Locking (συνέδριον) | People will hand you over to local courts, | People will hand you over to local councils, | Restores locked Synoptic glossary rendering ‘local councils’ for plural συνέδρια per glossary entry. |
| `MRK 13:13` | `literary` | Clean-Room Originality | And you will be hated by all on account of my name; yet the one who endures to the end will be saved. | And you will be hated by everyone because of my name; yet whoever endures to the end shall be saved. | Breaks close ESV/NRSV echo while keeping exact Greek syntax and future passive σωθήσεται. |
| `MRK 13:14` | `literary` | Glossary Locking (δεῖ) | standing where it ought not to be | standing where it must not stand | Aligns OLV rendering of impersonal δεῖ with locked Synoptic glossary (‘must / it is necessary’). |
| `MRK 13:28` | `dynamic` | Glossary Locking (παραβολή) | Now take a lesson from the fig tree: | Now learn an illustrative parable from the fig tree: | Aligns ODV rendering of παραβολή with locked Synoptic glossary (‘parable / illustrative story’). |
| `MRK 13:28` | `exegetical_note` | Glossary Alignment | Locks παραβολή (‘parable’ in OAV/OLV; ‘lesson’ / illustration in ODV). | Locks παραβολή (‘parable’ in OAV/OLV; ‘illustrative parable’ in ODV). | Synchronizes exegetical note with updated ODV rendering. |
| `MRK 13:31` | `literary` | Clean-Room Originality & Greek Fidelity | Heaven and earth will pass away, yet my words will never pass away. | Heaven and earth will pass away, yet my words shall by no means pass away. | Breaks verbatim ESV/NIV echo and renders emphatic Greek double negation οὐ μὴ παρελεύσονται faithfully. |
| `MRK 13:32` | `literary` | Clean-Room Originality | Yet concerning that day or that hour no one knows—neither the angels in heaven nor the Son, but only the Father. | As for that day or hour, however, no one knows—not the angels in heaven, nor the Son—only the Father. | Eliminates close ESV echo while preserving crisp Markan rhythm and all clauses. |
| `MRK 14:24` | `literary` | Clean-Room Originality & Greek Fidelity | ‘This is my blood of the covenant, which is poured out for many. | ‘This is my blood of the covenant, poured out on behalf of many. | Breaks verbatim ESV/NRSV echo and captures ὑπὲρ (‘on behalf of’) accurately. |
| `MRK 14:36` | `literary` | Clean-Room Originality | ‘Abba, Father, all things are possible for you. Remove this cup from me—yet not what I will, but what you will.’ | ‘Abba, Father, everything is possible with you. Take this cup away from me—still, not what I desire, but what you desire.’ | Breaks verbatim ESV echo while preserving Greek verbal ellipsis τί ἐγὼ θέλω, ἀλλὰ τί σύ. |
| `MRK 14:38` | `literary` | Clean-Room Originality & Lexical Fidelity | Keep watch and pray, so that you may not enter into temptation; the spirit indeed is willing, but the flesh is weak.’ | Keep watch and pray, lest you fall into testing; the spirit is eager indeed, yet the flesh is weak.’ | Breaks verbatim ESV/NRSV echo; renders πειρασμόν as ‘testing’ and πρόθυμον as ‘eager’. |
| `MRK 14:50` | `dynamic` | Ratio & Clean-Room Polish | At that, every last one of his disciples abandoned him and ran away. | Then all of them deserted him and fled. | Tightens ODV ratio from 2.60 (13/5 words) to a punchier 1.60 matching Mark’s terse 5-word sentence. |
| `MRK 14:54` | `dynamic` | Glossary Locking (ἀκολουθέω) | Peter trailed behind him at a safe distance | Peter followed him at a safe distance | Restores locked Synoptic glossary verb ἀκολουθέω (‘follow’) in ODV. |
| `MRK 15:24` | `dynamic` | Glossary Locking (σταυρόω) | Then they nailed him to the cross and divided up his clothes | Then they crucified him and divided up his clothes | Glossary locks ‘crucify’ across all three tiers; fixes paraphrase ‘nailed him to the cross’. |
| `MRK 15:28` | `exegetical_note` | MS Witness Accuracy | ℵ A B C D Ψ 2427 itᵏ syrˢ copˢᵃ,ᵇᵒ | ℵ A B C D Ψ itᵏ syrˢ copˢᵃ,ᵇᵒ | Removes forged minuscule 2427 (‘Archaic Mark’). |
| `MRK 15:39` | `dynamic` | Awkward Phrasing / Redundancy | ‘Surely this man truly was the Son of God!’ | ‘Without a doubt, this man was the Son of God!’ | Removes redundant ‘Surely ... truly’ in ODV while preserving force of Ἀληθῶς. |
| `MRK 16:2` | `dynamic` | Glossary Locking (σάββατον) | Very early on Sunday morning, just as the sun was rising, | Very early on the first day of the week, just as the sun was rising, | Glossary specifies ‘week’ in weekly time idioms (μιᾷ τῶν σαββάτων); Sunday is noted in the apparatus. |
| `MRK 16:6` | `literary` | Clean-Room Originality & Glossary (ἐγείρω) | ‘Do not be alarmed. You are looking for Jesus of Nazareth, who was crucified. He has been raised! He is not here. Look—the place where they laid him. | ‘Do not be overwhelmed with fear. You seek Jesus the Nazarene, the crucified one. He was raised! He is not here; behold the place where they laid him. | Breaks close ESV/NRSV echo and honors locked Synoptic glossary rule to preserve aorist divine passive ‘He was raised!’ (ἠγέρθη) in both OAV and OLV. |
| `MRK 16:8` | `literary` | Clean-Room Originality | So they went out and fled from the tomb, for trembling and astonishment had seized them; and they said nothing to anyone, for they were afraid. | Going out, they fled from the tomb, gripped by trembling and bewilderment; and they spoke not a word to anyone, because they were afraid. | Breaks verbatim ESV echo (‘went out and fled from the tomb, for trembling and astonishment had seized them; and they said nothing to anyone, for they were afraid’) while preserving Mark’s abrupt final clause. |
| `MRK 16:9` | `exegetical_note` | MS Lacuna Accuracy | Longer Ending (16:9–20): attested by A C D W Θ f¹³ 𝔐, | Longer Ending (16:9–20): attested by A C D (original hand extant vv. 9–15a; 15b–20 supplied later) W Θ f¹³ 𝔐, | Codex Bezae (D, 05) breaks off in Mark 16:15a; specifies exact extant span of its original 5th-c. hand. |
| `MRK 16:10` | `literary` | Clean-Room Originality | as they were mourning and weeping.]] | as they mourned and wept.]] | Polishes rhythm and reduces overlap with standard English versions. |
| `MRK 16:15` | `literary` | Clean-Room Originality | ‘Go into all the world and proclaim the gospel to the whole creation.]] | ‘Go out into the entire world and proclaim the gospel to all creation.]] | Breaks verbatim ESV echo while preserving locked κηρύσσω (‘proclaim’) and εὐαγγέλιον (‘gospel’). |
| `MRK 16:16` | `literary` | Clean-Room Originality | The one who believes and is baptized will be saved, but the one who disbelieves will be condemned.]] | Whoever believes and is baptized shall be saved, yet whoever refuses to believe shall be condemned.]] | Breaks close ESV echo while preserving the clause asymmetry between belief and disbelief. |
| `MRK 16:17` | `literary` | Clean-Room Originality | And these signs will accompany those who believe: in my name they will cast out demons; they will speak in new tongues;]] | And these signs will attend those who believe: in my name they will drive out demons; they will speak with new tongues;]] | Breaks close ESV/NIV echo while locking ‘signs’, ‘believe’, ‘drive out’, and ‘demons’. |
| `MRK 16:18` | `literary` | Clean-Room Polish | it will by no means harm them; | it shall never harm them; | Crisper literary cadence for doubled negation οὐ μή. |
| `MRK 16:19` | `literary` | Clean-Room Originality | So then the Lord, after he had spoken to them, was taken up into heaven and sat down at the right hand of God.]] | So then, after speaking with them, the Lord was lifted up into heaven and took his seat at the right hand of God.]] | Breaks verbatim ESV echo while preserving exact RP Byzantine syntax. |
| `MRK 16:19` | `exegetical_note` | MS Lacuna Accuracy | with A D Θ 𝔐; | with A Θ 𝔐 (D is lacunose in the original hand after 16:15a); | Codex Bezae (D, 05) breaks off at Mark 16:15a; avoids citing D’s original hand for 16:19. |
| `MRK 16:20` | `literary` | Clean-Room Originality & Lexical Fidelity | and confirmed the message through the signs that accompanied it. Amen.]] | and confirmed the word through the accompanying signs. Amen.]] | More faithfully renders τὸν λόγον (‘the word’) and participle τῶν ἐπακολουθούντων σημείων. |
| `MRK 16:20` | `exegetical_note` | MS Lacuna Accuracy | omitted by C* D W). | omitted by C* W; D is lacunose in the original hand after 16:15a). | Codex Bezae (D, 05) breaks off at Mark 16:15a; removes erroneous citation of D at 16:20. |
| `MRK 9:38` | `exegetical_note` | Typography (Plain-Text Note) | *us* | us | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 10:4` | `exegetical_note` | Typography (Plain-Text Note) | *commanded*, *permitted* | commanded, permitted | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 10:11` | `exegetical_note` | Typography (Plain-Text Note) | *her* | her | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 10:21` | `exegetical_note` | Typography (Plain-Text Note) | *loved* | loved | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 10:24` | `exegetical_note` | Typography (Plain-Text Note) | *everyone* | everyone | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 10:43` | `exegetical_note` | Typography (Plain-Text Note) | *is* | is | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 11:13` | `exegetical_note` | Typography (Plain-Text Note) | *before* | before | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 11:15` | `exegetical_note` | Typography (Plain-Text Note) | *and* | and | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 11:31` | `exegetical_note` | Typography (Plain-Text Note) | *true* | true | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 11:33` | `exegetical_note` | Typography (Plain-Text Note) | *does* | does | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 12:27` | `exegetical_note` | Typography (Plain-Text Note) | *their* | their | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 12:34` | `exegetical_note` | Typography (Plain-Text Note) | *close* | close | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 12:40` | `exegetical_note` | Typography (Plain-Text Note) | *immediately* | immediately | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 14:24` | `exegetical_note` | Typography (Plain-Text Note) | *new* | new | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 15:2` | `exegetical_note` | Typography (Plain-Text Note) | *You* | You | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
| `MRK 15:31` | `exegetical_note` | Typography (Plain-Text Note) | *because* | because | Stripped raw markdown italic asterisks from plain-text exegetical note for clean USFM/JSON rendering (sigla asterisks like ℵ*, C*, A*, 892* preserved). |
