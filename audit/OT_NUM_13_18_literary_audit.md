# Pass 2B — Literary, Clean-Room & Register Audit: Numbers 13–18 (`NUM 13–18`)

- **Scope:** `translations/ot/NUM/ch_13.json`–`ch_18.json` (6 chapters, **214 verses**, 2,949 WLC/OSHB tokens)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_13_24.md`, prior Pass 2A report `exports/audit/OT_NUM_13_18_fidelity_audit.md` (all 3 Pass 2A fixes preserved)
- **Cross-Chapter Reference Checked:** `LEV 20–27` and `NUM 1–12` (specifically `NUM 7:4` `Then Yahweh said to Moses:` and `LEV 20:1–27:1` `Then Yahweh spoke to Moses:`), plus `LEV 24:14, 16, 23`
- **Pass Status:** **PASS** — `export_bible.audit_ot_chapter('NUM', ch, src, tr)` returns **`0 errors, 0 warnings`** on all 6 chapters; **`auditor_model: ""`** preserved on all 6 chapters (reserved for Pass 3 stamping).
- **Total Surgical Edits Applied:** **59** (`OAV = 0`, `OLV = 54`, `ODV = 5`)

---

## 1. Edit Count Summary by Chapter & Tier

| Chapter | Verses | `OAV` | `OLV` | `ODV` | Total Edits | Primary Categories |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`NUM 13`** | 33 | 0 | 7 | 1 | **8** | Speech-intro harmonization, `dwell` / `moreover` / KJV-ism cleanup, anti-echo (`13:32, 33`) |
| **`NUM 14`** | 45 | 0 | 13 | 1 | **14** | Speech-intro harmonization, `midst` / `dwell` / `dwelt` / `full end` / `with stones` cleanup, Pass 2A preservation & ODV harmonization (`14:40`) |
| **`NUM 15`** | 41 | 0 | 11 | 2 | **13** | Speech-intro harmonization (`15:37` → `NUM 7:4`), `sojourns` / `midst` / `with stones` cleanup, anti-echo (`15:39`) |
| **`NUM 16`** | 35 | 0 | 11 | 1 | **12** | Speech-intro harmonization, `midst` / `of my own accord` / `Depart, please` cleanup, anti-echo (`16:5, 9, 13, 24`) |
| **`NUM 17`** | 28 | 0 | 8 | 0 | **8** | Speech-intro harmonization, `midst` cleanup, cadence (`17:20`), anti-echo (`17:23`) |
| **`NUM 18`** | 32 | 0 | 4 | 0 | **4** | Speech-intro harmonization, `nevertheless` / `Moreover` / `by reason of` cleanup (`18:29` Pass 2A fix preserved) |
| **Total** | **214** | **0** | **54** | **5** | **59** | **Zero `OAV` edits; zero glossary changes; `auditor_model: ""` preserved** |

---

## 2. Automated Gate, Lock & Ratio Verification

| Gate / Check | Requirement | Result (`NUM 13–18`) |
| :--- | :--- | :---: |
| **`export_bible.audit_ot_chapter`** | `0 errors, 0 warnings` per chapter | **PASS (`6 / 6`: `0 errors, 0 warnings`)** |
| **Divine Name `H3068` (`יהוה`)** | Exact per-verse match (`13`:2, `14`:23, `15`:28, `16`:18, `17`:14, `18`:16 = **101×**) | **PASS (`101 / 101` across all 3 tiers)** |
| **All-Caps `LORD`** | `0×` in `OAV`, `OLV`, `ODV` | **PASS (`0×`)** |
| **`H136` `אֲדֹנָי` (`14:17`)** | Locked `Lord` across all 3 tiers | **PASS (`1 / 1`, all 3 tiers)** |
| **`14:18` ↔ `EXO 34:6–7` & Curly-Quote Safeguard** | Retained clauses match `EXO 34:6–7`; `ODV` keeps `the iniquity of parents` (avoids `‘=3 vs ’=4`) | **PASS (untouched)** |
| **`Sheol` Hard Lock (`H7585`)** | `16:30, 33` strictly `Sheol` in all 3 tiers; zero `hell`/`grave` | **PASS (`2 / 2`, all 3 tiers)** |
| **Masoretic *Ketiv/Qere*** | `14:36` & `16:11` follow *Qere* and document `Ketiv`/`Qere` in `exegetical_note` | **PASS (`2 / 2`)** |
| **Mis-tagged `Sp1cp` 3ms (`18:26, 28, 30, 32`)** | `from it` preserved in `OAV`/`OLV` (and `18:26, 30, 32` `ODV`; `18:28` `ODV` `from those tithes`) | **PASS (`4 / 4`)** |
| **Prior Pass 2A Fixes Preserved** | `14:14` note (`Deut 19:21`), `14:40` `OLV` (`that Yahweh spoke of`), `18:29` `OLV` (`the sacred part.`) | **PASS (`3 / 3` preserved; `14:40` `ODV` harmonized)** |
| **5-Token Speech Intros** | `13:1; 15:1, 17, 37; 16:23; 17:1, 9, 16; 18:25` `>= 5` words in `OLV`/`ODV` | **PASS (all `9 / 9` = exact `5` words)** |
| **Leftover `, saying` in `OLV`/`ODV`** | `0×` | **PASS (`0×`)** |
| **Poetry Gate** | `0` poetic verses (`is_poetry: false`, `0` `\n`) | **PASS (`0 / 214`)** |
| **Single Brackets `[...]` in `OLV`/`ODV`** | `0×` | **PASS (`0×`)** |
| **Quotes & Markdown** | Zero straight ASCII `'`/`"`; 100% balanced curly quotes across all 3 tiers + all 214 `exegetical_note` fields | **PASS (`0` issues)** |
| **ODV Style Gates** | Zero `\bshall\b`, zero English contractions, zero doubled words | **PASS (`0×`)** |
| **Leftover Register Clutter** | Zero `thereby`, `so as to`, `utterly`, `in/from/into the midst of`, `exceedingly`, `by reason of`, `of my own accord`, `sojourns`, `dwelt` in `OLV`/`ODV` | **PASS (`0×`)** |
| **Pentateuch Glossary** | `146` locked entries untouched | **PASS (`146` entries)** |
| **`auditor_model` Stamp** | Must remain `""` until Pass 3 | **PASS (`""` on `ch_13`–`ch_18`)** |

