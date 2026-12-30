# Pass 2A Audit Report — 1 Chronicles (`1CH`) Chapters 1–3

> **Scope:** `translations/ot/1CH/ch_01.json` (`54` vv, `422` tok), `ch_02.json` (`55` vv, `535` tok), `ch_03.json` (`24` vv, `195` tok) — **`133` prose verses, `1,152` WLC tokens** (opening batch of Milestone H4).  
> **Governance:** `CHARTER.md` v2.0, `data/ot/1CH/brief_1CH.md`, `data/ot/glossary_historical.json`.  
> **Pass 2A Verdict:** **PASS** — `4` source-verified surgical edits applied (`ch_01`: `1`, `ch_02`: `3`, `ch_03`: `0`); `auditor_model` intentionally left `""` for Pass 3.

---

## 1. Automated & Lock Verification Summary

| Check | `ch_01` | `ch_02` | `ch_03` | Total / Status |
|---|---:|---:|---:|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS (`0` errors, `0` warnings)** |
| Verses / WLC Tokens | `54` / `422` | `55` / `535` | `24` / `195` | **`133` vv / `1,152` tok** |
| `H3068` (`YHWH` / `Yahweh`) | `0` | `1` (`2:3`) | `0` | **`1/1` exact (`0` all-caps `LORD`)** |
| `H430` / `H136` / `H3069` / `H3050` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | **PASS (`0` across batch)** |
| Prose Lock (`is_poetry: false`, `\n = 0`) | `54/54`, `0` | `55/55`, `0` | `24/24`, `0` | **PASS (`133/133` prose)** |
| Masoretic *Ketiv/Qere* (vv / pairs) | `3/3` (`11, 46, 51`) | `2/2` (`16, 55`) | `1/1` (`24`) | **PASS (`6/6` follow *Qere*, both cited)** |
| Short Genealogy Verses (`<= 4` tok) | `9` | `4` | `4` | **`17/17` inside `[1.00, 3.33]`** (bounds `[0.85, 4.20]`) |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | `0` | **PASS** |
| Straight ASCII Quotes / Unbalanced Curly Quotes | `0` / `0` | `0` / `0` | `0` / `0` | **PASS** |
| Qumran / DSS Citations | `0` | `0` | `0` | **PASS (`0` extant `1CH` scrolls)** |
| Public Note Hygiene (internal paths/tags/italics) | `0` issues | `0` issues | `0` issues | **PASS** |
| `auditor_model` | `""` | `""` | `""` | **PASS (reserved for Pass 3)** |

---

## 2. Itemized Surgical Edits Applied (`4` Edits)

| # | Ref | Field | Before | After | Rationale |
|---:|---|---|---|---|---|
| 1 | **`1:51`** | `dynamic` | `Then Hadad died. The clan chiefs of Edom were Timna, Alvah, Jetheth,` | `Then Hadad died. The clan chiefs of Edom were Chief Timna, Chief Alvah, Chief Jetheth,` | Harmonizes `1:51` ODV with `1:52–54` ODV (`Chief Oholibamah… Chief Iram`), consistently tracking all `11×` `אַלּוּף` (`H441`) titles. Ratio `14/11 = 1.27`. |
| 2 | **`2:17`** | `exegetical_note` | `though Septuagint manuscripts of 2 Sam 17:25 align with Ishmaelite / Jezreelite).` | `though some Septuagint manuscripts of 2 Sam 17:25 read Jezreelite or Ishmaelite, while Codex Vaticanus reads Ἰσραηλείτης).` | Verified directly against `data/ot/2SA/ch_17.json` (`2SA 17:25` Swete `LXX-B`): Vaticanus reads `ὁ Ἰσραηλείτης` (*Israelite*); prevents overclaiming for the whole LXX tradition. |
| 3 | **`2:50`** | `exegetical_note` | `compare 3:10, 19, 21, 23; Swete LXX renders plural υἱοὶ Ὣρ ‘sons of Hur’).` | `compare 3:19, 21, 23; Swete LXX renders plural υἱοὶ Ὣρ ‘sons of Hur’).` | `3:10` (`וּבֶן־שְׁלֹמֹה רְחַבְעָם אֲבִיָּה בְנוֹ…`) introduces one immediate son followed by a vertical chain, not multiple siblings like `2:50`, `3:19`, `3:21`, and `3:23`. |
| 4 | **`2:51`** | `exegetical_note` | `Swete LXX expands the first clause by splitting Bethlehem into two names (Σαλωμὼν πατὴρ Βαιθά, Λαμμὼν πατὴρ Βαιθαλάεμ).` | `Swete LXX expands the first clause by splitting Salma of Bethlehem into two founder-town pairs (Σαλωμὼν πατὴρ Βαιθά, Λαμμὼν πατὴρ Βαιθαλάεμ).` | Precision fix: Swete `LXX-B` splits both the founder (`Σαλωμὼν` / `Λαμμὼν`) and the place (`Βαιθά` / `Βαιθαλάεμ`). |

*`ch_03.json` required `0` edits; all `24` verses, names, tallies (`3:4, 5, 8, 20, 22, 24`), `LXX-B` notes, `3:1` Leningrad spelling note, and `3:24` K/Q passed cleanly.*

