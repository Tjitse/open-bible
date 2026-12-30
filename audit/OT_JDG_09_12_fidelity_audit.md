# Pass 2A Fidelity & Lexical Audit — Judges 9–12 (`JDG 9–12`)

- **Scope:** `JDG 9–12` (`4` chapters, `130` strictly prose verses, `2,021` WLC/OSHB tokens — Abimelech, Jotham’s Fable, Tola & Jair, Jephthah, *Shibboleth*, Ibzan/Elon/Abdon)
- **Files Audited & Edited:** `translations/ot/JDG/ch_09.json`, `ch_10.json`, `ch_11.json`, `ch_12.json`
- **Source & Governance References:** `CHARTER.md` (v2.0), `data/ot/JDG/brief_JDG.md`, `data/ot/glossary_historical.json` (`183` locked terms), `data/ot/JDG/ch_09..12.json` (MT/WLC + Swete LXX [B])
- **Auditor Field Status:** `auditor_model` intentionally preserved as `""` on all 4 chapters (reserved for Pass 3 sign-off)
- **Final Verification Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** on all 4 chapters (`ch_09`, `ch_10`, `ch_11`, `ch_12`)
- **Surgical Edits Applied:** **`6` edits across `4` chapters** (`ch_09`: 2, `ch_10`: 1, `ch_11`: 1, `ch_12`: 2)

---

## 1. Per-Chapter Verification Matrix

| Ch | Vv | Tokens | `H3068` (src/OAV/OLV/ODV) | `H3069` | `H136` | `H430` | K/Q (v/p) | `is_poetry` | Ratios `[min, max]` | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|:---:|---:|---:|---:|:---:|:---:|:---:|:---:|:---:|
| `9` | 57 | 875 | **`0/0/0/0`** | 0 | 0 | 7 (`vv. 7, 9, 13, 23, 27, 56, 57`) | `2/2` (`9:8, 9:12`) | `false` (`57/57`) | `[1.17, 3.00]` | **`0 err / 0 warn`** | `""` |
| `10` | 18 | 260 | **`7/7/7/7`** | 0 | 0 | 9 (`vv. 6 [5×], 10, 13, 14, 16`) | `0/0` | `false` (`18/18`) | `[1.12, 2.70]` | **`0 err / 0 warn`** | `""` |
| `11` | 40 | 663 | **`14/14/14/14`** | 0 | 0 | 4 (`vv. 21, 23, 24 [2×]`) | `1/1` (`11:37`) | `false` (`40/40`) | `[1.09, 3.07]` | **`0 err / 0 warn`** | `""` |
| `12` | 15 | 223 | **`1/1/1/1`** | 0 | 0 | 0 | `0/0` | `false` (`15/15`) | `[1.00, 2.62]` | **`0 err / 0 warn`** | `""` |
| **Total** | **130** | **2,021** | **`22/22/22/22`** | **0** | **0** | **20** | **`3/3`** | **`0` poetic** | **`[1.00, 3.07]`** | **`0 err / 0 warn`** | **`""` (`4/4`)** |

---

## 2. Hard-Lock & Hygiene Checklist