### Word-Count Ratio Bounds (`en_words / he_tokens`; gate `0.85–4.20`)

| Chapter | `OAV` | `OLV` | `ODV` |
| :--- | :---: | :---: | :---: |
| **`NUM 13`** | `1.20` (v1) – `2.53` (v23) | `1.00` (v1) – `2.35` (v23) | `1.00` (v1) – `2.20` (v21) |
| **`NUM 14`** | `1.29` (v26) – `2.62` (v4) | `1.00` (v26) – `2.50` (v20) | `1.00` (v26) – `2.89` (v12) |
| **`NUM 15`** | `1.20` (v1) – `3.29` (v19) | `1.00` (v1) – `2.91` (v4) | `1.00` (v1) – `3.00` (v21) |
| **`NUM 16`** | `1.20` (v23) – `2.64` (v13) | `1.00` (v20) – `2.50` (v13) | `1.00` (v20) – `2.57` (v13) |
| **`NUM 17`** | `1.20` (v1) – `2.67` (v19) | `1.00` (v1) – `2.55` (v3) | `1.00` (v1) – `2.35` (v3) |
| **`NUM 18`** | `1.20` (v25) – `3.33` (v30) | `1.00` (v25) – `3.25` (v30) | `1.00` (v25) – `2.67` (v27) |

---

## 3. Complete Itemized Edit Log (59 Edits)

### Numbers 13 (`8` edits: `OLV = 7`, `ODV = 1`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 1 | `13:1` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 2 | `13:19` | `OLV` | Register & syntax (remove inverted `dwell`) | `and what the land is like in which they dwell, whether it is good or bad, and what the cities are like in which they live, whether in open camps or in fortified strongholds;` | `and what kind of land they live in—whether it is good or bad—and what their cities are like, whether open camps or fortified strongholds;` |
| 3 | `13:20` | `OLV` | Register (remove KJV-ism) | `Be of good courage, and bring back some of the fruit of the land.”` | `Take courage, and bring back some of the fruit of the land.”` |
| 4 | `13:28` | `OLV` | Clean-room anti-echo & register (`dwell`/`moreover`) | `However, the people who dwell in the land are strong, and the cities are fortified and very large; moreover, we saw the descendants of Anak there.` | `Yet the people living in the land are strong, and their cities are fortified and immense; we also saw the descendants of Anak there.` |
| 5 | `13:29` | `OLV` | Register (replace triple `dwell`) | `The Amalekites dwell in the land of the Negeb; the Hittites, the Jebusites, and the Amorites dwell in the hill country; and the Canaanites dwell by the sea and along the Jordan.”` | `The Amalekites live in the land of the Negeb; the Hittites, Jebusites, and Amorites live in the hill country; and the Canaanites live by the sea and along the Jordan.”` |
| 6 | `13:32` | `OLV` | Speech-intro, `OAV`-ism & clean-room anti-echo | `So they brought to the people of Israel a bad report of the land that they had explored, saying, “The land through which we have gone to explore it is a land that devours its inhabitants, and all the people whom we saw in it are men of great stature.` | `So they brought the people of Israel a bad report about the land they had explored: “The land we traveled through to explore devours its inhabitants, and all the people we saw in it are men of imposing stature.` |
| 7 | `13:32` | `ODV` | Speech-intro harmonization | `So they spread a discouraging, false report among the Israelites about the land they had scouted out, saying, “The land we traveled through to explore is a land that devours its own inhabitants!` | `So they spread a discouraging, false report among the Israelites about the land they had scouted out: “The land we traveled through to explore devours its own inhabitants!` |
| 8 | `13:33` | `OLV` | Clean-room anti-echo & Hebrew eye-idiom (`Nephilim` locked) | `There also we saw the Nephilim (the descendants of Anak come from the Nephilim), and we seemed to ourselves like grasshoppers, and so we seemed to them.”` | `There too we saw the Nephilim—the descendants of Anak come from the Nephilim—and in our own eyes we looked like grasshoppers, and so we looked to them.”` |

