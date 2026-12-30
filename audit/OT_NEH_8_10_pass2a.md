# Pass 2A Exegetical Fidelity & Apparatus Audit — Nehemiah (`NEH`) 8–10

- **Scope:** `NEH 8:1–18`, `NEH 9:1–37`, `NEH 10:1–40` (`95` prose verses, `1,354` WLC tokens — Milestone H5)
- **Files Audited & Surgically Patched:**
  - `json/ot/NEH/ch_08.json` (`18` vv, `357` tok)
  - `json/ot/NEH/ch_09.json` (`37` vv, `656` tok)
  - `json/ot/NEH/ch_10.json` (`40` vv, `341` tok)
- **Auditor Stamp:** `auditor_model` left **`""`** across all 3 chapters for Pass 3, per protocol.
- **Outcome:** **`18` surgical edits applied across `16` verses** (`ch 8`: `7` edits; `ch 9`: `8` edits; `ch 10`: `3` edits). All three tiers (`OAV`, `OLV`, `ODV`) required **zero** main-text corrections; all edits addressed apparatus accuracy and public-note hygiene.

---

## 1. Verification Gate Summary

| Check | Target / Lock | Verified Result |
|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` on `ch 8, 9, 10` | **PASS** — `ch 8: ([], [])`, `ch 9: ([], [])`, `ch 10: ([], [])` |
| `H3068` (`יְהֹוָה`) | `8=6, 9=6, 10=3` (`15` total; `YHWH` / `Yahweh` / `Yahweh`, `0` `LORD`) | **PASS** — `8: [1, 6, 6, 9, 10, 14]`, `9: [3, 3, 4, 5, 6, 7]`, `10: [30, 35, 36]`; `H3069=0`, `H3050=0` |
| `H430` (`אֱלֹהִים`) | `8=5, 9=7, 10=12` (`24` total) | **PASS** — `8: [6, 8, 9, 16, 18]`, `9: [3, 3, 4, 5, 7, 18, 32]`, `10: [29, 30, 30, 33, 34, 35, 35, 37, 37, 38, 39, 40]` |
| `H136` (`אֲדֹנָי`) | `8:10` (*our Lord*), `10:30` [EV `10:29`] (*YHWH/Yahweh our Lord*) | **PASS** — `8:10` (`לַאֲדֹנֵינוּ`), `9: 0` (verified `H1368` `הַגִּבּוֹר` at `9:32` is NOT `H136`), `10:30` (`יְהוָה אֲדֹנֵינוּ`) |
| Prose & Lineation | `95/95` `is_poetry: false`, `0` `\n` (incl. `9:5–37`) | **PASS** — `95/95` `is_poetry: false`, `0` `\n` |
| Masoretic *Ketiv/Qere* | `3` vv / `3` pairs (Qere in tiers, both cited in note) | **PASS** — `9:6` (`את`/`אַתָּה`), `9:17` (`וחסד`/`חֶסֶד`, Yathir Qere), `10:20` (`נובי`/`נֵיבָי`) |
| Masoretic Paragraph Starts | `8=5, 9=2, 10=4` (`11` total) | **PASS** — `8: [1, 5, 9, 13, 16]`, `9: [1, 4]`, `10: [1, 10, 15, 35]` |
| Swete `LXX-B` Zone 3 Shift (`ch 9–10`) | `MT 10:1` = `Swete 9:38`; `MT 10:2–40` = `Swete 10:1–39`; `MT 10:12` omitted at `Swete 10:11` | **PASS** — zero mispaired citations; all `40` `ch_10` notes carry exact EV & Swete `2 Esdras` refs; `10:1` quotes `Swete 19:38` (slots `290016–290032`); `10:12` documents `Swete 20:11` omission (slot `290086`); `10:40` cites `Swete 20:39` (slots `290487–290531`) |
| Cruces & Morph Traps | `8:8` `מְפֹרָשׁ`, `8:10` `חֶדְוַת`/`מָעֻזְּכֶם`, `9:26` false `Sp2fs`, `9:28` `H7287` `רָדָה`, `9:18` `HTa`, `9:17` `אֶרֶךְ־אַפַּיִם` | **PASS** — all verified faithful in `OAV`/`OLV`/`ODV` and accurately glossed in notes |
| Short Verses (`<=4` tok) | `22` vv (`10:3–8, 12–14, 16–28`) in `[0.85, 4.20]` | **PASS** — all `22/22` in `[1.00, 1.33]` across all 3 tiers |
| Qumran / DSS Anti-Forgery | `0` authentic fragments; `0` DSS citations | **PASS** — `0` DSS/Qumran/Dead Sea/Schøyen/Museum of the Bible mentions |
| Signatory Roster (`10:2–28`) | `2` civil + `21` priestly + `17` Levitical + `44` lay = `84` | **PASS** — verified exact against WLC token-by-token |
| Public Note Hygiene | `0` meta-language, `0` internal filenames, `0` raw XML/OSHB tags, `0` ASCII quotes, `0` stray italics, balanced curly quotes | **PASS** — `meta_note_hits=0` (down from `16` verses!); `0` ASCII quotes; `0` italics; `9:5`/`9:37` multi-verse speech quote pair balanced |
| `auditor_model` Stamp | Left `""` for Pass 3 | **PASS** — `""` on `ch_08.json`, `ch_09.json`, `ch_10.json` |

---

## 2. Itemized Surgical Edits Applied

### `ch_08.json` (`7` edits across `7` verses)
1. **`8:1` (`exegetical_note`):** Replaced internal jargon `357 WLC tokens` → `357 Hebrew words` and removed imprecise modifier `standalone` from `1 occurrence of אֲדֹנָי with plural suffix (H136: v. 10)` (`לַאֲדֹנֵינוּ` carries prefixed `לְ` + `1cp` suffix).
2. **`8:7` (`exegetical_note`):** Replaced internal tier codes `ODV` / `OAV/OLV` → `the Dynamic tier` / `the Analytical and Literary tiers`.
3. **`8:9` (`exegetical_note` — Genuine Swete Greek Error!):** Corrected misquoted Swete `2 Esdras 18:9` genitive **`τοῦ θεοῦ ἡμῶν`** → actual Codex Vaticanus dative **`τῷ θεῷ ἡμῶν`** (matching `Κυρίῳ τῷ θεῷ ἡμῶν` in `sources/LXX-Swete-1930/`); replaced `OAV` / `OLV/ODV` → `the Analytical tier` / `the Literary and Dynamic tiers`.
4. **`8:10` (`exegetical_note`):** Clarified that Swete’s `ὅτι ἐστὶν ἰσχὺς ἡμῶν` also shifts second-person `your` (`מָעֻזְּכֶם`) to first-person `our` (`ἡμῶν`).
5. **`8:12` (`exegetical_note`):** Replaced `OLV/ODV` → `the Literary and Dynamic tiers`.
6. **`8:17` (`exegetical_note`):** Replaced `OAV` / `OLV/ODV` → `the Analytical tier` / `the Literary and Dynamic tiers`.
7. **`8:18` (`exegetical_note`):** Replaced `ODV` → `the Dynamic tier`.

### `ch_09.json` (`8` edits across `8` verses)
1. **`9:1` (`exegetical_note`):** Replaced `656 WLC tokens` → `656 Hebrew words`.
2. **`9:6` (`exegetical_note`):** Replaced internal meta-phrase `all primary tiers follow the Qere.` → `this translation follows the Qere.`
3. **`9:9` (`exegetical_note`):** Replaced `OAV` / `OLV and ODV` → `the Analytical tier` / `the Literary and Dynamic tiers`.
4. **`9:15` (`exegetical_note`):** Replaced `OAV` / `OLV/ODV` → `the Analytical tier` / `the Literary and Dynamic tiers`.
5. **`9:17` (`exegetical_note`):** Explicitly labeled `a Yathir Qere` (superfluous conjunction `vav` in Ketiv `וחסד`) and replaced `all primary tiers follow the Qere.` → `this translation follows the Qere.`
6. **`9:21` (`exegetical_note`):** Added concise Swete witness note documenting `οὐχ ὑστέρησας` (‘you did not fail’), a 2ms shift from MT `לֹא חָסֵרוּ` (‘they did not lack’).
7. **`9:22` (`exegetical_note`):** Replaced `OAV` / `OLV/ODV` → `the Analytical tier` / `the Literary and Dynamic tiers`.
8. **`9:27` (`exegetical_note`):** Replaced `OAV` / `ODV` → `the Analytical tier` / `the Dynamic tier`.

### `ch_10.json` (`3` edits across `3` verses)
1. **`10:1` (`exegetical_note`):** Replaced `341 WLC tokens` → `341 Hebrew words` and removed self-contradictory `standalone` from `1 occurrence of אֲדֹנָי with plural suffix paired with יְהוָה (H136: v. 30)`.
2. **`10:20` (`exegetical_note`):** Replaced `all primary tiers strictly follow the Qere (‘Nebai’).` → `this translation follows the Qere (‘Nebai’).`
3. **`10:30` (`exegetical_note`):** Replaced `OAV` / `OLV and ODV` → `the Analytical tier` / `the Literary and Dynamic tiers`.

---

## 3. Notes for Pass 3 Final Auditor
- Remaining Greek span flags from automated NFC comparison (`13` items across `95` verses) are strictly **standard citation-form grave/acute accent differences** (e.g., `Ναυή` vs. mid-clause `Ναυὴ`), `8:1` noting omission of `Κύριος`, and `10:40` using `...` ellipsis. Zero substantive Swete Greek errors remain.
- `NEH 8:1–18`, `9:1–37`, and `10:1–40` are clean and ready for Pass 3 sign-off.
