# Pass C: Two-Stage Blind Back-Translation Audit — Hebrews (`HEB` 1–2, 4, 7, 9–10)

**Date:** 2026-12-28  
**Scope:** Core doctrinal chapters of Hebrews (`HEB` 1, 2, 4, 7, 9, 10) — 143 verses across `OLV` (`literary`) and `ODV` (`dynamic`).  
**Protocol:**
- **Stage 1 (Blind):** Read `verse`, `literary`, and `dynamic` only (no Greek, no `analytical`, no glossary, no notes).
- **Stage 2 (Greek Verification & Surgical Fix):** Verified every Stage-1 flag against raw SR-GNT (`data/nt/HEB/ch_{01,02,04,07,09,10}.json`), `CHARTER.md`, `data/nt/glossary_hebrews.json`, and existing exegetical notes. Applied only genuine, high-value surgical fixes.
- **Pass B Lock Preserved:** `HEB 2:17 OLV` left untouched (`to make propitiation for the sins of the people`).
- **Hard Gates & Automated Audit:** `export_nt.audit_chapter` passed **0 errors, 0 warnings** across all 6 chapters; zero single `[...]` brackets, zero straight ASCII quotes, 100% balanced curly quotes in `OLV`/`ODV`.

---

## Summary Statistics

| Chapter | Verses Audited | Stage-1 Flags | Surgical Fixes Applied (fields) | `audit_chapter` Result |
|---|---:|---:|---:|---|
| `HEB 1` | 14 | 7 | 4 verses (`ODV`: 1:5, 1:7, 1:8, 1:12) | 0 errors, 0 warnings |
| `HEB 2` | 18 | 9 | 3 verses / 4 fields (`ODV`: 2:6, 2:8; `OLV`: 2:8, 2:18) | 0 errors, 0 warnings |
| `HEB 4` | 16 | 8 | 1 verse (`OLV`: 4:2) | 0 errors, 0 warnings |
| `HEB 7` | 28 | 9 | 2 verses / 4 fields (`OLV` & `ODV`: 7:26, 7:27) | 0 errors, 0 warnings |
| `HEB 9` | 28 | 10 | 2 verses (`ODV`: 9:22; `OLV`: 9:28) | 0 errors, 0 warnings |
| `HEB 10` | 39 | 12 | 7 verses (`OLV`: 10:1, 10:11, 10:14, 10:27, 10:35, 10:36, 10:39) | 0 errors, 0 warnings |
| **Total** | **143** | **55** | **19 verses / 22 field replacements** | **0 errors, 0 warnings** |

---

## Part 1: Applied Surgical Fixes (Before / After)

### HEB 1

- **1:5 (`ODV`) — NIV Echo & Lexical Softening (`γεγέννηκά σε`)**
  - *Stage-1 Flag:* `ODV` paraphrases `I have begotten you` as `today I have become your Father`, weakening royal begetting and echoing NIV verbatim.
  - *Stage-2 Verdict:* **FIXED** (`ODV`). Exact NIV wording replaced with clean-room `today I have fathered you`.
  - **Before:** `For did God ever say to any angel, ‘You are my Son; today I have become your Father’? Or again, ‘I will be his Father, and he will be my Son’?`
  - **After:**  `For did God ever say to any angel, ‘You are my Son; today I have fathered you’? Or again, ‘I will be his Father, and he will be my Son’?`

- **1:7 (`ODV`) — Catena Speaker Shift, `μὲν…δέ` Alignment & NIV Echo**
  - *Stage-1 Flag:* Switches speaker from `he`/`God` (1:5–6, 8, 13) to `Scripture says` and pluralizes `a flame of fire` to `flames of fire`.
  - *Stage-2 Verdict:* **FIXED** (`ODV`). SR-GNT has `λέγει` (same implicit subject: God) and singular `πυρὸς φλόγα`. Restored `he declares`, harmonized `μὲν…δέ` with 1:8 (`Concerning the angels`), and restored singular `a flame of fire`.
  - **Before:** `Of the angels Scripture says, ‘He turns his angels into winds and his ministering servants into flames of fire.’`
  - **After:**  `Concerning the angels he declares, ‘He turns his angels into winds and his ministering servants into a flame of fire.’`

