# Pass 2A Fidelity & Lexical Audit Report — 1 Kings (`1KI`) 20–22

- **Scope:** `1KI 20–22` (`126` prose verses; final audit batch of 1 Kings)
- **Sources Cross-Checked:** WLC/OSHB (`data/ot/1KI/ch_20..22.json` + `sources/morphhb/wlc/1Kgs.xml`), Swete LXX (`sources/LXX-Swete-1930/01-Swete_word_with_punctuations.csv`, *3 Kingdoms* Codex Vaticanus [B]), `data/ot/1KI/brief_1KI.md`, `data/ot/glossary_historical.json`, `CHARTER.md` v2.0
- **Status:** **PASS (`0, 0` on all 3 chapters)** — `auditor_model` intentionally left `""` (Pass 3 stamps)

---

## 1. Hard Locks & Quantitative Verification

| Check | `ch 20` (MT) | `ch 21` (MT) | `ch 22` (MT) | Total | Status |
|---|---:|---:|---:|---:|:---:|
| Verses (all `is_poetry: false`, `0` `\n`) | `43` | `29` | `54` | **`126`** | PASS |
| `H3068` (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` `LORD`) | `9` | `9` | `23` | **`41`** | PASS |
| `H3069` | `0` | `0` | `0` | **`0`** | PASS |
| `H136` standalone (`אֲדֹנָי`) | `0` | `0` | `1` (`22:6`) | **`1`** | PASS |
| `H430` (`אֱלֹהִים`) | `6` | `2` | `1` | **`9`** | PASS |
| Masoretic *Ketiv/Qere* (`vv / pairs`) | `1 / 1` (`v. 41`) | `3 / 3` (`vv. 8, 21, 29`) | `2 / 3` (`v. 13`, `v. 49`×2) | **`6 / 7`** | PASS |
| Swete `LXX-B` Chapter Mapping | `3 Kgs 21:1–43` | `3 Kgs 20:1–29` (`vv. 11–12` absent) | `3 Kgs 22:1–54` (`vv. 47–50` absent) | **`ch 20↔21` verified** | PASS |
| Qumran DSS (`6Q4` `6QpapKgs`) | `0` (none extant) | `0` (none extant) | `22:28–31` ONLY | **Strictly bounded** | PASS |
| `auditor_model` | `""` | `""` | `""` | `""` | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **`(0, 0)`** | PASS |

### Specific Lock Confirmations
- **`21:21` Harmonization (`מַשְׁתִּין בְּקִיר` / `עָצוּר וְעָזוּב`):** Matches `1KI 14:10` and `2KI 9:8` verbatim across `OAV` (*“one urinating against a wall, both bond and free [restrained and released] in Israel”*) and `OLV` (*“every male, both bond and free in Israel”*), and aligns with `14:10`/`2KI 9:8` in `ODV`.
- **Swete `LXX-B` Chapter Swap (`ch 20↔21`):** All Swete Greek citations in `ch_20.json` verified directly against raw `1Ki.21:1–43` (Ben-hadad) and all citations in `ch_21.json` verified directly against raw `1Ki.20:1–29` (Naboth), with zero cross-contamination.
- **`kaige` (`γδ`) Recension & `EV` Versification:** Added explicit `kaige` (`γδ`) recension onset marker at `1KI 22:1` (`3 Kingdoms 22:1–4 Kingdoms 25:30`). Verified `MT 22:43–44` = `EV 22:43` and `MT 22:45–54` = `EV 22:44–53` cleanly noted across `22:1, 43–54`.
- **DSS Bounds:** Zero references to `4Q54` or `5Q2`; `6Q4` (`6QpapKgs`) cited strictly at `22:28–31` (plus chapter overview at `22:1` and explicit non-extant notes at `20:1`, `21:1`).
- **Complete *Ketiv/Qere* Registry Verified (all `6` vv / `7` pairs follow *Qere* in primary tiers and document both `Ketiv` and `Qere` in `exegetical_note`):**
  1. `20:41` — K `מעל` / Q `מֵעֲלֵי`
  2. `21:8` — K `הספרים` / Q `סְפָרִים`
  3. `21:21` — K `מבי` / Q `מֵבִיא`
  4. `21:29` — K `אבי` / Q `אָבִיא`
  5. `22:13` — K `דבריך` / Q `דְבָרְךָ`
  6. `22:49` (pair 1/2) — K `עשר` / Q `עָשָׂה`
  7. `22:49` (pair 2/2) — K `נשברה` / Q `נִשְׁבְּרוּ`

---

## 2. Itemized Surgical Edits Applied (`17` edits across `3` files)

### `translations/ot/1KI/ch_20.json` (`5` edits)
1. **`20:7` (`exegetical_note`):** Removed raw `Sp1cp` tag and `token #24` internal reference; rewrote cleanly as public grammatical prose.
2. **`20:11` (`exegetical_note`):** Fixed subject-verb agreement (`puncture` → `punctures`) and noted Swete `3 Kingdoms 21:11` opening `ἱκανούσθω` (*‘Let it suffice!’*).
3. **`20:21` (`literary` & `exegetical_note`):** **MT Fidelity Fix** — replaced LXX-borrowed `captured` in `OLV` with MT-faithful **`struck down`** (`וַיַּךְ`, Hiphil `נָכָה` H5221); updated `exegetical_note` to record Swete `3 Kingdoms 21:21` `ἔλαβεν` as a versional variant rather than an `OLV` reading.
4. **`20:25` (`exegetical_note`):** Removed raw `Sp2fs` tag and `token #7` internal reference; rewrote cleanly as public morphological prose.
5. **`20:31` (`exegetical_note`):** Added Swete `3 Kingdoms 21:31` speaker/pronoun reversal (`καὶ εἶπεν τοῖς παισὶν αὐτοῦ ... τὰς ψυχὰς ἡμῶν`, *‘And he [Ben-hadad] said to his servants ... perhaps he will spare our lives’* vs. MT *‘his servants said to him ... your life’*).

### `translations/ot/1KI/ch_21.json` (`6` edits)
6. **`21:1` (`exegetical_note`):** Added Swete `3 Kingdoms 20:1` variant `τῷ Ἰσραηλείτῃ` (*‘the Israelite’*) vs. MT `הַיִּזְרְעֵאלִי` (*‘the Jezreelite’*) and omission of *‘which was in Jezreel.’*
7. **`21:2` (`exegetical_note`):** Removed raw `Sp1cp` tag and `token #24` internal reference.
8. **`21:3` (`exegetical_note`):** Removed raw `Sp2fs` tag and `token #12` internal reference; noted Swete `3 Kingdoms 20:3` `παρὰ θεοῦ μου` (*‘from my God’*) for MT `מֵיהוָה`.
9. **`21:8` (`exegetical_note`):** Replaced `token #8` / `token #2` with *‘the second occurrence’* / *‘the first occurrence.’*
10. **`21:23` (`exegetical_note`):** Added Swete `3 Kingdoms 20:23` reading `τοῦ Ἰσραήλ` (*‘of Israel’*) instead of MT `יִזְרְעֶאל` (*‘of Jezreel’*).
11. **`21:29` (`exegetical_note`):** Replaced `token #11` / `token #16` with *‘the first occurrence’* / *‘the second occurrence’*; noted Swete `3 Kingdoms 20:29` omits the doubled clause `יַעַן כִּי־נִכְנַע מִפָּנַי` and closing `עַל־בֵּיתוֹ`.

### `translations/ot/1KI/ch_22.json` (`6` edits)
12. **`22:1` (`exegetical_note`):** Added explicit textual-criticism marker that the **`kaige` (`γδ`) recension begins at `1 Kings 22:1` (`3 Kingdoms 22:1`)**, running through `2 Kings 25:30` after non-`kaige` `γγ` (`3 Kingdoms 2:12–21:43`).
13. **`22:13` (`exegetical_note`):** Replaced `at token #20` with *‘for “your word”’* (curly quotes).
14. **`22:21` (`exegetical_note`):** Removed raw `Sp1cp` tag and `token #8` internal reference.
15. **`22:24` (`exegetical_note`):** Removed raw `Sp2fs` tag and `token #18` internal reference.
16. **`22:43` (`exegetical_note`):** Removed raw `Sp1cp` tag and `token #8` internal reference.
17. **`22:49` (`exegetical_note`):** Replaced `at token #2` and `at token #11` with *‘for the verb “made”’* and *‘for the verb “were wrecked”’* (curly quotes).

---

## 3. Post-Edit Verification Output

- `export_bible.audit_ot_chapter('1KI', c, src, trn)`:
  - `20 ([], [])`
  - `21 ([], [])`
  - `22 ([], [])`
- Hygiene check across all `126` verses (`OAV`, `OLV`, `ODV`, `exegetical_note`):
  - `0` ASCII quotes, `0` unbalanced curly double quotes, `0` stray `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` doubled adjacent words, `0` `\n` line breaks, `0` all-caps `LORD`, `0` raw morph tags (`Sp2fs`, `Sp1cp`, `HV*`, `HT*`, `HN*`), `0` `token #` references, `0` `OSHB`/`brief_*.md`/`CHARTER.md`/`AUDIT`/`glossary #`/`offset`, `0` out-of-bounds DSS citations.
  - `auditor_model == ""` verified on all 3 chapters.
