# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 16

- **Input Draft:** `translations/nt/JHN/drafts/ch_16.json` (`translator_model`: `Gemini Neon (XHigh)`)
- **Canonical Output:** `translations/nt/JHN/ch_16.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_16.json` (SR-GNT, 33 verses, 578 tokens, 21 Byzantine diffs), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json`, `CHARTER.md`
- **Audit Verdict:** **PASS** (after **23 field edits across 19 verses**, including **1 factual fix in `16:17` note**, historical present restoration, verbal aspect & voice accuracy, particle preservation, `ἀναγγέλλω` harmonization across `16:13–15`, and clean-room rephrasing of ESV/NRSV/KJV echoes)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 33 / 33 contiguous (`16:1–33`) |
| Pericope coverage | 3 contiguous pericopes (`P1: 1–15`, `P2: 16–24`, `P3: 25–33`) |
| `byzantine_only` flags | PASS (all 33 verses `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches; `end_sq=0`, `end_dq=0`, `bad_depth=0` across all 3 tiers) |
| Historical-present `Λέγουσιν` in OLV | 0 flattened misses (`16:29` restored to `say`) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `1.17x–2.50x` (avg `1.60x`), OLV `1.12x–2.17x` (avg `1.51x`), ODV `1.36x–2.36x` (avg `1.65x`) |

## 2. Critical Lexical, Theological & Textual Verification
- **`παράκλητος` (`16:7`):** PASS. Locked consistently across `14:16, 14:26, 15:26, 16:7`: `Advocate [Paraclete]` (OAV), `Advocate` (OLV), `Advocate and Helper` (ODV).
- **`πνεῦμα τῆς ἀληθείας` (`16:13`):** PASS. Consistent with `14:17` and `15:26`: `the Spirit of the truth` (OAV), `the Spirit of truth` (OLV/ODV). SR-GNT future indicative `ἀκούσει` (`will hear`, not Byz subj. `ἂν ἀκούσῃ`) now honored in both OAV and OLV.
- **`ἐλέγχω` (`16:8`):** PASS. Forensic courtroom breadth preserved (`will convict [expose]` OAV; `will expose and convict` OLV; `will confront the world and lay bare its guilt` ODV), unpacked cleanly across `μέν ... δέ ... δέ` (`16:9–11`; restored `δέ` in OLV `16:10`).
- **`παροιμία / παρρησία` (`16:25, 29`):** PASS. Contrasted cleanly across all three tiers (`figures-of-speech [veiled sayings] / plainly [openly]` OAV; `veiled figures / openly and plainly` OLV; `veiled imagery / riddles or imagery / plainly and clearly` ODV), matching glossary `#39`. SR-GNT `ἐν παρρησίᾳ` (`16:29`) preserved in OAV.
- **`φιλέω` (`16:27 [×2]`):** PASS. `has-affection-for [loves] / have-had-affection-for [loved]` (OAV) and `loves you dearly / have loved me dearly` (OLV/ODV), matching glossary `#34` (`ἀγαπάω` 0× in Ch. 16).
- **`εἰρήνη / θλῖψις / νενίκηκα` (`16:33`, linked to `θλίψεως` in `16:21`):** PASS. `peace` / `tribulation [pressure]` / `have conquered` (OAV), `possess peace` / `bear tribulation` / `I myself have conquered` (OLV), `deep peace` / `crushing pressure and hardship` / `already won the victory` (ODV). Present indicative `ἔχετε` (`you have / bear / endure`) and emphatic `ἐγὼ` preserved; `θλίψεως` in `16:21` OAV linked explicitly via `tribulation [anguish]`.
- **Key SR-GNT vs. Byzantine checks confirmed:** `16:4` retains `αὐτῶν` after `ἡ ὥρα`; `16:7` omits Byz `ἐγὼ` in second condition; `16:10` omits Byz `μου` after `Πατέρα`; `16:13` `εἰς τὴν ἀλήθειαν πᾶσαν` & `ὅσα ἀκούσει`; `16:14` `λήμψεται`; `16:16` `οὐκέτι` & omits Byz `ὅτι ὑπάγω πρὸς τὸν πατέρα`; `16:17` `Εἶπαν`, `οὐ`, omits Byz `Ἐγώ`; `16:19` asyndetic anarthrous `Ἔγνω Ἰησοῦς`; `16:20` asyndetic second `ὑμεῖς` (23rd `Ἀμὴν, ἀμὴν` verified); `16:22` present `αἴρει`; `16:23` `ἄν τι` (24th `Ἀμὴν, ἀμὴν` verified); `16:24` `λήμψεσθε`; `16:25` asyndetic `ἔρχεται ὥρα` & `ἀπαγγελῶ`; `16:27` anarthrous `παρὰ Θεοῦ`; `16:29` omits Byz `αὐτῷ` & retains `ἐν`; `16:31` anarthrous `Ἰησοῦς`; `16:32` omits Byz `νῦν` & reads `κἀμὲ`.

