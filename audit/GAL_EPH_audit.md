# Independent Adversarial Fidelity & Clean-Room Audit Log — Galatians & Ephesians (`GAL` 1–6, `EPH` 1–6)

- **Auditor Model:** Gemini Helium (High)
- **Scope:** 12 chapters, **304 verses** (`GAL`: 149 verses; `EPH`: 155 verses)
- **Base Text:** SR-GNT (`data/nt/GAL/ch_01..06.json`, `data/nt/EPH/ch_01..06.json`)
- **Reference Standards:** `CHARTER.md`, `data/nt/glossary_pauline.json` (55 locked Pauline lemmas)
- **Finalized Outputs:** `translations/nt/GAL/ch_01..06.json`, `translations/nt/EPH/ch_01..06.json`
- **Total Targeted Edits Applied:** **47** (32 in `GAL`, 15 in `EPH`)

---

## 1. Hard-Gate & Schema Validation Summary

| Gate / Check | GAL (Ch. 1–6) | EPH (Ch. 1–6) | Status |
| --- | ---: | ---: | --- |
| Valid UTF-8 JSON & canonical schema (`book_code`, `chapter`, `translator_model`, `auditor_model`, `pericopes`, `verses`) | 6/6 files | 6/6 files | PASS |
| Verse count parity vs. SR-GNT source | 149 / 149 | 155 / 155 | PASS |
| `pericope_id` range integrity & `byzantine_only` parity | 149 / 149 | 155 / 155 | PASS |
| Straight ASCII quotes (`'`, `"`) anywhere in JSON | 0 | 0 | PASS |
| Single inline brackets `[...]` in `OLV` / `ODV` | 0 | 0 | PASS |
| Unbalanced curly quotes (`‘ ’` primary, `“ ”` nested) | 0 | 0 | PASS |
| Word-count ratio (`0.65x–2.85x` across all 3 tiers) | `0.92x–2.67x` | `0.84x–2.25x` | PASS |
| Double spaces / double hyphens / space before punct. | 0 | 0 | PASS |
| Awkward possessives (`Galatians’s`, etc.) | 0 (2 fixed) | 0 | PASS |

---

## 2. Specific Exegetical & Text-Critical Verification

### Galatians (`GAL`)
- **`GAL 2:19–20` SR-GNT boundary:** Confirmed `Χριστῷ συνεσταύρωμαι·` ends `2:19` across all three tiers (`With Christ I have been co-crucified;` OAV; `With Christ I have been crucified;` OLV; `I have been crucified with Christ;` ODV), and `2:20` opens with `ζῶ δὲ, οὐκέτι ἐγώ...` (`and I live—no longer I...`). Byzantine boundary shift documented in both notes.
- **`πίστις [Ἰησοῦ] Χριστοῦ` (`2:16 bis, 20; 3:22`):** OAV retains compact literal `faith of Jesus Christ` / `faith of Christ` / `that of the Son of God`; OLV/ODV render contextually with exegetical notes documenting both objective and subjective genitive readings (plus `𝔓46, B, D*, F, G` variant `τοῦ Θεοῦ καὶ Χριστοῦ` at `2:20`).
- **`ἔργα νόμου`:** Locked across OAV (`works of law`), OLV (`works of the law`), and ODV (`works of the Law`).
- **`παιδαγωγός` (`3:24–25`):** Locked as `custodian [child-guardian]` (OAV), `guardian` (OLV), `strict household guardian` / `guardian’s supervision` (ODV), avoiding anachronistic `schoolmaster`.
- **`ἀββᾶ` (`4:6`):** Preserved untranslated as `Abba` across all three tiers; SR-GNT `ἡμῶν` (`our hearts`) honored over Byzantine `ὑμῶν`.
- **`υἱοθεσία` (`4:5`):** Locked as `adoption-as-sons` (OAV), `adoption as sons` (OLV), `adoption as God’s own children` (ODV), with inclusive heirship noted.
- **Plural `ἀδελφοί` (10× in GAL: `1:2, 11; 3:15; 4:12, 28, 31; 5:11, 13; 6:1, 18`):** All 10 use `brothers` (OAV) and inclusive `brothers and sisters` (OLV/ODV). Singular `ἀδελφός` (`1:19`, James) correctly stays singular `brother`.
- **`περιπατέω` (`5:16`):** Locked `walk` in OAV/OLV and idiomatic `live` in ODV.
- **`σάρξ` / `πνεῦμα`:** OAV locks `flesh` and `Spirit`/`spirit` throughout; OLV retains `flesh` in flesh/Spirit contrasts; ODV disambiguates by context.
- **Other SR-GNT divergences confirmed:** `1:15` (omits `θεός`), `1:18; 2:11, 14` (`Cephas`), `2:18` (`συνιστάνω`), `3:1` (omits Byz expansions), `3:13` (`ὅτι` -> `because`, fixed in OLV), `3:17` (omits `εἰς Χριστόν`), `3:23` (present `συγκλειόμενοι`, sharpened in OLV), `4:7` (`through God`), `4:14` (`your test/trial`), `4:19` (`My children`), `4:26` (`our mother`), `4:28` (`you ... are`), `4:31` (`Διό` -> `Therefore`, fixed in ODV), `5:14` (perfect `πεπλήρωται`, sharpened in OLV), `5:19` (omits `μοιχεία`), `5:20` (singular `ἔρις`), `5:21` (omits `φόνοι`), `5:24` (`Christ Jesus`), `6:12` (`Christ Jesus`), `6:15` (omits `ἐν Χριστῷ Ἰησοῦ`), `6:17` (`of Jesus`).

