# Open Bible Pass 2 Adversarial Audit Log — Gospel of Matthew 11–19 (`MAT` 11–19)

- **Auditor Model:** `Gemini Helium (High)`
- **Translator Model:** `Gemini Neon (XHigh)`
- **Scope:** 9 chapters • **333 verses** (`translations/nt/MAT/ch_11.json` – `ch_19.json`)
- **Base Text Verified:** Statistical Restoration GNT (CC BY 4.0) via `data/nt/MAT/ch_11.json` – `ch_19.json`, cross-checked against Robinson-Pierpont Byzantine Majority Text (`byzantine_text`)
- **Glossary Verified:** `data/nt/glossary_synoptics_acts.json` (65 locked Synoptics & Acts lemmas across all 3 tiers)
- **Final Automated Gate (`export_nt.audit_chapter`):** **0 errors, 0 warnings**
- **Total Itemized Revisions Applied:** **67 edits** across 9 chapters

## Executive Summary by Category

| Category | Count |
| :--- | ---: |
| Clean-Room Originality | 49 |
| Clean-Room Originality / Greek Precision | 11 |
| Manuscript Lacuna Fix | 3 |
| Manuscript Witness Accuracy | 2 |
| Exegetical Precision | 1 |
| Greek Precision | 1 |

## Edits per Chapter

| Chapter | Verses | Edits Applied | `audit_chapter` Result |
| :--- | ---: | ---: | :--- |
| `MAT 11` | 30 | 4 | 0 errors, 0 warnings |
| `MAT 12` | 50 | 7 | 0 errors, 0 warnings |
| `MAT 13` | 58 | 15 | 0 errors, 0 warnings |
| `MAT 14` | 36 | 4 | 0 errors, 0 warnings |
| `MAT 15` | 39 | 5 | 0 errors, 0 warnings |
| `MAT 16` | 28 | 8 | 0 errors, 0 warnings |
| `MAT 17` | 27 | 3 | 0 errors, 0 warnings |
| `MAT 18` | 35 | 12 | 0 errors, 0 warnings |
| `MAT 19` | 30 | 9 | 0 errors, 0 warnings |

## Key Cruxes & Hard Gates Verified

- **`MAT 11:19`:** SR-GNT confirmed to read `ἀπὸ τῶν τέκνων αὐτῆς` (‘by her children’); all 3 tiers match SR-GNT, and the early Alexandrian variant `ἔργων` (`ℵ B* W`) is accurately documented in the exegetical note.
- **`MAT 11:23` & `16:18` (`ᾅδης`):** Locked to `Hades` across all 3 tiers (**0** occurrences of `hell`).
- **`MAT 18:9` (`γέεννα`):** Locked to `Gehenna` across all 3 tiers (**0** occurrences of `hell`).
- **Byzantine-Only Verses (`MAT 16:3`, `17:21`, `18:11`):** All three carry `"byzantine_only": true`, double brackets `[[ ... ]]` wrapping exact Robinson-Pierpont Byzantine text across all 3 tiers, and clarified omission/inclusion notes (disambiguating Old Latin `e, ff¹` from `most Old Latin` in `17:21` and `18:11`).
- **Additional Key Cruxes Verified:**
  - `MAT 12:5` (`ἱερόν` = `temple-complex` / `temple courts`, distinct from `ναός`).
  - `MAT 12:18` (`παῖς` = `Servant`, Isa 42:1–4).
  - `MAT 12:28` (`βασιλεία τοῦ Θεοῦ` = `kingdom of God`, strictly distinguished from `τῶν οὐρανῶν`).
  - `MAT 13:35` (omits scribal `Ἠσαΐου`, reading `διὰ τοῦ προφήτου`, retains `κόσμου`).
  - `MAT 16:19` & `18:18` (future-perfect periphrastics `ἔσται δεδεμένον / λελυμένον` rendered transparently across all 3 tiers).
  - `MAT 19:17` (SR-GNT `Τί με ἐρωτᾷς περὶ τοῦ ἀγαθοῦ; Εἷς ἐστιν ὁ ἀγαθός.`).
  - `MAT 19:23–24` (`βασιλεία τῶν οὐρανῶν` in v. 23 vs. `βασιλεία τοῦ Θεοῦ` in v. 24 strictly preserved).
