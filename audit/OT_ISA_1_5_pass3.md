# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Isaiah (`ISA`) 1–5

- **Scope:** `ISA 1:1–5:30` (`5` chapters, `115` verses, `1,336` WLC/OSHB tokens)
- **Files Certified:** `translations/ot/ISA/ch_01.json` through `ch_05.json`
- **Translator:** `Gemini Neon (XHigh)`
- **Certified `auditor_model` Stamp (exact on all `5` files):**
  `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Surgical Text Edits Applied:** `0` (all Stage 1 blind flags resolved as source-faithful MT/OSHB features, intentional tier distinctions, or documented textual cruces — zero defects required modification)
- **Final Verdict:** **CERTIFIED — PASS (`0` errors, `0` warnings)**

---

## 1. Automated & Hard-Lock Verification Matrix

| Check | Target | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `5` ch / `115` vv / `1,336` tok | `5` ch / `115` vv / `1,336` tok | PASS |
| Prose Verses (`0` `\n`) | `1:1, 2:1` (`2` vv) | `is_poetry: false`, `0` `\n` across all 3 tiers | PASS |
| Poetry Verses (exact `\n` parity) | `113` vv | `is_poetry: true`, `OAV == OLV == ODV` line counts (`113/113`) | PASS |
| `H3068` (`יְהוָה`) + `H3069` (`יְהוִה`) | `33` + `1` (`3:15`) = `34` | `OAV YHWH=34`, `OLV Yahweh=34`, `ODV Yahweh=34` | PASS |
| Per-Chapter DN Counts | `ch1:9, ch2:10, ch3:7, ch4:2, ch5:6` | `ch1:9, ch2:10, ch3:7, ch4:2, ch5:6` | PASS |
| `3:15` Compound `אֲדֹנָי יְהוִה` | `H136+H3069` locked | `OAV`: `Lord YHWH` / `OLV`: `Lord Yahweh` / `ODV`: `Sovereign Yahweh` | PASS |
| `H6635` (`צְבָאוֹת`) Parity | `9` occurrences | `9/9` `of hosts` (`OAV`/`OLV`) / `of armies` (`ODV`) | PASS |
| `H6918+H3478` (`קְדוֹשׁ יִשְׂרָאֵל`) | `3` occurrences (`1:4; 5:19, 24`) | `3/3` `Holy One of Israel` across all 3 tiers | PASS |
| `5:14` `H7585` (`שְׁאוֹל`) | `Sheol` across all 3 tiers | `Sheol` in `OAV`/`OLV`/`ODV` (`0` `hell`/`grave`) | PASS |
| Masoretic *Ketiv/Qere* Notes | `3/3` (`3:15, 3:16, 5:29`) | `3/3` documented accurately in `exegetical_note` (`1QIsaᵃ` noted at `5:29`) | PASS |
| `2:22` `LXX-B` Blank Note | Absent in Swete `LXX-B` | Explicitly noted (`1QIsaᵃ` & MT preserved) | PASS |
| `5:10` Dynamic Measure Lock | `sacks` in `ODV` | `ODV`: `ten sacks of seed will harvest only a single sack.` (`6 gallons` for 1 `bath`) | PASS |
| `5:26` Lexical Lock | `nations` across all 3 tiers | `nations` in `OAV`/`OLV`/`ODV` | PASS |
| All-caps `LORD` | `0` | `0` across all 3 tiers & notes | PASS |
| ASCII Straight Quotes (`"`, `'`) | `0` | `0` across all 3 tiers & notes | PASS |
| Curly Quote Balance | 100% balanced | Ch. double-quote totals exact (`ch1: 6/6`, `ch2: 1/1`, `ch3: 4/4`, `ch4: 1/1`, `ch5: 3/3` per tier); `0` unclosed single curly quotes in notes | PASS |
| `OLV`/`ODV` Bans (`behold`, `shall`, contractions, `[...]`, archaic forms) | `0` | `0` hits across all `115` vv | PASS |
| Doubled Words / Stray `*` `_` / Internal Meta-Language | `0` | `0` hits across all `115` vv & notes | PASS |
| `export_bible.audit_ot_chapter("ISA", ch, src, tr)` | `([], [])` × `5` | `ch_01..05`: `([], [])` (`5/5`) | PASS |
| `verify_major_prophets.verify_book("ISA")` (Chs. `1–5`) | `0` issues / `0` warnings | `0` issues, `0` warnings (including `auditor_model` check) | PASS |

