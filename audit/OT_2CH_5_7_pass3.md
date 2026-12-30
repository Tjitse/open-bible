# Pass 3 Audit Report — 2 Chronicles (`2CH`) Chapters 5–7 (Batch B2)

- **Target Files:**
  - `translations/ot/2CH/ch_05.json` (`14` vv, `246` WLC tokens)
  - `translations/ot/2CH/ch_06.json` (`42` vv, `741` WLC tokens)
  - `translations/ot/2CH/ch_07.json` (`22` vv, `395` WLC tokens)
- **Totals:** `78` verses, `1,382` WLC tokens (`0` missing Swete `LXX-B` verses)
- **Stamp Applied (`auditor_model` on all 3 chapters):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Automated Gate (`export_bible.audit_ot_chapter`):**
  - `2CH 5`: `([], [])`
  - `2CH 6`: `([], [])`
  - `2CH 7`: `([], [])`

---

## Stage 1 — Blind Back-Translation Summary (No Source Read)

All `78` verses (`analytical`, `literary`, `dynamic`) were extracted blindly via Python before loading `data/ot/2CH/ch_05..07.json`, `brief_2CH.md`, or `exegetical_note` fields.

| Passage | Blind Back-Translation Check (`OLV` / `ODV`) | Stage 1 Observation |
|---|---|---|
| **Inline refrains (`5:13; 7:3, 6`)** | `kî ṭôb kî ləʿôlām ḥasdô` (`5:13; 7:3`), `kî ləʿôlām ḥasdô` (`7:6`) | Flagged `ODV` verb mismatch: `5:13` read *lasts forever* vs. `7:3, 6` *endures forever*. Also noted `ODV` *unfailing love* (`5:13; 6:14; 7:3, 6`) vs. *steadfast love* (`6:42`). |
| **Poetic quotes (`6:1–2`)** | `ʾāz ʾāmar šəlōmōh / YHWH ʾāmar liškōn bāʿărāpel` · `waʾănî bānîtî bêt zəbûl lāk / ûmākôn ləšibtəkā ʿôlāmîm` | Exact `[2, 2]` lines across all 3 tiers; masculine singular addressee (`for you` / `your`). |
| **Poetic quotes (`6:41–42`)** | `wəʿattāh qûmāh YHWH ʾĕlōhîm lənûḥekā / ʾattāh waʾărôn ʿuzzekā / kōhăneykā YHWH ʾĕlōhîm yilbəšû təšûʿāh / waḥăsîdeykā yiśməḥû baṭṭôb` · `YHWH ʾĕlōhîm ʾal-tāšēb pənê məšîḥekā / zokrāh ləḥasdê dāwîd ʿabdekā` | Exact `[4, 2]` lines across all 3 tiers; flagged `6:42` objective-genitive rendering (*shown/pledged to David*) vs. `OAV` (*[acts] of David*) for Stage 2 check. |
| **Solomon’s prayer (`6:3–40`)** | Blessing (`6:3–11`), invocation (`6:12–21`), and all 7 petitions (`6:22–23, 24–25, 26–27, 28–31, 32–33, 34–35, 36–39`), plus closing (`6:40`) | Flagged `6:27` `ODV` *listen **from** heaven* vs. `OAV`/`OLV` *in heaven*; `6:30` `OLV` awkward relative *whose heart you know* after *all his ways*; `6:32` preserved sg→pl→sg foreigner shift; `5:9` `OLV`/`ODV` *they are there* vs. `OAV` *it has been there*. |
| **Yahweh’s night response (`7:12–22`)** | Night appearance (`7:12`), drought/locust/pestilence protasis (`7:13`), `7:14` fourfold repentance (*humble themselves, pray, seek my face, turn back from their evil/wicked ways*) + threefold promise (*hear from heaven, forgive their sin, heal their land*), temple pledge (`7:15–16`), dynasty condition (`7:17–18`), warning & exile (`7:19–22`) | Flagged `7:14` `OAV` *then I will hear* (missing emphatic `waʾănî` marker vs. `OLV` *then I myself will hear*); `7:19–20` preserved 2pl→3pl shift; `7:21` `ODV` contextualized temporal angle (*is now so imposing*). |

*(Also flagged `7:6` `OLV` *instruments for music to Yahweh* for construct-chain verification in Stage 2.)*

---

## Stage 2 — Source Comparison & Lock Verification

