# Pass 3 Audit Report — 2 Kings (`2KI`) Chapters 20–22

**Scope:** `2KI 20:1–21`, `21:1–26`, `22:1–20` (`67` verses, `1,131` WLC tokens)  
**Protocol:** Two-Stage Blind Back-Translation Audit & Stamp (strictly governed by `CHARTER.md` v2.0 and `data/ot/2KI/brief_2KI.md` Batch B6)  
**Auditor Stamp (`auditor_model`):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
**Target Files Modified:** `translations/ot/2KI/ch_20.json`, `translations/ot/2KI/ch_21.json`, `translations/ot/2KI/ch_22.json`  
**Final Status:** **`0` errors, `0` warnings, `0` info notices** across chapters 20–22 (all 3 stamped).

---

## Stage 1 — Blind Back-Translation Catches (English-Only, Pre-Source)

Extracted solely `analytical`, `literary`, and `dynamic` tiers (zero Hebrew, zero LXX, zero `exegetical_note` read prior to Stage 1 completion):

1. **`shall` in `OLV` (10 verses / 14 occurrences):** Flagged across `20:1, 5, 8, 9, 17 (2×), 18 (3×); 21:14; 22:7, 17 (2×), 20 (2×)`. Zero `behold` or archaic pronouns (`thee/thou/thy/hast/doth/art`) in `OLV`/`ODV`.
2. **`20:13` tier divergence (`OAV`/`OLV` vs `ODV`):** Blind comparison caught `OAV`/`OLV` *listened to them* vs `ODV` *received the envoys warmly* (suspected import of *rejoiced*!).
3. **`20:11` pronoun referent (`ODV`):** `Isaiah cried out to Yahweh, and he caused the shadow to retreat` — nearest antecedent is Yahweh, flagged to check subject clarity. *(Verified and kept as `he` after `verify_historical.py` flagged `[INFO]` on adding a second explicit `Yahweh` vs 1 `H3068` token.)*
4. **`20:18` voice/number shift (`OAV` vs `OLV`/`ODV`):** `OAV` active plural *they shall take* vs `OLV`/`ODV` passive *shall/will be taken away* — flagged for K/Q check.
5. **`21:17` number shift (`OAV`/`OLV` vs `ODV`):** Singular *his sin* / *the sin* vs plural `ODV` *the sins he committed*.
6. **`22:8` spoken inversion (`OLV`):** `“The Book of the Law I have found in the house of Yahweh!”` — flagged as stiff word order for public reading.
7. **`22:13` preposition nuance (`ODV`):** *written in it for us* vs `OAV`/`OLV` *concerning us* (flagged risk of reading `for us` as *for our benefit* rather than covenant obligation/sanction).
8. **Other blind checks verified sound:** `20:15` present-tense shift in `OLV`/`ODV` (*there is nothing*), `20:19` *thought* vs *said* for internal speech, `21:16` *from brim to brim* metaphor, `22:14` `ODV` apposition attaching *keeper of the wardrobe* back to Shallum, `22:18–19` anacoluthon dash syntax, and chapter-level curly quote balance (including nested multi-verse quotes in `20:5–6`, `21:11–15`, `22:15–20`).

---

## Stage 2 — Source Comparison & Locked-Rule Verification

Verified every verse against `data/ot/2KI/ch_20..22.json`, WLC XML (`2Kgs.xml` `20:13`), Swete LXX (`4 Kingdoms`), and `brief_2KI.md` (B6):

| Check | Ground Truth | Verified Result |
|---|---|---|
| `H3068` (`YHWH`/`Yahweh`) | ch 20: `14` · ch 21: `14` · ch 22: `15` (total `43`) | **Exact 1:1 per-verse parity** across all 3 tiers (`0` `LORD`; book total `277/277/277`) |
| `H430` (`God`/`gods`) | ch 20: `1` · ch 21: `2` · ch 22: `3` (total `6`) | **Verified** (`20:5`; `21:12, 22`; `22:15, 17, 18`) |
| `H136` (`Lord`) | `0` across ch 20–22 | **Verified** (`0`) |
| K/Q (`4` vv / `5` pairs) | `20:4`, `20:18`, `21:12`, `22:5` (double) | **Verified** — primary tiers follow *Qere*, notes cite BOTH *Ketiv* and *Qere* |
| `20:4` K/Q | `העיר` (*city*) / `חָצֵר` (*court*) | Primary tiers: *middle court/courtyard*; note cites both + Swete `ἐν τῇ αὐλῇ τῇ μέσῃ` |
| `20:5` false `Sp2fs` | `לָךְ` (Yahweh → Hezekiah, `2ms`) | Primary tiers masculine `you`; note explains pausal `2ms` without raw tag leaks |
| `20:13` WLC `n="q"` | `וַיִּשְׁמַע` (*listened*) vs `Isa 39:2`/`LXX` `וַיִּשְׂמַח` (*rejoiced*); `נְכֹתֹה` `-ōh` | **Fixed `ODV`** (removed *warmly*!); note documents both `וַיִּשְׁמַע`/`וַיִּשְׂמַח` and `נְכֹתֹה` |
| `20:18` K/Q & `סָרִיס` | `יקח` / `יִקָּחוּ` (3mp active); `סָרִיסִים` | `OAV`: *they shall take* (active plural) + *eunuchs [court-officials]*; `OLV` *eunuchs* / `ODV` *court officials*; note explains active/impersonal passive and semantic range |
| `21:3` idiom | `וַיָּשָׁב וַיִּבֶן` | `OAV`: *returned and built*; `OLV`: *turned back and rebuilt*; `ODV`: *rebuilt* |
| `21:6` `H178`/`H3049` | `אוֹב` + `יִדְּעֹנִים` | `OAV`/`OLV`: *mediums and necromancers*; `ODV`: *mediums and spiritists* |
| `22:5` double K/Q | `ויתנה`/`וְיִתְּנֻהוּ` & `בבית`/`בֵּית` | Primary tiers follow both *Qere* readings; note cites both pairs |
| `22:14–20` Huldah | Prophetess Huldah; `22:16` *every word*; `22:19` `καί γε` | Verified; `22:16` `ODV` reads *every word written in the scroll*; `22:19` note highlights `kaige` `καί γε` |
| DSS / Qumran bounds | `6Q4` stops at `10:21` | **Verified `0` DSS/Qumran citations** anywhere in ch 20–22 |
| Public note & text hygiene | Zero filenames, raw tags, straight quotes, italics, `[...]` in `OLV`/`ODV`, `LORD`, `shall`/`behold` in `OLV`/`ODV` | **Verified `0` violations** across all 67 verses |

