# Romans 9–16 (`ODV` / `dynamic`) Prose Polish Audit Report

**Batch:** `NT_B15`  
**Scope:** `json/nt/ROM/ch_09.json` through `ch_16.json` (`211` verses across 8 chapters; `7` poetry verses; `4` Byzantine-only `[[...]]` verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_09.json`–`ch_16.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `310824ae998c300d1d1a281ce92eaf4703b2408ad3ce59f603269e99679be9ab` |
| **After** | `310824ae998c300d1d1a281ce92eaf4703b2408ad3ce59f603269e99679be9ab` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents | Ratio Min–Max |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ROM 9** | 33 | 720 | 793 | **636** | −157 (−19.8%) | −84 | 2 → **0** | 12 → **0** | 2 → **0** | 0.73–1.89 |
| **ROM 10** | 21 | 468 | 509 | **415** | −94 (−18.5%) | −53 | 2 → **0** | 7 → **0** | 0 → **0** | 0.94–1.89 |
| **ROM 11** | 36 | 836 | 902 | **698** | −204 (−22.6%) | −138 | 4 → **0** | 18 → **0** | 7 → **0** | 0.78–1.86 |
| **ROM 12** | 21 | 424 | 486 | **361** | −125 (−25.7%) | −63 | 15 → **0** | 8 → **0** | 4 → **0** | 0.73–1.78 |
| **ROM 13** | 14 | 378 | 407 | **310** | −97 (−23.8%) | −68 | 2 → **0** | 6 → **0** | 3 → **0** | 0.96–1.43 |
| **ROM 14** | 26 | 653 | 704 | **529** | −175 (−24.9%) | −124 | 3 → **0** | 8 → **0** | 5 → **0** | 0.86–1.67 |
| **ROM 15** | 33 | 763 | 821 | **643** | −178 (−21.7%) | −120 | 2 → **0** | 3 → **0** | 2 → **0** | 0.89–1.64 |
| **ROM 16** | 27 | 536 | 597 | **474** | −123 (−20.6%) | −62 | 1 → **0** | 7 → **0** | 2 → **0** | 0.81–1.50 |
| **TOTAL** | **211** | **4,778** | **5,219** | **4,066** | **−1,153 (−22.1%)** | **−712** | **31 → 0** | **69 → 0** | **25 → 0** | **0.73–1.89** |

- **ODV vs. OLV shift:** From **+441 words bloated** above OLV to **−712 words tighter** than OLV.
- **Word-to-Greek ratio range (all 211 verses):** `0.73` (`9:2`) to `1.89` (`9:33`) — well inside `[0.65, 2.85]`.
- **Poetry line breaks restored:** All `7` `is_poetry: true` verses (`11:33–36` and `16:25–27`), which had previously lost their `\n` breaks in `ODV`, now match `literary` line counts identically.

---

## 3. Notable Before / After Samples

- **Rom 9:1–2 (Tightening oath & removing em-dash):**
  - *Before:* United with Christ, I tell you the honest truth—I am not lying, and my conscience confirms this together with the Holy Spirit: / my heart is weighed down with deep sorrow and an ache that never lets up.
  - *After:* In Christ I’m telling the truth. I’m not lying, and my conscience confirms it in the Holy Spirit: / my heart carries deep sorrow and constant pain.
- **Rom 9:13 (Preserving Greek lexical precision):**
  - *Before:* Just as Scripture declares: ‘I loved Jacob, and I rejected Esau.’
  - *After:* As Scripture says, ‘Jacob I loved, and Esau I hated.’
- **Rom 9:22–24 (Splitting long sentence while preserving passive/active asymmetry):**
  - *Before (9:22–23):* Think about it: what if God, though ready to display his wrath and demonstrate his power, patiently put up with vessels of wrath that were ripe for ruin, / and did so to reveal the overflowing wealth of his glory toward vessels of mercy—those whom he prepared ahead of time to share in glory—
  - *After (9:22–23):* What if God, wanting to show his wrath and reveal his power, endured with great patience vessels of wrath fitted for destruction? / What if he did it to reveal the riches of his glory to vessels of mercy, whom he prepared beforehand for glory?
- **Rom 11:33–36 (Restoring exact poetic lineation & dignified uncontracted hymn):**
  - *After (11:33):* `Oh, how deep are the riches\nof God’s wisdom and knowledge!\nHow unsearchable are his judgments,\nand how untraceable his paths!`
  - *After (11:36):* `From him and through him and for him\nare all things.\nTo him be the glory forever!\nAmen.`
- **Rom 12:7–12 (Eliminating semicolon chains into crisp imperatives):**
  - *Before (12:8):* if it is encouraging others, give yourself to encouragement; if you share resources, give with openhanded generosity; if you lead, lead with wholehearted diligence; if you show mercy, do so with radiant cheerfulness.
  - *After (12:8):* If it’s encouraging, encourage. If you share resources, give generously. If you lead, do it diligently. If you show mercy, do it cheerfully.
- **Rom 14:17 (Crisp kingdom triad with glossary fidelity):**
  - *Before:* After all, God’s kingdom does not consist in food and drink, but in uprightness, wholeness of peace, and joy produced by the Holy Spirit.
  - *After:* God’s kingdom isn’t about food and drink. It’s about right standing with God, peace, and joy in the Holy Spirit.
- **Rom 16:25–27 (Restoring closing doxology poetic lineation & matching 14:24–26):**
  - *After (16:25):* `Now to God, who can make you stand firm\nby my good news and the message of Jesus Christ,\nby the unveiling of the mystery\nkept silent for ages past,`
  - *After (16:26):* `yet now brought to light\nand made known through the prophetic Scriptures,\nby the eternal God’s command,\nto bring all nations to the obedience of faith,`
  - *After (16:27):* `to the only wise God,\nthrough Jesus Christ,\nbe glory forever! Amen.`

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **Rom 9:5** | `the Messiah, who is God over all, praised forever. Amen.` | ὁ Χριστὸς τὸ κατὰ σάρκα, ὁ ὢν ἐπὶ πάντων Θεὸς εὐλογητὸς εἰς τοὺς αἰῶνας. Ἀμήν. | `the Messiah according to the flesh. May God, who is over all, be blessed forever. Amen.` | Famous unpunctuated uncial crux. ODV retains the Christological predicate (`ὁ ὢν` resuming `ὁ Χριστός`, post-posed `εὐλογητός` matching Rom 1:25; 2 Cor 11:31). An independent doxology to God the Father is also grammatically possible. |
| **Rom 9:13** | `‘Jacob I loved, and Esau I hated.’` | Τὸν Ἰακὼβ ἠγάπησα, τὸν δὲ Ἠσαῦ ἐμίσησα. | `‘Jacob I loved, and Esau I rejected / passed over.’` | Citing Mal 1:2–3 LXX, Semitic `love/hate` idiom (`אָהַב / שָׂנֵא`) expresses elective covenant preference between nations rather than personal animosity. ODV retains lexical `hated` to avoid softening the Greek. |
| **Rom 9:22** | `vessels of wrath fitted for destruction` | σκεύη ὀργῆς κατηρτισμένα εἰς ἀπώλειαν | `vessels of wrath ripe for ruin` or `made ready for destruction` | Crucial voice asymmetry with v. 23: perfect middle/passive participle `κατηρτισμένα` leaves the agent unnamed, whereas active `προητοίμασεν` in v. 23 makes God the explicit subject. |
| **Rom 10:4** | `Christ is the goal of the Law` | Τέλος γὰρ νόμου Χριστός | `Christ is the end / termination of the Law` | `τέλος` spans both teleological culmination/goal (cf. Rom 3:21; 9:31) and temporal closure/end. ODV foregrounds `goal` while remaining compatible with fulfillment. |
| **Rom 11:26** | `And in this way all Israel will be saved` | καὶ οὕτως πᾶς Ἰσραὴλ σωθήσεται | `And then all Israel will be saved` / referent: (a) corporate ethnic Israel, (b) total elect of Israel across history, or (c) Jew-and-Gentile people of God | `οὕτως` is primarily modal (`in this way`), summarizing vv. 11–25. Majority scholarship takes `πᾶς Ἰσραήλ` to mean corporate ethnic Israel corresponding to v. 25, though the other two readings remain discussed. |
| **Rom 12:1** | `That’s true, thoughtful worship.` | τὴν λογικὴν λατρείαν ὑμῶν | `your rational / reasonable / spiritual worship` | `λογικήν` (`in accordance with reason/mind`, contrasting unthinking ritual; cf. 1 Pet 2:2) anticipates `renewal of the mind` in v. 2. |
| **Rom 14:24–26** | `[[Now to God, who can make you stand firm ... be glory forever. Amen.]]` | (Byzantine floating doxology; identical content to 16:25–27) | Placed at `16:25–27` (SR-GNT, `𝔓⁶¹vid, ℵ, B, C, D`) or after `15:33` (`𝔓⁴⁶`), or both (`A, P, 5, 33`) | Preserved here in `[[...]]` from the Byzantine Majority Text (`L, Ψ, 𝔐`) for full manuscript transparency; harmonized with `16:25–27`. |
| **Rom 16:1** | `a deacon of the church in Cenchreae` | οὖσαν καὶ διάκονον τῆς ἐκκλησίας τῆς ἐν Κεγχρεαῖς | `a servant / minister of the church in Cenchreae` | Common-gender `διάκονος` paired with feminine `οὖσαν` and tied to a named local congregation. ODV renders `deacon` to reflect its institutional link (cf. Phil 1:1; 1 Tim 3:8, 11); `servant` remains a valid broader sense. |
| **Rom 16:7** | `Andronicus and Junia ... prominent among the apostles` | Ἀνδρόνικον καὶ Ἰουνίαν ... ἐπίσημοι ἐν τοῖς ἀποστόλοις | `well known to / esteemed by the apostles` (and debated masc. `Junias`) | Early commentators unanimously read feminine `Junia` (`Ἰουνίαν`; masc. `Junias` is unattested in surviving inscriptions/papyri) and the inclusive sense (`outstanding among the apostles`). Modern grammars also debate the exclusive sense (`well known to the apostles`). |
| **Rom 16:24** | `[[May the grace of our Lord Jesus Christ be with you all. Amen.]]` | Ἡ χάρις τοῦ κυρίου ἡμῶν Ἰησοῦ χριστοῦ μετὰ πάντων ὑμῶν. Ἀμήν. | Omitted (as in `𝔓⁴⁶, 𝔓⁶¹, ℵ, A, B, C` and SR-GNT) | Secondary Byzantine/Western repetition of the grace blessing in 16:20b, likely added after relocating the doxology (vv. 25–27) to 14:24–26. Preserved in `[[...]]`. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("ROM", ch, src, tr)` plus structural, typographical, and deep QA checks across all 8 chapters:

```text
SHA256 BEFORE: 310824ae998c300d1d1a281ce92eaf4703b2408ad3ce59f603269e99679be9ab
SHA256 AFTER : 310824ae998c300d1d1a281ce92eaf4703b2408ad3ce59f603269e99679be9ab
SHA256 MATCH : True

Ch | Vrs | OLV_w | ODV_bef | ODV_aft | Delta | vsOLV | ; bef->aft | — bef->aft | >=32w | Ratio min–max | Err | Warn
09 |  33 |   720 |     793 |     636 |  -157 |   -84 |  2 ->  0  | 12 ->  0  | 2->0 | 0.73–1.89     |   0 |    0
10 |  21 |   468 |     509 |     415 |   -94 |   -53 |  2 ->  0  |  7 ->  0  | 0->0 | 0.94–1.89     |   0 |    0
11 |  36 |   836 |     902 |     698 |  -204 |  -138 |  4 ->  0  | 18 ->  0  | 7->0 | 0.78–1.86     |   0 |    0
12 |  21 |   424 |     486 |     361 |  -125 |   -63 | 15 ->  0  |  8 ->  0  | 4->0 | 0.73–1.78     |   0 |    0
13 |  14 |   378 |     407 |     310 |   -97 |   -68 |  2 ->  0  |  6 ->  0  | 3->0 | 0.96–1.43     |   0 |    0
14 |  26 |   653 |     704 |     529 |  -175 |  -124 |  3 ->  0  |  8 ->  0  | 5->0 | 0.86–1.67     |   0 |    0
15 |  33 |   763 |     821 |     643 |  -178 |  -120 |  2 ->  0  |  3 ->  0  | 2->0 | 0.89–1.64     |   0 |    0
16 |  27 |   536 |     597 |     474 |  -123 |   -62 |  1 ->  0  |  7 ->  0  | 2->0 | 0.81–1.50     |   0 |    0
TOT| 211 |  4778 |    5219 |    4066 | -1153 |  -712 | 31 ->  0  | 69 ->  0  | 25->0 | 0.73–1.89     |

ALL CHECKS PASSED WITH ZERO ISSUES!
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 8 chapters.
- **Byzantine-only bracket lock:** `4/4` (`14:24`, `14:25`, `14:26`, `16:24`) retain `[[...]]`.
- **Poetry line counts (`\n`):** `7/7` `is_poetry: true` verses (`11:33–36`, `16:25–27`) match `literary` line count exactly.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Pauline glossary & doctrinal precision:** All `PAULINE_glossary.json` locks preserved (`right standing with God`, `good news`, `Messiah`, `adoption as God’s children`, `brothers and sisters`, `God’s holy people`, `confident hope`, `perseverance`, `encouragement`, `full measure`, `deacon`, `Junia`, `election`, `hardening`, `vessels of wrath`, `vessels of mercy`, `all Israel`, `sinful nature`).
- **Contractions:** Restrained curly-apostrophe (`’`) contractions in epistolary prose; zero contractions inside OT quotations, poetry, hymns, benedictions, or doxologies.
