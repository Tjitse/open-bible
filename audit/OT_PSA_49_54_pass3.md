# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification Audit — Psalms (`PSA`) Batch B9: Chapters 49–54

- **Scope:** `translations/ot/PSA/ch_49.json` through `ch_54.json` (`6` chapters, `92` MT verses: `8` prose [`49:1, 51:1–2, 52:1–2, 53:1, 54:1–2`] / `84` poetic incl. Cat B `50:1`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`
- **Prior Reports Preserved (Unread until Stage 2):** `exports/audit/OT_PSA_49_54_pass2a.md` (`15/15` edits preserved verbatim) & `exports/audit/OT_PSA_49_54_pass2b.md` (clean-room de-echoing preserved verbatim)
- **Primary Sources Checked Directly in Stage 2:** `data/ot/PSA/ch_49..54.json` (ignoring JSON `lxx_text`) and true **Swete `Psa 48–53`** fetched directly from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`92/92` Swete verses loaded, NFC-normalized)
- **Outcome:** **CERTIFIED — PASS WITH `8` MINIMAL SURGICAL EDITS (`ch_49`: 2, `ch_50`: 3, `ch_51`: 3)**
- **Final Stamp Applied to All `6` Chapters:**
  `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 (Strictly Blind, English-Only) Audit Summary

Stage 1 read **only** the English `analytical`, `literary`, and `dynamic` strings of all `92` verses in `ch_49.json`–`ch_54.json` — with zero access to `data/ot/PSA/`, WLC XML, Swete CSV, `exegetical_note`, or Pass 2A/2B reports.

Every verse was back-translated and scrutinized for dropped negations, shifted subjects/pronouns/possessives, mood/tense shifts, awkward phrasing, ambiguous antecedents, and tier drift across `OAV`/`OLV`/`ODV`, with heightened scrutiny on freshly de-echoed **Psalm 51**, plus **Psalms 49, 50, and 53**.

- **High-Priority Genuine Blind Catches (Fixed in Stage 2):**
  1. `49:12 OLV`: Concessive `though` contradicted logic of naming estates after oneself.
  2. `49:14 OLV`: Ambiguous plural pronoun `their sayings` lacked a plural human antecedent after `self-assured folly`.
  3. `50:18 ODV`: Mixed/awkward English idiom `side right up alongside adulterers`.
  4. `50:23 OLV & ODV`: Both dropped the 1st-person divine agent (`I will show him` → `shall witness` / `will see`); `ODV` also introduced tautological doublet `saving rescue`.
  5. `51:4 ODV`: Unidiomatic preposition `spotless from my sin`.
  6. `51:6 OLV`: Stiff/unidiomatic preposition `Toward you` + unanchored demonstrative `this sin`.
  7. `51:9 OLV`: Dangling participle `outshining the whiteness of snow` dropped the 1st-person passive subject (`I shall become white`).

- **Additional Blind Flags Verified Acceptable Against Sources in Stage 2:**
  - `49:2 OLV` (`Hear these words`), `49:4 OLV/ODV` (`will bring`), `49:6 OLV/ODV` (`treacherous pursuers` / `scheming foes`), `49:8` (antecedent clear), `49:9 OAV` (`their soul` = MT `נַפְשָׁם`), `49:11 OLV` (`Yet all can see`), `49:13 & 49:21 ODV` (`meet the same end as the beasts`), `49:14 ODV` (`destiny`), `49:15` (`2× Sheol`, K/Q `וְצוּרָם`, `OLV` `shall`), `49:16` (`1× Sheol`, `\nSelah`), `49:19` (Hebrew enallage 2ms `you`), `49:20 ODV` (`who will never see...`), `50:3 OLV/ODV` (indicative rendering of `וְאַל־יֶחֱרַשׁ`, matching Swete future), `50:4 ODV` (`witness the trial of`), `50:5` (`over`/`through` sacrifice), `50:9` (`OLV: from your house,` preserved; `young bull` = `פַר`), `50:11 ODV` (`flies across`), `50:17 ODV` (`my discipline`), `50:18` (gnomic present shift), `50:21` (future/present yiqtol), `51:2 ODV` (`composed... confronted`), `51:7 ODV` (`already entangled in guilt`), `51:10 OLV` (`dance again`), `51:13 ODV` (`never take... away`), `51:14` (doublet for `נְדִיבָה`), `51:16 ODV` (`sing out loud about`), `51:19 ODV` (`sacrifice` sg., matching Swete `θυσία`), `52:4 ODV` (`honed to a keen edge`), `52:9` (`ruinous/destructive schemes` = `בְּהַוָּתוֹ`), `52:11 OLV` (`await your name` = `וַאֲקַוֶּה שִׁמְךָ`), `53:2` (authentic MT singular `fool` → plural `they`), `53:5` (gnomic present), `53:6` (Hebrew pausal 2ms `you`), `53:7 ODV` (indicative future matching Swete `ἀγαλλιάσεται... εὐφρανθήσεται`), `54:6` (`beth essentiae`), `54:7` (3rd→2nd shift + K/Q `יָשִׁיב`), `54:8` (`H3068` + 2ms `you`).

---

## 2. Stage 2 Complete Itemized Surgical Fixes (`8` Edits Across `3` Files)

All `8` edits are minimal, source-verified against WLC Hebrew and true Swete `Psa 48–53` CSV, preserve **all `15/15` Pass 2A edits** (zero `exegetical_note` touched; `50:9 OLV` `from your house,` untouched), and preserve **all Pass 2B clean-room de-echoing** with zero new tier collisions.

| # | Ref | Tier | Source Basis (MT / Swete) | Before | After |
|---:|---|---|---|---|---|
| 1 | **`49:12`** | `OLV` | MT asyndetic `קָרְאוּ בִשְׁמוֹתָם עֲלֵי אֲדָמוֹת` (no concessive); Swete `48:12` `ἐπεκαλέσαντο` | `though they named entire estates after themselves.` | `and they named entire estates after themselves.` |
| 2 | **`49:14`** | `OLV` | MT `כֵּסֶל לָמוֹ וְאַחֲרֵיהֶם בְּפִיהֶם יִרְצוּ` (plural antecedent for `their`) | `Such is the path of self-assured folly,\nand of successors who applaud their sayings.\nSelah` | `Such is the path of the foolishly confident,\nand of successors who applaud their sayings.\nSelah` |
| 3 | **`50:18`** | `ODV` | MT `וְעִם מְנָאֲפִים חֶלְקֶךָ` (`חֶלְקֶךָ` = *your share/portion*) | `and you side right up alongside adulterers.` | `and you take your share right beside adulterers.` |
| 4 | **`50:23`** | `OLV` | MT Hiphil 1cs `אַרְאֶנּוּ בְּיֵשַׁע אֱלֹהִים`; Swete `49:23` `δείξω αὐτῷ` (restores divine 1st-person agency) | `and the one who sets his path in order shall witness God’s deliverance.”` | `and to whoever sets his path in order I will grant sight of God’s deliverance.”` |
| 5 | **`50:23`** | `ODV` | MT Hiphil 1cs `אַרְאֶנּוּ` (restores 1st-person agency + removes tautology `saving rescue`) | `and whoever directs their way rightly will see God’s saving rescue.”` | `and when people direct their way rightly, I will let them witness God’s rescue.”` |
| 6 | **`51:4`** | `ODV` | MT `וּמֵחַטָּאתִי טַהֲרֵנִי` (idiomatic English for `מִן` + purity) | `and make me spotless from my sin.` | `and leave me spotless, free from my sin.` |
| 7 | **`51:6`** | `OLV` | MT `לְךָ לְבַדְּךָ חָטָאתִי`; Swete `50:6` `σοὶ μόνῳ ἥμαρτον` (fixes `Toward you` + unanchored `this sin`) | `Toward you, and you alone, have I committed this sin;` | `It is against you, and you alone, that I have sinned;` |
| 8 | **`51:9`** | `OLV` | MT `תְּכַבְּסֵנִי וּמִשֶּׁלֶג אַלְבִּין`; Swete `50:9` `καὶ ὑπὲρ χιόνα λευκανθήσομαι` (fixes dangling participle; restores 1st-person subject) | `wash me thoroughly, outshining the whiteness of snow.` | `wash me thoroughly, till I outshine the snow.` |

---

## 3. Hard-Lock & Hygiene Verification Matrix

| Gate | Expected | Verified Result | Status |
|---|---|---|---|
| Prose / Poetry | `prose=8` (`49:1, 51:1–2, 52:1–2, 53:1, 54:1–2`, `0` `\n`) / `poetry=84` (Cat B `50:1`, exact line parity) | `prose=8` (`0` `\n`), `poetry=84` (exact parity) | **PASS** |
| Poetic Body Line Collisions | `0` collisions (excl. `Selah` & Cat B `50:1` title line) | `0` collisions across all `84` poetic verses | **PASS** |
| `H3068` (`יְהוָה`) | `H3068=2` (`50:1, 54:8`): `OAV: 2 YHWH`, `OLV/ODV: 2 Yahweh`, `0` `LORD` | `H3068=2`; `OAV=2 YHWH`, `OLV=2 Yahweh`, `ODV=2 Yahweh`, `LORD=0` | **PASS** |
| `H430` (`אֱלֹהִים`) | `H430=31` | `src H430=31` | **PASS** |
| `H7585` (*Sheol*) | `49:15` `2× Sheol` + `49:16` `1× Sheol` (`3/3` across all `3` tiers) | `OAV=3`, `OLV=3`, `ODV=3` (`49:15`: `2×`, `49:16`: `1×`) | **PASS** |
| `H5542` (*Selah*) | `6/6` (`49:14, 49:16, 50:6, 52:5, 52:7, 54:5` dedicated `\nSelah`) | `6/6` across all `3` tiers | **PASS** |
| Ketiv / Qere | `3/3` (`49:15, 51:4, 54:7`) | `kq_ok: 3, kq_total: 3, kq_pairs: 3` | **PASS** |
| Masculine `you` (pausal `2ms`) | `5/5` (`49:19, 50:7, 50:12, 53:6, 54:8`) | `5/5` verified across all `3` tiers | **PASS** |
| Pass 2A Preservation | `15/15` edits (`16/16` substring checks, incl. `50:9 OLV` `from your house,`, `19/19` `x-paseq`, `51:6` note, `53:4` note) | `16/16` verified verbatim | **PASS** |
| Curly Quotes / ASCII Quotes | Balanced curly quotes, `0` ASCII quotes | `open_d=7, close_d=7` per tier; `0` ASCII quotes (`"`/`'`) across tiers & notes | **PASS** |
| Clean-Room & Register Locks | `0` single `[...]` in `OLV`/`ODV`, `0` `ODV` `shall`/contractions/vocative `O`, `0` `voc_O`, `0` doubled words, `0` markdown `*`/`_` | `0` violations across all `92` verses | **PASS** |
| Final `auditor_model` Stamp | Exact required string on all `6` chapters | Exact string verified on `ch_49`–`ch_54` (`auditor_ok: 6`) | **PASS** |

---

## 4. Exact Post-Stamp Verifier Output

### `verify_wisdom.verify_range("PSA", range(49, 55))`
```python
{'book': 'PSA', 'chapters': 6, 'verses': 92, 'issues': [], 'warnings': [], 'info': [],
 'h3068': 2, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 2, 'olv_yahweh': 2, 'odv_yahweh': 2,
 'poetry': 84, 'sheol_ok': 2, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 6}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`49–54`)
```text
ch_49: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' errs=[] warns=[]
ch_50: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' errs=[] warns=[]
ch_51: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' errs=[] warns=[]
ch_52: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' errs=[] warns=[]
ch_53: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' errs=[] warns=[]
ch_54: auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)' errs=[] warns=[]
```
