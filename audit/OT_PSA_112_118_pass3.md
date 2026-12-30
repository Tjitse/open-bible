# Pass 3 Two-Stage Blind Back-Translation & Final Certification — Psalms (`PSA`) Batch B21: Chapters 112–118

> **Governance:** Strictly executed under `CHARTER.md` (v2.0) and `data\ot\PSA\brief_PSA.md`.
> **Scope:** `7` chapters (`translations/ot/PSA/ch_112.json`–`ch_118.json`, the *Egyptian Hallel*), **`95` poetic verses** (`0` prose), **`672` WLC tokens**.
> **Prior Passes:**
> - Pass 2A (`OT_PSA_112_118_pass2a.md`): `12` source-verified apparatus edits (`8` `x-paseq` fixes, `117:1` gender, `118:5` `Isa 38:11`, `118:8` midpoint attribution, `118:16` `BDB רָמֹם I`).
> - Pass 2B (`OT_PSA_112_118_pass2b.md`): `71` net field edits (`OAV=15, OLV=43, ODV=13`); `0` `exegetical_note` edits.
> **Pass 3 Edits Applied:** **`3` surgical text edits** (`OAV=0, OLV=1, ODV=2`; `0` `exegetical_note` edits) + **final `"auditor_model"` stamp applied to all `7/7` chapters**.
> **Final Stamp:** `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
> **Certification Verdict:** **CERTIFIED FINAL — `0` errors, `0` warnings, `auditor_ok: 7`, `12/12` Pass 2A apparatus fixes preserved verbatim.**

---

## 1. Per-Chapter Summary & Final Edit Counts

| Chapter | Verses | `OAV` Edits | `OLV` Edits | `ODV` Edits | Total Text Edits | Note Edits | `auditor_model` Stamp |
|---|---:|---:|---:|---:|---:|---:|---|
| `PSA 112` | 10 | 0 | 0 | 0 | **0** | 0 | Certified ✅ |
| `PSA 113` | 9 | 0 | 0 | 0 | **0** | 0 | Certified ✅ |
| `PSA 114` | 8 | 0 | 0 | 0 | **0** | 0 | Certified ✅ |
| `PSA 115` | 18 | 0 | 1 | 0 | **1** | 0 | Certified ✅ |
| `PSA 116` | 19 | 0 | 0 | 1 | **1** | 0 | Certified ✅ |
| `PSA 117` | 2 | 0 | 0 | 0 | **0** | 0 | Certified ✅ |
| `PSA 118` | 29 | 0 | 0 | 1 | **1** | 0 | Certified ✅ |
| **Total** | **95** | **0** | **1** | **2** | **3** | **0** | **`7 / 7` Certified ✅** |

---

## 2. Exact Surgical Edits Applied (`3` Edits)

| # | Ref | Tier | Stage 1 Blind Flag | Stage 2 Source Verification & Rationale | Before → After |
|---:|---|---|---|---|---|
| 1 | `PSA 115:4` | `OLV` | Redundant `handiwork ... hands` in one short line | MT `מַעֲשֵׂה יְדֵי אָדָם` (`H4639 + H3027 + H120`). Pass 2B’s `handiwork of mortal hands` trips the ear with doubled *hand-*. `craft of mortal hands` removes the redundancy, keeps clean distance from ESV/NIV/NASB/CSB (`work of human hands`), avoids `OAV`/`ODV` collision, and retains `mortal hands` for future harmony with `PSA 135:15` (read-only out of scope). | `Their idols are silver and gold,\nthe handiwork of mortal hands.` → **`Their idols are silver and gold,\nthe craft of mortal hands.`** |
| 2 | `PSA 116:16` | `ODV` | `Please, Yahweh—I truly am your servant;` sounds like a cut-off petition | MT `אָנָּה יְהוָה כִּי־אֲנִי עַבְדֶּךָ` (`H577` + `H3068` + `H3588`). Swete `115:7` `ὦ Κύριε, ἐγὼ δοῦλος σός`. Unlike `116:4` and `118:25`, no imperative petition follows `אָנָּה` here; Pass 2B introduced `Please, Yahweh` solely to avoid vocative `O` and break `OLV==ODV`. `Ah, Yahweh, I truly am your servant;` is natural devotional English, faithful to `H577`, zero vocative `O`, and zero tier collision (`OAV`: `Ah, YHWH, surely I [am] your servant—`; `OLV`: `Yahweh, truly I am your servant—`). | `Please, Yahweh—I truly am your servant;\nI belong to you, born of your own maidservant;\nyou have broken loose my chains!` → **`Ah, Yahweh, I truly am your servant;\nI belong to you, born of your own maidservant;\nyou have broken loose my chains!`** |
| 3 | `PSA 118:23` | `ODV` | Back-to-back repetition `brought this about` (`118:23`) / `brought about` (`118:24`) + colloquial `breathtaking` | MT `מֵאֵת יְהוָה הָיְתָה זֹּאת הִיא נִפְלָאת בְּעֵינֵינוּ` (`H854 + H3068 + H1961 + H2063 + H6381`). Repeating `brought about` in `118:23` and `118:24` blurred `הָיְתָה` (*came to be / is Yahweh’s doing*) against `עָשָׂה` (*made / brought about*), while `breathtaking` felt modern-touristy for `נִפְלָאת`. `This is Yahweh’s own doing, / and it is astonishing in our eyes!` eliminates the cross-verse repetition, sharpens the verb distinction with `118:24`, avoids KJV/ESV echoes, and keeps zero collision. | `Yahweh himself is the one who brought this about,\nand it is breathtaking in our eyes!` → **`This is Yahweh’s own doing,\nand it is astonishing in our eyes!`** |

*(Optional cross-batch note — NOT modified here: when Batch B24 `PSA 135` is next revisited, `PSA 135:15` `OLV` currently reads `the handiwork of mortal hands.` and may optionally be mirrored to `the craft of mortal hands.` for exact doublet parity with `PSA 115:4`.)*

---

## 3. Stage 1 Blind Read Protocol & Stage 2 Verdicts (Key Non-Edited Flags)

Stage 1 extracted ONLY `OAV`, `OLV`, `ODV` verse text (plus pericope headings and poetry flags) across all `95` verses into a scratch file with zero Hebrew, `strongs`, `lxx_text`, or `exegetical_note` visible. Below are the substantive blind flags verified against WLC/OSHB Hebrew, direct Swete LXX CSV (`00`/`01`), `brief_PSA.md`, and `exegetical_note` and confirmed **NO EDIT NEEDED**:

| Ref | Stage 1 Blind Flag | Stage 2 Source Verdict (`WLC` / `Swete`) |
|---|---|---|
| `112:4` | `OLV` `for the upright— / gracious, compassionate, and righteous.` (ambiguous singular antecedent) | **KEEP.** Intentional Hebrew ambiguity (`חַנּוּן וְרַחוּם וְצַדִּיק`, sg., echoing `111:4` & `Exod 34:6`); explicitly documented in `112:4` note. |
| `112:5` | `OLV` `conducts all his affairs` | **KEEP.** Natural rendering of plural `דְּבָרָיו`; smooth `OLV` cadence. |
| `112:6` | `OAV` `for an everlasting remembrance will be [the] righteous-one.` | **KEEP.** Exact mirror of Hebrew `לְזֵכֶר עוֹלָם יִהְיֶה צַדִּיק`. |
| `112:10` | Number shift sg. (`OAV`/`OLV`) vs. pl. (`ODV`) | **KEEP.** MT shifts sg. `רָשָׁע` (cola 1–2) → pl. `רְשָׁעִים` (colon 3); `OAV`/`OLV` mirror MT, `ODV` harmonizes naturally for English flow. |
| `113:3` | `OLV`/`ODV` `deserves all/constant praise` | **KEEP.** Idiomatic rendering of gerundive Pual participle `מְהֻלָּל`. |
| `113:8` | `OAV` `[him]` vs. `OLV`/`ODV` `them` | **KEEP.** `לְהוֹשִׁיבִי` has no suffix; Swete `112:8` adds `αὐτόν`; collective `them` reads naturally in `OLV`/`ODV`. |
| `114:2` | `OAV` plural `dominions`; `ODV` supplies `God’s` | **KEEP.** Intensive plural `מַמְשְׁלוֹתָיו` (`H4475`); both facts explicitly explained in `114:2` note. |
| `114:5–6` | `OLV` elliptical `Mountains, that you bound like rams—` | **KEEP.** Mirrors Hebrew `הֶהָרִים תִּרְקְדוּ` directly after v. 5; preserves `114:4/6` refrain. |
| `114:7` | `OLV` `before the face of the God of Jacob` | **KEEP.** Mirrors `מִלִּפְנֵי` literally with dignified poetic tone; not an archaism. |
| `114:8` | `OLV` `stone`, `gushing`/`bubbling` springs | **KEEP.** Crisp tier distinction (`rock`/`stone`, `flint`/`flinty crag`/`hard flint`). |
| `115:8` | `will become` (`OAV`/`ODV`) vs. `become` (`OLV`) | **KEEP.** Gnomic `yiqtol` `יִהְיוּ` admits both. |
| `115:9–11` | Sudden 2nd → 3rd person shift (`trust... / Their help...`) | **KEEP.** Genuine Hebrew liturgical shift (`בְּטַח`/`בִּטְחוּ` → `עֶזְרָם וּמָגִנָּם הוּא`); exact 3/3 refrain. |
| `115:14` | `May YHWH/Yahweh add/grant` | **KEEP.** Confirmed Hiphil jussive `יֹסֵף` (`HVhj3ms`). |
| `115:16` | `OLV`/`ODV` `solely` / `alone` | **KEEP.** Faithful dynamic force of `הַשָּׁמַיִם שָׁמַיִם לַיהוָה`. |
| `116:1` | `I love [him]` (`OAV`) vs. `I love Yahweh` (`OLV`/`ODV`) | **KEEP.** Faithful to objectless `אָהַבְתִּי`. |
| `116:7` | `resting-places` pl. (`OAV`) vs. sg. (`OLV`/`ODV`) | **KEEP.** Genuine `2fs` `-āykî` (`×2`) + plural `מְנוּחָיְכִי`; Swete `114:7` has sg. `ἀνάπαυσίν σου`. |
| `116:8–9` | sg. `eye`/`foot` (`OAV`) vs. pl. (`OLV`/`ODV`); `lands` (`OAV`/`OLV`) vs. `land` (`ODV`) | **KEEP.** MT sg. `עֵינִי`/`רַגְלִי`, Swete pl. `ὀφθαλμούς`/`πόδας`; MT pl. `אַרְצוֹת`. |
| `116:10` | Unquoted `OAV` vs. quoted `OLV`/`ODV` `"I am deeply afflicted"` | **KEEP.** Reflects concessive Hebrew construal cleanly; causal Swete `115:1` / `2 Cor 4:13` fully documented in note. |
| `116:13` | `salvations` pl. (`OAV`) vs. sg. (`OLV`/`ODV`) | **KEEP.** Exact Hebrew plural `יְשׁוּעוֹת`. |
| `116:14, 18` | `OAV` retains `pray` (`נָא`) | **KEEP.** Exact Hebrew refrain parity; `116:14` = `Swete 115:5` genuine `LXX-B` blank verified. |
| `116:19` | `ODV` adds `city` (`your city, Jerusalem`) | **KEEP.** Smooth rendering of genuine `2fs` `בְּתוֹכֵכִי` addressing Jerusalem. |
| `118:1–4, 29` | Refrain check | **KEEP.** Exact 5/5 refrain across all 3 tiers; `118:4` = `Swete 117:4` genuine `LXX-B` blank verified. |
| `118:5` | Double `Yah` | **KEEP.** MT prints `2×` standalone `H3050` (`יָּהּ` + `יָהּ`). |
| `118:7` | `among those-helping-me` (`OAV`) vs. `as my helper` (`OLV`/`ODV`) | **KEEP.** *Beth essentiae* / Swete `ἐμοὶ βοηθός` accurately differentiated across tiers. |
| `118:10–12` | `surely I cut them down` (tense ambiguity) | **KEEP.** Mirrors ambiguous poetic Hiphil `yiqtol` `אֲמִילַם` (`H4135`); exact 3/3 refrain. |
| `118:13` | Sudden 2ms `you pushed me` | **KEEP.** Exact MT `דַּחֹה דְחִיתַנִי` (`HVqp2ms/Sp1cs`); passive Swete `ὠσθείς` noted. |
| `118:14` | `OLV` `my anthem` vs. `ODV` `my song` | **KEEP — HARD LOCK.** Confirmed **100% word-for-word synced** with lines 1–2 of locked `EXO 15:2` across ALL 3 tiers! |
| `118:25` | `OLV` `we pray!` & supplied `us` | **KEEP.** Natural corporate liturgical register for *Hosanna* (`הוֹשִׁיעָה נָּא` / `הַצְלִיחָה נָּא`, `H4994`). |
| `118:26` | `you` (2mp?) | **KEEP.** Confirmed `בֵּרַכְנוּכֶם` (`HVpp1cp/Sp2mp`, Swete `ὑμᾶς`). |
| `118:27` | `bind [the] festal-offering with cords` | **KEEP.** Exact Hebrew `אִסְרוּ־חַג בַּעֲבֹתִים עַד־קַרְנוֹת הַמִּזְבֵּחַ`. |

*(Additional blind flags `112:1`, `113:5–6`, `113:9`, `115:1`, `115:2`, `115:12–13`, `115:15`, `116:3`, `116:6`, `116:12`, `116:15`, `116:17`, `117:1`, `117:2`, `118:15–16`, `118:22`, `118:28` all verified accurate and unproblematic against WLC/Swete.)*

---

## 4. Complete Hard-Lock, Apparatus & Hygiene Matrix

| Gate / Hard Lock | Expected (`brief_PSA.md` / `CHARTER.md` v2.0) | Verified Final | Status |
|---|---|---|---|
| Prose / Poetry split | `prose=0`, `poetry=95` | `prose=0`, `poetry=95` (`l_oav == l_olv == l_odv >= 2`) | ✅ |
| `PSA 112` acrostic parity vs. `PSA 111` | `[3,2,2,2,2,2,2,2,3,3]` | `[3,2,2,2,2,2,2,2,3,3]` == `PSA 111` | ✅ |
| `H3068` (`יְהוָה`) | `57` (`57 YHWH / 57 Yahweh / 57 Yahweh`) | `h3068=57`, `oav_yhwh=57`, `olv_yahweh=57`, `odv_yahweh=57`, `0` `LORD` | ✅ |
| `H3069` (`יְהוִה`) | `0` | `0` | ✅ |
| `H3050` (`יָהּ` / *Yah*) | `14` (`OAV:14, OLV:14, ODV:8 Yah + 6 Hallelujah`) | `oav_yah=14`, `olv_yah=14`, `odv_yah=8`, `odv_hallelujah=6` | ✅ |
| `H7585` (`שְׁאוֹל` / *Sheol*) | `1` (`116:3`, ×3 tiers) | `sheol_ok=1` (`0` *hell*/*grave*) | ✅ |
| `115:6.5` false `HTa` (`אַף`) | `H639` *nose(s)* | `a nose` (`OAV`), `noses` (`OLV`/`ODV`) | ✅ |
| Genuine `2fs` suffixes | `116:7` (`2×`), `116:19` | Correctly rendered & noted | ✅ |
| Direct Swete LXX CSV (`00`/`01`) | `112→111, 113→112, 114→113:1–8, 115→113:9–26, 116:1–9→114:1–9, 116:10–19→115:1–10, 117→116, 118→117` | `93` populated verified + `2` genuine `LXX-B` blanks (`116:14→115:5`, `118:4→117:4`) | ✅ |
| `118:14` ↔ `EXO 15:2` sync | Word-for-word ×3 tiers (lines 1–2) | Exact match across `OAV`, `OLV`, `ODV` | ✅ |
| Refrains intact | `118:1–4/29`, `118:10–12`, `118:15–16`, `115:9–11`, `115:12–13`, `114:4/6`, `113:2/115:18`, `112:3/9` | All `8` refrain families intact | ✅ |
| Pass 2A apparatus fixes | `12 / 12` verbatim (`0` notes edited in P2B/P3) | **`12 / 12` verified preserved verbatim** | ✅ |
| Vocative `O`, `shall`, `unto`, `lest`, archaisms | `0` | **`0`** | ✅ |
| `ODV` contractions (possessives OK) | `0` | **`0`** | ✅ |
| Unintended tier collisions | `0` | **`0`** (only locked `6×` `Praise Yah!` `OAV==OLV` + `118:14` L2 `OLV==ODV`) | ✅ |
| ASCII quotes / curly quote balance | `0` ASCII, balanced curly (`118:15–16` multi-v!) | `0` ASCII; `ch_115` 1/1, `ch_116` 2/2–3/3, `ch_118` 4/4 ×3 tiers | ✅ |
| `[...]` in `OLV`/`ODV`, markdown `*`/`_`, doubled words | `0` | **`0`** | ✅ |
| Unicode NFC | `100%` | **`100%` NFC** across all text & notes | ✅ |
| `"auditor_model"` stamp | `7 / 7` chapters | **`7 / 7` stamped** | ✅ |

---

## 5. Final Official Validator Outputs

### `verify_wisdom.verify_range("PSA", range(112, 119))`
```python
{'book': 'PSA', 'chapters': 7, 'verses': 95, 'issues': [], 'warnings': [], 'info': [],
 'h3068': 57, 'h3069': 0, 'h3050': 14, 'oav_yhwh': 57, 'olv_yahweh': 57, 'odv_yahweh': 57,
 'poetry': 95, 'sheol_ok': 1, 'kq_ok': 0, 'kq_total': 0, 'kq_pairs': 0, 'auditor_ok': 7}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`ch_112`–`ch_118`)
- `ch_112`: `([], [])` | `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- `ch_113`: `([], [])` | `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- `ch_114`: `([], [])` | `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- `ch_115`: `([], [])` | `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- `ch_116`: `([], [])` | `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- `ch_117`: `([], [])` | `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- `ch_118`: `([], [])` | `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- **`TOTAL ERRS=0, WARNS=0`**

### Pass 2A Preservation Proof (`12 / 12` `True`)
- `112:10` `after יִרְאֶה.` ✅
- `113:4` `after גּוֹיִם.` ✅
- `113:9` `after מוֹשִׁיבִי.` ✅
- `115:18` `after וַאֲנַחְנוּ.` ✅
- `116:1` `after יִשְׁמַע.` ✅
- `116:19` `after בְּחַצְרוֹת.` ✅
- `117:2` `after עָלֵינוּ.` ✅
- `118:15` `after קוֹל.` ✅
- `117:1` `Rare Aramaizing -îm plural form of the feminine noun אֻמָּה` ✅
- `118:5` `alongside Isa 38:11 in the Hebrew Bible` ✅
- `118:8` `In traditional English Protestant 66-book verse counting` ✅
- `118:16` `BDB רָמֹם I / רוּם H7426` ✅
