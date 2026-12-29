# Wave A2: Two-Stage Blind Back-Translation Audit — `1TH 1–5`, `2TH 1–3`, `PHM 1`, `1TI 1–6`

## Audit Scope & Methodology
- **Chapters audited (15):** `1TH 1–5`, `2TH 1–3`, `PHM 1`, `1TI 1–6` (`274` total verses: `1TH` 89, `2TH` 47, `PHM` 25, `1TI` 113).
- **Stage 1 (Strict Blind Pass):** Exported **only** `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 15 chapters without opening `data/nt/`, `analytical` (`OAV`), `CHARTER.md`, or `glossary_pauline.json`. Flagged ambiguities, grammatical breaks, punctuation errors, logical-connector drift, motif/glossary inconsistency, aspect/agency shifts, and potential copyrighted echoes purely as an English reader.
- **Stage 2 (SR-GNT Verification & Surgical Fix):** Checked every Stage-1 flag against raw SR-GNT Greek text (`data/nt/{BOOK}/ch_*.json`), Byzantine Majority readings, existing `analytical` tier and `exegetical_note` entries, `CHARTER.md`, and `data/nt/glossary_pauline.json`. Applied **only genuine, high-value surgical fixes**.

## Summary Totals
- **Field edits applied:** **24** (across **21** verses in **12** chapter files; `1TH 1`, `1TH 2`, and `1TI 4` required zero changes)
  - By tier: `OAV`: **1** | `OLV`: **19** | `ODV`: **4**
- **Breakdown by book:**
  - `1TH 1–5`: 5 field edits (5 verses)
  - `2TH 1–3`: 7 field edits (5 verses)
  - `PHM 1`: 2 field edits (2 verses)
  - `1TI 1–6`: 10 field edits (9 verses)
- **Automated Hard Gates (`export_nt.audit_chapter` + lock scan):**
  - Errors: **0** | Warnings: **0**
  - Single `[...]` brackets in `OLV`/`ODV`: **0**
  - Straight ASCII quotes (`'`, `"`): **0** (all tiers)
  - Unbalanced curly quotes (`‘ ’`, `“ ”`): **0** (depth-verified across `OAV`, `OLV`, `ODV`, and `exegetical_note`)
  - Stray markdown (`*`, `_`), spacing issues, or ASCII papyrus sigla: **0**

---

## Itemized Before/After Edit Log

### 1 Thessalonians (`1TH 1–5`) — 5 Edits

1. **`1TH 3:1` (`OLV`) — Clean-room / Idiom**
   - **SR-GNT:** `ηὐδοκήσαμεν καταλειφθῆναι ἐν Ἀθήναις μόνοι`
   - **Before:** `Therefore, when we could bear it no longer, we decided to be left behind at Athens alone,`
   - **After:** `Therefore, when we could bear it no longer, we resolved to be left alone in Athens,`
   - **Rationale:** Breaks verbatim ESV/KJV/NASB phrasing (`to be left behind at Athens alone`) and smooths the preposition while preserving passive `καταλειφθῆναι` and `μόνοι`.

2. **`1TH 4:1` (`OLV`) — Grammar / Syntax**
   - **SR-GNT:** `ἐρωτῶμεν ὑμᾶς καὶ παρακαλοῦμεν ἐν Κυρίῳ Ἰησοῦ, καθὼς παρελάβετε παρʼ ἡμῶν, τὸ πῶς δεῖ ὑμᾶς περιπατεῖν καὶ ἀρέσκειν Θεῷ (καθὼς καὶ περιπατεῖτε), ἵνα περισσεύητε μᾶλλον.`
   - **Before:** `Finally, then, brothers and sisters, we ask and urge you in the Lord Jesus: just as you received instruction from us on how you ought to walk and please God—just as indeed you are walking—so that you may abound still more.`
   - **After:** `Finally, then, brothers and sisters, we ask and urge you in the Lord Jesus that—just as you received instruction from us on how you ought to walk and please God, and indeed you are walking—you abound in it still more.`
   - **Rationale:** Repairs a broken anacoluthon after the colon where `we ask and urge you` lacked a completing verb clause before `so that you may abound still more`; aligns smoothly with the content `ἵνα` clause.

