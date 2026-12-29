# Wave C: Two-Stage Blind Back-Translation Audit — Matthew 20–28 (`MAT 20–28`)

## Executive Summary
- **Scope:** Gospel of Matthew, chapters 20–28 (9 chapters, `translations/nt/MAT/ch_20.json`–`ch_28.json`).
- **Protocol:** Strict two-stage clean-room back-translation audit:
  1. **Stage 1 (Blind):** Read only `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 9 chapters without opening `data/nt/`, `analytical` (`OAV`), `CHARTER.md`, or `glossary_synoptics_acts.json`. Flagged ambiguous/dangling pronouns, unsupported additions, lexical/register drift, awkward English phrasing, pleonasms, and cross-verse/cross-tier discrepancies.
  2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek (`data/nt/MAT/ch_{20..28}.json`), `CHARTER.md`, `glossary_synoptics_acts.json`, `OAV`, and `exegetical_note` fields. Applied **19 high-value surgical fixes** across all 9 chapters; left all sound or intentionally documented renderings untouched.
- **Validation:** `export_nt.audit_chapter` passed on all 9 chapters with **0 errors, 0 warnings**. All Pass B locks, textual/glossary locks, curly-quote balance, and Charter formatting gates verified.

---

## Pass B & Mandatory Locks Verification

| Lock / Gate | Status | Verification |
|---|---|---|
| Pass B Lock: `MAT 21:42` `OLV` | PASS | Preserved verbatim (`this one has become the cornerstone...`) |
| Pass B Lock: `MAT 24:19` `OLV` | PASS | Preserved verbatim (`And alas for women who are pregnant and for those who are nursing infants in those days!`) |
| Pass B Lock: `MAT 24:46` `OLV` | PASS | Preserved verbatim (`Blessed is that slave whom his master finds doing so when he returns!`) |
| Pass B Lock: `MAT 26:30` `OLV` | PASS | Preserved verbatim (`And when they had sung a hymn, they went out to the Mount of Olives.`) |
| `γέεννα` = *Gehenna* (`23:15, 33`) | PASS | Preserved in both `OLV` and `ODV` |
| `MAT 23:14` `[[ ... ]]` | PASS | Preserved verbatim (matches RP `byzantine_text` transposition; documented in `exegetical_note`) |
| `ἱερόν` vs. `ναός` distinction | PASS | Strictly separated (`temple courts` vs. `sanctuary` / `inner sanctuary`) |
| `MAT 24:36` `οὐδὲ ὁ Υἱός` | PASS | Preserved (`nor the Son` / `nor even the Son`) |
| `MAT 26:28` omits `καινῆς` | PASS | Verified (`new` absent in both `OLV` and `ODV`) |
| `MAT 27:46` `Ἐλωί` | PASS | Preserved (`Eloi, Eloi, lema sabachthani?`) |
| `MAT 27:49` omits spear-thrust | PASS | Verified (`spear` absent in both `OLV` and `ODV`) |
| Rule 1 past-tense narrative historical presents (`OLV`) | PASS | Zero narrative historical-present slips (`26:18` `says` is inside direct speech) |
| Zero single `[...]` in `OLV`/`ODV` | PASS | Verified across all 9 chapters |
| Zero straight ASCII quotes / 100% balanced `“ ”` | PASS | Verified chapter-by-chapter across all 9 chapters (multi-verse quotes properly balanced) |
| Zero ASCII papyrus sigla or stray markdown italics | PASS | Verified across all 9 chapters |

---

## Itemized Surgical Fixes (19 Total)

| # | Ref | Tier | Before | After | SR-GNT Basis & Rationale |
|---:|---|---|---|---|---|
| 1 | `MAT 20:28` | `OLV` | `to be waited on, but to serve` | `to be served, but to serve` | `οὐκ ἦλθεν διακονηθῆναι, ἀλλὰ διακονῆσαι` — restores the passive/active lexical symmetry of `διακονέω` (matching `OAV`: `be-served ... serve`). |
| 2 | `MAT 21:45` | `ODV` | `aiming them squarely at them.` | `aiming those stories squarely at them.` | `ἔγνωσαν ὅτι περὶ αὐτῶν λέγει` — resolves jarring consecutive-`them` pronoun collision (parables vs. chief priests and Pharisees). |
| 3 | `MAT 22:25` | `ODV` | `Now suppose there were seven brothers among us.` | `Now there were seven brothers among us.` | `Ἦσαν δὲ παρ’ ἡμῖν ἑπτὰ ἀδελφοί` — removes unsupported softening `"suppose"`; Greek presents the case declaratively. |
| 4 | `MAT 22:30` | `ODV` | `people do not marry or get given in marriage;` | `people do not marry and are not given in marriage;` | `οὔτε γαμοῦσιν οὔτε γαμίζονται` — replaces awkward colloquial `"get given in marriage"` with clean, grammatical, clean-room phrasing. |
| 5 | `MAT 22:32` | `ODV` | `God is not the God of dead corpses, but of the living!` | `God is not the God of the dead, but of the living!` | `Οὐκ ἔστιν ὁ Θεὸς νεκρῶν, ἀλλὰ ζώντων` — eliminates redundant pleonasm `"dead corpses"`. |
| 6 | `MAT 23:3` | `ODV` | `whatever they instruct you from the Law,` | `whatever they instruct you,` | `ὅσα ἂν εἴπωσιν ὑμῖν` — removes unflagged interpretive narrowing `"from the Law"` absent from the Greek text (`v. 2` already supplies Moses’s seat context). |
| 7 | `MAT 23:17` | `OLV` | `You fools and blind men!` | `You blind fools!` | `Μωροὶ καὶ τυφλοί!` — removes inserted gender-exclusive `"men"` absent from Greek and locks exact parallelism with identical Greek `Μωροὶ καὶ τυφλοί!` in `23:19` (`OLV`: `You blind fools!`). |
| 8 | `MAT 23:38` | `OLV` | `Behold, your house stands left desolate to you!` | `Behold, your house is left desolate to you!` | `Ἰδοὺ, ἀφίεται ὑμῖν ὁ οἶκος ὑμῶν ἔρημος!` — smooths clunky `"stands left desolate"` to natural present passive matching `23:38` `exegetical_note` (`is left`). |
| 9 | `MAT 24:33` | `ODV` | `that the time—and the Son of Man himself—is standing right at the door.` | `that the time—indeed, the Son of Man himself—is right at the door.` | `γινώσκετε ὅτι ἐγγύς ἐστιν ἐπὶ θύραις` — fixes awkward compound subject + singular `"is standing"` while preserving both personal and impersonal nuances explained in the note. |
| 10 | `MAT 24:39` | `ODV` | `and they had no clue what was coming` | `and they had no idea what was coming` | `Καὶ οὐκ ἔγνωσαν` — replaces flippant slang `"had no clue"` with dignified contemporary diction per Charter `ODV` Rule 3. |
| 11 | `MAT 25:9` | `ODV` | `there will never be enough for both of us.` | `there will not be enough for both our group and yours.` | `Μήποτε οὐ μὴ ἀρκέσῃ ἡμῖν καὶ ὑμῖν` — fixes misleading `"both of us"` (five bridesmaids speaking to five others) to clearly reflect `ἡμῖν καὶ ὑμῖν`. |
| 12 | `MAT 26:36` | `ODV` | `while I go over yonder to pray.` | `while I go over there to pray.` | `ἕως οὗ ἀπελθὼν ἐκεῖ προσεύξωμαι` — removes jarring archaic/regional dialect `"over yonder"`. |
| 13 | `MAT 26:41` | `OLV` | `lest you step into temptation.` | `lest you enter into temptation.` | `ἵνα μὴ εἰσέλθητε εἰς πειρασμόν` — replaces unnatural `"step into"` with accurate rendering of `εἰσέλθητε`. |
| 14 | `MAT 26:46` | `ODV` | `Get up—let us go meet them!` | `Get up—let us go!` | `Ἐγείρεσθε, ἄγωμεν! Ἰδοὺ, ἤγγικεν ὁ παραδιδούς με!` — eliminates dangling plural pronoun `"them"` before singular `"my betrayer"`. |
| 15 | `MAT 26:52` | `ODV` | `for everyone who lives by the sword will perish by the sword.` | `for everyone who takes hold of a sword will die by the sword.` | `πάντες γὰρ οἱ λαβόντες μάχαιραν, ἐν μαχαίρῃ ἀπολοῦνται` — fixes lexical drift (`λαβόντες` = take/seize a sword, not cliché `"lives by"`), keeping clean-room phrasing distinct from `OLV`. |
| 16 | `MAT 26:73` | `ODV` | `your Galilean accent gives you right away!` | `your Galilean accent gives you away!` | `ἡ λαλιά σου δῆλόν σε ποιεῖ` — fixes broken English idiom (`"gives you right away"` → `"gives you away"`). |
| 17 | `MAT 27:56` | `OLV` | `Mary the mother of James and Joseph,` | `Mary the mother of James and Joses,` | `Μαρία ἡ τοῦ Ἰακώβου καὶ Ἰωσὴ μήτηρ` — critical SR-GNT/cross-tier fix (`Ἰωσῆ` = *Joses*), aligning `OLV` with SR-GNT, `OAV`, `ODV`, and `exegetical_note`. |
| 18 | `MAT 27:66` | `ODV` | `affixing an official wax seal across the stone` | `affixing an official seal across the stone` | `σφραγίσαντες τὸν λίθον` — removes unsupported over-specification `"wax"` (note itself specifies `"wax or clay cords"`). |
| 19 | `MAT 28:3` | `OLV` | `and his raiment as white as snow.` | `and his clothing as white as snow.` | `καὶ τὸ ἔνδυμα αὐτοῦ λευκὸν ὡς χιών` — replaces archaic KJV-ism `"raiment"` with dignified contemporary literary `"clothing"` (matching `OAV`). |

**Edit counts by chapter:** MAT 20 (1), MAT 21 (1), MAT 22 (3), MAT 23 (3), MAT 24 (2), MAT 25 (1), MAT 26 (5), MAT 27 (2), MAT 28 (1) — **Total: 19 edits**.

---

## Notable Stage-1 Flags Reviewed and Intentionally Preserved

- **`MAT 21:7` (`OLV`):** Double `"them"` preserves literal SR-GNT ambiguity (`ἐπ’ αὐτῶν ... ἐπάνω αὐτῶν`); `ODV` cleanly resolves it to `"the cloaks"`, matching `exegetical_note`.
- **`MAT 21:19` (`OLV`):** `"leaves alone"` and `"never again ... forever"` faithfully reflect Greek `μόνον` and `εἰς τὸν αἰῶνα`.
- **`MAT 23:8, 10` (`OLV`):** Both verses use `"instructor"` because SR-GNT reads `καθηγητής` in **both** v. 8 (`ℵ*`) and v. 10 (no lexical flattening).
- **`MAT 23:13–14` (`OLV`/`ODV`):** Blind flag on `23:14` duplicating `23:13` was verified as an exact, intentional double-bracketed translation of Robinson-Pierpont `byzantine_text` (`ch_23.json`), fully explained in the `23:13` and `23:14` exegetical notes.
- **`MAT 23:26` (`OLV`):** Plural `"of them"` faithfully translates SR-GNT plural `αὐτῶν`.
- **`MAT 25:29` (`ODV`):** Dynamic phrasing (`"puts what they have to faithful use ... has nothing to show"`) cleanly resolves the Greek paradox for contemporary readers.
- **`MAT 27:25` (`ODV`):** `"the whole crowd"` accurately captures the narrative referent of `πᾶς ὁ λαός` in context (per `exegetical_note`) while `OAV`/`OLV` retain literal `"all the people"`.
- **`MAT 28:20` (`OLV`):** `"consummation of the age"` fittingly closes the Gospel (echoing the exact Greek phrase `συντελείας τοῦ αἰῶνος` noted at `24:3` and `28:20`).

---

## Audit Verification Output

```text
MAT 20: errors=0, warnings=0
MAT 21: errors=0, warnings=0
MAT 22: errors=0, warnings=0
MAT 23: errors=0, warnings=0
MAT 24: errors=0, warnings=0
MAT 25: errors=0, warnings=0
MAT 26: errors=0, warnings=0
MAT 27: errors=0, warnings=0
MAT 28: errors=0, warnings=0
TOTAL: errors=0, warnings=0
```
