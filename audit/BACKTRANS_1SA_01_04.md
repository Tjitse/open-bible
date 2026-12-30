# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Audit — 1 Samuel 1–4 (`1SA 1–4`)

> **Governance:** `CHARTER.md` v2.0  
> **Scope:** `translations/ot/1SA/ch_01.json` – `ch_04.json` (`4` chapters, `107` verses, `1,645` WLC/OSHB tokens)  
> **Stage 1 Blind Scratch File:** `<local-path>`  
> **Final `auditor_model` Stamp (all 4 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
> **Status:** **SIGNED OFF — `0` errors, `0` warnings across all 4 chapters**

---

## 1. Two-Stage Blind Protocol Summary

1. **Stage 1 (Strict Blind Back-Translation):** Extracted ONLY `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all `107` verses of `1SA 1–4` — zero access to WLC Hebrew, `analytical` (`OAV`), `exegetical_note`, `brief_1SA.md`, `glossary_historical.json`, or prior audit reports. Reconstructed clause structure, subjects/objects, tense/aspect, poetic lineation, and `OLV`↔`ODV` parity, raising **`43` blind flags** saved verbatim to the Stage 1 scratch file.
2. **Stage 2 (Source Reconciliation & Surgical Fixes):** Reconciled all `43` blind flags against `data/ot/1SA/ch_01..04.json`, full `translations/ot/1SA/ch_01..04.json`, `brief_1SA.md`, `OT_1SA_01_04_fidelity_audit.md`, and `OT_1SA_01_04_literary_audit.md`. **`30` flags** proved to be faithful reflections of MT Hebrew idioms/syntax or intentional tier contrasts (retained unchanged); **`13` flags** revealed genuine verb drift, physical absurdity, pleonasm, weakened agency, missing rhetorical question, or tense inconsistency and received surgical fixes.

---

## 2. Quantitative Verification Gate Summary

| Chapter | Verses | Pass 3 Surgical Edits (`OLV` / `ODV`) | `H3068` (Src / OAV / OLV / ODV) | `LORD` | Poetry (`vv` / `lines`) | K/Q (`vv` / `pairs`) | `audit_ot_chapter` | Curly Quote Imbalances |
|---:|---:|---:|---|---:|---:|---:|---|---|
| `ch_01` | `28` | `4` (`3` / `1`) | `23 / 23 / 23 / 23` | `0` | `0 / 0` | `0 / 0` | **`0` err, `0` warn** | `0` (`[]` all fields) |
| `ch_02` | `36` | `6` (`3` / `3`) | `25 / 25 / 25 / 25` | `0` | **`10 / 36`** (`2:1–10`) | `4 / 5` (`2:3, 9, 10[2×], 16`) | **`0` err, `0` warn** | `0` (`[]` all fields) |
| `ch_03` | `21` | `1` (`1` / `0`) | `19 / 19 / 19 / 19` | `0` | `0 / 0` | `1 / 1` (`3:2`) | **`0` err, `0` warn** | `0` (`[]` all fields) |
| `ch_04` | `22` | `2` (`1` / `1`) | `5 / 5 / 5 / 5` | `0` | `0 / 0` | `1 / 1` (`4:13`) | **`0` err, `0` warn** | `0` (`[]` all fields) |
| **Total** | **`107`** | **`13` (`8` / `5`)** | **`72 / 72 / 72 / 72`** | **`0`** | **`10 / 36`** | **`6 / 7`** | **`0` err, `0` warn** | **`0` across all 4 files** |

### Hard-Lock & Hygiene Confirmation
- **Per-verse `H3068` exact parity:** Verified **`72/72/72/72`** (`0` per-verse mismatches, `0` all-caps `LORD`).
- **`יְהוָה צְבָאוֹת` (`1:3, 11; 4:4`):** Strictly `YHWH of Hosts` (`OAV`) / `Yahweh of Hosts` (`OLV`/`ODV`).
- **`2:1–10` Hannah’s Song:** All `10` vv `is_poetry: true`; exact **`OAV = OLV = ODV = [5, 3, 4, 2, 4, 2, 2, 6, 3, 5] = 36`** lines; all other `97` vv `is_poetry: false` with **`0`** `\n`.
- **`2:6` `Sheol` Hard Lock:** Strictly **`Sheol`** across `OAV`, `OLV`, and `ODV` (`0` `hell`/`grave`).
- **`מָשִׁיחַ` (`2:10, 35`):** Strictly `anointed-one` (`OAV`) / `anointed one` (`OLV`/`ODV`).
- **`4:8` Foreign Deities:** Lowercase plural `gods` across all 3 tiers (`0` `Gods`).
- ***Ketiv/Qere* (`6` vv / `7` pairs):** All `6` vv (`2:3, 2:9, 2:10 [2×], 2:16, 3:2, 4:13`) follow *Qere* in main tiers and explicitly document `Ketiv`/`Qere` in `exegetical_note`.
- **Script & Formatting Hygiene:** Pure Greek `Καὶ κατέλιπεν` at `2:11` (`0` Cyrillic chars across all 4 files); **`0`** straight ASCII quotes; **`0`** curly quote imbalances; **`0`** single `[...]` in `OLV`/`ODV`; **`0`** stray `*`/`_` in `exegetical_note`; **`0`** `shall` or contractions in `ODV`.
- **`auditor_model` Stamp:** Confirmed identical across `ch_01.json` through `ch_04.json`.

---

## 3. Itemized Pass 3 Surgical Edits (`13` Edits)

| # | Ref | Tier | Before | After | Blind Flag / Hebrew Justification |
|---:|---|---|---|---|---|
| 1 | `1:2` | `ODV` | `Peninnah raised children` | `Peninnah had children` | Existential `וַיְהִי לִפְנִנָּה יְלָדִים` (*to Peninnah were children*) denotes having/bearing, not *raising* (which could imply rearing/adoption). |
| 2 | `1:13` | `OLV` | `though her lips trembled, no sound escaped her voice.` | `though her lips moved, her voice made no sound.` | Fixes pleonasm (*sound escaped her voice*) and aligns `נָעוֹת` (*moving*, not *trembling*) with Hebrew. |
| 3 | `1:22` | `OLV` | `stand before Yahweh’s face` | `appear before Yahweh’s face` | Fixes verb mismatch: `וְנִרְאָה` is Niphal of `רָאָה` (*appear/be seen*), not `עָמַד` (*stand*). |
| 4 | `1:24` | `OLV` | `carrying three bulls` | `along with three bulls` | Fixes physical absurdity flagged blindly; associative `בְּפָרִים שְׁלֹשָׁה` means *with three bulls*, not physically carrying them. |
| 5 | `2:5` | `ODV` | `work for a crust of bread` | `work for their bread` | Trims unattested *crust of* addition to match Hebrew `בַּלֶּחֶם` (*for bread*); exact 4-line count preserved. |
| 6 | `2:6` | `ODV` | `Yahweh has power over death and life;` | `Yahweh brings death and gives life;` | Restores active causative participles `מֵמִית וּמְחַיֶּה` (parallel to line 2) instead of static *has power over*; exact 2-line count & `Sheol` lock preserved. |
| 7 | `2:10` | `OLV` | `Yahweh’s adversaries will shatter;` | `Yahweh’s adversaries are shattered;` | Fixes active/future mismatch: `יֵחַתּוּ` is Niphal passive (*are shattered*), now unified in gnomic present across lines 1–5; exact 5-line count preserved. |
| 8 | `2:24` | `OLV` | `This rumor I hear circulating` | `This report I hear circulating` | Aligns `הַשְּׁמֻעָה` (*report* — confirmed true!) with `OAV`/`ODV` instead of *rumor* (which implies unverified gossip). |
| 9 | `2:28` | `OLV` | `Out of every tribe in Israel I chose him as my priest—to step up to my altar, to send up incense smoke, and to carry the ephod in my presence.` | `Out of every tribe in Israel, did I not choose him as my priest—to step up to my altar, to send up incense smoke, and to carry the ephod in my presence?` | Restores rhetorical question force of Qal inf. abs. `וּבָחֹר` continuing `2:27`, matching `OAV` and `ODV`. |
| 10 | `2:36` | `ODV` | `come begging before him` | `come bowing low before him` | Restores physical posture `לְהִשְׁתַּחֲוֺת לוֹ` (*to bow down*) and eliminates *begging… pleading* redundancy. |
| 11 | `3:6` | `OLV` | `Samuel got up, hurried to Eli,` | `Samuel got up, went to Eli,` | Aligns `וַיֵּלֶךְ` (*went*) with narrative deceleration between `3:5` (`וַיָּרָץ`, *ran*) and `3:8` (`וַיֵּלֶךְ`, *went*). |
| 12 | `4:3` | `ODV` | `Why did Yahweh let the Philistines defeat us today?` | `Why did Yahweh strike us down today in battle with the Philistines?` | Fixes theological agency softening: elders directly attribute defeat to Yahweh (`לָמָּה נְגָפָנוּ יְהוָה`, *Why has Yahweh struck us down?*). |
| 13 | `4:19` | `OLV` | `she crouched down and gave birth, overtaken by sudden labor pains.` | `she crouched down and gave birth, for sudden labor pains overtook her.` | Clarifies causal subordination of Hebrew `כִּי־נֶהֶפְכוּ עָלֶיהָ צִרֶיהָ` (*for her labor pains turned upon her*). |

---

## 4. Notable Blind Flags Verified Clean Against MT (No Edit Required)

- **`1:23` (`his word`) / `1:24` (`three bulls`) / `1:28` (`he bowed`)**: Faithful MT preservation with `4QSamᵃ`/Swete `B` variants transparently annotated.
- **`2:5` (`cease from toil` vs `know hunger no longer`)**: Legitimately captures the two recognized exegetical senses of terse `חָדֵלּוּ` (documented in `exegetical_note`).
- **`2:20` (`they… his home`)**: Exact reflection of MT 3cp + 3ms suffix (`וְהָלְכוּ לִמְקֹמוֹ`).
- **`2:23` (`all these people`)**: Exact reflection of MT demonstrative `כָּל־הָעָם אֵלֶּה`.
- **`3:2` (em-dash continuity)**: Preserves the suspended Hebrew temporal clause leading into `3:3`; *Qere* `וְעֵינָיו` followed.
- **`3:13` (`curse upon themselves`)**: Preserves MT *Tiqqun Soferim* `לָהֶם` with Swete `B` `θεὸν` clearly annotated.
- **`4:7–8` (`a god` → `these majestic gods`)**: Faithfully mirrors MT singular `בָּא אֱלֹהִים` (`4:7`) shifting to plural `הָאֱלֹהִים הָאַדִּירִים הָאֵלֶּה` (`4:8`).
- **`4:14, 17` (`messenger` / `bearer of news`)**: Mirrors MT shift from `הָאִישׁ` (`4:13–14, 16`) to ironic `הַמְבַשֵּׂר` (`4:17`).

---

## 5. Final Pass 3 Sign-Off

**1 Samuel 1–4 (`ch_01.json`–`ch_04.json`, `107` verses, `1,645` WLC tokens)** has completed all 5 passes (Pass 0, Pass 1, Pass 2A Fidelity, Pass 2B Literary/Clean-Room, Pass 3 Two-Stage Blind Back-Translation), carries the exact `auditor_model` stamp across all 4 files, and passes `export_bible.audit_ot_chapter` with **`0` errors, `0` warnings**.