---

## 3. Mandatory Pass 2A Apparatus & Lexical Audits

### A. Masoretic *Ketiv/Qere* (`6/6` Verified)
- **`1:11`**: *Ketiv* `לודיים` / *Qere* `לוּדִים` — primary tiers follow *Qere* (`Ludim`); both forms cited; notes `LXX-B` omits `1:11–16`.
- **`1:46`**: *Ketiv* `עיות` / *Qere* `עֲוִית` — primary tiers follow *Qere* (`Avith`); both forms cited.
- **`1:51`**: *Ketiv* `עליה` / *Qere* `עַלְוָה` — primary tiers follow *Qere* (`Alvah`); both forms cited; notes `LXX-B` transposition of Samlah & Shaul.
- **`2:16`**: *Ketiv* `ואחיתיהם` / *Qere* `וְאַחְיוֹתֵיהֶם` — primary tiers follow *Qere* (`their sisters`); both forms cited.
- **`2:55`**: *Ketiv* `ישבו` (finite verb *they dwelt*) / *Qere* `יֹשְׁבֵי` (construct participle *inhabitants of / living at [Jabez]*) — primary tiers strictly follow *Qere*; both forms cited.
- **`3:24`**: *Ketiv* `הדיוהו` / *Qere* `הוֹדַוְיָהוּ` — primary tiers follow *Qere* (`Hodaviah`); both forms cited.

### B. Swete `LXX-B` (`1 Paralipomena`) Alignment & Omissions
- **`1:11–16`** (`6` vv): Confirmed genuine `LXX-B` omissions documented cleanly in each verse’s `exegetical_note`.
- **`1:17`**: Confirmed `LXX-B` truncation (`Υἱοὶ Σήμ· Αἰλὰμ καὶ Ἀσσοὺρ`) documented accurately.
- **`1:18–23`** (`6` vv): Confirmed genuine `LXX-B` omissions documented cleanly in each verse’s `exegetical_note`.
- **`1:48`**: Confirmed `LXX-B` blank caused by transposition of Samlah (`1:47b–48a`) and Shaul (`1:48b–49a`) into Swete `1:51`; documented across `1:47, 48, 49, 51`.

### C. Lexical Traps, Glossary Locks & Special WLC Notes
- **`1:10` `H2490` `חָלַל`**: Properly rendered as `began to be` (`OAV`), `was the first to become` (`OLV`), `became the first` (`ODV`) — zero *profane/defile* bleed.
- **`2:7` `H4603` `מָעַל` (*Achar*)**: Properly locks Chronicler signature `acted-unfaithfully` / `acted unfaithfully` paired with `עוֹכֵר` (*troubler*) and locked `חֵרֶם` (`devoted-thing` / `devoted to destruction` / `set apart for destruction`). (`H4604` = `0` in chs. 1–3.)
- **`H1004` (`2:55`), `H3667` (`1:8, 13`), `H5869` (`2:3`), `H3097` (`2:16`), `H8096` (`3:19`), `H5387` (`2:10`), `H1060`, `H5650`**: All verified clean against automated OSHB homograph traps (`between`, `merchant`, `spring`, `is father`, `Shimeah`, etc.). `H5921` and `H7218` = `0` in chs. 1–3.
- **`2:52` WLC word-division note**: Accurately notes WLC’s division of `הָרֹאֶה` (`Haroeh` / *the seer*) without leaking internal `exegesis` tag syntax.
- **`3:1` WLC Leningrad spelling note**: Accurately notes `דָויִד` (plene *yod* with defective pointing) without leaking internal `n="1"` tag syntax.

### D. Token-by-Token Name & Line Fidelity
All `133` verses inspected line-by-line across `MT/WLC`, `LXX-B`, `OAV`, `OLV`, `ODV`, and `exegetical_note`: zero dropped, added, duplicated, or father-son-shifted names. Notable MT vs. parallel nuances preserved faithfully (`1:6` *Diphath*, `1:7` *Rodanim*, `1:22` *Ebal*, `1:30` *Hadad*, `1:34` *Israel*, `1:36` *Zephi*, `1:40` *Alian/Shephi*, `1:41` *Hamran*, `1:42` *Jaakan/Dishon*, `1:50` *Hadad/Pai*, `2:6` *Zimri/Dara*, `2:13` *Shimea*, `2:17` *Jether the Ishmaelite*, `2:31` *Ahlai* = *child*, `3:1` *Daniel*, `3:5` *Shimea/Bath-shua daughter of Ammiel*, `3:19` *Pedaiah*, `3:22` 5-names-vs-*six* tally).

### E. Post-Edit Re-Verification
Re-ran `export_bible.audit_ot_chapter('1CH', ch)` + full custom Pass 2A gate script after edits: **`ch_01`, `ch_02`, `ch_03` all return `([], [])`**, **`0` custom issues**, short-verse ratios **`[1.00, 3.33]`**, `auditor_model` = `""` on all three files.

---

*Pass 2A complete for `1CH 1–3` — ready for Pass 2B / Pass 3 blind back-translation and stamping.*
