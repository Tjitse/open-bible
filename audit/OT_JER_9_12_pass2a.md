# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 9–12

- **Scope:** `translations/ot/JER/ch_09.json` – `ch_12.json` (`90` verses: `25 + 25 + 23 + 17`)
- **Pass:** 2A (Exegetical, Morphological, Lexical & Apparatus Fidelity)
- **Charter:** `CHARTER.md` (v2.0) — `auditor_model` intentionally preserved as `""` on all 4 chapters (Pass 3 stamps it).
- **Primary Sources Verified:**
  - `sources/morphhb/wlc/Jer.xml` (plus `Ps.xml`, `Deut.xml`, `Ezra.xml`, `Hos.xml`, `Ezek.xml`, and full WLC OT corpus for frequency/hapax checks)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml` (BDB Roman-numeral `mod=` verification)
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (direct CSV verification across `Jer.9:1–12:17`, accounting for `MT 9:1–25 = LXX 9:2–26` and `10:6–8, 10`, `11:7` empty slots)
  - `sources/SR/SR.tsv` (`1 Cor 1:31`, `2 Cor 10:17`)
  - Qumran bounds verification for **`4Q71 (4QJerᵇ)`** (`Jer 9:22–10:21`, lacking `10:6–8, 10` and placing `10:9` between `10:5a` and `10:5b`)

---

## 1. Summary of Quantitative Checks (`ch 9–12`)

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `4` / `90` (`25, 25, 23, 17`) | `4` / `90` | PASS |
| `auditor_model` | `""` on all `4` chapters | `""` on all `4` | PASS |
| Divine Name `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `43 / 43 / 43` (`ch9: 14, ch10: 9, ch11: 13, ch12: 7`) | `43 / 43 / 43` (`H3069=0, H136=0, H3050=0`) | PASS |
| Ketiv/Qere pairs | `3 / 3` (`9:7`, `10:13`, `10:17`) | `3 / 3` primary tiers follow Qere; both K/Q noted | PASS |
| Aramaic (`10:11`) | `1` v / `15` tokens (`100%` Aramaic; sole `H426` in JER) | `15/15` tokens & morph verified (`H778`, `H772`, `H426`, `H429`, `H5648`, `H7`) | PASS |
| Glossary locks (`יְהוָה צְבָאוֹת`, `נְאֻם־יְהוָה`, `כֹּה אָמַר יְהוָה`) | 100% consistent across 3 tiers | `100%` verified (`hosts`/`hosts`/`armies`, `declaration of YHWH`/`declares Yahweh`, `Thus says`/`This is what`) | PASS |
| Line parity / Typography / Register | `0` parity breaks, `0` ASCII quotes, `0` `[...]` in OLV/ODV, `0` `LORD`, `0` `behold`/`shall`/contractions in OLV/ODV, `0` markdown `*`/`_` in notes | All `0` | PASS |
| `word_ratio` (`[0.85, 4.20]`) | `90/90` verses across 3 tiers | `90/90` within bounds | PASS |
| WLC `petuchah` / `setumah` / `paseq` tags | Match `Jer.xml` (`8` paseqs: `9:2, 22; 10:2; 11:5, 16, 19; 12:5, 14`) | `1` false opening claim at `9:1` fixed; all others verified exact | FIXED |
| OT hapax / rare word counts | Verify against full WLC XML corpus | `H2969` (`1×`), `H3666` (`1×`), `H3033` (`1×`), `H6641` (`1×`), `H778` (`1×`), `H429` (`1×`), `H1999` (`2×`), `H8595` (`2×`), `H8474` (`2×`) all verified exact | PASS |
| Cross-references | Verify against WLC XML & `SR.tsv` | `Deut 29:17–18`, `Ezra 2:23` (`128`), `Ps 6:2`, `7:10`, `38:2`, `52:10`, `Hos 14:7, 10`, `Ezek 1:24`, `Jer 2:28b = 11:13a`, `5:9/29 ~ 9:8`, `1 Cor 1:31`, `2 Cor 10:17` verified exact; `10:16` vs `51:19` & `10:25` vs `Ps 79:6–7` fixed | FIXED |

---

## 2. Itemized Surgical Edits Applied (`10` Edits Across `4` Files)

### `ch_09.json` (`1` edit)
1. **`9:1` (`exegetical_note`) — False Masoretic paragraphing claim:** Removed *"Masoretic paragraphing opens a new unit here"* (`Jer.xml` has no `x-pe`/`x-samekh` after `8:23`; the preceding *setumah* is at `8:17`). Replaced with accurate note that `9:1` continues directly from `8:23 [EV 9:1]` without a Masoretic paragraph break.

