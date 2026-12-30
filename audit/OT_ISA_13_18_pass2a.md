# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) 13–18

**Scope:** `ISA 13:1–18:7` (`6` chapters, `98` verses, `1,249` WLC/OSHB tokens)
**Status:** Complete — **8 surgical `exegetical_note` corrections applied** (verified against BDB XML, WLC/OSHB, and Swete `LXX-B`); `auditor_model: ""` preserved for Pass 3.

---

## 1. Quantitative & Hard-Lock Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `6` / `98` / `1,249` | `6` / `98` / `1,249` | PASS |
| Prose vs. Poetry (`\n` parity) | `2` prose (`13:1, 14:28`, `0` `\n`) / `96` poetic (exact `\n` parity) | `2` prose (`0` `\n`) / `96` poetic (exact `\n` parity) | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `22` exact parity (`0` `LORD`) | `22` across `OAV`/`OLV`/`ODV`, `0` `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `17:7` `קְדוֹשׁ יִשְׂרָאֵל` | `Holy One of Israel` (all 3 tiers) | Exact match across `OAV`/`OLV`/`ODV` | PASS |
| `H7585` (`שְׁאוֹל`) | `14:9, 11, 15` → `Sheol` (all 3 tiers, `0` *hell*/*grave*) | Exact match across `OAV`/`OLV`/`ODV` | PASS |
| `14:12` `הֵילֵל בֶּן־שָׁחַר` | `0` *Lucifer* in main text; note cites Vulgate *Lucifer* & Swete `ὁ ἑωσφόρος` | Verified (`Shining-One [Day-Star]` / `Day Star` / `Shining One`; note exact) | PASS |
| *Ketiv/Qere* (`3/3`) | `13:16, 16:3, 18:4` — primary follows *Qere*; notes cite both | `3/3` PASS (`תשגלנה`/`תִּשָּׁכַבְנָה`; `הביאו`/`הָבִיאִי`; `אשקוטה`/`אֶשְׁקֳטָה`) | PASS |
| Swete `LXX-B` Greek quotes | Verbatim vs. `data/ot/ISA/ch_13..18.json` | 100% lexical match (6 isolated citations use acute vs. contextual grave: `σαβαώθ`, `εἰσίν`, `ζυγόν`, `Δειμών`, `Ἀριήλ`, `Οὐαί`) | PASS |
| `1QIsaᵃ` `14:4` (`מרהבה`) | Verified vs. MT `מַדְהֵבָה` | Verified; transparently flagged in `OAV` (`[MT: golden-exactress]`) and note | PASS |
| `word_ratio` (`0.85–4.2`) | `0` outliers | `0` outliers across `294` tier strings | PASS |
| Hygiene (quotes, register, MD, meta) | `0` ASCII quotes, balanced curly quotes, `0` *behold*/*shall*/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language | `0` violations (multi-verse double/single quotes balanced per chapter across `14:4–21`, `14:13–14`, `14:16–17`, `14:24–25`, `16:3–4`) | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` on `ch 13..18` | `([], [])` on all `6` chapters | PASS |
| `verify_major_prophets` (non-auditor) | `0` issues on `ISA 13–18` | `0` non-auditor issues (`6` expected `missing auditor_model`) | PASS |
| `auditor_model` | `""` (leave for Pass 3) | `""` on all `6` chapters | PASS |

---

## 2. Programmatic WLC Hapax & Frequency Verification

All hapax and narrow-distribution claims in `exegetical_note` verified across the full WLC Old Testament corpus (`data/ot/`):

- **Confirmed `count = 1` (true hapax):** `H255` (`13:21` `אֹחִים`), `H4062` (`14:4` `מַדְהֵבָה`), `H4783` (`14:6` `מֻרְדָּף`), `H1966` (`14:12` `הֵילֵל`), `H4293` (`14:21` `מַטְבֵּחַ`), `H2894` (`14:23` `טוּא`), `H4292` (`14:23` `מַטְאֲטֵא`), `H6415` (`16:3` `פְלִילָה`), `H4160` (`16:4` `הַמֵּץ`), `H4596` (`17:1` `מְעִי`), `H1620` (`17:6` `גַּרְגְּרִים`), `H5282` (`17:10` `נַעֲמָנִים`), `H7735` (`17:11` `תְּשַׂגְשֵׂגִי`; see §3 edit), `H2150` (`18:5` `זַלְזַלִּים`), `H8456` (`18:5` `תָּזַז`), `H6972` (`18:6` `קוּץ`), `H4151` (`14:31` `מוֹעָד`).
- **Confirmed exact distributions:** `H958` (`18:2, 7` `בָּזָא` = `2×`), `H7862` (`שַׁי` = `3×`: `ISA 18:7; PSA 68:30; 76:12`), `H7090` (`קִפֹּד` = `3×`: `ISA 14:23; 34:11; ZEP 2:14`), `H5363` (`נֹקֶף` = `2×`: `ISA 17:6; 24:13`), `H534` (`אָמִיר` = `2×`: `ISA 17:6, 9`), `H167` (`אָהַל` = `3×`: `GEN 13:12, 18; ISA 13:20`).
- **Confirmed euphemistic *Ketiv/Qere* parallels (`13:16`):** `DEU 28:30` (`ישגלנה`/`יִשְׁכָּבֶנָּה`), `JER 3:2` (`שגלת`/`שֻׁכַּבְתְּ`), `ZEC 14:2` (`תשגלנה`/`תִּשָּׁכַבְנָה`).
- **Confirmed cross-references:** `14:26` fivefold refrain (`5:25; 9:11, 16, 20; 10:4` MT), `14:29` `שָׂרָף` (`6:2; 30:6` `H8314`), `16:14` (`10:25; 21:16`), `17:8` (`27:9; LEV 26:30`), `17:13` (`PSA 83:14`), `17:14` (`37:36; PSA 46:6`).

