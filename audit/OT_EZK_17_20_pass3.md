# Pass 3 Audit Report — Ezekiel (`EZK`) Chapters 17–20

**Pass:** 3 (Strict Two-Stage Blind Back-Translation & Final Certification Stamp)  
**Scope:** `translations/ot/EZK/ch_17.json` through `ch_20.json` (`114` verses: `14` poetic [`19:1–14`] / `100` prose)  
**Charter:** `CHARTER.md` v2.0 | **Brief:** `data/ot/EZK/brief_EZK.md` | **Glossary:** `data/ot/glossary_major_prophets.json`  
**`auditor_model` Stamped:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_17.json`–`ch_20.json`  
**Pass 2A Preservation:** All `4 / 4` Pass 2A `exegetical_note` edits (`18:7`, `18:13`, `19:12`, `20:28`) verified verbatim intact.

---

## 1. Strict Two-Stage Protocol Confirmation

1. **Stage 1 — Blind English-Only Read (completed BEFORE opening ANY source, lexicon, CSV, or prior audit report):**
   - Dumped and read ALL `114` verses of `EZK 17–20` (`analytical`, `literary`, `dynamic` fields ONLY — zero `hebrew`, zero `lxx_text`, zero `exegetical_note`).
   - Logged `30` blind-reading flags across awkward phrasing, pronoun/number shifts, polarity/negation ambiguity, potential conflated readings, tense mismatches, and lexical register.
2. **Stage 2 — Source Verification & Surgical Fixes:**
   - Opened `data/ot/EZK/ch_17..20.json`, `sources/morphhb/wlc/Ezek.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`119` entries, `Eze.17:1–20:49`), `brief_EZK.md`, `glossary_major_prophets.json`, `OT_EZK_17_20_pass2a.md`, and `OT_EZK_17_20_pass2b.md`.
   - Resolved every Stage 1 flag directly against MT/WLC Hebrew morphology and Swete `LXX-B`.
   - Applied **`14` surgical verse-tier edits across `13` unique verses** (`ch_17`: `2`, `ch_18`: `8` across `7` verses, `ch_19`: `1`, `ch_20`: `3`) and kept **`17` intentional literal/crux/poetic items unchanged**.
   - Verified zero commercial-translation echoes reintroduced (in fact, de-echoed `take any profit` in `18:8, 17`!).

---

## 2. Stage 2 Surgical Edits Applied (`14` Edits Across `13` Verses)

