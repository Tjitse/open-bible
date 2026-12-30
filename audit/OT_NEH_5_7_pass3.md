# Pass 3 Audit Report — Nehemiah (`NEH`) 5–7 (Two-Stage Blind Back-Translation & Stamp)

- **Scope:** `NEH` chapters 5, 6, and 7 (`110` prose verses, `1,259` WLC tokens; Batch B2)
- **Target Files Audited & Stamped:**
  - `json/ot/NEH/ch_05.json` (`19` vv, `328` tokens)
  - `json/ot/NEH/ch_06.json` (`19` vv, `305` tokens)
  - `json/ot/NEH/ch_07.json` (`72` vv, `626` tokens)
- **Stamped `auditor_model`:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Translator (`translator_model`):** `"Gemini Neon (XHigh)"`
- **Baseline & Post-Edit `export_bible.audit_ot_chapter`:**
  - `NEH 5`: `([], [])` — **PASS**
  - `NEH 6`: `([], [])` — **PASS**
  - `NEH 7`: `([], [])` — **PASS**

---

## Stage 1 — Blind Back-Translation Summary (English Only, Pre-Source)

All `110` verses (`OAV`, `OLV`, `ODV`) were extracted without Hebrew, LXX, `exegetical_note`, or `brief_NEH.md` and read strictly blind across all three thematic units:

1. **Nehemiah 5 (Social Justice, Debt Remission & Gubernatorial Restraint):** People and wives protest famine/tribute debt and child bondage (`5:1–5`); Nehemiah confronts nobles/officials over exacting interest, convenes an assembly, recalls redemption of kin sold to nations, remits his own loans, demands immediate restitution of fields/vineyards/olive groves/houses/1% levy, seals the oath with priests and the garment-shaking curse (`5:6–13`); 12-year refusal of the governor’s food allowance (`20th–32nd` year of Artaxerxes) contrasted with former governors’ levies and daily hospitality for 150 men (`5:14–19`).
   - *Blind flags raised:* **`5:12` `OLV`** (`summoned the priests and placed them under oath` — referent ambiguity between priests vs. nobles/officials); **`5:5` `ODV`** (`being forced to yield` vs. active `subduing/forcing`); **`5:14` `OAV`** (implied subject `he`); **`5:18` `OAV`** (double verb `was prepared... were prepared`).
2. **Nehemiah 6 (Ono Plots, Open Letter, Shemaiah & 52-Day Wall Completion):** Four summons to the plain of Ono declined (`6:1–4`); fifth summons with open letter accusing Nehemiah of planning revolt with Gashmu’s rumor and royal prophets (`6:5–9`); Shemaiah’s confined-house snare into the temple (`6:10–14`); wall completed on 25 Elul in 52 days, enemies humbled (`6:15–16`); Tobiah’s oath-bound marriage network and letters (`6:17–19`).
   - *Blind flags raised:* **`6:9` `OLV`** (no vocative `O God`); **`6:14` `OAV`** (`deeds of his` vs. `OLV`/`ODV` `their`); **`6:16` `ODV`** (`with the help of our God` vs. `from/by our God`).
3. **Nehemiah 7 (Security Watch, Returnee Register, Tallies & Gifts):** Guards, Hanani & Hananiah over Jerusalem, midday gate opening, spacious under-built city (`7:1–4`); archival census of the first wave — 12 leaders, 31 lay clans/towns (`7:8–38`), 4 priestly houses (`7:39–42`), Levites, singers, gatekeepers, 32 temple-servant clans, 10 Solomon’s-servant clans (`7:43–60`), unverified lay & priestly claimants excluded until Urim & Thummim (`7:61–65`), totals (`42,360` + `7,337` servants + `245` singers; `435` camels, `6,720` donkeys — no horses/mules), three-part donations, resettlement approaching the seventh month (`7:66–72`).
   - *Blind flags raised:* **`7:2` `OLV`/`ODV`** (`Hananiah` resolved for singular `he`); **`7:2` `ODV`** (`more than most` vs. `more than many`); **`7:69` `OAV`** (`[some] of [the] portion of`).

---

## Stage 2 — Source Comparison, Locks & Apparatus Verification

Verified directly against `data/ot/NEH/ch_05..07.json`, `data/ot/NEH/brief_NEH.md`, `data/ot/glossary_historical.json`, `data/ot/EZR/ch_02.json`, and `sources/LXX-Swete-1930/`:

