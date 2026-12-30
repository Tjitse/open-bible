# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — Joshua 9–11 (`JOS 9–11`)

- **Audit Scope:** `json/ot/JOS/ch_09.json`–`ch_11.json` (**93 verses**, **1,589 WLC/OSHB tokens**)
- **Base Authorities:** `CHARTER.md` v2.0, WLC/OSHB (`data/ot/JOS/ch_09..11.json`), Swete Septuagint (`B` base), `brief_JOS.md`, `glossary_historical.json` (**183 locked entries**), `OT_JOS_09_11_fidelity_audit.md` (Pass 2A), and `OT_JOS_09_11_literary_audit.md` (Pass 2B)
- **Stage 1 Blind Scratch File:** `<local-path>` *(completed strictly from `OLV`, `ODV`, verse numbers, and `is_poetry` alone — zero access to Hebrew, `OAV`, notes, briefs, or prior audits)*
- **Final `auditor_model` Stamp (`ch_09.json`–`ch_11.json`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Automated Gate Result:** `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` → **`0 errors, 0 warnings`** on **`ch_09`**, **`ch_10`**, and **`ch_11`**
- **Surgical Edits Applied (Pass 3):** **13** source-verified edits (`ch_09.json`: **5** `ODV`; `ch_10.json`: **5** `ODV`; `ch_11.json`: **2** `OLV`, **1** `ODV`; **`0`** changes to `OAV` or `exegetical_note`)

---

## 1. Final Quantitative & Hard-Lock Verification Matrix

| Ch | Verses | Tokens | `H3068` (`OAV`/`OLV`/`ODV`) | `LORD` / Cross-Tier | K/Q (`9:7`) | Poetry Lock (`OAV/OLV/ODV`) | Non-Poetry `\n` | `OLV` / `ODV` Ratio Min–Max | Curly Balance (4 fields) | ASCII Quotes / `OLV/ODV` `[...]` / Stray `*`/`_` | `ODV` `shall` / Contr. | Gate |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`9`** | 27 | 414 | **6** (`6/6/6`) | **0 / 0** | 1 vv / **2 pairs** | 0 vv | **0** | `1.29–2.27` / `1.24–2.50` | `[]` | **0 / 0 / 0** | **0 / 0** | **`0 err, 0 warn`** |
| **`10`** | 43 | 766 | **13** (`13/13/13`) | **0 / 0** | 0 | **2 vv** (`10:12`: `3/3/3`; `10:13`: `4/4/4`) | **0** | `1.04–2.13` / `1.00–2.17` | `[]` | **0 / 0 / 0** | **0 / 0** | **`0 err, 0 warn`** |
| **`11`** | 23 | 409 | **9** (`9/9/9`) | **0 / 0** | 0 | 0 vv | **0** | `1.22–2.23` / `1.14–2.58` | `[]` | **0 / 0 / 0** | **0 / 0** | **`0 err, 0 warn`** |
| **TOTAL** | **93** | **1,589** | **28 (`28/28/28`)** | **0 / 0** | **1 vv / 2 pairs** | **2 vv (`91` prose)** | **0** | **`1.00–2.58`** | **`100%` balanced** | **0 / 0 / 0** | **0 / 0** | **`0 err, 0 warn`** |

### Pass 2A & Pass 2B Hard-Lock Preservation Checks
| Lock / Check | Requirement | Result |
| :--- | :--- | :---: |
| **`JOS 9:4` `exegetical_note`** | Contains `tsade + tav → tsade + teth` | **PASS** |
| **`JOS 9:7` K/Q note** | Follows *Qere* (both pairs) and documents both `Ketiv` and `Qere` in note | **PASS** |
| **`JOS 9:10` `exegetical_note`** | Contains Swete LXX `9:16` reading `βασιλεῖ τῶν Ἀμορραίων` | **PASS** |
| **`JOS 10:12` poetry & L1** | `is_poetry: true`, exact **`3/3/3`** lines; Pass 2A `OLV` L1 preserved verbatim | **PASS** |
| **`JOS 10:13` poetry & L4** | `is_poetry: true`, exact **`4/4/4`** lines; Pass 2A `ODV` L4 preserved verbatim | **PASS** |
| **`JOS 10:15 == 10:43` doublet** | Verbatim exact equality across `OAV`, `OLV`, and `ODV` | **PASS** (`3/3` tiers) |
| **All other `91` verses** | `is_poetry: false`, `0` `\n` line breaks | **PASS** (`91/91`) |
| **`auditor_model` stamp** | Exact string in `ch_09.json`, `ch_10.json`, `ch_11.json` | **PASS** (`3/3`) |

---

## 2. Itemized Surgical Edits Applied in Pass 3 (13 Edits)

Every edit below was triggered directly by a **Stage 1 blind flag** and confirmed against the **WLC/OSHB Hebrew source** in Stage 2:

| # | Ref | Tier | Original | Edited | Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | **`9:1`** | `ODV` | `opposite Lebanon, including the Hittites,` | `opposite Lebanon: the Hittites,` | WLC places the six gentilic nouns directly in apposition to `כָּל־הַמְּלָכִים` (no partitive `מִן`). Removed misleading `including`. |
| 2 | **`9:5`** | `ODV` | `faded, frayed clothes;` | `threadbare clothes;` | WLC has a single adjective `בָּלוֹת` (`worn-out`) on `וּשְׂלָמוֹת`; removed unsupported extra adjective `faded` while preserving crisp, original diction. |
| 3 | **`9:16`** | `ODV` | `living right beside them.` | `living right among them.` | Restores WLC `וּבְקִרְבּוֹ הֵם יֹשְׁבִים` (*in its midst*, echoing `9:7, 9:22, 10:1`), correcting the spatial drift of `beside them`. |
| 4 | **`9:24`** | `ODV` | `and clear away everyone living in it` | `and destroy everyone living in it` | Restores full semantic weight of Hiphil `וּלְהַשְׁמִיד` (`שָׁמַד`, *destroy/wipe out*), replacing euphemistic `clear away`. |
| 5 | **`9:25`** | `ODV` | `We put ourselves in your hands now; decide whatever you judge to be good and right for us.”` | `We are in your hands now; do with us whatever you judge to be good and right.”` | Aligns faithfully to `הִנְנוּ בְיָדֶךָ` (*here we are in your hand*) and repeated active verb `לַעֲשׂוֹת לָנוּ עֲשֵׂה` (*do with us*), removing the softened `decide` and voluntary-agency phrasing. |
| 6 | **`10:1`** | `ODV` | `were living safely among them.` | `were living among them.` | Removes unattested `safely` (WLC reads simply `וַיִּהְיוּ בְּקִרְבָּם`; no `בֶּטַח` present). |
| 7 | **`10:2`** | `ODV` | `and defended entirely by mighty warriors.` | `and every man in it was a mighty warrior.` | Restores exact WLC predication `וְכָל־אֲנָשֶׁיהָ גִּבֹּרִים` (keeping locked `H1368` `mighty warrior`) without narrowing to military-garrison phrasing. |
| 8 | **`10:14`** | `ODV` | `when Yahweh actually answered a human voice. Beyond doubt, Yahweh was doing battle for Israel.` | `when Yahweh actually answered a human voice—because Yahweh himself was fighting on Israel’s side.` | Replaces invented epistemic intensifier `Beyond doubt` with the actual causal conjunction `כִּי` (`because`), preserving clean-room originality and exact `13/13/13` `H3068` count. |
| 9 | **`10:16`** | `ODV` | `taken refuge in a cave at Makkedah.` | `taken refuge in the cave at Makkedah.` | Restores the Hebrew definite article on `בַמְּעָרָה` (*in the cave*), matching `OLV`, `OAV`, and the `10:16` `exegetical_note`. |
| 10 | **`10:19`** | `ODV` | `escape into their fortified towns,` | `escape into their towns,` | Removes premature modifier `fortified` (WLC `10:19` reads unqualified `עָרֵיהֶם`; `fortified cities` `עָרֵי הַמִּבְצָר` enters at `10:20`). |
| 11 | **`11:10`** | `OLV` | `Then Joshua doubled back, seized Hazor,` | `At that time Joshua doubled back, seized Hazor,` | **Key blind-read catch:** restores Hebrew temporal phrase `בָּעֵת הַהִיא` (*at that time*), which had been compressed to `Then` in `OLV`. |
| 12 | **`11:13`** | `ODV` | `built on their fortified mounds,` | `built on their mounds,` | Removes unattested `fortified` (WLC reads `עַל־תִּלָּם`, referring strictly to layered archaeological settlement tells/mounds). |
| 13 | **`11:21`** | `OLV` | `During that season Joshua came` | `At that time Joshua came` | Harmonizes `בָּעֵת הַהִיא` consistently with `11:10` `OLV`, removing the slightly calendar-bound `season`. |

---

## 3. Stage 1 Blind Flags Adjudicated & Intentionally Retained (No Edit Needed)

| Ref(s) | Stage 1 Flag | Source Reconciliation & Disposition |
| :--- | :--- | :--- |
| **`9:4`** | `posing as envoys` (`וַיִּצְטַיָּרוּ`) | Confirmed WLC MT `H6737` (hapax Hithpael); `exegetical_note` transparently documents `ד/ר` variant `provisioned themselves` (Swete LXX `9:10`). Retained. |
| **`9:7`** | Sg./pl. on `answered` / `make covenant` | Double K/Q hard lock (`ויאמרו`/`וַיֹּאמֶר`, `אכרות`/`אֶכְרָת`). `OAV` retains corporate sg. literally; `OLV`/`ODV` naturalize collective `אִישׁ־יִשְׂרָאֵל` to English plural; documented in note. Retained. |
| **`9:9`** | `name` vs `reputation`; omitted `for` | Dynamic rendering `reputation` fits immediately following `שָׁמְעוֹ` (*news about him*). `OLV` omission of `For` reflects Pass 2B clean-room break from ESV `For we have heard a report of him`. Retained. |
| **`9:12–13`** | `flaky with crumbs`; `worn completely through` | Idiomatic dynamic vividness for `נִקֻּדִים` and Gibeonite exaggeration of `בָּלוּ`. Retained. |
| **`9:14`** | `The men` antecedent in `OLV` | Preserves deliberate Hebrew ambiguity (`הָאֲנָשִׁים`); `ODV` clarifies `the food the envoys brought`. Retained. |
| **`9:17`** | `four` added in `ODV` | Accurate count of the 4 named Hivite towns. Retained. |
| **`9:18`** | `in the name of Yahweh` in `ODV` | Accurate dynamic English idiom for covenant oath `בַּיהוָה` (cf. `9:19` `by Yahweh`). Retained. |
| **`9:20`** | `divine wrath` in `ODV` | Accurate theological clarification of unspecified oath-curse `קֶצֶף`. Retained. |
| **`9:21, 23, 27`** | `bearers of water` vs `drawers of water` (`שָׁאַב`) | **Deliberate Pass 2B clean-room motif lock:** Avoids verbatim 6-word KJV/ESV/NKJV string (`hewers/cutters of wood and drawers of water`) and NIV (`woodcutters and water carriers`). `OAV` and `9:21` `exegetical_note` preserve exact lexical gloss `drawers of water` (`שָׁאַב`, `H7579`). Retained. |
| **`9:23`** | `never shall` in `OLV` | `CHARTER.md` restricts `shall` in `ODV` only (`0` in `ODV`); solemn curse register in `OLV` is appropriate. Retained. |
| **`9:27`** | `would choose` (`OLV`) vs `chooses` (`ODV`) | Hebrew imperfect `יִבְחָר` validly supports prospective (`OLV`, Joshua’s vantage) and timeless/present (`ODV`, narrator’s vantage). Retained. |
| **`10:10`** | Subject of 4 verbs | All four verbs in WLC are 3ms (`וַיְהֻמֵּם... וַיַּכֵּם... וַיִּרְדְּפֵם... וַיַּכֵּם`) with Yahweh as grammatical subject. Retained. |
| **`10:11`** | `stones` vs `hailstones` | `OLV` faithfully mirrors WLC (`אֲבָנִים גְּדֹלוֹת` → `אַבְנֵי הַבָּרָד`); `ODV` naturally harmonizes to `hailstones`. Retained. |
| **`10:15, 43`** | Check `עִמּוֹ` (*with him*) | `together with all Israel` (`OLV`) and `and the whole Israelite force` (`ODV`) faithfully express `וְכָל־יִשְׂרָאֵל עִמּוֹ`. Exact doublet locked (`True/True/True`). Retained. |
| **`10:20`** | `few` survivors | Contextually natural implication after `עַד־תֻּמָּם` (*until they were consumed*); `OAV` leaves unqualified. Retained. |
| **`10:25`** | `his officers` in `ODV` | Direct antecedent is `קְצִינֵי אַנְשֵׁי הַמִּלְחָמָה` (`military commanders`) in `10:24`. Retained. |
| **`10:27`** | `they stay` in `OLV` | Refers cleanly to nearest plural subject `Massive stones`. Retained. |
| **`10:41–42`** | `subdued the region`; `in a single stroke` | Valid dynamic compression for `וַיַּכֵּם` across border summary (`10:41`) and idiom `פַּעַם אֶחָת` (`10:42`). Retained. |
| **`11:8`** | `northwest` compass gloss in `ODV` | Geographically exact from Waters of Merom (Lake Huleh) toward Great Sidon and coastal Misrephoth-mayim. Retained. |
| **`11:19`** | Passive `were taken` (`OLV`) vs active (`ODV`) | Both accurately capture indefinite/corporate 3mp `לָקְחוּ`. Retained. |
| **`11:20`** | Passive (`OLV`) vs active `he might destroy` (`ODV`) | WLC infinitive constructs (`לְהַחֲרִימָם`, `לְהַשְׁמִידָם`) leave subject unexpressed; `OLV` keeps syntactic ambiguity while `ODV` highlights ultimate divine agency governed by `מֵאֵת יְהוָה הָיְתָה`. Retained. |
| **`11:23`** | `promised`, `at last` (`ODV`); `distributed` (`OLV`) | Clean, natural dynamic renderings of `דִּבֶּר` and `שָׁקְטָה` concluding Part I of Joshua without commercial echo. Retained. |

---

## 4. Final Automated Gate Output

```text
Saved ch_09.json with 5 edits and stamped auditor_model.
Saved ch_10.json with 5 edits and stamped auditor_model.
Saved ch_11.json with 3 edits and stamped auditor_model.

--- RUNNING FINAL VERIFICATION GATE ---
JOS ch_09: 0 errors, 0 warnings | auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  H3068 OAV/OLV/ODV=6/6/6 | LORD=0 | cross=0/0
  ascii_q=0 | single_br_OLV/ODV=0 | odv_shall=0 | odv_contr=0 | stray_md=0
  poetry=[] | non_poetry_nl=[]
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []
JOS ch_10: 0 errors, 0 warnings | auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  H3068 OAV/OLV/ODV=13/13/13 | LORD=0 | cross=0/0
  ascii_q=0 | single_br_OLV/ODV=0 | odv_shall=0 | odv_contr=0 | stray_md=0
  poetry=[(12, 3, 3, 3), (13, 4, 4, 4)] | non_poetry_nl=[]
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []
JOS ch_11: 0 errors, 0 warnings | auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  H3068 OAV/OLV/ODV=9/9/9 | LORD=0 | cross=0/0
  ascii_q=0 | single_br_OLV/ODV=0 | odv_shall=0 | odv_contr=0 | stray_md=0
  poetry=[] | non_poetry_nl=[]
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []

--- HARD LOCK CHECKS ---
TOTAL H3068 OAV/OLV/ODV: 28/28/28
9:4 note → check: True
9:7 K/Q note check: True
9:10 note LXX check: True
10:12 OLV L1 check: True
10:13 ODV L4 check: True
10:15==10:43 OAV: True
10:15==10:43 OLV: True
10:15==10:43 ODV: True
```

**Status:** **PASS 3 COMPLETE & SIGNED OFF — Joshua 9–11 (`JOS 9–11`) APPROVED FOR PUBLICATION.**
