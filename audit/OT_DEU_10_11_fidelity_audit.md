# Pass 2A — Fidelity, Source-Text & Glossary Audit: Deuteronomy 10–11 (`DEU 10–11`)

> **Scope:** `open-bible/translations/ot/DEU/ch_10.json`, `ch_11.json` (2 chapters, 54 verses, 832 WLC/OSHB tokens)
> **Base Text:** Masoretic Text (Westminster Leningrad Codex / `openscriptures/morphhb`, CC BY 4.0)
> **Secondary Witnesses:** Swete Septuagint (`LXX`, 1909–1930, Codex Vaticanus `B` base), Samaritan Pentateuch (`SP`), verified Qumran DSS bounds (`brief_01_11.md` §7.1)
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance) · `glossary_pentateuch.json` (**146 locked entries — UNMODIFIED**)
> **Audit Verdict:** **PASS — `0 errors, 0 warnings`** on both chapters after **7 surgical edits** (`1` in `DEU 10`, `6` in `DEU 11`). `auditor_model` left strictly `""` (stamped ONLY at Pass 3).

---

## 1. Quantitative Gate Verification Summary

| Metric / Gate | `DEU 10` | `DEU 11` | Combined (`DEU 10–11`) | Status |
| :--- | :---: | :---: | :---: | :---: |
| Verses (MT / Translation / Swete LXX) | 22 / 22 / 22 | 32 / 32 / 32 | **54 / 54 / 54** | ✅ PASS |
| WLC Tokens | 324 | 508 | **832** | ✅ PASS |
| `H3068` (`יְהוָה`) | 21 | 18 | **39** | ✅ PASS |
| `H3069` (`יְהוִה`) | 0 | 0 | **0** | ✅ PASS |
| `OAV` `YHWH` / `OLV` `Yahweh` / `ODV` `Yahweh` | 21 / 21 / 21 | 18 / 18 / 18 | **39 / 39 / 39** | ✅ PASS |
| All-caps `LORD` in `OAV`/`OLV`/`ODV` | 0 | 0 | **0** | ✅ PASS |
| `H136` (`אֲדֹנָי`) / `H113` (`אָדוֹן`) | 1 / 1 (`10:17#7–8`) | 0 / 0 | **1 / 1** | ✅ PASS |
| `H430` (`אֱלֹהִים`) | 11 (10 `God` + 1 `gods` at `10:17#6`) | 13 (11 `God` + 2 `gods` at `11:16#8, 28#19`) | **24** (21 `God` + 3 `gods`) | ✅ PASS |
| `H410` (`אֵל`) | 1 (`10:17#9`) | 0 | **1** | ✅ PASS |
| `is_poetry: true` / `\n` line breaks | 0 / 0 | 0 / 0 | **0 / 0** | ✅ PASS |
| Masoretic *Ketiv/Qere* pairs | 0 | 0 | **0** | ✅ PASS |
| Single brackets `[...]` in `OLV`/`ODV` | 0 | 0 | **0** | ✅ PASS |
| Straight ASCII quotes (`'`/`"`) | 0 | 0 | **0** | ✅ PASS |
| Stray markdown (`*`, `_`, `` ` ``) | 0 | 0 | **0** | ✅ PASS |
| `ODV` `\bshall\b` / contractions | 0 / 0 | 0 / 0 | **0 / 0** | ✅ PASS |
| Tier curly quote balance (`“...”` / `‘...’`) | 2/2 (`OAV/OLV/ODV`) | 0/0 (`OAV/OLV/ODV`) | **100% balanced** | ✅ PASS |
| Note curly quote balance (all 54 vv) | 22/22 balanced | 32/32 balanced | **100% balanced** | ✅ PASS |
| Word-count ratio (`0.85–4.2` gate) | `1.29` (`10:9` OLV) – `2.90` (`10:20` OAV) | `1.22` (`11:29` ODV) – `3.67` (`11:15` OAV) | **All 54 vv in range** | ✅ PASS |
| `export_bible.audit_ot_chapter` | **`0 errors, 0 warnings`** | **`0 errors, 0 warnings`** | **`0 errors, 0 warnings`** | ✅ PASS |
| `auditor_model` | `""` | `""` | **`""` (unstamped)** | ✅ PASS |

---

## 2. Itemized Surgical Edits Applied (**7 Total**)

| # | Ref | Field | Before | After | Rationale |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `DEU 10:5` | `literary` | `…and there they are, just as Yahweh commanded me.` | `…and there they remain, just as Yahweh commanded me.` | Removes close ESV cadence (`and there they are`) and reflects the enduring state implied by `וַיִּהְיוּ שָׁם` (`ODV`: `They remain there still`). |
| 2 | `DEU 11:10` | `literary` | `…from which you have come, where you sowed…` | `…from which you came out, where you sowed…` | Restores past eventive Exodus verb `יְצָאתֶם מִשָּׁם` (*came out*) and eliminates ESV echo (`from which you have come`). |
| 3 | `DEU 11:13` | `exegetical_note` | `…and omits the 1cs suffix on מִצְוֺתַי).` | `…adds ‘all’ (πάσας), and omits the 1cs suffix on מִצְוֺתַי).` | Source-verified Swete LXX precision: `πάσας τὰς ἐντολὰς` both inserts `πάσας` (*all*) and drops the 1cs suffix. |
| 4 | `DEU 11:22` | `literary` | `For if you will be careful to do all this commandment that I command you to do,…` | `For if you will carefully keep all this commandment that I command you to do,…` | Restores locked `שָׁמַר` (`keep`, `H8104` in `שָׁמֹר תִּשְׁמְרוּן`), eliminates duplicate `to do … to do`, and breaks ESV echo. |
| 5 | `DEU 11:25` | `literary` | `…will lay the fear of you and the dread of you upon all the land…` | `…will lay the dread of you and the fear of you upon all the land…` | Restores exact MT/LXX word order `פַּחְדְּכֶם וּמוֹרַאֲכֶם` (`τὸν τρόμον ὑμῶν καὶ τὸν φόβον ὑμῶν`, matching `OAV`/`ODV`) and removes ESV echo. |
| 6 | `DEU 11:28` | `exegetical_note` | `…and repeats ὅσα ἐγὼ ἐντέλλομαι ὑμῖν σήμερον right after ‘your God’).` | `…repeats ὅσα ἐγὼ ἐντέλλομαι ὑμῖν σήμερον right after ‘your God,’ shifts the second relative clause to past aorist ἧς ἐνετειλάμην ὑμῖν [‘which I commanded you,’ omitting σήμερον], and inserts λατρεύειν [‘to serve’] before ‘other gods’).` | Documents two additional genuine Swete LXX variants verified directly in `ch_11.json` `lxx_text`. |
| 7 | `DEU 11:30` | `exegetical_note` | `…Swete LXX τοῦ Γολγόλ—likely a highland Gilgal…` | `…Swete LXX τοῦ Γολγόλ, alongside τὸ κατοικοῦν ἐπὶ δυσμῶν ‘who dwells toward the west’ for MT בָּעֲרָבָה—likely a highland Gilgal…` | Documents Swete LXX’s geographic rendering of `בָּעֲרָבָה` verified in `ch_11.json` `lxx_text`. |

---

## 3. Verification of Key Cruces, Epithets & Harmonizations

- **Divine Name & `10:17` Titulature:** Exact `H3068` (`21 + 18 = 39×`): `DEU 10` (`1, 4 [2×], 5, 8 [3×], 9 [2×], 10 [2×], 11, 12 [3×], 13, 14, 15, 17, 20, 22`) and `DEU 11` (`1, 2, 4, 7, 9, 12 [2×], 13, 17 [2×], 21, 22, 23, 25, 27, 28, 29, 31`). `10:17` renders `אֱלֹהֵי הָאֱלֹהִים וַאֲדֹנֵי הָאֲדֹנִים` as **`God of gods and Lord of lords`** across all three tiers (`H430#6` lowercase `gods`, `H136#7 + H113#8`, sole `H113` in `DEU 1–11`), and `לֹא־יִשָּׂא פָנִים` as **`shows no partiality`** (`OAV`: `does not lift faces [show partiality]`). ✅
- **`10:2` Swete LXX 2ms `καὶ γράψεις`:** Primary tiers follow MT 1cs `וְאֶכְתֹּב` (*I will write*), matching `10:4` (`וַיִּכְתֹּב`). `exegetical_note` accurately documents Swete LXX 2ms `καὶ γράψεις` harmonizing with `Exod 34:27–28`. ✅
- **`10:6–7` Moserah / Aaron Itinerary:** Accurate proper names (`Beeroth Bene-jaakan`, `Moserah`, `Eleazar`, `Gudgodah`, `Jotbathah`; OSHB `pleasantness` overridden on `H3193`). Apparatus reconciles `Num 20:22–29; 33:30–38` and notes SP’s harmonistic rewrite naming Mount Hor. ✅
- **`10:9` `חֵלֶק` (`portion`):** OSHB `smoothness; seductiveness` (`H2506b`) overridden to **`portion`** (`H2506a`) across all three tiers, explicitly echoing `Num 18:20` (`NUM 18:20` checked verbatim). ✅
- **`10:12–13` Pausal `Sp2fs` Mis-tags:** Both `10:12#7` (`מֵעִמָּךְ`) and `10:13#12` (`לָךְ`) translated as 2ms *you* and documented in `exegetical_note`. ✅
- **`10:15` `חָשַׁק` (`H2836a`):** OSHB `fillets; rings` overridden to `set-affection [delight]` / `set his love upon` / `set his affection on`, harmonized directly with `DEU 7:7`. ✅
- **`10:16` `עָרְלַת לְבַבְכֶם`:** `OAV`/`OLV` retain concrete **`foreskin of your heart`** (`ODV`: `stubbornness of your hearts`); `exegetical_note` cites Swete LXX `τὴν σκληροκαρδίαν`, `Deut 30:6`, `Lev 26:41`, `Jer 4:4; 9:25–26`, `Acts 7:51`, `Rom 2:29`, and `Col 2:11`. ✅
- **`10:18–19` Justice & Love for the Resident Alien (`גֵּר`):** Accurately renders `executing justice` / `executes justice` / `upholds justice`, `fatherless`, `widow`, and `sojourner` (`OAV`/`OLV`) / `resident alien` (`ODV`); Swete LXX plus `προσηλύτῳ` documented at `10:18`. ✅
- **`10:20` vs `6:13`:** Harmonized with `DEU 6:13`, adding `דָּבַק` (`cling [hold-fast]` / `hold fast` / `cling closely`). ✅
- **`10:22` `70` Persons:** `seventy` across all three tiers, noting both MT (`שִׁבְעִים נֶפֶשׁ`) and Swete LXX (`ἑβδομήκοντα ψυχαῖς`) agree on 70 vs LXX `Gen 46:27`/`Exod 1:5`/`Acts 7:14` (75). Unusual mappiq on `מִצְרָיְמָהּ` verified in source JSON. ✅
- **`11:6` Dathan & Abiram:** Omits Korah (paralleling `Ps 106:17`, `Num 16:31–35; 26:11`); `הַיְקוּם` (`H3351`, verified 3× OT: `GEN 7:4, 23; DEU 11:6`). OSHB `between` on `בָּתֵּיהֶם` overridden to `households`. ✅
- **`11:10–12` Egypt vs Canaan Rain:** `irrigate [water] with your foot` (`11:10`), `rain of/from heaven` (`11:11`), `תָּמִיד` grouped with clause 2 per MT cantillation vs LXX clause 1 (`11:12`). `11:10` `OLV` tightened to `came out`. ✅
- **`11:14–16` MT 1cs vs LXX 3ms & Clause-Boundary Shift:** MT 1cs `וְנָתַתִּי` (*I will give*) preserved in both `11:14` and `11:15` across all three tiers; grain/new wine/fresh oil (olive oil in `ODV`) harmonized with `DEU 7:13`. Both `11:15` and `11:16` notes accurately flag Swete LXX `καὶ δώσει` (3ms) and transfer of `11:15b` (`καὶ φαγὼν καὶ ἐμπλησθεὶς`) onto `11:16a`. ✅
- **`11:16` `יִפְתֶּה` (`H6601b`):** OSHB `be spacious; wide; open` (`H6601a`) overridden to `be enticed [deceived]` / `be deceived`; note accurately links Swete LXX `μὴ πλατυνθῇ` to `H6601a`. ✅
- **`11:18–20` Harmonized with `DEU 6:6–9`:** `11:18b` (`6:8`), `11:19` (`6:7`, preserving `לִמַּד` *teach* vs `שִׁנַּן` *sharpen/impress*), and `11:20` (`6:9`, 5 tokens) are harmonized cleanly across `OAV`/`OLV`/`ODV`. ✅
- **`11:30` `Gilgal`, `oaks of Moreh`, SP `מול שכם`:** OSHB gloss traps `circle` (`H1537`) and `teacher` (`H4176`) overridden; SP plus `מול שכם` (*opposite Shechem*) and LXX `Γολγόλ` / `τὸ κατοικοῦν ἐπὶ δυσμῶν` / `τῆς δρυὸς τῆς ὑψηλῆς` documented accurately. ✅

