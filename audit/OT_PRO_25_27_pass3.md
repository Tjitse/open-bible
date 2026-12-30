# Pass 3 Audit Report — Proverbs (`PRO`) Chapters 25–27

- **Scope:** `translations/ot/PRO/ch_25.json` – `ch_27.json` (`3` chapters, `83` verses: `28 + 28 + 27`; `1` prose [`25:1`], `82` poetic)
- **Pass:** 3 — Two-Stage Blind Back-Translation & Final Certification Stamp
- **Charter:** `CHARTER.md` v2.0 (clean-room sources only)
- **Total Surgical Edits:** **`15` primary-tier field edits** (`14` `OLV` + `1` `ODV`; `0` `OAV`; `0` `exegetical_note` — all `9/9` Pass 2A `exegetical_note` edits preserved verbatim)
- **`auditor_model` Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (applied to `ch_25.json`, `ch_26.json`, `ch_27.json` only after all checks passed)

---

## 1. Stage 1 — Strict Blind English-Only Read

All `83` verses (`analytical`, `literary`, `dynamic` ONLY — zero `hebrew`, zero `lxx_text`, zero `exegetical_note`, zero source files, zero prior audit reports) were read first in full to simulate an independent English reader and blind back-translator.

Stage 1 logged **`41` blind-reading checkpoints** across `ch 25–27` covering pronoun/antecedent clarity, pleonasms, idiom precision, scale/register slips, poetic opacity, K/Q surface clarity, and subtle English echoes.

---

## 2. Stage 2 — Source Verification & Quantitative Checks

All Stage 1 flags were adjudicated strictly against `data/ot/PRO/ch_25..27.json`, `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`, `OT_PRO_25_27_pass2a.md`, `OT_PRO_25_27_pass2b.md`, and cross-chapter `PRO 1–24` doublets/usage.

