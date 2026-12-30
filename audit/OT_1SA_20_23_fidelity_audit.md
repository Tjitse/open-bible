# Pass 2A Fidelity & Lexical Audit — 1 Samuel 20–23 (`1SA 20–23`)

- **Scope:** `1SA 20–23` (4 chapters, **109 prose verses**, **1,840 WLC/OSHB tokens** — Jonathan’s Farewell, Nob, Adullam, Keilah)
- **Governance:** `CHARTER.md` v2.0 (clean-room MT/WLC base, Swete LXX [1909–1930, B] apparatus, BDB/Strong’s via `openscriptures/HebrewLexicon`, verified *DJD XVII* Qumran bounds)
- **Locked Glossary:** `data\ot\glossary_historical.json` (`183` locked entries)
- **Files Audited:** `json/ot/1SA/ch_20.json` – `ch_23.json`
- **Files Edited (surgical Pass 2A only):** `ch_20.json` (5 edits), `ch_21.json` (18 edits), `ch_23.json` (2 edits); `ch_22.json` required **0** edits.
- **`auditor_model`:** Retained as `""` across all 4 chapters (reserved for Pass 3).

---

## 1. Executive Gate Summary

| Verification Gate | Required | Verified Result | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter('1SA', c, src, tr)` | `0 errors, 0 warnings` (`c = 20–23`) | `ch_20`: `0/0` · `ch_21`: `0/0` · `ch_22`: `0/0` · `ch_23`: `0/0` | PASS |
| Verse & Token Coverage | `109` vv / `1,840` toks | `ch_20`: `42/703` · `ch_21`: `16/282` · `ch_22`: `23/419` · `ch_23`: `28/436` | PASS |
| `H3068` Divine Name Lock (`YHWH` / `Yahweh`) | `29/29/29` (`13/2/4/10`) | `ch_20`: `13/13/13` · `ch_21`: `2/2/2` · `ch_22`: `4/4/4` · `ch_23`: `10/10/10` | PASS |
| All-caps `LORD` in main tiers | `0` | `0` | PASS |
| *Ketiv/Qere* Hard Lock (`Qere` in tiers + both in note) | `12` vv / `14` pairs | `12/12` vv, `14/14` pairs verified verbatim | PASS |
| `Sp2fs` Pausal `2ms` Overrides | `6` tokens (`20:4, 8, 9[2×], 13; 21:2`) | `6/6` rendered masculine singular across tiers | PASS |
| `HTa` `אַף` (`H639` *anger*) Override | `20:30` | `20:30` translated *anger* (`H639`) in all 3 tiers | PASS |
| `is_poetry: false` & `\n` line breaks | `109/109` `false`, `0` `\n` | `109/109` `false` (incl. `21:12`), `0` `\n` | PASS |
| Straight ASCII quotes (`'`/`"`) | `0` across all fields | `0` | PASS |
| Chapter-level Curly Quote Balance | 100% balanced | 100% balanced (`check_curly_balance`) | PASS |
| Stray markdown `*`/`_` in `exegetical_note` | `0` | `0` | PASS |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall` or contractions in `ODV` | `0` | `0` | PASS |
| Internal filenames / raw `JSON` / `offset` in public notes | `0` | `0` (all `22` occurrences scrubbed across `ch_20, 21, 23`) | PASS |
| Word-to-Token Length Ratio | `[0.85, 4.20]` | **`[1.09, 2.77]`** (every tier, every verse) | PASS |
| `auditor_model` | `""` | `""` on `ch_20..23` | PASS |

---

## 2. Itemized Surgical Edits Applied (`25` total replacements)

### 2.1 MT / Discourse / Analytical Fidelity Edits (`5` edits)

| Ref | Tier | Before | After | Audit Rationale |
|---|---|---|---|---|
| `1SA 20:19` | `ODV` | `The day after tomorrow, toward evening, go down quickly to the spot where you hid before when this trouble began, and stay by the stone Ezel.` | `The day after tomorrow, go down quickly to the spot where you hid before when this trouble began, and stay by the stone Ezel.` | MT `20:19` (`וְשִׁלַּשְׁתָּ תֵּרֵד מְאֹד`) contains no word for *evening* (pulled erroneously from `20:5`), and introducing *toward evening* creates an avoidable narrative tension with `20:35` (`בַבֹּקֶר`, *in the morning*). |
| `1SA 20:25` | `ODV` | `The king took his usual seat by the wall, with Jonathan opposite him and Abner seated beside Saul, but David’s place was empty.` | `The king took his usual seat by the wall; Jonathan stood up, and Abner sat beside Saul, but David’s place was empty.` | **Major MT-fidelity fix:** MT reads `וַיָּקָם יְהוֹנָתָן` (*and Jonathan stood up*), not *sat opposite him* (which echoed conjectural `וַיֵּשֶׁב מִמּוּל` / commercial English readings rather than MT; even Swete `προέφθασεν τὸν Ἰωναθάν` means *anticipated/preceded*). Now aligned with MT and `OAV`/`OLV`. |
| `1SA 20:42` | `OAV` | `and between my seed [offspring] and your seed [offspring] until forever.` | `and between my seed [offspring] and between your seed [offspring] until forever.` | MT repeats preposition `וּבֵין` (`H996`, token #19) before `זַרְעֲךָ`; restored the second `between` for strict hyper-literal `OAV` parity. |
| `1SA 21:14` | `ODV` | `He scribbled senseless marks on the city gate doors and let drool run down his beard.` | `He scribbled marks on the city gate doors and let drool run down his beard.` | Tightened `ODV` to MT `וַיְתָיו עַל־דַּלְתוֹת הַשַּׁעַר` (*made/scratched marks on the gate doors*) by removing the ungrounded adjective *senseless*. |

*(Note: `1SA 22` passed full verse-by-verse inspection with `0` fidelity or apparatus defects.)*

### 2.2 Public-Facing Note Hygiene Cleanup (`21` replacements — zero raw `JSON` / `offset` jargon)

Earlier `1SA` chapters (`ch_01–19`) never expose internal pipeline words like `JSON` or `offset` in reader-facing footnotes (while preserving standard OSHB morphological tag citations such as `Sp2fs` and `HTa` where documenting mis-tags). All `21` occurrences of `JSON`/`offset` in `ch_20`, `ch_21`, and `ch_23` were rewritten to clean, print-ready scholarly Swete LXX versification phrasing:

- **`ch_20.json` (`2` notes):**
  - `20:15`: `which is why 20:16 appears empty in the verse-aligned JSON.` → `which is why MT 20:16 has no separate verse entry in Swete’s numbering.`
  - `20:16`: `Although the source JSON alignment for ch. 20 shows no Greek text at 20:16, this verse is NOT absent from Greek` → `Although Swete LXX (B) has no separate verse numbered 20:16, this verse is NOT absent from Greek`
- **`ch_21.json` (`17` note edits across `21:1–16`):**
  - `21:1` (2 edits): replaced `SWETE OFFSET` → `SWETE VERSIFICATION SHIFT` and rewrote `SWETE LXX JSON SHIFT` note to state cleanly that Swete LXX numbers MT `21:2–16` as `21:1–15` (so Swete `21:15` = MT `21:16`).
  - `21:2–15` (14 edits): replaced every `at JSON 21:k` / `aligned at JSON 21:k` with `Swete LXX 21:k` / `Swete LXX (21:k)` (matching Swete’s printed Cambridge edition numbering).
  - `21:16` (1 edit): rewrote `digitized ch. 21 source JSON` / `1-verse JSON offset` to state cleanly that Swete LXX’s exact translation of MT `21:16` is numbered `21:15`.
- **`ch_23.json` (`2` notes):**
  - `23:11`: `which explains why 23:12 appears empty in the verse-aligned JSON.` → `which explains why MT 23:12 has no separate verse entry in Swete’s numbering.`
  - `23:12`: `Although the digitized ch. 23 source JSON shows no Greek text at 23:12, this oracle is NOT absent from Greek—` → `Although Swete LXX (B) has no separate verse numbered 23:12, this oracle is NOT absent from Greek—`

---

## 3. Complete Verification Matrices

### 3.1 *Ketiv/Qere* Registry (`12` verses / `14` pairs — 100% Verified)

| # | Ref | *Ketiv* | *Qere* (Main Tiers) | Verbatim in `exegetical_note` |
|---:|---|---|---|---|
| 1 | `20:1` | `מנוות` | `מִנָּיוֹת` (*from Naioth*) | Verified |
| 2 | `20:2` | `עשה` | `לֹא יַעֲשֶׂה` (*will not do*) | Verified |
| 3 | `20:24` | `על` | `אֶל` (*to the meal*) | Verified |
| 4 | `20:38` | `החצי` | `הַחִצִּים` (*the arrows*) | Verified |
| 5 | `21:12` (1/2) | `באלפו` | `בַּאֲלָפָיו` (*his thousands*) | Verified |
| 6 | `21:12` (2/2) | `ברבבתו` | `בְּרִבְבֹתָיו` (*his ten thousands*) | Verified |
| 7 | `21:14` | `ויתו` | `וַיְתָיו` (*scratched marks*) | Verified |
| 8 | `22:13` | `אלו` | `אֵלָיו` (*to him*) | Verified |
| 9 | `22:15` | `לשאול` | `לִשְׁאָל` (*to inquire*) | Verified |
| 10 | `22:17` | `אזנו` | `אָזְנִי` (*my ear*) | Verified |
| 11 | `22:18` (1/2) | `לדויג` | `לְדוֹאֵג` (*to Doeg*) | Verified |
| 12 | `22:18` (2/2) | `דויג` | `דּוֹאֵג` (*Doeg*) | Verified |
| 13 | `22:22` | `דויג` | `דּוֹאֵג` (*Doeg*) | Verified |
| 14 | `23:5` | `ואנשו` | `וַאֲנָשָׁיו` (*and his men*) | Verified |

### 3.2 Morphological Overrides, Key Terms & Cross-References

- **`Sp2fs` Pausal `2ms` Overrides (`6` tokens):** `20:4` (`לָּךְ`), `20:8` (`עִמָּךְ`), `20:9` (`לָּךְ`, `לָךְ`), `20:13` (`עִמָּךְ`), `21:2` (`אִתָּךְ`) — all 6 accurately rendered masculine singular and explicitly annotated.
- **`HTa` `אַף` (`H639` *anger*) Override:** `20:30` (`וַיִּחַר־אַף שָׁאוּל`) accurately translated *anger* across all 3 tiers (`OAV`, `OLV`, `ODV`). Genuine adverbial `H637` hits (`21:6`, `23:3` `וְאַף כִּי`) and `HNcmsa` `20:34` (`בָּחֳרִי־אָף`) are properly distinguished.
- **Locked Terms & Themes:**
  - `H2617` `חֶסֶד` (`20:8, 14, 15`): locked to `steadfast-love` (`OAV`), `steadfast love` (`OLV`), and `covenant loyalty` / `unfailing love` (`ODV`).
  - `H646` `אֵפוֹד` (`21:10; 22:18; 23:6, 9`): locked to `ephod` across all 3 tiers (4/4 verses).
  - `H5555` `סֶלַע הַמַּחְלְקוֹת` (`23:28`): locked to *Rock of Escape* across all 3 tiers (note mentions *Sela-hammahlekoth*, *Rock of Divisions/Partings*, and Swete `Πέτρα ἡ μερισθεῖσα`).
  - `21:1–10` Nob & `Mark 2:25–26` (plus `Matt 12:3–4; Luke 6:3–4`): documented accurately at `21:2` and `21:7`.
  - Automated OSHB gloss traps (`forasmuch`, `Leb Qamay`, `kinsfolk`, `spring` for eyes, `thou`, `Rôsh`, `eat` for `H3898` *fight*, `handle` for `נָשַׁק` *kiss*): **0** leaks across all 109 verses.
  - Versification boundaries: `20:42–21:1` (EV `20:42b` / Swete `20:43`) and `23:28–24:1` (EV `23:29` = MT `24:1`) clearly documented.

### 3.3 Swete LXX Alignment & DSS Extant Bounds Audit

- **Programmatic Greek Citation Check:** Every Greek phrase cited in `exegetical_note` across `ch_20–23` was verified programmatically against the actual Swete LXX text (`ch_20` direct, `ch_20:16` folded into Swete `20:15`, **`ch_21` shifted `v-1`**, `ch_22` direct, `ch_23:12` telescoped into Swete `23:11`). **0 mis-cited Greek readings.**
  - Notably confirmed `20:42` Codex B orthographic slip `σηέρματός` (for `σπέρματός`), `21:12` Swete preservation of the women’s victory refrain (at Swete `21:11`), `21:16` Swete `ἐλαττοῦμαι ἐπιλήμπτων ἐγώ...` (at Swete `21:15`), `22:18` numerical variant (`85` vs. Swete `305`), `23:2` scribal slip (`καὶ πατάξεις τὴν Κεειλά`), and `23:13` numerical variant (`600` vs. Swete `400`).
- **Strict Qumran / DSS Bounds Check:**
  - `4QSamᵇ` (`4Q52`, *DJD XVII*): cited as extant **only** inside `20:26–42; 21:1–2, 4–9; 22:8–9; 23:8–20, 22–23` (lacunose verses `21:3; 23:21` and non-extant spans explicitly noted as absent/lacunose).
  - `4QSamᵃ` (`4Q51`, *DJD XVII*): cited as extant **only** inside `20:37–40; 22:10–11`; explicitly noted as completely absent from `ch 21` and `ch 23`.
  - `1Q7` / `4Q53`: **0** citations in `1SA 20–23`.

---

## 4. Chapter-by-Chapter Quantitative Snapshot (Verified Against Source JSON)

| Ch | Vv | Tokens | WLC Para Starts | `H3068` | `H430` | K/Q (vv/p) | Swete Aligned | `audit_ot_chapter` |
|---:|---:|---:|---|---:|---:|---:|---:|---|
| `20` | 42 | 703 | 14 (`1, 5, 9, 10, 11, 12, 18, 24, 27, 28, 30, 32, 34, 35`) | 13 | 1 | 4/4 | 41/42 (`16` folded into `15`) | `0 err, 0 warn` |
| `21` | 16 | 282 | 3 (`1, 6, 10`) | 2 | 0 | 2/3 | 15/16 (1-v Swete shift) | `0 err, 0 warn` |
| `22` | 23 | 419 | 7 (`1, 5, 6, 9, 12, 14, 18`) | 4 | 3 | 5/6 | 23/23 | `0 err, 0 warn` |
| `23` | 28 | 436 | 10 (`1, 3, 4, 5, 6, 10, 12, 13, 16, 19`) | 10 | 5 | 1/1 | 27/28 (`12` folded into `11`) | `0 err, 0 warn` |
| **Total** | **109** | **1,840** | **34** | **29** | **9** | **12/14** | **106/109** | **`0 err, 0 warn`** |

*Pass 2A Fidelity & Lexical Audit complete — ready for Pass 2B / Pass 3.*
