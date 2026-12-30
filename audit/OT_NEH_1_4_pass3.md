# Pass 3 Audit Report — Nehemiah (`NEH`) Chapters 1–4 (`B1`)

- **Scope:** `NEH` `ch 1–4` (`86` verses, `1,378` WLC tokens)
- **Files Audited & Stamped:**
  - `translations/ot/NEH/ch_01.json` (`11` vv, `202` tokens)
  - `translations/ot/NEH/ch_02.json` (`20` vv, `371` tokens)
  - `translations/ot/NEH/ch_03.json` (`38` vv, `555` tokens)
  - `translations/ot/NEH/ch_04.json` (`17` vv, `250` tokens)
- **Applied `auditor_model` Stamp:**
  `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Final `export_bible.audit_ot_chapter` Status:** `([], [])` on all `4` chapters (`NEH 1, 2, 3, 4`).

---

## Stage 1 — Blind Back-Translation Summary (`OLV` & `ODV` Only)

All `86` verses (`analytical`, `literary`, `dynamic` strings only; zero source Hebrew, Swete LXX, or `exegetical_note` access) were extracted and back-translated blind:

1. **Nehemiah’s Prayer (`1:5–11`):**
   - Clean covenant invocation (*Yahweh, God of heaven, great and awesome*, keeping covenant and steadfast/unfailing love), confession of corporate and paternal sin, Deuteronomic citation (`1:8–9`), Exodus redemption anchor (`1:10`), and closing petition addressing *Lord* (`1:11`, distinct from `1:5` *Yahweh*).
   - **Flagged for Stage 2:** `1:6` `ODV` omitted *today* (`הַיּוֹם`); `1:11` `ODV` added *mission* (dynamic clarification).
2. **Court & Rally Speeches (`ch 2`):**
   - Sharp courtroom etiquette and terror (`2:1–3`), silent arrow-prayer (`2:4`), diplomatic petition mentioning ancestral tombs (`2:5`), queen consort & appointed leave (`2:6`), royal dispatches & timber (`2:7–8`), night reconnaissance (`2:12–15`), rally speech (`2:17–18`), and legal rebuttal barring Sanballat, Tobiah, and Geshem (`2:19–20`).
   - **Flagged for Stage 2:** `2:15` `ODV` explicitized *the wadi* as *Kidron Valley* (verified accurate against `הַנַּחַל` and note).
3. **Wall-Builder Inventory (`3:1–32`):**
   - Continuous counterclockwise circuit from Sheep Gate back to Sheep Gate; Tekoite nobles refusing labor (`3:5`), daughters of Shallum (`3:12`), Baruch’s burning zeal (`3:20`), guilds and home-frontage assignments (`3:8, 10, 23, 28–32`).
   - **Flagged for Stage 2:** Antecedent number consistency for `OLV` `אַחֲרָיו`/`עַל־יָדוֹ` after plural groups (`3:2, 23, 29` switched to *them*, whereas `3:27` retained *After him* after `3:26` *temple servants*).
4. **Mockery & Imprecation (`3:33–38`):**
   - Escalating rage and five rapid rhetorical sneers (`3:34`), Tobiah’s fox hyperbole (`3:35`), stark imprecatory prayer (`3:36–37`), and wall joined to half its height (`3:38`).
5. **`4:4` (EV `4:10`) Work-Dirge (`is_poetry: true`, `[4, 4, 4]`):**
   - All three tiers preserve a tight 4-line cadence (brief prose introduction on Line 1 + three-line lament: stumbling strength / vast rubble / inability to build the wall).
6. **Armed Builders (`ch 4`):**
   - Coalition threat and circling prayer/watch (`4:1–3`), ambush plot & tenfold warning (`4:5–6`), exposed-place clan deployment (`4:7`), rallying charge remembering the *Lord* (`4:8`), half-and-half armed construction (`4:10–12`), shofar rally protocol (`4:13–14`), dawn-to-stars endurance & overnight lodging (`4:15–16`), and unremoved garments / weapon at the water (`4:17`).

---

## Stage 2 — Source Comparison, Locks & Hygiene Verification

| Gate | Expected (`brief_NEH.md` / Charter v2.0) | Verified Result | Status |
|---|---|---|---|
| `H3068` (`YHWH` / `Yahweh`) | `1 (1:5) / 0 / 0 / 0`; `0` `LORD` in tiers | `1 (1:5) / 0 / 0 / 0`; `OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` `LORD` in translation tiers | PASS |
| `H430` (*God*) | `2 / 5 / 1 / 3` | `2 (vv. 4, 5) / 5 (vv. 4, 8, 12, 18, 20) / 1 (v. 36) / 3 (vv. 3, 9, 14)` | PASS |
| `H136` (*Lord*) | `1:11, 4:8` | `1:11` (`Lord`), `4:8` (`Lord`) | PASS |
| Locked Poetry | `4:4` `is_poetry: true`, `[4, 4, 4]`; other `85` vv `false`, `0` `\n` | `4:4` `is_poetry: true`, lines `[4, 4, 4]`; all other `85` vv `false`, `0` `\n` | PASS |
| `9/9` *Ketiv/Qere* | `1:1, 9; 2:13; 3:15, 20, 30, 31; 4:7, 9` follow *Qere*, both cited | `9/9` follow *Qere* (incl. `2:13` word-split `הֵם פְּרוּצִים`), both `Ketiv` and `Qere` cited in notes | PASS |
| `1:6, 1:7` false `Sp2fs` | Masculine `2ms` addressing God | Both translated `you`/`your` and explicitly noted as pausal `2ms` | PASS |
| Key lexical locks | `1:1` *Susa the citadel*; `1:11` *cupbearer*; `2:6` *queen consort*; `2:8` *fortress of the temple*; `2:13` *Dragon Spring*; `3:5, 10` `ODV` *Next to them*; `3:36` `OLV` `!`; `4:10` `OAV` no `both` | All verified exact (`2:8` *fortress which belongs to / belonging to / beside the temple*) | PASS |
| Swete `LXX-B` notes | `3:7` blank; `ch 3–4` 6-verse shift (`3:33–38` = `4:1–6`, `4:1–17` = `4:7–23`, `3:36` split, `3:37b–38` omitted) | Fully and accurately documented across `3:1, 3:7, 3:33–38, 4:1–17` | PASS |
| Qumran / DSS bounds | `0` authentic fragments; `0` forgery citations | `0` Qumran/DSS citations (`1:1` explicitly notes none extant) | PASS |
| Ch. 3 internal note counts | `3:2` note `15× עַל־יָד`; `3:4` note `34×` Hiphil + `1×` Piel (`3:19`) | Programmatically verified exact (`15×`, `34×` Hiphil + `HC/Vpw3ms` Piel at `3:19`) | PASS |
| Public note & text hygiene | `0` internal filenames, XML/OSHB tags, meta-language (`OAV`/`OLV`/`ODV`, `WLC`, `locked`, `Overrides`, `primary tiers`), ASCII quotes, stray `*`/`_`, `behold`, `shall`/contractions/single `[...]` in `OLV`/`ODV`, doubled words | Clean across all `86` vv and all pericopes; curly quotes `100%` balanced (all single-quote raw diffs verified as plural possessives) | PASS |

*(Note: `1:5` `exegetical_note` contains the factual apparatus reference `small-caps ‘LORD’` while explaining why the edition renders `YHWH`/`Yahweh` instead — no violation of the Charter prohibition against `LORD` in translation tiers. `1:11` `ODV` “mission” and `2:15` `ODV` “Kidron Valley” were retained as faithful dynamic explicitizations.)*

---

## Surgical Edits Applied (`2` Fixes)

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `1:6` | `ODV` | `offer before you day and night for your servants` | `offer before you today, day and night, for your servants` | Restores omitted Hebrew `הַיּוֹם` (*today*) alongside `יוֹמָם וָלַיְלָה` (*day and night*) for parity with `OAV`/`OLV`. |
| `3:27` | `OLV` | `After him the Tekoites repaired a second stretch,` | `After them the Tekoites repaired a second stretch,` | Resolves referent ambiguity following `3:26` `OLV` (*and the temple servants dwelling on the Ophel repaired*), matching `OLV` precedent in `3:23` and `3:29` and `ODV` in `3:27`. `OAV` retains literal `After him` (`אַחֲרָיו`). |

---

## Final Verification Output

```text
NEH 1: audit=([], []), vv=11, stamp_ok=True, non-poetry_ok=True
NEH 2: audit=([], []), vv=20, stamp_ok=True, non-poetry_ok=True
NEH 3: audit=([], []), vv=38, stamp_ok=True, non-poetry_ok=True
  NEH 4:4 poetry=True, lines=[4, 4, 4]
NEH 4: audit=([], []), vv=17, stamp_ok=True, non-poetry_ok=True
```
