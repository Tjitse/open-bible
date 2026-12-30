# Pass 2 Adversarial Fidelity & Clean-Room Audit — Hebrews 1–7 (`HEB` 1–7)

- **Scope:** Hebrews chapters 1–7 (7 chapters, 129 verses; 387 tier-verse renderings)
- **Source Base Text:** `data/nt/HEB/ch_01.json`–`ch_07.json` (SR-GNT primary vs. Robinson-Pierpont Byzantine Majority Text)
- **Draft Inputs:** `translations/nt/HEB/drafts/ch_01.json`–`ch_07.json` (`translator_model`: `Gemini Neon (XHigh)`)
- **Final Outputs:** `translations/nt/HEB/ch_01.json`–`ch_07.json` (`auditor_model`: `Gemini Helium (High)`)
- **Authorities Checked:** `CHARTER.md`, `data/nt/glossary_hebrews.json` (40 locked lemmas)
- **Audit Summary:** **33 targeted field edits** across 29 verses + **31 `exegetical_note` entries** standardized to Unicode superscript papyrus sigla (`𝔓¹³`, `𝔓⁴⁶`). All hard gates passed with **0 errors**.

---

## 1. Summary of Final Verification Results

| Gate | Requirement | Result |
| :--- | :--- | :--- |
| JSON validity & schema | Exact top-level & verse keys; `"auditor_model": "Gemini Helium (High)"` | **PASS** (7/7 files) |
| Verse counts | Match source (`14, 18, 19, 16, 14, 20, 28`) | **PASS** (129/129 verses) |
| Poetry flags | `is_poetry: true` on `1:5–13` and `3:7–11` | **PASS** (14/14 verses) |
| `byzantine_only` flags | Match source (`0` verses in `HEB 1–7`) | **PASS** (0 mismatches) |
| Single brackets `[...]` in `OLV`/`ODV` | Strictly `0` (`[[ ... ]]` only on `byzantine_only: true`) | **PASS** (0 violations) |
| Straight ASCII quotes (`'` or `"`) | Strictly `0` across all fields including `exegetical_note` | **PASS** (0 hits) |
| Balanced curly quotes (`‘ ’`, `“ ”`) | Balanced per chapter and per tier (excluding unambiguous mid-word apostrophes) | **PASS** (0 imbalances) |
| Word ratio vs. SR-GNT token count | Strictly `0.65x–2.85x` across all 3 tiers | **PASS** (min `0.83x` at `3:9` OAV; max `2.21x` at `5:11` ODV) |
| Locked Hebrews glossary | Verified all occurrences of 40 locked lemmas in `HEB 1–7` | **PASS** (all intentional idioms documented below) |
| Papyrus sigla formatting | Standardized `𝔓46` → `𝔓⁴⁶` and `𝔓13` → `𝔓¹³` | **PASS** (31 notes updated) |

---

## 2. Key SR-GNT & Manuscript Witness Verification