---

## Fixes Applied (`14` Surgical Text Edits + `3` Auditor Stamps)

### `translations/ot/2KI/ch_20.json`
- **Stamp:** `auditor_model` set to exact 5-Pass Committee string.
- **`20:1` `OLV`:** `you shall not live.` → `you will not live.` *(eliminate `shall`)*
- **`20:5` `OLV`:** `you shall go up to the house of Yahweh.` → `you will go up to the house of Yahweh.` *(eliminate `shall`)*
- **`20:8` `OLV`:** `and that I shall go up to the house of Yahweh` → `and that I will go up to the house of Yahweh` *(eliminate `shall`)*
- **`20:9` `OLV`:** `shall the shadow advance ten steps, or turn back ten steps?` → `will the shadow advance ten steps, or turn back ten steps?` *(eliminate `shall`)*
- **`20:13` `ODV`:** `Hezekiah received the envoys warmly and showed them` → `Hezekiah listened to the envoys and showed them` *(remove harmonization toward `Isa 39:2`/LXX `וַיִּשְׂמַח`; restore fidelity to MT `וַיִּשְׁמַע`)*
- **`20:17` `OLV`:** `shall be carried off to Babylon. Nothing shall remain,` → `will be carried off to Babylon. Nothing will remain,` *(eliminate `shall`)*
- **`20:18` `OLV`:** `whom you shall father—shall be taken away, and they shall become eunuchs` → `whom you will father—will be taken away, and they will become eunuchs` *(eliminate `shall`; preserves fluent English passive avoiding `they... they...` clash while `OAV` retains literal active plural `they shall take`)*

*(Note: briefly tested disambiguating `20:11` `ODV` `he` → `Yahweh`, then reverted to `he` after `verify_historical.py` flagged `[INFO] YAHWEH_EXPLICIT 2KI 20:11 odv: 2 vs 1 tokens`, restoring strict 277/277/277 parity.)*

### `translations/ot/2KI/ch_21.json`
- **Stamp:** `auditor_model` set to exact 5-Pass Committee string.
- **`21:14` `OLV`:** `they shall become plunder and spoil` → `they will become plunder and spoil` *(eliminate `shall`)*
- **`21:17` `ODV`:** `and the sins he committed` → `and the sin he committed` *(restore MT singular `וְחַטָּאתוֹ` matching `OAV`/`OLV` and v. 16)*

### `translations/ot/2KI/ch_22.json`
- **Stamp:** `auditor_model` set to exact 5-Pass Committee string.
- **`22:7` `OLV`:** `Yet no reckoning shall be required of them` → `Yet no reckoning is to be required of them` *(eliminate `shall` while preserving jussive/modal force of `לֹא־יֵחָשֵׁב`)*
- **`22:8` `OLV`:** `“The Book of the Law I have found in the house of Yahweh!”` → `“I have found the Book of the Law in the house of Yahweh!”` *(smooth spoken dialogue order for liturgical reading)*
- **`22:13` `ODV`:** `written in it for us.”` → `written in it concerning us.”` *(prevent misreading `for us` as benefit; aligns with MT `עָלֵינוּ` obligation/sanction)*
- **`22:17` `OLV`:** `my wrath shall burn against this place and shall not be quenched.` → `my wrath will burn against this place and will not be quenched.` *(eliminate `shall`)*
- **`22:20` `OLV`:** `you shall be gathered to your tomb in peace, and your eyes shall not look upon` → `you will be gathered to your tomb in peace, and your eyes will not look upon` *(eliminate `shall`)*

---

## Automated Verification Output

```text
python pipeline\verify_historical.py 2KI

=== 2KI VERIFICATION ===
Chapters: 25 | Verses: 719 | auditor_model: 22/25
Divine Name tokens: H3068=277, H3069=0 | OAV YHWH=277, OLV Yahweh=277, ODV Yahweh=277
Poetry: 8/8 | Sheol: 0/0 | Skin-disease: 9/9 | K/Q noted: 67/67 (73 pairs)
Errors (3):
  [ERR] 2KI 23: missing auditor_model
  [ERR] 2KI 24: missing auditor_model
  [ERR] 2KI 25: missing auditor_model
```

Post-edit mechanical scan on `ch_20.json`, `ch_21.json`, `ch_22.json`:
- `ch 20: post-edit errs=0` (`LORD`, `OLV`/`ODV` `shall`/`behold`, archaic pronouns, `OLV`/`ODV` brackets, ASCII quotes, markdown italics, DSS refs, unbalanced double quotes)
- `ch 21: post-edit errs=0`
- `ch 22: post-edit errs=0`

*(Remaining `2KI 23–25` `missing auditor_model` errors belong to the concurrent Pass 2B batch and were not touched.)*
