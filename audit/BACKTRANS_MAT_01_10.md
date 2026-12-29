# Wave C: Two-Stage Blind Back-Translation Audit — Matthew 1–10 (`MAT 1–10`)

- **Scope:** Gospel of Matthew, chapters 1–10 (`translations/nt/MAT/ch_01.json` – `ch_10.json`, 290+ verses)
- **Method:** Strict two-stage blind back-translation audit:
  1. **Stage 1 (Blind):** Read `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) only, without consulting `data/nt/` or `analytical` (`OAV`), flagging ambiguous/dangling pronouns, doctrinal over-reads or shifts, logical-connector drift, grammar/agreement/spacing typos, and awkward phrasing.
  2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Checked every Stage-1 flag against raw SR-GNT Greek (`data/nt/MAT/ch_01.json` – `ch_10.json`), `CHARTER.md`, and `data/nt/glossary_synoptics_acts.json`. Applied only genuine, high-value surgical fixes directly to `translations/nt/MAT/ch_*.json`.
- **Total surgical edits applied:** **20** (across 16 verses in `MAT 3–10`; 0 edits needed in `MAT 1–2`)
- **Automated validation (`export_nt.audit_chapter`):** **0 errors, 0 warnings** across all 10 chapters (`MAT 01`–`MAT 10`)

---

## Hard-Gate & Lock Verification

| Gate | Status | Verification Details |
| :--- | :---: | :--- |
| **Pass B Lock: `MAT 7:8` (`OLV`)** | PASS | Preserved verbatim: *For everyone who asks receives, and the one who seeks finds, and to the one who knocks it will be opened.* |
| **Pass B Lock: `MAT 8:9` (`OLV`)** | PASS | Preserved verbatim: *For I too am a man stationed under authority, with soldiers beneath me; and I say to one, “Go,” and he goes, and to another, “Come,” and he comes, and to my slave, “Do this,” and he does it.’* |
| **Pass B Lock: `MAT 10:22` (`OLV`)** | PASS | Preserved verbatim: *And you will be hated by everyone because of my name; yet the one who endures to the end will be saved.* |
| **`γέεννα` = *Gehenna*** | PASS | Preserved at `5:22`, `5:29`, `5:30`, and `10:28` in both `OLV` and `ODV`; 0 occurrences of “hell”. |
| **`βασιλεία τῶν οὐρανῶν` vs. `βασιλεία τοῦ Θεοῦ`** | PASS | Every `βασιλεία τῶν οὐρανῶν` in `MAT 1–10` preserved as *kingdom of heaven* in both `OLV` and `ODV` (0 occurrences of `βασιλεία τοῦ Θεοῦ` in `MAT 1–10`). |
| **Rule 1 (Narrative historical presents in `OLV`)** | PASS | All narrative historical presents rendered in natural English past tense (`MAT 7:8` is gnomic present, Pass B locked). |
| **Zero single `[...]` in `OLV`/`ODV`** | PASS | 0 single square brackets found outside `[[...]]` across all 10 chapters. |
| **Quotes & Typography** | PASS | 0 straight ASCII quotes (`'`/`"`), 100% balanced curly quotes (`‘ ’` / `“ ”`; note `debtors’` in `MAT 5:25 [ODV]` is a plural possessive apostrophe inside the `5:3–5:48` Sermon quote), 0 double spaces, 0 missing spaces, 0 `a`/`an` errors, 0 ASCII papyrus sigla, 0 stray markdown italics. |

---

## Itemized Surgical Fixes (Before / After)