| Reference | SR-GNT Reading Verified in `data/nt/HEB/` | Byzantine / Minority Reading | Audit Status |
| :--- | :--- | :--- | :--- |
| **HEB 1:8** | `καὶ ἡ ῥάβδος τῆς εὐθύτητος ῥάβδος τῆς βασιλείας αὐτοῦ` (`his kingdom`) | `ῥάβδος εὐθύτητος ἡ ῥάβδος τῆς βασιλείας σου` (`your kingdom`) | **PASS** — `αὐτοῦ` retained across all 3 tiers; `𝔓⁴⁶, ℵ, B` vs. `A, D, 𝔐` note verified. |
| **HEB 2:9** | `χάριτι Θεοῦ` (`by the grace of God`) | Minority `χωρὶς θεοῦ` (`apart from God`, 0243, 1739*, Origen, Syriac mg.) | **PASS** — `χάριτι Θεοῦ` retained; minority note verified. |
| **HEB 2:14** | `αἵματος καὶ σαρκός` (`blood and flesh`) | `σαρκὸς καὶ αἵματος` (`flesh and blood`) | **FIXED** — ODV had reversed to `flesh and blood`; corrected to `mortal blood and flesh` to match OAV/OLV and SR-GNT order. |
| **HEB 3:6** | `ἐὰν τὴν παρρησίαν καὶ τὸ καύχημα τῆς ἐλπίδος κατάσχωμεν` | `ἐάνπερ ... μέχρι τέλους βεβαίαν κατάσχωμεν` | **PASS** — Omits `μέχρι τέλους βεβαίαν`; `𝔓¹³, 𝔓⁴⁶, B` vs. `ℵ, A, C, D, 𝔐` note verified. |
| **HEB 3:9–10** | `οὗ ἐπείρασαν οἱ πατέρες ὑμῶν ἐν δοκιμασίᾳ ...` / `τεσσεράκοντα ἔτη. Διὸ προσώχθισα τῇ γενεᾷ ταύτῃ` | `ἐπείρασάν με ... ἐδοκίμασάν με ... τεσσαράκοντα ἔτη` / `ἐκείνῃ` | **FIXED** — Refined `3:9` OLV phrasing and clarified in `exegetical_note` that SR-GNT omits explicit `με` (‘me’) after `ἐπείρασαν`. |
| **HEB 3:16** | Interrogative `Τίνες γὰρ ἀκούσαντες παρεπίκραναν; Ἀλλʼ οὐ πάντες ...;` | Indefinite `Τινὲς ... ἀλλ’ οὐ πάντες ...` | **PASS** — Interrogative pattern faithfully rendered in all 3 tiers and documented in `exegetical_note`. |
| **HEB 4:2** | Acc. pl. `συγκεκερασμένους` (`not united in faith with those who listened`) | RP Byz syncopated acc. pl. `συγκεκραμένους`; minority nom. sg. `συγκεκερασμένος` | **CRITICAL FIX** — Draft `exegetical_note` had **swapped manuscript witnesses** (listing `𝔓¹³, 𝔓⁴⁶` for the singular and `ℵ` for the plural). Corrected to accurately cite `𝔓¹³, 𝔓⁴⁶, A, B, C, D*, Ψ, 33, 1739` for plural `συγκεκερασμένους`, RP Byzantine `συγκεκραμένους`, and `ℵ` (with contracted `συγκεκραμένος` in some later minuscules/lectionaries/TR and Latin/Syriac reflections) for singular `συγκεκερασμένος`. |
| **HEB 5:12** | Enclitic indefinite `τινά` (`Acc-Sing-Masc`, ‘someone’) | Interrogative `τίνα` (`Acc-Plur-Neut`, ‘what things’) | **FIXED (note)** — Added explicit `(Acc-Sing-Masc)` clarification to `exegetical_note` matching SR-GNT parse. |
| **HEB 6:6** | `παραπεσόντας` (NT hapax, covenantal defection) + pres. ptc. `ἀνασταυροῦντας` | Verbal match (`byz_diff=False`) | **FIXED** — Strengthened OLV (`keep crucifying ... anew and exposing him to public mockery`) and tightened ODV (`crucify God’s Son anew and expose him to public shame`). |
| **HEB 7:11** | `ἐπʼ αὐτῆς νενομοθέτηται` (perf. pass.) | `ἐπʼ αὐτῇ νενομοθέτητο` (pluperf.) | **PASS** — `𝔓⁴⁶, ℵ, A, B, C, D*` vs. Byzantine accurately documented. |
| **HEB 7:14** | `περὶ ἱερέων οὐδέν` (`nothing about priests`) | `οὐδὲν περὶ ἱερωσύνης` (`nothing about priesthood`) | **PASS** — `𝔓⁴⁶, ℵ, A, B, C, D*` vs. Byzantine accurately documented. |
| **HEB 7:16** | `σαρκίνης` (material adj., ‘physical’) + perf. `γέγονεν` | `σαρκικῆς` (qualitative adj., ‘fleshly’) | **FIXED** — Updated ODV `became` → `has become` to preserve perfect aspect of `γέγονεν`; `𝔓⁴⁶, ℵ, A, B, C, D*` note verified. |
| **HEB 7:21** | Stops at `Σὺ ἱερεὺς εἰς τὸν αἰῶνα` | Adds `κατὰ τὴν τάξιν Μελχισεδέκ` | **PASS** — `𝔓⁴⁶, ℵ, B, C, 33, 81` vs. Byzantine accurately documented. |