| # | Ref | Tier | Stage 1 Blind Flag & Source Justification | Before → After |
|---:|---|---|---|---|
| 1 | `17:15` | `ODV` | Mild tautology (`Yet ... anyway`) | `Yet Zedekiah rebelled against him anyway, sending envoys to Egypt` → `Yet Zedekiah rebelled against him, sending envoys to Egypt` |
| 2 | `17:21` | `ODV` | **Textual conflation:** `ODV` blended conjectural `מִבְחָרָיו` (*elite*) into MT Qere `מִבְרָחָיו` (`H4015` hapax, *his fugitives / fleeing troops*). | `All his elite troops who try to flee among all his forces will be cut down by the sword,` → `All his fleeing troops among all his forces will be cut down by the sword,` |
| 3 | `18:3` | `OAV` | **Garbled polarity:** `surely [if] ... no longer` creates a false double negative in English and diverges from `20:3, 31` `OAV` (`surely ... not`). | `surely [if] there will no longer be to you [occasion] to-speak this proverb in Israel!` → `surely there will no longer be to you [occasion] to-speak this proverb in Israel!` |
| 4 | `18:4` | `OAV` | **Double rendering of `לִי`:** `[belong] to me—they [are mine]` translates `לִי` twice (twice in verse). | `Behold, all the lives [persons] [belong] to me—they [are mine]: as [the] life [person] of the father, so [the] life [person] of the son, [belong] to me—they [are mine].` → `Behold, all the lives [persons] to me they [belong]: as [the] life [person] of the father, so [the] life [person] of the son, to me they [belong].` |
| 5 | `18:8` | `OLV` | **Lexical precision + de-echo:** `תַּרְבִּית` (`H8636`, LXX `πλεονασμός`) is *usurious/excess increase*, not ordinary commerce (`any profit` also echoes ESV/NIV/NASB). | `he does not lend at interest or take any profit;` → `he does not lend at interest or take excess increase;` |
| 6 | `18:11` | `OAV` | **Ambiguous subject + partial-negation trap:** `he himself` after `a violent son` (`18:10`) and `did not do all these` risk misreading MT `אֶת־כָּל־אֵלֶּה לֹא עָשָׂה`. | `though he himself did not do all these [good things]—` → `though he [the son] himself did none of all these [good things]—` |
| 7 | `18:13` | `OLV` | **Lexical precision / parity with `18:8`:** `תַּרְבִּית` (`H8636`). | `lends at interest, and takes profit—will such a man live?` → `lends at interest, and takes excess increase—will such a man live?` |
| 8 | `18:17` | `OLV` | **Lexical precision / parity with `18:8, 13`:** `תַּרְבִּית` (`H8636`). | `takes neither interest nor profit, carries out my ordinances,` → `takes neither interest nor excess increase, carries out my ordinances,` |
| 9 | `18:17` | `ODV` | **Internal parity with `ODV 18:8, 13`:** `excess profit`. | `refuses to charge interest or demand profit, obeys my laws,` → `refuses to charge interest or demand excess profit, obeys my laws,` |
| 10 | `18:24` | `ODV` | **MT singular fidelity:** `וּבְחַטָּאתוֹ` (`HNcfsc/Sp3ms`) is singular (unlike Swete LXX plural `ταῖς ἁμαρτίαις`). | `he will die for the treachery he has committed and the sins he has done!` → `he will die for the treachery he has committed and the sin he has done!` |
| 11 | `19:12` | `OAV` | **Subject-verb clarity:** Plural predicates `הִתְפָּרְקוּ וְיָבֵשׁוּ` (`HVtp3cp`/`HVqp3cp`) before collective construct `מַטֵּה עֻזָּהּ` (`Pass 2A` note). | `torn-off and withered were\n[the] rod of her strength—fire devoured it!` → `torn-off and withered were\n[the] rod [branches] of her strength—fire devoured it!` |
| 12 | `20:25` | `OAV` | **Broken double preposition:** `[by which] ... in them` collides grammatically. | `and judgments [by which] they could not live in them;` → `and judgments—they could not live in them;` |
| 13 | `20:30` | `OLV` | **Tense mismatch:** MT `נִטְמְאִים`/`זֹנִים` are present participles (`HVNsmpa`/`HVqrmpa`, LXX present), continuing directly into `20:31` *"to this very day"*. | `Will you defile yourselves in the same way as your fathers and prostitute yourselves after their detestable things?` → `Are you defiling yourselves in the same way as your fathers and prostituting yourselves after their detestable things?` |
| 14 | `20:44` | `OAV` | **Negated parallelism clarity:** `לֹא כְ... וְכַ...` (`not X and Y` → unambiguous `not X, nor Y`). | `not according-to your evil ways and according-to your corrupt deeds, O house of Israel` → `not according-to your evil ways, nor according-to your corrupt deeds, O house of Israel` |

### Notable Stage 1 Flags Verified & Intentionally Kept (`17` Items)
- **`17:4` (`OAV`)** `land of trade [Canaan]` — honors `כְּנַעַן I/II` pun (`H3667a/b`).
- **`17:7` (`OAV`)** `another [one] great eagle` — mirrors `נֶשֶׁר־אֶחָד גָּדוֹל`.
- **`17:8` (`OAV/OLV/ODV`)** `transplanted` / `set` / `planted` — `שְׁתוּלָה` (`H8362`).
- **`17:20` (`ODV`)** `blatant treachery` — cognate `מַעֲלוֹ אֲשֶׁר מָעַל־בִּי` (same at `20:27`).
- **`18:19` (`OLV`)** `share the guilt` — idiomatic `נָשָׂא בְּ`.
- **`18:25, 29` (`OLV`)** `not even` / `uneven` — intentional `תָּכַן` plumbing-line image and de-echo.
- **`18:26` (`OAV`)** `because-of them` — literal plural suffix `עֲלֵיהֶם` (noted in apparatus).
- **`18:27` (`OAV`)** `keep his own life alive` — emphatic Piel `הוּא אֶת־נַפְשׁוֹ יְחַיֶּה`.
- **`19:7` (`OAV`)** `his widows [strongholds]` — faithful to MT `3ms` `אַלְמְנוֹתָיו` crux vs. `עָרֵיהֶם`.
- **`19:10` (`OAV`)** `in your blood [likeness]` — faithful to MT `בְּדָמְךָ` crux.
- **`19:11` (`OAV`)** `her ... its ... it` — preserves MT gender shift (`לָהּ` → `קוֹמָתוֹ`/`וַיֵּרָא`/`דָּלִיֹּתָיו`).
- **`20:6, 15` (`ODV`)** `jewel of all the earth` — natural dynamic idiom for `צְבִי לְכָל־הָאֲרָצוֹת`.
- **`20:8` (`OAV`)** `each-man ... their eyes` — exact match to MT `אִישׁ ... עֵינֵיהֶם`.
- **`20:9, 15` (`ODV`)** `promising to bring them out` / `had promised them` — accurate pre-exodus (`v. 10`) / oath-grant clarity.
- **`20:26` (`ODV`)** `through the fire` — explicit in `20:31` (`בָּאֵשׁ`).
- **`20:38` (`OAV`)** `they [he] will not enter` — preserves MT distributive singular `לֹא יָבוֹא`.
- **`20:39` (`OLV`)** emphatic-oath reading — intentionally preserved and explicitly documented alongside `OAV`/`ODV` in `exegetical_note`.

