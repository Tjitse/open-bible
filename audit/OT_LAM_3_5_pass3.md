# Pass 3 Two-Stage Blind Back-Translation Audit — Lamentations (`LAM`) 3–5

- **Scope:** `LAM` chapters 3–5 (`110` poetic verses, `784` WLC/OSHB tokens) — completes certification of all 5 chapters of Lamentations (`154` vv, `1,540` tokens).
- **Files Audited & Stamped:**
  - `json/ot/LAM/ch_03.json` (`66` vv)
  - `json/ot/LAM/ch_04.json` (`22` vv)
  - `json/ot/LAM/ch_05.json` (`22` vv)
- **`auditor_model` Stamp (applied to all 3 chapters):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Certification Verdict:** **`PASS — PERFECT (0 errors, 0 warnings)`**

---

## Stage 1 — Blind Back-Translation Summary

All `110` verses (`OAV`, `OLV`, `ODV`) and all `10` pericope titles were inspected **strictly blind** (zero Hebrew, `LXX-B`, morph, `exegetical_note`, `brief_LAM.md`, or glossary visible) before Stage 2. Blind reading flagged:
- Referent / number mismatches: `3:27` (`a person` in `D` vs. `him` in `3:28–30`), `3:48` (`my eyes` in `L` vs. singular `my eye` in `3:49, 51`), `3:53` (`stones` in `L` vs. singular `a stone` in `A`/`D`), `4:14` (`not could they touch their garments` ambiguous in `A`).
- Archaic diction / commercial echoes: `3:19` `L` (`the wormwood and the gall` KJV echo; contrast `3:5` `L` `poison`), `3:40` `A` (`unto`), `3:45` `A` (`Offscouring`), `4:21` `A` (`unto`), `5:22` `A` (`been-wroth`).
- Structural / idiom checks verified OK in Stage 2: `3:18` ellipsis, `3:20` cataphoric `it` (`zākôr tizkôr … napšî`), `3:22` `tāmnû` (`1cp`) vs. `tammû`, `3:24` future/present nuance, `3:34–36` impersonal infinitives + `lōʾ rāʾāh`, `3:58` plural `rîbê` (`causes` / `cause`), `3:64–66` precative imperfects, `4:3` double K/Q, `4:6` `ʿāwōn` = penalty, `4:16` subject shift, `4:17` `ʿôdênû`, `4:21–22` `Daughter Edom/Zion`, `5:5–6, 8, 10, 12–13, 16, 21–22` idioms & closing crux.

---

## Stage 2 — Source-Verified Surgical Edits Applied (`9` textual fixes + `3` stamps)

| Ref | Tier | Before | After | Source Rationale |
|---|:---:|---|---|---|
| **`LAM 3:19`** | `OLV` | `the wormwood and the gall!` | `the wormwood and the poison!` | Breaks verbatim KJV echo (`wormwood and the gall`); harmonizes `H7219` `רֹאשׁ` with `3:5` `OLV` (`poison`) and `3:19` `ODV` (`poison`). |
| **`LAM 3:27`** | `ODV` | `It is good for a person to learn to bear` | `It is good for a man to learn to bear` | Preserves antecedent harmony with `3:28–30` (`him`/`his`) and echoes `גֶּבֶר` (`H1397`) from `3:1`. |
| **`LAM 3:40`** | `OAV` | `and let-us-return unto YHWH!` | `and let-us-return to YHWH!` | Removes archaic `unto` (`עַד`). |
| **`LAM 3:45`** | `OAV` | `Offscouring and refuse you make-us` | `Scrapings and refuse you make-us` | Replaces KJV-archaic `Offscouring` (echo of KJV `1 Cor 4:13`) with crisp `Scrapings` (`H5501` `סְחִי`, matching `OLV`). |
| **`LAM 3:48`** | `OLV` | `Streams of water pour down from my eyes` | `Streams of water pour down from my eye` | Restores singular number parity with MT `עֵינִי` and `OLV` at `1:16`, `3:49`, and `3:51`. |
| **`LAM 3:53`** | `OLV` | `and cast stones over me;` | `and cast a stone over me;` | Restores singular number parity with MT `אֶבֶן`, `LXX-B` `λίθον`, `OAV`, and `ODV` (supports both sealing-stone and thrown-stone senses). |
| **`LAM 4:14`** | `OAV` | `so-that not could they` | `so-that [people] could not` | Disambiguates impersonal 3mp subject `בְּלֹא יוּכְלוּ יִגְּעוּ` so `their garments` clearly refers to the defiled priests/leaders, not self-touching. |
| **`LAM 4:21`** | `OAV` | `Even unto you will pass-over [the] cup;` | `Even to you will pass-over [the] cup;` | Removes archaic `unto` (`עָלַיִךְ`). |
| **`LAM 5:22`** | `OAV` | `[and] you have been-wroth against us exceedingly.` | `[and] you have been-angry against us exceedingly.` | Removes archaic `wroth` (`קָצַפְתָּ`, `H7107`). |

