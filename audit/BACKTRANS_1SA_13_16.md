# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — 1 Samuel 13–16 (`1SA 13–16`)

- **Scope:** 4 chapters (`ch_13.json` – `ch_16.json`), **133 verses**, **2,102 WLC/OSHB Hebrew tokens**
- **Governance:** `CHARTER.md` v2.0 • `data/ot/1SA/brief_1SA.md` • `data/ot/glossary_historical.json` (183 locked entries)
- **Stage 1 Blind Scratch File:** `<local-path>` (executed strictly blind from `OLV`, `ODV`, and `is_poetry` ONLY — zero Hebrew, zero `OAV`, zero `exegetical_note`, zero briefs, zero prior audit files consulted).
- **Status:** **PASS — FINAL SIGN-OFF (`0 errors, 0 warnings` across all 4 chapters; `13` surgical tier edits across `12` verses)**
- **`auditor_model` Stamped (all 4 files):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Quantitative Final Verification Matrix

| Chapter | Verses | WLC Tokens | `H3068` (`MT`/`OAV`/`OLV`/`ODV`) | `LORD` | K/Q (vv/pairs) | Poetry vv / Lines | Ratios `[min, max]` | Quotes / `[...]` / MD / `ODV` Clean | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---|
| **13** | 23 | 355 | **`6 / 6 / 6 / 6`** | `0` | `2 / 2` (`8, 19`) | `0` | `[1.42, 3.50]` | `0` ASCII, `OK` curly, `0` `[...]`, `0` MD, `0` `ODV` bad | **`0 err / 0 warn`** | **Stamped** |
| **14** | 52 | 845 | **`13 / 13 / 13 / 13`** | `0` | `2 / 3` (`27, 32 [2×]`) | `0` | `[1.09, 2.67]` | `0` ASCII, `OK` curly, `0` `[...]`, `0` MD, `0` `ODV` bad | **`0 err / 0 warn`** | **Stamped** |
| **15** | 35 | 529 | **`28 / 28 / 28 / 28`** | `0` | `1 / 1` (`16`) | **`2` vv / `9` lines** (`15:22`: `5/5/5`; `15:23`: `4/4/4`) | `[1.12, 2.57]` | `0` ASCII, `OK` curly, `0` `[...]`, `0` MD, `0` `ODV` bad | **`0 err / 0 warn`** | **Stamped** |
| **16** | 23 | 373 | **`16 / 16 / 16 / 16`** | `0` | `0 / 0` | `0` | `[1.31, 2.36]` | `0` ASCII, `OK` curly, `0` `[...]`, `0` MD, `0` `ODV` bad | **`0 err / 0 warn`** | **Stamped** |
| **Total** | **133** | **2,102** | **`63 / 63 / 63 / 63`** | **`0`** | **`5 / 6`** | **`2` vv / `9` lines** | **`[1.09, 3.50]`** | **100% PASS** | **`0 err / 0 warn`** | **4 / 4 Stamped** |

---

## 2. Hard-Lock & Prior-Pass Preservation Checks

- **`H3068` (`יְהוָה`):** `63/63/63/63` exact (`ch 13: 6`, `ch 14: 13`, `ch 15: 28`, `ch 16: 16`; `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`; `0` all-caps `LORD`).
- **`15:2` Divine Title Lock:** `YHWH of Hosts` (`OAV`) / `Yahweh of Hosts` (`OLV`/`ODV`) — **Verified.**
- **`13:1` Regnal Formula Crux:** Transparent MT without invented tens-digits (`thirty`/`forty` absent from all 3 tiers) — **Verified.**
- **Poetry & Lineation Lock:** `15:22` = **`is_poetry: true`, `5/5/5`**; `15:23` = **`is_poetry: true`, `4/4/4`** (`OAV = OLV = ODV`); `15:33` and all other **`131`** verses strictly `is_poetry: false` with `0` `\n` — **Verified.**
- **Masoretic *Ketiv/Qere* (`5` vv / `6` pairs):** `13:8`, `13:19`, `14:27`, `14:32` (`2×`), `15:16` follow *Qere* in main tiers and explicitly document both `Ketiv` and `Qere` in `exegetical_note` — **Verified.**
- **Pass 2A Surgical Fixes Preserved (`7/7`):** `13:21` (`ODV` single reading), `14:30` (`OAV`), `15:18` (note), `15:20` (note), `15:23` (`OAV` L4), `15:32` (note), `16:18` (`OAV`) — **Verified 100% intact.**
- **Formatting & Clean-Room Hygiene:** `0` straight ASCII quotes; 100% balanced curly quotes (`export_bible.check_curly_balance`); `0` single `[...]` in `OLV`/`ODV`; `0` stray `*`/`_` in `exegetical_note`; `0` `shall` or contractions in `ODV`; word-count ratios strictly inside `[1.09, 3.50]` — **Verified.**

