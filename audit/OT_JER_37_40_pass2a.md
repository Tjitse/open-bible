# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 37–40

> **Scope:** Exegetical, Morphological, Lexical & Apparatus Fidelity Audit (`ch_37.json` – `ch_40.json`, **`83` vv**, **`1,545` WLC/OSHB tokens**).  
> **Governance:** Strictly bound by `CHARTER.md` (v2.0), `data/ot/JER/brief_JER.md`, and `data/ot/glossary_major_prophets.json`.  
> **Primary Witnesses Verified:** WLC/OSHB XML (`sources/morphhb/wlc/Jer.xml` + all 39 OT books for exact frequency counts), **Brown–Driver–Briggs** (`sources/HebrewLexicon/BrownDriverBriggs.xml` + `LexicalIndex.xml`), and **Swete LXX (1909–1930) CSVs** (`sources/LXX-Swete-1930/`, **`MT 37–40` = `Swete Jer.44–47`**).  
> **`auditor_model`:** Preserved as `""` on all four chapters (reserved for Pass 3).

---

## 1. Quantitative & Structural Parity Summary

| Chapter | Vv | WLC Tok | Prose/Poetry | `H3068` (WLC/OAV/OLV/ODV) | `H3069` | `H136` | `H430` | `H6635` | K/Q Pairs | `auditor_model` |
|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|---|
| **37** | 21 | 331 | 21 / 0 | `6 / 6 / 6 / 6` | 0 | 0 | 2 | 0 | 2 (`37:4, 19`) | `""` |
| **38** | 28 | 547 | 28 / 0 | `7 / 7 / 7 / 7` | 0 | 0 | 2 | 1 (`38:17`) | 3 (`38:2, 11, 16 [KwQ]`) | `""` |
| **39** | 18 | 302 | 18 / 0 | `4 / 4 / 4 / 4` | 0 | 0 | 1 | 1 (`39:16`) | 2 (`39:12 [KwQ], 16`) | `""` |
| **40** | 16 | 365 | 16 / 0 | `4 / 4 / 4 / 4` | 0 | 0 | 1 | 0 | 3 (`40:3, 8, 16`) | `""` |
| **Total** | **83** | **1,545** | **83 / 0** | **`21 / 21 / 21 / 21`** | **0** | **0** | **6** | **2** | **10 / 10** | `""` |

### Verified Formatting, Register & Glossary Gates
- **Divine Name & `LORD`:** `21/21/21` exact `YHWH`/`Yahweh`/`Yahweh` parity; `0` all-caps `LORD` in main tiers; `0` `H3069`; `0` `H136`.
- **`H6635` Parity:** `2/2` exact (`38:17` `YHWH God of hosts` / `Yahweh, God of hosts` / `Yahweh, God of armies`; `39:16` `YHWH of hosts` / `Yahweh of hosts` / `Yahweh of armies`).
- **Glossary Locks:** `כֹּה אָמַר יְהוָה` (`37:7; 38:17; 39:16`), `נְאֻם־יְהוָה` (`39:17–18`), `שְׁאֵרִית` (`39:3; 40:11, 15`), `שַׂר`, `שָׁלוֹם`, `נֶפֶשׁ`, `גּוֹלָה`, `מֶלֶךְ`, `נָבִיא` verified across `OAV`/`OLV`/`ODV`.
- **Punctuation & Register:** `0` ASCII straight quotes (`'`/`"`), `100%` chapter-balanced curly double quotes (`“ ”`) across all 4 chapters and all 4 fields, `0` `[...]` in `OLV`/`ODV`, `0` `behold`/`shall`/contractions in `OLV`/`ODV`, `0` stray markdown italics/asterisks in `exegetical_note`, `0` line-break mismatches.

---

## 2. Primary-Source Apparatus & Crux Checks Verified

### A. Ketiv / Qere (`10 / 10` Verified vs. `Jer.xml`)
| Ref | *Ketiv* (`catchWord`) | *Qere* (`x-qere`) | Type | Status |
|---|---|---|---|---|
| `37:4` | `הכליא` | `הַכְּלוּא` (`d/3628`) | Standard | Primary tiers follow Qere; note exact (`2× OT`: `37:4; 52:31`) |
| `37:19` | `ואיו` | `וְאַיֵּה` (`c/346`) | Standard | Primary tiers follow Qere; note exact |
| `38:2` | `יחיה` | `וְחָיָה` (`c/2421`) | Standard | Primary tiers follow Qere (`weqatal`); note exact |
| `38:11` | `הסחבות` | `סְחָבוֹת` (`5499`) | Standard | Primary tiers follow Qere (anarthrous); note exact |
| `38:16` | `את` | *(omitted)* | *Ketiv wĕlōʾ Qere* | Primary tiers follow Qere; note exact |
| `39:12` | `אם` | *(omitted)* | *Ketiv wĕlōʾ Qere* | Primary tiers follow Qere; note exact |
| `39:16` | `מבי` | `מֵבִיא` (`935`) | Standard | Primary tiers follow Qere; WLC `n="v"` vowel note verified |
| `40:3` | `דבר` | `הַדָּבָר` (`d/1697`) | Standard | Primary tiers follow Qere (articular); note exact |
| `40:8` | `עופי` | `עֵיפַי` (`5778`) | Standard | Primary tiers follow Qere (`Ephai`); note exact |
| `40:16` | `תעש` | `תַּעֲשֵׂה` (`6213 a`) | Standard | Primary tiers follow Qere; note exact |

