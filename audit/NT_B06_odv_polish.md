# Luke 19–24 (`ODV` / `dynamic`) Prose Polish Audit Report

**Batch:** `NT_B06`  
**Scope:** `json/nt/LUK/ch_19.json` through `ch_24.json` (`313` verses across 6 chapters; `4` poetry verses: `19:38`, `20:17`, `20:42–43`; `3` Byzantine-only bracketed verses: `22:43–44`, `23:17`).  
**Note on Verse Count:** SR-GNT Luke 19–24 contains `313` verse entries (`48 + 47 + 38 + 71 + 56 + 53`), including the three `byzantine_only: true` verses retained in double brackets `[[ ... ]]` (`22:43–44`, `23:17`).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_19.json`–`ch_24.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `c1e7b2be257b236a1c37d751239fcdd067c28cb76998b2ded6efd77a78b65cf9` |
| **After** | `c1e7b2be257b236a1c37d751239fcdd067c28cb76998b2ded6efd77a78b65cf9` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta vs. Before | Delta vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **LUK 19** | 48 | 967 | 1,087 | **819** | −268 (−24.7%) | −148 | 1 → **0** | 10 → **0** | 6 → **0** |
| **LUK 20** | 47 | 891 | 1,039 | **774** | −265 (−25.5%) | −117 | 2 → **0** | 5 → **0** | 4 → **0** |
| **LUK 21** | 38 | 751 | 830 | **634** | −196 (−23.6%) | −117 | 1 → **0** | 5 → **0** | 0 → **0** |
| **LUK 22** | 71 | 1,388 | 1,497 | **1,152** | −345 (−23.0%) | −236 | 2 → **0** | 12 → **0** | 1 → **0** |
| **LUK 23** | 56 | 1,060 | 1,201 | **856** | −345 (−28.7%) | −204 | 0 → **0** | 16 → **0** | 5 → **0** |
| **LUK 24** | 53 | 1,006 | 1,146 | **828** | −318 (−27.7%) | −178 | 1 → **0** | 5 → **0** | 1 → **0** |
| **TOTAL** | **313** | **6,063** | **6,800** | **5,063** | **−1,737 (−25.5%)** | **−1,000** | **7 → 0** | **53 → 0** | **17 → 0** |

- **ODV vs. OLV shift:** From **+737 words bloated** above OLV to **−1,000 words tighter** (−16.5%) than OLV.
- **Word-to-Greek ratio range (all 313 verses):** `0.67` (`19:34`, `6/9`) to `2.40` (`20:7`, `12/5`) — well inside `[0.65, 2.85]`.
- **Sentences `>=28` words:** Only 2 total (`19:37` at 28w; `20:28` OT levirate law quotation at 30w); **0** sentences `>=32` words.

---

## 3. Notable Before / After Samples

- **Luke 19:8 (Removing padding, adding natural dialogue contractions):**
  - *Before:* Zacchaeus stood up before them and declared to the Lord, ‘Look, Lord! Right here and now I am giving half of everything I own to the poor, and if I have cheated anyone out of anything, I will pay them back four times over!’
  - *After:* Zacchaeus stood up and told the Lord, ‘Look, Lord, I’m giving half my wealth to the poor. And if I’ve cheated anyone, I’ll repay four times over.’
- **Luke 19:38 (Triumphal Entry — exact poetic lineation parity):**
  - *Before:* shouting:\n‘Blessed is the King who comes in the name of the Lord!\nPeace in heaven, and glory in the highest heavens!’
  - *After:* They shouted:\n‘Blessed is the King who comes in the name of the Lord!\nPeace in heaven and glory in the highest!’
- **Luke 20:17 & 20:42–43 (OT poetic citations — exact `\n` parity, dignified uncontracted cadence):**
  - *After (`20:17`, 2 `\n`):* `Jesus looked right at them and said, ‘Then what does this Scripture mean:\n“The stone the builders rejected\nhas become the cornerstone”?`
  - *After (`20:42`, 2 `\n`):* `David himself says in the Book of Psalms:\n“The Lord said to my Lord,\nSit at my right hand,`
  - *After (`20:43`, 1 `\n`):* `until I make your enemies\na footstool for your feet.”`
