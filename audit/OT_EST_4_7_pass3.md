# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Esther (`EST`) 4–7

- **Scope:** `EST 4:1–7:10` (`4` chapters, `55` prose verses, `1,000` WLC/OSHB tokens)
- **Files Certified:**
  - `translations/ot/EST/ch_04.json` (`17` vv, `285` tokens)
  - `translations/ot/EST/ch_05.json` (`14` vv, `265` tokens)
  - `translations/ot/EST/ch_06.json` (`14` vv, `263` tokens)
  - `translations/ot/EST/ch_07.json` (`10` vv, `187` tokens)
- **Auditor Stamp (`auditor_model`):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Status:** **CERTIFIED — PASS (`([], [])` on all 4 chapters)**

---

## 1. Stage 1 — Blind Back-Translation Summary (Pre-Source)

All `55` verses (`analytical`, `literary`, `dynamic`) and all `7` pericope titles were read blind before opening `brief_EST.md`, `data/ot/EST/ch_04..07.json`, or `exegetical_note` fields.

- **Referent & flow clarity:** Narrative voice, speaker attribution, and scene transitions read cleanly across all 3 tiers (`4:6`→`4:7` intentional comma continuation in `OLV`; `5:4` preserved ambiguous `him`; `6:8` `upon whose head` preserving Hebrew relative-clause nuance; `7:6` staccato climax).
- **Flagged items carried into Stage 2:**
  - `OAV` `5:3`, `5:6`, `7:2`: awkward inserted `even` on `it` (`Up to half of the kingdom—even it shall be given/done!`) vs. parallel first clause in `5:6` (`And it shall be given to you!`).
  - `4:13` `ODV` (`you alone will escape`), `5:8` `ODV` (`tomorrow` in both clauses + `answer the king’s question`), `5:14` `OAV` (`[gallows]` once on first occurrence vs. `wooden-pole` in `6:4; 7:9–10`), `4:16` `OAV` (`if [as] I perish, I perish`), `7:8` `OLV` (`veiled Haman’s face`).
  - Zero unintended divine names detected in Stage 1.

---

## 2. Stage 2 — Source Verification & Hard-Lock Matrix

