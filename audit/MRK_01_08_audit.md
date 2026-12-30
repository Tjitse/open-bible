# Pass 2 Adversarial Fidelity & Clean-Room Audit Log — Gospel of Mark 1–8 (`MRK`)

- **Scope:** Gospel of Mark, Chapters 1–8 (`MRK 1:1–8:38`, 8 chapters, 323 verses)
- **Translator Model (Pass 1):** Gemini Neon (XHigh)
- **Auditor Model (Pass 2):** Gemini Helium (High)
- **Base Text:** Statistical Restoration Greek New Testament (SR-GNT, CC BY 4.0) cross-checked against Robinson-Pierpont Byzantine Majority Text (Public Domain)
- **Governance & Glossary:** `CHARTER.md`, `data/nt/glossary_synoptics_acts.json` (65 locked Synoptics & Acts lemmas)
- **Final Status:** **PASSED — 0 errors, 0 warnings (`export_nt.audit_chapter`)**
- **Canonical Outputs:** `translations/nt/MRK/ch_01.json` through `ch_08.json`
- **Total Applied Edits:** **48** (Ch 1: 6 • Ch 2: 10 • Ch 3: 5 • Ch 4: 8 • Ch 5: 5 • Ch 6: 4 • Ch 7: 3 • Ch 8: 7)

---

## 1. Automated Hard-Gate Certificate

| Chapter | Verses | `export_nt` Errors | `export_nt` Warnings | `auditor_model` |
|---|---:|---:|---:|---|
| `MRK 1` | 45 | 0 | 0 | Gemini Helium (High) |
| `MRK 2` | 28 | 0 | 0 | Gemini Helium (High) |
| `MRK 3` | 35 | 0 | 0 | Gemini Helium (High) |
| `MRK 4` | 41 | 0 | 0 | Gemini Helium (High) |
| `MRK 5` | 43 | 0 | 0 | Gemini Helium (High) |
| `MRK 6` | 56 | 0 | 0 | Gemini Helium (High) |
| `MRK 7` | 37 | 0 | 0 | Gemini Helium (High) |
| `MRK 8` | 38 | 0 | 0 | Gemini Helium (High) |
| **Total** | **323** | **0** | **0** | **All 8 finalized** |

- **Single Brackets (`[...]`):** Zero occurrences in `OLV` or `ODV` across all 323 verses.
- **Double Brackets (`[[ ... ]]`):** Strictly limited to **`MRK 7:16`** (`byzantine_only: true`), wrapping the exact Robinson-Pierpont Byzantine text (`Εἴ τις ἔχει ὦτα ἀκούειν ἀκουέτω.`) across all 3 tiers.
- **Quotes:** Zero straight ASCII quotes (`'` / `"`) anywhere in `analytical`, `literary`, `dynamic`, `exegetical_note`, or pericope titles. 100% balanced curly quotes (`‘ ’` and `“ ”`) across all 8 chapters (including multi-verse quotation spans such as `7:6–7`).
- **Word Ratios:** Strictly **`0.67x–2.40x`** vs. SR-GNT token counts (and vs. RP Byzantine word count for `7:16`), comfortably inside the required `0.65x–2.85x` gate.
- **Papyrus Notation:** Zero ASCII papyrus labels (`P45`, etc.); 100% Unicode superscripts (`𝔓⁴⁵`, `𝔓⁸⁸`).
- **Narrative Historical Presents (Charter Rule 1):** 100% of Markan narrative historical presents verified retained in `OAV` and converted to past tense in `OLV` (outside direct speech and timeless citations/present-tense ethnographic notes such as `7:3–4` and `3:17` glosses).
- **OAV Particle Audit:** Zero dropped `γάρ`, `οὖν`, `πάλιν`, `οὔπω`, `οὐκέτι`, or `ἀλλά` tokens across all 323 verses (and refined `δέ` at `7:7`).

---

## 2. SR-GNT Cruxes & Manuscript Witness Verification

