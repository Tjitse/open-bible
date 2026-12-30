# Pass 2A Audit Report — Ezekiel (`EZK`) Chapters 5–8

**Scope:** `json/ot/EZK/ch_05.json` – `ch_08.json` (`76` verses: `50` prose, `26` poetic [`7:2–27`])
**Governance:** `CHARTER.md` (v2.0) | `data\ot\EZK\brief_EZK.md` | `data\ot\glossary_major_prophets.json`
**`auditor_model`:** Preserved untouched as `""` on all four chapters (reserved for Pass 3).

---

## 1. Quantitative Verification Summary

| Check | Expected | Verified | Status |
|---|---:|---:|---|
| Verses audited (`ch 5–8`) | `76` | `76` (`ch 5`: 17, `ch 6`: 14, `ch 7`: 27, `ch 8`: 18) | PASS |
| Prose / Poetry split | `50` prose / `26` poetic (`7:2–27`) | `50` prose / `26` poetic (`7:2–27`), exact `\n` line parity | PASS |
| Divine Name (`H3068` / `H3069`) | `29/29/29` (`H3068=19`, `H3069=10` compound `אֲדֹנָי יְהוִה`) | `OAV YHWH=29` (`10` `Lord YHWH`), `OLV Yahweh=29` (`10` `Lord Yahweh`), `ODV Yahweh=29` (`10` `Sovereign Yahweh`), `0` `LORD` | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `9` vocative | `9/9` (`son of man` lowercase in `OAV`/`OLV`, `mortal` in `ODV`; `0` capitalized `Son of Man`) | PASS |
| Masoretic *Ketiv/Qere* | `4` pairs (`6:3`, `7:2`, `7:21`, `8:6`) | `4/4` noted & primary tiers follow *Qere* | PASS |
| Masoretic `x-pe` / `x-samekh` / `x-paseq` | Exact WLC match (`Ezek.xml`) | `7` `x-pe`, `5` `x-samekh`, `7` `x-paseq` — `0` mismatches | PASS |
| Swete `Eze` CSV (`00`/`01` CSVs) | `76/76` normalized `data/` match; `7:3–9` transposition | `0` `data/` diffs; `94/94` Greek phrases in `exegetical_note` verified exact; `MT 7:3–5 ↔ Eze.7:7–9` & `MT 7:6–9 ↔ Eze.7:3–6` confirmed | PASS |
| NT citations (`SR.tsv`) | `Matt 24:21`, `1 Cor 7:30` | Both verified directly against `sources/SR/SR.tsv` (`40024021`, `46007030`) | PASS |
| Glossary locks (`glossary_major_prophets.json`) | `100%` | `0` remaining fails (fixed `6:13` `ODV` `pleasing aroma` per #127) | PASS |
| Charter typography & formatting | `0` ASCII quotes, `0` `[...]` in `OLV`/`ODV`, `0` stray italics, balanced curly quotes | `0` violations | PASS |
| Hapax & OT/EZK counts (`sources/morphhb/wlc/*.xml`) | Exact WLC corpus match | All verified (see §2) | PASS |
| **Total surgical edits applied** | — | **`20` edits** (`ch 5`: 6, `ch 6`: 2, `ch 7`: 8, `ch 8`: 4) | DONE |

---

## 2. Corpus & Apparatus Spot-Checks Verified Against Primary Files

- **OT Hapax legomena (`1×` across all 39 WLC XML files):** `H1532` (`גַּלָּב`, `5:1`), `H1995 b` (`הֲמָנְכֶם`, `5:7`), `H1422` (`גְדוּפָה`, `5:15`), `H1689` (`דִּבְלָה`, `6:14`), `H1906` (`הֵד`, `7:7`), `H1991` (`מֶהֱמֵהֶם`, `7:11`), `H5089` (`נֹהַּ`, `7:11`), `H8619` (`תָּקוֹעַ`, `7:14`), `H7569` (`רַתּוֹק`, `7:23`), `H7089` (`קְפָדָה`, `7:25`), `H872` (`בִּאָה`, `8:5`), `H6282 b` (`עֲתַר`, `8:11`, BDB `עָתָר` II), `H8542` (`תַּמּוּז`, `8:14`).
- **Key OT / EZK frequencies (`WLC XML`):** `H1544` (`גִּלּוּלִים`) = `39/48`; `H1943` (`הֹוָה`) = `3` (`Ezek 7:26` bis, `Isa 47:11`); `H2096` (`זֹהַר`) = `2` (`Ezek 8:2`, `Dan 12:3`); `H2830` (`חַשְׁמַל`) = `3` (`Ezek 1:4, 27; 8:2`); `H4730` (`מִקְטֶרֶת`) = `2` (`Ezek 8:11`, `2 Chr 26:19`); `H6843` (`צְפִירָה`) = `3` (`Ezek 7:7, 10; Isa 28:5`); `אַדְמַת יִשְׂרָאֵל` = `17` (exclusive to EZK); `מִכְשׁוֹל עֲוֺנָם` = `6` (`7:19; 14:3, 4, 7; 18:30; 44:12`); `חַי־אָנִי` = `16` (`14×` with `נְאֻם אֲדֹנָי יְהוִה`, `2×` without at `17:19; 33:27`); recognition formula = `68` (`58` exact `ידע+כי+אני+יהוה` + `10` variants with `אֲדֹנָי יְהוִה` or intervening subject).
- **Swete `Eze` `7:3–9` transposition (verified directly in CSV):**
  - `MT 7:3` ↔ `Eze.7:7`; `MT 7:4` ↔ `Eze.7:8`; `MT 7:5` ↔ `Eze.7:9` (`Διότι τάδε λέγει Κύριος`)
  - `MT 7:6` ↔ `Eze.7:3` (`ἥκει τὸ πέρας`); `MT 7:7` ↔ `Eze.7:4`; `MT 7:8` ↔ `Eze.7:5`; `MT 7:9` ↔ `Eze.7:6`
- **Key cruces verified:** `5:11` (`אֶגְרַע`, `H1639`), `6:9` (`נִשְׁבַּרְתִּי אֶת־לִבָּם`), `6:14` (`דִּבְלָתָה`), `7:6–11`, `7:22` (`צְפוּנִי`), `7:24` (`מְקַדְשֵׁיהֶם` lacking *dagesh forte* in WLC), `8:2` (`אֵשׁ` vs LXX `אִישׁ`), `8:14` (`הַתַּמּוּז`), `8:16` (`מִשְׁתַּחֲוִיתֶם`, `25` vs LXX `20`), `8:17` (*Tiqqune Soferim* `אֶל־אַפָּם` ← `אֶל־אַפִּי`).

---

## 3. Itemized Surgical Edits Applied (`20` Edits)

### `ch_05.json` (`6` edits)
1. **`5:2` `exegetical_note`:** Replaced inaccurate `cites ... Lev 26:33 verbatim` with `echoes ... Lev 26:33 closely (וַהֲרִיקֹתִי אַחֲרֵיכֶם חָרֶב, with 1cs weqatal and 2mp suffix)`.
2. **`5:3` `exegetical_note`:** Corrected BDB homonym error (`צוּר II H6696` covers **both** ‘bind’ [`5:3`] and ‘besiege’ [`4:3`], per `BrownDriverBriggs.xml` `r.bk.aa`; `צוּר I` is the noun ‘rock’, `H6697` — NOT ‘besiege’).
3. **`5:6` `exegetical_note`:** Replaced inaccurate `echoes Lev 26:15, 43 verbatim` with `echoes Lev 26:15, 43 closely`.
4. **`5:8` `exegetical_note`:** Clarified `21:8 [EV 21:3]` and distinguished `עָלַיִךְ/עָלֶיךָ` (`13:8; 26:3; 28:22; 29:3`) from `אֶל` (`21:8 [EV 21:3]; 35:3; 38:3`).
5. **`5:11` `literary`:** Changed `I myself will cut you down;` (which reflected minority ms variant `אֶגְדַּע`) to `I myself will withdraw from you;` (matching MT `אֶגְרַע`, `H1639`).
6. **`5:11` `exegetical_note`:** Specified `חַי־אָנִי` occurs `16×` (`14×` with `נְאֻם אֲדֹנָי יְהוִה`, `2×` without `נְאֻם` at `17:19; 33:27`).

### `ch_06.json` (`2` edits)
7. **`6:2` `exegetical_note`:** Refined `שִׂים פָּנֶיךָ` cross-refs: `21:7 [EV 21:2]` (with `אֶל`), `29:2; 35:2` (with `עַל`), and `21:2 [EV 20:46]` (with `דֶּרֶךְ`).
8. **`6:13` `dynamic`:** Changed `pleasing incense` → `pleasing aroma` to preserve Glossary #127 lock for `רֵיחַ נִיחֹחַ` (`H7381+H5207`).

### `ch_07.json` (`8` edits)
9. **`7:6` `exegetical_note`:** Fixed word-count error: `ἥκει τὸ πέρας` is **three words**, not `two words`.
10. **`7:9` `exegetical_note`:** Changed `corresponds verbatim to Swete LXX 7:6` → `corresponds directly to Swete LXX 7:6` (Hebrew→Greek comparison; Greek shifts `2mp`→`2sg` and adds `εἰμι`).
11. **`7:10` `exegetical_note`:** Added EV versification `Num 17:23 [EV 17:8]` (verified in `VerseMap.xml`).
12. **`7:12` `exegetical_note`:** **Fixed factual error:** MT `7:13` reads **`חָזוֹן`** (`H2377`, ‘vision’), **not** `חָרוֹן` (`H2740`, ‘burning wrath’); only `v. 12` and `v. 14` (`חֲרוֹנִי`) have `חָרוֹן`.
13. **`7:18` `exegetical_note`:** Added EV versification `Ps 55:6 [EV 55:5]` (verified in `VerseMap.xml`).
14. **`7:21` `exegetical_note`:** Added BDB Roman numeral `III` to `חָלַל III H2490` (`h.ct.aa`).
15. **`7:23` `exegetical_note`:** Distinguished cognate forms `רַתּוּקוֹת` [Qere, `H7572`] in `1 Kgs 6:21` and `רְתֻקוֹת` [`H7577`] in `Isa 40:19`.
16. **`7:24` `exegetical_note`:** Noted exact WLC pointing `מְקַֽדְשֵׁיהֶם` (lacking *dagesh forte* in *dalet*, though resembling a Piel participle `√קדשׁ H6942`).

### `ch_08.json` (`4` edits)
17. **`8:3` `exegetical_note`:** **Fixed BDB homonym error:** removed nonexistent `קָנָא II`; clarified that `הַמַּקְנֶה` functions as Hiphil `קָנָא` (`H7065`, ‘provoke to jealousy’) spelled with a *lamed-he* ending like `קָנָה I` (`H7069`, ‘get, acquire, buy’), explaining OSHB’s `H7069` tag and Swete LXX’s `τοῦ κτωμένου`.
18. **`8:11` `exegetical_note`:** Specified BDB homonym `עָתָר II` (`H6282`, ‘odour of incense’), distinct from `עָתָר I` (‘suppliant’, `Zeph 3:10`).
19. **`8:12` `exegetical_note`:** Fixed inaccurate `echoed verbatim in 9:9` → `echoed closely—with clauses reversed and without אֹתָנוּ—in 9:9`.
20. **`8:18` `analytical`:** Changed `Therefore even I also will act [do] in fury;` → `And even I also will act [do] in fury;` to preserve literal Hebrew `וְגַם` in `OAV` (`OLV`/`ODV` retain idiomatic `Therefore`).

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch 5..8`):**
  - `ch 05`: `0` errors, `0` warnings
  - `ch 06`: `0` errors, `0` warnings
  - `ch 07`: `0` errors, `0` warnings
  - `ch 08`: `0` errors, `0` warnings
- **`verify_major_prophets.py EZK` (filtered to `ch 5..8`):**
  - `EZK 5: missing auditor_model` *(expected — Pass 3 stamps)*
  - `EZK 6: missing auditor_model` *(expected — Pass 3 stamps)*
  - `EZK 7: missing auditor_model` *(expected — Pass 3 stamps)*
  - `EZK 8: missing auditor_model` *(expected — Pass 3 stamps)*
  - Zero other errors or warnings on `ch 5–8`.
- **Charter v2.0 & schema audit (`ch 5..8`):** `vv=76` (`prose=50`, `poetry=26`), `DN={'OAV_YHWH': 29, 'OLV_Yahweh': 29, 'ODV_Yahweh': 29}`, `issues=0`.
