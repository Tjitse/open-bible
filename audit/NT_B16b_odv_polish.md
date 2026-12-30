# 1 Corinthians 9–16 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/1CO/ch_09.json` through `ch_16.json` (`260` verses across 8 chapters; `5` poetry verses: `13:4–7`, `15:55`).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_09.json`–`ch_16.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `ba49084a594e1c79dee1c9d86ba416c3ade15e18d2dc042f2c330bbf013526e4` |
| **After** | `ba49084a594e1c79dee1c9d86ba416c3ade15e18d2dc042f2c330bbf013526e4` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1CO 9** | 27 | 698 | 767 | **590** | −177 (−23.1%) | 1 → **0** | 7 → **0** | 1 → **0** |
| **1CO 10** | 33 | 659 | 751 | **580** | −171 (−22.8%) | 2 → **0** | 12 → **0** | 2 → **0** |
| **1CO 11** | 34 | 737 | 794 | **615** | −179 (−22.5%) | 3 → **0** | 6 → **0** | 1 → **0** |
| **1CO 12** | 31 | 624 | 736 | **515** | −221 (−30.0%) | 10 → **0** | 8 → **0** | 3 → **0** |
| **1CO 13** | 13 | 286 | 309 | **246** | −63 (−20.4%) | 6 → **0** | 1 → **0** | 2 → **0** |
| **1CO 14** | 40 | 892 | 953 | **709** | −244 (−25.6%) | 7 → **0** | 4 → **0** | 5 → **0** |
| **1CO 15** | 58 | 1,216 | 1,304 | **1,016** | −288 (−22.1%) | 17 → **0** | 9 → **0** | 2 → **0** |
| **1CO 16** | 24 | 474 | 517 | **387** | −130 (−25.1%) | 3 → **0** | 5 → **0** | 2 → **0** |
| **TOTAL** | **260** | **5,586** | **6,131** | **4,658** | **−1,473 (−24.0%)** | **49 → 0** | **52 → 0** | **18 → 0** |

- **ODV vs. OLV shift:** From **+545 words bloated** above OLV to **−928 words tighter** than OLV.
- **Word-to-Greek ratio range (all 260 verses):** `0.69` (`11:9`) to `2.00` (`15:20`) — well inside `[0.65, 2.85]`.
- **Longest sentence:** `29` words (`14:21`, OT citation) — **0** sentences `>= 32` words.

---

## 3. Notable Before / After Samples

- **1 Cor 9:2 (Removing em-dash chain, tightening apostolates idiom):**
  - *Before:* Even if others refuse to recognize me as an apostle, you certainly know I am one—your very existence in the Lord is the official stamp authenticating my apostleship.
  - *After:* Even if I’m not an apostle to others, I certainly am to you. You’re the seal confirming my apostleship in the Lord.
- **1 Cor 10:13 (Splitting heavy multi-clause phrasing; crisp natural contractions):**
  - *Before:* Every test you face is the same kind of struggle human beings everywhere encounter. And God can be trusted: he will never let you be pushed past what you can handle. Right in the middle of the trial, he will open a way through so that you can stand firm.
  - *After:* No test has hit you except what’s common to human life. God is faithful. He won’t let you be tested beyond what you can bear, and with the test he’ll provide a way out so you can endure it.
- **1 Cor 11:10 (Removing interpretive over-gloss while honoring exact Greek):**
  - *Before:* For this reason, a woman ought to exercise authority over her own head as she worships, because the angels are present.
  - *After:* That’s why a woman ought to have authority on her head, because of the angels.
- **1 Cor 11:23 (Smoothing `For ` opener; reverent uncontracted institution prose):**
  - *Before:* For this is the sacred tradition I received from the Lord and passed on to you: on the very night the Lord Jesus was betrayed, he took a loaf of bread,
  - *After:* I received from the Lord what I also handed on to you: the Lord Jesus, on the night he was betrayed, took bread.
- **1 Cor 12:12 (Cutting redundant filler; crisp modern rhythm):**
  - *Before:* Think of the human body: it is one single body made up of many different parts, and all those many parts together still form just one body. That is exactly how it is with Christ.
  - *After:* The body is one, yet has many parts. All its parts, though many, form one body. It’s the same with Christ.
