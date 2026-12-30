# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 8

- **Input Draft:** `translations/nt/JHN/drafts/ch_08.json` (`translator_model`: `Gemini Neon (XHigh)`)
- **Canonical Output:** `translations/nt/JHN/ch_08.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_08.json` (SR-GNT, 59 verses, 907 tokens, 36 Byzantine diffs, 11 `byzantine_only` verses), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json` (`VAR-7.53-8.11` incl. `PA.csv` lacunae, `VAR-8.59`), `CHARTER.md`
- **Audit Verdict:** **PASS** (after **8 targeted field edits across 8 verses** addressing an ESV verbatim echo in `8:50`, a misleading loaded adjective in `8:41` ODV, `πᾶς ὁ λαός` fidelity in `8:2` ODV, articular `ὁ μαρτυρῶν` in `8:18` OLV, `Deut 22:22–24` precision in `8:5`, and minor diction/cadence tightening in `8:44, 46, 57`)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 59 / 59 contiguous (`8:1–59`) |
| Pericope coverage | 6 contiguous pericopes (`P1: 1–11`, `P2: 12–20`, `P3: 21–30`, `P4: 31–38`, `P5: 39–47`, `P6: 48–59`) |
| `byzantine_only` flags & `[[ ... ]]` wrapping | PASS (`8:1–11`: all 11 `byzantine_only: true` and wrapped in `[[...]]` across OAV, OLV, ODV; `8:12–59`: all 48 `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches / 0 unclosed multi-verse quotes across all 3 tiers) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `0.89x–2.14x` (avg `1.28x`), OLV `0.88x–2.29x` (avg `1.30x`), ODV `0.94x–2.29x` (avg `1.42x`; `8:1–11` checked against `byzantine_text.split()`) |
| Glossary `#N` citation accuracy (vs. 64-entry `glossary.json`) | PASS (30 / 30 accurate in draft and canonical output) |

## 2. Critical Variant, `PA.csv` Lacuna, Structural & Glossary Verification
- **`VAR-7.53-8.11` (John 8:1–11, Pericope Adulterae):** PASS.
  - All 11 verses set `byzantine_only: true`, wrap **all three tiers** in double square brackets `[[...]]`, and explicitly note omission from the earliest manuscripts (`P66, P75, ℵ, B`) in `exegetical_note`.
  - **All 4 `PA.csv` lacunae restored with unbroken Greek clauses & bracketed transparency in OAV:**
    - **8:4 (`αὐτοφώρῳ`):** `[[they said to him, ‘Teacher, this [woman] we found in [the very act] committing adultery.]]` — documents dropped `αὐτοφώρῳ` in `exegetical_note`.
    - **8:5 (`Μωϋσῆς` and `;`):** `[[Now in our Law [Moses] commanded to stone such [women]; you therefore, what do you say?’]]` — documents dropped `Μωϋσῆς` and `;` in `exegetical_note`.
    - **8:9 (`ἐξήρχοντο ... μόνος ὁ Ἰησοῦς`):** `[[And they, having heard, [were going out] one by one, having begun from the older [ones] unto the last; and [Jesus alone] was left-behind, and the woman being in [the] midst.]]` — documents both stripped clauses and `οὖσα` vs. `ἑστῶσα` in `exegetical_note`.
    - **8:10 (`εἰσὶν [οἱ κατήγοροί σου]`):** `[[Now Jesus, having straightened-up, saw her and said, ‘Woman, where [are your accusers]? Did no one condemn you?’]]` — documents `μ5` (`ποῦ εἰσιν;`) vs. `μ6/μ7/TR` (`ποῦ εἰσιν ἐκεῖνοι οἱ κατήγοροί σου;`) in `exegetical_note`.