- **Manuscript Lacunae Audited:** Verified zero citations of Codex `A` (lacunose `1:1–25:6`) and zero non-superscript/ASCII papyri or stray markdown/carets. **Caught and fixed 3 erroneous citations of Codex `C` (Ephraemi Rescriptus, lacunose `17:26–18:28`)** at **`MAT 17:26`, `17:27`, and `18:28`**. Confirmed `C` IS extant at `11:2–17:25` (including `16:2b–3`) and `18:29–19:30`; confirmed `P` (024) extant at `11:2`; confirmed `Z` (035) extant at all cited verses (`11:2, 5, 8–10, 16–17; 14:15; 17:15`); confirmed uncial `0237` extant at `15:14`.
- **RULE 1 (Narrative Historical Presents):** All narrative historical presents (`12:13; 13:28, 29, 51; 14:8, 17, 31; 15:1, 12, 33, 34; 16:15; 17:1 [2×], 20, 25, 26; 18:22, 32; 19:7, 8, 10, 18, 20`) verified present in `OAV` and converted to past tense in `OLV`/`ODV` (gnomic/parabolic presents inside direct speech in `12:44–45` properly retained).
- **Locked Lemma `ἀδελφοί / ἀδελφός`:** Biological `brothers` strictly preserved in `12:46–48; 13:55; 14:3; 17:1; 19:29`; fictive-kinship plural `οἱ ἀδελφοί μου` in `12:49` rendered `brothers` (`OAV`) and inclusive `brothers and sisters` (`OLV`/`ODV`, matching explicit `brother and sister and mother` in `12:50`); singular `ἀδελφός` in `18:15, 21, 35` strictly kept as literal `brother` per `glossary_synoptics_acts.json`.
- **Poetry & Formatting Hard Gates:**
  - `is_poetry: true` verified on all 10 poetic citation verses: `11:10, 12:18, 12:19, 12:20, 12:21, 13:14, 13:15, 13:35, 15:8, 15:9` (covering `11:10, 12:18–21, 13:14–15, 13:35, 15:8–9`).
  - Single square brackets `[...]` in `OLV`/`ODV`: **0**.
  - Straight ASCII quotes anywhere (tiers, notes, pericope titles): **0**.
  - Curly quotes (`‘ ’` / `“ ”`): **100% balanced** across all 9 chapters × 3 tiers (accounting for plural possessives such as `masters’` in `15:27` and `debtors’` in `18:30`).
  - Word-count ratio range: **`0.83x`** (MAT 19:1 (literary, 19/23)) to **`2.60x`** (MAT 11:17 (dynamic, 26/10)) — all within `0.65x–2.85x`.
  - Strong-number `OAV` particle check (`δέ`, `γάρ`, `οὖν`, `ἀλλά`, `μέν`, `δή`, `ἄρα`, `πλήν`, `ἰδού`, `εὐθύς/εὐθέως`, `δεῖ`, `μήτι`, `οὐδέ`, `μηδέ`, `ἐάν`): **0 dropped particles**.

## Itemized Audit Changes (67 Edits)

### 1. `MAT 11:10` (`literary`) — Clean-Room Originality
- **Before:** `“Behold, I send my messenger ahead of your face, / who will prepare your way before you.”`
- **After:** `“Behold, I am sending my messenger before your face, / who will make your way ready ahead of you.”`
- **Rationale:** Breaks ESV/NRSV verbatim echo (‘Behold, I send my messenger before your face, who will prepare your way before you’) while preserving locked lemmas ‘behold’ and ‘way’.

### 2. `MAT 11:15` (`literary`) — Clean-Room Originality
- **Before:** `Whoever has ears to hear, let them hear.`
- **After:** `Let the one who has ears to hear listen.`
- **Rationale:** Breaks verbatim ESV/NIV/NRSV formula (‘Whoever has ears to hear, let them hear’).

### 3. `MAT 11:25` (`literary`) — Clean-Room Originality
- **Before:** `I praise you, Father, Lord of heaven and earth, because you have hidden these things from the wise and learned and revealed them to little children.`
- **After:** `I give you praise, Father, Lord of heaven and earth, because you hid these things from the wise and discerning and unveiled them to little children.`
- **Rationale:** Breaks verbatim NIV echo (‘I praise you, Father, Lord of heaven and earth, because you have hidden these things from the wise and learned’) and mirrors aorist ἔκρυψας.

