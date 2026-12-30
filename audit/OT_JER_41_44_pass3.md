# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification Report — Jeremiah (`JER`) Chapters 41–44

> **Scope:** Final Pass 3 Certification Audit (`ch_41.json` – `ch_44.json`, **`4` chapters**, **`83` prose verses**).  
> **Governance:** Strictly bound by `CHARTER.md` (v2.0), `data/ot/JER/brief_JER.md`, and `data/ot/glossary_major_prophets.json`.  
> **Protocol:** Strict Two-Stage Blind Back-Translation — **Stage 1** read *only* the English `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`) strings (zero Hebrew, zero Swete LXX, zero `exegetical_note`, zero Pass 2A/2B reports). **Stage 2** verified every blind flag directly against `data/ot/JER/ch_41..44.json`, `data/ot/JER/ch_40.json` (`40:14`), Swete LXX CSVs (`Jer.48:1–51:30` in `sources/LXX-Swete-1930/`), `OT_JER_41_44_pass2a.md`, and `OT_JER_41_44_pass2b.md`.  
> **Final `auditor_model` Stamp (Exact, All 4 Chapters):**  
> `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Quantitative, Hard-Lock & Certification Summary

| Chapter | Vv | Prose / Poetry | `YHWH`/`Yahweh` (`OAV`/`OLV`/`ODV`) | `H6635` (`OAV`/`OLV`/`ODV`) | K/Q Pairs | Curly Double Quotes (`OAV`/`OLV`/`ODV`/`Note`) | Pass 3 Edits | `auditor_model` |
|---:|---:|---:|---|---|---:|---|---:|---|
| **41** | 18 | 18 / 0 | `1 / 1 / 1` | `0 / 0 / 0` | 1 (`41:17`) | `2/2`, `2/2`, `2/2`, `0/0` | `1` (`41:8 OLV`) | Certified (exact) |
| **42** | 22 | 22 / 0 | `20 / 20 / 20` | `2 / 2 / 2` | 2 (`42:6, 20`) | `4/4`, `4/4`, `4/4`, `0/0` | `0` | Certified (exact) |
| **43** | 13 | 13 / 0 | `7 / 7 / 7` | `1 / 1 / 1` | 2 (`43:10, 11`) | `2/2`, `2/2`, `2/2`, `0/0` | `1` (`43:12 ODV`) | Certified (exact) |
| **44** | 30 | 30 / 0 | `15 / 15 / 15` (`44:26` `H3069`) | `4 / 4 / 4` | 0 | `5/5`, `5/5`, `5/5`, `0/0` | `0` | Certified (exact) |
| **Total** | **83** | **83 / 0** | **`43 / 43 / 43`** | **`7 / 7 / 7`** | **5 / 5** | **100% Balanced** | **`2`** | **4 / 4 Stamped** |

### Verified Hard Locks & Hygiene Gates
- **Structure & Ratios:** `prose=83, poetry=0`, `0` unexpected `\n`, `word_ratio` range **`[1.00, 2.89]`** (all within `[0.85, 3.20]`).
- **Divine Name Parity:** `SRC H3068=42, H3069=1` (`44:26` compound `אֲדֹנָי יְהוִה`: `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`); `OAV=43 / OLV=43 / ODV=43`; `0` all-caps `LORD` or `Lord GOD`.
- **`H6635` Parity:** `7 / 7 / 7` (`of hosts` / `of hosts` / `of armies` across `42:15, 18; 43:10; 44:2, 7, 11, 25`).
- **Ketiv / Qere (`5 / 5`):** `41:17` (`Chimham`), `42:6` (`we`), `42:20` (`led-astray` / `misled` / `deceived`), `43:10` (`royal-canopy` / `royal canopy` / `royal pavilion`), `43:11` (`come` / `arrives` / `march in`).
- **Typography & Register:** `0` straight ASCII quotes (`'`/`"`), `100%` balanced curly double quotes across all 4 chapters and all 4 fields, `0` single `[...]` brackets in `OLV`/`ODV`, `0` `shall` / contractions in `ODV`, `0` doubled words, `0` stray markdown `*`/`_` in `exegetical_note`, `100%` NFC.
- **Pass 2A & 2B Preservation:** **`9 / 9`** Pass 2A edits verified intact (`41:5`, `42:1`, `42:12`, `43:2`, `43:12`, `44:3`, `44:10`, `44:17`, and `44:25 OAV` `and you have spoken`); all Pass 2B clean-room de-echoing preserved intact.
- **Automated Negation Sweep:** All 11 automated heuristic alerts verified as legitimate idiomatic negations (`before`, `instead of`, `refused`/`refusal`/`defying`, `completely deserted`, `unknown`, `failed to`); **`0`** dropped negations across all 83 verses.