| Gate | Requirement | Result | Notes |
|---|---|---|---|
| **Divine Name (`ch_09`)** | Strictly `0/0/0` `YHWH`/`Yahweh` across OAV/OLV/ODV | **PASS** | `0/0/0` verified; theological silence documented in `9:1, 23, 57` notes. |
| **Divine Name (`ch_10–12`)** | Exact `22/22/22` (`10`: 7, `11`: 14, `12`: 1); `0` all-caps `LORD` | **PASS** | Per-verse exact match across all 130 verses; `0` `LORD` in text or notes. |
| **Tier Name Segregation** | `YHWH` strictly `OAV`; `Yahweh` strictly `OLV`/`ODV` | **PASS** | `0` cross-tier leaks. |
| ***Ketiv/Qere* (`3/3`)** | Main tiers follow *Qere*; notes cite both `Ketiv` and `Qere` | **PASS** | `9:8` (`מלוכה` / `מָלְכָה`), `9:12` (`מלוכי` / `מָלְכִי`), `11:37` (`ורעיתי` / `וְרֵעוֹתָי`). |
| **`Sp2fs` Pausal `2ms` (`5/5`)** | `9:32; 10:10; 11:12, 27; 12:1` translated masculine singular | **PASS** | All 5 verified `2ms` across `OAV`/`OLV`/`ODV` and explicitly annotated. |
| **`HTa` `אַף` (`10:7`)** | Token #2 `אַף` translated as `H639` *anger* (not particle) | **PASS** | Rendered `anger` in all 3 tiers and annotated as 4th `HTa` `אַף` mis-tag in `JDG`. |
| **Other OSHB Overrides** | `9:28, 38` `3ms` energic `נַעַבְדֶנּוּ`; `11:34` `3ms` `מִמֶּנּוּ`; `9:38` `מָאַס`; `10:4` `עֲיָרִים` pun; `10:6, 10, 13` `עָזַב`; `11:7` `צַר`; `12:5` interrogative `הַאֶפְרָתִי` | **PASS** | Every token index (`9:28 #10, #23`; `9:32 #7`; `9:38 #12, #17`; `9:49 #19`; `10:4 #8, #10`; `10:6 #29`; `10:7 #2`; `10:10 #8`; `11:12 #11`; `11:27 #4`; `11:34 #17, #19`; `11:37 #20`; `12:1 #17`) verified programmatically against `data/ot/JDG/ch_09..12.json`. |
| **Qumran DSS Bounds** | `1QJudg` (`1Q6`) cited ONLY on `9:2–6, 28–31, 40–43, 48–49` (plus chapter-header bounds note at `9:1`); ZERO DSS fragment citations in `ch_10–12` | **PASS** | Verified strictly within *DJD I* bounds; `10:1, 11:1, 12:1` explicitly state zero confirmed Qumran fragments survive. |
| **Formatting & Quotes** | `0` `\n`, `0` ASCII quotes, balanced curly quotes, `0` stray `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` `shall`/contractions in `ODV` | **PASS** | Full chapter-level quote state machine passes cleanly (`d=0, s=0` on all 12 tier streams), including nested single quotes inside multi-verse speeches (`9:7–20`, `9:28–29`, `9:31–33`, `10:11–14`, `11:15–27`, `11:30–31`, `12:2–3`). |
| **Internal Ref Hygiene** | `0` internal filenames or raw JSON keys in public notes | **PASS** | `0` matches across all 130 `exegetical_note` fields. |
| **Word-Ratio Gate** | Strictly inside `[0.85, 4.20]` | **PASS** | Actual global range `[1.00, 3.07]`. |
| **Strong’s & LXX Citations** | Every cited Strong’s number and Greek reading verified against source JSON | **PASS** | Zero misquoted Strong’s numbers; all Greek variants verified directly against `Swete LXX (B)` (`lxx_text`). Note cross-verse Greek citations (`9:7` `ἔκραξεν`, `9:26` `Γάαδ` at `9:28`, `9:27` `ἔπιον`, `11:11` `σκοπιᾷ` at `10:17`/`11:29`) all confirmed accurate. |

---

## 3. Itemized Surgical Edits Applied (`6` Edits)

### Edit 1 — `JDG 9:16` (`ODV`) — Locked Root `טוֹבָה` (`H2896`)
- **Before:** `if you have treated Jerubbaal and his family fairly,`
- **After:** `if you have treated Jerubbaal and his family well,`
- **Rationale:** Hebrew reads `וְאִם־טוֹבָה עֲשִׂיתֶם עִם־יְרֻבַּעַל וְעִם־בֵּיתוֹ` (`H2896` locked `good`). Replacing `fairly` with `well` keeps `ODV` crisp and idiomatic while aligning more directly with `OAV` (`good`) and `OLV` (`well`).

### Edit 2 — `JDG 9:28` (`OLV` & `ODV`) — Literal & Narrative Fidelity on `וּמִי־שְׁכֶם`
- **OLV Before:** `“Who is Abimelech, and who are we of Shechem, that we should serve him?`
- **OLV After:** `“Who is Abimelech, and who is Shechem, that we should serve him?`
- **ODV Before:** `“Who is Abimelech, and why should proud Shechem serve him?`
- **ODV After:** `“Who is Abimelech, and who is Shechem that we should serve him?`
- **Rationale:** MT reads `מִי־אֲבִימֶלֶךְ וּמִי־שְׁכֶם כִּי נַעַבְדֶנּוּ` (Swete LXX [B] `Τίς ἐστιν Ἀβειμέλεχ καὶ τίς ἐστιν υἱὸς Συχὲμ`). Gaal son of Ebed is a newly arrived outsider (`9:26`), so `OLV`’s `we of Shechem` blurs his rhetorical taunt, and `ODV`’s `proud` is an unsupported interpolation absent from both MT and LXX. Restoring `who is Shechem` matches MT’s stark parallel irony cleanly across all three tiers.

### Edit 3 — `JDG 10:11` (`OAV`) — Collective Gentilic Consistency (`הָאֱמֹרִי`, `H567`)
- **Before:** `[Did I] not [save you] from Egypt, and from the Amorites, and from [the] sons of Ammon,`
- **After:** `[Did I] not [save you] from Egypt, and from the Amorite, and from [the] sons of Ammon,`
- **Rationale:** WLC has singular collective `הָאֱמֹרִי`, matching `10:8; 11:19, 21, 22, 23` — every one of which `OAV` renders `the Amorite`. Brings `OAV` to 6/6 singular consistency across `JDG 9–12`. (`OLV`/`ODV` retain natural plural `the Amorites`.)

### Edit 4 — `JDG 11:31` (`ODV`) — Remove Unsupported Qualifier `first`
- **Before:** `then whoever first comes out of the doors of my house to welcome me`
- **After:** `then whoever comes out of the doors of my house to welcome me`
- **Rationale:** Hebrew `הַיּוֹצֵא אֲשֶׁר יֵצֵא` reads simply “the one coming out who comes out” (no lexical counterpart to `first`). Removing `first` keeps `ODV` faithful to the literal syntax of Jephthah’s vow while remaining immediately clear in context.