---

## 3. Itemized Audit Log (All 33 Field Edits)

### Chapter 1 (`translations/nt/HEB/ch_01.json`)
- **`1:3` (`literary`):** `the Majesty on high,` → `the Majesty in the heights,`
  - *Rationale:* More literal to Greek plural `ἐν ὑψηλοῖς` and eliminates verbatim overlap with ESV/NRSV/NASB (`at the right hand of the Majesty on high`).
- **`1:10` (`literary`):** `and the heavens are the work of your hands.` → `and the heavens are the works of your hands.`
  - *Rationale:* Restores Greek plural `ἔργα` (`works`, matching OAV) and removes verbatim ESV echo (`the heavens are the work of your hands`).
- *(Sigla)* Upgraded `𝔓46` → `𝔓⁴⁶` in `exegetical_note` for `1:2, 3, 8, 12`.

### Chapter 2 (`translations/nt/HEB/ch_02.json`)
- **`2:1` (`literary`):** `lest we drift away.` → `lest we drift past it.`
  - *Rationale:* Honors the nautical `παρα-` prefix of `παραρυῶμεν` (‘drift/slip past’) and removes overlap with ESV/NASB (`drift away`).
- **`2:4` (`analytical`):** `bearing-witness-alongside [of] God` → `God bearing-witness-alongside`
  - *Rationale:* Grammatical fidelity — `τοῦ Θεοῦ` is the **subject** of the genitive absolute `συνεπιμαρτυροῦντος τοῦ Θεοῦ`, not an object (`[of] God`).
- **`2:13` (`exegetical_note`):** Appended: `SR-GNT and the Byzantine Majority Text agree verbally, differing only in quotation marks and capitalization.`
  - *Rationale:* Closes minor `has_byzantine_diff: true` apparatus documentation gap.
- **`2:14` (`dynamic`):** `mortal flesh and blood` → `mortal blood and flesh`
  - *Rationale:* Preserves SR-GNT’s distinctive reversed order `αἵματος καὶ σαρκός` across all 3 tiers.
- **`2:17` (`literary`):** `in all things before God,` → `in matters before God,`
  - *Rationale:* Greek `τὰ πρὸς τὸν Θεόν` lacks `all` (which echoed `κατὰ πάντα` earlier in the verse).
- *(Sigla)* Upgraded `𝔓46` → `𝔓⁴⁶` in `exegetical_note` for `2:7, 9, 14`.

### Chapter 3 (`translations/nt/HEB/ch_03.json`)
- **`3:9` (`literary`):** `where your ancestors put me to the test by scrutiny` → `where your ancestors tested me under scrutiny`
  - *Rationale:* Smoother, more natural poetic English.
- **`3:9` (`exegetical_note`):** Clarified that SR-GNT omits explicit `με` (‘me’) after `ἐπείρασαν` (implied from `τὰ ἔργα μου` in OLV/ODV and left unexpressed in OAV).
- **`3:12` (`literary`):** `Watch carefully, brothers and sisters, lest there ever be in any one of you an evil, unbelieving heart that turns away from the living God.` → `Keep watch, brothers and sisters, so that no evil, unbelieving heart is ever found in any of you, turning away from the living God.`
  - *Rationale:* Clean-room rewrite removing close structural echo of ESV (`Take care, brothers, lest there be in any of you an evil, unbelieving heart...`). Retains locked `brothers and sisters` and `turn away`.
