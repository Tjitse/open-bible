# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off — 1 Samuel 20–23 (`1SA 20–23`)

- **Scope:** `1SA 20–23` (4 chapters, **109 prose verses**, **1,840 WLC/OSHB tokens** — Jonathan’s Farewell, Nob, Adullam, Keilah)
- **Governance:** `CHARTER.md` v2.0 (clean-room MT/WLC base, Swete LXX [1909–1930, B] apparatus, BDB/Strong’s, verified *DJD XVII* Qumran bounds)
- **Stage 1 Blind Scratch File:** `<local-path>`
- **Prior Committee Audits Preserved:** `OT_1SA_20_23_fidelity_audit.md` (Pass 2A) · `OT_1SA_20_23_literary_audit.md` (Pass 2B)
- **Files Edited in Pass 3:** `ch_20.json` (`1` edit), `ch_21.json` (`1` edit), `ch_22.json` (`1` edit), `ch_23.json` (`7` edits) — **`10` surgical text edits** (`8` `OLV`, `2` `ODV`; `0` `OAV`; `0` `exegetical_note`)
- **`auditor_model` Stamp (ALL 4 chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Executive Final Sign-Off Gate Matrix

| Verification Gate | Required | Post-Edit Verified Result | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter('1SA', c, src, tr)` | `0 errors, 0 warnings` (`c = 20–23`) | `ch_20`: `0/0` · `ch_21`: `0/0` · `ch_22`: `0/0` · `ch_23`: `0/0` | PASS |
| Verse & Token Coverage | `109` vv / `1,840` toks | `ch_20`: `42/703` · `ch_21`: `16/282` · `ch_22`: `23/419` · `ch_23`: `28/436` | PASS |
| `H3068` Divine Name Lock (`YHWH` / `Yahweh`) | `29/29/29` (`13/2/4/10`) | `ch_20`: `13/13/13` · `ch_21`: `2/2/2` · `ch_22`: `4/4/4` · `ch_23`: `10/10/10` | PASS |
| All-caps `LORD` in main tiers | `0` | `0` | PASS |
| `auditor_model` exact stamp | Exact string on `ch_20–23` | Verified identical on all 4 files | PASS |
| Pass 2A Fixes Preserved (`20:19 ODV`, `20:25 ODV`, `20:42 OAV`, `21:14 ODV`) | 4/4 intact | 4/4 verified (`20:19` no `evening`; `20:25` `Jonathan stood up`; `20:42` 3× `between`; `21:14` no `senseless`) | PASS |
| `21:12` Refrain Harmonized with `18:7` | Match `18:7` w/o `\n` | `OLV`: *felled his thousands, and David his ten thousands* · `ODV`: *cut down his thousands, and David his tens of thousands* | PASS |
| Locked Terms (`20:30` `anger`, `20:8,14,15` `חֶסֶד`, `21:10;22:18;23:6,9` `ephod`, `23:28` `Rock of Escape`) | 100% intact | 100% verified across required tiers | PASS |
| *Ketiv/Qere* Hard Lock (`Qere` in tiers + both in note) | `12` vv / `14` pairs | `12/12` vv (`20:1,2,24,38; 21:12[2×],14; 22:13,15,17,18[2×],22; 23:5`), `14/14` pairs verified | PASS |
| `is_poetry: false` & `\n` line breaks | `109/109` `false`, `0` `\n` | `109/109` `false`, `0` `\n` | PASS |
| Straight ASCII quotes (`'`/`"`) | `0` across all fields | `0` | PASS |
| Chapter-level Curly Quote Balance (`export_bible.check_curly_balance`) | 100% balanced | `NONE` (0 issues across all 4 chapters & all 4 fields) | PASS |
| Stray markdown `*`/`_` in `exegetical_note` | `0` | `0` | PASS |
| Raw `JSON` / `offset` jargon in `exegetical_note` | `0` | `0` | PASS |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall` / contractions in `ODV` | `0` | `0` | PASS |
| Tier Differentiation (`OAV ≠ OLV ≠ ODV`) | Distinct registers | `0` identical pairs | PASS |
| Word-to-Token Length Ratio | `[0.85, 4.20]` | **`[1.09, 2.77]`** (`ch_20`: `[1.09, 2.56]`, `ch_21`: `[1.14, 2.77]`, `ch_22`: `[1.25, 2.27]`, `ch_23`: `[1.15, 2.55]`) | PASS |

---

## 2. Two-Stage Blind Protocol Summary

1. **Stage 1 (Strict Blind Isolation):** Extracted **only** `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) from `ch_20.json`–`ch_23.json` with zero exposure to WLC Hebrew, `analytical` (`OAV`), `exegetical_note`, `brief_1SA.md`, `glossary_historical.json`, or Pass 2A/2B audit reports. Reconstructed meaning blindly across all 109 verses and logged **28 distinct blind flags** verbatim in `stage1_blind_1sa_20_23.md`.
2. **Stage 2 (WLC Reconciliation):** Read `data/ot/1SA/ch_20..23.json`, full `translations/ot/1SA/ch_20..23.json`, `brief_1SA.md`, `OT_1SA_20_23_fidelity_audit.md`, `OT_1SA_20_23_literary_audit.md`, and `glossary_historical.json`. Reconciled every single blind flag against the Hebrew WLC text, applying **10 genuine, source-verified surgical edits** and leaving intentional/justified renderings undisturbed.