- **1:8 (`ODV`) — `μὲν…δέ` Parallelism & `αὐτοῦ` Pronoun Smoothness**
  - *Stage-1 Flag:* Direct-addressee framing (`Yet to the Son`) sharpens the third-person shift `his royal reign` in 1:8b.
  - *Stage-2 Verdict:* **FIXED** (`ODV`). Aligns `πρὸς μὲν… πρὸς δέ` cleanly with 1:7 and keeps the authentic Alexandrian `αὐτοῦ` (`𝔓⁴⁶, ℵ, B`) reading natural.
  - **Before:** `Yet to the Son he declares, ‘Your throne, O God, stands forever and ever, and the scepter of uprightness is the scepter of his royal reign.`
  - **After:**  `Yet concerning the Son he declares, ‘Your throne, O God, stands forever and ever, and the scepter of uprightness is the scepter of his royal reign.`

- **1:12 (`ODV`) — Register Mismatch (`ἀλλαγήσονται`)**
  - *Stage-1 Flag:* `swapped out` feels overly colloquial inside a solemn Ps 102 citation.
  - *Stage-2 Verdict:* **FIXED** (`ODV`). Elevated to dignified contemporary diction (`replaced`).
  - **Before:** `and you will roll them up like a cloak; like a garment they will be swapped out. Yet you are always the same, and your years will never run out.’`
  - **After:**  `and you will roll them up like a cloak; like a garment they will be replaced. Yet you are always the same, and your years will never run out.’`

### HEB 2

- **2:6 (`ODV`) — Cross-Verse Pronoun Number Mismatch**
  - *Stage-1 Flag:* Uses plural `them… them` in 2:6 while 2:7–8 immediately switch to singular `him… him… his`.
  - *Stage-2 Verdict:* **FIXED** (`ODV`). Restored singular `him… him` matching Greek `αὐτοῦ… αὐτόν` and `OLV`.
  - **Before:** `Rather, there is a passage where Scripture solemnly testifies: ‘What is a mere human being, that you keep them in mind, or a mortal child, that you watch over them?`
  - **After:**  `Rather, there is a passage where Scripture solemnly testifies: ‘What is a mere human being, that you keep him in mind, or a mortal child, that you watch over him?`

- **2:8 (`OLV`) — Redundant Temporal Phrasing (`Νῦν δὲ οὔπω`)**
  - *Stage-1 Flag:* `Yet right now we do not yet` reads slightly redundant.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Tightened to `Yet now we do not yet`.
  - **Before:** `setting all things in subjection beneath his feet.’ For in placing all things under him, God left nothing unsubjected to him. Yet right now we do not yet see all things placed under his sway.`
  - **After:**  `setting all things in subjection beneath his feet.’ For in placing all things under him, God left nothing unsubjected to him. Yet now we do not yet see all things placed under his sway.`

- **2:8 (`ODV`) — Broken Pronoun Chain & Premature Narrowing**
  - *Stage-1 Flag:* Jumps from `him` (2:7) to `humanity’s authority` / `that rule` and back to `his control` (2:8b).
  - *Stage-2 Verdict:* **FIXED** (`ODV`). Restored `his authority` / `his rule` to preserve Greek `αὐτῷ` and the seamless pivot from Ps 8 to Jesus in 2:9.
  - **Before:** `and put everything in subjection beneath his feet.’ Now in placing everything under humanity’s authority, God left nothing outside that rule. Yet as we look around right now, we do not yet see everything placed under his control.`
  - **After:**  `and put everything in subjection beneath his feet.’ Now in placing everything under his authority, God left nothing outside his rule. Yet as we look around right now, we do not yet see everything placed under his control.`

- **2:18 (`OLV`) — Near-Verbatim ESV Echo & Awkward `For because`**
  - *Stage-1 Flag:* `For because` reads awkwardly and closely echoes ESV (`For because he himself has suffered when tempted, he is able to help those who are being tempted`).
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Clean-room rendering of `Ἐν ᾧ γὰρ πέπονθεν αὐτὸς πειρασθείς` keeping `γάρ` and perfect aspect `has suffered`.
  - **Before:** `For because he himself has suffered when tested, he is able to aid those who are being tested.`
  - **After:**  `For since he himself has suffered through testing, he is able to aid those who are being tested.`