3. **`1TH 4:13` (`OLV`) — Clean-room**
   - **SR-GNT:** `Οὐ θέλομεν δὲ ὑμᾶς ἀγνοεῖν, ἀδελφοί, περὶ τῶν κοιμωμένων`
   - **Before:** `We do not want you to be uninformed, brothers and sisters, about those who are falling asleep, so that you do not grieve like the rest who have no hope.`
   - **After:** `We do not want you to remain unaware, brothers and sisters, about those who are falling asleep, so that you do not grieve like the rest who have no hope.`
   - **Rationale:** Breaks verbatim ESV/NIV/CSB phrasing (`We do not want you to be uninformed`) while preserving SR-GNT’s present passive participle `κοιμωμένων` (`are falling asleep`).

4. **`1TH 5:17` (`OLV`) — Consistency / Clean-room**
   - **SR-GNT:** `Ἀδιαλείπτως προσεύχεσθε.`
   - **Before:** `Pray without ceasing.`
   - **After:** `Pray unceasingly.`
   - **Rationale:** Harmonizes `ἀδιαλείπτως` with `unceasingly` in `1TH 1:2` and `2:13` and eliminates the verbatim KJV/ESV/NASB/NRSV echo `Pray without ceasing.`

5. **`1TH 5:23` (`ODV`) — Fidelity / Preposition**
   - **SR-GNT:** `ἐν τῇ παρουσίᾳ τοῦ Κυρίου ἡμῶν, Ἰησοῦ Χριστοῦ`
   - **Before:** `Now may the God of peace himself make you completely holy through and through, and may your whole being—spirit, soul, and body—be kept intact and blameless until the return of our Lord Jesus Christ.`
   - **After:** `Now may the God of peace himself make you completely holy through and through, and may your whole being—spirit, soul, and body—be kept intact and blameless at the return of our Lord Jesus Christ.`
   - **Rationale:** Matches `ἐν τῇ παρουσίᾳ` (`at the coming/return`) rather than shifting to `until`, aligning `ODV` with `OLV` (`at the coming`).

---

### 2 Thessalonians (`2TH 1–3`) — 7 Edits

6. **`2TH 1:5` (`OLV`) — Grammar / Voice**
   - **SR-GNT:** `ἔνδειγμα τῆς δικαίας κρίσεως τοῦ Θεοῦ, εἰς τὸ καταξιωθῆναι ὑμᾶς τῆς Βασιλείας τοῦ Θεοῦ`
   - **Before:** `This is clear evidence of the righteous judgment of God, meant to count you worthy of the kingdom of God, for which you are also suffering—`
   - **After:** `This is clear evidence of the righteous judgment of God, so that you may be counted worthy of the kingdom of God, for which you are also suffering—`
   - **Rationale:** Restores the passive voice of `εἰς τὸ καταξιωθῆναι ὑμᾶς`; `meant to count you worthy` falsely implied the *evidence* itself performs the action.

7. **`2TH 1:6` (`OLV`) — Logical Connector**
   - **SR-GNT:** `εἴπερ δίκαιον παρὰ Θεῷ`
   - **Before:** `if indeed it is right with God to repay affliction to those who afflict you,`
   - **After:** `since indeed it is right with God to repay affliction to those who afflict you,`
   - **Rationale:** Captures the assured rhetorical force of `εἴπερ` (`since indeed, as surely it is`) rather than skeptical modern English `if indeed`.

8. **`2TH 1:10` (`OAV`) — Accuracy / Aspect**
   - **SR-GNT:** `ὅταν ἔλθῃ … ἐν τῇ ἡμέρᾳ ἐκείνῃ`
   - **Before:** `whenever he comes to be glorified in his holy-ones and to be marveled-at among all those having-believed—because our testimony unto you was believed—on that day.`
   - **After:** `when he comes to be glorified in his holy-ones and to be marveled-at among all those having-believed—because our testimony unto you was believed—on that day.`
   - **Rationale:** `ὅταν ἔλθῃ` with `ἐν τῇ ἡμέρᾳ ἐκείνῃ` denotes a single definite eschatological event (`on that day`), not a habitual/recurring event implied by English `whenever`.

9. **`2TH 1:10` (`OLV`) — Accuracy / Aspect**
   - **SR-GNT:** `ὅταν ἔλθῃ … ἐν τῇ ἡμέρᾳ ἐκείνῃ`
   - **Before:** `whenever he comes to be glorified among his saints and wondered at among all who believed—for our testimony to you was believed—on that day.`
   - **After:** `when he comes to be glorified among his saints and wondered at among all who believed—for our testimony to you was believed—on that day.`
   - **Rationale:** Same fix in `OLV`, removing habitual `whenever` in favor of definite `when`.