---

## 4. Strict Anti-Lacuna Qumran Audit (`brief_01_11.md` §7.1)

- **`4QLXXDeut` (`4Q122`):** Extant **strictly at `11:4` ONLY**. Cited as a witness at `11:4` and named in the `11:1` chapter-audit inventory strictly as `4QLXXDeut (4Q122) strictly at 11:4 ONLY`. Zero improper verse-level citations. ✅
- **Forbidden Scrolls (`4Q28`/`4Q29`/`4Q36`/`4Q44`/`4Q46`/`2Q11`/`Mas1c`/`P.Ryl.458`):** **0 occurrences** anywhere in `ch_10.json` or `ch_11.json`. ✅
- **All Other Qumran Citations Verified Within Extant Bounds:** `4QDeutᶜ` (`4Q30`: `10:1–2, 5–8; 11:2–4, 9–13, 18–19`), `4QDeutʲ` (`4Q37`: `11:6–10, 12–13, 21?`), `4QDeutᵏ¹` (`4Q38`: `11:6–13`), `4QDeutˡ` (`4Q39`: `10:1, 12, 14–15`), `4QpaleoDeutʳ` (`4Q45`: `10:8–12, 14–15; 11:28, 30`), `1QDeutᵃ` (`1Q4`: `11:27–30`), `2QDeutᶜ` (`2Q12`: `10:8–12`), `4QPhyl A` (`4Q128`: `10:12–11:21`), `4QPhyl C` (`4Q130`: `11:13–21`), and `4QMez B` (`4Q150`: `10:14–11:2`). ✅