### Noted (No Edit Required)
- **`bat-ʿammî` (`OAV`):** `LAM 2:11` (outside scope) uses `[the] daughter of my people`, whereas `LAM 3:48, 4:3, 4:6, 4:10` consistently use `Daughter my-people`, mirroring construct apposition (`בַּת־עַמִּי`) and matching the `3:48` and `4:10` notes. Left untouched.
- **Vaticanus letter headings:** Verified directly against `data/ot/LAM/ch_03.json` and `ch_04.json` — `3:45` places `Ἄιν.` mid-verse, `3:49` prints `Φή.`, `4:16` prints `Ἄιν.`, `4:17` prints `Φή.`. All notes match Swete `LXX-B` verbatim.
- **Hapax / rare lemma claims:** Verified directly against `sources/morphhb/wlc/*.xml` — all 13 cited hapax forms (`H6582, H3728, H5501, H2014, H4044, H8381, H6705, H7815, H6821, H7362, H6836, H2911, H4485`) occur in exactly `1` verse; `H7309` (`Lam 3:56`, `Exod 8:11`) and `H596` (`Lam 3:39`, `Num 11:1`) occur in exactly `2` verses.

---

## Hard-Lock Verification Matrix (`LAM 3–5`)

| Check | Result | Status |
|---|---|---|
| `is_poetry: true` | `110 / 110` (`100%`) | PASS |
| Line-break (`\n`) parity (`OAV`/`OLV`/`ODV`) | `110 / 110` exact match | PASS |
| `word_ratio` `[0.85, 4.20]` (incl. 4-token `3:6, 3:13, 3:15, 3:23`) | `0` out-of-range | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `18 / 18` (`3:12, 4:3, 5:3`), `0` `LORD` | PASS |
| `H136` (`Lord`) | `4 / 4` (`3:31, 3:36, 3:37, 3:58`) | PASS |
| Masoretic *Ketiv/Qere* notes (both Hebrew forms present) | `14 / 14` vv (`16 / 16` pairs) | PASS |
| Genuine `LXX-B` blank slots noted | `4 / 4` (`3:22, 3:23, 3:24, 3:29`) | PASS |
| `[EV ...]` tags verified vs. `VerseMap.xml` | `20` note blocks (`24` ref pairs), `100%` exact | PASS |
| Straight ASCII quotes / unbalanced curly quotes | `0` across all tiers, notes, pericopes | PASS |
| `behold` / `shall` / contractions / `[...]` in `OLV`/`ODV` | `0` | PASS |
| Doubled words / stray `*` or `_` / `leprosy` terms / meta-language | `0` | PASS |
| `export_bible.audit_ot_chapter("LAM", ch, src, tr)` (`3, 4, 5`) | `([], [])`, `([], [])`, `([], [])` | PASS |

---

## Whole-Book Verification Output (`verify_major_prophets.py LAM`)

```text
=== LAM VERIFICATION ===
Chapters: 5 | Verses: 154 | auditor_model: 5/5
Divine Name tokens: H3068=32, H3069=0, H3050=0 | OAV YHWH=32, OLV Yahweh=32, ODV Yahweh=32
Poetry: 154 | Sheol: 0/0 | K/Q noted: 20/20 (22 pairs)
Status: PERFECT (0 errors, 0 warnings)
```
