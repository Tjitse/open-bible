# Pass 3 Two-Stage Blind Back-Translation Audit — Job (`JOB`) Chapters 15–18

**Status:** **CERTIFIED PASS**  
**Scope:** `JOB 15–18` (`4` chapters, `94` verses, `688` WLC/OSHB tokens; `3` prose / `91` poetic)  
**Auditor Stamp (`auditor_model` on `ch_15..18.json`):**  
`"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 — Blind Back-Translation Protocol

Read **only** English `analytical`, `literary`, `dynamic`, and `pericope` titles across `translations/ot/JOB/ch_15..18.json` prior to inspecting `data/ot/JOB/ch_15..18.json`, `brief_JOB.md`, `glossary_wisdom.json`, `Swete` CSVs, or `exegetical_note` text. Flagged candidate referent slips, number shifts, ambiguous pronouns, etymological conflations, tautologies, and bracket issues for Stage 2 source adjudication.

---

## 2. Stage 2 — Source-Verified Surgical Edits Applied (`6` Tier Edits across `2` Chapters)

| Ref | Tier | Issue Flagged (Stage 1 → WLC Check) | Before | After |
|---|---|---|---|---|
| **`15:20`** | `OAV` | Adjacent bracket cleanup (`[through] [the]`) | `and [through] [the] number of years stored-up for the ruthless-tyrant.` | `and [through the] number of years stored-up for the ruthless-tyrant.` |
| **`15:20`** | `ODV` | Plural→singular snap before `15:21` (`their days` → `his ears ... strikes him`); MT is sg. `רָשָׁע ... הוּא ... לֶעָרִיץ` | `The wicked spend all their days writhing in torment,` | `A wicked person spends all his days writhing in torment,` |
| **`15:30`** | `OAV` | Ambiguous `his mouth` following `his young-shoot` (could misread as the wicked person’s mouth; MT echoes God’s breath in `4:9`) | `and he will depart [vanish] by [the] breath [wind] of his mouth.` | `and he will depart [vanish] by [the] breath [wind] of his [God’s] mouth.` |
| **`18:2`** | `OLV` | Conflated both competing etymologies of hapax `קִנְצֵי` (*hunt* + *end*); aligned cleanly with Aramaized `קֵץ` (*end/limit*, cf. `16:3`, Swete `οὐ παύσῃ`) while note preserves *qanaṣa* | `How long will you hunt for an end to words?` | `How long until you set a limit on words?` |
| **`18:2`** | `ODV` | Tautological phrasing (`end to these endless words`) | `How long until you finally put an end to these endless words?` | `How long until you finally put an end to all this talking?` |
| **`18:5`** | `ODV` | Plural→singular snap before `18:6` (`their fire` → `his tent ... above him`); MT has 3ms `אִשּׁוֹ` (*his fire*) | `and the flame of their fire will stop shining.` | `and the flame of his fire will stop shining.` |

### Reviewed & Cleared (No Edit Needed)
- **`15:18` OAV:** Comma in `and have not hidden, from their fathers—` deliberately prevents misreading `from their fathers` as the object of `hidden`.
- **`15:24` OAV:** `it overpowers him` faithfully mirrors sg. fem. `תִּתְקְפֵהוּ` agreeing with `מְצוּקָה`.
- **`15:29` OAV:** `their possessions` faithfully reflects MT `מִנְלָם` (`3mp` suffix); `OLV`/`ODV` normalize smoothly to `his`.
- **`15:32` OAV:** `it will be-paid-in-full` faithfully mirrors sg. fem. `תִּמָּלֵא` resuming `תְמוּרָתוֹ` (`15:31`).
- **`16:7–8`:** All three tiers faithfully preserve the abrupt `3ms → 2ms` pivot (`הֶלְאָנִי → הֲשִׁמּוֹתָ → וַתִּקְמְטֵנִי`).
- **`16:12` OLV:** `he rattled me apart` captures Pilpel `וַיְפַרְפְּרֵנִי` vividly without repeating `shattered` from line 2.
- **`16:20` & `17:10`:** Notes accurately adjudicate `מְלִיצַי רֵעָי` (*scorners* vs. *intercessor*) and MT `כֻּלָּם` vs. harmonized `כֻּלְּכֶם`.
- **`17:15` ODV:** `this hope you keep promising me` is warranted by `17:12` (`“Dawn is almost here!”`).

---

## 3. Hard-Lock & Quantitative Verification Matrix

| Gate | Required | Verified Result |
|---|---|---|
| Chapters / Verses / Tokens | `4` ch / `94` vv / `688` tok | **`4` ch / `94` vv / `688` tok** |
| Prose (`0` `\n`, ratio `>= 0.85`) | `3` vv (`15:1, 16:1, 18:1`) | **`3` vv, `0` `\n`, PASS** |
| Poetry (exact 3-tier `\n` parity) | `91` vv | **`91` vv, PASS** |
| `H3068` / `H3069` / `H3050` / `LORD` | `0` / `0` / `0` / `0` | **`0` / `0` / `0` / `0`** |
| `H410` / `H433` / `H7706` | `6` / `3` / `1` | **`6` / `3` / `1`** |
| `H7585` (`17:13, 17:16` `Sheol` all 3 tiers) | `2` / `2` | **`2` / `2` (`sheol_ok: 2`)** |
| K/Q notes (`15:15, 15:22, 15:31, 16:16`) | `4` / `4` | **`4` / `4` (`kq_ok: 4, kq_pairs: 4`)** |
| `16:18` `2fs` | `תְּכַסִּי` (`HVpj2fs`) | **Verified (addressing fem. `אֶרֶץ`)** |
| `15:10` `כַּבִּיר` | `H3524` preserved | **Verified (`great [older] ... [in] days`)** |
| `15:28` `OAV` lock | `[in] houses no one inhabits` | **Verified** |
| `17:16` `OAV` lock | `if [when] together upon [the] dust` | **Verified** |
| Swete `LXX-B` `16:4–22` shift | `MT 16:4 = Swete 16:4–5; 16:5–22 = 16:6–23` | **Verified directly against Swete CSVs (`Job.16:1–23`)** |
| Qumran DSS extant bounds | `4Q99` (`15:8–9`); none `ch 16, 18`; `11Q10` starts `17:14` | **Verified against `brief_JOB.md` §6** |
| Typography & hygiene | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language | **PASS** |
| `auditor_model` stamp | Exact string on `ch_15..18.json` | **`auditor_ok: 4`** |

---

## 4. Final Automated Validator Output

- `export_bible.audit_ot_chapter("JOB", 15..18, src, tr)` → **`([], [])`** for all `4` chapters.
- `verify_wisdom.verify_range("JOB", range(15, 19))` →  
  `{'book': 'JOB', 'chapters': 4, 'verses': 94, 'issues': [], 'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 91, 'sheol_ok': 2, 'kq_ok': 4, 'kq_total': 4, 'kq_pairs': 4, 'auditor_ok': 4}`
