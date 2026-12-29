# Wave B: Two-Stage Blind Back-Translation Audit — Gospel of Mark 9–16 (`MRK 9–16`)

- **Scope:** Gospel of Mark chapters 9–16 (`8 chapters`, `ch_09.json`–`ch_16.json`)
- **Methodology:**
  - **Stage 1 (Blind English Read):** Read ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) without consulting `data/nt/`, `analytical` (`OAV`), or glossary files. Flagged ambiguous/dangling pronouns, doctrinal over-reads, logical-connector drift, verbal-aspect mismatches, anachronisms, lexical drift, and awkward English phrasing.
  - **Stage 2 (SR-GNT Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek tokens (`data/nt/MRK/ch_{09..16}.json`), Robinson-Pierpont Byzantine text where applicable, `CHARTER.md`, and `data/nt/glossary_synoptics_acts.json`. Applied **16 genuine, high-value surgical fixes** across 6 chapters (`ch_09`, `ch_11`, `ch_12`, `ch_14`, `ch_16`) — leaving `ch_10`, `ch_13`, and `ch_15` untouched after verification.
- **Total Edits Applied:** **16** (`5` `OLV`, `11` `ODV`, `0` `OAV`)

---

## Verification of Mandatory Locks & Hard Gates

| Gate / Lock | Status | Verification Summary |
| :--- | :--- | :--- |
| `export_nt.audit_chapter` (`MRK 9–16`) | **PASS** | `0 errors, 0 warnings` across all 8 chapters |
| Pass B Lock: `MRK 10:15 OLV` | **PRESERVED** | `Truly I say to you, whoever does not receive the kingdom of God like a little child will by no means enter it.’` |
| Pass B Lock: `MRK 10:31 OLV` | **PRESERVED** | `Yet many who are first will be last, and those who are last will be first.’` |
| Pass B Lock: `MRK 12:10 OLV` | **PRESERVED** | `Have you not even read this Scripture: “The stone the builders rejected— this one has become the cornerstone;` |
| Pass B Lock: `MRK 13:13 OLV` | **PRESERVED** | `And you will be hated by everyone because of my name; yet the one who endures to the end will be saved.` |
| Pass B Lock: `MRK 13:17 OLV` | **PRESERVED** | `Alas for women who are pregnant and for those who are nursing infants in those days!` |
| Pass B Lock: `MRK 13:31 OLV` | **PRESERVED** | `Heaven and earth will pass away, yet my words shall by no means pass away.` |
| Pass B Lock: `MRK 14:26 OLV` | **PRESERVED** | `And when they had sung a hymn, they went out to the Mount of Olives.` |
| `γέεννα` = *Gehenna* (`9:43, 45, 47`) | **PASS** | Preserved in all three tiers; zero `hell` leaks |
| `[[ ... ]]` Byzantine-only locks (`9:44, 9:46, 11:26, 15:28, 16:9–20`) | **PASS** | All double-bracketed identically in `OAV`/`OLV`/`ODV`; zero stray `[[`/`]]` elsewhere |
| Rule 1: Past-tense narrative historical presents in `OLV` | **PASS** | Automated & manual scan confirmed zero leaked narrative historical presents |
| Single `[...]` in `OLV`/`ODV` | **PASS** | `0` instances |
| Straight ASCII quotes (`"` / `'`) | **PASS** | `0` instances |
| Balanced curly quotes (`“ ”` / `‘ ’`) | **PASS** | 100% balanced chapter-level across all 3 tiers |
| ASCII papyrus sigla (`P45`, etc.) / stray markdown / double spaces | **PASS** | `0` instances in `OAV`/`OLV`/`ODV` |

---

## Itemized Surgical Fixes (Before / After)

### 1. `MRK 9:6` — `OLV` (Awkward Phrasing / Verbal Aspect)
- **SR-GNT:** `Οὐ γὰρ ᾔδει τί ἀποκριθῇ· ἔκφοβοι γὰρ ἐγένοντο.`
- **Before:** `For he did not know what to say, since they had become overcome with terror.`
- **After:** `For he did not know what to say, since they had become terrified.`
- **Rationale:** Removes clumsy `had become overcome with terror` pileup while faithfully reflecting ingressive aorist `ἐγένοντο` with `ἔκφοβοι` (`terrified`).

### 2. `MRK 9:10` — `ODV` (Awkward Repetition)
- **SR-GNT:** `Καὶ τὸν λόγον ἐκράτησαν πρὸς ἑαυτοὺς, συζητοῦντες τί ἐστιν τὸ ἐκ νεκρῶν ἀναστῆναι.`
- **Before:** `So they kept the matter strictly to themselves, though they kept discussing with one another what he meant by ‘rising from the dead.’`
- **After:** `So they held the matter strictly to themselves, though they kept discussing with one another what he meant by ‘rising from the dead.’`
- **Rationale:** Eliminates distracting `kept ... kept` repetition in a single sentence; `held` also echoes `ἐκράτησαν` (`held fast`) more closely.

### 3. `MRK 9:44` — `ODV` (Number Consistency & Textual Fidelity)
- **Byzantine (`[[...]]`):** `ὅπου ὁ σκώληξ αὐτῶν οὐ τελευτᾷ, καὶ τὸ πῦρ οὐ σβέννυται.`
- **Before:** `[[where the worms that devour them never die, and the fire is never put out.]]`
- **After:** `[[where their worm never dies, and the fire is never put out.]]`
- **Rationale:** Greek `ὁ σκώληξ αὐτῶν` is singular (`their worm`, Isa 66:24 LXX); aligns `9:44`, `9:46`, and `9:48` consistently and removes the unstated expansion `that devour them`. Preserves `[[ ... ]]`.

### 4. `MRK 9:46` — `ODV` (Number Consistency & Textual Fidelity)
- **Byzantine (`[[...]]`):** `ὅπου ὁ σκώληξ αὐτῶν οὐ τελευτᾷ, καὶ τὸ πῦρ οὐ σβέννυται.`
- **Before:** `[[where the worms that devour them never die, and the fire is never put out.]]`
- **After:** `[[where their worm never dies, and the fire is never put out.]]`
- **Rationale:** Identical fix to `9:44` for exact refrain consistency with Isa 66:24 LXX (`ὁ σκώληξ αὐτῶν`). Preserves `[[ ... ]]`.

### 5. `MRK 9:48` — `ODV` (Possessive Fidelity & Refrain Consistency)
- **SR-GNT:** `ὅπου ‘ὁ σκώληξ αὐτῶν οὐ τελευτᾷ, καὶ τὸ πῦρ οὐ σβέννυται’.`
- **Before:** `where the worm that gnaws does not die and the fire is never extinguished.`
- **After:** `where their worm does not die and the fire is never put out.`
- **Rationale:** Restores dropped `αὐτῶν` (`their`), trims unstated `that gnaws`, and harmonizes the refrain wording directly with `9:44` and `9:46`.

### 6. `MRK 9:49` — `ODV` (Metaphor Preservation / Anti-Flattening)
- **SR-GNT:** `Πᾶς γὰρ πυρὶ ἁλισθήσεται.`
- **Before:** `For everyone will be refined and tested by fire.`
- **After:** `For everyone will be salted and purified by fire.`
- **Rationale:** Dropping `salted` (`ἁλισθήσεται`) severed the deliberate catchword link to v. 50 (`Salt is good...`) and flattened the Lev 2:13 sacrificial metaphor. Restores `salted` while retaining dynamic clarity (`and purified`).

### 7. `MRK 11:26` — `OLV` (Lexical Consistency Across Adjacent Verses)
- **Byzantine (`[[...]]`):** `Εἰ δὲ ὑμεῖς οὐκ ἀφίετε, οὐδὲ ὁ πατὴρ ὑμῶν ὁ ἐν τοῖς οὐρανοῖς ἀφήσει τὰ παραπτώματα ὑμῶν.`
- **Before:** `[[‘But if you do not forgive, neither will your Father in heaven forgive your trespasses.’]]`
- **After:** `[[‘But if you do not forgive, neither will your Father in heaven forgive your offenses.’]]`
- **Rationale:** Aligns `παραπτώματα` with adjacent `11:25 OLV` (`offenses`) and `11:25–26 ODV` (`offenses`). Preserves `[[ ... ]]`.

### 8. `MRK 12:35` — `OLV` (Narrative Accuracy / False Antecedent)
- **SR-GNT:** `Καὶ ἀποκριθεὶς ὁ Ἰησοῦς ἔλεγεν διδάσκων ἐν τῷ ἱερῷ, “Πῶς λέγουσιν οἱ γραμματεῖς ὅτι ὁ Χριστὸς, υἱὸς Δαυίδ ἐστιν;`
- **Before:** `While Jesus was teaching in the temple courts, he took up the question and said, ‘How can the scribes say that the Christ is the son of David?`
- **After:** `While Jesus was teaching in the temple courts, he spoke up and said, ‘How can the scribes say that the Christ is the son of David?`
- **Rationale:** `12:34` explicitly states that *no one dared to ask him any more questions*; `took up the question` falsely implied an immediate prior inquiry. `spoke up and said` renders the Semitic opening `ἀποκριθεὶς ... ἔλεγεν` cleanly and accurately.

### 9. `MRK 12:35` — `ODV` (Christological Over-Read Removed)
- **SR-GNT:** `“Πῶς λέγουσιν οἱ γραμματεῖς ὅτι ὁ Χριστὸς, υἱὸς Δαυίδ ἐστιν;`
- **Before:** `Now while Jesus was teaching in the temple courts, he raised a question of his own: ‘Why do the teachers of the Law claim that the Messiah is simply the son of David?`
- **After:** `Now while Jesus was teaching in the temple courts, he raised a question of his own: ‘Why do the teachers of the Law claim that the Messiah is the son of David?`
- **Rationale:** Removes editorializing `simply` (absent from Greek), letting Jesus’s riddle retain its original stark tension without smuggling the answer into the question.

### 10. `MRK 12:37` — `ODV` (Christological Over-Read Removed)
- **SR-GNT:** `Αὐτὸς Δαυὶδ λέγει αὐτὸν, ‘Κύριον’, καὶ πόθεν υἱός αὐτοῦ ἐστιν;”`
- **Before:** `David himself addresses him as “Lord”—so how can he merely be David’s son?’ And the huge crowd listened to him with delight.`
- **After:** `David himself addresses him as “Lord”—so how can he be David’s son?’ And the huge crowd listened to him with delight.`
- **Rationale:** Paired with #9, removes editorializing `merely` (absent from Greek) so the text mirrors Jesus’s actual question without over-explaining it.

### 11. `MRK 12:40` — `ODV` (Logical-Connector Drift & Comparative Precision)
- **SR-GNT:** `οἱ κατεσθίοντες τὰς οἰκίας τῶν χηρῶν, καὶ προφάσει μακρὰ προσευχόμενοι. Οὗτοι λήμψονται περισσότερον κρίμα.”`
- **Before:** `Yet they devour widows’ estates while masking it with long prayers for show! They will face the severest judgment of all.’`
- **After:** `They devour widows’ estates while masking it with long prayers for show! They will face a much harsher judgment.’`
- **Rationale:** Removes false adversative `Yet` (Greek has no contrastive conjunction; `οἱ κατεσθίοντες` continues the indictment of vv. 38–39) and corrects unstated superlative `severest ... of all` to comparative `much harsher` (`περισσότερον`).

### 12. `MRK 12:42` — `ODV` (Historical / Economic Accuracy)
- **SR-GNT:** `Καὶ ἐλθοῦσα μία χήρα πτωχὴ ἔβαλεν λεπτὰ δύο, ὅ ἐστιν κοδράντης.`
- **Before:** `Then a destitute widow walked up and dropped in two tiny copper coins, worth just a fraction of a cent.`
- **After:** `Then a destitute widow walked up and dropped in two tiny copper coins, worth only a tiny fraction of a day’s wage.`
- **Rationale:** Two *lepta* = one *quadrans* = 1/64 of a day laborer’s *denarius*. Calling that `a fraction of a cent` is historically inaccurate in modern purchasing power (and echoes outdated nominal-metal conversions). `only a tiny fraction of a day’s wage` is exact across all eras and currencies.

### 13. `MRK 14:50` — `OLV` (Ambiguous Pronoun Antecedent)
- **SR-GNT:** `Καὶ ἀφέντες αὐτὸν, ἔφυγον πάντες.`
- **Before:** `Then they all deserted him and fled.`
- **After:** `Then the disciples all abandoned him and fled.`
- **Rationale:** In `14:48–49`, Jesus addresses the *arresting crowd*, making `they all` temporarily ambiguous to a cold English reader. Explicitly naming `the disciples` resolves the referent cleanly while preserving clean-room phrasing (`abandoned`).

### 14. `MRK 14:50` — `ODV` (Ambiguous Pronoun Antecedent)
- **SR-GNT:** `Καὶ ἀφέντες αὐτὸν, ἔφυγον πάντες.`
- **Before:** `Then all of them deserted him and fled.`
- **After:** `Then all of his disciples abandoned him and fled.`
- **Rationale:** Paired with #13, eliminates the blind-read stumble after Jesus’s speech to the arresting crowd in `14:48–49`.

### 15. `MRK 14:65` — `OLV` (Awkward English Collocation)
- **SR-GNT:** `Καὶ οἱ ὑπηρέται ῥαπίσμασιν αὐτὸν ἔλαβον.`
- **Before:** `Then some began to spit on him, blindfold his face, strike him with their fists, and jeer at him, ‘Prophesy!’ And the guards took him into custody, beating him with slaps.`
- **After:** `Then some began to spit on him, blindfold his face, strike him with their fists, and jeer at him, ‘Prophesy!’ And the guards took him into custody, striking him with open-handed blows.`
- **Rationale:** Replaces clumsy `beating him with slaps` with natural, precise `striking him with open-handed blows`, matching `ῥαπίσμασιν` and the verse’s own exegetical note.

### 16. `MRK 16:2` — `ODV` (Verbal Aspect / Cross-Tier Harmony)
- **SR-GNT:** `Καὶ λίαν πρωῒ μιᾷ τῶν σαββάτων, ἔρχονται ἐπὶ τὸ μνημεῖον, ἀνατείλαντος τοῦ ἡλίου.`
- **Before:** `Very early on the first day of the week, just as the sun was rising, they arrived at the tomb.`
- **After:** `Very early on the first day of the week, just after the sun had risen, they arrived at the tomb.`
- **Rationale:** `ἀνατείλαντος τοῦ ἡλίου` is an **aorist** genitive absolute denoting completed sunrise (`the sun having risen`). Aligns `ODV` temporally with `OAV` (`the sun having risen`) and `OLV` (`just after sunrise`).

---

## Notable Stage-1 Blind Flags Confirmed Accurate to SR-GNT (No Edit Made)

- **`MRK 9:29`** (`prayer and fasting`): Verified verbatim in SR-GNT (`ἐν προσευχῇ καὶ νηστείᾳ`); early `ℵ* B` omission documented transparently in `exegetical_note`.
- **`MRK 10:7`** (`and be joined to his wife`): Retained in SR-GNT (`καὶ προσκολληθήσεται γυναῖκα αὑτοῦ`); `ℵ B` omission noted in `exegetical_note`.
- **`MRK 10:24`** (`how hard it is to enter`): Verified shorter SR-GNT text without Byzantine `τοὺς πεποιθότας ἐπὶ χρήμασιν`.
- **`MRK 10:26`** (`said to him`): Verified SR-GNT `πρὸς αὐτόν` (vs. Byzantine `πρὸς ἑαυτούς`).
- **`MRK 10:52 ODV`** (`healed and saved you`): Deliberate dynamic rendering of `σῴζω`’s dual physical/soteriological resonance highlighted in `glossary_synoptics_acts.json`.
- **`MRK 11:3`** (`he will immediately send it back here`): Verified SR-GNT `πάλιν` (`ℵ B C* D L Δ`).
- **`MRK 11:19`** (`they left the city`): Verified SR-GNT plural imperfect `ἐξεπορεύοντο`.
- **`MRK 14:22` / `14:24` / `14:27`**: Verified concise SR-GNT text (omitting `eat`, `new`, and `because of me this night`).
- **`MRK 14:72`** (`Before a rooster crows` vs. `14:30` `twice`): Verified verbatim in SR-GNT (`Πρὶν ἀλέκτορα φωνῆσαι τρίς με ἀπαρνήσῃ`, omitting `δίς` with `ℵ C* W`); **not** harmonized to Byzantine `𝔐`.
- **`MRK 15:39`** (`the Son of God`): Qualitative/definite pre-verbal anarthrous predicate `Υἱὸς Θεοῦ ἦν` matching Mark 1:1 inclusio and glossary note.
- **`MRK 16:4 OLV`** (`—for it was very large.`): Authentic trailing Markan `γάρ` clause explained in `exegetical_note`.
- **`MRK 16:19–20`**: Verified exact Robinson-Pierpont Byzantine text (`Ὁ μὲν οὖν κύριος` and closing `Ἀμήν`) inside `[[ ... ]]`.
