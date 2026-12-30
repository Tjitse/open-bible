# Independent Adversarial Fidelity & Clean-Room Audit Log — 1 Corinthians Chapters 9–16 (`1CO` 9–16)

- **Auditor Model:** Gemini Helium (High)
- **Scope:** 8 chapters, **260 verses** (`1CO 9`: 27, `10`: 33, `11`: 34, `12`: 31, `13`: 13, `14`: 40, `15`: 58, `16`: 24)
- **Base Text:** SR-GNT (`data/nt/1CO/ch_09..16.json`) vs. Robinson-Pierpont Byzantine Majority Text
- **Reference Standards:** `CHARTER.md`, `data/nt/glossary_pauline.json` (55 locked Pauline lemmas)
- **Finalized Outputs:** `translations/nt/1CO/ch_09..16.json`
- **Total Targeted Edits Applied:** **50** (`ch_09`: 4, `ch_10`: 7, `ch_11`: 5, `ch_12`: 9, `ch_13`: 6, `ch_14`: 3, `ch_15`: 10, `ch_16`: 6)

---

## 1. Hard-Gate & Schema Validation Summary

| Gate / Check | Result (`1CO` 9–16) | Status |
| --- | --- | --- |
| Valid UTF-8 JSON & canonical key order (`book_code`, `chapter`, `translator_model`, `auditor_model`, `pericopes`, `verses`) | 8/8 files | PASS |
| Verse count parity vs. SR-GNT source | 260 / 260 | PASS |
| Contiguous, non-overlapping `pericopes` coverage | 260 / 260 | PASS |
| Straight ASCII quotes (`'`, `"`) anywhere in JSON | 0 | PASS |
| Single inline brackets `[...]` in `OLV` / `ODV` | 0 | PASS |
| Balanced curly quotes (`‘ ’`, `“ ”`) | 0 imbalances | PASS |
| Word-count ratio (`0.65x–2.85x` across all 780 tier entries) | `0.90x–2.29x` (`15:39` ODV – `10:12` ODV) | PASS |
| `OAV` particle retention (`γάρ`, `οὖν`, `ἄρα`, `διό`, `ὥστε`, `δέ`) | 0 dropped | PASS |
| Double spaces / double hyphens / trim errors | 0 | PASS |

---

## 2. Specific Exegetical, Glossary & Text-Critical Verification

