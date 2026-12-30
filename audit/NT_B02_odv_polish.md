# Mark 9–16 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/MRK/ch_09.json` through `ch_16.json` (`355` total verses across 8 chapters: `339` SR-GNT base verses + `16` Byzantine-only bracketed verses `9:44, 9:46, 11:26, 15:28, 16:9–20`; `3` poetry verses: `12:10, 12:11, 12:36`).  
**Note on prompt count:** The batch prompt referenced `344` verses; the actual `ch_09.json`–`ch_16.json` files contain `355` verse entries (`50+52+33+44+37+72+47+20 = 355`), all `355` of which were polished and verified.  
**Preservation Guarantee:** **ONLY** the top-level `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_09.json`–`ch_16.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `aecb364055d2d5db07139f1c7443044a42f70a7aaa9c9a79e5fffb08aa893a1d` |
| **After** | `aecb364055d2d5db07139f1c7443044a42f70a7aaa9c9a79e5fffb08aa893a1d` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **MRK 9** | 50 | 1,135 | 1,216 | **1,015** | −201 (−16.5%) | 3 → **0** | 4 → **0** | 2 → **0** |
| **MRK 10** | 52 | 1,170 | 1,236 | **1,026** | −210 (−17.0%) | 3 → **0** | 5 → **0** | 4 → **0** |
| **MRK 11** | 33 | 741 | 791 | **646** | −145 (−18.3%) | 1 → **0** | 1 → **0** | 2 → **0** |
| **MRK 12** | 44 | 1,016 | 1,066 | **864** | −202 (−18.9%) | 6 → **0** | 7 → **0** | 6 → **0** |
| **MRK 13** | 37 | 811 | 879 | **686** | −193 (−22.0%) | 3 → **0** | 8 → **0** | 5 → **0** |
| **MRK 14** | 72 | 1,621 | 1,760 | **1,390** | −370 (−21.0%) | 4 → **0** | 9 → **0** | 6 → **0** |
| **MRK 15** | 47 | 927 | 985 | **779** | −206 (−20.9%) | 1 → **0** | 11 → **0** | 1 → **0** |
| **MRK 16** | 20 | 458 | 503 | **392** | −111 (−22.1%) | 3 → **0** | 2 → **0** | 2 → **0** |
| **TOTAL** | **355** | **7,879** | **8,436** | **6,798** | **−1,638 (−19.4%)** | **24 → 0** | **47 → 0** | **28 → 0** |

- **ODV vs. OLV shift:** From **+557 words bloated** above OLV to **−1,081 words tighter** than OLV.
- **Word-to-Greek ratio range (all 355 verses, using `export_nt.audit_chapter` `ref_words`):** `0.75` (`12:33`) to `1.89` (`11:20`) — well inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Mark 9:2–3 (Cutting padded intensifiers & removing colon/filler):**
  - *Before (9:2):* Six days later, Jesus took Peter, James, and John and led them up a high mountain where they could be completely alone. There, right before their eyes, his appearance was dramatically transformed:
  - *After (9:2):* Six days later, Jesus took Peter, James, and John up a high mountain by themselves. Right before their eyes, his appearance changed.
  - *Before (9:3):* his clothes began to gleam with a dazzling whiteness far brighter than any cloth-bleacher on earth could produce.
  - *After (9:3):* His clothes turned dazzling white, whiter than anyone on earth could bleach them.
- **Mark 9:42 (Splitting 37-word sentence cleanly):**
  - *Before:* On the other hand, if anyone leads one of these humble believers in me into sin, it would be better for them to have a heavy millstone tied around their neck and be thrown into the sea.
  - *After:* Suppose someone leads one of these little ones who believe in me into sin. It’s better for them to have a heavy millstone hung around their neck and be thrown into the sea.
- **Mark 10:38 (Removing interpretive padding):**
  - *Before:* ‘You have no idea what you are asking for,’ Jesus replied. ‘Can you drink the bitter cup of suffering that I am about to drink, or be plunged into the baptism of suffering I must undergo?’
  - *After:* ‘You don’t know what you’re asking,’ Jesus told them. ‘Can you drink the cup I drink, or be baptized with the baptism I’m going through?’
- **Mark 10:45 (Removing `For ` opener, semicolon, and padding):**
  - *Before:* For even the Son of Man did not come expecting to be served; he came to serve others and to give his own life as a ransom to set many free.’
  - *After:* Even the Son of Man didn’t come to be served. He came to serve, and to give his life as a ransom for many.’
- **Mark 11:23 (Splitting 39-word sentence & tightening):**
  - *Before:* I tell you the truth: if anyone commands this very mountain, “Lift yourself up and plunge into the sea,” without wavering in their heart, trusting that what they speak is coming to pass, it will be done for them.
  - *After:* I tell you the truth, if you tell this mountain, “Be lifted up and thrown into the sea,” and don’t doubt in your heart, it will happen. Just believe that what you say is taking place.
- **Mark 12:1 (Splitting 37-word sentence & natural cadence):**
  - *Before:* Jesus then began speaking to them in parables: ‘A landowner planted a vineyard, built a stone wall around it, dug a trough for a winepress, erected a watchtower, leased the estate to tenant farmers, and traveled abroad.
  - *After:* Jesus began speaking to them in parables. ‘A man planted a vineyard and put a hedge around it. He dug a winepress pit, built a watchtower, leased it to tenant farmers, and left the country.
- **Mark 12:10–11 (OT poetry quote — exact line counts preserved, uncontracted):**
  - *After (12:10):* Haven’t you read this Scripture:\n“The stone the builders rejected\nhas become the cornerstone.
  - *After (12:11):* The Lord has done this,\nand it is marvelous in our eyes”?’
- **Mark 13:34 (Splitting 38-word sentence & removing colon/padding):**
  - *Before:* It is like a man setting off on a distant journey: he leaves his estate in the care of his slaves, granting each one authority and a specific task, and he orders the gatekeeper to stay wide awake.
  - *After:* It’s like a man going away on a journey. He leaves his house and puts his slaves in charge, each with a job. And he orders the doorkeeper to stay awake.
- **Mark 14:3 (Trimming padding & removing stiff phrasing):**
  - *Before:* While Jesus was in Bethany reclining for a meal at the home of Simon the leper, a woman walked in carrying a sealed alabaster jar filled with exceedingly expensive pure nard perfume. She snapped off the neck of the jar and poured the perfume over his head.
  - *After:* Jesus was in Bethany, eating at the house of Simon the leper. A woman came in with an alabaster jar of very costly pure nard perfume. She broke open the jar and poured it over his head.
- **Mark 14:43 (Splitting 37-word sentence & removing em-dashes):**
  - *Before:* Right at that moment, while Jesus was still speaking, Judas—one of the Twelve—appeared, leading a crowd armed with swords and wooden clubs, dispatched by the leading priests, the teachers of the Law, and the elders.
  - *After:* Right then, while he was still speaking, Judas, one of the Twelve, arrived. A crowd armed with swords and clubs came with him from the leading priests, teachers of the Law, and elders.
- **Mark 15:39 (Crisp climax preserving `Son of God` lock):**
  - *Before:* When the Roman centurion standing right in front of Jesus saw the way he died, he exclaimed, ‘Without a doubt, this man was the Son of God!’
  - *After:* When the centurion facing him saw how he died, he said, ‘Truly this man was the Son of God!’
- **Mark 16:17–18 (Byzantine Longer Ending — `[[...]]` preserved, semicolons eliminated, 37-word sentence split):**
  - *Before (16:18):* [[they will be able to handle venomous snakes, and even if they drink deadly poison it will not hurt them at all; they will place their hands on the sick, and those people will get well.’]]
  - *After (16:18):* [[They’ll pick up snakes, and if they drink anything deadly, it won’t hurt them. They’ll place hands on the sick, and they’ll recover.’]]

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("MRK", ch, src, tr)` plus structural, typographical, narrative-contraction, and glossary-lock checks across all 8 chapters:

