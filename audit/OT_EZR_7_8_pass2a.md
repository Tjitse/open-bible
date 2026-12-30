# Pass 2A Exegetical Fidelity & Apparatus Audit — Ezra (`EZR`) 7–8

- **Scope:** `translations/ot/EZR/ch_07.json` (`28` vv, `436` WLC tokens; **`15` Imperial Aramaic vv `7:12–26`**) and `translations/ot/EZR/ch_08.json` (`36` vv, `463` WLC tokens, all Hebrew) — **`64` prose verses, `899` WLC tokens**.
- **Governance:** `CHARTER.md` v2.0, `data/ot/EZR/brief_EZR.md`, `data/ot/glossary_historical.json`.
- **Reviewer Stamp:** `auditor_model` deliberately left `""` on both chapters for Pass 3 sign-off (`translator_model`: `Gemini Neon (XHigh)`).

## 1. Quantitative & Lock Verification Summary

| Check | `EZR 7` | `EZR 8` | Total / Status |
|---|---:|---:|---|
| Verses / WLC Tokens | `28 / 436` | `36 / 463` | **`64 / 899`** |
| Imperial Aramaic (`is_aramaic: true`) | `15` vv (`7:12–26`) | `0` vv | **`15` vv** (0 mixed vv) |
| `H3068` (`YHWH` / `Yahweh`) | `7` (`vv. 6 [2×], 10, 11, 27 [2×], 28`) | `4` (`vv. 28 [2×], 29, 35`) | **`11`** (`0` all-caps `LORD`) |
| `H430` (Heb. `אֱלֹהִים`) | `5` (`vv. 6 [2×], 9, 27, 28`) | `12` (`vv. 17–18, 21–23, 25, 28, 30–31, 33, 35–36`) | **`17`** (`God` throughout) |
| **`H426` (Aram. `אֱלָהּ`)** | **`16`** (`vv. 12, 14–18, 19 [2×], 20–21, 23 [2×], 24, 25 [2×], 26`) | `0` | **`16`** (`God` / `God of heaven[s]`) |
| `H136` / `H3069` / `H3050` | `0` | `0` | **`0`** |
| Prose / Lineation | `28/28` `is_poetry: false`, `0` `\n` | `36/36` `is_poetry: false`, `0` `\n` | **`64/64` prose** |
| Masoretic *Ketiv/Qere* | `3` vv / `4` pairs (`7:18 [2×], 25, 26`) | `3` vv / `4` pairs (`8:14, 17 [2×], 25`) | **`6/6` vv (`8/8` pairs)** — *Qere* in primary text, both cited in notes |
| Swete `LXX-B` (`Ezr` = `2 Esdras 7–8`) | `28/28` | `35/36` (**`8:5` blank slot `282907` verified**) | **`63/64`**; clean public note at `8:5` |
| Qumran / DSS Citations | `0` | `0` | **`0`** (strict compliance: `4Q117` covers only `4:2–6, 9–11; 5:17–6:5`) |
| `export_bible.audit_ot_chapter` | **`([], [])`** | **`([], [])`** | **PASS (`0` errors / `0` warnings)** |
| Public Note Hygiene & Quotes | `0` violations | `0` violations | **PASS** (0 ASCII quotes, 0 MD italics, 0 meta-language, balanced curly quotes across multi-verse speeches `7:12–26`, `8:28–29`) |

## 2. Fidelity, Glossary, *Ketiv/Qere* & Apparatus Verification

- **Language-Switch Notes:** Verified explicit Hebrew → Aramaic transition note at **`7:12`** and Aramaic → Hebrew (+ third-person → first-person memoir) transition note at **`7:27`**.
- **Masoretic *Ketiv/Qere* (`6` vv / `8` pairs):**
  - `7:18` (double Yathir Qere): `עליך`/`עֲלָךְ` & `אחיך`/`אֶחָךְ` — verified against WLC `Ezra.xml` (`n="y"`).
  - `7:25`: `דאנין`/`דָּאיְנִין` — verified.
  - `7:26`: `לשרשו`/`לִשְׁרֹשִׁי` (*banishment / uprooting*) — verified.
  - `8:14`: `וזבוד`/`וְזַכּוּר` — verified (clan sum `8:3–14` verified: `150+200+300+50+70+80+218+160+28+110+60+70 = 1,496`).
  - `8:17` (double K/Q): `ואוצאה`/`וָאֲצַוֶּה` (*charged/commissioned*) & `הנתונים`/`הַנְּתִינִים` (*temple servants / Nethinim*) — verified.
  - `8:25` (Yathir Qere): `ואשקולה`/`וָאֶשְׁקֳלָה` (*weighed out*) — verified against WLC `Ezra.xml` (`n="y"`).