### Numbers 14 (`14` edits: `OLV = 13`, `ODV = 1`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 9 | `14:3` | `OLV` | Clean-room anti-echo | `Would it not be better for us to go back to Egypt?”` | `Would we not be better off returning to Egypt?”` |
| 10 | `14:7` | `OLV` | Speech-intro, `OAV`-ism & register (`exceedingly`) | `and spoke to the whole congregation of the people of Israel, saying, “The land through which we passed to explore it is an exceedingly good land.` | `and spoke to the whole congregation of the people of Israel: “The land we passed through to explore is a very, very good land!` |
| 11 | `14:10` | `OLV` | Register (drop redundant `with stones`) | `threatened to stone them with stones.` | `threatened to stone them.` |
| 12 | `14:11` | `OLV` | Register (`in their midst`) | `in spite of all the signs that I have performed in their midst?` | `in spite of all the signs I have performed among them?` |
| 13 | `14:14` | `OLV` | Register (`in the midst of`; Pass 2A note preserved) | `They have heard that you, O Yahweh, are in the midst of this people;` | `They have heard that you, O Yahweh, are among this people;` |
| 14 | `14:17` | `OLV` | Speech-intro harmonization (`Lord` lock preserved) | `And now, please let the power of the Lord be great, just as you have spoken, saying:` | `And now, please let the power of the Lord be great, just as you have spoken:` |
| 15 | `14:21` | `OLV` | Register (`Nevertheless`) | `Nevertheless, as I live, and as all the earth shall be filled with the glory of Yahweh,` | `Yet as I live, and as all the earth shall be filled with the glory of Yahweh,` |
| 16 | `14:25` | `OLV` | Register (`dwell` → `live`) | `Now the Amalekites and the Canaanites dwell in the valleys.` | `Now the Amalekites and the Canaanites live in the valleys.` |
| 17 | `14:26` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `Yahweh spoke to Moses and to Aaron, saying:` | `Then Yahweh spoke to Moses and Aaron:` |
| 18 | `14:35` | `OLV` | Register & clean-room anti-echo (`full end`) | `in this wilderness they shall come to a full end, and there they shall die.”` | `in this wilderness they shall come to an end, and there they shall die.”` |
| 19 | `14:40` | `OLV` | Speech-intro & cadence (Pass 2A `that Yahweh spoke of` preserved) | `They rose early in the morning and went up to the heights of the hill country, saying, “Here we are! We will go up to the place that Yahweh spoke of, for we have sinned.”` | `Early in the morning they started up toward the heights of the hill country and said, “Here we are! We will go up to the place that Yahweh spoke of, for we have sinned.”` |
| 20 | `14:40` | `ODV` | Speech-intro & Pass 2A harmonization (`promised` → `spoke of`) | `Early the next morning they started up toward the high hill country, saying, “Here we are! We are ready to go up to the place Yahweh promised, because we realize we have sinned.”` | `Early the next morning they started up toward the high hill country and said, “Here we are! We are ready to go up to the place Yahweh spoke of, because we realize we have sinned.”` |
| 21 | `14:42` | `OLV` | Register (`in your midst`) | `Do not go up, for Yahweh is not in your midst,` | `Do not go up, for Yahweh is not among you,` |
| 22 | `14:45` | `OLV` | Register (archaic `dwelt`) | `who dwelt in that hill country came down` | `who lived in that hill country came down` |