| Gate / Lock | Verified Result |
|---|---|
| `H3068` (`יְהֹוָה`) | **`1` (`5:13`) / `0` / `0`** — `OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` all-caps `LORD`. |
| `H430` (`אֱלֹהִים`) | **`4` (`5:9, 13, 15, 19`) / `4` (`6:10, 12, 14, 16`) / `2` (`7:2, 5`)** — `God` throughout. |
| `H136` (`אֲדֹנָי`) | **`0 / 0 / 0`** confirmed. |
| Prose / Poetry | **`110/110`** strictly `is_poetry: false`; **`0`** `\n` in any tier or note. |
| Masoretic *Ketiv/Qere* (`4/4`) | **`5:7`** (`נשאים`/`נֹשִׁים`), **`5:9`** (`ויאמר`/`וָאוֹמַר`), **`7:3`** (`ויאמר`/`וָאֹמַר`), **`7:52`** (`נפושסים`/`נְפִישְׁסִים`) — all 4 primary tiers follow *Qere*; all 4 `exegetical_note`s explicitly cite both *Ketiv* and *Qere*. |
| Required Phrase & Note Locks | **`5:13`** *fold-of-my-garment / fold of my garment / fold of my robe*; **`6:16`** `OLV` *in their own eyes*; **`7:2`** *fortress/citadel* (`H1002`); **`7:26–27`** genuine `LXX-B` blanks noted; **`7:68`** blank EV horses/mules note & **`7:68–72`** 1-verse shift notes (`Swete 17:69–73`, `18:1` verified against Swete CSV!) intact; **`7:48`** factual `EZR 2:45–46` note verified; **`7:65, 69`** *governor [Tirshatha]* in `OAV`, zero `[...]` in `OLV`/`ODV`. |
| Short Verses (`<= 4` tok) | **`7:25`** (`4` tok): `OAV` `7w` (`1.75`), `OLV` `5w` (`1.25`), `ODV` `5w` (`1.25`). **`7:56`** (`4` tok): `OAV` `8w` (`2.00`), `OLV` `9w` (`2.25`), `ODV` `9w` (`2.25`). Both well inside `[0.85, 4.20]`. |
| Mathematical Sums (`NEH 7` notes) | Verified programmatically: `31` lay entries (`7:8–38`) = `25,406`; `4` priestly (`7:39–42`) = `4,289`; itemized `7:8–62` = `31,089` (diff from `42,360` = `11,271`; `EZR 2` = `29,818`); `32` temple-servant clans (`7:46–56`, vs. `35` in `EZR 2:43–54`); `10` Solomon’s-servant clans (`7:57–59`); `42,360 + 7,337 + 245 = 49,942`; donations = `41,000` gold darics, `4,200` silver minas, `50` basins, `597` priestly tunics. |
| Qumran / DSS Bounds | **`0`** authentic DSS fragments; **`0`** Qumran/DSS or forgery citations anywhere in notes. |
| Public Hygiene & Typography | **`0`** straight ASCII quotes (`"`/`'`); 100% balanced curly quotes (`5:4–5` multi-verse speech properly open/closed; `6:7` nested single quotes properly paired); **`0`** stray `*`/`_`; **`0`** doubled words; **`0`** `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`; **`0`** internal filenames, raw XML/OSHB tags, `WLC`, `OAV`/`OLV`/`ODV`, `locked`, `primary tiers`, `Overrides`, or commercial translation names in public notes. |

---

## Itemized Surgical Edits Applied

Two genuine, source-verified fidelity/referent fixes were applied (zero stylistic churn on clean prose):

1. **`NEH 5:12` — `literary` (`OLV`) — Referent Ambiguity Fix**
   - **Before:** `...Then I summoned the priests and placed them under oath to carry out this promise.`
   - **After:** `...Then I summoned the priests and placed the nobles and officials under oath to carry out this promise.`
   - **Rationale:** Caught blind in Stage 1. Placing `them` immediately after `the priests` obscured the actual oath-takers (the nobles and officials who vowed restitution in `5:12a`). `OAV` remains literal (`made-them-swear`); `OLV` now aligns cleanly with `ODV` and the apparatus note.

2. **`NEH 6:16` — `dynamic` (`ODV`) — Divine Agency Precision Fix**
   - **Before:** `...because they realized that this work had been accomplished with the help of our God.`
   - **After:** `...because they realized that this work had been accomplished by our God.`
   - **Rationale:** Caught blind in Stage 1. Hebrew `כִּי מֵאֵת אֱלֹהֵינוּ נֶעֶשְׂתָה הַמְּלָאכָה הַזֹּאת` (`mēʾēt ʾĕlōhênū`, “from our God”) asserts direct divine authorship rather than mere assistance. `by our God` is equally idiomatic and faithful to the theological climax of ch. 6.

### Reviewed & Intentionally Retained (No Churn)
- **`5:5` `ODV` (`being forced to yield`):** Captures economically compelled bondage naturally without over-softening or distorting the parents’ lament.
- **`5:14` `OAV`/`OLV`:** `OAV` retains literal unexpressed subject `he`; `OLV` uses clean passive `I was appointed`; `ODV` specifies `the king`.
- **`5:18` `OAV` (`was prepared... were prepared`):** Faithfully mirrors MT’s `הָיָה נַעֲשֶׂה ... נַעֲשׂוּ־לִי`.
- **`6:9` `OLV` (`Now therefore, strengthen my hands!`):** Direct unbracketed reflection of Nehemiah’s sudden arrow-prayer; note explains the implied addressee.
- **`6:14` `OAV`/`OLV`/`ODV`:** `OAV` preserves singular suffix `these deeds of his` (`כְּמַעֲשָׂיו`); `OLV`/`ODV` use natural plural English with the note explaining the singular suffix.
- **`7:2` `OLV`/`ODV` (`Hananiah`, `more than most`):** Clear referent resolution and natural dynamic phrasing.
- **`7:68` note (`Westminster Leningrad Codex (MT)`):** Standard public manuscript designation (no internal abbreviations).
- **`7:69` `OAV` (`[some] of [the] portion of`):** Literal reflex of `וּמִקְצָת` (`ἀπὸ μέρους` in Swete LXX).

---

## Final Verification
- All 3 chapter files valid JSON, untouched outside the 2 edits above and exact `auditor_model` stamp.
- `export_bible.audit_ot_chapter` post-edit output: **`NEH 5: ([], [])`**, **`NEH 6: ([], [])`**, **`NEH 7: ([], [])`**.
- Ready to proceed.
