# Wave A1 — Two-Stage Blind Back-Translation Audit: Romans (ROM 2, 6, 10, 12, 13, 14, 15, 16)

- **Audit Method:** Strict two-stage protocol — Stage 1 performed **blind** on `OLV` (`literary`) and `ODV` (`dynamic`) only (zero access to `data/nt/`, `analytical`, or `exegetical_note`); Stage 2 verified every flag against raw SR-GNT Greek tokens/morphology (`data/nt/ROM/ch_*.json`), `CHARTER.md`, `data/nt/glossary_pauline.json`, and existing `exegetical_note` entries.
- **Files Audited & Updated:** `translations/nt/ROM/ch_{02,06,10,12,13,14,15,16}.json`
- **Surgical Fixes Applied:** **25** verse-tier edits across **25** verses (**17** `OLV`, **8** `ODV`), plus **1** synchronized parenthetical gloss update inside `ROM 13:14` `exegetical_note` (**26** total JSON field edits).
- **Pass B Locks & Byzantine Double-Brackets Preserved (Verified):**
  - `ROM 13:9 OLV` — `‘You shall love your neighbor as yourself.’` (Lev 19:18) ✅
  - `ROM 13:9 ODV` — `‘Love your neighbor as yourself.’` (Lev 19:18) ✅
  - `ROM 14:24–26` (`OLV` & `ODV`) — `[[ ... ]]` Byzantine placement of floating doxology ✅
  - `ROM 16:24` (`OLV` & `ODV`) — `[[ ... ]]` Byzantine repeated benediction ✅
- **Verification Gate (`export_nt.audit_chapter`):** **0 errors, 0 warnings** across all 8 chapters (`ROM 02, 06, 10, 12, 13, 14, 15, 16`).
- **Typography & Hard Gates:** 0 single `[...]`, 0 straight ASCII quotes, 0 em-dash whitespace errors, 0 double spaces, 0 stray markdown italics, 0 ASCII papyrus sigla, 100% balanced curly quotes (`‘ ’` / `“ ”`).

---

## Summary of Stage 2 Fixes (Before → After)

