# Pass 2A Exegetical Fidelity & Apparatus Audit — 2 Chronicles (`2CH`) 32–33

> **Scope:** `translations/ot/2CH/ch_32.json` (`33` vv, `549` tokens) & `translations/ot/2CH/ch_33.json` (`25` vv, `380` tokens) — `58` prose verses, `929` WLC tokens total (Milestone H4).
> **Governance:** `CHARTER.md` v2.0, `data/ot/2CH/brief_2CH.md`, `data/ot/glossary_historical.json`. Clean-room sources: MT/WLC (`2Chr.xml`) and Swete `LXX-B` (`2Ch`, 1909–1930). **`auditor_model` intentionally left `""` for Pass 3.**

---

## 1. Quantitative & Lock Verification Summary

| Metric / Gate | `2CH 32` | `2CH 33` | Total / Status |
|---|---:|---:|---|
| Verses (prose, `is_poetry: false`, `0` `\n`) | `33 / 33` | `25 / 25` | **`58 / 58` PASS** |
| WLC/OSHB Tokens | `549` | `380` | **`929` PASS** |
| `is_paragraph_start` verses | `5` (`1, 9, 20, 21, 24`) | `3` (`1, 10, 21`) | **`8` PASS** (matches `2Chr.xml` `x-pe`/`x-samekh`) |
| `x-paseq` dividers cited | `2` (`22, 31`) | `2` (`8, 14`) | **`4 / 4` PASS** |
| `H3068` (`YHWH` / `Yahweh`) | `9` | `19` | **`28` PASS** (`0` all-caps `LORD`) |
| `H430` (`God` / `gods`) | `15` (plural *gods* in `13–19`) | `10` | **`25` PASS** |
| `H136` / `H3069` / `H3050` | `0 / 0 / 0` | `0 / 0 / 0` | **`0` PASS** |
| Masoretic *Ketiv/Qere* | `1/1` (`32:21` `ומיציאו` / `וּמִיצִיאֵי`) | `1/1` (`33:16` `ויכן` / `וַיִּבֶן`) | **`2 / 2` PASS** (main text follows *Qere*; notes cite both) |
| Swete `LXX-B` (`2Ch`) CSV parity | `33 / 33` (`0` char diffs) | `25 / 25` (`0` char diffs) | **`58 / 58` PASS** |
| Qumran / DSS citations | `0` | `0` | **`0` PASS** (`4Q118` covers only `28:27–29:3`) |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | **PASS** |
| `auditor_model` | `""` | `""` | **PASS** (unstamped for Pass 3) |

---

## 2. Lexical Traps, Theology & Cruces Verified

