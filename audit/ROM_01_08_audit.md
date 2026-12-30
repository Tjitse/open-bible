# Independent Adversarial Fidelity & Clean-Room Audit Log — Romans Chapters 1–8 (`ROM` 1–8)

- **Auditor Model:** Gemini Helium (High)
- **Scope:** 8 chapters, **225 verses** (`ROM 1`: 32, `2`: 29, `3`: 31, `4`: 25, `5`: 21, `6`: 23, `7`: 25, `8`: 39)
- **Base Text:** SR-GNT (`data/nt/ROM/ch_01..08.json`) vs. Robinson-Pierpont Byzantine Majority Text
- **Reference Standards:** `CHARTER.md`, `data/nt/glossary_pauline.json` (55 locked Pauline lemmas)
- **Finalized Outputs:** `translations/nt/ROM/ch_01..08.json`
- **Total Targeted Edits Applied:** **57** (`ch_01`: 7, `ch_02`: 2, `ch_03`: 5, `ch_04`: 6, `ch_05`: 6, `ch_06`: 9, `ch_07`: 10, `ch_08`: 12)

---

## 1. Hard-Gate & Schema Validation Summary

| Gate / Check | Result (`ROM` 1–8) | Status |
| --- | --- | --- |
| Valid UTF-8 JSON & canonical key order (`book_code`, `chapter`, `translator_model`, `auditor_model`, `pericopes`, `verses`) | 8/8 files | PASS |
| Verse count parity vs. SR-GNT source | 225 / 225 | PASS |
| Contiguous, non-overlapping `pericopes` coverage | 225 / 225 | PASS |
| Straight ASCII quotes (`'`, `"`) anywhere in JSON | 0 | PASS |
| Single inline brackets `[...]` in `OLV` / `ODV` | 0 | PASS |
| Balanced curly quotes (`‘ ’` primary across multi-verse quotes `3:10–18`, `4:7–8`; `“ ”` double) | 0 imbalances | PASS |
| Word-count ratio (`0.65x–2.85x` across all 675 tier entries) | `0.83x–2.25x` (`5:12` OAV – `8:13` ODV) | PASS |
| `OAV` particle retention (`γάρ`, `οὖν`, `ἄρα`, `διό`, `ὥστε`, `δέ`) | 0 dropped (restored `3:2` `γάρ`; `1:26` OLV `γάρ`) | PASS |
| Double spaces / double hyphens / trim errors | 0 | PASS |

---

## 2. Specific Exegetical, Glossary & Text-Critical Verification