---

## 3. Itemized Stage 2 Surgical Edits Applied (`13` Tier Edits Across `12` Verses)

Every edit below originated from a genuine Stage 1 blind back-translation flag, subsequently confirmed against WLC Hebrew and/or `glossary_historical.json`:

| # | Ref | Tier | Stage 1 Blind Flag → Source-Verified Resolution | Before → After |
|---:|---|---|---|---|
| 1 | `13:14` | `ODV` | Overstated simple negation `לֹא שָׁמַרְתָּ` (*did not keep*) as willful refusal. | *“because you refused to obey the command Yahweh gave you.””* → *“because you failed to obey the command Yahweh gave you.””* |
| 2 | `13:23` | `OLV` | Lexical drift (`outpost` vs. `garrison` for `H4673` `מַצַּב` in `14:1, 4, 6, 11, 15` and `H5333` `נְצִיב` in `13:3–4`). | *“Now a Philistine outpost marched out to the pass of Michmash.”* → *“Now a Philistine garrison marched out to the pass of Michmash.”* |
| 3 | `14:3` | `ODV` | **Genuine omission:** dropped proper name **`Phinehas`** and compressed generational link (`בֶן־אֲחִטוּב אֲחִי אִיכָבוֹד בֶּן־פִּינְחָס בֶּן־עֵלִי`). | *“With him was Ahijah—the son of Ahitub, Ichabod’s brother, and great-grandson of Eli, who had served as Yahweh’s priest at Shiloh—wearing the priestly ephod.”* → *“With him was Ahijah, son of Ahitub (the brother of Ichabod, son of Phinehas, son of Eli—Yahweh’s priest at Shiloh), wearing the priestly ephod.”* |
| 4 | `14:14` | `ODV` | Geometric precision error: confused unit of area (*acre*) with linear width (*wide*). | *“within an area roughly half an acre wide.”* → *“within an area of roughly half an acre.”* |
| 5 | `14:24` | `ODV` | Lexical harmonization of `וַיֹּאֶל` (`H422`) with locked `oath` in `14:26, 28` while retaining imprecation (*“Cursed is anyone…”*). | *“under a strict curse: “Cursed is anyone”* → *“under a binding oath: “Cursed is anyone”* |
| 6 | `14:26` | `ODV` | **Glossary lock violation:** `H7621` `שְׁבוּעָה` is locked as **`oath`** in all 3 tiers (`glossary_historical.json`), NOT *curse*. | *“terrified of the curse.”* → *“terrified of the oath.”* |
| 7 | `14:38` | `ODV` | Interrogative focus shift: `בַּמָּה` asks *in whom/where* this sin lies (lot inquiry), not *what kind* of sin was committed. | *“Let us find out what sin was committed today.”* → *“Let us investigate and see where this sin lies today.”* |
| 8 | `14:50` | `ODV` | False disambiguation contradicting `14:51` (*Kish & Ner both sons of Abiel*, making **Ner** Saul’s uncle and **Abner** his cousin). | *“Abner son of Ner, who was Saul’s uncle.”* → *“Abner, son of Saul’s uncle Ner.”* |
| 9 | `15:33` | `ODV` | Severe euphemistic softening of hapax Piel `וַיְשַׁסֵּף` (`H8158`, *hewed/hacked in pieces*). Kept distinct from `OLV` (*hacked*) and crisp/modern for `ODV` (`is_poetry: false`, `0` `\n`). | *“And Samuel cut Agag down before Yahweh at Gilgal.”* → *“And Samuel cut Agag to pieces before Yahweh at Gilgal.”* |
| 10 | `16:5` | `ODV` | Same-verse lexical inconsistency on locked `H6942` `קָדַשׁ` (`Purify yourselves` vs. `consecrated Jesse`). | *“Purify yourselves and join me at the sacrifice.””* → *“Consecrate yourselves and join me at the sacrifice.””* |
| 11 | `16:7` | `OLV` | Softened keynote root `מָאַס` (`H3988`, linking `15:23, 26 → 16:1 → 16:7`) to *passed him over*; restored `rejected` without creating commercial overlap. | *“for I have passed him over.”* → *“for I have rejected him.”* |
| 12 | `16:7` | `ODV` | Softened keynote root `מָאַס` (`H3988`) to *set him aside*; harmonized with `16:1` `ODV` (`rejected him`). | *“because I have set him aside.”* → *“because I have rejected him.”* |
| 13 | `16:21` | `ODV` | Softened `וַיֶּאֱהָבֵהוּ מְאֹד` (`H157`, *loved him greatly*) to *grew deeply fond of him*, muting the tragic love→hatred arc into ch. 18. | *“Saul grew deeply fond of him and appointed him as his personal armor-bearer.”* → *“Saul came to love him deeply and appointed him as his personal armor-bearer.”* |

