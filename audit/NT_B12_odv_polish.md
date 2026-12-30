# Acts 15–21 (`ODV` / `dynamic`) Prose Polish Audit Report — Batch B12

**Scope:** `json/nt/ACT/ch_15.json` through `ch_21.json` (`262` verses across 7 chapters; `3` poetry verses: `15:16–18`; `1` `byzantine_only` verse: `19:41`; `1` `omitted_both` verse: `15:34`).  
**Preservation Guarantee:** **ONLY** the top-level `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_15.json`–`ch_21.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `65223bedbf69df2a4b29e7246eec6c82dd44556ac3fe0823a6144b2f92e344dd` |
| **After** | `65223bedbf69df2a4b29e7246eec6c82dd44556ac3fe0823a6144b2f92e344dd` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta (ODV) | vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ACT 15** | 41 | 923 | 932 | **793** | −139 (−14.9%) | −130 | 2 → **0** | 4 → **0** | 5 → **0** |
| **ACT 16** | 40 | 942 | 1,010 | **781** | −229 (−22.7%) | −161 | 1 → **0** | 4 → **0** | 1 → **0** |
| **ACT 17** | 34 | 848 | 933 | **706** | −227 (−24.3%) | −142 | 1 → **0** | 4 → **0** | 4 → **0** |
| **ACT 18** | 28 | 658 | 708 | **546** | −162 (−22.9%) | −112 | 0 → **0** | 4 → **0** | 2 → **0** |
| **ACT 19** | 41 | 955 | 1,038 | **737** | −301 (−29.0%) | −218 | 0 → **0** | 7 → **0** | 7 → **0** |
| **ACT 20** | 38 | 853 | 932 | **696** | −236 (−25.3%) | −157 | 2 → **0** | 4 → **0** | 5 → **0** |
| **ACT 21** | 40 | 1,019 | 1,133 | **787** | −346 (−30.5%) | −232 | 0 → **0** | 3 → **0** | 5 → **0** |
| **TOTAL** | **262** | **6,198** | **6,686** | **5,046** | **−1,640 (−24.5%)** | **−1,152** | **6 → 0** | **30 → 0** | **29 → 0** |

- **ODV vs. OLV shift:** From **+488 words bloated** above OLV to **−1,152 words tighter** than OLV (negative delta in all 7 chapters).
- **Word-to-Greek ratio range (all 262 verses):** `0.71` (`21:35`) to `1.93` (`16:34`) — strictly inside `[0.65, 2.85]` with `0` warnings.
- **Note on `ACT 15:34`:** Aligned the `[[...]]` editorial marker punctuation with the existing `ACT 8:37` ODV precedent (`...Byzantine Majority Text. See note.`), eliminating the sole remaining semicolon.

---

## 3. Notable Before / After Samples

- **Acts 15:10 (Splitting long sentence, tightening metaphor, clean apostrophes):**
  - *Before:* So why are you testing God now by trying to strap a yoke onto these disciples’ necks—a burden that neither our ancestors nor we ourselves were ever able to carry?
  - *After:* So why are you testing God now? Why try to place a yoke on the necks of these disciples that neither our ancestors nor we could carry?
- **Acts 15:19, 21, 28 (Smoothing Bible-ese `Therefore` / `For` openers & keeping the letter dignified):**
  - *Before (15:19):* Therefore, it is my judgment that we should not create needless obstacles for the Gentiles who are turning to God.
  - *After (15:19):* So in my judgment, we shouldn’t trouble the Gentiles who are turning to God.
  - *Before (15:28):* For it seemed right to the Holy Spirit and to us not to place any heavier burden on you beyond these essential requirements:
  - *After (15:28):* It seemed right to the Holy Spirit and to us not to place any heavier burden on you beyond these essentials:
- **Acts 16:37 (Removing double em-dash chain & 46-word sentence):**
  - *Before:* But Paul told the officers, ‘They flogged us in public without even a trial—even though we are Roman citizens!—and threw us into prison. Now they expect to push us out quietly behind closed doors? Absolutely not! Let them come down here themselves and escort us out.’
  - *After:* But Paul told them, ‘They beat us publicly without a trial, even though we’re Roman citizens, and threw us in prison. Now they’re pushing us out secretly? No! Let them come and escort us out themselves.’
- **Acts 17:26–28 (Areopagus speech — crisp, dignified, zero `For` opener):**
  - *Before (17:26):* From one single ancestor he brought forth every nation of humanity to live across the entire face of the earth, setting their appointed eras in history and fixing the boundaries of the lands where they live.
  - *After (17:26):* From one ancestor he made every nation of humanity to live across the earth. He set their appointed times and the boundaries of their lands.
  - *Before (17:28):* For in him we live, move, and exist—just as some of your own poets have written: “We too are his offspring.”
  - *After (17:28):* In him we live, move, and exist, just as some of your own poets have said: “We too are his offspring.”
- **Acts 18:18 (Cutting 50-word bloat down to 31 crisp words):**
  - *Before:* Paul stayed on in Corinth for quite some time after that. Eventually he said farewell to the brothers and sisters and set sail for Syria, taking Priscilla and Aquila with him. Before sailing, he had his hair shaved off at the port of Cenchreae because he had made a vow.
  - *After:* Paul stayed on much longer, then said farewell to the brothers and sisters and sailed for Syria with Priscilla and Aquila. At Cenchreae he shaved his head because of a vow.
- **Acts 19:26–27 (Breaking 44- and 48-word sentences, preserving `ἱερόν` vs. `ναός`):**
  - *Before (19:27):* So there is a real danger not only that our trade will fall into disgrace, but also that the magnificent temple grounds of the great goddess Artemis will lose all prestige—and that she herself, whom all Asia and the entire world worship, will be robbed of her glory!’
  - *After (19:27):* Our trade could fall into disgrace. Worse, the temple grounds of the great goddess Artemis may count for nothing. She whom all Asia and the world worship could lose her glory!’
- **Acts 20:8, 16, 28 (Fixing `assembled`, removing narrative contraction `wouldn’t`, preserving `church of God`):**
  - *Before (20:8):* There were plenty of oil lamps burning in the upstairs room where we had assembled.
  - *After (20:8):* Many lamps burned in the upstairs room where we gathered.
  - *Before (20:16):* Paul had decided to bypass Ephesus so he wouldn’t get delayed in the province of Asia, because he was eager to make it to Jerusalem in time for the day of Pentecost if at all possible.
  - *After (20:16):* Paul had decided to sail past Ephesus so he would not lose time in Asia. He hurried to reach Jerusalem by Pentecost if possible.
- **Acts 21:11 (Staying faithful to Greek `οἱ Ἰουδαῖοι` without adding `authorities`, breaking 32w sentence):**
  - *Before:* He came to us, took Paul’s belt, and tied up his own hands and feet with it. Then he announced, ‘Here is what the Holy Spirit says: “This is how the Jewish authorities in Jerusalem will bind the owner of this belt and turn him over to the Gentiles.”’
  - *After:* He took Paul’s belt and tied his own feet and hands. ‘This is what the Holy Spirit says: “In this way the Jews in Jerusalem will bind this belt’s owner and hand him over to the Gentiles.”’

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **ACT 15:20** | ‘food polluted by idols, sexual immorality, the meat of strangled animals, and blood’ | `τῶν ἀλισγημάτων τῶν εἰδώλων, καὶ τῆς πορνείας, καὶ τοῦ πνικτοῦ, καὶ τοῦ αἵματος` | ‘idolatry, sexual immorality, and murder’ (with the Golden Rule in Western MSS) | SR-GNT/Alexandrian text includes `καὶ τοῦ πνικτοῦ`, favoring the Lev 17–18 ritual/food abstentions for resident aliens (`gērîm`); the Western text (D) omits `πνικτοῦ` and casts the list as three moral vices. |
| **ACT 16:12** | ‘a leading city of that district of Macedonia and a Roman colony’ | `πρώτη τῆς μερίδος Μακεδονίας πόλις, κολωνία` | ‘a city of the first district of Macedonia’ (or ‘the foremost city of that district’) | Geographical crux: Amphipolis was officially the capital of Macedonia’s first administrative `meris`. `πρώτη` likely carries the honorary civic sense ‘leading / foremost’ (or reflects a minor early variant `πρώτης`). |
| **ACT 17:22** | ‘very religious’ | `δεισιδαιμονεστέρους` | ‘rather superstitious’ / ‘unusually devout in religion’ | Deliberately ambiguous Attic comparative: Paul opens with courteous *captatio benevolentiae* (‘very religious’), though Attic philosophers could also use the term critically (‘fearful of spirits / superstitious’). |
| **ACT 18:17** | ‘Then everyone grabbed Sosthenes, the synagogue leader, and beat him’ | `Ἐπιλαβόμενοι δὲ πάντες Σωσθένην τὸν ἀρχισυνάγωγον` | ‘Then all the Greeks seized Sosthenes’ (Byzantine 𝔐) | SR-GNT (`𝔓⁷⁴ ℵ A B`) reads terse `πάντες` (‘everyone / all’), leaving unstated whether frustrated Jewish accusers or hostile Greek bystanders turned on Sosthenes after Gallio dismissed the case. |
| **ACT 19:16** | ‘overpowered them all’ | `κατακυριεύσας ἀμφοτέρων` | ‘overpowered both of them’ | Literally ‘both’ (`ἀμφοτέρων`), reflecting either late Koine loosening of `ἀμφότεροι` to ‘all’ (after v. 14 mentions ‘seven sons’) or an original source referring to two exorcists. |
| **ACT 20:28** | ‘Shepherd the church of God, which he obtained with his own blood.’ | `ποιμαίνειν τὴν ἐκκλησίαν τοῦ Θεοῦ, ἣν περιεποιήσατο διὰ τοῦ αἵματος τοῦ ἰδίου` | ‘the church of the Lord’ (`τοῦ Κυρίου`, `𝔓⁷⁴ A C* D E`); or ‘with the blood of his own [Son]’ | Major textual and theological crux. SR-GNT (`ℵ B`) follows `τοῦ Θεοῦ`, and `τοῦ αἵματος τοῦ ἰδίου` can be read either directly (‘his own blood’) or elliptically (‘the blood of his own One / Son’). |
| **ACT 21:11** | ‘the Jews in Jerusalem will bind this belt’s owner’ | `οὕτως δήσουσιν ἐν Ἰερουσαλὴμ οἱ Ἰουδαῖοι` | ‘the Jewish leaders/authorities in Jerusalem’ | Removed the narrower interpretive gloss `authorities` so ODV matches `οἱ Ἰουδαῖοι` directly, especially since a crowd of Diaspora Asian Jews seizes Paul in 21:27–30 before Roman soldiers chain him in 21:33. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("ACT", ch, src, tr)` plus structural, typographical, contraction, and glossary-lock checks across all 7 chapters:

```text
SHA256 BEFORE: 65223bedbf69df2a4b29e7246eec6c82dd44556ac3fe0823a6144b2f92e344dd
SHA256 AFTER : 65223bedbf69df2a4b29e7246eec6c82dd44556ac3fe0823a6144b2f92e344dd
ACT 15: 41v | OLV=923 ODV=793 (diff -130) | ;=0 —=0 | >=32w=0 [] | poetry=[16, 17, 18] | byz=[] omit=[34] | errs=0 warns=0
ACT 16: 40v | OLV=942 ODV=781 (diff -161) | ;=0 —=0 | >=32w=0 [] | poetry=[] | byz=[] omit=[] | errs=0 warns=0
ACT 17: 34v | OLV=848 ODV=706 (diff -142) | ;=0 —=0 | >=32w=0 [] | poetry=[] | byz=[] omit=[] | errs=0 warns=0
ACT 18: 28v | OLV=658 ODV=546 (diff -112) | ;=0 —=0 | >=32w=0 [] | poetry=[] | byz=[] omit=[] | errs=0 warns=0
ACT 19: 41v | OLV=955 ODV=737 (diff -218) | ;=0 —=0 | >=32w=0 [] | poetry=[] | byz=[41] omit=[] | errs=0 warns=0
ACT 20: 38v | OLV=853 ODV=696 (diff -157) | ;=0 —=0 | >=32w=0 [] | poetry=[] | byz=[] omit=[] | errs=0 warns=0
ACT 21: 40v | OLV=1019 ODV=787 (diff -232) | ;=0 —=0 | >=32w=0 [] | poetry=[] | byz=[] omit=[] | errs=0 warns=0
TOTAL: 262v | OLV=6198 ODV=5046 (diff -1152) | ;=0 —=0 | >=32w=0 | ratio=[0.71 (21:35), 1.93 (16:34)] | audit errs=0 warns=0
Poetry mismatches: []
Byzantine bracket issues: []
ASCII quotes: []
Single brackets: []
Markdown italics: []
NFC issues: []
Quote balance check: 0 issues
Bible-ese hits: 0
```