- **`VAR-8.59` (John 8:59):** PASS. All three tiers follow SR-GNT’s abrupt ending (`ἐξῆλθεν ἐκ τοῦ ἱεροῦ`) with zero trace of the Byzantine/Luke 4:30 expansion (`διελθὼν διὰ μέσου αὐτῶν· καὶ παρῆγεν οὕτως`). `exegetical_note` accurately documents `P66, P75, ℵ*, B, D, W` vs. `ℵ^ca, A, C, L, Θ, Ψ, 𝔐`, Luke 4:30, and the bridge into John 9:1.
- **`ἐγώ εἰμι` declarations (8:12, 18, 24, 28, 58) & `γενέσθαι` vs. `ἐγώ εἰμι` (8:58):** PASS.
  - `8:12`: `I am the light of the world` (all 3 tiers).
  - `8:18`: `I am the [one] bearing-witness` (OAV) / `I am the one bearing witness` (OLV, tightened) / `I am the one testifying` (ODV).
  - `8:24`: Absolute `that I am` (all 3 tiers; no supplied `he`).
  - `8:28`: Absolute `that I am` (all 3 tiers; no supplied `he`), preserving `lift up` (`ὑψώσητε`) and `Son of Man`.
  - `8:58`: Explicit `εἰμί / γίνομαι` antithesis (`came-to-be, I am` / `came into being, I am` / `came into existence, I am`), preserving timeless present `I am` (never `I was`).
- **Key SR-GNT vs. Byzantine checks confirmed:** `8:12` `ἐλάλησεν ὁ Ἰησοῦς ... μοι`; `8:14` disjunctive `ἢ` (`or`), aor. `ἦλθον` vs. pres. `ἔρχομαι`; `8:16` `ἀληθινή` (glossary `#9`) vs. Byz `ἀληθής`; `8:19` `ἂν ᾔδειτε`; `8:20, 21` omit `ὁ Ἰησοῦς`; `8:21` singular `ἁμαρτίᾳ` vs. `8:24` plural `ἁμαρτίαις`; `8:23` imperfect `ἔλεγεν`, chiastic `τούτου τοῦ κόσμου ... τοῦ κόσμου τούτου`; `8:25` crux `Τὴν ἀρχὴν ὅ τι καὶ λαλῶ ὑμῖν;` faithfully translated and all 3 construals documented; `8:26` `λαλῶ`; `8:28` absolute `ὁ Πατὴρ` (no `μου`); `8:29` omits `ὁ πατήρ`; `8:33` `πρὸς αὐτόν`; `8:34` retains `τῆς ἁμαρτίας`; `8:38` `Ἃ ... ἃ`, `ἑώρακα παρὰ τῷ Πατρὶ` (no `μου`), `ἠκούσατε παρὰ τοῦ πατρὸς` (no `ὑμῶν`, NOT Byz `ἑωράκατε`); `8:39` `εἶπαν`, mixed conditional `Εἰ τέκνα ... ἐστε, ... ἐποιεῖτε`; `8:42` omits `οὖν`, preserves all 4 verbs (`ἐξῆλθον`, `ἥκω`, `ἐλήλυθα`, `ἀπέστειλεν`); `8:44` smooth-breathing perf. `οὐκ ἔστηκεν`; `8:46` omits `δέ`; `8:48` omits `οὖν`, `εἶπαν`; `8:51` `τὸν ἐμὸν λόγον`, `εἰς τὸν αἰῶνα`; `8:52` omits `οὖν`, nested quote closed correctly across `8:52–53`; `8:53` omits 2nd `σύ`; `8:54` aor. subj. `δοξάσω`, `ἡμῶν` (`our God`); `8:55` `κἂν`, `ὅμοιος ὑμῖν`, `οὐκ ἐγνώκατε` vs. 3× `οἶδα`; `8:57` `Ἀβραὰμ ἑώρακας;`; `8:58` omits `ὁ`.
- **Locked Johannine lemmas verified:** `λόγος` (`#1`), `ἀρχή` (`#2`), `εἰμί / γίνομαι` (`#3`), `ζωή` (`#4`), `φῶς / σκοτία` (`#5`), `μαρτυρία / μαρτυρέω` (`#7`), `πιστεύω` (`#8`, contrasting `εἰς αὐτόν` in `8:30` vs. dative `πεπιστευκότας αὐτῷ` in `8:31`), `ἀληθινός` (`#9`) vs. `ἀληθής` (`#33`), `κόσμος` (`#10`), `γινώσκω / οἶδα` (`#11`), `σάρξ` (`#14`), `δόξα` (`#16`), `Ἰουδαῖος` (`#21`, register distinction preserved across `8:22, 48, 52, 57` vs. ordinary Jewish hearers `8:31`), `μένω` (`#23`), `ἀκολουθέω` (`#24`), `υἱὸς τοῦ ἀνθρώπου` (`#26`), `ἐγώ εἰμι` (`#28`), `αἰών` (`#29`), `ὑψόω` (`#36`), `ὥρα` (`#37`), `δοξάζω` (`#38`), `μαθητής` (`#41`), `ἀμὴν ἀμήν` (`#42`), `τηρέω` (`#47`), `πέμπω / ἀποστέλλω` (`#48`), `θεωρέω` (`#49`), `ἔργον` (`#50`), `ἁμαρτία` (`#56`), `δοῦλος` (`#57`), `λαλέω / λέγω` (`#60`), `γράφω` (`#61`), `πατήρ` (`#62`), `υἱός / τέκνον` (`#63`, strict distinction `σπέρμα` `8:37` vs. `τέκνα` `8:39` vs. `Υἱός` `8:35–36`).

