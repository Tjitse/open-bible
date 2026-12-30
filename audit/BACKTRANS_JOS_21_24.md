# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — Joshua 21–24 (`JOS 21–24`)

> **Scope:** `json/ot/JOS/ch_21.json` through `ch_24.json` (**4 chapters, 128 verses, 2,144 WLC/OSHB tokens — closing and certifying the entire Book of Joshua!**)
> **Stage:** Pass 3 Final Sign-Off (`Two-Stage Blind Back-Translation` + Source Reconciliation + `auditor_model` Stamp + Full-Book Certification)
> **Stage 1 Blind Scratch Log:** `<local-path>` *(generated strictly from `verse`, `OLV`, and `ODV` alone, with zero access to WLC Hebrew, `OAV`, `exegetical_note`, `brief_JOS.md`, glossaries, or prior audits)*
> **`auditor_model` Stamp (All 4 Files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
> **Verification Gates:**
> - `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` for `c in (21, 22, 23, 24)` → **`0 errors, 0 warnings`** on all 4 chapters.
> - `python pipeline\verify_historical.py JOS` → **`Status: PERFECT (0 errors, 0 warnings)`** across ALL **24 chapters, 658 verses** of Joshua!

---

## 1. Executive Summary & Final Quantitative Scorecard

All 128 verses of Joshua 21–24 underwent a strict **Two-Stage Blind Back-Translation Audit**:
1. **Stage 1 (Blind):** Reconstructed underlying Hebrew grammar, geography, number, verb stem, pronoun shifts, and clause structure solely from `OLV` and `ODV`, documenting all potential flags in `stage1_blind_jos_21_24.md` prior to touching any source or audit files.
2. **Stage 2 (Reconciled):** Verified every blind flag directly against WLC/OSHB Hebrew source JSON (`data/ot/JOS/ch_21..24.json`), Swete LXX (`lxx_text`), `OAV`, `exegetical_note`, `brief_JOS.md`, `OT_JOS_21_24_fidelity_audit.md`, `OT_JOS_21_24_literary_audit.md`, and `data/ot/glossary_historical.json`.

The blind audit surfaced **6 genuine, source-verified surgical refinements** across **6 verses** (`4 OLV`, `1 ODV`, `1 exegetical_note`) — including a plural-to-singular mismatch (`21:27`), an unidiomatic preposition & Hiphil verb-stem miss (`23:7`), a subtle LXX apparatus precision error (`22:29`), an unbacked quantifier (`21:11`), a clunky eye idiom (`23:13`), and a stilted inversion (`24:19`) — while preserving **100%** of Pass 2A/2B hard locks, clean-room originality, and apparatus fixes.

| Ch | Verses | WLC Tokens | Pass 3 Edits (`OLV/ODV/note`) | `H3068` (`src/OAV/OLV/ODV`) | `LORD` | Foreign `H430` (`gods`) | K/Q (`vv` / `pairs`) | Poetry / `\n` | ASCII `'`/`"` | Single `[...]` | `ODV` `shall`/contr. | Note `_`/`*` | Curly Bal | Ratios (`min–max`) | Audit (`err/warn`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`21`** | 45 | 583 | `1 / 1 / 0` | `7/7/7/7` | 0 | `0` | 1 / 1 (`v. 27`) | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `[1.00, 2.50]` | **`0 / 0`** |
| **`22`** | 34 | 688 | `0 / 0 / 1` | `36/36/36/36` | 0 | `0` | 1 / 1 (`v. 7`) | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `[1.23, 2.83]` | **`0 / 0`** |
| **`23`** | 16 | 299 | `2 / 0 / 0` | `17/17/17/17` | 0 | `2` (`2/2` lower) | 0 / 0 | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `[1.25, 2.71]` | **`0 / 0`** |
| **`24`** | 33 | 574 | `1 / 0 / 0` | `21/21/21/21` | 0 | `7` (`7/7` lower) | 3 / 3 (`vv. 3, 8, 15`) | `0 / 0` | 0 | 0 | `0 / 0` | `0 / 0` | `[]` | `[1.08, 2.36]` | **`0 / 0`** |
| **TOTAL** | **128** | **2,144** | **`4 / 1 / 1` (6)** | **`81/81/81/81`** | **`0`** | **`9` (`27/27` lower)** | **`5 / 5`** | **`0 / 0`** | **`0`** | **`0`** | **`0 / 0`** | **`0 / 0`** | **100% pass** | **`[1.00, 2.83]`** | **`0 / 0`** |

---

## 2. Itemized Surgical Edits Applied (`6` Content Edits Across `6` Verses + `4` Stamps)

| # | Ref | Field | Severity | Before | After | WLC / LXX Source Rationale |
| :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| **1** | **`21:11`** | `ODV` | Minor | `together with all its surrounding pasturelands.` | `together with its surrounding pasturelands.` | WLC `וְאֶת־מִגְרָשֶׁהָ סְבִיבֹתֶיהָ` lacks `כָּל` (*all*); tightens `ODV` to exact source fidelity (matching `OLV`). |
| **2** | **`21:27`** | `OLV` | Medium | `To the descendants of Gershon, one of the Levitical clans, they gave` | `To the descendants of Gershon, from the clans of the Levites, they gave` | WLC `מִמִּשְׁפְּחֹת הַלְוִיִּם` uses plural *clans* (`מִשְׁפְּחֹת`), not singular *one of the clans*; matches `OAV` (`of [the] clans of the Levites`), `ODV` (`Gershonite clans`), and vv. 6, 33. Preserves *Qere* `Golan`. |
| **3** | **`22:29`** | `note` | Medium | `and renders ‘peace offerings’ with a transliterated doublet θυσίαις σαλαμεὶν καὶ τῇ θυσίᾳ τοῦ σωτηρίου` | `and, instead of MT’s grain offering and sacrifice, renders a transliterated doublet θυσίαις σαλαμεὶν καὶ τῇ θυσίᾳ τοῦ σωτηρίου (‘peace/fellowship offerings’)` | Clarifies that MT `22:29` reads `לְעֹלָה לְמִנְחָה וּלְזָבַח` (NO `שְׁלָמִים` / *peace offerings*!); Swete LXX substitutes the transliterated doublet for MT’s *grain offering and sacrifice*. |
| **4** | **`23:7`** | `OLV` | High | `neither calling upon the name of their gods nor swearing oaths in them,` | `neither calling upon the name of their gods nor making anyone swear by them,` | Eliminates unidiomatic `"in them"` AND restores the **Hiphil causative** force of `וְלֹא תַשְׁבִּיעוּ` (`H7650`, matching `OAV` and `23:7` note). Clean-room phrasing preserved. |
| **5** | **`23:13`** | `OLV` | Minor | `a scourge on your flanks and thorns inside your eyes,` | `a scourge on your flanks and thorns in your eyes,` | Smooths clunky `"inside your eyes"` → crisp idiomatic `"in your eyes"` for `וְלִצְנִנִים בְּעֵינֵיכֶם` (matching `OAV`/`ODV`). |
| **6** | **`24:19`** | `OLV` | Minor | `because a holy God is he, a jealous God;` | `because he is a holy God, a jealous God;` | Smooths stilted inversion caught in blind read while remaining cleanly distinct from commercial phrasing (`because` not `for`, single `he is`, `pardon` not `forgive`). |

*(Plus exact `auditor_model` stamp written to `ch_21.json`, `ch_22.json`, `ch_23.json`, and `ch_24.json`.)*

---

## 3. Stage 1 Blind Flags Reconciled Without Edit (Confirmed Faithful / Locked Choices)

- **`21:2, 13, 21, 27, 32, 38`** (`cities` in `OLV` vs. `towns` in `ODV`, keeping `city of refuge` in `ODV`): Clean, intentional tier register distinction.
- **`21:4–5, 27`** (`ODV` `First`, `western`, `eastern`): Helpful geographic/sequence disambiguations backed by vv. 6, 10.
- **`21:7`** (omission of `by lot` for Merari): Faithful to MT (Swete LXX adds `κληρωτεί`); documented in `21:7` note.
- **`21:11`** (`ODV` `named after Arba`): Consistent with `JOS 14:15` `ODV`.
- **`21:12`** (`ODV` pluperfect `had been given to Caleb`): Valid reading of Qal perfect `נָתְנוּ` retrospective to `14:13–14; 15:13`.
- **`21:20`** (`OLV` `cities of their allotment` / `ODV` `began with those`): Accurately handles `עָרֵי גוֹרָלָם מִמַּטֵּה אֶפְרָיִם` without sounding exclusive.
- **`21:25`** (`Gath-rimmon` repeated after Dan’s `21:24`): Faithfully reflects WLC/MT; dittography vs. `Ibleam`/`Bileam` (`1 Chr 6:70 [MT 6:55]`) transparently noted.
- **`21:36–37`** (unbracketed Reubenite cities; `Bezer` without refuge gloss): Fully attested in WLC (`B19a`) and Swete LXX; Ben Chayyim/Bomberg homoioteleuton documented in `21:36` note.
- **`22:7`** (`ODV` `the eastern warriors`): Crucial dynamic disambiguation preventing English `them` from attaching to the western Manassites in v. 7a; *Qere* `בְּעֵבֶר` preserved.
- **`22:10–11`** (`region of the Jordan` / `frontier of the land of Canaan`): Faithfully reflects `גְּלִילוֹת הַיַּרְדֵּן` and `אֶל־מוּל אֶרֶץ כְּנַעַן`; alternate reading documented.
- **`22:13–14, 17–20`** (`ODV` dynamic transitions & rhetoric): Faithful to Hebrew context; `22:20` negation preserved cleanly.
- **`22:22`** (triad `3×` Tetragrammaton exact): Locked (`The Mighty One, God, Yahweh! The Mighty One, God, Yahweh! ... against Yahweh`).
- **`22:30–34`** (Manasseh dropped in MT vv. 32–34; `[Witness]` smoothed in `OLV`/`ODV` without brackets): Exact MT fidelity with LXX harmonization documented in notes.
- **`23:4, 6, 12, 14–16`** (`הִכְרַתִּי` 1cs, `דָּבָר` resonance, `אֲדָמָה` vs. `אֶרֶץ`, `23:16` `anger` lock): All verified exact.
- **`24:6–7, 12, 15, 22–23, 26–27, 31–33`** (liturgical person/pronoun shifts in `24:6–7, 27`; MT apposition `those two Amorite kings` in `24:12`; *Qere* `from beyond` + clean-room pledge in `24:15`; stark `“Witnesses!”` in `24:22`; `pieces of silver` aligned with `GEN 33:19` lock while `OAV` + note preserve *qesitah* in `24:32`; exact ambiguous `to him` in `OLV` `24:33` resolved to Phinehas in `ODV`): All verified faithful and intentional.

---

## 4. Hard-Lock & Full-Book Certification (`JOS 1–24`)

### `JOS 21–24` Hard Locks Confirmed
- **`H3068` (`יהוה`):** Strictly **`81 / 81 / 81`** (`ch_21`: 7, `ch_22`: 36, `ch_23`: 17, `ch_24`: 21); **`0` all-caps `LORD`**.
- **Foreign `H430` (`9×` across `23:7, 16; 24:2, 14, 15×2, 16, 20, 23`):** **`27/27`** strictly lowercase `gods` (`0` `Gods` anywhere; `OAV` `24:20, 23` each match `gods` twice via `foreign gods [gods of foreignness]`).
- **`21:36–37`:** Present and **unbracketed** in `OLV` and `ODV`.
- **`22:22` Triad:** `3×` Tetragrammaton exact (`OAV`: `YHWH` ×3; `OLV`/`ODV`: `Yahweh` ×3).
- **`23:16` `אַף` (`H639`):** Strictly **`anger`** across all 3 tiers.
- **All `5/5` *Ketiv/Qere* Verses (`21:27, 22:7, 24:3, 24:8, 24:15`):** Follow *Qere* in primary tiers and document both `Ketiv` and `Qere` in `exegetical_note`.
- **Prose, Quotes, Brackets, Apparatus & Ratios:** `128 / 128` `is_poetry: false`; `0` `\n`; `0` single `[...]` in `OLV`/`ODV`; `0` ASCII quotes; **100% balanced curly quotes** across all 4 chapters and all 4 fields; `0` `shall`/contractions in `ODV`; `0` stray `*`/`_` in `exegetical_note`; word-count ratios strictly within **`[1.00, 2.83]`**.
- **All `7/7` Pass 2A `exegetical_note` edits:** Preserved intact (with `22:29` sharpened even further per Edit #3 above).

### Full-Book Verification Gate (`python pipeline/verify_historical.py JOS`)
```text
=== JOS VERIFICATION ===
Chapters: 24 | Verses: 658 | auditor_model: 24/24
Divine Name tokens: H3068=223, H3069=1 | OAV YHWH=224, OLV Yahweh=224, ODV Yahweh=224
Poetry: 2/2 | Sheol: 0/0 | Skin-disease: 0/0 | K/Q noted: 30/30 (32 pairs)
Status: PERFECT (0 errors, 0 warnings)
```

---

## 5. Final Sign-Off
- **Joshua 21–24 (`JOS 21–24`, 128 verses) — PASS 3 COMPLETE: APPROVED FOR PUBLICATION.**
- **Entire Book of Joshua (`JOS 1–24`, 24 chapters, 658 verses, 10,051 WLC tokens) — CERTIFIED PERFECT (`0 errors, 0 warnings`, `auditor_model: 24/24`).**
- No out-of-scope files were modified.
