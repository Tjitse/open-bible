# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 20

- **Input Draft:** `translations/nt/JHN/drafts/ch_20.json` (`translator_model`: `Gemini Neon (XHigh)`)
- **Canonical Output:** `translations/nt/JHN/ch_20.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_20.json` (SR-GNT, 31 verses, 617 tokens, 16 Byzantine diffs), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json` (`VAR-20.31`), `CHARTER.md`
- **Audit Verdict:** **PASS** (after **25 field edits across 19 verses**, including **1 factual fix in `20:1` note**, clean-room rephrasing of ESV/NRSV/NASB/NIV echoes across OLV/ODV, OAV harmonization of `παρακύπτω` and `ἐνεφύσησεν`, particle restoration, and Greek aorist/perfect/imperfect aspect precision)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 31 / 31 contiguous (`20:1–31`) |
| Pericope coverage | 5 contiguous pericopes (`P1: 1–10`, `P2: 11–18`, `P3: 19–23`, `P4: 24–29`, `P5: 30–31`) |
| `byzantine_only` flags | PASS (all 31 verses `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches; `end_sq=0`, `end_dq=0`, `bad_neg=0` across all 3 tiers; multi-verse quote `20:22–23` balanced) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `0.90x–2.18x` (avg `1.29x`), OLV `0.90x–2.00x` (avg `1.26x`), ODV `0.83x–2.22x` (avg `1.30x`) |

## 2. Critical Lexical, Theological & Textual Verification
- **`VAR-20.31` (`20:31`):** PASS. SR-GNT present active subjunctive `πιστεύητε` (token 5, `P66^vid, ℵ*, B, Θ, 0250, 892`, matching `19:35`) honored across all three tiers (`may continue-believing [or: believe]` OAV; `may go on believing` OLV; `may continue to trust` ODV). Contrast with Byzantine aorist subjunctive `πιστεύσητε` (`ℵ^2, A, C, D, K, L, W, Δ, Ψ, f1, f13, 𝔐`) accurately documented in `exegetical_note`.
- **Three-verb seeing progression (`20:1, 5 → 20:6 → 20:8`):** PASS. `βλέπει` (`sees` OAV / `saw` OLV, `20:1, 5`) → `θεωρεῖ` (`beholds [observes]` OAV / `observed` OLV, `20:6`; also `20:12, 14` `beholds/beheld`) → `εἶδεν` (`saw` OAV / `saw—and believed` OLV, `20:8`).
- **`Μή μου ἅπτου` (`20:17`):** PASS. Present middle imperative prohibiting ongoing/attempted clinging rendered accurately across all tiers (`Do not keep-clinging to me` OAV; `Do not keep clinging to me` OLV; `Do not keep holding me back` ODV). SR-GNT `πρὸς τὸν Πατέρα` (without Byz `μου`) honored.
- **`ἐνεφύσησεν` (`20:22`):** PASS. OAV refined from `breathed-in [on them]` (potentially misreadable as inhaling) to `breathed-upon [them]`; anarthrous `Πνεῦμα Ἅγιον` preserved (`Holy Spirit`) in OAV.
- **`Ὁ Κύριός μου καὶ ὁ Θεός μου!` (`20:28`):** PASS. Asyndetic SR-GNT opening (no Byz `Καί`) and direct address (`to him`) preserved verbatim across tiers.
- **Locked Johannine lemmas verified:** `σκοτία` (`20:1`), `φιλέω` (`20:2` `ἐφίλει`), `ἀκολουθέω` (`20:6`), `νεκρός` (`20:9`), `Ἰουδαῖος` (`20:19` `Judeans [Jewish authorities]` / `Judean authorities` / `Jewish religious leaders`), `εἰρήνη` (`20:19, 21, 26`), `ἀποστέλλω / πέμπω` (`20:21` `has sent-forth [commissioned] ... send`), `πνεῦμα` (`20:22`), `ἁμαρτία` (`20:23`), `πιστεύω` (`20:8, 25, 29, 31`), `σημεῖον` (`20:30`), `γράφω` (`20:30–31`), `ζωή` (`20:31`), `ὄνομα` (`20:31`).
- **Additional SR-GNT vs. Byzantine checks confirmed:** `20:6` ascensive `καὶ`; `20:10` `πρὸς αὑτούς`; `20:11` dative `πρὸς τῷ μνημείῳ`; `20:14` asyndetic `Ταῦτα`; `20:15` anarthrous `Ἰησοῦς`; `20:16` `Μαριάμ` and `Ἑβραϊστί`; `20:18` `Μαριάμ`, `ἀγγέλλουσα`, 1st-pers. `Ἑώρακα`; `20:19` omits `τῶν` and `συνηγμένοι`; `20:20` omits `αὐτοῦ`; `20:23` perfect passives `ἀφέωνται / κεκράτηνται`; `20:24` anarthrous `Ἰησοῦς`; `20:25` vernacular `μου τὴν χεῖραν`; `20:28` asyndetic `Ἀπεκρίθη`.

## 3. Itemized Audit Changes (25 Field Edits Across 19 Verses)

