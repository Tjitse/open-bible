# Wave C: Two-Stage Blind Back-Translation Audit — Gospel of Luke (`LUK 1–8`)

- **Scope:** `LUK 1–8` (8 chapters, **408 verses**: 80, 52, 38, 44, 39, 49, 50, 56)
- **Files Audited & Updated:** `c:\documentary\open-bible\translations\nt\LUK\ch_01.json` through `ch_08.json`
- **Verification Authorities:** SR-GNT (`data/nt/LUK/ch_{01..08}.json`), `CHARTER.md`, `data/nt/glossary_synoptics_acts.json`
- **Total Surgical Edits Applied:** **20 field edits across 18 verses** (`OLV`: 5 edits; `ODV`: 15 edits; `OAV`: 0 edits)
- **Post-Edit Gate Status:** `export_nt.audit_chapter` = **0 errors, 0 warnings** across all 8 chapters; typography/lock checks = **0 issues**.

---

## 1. Two-Stage Protocol Summary

1. **Stage 1 (Blind English Read):** Dumped exclusively `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 408 verses of `LUK 1–8` with zero exposure to `data/nt/` or `analytical` (`OAV`). Read line-by-line as an independent English reader, flagging pronoun/number clashes, doctrinal or interpretive over-reads, connector shifts, conditional inconsistencies, voice errors, register mismatches, and punctuation anomalies.
2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek text, morphological parses, `CHARTER.md`, and `glossary_synoptics_acts.json`. Applied **only genuine, high-value surgical fixes** (20 edits across 18 verses), verified every Pass B lock and hard gate, and re-ran `export_nt.audit_chapter` across all 8 chapters.

---

## 2. Mandatory Locks & Hard Gates Verification

| Gate / Lock | Status | Verified Detail |
| :--- | :---: | :--- |
| **Pass B Lock — `LUK 7:8` (`OLV`)** | PASS (Unchanged) | `For I too am a man stationed under authority, with soldiers beneath me; and I say to one, “Go,” and he goes, and to another, “Come,” and he comes, and to my slave, “Do this,” and he does it.’` |
| **Pass B Lock — `LUK 7:23` (`OLV`)** | PASS (Unchanged) | `And blessed is anyone who does not stumble on account of me.’` |
| **`LUK 2:14` `εὐδοκίας`** | PASS | `OLV`: `among people of his favor`; `ODV`: `he delights to bless` |
| **`LUK 4:18` shorter text** | PASS | No Byzantine `ἰάσασθαι τοὺς συντετριμμένους τὴν καρδίαν` (`brokenhearted`) in `OLV`/`ODV` |
| **`LUK 4:44` *Judea*** | PASS | Both `OLV` and `ODV` read `Judea` (SR-GNT `Ἰουδαίας`) |
| **`LUK 8:26` *Gerasenes*** | PASS | Both `OLV` and `ODV` read `Gerasenes` (SR-GNT `Γερασηνῶν`) |
| **`ἐπιστάτης` = *Master*** | PASS | Verified across all occurrences (`5:5`, `8:24` bis, `8:45`) in all 3 tiers (`OAV`/`OLV`/`ODV`) |
| **Rule 1 — Historical presents in `OLV`** | PASS | Narrative presents rendered past tense (`7:40` `φησίν` → `replied`; `8:49` `ἔρχεται` → `came`) |
| **Zero single `[...]` in `OLV`/`ODV`** | PASS | 0 hits |
| **Zero straight ASCII quotes** | PASS | 0 hits |
| **100% balanced curly quotes (`‘ ’` / `“ ”`)** | PASS | 0 mismatches across all 8 chapters in `OLV` and `ODV` (including multi-verse quote `3:4–6`) |
| **Zero ASCII papyrus sigla (`P45`/`P75`/etc.)** | PASS | 0 hits (notes use Unicode `𝔓⁴`, `𝔓⁷⁵`) |
| **Zero stray markdown italics (`*word*`)** | PASS | 0 hits (only manuscript original-hand `*` sigla in `exegetical_note`, e.g., `ℵ*`, `B*`, `C*`) |
| **`export_nt.audit_chapter` (LUK 1–8)** | PASS | **0 errors, 0 warnings** on every chapter |

---

## 3. Itemized Before/After Log (20 Surgical Edits)

### 1. `LUK 1:42` (`ODV`) — Semitic Superlative Preposition Drift
- **Greek:** `Εὐλογημένη σὺ ἐν γυναιξίν, καὶ εὐλογημένος ὁ καρπὸς τῆς κοιλίας σου.`
- **Issue:** Rendering `ἐν γυναιξίν` as `above all women` shifts the preposition and introduces a doctrinal/translational nuance beyond the Greek Semitic superlative (`among women`).
- **Before:** `She called out in a loud voice of praise: ‘God has blessed you above all women, and blessed is the child you will bear!`
- **After:**  `She called out in a loud voice of praise: ‘Most blessed are you among women, and blessed is the child you will bear!`

### 2. `LUK 1:48` (`OLV`) — Punctuation / Capitalization & Dropped `γάρ`
- **Greek:** `Ὅτι ἐπέβλεψεν ἐπὶ τὴν ταπείνωσιν τῆς δούλης αὐτοῦ. Ἰδοὺ γὰρ, ἀπὸ τοῦ νῦν μακαριοῦσίν με πᾶσαι αἱ γενεαί.`
- **Issue:** Semicolon followed by capitalized `Behold` is a punctuation error, and the causal particle `γάρ` was dropped.
- **Before:** `for he has turned his gaze upon the lowliness of his servant;\nBehold, from this hour every generation will call me blessed,`
- **After:**  `for he has turned his gaze upon the lowliness of his servant.\nFor behold, from this hour every generation will call me blessed,`

### 3. `LUK 1:52` (`ODV`) — Register Mismatch (`potentates`)
- **Greek:** `Καθεῖλεν δυνάστας ἀπὸ θρόνων, καὶ ὕψωσεν ταπεινούς.`
- **Issue:** Archaic/elevated `potentates` jars in contemporary idiomatic `ODV`.
- **Before:** `He has torn potentates down from their royal seats\nand raised up the humble and overlooked.`
- **After:**  `He has torn rulers down from their thrones\nand raised up the humble and overlooked.`

### 4. `LUK 2:23` (`ODV`) — Connector Shift (False Fulfillment Formula)
- **Greek:** `καθὼς γέγραπται ἐν νόμῳ Κυρίου, ὅτι “Πᾶν ἄρσεν διανοῖγον μήτραν, ἅγιον τῷ Κυρίῳ κληθήσεται”,`
- **Issue:** `καθὼς γέγραπται` expresses compliance with Torah (`just as it is written`), not a Matthew-style prophetic fulfillment formula (`πληρόω`).
- **Before:** `This fulfilled what is written in the Law of the Lord: ‘Every firstborn male belongs to the Lord and must be consecrated as holy to him.’`
- **After:**  `They did this just as it is written in the Law of the Lord: ‘Every firstborn male belongs to the Lord and must be consecrated as holy to him.’`

### 5. `LUK 3:4` (`ODV`) — Connector Shift (False Fulfillment Formula)
- **Greek:** `ὡς γέγραπται ἐν βίβλῳ λόγων Ἠσαΐου τοῦ προφήτου,`
- **Issue:** Same `ὡς γέγραπται` drift (`This fulfilled` instead of `just as it stands written`).
- **Before:** `This fulfilled what stands written in the scroll of the prophet Isaiah:\n‘A voice shouts out in the desert wilderness:\n“Prepare the highway for the Lord’s arrival;\nmake every path straight before him!`
- **After:**  `This happened just as it stands written in the scroll of the prophet Isaiah:\n‘A voice shouts out in the desert wilderness:\n“Prepare the highway for the Lord’s arrival;\nmake every path straight before him!`

### 6. `LUK 4:3` (`ODV`) — Conditional Inconsistency vs. `LUK 4:9`
- **Greek:** `Εἰ Υἱὸς εἶ τοῦ Θεοῦ, εἰπὲ τῷ λίθῳ τούτῳ ἵνα γένηται ἄρτος.` (identical clause to `4:9`: `Εἰ Υἱὸς εἶ τοῦ Θεοῦ...`)
- **Issue:** Translating identical first-class conditionals as `Since` in `4:3` and `If` in `4:9` creates inconsistency and blunts the devil’s rhetorical challenge in `4:3`.
- **Before:** `Then the devil challenged him: ‘Since you are the Son of God, command this stone to turn into a loaf of bread.’`
- **After:**  `Then the devil challenged him: ‘If you are the Son of God, command this stone to turn into a loaf of bread.’`

### 7. `LUK 4:42` (`ODV`) — Spatial / Referential Drift (`their town`)
- **Greek:** `καὶ κατεῖχον αὐτὸν τοῦ μὴ πορεύεσθαι ἀπʼ αὐτῶν.`
- **Issue:** Jesus had already left town to an uninhabited place (`ἔρημον τόπον`), and Greek reads `ἀπʼ αὐτῶν` (`from them`), not `their town`.
- **Before:** `At daybreak Jesus slipped away to a quiet, uninhabited spot. The crowds went hunting for him, tracked him down, and urged him not to leave their town.`
- **After:**  `At daybreak Jesus slipped away to a quiet, uninhabited spot. The crowds went hunting for him, tracked him down, and urged him not to leave them.`

### 8. `LUK 5:32` (`ODV`) — Interpretive Over-Read (`self-assured`)
- **Greek:** `Οὐκ ἐλήλυθα καλέσαι δικαίους, ἀλλὰ ἁμαρτωλοὺς εἰς μετάνοιαν.`
- **Issue:** Inserting `self-assured` before `righteous` places an exegetical gloss directly into Jesus’s ironic/gnomic saying, unlike unadorned `δικαίους`.
- **Before:** `I have not come to invite the self-assured righteous, but to call sinners to turn back to God in repentance.’`
- **After:**  `I have not come to invite the righteous, but to call sinners to turn back to God in repentance.’`

### 9. `LUK 6:37` (`ODV`) — Lexical & Aspect Over-Read (`Stop passing harsh judgment... harshly`)
- **Greek:** `Καὶ μὴ κρίνετε, καὶ οὐ μὴ κριθῆτε. Καὶ μὴ καταδικάζετε, καὶ οὐ μὴ καταδικασθῆτε. Ἀπολύετε, καὶ ἀπολυθήσεσθε.`
- **Issue:** Adding `harsh`/`harshly` narrows and softens plain `κρίνετε`/`κριθῆτε`, and `Stop` unduly restricts general gnomic prohibitions (`μή` + present imperative). Restoring `Do not judge... Do not condemn` and parallel passive phrasing matches the Greek accurately.
- **Before:** `Stop passing harsh judgment on others, and God will never judge you harshly. Stop condemning others, and you will never be condemned. Forgive and release others, and you yourself will be released.`
- **After:**  `Do not judge others, and you will never be judged. Do not condemn others, and you will never be condemned. Forgive and release others, and you yourself will be released.`

### 10. `LUK 6:47` (`OLV`) — Sentence Boundary for Singular Agreement with `6:48`
- **Greek:** `Πᾶς ὁ ἐρχόμενος πρός με, καὶ ἀκούων μου τῶν λόγων καὶ ποιῶν αὐτούς, ὑποδείξω ὑμῖν τίνι ἐστὶν ὅμοιος:`
- **Issue:** Paired with `6:48` to eliminate the singular-to-plural clash (`such a person` → `they are`).
- **Before:** `Everyone who comes to me, listens to my words, and puts them into practice—I will show you what such a person is like:`
- **After:**  `Everyone who comes to me, listens to my words, and puts them into practice—I will show you what such a person is like.`

### 11. `LUK 6:47` (`ODV`) — Singular Antecedent & Sentence Boundary with `6:48`
- **Greek:** `Πᾶς ὁ ἐρχόμενος πρός με, καὶ ἀκούων μου τῶν λόγων καὶ ποιῶν αὐτούς, ὑποδείξω ὑμῖν τίνι ἐστὶν ὅμοιος:`
- **Issue:** Paired with `6:48` to eliminate the `everyone` → `they are` clash and mirror singular `τίνι`.
- **Before:** `Let me show you what everyone is like who comes to me, listens carefully to my words, and actually lives them out:`
- **After:**  `Let me show you what someone is like who comes to me, listens carefully to my words, and actually lives them out.`

### 12. `LUK 6:48` (`OLV`) — Singular-to-Plural Pronoun Clash
- **Greek:** `ὅμοιός ἐστιν ἀνθρώπῳ οἰκοδομοῦντι οἰκίαν, ὃς ἔσκαψεν...`
- **Issue:** Lowercase plural `they are` clashed immediately with singular `such a person` in `6:47`.
- **Before:** `they are like someone building a house, who dug down deep and laid its foundation on solid rock. When a flood arose, the swollen river slammed against that house and could not shake it, because it had been well built.`
- **After:**  `That person is like someone building a house, who dug down deep and laid its foundation on solid rock. When a flood arose, the swollen river slammed against that house and could not shake it, because it had been well built.`

### 13. `LUK 6:48` (`ODV`) — Singular-to-Plural Pronoun Clash
- **Greek:** `ὅμοιός ἐστιν ἀνθρώπῳ οἰκοδομοῦντι οἰκίαν, ὃς ἔσκαψεν...`
- **Issue:** Lowercase plural `they are` harmonized to singular `That person is` matching `6:47` (`someone`).
- **Before:** `they are like a builder constructing a house who dug far down into the earth and anchored the foundation on solid bedrock. When floodwaters surged and the raging river crashed against that house, it could not even shake it, because it had been soundly built.`
- **After:**  `That person is like a builder constructing a house who dug far down into the earth and anchored the foundation on solid bedrock. When floodwaters surged and the raging river crashed against that house, it could not even shake it, because it had been soundly built.`

### 14. `LUK 7:35` (`ODV`) — Added Qualifier (`true children`)
- **Greek:** `Καὶ ἐδικαιώθη ἡ σοφία ἀπὸ πάντων τῶν τέκνων αὐτῆς.`
- **Issue:** Adding `true` narrows unqualified `πάντων τῶν τέκνων αὐτῆς` (`all her children`).
- **Before:** `Even so, God’s wisdom is proven right by every one of her true children.’`
- **After:**  `Even so, God’s wisdom is proven right by every one of her children.’`

### 15. `LUK 7:47` (`ODV`) — Major Interpretive Over-Read (`who thinks they have`)
- **Greek:** `ᾧ δὲ ὀλίγον ἀφίεται, ὀλίγον ἀγαπᾷ.`
- **Issue:** Inserting `who thinks they have` overwrites Jesus’s direct parabolic statement (`to whom little is forgiven, little he loves`) with theological commentary. Such nuance belongs in the exegetical note, not the biblical text.
- **Before:** `For that reason, I tell you, her many sins have already been forgiven—that is why she has shown such overflowing love! On the other hand, someone who thinks they have little to be forgiven shows little love.’`
- **After:**  `For that reason, I tell you, her many sins have already been forgiven—that is why she has shown such overflowing love! On the other hand, someone who is forgiven little shows little love.’`

### 16. `LUK 7:50` (`ODV`) — Invented Narrative Stage Direction (`Ignoring their whispers,`)
- **Greek:** `Εἶπεν δὲ πρὸς τὴν γυναῖκα, “Ἡ πίστις σου σέσωκέν σε· πορεύου εἰς εἰρήνην.”`
- **Issue:** `Ignoring their whispers,` has no counterpart in Luke’s Greek (`Εἶπεν δὲ`) and invents an unnarrated gesture.
- **Before:** `Ignoring their whispers, Jesus told the woman, ‘Your faith has saved you. Go in peace.’`
- **After:**  `Then Jesus told the woman, ‘Your faith has saved you. Go in peace.’`

### 17. `LUK 8:13` (`OLV`) — Dangling Pronoun & Lexical Tightening (`desert it` → `fall away`)
- **Greek:** `οἳ πρὸς καιρὸν πιστεύουσιν, καὶ ἐν καιρῷ πειρασμοῦ ἀφίστανται.`
- **Issue:** `ἀφίστανται` is intransitive (`fall away`); adding `it` after `desert` creates an awkward antecedent mismatch (`believe` precedes `desert it`, rather than `the word`).
- **Before:** `Those on the rock are the ones who welcome the word gladly when they hear it; yet lacking any root, they believe for a season and desert it in a season of testing.`
- **After:**  `Those on the rock are the ones who welcome the word gladly when they hear it; yet lacking any root, they believe for a season and fall away in a season of testing.`

### 18. `LUK 8:18` (`ODV`) — Over-Paraphrased Gnomic Maxim
- **Greek:** `ὃς ἂν γὰρ ἔχῃ, δοθήσεται αὐτῷ, καὶ ὃς ἂν μὴ ἔχῃ, καὶ ὃ δοκεῖ ἔχειν ἀρθήσεται ἀπʼ αὐτοῦ.`
- **Issue:** Replacing `has` / `does not have` with `truly welcomes what they hear` / `refuses to listen` flattens the sharp Synoptic paradox (shared with Matt 13:12; Mark 4:25; Luke 19:26).
- **Before:** `So pay close attention to how you listen! Whoever truly welcomes what they hear will be given even more; but whoever refuses to listen will lose even what they assume they already possess.’`
- **After:**  `So pay close attention to how you listen! Those who truly have will be given more, but those who do not will lose even what they think they have.’`

### 19. `LUK 8:45` (`OLV`) — Active/Passive Voice Error (`are hemmed tight around you`)
- **Greek:** `Ἐπιστάτα, οἱ ὄχλοι συνέχουσίν σε καὶ ἀποθλίβουσιν.`
- **Issue:** `συνέχουσίν σε` is **active transitive** (`are hemming you in`), not passive (`are hemmed tight`). Reversing the voice inaccurately describes the crowds rather than Jesus as hemmed in.
- **Before:** `Jesus asked, ‘Who was it that touched me?’ When all denied it, Peter said, ‘Master, the crowds are hemmed tight around you and jostling you!’`
- **After:**  `Jesus asked, ‘Who was it that touched me?’ When all denied it, Peter said, ‘Master, the crowds are hemming you in and jostling you!’`

### 20. `LUK 8:54` (`ODV`) — Contradictory Added Adverb (`gently`)
- **Greek:** `Αὐτὸς δὲ κρατήσας τῆς χειρὸς αὐτῆς, ἐφώνησεν λέγων, “Ἡ παῖς, ἔγειρε!”`
- **Issue:** `ἐφώνησεν` denotes calling out clearly/loudly; adding `gently` introduces an ungrounded sentimental modifier in tension with the verb.
- **Before:** `Jesus took hold of her hand and called gently in a clear voice, ‘My child, get up!’`
- **After:**  `Jesus took hold of her hand and called out in a clear voice, ‘My child, get up!’`

---

## 4. Notable Stage-1 Flags Verified & Intentionally Retained

- **`LUK 1:54, 1:69` (`Servant`)**: Mandated capitalization for covenantal `παῖς` per `glossary_synoptics_acts.json`.
- **`LUK 2:22` (`their purification`)**: Faithfully mirrors SR-GNT plural `αὐτῶν`.
- **`LUK 2:36–37` (`to the age of eighty-four`)**: Faithfully mirrors SR-GNT `ἕως ἐτῶν ὀγδοήκοντα τεσσάρων`.
- **`LUK 4:6` (`OLV`, `this authority and their splendor`)**: Closely mirrors Greek `τὴν ἐξουσίαν ταύτην ἅπασαν καὶ τὴν δόξαν αὐτῶν` (*ad sensum* to `βασιλείας` in v. 5); `ODV` already clarifies explicitly.
- **`LUK 5:18–19, 24` (`OLV`, `stretcher` vs. `cot`)**: Deliberately preserves Greek lexical distinction between `κλίνη` (v. 18) and diminutive `κλινίδιον` (vv. 19, 24).
- **`LUK 5:39` (`The old is good`)**: Faithfully follows SR-GNT positive `χρηστός` (vs. Byzantine comparative `χρηστότερος`).
- **`LUK 6:20–22` (`ODV`, `Deeply favored`)**: Matches locked rendering of `μακάριος` in `glossary_synoptics_acts.json`.
- **`LUK 6:45` (`OLV`, `from what is evil`)**: Faithfully follows SR-GNT `ἐκ τοῦ πονηροῦ` (without Byzantine addition).
- **`LUK 7:2–3, 7–8, 10` (`slave` vs. `servant`)**: Accurately distinguishes `δοῦλος` (vv. 2, 3, 8, 10) from `παῖς` (v. 7).
- **`LUK 8:3` (`provided for them`)**: Follows SR-GNT `αὐτοῖς`.
- **`LUK 8:21` (`OLV`/`ODV`, `brothers and sisters`)**: Mandated inclusive rendering of plural `ἀδελφοί` per `glossary_synoptics_acts.json`.
- **`LUK 8:29` (`OLV`, `had commanded`)**: Accurate narrative pluperfect contextualization of `Παρήγγειλεν γάρ`.

---

## 5. Final Verification Output

```text
LUK 01: errors=0, warnings=0 [] []
LUK 02: errors=0, warnings=0 [] []
LUK 03: errors=0, warnings=0 [] []
LUK 04: errors=0, warnings=0 [] []
LUK 05: errors=0, warnings=0 [] []
LUK 06: errors=0, warnings=0 [] []
LUK 07: errors=0, warnings=0 [] []
LUK 08: errors=0, warnings=0 [] []
ALL 8 CHAPTERS PASSED: 0 errors, 0 warnings.
Post-edit typography issues: 0
```
