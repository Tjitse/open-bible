# Pass 2B Literary & Clean-Room Audit — Psalms (`PSA`) Batch B20: Chapters 107–111

- **Corpus / Book:** Psalms (`PSA`, #19), Book V opening (`107–111`)
- **Scope:** `5` chapters, `105` verses (`43 + 14 + 31 + 7 + 10`), `1` prose (`108:1`) / `104` poetic (incl. Cat B `109:1, 110:1` & `111` 22-colon acrostic)
- **Governance:** `CHARTER.md` (v2.0) & `data\ot\PSA\brief_PSA.md`
- **Prior Pass 2A Report:** `audit/OT_PSA_107_111_pass2a.md` (**all `12/12` `exegetical_note` edits preserved untouched**)
- **Status:** **PASS — `104` verses modified, `128` main-tier field edits applied in place** (`auditor_model` deliberately retained as `""` on all `5` files pending final Pass 3 sign-off)

---

## 1. Pass 2B Quality & Hard-Lock Matrix

| Check / Hard Lock | Required | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Poetry | `5` ch / `105` vv / `104` poetry (`1` prose `108:1`) | `5` ch / `105` vv / `104` poetry (`l_oav == l_olv == l_odv >= 2`; `108:1` `0` `\n`) | PASS |
| `H3068` / `H3069` / `H3050` | `26 / 1 / 1` | `26 / 1 / 1` | PASS |
| Total `YHWH`/`Yahweh` (`OAV`/`OLV`/`ODV`) | `27 / 27 / 27` | `27 / 27 / 27` (`0` all-caps `LORD`) | PASS |
| `109:21` Inverted `H3069` | `YHWH my Lord` / `Yahweh my Lord` / `Yahweh my Sovereign` | Exact match across all 3 tiers | PASS |
| `110:1` `H113` (`לַאדֹנִי`) | Lowercase `my lord` across all 3 tiers | Exact match (`to my lord:`) | PASS |
| `111:1` `H3050` (`הַלְלוּ יָהּ`) | `Praise Yah!` (`OAV`/`OLV`) / `Hallelujah!` (`ODV`) | Exact match on Line 1 | PASS |
| `PSA 111` 22-Colon Acrostic | `v.1`=3L, `vv.2–8`=2L, `vv.9–10`=3L | Verified exact across all 3 tiers | PASS |
| `PSA 107` Refrain Parity | `8,15,21,31` verbatim; `6,13,19,28` harmonized | `8,15,21,31` 100% verbatim within each tier; `6,13,19,28` Line 1 identical in `OLV`/`ODV` (`OAV` `;` vs `,` before `וּ` on `v.28`) w/ verb-specific Line 2 (`נָצַל`/`יָשַׁע`/`יָצָא`) | PASS |
| `PSA 108` Doublet Harmonization | Align w/ certified `57:8–12` + `60:7–14` honoring MT variants | All `13` doublet verses (`108:2–14`) harmonized in `OLV` with every real MT variant preserved (see §2.2) | PASS |
| Vocative `O` / `shall` / `unto` / `lest` / archaisms | `0` in `OLV`/`ODV` (also cleared from `OAV`) | **`0` across all 3 tiers** (cleared `10×` vocative `O` incl. `108:3` `[O]`, `3×` `shall`, `4×` `unto`) | PASS |
| `ODV` Contractions | `0` | `0` (only possessives `God’s` `107:11`, `Yahweh’s` `109:15`) | PASS |
| Tier Collisions (`OAV==OLV`, `OLV==ODV`, `OAV==ODV`) | `0` | `0` (`108:1` prose `ODV` differentiated → `A song, a psalm by David.`) | PASS |
| Formatting / Charter Gates | Clean curly quotes, no `[...]` in `OLV`/`ODV`, no `*`/`_`, no doubled words, NFC | `0` ASCII quotes, `0` unbalanced double quotes (`108:8–10` balanced), `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `100%` NFC | PASS |
| Pass 2A Preservation | All `12/12` `exegetical_note` edits intact | **`12/12` verified verbatim** (zero `exegetical_note` fields modified) | PASS |
| `auditor_model` | Keep `""` | `""` on all `5` files | PASS |

---

## 2. Key Clean-Room De-Echoing & Literary Improvements

### 2.1 High-Visibility Echoes Cleared
- **`PSA 107:1`** (ESV/NIV/CSB/NLT echo *give thanks to the Lord, for he is good; his steadfast love endures forever*):
  - `OLV`: `Give thanks to Yahweh, for he is good;\neverlasting is his steadfast love!`
  - `ODV`: `Offer thanks to Yahweh, because he is good;\nhis unfailing love never ends!`
- **`PSA 107:6, 13, 19, 28`** (ESV/NIV/NRSV/CSB echo *Then they cried to the Lord in their trouble, and he delivered them from their distress*):
  - `OLV`: `So they cried out to Yahweh in their plight,\nand from their straits he [rescued / saved / brought] them [out].`
  - `ODV`: `Then they called out to Yahweh in their anguish,\nand he [rescued / saved / brought] them [from / out of] their crushing distress.`
- **`PSA 107:8, 15, 21, 31`** (ESV/NRSV/NIV/NLT echo *Let them thank the Lord for his steadfast love, for his wondrous works to the children of man*):
  - `OLV`: `Let them offer thanks to Yahweh for his steadfast love,\nand his wondrous acts on behalf of humankind!`
  - `ODV`: `Let them celebrate Yahweh with thanks for his unfailing love,\nand for the astonishing deeds he does for people!`
- **`PSA 107:2–4, 7, 9–12, 14, 16–18, 20, 22–27, 29–30, 32–43`**: De-echoed KJV/ESV/NIV phrasing throughout `OLV` (plus targeted `ODV` refreshes in `vv. 4, 9, 11, 17, 22, 32`; `OAV` `unto`→`to` in `v. 18`, `shall`→`will` in `v. 42`), preserving `צַלְמָוֶת` (`deepest gloom` harmonized in `vv. 10, 14`), MT accentuation in `v. 4`, `BDB עָנָה III` in `v. 17`, `בְּרִנָּה` in `v. 22`, `חָכְמָתָם` (*seamanship*) in `v. 27`, `עֹצֶר` (*harsh restraint*) in `v. 39`, and `קָפְצָה פִּיהָ` in `v. 42`.
- **`PSA 109:1–31`**: Cleared vocative `O` (`vv. 1, 26, 27`), `OAV` `unto` (`v. 14`) & `shall` (`v. 28`), and every verbatim ESV/KJV/NIV line across `vv. 2–31` (e.g., `v. 4` *yet my very self is prayer*, `v. 8` *Let his span of days be cut short; / let someone else assume his charge.*, `v. 21` locked `Yahweh my Lord`, `v. 22` *pierced* for `חָלַל I`, `v. 24` *for want of oil* for `מִשָּׁמֶן`, `v. 31` *takes his place at the needy’s right side*).
- **`PSA 110:1–7`**:
  - `110:1` (clears *Sit at my right hand, until I make your enemies a footstool for your feet* while locking lowercase `my lord`): `OLV` `“Take your seat at my right hand,\nuntil I set your enemies as a footstool beneath your feet.”`; `ODV` `“Take your throne at my right hand\nuntil I put your enemies down as a footstool under your feet.”`
  - `110:4` (clears *The Lord has sworn and will not change his mind: “You are a priest forever after the order of Melchizedek.”*): `OLV` `Yahweh has sworn an oath and will never relent:\n“You stand as priest forever,\nin the manner of Melchizedek.”` (matching BDB `דִּבְרָה`; `ODV` retains `in the priestly order of Melchizedek`).
  - `110:2–3, 5–7`: De-echoed `OLV` while preserving `רָדָה I` (*exercise dominion*), `גְוִיּוֹת` (*corpses*), and exact line parity.
- **`PSA 111:1–10`**:
  - `111:10` (clears *The fear of the Lord is the beginning of wisdom; all those who practice it have a good understanding. His praise endures forever!*): `OLV` `Wisdom begins with the fear of Yahweh;\ngood discernment crowns all who keep his precepts;\nhis praise stands firm forever!` (matching MT word order and harmonizing `עֹמֶדֶת לָעַד` *stands firm forever* with `111:3`); `ODV` `Reverent awe of Yahweh is where true wisdom begins;\nall who live by his precepts gain sound insight;\nhis praise lasts forever!`
  - `111:1–9`: De-echoed `OLV` while keeping exact `3L`/`2L`/`3L` acrostic lineation and `Praise Yah!` / `Hallelujah!` lock.

### 2.2 `PSA 108:2–14` Doublet Alignment (Honoring Every Real MT Variant)
Harmonized `OLV` against certified Pass 2B `PSA 57:8–12` and `PSA 60:7–14` while preserving every actual MT variant:
- `108:2`: Single `Firm is my heart, God;` + drawn-up `—yes, with my whole glory!` (vs. doubled `57:8`).
- `108:3`: Bicolon omitting `עוּרָה כְבוֹדִי` (removed `[O]` in `OAV`, `O` in `OLV`).
- `108:4`: `Yahweh` replacing `אֲדֹנָי` + added `and` (`וַאֲזַמֶּרְךָ`).
- `108:5`: `above the heavens` (`מֵעַל־שָׁמַיִם` vs. `עַד־שָׁמַיִם` in `57:11`; `OAV` `unto`→`to`).
- `108:6`: Added `and` (`וְ`) before `let your glory span the whole earth!`.
- `108:7`: Matches `60:7` Qere `וַעֲנֵנִי` directly.
- `108:8–9`: Harmonized verbatim with `60:8–9` (`108:8` opens `“`).
- `108:10`: Lines 1–2 harmonized with `60:10`; Line 3 strictly preserves 1cs MT variant `over Philistia I raise my triumphal shout!”` (closes `”`).
- `108:11`: `fortified stronghold` (`מִבְצָר` vs. `מָצוֹר` in `60:11`; `OAV` `unto`→`to`).
- `108:12`: Omits `אַתָּה` (`Have you not spurned us, God?` vs. `Was it not you, God, who spurned us?` in `60:12`; cleared both vocative `O`s).
- `108:13–14`: Harmonized verbatim with `60:13–14` (clears `shall` and ESV echo `With God we shall do valiantly` in `108:14`).

---

## 3. Summary of Modified Verses (`104` vv / `128` field edits)

| File | Modified Verses | Field Edits | Summary |
|---|---:|---:|---|
| `ch_107.json` | `42` (`vv.1–4, 6–43`) | `59` | `OAV`: `2` (`vv.18, 42`); `OLV`: `42` (refrains + full de-echo); `ODV`: `15` (`vv.1, 4, 6, 8, 9, 11, 13, 15, 17, 19, 21, 22, 28, 31, 32`) |
| `ch_108.json` | `14` (`vv.1–14`) | `17` | `OAV`: `3` (`vv.3, 5, 11`); `OLV`: `13` (`vv.2–14` doublet harmonization + clear `O`/`shall`); `ODV`: `1` (`v.1` collision break) |
| `ch_109.json` | `31` (`vv.1–31`) | `33` | `OAV`: `2` (`vv.14, 28`); `OLV`: `31` (clear `O` + full de-echo, lock `109:21`) |
| `ch_110.json` | `7` (`vv.1–7`) | `8` | `OLV`: `7` (de-echo `110:1, 4`, lock `my lord`); `ODV`: `1` (`v.1`) |
| `ch_111.json` | `10` (`vv.1–10`) | `11` | `OLV`: `10` (de-echo `111:10`, exact `3L`/`2L`/`3L` acrostic); `ODV`: `1` (`v.10`) |
| **Total** | **`104`** | **`128`** | *Exact breakdown: `OAV` `7` + `OLV` `103` + `ODV` `18` = `128` field edits (`0` `exegetical_note` edits).* |

---

## 4. Post-Edit Automated Verification

- **`verify_wisdom.verify_range("PSA", range(107, 112))`:**
  - `chapters: 5`, `verses: 105`, `poetry: 104`, `h3068: 26`, `h3069: 1`, `h3050: 1`, `oav_yhwh: 27`, `olv_yahweh: 27`, `odv_yahweh: 27`, `sheol_ok: 0`, `kq_ok: 0`, `kq_total: 0`, `warnings: []`, `info: []`.
  - `issues`: **ONLY** the `5` expected `missing auditor_model` notices (`PSA 107`–`PSA 111`).
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 107`: `errs=[], warns=[], auditor_model=''`
  - `PSA 108`: `errs=[], warns=[], auditor_model=''`
  - `PSA 109`: `errs=[], warns=[], auditor_model=''`
  - `PSA 110`: `errs=[], warns=[], auditor_model=''`
  - `PSA 111`: `errs=[], warns=[], auditor_model=''`
- **Custom Pass 2B Lint + Preservation Checks:** `0` vocative `O`, `0` `shall`, `0` `unto`, `0` `lest`, `0` archaisms, `0` `ODV` contractions, `0` collisions, `0` ASCII quotes, `0` unbalanced double quotes, `0` `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `100%` NFC, **`12/12` Pass 2A `exegetical_note` edits intact**, `107` refrains verified, `111` acrostic `3L/2L/3L` verified.

---

*Ready for Pass 3 Blind Back-Translation & final sign-off.*