| Gate / Lock | Expected | Verified Result |
|---|---|---|
| `H3068` parity (all 3 tiers) | `8 / 16 / 16` (`40` total); `YHWH` (`OAV`), `Yahweh` (`OLV`/`ODV`), `0` `LORD` | **PASS** — `78/78` vv × `3` tiers exact match; `0` `LORD` |
| `H430` parity (all 3 tiers) | `2 / 13 / 4` (`19` total) | **PASS** — `78/78` vv × `3` tiers exact match |
| `H136` | `0` | **PASS** — `0` |
| Locked poetry | `[2, 2, 4, 2] = 10` lines across all 3 tiers (`6:1, 2, 41, 42`); `74` prose vv `0` `\n` | **PASS** — `6:1 [2,2,2]`, `6:2 [2,2,2]`, `6:41 [4,4,4]`, `6:42 [2,2,2]`; `74` prose vv `is_poetry: false`, `0` `\n` |
| Masoretic *Ketiv/Qere* | `3/3` (`5:12, 5:13, 7:6`) follow *Qere*; both cited in `exegetical_note` | **PASS** — `3/3` follow *Qere* and explicitly cite *Ketiv* + *Qere* |
| False `Sp2fs` pausal suffixes | `5/5` (`6:2, 24, 26, 36, 39`) masculine singular | **PASS** — all `5/5` rendered masculine singular and explained in notes |
| Genuine `HTa` (`6:18`) | `אַף כִּי` (`H637`) *how much less* | **PASS** — accurately rendered & noted |
| Lexical locks | `5:12` *harps*; `5:13; 6:14, 42; 7:3, 6` *steadfast love*; `6:31` *living*; `7:14` 4-fold repentance + 3-fold promise | **PASS** — `5:12` *harps*; `5/5` `H2617` *steadfast-love/steadfast love* in `OAV`/`OLV` (glossary-approved *unfailing love* in `ODV` at `5:13; 6:14; 7:3, 6` and *steadfast love* at `6:42`); `6:31` *living* (`OAV`) / *live* (`OLV`/`ODV`); `7:14` 4+3 exact |
| Qumran / DSS citations | `0` (`4Q118` covers `28:27–29:3` only) | **PASS** — `0` Qumran/DSS mentions |
| Public note & tier hygiene | `0` internal filenames, XML/OSHB tags, meta-language, ASCII quotes, stray `*`/`_`, `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, doubled words; `100%` balanced curly quotes | **PASS** — `0` violations across all `78` vv × `3` tiers + notes |

---

## Itemized Surgical Edits Applied (`5` Textual/Style Fixes + `3` Stamps)

| # | Ref | Tier | Before | After | Source-Verified Rationale |
|---:|---|---|---|---|---|
| 1 | `2CH 5:13` | `ODV` | `his unfailing love lasts forever` | `his unfailing love endures forever` | Harmonizes the identical inline refrain `כִּי טוֹב כִּי לְעוֹלָם חַסְדּוֹ` across `ODV` `5:13; 7:3; 7:6`. |
| 2 | `2CH 6:27` | `ODV` | `then listen from heaven` | `then listen in heaven` | Preserves MT adverbial accusative `הַשָּׁמַיִם` (no `מִן`, uniquely distinct from vv. 21, 23, 25, 30, 33, 35, 39), aligning `ODV` with `OAV` (`[in] the heavens`), `OLV` (`in heaven`), and the verse note. |
| 3 | `2CH 6:30` | `OLV` | `according to all his ways, whose heart you know` | `according to all his ways, since you know his heart` | Removes dangling relative pronoun after `all his ways` and faithfully renders causal `אֲשֶׁר` with resumptive suffix (`אֲשֶׁר תֵּדַע אֶת־לְבָבוֹ`), matching `OAV`, `ODV`, and the verse note. |
| 4 | `2CH 7:6` | `OLV` | `with the instruments for music to Yahweh` | `with the instruments of song of Yahweh` | Faithfully mirrors the construct chain `בִּכְלֵי־שִׁיר יְהוָה` (no dative `לְ`), removes the awkward `for … to` clash, and echoes `5:13` `OLV` (`instruments of song`). |
| 5 | `2CH 7:14` | `OAV` | `then I will hear from the heavens,` | `then I—I will hear from the heavens,` | Preserves the emphatic independent pronoun `וַאֲנִי`, matching `OAV`’s established marker pattern (`6:2` `And I—I have-built`) and complementing `OLV`’s `then I myself will hear`. |

*(Notes reviewed with **no edit required**: `5:9` `OLV`/`ODV` plural `they` clearly references the carrying poles and aligns with `1 Kgs 8:8`/Swete `LXX-B`, while `OAV` retains MT singular `it` and the note explains both; `6:42` `OAV` preserves literal `[acts] of David` while `OLV`/`ODV` render the primary objective-genitive sense `shown/pledged to David`, all documented in `6:42`’s note; `7:21` `ODV` naturally preserves Solomon-era temporal perspective while `OAV`/`OLV` keep retrospective `was exalted`.)*

---

## Final Status

- **All 3 chapters (`2CH 5, 6, 7`) PASS Pass 3 (Blind Back-Translation + Source Verification + Hygiene + Stamp).**
- **Post-edit verification:** `export_bible.audit_ot_chapter` returns `([], [])` on all 3 chapters; exact poetic lines `[2, 2, 4, 2] = 10` (`74` prose vv `0` `\n`); `H3068` `8/16/16`, `H430` `2/13/4`, `H136` `0`; exact `auditor_model` stamped on all 3 JSON files.