---

## 4. Notable Stage 1 Flags Reconciled & Retained Without Edit

- **`13:1` (regnal crux):** Retained literal MT (*a year old… two years*) without inventing unattested tens-digits.
- **`13:21` (`ODV` “of silver”):** Retained as a helpful, accurate historical clarification (Iron Age I shekels were weighed silver bullion).
- **`14:18` (ark vs. ephod) & `14:41` (terse *tāmîm* vs. LXX Urim/Thummim):** Retained MT in primary tiers; Swete LXX (`B`) divergences documented cleanly in `exegetical_note`.
- **`14:33` (`הַיּוֹם` → `right now` / `at once`):** Retained; note explicitly documents temporal urgency idiom.
- **`14:43` (`הִנְנִי אָמוּת`):** Both `OLV` (*ready to die*) and `ODV` (*must die*) capture attested interpretive poles noted in apparatus.
- **`14:45` (`ODV` “with God’s help”):** Legitimate dynamic equivalence for `עִם־אֱלֹהִים עָשָׂה`; `OAV`/`OLV` preserve literal synergy.
- **`14:50` (`OLV`):** Retained exact Hebrew apposition (*Abner son of Ner, Saul’s uncle*), matching MT syntax; `ODV` disambiguated cleanly with `14:51`.
- **`15:17` (verbless clause tense):** Past tense (`were` / `once saw yourself`) accurately echoes `9:21` as noted in apparatus.
- **`15:22–23` (locked poetry `5/5/5` & `4/4/4`):** Retained verbatim; Pass 2A/2B clean-room wording and exact cola parity preserved.
- **`15:29` (`נָחַם` dialectic):** Retained `regret` (`15:11, 35`) vs. `relent` (`15:29`); apparatus explicitly articulates the canonical dialectic.
- **`16:16` (`OLV` 3rd→2nd person shift):** Authentic Hebrew deferential court register (*our lord… your servants before you*).
- **`16:20` (`חֲמוֹר לֶחֶם`):** Retained MT (*donkey laden with bread*); Swete LXX (`B`) *homer* vocalization documented in note.

---

## 5. Final Pass 3 Sign-Off

**1 Samuel 13–16 (`1SA 13–16`, 4 chapters, 133 verses, 2,102 tokens)** has passed the complete Two-Stage Blind Back-Translation Audit and all `CHARTER.md` v2.0 mechanical, lexical, textual-critical, poetic, and clean-room gates with **`0 errors, 0 warnings`**, exact `auditor_model` stamping across all 4 JSON files, **`H3068 = 63/63/63` (`0` `LORD`)**, **`15:22 = 5/5/5`**, **`15:23 = 4/4/4`**, and **`13` genuine source-verified surgical edits**. Signed off and finalized.