### 4. `MAT 11:29` (`literary`) — Clean-Room Originality
- **Before:** `for I am gentle and humble of heart, and you will find rest for your souls.`
- **After:** `because I am gentle and lowly of heart, and you will discover rest for your souls.`
- **Rationale:** Breaks close ESV/NIV echo (‘for I am gentle and humble in heart, and you will find rest for your souls’) while retaining locked ‘heart’ and ‘souls’.

### 5. `MAT 12:3` (`literary`) — Clean-Room Originality
- **Before:** `when he and those who were with him were hungry—`
- **After:** `when both he and his companions grew hungry—`
- **Rationale:** Breaks KJV/ESV echo (‘when he and those who were with him were hungry’) and reflects aorist ἐπείνασεν.

### 6. `MAT 12:30` (`literary`) — Clean-Room Originality
- **Before:** `Whoever is not with me is against me, and whoever does not gather with me scatters.`
- **After:** `The one who is not with me stands against me, and the one who does not gather with me scatters.`
- **Rationale:** Breaks verbatim ESV/NIV/NRSV echo while mirroring articular participles ὁ μὴ ὤν / ὁ μὴ συνάγων.

### 7. `MAT 12:31` (`literary`) — Clean-Room Originality
- **Before:** `every sin and blasphemy will be forgiven people, but blasphemy against the Spirit will not be forgiven.`
- **After:** `humanity will be forgiven every sin and blasphemy, yet blasphemy against the Spirit will not be forgiven.`
- **Rationale:** Breaks verbatim ESV echo while retaining locked ‘forgiven’ and ‘Spirit’.

### 8. `MAT 12:34` (`literary`) — Clean-Room Originality
- **Before:** `You brood of vipers! How can you speak good things when you are evil? For out of the abundance of the heart the mouth speaks.`
- **After:** `Offspring of vipers! How can you utter good when you yourselves are evil? For the mouth speaks from what fills the heart to overflowing.`
- **Rationale:** Breaks verbatim ESV echo (‘You brood of vipers!... For out of the abundance of the heart the mouth speaks’) while retaining locked ‘heart’.

### 9. `MAT 12:37` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `For by your words you will be acquitted, and by your words you will be condemned.’`
- **After:** `For from your own words you will be declared righteous, and from your own words you will be condemned.’`
- **Rationale:** Breaks verbatim NIV/NRSV/NASB echo and faithfully captures forensic δικαιωθήσῃ (‘declared righteous’).

### 10. `MAT 12:41` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `The people of Nineveh will stand up at the judgment with this generation and condemn it, because they repented at the proclamation of Jonah—`
- **After:** `The men of Nineveh will rise at the judgment alongside this generation and condemn it, because they repented at Jonah’s proclamation—`
- **Rationale:** Breaks NIV/ESV echo and reflects masculine Ἄνδρες Νινευῖται (‘men of Nineveh’).

### 11. `MAT 12:42` (`literary`) — Clean-Room Originality
- **Before:** `at the judgment with this generation and condemn it, because she traveled from the ends of the earth to hear the wisdom of Solomon—`
- **After:** `at the judgment alongside this generation and condemn it, because she journeyed from earth’s farthest bounds to hear Solomon’s wisdom—`
- **Rationale:** Breaks close ESV/NIV echo while preserving divine passive ‘will be raised up’.

### 12. `MAT 13:3` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `‘Behold, a sower went out to sow.`
- **After:** `‘Look, the sower went out to sow.`
- **Rationale:** Breaks verbatim KJV/ESV/NRSV echo and faithfully translates articular ὁ σπείρων (‘the sower’).

### 13. `MAT 13:4` (`literary`) — Clean-Room Originality
- **Before:** `some seeds fell beside the path, and the birds came and ate them up.`
- **After:** `some seeds dropped along the footpath, and the birds came and devoured them.`
- **Rationale:** Breaks NIV/ESV echo and strengthens κατέφαγεν (‘devoured’).

### 14. `MAT 13:7` (`literary`) — Clean-Room Originality
- **Before:** `Other seeds fell among the thorns, and the thorns grew up and choked them.`
- **After:** `Other seeds dropped among thorns, and the thorns shot up and choked them.`
- **Rationale:** Breaks verbatim ESV/NIV/NRSV echo.

