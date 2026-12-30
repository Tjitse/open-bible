# Luke 1–6 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/LUK/ch_01.json` through `ch_06.json` (`302` verses across 6 chapters; `41` poetry verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_06.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `3a689f433e651d5c33f63e4190fe0b780196dcbb79e3aa9c8150a3e1cdda45b9` |
| **After** | `3a689f433e651d5c33f63e4190fe0b780196dcbb79e3aa9c8150a3e1cdda45b9` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **LUK 1** | 80 | 1,525 | 1,584 | **1,285** | −299 (−18.9%) | 3 → **0** | 10 → **0** | 2 → **0** |
| **LUK 2** | 52 | 1,058 | 1,111 | **882** | −229 (−20.6%) | 1 → **0** | 6 → **0** | 2 → **0** |
| **LUK 3** | 38 | 839 | 821 | **678** | −143 (−17.4%) | 4 → **0** | 3 → **0** | 4 → **0** |
| **LUK 4** | 44 | 940 | 1,023 | **849** | −174 (−17.0%) | 0 → **0** | 4 → **0** | 4 → **0** |
| **LUK 5** | 39 | 893 | 973 | **757** | −216 (−22.2%) | 2 → **0** | 10 → **0** | 3 → **0** |
| **LUK 6** | 49 | 1,150 | 1,283 | **992** | −291 (−22.7%) | 7 → **0** | 7 → **0** | 6 → **0** |
| **TOTAL** | **302** | **6,405** | **6,795** | **5,443** | **−1,352 (−19.9%)** | **17 → 0** | **40 → 0** | **21 → 0** |

- **ODV vs. OLV shift:** From **+390 words bloated** above OLV to **−962 words tighter** than OLV.
- **Word-to-Greek ratio range (all 302 verses):** `0.70` (`1:40`) to `2.00` (`1:3`) — strictly inside `[0.65, 2.85]`.
- **Note on verse count:** Exact SR-GNT verse count in Luke 1–6 is `302` (`80 + 52 + 38 + 44 + 39 + 49`); `0` `byzantine_only` / `omitted_both` verses occur in this batch.

---

## 3. Notable Before / After Samples

- **Luke 1:39 & 1:56 (Tightening padding & keeping strictly faithful to Greek):**
  - *Before (1:39):* Shortly afterward Mary got ready and hurried south into the hill country of Judea, to a town in Judah.
  - *After (1:39):* Soon afterward Mary hurried into the hill country, to a town in Judah.
  - *Before (1:56):* Mary remained with Elizabeth for roughly three months before returning home to Nazareth.
  - *After (1:56):* Mary stayed with Elizabeth about three months, then returned home.
- **Luke 1:46–55 (Magnificat — crisp, reverent, uncontracted poetry with exact `\n` parity):**
  - *Before (1:46–47):* Then Mary sang out:\n‘With all my soul I praise the greatness of the Lord, / and my spirit overflows with joy in God my Savior!
  - *After (1:46–47):* Then Mary said:\n‘My soul magnifies the Lord, / and my spirit rejoices in God my Savior,
- **Luke 2:10–14 (Angelic announcement & Gloria — removing bloat & preserving genitive `εὐδοκίας`):**
  - *Before (2:14):* ‘Honor and glory to God in the highest heavens,\nand peace on earth to the people he delights to bless!’
  - *After (2:14):* ‘Glory to God in the highest,\nand peace on earth to those he favors!’
- **Luke 3:1 (Removing em-dashes & splitting 40-word sentence):**
  - *Before:* In the fifteenth year of Emperor Tiberius’s reign—while Pontius Pilate served as governor of Judea, Herod Antipas ruled as tetrarch of Galilee, his brother Philip ruled the region of Ituraea and Trachonitis, and Lysanias governed Abilene—
  - *After:* In the fifteenth year of Tiberius Caesar’s reign, Pontius Pilate was governor of Judea and Herod was tetrarch of Galilee. His brother Philip ruled Ituraea and Trachonitis, and Lysanias ruled Abilene.
- **Luke 5:14 & 5:24 (Cleaning indirect/direct quote shift & removing em-dashes):**
  - *Before (5:24):* To prove to you that the Son of Man holds authority right here on earth to forgive sins’—he turned to the paralyzed man—‘I command you: get up, pick up your mat, and walk home.’
  - *After (5:24):* To show you that the Son of Man has authority on earth to forgive sins,’ he told the paralyzed man. ‘I tell you: get up, pick up your mat, and go home.’
- **Luke 6:20–22 (Sermon on the Plain Beatitudes — matching Matthew benchmark `Blessed` & exact `\n` lineation):**
  - *Before (6:20):* Raising his eyes to look at his disciples, Jesus spoke:\n‘Deeply favored are you who live in poverty,\nfor the kingdom of God belongs to you.
  - *After (6:20):* Looking at his disciples, Jesus said:\n‘Blessed are you who are poor,\nfor the kingdom of God is yours.
