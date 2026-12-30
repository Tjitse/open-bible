# Pass 3 Audit Report — Ezekiel (`EZK`) Chapters 9–12

> **Scope:** `EZK 9–12` (`86` verses: `86` prose / `0` poetic) — Strict Two-Stage Blind Back-Translation, Source Resolution, Final Hygiene Verification & Certification Stamp.
> **Charter:** `CHARTER.md` (v2.0).
> **Certification Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_09.json`–`ch_12.json` after all checks passed with `0` issues.

---

## 1. Stage 1 — Strict Blind English-Only Read Summary

Prior to opening ANY Hebrew/Greek source file, `Ezek.xml`, Swete CSV, `brief_EZK.md`, `glossary_major_prophets.json`, or Pass 2A/2B report, all `86` prose verses (`analytical`, `literary`, `dynamic` fields only — zero `hebrew`, zero `lxx_text`, zero `exegetical_note`) were printed and read end-to-end.

**Key blind-read snags logged in Stage 1 (resolved in Stage 2):**
1. **`9:6` (`ODV`)** — `young women, little children, and mothers` narrowed the final category (`mothers` instead of `women`) and softened `virgin` to `young women`.
2. **`9:11` (`OLV`)** — `returned word, saying` felt stiff/unidiomatic in English.
3. **`10:2` (`OAV`)** — Doubled `he said ... and he said` stood out in blind reading.
4. **`10:8` (`OLV`)** — Opening causal connector `For the form of a human hand appeared` felt abrupt and implied a causal clause (`because/for`).
5. **`10:12` (`OAV`/`OLV`)** — Closing `—for the four of them, their wheels.` / `all four of their wheels alike.` read slightly compressed.
6. **`10:19` (`OAV`)** — Singular `and it stood [halted]` vs. plural `they` in `OLV`/`ODV`.
7. **`10:22` (`OLV`)** — `whose appearance I had seen` dropped the emphatic pair (`and themselves`) present in `OAV`/`ODV`.
8. **`11:3` (`OLV`)** — `Building houses is not close at hand` felt slightly spatial for time.
9. **`11:7` (`OAV`)** — Abrupt `he [will] bring-out` vs. passive `OLV`/`ODV`.
10. **`11:17` & `11:19` (`OAV`/`OLV`)** — Pronounced pronoun-number shifts (`3mp → 2mp → 3mp`: `them ... within you / inside you ... their flesh ... them` in `11:19`!).
11. **`11:25` (`OLV`)** — `all the things that Yahweh had shown me` mismatched `OAV` (`all [the] words of YHWH that he had shown me`) and turned `Yahweh` from possessor to subject.
12. **`12:10` (`OAV`/`OLV`)** — Plural `in their midst` (`OAV`) vs. singular `in it` (`OLV`).
13. **`12:14` (`OLV`)** — `draw out a sword behind them` read as stationary/covert rather than pursuit.
14. **`12:19` (`ODV`)** — Causal `because their land will be stripped bare` clashed with `OAV`/`OLV` purpose/result `so that`.
15. **`12:25` (`OLV`)** — `—put off no longer.` read as a slightly ambiguous dangling participle.
16. **Also checked & confirmed non-issues:** `9:3/9:11/10:2/10:6/10:7 ODV` (`linen` after initial `white linen` in `9:2`), `10:1 OAV` (`above [to]`), `10:4 OAV/OLV` (sg. `cherub`), `10:7 OAV` (`the cherub`), `11:1/11:24 OAV` (anarthrous `Spirit [a spirit]`), `11:24/12:13` (`Chaldea/Chaldeans` vs. `Babylonia/Babylonians`), `12:22` (`upon/across/about`), `12:23` (`I have caused / will silence / am putting an end to` + quote nesting closing cleanly at `12:25 .’”`), `12:28 OAV` (apodosis `and`).

---

## 2. Stage 2 — Source Verification & Itemized Surgical Edits (`8` Edits)

Every Stage 1 flag was verified directly against `data/ot/EZK/ch_09..12.json`, `sources/morphhb/wlc/Ezek.xml`, Swete `Eze` (`00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`), `brief_EZK.md`, `glossary_major_prophets.json`, `OT_EZK_9_12_pass2a.md`, and `OT_EZK_9_12_pass2b.md`.

### 2.1 Surgical Edits Applied (`6` `OLV`, `2` `ODV`, `0` `OAV`, `0` `exegetical_note`)

| # | Ref | Tier | Before | After | Source-Verified Justification |
|---:|---|---|---|---|---|
| 1 | `9:6` | `ODV` | `young women, little children, and mothers` | `maidens, little children, and women` | MT `וּבְתוּלָה וְטַף וְנָשִׁים` (`Ezek.xml`): `נָשִׁים` (`H802`) is `women`, not narrowed `mothers`; `בְּתוּלָה` = `maidens` (zero echo). |
| 2 | `9:11` | `OLV` | `returned word, saying,` | `reported back, saying,` | Idiomatic English for administrative idiom `מֵשִׁיב דָּבָר לֵאמֹר` (`H7725+H1697`); avoids ESV `brought back word`. |
| 3 | `10:8` | `OLV` | `For the form of a human hand appeared` | `Now the form of a human hand appeared` | MT `וַיֵּרָא` (`Ezek.xml`) is a `wayyiqtol` (`waw`), NOT causal `כִּי`; removes spurious causal `For`. |
| 4 | `10:22` | `OLV` | `they were the very faces whose appearance I had seen beside the river Chebar.` | `they were the faces I had seen beside the river Chebar—both their appearance and their very beings.` | Restores MT’s emphatic `מַרְאֵיהֶם וְאוֹתָם` (`both their visual form and their very persons`) rather than dropping `וְאוֹתָם`. |
| 5 | `11:25` | `OLV` | `And I told the exiles all the things that Yahweh had shown me.` | `And I spoke to the exiles all the words of Yahweh that he had shown me.` | Restores MT `וָאֲדַבֵּר ... כָּל־דִּבְרֵי יְהוָה אֲשֶׁר הֶרְאָנִי` (`Ezek.xml`; Swete `πάντας τοὺς λόγους τοῦ κυρίου οὓς ἔδειξέν μοι`) and eliminates residual ESV echo (`I told the exiles all the things that...`). |
| 6 | `12:14` | `OLV` | `and draw out a sword behind them.` | `and draw out a sword in pursuit of them.` | Fixes blind-read ambiguity of `behind them` for pursuit idiom `וְחֶרֶב אָרִיק אַחֲרֵיהֶם`; avoids ESV `unsheathe a sword after them`. |
| 7 | `12:19` | `ODV` | `because their land will be stripped bare` | `so that their land will be stripped bare` | Restores MT `לְמַעַן` (`H4616`, Swete `ὅπως`) purpose/result relation rather than silently inverting to causal `because`. |
| 8 | `12:25` | `OLV` | `and it will come to pass—put off no longer.` | `and it will come to pass; it will be put off no longer.` | Eliminates dangling-participle ambiguity while keeping clean-room de-echoed phrasing (`put off`, not ESV `delayed`). |

### 2.2 Stage 1 Snags Verified as Intentional MT Features (No Edit Applied)
- **`10:2` (`OAV`)** — Resumptive doubled `וַיֹּאמֶר ... וַיֹּאמֶר` verified in `Ezek.xml`.
- **`10:19` (`OAV`)** — Singular `וַיַּעֲמֹד` (`3ms`, unified chariot-presence) verified in `Ezek.xml` and documented in `exegetical_note` (Swete plural `καὶ ἔστησαν`).
- **`11:3` (`OLV`)** — `Building houses is not close at hand` accurately reflects `לֹא בְקָרוֹב בְּנוֹת בָּתִּים` without ESV/NIV echo.
- **`11:7` (`OAV`)** — Hiphil Qatal `3ms` `הוֹצִיא` verified in `Ezek.xml` and documented in `exegetical_note`.
- **`11:17` & `11:19` (`OAV`/`OLV`)** — MT `3mp → 2mp → 3mp` shift (`בְּקִרְבְּכֶם` in `11:19`) verified directly in `Ezek.xml`; Swete `Eze.11:19` smooths to `ἐν αὐτοῖς`. Three-tier strategy is textbook: `OAV`/`OLV` faithfully retain MT’s startling direct-address shift, `ODV` smooths to `inside them`, and `exegetical_note` explains both.
- **`12:10` (`OAV`/`OLV`)** — `אֲשֶׁר־הֵמָּה בְתוֹכָם` (`3mp`) preserved literally in `OAV`, resolved contextually in `OLV` (`in it`), explained in `exegetical_note`.
- **`12:28` (`OAV`)** — Apodosis waw (`וְיֵעָשֶׂה`) faithfully mirrored in `OAV`.
- **Swete `LXX-B` blanks verified verbatim in `00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`:** `Eze.10:14` (`500852`), `Eze.11:11` (`501236`), `Eze.11:12` (`501237`).

---

## 3. Quantitative, Lock, Pass 2A & Hygiene Certification Matrix

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `86` vv (`11, 22, 25, 28`) | `4` ch / `86` vv (`11, 22, 25, 28`) | PASS |
| Prose / Poetry split | `86` prose / `0` poetic | `86` prose / `0` poetic | PASS |
| `H3068` / `H3069` (`YHWH`/`Yahweh` total) | `25` + `13` = `38/38/38` | `38/38/38` (`YHWH` OAV / `Yahweh` OLV, ODV) | PASS |
| `H136+H3069` compounds | `13/13/13` | `13` `Lord YHWH` / `13` `Lord Yahweh` / `13` `Sovereign Yahweh` | PASS |
| `H430` (`אֱלֹהִים`) | `6` | `6` | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `9/9/9` | `9` `son of man` (`OAV`/`OLV`) / `9` `mortal` (`ODV`) | PASS |
| Ketiv / Qere (`Ezek.xml`) | `4` vv / `5` pairs (`9:4, 9:5 [2×], 9:11, 12:14`) | `4` vv / `5` pairs (`Ezek.9.4 [1], 9.5 [2], 9.11 [1], 12.14 [1]`) | PASS |
| Pass 2A `exegetical_note` locks | `8/8` intact | `8/8` OK (`9:1 qŏrĕbû`, `9:9 λαῶν πολλῶν`, `10:9 occurs solely here`, `11:16 εἰς πᾶσαν γῆν`, `12:2 EV 29:4`, `12:6 seven times across vv. 3–7`, `12:20 חָרֵב II`, `12:23 BDB שָׁבַת ‘cease, desist’`) | PASS |
| All-caps `LORD` / ASCII quotes / `[...]` in `OLV`–`ODV` | `0` | `0` | PASS |
| Archaicisms / contractions in `OLV`–`ODV` | `0` | `0` | PASS |
| Doubled words / stray `*`/`_`/`->` / double spaces / non-NFC | `0` | `0` | PASS |
| Balanced curly quotes (`DQ` & `SQ` chapter-level stack, all 3 tiers) | `12/12` balanced | `0` unmatched / `0` unclosed | PASS |
| Word ratio `[0.85, 4.20]` & newline parity | `0` violations | `0` violations | PASS |
| `auditor_model` stamp (`ch_09`–`ch_12`) | Exact string | `4/4` `stamp_ok=True` | PASS |

---

## 4. Final Post-Stamp Verification Output

### 4.1 `export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch = 9..12`)
```
Ch  9: vv=11, stamp_ok=True, audit_ot_chapter=([], [])
Ch 10: vv=22, stamp_ok=True, audit_ot_chapter=([], [])
Ch 11: vv=25, stamp_ok=True, audit_ot_chapter=([], [])
Ch 12: vv=28, stamp_ok=True, audit_ot_chapter=([], [])
```

### 4.2 `verify_major_prophets.py EZK` (filtered to `ch = 9..12`)
```
FILTERED HITS FOR EZK 9-12: 0
```
*(0 errors, 0 warnings, 0 info flags across EZK 9–12.)*

**Certification:** **Ezekiel (`EZK`) chapters 9–12** (`86` prose verses) are **CERTIFIED COMPLETE** under `CHARTER.md` v2.0.