### Numbers 15 (`13` edits: `OLV = 11`, `ODV = 2`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 23 | `15:1` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 24 | `15:14` | `OLV` | Register (`sojourns` / `in your midst`) | `And if a resident alien sojourns among you, or whoever lives in your midst throughout your generations,` | `If a resident alien resides with you, or anyone living among you throughout your generations,` |
| 25 | `15:14` | `ODV` | Register (`in your midst`) | `or anyone residing in your midst in generations to come,` | `or anyone living among you in generations to come,` |
| 26 | `15:15` | `OLV` | Register (redundant `sojourns`) | `for the resident alien who sojourns with you,` | `for the resident alien who lives with you,` |
| 27 | `15:16` | `OLV` | Register (redundant `sojourns`) | `to the resident alien who sojourns with you.”` | `to the resident alien who lives with you.”` |
| 28 | `15:17` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 29 | `15:26` | `OLV` | Register (`sojourns in their midst`) | `together with the resident alien who sojourns in their midst,` | `together with the resident alien living among them,` |
| 30 | `15:29` | `OLV` | Register (`sojourns in their midst`) | `and for the resident alien who sojourns in their midst,` | `and for the resident alien living among them,` |
| 31 | `15:35` | `OLV` | Register (drop `with stones`, cf. `LEV 24:14, 16`) | `the whole congregation shall stone him with stones outside the camp.”` | `the whole congregation shall stone him outside the camp.”` |
| 32 | `15:36` | `OLV` | Register (drop `with stones`) | `and stoned him to death with stones, just as Yahweh had commanded Moses.` | `and stoned him to death, just as Yahweh had commanded Moses.` |
| 33 | `15:37` | `OLV` | Speech-intro harmonization (`NUM 7:4` / MT `וַיֹּאמֶר`) | `Yahweh said to Moses, saying:` | `Then Yahweh said to Moses:` |
| 34 | `15:37` | `ODV` | Speech-intro harmonization (`NUM 7:4` / MT `וַיֹּאמֶר`) | `Then Yahweh spoke to Moses:` | `Then Yahweh said to Moses:` |
| 35 | `15:39` | `OLV` | Clean-room anti-echo & cadence | `rather than straying after your own heart and your own eyes,` | `rather than wandering after your own heart and eyes,` |