- **Luke 6:42 (Removing semicolon, tightening bloat, natural contractions in dialogue):**
  - *Before:* How can you possibly say to your brother, “Brother, let me pull that speck out of your eye,” when you yourself cannot even see the massive beam in your own eye? You hypocrite! Pull the beam out of your own eye first; then you will see clearly enough to take the speck out of your brother’s eye.
  - *After:* How can you tell your brother, “Brother, let me pull the speck out of your eye,” when you can’t see the beam in your own? Hypocrite! Pull the beam out of your own eye first. Then you’ll see clearly to remove the speck from your brother’s eye.

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("LUK", ch, src, tr)` plus structural/typographical checks across all 6 chapters:

```text
ch | verses | OLV_w | ODV_w | delta  | semi | emdash | >=32w | ascii_q | sbrack | ital | nfc  | pm | errs | warns | min_r | max_r
01 |     80 |  1525 |  1285 |   -240 |    0 |      0 |     0 |       0 |      0 |    0 | True |  0 |    0 |     0 |  0.70 |  2.00
02 |     52 |  1058 |   882 |   -176 |    0 |      0 |     0 |       0 |      0 |    0 | True |  0 |    0 |     0 |  0.72 |  1.62
03 |     38 |   839 |   678 |   -161 |    0 |      0 |     0 |       0 |      0 |    0 | True |  0 |    0 |     0 |  0.78 |  1.50
04 |     44 |   940 |   849 |    -91 |    0 |      0 |     0 |       0 |      0 |    0 | True |  0 |    0 |     0 |  0.80 |  2.00
05 |     39 |   893 |   757 |   -136 |    0 |      0 |     0 |       0 |      0 |    0 | True |  0 |    0 |     0 |  0.71 |  1.38
06 |     49 |  1150 |   992 |   -158 |    0 |      0 |     0 |       0 |      0 |    0 | True |  0 |    0 |     0 |  0.71 |  1.75
TOTAL |    302 |  6405 |  5443 |   -962 |    0 |      0 |     0
RATIO RANGE: 0.70 (1:40) to 2.00 (1:3)
SHA-256: 3a689f433e651d5c33f63e4190fe0b780196dcbb79e3aa9c8150a3e1cdda45b9
ALL_OK: True
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 6 chapters.
- **Poetry line counts (`\n`):** `41/41` `is_poetry: true` verses match `literary` line count exactly.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced via nested stack verifier across all 6 chapters; `0` straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** `0` single brackets `[...]`, `0` markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks:** All `SYNOPTIC_ACTS_glossary.json` locks verified (`kingdom of God`, `Messiah`, `Son of Man`, `Son of God`, `teachers of the Law`, `inner sanctuary` vs. `temple courts`, `Teacher` vs. `Master`, `Servant` for covenantal `παῖς`, `apostles`, `Blessed`, `Hypocrite`, `release`, `Gentiles`, `Savior`, `Lord of the Sabbath`, `Holy Spirit`, `devil`, `impure spirits`, `tax collectors`, `sinners`, `mercy`, `righteousness`).
- **Dialogue contractions:** Natural curly-apostrophe (`’`) contractions applied consistently inside spoken prose dialogue; `0` contractions in narrative prose; `0` contractions in poetry/canticles/OT quotes/Beatitudes.

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **LUK 1:78** | rising dawn from above | `ἀνατολὴ ἐξ ὕψους` | rising branch / morning star from on high | LXX `ἀνατολή` renders both Heb. *ṣemaḥ* (messianic ‘branch/shoot’, Jer 23:5; Zech 3:8; 6:12) and astronomical ‘sunrise/dawn’; context of v. 79 favors light imagery. |
| **LUK 2:7** | guest room | `ἐν τῷ καταλύματι` | inn / lodging place | Classical/NT `κατάλυμα` denotes an upper/family guest room (cf. Luke 22:11) rather than a commercial inn (`πανδοχεῖον`, Luke 10:34); trimmed unsupported `family`. |
| **LUK 2:14** | to those he favors | `ἐν ἀνθρώποις εὐδοκίας` | goodwill toward humanity (Byz. `εὐδοκία`) | SR-GNT/earliest Alexandrian-Western witnesses read genitive `εὐδοκίας` (‘people of his favor’), whereas Byzantine `𝔐` reads nominative `εὐδοκία`. |
| **LUK 2:34** | cause the falling and rising of many in Israel | `εἰς πτῶσιν καὶ ἀνάστασιν πολλῶν ἐν τῷ Ἰσραήλ` | destined for the downfall and resurrection of many | `ἀνάστασις` frequently means ‘resurrection’, though paired with `πτῶσις` here it primarily expresses two-sided covenantal division (some fall, others rise). |
| **LUK 4:18** | release for captives ... send the oppressed out in freedom | `αἰχμαλώτοις ἄφεσιν ... τεθραυσμένους ἐν ἀφέσει` | forgiveness for captives / liberty to the crushed | `ἄφεσις` spans both Jubilee ‘release/liberty’ (Isa 61:1; 58:6 LXX) and ‘forgiveness of sins’ (Luke 1:77; 3:3); Luke echoes both themes deliberately. |
| **LUK 5:17** | The Lord’s power was with Jesus to heal. | `δύναμις Κυρίου ἦν εἰς τὸ ἰᾶσθαι αὐτόν` | power of the Lord was present to heal them (Byz. `αὐτούς`) | SR-GNT reads singular `αὐτόν` (‘for him [Jesus] to heal’); trimmed earlier vague phrasing `heal the sick` to keep the singular focus crisp. |
| **LUK 6:35** | lend expecting nothing back | `δανίζετε μηδὲν ἀπελπίζοντες` | lend without despairing / giving up on no one | `ἀπελπίζω` normally means ‘despair’ in Hellenistic Greek (so some read ‘never giving up’), though ‘expecting no return’ fits vv. 32–34’s repayment parallel. |
| **LUK 6:48** | because it was well built | `διὰ τὸ καλῶς οἰκοδομῆσθαι αὐτήν` | because it was founded on the rock (Byz.) | SR-GNT/P75/ℵ/B read `διὰ τὸ καλῶς οἰκοδομῆσθαι αὐτήν`; Byzantine `𝔐` harmonizes toward Matt 7:25 (`τεθεμελίωτο γὰρ ἐπὶ τὴν πέτραν`). |