- **`export_nt.audit_chapter`:** `errs=[]`, `warns=[]` on all 7 chapters.
- **Bracket locks:** `ACT 15:34` (`omitted_both`) and `ACT 19:41` (`byzantine_only`) both preserve `[[...]]`.
- **Poetry line counts (`\n`):** `3/3` `is_poetry: true` verses (`ACT 15:16–18`) match `literary` `\n` count exactly.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks:** All 63 checked `SYNOPTIC_ACTS_glossary.json` locks verified intact (`kingdom of God` / `kingdom`, `Messiah` / `Christ`, `good news`, `proclaim`, `repent` / `repentance`, `Holy Spirit`, `miracles`, `miraculous signs and wonders`, `foreign gods` at `17:18`, `served` at `17:25`, `church` vs. civic `assembly`, `the Way`, `town clerk` at `19:35`, `temple courts` / `temple grounds` vs. `shrines`, `brother` vs. `brothers and sisters`, `boy` at `20:12`, `blessed` at `20:35`, `Sabbath` / `first day of the week`, `righteousness`, `resurrection`, `grace`, `heart`, `church of God` at `20:28`).
- **Dialogue contractions:** Natural curly-apostrophe (`’`) contractions applied consistently inside ordinary spoken dialogue; zero contractions in narrative prose; reverent uncontracted cadence preserved in the OT quote (`15:16–18`), the Jerusalem Council letter (`15:23–29`), Paul’s Areopagus address (`17:22–31`), and Paul’s Miletus farewell testament (`20:18–35`).
