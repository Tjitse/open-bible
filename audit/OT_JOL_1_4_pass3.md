# Pass 3 Two-Stage Blind Back-Translation Audit Report — Joel (`JOL 1–4`)

**Auditor / Certifier Stamp:** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`  
**Scope:** ALL `4/4` chapters · `73` verses · `957` WLC/OSHB tokens (`ch_01.json`–`ch_04.json`)  
**Result:** **`PERFECT (0 errors, 0 warnings)`** · `audit_ot_chapter("JOL", 1..4)` → **`([], [])`**

---

## 1. Stage 1 — Blind Back-Translation (English Only)

Before opening `brief_JOL.md`, `glossary_minor_prophets.json`, WLC Hebrew/OSHB source JSONs, or the Swete 1930 LXX CSVs, all `73` verses and pericope titles across `analytical`, `literary`, and `dynamic` were read strictly in English.

Items flagged blindly for Stage 2 source verification:
1. **`1:7` `ODV`:** Slight redundancy (`branches` / `twigs`) and phrasing shift (`tossed the branches bare`) relative to `OAV`/`OLV` (`cast [it] away` / `tossed it aside`).
2. **`1:20` `OLV`:** Two-word `stream beds` inconsistent with `1:20` `ODV` `streambeds` and `4:18` `OLV`/`ODV` `streambed`.
3. **`2:13` `OLV`:** `patient in anger` risks reading as “patient *while* angry” rather than “slow to become angry.”
4. **`2:17` `ODV`:** Mid-couplet referent shift `them` → `us` → `their` (`rule over them` / `taunt us, ‘Where is their God?’`).
5. **`2:23` `OLV`:** Lexical shift from `autumn rain` (line 3) to `early rain and the late rain` (line 4), breaking repetition of the opening noun.
6. **`3:1` `OLV`:** Asymmetric pairing `your aged ones` vs. `your young men`.
7. **`3:5` `OLV`:** Hanging em-dash (`just as Yahweh promised— / among the survivors whom Yahweh calls.`) allows misattachment of the final phrase to `deliverance awaits` or `promised`.
8. **Evaluated & retained (no change warranted):** `1:6` `fierce-lion`/`lioness` (`לָבִיא` H3833); `2:17` `OAV` `[or: make a byword of them]` (`מָשַׁל I/II`); `4:11` `ODV` `heavenly warriors` (supported by note); `4:19` `ODV` `within their land` (preserves MT `בְּאַרְצָם` ambiguity).

---

## 2. Stage 2 — Source Check & Surgical Edits Applied (`7` Edits)

Every Stage 1 flag was verified against WLC Hebrew, OSHB morphology, `brief_JOL.md`, `glossary_minor_prophets.json`, and Swete 1930 LXX (`Joe.2:28–32` and `Joe.3:1–21` pulled directly from `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`).

| Ref | Tier | Before | After | Source Basis |
|---|---|---|---|---|
| `1:7` | `ODV` | `it stripped away their bark and tossed the branches bare,\nleaving their peeled twigs bleached white.` | `it stripped their bark clean and tossed it aside,\nleaving their twigs bleached white.` | MT `חָשֹׂף חֲשָׂפָהּ וְהִשְׁלִיךְ`; removes `branches`/`twigs` tautology |
| `1:20` | `OLV` | `for the stream beds have dried up,` | `for the streambeds have dried up,` | Internal consistency with `1:20` `ODV` & `4:18` `OLV`/`ODV` (`אֲפִיקֵי`, H650) |
| `2:13` | `OLV` | `patient in anger, rich in steadfast love,` | `slow to anger, rich in steadfast love,` | MT `אֶרֶךְ אַפַּיִם` (H750+H639); `Exod 34:6` creed; removes ambiguity |
| `2:17` | `ODV` | `Why should the surrounding peoples taunt us, ‘Where is their God?’”` | `Why should the surrounding peoples taunt them, ‘Where is their God?’”` | MT `בָּם` / `אֱלֹהֵיהֶם`; fixes 3p→1p→3p pronoun slip |
| `2:23` | `OLV` | `and he has poured down for you rain—the early rain and the late rain, as before.` | `and he has poured down for you rain—the autumn rain and the spring rain, as before.` | Locks repeated `מוֹרֶה` (H4175) with line 3 `autumn rain` |
| `3:1` | `OLV` | `your aged ones will dream dreams,` | `your old men will dream dreams,` | MT `זִקְנֵיכֶם` (H2205 m.pl.); symmetry with `your young men` (`בַּחוּרֵיכֶם`) |
| `3:5` | `OLV` | `just as Yahweh promised—\namong the survivors whom Yahweh calls.` | `just as Yahweh promised,\nand among the survivors will be those whom Yahweh calls.` | MT `וּבַשְּׂרִידִים אֲשֶׁר יְהוָה קֹרֵא`; removes em-dash attachment ambiguity |

---

## 3. Hard-Lock & Apparatus Verification

- **Divine Name (`H3068`):** `33/33` (`OAV` `YHWH=33`, `OLV` `Yahweh=33`, `ODV` `Yahweh=33`; `H3069=0`; `0` `LORD`).
- **Masoretic *Ketiv/Qere*:** `1/1` (`4:1` `אשוב` / `אָשִׁיב` documented in `exegetical_note`, *Qere* followed in primary tiers).
- **Prose vs. Poetry:** `1:1` prose (`is_poetry: false`, `0` `\n`); `72/73` poetic verses (`is_poetry: true`, exact `OAV`/`OLV`/`ODV` `\n` parity across all `73` verses).
- **`[EV ...]` Versification Tags:** All `5/5` verses in `ch_03` (`[EV 2:28]`–`[EV 2:32]`) and all `21/21` verses in `ch_04` (`[EV 3:1]`–`[EV 3:21]`) carry explicit leading EV tags in `exegetical_note`.
- **Swete LXX Greek Verification:** `117/117` Greek spans across `JOL 1–4` `exegetical_note`s verified against chapter `lxx_text` (`ch 1–2`) and raw Swete 1930 CSV (`Joe.2:28–32` & `Joe.3:1–21`, confirming `ch 3–4` bypassed the `data/ot/JOL/ch_03.json` offset trap).
- **Thematic & Lexical Locks:**
  - `יוֹם יְהוָה` (`Day of Yahweh`): **`5×` exact** in all 3 tiers (`1:15; 2:1, 11; 3:4; 4:14`).
  - Fourfold locust catalogue (`1:4`, rotated `2:25`): locked identically across tiers (`shearing`, `swarming`, `leaping`, `consuming`).
  - `3:5` `OAV`: `[will be those] whom` confirmed.
  - `4:21` `OAV`: `[lit. acquit / cleanse]` and `not [yet] avenged` confirmed.
  - Clean-room originality confirmed on key passages (`1:4`, `2:12–13`, `2:25`, `3:1–5`, `4:10`, `4:14`, `4:16`, `4:18`).
- **Typography & Register Hygiene:** `0` straight ASCII quotes, chapter-level balanced curly quotes (`2:19–20` multi-verse speech properly opened/closed), `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language in `exegetical_note`.
- **Stamping:** `auditor_model` stamped identically on `4/4` files (`ch_01.json`–`ch_04.json`).

## 4. Final Automated Gate Results

```text
audit_ot_chapter(JOL, 1) -> ([], [])
audit_ot_chapter(JOL, 2) -> ([], [])
audit_ot_chapter(JOL, 3) -> ([], [])
audit_ot_chapter(JOL, 4) -> ([], [])
Day of YHWH/Yahweh: {'analytical': 5, 'literary': 5, 'dynamic': 5}
Post-edit issues: 0 []

=== JOL VERIFICATION ===
Chapters: 4 | Verses: 73 | auditor_model: 4/4
Divine Name tokens: H3068=33, H3069=0 | OAV YHWH=33, OLV Yahweh=33, ODV Yahweh=33
Poetry: 72 | Sheol: 0/0 | K/Q noted: 1/1 (1 pairs)
Status: PERFECT (0 errors, 0 warnings)
```