### 15. `MAT 13:9` (`literary`) — Clean-Room Originality
- **Before:** `Whoever has ears, let them hear.’`
- **After:** `Let the one who has ears hear.’`
- **Rationale:** Breaks verbatim NIV/ESV echo.

### 16. `MAT 13:13` (`literary`) — Clean-Room Originality
- **Before:** `This is why I speak to them in parables: because seeing they do not see, and hearing they do not hear, nor do they understand.`
- **After:** `For this reason I speak to them in parables: because seeing they fail to see, and hearing they fail to hear or understand.`
- **Rationale:** Breaks verbatim ESV echo (‘seeing they do not see, and hearing they do not hear, nor do they understand’).

### 17. `MAT 13:14` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `And in them is fulfilled the prophecy of Isaiah that says: / “You will indeed hear, yet never understand, / and you will indeed look, yet never perceive.`
- **After:** `And in them Isaiah’s prophecy is completely fulfilled, saying: / “With hearing you will listen, yet never understand, / and while looking you will see, yet never perceive.`
- **Rationale:** Breaks ESV echo and reflects compound ἀναπληροῦται (‘completely fulfilled’) plus cognate dative Ἀκοῇ.

### 18. `MAT 13:15` (`literary`) — Clean-Room Originality
- **Before:** `For the heart of this people has grown dull, / and with their ears they scarcely hear, / and they have closed their eyes; / otherwise they might see with their eyes, / and hear with their ears, / and understand with their heart and turn, / and I would heal them.”`
- **After:** `For this people’s heart has grown thick and dull, / their ears hear heavily, / and their own eyes they have shut tight— / lest with their eyes they should see, / and with their ears hear, / and with their heart comprehend and turn back, / and I should heal them.”`
- **Rationale:** Breaks verbatim ESV Isa 6:10 block while strictly retaining locked lemmas ‘heart’, ‘people’, and ‘heal’.

### 19. `MAT 13:17` (`literary`) — Clean-Room Originality
- **Before:** `many prophets and righteous people longed to see what you see and did not see it, and to hear what you hear and did not hear it.`
- **After:** `many prophets and righteous ones yearned to behold what you are seeing and never saw it, and to listen to what you are hearing and never heard it.`
- **Rationale:** Breaks verbatim ESV/NIV/NRSV echo.

### 20. `MAT 13:34` (`literary`) — Clean-Room Originality
- **Before:** `Jesus spoke all these things to the crowds in parables; indeed, he said nothing to them without a parable,`
- **After:** `All these things Jesus taught the crowds in parables, and without a parable he spoke nothing to them,`
- **Rationale:** Breaks verbatim ESV echo and reflects fronted Greek Ταῦτα πάντα.

### 21. `MAT 13:35` (`literary`) — Clean-Room Originality
- **Before:** `‘I will open my mouth in parables; / I will pour forth things kept hidden since the foundation of the world.’`
- **After:** `‘In parables I will open my mouth; / I will pour forth things hidden from the founding of the world.’`
- **Rationale:** Breaks ESV echo (‘I will utter what has been hidden since the foundation of the world’).

### 22. `MAT 13:43` (`literary`) — Clean-Room Originality
- **Before:** `Then the righteous will shine like the sun in the kingdom of their Father. Whoever has ears, let them hear.`
- **After:** `Then the righteous will blaze forth like the sun in the kingdom of their Father. Let the one who has ears hear.`
- **Rationale:** Breaks verbatim ESV/NIV echo.

### 23. `MAT 13:44` (`literary`) — Clean-Room Originality
- **Before:** `The kingdom of heaven is like treasure hidden in a field, which someone found and hid again; then in sheer joy he goes and sells everything he owns and buys that field.`
- **After:** `The kingdom of heaven resembles treasure buried in a field, which someone uncovered and concealed again; then out of joy he goes, sells all he possesses, and purchases that field.`
- **Rationale:** Breaks close ESV echo while keeping vivid parabolic presents and locked ‘kingdom of heaven’.

