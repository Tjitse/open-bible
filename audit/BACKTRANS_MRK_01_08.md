# Wave B: Two-Stage Blind Back-Translation Audit — Gospel of Mark 1–8 (`MRK 1–8`)

- **Scope:** `translations/nt/MRK/ch_01.json` – `ch_08.json` (8 chapters; `OLV` literary & `ODV` dynamic tiers)
- **Method:**
  1. **Stage 1 (Blind English Read):** Printed ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) without reading `data/nt/`, `analytical` (`OAV`), glossary, or exegetical notes; flagged doctrinal over-reads, awkward/ungrammatical English, connector drift, botanical/lexical errors, parallelism breaks, and cross-verse inconsistencies.
  2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek tokens (`data/nt/MRK/ch_{01..08}.json`), `CHARTER.md`, `data/nt/glossary_synoptics_acts.json`, and existing exegetical notes. Applied **only genuine, high-value surgical fixes** directly to `translations/nt/MRK/ch_*.json`.
- **Total Surgical Edits Applied:** **13** (`9 OLV`, `4 ODV`) across 6 chapters (`MRK 2, 4, 5, 6, 7, 8`; `MRK 1` and `MRK 3` required 0 edits).

---

## Hard-Gate & Lock Verification

| Check | Result |
|---|---|
| `export_nt.audit_chapter` (`MRK 1–8`) | **0 errors, 0 warnings** across all 8 chapters |
| Pass B lock (`MRK 7:7 OLV`: `teaching as doctrines the precepts of human beings`) | **PRESERVED** verbatim |
| `Rule 1` narrative historical presents → past tense in `OLV` | **PRESERVED** |
| `MRK 7:16` double-bracketed Byzantine-only text (`[[ ... ]]`) | **PRESERVED** (`OLV` & `ODV`) |
| Single square brackets `[...]` in `OLV`/`ODV` | **0** |
| Straight ASCII quotes (`'`, `"`) | **0** |
| Balanced curly quotes (`‘ ’` / `“ ”`) | **100% balanced** across all 8 chapters |
| Stray markdown italics (`*`, `_`) / ASCII papyrus sigla (`P45`, etc.) | **0** |
| Clean-room original English | **Confirmed** |

---

## Itemized Surgical Fixes (13 Edits)

### 1. `MRK 2:17` (`ODV`) — Doctrinal Over-Read Removed
- **SR-GNT:** `Οὐκ ἦλθον καλέσαι δικαίους, ἀλλὰ ἁμαρτωλούς.`
- **Before:** `Jesus overheard them and answered, ‘Healthy people do not need a doctor—sick people do. I have not come to invite the self-righteous, but sinners.’`
- **After:** `Jesus overheard them and answered, ‘Healthy people do not need a doctor—sick people do. I have not come to invite righteous people, but sinners.’`
- **Rationale:** `δικαίους` means “righteous,” not “self-righteous.” Removing the intrusive `self-` prevents psychological over-specification and preserves the sharp irony of Jesus’s saying (aligned with `glossary_synoptics_acts.json` `δίκαιος` and matching the cadence of `Healthy people ... sick people`).

### 2. `MRK 4:10` (`OLV`) — Cross-Chapter Capitalization Consistency
- **SR-GNT:** `οἱ περὶ αὐτὸν σὺν τοῖς δώδεκα`
- **Before:** `When he was alone, those around him along with the twelve asked him about the parables.`
- **After:** `When he was alone, those around him along with the Twelve asked him about the parables.`
- **Rationale:** Aligns titular `the Twelve` with `MRK 4:10 ODV` and `MRK 6:7 OLV/ODV` (while leaving initial indefinite/count `twelve` in `3:14` and immediate anaphor `3:16` undisturbed).

### 3. `MRK 4:28` (`ODV`) — Botanical / Lexical Precision (`στάχυς`)
- **SR-GNT:** `πρῶτον χόρτον, εἶτεν στάχυν, εἶτα πλήρης σῖτον ἐν τῷ στάχυϊ.`
- **Before:** `All on its own, the earth yields its harvest in stages: first the green shoot, then the forming stalk, and finally the full head of ripe grain.`
- **After:** `All on its own, the earth yields its harvest in stages: first the green shoot, then the sprouting head, and finally the full grain inside the head.`
- **Rationale:** `στάχυς` denotes the *ear/head* of grain (repeated identically in stages 2 and 3), not the “stalk.” Corrected to preserve the accurate agricultural progression.

### 4. `MRK 5:7` (`OLV`) — Ungrammatical Direct-Object Construction
- **SR-GNT:** `Ὁρκίζω σε τὸν Θεόν, μή με βασανίσῃς.`
- **Before:** `and crying out in a thunderous voice, he shouted, ‘What business have you with me, Jesus, Son of God Most High? I swear you before God, do not torment me!’`
- **After:** `and crying out in a thunderous voice, he shouted, ‘What business have you with me, Jesus, Son of God Most High? I put you under oath by God, do not torment me!’`
- **Rationale:** “I swear you before God” is ungrammatical English. “I put you under oath by God” accurately renders `ὁρκίζω σε τὸν Θεόν` in dignified, idiomatic, clean-room literary English.

