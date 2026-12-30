# Pass 2A — Fidelity, Source-Text & Glossary Audit: Deuteronomy 22–23 (`DEU 22–23`)

- **Scope:** `DEU 22:1–29` (29 vv, 437 WLC tokens) + `DEU 23:1–26` (26 vv, 339 WLC tokens) = **2 chapters, 55 verses, 776 WLC tokens**
- **Source Files (read-only):** `data\ot\DEU\ch_22.json`, `ch_23.json`
- **Translation Files (edited in place):** `json/ot/DEU/ch_22.json`, `ch_23.json`
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_12_26.md`
- **Translator Model:** `Gemini Neon (XHigh)` | **`auditor_model`:** `""` (preserved blank — stamped only at Pass 3)
- **Final Automated Gate Status:** `export_bible.audit_ot_chapter('DEU', 22)` = **0 errors, 0 warnings**; `export_bible.audit_ot_chapter('DEU', 23)` = **0 errors, 0 warnings**
- **Total Surgical Edits Applied:** **4** (2 in `ch_22.json`, 2 in `ch_23.json`)

---

## 1. Executive Summary & Hard-Lock Matrix

| Gate | `DEU 22` | `DEU 23` | Combined | Status |
| :--- | :---: | :---: | :---: | :---: |
| Verses / WLC Tokens | 29 / 437 | 26 / 339 | 55 / 776 | PASS |
| `H3068` (`יהוה`) `OAV=YHWH` / `OLV=Yahweh` / `ODV=Yahweh` | 1 / 1 / 1 (`22:5#14`) | 16 / 16 / 16 (`vv. 2, 3[2×], 4[2×], 6[3×], 9, 15, 19[2×], 21, 22[2×], 24`) | 17 / 17 / 17 | PASS |
| Forbidden all-caps `LORD` | 0 | 0 | 0 | PASS |
| `H3069` / `H3050` / `H136` | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | PASS |
| `H430` (`אֱלֹהִים`) | 1 (`22:5#15`, *God*) | 10 (`vv. 6[3×], 15, 19[2×], 21, 22[2×], 24`, *God*) | 11 | PASS |
| `H113` (`אָדוֹן`, human master) | 0 | 2 (`23:16#5, #10` → lowercase `his master` across all 3 tiers) | 2 | PASS |
| Poetic Verses (`is_poetry: true` / `\n`) | 0 / 0 | 0 / 0 | 0 / 0 | PASS |
| Masoretic *Ketiv/Qere* Pairs / Verses | **13 pairs / 11 vv** | 0 / 0 | **13 / 11** | PASS |
| Swete LXX Populated Slots | 29 / 29 (1:1 aligned) | **23 / 26** (triple offset verified) | 52 / 55 | PASS |
| Single `[...]` in `OLV` / `ODV` | 0 | 0 | 0 | PASS |
| `\bshall\b` / Contractions in `ODV` | 0 / 0 | 0 / 0 | 0 / 0 | PASS |
| Straight ASCII quotes (`'` / `"`) | 0 | 0 | 0 | PASS |
| Double curly quotes (`“`/`”`) balance | OAV 2/2, OLV 2/2, ODV 2/2 | OAV 0/0, OLV 0/0, ODV 0/0 | 100% balanced | PASS |
| Single curly quotes (`‘`/`’`) balance | 100% balanced (nested `22:17` 1/1 all tiers) | 100% balanced | 100% balanced | PASS |
| Stray markdown `*` / `_` (tiers & notes) | 0 | 0 | 0 | PASS |
| Doubled adjacent words | 0 | 0 | 0 | PASS |
| Word-ratio range (`0.85–4.20` gate) | `1.20` (`22:12` ODV) – `3.22` (`22:27` ODV) | `1.16` (`23:11` ODV) – `3.17` (`23:25` OAV) | All inside bounds | PASS |
| `export_bible.audit_ot_chapter` | `0 errors, 0 warnings` | `0 errors, 0 warnings` | `0 / 0` | PASS |
| `auditor_model` | `""` | `""` | `""` | PASS |

---

## 2. Itemized Surgical Edits Applied (4 Total)

All edits are genuine, source-verified fixes; zero cosmetic rewrites were performed.