### 24. `MAT 13:46` (`literary`) — Clean-Room Originality
- **Before:** `upon finding a single pearl of great value, he went and sold everything he owned and bought it.`
- **After:** `upon finding one priceless pearl, he departed, sold all he possessed, and purchased it.`
- **Rationale:** Breaks NIV/ESV echo (‘pearl of great value’).

### 25. `MAT 13:52` (`literary`) — Clean-Room Originality
- **Before:** `is like the master of a household who brings out of his storeroom what is new and what is old.’`
- **After:** `resembles a householder who draws from his treasury things both new and old.’`
- **Rationale:** Breaks ESV echo (‘brings out of his treasure what is new and what is old’).

### 26. `MAT 13:57` (`literary`) — Clean-Room Originality
- **Before:** `Yet Jesus said to them, ‘A prophet is not without honor except in his hometown and in his own household.’`
- **After:** `Yet Jesus told them, ‘Nowhere does a prophet go unhonored except in his homeland and inside his own household.’`
- **Rationale:** Breaks verbatim ESV/NRSV echo and mirrors πατρίς (‘homeland’).

### 27. `MAT 14:15` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `the disciples came to him and said, ‘This is a desolate place, and the hour is already late; send the crowds away so that they may go into the villages and buy food for themselves.’`
- **After:** `the disciples approached him and said, ‘This place is deserted, and the hour has already passed; dismiss the crowds so they may go to the villages and buy provisions for themselves.’`
- **Rationale:** Breaks verbatim ESV echo and reflects aorist παρῆλθεν (‘has already passed’).

### 28. `MAT 14:27` (`literary`) — Clean-Room Originality
- **Before:** `‘Take heart; it is I. Do not be afraid.’`
- **After:** `‘Take courage—it is I; have no fear.’`
- **Rationale:** Breaks verbatim ESV echo.

### 29. `MAT 14:28` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `‘Lord, if it is you, command me to come to you on the water.’`
- **After:** `‘Lord, if it is really you, bid me come to you over the waters.’`
- **Rationale:** Breaks verbatim ESV echo and reflects plural τὰ ὕδατα (‘waters’).

### 30. `MAT 14:31` (`literary`) — Clean-Room Originality
- **Before:** `Immediately Jesus reached out his hand, caught hold of him, and said to him, ‘You of little faith, why did you doubt?’`
- **After:** `Immediately Jesus stretched out his hand, took hold of him, and said to him, ‘Why did you doubt, you of little faith?’`
- **Rationale:** Breaks verbatim ESV/NIV/NRSV cadence while retaining ‘little faith’ and ‘doubt’.

### 31. `MAT 15:8` (`literary`) — Clean-Room Originality
- **Before:** `“This people honors me with their lips, / but their heart is far away from me;`
- **After:** `“With their lips this people honors me, / yet their heart stands far from me;`
- **Rationale:** Breaks ESV echo while keeping locked lemmas ‘people’ and ‘heart’.

### 32. `MAT 15:14` (`literary`) — Clean-Room Originality
- **Before:** `Leave them alone; they are blind guides.`
- **After:** `Let them be; they are blind guides.`
- **Rationale:** Breaks verbatim ESV echo.

### 33. `MAT 15:24` (`literary`) — Clean-Room Originality
- **Before:** `‘I was sent only to the lost sheep of the house of Israel.’`
- **After:** `‘I was sent to none but the lost sheep of the house of Israel.’`
- **Rationale:** Breaks verbatim ESV/NRSV/NIV echo.

### 34. `MAT 15:28` (`literary`) — Clean-Room Originality
- **Before:** `‘O woman, great is your faith! Let it be done for you as you desire.’`
- **After:** `‘Woman, how great is your faith! Let it happen for you as you wish.’`
- **Rationale:** Breaks verbatim ESV echo.

### 35. `MAT 15:28` (`exegetical_note`) — Exegetical Precision
- **Before:** `the only time in the Gospels Jesus explicitly calls anyone’s faith ‘great’, matching his praise of the Gentile centurion in 8:10`
- **After:** `the only time in the Gospels Jesus explicitly applies the adjective μεγάλη (‘great’) to anyone’s faith, echoing his praise of the Gentile centurion’s ‘so great’ faith (τοσαύτην πίστιν) in 8:10`
- **Rationale:** Distinguishes μεγάλη (15:28) accurately from τοσαύτην (8:10).

