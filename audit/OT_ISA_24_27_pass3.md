# Pass 3 Two-Stage Blind Back-Translation Audit — Isaiah (`ISA`) 24–27

- **Scope:** `ISA` chapters **24–27** (*Isaiah Apocalypse*) — **69** verses, **824** WLC/OSHB tokens
- **Auditor Stamp Applied (`ch_24.json`–`ch_27.json`):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Final Verification:** `export_bible.audit_ot_chapter` = **`([], [])`** across all 4 chapters; **`0`** errors/warnings on `ISA 24–27` in `verify_major_prophets.py` (1 expected `[INFO] YAHWEH_EXPLICIT ISA 25:11 odv: 1 vs 0 tokens`)

---

## 1. Two-Stage Protocol Summary

1. **Stage 1 — Blind Back-Translation:** Read all 69 verses (pericope titles + English `analytical`, `literary`, `dynamic` tiers only) prior to opening Hebrew/LXX sources, brief, or glossary. Logged ~20 candidate flags across referent clarity, hyphenation, register, ellipsis, tense/person shifts, and cruces.
2. **Stage 2 — Source Verification:** Checked every Stage 1 flag against WLC Hebrew, OSHB morphology, Swete `LXX-B`, `brief_ISA.md`, `glossary_major_prophets.json`, and every `exegetical_note` Greek citation. Confirmed 5 genuine surgical defects/ambiguities; cleared all remaining flags as accurate reflections of Hebrew syntax, dynamic clarity, or documented poetic/text-critical choices.

---

## 2. Hard Locks & Quantitative Verification

| Check | Expected | Verified |
|---|---:|---:|
| Verses / WLC tokens | `69` vv / `824` tokens | **`69` vv / `824` tokens** |
| `is_poetry: true` & exact `\n` parity (`OAV`/`OLV`/`ODV`) | `69/69` | **`69/69`** |
| `H3068` (`YHWH` / `Yahweh`) | `27` | **`27`** (`0` `LORD`) |
| `H3069` (`25:8` `אֲדֹנָי יְהוִה`) | `1` | **`1`** (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) |
| `H3050` (`26:4` `בְּיָהּ`) | `1` | **`1`** (`Yah` across all 3 tiers) |
| Masoretic *Ketiv/Qere* | `2` vv / `3` pairs | **`2` vv / `3` pairs** (`25:10` `במי`/`בְּמוֹ`; `26:20` `דלתיך`/`דְּלָתְךָ`, `יעבור`/`יַעֲבָר`) |
| `27:1` *Leviathan* / `26:19` resurrection | Present & annotated | **Verified** (`לִוְיָתָן` + `תַּנִּין`; `26:19` `נְבֵלָתִי` / `טַל אוֹרֹת` / `תַּפִּיל`) |
| ASCII quotes / unbalanced curly quotes (incl. `26:1–6`) | `0` | **`0`** |
| `behold` / `shall` / contractions / `[...]` in `OLV`/`ODV` | `0` | **`0`** |
| Doubled words / stray `*`/`_` / internal meta-language | `0` | **`0`** |
| Swete `LXX-B` citations in `exegetical_note` vs. `lxx_text` | Exact match | **100% character-exact** |
| Word ratio (`0.85 <= ec/hc <= 4.2`) | All 207 tier units | **All pass** |
| Exact `auditor_model` stamp | `4/4` files | **`4/4` exact match** |

---

## 3. Surgical Edits Applied (`5` Verse-Tier Fixes)

1. **`ISA 25:4` (`OAV`) — Hyphenation & lexical consistency:**
   - Hebrew: `כְּזֶרֶם קִיר` (no preposition hyphenated to `זֶרֶם`; matches `מִזֶּרֶם` earlier in the verse).
   - **Before:** `like a storm-against a wall.`
   - **After:** `like a rainstorm [against] a wall.`
2. **`ISA 25:11` (`OLV` & `ODV`) — Subject-shift referent disambiguation:**
   - Hebrew shifts subject from Moab (colon 1) back to Yahweh (colon 3, `וְהִשְׁפִּיל גַּאֲוָתוֹ`); both tiers risked reading `he` as Moab.
   - **`OLV` Before:** `Moab will fling out his hands inside it` … `yet he will humble his pride despite every deft sweep of his hands.`
   - **`OLV` After:** `Moab will fling out its hands inside it` … `yet he will humble its pride despite every deft sweep of its hands.` (keeps `OLV` `Yahweh` count strictly equal to `H3068+H3069=0` while cleanly isolating Moab as `its` vs. Yahweh as `he`).
   - **`ODV` Before:** `yet he will humble its arrogance despite every clever stroke of its hands.`
   - **`ODV` After:** `yet Yahweh will humble its arrogance despite every clever stroke of its hands.` (also resolves `25:12` `ODV` `He`).
3. **`ISA 26:11` (`OLV`) — Judgment-prayer register:**
   - Hebrew: `יֶחֱזוּ וְיֵבֹשׁוּ` (jussive calling down covenant vindication and devouring fire).
   - **Before:** `and blush with shame!`
   - **After:** `and be put to shame!`
4. **`ISA 27:1` (`OLV`) — Omitted locative clause `אֲשֶׁר בַּיָּם`:**
   - Hebrew: `אֶת־הַתַּנִּין אֲשֶׁר בַּיָּם`.
   - **Before:** `and he will slay the sea dragon.`
   - **After:** `and he will slay the dragon that is in the sea.`
5. **`ISA 27:7` (`OLV`) — Referent collision (`their attacker` vs. `by him`):**
   - Hebrew: `אִם־כְּהֶרֶג הֲרֻגָיו הֹרָג`.
   - **Before:** `Or have they been slain like the slaughter of those slain by him?`
   - **After:** `Or have they been slain in the slaughter of those he slew?` (binds `he` to the subject `he` of line 1 and retains the triple cognate echo).

---

## 4. Key Cleared Stage 1 Flags

- **`24:5, 24:6, 24:20, 24:21` (`ODV`):** Dynamic clarifications (`God’s instructions`, `covenant curse`, `flimsy shelter in a storm`, `spiritual powers`) are faithful to immediate context and `exegetical_note` analysis.
- **`24:14–15`:** `מִיָּם` (`west`) and `בָּאֻרִים` (`regions of dawn / east`) accurately capture the east–west merism and crux documentation.
- **`24:23`:** `abashed` (`חָפֵר`) is crisp literary English; Swete’s `לְבֵנָה`/`חוֹמָה` misreading is accurately documented.
- **`25:12`:** Abrupt 2ms address (`חוֹמֹתֶיךָ`) accurately tracks MT.
- **`26:16, 26:18`:** Sudden 3pl shift (`פְּקָדוּךָ`) and obstetrical `נָפַל` (`come to birth`) faithfully track MT.
- **`27:2`:** Leningrad `כֶּרֶם חֶמֶד` (`delight`) retained with `כֶּרֶם חֶמֶר` variant documented.
- **`27:8, 27:12`:** `בְּסַּאסְּאָה` dual gloss, person shift (`תְּרִיבֶנָּה`/`הָגָה`), `הַנָּהָר` (`Euphrates`), and `ODV` `lovingly gathered` (`תְּלֻקְּטוּ לְאַחַד אֶחָד`) are accurate and well-grounded.

---

## 5. Certification

**PASS 3 CERTIFIED — `ISA 24–27` (`69` vv, `824` tokens).** All 4 chapter JSONs carry the exact committee stamp and pass `export_bible.audit_ot_chapter` (`([], [])`) and `verify_major_prophets.py` (`0` errors/warnings).