- **1 Cor 13:4 & 13:7 (Restoring exact poetic `\n` parity with `OLV`; clean-room uncontracted love hymn):**
  - *Before (13:4):* Love endures with steady patience and acts with generous kindness; love harbors no jealousy; love never puts on a boastful display or swells with arrogance,
  - *After (13:4):* Love shows steady patience and kindness.\nLove feels no envy.\nLove does not boast,\ndoes not swell with pride,
  - *Before (13:7):* Love never ceases to shield, never stops trusting, never surrenders hope, and outlasts every trial.
  - *After (13:7):* It protects through everything,\ntrusts through everything,\nhopes through everything,\nendures through everything.
- **1 Cor 14:16 (Splitting 36-word sentence; trimming gloss padding):**
  - *Before:* Otherwise, if you praise God only in an ecstatic tongue, how can a newcomer or uninstructed person join in with ‘Amen’ at the end of your prayer of thanks when they have no idea what you said?
  - *After:* If you praise God in spirit alone, how can an uninstructed person say ‘Amen’ to your thanks? They don’t know what you’re saying!
- **1 Cor 14:34 (Crisp, un-softened fidelity; eliminating semicolon):**
  - *Before:* the women should remain silent in the church meetings; they are not permitted to speak out, but should be in submission, as the Law itself directs.
  - *After:* let the women stay silent in the churches. They aren’t permitted to speak, but must be in submission, as the Law also says.
- **1 Cor 15:51 & 15:55 (Uncontracted resurrection cadence; restoring `15:55` poetic `\n` parity):**
  - *Before (15:51):* Listen—I am revealing a hidden mystery to you: not all of us will die, yet all of us will be transformed,
  - *After (15:51):* Listen, I tell you a mystery: we will not all sleep, yet we will all be transformed,
  - *Before (15:55):* ‘Where now, Death, is your triumph? Where now, Death, is your deadly sting?’
  - *After (15:55):* ‘Where, O death, is your victory?\nWhere, O death, is your sting?’
- **1 Cor 16:1 (Trimming interpretive `in Jerusalem` absent from v. 1 Greek):**
  - *Before:* Now regarding the collection for God’s holy people in Jerusalem: follow the same plan I gave to the churches in Galatia.
  - *After:* Now about the collection for God’s holy people: do what I told the churches of Galatia.

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("1CO", ch, src, tr)` plus structural, typographical, and SHA-256 checks across all 8 chapters:

```text
SHA256 non-dynamic: ba49084a594e1c79dee1c9d86ba416c3ade15e18d2dc042f2c330bbf013526e4
SHA256 MATCH: 100% IDENTICAL!

