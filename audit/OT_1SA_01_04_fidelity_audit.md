# Pass 2A Fidelity & Lexical Audit Report — 1 Samuel 1–4 (`1SA 1–4`)

> **Governance:** `CHARTER.md` v2.0  
> **Scope Audited:** `translations/ot/1SA/ch_01.json` – `ch_04.json` (`4` chapters, `107` verses, `1,645` WLC/OSHB tokens)  
> **Primary Witnesses Verified:** MT/WLC (`data/ot/1SA/ch_01..04.json`), Swete LXX (`Codex Vaticanus [B]`), `glossary_historical.json` (`183` locked terms; `62` active in `1SA 1–4`), `brief_1SA.md`, and strictly verified `4QSamᵃ` (`4Q51`, *DJD XVII*) extant bounds  
> **Status:** **PASS — `0` errors, `0` warnings across all 4 chapters (`auditor_model` intentionally left `""` for Pass 3)**

---

## 1. Quantitative Verification Gate Summary

| Chapter | Verses | WLC Tokens | `H3068` (Src / OAV / OLV / ODV) | `H430` | Poetry (`vv` / `lines`) | K/Q (`vv` / `pairs`) | `4QSamᵃ` (`4Q51`) Extant Bounds | `audit_ot_chapter` |
|---:|---:|---:|---|---:|---:|---:|---|---|
| `ch_01` | `28` | `415` | `23 / 23 / 23 / 23` | `1` | `0 / 0` | `0 / 0` | `1:9, 11–13, 17–18, 22–28` | **`0` err, `0` warn** |
| `ch_02` | `36` | `556` | `25 / 25 / 25 / 25` | `4` | **`10 / 36`** (`2:1–10`) | **`4 / 5`** (`2:3, 9, 10[2×], 16`) | `2:1–10, 16–36` | **`0` err, `0` warn** |
| `ch_03` | `21` | `304` | `19 / 19 / 19 / 19` | `3` | `0 / 0` | `1 / 1` (`3:2`) | `3:1–4, 18–21` | **`0` err, `0` warn** |
| `ch_04` | `22` | `370` | `5 / 5 / 5 / 5` | `11` | `0 / 0` | `1 / 1` (`4:13`) | `4:3–4, 9–10, 12` | **`0` err, `0` warn** |
| **Total** | **`107`** | **`1,645`** | **`72 / 72 / 72 / 72`** | **`19`** | **`10 / 36`** | **`6 / 7`** | **100% strictly bounded** | **`0` err, `0` warn** |

