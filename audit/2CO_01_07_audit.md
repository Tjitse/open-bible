# Open Bible — Pass 2 Independent Adversarial Audit Log: 2 Corinthians 1–7 (`2CO` 1–7)

- **Auditor:** Gemini Helium (High)
- **Scope:** 2 Corinthians Chapters 1–7 (`ch_01.json` – `ch_07.json`, **132 verses**, 396 tier texts)
- **Translator (Pass 1):** Gemini Neon (High)
- **Sources Audited Against:** SR-GNT (`data/nt/2CO/ch_01..07.json`), Robinson-Pierpont Byzantine Majority Text diffs, `data/nt/glossary_pauline.json`, and `CHARTER.md`
- **Summary of Changes:** **72 verses modified**, **79 targeted field edits** (`Ch 1`: 7v/7f, `Ch 2`: 8v/9f, `Ch 3`: 7v/7f, `Ch 4`: 12v/12f, `Ch 5`: 12v/12f, `Ch 6`: 13v/14f, `Ch 7`: 13v/18f)
- **Output Files:** `translations/nt/2CO/ch_01.json` .. `ch_07.json` (canonical schema `{book_code: "2CO", chapter, translator_model, auditor_model: "Gemini Helium (High)", pericopes, verses}`)

---

## 1. Automated Hard-Gate Verification (Post-Edit)

| Gate | Result | Notes |
| --- | --- | --- |
| Valid JSON & Schema | **PASS** | All 7 files parse cleanly; exact top-level & verse-level key order matching `translations/nt/1CO/ch_01.json`. |
| Verse Counts vs. SR-GNT | **PASS** | Ch 1=24, Ch 2=17, Ch 3=18, Ch 4=18, Ch 5=21, Ch 6=18, Ch 7=16 (**132 / 132**). |
| Single Brackets `[...]` in `OLV`/`ODV` | **PASS** | **0** occurrences across all 264 `OLV`/`ODV` texts. |
| Straight ASCII Quotes (`"` / `'`) | **PASS** | **0** occurrences in pericopes, tiers, or exegetical notes. |
| Balanced Curly Quotes (`“`/`”`, `‘`/`’`) | **PASS** | **0** imbalances across all 7 files. |
| Word Ratios (`0.65x–2.85x`) | **PASS** | Min **0.82x** (`2CO 4:12 analytical`, 9/11), Max **2.19x** (`2CO 3:18 dynamic`, 46/21). |
| Particles (`γάρ`, `δέ`, `οὖν`, `ἀλλά`, `διό`, `ἄρα`, `ὥστε`) | **PASS** | **0** dropped particles in `OAV` (only `1:13` idiom `ἀλλʼ ἢ` rendered `except`). |
| Substantive Byzantine Diffs Documented | **PASS** | All substantive SR-GNT vs. BYZ divergences noted (13 remaining flags are punctuation/orthography/apostrophe/`¶` only). |

---

## 2. Targeted Lemma & Theological Checkpoint Audit