### Edit 5 — `JDG 12:4` (`ODV`) — Spatial Preposition Fidelity (`בְּתוֹךְ`, `H8432`)
- **Before:** `“You Gileadites are nothing but renegades from Ephraim, caught between Ephraim and Manasseh!”`
- **After:** `“You Gileadites are nothing but renegades from Ephraim, living right among Ephraim and Manasseh!”`
- **Rationale:** Hebrew reads `בְּתוֹךְ אֶפְרַיִם בְּתוֹךְ מְנַשֶּׁה` (“in the midst of Ephraim, in the midst of Manasseh”). `caught between` introduced an entrapment nuance absent from the Hebrew taunt, which derides the Gileadites as rootless Ephraimite castoffs squatting *among* Ephraim and Manasseh.

### Edit 6 — `JDG 12:6` (`exegetical_note`) — Geographic Precision
- **Before:** `Gileadites west/east of the Jordan distinguished the sibilant`
- **After:** `Gileadites east of the Jordan distinguished the sibilant`
- **Rationale:** Gilead lies **east** of the Jordan (Transjordan), while Ephraim lies west (Cisjordan). Tightens a slightly imprecise phrase in the apparatus note.

---

## 4. Key Theological & Literary Passage Checks

1. **Jotham’s Fable (`JDG 9:8–20`):** Verified `is_poetry: false` and `0` `\n` across all verses (parabolic prose framed by *wayyiqtol* narrative verbs). Both `Ketiv/Qere` pairs (`9:8` `מלוכה`/`מָלְכָה`, `9:12` `מלוכי`/`מָלְכִי`) follow *Qere* and document both forms explicitly. Gender shifts across masc. olive (`9:8–9`), fem. fig (`9:10–11`), fem. vine (`9:12–13`), and masc. bramble (`9:14–15`) are accurately mirrored. The subtle `אֱלֹהִים וַאֲנָשִׁים` ambiguity (`9:9, 13`) is preserved and neutrally documented.
2. **Israel’s Repentance & Divine Anguish (`JDG 10:16`):** Concrete anthropopathism `וַתִּקְצַר נַפְשׁוֹ בַּעֲמַל יִשְׂרָאֵל` faithfully preserved in `OAV` (`his soul [being] grew-short [impatient] over [the] misery [trouble] of Israel`) and `OLV` (`his soul grew impatient over the misery of Israel`), and dynamically unpacked in `ODV` (`he could no longer bear to see Israel’s misery`), with balanced apparatus commentary.
3. **Jephthah’s Vow & Fulfillment (`JDG 11:29–40`):** Strict literal fidelity without harmonizing away the tragedy. `11:31` retains conjunctive `and` (`shall belong to Yahweh, and I will offer him/it up as a burnt offering`) and explains both the plain-sense reading and the disjunctive `or` / perpetual-virginity tradition fairly in `11:31` and `11:39` notes. `11:34` correctly resolves `מִמֶּנּוּ` (`3ms`, not `Sp1cp`). `11:37` follows *Qere* `וְרֵעוֹתָי` (`companions/friends`) and cites *Ketiv* `ורעיתי`. `11:40` accurately highlights rare `לְתַנּוֹת` (`H8567`, linked to `5:11`).
4. ***Shibboleth / Sibboleth* (`JDG 12:6`):** Phonetic sibilant contrast (`Shibboleth` / `Sibboleth`) preserved across all 3 tiers (`H5451` automated gloss `ear of wheat` overridden); Swete LXX (B) rendering (`Στάχυς`) and omission of the second word accurately documented.
5. **Glossary Locks (`glossary_historical.json`):** Spot-checked and verified all recurring historical/theological terms present in `JDG 9–12`: `H4428` (`king`, 13×), `H4427` (`reign / make king`, 7×), `H8269` (`commander / official`, 2×), `H6635` (`army / host`, 1×), `H8199` (`judge`, 11×), `H1368` (`mighty-man / mighty warrior`, 1×), `H2428` (`valor / strength`, 1×), `H1168` (`Baals`, 2×), `H5930` (`burnt-offering`, 1×), `H7307` (`Spirit / spirit`, 2×), `H7965` (`peace`, 2×), `H2896` (`good`, 6×), `H7451` (`evil`, 5×), `H5315` (`living-being / soul / life`, 3×), `H539` (`trust`, 1×), `H8549` (`blameless / integrity`, 2×), `H2555` (`violence`, 1×), `H2706` (`statute / custom`, 1×), `H4910` (`rule`, 2×), `H3772` (`cut-off / cut down`, 2×), `H5647` (`serve`, 9×).

---

## 5. Pass 2A Verdict

**PASS — Ready for Pass 2B / Pass 3.** All `4` chapters (`130` prose verses, `2,021` tokens) pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**, full Charter v2.0 compliance, verified `1Q6` bounds, exact Divine Name counts (`ch_09`: `0/0/0`; `ch_10–12`: `22/22/22`), `3/3` *Ketiv/Qere* compliance, `5/5` `Sp2fs` pausal `2ms` overrides, and `10:7` `HTa` `אַף` override. `auditor_model` remains `""` for Pass 3 stamping.