| Ref | Tier | Stage 1 Blind Flag | Stage 2 Greek Verdict & Fix |
| :--- | :--- | :--- | :--- |
| **2:3** | OLV | Vocative drift vs. 2:1 (`O mortal` / `you alone`) | Exact same apostrophe `ὦ ἄνθρωπε` as 2:1 (`O human being`), plus emphatic `σύ` (`you yourself`, not exclusive `you alone`). **Changed → `O human being ... you yourself`.** |
| **2:14** | ODV | Unwarranted `written` modifier | Greek reads simply `νόμον` (consistent with `BACKTRANS_ROM.md` fixes at 4:15 & 5:13). **Removed `written`.** |
| **2:27** | OLV | Intra-Romans drift on `γράμμα` (`written code`) | Aligns `διὰ γράμματος` with 2:29 (`written letter`) and 7:6 (`written letter`). **Changed → `written letter`.** |
| **6:2** | OLV | Slightly stiff/softened `go on living within it` | Greek reads future + adverb `ἔτι ζήσομεν ἐν αὐτῇ`. **Changed → `how shall we live in it any longer?`** |
| **6:4** | OLV | Euphemistic `laid to rest` | `Συνετάφημεν` means blunt burial alongside Christ, matching death/burial/resurrection imagery. **Changed → `Through baptism, then, we were buried with him into death,`.** |
| **6:6** | ODV | **Doctrinal/lexical imports (`in Adam`, `mortal`)** | Neither phrase appears in `ὁ παλαιὸς ἡμῶν ἄνθρωπος ... τὸ σῶμα τῆς ἁμαρτίας` (`mortal` belongs to v. 12; `in Adam` belongs to ch. 5). **Removed both `in Adam` and `mortal`.** |
| **6:12** | OLV | **Syntax/connector shift (`lest`)** | `εἰς τὸ ὑπακούειν` expresses result/purpose, not negative prevention (`lest`). **Changed → `leading you to obey its cravings;`.** |
| **6:17** | ODV | Unwarranted ecclesiastical modifier (`apostolic`) | Greek reads `τύπον διδαχῆς` with no `ἀποστολικός`. **Removed `apostolic`.** |
| **6:20** | OLV | Aspect clash (`stood free` for imperfect `ἦτε`) | Both verbs are imperfect `ἦτε`, not perfect stative; dative of respect `τῇ δικαιοσύνῃ`. **Changed → `you were free with respect to righteousness.`** |
| **10:15** | OLV | ESV/KJV echo & `ἀγαθά` conflated with `εὐαγγέλιον` | SR-GNT Isa 52:7 reads `ὡραῖοι` (`lovely/timely`) and plural neuter `ἀγαθά` (`good things`). **Changed → `‘How lovely are the feet of those who herald good things!’`** |
| **10:21** | ODV | Slightly soft interpretive gloss (`in welcome`) | `ἐξεπέτασα τὰς χεῖράς μου` (Isa 65:2 LXX) conveys continual entreaty/plea (`exegetical_note`). **Changed → `in appeal`.** |
| **12:20** | ODV | Interpretive narrowing inside OT quote (`of shame`) | Prov 25:22 reads `ἄνθρακας πυρός` without specifying shame vs. judgment (both options belong in `exegetical_note`). **Removed `of shame`.** |
| **13:8** | OLV | Archaic `save` & slight over-read `lifelong` | Greek `εἰ μὴ τὸ ἀλλήλους ἀγαπᾶν` uses continuous present infinitive. **Changed → `except the unending debt to love one another;`.** |
| **13:14** | ODV | **NIV echo & Pass B glossary drift (`sinful nature`)** | `glossary_pauline.json` + Pass B (`ROM 8:3–4`: `weak flesh` / `fallen flesh`) retire `sinful nature` for `σάρξ`. **Changed → `the cravings of fallen flesh.`** *(+ `exegetical_note` synced.)* |
| **14:8** | OLV | **Dropped Greek conjunction `γάρ`** | `Ἐάν τε γὰρ ζῶμεν`. **Restored `For` → `For if we live, we live to the Lord,`.** |
| **14:13** | OLV | Lost `κρίνωμεν ... κρίνατε` wordplay | `exegetical_note` highlights the deliberate `κρίνω` pun preserved in `ODV`. **Changed → `make it your judgment never to put`.** |
| **14:15** | OLV | **Dropped Greek conjunction `γάρ`** | SR-GNT opens with `Εἰ γὰρ` (explanatory). **Restored `For` → `For if your brother or sister is distressed`.** |
| **14:18** | OLV | **Dropped Greek conjunction `γάρ`** | `Ὁ γὰρ ἐν τούτῳ δουλεύων`. **Restored `For` → `For whoever serves Christ in this way`.** |
| **15:1** | OLV | Moralistic nuance (`failings` for `ἀσθενήματα`) | Context concerns conscience scruples/weaknesses, not moral failures (`exegetical_note`). **Changed → `carry the weaknesses of the weak,`.** |
| **15:7** | OLV | **Inclusio break on `προσλαμβάνω`** | `14:1, 3` and `15:7b` all use `welcome(d)` for `προσλαμβάνω`; `15:7a` drifted to `Receive`. **Changed → `Welcome one another warmly, therefore,`.** *(Retains postpositive cadence distinct from ESV.)* |
| **15:19** | ODV | Ambiguous `carried the good news ... to completion` | `πεπληρωκέναι τὸ εὐαγγέλιον` means fully proclaimed across the arc, not that the gospel itself was unfinished. **Changed → `I have fully proclaimed the good news of Christ.`** |
| **15:24** | OLV | Archaic KJV-ish phrasing (`behold`, `sped onward`) | `θεάσασθαι ... προπεμφθῆναι`. **Changed → `for I hope to see you as I pass through and to be sent forward there by you,`.** |
| **16:7** | OLV | Intra-chapter drift on `συγγενής` (`relatives`) | `16:11` has `kinsman`, `16:21` has `kinsmen` (cf. `9:3` `kindred`). **Changed → `my kinsfolk`.** |
| **16:13** | ODV | **Doctrinal softening / NIV echo (`standout follower`)** | Erases covenantal `τὸν ἐκλεκτὸν ἐν Κυρίῳ`. **Changed → `Greet Rufus, who is chosen in the Lord,`.** |
| **16:19** | OLV | Softened inferential `οὖν` (`and I rejoice`) | `Ἐφʼ ὑμῖν οὖν χαίρω`. **Changed → `so I rejoice over you;`.** |