### Ephesians (`EPH`)
- **`EPH 1:1`:** `ἐν Ἐφέσῳ` translated in all three tiers (`in Ephesus`); omission in `𝔓46`, `ℵ*`, `B*` (plus minuscules `6, 1739`, Origen, Basil) and encyclical hypothesis thoroughly documented in `exegetical_note`.
- **`EPH 1:3–14` single-period berakah:** Verified unbroken sentence across all 12 verses in OAV and OLV (no premature period before `1:14`). Unpaired em-dash at `1:6` OLV smoothed to a comma for seamless flow into `1:7` `in whom`.
- **`EPH 2:8–10` & `6:10–18` clean-room freshness:** Audited closely; `2:9` OLV tightened against RSV/NASB echo, while `2:8, 10` and the entire armor pericope (`6:10–18`) already exhibit crisp, distinct diction (`complete armor`, `close combat`, `dark overlords`, `sure-footed readiness`, `fire-tipped missile`, `unwavering perseverance`).
- **`EPH 3:12` (`πίστις αὐτοῦ`):** OAV retains `through the faith of him`; OLV/ODV render `through faith in him` / `through trusting in him`; note explains both objective and subjective genitive readings plus SR-GNT single-article syntax.
- **`EPH 5:14`:** Confirmed `is_poetry: true` with 3-line rhythmic lineation in OLV and ODV (matching `PHP 2:6–8` repo convention where OAV stays single-line literal) and distinct `dawn upon` (`ἐπιφαύσει`).
- **`EPH 5:22`:** Confirmed verbless SR-GNT text (`Αἱ γυναῖκες τοῖς ἰδίοις ἀνδράσιν ὡς τῷ Κυρίῳ,`); OAV brackets `[submit]`, OLV/ODV omit brackets, and note documents borrowing `ὑποτασσόμενοι` from `5:21` alongside Byzantine `ὑποτάσσεσθε` and `ℵ, A, P` `ὑποτασσέσθωσαν`.
- **`EPH 6:5–9` household `slave`/`master`:** All occurrences locked appropriately (`Slaves` / `masters` / `slaves of Christ` / `slave or free` / impartial `Master` in heaven); SR-GNT `καὶ αὐτῶν καὶ ὑμῶν` honored at `6:9`.
- **Plural `ἀδελφοῖς` (`6:23`):** `the brothers` (OAV) / `the brothers and sisters` (OLV/ODV). Singular `ἀδελφός` (`6:21`, Tychicus) correctly stays singular `brother`.
- **Other SR-GNT divergences confirmed:** `1:10–11` (`ἐν αὐτῷ` boundary), `1:14` (neuter `ὅ`), `1:15` (omits `ἀγάπην`, bracketed `[faithfulness]` in OAV), `1:18` (asyndeton, restored in OLV), `1:20` (perfect `ἐνήργηκεν` + participle `καθίσας`), `2:14–15` (`τὴν ἔχθραν` boundary), `2:17` (doubled `εἰρήνην`), `2:19` (doubled `ἐστέ`), `3:9` (omits `διὰ Ἰησοῦ χριστοῦ`), `3:14` (ends at `τὸν Πατέρα`), `3:17–18` (boundary + `ὕψος καὶ βάθος`), `3:21` (keeps `καί`), `4:32` (`ὑμῖν`), `5:2` (`ὑμᾶς ... ἡμῶν`), `5:5` (`ἴστε γινώσκοντες`, neuter `ὅ`), `5:9` (`fruit of the light`), `5:23–25, 27–30`, `6:10` (`δυναμοῦσθε`), `6:12` (omits `τοῦ αἰῶνος`), `6:16` (`Ἐν πᾶσιν`), `6:17` (`δέξασθε`), `6:18` (`εἰς αὐτό`), `6:24` (omits `Ἀμήν`).