- **`3:14` (`literary`):** `if indeed we hold our initial confidence firm to the very end,` → `if indeed we keep a firm hold on our first confidence until the end,`
  - *Rationale:* Clean-room rewrite removing close echo of ESV (`if indeed we hold our original confidence firm to the end`). Retains locked `confidence` (`ὑπόστασις`, cross-linked with `1:3` and `11:1`).
- **`3:19` (`literary`):** `So we see that they were unable to enter because of unbelief.` → `And so we see that their unbelief kept them from entering.`
  - *Rationale:* Clean-room rewrite removing verbatim ESV echo (`So we see that they were unable to enter because of unbelief.`).
- *(Sigla)* Upgraded `𝔓13`/`𝔓46` → `𝔓¹³`/`𝔓⁴⁶` in `exegetical_note` for `3:1, 2, 4, 6, 9, 10`.

### Chapter 4 (`translations/nt/HEB/ch_04.json`)
- **`4:1` (`analytical`):** `lest-ever, while-is-left-remaining a promise to-enter into his rest, should-seem any-one out-of you to-have-fallen-short.` → `lest-ever, [while] a promise is-left-remaining to-enter into his rest, anyone out-of you should-seem to-have-fallen-short.`
  - *Rationale:* Untangles over-hyphenated clause order while remaining transparent to Greek syntax.
- **`4:2` (`exegetical_note`):** Corrected swapped manuscript witness citations (`𝔓¹³, 𝔓⁴⁶, A, B, C, D*, Ψ, 33, 1739` for SR-GNT acc. pl. `συγκεκερασμένους`; RP Byzantine `συγκεκραμένους`; `ℵ` for nom. sg. `συγκεκερασμένος` with later contracted `συγκεκραμένος` / TR / Latin & Syriac echoes).
- **`4:4` (`literary`):** `For somewhere he has spoken concerning the seventh day in this way: ‘And God rested on the seventh day from all his works’;` → `For somewhere God has spoken of the seventh day like this: ‘And on the seventh day God rested from all his works’;`
  - *Rationale:* Clean-room rewrite eliminating close ESV echo (`For he has somewhere spoken of the seventh day in this way...`).
- **`4:12` (`dynamic`):** `sharper than any double-edged sword;` → `sharper than any two-edged blade;`
  - *Rationale:* Clean-room polish removing verbatim NIV phrasing (`sharper than any double-edged sword`).
- **`4:14` (`literary`):** `who has passed clean through the heavens` → `who has passed straight through the heavens`
  - *Rationale:* Replaces colloquial `clean through` with dignified literary cadence matching `OLV` register.
- **`4:16` (`dynamic`):** `and find grace to help us right at our moment of need.` → `and find grace ready to help us at the exact moment we need it.`
  - *Rationale:* Clean-room polish reducing overlap with NIV (`and find grace to help us in our time of need`).
- *(Sigla)* Upgraded `𝔓13`/`𝔓46` → `𝔓¹³`/`𝔓⁴⁶` in `exegetical_note` for `4:2, 3, 7, 15, 16`.

### Chapter 5 (`translations/nt/HEB/ch_05.json`)
- **`5:7` (`literary`):** `because of his reverent submission.` → `because of his godly reverence.`
  - *Rationale:* Clean-room rewrite eliminating verbatim NIV echo (`because of his reverent submission`).
- **`5:8` (`literary`):** `Although he was a Son, he learned obedience through the things he suffered;` → `Though he was a Son, he learned obedience from all that he suffered;`
  - *Rationale:* Clean-room polish reducing overlap with ESV (`Although he was a son, he learned obedience through what he suffered`).