- **`3:22, 26` (`πίστις [Ἰησοῦ] Χριστοῦ`):** `OAV` preserves compact literal genitives (`through faith of Jesus Christ` at `3:22`; `the [one] out-of faith of Jesus` at `3:26`); `OLV`/`ODV` render objective genitive contextually with exegetical notes detailing both objective and subjective genitive horizons, plus Byzantine `εἰς πάντας καὶ ἐπὶ πάντας` (`3:22`) and anarthrous `πρὸς ἔνδειξιν` (`3:26`).
- **`3:25` (`ἱλαστήριον`):** Locked as `a place-of-atonement [mercy-seat]` (`OAV`), `the mercy seat of atonement` (`OLV`), and `the place of atonement—the true mercy seat` (`ODV`), with apparatus note covering LXX *kappōret* / Yom Kippur, `προέθετο`, `ἐν τῷ αὐτοῦ αἵματι`, and NT hapax `πάρεσις`.
- **`5:1` (`ἔχωμεν`):** All three tiers follow SR-GNT present hortatory subjunctive **`ἔχωμεν`** (`let us have peace` in `OAV`/`OLV`; `let us live in peace` in `ODV`); Byzantine indicative `ἔχομεν` and *omicron/omega* itacism documented accurately.
- **`7:9–10` SR-GNT verse split:** Confirmed `7:9` terminates at `ἡ ἁμαρτία ἀνέζησεν,` (`sin sprang-back-to-life,` / `sin sprang to life,`) and `7:10` opens with `ἐγὼ δὲ ἀπέθανον,` (`and I died,`) across all three tiers; Byzantine division documented in both notes.
- **`7:25` manuscript citation fix:** Corrected factual witness misattribution in `exegetical_note` — minuscule `1739` reads verbal `Εὐχαριστῶ τῷ θεῷ` alongside `ℵ*, A, 𝔐`, not nominal `Χάρις τῷ Θεῷ` (`ℵ2, B, C2, Ψ, 33`).
- **`8:1` (no v. 4 harmonization):** Confirmed all three tiers end cleanly at `ἐν Χριστῷ Ἰησοῦ,` with zero interpolation of `μὴ κατὰ σάρκα περιπατοῦσιν, ἀλλὰ κατὰ πνεῦμα`; Byzantine harmonization documented in note.
- **`8:2` (`ἠλευθέρωσέν σε`):** Confirmed SR-GNT 2nd-person singular `σε` across all three tiers (`freed you` `OAV`, `has set you free` `OLV`, `has liberated you` `ODV`); Byzantine `με` variant documented.
- **`8:14` Byzantine word-order diff:** Added previously omitted note documenting SR-GNT `οὗτοι υἱοὶ Θεοῦ εἰσιν` vs. Byzantine `οὗτοί εἰσιν υἱοὶ θεοῦ`.
- **`8:15, 23` (`υἱοθεσία`, `ἀββᾶ`):** Locked `υἱοθεσία` as `adoption-as-sons` (`OAV`), `adoption as sons` (`OLV`), and `adoption as God’s children` (`ODV`); `Ἀββά` preserved untranslated as `Abba` across all three tiers (`8:15`).
- **`8:28` (`ὁ Θεός`):** Confirmed SR-GNT explicit subject `ὁ Θεός` (`God works-together all things` `OAV`, `God works all things together` `OLV`, `God weaves everything together` `ODV`) vs. Byzantine omission documented in note.
- **`ἀδελφοί` (`1:13; 7:1, 4; 8:12, 29`):** 5/5 plural occurrences preserve literal `brothers` in `OAV` and inclusive `brothers and sisters` in `OLV`/`ODV`.
- **Core Pauline Glossary Sweep:** Verified 100% alignment across `δικαιοσύνη / δικαιόω`, `χάρις`, `εἰρήνη`, `σάρξ / πνεῦμα`, `νόμος / ἔργα νόμου`, `καταλλαγή / καταλλάσσω` (`5:10–11`), `ἀπολύτρωσις` (`3:24; 8:23`), `δοῦλος`, `καυχάομαι / καύχημα / καύχησις`, `περιπατέω` (`6:4; 8:4`), `ἐπαγγελία`, `ὑπομονή`, `ἐλπίς`, `δόξα`, `ἁγιασμός / ἅγιος`, and `ἐπίγνωσις`. Standardized `λογίζομαι` across `ROM 4` `OLV` (`credited` throughout `4:3–24`, `reckoned` in `OAV`).

---

## 3. Itemized Change Log (57 Edits)

### Chapter 1 (`ch_01.json` — 7 edits)
- **`1:5` (`OLV`):** Aorist aspect (`we received`) + broke verbatim ESV echo (`have received grace and apostleship to bring about the obedience of faith…`).
- **`1:7` (`OLV`):** Broke ESV echo (`To all those in Rome who are loved by God and called…`).
- **`1:8` (`OLV`):** Replaced `being spoken of` with `being proclaimed` to match `καταγγέλλεται` and avoid NASB/KJV echo.
- **`1:10` (`OLV`):** Tightened cadence and distanced from ESV (`asking that somehow now at last…`).
- **`1:17` (`exegetical_note`):** Clarified Hab 2:4 LXX includes possessive `μου`, omitted by Paul.
- **`1:25` (`OLV`):** Broke ESV echo (`exchanged the truth of God for… and worshiped and served…`).
- **`1:26` (`OLV`):** Restored dropped Greek particle **`γάρ`** (`for even their women`) and broke verbatim ESV echo (`exchanged natural relations for those contrary to nature`).

