# Pass 2B Literary & Clean-Room Audit Report — Job (`JOB`) Chapters 10–14

- **Scope:** `JOB 10–14` (`5` chapters, `117` verses, `880` WLC tokens; `2` prose, `115` poetry)
- **Status:** **PASS** (`auditor_model: ""` intentionally left blank for Pass 3)
- **Total Surgical Edits Applied:** **`110`** field edits across `ch_10.json`–`ch_14.json` (`109` `OLV`, `1` `ODV` [`10:12`]; `0` `OAV` changes; `0` `exegetical_note` changes)

---

## 1. Automated Gate Verification

| Gate | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 10..14)` | **`([], [])`** across all 5 chapters |
| `verify_wisdom.verify_range("JOB", range(10, 15))` | **`0` non-auditor issues, `0` warnings** (`5` expected `missing auditor_model` notices for Pass 3) |
| `auditor_model` | `""` on `ch_10.json`–`ch_14.json` |
| Prose / Poetry Split | **`2` prose** (`11:1`, `12:1`; `0` `\n`) / **`115` poetry** (`100%` 3-tier `\n` parity) |
| Word Ratio Span (`[0.85, 4.20]`) | **`[1.00, 3.67]`** |
| Tetragrammaton (`H3068`) | **`1` (`12:9`)**: `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`); `0` `LORD` |
| `Sheol` Hard Lock (`H7585`) | **`2/2` (`11:8`, `14:13`)** across all 3 tiers |
| Masoretic *Ketiv/Qere* | **`3/3` verses, `4` pairs** (`10:20` [2×], `13:15`, `14:5`) — Qere primary |
| Typography & Hygiene | **`0` ASCII quotes, `100%` balanced curly quotes, `0` `behold`, `0` `shall`/contractions/archaicisms/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language** |

---

## 2. Pass 2A Hard Locks Preserved

- **`JOB 13:20` (`OLV`):** Untouched — preserves **`do not inflict two things`**.
- **`JOB 11:20` (`ODV`):** Untouched — preserves **`from them`**.
- **`JOB 12:21` (`exegetical_note`):** Untouched — documents `H4206` (`מְזִיחַ` unique in this spelling; cf. `מֵזַח` in `Ps 109:19; Isa 23:10` — verified `3×` total in WLC).
- **`JOB 10:22` (`exegetical_note`):** Untouched — preserves Swete LXX versification merger note (`MT 10:22` merged into `Swete 10:21`).

---

## 3. Clean-Room De-Echoing & Poetic Highlights

### Iconic Passages Audited & Refreshed
- **`10:8–12` (Sculpting & Cheesemaking Meditation):**
  - `10:8` `OLV`: *“Your own hands sculpted and made me, / yet from every side you swallow me whole.”* (de-echoes ESV/NIV *“fashioned and made me”*; preserves `בָּלַע`).
  - `10:9` `OLV`: *“Please remember you shaped me like clay— / will you turn me back into dust?”* (removes stilted *“I plead”*).
  - `10:10` `OLV`: *“Did you not pour me out as milk / and set me thick like curd?”* (breaks near-universal KJV/ESV/NIV verbatim phrasing).
  - `10:11` `OLV`: *“You clothed me in skin and flesh, / and wove me through with bones and sinews.”* (de-echoes verbatim ESV/NIV *“knit me together”*).
  - `10:12` `OLV`: *“Life and steadfast love you showed me, / and your constant care guarded my spirit.”* (de-echoes ESV *“granted me life and steadfast love”*; retains `שָׁמַר` link to `10:14`); **`ODV`**: *“unfailing love”* → **`loyal love`** (de-NIVs cliché).
- **`11:7–9` (Cosmic Dimensions of Wisdom):**
  - `11:7` `OLV`: *“Can you search out the depths of God, / or reach the utmost bound of the Almighty?”*
  - `11:8` `OLV`: *“Heights of the heavens—what can you do? / Deeper than Sheol—what can you know?”* (restores elliptical Hebrew fronting `גָּבְהֵי שָׁמַיִם`; keeps `Sheol`).
  - `11:9` `OLV`: *“Longer than the earth is its span, / and wider than the sea.”*
- **`12:7–10` (Creation Interrogated & Sole Poetic `H3068`):**
  - `12:7–8` `OLV`: mirrors repeated `וְתֹרֶךָּ` (*“instruct you”* ×2) while de-echoing KJV/ESV *“birds of the heavens”* → *“birds of the sky”* and *“declare it to you”* → *“recount it to you”*.
  - `12:9` `OLV`: *“Who among all these does not know / that the hand of Yahweh has done this?”* (preserves `Yahweh` and `Isa 41:20` echo).
  - `12:10` `OLV`: *“Within his hand lies the life of every living creature, / and the breath of all mortal flesh.”* (links `hand` directly to `12:9`).
- **`13:15` (Famous K/Q Crux — Qere `לוֹ`):**
  - `OLV`: *“Let him kill me—still I will hope in him; / yet I will press my case to his face.”* (breaks KJV/ESV verbatim cadence while keeping defiant Qere fidelity and courtroom punch).
- **`14:1–2` (Human Fragility):**
  - `14:1` `OLV`: *“A human, born of woman, / lives brief days, brimming with turmoil.”*
  - `14:2` `OLV`: *“He opens like a flower and quickly dries; / he slips past like a shadow and never stays.”*
- **`14:7–14` (Felled Tree vs. Mortal Death & `Sheol` Shelter):**
  - `14:7–9` `OLV`: *“A tree still keeps some hope: / cut it down, and it greens once more, / its young shoots refusing to stop.”* … *“at the mere scent of water it bursts into bud / and puts out boughs like a fresh sapling.”*
  - `14:10–12` `OLV`: sharpens `גֶּבֶר` vs. `אָדָם` contrast (*“a strong man dies and wastes powerless”*), preserves `heavens` in `14:12`.
  - `14:13` `OLV`: drops archaic *“Oh, that”* → *“If only you would hide me inside Sheol, / shelter me until your anger passes, / fix a date for me, and remember me!”* (`Sheol` retained).
  - `14:14` `OLV`: *“If a man dies, can he live again? / Through every day of my hard service I would wait, / until my relief arrived.”*

### Per-Chapter Edit Counts & Notable Archaicism / Accuracy Cleanups
- **`ch 10` (`19` edits: `18` `OLV`, `1` `ODV`):** vv. `1–3, 6–13, 15–20, 22` (`OLV`), `12` (`ODV`). Restored theophanic irony `shine` (`הוֹפָעְתָּ`) and `labor` (`יְגִיעַ`) in `10:3`; removed *“Would that I had”* (`10:18`); tightened `10:20` K/Q plea (*“brighten a moment”*); sharpened `אֹפֶל` *inclusio* in `10:22`.
- **`ch 11` (`19` edits, `OLV`):** vv. `2–20`. Removed *“Oh, that”* (`11:5`), *“aright”* (`11:13`), and verbatim ESV phrasing in `11:2–4, 6–11, 14–20`; restored `remits a share of your iniquity` (`נָשָׁה`, `11:6`), `foals a human` (`11:12`), `cast firm` (`מֻצָק`, `11:15`).
- **`ch 12` (`24` edits, `OLV`):** vv. `2–25`. Restored `With him ... to him` symmetry (`12:13, 16`), `overturn the earth` (`הָפַךְ`, `12:15`), `marches ... barefoot` (`שׁוֹלָל`, `12:17, 19`), `long-established` (`אֵתָנִים`, `12:19`), `slackens` (`רִפָּה`, `12:21`).
- **`ch 13` (`26` edits, `OLV`):** vv. `2–19, 21–28` (`13:20` untouched). Removed *“Oh, that”* (`13:5`), *“Hold your peace”* (`13:13`), and archaic *“let not dread”* (`13:21`); sharpened courtroom cadence across `13:2–19, 21–28`.
- **`ch 14` (`22` edits, `OLV`):** vv. `1–22`. Removed *“Oh, that”* (`14:13`) and *“countenance”* (`14:20`); echoed `plaster` (`טָפַל`, `14:17` ↔ `13:4`) and Hebrew reflexive `עָלָיו ... עָלָיו` (`14:22`).

---

## 4. Handoff

Ready for **Pass 3 Final Sign-Off & `auditor_model` stamping**. No blocking issues or warnings remain.