---

## 3. Itemized Audit Edits (47 Changes)

### Galatians (`GAL` — 32 edits)

| Ref | Tier / Field | Category | Change Made |
| --- | --- | --- | --- |
| `GAL 1:4` | `literary` | Clean-room / syntax | `to rescue us ... according to` → `, that he might rescue us ... in accordance with` (`ὅπως ἐξέληται`, distances from ESV/NIV) |
| `GAL 1:10` | `literary` | Clean-room | `trying to win human approval ... striving to please people` → `seeking to persuade people ... trying to please human beings` (clears NIV echo) |
| `GAL 1:19` | `literary` | Particle (`δέ`) | Added leading `Yet` (`Yet I saw none of the other apostles...`) |
| `GAL 2:5` | `analytical` | Article (`τῇ`) | `yield in subjection` → `yield in the subjection` |
| `GAL 2:14` | `literary` | Fidelity (`πάντων`) | `before them all` → `before everyone` (drops unattested `them`) |
| `GAL 2:16` | `literary` | Consistency (`δικαιόω`) | Harmonized middle clause `declared righteous` → `justified` (consistent 3× inside verse) |
| `GAL 2:16` | `exegetical_note` | Typography | `Galatians’s` → `Galatians’` |
| `GAL 2:17` | `literary` | Clean-room | `By no means!` → `Far from it!` (clears ESV echo for `Μὴ γένοιτο`) |
| `GAL 2:21` | `literary` | Clean-room | `nullify ... comes through the law ... to no purpose` → `set aside ... comes by way of the law ... to no avail` (clears ESV echo) |
| `GAL 3:1` | `literary` | Clean-room | `cast a spell ... before whose very eyes Jesus Christ was publicly portrayed as crucified` → `laid a spell upon you—you before whose eyes Jesus Christ was openly displayed as crucified` (clears ESV/NIV echo) |
| `GAL 3:2` | `literary` | Clean-room / genitive | `by hearing with faith` → `by a hearing of faith` (clears ESV echo, keeps genitive nuance) |
| `GAL 3:6` | `literary` | Clean-room / consistency | `credited` → `reckoned` (clears NIV echo, matches OAV) |
| `GAL 3:11` | `literary` | Word order / clean-room | `Now it is evident that no one is justified before God by the law` → `Now that no one is justified before God by the law is plain` (follows Greek `Ὅτι ... δῆλον`, clears ESV) |
| `GAL 3:12` | `literary` | Clean-room | `does these things shall live` → `carries them out will live` (clears ESV/NIV echo) |
| `GAL 3:13` | `literary` | SR-GNT (`ὅτι`) / clean-room | `for it is written` → `because it is written` (honors SR-GNT `ὅτι γέγραπται` vs. Byz `γέγραπται γάρ`) |
| `GAL 3:21` | `literary` | Clean-room | `By no means!` → `Far from it!` (consistent with `2:17`) |
| `GAL 3:23` | `literary` | Aspect / SR-GNT | `locked in together` → `continuously shut in` (reflects present passive `συγκλειόμενοι` vs. Byz perfect) |
| `GAL 3:28` | `literary` | Particle shift (`καί`) | `nor is there male and female;` → `not male and female—` (mirrors shift from `οὐδέ` to `καί` echoing Gen 1:27 LXX) |
| `GAL 4:25` | `analytical` | Syntax (`Τό`) | `Now this ‘Hagar’` → `Now the [name] ‘Hagar’` |
| `GAL 4:27` | `literary` | Clean-room | `Rejoice, O barren woman ... break forth and cry aloud` → `Be glad, barren woman who gives no birth; burst out and shout` + inverted comparative order (clears ESV echo) |
| `GAL 4:31` | `dynamic` | SR-GNT (`Διό`) | `So then` → `Therefore` (aligns with SR-GNT `Διό` rather than Byz `Ἄρα`) |
| `GAL 5:1` | `literary` | Aspect / clean-room | `Christ has freed us` → `Christ freed us` (aorist `ἠλευθέρωσεν`, clears ESV) |
| `GAL 5:4` | `literary` | Clean-room | `severed from Christ ... fallen away from grace` → `cast loose from Christ ... slipped away from grace` (keeps passive, clears ESV echo) |
| `GAL 5:6` | `literary` | Clean-room | `faith expressing itself through love` → `faith actively at work through love` (clears NIV echo) |
| `GAL 5:6` | `dynamic` | Clean-room | `faith actively expressing itself through self-giving love` → `faith put into action through self-giving love` (clears NIV echo) |
| `GAL 5:12` | `literary` | Clean-room | `those who unsettle you would go further and emasculate themselves` → `those who throw you into turmoil would go all the way and emasculate themselves` (clears ESV echo) |
| `GAL 5:14` | `literary` | Aspect / SR-GNT | `is summed up and fulfilled` → `stands fulfilled` (matches perfect passive `πεπλήρωται` vs. Byz present `πληροῦται`) |
| `GAL 5:17` | `literary` | Syntax (`ἵνα μή`) | `to keep you from doing whatever you wish` → `so that you may not do whatever you wish` |
| `GAL 5:24` | `literary` | Phrasing | `who are Christ Jesus’s own` → `who belong to Christ Jesus` (removes clunky possessive) |
| `GAL 6:9` | `literary` | Clean-room | `in due season we shall reap a harvest, if we do not give up` → `at its proper season we will reap a harvest, if we do not grow faint` (clears ESV echo, matches `μὴ ἐκλυόμενοι`) |
| `GAL 6:9` | `dynamic` | Clean-room | `grow weary of doing good ... if we do not quit` → `tire of doing what is right ... as long as we do not lose heart` (clears ESV echo) |
| `GAL 6:14` | `exegetical_note` | Typography | `Galatians’s` → `Galatians’` |