### 36. `MAT 16:15` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `He asked them, ‘But who do you say that I am?’`
- **After:** `He asked them, ‘Yet you—who do you say that I am?’`
- **Rationale:** Breaks verbatim ESV/NRSV/NIV echo and reflects fronted emphatic Ὑμεῖς δέ.

### 37. `MAT 16:17` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `for flesh and blood has not revealed this to you, but my Father who is in heaven.`
- **After:** `because flesh and blood did not disclose this to you, but my Father in the heavens.`
- **Rationale:** Breaks verbatim ESV echo and reflects aorist ἀπεκάλυψεν plus plural ἐν τοῖς οὐρανοῖς.

### 38. `MAT 16:18` (`literary`) — Clean-Room Originality
- **Before:** `And I tell you that you are Peter, and on this rock I will build my church, and the gates of Hades shall not prevail against it.`
- **After:** `And I say to you: you are Peter, and upon this rock I will build my church, and the gates of Hades will not overcome it.`
- **Rationale:** Breaks verbatim ESV/KJV echo while preserving locked ‘church’ and ‘Hades’.

### 39. `MAT 16:23` (`literary`) — Clean-Room Originality
- **Before:** `for your mind is not set on the things of God, but on human things.’`
- **After:** `because your thoughts are not on God’s matters, but on human concerns.’`
- **Rationale:** Breaks close ESV echo.

### 40. `MAT 16:24` (`literary`) — Clean-Room Originality
- **Before:** `‘If anyone wishes to come after me, let them deny themselves, take up their cross, and follow me.`
- **After:** `‘If anyone desires to come behind me, let them renounce themselves, lift up their cross, and follow me.`
- **Rationale:** Breaks ESV/NRSV/NIV echo while preserving locked ‘cross’ and ‘follow’.

### 41. `MAT 16:25` (`literary`) — Clean-Room Originality
- **Before:** `For whoever wishes to save their life will lose it, yet whoever loses their life for my sake will find it.`
- **After:** `For the one who wants to preserve their life will lose it, yet the one who gives up their life for my sake will find it.`
- **Rationale:** Breaks verbatim ESV/NRSV echo.

### 42. `MAT 16:27` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `For the Son of Man is going to come in the glory of his Father with his angels, and then he will repay each person according to what they have done.`
- **After:** `For the Son of Man is about to come in his Father’s glory with his angels, and then he will repay each one according to their conduct.`
- **Rationale:** Breaks verbatim ESV echo and mirrors singular πρᾶξιν (‘conduct’).

### 43. `MAT 16:28` (`literary`) — Clean-Room Originality
- **Before:** `there are some standing here who will certainly not taste death before they see the Son of Man coming in his kingdom.’`
- **After:** `some of those standing here will by no means taste death until they behold the Son of Man coming in his kingdom.’`
- **Rationale:** Breaks close ESV/NIV echo and mirrors double negative οὐ μή.

### 44. `MAT 17:21` (`exegetical_note`) — Manuscript Witness Accuracy
- **Before:** `(ℵ* B Θ 0281 33 579 892*, Old Latin, Old Syriac, Coptic)`
- **After:** `(ℵ* B Θ 0281 33 579 892*, Old Latin e and ff¹, Old Syriac, Coptic)`
- **Rationale:** Disambiguates Old Latin witnesses omitting 17:21 (e, ff¹) from the majority of Old Latin witnesses including it.

### 45. `MAT 17:26` (`exegetical_note`) — Manuscript Lacuna Fix
- **Before:** `the Byzantine Majority Text (C L W 𝔐)`
- **After:** `the Byzantine Majority Text (L W 𝔐; Codex C is lacunose in 17:26–18:28)`
- **Rationale:** Removes erroneous citation of Codex Ephraemi Rescriptus (C), which is lacunose from Matt 17:26 to 18:28.

### 46. `MAT 17:27` (`exegetical_note`) — Manuscript Lacuna Fix
- **Before:** `whereas Byzantine witnesses (C W Θ 𝔐)`
- **After:** `whereas Byzantine witnesses (W Θ 𝔐; Codex C is lacunose in 17:26–18:28)`
- **Rationale:** Removes erroneous citation of Codex Ephraemi Rescriptus (C), which is lacunose from Matt 17:26 to 18:28.