---

## Stage 2 Exact Diffs

### ROM 2
- **2:3 `OLV`**
  - `- So do you imagine, O mortal, as you judge those who practice such things while doing them yourself, that you alone will escape the judgment of God?`
  - `+ So do you imagine, O human being, as you judge those who practice such things while doing them yourself, that you yourself will escape the judgment of God?`
- **2:14 `ODV`**
  - `- Indeed, when Gentiles who do not have the Law instinctively do the things the Law commands, they become a law for themselves, even without possessing the written Law.`
  - `+ Indeed, when Gentiles who do not have the Law instinctively do the things the Law commands, they become a law for themselves, even without possessing the Law.`
- **2:27 `OLV`**
  - `- And the one who is physically uncircumcised yet fulfills the law will pass judgment on you who, with the written code and circumcision, are a breaker of the law.`
  - `+ And the one who is physically uncircumcised yet fulfills the law will pass judgment on you who, with the written letter and circumcision, are a breaker of the law.`

### ROM 6
- **6:2 `OLV`**
  - `- May it never be! We who died to sin—how shall we go on living within it?`
  - `+ May it never be! We who died to sin—how shall we live in it any longer?`
- **6:4 `OLV`**
  - `- By baptism, then, we were laid to rest with him into death, so that—just as Christ was raised from among the dead through the Father’s glory—we too might walk in newness of life.`
  - `+ Through baptism, then, we were buried with him into death, so that—just as Christ was raised from among the dead through the Father’s glory—we too might walk in newness of life.`
- **6:6 `ODV`**
  - `- We know this truth: the old person we once were in Adam was nailed to the cross with Christ, so that sin’s grip on our mortal body would be broken and we would never again serve as sin’s slaves.`
  - `+ We know this truth: the old person we once were was nailed to the cross with Christ, so that sin’s grip on our body would be broken and we would never again serve as sin’s slaves.`
- **6:12 `OLV`**
  - `- Let sin, then, cease to reign inside your mortal body, lest you yield obedience to its cravings;`
  - `+ Let sin, then, cease to reign inside your mortal body, leading you to obey its cravings;`
- **6:17 `ODV`**
  - `- Thank God that even though you used to be slaves of sin, you responded wholeheartedly in obedience to the standard of apostolic teaching to which you were entrusted!`
  - `+ Thank God that even though you used to be slaves of sin, you responded wholeheartedly in obedience to the standard of teaching to which you were entrusted!`
- **6:20 `OLV`**
  - `- For while you were slaves to sin, you stood free from righteousness.`
  - `+ For while you were slaves to sin, you were free with respect to righteousness.`

### ROM 10
- **10:15 `OLV`**
  - `- And how shall they proclaim unless they are sent? Just as it is written: ‘How beautiful are the feet of those who herald good news!’`
  - `+ And how shall they proclaim unless they are sent? Just as it is written: ‘How lovely are the feet of those who herald good things!’`
- **10:21 `ODV`**
  - `- Yet regarding Israel, God says: ‘All day long I have kept my arms stretched wide in welcome to a stubborn, defiant people.’`
  - `+ Yet regarding Israel, God says: ‘All day long I have kept my arms stretched wide in appeal to a stubborn, defiant people.’`

### ROM 12
- **12:20 `ODV`**
  - `- Rather, as Scripture says, ‘If your enemy is hungry, give him food to eat; if he is thirsty, give him something to drink. By treating him that way, you will heap burning coals of shame upon his head.’`
  - `+ Rather, as Scripture says, ‘If your enemy is hungry, give him food to eat; if he is thirsty, give him something to drink. By treating him that way, you will heap burning coals upon his head.’`

