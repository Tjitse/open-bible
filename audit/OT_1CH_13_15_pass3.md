# Pass 3 Audit Report — 1 Chronicles (`1CH`) Chapters 13–15 (`B5`)

> **Protocol:** Two-Stage Blind Back-Translation Audit & Stamp (strictly adhering to `CHARTER.md` v2.0 and `brief_1CH.md` `B5`).
> **Scope:** `1CH 13–15` (`60` prose verses, `771` WLC tokens; `ch_13.json` `14` vv / `212` tok, `ch_14.json` `17` vv / `194` tok, `ch_15.json` `29` vv / `365` tok).
> **Final Gate:** `export_bible.audit_ot_chapter` returns **`([], [])`** on all 3 chapters.
> **Auditor Stamp:** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`

---

## 1. Stage 1 — Blind Back-Translation Findings (Completed Prior to Source Inspection)

Extracted **only** `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`) English strings across all `60` verses before reading `data/ot/1CH/ch_13..15.json`, `brief_1CH.md`, or `exegetical_note`.

- **Blind divine-name & God counts:**
  - `1CH 13`: `5` `YHWH`/`Yahweh` (`vv. 2, 6, 10, 11, 14`), `10` `God`, `0` `LORD`.
  - `1CH 14`: `3` `YHWH`/`Yahweh` (`vv. 2, 10, 17`), `7` `God`/`gods` (`6` singular + `1` plural *gods* in `14:12`), `0` `LORD`.
  - `1CH 15`: `11` `YHWH`/`Yahweh` (`vv. 2 [2×], 3, 12, 13, 14, 15, 25, 26, 28, 29`), `8` `God`, `0` `LORD`.
- **Blind items flagged for Stage 2 source verification:**
  1. `13:2` `OLV` `"let us send abroad"` — potential KJV/ESV phrasing echo for `נִפְרְצָה נִשְׁלְחָה`.
  2. `13:6` — terse closing relative clause `"which is called [by the] Name"` vs `ODV` `"the ark called by his name"`.
  3. `13:10–11` — verify `אַף` = *anger* (`13:10`) and `וַיִּחַר לְדָוִיד` (`13:11`, `ODV` *deeply upset*).
  4. `13:8; 15:16, 20, 28` — verify musical instrument terminology (`harps` vs `lyres`, `Alamoth`, `Sheminith`, `shofar`/`trumpets`).
  5. `15:13` — verify contracted word-division crux (`לְמַבָּרִאשׁוֹנָה`).
  6. `15:16` `OLV` `"to raise sounds of joy"` — plural *sounds* vs `OAV`/`ODV` singular *sound*.
  7. `15:18, 20–21, 24` — verify `Ben`, `Jaaziel`/`Aziel`, `Azaziah`, `Obed-edom`, `Jehiah`, and gatekeeper pairings.
  8. `15:22, 27` — verify `מַשָּׂא` (*music [lifting]*) and linen vocabulary (`בּוּץ` vs `בָּד`).
  9. `15:29` — verify Michal, *dancing and celebrating*, *despised him in her heart*.

---

## 2. Stage 2 — Quantitative, Text-Critical & Lock Verification

| Check | Requirement | `ch_13` | `ch_14` | `ch_15` | Status |
|---|---|---:|---:|---:|:---:|
| Verse count | `14 / 17 / 29` (`60` total) | `14` | `17` | `29` | PASS |
| WLC tokens | `212 / 194 / 365` (`771` total) | `212` | `194` | `365` | PASS |
| `H3068` (`YHWH`/`Yahweh`) | `5 / 3 / 11` (`0` `LORD`) | `5/5/5` (`0`) | `3/3/3` (`0`) | `11/11/11` (`0`) | PASS |
| `H430` (`God`/`gods`) | `10 / 7 / 8` | `10/10/10` | `7/7/7` | `8/8/8` | PASS |
| `H136` (`Lord`) | `0 / 0 / 0` | `0` | `0` | `0` | PASS |
| `is_poetry` / `\n` | `60/60` strictly `false`, `0` `\n` | `14/14`, `0` | `17/17`, `0` | `29/29`, `0` | PASS |
| Masoretic *Ketiv/Qere* | `3/3` follow *Qere*, cite both | `0/0` | `2/2` (`14:1, 14:10`) | `1/1` (`15:24`) | PASS |
| Swete `LXX-B` alignment | `14 / 17 / 29` aligned | `14/14` | `17/17` | `29/29` | PASS |
| Qumran / DSS citations | **`0`** (`1CH` unattested at Qumran) | `0` | `0` | `0` | PASS |
| Short-verse word ratios | `[0.85, 4.20]` | — | `14:5–7`: `1.00–2.00` | `15:23`: `2.25–2.50` | PASS |
| Quote balance (`“”` / `‘’`) | 100% balanced; `0` ASCII quotes | `(2/2)` | `(4/4)` | `(2/2)` | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` on all 3 | `([], [])` | `([], [])` | `([], [])` | PASS |