### Chapter 2 (`ch_02.json` — 2 edits)
- **`2:1` (`OLV`):** Broke ESV echo (`you condemn yourself, because you… practice the very same things`).
- **`2:5` (`OLV`):** Preserved `κατά` (`in line with`) and broke verbatim ESV echo (`storing up wrath for yourself on the day of wrath`).

### Chapter 3 (`ch_03.json` — 5 edits)
- **`3:2` (`OAV`):** Restored dropped postpositive **`γάρ`** (`For first indeed`).
- **`3:3` (`OLV`):** Broke close ESV echo (`What if some were unfaithful?… nullify the faithfulness of God?`).
- **`3:4` (`OLV`):** Replaced `prove false` with concrete `prove a liar` (`ψεύστης`).
- **`3:8` (`OLV`):** Broke verbatim ESV echo (`as some slanderously report… Their condemnation is just`).
- **`3:11` (`OLV`):** Changed `none` → `no one` (raised word ratio from `0.78x` to `1.00x`).

### Chapter 4 (`ch_04.json` — 6 edits)
- **`4:3` (`OLV`):** Standardized `λογίζομαι` (`reckoned` → `credited`) to match `4:4–6, 9–11, 23–24`.
- **`4:15` (`OLV`):** Broke verbatim ESV echo (`for the law brings wrath… where there is no law there is no transgression`).
- **`4:20` (`OLV`, `ODV`):** Broke ESV echo (`no unbelief made him waver… grew strong in faith`).
- **`4:22` (`OLV`):** Standardized `λογίζομαι` (`reckoned` → `credited`).
- **`4:25` (`OLV`):** Lightly distanced from ESV (`delivered up for our trespasses and raised for our justification`).

### Chapter 5 (`ch_05.json` — 6 edits)
- **`5:2` (`OLV`):** Broke close ESV echo (`obtained access by faith into this grace in which we stand`).
- **`5:5` (`OLV`):** Honored `δέ` (`Yet`) and broke verbatim ESV echo (`hope does not put us to shame, because God’s love has been poured…`).
- **`5:12` (`OLV`):** Broke verbatim ESV/NRSV echo (`just as sin entered the world through one man… spread to all… because all sinned`).
- **`5:15` (`OLV`):** Sharpened aorist `ἐπερίσσευσεν` (`have… overflowed` → `did… overflow`) matching aorist `died`.
- **`5:18` (`OLV`):** Broke ESV echo (`justification that brings life for all people` → `acquittal unto life for all humanity`).
- **`5:20` (`OLV`):** Broke verbatim ESV echo (`where sin increased, grace abounded all the more`) and sharpened `ὑπερεπερίσσευσεν` (`overflowed beyond measure`).

### Chapter 6 (`ch_06.json` — 9 edits)
- **`6:2` (`OLV`):** Broke verbatim ESV echo (`How can we who died to sin still live in it?`) and restored future `ζήσομεν` (`how shall we go on living`).
- **`6:3` (`OLV`):** Broke verbatim ESV echo (`all of us who were baptized into Christ Jesus…`).
- **`6:4` (`OLV`):** Broke verbatim ESV/NIV echo while preserving `περιπατήσωμεν` (`walk`) and `newness of life`.
- **`6:6` (`OLV`):** Broke ESV/NIV mashup (`old self… body ruled by sin`).
- **`6:10` (`OLV`):** Light cadence differentiation (`For in the death he died… yet in the life he lives`).
- **`6:12` (`OLV`):** Broke verbatim ESV echo (`do not let sin reign in your mortal body, so that you obey its desires`).
- **`6:18` (`OLV`):** Broke verbatim ESV echo and sharpened aorist passive `ἐδουλώθητε` (`you were bound as slaves`).
- **`6:20` (`OLV`):** Broke verbatim ESV echo (`when you were slaves of sin, you were free in regard to righteousness`).
- **`6:23` (`OLV`):** Broke verbatim ESV/NIV/NRSV echo and aligned plural `ὀψώνια` (`the wages paid by sin are death`).