### 5. `MRK 5:16` (`OLV`) — Broken Syntactic Parallelism
- **SR-GNT:** `Καὶ διηγήσαντο αὐτοῖς οἱ ἰδόντες, πῶς ἐγένετο τῷ δαιμονιζομένῳ, καὶ περὶ τῶν χοίρων.`
- **Before:** `Those who had witnessed it described to them what had befallen the demon-possessed man, and also about the swine.`
- **After:** `Those who had witnessed it described to them what had befallen the demon-possessed man and told them about the swine.`
- **Rationale:** Repairs the clunky zeugma (`described ... what had befallen X, and also about Y`) with natural English parallelism while preserving the exact content of both clauses.

### 6. `MRK 5:43` (`OLV`) — Lexical Precision (`δοθῆναι`)
- **SR-GNT:** `καὶ εἶπεν δοθῆναι αὐτῇ φαγεῖν.`
- **Before:** `He charged them strictly that no one should learn of this, and directed them to bring her something to eat.`
- **After:** `He charged them strictly that no one should learn of this, and directed them to give her something to eat.`
- **Rationale:** `δοθῆναι` means “to be given,” not “to be brought.” `give` is strictly closer to the Greek and equally natural.

### 7. `MRK 6:5` (`ODV`) — Premature Causal Gloss Removed
- **SR-GNT:** `Καὶ οὐκ ἐδύνατο ἐκεῖ ποιῆσαι οὐδεμίαν δύναμιν, εἰ μὴ ὀλίγοις ἀρρώστοις, ἐπιθεὶς τὰς χεῖρας, ἐθεράπευσεν.`
- **Before:** `Because of their attitude, he could not perform any miracles there, other than placing his hands on a few sick people and healing them.`
- **After:** `He could not perform any miracles there, other than placing his hands on a few sick people and healing them.`
- **Rationale:** Verse 5 states no causal clause; Mark reveals their *unbelief* (`ἀπιστία`) in verse 6. Importing “Because of their attitude” weakens `ἀπιστία` and anticipates v. 6 prematurely.

### 8. `MRK 6:26` (`OLV`) — Lexical Drift / Over-Read (`ἀθετῆσαι`)
- **SR-GNT:** `διὰ τοὺς ὅρκους καὶ τοὺς συνανακειμένους οὐκ ἠθέλησεν ἀθετῆσαι αὐτήν.`
- **Before:** `The king was deeply distressed, yet because of his oaths and his dinner guests, he was unwilling to break faith with her.`
- **After:** `The king was deeply distressed, yet because of his oaths and his dinner guests, he was unwilling to refuse her.`
- **Rationale:** `ἀθετέω` means “refuse, reject, nullify” (cf. `7:9`), not “break faith with her” (which recasts the personal object `αὐτήν` as a covenant partner). Aligns with `OAV` (`refuse her`) and `ODV` (`turn her down`).

### 9. `MRK 6:45` (`OLV`) — Restored Verbal Force (`ἠνάγκασεν`)
- **SR-GNT:** `Καὶ εὐθὺς ἠνάγκασεν τοὺς μαθητὰς αὐτοῦ ἐμβῆναι εἰς τὸ πλοῖον`
- **Before:** `Immediately he urged his disciples to get into the boat and go ahead of him to the far shore, toward Bethsaida, while he dismissed the crowd.`
- **After:** `Immediately he compelled his disciples to get into the boat and go ahead of him to the far shore, toward Bethsaida, while he dismissed the crowd.`
- **Rationale:** `ἠνάγκασεν` conveys strong compulsion (“compelled / forced”), not gentle urging; aligns `OLV` with `OAV` (`compelled`) and `ODV` (`insisted`).

### 10. `MRK 7:13` (`OLV`) — Redundant Pleonasm Removed
- **SR-GNT:** `Καὶ παρόμοια τοιαῦτα πολλὰ ποιεῖτε.`
- **Before:** `thus invalidating the word of God through your tradition that you have handed down. And you do many similar things like this.’`
- **After:** `thus invalidating the word of God through your tradition that you have handed down. And you do many similar things.’`
- **Rationale:** Removes the obvious redundancy “similar ... like this.”

### 11. `MRK 8:24` (`OLV`) — False Causal Connector (`ὅτι`)
- **SR-GNT:** `Βλέπω τοὺς ἀνθρώπους, ὅτι ὡς δένδρα ὁρῶ περιπατοῦντας.`
- **Before:** `Looking up, he said, ‘I see people, for they look like trees walking about.’`
- **After:** `Looking up, he said, ‘I see people, appearing like trees walking about.’`
- **Rationale:** English causal `for` produces an illogical claim (“I see people *because* they look like walking trees”). Replacing it with `appearing like trees walking about` faithfully preserves Mark’s vivid description of partial vision without false causality or modern-Bible echoing.