- **`11:24` (no Byzantine `κλώμενον`):** Verified all three tiers omit both `Λάβετε, φάγετε` and `κλώμενον` (`This is my body, the [one] on-behalf-of you` `OAV`, `This is my body, which is for you` `OLV`/`ODV`). Note accurately cites `𝔓46, ℵ*, A, B, C*` vs. Byzantine harmonization.
- **`11:29` (no Byzantine `ἀναξίως` / `τοῦ κυρίου`):** Verified all three tiers omit both words (`not discerning the body` `OAV`, `without discerning the body` `OLV`, `without recognizing the body` `ODV`). Note accurately cites `𝔓46, ℵ*, A, B, C*` vs. Byzantine harmonization.
- **`12:9–10` (SR `ἐν τῷ ἑνὶ Πνεύματι` + asyndeton):** Verified `12:9` retains `in/by [that] one Spirit` in all three tiers (`Byz`: `αὐτῷ πνεύματι`); `12:10` preserves Paul’s brisk asyndeton (no `δέ` before `προφητεία`, `διακρίσεις πνευμάτων`, `γένη γλωσσῶν`) in `OAV` and `OLV`.
- **`13:3` (SR `καυχήσωμαι`):** Verified all three tiers render `ἵνα καυχήσωμαι` as boasting (`so-that I may boast` `OAV`, `so that I may boast` `OLV`, `just so I could boast` `ODV`). Note accurately contrasts `𝔓46, ℵ, A, B, 048, 33, 1739` with Byzantine `καυθήσωμαι` (`C, D, F, G, K, L, 𝔐`).
- **`13:4–7` & `15:55` (`is_poetry: true`):** Verified all five verses carry `is_poetry: true` with rhythmic lineation in `OLV`.
- **`14:34–35` (SR text + Western displacement):** Verified SR-GNT wording (no `ὑμῶν`, `ἐπιτρέπεται`, `ὑποτασσέσθωσαν`, singular `γυναικὶ λαλεῖν ἐν ἐκκλησίᾳ`), with neutral, complete notes on the Western displacement after v. 40 (`D, F, G`, Old Latin, Ambrosiaster, `88*mg`) in `14:34`, `14:35`, and `14:40`.
- **`15:49` (SR `φορέσωμεν`):** Verified all three tiers render hortatory subjunctive `φορέσωμεν` (`let us bear` `OAV`, `let us also bear` `OLV`, `let us also wear` `ODV`); `B` variant `φορέσομεν` documented accurately.
- **`15:51` (SR reading + critical manuscript correction):** Verified SR-GNT `πάντες οὐ κοιμηθησόμεθα, πάντες δὲ ἀλλαγησόμεθα` across all three tiers. **Corrected scrambled manuscript sigla in `exegetical_note`** (re-attributed `𝔓46, Ac, F, G` to double-negative reading; `D*, Old Latin, Vulgate` to `ἀναστησόμεθα`; `ℵ, C, 33, 1739` to `πάντες κοιμηθησόμεθα, οὐ πάντες δὲ ἀλλαγησόμεθα`; `B, D2, Ψ, 1881` + `𝔐 [+μέν]` to SR-GNT).
- **`15:55` (double `θάνατε`):** Verified all three tiers address `death`/`Death` twice with `victory` before `sting`; Byzantine `Θάνατε / ᾍδη` reversal documented.
- **`16:22` (`Marana tha`):** Verified all three tiers preserve untranslated `Marana tha` with imperative sense (`Come, O Lord!`). Note distinguishes SR `Μαράνα θά` vs. Byzantine `Μαρὰν ἀθά` and `τὸν Κύριον` vs. `τὸν κύριον Ἰησοῦν χριστόν`.
- **`ἀδελφός / ἀδελφοί` (18/18 occurrences verified):** Biological `brothers of the Lord` preserved in all three tiers at `9:5`; singular `brother` preserved for Apollos at `16:12`; all 16 plural congregational occurrences preserve literal `brothers` in `OAV` and inclusive `brothers and sisters` in `OLV`/`ODV` (standardized `16:11–12` `ODV` from `other believers` to `brothers and sisters`).
- **Lexical Consistency:** Standardized `μέλος` in `1CO 12` `OLV` (`parts` throughout `12:12–27`), `δόξα` in `15:40–43` `OLV` (`glory`), `ἀλλαγησόμεθα` in `15:51–52` `OLV` (`be transformed`), and `κατὰ τὰς Γραφάς` in `15:3–4` `OLV` (`according to the Scriptures`).

---

## 3. Itemized Change Log (50 Edits)

### Chapter 9 (`ch_09.json` — 4 edits)
- **`9:10` (`OLV`):** Removed added English `not` (`Or does he speak altogether for our sake?`) to match Greek `Ἢ διʼ ἡμᾶς πάντως λέγει;` and break ESV echo.
- **`9:12` (`OLV`):** Replaced `place no obstacle in the way of the gospel of Christ` (ESV echo) with `create no hindrance for the gospel of Christ` (`ἐγκοπή`).
- **`9:19` (`OLV`):** Aligned aorist `ἐδούλωσα` (`I made myself`) and comparative `τοὺς πλείονας` (`win the more`).
- **`9:22` (`OLV`):** Broke ESV echo (`I have become all things to all people, that by all means I might save some`) → `To all I have become all things, so that in every way I might save some.`

