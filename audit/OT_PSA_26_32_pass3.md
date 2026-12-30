# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification Audit — Psalms 26–32 (`B5`)

- **Scope:** `translations/ot/PSA/ch_26.json` through `ch_32.json` (`7` chapters, `95` MT verses: `2` prose [`30:1, 31:1`] / `93` poetic incl. Cat. B inline-heading verses `26:1, 27:1, 28:1, 29:1, 32:1`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `exports/audit/OT_PSA_26_32_pass2a.md` (`9/9` edits intact), `exports/audit/OT_PSA_26_32_pass2b.md` (de-echoing preserved)
- **Protocol:** Strict Two-Stage Blind Back-Translation (Stage 1 English-only read from extracted `analytical` / `literary` / `dynamic` strings with zero exposure to `data/ot/PSA/`, Swete CSV, `exegetical_note`, or Pass 2A/2B reports; Stage 2 direct check against `data/ot/PSA/ch_26..32.json`, true Swete CSV **`Psa 25–31`**, and Pass 2A/2B reports)
- **Surgical Edits Applied:** **`7` edits across `4` files** (`ch_26`: `1`; `ch_27`: `3`; `ch_31`: `2`; `ch_32`: `1`). All `95` `exegetical_note` fields (including all `9/9` Pass 2A apparatus edits) remain 100% untouched.
- **Final Certification Stamp (`auditor_model` across all `7` files):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 Blind Back-Translation Flags & Stage 2 Source Verdicts (`23` Flags)

| ID | Ref | Tier(s) | Stage 1 Blind Flag (English-Only) | Stage 2 Source Check (MT / Swete `Psa 25–31`) | Verdict |
|---|---|---|---|---|---|
| `S1-1` | `26:9` | `OLV` | `nor fold my life among people of bloodshed` — `"fold"` reads tender/protective rather than sweeping away in judgment; gender/noun shift vs. `26:10` `men whose hands`. | MT `וְעִם־אַנְשֵׁי דָמִים חַיָּי` governed by `אַל־תֶּאֱסֹף` (`ʾāsap`, gather/remove/sweep away); Swete `25:9` `μὴ συναπολέσῃς ... μετὰ ἀνδρῶν αἱμάτων`. | **FIX** → `nor sweep my life away with men of blood,` |
| `S1-2` | `27:2` | `OLV` | `they alone faltered and went down` — narrows emphatic `"they themselves"`. | MT `הֵמָּה כָשְׁלוּ וְנָפָלוּ` (`hēmmāh` emphatic 3mp). Expresses reversal sharply; breaks ESV/NIV echo cleanly. | **HOLD** |
| `S1-3` | `27:3` | `ODV` | `Even if an entire army surrounds my camp` — introduces unattested `"my camp"`. | MT `אִם־תַּחֲנֶה עָלַי מַחֲנֶה` (“though an encampment encamps against me”); Swete `26:3` `ἐὰν παρατάξηται ἐπ᾽ ἐμὲ παρεμβολή`. | **FIX** → `Even if an entire army sets up camp against me,` |
| `S1-4` | `27:4` | `OLV` | `to behold Yahweh’s delight` — blind ambiguity (reads as *what delights Yahweh* rather than Yahweh’s own beauty/pleasantness). | MT `לַחֲזוֹת בְּנֹעַם־יְהוָה` (`nōʿam`, H5278); Swete `26:4` `τοῦ θεωρεῖν με τὴν τερπνότητα τοῦ κυρίου`. | **FIX** → `to behold Yahweh’s loveliness and to inquire within his temple.` |
| `S1-5` | `27:5` | `OLV` | `in the secret nook of his tent` — `"nook"` reads cozy/diminutive vs. sacred sanctuary. | MT `בְּסֵתֶר אָהֳלוֹ` (`sēter`, H5643, hiding-place/inner recess); Swete `26:5` `ἐν ἀποκρύφῳ τῆς σκηνῆς αὐτοῦ`. | **FIX** → `he conceals me in the secret recess of his tent;` |
| `S1-6` | `27:8` | `OLV` | `Of you my heart has spoken ... Your face alone, Yahweh, I seek` — slight interpretive smoothing of crux. | MT `לְךָ אָמַר לִבִּי בַּקְּשׁוּ פָנָי` (crux explicitly documented in `exegetical_note`); natural, dignified, de-echoed. | **HOLD** |
| `S1-7` | `27:13` | `ODV` | `while I still live in this world` — temporal shift of `"land of the living"`. | MT `בְּאֶרֶץ חַיִּים` (mortal life before Sheol); faithful dynamic equivalent, clears ESV/NIV echo. | **HOLD** |
| `S1-8` | `27:14` | `ODV` | `keep waiting on Yahweh` — slight idiom variation vs. `wait-eagerly`. | MT `וְקַוֵּה אֶל־יְהוָה` (Piel `qāwâ`); natural contemporary register. | **HOLD** |
| `S1-9` | `28:8` | All | `strength to them` — antecedent (`his people`) not in v. 7, arrives in v. 9. | MT `יְהוָה עֹז־לָמוֹ` (anticipatory 3mp `lāmô`; Swete `27:8` `τοῦ λαοῦ αὐτοῦ` reflects `lĕʿammô`). Faithfully preserves MT and documented in `exegetical_note`. | **HOLD** |
| `S1-10` | `29:2` | `ODV` | `arrayed in holy splendor` — assigns splendor to worshipers. | MT `בְּהַדְרַת־קֹדֶשׁ` (allows either divine majesty or sacred attire per `exegetical_note`). | **HOLD** |
| `S1-11` | `29:6` | `OAV`/`OLV` | `makes them skip` / `sets them vaulting` — antecedent looks back to v. 5 cedars rather than mountains. | MT `וַיַּרְקִידֵם` (cataphoric 3mp suffix unpacked in colon 2 as `Lebanon and Sirion`); `OAV`/`OLV` keep Hebrew syntax, `ODV` unpacks dynamically. | **HOLD** |
| `S1-12` | `29:7` | `ODV` | `splits the storm clouds / with forked flashes of lightning` — paraphrases `"flames of fire"`. | MT `חֹצֵב לַהֲבוֹת אֵשׁ` (storm-theophany lightning metaphor); clear dynamic equivalence, zero theological drift. | **HOLD** |
| `S1-13` | `30:6` | `OLV`/`ODV` | `a whole lifetime` / `lifelong vitality` / `sorrow may stay overnight` — freshly de-echoed nuance check. | MT `חַיִּים בִּרְצוֹנוֹ בָּעֶרֶב יָלִין בֶּכִי` (moment vs. enduring life; weeping lodges overnight). Vivid, faithful, zero echo. | **HOLD** |
| `S1-14` | `31:4` | `OLV`/`ODV` | `gently` added to `guide`. | MT `וּתְנַהֲלֵנִי` (Piel `nāhāl`, H5095: “guide gently, sustain”); source-verified. | **HOLD** |
| `S1-15` | `31:5` | `OLV` | **MOOD SHIFT:** `Draw me clear of the snare...` reads as **imperative**, whereas `OAV`/`ODV` are **future indicative**. | MT `תּוֹצִיאֵנִי` (`HVhi2ms/Sp1cs`, Hiphil *yiqtol* 2ms indicative, NOT imperative/jussive); Swete `30:5` `ἐξάξεις με` (**future indicative**). | **FIX** → `You will draw me clear of the snare they laid in secret,` |
| `S1-16` | `31:10` | `OLV` | `grief dims my eye, my soul, and my belly alike` — awkward zeugma (`"dims ... my belly"`). | MT `עָשְׁשָׁה בְכַעַס עֵינִי נַפְשִׁי וּבִטְנִי` (`ʿāšēš`, H6244, “waste away, grow dim/consumed”, `3×` OT all Ps). | **FIX** → `grief consumes my eye, my soul, and my belly alike.` |
| `S1-17` | `31:12` | `OLV` | `All my enemies have turned me into a mockery` — mild agency shift. | MT `מִכָּל־צֹרְרַי הָיִיתִי חֶרְפָּה`; natural literary rendering of causal `min`. | **HOLD** |
| `S1-18` | `31:24` | `OLV` | `in full abundance` — ironic positive connotation for punishment. | MT `וּמְשַׁלֵּם עַל־יֶתֶר עֹשֵׂה גַאֲוָה` (`ʿal-yeter`, lit. “upon excess / in full abundance”); faithful to Hebrew idiom. | **HOLD** |
| `S1-19` | `32:2` | `ODV` | `whose guilt Yahweh no longer holds against them` — inserts `"no longer"` (implies prior reckoning turned off). | MT `לֹא יַחְשֹׁב יְהוָה לוֹ עָוֺן` (`lōʾ yaḥšōb`, timeless negation); Swete `31:2` & `Rom 4:8` `οὐ μὴ λογίσηται`. | **FIX** → `What deep joy belongs to anyone whose guilt Yahweh does not hold against them,` |
| `S1-20` | `32:3` | `ODV` | `While I stayed silent about my sin` — adds `"about my sin"`. | MT `כִּי־הֶחֱרַשְׁתִּי`; clear dynamic contextualization pointing to vv. 1–2, 5. | **HOLD** |
| `S1-21` | `32:6` | `ODV` | `they will never reach the one who prays` — replaces `"him"`. | MT `אֵלָיו לֹא יַגִּיעוּ`; clear dynamic antecedent resolution. | **HOLD** |
| `S1-22` | `32:7` | `OLV` | `ringing me round` — echoes `32:10` `rings round`. | MT `תְּסוֹבְבֵנִי` (`sābab`, echoed intentionally in `32:10`). Preserves Hebrew self-echo. | **HOLD** |
| `S1-23` | `32:9` | `OLV` | `Do not prove senseless...` — cadence & sense check. | MT `אַל־תִּהְיוּ כְּסוּס כְּפֶרֶד אֵין הָבִין ... עֶדְיוֹ לִבְלוֹם בַּל קְרֹב אֵלֶיךָ`; crisp, faithful, fresh. | **HOLD** |

*(Additional check on freshly de-echoed `31:6`: `OLV` `My spirit I deposit in your hand;` accurately reflects Hiphil `אַפְקִיד` [`H6485`, place in deposit/safekeeping], preserves `spirit` for `Luke 23:46`, and breaks commercial echoes — **HOLD**.)*

---

## 2. Exact Surgical Edits Applied (`7` Replacements across `4` Files)

1. **`ch_26.json` — `PSA 26:9` (`literary`):** `nor fold my life among people of bloodshed,` → `nor sweep my life away with men of blood,`
2. **`ch_27.json` — `PSA 27:3` (`dynamic`):** `Even if an entire army surrounds my camp,` → `Even if an entire army sets up camp against me,`
3. **`ch_27.json` — `PSA 27:4` (`literary`):** `to behold Yahweh’s delight and to inquire within his temple.` → `to behold Yahweh’s loveliness and to inquire within his temple.`
4. **`ch_27.json` — `PSA 27:5` (`literary`):** `he conceals me in the secret nook of his tent;` → `he conceals me in the secret recess of his tent;`
5. **`ch_31.json` — `PSA 31:5` (`literary`):** `Draw me clear of the snare they laid in secret,` → `You will draw me clear of the snare they laid in secret,`
6. **`ch_31.json` — `PSA 31:10` (`literary`):** `grief dims my eye, my soul, and my belly alike.` → `grief consumes my eye, my soul, and my belly alike.`
7. **`ch_32.json` — `PSA 32:2` (`dynamic`):** `What deep joy belongs to anyone whose guilt Yahweh no longer holds against them,` → `What deep joy belongs to anyone whose guilt Yahweh does not hold against them,`

*(Zero edits made to `ch_28.json`, `ch_29.json`, `ch_30.json`, or any `exegetical_note` field. None of the `7` edits created any new `OLV/ODV >= 6w` overlap.)*

---

## 3. Hard Locks, Hygiene & Exact Stamp Confirmation

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `7` ch / `95` vv (`26:12, 27:14, 28:9, 29:11, 30:13, 31:25, 32:11`) | `7` ch / `95` vv | PASS |
| Prose / Poetry Parity | `2` prose (`30:1, 31:1`, `0` `\n`) / `93` poetic (Cat. B `26:1, 27:1, 28:1, 29:1, 32:1` exact line parity `>= 2` `\n`) | `2` prose / `93` poetic (exact parity) | PASS |
| `H3068` (`יְהוָה`) | `65` (`OAV: 65 YHWH`, `OLV/ODV: 65 Yahweh`, `0` `LORD`) | `OAV=65, OLV=65, ODV=65, LORD=0` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `Sheol` (`H7585`) | `2/2` (`30:4, 31:18` across ALL `3` tiers) | `2/2` (`[(30, 4), (31, 18)]`) | PASS |
| `Selah` (`H5542`) | `3/3` (`32:4, 5, 7` dedicated `\nSelah` across ALL `3` tiers) | `3/3` (`[(32, 4), (32, 5), (32, 7)]`) | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`26:2, 30:4`) | `2/2` (`kq_ok=2, kq_total=2, kq_pairs=2`) | PASS |
| `31:20` False `Sp2fs` (`בָּךְ`) | Masculine/neutral `you` across all `3` tiers | Verified (`you/your`, `0` feminine markers) | PASS |
| Pass 2A Edits Intact | `9/9` verbatim across `ch_26, 27, 28, 29, 32` | `9/9` verified intact | PASS |
| Typography & Hygiene | `0` ASCII quotes, balanced curly quotes (incl. multi-verse `30:10–11`), `0` single `[...]` in `OLV`/`ODV`, `0` ODV `shall`/contractions/vocative `O`, `0` doubled words, `0` markdown `*`/`_` in `exegetical_note` | `0` violations across all `95` verses | PASS |
| `OLV/ODV >= 6w` Overlaps | Superscription lines only | Only `27:1` (`of david yahweh is my light and`) and `30:1` (`a psalm a song for the dedication of the`) | PASS |
| Final `auditor_model` Stamp | Exact required string on all `7` files | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (`7/7`) | PASS |

---

## 4. Post-Stamp Official Verifier Output

- **`verify_wisdom.verify_range("PSA", range(26, 33))`:**
  ```python
  {'book': 'PSA', 'chapters': 7, 'verses': 95, 'issues': [], 'warnings': [], 'info': [],
   'h3068': 65, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 65, 'olv_yahweh': 65, 'odv_yahweh': 65,
   'poetry': 93, 'sheol_ok': 2, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 7}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 26`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 27`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=14`, `errs=[]`, `warns=[]`
  - `PSA 28`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=9`, `errs=[]`, `warns=[]`
  - `PSA 29`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=11`, `errs=[]`, `warns=[]`
  - `PSA 30`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=13`, `errs=[]`, `warns=[]`
  - `PSA 31`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=25`, `errs=[]`, `warns=[]`
  - `PSA 32`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=11`, `errs=[]`, `warns=[]`

## 5. Final Certification

**CERTIFIED — PASS 3 COMPLETE (`0` errors, `0` warnings, `auditor_ok: 7/7`).** Psalms Batch B5 (`PSA 26–32`) is finalized and ready for downstream compilation/export.
