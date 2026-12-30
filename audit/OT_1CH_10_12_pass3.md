# Pass 3 Audit Report — 1 Chronicles (`1CH`) Chapters 10–12

- **Scope:** `1CH 10–12` (`102` verses, `1,219` WLC tokens: `ch 10` = `14` vv / `204` tok; `ch 11` = `47` vv / `520` tok; `ch 12` = `41` vv / `495` tok)
- **Method:** Strict Two-Stage Blind Back-Translation Audit (Stage 1 English-only blind read & back-translation; Stage 2 comparison against MT/WLC, Swete `LXX-B`, `brief_1CH.md`, `glossary_historical.json`, and `CHARTER.md` v2.0)
- **Stamp Applied (`auditor_model` on all 3 chapters):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Gate (`export_bible.audit_ot_chapter`):**
  - `1CH 10`: `([], [])` — **PASS**
  - `1CH 11`: `([], [])` — **PASS**
  - `1CH 12`: `([], [])` — **PASS**

---

## 1. Stage 1 — Blind Back-Translation Summary (Pre-Source)

Reading only the English `OAV`, `OLV`, and `ODV` strings across all `102` verses confirmed high narrative coherence, accurate preservation of numbers and genealogy rosters, and clean poetic lineation. Back-translation flagged four specific points for Stage 2 source inspection:

1. **`11:18` (`OLV`):** `OAV` read *“poured it out as a drink-offering to YHWH”* and `ODV` read *“as an offering to Yahweh,”* whereas `OLV` read only *“poured it out to Yahweh”* — check whether MT uses a libation verb (`נָסַךְ`).
2. **`12:19` (Amasai’s oracle, 7 lines):** `OAV` read singular *“your helper”* and perfect *“has helped you,”* while `OLV`/`ODV` read plural *“those/all who help you”* and present *“helps you”* — check MT participle number and Qatal tense.
3. **`12:20` (`OAV`/`OLV` referent):** *“yet they did not help them”* was momentarily ambiguous pre-source (Manassites vs. David and his men as subject) — check MT `וְלֹא עֲזָרֻם` and clarify.
4. **`12:24` (`ODV`):** `ODV` read *“numbers of the armed warriors,”* omitting *chiefs/leaders* present in `OAV` and `OLV` — check MT `רָאשֵׁי`.
5. **`12:41` (`ODV`):** Repeated intensifier *“abundant food … plentiful supplies”* — check whether MT has a single `לָרֹב`.

*(Also noted pre-source: `10:13–14` Saul’s verdict clearly communicated unfaithfulness, consulting a medium, failing to inquire of/seek Yahweh, Yahweh putting Saul to death, and transferring the kingdom to David; `11:20–21` consistently rendered `the Three`; `12:25–38` tribal tallies were unambiguous and matched across all three tiers.)*

---

## 2. Stage 2 — Source, Lock & Apparatus Verification