### Chapter 10 (`ch_10.json` — 7 edits)
- **`10:4` (`exegetical_note`):** Added minor Byzantine word-order diff (`πόμα πνευματικὸν ἔπιον`).
- **`10:13` (`OLV`):** Broke ESV echo (`provide the way out, so that you may be able to endure it`) → `open the way out, enabling you to endure it.`
- **`10:17` (`OLV`):** Broke ESV echo (`Because there is one loaf, we who are many are one body…`) → `Since the loaf is one, we, though many, form a single body; for all of us share from that one loaf.`
- **`10:28` (`OLV`):** Broke ESV echo and reflected SR `ἱερόθυτον` (`sacred sacrifice`, `refrain from eating it, out of regard for the one who disclosed it`).
- **`10:31` (`OLV`):** Broke ESV/NASB echo → `Therefore, whether you eat or drink, or do anything else, carry it all out to God’s glory.`
- **`10:32` (`exegetical_note`):** Added minor Byzantine word-order diff (`Ἀπρόσκοποι γίνεσθε καὶ Ἰουδαίοις`).
- **`10:33` (`exegetical_note`):** Added minor Byzantine form diff (`συμφέρον` vs. SR `σύμφορον`).

### Chapter 11 (`ch_11.json` — 5 edits)
- **`11:2` (`OLV`):** Broke ESV echo (`remember me in everything and hold fast to the traditions just as I delivered them`) → `keep me in mind in everything and keep hold of the traditions just as I handed them on to you.`
- **`11:22` (`exegetical_note`):** Added minor Byzantine word-order diff (`Τί ὑμῖν εἴπω;`).
- **`11:24` (`OLV`):** Tightened `when he had given thanks` → `after giving thanks` (ESV distance; zero `κλώμενον` confirmed).
- **`11:26` (`OLV`):** Broke verbatim ESV echo (`For as often as you eat`) → `For every time you eat this bread and drink the cup`.
- **`11:32` (`exegetical_note`):** Added minor Byzantine omission of article (`ὑπὸ κυρίου` vs. SR `ὑπὸ τοῦ Κυρίου`).

### Chapter 12 (`ch_12.json` — 9 edits)
- **`12:8` (`exegetical_note`):** Clarified SR/Byz are lexically identical (punctuation only).
- **`12:13` (`OLV`):** Removed unattested `the` before `one Spirit` (SR anarthrous `ἓν Πνεῦμα ἐποτίσθημεν`) and broke NIV/ESV echoes.
- **`12:19` (`OLV`):** Standardized `member` → `part` for chapter-wide `μέλος` consistency.
- **`12:21` (`OLV`):** Broke verbatim ESV/NRSV echo → `The eye cannot tell the hand, ‘I do not need you,’ nor can the head tell the feet, ‘I do not need you.’`
- **`12:25` (`OLV`):** Standardized `members` → `parts` for chapter-wide `μέλος` consistency.
- **`12:26` (`OLV`):** Broke ESV/NRSV echo (`suffer together… rejoice together`) → `suffers alongside it… rejoices alongside it.`
- **`12:27` (`OLV`):** Broke verbatim NIV echo (`Now you are the body of Christ, and each one of you is a part of it`) → `Now you are Christ’s body, and individually you are parts of it.`
- **`12:28` (`OLV`):** Broke verbatim NRSV echo (`God has appointed… deeds of power… forms of assistance, forms of leadership`) → `And in the church God has set first apostles, second prophets, third teachers; then mighty works, then gifts of healing, acts of aid, gifts of guidance, and various kinds of tongues.`
- **`12:31` (`OLV`):** Preserved present indicative `δείκνυμι` and broke ESV echo → `Yet strive eagerly for the greater gifts. And still, I am showing you a way beyond comparison.`

### Chapter 13 (`ch_13.json` — 6 edits)
- **`13:1` (`OLV`):** Broke NRSV/KJV echo (`tongues of mortals and of angels, yet have not love`) → `If I speak in human and angelic tongues, yet lack love…`
- **`13:4` (`OLV`):** Matched SR’s exact threefold `ἡ ἀγάπη` anaphora (`Love forbears long and shows kindness;`).
- **`13:11` (`OLV`):** Broke verbatim ESV/NRSV echo and highlighted Greek habitual imperfects (`ἐλάλουν, ἐφρόνουν, ἐλογιζόμην`) → `When I was a child, I would speak as a child, think as a child, and reason as a child; now that I have become a man, I have put childhood things behind me.`
- **`13:12` (`OLV`):** Matched aorist passive `ἐπεγνώσθην` and broke ESV echo (`even as I have been fully known`) → `just as I too was fully known.`
- **`13:12` (`ODV`):** Standardized future auxiliary (`we shall see` → `we will see`).
- **`13:13` (`OLV`):** Broke ESV/NIV echo and restored SR Greek word order (`πίστις, ἐλπίς, ἀγάπη, τὰ τρία ταῦτα`) → `So now faith, hope, and love endure—these three; and the greatest among them is love.`