### Specific `B5` & Gloss-Trap Locks Verified
- **`13:7` vs `15:2, 15` (Ark-transport verbs):** `13:7` `OLV`/`ODV` *placed* (`OAV` *mounted*, `רָכַב`) contrasting `15:2, 15` *carried*/*carry* across all three tiers (`נָשָׂא`).
- **`13:10` (`אַף` false `HTa` mis-tag):** All three tiers render noun *anger* (`H639`, *"the anger of Yahweh burned against Uzza"*); `exegetical_note` explicitly distinguishes noun `אַף` from the affirmative particle.
- **`13:8; 15:16, 20, 28` (`נְבָלִים` *skin-bottle* trap):** All occurrences render *harps* (`נֵבֶל II`, `H5035`), paired with `כִּנֹּרוֹת` (*lyres*).
- **`13:3; 15:13` (`דָּרַשׁ`):** Locked *seek/inquire* (`13:3` `OLV` *inquire of*, `OAV`/`ODV` *seek*; `15:13` *seek* across all three tiers).
- **`15:13` (WLC word-division note):** Explicitly documents `לְמַבָּרִאשׁוֹנָה` divided into `לְמַ + בָּרִאשׁוֹנָה`, with Swete parallel (`ὅτι οὐκ ἐν τῷ πρότερον ὑμᾶς εἶναι`).
- **`14:12` (`אֱלֹהֵיהֶם`):** All three tiers render plural *their gods*; `exegetical_note` highlights compliance with Deut 7:5, 25 vs `2 Sam 5:21`.
- **`14:1, 14:10, 15:24` (*Ketiv/Qere*):**
  - `14:1`: `Ketiv` `חירם` (*Hiram*) / `Qere` `חוּרָם` (*Huram*) — all tiers follow *Qere* (*Huram*); both cited in note.
  - `14:10`: `Ketiv` `פלשתיים` (*Philistiyyim*) / `Qere` `פְּלִשְׁתִּים` (*Philistines*) — all tiers follow *Qere* (*Philistines*); both cited in note.
  - `15:24`: `Ketiv` `מחצצרים` / `Qere` `מַחְצְרִים` — all tiers follow *Qere* (*sounding*/*blow*); both cited in note.
- **`15:29` (Michal):** All three tiers accurately render Michal, daughter of Saul, looking out the window, seeing King David dancing and celebrating, and despising him in her heart.
- **Public-note hygiene:** Zero internal filenames, zero raw XML/OSHB tags, zero `"locked"` / `"primary tiers"` / `"Overrides"` meta-language, zero stray `*`/`_`, zero `behold`, zero `shall`/contractions/single `[...]` in `OLV`/`ODV`, zero doubled words, zero ASCII quotes.

---

## 3. Itemized Surgical Edits Applied (`3` Edits Across `2` Chapters + `3` Stamps)

| Ref | Field | Before | After | Reason |
|---|---|---|---|---|
| `1CH 13:2` | `literary` | `let us send abroad` | `let us send out far and wide` | Clean-room originality (eliminates faint KJV/ESV `"send abroad"` echo) and fuller rendering of `נִפְרְצָה נִשְׁלְחָה`. |
| `1CH 15:16` | `literary` | `to raise sounds of joy.` | `to raise a sound of joy.` | Grammatical fidelity to singular Hebrew `בְּקוֹל` (*with a voice/sound*); matches `OAV` and `ODV`. |
| `1CH 15:17` | `exegetical_note` | `Kohathite Heman son of Joel (grandson of Samuel, H1968)` | `Kohathite Heman (H1968), son of Joel and grandson of Samuel,` | Fixes ambiguous Strong’s placement so `H1968` unambiguously tags *Heman* (not *Samuel*). |
| `ch_13–15` | `auditor_model` | `""` | `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)` | Final Pass 3 stamp on all 3 chapter JSON files. |

*(No edits required in `1CH 14` verse text or notes beyond the Pass 3 `auditor_model` stamp. Short-verse ratios: `14:5` `2.00 / 1.00 / 1.00`, `14:6` `2.00 / 1.00 / 1.00`, `14:7` `2.00 / 1.33 / 1.33`, `15:23` `2.25 / 2.50 / 2.50`.)*

---

## 4. Final Verification

Re-ran `export_bible.audit_ot_chapter` post-edit on all three chapters:
- `1CH 13`: `([], [])`, `stamp_ok=True`, `vv=14`
- `1CH 14`: `([], [])`, `stamp_ok=True`, `vv=17`
- `1CH 15`: `([], [])`, `stamp_ok=True`, `vv=29`

**Verdict: PASS 3 COMPLETE — `1CH 13–15` (`B5`) cleared and stamped.**