---

## 3. Final Locked Gates & Metrics (100% Post-Edit Verified)

| Gate / Metric | Ch 17 | Ch 18 | Ch 19 | Ch 20 | Total (`17–20`) | Status |
|---|---:|---:|---:|---:|---:|---|
| Verses | 24 | 32 | 14 | 44 | **114** | Exact |
| Poetry / Prose (`\n` parity 100%) | 0 / 24 | 0 / 32 | 14 / 0 | 0 / 44 | **14 / 100** | Exact |
| `OAV YHWH` / `OLV Yahweh` / `ODV Yahweh` | 10 / 10 / 10 | 6 / 6 / 6 | 0 / 0 / 0 | 22 / 22 / 22 | **38 / 38 / 38** | Exact |
| `H136+H3069` compounds (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | 5 / 5 / 5 | 5 / 5 / 5 | 0 / 0 / 0 | 11 / 11 / 11 | **21 / 21 / 21** | Exact |
| Standalone `H136` (`Lord`) | 0 | **2** (`18:25, 29`) | 0 | 0 | **2 / 2** | Exact (`3/3` tiers) |
| All-caps `LORD` | 0 | 0 | 0 | 0 | **0** | PASS |
| `בֶּן־אָדָם` (`son of man` / `mortal`) | 1 (`17:2`) | 0 | 0 | 3 (`20:3, 4, 27`) | **4 / 4** | Exact |
| Masoretic *Ketiv/Qere* (v / p) | 1 / 1 (`17:21`) | 4 / 4 (`18:20, 21, 24, 28`) | 0 / 0 | 0 / 0 | **5 / 5** | PASS (all Qere + note) |
| Pass 2A `exegetical_note` edits (`18:7`, `18:13`, `19:12`, `20:28`) | — | 2 / 2 | 1 / 1 | 1 / 1 | **4 / 4** | PASS (verbatim intact) |
| ASCII quotes / unbalanced curly quotes | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | **0 / 0** | PASS |
| Archaicisms / contractions / `[...]` in `OLV`/`ODV` | 0 | 0 | 0 | 0 | **0** | PASS |
| Doubled words / stray `*`/`_`/`->` / non-NFC | 0 | 0 | 0 | 0 | **0** | PASS |

---

## 4. Final Certification & Pipeline Verification Output

### `export_bible.audit_ot_chapter("EZK", ch, src, tr)`
```text
ch_17: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' | errs=[] warns=[]
ch_18: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' | errs=[] warns=[]
ch_19: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' | errs=[] warns=[]
ch_20: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' | errs=[] warns=[]
```

### `verify_major_prophets.py EZK` (Filtered to `ch = 17..20`)
- **`0` errors, `0` warnings, `0` info flags** (`Filtered hits for EZK 17-20: 0`).
- *(Book-wide exit code `1` reflects solely remaining un-audited/un-translated chapters from `EZK 21+`, `total verses 740 != expected 1273`.)*

**Certification:** **Ezekiel chapters 17–20 (`114` verses) are fully certified and stamped.**