## 3. Itemized Audit Changes (8 Field Edits Across 8 Verses)

| Verse | Field | Issue Found | Fix Applied |
|---|---|---|---|
| **8:2** | ODV | Weakened Lukan catchphrase `πᾶς ὁ λαός` to `crowds of people` | `[[At first light Jesus returned to the temple grounds, where all the people kept gathering around him. He sat down and began to teach them.]]` |
| **8:5** | Note | Imprecise Torah citation wording (`Deut 22:22–24 (which prescribes stoning specifically for a betrothed virgin)`) | `Under Lev 20:10 and Deut 22:22–24 (with Deut 22:23–24 specifying stoning for a betrothed virgin),` |
| **8:18** | OLV | Indefinite `I am one who bears witness` missed articular `ὁ μαρτυρῶν` and echoed ESV phrasing | `I am the one bearing witness concerning myself, and the Father who sent me bears witness concerning me.’` |
| **8:41** | ODV | Added loaded Johannine keyword `true` (`your true father`) | `No, you are doing the deeds of your own father.’` |
| **8:44** | ODV | Over-intensified `θέλετε` (`eager to carry out`) | `and you want to carry out your father’s desires.` |
| **8:46** | ODV | Supplied `And` where SR-GNT omits `δέ` after `Εἰ` | `Can any of you prove me guilty of a single sin? If what I am telling you is the truth, why do you refuse to trust me?` |
| **8:50** | OLV | **10-word verbatim ESV echo** (`there is One who seeks it, and he is the judge.`) | `Yet I do not seek my own glory; there is One who seeks it and who passes judgment.` (also closer to present participle `κρίνων`) |
| **8:57** | OLV | Tightened cadence closer to fronted Greek word order (`Πεντήκοντα ἔτη οὔπω ἔχεις`) | `So the Judean authorities said to him, ‘Not yet fifty years old, and have you seen Abraham?’` |

## 4. Verification
Validated `translations/nt/JHN/ch_08.json` programmatically with Python (`apply_audit_ch78.py` and `stats_ch78.py`): **0 errors**, **0 ratio warnings**, **0 straight quotes**, **0 quote/bracket imbalances**, **100% `PA.csv` lacuna coverage**, **100% glossary citation accuracy**.