---

## 3. Itemized Pass 3 Surgical Edits (`10` total)

| Ref | Tier | Before | After | Source / Blind-Audit Rationale |
|---|---|---|---|---|
| `1SA 20:21` | `OLV` | `‘The arrows lie closer on this side—pick them up,’` | `‘The arrows lie closer on this side of you—pick them up,’` | Blind read noticed omitted relative referent; WLC explicitly reads `מִמְּךָ וָהֵנָּה` (*from you and hither* = *on this side of you*), mirroring `beyond you` in `20:22`. |
| `1SA 21:12` | `ODV` | `“Is this not David, the real king of his country?` | `“Is this not David, the king of his country?` | Blind read flagged editorial insertion `real`; WLC reads `מֶלֶךְ הָאָרֶץ` (*king of the land*). Refrain harmonized with `18:7` and both K/Q pairs preserved intact. |
| `1SA 22:9` | `OLV` | `who was standing over Saul’s servants,` | `who was stationed over Saul’s servants,` | Blind read flagged `OLV`↔`ODV` tension and awkward physical English (`standing over`); `stationed over` accurately conveys Hebrew `נִצָּב עַל` (supervisory post) and matches `OAV` + note. |
| `1SA 23:1` | `OLV` | `Now they told David, saying, “Look, the Philistines are fighting against Keilah and plundering the threshing floors.”` | `Word reached David: “Look, the Philistines are fighting against Keilah and plundering the threshing floors.”` | Blind read caught an abrupt Hebraising register shift across `23:1–5` (untouched by Pass 2B) versus `20–22` and `23:6–28`. Smoothed while preserving `fighting` (`H3898`). |
| `1SA 23:2` | `OLV` | `So David inquired of Yahweh, saying, “Shall I go and strike these Philistines?” And Yahweh said to David, “Go, strike the Philistines, and save Keilah.”` | `So David inquired of Yahweh, “Shall I go and strike these Philistines?” Yahweh answered David, “Go, strike the Philistines, and rescue Keilah.”` | Smoothed `, saying,` / `And Yahweh said` register shift across `23:1–5`; kept deliberative `Shall I go…?`, both `Yahweh` (`H3068`), and crisp cadence. |
| `1SA 23:4` | `OLV` | `So David inquired of Yahweh yet again. And Yahweh answered him and said, “Arise, go down to Keilah, for I am giving the Philistines into your hand.”` | `David inquired of Yahweh once more, and Yahweh replied, “Arise, go down to Keilah, for I am surrendering the Philistines into your hand.”` | Smoothed `23:1–5` register shift and broke mild ESV overlap (`go down to Keilah, for I am giving the Philistines into your hand`); preserved `Arise` (`קוּם`), 2× `Yahweh`, and `hand`. |
| `1SA 23:6` | `OLV` | `Now when Abiathar son of Ahimelech had escaped to join David at Keilah, an ephod was in his hand when he came down.` | `When Abiathar son of Ahimelech escaped to join David at Keilah, he brought an ephod down in his hand.` | Blind read flagged awkward redundant `when… when` syntax; tightened cleanly while preserving locked `ephod` and `יָרַד בְּיָדוֹ` without echoing commercial phrasing. |
| `1SA 23:8` | `OLV` | `Saul called out the entire muster of Israel for battle,` | `Saul called out the entire muster of the people for battle,` | Blind read flagged ungrounded proper noun `Israel`; WLC reads `כָּל־הָעָם` (*all the people*). |
| `1SA 23:12` | `OLV` | `“Will the citizens of Keilah surrender me and my men into Saul’s hand?”` | `“Will the townsmen of Keilah surrender me and my men into Saul’s hand?”` | Blind read caught lexical mismatch between `23:11` (`townsmen`, updated in Pass 2B) and `23:12` (`citizens`) on identical Hebrew `בַּעֲלֵי קְעִילָה`. Now harmonized cleanly. |
| `1SA 23:13` | `ODV` | `he called off his raid.` | `he called off his expedition.` | Blind read flagged weak word choice `raid` for Saul’s full-muster siege force (`23:8`); `expedition` matches MT `וַיֶּחְדַּל לָצֵאת` and stays distinct from `OLV` `campaign`. |