- **`5:9` (`literary`):** `and having been made perfect, he became the source of eternal salvation for all who obey him,` → `and once brought to perfection, he became for all who obey him the source of eternal salvation,`
  - *Rationale:* Clean-room rewrite removing close ESV match while mirroring Greek word order (`πᾶσιν τοῖς ὑπακούουσιν αὐτῷ αἴτιος σωτηρίας αἰωνίου`) and keeping locked `perfection`, `eternal`, `salvation`.
- **`5:12` (`exegetical_note`):** Added `(Acc-Sing-Masc)` clarification for SR-GNT enclitic indefinite `τινά`.

### Chapter 6 (`translations/nt/HEB/ch_06.json`)
- **`6:1` (`dynamic`):** `elementary lessons about Christ` → `elementary message about Christ`
  - *Rationale:* Tighter alignment with locked glossary entry `λόγος` (`word / message`).
- **`6:4` (`literary`):** `For it is impossible, in the case of those who have once been enlightened, who have tasted the heavenly gift, who have become sharers in the Holy Spirit,` → `For it is impossible—for those once enlightened, who have tasted heaven’s gift and become partakers of the Holy Spirit,`
  - *Rationale:* **Major clean-room rewrite** breaking up a 16+ word near-verbatim overlap with ESV.
- **`6:6` (`literary`):** `and then have fallen away—to renew them again to repentance, since to their own ruin they crucify the Son of God afresh and hold him up to open contempt.` → `and then have fallen away—to renew them once more unto repentance, while to their own harm they keep crucifying the Son of God anew and exposing him to public mockery.`
  - *Rationale:* Clean-room rewrite + aspectual upgrade: `keep crucifying` faithfully conveys present participle `ἀνασταυροῦντας`, and `public mockery` vividly renders `παραδειγματίζοντας`. Retains locked `fallen away`.
- **`6:6` (`dynamic`):** `and then fall away completely—it is impossible to bring them back to repentance, since to their own ruin they crucify the Son of God again and expose him to open disgrace.` → `and then fall away completely—it is impossible to renew them to repentance, while they crucify God’s Son anew and expose him to public shame.`
  - *Rationale:* Tightens word ratio from `2.29x` down to `1.71x` while preserving impact and locked `fall away completely`.
- **`6:18` (`literary`):** `so that through two unchangeable things, in which it is impossible for God to lie, we who have fled for refuge might have strong encouragement to lay hold of the hope set before us.` → `so that through two unchangeable realities—in which God cannot possibly lie—we who have fled to refuge might hold powerful encouragement to seize the hope lying before us.`
  - *Rationale:* **Major clean-room rewrite** removing near-verbatim ESV overlap while preserving `πράγματα` (‘realities’) and `καταφυγόντες` (‘fled to refuge’).
- *(Sigla)* Upgraded `𝔓46` → `𝔓⁴⁶` in `exegetical_note` for `6:2, 10, 16, 18`.

### Chapter 7 (`translations/nt/HEB/ch_07.json`)
- **`7:16` (`dynamic`):** `one who became priest` → `one who has become priest`
  - *Rationale:* Preserves perfect active indicative aspect of `γέγονεν` across all 3 tiers.
- **`7:23` (`literary`):** `Now the former priests were many in number, because death prevented them from continuing in office;` → `And indeed, those earlier priests grew many in number, barred by death from remaining in service;`
  - *Rationale:* Clean-room rewrite removing close ESV overlap (`The former priests were many in number, because they were prevented by death from continuing in office`).
- **`7:24` (`literary`):** `but he, because he continues forever, holds a permanent priesthood.` → `yet he, because he abides forever, holds a priesthood that never passes to another.`
  - *Rationale:* Clean-room rewrite + lifts ratio from `0.77x` to `1.08x` while explicitly unfolding NT hapax `ἀπαράβατος` (‘non-transferable’).
