# Pass 2A Fidelity Audit — Isaiah (`ISA`) 28–31

**Scope:** `ISA 28:1–31:9` (`4` chapters, `95` verses, `1,354` WLC/OSHB tokens)
**Role:** Pass 2A Fidelity Auditor (`auditor_model` left `""` for Pass 3)
**Sources:** MT/WLC (`data/ot/ISA/ch_28..31.json`), OSHB morph, BDB (1906), Swete LXX (1909–1930, embedded `lxx_text`), `data/ot/glossary_major_prophets.json`, `data/ot/ISA/brief_ISA.md`, and Charter v2.0.
**Edits Applied:** `5` surgical, source-verified fixes (`ch_29.json`: `1`; `ch_30.json`: `4`).

---

## 1. Quantitative Hard Locks & Structural Parity

| Check | Target / Ground Truth | Verified | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `4` ch / `95` vv / `1,354` tok (`28`: `29`/`380`, `29`: `24`/`326`, `30`: `33`/`492`, `31`: `9`/`156`) | Exact match | PASS |
| Poetic Formatting & `\n` Parity | `95/95` `is_poetry: true`, exact `\n` parity across `OAV`/`OLV`/`ODV` | `95/95` exact | PASS |
| Poetic Word-Ratio Bounds | `0.85 <= word_ratio <= 4.2` across all `285` verse-tier pairs | `0` out-of-range | PASS |
| `H3068` (`יְהוָה`) | `27×` (`28`: `5`, `29`: `5`, `30`: `11`, `31`: `6`) | `27/27` (`YHWH` / `Yahweh` / `Yahweh`) | PASS |
| `H3069` (`אֲדֹנָי יְהוִה`) | `3×` (`28:16`, `28:22`, `30:15`) | `3/3` (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | PASS |
| Total Tetragrammaton / `LORD` | `30` exact; `0` all-caps `LORD` | `30/30`; `0` `LORD` | PASS |
| `H7585` (`שְׁאוֹל`) | `2×` (`28:15`, `28:18`) | `2/2` `Sheol` across all 3 tiers | PASS |
| Masoretic *Ketiv/Qere* | `5` vv / `6` pairs (`28:15 [double]`, `29:11`, `30:5`, `30:32`, `30:33`) | `5/5` follow *Qere*, *Ketiv* noted accurately | PASS |
| Special Anchors | `28:10, 13` echo parity; `29:13` Swete LXX; `30:33` *Topheth* (`H8613`) | All verified exact across all 3 tiers | PASS |
| `auditor_model` | `""` (reserved for Pass 3) | `""` on `ch_28..31` | PASS |

---

## 2. Programmatic Apparatus, Frequency & Swete Greek Verification

- **Swete Greek quotes (`exegetical_note`):** `58/58` verbatim matches against `data/ot/ISA/ch_28..31.json` `lxx_text` (`0` mismatches after removing non-Swete comparative Greek `σπονδαί` in `30:1`).
- **OT *hapax legomenon* claims:** Checked programmatically across all `929` WLC chapter JSON files in `data/ot/`. All `22` Strong’s-level hapax claims (`H6417`, `H4774`, `H3261`, `H4702`, `H7795`, `H5567`, `H2017`, `H2357`, `H2622`, `H1707`, `H3586`, `H4123`, `H4386`, `H7729`, `H985`, `H3670`, `H2548`, `H7371`, `H4273`, `H4858`, `H5311`, `H8613`) verified **`1×` OT**! One inaccurate hapax tag (`30:14` `H3344`, actually **`9×` OT** though noun form `יָקוּד` is unique) was corrected.
- **Rare-form / cross-reference checks:** `H6843` (`28:5`: `ISA 28:5`, `EZK 7:7, 10`), `H6673` (`28:10`: only `HOS 5:11` outside `ISA 28:10, 13`), `H8386 + H592` (`29:2`: only `LAM 2:5` outside `ISA 29:2`), `קְדוֹשׁ יַעֲקֹב` (`29:23`: `1×` OT), `H5183` (`30:15/30`: `8×` OT), `H8612` (`30:33` note: `9×` OT outside `H8613`), `JOS 10:24` `הֶהָלְכוּא` (`28:12`), `ISA 14:29` `שָׂרָף מְעוֹפֵף` (`30:6`), and `ISA 25:5` `עָנָה II H6031` (`31:4`) all confirmed exact.
- **Note Strong’s alignment:** `30:5` cites `H887` (`בָּאַשׁ`) specifically to gloss *Ketiv* `הבאיש` (legitimate); all other cited Strong’s tags exist in their respective verses.
- **Woe-oracle numbering:** Confirmed #1 (`28:1`), #2 (`29:1`), #3 (`29:15`), #4 (`30:1`), #5 (`31:1`).
- **MT/EV versification brackets in notes:** All checked exact (`28:23` `Ps 49:2 [EV 49:1]`, `29:6` `Ps 18:8–16 [EV 18:7–15]`, `29:16` `Isa 64:7 [EV 64:8]`, `30:2` `Ps 36:8 [EV 36:7]`, `30:7` `Ps 89:11 [EV 89:10]`, `30:27` `Ps 20:2 [EV 20:1]`, `31:1` `Ps 20:8 [EV 20:7]`, `31:3` `Isa 9:11 [EV 9:12]`).
- **`1QIsaᵃ` claims:** None present in `ISA 28–31` notes (`0` unverified scroll citations).

---

## 3. Hygiene & Typography Audit

- **ASCII quotes (`"` / `'`):** `0`
- **Curly quote balance (stream-level per chapter × tier, `12/12` streams):** `final_depth=0, max_depth=1, err=None` (multi-verse quotes in `28:9–10`, `28:16–19`, `29:13–14`, `29:22–24`, `30:1–5`, `30:10–11`, `30:12–14`, `31:4–5` all open and close cleanly). Single curly quotes in notes balanced (`0` unclosed or nested).
- **`OLV`/`ODV` register locks:** `0` `behold`, `0` `shall`, `0` archaic pronouns/verbs, `0` contractions, `0` single `[...]` brackets.
- **Cleanliness:** `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`).

