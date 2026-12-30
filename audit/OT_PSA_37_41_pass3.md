# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification Audit — Psalms 37–41 (`B7`, Completes Book I `PSA 1–41`!)

- **Scope:** `translations/ot/PSA/ch_37.json` through `ch_41.json` (`5` chapters, `109` MT verses: `4` prose [`38:1, 39:1, 40:1, 41:1`] / `105` poetic incl. Cat B `37:1`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Protocol:** Strict Two-Stage Blind Back-Translation
  - **Stage 1 (Strictly Blind — English Only):** Extracted and read *only* `analytical`, `literary`, and `dynamic` English strings for all `109` verses (`37:1–41:14`) before opening `data/ot/PSA/`, Swete CSVs, `exegetical_note`, or Pass 2A/2B reports.
  - **Stage 2 (Source Verification & Surgical Fixes):** Checked every Stage 1 flag against `data/ot/PSA/ch_37..41.json`, direct `sources/LXX-Swete-1930/` CSVs (`Psa 36–40`, **not** JSON `lxx_text`), `OT_PSA_37_41_pass2a.md`, and `OT_PSA_37_41_pass2b.md`. Applied `6` minimal surgical fixes preserving all `8/8` Pass 2A apparatus edits and Pass 2B de-echoing; `ch_70.json` left untouched.
- **Certification Stamp Applied (after clean verification):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_37.json`–`ch_41.json`

---

## 1. Hard Locks & Final Certification Checks

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `5` ch / `109` vv (`37`: 40, `38`: 23, `39`: 14, `40`: 18, `41`: 14) | `5` ch / `109` vv | PASS |
| Prose / Poetry & Parity | `4` prose (`38:1, 39:1, 40:1, 41:1`, `0` `\n`) / `105` poetic (Cat B `37:1`, exact parity) | `4` prose / `105` poetic (`OAV == OLV == ODV >= 2` lines) | PASS |
| `H3068` (`יְהוָה`) | `35` (`OAV: 35 YHWH`, `OLV/ODV: 35 Yahweh`, `0` `LORD`) | `35 / 35 / 35`, `0` `LORD` | PASS |
| `H5542` (*Selah*) | `2/2` (`39:6, 39:12`) on dedicated line `\nSelah` across all `3` tiers | `2/2` (`last_line == 'Selah'` on `OAV`/`OLV`/`ODV`) | PASS |
| Ketiv/Qere | `3/3` (`38:21`, `39:1`, `41:3`) | `kq_ok: 3, kq_total: 3, kq_pairs: 3` | PASS |
| False `Sp2fs` (pausal `2ms`) | `39:13` (`עִמָּךְ`), `41:5` (`לָךְ`) — masculine `you` | Verified across all `3` tiers + apparatus | PASS |
| Famous Crux (`40:7`) | MT `אָזְנַיִם כָּרִיתָ לִּי` (*ears dug/opened for me*, zero `body`) | Verified across all `3` tiers | PASS |
| Book I Closing Doxology (`41:14`) | `Blessed [be] YHWH / Blessed be Yahweh / May Yahweh ... be blessed`, `Amen and Amen!` | Verified across all `3` tiers | PASS |
| Swete CSV Verification | Direct `Psa 36–40` CSV check (ignoring JSON `lxx_text`), NFC, `0` bare OXIA | `109 / 109` exact matches, `0` mismatches, `0` non-NFC, `0` bare OXIA | PASS |
| Pass 2A Apparatus Integrity | All `8/8` Pass 2A `exegetical_note` edits preserved verbatim | `8/8` confirmed verbatim | PASS |
| Pass 2B Leitwort & Continuity | `37:1, 7, 8` `chafe` (`3/3`), `ch_70.json` untouched | Verified (`ch_70.json` `auditor_model=''`) | PASS |
| Tier Separation & Hygiene | `0` `OAV==OLV`/`OLV==ODV`/`OAV==ODV` lines `>15` chars; balanced curly quotes (multi-verse `39:5–14`, `40:8–9`); `0` ASCII quotes; `0` single `[...]` in `OLV`/`ODV`; `0` `ODV` `shall`/contractions; `0` vocative `O`; `0` archaisms; `0` doubled words; `0` markdown `*`/`_` in notes | `0` collisions, `0` violations | PASS |
| `auditor_model` Stamp | Exact Pass 3 string on `ch_37..41.json` | `auditor_ok: 5` (exact string confirmed) | PASS |

---

## 2. Surgical Fixes Applied (`6` Edits across `3` Chapters)

Every edit below originated from a **Stage 1 blind English flag** confirmed against WLC Hebrew and Swete Greek in Stage 2:

1. **`ch_37.json` — `PSA 37:19` (`dynamic`):**
   - `They will not be disappointed when hard times strike,` → **`They will not be disgraced when hard times strike,`**
   - *Rationale:* Stage 1 flagged semantic softening of `בּוּשׁ` (H954; Swete `36:19` `καταισχυνθήσονται`). *Disgraced* restores covenantal shame/vindication force without echoing commercial *"put to shame"* and preserves separation from `OLV` (*face shame*).
2. **`ch_40.json` — `PSA 40:11` (`dynamic`):**
   - `I have not held back your unfailing love and truth from the great congregation.` → **`I have not concealed your unfailing love and truth from the great congregation.`**
   - *Rationale:* Stage 1 caught `ODV` repeating *"held back"* across `40:10–12`, blurring distinct Hebrew roots (`כָּלָא` *"restrain/withhold"* in vv. 10 & 12 vs. `כָּחַד` *"conceal/hide"* in v. 11). Restoring *concealed* preserves the exact Hebrew wordplay linking vv. 10 and 12.
3. **`ch_40.json` — `PSA 40:18` (`dynamic`):**
   - `You alone are my helper and my rescuer—` → **`You yourself are my helper and my rescuer—`**
   - *Rationale:* Stage 1 flagged added exclusivity (*"alone"*) absent in MT (`עֶזְרָתִי וּמְפַלְטִי אַתָּה`, no `לְבַדְּךָ`). *You yourself* faithfully renders the emphatic fronted `אַתָּה` while matching `ODV` voice (`40:10`).
4. **`ch_41.json` — `PSA 41:4` (`dynamic`):**
   - `you turn their whole bed of sickness back into health.` → **`you transform their whole sickbed into a place of healing.`**
   - *Rationale:* Stage 1 flagged an awkward mixed metaphor (*"turn a bed back into health"*). The revised line stays natural and vivid while preserving `כָּל־מִשְׁכָּבוֹ`, `הָפַכְתָּ`, and `בְחָלְיוֹ`.
5. **`ch_41.json` — `PSA 41:10` (`literary`):**
   - `Even my trusted confidant, in whom I relied,` → **`Even my trusted confidant, on whom I relied,`**
   - *Rationale:* **Genuine English grammar error caught purely blind in Stage 1!** Idiomatic English requires *"relied **on**"* (never *"relied **in**"*). Fix preserves Pass 2B de-echoing against ESV/NIV *"in whom I trusted"* and keeps `OAV` (*in whom I trusted*) distinct.
6. **`ch_41.json` — `PSA 41:11` (`literary`):**
   - `so I may repay them myself!` → **`so I may repay them!`**
   - *Rationale:* Stage 1 questioned added emphatic *"myself"* (`וַאֲשַׁלְּמָה לָהֶם` carries no `אֲנִי`). Removing *"myself"* restores exact fidelity while remaining distinct from `OAV` (*that I may repay them!*) and `ODV` (*so that I may pay them back what they deserve!*).

---

## 3. Summary of Stage 1 Blind Flags Cleared as Faithful (`KEEP`)

All remaining Stage 1 flags were verified against WLC morphology and Swete `Psa 36–40` and retained intentionally:

- **`37:2` (`ODV` *"summer grass"* / tense):** Vivid seasonal dynamic rendering of `חָצִיר` (`יִמָּלוּ`/`יִבּוֹלוּן`); zero distortion.
- **`37:3, 5, 6, 7, 8, 9, 12, 13, 15, 16, 18, 20, 23, 27, 30, 33, 37, 38`:** Cleanly differentiated OAV/OLV/ODV registers; `37:23` (`ODV`) properly disambiguates Yahweh delighting in the righteous person's path; `37:27` `OLV`/`ODV` rightly capture the imperative of consequence (`וּשְׁכֹן`); `37:28` & `37:38` preserve `OAV` qatal aspect alongside gnomic `OLV`/`ODV`; `37:20` honors doubled `כָּלוּ ... כָּלוּ`.
- **`37:10` (`OLV` *"search his former place closely, and he is gone"*):** Idiomatic English conditional rendering of Hithpolel weqatal `וְהִתְבּוֹנַנְתָּ`.
- **`37:14` (`OLV` *"strung their bow"*):** Defensible concrete image for `וְדָרְכוּ קַשְׁתָּם` (*treading a composite bow with the foot to string/brace it*; explicitly explained in `exegetical_note`).
- **`38:4, 5, 6, 7, 8, 12, 14, 16, 19, 20, 21`:** Verified exact; `38:11` (`OAV` *"even they are not with me"*) faithfully mirrors Hebrew plural `גַּם־הֵם` agreeing with dual `עֵינַי`; `38:14` (`ODV` *"act like someone deaf who cannot hear"*) accurately conveys role-play simile; `38:17` (`OLV`/`ODV`) idiomatically renders elliptical negative wish `אָמַרְתִּי פֶּן`; `38:20` preserves MT `חַיִּים` and `שָׁקֶר`.
- **`39:1, 2, 3, 5, 6, 11, 12, 13, 14`:** Verified exact; `39:7` (`OLV` *"a man ... their commotion ... he heaps up"*) intentionally mirrors the Hebrew sg → 3mp → 3ms shift (`אִישׁ` / `יֶהֱמָיוּן` / `יִצְבֹּר` / `אֹסְפָם`); `39:14` (`ODV` *"stern gaze ... smile again"*) matches `בָּלַג` (H1082).
- **`40:1, 3, 5, 6, 7, 10, 12, 13, 14, 15, 16, 17`:** Verified exact; `40:1` idiomatic word order in `OLV`/`ODV`; `40:5` (`ODV` *"false gods"*) valid contextual gloss of `רְהָבִים` / `שָׂטֵי כָזָב`; `40:12` (`ODV` *"do not hold back"*) matches valid vetitive reading of `לֹא־תִכְלָא` (and `Swete 39:12` `μὴ μακρύνῃς`); `40:10` (`ODV` *"your righteousness"*) clarifies `צֶדֶק` via v. 11.
- **`41:3, 5, 7, 8, 9, 14`:** Verified exact; `41:3` follows Qere `וְאֻשַּׁר`; `41:4` keeps MT's abrupt 3rd → 2nd person shift (`הָפַכְתָּ`); `41:9` matches `דְּבַר־בְּלִיַּעַל יָצוּק בּוֹ`; `41:14` seals Book I (`PSA 1–41`) cleanly across all `3` tiers.

---

## 4. Post-Edit & Post-Stamp Verification Output

- **`verify_wisdom.verify_range("PSA", range(37, 42))`:**
  `{'book': 'PSA', 'chapters': 5, 'verses': 109, 'issues': [], 'warnings': [], 'info': [], 'h3068': 35, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 35, 'olv_yahweh': 35, 'odv_yahweh': 35, 'poetry': 105, 'sheol_ok': 0, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 5}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 37`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=40`, `errs=[]`, `warns=[]`
  - `PSA 38`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=23`, `errs=[]`, `warns=[]`
  - `PSA 39`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=14`, `errs=[]`, `warns=[]`
  - `PSA 40`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=18`, `errs=[]`, `warns=[]`
  - `PSA 41`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=14`, `errs=[]`, `warns=[]`
- **Hard-Lock & Swete CSV Audit Suite:**
  `prose=4 ['38:1', '39:1', '40:1', '41:1']`, `poetry=105`, `H3068=35, OAV_YHWH=35, OLV_Yahweh=35, ODV_Yahweh=35`, `Selah=['39:6', '39:12']`, `Swete quoted & checked=109, mismatches=0`, `non_nfc=0, bare_oxia=0`, `collisions=0`, `issues=0`, `ch_70.json auditor_model=''`.
- **Verdict:** **CERTIFIED — `0` errors, `0` warnings, `auditor_ok: 5`. Psalms Book I (`PSA 1–41`) is complete.**