| Reference | SR-GNT Base / Crux | Status & Verification |
|---|---|---|
| `MRK 1:1` | Anarthrous `Υἱοῦ Θεοῦ` (`B D W`); `ℵ* Θ 28` omission noted | **Audited & Edited:** Removed `"the"` before `Son of God` in `OLV` and `ODV` to reflect SR-GNT anarthrous text and break verbatim ESV/RSV/NRSV/NASB/KJV/NLT echoes. `ℵ* Θ 28` homoioteleuton note verified. |
| `MRK 1:41` | `σπλαγχνισθείς` (`ℵ A B C L W 𝔐`) vs. Western `D` / Old Latin `ὀργισθείς` | **Verified:** Retains visceral `compassion` across all 3 tiers; Western `D` (`a d ff² r¹`) `ὀργισθείς` note verified accurate. |
| `MRK 3:14` | `οὓς καὶ ἀποστόλους ὠνόμασεν` (`ℵ B C* Θ`) vs. Byzantine omission | **Audited & Edited:** Clause preserved in all 3 tiers with accurate Byzantine omission note; `OLV` active voice restored (`so that he might send them forth` for `ἵνα ἀποστέλλῃ αὐτούς`). |
| `MRK 3:29` | `αἰωνίου ἁμαρτήματος` (`ℵ B L Δ W`) vs. BYZ `αἰωνίου κρίσεως` | **Verified:** Exact SR-GNT rendering (`eternal sin`) across all 3 tiers with accurate variant note. |
| `MRK 5:36` | `παρακούσας` (`ℵ* B L W Δ`) vs. BYZ `εὐθέως ἀκούσας` | **Verified:** Dual sense (`overheard / disregarded`) faithfully represented and explained. |
| `MRK 5:41` | `Ταλιθά, κούμ` (`ℵ B C L W`) vs. BYZ `κοῦμι` | **Verified:** Aramaic preserved verbatim with accurate `κούμ` vs. `κοῦμι` and `ἔγειρε` vs. `ἔγειραι` notes. |
| `MRK 6:20` | `πολλὰ ἠπόρει` (`ℵ B L W Θ`) vs. BYZ `πολλὰ ἐποίει` | **Verified:** Rendered `greatly perplexed` (`OAV`) / `deeply perplexed` (`OLV`) / `deeply conflicted` (`ODV`); note accurate. |
| `MRK 6:22` | `αὐτοῦ Ἡρῳδιάδος` (`ℵ B D L Δ`) vs. BYZ `αὐτῆς τῆς Ἡρῳδιάδος` | **Verified:** Harder earliest reading preserved across all 3 tiers with accurate Josephus/Salome apparatus note. |
| `MRK 7:16` | Byzantine-only (`Εἴ τις ἔχει ὦτα ἀκούειν ἀκουέτω.`) | **Verified:** `byzantine_only: true` and `[[ ... ]]` wrapping exact RP Byzantine text in `OAV`, `OLV`, and `ODV`; Alexandrian omission witnesses verified. |
| `MRK 7:19` | Masculine `Καθαρίζων` (`ℵ A B L W Δ Θ`) vs. BYZ neuter `καθαρίζον` | **Verified:** Preserved as Markan editorial aside in all 3 tiers with accurate grammatical crux note. |
| `MRK 7:34` | `Ἐφφαθά` (`Διανοίχθητι`) | **Verified:** Aramaic transliteration and translation accurately rendered across all 3 tiers. |
| `MRK 8:12` | Hebraic oath `εἰ δοθήσεται` | **Verified:** Preserved structurally in `OAV` (`if a sign will be given to this generation!`) and unpacked as emphatic negation in `OLV`/`ODV`, with full Semitic oath note. |
| `MRK 8:16` | SR-GNT `Ὅτι ἄρτους οὐκ ἔχουσιν` (`B D`) vs. BYZ `λέγοντες ὅτι Ἄρτους οὐκ ἔχομεν` | **Verified:** Indirect causal discourse preserved in all 3 tiers with accurate variant note. |

### Papyrus Witness Check (`𝔓⁴⁵` & `𝔓⁸⁸`)
- `𝔓⁸⁸` (4th c., cited at `2:1`): Confirmed extant across `2:1–26`.
- `𝔓⁴⁵` (c. 250 CE): Confirmed extant ONLY in fragmentary blocks (`4:36–40`, `5:15–26`, `5:38–6:3`, `6:15–25`, `6:36–50`, `7:3–15`, `7:25–8:1`, `8:10–26`, `8:34–9:9`, etc.). Every citation of `𝔓⁴⁵` in Chapters 4–8 (`4:36`, `5:16`, `5:38`, `6:2–3`, `6:16`, `6:25`, `6:36`, `6:45`, `6:48`, `6:50`, `7:4–6`, `7:8`, `7:12`, `7:14`, `7:25`, `7:31`, `8:1`, `8:10`, `8:12`, `8:15`, `8:17`, `8:21`, `8:23`, `8:26`, `8:34`) falls within extant blocks; notes at **`4:36`**, **`6:3`**, and **`8:10`** were tightened to state fragmentary/lacunose boundaries explicitly without overclaiming damaged letters.