### HEB 4

- **4:2 (`OLV`) — Clean-Room Separation from ESV (`συγκεκερασμένους`)**
  - *Stage-1 Flag:* Verify accusative plural reading vs. singular variant; check near-verbatim overlap with ESV (`united by faith with those who listened`).
  - *Stage-2 Verdict:* **FIXED** (`OLV`). SR-GNT accusative plural `συγκεκερασμένους` (`𝔓¹³, 𝔓⁴⁶, A, B, C, D*`) is confirmed and accurately represented; swapped `united` → `joined` to preserve exact sense while breaking ESV wording overlap.
  - **Before:** `For indeed we have had good news proclaimed to us, just as they did; yet the message they heard did not profit them, because they were not united in faith with those who listened.`
  - **After:**  `For indeed we have had good news proclaimed to us, just as they did; yet the message they heard did not profit them, because they were not joined in faith with those who listened.`

### HEB 7

- **7:26 (`OLV` & `ODV`) — Dropped `γάρ` & Archaic `befitted`**
  - *Stage-1 Flag:* `befitted` feels archaic; both tiers omit the causal connection from 7:25.
  - *Stage-2 Verdict:* **FIXED** (`OLV` & `ODV`). Greek opens `Τοιοῦτος γὰρ ἡμῖν καὶ ἔπρεπεν ἀρχιερεύς`. Restored `For` in both tiers and aligned `OLV` with `2:10` (`fitting`), avoiding ESV wording.
  - **Before (`OLV`):** `Such a high priest indeed befitted us—holy, blameless, undefiled, set apart from sinners, and lifted higher than the heavens.`
  - **After (`OLV`):**  `For such a high priest was truly fitting for us—holy, blameless, undefiled, set apart from sinners, and lifted higher than the heavens.`
  - **Before (`ODV`):** `Such a high priest truly meets our deepest need—one who is holy, blameless, unstained, set apart from sinners, and exalted above the highest heavens.`
  - **After (`ODV`):**  `For such a high priest truly meets our deepest need—one who is holy, blameless, unstained, set apart from sinners, and exalted above the highest heavens.`

- **7:27 (`OLV` & `ODV`) — Doctrinally Hazardous Pronoun (`his own sins`) & Dropped `γάρ`**
  - *Stage-1 Flag:* `first for his own sins and then for the people’s; this he accomplished` risks suggesting Jesus offered for *his own* sins; `OLV` drops `γάρ`.
  - *Stage-2 Verdict:* **FIXED** (`OLV` & `ODV`). Greek compares Jesus with plural `ὥσπερ οἱ ἀρχιερεῖς` (`ὑπὲρ τῶν ἰδίων ἁμαρτιῶν`) and continues `τοῦτο γὰρ ἐποίησεν ἐφάπαξ`. Changing `his own sins` → `their own sins` fixes plural agreement and removes the doctrinal hazard; restored `for` (`γάρ`) in `OLV`.
  - **Before (`OLV`):** `He stands under no daily obligation, as those high priests do, to offer up sacrifices first for his own sins and then for the people’s; this he accomplished once for all by offering up himself.`
  - **After (`OLV`):**  `He stands under no daily obligation, as those high priests do, to offer up sacrifices first for their own sins and then for the people’s; for he did this once for all by offering up himself.`
  - **Before (`ODV`):** `Unlike the other high priests, he does not need to offer sacrifices day after day, first for his own sins and then for the sins of the people. He accomplished this once for all time when he offered up himself.`
  - **After (`ODV`):**  `Unlike the other high priests, he does not need to offer sacrifices day after day, first for their own sins and then for the sins of the people. He did this once for all time when he offered up himself.`

### HEB 9

