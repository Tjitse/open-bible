# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 4

- **Input Draft:** `translations/nt/JHN/drafts/ch_04.json` (`translator_model`: `Gemini Carbon (Medium)`)
- **Canonical Output:** `translations/nt/JHN/ch_04.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_04.json` (SR-GNT, 54 verses), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json`, `CHARTER.md`
- **Audit Verdict:** **PASS** (after 23 itemized fixes across 18 verses)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 54 / 54 contiguous (`4:1–54`) |
| Pericope coverage | 4 pericopes covering `4:1–54` (`P1: 1–26`, `P2: 27–38`, `P3: 39–42`, `P4: 43–54`) |
| `byzantine_only` flags | PASS (0 Byzantine-only verses in Ch. 4) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, notes, and pericope titles |
| Balanced brackets `[ ]`, parens `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches / 0 unclosed multi-verse quotes) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | `0.82x–1.88x` (avg OAV `1.22x`, OLV `1.23x`, ODV `1.27x`) |

## 2. Glossary & Textual Fidelity Verification
- Locked Johannine lemmas verified across all 54 verses: `ὕδωρ` (`#44`, vv. 7, 10–11, 13–15, 46), `ἀληθινός` (`#9`, vv. 23, 37), `ἐγώ εἰμι` (`#28`, v. 26), `ὥρα / νῦν` (`#37`, vv. 6, 21, 23, 52–53), `σημεῖον` (`#27`, vv. 48, 54), `πέμπω / ἀποστέλλω` (`#48`, vv. 34, 38), `Ἰουδαῖος` (`#21`, vv. 9, 22 — covenantal/ethnic register), `μένω` (`#23`, v. 40), `λόγος` (`#1`, vv. 37, 39, 41, 50), `πιστεύω` (`#8`, vv. 21, 39, 41–42, 48, 50, 53), `πνεῦμα` (`#31`, vv. 23–24), `θεωρέω` (`#49`, v. 19), `θεάομαι` (`#17`, v. 35), `ἑορτή` (`#54`, v. 45), `δοῦλος` (`#57`, v. 51).
- Key SR-GNT vs. Byzantine divergences verified: `4:1` `ὁ Κύριος`, `4:3` `πάλιν`, `4:7/9/10` `πεῖν`, `4:14` `διψήσει`, `4:15` `διέρχομαι`, `4:16` omits `ὁ Ἰησοῦς`, `4:21` `Πίστευέ μοι, γύναι`, `4:27` imperfect `ἐθαύμαζον`, `4:31` omits `δέ`, `4:34` `ποιήσω`, `4:36` omits both `καί`, `4:39` `ἅ`, `4:42` omits `ὁ χριστός`, `4:43` concise clause, `4:45` `ὅσα`, `4:46` `Καφαρναούμ` / omits `ὁ Ἰησοῦς`, `4:50` asyndeton / `ὃν`, `4:51` indirect `ὁ παῖς αὐτοῦ ζῇ`, `4:54` includes `δέ`.

## 3. Itemized Audit Changes

### A. Translation Fidelity, Aspect, Emphatic Pronouns & Clean-Room Polish
| Verse | Tier | Issue Found | Fix Applied |
|---|---|---|---|
| **4:6** | OLV | Imperfect `ἐκαθέζετο` flattened to `"sat down"`; faint cadence echo of ESV/NRSV | Changed to `"was sitting just as he was beside the spring"` |
| **4:7** | OLV | Echoed ESV `"A woman from Samaria came to draw water. Jesus said to her, 'Give me a drink.'"` | Rephrased to `"A woman of Samaria approached to draw water, and Jesus said to her, ‘Give me a drink’—"` |
| **4:9** | OAV | Dangling participial clause `", being a Samaritan woman?"` (modifying `you` instead of `me`) | Changed to `"—[me] being a Samaritan woman?’"` matching genitive absolute `γυναικὸς Σαμαρείτιδος οὔσης` |
| **4:10** | OAV | Flattened emphatic 2S nominative `σὺ` and rendered `Εἰ ᾔδεις` (present-state contrary-to-fact) as pluperfect `"had known"` | Changed to `"If you knew ... you yourself would have asked him"` (and clarified `οἶδα` pluperfect force in `exegetical_note`) |
| **4:10** | OLV | Slight ESV cadence overlap in opening conditional clause | Rephrased to `"Jesus replied to her, ‘If you knew God’s free gift, and who it is who says to you, “Give me a drink,” you yourself would have asked him, and he would have given you living water.’"` |
| **4:12** | OAV | Flattened emphatic 2S nominative `σὺ` (`Μὴ σὺ μείζων εἶ`) | Changed to `"You yourself are not greater"` |
| **4:14** | OAV | Flattened emphatic `ἐγὼ` in first clause (`οὗ ἐγὼ δώσω` vs. unmarked `ὃ δώσω`) | Changed first clause to `"which I myself will give to him"` while keeping unmarked second clause `"which I will give to him"` |
| **4:15** | OLV | Added ungrounded `"never"` for simple `μὴ διψῶ` and softened compound `διέρχομαι` to `"coming"` | Changed to `"so that I may not grow thirsty or have to keep crossing over here to draw."` |
| **4:19** | OAV | Flattened emphatic final `σύ` (`προφήτης εἶ σύ`) | Changed to `"that you yourself are a prophet."` |
| **4:22** | OLV | Added ungrounded `"truly"` for simple `οὐκ οἴδατε` | Changed to `"You worship what you do not know;"` |
| **4:32** | OAV | Flattened emphatic `Ἐγὼ` contrasting `ὑμεῖς` | Changed to `"I myself have food to eat"` |
| **4:36** | OLV | Verbatim ESV phrase `"so that sower and reaper may rejoice together."` | Rephrased to `"so that sower and reaper alike may rejoice together."` |
| **4:38** | OAV | Flattened emphatic `Ἐγὼ` and both emphatic `ὑμεῖς` pronouns | Changed to `"I myself sent-forth [commissioned] you [all] to reap what you yourselves have not labored [over]; others have labored, and you yourselves into their labor have entered.’"` |
| **4:44** | OLV | Added ungrounded `"true"` modifying `τιμήν` | Changed to `"that a prophet holds no honor in his own homeland."` |

### B. `exegetical_note` Glossary Reference Index Corrections (8 verses)
All glossary citations at `#46` and above were off by `-2` relative to the locked 64-entry `data/nt/JHN/glossary.json` (plus `ὥρα / νῦν` off by `-2`). Every citation was verified and corrected:
- **4:19**: `glossary #47` → `glossary #49` (`θεωρέω`)
- **4:23**: `glossary #35` → `glossary #37` (`ὥρα / νῦν`)
- **4:34**: `glossary #46` → `glossary #48` (`πέμπω / ἀποστέλλω`), `glossary #48` → `glossary #50` (`ἔργον`)
- **4:35**: `glossary #17, #49` → `glossary #17, #51` (`ὀφθαλμός / τυφλός`)
- **4:38**: `glossary #46` → `glossary #48` (`πέμπω / ἀποστέλλω`)
- **4:42**: `glossary #10, #54` → `glossary #10, #56` (`ἁμαρτία / σῴζω`)
- **4:45**: `glossary #52` → `glossary #54` (`ἑορτή`)
- **4:51**: `glossary #55` → `glossary #57` (`διακονέω / δοῦλος / φίλος`)
