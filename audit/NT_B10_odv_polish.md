# Acts 1–7 (`ODV` / `dynamic`) Prose Polish Audit Report (Batch B10)

**Scope:** `json/nt/ACT/ch_01.json` through `ch_07.json` (`253` verses across 7 chapters; `18` poetry verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_07.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `c408e9d67cbc7fcb8bca12d57b1ed8cc2ac8bcfddde00eb4da11f6b0aca06db5` |
| **After** | `c408e9d67cbc7fcb8bca12d57b1ed8cc2ac8bcfddde00eb4da11f6b0aca06db5` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta (vs. Before) | vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ACT 1** | 26 | 643 | 678 | **547** | −131 (−19.3%) | −96 | 3 → **0** | 9 → **0** | 1 → **0** |
| **ACT 2** | 47 | 986 | 1,082 | **854** | −228 (−21.1%) | −132 | 8 → **0** | 10 → **0** | 5 → **0** |
| **ACT 3** | 26 | 615 | 651 | **515** | −136 (−20.9%) | −100 | 1 → **0** | 7 → **0** | 3 → **0** |
| **ACT 4** | 37 | 826 | 877 | **711** | −166 (−18.9%) | −115 | 1 → **0** | 7 → **0** | 3 → **0** |
| **ACT 5** | 42 | 1,007 | 1,078 | **864** | −214 (−19.9%) | −143 | 2 → **0** | 11 → **0** | 4 → **0** |
| **ACT 6** | 15 | 346 | 379 | **298** | −81 (−21.4%) | −48 | 0 → **0** | 4 → **0** | 3 → **0** |
| **ACT 7** | 60 | 1,408 | 1,472 | **1,184** | −288 (−19.6%) | −224 | 3 → **0** | 10 → **0** | 2 → **0** |
| **TOTAL** | **253** | **5,831** | **6,217** | **4,973** | **−1,244 (−20.0%)** | **−858** | **18 → 0** | **58 → 0** | **21 → 0** |

- **ODV vs. OLV shift:** From **+386 words bloated** above OLV to **−858 words tighter** than OLV (negative delta vs. OLV in every single chapter).
- **Word-to-Greek ratio range (all 253 verses):** `0.73` (`5:38`) to `1.71` (`2:23`) — well inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Acts 1:2–3 (Trimming interpretive additions & filler intensifiers):**
  - *Before (1:2):* right up to the day he was lifted into heaven—after giving final instructions through the Holy Spirit to the apostles he had chosen.
  - *After (1:2):* until the day he was taken up, after giving instructions through the Holy Spirit to the apostles he had chosen.
  - *Before (1:3):* After his suffering and death, he showed himself alive to these men with abundant, unmistakable proofs. Over a span of forty days he repeatedly appeared to them and spoke about the kingdom of God.
  - *After (1:3):* After his suffering, he showed himself alive to them with many convincing proofs. Over forty days he appeared to them and spoke about the kingdom of God.
- **Acts 1:12 (Removing inline interpretive gloss):**
  - *Before:* Then the apostles returned to Jerusalem from the Mount of Olives, which lies just a Sabbath day’s walk—about half a mile—outside the city.
  - *After:* Then they returned to Jerusalem from the Mount of Olives, a Sabbath day’s walk from the city.
- **Acts 2:9–11 (Eliminating semicolons, em-dashes, and 44-word sentence):**
  - *Before:* We are Parthians, Medes, and Elamites; people living in Mesopotamia, Judea, Cappadocia, Pontus, and the province of Asia; / Phrygia and Pamphylia, Egypt and the regions of Libya near Cyrene; visitors who have come from Rome— / both native-born Jews and converts to Judaism—Cretans and Arabs alike: we hear them proclaiming in our own languages the magnificent works of God!’
  - *After:* We’re Parthians, Medes, and Elamites. We live in Mesopotamia, Judea, Cappadocia, Pontus, and Asia, / Phrygia, Pamphylia, Egypt, and the parts of Libya near Cyrene. Some are visitors from Rome, / both Jews and converts to Judaism. Others are Cretans and Arabs. Yet we hear them declaring God’s mighty works in our own languages!’
- **Acts 2:24–25 (Crisp cadence & removing `For ` opener in OT lead-in):**
  - *Before (2:24):* Yet God raised him back to life, shattering the agony of death, because death could never keep its hold on him.
  - *After (2:24):* But God raised him up, freeing him from death’s agony. Death could not hold him.
  - *Before (2:25):* For David wrote concerning him:\n“I saw the Lord continually before my eyes;\nsince he stands at my right hand, nothing will shake me.
  - *After (2:25):* David says about him:\n“I always kept the Lord before me.\nBecause he is at my right hand, I will not be shaken.
- **Acts 3:15–16 (Splitting heavy em-dash sentence & tightening padding):**
  - *Before (3:15):* You killed the very Author of life—but God raised him from the dead, and we are eyewitnesses to it!
  - *After (3:15):* You killed the Author of life, but God raised him from the dead. We’re witnesses to that.
  - *Before (3:16):* It is through faith in his name that his name has restored strength to this man you see and recognize—yes, the faith that comes through Jesus has given him complete, unmistakable healing right in front of all of you.
  - *After (3:16):* Through faith in his name, this man you see and know has been made strong. The faith that comes through Jesus has healed him completely right before your eyes.
- **Acts 4:10–12 (Clearing em-dashes & tightening Peter’s defense):**
  - *Before (4:12):* No one else can bring salvation—under all of heaven, God has given humanity no other name through which we must be rescued and saved.’
  - *After (4:12):* Salvation is found in no one else. Under heaven, no other name has been given to humanity by which we must be saved.’
- **Acts 5:1–2, 30 (Trimming added commentary & preserving OT `tree` echo):**
  - *Before (5:2):* With his wife’s full complicity, he secretly held back part of the money for himself, brought the rest, and laid it at the apostles’ feet as if it were the entire sum.
  - *After (5:2):* With his wife’s knowledge, he kept back part of the money, brought the rest, and laid it at the apostles’ feet.
  - *Before (5:30):* The God of our ancestors raised Jesus to life—the very one you murdered by hanging him on a wooden cross.
  - *After (5:30):* The God of our ancestors raised Jesus, whom you killed by hanging him on a tree.
- **Acts 7:38, 60 (Removing non-Greek additions & tightening Stephen’s death):**
  - *Before (7:38):* He was there in the assembly of Israel in the desert, mediating between the angel who spoke to him on Mount Sinai and our ancestors; and he received life-giving words from God to pass on to you.
  - *After (7:38):* He was in the assembly in the desert with the angel who spoke to him on Mount Sinai and with our ancestors. He received living words to give to you.
  - *Before (7:60):* He sank to his knees and cried out with all his voice, ‘Lord, do not count this sin against them!’ After uttering this, he rested in the sleep of death.
  - *After (7:60):* Falling to his knees, he cried out, ‘Lord, do not hold this sin against them!’ After saying this, he fell asleep.

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("ACT", ch, src, tr)` plus structural, typographical, quote-balance, poetry-parity, and glossary checks across all 7 chapters:

```text
SHA256 BEFORE (original baseline): c408e9d67cbc7fcb8bca12d57b1ed8cc2ac8bcfddde00eb4da11f6b0aca06db5
SHA256 AFTER                     : c408e9d67cbc7fcb8bca12d57b1ed8cc2ac8bcfddde00eb4da11f6b0aca06db5
SHA256 vs ORIGINAL BASELINE: 100% IDENTICAL!

| Ch | Verses | OLV | ODV Before | ODV After | Delta | vs OLV | ; | — | >=32w | Quotes (‘/’ “/”) | Audit |
| ACT 1 | 26 | 643 | 678 | 547 | -131 (-19.3%) | -96 | 3→0 | 9→0 | 1→0 | 11/11 2/2 | e=0 w=0 |
| ACT 2 | 47 | 986 | 1082 | 854 | -228 (-21.1%) | -132 | 8→0 | 10→0 | 5→0 | 7/7 4/4 | e=0 w=0 |
| ACT 3 | 26 | 615 | 651 | 515 | -136 (-20.9%) | -100 | 1→0 | 7→0 | 3→0 | 3/3 2/2 | e=0 w=0 |
| ACT 4 | 37 | 826 | 877 | 711 | -166 (-18.9%) | -115 | 1→0 | 7→0 | 3→0 | 7/7 2/2 | e=0 w=0 |
| ACT 5 | 42 | 1007 | 1078 | 864 | -214 (-19.9%) | -143 | 2→0 | 11→0 | 4→0 | 12/12 0/0 | e=0 w=0 |
| ACT 6 | 15 | 346 | 379 | 298 | -81 (-21.4%) | -48 | 0→0 | 4→0 | 3→0 | 3/3 0/0 | e=0 w=0 |
| ACT 7 | 60 | 1408 | 1472 | 1184 | -288 (-19.6%) | -224 | 3→0 | 10→0 | 2→0 | 6/6 16/16 | e=0 w=0 |
| TOTAL | 253 | 5831 | 6217 | 4973 | -1244 (-20.0%) | -858 | 18→0 | 58→0 | 21→0 | BALANCED | e=0 w=0 |

Ratio range: 0.73 (5:38) to 1.71 (2:23)
Poetry verses verified: 18/18
ALL CHECKS PASSED: True
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 7 chapters.
- **Poetry line counts (`\n`):** 18/18 `is_poetry: true` verses match `literary` line count exactly (`1:20`; `2:17–21, 25–28, 34–35`; `4:25–26`; `7:42–43, 49–50`).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% 1:1 balanced in every chapter (continuation `‘` removed inside unbroken speeches to match `MAT 5–7` and `ACT 1–7` `literary` house style); zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Byzantine-only (`[[...]]`):** No `byzantine_only` or `omitted_both` verses in Acts 1–7.
- **Glossary locks:** All 46/46 spot-checked `SYNOPTIC_ACTS_glossary.json` locks (`kingdom of God`, `Son of Man`, `teachers of the Law`, `leading priests`, `high council`, `temple courts`, `Messiah`/`Jesus Christ`, `brothers and sisters` vs. `brothers`, `Satan`, `Hades`, `Servant`/`servant`, `miraculous sign`/`wonder`, `impure spirits`, `boldness`, `fellowship`, `the Law`, `assembly`, `tree`, etc.) verified 100% intact.
- **Contractions & register:** Natural curly-apostrophe (`’`) contractions applied in conversational dialogue; narrative prose, OT quotes, poetry, and solemn prayers (`1:24–25`, `4:24–30`, `7:59–60`) kept dignified and uncontracted.

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **Acts 1:4** | `While eating with them` | `συναλιζόμενος` | `While gathering together with them` | Lexical ambiguity: from *synalizō* (‘assemble’) vs. *syn + hals* (‘share salt/meals’); Luke 24:41–43 favors meal context. |
| **Acts 1:12** | `a Sabbath day’s walk` | `Σαββάτου ἔχον ὁδόν` | `about half a mile (2,000 cubits)` | Maximum permitted Sabbath walking distance (roughly 0.6 mi / 1 km); inline gloss trimmed to keep ODV clean. |
| **Acts 2:38** | `for the forgiveness of your sins` | `εἰς ἄφεσιν τῶν ἁμαρτιῶν ὑμῶν` | `with a view to / because of the forgiveness of your sins` | Syntactic debate over *eis*: telic/resultative (‘so that sins are forgiven’) vs. causal (‘on account of forgiveness’). |
| **Acts 2:40** | `Be saved from this corrupt generation!` | `Σώθητε ἀπὸ τῆς γενεᾶς τῆς σκολιᾶς ταύτης` | `Save yourselves from this crooked generation!` | Aorist passive imperative *sōthēte* may carry passive (‘be rescued by God’) or reflexive middle force. |
| **Acts 5:30** | `by hanging him on a tree` | `κρεμάσαντες ἐπὶ ξύλου` | `by hanging him on a wooden cross` | Rendering *xylon* literally as ‘tree’ preserves the direct Deut 21:22–23 curse allusion (cf. Acts 10:39; 13:29). |
| **Acts 5:31** | `Leader and Savior` | `Ἀρχηγὸν καὶ Σωτῆρα` | `Prince / Pioneer / Author and Savior` | *Archēgos* spans ‘founder, originator, ruler’ (cf. ‘Author of life’ at Acts 3:15). |
| **Acts 6:1** | `Greek-speaking Jews ... Aramaic-speaking Jews` | `τῶν Ἑλληνιστῶν ... τοὺς Ἑβραίους` | `Hellenists ... Hebrews` | Dynamic clarification of the two linguistic/cultural groups within the early Jerusalem church. |
| **Acts 7:46** | `a dwelling place for the house of Jacob` | `σκήνωμα τῷ οἴκῳ Ἰακώβ` | `a dwelling place for the God of Jacob` | Major textual variant echoing Ps 132:5 LXX: SR-GNT (with ℵ* B H) reads *oikō* (‘house’), while P74 ℵ² A C E read *Theō* (‘God’). |
