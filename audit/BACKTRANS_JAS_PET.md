# Wave A2: Two-Stage Blind Back-Translation Audit — `JAS 1–5`, `1PE 1–5`, `2PE 1–3`

- **Scope:** 13 chapters (`JAS 1–5`, `1PE 1–5`, `2PE 1–3`)
- **Methodology:**
  1. **Stage 1 (Blind English Read):** Read `literary` (`OLV`) and `dynamic` (`ODV`) only, without consulting `data/nt/` or `analytical` (`OAV`), flagging ambiguous/dangling pronouns, doctrinal over-reads, logical-connector drift, verbal-aspect flattening, register slips, awkward phrasing, and clean-room echoes of copyrighted/traditional modern Bibles.
  2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Verified every Stage-1 flag against raw SR-GNT Greek tokens (`data/nt/{BOOK}/ch_*.json`), `CHARTER.md`, `data/nt/glossary_general.json`, and existing exegetical notes. Applied **only genuine, high-value surgical fixes** directly to `translations/nt/{BOOK}/ch_*.json`.
- **Total Surgical Edits Applied:** **29 tier-level edits** across **28 verses** (26 `OLV` edits, 3 `ODV` edits) covering all 13 chapters.
- **Validation Gates:**
  - `export_nt.audit_chapter` (13/13 chapters): **0 errors, 0 warnings**
  - Single `[...]` brackets in `OLV`/`ODV`: **0**
  - Straight ASCII quotes (`'`/`"`): **0**
  - Unbalanced curly quotes (`‘ ’` / `“ ”`): **0** (multi-verse quotes balanced across `1PE 1:24–25` and `1PE 3:10–12`)
  - Stray markdown italics / underscores / double spaces / leading or trailing spaces / ASCII papyrus sigla: **0**

---

## Pass B Locks Preserved (Untouched)

- **`JAS 2:8` (Lev 19:18):** OLV `‘You shall love your neighbor as yourself,’` / ODV `‘Love your neighbor as yourself’` — **preserved verbatim.**
- **`JAS 2:23` (Gen 15:6):** OLV `‘Abraham believed God, and it was credited to him as righteousness,’` / ODV `‘Abraham put his trust in God, and God credited it to him as righteousness,’` — **preserved verbatim.**
- **`1PE 2:7` (Ps 118:22):** OLV `‘The stone the builders rejected has become the cornerstone,’` / ODV `‘The very stone the builders discarded has become the chief cornerstone,’` — **preserved verbatim.**

---

## Itemized Before/After Surgical Edits (29 Edits)

### James (`JAS 1–5`) — 12 Edits