| Hard Lock / Gate | Required | Verified Result |
|---|---|---|
| **Zero divine names (`OAV`, `OLV`, `ODV`, pericope titles)** | `0` hits (`\b(YHWH\|Yahweh\|LORD\|Lord\|God\|lord\|god)\b`) | **`0` hits** (`H3068 = 0`, `H430 = 0`, `H136 = 0` in source) |
| **100% prose lock** | `is_poetry: false`, `0` `\n` across `55` vv | **`0` poetry flags, `0` `\n`** |
| **K/Q (`4:7`, `1/1`)** | Primary follows *Qere*; note cites both | **PASS** — `ביהודיים` (K, *Yathir*) / `בַּיְּהוּדִים` (Q); note cites both |
| **Swete `LXX-B` blank (`4:6`)** | Noted in `exegetical_note` only | **PASS** — `has_lxx_text: false` (Swete slot `385791`), documented in `4:6` note |
| **Additions C & D (`4:17`, `5:1–2`)** | Apparatus only; exact segment/word counts | **PASS** — Add C (`4:17`: `30` segs, `589` Greek words); Add D (`5:1`: `11` segs, `189` words; `5:2`: `5` segs, `65` words; total `16` segs, `254` words) |
| **Quoted Greek vs. `data/ot/EST/ch_04..07.json`** | Verbatim (noting citation-form accents only) | **PASS** — all Greek quotes match Swete `LXX-B` (`4:2` `αὐλὴν`/citation `αὐλήν`; `4:8` Swete typo `λὰλησον`/standard `λάλησον`; `4:10` `εἰπὸν`/`εἰπόν`; `5:5` `Ἁμὰν`/`Ἁμάν`; `7:9` `Βουγαθὰν`/`Βουγαθάν`; `4:17` citation `Κύριος`/`θεός`; `7:3` inner-Greek `λαός` proposal) |
| **Genuine `2fs` suffixes (`11×`)** | `4:13, 4:14, 5:3 [3×], 5:6 [3×], 7:2 [3×]` | **PASS** — `11/11` verified `Sp2fs` addressing Esther |
| **Key cruces** | `4:14`, `4:16`, `5:12`, `עֵץ`/`תָּלָה` | **PASS** — `4:14` `from another place`; `4:16` `if [as] I perish, I perish` / `if I perish, I perish`; `5:12` emphatic `אַף` (`Even [moreover]` / `Even more` / `What is more`); `5:14, 6:4, 7:9–10` impalement nuance |
| **DSS / Qumran citations** | **`0`** (no `4Q550` as Esther) | **`0` hits** |
| **Typography & public-note hygiene** | Zero ASCII quotes, stray `*`/`_`, `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, doubled words, internal meta-language; balanced curly quotes | **`0` violations** across all `55` verses and `4` chapter files |

**Stage 1 Flags Cleared Without Edit:** `4:13` `ODV` (`you alone will escape` accurately renders `מִכָּל־הַיְּהוּדִים`), `4:16` `OAV` (`if [as]` transparently marks `כַּאֲשֶׁר`), `5:8` `ODV` (consistent with `5:12` *tomorrow* and explained in note), `5:14` `OAV` (`[gallows]` matches `brief_EST.md` §5.B on first occurrence; `7:9–10` cleanly use `wooden-pole`/`impale`), `7:8` `OLV` (`veiled` matches `חָפוּ` and note).

---

## 3. Itemized Surgical Edits Applied (`8` Content Fixes + `4` Stamps)

| Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `4:14` | `exegetical_note` | `elsewhere only Gen 32:17)` | `elsewhere only Gen 32:17 [EV 32:16])` | MT `Gen 32:17` = EV `32:16` (`Gen 32:1` MT = EV `31:55`) |
| `5:3` | `analytical` | `Up to half of the kingdom—even it shall be given to you!` | `Up to half of the kingdom—it shall be given to you!` | Removes unattested `even` on `it` (`וְיִנָּתֵן`, apodotic *waw*) |
| `5:6` | `analytical` | `Up to half of the kingdom—even it shall be done!` | `Up to half of the kingdom—it shall be done!` | Removes unattested `even` on `it` (`וְתֵעָשׂ`, matching first clause `And it shall be given`) |
| `5:9` | `exegetical_note` | `compare Aramaic Dan 5:19; 6:27)` | `compare Aramaic Dan 5:19; 6:27 [EV 6:26])` | MT `Dan 6:27` = EV `6:26` (`Dan 6:1` MT = EV `5:31`) |
| `6:1` | `exegetical_note` | `compare Gen 31:40; Dan 6:19)` | `compare Gen 31:40; Dan 6:19 [EV 6:18])` | MT `Dan 6:19` = EV `6:18` (`Dan 6:1` MT = EV `5:31`) |
| `6:2` | `exegetical_note` | `compare 2:21; 3:6; 1 Sam 24:7)` | `compare 2:21; 3:6; 1 Sam 24:7 [EV 24:6])` | MT `1 Sam 24:7` = EV `24:6` (`1 Sam 24:1` MT = EV `23:29`) |
| `7:2` | `analytical` | `Up to half of the kingdom—even it shall be done!` | `Up to half of the kingdom—it shall be done!` | Aligns with `5:3, 5:6` (`וְתֵעָשׂ`, apodotic *waw*) |
| `7:10` | `exegetical_note` | `compare Ps 7:15–16; Prov 26:27)` | `compare Ps 7:16–17 [EV 7:15–16]; Prov 26:27)` | Standardizes citation to MT-first (`Ps 7:1` is superscription) |
| `ch_04..07` | `auditor_model` | `""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Exact Pass 3 certification stamp |

---

## 4. Final Verification Output

```text
CH 4: audit=([], []), stamp_ok=True, vv=17
CH 5: audit=([], []), stamp_ok=True, vv=14
CH 6: audit=([], []), stamp_ok=True, vv=14
CH 7: audit=([], []), stamp_ok=True, vv=10

SUMMARY: vv=55, toks=1000, audit_failures=0, divine_hits=0, poetry_hits=0, nl_hits=0, typo_hits=0, meta_hits=0
```