- **Luke 22:19–20, 22:42, 22:43–44 (Words of institution, Gethsemane prayer, and Byzantine-only `[[...]]` lock):**
  - *After (`22:19`):* `Then he took bread, gave thanks, broke it, and gave it to them, saying, ‘This is my body, given for you. Do this to remember me.’`
  - *After (`22:20`):* `In the same way, after supper he took the cup and said, ‘This cup is the new covenant in my blood, poured out for you.`
  - *After (`22:42`):* `‘Father, if you are willing, take this cup from me. Yet let not my will be done, but yours.’`
  - *After (`22:43`):* `[[Then an angel from heaven appeared and strengthened him.]]`
  - *After (`22:44`):* `[[In deep anguish, he prayed even harder. His sweat fell to the ground like thick drops of blood.]]`
- **Luke 23:17 & 23:29 (Byzantine-only bracket lock + glossary lock `Blessed`):**
  - *After (`23:17`):* `[[He was required to release one prisoner to them at each festival.]]`
  - *Before (`23:29`):* For the days are coming when people will cry out, “How fortunate are the childless women—the wombs that never gave birth and the breasts that never nursed an infant!”
  - *After (`23:29`):* Days are coming when people will say, “Blessed are the barren, wombs that never gave birth, and breasts that never nursed!”
- **Luke 24:1 & 24:53 (Glossary & SR-GNT fidelity corrections):**
  - `24:1`: Replaced `Sunday morning` with `the first day of the week` to honor the glossary lock on `σάββατον` weekly idioms.
  - `24:53`: Removed Byzantine slip `praising and` (`SR-GNT` reads only `εὐλογοῦντες τὸν Θεόν`), restoring clean `And they were continually in the temple courts, blessing God.`

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **Luke 19:8** | I’m giving half my wealth ... I’ll repay | `δίδωμι` / `ἀποδίδωμι` | I give half my wealth ... I repay (habitual practice) | Present indicatives can express a performative pledge made right then (“I’m giving / I’ll repay”) or Zacchaeus’s ongoing habitual conduct defending his righteousness. |
| **Luke 21:19** | By standing firm, you’ll win your lives. | `ἐν τῇ ὑπομονῇ ὑμῶν κτήσασθε τὰς ψυχὰς ὑμῶν` | By your endurance you will gain your souls | `ψυχή` spans mortal life and enduring self; “win your lives” captures eschatological survival amid persecution (v. 16), though “souls” echoes the broader spiritual dimension. |
| **Luke 22:19–20** | given for you ... new covenant in my blood, poured out for you | `τὸ ὑπὲρ ὑμῶν διδόμενον ... ἐκχυνόμενον` | (shorter Western text omitting 19b–20) | SR-GNT retains the longer text supported by 𝔓⁷⁵, ℵ, A, B, C, L, and 𝔐; Codex Bezae (D) and some Old Latin witnesses omit 19b–20 (likely avoiding a perceived second cup). |
| **Luke 22:36** | If you don’t have a sword, sell your cloak and buy one. | `καὶ ὁ μὴ ἔχων πωλησάτω τὸ ἱμάτιον αὐτοῦ καὶ ἀγορασάτω μάχαιραν` | If you don’t have a moneybag, sell your cloak and buy a sword | Greek omits the object of `μὴ ἔχων` (“not having [one]”), which may refer back to the moneybag/travel bag or forward to the sword (cf. v. 38). |
| **Luke 22:43–44** | `[[Then an angel from heaven ... drops of blood.]]` | Byzantine-only (`byzantine_only: true`) | Omit entirely (early Alexandrian text) | Absent from 𝔓⁷⁵, ℵᵃ, A, B, R, T, W; retained in double brackets `[[ ... ]]` in ODV/OLV/OAV to signal its disputed textual pedigree. |
| **Luke 23:34** | They divided his clothes by casting lots. | `Διαμεριζόμενοι δὲ τὰ ἱμάτια αὐτοῦ ἔβαλον κλῆρον` | Father, forgive them, for they do not know what they are doing. | SR-GNT omits 23:34a with 𝔓⁷⁵, ℵᵃ, B, D*, W, Θ; other early witnesses (ℵ*, A, C, D², L, 𝔐) include Jesus’s prayer for forgiveness. |
| **Luke 23:42** | when you come into your kingdom! | `ὅταν ἔλθῃς εἰς τὴν βασιλείαν σου` | when you come in your kingdom! | `εἰς` (“into”) is read by 𝔓⁷⁵, ℵ, B, L (SR-GNT), emphasizing Jesus’s royal enthronement; Byzantine `ἐν` (“in”) highlights his future apocalyptic return. |
| **Luke 23:47** | Surely this man was righteous! | `ὄντως ὁ ἄνθρωπος οὗτος δίκαιος ἦν` | Surely this man was innocent! | `δίκαιος` spans forensic “innocent” (matching Pilate’s repeated declarations, 23:4, 14–15, 22) and covenantal “righteous” (matching Luke’s OT motif of the Righteous One, Acts 3:14; 7:52). |

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("LUK", ch, src, tr)` plus structural, typographical, contraction, and glossary-lock checks across all 6 chapters:

```text
SHA-256 BEFORE: c1e7b2be257b236a1c37d751239fcdd067c28cb76998b2ded6efd77a78b65cf9
SHA-256 AFTER : c1e7b2be257b236a1c37d751239fcdd067c28cb76998b2ded6efd77a78b65cf9
SHA-256 MATCH : True

