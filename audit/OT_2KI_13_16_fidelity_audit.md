# Pass 2A: Fidelity & Lexical Audit — 2 Kings (`2KI`) Chapters 13–16

> **Scope:** `112` prose verses (`1,845` WLC tokens) across `translations/ot/2KI/ch_13.json` .. `ch_16.json`, audited against `data/ot/2KI/ch_13.json` .. `ch_16.json` (WLC Hebrew, morphology, *Ketiv/Qere*, Swete LXX [`B`]), `sources/morphhb/wlc/2Kgs.xml`, `data/ot/2KI/brief_2KI.md`, `data/ot/glossary_historical.json`, and `CHARTER.md` v2.0.
>
> **Status:** Complete. **`11` discrete field edits across `4` chapter files** (`10` edit operations — `ch_13`: 2, `ch_14`: 2, `ch_15`: 4, `ch_16`: 3). `auditor_model` intentionally left `""` (Pass 3 stamps).

---

## 1. Quantitative Hard-Lock Verification

| Chapter | Verses | WLC Tokens | `H3068` | `H3069` | `H136` | `H430` | `tzaraat` (`H6879`/`H6883`) | K/Q Pairs | `is_poetry` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **13** | 25 | 416 | **8** | 0 | 0 | 1 | 0 | **1** (`13:6`) | `false` (`0` `\n`) | `""` |
| **14** | 29 | 479 | **7** | 0 | 0 | 1 | 0 | **5** (`14:2, 6, 7, 12, 13`) | `false` (`0` `\n`) | `""` |
| **15** | 38 | 587 | **10** | 0 | 0 | 0 | **1** (`15:5`) | **1** (`15:25`) | `false` (`0` `\n`) | `""` |
| **16** | 20 | 363 | **6** | 0 | 0 | 1 | 0 | **4** (`16:6, 15, 17, 18`) | `false` (`0` `\n`) | `""` |
| **Total** | **112** | **1,845** | **31** | **0** | **0** | **3** | **1** | **11 / 11** | **All prose** | **`""`** |

### Critical Locks Verified
- **Divine Name (`H3068`):** Exact per-verse match across all 3 tiers (`31/31`: `OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` all-caps `LORD`). Confirmed `H3069=0`, `H136=0`, `H3050=0`, `H7585=0`.
- **`15:5` `tzaraat` (`H6879`) HARD LOCK:** `afflicted-with-skin-disease` (`OAV`), `afflicted with a skin disease` (`OLV`/`ODV`); **`0`** raw-file matches for `\b(leprosy|leper|lepers|leprous)\b` across `ch_13..16.json` (English; Greek `λελεπρωμένος` cited only in `15:5` note).
- ***Ketiv/Qere* (`11/11`):** Every pair verified directly against `sources/morphhb/wlc/2Kgs.xml` (`13:6; 14:2, 6, 7, 12, 13; 15:25; 16:6 [with WLC n="k" note!], 15, 17, 18`). Primary tiers follow *Qere*; all 11 `exegetical_note` entries cite both `Ketiv` and `Qere`.
- **OSHB Traps & Gloss Locks:**
  - `13:3` `אַף` (`H639`) = **`anger`** across all 3 tiers (NOT *also/yea*).
  - `13:14` deathbed cry matches `2KI 2:12` **verbatim** across all 3 tiers (`“My father, my father! [The] chariots of Israel and its horsemen!”` / `“My father, my father! The chariots of Israel and its horsemen!”`).
  - `14:10` pausal `2ms` `עִמָּךְ` (false `Sp2fs` tag) rendered masculine (`you/your`) addressing King Amaziah.
  - `15:25` `שָׁלִישׁ` (`H7991`) = `royal-officer [adjutant]` / `royal officer` / `high-ranking officers` (NOT *sistrum*).
  - `14:22; 16:6` `אֵילַת`/`אֵילוֹת` (`H359`) = **`Elath`/`Eloth`** across all 3 tiers (NOT *grove of lofty trees*).
  - All glossary-locked terms checked (`H842`, `H1116`, `H1285`, `H1368`, `H1823`, `H2416`, `H2428`, `H3068`, `H3678`, `H4196`, `H4503`, `H5262`, `H5930`, `H6879`, `H7676`, `H7991`, `H8002`, `H8199`, `H8441`, `H8451`).
- **WLC *Paseq* Marks Verified:** `13:3, 14, 16, 21` (1 each, matching `2Kgs.xml`).
- **Prose Lock:** All `112` verses strictly `is_poetry: false`, `0` `\n` line breaks (including `14:9` fable and `13:14` cry).
- **Qumran/DSS:** **`0` DSS readings cited** (`13:1, 14:1, 15:1, 16:1` confirm no extant Qumran fragments exist for `2KI 13–16`; `14:7, 25` mention the geographical "Dead Sea").
- **Multi-Verse Quotes:** `14:9` (`“`, 1 open / 0 close) and `14:10` (0 open / 1 close `”`) follow the established `2KI 1–12` chapter-wide quotation convention (22 multi-verse spans across chs. 1–12); chapter-level curly quotes are 100% balanced.

---

## 2. Itemized Surgical Edits Applied (`11` Field Edits)