- **`7:26` (`literary`):** `For it was indeed fitting that we should have such a high priest: holy, innocent, undefiled, separated from sinners, and exalted higher than the heavens.` → `Such a high priest indeed befitted us—holy, blameless, undefiled, set apart from sinners, and lifted higher than the heavens.`
  - *Rationale:* Clean-room rewrite removing near-verbatim ESV match and honoring Greek word order (`Τοιοῦτος γὰρ ἡμῖν καὶ ἔπρεπεν ἀρχιερεύς`).
- **`7:27` (`literary`):** `Unlike those high priests, he has no need day after day to offer up sacrifices, first for his own sins and then for those of the people; for this he did once for all when he offered up himself.` → `He stands under no daily obligation, as those high priests do, to offer up sacrifices first for his own sins and then for the people’s; this he accomplished once for all by offering up himself.`
  - *Rationale:* Clean-room rewrite eliminating close ESV overlap while preserving locked `high priests`, `sacrifices`, `sins`, and `once for all`.
- **`7:28` (`literary`):** `For the law appoints men in their weakness as high priests, but the word of the oath, which came later than the law, appoints a Son who has been made perfect forever.` → `For the law installs frail mortals as high priests; yet the word of the oath—spoken after the law—installs a Son made perfect forever.`
  - *Rationale:* **Critical clean-room rewrite** eliminating a **29/29-word verbatim ESV match** while preserving locked `law`, `high priests`, `word`, `Son`, `perfect`, and `forever`.
- *(Sigla)* Upgraded `𝔓46` → `𝔓⁴⁶` in `exegetical_note` for `7:4, 5, 6, 10, 11, 14, 16, 17, 21, 22, 26`.

---

## 4. Glossary Compliance Notes (`glossary_hebrews.json`)

Every occurrence of all locked lemmas present in `HEB 1–7` was programmatically scanned and manually inspected across all three tiers (`analytical`, `literary`, `dynamic`). Only three intentional idiomatic renderings deviated from strict substring matching, all authorized by Koine idiom / glossary notes:
- **`5:11` (`λόγος`):** OAV retains `word` (`much [is] to us the word`); OLV/ODV use natural idiom (`much to say` / `a great deal to say`).
- **`6:1` (`λόγος`):** ODV updated from `elementary lessons` → `elementary message` to stay closer to the locked glossary.
- **`7:5` (`υἱός` / `ἀδελφοί`):** ODV renders Semitic `υἱῶν Λευί` as `descendants of Levi`, and renders Levitical `τοὺς ἀδελφοὺς αὐτῶν` as `their brothers` (OAV), `their kindred` (OLV), and `their fellow Israelites` (ODV), exactly following the glossary policy for `7:5`.
- **Key Cross-Links Verified:**
  - `ὑπόστασις`: `substance` (OAV) / `being` (`1:3`) & `confidence` (`3:14`) (OLV) / `very being` (`1:3`) & `firm confidence` (`3:14`) (ODV); both notes cross-link `1:3`, `3:14`, and `11:1`.
  - `ἀδελφοί`: `brothers` (OAV) vs. inclusive `brothers and sisters` (OLV/ODV) at `2:11, 12, 17; 3:1, 12`.
  - `κρείττων / κρείσσων`: `better` / `superior` locked across `1:4; 6:9; 7:7, 19, 22`.
  - `κατάπαυσις`: `rest` locked across all 7 occurrences in `3:11, 18; 4:1, 3 bis, 5, 10, 11`.
  - `παρρησία`: `boldness` / `confidence` locked at `3:6; 4:16`.
  - `τελειόω / τέλειος`, `ἀρχιερεύς / ἱερεύς`, `διαθήκη` (`7:22`), `χαρακτήρ` (`1:3`), `ἀρχηγός` (`2:10`), `ἱλάσκομαι` (`2:17`), `ἐγγίζω` (`7:19`), `προσέρχομαι` (`4:16; 7:25`), `ἐφάπαξ` (`7:27`): **100% locked**.
