# Acts 8–14 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/ACT/ch_08.json` through `ch_14.json` (`266` verses across 7 chapters; `7` poetry verses; `1` omitted-in-both text-critical verse: `8:37`).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_08.json`–`ch_14.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `48b5fc4e18d5e602e7ba918cf04eecf4e178747f4ecdfdc350602f42d747bb5f` |
| **After** | `48b5fc4e18d5e602e7ba918cf04eecf4e178747f4ecdfdc350602f42d747bb5f` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta (vs. Before) | Delta (vs. OLV) | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ACT 8** | 40 | 893 | 917 | **758** | −159 (−17.3%) | −135 (−15.1%) | 2 → **0** | 3 → **0** | 1 → **0** |
| **ACT 9** | 43 | 993 | 1,108 | **862** | −246 (−22.2%) | −131 (−13.2%) | 1 → **0** | 6 → **0** | 4 → **0** |
| **ACT 10** | 48 | 1,072 | 1,156 | **903** | −253 (−21.9%) | −169 (−15.8%) | 2 → **0** | 8 → **0** | 2 → **0** |
| **ACT 11** | 30 | 651 | 702 | **562** | −140 (−19.9%) | −89 (−13.7%) | 0 → **0** | 4 → **0** | 2 → **0** |
| **ACT 12** | 25 | 654 | 682 | **541** | −141 (−20.7%) | −113 (−17.3%) | 0 → **0** | 4 → **0** | 2 → **0** |
| **ACT 13** | 52 | 1,215 | 1,292 | **1,017** | −275 (−21.3%) | −198 (−16.3%) | 3 → **0** | 14 → **0** | 8 → **0** |
| **ACT 14** | 28 | 612 | 666 | **519** | −147 (−22.1%) | −93 (−15.2%) | 3 → **0** | 2 → **0** | 3 → **0** |
| **TOTAL** | **266** | **6,090** | **6,523** | **5,162** | **−1,361 (−20.9%)** | **−928 (−15.2%)** | **11 → 0** | **41 → 0** | **22 → 0** |

- **ODV vs. OLV shift:** From **+433 words bloated** above OLV to **−928 words tighter** than OLV.
- **Word-to-Greek ratio range (265 non-omitted verses):** `0.65` (`11:22`) to `2.33` (`14:7`) — strictly inside `[0.65, 2.85]` with zero warnings.

---

## 3. Notable Before / After Samples

- **Acts 8:1 (Trimming padding & removing em-dash):**
  - *Before:* Saul completely approved of Stephen’s execution. That very day a wave of violent persecution erupted against the church in Jerusalem, scattering the believers throughout the regions of Judea and Samaria—only the apostles remained in the city.
  - *After:* Saul fully approved of Stephen’s execution. That very day severe persecution broke out against the church in Jerusalem, scattering everyone except the apostles across Judea and Samaria.
- **Acts 8:21–22 (Restoring locked `repent`, natural dialogue contractions, removing `;`):**
  - *Before (8:22):* Turn away from this wicked scheme right now and plead with the Lord; perhaps he will forgive you for having such a thought in your heart.
  - *After (8:22):* So repent of this wickedness and pray to the Lord. Maybe he’ll forgive you for having such a thought.
- **Acts 8:36 (Dialogue contractions & crisp pacing):**
  - *Before:* As they continued down the road, they came to a body of water, and the official said, ‘Look! There is water right here. Is there anything keeping me from being baptized?’
  - *After:* As they traveled down the road, they came to some water. ‘Look, there’s water!’ the official said. ‘What’s stopping me from being baptized?’
- **Acts 9:27 (Splitting long sentence & tightening narrative prose):**
  - *Before:* Then Barnabas stepped in, took Saul under his wing, and brought him to the apostles. He told them how Saul had seen the Lord on the road, how the Lord had spoken to him, and how fearlessly Saul had preached in Jesus’s name in Damascus.
  - *After:* Then Barnabas took him to the apostles. He told them how Saul had seen the Lord on the road and spoken with him, and how fearlessly he had proclaimed Jesus’s name in Damascus.
- **Acts 10:22 (Splitting 36-word speech sentence & removing em-dash):**
  - *Before:* They replied, ‘We were sent by Cornelius, a Roman centurion—a righteous, God-fearing man who is highly respected by the entire Jewish nation. A holy angel instructed him to invite you to his home so he could listen to the message you have to share.’
  - *After:* They replied, ‘Cornelius the centurion is a righteous, God-fearing man respected by all the Jewish people. A holy angel instructed him to invite you to his home and hear what you have to say.’
