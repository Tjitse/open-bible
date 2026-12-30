# Wave N2 Pass 3 — Two-Stage Blind Back-Translation Audit: Numbers 21–24 (`NUM 21–24`)

- **Scope:** `translations/ot/NUM/ch_21.json`–`ch_24.json` (4 chapters, **131 verses**, **1,819 WLC/OSHB tokens**, **36 poetic verses**, **95 prose verses**)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_13_24.md` (§§2–6), prior reports `OT_NUM_21_24_fidelity_audit.md` (Pass 2A) & `OT_NUM_21_24_literary_audit.md` (Pass 2B)
- **Final `auditor_model` Stamp (ALL 4 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Total Surgical Edits Applied:** **7 replacements** across **7 verses** in 3 files (`ch_21.json`: **2** [`2 ODV`]; `ch_22.json`: **0**; `ch_23.json`: **3** [`1 OLV`, `2 ODV`]; `ch_24.json`: **2** [`2 ODV`]; `0 OAV`, `0 exegetical_note`)
- **Automated Gate Status:** `export_bible.audit_ot_chapter('NUM', ch, src, tr)` → **`0 errors, 0 warnings`** (`([], [])`) across all 4 chapters (`ch 21–24`)

---

## 1. Two-Stage Blind Protocol Record

### Stage 1 (Blind Lock — Prior to Reading Hebrew, `OAV`, `exegetical_note`, or Brief)
- Extracted strictly `OLV` (`literary`) and `ODV` (`dynamic`) English texts for all 131 verses (`21`: 35v / 8 poetic; `22`: 41v / 0 poetic; `23`: 30v / 11 poetic; `24`: 25v / 17 poetic).
- Locked implied Hebrew reconstructions, voice/aspect/number/agency diagnostics, poetic parallelism, and blind flags in scratch artifact `stage1_blind_lock_num_21_24.md` **before** opening `data/ot/NUM/`, `OAV`, `exegetical_note`, `brief_13_24.md`, `glossary_pentateuch.json`, or prior audits.
- Key blind flags captured purely from English included: `21:2` sg→pl & explicitation, `21:4` `Sea of Reeds` vs. `Red Sea`, `21:5` `no real food`, `21:6` `venomous`, `21:8` `replica of`, `21:18` `their scepters` vs. `the commander’s staff`, `21:22` sg→pl, `21:29` pronoun explicitation, `21:30` dotted *resh* crux, `22:22, 32` lowercase `adversary`, `22:29` 2fs donkey dialogue, `23:9` passive vs. reflexive + `just another nation`, `23:19` `No mere man`, `23:21` active God subject vs. impersonal existential, `23:22` vs. `24:8` plural vs. singular object, `23:23` `in due time` vs. `now`, `24:3–4/15–16` `eye` sg vs. `eyes` pl, `24:7` `Agag`, `24:9` Genesis harmonization, `24:17` Star/Scepter, `24:18` `marches on`, `24:19` `rule`, `24:21–22` `Kain` vs. `you Kenites` (3ms→2mp shift), `24:24` `ships`/`Kittim`/`subdue`.

### Stage 2 (Adversarial Comparison vs. WLC Hebrew, `OAV`, Swete LXX, SP, DSS & Glossary)
- Verified every Stage 1 blind flag directly against WLC/OSHB Hebrew tokens, Swete LXX (`lxx_text`), SP, verified DJD Qumran scroll bounds, `GEN 12:3 / 27:29 / 49:9`, `EXO 13:18 / 15:4`, `NUM 14:25 / 20:14`, and `glossary_pentateuch.json`.
- Confirmed `Sea of Reeds` (`OLV`) vs. `Red Sea` (`ODV`) at `21:4` matches `EXO 13:18`, `EXO 15:4`, and `NUM 14:25` consistently (no edit).
- Confirmed `21:2` (`to us` / `devote them to you`), `21:6` (`venomous`), `21:8` (`replica of`), `21:22` (`allow us`), `21:29` (`Your god`), `21:30` (`stretching`), `23:23` (`now` for `כָּעֵת`), `24:3, 15` (`eyes` pl in `ODV` / sg `eye` in `OAV`/`OLV`), and `24:24` (`subdue` / `that invader`) are sound dynamic choices grounded in the text and notes (no edit).
- Isolated **7 genuine meaning-drift / number / agency / unattested-qualifier defects** and repaired them surgically without altering a single poetic line count.

---

## 2. Itemized Surgical Edits Applied (7 Replacements / 7 Verses)

| # | Ref | Tier | Before | After | Blind Catch & WLC Philological Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | **`NUM 21:5`** | `ODV` | `There is no real food and no water, and we are sick of this miserable food!` | `There is no food and no water, and we are sick of this miserable food!` | Removes unattested `real`, restoring MT’s sharp self-contradictory irony (`אֵין לֶחֶם ... בַּלֶּחֶם הַקְּלֹקֵל`). |
| 2 | **`NUM 21:18`** | `ODV` | `with their scepters and with their staffs.”` | `with the scepter and with their staffs.”` | Restores **singular, unsuffixed `בִּמְחֹקֵק`** (*with the scepter / commander’s staff*, echoing `GEN 49:10` & `CD VI, 3–10`) in contrast to plural suffixed `בְּמִשְׁעֲנֹתָם` (*their staffs*). Preserves exact **4 poetic lines**. |
| 3 | **`NUM 23:9`** | `ODV` | `not counting themselves as just another nation.` | `not counting themselves among the nations.` | Removes unattested cliché `just another` so Hithpael `וּבַגּוֹיִם לֹא יִתְחַשָּׁב` stays tightly anchored to covenantal separation among the nations. Preserves exact **4 poetic lines**. |
| 4 | **`NUM 23:19`** | `OLV` | `No mere man is God, to utter falsehood,` | `No man is God, to utter falsehood,` | Removes unattested qualifier `mere` (`לֹא אִישׁ אֵל` is an absolute ontological negation, not a degree comparison of superiority). Preserves exact **4 poetic lines**. |
| 5 | **`NUM 23:21`** | `ODV` | `No disaster is in sight for Jacob,\nand no calamity looms over Israel;` | `He sees no disaster in Jacob,\nand observes no calamity in Israel;` | **Highest-impact Pass 3 catch:** restores God as the **active 3ms subject** of both **`הִבִּיט`** (*look intently on*) and **`רָאָה`** (*see*), plus both **`בְּ`** prepositions (*in Jacob / in Israel*), eliminating impersonal existential drift (which mirrored LXX passives `οὐκ ἔσται ... οὐδὲ ὀφθήσεται`). Preserves exact **4 poetic lines**. |
| 6 | **`NUM 24:18`** | `ODV` | `while Israel marches on in triumph.` | `while Israel acts with mighty strength.` | Restores **`עֹשֶׂה חָיִל`** (*acts valiantly / performs mighty deeds*, `חַיִל` = strength/valor, not *marches on*). Preserves exact **3 poetic lines**. |
| 7 | **`NUM 24:22`** | `ODV` | `yet even so, you Kenites will be laid waste;` | `yet even so, the Kenites will be laid waste;` | Restores the **3rd-person declaration** **`יִהְיֶה ... קָיִן`** in colon 1 before colon 2 pivots to **2nd-person `תִּשְׁבֶּךָּ`** (*carries you off*), while avoiding Gen 4 *Cain* confusion in `ODV`. Preserves exact **2 poetic lines**. |

---

## 3. Comprehensive Verification Matrix (Post-Edit)

| Check | `NUM 21` | `NUM 22` | `NUM 23` | `NUM 24` | Target / Gate | Status |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| Verses (src / tr) | 35 / 35 | 41 / 41 | 30 / 30 | 25 / 25 | 131 exact 1:1 | PASS |
| **`H3068` (`יהוה`) exact map** | **9 / 9 / 9 / 9** | **16 / 16 / 16 / 16** | **8 / 8 / 8 / 8** | **5 / 5 / 5 / 5** | **`38 / 38`** (`OAV=YHWH`, `OLV/ODV=Yahweh`) | PASS |
| All-caps `LORD` / `Satan` / `unicorn` | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | Zero across all tiers | PASS |
| **Poetry parity (`OAV=OLV=ODV`)** | **8 vv** (`14–15, 17–18, 27–30`) | **0 vv** | **11 vv** (`7–10, 18–24`) | **17 vv** (`3–9, 15–24`) | Exact **36 vv** matching `brief_13_24.md` §2.4 | PASS |
| Prose newlines (`95` vv) | 0 | 0 | 0 | 0 | Zero `\n` | PASS |
| **Ketiv / Qere (`exegetical_note`)** | `21:32` (**True**) | — | `23:13` (**True**) | — | Both explicitly documented & Qere followed | PASS |
| Straight ASCII quotes (`'`/`"`) | 0 | 0 | 0 | 0 | Zero in tiers & notes | PASS |
| Curly double quotes (`“ ”`) | `10 / 10` all tiers | `20 / 20` all tiers | `16 / 16` all tiers | `7 / 7` all tiers | 100% balanced | PASS |
| Single brackets `[...]` in `OLV`/`ODV` | 0 | 0 | 0 | 0 | Zero | PASS |
| Stray markdown `*` / `_` & doubled words | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | Zero in tiers & notes | PASS |
| `ODV` `\bshall\b` / contractions | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | Zero | PASS |
| `H3605` (`כֹּל`) parity in `OAV` | 0 misses | 0 misses | 0 misses | 0 misses | 100% | PASS |
| Ratio `OAV` (`0.85–4.2`) | `1.20–2.80` (avg `1.98x`) | `1.40–2.67` (avg `1.83x`) | `1.42–3.00` (avg `2.02x`) | `1.46–3.15` (avg `2.12x`) | Strictly in bounds | PASS |
| Ratio `OLV` (`0.85–4.2`) | `1.14–3.25` (avg `1.79x`) | `1.20–2.23` (avg `1.60x`) | `1.00–2.67` (avg `1.76x`) | `1.23–2.90` (avg `1.88x`) | Strictly in bounds | PASS |
| Ratio `ODV` (`0.85–4.2`) | `1.29–2.90` (avg `1.90x`) | `1.30–2.56` (avg `1.76x`) | `1.19–3.00` (avg `1.88x`) | `1.08–3.20` (avg `2.06x`) | Strictly in bounds | PASS |
| **`auditor_model` stamped** | Stamped exact | Stamped exact | Stamped exact | Stamped exact | Pass 3 stamp locked | PASS |
| **`export_bible.audit_ot_chapter`** | **`([], [])`** | **`([], [])`** | **`([], [])`** | **`([], [])`** | **`0 errors, 0 warnings`** | PASS |

