# Pass 2A Exegetical Fidelity & Apparatus Audit — 2 Chronicles (`2CH`) 12–16

> **Scope:** `2CH` chapters `12, 13, 14, 15, 16` (`86` prose verses, `1,344` WLC/OSHB tokens — Milestone H4)
> **Governance:** `CHARTER.md` v2.0 | `brief_2CH.md` | `glossary_historical.json`
> **Auditor Status:** Pass 2A complete (`15` surgical edits applied across `12` verses; `auditor_model` intentionally left `""` for Pass 3)
> **Automated Gate:** `export_bible.audit_ot_chapter` returned `([], [])` on all `5` chapters; custom lock suite returned **`TOTAL ERRORS: 0`**

---

## 1. Quantitative & Lock Verification Summary

| Chapter | Verses | Tokens | `is_poetry: true` | `\n` | `H3068` (`YHWH`/`Yahweh`) | `H430` | `H136` | K/Q (v/p) | Swete LXX Alignment | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| `12` | `16` | `253` | `0` | `0` | `11` | `0` | `0` | `0/0` | `16/16` (1:1) | `([], [])` | `""` |
| `13` | `23` | `363` | `0` | `0` | `11` | `10` | `0` | `2/2` | `23/23` (`13:23` = Swete `14:1`) | `([], [])` | `""` |
| `14` | `14` | `217` | `0` | `0` | `11` | `6` | `0` | `0/0` | `14/14` (`14:1–14` = Swete `14:2–15`) | `([], [])` | `""` |
| `15` | `19` | `252` | `0` | `0` | `10` | `8` | `0` | `0/0` | `19/19` (1:1) | `([], [])` | `""` |
| `16` | `14` | `259` | `0` | `0` | `5` | `1` | `0` | `0/0` | `14/14` (1:1) | `([], [])` | `""` |
| **Total** | **`86`** | **`1,344`** | **`0`** | **`0`** | **`48`** | **`25`** | **`0`** | **`2/2`** | **`86/86` verified** | **`5/5` pass** | **All `""`** |

- **Divine Name Lock:** `48/48` `H3068` tokens verified per-verse (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, zero all-caps `LORD`). Zero `H3069`, `H3050`, or `H136`.
- **Prose Lock:** `86/86` strictly `is_poetry: false`, `0` `\n` line breaks.
- **Formatting & Quote Gates:** Zero single `[...]` in `OLV`/`ODV`; zero straight ASCII quotes (`'`/`"`); zero stray markdown italics in `exegetical_note`; 100% balanced curly single and double quotes across all chapters (`12:7–8`, `13:4–12`, `15:2–7`, and `16:7–9` multi-verse speech pairs verified balanced).
- **Qumran / DSS Gate:** `0` Qumran/DSS citations across all `86` verses (`4Q118` preserves only `2CH 28:27–29:3`).
- **Public Note Hygiene Gate:** `0` remaining internal filenames, XML/OSHB tags, or meta-language (`WLC tokens`, `primary tiers`, `locked`, `Overrides`, etc.).

---

## 2. Source-Verified Critical Checks

### A. Masoretic *Ketiv/Qere* (`2` vv / `2` pairs — primary text follows *Qere*, notes cite both)
- **`13:14`:** *Ketiv* `מחצצרים` / *Qere* `מַחְצְרִים` (`H2690` Hiphil ptc., *sounding trumpets*). All three tiers follow *Qere*; note cites both forms (cleaned meta-language).
- **`13:19`:** *Ketiv* `עפרון` (*Ephron*, cf. Swete `Ἐφρών`) / *Qere* `עֶפְרַיִן` (*Ephrain*). All three tiers follow *Qere*; note cites both forms (cleaned meta-language).

### B. Swete `LXX-B` (`2Ch`) `-1` Versification Shift (`13:23` & ALL `ch 14`)
Verified directly against `sources/LXX-Swete-1930/00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv` (word IDs `255673..257709`):
- **`13:23` (= Swete `14:1`):** `Καὶ ἀπέθανεν Ἀβιὰ μετὰ τῶν πατέρων αὐτοῦ... ἐν ταῖς ἡμέραις Ἀσὰ ἡσύχασεν ἡ γῆ Ἰούδα ἔτη δέκα.` Accurately noted as Swete/EV `14:1` (not missing from Greek).
- **`14:1–13` (= Swete `14:2–14`):** All `13` apparatus notes paired accurately against the true shifted Greek verse (e.g., `14:5` = Swete `14:6` omitted `וַיִּבֶן`; `14:7` = Swete `14:8` Benjamin `250,000`; `14:8` = Swete `14:9` `ἐν χιλιάσιν`; `14:9` = Swete `14:10` `κατὰ βορρᾶν Μαρείσης`; `14:12–13` = Swete `14:13–14` `Γεδώρ`).
- **`14:14` (= Swete `14:15`):** Verified verbatim against Swete source: `καί γε σκηνὰς κτήσεων, τοὺς Ἀμαζονεῖς, ἐξέκοψαν, καὶ ἔλαβον πρόβατα πολλὰ καὶ καμήλους, καὶ ἐπέστρεψαν εἰς Ἰερουσαλήμ.` Gloss `τοὺς Ἀμαζονεῖς` accurately documented in `14:14` note.