10. **`2TH 2:7` (`OLV`) — Idiom / Clarity**
    - **SR-GNT:** `μόνον ὁ κατέχων ἄρτι, ἕως ἐκ μέσου γένηται`
    - **Before:** `For the mystery of lawlessness is already at work; only the one restraining right now remains until he is removed from the midst.`
    - **After:** `For the mystery of lawlessness is already at work; only the one restraining right now remains until he is removed from the scene.`
    - **Rationale:** Smooths stiff `removed from the midst` into natural literary English (`removed from the scene`) while avoiding the ESV/NIV/NRSV phrasing `out of the way`.

11. **`2TH 2:7` (`ODV`) — Fidelity / Agency**
    - **SR-GNT:** `μόνον ὁ κατέχων ἄρτι, ἕως ἐκ μέσου γένηται`
    - **Before:** `The secret power of lawlessness is already operating beneath the surface—it is simply being held in check by the one who currently restrains it, until he steps out of the way.`
    - **After:** `The secret power of lawlessness is already operating beneath the surface—it is simply being held in check by the one who currently restrains it, until he is cleared from the path.`
    - **Rationale:** Avoids prejudging `ἐκ μέσου γένηται` as voluntary self-withdrawal (`steps out of the way`).

12. **`2TH 3:10` (`OLV`) — Clean-room / Punctuation**
    - **SR-GNT:** `εἴ τις οὐ θέλει ἐργάζεσθαι, μηδὲ ἐσθιέτω.`
    - **Before:** `For even when we were with you, we used to give you this command: If anyone is unwilling to work, let him not eat.`
    - **After:** `For even when we were with you, we used to give you this command: ‘Whoever refuses to work must not eat.’`
    - **Rationale:** Breaks near-verbatim ESV/NASB/NRSV phrasing, adds curly single quotes around the cited rule matching `ODV`, and conveys the imperative force of `μηδὲ ἐσθιέτω`.

---

### Philemon (`PHM 1`) — 2 Edits

13. **`PHM 1:7` (`OLV`) — Glossary / Motif Consistency**
    - **SR-GNT:** `ὅτι τὰ σπλάγχνα τῶν ἁγίων ἀναπέπαυται διὰ σοῦ, ἀδελφέ.`
    - **Before:** `For I had great joy and encouragement from your love, because the affections of the saints have been refreshed through you, brother.`
    - **After:** `For I had great joy and encouragement from your love, because the hearts of the saints have been refreshed through you, brother.`
    - **Rationale:** Aligns `τὰ σπλάγχνα` with `heart` in `PHM 1:12` (`my very own heart`) and `1:20` (`refresh my heart`), restoring Paul’s triple-repetition inclusio across the letter.

14. **`PHM 1:15` (`OLV`) — Clarity / Lexical Accuracy**
    - **SR-GNT:** `Τάχα γὰρ διὰ τοῦτο, ἐχωρίσθη πρὸς ὥραν, ἵνα αἰώνιον αὐτὸν ἀπέχῃς,`
    - **Before:** `Perhaps for this very reason he was separated from you for a brief hour, so that you might hold him back forever—`
    - **After:** `Perhaps for this very reason he was separated from you for a brief while, so that you might regain him forever—`
    - **Rationale:** Fixes a severe English misreading (`hold him back` means restrain/prevent from leaving), accurately rendering commercial receipt verb `ἀπέχῃς` without ESV echo `have him back forever`, and smooths overly literal `πρὸς ὥραν`.

---

### 1 Timothy (`1TI 1–6`) — 10 Edits

15. **`1TI 1:9` (`OLV`) — Diction**
    - **SR-GNT:** `πατρολῴαις καὶ μητρολῴαις, ἀνδροφόνοις`
    - **Before:** `knowing that law is not set down for the righteous, but for the lawless and unruly, the ungodly and sinful, the unholy and profane, for killers of father or mother, for manslayers,`
    - **After:** `knowing that law is not set down for the righteous, but for the lawless and unruly, the ungodly and sinful, the unholy and profane, for killers of father or mother, for murderers,`
    - **Rationale:** Replaces archaic `manslayers` with clear, timeless English `murderers` for `ἀνδροφόνοις`.