---

## 4. Hard-Lock & Key Crux Spot-Check (`NUM 21–24`)

- **`21:4–9` (Bronze Serpent):** `fiery serpents` (`שָׂרָף`, 0 `seraphim`), `נְחַשׁ נְחֹשֶׁת` paronomasia & `John 3:14` verified; `21:5` `real` removed in `ODV`.
- **`21:14–15, 17–18, 27–30` (Archaic Songs):** Exact line splits (`3+3`, `3+4`, `3+4+4+3`); `Waheb in Suphah`, `עֱנוּ־לָהּ` (*sing/answer*), `21:18` `the scepter` fixed in `ODV`, `21:30` dotted *resh* `אֲשֶׁרׄ` + SP `אש` + LXX `πῦρ` verified.
- **`21:32` & `23:13` (Ketiv/Qere):** Both *Qere* readings followed across tiers and thoroughly noted.
- **`22:22, 32` (`שָׂטָן`):** Lowercase `adversary` across all 3 tiers (`0` `Satan`); `22:29` genuine 2fs (`הִתְעַלַּלְתְּ` / `הֲרַגְתִּיךְ`) verified.
- **`23:19–24` (Second Oracle):** `23:19` `mere` removed in `OLV`; `23:21` active God subject restored in `ODV`; `23:22` `wild ox` (0 `unicorn`) verified; `23:23` `What has God accomplished!` / `Look at what God has done!` verified.
- **`24:3–9` (Third Oracle):** `24:7` MT `Agag` locked with `4Q27` physical lacuna strictly disclosed; `24:8` `wild ox` & `OAV` bracket note intact; `24:9` harmonized verbatim with `GEN 49:9` / `12:3` / `27:29`.
- **`24:15–24` (Oracles #4–7):** `24:17` `star`/`scepter` & `4Q175` `וקרקר` vs. SP/`Jer 48:45` `קדקד` verified; `24:18` `acts with mighty strength` restored in `ODV`; `24:19` `have dominion` / `rule` locked; `24:22` 3rd-person `the Kenites` restored in `ODV`; `24:24` `ships` / `Kittim` / `Asshur` / `Eber` verified.

---

## 5. Scope & Non-Interference Confirmation
- **Modified:** `translations/ot/NUM/ch_21.json`–`ch_24.json` (7 surgical edits + `auditor_model` stamp on all 4 files) and this report `exports/audit/BACKTRANS_NUM_21_24.md`.
- **Untouched:** `data/ot/`, `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`, `data/ot/glossary_pentateuch.json`.