Ch 19: v=48 | OLV= 967 BEF=1087 AFT= 819 (vsBEF=-268, vsOLV=-148) | ;=0 —=0 >=32w=0 | “/”=18/18 ‘/’=13/13 | q_issues=0 | errs=0 warns=0
Ch 20: v=47 | OLV= 891 BEF=1039 AFT= 774 (vsBEF=-265, vsOLV=-117) | ;=0 —=0 >=32w=0 | “/”=10/10 ‘/’=18/19 | q_issues=0 | errs=0 warns=0
Ch 21: v=38 | OLV= 751 BEF= 830 AFT= 634 (vsBEF=-196, vsOLV=-117) | ;=0 —=0 >=32w=0 | “/”=2/2 ‘/’=6/7 | q_issues=0 | errs=0 warns=0
Ch 22: v=71 | OLV=1388 BEF=1497 AFT=1152 (vsBEF=-345, vsOLV=-236) | ;=0 —=0 >=32w=0 | “/”=3/3 ‘/’=37/37 | q_issues=0 | errs=0 warns=0
Ch 23: v=56 | OLV=1060 BEF=1201 AFT= 856 (vsBEF=-345, vsOLV=-204) | ;=0 —=0 >=32w=0 | “/”=3/3 ‘/’=20/20 | q_issues=0 | errs=0 warns=0
Ch 24: v=53 | OLV=1006 BEF=1146 AFT= 828 (vsBEF=-318, vsOLV=-178) | ;=0 —=0 >=32w=0 | “/”=1/1 ‘/’=15/15 | q_issues=0 | errs=0 warns=0
-------------------------------------------------------------------------------------------------------------------
TOTAL: v=313 | OLV=6063 BEF=6800 AFT=5063 (vsBEF=-1737 [-25.5%], vsOLV=-1000 [-16.5%]) | ;=0 —=0 >=32w=0
Ratio MIN: 0.67 [19:34 (6/9)]
Ratio MAX: 2.40 [20:7 (12/5)]
Poetry: 4/4 | ascii_q=0 single_br=0 md_ital=0 nfc_bad=0
TC flags: [('22:43', 'byz', True), ('22:44', 'byz', True), ('23:17', 'byz', True)]
Audit errs (0): []
Audit warns (0): []
Narrative contractions (0): []
Bible-ese hits (0): []
Glossary lock mismatches: 0 / 46
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 6 chapters.
- **Poetry line counts (`\n`):** `4/4` `is_poetry: true` verses (`19:38`, `20:17`, `20:42–43`) match `literary` line count exactly.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter (`q_issues=0`); the extra right single marks in Ch 20 (`18/19`) and Ch 21 (`6/7`) are plural possessives (`widows’` at `20:47`, `Gentiles’` at `21:24`). Zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Byzantine-only bracket lock:** `22:43`, `22:44`, `23:17` all preserve `[[ ... ]]`.
- **Glossary locks:** `0 / 46` mismatches against `SYNOPTIC_ACTS_glossary.json`.
- **Dialogue contractions:** Natural curly-apostrophe (`’`) contractions consistently applied inside spoken prose dialogue; `0` contractions in narrative prose; dignified uncontracted cadence preserved in poetry, OT quotes, Gethsemane/cross prayers, and words of institution.
