# Matthew 15–21 ODV (`dynamic`) Prose Polish Audit Report

**Scope:** `translations/nt/MAT/ch_15.json`–`ch_21.json` (7 chapters, **239 verses**, **231 verses** polished in `dynamic` only)  
**Base Text & Glossary Checked:** `data/nt/MAT/ch_15.json`–`ch_21.json` (SR-GNT + Byzantine brackets on `16:3`, `17:21`, `18:11`) and `reader/data/SYNOPTIC_ACTS_glossary.json`

---

## 1. Strict Preservation Guard (SHA-256 Proof)

Only the `dynamic` (`ODV`) field was modified. All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) were hashed via SHA-256 over canonical sorted JSON before and after editing:

- **Before SHA-256:** `ece03a4eb67ea70ede493098edf36787cc082c606375133f3360dc9634eea5d0`
- **After SHA-256:**  `ece03a4eb67ea70ede493098edf36787cc082c606375133f3360dc9634eea5d0`
- **Match:** **100% IDENTICAL**

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | ODV Delta | ODV vs OLV | Semicolons | Em-dashes | Sentences ≥32w |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| MAT 15 | 39 | 753 | 840 | 676 | -164 | -77 | 1 → 0 | 3 → 0 | 1 → 0 |
| MAT 16 | 28 | 623 | 699 | 580 | -119 | -43 | 2 → 0 | 3 → 0 | 3 → 0 |
| MAT 17 | 27 | 608 | 666 | 558 | -108 | -50 | 2 → 0 | 6 → 0 | 2 → 0 |
| MAT 18 | 35 | 840 | 900 | 741 | -159 | -99 | 0 → 0 | 5 → 0 | 1 → 0 |
| MAT 19 | 30 | 686 | 735 | 603 | -132 | -83 | 3 → 0 | 3 → 0 | 5 → 0 |
| MAT 20 | 34 | 712 | 816 | 640 | -176 | -72 | 0 → 0 | 2 → 0 | 1 → 0 |
| MAT 21 | 46 | 1,114 | 1,203 | 1,005 | -198 | -109 | 1 → 0 | 8 → 0 | 3 → 0 |
| **Total** | **239** | **5,336** | **5,859** | **4,803** | **-1,056 (-18.0%)** | **-533** | **9 → 0** | **30 → 0** | **16 → 0** |

- **Spoken-dialogue contractions (`’`):** `11 → 114` (zero contractions in narrative prose; solemn OT quotes and divine voice kept reverent).
- **ODV word/token ratio range:** `min = 0.77` (`17:26`), `max = 2.00` (`19:30`) — well inside `[0.65, 2.85]`.
- **Poetic `\n` line counts:** 100% matched to `literary` (`15:8` = 1, `15:9` = 1, `21:5` = 3, `21:42` = 4).
- **Text-critical brackets:** `[[ ... ]]` preserved intact on `16:3`, `17:21`, and `18:11`.
- **Glossary locks preserved:** `kingdom of heaven` vs. `kingdom of God` (`19:24`, `21:31`, `21:43`), `Son of Man`, `Son of God`, `teachers of the Law`, `temple courts` (`ἱερόν`), `Messiah`/`Christ`, `I tell you the truth` (`ἀμήν`), `church` (`16:18`, `18:17`), `Hades` (`16:18`), `Gehenna` (`18:9`), `slave` (`18:23–34`, `20:27`, `21:34–36`), `ransom` (`20:28`), `fulfill` (`21:4`).
- **Quote & character hygiene:** 0 straight ASCII quotes, 0 single square brackets, 0 markdown italics, NFC clean, 100% balanced outer `‘...’` and nested `“...”` across multi-verse speeches.

---

## 3. Notable Before / After Samples

- **MAT 16:21** *(cut padding + split 48w sentence)*  
  - **Before:** From that turning point onward, Jesus Christ began explaining openly to his disciples that he had to go to Jerusalem, suffer terribly at the hands of the elders, leading priests, and teachers of the Law, be put to death, and on the third day be raised to life.  
  - **After:** From then on, Jesus Christ began showing his disciples that he must go to Jerusalem and suffer greatly from the elders, chief priests, and teachers of the Law. He would be killed, and on the third day be raised to life.