| # | File | Verse | Field | Before | After | Source Rationale |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | `ch_22.json` | `22:2` | `exegetical_note` | `until the owner inquiries after it` | `until the owner inquires after it` | Typo fix (noun `inquiries` used where verb `inquires` is required). |
| 2 | `ch_22.json` | `22:8` | `analytical` | `place blood [bloodguilt] upon your [sg.] house` | `place blood [bloodguilt] in your [sg.] house` | Hyper-literal OAV preposition fidelity for Hebrew `בְּבֵיתֶךָ` (`בְּ` = *in*; Swete LXX `ἐν τῇ οἰκίᾳ σου`). `OLV`/`ODV` retain idiomatic `upon`. |
| 3 | `ch_23.json` | `23:5` | `exegetical_note` | `contrast 2:28–29 where only Moabite cities east of the Arnon sold food/water for money rather than offering hospitable welcome` | `contrast 2:28–29 where the Moabites living in Ar (alongside the descendants of Esau in Seir) sold food and water for money rather than offering hospitable welcome` | Precision alignment with `DEU 2:28–29` (*the descendants of Esau who live in Seir and the Moabites who live in Ar*), correcting the imprecise phrase `only Moabite cities east of the Arnon`. |
| 4 | `ch_23.json` | `23:17` | `exegetical_note` | `μετὰ σοῦ κατοικήσει, ἐν ὑμῖν· κατοικήσει οὗ ἐὰν ἀρέσῃ αὐτῷ)` | `μετὰ σοῦ κατοικήσει, ἐν ὑμῖν· κατοικήσει οὗ ἐὰν ἀρέσῃ αὐτῷ, οὐ θλίψεις αὐτόν)` | Completes the verbatim Swete LXX slot `23:16` quotation (which previously dropped the final clause `, οὐ θλίψεις αὐτόν` without an ellipsis). |

---

## 3. Audit of All 11 *Ketiv/Qere* Verses (13 Pairs) + `22:19` Sole Plene `הַנַּעֲרָה`

Verified directly against `data/ot/DEU/ch_22.json` `ketiv_qere` metadata, token surfaces, Unicode vocalization codepoints, and `translations/ot/DEU/ch_22.json` tiers and notes.

| Verse | Token(s) | *Ketiv* | *Qere* (Followed) | Vocalization Check | `Ketiv` + `Qere` in Note | Main-Tier Rendering |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- |
| `22:15` | `#3`, `#8` (2×) | `הנער`, `הנער` | `הַנַּעֲרָה`, `הַנַּעֲרָה` | `hatef-patah` (`U+05B2`) | YES | `young-woman` / `young woman` |
| `22:16` | `#3` | `הנער` | `הַנַּעַרָה` | **full `patah` (`U+05B7`)** verified! | YES | `young-woman` / `young woman` |
| `22:20` | `#9` | `לנער` | `לַנַּעֲרָה` | `hatef-patah` (`U+05B2`) | YES | `young-woman` / `young woman` |
| `22:21` | `#3` | `הנער` | `הַנַּעֲרָה` | `hatef-patah` (`U+05B2`) | YES | `young-woman` / `young woman` |
| `22:23` | `#3` | `נער` | `נַעֲרָה` | `hatef-patah`; masc. verb `יִהְיֶה` (`#2`) noted | YES | `young-woman` / `young woman` |
| `22:24` | `#13` | `הנער` | `הַנַּעֲרָה` | `hatef-patah`; *Qere Perpetuum* `הַהִוא` (`#7`) noted | YES | `young-woman` / `young woman` |
| `22:25` | `#6` | `הנער` | `הַנַּעֲרָה` | `hatef-patah` | YES | `young-woman` / `young woman` |
| `22:26` | `#1`, `#6` (2×) | `ולנער`, `לנער` | `וְלַנַּעֲרָה`, `לַנַּעֲרָה` | `hatef-patah`; LXX minus `#1–4` noted | YES | `young-woman` / `young woman` |
| `22:27` | `#5` | `הנער` | `הַנַּעֲרָה` | `hatef-patah` | YES | `young-woman` / `young woman` |
| `22:28` | `#4` | `נער` | `נַעֲרָה` | `hatef-patah` | YES | `young-woman` / `young woman` |
| `22:29` | `#6` | `הנער` | `הַנַּעֲרָה` | `hatef-patah` (13th pair) | YES | `young-woman` / `young woman` |