| Verse | Tier(s) | Issue Found | Fix Applied |
|---|---|---|---|
| **20:1** | OLV, Note | OLV `removed from the tomb` echoed NRSV/NIV and blurred `αἴρω`; Note wrongly grouped `13:30` under `σκοτία` (`13:30` uses `νύξ`) | OLV: `saw the stone lifted away from the tomb.`; Note: `(cf. 1:5; 6:17; 12:35, 46; and νύξ in 13:30)` |
| **20:2** | OLV | Near-verbatim ESV/NRSV echo (`They have taken the Lord out of the tomb, and we do not know where they have laid him.`); Greek has aorists `Ἦραν / ἔθηκαν` | `So she ran and came to Simon Peter and to the other disciple, whom Jesus loved dearly, and said to them, ‘They took the Lord from the tomb, and we do not know where they placed him.’` |
| **20:3** | OLV, ODV | OLV `headed` flattened descriptive imperfect `ἤρχοντο`; ODV `At once` imported unattested `εὐθύς` instead of inferential `οὖν` | OLV: `Then Peter and the other disciple went out and were making their way toward the tomb.`; ODV: `So Peter and the other disciple went out and hurried toward the tomb.` |
| **20:5** | OAV, OLV | OAV `having-stooped-in` diverged from `20:11`; OLV dropped initial `Καὶ` and echoed ESV (`saw the linen cloths lying there, but he did not go in`) | OAV: `having-stooped-down [to look in]`; OLV: `And stooping down to look inside, he saw the linen wrappings lying there; however, he did not enter.` |
| **20:6** | OLV | Unattested `straight` before `into the tomb` | `and stepped into the tomb.` |
| **20:7** | OLV | Unattested `neatly` (reserved for ODV); `in a place by itself` avoided | `but rolled up apart in a place of its own.` |
| **20:8** | OLV | Minor ESV cadence echo (`and he saw and believed`) | `he saw—and believed.` |
| **20:9** | OLV | Near-verbatim ESV echo (`For as yet they had not understood the Scripture, that he must rise from the dead.`) | `For they had not yet grasped the Scripture, that it was necessary for him to rise from the dead.` |
| **20:11** | OAV, OLV | OAV harmonized `παρέκυψεν` with `20:5`; OLV `And as she wept` masked inferential `οὖν` | OAV: `she stooped-down [to look] into the tomb,`; OLV: `So as she wept,` |
| **20:13** | OLV | Verbatim ESV match (`They said to her... They have taken away my Lord, and I do not know where they have laid him.`); aligned aorists `ἦραν / ἔθηκαν` with `20:2` | `They asked her, ‘Woman, why are you weeping?’ She said to them, ‘Because they took my Lord away, and I do not know where they placed him.’` |
| **20:15** | OLV | Verbatim ESV match (`Jesus said to her, “Woman, why are you weeping? Whom are you seeking?” Supposing him to be the gardener...`); restored emphatic `σὺ / κἀγὼ` | `Jesus asked her, ‘Woman, why are you weeping? Whom do you seek?’ Mistaking him for the gardener, she said to him, ‘Sir, if you are the one who carried him off, tell me where you placed him, and I myself will take him away.’` |
| **20:17** | OLV | `Stop clinging to me` echoed NASB; restored `δὲ` (`Rather`) and `καὶ` before `my God` | `Jesus said to her, ‘Do not keep clinging to me, for I have not yet ascended to the Father. Rather, go to my brothers and tell them, “I am ascending to my Father and your Father, and to my God and your God.”’` |
| **20:18** | Note | Imprecise phrasing `the NT hapax participle ἀγγέλλουσα` | `the NT hapax verb ἀγγέλλω (participle ἀγγέλλουσα)` |
| **20:22** | OAV, OLV | OAV `breathed-in [on them]` risked English "inhaled" ambiguity; OLV echoed ESV (`And when he had said this, he breathed on them and said to them`) | OAV: `he breathed-upon [them]`; OLV: `Having spoken this, he breathed upon them and said, ‘Receive the Holy Spirit.` |
| **20:23** | OLV, ODV | OLV tightened cadence from ESV phrasing; ODV `withhold forgiveness from anyone` echoed ESV | OLV: `If you forgive anyone’s sins, they stand forgiven them; if you retain anyone’s, they stand retained.’`; ODV: `whenever you retain anyone’s sins, they remain retained.’` |
| **20:24** | OLV | Close ESV phrasing and dropped `δὲ` / `Didymus` | `Thomas, however, one of the Twelve—called Didymus, the Twin—was not with them when Jesus came.` |
| **20:25** | OLV | Verbatim ESV echo (`Unless I see in his hands the mark of the nails...`) | `Yet he answered them, ‘Unless I see the imprint of the nails in his hands, and put my finger into the imprint of the nails, and put my hand into his side, I will surely not believe.’` |
| **20:29** | OLV | `you have come to believe` softened perfect `πεπίστευκας` into ingressive aorist | `Jesus said to him, ‘Because you have seen me, you have believed. Blessed are those who did not see and yet believed.’` |
| **20:30** | OLV | Close ESV echo; restored `μὲν οὖν` (`indeed`) and concrete `ἐνώπιον` (`in the sight of`) | `Jesus indeed performed many other signs in the sight of his disciples that are not written in this book;` |