| Gate / Lock | Required | Verified Result | Status |
|---|---|---|---|
| `H3068` (`YHWH` / `Yahweh`) | `3 / 7 / 1`, `0` all-caps `LORD` | `ch 10`: `3`, `ch 11`: `7`, `ch 12`: `1`; `0` `LORD` | PASS |
| `H430` (`אֱלֹהִים`) / `H136` | `1 / 2 / 3`, `H136 = 0` | `ch 10`: `1`, `ch 11`: `2`, `ch 12`: `3`; `H136 = 0` | PASS |
| Locked Poetry | `12:19` `is_poetry: true`, `[7, 7, 7]` lines; other `101` vv `false`, `0` `\n` | `12:19`: `true`, `[7, 7, 7]`; all other `101` vv: `false`, `0` `\n` | PASS |
| Masoretic *Ketiv/Qere* (`8/8`) | Follow *Qere*; both `Ketiv` & `Qere` in `exegetical_note` | `11:11, 17, 20, 44; 12:3, 6, 16, 19` — all `8/8` verified (`11:20` `ולא`/`וְלוֹ`; `11:11; 12:19` `השלושים`/`הַשָּׁלִישִׁים`) | PASS |
| `ch 12` Swete `+1` Shift | `12:4–5` merged; `12:6–41` = Swete `12:5–40` (`MT 12:41` = `ch_12[40]`) | `100%` of `12:6–41` notes explicitly document `12:(n−1)` | PASS |
| Lexical & Crux Locks | `10:10` *skull*; `10:13–14` *unfaithfulness* / *medium* / *seek*; `11:19` NO *who went*; `11:23` *stature*; `12:24` `OLV` *leaders*; `12:39` *whole/undivided heart* | All verified verbatim across required tiers | PASS |
| Short-Verse Ratios (`<= 4` tok) | `ch 11`: `6` vv, `ch 12`: `3` vv inside `[0.85, 4.20]` | `ch 11`: `1.50–1.75`; `ch 12`: `1.00–1.50` | PASS |
| Muster Tallies (`12:25–38`) | Match MT numerals | `6,800; 7,100; 4,600; 3,700; 22; 3,000; 20,800; 18,000; 200; 50,000; 1,000; 37,000; 28,600; 40,000; 120,000` (total `340,822` incl. `1,222` named leaders/commanders) — exact across all 3 tiers | PASS |
| Qumran / DSS Citations | `0` DSS citations for `1CH` | `0` found | PASS |
| Public Note & Tier Hygiene | Zero internal filenames, raw XML/OSHB tags, meta-language (`locked`/`primary tiers`), ASCII quotes, stray `*`/`_`, `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, doubled words; balanced curly quotes | `0` violations across `102` vv × `4` fields (`408` strings) | PASS |

### Nuance Checked & Retained (No Edit Needed)
- **`12:19` (Amasai’s oracle):** MT `לְעֹזְרֶךָ` (collective singular participle; Swete `12:18` plural `τοῖς βοηθοῖς σου`) and resultative Qatal `עֲזָרְךָ`. Retaining literal singular *“your helper”* / *“has helped you”* in `OAV` alongside natural plural *“those/all who help you”* / present *“helps you”* in `OLV`/`ODV` (documented in `exegetical_note`) is accurate and idiomatic.

---

## 3. Itemized Surgical Edits Applied

| File / Ref | Field | Before | After | Source Rationale |
|---|---|---|---|---|
| `ch_10.json` | `auditor_model` | `""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Pass 3 stamp (`0` textual errors found in `ch 10`). |
| `ch_11.json` (`11:18`) | `literary` | `…he poured it out to Yahweh.` | `…he poured it out as a drink offering to Yahweh.` | Preserves the cultic Piel verb `וַיְנַסֵּךְ` (*libation / drink offering*, Swete `ἔσπεισεν`), aligning `OLV` with `OAV` and `ODV`. |
| `ch_11.json` | `auditor_model` | `""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Pass 3 stamp. |
| `ch_12.json` (`12:20`) | `exegetical_note` | *(no explicit comment on `וְלֹא עֲזָרֻם`)* | Inserted: `MT וְלֹא עֲזָרֻם (‘yet they did not help them,’ Swete LXX 12:19 καὶ οὐκ ἐβοήθησαν αὐτοῖς) leaves the plural pronouns syntactically compressed, referring to David and his men not aiding the Philistines (as explained by the following clause ‘sent him away,’ though some read the Manassites as subject).` | Resolves Stage 1 blind back-translation pronoun referent ambiguity transparently in the apparatus while keeping `OAV`/`OLV` faithful to 3mp Hebrew. |
| `ch_12.json` (`12:24`) | `dynamic` | `These are the numbers of the armed warriors who came to David…` | `These are the numbers of the leaders of the armed troops who came to David…` | Restores MT `רָאשֵׁי` (*chiefs / leaders*), omitted in prior `ODV`. |
| `ch_12.json` (`12:41`) | `dynamic` | `…brought abundant food on donkeys, camels, mules, and oxen—plentiful supplies of flour…` | `…brought food on donkeys, camels, mules, and oxen—abundant supplies of flour…` | Eliminates doubled rendering (*abundant … plentiful*) of single Hebrew `לָרֹב`. |
| `ch_12.json` | `auditor_model` | `""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Pass 3 stamp. |