| Ref | Tier | Category | SR-GNT Basis / Rationale | Before | After |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `JAS 1:12` | `OLV` | Dangling pronoun / SR-GNT variant safety | SR-GNT omits Byz `ὁ κύριος` (`ὃν ἐπηγγείλατο τοῖς ἀγαπῶσιν αὐτόν`). Bare `he` had no noun antecedent in vv. 8–12; `God` resolves cleanly without conflating Byz `ὁ κύριος` (matching `ODV`). | `...that he promised to those who love him.` | `...that God promised to those who love him.` |
| `JAS 2:20` | `OLV` | Dropped particle & lexical precision | `Θέλεις δὲ γνῶναι`: restores dropped `δὲ` (`Now`) and tightens supplied `proof` to exact `to know` (`γνῶναι`). | `Do you want proof, you empty person, that faith apart from works is barren?` | `Now do you want to know, you empty person, that faith apart from works is barren?` |
| `JAS 3:6` | `OLV` | Unattested / tautologous modifier | `τὸν τροχὸν τῆς γενέσεως`: removes unattested `rolling`. | `...igniting the rolling wheel of existence, and itself ignited by Gehenna.` | `...igniting the wheel of existence, and itself ignited by Gehenna.` |
| `JAS 3:18` | `OLV` | Clean-room echo | Breaks near-verbatim KJV/NKJV/RSV string (`the fruit of righteousness is sown in peace by those who make peace`) while keeping every exact Greek term (`καρπὸς δὲ δικαιοσύνης ἐν εἰρήνῃ σπείρεται τοῖς ποιοῦσιν εἰρήνην`). | `And the fruit of righteousness is sown in peace by those who make peace.` | `And in peace the fruit of righteousness is sown by those who make peace.` |
| `JAS 4:6` | `OLV` | Dangling pronoun | `Διὸ λέγει`: `it says` immediately followed `he gives`. Replacing `it` with `Scripture` disambiguates the subject cleanly. | `Yet he gives all the more grace. Therefore it says, ‘God opposes the proud, but gives grace to the humble.’` | `Yet he gives all the more grace. Therefore Scripture says, ‘God opposes the proud, but gives grace to the humble.’` |
| `JAS 4:7` | `OLV` | Clean-room echo & dropped particle | Verbatim ESV/NRSV/KJV echo (`Submit yourselves therefore to God. Resist the devil, and he will flee from you.`). Restores dropped `δέ` (`Ἀντίστητε δὲ τῷ διαβόλῳ`) and breaks exact string. | `Submit yourselves therefore to God. Resist the devil, and he will flee from you.` | `Therefore submit to God; yet resist the devil, and he will flee from you.` |
| `JAS 4:8` | `OLV` | Clean-room echo | Verbatim NIV (`Come near to God, and he will come near to you.`) and ESV/NRSV (`Cleanse your hands, you sinners, and purify your hearts, you double-minded.`). Preserves `double-minded` echo with `1:8` and omits unattested `you` before `ἁμαρτωλοί`. | `Come near to God, and he will come near to you. Cleanse your hands, you sinners, and purify your hearts, you double-minded.` | `Approach God, and he will approach you. Cleanse your hands, sinners, and purify your hearts, you double-minded ones.` |
| `JAS 4:10` | `OLV` | Clean-room echo | Verbatim NIV (`Humble yourselves before the Lord, and he will lift you up.`). Renders `ἐνώπιον Κυρίου` as `in the Lord’s sight` and aligns `ὑψώσει` with `1PE 5:6` (`exalt`). | `Humble yourselves before the Lord, and he will lift you up.` | `Humble yourselves in the Lord’s sight, and he will exalt you.` |
| `JAS 5:14` | `OLV` | Pronoun referent collision | Mid-sentence switch of `them` from elders (`προσευξάσθωσαν`) to the sick person (`ἐπʼ αὐτόν ... αὐτόν`). Naming `the elders` eliminates ambiguity. | `...and let them pray over them, anointing them with oil in the name of the Lord.` | `...and let the elders pray over them, anointing them with oil in the name of the Lord.` |
| `JAS 5:15` | `OLV` | Pronoun ambiguity & dropped conjunction | `κἂν ἁμαρτίας ᾖ πεποιηκώς, ἀφεθήσεται αὐτῷ`: restores `even if` (`κἄν`) and prevents `they` from colliding between the sick person and their sins. | `...and if they have committed sins, they will be forgiven.` | `...and even if they have committed sins, those sins will be forgiven.` |
| `JAS 5:15` | `ODV` | Pronoun ambiguity | Prevents `they` from colliding between the sick person and their sins. | `Even if they have committed sins, they will be forgiven.` | `Even if they have committed sins, those sins will be forgiven.` |
| `JAS 5:20` | `OLV` | High-risk doctrinal/pronoun collision | `σώσει ψυχὴν αὐτοῦ ἐκ θανάτου`: prevents misreading `their soul` as the rescuer’s soul rather than the wanderer’s soul (`αὐτοῦ`), matching `ODV` and the verse’s exegetical note. | `know this: whoever brings back a sinner from the error of their way will save their soul from death and will cover a multitude of sins.` | `know this: whoever brings back a sinner from the error of their way will save that person’s soul from death and will cover a multitude of sins.` |

### 1 Peter (`1PE 1–5`) — 12 Edits