### C. Morph Traps, Lexical Locks & WLC XML Verification
- **`12:5`:** Genuine `וְאַף` (`H637` *also*) → *and also I* / *so I also* / *so I too*. Pass.
- **`12:12`:** False `HTa` `אַף` (`H639` noun *anger*, NOT *also*) → *the anger of YHWH/Yahweh turned back/away from him*. Corroborated by Swete `ὀργὴ Κυρίου`. Pass.
- **`13:3`:** Mid-verse *pisqa* (`<seg type="x-samekh">ס</seg>`) confirmed in `sources/morphhb/wlc/2Chr.xml` after first `אִישׁ בָּחוּר` and accurately noted. Pass.
- **`13:8–9`:** Plural *gods* (`לֵאלֹהִים` / `לְלֹא אֱלֹהִים`) preserved across all tiers. Pass.
- **`13:9`:** `H352` `אֵילִם` → *seven rams* across all tiers (NOT *leaders*). Pass.
- **`13:22`:** `H4097` `מִדְרָשׁ` → *treatise [midrash]* (`OAV`), *treatise* (`OLV`), *commentary* (`ODV`); note cites `24:27` and Swete `ἐπὶ βιβλίῳ`. Pass.
- **`14:4`:** `H2553` `חַמָּן` → *incense-altars* / *incense altars* across all tiers; note cites epigraphic evidence and older gloss *sun-pillars*. Pass.
- **`16:4`:** WLC `n="1"` on `בֶּן` (no joining maqqef with `הֲדַד`, unlike `16:2`) verified in `2Chr.xml` and accurately noted. Pass.
- **Leitmotifs (`12–16`):** `כָּנַע` (`12:6, 7 [2×], 12; 13:18` — *humble/subdue*), `מָעַל` (`12:2` — *unfaithfully/unfaithful*), `דָּרַשׁ` (`12:14; 14:3, 6 [2×]; 15:2, 12, 13; 16:12` — *seek*) all verified consistent.
- **Cross-checks:** `11:20–22` confirmed Maacah as Rehoboam’s wife and Abijah’s mother (`15:16` note); `12:1, 13:1, 14:1, 15:1, 16:1` paragraph-start lists and `H3068`/`H430` verse lists verified 100% against source data.

---

## 3. Itemized Surgical Edits Applied (`15` edits across `12` verses)

| File | Verse | Field | Category | Before | After |
|---|---|---|---|---|---|
| `ch_12.json` | `12:1` | `exegetical_note` | Public Note Hygiene | `253 WLC tokens` | `253 Hebrew words` |
| `ch_12.json` | `12:7` | `dynamic` | Semantic Precision (`כִּמְעַט`) | `I will soon grant them a measure of deliverance,` | `I will grant them a measure of deliverance,` *(avoids double-rendering both temporal & quantitative senses)* |
| `ch_12.json` | `12:8` | `dynamic` | Clean-Room Originality | `so that they may learn the difference between serving me and serving the kingdoms of other lands.”` | `so that they may discover what it means to serve me rather than the kingdoms of other lands.”` |
| `ch_13.json` | `13:1` | `exegetical_note` | Public Note Hygiene | `363 WLC tokens` | `363 Hebrew words` |
| `ch_13.json` | `13:14` | `exegetical_note` | Public Note Hygiene | `primary tiers strictly follow Qere.` | `the translation follows the Qere.` |
| `ch_13.json` | `13:19` | `exegetical_note` | Public Note Hygiene | `primary tiers strictly follow Qere.` | `the translation follows the Qere.` |
| `ch_14.json` | `14:1` | `exegetical_note` | Public Note Hygiene | `217 WLC tokens` | `217 Hebrew words` |
| `ch_14.json` | `14:10` | `analytical` | Hebrew Fidelity (`עִמְּךָ`) | `there is none like you to help between [the] mighty and [him who has] no strength.` | `there is none beside you to help between [the] mighty and [him who has] no strength.` |
| `ch_14.json` | `14:10` | `literary` | Hebrew Fidelity & Syntax | `there is none like you to help, whether the mighty or the powerless.` | `there is none besides you to help the powerless against the mighty.` |
| `ch_14.json` | `14:12` | `literary` | Semantic Precision (`מִחְיָה`) | `and the Cushites fell until none remained alive,` | `and the Cushites fell until they could not recover,` |
| `ch_14.json` | `14:13` | `exegetical_note` | Spelling Consistency (US) | `paralysing surrounding peoples` | `paralyzing surrounding peoples` |
| `ch_15.json` | `15:1` | `exegetical_note` | Public Note Hygiene | `252 WLC tokens` | `252 Hebrew words` |
| `ch_15.json` | `15:7` | `dynamic` | Clean-Room Originality | `But as for you, be strong and do not give up, for your work will be rewarded.”` | `But as for you, stay strong and do not lose heart, for your labor will be rewarded.”` |
| `ch_16.json` | `16:1` | `exegetical_note` | Public Note Hygiene | `259 WLC tokens` | `259 Hebrew words` |
| `ch_16.json` | `16:9` | `dynamic` | Clean-Room Originality | `to strengthen those whose hearts are fully committed to him.` | `to lend his strength to those whose hearts are wholeheartedly loyal to him.` |

---

## 4. Handoff for Pass 3

All `5` chapter files (`ch_12.json`–`ch_16.json`) pass every automated and manual Pass 2A fidelity, textual-criticism, lexical-lock, clean-room, and public-note-hygiene gate with **`0` errors**. `auditor_model` remains `""` on all `5` files, ready for Pass 3 blind back-translation audit and final sign-off.
