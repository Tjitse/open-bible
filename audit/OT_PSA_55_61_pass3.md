# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification Stamp — Psalms 55–61 (`B10`)

- **Scope:** `translations/ot/PSA/ch_55.json` through `ch_61.json` (`7` chapters, `103` MT verses: `8` prose [`55:1, 56:1, 57:1, 58:1, 59:1, 60:1–2, 61:1`] / `95` poetic)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`
- **Protocol:** Strict Two-Stage Blind Back-Translation (Stage 1 read **ONLY** English `analytical`/`literary`/`dynamic` strings with zero access to `data/ot/PSA/`, `Ps.xml`, Swete CSVs, `exegetical_note`, or Pass 2A/2B reports; Stage 2 checked every flag against WLC Hebrew tokens, true Swete `Psa 54–60` CSVs, and Pass 2A/2B reports)
- **Prior Passes Preserved:** `OT_PSA_55_61_pass2a.md` (`8/8` edits intact verbatim), `OT_PSA_55_61_pass2b.md` (clean-room de-echoing, register locks, refrain harmony preserved; `18` surgical `OLV` fidelity/cadence fixes applied)
- **Final `auditor_model` Stamp (ALL `7` chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Hard Locks & Final Certification Checklist

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `7` ch / `103` vv (`55`: 24, `56`: 14, `57`: 12, `58`: 12, `59`: 18, `60`: 14, `61`: 9) | `7` ch / `103` vv | PASS |
| Prose / Poetry & Line Parity | `8` prose (`0` `\n`) / `95` poetic (`OAV == OLV == ODV >= 2` lines) | `8` prose / `95` poetic (`parity_errs=[]`) | PASS |
| Elohistic Psalter `H430` | `39` tokens kept as `God` | **`39/39`** | PASS |
| `H3068` (`יְהוָה`) | `7` (`55`: 2, `56`: 1, `58`: 1, `59`: 3) | `OAV: 7 YHWH`, `OLV: 7 Yahweh`, `ODV: 7 Yahweh`, `0` `LORD` | PASS |
| `H7585` (*Sheol*) | `1` (`55:16` [`EV 55:15`]) across all `3` tiers | **`1/1`** (`sheol_ok: 1`) | PASS |
| `H5542` (*Selah*) | `8` (`6` verse-final + **`2` mid-verse**) | **`8/8`**: end `\nSelah` at `55:8 (3/3), 57:7 (5/5), 59:6 (4/4), 59:14 (4/4), 60:6 (3/3), 61:5 (3/3)`; mid `\nSelah\n` at **`55:20 (3/5)`** and **`57:4 (3/4)`** | PASS |
| Ketiv/Qere | `6/6` (`55:16, 56:7, 58:8, 59:11, 59:16, 60:7`) | **`6/6`** (`kq_ok: 6, kq_total: 6, kq_pairs: 6`) | PASS |
| False `Sp2fs` (pausal `2ms`) | `55:24, 56:13` masculine `you` | **`2/2`** masculine `you` + grammatical notes verified | PASS |
| `55:6` `LXX-B` Blank Note | True Swete `Psa 54:6` empty CSV slot `304314` | Confirmed `Swete 54:6 = ''` directly from `00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`; note intact | PASS |
| Refrain Parity | `57:6 == 57:12`; `56:5 / 56:11–12`; `59:7 / 59:15`; `59:10 / 59:18` | **`57:6 == 57:12`** `True` in `OLV` & `ODV`; all parallel refrains intact | PASS |
| Pass 2A Apparatus Integrity | All `8/8` Pass 2A edits intact | **`8/8` `True`** (`55:1, 55:3, 55:15, 55:20, 57:1, 59:12, 59:16, 60:2`) | PASS |
| Tier Separation | `0` `OAV==OLV` / `0` `OLV==ODV` non-`Selah` line collisions | **`0` / `0`** | PASS |
| Quotes, Brackets, Markdown, Register | Balanced curly quotes (incl. `60:8–10`), `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_` in notes, `0` `ODV` `shall`/contractions/vocative `O`, `0` `OLV` `shall`/`lest`/`Oh`/vocative `O`, `0` doubled words, `100%` NFC | **`0` violations** across all `103` vv | PASS |
| `auditor_model` Stamp | Exact string on all `7` files | **`7/7` stamped cleanly** (`auditor_ok: 7`) | PASS |

---

## 2. Stage 2 Surgical Fixes Applied (`18` `OLV` Edits Across `6` Files; `0` in `ch_55.json`)

All `18` edits originated strictly from **Stage 1 blind English back-translation flags** and were verified directly against WLC Hebrew tokens and Swete `Psa 54–60` CSVs before editing. Every edit preserves Pass 2B de-echoing, register locks, line parity, and zero line collisions.

| # | Ref | Tier | Stage 1 Blind Flag | Source Check (MT / Swete) | Before → After |
|---:|---|---|---|---|---|
| 1 | **`PSA 56:2`** | `OLV` | Mixed number: pl `mortals` in L1, sg `a warrior` in L2 | `אֱנוֹשׁ` (sg) + `לֹחֵם יִלְחָצֵנִי` (sg); Swete `ἄνθρωπος ... πολεμῶν ἔθλιψέν με` | `for mortals tread me down;` → `for a mortal treads me down;` |
| 2 | **`PSA 56:3`** | `OLV` | Ambiguous `My watchers` (reads like sentries/angels) | `שׁוֹרְרַי` (`H8324`, hostile foes lying in wait); Swete `οἱ ἐχθροί μου` | `My watchers tread me down` → `My stalking foes tread me down` |
| 3 | **`PSA 57:2`** | `OLV` | **Singular `wing’s`** contradicting `OAV`/`ODV` plural `wings` | `כְּנָפֶיךָ` (`HNcfdc/Sp2ms`, dual/plural); Swete `τῶν πτερύγων σου` | `beneath your wing’s shadow` → `beneath your wings’ shadow` |
| 4 | **`PSA 57:5`** | `OLV` | Unidiomatic & softened `I rest down` amid lions | `אֶשְׁכְּבָה לֹהֲטִים` (`שָׁכַב` ‘lie down’) | `I rest down among blazing foes—` → `I lie down among blazing foes—` |
| 5 | **`PSA 57:7`** | `OLV` | Wrong agency `plunged themselves` (implies intentional jump) | `נָפְלוּ בְתוֹכָהּ` (Qal `נָפַל` ‘they fell’); Swete `ἐνέπεσαν` | `yet headlong into it they plunged themselves.` → `yet headlong into it they fell.` |
| 6 | **`PSA 58:4`** | `OLV` | Clipped/awkward English `turn strangers` | `זֹרוּ` (stative Qal `זוּר` ‘be/grow estranged’); Swete `ἀπηλλοτριώθησαν` | `The wicked turn strangers straight from the womb;` → `The wicked grow estranged straight from the womb;` |
| 7 | **`PSA 58:5`** | `OLV` | Inaccurate `rivals` (implies competing potency vs. likeness) | `כִּדְמוּת חֲמַת־נָחָשׁ` (‘in the likeness of a serpent’s venom’); Swete `κατὰ τὴν ὁμοίωσιν τοῦ ὄφεως` | `Their poison rivals the venom of a snake,` → `Their poison bears the likeness of a serpent’s venom,` |
| 8 | **`PSA 58:6`** | `OLV` | Unsupported disjunction `or` breaking apposition | `מְלַחֲשִׁים חוֹבֵר חֲבָרִים מְחֻכָּם` (appositional) | `or of the most skillful caster of spells.` → `of a most skillful caster of spells.` |
| 9 | **`PSA 58:8`** | `OLV` | Tautology `runoff waters draining off` | `כְּמוֹ־מַיִם יִתְהַלְּכוּ־לָמוֹ` (‘like waters that run/slip off’) | `like runoff waters draining off;` → `like waters that slip off;` |
| 10 | **`PSA 58:9`** | `OLV` | Awkward noun usage `trailing out in melt` | `כְּמוֹ שַׁבְּלוּל תֶּמֶס יַהֲלֹךְ` (‘like a snail melting as it goes’) | `like a snail trailing out in melt,` → `like a snail that melts as it glides,` |
| 11 | **`PSA 59:6`** | `OLV` | **Dropped `אָוֶן` (`wicked`)** | `כָּל־בֹּגְדֵי אָוֶן` (`בָּגַד` + `אָוֶן`, ‘wicked traitors’); Swete `τοὺς ἐργαζομένους τὴν ἀνομίαν` | `spare none of those who plot treachery.` → `spare none who practice wicked treachery.` |
| 12 | **`PSA 59:9`** | `OLV` | Unsupported/confusing `among them` | `תִּלְעַג לְכָל־גּוֹיִם` (no `בָּהֶם`); Swete `ἐξουδενώσεις πάντα τὰ ἔθνη` | `you mock every nation among them.` → `you deride all the nations.` |
| 13 | **`PSA 59:13`** | `OLV` | Overly neutral `oaths` alone | `וּמֵאָלָה וּמִכַּחַשׁ` (`אָלָה` `H423` ‘imprecation/curse’); Swete `ἐξ ἀρᾶς καὶ ψεύδους` | `for the oaths and deceit they keep speaking.` → `for the curses and deceit they keep speaking.` |
| 14 | **`PSA 59:17`** | `OLV` | Misleading preposition `sing out of your strength` | `וַאֲנִי אָשִׁיר עֻזֶּךָ` (‘sing of/about your strength’); Swete `ᾄσομαι τῇ δυνάμει σου` | `Yet I will sing out of your strength;` → `Yet I will celebrate your strength in song;` |
| 15 | **`PSA 60:10`** | `OLV` | **Unsupported narrowing `washing my hands`** | `סִיר רַחְצִי` (‘pot of my washing / washbasin’ — does NOT specify hands!) | `Moab is a bowl for washing my hands;` → `Moab is a basin for my washing;` |
| 16 | **`PSA 60:14`** | `OLV` | Slightly tautological `win with valor` | `בֵּאלֹהִים נַעֲשֶׂה־חָיִל` (‘with God we will do valor’); Swete `ποιήσομεν δύναμιν` | `Through God we will win with valor;` → `Through God we will do deeds of valor;` |
| 17 | **`PSA 61:3`** | `OLV` | Slightly odd `beyond my height` | `בְּצוּר־יָרוּם מִמֶּנִּי` (‘a rock higher than I’); preserves concrete `rock` | `that rises beyond my height!` → `that rises high above me!` |
| 18 | **`PSA 61:9`** | `OLV` | Cash idiom `paying out` & weakened `continually` | `לָעַד` (‘forever/for all time’) + `לְשַׁלְּמִי נְדָרַי` (‘paying my vows’); Swete `εἰς τὸν αἰῶνα τοῦ αἰῶνος` | `to your name continually, / paying out my vows` → `to your name for all time, / paying my vows` |

---

## 3. Stage 1 Blind Flags Reviewed & Cleared (No Edit Needed)

The following remaining Stage 1 blind flags were verified against WLC Hebrew / Swete `Psa 54–60` and confirmed faithful or valid literary/dynamic choices (zero churn):

- **`55:4`** (`ODV` `shouts of my enemy ... down upon my head`): idiomatic dynamic rendering of `מִקּוֹל אוֹיֵב ... עָלַי`.
- **`55:7`** (`ODV` `in safety!`): natural dynamic clarification of `אֶשְׁכֹּנָה`.
- **`55:8`** (`ODV` `flee far away`): exact gloss of `נְדֹד`.
- **`55:10`** (`ODV` `shatter their unity`): clear Babel-motif dynamic rendering of `פַּלַּג לְשׁוֹנָם`.
- **`55:12`** (`ODV` `Destructive schemes`): matches `הַוּוֹת` (`‘ruin, destructive plots’`).
- **`55:13`** (`ODV` counterfactual conditional): mirrors Swete `εἰ... ἄν` unpacking of compressed Hebrew parataxis.
- **`55:15`** (`בְּבֵית אֱלֹהִים נְהַלֵּךְ בְּרָגֶשׁ`): `to`/`into God’s house` & `festive crowd` faithfully convey sanctuary procession and hapax `רֶגֶשׁ`.
- **`55:16`** (`ODV` `made its home right inside them`): faithful compression of `בִּמְגוּרָם בְּקִרְבָּם`; `Sheol` exact in all `3` tiers.
- **`55:17, 55:19`**: Hebrew imperfect `אֶקְרָא` and perfect-of-confidence `פָּדָה` validly rendered gnomic/present in `OLV`/`ODV`; concessive `though` valid for `כִּי`.
- **`55:20`** (`OLV`/`ODV` `change their ways` for `חֲלִיפוֹת`): matches `exegetical_note` exegesis while `OAV` stays transparent (`no changes`). Mid-verse `Selah` verified `3/5`.
- **`55:21`** (`ODV` `That betrayer`): helpful clarifier for abrupt return to singular friend of vv. 14–15.
- **`55:24`** (`ODV` `people`): valid inclusivity; masculine `you` intact.
- **`56:5` vs `56:11`**: `OLV`/`ODV` cleanly distinguish `דְּבָרוֹ` (`his word`, `56:5`) from anarthrous `דָּבָר` (`the word`, `56:11`).
- **`56:8`** (`ODV` `will you let them escape?`): corroborated by Swete `55:8` `σώσεις αὐτούς`.
- **`56:9`** (`ODV` `every mile`): idiomatic dynamic rendering avoiding repeating `step` from `56:7`.
- **`56:14`** (`הֲלֹא`): standard rhetorical assertion in `OLV`/`ODV`, literal question in `OAV`.
- **`57:2`** (`ODV` `in the shadow of your wings`): literal 4-word Hebrew construct chain `בְּצֵל־כְּנָפֶיךָ`; retained per Pass 2B.
- **`57:3, 57:4, 57:9, 57:11`**: valid dynamic/poetic renderings of `גֹּמֵר עָלָי`, absolute `יִשְׁלַח`, `שַׁחַר`, and `שְׁחָקִים` (`high clouds, skies`).
- **`58:2, 58:3, 58:8 (ODV), 58:9 (OLV/ODV sg), 58:10`**: `58:2` `while staying silent`, `58:3` adversative `No!`, `58:8` `ODV` collective `they` for distributive `יִדְרֹךְ חִצָּיו` (noted in `exegetical_note`), `58:9` English sg agreement with `untimely birth`, and `58:10` intentional `ODV` clarifier `God` all verified accurate.
- **`59:8, 59:14, 59:16`**: poetic object `venom` for absolute `נָבַע`, impersonal `all` for `וְיֵדְעוּ`, and `in frustration` for `וַיָּלִינוּ` verified sound.
- **`60:12, 61:6, 61:7`**: `no longer` (`60:12`), `promised to` (`61:6`), and precative imperative `Add`/`Prolong` for `תּוֹסִיף` (`61:7`, matching jussive v. 7b & v. 8) verified accurate.

---

## 4. Exact Post-Stamp Verifier Output

### `verify_wisdom.verify_range("PSA", range(55, 62))`

```json
{
  "book": "PSA",
  "chapters": 7,
  "verses": 103,
  "issues": [],
  "warnings": [],
  "info": [],
  "h3068": 7,
  "h3069": 0,
  "h3050": 0,
  "oav_yhwh": 7,
  "olv_yahweh": 7,
  "odv_yahweh": 7,
  "poetry": 95,
  "sheol_ok": 1,
  "kq_ok": 6,
  "kq_total": 6,
  "kq_pairs": 6,
  "auditor_ok": 7
}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)`

```text
PSA 55: errs=[] warns=[] auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 56: errs=[] warns=[] auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 57: errs=[] warns=[] auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 58: errs=[] warns=[] auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 59: errs=[] warns=[] auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 60: errs=[] warns=[] auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
PSA 61: errs=[] warns=[] auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
```

**Certification Status:** **PASS — Psalms Batch B10 (`PSA 55–61`) Certified & Stamped.**