---

## 2. Stage 1 Blind Audit Flags & Stage 2 Source Verification Verdicts

| Ref | Tier(s) | Stage 1 Blind Flag (English-Only) | Stage 2 MT / Swete LXX Basis & Verdict | Action |
|---|---|---|---|---|
| `41:2` | `OAV` | Plural→singular shift (`they struck-down ... and he put him to death`). | MT shifts `וַיַּכּוּ` (`Vhw3mp`) → `וַיָּמֶת אֹתוֹ` (`Vhw3ms`); LXX `Jer.48:2` omits `וַיָּמֶת אֹתוֹ`. Intentional MT pivot. | **PASS** (keep) |
| `41:4` | `OLV`/`ODV` | `no one outside knew` adds `outside`. | MT `וְאִישׁ לֹא יָדָע`; contextual nuance (Ishmael’s conspirators knew inside Mizpah). Natural idiomatic rendering. | **PASS** (keep) |
| `41:5` | `ODV` | `cut in mourning` adds `in mourning`. | MT `וּמִתְגֹּדְדִים` (`H1413`); mourning self-laceration confirmed in context and Pass 2A Edit #1. | **PASS** (keep) |
| `41:6` | `ODV` | `crying loudly` adds `loudly`. | MT `הֹלֵךְ הָלֹךְ וּבֹכֶה`; emphatic progressive idiom; LXX `Jer.48:6` assigns weeping to the pilgrims. Defensible dynamic register. | **PASS** (keep) |
| `41:7` | `OAV` | Bracketed `[and cast them]`. | MT pregnant construction `וַיִּשְׁחָטֵם ... אֶל־תּוֹךְ הַבּוֹר`; LXX mirrors `ἔσφαξεν αὐτοὺς εἰς τὸ φρέαρ`. Properly bracketed in `OAV`. | **PASS** (keep) |
| **`41:8`** | **`OLV`** | **`left them alive with their brothers` reads ambiguously, as if their dead brothers were also spared.** | **MT `וַיֶּחְדַּל וְלֹא הֱמִיתָם בְּתוֹךְ אֲחֵיהֶם` (“and he desisted and did not put them to death in the midst of their brothers”). Confirmed real English ambiguity!** | **FIXED** (Edit #1) |
| `41:9` | All | `by [the] side [hand] of Gedaliah` / `beside` / `alongside` feels perplexing. | MT `בְּיַד־גְּדַלְיָהוּ הוּא` vs. LXX `Jer.48:9` `φρέαρ μέγα τοῦτό ἐστιν` (`בּוֹר גָּדוֹל הוּא`). Famous crux, faithfully renders MT and explained in note. | **PASS** (keep) |
| `41:10` | `OAV` | `entrusted with Gedaliah` (preposition). | MT `הִפְקִיד ... אֶת־גְּדַלְיָהוּ` (`אֵת` = `with`). Literal mirror in `OAV`; `OLV` uses `to`, `ODV` uses `under the care of`. | **PASS** (keep) |
| `41:14` | `OAV`/`OLV` | Double turning idiom (`turned-around, and they turned-back`). | MT `וַיָּסֹבּוּ ... וַיָּשֻׁבוּ וַיֵּלְכוּ`; LXX `Jer.48:14` condenses to `ἀνέστρεψαν`. Faithful to MT triple verb chain. | **PASS** (keep) |
| `41:15` | `ODV` | `fled back to Ammon` implies Ishmael originated in Ammon. | Verified against `data/ot/JER/ch_40.json` **`40:14`**: Baalis king of Ammon *sent* Ishmael (`שָׁלַח אֶת־יִשְׁמָעֵאל`). Accurate narrative continuity! | **PASS** (keep) |
| `41:16` | `OAV` | Stacked `he` pronouns switching Johanan / Ishmael / Johanan. | Mirrors MT literal structure; `OLV`/`ODV` explicitly disambiguate `Ishmael`. | **PASS** (keep) |
| `41:17` | `OLV` | `Geruth-chimham` untranslated vs. `OAV`/`ODV` (`lodging-place`/`waystation`). | Matches pericope title `Geruth-Chimham` and Pass 2B choice; K/Q `Chimham` (`H3643`) preserved. | **PASS** (keep) |
| `42:2` | `OLV` | `fall favorably` adds `favorably`. | Idiomatic rendering of deferential petition idiom `תִּפָּל־נָא תְחִנָּתֵנוּ לְפָנֶיךָ`. | **PASS** (keep) |
| `42:5` | `OAV` | `witness of truth and faithful` / `among [against] us`. | Literal mirror of MT `לְעֵד אֱמֶת וְנֶאֱמָן` and `בָּנוּ`. | **PASS** (keep) |
| `42:10` | `OAV`/`OLV`/`ODV` | `relented` (`OAV`) vs. `regret` (`OLV`) vs. `deeply grieve` (`ODV`); `returning` dropped in `OLV`/`ODV`. | MT `שׁוֹב תֵּשְׁבוּ` (LXX `Jer.49:10` `καθίσαντες καθίσητε`) + `נִחַמְתִּי` (`H5162` covers relent/regret/grieve). Well within tier spread. | **PASS** (keep) |
| `42:12` | All | `return you to your ground` when they are still in Judah. | MT Hiphil `וְהֵשִׁיב אֶתְכֶם אֶל־אַדְמַתְכֶם`; LXX `Jer.49:12` `ἐπιστρέψω ὑμᾶς εἰς τὴν γῆν ὑμῶν` (shifts 3ms→1cs). Faithful to MT. | **PASS** (keep) |
| `42:17` | `OLV`/`ODV` | `Every single person` vs. `OAV` `all the men`. | MT `כָּל־הָאֲנָשִׁים` (generic inclusive sense; LXX `πάντες οἱ ἄνθρωποι`). | **PASS** (keep) |
| `42:19` | All | Speaker shift from third-person `YHWH` to `I`. | MT `דִּבֶּר יְהוָה ... כִּי־הַעִידֹתִי בָכֶם` (`1cs` Jeremiah speaking directly). Accurate and explained in note. | **PASS** (keep) |
| `42:20` | `OAV` | `led-astray [deceived]` without direct object. | Reflects MT K/Q `הִתְעֵיתֶם בְּנַפְשׁוֹתֵיכֶם` (`beth pretii`). Accurate literal gloss. | **PASS** (keep) |
| `43:2` | All | `Azariah son of Hoshaiah` vs. `Jezaniah` in `42:1`. | Verified MT `עֲזַרְיָה` (`43:2`) vs. `יְזַנְיָה` (`42:1`); LXX harmonizes to `Ἀζαρίας` in both (Pass 2A Edit #4). | **PASS** (keep) |
| `43:3` | `OLV`/`ODV` | `and` → `or` (`put us to death or banish/deport us`). | MT `לְהָמִית אֹתָנוּ וּלְהַגְלוֹת אֹתָנוּ`; natural English disjunctive idiom. | **PASS** (keep) |
| `43:6` | `OAV`/`OLV`/`ODV` | `mighty-men` (`OAV`) / `warriors` (`OLV`) / `the men` (`ODV`). | MT `הַגְּבָרִים`; LXX `Jer.50:6` `τοὺς δυνατοὺς ἄνδρας`. Valid tier spread. | **PASS** (keep) |
| `43:9` | All | `brickwork` / `terrace` / `courtyard`. | MT `בַּמֶּלֶט בַּמַּלְבֵּן` (rare nouns; `H4423` hapax; LXX `ἐν προθύροις`). | **PASS** (keep) |
| `43:10` | All | Yahweh says `which I have hidden` (Jeremiah buried them in `43:9`). | MT `אֲשֶׁר טָמָנְתִּי` (`1cs`!); LXX `Jer.50:10` levels to `2ms` `ὧν κατέκρυψας`. Faithfully preserves MT theology! | **PASS** (keep) |
| **`43:12`** | **`ODV`** | **`fold up Egypt` mixes the metaphor with `throws his cloak over his shoulders`.** | **MT `וְעָטָה אֶת־אֶרֶץ מִצְרַיִם כַּאֲשֶׁר־יַעְטֶה הָרֹעֶה אֶת־בִּגְדוֹ` (`עָטָה I` H5844a = wrap/drape a garment around oneself). Confirmed mixed metaphor!** | **FIXED** (Edit #2) |
| `43:13` | `OLV` | Drops `of the gods` in `Egypt’s temples`. | MT `בָּתֵּי אֱלֹהֵי־מִצְרַיִם`; `43:12 OLV` just stated `temples of Egypt’s gods`, so `43:13 OLV` avoids repetition cleanly. | **PASS** (keep) |
| `44:7` | All | Comma difference (`YHWH, God of hosts` vs. `Yahweh God of hosts/armies`). | MT `יְהוָה אֱלֹהֵי צְבָאוֹת אֱלֹהֵי יִשְׂרָאֵל`. Stylistic tier variation. | **PASS** (keep) |
| `44:9` | All | `his [their] wives` + `which they did` following `your own`. | MT `נָשָׁיו` (`Sp3ms`!) + `אֲשֶׁר עָשׂוּ` (`3cp`); LXX `Jer.51:9` reads `τῶν ἀρχόντων ὑμῶν`. Faithful to MT. | **PASS** (keep) |
| `44:10` | All | `they` shifts to `you and your ancestors`. | Genuine MT shift `לֹא דֻכְּאוּ ... לִפְנֵיכֶם וְלִפְנֵי אֲבוֹתֵיכֶם` (`3cp`→`2mp`). | **PASS** (keep) |
| `44:14` | All | `none ... except fugitives` tension. | MT `כִּי לֹא־יָשׁוּבוּ כִּי אִם־פְּלֵטִים`; LXX `ἀλλ᾽ ἢ οἱ ἀνασεσωμένοι`. Anticipates `44:28`. | **PASS** (keep) |
| `44:19` | `ODV` | `we women` added. | MT uses `מְקַטְּרִים` (`m.pl.`) with `אֲנָשֵׁינוּ` (`our husbands`); dynamic clarification of the women’s voice. | **PASS** (keep) |
| `44:20` | `OAV` | `concerning the mighty-men`. | MT `עַל־הַגְּבָרִים` (`H1397`); LXX `τοῖς δυνατοῖς`; consistent with `41:16` and `43:6`. | **PASS** (keep) |
| `44:25` | `OAV` | `[m.pl.]` / `[f.pl.]` gender tags; `and you have spoken`. | Confirmed exact MT gender play (`אַתֶּם` → `וַתְּדַבֵּרְנָה` → `תָּקִימְנָה` / `תַעֲשֶׂינָה`) and Pass 2A Edit #9. | **PASS** (keep) |
| `44:26` | All | Oath formula `if my name will ever again` + `H3069`. | Classic Hebrew negative oath `אִם־יִהְיֶה עוֹד`; `H136+H3069` = `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` exact. | **PASS** (keep) |
| `44:28` | `OAV` | `from me or from them` (`or` vs. MT `וְ`). | MT `מִמֶּנִּי וּמֵהֶם`; standard interrogative disjunctive `וְ` (`mine or theirs`). | **PASS** (keep) |

---

## 3. Itemized Surgical Edits Applied (`2` Replacements)

| # | Ref | Field | Before | After | Source / Stage 1 Basis |
|---:|---|---|---|---|---|
| 1 | **`41:8`** | `literary` | `So he held his hand and left them alive with their brothers.` | `So he stayed his hand and did not put them to death among their brothers.` | Resolves Stage 1 ambiguity (`with their brothers` read as if the slain brothers survived); matches MT `וַיֶּחְדַּל וְלֹא הֱמִיתָם בְּתוֹךְ אֲחֵיהֶם` directly without echoing ESV (`along with their companions`). |
| 2 | **`43:12`** | `dynamic` | `He will fold up Egypt as effortlessly as a shepherd throws his cloak over his shoulders,` | `He will drape Egypt around himself as effortlessly as a shepherd throws his cloak over his shoulders,` | Fixes mixed garment metaphor (`fold up` vs. `throws his cloak over his shoulders`) to honor MT `עָטָה I` (`H5844a`, wrap/drape around oneself) with clean-room originality (avoiding ESV/NIV `wrap ... around himself`). |

---

## 4. Post-Stamp Verification Output

### A. `python pipeline\verify_major_prophets.py JER`
```text
=== JER VERIFICATION ===
Chapters: 52 | Verses: 1364 | auditor_model: 44/52
Divine Name tokens: H3068=712, H3069=14, H3050=0 | OAV YHWH=726, OLV Yahweh=726, ODV Yahweh=726
Poetry: 629 | Sheol: 0/0 | K/Q noted: 124/124 (141 pairs)
Errors (8):
  [ERR] JER 45: missing auditor_model
  [ERR] JER 46: missing auditor_model
  [ERR] JER 47: missing auditor_model
  [ERR] JER 48: missing auditor_model
  [ERR] JER 49: missing auditor_model
  [ERR] JER 50: missing auditor_model
  [ERR] JER 51: missing auditor_model
  [ERR] JER 52: missing auditor_model
```
- **`JER 41–44`: `0` errors, `0` warnings.**

### B. `export_bible.audit_ot_chapter("JER", ch, src, tr)` & Exact Stamp Verification
```text
CH 41: vv=18 | stamp_exact=True | audit=([], [])
CH 42: vv=22 | stamp_exact=True | audit=([], [])
CH 43: vv=13 | stamp_exact=True | audit=([], [])
CH 44: vv=30 | stamp_exact=True | audit=([], [])
Pass 2A edits intact: 9/9
Pass 3 edits intact: 2/2
Word ratios: min=1.00, max=2.89 (all clean)
ALL POST-STAMP ASSERTIONS PASSED!
```
- **Scope:** Only `translations/ot/JER/ch_41.json`–`ch_44.json` and `exports/audit/OT_JER_41_44_pass3.md` were created or modified.