### `ch_10.json` (`5` edits)
2. **`10:5` (`exegetical_note`) — WLC homograph transparency:** Added *`—as tagged in WLC`* to `מִקְשָׁה I (‘hammered/turned work’, H4749)` to match `Jer.xml` (`4749`) transparently alongside BDB `מִקְשָׁה II` (`H4750`, *cucumber field*, `Isa 1:8`).
3. **`10:11` (`exegetical_note`) — Grammar slip (`both` with 3 witnesses):** Changed *"preserved in both MT, Swete LXX…, and 4Q71"* → *"preserved in MT, Swete LXX…, and 4Q71"*.
4. **`10:12` (`exegetical_note`) — Wrong BDB Roman numeral (`H3581a` → `H3581b`):** `BrownDriverBriggs.xml` defines **`כֹּחַ I`** (`k.bb.ae`, `mod='I'`, `H3581a`) as *reptile/chameleon* (`Lev 11:30`) and **`כֹּחַ II`** (`k.bd.ab`, `mod='II'`, `H3581b`) as *strength/power* (tagged `3581 b` in `Jer.xml`). Fixed to `כֹּחַ II (‘power/strength’, H3581b, distinct from homograph כֹּחַ I ‘chameleon’, H3581a)`.
5. **`10:16` (`exegetical_note`) — False *"repeated verbatim at 51:19"* claim:** `Jer.xml` shows `51:19` omits **`יִשְׂרָאֵל`** (`וְשֵׁבֶט נַחֲלָתוֹ` vs. `10:16` `וְיִשְׂרָאֵל שֵׁבֶט נַחֲלָתוֹ`). Fixed to *"(repeated at 51:19 without יִשְׂרָאֵל)"*.
6. **`10:25` (`exegetical_note`) — Imprecise `Ps 79:6–7` comparison:** Removed *"switching only ‘kingdoms’"* and accurately noted all three differences (`עַל` for `אֶל`, `מִשְׁפָּחוֹת` for `מַמְלָכוֹת`, plural `אָכְלוּ` for singular `אָכַל`, plus added `וַאֲכָלֻהוּ וַיְכַלֻּהוּ`).

### `ch_11.json` (`2` edits)
7. **`11:14` (`literary` & `dynamic`) — Align primary tiers to MT `בְּעַד`:** Both tiers had drifted toward the variant/LXX `בְּעֵת` (*"in the time of their trouble / in their time of distress"*). Tightened `OLV` to *"because of their trouble"* and `ODV` to *"because of their distress"* to match MT `בְּעַד רָעָתָם` (and `OAV` *"on-account-of their disaster"*), while keeping the `בְּעֵת` / Swete LXX note intact.
8. **`11:21` (`exegetical_note`) — Swete LXX 1st-person variant:** Added verified Swete `Jer.11:21` reading `τὴν ψυχήν μου` (*‘my life’*) against MT `נַפְשֶׁךָ` (*‘your life’*).

### `ch_12.json` (`2` edits)
9. **`12:1` (`exegetical_note`) — OSHB `אוֹתָךְ` homography note:** Clarified *"pausal 2ms comitative אוֹתָךְ ‘with you’, H853—homographic with 2fs and thus tagged Sp2fs in OSHB"*.
10. **`12:1` (`exegetical_note`) — Wrong BDB Roman numeral (`בֶּגֶד II` → `בֶּגֶד I`):** `BrownDriverBriggs.xml` defines **`בֶּגֶד I`** (`b.ae.ab`, `mod='I'`, `H899a`) as *treachery* (`Isa 24:16; Jer 12:1`, tagged `899 a` in `Jer.xml`) and **`בֶּגֶד II`** (`b.ae.ae`, `mod='II'`, `H899b`) as *garment*. Fixed to `בֶּגֶד I H899a ‘treachery’, distinct from homograph בֶּגֶד II H899b ‘garment’`.

---

## 3. Notable Verified Items Kept Unchanged

- **`10:5` / `10:9` Swete LXX vs. `4Q71` note:** Confirmed that in **Codex Vaticanus / printed Swete**, `10:9` is indeed transposed between `10:5a` and `10:5b` (matching `4Q71 [4QJerᵇ]`), even though the BibleBento CSV normalizes the row numbers (`10:5` marks `10:5b` with `⸂...⸃` and lists `10:9` at its MT slot with `10:6–8, 10` empty).
- **`10:11` Aramaic morphology:** All 15 tokens verified against WLC (`k/1836`, `560`, `l`, `426`, `1768`, `8065`, `c/778`, `3809`, `5648`, `7`, `m/772`, `c/4481`, `8460`, `8065`, `429`).
- **`10:14` `הֹבִישׁ` & `נֶסֶךְ`:** Confirmed WLC tags `הֹבִישׁ` under `H3001` (`יָבֵשׁ`) rather than `H954` (`בּוֹשׁ`); `נֶסֶךְ` (`H5262`) is a single BDB entry covering both *drink-offering* and *molten image*.
- **All remaining BDB Roman numerals in `ch 9–12`:** Verified exact against `BrownDriverBriggs.xml` (`H5800a` `עָזַב I`, `H7114b` `קָצַר II`, `H1984b` `הָלַל II`, `H3293a` `יַעַר I`, `H1197b` `בָּעַר II`, `H5387b` `נָשִׂיא II`, `H2506a` `חֵלֶק I`, `H7049a` `קָלַע I`, `H6565a` `פָּרַר I`, `H7489b` `רָעַע II`).
- **`9:23 [EV 9:24]` & `SR.tsv`:** Confirmed `1 Cor 1:31` (`“Ὁ καυχώμενος, ἐν Κυρίῳ καυχάσθω.”`) and `2 Cor 10:17` (`Ὁ δὲ καυχώμενος, ἐν Κυρίῳ καυχάσθω.`) match `SR.tsv` exactly.

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (`ch 9–12`):**
  - `CH 09`: `errs=[]`, `warns=[]`, `auditor_model=''`
  - `CH 10`: `errs=[]`, `warns=[]`, `auditor_model=''`
  - `CH 11`: `errs=[]`, `warns=[]`, `auditor_model=''`
  - `CH 12`: `errs=[]`, `warns=[]`, `auditor_model=''`
- **`verify_major_prophets.py JER` (filtered to `ch 9–12`):**
  - `JER 9: missing auditor_model`
  - `JER 10: missing auditor_model`
  - `JER 11: missing auditor_model`
  - `JER 12: missing auditor_model`
  - Zero other errors or warnings across all `90` verses.