---

## 3. Locked Glossary Compliance Summary

- **`εὐθύς / εὐθέως` (G2112):** Fixed 3 softened `OLV` renderings (`1:21`, `1:23`, `1:29`) and 1 softened `ODV` rendering (`4:16`) to preserve Markan immediacy.
- **`πνεῦμα ἀκάθαρτον` vs. `δαιμόνιον`:** 100% locked across all 323 verses (`unclean spirit` in `OAV`/`OLV`, `impure spirit` in `ODV`; `demon` across all 3 tiers).
- **`υἱὸς τοῦ ἀνθρώπου`, `υἱὸς τοῦ Θεοῦ`, `Πνεῦμα Ἅγιον`:** 100% locked (`Son of Man`, `Son of God`, `Holy Spirit`) across all 3 tiers with 0 misses.
- **`βασιλεία τοῦ Θεοῦ`, `σπλαγχνίζομαι`, `παραβολή`, `Χριστός`, `Κύριος`, `δεῖ`, `παρρησία`, `σταυρός`, `ὑποκριτής`:** 100% locked across all 3 tiers.
- **`ἀδελφοί` (`3:31–35`):** Biological `brothers` strictly preserved across all 3 tiers in `3:31–33`; fictive congregational kinship in `3:34` strictly locked as `brothers` (`OAV`) and inclusive `brothers and sisters` (`OLV` & `ODV`).
- **`ἁμαρτωλός` (`2:15`):** Fixed `ODV` drift (`social outcasts` → `sinners`).
- **`ἰδού` (`5:22`):** Fixed `ODV` drift (`Just then` → `Look—`).
- **`ἀκολουθέω` (`5:24`):** Fixed `ODV` drift (`trailed along` → `followed closely`).

---

## 4. Itemized Edit Log (All 48 Changes)

### Chapter 1 (6 edits)
1. **`MRK 1:1` (`literary`)** — *SR-GNT anarthrous `Υἱοῦ Θεοῦ` & clean-room originality (ESV/RSV/NRSV/NASB/KJV echo):*
   - Before: `The beginning of the gospel of Jesus Christ, the Son of God.`
   - After: `The beginning of the gospel of Jesus Christ, Son of God.`
2. **`MRK 1:1` (`dynamic`)** — *Clean-room originality (NLT echo) & anarthrous `Υἱοῦ Θεοῦ`:*
   - Before: `Here begins the good news about Jesus the Messiah, the Son of God.`
   - After: `This marks the opening of the good news concerning Jesus the Messiah, Son of God.`
3. **`MRK 1:21` (`literary`)** — *Locked glossary `εὐθύς`:*
   - Before: `They went into Capernaum, and as soon as the Sabbath arrived, he entered the synagogue and began to teach.`
   - After: `They went into Capernaum, and immediately on the Sabbath he entered the synagogue and began to teach.`
4. **`MRK 1:23` (`literary`)** — *Locked glossary `εὐθύς` & breaks NIV echo (`Just then`):*
   - Before: `Just then there was in their synagogue a man with an unclean spirit, and he cried out,`
   - After: `Immediately there was in their synagogue a man with an unclean spirit, and he cried out,`
5. **`MRK 1:24` (`analytical`)** — *SR-GNT gentilic vocative `Ναζαρηνέ` precision:*
   - Before: `...Jesus [of] Nazareth?...`
   - After: `...Jesus [the] Nazarene?...`
6. **`MRK 1:29` (`literary`)** — *Locked glossary `εὐθύς`:*
   - Before: `As soon as he left the synagogue, he went with James and John into the house of Simon and Andrew.`
   - After: `Immediately upon leaving the synagogue, he went with James and John into the house of Simon and Andrew.`

### Chapter 2 (10 edits)
7. **`MRK 2:10` (`literary`)** — *Removed ungrounded addition `turned and` (`λέγει τῷ παραλυτικῷ`):*
   - Before: `...—he turned and said to the paralyzed man—`
   - After: `...—he said to the paralyzed man—`
8. **`MRK 2:10` (`dynamic`)** — *Removed ungrounded motion verb `turned`:*
   - Before: `...Then Jesus turned to the paralyzed man and told him,`
   - After: `...Then Jesus spoke directly to the paralyzed man:`
