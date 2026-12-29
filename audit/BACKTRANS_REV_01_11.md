# Wave B — Two-Stage Blind Back-Translation Audit: Revelation 1–11 (`REV 01–11`)

## Summary
- **Scope:** `REV` chapters 1–11 (11 chapters; 195 verses total across `OLV` and `ODV`).
- **Protocol:**
  1. **Stage 1 (Blind):** Read `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) only — no Greek data, `analytical` tier, or notes inspected — flagging ambiguous/dangling pronouns, doctrinal over-reads, logical-connector drift, pleonasms/typos, refrain inconsistencies, and unnatural collocations.
  2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Verified every Stage-1 flag against raw SR-GNT tokens (`data/nt/REV/ch_{01..11}.json`), `CHARTER.md`, `data/nt/glossary_revelation.json`, and existing exegetical notes. Applied **only genuine, high-value surgical fixes**.
- **Edits Applied:** **22 verse-tier edits** across 9 chapters (chapters 7 and 10 required no edits; `2:7 OLV` and `3:9 ODV` each resolved two distinct issues within the same verse-tier).
- **Mandatory Locks & Hard Gates:**
  - `ζῷον` (*living creature*): **0** *beast* bleed across all 11 chapters.
  - `θηρίον` (*wild beast* / *beast* / *wild animal* per glossary): Preserved in `6:8` (*wild beasts* `OLV` / *wild animals* `ODV`) and `11:7` (*the beast*).
  - `ἀρνίον` (*Lamb*): Preserved in every occurrence.
  - `1:5` `λύσαντι`: Preserved (`has released us` `OLV` / `has set us free` `ODV`).
  - `5:9–10` SR-GNT readings: Preserved untouched (`us` / `them` / `kingdom` / `will reign`).
  - `8:13` *eagle*: Preserved in both `OLV` and `ODV`.
  - `11:17` shorter SR-GNT text (*who is and who was*): Preserved in both `OLV` and `ODV`.
  - Formatting hard gates: Zero single `[...]` in `OLV`/`ODV`, zero straight ASCII quotes, 100% balanced curly quotes, zero ASCII papyrus sigla, zero stray markdown italics, zero double spaces.
- **`export_nt.audit_chapter` Verification:** **0 errors, 0 warnings** across all 11 chapters (`REV 01–11`).

---

## Itemized Before/After Edits (22 Verse-Tier Edits)

| # | Ref | Tier | Category | Before | After | SR-GNT Basis / Rationale |
|---|---|---|---|---|---|---|
| 1 | `1:6` | `ODV` | Redundant pleonasm | `into a royal kingdom of priests serving his God and Father` | `into a kingdom of priests serving his God and Father` | `βασιλείαν, ἱερεῖς` — *royal kingdom* is redundant; *kingdom* already implies royal rule. |
| 2 | `1:9` | `ODV` | Redundant pleonasm | `in the hardship, the royal kingdom, and the steadfast endurance` | `in the hardship, the kingdom, and the steadfast endurance` | `βασιλείᾳ` — aligns with `1:6` and removes redundant *royal*. |
| 3 | `2:7` | `OLV` | Refrain drift + awkward syntax | `Whoever has an ear, let him listen to what the Spirit says to the churches. To the one who conquers, I will give him to eat` | `Let anyone who has an ear hear what the Spirit says to the churches. To the one who conquers, I will grant him the right to eat` | Exact 7× Greek refrain `Ὁ ἔχων οὖς, ἀκουσάτω τί τὸ Πνεῦμα λέγει ταῖς ἐκκλησίαις.` (`2:11, 17, 29; 3:6, 13, 22` all use *Let anyone who has an ear hear*). Also smooths clunky *give him to eat* (`δώσω αὐτῷ φαγεῖν`) while keeping dative *him*. |
| 4 | `2:9` | `ODV` | Doctrinal over-read | `who claim to be God’s true Jewish people and are not` | `who claim to be Jews and are not` | `τῶν λεγόντων Ἰουδαίους εἶναι ἑαυτούς, καὶ οὐκ εἰσίν` — removes ungrounded qualifier *God’s true*, keeping strict intra-Jewish polemic alignment with the note. |
| 5 | `2:15` | `ODV` | Weakening qualifier | `the same sort of teaching promoted by the Nicolaitans.` | `the same teaching promoted by the Nicolaitans.` | `τὴν διδαχὴν Νικολαϊτῶν` — removes hedging *sort of*. |
| 6 | `2:22` | `ODV` | Interpretive narrowing | `who share in her spiritual adultery into severe distress` | `who commit adultery with her into severe distress` | `τοὺς μοιχεύοντας μετʼ αὐτῆς` — removes ungrounded narrowing gloss *spiritual*, preserving the Greek’s prophetic metaphor ambiguity. |
| 7 | `2:24` | `ODV` | Unanchored pronoun + over-strong verb | `all of you who reject her teaching and have never delved into what those people boast of as the deep secrets of Satan` | `all of you who do not hold to her teaching and have never delved into what some boast of as the deep secrets of Satan` | `ὅσοι οὐκ ἔχουσιν τὴν διδαχὴν ταύτην ... ὡς λέγουσιν` — *do not hold to* matches `οὐκ ἔχουσιν`; *some* resolves the abrupt unanchored *those people*. |
| 8 | `3:3` | `ODV` | Ungrounded lexical insertion | `So remember the gospel you received and heard—` | `So remember how you received and heard the message—` | `Μνημόνευε οὖν πῶς εἴληφας καὶ ἤκουσας` — Greek has modal adverb `πῶς` (*how*), not `εὐαγγέλιον` (*gospel*). |
| 9 | `3:9` | `ODV` | Doctrinal over-read + awkward phrasing | `who falsely claim to be God’s true Jewish people and are lying—watch what I will do: I will bring them to come and bow down at your feet` | `who falsely claim to be Jews and are lying—watch what I will do: I will make them come and bow down at your feet` | `Ἰουδαίους` / `ποιήσω αὐτοὺς ἵνα ἥξουσιν` — mirrors `2:9` fix and repairs awkward English *bring them to come*. |
| 10 | `3:19` | `ODV` | Unwarranted presupposition | `So kindle your zeal again and repent!` | `So be genuinely zealous and repent!` | `ζήλευε οὖν καὶ μετανόησον` — present imperative calls for ongoing zeal without implying Laodicea formerly had it (*again*). |
| 11 | `4:6` | `OLV` | Spatial contradiction | `And in the center around the throne were four living creatures` | `And in the midst of the throne and around the throne were four living creatures` | `ἐν μέσῳ τοῦ θρόνου καὶ κύκλῳ τοῦ θρόνου` — restores the coordinating `καί` to eliminate contradictory *in the center around*. |
| 12 | `5:10` | `ODV` | Redundant pleonasm | `into a royal kingdom and priests serving our God` | `into a kingdom and priests serving our God` | `βασιλείαν καὶ ἱερεῖς` — matches `1:6` and `1:9` fixes; SR-GNT pronouns/verbs (`us`, `them`, `will reign`) remain untouched. |
| 13 | `6:12` | `OLV` | Lexical inaccuracy + redundancy | `the full moon turned wholly like blood,` | `the entire moon turned like blood,` | `ἡ σελήνη ὅλη ἐγένετο ὡς αἷμα` — Greek says *the whole/entire moon* (`ὅλη`), not lunar phase *full moon* (`πανσέληνος`); also removes *full ... wholly* redundancy. |
| 14 | `6:15` | `ODV` | Logical-category error | `Then every ruler on earth—kings, high officials, military generals, the rich, the powerful, and every person whether enslaved or free—scrambled to hide` | `Then the kings of the earth, high officials, military generals, the rich, the powerful, and every person whether enslaved or free scrambled to hide` | `οἱ βασιλεῖς τῆς γῆς ... καὶ πᾶς δοῦλος καὶ ἐλεύθερος` — enslaved persons and free citizens are not a subset of *every ruler on earth*. |
| 15 | `8:7` | `ODV` | Awkward collocation | `hail and fire drenched in blood came down` | `hail and fire mixed with blood came down` | `χάλαζα καὶ πῦρ μεμιγμένα ἐν αἵματι` — *mixed with* avoids odd collocation of *drenched* with *fire* and tracks `μεμιγμένα`. |
| 16 | `9:4` | `ODV` | Tense/aspect drift | `only the people who did not carry God’s seal on their foreheads.` | `only the people who do not carry God’s seal on their foreheads.` | `οἵτινες οὐκ ἔχουσι τὴν σφραγῖδα τοῦ Θεοῦ` — restores present tense `ἔχουσι` matching `OLV` and future context (`9:6`). |
| 17 | `9:7` | `ODV` | Over-specific gloss | `The locusts looked like warhorses armored for battle.` | `The locusts looked like warhorses prepared for battle.` | `ἵπποις ἡτοιμασμένοις εἰς πόλεμον` — `ἡτοιμασμένοις` means *prepared/readied*; armor/breastplates appear separately in `9:9`. |
| 18 | `9:16` | `ODV` | Dangling pronoun + pleonasm + addition | `The size of their mounted cavalry numbered two hundred million—I heard the exact count announced.` | `The mounted cavalry numbered two hundred million—I heard their exact count.` | `ὁ ἀριθμὸς τῶν στρατευμάτων τοῦ ἱππικοῦ δύο μυριάδες μυριάδων· ἤκουσα τὸν ἀριθμὸν αὐτῶν.` — removes misleading *their* (after four angels in `9:15`), removes *size of ... numbered*, and drops ungrounded *announced*. |
| 19 | `11:2` | `ODV` | Redundant pleonasm | `But exclude the outer courtyard outside the temple—do not measure it—` | `But exclude the courtyard outside the temple—do not measure it—` | `τὴν αὐλὴν τὴν ἔξωθεν τοῦ ναοῦ` — removes double rendering *outer ... outside*. |
| 20 | `11:8` | `ODV` | Dropped particle (`καί`) | `the very place where their Lord was crucified.` | `the very place where their Lord was also crucified.` | `ὅπου καὶ ὁ Κύριος αὐτῶν ἐσταυρώθη` — restores `καί` (*also*), tying the witnesses’ martyrdom directly to Christ’s cross. |
| 21 | `11:13` | `ODV` | Softened lexeme | `and the survivors were gripped with awe and gave glory to the God of heaven.` | `and the survivors were gripped with terror and gave glory to the God of heaven.` | `οἱ λοιποὶ ἔμφοβοι ἐγένοντο` — `ἔμφοβος` means *terrified/afraid*, not mild *awe*; aligns with `OLV` (*seized with terror*) and `11:11`. |
| 22 | `11:18` | `ODV` | Logical-connector drift | `The nations erupted in fury, yet now your own wrath has arrived!` | `The nations erupted in fury, and now your own wrath has arrived!` | `Καὶ τὰ ἔθνη ὠργίσθησαν, καὶ ἦλθεν ἡ ὀργή σου` — parallel ironic measure-for-measure `καί` (*and*), not adversative `ἀλλά` (*yet*). |

---

## Notable Stage-1 Flags Verified and Intentionally Retained
- **`1:1 ODV` (`conveyed it in vivid signs`)** — faithful dynamic rendering of `ἐσήμανεν` (*make known by signs*).
- **`1:4, 3:1, 4:5, 5:6` (`seven spirits` `OLV` / `sevenfold Spirit` `ODV`)** — consistent cross-chapter architectural pairing, documented in `1:4` note.
- **`1:18 OLV` (`I became dead`)** — deliberate rendering of punctiliar aorist `ἐγενόμην νεκρός`, documented in note.
- **`2:5 ODV` (`turn back to God`)**, **`6:10 ODV` (`true, and faithful`)**, **`7:15 ODV` (`shelter them in his presence`)**, **`6:8 ODV` (`wild animals`)** — all match `data/nt/glossary_revelation.json` verbatim.
- **`3:10` (`from` `OLV` / `through` `ODV`)** — intentional, explicitly argued exegetical distinction paralleling John 17:15 (`τηρήσῃς αὐτοὺς ἐκ τοῦ πονηροῦ`); retained untouched per note.
- **`3:14 OLV/ODV` (`origin and ruler` / `ruler and source`)** — explicitly specified in `glossary_revelation.json` (`κτίσις`).
- **`3:15 ODV` (`refreshingly cold nor healingly hot`)** — grounded in `3:15` note’s Lycus Valley context.
- **`4:4 OLV` (`elders` without repeated `twenty-four`)** — matches SR-GNT exactly (`ἐπὶ τοὺς εἴκοσι τέσσαρας θρόνους πρεσβυτέρους καθημένους`).
- **`5:4 OLV` (`no one worthy would be found`)** — matches SR-GNT future passive `εὑρεθήσεται`.
- **`5:9–10 OLV/ODV` (`us` → `them` / `kingdom` / `will reign`)** — locked verbatim to SR-GNT (`ἡμᾶς`, `αὐτούς`, `βασιλείαν`, `βασιλεύσουσιν`).
- **`7:9 OLV` (`every nation, from tribes, peoples, and tongues`)** — mirrors SR-GNT singular/plural shift (`ἐκ παντὸς ἔθνους, καὶ φυλῶν, καὶ λαῶν, καὶ γλωσσῶν`).
- **`9:21 OLV/ODV` (`wickedness`)** — matches SR-GNT `πονηρίας` (with BYZ `πορνείας` documented in note).
- **`10:11 OLV` (`And they said to me`)** — matches SR-GNT plural `λέγουσίν μοι`.
- **`11:9 OLV` (`gaze ... and refuse`)** — preserves SR-GNT vivid presents `βλέπουσιν` / `ἀφίουσιν`.
- **`11:17 OLV/ODV` (`the One who is and who was`)** — preserves shorter SR-GNT reading omitting `καὶ ὁ ἐρχόμενος`.

---

## Verification Output (`export_nt.audit_chapter`)
```text
REV 01: 0 errors, 0 warnings
REV 02: 0 errors, 0 warnings
REV 03: 0 errors, 0 warnings
REV 04: 0 errors, 0 warnings
REV 05: 0 errors, 0 warnings
REV 06: 0 errors, 0 warnings
REV 07: 0 errors, 0 warnings
REV 08: 0 errors, 0 warnings
REV 09: 0 errors, 0 warnings
REV 10: 0 errors, 0 warnings
REV 11: 0 errors, 0 warnings
TOTAL: 0 errors, 0 warnings
```