- **Acts 11:1 & 11:3 (Glossary lock `Gentiles` & correcting Greek 3rd-person `Εἰσῆλθεν`):**
  - *Before (11:1):* Soon the apostles and the brothers and sisters across Judea heard that non-Jews as well had embraced God’s message.
  - *After (11:1):* The apostles and the brothers and sisters across Judea heard that the Gentiles had also accepted God’s message.
  - *Before (11:3):* objecting, ‘He actually went into the home of uncircumcised men and shared meals with them!’
  - *After (11:3):* ‘He went into uncircumcised men’s homes and ate with them!’ they said.
- **Acts 13:22 (Reverent uncontracted OT quotation & crisp phrasing):**
  - *Before:* After removing Saul, God raised up David to be their king, giving this testimony about him: “I have found David son of Jesse to be a man after my own heart; he will carry out everything I desire.”
  - *After:* After removing him, God raised up David as king. He testified about him, “I have found David son of Jesse, a man after my own heart. He will do everything I desire.”
- **Acts 13:33 (Removing semicolon inside poetry, preserving exact line count):**
  - *Before:* that God has completely fulfilled that promise for our children by raising Jesus up, just as it is written in the second psalm:\n“You are my Son;\ntoday I have become your Father.”
  - *After:* God has fully kept this for our children by raising Jesus up, as the second psalm says:\n“You are my Son.\nToday I have become your Father.”

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("ACT", ch, src, tr)` plus structural, typographical, and glossary checks across all 7 chapters:

```text
ACT 08: olv= 893 odv= 917-> 758 (vsB=-159, vsOLV=-135) ;=0 —=0 >=32w=0 poetry=2/2 ratio=0.73(20)-1.75(4) ascii=0 brk=0 md=0 nfc=0 audit=0e/0w
ACT 09: olv= 993 odv=1108-> 862 (vsB=-246, vsOLV=-131) ;=0 —=0 >=32w=0 poetry=0/0 ratio=0.76(3)-1.57(12) ascii=0 brk=0 md=0 nfc=0 audit=0e/0w
ACT 10: olv=1072 odv=1156-> 903 (vsB=-253, vsOLV=-169) ;=0 —=0 >=32w=0 poetry=0/0 ratio=0.71(12)-1.82(29) ascii=0 brk=0 md=0 nfc=0 audit=0e/0w
ACT 11: olv= 651 odv= 702-> 562 (vsB=-140, vsOLV= -89) ;=0 —=0 >=32w=0 poetry=0/0 ratio=0.65(22)-1.71(4) ascii=0 brk=0 md=0 nfc=0 audit=0e/0w
ACT 12: olv= 654 odv= 682-> 541 (vsB=-141, vsOLV=-113) ;=0 —=0 >=32w=0 poetry=0/0 ratio=0.71(5)-1.57(2) ascii=0 brk=0 md=0 nfc=0 audit=0e/0w
ACT 13: olv=1215 odv=1292->1017 (vsB=-275, vsOLV=-198) ;=0 —=0 >=32w=0 poetry=5/5 ratio=0.77(1)-1.56(28) ascii=0 brk=0 md=0 nfc=0 audit=0e/0w
ACT 14: olv= 612 odv= 666-> 519 (vsB=-147, vsOLV= -93) ;=0 —=0 >=32w=0 poetry=0/0 ratio=0.71(5)-2.33(7) ascii=0 brk=0 md=0 nfc=0 audit=0e/0w