9. **`MRK 2:12` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NIV/NRSV echo):*
   - Before: `...saying, ‘We have never seen anything like this!’`
   - After: `...saying, ‘Never have we witnessed the like of this!’` (also tightened `picking up his mat, he walked out before them all, so that everyone stood amazed...`)
10. **`MRK 2:12` (`dynamic`)** — *Clean-room originality:*
    - Before: `...exclaiming, ‘We have never seen anything like this before!’`
    - After: `...exclaiming, ‘Nothing like this has ever happened before our eyes!’`
11. **`MRK 2:15` (`dynamic`)** — *Locked glossary `ἁμαρτωλός` (`sinner`):*
    - Before: `...many tax collectors and social outcasts joined Jesus...`
    - After: `...many tax collectors and sinners joined Jesus...`
12. **`MRK 2:17` (`literary`)** — *Clean-room originality (breaks close ESV echo):*
    - Before: `...‘Those who are well have no need of a physician, but those who are sick;...`
    - After: `...‘The healthy have no need of a physician, only the ailing do;...`
13. **`MRK 2:21` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo):*
    - Before: `No one sews a patch of unshrunk cloth onto an old cloak; otherwise, the new piece pulls away from the old, and a worse tear results.`
    - After: `No one stitches a patch of unshrunk cloth onto a worn garment; otherwise, the new piece pulls away from the old, leaving a worse tear.`
14. **`MRK 2:22` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo):*
    - Before: `And no one pours new wine into old wineskins; otherwise, the wine will burst the skins, and both the wine and the skins are lost. Instead, new wine must be put into fresh wineskins.’`
    - After: `Nor does anyone pour newly pressed wine into old wineskins; otherwise, the wine will burst the skins, ruining wine and skins alike. Rather, new wine belongs in fresh wineskins.’`
15. **`MRK 2:27` (`literary`)** — *Clean-room originality (breaks verbatim NRSV echo) & eventive `ἐγένετο`:*
    - Before: `Then he said to them, ‘The Sabbath was made for humankind, not humankind for the Sabbath;`
    - After: `Then he said to them, ‘The Sabbath came into being for humankind, and not humankind for the Sabbath;`
16. **`MRK 2:28` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NRSV/NIV echo); keeps locked `Son of Man` & `Lord`:*
    - Before: `so the Son of Man is Lord even of the Sabbath.’`
    - After: `therefore the Son of Man is Lord even over the Sabbath.’`

### Chapter 3 (5 edits)
17. **`MRK 3:14` (`literary`)** — *Restored active Greek voice (`ἵνα ἀποστέλλῃ αὐτούς`):*
    - Before: `He appointed twelve—whom he also named apostles—to be with him, and to be sent out to proclaim the message`
    - After: `He appointed twelve—whom he also named apostles—so that they might be with him, and that he might send them forth to proclaim the message`
18. **`MRK 3:24` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NIV/NRSV echo):*
    - Before: `If a kingdom is divided against itself, that kingdom cannot stand.`
    - After: `If a kingdom is split against itself, that kingdom cannot endure.`
19. **`MRK 3:25` (`literary`)** — *Clean-room originality & consistency with `3:24`:*
    - Before: `And if a household is divided against itself, that household will not be able to stand.`
    - After: `And if a household is split against itself, that household will not be able to endure.`
20. **`MRK 3:26` (`literary`)** — *Consistency with `3:24–25` & `ἀλλά` precision:*
    - Before: `So if Satan has risen up against himself and is divided, he cannot stand, but his end has come.`
    - After: `So if Satan has risen up against himself and is split, he cannot endure; rather, his end has come.`
21. **`MRK 3:35` (`literary`)** — *Clean-room originality (breaks verbatim NRSV/ESV/NIV echo):*
    - Before: `For whoever does the will of God is my brother and sister and mother.’`
    - After: `Whoever carries out God’s will is my brother, and sister, and mother.’`

### Chapter 4 (8 edits)
22. **`MRK 4:3` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NASB echo); preserves `ἰδού`:*
    - Before: `‘Listen! Behold, a sower went out to sow.`
    - After: `‘Listen! Behold, a sower went forth to cast seed.`
23. **`MRK 4:4` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo):*
    - Before: `As he sowed, some seed fell along the footpath, and the birds came and devoured it.`
    - After: `As he sowed, some seed fell beside the path, and the birds came and consumed it.`