- **`32:15` (`HTa` `אַף`, `H637`):** Rendered *how much less* (`OAV`/`OLV`) / *much less* (`ODV`) — zero *anger* error; note accurately distinguishes `H637` from `H639`.
- **`32:21` (K/Q #29):** *Ketiv* `ומיציאו` vs. *Qere* `וּמִיצִיאֵי` (`H3329` + `H4578`); main text follows *Qere* (*those coming-forth from his inward-parts* / *some of his own sons*), both cited in note.
- **`32:32` (`חֶסֶד`, `H2617`):** Rendered *deeds-of-steadfast-love* (`OAV`), *devout deeds* (`OLV`), *faithful deeds* (`ODV`) — zero *shame/reproach* error.
- **`33:6` (`H178` / `H3049`):** Rendered *medium[s] and necromancer[s]* (`OAV`), *mediums and necromancers* (`OLV`), *mediums and spiritists* (`ODV`) — zero *skin-bottle* / *familiar spirit* error.
- **`33:11` (`בַּחֹחִים`, `H2336`):** Rendered *hooks* across all three tiers (Assyrian prisoner nose/lip hooks, bronze fetters, led to Babylon) — zero *thorns/briers* error.
- **`33:12–13` (`כָּנַע` `H3665`, `עָתַר` `H6279`):** Manasseh *humbled himself greatly* (`33:12`; echoed `33:19, 23` & `32:26`) and Yahweh *was moved by his entreaty* / *let-himself-be-entreated* (`33:13`).
- **`33:16` (Substantive K/Q #30):** *Ketiv* `ויכן` (`כּוּן`, *restored/set right*, cf. Swete `κατώρθωσεν`) vs. *Qere* `וַיִּבֶן` (`בָּנָה`, *rebuilt/built*); main text follows *Qere* (*built [rebuilt]* / *rebuilt*), both cited in note.
- **`33:18–19` (*Prayer / Records of the Seers*):** Documents *his prayer* (`תְּפִלָּתוֹ`) and the source title `דִּבְרֵי חוֹזָי` (`H2335`) as either proper name *Hozai* or archaic/collective *the seers* (matching `33:18` `הַחֹזִים` and Swete `ἐπὶ τῶν λόγων τῶν ὁρώντων`).

---

## 3. Itemized Surgical Edits Applied (`10` Edits Total)

### `translations/ot/2CH/ch_32.json` (`4` edits)
1. **`32:1` (`exegetical_note` — hygiene):** Replaced `549 WLC tokens` → `549 Hebrew words`.
2. **`32:21` (`exegetical_note` — hygiene):** Replaced `All three tiers follow the Qere.` → `The translation follows the Qere.`
3. **`32:22` (`exegetical_note` — hygiene):** Replaced `Primary tiers follow MT וַיְנַהֲלֵם.` → `The translation follows MT וַיְנַהֲלֵם.`
4. **`32:32` (`exegetical_note` — Swete verbatim accent):** Replaced `καί` → `καὶ` to match Swete `2Ch 32:32` (`τοῦ προφήτου καὶ ἐπὶ βιβλίου βασιλέων`) verbatim.

### `translations/ot/2CH/ch_33.json` (`6` edits)
1. **`33:1` (`exegetical_note` — hygiene):** Replaced `380 WLC tokens` → `380 Hebrew words`.
2. **`33:6` (`exegetical_note` — Swete verbatim spelling):** Fixed assimilated `ἐγγαστριμύθους` → Codex Vaticanus unassimilated **`ἐνγαστριμύθους`** matching Swete `2Ch 33:6` verbatim.
3. **`33:16` (`exegetical_note` — hygiene):** Replaced `All three tiers follow the Qere.` → `The translation follows the Qere.`
4. **`33:19` (`literary` — brief & `33:18`/LXX alignment):** Updated `Chronicles of Hozai` → **`Chronicles of the Seers`** (aligning with `brief_2CH.md`, `33:18` `הַחֹזִים`, and Swete `τῶν ὁρώντων`; `analytical` retains `Records of Hozai [the seers]`).
5. **`33:19` (`exegetical_note` — hygiene):** Removed internal tier acronyms `OAV/OLV` and `ODV`, rewriting cleanly as public philological prose explaining both `Hozai` and *the seers*.
6. **`33:20` (`exegetical_note` — Swete verbatim accent):** Fixed `Ἀμώς` → **`Ἀμὼς (v. 25 Ἀμώς, ‘Amos’)`** to reflect actual Swete accentuation across `2Ch 33:20–25`.

---

## 4. Cleanliness & Post-Edit Gate Confirmation
- **Single/Double Curly Quotes:** `0` straight ASCII quotes; `100%` balanced curly double quotes across chapter spans (`ch 32`: `4/4` per tier; `ch 33`: `2/2` per tier) and balanced single curly quotes (verified via stack parser).
- **Brackets & Formatting:** `0` `[...]` in `OLV`/`ODV`; `0` stray markdown italics, XML/OSHB tags, filenames, or forbidden meta-language (`OAV`/`OLV`/`ODV`, `WLC`, `tiers`, `primary tiers`, `locked`, `Overrides`).
- **Final Automated Runs:** `export_bible.audit_ot_chapter("2CH", 32)` → `([], [])`; `export_bible.audit_ot_chapter("2CH", 33)` → `([], [])`; custom lock/Swete/hygiene suite → `ALL CHECKS PASSED 100%!`.
- **Files Modified:** Only `translations/ot/2CH/ch_32.json`, `translations/ot/2CH/ch_33.json`, and this report.
