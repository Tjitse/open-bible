# Matthew 8–14 ODV (`dynamic`) Polish Report

**Scope:** `json/nt/MAT/ch_08.json` – `ch_14.json` (**288 verses** across 7 chapters)  
**Fields Modified:** `dynamic` (`ODV`) ONLY. Zero modifications to `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, or any glossary/source file.

---

## 1. Non-`dynamic` Integrity Proof (SHA-256)

Computed over canonicalized JSON (`sort_keys=True`, `ensure_ascii=False`) of all fields except `verse["dynamic"]` across `ch_08.json`–`ch_14.json`:

- **Before:** `4567d2b6771cdeeeb4fe3b8013a13669fbbf304ccb428f72a431c140c0816081`
- **After:**  `4567d2b6771cdeeeb4fe3b8013a13669fbbf304ccb428f72a431c140c0816081`
- **Status:** **100% IDENTICAL**

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | Semicolons | Em-dashes | Sentences ≥32w | `For ` Openers | `Therefore` | `multitude` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| MAT 08 | 34 | 741 | 798 | 681 | −117 | 3 → 0 | 1 → 0 | 1 → 0 | 0 → 0 | 0 → 0 | 0 → 0 |
| MAT 09 | 38 | 808 | 868 | 746 | −122 | 3 → 0 | 6 → 0 | 3 → 0 | 0 → 0 | 0 → 0 | 0 → 0 |
| MAT 10 | 42 | 902 | 971 | 804 | −167 | 15 → 0 | 8 → 0 | 5 → 0 | 1 → 0 | 1 → 0 | 0 → 0 |
| MAT 11 | 30 | 665 | 790 | 625 | −165 | 0 → 0 | 9 → 0 | 3 → 0 | 4 → 0 | 0 → 0 | 0 → 0 |
| MAT 12 | 50 | 1,094 | 1,242 | 1,019 | −223 | 0 → 0 | 10 → 0 | 6 → 0 | 4 → 0 | 0 → 0 | 0 → 0 |
| MAT 13 | 58 | 1,294 | 1,394 | 1,195 | −199 | 5 → 0 | 8 → 0 | 5 → 0 | 2 → 0 | 0 → 0 | 1 → 0 |
| MAT 14 | 36 | 683 | 776 | 648 | −128 | 0 → 0 | 2 → 0 | 0 → 0 | 1 → 0 | 0 → 0 | 0 → 0 |
| **TOTAL** | **288** | **6,187** | **6,839** | **5,718** | **−1,121 (−16.4%)** | **26 → 0** | **44 → 0** | **23 → 0** | **12 → 0** | **1 → 0** | **1 → 0** |

*ODV moved from +652 words longer than OLV (+10.5%) to **469 words tighter than OLV (−7.6%)** while preserving 100% of Koine Greek meaning.*

---

## 3. Notable Before / After Samples

- **MAT 8:9** (cut padding + 2 semicolons + dialogue contraction):
  - *Before:* `I know how authority works, because I myself serve under superior officers and have soldiers under my command. When I tell one soldier, “Go,” he goes; when I tell another, “Come,” he comes; and when I tell my slave, “Do this,” he does it.’`
  - *After:* `I’m a man under authority myself, with soldiers under me. I tell one, “Go,” and he goes. I tell another, “Come,” and he comes. I tell my slave, “Do this,” and he does it.’`
- **MAT 8:21** (smoothed request):
  - *Before:* `Then another of his disciples said to him, ‘Lord, first let me go home and bury my father.’`
  - *After:* `Another disciple said to him, ‘Lord, let me go and bury my father first.’`
- **MAT 10:32** (removed `Therefore` + semicolon):
  - *Before:* `Therefore, everyone who openly stands up for me before people, I myself will openly claim before my Father in heaven;`
  - *After:* `Everyone who acknowledges me before others, I’ll also acknowledge before my Father in heaven.`
- **MAT 11:28–30** (trimmed amplification, removed em-dash & `For ` opener, added dialogue contractions):
  - *Before (v. 28):* `Come to me, every one of you who is exhausted from hard labor and weighed down by crushing loads, and I myself will refresh you.`
  - *After (v. 28):* `Come to me, all of you who are weary and carrying heavy loads, and I’ll give you rest.`
  - *Before (v. 30):* `For the yoke I offer fits gently without chafing, and the load I ask you to carry is light.’`
  - *After (v. 30):* `My yoke is easy to wear, and the burden I give you is light.’`
- **MAT 12:41–42** (split 35w/38w em-dash chains, preserved neuter `πλεῖον` = *something greater*):
  - *Before (v. 41):* `The men of Nineveh will rise up in the courtroom on judgment day alongside this generation and condemn it, because they repented when they heard Jonah’s message—and look, someone far greater than Jonah is right here!`
  - *After (v. 41):* `The people of Nineveh will stand up at the judgment with this generation and condemn it, because they repented at Jonah’s message. Look, something greater than Jonah is here!`
- **MAT 13:2** (removed `entire multitude`):
  - *Before:* `Huge crowds pressed in around him, so he climbed into a boat and sat offshore while the entire multitude stood listening along the beach.`
  - *After:* `Such large crowds gathered around him that he got into a boat and sat down, while the whole crowd stood along the shore.`
- **MAT 13:14–15** (`is_poetry: true`, exact 2 + 6 newlines preserved; cut `completely true`, `calloused and thick`, `For `, em-dash, and 44w run-on):
  - *Before (v. 15):* `For the heart of this people has grown calloused and thick,\ntheir ears can barely hear,\nand they have squeezed their own eyes shut—\notherwise their eyes might see,\ntheir ears might hear,\ntheir heart might understand and turn back to me,\nand I would heal them.”`
  - *After (v. 15):* `This people’s heart has grown dull,\ntheir ears can barely hear,\nand they’ve closed their eyes.\nOtherwise their eyes might see,\ntheir ears might hear,\ntheir heart might understand and turn back,\nand I’d heal them.”`
- **MAT 14:6–11** (crisp modern pacing without trailing clause chains):
  - *After (vv. 6–7):* `On Herod’s birthday, the daughter of Herodias danced before the guests and delighted Herod.` / `He was so pleased that he promised with an oath to give her whatever she asked for.`

---

## 4. Verifier & Hard-Gate Results

- **`export_nt.audit_chapter("MAT", ch, src, tr)`:**
  - `MAT 08`: `errs=[], warns=[]` (ratio range `0.88–1.77`)
  - `MAT 09`: `errs=[], warns=[]` (ratio range `0.80–2.00`)
  - `MAT 10`: `errs=[], warns=[]` (ratio range `0.70–1.75`)
  - `MAT 11`: `errs=[], warns=[]` (ratio range `0.78–2.10`)
  - `MAT 12`: `errs=[], warns=[]` (ratio range `0.72–1.73`)
  - `MAT 13`: `errs=[], warns=[]` (ratio range `0.79–1.73`)
  - `MAT 14`: `errs=[], warns=[]` (ratio range `0.82–1.89`)
- **Poetry line counts (`\n` matching `literary`):** 11/11 exact match (`8:17`, `10:35`, `10:36`, `11:10`, `12:18`, `12:19`, `12:20`, `12:21`, `13:14`, `13:15`, `13:35`).
- **Curly quote balance (`‘ ’` outer, `“ ”` nested):** 7/7 chapters 100% balanced across multi-verse speeches.
- **Formatting & typography:** Zero straight ASCII quotes (`'`, `"`), zero single brackets `[...]`, zero markdown italics, 100% Unicode NFC clean, zero contractions in narrative prose (natural contractions standardized inside spoken dialogue only).
- **Glossary & parable locks verified:** `kingdom of heaven` (`8:11`, `10:7`, `11:11–12`, `13:11, 24, 31, 33, 44–45, 47, 52`) vs. `kingdom of God` (`12:28`), `Son of Man`, `Son of God`, `teacher(s) of the Law`, `Messiah` (`11:2`), `I tell you the truth`, `brothers and sisters` (`12:49`), `Servant` (`12:18`), `temple courts` (`12:5–6`), `Gehenna` (`10:28`) vs. `Hades` (`11:23`), `Satan` (`12:26`) vs. `devil` (`13:39`), `deep compassion` (`9:36`, `14:14`), and all Matthew 13 parable images (`seed`, `footpath`, `rocky ground`, `thorns`, `fertile soil`, `hundred, sixty, or thirty times`, `weeds`, `mustard seed`, `yeast`, `hidden treasure`, `fine pearl(s)`, `dragnet`).
