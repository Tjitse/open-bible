# Pass 3 Two-Stage Blind Back-Translation Audit Report — Job (`JOB`) 26–28

- **Scope:** `JOB 26–28` (`3` chapters, `65` verses, `476` WLC/OSHB tokens; `2` prose / `63` poetic)
- **Files Certified:**
  - `translations/ot/JOB/ch_26.json` (`14` vv, `100` tok; `1` prose / `13` poetic)
  - `translations/ot/JOB/ch_27.json` (`23` vv, `169` tok; `1` prose / `22` poetic)
  - `translations/ot/JOB/ch_28.json` (`28` vv, `207` tok; `0` prose / `28` poetic — Wisdom Hymn)
- **Auditor Stamp (`auditor_model`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Status:** **CERTIFIED CLEAN** (`0` issues, `0` warnings, `auditor_ok: 3`)

---

## Stage 1 → Stage 2 Blind Back-Translation Summary

Stage 1 reviewed English `analytical`, `literary`, `dynamic`, and pericope titles for all `65` verses **before** opening WLC Hebrew, OSHB morphology, Swete `LXX-B`, `brief_JOB.md`, or `exegetical_note`. Stage 2 checked every Stage 1 flag against `data/ot/JOB/ch_26..28.json`, `sources/morphhb/wlc/Job.xml`, `data/ot/glossary_wisdom.json`, and `brief_JOB.md`, resulting in **`8` surgical edits** (`5` high-value fidelity/referent fixes, `3` tightening/idiom fixes).

### Itemized Surgical Edits Applied

| Ref | Tier | Issue Identified (Stage 1 → Stage 2) | Before | After |
|---|---|---|---|---|
| **`26:9`** | `ODV` | Unattested simile (`פַּרְשֵׁז` = *spreading out*, not *like a veil*) | `drawing his storm cloud across it like a veil.` | `spreading his storm cloud across it.` |
| **`26:14`** | `ODV` | Tightened lexical fidelity to Qere `דְּרָכָיו` (*ways*) | `All this is merely the outer edge of his works,` | `All this is merely the outer edge of his ways,` |
| **`27:5`** | `OAV` | Awkward English calque (`אַצְדִּיק אֶתְכֶם`) | `that [lit. if] I should declare-righteous you;` | `that [lit. if] I should declare you righteous;` |
| **`27:15`** | `ODV` | Unattested `"few"` on `שְׂרִידָיו` + unattested/narrowing `"for him"` on `לֹא תִבְכֶּינָה` (cf. `Ps 78:64`, widows weeping for slain/survivors) | `Deadly plague will bury his few survivors,` / `and not even his widows will weep for him.` | `Deadly plague will bury his survivors,` / `and not even his widows will weep.` |
| **`27:19`** | `ODV` | Over-expanded `"honorable burial"` + referent shift (`אֵינֶנּוּ` 3ms = *he is no more*, not *everything has vanished*) | `yet he will receive no honorable burial;` / `he opens his eyes, and everything has vanished.` | `yet receives no burial;` / `he opens his eyes, and he is no more.` |
| **`27:20`** | `ODV` | Redundant invented simile `"like a thief"` double-rendering `גְּנָבַתּוּ` (*steals him away*); `לַיְלָה` = *in the night* | `a midnight whirlwind sweeps him away like a thief.` | `in the night a whirlwind steals him away.` |
| **`27:22`** | `OAV` | Reflexive `[itself]` contradicts Hiphil `וְיַשְׁלֵךְ` and verse's own exegetical note (*hurl blasts/missiles*) | `And it hurls [itself] upon him and does not spare;` | `And it hurls [blasts] upon him and does not spare;` |
| **`28:10`** | `ODV` | Anachronistic mineral specificity `"solid granite"` for `בַּצּוּרוֹת` (`H6697`, *rocks/crags*) | `They tunnel channels straight through solid granite,` | `They tunnel channels straight through solid rock,` |

### Verified Non-Defect Stage 1 Checks (Retained)

- **`26:4` `ODV`** (`Whose help inspired...`): accurate dynamic rendering of `אֶת־מִי` + `נִשְׁמַת־מִי`.
- **`26:12` `OAV/OLV/ODV`**: preserves `Rahab` lock, homograph note (`רָגַע I/II`), Swete `LXX-B` (`κατέπαυσεν`, `τὸ κῆτος`), and K/Q (`ובתובנתו` / `וּבִתְבוּנָתוֹ`).
- **`26:13` `OAV/OLV/ODV`**: preserves `fleeing serpent` lock and `חָלַל I/II` note.
- **`26:14`, `28:11`, `28:26` WLC markings**: verified directly against `sources/morphhb/wlc/Job.xml` (`n="k"`, `n="1"`, `n="v"`, `x-paseq`, `x-samekh`, `x-pe`).
- **`27:2` `ODV`**: concessive `"though he has..."` preserves the oath paradox cleanly for modern readers without altering proposition.
- **`27:23` `OLV/ODV`**: represents both attested construals of archaic `כַפֵּימוֹ` (storm wind personified in `OLV`; mocking onlookers matching Swete `LXX-B` `χεῖρας αὐτῶν` in `ODV`).
- **`28:1` `ODV`** (`washed and refined`): supported by `יָזֹקּוּ` (`H2212`) panning/straining nuance and Swete `LXX-B` `διηθεῖται`.
- **`28:1–4, 9–11` `OLV`**: shift from plural (`they`) in `vv. 3–4` to singular (`the miner / he`) in `vv. 9–11` faithfully tracks MT after the `vv. 7–8` bird/beast lines.
- **`28:1, 26:1, 27:1` DSS & OG notes**: strictly observe verified bounds (no Hebrew DSS fragments survive for `JOB 26–28`; `11Q10` spans portions of `17:14–42:11`; pre-Hexaplaric OG lacked portions of `26:5–11` and `28:14–19`, supplied from Theodotion in Swete `LXX-B`).

---

## Hard-Lock & Hygiene Verification

| Check | Result |
|---|---|
| Verse & Token Count | `65` vv, `476` tokens (PASS) |
| Prose vs. Poetry (`\n` parity) | `2` prose (`26:1, 27:1`, `0` `\n`); `63` poetic (exact 3-tier `\n` parity) (PASS) |
| `H3068` / `LORD` | `H3068 = 0`, `H3069 = 0`, `H3050 = 0`, `0` all-caps `LORD` (PASS) |
| `H136` (`28:28` sole occurrence in `JOB`) | `Lord` across `OAV`, `OLV`, `ODV` (PASS) |
| Divine Names Distribution | `H430 = 1` (`28:23`), `H433 = 3`, `H410 = 4`, `H7706 = 4` (PASS) |
| `H7585` (`Sheol`) | `1/1` (`26:6` — all 3 tiers) (PASS) |
| `H11` (`Abaddon`) | `2/2` (`26:6, 28:22` — all 3 tiers) (PASS) |
| `H7293` (`Rahab`) | `1/1` (`26:12` — all 3 tiers) (PASS) |
| `26:13` (`fleeing serpent`) | Present across all 3 tiers (PASS) |
| Masoretic *Ketiv/Qere* | `3/3` vv / `4` pairs (`26:12, 26:14 [2×], 27:15`) — Qere in tiers, both documented in notes (PASS) |
| Quotes / Markdown / Contractions / Archaics | `0` ASCII quotes, 100% balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language (PASS) |
| `auditor_model` Stamp | Exact required string on `ch_26.json`, `ch_27.json`, `ch_28.json` (PASS) |

## Validator Outputs

- `export_bible.audit_ot_chapter("JOB", 26, src, tr)` → `([], [])`
- `export_bible.audit_ot_chapter("JOB", 27, src, tr)` → `([], [])`
- `export_bible.audit_ot_chapter("JOB", 28, src, tr)` → `([], [])`
- `verify_wisdom.verify_range("JOB", range(26, 29))` → `issues: []`, `warnings: []`, `info: []`, `verses: 65`, `poetry: 63`, `sheol_ok: 1`, `kq_ok: 3`, `kq_total: 3`, `kq_pairs: 4`, `auditor_ok: 3`