| # | Ref | Field | Before | After | Source / Rationale |
|---:|---|---|---|---|---|
| 1 | `13:3` | `exegetical_note` | `is mis-tagged as an adverbial particle (HTa) in the morphological database,` | `is mis-tagged as an adverbial particle in the morphological database,` | Public note hygiene: removed raw OSHB morph tag leak `HTa`. |
| 2 | `13:25` | `exegetical_note` | *(ended at `oracle in v. 19.`)* | Added: `Because singular לָקַח (‘he had taken’) lacks an explicit subject—grammatically pointing to Ben-hadad, yet historically referring to Hazael’s conquests during Jehoahaz’s reign (10:32–33; 13:3, 22)—OAV and OLV retain ‘he’ while ODV clarifies ‘Hazael.’` | Fidelity transparency: documents `ODV` resolving the ambiguous `he` (`לָקַח`) to `Hazael` while `OAV`/`OLV` keep `he`. |
| 3 | `14:10` | `exegetical_note` | `as a second-person feminine singular suffix (Sp2fs), whereas` | `as a second-person feminine singular suffix, whereas` | Public note hygiene: removed raw OSHB morph tag leak `Sp2fs`. |
| 4 | `14:27` | `exegetical_note` | `Swete reads τὸ σπέρμα ‘the seed’ instead of MT שֵׁם ‘name’).` | `Swete reads τὸ σπέρμα ‘the seed’ instead of MT שֵׁם ‘name,’ and ἐκ χειρὸς ‘from the hand of’ instead of MT בְּיַד ‘by the hand of’).` | Witness accuracy: notes major Swete LXX preposition reversal (`ἐκ χειρὸς` vs. MT `בְּיַד`). |
| 5 | `15:16` | `literary` | `because they did not open to him; therefore he sacked it` | `because it did not open; therefore he sacked it` | MT fidelity: `כִּי לֹא פָתַח` is 3ms singular with no `לוֹ` (`to him`); previous `OLV` echoed LXX `ὅτι οὐκ ἤνοιξαν αὐτῷ`. |
| 6 | `15:16` | `exegetical_note` | `Grammatical anomaly: הֶהָרוֹתֶיהָ (‘all its pregnant women,’ H2030)` | `Grammatical anomaly: הֶהָרוֹתֶיהָ (‘its pregnant women,’ H2030)` | Hebrew-to-gloss precision: `כָּל־` precedes `הֶהָרוֹתֶיהָ` and is not part of that word. |
| 7 | `15:36` | `literary` | `Now the rest of the acts of Jotham, and all that he did,` | `Now the rest of the acts of Jotham that he did,` | Removed LXX-harmonized addition `and all` (`καὶ πάντα`); MT reads compactly `אֲשֶׁר עָשָׂה` (no `וְכָל־`). |
| 8 | `15:36` | `dynamic` | `The rest of the events of Jotham’s reign and everything he did are recorded` | `The rest of what Jotham did during his reign is recorded` | Removed LXX-harmonized addition `and everything`; crisp idiomatic match to MT `אֲשֶׁר עָשָׂה`. |
| 9 | `16:10` | `literary` | `sent to Uriah the priest a model of the altar, and its pattern,` | `sent to Uriah the priest a likeness of the altar, and its pattern,` | Glossary lock (`H1823` `דְּמוּת` = `likeness`). |
| 10 | `16:17` | `literary` | `and put it on a stone pedestal.` | `and put it on a stone pavement.` | Lexical accuracy: `מַרְצֶפֶת אֲבָנִים` (`H4837`, from `רָצַף` *pave*) is a paved stone floor/pavement, matching `OAV`/`ODV`, not a raised `pedestal`. |
| 11 | `16:18` | `exegetical_note` | `reflected in Swete τὸν θεμέλιον τῆς καθέδρας ‘the foundation of the seat’)` | `reflected in Swete τὸν θεμέλιον τῆς καθέδρας ‘the foundation of the seat,’ where Swete also shifts to singular ᾠκοδόμησεν ‘he built’ and ἐν οἴκῳ Κυρίου ‘in the house of the Lord’ against MT בָּנוּ בַבַּיִת ‘they had built in the house’)` | Witness accuracy: records Swete’s additional divergences in the same clause. |

*(Note: 10 `edit_file` replacements total; `15:36` combined `literary` and `dynamic` into one edit block, shown above as rows 7–8 for item-by-item clarity — 11 discrete field updates.)*

---

## 3. Mandatory Verification Output

### `export_bible.audit_ot_chapter('2KI', c, ...)`
```
13 ([], [])
14 ([], [])
15 ([], [])
16 ([], [])
```

### Automated Hard-Lock & Hygiene Scan
- **`H3068`:** `31` (`ch 13`: 8, `ch 14`: 7, `ch 15`: 10, `ch 16`: 6) — 100% per-verse exact match across all 3 tiers; `0` all-caps `LORD`.
- **`leprosy|leper|lepers|leprous`:** **`0`** matches across all 4 chapters.
- **Raw tags / internal filenames (`HTa`, `HV*`, `Sp2fs`, `brief_*.md`, `CHARTER.md`, `*.xml`, `OSHB`, `AUDIT`, `glossary #`, `offset`):** **`0`** matches after edits.
- **ASCII quotes / stray `*` or `_` / single `[...]` in `OLV`/`ODV` / doubled adjacent words / `\n`:** **`0`** matches.
- **`auditor_model`:** `""` in all 4 chapter files.