24. **`MRK 4:16` (`dynamic`)** — *Locked glossary `εὐθύς`:*
    - Before: `Others are like seed scattered on rocky soil: as soon as they hear the message, they welcome it eagerly with joy,`
    - After: `Others are like seed scattered on rocky soil: when they hear the message, they immediately welcome it with joy,`
25. **`MRK 4:17` (`literary`)** — *Clean-room originality & sharper `σκανδαλίζονται` metaphor:*
    - Before: `yet they have no root in themselves and endure only for a season; then, when affliction or persecution arises on account of the word, they immediately fall away.`
    - After: `yet they have no root within themselves and endure only for a brief season; then, when hardship or persecution breaks out because of the word, they stumble at once.`
26. **`MRK 4:24` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo):*
    - Before: `And he said to them, ‘Take heed to what you hear: with the measure you use, it will be measured back to you, and still more will be added to you.`
    - After: `And he said to them, ‘Pay close heed to what you hear: by the very measure you measure out, it will be measured back to you—and even more will be added to you.`
27. **`MRK 4:25` (`literary`)** — *Clean-room originality (breaks close NRSV/ESV echo):*
    - Before: `For to the one who has, more will be given; and from the one who does not have, even what they have will be taken away.’`
    - After: `For whoever has will be given more; and whoever does not have—even what they hold will be taken from them.’`
28. **`MRK 4:36` (`exegetical_note`)** — *Manuscript witness precision on `𝔓⁴⁵`:*
    - Before: `...begins at 4:36–40.`
    - After: `...begins fragmentarily at 4:36–40 (preserving only scattered leaves across Mark 4–9 and 11–12).`
29. **`MRK 4:39` (`literary`)** — *Clean-room originality & `πεφίμωσο` echo of `1:25`:*
    - Before: `Roused from sleep, he rebuked the wind and said to the sea, ‘Silence! Be still!’ Then the wind died down, and there fell a great calm.`
    - After: `Roused from sleep, he rebuked the wind and spoke to the sea, ‘Hush! Be muzzled!’ Then the wind ceased, and a great calm settled over the water.`

### Chapter 5 (5 edits)
30. **`MRK 5:15` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NRSV echo):*
    - Before: `They came to Jesus and beheld the demon-possessed man—the very one who had harbored the legion—sitting there clothed and in his right mind; and terror seized them.`
    - After: `They came to Jesus and saw the demon-possessed man—the very one who had carried the legion—seated calmly, dressed, and restored to his right mind; and dread seized them.`
31. **`MRK 5:22` (`dynamic`)** — *Locked glossary `ἰδού`:*
    - Before: `Just then a synagogue leader named Jairus arrived; as soon as he saw Jesus, he threw himself down at his feet`
    - After: `Look—a synagogue leader named Jairus arrived; the moment he saw Jesus, he threw himself down at his feet`
32. **`MRK 5:24` (`dynamic`)** — *Locked glossary `ἀκολουθέω`:*
    - Before: `Jesus went with him at once, while a massive crowd trailed along, jostling and squeezing him from every side.`
    - After: `Jesus went with him at once, while a massive crowd followed closely, jostling and squeezing him from every side.`
33. **`MRK 5:34` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NRSV/RSV echo) & primary locked `σῴζω`:*
    - Before: `And he said to her, ‘Daughter, your faith has made you well; go in peace, and remain healed of your affliction.’`
    - After: `And he said to her, ‘Daughter, your faith has saved you; depart in peace, and remain healed from your affliction.’`
34. **`MRK 5:43` (`literary`)** — *Clean-room originality (breaks close ESV echo):*
    - Before: `He gave them strict orders that no one should learn of this, and told them to give her something to eat.`
    - After: `He charged them strictly that no one should learn of this, and directed them to bring her something to eat.`

### Chapter 6 (4 edits)
35. **`MRK 6:3` (`exegetical_note`)** — *Manuscript witness precision on `𝔓⁴⁵`:*
    - Before: `notably, 𝔓⁴⁵ (with f¹³) assimilates to Matt 13:55 with...`
    - After: `notably, 𝔓⁴⁵ (partly lacunose here, alongside f¹³) assimilates to Matt 13:55 with...`
36. **`MRK 6:34` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NIV/NRSV echo):*
    - Before: `When he stepped ashore, he saw a great crowd, and he was moved with compassion for them, because they were like sheep without a shepherd; and he began to teach them many things.`
    - After: `When he stepped ashore, he saw a vast crowd, and he was moved with compassion for them, for they were as sheep lacking a shepherd; and he began teaching them many things.`
