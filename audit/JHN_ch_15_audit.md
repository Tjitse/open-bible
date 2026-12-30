# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 15

- **Input Draft:** `translations/nt/JHN/drafts/ch_15.json` (`translator_model`: `Gemini Neon (XHigh)`)
- **Canonical Output:** `translations/nt/JHN/ch_15.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_15.json` (SR-GNT, 27 verses, 499 tokens, 18 Byzantine diffs), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json`, `CHARTER.md`
- **Audit Verdict:** **PASS** (after **19 field edits across 16 verses**, including **2 factual corrections in `exegetical_note`**, emphatic pronoun restoration, `ῥῆμα` and `Spirit of the truth` harmonization, particle restoration, and clean-room rephrasing of ESV/NRSV echoes)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 27 / 27 contiguous (`15:1–27`) |
| Pericope coverage | 2 contiguous pericopes (`P1: 1–17`, `P2: 18–27`) |
| `byzantine_only` flags | PASS (all 27 verses `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches; `end_sq=0`, `end_dq=0`, `bad_depth=0` across all 3 tiers) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `1.00x–2.00x` (avg `1.44x`), OLV `0.92x–1.83x` (avg `1.30x`), ODV `1.09x–2.00x` (avg `1.44x`) |

## 2. Critical Lexical, Theological & Textual Verification
- **`παράκλητος` (`15:26`):** PASS. Locked consistently across Ch. 14–16: `Advocate [Paraclete]` (OAV), `Advocate` (OLV), `Advocate and Helper` (ODV).
- **`πνεῦμα τῆς ἀληθείας` (`15:26`):** PASS. Harmonized OAV across `14:17, 15:26, 16:13` to `the Spirit of the truth` (preserving `τῆς`), with `the Spirit of truth` in OLV/ODV. Asyndetic `Ὅταν` (omits Byz `δέ`) preserved across all 3 tiers.
- **`μένω` chain (11× in Ch. 15: `15:4 [×3], 5, 6, 7 [×2], 9, 10 [×2], 16`):** PASS. Verified exact SR-GNT count (11×) and `remain` fidelity across all occurrences in OAV/OLV (zero stray `remain` elsewhere). Present subjunctive `μένητε` (`15:4`) and `μένῃ` (`15:6`) preserved as `keep-remaining` (OAV).
- **`αἴρει / καθαίρει` (`15:2`):** PASS. Wordplay preserved (`takes it away / cleanses [prunes]` OAV; `takes away / prunes clean` OLV; `cuts away / trims clean` ODV), bridging cleanly to `καθαροί` (`clean`) in `15:3`. Clarified `15:2` note that `καθαίρω` is a **Johannine** hapax (Heb 10:2 v.l. `κεκαθαρμένους`).
- **`ἀγαπάω / φιλέω` (`15:9, 12, 17` vs. `15:19`):** PASS. `ἀγαπάω` rendered `love`; imperfect `ἐφίλει` (`15:19`) rendered `would have-affection-for` (OAV), `would cherish` (OLV), `would love you dearly` (ODV) per glossary `#34`.
- **`λόγος / ῥῆμα` (`15:3, 20, 25` vs. `15:7`):** PASS. `λόγος` rendered `word` (OAV/OLV); `ῥήματα` (`15:7`) harmonized to `utterances` in OAV (matching `14:10`).
- **`ἀληθινός` (`15:1`), `μαρτυρέω` (`15:26–27`), `ἀρχή` (`15:27`), `δοῦλος / φίλος` (`15:13–15, 20`), `δοξάζω` (`15:8`):** PASS. All glossary entries verified.
- **Key SR-GNT vs. Byzantine checks confirmed:** `15:2` `καρπὸν πλείονα φέρῃ`; `15:4` `μένητε` (pres. subj.); `15:6` `μένῃ` (pres. subj.); `15:7` `αἰτήσασθε` (aor. mid. impv., not Byz future `αἰτήσεσθε`); `15:8` `γένησθε` (aor. mid. subj., not Byz future `γενήσεσθε`); `15:9` `κἀγὼ ὑμᾶς ἠγάπησα`; `15:10` `τοῦ Πατρὸς τὰς ἐντολὰς` (omits Byz `μου`); `15:11` `ᾖ` (not Byz `μείνῃ`); `15:14` `ἃ`; `15:15` `Οὐκέτι λέγω ὑμᾶς δούλους`; `15:20` verbatim `13:16` maxim verified; `15:21` `εἰς ὑμᾶς`; `15:22, 24` Koine `εἴχοσαν`; `15:24` aorist `ἐποίησεν` (not Byz perfect `πεποίηκεν`); `15:25` `ὁ ἐν τῷ νόμῳ αὐτῶν γεγραμμένος`; `15:26` asyndetic `Ὅταν ἔλθῃ`.

