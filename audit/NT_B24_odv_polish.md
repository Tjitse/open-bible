# Revelation 1–11 (`ODV` / `dynamic`) Prose Polish Audit Report (Batch B24)

**Scope:** `json/nt/REV/ch_01.json` through `ch_11.json` (`194` verses across 11 chapters; `11` poetry verses; `0` `byzantine_only`/`omitted_both` verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_11.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `d2db2cc76bd05c6f22bc75825051f57b9d2dbe71c1127e9783f1f01aa7f97e81` |
| **After** | `d2db2cc76bd05c6f22bc75825051f57b9d2dbe71c1127e9783f1f01aa7f97e81` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta (ODV) | vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **REV 1** | 20 | 554 | 587 | **501** | −86 (−14.7%) | −53 | 4 → **0** | 9 → **0** | 4 → **0** |
| **REV 2** | 29 | 794 | 902 | **730** | −172 (−19.1%) | −64 | 0 → **0** | 13 → **0** | 9 → **0** |
| **REV 3** | 22 | 656 | 728 | **570** | −158 (−21.7%) | −86 | 3 → **0** | 12 → **0** | 6 → **0** |
| **REV 4** | 11 | 341 | 344 | **287** | −57 (−16.6%) | −54 | 1 → **0** | 1 → **0** | 0 → **0** |
| **REV 5** | 14 | 408 | 435 | **371** | −64 (−14.7%) | −37 | 0 → **0** | 7 → **0** | 1 → **0** |
| **REV 6** | 17 | 499 | 510 | **421** | −89 (−17.5%) | −78 | 1 → **0** | 6 → **0** | 6 → **0** |
| **REV 7** | 17 | 477 | 479 | **379** | −100 (−20.9%) | −98 | 2 → **0** | 1 → **0** | 3 → **0** |
| **REV 8** | 13 | 389 | 399 | **313** | −86 (−21.6%) | −76 | 0 → **0** | 0 → **0** | 1 → **0** |
| **REV 9** | 21 | 539 | 524 | **437** | −87 (−16.6%) | −102 | 1 → **0** | 10 → **0** | 0 → **0** |
| **REV 10** | 11 | 344 | 331 | **266** | −65 (−19.6%) | −78 | 0 → **0** | 2 → **0** | 4 → **0** |
| **REV 11** | 19 | 568 | 572 | **487** | −85 (−14.9%) | −81 | 1 → **0** | 9 → **0** | 4 → **0** |
| **TOTAL** | **194** | **5,569** | **5,811** | **4,762** | **−1,049 (−18.1%)** | **−807 (−14.5%)** | **13 → 0** | **70 → 0** | **38 → 0** |

- **ODV vs. OLV shift:** From **+242 words bloated** above OLV to **−807 words tighter** than OLV.
- **Word-to-Greek ratio range (all 194 verses):** `0.65` (`11:16`) to `1.78` (`2:15`) — strictly inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Rev 1:1 (Preserving `Ἀποκάλυψις Ἰησοῦ Χριστοῦ` ambiguity & trimming padding):**
  - *Before:* This is the revelation from Jesus Christ, which God granted him so that he could show his servants what must happen very soon. Christ conveyed it in vivid signs by sending his angel to his servant John,
  - *After:* This is the revelation of Jesus Christ. God gave it to him to show his servants what must happen soon. He made it known by sending his angel to his servant John,
- **Rev 1:16 (Crisp prophetic cadence, splitting compound sentence):**
  - *Before:* In his right hand he held seven stars, out of his mouth projected a sharp double-edged sword, and his face blazed like the midday sun shining in full power.
  - *After:* In his right hand he held seven stars. A sharp, double-edged sword came from his mouth. His face shone like the sun in full power.
- **Rev 2:2 (Cutting doublets & em-dash; natural contractions in church letter):**
  - *Before:* I know all your deeds, your exhausting labor, and your patient endurance. I know that you refuse to put up with wicked people—you put those who claim to be apostles to the test, exposed their claim as empty, and found them to be frauds.
  - *After:* I know your deeds, your hard work, and your patient endurance. I know you can’t tolerate evil people. You tested those who claim to be apostles and found them false.
- **Rev 3:17 (Cutting filler & em-dash; sharp direct address):**
  - *Before:* You boast, “I am rich! I have built up great wealth and do not need a single thing!” You have no idea that you are the truly wretched one—pitiful, impoverished, blind, and stripped bare!
  - *After:* You say, “I’m rich! I’ve grown wealthy and don’t need a thing.” You don’t realize you’re wretched, pitiful, poor, blind, and naked!
- **Rev 4:8 (Restored exact poetic lineation matching `OLV`; elevated uncontracted register):**
  - *Before:* Each of the four living creatures had six wings covered with eyes all around and underneath. Day and night, without ever pausing, they cry out: ‘Holy, holy, holy is the Lord God Almighty—the One who always was, who is now, and who is coming!’
  - *After:* Each of the four living creatures had six wings, full of eyes all around and underneath. Day and night they never stop saying:\n‘Holy, holy, holy,\nLord God Almighty,\nwho was, and who is, and who is coming!’
- **Rev 5:9 (Restored 5-line break hymn structure, smoothed `For` opener, removed filler):**
  - *Before:* And they burst into a brand-new song of praise: ‘You alone are worthy to take the scroll and break open its seals! For you were slaughtered as a sacrifice, and by shedding your blood you bought us back for God out of every tribe, language, people, and nation.
  - *After:* And they sang a new song:\n‘You are worthy to take the scroll\nand open its seals,\nbecause you were slaughtered,\nand with your blood you bought us for God\nfrom every tribe, language, people, and nation.
- **Rev 6:8 (Cutting em-dash & amplified adjectives; locking `wild animals` & `sharp sword`):**
  - *Before:* I looked, and there was a corpse-pale green horse! Its rider was named Death, and Hades trailed right behind him. The two of them were granted power over a quarter of the earth—to kill with the sharp sword, with starvation, with deadly plague, and by the wild animals of the earth.
  - *After:* I looked, and there was a pale-green horse! Its rider was named Death, and Hades followed close behind. They were given authority over a fourth of the earth to kill with sharp sword, famine, plague, and wild animals.
- **Rev 9:11 (Removing inline interpretive gloss from `dynamic`):**
  - *Before:* They are ruled by a king—the angel of the Abyss—whose name in Hebrew is Abaddon, and in Greek is Apollyon, which means ‘Destroyer.’
  - *After:* Their king is the angel of the Abyss. His Hebrew name is Abaddon, and in Greek he is called Apollyon.
- **Rev 10:6 (Breaking 40-word sentence & removing em-dash):**
  - *Before:* and took a solemn oath by the One who lives forever and ever—who created heaven and everything in it, the earth and everything on it, and the sea and everything in it: ‘There will be no further delay!
  - *After:* He swore by the One who lives forever and ever, who created heaven, earth, sea, and everything in them: ‘There will be no more delay!
- **Rev 11:15 (Restored exact poetic lineation & singular `kingdom of the world`):**
  - *Before:* Then the seventh angel sounded his trumpet, and mighty voices erupted across heaven: ‘The kingdom of the world has now become the kingdom of our Lord and of his Christ, and he will reign as king forever and ever!’
  - *After:* Then the seventh angel sounded his trumpet, and loud voices echoed in heaven:\n‘The kingdom of the world has become\nthe kingdom of our Lord and of his Christ,\nand he will reign forever and ever!’

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **Rev 1:5** | has freed us from our sins by his blood | λύσαντι ἡμᾶς ἐκ τῶν ἁμαρτιῶν ἡμῶν (SR-GNT) | has washed us from our sins by his blood (`λούσαντι`, BYZ/TR) | Sound-alike verbs (`λύω` ‘loose/free’ vs. `λούω` ‘wash’) diverged early in manuscripts; `λύσαντι` has stronger early witness support and pairs closely with `ἐκ` (‘out of’). |
| **Rev 1:10** | I was in the Spirit | ἐγενόμην ἐν Πνεύματι (SR-GNT) | I was in spirit (`ἐν πνεύματι`, BYZ) / in a prophetic trance | Capitalizing `Spirit` follows the divine-agency reading of the Holy Spirit transporting John into vision (cf. 4:2; 17:3; 21:10); lowercase ‘in spirit’ stresses the visionary mode of perception. |
| **Rev 3:14** | the ruler and source of God’s creation | ἡ ἀρχὴ τῆς κτίσεως τοῦ Θεοῦ | the beginning of God’s creation / the first created being | Active Koine `ἀρχή` denotes ‘origin, source, supreme ruler’ (parallel to Col 1:15–18), rather than a passive first creature; ‘beginning’ preserves the lexical ambiguity. |
| **Rev 5:9–10** | bought us … You made them a kingdom and priests, and they will reign | ἠγόρασας … ἡμᾶς … ἐποίησας αὐτούς … βασιλείαν καὶ ἱερεῖς, καὶ βασιλεύσουσιν (SR-GNT) | made us kings and priests (`βασιλεῖς`, BYZ) / they reign (present `βασιλεύουσιν`, alternate mss) | SR-GNT preserves the striking shift from 1st-person `ἡμᾶς` (v. 9) to 3rd-person `αὐτούς` (v. 10), corporate `βασιλείαν` (‘kingdom’) vs. BYZ plural `βασιλεῖς` (‘kings’), and future `βασιλεύσουσιν` (‘will reign’) vs. present-tense witnesses (`βασιλεύουσιν`). |
| **Rev 8:13** | Woe, woe, woe to those who live on the earth! | οὐαὶ, οὐαὶ, οὐαὶ, τοὺς κατοικοῦντας (SR-GNT) | dative ‘to those who dwell’ (`τοῖς κατοικοῦσιν`, BYZ) | Accusative `τοὺς κατοικοῦντας` reflects Revelation’s characteristic Semitic/solecistic syntax (cf. 12:12); Byzantine smooths to standard dative with identical English sense. |
| **Rev 9:21** | nor of their wickedness | οὔτε ἐκ τῆς πονηρίας αὐτῶν (SR-GNT) | nor of their sexual immorality (`πορνείας`, BYZ) | Genuine manuscript divergence between `πονηρίας` (‘wickedness, malice’) in SR-GNT and `πορνείας` (‘sexual immorality’) in the Byzantine tradition. |
| **Rev 10:6** | There will be no more delay! | χρόνος οὐκέτι ἔσται | Time will be no more! | In apocalyptic context leading into the seventh trumpet (10:7), `χρόνος` means ‘waiting time / delay’ before consummation rather than the metaphysical abolition of time itself. |
| **Rev 11:15** | The kingdom of the world has become the kingdom of our Lord and of his Christ | ἡ βασιλεία τοῦ κόσμου | The kingdoms of the world (`αἱ βασιλεῖαι`, TR harmonization) | Both SR-GNT and Robinson–Pierpont BYZ attest the singular `ἡ βασιλεία` (‘kingdom / sovereignty’), emphasizing God’s displacement of one unified rival world-dominion rather than merely political nations. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("REV", ch, src, tr)` plus structural, glossary, poetry, and typographical checks across all 11 chapters:

```text
SHA256 BEFORE: d2db2cc76bd05c6f22bc75825051f57b9d2dbe71c1127e9783f1f01aa7f97e81
SHA256 AFTER : d2db2cc76bd05c6f22bc75825051f57b9d2dbe71c1127e9783f1f01aa7f97e81
SHA256 MATCH : True

Ch | V  | OLV  | ODVb | ODVa | d_b->a | d_vsOLV | ;    | —     | >=32w | audit
 1 | 20 |  554 |  587 |  501 |    -86 |     -53 | 4->0 |  9->0 | 4->0 | e=0 w=0
 2 | 29 |  794 |  902 |  730 |   -172 |     -64 | 0->0 | 13->0 | 9->0 | e=0 w=0
 3 | 22 |  656 |  728 |  570 |   -158 |     -86 | 3->0 | 12->0 | 6->0 | e=0 w=0
 4 | 11 |  341 |  344 |  287 |    -57 |     -54 | 1->0 |  1->0 | 0->0 | e=0 w=0
 5 | 14 |  408 |  435 |  371 |    -64 |     -37 | 0->0 |  7->0 | 1->0 | e=0 w=0
 6 | 17 |  499 |  510 |  421 |    -89 |     -78 | 1->0 |  6->0 | 6->0 | e=0 w=0
 7 | 17 |  477 |  479 |  379 |   -100 |     -98 | 2->0 |  1->0 | 3->0 | e=0 w=0
 8 | 13 |  389 |  399 |  313 |    -86 |     -76 | 0->0 |  0->0 | 1->0 | e=0 w=0
 9 | 21 |  539 |  524 |  437 |    -87 |    -102 | 1->0 | 10->0 | 0->0 | e=0 w=0
10 | 11 |  344 |  331 |  266 |    -65 |     -78 | 0->0 |  2->0 | 4->0 | e=0 w=0
11 | 19 |  568 |  572 |  487 |    -85 |     -81 | 1->0 |  9->0 | 4->0 | e=0 w=0

TOTALS: verses=194 | OLV=5569w | ODV before=5811w | ODV after=4762w (diff -1049 vs before, -807 vs OLV)
;=0 | —=0 | >=32w=0 | ratio 0.65 (11:16) to 1.78 (2:15) | poetry=11/11 | byz=0
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 11 chapters.
- **Poetry line counts (`\n`):** `11/11` `is_poetry: true` verses match `literary` newline count exactly (`4:8, 4:11, 5:9–10, 5:12–13, 7:10, 7:12, 11:15, 11:17–18`); zero contractions inside heavenly hymns.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks (`REV_glossary.json`):** `48/48` targeted lock checks passed (`revelation`, `prophetic message`, `Lamb`, `throne`, `living creatures`, `be victorious`/`overcome`, `seal`, `trumpet`, `bowls`, `beast`/`wild animals`, `faithful witness`/`testimony`, `scroll`/`book of life`, `shelter`, `temple`, `altar`, `slaughtered`, `worship`, `kingdom of the world`, `Almighty`, `holy people`, `forever and ever`, `lampstand`, etc.). Zero archaic/interpretive drift terms (`candlestick`, `vial`, `millennium`, `millennial`).
- **Stiff openers:** Zero `Therefore`, `Behold`, `Indeed,`, or causal `For ` sentence/line openers remaining (only temporal `For three and a half days` in `11:9`).