### Numbers 16 (`12` edits: `OLV = 11`, `ODV = 1`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 36 | `16:3` | `OLV` | Register (`in their midst`) | `and Yahweh is in their midst.` | `and Yahweh is among them.` |
| 37 | `16:5` | `OLV` | Speech-intro & clean-room anti-echo | `Then he spoke to Korah and to all his company, saying, “In the morning Yahweh will make known who belongs to him and who is holy, and will bring him near to himself; the one whom he chooses he will bring near to himself.` | `Then he spoke to Korah and all his company: “In the morning Yahweh will make known who belongs to him and who is holy, and will bring that man near. The one he chooses, he will draw near to himself.` |
| 38 | `16:9` | `OLV` | Clean-room anti-echo (paired with `16:13`) | `Is it too small a thing for you that the God of Israel` | `Does it seem a small matter to you that the God of Israel` |
| 39 | `16:13` | `OLV` | Clean-room anti-echo & register (paired with `16:9`) | `Is it a small thing that you have brought us up out of a land flowing with milk and honey, to kill us in the wilderness, that you must also make yourself a prince over us altogether?` | `Is it a small matter that you brought us out of a land flowing with milk and honey to kill us in the wilderness, that you must also lord it over us like a prince?` |
| 40 | `16:20` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `And Yahweh spoke to Moses and to Aaron, saying:` | `Then Yahweh spoke to Moses and Aaron:` |
| 41 | `16:21` | `OLV` | Register (`from the midst of`) | `“Separate yourselves from the midst of this congregation,` | `“Separate yourselves from among this congregation,` |
| 42 | `16:23` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `And Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 43 | `16:24` | `OLV` | Speech-intro & clean-room anti-echo | `“Speak to the congregation, saying, ‘Get away from around the dwelling of Korah, Dathan, and Abiram.’”` | `“Speak to the congregation: ‘Step back from around the dwelling of Korah, Dathan, and Abiram.’”` |
| 44 | `16:26` | `OLV` | Speech-intro & register (`Depart, please`) | `And he spoke to the congregation, saying, “Depart, please, from the tents of these wicked men, and touch nothing that belongs to them, or else you will be swept away in all their sins.”` | `He spoke to the congregation: “Step away, please, from the tents of these wicked men, and touch nothing of theirs, or you will be swept away in all their sins.”` |
| 45 | `16:28` | `OLV` | Register & clean-room anti-echo (`of my own accord`) | `and that it has not been of my own accord:` | `and that I have not acted on my own:` |
| 46 | `16:33` | `OLV` | Register (`from the midst of`; `Sheol` preserved) | `and they perished from the midst of the assembly.` | `and they perished from among the assembly.` |
| 47 | `16:33` | `ODV` | Register (`from the midst of`; `Sheol` preserved) | `and they vanished from the midst of the assembly.` | `and they vanished from the assembly.` |

### Numbers 17 (`8` edits: `OLV = 8`, `ODV = 0`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 48 | `17:1` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 49 | `17:6` | `OLV` | Speech-intro & register | `On the next day, the entire congregation of the people of Israel grumbled against Moses and against Aaron, saying, “You have killed the people of Yahweh!”` | `The next day, the entire congregation of the people of Israel grumbled against Moses and Aaron: “You have killed Yahweh’s people!”` |
| 50 | `17:9` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 51 | `17:10` | `OLV` | Register (`from the midst of`) | `“Get away from the midst of this congregation,` | `“Get away from among this congregation,` |
| 52 | `17:12` | `OLV` | Register (`into the midst of`) | `and ran into the midst of the assembly;` | `and ran right into the assembly;` |
| 53 | `17:16` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 54 | `17:20` | `OLV` | Register & cadence | `which they continually grumble against you.”` | `that they keep grumbling against you.”` |
| 55 | `17:23` | `OLV` | Clean-room anti-echo (all 4 botanical verbs preserved) | `it had put forth buds, produced blossoms, and borne ripe almonds.` | `it had sent out buds, broken into blossom, and yielded ripe almonds.` |

### Numbers 18 (`4` edits: `OLV = 4`, `ODV = 0`)

| # | Ref | Tier | Category | Before | After |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 56 | `18:15` | `OLV` | Register (`nevertheless`) | `nevertheless, you shall surely redeem the firstborn of humankind,` | `yet you shall surely redeem the firstborn of humankind,` |
| 57 | `18:25` | `OLV` | Speech-intro harmonization (`LEV 20–27`) | `Yahweh spoke to Moses, saying:` | `Then Yahweh spoke to Moses:` |
| 58 | `18:26` | `OLV` | Register (`Moreover`; preserves `from it`) | `“Moreover, you shall speak to the Levites and say to them,` | `“Speak to the Levites and say to them,` |
| 59 | `18:32` | `OLV` | Register (`by reason of`; preserves `from it`) | `And you shall bear no sin by reason of it, when you have lifted off the finest part from it;` | `You shall bear no sin because of it once you have lifted off the finest part from it;` |

---

## 4. Notable Editorial Decisions & Files Touched
- **Harmonization with `NUM 7:4` at `NUM 15:37`:** Unlike the eight `וַיְדַבֵּר יְהוָה אֶל־מֹשֶׁה לֵּאמֹר` intros (`13:1; 15:1, 17; 16:23; 17:1, 9, 16; 18:25`), `NUM 15:37` uses **`וַיֹּאמֶר`** (*said*). Both `OLV` and `ODV` now read `Then Yahweh said to Moses:` (5 words), matching `NUM 7:4` verbatim and preserving the Hebrew verb distinction cleanly.
- **Note on `NUM 1–10` `OLV`:** While `LEV 20–27` uses `Then Yahweh spoke to Moses:` in both `OLV` and `ODV`, `NUM 1–10` `OLV` retains `Yahweh spoke to Moses, saying:` (except `NUM 7:4`). `NUM 13–18` now follows the cleaner `LEV 20–27` / `NUM 7:4` standard across both `OLV` and `ODV`.
- **Intentionally Preserved:** `throughout your generations` in `OLV` (`15:14, 15, 21, 23; 18:23`) for cross-book Pentateuch legal consistency; `NUM 14:18` `OLV`/`ODV` verbatim lock (and curly-quote safeguard); `NUM 14:14` `exegetical_note` (`Deut 19:21`); `NUM 18:29` `OLV` Pass 2A pronoun fix.
- **Modified Files:**
  - `json/ot/NUM/ch_13.json` (8 edits)
  - `json/ot/NUM/ch_14.json` (14 edits)
  - `json/ot/NUM/ch_15.json` (13 edits)
  - `json/ot/NUM/ch_16.json` (12 edits)
  - `json/ot/NUM/ch_17.json` (8 edits)
  - `json/ot/NUM/ch_18.json` (4 edits)
- **Created:**
  - `audit/OT_NUM_13_18_literary_audit.md`
- **Untouched:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `data/ot/glossary_pentateuch.json` (146 entries), and `auditor_model: ""` on all 6 chapters.