---

## 3. Itemized Surgical Edits Applied (`8` edits, `exegetical_note` only)

| Ref | Field | Issue Found (Source-Verified) | Surgical Fix |
|---|---|---|---|
| `13:8` | `exegetical_note` | Misnumbered BDB homograph `צִיר III` for ‘pang’ (`BrownDriverBriggs.xml` `r.bv.ac` has `mod="IV"`; `צִיר III` is ‘hinge’, Prov 26:14; `צִיר II` is ‘envoy’). | `צִיר III H6735` → **`צִיר IV H6735`**. |
| `14:3` | `exegetical_note` | Called final `בָּךְ` `"2fs pausal"` — conflating pausal 2ms (`בְּךָ` → `בָּךְ` in pause) with 2fs (always `בָּךְ`). | Revised to note `בָּךְ` at *silluq* is **either pausal 2ms** (continuing `לְךָ, עָצְבְּךָ, רָגְזֶךָ`) **or 2fs** (as tagged in OSHB). |
| `14:10` | `exegetical_note` | Misnumbered BDB homograph `מָשַׁל II` for ‘be like’ (`BrownDriverBriggs.xml` `m.dv.aa` has `mod="I"`; `מָשַׁל II` is ‘use a proverb’). | `מָשַׁל II H4911` → **`מָשַׁל I H4911`**. |
| `15:5` | `exegetical_note` | Called `יְעֹעֵרוּ` simply `"Polel"` without noting BDB (`p.bp.aa`) parses this sense under **Pilpel**. | Revised to **`The rare Pilpel imperfect (OSHB: Polel) יְעֹעֵרוּ`**. |
| `16:4` | `exegetical_note` | Cited nonexistent BDB Roman numeral `הָוָה II` (`BrownDriverBriggs.xml` `e.az.aa` has `mod=""`). | `הָוָה II H1933` → **`הָוָה H1933`**. |
| `17:10` | `exegetical_note` | Omitted the verse-end gender shift from 2fs `תִּטְּעִי` to 2ms `תִּזְרָעֶנּוּ` (`HVqi2ms/Sp3ms`). | Added parenthetical noting the shift from 2fs `תִּטְּעִי` to 2ms `תִּזְרָעֶנּוּ`. |
| `17:11` | `exegetical_note` | Noted Pilpel hapax `תְּשַׂגְשֵׂגִי` (`H7735`) without clarifying BDB’s root grouping alongside `סוּגָה` (`H5473`) in Song 7:3. | Added `; BDB groups this Pilpel hapax under סוּג/שׂוּג II alongside Qal סוּגָה H5473 in Song 7:3 [EV 7:2]`. |
| `18:6` | `exegetical_note` | Misnumbered BDB homograph `חָרַף II H2778b` (`BrownDriverBriggs.xml` `h.ga.ac` has `mod="III"`, p. 358: ‘remain in harvest time’). | Revised to **`BDB חָרַף III, Strong’s H2778, denominative from חֹרֶף ‘autumn / winter’, ‘will remain through the harvest / winter’`**. |

---

## 4. Main-Text Spot Notes (No Edit Required)

- **`14:4` (`מַדְהֵבָה` vs. `1QIsaᵃ` `מרהבה`):** Primary text follows `1QIsaᵃ`/`LXX` sense (*insolent-fury* / *raging arrogance*) with explicit `[MT: golden-exactress]` marker in `OAV` and full `1QIsaᵃ` note — compliant with `brief_ISA.md` §5.
- **`14:15` (`תּוּרָד`):** Properly translated as 2ms (*you will be brought-down*) matching Swete `καταβήσῃ`; note already flags OSHB’s `HVHi3ms` mis-tag.
- **`15:5` (`בְּרִיחֶהָ`):** Primary reads revocalized *fugitives* with explicit `[MT vocalization: bars]` flag in `OAV` and full note.
- **`13:18` (`וּקְשָׁתוֹת נְעָרִים`):** Correctly preserves absolute plural `קְשָׁתוֹת` as subject (“bows will dash young-men in pieces”), not construct.
- **`14:30` (`וְהֵמַתִּי` … `יַהֲרֹג`):** Accurately preserves the `1cs` → `3ms` subject shift across all three tiers.
- **`18:2` / `18:7`:** Consistent rendering of Cushite epithets (`tall [drawn-out] and smooth-skinned`, `might-upon-might and treading-down`, `whose land rivers divide`).

**Verdict:** `ISA 13–18` passes Pass 2A fidelity auditing and is cleared for Pass 3 (with `auditor_model: ""`).