### Chapter 14 (`ch_14.json` — 3 edits)
- **`14:1` (`OLV`):** Broke ESV echo (`Pursue love, and earnestly desire spiritual gifts`) → `Make love your pursuit, and strive eagerly for spiritual gifts, yet most of all that you may prophesy.`
- **`14:19` (`OLV`):** Broke ESV echo → `yet within the church I would sooner speak five words with my mind to instruct others too, rather than ten thousand words in a tongue.`
- **`14:26` (`OLV`):** Broke verbatim NRSV/ESV echoes → `What follows, then, brothers and sisters? Whenever you assemble, each one has a psalm, a teaching, a revelation, a tongue, or an interpretation. Let all of it be done for building up.`

### Chapter 15 (`ch_15.json` — 10 edits)
- **`15:3` (`OLV`):** Broke ESV echo (`as of first importance… in accordance with the Scriptures`) → `For among the first things I handed on to you what I too received: that Christ died for our sins according to the Scriptures,`
- **`15:4` (`OLV`):** Aligned `in accordance with` → `according to` (matching `15:3`).
- **`15:19` (`OLV`):** Broke ESV echo (`most to be pitied`) → `If only in this life we have placed our hope in Christ, we are the most pitiable of all humanity.`
- **`15:26` (`OLV`):** Broke ESV/NRSV/NIV/NASB echo and matched `15:24` `abolished` → `The final enemy to be abolished is death.`
- **`15:33` (`ODV`):** Broke verbatim NIV/ESV quote echo (`‘Bad company corrupts good character.’`) → `‘Keeping bad company spoils good habits.’`
- **`15:40` (`OLV`):** Locked `δόξα` as `glory` (replacing `splendor`) to match `15:40` `OAV` and `15:41–43` `OLV`.
- **`15:51` (`OLV`):** Aligned `ἀλλαγησόμεθα` with `15:52` (`transformed`).
- **`15:51` (`exegetical_note`):** **Critical textual witness fix** correcting scrambled sigla for `𝔓46`, `Ac`, `D*`, `1739`, `1881`, `Old Latin`, and `Vulgate` across all four variant streams.
- **`15:52` (`OLV`):** Broke ESV echo and aligned `transformed` with `15:51` → `at the final trumpet. For it will sound, and the dead will rise imperishable, and we shall be transformed.`
- **`15:58` (`OLV`):** Broke ESV echo and restored Paul’s lexical link to `15:14` `empty` (`κενός`) → `Therefore, my dear brothers and sisters, stand firm and unshakable, always overflowing in the work of the Lord, knowing that your labor in the Lord is never empty.`

### Chapter 16 (`ch_16.json` — 6 edits)
- **`16:2` (`OLV`):** Reflected present passive subjunctive `εὐοδῶται` (`how you may prosper` vs. `how you have prospered`).
- **`16:9` (`OLV`):** Broke verbatim ESV echo → `for a great and fruitful door stands open before me, yet my opponents are many.`
- **`16:11` (`ODV`):** Standardized plural `ἀδελφῶν` → `brothers and sisters`.
- **`16:12` (`ODV`):** Standardized plural `ἀδελφῶν` → `brothers and sisters` (singular `brother` retained for Apollos).
- **`16:14` (`OLV`):** Broke ESV/NIV echo → `Carry out everything you do in love.`
- **`16:21` (`OLV`):** Broke verbatim ESV/NRSV echo and matched SR nominal phrasing → `This greeting is from me, Paul, written by my own hand.`