Ch   V    Poet  OLV    ODV    Diff     ;    —    >=32  MinR  MaxR  Err  Wrn
9    27   0     698    590    -108     0    0    0     0.96  1.80  0    0
10   33   0     659    580    -79      0    0    0     0.82  1.86  0    0
11   34   0     737    615    -122     0    0    0     0.69  1.94  0    0
12   31   0     624    515    -109     0    0    0     0.80  1.56  0    0
13   13   4     286    246    -40      0    0    0     1.00  1.75  0    0
14   40   0     892    709    -183     0    0    0     0.71  1.80  0    0
15   58   1     1216   1016   -200     0    0    0     0.79  2.00  0    0
16   24   0     474    387    -87      0    0    0     0.86  1.67  0    0
TOT  260  5     5586   4658   -928     0    0    0     0.69  2.00  0    0
Min ratio: 0.69 (11:9) | Max ratio: 2.00 (15:20)
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 8 chapters.
- **Poetry line counts (`\n`):** All **5/5** `is_poetry: true` verses fixed and now match `literary` line count exactly (`13:4` = 3 `\n`, `13:5` = 3 `\n`, `13:6` = 1 `\n`, `13:7` = 3 `\n`, `15:55` = 1 `\n`). Previously all 5 had `0` line breaks in `dynamic`.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero double brackets needed (no `byzantine_only`/`omitted_both` verses in 1CO 9–16), zero markdown italics (`*`, `_`), zero double spaces/en-dashes/em-dashes/semicolons, 100% Unicode NFC clean.
- **Bible-ese openers & register discipline:** Zero `For`/`Therefore`/`Behold`/`Indeed`/`Moreover`/`Nevertheless` openers; **zero** contractions inside `11:23–26` (words of institution), `13:1–13` (love hymn), `15:20–28`, `15:42–58`, poetry, or quoted OT Scripture. Restrained curly-apostrophe (`’`) contractions applied in conversational epistolary prose.
- **Glossary locks & doctrinal fidelity:** All `PAULINE_glossary.json` locks (`good news`, `brothers and sisters` vs. Jesus’s `brothers`, `God’s holy people`, `partnership`/`partners`, `head`, `body`, `the Law`, `mystery`/`hidden plan`, `stewardship`, `self-giving love`/`love`, `confident hope`) verified intact; `11:2–16`, `11:23–29`, `14:33–35`, and `15:1–58` preserved with full doctrinal clarity and zero softening.

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **1 Cor 9:5** | a believing wife | ἀδελφὴν, γυναῖκα | a sister as a wife / a Christian woman traveling alongside | Appositional construction literally reads ‘a sister, a wife’; standardly taken as a believing wife supported during apostolic travel. |
| **1 Cor 11:3** | the head of every man is Christ, the head of a woman is man | παντὸς ἀνδρὸς ἡ κεφαλὴ ὁ Χριστός … κεφαλὴ δὲ γυναικὸς ὁ ἀνήρ | source/origin … husband/wife | Locked Pauline term `κεφαλή` spans ‘head’ (authority/preeminence) and ‘source’ (vv. 8, 12); `ἀνήρ`/`γυνή` also span ‘man/woman’ and ‘husband/wife’. |
| **1 Cor 11:10** | have authority on her head | ἐξουσίαν ἔχειν ἐπὶ τῆς κεφαλῆς | have a symbol of authority on her head / exercise control over her own head | Famous crux; keeping ‘authority on her head’ avoids over-glossing whether `ἐξουσία` signals active authorization to pray/prophesy or an emblem of relational order. |
| **1 Cor 11:29** | without recognizing the body | μὴ διακρίνων τὸ σῶμα | without discerning the Lord’s body (Byz. adds `τοῦ κυρίου` and `ἀναξίως`) | Shorter SR-GNT reading (`𝔓⁴⁶, ℵ*, A, B, C*`) retains the dual resonance of Christ’s sacramental body and the gathered church body (cf. 10:17; 12:12–27). |
| **1 Cor 13:3** | so that I may boast | ἵνα καυχήσωμαι | so that I may be burned (`ἵνα καυθήσωμαι`, Byz.) | Single-letter variant (`χ` vs. `θ`). Early Alexandrian witnesses (`𝔓⁴⁶, ℵ, A, B`) read `καυχήσωμαι`, fitting Paul’s sustained critique of Corinthian boasting. |
| **1 Cor 14:34–35** | let the women stay silent in the churches … | αἱ γυναῖκες ἐν ταῖς ἐκκλησίαις σιγάτωσαν … | (Western placement after v. 40; also wives interrupting prophetic weighing) | Early Alexandrian and Byzantine witnesses place vv. 34–35 here; Western witnesses (`D, F, G`, Old Latin) relocate them after v. 40. Context with v. 35 (`their own husbands`) and `11:5` shapes debate on scope. |
| **1 Cor 15:29** | baptized for the dead | οἱ βαπτιζόμενοι ὑπὲρ τῶν νεκρῶν | baptized because of / in memory of the dead | Among 40+ proposals, grammatical default points to vicarious baptism for deceased unbaptized believers (note Paul’s distanced 3rd-person plural ‘those … they’; SR-GNT ends with `ὑπὲρ αὐτῶν`, Byz. repeats `ὑπὲρ τῶν νεκρῶν`). |
| **1 Cor 15:44** | a natural body … a spiritual body | σῶμα ψυχικόν … σῶμα πνευματικόν | a soulish/mortal body … a Spirit-animated body | Suffix `-ικός` designates animating source, not material vs. immaterial substance (`ψυχή` mortal breath vs. `πνεῦμα` life-giving Spirit in v. 45). SR-GNT conditional `Εἰ ἔστιν` vs. Byz. declarative `Ἔστιν`. |
| **1 Cor 16:22** | Marana tha: Come, our Lord! | Μαράνα θά | Maran atha: Our Lord has come! (`Μαρὰν ἀθά`, Byz.) | Syllable division of transliterated Aramaic determines imperative prayer (`māranāʾ tāʾ`, cf. Rev 22:20) vs. perfect declaration (`māran ʾătāʾ`). SR-GNT also reads concise `τὸν Κύριον` (Byz. `τὸν κύριον Ἰησοῦν χριστόν`). |
