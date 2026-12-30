# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) 1–5

- **Scope:** `ISA 1–5` (`5` chapters, `115` verses, `1,336` WLC/OSHB tokens)
- **Auditor:** Pass 2A Fidelity Auditor (`auditor_model` intentionally left `""` for Pass 3)
- **Governance:** `CHARTER.md` v2.0, `data/ot/glossary_major_prophets.json`, `data/ot/ISA/brief_ISA.md`
- **Sources Verified Against:** WLC/OSHB (`data/ot/ISA/ch_01..05.json` + whole-OT corpus `data/ot/`), Swete `LXX-B` (`lxx_text`), BDB, `1QIsaᵃ` (via `qumran-digital.org` & published DJD XXXII witness records)

---

## 1. Hard-Lock & Hygiene Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("ISA", ch, src, tr)` (`ch 1–5`) | **`([], [])` on all `5/5` chapters** |
| `verify_major_prophets` (`ISA 1–5` scoped) | **`0` non-auditor errors, `0` warnings** (`5/5` intentional `auditor_model == ""`) |
| Prose vs. poetry | `2` prose vv (`1:1`, `2:1`, `0` `\n`) + `113` poetic vv (exact `\n` parity across `OAV`/`OLV`/`ODV`) |
| Word ratio (`[0.85, 4.20]`) | **PASS** on all `115` vv × `3` tiers |
| Divine Name (`H3068` / `H3069`) | `H3068=33`, `H3069=1` (`3:15`) → **`OAV YHWH=34`, `OLV Yahweh=34`, `ODV Yahweh=34`**, `0` all-caps `LORD` |
| Compound `אֲדֹנָי יְהוִה` (`3:15`) | **PASS** (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) |
| `ISA 5:14` (`H7585`) | **PASS** (`Sheol` across all `3` tiers; `0` *hell*/*grave*) |
| *Ketiv/Qere* (`3/3`: `3:15, 3:16, 5:29`) | **PASS** (all primary tiers follow *Qere*; all `3` notes cite both `Ketiv` and `Qere`) |
| `ISA 2:22` Swete `LXX-B` blank | **PASS** (`has_lxx_text: false`; note accurately documents absence in Swete/B and presence in MT + `1QIsaᵃ`) |
| `ISA 5:1–7` *Song of the Vineyard* | **PASS** (`מִשְׁפָּט`/`מִשְׂפָּח` and `צְדָקָה`/`צְעָקָה` wordplay preserved and explained in `5:7`) |
| Quotes & typography | `0` ASCII quotes, `100%` balanced chapter-level curly quotes, `0` stray `*`/`_`, `0` doubled words |
| `OLV`/`ODV` register & meta-language | `0` `behold`, `0` `shall`, `0` contractions, `0` `[...]`, `0` internal meta-language (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`) |

---

## 2. Programmatic Cross-Checks (WLC Corpus & Swete `LXX-B`)

- **Compound Counts:** `קְדוֹשׁ יִשְׂרָאֵל` (`H6918+H3478`) = **`25×` `ISA` / `32×` OT** (verified); `יְהוָה צְבָאוֹת` (`H3068+H6635`) = **`54×` `ISA`** (verified); `אֲדֹנָי יְהוִה` (`H136+H3069`) = **`25×` `ISA`** (verified); `H7585` in `ISA` = **`10×`** (`5:14, 7:11, 14:9, 14:11, 14:15, 28:15, 28:18, 38:10, 38:18, 57:9`, verified); Outstretched-hand refrain = **`5×`** (`5:25, 9:11, 9:16, 9:20, 10:4`, verified).
- **Hapax / Rare Lemmas (`3:18–23` = exactly `21` items):** All `19` true hapax claims (`H4107, H8021, H5213, H7914, H1971, H8265, H2952, H5913, H7636, H8285, H7479, H4595, H5364, H6614, H5823, H4939, H6704, H5478, H6183`, plus `H3587` `כִּי` in `3:24`) and rare-word parallel refs (`H2960, H2634, H5366, H4384, H6596, H7720, H5188, H4254, H4304, H2754, H7289`) verified exact in WLC. Two exceptions corrected below (`1:6` `H4974`, `3:17` `H5596`).
- **Swete Greek Quotes:** Every Greek citation in `exegetical_note` matches `data/ot/ISA/ch_01..05.json` verbatim. Three harmless lexical-citation flags confirmed benign:
  - `2:1`: mid-sentence `ὁ λόγος` vs. sentence-initial `Ὁ λόγος` in Swete.
  - `3:23`: `διαφανῆ Λακωνικά` explicitly attributed `in v. 22`, where it appears verbatim in Swete `3:22`.
  - `5:30`: standalone acute `σκότος σκληρόν` vs. contextual grave `σκότος σκληρὸν` (before `ἐν`) in Swete.
- **`1QIsaᵃ` Audit:** `2:20` (`לחפרפרים`), `2:22` (present in `1QIsaᵃ`), and `3:24` (`בשת`) verified accurate. Three inaccurate `1QIsaᵃ` claims corrected below (`1:29`, `5:9`, `5:29`).

---

## 3. Itemized Surgical Edits Applied (`7` Edits in `3` Files)

| # | Ref | Field | Issue | Fix Applied |
|---:|---|---|---|---|
| 1 | `ISA 1:6` | `exegetical_note` | `H4974` (`מְתֹם`) occurs `4×` in WLC (`ISA 1:6`, `JDG 20:48`, `PSA 38:4, 8`), not “elsewhere only in Ps 38:4, 8.” | Added parenthetical note on `Judg 20:48` (`עִיר־מְתֹם` ‘whole city’, often emended to `מְתִים` ‘men’). |
| 2 | `ISA 1:29` | `exegetical_note` | False `1QIsaᵃ` claim: `1QIsaᵃ` reads `כיא יבושו מאלים אשר חמדתם ותחפורו מהגנות אשר בחרתם`, preserving MT’s `3mp→2mp` shift (only LXX levels all four verbs to `3pl`). | Corrected to state `1QIsaᵃ` preserves the person shift while LXX levels to third-person plural. |
| 3 | `ISA 3:17` | `exegetical_note` | Imprecise `hapax` label: OSHB `H5596` occurs `6×` (`סָפַח` ‘attach, join’, incl. Piel in `Hab 2:15`); only root `שָׂפַח` (‘afflict with scabs’) is a hapax. | Clarified as hapax root `שָׂפַח` grouped under `H5596` alongside `סָפַח`. |
| 4 | `ISA 5:9` | `exegetical_note` | False `1QIsaᵃ` claim: `1QIsaᵃ` (Col. IV, line 24) omits `נגלה`, agreeing with MT; `וְנִגְלָה` appears in `Isa 22:14`. | Corrected to compare `Isa 22:14` and note that `1QIsaᵃ` agrees with MT in omitting the verb. |
| 5 | `ISA 5:10` | `dynamic` | Metrological inaccuracy: a *homer* (`חֹמֶר`) ≈ `220 L` (~`6` US bushels), not `10` bushels. | Changed `ten bushels … a single bushel` → `ten sacks … a single sack`, preserving the `10:1` ratio idiomatically without misstating the *homer*’s size. |
| 6 | `ISA 5:26` | `literary` | Number discrepancy vs. WLC: `לַגּוֹיִם` (`HRd/Ncmpa`) is plural, whereas `OLV` smoothed to singular `a nation`. | Changed `for a nation far away` → `for nations far away`, restoring plural fidelity ahead of collective singular `for it` (`לוֹ`). |
| 7 | `ISA 5:29` | `exegetical_note` | False `1QIsaᵃ` claim: `1QIsaᵃ` reads `ישאג` (without *waw*, agreeing with MT *Qere*, shifting `ו` to `וככפירים`), not `וישאג`. | Corrected to state `1QIsaᵃ` agrees with the *Qere* in reading `ישאג` without *waw*. |

---

## 4. Final Status

- **Files Edited:** `translations/ot/ISA/ch_01.json` (`2` edits), `ch_03.json` (`1` edit), `ch_05.json` (`4` edits).
- **Files Unchanged:** `translations/ot/ISA/ch_02.json`, `ch_04.json` (clean as drafted).
- **`auditor_model`:** Remains `""` on all `5` chapters for Pass 3.
- **Verdict:** **PASS 2A COMPLETE — Ready for Pass 3.**