| Checkpoint | Status | Details |
| --- | --- | --- |
| `παράκλησις` / `παρακαλέω` | **FIXED** | Harmonized `7:4, 6, 7, 13` with `1:3–7` (`encouragement [consolation]` / `encouraging [consoling]` in `OAV`; `consolation` / `console` in `OLV`) so the Ch. 1 ↔ Ch. 7 inclusio holds cleanly. Retained contextual `exhort`/`appeal` in `2:8`, `5:20`, `6:1`. |
| `διακονία / διαθήκη` | **FIXED** | `3:6` locks `servants [ministers]` / `ministers` and `new covenant`; `3:7–9`, `4:1`, `5:18` use `service [ministry]`. Aligned `6:3` `OAV` from `ministry [service]` to `service [ministry]`. |
| `γράμμα / πνεῦμα` (`3:6`) | **PASS** | Clear antithesis preserved across all tiers; exegetical note addresses SR-GNT `ἀποκτένει` spelling vs. morph tag. |
| `εἰκών` (`3:18`, `4:4`) | **PASS** | Locked to `image` (`OAV`/`OLV`) and `likeness` / `visible image` (`ODV`). Removed ungrounded modal `cannot` in `4:4 OLV`. |
| `5:3` (`ἐνδυσάμενοι`) | **FIXED** | `OAV` preserves aorist middle `having-put-on [clothing]`. Updated `OLV` from passive `when we are clothed` to active/middle `having put on our clothing`. Western `ἐκδυσάμενοι` variant documented in note. |
| `5:17` (`γέγονεν καινά`) | **FIXED** | Updated `OLV` from ESV-echoing `The old order has passed away; behold, the new has come!` to `The old things passed away; behold, new things have come to be!`, preserving SR-GNT plural neuter `ἀρχαῖα`/`καινά`, aorist `παρῆλθεν`, and perfect `γέγονεν`. |
| `καταλλαγή / καταλλάσσω` (`5:18–20`) | **FIXED** | Locked across all three tiers (`reconciliation` / `reconcile`). Rephrased `5:19 OLV` and `5:20 OLV` to clear verbatim ESV echoes and preserve `θέμενος ἐν ἡμῖν τὸν λόγον τῆς καταλλαγῆς`. |
| `6:14–7:1` OT Mosaic & Structural Note | **PASS** | `6:14` note thoroughly documents structural/source debate alongside MS unity. `6:16–18` notes map Lev 26:11–12 + Ezek 37:27, Isa 52:11 + Ezek 20:34, and 2 Sam 7:14 + Isa 43:6 + 2 Sam 7:8. |
| `μετάνοια` vs. `μεταμέλομαι` (`7:8–10`) | **PASS** | Strictly distinguished (`regret` for `μεταμέλομαι` in `7:8`, `repentance` for `μετάνοια` in `7:9–10`, `without regret` for `ἀμεταμέλητον` in `7:10`). |
| `ἀδελφός / ἀδελφοί` | **PASS** | Singular `1:1` (Timothy) and `2:13` (Titus) rendered `brother` across tiers. Plural vocative `1:8` rendered `brothers` (`OAV`) and inclusive `brothers and sisters` (`OLV`/`ODV`). |

---

## 3. Itemized Audit Changes (72 Verses, 79 Field Edits)

### Chapter 1 (`7 verses, 7 fields`)
- **1:8 (`OLV`)** — Rephrased `despaired even of life itself` → `gave up hope even of living` (removes ESV echo).
- **1:9 (`OLV`)** — Rephrased `felt within ourselves that we had received the sentence of death` → `within ourselves we bore the very verdict of death` (removes ESV echo; sharper match to `ἐσχήκαμεν τὸ ἀπόκριμα`).
- **1:12 (`OLV`)** — Rephrased `For our boast is this: the testimony of our conscience...` → `For this is our boast—what our conscience testifies: that we conducted ourselves...` (removes ESV echo; reflects aorist `ἀνεστράφημεν`).
- **1:13 (`OLV`)** — Removed ungrounded modal `can` (`what you can read and understand` → `what you read aloud and fully grasp`).
- **1:20 (`OLV`)** — Restored dropped `διʼ ἡμῶν` (`the ‘Amen’ rises through us to the glory of God`).
- **1:22 (`OLV`)** — Rephrased `put his seal upon us` → `set his seal upon us` (removes ESV echo).
- **1:24 (`OLV`)** — Rephrased `lord it over... work together with you` → `rule as masters over... are fellow workers for your joy` (reflects noun `συνεργοί`; removes ESV echo).