| Check | Result | Detail |
|---|---|---|
| Pass 2A `exegetical_note` Locks | **PASS (`10/10` exact substrings)** | All `9` Pass 2A edits intact (`25:1, 19 [×2 checks], 21, 24; 26:1, 17; 27:14, 22, 27`) |
| Divine Name (`H3068`) | **PASS (`1/1/1`, `0` `LORD`)** | `25:22`: `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`); `0` `H3068` in chs. 26–27; `0` all-caps `LORD` in primary tiers |
| `Sheol` + `Abaddon` (`27:20`) | **PASS** | `Sheol` + `Abaddon` verified in all 3 tiers |
| Masoretic *Ketiv/Qere* | **PASS (`8/8`)** | `25:24; 26:2; 26:21; 26:24; 27:10; 27:15; 27:20; 27:24` |
| Prose vs. Poetry & Line Parity | **PASS (`1` / `82`)** | `25:1` prose (`0` `\n`); `82` poetic with exact `OAV`/`OLV`/`ODV` `\n` parity |
| Word Ratios (`249` renderings) | **PASS (`1.43–3.83`)** | All `249` renderings inside `[0.85, 4.20]` |
| Typography & Hygiene | **PASS (`0` defects)** | `0` straight ASCII quotes, `100%` balanced double & single curly quotes, `0` archaicisms/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` double spaces, `100%` NFC Greek |
| `PRO 1–24` Doublet & Register Sync | **PASS** | Verified `20:16, 21:9, 22:13, 19:24, 18:8, 22:3, 19:13, 17:3`; confirmed **`0` occurrences of `hater` across `PRO 1–24`** (driving `26:24` and `27:6` `OLV` fixes) |

---

## 3. Itemized Surgical Edits Applied (`15` Field Edits)

### `translations/ot/PRO/ch_25.json` (`4` `OLV` + `1` `ODV` = `5` edits)
1. **`PRO 25:7` `OLV`** — `than to be lowered before a prince` → `than to be humbled before a prince` *(fixes awkward physical-pulley sense of “lowered”; matches `שָׁפֵל` H8213 & Swete LXX `ταπεινῶσαί σε`)*
2. **`PRO 25:11` `OLV`** — `such is a word spoken when the moment turns.` → `such is a word spoken at its fitting moment.` *(resolves obscure “when the moment turns” while retaining possessive `its` for `אָפְנָיו`)*
3. **`PRO 25:13` `OLV`** — `Like chilled snow on a harvest day,` → `Like the chill of snow on a harvest day,` *(eliminates pleonasm “chilled snow”; mirrors construct `צִנַּת־שֶׁלֶג`)*
4. **`PRO 25:17` `ODV`** — `or they will grow sick of you and begin to resent you.` → `or he will grow sick of you and begin to resent you.` *(fixes singular `your neighbor` → plural `they` drift; matches MT 3ms `יִשְׂבָּעֲךָ וּשְׂנֵאֶךָ`)*
5. **`PRO 25:23` `OLV`** — `Out of the north wind comes the rain;\nout of a sly tongue come furious faces.` → `A north wind brings on rain;\na sly tongue brings on furious faces.` *(fixes awkward preposition “out of the north wind”; preserves active `תְּחוֹלֵל` causality & parallelism)*

### `translations/ot/PRO/ch_26.json` (`6` `OLV` edits)
6. **`PRO 26:6` `OLV`** — `Cutting off his own feet and drinking down violence—` → `Cutting off one’s own feet and drinking down violence—` *(fixes cataphoric `his` before `one who`)*
7. **`PRO 26:9` `OLV`** — `A thornbush brandished in a drunkard’s hand—` → `A thorn branch brandished in a drunkard’s hand—` *(replaces oversized entire `thornbush` with realistic single-hand `thorn branch` for `חוֹחַ`)*
8. **`PRO 26:21` `OLV`** — `Charcoal for live coals, timber for the flame—` → `Charcoal for live coals, wood for the flame—` *(replaces heavy construction `timber` with `wood` for `עֵצִים`, matching v. 20 `firewood`)*
9. **`PRO 26:23` `OLV`** — `such are glowing lips paired with an evil heart.` → `such are ardent lips paired with an evil heart.` *(replaces misleadingly healthy “glowing lips” with `ardent lips` for `דֹּלְקִים`, without repeating KJV/ESV)*
10. **`PRO 26:24` `OLV`** — `Behind his lips a hater masks himself,` → `Behind his lips, one who hates masks himself,` *(removes slangy `a hater`, `0×` in `PRO 1–24`, matching `שׂוֹנֵא` participle idiom)*
11. **`PRO 26:28` `OLV`** — `and a smooth mouth engineers downfall.` → `and a smooth mouth brings downfall.` *(replaces anachronistic modern-technical `engineers` with timeless poetic `brings`)*

### `translations/ot/PRO/ch_27.json` (`4` `OLV` edits)
12. **`PRO 27:6` `OLV`** — `while kisses from a hater come thick and false.` → `while kisses from one who hates come thick and false.` *(removes slangy `a hater`; restores exact Hebrew symmetry `אוֹהֵב` ↔ `שׂוֹנֵא`)*
13. **`PRO 27:9` `OLV`** — `and a friend’s sweetness springs from whole-souled counsel.` → `and a friend’s sweetness springs from heartfelt counsel.` *(smooths clunky hyphenated `whole-souled` while matching `ODV` & `מֵעֲצַת־נָפֶשׁ`)*
14. **`PRO 27:16` `OLV`** — `or catching oil in his right hand.` → `or catching oil in one’s right hand.` *(fixes dangling pronoun `his` with zero male antecedent in `OLV`)*
15. **`PRO 27:19` `OLV`** — `As water answers face to face,\nso a person’s heart answers the person.` → `As water mirrors face to face,\nso a person’s heart mirrors the person.` *(resolves opaque `water answers` and removes subtle KJV `answereth` echo)*

### Notable Stage 1 Flags Verified & Retained As-Is
- **`25:10` `OLV` (`your ill report never turn back`)**: Faithful literary rendering of `וְדִבָּתְךָ לֹא תָשׁוּב`.
- **`25:20` `OLV` (`natron`)**: Exact technical equivalent for `נֶתֶר` (`mineral sodium carbonate`), glossed in note and paired with `ODV` `soda`.
- **`25:27` `OAV` (`their glory [is] [not] glory`)**: Accurately mirrors MT `3mp` suffix `-ām` and implied negation from colon 1.
- **`26:2` `OLV` (`comes back to him`)**: Faithful to Masoretic Qere `לוֹ` (unexpressed antecedent in MT; `ODV` unpacks `upon the one who uttered it`; Ketiv `לא` documented in note).
- **`27:13` `OLV` (`hold him in pledge`)**: Harmonized doublet with `20:16` (`Seize the cloak...`).
- **`27:15` `OLV` (`soaking winter day`)**: Supported by Levantine rainy season & Swete LXX `ἐν ἡμέρᾳ χειμερινῇ` (harmonized with `19:13b`).
- **`27:17` `OLV` (`honed`/`hones the face`)**: Deliberate root-play preservation of `יָחַד`/`יַחַד` (`פְּנֵי־רֵעֵהוּ`).
- **`27:24` `OLV` (`nor a crown`)**: Accurate rhetorical continuation of negative `לֹא` from colon 1.
- **`27:25` `OLV` (`grass is mown`)**: Crisp poetic rendering of `גָּלָה חָצִיר`.

---

## 4. Final Certification Verification Output

- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)`:**
  - `CH 25`: `([], [])`
  - `CH 26`: `([], [])`
  - `CH 27`: `([], [])`
- **`verify_wisdom.verify_range("PRO", range(25, 28))`:**
  ```text
  {'book': 'PRO', 'chapters': 3, 'verses': 83,
   'issues': [], 'warnings': [], 'info': [],
   'h3068': 1, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 1, 'olv_yahweh': 1, 'odv_yahweh': 1,
   'poetry': 82, 'sheol_ok': 1, 'kq_ok': 8, 'kq_total': 8, 'kq_pairs': 8, 'auditor_ok': 3}
  ```
- **Certification Status:** **CERTIFIED — `PRO 25–27` Pass 3 complete.**