---

## 5. Other Verified Source-Data Checks

- Quantitative cross-book apparatus claims verified directly against `open-bible/data/ot/`:
  - `אֲרוֹן בְּרִית` first in `DEU` at `10:8` (then `31:9, 25, 26`) ✅
  - `H113` sole occurrence in `DEU 1–11` at `10:17#8` ✅
  - `H3351` (`יְקוּם`) = `3×` OT (`GEN 7:4, 23; DEU 11:6`) ✅
  - `H2903` (`טוֹטָפֹת`) = `3×` OT (`EXO 13:16; DEU 6:8; 11:18`) ✅
  - `H6687` (`צוּף`) Hiphil = `DEU 11:4` + `2KI 6:6` (plus Qal `LAM 3:54`) ✅
  - `H3925` (`לָמַד`) = `17×` Torah, all in `DEU` ✅
  - `11:17#2` `אַף` (`H639`) mis-tagged `HTa` in OSHB ✅
- OSHB gloss-trap leak scan across all 3 tiers in `DEU 10–11`: **0 leaks**. ✅
- `אֲדָמָה` (`H127`) rendering (`ground` in `OAV`; `land` in Deuteronomic tenure formula `11:9, 21` and `ground`/`soil` in agricultural `11:17`) matches Wave D1 (`DEU 4:40; 5:16; 7:13`). ✅
- Files untouched: `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..09.json`, `glossary_pentateuch.json`. ✅