37. **`MRK 6:37` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NIV/NRSV/NASB echo):*
    - Before: `But he answered them, ‘You give them something to eat.’ And they said to him, ‘Are we to go and spend two hundred denarii on bread and give it to them to eat?’`
    - After: `Yet he answered them, ‘Give them something to eat yourselves.’ And they asked him, ‘Should we go and spend two hundred denarii on loaves to give them to eat?’`
38. **`MRK 6:50` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NRSV echo) & present imperative `μὴ φοβεῖσθε`:*
    - Before: `for they all saw him and were terrified. Immediately he spoke to them and said, ‘Take heart, it is I; do not be afraid.’`
    - After: `for they all saw him and were terrified. Immediately he spoke with them and said, ‘Take courage! It is I; stop being afraid.’`

### Chapter 7 (3 edits)
39. **`MRK 7:7` (`analytical`)** — *Transparent `OAV` rendering of Greek particle `δέ`:*
    - Before: `in-vain indeed they revere me, teaching [as] teachings [the] precepts of men.”`
    - After: `and in-vain they revere me, teaching [as] teachings [the] precepts of men.”`
40. **`MRK 7:15` (`literary`)** — *Clean-room originality (breaks close NRSV echo):*
    - Before: `there is nothing outside a person that by entering in can defile them; rather, it is the things that come out of a person that defile them.’`
    - After: `nothing outside a person that enters into them can defile them; rather, what comes forth out of a person is what defiles them.’`
41. **`MRK 7:37` (`literary`)** — *Clean-room originality (breaks verbatim ESV echo):*
    - Before: `They were astounded beyond all measure, saying, ‘He has done all things well! He even makes the deaf hear and the mute speak.’`
    - After: `They were astounded beyond all measure, saying, ‘Everything he has done, he has done well! Even the deaf he causes to hear, and the mute to speak.’`

### Chapter 8 (7 edits)
42. **`MRK 8:10` (`exegetical_note`)** — *Manuscript witness precision on damaged `𝔓⁴⁵` leaf:*
    - Before: `(compare parallel Matt 15:39, which led Western witnesses D and Old Latin to substitute Μελεγαδά / Μαγαδάν; 𝔓⁴⁵ reads Μαγδαλάν).`
    - After: `(compare parallel Matt 15:39, which led witnesses such as D and Old Latin to substitute Μελεγαδά / Μαγαδάν, while W, Θ, and f¹³ attest Magdala/Mageda-type forms; 𝔓⁴⁵ is partly damaged here).`
43. **`MRK 8:31` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo):*
    - Before: `Then he began to teach them that the Son of Man must suffer many things, be rejected by the elders, the chief priests, and the scribes, be put to death, and after three days rise again.`
    - After: `Then he began to teach them that the Son of Man must endure many things, be rejected by the elders, the chief priests, and the scribes, be killed, and after three days rise again.`
44. **`MRK 8:34` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo); keeps locked `follow` & `cross`:*
    - Before: `Then he summoned the crowd along with his disciples and said to them, ‘If anyone wishes to follow after me, let them deny themselves, take up their cross, and follow me.`
    - After: `Then he summoned the crowd along with his disciples and said to them, ‘If anyone wills to come behind me, let them renounce themselves, shoulder their cross, and follow me.`
45. **`MRK 8:35` (`literary`)** — *Clean-room originality (breaks verbatim ESV/NIV/NRSV echo):*
    - Before: `For whoever wants to save their life will lose it; yet whoever loses their life for my sake and for the gospel will save it.`
    - After: `For whoever seeks to save their life will lose it; yet whoever loses their life on account of me and of the gospel will save it.`
46. **`MRK 8:36` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo):*
    - Before: `For what does it profit a person to gain the entire world and yet forfeit their life?`
    - After: `For what advantage is it for a person to gain the entire world and yet forfeit their life?`
47. **`MRK 8:37` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo):*
    - Before: `For what could a person give in exchange for their life?`
    - After: `Indeed, what could anyone offer as an exchange for their life?`
48. **`MRK 8:38` (`literary`)** — *Clean-room originality (breaks close ESV/NRSV echo):*
    - Before: `For whoever is ashamed of me and of my words in this adulterous and sinful generation, of that person the Son of Man will also be ashamed when he comes in the glory of his Father with the holy angels.’`
    - After: `For whoever stands ashamed of me and of my words amid this adulterous and sinful generation—of that one the Son of Man will also be ashamed when he comes in the glory of his Father with the holy angels.’`