- **9:22 (`ODV`) — Verbatim Modern-Bible Echo & Unattested `of sins`**
  - *Stage-1 Flag:* `without the shedding of blood there is no forgiveness of sins` adds `of sins` and matches ESV/NIV/NASB/NRSV verbatim.
  - *Stage-2 Verdict:* **FIXED** (`ODV`). Greek reads `χωρὶς αἱματεκχυσίας, οὐ γίνεται ἄφεσις` (no `ἁμαρτιῶν`). Removed `of sins` and used clean-room `without the pouring out of blood, there is no forgiveness`.
  - **Before:** `In fact, under the Mosaic law almost everything is purified with blood, and without the shedding of blood there is no forgiveness of sins.`
  - **After:**  `In fact, under the Mosaic law almost everything is purified with blood, and without the pouring out of blood, there is no forgiveness.`

- **9:28 (`OLV`) — Doctrinally Hazardous `free of sin` (`χωρὶς ἁμαρτίας`)**
  - *Stage-1 Flag:* `will be seen a second time—free of sin—by those who earnestly watch for him` could imply Christ was *not* free of sin the first time, or ambiguously modify the watchers.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Restored literal `apart from sin` (matching `4:15 OLV`, `9:28 OAV`, and the exegetical note) and `will appear … to` for `ὀφθήσεται`, staying clean-room against NIV/ESV.
  - **Before:** `so too Christ, once offered up to carry the sins of many, will be seen a second time—free of sin—by those who earnestly watch for him, bringing salvation.`
  - **After:**  `so too Christ, once offered up to carry the sins of many, will appear a second time—apart from sin—to those who earnestly watch for him, bringing salvation.`

### HEB 10

- **10:1 (`OLV`) — Doublet for `εἰκόνα` & Dangling Plural `they`**
  - *Stage-1 Flag:* `the very substance and likeness of the realities` is a doublet; `with the same sacrifices offered year after year without ceasing, they` leaves plural `they` without an antecedent.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Aligned single noun `image` with `OAV` (`εἰκόνα`, avoiding ESV/NRSV `form`) and surfaced `they offer` directly before `they can never` to track Greek `ἃς προσφέρουσιν … οὐδέποτε δύνανται`.
  - **Before:** `For the law possesses only a shadow of the coming good things, not the very substance and likeness of the realities; with the same sacrifices offered year after year without ceasing, they can never make perfect those who draw near.`
  - **After:**  `For the law possesses only a shadow of the coming good things, not the very image of the realities; year after year, with the same sacrifices they offer continually, they can never make perfect those who draw near.`

- **10:11 (`OLV`) — Dropped `Καί`**
  - *Stage-1 Flag:* Missing opening conjunction linking back to 10:10 and setting up `μὲν… δέ` with 10:12.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Restored opening `And`.
  - **Before:** `Every priest stands day after day at his service, offering again and again the same sacrifices, which can never strip away sins.`
  - **After:**  `And every priest stands day after day at his service, offering again and again the same sacrifices, which can never strip away sins.`

- **10:14 (`OLV`) — Glossary Drift on `τετελείωκεν`**
  - *Stage-1 Flag:* Switches unexpectedly from `make perfect` / `made perfect` (`7:19, 7:28, 9:9, 10:1`) to `brought to completion`.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Restored `has perfected` to keep the `τελειόω` chain audible and match the `10:14` exegetical note (`locked τελειόω`), while keeping `with one offering … being made holy` distinct from ESV.
  - **Before:** `For with one offering he has brought to completion for all time those who are being made holy.`
  - **After:**  `For with one offering he has perfected for all time those who are being made holy.`

- **10:27 (`OLV`) — Awkward Literalism (`zealous fire`)**
  - *Stage-1 Flag:* `a zealous fire` sounds unnatural in English.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Rendered `πυρὸς ζῆλος` naturally and accurately as `a fiery zeal`, preserving `ζῆλος` while avoiding ESV's `fury of fire`.
  - **Before:** `but only a fearful expectation of judgment and ‘a zealous fire poised to devour the adversaries.’`
  - **After:**  `but only a fearful expectation of judgment and ‘a fiery zeal poised to devour the adversaries.’`