### ROM 13
- **13:8 `OLV`**
  - `- Leave no obligation outstanding toward anyone, save the lifelong debt to love one another; for whoever loves another has brought the law to fulfillment.`
  - `+ Leave no obligation outstanding toward anyone, except the unending debt to love one another; for whoever loves another has brought the law to fulfillment.`
- **13:14 `ODV`**
  - `- Instead, clothe yourselves completely with the Lord Jesus Christ, and stop planning ways to feed the cravings of your sinful nature.`
  - `+ Instead, clothe yourselves completely with the Lord Jesus Christ, and stop planning ways to feed the cravings of fallen flesh.`
- **13:14 `exegetical_note`** *(synchronized gloss reference only)*
  - `- ... warns against premeditated indulgence of σάρξ (‘flesh’ in OAV/OLV; ‘sinful nature’ in ODV) directed toward ἐπιθυμίαι (‘cravings/desires’).`
  - `+ ... warns against premeditated indulgence of σάρξ (‘flesh’ in OAV/OLV; ‘fallen flesh’ in ODV) directed toward ἐπιθυμίαι (‘cravings/desires’).`

### ROM 14
- **14:8 `OLV`**
  - `- If we live, we live to the Lord, and if we die, we die to the Lord; so then, whether we live or whether we die, we belong to the Lord.`
  - `+ For if we live, we live to the Lord, and if we die, we die to the Lord; so then, whether we live or whether we die, we belong to the Lord.`
- **14:13 `OLV`**
  - `- Therefore let us stop passing judgment on one another; instead, make up your mind never to put a stumbling block or a trap in the path of a brother or sister.`
  - `+ Therefore let us stop passing judgment on one another; instead, make it your judgment never to put a stumbling block or a trap in the path of a brother or sister.`
- **14:15 `OLV`**
  - `- If your brother or sister is distressed because of what you eat, you are no longer walking in love. Do not by your food destroy the one for whom Christ died.`
  - `+ For if your brother or sister is distressed because of what you eat, you are no longer walking in love. Do not by your food destroy the one for whom Christ died.`
- **14:18 `OLV`**
  - `- Whoever serves Christ in this way is pleasing to God and held in esteem by others.`
  - `+ For whoever serves Christ in this way is pleasing to God and held in esteem by others.`

### ROM 15
- **15:1 `OLV`**
  - `- We who are strong are bound to carry the failings of the weak, and not to please ourselves.`
  - `+ We who are strong are bound to carry the weaknesses of the weak, and not to please ourselves.`
- **15:7 `OLV`**
  - `- Receive one another warmly, therefore, just as Christ welcomed you, to the glory of God.`
  - `+ Welcome one another warmly, therefore, just as Christ welcomed you, to the glory of God.`
- **15:19 `ODV`**
  - `- through the power of miraculous signs and wonders, and through the power of God’s Spirit. As a result, from Jerusalem in a great arc all the way to Illyricum, I have carried the good news of Christ to completion.`
  - `+ through the power of miraculous signs and wonders, and through the power of God’s Spirit. As a result, from Jerusalem in a great arc all the way to Illyricum, I have fully proclaimed the good news of Christ.`
- **15:24 `OLV`**
  - `- whenever I journey to Spain—for I hope to behold you as I pass through and be sped onward there by you, once I have first had my fill of your fellowship for a time.`
  - `+ whenever I journey to Spain—for I hope to see you as I pass through and to be sent forward there by you, once I have first had my fill of your fellowship for a time.`

### ROM 16
- **16:7 `OLV`**
  - `- Greet Andronicus and Junia, my relatives and fellow prisoners; they are prominent among the apostles, and they were in Christ even before I was.`
  - `+ Greet Andronicus and Junia, my kinsfolk and fellow prisoners; they are prominent among the apostles, and they were in Christ even before I was.`