### B. Major Cruces, Special WLC Markings & Structural Tags
- **`37:12` (`לַחֲלִק`):** `חָלַק I H2505a` (`56×` sub-entry OT, sole in `JER`) vs. `חָלַק II H2505b` and Swete `Jer.44:12` `τοῦ ἀγοράσαι ἐκεῖθεν` — verified exact.
- **`38:11–12` (rag terms & armpits):** `בְּלוֹא H1094` (`3× OT`), `סְחָבָה H5499` (`2× OT`), `מֶלַח I H4418` (`2× OT` vs. `מֶלַח II H4417` *salt*), `אַצִּיל H679` (`3× OT`: `Ezek 13:18; 41:8; Jer 38:12`) — verified exact.
- **`39:3` (Babylonian officials):** `נֵרְגַל שַׂר־אֶצֶר H5371` (`3× OT`), hapax `סַמְגַּר־נְבוּ H5562` (`1× OT`), hapax `שַׂר־סְכִים H8310` (`1× OT`), `רַב־סָרִיס H7249` (`3× OT`), `רַב־מָג H7248` (`2× OT`), and Swete `Jer.46:3` `Μαργανασὰρ καὶ Σαμαγὼθ καὶ Ναβουσαχὰρ καὶ Ναβουσαρείς, Ναγαργασνασέρ, Ῥαβαμάθ` — verified exact against Swete CSV.
- **`39:13` (sole `x-small` letter in `JER`):** Verified in raw `Jer.xml`: `<w lemma="c/5021">וּ/נְבֽוּשַׁזְבָּ<seg type="x-small">ן֙</seg></w><note n="6">Small letter(s)...</note>` — exact!
- **`40:5` (parenthetical crux):** `וְעוֹדֶנּוּ לֹא־יָשׁוּב וְשֻׁבָה` — verified; `OAV` tightened (see Edit #6 below).
- **Masoretic `petuchah`/`setumah`/`paseq`/notes:** Every single `x-pe`, `x-samekh` (incl. `Jer 36:32` closing `x-samekh` and `38:28` internal `x-samekh` + closing `x-pe`), `x-paseq` (`37:7, 9; 38:4 [2×], 6, 11, 20; 39:4; 40:1, 7, 8, 11, 14`), `n="c"` (`37:7; 40:14`), `n="1"` (`39:9`), `n="6"` (`39:13`), and `n="v"` (`39:16`) verified 100% against `Jer.xml`.
- **Swete LXX (`Jer.44–47` CSV):** Verified **all `83` verses** directly against `00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv`: **`MT 39:4–13` (`10` vv)** confirmed 100% empty in `Jer.46:4–13`; **`MT 38:28`** closing bridge clause confirmed absent in `Jer.45:28`. One minor phrasing inaccuracy fixed at `38:8` (Edit #2 below).
- **OSHB `morphhb` auto-tagging notes:** Confirmed notes correctly override ambiguous/mis-tagged forms at `38:23` (`תִּשְׂרֹף`, OSHB `3fs` → grammatically `2ms` with `אֶת־הָעִיר`), `38:25` (`אִתָּךְ`, OSHB `2fs` → pausal `2ms`), and `38:27` (`מִמֶּנּוּ`, OSHB `1cp` → `3ms`).
- **BDB `mod=` check:** Confirmed every Roman-numeral BDB claim across all 4 chapters directly against `BrownDriverBriggs.xml` (`m.cd.aa..m.ce.aa`, `p.di/dj`, `r.bk..bm`, `l.bh/bi`, `n.fq`, `h.da/db`, `b.ci`, `s.ct`, `h.dz`, `h.fa/fb`, `h.af/ag`, `k.az`, `t.dq/dr`, `m.ca/cb`, `h.cd`, `j.av`, `p.cu..cw`, `o.am`, `h.gk/gl`, `p.fe`, `h.gh`, `n.cw/cx`, `t.ae`, `j.ef`, `p.ck`, `v.fj`, `b.bi`, `t.bm`, `q.ea/eb`, `r.df`, `d.bo`, `t.ai/aj`, `a.dy`, `q.aq/ar`). Only `39:6` (`שָׁחַט I`) needed correction (Edit #5a below). *(Note: `m.cd.ae` `מָלַךְ` *be/become king* carries `mod="II"` in BDB XML while sitting under root `m.cd.aa` `I. מלך`, distinct from `m.ce.aa` `II. מָלַךְ` *counsel*; `37:1` retained as accurate to BDB's root distinction.)*

---

## 3. Itemized Surgical Edits Applied (`8` Replacements Across `4` Files)

| # | Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | **`37:9`** | `exegetical_note` | `נָשָׁא II H5377, 15× OT, 6× in Jeremiah` | `נָשָׁא II H5377, 16× OT [15× Ketiv + Ps 55:16 Qere יַשִּׁי], 6× in Jeremiah` | WLC XML corpus count (`Ps 55:16` has K `ישימות` / Q `יַשִּׁי מָוֶת`) |
| 2 | **`38:8`** | `exegetical_note` | `(Swete LXX Jer.45:8 condenses to καὶ ἐξῆλθεν πρὸς αὐτόν ‘and he went out to him’).` | `(Swete LXX Jer.45:8 condenses the opening clause to καὶ ἐξῆλθεν πρὸς αὐτόν ‘and he went out to him’, omitting מִבֵּית הַמֶּלֶךְ).` | Swete CSV `Jer.45:8` retains `καὶ ἐλάλησεν πρὸς τὸν βασιλέα καὶ εἶπεν` |
| 3 | **`38:23`** | `exegetical_note` | `(2ms causative responsibility:` | `(tagged 3fs in OSHB morphhb, but grammatically 2ms causative responsibility:` | `Jer.xml` tags `תִּשְׂרֹף` as `HVqi3fs` despite direct object `אֶת־הָעִיר` |
| 4 | **`39:4`** | `exegetical_note` | `; cf. 2 Kgs 25:4 plural וַיֵּלְכוּ)` | `; cf. Jer 52:7 plural וַיֵּלְכוּ; 2 Kgs 25:4 reads singular וַיֵּלֶךְ)` | WLC XML: `2 Kgs 25:4` = `וַיֵּלֶךְ` (`3ms`); `Jer 52:7` = `וַיֵּלְכוּ` (`3mp`) |
| 5a | **`39:6`** | `exegetical_note` | `BDB שָׁחַט I H7819a ‘slaughter’` | `BDB שָׁחַט H7819a ‘slaughter’` | `BrownDriverBriggs.xml` `v.ci.aa` has no Roman numeral `I` / homonym `II` |
| 5b | **`39:6`** | `exegetical_note` | `parallel 2 Kgs 25:7 omits the nobles, though Jer 52:10 includes them` | `parallel 2 Kgs 25:7 omits the nobles, while Jer 52:10 lists כָּל־שָׂרֵי יְהוּדָה ‘all the officials of Judah’` | WLC XML `Jer 52:10` reads `שָׂרֵי` (*officials*), not `חֹרֵי` (*nobles*) |
| 6 | **`40:5`** | `analytical` | `[he said]: “Or return to Gedaliah` | `[he said]: “Return to Gedaliah` | `Jer.xml`: no Hebrew `אוֹ` before `וְשֻׁבָה` (`HC/Vqv2ms/Sh`) |
| 7 | **`40:12`** | `exegetical_note` | `נָדַח H5080, 51× OT, 18× in Jeremiah` | `נָדַח H5080, 52× OT [51× Ketiv + 2 Kgs 17:21 Qere וַיַּדַּח], 18× in Jeremiah` | WLC XML corpus count (`2 Kgs 17:21` has K `וידא` / Q `וַיַּדַּח`) |

*(All other WLC/OSHB word-frequency counts, hapax claims, `Jer 42:7` next-oracle check, and Swete `Jer.44–47` citations passed 100% verbatim.)*

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)`:**
  - `CH 37`: `auditor_model=''` | `vv=21` | `([], [])` — **0 errors, 0 warnings**
  - `CH 38`: `auditor_model=''` | `vv=28` | `([], [])` — **0 errors, 0 warnings**
  - `CH 39`: `auditor_model=''` | `vv=18` | `([], [])` — **0 errors, 0 warnings**
  - `CH 40`: `auditor_model=''` | `vv=16` | `([], [])` — **0 errors, 0 warnings**
- **`pipeline/verify_major_prophets.py JER` (filtered to `JER 37–40`):**
  - **0 errors, 0 warnings**, except the **4 expected** `[ERR] JER 37..40: missing auditor_model` notices.
- **Scope:** Only `translations/ot/JER/ch_37.json`–`ch_40.json` and `exports/audit/OT_JER_37_40_pass2a.md` were created or modified.