---

## 4. Itemized Surgical Edits Applied

| Ref | Field | Issue | Fix Applied |
|---|---|---|---|
| **`ISA 29:13`** | `exegetical_note` | Implied Swete LXX maps `μάτην` solely to `וַתְּהִי` rather than paraphrasing the clause | Tightened `renders וַתְּהִי as μάτην (‘in vain’)` → `renders the clause with μάτην (‘in vain’)` |
| **`ISA 30:1`** | `exegetical_note` | Non-Swete classical Greek token `σπονδαί` inside note could be confused with a quoted LXX reading | Changed `(like Greek σπονδαί; compare Septuagint ...)` → `(like classical Greek spondai, libations poured to seal a truce; compare Septuagint ...)` |
| **`ISA 30:6`** | `dynamic` | `darting venomous serpents` softened Hebrew `שָׂרָף` (`H8314`, *fiery/burning*) relative to `OAV`/`OLV` | Updated `darting venomous serpents,` → `darting fiery serpents,` |
| **`ISA 30:14`** | `exegetical_note` | **Factual error:** labeled `H3344` a *biblical hapax*; `H3344` (`יָקַד`) occurs **`9×` OT** (`Lev 6:2, 5, 6; Deut 32:22; Isa 10:16; 30:14; 65:5; Jer 15:14; 17:4`), while only the **noun form `יָקוּד`** is a hapax | Replaced `(biblical hapax יָקוּד H3344)` → `(יָקוּד, hapax noun form tagged under יָקַד H3344 ‘burn / kindle’, 9× OT)` |
| **`ISA 30:33`** | `dynamic` | `endless wood` slightly overstated Hebrew `הַרְבֵּה` (*much / abundant*) | Tightened `and endless wood,` → `and abundant wood,` |

---

## 5. Post-Edit Pipeline Gate Results

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ch_28`: **`([], [])`** (`auditor_model: ""`)
  - `ch_29`: **`([], [])`** (`auditor_model: ""`)
  - `ch_30`: **`([], [])`** (`auditor_model: ""`)
  - `ch_31`: **`([], [])`** (`auditor_model: ""`)
- **`pipeline/verify_major_prophets.py` (`ISA 28–31`):** **`0`** non-auditor issues (only expected `[ERR] ISA 28..31: missing auditor_model` for Pass 3).
- **Verdict:** **PASS (Pass 2A Complete — Ready for Pass 3 Final Audit).**