16. **`1TI 2:9` (`OLV`) — Grammar / Syntax**
    - **SR-GNT:** `Ὡσαύτως γυναῖκας … κοσμεῖν ἑαυτάς`
    - **Before:** `Likewise that women should adorn themselves in respectable attire, with modesty and self-control—not with elaborate braids and gold or pearls or extravagant clothing,`
    - **After:** `Likewise, women should adorn themselves in respectable attire, with modesty and self-control—not with elaborate braids and gold or pearls or extravagant clothing,`
    - **Rationale:** Removes dangling `that` following the period at the end of v. 8 so v. 9 reads cleanly as a standalone English sentence.

17. **`1TI 3:5` (`OLV`) — Punctuation**
    - **SR-GNT:** `(εἰ δέ τις τοῦ ἰδίου οἴκου προστῆναι οὐκ οἶδεν, πῶς ἐκκλησίας Θεοῦ ἐπιμελήσεται;)`
    - **Before:** `(now if someone does not know how to guide his own household, how will he look after the church of God?)`
    - **After:** `(now if someone does not know how to guide his own household, how will he look after the church of God?).`
    - **Rationale:** Restores the missing closing period ending the sentence begun in v. 4 (matching `ODV` `?).`).

18. **`1TI 5:10` (`OLV`) — Grammar / Logic**
    - **SR-GNT:** `ἐν ἔργοις καλοῖς μαρτυρουμένη: εἰ ἐτεκνοτρόφησεν, εἰ ἐξενοδόχησεν, εἰ ἁγίων πόδας ἔνιψεν, εἰ θλιβομένοις ἐπήρκεσεν, εἰ παντὶ ἔργῳ ἀγαθῷ ἐπηκολούθησεν.`
    - **Before:** `well attested for noble deeds—whether she reared children, welcomed strangers, washed the saints’ feet, aided those in distress, and pursued every good work.`
    - **After:** `well attested for noble deeds: if she reared children, if she welcomed strangers, if she washed the saints’ feet, if she aided those in distress, and if she pursued every good work.`
    - **Rationale:** Fixes ungrammatical correlative `whether … and` (which falsely suggested disjunctive alternatives) to match Greek’s fivefold cumulative `εἰ` checklist while retaining clean-room diction and aorist verbs.

19. **`1TI 5:18` (`ODV`) — Clean-room**
    - **SR-GNT:** `“Βοῦν ἀλοῶντα οὐ φιμώσεις”`
    - **Before:** `For Scripture itself declares, ‘Do not muzzle an ox while it treads out the grain,’ and, ‘A worker deserves to be paid.’`
    - **After:** `For Scripture itself declares, ‘Never muzzle an ox while it is threshing grain,’ and, ‘A worker deserves to be paid.’`
    - **Rationale:** Eliminates near-verbatim ESV/NIV wording `Do not muzzle an ox while it treads out the grain` while maintaining vivid contemporary English.

20. **`1TI 5:20` (`OLV`) — Ambiguity / Attachment**
    - **SR-GNT:** `Τοὺς ἁμαρτάνοντας ἐνώπιον, πάντων ἔλεγχε, ἵνα καὶ οἱ λοιποὶ φόβον ἔχωσιν.`
    - **Before:** `Rebuke those who persist in sin before everyone, so that the rest too may have fear.`
    - **After:** `Those who persist in sin, rebuke before everyone, so that the rest too may have fear.`
    - **Rationale:** Resolves ambiguous modifier attachment (`persist in sin before everyone` read as public sin rather than public rebuke), matching Greek word order.

21. **`1TI 5:20` (`ODV`) — Ambiguity / Attachment**
    - **SR-GNT:** `Τοὺς ἁμαρτάνοντας ἐνώπιον, πάντων ἔλεγχε, ἵνα καὶ οἱ λοιποὶ φόβον ἔχωσιν.`
    - **Before:** `Rebuke those who persist in sin before the whole church, so that the rest will take warning and fear God.`
    - **After:** `When anyone persists in sin, rebuke them before the whole church, so that the rest will take warning and fear God.`
    - **Rationale:** Resolves the same ambiguous attachment in `ODV` so `before the whole church` unambiguously modifies `rebuke them`.