- **16:13 `ODV`**
  - `- Greet Rufus, a standout follower of the Lord, and greet his mother, who has cared for me like my own mother.`
  - `+ Greet Rufus, who is chosen in the Lord, and greet his mother, who has cared for me like my own mother.`
- **16:19 `OLV`**
  - `- For word of your obedience has reached all, and I rejoice over you; yet I wish you to be wise toward what is good, and unmixed with what is evil.`
  - `+ For word of your obedience has reached all, so I rejoice over you; yet I wish you to be wise toward what is good, and unmixed with what is evil.`

---

## Key Stage 1 Flags Audited & Confirmed Kept (No Change Needed)

- **2:6 `OLV` (lowercase `‘who... deeds’:`):** Intentional syntactic continuation linking 2:5 (`unveiled,`) → 2:6 (`ὅς ἀποδώσει`) → 2:7 (`to those who`).
- **2:13 `ODV` (`read aloud`):** Grounded in `exegetical_note` on weekly synagogue readings (`ἀκροαταί`).
- **2:15 `OLV` (`now ... or even`):** Valid rendering of post-classical `μεταξὺ ἀλλήλων` (‘alternately’).
- **2:26 `OLV` (`his uncircumcision`):** Matches masculine singular pronoun `αὐτοῦ` noted in `exegetical_note`.
- **2:28–29 `OLV` (`true Jew` / `true circumcision`):** Required English supply for Paul’s elliptical Greek (`exegetical_note`).
- **6:23 `OLV` (`wages ... are`):** Idiomatic plural agreement for `ὀψώνια`.
- **10:5 `OLV` & `ODV` (`by it` / `through it`):** **SR-GNT reads feminine singular `ἐν αὐτῇ`** (referring back to `τὴν δικαιοσύνην`, ℵ*, A, B), NOT Byzantine `ἐν αὐτοῖς`. Confirmed kept verbatim.
- **12:6 `OLV` vs. `ODV` (`our faith` vs. `the faith`):** Intentional dual representation of both readings of `κατὰ τὴν ἀναλογίαν τῆς πίστεως` documented in `exegetical_note`.
- **12:10 `ODV` (`compete to take the lead`):** Captures Greco-Roman honor-competition reversal of `προηγούμενοι` (`exegetical_note`).
- **13:5 `ODV` (`before God`):** Supported by `exegetical_note` (`internal moral discernment before God`).
- **13:9 `OLV` & `ODV` (Lev 19:18):** Pass B lock verified untouched.
- **14:1 `ODV` (`cautious and scrupulous`):** Deliberate idiomatic clarification explained in `exegetical_note` (matches `14:2 ODV`).
- **14:24–26 & 16:24 (`[[ ... ]]`):** Double-bracketed Byzantine-only readings verified intact; `16:27` exclamation matches SR-GNT `Ἀμήν!`.
- **15:22 `OLV` (`This is why`):** Natural rendering of `Διό`.
- **16:1 `OLV` & `ODV` (`deacon` / `who is also`):** Matches SR-GNT `οὖσαν καὶ διάκονον` and `exegetical_note`.
- **16:5 `OLV` (`first convert` in `Asia`):** Matches SR-GNT `τῆς Ἀσίας` (Byzantine erroneously reads `Ἀχαΐας`).
- **16:20 `OLV` (`Lord Jesus`):** Matches SR-GNT (omits `Christou`).

---

## Automated Verification Output

```text
audit_chapter(ROM, 02) -> ([], [])
audit_chapter(ROM, 06) -> ([], [])
audit_chapter(ROM, 10) -> ([], [])
audit_chapter(ROM, 12) -> ([], [])
audit_chapter(ROM, 13) -> ([], [])
audit_chapter(ROM, 14) -> ([], [])
audit_chapter(ROM, 15) -> ([], [])
audit_chapter(ROM, 16) -> ([], [])
PASS B LOCK ROM 13:9 (Lev 19:18): VERIFIED
BYZANTINE_ONLY [[ ... ]] CHECK (14:24-26, 16:24): VERIFIED
TYPOGRAPHY HARD-GATE CHECK: 0 issues
TOTAL audit_chapter errors=0, warnings=0
```