### Ephesians (`EPH` — 15 edits)

| Ref | Tier / Field | Category | Change Made |
| --- | --- | --- | --- |
| `EPH 1:6` | `literary` | Berakah flow | `in the Beloved—` → `in the Beloved,` (removes unpaired em-dash mid-period) |
| `EPH 1:12` | `literary` | Aspect / clean-room | `who were the first to set our hope on Christ, might exist` → `who hoped beforehand in Christ, might live` (clears ESV echo, catches `προηλπικότας`) |
| `EPH 1:18` | `literary` | Clean-room / SR-GNT | `that you may know what is the hope to which he has called you, what are the glorious riches` → `so that you may know what hope belongs to his calling, what glorious wealth lies` (clears ESV echo, preserves asyndeton) |
| `EPH 2:2` | `literary` | Clean-room | `following the course of this world, following the ruler of the realm of the air—the spirit now at work` → `in step with the age of this world, under the ruler holding power over the air—the spirit even now operating` (clears ESV echo, keeps `αἰῶνα`) |
| `EPH 2:9` | `literary` | Clean-room | `lest anyone should boast` → `so that no one can boast` (clears RSV/NASB echo) |
| `EPH 2:20` | `literary` | Clean-room | `as the cornerstone` → `serving as the cornerstone` (separates from ESV syntax) |
| `EPH 3:19` | `literary` | Clean-room | `love of Christ that surpasses all knowledge ... filled to the full measure of all the fullness of God` → `Christ’s love that towers beyond all knowledge ... filled unto the entire fullness of God` (clears hybrid ESV/NIV echo) |
| `EPH 3:20` | `literary` | Clean-room | `accomplish infinitely more than all we can ask or imagine, according to the power already at work` → `do far beyond all that we ask or conceive, by the power working` (clears NIV echo) |
| `EPH 3:20` | `dynamic` | Clean-room | `immeasurably more than anything we could ever request or even dream up` → `far more than anything we could ever request or even imagine` (clears NIV signature phrase) |
| `EPH 4:1` | `literary` | Clean-room | `in a manner worthy of the calling to which you have been called` → `in a way worthy of the calling you received` (clears ESV echo) |
| `EPH 4:12` | `literary` | Clean-room / glossary | `equip the saints for the work of ministry, for the building up of the body of Christ` → `train and mend the saints for the work of service, for the upbuilding of Christ’s body` (clears ESV echo, surfaces `καταρτισμός` + `διακονία`) |
| `EPH 4:13` | `literary` | Clean-room | `attain to the unity ... Son of God—to mature adulthood, to the measure of the stature of the fullness of Christ` → `arrive at the unity ... God’s Son—at full maturity, at the standard of stature belonging to Christ’s fullness` (clears ESV echo) |
| `EPH 4:25` | `literary` | Clean-room | `members one of another` → `members of one another` (clears ESV echo) |
| `EPH 4:29` | `literary` | Clean-room / lexical | `corrupting speech come out of your mouth ... building up as the need arises ... impart grace to those who listen` → `rotten word pass from your lips ... upbuilding according to the need ... convey grace to its hearers` (clears ESV echo, keeps concrete `σαπρός`) |
| `EPH 6:4` | `literary` | Clean-room | `do not provoke your children to anger, but bring them up in the training and instruction of the Lord` → `do not exasperate your children to anger; rather, rear them tenderly in the training and counsel of the Lord` (clears ESV/NIV echo, reflects `ἐκτρέφετε`) |