22. **`1TI 6:7` (`OLV`) — Logical Connector**
    - **SR-GNT:** `Οὐδὲν γὰρ εἰσηνέγκαμεν εἰς τὸν κόσμον, ὅτι οὐδὲ ἐξενεγκεῖν τι δυνάμεθα.`
    - **Before:** `For we brought nothing into the world, so that we can carry nothing out of it either.`
    - **After:** `For we brought nothing into the world—nor can we carry anything out of it.`
    - **Rationale:** Removes over-strong causal `so that` for terse SR-GNT `ὅτι` (the Byzantine clarifying variant `δῆλον ὅτι` is already documented in the exegetical note), presenting the parallel maxim cleanly without single brackets.

23. **`1TI 6:10` (`OLV`) — Clean-room**
    - **SR-GNT:** `Ῥίζα γὰρ πάντων τῶν κακῶν ἐστιν ἡ φιλαργυρία`
    - **Before:** `For loving money is a root of all kinds of evil; grasping after it, some have strayed from the faith and impaled themselves on many griefs.`
    - **After:** `For loving money is a root of evils of every kind; grasping after it, some have strayed from the faith and impaled themselves on many griefs.`
    - **Rationale:** Breaks ESV/NIV/NRSV echo `is a root of all kinds of evil` while preserving anarthrous `a root` and plural `τῶν κακῶν` (`evils`).

24. **`1TI 6:16` (`OLV`) — Idiom / Aspect**
    - **SR-GNT:** `ὃν εἶδεν οὐδεὶς ἀνθρώπων, οὐδὲ ἰδεῖν δύναται`
    - **Before:** `who alone holds immortality, living in unapproachable light—whom no mortal saw nor can ever see. To him belong honor and everlasting might. Amen.`
    - **After:** `who alone holds immortality, living in unapproachable light—whom no mortal ever saw nor can see. To him belong honor and everlasting might. Amen.`
    - **Rationale:** Smooths awkward bare English past `no mortal saw` to idiomatic `no mortal ever saw nor can see` (avoiding repeating `ever`) while preserving Greek aorist `εἶδεν`.

---

## Key Stage-1 Flags Confirmed Accurate (No Edit Needed)
- **`1TH 2:7` (`νήπιοι`):** Verified SR-GNT reads `νήπιοι` (`little children`), not Byzantine `ἤπιοι` (`gentle`); mixed metaphor retained faithfully.
- **`1TH 3:2` (`διάκονον`):** Verified SR-GNT reads `διάκονον τοῦ Θεοῦ` (not Byzantine `συνεργὸν ἡμῶν`).
- **`1TH 4:14` (`διὰ τοῦ Ἰησοῦ`):** Existing exegetical note explicitly documents that `OAV` attaches the phrase to `κοιμηθέντας` while `OLV` attaches it to `ἄξει`.
- **`1TH 5:4` (`ὡς κλέπτας`):** Verified SR-GNT accusative plural `κλέπτας` (`like thieves`, i.e., catching burglars off guard), accurately explained in note and disambiguated in `ODV`.
- **`1TH 5:28`, `PHM 1:25` (`Ἀμήν!`):** Verified present in SR-GNT; **`1TI 6:21`:** Verified SR-GNT reads `μεθʼ ὑμῶν` (plural `you all`, no `Ἀμήν`).
- **`2TH 1:8` (`Ἰησοῦ, Χριστοῦ`), `2TH 2:13` (`ἀπʼ ἀρχῆς`), `2TH 3:6` (`παρελάβοσαν`):** All match SR-GNT faithfully.
- **`1TI 1:1–2` (`Κυρίου`, no `ἡμῶν`), `1TI 2:6` (`καὶ μαρτύριον`), `1TI 2:7` (`ἐν γνώσει καὶ ἀληθείᾳ`!), `1TI 2:14` (perfect `γέγονεν`), `1TI 2:15` (`she … the childbearing … they`), `1TI 3:16` (`Ὃς`), `1TI 4:8` (SR-GNT quotation marks), `1TI 4:10` (`ἀγωνιζόμεθα`), `1TI 5:16` (`πιστὴ`), `1TI 6:3` (`προσέρχεται`), `1TI 6:8` (`ἀρκεσθησόμεθα`):** All verified exact against SR-GNT and thoroughly annotated.