### Chapter 2 (`8 verses, 9 fields`)
- **2:5 (`OLV`)** — Rephrased `not to put it too harshly` → `lest I overstate it` (closer to `ἵνα μὴ ἐπιβαρῶ`; removes ESV echo).
- **2:8 (`OLV`)** — Rephrased `urge you to reaffirm your love for him` → `appeal to you to ratify your love toward him` (reflects legal `κυρόω`; removes ESV/NIV/NRSV echo).
- **2:10 (`OLV`)** — Rephrased `Anyone whom you forgive... in the presence of Christ` → `Whomever you forgive... before the face of Christ` (removes ESV echo; literal `ἐν προσώπῳ`).
- **2:11 (`OAV`, `OLV`)** — Updated `outwitted` → `be-taken-advantage-of` (`OAV`) / `so that Satan may not gain an advantage over us, for we are not unaware of his schemes` (`OLV`), matching `πλεονεκτέω` and clearing verbatim ESV match.
- **2:13 (`OLV`)** — Changed aorist `I found no rest` → `I had no relief` (reflects perfect `ἔσχηκα` and `ἄνεσιν`), removed added `there`, cleared ESV/NRSV echo.
- **2:14 (`OLV`)** — Rephrased `leads us in triumphal procession... spreads` → `leads us in Christ’s triumph and makes known through us` (reflects `φανεροῦντι`; clears ESV echo).
- **2:16 (`OLV`)** — Changed `sufficient` → `competent` (links cleanly to `3:5–6`; avoids KJV/ESV cliché).
- **2:17 (`OLV`)** — Removed ungrounded `commissioned by` (`as from God, we speak before God in Christ`), clearing ESV echo.

### Chapter 3 (`7 verses, 7 fields`)
- **3:3 (`OLV`)** — Changed `tablets of human hearts` → `tablets that are hearts of flesh` (preserves `σαρκίναις` and SR-GNT apposition; clears ESV echo).
- **3:6 (`OLV`)** — Rephrased `whereas the Spirit gives life` → `yet the Spirit brings life` (clears ESV echo).
- **3:12 (`OLV`)** — Rephrased `Having such a hope, therefore, we act with great boldness` → `Holding such a hope, therefore, we speak with great openness` (clears near-verbatim NRSV echo).
- **3:14 (`OLV`)** — Removed ungrounded `only`; changed `minds were hardened` → `minds grew dull` and `taken away` → `brought to an end` (matches `καταργεῖται`; clears ESV echo).
- **3:15 (`OLV`)** — Rephrased `Indeed, to this day... a veil lies over their heart` → `Still, to this very day... a veil rests over their heart` (clears ESV echo).
- **3:16 (`OLV`)** — Rephrased `is taken away` → `is stripped away` (vivid `περιαιρεῖται`; clears ESV/NRSV echo).
- **3:18 (`OAV`)** — Aligned perf. pass. ptc. `ἀνακεκαλυμμένῳ` to `with face having-been-unveiled` (consistent with `3:2, 3, 7`).

### Chapter 4 (`12 verses, 12 fields`)
- **4:1 (`OLV`)** — Rephrased `since we have this ministry through the mercy shown to us` → `holding this ministry as we have received mercy` (clears ESV/NIV echo).
- **4:2 (`OLV`)** — Changed `in the sight of God` → `before God` (tighter to `ἐνώπιον τοῦ Θεοῦ`; clears ESV/NIV echo).
- **4:4 (`OLV`)** — Removed ungrounded `cannot see`; rendered `might not shine forth` (exact SR-GNT without Byz `αὐτοῖς`).
- **4:6 (`OLV`)** — Preserved aorist `ἔλαμψεν` (`shone in our hearts to bring the illumination of knowing God’s glory`); cleared ESV echo.
- **4:8 (`OLV`)** — Rephrased verbatim ESV match to `Hard-pressed on every side, yet not trapped in a corner; at a loss, yet not without hope;`.
- **4:9 (`OLV`)** — Rephrased verbatim ESV match to `pursued, yet not abandoned; cast down, yet not brought to ruin—`.
- **4:10 (`OLV`)** — Rephrased `carrying around... made manifest` → `bearing about... revealed` (clears ESV echo).
- **4:11 (`OLV`)** — Rephrased `made manifest` → `revealed` (consistent with `4:10`).
- **4:12 (`OLV`)** — Rephrased `So then, death is at work in us, but life in you` → `Thus death works within us, while life works within you` (clears ESV echo).
- **4:16 (`OLV`)** — Changed `outer self / inner self` → `outer person / inner person` (tracks `ἄνθρωπος`; clears ESV/NIV echo).
- **4:17 (`OLV`)** — Removed ungrounded `this` / `beyond all comparison`; rendered `For the momentary lightness of affliction works out for us an eternal weight of glory beyond all measure,` (clears ESV echo).
- **4:18 (`OLV`)** — Rephrased verbatim ESV second half to `as we set our sight not on what is seen, but on what is unseen; for what is seen lasts only a season, while what is unseen is eternal.`.