| Ref | Tier | Category | SR-GNT Basis / Rationale | Before | After |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1PE 1:11` | `OLV` | Spirit pronoun consistency | Only occurrence in the General Epistles referring to the Holy Spirit as `it` (cf. `JAS 4:5` `whom`, `1PE 3:19` `in whom`). Rendering `προμαρτυρόμενον` participially eliminates `it` while tightening Greek fidelity. | `...as it testified beforehand to the sufferings destined for Christ and the glories that would follow them.` | `...testifying beforehand to the sufferings destined for Christ and the glories that would follow them.` |
| `1PE 1:21` | `OLV` | Relative clause syntax | `τοὺς δι’ αὐτοῦ πιστοὺς`: v. 20 ended `for your sake,`, leaving bare `who` dangling off possessive `your`. Adding `you` restores clean English grammar. | `who through him are believers in God, who raised him from the dead and gave him glory, so that your faith and hope are set on God.` | `you who through him are believers in God, who raised him from the dead and gave him glory, so that your faith and hope are set on God.` |
| `1PE 2:10` | `OLV` | Clean-room echo & verbal aspect | Breaks near-verbatim ESV/NRSV echo while sharpening Hosea quote marks and the perfect (`οἱ οὐκ ἠλεημένοι`, settled state) vs. aorist (`νῦν δὲ ἐλεηθέντες`, decisive act) contrast. | `Once you were not a people, but now you are the people of God; once you had not received mercy, but now you have received mercy.` | `Once you were ‘not a people,’ yet now you are a people of God; once you stood without mercy, yet now you have been shown mercy.` |
| `1PE 2:24` | `OLV` | Directional accuracy | `ἀνήνεγκεν ... ἐπὶ τὸ ξύλον`: `up to the tree` suggests stopping before the tree rather than carrying sins *up onto* it (sacrificial altar image, cf. `ἀναφέρω` in 2:5). | `He himself bore our sins in his body up to the tree, so that...` | `He himself bore our sins in his body up onto the tree, so that...` |
| `1PE 3:19` | `ODV` | Doctrinal over-read | `ἐκήρυξεν` is bare heraldic proclamation; inserting `his triumph` prematurely locks one of three debated interpretations despite the note’s explicit restraint. | `in whom he also went and announced his triumph to the spirits held in prison,` | `in whom he also went and made a proclamation to the spirits held in prison,` |
| `1PE 3:21` | `OLV` | Ambiguous word order | `συνειδήσεως ἀγαθῆς ἐπερώτημα εἰς Θεόν`: `appeal to God of a good conscience` obscured what `of a good conscience` modified. Reordering mirrors Greek syntax and preserves genitive openness without echoing ESV (`for a good conscience`). | `...but as an appeal to God of a good conscience—through the resurrection of Jesus Christ,` | `...but as the appeal of a good conscience to God—through the resurrection of Jesus Christ,` |
| `1PE 4:11` | `OLV` | Clean-room echo | Breaks near-verbatim ESV doxology (`To him belong glory and dominion forever and ever. Amen.`) while capturing `εἰς τοὺς αἰῶνας τῶν αἰώνων`. | `...To him belong the glory and the dominion forever and ever. Amen.` | `...To him be the glory and the dominion, age upon age. Amen.` |
| `1PE 4:14` | `OLV` | Clean-room echo & Greek syntax | Verbatim ESV match (`If you are insulted for the name of Christ, you are blessed, because the Spirit of glory and of God rests upon you.`). Reflects `ἐν ὀνόματι`, beatitude `μακάριοι`, and repeated article `τὸ τῆς δόξης καὶ τὸ τοῦ Θεοῦ Πνεῦμα`. | `If you are insulted for the name of Christ, you are blessed, because the Spirit of glory and of God rests upon you.` | `If you are reproached in the name of Christ, blessed are you, for the Spirit of glory—the very Spirit of God—rests upon you.` |
| `1PE 5:3` | `OLV` | Awkward / archaic phrasing | `τῶν κλήρων`: replaces slightly clunky `entrusted to your lot` with dignified `allotted to your charge`. | `not domineering over those entrusted to your lot, but proving to be examples to the flock.` | `not domineering over those allotted to your charge, but proving to be examples to the flock.` |
| `1PE 5:8` | `OLV` | Clean-room echo | Breaks near-verbatim ESV echo (`Be sober-minded; be watchful. Your adversary the devil prowls around like a roaring lion`), renders `ἀντίδικος` cleanly as `opponent`, and preserves SR-GNT’s objectless `ζητῶν καταπιεῖν`. | `Be sober-minded; stay watchful. Your adversary, the devil, prowls around like a roaring lion, seeking to devour.` | `Keep sober; stay alert. Your opponent, the devil, stalks about like a roaring lion, seeking to devour.` |
| `1PE 5:11` | `OLV` | Doxology harmonization & clean-room echo | Matches `1PE 4:11` cadence (`age upon age`) and keeps SR-GNT’s concise `αὐτῷ τὸ κράτος` (without Byz `ἡ δόξα καί`). | `To him be the dominion forever and ever. Amen.` | `To him be the dominion, age upon age. Amen.` |
| `1PE 5:12` | `OLV` | Double-translation of `ὑμῖν` | Eliminates redundant second `to you` (`Διὰ Σιλουανοῦ, ὑμῖν τοῦ πιστοῦ ἀδελφοῦ ... διʼ ὀλίγων ἔγραψα`). | `Through Silvanus, whom I regard as a faithful brother to you, I have written to you briefly, exhorting and testifying...` | `Through Silvanus, whom I regard as a faithful brother to you, I have written briefly, exhorting and testifying...` |

### 2 Peter (`2PE 1–3`) — 5 Edits

| Ref | Tier | Category | SR-GNT Basis / Rationale | Before | After |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2PE 1:9` | `OLV` | Pronoun consistency | Aligns generic `anyone ... their` with `2PE 2:19` (`someone ... they`) and `JAS` convention. | `For anyone who lacks these traits is blind, squinting in nearsightedness, and has grown forgetful of the cleansing from his former sins.` | `For anyone who lacks these traits is blind, squinting in nearsightedness, and has grown forgetful of the cleansing from their former sins.` |
| `2PE 1:17` | `OLV` | Clean-room echo & emphatic Greek | Breaks verbatim NASB/KJV/RSV match (`This is my beloved Son, in whom I am well pleased.`), preserves SR-GNT word order (`ὁ Υἱός μου, ὁ ἀγαπητός`), and restores emphatic `ἐγώ` (`εἰς ὃν ἐγὼ εὐδόκησα`). | `...‘This is my beloved Son, in whom I am well pleased.’` | `...‘This is my Son, the beloved, in whom I myself delight.’` |
| `2PE 1:20` | `ODV` | Lexical precision | `ἰδίας ἐπιλύσεως` means private unloosing/decoding/interpretation; `private interpretation` is sharper than `private invention`. | `...no prophecy in Scripture ever came from a prophet’s own private invention or personal spin.` | `...no prophecy in Scripture ever came from a prophet’s own private interpretation or personal spin.` |
| `2PE 2:20` | `OLV` | Register consistency | Smooths slightly colloquial `get ensnared` to dignified `are ensnared` (`ἐμπλακέντες`). | `...they get ensnared in them again and are defeated, their ending has become worse than their beginning.` | `...they are ensnared in them again and are defeated, their ending has become worse than their beginning.` |
| `2PE 3:18` | `OLV` | Archaism removal | Only occurrence of `unto` across all 13 `JAS`/`1PE`/`2PE` chapters; aligns with modern literary register (`to the day of eternity`). | `...To him be the glory both now and unto the day of eternity. Amen.` | `...To him be the glory both now and to the day of eternity. Amen.` |

