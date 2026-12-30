# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Amos 6–9 & Obadiah 1 (`B5`)

**Scope:** `AMO/ch_06.json`–`ch_09.json` + `OBA/ch_01.json` (`5` chapters, `81` verses) — completes both **Amos** (`9/9`, `146` vv) and **Obadiah** (`1/1`, `21` vv)  
**Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (`5/5` chapters verified exact)  
**Base Text & Witnesses:** WLC / OSHB morph + Swete `LXX-B` (`81/81` aligned)  
**Status:** **CERTIFIED — `PERFECT (0 errors, 0 warnings)`**

---

## 1. Two-Stage Protocol Summary

- **Stage 1 (Blind Back-Translation):** Read ONLY English `analytical`, `literary`, `dynamic`, and pericope titles across all `81` verses (`stage1_english.txt`) prior to opening Hebrew/LXX sources, briefs, or `exegetical_note`s. Flagged comparative polarity, referent/person shifts, title/noun additions, collocations, and prepositions.
- **Stage 2 (Source Check & Surgical Fixes):** Verified all Stage 1 flags and remaining verses against WLC Hebrew, OSHB morphology, Swete `LXX-B`, `brief_AMO.md`, and `brief_OBA.md`. Applied **8 surgical edits** (7 tier edits + 1 note alignment) across 5 files; zero hard locks altered.

---

## 2. Itemized Surgical Edits Applied

| Ref | Tier / Field | Before | After | Source Basis / Rationale |
|---|---|---|---|---|
| `AMO 6:2` | `ODV` | `or is your territory larger than theirs?` | `or is their territory larger than yours?` | **Critical polarity fix:** MT `אִם־רַב גְּבוּלָם מִגְּבֻלְכֶם` & LXX `εἰ πλέονα τὰ ὅρια αὐτῶν ἐστὶν τῶν ὑμετέρων ὁρίων` compare *their* border against *yours*; previously inverted. |
| `AMO 6:7` | `ODV` | `and the drunken banquets of those who sprawl in luxury will come to an end.` | `and your sprawling, drunken banquets will come to an end.` | Fixes mid-sentence 2nd→3rd person clash (`you will now lead ... those who sprawl`) while preserving `סְרוּחִים` pun and `ODV`’s cohesive direct address across vv. 1–7. |
| `AMO 7:10` | `ODV` | `the chief priest at Bethel` | `the priest at Bethel` | Removes unwarranted title `chief`; MT has simple `כֹּהֵן בֵּית־אֵל`, LXX `ὁ ἱερεὺς Βαιθὴλ` (`OAV`/`OLV`: `priest of Bethel`). |
| `AMO 7:10` | `exegetical_note` | `chief state priest at Bethel (כֹּהֵן בֵּית־אֵל, H3548 + H1008)` | `state priest at Bethel (כֹּהֵן בֵּית־אֵל, H3548 + H1008)` | Aligns note terminology with MT wording without overclaiming `chief`. |
| `AMO 8:10` | `OLV` | `and shave baldness upon every head;` | `and baldness upon every head;` | Removes awkward collocation `shave baldness`; mirrors Hebrew zeugma `וְהַעֲלֵיתִי עַל־כָּל־מָתְנַיִם שָׂק וְעַל־כָּל־רֹאשׁ קָרְחָה` cleanly. |
| `AMO 9:3` | `ODV` | `Even if they hide among the caves on the summit of Mount Carmel,` | `Even if they hide on the very summit of Mount Carmel,` | Removes unwarranted noun `among the caves` (absent from MT `בְּרֹאשׁ הַכַּרְמֶל` and LXX `εἰς τὴν κορυφὴν τοῦ Καρμήλου`). |
| `AMO 9:7` | `ODV` | `“Are you any different to me than the people of Cush,` | `“To me, are you any different from the people of Cush,` | Corrects non-standard `different ... than` → `different ... from` and improves spoken cadence. |
| `OBA 1:7` | `OLV` | `there is no discernment left in him!` | `there is no discernment left in you!` | Resolves blind-read referent jolt after three lines of `your` (`OBA 1:3` `OLV` similarly smooths MT’s 2ms→3ms shift); `OAV` and `exegetical_note` retain literal `בּוֹ`. |