- **10:35 (`OLV`) — Over-Intensified Prohibitive (`Μὴ ἀποβάλητε`)**
  - *Stage-1 Flag:* `never discard` slightly over-intensifies the standard aorist prohibition.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Tightened to `do not discard`.
  - **Before:** `Therefore never discard your boldness, for it holds a vast reward.`
  - **After:**  `Therefore do not discard your boldness, for it holds a vast reward.`

- **10:36 (`OLV`) — Dropped `γάρ` (Found by Both Blind & Automated Connector Scan)**
  - *Stage-1 Flag:* Lacks explicit causal link grounding the exhortation in 10:35.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Restored `For` (`Ὑπομονῆς γὰρ ἔχετε χρείαν`).
  - **Before:** `You have need of endurance, so that once you have carried out God’s will, you may carry off the promise.`
  - **After:**  `For you have need of endurance, so that once you have carried out God’s will, you may carry off the promise.`

- **10:39 (`OLV`) — Phantom Noun `spirit`**
  - *Stage-1 Flag:* `of the spirit that shrinks back` injects an unattested `spirit` noun into a book where `πνεῦμα` is a major theological term.
  - *Stage-2 Verdict:* **FIXED** (`OLV`). Removed `spirit` and preserved the balanced genitive-of-characteristic structure `ὑποστολῆς … πίστεως` without echoing ESV.
  - **Before:** `Yet we are not of the spirit that shrinks back into ruin, but of faith that keeps the soul safe.`
  - **After:**  `Yet we are not of a shrinking back that ends in ruin, but of faith that keeps the soul safe.`

---

## Part 2: Verified Stage-1 Flags Kept As-Is (No Fix Needed)

