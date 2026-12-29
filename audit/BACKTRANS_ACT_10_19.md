# Wave D: Two-Stage Blind Back-Translation Audit — Acts 10–19 (`ACT 10–19`)

- **Scope:** `c:\documentary\open-bible\translations\nt\ACT\ch_10.json` – `ch_19.json` (10 chapters, 377 verses)
- **Method:** Strict Two-Stage Blind Back-Translation Audit
  - **Stage 1 (BLIND):** Extracted and read *only* `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) without consulting `data/nt/ACT/`, `analytical` (`OAV`), or `exegetical_note`. Flagged English awkwardness, internal lexical drift, ungrounded additions, punctuation/quote/bracket compliance, and narrative present-tense verbs.
  - **Stage 2 (Greek Verification & Surgical Fixes):** Cross-checked all 109 flagged verses—plus full automated scans of `exegetical_note`, glossary lemmas, and Greek historical presents—against SR-GNT tokens (`data/nt/ACT/ch_10.json`–`ch_19.json`), `OAV`, `exegetical_note`, `CHARTER.md`, and `data/nt/glossary_synoptics_acts.json`.
- **Total Exact Surgical Edits Applied:** **18** (17 translation-field edits + 1 `exegetical_note` lacuna-range correction, across 17 verses in 7 chapters)
- **Automated Verification (`export_nt.audit_chapter`):** **0 errors, 0 warnings** across all 10 chapters (`ACT 10`–`ACT 19`)

---

## Summary of Surgical Edits by Chapter

| Chapter | Edits | Fields Modified |
|---------|------:|-----------------|
| `ACT 10` | 4 | `literary` (3), `dynamic` (1) |
| `ACT 11` | 3 | `literary` (2), `dynamic` (1) |
| `ACT 12` | 3 | `dynamic` (3) |
| `ACT 13` | 2 | `dynamic` (2) |
| `ACT 14` | 0 | — |
| `ACT 15` | 1 | `exegetical_note` (1) |
| `ACT 16` | 1 | `dynamic` (1) |
| `ACT 17` | 0 | — |
| `ACT 18` | 0 | — |
| `ACT 19` | 4 | `dynamic` (3), `literary` (1) |
| **Total** | **18** | `literary`: **6**, `dynamic`: **11**, `exegetical_note`: **1** |

---

## Itemized Surgical Fixes

### 1. `ACT 10:13` (`literary`)
- **Before:** `And a voice came to him: ‘Rise, Peter; kill and eat!’`
- **After:** `And a voice came to him: ‘Rise, Peter; slaughter and eat!’`
- **Greek Rationale:** SR-GNT `Ἀναστάς, Πέτρε, θῦσον καὶ φάγε!` — `θῦσον` denotes ritual-dietary slaughter for food (cf. `OAV` and `10:13` note). Harmonizes `OLV` verbatim with `ACT 11:7` `OLV` (`slaughter and eat`).

### 2. `ACT 10:30` (`literary`)
- **Before:** `Cornelius replied, ‘Four days ago at this very hour, I was praying in my house at the ninth hour, and behold, a man in dazzling apparel stood before me`
- **After:** `Cornelius replied, ‘Four days ago up to this very hour, I was praying in my house at the ninth hour, and behold, a man in dazzling apparel stood before me`
- **Greek Rationale:** SR-GNT `Ἀπὸ τετάρτης ἡμέρας μέχρι ταύτης τῆς ὥρας, ἤμην τὴν ἐνάτην προσευχόμενος` — `μέχρι` means *up to / until*, not *at*; removes the redundant double `at … hour` phrasing while matching `OAV` (`until this hour`).

### 3. `ACT 10:43` (`literary`)
- **Before:** `All the prophets testify concerning him that every person who believes in him gains forgiveness of sins through his name.’`
- **After:** `All the prophets testify concerning him that every person who believes in him receives forgiveness of sins through his name.’`
- **Greek Rationale:** SR-GNT `ἄφεσιν ἁμαρτιῶν λαβεῖν … πάντα τὸν πιστεύοντα εἰς αὐτόν` — `λαμβάνω` means *receive* (matching `OAV` and `ODV`), fixing the awkward/misleading collocation *gains forgiveness*.

### 4. `ACT 10:46` (`dynamic`)
- **Before:** `For they heard them speaking in other tongues and praising the greatness of God. Then Peter responded,`
- **After:** `For they heard them speaking in tongues and praising the greatness of God. Then Peter responded,`
- **Greek Rationale:** SR-GNT `λαλούντων γλώσσαις` omits `ἑτέραις` (“other”), unlike `ACT 2:4` (`ἑτέραις γλώσσαις`). Removes the imported echo of Acts 2:4 and aligns with `OAV` and `OLV`.

### 5. `ACT 11:7` (`literary`)
- **Before:** `I also heard a voice saying to me, “Get up, Peter; slaughter and eat.”`
- **After:** `I also heard a voice saying to me, “Rise, Peter; slaughter and eat.”`
- **Greek Rationale:** Verbatim Greek match to `ACT 10:13` (`Ἀναστάς, Πέτρε, θῦσον καὶ φάγε`). Eliminates internal drift between `Rise` (`10:13`) and `Get up` (`11:7`).

### 6. `ACT 11:7` (`dynamic`)
- **Before:** `Then I heard a voice telling me, “Stand up, Peter—kill and eat!”`
- **After:** `Then I heard a voice telling me, “Get up, Peter—slaughter and eat!”`
- **Greek Rationale:** Verbatim Greek match to `ACT 10:13` (`Ἀναστάς, Πέτρε, θῦσον καὶ φάγε`). Aligns `ODV` with `ACT 10:13` `ODV` (`Get up, Peter! Slaughter and eat!`).

### 7. `ACT 11:9` (`literary`)
- **Before:** `A second time the voice answered from heaven, “What God has made clean, do not call profane.”`
- **After:** `A second time the voice answered from heaven, “What God has made clean, you must not call profane.”`
- **Greek Rationale:** SR-GNT `Ἃ ὁ Θεὸς ἐκαθάρισεν, σὺ μὴ κοίνου` includes emphatic `σὺ` (“you”), identical to `ACT 10:15`. Restores the dropped pronoun and harmonizes `11:9` `OLV` with `10:15` `OLV`.

### 8. `ACT 12:3` (`dynamic`)
- **Before:** `When Herod saw how much this pleased the Jewish leaders, he went further and had Peter arrested too.`
- **After:** `When Herod saw how much this pleased the Jewish people, he went further and had Peter arrested too.`
- **Greek Rationale:** SR-GNT `ἀρεστόν ἐστιν τοῖς Ἰουδαίοις` refers to popular favor in Jerusalem (not specifically “leaders”); aligns with `ACT 12:11` (`τοῦ λαοῦ τῶν Ἰουδαίων` = *Jewish crowd*) and `12:3` `exegetical_note`.

### 9. `ACT 12:4` (`dynamic`)
- **Before:** `Once Peter was captured, Herod threw him into prison under the watch of sixteen soldiers rotating in squads of four, planning to put him on public trial before the people once Passover ended.`
- **After:** `Once Peter was captured, Herod threw him into prison under the watch of sixteen soldiers rotating in squads of four, planning to bring him out publicly before the people once Passover ended.`
- **Greek Rationale:** SR-GNT `ἀναγαγεῖν αὐτὸν τῷ λαῷ` means *bring him up/out to the people*, without specifying “on public trial” (which also conflicted with `12:6` `ODV`’s former “for execution”).

### 10. `ACT 12:6` (`dynamic`)
- **Before:** `The very night before Herod planned to bring him out for execution, Peter was fast asleep between two soldiers, bound with two iron chains, while sentries stood watch outside the prison gate.`
- **After:** `The very night before Herod planned to bring him out publicly, Peter was fast asleep between two soldiers, bound with two iron chains, while sentries stood watch outside the prison gate.`
- **Greek Rationale:** SR-GNT `προσαγαγεῖν αὐτόν` means *bring him forward*, without stating “for execution”; eliminates the internal contradiction with `12:4`.

### 11. `ACT 13:12` (`dynamic`)
- **Before:** `When the governor saw what had happened, he put his trust in Christ, utterly amazed at the teaching about the Lord.`
- **After:** `When the governor saw what had happened, he came to believe, utterly amazed at the teaching about the Lord.`
- **Greek Rationale:** SR-GNT reads absolute `ἐπίστευσεν` followed by `ἐπὶ τῇ διδαχῇ τοῦ Κυρίου`; removes the ungrounded imported object `in Christ`.

### 12. `ACT 13:45` (`dynamic`)
- **Before:** `When the Jewish leaders saw the huge crowds, they were overcome with jealousy and began shouting down what Paul was saying with abusive insults.`
- **After:** `When the Jewish opponents saw the huge crowds, they were overcome with jealousy and began shouting down what Paul was saying with abusive insults.`
- **Greek Rationale:** SR-GNT reads `οἱ Ἰουδαῖοι` without specifying an office (`leaders` / `ἄρχοντες`); harmonizes `ODV` with `13:50`, `14:4`, and `14:19` (`Jewish opponents`).

### 13. `ACT 15:34` (`exegetical_note`)
- **Before:** `(note that 𝔓⁴⁵ is lacunose between 15:26 and 15:38 and thus not extant here)`
- **After:** `(note that 𝔓⁴⁵ is lacunose in 15:28–37 and thus not extant here)`
- **Greek/Manuscript Rationale:** `𝔓⁴⁵` (P. Chester Beatty I) is extant across `15:19–27` (resuming at `15:38`); tightens the lacuna span to `15:28–37`.

### 14. `ACT 16:34` (`dynamic`)
- **Before:** `He brought them upstairs into his home, set a meal before them, and celebrated joyfully with his entire household because they had come to believe in God.`
- **After:** `He brought them upstairs into his home, set a meal before them, and celebrated joyfully with his entire household because he had come to believe in God.`
- **Greek Rationale:** SR-GNT `πεπιστευκώς` is singular masculine nominative agreeing with the jailer as household head (matching `OAV`, `OLV`, and `16:34` `exegetical_note`).

### 15. `ACT 19:6` (`dynamic`)
- **Before:** `When Paul placed his hands on them, the Holy Spirit came upon them, and they began speaking in other languages and prophesying.`
- **After:** `When Paul placed his hands on them, the Holy Spirit came upon them, and they began speaking in tongues and prophesying.`
- **Greek Rationale:** SR-GNT `ἐλάλουν τε γλώσσαις` omits `ἑτέραις` (“other”); removes the imported Acts 2:4 echo and aligns `19:6` `ODV` with `10:46` `ODV` (`speaking in tongues`) and `OLV`.

### 16. `ACT 19:16` (`dynamic`)
- **Before:** `Then the man with the evil spirit sprang on them, overpowered the whole group, and thrashed them so violently that they ran screaming out of that house bruised, bleeding, and stripped of their clothes.`
- **After:** `Then the man with the evil spirit sprang on them, overpowered the whole group, and thrashed them so violently that they fled out of that house bruised, bleeding, and stripped of their clothes.`
- **Greek Rationale:** SR-GNT `ἐκφυγεῖν` (“fled out”) provides no basis for the cinematic addition `screaming`.

### 17. `ACT 19:18` (`dynamic`)
- **Before:** `Many of those who had already become believers came forward, openly confessing and renouncing their secret magical practices.`
- **After:** `Many of those who had already become believers came forward, openly confessing and renouncing their former magical practices.`
- **Greek Rationale:** SR-GNT `τὰς πράξεις αὐτῶν` does not state “secret”; aligns with `OLV` (`former practices`) while retaining contextually supported `magical` (cf. `19:18` note).

### 18. `ACT 19:27` (`literary`)
- **Before:** `And there is danger not only that this trade of ours may fall into disrepute, but also that the temple of the great goddess Artemis may count for nothing, and that she whom all Asia and the world worship may even be stripped of her majesty.’`
- **After:** `And there is danger not only that this trade of ours may fall into disrepute, but also that the temple of the great goddess Artemis may count for nothing, and that she whom all Asia and the inhabited world worship may even be stripped of her majesty.’`
- **Greek Rationale:** SR-GNT `ἡ οἰκουμένη` — aligns `19:27` `OLV` with every other `οἰκουμένη` in `ACT 10–19` `OLV` (`11:28`, `17:6`, `17:31`: `inhabited world`), preserving the distinction from `κόσμος` (`world`, `17:24`).

---

## Notable Blind-Audit Flags Confirmed Sound (No Edit Required)

- **`ACT 10:28` (`ODV`):** `against our Jewish custom` accurately reflects Second Temple halakhic convention behind `ἀθέμιτόν`, explicitly documented in the note; `OLV` retains literal `unlawful`.
- **`ACT 11:3` (`OLV`/`ODV`):** 3rd-person `He entered … and ate` correctly reflects SR-GNT (`Εἰσῆλθεν … καὶ συνέφαγεν`, `𝔓⁴⁵ 𝔓⁷⁴ ℵ* A B D`), vs. Byzantine 2nd-person `εἰσῆλθες … συνέφαγες`.
- **`ACT 11:20` (`ODV`):** `Greek-speaking non-Jews` is contextually justified in contrast to `μόνον Ἰουδαίοις` (v. 19) and transparently documented against SR-GNT `Ἑλληνιστάς`.
- **`ACT 12:15` (`ODV`):** `guardian angel` idiomatically unpacks `Ὁ ἄγγελός ἐστιν αὐτοῦ` per documented Second Temple context.
- **`ACT 12:25` (`OLV`/`ODV`):** Preserves SR-GNT/Byzantine `εἰς Ἰερουσαλήμ` via hyperbaton (`service to Jerusalem, they returned`).
- **`ACT 16:17` (`OAV`/`OLV`/`ODV`):** `δοῦλοι τοῦ Θεοῦ τοῦ Ὑψίστου` rendered `slaves` (`OAV`) and `servants` (`OLV`/`ODV`) strictly obeys `glossary_synoptics_acts.json` (“OAV locks ‘slave’ everywhere for historical clarity; OLV and ODV render ‘slave’ in literal master-slave and parabolic contexts and ‘servant’ (or ‘slave’) in covenantal self-designation before God”) and matches `ACT 2:18` and `ACT 4:29`.
- **`ACT 19:2` (`ODV`):** `we haven’t even heard that the Holy Spirit has been given!` reflects the eschatological-outpouring idiom of `οὐδʼ εἰ Πνεῦμα Ἅγιον ἔστιν` documented in the exegetical note; `OLV` preserves literal `whether there is a Holy Spirit`.
- **`ACT 19:40–41`:** SR-GNT appends `Καὶ ταῦτα εἰπὼν, ἀπέλυσεν τὴν ἐκκλησίαν` to v. 40, while Byzantine/English versification separates it as v. 41. Both `19:40` and bracketed `byzantine_only: true` `19:41` (`[[ ... ]]`) are intentionally retained and cross-referenced in their exegetical notes.

---

## Constraint, Apparatus & Glossary Verification Matrix

| Constraint / Check | Status | Details |
|--------------------|--------|---------|
| **`ACT 15:34` `[[ ... ]]` notice** | PASS | Preserved verbatim in all three tiers (`byzantine_only: false`). |
| **`ACT 19:41` `byzantine_only: true`** | PASS | Preserved inside `[[ ... ]]` across all three tiers (`byzantine_only: true`). |
| **`ACT 19:9, 23` `ὁδός`** | PASS | Capitalized as *the Way* across `OAV`, `OLV`, and `ODV`. |
| **Rule 1 (`OLV` narrative historical presents)** | PASS | All 9 Greek historical-present hits verified: narrative verbs (`10:11 θεωρεῖ` → `saw`, `10:27 εὑρίσκει` → `found`, `10:31 φησίν` → `said`, `12:8 λέγει` → `told`, `19:35 φησίν` → `said`) are past tense; direct speech (`13:25`, `19:38`) and timeless Scripture citations (`13:35`, `15:17`) remain present. |
| **Glossary: `ἱερόν` vs `ναός`** | PASS | `ναός` = `sanctuaries / shrines` (`17:24`, `19:24`); `ἱερόν` = `temple-complex / temple / temple grounds` (`19:27`). |
| **Glossary: `βασιλεία`, `εὐθύς`/`εὐθέως`, `δεῖ`, `ἰδού`, `Πνεῦμα Ἅγιον`, `δοῦλος`** | PASS | All occurrences checked and aligned with `glossary_synoptics_acts.json`. |
| **Quotes & Brackets** | PASS | 0 ASCII quotes, 0 unbalanced curly single/double quotes (chapter-level balance verified across all 3 tiers), 0 single `[...]` brackets in `OLV`/`ODV`, 0 double spaces or punctuation errors. |
| **`exegetical_note` hygiene** | PASS | 0 stray markdown `*italic*` spans (legitimate `syrʰ**` preserved at `10:25`); 0 ASCII papyrus sigla (`P##` / `𝔓##`); Codex `D` lacuna (`8:29–10:14`), Codex `C` lacuna (`16:37–20:10`), and `𝔓⁴⁵` lacunae accurately noted (with `15:34` tightened to `15:28–37`). |

---

## Automated Verification Results (`export_nt.audit_chapter`)

```text
ACT 10: 0 errors, 0 warnings
ACT 11: 0 errors, 0 warnings
ACT 12: 0 errors, 0 warnings
ACT 13: 0 errors, 0 warnings
ACT 14: 0 errors, 0 warnings
ACT 15: 0 errors, 0 warnings
ACT 16: 0 errors, 0 warnings
ACT 17: 0 errors, 0 warnings
ACT 18: 0 errors, 0 warnings
ACT 19: 0 errors, 0 warnings

TOTAL ACT 10-19: 0 errors, 0 warnings
```
