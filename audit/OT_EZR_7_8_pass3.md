# Pass 3 Audit Report — Ezra (`EZR`) Chapters 7–8 (Two-Stage Blind Back-Translation & Stamp)

- **Scope:** `EZR 7:1–28` (`28` vv, `436` WLC tokens, `15` Imperial Aramaic vv `7:12–26`) + `EZR 8:1–36` (`36` vv, `463` WLC tokens, all Hebrew) = **`64` prose verses, `899` WLC tokens**
- **Target Files Audited & Stamped:**
  - `translations/ot/EZR/ch_07.json`
  - `translations/ot/EZR/ch_08.json`
- **Translator Model:** `Gemini Neon (XHigh)`
- **Stamped `auditor_model`:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Post-Stamp `export_bible.audit_ot_chapter`:**
  - `EZR 7`: `([], [])` — **PASS** (`pericope_mismatches = []`)
  - `EZR 8`: `([], [])` — **PASS** (`pericope_mismatches = []`)
- **Final Verdict:** **PASS — 0 text/note defects found; stamped cleanly (`auditor_model` only).**

---

## 1. Stage 1 — Blind Back-Translation Summary (No Source / Notes / Brief Viewed)

Extracted only the English `analytical`, `literary`, and `dynamic` strings for all `64` verses prior to inspecting any source JSON, `brief_EZR.md`, `glossary_historical.json`, or `exegetical_note` field.

| Passage | Blind Back-Translation Check (`OLV` / `ODV`) | Stage 1 Flag Raised for Stage 2 |
|---|---|---|
| `7:10` Ezra’s calling | Clear threefold mission (*study*, *do*, *teach*) regarding Yahweh’s Law, statutes, and ordinances. | Verify `ODV` “**its** statutes and ordinances” against bare Hebrew nouns. |
| `7:12–26` Artaxerxes’ rescript | Reads as an authentic Achaemenid chancery decree: royal authorization (`7:13`), seven counselors (`7:14`), silver/gold/vessels (`7:15–19`), Trans-Euphrates treasury ceilings (`7:20–22`), wrath avoidance (`7:23`), tax exemption for six temple orders (`7:24`), magistrates/judges (`7:25`), and four penalties (`7:26`). Multi-verse quote opens `7:12` and closes `7:26`. | Verify `OLV` “money” (`7:17`) vs. “silver”; `ODV` “sacred” (`7:19`), “olive oil” (`7:22`), “divine” (`7:23`); `OAV` `[as for]` (`7:24`); K/Q pairs (`7:18 [2×], 7:25, 7:26`). |
| `7:27–28` Memoir opening | Clean shift to first-person doxology and strengthening by the hand of Yahweh. | Verify transition from Imperial Aramaic (`7:26`) back to Hebrew (`7:27`). |
| `8:1–20` Caravan list & Casiphia mission | Priestly/Davidic heads (`8:2`), twelve lay clans (`8:3–14`), muster at Ahava canal (`8:15`), eleven-man delegation to Iddo at Casiphia (`8:16–17`), Sherebiah/Hashabiah/220 temple servants (`8:18–20`). | **Key blind catch (`8:14`):** `OAV` “with **him**” vs. `OLV`/`ODV` “with **them**”. Verify `8:3`/`8:5` Shecaniah openings and `8:16` `teachers` for `מְבִינִים`. |
| `8:21–23` Ahava fast | Fast proclaimed for safe passage rather than requesting royal cavalry, citing God’s protective hand and anger. | Verify `8:22` *anger* lock and `8:23` Niphal tolerative sense. |
| `8:24–30` Treasure weights | Twelve priests + Sherebiah, Hashabiah, and ten companions entrusted with 650 talents silver, 100 talents silver vessels, 100 talents gold, 20 gold bowls (1,000 darics), and 2 burnished bronze vessels; multi-verse quote opens `8:28`, closes `8:29`. | Verify `ODV` “fellow Levites” (`8:24`) and K/Q (`8:25`). |
| `8:31–36` Departure, delivery & offerings | Departed 12th of 1st month, arrived Jerusalem, 3-day rest, weighed on 4th day before four receivers, burnt offerings (12/96/77/12), royal decrees handed to satraps and governors Beyond the River. | Verify `8:36` *satraps* lock and exact sacrificial counts. |

---

## 2. Stage 2 — Source Comparison & Lock Verification

### A. Quantitative & Structural Parity (`data/ot/EZR/ch_07..08.json` + `Ezra.xml`)