## 3. Itemized Audit Changes (19 Field Edits Across 16 Verses)

| Verse | Tier(s) | Issue Found | Fix Applied |
|---|---|---|---|
| **15:2** | Note | Imprecise unqualified claim `NT hapax legomenon καθαίρει` (Heb 10:2 reads `κεκαθαρμένους` in critical texts) | `Johannine hapax legomenon καθαίρει (elsewhere in the NT only Heb 10:2 v.l., κεκαθαρμένους)` |
| **15:3** | OAV | Muted emphatic `ὑμεῖς` | `Already you yourselves are clean` |
| **15:4** | OLV | `on the vine` weakened parallel with `ἐν τῇ ἀμπέλῳ` / `in me` | `...unless it remains in the vine,` |
| **15:7** | OAV, OLV | OAV used `spoken-words` vs. `14:10` `utterances` for `ῥήματα`; OLV used archaic `shall come to pass` | OAV: `and my utterances remain in you,`; OLV: `...and it will come about for you.` |
| **15:8** | OLV | Verbatim ESV (`By this my Father is glorified, that you bear much fruit and so prove ... to be my disciples`); flattened pres. subj. `φέρητε` | `In this my Father is glorified: that you go on bearing abundant fruit, and so become my disciples.` |
| **15:13** | OAV | Added unattested `own` (`τὴν ψυχὴν αὐτοῦ`) | `...lay-down his life [soul]` |
| **15:14** | OLV | Muted emphatic `ἐγὼ` | `...if you practice the things I myself command you.` |
| **15:15** | ODV | Added unattested `my` before `servants` (`δούλους` anarthrous) and premature `openly` (`παρρησία` echo) | `I am no longer calling you servants... Instead, I have called you friends, because I have made known to you everything I heard from my Father.` |
| **15:16** | ODV | Redundant `lasting` before `—fruit that remains—` | `...produce fruit—fruit that remains—` |
| **15:18** | Note | **Factual count error:** SR-GNT has `7×` `μισέω` in `15:18–25` (`18 [×2], 19, 23 [×2], 24, 25`), not `8×` | `(μισέω, 7× in vv. 18–25)` |
| **15:19** | OLV, ODV | OLV muted emphatic `ἐγὼ`; ODV dropped adversative `δὲ` | OLV: `...but I myself chose you out of the world,`; ODV: `Yet because you do not belong to the world—` |
| **15:21** | ODV | Dropped adversative `Ἀλλὰ` | `Yet they will do all of this against you` |
| **15:24** | OLV | Close to ESV (`the works that no one else did`) | `Had I not done among them the works that no other performed,` |
| **15:25** | ODV | `Scripture` flattened pointed irony of `ὁ νόμος αὐτῶν` | `...recorded in their own Law:` |
| **15:26** | OAV, OLV | OAV harmonized `τὸ Πνεῦμα τῆς ἀληθείας` with `14:17` & `16:13`; OLV muted emphatic `ἐγὼ` | OAV: `—the Spirit of the truth,`; OLV: `...whom I myself will send to you from the Father—` |
| **15:27** | OAV | Muted emphatic `ὑμεῖς` | `And you yourselves also bear-witness,` |
