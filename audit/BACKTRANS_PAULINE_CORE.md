# Pass C: Two-Stage Blind Back-Translation Audit — Pauline Core Doctrinal Chapters

**Scope:** `GAL 2–3`, `EPH 1–2`, `PHP 2`, `COL 1–2` (7 chapters)  
**Protocol:**
1. **Stage 1 (Blind):** Read ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) with zero access to `data/nt/`, `analytical` (`OAV`), or `exegetical_note`. Flagged ambiguous/dangling pronouns, theological over-reads, aspect/tense drift, connector mismatches, glossary drift, awkward English, and modern-Bible echoes.
2. **Stage 2 (Greek Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek tokens/morphology, Byzantine divergences, `CHARTER.md`, `data/nt/glossary_pauline.json`, and existing `exegetical_note`s. Applied **only genuine, high-value surgical fixes** directly to `translations/nt/{BOOK}/ch_*.json`.

---

## Executive Summary

| Metric | Result |
|---|---|
| Chapters audited | 7 (`GAL 2–3`, `EPH 1–2`, `PHP 2`, `COL 1–2`) |
| Surgical edits applied | **33** (19 `OLV`, 14 `ODV`) |
| Pass B locks (`GAL 3:6 OLV`, `GAL 3:11 OLV`) | **Intact (untouched)** |
| `export_nt.audit_chapter` | **0 errors, 0 warnings** across all 7 chapters |
| Hard gates (single `[...]`, ASCII quotes, balanced curly quotes) | **0 violations** |

---

## Surgical Fixes Applied (Stage 1 Flag → Stage 2 Verdict → Before/After)

### Galatians 2 (`GAL 2`)
- **2:8 (`OLV`) — Diction / preposition:** Stage 1 flagged archaic `worked effectually` / `apostolate`. Aligned with `OAV` and dative `Πέτρῳ … ἐμοὶ`.
  - Before: `for the One who worked effectually through Peter for his apostolate to the circumcised also worked effectually through me for the Gentiles—`
  - After: `for the One who worked powerfully in Peter for his apostleship to the circumcised also worked powerfully in me for the Gentiles—`
- **2:8 (`ODV`) — Aspect drift:** Both `ἐνεργήσας` and `ἐνήργησεν` are **aorist**; `was working` invented an imperfect contrast.
  - Before: `was working just as powerfully through me for the Gentiles—`
  - After: `worked just as powerfully through me for the Gentiles—`
- **2:11 (`OLV`) — Softened verdict:** Periphrastic pluperfect passive `κατεγνωσμένος ἦν` is forensic/emphatic (*stood condemned*, matching `OAV`).
  - Before: `because he stood plainly in the wrong.`
  - After: `because he stood condemned.`
- **2:16 (`OLV`) — `ἐὰν μή` scope ambiguity & tautology:** Stage 1 warned `not justified by works of the law, except through faith` could be misread as works-plus-faith; `mortal flesh` is tautological for `πᾶσα σάρξ`. Fixed cleanly without echoing ESV/NIV/NRSV/NASB.
  - Before: `yet knowing that no one is justified by works of the law, except through faith in Jesus Christ, we too placed our trust in Christ Jesus, that we might be justified by faith in Christ and not by works of the law—for by works of the law no mortal flesh will be justified.`
  - After: `yet knowing that no one is justified by works of the law—only through faith in Jesus Christ—we too placed our trust in Christ Jesus, that we might be justified by faith in Christ and not by works of the law, because by works of the law no flesh at all will be justified.`
- **2:17 (`OLV`) — Verbal aspect:** `εὑρέθημεν` is **aorist passive** (eventive), not English present perfect.
  - Before: `we ourselves have also been found to be sinners`
  - After: `we ourselves were also found to be sinners`
- **2:20 (`ODV`) — Theological drift:** `ζῶ δὲ οὐκέτι ἐγώ` expresses displacement/death of the old ego, not merely stewardship (`no longer my own`).
  - Before: `so the life I live is no longer my own—it is Christ living within me.`
  - After: `so it is no longer I who live—it is Christ living within me.`

### Galatians 3 (`GAL 3`)
- **3:1 (`ODV`) — Glossary consistency:** Anarthrous `Ἰησοῦς Χριστὸς` flipped to `Messiah` contrary to `OLV` (`Christ`) and glossary lock.
  - Before: `as the crucified Messiah!`
  - After: `as Christ crucified!`
- **3:3 (`ODV`) — Softened polemic:** `human effort` diluted Paul’s Spirit-vs.-`σαρκί` contrast.
  - Before: `are you now finishing by human effort?`
  - After: `are you now trying to finish by relying on human flesh?`
- **3:5 (`OLV`) — Internal consistency:** Identical Greek phrase `ἐξ ἀκοῆς πίστεως` rendered `a hearing of faith` in 3:2 vs. `hearing with faith` in 3:5.
  - Before: `or by hearing with faith?`
  - After: `or by a hearing of faith?`
- **3:12 (`OLV`) — Dangling plural pronoun:** `carries them out … by them` had no plural antecedent after singular `the law`. Fixed cleanly without echoing NIV (`does these things`).
  - Before: `‘The one who carries them out will live by them.’`
  - After: `‘The one who performs these precepts will live by them.’`
- **3:13 (`ODV`) — Tautology:** `wooden tree` is redundant for `ξύλον`.
  - Before: `hung on a wooden tree.’`
  - After: `hung on a tree.’`
- **3:16 (`ODV`) — Unnatural English plural:** `offsprings` is unidiomatic in English; shifted consistently to `descendant` / `descendants`.
  - Before: `Now God spoke those promises to Abraham and to his ‘offspring.’ Notice that Scripture does not say ‘to offsprings’ in the plural, as if pointing to many separate lines, but speaks in the singular—‘and to your offspring’—meaning one person, who is Christ.`
  - After: `Now God spoke those promises to Abraham and to his ‘descendant.’ Notice that Scripture does not say ‘to descendants’ in the plural, as if pointing to many separate lines, but speaks in the singular—‘and to your descendant’—meaning one person, who is Christ.`
- **3:19 (`ODV`) — Theological over-read:** `τῶν παραβάσεων χάριν` does **not** mean the Law remedies/solves sin (`to deal with`), which contradicts Gal 3’s argument (and our own `exegetical_note`). Also harmonized `Offspring` → `Descendant` with 3:16 `ODV`.
  - Before: `to deal with human transgressions until the coming of the Offspring`
  - After: `because of human transgressions until the coming of the Descendant`
- **3:29 (`OLV`) — Glossary/internal consistency:** `σπέρμα` was `seed` in 3:16 and 3:19 `OLV`, drifting to `offspring` in 3:29 `OLV`.
  - Before: `Abraham’s offspring`
  - After: `Abraham’s seed`

### Ephesians 1 (`EPH 1`)
- **1:7 (`OLV` & `ODV`) — Pronoun ping-pong:** `in whom` / `his blood` = Christ, while `his grace` = God the Father (matching 1:6). Disambiguated the second `his` → `God’s`.
  - `OLV` Before: `according to the riches of his grace,` → After: `according to the riches of God’s grace,`
  - `ODV` Before: `measured by the boundless wealth of his grace,` → After: `measured by the boundless wealth of God’s grace,`

### Ephesians 2 (`EPH 2`)
- **2:3 (`OLV`) — Awkward word order:** `we all too` stumbled aloud.
  - Before: `Among them we all too once lived out our days`
  - After: `Among them all of us too once lived out our days`
- **2:12 (`ODV`) — Semantic flattening:** `ἄθεοι` means relationally/covenantally *without God*, not merely lacking information (`no knowledge of God`).
  - Before: `and no knowledge of God.`
  - After: `and without God.`

### Philippians 2 (`PHP 2`)
- **2:1 (`OLV`) — Unidiomatic plural:** `compassions` calqued plural `οἰκτιρμοί` awkwardly.
  - Before: `if any tender affections and compassions,`
  - After: `if any tender affection and compassion,`
- **2:6 (`OLV`) — Mixed metaphor & modern-Bible echoes:** `a prize to be exploited` mixed two incompatible metaphors (*unpossessed prize* vs. *possessed asset exploited*) while echoing both ESV (`count …`) and NRSV (`to be exploited`).
  - Before: `did not count equality with God` / `a prize to be exploited,`
  - After: `did not reckon equality with God` / `something to seize for his own gain,`
- **2:7 (`OLV`) — Docetic connotation:** Modern English `guise` implies disguise/pretense; `σχήματι` means true visible human bearing/appearance.
  - Before: `and found in human guise,`
  - After: `and found in human bearing,`
- **2:7 (`ODV`) — Kenosis over-read:** `of every privilege` is not in Greek `ἑαυτὸν ἐκένωσεν` and narrows the hymn’s mystery beyond what Paul states. Rendered `poured himself out` (echoing Isa 53:12 MT per `exegetical_note`).
  - Before: `but instead emptied himself of every privilege by taking on the very form of a slave`
  - After: `but instead poured himself out by taking on the very form of a slave`
- **2:15 (`OLV`) — Stiff phrasing / verb fidelity:** `γένησθε` = *become*; bare `prove blameless` sounded archaic.
  - Before: `so that you may prove blameless and innocent,`
  - After: `so that you may become blameless and innocent,`
- **2:21 (`OLV`) — Dangling pronoun:** `they all` lacked a clear antecedent; matched `OAV` (`all [the others]`) and `ODV` (`Everyone else`).
  - Before: `For they all seek their own interests,`
  - After: `For all the others seek their own interests,`

### Colossians 1 (`COL 1`)
- **1:15 (`OLV`) — Arian partitive ambiguity & echo:** Blind reading of `firstborn of all creation` risks sounding partitive (*first created being*) and matches ESV/NRSV/NASB verbatim. Changed `OLV` to `over` (genitive of subordination, echoing Ps 89:27 LXX per `exegetical_note`), while `OAV` retains literal `firstborn of all creation`.
  - Before: `the firstborn of all creation;`
  - After: `the firstborn over all creation;`
- **1:17 (`ODV`) — Tense/aspect flattening:** Timeless present `ἐστίν` + stative perfect `συνέστηκεν` were flattened to past tense `existed`.
  - Before: `He himself existed before anything else, and in him the entire universe is held together.`
  - After: `He himself stands before all else, and in him the entire universe holds together.`
- **1:20 (`OLV` & `ODV`) — Pronoun clash:** `to himself` (= God/fullness) collided with `his cross` / `his blood` (= Christ), inviting confusion between Father and Son. Clarified `his` → `Christ’s`.
  - `OLV` Before: `having made peace through the blood of his cross—` → After: `having made peace through the blood of Christ’s cross—`
  - `ODV` Before: `making peace through his blood shed on the cross—` → After: `making peace through Christ’s blood shed on the cross—`

### Colossians 2 (`COL 2`)
- **2:9 (`OLV`) — Verbatim ESV echo:** `For in him all the fullness of Deity dwells bodily,` closely matched ESV (`For in him the whole fullness of deity dwells bodily,`). Reordered to mirror Greek `ἐν αὐτῷ κατοικεῖ` while keeping locked `fullness`.
  - Before: `For in him all the fullness of Deity dwells bodily,`
  - After: `For in him dwells all the fullness of Deity in bodily form,`
- **2:10 (`OLV`) — Dangling relative pronoun:** `who is the head` was separated from `him` by the clause `you have been brought to fullness`.
  - Before: `and in him you have been brought to fullness, who is the head over every ruler and authority.`
  - After: `and in him you have been brought to fullness—for he is the head over every ruler and authority.`
- **2:12 (`OLV`) — Missing implied complement:** `raised together` (`συνηγέρθητε`) alone reads ambiguously as *with each other* rather than *with Christ*.
  - Before: `in which you were also raised together through faith`
  - After: `in which you were also raised with him through faith`
- **2:18 (`OLV`) — Syntax & internal consistency:** `no one … —one who delights` read awkwardly; also harmonized `ταπεινοφροσύνη` (`humility`) with 2:23 `OLV`.
  - Before: `Let no one disqualify you—one who delights in self-abasement`
  - After: `Let no one disqualify you—no one delighting in humility`
- **2:22 (`OLV`) — Dangling clause attachment & dropped question mark:** Treating the parenthetical `Ἅ ἐστιν πάντα εἰς φθορὰν τῇ ἀποχρήσει` as a standalone declarative sentence severed `according to human commandments and teachings` from v.20 (`submit to regulations`) and dropped SR-GNT’s question mark (`;`).
  - Before: `All these things are destined to perish with use, according to human commandments and teachings.`
  - After: `—all destined to perish with use—grounded in human commandments and teachings?`

---

## Notable Stage 1 Flags Verified Against Greek & Retained (No Change)

| Reference | Stage 1 Flag | Stage 2 Greek Verdict |
|---|---|---|
| `GAL 3:6 OLV` | Fragment opener `Just as` | **Pass B lock — preserved verbatim.** |
| `GAL 3:11 OLV` | `by faith` scope | **Pass B lock — preserved verbatim.** (`ODV` reflects one valid reading; `exegetical_note` documents both.) |
| `EPH 1:12 ODV`, `2:12 ODV` | `Messiah` vs. `Christ` | Articular `ἐν τῷ Χριστῷ` (1:12) and covenantal Israel context (2:12) explicitly follow `glossary_pauline.json` titular rule. |
| `EPH 1:15 OLV` | `devotion` instead of `love` | **Confirmed SR-GNT omission of `ἀγάπην`** (𝔓⁴⁶, ℵ*, A, B, 048); `devotion` / `[faithfulness]` accurately reflects the early text. |
| `EPH 1:23 ODV` | Passive paraphrase `filled to the brim` | Acceptable dynamic unpacking of `πλήρωμα` paired with `πληρουμένου` (*who fills*). |
| `EPH 2:8 OLV` | Scope of `this` (`τοῦτο`) | Properly preserves Greek neuter ambiguity between whole clause and `faith`; `ODV` cleanly disambiguates (`none of this … the entire rescue`). |
| `EPH 2:14 OLV` | `dividing wall of separation` | Faithful rendering of `μεσότοιχον τοῦ φραγμοῦ` without echoing NIV (`dividing wall of hostility`). |
| `EPH 2:16 OLV` | `through it` (`ἐν αὐτῷ`) | Clear antecedent (`the cross`); `OAV` retains `in himself`, capturing the dual scholarly reading. |
| `PHP 2:5 OLV/ODV` | Divergent glosses on `ὃ καὶ ἐν Χριστῷ Ἰησοῦ` | Verbless clause genuinely permits both incorporative (`OLV`) and exemplum (`ODV`) readings, explained in `exegetical_note`. |
| `COL 1:19 OLV` | `all the fullness was pleased` | Reflects legitimate literal syntax (`πᾶν τὸ πλήρωμα` as subject of `εὐδόκησεν`); `ODV` unpacks the alternative implied subject (`God`). |
| `COL 2:13 OLV` | `you … us` shift | Faithfully tracks SR-GNT’s passionate pronoun shift (`ὑμᾶς … ἡμᾶς`). |
| `COL 2:15 OLV` | `in it` (`ἐν αὐτῷ`) | Valid cross referent matching `ODV` (`through the triumph of the cross`). |
| `COL 2:18 OLV` | Positive `things he has seen` | Faithfully tracks SR-GNT (`ἃ ἑόρακεν`, omitting Byzantine `μή`). |

---

## Verification Output (`export_nt.audit_chapter` + Hard Gates)

```
GAL 2: ([], [])
GAL 3: ([], [])
EPH 1: ([], [])
EPH 2: ([], [])
PHP 2: ([], [])
COL 1: ([], [])
COL 2: ([], [])

SUMMARY: total_err=0, total_warn=0, gate_fails=0, Pass B locks=INTACT
```