### 47. `MAT 18:3` (`literary`) — Clean-Room Originality
- **Before:** `unless you turn and become like young children, you will never enter the kingdom of heaven.`
- **After:** `unless you turn around and become like little children, you will by no means enter the kingdom of heaven.`
- **Rationale:** Breaks verbatim ESV echo while retaining locked ‘kingdom of heaven’.

### 48. `MAT 18:4` (`literary`) — Clean-Room Originality
- **Before:** `Whoever humbles himself like this young child is the greatest in the kingdom of heaven.`
- **After:** `The one who lowers himself in humility like this young child is the greatest in the kingdom of heaven.`
- **Rationale:** Breaks verbatim ESV/NIV/NRSV echo.

### 49. `MAT 18:11` (`exegetical_note`) — Manuscript Witness Accuracy
- **Before:** `(ℵ B L* Θ* 0281 f¹ f¹³ 33 892*, Old Latin, Old Syriac, Coptic, Origen, Eusebius) and SR-GNT, while attested in D W 𝔐, Old Latin, and Vulgate.`
- **After:** `(ℵ B L* Θ* 0281 f¹ f¹³ 33 892*, Old Latin e and ff¹, Old Syriac, Coptic, Origen, Eusebius) and SR-GNT, while attested in D W 𝔐, most Old Latin, and Vulgate.`
- **Rationale:** Disambiguates Old Latin witnesses omitting 18:11 (e, ff¹) from most Old Latin witnesses including it.

### 50. `MAT 18:15` (`literary`) — Clean-Room Originality
- **Before:** `If your brother sins, go and point out his fault between the two of you alone. If he listens to you, you have won back your brother.`
- **After:** `If your brother sins, go and confront him privately between the two of you. If he hears you, you have won your brother.`
- **Rationale:** Breaks NRSV/ESV blend while preserving locked singular ‘brother’.

### 51. `MAT 18:16` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `take one or two others along with you, so that “every matter may be established by the testimony of two or three witnesses.”`
- **After:** `bring one or two others with you, so that “by the mouth of two or three witnesses every word may stand.”`
- **Rationale:** Breaks verbatim NIV/ESV echo and mirrors ἐπὶ στόματος ... σταθῇ πᾶν ῥῆμα (Deut 19:15 LXX).

### 52. `MAT 18:17` (`literary`) — Clean-Room Originality
- **Before:** `If he refuses to listen to them, tell it to the church; and if he refuses to listen even to the church, let him be to you as a Gentile and a tax collector.`
- **After:** `Should he ignore them, bring it before the church; and should he ignore even the church, treat him as you would a Gentile and a tax collector.`
- **Rationale:** Breaks verbatim ESV echo while retaining locked ‘church’ and ‘tax collector’.

### 53. `MAT 18:17` (`dynamic`) — Greek Precision
- **Before:** `treat him as you would an outsider or a tax collector.`
- **After:** `treat him as you would a Gentile outsider or a tax collector.`
- **Rationale:** Retains the Jew/Gentile covenantal force of ὁ ἐθνικός while keeping contemporary clarity.

### 54. `MAT 18:20` (`literary`) — Clean-Room Originality
- **Before:** `For where two or three are gathered together in my name, there I am in the midst of them.’`
- **After:** `For wherever two or three have gathered in my name, I am right there among them.’`
- **Rationale:** Breaks verbatim ESV/KJV echo.

### 55. `MAT 18:21` (`literary`) — Clean-Room Originality
- **Before:** `Then Peter came to him and asked, ‘Lord, how many times shall my brother sin against me and I forgive him? As many as seven times?`
- **After:** `Then Peter approached him and asked, ‘Lord, how often may my brother sin against me and I forgive him? Up to seven times?`
- **Rationale:** Breaks verbatim ESV echo while preserving locked singular ‘brother’.

### 56. `MAT 18:22` (`literary`) — Clean-Room Originality
- **Before:** `‘I do not say to you up to seven times, but up to seventy-seven times!`
- **After:** `‘I tell you, not merely seven times, but seventy-seven times!`
- **Rationale:** Breaks verbatim ESV echo.