### 12. `MRK 8:31` (`OLV`) — Core Passion Vocabulary (`παθεῖν`)
- **SR-GNT:** `ὅτι δεῖ τὸν Υἱὸν τοῦ Ἀνθρώπου πολλὰ παθεῖν`
- **Before:** `Then he began to teach them that the Son of Man must endure many things, be rejected by the elders, the chief priests, and the scribes, be killed, and after three days rise again.`
- **After:** `Then he began to teach them that the Son of Man must suffer much, be rejected by the elders, the chief priests, and the scribes, be killed, and after three days rise again.`
- **Rationale:** Preserves the explicit passion verb *suffer* (`παθεῖν`) in Jesus’s inaugural passion prediction while staying clean-room and distinct from the commercial cliché “suffer many things.”

### 13. `MRK 8:34` (`ODV`) — Unidiomatic Reflexive Phrasing (`ἀπαρνησάσθω ἑαυτόν`)
- **SR-GNT:** `ἀπαρνησάσθω ἑαυτὸν, καὶ ἀράτω τὸν σταυρὸν αὐτοῦ, καὶ ἀκολουθείτω μοι.`
- **Before:** `Then Jesus called the crowd over along with his disciples and told them, ‘Whoever wants to follow me must set aside themselves, pick up their cross, and walk after me.`
- **After:** `Then Jesus called the crowd over along with his disciples and told them, ‘Whoever wants to follow me must disown themselves, pick up their cross, and walk after me.`
- **Rationale:** “Set aside themselves” is unnatural English. “Disown themselves” is idiomatic, clean-room, vivid, and directly mirrors `ἀπαρνέομαι` (the same verb used for Peter’s disowning of Jesus in Mark 14:30, 31, 72).

---

## Stage-1 Flags Verified Accurate & Intentionally Left Unchanged

- **`MRK 1:4, 6:14, 6:24` (`John the Baptizer`) vs. `MRK 6:25, 8:28` (`John the Baptist`):** Faithfully mirrors SR-GNT Greek alternation between participle `ὁ βαπτίζων` (`1:4, 6:14, 6:24`) and noun `ὁ Βαπτιστής` (`6:25, 8:28`).
- **`MRK 1:34` (`to be the Christ`):** Matches SR-GNT `Χριστὸν εἶναι.` (documented in exegetical note).
- **`MRK 1:41` (`moved with compassion`):** Matches SR-GNT `σπλαγχνισθείς` and `glossary_synoptics_acts.json` (Western `ὀργισθείς` documented in exegetical note).
- **`MRK 2:16` (`scribes of the Pharisees`):** Matches SR-GNT `οἱ γραμματεῖς τῶν Φαρισαίων` (documented in exegetical note).
- **`MRK 2:26` (`in the time of Abiathar the high priest`):** Matches SR-GNT `ἐπὶ Ἀβιαθὰρ ἀρχιερέως` (documented in exegetical note).
- **`MRK 3:14` (`whom he also named apostles`):** Matches SR-GNT `οὓς καὶ ἀποστόλους ὠνόμασεν` (documented in exegetical note).
- **`MRK 3:34` (`brothers and sisters`):** Follows `glossary_synoptics_acts.json` inclusive policy for mixed fictive-kinship plural `ἀδελφοί` (explained in exegetical note).
- **`MRK 5:36` (`OLV` `Overhearing` / `ODV` `Ignoring`):** Intentionally surfaces the dual Koine senses of `παρακούσας` (documented in exegetical note).
- **`MRK 6:20` (`deeply perplexed`):** Matches SR-GNT `πολλὰ ἠπόρει` (documented in exegetical note).
- **`MRK 6:22` (`his daughter Herodias`):** Matches SR-GNT `τῆς θυγατρὸς αὐτοῦ Ἡρῳδιάδος` (documented in exegetical note).
- **`MRK 6:51` (`utterly astounded within themselves`):** Matches concise SR-GNT `λίαν ἐν ἑαυτοῖς ἐξίσταντο` (documented in exegetical note).
- **`MRK 7:3–4, 7:24, 8:25`:** Match SR-GNT readings exactly (all variants documented in exegetical notes).
- **`MRK 7:7 OLV` & `MRK 7:16 [[ ... ]]`:** Locked verbatim.
- **`MRK 6:37 ODV` (`eight months’ wages`):** Verified balanced plural possessive apostrophe inside single curly quotes.

---

## Chapter-by-Chapter Audit Status (`export_nt.audit_chapter`)

```
MRK 1: errors=0, warnings=0  (0 edits)
MRK 2: errors=0, warnings=0  (1 edit:  2:17 ODV)
MRK 3: errors=0, warnings=0  (0 edits)
MRK 4: errors=0, warnings=0  (2 edits: 4:10 OLV, 4:28 ODV)
MRK 5: errors=0, warnings=0  (3 edits: 5:7 OLV, 5:16 OLV, 5:43 OLV)
MRK 6: errors=0, warnings=0  (3 edits: 6:5 ODV, 6:26 OLV, 6:45 OLV)
MRK 7: errors=0, warnings=0  (1 edit:  7:13 OLV)
MRK 8: errors=0, warnings=0  (3 edits: 8:24 OLV, 8:31 OLV, 8:34 ODV)
```