- **Full-Torah `H5291` Fem. Sg. Check (`22` tokens total):** `GEN` = 8× *Qere Perpetuum* (`הַנַּעֲרָ`/`לַנַּעֲרָ`); `DEU 22:15–29` = 13× explicit *Ketiv/Qere*; **`DEU 22:19#7` (`הַנַּעֲרָה`)** = **sole plene feminine singular in the Torah** (verified & documented!).
- **Unicode Check on `22:29#17` (`שַׁלְּחָה`):** Confirmed final `ה` (`U+05D4`) lacks `U+05BC` mappiq, matching the note claim.

---

## 4. Cruces, Morphological Mis-Tags & Glossary Fidelity Audit

### 4.1 Morphological Mis-Tags & Required Lexical Overrides
| Ref | Token & WLC Tag | Verified Reading | Rendered & Noted |
| :---: | :--- | :--- | :---: |
| `22:3#14` | `מִמֶּנּוּ` (`HR/Sp1cp` mis-tag) | 3ms *from him* (LXX `παρ᾽ αὐτοῦ`) | PASS (`from him` / `he loses`; noted) |
| `22:7#8, #11` | `לָךְ` bis (`HR/Sp2fs` mis-tag) | 2ms pausal *for yourself / with you* | PASS (2ms; noted) |
| `22:9#6` | `תִּקְדַּשׁ` (`HVqi2fs` mis-tag) | Qal yiqtol 3fs *become forfeited* (subj. `הַמְלֵאָה`) | PASS (3fs; noted) |
| `22:10#2` | `תַחֲרֹשׁ` (`H2790` OSHB *be silent*) | `H2790a` *plow* (LXX `ἀροτριάσεις`) | PASS (`plow` all 3 tiers; noted) |
| `22:12#3` | `לָּךְ` (`HR/Sp2fs` mis-tag) | 2ms pausal *for yourself* | PASS (2ms; noted) |
| `22:17` | Nested quotation (`לֵאמֹר`) | Double quotes for father’s speech, single curly quotes `‘...’` for husband’s claim | PASS (all 3 tiers balanced) |
| `22:21#20, 22#17, 24#29` | `וּבִעַרְתָּ` (`H1197` OSHB *be brutish*) | Piel `H1197a` *purge* | PASS (`purge` all 3 tiers; noted) |
| `22:24#25, 29#14` | `עִנָּה` / `עִנָּהּ` (`H6031` OSHB *be occupied*) | Piel `H6031b` *violated / dishonored* | PASS (`violated` all 3 tiers; noted) |
| `22:25#8–9` | `וְהֶחֱזִיק־בָּהּ` (`H2388` Hiphil) | *seizes her by force / overpowers her* (LXX `βιασάμενος`) | PASS (`seizes [overpowers]` / `seizes her by force` / `overpowers her`) |
| `22:26#15` | `וּרְצָחוֹ נֶפֶשׁ` (`H7523` + `H5315`) | *murders him [as to] life* (premeditated murder) | PASS (`murders him` all 3 tiers) |
| `22:28#9` | `וּתְפָשָׂהּ` (`H8610` Qal) | *seizes her* (NOT *seduces*; LXX `βιασάμενος` + sg. `εὑρεθῇ` noted) | PASS (`seizes her` all 3 tiers; noted) |
| `23:3#3` | `מַמְזֵר` (`H4464` OSHB *bastard*) | *one born of a forbidden union* (no derogatory `bastard` in main tiers) | PASS (all 3 tiers clean) |
| `23:5#18` | `בְּעוֹר` (`H1160` OSHB *a burning*) | proper name *Beor* | PASS (`Beor` all 3 tiers; noted) |
| `23:15#17–18` | `עֶרְוַת דָּבָר` | *anything indecent* (lit. *nakedness of a thing*, twin of `24:1`) | PASS (all 3 tiers; noted) |
| `23:16–17` | Runaway slave asylum (`2× H113`) | `his master` lowercase; election-formula echo at `23:17` | PASS (`ch_23:17` LXX quote completed) |
| `23:18` | `קְדֵשָׁה` / `קָדֵשׁ` | *cult/shrine prostitute*; LXX double translation (`πόρνη/πορνεύων` + `τελεσφόρος/τελισκόμενος`) | PASS (verified verbatim vs. slot `23:17`) |
| `23:20–21` | `נָשַׁךְ` (`H5391` OSHB *bite fatally*) | Hiphil *charge interest* | PASS (`charge interest` all 3 tiers; noted) |
| `23:22#14` | `מֵעִמָּךְ` (`HR/R/Sp2fs` mis-tag) | 2ms pausal *from you* | PASS (2ms; noted) |
| `23:25–26` | Vineyard & grain plucking | `מְלִילֹת` (`H4425` *heads of grain*); `תָנִיף` (`H5130` *wield*, overriding *besprinkle*); `Matt 12:1` cited | PASS (all 3 tiers; noted) |