- **Locked Administrative & Thematic Terms:** `7:10` preserves the threefold cadence (*seek/study, do/practice, teach*). Verified exact alignment across `H1882` (`7:12, 14, 21, 25, 26 [2×]`), `H1881` (`8:36`), `H2942` (`7:13, 21`), `H2941` (`7:23`), `H6346` (`8:36`), `H323` (`8:36`, *satraps*), `H4438` (`7:1; 8:1`), `H8269` (`7:28; 8:20, 24, 25, 29`), and `8:22` `וְאַפּוֹ` (`H639`, *and his anger*). (`H6347` and `H6600` do not occur in `EZR 7–8`.)
- **Swete `LXX-B` & WLC Verification:** Confirmed `Ezr.8:5` slot `282907` is genuinely empty in `00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`. Verified all Greek citations in `exegetical_note` match Swete `Ezr` 7–8 verbatim (only routine final acute/grave sandhi differences where lexical/citation accents are used), all `5` `x-paseq` positions (`7:11, 17; 8:35 [2×], 36`), all `5` hapax claims (`H3246, H2819, H149, H8332, H6668`), and all `4` dagesh-in-aleph parallels (`8:18`; `Gen 43:26; Lev 23:17; Job 33:21`).
- **Cross-Reference MT/EV Offsets Audited:** Verified `1 Chr 5:31–39 (EV 6:5–13)`, `1 Chr 6:36 (EV 6:51)`, `1 Chr 3:22`, `Ps 45:2 (EV 45:1)`, `Neh 8:7; 9:4–5`, `Neh 10:13 (EV 10:12)`, `1 Chr 12:19 (EV 12:18)`, and `1 Chr 12:32 (EV 12:31)`.

## 3. Itemized Surgical Edits Applied (`25` Unique Verses / `27` Replacements)

### `translations/ot/EZR/ch_07.json` (`14` edits)
1. **`7:1` (`exegetical_note`):** `436 WLC tokens` → `436 words` (public note hygiene).
2. **`7:12` (`exegetical_note`):** Removed internal meta-word `locked` before `מֶלֶךְ`.
3. **`7:13` (`exegetical_note`):** Removed internal meta-word `locked` before `Aramaic טְעֵם`.
4. **`7:14` (`exegetical_note`):** Removed internal meta-word `locked` before `מֶלֶךְ` and `דָּת` (`2×`).
5. **`7:15` (`exegetical_note`):** Removed internal meta-word `locked` before `מֶלֶךְ`.
6. **`7:18` (`exegetical_note`):** `Primary tiers follow the Qere.` → `The translation follows the Qere.`
7. **`7:20` (`exegetical_note`):** Removed internal meta-word `locked` before `מֶלֶךְ`.
8. **`7:21` (`exegetical_note`):** Removed internal meta-word `locked` before `מֶלֶךְ`.
9. **`7:23` (`exegetical_note`):** Removed internal meta-word `locked` before `מֶלֶךְ`.
10. **`7:24` (`analytical`):** `that [upon] all the priests` → `that [as for] all the priests` (Aramaic `דִּי כָל־כָּהֲנַיָּא` lacks a fronted `עַל`; resumptive `עֲלֵיהֹם` stands at the end of the clause as `upon them`).
11. **`7:24` (`exegetical_note`):** Removed internal meta-word `locked` before `נְתִינַיָּא`.
12. **`7:25` (`exegetical_note`):** Removed `locked` before `דָּת`; `primary tiers follow the Qere` → `the translation follows the Qere`.
13. **`7:26` (`exegetical_note`):** Removed `locked` before `מֶלֶךְ` and `דָּת` (`2×`); `Primary tiers follow the Qere sense ‘banishment.’` → `The translation follows the Qere sense ‘banishment.’`
14. **`7:28` (`exegetical_note`):** `Honors locked שַׂר` → `Note שַׂר`.

### `translations/ot/EZR/ch_08.json` (`12` items / `13` replacements)
1. **`8:1` (`exegetical_note`):** `463 WLC tokens` → `463 words`; `Honors locked מַלְכוּת ... and רֹאשׁ` → `Note מַלְכוּת ... and רֹאשׁ`.
2. **`8:3` (`exegetical_note`):** `primary tiers preserve` → `the translation preserves`.
3. **`8:5` (`exegetical_note`):** `primary tiers translate` → `the translation follows`.
4. **`8:14` (`exegetical_note`):** `primary tiers follow the Qere. ... (preserved literally in OAV and smoothed to ‘with them’ in OLV/ODV)` → `the translation follows the Qere. ... (preserved in the literal rendering and smoothed to ‘with them’ in the literary and dynamic renderings)` (removed internal tier codes `OAV`/`OLV`/`ODV`).
5. **`8:15` (`exegetical_note`):** `Honors עַם` → `Note עַם`.
6. **`8:17` (`exegetical_note`):** `Primary tiers follow the Qere on both pairs.` → `The translation follows the Qere on both pairs.`
7. **`8:18` (`exegetical_note`):** Fixed MT/EV verse offset: `Neh 10:12` → `Neh 10:13 [EV 10:12]` (MT places Sherebiah in v. 13).
8. **`8:20` (`exegetical_note`):** Removed `locked` before `‘temple servants / Nethinim’` and `שַׂר` (`2×`); added `[EV 12:31]` after `1 Chr 12:32`.
9. **`8:25` (`exegetical_note`):** `primary tiers follow the Qere.` → `the translation follows the Qere.`
10. **`8:29` (`exegetical_note`):** `Honors locked שַׂר` → `Note שַׂר`.
11. **`8:30` (`exegetical_note`):** Added `[EV 12:18]` after `1 Chr 12:19`.
12. **`8:36` (`exegetical_note`):** `three locked Persian-era administrative terms` → `three Persian-era administrative terms`.

## 4. Verdict
**PASS 2A COMPLETE — CLEAN.** Both `ch_07.json` and `ch_08.json` pass all exegetical, Aramaic/Hebrew morphological, divine-name, *Ketiv/Qere*, Swete `LXX-B`, zero-DSS, and public-note hygiene checks with `([], [])` from `export_bible.audit_ot_chapter`. Ready for Pass 2B / Pass 3 (`auditor_model` remains `""`).