### Chapter 5 (`12 verses, 12 fields`)
- **5:1 (`OLV`)** — Rephrased `not made with hands` → `built by no human hands` (clears ESV echo).
- **5:3 (`OLV`)** — Corrected `when we are clothed` → `having put on our clothing` (preserves aorist middle `ἐνδυσάμενοι`).
- **5:4 (`OLV`)** — Changed `what is mortal` → `mortality` (substantival `τὸ θνητόν`; clears ESV echo).
- **5:8 (`OLV`)** — Rephrased verbatim ESV match to `Indeed, we take courage and prefer rather to leave our home in the body and dwell at home with the Lord.`.
- **5:10 (`OLV`)** — Rephrased `appear openly... what is due for... evil` → `be laid bare... what was done through the body, according to what each practiced, whether good or bad` (precise `φανερωθῆναι`/`κακόν`; clears ESV echo).
- **5:14 (`OLV`)** — Fixed flattened aorist `all have died` → `all died`; changed `reached this conviction` → `judged this` (matches `κρίναντας` / `ἀπέθανον`; clears ESV echo).
- **5:15 (`OLV`)** — Rephrased `those who live... for their sake` → `the living... on their behalf` (clears ESV echo).
- **5:16 (`OLV`)** — Replaced ESV-echoing `regard... knew... know` with consistent `know... have known... know` (reflects `οἴδαμεν`/`ἐγνώκαμεν`/`γινώσκομεν`).
- **5:17 (`OLV`)** — Rephrased verbatim ESV match to `Therefore, if anyone is in Christ—a new creation! The old things passed away; behold, new things have come to be!` (exact SR-GNT plural neuter & aorist/perfect contrast).
- **5:19 (`OLV`)** — Rephrased verbatim ESV match to `namely, that God in Christ was reconciling the world to himself, not reckoning their trespasses against them, and depositing in us the word of reconciliation.`.
- **5:20 (`OLV`)** — Rephrased near-verbatim ESV match to `On Christ’s behalf, therefore, we act as ambassadors, as though God were appealing through us; we plead with you on Christ’s behalf: be reconciled to God!`.
- **5:21 (`OLV`)** — Aligned to SR-GNT clause order: `The one who knew no sin he made sin on our behalf, so that we might become the righteousness of God in him.` (clears ESV echo).

### Chapter 6 (`13 verses, 14 fields`)
- **6:1 (`OAV`, `OLV`)** — Cleaned `OAV` bracket placement (`we exhort [appeal-to] you`); rephrased `OLV` (`As we work together with him, we appeal to you not to receive God’s grace in vain.`).
- **6:3 (`OAV`)** — Aligned `διακονία` gloss order to `service [ministry]` (consistent with `3:7–9`, `4:1`, `5:18`).
- **6:4 (`OLV`)** — Rephrased triad `afflictions, hardships, and calamities` → `afflictions, necessities, and distresses` (clears ESV echo).
- **6:5 (`OLV`)** — Changed `hard labor... hunger` → `exhausting toils... fastings` (closer to `κόποις`/`νηστείαις`; clears ESV echo).
- **6:7 (`OLV`)** — Rephrased verbatim ESV match to `in the word of truth and the power of God, through the weapons of righteousness in right hand and left;`.
- **6:8 (`OLV`)** — Removed ungrounded `We are treated`; rephrased to `through honor and dishonor, through ill report and good report—regarded as deceivers, yet true;` (clears ESV echo).
- **6:9 (`OLV`)** — Removed ungrounded `beaten and` (`as disciplined, yet not put to death;`).
- **6:10 (`OLV`)** — Rephrased verbatim ESV match to `as grieved, yet always rejoicing; as destitute, yet enriching many; as having nothing, yet holding fast to all things.`.
- **6:14 (`OLV`)** — Rephrased near-verbatim ESV match to `Do not be unevenly yoked with unbelievers. For what share does righteousness have with lawlessness? Or what fellowship does light have with darkness?`.
- **6:15 (`OLV`)** — Rephrased verbatim ESV match to `And what harmony does Christ have with Beliar? Or what stake does a believer hold with an unbeliever?`.
- **6:16 (`OLV`)** — Fixed perfect `has said` → aorist `said`; rephrased `common pact`, `walk about among` (clears ESV echo).
- **6:17 (`OLV`)** — Removed ungrounded `from them` after `be separated`; rephrased verbatim ESV match to `‘Therefore depart from their midst and be separated,’ says the Lord, ‘and do not touch what is unclean; and I will welcome you in.’`.
- **6:18 (`OLV`)** — Aligned to Greek word order: `‘And I will be to you a Father, and you will be to me sons and daughters,’ says the Lord Almighty.`.

