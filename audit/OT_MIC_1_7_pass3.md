# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Micah (`MIC 1–7`)

**Scope:** Complete book of Micah (`MIC 1–7`, `7` chapters, `105` verses, `1,396` WLC/OSHB tokens)  
**Stamp (`auditor_model`, `7/7` files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
**Final Verification:** `Status: PERFECT (0 errors, 0 warnings)` · `export_bible.audit_ot_chapter`: `([], [])` on all `7/7` chapters  

---

## 1. Stage 1 — Blind Back-Translation Summary (English-Only)

Before opening `data/ot/MIC/*`, `brief_MIC.md`, `glossary_minor_prophets.json`, or Swete LXX CSV files, all `105` verses (`analytical`, `literary`, `dynamic`) and all `21` pericope titles across `ch_01.json`–`ch_07.json` were extracted and read blind. Primary flags raised for Stage 2 source verification included:

- Animal/lexical discrepancy in `1:8` (`ostriches` vs. `owls in the wasteland`)
- Personification/interrogative shifts in `1:5` (`Who` vs. `What` vs. `Where`), town-name pun glossing in `1:11–15`, number/pronoun shifts in `1:11, 1:13, 2:9, 7:15`
- Idiom & referent checks in `2:4` (`apostate` vs. `pagan`), `2:6–7` (nested quote boundaries), `2:8` (`returned` vs. `turned away`), `2:12` (`sheep of a fold` vs. Bozrah), `3:2–3` (skin/flesh referent)
- Theological agency & fidelity checks in `4:6` (`brought through hardship` softening `afflicted`), `4:13` (`horn` vs. `horns`), `5:2` (active→passive masking Yahweh's agency), `5:8` (jussive vs. indicative)
- Lexical/register & sequence checks in `6:9–16` (`Qal`/`Piel` in `6:11`, `חָלָה`/`חָלַל` in `6:13`, hapax `יֶשַׁח` in `6:14`, `Hithpael` in `6:16`), `7:3` (`tycoon` anachronism), `7:11` (`boundary`/`decree`), `7:12` (`מָצוֹר` = Egypt), `7:13` (`first` temporal addition), `7:18–19` (jarring 2nd→3rd→2nd pronoun mismatch in `ODV`), and `7:20` (`ancient days long ago` tautology)

---

## 2. Stage 2 — Source-Verified Surgical Edits Applied (`7` Edits across `4` Files)

All `41` prioritized Stage 1 flags were verified directly against WLC/OSHB Hebrew morphology, `exegetical_note` apparatus, `brief_MIC.md`, `glossary_minor_prophets.json`, and Swete LXX (`Mic.5:1–15` checked directly in `sources/LXX-Swete-1930/`). Exactly **`7`** genuine surgical edits were applied; all other flagged variants were confirmed source-defensible and left untouched.

| Ref | Tier | Before | After | Source Rationale |
|---|---|---|---|---|
| `MIC 1:8` | `dynamic` | `and moan in sorrow like owls in the wasteland.` | `and moan in sorrow like desert ostriches.` | Aligns with `כִּבְנוֹת יַעֲנָה` (`H1323+H3284`), `OAV` (`daughters of [the] ostrich`), `OLV` (`ostriches`), and note's primary gloss while trimming unanchored `in the wasteland`. |
| `MIC 4:6` | `dynamic` | `even the very ones I brought through hardship.` | `even the very ones I afflicted.` | Removes theological softening of Hiphil `וַאֲשֶׁר הֲרֵעֹתִי` (`H7489`), preserving Yahweh's explicit first-person agency as the one who afflicted Israel. |
| `MIC 5:2` `[EV 5:3]` | `dynamic` | `Therefore Israel will be handed over to hardship` | `Therefore he will hand Israel over` | Restores active voice for `יִתְּנֵם` (`H5414`), prevents masking divine agency, and removes unanchored gloss `to hardship`. |
| `MIC 7:3` | `dynamic` | `and the powerful tycoon openly declares his greedy schemes;` | `and the powerful magnate openly declares his greedy schemes;` | Replaces anachronistic modern term `tycoon` for `וְהַגָּדוֹל` (`H1419`) with register-accurate `magnate` (matching `exegetical_note`). |
| `MIC 7:13` | `dynamic` | `Yet the earth will first be laid waste` | `Yet the earth will be laid waste` | Removes unanchored temporal `first` so `וְהָיְתָה הָאָרֶץ לִשְׁמָמָה` does not over-commit to one eschatological sequence over the alternative noted in the apparatus. |
| `MIC 7:18` | `dynamic` | `of the remnant who belong to your inheritance? / You do not cling to your anger forever, / because you delight to show steadfast love!` | `of the remnant who belong to his inheritance? / He does not cling to his anger forever, / because he delights to show steadfast love!` | Eliminates jarring partial smoothing against `7:19a–b` (`he`), restoring MT's exact 3rd-person hymn shift (`נַחֲלָתוֹ`, `אַפּוֹ`, `הוּא`) and preserving the dramatic return to 2nd-person address at `7:19c` (`You will hurl`). |
| `MIC 7:20` | `dynamic` | `from ancient days long ago.` | `from ancient days.` | Removes mild tautology (`ancient ... long ago`) for `מִימֵי קֶדֶם` and sharpens the verbatim inclusio with `5:1` `ODV` (`from ancient days.`). |

### Verified Defensible Decisions Retained (No Churn)
- **`MIC 1:5`:** `OAV` retains literal `Who` (`מִי`, `H4310`); `OLV` `What` and `ODV` `Where` are transparent idiomatic tiers with the personification noted.
- **`MIC 1:11, 1:13, 1:14, 1:15`:** Town-name puns and gender/person shifts documented accurately; `ODV` glossing (`Beth-le-aphrah`, `Shaphir`, `Zaanan`, `Maroth`, `Moresheth-gath`, `Mareshah`) clarifies wordplay without obscuring referents.
- **`MIC 2:4, 2:6–7, 2:8, 2:9, 2:10, 2:12`:** Quotation nesting balances across `2:3–5`, `2:7–11`, `2:12–13`; `שׁוּבֵי מִלְחָמָה` (`2:8`) legitimately spans *returning from war* (`OLV`) and *averse to war* (`ODV`); `בָּצְרָה` (`2:12`, `H1223`) correctly rendered *fold / pen* (not Bozrah).
- **`MIC 4:13, 5:8, 6:11, 6:13, 6:16, 7:11, 7:12, 7:15`:** Dual/alternative readings (`קַרְנֵךְ`, jussive vs. indicative `תָּרֹם`, Qal/Piel `הַאֶזְכֶּה`, `חָלָה`/`חָלַל` `הֶחֱלֵיתִי`, Hithpael `וְיִשְׁתַּמֵּר`, `חֹק`, `מָצוֹר` = Egypt, `7:15` `him`/`them`) are transparently documented in `exegetical_note`s.

---

## 3. Hard-Lock & Quantitative Verification Matrix

| Check | Requirement | Result | Status |
|---|---|---|---|
| Chapters / Verses | `7` chapters, `105` verses | `7` chapters, `105` verses | PASS |
| `H3068` + `H3069` | `39 + 1 = 40` (`0` `LORD`) | `OAV YHWH=40`, `OLV Yahweh=40`, `ODV Yahweh=40`, `0` `LORD` | PASS |
| `1:2` Compound Lock | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | Exact match across all 3 tiers (`H136+H3069`) | PASS |
| Prose vs. Poetry | `1:1` prose (`0` `\n`), `104` poetic vv (`\n` parity) | `1:1` `(0,0,0)`; `104/104` poetic vv exact `\n` parity | PASS |
| `Ketiv/Qere` Notes | `4/4` (`1:3`, `1:8`, `1:10`, `3:2`) | `4/4` pairs verified (`במותי`/`בָּמֳתֵי`, `שילל`/`שׁוֹלָל`, `התפלשתי`/`הִתְפַּלָּשִׁי`, `רעה`/`רָע`) | PASS |
| `EV` Versification Tags | `4:14` `[EV 5:1]`; `5:1–14` `[EV 5:2–15]` | All `15` notes accurately tagged & aligned to Swete CSV `Mic.5:1–15` | PASS |
| `1:10` Lock | `Do not tell it in Gath;` | Exact match in `OLV` | PASS |
| `6:5` `ODV` Lock | `righteous, saving acts` | Exact match in `ODV` | PASS |
| `6:8` Locks | `justice`, `steadfast love`, `walk humbly with your God` | Exact match; free of verbatim commercial cadence | PASS |
| Glossary Locks | `H2617`, `H4941`, `H6666`, `H7611`, `H7725`, `H5002` | `100%` compliant across `MIC 1–7` | PASS |
| Typography & Clean Register | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language | `0` violations across all `7` files | PASS |
| `auditor_model` Stamp | Exact required string on `7/7` files | `7/7` stamped | PASS |
| `audit_ot_chapter` | `([], [])` on `MIC 1–7` | `errs=[] warns=[]` for all `7/7` chapters | PASS |
| `verify_minor_prophets.py MIC` | `PERFECT (0 errors, 0 warnings)` | `Status: PERFECT (0 errors, 0 warnings)` | PASS |