```text
SHA256 BEFORE: aecb364055d2d5db07139f1c7443044a42f70a7aaa9c9a79e5fffb08aa893a1d
SHA256 AFTER : aecb364055d2d5db07139f1c7443044a42f70a7aaa9c9a79e5fffb08aa893a1d
SHA256 VERIFICATION: 100% IDENTICAL!

MRK 09: v=50 | OLV=1135 | ODV 1015 | ;=0 —=0 >=32w=0 | ascii=0 md=0 sbr=0 nfc=0 | q_err=0 poet_bad=0 byz_bad=0 | audit: e=0 w=0
MRK 10: v=52 | OLV=1170 | ODV 1026 | ;=0 —=0 >=32w=0 | ascii=0 md=0 sbr=0 nfc=0 | q_err=0 poet_bad=0 byz_bad=0 | audit: e=0 w=0
MRK 11: v=33 | OLV= 741 | ODV  646 | ;=0 —=0 >=32w=0 | ascii=0 md=0 sbr=0 nfc=0 | q_err=0 poet_bad=0 byz_bad=0 | audit: e=0 w=0
MRK 12: v=44 | OLV=1016 | ODV  864 | ;=0 —=0 >=32w=0 | ascii=0 md=0 sbr=0 nfc=0 | q_err=0 poet_bad=0 byz_bad=0 | audit: e=0 w=0
MRK 13: v=37 | OLV= 811 | ODV  686 | ;=0 —=0 >=32w=0 | ascii=0 md=0 sbr=0 nfc=0 | q_err=0 poet_bad=0 byz_bad=0 | audit: e=0 w=0
MRK 14: v=72 | OLV=1621 | ODV 1390 | ;=0 —=0 >=32w=0 | ascii=0 md=0 sbr=0 nfc=0 | q_err=0 poet_bad=0 byz_bad=0 | audit: e=0 w=0
MRK 15: v=47 | OLV= 927 | ODV  779 | ;=0 —=0 >=32w=0 | ascii=0 md=0 sbr=0 nfc=0 | q_err=0 poet_bad=0 byz_bad=0 | audit: e=0 w=0
MRK 16: v=20 | OLV= 458 | ODV  392 | ;=0 —=0 >=32w=0 | ascii=0 md=0 sbr=0 nfc=0 | q_err=0 poet_bad=0 byz_bad=0 | audit: e=0 w=0

TOTAL: v=355 | OLV=7879 | ODV 6798 (vs OLV -1081) | ;=0 —=0 >=32w=0 | ratio=[0.75 (12:33), 1.89 (11:20)]
ALL CHECKS PASSED WITH ZERO ISSUES!
GLOSSARY / BIBLE-ESE SCAN HITS: 0
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 8 chapters.
- **Byzantine-only `[[...]]` lock:** 16/16 preserved (`MRK 9:44, 9:46, 11:26, 15:28, 16:9–20`).
- **Poetry line counts (`\n`):** 3/3 `is_poetry: true` verses (`12:10` = 2, `12:11` = 1, `12:36` = 3) match `literary` exactly.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter (`q_err=0`); plural possessives (`widows’`, `moneychangers’`, `sellers’`) properly verified; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks (`SYNOPTIC_ACTS_glossary.json`):** Zero hits on scan. Standardized `kingdom of God` (never `kingdom of heaven`), `Son of Man`, `Son of God`, `teachers of the Law` (0× `scribe`), `leading priests` (0× `chief priest`, aligned `11:18`), `inner sanctuary` (`ναός`) vs. `temple courts` (`ἱερόν`), `Messiah` (0× `Christ` in titular contexts), `I tell you the truth`, `impure spirit`, `Gehenna` (0× `hell`), `Holy Spirit`, `authority`, `miraculous signs`, `good news`, `slave`, `deep compassion`.
- **Dialogue contractions & Bible-ese:** Natural curly-apostrophe (`’`) contractions throughout spoken dialogue; zero verb contractions in narrative prose; zero sentence-initial `For`, `Therefore`, `behold`, `assemble`, `multitude`, `Now it happened`, or `Indeed`. Uncontracted dignified cadence preserved in poetry/OT citations.

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **MRK 9:29** | `prayer and fasting` | `ἐν προσευχῇ καὶ νηστείᾳ` | `prayer` (omitting `and fasting`) | SR-GNT includes `καὶ νηστείᾳ`; major early Alexandrian witnesses (`ℵ*`, `B`, `0274`, `k`) omit it, viewing `and fasting` as an early ascetic expansion. |
| **MRK 9:49** | `salted with fire` | `Πᾶς γὰρ πυρὶ ἁλισθήσεται` | `purified / tested by fire` (or `preserved through fiery trials`) | Metaphor of fire as purifying covenant seasoning echoing Lev 2:13; some Byzantine witnesses append `and every sacrifice will be salted with salt`. |
| **MRK 11:22** | `Have faith in God.` | `Ἔχετε πίστιν Θεοῦ` | `Have the faithfulness of God` / `Share God’s own faith` | Most scholars read an objective genitive (`faith in God`), though a subjective genitive (`God’s faithfulness`) is grammatically possible. |
| **MRK 13:29** | `know he’s near, right at the door` | `γινώσκετε ὅτι ἐγγύς ἐστιν ἐπὶ θύραις` | `know it is near, right at the door` | The impersonal third-person verb has no explicit subject: it could refer either to the coming Son of Man (`he`) or to the end/destruction (`it`). |
| **MRK 14:3** | `pure nard perfume` | `μύρου, νάρδου πιστικῆς πολυτελοῦς` | `liquid nard` or `genuine spikenard` | The rare adjective `πιστικῆς` is debated: it may derive from `πιστός` (`genuine / pure`), `πίνω` (`liquid / drinkable`), or a transliterated Aramaic/Latin loanword for `spikenard`. |
| **MRK 14:41** | `Enough!` | `Ἀπέχει` | `It is settled` / `The account is paid` / `Time is up` | In koine papyri, `ἀπέχει` often serves as a commercial receipt formula (`paid in full`); in context it can carry either impatient finality (`Enough!`) or grim ironical closure (`It’s settled`). |
| **MRK 14:72** | `Before a rooster crows` | `Πρὶν ἀλέκτορα φωνῆσαι` | `Before a rooster crows twice` | SR-GNT omits `δὶς` (`twice`) in `14:72` (present in `14:30` and in Byzantine/Western witnesses at `14:72`). ODV faithfully tracks SR-GNT in both verses. |
| **MRK 15:39** | `the Son of God` | `Υἱὸς Θεοῦ` | `a son of God` | Anarthrous qualitative predicate on the lips of a Roman centurion. Mark’s readers hear full Christological confession (`1:1`), whereas a first-century pagan soldier could originally have meant a divine/heroic `son of God`. |