### Reviewed & Retained (No Edit Needed)
- `AMO 6:10` (`OAV`/`OLV`): `OAV` faithfully preserves Hebrew shifts; `OLV` already disambiguates speaker (`the kinsman`).
- `AMO 6:14` (`OAV`): `God of the Hosts` faithfully tracks arthrous `אֱלֹהֵי הַצְּבָאוֹת` (contrast anarthrous `6:8`).
- `AMO 6:13` (`ODV`): `Lo-debar—a place of nothing` and `Karnaim, the twin horns of power` preserve Hebrew double entendres.
- `AMO 7:8`, `8:2`: English `them` for collective singular `לוֹ` (`עַמִּי יִשְׂרָאֵל`) is natural across all tiers and noted in `exegetical_note`.
- `AMO 7:17` (`ODV`): `by invaders` accurately unpacks Pual passive agent (supported by context/note).
- `AMO 8:5` (`ODV`), `8:6` (`ODV`): `saying to yourselves` reflects inner monologue; `sell them` refers cleanly to the impoverished buyers.
- `AMO 8:7` (`OAV`): `never forget forever` faithfully reflects emphatic `אִם־אֶשְׁכַּח לָנֶצַח`.
- `OBA 1:13` (`ODV`), `1:17` (`OLV`/`ODV`), `1:21` (`ODV`): `my people’s gates`, `its [rightful] inheritance` (collective `מוֹרָשֵׁיהֶם`), and `to Yahweh alone` are sound tier-appropriate renderings.

---

## 3. Hard-Lock & Hygiene Verification

| Check | Result |
|---|---|
| Compound `אֲדֹנָי יְהוִה` (`H136+H3069`) | **14/14** (`13` in `AMO 6–9`: `6:8; 7:1, 2, 4×2, 5, 6; 8:1, 3, 9, 11; 9:5, 8`; `1` in `OBA 1:1`) — `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`) |
| `AMO 9:2` `H7585` `Sheol` | **3/3 tiers** (`Sheol` in `OAV`, `OLV`, `ODV`) |
| Masoretic *Ketiv/Qere* notes | **4/4** (`AMO 8:4` `ענוי`/`עֲנִיֵּי`; `AMO 8:8` `ונשקה`/`וְנִשְׁקְעָה`; `AMO 9:6` `מעלותו`/`מַעֲלוֹתָיו`; `OBA 1:11` `שערו`/`שְׁעָרָיו`) |
| `AMO 8:5` `OAV` `pass` | **PASS** (`When will the new-moon pass`) |
| `OBA 1:11` `ODV` hard lock | **PASS** (`Jacob’s wealth ... his gates ... divide up Jerusalem`) |
| Prose / poetry & `\n` parity | **PASS** (`AMO 6`: poetry 1–14; `AMO 7`: prose 1–17; `AMO 8`: prose 1–3, poetry 4–14; `AMO 9`: prose 1, poetry 2–15; `OBA 1`: poetry 1–21; exact `\n` parity across `OAV`/`OLV`/`ODV`) |
| Typography & register hygiene | **PASS** — `0` ASCII quotes, `100%` balanced curly quotes (5 note hits are legitimate digit possessives: `7’s`, `3’s`, `9:12’s`, `3’s`, `1:11’s`), `0` all-caps `LORD`, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language |
| `auditor_model` exact stamp | **5/5** chapters exact match |

---

## 4. Automated Validator Outputs

- **`export_bible.audit_ot_chapter`:**
  - `AMO 6: ([], [])`
  - `AMO 7: ([], [])`
  - `AMO 8: ([], [])`
  - `AMO 9: ([], [])`
  - `OBA 1: ([], [])`
- **`python pipeline\verify_minor_prophets.py AMO`:**
  - `Chapters: 9 | Verses: 146 | auditor_model: 9/9`
  - `Divine Name tokens: H3068=60, H3069=21 | OAV YHWH=81, OLV Yahweh=81, ODV Yahweh=81`
  - `Poetry: 124 | Sheol: 1/1 | K/Q noted: 3/3 (3 pairs)`
  - `Status: PERFECT (0 errors, 0 warnings)`
- **`python pipeline\verify_minor_prophets.py OBA`:**
  - `Chapters: 1 | Verses: 21 | auditor_model: 1/1`
  - `Divine Name tokens: H3068=6, H3069=1 | OAV YHWH=7, OLV Yahweh=7, ODV Yahweh=7`
  - `Poetry: 21 | Sheol: 0/0 | K/Q noted: 1/1 (1 pairs)`
  - `Status: PERFECT (0 errors, 0 warnings)`