- **MAT 18:4** *(removed stiff `Therefore`)*  
  - **Before:** Therefore, whoever lowers themselves to take the humble place of this little child is the greatest in the kingdom of heaven.  
  - **After:** So anyone who humbles themselves like this child is the greatest in the kingdom of heaven.

- **MAT 18:20** *(removed sentence-initial `For ` + `assemble` → `gather` + contraction)*  
  - **Before:** For wherever two or three people assemble in my name, I am right there among them.’  
  - **After:** Wherever two or three gather in my name, I’m right there among them.’

- **MAT 18:26** *(removed `"every single"` padding + contraction)*  
  - **Before:** At that, the slave dropped to his knees and bowed low before him, begging, “Master, please be patient with me, and I will pay back every single coin!”  
  - **After:** The slave fell to his knees before him and begged, “Master, be patient with me, and I’ll pay back everything!”

- **MAT 19:5–6** *(`be bound fast` → `be united`; removed `Therefore` and doublets)*  
  - **Before (19:5):** and declared, “For this reason a man will leave his father and mother and be bound fast to his wife, and the two will become one flesh”?  
  - **After (19:5):** and said, “For this reason a man will leave his father and mother and be united to his wife, and the two will become one flesh”?  
  - **Before (19:6):** So they are no longer two separate people, but one united flesh. Therefore, no human being must ever split apart what God has yoked together.’  
  - **After (19:6):** So they’re no longer two, but one flesh. No one should separate what God has joined together.’

- **MAT 19:28** *(split 44w sentence cleanly)*  
  - **Before:** Jesus answered them, ‘I tell you the truth: in the great renewal of all creation, when the Son of Man takes his seat on his radiant throne, you who have followed me will also sit on twelve thrones, governing the twelve tribes of Israel.  
  - **After:** Jesus told them, ‘I tell you the truth: when the world is made new, the Son of Man will sit on his glorious throne. Then you who have followed me will also sit on twelve thrones, judging the twelve tribes of Israel.

- **MAT 20:14** *(removed `"exact same"` padding)*  
  - **Before:** Take your pay and head home. It is my choice to give this last worker the exact same amount I gave you.  
  - **After:** Take your pay and go. I want to give this last worker the same as I gave you.

- **MAT 20:28** *(crisp, exact `λύτρον ἀντὶ πολλῶν`)*  
  - **Before:** just as the Son of Man did not come to be waited on, but to serve others and to lay down his own life as the ransom price that frees many.’  
  - **After:** just as the Son of Man didn’t come to be served, but to serve others and give his life as a ransom in place of many.’

- **MAT 21:21** *(split 42w sentence + removed em-dash + contractions)*  
  - **Before:** Jesus answered them, ‘I tell you the truth: if you hold firm faith without being torn by doubt, you will not only do what happened to this fig tree—even if you command this mountain, “Pull yourself up and plunge into the sea!” it will be done.  
  - **After:** Jesus replied, ‘I tell you the truth: if you have faith and don’t doubt, you’ll do more than what happened to this fig tree. You can even tell this mountain, “Be lifted up and thrown into the sea,” and it’ll happen.

- **MAT 21:42** *(removed `behold` + semicolon + split 38w span; exact 4 `\n` preserved)*  
  - **Before:** Jesus replied to them, ‘Have you never read what the Scriptures say:\n“The stone that the builders tossed aside\nhas now become the crowning cornerstone;\nthis is the work of the Lord,\nand it is breathtaking to behold”?  
  - **After:** Jesus asked them, ‘Haven’t you ever read in the Scriptures:\n“The stone the builders turned away\nhas become the chief cornerstone.\nThis came from the Lord,\nand it is wonderful to see”?

---

## 4. Verifier Output (`export_nt.audit_chapter`)

```text
audit_chapter(MAT, 15): errs=[], warns=[]
audit_chapter(MAT, 16): errs=[], warns=[]
audit_chapter(MAT, 17): errs=[], warns=[]
audit_chapter(MAT, 18): errs=[], warns=[]
audit_chapter(MAT, 19): errs=[], warns=[]
audit_chapter(MAT, 20): errs=[], warns=[]
audit_chapter(MAT, 21): errs=[], warns=[]
SHA-256 non-dynamic: ece03a4eb67ea70ede493098edf36787cc082c606375133f3360dc9634eea5d0 (MATCH=True)
Custom hygiene & quote-balance verifier: ISSUES (0)
```