### Chapter 7 (`ch_07.json` — 10 edits)
- **`7:2` (`OLV`):** Broke close ESV/NASB echo (`married woman is bound by law… released from the law concerning her husband`).
- **`7:4` (`OLV`):** Broke close ESV echo (`put to death to the law… belong to another… bear fruit for God`).
- **`7:6` (`OLV`):** Broke close ESV echo and reflected aorist passive `κατηργήθημεν` (`we were discharged`).
- **`7:12` (`OLV`):** Restored `μέν` nuance (`indeed`) and light cadence variation.
- **`7:13` (`OLV`):** Broke verbatim ESV phrase (`sinful beyond measure` → `utterly sinful beyond all bounds`).
- **`7:17` (`OLV`):** Broke close ESV echo and reflected intensive `ἐνοικοῦσα` (`takes up residence within me`).
- **`7:18` (`OLV`):** Distanced opening clause from ESV (`nothing good dwells in me—that is, in my flesh`).
- **`7:22` (`OLV`):** Broke verbatim ESV echo (`delight in the law of God in my inner being`) and captured `συνήδομαι` (`rejoice with`).
- **`7:24` (`OLV`):** Broke verbatim ESV/NIV/NRSV echo (`Wretched… Who will rescue me from this body of death?`).
- **`7:25` (`exegetical_note`):** Moved minuscule `1739` from nominal `Χάρις τῷ Θεῷ` to verbal `Εὐχαριστῶ τῷ θεῷ` witness group.

### Chapter 8 (`ch_08.json` — 12 edits)
- **`8:3` (`OLV`):** Broke close ESV echo while preserving `κατέκρινεν` / `κατάκριμα` link (`pronounced condemnation on sin`).
- **`8:4` (`OLV`):** Broke verbatim ESV echo (`righteous requirement of the law might be fulfilled… walk not according to the flesh`).
- **`8:5` (`OLV`):** Broke verbatim ESV echo (`live according to the flesh set their minds…`).
- **`8:11` (`OLV`):** Broke verbatim ESV echo and highlighted `ζῳοποιήσει` (`make… alive`) and `οἰκεῖ / ἐνοικοῦντος` repetition.
- **`8:14` (`OLV`):** Broke verbatim ESV echo (`For all who are led by the Spirit of God are sons of God`).
- **`8:14` (`exegetical_note`):** Documented Byzantine word-order diff (`οὗτοί εἰσιν υἱοὶ θεοῦ` vs. SR-GNT `οὗτοι υἱοὶ Θεοῦ εἰσιν`).
- **`8:15` (`OLV`):** Broke verbatim ESV echo and reflected `ἐν ᾧ` (`in whom we cry out`).
- **`8:17` (`OLV`):** Broke verbatim ESV echo (`provided… we suffer with him, so that we may also be glorified with him`).
- **`8:18` (`OLV`):** Broke verbatim ESV echo and reflected scale metaphor `ἄξια` (`cannot be weighed against`) and `εἰς ἡμᾶς` (`upon us`).
- **`8:21` (`OLV`):** Distanced from ESV (`set free from its bondage to decay…`).
- **`8:23` (`OLV`):** Aligned Greek singular `τοῦ σώματος ἡμῶν` (`our bodies` → `our body`), matching `OAV` and distinguishing from plural `σώματα` (`8:11`).
- **`8:29` (`OLV`):** Lightly distanced from ESV (`conformed to the image of his Son` → `formed after the image of his Son`).
