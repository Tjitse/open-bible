# Wave B: Two-Stage Blind Back-Translation Audit — `JHN 2, 4, 5, 7, 9, 11, 12`

**Scope:** 7 chapters (327 verses) — `translations/nt/JHN/ch_{02,04,05,07,09,11,12}.json`  
**Protocol:**
1. **Stage 1 (Blind):** Read `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) only — zero access to `data/nt/`, `CHARTER.md`, `glossary.json`, or `analytical` (`OAV`) until Stage 1 flags were completed.
2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Verified every Stage-1 flag against raw SR-GNT Greek tokens (`data/nt/JHN/ch_*.json`), `CHARTER.md`, `data/nt/JHN/glossary.json`, exegetical notes, and Pass C `JHN 8:51–52, 10:28` harmonization anchors. Applied **only genuine, high-value surgical fixes**.

**Total Surgical Edits Applied:** **14 field edits** across **5 chapters** (`JHN 4, 7, 9, 11, 12`; `JHN 2` and `JHN 5` verified clean with 0 edits).  
**Final Gate Status:** `export_nt.audit_chapter` = **0 errors, 0 warnings** on all 7 chapters; all hard gates passed.

---

## Itemized Before / After Log

### `JHN 4` (2 edits)

#### 1. `JHN 4:14` — `OLV` (Pass C Harmonization: `οὐ μὴ διψήσει εἰς τὸν αἰῶνα`)
- **Greek (SR-GNT):** `οὐ μὴ διψήσει, εἰς τὸν αἰῶνα`
- **Issue:** Awkward literal calque `never thirst forever`; harmonized to match Pass C `JHN 8:51–52, 10:28`.
- **Before:** `but whoever drinks from the water that I shall give him will never thirst forever; rather, the water that I shall give him will become within him a fountain of water springing up to eternal life.’`
- **After:** `but whoever drinks from the water that I shall give him will never thirst—not for all eternity; rather, the water that I shall give him will become within him a fountain of water springing up to eternal life.’`

#### 2. `JHN 4:14` — `ODV` (Pass C Harmonization: `οὐ μὴ διψήσει εἰς τὸν αἰῶνα`)
- **Greek (SR-GNT):** `οὐ μὴ διψήσει, εἰς τὸν αἰῶνα`
- **Issue:** Awkward literal calque `never be thirsty again forever`; harmonized to match Pass C `JHN 8:51–52, 10:28`.
- **Before:** `But whoever drinks the water I give will never be thirsty again forever. Instead, the water I give will become inside that person a fresh spring bubbling up into eternal life.’`
- **After:** `But whoever drinks the water I give will never be thirsty again—not for all eternity. Instead, the water I give will become inside that person a fresh spring bubbling up into eternal life.’`

---

### `JHN 7` (1 edit)

#### 3. `JHN 7:18` — `OLV` (Lexical Precision: `ἀδικία`)
- **Greek (SR-GNT):** `καὶ ἀδικία ἐν αὐτῷ οὐκ ἔστιν.`
- **Issue:** `falsehood` narrows `ἀδικία` (wrongdoing/unrighteousness/injustice) to mere lying (`ψεῦδος`). Harmonized with `OAV` (`unrighteousness`), `ODV` (`deceitful or unjust`), and the verse's exegetical note (`unrighteousness/deceit`, echoing Ps 91:16 LXX).
- **Before:** `Whoever speaks on his own seeks his own glory; yet whoever seeks the glory of the One who sent him—that one is true, and there is no falsehood in him.`
- **After:** `Whoever speaks on his own seeks his own glory; yet whoever seeks the glory of the One who sent him—that one is true, and there is no unrighteousness in him.`

---

### `JHN 9` (3 edits)

#### 4. `JHN 9:4` — `ODV` (Divine Title Capitalization Consistency)
- **Greek (SR-GNT):** `τὰ ἔργα τοῦ πέμψαντός με`
- **Issue:** Lowercase `the one who sent me` inconsistent with `OLV` (`the One who sent me`) and all other `OLV`/`ODV` occurrences across the audited chapters (`5:24, 5:30, 5:37, 7:16, 7:18, 7:28, 7:29, 7:33, 9:4 OLV, 12:44, 12:45`).
- **Before:** `While daylight remains, we must carry out the works of the one who sent me; night is coming, when no one will be able to work.`
- **After:** `While daylight remains, we must carry out the works of the One who sent me; night is coming, when no one will be able to work.`

#### 5. `JHN 9:22` — `OLV` (Book-Wide Glossary Consistency: `Χριστός` → `Christ`)
- **Greek (SR-GNT):** `Χριστόν` (not `Μεσσίαν`)
- **Issue:** `OLV` drifted to `the Messiah`, diverging from every other `Χριστός` occurrence in John `OLV` (`1:20, 1:25, 3:28, 4:29, 7:26, 7:27, 7:31, 7:41×2, 7:42, 10:24, 11:27, 17:3, 20:31`), where `OLV` reserves `Messiah` exclusively for Greek `Μεσσίας` (`1:41, 4:25`). (`ODV` consistently uses `Messiah` throughout and was left unchanged.)
- **Before:** `His parents said these things because they were afraid of the Judean authorities, for those authorities had already agreed that anyone who confessed him as the Messiah would be expelled from the synagogue.`
- **After:** `His parents said these things because they were afraid of the Judean authorities, for those authorities had already agreed that anyone who confessed him as the Christ would be expelled from the synagogue.`

#### 6. `JHN 9:36` — `OLV` (Duplicate Speech Tag)
- **Greek (SR-GNT):** `Ἀπεκρίθη ἐκεῖνος, “Καὶ τίς ἐστιν,” ἔφη, “κύριε, ἵνα πιστεύσω εἰς αὐτόν;”`
- **Issue:** Awkward double speech verb (`He replied, ... he said,`) in `OLV`. `OAV` retains the literal SR-GNT parenthetical `ἔφη` (`he said`) and the exegetical note documents it; `OLV` should use clean literary English.
- **Before:** `He replied, ‘And who is he, sir,’ he said, ‘so that I may believe in him?’`
- **After:** `He replied, ‘And who is he, sir, so that I may believe in him?’`

---

### `JHN 11` (2 edits)

#### 7. `JHN 11:26` — `OLV` (Pass C Harmonization: `οὐ μὴ ἀποθάνῃ εἰς τὸν αἰῶνα`)
- **Greek (SR-GNT):** `οὐ μὴ ἀποθάνῃ εἰς τὸν αἰῶνα.`
- **Issue:** Awkward literal calque `never die forever`; harmonized to match Pass C `JHN 8:51–52, 10:28`.
- **Before:** `and everyone who lives and believes in me shall never die forever. Do you believe this?’`
- **After:** `and everyone who lives and believes in me shall never die—not for all eternity. Do you believe this?’`

#### 8. `JHN 11:26` — `ODV` (Pass C Harmonization: `οὐ μὴ ἀποθάνῃ εἰς τὸν αἰῶνα`)
- **Greek (SR-GNT):** `οὐ μὴ ἀποθάνῃ εἰς τὸν αἰῶνα.`
- **Issue:** Inconsistent rendering `—not forever`; harmonized to exact Pass C formula `—not for all eternity`.
- **Before:** `and everyone who is alive and puts their trust in me will never truly die—not forever. Do you believe this?’`
- **After:** `and everyone who is alive and puts their trust in me will never truly die—not for all eternity. Do you believe this?’`

---

### `JHN 12` (6 edits)

#### 9. `JHN 12:1` — `OLV` (Duplicate Word Typo)
- **Greek (SR-GNT):** `ὅπου ἦν Λάζαρος, ὃν ἤγειρεν ἐκ νεκρῶν Ἰησοῦς.`
- **Issue:** Accidental dittography (`whom whom`).
- **Before:** `Six days before the Passover, Jesus came to Bethany, where Lazarus was—whom whom Jesus had raised from the dead.`
- **After:** `Six days before the Passover, Jesus came to Bethany, where Lazarus was—whom Jesus had raised from the dead.`

#### 10. `JHN 12:6` — `OLV` (Unidiomatic Phrasal Verb / Lexical Precision: `ἐβάσταζεν`)
- **Greek (SR-GNT):** `καὶ τὸ γλωσσόκομον ἔχων τὰ βαλλόμενα ἐβάσταζεν.`
- **Issue:** `kept taking off what was deposited` is awkward English idiom; `kept pilfering` captures the exact double-entendre of `βαστάζω` (matching `OAV` `[pilfering]` and the exegetical note).
- **Before:** `Now he said this not out of concern for the poor, but because he was a thief; holding the money box, he kept taking off what was deposited in it.`
- **After:** `Now he said this not out of concern for the poor, but because he was a thief; holding the money box, he kept pilfering what was deposited in it.`

#### 11. `JHN 12:13` — `ODV` (Punctuation / Transition After Closing Nested Quote)
- **Greek (SR-GNT):** `“‘Ὡσαννά! Εὐλογημένος ὁ ἐρχόμενος ἐν ὀνόματι Κυρίου’, καὶ ὁ Βασιλεὺς τοῦ Ἰσραήλ!”`
- **Issue:** Missing pause/dash between `!”` and lowercase `yes,`.
- **Before:** `They gathered branches from palm trees and went out to welcome him, shouting over and over, ‘“Hosanna! Blessed is the One who comes in the name of the Lord!” yes, the King of Israel!’`
- **After:** `They gathered branches from palm trees and went out to welcome him, shouting over and over, ‘“Hosanna! Blessed is the One who comes in the name of the Lord!”—yes, the King of Israel!’`

#### 12. `JHN 12:14` — `ODV` (Unidiomatic Mixed Expression)
- **Greek (SR-GNT):** `καθώς ἐστιν γεγραμμένον,`
- **Issue:** `just as Scripture stands written:` is an awkward mixed idiom (blending `Scripture says` and `it stands written`).
- **Before:** `Jesus found a young donkey and sat on it, just as Scripture stands written:`
- **After:** `Jesus found a young donkey and sat on it, just as it stands written in Scripture:`

#### 13. `JHN 12:34` — `OLV` (Book-Wide Glossary Consistency: `Χριστός` → `Christ`)
- **Greek (SR-GNT):** `ὁ Χριστὸς μένει εἰς τὸν αἰῶνα`
- **Issue:** `OLV` drifted to `the Messiah`, diverging from all other `Χριστός` occurrences in John `OLV` (see `JHN 9:22` above). (`ODV` kept as `Messiah`.)
- **Before:** `The crowd therefore answered him, ‘We have heard from the Law that the Messiah remains forever; how then can you say that the Son of Man must be lifted up? Who is this Son of Man?’`
- **After:** `The crowd therefore answered him, ‘We have heard from the Law that the Christ remains forever; how then can you say that the Son of Man must be lifted up? Who is this Son of Man?’`

#### 14. `JHN 12:43` — `ODV` (Subject-Verb Agreement Error)
- **Greek (SR-GNT):** `τὴν δόξαν τοῦ Θεοῦ.`
- **Issue:** Singular subject `glory` paired with plural verb `come`.
- **Before:** `For they loved human praise and glory far more than the glory that come from God.`
- **After:** `For they loved human praise and glory far more than the glory that comes from God.`

---

## Notable Stage-1 Flags Investigated & Intentionally Preserved

- **`JHN 4:6` (`OLV` `just as he was`):** Preserves Johannine `οὕτως` (without further ado / in that very state).
- **`JHN 4:15` (`OLV` `keep crossing over`):** Faithfully renders the rare SR-GNT reading `διέρχομαι` (𝔓⁶⁶, 𝔓⁷⁵, ℵ, B) vs. Byzantine `ἔρχομαι`.
- **`JHN 4:30` (`OAV` `went-out out of`):** Intentional morpheme-level literalism for `ἐξῆλθον ... ἐκ`, not a dittography.
- **`JHN 5:2` (`OLV`/`ODV` `Bethsaida`):** Faithfully renders SR-GNT `Βηθσαϊδά` (𝔓⁶⁶, 𝔓⁷⁵, B) with traditional `Bethesda` parenthetical in `ODV`.
- **`JHN 5:4` and `7:53`:** Confirmed `[[ ... ]]` double-bracketed `byzantine_only` markings in all tiers.
- **`JHN 7:35` (`OLV` `The Judean authorities`):** Contextual match with `7:11, 13, 15, 32` and `glossary.json`.
- **`JHN 11:35` (`OLV` `Jesus burst into tears.`):** Verified intentional ingressive-aorist rendering of NT hapax `ἐδάκρυσεν` (explicitly justified in the exegetical note; also avoids echoing KJV/ESV/NIV `Jesus wept.`).
- **`JHN 12:44` (`OLV` `not in me alone`):** Natural English clarification of Semitic-Greek dialectical negation (`οὐκ ... ἀλλά`).

---

## Verification Summary

| Chapter | Edits | `export_nt.audit_chapter` | Hard Gates |
|---|---:|---|---|
| `JHN 2` | 0 | 0 errors, 0 warnings | PASS |
| `JHN 4` | 2 | 0 errors, 0 warnings | PASS |
| `JHN 5` | 0 | 0 errors, 0 warnings | PASS |
| `JHN 7` | 1 | 0 errors, 0 warnings | PASS |
| `JHN 9` | 3 | 0 errors, 0 warnings | PASS |
| `JHN 11` | 2 | 0 errors, 0 warnings | PASS |
| `JHN 12` | 6 | 0 errors, 0 warnings | PASS |
| **Total** | **14** | **0 errors, 0 warnings** | **ALL PASS** |

Hard gates verified post-edit: JSON validity, zero straight ASCII quotes (`'`/`"`), 100% balanced curly quotes (`‘ ’` / `“ ”`), zero single `[...]` in `OLV`/`ODV` (`[[ ... ]]` exclusively on `byzantine_only` verses `5:4, 7:53`), zero duplicate consecutive words in `OLV`/`ODV`, zero stray markdown italics, zero ASCII papyrus sigla (`P66`/`P75`), `Rule 1` past-tense narrative historical presents in `OLV`, Pass C `—not for all eternity` harmonization in `4:14` and `11:26`, and `Ἰουδαῖοι` glossary adherence.