TOTAL OLV: 6090
TOTAL ODV BEFORE: 6523
TOTAL ODV AFTER : 5162
DELTA VS BEFORE : -1361 (-20.9%)
DELTA VS OLV    : -928 (-15.2%)
SEMICOLONS      : 0
EM-DASHES       : 0
>=32w SENTENCES : 0
RATIO MIN-MAX   : 0.65 (11:22) to 2.33 (14:7)
COMBINED SHA256 : 48b5fc4e18d5e602e7ba918cf04eecf4e178747f4ecdfdc350602f42d747bb5f
SHA256 IDENTICAL: True
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 7 chapters.
- **Poetry line counts (`\n`):** 7/7 `is_poetry: true` verses (`8:32–33`, `13:33–35, 41, 47`) match `literary` line count exactly.
- **Double-bracket text-critical preservation:** `8:37` retains `[[...]]` cleanly (`[[Verse omitted in the earliest Greek manuscripts and the Byzantine Majority Text. See note.]]`).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks:** All 35/35 spot-checked `SYNOPTIC_ACTS_glossary.json` locks (`kingdom of God`, `Son of God`, `the Way`, `Messiah`, `Impure spirits`, `repent`, `devil`, `brothers and sisters`, `Gentiles`, `high priest`, `leading priests`, `elders`, `Savior`, `salvation`, `the Law`, `Sabbath`, `eyewitnesses`, etc.) verified 100% intact.
- **Dialogue contractions:** Natural curly-apostrophe (`’`) contractions applied consistently inside spoken prose dialogue; zero contractions in narrative prose; reverent uncontracted cadence preserved in poetry and OT quotations.

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **ACT 8:37** | `[[Verse omitted in the earliest Greek manuscripts and the Byzantine Majority Text. See note.]]` | *(omitted in 𝔓⁴⁵ 𝔓⁷⁴ ℵ A B C Ψ 𝔐)* | Western/TR baptismal confession (‘If you believe with all your heart, you may... I believe that Jesus Christ is the Son of God.’) | Absent from both the earliest Alexandrian witnesses and the Byzantine Majority Text; retained inside `[[...]]` as an editorial omission notice. |
| **ACT 10:36** | ‘This is the message God sent to Israel, announcing the good news of peace through Jesus Christ, who is Lord of all.’ | `Τὸν λόγον ἀπέστειλεν τοῖς υἱοῖς Ἰσραὴλ... οὗτός ἐστιν πάντων Κύριος.` | ‘You know the message...’ (supplying Byzantine relative pronoun `ὃν`) | SR-GNT (ℵ A B) omits `ὃν`, leaving `Τὸν λόγον` in rugged oral apposition to `τὸ γενόμενον ῥῆμα` in v. 37; ODV keeps the crisp declarative line. |
| **ACT 11:20** | ‘...spoke to the Greek-speaking Gentiles too...’ | `ἐλάλουν καὶ πρὸς τοὺς Ἑλληνιστάς` | ‘...spoke to the Greeks [ethnic Gentiles] too...’ (reading `Ἕλληνας`) | Classic textual crux: SR-GNT follows B D² E H L P 𝔐 (`Ἑλληνιστάς`, contextualized against v. 19’s ‘only to Jews’); 𝔓⁷⁴ ℵ² A D* read `Ἕλληνας`. |
| **ACT 12:25** | ‘When Barnabas and Saul finished their relief mission to Jerusalem, they returned to Antioch...’ | `ὑπέστρεψαν εἰς Ἰερουσαλήμ, πληρώσαντες τὴν διακονίαν` | ‘...returned from Jerusalem [out of Jerusalem]...’ (reading `ἐξ` / `ἀπὸ Ἰερουσαλήμ`) | SR-GNT and 𝔐 retain the harder reading `εἰς Ἰερουσαλήμ` (ℵ B), best construed by hyperbaton with `τὴν διακονίαν` (‘service to Jerusalem’); 𝔓⁷⁴ A 33 / D E smooth to `ἐξ` / `ἀπό`. |
| **ACT 13:18** | ‘For about forty years he put up with them in the wilderness.’ | `ὡς τεσσερακονταετῆ χρόνον ἐτροποφόρησεν αὐτοὺς` | ‘...he carried/nursed them like a parent in the wilderness.’ (reading `ἐτροφοφόρησεν`) | Famous single-letter crux echoing Deut 1:31 LXX: SR-GNT/𝔐 follow 𝔓⁷⁴ ℵ B D (`ἐτροποφόρησεν`, ‘bore with their conduct’); A C* E 33 read `ἐτροφοφόρησεν` (‘carried/nursed’). |
| **ACT 13:20** | ‘All this took about four hundred and fifty years. Afterward he gave them judges until Samuel the prophet.’ | `ὡς ἔτεσι τετρακοσίοις καὶ πεντήκοντα. Καὶ μετὰ ταῦτα, ἔδωκεν κριτὰς` | ‘Afterward, for about four hundred and fifty years, he gave them judges...’ (Byzantine word order) | SR-GNT (𝔓⁷⁴ ℵ A B C) places the 450 years before `Καὶ μετὰ ταῦτα` (summing patriarchs/Egypt + wilderness + conquest); Byzantine 𝔐 (with D²) shifts it to modify the Judges era. |
| **ACT 13:33** | ‘...as the second psalm says: “You are my Son. Today I have become your Father.”’ | `ἐν τῷ ψαλμῷ γέγραπται τῷ δευτέρῳ... γεγέννηκά σε.` | ‘...as the first psalm says... “today I have begotten you.”’ | Western D/Old Latin read `τῷ πρώτῳ` (counting Pss 1–2 as one psalm); ODV also uses dynamic ‘become your Father’ for `γεγέννηκά σε` alongside OLV’s literal ‘begotten you’. |
| **ACT 13:48** | ‘Everyone appointed to eternal life believed.’ | `καὶ ἐπίστευσαν ὅσοι ἦσαν τεταγμένοι εἰς ζωὴν αἰώνιον.` | ‘...everyone who had aligned themselves with / was disposed toward eternal life believed.’ | Periphrastic pluperfect passive `ἦσαν τεταγμένοι` favors divine appointment matching Luke’s theology of God’s plan (`βουλή`), though some weigh a middle/stative nuance (‘disposed toward’). |