---

## 2. Stage 1 → Stage 2 Blind Back-Translation Reconciliation

Stage 1 read all `115` English verses (`OAV`, `OLV`, `ODV`) plus pericope titles strictly blind prior to opening WLC Hebrew/OSHB morph, Swete `LXX-B`, `brief_ISA.md`, or `glossary_major_prophets.json`. Every blind flag was then verified against source data in Stage 2:

| Ref | Stage 1 Blind Flag | Stage 2 Source Verification | Resolution |
|---|---|---|---|
| `1:5` | `every` (`OAV`) vs `entire/whole` (`OLV`/`ODV`) | `כָּל־רֹאשׁ … כָּל־לֵבָב` (anarthrous poetic collective; `LXX πᾶσα κεφαλὴ … πᾶσα καρδία`) | Sound — noted in `exegetical_note` |
| `1:6` | Abrupt singular `it` after plural `they` | `בּוֹ` (3ms body collective) → `זֹרוּ`/`חֻבָּשׁוּ` (3cp) → `רֻכְּכָה` (3fs agreeing with `מַכָּה`) | Faithful MT morph tracking |
| `1:7` | Repeated `foreigners` (`overthrow of foreigners`) | MT & `LXX` (`ὑπὸ λαῶν ἀλλοτρίων`) both attest `זָרִים` twice; `מַהְפֵּכָה` previews Sodom (`1:9`) | Faithful — no emendation |
| `1:8, 17` | Bracketed glosses in `OAV` (`[guarded]`, `[or: rescue the oppressed]`) | Genuine Hebrew cruces (`נְצוּרָה` double entendre; `אַשְּׁרוּ חָמוֹץ` active vs passive); `0` brackets in `OLV`/`ODV` | Faithful — well annotated |
| `1:29` | Mid-verse shift `they` → `you` (`OAV`) | MT & `1QIsaᵃ` both preserve 3mp `יֵבֹשׁוּ` → 2mp `חֲמַדְתֶּם` / `תַחְפְּרוּ` / `בְּחַרְתֶּם`; `LXX` levels to 3mp | Faithful (`OLV`/`ODV` smooth to `you`) |
| `2:6` | Sudden 2ms `you` after `2:5` `O house of Jacob` | MT `נָטַשְׁתָּה עַמְּךָ בֵּית יַעֲקֹב` addresses Yahweh directly (`LXX` shifts to 3ms `ἀνῆκεν`) | Faithful — explained in note |
| `2:7–8, 20` | `his` / `they` shifts (`OAV`) | Collective singular `אַרְצוֹ`/`יָדָיו`/`כַסְפּוֹ` alongside plural verbs `יִשְׁתַּחֲווּ`/`עָשׂוּ` | Faithful (`OLV`/`ODV` harmonize) |
| `2:9` | Abrupt petition `do not forgive them!` | MT jussive 2ms `וְאַל־תִּשָּׂא לָהֶם` (`LXX` alters to 1cs verdict `οὐ μὴ ἀνήσω`) | Faithful — explained in note |
| `3:6` | `shall` in `OAV` | Permitted in `OAV`; verified `0` `shall` in `OLV`/`ODV` | Compliant |
| `3:10` | `righteous-one` → `their`/`they` (`OAV`) | Collective singular `צַדִּיק` → 3mp `מַעַלְלֵיהֶם יֹאכֵלוּ` | Faithful |
| `3:12` | `his`/`him` → `your`; `a child [or: arbitrary-dealers]` | MT `נֹגְשָׂיו מְעוֹלֵל … בוֹ` → 2ms `מְאַשְּׁרֶיךָ`; Poel `מְעוֹלֵל` noted with `עוֹלֵל` pun & `נֹשִׁים` variant | Faithful — dual nuance preserved |
| `3:15` | Compound title & K/Q check | `אֲדֹנָי יְהוִה` (`H136+H3069`) locked across all 3 tiers; Ketiv `מלכם` / Qere `מַה לָּכֶם` noted | Verified |
| `3:16` | K/Q check & vivid action verbs | Ketiv `נטוות` / Qere `נְטוּיוֹת` noted; `וּבְרַגְלֵיהֶם` 3mp-for-fp suffix noted | Verified |
| `3:19, 23` | `veils` in both verses (`OAV`); note count check | Distinct Hebrew nouns `רְעָלוֹת` (`H7479`) vs `רְדִידִים` (`H7289`); `21`-item catalog verified exact (`3+3+5+2+4+4=21`); Swete `3:22` `διαφανῆ Λακωνικά` confirmed | Verified |
| `3:24` | `brand-mark instead-of beauty!` | MT `כִּי־תַחַת יֹפִי` (`H3587` burning/brand); `1QIsaᵃ` appends `בשת`; `LXX` omits fifth clause | Verified |
| `3:25–26` | 2fs `Your` → 3fs `her`/`she` | Exact MT shift (`מְתַיִךְ` → `פְּתָחֶיהָ`/`תֵּשֵׁב`); `ODV` clarifies `Jerusalem’s city gates` | Faithful |
| `4:4` | `ODV` varies `wind` / `spirit` for `רוּחַ` ×2 | `OAV` (`spirit [wind]` ×2), `OLV` (`spirit` ×2), `ODV` unpacks dual semantic force (`wind`/`spirit`) | Sound tier distinction |
| `5:8` | 3mp → 2mp shift | MT `מַגִּיעֵי`/`יַקְרִיבוּ` → `וְהוּשַׁבְתֶּם לְבַדְּכֶם` | Faithful |
| `5:14` | `her` used for both Sheol and Zion in `OAV`; `her` in `OLV` | MT uses 3fs for both Sheol (`הִרְחִיבָה`/`נַפְשָׁהּ`/`פִיהָ`) and the city (`הֲדָרָהּ`/`בָּהּ`); `OLV` disambiguates Sheol to `its` while retaining formal `her` for the city; `ODV` names `Jerusalem’s elite and her crowds` | Textbook 3-tier differentiation |
| `5:23` | `righteous-ones` → `him` (`OAV`) | Distributive singular suffix `מִמֶּנּוּ` after plural `צַדִּיקִים` (`LXX` smooths to `τοῦ δικαίου`) | Faithful |
| `5:25` | `him` / `their carcass` | Collective singular `עַמּוֹ`/`עָלָיו`/`וַיַּכֵּהוּ` → `נִבְלָתָם` (collective singular) | Faithful |
| `5:26–30` | Plural `nations` → singular `it`; `over it ... its clouds` | MT shifts `לַגּוֹיִם` → collective singular `לוֹ`/`יָבוֹא` (through `5:30`); `ODV` clarifies `an empire` (`5:26`) and `Judah` / `storm clouds` (`5:30`) | Faithful & crisp |

---

## 3. Clean-Room Originality & Poetic Craft

- **Originality Spot-Checks (`1:18`, `2:4`, `2:10/19/21`, `5:1–7`, `5:20`):** All checked passages exhibit crisp, independent phrasing free of commercial Bible echoes (e.g., `1:18` `OLV`: *“Come now, let us settle our dispute”*; `2:4` `OLV`: *“pruning knives … train for war again”*; `5:2` `ODV`: *“sour, foul berries”*).
- **Apparatus Integrity:** All `6` `1QIsaᵃ` citations (`1:29, 2:20, 2:22, 3:24, 5:9, 5:29`) are clean notes-only references matching verified scroll readings, with zero silent replacements of MT/WLC.
- **Certification Complete:** `ISA 1–5` is stamped and certified for Pass 3 completion.