---

## Stage-1 Flags Audited & Intentionally Kept

The following flagged items were verified against SR-GNT, `CHARTER.md`, `glossary_general.json`, and existing exegetical notes and **intentionally preserved unchanged**:

- **`JAS 1:25` (`OLV`):** `a doer of deeds` faithfully reflects Hebraic genitive `ποιητὴς ἔργου` and matches `glossary_general.json` (`work [deeds]`).
- **`JAS 2:18` (`OLV`/`ODV`):** Interlocutor quotation break after `‘I have works.’` is explicitly documented alongside SR-GNT’s full-verse quotation (`OAV`).
- **`JAS 2:21, 24, 25` (`ODV`):** `shown to be right with God` / `vindicated as right with God` strictly follows `glossary_general.json` lock for `δικαιόω`.
- **`JAS 4:5` (`OLV`/`ODV`):** SR-GNT reads capitalized `Πνεῦμα` and transitive `κατῴκισεν`; documented crux faithfully rendered.
- **`JAS 5:6` (`OLV`/`ODV`):** `OLV` preserves singular `τὸν δίκαιον` (`the righteous one`); `ODV` conveys its documented collective generic sense (`the righteous`).
- **`1PE 1:2` (`OLV`):** Preserves the syntactic ambiguity of `εἰς ὑπακοὴν καὶ ῥαντισμὸν αἵματος Ἰησοῦ Χριστοῦ`.
- **`1PE 3:18–19` (`OLV`):** SR-GNT reads `ἀπέθανεν` (`died`, not Byz `ἔπαθεν`) and capitalized `Πνεύματι` (`Spirit`). Retaining `in which` in `OLV` v. 19 deliberately preserves the unresolved referent (`Spirit` vs. resurrection event).
- **`1PE 4:6` (`ODV`):** `believers who have now died` matches the exegetical note’s documented contextual reading while `OLV` remains open (`those who are dead`).
- **`1PE 5:2` (`OLV`):** `in accordance with God` transparently marks SR-GNT’s `κατὰ Θεόν` (omitted in Byz).
- **`2PE 1:1` (`OLV`/`ODV`):** Comma before `Jesus Christ` mirrors SR-GNT punctuation and clearly expresses the Granville Sharp construction (`our God and Savior, Jesus Christ`).
- **`2PE 1:3` (`OLV`):** Preserving `His divine power` honors the genuine `God`/`Jesus` antecedent ambiguity following v. 2.
- **`2PE 1:4` (`OLV`):** Plural `through which` cleanly tracks `his own glory and excellence` (`διʼ ὧν`); `evil desire` matches the documented `2PE 1:4` gloss note.
- **`2PE 1:21` (`OLV`/`ODV`):** Verified SR-GNT includes `ἅγιοι` (`ἀπὸ Θεοῦ ἅγιοι ἄνθρωποι`, unlike NA28 which omits `ἅγιοι`); `holy men` / `holy people` is **100% faithful to SR-GNT**.
- **`2PE 2:4, 13, 15` (`OLV`/`ODV`):** Verified SR-GNT base readings (`σειροῖς` `pits`, `ἀπάταις` `deceptions`, `Βοσὸρ` `Bosor`).
- **`2PE 3:5–6, 10, 12, 14` (`OLV`):** Verified SR-GNT base readings (`διʼ ὧν`, forensic `εὑρεθήσεται` = `laid bare`, `διʼ ἣν`, `in peace`).