## 3. Itemized Audit Changes (23 Field Edits Across 19 Verses)

| Verse | Tier(s) | Issue Found | Fix Applied |
|---|---|---|---|
| **16:1** | OLV | `fall away` echoed ESV while softening passive `σκανδαλισθῆτε` | `‘I have spoken these things to you lest you be caused to stumble.` |
| **16:2** | OLV, ODV | OLV narrowed `λατρεία` to `sacred worship`; ODV changed anarthrous `ὥρα` to `the hour` and added unattested `honestly` | OLV: `...offering sacred service to God.`; ODV: `...an hour is coming when anyone who puts you to death will think he is presenting a holy sacrifice to God.` |
| **16:3** | OLV, ODV | OLV turned aorist `οὐκ ἔγνωσαν` into English perfect + unattested `never`; ODV added unattested `never` | OLV: `...because they did not know the Father, nor me.`; ODV: `...because they have not truly known either the Father or me.` |
| **16:4** | OLV, ODV | OLV dropped `δὲ` and echoed ESV/NRSV verbatim; ODV dropped `Ἀλλὰ` and `δὲ` | OLV: `Now these things I did not tell you from the beginning, because I was with you.`; ODV: `Yet I have spoken of all this beforehand ... Now I did not mention these things to you from the very beginning,` |
| **16:10** | OLV | Dropped `δέ` (`μέν ... δέ ... δέ` symmetry across vv. 9–11) | `and regarding righteousness, because I am departing` |
| **16:13** | OLV | Verbatim ESV (`on his own authority`) and softened SR-GNT future `ἀκούσει` | `For he will not speak from himself; rather, whatever he will hear he will speak,` |
| **16:14** | OLV | Shifted `ἀναγγελεῖ` to `make it known`, breaking chain with `16:13` (`declare`) | `...and will declare it to you.` |
| **16:15** | OLV | Shifted `ἀναγγελεῖ` to `make it known`, breaking chain with `16:13–14` (`declare`) | `...and will declare it to you.` |
| **16:17** | Note | **Factual error:** Judas departed in `13:30`; discourse addresses the eleven, not `the Twelve` (aligns with `14:1` & `15:3` notes) | `shows a hushed aside among the eleven` |
| **16:19** | OLV | `eager` over-intensified imperfect `ἤθελον` | `Jesus perceived that they were wishing to question him,` |
| **16:20** | OLV | Passive `will be turned into joy` misrepresented middle `γενήσεται` | `...yet your very sorrow will become joy.` |
| **16:21** | OAV | `affliction` obscured lexical link from `θλίψεως` to `θλῖψιν` in `16:33` | `...does she remember the tribulation [anguish]` |
| **16:22** | ODV | Dropped inferential `οὖν` | `So in the same way, you are aching with grief right now.` |
| **16:24** | OLV | Archaic `shall` and KJV/ESV echo (`Ask, and you shall receive`); flattened pres. impv. `Αἰτεῖτε` | `Keep asking, and you will receive,` |
| **16:25** | ODV | `Yet the hour` implied omitted Byz `ἀλλ’` and definite article | `An hour is coming when I will no longer use riddles` |
| **16:26** | OLV | Muted emphatic `ἐγὼ` | `...that I myself will petition the Father on your behalf,` |
| **16:29** | OLV | Flattened historical present `Λέγουσιν` | `His disciples say,` |
| **16:32** | OLV | Verbatim ESV (`Yet I am not alone, for the Father is with me.`) | `Still, I am not alone, because the Father is at my side.` |
| **16:33** | OLV, ODV | OLV muted emphatic `ἐγὼ`; ODV added unattested `this` (`Ἐν τῷ κόσμῳ`, no `τούτῳ`) | OLV: `—I myself have conquered the world.’`; ODV: `In the world you endure crushing pressure` |