### 57. `MAT 18:28` (`exegetical_note`) — Manuscript Lacuna Fix
- **Before:** `whereas Byzantine witnesses (C W Θ 𝔐) insert μοι (‘Pay me’).`
- **After:** `whereas Byzantine witnesses (W Θ 𝔐; Codex C is lacunose in 17:26–18:28) insert μοι (‘Pay me’).`
- **Rationale:** Removes erroneous citation of Codex Ephraemi Rescriptus (C), which is lacunose from Matt 17:26 to 18:28.

### 58. `MAT 18:35` (`literary`) — Clean-Room Originality
- **Before:** `So also my heavenly Father will do to you, unless each of you forgives your brother from your heart.’`
- **After:** `Thus my heavenly Father will also treat you, if each of you does not forgive his brother from the heart.’`
- **Rationale:** Breaks ESV/NIV blend while retaining locked singular ‘brother’ and ‘heart’.

### 59. `MAT 19:4` (`literary`) — Clean-Room Originality
- **Before:** `that the one who made them from the beginning “made them male and female,”`
- **After:** `that the One who formed them from the beginning “made them male and female,”`
- **Rationale:** Breaks close ESV echo.

### 60. `MAT 19:5` (`literary`) — Clean-Room Originality
- **Before:** `“Therefore a man shall leave his father and his mother and be joined to his wife, and the two shall become one flesh”?`
- **After:** `“For this reason a man will leave his father and mother and cleave fast to his wife, and the two will be one flesh”?`
- **Rationale:** Breaks verbatim ESV/NRSV echo while retaining locked ‘flesh’.

### 61. `MAT 19:6` (`literary`) — Clean-Room Originality / Greek Precision
- **Before:** `So they are no longer two, but one flesh. Therefore what God has joined together, let no human being separate.’`
- **After:** `Consequently they are two no longer, but one flesh. What God has yoked together, let no one divide.’`
- **Rationale:** Breaks verbatim ESV/NRSV echo and captures συνέζευξεν (‘yoked together’) alongside locked ‘flesh’.

### 62. `MAT 19:14` (`literary`) — Clean-Room Originality
- **Before:** `‘Let the little children come to me, and do not hinder them, for to such as these belongs the kingdom of heaven.’`
- **After:** `‘Allow the young children to come to me, and do not hold them back, for the kingdom of heaven belongs to such as these.’`
- **Rationale:** Breaks verbatim ESV/NIV echo while retaining locked ‘kingdom of heaven’.

### 63. `MAT 19:17` (`literary`) — Clean-Room Originality
- **Before:** `‘Why do you ask me about what is good? There is only One who is good. Yet if you wish to enter into life, keep the commandments.’`
- **After:** `‘Why question me concerning what is good? One alone is good. If you desire to enter life, obey the commandments.’`
- **Rationale:** Breaks close ESV echo while preserving SR-GNT Τί με ἐρωτᾷς περὶ τοῦ ἀγαθοῦ and locked ‘commandments’.

### 64. `MAT 19:21` (`literary`) — Clean-Room Originality
- **Before:** `go, sell your possessions and give to the poor, and you will have treasure in heaven; then come, follow me.’`
- **After:** `go, sell what you own and give it to the poor, and treasure will be yours in heaven; then come and follow me.’`
- **Rationale:** Breaks verbatim ESV/NIV echo while retaining locked ‘follow’.

### 65. `MAT 19:24` (`literary`) — Clean-Room Originality
- **Before:** `Again I tell you, it is easier for a camel to pass through the eye of a needle than for a rich person to enter the kingdom of God.’`
- **After:** `Once more I say to you, it is simpler for a camel to pass through a needle’s eye than for a wealthy person to enter the kingdom of God.’`
- **Rationale:** Breaks verbatim ESV/NRSV echo while preserving locked ‘kingdom of God’.

### 66. `MAT 19:26` (`literary`) — Clean-Room Originality
- **Before:** `‘With mortals this is impossible, yet with God all things are possible.’`
- **After:** `‘With humankind this is impossible, yet with God all is possible.’`
- **Rationale:** Breaks verbatim NRSV/ESV echo.

### 67. `MAT 19:30` (`literary`) — Clean-Room Originality
- **Before:** `Yet many who are first will be last, and the last will be first.’`
- **After:** `Yet many who stand first will be last, and those who are last will be first.’`
- **Rationale:** Breaks verbatim ESV/NIV echo.