| # | Ref | Tier | SR-GNT Greek Basis | Before | After | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | `MAT 3:7` | `OLV` | ἐρχομένους ἐπὶ τὸ βάπτισμα αὐτοῦ | `coming to his place of baptism` | `coming to his baptism` | Removes unsupported noun *place*; preserves the Greek event/purpose ambiguity of `ἐπὶ τὸ βάπτισμα`. |
| 2 | `MAT 3:7` | `ODV` | ἐρχομένους ἐπὶ τὸ βάπτισμα αὐτοῦ | `arriving where he was baptizing` | `coming to his baptism` | Removes geographic narrowing that tilts away from seeking baptism; matches `ἐπὶ τὸ βάπτισμα αὐτοῦ`. |
| 3 | `MAT 4:3` | `ODV` | Εἰ Υἱὸς εἶ τοῦ Θεοῦ | `‘Since you are the Son of God,` | `‘If you are the Son of God,` | Eliminates logical-connector drift vs. `4:6` on the identical Greek first-class condition; avoids conceding Satan’s premise prematurely. |
| 4 | `MAT 4:6` | `ODV` | Εἰ Υἱὸς εἶ τοῦ Θεοῦ | `‘If you really are the Son of God,` | `‘If you are the Son of God,` | Removes unsupported skeptical adverb *really*; aligns identical Greek formula across `4:3` and `4:6`. |
| 5 | `MAT 4:16` | `OLV` | ὁ καθήμενος ἐν σκοτίᾳ | `the people seated in gloom beheld a great light,` | `the people seated in darkness beheld a great light,` | Restores lexical precision for `σκοτία` and preserves the Isaiah 9:2 / Matthean light–darkness motif alongside `OAV`/`ODV`. |
| 6 | `MAT 5:8` | `ODV` | ὅτι αὐτοὶ τὸν Θεὸν ὄψονται | `for they themselves will see God face to face.` | `for they themselves will see God.` | Removes imported Pauline phrasing *face to face* (1 Cor 13:12) absent from SR-GNT. |
| 7 | `MAT 5:37` | `ODV` | ἐκ τοῦ πονηροῦ ἐστιν | `anything more elaborate than that springs from evil.` | `anything more elaborate than that springs from the evil one.` | Eliminates Sermon-on-the-Mount inconsistency for `τοῦ πονηροῦ`, aligning `5:37 [ODV]` with `5:37 [OLV]`, `6:13 [OLV]`, and `6:13 [ODV]`. |
| 8 | `MAT 6:12` | `ODV` | ἄφες ἡμῖν τὰ ὀφειλήματα ἡμῶν | `and forgive the wrongs we owe you,` | `and forgive the moral debts we owe you,` | Fixes unidiomatic English collocation *“wrongs we owe you”* while preserving `ὀφειλήματα` (debts) naturally in prayer. |
| 9 | `MAT 6:13` | `ODV` | εἰς πειρασμόν | `and keep us from being drawn into overwhelming testing,` | `and keep us from being led into testing,` | Removes unattested theological qualifier *overwhelming* not present in SR-GNT. |
| 10 | `MAT 6:32` | `ODV` | Πάντα γὰρ ταῦτα τὰ ἔθνη ἐπιζητοῦσιν | `Pagans who do not know God chase relentlessly after all these things,` | `For pagans chase relentlessly after all these things,` | Restores dropped logical connector `γάρ` and removes imported Pauline clause *who do not know God* (1 Thess 4:5). |
| 11 | `MAT 7:4` | `OLV` | καὶ ἰδοὺ, ἡ δοκὸς ἐν τῷ ὀφθαλμῷ σοῦ; | `when look—there is a timber beam in your own eye?` | `yet look—there is a timber beam in your own eye?` | Fixes awkward `"when look—"` syntax and renders `καὶ ἰδοὺ` naturally. |
| 12 | `MAT 7:7` | `OLV` | Αἰτεῖτε ... ζητεῖτε ... κρούετε | `Ask on, and it shall be given you; seek on, and you shall find; knock on, and the door shall open to you.` | `Keep asking, and it shall be given to you; keep seeking, and you shall find; keep knocking, and the door shall open to you.` | Fixes strained `"knock on"` phrasing and naturally renders continuous present imperatives. (`MAT 7:8 [OLV]` untouched.) |
| 13 | `MAT 7:11` | `OLV` | Εἰ οὖν ὑμεῖς πονηροὶ ὄντες | `If you then, fallen and flawed as you are,` | `If you then, evil as you are,` | Removes doctrinal softening and unattested doublet *fallen and flawed*; restores exact rendering of `πονηροὶ ὄντες`. |
| 14 | `MAT 7:11` | `ODV` | Εἰ οὖν ὑμεῖς πονηροὶ ὄντες | `So if even flawed, sinful people like you` | `So if even evil people like you` | Matches SR-GNT `πονηροὶ ὄντες` faithfully without softening the contrast with the Father’s goodness. |
| 15 | `MAT 8:12` | `OLV` | οἱ δὲ υἱοὶ τῆς βασιλείας | `while the natural heirs of the kingdom will be cast out into the outer darkness;` | `while the heirs of the kingdom will be cast out into the outer darkness;` | Removes unattested adjective *natural* from `οἱ δὲ υἱοὶ τῆς βασιλείας`. |
| 16 | `MAT 9:18` | `ODV` | ἰδοὺ, ἄρχων εἷς προσελθὼν | `a synagogue leader walked up and knelt low before him,` | `a local leader walked up and knelt low before him,` | Removes Synoptic harmonization with Mark 5:22/Luke 8:41; SR-GNT Matthew reads `ἄρχων εἷς` (aligns with `9:23 [ODV]` *the leader’s house*). |
| 17 | `MAT 9:31` | `ODV` | διεφήμισαν αὐτὸν | `they broadcasted news about him across the whole region.` | `they broadcast news about him across the whole region.` | Fixes English grammar error: past tense of *broadcast* is *broadcast*, not *broadcasted*. |
| 18 | `MAT 10:13` | `ODV` | ἡ εἰρήνη ὑμῶν πρὸς ὑμᾶς ἐπιστραφήτω | `if not, withdraw your blessing of peace back to yourselves.` | `if not, draw your blessing of peace back to yourselves.` | Fixes pleonasm *withdraw ... back* while preserving Greek `πρὸς ὑμᾶς ἐπιστραφήτω`. |
| 19 | `MAT 10:34` | `OLV` | ἦλθον βαλεῖν εἰρήνην ... οὐκ ἦλθον βαλεῖν εἰρήνην | `I came not to scatter peace, but a sword.` | `I came not to cast peace, but a sword.` | Restores exact verbal consistency on repeated `βαλεῖν εἰρήνην` matching `10:34a` (*cast peace*). |
| 20 | `MAT 10:34` | `ODV` | ἦλθον βαλεῖν εἰρήνην ... οὐκ ἦλθον βαλεῖν εἰρήνην | `Do not assume I came to spread easy peace across the earth; I did not come to bring comfortable peace, but a dividing sword.` | `Do not assume I came to bring peace across the earth; I did not come to bring peace, but a dividing sword.` | Removes unattested qualifiers *easy* and *comfortable* that soften Matthew’s stark paradox; aligns both clauses to *bring*. |

