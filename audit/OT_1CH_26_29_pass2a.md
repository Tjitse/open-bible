# Pass 2A Audit Report — 1 Chronicles (`1CH`) Chapters 26–29

> **Scope:** `1CH 26–29` (`117` prose verses, `1,623` WLC tokens — final batch of 1 Chronicles)  
> **Pass:** Pass 2A (Exegetical Fidelity & Apparatus Audit)  
> **Files Audited & Surgically Updated:** `translations/ot/1CH/ch_26.json` (`32` vv, `355` tok), `ch_27.json` (`34` vv, `407` tok), `ch_28.json` (`21` vv, `381` tok), `ch_29.json` (`30` vv, `480` tok)  
> **Auditor Stamp:** `auditor_model` intentionally left `""` across all 4 files for Pass 3.  
> **Scope Boundary:** No files touched outside `translations/ot/1CH/ch_26..29.json` and this report.

---

## 1. Automated Gate & Quantitative Verification Summary

| Check | Result | Verified Detail |
|---|---|---|
| `export_bible.audit_ot_chapter` | **PASS (`4/4`)** | `ch_26`: `([], [])`; `ch_27`: `([], [])`; `ch_28`: `([], [])`; `ch_29`: `([], [])` |
| Verse & Token Counts | **PASS** | `117` verses, `1,623` tokens (`26`: 32/355; `27`: 34/407; `28`: 21/381; `29`: 30/480) |
| `H3068` (Tetragrammaton) | **PASS (`39/39`)** | `26=4, 27=1, 28=15, 29=19`; `OAV`: `YHWH` (`39/39`), `OLV`/`ODV`: `Yahweh` (`39/39` each), `0` all-caps `LORD` |
| `H430` / `H136` / `H3069` / `H3050` | **PASS** | `H430`: `26=3, 27=0, 28=10, 29=13`; `H136=0`; `H3069=0`; `H3050=0` |
| Prose & Lineation Lock | **PASS (`117/117`)** | `is_poetry: false` on all `117` verses (including `29:10–19` David’s Final Blessing & Prayer); `0` `\n` across all 3 tiers |
| Swete `LXX-B` (`1Ch`) Parity | **PASS (`117/117`)** | `117/117` NFC-normalized verbatim matches against `sources/LXX-Swete-1930/00-Swete_versification.csv` + `01-Swete_word_with_punctuations.csv` (`0` mismatches). Verified `26:18` `46`-word dittography (vs `6` MT tokens) and `29:12` `Παντοκράτωρ` (exact match after NFC normalization). |
| Short Verses (`<= 4` tok) | **PASS (`1/1`)** | `26:23` (`4` tok): `OAV` `12/4 = 3.00`, `OLV` `10/4 = 2.50`, `ODV` `13/4 = 3.25` (all strictly inside `[0.85, 4.20]`) |
| Brackets, Quotes & Italics | **PASS** | `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes; `100%` balanced curly double quotes across chapters (`28:6–7` nested `‘…’` balanced `2/2` per tier); `0` stray markdown `*` in `exegetical_note` |
| Qumran / DSS Citations | **PASS (`0`)** | `0` Qumran / DSS / `4Q` / `11Q` citations (zero surviving `1 Chronicles` fragments) |
| Public Note Hygiene | **PASS (`0` violations)** | Removed all internal `WLC`, `primary tiers`, `OAV`, `OLV`, and `ODV` meta-references from `exegetical_note`; `0` internal filenames, raw XML/OSHB tags, or `"locked"`/`"Overrides"` language remaining |
| `auditor_model` Stamp | **PASS** | `""` on `ch_26`, `ch_27`, `ch_28`, and `ch_29` |

---

## 2. Mandatory *Ketiv/Qere*, Morphological & Lexical Lock Audit

### A. Complete Masoretic *Ketiv/Qere* (`4` vv / `4` pairs)
| Ref | *Ketiv* | *Qere* (Main Text) | Verification |
|---|---|---|---|
| `26:25` | `ושלמות` | `וּשְׁלֹמִית` | **PASS** — `OAV`/`OLV`/`ODV` read *Shelomith* (`26:26` retains MT *Shelomoth*); note cites both `Ketiv` and `Qere` verbatim |
| `27:12` | `לבנימיני` | `לַבֵּן יְמִינִי` | **PASS** — word-split K/Q preserved (`OAV` *Ben-jeminites*, `OLV` *Benjaminites*, `ODV` *Benjamin*); note cites both `Ketiv` and `Qere` verbatim |
| `27:29` | `שטרי` | `שִׁרְטַי` | **PASS** — `OAV`/`OLV`/`ODV` read *Shirtai*; note cites both `Ketiv` and `Qere` verbatim |
| `29:16` | `היא` | `הוּא` | **PASS** — masc. pronoun agreeing with `הֶהָמוֹן` (*this abundance*); note cites both `Ketiv` and `Qere` verbatim |

### B. False `Sp2fs` Pausal Masculine Pronouns (`4/4`)
| Ref | Hebrew Token | Addressee | Verification |
|---|---|---|---|
| `28:9.25` | `לָךְ` (`HR/Sp2fs`) | Solomon (masc.) | **PASS** — rendered masculine `by you` across all 3 tiers; explained in note |
| `29:13.5` | `לָךְ` (`HR/Sp2fs`) | God (masc.) | **PASS** — rendered masculine `to you` / `you` across all 3 tiers; explained in note |
| `29:14.16` | `לָךְ` (`HR/Sp2fs`) | God (masc.) | **PASS** — rendered masculine `to you` across all 3 tiers; explained in note |
| `29:17.22` | `לָךְ` (`HR/Sp2fs`) | God (masc.) | **PASS** — rendered masculine `to you` across all 3 tiers; explained in note |

### C. Required Lexical & Theological Locks
- **`26:15, 17` `H624` `אָסֻף`:** Rendered *storehouse(s)* across all 3 tiers (`26:17` `OLV` tightened from singular *storehouse* to plural *storehouses* to match Hebrew `לָאֲסֻפִּים`). Note cites Swete `ἐσεφείν` (`26:15`), `ἐσεφεὶν` (`26:17`), and `ἐσεφεὶμ` (`26:18`).
- **`26:18` `H6503` `פַּרְבָּר`:** Rendered *colonnade* across all 3 tiers; Persian background (*frabāra*) and Swete `46`-word dittography documented accurately.
- **`27:24` `H2490` `חָלַל`:** Rendered *began* across all 3 tiers (NOT *profaned*).
- **`28:1` `H5631` `סָרִיס`:** Rendered *court-officials* / *palace officials* / *court officials* (NOT *eunuchs*).
- **`28:11–19` `H8403` `תַּבְנִית` (`4×`):** Rendered *pattern* (`OAV`/`OLV`) and *plan* (`ODV`), noting the Sinai Tabernacle echo (`Exod 25:9, 40`). `28:18` renders *chariot of the cherubim* / *golden chariot—the cherubim*.
- **`28:8–9` `H1875` `דָּרַשׁ` (`3×`, plus `26:31`):** Rendered *seek / seek out / searches* in `28:8–9` and *were sought-out / a search was made* in `26:31`.
- **`28:9; 29:9, 19` `H8003` `שָׁלֵם` (`3×`):** Rendered *whole heart* (`OAV`/`OLV`) and *wholehearted* (`ODV`).
- **`29:1, 19` `H1002` `בִּירָה` (`2×`):** Rendered *citadel [palace-temple]* (`OAV`), *palace* (`OLV`), and *temple complex* (`ODV`), noting Akkadian/Persian *birtu* background and Swete `29:19` `κατασκευήν`.
- **`29:7` `H150` `אֲדַרְכֹּן`:** Rendered *darics* across all 3 tiers; Achaemenid coin background explained in note.
- **`29:5, 6, 9 (2×), 14, 17 (2×)` `H5068` `נָדַב` (`7×`):** Consistently rendered *offer willingly / give freely / give willingly / give generously* across all 3 tiers.
- **Greek Citation Audit:** Every Greek phrase cited in `exegetical_note` across all 4 chapters was checked programmatically against Swete `lxx_text`; all citations match Swete verbatim (minor grave-vs-acute accent differences occur only where final words are cited standalone, e.g., `Καάθ`, `Ἐλιάβ`, `Ἰωήλ`, `Σοβάλ`, `χερουβείν`).

---

## 3. Itemized Surgical Edits Applied (`53` Edits Total)

### A. Translation & Exegetical Fidelity Edits (`6` edits)
| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `26:12` | `analytical` | `to [the] heads of the mighty-men` | `to [the] heads of the men` | Hebrew is `הַגְּבָרִים` (`H1397` *men*), NOT `גִּבּוֹרִים` (`H1368` *mighty men*); now matches note (`גֶּבֶר H1397`) and `OLV` (*chief men*). |
| `26:17` | `literary` | `at the storehouse two by two.` | `at the storehouses, two by two.` | Matches plural Hebrew `וְלָאֲסֻפִּים` (`H624`) and aligns with `OAV`/`ODV` (*storehouses*). |
| `26:28` | `dynamic` | `along with everything else consecrated to God` | `along with everything anyone had dedicated` | Tighter rendering of collective Hiphil active participle `כֹּל הַמַּקְדִּישׁ` without adding ungrounded *“else”* or *“to God”*. |
| `29:7` | `analytical` | `ten-thousand darics ... one-hundred thousand talents` | `ten thousand darics ... one hundred thousand talents` | Normalizes numeral hyphenation internally (`ten thousand talents` appeared unhyphenated in the same verse). |
| `29:14` | `literary` | `For all things come from you, and of your own have we given you.` | `For everything comes from you, and from your own hand we have given to you.` | Closer to Hebrew `וּמִיָּדְךָ` (*from your hand*) and eliminates near-verbatim traditional English echo. |
| `29:15` | `literary` | `and there is no abiding.` | `and there is no enduring hope.` | Fresher clean-room English bridging `מִקְוֶה` (`H4723`, *hope/stay*) and Swete `οὐκ ἔστιν ὑπομονή` (*no enduring*). |

### B. Apparatus Precision & Public-Note Hygiene Edits (`47` note edits)
- **`WLC paragraph start` → `Masoretic paragraph break`** across all paragraph-opening notes:
  - `ch_26`: vv. `1, 6, 10, 14, 15, 29` (`6` vv)
  - `ch_27`: vv. `1, 2, 5, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 25, 26, 28, 29, 30, 31, 34` (`26` vv)
  - `ch_28`: vv. `1, 9, 11, 20` (`4` vv)
  - `ch_29`: vv. `1, 10, 20, 26` (`4` vv)
- **`(N WLC tokens` → `(N Hebrew words`** in chapter overview notes: `26:1` (`355`), `27:1` (`407`), `28:1` (`381`), `29:1` (`480`).
- **Removed internal tier meta-language (`primary tiers`, `OAV`, `OLV`, `ODV`)** in public notes:
  - `26:16`, `26:20`, `26:25`, `27:5`, `27:12`, `27:18`, `27:29`, `28:12`, `29:16`, `29:29` (replaced with natural reader-facing phrasing: *the translation*, *the main text*, *the analytical/literary/dynamic rendering(s)*).
- **Apparatus cross-reference precision:**
  - `26:15`: Added `ἐσεφεὶν in v. 17` alongside `ἐσεφείν` (`v. 15`) and `ἐσεφεὶμ` (`v. 18`).
  - `26:32`: Clarified `H6486, v. 30` so readers do not expect `H6486` among `26:32` tokens.

---

## 4. Sign-Off Note
All `117` verses of `1 Chronicles 26–29` pass Pass 2A exegetical fidelity, textual criticism, divine-name, *Ketiv/Qere*, morphological, Swete parity, and public-note hygiene audits with zero remaining errors or warnings. `auditor_model` remains `""` on all four chapters pending Pass 3 blind audit and final sign-off.