### Charter Hard-Lock Checklist
- **Tetragrammaton (`H3068`):** Exact **`72/72/72`** parity (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`); **`0`** all-caps `LORD` across all tiers.
- **`יְהוָה צְבָאוֹת` (`1:3, 11; 4:4`):** Strictly `YHWH of Hosts` (`OAV`) / `Yahweh of Hosts` (`OLV`/`ODV`) on all 3 occurrences.
- **`מָשִׁיחַ` (`2:10, 35`):** Strictly `anointed-one` (`OAV`) / `anointed one` (`OLV`/`ODV`).
- **Hannah’s Song (`2:1–10`):** Strictly `is_poetry: true` with exact `OAV = OLV = ODV` line counts **`5, 3, 4, 2, 4, 2, 2, 6, 3, 5 = 36`**. All other **`97`** verses strictly `is_poetry: false` with **`0`** `\n`.
- **`2:6` `Sheol` Hard Lock:** Contains **`Sheol`** in all 3 tiers (`OAV`, `OLV`, `ODV`); **`0`** `hell` or `grave`.
- ***Ketiv/Qere* (`6` vv / `7` pairs):** `2:3` (`ולא`/`וְלוֹ`), `2:9` (`חסידו`/`חֲסִידָיו`), `2:10` (`מריבו`/`מְרִיבָיו`, `עלו`/`עָלָיו`), `2:16` (`לו`/`לֹא`), `3:2` (`ועינו`/`וְעֵינָיו`), `4:13` (`יך`/`יַד`) — all 7 follow *Qere* in main tiers and explicitly document both `Ketiv` and `Qere` in `exegetical_note`.
- **Paragraph Starts:** 100% verified against WLC (`ch_01`: `[1]`; `ch_02`: `[1, 11, 22, 27]`; `ch_03`: `[1, 2, 4, 6, 11, 19]`; `ch_04`: `[1, 18]`).
- **Critical Exegetical & Homograph Checks:**
  - `1:11, 22–24`: Nazirite vow & MT `three bulls` vs. `4QSamᵃ`/Swete LXX `B` `three-year-old bull` accurately preserved and annotated.
  - `2:29`: `לְהַבְרִיאֲכֶם` correctly rendered as `בָּרָא` II (`H1254b`, *fatten yourselves*), never *create*.
  - `3:13`: Masoretic *Tiqqun Soferim* (`לָהֶם` vs. `לֵאלֹהִים` / Swete `B` `κακολογοῦντες θεὸν`) accurately preserved and annotated.
  - `4:8`: Lowercase plural foreign `gods` across all 3 tiers.
  - `4:21`: *Ichabod* locked with Hebrew `אִי־כָבוֹד` & Swete `B` `Οὐαὶ βαρχαβώθ` note.
  - `H6372`: Proper name *Phinehas* across all occurrences; zero leakage of legacy offensive Strong’s gloss.
- **Formatting, Quotes & Hygiene:**
  - **`0`** straight ASCII quotes (`'`/`"`).
  - **100% balanced curly quotes** across all 4 chapters (`OAV`, `OLV`, `ODV`, and all `107` `exegetical_note` fields). Note: per-verse double-quote imbalances reflect legitimate multi-verse direct speeches (`1:15–16`, `1:26–28`, `2:1–10`, `2:23–25`, `2:27–36`, `3:11–14`, `4:7–9`).
  - **`0`** single `[...]` in `OLV`/`ODV`.
  - **`0`** stray `*` or `_` in `exegetical_note`.
  - **`0`** internal filenames or raw JSON keys in public notes.
  - **`0`** `shall` or contractions in `ODV`.
  - **`0`** archaic KJV diction (`thou`, `thee`, `thy`, `unto`, `hath`, `doth`, `hearken`, etc.).
  - **`0`** Cyrillic/non-Greek homoglyphs remaining (fixed **1** genuine corruption at `2:11` — see §2!).
  - **`auditor_model`:** Left `""` in all 4 JSON files.

### Word-Count Ratio Bounds (`[0.85, 4.20]`)

| Chapter | `OAV` (min / max / avg) | `OLV` (min / max / avg) | `ODV` (min / max / avg) |
|---:|---|---|---|
| `ch_01` | `1.50` (`v23`) / `2.41` (`v24`) / `1.85` | `1.30` (`v12`) / `2.53` (`v24`) / `1.80` | `0.93` (`v2`) / `2.55` (`v4`) / `1.71` |
| `ch_02` | `1.31` (`v21`) / `2.47` (`v35`) / `1.89` | `1.25` (`v24`) / `2.67` (`v6`) / `1.99` | `1.31` (`v23`) / `2.83` (`v5`) / `1.97` |
| `ch_03` | `1.46` (`v12`) / `2.23` (`v14`) / `1.77` | `1.42` (`v20`) / `2.13` (`v5`) / `1.75` | `1.31` (`v1`) / `2.30` (`v19`) / `1.75` |
| `ch_04` | `1.54` (`v9`) / `2.27` (`v20`) / `1.90` | `1.65` (`v1`) / `2.24` (`v19`) / `1.88` | `1.13` (`v14`) / `2.43` (`v19`) / `1.80` |

---

## 2. Itemized Surgical Edits Applied (`13` Edits Across `4` Chapters)

### `ch_01.json` (`1` edit)
1. **`1:11` (`exegetical_note` — LXX completeness):** Added verified note that Swete LXX (`B`) also omits `וְלֹא־תִשְׁכַּח אֶת־אֲמָתֶךָ` (*“and not forget your maidservant”*).

### `ch_02.json` (`7` edits)
2. **`2:11` (`exegetical_note` — CRITICAL Cyrillic Homoglyph Fix):** Replaced mixed-script **Cyrillic `К` (`U+041A`) + Cyrillic `а` (`U+0430`)** in `(Каὶ κατέλιπεν…)` with pure Greek **`Κα`** (`U+039A U+03B1`) → `(Καὶ κατέλιπεν αὐτὸν ἐκεῖ ἐνώπιον Κυρίου)`.
3. **`2:5` (`OLV` — Lexical Fidelity & Clean-Room):** Changed `while she who had many children wastes away.` → `while she who had many sons wastes away.` to match Hebrew `וְרַבַּת בָּנִים` (`H1121`, *sons*), align with `OAV`/`ODV`, and eliminate a subtle modern-translation echo.
4. **`2:8` (`exegetical_note` — `4QSamᵃ` Text-Critical Precision):** Corrected ambiguous phrasing (`“partially echoed in 4QSamᵃ!”`) to state accurately that `4QSamᵃ` (`4Q51`) **retains** cola 5–6 (*“For the pillars of the earth…”*) and inserts the vow/years-of-the-righteous couplet inside `v. 9` (whereas Swete `B` replaces `2:8c` with that couplet).
5. **`2:9` (`exegetical_note` — `4QSamᵃ` Text-Critical Precision):** Documented that `4QSamᵃ` (`4Q51`) retains cola 1–2 and inserts the vow/years-of-the-righteous couplet (cf. Swete `B` at `v. 8`) before colon 3.
6. **`2:10` (`exegetical_note` — `4QSamᵃ` Text-Critical Precision):** Tightened overbroad `“(supported substantially by 4QSamᵃ)”` → `“(partial traces of which appear in fragmentary 4QSamᵃ)”` to reflect the fragmentary state of `4Q51` (*DJD XVII*) accurately.
7. **`2:26` (`OLV` — Clean-Room Originality & Lexical Fidelity):** Revised `Now the boy Samuel continued to grow both in stature and in favor with Yahweh and also with the people.` → `Meanwhile, the boy Samuel grew steadily in stature and goodness, both with Yahweh and with the people.` (avoids `ESV`-like cadence and reflects `גָּדֵל וָטוֹב` precisely).
8. **`2:29` (`exegetical_note` — Glossary Transparency):** Added brief lexical note anchoring `מֵרֵאשִׁית` (`רֵאשִׁית`, `H7225`, locked `beginning [first-part]`) in its sacrificial sense *“from the choicest / first-part.”*

### `ch_03.json` (`2` edits)
9. **`3:2` (`ODV` — Lexical Fidelity):** Revised `his eyesight had grown so dim that he could scarcely see.` → `his eyesight had begun to grow so dim that he could not see.` to preserve both `הֵחֵלּוּ` (*had begun*) and the explicit negative `לֹא יוּכַל לִרְאוֹת` (*could not see*).
10. **`3:18` (`OLV` — Lexical Fidelity):** Revised `let him do what seems good to him.` → `let him do what is good in his eyes.` to match Hebrew `הַטּוֹב בְּעֵינָו` (`H2896` + `H5869`) directly.

### `ch_04.json` (`3` edits)
11. **`4:3` (`exegetical_note` — Swete LXX Completeness):** Added verified note on Swete `B`’s 2mp pronoun slip `σώσει ὑμᾶς` (*“save you”*) for MT `וְיֹשִׁעֵנוּ` (*“save us”*).
12. **`4:12` (`OLV` — Glossary Distinction `H127` vs. `H6083`):** Changed `dust on his head` → `soil on his head` to preserve the glossary distinction between `אֲדָמָה` (`H127`, *ground / soil*) and `עָפָר` (`H6083`, *dust*, as in `2:8`).
13. **`4:17` (`exegetical_note` — Swete LXX Completeness):** Added verified note that Swete `B` also omits the names `Hophni and Phinehas` (`καὶ ἀμφότεροι οἱ υἱοί σου τεθνήκασιν`).

---

## 3. Source-Verified OSHB Data Traps Audited (Zero Leakage into Main Tiers)

Every single OSHB morphological/lexical anomaly cited in `exegetical_note` across `1SA 1–4` was programmatically checked against `data/ot/1SA/ch_01..04.json` and confirmed accurate:
- `1:8` `יֵרַע` (`H3415`, gloss `'quiver'`) — overridden as *grieved* (`רָעַע`).
- `2:10` `יֵחַתּוּ` (`H5181`, gloss `'go down; descend'`) — overridden as *shattered* (`חָתַת`).
- `2:29` `לְהַבְרִיאֲכֶם` (`H1254` `בָּרָא` II, `'to make yourself fat'`) — accurately distinguished from `בָּרָא` I (*create*).
- `2:32` `צַר` (`H6862`, gloss `'pebble; flint'`) — overridden as *distress / rival*.
- `3:2` `הֵחֵלּוּ` & `3:12` `הָחֵל` (`H2490`, gloss `'pollute; defile; profane'`) — overridden as *began / beginning*.
- `3:15` `הַמַּרְאָה` (`H4759`, gloss `'mirror'`) — overridden as *the vision*.
- `3:18` `מִמֶּנּוּ` (`H4480`, morph `HR/Sp1cp`) — properly translated 3ms *from him*; `בְּעֵינָו` defective dual (`H5869`, gloss `'spring; partridge-spring'`) — overridden as *in his eyes*.
- `4:8` `בַּמִּדְבָּר` (`H4057`, gloss `'mouth'`) — overridden as *in the wilderness*.
- `4:15` `קָמָה` (`H6965`, gloss `'Leb Qamay'`) — overridden as *were set/fixed*.
- `4:19` `צִרֶיהָ` (`H6735`, gloss `'envoy; messenger'`) — overridden as *her labor pains*.

All Swete LXX (`B`) Greek citations across all `107` verses were checked verbatim against `data/ot/1SA/ch_01..04.json`. (In `3:9`, `Κύριε` is correctly cited as *omitted* by Swete `B`.)

---

## 4. Final Sign-Off

`1SA 1–4` is verified clean, faithful, original, and ready for Pass 2B (Poetic Cadence & Clean-Room Audit) / Pass 3 final stamp (`auditor_model` left `""` per instructions).