### Chapter 7 (`13 verses, 18 fields`)
- **7:1 (`OLV`)** — Restored `οὖν` (`therefore`); changed `body` → `flesh` (`σάρξ`); rephrased `bringing holiness to completion` → `perfecting holiness` (clears ESV echo).
- **7:2 (`OLV`)** — Fixed flattened perfect `have wronged...` → aorist `we wronged no one, corrupted no one, exploited no one.` (clears ESV echo).
- **7:4 (`OAV`, `OLV`)** — Harmonized `παράκλησις` to `encouragement [consolation]` (`OAV`) and `consolation` (`OLV`); rephrased `OLV` (`openness... boast... overflow beyond measure`) to clear ESV echo.
- **7:5 (`OLV`)** — Changed `bodies had no rest` → `flesh found no relief` (`σάρξ`/`ἄνεσις`); rephrased `conflicts on the outside, fears within` → `battles outside, fears inside` (clears both ESV & verbatim NIV echoes).
- **7:6 (`OAV`, `OLV`)** — Harmonized `παρακαλέω` to `encouraging [consoling]` / `encouraged [consoled]` (`OAV`) and `consoles` / `consoled` (`OLV`), linking directly to `1:3–4`.
- **7:7 (`OAV`, `OLV`)** — Harmonized `παράκλησις` / `παρακαλέω` to `encouragement [consolation]` / `encouraged [consoled]` (`OAV`) and `consolation` / `consoled about you` (`OLV`).
- **7:9 (`OLV`)** — Rephrased verbatim ESV match to `For your grief was according to God, so that in nothing did you suffer harm from us.`.
- **7:10 (`OLV`)** — Rephrased near-verbatim ESV match to `For grief according to God brings about repentance unto salvation without regret; yet the grief of the world works out death.` (mirrors SR-GNT `ἐργάζεται` vs. `κατεργάζεται`).
- **7:11 (`OLV`)** — Rephrased massive verbatim ESV match; preserved aorist `συνεστήσατε` (`showed yourselves pure`) and six-fold emphatic rhythm.
- **7:12 (`OLV`)** — Rephrased verbatim ESV match to `Therefore, even though I wrote to you, it was not because of the wrongdoer, nor because of the one wronged, but so that your earnestness for us might be made clear to you before God.`.
- **7:13 (`OAV`, `OLV`, `exegetical_note`)** — Harmonized `παρακαλέω`/`παράκλησις` to `encouraged [consoled]` / `encouragement [consolation]` (`OAV`) and `stand consoled` / `consolation` (`OLV`); normalized ASCII `P46` → `𝔓⁴⁶` in `exegetical_note`.
- **7:14 (`OLV`)** — Fixed aorist `has also proved true` → `also proved true` (exact `ἐγενήθη`).
- **7:15 (`OLV`)** — Trimmed slight over-translation `grows all the stronger` → `is even greater` (closer to `περισσοτέρως ... ἐστιν`).