### 4.2 Full-OT Hapax & Rare-Word Claims Verified
| Strong’s | Lemma | Verse | Actual WLC OT Count | Apparatus Claim | Status |
| :---: | :--- | :---: | :---: | :--- | :---: |
| `H4624` | `מַעֲקֶה` | `22:8` | 1 (`DEU 22:8`) | OT hapax | PASS |
| `H8162` | `שַׁעַטְנֵז` | `22:11` | 2 (`LEV 19:19; DEU 22:11`) | only here & Lev 19:19 | PASS |
| `H1434` | `גְּדִלִים` | `22:12` | 2 (`DEU 22:12; 1 Kgs 7:17`) | elsewhere only 1 Kgs 7:17 | PASS |
| `H1795` | `דַּכָּא` | `23:2` | 1 (`DEU 23:2`) | OT hapax | PASS |
| `H8212` | `שָׁפְכָה` | `23:2` | 1 (`DEU 23:2`) | OT hapax | PASS |
| `H4464` | `מַמְזֵר` | `23:3` | 2 (`DEU 23:3; ZEC 9:6`) | only here & Zech 9:6 | PASS |
| `H7137` | `קָרֶה` | `23:11` | 1 (`DEU 23:11`) | OT hapax | PASS |
| `H240` | `אָזֵן` | `23:14` | 1 (`DEU 23:14`) | OT hapax | PASS |
| `H4425` | `מְלִילָה` | `23:26` | 1 (`DEU 23:26`) | OT hapax | PASS |

### 4.3 Token-Index (`#N`) Verification
Every single `#N` reference across all 55 verses of `ch_22.json` and `ch_23.json` (72 in-verse + 5 cross-verse citations) was programmatically cross-checked against `data/ot/DEU/ch_22.json` and `ch_23.json`: **77/77 exact matches (0 off-by-one errors, 0 out-of-bounds indices)**.

---

## 5. `ch_23` Triple Swete LXX Offset Verification

Programmatically verified every Greek quotation in `ch_22.json` and `ch_23.json` against the actual ingested Swete LXX slots (`lxx_text`):

1. **Global `-1` Shift:** MT `23:1` = Eng/LXX `22:30` (absent from both `ch_22.json` and `ch_23.json`). Slots `23:1`, `23:3–11`, and `23:13–23` hold Swete LXX for MT `23:2`, `23:4–12`, and `23:14–24` respectively. **Every single citation aligns strictly to its true MT-matched verse!**
2. **Three Empty Slots (`has_lxx_text: false`):**
   - Slot `23:2` (LXX `23:2` = MT `23:3` `מַמְזֵר`) — explicitly flagged unpopulated.
   - Slot `23:12` (LXX `23:12` = MT `23:13` camp latrine) — explicitly flagged unpopulated.
   - Slot `23:26` (tail of `-1` shift) — explicitly flagged unpopulated.
3. **Verse Swap at `23:24–25`:**
   - Slot `23:24` holds Swete LXX `23:24` (`ἀμητὸν ... στάχυς ... δρέπανον`) = **MT `23:26`** (standing grain) — quoted verbatim inside `23:26` `exegetical_note`!
   - Slot `23:25` holds Swete LXX `23:25` (`ἀμπελῶνα ... σταφυλὴν ... ἄγγος`) = **MT `23:25`** (vineyard) — quoted verbatim inside `23:25` `exegetical_note`!