| Metric | Target / Brief | `ch_07` | `ch_08` | Total / Status |
|---|---|---:|---:|---|
| Verses (`is_poetry: false`, `0` `\n`) | `64/64` prose | `28` | `36` | **`64/64` PASS** |
| WLC Tokens | `899` | `436` | `463` | **`899` PASS** |
| Imperial Aramaic verses (`is_aramaic`) | `15` (`7:12–26`, `0` mixed) | `15` | `0` | **`15` PASS** |
| `H3068` (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` `LORD`) | `7 / 4` | `7` | `4` | **`11/11` exact tier match — PASS** |
| `H430` (`God`, Heb. sections only) | `5 / 12` | `5` | `12` | **`17/17` exact match — PASS** |
| `H426` (`God`, Aram. `7:12–26` only) | `16 / 0` | `16` | `0` | **`16/16` exact match, `0` `YHWH`/`Yahweh` — PASS** |
| `H136` | `0 / 0` | `0` | `0` | **`0` PASS** |
| Masoretic *Ketiv/Qere* (follow *Qere*, cite both) | `6 vv / 8 pairs` | `3 vv / 4 p` | `3 vv / 4 p` | **`6/6 vv` (`8/8` pairs) — PASS** |
| Swete `LXX-B` (`2 Esdras` `Ezr`) | `63/64` (`8:5` blank) | `28/28` | `35/36` | **PASS** (`8:5` omission noted) |
| Word-ratio bounds `[0.85, 4.20]` | All verses/tiers | `0` flags | `0` flags | **PASS** |
| Masoretic *paseq* citations (`Ezra.xml`) | Verified exact | `7:11` (`1`), `7:17` (`1`) | `8:35` (`2`), `8:36` (`1`) | **PASS** (`8:18` aleph-dagesh confirmed) |

### B. Resolution of Stage 1 Flags & Required Locks

- **`8:14` (“with him” vs. “with them”):** **Verified authentic, no edit needed.** MT reads singular `וְעִמּוֹ` (*and with him*, reflecting primary leadership under Uthai); `OAV` preserves singular “with him,” `OLV`/`ODV` smooth to plural “with them,” and the `8:14` `exegetical_note` transparently explains both.
- **`7:10`:** *study, do, teach* locked across all three tiers (`ODV` possessive “its” referring to “the Law of Yahweh” is faithful dynamic clarity).
- **`7:12` & `7:27` language-switch notes:** Both explicitly mark the Imperial Aramaic resumption (`7:12–26`, `15` vv) and Hebrew/first-person memoir resumption (`7:27`).
- **`7:24` `OAV` `[as for]`:** Present verbatim (`[as for] all the priests...`).
- **`8:5` `LXX-B` blank note:** Explicitly documents Codex Vaticanus omission via eye-skip on `מִבְּנֵי שְׁכַנְיָה` (and cites `Codex Alexandrinus` / `1 Esdras 8:32`).
- **`8:22` *anger*:** Present across all three tiers (`H639` `וְאַפּוֹ`).
- **`8:36` *satraps*:** Present across all three tiers (`H323` `אֲחַשְׁדַּרְפְּנֵי`).
- **Persian/Aramaic glossary terms verified:** `H1882` (`7:12, 14, 21, 25, 26 [2×]`), `H1881` (`8:36`), `H2942` (`7:13, 21`), `H6346` (`8:36`), `H323` (`8:36`), `H5411` (`7:7, 8:17, 8:20 [2×]`), `H5412` (`7:24`), `H4430` (`8×` in ch. 7).
- **K/Q pairs verified (all 6 vv / 8 pairs follow *Qere*, cite both `Ketiv` and `Qere` verbatim):** `7:18` (`עליך`/`עֲלָךְ`, `אחיך`/`אֶחָךְ`), `7:25` (`דאנין`/`דָּאיְנִין`), `7:26` (`לשרשו`/`לִשְׁרֹשִׁי`), `8:14` (`וזבוד`/`וְזַכּוּר`), `8:17` (`ואוצאה`/`וָאֲצַוֶּה`, `הנתונים`/`הַנְּתִינִים`), `8:25` (`ואשקולה`/`וָאֶשְׁקֳלָה`).
- **Other Stage 1 nuances (`7:17` “money”, `7:19` “sacred”, `7:22` “olive oil”, `7:23` “divine”, `8:16` “teachers”, `8:24` “fellow Levites”):** All faithful idiomatic tier choices; no surgical edits warranted.
- **Arithmetic & Swete `LXX-B` spot-checks:** `8:3–14` lay total = `1,496` confirmed; `7:22` & `8:26–27` metric equivalents accurate; full `LXX-B` texts verified on all `19` long verses (`7:6, 7, 17, 21, 23, 24, 25, 26, 28; 8:15, 16, 17, 18, 21, 22, 25, 31, 33, 35`) — exact match.

### C. Public Hygiene & Clean-Room Check

- **`0` Qumran/DSS citations** (`4Q117` / `4QEzra` / `Qumran` / `DSS` / `Dead Sea` / `DJD` all absent).
- **`0` internal filenames, raw XML/OSHB tags, or meta-language** (`locked`, `primary tiers`, `Overrides`, `WLC`, `OAV`/`OLV`/`ODV`).
- **`0` straight ASCII quotes** (`"` / `'`), **`0` stray `*`/`_`**.
- **Curly quotes 100% balanced** across both chapters (multi-verse quotes properly span `7:12`–`7:26` and `8:28`–`8:29`).
- **`0` `LORD`, `0` `behold`, `0` `leprosy`/`leper`/`leprous`, `0` doubled words.**
- **`0` `shall`, `0` contractions, `0` single `[...]` in `OLV`/`ODV`.**
- **Pericope alignment:** `7` pericopes (`EZR-07-P1..P3`, `EZR-08-P1..P4`) cleanly partition vv. `1–28` and `1–36` with `0` mismatches.

---

## 3. Edits Applied

| File | Edit |
|---|---|
| `translations/ot/EZR/ch_07.json` | Stamped `auditor_model` only (`0` text or note edits needed). |
| `translations/ot/EZR/ch_08.json` | Stamped `auditor_model` only (`0` text or note edits needed). |