- **1:2 (`ODV` `his Son`, `universe`):** Natural `ODV` phrasing; `OLV` rightly preserves anarthrous `a Son`; `universe` explicitly authorized by `glossary_hebrews.json` for `τοὺς αἰῶνας` in 1:2, 11:3.
- **1:3 (`OLV`/`ODV` `his power` / `outshining radiance` / `exact imprint`):** Greek `αὐτοῦ` is genuinely ambiguous between Father and Son; `exact imprint` locked by glossary; phrasing is clean-room.
- **1:6 (`OLV` `And again, when…`):** Standard catena reading of `Ὅταν δὲ πάλιν`, with alternative placement documented in note.
- **1:8 (`OLV`/`ODV` `his kingdom` / `his royal reign`):** Authentic SR-GNT Alexandrian third-person shift `αὐτοῦ` (`𝔓⁴⁶, ℵ, B`), documented against Byzantine `σου`.
- **1:9 (`OLV` `God, your God`):** Accurate to Ps 45:7 LXX (`ὁ Θεός, ὁ Θεός σου`).
- **1:13 (`OLV` `And to which…`):** Accurate rendering of `Πρὸς τίνα δὲ` continuing the catena.
- **2:4 (`OLV`/`ODV` `his own will` / `he willed`):** Preserves genuine Greek ambiguity of `αὐτοῦ` between God and the Holy Spirit.
- **2:9 (`OLV`/`ODV` `by the grace of God`, clause order):** SR-GNT reads `χάριτι Θεοῦ` (`𝔓⁴⁶, ℵ, A, B, C, D, 𝔐`; minority `χωρὶς θεοῦ` documented in note). Placement of `ὅπως` follows Greek syntax faithfully.
- **2:14 (`OLV` `blood and flesh`):** Preserves marked Greek order `αἵματος καὶ σαρκός`.
- **2:16 (`OLV` `grasps to aid` ×2):** Faithfully reflects repeated `ἐπιλαμβάνεται` with clean-room diction.
- **2:17 (`OLV` Pass B Lock):** Preserved verbatim — `to make propitiation for the sins of the people`. `ODV` (`making atonement to wipe away the sins of the people`) already clean-room against NIV.
- **4:1 (`OLV` `let us… any one of you`):** Exact match to Greek switch `Φοβηθῶμεν … τις ἐξ ὑμῶν`.
- **4:3 (`OLV` `are entering`):** Preserves present indicative `Εἰσερχόμεθα` and literal `καθὼς εἴρηκεν`.
- **4:7–8 (`ODV` `centuries later`):** Valid idiomatic unpacking of `μετὰ τοσοῦτον χρόνον` / `μετὰ ταῦτα`.
- **4:10 (`OLV` `has also rested`):** Preserves aorist gnomic/aspectual `κατέπαυσεν`.
- **4:11 (`ODV` `Israel’s pattern`):** Helpful contemporary clarification of `τῷ αὐτῷ … ὑποδείγματι`.
- **4:15 (`OLV` `after our own likeness`):** Natural literary rendering of `καθʼ ὁμοιότητα`.
- **7:1 (`ODV` omitted `For`):** Acceptable smooth chapter opening; `OLV` preserves `For`.
- **7:2–3 (`ODV` `plunder`, `no recorded`, `portrayed like`):** Sound idiomatic explication matching the Genesis context and `ἀφωμοιωμένος`.
- **7:10 (`OLV` `when Melchizedek met him`):** Ambiguity inherent in Greek `αὐτῷ` (with `ancestor` as immediate masculine antecedent); `ODV` already disambiguates (`Abraham`).
- **7:15 (`OLV` `if another priest arises`):** Matches conditional `εἰ` faithfully.
- **7:20–22 (`OLV` correlative sentence):** Cleanly preserves `καθʼ ὅσον … κατὰ τοσοῦτο`.
- **7:25 (`ODV` `completely and forever`):** Authorized dual sense of `εἰς τὸ παντελές` (cf. `glossary_hebrews.json`).
- **9:4 (`OLV` `golden altar of incense`):** Standard rendering of `θυμιατήριον`.
- **9:6–8 (`OLV` `outer tent` / `first tent` / `sanctuary`):** Matches `τὴν πρώτην σκηνήν` and locked `τὰ ἅγια` glossary policy.
- **9:11 (`OLV`/`ODV` `good things that have now come into being`):** Confirmed SR-GNT reading `τῶν γενομένων ἀγαθῶν` (`𝔓⁴⁶, B, D*, 1739`), contrasted with Byzantine `μελλόντων` in note.
- **9:14 (`OLV`/`ODV` `your conscience`):** Confirmed SR-GNT reading `ὑμῶν` (`ℵ, A, D*, 𝔐`).
- **9:15–18 (`OLV`/`ODV` `covenant` ↔ `will [and testament]` ↔ `covenant`):** Explicitly locked pivot in `glossary_hebrews.json` reflecting the Hellenistic legal wordplay on `διαθήκη`.
- **9:23 (`OLV` `better sacrifices`):** Preserves rhetorical plural `κρείττοσι θυσίαις`.
- **10:5 (`ODV` `Christ`), 10:12 (`ODV` `valid for all time`):** Clear contemporary unpacking; `10:12` note explains the ambiguity of `εἰς τὸ διηνεκές`.
- **10:25 (`OLV` `as you watch`):** Matches Greek shift to 2nd-plural `βλέπετε`.
- **10:29 (`OLV` `by which he was sanctified`):** Greek grammar (`ὁ … ἡγιάσθη`) explicitly points to the apostate covenant member; note clarifies clearly.
- **10:30–31 (`OLV`):** Public-domain / traditional liturgical renderings of Deut 32:35–36 and `Φοβερὸν τὸ ἐμπεσεῖν`.
- **10:34 (`OLV`/`ODV` `those in prison`):** Confirmed SR-GNT reading `τοῖς δεσμίοις` (`𝔓⁴⁶, A, D*`).

---

## Final Verification

```text
HEB 01: ([], [])  -> 0 errors, 0 warnings
HEB 02: ([], [])  -> 0 errors, 0 warnings
HEB 04: ([], [])  -> 0 errors, 0 warnings
HEB 07: ([], [])  -> 0 errors, 0 warnings
HEB 09: ([], [])  -> 0 errors, 0 warnings
HEB 10: ([], [])  -> 0 errors, 0 warnings
PASS B LOCK CONFIRMED: HEB 2:17 OLV contains 'to make propitiation for the sins of the people'
HARD GATES CONFIRMED: 0 single brackets, 0 ASCII quotes, 100% balanced curly quotes
```