4. **Zero misattributed LXX quotes** across all 55 verses. (Note: `23:17` quote was completed with `, οὐ θλίψεις αὐτόν` in Edit #4.)

---

## 6. Strict Anti-Lacuna Qumran & Papyrus Verification (`brief_12_26.md` §7.1)

Programmatically verified every `Extant` / `lacunose` statement and checked against all forbidden scroll IDs (`4Q29, 4Q30, 4Q31, 4Q32, 4Q35, 4Q37, 4Q41, 4Q43, 4Q44, 4Q46, 4Q122, 4Q175, 11Q19, 1Q4, 1Q5, 2Q10–12, 5Q1, Mas1c, Nash, Phyl`):

- **Forbidden Scroll Mentions:** **0**
- **Out-of-Bounds Extant Citations:** **0**
- **False Lacunose Claims:** **0**
- **Verified Extant Witnesses:**
  - `4QDeutⁱ` (`4Q36`): `22:1–9`; `23:6–8, 12–16, 22–26` (exact match)
  - `4QpaleoDeutʳ` (`4Q45`): `22:3–6` (exact match)
  - `4QDeutᶠ` (`4Q33`): `22:12–19`; `23:19–25` (exact match)
  - `4QDeutᵍ` (`4Q34`): `23:18–20` (exact match)
  - `4QDeutᵏ²` (`4Q38a`): `23:22–26` (exact match)
  - `4QDeutᵃ` (`4Q28`): `23:26` only within `ch_22–23` (exact match)
  - `P.Ryl. 458` (non-Qumran Egyptian Greek papyrus): `LXX 23:24–25` = `MT 23:25–26` (exact match)
- **Verified Lacunose Gaps:** `22:10–11`, `22:20–29`, `23:1–5`, `23:9–11`, `23:17`.

---

## 7. Glossary Consistency & Clean-Room Originality

- **Active Locked Pentateuch Glossary Terms (`glossary_pentateuch.json`, untouched):** **23** locked Strong’s entries appear across `DEU 22–23` (`H157, H430, H776, H1129, H1288, H1616, H1697, H2233, H2889, H2896, H3068, H3772, H4264, H5315, H5650, H6213, H6942, H6951, H7451, H7965, H8085, H8104, H8441`). All renderings align consistently across all three tiers (`YHWH`/`Yahweh`, `God`, `earth`/`land`/`ground`, `build`, `bless`, `sojourner`/`resident alien`, `seed`, `clean`, `good`, `cut off`, `camp`, `life`/`appetite`, `slave`, `make`/`do`, `become forfeited`/`consecrated`, `assembly`, `evil`, `peace`, `listen`, `keep`/`guard`, `abomination`/`detestable`).
- **Clean-Room Style & Whitespace:** Zero commercial echoes (`bastard`, `seduces`, `LORD`, `Jehovah`, `leprosy`, `Sheol`), zero double spaces, zero punctuation spacing glitches, crisp speakable cadence across `OLV` and `ODV`.

---

## 8. Post-Edit Verification Output

```text
DEU 22: errs=0, warns=0, auditor_model=''
  H3068: src=1 (exp 1), OAV=1, OLV=1, ODV=1, LORD=0
  H113: src=0 (exp 0), poetry=0, ascii_quotes=0
  KQ vv=11 (exp 11), notes_with_Ketiv+Qere=11: [15, 16, 20, 21, 23, 24, 25, 26, 27, 28, 29]
  Double quotes: [('analytical', 2, 2), ('literary', 2, 2), ('dynamic', 2, 2)]
  Ratios: min=1.20 (22:12 dynamic), max=3.22 (22:27 dynamic)

DEU 23: errs=0, warns=0, auditor_model=''
  H3068: src=16 (exp 16), OAV=16, OLV=16, ODV=16, LORD=0
  H113: src=2 (exp 2), poetry=0, ascii_quotes=0
  KQ vv=0 (exp 0), notes_with_Ketiv+Qere=0: []
  Double quotes: [('analytical', 0, 0), ('literary', 0, 0), ('dynamic', 0, 0)]
  Ratios: min=1.16 (23:11 dynamic), max=3.17 (23:25 analytical)
```

- **Untouched Scope Confirmed:** Only `translations/ot/DEU/ch_22.json`, `translations/ot/DEU/ch_23.json`, and this report were modified/created. Zero changes to `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..21, 24..34.json`, or `glossary_pentateuch.json`.