---

## 4. Notable Blind Flags Confirmed Faithful (No Edit Required)

| Ref | Blind Flag | WLC / Apparatus Verification |
|---|---|---|
| `20:12, 13, 15` | 3rd-person self-references in `OLV` (`toward David`, `with Jonathan`, `David’s every enemy`) | Faithful to MT Hebrew (`אֶל־דָּוִד`, `לִיהוֹנָתָן`, `אֹיְבֵי דָוִד`); `ODV` idiomatically shifts to 2nd/1st person. |
| `20:14` | `ODV` `unfailing love` vs. `covenant loyalty` (`20:8, 15`) & `will not be killed` | Intentional Pass 2A/2B dynamic nuance; `OAV` (`steadfast-love`) and `OLV` (`steadfast love`) remain 100% locked across `20:8, 14, 15`. |
| `20:25` | Jonathan `stood up` while seating at banquet | Exact MT reading (`וַיָּקָם יְהוֹנָתָן`); preserves Pass 2A major fidelity fix over conjectural `sat opposite him`. |
| `20:34` | Ambiguous `him` (`his father had shamed him`) | Deliberately preserves genuine Hebrew ambiguity (`כִּי הִכְלִמוֹ אָבִיו`, David vs. Jonathan), fully explained in `exegetical_note`. |
| `20:36–38` | Arrow number shift (plural `arrows` → sg. `arrow` → pl. `arrows`) | Exact MT grammar (`הַחִצִּים` → `הַחֵצִי` → *Qere* `הַחִצִּים` vs. *Ketiv* `החצי`). |
| `20:42–21:1` | Chapter break mid-scene | Exact MT versification (`21:1` = EV `20:42b`), cleanly documented in apparatus. |
| `21:6` | `OLV` `as always` vs. `ODV` `for the past three days` | Reflects genuine dual idiomatic sense of `כִּתְמוֹל שִׁלְשֹׁם` documented in `exegetical_note`. |
| `21:8` | `ODV` `for a ritual obligation` for `נֶעְצָר לִפְנֵי יְהוָה` | Valid dynamic clarification; `OLV` keeps literal `detained before Yahweh` open, and note explains full range (vow, quarantine, Sabbath). |
| `22:6` | `on the hilltop` (`בָּרָמָה`) | Standard MT reading (`בָּרָמָה` = *on the height/hilltop*, distinct from proper name *Ramah*). |
| `22:13` | `ODV` `rebel against me and lie in wait for me` | Natural dynamic unpacking of idiomatic `לָקוּם אֵלַי לְאֹרֵב` (*rise against me as an ambusher*). |
| `23:3` | `ODV` `terrified of Saul` | Valid context-supported dynamic clarity; `OLV` keeps unqualified `afraid even here in Judah`, and note documents the two-front threat. |
| `23:7` | `barred by double gates` | Concisely captures both `דְּלָתַיִם` (*double doors/gates*) and `וּבְרִיחַ` (*and bar*). |
| `23:18` | `ODV` `renewed their solemn covenant` | Contextually accurate after `18:3` and `20:16, 42`; `OLV` preserves `sealed a covenant` (`כָּרַת בְּרִית`). |
| `23:28` | `Rock of Escape` (`סֶלַע הַמַּחְלְקוֹת`) | Hard lock preserved verbatim across all 3 tiers. |

---

## 5. Final Sign-Off

**1 Samuel 20–23 (`1SA 20–23`) is hereby signed off and locked for export.** All 4 chapters pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**, satisfy every `CHARTER.md` v2.0 fidelity, lexical, clean-room, typography, and apparatus requirement, and carry the exact Pass 3 `auditor_model` stamp.