---

## Stage-1 Flags Checked & Retained (No Change Warranted)

- **`MAT 1:17`, `2:4` (`OLV` *the Christ* / *the Messiah*):** Explicitly allowed by `glossary_synoptics_acts.json` (`Χριστός`: *‘Christ’ or ‘the Messiah’ where explicitly titular*).
- **`MAT 1:22` (`OLV` *has come to pass*):** Accurately renders Greek perfect `γέγονεν`.
- **`MAT 2:16` (`OLV` *sent soldiers*):** Idiomatic formal supply for absolute `ἀποστείλας` without single brackets per Charter Rule 5.
- **`MAT 3:15` (`ODV` *everything God’s righteousness requires*):** Appropriate dynamic unpacking of `πᾶσαν δικαιοσύνην`.
- **`MAT 3:16` (`OLV` *he saw*):** Mirrors Greek pronoun subject; clear from context.
- **`MAT 4:4` (`OLV` *Humanity*):** Accurate generic singular rendering of `ὁ ἄνθρωπος`.
- **`MAT 5:6` (`OLV` *those with hunger and thirst for righteousness*):** Retained to keep distinct clean-room phrasing away from ESV/NIV/NRSV/NASB verbatim phrasing.
- **`MAT 5:22–24` vs. `5:47` (`OLV` *brother* vs. *brothers and sisters*):** Matches glossary lock for singular vs. inclusive plural `ἀδελφός`.
- **`MAT 5:32` (`OLV` *makes her suffer adultery*):** Accurately captures Greek passive infinitive `μοιχευθῆναι`.
- **`MAT 7:14` (`OLV` *How narrow*):** Matches SR-GNT `τί` (vs. Byzantine `ὅτι`).
- **`MAT 9:21–22` (`OLV` *made well*):** Consistent with glossary entry for `σῴζω` in healing contexts.
- **`MAT 10:4` (`OLV` *Cananaean* / `ODV` *Zealot*), `10:17` (`local councils`), `10:28` (`Gehenna`):** All conform cleanly to `glossary_synoptics_acts.json`.
- **Literary archaic touches (`3:11` *unto*, `4:10` / `7:23` *begone*, `6:16` *countenances*):** Retained as deliberate dignified `OLV` register (1–2× across 10 chapters).

---

## Final `export_nt.audit_chapter` Verification

```text
MAT 01: errors=0, warnings=0
MAT 02: errors=0, warnings=0
MAT 03: errors=0, warnings=0
MAT 04: errors=0, warnings=0
MAT 05: errors=0, warnings=0
MAT 06: errors=0, warnings=0
MAT 07: errors=0, warnings=0
MAT 08: errors=0, warnings=0
MAT 09: errors=0, warnings=0
MAT 10: errors=0, warnings=0

TOTAL: errors=0, warnings=0
PASS B LOCK OK: MAT 7:8 [OLV]
PASS B LOCK OK: MAT 8:9 [OLV]
PASS B LOCK OK: MAT 10:22 [OLV]
```
